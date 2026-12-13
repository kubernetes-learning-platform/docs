# Frontend ideas

**Status:** ideas from a brainstorm with Filip on 2026-12-13, not planned into a milestone yet (OPEN). Every idea that adds or changes a screen goes into the [Kubernetes lab interface](../DESIGN.md) design first, then into `web`. Labels follow the docs rules: **DECIDED**, **DEFAULT**, **OPEN**, **CALL**.

**Previews:** the design's last row, "Ideas, not planned yet", shows each idea in §3 to §6 except the optional challenge's own screen: `IdeaLesson`, `IdeaPredict`, `IdeaRecap` (recap, explain why and the challenge offer), `IdeaCheatSheet`, `IdeaDiff`, `IdeaTerminal` and `IdeaHome` ([DESIGN §8](../DESIGN.md#8-screens)). They are previews for discussion, not the decided design.

**Inputs:** [ADR 0002](../adr/0002-learner-driven-scenarios-and-scale-target.md) (scenarios and the helper), [DESIGN](../DESIGN.md), [FEATURES](../FEATURES.md), and an older local note, `kubernetes_learning_flow_ideas.md`, which proposed a lesson loop (theory, a small interaction, the lab, a state-based check, an optional challenge) and 12 topics in the order of the subject areas of Nigel Poulton's *The Kubernetes Book* (2026 edition). The note's lab ideas are our own; §7 keeps its topic list.

---

## 1. Why

Learners may never have used a terminal. A scenario drops them in front of a real cluster with a goal, and nothing teaches the concept or the commands it needs first. Even with every screen of the design built, Home holds little beyond the running session, and the lab has few tools around the terminal. Filip picked those three as the gaps; the canvas itself was not one of them.

- **For learners first** (DECIDED): ideas are judged by what they teach someone working alone. Graders see what a learner gets, so this also serves the demo.
- **Teach before asking** (DECIDED): a learner meets each command in a lesson, sees it explained and types it once, before a scenario expects it. The helper can explain more, but the platform doesn't depend on it.

## 2. Rules for every idea

| Rule | | Label |
|---|---|---|
| Works without an LLM | ADR 0002's rule holds: everything except the helper works with no LLM. AI parts are extras behind the helper's on/off switch and token budget. | DECIDED |
| Only checks gate Next | A scenario step passes on its cluster checks. Answers to questions never block Next, whoever grades them. | DECIDED |
| AI output is blue | Grading, feedback and cheat-sheet entries written by the helper are blue, because blue means the helper did it (DESIGN §1). Everything else uses the greys and white. | DECIDED |
| Content is reviewed | Lessons and the teaching parts of scenarios are files in the repo, reviewed in PRs like a scenario's manifests. | CALL |
| Scenario count | The demo keeps ADR 0002's 3 to 5 scenarios. The learning path and topic map are built to grow, with §7 as the long-term list. | DECIDED |

## 3. Learn: lessons before scenarios

A **Learn** section on Home, next to Scenarios (DECIDED). Each lesson is a short interactive presentation for one topic. ADR 0002 replaced lessons with scenarios; Learn brings lessons back beside them, not in their place, so it needs a new ADR that revises ADR 0002 (OPEN).

| Part | What the learner sees | How it could work |
|---|---|---|
| **Slides from the app's own pieces** (DECIDED) | Each slide has a title and a few sentences on the left, and the canvas and a terminal on the right, the same ones the lab uses. The canvas shows the concept, such as a Service's lines to its pods turning into empty rings when the selector stops matching. | A lesson is a script: slides, cluster states for the canvas, and the commands with their output. `web` plays it through the canvas and terminal, the way replay is a different source for the same screen (FEATURES §12, CALL). |
| **Command anatomy** (DECIDED) | A new command split into labelled parts, such as `kubectl` (the Kubernetes tool), `-n shop` (in namespace shop), `get` (read), `endpoints` (what kind of thing), `web` (which one). Then what it prints, with the lines that matter highlighted and explained. | Fields of a slide in the lesson's file. |
| **Practice terminal** (DECIDED) | The learner types the command on a practice terminal, and the lesson waits for it. "Type it for me" fills it in. A wrong namespace gets a real-looking error and one line on what to fix. | It answers the lesson's own commands from the script and says which ones it knows for anything else. Commands from a lesson go on the cheat sheet (§5). |
| **Predict** | The same prediction card as in scenarios (§4), answered by the scripted canvas. | |
| **Helper for follow-up questions** (DECIDED) | A Helper panel beside the slides, as in the lab, with a "Knows this lesson" label. It explains and answers questions about the lesson. Asked to look at or run something, it says a lesson has no real cluster and points to the scenario that has one. | Its prompt holds the whole lesson file and says there's no real cluster and the practice terminal knows only the lesson's commands (DECIDED). It also gets the current slide, the learner's practice-terminal history and their prediction (CALL). Answers only, with no tools that act; canvas notes may come later (CALL). Its own small budget per lesson, apart from the lab's (CALL). The lesson still plays in the browser; only the chat goes through `api`, where the LLM key lives (CALL). The lesson works the same with it off. |
| **No real cluster** (DECIDED) | A lesson opens at once: no queue, no sandbox, no wait. | It runs in the browser only, so lessons cost no capacity and work while every sandbox is busy. |
| **Linked to scenarios** (DECIDED) | Each scenario names the lessons it builds on. Home and the scenario's start screen suggest the lesson first. Nothing is locked. | A `lessons` field in `scenario.yaml`, next to `prerequisites`. |
| **How many** (DECIDED) | For the demo: "Start here: the terminal and kubectl", then one lesson per topic the demo scenarios use, such as Pods, Deployments and Services. About 4 to 6. | The rest of §7's topics come later. |

**OPEN:** where lesson files live (the planned `scenarios` repo, or beside them), how `api` serves them, whether `web` records lesson progress per account like `scenario_progress`, and how `api`'s agent loop runs a helper turn with no sandbox session behind it.

## 4. Teaching inside a scenario step

| Idea | What the learner sees | How it could work |
|---|---|---|
| **Predict the result** | At the start of a step, a card asks a question about what's about to happen, such as "Service web selects app=web-frontend. How many endpoints will it have?", with three or four answers. After you answer, the card marks the right one and says why, and the cluster shows it. Not graded beyond that. | Multiple choice, checked without AI. A step's `predict` field holds the question, the options, the answer and a short why. The step's `enter` and `faults` run only after you answer or skip, so the real cluster gives the answer (CALL). |
| **Explain why** | A free-text question, usually in the recap: "After your fix, Service web has one endpoint, not two. Why?" With the helper on, it reads your answer and replies in blue. With it off, you compare with a model answer. | A step's `explain` field holds the question and the model answer. The helper grades through a typed tool, so the reply counts against the token budget. Never blocks Next (DECIDED). |
| **Recap** | When a step's checks pass: the concept in two sentences, the commands you actually ran, and the ones worth remembering. Then Next. | A step's `recap` field holds the two sentences. Your commands come from the workstation's shell history through the harness (OPEN: how to capture them). Feeds the cheat sheet (§5). |
| **Optional challenge** | After the main steps pass, a "Challenge" offered next to finishing: a harder variation with no hints. | ADR 0002's format already has `optional: true` for a challenge step. The idea is the UI around it. The cost is content: its own starting state, checks and solution. |

**Considered, not kept:** a kubectl snippets panel in the lab (it overlaps the hints and the cheat sheet). A concept intro playing on the canvas before a step was dropped at first, then came back as lessons (§3).

## 5. Home

| Idea | What the learner sees | How it could work |
|---|---|---|
| **Learn** | The lessons with their length and progress, such as "Slide 3 of 6". | §3. |
| **Learning path** | Scenarios by stage, as the design's Home groups them (Beginner, Intermediate, Advanced), with a suggested next step, which may be a lesson: "Finish the Services lesson, then Expose a deployment". | Uses the `level` and `prerequisites` fields ADR 0002 already has, plus the scenario's `lessons`. Suggestions never lock (DECIDED). |
| **Topic progress map** | Which topics you've practised (Pods, Services, rollouts), and which are still "not yet". | A new `topics` field per scenario and lesson, filled from §7's list (CALL), and `scenario_progress` for what you passed. Fine-grained topics keep it useful with few scenarios. |
| **Session history and replays** | Past sessions with the scenario, date, time spent and steps passed, each with "Watch the replay". | A list over `sessions` and the event log, opening the Replay screen the design already has. OPEN: how long the event log is kept. |
| **Cheat sheet** | Commands grouped by topic and searchable: from lessons, from the scenario, the commands you ran, and anything the helper added for you. In the lab it's a third choice in the side panel: "Inspector / Helper / Cheat sheet" (CALL). | **Hybrid** (DECIDED): each lesson and scenario ships its commands, drafted with AI and reviewed by a person when it's written. Your commands from recaps are added on their own. When you ask, the helper adds entries for your step, shown in blue. Works with no LLM. **Storage** (Filip, DECIDED): one `cheat_sheets` row per learner, keyed by the user id as a foreign key to `users`, with an `entries jsonb` column. It holds only personal entries (commands you ran, helper additions); entries that lessons and scenarios ship stay in their files and are merged in when `api` reads the sheet, from what the learner has finished (CALL). EF Core maps the entries with `ToJson()`; writes use `xmin` as a concurrency token or a single SQL append, and skip a command already on the sheet (CALL). |

## 6. Lab tools

| Idea | What the learner sees | How it could work |
|---|---|---|
| **YAML diff on Apply** | Before Apply, the inspector shows what you changed against the live resource. After Apply, it shows what the cluster filled in or changed, such as defaults and status. | Two `ManifestRequest`s around `ApplyManifest`, compared in the browser. |
| **Terminal and canvas links** | Resource names in terminal output can be clicked to select that card on the canvas. A selected card offers ready commands (`describe`, `logs`, `get -o yaml`), placed at the terminal's prompt without running. | Names matched against the topology's entities in the browser. Placing a command sends `TerminalInput` without the Enter key. |
| **Terminal tabs per node** | Tabs for the workstation, `cp`, `w1` and `w2`. A node's tab opens `ssh <node>` from the workstation. A node that's down shows the cross on its tab. | One PTY per tab in the harness. `contracts` v0.1 has one terminal per session (`TerminalInput`, `TerminalOutput` and `TerminalResize` carry no terminal id), so it needs a new field, with the default meaning the main terminal. |

## 7. Long-term topic list

From the old note, in its order. The demo ships 3 to 5 scenarios and about 4 to 6 lessons drawn from it; the rest is where Learn and the path grow.

| # | Topic | Lab idea |
|---|---|---|
| 1 | Pods and containers | Deploy a pod from YAML; fix a wrong image |
| 2 | Inspecting resources | Diagnose a pod that won't start, from `describe` and events |
| 3 | Namespaces | Find a workload deployed into the wrong namespace |
| 4 | Deployments | Scale, delete a pod and watch the controller replace it |
| 5 | Services | A Service with no endpoints because its selector doesn't match |
| 6 | Configuration | A ConfigMap and a Secret; does a change need a restart? |
| 7 | Application diagnostics | A running pod that returns errors: `logs`, `--previous`, `exec` |
| 8 | Service discovery | DNS works in one namespace but not another |
| 9 | Rolling updates and rollback | A release that never becomes ready; roll back |
| 10 | Storage and StatefulSets | A claim that stays pending |
| 11 | API access and RBAC | Grant a developer the least access that works |
| 12 | Gateway API | Route and split traffic between two versions |

## 8. Before building

- **Design first:** the lesson screen and the Learn list, the prediction card, the explain-why card and its blue reply, the recap, the cheat-sheet panel, Home's path, map and history, the inspector's diff, and the terminal tabs.
- **A new ADR for Learn**, revising ADR 0002's "lessons become scenarios", with the lesson format.
- **ADR 0002 revision** for the new step fields (`predict`, `explain`, `recap`, `cheatsheet`) and the scenario's `lessons` and `topics`.
- **OPEN:** where lessons live and how they're served (§3); capturing the learner's commands for the recap; the event log's retention; several PTYs per session in the harness and the terminal id in `contracts`.
- **Where they fit** (CALL, settled when the milestones are re-cut): Learn and the teaching layer come with the first scenarios, the lab tools with the inspector, the history with the Replay screen, and the AI parts with the helper. Learn needs no sandbox, so `web` can build it before Milestone 2's join.
