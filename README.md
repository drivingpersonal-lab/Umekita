# umekita-pds-diagnosis

うめきた大阪ペーパードライバースクールのコース診断ウィジェット。
6つの質問に答えると、10 / 20 / 30 時限の中からおすすめコースを提案します。

## このテンプレートの使い方（GitHub Pages で公開する手順）

1. GitHub 画面右上の **「Use this template」** から新しいリポジトリを作成
   - Repository visibility は **Public** を選択（無料プランで GitHub Pages を使う場合に必要）
2. 必要に応じて `index.html` の質問内容・コース価格・問い合わせ先 URL を編集
3. GitHub Pages を有効化
   - 作成したリポジトリの **Settings** → **Pages** を開く
   - **Source** で「Deploy from a branch」を選択
   - **Branch** を `main` / `/ (root)` に設定して **Save**
4. 数十秒待つと `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます

バックエンド不要・静的ファイルのみで動作します。データベースやビルド手順はありません。

## ファイル構成

| ファイル | 役割 |
| --- | --- |
| `index.html` | 診断ウィジェット本体（ルートで配信） |

## ローカルプレビュー

任意の静的サーバーで `index.html` を開くだけで動作します。

```sh
# 例: Python に同梱の簡易サーバー
python3 -m http.server 8000
# → http://localhost:8000/
```

## カスタマイズ

`index.html` の以下を編集すると、別スクール向けにも流用できます。

- **質問と配点** — `QS` 配列
- **コース判定ロジック** — スコア閾値とコース名・価格
- **問い合わせ先** — 「お申し込みフォーム」「LINE で相談」ボタンの `href`
- **見出し・ヘッダー** — スクール名やキャッチコピー
