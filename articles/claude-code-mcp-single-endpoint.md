---
title: "Claude Code・CodexにMCPを10個繋ぐのをやめた話：1エンドポイントでfreee・Notion・スライド生成まで束ねる構成"
emoji: "🔌"
type: "tech"
topics: ["claudecode", "mcp", "codex", "freee", "ai"]
published: true
---

Claude Code や Codex で MCP（Model Context Protocol）を実務に組み込み始めると、だいたい次の 3 つでつまずきます。

1. **MCP サーバーが増えるほどコンテキストを食う。** GitHub・Notion・freee・画像生成・ブラウザ……と足していくと、ツール定義だけで毎回コンテキストウィンドウが膨らむ。
2. **設定とトークンが散らばる。** ローカルの `.mcp.json` や環境変数にサービスごとの API キーや OAuth 設定が増え、マシンを変えるたびにセットアップし直すことになる。
3. **「テキストの外」が出しにくい。** コードの調査や集計まではターミナルで完結しても、最終成果物が `.pptx` のスライドや図版、Excel グラフになると手作業に戻る。

これらの面倒を解消するため、自分が開発している AI 操作盤「[Yune](https://yune.jp)」側で **1 つの HTTP MCP エンドポイント（`https://yune.jp/mcp`）に外部連携と制作ツールを束ねる構成**を作りました。

この記事では、設計上の工夫（コンテキスト圧縮・OAuth 2.0 + DCR・日次予算上限）と、Claude Code / Codex からの具体的な使い方をまとめます。

---

## 全体の構成：なぜ「1エンドポイント集約」にしたか

クライアント（Claude Code / Codex）からは `https://yune.jp/mcp` を 1 つだけ登録します。裏側で Yune が 2 種類の機能を仲介します。

```text
Claude Code / Codex (Mac・Linux・Windows)
   │  Streamable HTTP (OAuth 2.0 + DCR / Bearer)
   ▼
https://yune.jp/mcp  (日次予算上限・利用ログ・権限ゲート)
   ├── 外部 OAuth コネクタ (14種: freee / Notion / GitHub / Stripe / Canva / Linear ...)
   ├── 制作・生成ツール (画像 / 動画 / .pptx スライド / Excel / 音声 / Web検索)
   └── プロジェクトストレージ (生成物・レポートをブラウザ・スマホからそのまま確認)
```

![Yune の MCP 連携画面（14外部サービスとカスタム MCP）](https://yune.jp/static/blog/claude-code-mcp/cover.jpg)

この構成にすることで、Mac・Windows・Linux 側に 10 個の MCP プロセスや認証トークンを置かずに済みます。MacBook と Linux サーバーのどちらから繋いでも、同じコネクタ・同じプロジェクトにそのままアクセスできます。

---

## 工夫した点①：スキーマのハイブリッド遅延ロード（約58KB → 約11KB）

MCP サーバーに 50 個以上のツールをそのまま `tools/list` で返すと、ツール定義 JSON だけで約 58KB になり、クライアントによっては読み込み上限やコンテキスト圧迫の原因になります。

Yune MCP では、ツール一覧を次の 2 層に分けました。

- **常時公開（約14ツール）：** プロジェクト操作・検索・コネクタ呼び出しなど、日常的に使うものだけ `tools/list` に載せる
- **オンデマンド取得（`yune_tools` / `yune_call`）：** 画像・動画・プレゼン・Excel などの重いスキーマは、必要になった時点でエージェントが `yune_tools(group=...)` / `yune_tools(tool=...)` で検索して取得し、`yune_call` で実行する

これで初期のスキーマサイズを **約 58KB → 約 11KB** まで圧縮できました。さらに専門的な手順（スライド構成のルールや Excel の数式チェックなど）は、プロンプトに常駐させず `skill` ツールでオンデマンド読み込み（約 600 トークン）にしています。

---

## 工夫した点②：OAuth 2.0 + DCR と「日次上限（円）」

CLI から有料の生成ツール（画像・動画・スライド等）を呼べるようにすると、一番怖いのはエージェントのループによる意図しない課金です。

そこで 2 つの仕組みを入れました。

1. **OAuth 2.0 + DCR（RFC 9728）対応：**
   `claude mcp add` の実行時にブラウザで承認画面が開き、その場で**1日あたりの上限金額（円）**を指定して接続できます。トークンを手動でコピペする必要はありません。
2. **キー単位のハードリミットと通知：**
   - 上限を `0円` にすれば、無料ツールと OAuth 連携のみに限定可能
   - 課金ツールが動くと、ツール名・消費額・当日累計が通知される
   - 不要になったキーは管理画面から即時失効（revoke）可能

---

## セットアップ（1コマンド）

### Claude Code

```sh
claude mcp add yune --transport http https://yune.jp/mcp
```

ブラウザで承認画面が開くので、日次上限を決めて許可するだけで完了です。手動キー（`プロフィール → API・MCP` で発行する `yk_...`）を使う場合は以下です。

```sh
claude mcp add --transport http yune https://yune.jp/mcp   --header "Authorization: Bearer yk_YOUR_KEY"
```

### Codex CLI

```sh
codex mcp add yune --url https://yune.jp/mcp
```

※接続自体と OAuth コネクタ・プロジェクト保存は無料です。画像・動画・スライド等の生成ツールを使った分だけ残高（100円〜）または月額枠から消費されます。Claude Code / Codex 自体の推論コストは既存契約のまま動き、Yune 側の枠は消費しません。

---

## 実務で効いている3つの使い方

### 1. Claude Code × freee × Notion で経理・事務の棚卸し

Yune 側で freee と Notion を OAuth 接続しておけば、Claude Code から `connector_tools` / `connector_call` 経由で直接データを引けます。

```text
今月の freee の未処理取引を一覧にして、
確認が必要なものだけ Notion の「経理メモ」ページにテーブルで追記して。
```

各サービスの MCP をローカルで個別設定する手間がなく、トークン更新も Yune 側の OAuth に任せられます。

### 2. リポジトリの調査から `.pptx` スライドまで一気通貫

コードベースや設計メモを Claude Code に読ませたあと、そのまま Yune MCP の `presentation_create` を呼ばせます。

```text
このリポジトリの新しい認証設計を整理して、
開発チーム向けの 8 枚スライド（.pptx）を作ってプロジェクトに保存して。
```

スライドは `.pptx`・PDF・各ページのプレビュー画像つきで生成されるため、レイアウト崩れもエージェント自身で確認しながらパッチ修正できます。

### 3. 記事・LP用の図版や画像をターミナルから直接生成

開発中にヒーロー画像や解説図が欲しくなったとき、ブラウザで別ツールを開かずにそのまま `image_create` を呼び出します。生成されたファイルは URL で返るので、そのままリポジトリの `static/` に `curl` で落として組み込めます。

---

## まとめ

MCP は便利ですが、サーバーを増やすほど「コンテキスト消費」「認証情報の分散」「課金リスク」が実務上のボトルネックになります。

- 1 つの HTTP エンドポイントに OAuth 連携（14種）と制作ツールを集約する
- `yune_tools` / `yune_call` でスキーマをオンデマンド化する
- OAuth 承認時・キー単位で日次予算上限（円）を強制する

この 3 点を押さえると、Claude Code や Codex をコード編集だけでなく「調査 → 業務サービス連携 → 資料・画像出力」まで一気に広げられます。

設定の詳細や、スマホからの Claude Code 運用・セキュリティチェックの方法は [Yune 公式サイト](https://yune.jp) および公式ブログ（[Claude Code・Codex に freee・Notion・スライド生成を1コマンドで追加する方法](https://yune.jp/blog/claude-code-mcp) / [スマホから操作する方法](https://yune.jp/blog/claude-code-smartphone)）にもまとめています。
