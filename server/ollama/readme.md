mkdir -p ~/Library/LaunchAgents

cat << 'EOF' > ~/Library/LaunchAgents/com.ollama.env.plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.ollama.env</string>
  <key>ProgramArguments</key>
  <array>
    <string>/bin/sh</string>
    <string>-c</string>
    <string>launchctl setenv OLLAMA_HOST "0.0.0.0:11434"; launchctl setenv OLLAMA_ORIGINS "*"; launchctl setenv OLLAMA_MAX_LOADED_MODELS 3; launchctl setenv OLLAMA_CONTEXT_LENGTH 32768; launchctl setenv OLLAMA_KV_CACHE_TYPE q8_0; launchctl setenv OLLAMA_KEEP_ALIVE 30m</string>
  </array>
  <key>RunAtLoad</key>
  <true/>
</dict>
</plist>
EOF

launchctl unload ~/Library/LaunchAgents/com.ollama.env.plist 2>/dev/null
launchctl load ~/Library/LaunchAgents/com.ollama.env.plist


---

Check in zsh:
for v in OLLAMA_HOST OLLAMA_ORIGINS OLLAMA_MAX_LOADED_MODELS OLLAMA_CONTEXT_LENGTH OLLAMA_KV_CACHE_TYPE OLLAMA_KEEP_ALIVE; do echo "$v=$(launchctl getenv $v)"; done

---

3. Handle Startup Race Condition After Reboot (If Needed)
If Ollama is configured to Launch at Login, macOS can occasionally start the Ollama app a second before the LaunchAgent finishes running, causing Ollama to miss the variables after a cold reboot.
Open System Settings → General → Login Items & Extensions and verify whether Ollama starts automatically at login.
If Ollama ignores OLLAMA_HOST or OLLAMA_CONTEXT_LENGTH right after a reboot, either toggle off Launch at Login inside the Ollama menu bar icon (and launch it manually when needed) or verify with lsof -i :11434 in Terminal that it is listening on *:11434 rather than localhost:11434.
Verification: After a full Mac reboot, run lsof -i :11434 in Terminal; the NAME column should read *:11434 (confirming OLLAMA_HOST applied before Ollama started).
