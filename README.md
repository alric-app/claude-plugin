# Alric for Claude Code

The Claude Code plugin of [Alric](https://alric.app), the iPhone app that blocks your distracting apps.

While Claude Code works on your Mac, Alric opens the apps of your mode on your iPhone. When Claude is done or needs you (a question, a permission), they lock again a few seconds later: 3 seconds, or about 35 seconds when Claude left commands running in the background, whose end may wake it up.

## Install

In Alric: **Settings › Connect Claude Code**. The app shows one line to paste in your Mac's Terminal; it adds this marketplace, installs the plugin and pairs your Mac with your iPhone. Then start a new Claude Code session.

Works with Claude Code in the Terminal and in the Claude desktop app (Code tab). Not with the claude.ai chat, nor with Claude Code sessions in the cloud.

Needs macOS. Best with an up-to-date Claude Code (2.1.335 or later). An older one still works, a little less precisely: after you stop Claude yourself with Esc, your apps lock again later (15 minutes at most) instead of within seconds, and a very old version may lock your apps for a few seconds while background sub-agents are still working.

## Update

```
claude plugin marketplace update alric
claude plugin update alric@alric
```

Then quit and reopen Claude Code (or the Claude desktop app): sessions already open keep the previous version's hooks.

## What it sends

Only these, to Alric's server (Paris):

- the event: working, done, waiting for you;
- a session number, the time and the plugin's version.

Never your prompts, your files, your project names or anything Claude writes. The Mac's key stays in `~/.config/alric` (readable by you only).

## Remove

```
claude plugin uninstall alric@alric
claude plugin marketplace remove alric
```

Then remove the Mac in Alric (Settings › Connect Claude Code).

---

Alric is not affiliated with Anthropic. Claude and Claude Code are trademarks of Anthropic.
