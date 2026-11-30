# FRAME QUIZ — 3形式共通ランキング（Cloudflare Worker v3）

## 何が必要か

- 公開ゲーム: [FRAME QUIZ](https://fujiharayoshiyasu.github.io/structure-play/apps/frame-quiz/)
- GitHub Pagesでゲームの画面を表示
- Cloudflare Worker `frame-quiz-api` が出題・採点・全端末共通ランキングを管理
- D1 `frame-quiz-rankings` の既存テーブルを使用（既存の片持ちの順位は維持）
- 更新するコード: [cloudflare-worker-v3.js](https://github.com/FujiharaYoshiyasu/structure-play/blob/main/apps/frame-quiz/cloudflare-worker-v3.js)

**GitHubでWorkerのソースファイルを更新・追加しただけでは、Cloudflare上のWorkerは変わりません。次の操作が必須です。**

## Cloudflare側への反映手順（既存ランキングを保持）

1. [Cloudflare Dashboard](https://dash.cloudflare.com/) にログイン
2. **Workers & Pages** → **frame-quiz-api** → **Edit code**（コード編集画面）
3. 既存のWorkerコードを別ファイルにバックアップ
4. 上記の **cloudflare-worker-v3.js** をGitHubで開き、**Raw** からコード全体をコピーして、Cloudflareの `worker.js` 内容と差し替え
5. **Deploy** をクリック
6. Workerの **Bindings** に既存のD1 `frame-quiz-rankings` が **`DB`** として紐づいていることを確認。**既存DBやテーブルは削除しない。**
7. [ヘルスチェック](https://frame-quiz-api.y-fujihara.workers.dev/health) を開き、下記を確認

```json
{
  "ok": true,
  "database": "connected",
  "table": "ready",
  "version": 3,
  "categories": ["cantilever", "simple", "threepin"]
}
```

8. 必要に応じて下記リンクでカテゴリーごとのJSONを確認。
   - [片持ち](https://frame-quiz-api.y-fujihara.workers.dev/rankings?category=cantilever)
   - [単純](https://frame-quiz-api.y-fujihara.workers.dev/rankings?category=simple)
   - [3ピン](https://frame-quiz-api.y-fujihara.workers.dev/rankings?category=threepin)
9. ブラウザで[FRAME QUIZ](https://fujiharayoshiyasu.github.io/structure-play/apps/frame-quiz/)を再読み込み。3つのタブを切り替えて結果を確認する。学生が全問正解すると各部門の記録がD1に保存される。

## 既存アプリとの整合性

Worker v3ではゲーム現行版と同じ `PortalEngine` を使用するため、次の出題に対応：

- 単純ラーメン：左右ピン＋ローラー、左右支点高低差
- 3ピンラーメン：左右ピン、梁中央E・左柱頭B・右柱頭Cのヒンジ、左右支点高低差
- 集中荷重・等分布荷重・モーメント荷重（各1〜3個、組み合わせを含む）

既存の片持ちラーメンの出題・採点部分は維持され、ランキングはD1の `category` 列で部門別に取得・表示する。各回の正解はサーバー内に保存され、解答時にサーバーで採点する。未解答のスキップや不正解は連続正解をリセットする。

## 注意点

- v3ソースをGitHubに用意することと、Cloudflare Workerへ実際にDeployすることは別。
- リアルタイムのWorker環境への切替は上記 `/health` の `version:3` で確認する。デプロイ前は単純・3ピンの記録はブラウザ内のみの暫定保存。
- ローカル（ブラウザ内）の暫定順位はサーバー検証していないためD1へ自動移行しない。
- 新しい部門は初期状態で記録0件（`rankings: []`）でも正常。
- 学生はニックネームを利用する（ランキングで公開される）。既存のD1テーブルやランキングデータを初期化しない。
