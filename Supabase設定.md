# Supabase ランキング設定

このゲームは、既存の `public.scores` テーブルを使います。テーブルは削除・作り直していません。確認した列は `id`、`created_at`、`player_name`、`score`、`max_combo` です。

## いまの接続設定

接続先URLとブラウザー用Publishable keyは、同じフォルダーの `supabase-config.js` に設定済みです。**Secret key / service_role keyは使っていません。** この設定ファイルは公開リポジトリに含まれるので、Publishable keyだけを置いてください。

## Supabase側の設定

Supabaseの `mochi-hyper` プロジェクトで、RLSが有効なこと、既存の `Allow public read scores` と `Allow public insert scores` ポリシーがあることを確認しました。読み取りポリシーはそのままです。既存の登録ポリシーを更新し、匿名登録で次の条件を検証するようにしました。

- 名前の前後の空白を除いて1〜16文字
- `score` が0以上
- `max_combo` が0以上

設定はSupabaseの **Database → Policies → scores → Allow public insert scores** で確認できます。反映済みのため、SQLを追加で実行する必要はありません。ポリシーを自分で設定し直す場合は、既存の登録ポリシーを編集し、`WITH CHECK` を次の条件にします。

```sql
char_length(btrim(player_name)) between 1 and 16
and score >= 0
and max_combo >= 0
```

公開ランキングなので、誰でも記録を閲覧・追加できます。テーブルの削除、ポリシーの重複作成、Secret keyの利用は不要です。

## 公開サイトに反映する

1. `index.html`、`game.js`、`supabase-config.js` と、ゲームの `style.css`・`assets` フォルダーをGitHubリポジトリのルートに置きます。
2. GitHub Pagesのデプロイ完了後、公開URLでゲームを開きます。
3. プレイしてゲームオーバー画面で名前を入力し、保存ボタンを押します。ランキング欄に記録が表示されたら接続完了です。

保存に失敗してもゲームは遊べます。失敗する場合は、Project URL、Publishable key、テーブル名、RLSポリシーを確認してください。