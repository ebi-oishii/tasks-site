# tasks-site

iOS アプリ「tasks.」の GitHub Pages 公開サイトです。meishido-site と同じ Jekyll パターン。

## 公開 URL（GitHub Pages 有効化後）

| ページ | URL |
| --- | --- |
| トップ | `https://ebi-oishii.github.io/tasks-site/` |
| サポート | `https://ebi-oishii.github.io/tasks-site/support/` |
| プライバシー | `https://ebi-oishii.github.io/tasks-site/privacy/` |
| 利用規約 | `https://ebi-oishii.github.io/tasks-site/terms/` |
| 免責事項 | `https://ebi-oishii.github.io/tasks-site/disclaimer/` |
| ライセンス | `https://ebi-oishii.github.io/tasks-site/licenses/` |

App Store Connect には **プライバシー** と **サポート** の URL を登録します。

## GitHub Pages 有効化

1. リポジトリ → **Settings** → **Pages**
2. **Build and deployment** → **Source** を `Deploy from a branch`
3. **Branch** を `main` / `/ (root)` にして **Save**
4. 数分待って上記 URL を確認

## meishido-site との違い

tasks. は**通信を一切行わず、収集する情報が無い**ため、構成が一部異なります。

- **特定商取引法に基づく表記なし** — 無料でアプリ内課金が無いため、対象となる取引がない
- **app-ads.txt なし** — 広告を出さない
- プライバシーポリシーは「収集しない」ことの明示が主内容

## ライセンス表示の更新

`licenses.md` はアプリの依存関係から生成しています。依存を足したり上げたりしたら作り直してください。

```bash
cd <tasks リポジトリ>/app
npm ls --omit=dev --all --json > /tmp/tree.json   # exit 1 でも JSON は出る
```

各パッケージの `package.json` の `license` と `LICENSE` ファイル冒頭の著作権表示を集め、ライセンス種別ごとにまとめています。**実際にアプリへ組み込まれるのは一部ですが、過不足なく表示するため全件を掲載**しています。

## サポート窓口

- `ebi.apps.support@gmail.com`

## メンテナンス

- 情報を変更したら、該当 `.md` の **最終更新日** と本文を更新する
- 利用者への影響がある変更は **制定日 / 最終改定日** も更新する
- 更新後は公開 URL を確認する
