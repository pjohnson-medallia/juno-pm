# Prototype · Juno

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

## Prototype link

[AI workstream tracker prototype](https://claude.ai/artifact/UozeSisDE6g13FVQbVynBn): a clickable design canvas built with Claude Code. Open it in Play or focused view to click through.

_Sharing: private until shared from the artifact's Share menu. Prefer organization-only sharing for internal feedback._

## What it demonstrates

A manager of three PMs sees every workstream's status, progress and action items in one screen, **without anyone updating a tracker by hand**. The AI reads 1:1 transcripts, Slack threads and Jira, then:

1. **Applies updates it is confident about.** Each workstream card shows an AI summary with its source and when it was updated.
2. **Sends uncertain changes to a "Needs your review" queue.** These are status changes, action items to close and new action items. The manager accepts or dismisses each one, and accepted changes update the lanes straight away.
3. **Lets the manager correct the AI.** In the details drawer the manager can override status, read the update history by source, and get suggested 1:1 talking points. They steer the work through conversation instead of micromanaging.

Key screen: one lane per PM (PM 1–3), with workstream cards (status, progress, goal, action items). The screen also has a Sync now button, an All / Needs attention filter and the review queue.

## Debrief

- **What worked:**
  - Splitting changes into "applied automatically" and "needs your review" kept the manager's time low and still felt trustworthy.
  - Lanes per PM with linked strategic goals made the team's state readable at a glance.
  - Running the M1 skill file over the prototype's data gave a usable weekly risk synthesis. The skill fits this product well as the tracker AI's system prompt.
- **What broke / felt like a toy:**
  - The content is all placeholder (lorem ipsum, made-up dates), so it can't test whether the AI's summaries are accurate or useful.
  - **Slack and meeting sources can't be cited.** Cards show only "Slack · #channel" or "1:1 · date". The M1 skill needs an ID for every claim, so only Jira items (e.g. LOR-214) passed.
  - Conflicting evidence wasn't visible. PM 2 · Workstream 1 shows Blocked while a pending suggestion says it's unblocked, and the UI has no "NEEDS CLARIFICATION" state.
  - Summaries were reused across workstreams. A real model doing this would look stale or made up.
  - Sync is simulated. There is no real ingestion and no write-back to Jira.
- **What I'd change next pass:**
  - Give every source a stable, clickable ID (Slack thread link, transcript ID + timestamp, Jira key) and show it on each claim.
  - Add a visible "Needs clarification" flag when sources disagree or are ambiguous.
  - Prototype Jira write-back (close or create tickets from accepted suggestions) and a per-PM view, so each PM can see and correct what the AI says about their work.
  - Feed in a realistic sample transcript and Slack thread to test summary quality. Use it as an eval case in M5.
