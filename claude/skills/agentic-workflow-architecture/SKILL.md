---
name: agentic-workflow-architecture
description: Writes, validates, shows and simulates Agentic Workflow Architecture (AWA) documents, the .awa.json workflows in which AI agents, people, robots and applications work together and the .journey.json customer journeys, with the tools of the hosted AWA MCP server. Use when a user writes or edits an AWA workflow or journey, checks one, wants to see it as a graph, runs it in simulation, plays business events through journeys, reads measures on a dashboard, wants a journey told as a film or drawn on one page, makes the dossier of a journey, or asks what AWA is; also when adding outcome contracts, verification, decision tables, business events and waits, guardrails or sub-workflows to a workflow.
license: Apache-2.0
metadata:
  version: "2.0.0"
  awa-specification: "1.1"
  repository: https://github.com/yannickhuchard/agentic-workflow-architecture
---

# Agentic Workflow Architecture (AWA)

## What AWA is

AWA is an open specification (version 1.1) for business processes in which AI agents, people, robots and applications work together.
A **workflow** (`.awa.json`) is a JSON graph of activities, events and decision nodes joined by edges; each activity names its actor type, its role, and what must be true of its result.
A **journey** (`.journey.json`) follows one customer or order through stages over days or months, driven by business events, and names the workflows that serve each stage.
An engine runs workflows, records every step in an append-only **journal**, and derives replays, measures and evidence reports from it.
The principle is **fixed outcome, free strategy**: the workflow fixes the outcome contract, the agent chooses how to meet it, and the engine accepts only what passes the checks.

Paths that start with `references/` or `assets/` are in this skill's folder. Paths such as `docs/specification.md` are in the AWA repository, https://github.com/yannickhuchard/agentic-workflow-architecture.

## The tools

The `awa` MCP server of this plugin works entirely in simulation: nothing a document names is executed, and nothing is stored. It takes documents **inline**: pass the parsed JSON, never a file path or an address.

| Tool | Use it to | Main arguments |
|---|---|---|
| `get_started` | Start here: the steps toward the user's goal, each with its tool, a starter workflow and journey that pass validation, fresh UUIDs, the rules of the format, the page for files handed over. Goal `improve` gives the JSON for contracts, guardrails, deadlines, mood, costs and the company's colours; goal `next` with `done` says what is left and when the journey is finished | `goal`: `model`, `check`, `simulate`, `measure`, `present`, `hand_over`, `explore`, `improve` or `next`; `done`; `lang` |
| `validate_document` | Check a workflow or a journey: schema, then integrity | `document`; for a journey, its `workflows` |
| `show_workflow` | Draw a workflow as a graph, with actors, decisions, events and the data it reads and writes | `workflow` |
| `simulate_workflow` | Run a workflow once and replay it: path, decisions, waits, failures, cost if rates are given | `workflow`, `input`, `simulated_outputs`, `events`, `let_waits_time_out` |
| `show_journeys` | Show journeys in the journey view, from a record or by simulating events | `portfolio`, or `journeys`, `workflows`, `events` |
| `simulate_journey` | Play business events through journeys and their workflows. The answer names each failed run with its reason, the waits that ran out and the top recommendations | `journeys`, `workflows`, `events`, `simulated_outputs`, `simulated_outputs_by_subject`, `then_wait`, `pricing` |
| `load_claims_example` | Open the bundled fictional example (three journeys, five workflows); `document` returns one of its documents as JSON | `document` |
| `show_dashboard` | Show the measures of journeys and workflows (specification section 21) | `portfolio`, or documents and `events`, or `use_claims_example` |
| `show_film` | Tell a journey as a short film in the conversation: one customer moment by moment, the work behind the moments that matter, every customer, the measures, what to change first. An interactive view, not a video file | `portfolio`, or `journeys`, `workflows`, `events`, or `use_claims_example`; `customer`, `journey`, `seconds` |
| `show_map` | Show a journey on one page, like a whiteboard: stages side by side, who does what in each, milestones, ways out. Write the map yourself, in the user's language, or have it drafted from the documents | `map`, or `journeys` with `workflows`, or `portfolio`, or `use_claims_example`; `journey` |
| `make_dossier` | Make the dossier of a journey as one HTML document; its outline comes in the answer | `portfolio`, or `journeys`, `workflows`, `events`, or `use_claims_example`; `journey`, `edition`, `customer` |
| `plan_illustrations` | Plan the pictures of a journey for its film and its dossier: a fictional persona, one per stage, one per moment of truth, each with a caption and an English prompt. It draws nothing | `journey`, or `portfolio` with `journey_name`, or `use_claims_example`; `persona`, `max` |

Every tool except `validate_document` takes `lang`, the language of the views and the dossier: `en` (the default), `fr`, `de` or `lb`. Pass the user's language when it is one of these.

When the user has no document yet, or asks what to do, call `get_started` with their goal and follow its steps; every answer after that ends with the next ones. To model their own journey:

1. Ask two or three questions.
2. `show_map` with a map you write.
3. Write the documents from its templates, with its ids.
4. `validate_document`.
5. `show_workflow`.
6. `simulate_journey` with a few fictional subjects, one with a case of its own in `simulated_outputs_by_subject`. Give a `duration` to all work that takes time: without one its stage measures 0, and the answer says so.
7. `show_dashboard`.
8. Present it, make it safer and costed (goal `improve`), or hand the files over.
9. When the user says to continue, or asks what else there is, `get_started` with goal `next`. When it says the journey is finished, say so and stop.

The commands `/agentic-workflow-architecture:start`, `/agentic-workflow-architecture:present`, `/agentic-workflow-architecture:handover` and `/agentic-workflow-architecture:next` follow the same steps. To see what AWA does, call `load_claims_example`. With `document`, for example `claims-settlement.workflow`, it returns that document alone.

## Decide what to do

| The user wants to | Do this | Read |
|---|---|---|
| Model their own journey from a description | `get_started` with goal `model`, then its steps | |
| Know what else they can do, or whether they are done | `get_started` with goal `next` and `done` | |
| Write a new workflow | Start from `assets/refund-request.awa.json`, replace names, ids and logic, then `validate_document` | "Rules that keep documents valid", `references/document-model.md` |
| Write a journey | Start from `assets/refund-request.journey.json`, point its stages at the workflows, validate it with them | `references/document-model.md` |
| Check a document | `validate_document`; give a journey's workflows as `workflows` | "Rules that keep documents valid" |
| See a workflow | `show_workflow` | |
| See what a run does without any model | `simulate_workflow` with `simulated_outputs` scripting each activity by name | "Pitfalls" |
| See customers move through journeys | `simulate_journey` with business events | `references/document-model.md` |
| Constrain an AI agent | `outcome_contract`, `verification`, `guardrails` on the activity | `references/trust-and-compliance.md` |
| Route by rules or by judgement | A decision node with `decision_table`, `decision_engine` or `decision_model` | `references/document-model.md` |
| Wait for the outside world | A `message` or `signal` event with `correlation_key`, `timeout`, `timeout_edge_id` | `references/document-model.md` |
| Measure, or hand over a report | `show_dashboard`, `make_dossier` | |
| Present a journey: a video, a demo, a story | `show_film`; for an MP4 file, the `film` command explains how | |
| Illustrate a journey with pictures | `plan_illustrations`, then draw each prompt with your own image model if you have one, only when the user asks; see "Illustrating a journey" | |
| Sum a journey up on one page | `show_map`; to shorten or translate a drafted map, edit `structuredContent.map` and pass it back as `map` | |
| Hand over documents as files (a folder, a zip) | Put `index.html` beside them: a double click shows each journey's map and its workflows, and prints as PDF | `references/handover.md` |
| Find a worked example | | `references/examples.md` |

## The core loop

1. Write the document, starting from `assets/` or from the claims example.
2. Call `validate_document`. Fix every problem it lists, in its order, and validate again.
3. Script what each activity returns: an object keyed by activity name, as in `assets/refund-request.simulation.json`.
4. Call `simulate_workflow` with the workflow, the run's `input` (for example `{"customer_id": "C-1"}`) and the `simulated_outputs`. Give `events` when the workflow waits for one.
5. Read the result: the path taken, the decisions, the waits, and each failure with its code. Fix and repeat from step 2 until the run ends as expected.

A run ends `completed`, `failed` or `cancelled`, or rests at `waiting_event` or `waiting_human`.

## A minimal workflow

`assets/refund-request.awa.json` is a refund request: it waits for the customer's receipt for seven days, an AI agent assesses the refund under an outcome contract, and a decision table pays small refunds at once and sends larger ones to a person. `assets/refund-request.journey.json` is the journey above it, and `assets/refund-request.simulation.json` scripts the agent and the payment. What the workflow shows:

- **Roles name models by tier** (`tier:reasoning`, `tier:balanced`, `tier:fast`), never by vendor; the deployment maps tiers to models.
- **The outcome contract** is checked deterministically on every attempt: schema, then postconditions, then the budget. A rejected outcome is retried with the violated terms as feedback, up to `max_attempts`; then `escalate_human` hands the activity to a person.
- **The agent's outcome joins the run's data**: `amount` becomes data that the decision table reads, and decision outputs (`route`) join it too.
- **The decision** has a `default_output_edge_id` that leaves the node, so no case ends in `NO_ROUTE`.
- **The wait** correlates on `customer_id`, which must be in the run's data when the wait begins; its timeout edge leads to its own end.

In the journey, stage ids are short slugs, `complete_when` and goals read the journey's data, the last stage (or a stage with `"transitions": []`) ends the journey, and at least one trigger has `starts_journey: true`.

## Rules that keep documents valid

Validation has two stages, schema then integrity (specification 4.3), and an engine refuses to run a document that fails either.

- **Required fields.** A workflow needs `id`, `name`, `version` (`major.minor.patch`), `activities`, `edges`; an activity `id`, `name`, `role_id`, `actor_type`; an edge `id`, `source_id`, `target_id`; an event `id`, `name`, `event_type`; a role `id`, `name`, `actor_type`. A journey needs `id`, `name`, `version`, `subject` (`name`, `key`) and at least one stage with `id` and `name`. Set `"awa_version": "1.1"`.
- **Identifiers.** Every `id` and every reference to one is a UUID, unique among the nodes and edges of the workflow. Keep them stable across versions: replay and migration match nodes by id, and journeys name workflows by id. Journey stage, touchpoint and artefact ids are slugs: lowercase letters, digits, `_` and `-`.
- **Actor types** are `human`, `ai_agent`, `robot` and `application`. Point `role_id` at a role in `roles`, whose `ai_model_config.model_id` gives an AI agent its model.
- **References.** Edges join nodes that exist; each rule's `output_edge_id` and the `default_output_edge_id` are edges that leave that decision node; a `timeout_edge_id` leaves its event; `compensation.activity_id` names an activity that no edge targets.
- **Routing** (5.4). From a node, the first edge whose `condition` is true is taken alone; else the edge with `is_default: true`; else every edge without a condition, and several of those are a **parallel split**. For a choice, give conditions and one default. Join branches with `"join": "all"` on the node where they meet.
- **Decision tables.** One input entry per input column and one output entry per output column in every rule. Hit policies: `first`, `unique`, `any`, `priority`, `collect`, `rule_order`; with `unique` and `any`, overlapping rules that disagree fail with `DECISION_CONFLICT`. A node has a `decision_table` or a `decision_engine`, never both, and may add a `decision_model` with at least two options.
- **Events.** Event types that run are `start`, `intermediate`, `end`, `timer`, `message` and `signal`. A message or signal event needs `event_definition.name`. A timer needs `event_definition.duration` in weeks, days, hours, minutes or seconds (`PT30M`, `P7D`), never months or years.
- **Expressions** (section 6) are `path op literal` with `== != > >= < <=`, joined by `&&`, `||`, `!` and parentheses, plus `path exists`, `typeof path == number` and a bare `path` for truthiness. Paths are dotted (`order.total`); a bare word on the right is a string (`status == approved`).
- **Decision entries** (5.5.1) are tests on the column's property: `-` for any value, `> 100`, `[50..70)`, `"FR", "DE"` for any of, `in("a", "b")`, `not(< 18)`, `null`, `not null`, `contains("x")`, `starts with "x"`, `matches("^A")`.
- **Journeys.** Every `transitions[].to` and `enter_stage` names a stage; each touchpoint's `on` names exactly one of `event`, `activity` or `tool`; each exchange names an artefact; each sentiment rule has `change` or `measure`, never both, and a `waited` rule needs `longer_than`.
- **Policies stay out of documents.** Principals, the authorization policy and tool permissions belong to a deployment file, so the same workflow runs under different policies.
- **Extensions.** Unknown properties are kept and ignored; prefix your own with a namespace and a colon (`acme:cost_centre`).

## Pitfalls

- **`NO_ROUTE` in simulation.** Simulated activities return no business data unless `simulated_outputs` scripts them by activity name (`output`, `error` with `code`, or `attempts`, the retries of one execution, not the rounds of a loop). Script every value a condition or a decision reads.
- **A run that stops at `waiting_event`.** Give the awaited business event in `events`, with the correlation value in its data, or set `let_waits_time_out` to follow the timeout edge.
- **A correlated wait that never matches.** The `correlation_key` path must hold a value in the run's data when the wait begins, and the event's data must carry the same value.
- **A rejected outcome.** `CONTRACT_VIOLATION` and `VERIFICATION_FAILED` are not retried by `retry`: attempts after a rejection belong to the contract's `budgets.max_attempts` (default 3), and only `ai_agent` activities are re-executed.
- **Verification fails closed.** A `schema_only` criterion without an `expression` fails; nothing passes by default.
- **A journey that never starts.** No trigger with `starts_journey: true`, or the event data lacks the subject key.
- **A journey that loops.** Journey data accumulates, so a loop of stages ends only if the workflow that redoes the work resets the facts that send the journey back. Otherwise the host stalls the journey where it is (`journey.stalled` with `reason_code` `loop` and the `stages` it went round), and `simulate_journey` names it in `bounds_reached` with the record so far. One business event starts at most 100 runs, and a parallel split past a run's token bound fails with `TOKEN_LIMIT_EXCEEDED` (specification 19.11 and 13.1).
- **A join that waits forever** after an exclusive choice fails with `JOIN_DEADLOCK`. Use `join: all` only after a parallel split.

## Writing for readers

The reader of a report, a film or a pitch was not in the conversation. Every title, headline, label and sentence stands on its own: it names who or what it is about, what happened, and what a number counts.

- Write "6 of 8 members completed the journey “Workplace Pension Savings”", not "Six of eight reached the end".
- Write "The nine stages of the journey, and how far each of the eight members got", not "Nine stages, eight members".
- Read each title alone, out of its page. If it does not say who, what and of which journey, rewrite it, even if it gets longer. This holds in every language, and for the names and descriptions you give to stages, activities, goals and touchpoints.

## Reference files

Read the one the task needs; each is self-contained.

- `references/document-model.md`: every field of workflow and journey documents that matters, from the JSON Schemas: roles, activities, edges, events, decisions, contexts, service levels, tools, contracts, guardrails, journeys.
- `references/trust-and-compliance.md`: outcome contracts, verification, guardrails, evidence, the EU AI Act mapping, replay and evaluation.
- `references/examples.md`: the examples of the AWA repository and what each one shows.
- `references/handover.md`: the `index.html` to put beside documents handed over as files, so that a double click shows them.

To run workflows for real, with models, tools and people, use the AWA SDKs from the repository; its README gives the steps.

## Illustrating a journey

A touchpoint can be marked `moment_of_truth: true` when it decides how the party judges the organisation (an offer, a refusal, the first invoice), and a stage or a touchpoint can carry a `scene`: what a person would see there. Both are informative: a host ignores them and records the same events (AEP 0005).

Pictures make a film or a dossier look like the journey: a portrait of a fictional persona, one picture per stage, one per moment of truth.

1. Call `plan_illustrations`. Each item has a file name, a caption and an English prompt; moments of truth flagged `inferred` were suggested from the contacts that carry a decision, so ask the user to confirm them.
2. Only when the user asks, and only if you have an image model, draw each picture from its prompt, the same persona in each. You may make a prompt more concrete. Pictures cost money per image.
3. Say that the pictures are generated by AI. They must never depict a real customer, and they never go in an evidence report.
4. To put them in an MP4 film or a dossier, the user saves them under the plan's file names in one folder and, in a clone of the AWA repository, runs `node tools/video/illustrate.mjs collect <folder> --plan plan.json`, then `node tools/video/film.mjs --file journey-record.json --illustrations <folder>` or `awa dossier journey-record.json --illustrations <folder>`. Every picture is shown marked "Illustration generated by AI".
