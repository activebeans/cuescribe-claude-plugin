# CueScribe for Claude

Ask Claude about the meetings, calls and lectures you have recorded with [CueScribe](https://cuescribe.net), the iPhone app that transcribes audio on your device. With this plugin Claude can find a transcript by person, date or tag, count your recordings, read a transcript in full and search what was said.

## What it contains

- **The CueScribe connector.** A remote MCP server (`https://mcp.cuescribe.net/mcp`) with four read-only tools: `list_transcripts`, `count_transcripts`, `get_transcript` and `search_transcripts`.
- **A skill** that teaches Claude which tool fits which question, how to handle times and speaker names, and how to page through long transcripts.
- **A command**, `/cuescribe:recap`, that summarises your most recent recording.

## Set up

1. In the CueScribe app on your iPhone, make sure iCloud Sync is on, so your transcripts are in your iCloud for the connector to read.
2. Install this plugin, then connect **CueScribe** from the plugin's Connectors list (or run `/mcp` in Claude Code). From the directory, install it there. To install straight from this repository in Claude Code:

   ```
   /plugin marketplace add activebeans/cuescribe-claude-plugin
   /plugin install cuescribe@cuescribe
   ```
3. Approve the consent screen, then sign in with the Apple ID you use for CueScribe. Tick "Keep me signed in" on Apple's page so the connection lasts. If Apple ends the sign-in, Claude shows **Reconnect** and you sign in again.
4. Ask, for example: "What did we decide in my last meeting with Ana?", "How many meetings did I record each month this year?" or "Find where we talked about the budget."

## What data it sends

The plugin itself contains no code. When you ask a question, the connector signs in to **your** private iCloud database with your Apple ID, reads the transcript text and metadata that CueScribe already syncs there (titles, tags, speaker names, dates and the spoken text), and returns what the question needs to Claude. It only reads: none of its four tools can change or delete anything.

- Audio recordings and photos never leave your device and are not reachable by the connector.
- Segments you excluded in CueScribe are left out of what Claude receives.
- The connector does not keep your transcripts.
- To keep you connected it stores one small record per connection in Apple's CloudKit, under CueScribe's developer account: your Apple sign-in token, encrypted so the CueScribe server cannot open it without the tokens Claude holds, plus a random connection ID and expiry dates. It holds no name, email or Apple ID.
- Claude, like any assistant you connect, handles the text it receives under its own terms.

Privacy policy: <https://cuescribe.net/privacy>

## Disconnecting

Disconnect the CueScribe connector in Claude. The stored connection record is deleted when Claude tells the connector you disconnected, when Apple ends the sign-in, or after 30 days without use (90 days at most). CueScribe has no switch inside the app that ends a connection.

## License

MIT. See [LICENSE](LICENSE).
