---
name: onmynod
description: Publish or schedule videos on YouTube, Instagram, Facebook and TikTok through OnMyNod, and check how those posts are doing. Use when the user wants to post, schedule, reschedule, cancel or check a video post with OnMyNod, or upload a video file to it. Not for editing videos or for platforms OnMyNod does not support.
---

# Posting videos with OnMyNod

OnMyNod posts one video to several connected social accounts, now or at a scheduled time, with an optional approval
step. You reach it through the `onmynod` MCP tools, or the `onmynod` command line when the tools are not available.

## Rules

1. **Never publish without the user's explicit go-ahead.** Always run `create_post` with `dry_run: true` first (CLI:
   `--dry-run`), show the user the video, every account, title, text, options and the time (in their time zone), and
   post only after they confirm that exact plan. A post goes public on real platforms.
2. **Never print, log or echo the API key**, and never put it in a URL. It travels only in the `Authorization` header to
   the user's OnMyNod address.
3. **You cannot approve posts.** If a post comes back with `approval: "pending"` (or the dry run says
   `needs_approval: true`), tell the user an admin has to approve it on the Approvals page of the web app. Do not try
   to work around it.
4. Report what actually happened from `get_post`, including failures, instead of assuming success.

## Flow

1. `get_workspace`: the workspace, its time zone, and whether this key's posts wait for approval.
2. `list_accounts`: pick the accounts. If the user's wording matches several, ask. Skip accounts with
   `needs_reconnect: true` and tell the user to reconnect them in the web app.
3. Get the video:
   - Already uploaded: `list_media` (`kind` is `short` for vertical videos up to 3 minutes, else `long`).
   - A local file, with a shell: call `create_upload` with the file's exact byte size, run the returned `command` with
     FILE replaced by the path, then `complete_upload`. If the command contains `$ONMYNOD_API_KEY` and that variable is
     not set, ask the user to set it or upload in the web app; never substitute the key yourself. If the `onmynod` CLI
     is installed and signed in, `onmynod upload FILE --json` does all three steps.
   - Without a shell (a chat app): ask the user to upload the video in the OnMyNod web app, then use `list_media`.
4. For TikTok, call `get_account_options` first: `privacy` lists the allowed visibility values and is required;
   `comment_disabled`/`duet_disabled`/`stitch_disabled` say what cannot be allowed; `max_seconds` caps the length.
5. `create_post` with `dry_run: true` → show the plan → on confirmation, `create_post` again without `dry_run`.
6. Follow up with `get_post` (statuses: `waiting_approval`, `queued`, `publishing`, `published`, `scheduled` (handed
   to the platform's own scheduler), `failed`, `canceled`). Published deliveries carry the post `url`.

## Details

- Times are ISO 8601 **with an offset**, e.g. `2026-12-24T18:00:00+03:00`. Convert from the user's words using the
  workspace time zone and say the time back to them. Omit `scheduled_at` to post right away.
- Per-account fields: `title` (YouTube, TikTok), `text` (description or caption), `options`:
  - YouTube: `privacy` (`public`, `unlisted`, `private`; default public), `tags`, `category`, `kids`, `notify`,
    `playlist`.
  - TikTok: `privacy` (required), `comment`, `duet`, `stitch` (true allows them), `commercial` with `brand_own` /
    `brand_third`, `mode` (`direct` or `draft`).
  - Facebook, Instagram: no options.
- Set `ai_generated: true` when the video is AI-generated; platforms label it.
- `reschedule_post` works only before publishing starts. `cancel_delivery` stops one account's delivery; anything
  already published stays on the platform. `retry_delivery` publishes again: confirm with the user first.
- Errors come back as readable messages (e.g. the daily limit for an account, a video too long for TikTok). Show them
  to the user; fix the input when it is clear how, otherwise ask.
- Requests are rate limited per key; on "Too many requests", wait the number of seconds given and try again once.

## Command line equivalent

```bash
onmynod whoami
onmynod accounts --json
onmynod post clip.mp4 --to youtube --title "…" --text "…" --option privacy=public --at 2026-12-24T18:00+03:00 --dry-run --json
onmynod post clip.mp4 --to youtube --title "…" --text "…" --option privacy=public --at 2026-12-24T18:00+03:00 --json
onmynod status POST_ID --json
```

The CLI reads the key from `ONMYNOD_API_KEY` or from `onmynod login` (which the user runs themselves).
