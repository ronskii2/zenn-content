---
title: "GitleaksもTruffleHogも日本のSaaSキーをほぼ検知できないので、完全オフラインのRust製スキャナー「jpleaks」を作った"
emoji: "🔐"
type: "tech"
topics: ["security", "gitleaks", "rust", "devsecops", "kintone"]
published: true
---

## はじめに

2026年、日本国内では委託先・SaaS連携・認証情報の漏洩を起点とした大規模インシデントが相次ぎ、個人情報漏洩件数は過去最多を更新しました。

開発現場では対策として **Gitleaks** や **TruffleHog**、**GitHub Secret Scanning** を導入しているチームが増えています。しかし、実際に主要ツールの定義ファイルを調べてみると、日本の現場で使われているサービスには大きな盲点がありました。

| ツール | 日本の主要SaaS（kintone, Chatwork, Backlog, freee, SmartHR, マネーフォワード, 楽天RMS, GMO-PG, PAY.JP, PayPay, さくらのクラウド, microCMS, Sansan, EC-CUBE 等 20種）の専用ルール |
|---|---|
| **Gitleaks**（デフォルト `gitleaks.toml`） | **0 / 20** |
| **TruffleHog**（全917ディテクター中） | **LINE Messaging API のみ**（LINE Notify はサービス終了済） |
| **GitHub Secret Scanning**（Partner Patterns） | **Backlog のみ** |

さらに、**マイナンバー（個人番号）** や **運転免許証番号** のような日本の法定個人情報については、正規表現だけのスキャナーでは **モジュラス11のチェックディジット検証** や **全角数字（`１２３４－５６７８－９０１２`）** に対応できません。

実際、このツールのテスト用ダミーキー24種を GitHub にプッシュした際、GitHub Push Protection が止めたのは `sk_live_` の2件だけ（しかも PAY.JP と KOMOJU を「Stripe API Key」と誤認）で、**kintone・Chatwork・Backlog・LINE・SmartHR・楽天RMS・さくらのクラウド・microCMS 等の残り22種はすべて素通り**しました。

そこで、既存の Gitleaks に1行で追加できる **`gitleaks-jp.toml`** と、チェックディジット検証・全角正規化まで行う完全オフラインの Rust 製単一バイナリ **[`jpleaks`](https://github.com/ronskii2/jpleaks)** を OSS（MIT / Apache-2.0）として公開しました。

---

## `jpleaks` でできること

リポジトリ：https://github.com/ronskii2/jpleaks

1. **既存 Gitleaks への即導入（`gitleaks-jp.toml`）**
   `[extend] useDefault = true` なので、AWS・GitHub・Stripe 等の既存ルールを保ったまま国内SaaSルールを追加できます。
2. **単一バイナリ・完全オフラインの CLI（約 2.6 MB）**
   外部通信・テレメトリはゼロ。社外秘リポジトリ、本番ログ、CSV/SQLダンプ、AIプロンプトにも安全に実行できます。
3. **アルゴリズム検証つきの日本PII検出（全角 `０-９` 対応）**
   - **マイナンバー**：12桁＋総務省告示モジュラス11検証（`--strict-pii` でCSV/ログ内のキーワードなし12桁も検出）
   - **運転免許証番号**：12桁＋全国51公安委員会コード＋11桁目モジュラス11検証
   - **基礎年金番号**：`XXXX-XXXXXX`
   - **JCBクレジットカード番号**：BIN `3528`–`3589`＋Luhn検証（浮動小数点 `0.355...` やテストカードは除外）
   - **法人番号**：モジュラス9検証（公開情報のため `--include-public-id` 指定時のみ有効）
4. **検出キーごとの具体的な無効化手順（日本語／英語）と公式URLを表示**
   セキュリティ専任者がいないチームでも「管理画面のどこでトークンを再発行すればよいか」がすぐ分かります。デフォルトで検出値の中央はマスク（`cJrA****oysX`）されるため、CIログからの二次漏洩も防げます。

### 出力例（`--lang ja`）

```text
[1] CRITICAL kintone-api-token — Cybozu kintone APIトークン
    場所:   <stdin>:1:21
    検出値: cJrA****oysX
    対処法: kintoneの「アプリの設定」→「カスタマイズ／サービス連携」→「APIトークン」から該当トークンを削除・再発行し、Git履歴からも除去してください。
    参考:   https://jp.cybozu.help/k/ja/app/api/api_token.html

[2] CRITICAL jp-my-number — マイナンバー（個人番号・チェックディジット検証済）
    場所:   <stdin>:2:8
    検出値: 111****118
    対処法: 特定個人情報（マイナンバー）の漏洩は個人情報保護委員会への報告義務対象です。直ちにファイル・Git履歴・ログから削除し、漏洩対応手順を実施してください。
    参考:   https://www.ppc.go.jp/legal/rouei/
```

---

## 実測ベンチマーク

### 1. 国内漏洩サンプル 11件＋誤検知トラップ 1件での比較

国内SaaSキー8種（kintone APIトークン／`X-Cybozu-Authorization`／Chatwork／Backlog URL／楽天RMS `ESA`ヘッダー／GMO-PG `shop_pass`／Yahoo! JAPAN AppID／SmartHR）＋全角マイナンバー（有効）＋運転免許証番号＋全角JCBカードに、**誤検知トラップ（チェックディジット不正のマイナンバー1件）**を混ぜて比較しました。

| ツール | 検出数 (11件中) | 不正マイナンバー誤検知 | 国内サービス固有 RuleID | チェックディジット・全角対応 |
|---|---:|---:|---|---|
| デフォルト `gitleaks` | 4 / 11 (36%) | 0 | 不可（`generic-api-key` のみ） | 非対応 |
| `gitleaks -c gitleaks-jp.toml` | 8 / 11 (73%) | 0 | 対応（国内SaaS/決済 8件すべて） | 非対応 |
| **`jpleaks`** | **11 / 11 (100%)** | **0** | **対応** | **対応** |

### 2. 実在する日本の OSS 5リポジトリでの速度・誤検知検証

「誤検知だらけで `git commit --no-verify` されるツール」にならないよう、日本の主要OSS 5リポジトリで実測しました。

| リポジトリ | ファイル数 | 行数 | 実行時間 | 誤検知 (FP) |
|---|---:|---:|---:|---:|
| `EC-CUBE/ec-cube`（隠しファイル含む） | 2,214 | 351,578 | 423 ms | **0** |
| `kintone/js-sdk` | 335 | 34,316 | 48 ms | **0** |
| `line/line-bot-sdk-nodejs` | 503 | 29,846 | 40 ms | **0** |
| `microcmsio/microcms-js-sdk` | 82 | 32,043 | 51 ms | **0** |
| `sacloud/iaas-api-go` | 496 | 161,898 | 147 ms | **0** |
| **合計** | **3,630** | **609,681** | **約 0.71 秒** | **0** |

さらに社内・個人の15リポジトリ（約200万行・7,442ファイル）での検証でも誤検知0件でした（検証中にJSON内の小数 `0.355...` がJCB番号に誤ヒットするエッジケースを発見し、即座に境界条件を修正しています）。

---

## 導入方法

### パターンA：既存の Gitleaks に1行で追加する

```sh
curl -sLO https://raw.githubusercontent.com/ronskii2/jpleaks/main/gitleaks-jp.toml
gitleaks detect --config gitleaks-jp.toml --source .
```

### パターンB：`jpleaks` 単体で使う（GitHub Releases / Cargo）

```sh
cargo install --git https://github.com/ronskii2/jpleaks

# リポジトリ全体をスキャン
jpleaks scan . --lang ja

# pre-commit：ステージ済み差分のみスキャン
jpleaks scan . --staged --lang ja

# Git の過去履歴を監査（後から消したキーも検出）
jpleaks scan . --git-history --lang ja

# ログ・CSVダンプ・AIプロンプトを標準入力からチェック
cat export.csv | jpleaks scan - --strict-pii --lang ja
```

### パターンC：GitHub Actions（SARIFで Security タブに統合）

```yaml
- uses: ronskii2/jpleaks@v0.1.0
  with:
    lang: ja
    sarif-file: jpleaks.sarif
```

リポジトリには [`llms.txt`](https://github.com/ronskii2/jpleaks/blob/main/llms.txt) と Agent Skill（`skills/jpleaks/SKILL.md`）も同梱しているので、Claude Code や Cursor にそのまま導入・監査を任せることもできます。

---

## 正直な限界と今後の予定

- **オフライン専用**のため、検出したキーが現在も生きているかどうかのオンライン検証は行いません。
- kintone や Chatwork のように**固有プレフィックスを持たないトークン**は、誤検知を防ぐため HTTP ヘッダー名や変数名・URL などの文脈と組み合わせて検出しています。

「この国内SaaSのトークン形式も追加してほしい」「このパターンが誤検知した」などの Issue / PR をぜひお待ちしております！

👉 https://github.com/ronskii2/jpleaks
