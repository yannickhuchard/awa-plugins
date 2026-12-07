---
name: film
description: Make the film of an AWA customer journey with the AWA MCP server, played in the conversation, and explain how to turn it into an MP4 video file. Use when the user asks for a video, a film, a demo or a story of a journey, or wants to present one.
argument-hint: "[portfolio export or example] [customer]"
disable-model-invocation: true
metadata:
  internal: true
---

# Make the film of a journey

Arguments: $ARGUMENTS

The film follows one customer moment by moment, shows the work behind the moments that matter (a guardrail, a refusal, a decision, a person asked), then every customer, the measures and what to change first. Every caption comes from the record; there is no model and no clock, so the same record always gives the same film.

## 1. Find the record

The film is made from a journey record: a portfolio export, the JSON written by `awa journey export`, with `journeys` and `workflows`.

- If the user names a file, read it and check it has `journeys` and `workflows`.
- If the user has journey and workflow documents and business events but no record, call the `simulate_journey` tool of the `awa` MCP server with `return_record: true`. The record is in `structuredContent.portfolio`; where files can be written, save it as `journey-record.json`.
- If the user has nothing yet, use the fictional motor-insurance example: `use_claims_example: true`.

## 2. Play it in the conversation

Call `show_film` with the record as `portfolio` (or `use_claims_example: true`), and `customer`, `journey`, `lang` (`en`, `fr`, `de` or `lb`) and `seconds` (60 to 300) when the user asks for them. Clients that support MCP Apps play the film in the conversation, with play, pause and a timeline. It is an interactive view, not a video file. In clients without MCP Apps, tell the story from the tool's summary.

## 3. As an MP4 video file

This plugin sends documents to the AWA server and runs nothing on the user's computer, so it does not record videos. The video is recorded on the user's own computer, where the record stays, by the recorder of the AWA repository. Explain the two ways and let the user choose:

- **In Claude Code**, install the AWA plugin of the repository, which brings the `/awa:film` command and its recorder: `/plugin marketplace add yannickhuchard/agentic-workflow-architecture`, then `/plugin install awa@agentic-workflow-architecture`, then `/awa:film journey-record.json mp4`.
- **From a clone** of https://github.com/yannickhuchard/agentic-workflow-architecture: `node tools/video/film.mjs --file journey-record.json --out journey-film.mp4 --lang fr`, or `--example claims`, `electricity` or `life` for a fictional example.

The recorder needs Node.js 18 or later, ffmpeg and Playwright (with Chromium, about 150 MB, or `--browser chrome` or `msedge` to drive an installed browser). It draws the film frame by frame, so expect one to three times the film's length; a film lasts about two and a half minutes by default. Its options are in `tools/video/README.md` of the repository.
