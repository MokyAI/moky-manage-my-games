# moky-manage-my-games · manage your games on Moky

**English** | [中文](README.md)

Let your AI agent manage your games on Moky: status, players and review progress, daily reports, releasing updates, taking games down, and calling the official API.

## Account and token (same for every skill that needs sign-in)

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
python3 scripts/moky.py stats star-catch --days 30 # daily new players and opens
python3 scripts/moky.py deploy dist --name star-catch ...   # release an update (same name = update)
python3 scripts/moky.py remove star-catch --yes    # take down — the URL stops working; ask the user first
```

- Review flow: private → 20 players → in review → approved = public on both Moky sites; rejections come with a reason.
- Pricing from the CLI is coming; for now use 创作中心 on the website.
- API reference: [`docs/api.md`](docs/api.md) (Chinese).

## The Moky skill family

| Repo | What it does | Sign-in |
|---|---|---|
| [moky-deploy-ai-games-free](https://github.com/MokyAI/moky-deploy-ai-games-free) | Free cloud deploy — hand your game files to Moky | Yes |
| [moky-link-ai-games-free](https://github.com/MokyAI/moky-link-ai-games-free) | Free link — keep the game on your own site, plug it into Moky | Yes |
| [moky-manage-my-games](https://github.com/MokyAI/moky-manage-my-games) | Manage your games — status, stats, updates, take-down, API | Yes |
| [moky-find-ai-games](https://github.com/MokyAI/moky-find-ai-games) | Find AI games to play | No |
| [moky-create-ai-games](https://github.com/MokyAI/moky-create-ai-games) | Image / novel / video → game (coming soon) | Yes |
| [moky-cli](https://github.com/MokyAI/moky-cli) | The command-line tool every skill uses | — |
| [moky-skills](https://github.com/MokyAI/moky-skills) | All skills in one install | — |

## Terms

By using this you agree to the [Terms](legal/terms.md) and [Privacy Policy](legal/privacy.md) (Chinese).

## Contact

Partnerships, complaints, account issues: hi@moky.ai
