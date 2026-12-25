# AI生成フォーム

複数の画像・動画・音声生成サービスをローカルのComfyUIや各サービスAPIから使うフォームです。配布物はGitHubの[Releases](https://github.com/magatamaa/ai-generation-form/releases)から取得できます。

## 配布ファイル

- `ai-generation-form.html`：Webフォーム本体
- `nai-tag-dict.js`：NovelAI／Illustriousのタグ候補辞書。HTMLと同じフォルダーに置いてください
- `version.json`：Webフォームとアプリ版の更新情報・SHA-256
- `AI-Form-App.exe`：WebView2アプリ版。Webフォームとは別のバージョンです

Web版はHTMLとタグ辞書を同じフォルダーに置いてHTMLを開きます。アプリ版の実行ファイルはこのリポジトリではバイナリ配布のみで、ビルド元コードは含まれていません。

## ファイルの確認

ダウンロード後、PowerShellで配布メタデータと照合できます。

```powershell
Get-FileHash .\ai-generation-form.html -Algorithm SHA256
Get-FileHash .\nai-tag-dict.js -Algorithm SHA256
```

表示されたハッシュを同じリリースの`version.json`と比較してください。

## データと通信

- フォーム設定、ワークフロー、プロンプト、履歴はブラウザーの`localStorage`に保存されます。
- 設定画面からフォームデータをJSONへ書き出し、別のブラウザーへ読み込めます。バックアップには生成ファイル本体を含めません。NovelAI APIトークンも含めず、復元先に保存済みのトークンを維持します。
- H3などのComfyUI API通信は設定したComfyUIアドレスへ送信します。
- 日本語翻訳を有効にした場合は日本語部分をGoogle翻訳へ送り、Googleに接続できない場合はMyMemoryへ再送します。翻訳を無効にすると自動翻訳への送信を止められます。
- Danbooruのタグ候補とCivitaiのLoRA情報取得では各サービスへ検索語やLoRAファイル名を送信します。
- NovelAI APIトークンはブラウザーの`localStorage`に保存され、フォームのバックアップには含まれません。

## 更新と開発

Web版の変更は`ai-generation-form.html`と`version.json`へ反映します。新しいバージョンのWebフォーム、辞書、バージョン情報を同じGitHub Releaseに添付すると、アプリ版の更新確認でもWebフォームを取得できます。アプリ版の更新がないリリースでは、アプリ実行ファイルのバージョンとハッシュを維持します。

フォームは複数のインラインスクリプトを含むHTMLです。変更時は各フォームタブ、ComfyUI連携、NovelAI連携、履歴復元、バックアップ入出力を確認してください。外部サービスの利用条件やAPI仕様が変わる可能性があるため、通信先・CORS・モデルやカスタムノードとの互換性は実環境で確認してください。
