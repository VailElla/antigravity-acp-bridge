<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <strong>日本語</strong> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# Antigravity ACP bridge

OpenAI Responsesに対応するクライアントと既存のGoogle Antigravity ACPインストールの間のローカルアダプター。独立したプロジェクトであり、GoogleまたはOpenAIの公式製品ではない。あなたは上流の実行ファイル、自分自身の認証ログイン、ローカルで生成されたブリッジトークンを提供する。このリポジトリには実行ファイル、アカウント認証情報、サブスクリプション、またはプライベート設定は一切含まれていない。

```text
Codex / Responses client -> loopback HTTP bridge -> isolated agy ACP -> upstream
                                  |
                                  +-> client-side tool requests (when enabled)
```

このブリッジはストリーミングおよび非ストリーミングのResponseリクエスト、モデル一覧、クライアント側ツール呼び出し、画像重複排除、コンテキスト圧縮をサポートする。ACPのテキスト予算を超えた場合、最初のタスク、最新のユーザーメッセージおよび最近の履歴を優先し、省略されたコンテンツをマークする。それは、無音で破棄する代わりに、サイズが大きすぎる最新のユーザーメッセージを拒否する。また、特定のACP中断を認識し、既存の締め切り内で一度再試行できる。遅いストリーミングリクエストに対しては、`response.in_progress`イベントを発行し、互換性のあるクライアントを接続状態に保つ。これらのイベントは、アップストリームの進行状況を保証するものではない。

## セキュリティ境界

- HTTPリスナーはループバックアドレスのみを受け付け、モデルエンドポイントにはベアラトークンが必要です。そのトークンを持つ他のプロセスはそれを使用できます。
- 期待されるSHA-512は設定済みの`agy`実行ファイルを固定します。ハッシュはファイルが指定のダイジェストと一致することだけを確認します。設定前に、信頼できるソースを使用して実行ファイルとダイジェストを確認してください。
- ACPランタイムは隔離されています。ネイティブACPツールは無効化され、権限要求はキャンセルされ、ネイティブツール呼び出しの更新は要求を中止します。クライアントサイドツールは、クライアント自身の権限の下でも引き続き実行できます。
- アカウント、レート制限、可用性、地域アクセス、利用可否は上流プロバイダによって決定されます。このプロジェクトはそれらを保証できません。

リモートアクセスを有効にする前に、[セキュリティノート](docs/security.md)およびオプションの[SSHおよびネットワーク設計](docs/ssh-and-network.md)を参照してください。

## クイックスタート

要件：Python 3.9以降、動作するAntigravity ACP実行ファイル、および認可されたネイティブログイン。モデルIDは、あなたの上流アカウントから提供されている場合にのみ利用可能です。ブリッジにはPythonパッケージは不要です。

1. アップストリームバイナリを確認し、信頼できるソースから期待される SHA-512 を取得する。次に、**新しい**プライベートディレクトリを作成する（既存のパスは決して上書きされない）：

   ```sh
   python3 bootstrap.py --agy /path/to/verified/agy \
     --sha512 YOUR_VERIFIED_SHA512 --client-version YOUR_CLIENT_VERSION
   ```

Windowsでは、PowerShellで`py -3`と`agy.exe`のパスを使って同等のコマンドを実行します。新しい場所を選択するには、`--root /path/to/new-dir`を追加します。スクリプトは設定パスを出力しますが、生成されたトークンは決して出力しません。

2. そのパスを使ってブリッジを検証し、起動します：

   ```sh
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json --check-only
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json
   ```

空白を含むパスは引用符で囲んでください。デフォルトのURLは `http://127.0.0.1:18045` です。`GET /health` は認証されていませんが、`/v1/models` および `/v1/responses` には `auth_token.txt` のトークンが必要です。設定ディレクトリはプライベートに保ちます。

3. `http://127.0.0.1:18045/v1` と bearer token を使用して Responses クライアントを接続する。隔離された Codex の例は [docs/codex.md](docs/codex.md) にあります。オプションの CC Switch ヘルパーはローカルプロバイダーデータを変更できます。その有効化コマンドを使用する前に、設定を確認しバックアップしてください。

## テスト

```sh
python3 -B -m unittest -v test_bootstrap.py test_antigravity_acp_bridge.py
```

テストでは、mock ACP実行ファイルとループバック HTTPサーバーを使用する。upstreamログインは不要である。Windowsでは`py -3 -B -m unittest ...`を使用する。オプションのルーターガードには、そのディレクトリ内で記述された、別個の隔離されたテストスイートがある。

## 制限

このアダプターはサブセット実装であり、完全な Responses API ではありません。モデルの利用可能性および ACP の動作は変更される可能性があります。画像履歴は 20 MiB の制限内で重複を除去し、除外された画像はコンテキスト内でマークされます。リクエストボディは 64 MiB に制限されています。長文の履歴は送信前に短縮されるため、古い詳細については新しい要約やファイル参照が必要になる場合があります。メモリ内の `previous_response_id` キャッシュはプロセスローカルであり、再起動後も保持されません。

上流のACP実行ファイルとこのブリッジには、本番運用サポートの保証は付いていません。既存のインストールと統合する前に、変更内容を確認し、ローカルファイルを保護し、別のワークスペースを使用してください。
