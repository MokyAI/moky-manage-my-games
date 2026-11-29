---
name: moky-manage
description: Manage the user's games on Moky (蒙奇大陆) — list status, players and review state, daily stats reports, release updates, take games down, and call the official API. Use when the user asks about 我的游戏, 数据/报表, 审核状态, 更新/下架 a game on Moky.
---

# Manage my games on Moky

The user gets a token themselves: `export MOKY_TOKEN="$(python3 scripts/moky.py token)"`.

| Task | Command |
|---|---|
| List games, status, players, review state | `python3 scripts/moky.py status` |
| Daily report (new players, opens) | `python3 scripts/moky.py stats <name> --days 30` |
| Release an update (cloud deploy) | `python3 scripts/moky.py deploy dist --name <same name> ...` |
| Release an update (linked game) | `python3 scripts/moky.py submit --key <same key> --name <same name> ...` |
| Take a game down | `python3 scripts/moky.py remove <name> --yes` — **ask the user first**; the URL stops working immediately |

Review flow: private → 20 players → in review → approved = public on both Moky sites. Pricing via CLI is coming; for now set prices in the website's 创作中心.

Official API reference: `docs/api.md`.
