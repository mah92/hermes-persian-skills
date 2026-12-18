# Public release hygiene (gateway repo)

Use before the first push of a public gateway/plugin repo and whenever publishing
fixes to it. Audit the whole history, not just the working tree.

## Categories to scan (all blobs in all commits)

- Credentials: API keys, bot tokens, passwords, `.env` content, botfather-style tokens.
- Messaging IDs: chat/user IDs of the user's messengers.
- Network: SSH hosts/ports, IP addresses, hostnames.
- Device identifiers: Bluetooth MAC addresses, serial numbers, machine names.
- Local paths: `/home/<user>/...` paths and local usernames; prefer `~/` or placeholders.
- Personal names: author fields, docstrings, README examples, test fixtures (use
  neutral names like «سارا» / `sample`).
- Voice/audio: reference TTS voice wavs, recorded utterances, speaker gallery files,
  logs, cache, models. None of these belong in git — `config.example.json` replaces the
  live config, and `assets/voice/`, `config.json`, `gallery/`, `logs/`, `cache/`, `models/`
  go into `.gitignore`.
- Commit metadata: author name/email — use the GitHub handle and
  `<handle>@users.noreply.github.com`.

## Audit procedure

1. Run the scan with a read-only subagent (`delegate_task`) and require a structured
   verdict with file/commit evidence: key files, full `git log -p --all`, and
   `git rev-list --objects --all`, plus a remote check (`gh api repos/<o>/<r>/git/trees/main?recursive=1`,
   branches/tags). It must not edit or push anything.
2. Fix the tree first: config.example.json, placeholders, neutral fixtures, LICENSE,
   requirements.txt, README accuracy, remove stale units/docs.
3. If anything sensitive was in old commits: `gh repo delete <o>/<r> --yes`, then delete
   `.git`, `git init -b main`, commit once, `gh repo create <o>/<r> --public --source ... --push`.
   Force-push alone leaves the old objects reachable in GitHub's cache/clones.
4. Verify the remote: tree contains no wav/config, commit count is one, author is neutral.
5. The install skill belongs in `mah92/hermes-persian-skills` (same repo as
   `hermes-bale-messenger` / `hermes-soroush-messenger`), NOT `my-hermes-skills`; the live
   copy at `~/.hermes/skills/<skill>` symlinks there. If the skill was pushed to the wrong
   repo, `git reset --hard <commit-before-skill>` there and `git push --force-with-lease
   origin main` — only with the user's explicit permission. Scrub any public skill copy
   (placeholders, handle-only author) and push normally.
