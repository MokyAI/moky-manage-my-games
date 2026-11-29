# moky-manage-my-games · 管理我的游戏

[English](README.en.md) | **中文**

让 AI 助手管理你在蒙奇大陆的游戏：查看状态、玩家数和审核进度，拉每天的数据报表，发布更新，下架，以及直接调用官方接口。

## 账号和令牌（要登录的技能都一样）

1. 用户在 https://moky.com.cn 右上角用手机号注册并设置密码。
2. 用户自己运行下面这条命令换令牌（7 天有效），只把令牌交给 AI 助手，不要把密码告诉它：

```bash
export MOKY_TOKEN="$(python3 scripts/moky.py token)"
```

令牌只放在环境变量 `MOKY_TOKEN` 里，不要写进任何文件、不要提交到代码仓库、不要打印到日志。

> 目前账号相关的技能支持蒙奇大陆国内站（moky.com.cn）的账号；海外站（moky.ai）的令牌接口上线后会加上 `--region intl`。

## 常用操作

```bash
python3 scripts/moky.py status                     # 我的游戏：状态、玩家数、审核状态、地址
python3 scripts/moky.py stats star-catch --days 30 # 每天的新玩家和进入次数
python3 scripts/moky.py deploy dist --name star-catch --title 接星星 --intro '…' --cat 休闲   # 发布更新（云部署，同名即更新）
python3 scripts/moky.py remove star-catch --yes    # 下架：地址立刻失效，执行前必须得到用户同意
```

- 审核流程：私有 → 满 20 位玩家 → 审核中 → 通过后国内外两个站同步公开；未通过会显示原因。
- 收费设置的命令行支持即将推出，目前在官网「创作中心」设置。
- 官方接口一览：[`docs/api.md`](docs/api.md)。

## Moky 技能家族

| 仓库 | 做什么 | 要登录 |
|---|---|---|
| [moky-deploy-ai-games-free](https://github.com/MokyAI/moky-deploy-ai-games-free) | 免费云部署：把游戏文件交给平台托管 | 是 |
| [moky-link-ai-games-free](https://github.com/MokyAI/moky-link-ai-games-free) | 免费链接：游戏留在你自己的网站上，接入平台 | 是 |
| [moky-manage-my-games](https://github.com/MokyAI/moky-manage-my-games) | 管理我的游戏：状态、数据、更新、下架、官方接口 | 是 |
| [moky-find-ai-games](https://github.com/MokyAI/moky-find-ai-games) | 查找平台上的 AI 游戏 | 否 |
| [moky-create-ai-games](https://github.com/MokyAI/moky-create-ai-games) | 图片 / 小说 / 视频生成游戏（即将推出） | 是 |
| [moky-cli](https://github.com/MokyAI/moky-cli) | 所有技能共用的命令行工具 | — |
| [moky-skills](https://github.com/MokyAI/moky-skills) | 全部技能合集，一次安装 | — |

## 规则和条款

使用即表示同意 [用户协议](legal/terms.md) 和 [隐私政策](legal/privacy.md)。

## 联系我们

合作、投诉、账号问题：hi@moky.ai
