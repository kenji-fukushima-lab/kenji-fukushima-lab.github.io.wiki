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

### Field Notes / 入力時の注意

- This form is for updating your own profile only.
  このフォームは自分自身のプロフィール更新用です。
- The target profile file is usually detected automatically by matching the Issue submitter's GitHub username to the profile's `github:` field.
  通常は、Issue を送信した GitHub ユーザー名とプロフィール front matter の `github:` を照合して対象ファイルが自動判定されます。
- The workflow also applies the `profile-update` label automatically if it is missing.
  `profile-update` ラベルが付いていない場合でも、workflow 側で自動付与されます。
- Whether the update is for your own profile is checked automatically. There is no confirmation checkbox.
  自分のプロフィール更新かどうかは自動判定されます。確認用のチェック項目はありません。
- If no profile file has a matching `github:` value yet, the workflow fails. In that case, ask a maintainer to fix the profile file first.
  一致する `github:` 値を持つプロフィールファイルがまだない場合、自動処理は失敗します。その場合は、まずメンテナにプロフィールファイル側を修正してもらってください。
- `Profile File Override` is for maintainers only. Leave it blank unless auto-detection failed and a maintainer is helping.
  `Profile File Override` はメンテナ向けです。自動判定に失敗し、メンテナが対応する場合を除いて空欄のままにしてください。
- To replace your profile photo, drag and drop exactly one image into the `Profile Photo` field. The uploaded image is stored under `assets/img/people/`, and the profile's `image:` field is updated automatically.
  プロフィール写真を差し替える場合は、`Profile Photo` 欄に画像を1枚だけドラッグ&ドロップしてください。画像は `assets/img/people/` に保存され、プロフィールの `image:` フィールドも自動更新されます。
- The photo field accepts uploaded GitHub image attachments only. Do not paste external image URLs there.
  写真欄で受け付けるのは、ドラッグ&ドロップで追加した GitHub の画像添付だけです。外部画像 URL を貼り付けても使えません。
- Supported uploaded image types are JPG, PNG, GIF, TIFF, WEBP, and BMP. Non-image files such as MP4 are rejected.
  アップロードできる画像形式は JPG、PNG、GIF、TIFF、WEBP、BMP です。MP4 などの画像以外のファイルはエラーになります。
- Uploaded photos may be converted automatically to a site-compatible image format before saving.
  アップロードした写真は、保存前にサイト互換の画像形式へ自動変換されることがあります。
- Blank fields are not changed. In `役職 / Position Key`, choose `keep current value` if you do not want to update the role.
  空欄の項目は変更されません。`役職 / Position Key` は変更しない場合 `keep current value` のままにしてください。
- Enter `CLEAR` to erase a value such as `website`, `instagram`, or `researchmap`.
  `website` や `instagram`、`researchmap` などの値を消したいときは `CLEAR` と入力してください。
- This form updates front matter only. Free-form profile body text and moving profile files are out of scope.
  このフォームで更新できるのは front matter のみです。本文とプロフィールファイルの移動は対象外です。
- You must submit at least one actual change to create a PR. If every field stays the same, the workflow finishes without a PR and leaves a bot comment explaining that no changes were detected.
  PR を作るには、実際の変更が1つ以上必要です。すべて現在値のままなら、workflow は PR を作らずに終了し、「変更がなかった」ことを bot コメントで知らせます。
- If the automation fails, edit the Issue and save it again to rerun the workflow.
  自動処理に失敗した場合は、Issue を編集して保存し直すと再実行されます。

### Input Rules / 入力ルール

- `GitHub ユーザー名 / GitHub Username` must normally stay matched to the GitHub account that submitted the Issue.
  `GitHub ユーザー名 / GitHub Username` は通常、Issue を送信した GitHub アカウント名と一致している必要があります。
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
- After review and merge, the updated profile is reflected on the published site.

## Examples / 入力例

- Clear `Instagram`: enter `CLEAR`
- ORCID by ID only: `0000-0002-2353-9274`
- X / Twitter by handle: `@your_account`
- researchmap by account ID: `kenji_fukushima`
- Profile photo: drag and drop one JPG or PNG file into `プロフィール写真 / Profile Photo`
