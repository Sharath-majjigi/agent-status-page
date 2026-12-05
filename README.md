# Status Page for Claude Code

A calm live page for long Claude Code tasks: the agent's steps as one map, from done to now to next. **Edit a step, add a follow-up, or override a decision, and the running agent follows at its next step.**

<p>
  <img src="docs/desktop-light.png" width="62%" alt="Status page in light mode">
  <img src="docs/phone-dark.png" width="30%" alt="Status page on a phone in dark mode">
</p>

## Install

```bash
claude plugin marketplace add Sharath-majjigi/agent-status-page && claude plugin install status-page@agent-status-page
```

Needs Node 18+. Sessions you start after installing get everything. In a session that was already open, run `/status-page:open`: Claude keeps the page current through a small command instead of its usual tools, and your edits reach it. Run `/reload-plugins` there too to also get edits between steps and Pause.

## Use

Give Claude a multi-step task, then run `/status-page:open`. The page fills in by itself from Claude's own task list, so it's never blank.

### See what it's doing

- **The map:** every step on one line: done, now, next. Tap a step to see what it's doing and the decisions it made there.
- **Decisions:** each one comes with a reason. Ones Claude is unsure about are marked *review*.
- **Screenshots:** when Claude looks at something in a browser or the simulator, the step it's on shows the screenshot right away.
- **Side sessions:** sessions Claude starts show as branches. Click one to open its page.

### Steer it

- **Edit the plan:** rename, reorder (drag), remove or add steps.
- **Change a decision:** click **Change** and say what to do instead.
- **Follow-ups:** add one to any step, even a finished one. It branches off the map and shows when Claude picks it up.
- **Pause / Resume:** Claude stops after what it's running now, and picks up where it left off, your edits included.

Your edits reach Claude between its steps, and wake it if it has stopped.

### Answer it

- **Questions:** Claude's questions show with their options, plus a box for your own words. Your answer goes straight to Claude.
- **Permissions:** *Allow*, *Deny* or *Always allow*, as in Claude Code itself. Unanswered for 10 minutes, Claude Code asks as usual. (Auto mode doesn't ask, so nothing shows.)

### When it's done

One line on what came out, an **Open** button for it (a file, a link, or a local server Claude started), and the last screenshot. If the server has stopped, it says *Not running*.

### History

The clock button opens the last 30 days, grouped by session, built to skim:

- **Needs you:** only what you must settle: a flagged downside, failing tests, unpushed commits.
- **One line per task:** Fixed, Added, Changed or Removed, a 5-word headline, and **proof** the page saw (tests, checked in the browser, pushed). Proof comes from the commands Claude ran, never from what it says.
- **Open a task:** Before / After / Catch in 6 words each, what it made, your images and its screenshots, the decisions, and a replay.

> Anyone with the page link can read the page and steer Claude. Keep it to yourself.

## How it works

A plugin with three parts: an MCP server with a few small tools the agent uses to update the page, hooks that hand your edits to the agent between steps (and notice the side sessions it starts), and a tiny local server that streams the page live. No dependencies, no accounts, no network calls.

## Privacy

The server listens on `127.0.0.1` only. Every request needs a random token that lives in `~/.agent-status-page/token` and in your page link, so nothing else on your network can read the page or steer the agent. State is kept in `~/.agent-status-page/`. The page can only open files Claude wrote or named in that task.

## Uninstall

```bash
claude plugin uninstall status-page@agent-status-page
```

MIT License
