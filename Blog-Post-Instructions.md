# Blog Post Instructions / ブログ投稿手順

このページは GitHub Wiki 用の案内文としても使えるように作成しています。  
This page is also written so it can be copied to GitHub Wiki.

## Quick Links / よく使うリンク

- Blog post submission form (direct): <https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/issues/new?template=3_blog_post.yml>
- Issue template chooser: <https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/issues/new/choose>
- Open blog submission issues: <https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/issues?q=is%3Aissue+is%3Aopen+label%3Ablog-post>
- Blog submission workflow runs: <https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/actions/workflows/blog-post-submission.yml>
- Pull requests: <https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/pulls>
- Published site: <https://kenji-fukushima-lab.github.io/>

## For Lab Members / ラボメンバー向け

1. Open the submission form (`📝 Blog post submission`) from the link above.
2. In the issue header, fill `Add a title` (issue management only).
3. Fill these form fields:
   - `記事タイトル / Post Title`
   - `記事日付 / Article Date (YYYY-MM-DD)`
   - `言語 / Language`
   - `URLスラッグ / URL Slug（英数字とハイフン、任意 / optional）`
   - `本文 / Body (Markdown)`
   - `確認事項 / Confirmation`
4. If you need images, drag and drop them into `本文 / Body (Markdown)`.
5. Submit the issue.

### Field Notes / 入力時の注意

- `Add a title` is only for issue tracking.  
  `Add a title` は Issue 管理用です。
- The real blog title comes from `記事タイトル / Post Title`.  
  記事タイトルは `記事タイトル / Post Title` が使われます。
- `記事日付 / Article Date (YYYY-MM-DD)` is the date displayed on the article page, not the publication timing.  
  `記事日付 / Article Date` は記事ページに表示される日付で、公開タイミングそのものではありません。
- Author is auto-generated from GitHub username (no input field required).  
  投稿者は GitHub ユーザー名から自動生成されます（入力欄はありません）。
- Example author format: `<a href="https://github.com/kfuku52">kfuku52</a> (Kenji Fukushima)`.

### What Happens After Submission / 投稿後の自動処理

- A pull request is created automatically from your issue.
- GitHub attachments in the body are downloaded to `assets/img/posts/`.
- Markdown image links are rewritten to local paths.
- Publication happens only after maintainer review and merge.

Generated paths:

- Post markdown: `_posts/<lang>/YYYY-MM-DD-<slug>.md`
- Image assets: `assets/img/posts/YYYY-MM-DD_<slug>_issue<no>_<index>.<ext>`

## For Maintainer / 管理者向け

1. Review the auto-generated pull request.
2. Confirm front matter values (`title`, `date`, `author`) and post path.
3. Confirm downloaded images, display, and publication rights.
4. Approve and merge when ready.
