## Vault Decision Log

Decisions go to Titan's vault hands-free (CONVENTIONS v2.3, Albert 2026-11-22). The rules are
the vault's `CONVENTIONS.md`, section **Hands-free decisions**. This is a pointer, not a copy.

- **Write vault notes in `/tmp/vault`** (or `$TITAN_VAULT_DIR` if set), the `main-vault`
  checkout the SessionStart hook makes. This holds in cloud and local sessions alike; locally,
  don't write into the Obsidian folder directly. If the hook said `VAULT NOT REACHABLE`, follow
  what it says: in the cloud, call `add_repo` (`albertngo/titan-vault`, `access: "push"`) and
  run `bash "$CLAUDE_PROJECT_DIR/.claude/hooks/vault-sync.sh" clone`; locally, tell Albert.
  Read `CONVENTIONS.md` in that checkout before the first write.
- **Whenever a decision is final** (Albert stated it, or said yes to a specific proposal),
  write `/tmp/vault/05_decisions/YYYY-MM-DD-slug.md` from `08_templates/decision.md` right
  away, without asking: time, repo, what changed, why, the final choice in his words, and the
  alternatives rejected.
- **Append only.** Create new notes. Never edit, rename or delete an existing vault note. A
  changed decision is a new note that links the old one (`Amends` / `Supersedes`).
- Don't commit or push. The Stop and SessionEnd hooks run `.claude/hooks/vault-sync.sh`, which
  commits and pushes `/tmp/vault` to `main-vault`. Errors are in `/tmp/vault-sync.log`.
- Name each new decision note in your reply in one line.

## Titan Ledger: every build says what it puts there

Albert, 2026-12-12: "yes add the rule, start with the quote app". A build here that writes to an app, or
makes or carries out a decision, either adds its Titan Ledger event types, or its plan says why not, and
Albert is asked either way. Prefer a daily read of the app's own history over a live write. The rule's full
text is titan-agents `contracts/ledger-schema.md` § Every new writer; vault
`05_decisions/2026-12-12-ledger-rule-every-build`. `/wrap-up` checks it.
