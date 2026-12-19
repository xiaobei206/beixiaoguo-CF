## [0.1.37] - 2026-12-19

### CENC 边缘解密、WASM 生命周期与播放器稳定性

- CENC 解析补齐 MP4 顶层 box 数量、IV/constant IV、senc/saiz/saio、stsc 单调性和 subsample 范围校验；避免畸形媒体元数据触发越界或错误解密。
- Go/WASM CENC 上下文增加租约、同 token singleflight、有限容量与安全数值校验；解密 Range 流在正常完成、取消或错误时统一释放租约。
- WASM 运行时退出时清理失效 Promise/API，并增强 OpenHongGuo 的实例 exports 校验及退出状态记录；Workers smoke 新增异常退出后的恢复探测。
- 浏览器端修复诊断日志换行、画质预取缓存命中、切集监听器取消、Toast 顶层弹窗遮挡、复制回退、电视回执来源校验、重复 ended 监听等问题；补充续播进度、播放偏好记忆和长剧分段选集。
- 新增 WASM 生命周期、CENC 上下文注册表和解密流的回归测试。完整 Linux/Windows CI 与 Pages/Workers runtime smoke 结果以本提交的 Actions 为准。
- 本 Release 仅发布维护仓库源码及构建元数据；不自动同步只读部署 fork `qmancf206/beixiaoguo-CF`，也不执行 Cloudflare Pages/Workers 生产部署。真实浏览器、上游媒体和生产 health 仍需单独验收。

## 0.1.36 — 网页直接接力到电视

- CF 网页增加电视 IP/端口/接力码输入、无副作用 `device_info_ack` 检查、直接 HTTP 表单发送及真实 `play_ack` 校验。播放信息送往电视本地接收器，电视自己解析和播放，不要求 N1、不转发视频。
- Cloudflare API 明确声明可手动直连电视，拒绝被用作云端接力代理；修正回归静态检查并同步前端/Functions/页脚/资源缓存版本。
- 实机验收仍须在同一 Wi-Fi 上测试 Chrome/Safari 的本地网络访问、弹窗回执与电视播放状态。

## [0.1.35] - 2026-12-18

### 通用接力协议 v1 字段对齐（Cloudflare 边缘能力明确声明）
- Pages Functions 与 Workers 共用 API 设备列表的协议声明：标准字段为 `protocol`、`deviceInfo`、`playbackAck`、`localNetworkDiscovery`、`directTcp` 与 `localBridgeRequired`。公共边缘仍明确不能直接访问用户家庭 LAN。
- 浏览器接力请求增加 `protocol: 1`、剧名、集数、毫秒进度和发送端名称/设备 ID/类型/平台元数据；统一未来对接 N1 / 本地助手的字段契约。
- 成功回显优先显示接收端的真实消息、设备名、剧名和集数；不能发现家庭网络设备时显示 API 给出的具体原因。
- 本次只统一 Cloudflare API 契约与前端负载；不会伪称边缘 Worker 已实现原始 TCP 传输或 mDNS 发现，也不代表线上已部署。

## [0.1.34] - 2026-12-15

### OpenHongGuo v1.1.3：修复明文视频误判 DRM
- Go/WASM 主构建固定升级到自有正式 SDK v1.1.3，精确源码 commit `1709879da9a20c520e66fc12aeaacadd3419011f`；源码 tag/commit 与能力门禁必须通过。
- 修复明文 `video_tab` 视频携带遗留 `gear_des_key` / `check_info` 字段时被错误识别为 DRM、因缺少内容密钥无法起播的问题，保留真正加密媒体的 CENC/Range 解密路径。
- 重新运行 SDK Go tests、Node/WASM 构建、CENC native/WASM 等价测试、Pages Functions 与 Workers runtime smoke。
- 本 Release 仅发布源码版本和 build-info/校验资产，不部署 Cloudflare Pages/Workers 生产环境。

## [0.1.33] - 2026-12-12

### 升级 openhongguo v1.1.0
- 默认 Go/WASM 构建固定到自有正式 Release `openhongguo v1.1.0`，精确源码 commit `a2f0299e02a2a7a83d2a70de2ba3cff377d3c9a9`；构建前校验 tag/commit 一致。
- 保留 SDK vet/test、源码能力门禁、Node/WASM、CENC native/WASM、Pages Functions 与 Workers runtime smoke 验证。
- 本 Release 只发布维护仓库源码/构建元数据，不自动部署 Cloudflare Pages/Workers，也不自动同步只读部署 fork；生产环境须单独验收。

## [0.1.32] - 2026-12-08

### openhongguo v1.0.8：HEVC VPS/DPB-aware level normalization

- 默认 Go/WASM 构建固定升级到自有正式 Release `openhongguo v1.0.8`，tag 精确 commit `1868fed07a6cbeb72fbef76d0730d89d7476ecde`；构建脚本 fetch tag 后必须核对完整 commit。
- 构建源码门禁新增 `internal/media/hevc.go: hvccRequiredDPB` 检查，确保打入的 SDK 包含 HEVC VPS decoded-picture-buffer 感知 level 归一化修复；静态检查同时验证 SDK ref/commit 与这项门禁。
- Pages、Workers、Node/WASM 均从同一 SDK tag 构建，继续验证 Go vet/test、CENC native/WASM、Node tests、Pages Functions runtime smoke、Workers dry-run/runtime smoke 与 Windows npm test。
- 保留 V5 VideoTab 优先和有界回退、MiniReel 独立播放身份/两小时缓存、CENC/Range、媒体会话、HEIC 兼容及匿名无数据库架构。
- 本版本只发布维护仓库源码快照和 build-info；不自动同步只读部署 fork `qmancf206/beixiaoguo-CF`，不执行 Cloudflare Pages/Workers 生产部署。生产运行版本与真实浏览器/媒体播放仍需另行验收。

## [0.1.31] - 2026-12-04

### openhongguo v1.0.7：独立 MiniReel 播放身份
- Cloudflare Go/WASM SDK 固定至自有正式 Release `v1.0.7`，精确 commit `d4080728a1ee077ac776314e3a33b9d9b39b1146`；构建源码门禁确认 SDK 包含独立 MiniReel 播放身份、两小时缓存和路由级身份刷新。
- MiniReel 播放身份与目录/片库匿名身份分离；播放路由遇到 SDK 识别的空响应或 110001 时刷新独立播放身份并按当前路由重试，不把播放身份写入共享 ProfileStore。
- Node smoke、Pages Functions/WASM smoke 和 Workers runtime smoke 均校验 SDK ref、commit 与 MiniReel build-info。
- 保留既有详情/分集接口修复、V5 VideoTab 优先和有界回退、CENC/Range、媒体会话、HEIC 图片回退及匿名无数据库架构。
- 本 Release 只发布维护仓库 GitHub 源码/构建元数据；不自动同步只读部署 fork，也不部署 Cloudflare Pages/Workers。生产 health 与同一浏览器会话真实播放仍待单独验收。

## [0.1.30] - 2026-12-04

### openhongguo v1.0.6：V5 详情协议与 VideoTab 优先播放
- 将默认 Go/WASM 源码 SDK 固定升级到自有正式 Release `openhongguo v1.0.6`，tag 必须精确解析到 `f64f149b4a8dbd46f74a6879d52d14c3ebf207ba`；构建前执行 SDK vet/test 与 Node/WASM build。
- 同步详情、短剧排行、弹幕接口的原生 V5 签名与请求元数据映射；suggest 仍使用独立 V3 路由。
- 播放取源优先使用 V5 签名的 VideoTab 路由；仅对允许恢复的临时传输/服务端故障或路由不可用按 SDK 有界策略回退 single、multi、legacy；每次主机尝试重新签名，认证、限流、参数错误和取消请求不盲目切换。
- 构建源码门禁额外检查 VideoTab 已提升为首选路由；保留播放 110001 有界恢复、手动 ResetDevice 失败回滚、EGDI/心跳、CENC/Range、HEIC 图片代理和匿名无数据库架构。
- 继续执行 Linux/Windows npm test、SDK Go vet/test、CENC native/WASM、Pages Functions/WASM runtime smoke、Workers dry-run/runtime smoke。
- 本 Release 只发布维护仓库 GitHub 源码/构建元数据；不会自动同步只读部署 fork，也不会部署 Cloudflare Pages/Workers。生产版本须单独检查 Worker Build、Pages Deployment 和 health。

## [0.1.29] - 2026-12-03

- Final release candidate: openhongguo v1.0.5 SDK metadata, Pages Functions and Workers runtime smoke are green; production deployment remains separate.

### openhongguo v1.0.5 与手动匿名身份管理
- Cloudflare 默认 Go/WASM SDK 固定升级到自有正式 Release openhongguo v1.0.5（commit d8b8fcf706bcf711c43d6b29d4556096ca8f6e28）；构建门禁同时校验播放 110001 身份轮换与手动 ResetDevice 失败回滚能力。
- DEBUG 面板新增“更换当前会话匿名设备”，只重置当前浏览器的 CF 混合模式 profile，不影响其他浏览器会话；不清除收藏、历史、播放进度或设置。
- 手动操作开始/成功/失败均写入脱敏诊断事件；自动 deviceResets 策略保持不变。
- 保留 CENC/Range、媒体会话、HEIC 图片代理、浏览器本地转换、边缘 trace 和匿名无数据库架构。
- CI/Release 仅验证源码与构建；不会同步只读部署 fork，也不会部署 Pages/Workers。生产运行版本需单独确认。

## [0.1.28] - 2026-12-03

### 同步 openhongguo v1.0.4 播放身份恢复
- Cloudflare 默认 Go/WASM SDK 固定升级到自有正式 Release openhongguo v1.0.4（commit a74e7ea72249c8c16533e4ec4cb565d8daff1dc9），构建时校验 tag/commit，并新增源码门禁确认播放专用 110001 身份轮换逻辑存在。
- 混合模式 SDK client 保持 deviceResets: 1：播放接口遇到 HTTP 200 + 业务码 110001 时，最多轮换一次本会话的匿名 profile 并重试；其他 API 的 110001 不触发轮换。
- 统一更新 VERSION、package.json、Functions API、前端 APP_VERSION、页脚和 JS/CSS 缓存参数为 0.1.28。
- 保留 CENC/Range、媒体会话、HEIC 图片代理、浏览器本地转换、DEBUG/边缘 trace 和匿名无数据库架构。

### 验证范围与部署边界
- CI 执行 Go SDK/CENC native/WASM、Node、Pages Functions/WASM smoke、Workers dry-run/runtime smoke 与 Windows npm test。
- 本 Release 只表示维护仓库源码和构建产物已验证；不会自动同步只读部署 fork，也不会自行部署 Cloudflare Pages/Workers。生产运行版本需单独核对。
- 用户提供的 0.1.27 实际诊断曾显示 discover/rank 上游 200、详情 HTTP 502，但未含播放请求；该证据不能证明 CF 当时发生 110001。真实播放恢复仍待部署后验收。

## [0.1.27] - 2026-12-03

- 正式发布验证：Windows/Ubuntu CI、Go SDK、Pages Functions/WASM 和 Workers dry-run/runtime smoke 全部通过；本次仅发布 GitHub 构建元数据，不部署生产 Cloudflare。

### openhongguo v1.0.3 编码兼容回退
- Cloudflare 默认 Go/WASM SDK 固定升级到自有正式 Release `openhongguo v1.0.3`（commit `c38e6e063173845b3f65f8f294981a38d41321ba`），构建时校验 tag 与 commit 一致。
- 同步 `fallback_api` 多参数兼容取源：按上游候选编码请求备用清晰度，优先 H.264；ByteVC2/VVC-only 模型不再被误识别为正常视频流。
- 保留 Pages / Workers Go/WASM、CENC AES-CTR Range、图片代理、边缘缓存、HEIC 回退和 DEBUG 诊断链路。
- CI 将执行 Go SDK、CENC native/WASM、Node、Pages/Workers 构建及运行时 smoke；本 Release 仍仅交付源码/构建元数据，不会自动部署生产 Cloudflare Pages/Workers。
- 浏览器和真实媒体分集播放仍需目标 iPhone/Safari 与生产环境验收。

## [0.1.26] - 2026-12-02

### openhongguo SDK 固定版本
- Cloudflare 默认 Go/WASM SDK 从滚动的 `main` 固定到自有正式 Release `openhongguo v1.0.2`。
- Release tag 必须解析到已审计 commit `68fd4d23afd8f2688bae874b37ea1604b518cb79`；构建阶段发现 tag/commit 不一致会直接失败。
- Node、Cloudflare Pages Functions 和独立 Workers 三组 smoke test 均核对 SDK Release ref 与 commit，确保发布产物确实使用指定版本。
- 保留 `BXG_OPENHONGGUO_REF` 显式覆盖入口，仅用于受控实验；常规 CI 与发布不跟随移动的 main。

### 保持不变与验证边界
- 不改变主页导航、匿名访问、CENC AES-CTR Range 解密、媒体会话、边缘缓存、图片代理、HEIC 回退和 DEBUG 诊断流程。
- CI 覆盖 Go SDK、CENC native/WASM、Node 测试、Pages/Workers 构建及本地运行时 smoke；CI 不代表真实上游分集播放或 iPhone Safari 已完成实测。
- 本 Release 是 GitHub 源码/构建元数据版本，不会自动同步只读部署 fork，也不会自行部署 Cloudflare Pages/Worker。部署状态必须以 fork SHA、Cloudflare Build 和生产 health 版本独立确认。
