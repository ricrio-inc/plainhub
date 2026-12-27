> **[plainhub.dev](https://plainhub.dev)** — PlainHub を試す | [English](../FAQ.md)

# PlainHub FAQ — よくある質問とトラブルシューティング

PlainHub（GitHubオンラインエディタ）のよくある質問と回答。

---

## 一般的な質問

### PlainHub とは何ですか？

PlainHub は、GitHub リポジトリのファイルをブラウザで直接編集・保存できるオンラインテキストエディタです。AI パネルを内蔵し、自然言語でファイル操作や GitHub Issues の管理が可能です。

### 無料で使えますか？

はい。個人・チーム・組織、どなたも無料です。SSOや自社サーバーでの運用など、標準にない仕組みが必要な場合は、ご要望に合わせたカスタマイズ導入をご相談いただけます。

[plainhub.dev](https://plainhub.dev) にアクセスして GitHub でサインインするだけです。詳しくは[料金のページ](https://plainhub.dev/ja/pricing)をご覧ください。

### データはどこに保存されますか？

ファイルは、あなた自身の GitHub リポジトリに保存されます。PlainHub はファイルを保存しません（PlainHub が記録する情報は[プライバシーポリシー](https://plainhub.dev/ja/privacy)にあります）。PlainHub をやめても、データは GitHub にそのまま残ります。

### GitHub アカウントが必要ですか？

試すだけなら要りません。[app.plainhub.dev/?guest=1](https://app.plainhub.dev/?guest=1) から、サインインせずに試せます。自分の GitHub リポジトリに保存するには、GitHub アカウントが必要です。無料の GitHub アカウントで問題ありません。

### github.dev との違いは何ですか？

github.dev はフル機能のコードエディタで、コーディングセッションに最適です。PlainHub は GitHub をバックエンドにしたメモ帳で、通常のテキストエディタのような操作を行うことが可能です。用途が異なるツールです。

### 他のクラウドエディタとの違いは？

PlainHub はデータが自分の GitHub リポジトリに保存されるため、ベンダーロックインがありません。Git 標準形式なので、いつでも他のツールに移行できます。

---

## サインイン・認証

### サインインできません

- ブラウザのポップアップブロッカーが GitHub OAuth をブロックしている可能性があります
- ブラウザの Cookie と localStorage が有効になっているか確認してください
- シークレットウィンドウで試してみてください

### PAT（Personal Access Token）はどこで取得できますか？

GitHub → Settings → Developer settings → Personal access tokens → Generate new token で取得できます。スコープは `repo` が必要です。

### トークンはどこに保存されますか？

- **Web UI**: サインインは GitHub App で行います。短い期間のトークンはブラウザの localStorage に、それを更新する長い期間の鍵は、スクリプトから読めず PlainHub のサインインの窓口にだけ送られる Cookie に保存されます
- **CLI / MCP Server**: `~/.config/plainhub/token` に保存されます（パーミッション 0600）

---

## エディタ

### ファイルが保存できません

- GitHub の認証トークンが有効か確認してください
- リポジトリへの書き込み権限があるか確認してください
- ネットワーク接続を確認してください

### 大きなファイルを編集できますか？

はい、PlainHub は数万行の超ロングファイルでもサクサク編集できます。CodeMirror エンジンにより、他のオンラインエディタでは表示しづらいサイズのファイルも快適に操作可能です。

### Visual モード（WYSIWYG）で表示が崩れます

一部の複雑な Markdown 構文は Visual モードで完全に再現できない場合があります。Code モードに切り替えて編集し、Preview モードで確認することをお勧めします。

### 画像を貼り付けるには？

Ctrl+V（Mac: Cmd+V）でクリップボードのスクリーンショットを直接貼り付けできます。画像は自動的に GitHub リポジトリにアップロードされ、Markdown の画像リンクが挿入されます。

---

## 同期・競合

### 「Conflict」と表示されました

別のデバイスや別のユーザーが同じファイルを編集した場合に発生します。PlainHub は競合解決ダイアログを表示するので、どちらの変更を採用するか選択できます。

### 保存したのにファイルが更新されていません

- ブラウザのキャッシュが原因の場合があります。Ctrl+Shift+R でハードリロードしてください
- GitHub API の遅延の場合があります。数秒待ってから再度確認してください

---

## AI パネル

### AI パネルを使うには何が必要ですか？

使い方は2通りあります。

- **自分の Anthropic API キー**（BYOK: Bring Your Own Key）— 設定画面から API キーを入力します。
- **自分の PC の Claude Code** — API キーは要りません。Claude のサブスクリプションを使います。[Your agent](YOUR_AGENT.md) をご覧ください。

### どのモデルが使えますか？

自分の API キーで使う時は、Claude Haiku 5.5（デフォルト）、Haiku 4.5、Sonnet 5.6、Opus 5.6 から選べます。入力欄の下か設定画面で、ワンクリックで切り替えられます。

### API の利用料金はかかりますか？

自分の Anthropic API キーを使う場合は、Anthropic の API 利用料金がかかります。自分の Claude Code をつなぐ場合は API キーは要らず、Claude のサブスクリプションを使います。PlainHub 自体は、どなたも無料です。

---

## CLI / MCP Server

### CLI と MCP サーバーのどちらを使えばよいですか？

CLI は、人やシェルを使える AI が使います。MCP サーバーを使うと、シェルを使えない AI ツールからも同じ操作を決まった形で呼び出せます。台帳の操作はどちらも同じコード（`cli/src/ledger.js`）で動きます。

### CLI がインストールできません

Node.js 18 以上が必要です。`node --version` でバージョンを確認してください。

### MCP Server が認識されません

1. `which plainhub-mcp` でインストールを確認
2. Claude Code / Cursor を再起動
3. 設定ファイルの JSON 構文を確認

### `plainhub auth --from-gh` が失敗します

gh CLI がインストールされていて、ログイン済みであることを確認してください。`gh auth status` で確認できます。
