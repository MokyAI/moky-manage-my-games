# moky-manage-my-games · manage your games on Moky

**English** | [中文](README.md)

Let your AI agent manage your games on Moky: status, players and review progress, daily reports, releasing updates, taking games down, and calling the official API.

## Account and token (every skill requires sign-in)

1. The user registers at https://moky.com.cn with a phone number and sets a password.
2. The user runs this themselves to get a token (valid 7 days) and gives only the token to the AI agent — never the password:

```bash
export MOKY_TOKEN="$(python3 scripts/moky.py token)"
```

Keep the token in the `MOKY_TOKEN` environment variable only — never in files, commits or logs.

> Account skills currently work with Moky China (moky.com.cn) accounts. `--region intl` for moky.ai accounts will be added once its token API is live.

## Common tasks

```bash
python3 scripts/moky.py status                     # my games: status, players, review state, URL
python3 scripts/moky.py report --days 7 --md       # ops report: this week vs last, review state, next steps
python3 scripts/moky.py stats star-catch --days 30 # daily new players and opens
python3 scripts/moky.py deploy dist --name star-catch ...   # release an update (same name = update)
python3 scripts/moky.py remove star-catch --yes    # take down — the URL stops working; ask the user first
```

- Recommendation flow: live → 20 players → in review → featured in New Releases on both Moky sites; if not approved you get the reason, fix it and redeploy.
- Pricing: `python3 scripts/moky.py price star-catch --mode buyout --credits 10 --trial 5` (charging starts once payments open in China).
- API reference: [`docs/api.md`](docs/api.md) (Chinese).

## The Moky skill family (build → check → publish → grow)

| Repo | What it does |
|---|---|
| [moky-build-ai-games](https://github.com/MokyAI/moky-build-ai-games) | Build: requirements, starter template, pre-flight check |
| [moky-deploy-ai-games-free](https://github.com/MokyAI/moky-deploy-ai-games-free) | Publish: free cloud deploy |
| [moky-release-ai-games-free](https://github.com/MokyAI/moky-release-ai-games-free) | Publish: link a game on your own site, free |
| [moky-manage-my-games](https://github.com/MokyAI/moky-manage-my-games) | Grow: status, review, reports, updates, take-down |
| [moky-find-ai-games](https://github.com/MokyAI/moky-find-ai-games) | Find AI games |
| [moky-skills](https://github.com/MokyAI/moky-skills) | Every skill in one place |

## Terms

By using this you agree to the [Terms](legal/terms.md) and [Privacy Policy](legal/privacy.md) (Chinese).

## Contact

Partnerships, complaints, account issues: hi@moky.ai
