# Debugging the voice gateway

Three sources, in this order:

1. **Audio loop log** — `~/AI/hermes-voice/logs/hermes-voice.log` (also copied into the
gateway journal because the child inherits stderr). Shows `utterance (...): <text>`,
`speaker recognised/not recognised`, `to hermes (...): <labelled>`, TTS size/duration,
`microphone unmuted during playback -> stopping TTS`, `calibrated: floor=`.
2. **Gateway journal** — `journalctl --user -u hermes-gateway-<profile> --since 'Nmin ago' --no-pager | grep -E 'hermes_voice|\[voice\]|Native message|WARNING gateway'`.
3. **Gateway state DB** — `~/.hermes/profiles/<profile>/state.db` (sqlite): what the agent
actually saw and said, and whether the turn ran tools.

## Reading the state DB

```python
import sqlite3
c = sqlite3.connect('/home/oem/.hermes/profiles/<profile>/state.db')
c.row_factory = sqlite3.Row
for s in c.execute("select id, source, session_key, title, message_count, tool_call_count,"
                   " started_at from sessions order by rowid desc limit 4"):
    print(dict(s))
for m in c.execute("select role, content, tool_name, tool_calls from messages"
                   " where session_id=? order by rowid", ('<session id>',)):
    print('===', m['role'], m['tool_name']); print(str(m['content'])[:600])
```

A voice turn lives in a session whose `source` is `voice` and whose `session_key` is
`agent:main:voice:dm:speakerphone`. `tool_call_count` > 0 shows the agent did work
itself instead of delegating; `messages` holds the exact reply that was sent to TTS.
When a platform notice is (wrongly) sent, the spoken text is that notice, not the
assistant message — compare the TTS char count in the engine log with the message.

## Symptom map

| Observation | Meaning / fix |
|---|---|
| `Native message N refused: its id is already admitted with other content`, no new message in the session | adapter reused the per-process message counter across a gateway restart — make `message_id` unique (`voice-<time_ns>-<seq>`) |
| TTS speaks a long text the session does not contain | a gateway setup notice went through `send()` — set `delivers_platform_notices = False` on the adapter and `home_channel` for the platform |
| `microphone unmuted during playback (-26.9 dBFS, 3 frames) -> stopping TTS` | either the user really unmuted and spoke, or the TTS was a notice and the user talked over it. Cuts need 3 consecutive frames above `audio.unmute_cut_db` (-55 dBFS default) — if playback is cut mid-sentence while the mic is muted, probe the level: single-frame clicks/SCO pops below the threshold are ignored |
| Turn takes minutes | read `messages.tool_calls` / journal tool warnings: a web fetch hanging on an unreachable site or repeated backend retries, not ASR/TTS (those take ~1-3 s) |
| `capture from pulse:bluez_input.<MAC>.0 ended: capture stream ended` | the Bluetooth source vanished (profile switch/disconnect) — the engine retries and reopens |
| `calibrated: floor=-90.0 dBFS ... (source looks MUTED)` | hardware mute is on; that is the normal end-of-utterance state |
| no beep after speaking, no `utterance` line | ASR never ran: mic muted / speech below gate; look for `[voice] state: speech` in the gateway journal, and probe `parecord` RMS (peak 0.0 = digital silence) |
| 880 Hz beep only, then silence | utterance was transcribed; no reply/TTS followed — inspect the gateway journal and the voice session in `state.db` |
| 1240 Hz beep, then silence | reply existed, synthesis/playback failed — check the TTS command (`shlex.split`), daemon socket `/tmp/tts_infer.sock` and the engine log's TTS line |

## Testing a turn without speaking

The bridge can be driven standalone: `HERMES_VOICE_BRIDGE_WAV=<wav> HERMES_VOICE_PLAY=0
~/.hermes/.../python -m hermes_voice.bridge` (from the project dir, with `PYTHONHOME`/
`PYTHONPATH`/`VIRTUAL_ENV` stripped) emits `{"type":"utterance",...}` on stdout; feed
`{"type":"reply","text":"..."}` on stdin to complete the turn without audio.
