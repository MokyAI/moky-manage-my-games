# moky-manage-my-games · 管理我的游戏

[English](README.en.md) | **中文**

让 AI 助手管理你在蒙奇大陆的游戏：查看状态、玩家数和审核进度，拉每天的数据报表，发布更新，下架，以及直接调用官方接口。

## 账号和令牌（所有技能都要先登录）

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
python3 scripts/moky.py report --days 7 --md       # 运营报告：本周 vs 上周、审核进度、下一步建议
python3 scripts/moky.py stats star-catch --days 30 # 每天的新玩家和进入次数
python3 scripts/moky.py deploy dist --name star-catch --title 接星星 --intro '…' --cat 休闲   # 发布更新（云部署，同名即更新）
python3 scripts/moky.py remove star-catch --yes    # 下架：地址立刻失效，执行前必须得到用户同意
```

- 推荐流程：已上架 → 满 20 位玩家 → 新品推荐审核中 → 进入国内外两个站首页「新品推荐」；没通过会显示原因，改好重新发布再次审核。
- 收费设置：`python3 scripts/moky.py price star-catch --mode buyout --credits 10 --trial 5`（国内支付开通后开始收费）。
- 官方接口一览：[`docs/api.md`](docs/api.md)。

## Moky 技能家族（开发 → 检查 → 发布 → 运营）

| 仓库 | 做什么 |
|---|---|
| [moky-build-ai-games](https://github.com/MokyAI/moky-build-ai-games) | 开发：规范、起步模板、发布前自检 |
| [moky-deploy-ai-games-free](https://github.com/MokyAI/moky-deploy-ai-games-free) | 发布：免费云部署 |
| [moky-release-ai-games-free](https://github.com/MokyAI/moky-release-ai-games-free) | 发布：免费链接你网站上的游戏 |
| [moky-manage-my-games](https://github.com/MokyAI/moky-manage-my-games) | 运营：状态、审核、运营报告、更新、下架 |
| [moky-find-ai-games](https://github.com/MokyAI/moky-find-ai-games) | 查找 AI 游戏 |
| [moky-skills](https://github.com/MokyAI/moky-skills) | 全部技能合集 |

## 规则和条款

使用即表示同意 [用户协议](legal/terms.md) 和 [隐私政策](legal/privacy.md)。

## 联系我们

合作、投诉、账号问题：hi@moky.ai
