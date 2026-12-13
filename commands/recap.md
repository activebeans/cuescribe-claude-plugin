---
description: Summarise my most recent CueScribe recording
---

Find the user's most recent completed CueScribe transcript with `list_transcripts` (`limit=1`), read all of it with `get_transcript` (follow `next_cursor` until the end), then give:

1. The title, when it was recorded (in the user's time zone) and its length.
2. Who took part. Say so if some speakers are unnamed.
3. A short summary, the decisions made, and any action items with who owns them.

If the user wrote something after the command, treat it as a focus, for example a person or a topic, and use it to choose the recording or shape the summary: $ARGUMENTS
