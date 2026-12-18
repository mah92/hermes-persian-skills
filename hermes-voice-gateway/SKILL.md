---
name: hermes-voice-gateway
description: "Use when installing the speakerphone voice gateway."
version: 1.0.0
author: mah92
license: MIT
metadata:
  hermes:
    tags: [voice, speakerphone, gateway, platform, asr, tts, persian, headless]
    related_skills: [hermes-persian-stt, hermes-persian-tts, hermes-soroush-messenger]
---

# Hermes Voice Gateway (Speakerphone)

Adds a `voice` platform to Hermes Gateway: an Anker PowerConf (or any USB/Bluetooth
conference mic) works like a chat — mic live, hardware mute ends the utterance,
offline Shenava ASR, speaker identification/enrolment, Hermes session, Chatterbox
Persian TTS back to the speaker. It is a standard **platform plugin** (like Bale /
Soroush): the gateway owns sessions, tools, memory, cron and reply routing.

- Gateway repo: https://github.com/mah92/hermes-voice-gateway
  (`hermes_voice/` = audio loop, ASR, gallery, TTS; `gateway_plugin/` = platform adapter)
- The voice loop runs as a child process over JSON lines (`hermes_voice.bridge`):
  `stdout {"type":"utterance","text":"<name>: ..."}` → gateway message;
  `stdin  {"type":"reply","text":"..."}` → spoken by TTS.
- Do NOT run a separate `hermes-voice.service`: the gateway spawns it.

## Quick install

```bash
git clone git@github.com:mah92/hermes-voice-gateway.git ~/AI/hermes-voice
# 1) config.json: models + audio device + TTS command
# 2) install the plugin into the profile:
~/AI/hermes-voice/gateway_plugin/install.sh <profile>
# 3) profile config.yaml (profile plugins dir is ~/.hermes/profiles/<p>/plugins):
#    plugins.enabled: + platforms/voice
#    platforms:
#      voice:
#        enabled: true
#        home_channel: {platform: voice, chat_id: speakerphone, name: Speakerphone}
# 4) restart the gateway, then check the bridge child is running:
ps -ef | grep hermes_voice.bridge
```

`config.json` essentials:
- `asr.offline_dir`: Shenava-Koochik non-streaming model dir (`model.int8.onnx` + `tokens.txt`)
- `tts.command`: Chatterbox FA binary; `tts.voice`: reference wav; `tts.sink`: e.g.
  `bluez_output.<MAC>.1`
- `audio.sources`: `["pulse:bluez_input.<MAC>.0", "alsa:plughw:2,0"]` (PipeWire names the HFP
  source `bluez_input.<MAC>.0`, not `bluez_source.*`). Before opening it the engine switches
  the bluez card to `headset-head-unit`.

## Headless box (no desktop login)

Without an active graphical session the audio stack and Bluetooth are unavailable if
you only rely on the seat ACL / WirePlumber defaults:

```bash
sudo usermod -aG audio <user>                  # /dev/snd without a seat session
sudo rfkill unblock bluetooth                   # persisted by systemd-rfkill
sudo sed -i 's/^#\?AutoEnable *=.*/AutoEnable=true/' /etc/bluetooth/main.conf
sudo systemctl restart user@<uid>              # CAUTION: kills everything under the user session
```
- `~/.config/wireplumber/bluetooth.lua.d/55-no-logind.lua`:
  `bluez_monitor.properties["with-logind"] = false` (must be < 90; 99 loads after enable_all).
- `/var/lib/gdm3/.config/wireplumber/bluetooth.lua.d/55-disable-bluetooth.lua`:
  `bluez_monitor.enabled = false` — the gdm greeter must not own BlueZ audio profiles
  (`RegisterProfile ... NotPermitted` / "Multiple sound server instances" otherwise).
- `/etc/systemd/system/powerconf-connect.service` (system, oneshot, `bluetoothctl connect <MAC>`
  retry loop) connects the speakerphone at boot.

## Gateway-side requirements (hermes-agent patch)

On a fresh Hermes checkout apply these two small changes in `~/.hermes/hermes-agent`:
1. `gateway/platforms/base.py`: `BasePlatformAdapter.delivers_platform_notices = True`;
   `gateway/run_notifications.py::_deliver_platform_notice` returns early when the adapter sets
   it `False`. The voice adapter sets `False` — otherwise a setup notice ("no home channel
   configured; run /sethome") is spoken by TTS over the user's actual answer.
2. The adapter's native `message_id` must be unique across restarts
   (`voice-<time_ns>-<seq>`), else the gateway refuses later turns:
   `Native message 1 refused: its id is already admitted with other content`.

## Verify

```bash
cd ~/AI/hermes-voice
./run.sh calibrate --seconds 2          # source probe; muted mic shows floor -90 dBFS
./run.sh test-asr <your-reference.wav>   # e.g. assets/voice/ref-sample.wav (not committed)
journalctl --user -u hermes-gateway-<profile> -n 50 --no-pager | grep -E 'hermes_voice|\[voice\]'
```
Speak, then press the hardware mute button: the transcript (`utterance (mute, ...): ...`)
reaches a gateway session with `source=voice`, and the reply is spoken. Unmuting the mic
during playback stops the TTS immediately (prevents a readback loop).


## Agent profile rules (thinking off -> delegate)

The speakerphone agent runs with thinking disabled: `model.default: deepseek-flash` and
`agent.reasoning_effort: none` in `~/.hermes/profiles/<profile>/config.yaml`. A no-thinking
model is quick but plans poorly, so the profile must carry a standing rule that execution is
delegated to subagents instead of being done directly:

1. Append to `~/.hermes/profiles/<profile>/SOUL.md` (idempotent, skip if the heading exists):

```markdown
## قانون delegation (thinking خاموش)
مدل این پروفایل با thinking/reasoning خاموش اجرا می‌شود. برای همین کارها را خودت مستقیم انجام نده: هر کار اجرایی (خواندن یا جست‌وجوی فایل، اجرای دستور، تحقیق وب، ویرایش کد و …) را با ابزار delegate_task به یک ساب‌ایجنت بسپار و فقط نتیجه را جمع‌بندی کن و پاسخ بده. گفتگوهای کوتاه و پرسش‌های ساده را می‌توانی خودت جواب بدهی.
```

2. Add one line to the profile memory `~/.hermes/profiles/<profile>/memories/MEMORY.md`
   (keep the file under the profile's `memory_char_limit`, default 2200 chars — drop stale
   entries if needed):

```text
thinking/reasoning این پروفایل خاموش است (reasoning_effort: none)؛ کارهای اجرایی را خودت انجام نده و به ساب‌ایجنت‌ها (delegate_task) بسپار.
```

## Public release hygiene

The repo is public (`mah92/hermes-voice-gateway`): keep private data out before the first
push, and audit the FULL history (not only HEAD) with a read-only subagent for tokens,
chat/user IDs, IPs, device MACs, `/home/...` paths, personal names and voice recordings.

- Track only `config.example.json` (placeholders `<MAC>`, `<profile>`, `<user>`, `~`);
  `config.json`, `assets/voice/`, `gallery/`, `logs/`, `cache/`, `models/` stay in `.gitignore`.
- Use the GitHub handle as author, neutral test fixtures, add `LICENSE` + `requirements.txt`,
  and make README claims match the code (offline non-streaming ASR, not "streaming partial").
- If history leaked anything: delete the GitHub repo and push a fresh single commit with a
  noreply identity — force-push is not enough once the old commits were public or cloned.
- Scrub public skill copies too (placeholders instead of MAC / local user / profile name).
- After pushing, verify the remote tree (`gh api repos/<owner>/<repo>/git/trees/main?recursive=1`)
  has no wav/config and `gh api .../commits` shows one commit.

Checklist with the categories to scan: `references/public-release-hygiene.md`.

## Troubleshooting

| Symptom | Fix |
|---|---|
| "no home channel" spoken | set `platforms.voice.home_channel` + adapter `delivers_platform_notices = False` (gateway patch above) |
| `Native message 1 refused: its id is already admitted with other content` | unique `message_id` per utterance in `adapter.py` |
| `No module named 'numpy._core._multiarray_umath'` in bridge | strip `PYTHONHOME`/`PYTHONPATH`/`VIRTUAL_ENV`/`CONDA_PREFIX` from the child env (adapter does) |
| `pulse source not found` / silence | BT not connected or card on A2DP; switch to `headset-head-unit`; `pactl list short sources` |
| mic floor -90 dBFS | hardware mute is on (that is the "end utterance" signal) |
| capture never starts | `ls /run/user/1000/pulse/native`, user not in `audio` group, or gdm owns bluetooth |
| plugin not loaded | user plugins for a profile live in `~/.hermes/profiles/<p>/plugins/`, not `~/.hermes/plugins/` |
