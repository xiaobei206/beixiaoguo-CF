## 当前版本：v0.1.37（2026-12-19）

### CENC/播放链路稳定性维护
- 加固 CENC MP4 元数据边界、Go/WASM 布局租约、同 token 并发解析与 Range 流取消清理。
- 强化 WASM 运行时退出检测/恢复，并修正播放器日志、画质预取、切集监听、Toast 与复制回退。
- 增加播放进度续播、默认倍速/画质/自动连播记忆、长剧分段选集和统一诊断包。
- 本版本先以维护仓库 CI、Pages Functions/Workers 构建及 runtime smoke 为准；GitHub Release 不代表部署 fork 已同步或生产 Cloudflare 已更新。

### v0.1.35 历史记录：通用接力协议 v1 字段对齐
- 设备列表 API 明确标记 `localNetworkDiscovery: false`、`directTcp: false`、`localBridgeRequired: true`，不把公共 Cloudflare 边缘伪装成家庭 LAN 设备发现器。
- 浏览器接力命令按协议 v1 附带剧名、集数、毫秒进度与发送端设备元数据；成功提示优先采用接收端回执消息。
- 真实 LAN 发现 / TCP 播放交接仍需 N1 或本地助手。此版本没有声称 CF Pages/Workers 已完成对电视的物理接力。



### OpenHongGuo v1.1.3：明文视频 DRM 误判修复

- Go/WASM 固定构建自有 OpenHongGuo v1.1.3（commit `1709879da9a20c520e66fc12aeaacadd3419011f`），并由静态门禁校验 SDK ref/commit 与播放/CENC 能力。
- 修复明文 video_tab 视频被遗留 DRM 元数据误判的问题，保留真正加密媒体的 CENC/Range 路径。
- Release 只发布代码与构建元数据；不会自动部署到生产 Cloudflare Pages/Workers。

## [0.1.32] - 2026-12-08

### openhongguo v1.0.8：HEVC VPS/DPB-aware level normalization

- 默认 Go/WASM 构建固定升级到自有正式 Release `openhongguo v1.0.8`，tag 精确 commit `1868fed07a6cbeb72fbef76d0730d89d7476ecde`；构建脚本 fetch tag 后必须核对完整 commit。
- 构建源码门禁新增 `internal/media/hevc.go: hvccRequiredDPB` 检查，确保打入的 SDK 包含 HEVC VPS decoded-picture-buffer 感知 level 归一化修复；静态检查同时验证 SDK ref/commit 与这项门禁。
- Pages、Workers、Node/WASM 均从同一 SDK tag 构建，继续验证 Go vet/test、CENC native/WASM、Node tests、Pages Functions runtime smoke、Workers dry-run/runtime smoke 与 Windows npm test。
- 保留 V5 VideoTab 优先和有界回退、MiniReel 独立播放身份/两小时缓存、CENC/Range、媒体会话、HEIC 兼容及匿名无数据库架构。
- 本版本只发布维护仓库源码快照和 build-info；不自动同步只读部署 fork `qmancf206/beixiaoguo-CF`，不执行 Cloudflare Pages/Workers 生产部署。生产运行版本与真实浏览器/媒体播放仍需另行验收。

## v0.1.31 · openhongguo v1.0.7

- Go/WASM SDK 固定升级到自有正式 `openhongguo v1.0.7`（commit `d4080728a1ee077ac776314e3a33b9d9b39b1146`）；构建前校验 tag、commit 与独立 MiniReel 播放身份源码。
- 播放使用独立 MiniReel 身份和两小时缓存；在播放身份遇到空业务响应或 `110001` 时按 SDK 逻辑刷新当前播放身份，不与片库身份混用。
- 保留原有 V5 VideoTab 优先及单集/Dynamic/Multi/Legacy 有界路由、CENC/Range、媒体会话、图片代理、HEIC 客户端回退和 DEBUG。
- Release 只交付维护仓库构建元数据，不会自动同步只读部署 fork 或部署 Cloudflare Pages/Workers；生产 health 与真实浏览器验收仍需独立确认。

## 0.1.29 — openhongguo v1.0.5 与当前浏览器匿名身份管理

- 固定 Go/WASM SDK 到自有正式 Release v1.0.5（commit `d8b8fcf706bcf711c43d6b29d4556096ca8f6e28`），构建时验证播放 110001 处理及手动 ResetDevice 失败回滚源码标记。
- DEBUG 面板新增“更换当前会话匿名设备”。只影响发起操作的当前浏览器会话；不会清除收藏、历史、播放进度和设置。
- 保留原有 CENC/Range、DEBUG、HEIC 和无账号架构。此仓库 GitHub Release 不代表生产 Cloudflare 已部署。

# 贝小果 Cloudflare

贝小果的 Cloudflare 轻量化版本。协作开发前必须阅读 [AGENTS.md](AGENTS.md)、[PROTOCOL.md](PROTOCOL.md) 和 [HANDOFF-CN.md](HANDOFF-CN.md)：AGENTS 是强制开发规矩，PROTOCOL 是逐轮操作协议，HANDOFF 记录真实进度、CI、部署状态与下一步。

当前开发版本：0.1.32

0.1.28 将 Cloudflare 默认 Go/WASM SDK 固定升级到自有正式 Release openhongguo v1.0.4（commit a74e7ea72249c8c16533e4ec4cb565d8daff1dc9），并由构建静态门禁核验 110001 播放身份轮换源码标记及 Pages/Workers/Node 构建信息。保留显式 BXG_OPENHONGGUO_REF 覆盖入口供受控实验使用。

0.1.24 修复 0.1.22 主页精简时误删收藏存储与播放状态上报函数造成的启动/播放回归：恢复 loadFavorites、saveFavorites、setPlaybackActivity，并将三项函数声明及调用纳入静态回归检查。尤其 loadFavorites 缺失会在 state 初始化阶段立即抛出 ReferenceError，导致 DEBUG、导航、搜索、榜单和首次片库请求全部未执行。同步更新资源 URL 到 v=0.1.24。
0.1.22 清理了已失效的浏览器自选线路、已完成任务的上游图片格式探测、主页部署教程，以及 Cloudflare 版并不支持的常驻预热/服务端缓存设置入口。主页只保留看剧所需功能和 DEBUG 诊断面板。0.1.21 的 HEIC/HEIF 浏览器本地解码与受限原图代理继续保留；iPhone 13 / iOS 16 Safari 仍需真实验收。

## 开发原则

- 与原版 beixiaoguo-web 分开开发，不修改 N1 正式版。
- 保持匿名，不增加账号系统或用户资料收集。
- 复用原生 HTML、CSS、JavaScript，不引入大型前端框架。
- Pages 静态资源与 Functions 分离；不依赖自管 VPS 或数据库。
- 不把尚未验证的功能标成已实现；CENC 解密和电视接力按实际兼容性维护。

## 功能状态

- [x] 响应式 UI、PWA 清单和应用图标。
- [x] Pages Functions 与独立 Workers 入口。
- [x] 推荐、搜索、热搜、新剧、榜单、详情、分集和多季 API 适配。
- [x] 渐进式 MP4 CENC AES-CTR 边缘 Range 解密与加密媒体会话。
- [x] Cloudflare 图片受限代理；HEIC/HEIF 在不支持原生显示的浏览器中使用自托管解码器本地转 JPEG。
- [x] 主页保留前端/边缘 DEBUG 诊断包。
- [ ] 真实上游推荐、搜索、详情和播放仍需持续验收；CI 不代表真实上游分集端到端播放。
- [ ] 电视接力；公共边缘函数无法直接对家庭局域网做 mDNS 发现。

## 0.1.28 SDK 与发布说明

- 默认从自有 [openhongguo v1.0.4 Release](https://github.com/xiaobei206/openhongguo/releases/tag/v1.0.2) 构建 Go/WASM，固定 commit 为 `a74e7ea72249c8c16533e4ec4cb565d8daff1dc9`，不再随滚动 main 变化。
- Pages、Workers 和 Node SDK smoke test 都会核对 ref 与完整 commit；需要实验其他源码时可通过 `BXG_OPENHONGGUO_REF` 显式覆盖。
- 本次仅更新 GitHub 代码 Release 与 SDK 固定版本；部署 fork 和 Cloudflare 实际运行版本需单独同步/验收。

## 构建与验证

- Pages 静态资源输出目录：`public`；Functions 位于仓库根目录 `functions/`。
- Workers 入口：`worker.js`，配置：`wrangler.worker.jsonc`。
- `npm test` 执行静态检查、媒体会话、图片代理、HEIC 客户端回退和 SDK 测试。
- GitHub Actions 同时验证 Linux、Windows、Pages Functions 与 Workers 构建/运行时烟雾测试。

## 文档

- `VERSION`：当前版本。
- `DEVELOPMENT-LOG-CN.md`：累计开发日志。
- `docs/architecture.md`：架构与迁移说明。
- `HANDOFF-CN.md`：单一交接入口。
- `PROTOCOL.md`：后续对话 GPT 的逐轮操作协议。

## 声明

本项目为个人学习与研究项目，与红果短剧及其运营方无关联。请遵守上游平台条款和适用法律。上游 SDK 的使用须遵守其单独的许可证和免责声明。
