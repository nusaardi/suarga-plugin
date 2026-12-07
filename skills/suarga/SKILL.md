---
name: suarga
description: Turn a recording the user made into a finished short in one of their Suarga styles, send it for review, and put it on their posting schedule. Use when the user asks to edit a video "in <style>" (Kallaway, Ali, Brooks, faceless...), to upload a recording, to match a reference video, to review or re-render an edit, or to schedule a finished edit.
---

# Suarga: from recording to scheduled short

The Suarga tools come from the `suarga` connector. If they are missing, ask the user to run `/mcp` and sign in to Suarga.

Write to the user in plain language. Talk about results and delivery times, not about how the edit is made.

## The flow, in order

1. **Goal and accounts.** Ask what the video is for (topic, audience, call to action) and where it will go.
   - `list_brands` shows the workspace's brands and accounts.
   - Skip anything the user already told you.

2. **Style.** Call `editor_styles` with no arguments.
   - Show the style cards and let the user pick one. If they already named one ("in Kallaway style"), use it.
   - Then call `editor_styles` with `style` to get that style's plan format and its catalog of allowed pieces.
   - Never write a plan piece that is not in that catalog.

3. **Upload.** Get the recording into Suarga.
   - **In Claude Desktop or claude.ai:** call `open_upload` and give the user the link. They open it on their phone or computer and pick the file. It goes straight to their workspace.
   - Then call `check_upload` (same `sessionId`) until `status` is `finished` or `stillUploading` is 0. Use the `mediaId` of each file whose status is `ready`. Wait a few seconds between checks. If the link expires, open a new one.
   - **Only when you have a shell and the file is on your own machine:** use `create_upload_links` and run the command it gives.
   - If the user already uploaded, `list_edits` and `get_edit` show existing work.

4. **Create and prepare.** Call `create_edit` with `style`, a short `title` and `sourceMediaId`.
   - Preparing starts on its own.
   - Poll `get_edit` until `activeJob` is empty and the words and scenes are there. A one-minute recording takes a few minutes.

5. **Knobs before the plan** (optional).
   - The style's knobs (breathing room, pace, intensity, emotion) run from -1 to 1 in steps of 0.05.
   - Set them with `update_edit` (`knobs.taste` for the whole video, `knobs.beats` with `{from: word index, taste}` for a section).
   - Breathing room and pace move the timing of every frame. After changing them, call `get_edit` again and build the plan from the new timings.
   - `get_taste_profile` shows what this user liked before. Start from it.

6. **Plan.** Call `set_edit_plan` with a board built only from the style catalog, timed to the words in `get_edit`.
   - If the reply lists `issues`, fix each one and send the plan again.
   - Do not render while issues remain.

7. **Render.** Call `render_edit`.
   - Each video includes three renders. A fourth counts as a new video.
   - Pass `confirmCredit: true` only after the user said yes to using another video.
   - Poll `get_edit` until `latest.url` appears, then share the link.

8. **Check the result.** When `get_edit` shows `latest.qc`, read it before sharing.
   - `latest.qc.verdict: "pass"`: share it.
   - `latest.qc.verdict: "fix"`: each item in `reasons` has a time `t`, a `rule` and a `detail`. Items with `fix: true` are mechanical problems such as blank frames, a frozen frame, text over the face, a cut-off caption, or a level that is too loud or too quiet.
   - On a fix: adjust the plan or knobs at those times, render once more, and tell the user what you changed. A render that fixes a `"fix"` result does not use another video from the allowance.
   - Items with `kind: "style"` are notes on how far the cut is from the style. Mention them, but they do not block.
   - If `latest.qc` is `null` or missing, review the video link with the user as usual.

9. **Review.** Call `send_edit_for_review`.
   - To invite someone, pass `clientName` and `clientEmail`. If the user has no client for this video, invite the user themself; they approve with one click from the email. Leave both out to send a new version to people who already have the link.
   - You never approve, and you never skip the approval.

10. **Schedule.** After approval, call `schedule_targets` to see the open slots, then `schedule_edit` with `slotId`, that slot's `version` and the post `text`.
    - `schedule_targets` refuses until a client or team member has approved.
    - YouTube needs `platformOptions: { youtube_title, made_for_kids }`. Always ask the user whether the video is made for kids; never assume.
    - What you schedule is a draft until a person on the team locks it. Tell the user it is waiting for their lock.

## Matching a reference video

When the user says "make it like this video":
1. Call `match_reference` with the `url` (or the `mediaId` of an uploaded clip).
2. The first call returns a `referenceId` with status `measuring`. Call `match_reference` again with only that `referenceId` until it is done (about a minute). The answer gives the closest style, taste knobs and a brand accent colour.
3. Then run the normal flow with that style. Set those knob values before the plan.

Say which style it matched and that the cut follows its timing and rhythm. It does not copy the other video's content.

## Taste

- When the user says what they liked or disliked about a cut ("too slow", "more breathing room"), change the knobs, re-render, and once they're happy save it with `update_taste_profile`.
- Never save taste the user did not express.

## When a call is refused

Tell the user the reason the tool gives, in one sentence, and what they can do (for example: approve the review, upgrade, or turn on locking).

Do not retry the same call in a loop.

## Styles

The style names refer to the editing rhythm and look only. Suarga is not affiliated with the creators whose names describe a style.
