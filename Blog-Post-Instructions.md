# Blog Post Instructions / ブログ投稿手順

## Quick Links / よく使うリンク

- Blog post submission form (direct): <https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/issues/new?template=3_blog_post.yml>
- Blog submission workflow runs: <https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/actions/workflows/blog-post-submission.yml>
- Pull requests: <https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/pulls>
- Published site: <https://kenji-fukushima-lab.github.io/>

## For Lab Members / ラボメンバー向け

1. Open the submission form `📝 Blog post submission` from the link above.
2. Ignore `Add a title` in the Issue header. It is for issue tracking only and will be updated automatically after submission.
3. Fill these form fields:
   - `記事タイトル / Post Title`
   - `記事日付 / Article Date (YYYY-MM-DD)`
   - `言語 / Language` (`ja` or `en-us`)
   - `URLスラッグ / URL Slug（英数字とハイフン、任意 / optional）`
   - `本文 / Body (Markdown)`
4. If you need images, drag and drop them into `本文 / Body (Markdown)`.
5. Submit the Issue.

### Field Notes / 入力時の注意

- `記事タイトル / Post Title` is the title actually used in the generated blog post.
  記事タイトルとして使われるのは `記事タイトル / Post Title` です。
- `記事日付 / Article Date (YYYY-MM-DD)` is the date shown on the article page, not the publication timing.
  `記事日付 / Article Date` は記事ページに表示される日付で、公開タイミングそのものではありません。
- If `URL Slug` is blank, it is generated automatically from the title.
  `URL Slug` を空欄にすると、タイトルから自動生成されます。
- Author is derived automatically from the GitHub account that submitted the Issue.
  投稿者は Issue を送信した GitHub アカウントから自動取得されます。
- The workflow also applies the `blog-post` label automatically if it is missing.
  `blog-post` ラベルが付いていない場合でも、workflow 側で自動付与されます。
- GitHub attachments dropped into the body are downloaded and localized automatically. External image URLs are left as-is.
  本文欄にドロップした GitHub 添付画像は自動でダウンロードされてローカル化されます。外部画像 URL はそのまま残ります。
- If the automation fails, edit the Issue and save it again to rerun the workflow.
  自動処理に失敗した場合は、Issue を編集して保存し直すと再実行されます。

### What Happens After Submission / 投稿後の自動処理

- The Issue title is updated automatically to `Blog post submission: <title>`.
- A pull request is created automatically.
- GitHub attachments in the body are downloaded to `assets/img/posts/`.
- Attachment image links are rewritten to local assets and inserted with `figure.liquid`.
- EXIF orientation is corrected automatically when needed.
- Large attached raster images are optimized automatically to fit the current workflow budget when possible.
- The Issue receives a bot comment with the PR link after the pull request is created.
- For submissions from non-maintainers, maintainer review is requested automatically.
- Publication happens only after maintainer review and merge.

Generated paths:

- Post markdown: `_posts/<lang>/YYYY-MM-DD-<slug>.md`
- If the same post filename already exists: `_posts/<lang>/YYYY-MM-DD-<slug>-issue<issue_number>.md`
- Image assets: `assets/img/posts/YYYY-MM-DD_<slug>_issue<issue_number>_<index>.<ext>`

## For Maintainer / 管理者向け

1. Review the auto-generated pull request.
2. Confirm front matter values such as `title`, `date`, and `author`, plus the target post path.
3. Confirm downloaded images, formatting, and publication rights.
4. Approve and merge when ready.
