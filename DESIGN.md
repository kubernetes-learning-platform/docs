# Design

How the app looks and speaks. Every screen in `web` follows this page.

- **Source:** the [Kubernetes lab interface](https://claude.ai/artifact/LTqCYa9CfJUoBPra1nRER5) design by Filip (2026-11-12, the sign-in states added and the copy reworded 2026-12-19): 19 screens, a component sheet and a token sheet. Anyone with the link can open it.
- **Copy for tools:** [`assets/design/`](assets/design/) has the same screens as HTML and their stylesheet, [`app.css`](assets/design/app.css), so a coding agent can read exact sizes and markup. Don't edit these files. Change the design first, then copy it here again.
- **In code:** `web/src/theme/` holds these values. `constants.ts` has the tokens and `theme.ts` turns them into the MUI theme.
- **Precedence:** when this page and the design disagree, the design wins; fix this page. [ARCHITECTURE](ARCHITECTURE.md) and [FEATURES](FEATURES.md) decide what the app does, and the design decides how it looks.

## 1. Rules

1. **One dark theme** (DECIDED). It doesn't follow the system setting, and there is no light theme.
2. **White is the action color.** A screen has one primary button, and it's white.
3. **Blue belongs to the helper.** If something is blue, the helper did it, is doing it, or is asking about it. Links, buttons, focus rings and statuses are never blue. The one exception is Google's logo on its sign-in button, which keeps Google's colors.
4. **A shape and a word carry every state.** Color repeats what they already say, so nothing depends on seeing color.
5. **Depth comes from tone.** Five greys step from the window up to a hovered control. No shadows, except under the canvas legend, and borders only where this page names them.
6. **Monospace only for what the cluster sees:** commands, resource names, YAML and output. Everything people read is in the system font.
7. **Nothing blinks.** A change draws one ring, once. Only the terminal cursor and the "helper is driving" dot repeat.

## 2. Colors

| Token | Value | Use | In the MUI theme |
|---|---|---|---|
| `--bg` | `#0A0A0B` | The window | `background.default` |
| `--surface` | `#151517` | Panels | `background.paper` |
| `--raised` | `#1F1F22` | Controls and cards on a panel | `surface.raised`, `secondary.main` |
| `--hover` | `#2A2A2E` | Hover, pressed, the selected segment | `surface.hover` |
| `--well` | `#0D0D0E` | Terminal, editor, text fields | `surface.well` |
| `--line` | white at 8 % | Borders on cards and between rows | `divider` |
| `--line-strong` | white at 18 % | Field borders, dashed outlines | `line.strong` |
| `--text` | `#F2F2F4` | Text, primary buttons, focus, selection | `text.primary`, `primary.main` |
| `--text-2` | `#A6A6AD` | Secondary text, quiet buttons | `text.secondary` |
| `--text-3` | `#8C8C94` | Hints, prompts, disabled | `text.hint` |
| `--edge` | `#6E6E76` | Lines in the diagram | `line.edge` |
| `--accent` | `#5AA7FF` | The helper, and nothing else | `helper.main` |
| `--ok` | `#3DD68C` | Running, ready, live, passed | `success.main` |
| `--warn` | `#F5B83D` | Pending, starting, reconnecting | `warning.main` |
| `--err` | `#FF6B63` | Failing | `error.main` |

## 3. Type

The system font on a Mac and Inter elsewhere. Sizes are in pixels at the browser's default.

| Style | Size / line | Weight | MUI variant | Example |
|---|---|---|---|---|
| Display | 40 / 44 | 600 | `h1` | The sign-in headline, at 34 / 40 |
| Title 1 | 28 / 34 | 600 | `h2` | "Scenarios", "Starting your cluster" |
| Title 2 | 22 / 28 | 600 | `h3` | The scenario's name in its panel |
| Title 3 | 17 / 24 | 600 | `h4` | The title of a row |
| Lead | 17 / 26 | 400 | `subtitle1` | A scenario's goal |
| Body | 15 / 22 | 400 | `body1` | |
| Small | 13 / 18 | 400 | `body2` | Statuses, details under a title |
| Smallest | 12 / 17 | 400 | `caption` | Inside diagram cards only |
| Code | 14 / 22 | 400, mono | `code` | Terminal. The editor is 13 / 20 |

Numbers that change, such as running time, use tabular figures.

## 4. Spacing, corners and motion

- **Spacing:** 4, 8, 12, 16, 24, 32, 48, 64.
- **Corners:** panel 14, card 10, control 8, pill 999. Large buttons and fields are 12, small buttons 7.
- **Panels** sit 10 px apart on the window color, 10 px from its edges.
- **Motion:** one ease-out curve, `cubic-bezier(.23, 1, .32, 1)`, always under 250 ms. Anything pressed scales to 0.97. With reduced motion turned on, nothing moves.
- **Focus:** a 2 px outline in the text color, 2 px away from the control.

## 5. Components

| Component | Looks like |
|---|---|
| Primary button | White, dark label, 600 |
| Default button | Raised grey |
| Quiet button | No background, secondary text; raised on hover. "Sign out", "End session" |
| Destructive button | No background, red label. Only where the action can't be undone |
| Button sizes | 36 px, large 48, small 28. Labels in sentence case |
| Text field | Label above it in small secondary text, well background, strong line. 36 px, large 48 |
| Pill | 24 px, raised, small text. For counts such as "1 of 2 passed" |
| Segmented control | Two or three choices in a well; the selected one is lifted. "Inspector / Helper" |
| Row | Title 3 with small text under it. Rows share one panel, with a line between them |
| Check row | An empty ring while pending. Passed fills it, ticks it and says "Passed" |
| Question card | The helper's question with two to five numbered options, then free text. Blue outline |
| Notice | Raised card with a status shape and one sentence. Floats over what it's about when there is a canvas |

Icons are drawn for this project: 16 px, 1.5 px stroke, round caps. The GitHub and Google logos on the sign-in buttons are theirs, at 18 px.

## 6. Status shapes

| Shape | Color | Means |
|---|---|---|
| Dot | ok | Running, ready, live |
| Ring | warning | Pending, queued |
| Half-filled ring | warning | In progress, starting |
| Triangle | warning | Needs attention, reconnecting |
| Cross | error | Failing, failed, not ready |
| Arrow into a line | error | Image pull blocked |
| Minus | hint | Terminating, off |
| Square | secondary | Ended |
| Check | ok | Passed, done |

A session shows the shape and its word beside the session's name: Queued, Starting, Live, Reconnecting, Ended, Failed.

## 7. The diagram

Drawn only from cluster state (ARCHITECTURE §4.4). On a dotted background:

- **Nodes** are lanes: name and role at the top left, status at the top right, address and pod count at the bottom. A node that isn't ready gets a heavier red outline, a tinted fill and a cross.
- **Pods** are cards in their node's lane, with a status shape, the name in mono and the status in words. The outline repeats the state: solid when running, dashed when pending, heavier when failing, dotted with the name struck through when terminating.
- **Ingress, Service, Deployment and ReplicaSet** are cards outside the lanes, with the kind above the name.
- **Edges:** solid for "Routes traffic to", dashed for "Manages". An edge to something that doesn't exist ends in a cross at an empty dashed outline. On each line from a Service, a shape says whether that pod is a ready endpoint, not ready, or not matched by the selector, which is written beside it.
- **Selection** is a white outline, and opens the resource in the inspector.
- **A status change** draws one ring around the card. A tag such as "8s ago" sits on its corner for ten seconds, and the same change is written out in the canvas's bottom left corner.
- **An injected fault** gets a white "Fault injected" badge, never red, so it doesn't read as a second failure.
- **The helper's markup** is its own blue layer: corner brackets, a thin leader and a tinted note. It's never a fill on the drawing, and one button hides it.

## 8. Screens

| Screen | Route | File in [`assets/design/`](assets/design/) | What it shows |
|---|---|---|---|
| Sign in | `/login` | `SignIn` | Headline, one sentence, "Continue with GitHub" in white and "Continue with Google" in grey, and who can sign in, centered |
| Sign in, refused or not finished | | `SignInNotAllowed`, `SignInFailed` | The same screen with a notice above the buttons: a red cross and what happened |
| Sign in, name only | | `SignInName` | The name field with one line under it, and one button, for local development |
| Home | `/` | `Home` | The running session on top with Resume and End session, then scenarios in Beginner, Intermediate and Advanced groups, then "Start a blank cluster" |
| Lab | `/session/[id]` | `Main` | Toolbar, then scenario panel, canvas over terminal, and the inspector or the helper |
| Lab, resource selected | | `LabSelected` | The inspector open on a resource, with its facts and YAML, Revert and Apply |
| Lab, checks passed | | `LabSolved` | Every check passed, Next unlocked |
| Queued, starting, ended, failed | | `LabQueued`, `LabStarting`, `LabEnded`, `LabFailed` | One message in the middle panel instead of the canvas and terminal |
| Reconnecting | | `LabReconnecting` | The canvas dimmed on its last state, with a notice over it; the terminal paused |
| Helper driving, waiting, off | | `LabActing`, `LabWaiting`, `LabOff` | Who is driving, in the middle of the toolbar. Blue outline and a Stop button while the helper acts |
| Other scenarios | | `LabPull`, `LabNode` | The same lab with a blocked image pull, and with a worker node down |
| Replay | `/session/[id]/replay` | `Replay` | The same lab, read-only, with a timeline |
| Components, tokens | | `Components`, `Tokens` | The sheets behind sections 2 to 6 |
| Ideas, not planned | | `IdeaPredict`, `IdeaRecap`, `IdeaCheatSheet`, `IdeaDiff`, `IdeaTerminal`, `IdeaHome`, `IdeaLesson` | Previews of [plans/frontend-ideas.md](plans/frontend-ideas.md), in the canvas's last row. Not planned, so `web` doesn't build them yet |

The `SignIn*` files only set a state on `SignIn`. The `Lab*`, `Replay` and `Idea*` files, except `IdeaHome` and `IdeaLesson`, only set a state on `Main`, which has the markup for all of them. The ideas use `Main`'s `idea` setting, which is `none` everywhere else.

**The lab's toolbar** (52 px): the way back, the session's name, its status and running time on the left; who is driving in the middle; the panel buttons and End session on the right. The app's header isn't shown there.

**The lab's panels:** the scenario is 264 to 340 px wide, the inspector and helper 328 to 420 px, the terminal 264 px high. Both side panels slide shut. Below 900 px the panels stack.

## 9. Wording

The voice is exact, calm, plain and brief. The design's Review board has the full guide, with the old and new wording side by side.

- **Exact:** name the resource, the node and the number: "Worker w2 didn’t join within the time limit".
- **Calm:** say what happened, why, and what to do next: "Your cluster didn’t start", then "The problem is on our side. Nothing you did caused it." No exclamation marks, no emoji, no "Oops" and no blame.
- **Plain:** everyday words around the Kubernetes terms, in whole sentences: "Your session starts automatically when a cluster is free. Keep this tab open."
- **Brief:** a button is a verb and an object, in two to four words: "End session", "Watch replay", "Start a new session". Sentences stay under 20 words.
- **One word per idea:** helper, driving, scenario, session, cluster. It's always the helper, never "AI" or "assistant": "This session’s helper budget is used up."
- **The helper** speaks in the first person, in one or two short sentences, and asks before it acts: "I’ll check what the node last reported."
- **Commands, resource names and output** appear exactly as typed or returned, in mono.
- Sentence case everywhere. Digits for counts, such as "1 of 2 checks passed". Contractions, with a typographic apostrophe: you’re, didn’t, can’t.
- The design has the kubelab wordmark in the top bar, where the app's name used to be in text.

## 10. Where the app differs for now

| Where | Difference | Until |
|---|---|---|
| Home | Titled "Your cluster", with only the running session or "Start a blank cluster" | Scenarios exist |
| Lab | The toolbar, one message per state and the canvas; no terminal or panels | web#20 for the terminal, later milestones for the panels |
| Lab toolbar | The way back says "Home" instead of "Scenarios" | Scenarios exist |
| Top bar on sign-in and home | "Kubernetes Lab" in text instead of the kubelab wordmark | Not planned yet (OPEN) |
