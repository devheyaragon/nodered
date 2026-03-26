# Synology Note Station Connection
**Shared by:** Menzel Online

This flow integrates Aragon Maestro with **Synology Note Station** to manage
to-do items and shared notebook notes via voice commands.

## What It Does

The flow handles two distinct interaction paths, both triggered via the
`TODO IN (API)` link node:

- **Personal To-Dos** – Detects the target user (User1 or User2) from keywords
  in the spoken text, authenticates as that user, uses a local LLM to extract
  task items from natural speech, and creates them as to-dos via
  `SYNO.NoteStation.Todo`.
- **Shared Notes** – For a shared/default user, retrieves the note list,
  matches the note by title, fetches the full HTML content, appends new
  checkbox items (extracted by the LLM), and saves the updated note via
  `SYNO.NoteStation.Note`.

## Setup

1. Open the **Username & Password** function node and enter credentials for
   `User1`, `User2`, and `SharedUser`.
2. Deploy the flow — credentials are stored automatically in Aragon Maestro
   settings on first run.
3. Ensure a local LLM is reachable at `http://localhost:4001/v1/completions`.
4. Adjust the Synology NAS address (`192.168.1.141:5000`) to match your network.

## Key Nodes

| Node | Purpose |
|---|---|
| `Prepare Get token` | Detects user context from speech; routes to Notes or To-Do path |
| `Get token for Notes / ToDo` | Authenticates via `SYNO.API.Auth` (curl) |
| `LLM Request` | Extracts actionable tasks from raw speech using a local LLM |
| `Add task` | Creates to-dos via `SYNO.NoteStation.Todo` compound API |
| `Add new ToDo to existing content` | Appends checkbox items to a note's HTML body |
| `SPEAKER OUT` | Returns voice confirmation or error message to the user |
