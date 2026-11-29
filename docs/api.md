# 蒙奇大陆开发者接口（国内站）

基础地址：`https://clawapps.cn/api`。带令牌的接口都加请求头 `Authorization: Bearer <MOKY_TOKEN>`。返回都是 JSON，出错时有 `error` 字段。

| 接口 | 方法 | 令牌 | 说明 |
|---|---|---|---|
| `/auth/token` | POST `{"phone","password"}` | 否 | 换令牌，返回 `{"ok":true,"token":"clt_…","expires_in":604800}` |
| `/games/mine` | GET | 是 | 我的游戏：`name, title, status, url, players, public, review, review_note, price…` |
| `/games/stats?name=&days=30` | GET | 是 | 每天（北京时间）的 `new_players`、`opens`，合计 `players` |
| `/games/cover` | POST 图片原始字节 | 是 | 上传封面，返回一次性凭证 `cover` |
| `/games/upload?name=&title=&intro=&cat=&cover=` | POST zip 原始字节 | 是 | 免费云部署（同名 = 更新） |
| `/games/remove` | POST `{"name"}` | 是 | 下架 |
| `/sites/key` | POST `{"url"}` | 是 | 链接游戏：领取接入密钥 |
| `/sites/submit` | POST `{"key","name","title","intro","cat","cover"?, "mode":"frame"}` | 是 | 链接游戏：提交 |
| `/catalog?ext=1` | GET | 否（Moky 技能调用前都要先登录） | 平台的游戏目录 |

`status`：`uploading` / `queued` → `live`（或 `failed`）；`removing` → `removed`。`review`：`none`（不到 20 位玩家）/ `pending`（审核中）/ `ok`（已公开）/ `rejected`（未通过，原因在 `review_note`）。

限流、大小限制和错误码的完整说明见 [moky-deploy-ai-games-free 的 docs/deploy.md](https://github.com/MokyAI/moky-deploy-ai-games-free/blob/main/docs/deploy.md) 和 [moky-link-ai-games-free 的 docs/integrate.md](https://github.com/MokyAI/moky-link-ai-games-free/blob/main/docs/integrate.md)。
