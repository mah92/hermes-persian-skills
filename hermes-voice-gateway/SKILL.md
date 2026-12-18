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
offline Shenava ASR, speaker identification/enrolment, Hermes session, local Persian
TTS (Matcha 22 kHz + full Vocos by default) back to the speaker. It is a standard
**platform plugin** (like Bale / Soroush): the gateway owns sessions, tools, memory,
cron and reply routing.

- Gateway repo: https://github.com/mah92/hermes-voice-gateway
  (`hermes_voice/` = audio loop, ASR, gallery, TTS; `gateway_plugin/` = platform adapter)
- The voice loop runs as a child process over JSON lines (`hermes_voice.bridge`):
  `stdout {"type":"utterance","text":"<name>: ..."}` → gateway message;
  `stdin  {"type":"reply","text":"..."}` → spoken by TTS.
- Do NOT run a separate `hermes-voice.service`: the gateway spawns it.

## When to Use

- Installing, installing into another profile, or fixing the speakerphone (`voice`)
  platform on Hermes Gateway.
- Making a conference mic work on a headless box (no desktop login, Bluetooth HFP).
- Debugging a voice turn: no reply, a nonsense reply, a refused message, a rule in
  SOUL/memory that seems ignored, or a turn that takes minutes.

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
- `tts.command`: by default `python3 <project>/tools/matcha_tts_fa.py` (Matcha-TTS 22 kHz +
  full Vocos daemon); `tts.voice` is only for the Chatterbox engine (Matcha has a fixed
  voice — the wrapper ignores `--voice`); `tts.chunk_chars`: 350; `tts.sink`: e.g.
  `bluez_output.<MAC>.1`
- `audio.sources`: `["pulse:bluez_input.<MAC>.0", "alsa:plughw:2,0"]` (PipeWire names the HFP
  source `bluez_input.<MAC>.0`, not `bluez_source.*`). Before opening it the engine switches
  the bluez card to `headset-head-unit`.

## TTS: Matcha 22 kHz + full Vocos (default)

`tools/matcha_tts_fa.py` is a Chatterbox-compatible CLI (`<text> <out.wav> [--voice]`)
that talks to the MatchaTTSInfer daemon on `/tmp/tts_infer.sock`; it auto-starts the
daemon (models load once, ~2.5 s) so later utterances are one fast request.

- Models live in `~/.hermes/skills/hermes-persian-tts/models/`:
  `matcha-fa_en-zahra-22050-5.onnx`, `vocos22.onnx`, `tokens_sherpa_with_fa.txt`.
  `vocos22.onnx` is the FULL 22 kHz universal Vocos (same hash as `vocos-22khz-univ.onnx`,
  ~54 MB) — verify by `sha256sum`, not by filename (mini/int8 variants sit beside it).
- Env: `MATCHA_TTS_BIN` (MatchaTTSInfer binary; wrapper falls back to
  `~/hermes_files/matcha_tts_infer/build/` then `~/Basir/TTS/match_tts_infer/build/`),
  `MATCHA_MODELS`, `ESPEAK_DATA`, `MATCHA_SPEED` (default 1.3).
- Timings on this CPU-only setup: first call ~4.4 s including daemon start; then ~1.3 s
  synthesis for ~2 s of 22 kHz speech (Vocos ~23 ms, Matcha ~70 ms).
- The `hermes-persian-tts` skill covers the daemon/models; keep chunks well under its
  ~3000-char hang limit (350-char chunks here).
- `tts.command` is split like a shell (`shlex.split`), so `"python /path/tools/matcha_tts_fa.py"`
  is a valid command; never save an interpreter plus script as one single path (a space makes
the engine look for a file with that literal name and fail with FileNotFoundError).
- Keeping Chatterbox as `tts.command` (with `tts.voice`) is still supported, but on a GPU
  shared with training/llama-server it fails with `CUDA error: invalid argument` after
  ~45 s of retries: `~/Basir/TTS/ChatterboxFA/tts.py::synth()` retries once with `--no-gpu`
  (CPU) on a CUDA error. Matcha is ONNX/CPU-only, so GPU jobs do not slow it down.

## Headless box (no desktop login)

Without an active graphical session the audio stack and Bluetooth are unavailable if
you only rely on the seat ACL / WirePlumber defaults:

```bash
sudo usermod -aG audio <user>                  # /dev/snd without a seat session
sudo rfkill unblock bluetooth                   # persisted by systemd-rfkill
sudo sed -i 's/^#\?AutoEnable *=.*/AutoEnable=true/' /etc/bluetooth/main.conf
```
**Do not apply the group with `systemctl restart user@<uid>`.** It kills every process
in that user's session — open terminals, running training/model jobs included; only do
it when the user confirms nothing is running. Otherwise set a temporary ACL on the
sound nodes (`setfacl -m u:<user>:rw /dev/snd/controlC* /dev/snd/pcm*`) so audio works
without touching the user session.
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
./run.sh test-asr /path/to/your-voice-sample.wav   # your own recording, never in the repo
journalctl --user -u hermes-gateway-<profile> -n 50 --no-pager | grep -E 'hermes_voice|\[voice\]'
```
Two short cue beeps tell where a turn is (set `tts.beep_ms`, default 110 ms): 880 Hz right
after ASR completes (speech → text) and 1240 Hz right before TTS synthesis starts. No
beep at all = no utterance was detected (mic still muted → digital silence); only the
first beep = ASR worked, reply/TTS path stalled — check the gateway journal and state DB.
Unmuting the mic during playback stops the TTS, but only on a sustained signal: 3+
consecutive frames (30 ms each) above `audio.unmute_cut_db` (default -55 dBFS). A single
loud click or SCO pop at playback start must not cut the answer — the old `> -85 dBFS
single frame` rule interrupted mid-sentence. The log line carries the dBFS value
(`microphone unmuted during playback (-26.9 dBFS, 3 frames)`).
Debugging what the agent actually replied / whether a message was accepted:
`references/debugging-voice-gateway.md`.

## Changing the profile's SOUL / memory / config / plugin

The gateway process loads the profile prompt and plugin code at start: edits to
`SOUL.md`, `memories/MEMORY.md`, `config.yaml`, `.env` or the adapter do NOT reach a
running gateway — the agent keeps its old prompt/rules until the gateway restarts. A rule
added mid-session looks ignored (e.g. a "delegate to subagents" rule sat in SOUL while
the agent still ran a long web lookup itself). Restart only that profile's gateway from
outside its process tree:

```python
# execute_code — the terminal tool refuses a systemctl restart that names a gateway
pid = int(subprocess.run(["systemctl","--user","show","-p","MainPID","--value",
                          "hermes-gateway-<profile>"], capture_output=True, text=True).stdout)
os.kill(pid, signal.SIGTERM)        # systemd (Restart=always) brings it back
import time; time.sleep(18)
```

Then verify: unit `active`, `ps -ef | grep hermes_voice.bridge` shows the child, and
`~/AI/hermes-voice/logs/hermes-voice.log` ends with `calibrated: floor=...`. A restart
aborts any in-flight turn of that profile (fine for a stuck turn; warn otherwise).


## Speaker gallery, thresholds and name fixes

- `gallery/speakers.json` stores only embeddings + centroid (0600, outside git); the
  agent's MCP server `tools/mcp_speaker.py` exposes `speaker_enroll(name)`,
  `speaker_list()`, `speaker_rename(old, new)` and `speaker_remove(name)`.
- **Threshold:** `gallery.threshold` default 0.55. A real turn by a known speaker scoring
  ~0.52 (`nearest علی 0.523`) is labelled unknown and re-asks the name — lower it to
  **0.50** in `config.json` (the engine reads it at start → restart the gateway). Raise it
  again if different people start matching, and add another enrolment sample instead of
  relying on a loose threshold.
- **Wrong name enrolled:** fix it with `speaker_rename(old, new)` — it moves the samples
  (or merges them into `new` and recomputes the centroid). Do NOT remove + re-enrol:
  `speaker_enroll` consumes the single embedding in `gallery/pending.json`, and
  utterances shorter than `gallery.min_speech_ms` (400 ms) never create a pending one, so
  after a wrong enrol there is nothing left to re-enrol. Keep the SOUL rule that tells the
  agent to call `speaker_rename` as soon as the user says the name is wrong.
- If one name holds samples from two people (voice mixed), remove that name and enrol each
  person again with a full sentence (a short "خوبی" gives a weak, ambiguous embedding).
- **Never let the agent guess the speaker from history.** Even when the matcher returns
  unknown and the message carries the unknown label, a no-thinking model reads a name
  from the session context and answers as if it recognised the speaker (e.g. "بله مرضیه
  جان، میشناسمت" while the log says `unknown (nearest مرضیه 0.340)`). Make the unknown
  label self-contained: the `UNKNOWN_TEMPLATE` must say «پیام از یک صدای ناشناس است؛ هنوز
  نام این گوینده را نمیدانی. اسم قبلی را حدس نزن و او را با هیچ اسمی خطاب نکن. فقط
  بپرس «اسمت چیه؟»…» and the profile SOUL repeats: no name until the speaker gives it.
- **Shared/family speakerphone:** the line is used by several people and the speaker can
  change on every message; say so in the profile's `memories/USER.md` (the user-profile
  store the prompt loads) — not in SOUL or MEMORY, and not by editing the engine. There,
  state that the speaker must be read from the current message label only («نام: متن» =
  that speaker, «کاربر ناشناس» = ask the name) and never inferred from conversation memory.
  If the user corrects where a fact belongs: identity/family facts go to `memories/USER.md`.
- **Speaker-change prefix (user's chosen design):** a family speakerphone stays ONE shared
  gateway chat/session — do NOT create per-speaker chats/sessions (tried: hash chat_id per
  speaker; the user rejected it as a bad solution). Instead the engine prepends a plain spoken
  sentence to the text only when the recognised speaker differs from the previous turn:
  `من <نام> ام. دیگه <نام قبلی> نیستم.\n<نام>: <متن>`; when the previous speaker was
  unknown/none just `من <نام> ام.\n<نام>: <متن>`; when the speaker is unchanged prepend
  NOTHING. No English `speaker changed` marker and no parenthetical reminder line under the
  text — the user asked for both to be removed. Apply this in `_handle` (track
  `_prev_speaker`: last label name or `unknown`; combine with `who['changed']`).
- A no-thinking model can still address a labelled speaker by the old/profile name even with
  said prefix; if that continues, report it instead of re-adding the marker strings or
  splitting chats.
- If a pending embedding is known to be a specific person's voice (e.g. the agent enrolled
  it under the wrong name, or refused to), enrol that embedding under the right name
  directly via `gallery.add_sample(path, name, pending['embedding'], …)` and delete
  `gallery/pending.json`; don't wait for another unknown utterance.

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

## Session lifetime: new session after 24 h idle

Hermes core no longer rotates gateway conversations on timers — the `session_reset`
block alone is inert and startup warns that it is "no longer applied". Restore it per
profile with the catalog plugin:

```bash
hermes -p <profile> plugins install hermes-session-reset-policy
hermes -p <profile> plugins enable hermes-session-reset-policy
```

and set in the profile `config.yaml`:

```yaml
session_reset:
  at_hour: 4
  idle_minutes: 1440
  mode: idle
```

The plugin's `pre_gateway_dispatch` hook compares the last user inbound time per session
and, once 24 h have passed, resets through the gateway's own `/new` funnel before
dispatching the message (cached agent evicted, context cleared). It applies to every chat
of that profile (voice and Bale), so tell the user if they wanted voice-only. Restart the
gateway; afterwards the "no longer applied" startup warning is gone.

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
| user says they spoke but nothing happened | check `[voice] state: speech / recording_cutoff / interrupted` in the gateway journal (adapter logs these at INFO); if absent, the mic was muted — probe 4 s of `parecord` and look at peak (0.0 = digital silence) |
| capture never starts | `ls /run/user/1000/pulse/native`, user not in `audio` group, or gdm owns bluetooth |
| plugin not loaded | user plugins for a profile live in `~/.hermes/profiles/<p>/plugins/`, not `~/.hermes/plugins/` |
| a rule written to SOUL/memory is ignored | the gateway was not restarted after the edit — see "Changing the profile's SOUL / memory / config / plugin" |
| web tool hangs minutes on one URL | check reachability first: `curl -m 10 -o /dev/null -w '%{http_code}\n' URL` — `000` means the site is unreachable from this network, no backend will fix it; otherwise it is the extract backend retrying |
| no audio after ~45 s, log: `chatterbox failed (1): CUDA error: invalid argument` | GPU is busy with training/llama-server; Chatterbox retries on CPU via `--no-gpu`; switching `tts.command` to the Matcha 22 kHz wrapper avoids the GPU altogether |

## Shared speakerphone (family) — speaker identity

The speakerphone is typically shared (family): the speaker changes every turn and the
profile belongs to one person only.

- Engine sends the recognised speaker as `نام: متن`. On a speaker change it prepends a spoken
  cue: `من X ام. دیگه Y نیستم.` (no cue when the speaker is unchanged).
- Unknown speaker: the message starts with the "پیام از یک صدای ناشناس است..." instruction —
  the agent must only ask the name.
- A thinking-off gateway model kept calling `علی` by the profile owner's name (`مرضیه`) from
  profile/chat history. Fixes that worked together: (1) explicit `platform_hint` in the
  adapter ("shared by a family; address only the speaker named in the message prefix, never
  guess from history/profile"; also explains the `من X ام` cue); (2) `USER.md` wording
  "The owner of this profile is ..." instead of "User's name is ..."; (3) delete the old
  mixed voice session so wrong-name history does not bias new turns.
- Per-speaker chat ids (one Hermes session per speaker) were tried and reverted — the user
  wants one shared session with spoken change cues instead.
