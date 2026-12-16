<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/header/graph.svg?title=Bilibili+Live+Gift+Menu&subtitle=OBS+transparent+browser+source+overlay+%26+token+config+server&logo=bilibili&align=left&mode=dark" />
    <img alt="Bilibili Live Gift Menu" src="https://shieldcn.dev/header/graph.svg?title=Bilibili+Live+Gift+Menu&subtitle=OBS+transparent+browser+source+overlay+%26+token+config+server&logo=bilibili&align=left&mode=light" />
  </picture>
</p>

<p align="center">
  <strong>哔哩哔哩直播间透明礼物菜单工具</strong> — 可视化选择礼物、数量与菜单文案，服务端 token 持久化并兼容旧版 URL 参数。
</p>

<p align="center">
  <a href="LICENSE"><img src="https://shieldcn.dev/github/license/Hello-Moeka/bilibili-live-gift-menu.svg?variant=secondary" alt="AGPL-3.0 License" /></a>
  <img src="https://shieldcn.dev/badge/OBS-Browser%20Source-52525b.svg?variant=secondary&logo=obsstudio" alt="OBS Browser Source" />
  <img src="https://shieldcn.dev/badge/Frontend-HTML5%20%2F%20JS-52525b.svg?variant=secondary&logo=html5" alt="Frontend HTML5 / JS" />
  <img src="https://shieldcn.dev/badge/Backend-Python%203-52525b.svg?variant=secondary&logo=python" alt="Backend Python 3" />
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#配置面板">配置面板</a> ·
  <a href="#url-参数">URL 参数</a> ·
  <a href="#部署与接口">部署与接口</a> ·
  <a href="#文件结构">文件结构</a>
</p>

---

## 核心功能

- **实时拉取 B 站礼物与房间图标**：打开配置页时通过本地代理 `/api/gifts` 合并 B 站全局礼物列表与指定直播间面板图标（默认房间号 `2233`，缓存 5 分钟），大航海（舰长 / 提督 / 总督）内置本地高清图标。
- **即开即用的 OBS 透明展示**：展示页默认透明背景，呈现「礼物图标 + 数量 + 菜单文字」，支持自定义 18 种预设字体、字号（`12–72px`）、文字颜色以及可选的深蓝底粉色边框卡片背景。
- **双模式排版**：支持**纵向列表**与**横向单行滚动**（内容超出展示宽度时自动从右向左平滑循环滚动）。
- **服务端 Token 持久化**：配置保存至 SQLite 并自动缓存允许域名的礼物图标到本地，生成固定长度 `?t=<token>` 链接供 OBS 浏览器源读取；同时向后兼容旧版 `?c=` Base64URL 链接。
- **零第三方依赖**：前端采用原生 HTML / CSS / JavaScript，服务端仅依赖 Python 3 标准库，无需构建或安装额外包。

---

## 快速开始

### 1. 启动本地服务

```bash
python server.py
```

服务默认监听 `http://127.0.0.1:38456`（访问根路径 `/` 会自动打开配置页 `settings.html`）。

### 2. 编辑菜单并接入 OBS

1. 浏览器打开 `http://127.0.0.1:38456/`。
2. 在**外观设置**中调整背景、字体、字号、文字颜色、菜单方向与直播间号。
3. 点击**添加菜单项**，按礼物名称或 ID 搜索选择礼物，设置数量并填写菜单文案。
4. 在实时预览区确认效果后，点击**保存并复制链接**，生成 `index.html?t=<token>`。
5. 在 OBS 中添加**浏览器源**，粘贴链接，建议初始尺寸约 **400×350**（横向滚动可按底栏宽度调整），背景默认透明。

> [!NOTE]
> - **哔哩哔哩直播姬与旧版 OBS**：直播姬请使用**浏览器源**添加链接，勿使用「网页」窗口；若更新后画面仍空白，请删除旧浏览器源重新添加并刷新。展示页 [index.html](index.html) 使用非模块化脚本 [js/display.bundle.js](js/display.bundle.js) 以兼容旧版 OBS CEF 内核。
> - **访问协议**：请通过 `http://` 或 `https://` 地址接入浏览器源，避免使用 `file://` 协议导致 `/api/configs/<token>` 与 `/api/gifts` 无法请求。

---

## 配置面板

[settings.html](settings.html) 提供完整的交互式编辑与持久化能力：

- **本地草稿与最近配置恢复**：未保存的编辑内容自动保存在浏览器 `localStorage`；若 URL 未携带 `?t=`/`?c=` 且无本地草稿，页面会自动尝试读取最近一次保存的 `biligift_last_token` Cookie 恢复配置。
- **不可变 Token 链接**：每次保存都会写入 SQLite 并生成新的 token，旧链接保持不变；编辑内容或通过**导入已有 token 链接**导入后，修改会作为本地草稿保存，重新保存时生成新 token，不会影响正在直播间使用的旧链接。
- **大航海优先检索**：礼物搜索结果始终优先展示本地内置的**舰长**（`100003`）、**提督**（`100002`）、**总督**（`100001`）三项大航海固定项。

---

## URL 参数

展示页 [index.html](index.html) 优先读取新版 `?t=<token>` 从服务端加载配置，同时继续兼容旧版 `?c=<Base64URL>` 自包含链接。

<details>
<summary>完整 URL 参数与 JSON 数据格式（<code>?t=</code> 与旧版 <code>?c=</code>）</summary>

| 参数 | 格式要求 | 行为说明 |
| --- | --- | --- |
| `t` | 20–32 位 `[A-Za-z0-9_-]` | **推荐**。展示页请求 `GET /api/configs/<token>` 获取服务端保存的配置与本地缓存图标。 |
| `c` | Base64URL 编码 JSON | **旧版兼容**。支持完整格式与短键压缩格式；若配置项未携带 `icon`，会自动回退本地大航海图标或请求 `/api/gifts`。 |

**完整配置 JSON 结构**（服务端存储与 `?c=` 完整格式）：

```json
{
  "items": [
    { "giftId": 31036, "count": 5, "text": "上车一小时", "icon": "/api/icons/..." }
  ],
  "style": {
    "bg": false,
    "fontFamily": "PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif",
    "fontSize": 22,
    "color": "#ffffff",
    "layout": "vertical",
    "roomId": "2233"
  }
}
```

| `style` 字段 | 类型 / 范围 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `bg` | `boolean` | `false` | `false` 为透明背景；`true` 显示深蓝底 + 粉色左边框卡片样式 |
| `fontFamily` | `string`（≤ 200 字符） | `PingFang SC, ...` | 菜单字体栈，配置页提供 18 种预设 |
| `fontSize` | `number`（`12`–`72`） | `22` | 主文字号（px） |
| `color` | `#rrggbb` | `#ffffff` | 主文字颜色 |
| `layout` | `"vertical"` \| `"horizontal"` | `"vertical"` | 纵向列表或横向单行滚动（溢出容器宽度时启用动画） |
| `roomId` | 数字字符串（≤ 12 位） | `"2233"` | 用于拉取房间礼物面板动态图标的直播间号 |

**旧版 `?c=` 短键压缩格式**（用于缩短 URL 适配直播姬长度限制）：

```json
{
  "i": [{ "g": 31036, "n": 5, "t": "上车一小时" }],
  "s": { "b": 0, "z": 22, "c": "#ffffff", "f": "...", "l": "h", "r": "2233" }
}
```

</details>

---

## 部署与接口

- **本地运行**：执行 `python server.py` 后通过 `http://127.0.0.1:38456` 使用，无需额外配置。
- **公网部署**：建议让静态页面与 `/api/*` 挂载在同一 HTTPS 域名下，使用 Nginx 反向代理至 `127.0.0.1:38456` 并透传 `X-Real-IP` 请求头以保证按客户端 IP 限流准确（`server.py` 内的 `Set-Cookie` 默认带 `Secure` 标记，HTTPS 下可正常保存最近配置 Cookie）。

> [!IMPORTANT]
> 配置数据库 `data/configs.sqlite3` 与图标缓存 `data/icons/` 默认存放在 `data/` 目录（已加入 [.gitignore](.gitignore)）。公网部署请单独备份该目录；虽然 [server.py](server.py) 已拦截 `/data` 与 `/.git` 访问，在 Nginx 等前置反代层也应避免将 `data/` 暴露为静态目录。

<details>
<summary>HTTP 接口、限流规则与环境变量（<code>server.py</code>）</summary>

**环境变量**：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `PORT` | `38456` | HTTP 服务监听端口（绑定 `127.0.0.1`） |
| `BILIGIFT_DATA_DIR` | `./data` | 数据与图标缓存根目录 |
| `BILIGIFT_DB` | `<DATA_DIR>/configs.sqlite3` | SQLite 数据库文件路径 |

**服务端接口**：

| 方法与路径 | 说明 | 限制 / 缓存 |
| --- | --- | --- |
| `GET /healthz` | SQLite 连通性健康检查 | 返回 `{"ok": true}` |
| `GET /api/gifts?room_id=2233` | 合并 B 站 `giftConfig` 与 `roomGiftList` | 内存 + SQLite 缓存 5 分钟；限流 10 次/分钟/IP |
| `POST /api/configs` | 校验并保存配置，下载 B 站图标至本地，返回 token | 请求体 ≤ 64 KB；最多 30 项；单文字 ≤ 100 字符；图标 ≤ 3 MB（仅限 `.hdslb.com` / `.bilibili.com` / `.bilivideo.com`）；限流 10 次/分钟/IP |
| `GET /api/configs/<token>` | 按 token 读取已保存配置 | 更新 `last_access_at` |
| `GET /api/last-config` | 读取 `biligift_last_token` Cookie 对应的最近配置 | `Cache-Control: no-store` |
| `GET /api/icons/<filename>` | 读取服务端缓存的礼物图标 | `Cache-Control: public, max-age=31536000, immutable` |

</details>

---

## 文件结构

| 路径 | 说明 |
| --- | --- |
| [index.html](index.html) | OBS / 直播姬展示页入口，读取 `?t=` 或 `?c=` 参数渲染菜单 |
| [settings.html](settings.html) | 菜单配置编辑页，支持礼物检索、样式定制、实时预览与 token 导出/导入 |
| [server.py](server.py) | Python 3 静态文件服务、B 站礼物 API 代理、SQLite 配置存储与图标缓存 |
| [js/display.bundle.js](js/display.bundle.js) | 展示页非模块化兼容脚本（适配直播姬与旧版 OBS） |
| [js/display.js](js/display.js) | 展示页 ES Module 入口 |
| [js/settings.js](js/settings.js) | 配置页交互逻辑、本地草稿与服务端保存/导入 |
| [js/config.js](js/config.js) | `?c=` Base64URL 编解码、草稿存储与 `/api/configs` 请求封装 |
| [js/gifts.js](js/gifts.js) | 礼物列表拉取、搜索、价格格式化与大航海固定项定义 |
| [js/render.js](js/render.js) | 菜单 DOM 渲染、字体预设与纵向/横向滚动控制 |
| [css/display.css](css/display.css) | 展示页样式（默认透明，支持 `.has-bg` 深蓝卡片与横向滚动动画） |
| [css/settings.css](css/settings.css) | 配置页暗色主题表单与棋盘格预览区样式 |
| `assets/guards/` | 大航海固定图标（`jianzhang.png`、`tidu.png`、`zongdu.png`） |

---

## 许可证

本项目采用 [GNU Affero General Public License v3.0](LICENSE)（AGPL-3.0）授权。
