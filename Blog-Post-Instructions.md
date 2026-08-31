# Blog Post Instructions / ブログ投稿手順

1. Open the [blog submission form](https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/issues/new?template=3_blog_post.yml).
   ブログ投稿フォームを開きます。
2. Leave the prefilled issue title and enter the article title, date, language, and Markdown body.
   Issue の仮タイトルはそのままにし、フォーム内の記事タイトル・日付・言語・本文を入力します。
3. Optionally choose a URL slug and drag images into the body.
   必要に応じて URL スラッグを指定し、画像を本文欄へドラッグ&ドロップします。
4. Submit, then follow the bot's PR link for review. If generation fails, read the comment and workflow log before editing the issue to retry.
   送信後、bot が案内する PR でレビューを受けます。失敗時はコメントとログを確認し、入力を修正して再保存します。

The complete, versioned [blog submission guide](https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/blob/main/docs/blog-submission.md)
is the source for input rules, image processing, generated paths, and maintainer steps.
詳細な入力ルール・画像処理・保存先・管理者向け手順は、このガイドを参照してください。

- **Public before publication:** issues, attachments, and PRs are public. Do not submit private or embargoed content.
  **公開範囲:** サイト掲載前でも Issue・添付画像・PR は公開されます。非公開情報や解禁前の内容は投稿しないでください。
- **Date:** use a real `YYYY-MM-DD` date. It sets the displayed date and date-based URL; a future date also delays visibility until that date in Japan time and a successful deployment.
  **日付:** 実在する日付を入力します。表示日付と URL に使われ、未来の日付なら、その日（日本時間）以降の正常なデプロイまで表示されません。
- **Body:** use Markdown, not arbitrary HTML or Liquid. Submit an X post as a URL; a maintainer can add its embed include in the source later.
  **本文:** Markdown を使います。任意の HTML・Liquid は使えません。X 投稿は URL を貼り、埋め込みは管理者がソース側で追加します。
- **Author:** the submitting GitHub account is used, with a link to its GitHub profile.
  **投稿者:** 送信した GitHub アカウントが使われ、GitHub プロフィールにリンクされます。
- **Publication:** submission creates a review PR. Merge, successful site checks/deployment, and an eligible article date are required before the post appears.
  **掲載:** 投稿だけでは公開されません。レビュー・マージ・サイト検証とデプロイの成功に加え、記事日付を迎えている必要があります。

[Submission workflow logs](https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/actions/workflows/blog-post-submission.yml)
· [Pull requests](https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/pulls)
