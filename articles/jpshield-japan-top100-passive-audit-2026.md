---
title: "日本主要サイト91社をパッシブ実測した結果と、既存サイトを壊さず平均+25点上げるOSS「jpshield」"
emoji: "🛡️"
type: "tech"
topics: ["security", "rust", "nginx", "cloudflare", "devsecops"]
published: true
---

## はじめに

2026年、日本のWeb・SaaS周辺では委託先や外部スクリプト経由の情報漏洩、なりすましメールによるフィッシング被害がかつてない規模に達しました。

現場のエンジニアと話すと、ほぼ全員が同じ壁にぶつかります。

1. **「自社サイトにどんな外部JSやメール配信委託先がぶら下がっているのか、全体像が分からない」**
2. **「CSPやHSTSやDMARCを入れるべきなのは分かっているが、レガシーなサイトや計測タグ・決済を壊すのが怖い」**
3. **「外部の不明なツールを本番サーバーに入れるわけにはいかない。しかも社内稟議を通す資料を作る時間がない」**

そこで、**管理画面の探索やファジングを一切行わない「厳格パッシブ型」**の Rust 製CLI **[`jpshield`](https://github.com/ronskii2/jpshield)** を開発し、**2026年12月9日時点の日本主要サイト100社**（IT/SaaS・EC/小売・金融・通信/物流・製造・メディア・公的機関の公開トップページ）を対象に、通常のブラウザ閲覧と同じ `GET /`・公開DNS・TLSハンドシェイクだけで実測しました。

※ 個別企業を名指しで批評する意図はないため、本記事では**集計データ（匿名化）のみ**を公表し、具体的な出力例には自社サイト（`x-mathai.com`）のみを使用します。

---

## 日本主要サイト 91社（100社中応答あり）パッシブ実測結果

全100ドメインに対し、1ドメインあたり通常 `GET /` 1回・公開DNS照会・TLSハンドシェイク1回のみで計測（所要時間 44秒、正常取得 91サイト）。

### 1. 総合スコア分布と「設定追加だけ」での改善幅

| 指標 | 実測値 (n = 91) |
|---|---:|
| **平均スコア** | **64.9 / 100**（中央値 **65**） |
| **グレード分布** | **A: 2社 (2.2%)** / **B: 7社 (7.7%)** / **C: 40社 (44.0%)** / **D: 29社 (31.9%)** / **F: 13社 (14.3%)** |
| **アプリ改修なしで設定追加した場合の見込み平均** | **90.1 / 100（平均 +25.3点）** |

日本のトップ企業・主要Webサービスでも、**約半数（46.2%）がグレード D〜F** に留まっていました。逆に言えば、**レガシーなアプリケーションコードを1行も書き換えず、Webサーバー／CDNのレスポンスヘッダーとDNSを整えるだけで平均 +25.3点（64.9 → 90.1）まで引き上げられる余地**があります。

### 2. 項目別のリアルな普及率（2026年12月）

| チェック項目 | 対応済み | 未対応／弱い | 現場の意味 |
|---|---:|---:|---|
| **Content-Security-Policy (CSP)** | 16社 (17.6%) | **75社 (82.4%)** | 8割超で外部JS改ざん時の防壁なし |
| **CSP `script-src` の実質的な制限** | **7社 (7.7%)** | **84社 (92.3%)** | タグマネージャや外部JSが野放し状態 |
| **DMARC 強制（`quarantine` / `reject`）** | 43社 (47.3%) | **48社 (52.7%)** | `p=none`（監視のみ）32社＋未設定16社 |
| **HSTS (`Strict-Transport-Security`)** | 49社 (53.8%) | **42社 (46.2%)** | 初回アクセス時のダウングレード対策不足 |
| **`X-Content-Type-Options: nosniff`** | 46社 (50.5%) | **45社 (49.5%)** | 1行ヘッダーで防げる基本対策が約半数未設定 |
| **クリックジャッキング対策** | 42社 (46.2%) | **49社 (53.8%)** | `X-Frame-Options` / `frame-ancestors` なし |
| **CAA レコード（証明書発行局の制限）** | 3社 (3.3%) | **88社 (96.7%)** | ほぼ未普及 |
| **TLS 1.3** | 79社 (86.8%) | 12社 (13.2%) | まだTLS 1.2止まりが1割強 |
| **耐量子ハイブリッドTLS (`X25519MLKEM768`)** | **74社 (81.3%)** | 17社 (18.7%) | **意外な朗報！** CDN経由を中心に8割超が既に対応 |

**一番印象的だったギャップ：**
- **耐量子TLS（`X25519MLKEM768`）は既に 81.3%** と非常に高い水準（AWS CloudFront / Cloudflare / Fastly 採用の効果が大きい）でした。
- その一方で、**外部JSの制御（CSP `script-src` はわずか 7.7%）** と **なりすましメール遮断（DMARC強制は 47.3%）** という「今まさに被害が出ている入口」が大きく取り残されています。

### 3. パッシブに見えた外部サプライチェーン（トップページ＆公開DNS）

**トップページから検出された外部Webベンダー上位（91社中）：**
- Google Tag Manager: **52社**（高権限な動的JS注入ハブ）
- Meta Pixel: **9社**
- Adobe Launch / DTM: **6社**
- Plaid KARTE: **5社**
- Yahoo! JAPAN Ads / Analytics: **4社** / jsDelivr CDN: **4社** / Rakuten: **3社**

**公開DNS（SPF / MX）から見えた外部メール・配信委託先上位（91社中）：**
- Microsoft 365: **27社** / Google Workspace: **25社**
- Salesforce / Pardot: **19社** / Amazon SES: **16社**
- HubSpot: **9社** / Zendesk: **9社**
- アララ／repica: **5社** / Customers Mail Cloud (HENNGE): **5社** / Mailchimp: **4社** / SendGrid: **3社** / Cuenote: **2社**

---

## 本番に外部バイナリを入れずに直せる「`jpshield harden`」

「外部のツールを本番に入れたくない」「CSPを手書きして決済やKARTEを壊したくない」という現場の声に応えるため、**手元のPCで実行すると、そのサイト専用の安全な設定テキストだけを吐き出す** `jpshield harden` を作りました。

リポジトリ（MIT / Apache-2.0）：https://github.com/ronskii2/jpshield

### 特徴
1. **本番サーバーに `jpshield` を入れる必要はゼロ**
   手元で実行し、生成された **30行の標準設定（Nginx / Apache / Caddy / Cloudflare Worker）** を目視確認して貼るだけです。
2. **そのサイトで使われている外部ベンダーを自動許可した `CSP-Report-Only` を生成**
   まず `Report-Only` で開始するため、既存の計測タグ・KARTE・PAY.JP・EC-CUBE等を壊しません。
3. **公開CDNスクリプトの SHA-384 SRI ハッシュを自動計算**
   `<script src="..." integrity="sha384-..." crossorigin="anonymous"></script>` をそのまま出力します。
4. **社内稟議・提案メモ（`--ringi`）を自動生成**
   現状スコア・外部ベンダー一覧・改善見込み・10秒切り戻し手順を日本語の稟議メモ形式で出力します。

### 自社サイト（`x-mathai.com`）での実出力例

```sh
jpshield harden https://x-mathai.com --server cloudflare-worker --ringi --lang ja
```

```text
jpshield harden — https://x-mathai.com/ (Cloudflare Worker 向け設定自動生成)
============================================================================
現状スコア: 64/100 (D)  →  適用後見込み: 96/100 (A, +32点)
※ 本番環境への外部バイナリ導入不要・既存アプリ改修なしでそのまま貼り付け可能です。

--- 1. Cloudflare Worker 設定スニペット ---
export default {
  async fetch(request) {
    const response = await fetch(request);
    const headers = new Headers(response.headers);
    headers.delete("X-Powered-By");
    headers.set("Strict-Transport-Security", "max-age=31536000; includeSubDomains");
    headers.set("X-Content-Type-Options", "nosniff");
    headers.set("X-Frame-Options", "SAMEORIGIN");
    headers.set("Referrer-Policy", "strict-origin-when-cross-origin");
    headers.set("Permissions-Policy", "camera=(), microphone=(), geolocation=()");
    headers.set("Content-Security-Policy-Report-Only", "default-src 'self'; script-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net; ...");
    return new Response(response.body, { status: response.status, statusText: response.statusText, headers });
  },
};

--- 2. 自動計算された SRI タグ (SHA-384) ---
# jsDelivr CDN
<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js" integrity="sha384-KKWa9jJ1MZvssLeOoXG6FiOAZfAgmzsIIfw8BXwI9+kYm0lPCbC6yTQPBC00F1/L" crossorigin="anonymous"></script>

--- 3. DNS 強化レコード案 (SPF / DMARC / CAA) ---
x-mathai.com  TXT  "v=spf1 include:_spf.mx.cloudflare.net -all"
_dmarc.x-mathai.com  TXT  "v=DMARC1; p=quarantine; rua=mailto:dmarc@x-mathai.com; adkim=r; aspf=r; pct=100"
x-mathai.com  CAA  0 issue "letsencrypt.org"
```

---

## 今すぐ自社サイトで試す（5秒）

[GitHub Releases](https://github.com/ronskii2/jpshield/releases/latest) から Linux / macOS バイナリをダウンロードするか、Cargo でインストールできます：

```sh
cargo install --git https://github.com/ronskii2/jpshield

# 1. まず5秒でパッシブ診断
jpshield audit https://your-company.co.jp --lang ja

# 2. Nginx / Apache / Caddy / Cloudflare Worker 向けの適用設定＋稟議メモを生成
jpshield harden https://your-company.co.jp --server nginx --ringi --lang ja
jpshield harden https://your-company.co.jp --server cloudflare-worker --ringi --lang ja
```

### 正直な限界（Honest Boundaries）
- **厳格パッシブ専用**：管理画面探索やSQLi/XSSの能動テストは行いません（不正アクセス禁止法に配慮）。
- **トップページ基準**：ログイン後や決済画面専用に読み込まれる外部JSは、該当URLを指定しない限り対象外です。
- **GTM等の後段動的ロード**：ヘッドレス実行を行わないため、タグマネージャ自体を高権限依存として警告します。

Gitリポジトリやログからの国内SaaSキー（kintone, Chatwork, LINE, Backlog, freee, SmartHR, PAY.JP等）・マイナンバー漏洩防止には、姉妹ツールの **[`jpleaks`](https://github.com/ronskii2/jpleaks)** も公開しています（[紹介記事はこちら](https://zenn.dev/yune_jp/articles/jpleaks-japanese-saas-scanner)）。

「この国内ベンダーも辞書に入れてほしい」「このサーバー形式も生成してほしい」など、Issue / PR をぜひお待ちしております！

👉 https://github.com/ronskii2/jpshield
