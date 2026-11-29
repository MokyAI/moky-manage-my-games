# 蒙奇大陆开发者接口（国内站）

基础地址：`https://clawapps.cn/api`。带令牌的接口都加请求头 `Authorization: Bearer <MOKY_TOKEN>`。返回都是 JSON，出错时有 `error` 字段。

| 接口 | 方法 | 令牌 | 说明 |
|---|---|---|---|
| `/auth/token` | POST `{"phone","password"}` | 否 | 换令牌，返回 `{"ok":true,"token":"clt_…","expires_in":604800}` |
| `/games/mine` | GET | 是 | 我的游戏：`name, title, intro, cat, status, url, version, created`（首次发布的时间戳）、`updated`（最近一次部署 ／ 更新的时间戳）、`players`（登录后玩过的人数，开发者自己不算）、`public, public_min`（公开门槛，现为 20）、`review, review_note`、`kind`（`deploy` 云部署 ／ `frame` 链接）、`price {mode, credits, trial}`、`credits`（积分收入）、`slow`（部署排队超过 10 分钟）、`cover, cw, ch` |
| `/games/stats?name=&days=30` | GET | 是 | `days` 取 7–90。每天（北京时间）的 `new_players`（第一次玩）、`opens`（进入次数）、`counted`（同一 IP 24 小时只算一次的进入）、`credits`；合计 `players`；`pay_live`（国内付费是否已开通） |
| `/games/cover` | POST 图片原始字节 | 是 | 上传封面，返回一次性凭证 `cover` |
| `/games/upload?name=&title=&intro=&cat=&cover=` | POST zip 原始字节 | 是 | 免费云部署（同名 = 更新） |
| `/games/price` | POST `{"name","mode","credits","trial"}` | 是 | 收费设置：`mode` 为 `free` ／ `per_play` ／ `buyout`；付费积分 1–9999，试玩 0–30 分钟 |
| `/games/remove` | POST `{"name"}` | 是 | 下架 |
| `/sites/key` | POST `{"url"}` | 是 | 链接游戏：领取接入密钥 |
| `/sites/submit` | POST `{"key","name","title","intro","cat","cover"?, "mode":"frame"}` | 是 | 链接游戏：提交 |
| `/catalog?ext=1` | GET | 否（Moky 技能调用前都要先登录） | 平台的游戏目录（官方和收录游戏） |
| `/games/search?q=` | GET | 否（同上） | 搜索已上架的创作者作品，含还没进新品推荐的（`featured` 标出）；按名称、简介、分类、网址名匹配 |
| `/games/fresh` | GET | 否（同上） | 首页「新品试玩」：已上架、还没进新品推荐的作品，按首次发布时间从新到旧 |

`status`：`uploading` / `queued` → `live`（或 `failed`）；`removing` → `removed`。`review`（新品推荐）：`none`（已上架，不到 20 位玩家）/ `pending`（审核中）/ `ok`（已公开）/ `rejected`（未通过，原因在 `review_note`）。

限流、大小限制和错误码的完整说明见 [moky-deploy-ai-games-free 的 docs/deploy.md](https://github.com/MokyAI/moky-deploy-ai-games-free/blob/main/docs/deploy.md) 和 [moky-release-ai-games-free 的 docs/integrate.md](https://github.com/MokyAI/moky-release-ai-games-free/blob/main/docs/integrate.md)。
