# Sanitization Checklist

Use this checklist before every push. This repository is public, so it must
contain only generic framework code and placeholder examples.

## Never commit
- [ ] Client, customer or company names (in agent names, labels, Apex class names, JIRA keys, channel names)
- [ ] Real org aliases, usernames, instance URLs or access tokens
- [ ] Real agent registries (`.claude/agents-registry.yml` is gitignored — only edit the `.example`)
- [ ] Generated reports (`qa-digests/`) or test specs built from a real agent
- [ ] JIRA exports (`jira-exports/` is gitignored except its README)
- [ ] Retrieved Salesforce metadata (`force-app/`)
- [ ] Presentations, demo scripts or meeting notes
- [ ] Local file paths that include a username

## Use these placeholders
| Thing | Placeholder |
|---|---|
| Agent slug | `my-service-agent`, `my-chat-agent` |
| Agent API name | `My_Service_Agent` |
| Org alias | `my-org-alias` |
| Test prefix | `My_Service_Agent_QA` |
| JIRA key | `JIRA-1234` |
| Order number | `ORD-2024-9901` |
| Slack channel | `none` (or `#my-agent-qa` in comments) |

## Quick check
Run from the repo root and review every hit (replace the pattern with names
from your own client work):

```bash
git grep -n -i -E "<client-name>|<org-alias>|/Users/" -- . ':!SANITIZATION_CHECKLIST.md'
git status --short   # make sure no untracked client files are staged
```

Note: removing a name in a new commit does not remove it from git history.

---

**Last reviewed:** 2026-12-22
