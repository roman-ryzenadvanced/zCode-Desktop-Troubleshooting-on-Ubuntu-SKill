# zCode Desktop Troubleshooting on Ubuntu Skill

A Trae AI skill for diagnosing and fixing ZCode desktop app issues on Linux/Ubuntu.

---

> 🏷️ **Limited** &nbsp;|&nbsp; **10% OFF Z.AI Coding Plan** &mdash; GLM 5.1 is a powerhouse for code generation. Get the discount through [Codex Launcher](https://rommark.dev/codex-launcher/).

> 🏷️ **Free** &nbsp;|&nbsp; **Xiaomi MiMo 2.5 Pro — Free API Access** &mdash; Limited-time, no credit card. This is the model that built this project. [Get it →](https://claw.rommark.dev/blog/xiaomi-mimo-2-5-pro-free-api-ocenza.html)

---

## What This Skill Fixes

- GPU/JS crashes on launch (exit code 1002)
- Broken desktop app icon not opening ZCode
- ZCode repeatedly overwriting desktop entry (use immutable lock fix)
- Stream disconnection errors during Codex agent use
- Broken config references (missing model catalog JSON files)
- Complete ZCode reinstall from official .deb

## ⚠️ Important: Make the Fix Permanent

ZCode's internal updater repeatedly overwrites the desktop entry, breaking the icon again. **After applying any fix, run:**

```bash
sudo chattr +i ~/.local/share/applications/zcode.desktop
```

This makes the desktop file **immutable** — ZCode can no longer overwrite it. You'll still see an `EPERM` error in logs (that's GOOD — it means the lock is working).

To unlock later: `sudo chattr -i ~/.local/share/applications/zcode.desktop`

## Try the Companion Agent

I created a fun agent called **「ZCode debug」** with TRAE Solo!

Click the link below to duplicate it and use it together with this skill:

🔗 **https://s.trae.ai/a/e164e1?region=sg**

## Usage

Import this skill into Trae AI. When ZCode fails to launch or shows errors, invoke the skill for instant diagnosis and repair.

## Files

- `SKILL.md` - The Trae skill definition with all fix procedures
