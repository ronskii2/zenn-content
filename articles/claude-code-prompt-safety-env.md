---
title: "Claude Code・CodexでAPIキーをプロンプトに貼らない運用：permissions.deny＋隔離入力（request_sec"
emoji: "🔐"
type: "tech"
topics: ["claudecode", "codex", "security", "mcp", "ai"]
published: true
---

Claude Code や Codex を自律的に回していると、途中で API キーや外部サービスのトークンが必要になる場面が必ず出てきます。

このとき、秘密情報が LLM のコンテキストに漏れる経路は実は **2 つ** あります。

1. **エージェントが読む経路：** プロジェクト内の `.env` や鍵ファイルを `Read` / `cat` で読み込んでしまう
2. **人間が貼る経路：** 「`STRIPE_API_KEY` を設定して」と頼まれた流れで、チャット欄にそのまま平文のキーを貼ってしまい、会話履歴と API ログに永久に残る

`permissions.deny` で経路①を塞ぐ記事は多くありますが、経路②（**作業中に新しいキーを安全に渡す UI**）は 2026 年末時点でも Claude Code・Claude Desktop・Codex CLI のいずれにも標準搭載されていません。

この記事では、経路①と経路②の両方を閉じる現実的な運用（`permissions.deny` ＋ [Yune](https://yune.jp) の `request_secret` ＋ OAuth / クラウド LLM 切り分け）をまとめます。

---

## まず整理：4つの運用パターンの違い

| アプローチ | チャット履歴への露出 | `.env` 直読みの遮断 | スマホ・外出先からの入力 | 導入コスト |
|---|---|---|---|---|
| そのまま `.env` を置く | 貼れば残る | なし | SSH 等が必要 | 最小 |
| `permissions.deny` のみ | 貼れば残る | あり | 入力手段は別で必要 | 小 |
| 1Password CLI / `summon` 等 | なし | あり（実行時注入） | 各マシンでの設定が必要 | 中〜大 |
| `permissions.deny` ＋ Yune `request_secret` | **なし（閉じた入力欄 → 直接 `.env`）** | あり（併用） | **ブラウザ・スマホからそのまま入力** | 小（1コマンド） |

> **前提として正直に書いておくと：** `request_secret` 単体では「ファイルに書き込まれた `.env` を後からエージェントが `cat` で読む」ことまでは止められません。そのため、**読み取り遮断（`permissions.deny`）と入力隔離（`request_secret`）は必ずセットで組む**のがポイントです。

---

## 1. 読み取り側を閉じる（`~/.claude/settings.json`）

まずはエージェントが `.env` や秘密鍵を直接コンテキストに吸い上げないよう、グローバル設定またはプロジェクト設定に `deny` ルールを入れておきます。

```json
{
  "permissions": {
    "deny": [
      "Read(.env)",
      "Read(.env.*)",
      "Read(**/*.pem)",
      "Read(**/*.key)",
      "Bash(cat *.env*)"
    ]
  }
}
```

こうしておけば、バックエンドやテストランナーは通常どおり環境変数として `.env` を読み込める一方、モデルが平文を `Read` して会話文脈に載せる事故を抑えられます。

---

## 2. 入力側を隔離する：`request_secret` の仕組み

自分が開発している AI 操作盤「[Yune](https://yune.jp)」のブリッジ接続（Mac・Linux・Windows 対応、接続は無料）上で動く Claude Code / Codex セッションには、**`request_secret`** という MCP ツールを用意しています。

データの流れは次のとおりです。

```text
エージェント: request_secret(name="STRIPE_API_KEY", path=".env", purpose="決済テスト用")
   │
   ▼  ※エージェントは待機。値には一切触れない
Yune UI（ブラウザ / スマホ）: 閉じたパスワード入力欄を表示
   │
   ▼  ※Yune サーバー側には値を保存しない
対象マシンのブリッジ → .env ファイルへ直接書き込み
   │
   ▼
エージェントへ返る内容: "STRIPE_API_KEY added in .env. Never print the value."
```

![Yune のマシンセキュリティ画面（.env の外部送信検知・権限レベル・耐量子暗号）](https://yune.jp/static/blog/claude-code-prompt-safety/cover.jpg)

ポイントは 3 つです。

- **モデルに返るのは「パスと変数名」だけ：** 値の文字列はプロンプトにもツール結果にも会話ログにも残りません。
- **外出先・スマホからも安全に渡せる：** 移動中にスマホから Claude Code を回していて新しいトークンが必要になっても、チャットに貼らず専用フィールドから直接対象マシンの `.env` へ書き込めます。
- **ブリッジは 1 コマンド・無料（0 円）：** 手元の Claude Code・Codex の契約のまま接続でき、Yune 側の利用枠は消費しません。

```sh
curl -fsSL https://yune.jp/bridge.sh | sh
```

---

## 3. そもそもローカルに鍵を置かない 2 つの切り分け

運用をさらに軽くするには、「ローカルの `.env` に鍵を持たなくて済む作業」を外へ逃がすのも効きます。

### ① 外部 SaaS は OAuth 経由にまとめる

GitHub・Notion・freee・Stripe・Canva など 14 種類のサービスは、[Yune MCP](https://yune.jp/blog/claude-code-mcp) の OAuth コネクタとして接続できます。ローカルの `.env` や `.mcp.json` にサービスごとの個人トークンを平文で並べる必要がなくなり、トークンの失効・管理も 1 箇所で済みます。

### ② ローカル不要な作業はクラウド LLM 側へ切り替える

調査、比較表づくり、文章の校正、画像・動画・スライド生成など「手元のリポジトリや `.env` に触る必要がない作業」は、同じ Yune の画面からオンラインのクラウドエージェントへ切り替えられます。

Claude・GPT・Gemini・Kimi を含む 100 以上のモデルを日本円（従量課金 100 円〜／月額 580 円〜）で切り替えられるため、機密ファイルのあるローカル環境を触る回数自体を減らせます。各モデルの比較や検証は [Yune モデル比較](https://yune.jp/compare) や [アリーナ](https://yune.jp/arena)、無料の [日本語文章チェック](https://yune.jp/tools/kousei) でも確認できます。

---

## まとめ

Claude Code・Codex の秘密情報管理は、次の 3 層で組むと自律運用（YOLO 寄りの設定を含む）でも事故が激減します。

1. **読む経路を塞ぐ：** `permissions.deny` で `.env*` や `*.key` の直接読み取りを禁止する
2. **渡す経路を隔離する：** `request_secret` でチャット欄を経由せず対象マシンの `.env` へ直接書く
3. **鍵の総数を減らす：** 外部サービスは OAuth MCP に寄せ、ローカル不要なタスクはクラウド LLM 側で処理する

詳しい設定や、接続マシンの自動脆弱性チェック・耐量子暗号（`X25519MLKEM768`）対応については、公式ブログの記事（[Claude Code・Codex で API キーをプロンプトに貼らない方法](https://yune.jp/blog/claude-code-prompt-safety) / [サーバーとマシンの脆弱性チェック](https://yune.jp/blog/claude-code-security-check)）にもまとめています。
