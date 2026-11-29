---
name: moky-manage
description: "Manage the user's games on Moky (蒙奇大陆): list status, players and review progress, pull daily stats reports, release updates, take games down, and call the official developer API. Requires the user's Moky login token (MOKY_TOKEN). Use this whenever the user asks about their games on Moky — 我的游戏, 审核进度, 玩家数, 数据 / 报表, 更新, 下架 — or wants to script anything against the Moky developer API."
compatibility: "Python 3.8+ (standard library only) and network access to clawapps.cn."
---

# Manage my games on Moky

Everything after a game is published: where it stands, how it's doing, shipping updates and taking it down.

## Before you start: sign in (required)

Every Moky skill acts on the user's own Moky account, so it needs their login token.

1. The user registers at https://moky.com.cn (phone number + password) if they haven't.
2. Ask the user to run this themselves and hand you only the token — never ask for, type or store their password:

   ```bash
   export MOKY_TOKEN="$(python3 scripts/moky.py token)"
   ```

3. Tokens last 7 days. Keep the token in the `MOKY_TOKEN` environment variable only: never write it to a file, a commit or a log. If a command answers `login_required` (HTTP 401), the token is missing or expired: ask the user to sign in again instead of retrying.

## When to use this skill

- The user asks how their game is doing, whether it passed review, or for numbers.
- The user wants to release a new version or take a game down.
- The user wants to call the Moky developer API from their own code.

When the request is really about something else, hand over to the sibling skill instead (skill name → repo to install):

| The user wants to… | Skill | Repo |
|---|---|---|
| make a web game (or fix one) so it runs on Moky | moky-build | MokyAI/moky-build-ai-games |
| host a finished game's files on Moky | moky-deploy | MokyAI/moky-deploy-ai-games-free |
| plug a game already on their own site into Moky | moky-release | MokyAI/moky-release-ai-games-free |
| check status, review, stats, reports; update or take down | moky-manage | MokyAI/moky-manage-my-games |
| find games to play | moky-find | MokyAI/moky-find-ai-games |

Answer the user in their own language; the tool prints Chinese, so translate what you report when the user writes in another language.

## Steps

| Task | Command |
|---|---|
| List games, status, players, review state | `python3 scripts/moky.py status` |
| Ops report: this period vs last, review state, next-step tips | `python3 scripts/moky.py report --days 7 --md` (one game: `report NAME`) |
| Daily numbers for one game | `python3 scripts/moky.py stats NAME --days 30` |
| Release an update — cloud deploy | `python3 scripts/moky.py deploy dist --name SAME-NAME ...` (see moky-deploy) |
| Release an update — linked game | `python3 scripts/moky.py submit --key SAME-KEY --name SAME-NAME ...` (see moky-release) |
| Set pricing | `python3 scripts/moky.py price NAME --mode buyout --credits 10 --trial 5` — confirm with the user first |
| Take a game down | `python3 scripts/moky.py remove NAME --yes` — only after the user explicitly says yes |

**The improve loop.** Use the report to decide the next move, then act:

- live but short of 20 players → share the play URL to reach New Releases (新品推荐) (groups, social posts, a short gameplay clip). Players sign in to Moky to play, so mention that when sharing; the developer's own plays don't count toward the 20;
- rejected → fix what the note says and redeploy with the same name;
- no opens lately → better cover and intro, or a new feature; redeploy and compare next week's report;
- falling new players → ship an update; rerun `report` after a week.

The report states its exact date range (Beijing time, rolling days including today) — use those dates when the user says "this week". `status`/`report` show when the game was last deployed or updated; a game that was updated today may have been first published earlier.

Recommendation states from `status`: live (fewer than 20 players) → in review for New Releases → featured in New Releases on both Moky sites, or not approved with a reason (fix and redeploy to be reviewed again). Never call a live game "private". Pricing: `python3 scripts/moky.py price NAME --mode free|per_play|buyout --credits N --trial MINUTES` (paid: 1–9999 credits, 0–30 trial minutes). Confirm the price with the user first; charging starts once payments open in China. The official API is listed in `docs/api.md`.

When the user is not around to answer questions, choose sensible values yourself, finish the job, and list every value you chose in the report.

## Report back to the user

Always tell the user:

- the numbers or states you found, in a short table;
- for updates: the new status and URL;
- for take-downs: that the URL no longer works.

## If something fails

Look up the error code in `references/errors.md` and follow its fix. Don't loop on the same failing call; if the fix needs the user (sign in again, change their website), stop and tell them exactly what to do. Platform-side errors mean "try again later" — don't resubmit repeatedly.

## Safety

- `remove` takes the game offline immediately and can't be undone: get the user's explicit yes first.
- Never print, store or commit the token or password.
