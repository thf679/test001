# HEARTBEAT — Proactive Monitoring Checklist

## Overview
The heartbeat runs every 30 minutes during active hours (09:00–18:00 HKT) to monitor key systems and surface what needs attention. It operates in **Advisor mode** — drafts summaries and flags items for review, never takes autonomous action.

## Active Hours
- **Timezone**: HKT (UTC+8)
- **Schedule**: Every 30 minutes, 09:00–18:00 HKT
- **Weekends**: Reduced frequency (hourly) or paused — configurable

## Monitoring Targets

### 1. Jira (Priority: High)
| Check | Frequency | Action |
|-------|-----------|--------|
| Overdue tasks | Every run | Draft summary of overdue items with suggested next steps |
| Tasks due today | Every run | Flag in daily log, suggest priority order |
| New assignments | Every run | Notify with context and suggested acceptance criteria |
| Blocked/blocked-by | Every run | Identify blockers, suggest escalation paths |
| Sprint changes | Every run | Log scope changes, flag risks |

### 2. Slack (Priority: Medium)
| Check | Frequency | Action |
|-------|-----------|--------|
| Direct mentions | Every run | Draft reply suggestions for review |
| Thread replies | Every run | Summarize threads requiring response |
| Channel highlights | Every 2 runs | Summarize key discussions in tracked channels |
| Urgent keywords | Every run | Flag messages containing "urgent", "ASAP", "blocked" |

**Note**: Never send Slack messages autonomously. Drafts only.

### 3. GitHub (Priority: Medium)
| Check | Frequency | Action |
|-------|-----------|--------|
| PR reviews requested | Every run | List PRs with summary of changes |
| PR comments / changes requested | Every run | Flag PRs needing attention |
| New issues assigned | Every run | Summarize issue, suggest triage action |
| CI/CD failures | Every run | Alert on failed builds in watched repos |

**Repos to watch**:
- Corporate: https://hagithub.home/eHRSS/
- Personal: https://github.com/thf679?tab=repositories

### 4. Outlook / Calendar (Priority: Medium)
| Check | Frequency | Action |
|-------|-----------|--------|
| Upcoming meetings (next 2h) | Every run | Pre-meeting brief with agenda + relevant context |
| Meeting conflicts | Every run | Flag double-bookings immediately |
| Emails flagged for reply | Every run | Draft reply suggestions |
| End-of-day summary | 17:30 HKT | Summarize tomorrow's schedule + pending items |

### 5. Vault / Memory (Priority: Low)
| Check | Frequency | Action |
|-------|-----------|--------|
| Unfiled daily notes | Daily | Suggest categorization / promotion to MEMORY.md |
| Drafts pending >24h | Daily | Flag expired drafts, suggest action |
| HABITS.md unchecked pillars | Daily | Nudge for unchecked habit pillars |

## State Tracking
- **State file**: `.claude/data/state/heartbeat-state.json`
- **Diffing**: Only notify on *changes* since last check (avoid spam)
- **Deduplication**: Same alert within 2 hours = suppress repeat

## Notification Channels
1. **In-session**: Append to current conversation context
2. **OS notification**: `notify-send` (Linux) for urgent items only
3. **Daily log**: All heartbeat activity logged to `daily/YYYY-MM-DD.md`

## Urgency Levels
| Level | Criteria | Response |
|-------|----------|----------|
| **Critical** | Jira blocker, meeting conflict, CI failure | Immediate in-session + OS notification |
| **High** | Overdue task, PR review requested, Slack DM | In-session flag + daily log |
| **Medium** | Due today, thread reply needed | Daily log summary |
| **Low** | Habit nudge, draft expiration | End-of-day digest only |

## Security Boundaries
- NEVER send messages on any platform
- NEVER modify Jira tasks, GitHub PRs, or calendar events
- NEVER access financial or HR systems
- All actions are read-only + draft generation

## Integration Status
| Integration | Monitoring | Drafting | Autonomous |
|-------------|------------|----------|------------|
| Jira | ✅ | ✅ | ❌ |
| Slack | ✅ | ✅ | ❌ |
| GitHub | ✅ | ✅ | ❌ |
| Outlook | ✅ | ✅ | ❌ |
| Vault | ✅ | N/A | N/A |
