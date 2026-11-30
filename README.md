# Alric for Claude Code

The Claude Code plugin of [Alric](https://alric.app), the iPhone app that blocks your distracting apps.

While Claude Code works on your Mac, Alric opens the apps of your mode on your iPhone. The moment Claude is done or needs you (a question, a permission), they lock again.

## Install

In Alric: **Settings › Connect Claude Code**. The app shows one line to paste in your Mac's Terminal; it adds this marketplace, installs the plugin and pairs your Mac with your iPhone. Then start a new Claude Code session.

Works with Claude Code in the Terminal and in the Claude desktop app (Code tab). Not with the claude.ai chat, nor with Claude Code sessions in the cloud.

## What it sends

Only these, to Alric's server (Paris):

- the event: working, done, waiting for you;
- a session number and the time.

Never your prompts, your files, your project names or anything Claude writes. The Mac's key stays in `~/.config/alric` (readable by you only).

## Remove

```
claude plugin uninstall alric@alric
claude plugin marketplace remove alric
```

Then remove the Mac in Alric (Settings › Connect Claude Code).

---

Alric is not affiliated with Anthropic. Claude and Claude Code are trademarks of Anthropic.
