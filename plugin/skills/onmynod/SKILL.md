---
name: onmynod
description: Publish or schedule videos, photos and text posts on YouTube, TikTok, Instagram, Facebook, Threads, Bluesky and Mastodon through OnMyNod, and check how those posts are doing. Use when the user wants to post, schedule, reschedule, edit before it goes out, cancel or check a post with OnMyNod, or upload a video or photo to it. Not for editing videos or for platforms OnMyNod does not support.
---

# Posting with OnMyNod

OnMyNod posts one video, a set of photos or a text post (optionally a thread) to several connected social accounts, now or at a scheduled time, with an optional approval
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
4. **YouTube needs the user's own approval.** A post that includes a YouTube account is only a draft: it always comes
   back `approval: "pending"` and nothing reaches YouTube until the user approves it themselves on the Approvals page
   of the OnMyNod web app, where they also check the privacy and pick the playlist (YouTube's API policies require
   this). Tell them so. The other accounts of that post wait with it: if they should go now, post YouTube separately.
   After approval, a YouTube delivery can only be changed, moved or sent again in the web app (`youtube_web_only`).
   OnMyNod gives you only a YouTube account's id and name; it reads nothing else from YouTube for you.
5. Report what actually happened from `get_post`, including failures, instead of assuming success.

## Flow

1. `get_workspace`: the workspace, its time zone, and whether this key's posts wait for approval.
2. `list_accounts`: pick the accounts. If the user's wording matches several, ask. Skip accounts with
   `needs_reconnect: true` and tell the user to reconnect them in the web app.
3. Get the video or photos (a text post needs neither):
   - Already uploaded: `list_media` (`type: photo` for photos; for videos `kind` is `short` for vertical videos up to
     3 minutes, else `long`).
   - Photos are uploaded like videos, with `type: "photo"` and `alt_text` in `create_upload`; CLI:
     `onmynod upload FILE --photo --alt "…" --json`.
   - A local file, with a shell: call `create_upload` with the file's exact byte size, run the returned `command` with
     FILE replaced by the path, then `complete_upload`. If the command contains `$ONMYNOD_API_KEY` and that variable is
     not set, ask the user to set it or upload in the web app; never substitute the key yourself. If the `onmynod` CLI
     is installed and signed in, `onmynod upload FILE --json` does all three steps.
   - Without a shell (a chat app): ask the user to upload the file in the OnMyNod web app, then use `list_media`.
4. For TikTok, call `get_account_options` first (it does not cover YouTube): `privacy` lists the allowed visibility values and is required;
   `comment_disabled`/`duet_disabled`/`stitch_disabled` say what cannot be allowed; `max_seconds` caps the length.
5. `create_post` with `dry_run: true` → show the plan → on confirmation, `create_post` again without `dry_run`.
6. To change a post before it goes out, use `edit_delivery` on each delivery (`target_id` from `get_post`): `text`,
   `title` (YouTube). It works only while the delivery is `queued` or `waiting_approval`; show the user the new text
   first. An approved post can only be changed by an admin in the web app, and a YouTube delivery only until the user
   approves it.
7. Follow up with `get_post` (statuses: `waiting_approval`, `queued`, `publishing`, `published`, `scheduled` (handed
   to the platform's own scheduler), `manual` (the user posts it by hand), `failed`, `canceled`). Published deliveries
   carry the post `url`. When the user says they posted a `manual` delivery, record it with `mark_posted`.

## Details

- What each network takes: video on YouTube, TikTok, Instagram, Facebook; photos on TikTok, Instagram, Facebook,
  Threads, Bluesky, Mastodon; text only on Facebook, Threads, Bluesky, Mastodon; threads on Threads, Bluesky, Mastodon.
  An account with platform `manual` (any other network) is posted by the user, not by OnMyNod.
- A video post has `media_id`. A photo post leaves it out and lists `targets[].photos` (`media_id`, optional `alt`);
  a text post has neither. `targets[].thread` adds further parts, posted as replies. The same post to the same account
  within 30 days is refused (`duplicate_post`) unless `allow_duplicate: true`; ask the user before setting it.

- Times are ISO 8601 **with an offset**, e.g. `2026-12-24T18:00:00+03:00`. Convert from the user's words using the
  workspace time zone and say the time back to them. Omit `scheduled_at` to post right away.
- Per-account fields: `title` (YouTube, TikTok), `text` (description or caption), `options`:
  - YouTube: `privacy` (`public`, `unlisted`, `private`; default public), `tags`, `category`, `kids`, `notify`,
    `first_comment` (the channel's own comment, posted a few minutes after the video is public; not with `kids` or a
    `private` video; it cannot be pinned by apps, so tell the user to pin it in YouTube Studio if they want it on top).
    The user sees them, the first comment included, and picks the playlist, when approving the post in the web app.
  - TikTok: `privacy` (required), `comment`, `duet`, `stitch` (true allows them), `commercial` with `brand_own` /
    `brand_third`, `mode` (`direct` or `draft`).
  - Mastodon: `visibility` (`public`, `unlisted`, `private`).
  - Facebook, Instagram, Threads, Bluesky: no options.
- `thumbnail_id` (a ready `image` file, JPG or PNG) is the video's cover: the YouTube thumbnail and the Instagram /
  Facebook Reel cover. If a platform turns the cover down the video still goes out, and the delivery's note says so.
- Hashtags: no spaces inside (`#solarpower`, not `#solar power`: a space ends the tag on every platform). The dry run
  lists such tags in each target's `warnings`; fix them before posting. Instagram is lowering its limit to 5 hashtags
  per caption: the dry run warns above 5 (over 30 is refused), so suggest keeping the 5 that matter most.
- Set `ai_generated: true` when the content is AI-generated; platforms label it.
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
onmynod post --photo a.jpg --alt "…" --to bluesky --text "…" --dry-run --json
onmynod post --to threads --text "…" --thread "…" --dry-run --json
onmynod status POST_ID --json
onmynod edit POST_ID --target TARGET_ID --text "…" --json
```

The CLI reads the key from `ONMYNOD_API_KEY` or from `onmynod login` (which the user runs themselves).
