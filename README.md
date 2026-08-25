# Kodi-Addons

Part of the **TheGMPTeam** org.

## Git signing & keys

Commits to this org are GPG-signed so GitHub shows the **Verified** badge.

- **Identity:** `TheGMPTeam <thegmpteam@users.noreply.github.com>`
- **Signing:** ed25519 GPG key (public block registered as a GitHub *Signing* key). Per-repo + global git config sets `commit.gpgsign=true`, `gpg.format=openpgp`, `user.signingkey=BAAFBACE1DECFA11`.
- **Push auth:** SSH key `GitGMP` (`~/.ssh/id_ed25519_gitgmp`, mapped to `github.com` in `~/.ssh/config`).
- **REST ops** (issues, etc.): fine-grained GitHub PAT (`github_pat_…`) with per-repo permissions — never committed.
- Commit signed: `git commit -S -m "..."`. No secrets (private keys, PATs) are stored in the tree.

© 2026 TheGMPTeam.

Kodi-Addons — TheGMPTeam Kodi add-on collection.
