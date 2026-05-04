# TikTok Developer Review Checklist

Use this checklist before submitting or resubmitting the Content Pipe app in TikTok for Developers.

## Current Submission Shape

- App name: Content Pipe.
- Products: Login Kit and Content Posting API upload.
- Scopes: `user.info.basic`, `video.upload`.
- Redirect URI: `http://localhost:8787/tiktok/callback`.
- Upload provider: `tiktok_inbox` after OAuth connection and approval.
- Direct post: do not request `video.publish` yet.

## Portal Fields

- Website URL points to the deployed `docs/` site, not a login page or placeholder.
- Privacy Policy and Terms of Service are visible from the website header.
- App icon is a clear Content Pipe icon and is not confusingly similar to TikTok or another brand.
- Description explains the workflow without saying the app is private, personal, test-only, or internal-only.
- App review notes explain Login Kit, `user.info.basic`, and `video.upload` separately.

## Demo Video

TikTok requires a demo video for the exact products and scopes requested. Record the actual workflow:

1. Open Content Pipe or the public Content Pipe docs site.
2. Start the TikTok OAuth connection.
3. Show TikTok Login Kit authorization with `user.info.basic` and `video.upload`.
4. Return to Content Pipe after the local redirect.
5. Open a TikTok review package.
6. Show the caption, hashtags, video file, music guidance, schedule, and approval controls.
7. Approve the package.
8. Submit through the TikTok inbox upload provider.
9. Show the uploaded item awaiting completion in TikTok, if available.

Keep the video under TikTok's upload limit for app review.

## Submission Copy

Content Pipe is a desktop workflow for creators and authorized account operators to prepare short-form videos, review the final rendered video and caption, approve the package, and submit it to TikTok accounts connected through TikTok Login Kit.

Login Kit is used so the user can authorize their TikTok account without sharing passwords. Content Pipe stores OAuth tokens outside source control in restricted local storage.

The `user.info.basic` scope is used to identify the connected TikTok account and help the user confirm they are submitting to the intended account.

The `video.upload` scope is used only after the user approves a review package. Content Pipe uploads the approved video to the connected account's TikTok inbox so the creator can complete the post inside TikTok.

## Before Submit

- Run `python3 scripts/publishing/list_tiktok_queue.py --status awaiting_review --markdown` and choose one clean review package for the demo.
- Connect the account with `python3 scripts/publishing/connect_tiktok_account.py <account_key>`.
- Set an account's `delivery.json` provider to `tiktok_inbox` only when ready to upload through TikTok OAuth.
- Do not include generated media, OAuth tokens, client secrets, or TikTok passwords in Git.
- If the app is `In review`, do not make portal changes unless you are ready to recall the submission.
