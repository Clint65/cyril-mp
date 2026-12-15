# Verification by a subagent

How the hub checks a feature's criteria against the running application (workflows/review-feature.md).
`/run-us` follows the same protocol for its checkpoints and keeps its own copy: change both together.

## Why a subagent

Screenshots, page reads and server logs are heavy (a screenshot alone costs over a thousand tokens),
and the conversation only needs their verdict. The subagent does the checks and returns one line of
evidence per step.

## The brief

Spawn one Agent (general-purpose) with: the criteria to check, each with the steps that would show
it (from the feature's description, the summaries' "how to verify" and the README), how to start the
project, and this protocol:

1. Sort the steps: those a command can check (start, `curl`, logs, files), those that need a page in
   a browser, and those only the user can judge (taste, hardware, a native app, another machine).
   For page steps, look for a browser tool: Claude in Chrome (`mcp__claude-in-chrome__*`) or the
   desktop app's built-in browser (`mcp__Claude_Browser__*`). If they are deferred, load the ones
   you need in one ToolSearch call. Without a browser, page steps stay with the user.
2. Start what the steps need (dev server, API, containers) in the background on a port the user is
   not using, note its PID, and wait until it answers. Use a throwaway database or data directory
   when the steps write data. In a browser, open a new tab rather than reusing one of the user's.
3. Follow each step you can: run the commands; in the browser, navigate, click, fill forms, resize
   the window to phone width when the feature is about responsive layout, take a screenshot of each
   state the steps name, and read the console for errors. Do not click anything that opens a
   browser dialog (alert, confirm): it blocks the browser tools.
4. Stop what you started, by PID or port, never with a pattern that could kill the user's own
   processes, and remove the throwaway data.
5. Do not change the project's files: verify and report.
6. Report, for each criterion: met, failed, or left to the user; one line of evidence per step (the
   decisive line of a command output, what a screenshot shows, the console errors); and say whether
   a browser tool was available.

## When it returns

- It had no browser (no tool, or the extension not connected) and one is available now, for instance
  after the user reconnected it: send it back on the page steps only. Follow them yourself only if a
  verifier cannot reach a browser you can reach.
- Show the user the evidence lines and what is left to them. If they want to see a page, take that
  screenshot in the conversation. The user still decides: the checks inform the decision, they do
  not replace it.
