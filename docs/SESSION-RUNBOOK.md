# Session Runbook (presenters)

**The Agentic Development Team, Part 2: A Software Factory Light with Bob for Automated Bugfixing**

The session switches between **slides** and **live demo**. Participants follow
[`WORKSHOP-2.md`](WORKSHOP-2.md); every part there matches one part here and one slide
section. The focus is **bug fixing** (Parts 2–4). The SDLC team from Part 1 and how it
built `main` are a short recap with two videos. The Bug Factory has its own detailed
script: [`BUG-FACTORY-DEMO.md`](BUG-FACTORY-DEMO.md).

## Timeline (about 60 minutes)

About 15–20 minutes of slides and videos, then the live demo. After the "Your turn"
slide we stay in the demo; the slides only come back for takeaways and outlook.

| Time | Slides | What | Format |
|---|---|---|---|
| 0:00 | 1–2 | Title, agenda | Slides |
| 0:01 | 3–6 | Recap of Part 1 (tagged *From Part 1*): SDLC, agent team, the flow | Slides |
| 0:04 | 7 | **Video 1**: the team builds the Kanban board (4 min) | Video |
| 0:08 | 8–9 | Worktrees, **Video 2**: three features in parallel (3 min) | Video |
| 0:12 | 10–11 | "All green, and still broken", "Bug or feature?" | Slides |
| 0:14 | 12–16 | Bug Factory: factory idea, flow, "The Flow for bugs" (human gates), autonomy | Slides |
| 0:19 | 17 | "Your turn": QR code, participants create their copy | Slides |
| 0:20 | — | **Live**: bug → key → orchestrator files the issue → triage → fix → test → merge | Live |
| 0:45 | 18–19 | Takeaways, outlook | Slides |
| 0:48 | — | Q&A, participants keep working with WORKSHOP-2.md | |

If you are short on time, skip slide 13 (what is a software factory) and say the
autonomy message (slide 16) in one sentence while the fix runs.

**For people following live:** a fresh copy of the template already has the bug. They
can reproduce it (Part 2) without an API key. The Bug Factory needs their own Bob API
key, set up **before** the orchestrator files the issue (Part 3).

---

## Before the session

- [ ] Videos 1 and 2 are cut. Video 3 is optional.
- [ ] **A fresh template copy for the live demo**, for example `bug-factory-live`: only
  `main`, cloned, opened in Bob, `gh` on the right account. No key yet.
- [ ] **A backup copy** with the key set up and a finished fix PR, in case something goes
  wrong live.
- [ ] Your Bob API key in your password manager. Never show its value on screen.
- [ ] The workshop repo has `BOB_ENABLED=true` (`gh variable list -R tschechlovdev/watch-party-building-ai-agents`).
- [ ] Bob IDE: a fresh conversation in *SDLC Orchestrator Agent* mode, font size large.
- [ ] Browser tabs: your live copy (Issues, Actions, Pull requests), bob.ibm.com
  (API keys page), the app on `localhost:5173`, and the backup fix PR.

---

## Your turn — the participants' copy (live, 2 min)

On the "Your turn" slide, show **Use this template**, *Include all branches* unticked.
Say: "Your copy has the agent team from Part 1 and four features it built since
then. All reviewed, all green. And a bug. That's what today is about."

## Part 1 — recap and the two videos (12 min)

The slides from Part 1 carry a *From Part 1* tag: go through them quickly. Then:
"Here is how the team built what is on `main` now."

### Video 1 — The Kanban feature (4 minutes, already recorded)

Caption: **"Try it yourself: WORKSHOP-2.md → Build it yourself, A"**. The setup check
in the video says *17 passed*: that was the state before the features. On today's `main`
it is 93. Cut that shot or say so.

| # | Shot | Show on screen | Say |
|---|---|---|---|
| 1 | GitHub repo page | **Use this template**, *Include all branches* unticked | "Your own copy, so issues, Actions and Bobcoins stay yours." |
| 2 | Terminal | `git clone …` | |
| 3 | Bob | Mode list with the five SDLC agents | "The team from Part 1: orchestrator plus four specialists." |
| 4 | Bob | Orchestrator prompt with the Kanban issue URL | "One prompt. Everything else is delegated." |
| 5 | Split: Bob + workflow doc | `current-role:` switching pm → architect → engineer → reviewer | "One markdown file is the shared memory." |
| 6 | Bob | Engineer running `uv run pytest`; Reviewer verdict *Approved* | "The reviewer can only read code." |
| 7 | Browser | Board, drag a card to *Done* | "It works." |
| 8 | GitHub | PR, merge | "Every feature ends as a normal PR. A person merges." |

### Video 2 — Three features in parallel (3 minutes, already recorded)

Caption: **"Try it yourself: WORKSHOP-2.md → Build it yourself, B"**.

| # | Shot | Show on screen | Say |
|---|---|---|---|
| 1 | GitHub | The `feature` issues | "Features come in as GitHub issues." |
| 2 | Terminal | `git worktree add …` ×3 | "One folder per feature, one branch each, one shared history." |
| 3 | Screen grid | Three Bob Shell tabs, each with an issue URL | "Three teams at the same time." |
| 4 | GitHub | Three PRs | |
| 5 | Terminal | Merge conflict, Bob resolves it | "Parallel work has a price: integration." |
| 6 | Browser | Three filter rows stacked on top of each other | "Every PR fine on its own. Together: three toolbars." |
| 7 | Bob | The tidy-up prompt, then one toolbar | "Everything reviewed, everything green…" (cliffhanger) |
| 8 | Terminal | `git worktree remove …` ×3 | |

### Video 3 (optional) — Bob checks the fix in the browser (2 minutes)

A normal Bob conversation with the Playwright MCP server configured. Show it after
the live demo, only if there is time. There is no slide for it anymore.

| # | Shot | Show on screen |
|---|---|---|
| 1 | Bob | "Start the backend and the frontend. In the browser, tick 'Buy milk' in the list, open the board and check that the card is in Done. Take a screenshot." |
| 2 | Browser (driven by Bob) | The clicks, the board with the card in *Done* |
| 3 | Bob | Bob's answer with the screenshot |

---

## Parts 2–4 — live in your fresh copy (24 min)

### Part 2 — the bug appears (5 min)
1. Start backend and frontend.
2. Bob, new conversation in *Agent* mode:
   `Add 10 Todos to the app. Vary low, medium, high, the priorities and at least one todo due today.`
   Reload the page: ten todos, mixed priorities, one due today. Say: "Bob also helps with
   the boring parts, like test data."
3. List view: tick a todo as done.
4. Switch to **Board**: the card is still in *To Do*.
5. Say: "Every PR was reviewed and green. The bug is *between* the features: Kanban
   syncs `status → completed`, but nobody syncs `completed → status`."

### Part 3, step 1 — your key first (3 min)
Always before the issue: the factory only reacts to new `bug` issues while it is on.
1. Browser: bob.ibm.com → sign in → **API keys** → Create, type *Inference*. Show the
   page; use your prepared key and don't show its value.
2. Terminal: `./scripts/setup-bug-factory.sh`. Paste the key when asked: "Nothing
   appears while pasting. That's on purpose. No export, no file."
3. `gh secret list` and `gh variable list`: `BOB_API_KEY` and `BOB_ENABLED true`.

### Part 3, step 2 — the orchestrator files the issue (4 min)
1. New conversation, *SDLC Orchestrator Agent*:
   `When I tick a todo as done in the list view, it still shows up in "To Do" on the board.`
2. Point out: it recognises a bug (Step 0 of the orchestrator skill), names the
   `file:line`, and changes no code.
3. Answer "yes" when it offers to create the issue.

### Part 4 — triage and auto-fix (12 min)
1. Browser, the new issue: "🤖 Bob is triaging this bug", then the triage comment with
   root cause, fix options and a regression test (about 1 min). Labels:
   `bob-triaged`, `bob-autofix-candidate`.
2. Say: "Small, clear, and I am a collaborator: so Bob goes on and fixes it. For a
   complex bug it would stop here and wait for a person to add `bob-fix`."
3. Actions tab: the fix run with Engineer, Reviewer and the test gate (about 5 min).
   Fill the wait: show the triage comment, and go back to the gates ("Two gates, both
   human" on slide 15) in one sentence.
4. The PR `fix: … (#n)`: diff, regression test, `Fixes #n`. Don't merge yet.
5. Bob, new conversation in *Agent* mode:
   `Check out the pull request that fixes issue #<n>, so I can test the fix locally.`
   The backend reloads by itself (debug mode; if not, restart it). Reload the page,
   repeat Part 2: the card moves to *Done*. Say: "I test
   it before I merge. Bob proposes, I decide."
6. Merge the PR, then `git switch main && git pull`.
7. Bug #2 sits a few lines away in the same function. If triage or the fix PR mentions
   it too, say: "Bob found a second one. Participants: that's yours to try." Their
   copies are not affected.

---

## Before the demo, and at the end — slides

**Outlook:** only say what is confirmed about Bob's remote agents. The message: the
factory light already has the shape (event → agents in the cloud → PR); remote agents
move the same modes, skills and handoff files off the GitHub runner. Already today, for many agents on
your own machine: herdr with [bob-herdr-hooks](https://github.com/tschechlovdev/bob-herdr-hooks)
(link on the outlook slide).

**"How much autonomy?":** "Triage only, fix on request, auto-fix for small bugs, or
auto-merge without anyone looking. How far you go is your decision; there is no right
or wrong. Our advice: keep a person as the final gate. Don't go to the dark side of
the factory, even if it has cookies."

## During the hands-on

**Bug #2 (don't spoil it):** `main` has a second, hidden bug for participants: the due
date of a todo cannot be cleared (the × next to the date, or emptying the date field,
does nothing). Cause: `update_todo` in `routes.py` only stores `due_date` when it is
truthy, so `null` is ignored. Say only: "There is a second bug on main, about due dates.
Find it, and let your factory fix it."

**Point participants to WORKSHOP-2.md → Try it out:** "Pick what you want to try: build the next features with the SDLC
team, two of them in parallel with worktrees, find bug number two, or something new,
like a feature factory or Bob as a PR reviewer. New features bring new bugs between
features: that's what your factory is for. You don't need a perfect plan: tell Bob what you want and let Bob guide you.
Even for hard bugs: ask Bob to make hypotheses and test each one in its own subagent,
in parallel."

---

## Fallbacks

| Problem | What to do |
|---|---|
| Orchestrator starts the feature pipeline instead of reporting a bug | Stop it, start a new conversation and add "This is a bug." to the prompt |
| No triage run starts | `gh variable list` shows `BOB_ENABLED true`? Then `gh workflow run bob-bug-triage.yml -f issue-number=<n>` |
| The sync bug is not autofix-eligible | Add `bob-fix` live: that shows the human gate |
| Fix run is slow | Show the backup PR, come back to the live one in Q&A |
| A participant's own feature run: the Engineer may not edit `todo-app/` | Switch to *Engineer Agent* by hand, then `continue` in the orchestrator (WORKSHOP-2.md, Build it yourself A) |

## Reset after the session

```bash
gh pr close <fix-pr> --delete-branch
gh issue close <issue>
gh variable set BOB_ENABLED --body false
git worktree list && git worktree prune
```
