# Teacher

A local web app for learning with a Socratic AI tutor. Ask any coding agent to start a class on a topic, and Teacher opens a page on localhost where a tutor questions you until you have mastered it, tracking your progress as you go.

> **Status: design stage.** Nothing is built yet. This README records the requirements agreed so far.

## How it works

1. In any coding agent with a local shell (Claude Code, Codex, Gemini, or another), say something like "use Teacher to explore timeout types in SQLite".
2. The agent runs one launch command with the topic, an optional path to study material, and an optional note.
3. Teacher starts its local server if needed, creates the class, and opens it in your browser. The launching agent's job ends there.
4. From then on Teacher talks to the tutor itself. Each message you send is one headless run of the [Antigravity CLI](https://antigravity.google/docs/cli/headless/) (`agy -p`) on Gemini 4 Neon, continuing that class's conversation.

There are no API keys to set up. Teacher uses your own Antigravity sign-in and never touches your credentials.

## The tutoring method

Teaching follows the [socratic-tutor skill](https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md) from Jane Street's agent skills:

- A short diagnostic places your starting level before any teaching.
- The topic is split into subskills, each tracked on a 0 to 5 scale.
- The tutor asks one question at a time and explains only what you could not work out.
- Earlier subskills are re-tested without warning, and a failed review lowers the level.
- A class ends with a final assessment once every subskill reaches the target level.

## Requirements

**Launching**

- One plain launch command that any agent can run. It takes a topic, a source path, and an optional note.
- Running it with no topic opens your class list, so resuming never needs an agent.
- The server stops itself when idle. Restarting loses nothing.

**The tutor**

- Always Gemini 4 Neon, through the unmodified Antigravity CLI in headless mode.
- Teacher carries a pinned copy of the tutoring skill and sends it in the first turn.
- The tutor runs in a restrictive mode and can only read your study material.
- In v1 the tutor does not run code. For exercises, you run the code and submit the file and its output.
- Blocked actions and an unavailable model are shown clearly instead of failing silently.

**Data**

- All state lives in one SQLite file, which is the source of truth.
- The agent conversation is replaceable. If it is lost, Teacher starts a new one from the stored state.
- The tutor reports progress as structured data, and the page draws the skill map from it.
- Study material is referenced by path and fingerprint, with a working copy kept for reading.

**Class lifecycle**

- Closing the tab pauses a class. Reopening resumes it.
- A pass makes the class read-only, with buttons to re-test or raise the target to 5/5.
- A failed re-test lowers levels and reopens the class.
- Failed final assessments are logged and the class stays active.
- No reminders or scheduling in v1.

**Interface**

- A chat pane, a live skill map, and a class list.
- Buttons for the tutor's commands: show progress, harder, easier, and just tell me.
- File submissions for exercises.

**Scope**

- v1 is for a single user on one machine.

## Data model

![How the data fits together](docs/schema.png)

A **class** is your whole course on one topic, from the first diagnostic until you pass, and it is permanent. A **session** is one agent conversation serving that class, and it is replaceable.

An arrow means "has many". Every table also links back to its class, and has its own ID and created time.

| Table | Field | Description |
|---|---|---|
| **classes** | topic | What you are learning |
| | brief | Optional note you gave at launch |
| | source_path | Where the study material sits on your computer |
| | source_hash | Fingerprint that shows if the material changed |
| | target_level | Level needed to pass, 4 or 5 |
| | status | Active or passed |
| | focus_subskill | Subskill being taught right now |
| | launched_by | Which agent started the class |
| **sessions** | class | Class this conversation belongs to |
| | conversation_id | Antigravity's ID for picking the conversation back up |
| | model | Model doing the tutoring, such as Neon |
| | cli_version | Version of the Antigravity tool used |
| | ended_reason | Why it was replaced, if it was |
| **subskills** | class | Class this subskill belongs to |
| | parent | Bigger subskill it sits under, if any |
| | name | Short name of the subskill |
| | level | Current mastery, from 0 to 5 |
| | position | Order shown in the skill map |
| **messages** | class | Class this message belongs to |
| | session | Conversation it was said in |
| | speaker | You or the tutor |
| | text | What was said |
| **progress_events** | class | Class this event belongs to |
| | subskill | Subskill that was tested |
| | kind | Placement, level change, or surprise review |
| | old_level | Level before |
| | new_level | Level after |
| **notes** | class | Class this note belongs to |
| | subskill | Subskill it is about, if any |
| | kind | Misunderstanding or topic covered |
| | text | The note itself |
| | resolved | Whether a misunderstanding has been cleared up |
| **assessments** | class | Class being tested |
| | passed | Whether you passed |
| | weak_areas | Summary of your weakest subskills |
| **submissions** | class | Class this file belongs to |
| | message | Message the file was sent with |
| | file_path | Where your submitted file is saved |
| | output | Output you got from running it |

Overall progress is worked out from the subskill levels, so it is not stored.

## Still to test

- `agy models` lists Neon on the plan in use.
- The server outlives the agent that launched it.
- How `agy` hands back structured state each turn.
- Whether a full class fits within the plan's usage limits.
- The tutoring skill's license allows bundling a copy.
