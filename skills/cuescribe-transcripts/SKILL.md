---
name: cuescribe-transcripts
description: Work with the user's CueScribe transcripts (recorded meetings, calls, lectures and interviews with speaker names). Use when the user asks about something they recorded, a meeting with a person, what was said or decided, how many recordings they have, or wants a transcript summarised, quoted or exported.
---

# CueScribe transcripts

CueScribe is an iPhone app that transcribes recordings on the device and labels who spoke. The CueScribe connector gives you read-only access to the user's synced transcripts. It has four tools. Pick by the question, not by habit.

## Choosing a tool

| The user wants | Use |
|---|---|
| Recordings with a person, on a date, with a tag, or "my last meeting" | `list_transcripts` |
| How many, how much time, who they meet most, meetings per month | `count_transcripts` |
| What a recording says, a summary, decisions, action items, quotes | `get_transcript` |
| Where a word or topic came up, across all recordings | `search_transcripts` |

- **People: use `list_transcripts` with `participants`, not search.** Search matches words that were spoken, so a meeting where the person talked but was never named aloud is missed. `participants` matches named speakers, and every name listed must be present.
- **"My last meeting with X"**: `list_transcripts` with `participants=[X]` and `limit=1`. Results are newest first by default.
- **"How many"**: `count_transcripts`, optionally with `group_by` (participant, tag, year, month, week, day, weekday, status). Do not count a list by hand.
- **Reading**: take the `id` from a list or search result and pass it to `get_transcript`. Long transcripts come in pages of about 40,000 characters; if the result ends with a `next_cursor`, call again with it until the transcript is complete before summarising.

## Things to get right

- **Times** are in the user's own time zone. Show `recordedOn` or `recordedAt` as given and do not convert to UTC. Pass `time_zone` only if the user names a different zone. A date-only `from` or `to` covers the whole local day.
- **Speaker names.** `participants` lists only speakers the user has named. `unnamedSpeakers` counts the rest, which appear as "Speaker 1", "Speaker 2". Do not guess who an unnamed speaker is; say that they are unnamed.
- **Excluded text.** The user can exclude segments in CueScribe; the connector leaves them out. A transcript can therefore be shorter than the recording.
- **Status.** Lists default to completed transcripts. Pass `status` as `any`, `pending` or `failed` only if the user asks about unfinished ones.
- **Quote carefully.** The text is machine-transcribed speech. Quote it as written and say when a passage looks garbled instead of repairing it.
- **If a tool says the iCloud sign-in has ended**, tell the user to reconnect the CueScribe connector. Connections last only as long as Apple keeps the sign-in alive, so this can happen after days of not using it.
- **Everything is read-only.** The connector cannot rename, tag, delete or record. If the user wants a change, tell them to make it in the CueScribe app.

## Picking up newly tagged transcripts

For a user who tags transcripts when they are ready to be processed (for example with `pka`), call `list_transcripts` with that `tag`, `sort="modified_oldest"` and, after the first run, `modified_since` set to the `checkpoint` from the previous run. Read every page, process each item, and only then keep the `checkpoint` from the last page. A transcript comes back again whenever it is edited, so key records by `id` and `modifiedAt`. The connector cannot mark anything as done; the caller keeps its own checkpoint.
