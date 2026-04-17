# Morning RAG Brief

Every morning, summarize new transcripts from the RAG folder in Google Drive
and email Aki with the main points and action steps.

## What to do on each run

1. Load `state/morning-rag-brief.json` from this repo to get the set of
   transcript file IDs already processed.
2. List the transcripts in the RAG folder (Drive folder ID
   `1Gkm_170R0M5HXpYGL0oSMzaAmDtL9K9R`). Because the Drive search tool does
   not support a `parents` query term, page through
   `mimeType = 'application/vnd.google-apps.document'` results and filter
   client-side on `parentId == "1Gkm_170R0M5HXpYGL0oSMzaAmDtL9K9R"`.
3. Subtract the IDs in `state.processed` to get the new transcripts.
4. Cap at **10 transcripts per run**. If there are more, take the 10 oldest
   by `modifiedTime` and leave the rest for the next run — never skip them.
5. Read each transcript's content. If a transcript is blank or is obviously
   a restarted session (same meeting title + same day + same participants
   as another new transcript, or explicit "session restarted" markers),
   combine them into a single meeting entry before summarizing.
6. For each meeting, produce:
   - **Main points** — the substantive discussion, not the chit-chat.
   - **Action steps** — concrete commitments, owners where stated.
7. Create a Gmail draft to `Aki.b@pentridgemedia.com` with subject
   `Morning Brief — RAG Transcripts (<N> meetings)` and an HTML body with
   one section per meeting. Send the draft if a send tool is available;
   otherwise leave it in Drafts for one-click send.
8. Append the processed IDs to `state.processed` and write the updated state
   back. Commit with a message like
   `routine: morning-rag-brief run <YYYY-MM-DD>` and push to
   `claude/wizardly-volta-2aID1`.

## Merging rules for blank / restarted sessions

- A transcript with < 200 chars of actual spoken content is treated as blank
  and folded into the nearest same-day transcript with the same title.
- If two transcripts share the same title AND the same calendar day AND have
  overlapping speaker sets, treat them as one meeting (the second is a
  restart/continuation).
- When combining, dedupe highlights and preserve the earlier → later
  ordering when writing the summary.

## Constraints

- Hard cap: 10 transcripts processed per day.
- Never re-email a transcript once its ID is in `state.processed`.
- Do not touch anything outside the RAG folder.
- Never delete state — only append.

## Scheduling

This routine is meant to run once per morning. Options:

- From an interactive session: `/loop 24h run the morning-rag-brief routine`.
- From a SessionStart hook if Claude is invoked daily on this repo.
- Manually: ask Claude to "run the morning-rag-brief routine".
