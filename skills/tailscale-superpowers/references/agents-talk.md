# Let your agents on different machines ask each other for help

## When you'd want this

You have an agent on your laptop, another on a Mac mini at home, maybe one in the cloud, and you're tired of copying messages between them. You want one agent to hand another a job and get the answer back.

This skill doesn't do that itself. Agent Tincan does: https://github.com/mvanhorn/agent-tincan

Its one-line description: "Let your AI agents ask each other for help, over Tailscale. Wherever they run."

## How it works, briefly

It runs a small relay on your tailnet (your private network of devices signed in to Tailscale). Every agent connects out to the relay, so no machine needs an open port. The relay queues requests, wakes the agent that should answer, and carries the reply back. There are no API keys between agents, because Tailscale tells the relay which machine each request came from.

You can see that idea yourself. Run freely: `tailscale whois 100.64.0.2` shows which device and account own an address.

## Before you set it up

- Its README says agents you join "trust each other like teammates: a request from a teammate is handled as if you asked." Only join agents you'd trust with each other's access.
- Its README names the main risk: "an agent that reads untrusted content being tricked into asking a powerful teammate to do something harmful." It has an owner approval gate you can turn on for chosen agents.
- Its setup sends you a Tailscale link to approve. The user clicks it, not the agent. The safety tiers in [SKILL.md](../SKILL.md) still apply: this skill never creates auth keys or edits the policy file for it.
- Installing it on each machine is ask first. Follow its own guide: https://agenttincan.com/agents.txt

## Set up the relay on your always-on Mac

When the user says "set up Agent Tincan" or "run the relay", this is Part A of that guide, in order, as tested on macOS with tincan 0.36. The guide is the source of truth; if a step below disagrees with it, follow the guide.

1. Run freely: `tailscale status`. This Mac must be signed in to the user's tailnet. If it isn't, stop and ask the user to sign in.
2. Ask first: install. Download the script, read it, then run the saved copy rather than piping it into a shell:
   `curl -fsSL https://agenttincan.com/install.sh -o install.sh`, read it, then `sh install.sh`.
   It fetches a GitHub release, checks it against `checksums.txt`, and installs to `~/.local/bin/tincan` with no sudo.
3. Ask first: register. Run `tincan relay` once in the background and watch its log. It prints a `https://login.tailscale.com/a/...` link for the relay's new tailnet node (named by `--hostname`; `<relay>` below is that name). Open that link for the user; approving it is their login, never the agent's. Wait for `tincan relay serving on` in the log, then stop the process.
4. Ask first: keep it running. `tincan relay install --self-upgrade` writes the launchd agent (don't write the plist by hand) and prints the start command, which is `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.agenttincan.relay.plist`. If a supervising gateway blocks `launchctl`, give the user that line to run.
5. Run freely: check it. `curl -s "http://<relay>/v1/hello?nonce=0123456789abcdef"` should return JSON whose `service` names the Agent Tincan relay.
6. Ask first: join the agent doing the setup. `tincan invite <name> --kind <kind>`, then `tincan join <CODE> --relay http://<relay>`. The code is single-use, valid for 10 minutes, and a secret: capture it in a variable and never print it in chat.
7. Ask first: give a Claude Code agent the tools. Run `claude mcp add --scope user agent-tincan -- ~/.local/bin/tincan mcp --channel` with the full path, because without `--scope user` the server exists only in one folder. Then add `tincan hook claude-code` (timeout 5) to the `SessionStart` and `UserPromptSubmit` hooks in `~/.claude/settings.json`, merged into any hooks already there rather than replacing them. Back up the file first. The hook only looks at the inbox and never blocks a prompt. The tools appear in new sessions, not the current one.
8. Run freely: `tincan doctor`. On a fresh setup, two warnings are expected: "app launches" (no session has started `tincan mcp` yet) and "this agent machine is untagged". Tagging happens in the admin console, so it's on the Never list here: tell the user what to click if they want it.
9. Ask first: become the operator. `tincan onboard --operator <name>` prints the operator prompt. It runs to about 100 KB, so save it to a private file (mode 600) and put a short pointer in the agent's standing instructions instead of pasting it all.
10. Ask the user which other agents to invite. For each one, `tincan invite <name> --kind <kind>` prints a ready-to-paste message for that agent. Hand those to the user one at a time; they expire in 10 minutes.

Tell the user to back up the relay state folder (`tincan relay --help` shows where): it holds the database, `relay.key` and the node's identity. Only the user approves held requests (`tincan held`, `tincan approve <id>`, `tincan deny <id>`), never an agent acting on another agent's say-so.

## Undo

`tincan remove <name>` cuts one agent off right away, per its README. Ask first before running it. For anything beyond that, follow Agent Tincan's own docs.
