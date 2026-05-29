---
name: "zcode-fix"
description: "Diagnoses and fixes ZCode desktop app issues on Linux — GPU crashes, broken shortcuts, stream errors, and broken configs. Invoke when ZCode fails to launch, desktop icon doesn't work, or ZCode shows JS errors/crashes."
---

# ZCode Fix Skill

Diagnoses and repairs ZCode desktop application on Linux when it fails to launch, shows JS errors, or has broken desktop integration.

## Quick Diagnosis

Run this first to identify the issue:

```bash
/home/roman/.local/opt/zcode/opt/ZCode/zcode --disable-gpu --no-sandbox 2>&1 | head -30
```

Check for these error patterns:

| Error Pattern | Cause | Fix |
|---------------|-------|-----|
| `GPU process launch failed: error_code=1002` | GPU process crash on Linux | Add `--disable-gpu --no-sandbox` to desktop entry |
| `render-process-gone: launch-failed, exitCode=1002` | Sandbox/GPU issue | Same as above |
| `deep-link 注册协议失败` | Protocol registration issue | Harmless warning, not the cause |
| `EPERM: operation not permitted, open '...zcode.desktop'` | ZCode tried to overwrite immutable file | **GOOD** — means `chattr +i` is working, no action needed |
| `ResponseStreamDisconnected` | Backend API proxy dropping streams | Use `builtin:zai` provider or accept reconnects |
| `model_catalog_json` missing | Config references non-existent file | Remove `model_catalog_json` line from config.toml |
| `chmod +x` issues | Desktop entry not executable | `chmod +x ~/.local/share/applications/zcode.desktop` |
| ZCode desktop icon doesn't open | Desktop file overwritten by ZCode | Apply `chattr +i` immutable lock (see below) |

## Fix: Desktop Icon Not Working

**Symptoms:** Clicking ZCode in Ubuntu app launcher does nothing.

```bash
# 1. Remove quotes from Exec path (causes launch failure on many Linux systems)
sed -i 's|Exec="/home/roman/.local/opt/zcode/opt/ZCode/zcode"|Exec=/home/roman/.local/opt/zcode/opt/ZCode/zcode|g' ~/.local/share/applications/zcode.desktop

# 2. Add --disable-gpu --no-sandbox flags if GPU crash
sed -i 's|Exec=/home/roman/.local/opt/zcode/opt/ZCode/zcode %U|Exec=/home/roman/.local/opt/zcode/opt/ZCode/zcode --disable-gpu --no-sandbox %U|g' ~/.local/share/applications/zcode.desktop

# 3. Refresh desktop database
update-desktop-database ~/.local/share/applications/ 2>/dev/null
```

**Desktop entry location:** `~/.local/share/applications/zcode.desktop`

**Verify:**
```bash
gtk-launch zcode 2>&1 | head -5
```

## Fix: GPU/JS Crash on Launch

**Symptoms:** ZCode shows JS error popup on launch, window closes immediately, `GPU process launch failed` in logs.

**Root cause:** Electron's GPU process crashes on Linux due to sandbox/display driver issues.

**Fix:** Update desktop entry to use `--disable-gpu --no-sandbox`:

```bash
cat > ~/.local/share/applications/zcode.desktop << 'EOF'
[Desktop Entry]
Name=ZCode
Comment=ZCode Desktop App
GenericName=Code Editor
Exec=/home/roman/.local/opt/zcode/opt/ZCode/zcode --disable-gpu --no-sandbox %U
Terminal=false
Type=Application
Icon=zcode
Categories=Development;IDE;TextEditor;
MimeType=x-scheme-handler/zcode;
Keywords=code;editor;development;ide;ai;
StartupWMClass=ZCode
StartupNotify=true
EOF

chmod +x ~/.local/share/applications/zcode.desktop
update-desktop-database ~/.local/share/applications/ 2>/dev/null
```

**Test:**
```bash
gtk-launch zcode
# OR
/home/roman/.local/opt/zcode/opt/ZCode/zcode --disable-gpu --no-sandbox &
```

## Fix: Broken Config References

**Symptoms:** ZCode crashes on startup with "No such file or directory" errors.

**Check for broken `model_catalog_json` references:**
```bash
grep -r "model_catalog_json" ~/.zcode/v2/acp-config/*/config.toml
```

**Fix:** Remove the broken lines:
```bash
for f in ~/.zcode/v2/acp-config/*/*/config.toml; do
  sed -i '/model_catalog_json/d' "$f"
  echo "Fixed: $f"
done
```

## Fix: Stream Disconnection Errors

**Symptoms:** `ResponseStreamDisconnected`, `failed to parse ResponseCompleted` during Codex agent use.

**Cause:** API proxy (e.g., `ocenza.com`) drops SSE streams for long responses.

**Options:**

1. **Switch to builtin:zai provider** (recommended — most reliable):
   ```toml
   model_provider = "builtin:zai"
   ```

2. **Accept reconnects** — Codex ACP has 5x retry logic, works for most requests.

3. **Try a different model** that generates faster responses.

## Reinstall ZCode from Official .deb

If ZCode is completely broken and needs a clean reinstall:

```bash
# 1. Kill all processes
pkill -9 -f ZCode 2>/dev/null
pkill -9 -f zcode 2>/dev/null

# 2. Backup config and sessions
mkdir -p ~/tmp/zcode-backup
cp -r ~/.zcode/v2/sessions ~/tmp/zcode-backup/ 2>/dev/null
cp -r ~/.zcode/v2/acp-config ~/tmp/zcode-backup/ 2>/dev/null

# 3. Download official .deb
wget -O /tmp/ZCode-2.12.0-linux-x64.deb \
  "https://cdn.zcode-ai.com/zcode/electron/releases/2.12.0/ZCode-2.12.0-linux-x64.deb"

# 4. Extract to home directory
mkdir -p ~/.local/opt/zcode
dpkg-deb -x /tmp/ZCode-2.12.0-linux-x64.deb ~/.local/opt/zcode

# 5. Create symlink
ln -sf ~/.local/opt/zcode/opt/ZCode/zcode ~/.local/bin/zcode

# 6. Create desktop entry with proper flags
cat > ~/.local/share/applications/zcode.desktop << 'EOF'
[Desktop Entry]
Name=ZCode
Comment=ZCode Desktop App
GenericName=Code Editor
Exec=/home/roman/.local/opt/zcode/opt/ZCode/zcode --disable-gpu --no-sandbox %U
Terminal=false
Type=Application
Icon=zcode
Categories=Development;IDE;TextEditor;
MimeType=x-scheme-handler/zcode;
Keywords=code;editor;development;ide;ai;
StartupWMClass=ZCode
StartupNotify=true
EOF

chmod +x ~/.local/share/applications/zcode.desktop

# 7. Install icons
mkdir -p ~/.local/share/icons/hicolor/{16x16,32x32,48x48,64x64,128x128,256x256,512x512,1024x1024}/apps
for size in 16 32 48 64 128 256 512 1024; do
  cp ~/.local/opt/zcode/usr/share/icons/hicolor/${size}x${size}/apps/zcode.png \
     ~/.local/share/icons/hicolor/${size}x${size}/apps/ 2>/dev/null
done

# 8. Refresh
update-desktop-database ~/.local/share/applications/ 2>/dev/null
gtk-update-icon-cache -f ~/.local/share/icons/hicolor/ 2>/dev/null

# 9. Launch
gtk-launch zcode &
```

## Make Desktop Entry Immutable (Permanent Fix)

**Problem:** ZCode's internal updater/crash recovery repeatedly overwrites the desktop entry back to its broken default (with quotes, without `--disable-gpu --no-sandbox`), making the desktop icon stop working again.

**Solution:** Make the desktop file immutable with `chattr +i` so ZCode cannot modify it.

```bash
# First, set up the correct desktop entry
cat > ~/.local/share/applications/zcode.desktop << 'EOF'
[Desktop Entry]
Name=ZCode
Comment=ZCode Desktop App
GenericName=Code Editor
Exec=/home/roman/.local/opt/zcode/opt/ZCode/zcode --disable-gpu --no-sandbox %U
Terminal=false
Type=Application
Icon=zcode
Categories=Development;IDE;TextEditor;
MimeType=x-scheme-handler/zcode;
Keywords=code;editor;development;ide;ai;
StartupWMClass=ZCode
StartupNotify=true
EOF

chmod +x ~/.local/share/applications/zcode.desktop

# Then make it IMMUTABLE — ZCode cannot overwrite this
sudo chattr +i ~/.local/share/applications/zcode.desktop

# Verify it worked
lsattr ~/.local/share/applications/zcode.desktop
# Should show: ----i---------e-------

# To later UNLOCK (if you need to edit it):
sudo chattr -i ~/.local/share/applications/zcode.desktop
```

**About the EPERM error in logs:** After applying `chattr +i`, you will still see this in ZCode's log:

```
error: Error: EPERM: operation not permitted, open '/home/roman/.local/share/applications/zcode.desktop'
```

This is **EXPECTED and GOOD** — it means the immutable lock is working! ZCode tried to overwrite the file but was blocked. The deep link protocol still registers successfully despite this error.

**Note:** After running `chattr +i`, even ZCode's updater cannot modify the file. If you ever need to change the desktop entry yourself, first run `sudo chattr -i` to unlock it.

## ZCode Binary Locations

| Item | Path |
|------|------|
| Binary | `~/.local/opt/zcode/opt/ZCode/zcode` |
| Desktop entry | `~/.local/share/applications/zcode.desktop` |
| Config | `~/.zcode/v2/` |
| Sessions | `~/.zcode/v2/sessions/` |
| ACP configs | `~/.zcode/v2/acp-config/<agent-type>/` |
| Crash logs | `~/.zcode/v2/crash/archive/` |
