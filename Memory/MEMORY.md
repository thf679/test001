# MEMORY — Key Decisions & Context

## Active Projects
- **Second Brain**: All 9 phases implemented. Pending: Slack token config + end-to-end testing.

## Key Decisions
- WSL2 environment uses cron fallback instead of systemd user bus
- Advisor mode enforced globally: all external actions draft-only, no auto-send
- Local deployment: SQLite + sqlite-vec; VPS upgrade path: Postgres + pgvector

## Lessons Learned
- WSL2 systemd user bus unavailable — setup_local.sh now auto-falls back to cron
- Phase 4 integrations (Obsidian, GitHub, Jira) were already built prior to this session

## Important Facts
- Cron jobs active: heartbeat every 30min (09-17 Mon-Fri), reflection daily at 00:00 UTC (08:00 HKT)
- Chat interface ready but requires SLACK_BOT_TOKEN in ~/.claude/.env to activate
- Security guardrails: blocks send/delete/financial ops; confirms Jira updates

## Integration Status
| Integration | Status | Notes |
|-------------|--------|-------|
| Obsidian | Complete | Vault structure, hooks, obsidian.py integration |
| GitHub | Complete | Both personal + corporate connected, tokens configured |
| Jira | Complete | jira_client.py wraps go-jira CLI, tested |
| Telegram | Partial | telegram_adapter.py ready; needs TELEGRAM_BOT_TOKEN + TELEGRAM_ALLOWED_USERS |
| Outlook | Planned | Email drafting capability |
| Hybrid RAG | Complete | SQLite + sqlite-vec + FTS5 + FastEmbed ONNX |

## Build Status
| Phase | Status | Date |
|-------|--------|------|
| 1 Foundation | ✅ Complete | 2026-04-22 |
| 2 Hooks | ✅ Complete | 2026-04-22 |
| 3 Memory Search | ✅ Complete | 2026-04-22 |
| 4 Integrations | ✅ Complete | 2026-04-22 |
| 5 Skills | ✅ Complete | 2026-04-27 |
| 6 Proactive Systems | ✅ Complete | 2026-04-27 |
| 7 Chat Interface | ✅ Complete | 2026-04-27 |
| 8 Security Hardening | ✅ Complete | 2026-04-27 |
| 9 Deployment | ✅ Complete | 2026-04-27 |

## Recent Changes
- 2026-04-22: Created vault structure (SOUL.md, USER.md, MEMORY.md, HEARTBEAT.md)
- 2026-04-22: Configured SessionStart, PreCompact, SessionEnd hooks
- 2026-04-22: Phase 1 (Foundation) complete
- 2026-04-22: Phase 2 (Hooks) complete
- 2026-04-22: Phase 3 (Memory Search) complete
- 2026-04-27: Phase 4 (Integrations) verified complete — obsidian.py, gh_client.py, jira_client.py, registry.py
- 2026-04-27: Phase 5 (Skills) complete — vault-structure, slack-summarizer
- 2026-04-27: Phase 6 (Proactive) complete — heartbeat.py, memory_reflect.py
- 2026-04-27: Phase 7 (Chat) complete — chat_db.py, slack_adapter.py, message_handler.py
- 2026-04-27: Phase 8 (Security) complete — sanitize.py, guardrails.py
- 2026-04-27: Phase 9 (Deployment) complete — setup_local.sh (cron fallback active), setup_vps.sh, vault_sync.sh


## Memory Reflection Log

**Last Run:** 2026-04-30 17:10 HKT


### Statistics

- Total notes: 10
- Notes this week: 6
- Unique tags: 0
- Similar titles found: 0

No consolidation suggestions at this time.