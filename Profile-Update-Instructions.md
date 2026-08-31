# Profile Update Instructions / プロフィール更新手順

## Quick Links / よく使うリンク

- Profile update form (direct): <https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/issues/new?template=2_profile_update.yml>
- Profile update workflow runs: <https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/actions/workflows/profile-update-submission.yml>
- Pull requests: <https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/pulls>
- Published site: <https://kenji-fukushima-lab.github.io/>

## For Lab Members / ラボメンバー向け

1. Open the form `👤 Profile update` from the link above.
2. Leave `プロフィールファイル指定 / Profile File Override` blank in normal use.
3. Fill only the fields you want to change.
4. If you want to replace your profile photo, drag and drop one image into `プロフィール写真 / Profile Photo`.
5. Submit the Issue.

Issues, attachments, and PRs are public before the website is updated. Include only information and photos that may be published.
サイト更新前でも Issue・添付画像・PR は公開されます。公開してよい情報と写真だけを入力してください。

### Field Notes / 入力時の注意

- This form is for updating your own profile only.
  このフォームは自分自身のプロフィール更新用です。
- The target profile file is usually detected automatically by matching the Issue submitter's GitHub username to the profile's `github:` field.
  通常は、Issue を送信した GitHub ユーザー名とプロフィール front matter の `github:` を照合して対象ファイルが自動判定されます。
- The workflow also applies the `profile-update` label automatically if it is missing.
  `profile-update` ラベルが付いていない場合でも、workflow 側で自動付与されます。
- Whether the update is for your own profile is checked automatically. There is no confirmation checkbox.
  自分のプロフィール更新かどうかは自動判定されます。確認用のチェック項目はありません。
- Auto-detection needs exactly one profile with a matching `github:` value. Missing or duplicate matches fail; ask a maintainer to correct the records.
  自動判定には `github:` が一致するファイルが1つだけ必要です。一致なし・複数一致はエラーになるため、メンテナに修正を依頼してください。
- `Profile File Override` is intended for maintainer assistance. Leave it blank in normal use. Non-maintainers still cannot select someone else's profile; only the configured maintainer (`kfuku52`) can override that ownership check.
  `Profile File Override` はメンテナが対応する場合の欄です。通常は空欄にしてください。他人のプロフィールを指定できるのは、設定されたメンテナ（`kfuku52`）だけです。
- To replace your profile photo, drag and drop exactly one image into the `Profile Photo` field. The uploaded image is stored under `assets/img/people/`, and the profile's `image:` field is updated automatically.
  プロフィール写真を差し替える場合は、`Profile Photo` 欄に画像を1枚だけドラッグ&ドロップしてください。画像は `assets/img/people/` に保存され、プロフィールの `image:` フィールドも自動更新されます。
- The photo field accepts uploaded GitHub image attachments only. Do not paste external image URLs there.
  写真欄で受け付けるのは、ドラッグ&ドロップで追加した GitHub の画像添付だけです。外部画像 URL を貼り付けても使えません。
- Supported uploaded image types are JPG, PNG, GIF, TIFF, WEBP, and BMP. Non-image files such as MP4 are rejected.
  アップロードできる画像形式は JPG、PNG、GIF、TIFF、WEBP、BMP です。MP4 などの画像以外のファイルはエラーになります。
- Uploaded photos may be converted automatically to a site-compatible image format before saving.
  アップロードした写真は、保存前にサイト互換の画像形式へ自動変換されることがあります。
- JPG/PNG/GIF and WebP optimization uses a 900,000-byte budget. If optimization or format conversion fails, use a smaller static JPG or PNG; large animated images are not automatically flattened.
  JPG・PNG・GIF・WebP の最適化では900,000バイトを上限にしています。最適化や形式変換に失敗した場合は、小さい静止画の JPG・PNG を使ってください。大きなアニメーション画像は自動で静止画にはなりません。
- Blank fields are not changed. In `役職 / Position Key`, choose `keep current value` if you do not want to update the role.
  空欄の項目は変更されません。`役職 / Position Key` は変更しない場合 `keep current value` のままにしてください。
- Enter `CLEAR` to erase a value such as `website`, `instagram`, or `researchmap`.
  `website` や `instagram`、`researchmap` などの値を消したいときは `CLEAR` と入力してください。
- `CLEAR` is not a way to delete a photo or select a role. Only a maintainer can clear/change the `github` identity; choose a listed position for role changes.
  写真の削除や役職の選択には `CLEAR` を使いません。`github` の変更・削除はメンテナのみ可能です。役職は選択肢から選んでください。
- This form updates front matter only. Free-form profile body text and moving profile files are out of scope.
  このフォームで更新できるのは front matter のみです。本文とプロフィールファイルの移動は対象外です。
- You must submit at least one actual change to create a PR. If every field stays the same, the workflow finishes without a PR and leaves a bot comment explaining that no changes were detected.
  PR を作るには、実際の変更が1つ以上必要です。すべて現在値のままなら、workflow は PR を作らずに終了し、「変更がなかった」ことを bot コメントで知らせます。
- If the automation fails, edit the Issue and save it again to rerun the workflow.
  自動処理に失敗した場合は、Issue を編集して保存し直すと再実行されます。

### Input Rules / 入力ルール

- `GitHub ユーザー名 / GitHub Username` must normally stay matched to the GitHub account that submitted the Issue.
  `GitHub ユーザー名 / GitHub Username` は通常、Issue を送信した GitHub アカウント名と一致している必要があります。
- Names must be single-line plain text, without HTML or Liquid markup.
  氏名は1行のプレーンテキストで入力し、HTML・Liquid を含めないでください。
- `Website`, `Google Scholar`, `LinkedIn`, `Amazon Author`, `Instagram`, `Facebook`, `YouTube`, and `Tayo` must be full URLs starting with `http://` or `https://`.
  `Website`、`Google Scholar`、`LinkedIn`、`Amazon Author`、`Instagram`、`Facebook`、`YouTube`、`Tayo` は `http://` または `https://` で始まる完全な URL にしてください。
- `ORCID` accepts either a full URL or an ID such as `0000-0002-2353-9274`.
  `ORCID` は完全な URL でも `0000-0002-2353-9274` のような ID でも入力できます。
- `X / Twitter` accepts either a full URL or a handle such as `@your_account`.
  `X / Twitter` は完全な URL でも `@your_account` のようなハンドル名でも入力できます。
- `ResearchGate` accepts either a full URL or a profile slug.
  `ResearchGate` は完全な URL でもプロフィール slug でも入力できます。
- `researchmap` accepts either a full URL or an account ID such as `kenji_fukushima`.
  `researchmap` は完全な URL でも `kenji_fukushima` のようなアカウント ID でも入力できます。

These ID/handle conversions happen in the issue automation. When editing profile Markdown directly, use full URLs for link fields other than the `github` username.
ID・ハンドル名から URL への変換は Issue の自動処理で行います。Markdown を直接編集する場合は、`github` 以外のリンク欄を完全な URL にしてください。

### Supported Fields / 更新できる項目

- `プロフィール写真 / Profile Photo`
- `氏名 / Name`
- `母語表記の氏名 / Native Script Name`
- `役職 / Position Key`
- `メールアドレス / Email`
- `ウェブサイト / Website`
- `ORCID`
- `Google Scholar`
- `GitHub ユーザー名 / GitHub Username`
- `LinkedIn`
- `X / Twitter`
- `ResearchGate`
- `Amazon Author`
- `Instagram`
- `Facebook`
- `YouTube`
- `researchmap`
- `Tayo`

### What Happens After Submission / 投稿後の自動処理

- The Issue title is updated automatically to `Profile update for <name>`.
- The matching profile markdown file under `_profiles/` (usually `_profiles/current_members/`) is updated in place.
- If you uploaded a new profile photo, the image file is saved under `assets/img/people/` in a site-compatible format.
- A pull request is created automatically.
- The Issue receives a bot comment with the PR link in Japanese and English.
- For submissions from non-maintainers, maintainer review is requested automatically.
- If the workflow cannot find your profile file or receives an invalid photo attachment, it leaves a bot comment on the Issue explaining the failure.
- If the workflow finds no real change, it finishes without a PR and leaves a bot comment saying no changes were detected.
- After review, merge, and successful site deployment, changes to visible member cards are reflected on the site. Records in `_profiles/alumni/` and non-template records with `position_key: future` are not shown in the current people list. Changing a role does not move the file.

PR generation is not a site-validation result. Maintainers should check for GitHub's **Approve workflows to run** prompt and confirm checks for the reviewed revision; see the [submission workflow notes](https://github.com/kenji-fukushima-lab/kenji-fukushima-lab.github.io/blob/main/docs/WORKFLOWS.md#submission-workflows).
PR 作成成功だけではサイトの検証完了を意味しません。管理者は workflow 実行の承認待ちと、レビュー対象の変更に対するチェック結果を確認してください。

## Examples / 入力例

- Clear `Instagram`: enter `CLEAR`
- ORCID by ID only: `0000-0002-2353-9274`
- X / Twitter by handle: `@your_account`
- researchmap by account ID: `kenji_fukushima`
- Profile photo: drag and drop one JPG or PNG file into `プロフィール写真 / Profile Photo`
