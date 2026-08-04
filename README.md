# umekita-pds-diagnosis

うめきた大阪ペーパードライバースクールのコース診断ウィジェット。
5つの質問に答えると、13種類のコースの中からおすすめプランを提案します。料金は表示しません。

GitHub Pages で公開: https://drivingpersonal-lab.github.io/Umekita/

## ファイル構成

| ファイル | 役割 |
| --- | --- |
| `index.html` | 診断ウィジェット本体（ルートで配信、CSS/JS込みの単一ファイル） |

バックエンド不要・静的ファイルのみで動作します。データベースやビルド手順はありません。

## ローカルプレビュー

任意の静的サーバーで `index.html` を開くだけで動作します。

```sh
# 例: Python に同梱の簡易サーバー
python3 -m http.server 8000
# → http://localhost:8000/
```

## カスタマイズ

`index.html` 内の `<script>` を編集すると質問・コース・診断ロジックを変更できます。

- **質問と選択肢** — `DEFAULT_QUESTIONS` 配列
- **コース内容** — `DEFAULT_COURSES` オブジェクト
- **診断ルール(どの回答でどのコースになるか)** — `DEFAULT_RULES` 配列

`SHEET_CSV_URLS` にGoogleスプレッドシートの公開CSV URLを設定すると、質問・コース・診断ルールをスプレッドシート側で管理する運用に切り替えられます(現在は空欄のため、上記のハードコードされた内容がそのまま使われます)。
