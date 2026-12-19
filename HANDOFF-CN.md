### 2026-12-19 · v0.1.37 候选实现已通过 CI（正式 Release 标记待提交）

- 当前已验证的实现提交：`3b71aca0e0117ade4605ba910b2f78564da51ea4`；基线提交为 `da5e2973b14070b7363d5cfb79e50589ca230f7b`（`v0.1.36`）。版本号、包/API/前端版本均同步到 `0.1.37`。
- GitHub Actions [CI #50492365005](https://github.com/xiaobei206/beixiaoguo-CF/actions/runs/50492365005) 对实现提交 `3b71aca` 已全部通过：Linux 的 `npm test`、Pages Functions bundle/runtime smoke、Workers dry-run/runtime smoke（含 `sdk=recovery-probe`），以及 Windows `npm test`。这组结果只对应上述实现提交；后续 Release 标记提交仍需经过自己的 CI。
- CENC 加固包括 MP4 box/IV/auxiliary info/stsc/subsample 边界验证、Go/WASM CENC 布局租约与同 token singleflight、安全数值校验，以及 Range 流在结束/取消/错误时释放 lease。WASM 运行时退出恢复、前端续播/播放偏好/分段选集/诊断包/Toast/复制回退和严格电视消息 origin 校验均已纳入候选实现。
- 部署 fork `qmancf206/beixiaoguo-CF` 当前已核实 SHA 为 `0cface2c8d1809f11df11ac51587c7e286c5e5da`，连接只读，本轮未同步。真实 Cloudflare Pages/Workers 运行版本、`/api/v1/health`、真实上游媒体 Range 播放和浏览器到电视联调均未在本轮实机验收；不得将 CI 或 GitHub Release 等同于生产部署/播放问题已解决。
- 下一步：在这份记录进入 main 后，追加唯一的 `release: prepare v0.1.37 final` 标记提交，确认该提交的 CI 全绿和 GitHub Release 生成；生产 fork 同步/部署需要有写权限账号另行执行。

### 2026-12-18 · v0.1.36 浏览器直连接力（纠正 N1 强依赖）

- 纠正上一候选的错误实现：仅添加元数据字段并固定返回 `LOCAL_NETWORK_REQUIRED` 并不等于完成接力。当前网页改为手动输入电视 IP/端口/编号，先做无副作用设备信息核验，再直接通过本地 HTTP 表单向电视发送播放元数据。
- 电视独立解析/播放；不发送媒体直链、解密密钥或视频数据，不要求 N1 做中转。CF API 不再把本地桥接器声明为必需；其 `/tv/handoff` 明确拒绝云端代转。
- 新增真实回执 ID/设备身份/state 校验；仅 `accepted=true && state=playing` 才算成功。更新静态门禁和资源缓存版本。
- CI/Release 与实机浏览器到电视验证需分别记录；当前不声称生产 Pages/Workers 已部署，也不声称已通过手机浏览器/电视的实机联调。

---

### 2026-12-18 · v0.1.35 通用接力协议 v1 字段对齐

- 已合入 main：Functions 的 `tv/devices` 返回统一协议版本/能力声明；`tv/handoff` 保留 `LOCAL_NETWORK_REQUIRED`，说明公共 Cloudflare 边缘不能直连家庭 LAN。
- 网页发送端新增浏览器平台、类型、名称与本机 ID 元数据，并在负载中带 `protocol`、`series_title`、`sender_name`、`sender_device_id`、`sender_device_type`、`sender_platform`；回显优先使用接收端真实消息。
- 变更后需执行 npm test 与 Pages/Workers runtime smoke，并分别核对 CF / CF Next 主线。维护仓库提交不代表部署 fork 已同步或 Cloudflare 实际生产环境已更新。

---

### 2026-12-08 · v0.1.32 / openhongguo v1.0.8 发布候选

- 维护仓库 main 已准备升级：应用 VERSION/package.json/API VERSION/前端 APP_VERSION/页脚与资源 cache key 同步到 0.1.32；默认 Go/WASM SDK 固定到自有正式 `openhongguo v1.0.8`，tag commit `1868fed07a6cbeb72fbef76d0730d89d7476ecde`。
- 构建脚本与静态检查已新增 HEVC DPB 门禁：要求 `internal/media/hevc.go` 存在 `hvccRequiredDPB`，并校验 SDK ref/commit/build-info 一致。
- 保留 V5/VideoTab、有界回退、MiniReel 两小时独立身份、CENC/Range、媒体会话、HEIC 和 DEBUG；不触碰只读部署 fork。
- Release 状态：当前记录为候选，正式 commit SHA、CI/Release URL 与资产在运行结束后回填。该 GitHub Release 不会自动同步 `qmancf206/beixiaoguo-CF`，也不会部署 Cloudflare Pages/Workers。
- 真实生产 Workers/Pages health 和浏览器详情、分集、受保护媒体播放仍未验收；不得把维护仓库 CI 或 GitHub Release 描述为生产修复完成。

# 贝小果 Cloudflare 交接索引

### 2026-12-04 · v0.1.31 SDK v1.0.7 最终验证

- 最终 SDK 源码为 `openhongguo v1.0.7` commit `d4080728a1ee077ac776314e3a33b9d9b39b1146`；应用版本 0.1.31。
- 首轮 Pages Runtime smoke 因 health 诊断未透传 MiniReel build-info 而失败；已在修复提交 `23c443489e5dc7976d0398e127dca9bc52bdbfa8` 补充 `miniReelPlaybackIdentity` / `miniReelIdentityTTLHours`，不改变 SDK 行为。
- 修复提交 CI Run [#47369148859](https://github.com/xiaobei206/beixiaoguo-CF/actions/runs/47369148859) Linux build-and-smoke 与 Windows npm test 均成功。正式 Release 由本次 final marker 提交的 CI 成功后发布。
- Release 不会同步只读 fork `qmancf206/beixiaoguo-CF`，也不会部署 Cloudflare Pages/Workers；生产同步、Cloudflare Build/health 与真实浏览器播放须独立验收。


### 2026-12-04 · v0.1.31 / openhongguo v1.0.7（升级候选）

- 主线 Go/WASM SDK 固定到自有正式 `openhongguo v1.0.7`，源码 commit `d4080728a1ee077ac776314e3a33b9d9b39b1146`；同步 SDK 构建脚本、Node/Pages/Workers smoke 与静态门禁。
- Core 新增独立 MiniReel 播放身份，采用两小时缓存；目录身份与播放身份分离。播放错误触发的是独立播放身份刷新，目录身份不被覆盖。
- 应用版本统一升至 0.1.31；API VERSION、前端 APP_VERSION、页脚与 JS/CSS 缓存参数同步。
- GitHub Release 不会自动同步只读部署 fork `qmancf206/beixiaoguo-CF`，也不会部署 Cloudflare Pages/Workers；需要 CI、Release、部署 fork SHA、Cloudflare Build 与生产 health 分别核验。
- 真实浏览器详情、分集、播放和生产版本仍待分别验收；CI 通过不等于生产站已更新。

# 贝小果 Cloudflare 交接索引

### 2026-12-04 · v0.1.30 / openhongguo v1.0.6 升级

- 默认 Go/WASM SDK 由 v1.0.5 提升到自有正式 v1.0.6，固定 commit `f64f149b4a8dbd46f74a6879d52d14c3ebf207ba`；构建脚本与 `smoke-sdk.mjs` 同步校验 tag/commit。
- SDK 的详情/短剧排行/弹幕路由同步原生 V5 签名和元数据；播放 VideoTab 已成为首选路由，随后才按 SDK 有界规则回退。
- 版本从 0.1.29 升到 0.1.30。GitHub Release 不会自动同步只读 fork `qmancf206/beixiaoguo-CF`，也不会自动部署 Cloudflare Pages/Workers；需要 CI、Release、部署 fork SHA、Cloudflare Build 和生产 health 分别核验。
- 真实浏览器端详情、分集与播放验收仍需在同一会话、同一作品完成；不能用 CI 通过代替生产部署验收。


## 当前维护状态（2026-12-04；0.1.30 / openhongguo v1.0.6；SDK 升级提交，CI、部署 fork 与生产验收待确认）

### 2026-12-04 用户故障：浏览器详情接口与原生客户端调用链不一致

- 用户确认：更换匿名身份后 Android/iOS 已恢复播放，但 beixiaoguo-CF、CF-next 与 Web 仍不能正常工作。
- 源码已证实：Android `AppModel.loadSeries` 与 iOS `AppModel.fetchSeries/fetchEpisodes` 分别调用 `getSeries` 和 `listEpisodes`；原 CF / CF-next 的 `/api/v1/series/:id/detail` 却调用 `getSeriesBatch`。SDK 中 Batch 对应 `multi_video_detail/player/v1`，单剧详情与分集对应 `video_detail/v1/`。
- 已提交修复：`7b80f8d72bca4da0495458b9af9e1dd173e377b8`。CF 详情路由现在依序调用 `getSeries`、`listEpisodes`，继续返回前端兼容的 `{series, episodes}`；仅当分集调用错误码为 `ANONYMOUS_LIMITED` 时保留剧集详情并返回空分集，同时写入不含设备凭据的诊断事件。其他分集错误仍正常失败。
- 新增 Node 回归用例覆盖调用顺序、响应结构、匿名空分集容错、其他错误传播和剧集不存在；`npm test` 已接入该测试。
- CI 结果已确认：代码提交 7b80f8d72bca4da0495458b9af9e1dd173e377b8 的 Run [#47159113890](https://github.com/xiaobei206/beixiaoguo-CF/actions/runs/47159113890) 成功；交接文档提交的 Run [#47159423495](https://github.com/xiaobei206/beixiaoguo-CF/actions/runs/47159423495) 成功；Release workflow [#47159521772](https://github.com/xiaobei206/beixiaoguo-CF/actions/runs/47159521772) 成功（Release 不会自动部署 Worker）。
- 部署 fork qmancf206/beixiaoguo-CF 当前仍为旧 SHA 54db0390a0ee9c35ae64262e06e55699af99519d，本连接对该 fork 只读。生产 Worker/Pages 尚未更新或验收。
- **尚未证明生产已修复**：本次只提交维护仓库 `xiaobei206/beixiaoguo-CF`；部署 fork `qmancf206/beixiaoguo-CF`、Worker Build、Pages/Worker 运行版本和真实浏览器播放尚未验收。用户此前的 HTTP 200/0 字节或 502 现象是故障证据，但还没有本次改动部署后的新 trace。

### 下一步第一动作

1. 确认本提交 CI 全绿。
2. 读取部署 fork 当前 main SHA；此连接为只读，不能代用户同步 fork。
3. 由有权限的部署流程将维护 main 同步至部署 fork，并确认 Worker Build/Pages Deployment 及 `/api/v1/health` 的实际版本。
4. 使用此前出错的同一作品测试详情、分集与实际播放；记录两个上游 endpoint 的状态/响应字节数和 trace。若仍失败，按新 trace 继续定位，不以代码提交或 CI 绿灯代替实测。

### 本轮用户证据与判断
- 用户提供 Cloudflare Lite 0.1.27 诊断（2026-12-03T11:40Z）：SDK build-info 为自有 openhongguo v1.0.3；discover 和 rank 上游 HTTP 200；/api/v1/series/:id/detail 出现 HTTP 502；该诊断没有播放 API 请求记录，因此不能据此判断 CF 当时是否遇到 110001。
- 同轮开心果 Android 0.4.62 诊断明确捕获播放 /novel/player/video_detail/v1/：HTTP 200、125-byte JSON、stage=server_business_error、业务码 110001。共享 SDK v1.0.4 已对 ResolvePlayback 专门处理此码。
- openhongguo v1.0.5 已正式发布，tag 指向 d8b8fcf706bcf711c43d6b29d4556096ca8f6e28，具备 Android AAR、iOS XCFramework 与原生库资产；核心 CI 与 Release 均成功。
- 本轮 CF Lite 0.1.29 将默认 SDK 固定到 v1.0.5，并增加当前浏览器会话手动身份更换，构建源码门禁要求有播放专用 110001 身份轮换逻辑；混合模式保持 deviceResets: 1，仅播放业务码 110001 触发一次 profile rotation，非播放 API 同码不触发。

### 本轮变更 / 验证
- 更新 SDK pin、tag/commit 校验、源码门禁、package/VERSION/API/APP_VERSION/HTML 资源缓存版本与 release build-info。
- 需检查 GitHub Actions 对本轮最终 HEAD 的 Linux/Windows job 和 Release workflow；CI 通过仅代表源码/构建覆盖范围通过，不等于生产 Pages/Workers 已升级。
- 用户提供的 0.1.27 诊断在 detail API 上为 HTTP 502，未提供足够的响应体/trace，且没有播放请求；因此该 502 根因仍未确认。

### 部署边界（严格区分）
- 维护仓库：xiaobei206/beixiaoguo-CF。
- Cloudflare Worker 部署 fork：qmancf206/beixiaoguo-CF。此连接对部署 fork 的写权限只读，不能代替用户同步 fork。
- GitHub Release 不会自动部署 Pages/Workers；不能将 0.1.28 源码提交或绿色 CI 描述为 p.hiu.us.kg 已更新。
- 需要分别核实部署 fork SHA、Cloudflare Worker Build/Pages Deployment、GET /api/v1/health 的 version 和 sdkBuild commit，然后在同一个浏览器会话实测播放与错误恢复。

### 下一步第一动作
1. 核实 0.1.28 最终 CI 和 Release。
2. 有写权限的账号将维护 main 快进同步至部署 fork，并等待 Pages/Worker Build 完成。
3. 生产 health 返回 0.1.28 / SDK v1.0.4 后，使用原先失败的同一分集复现；DEBUG 应显示 playback 110001、profile rotation 次数、重试结果与最终业务状态。
4. 若仍失败，保存新 trace 的 HTTP/业务码、x-tt-logid 与请求阶段；不要仅凭 detail 502 推断播放协议故障。


### 2026-12-08 · v0.1.32 最终发布 marker

- 最终候选 CI Run #48045224838 已通过，Linux build-and-smoke 与 Windows npm test 均为 success；验证固定的 openhongguo v1.0.8 peeled commit `1868fed07a6cbeb72fbef76d0730d89d7476ecde`、HEVC VPS/DPB 源码门禁、Go/WASM 构建以及 Pages/Workers runtime smoke。
- 本提交使用发布规则要求的 commit message `release: prepare v0.1.32 final`，触发独立 GitHub Release workflow。正式 Release/Tag/资产只有在 publisher 成功后才能标记完成。
- 仅发布维护仓库源代码快照与 build-info；不部署 Cloudflare Pages/Workers，不同步只读生产 fork `qmancf206/beixiaoguo-CF`。生产部署和真实客户端播放验收仍分开处理。

---

## 当前维护状态（2026-11-29；0.1.25）

### 本轮用户最新目标与实现

- 用户要求降低获取上游视频 URL 的操作成本，不再让用户手动在 Chrome Network 面板里查长链接。
- 已在维护仓库提交实现：`8a8096f9fdf82d39cc29ded2bf9909fca6f1c5e6`（`feat: add one-click upstream media test URL copy`）。
- `GET /api/v1/media-source/:token` 从现有加密媒体会话中解封装主上游 HTTPS 地址；只返回 URL、host 和 expiry，不返回 CENC 内容密钥。会话无效返回 404，过期返回 410，未配置 Secret 时失败关闭，只支持 GET，响应 no-store。
- 主页 DEBUG 增加“复制当前集上游测试地址”。操作方式：在 `p.hiu.us.kg` 正常播放一集 → 右上角 DEBUG → 点击该按钮 → 去 Next 实验页粘贴 → 点击“测试 1 KiB Range”。换到不同分集后可以再次复制另一条 URL。
- 复制动作不写入 DEBUG 日志、诊断包或本地存储；服务端 trace 对会话令牌使用 `media-source/:token` 占位，仅记录上游 host 和 expiry。地址可能带短时签名，只用于自己的 Range 测试，禁止分享或提交。
- 新增 `scripts/test-media-source-diagnostic.mjs`，直接测试纯 helper 的有效地址解析、过期/无效会话、缺失 Secret、拒绝非 HTTPS 和不返回内容密钥。`scripts/check-static.mjs` 另行验证 API route 连接、no-store/no-referrer 头，以及 trace 只记录 host/有效期、不写 URL/token。
- CI 调试已闭环：Run [#46278730385](https://github.com/xiaobei206/beixiaoguo-CF/actions/runs/46278730385) 因测试导入完整 API handler 而触发 `gojs` 依赖失败；随后抽出 `functions/media-source-diagnostic.js`，Run [#46278979979](https://github.com/xiaobei206/beixiaoguo-CF/actions/runs/46278979979) 又暴露 HEIC 回归测试硬编码 0.1.24。提交 `0c7628ac3586e10a584c0bca9d6497c3cb999a5f` 已把版本断言改为动态校验，Run [#46279183988](https://github.com/xiaobei206/beixiaoguo-CF/actions/runs/46279183988) 与后续交接同步 Run [#46279254570](https://github.com/xiaobei206/beixiaoguo-CF/actions/runs/46279254570) 均成功。为锁住安全边界，提交 `1676b290b2576132fe81d909afd85d8ccfa565dd` 追加了路由 no-store/no-referrer 及诊断日志不含源 URL/token 的静态断言；其完整 CI Run [#46279695223](https://github.com/xiaobei206/beixiaoguo-CF/actions/runs/46279695223) 也已成功，包含 Windows npm test、Linux 静态检查/SDK 冒烟、Pages Functions 构建与 WASM 冒烟、Workers 构建与 WASM 冒烟。
- 最近一次已验证功能/安全代码提交为 `1676b290b2576132fe81d909afd85d8ccfa565dd`，CI Run #46279695223 通过；后续 HEAD 若因本文件同步而更新，仍应实时查询。实现、resolver 隔离、动态版本断言、路由隐私静态断言分别见 `8a8096f9fdf82d39cc29ded2bf9909fca6f1c5e6`、`b9a98e6953d5c9c83262c72bccfb40f553aec3f6`、`0c7628ac3586e10a584c0bca9d6497c3cb999a5f`、`1676b290b2576132fe81d909afd85d8ccfa565dd`。当前部署 fork main 仍为 `544422919c05b9b05b89f8f690ad079dda6bd945`，连接只读，未同步 0.1.25。生产 Pages 最近已知实测为 0.1.24；本次执行环境无法独立确认 `p.hiu.us.kg` 的最新实际部署版本，因此 0.1.25 **尚未视为线上可用**。用户需等 Pages 自动部署完成/确认版本后再找按钮；不要去修改 Worker 路由或生产 DNS。

### 用户最新反馈
- 用户明确反馈：主页仍显示“正在连接片库…”，DEBUG、榜单等点击均无反应；用户已在隐私模式，不应再把缓存解释当成主要根因或反复建议 Ctrl+F5。
- 该现象应按前端入口脚本在初始化阶段中断处理，而不是先假定后端 API 或片库故障。

### 已证实的代码根因
- 复核提交 `d955b0fe9fc19291849cfaa574ce0e82d579741c` 的差异发现：0.1.22 精简功能时，删除 `loadFavorites()`、`saveFavorites()`、`setPlaybackActivity()` 的函数定义，却留下了仍在调用它们的代码。
- 当前修复前的 `public/assets/app.js` 仍包含 `favorites: loadFavorites()`，但不存在 `function loadFavorites()`。它在构造顶层 `state` 时立即调用，抛出 `ReferenceError: loadFavorites is not defined`；该错误发生在任何导航、搜索、刷新、DEBUG 事件绑定之前，也早于首次 `loadView("discover", false)`。这与用户描述的所有交互同时失灵完全吻合。当前没有生产浏览器控制台截图，因此这里的“已证实”是源码调用链证据，仍需部署后实测验收。
- 同一次精简还删除了 `setPlaybackActivity()`，而播放器仍调用它，播放状态上报/15 秒心跳也会出错。
- 此前发现的 `image-probe-button` 残余事件绑定也是 0.1.22 的真实错误，但后续已清理；0.1.23 只验证了静态 DOM 绑定目标和缓存版本，没覆盖顶层初始化依赖函数是否存在，因此旧 CI 漏掉了当前根因。

### 0.1.24 修复内容
- 恢复 `loadFavorites()`、`saveFavorites()` 和 `setPlaybackActivity()`；收藏仍只保存在当前浏览器，localStorage 异常仍被捕获；播放状态上报保留正在播放时每 15 秒的心跳。
- `scripts/check-static.mjs` 增加三个函数定义和对应调用点的回归断言，防止下一次删除 UI 时误删仍被业务使用的辅助函数。
- 版本统一为 `0.1.24`：`VERSION`、`package.json`、API 版本、前端 DEBUG、页脚、JS/CSS 查询参数及 HEIC 测试断言同步更新；`public/_headers` 的 immutable 策略不变。
- 根目录 `PROTOCOL.md` 加入一条强制检查：顶层 `state` 初始化调用的辅助函数必须有定义，不能只看 DOM ID。

### 当前代码与测试状态
- 0.1.24 代码修订提交链：恢复收藏 helper `7180652215ed4390c6fb9a58a6e9eaee3c9cd02a`、恢复播放心跳 helper `b17348b4fb9714281daea4d248866e82a0fd06af`、回归检查 `0907a592ab8cf527e5ffb44ead8b7c58dc559c80` 和 `c42f816c3583c54fed1dff1c45ea6177f7a406c0`；版本与缓存同步提交包含 `fe1706cbdd88a99e4c23abe94552ad7699ae7013`、`a98c2d59c8aafc7900aff18e22d0f8eee53a89c4`、`49ce67652500caa55f16ccdfb2be42133c876fcd`、`a687fe73a7e281c920d6b5fb11161ecc37702a1e`、`08a0d1800ee4f8b35be8ce78e73979f9dcc3fe4d` 和 `d0bb705597689765c9a91960a95d34bc843350a1`、`36c85ee281eb777c31ba6fa813d2c1e547581cdd`（最终补齐 HTML 中 JS/CSS 缓存参数与页脚版本） 。
- 维护仓库现已是 0.1.24 代码；完整 CI 状态待本次修订链全部完成后重新核实。不能引用此前 0.1.23 的绿色 CI 来代替本次回归验证。

### 最新生产 Pages 实测（用户提供 DEBUG 诊断包，2026-11-29 09:21:22Z）
- **Pages 已实际运行 0.1.24。** 诊断包 URL 为 `https://p.hiu.us.kg/`，`version=0.1.24`；Go/WASM runtime `initialized=true`、`exited=false`、`generation=1`，无 runtime error。
- 这份日志内已返回的 8 个 API 响应全部 HTTP 200：`/api/v1/discover` 6 次、`/api/v1/play/:episodeId` 1 次、`/api/v1/prefetch` 1 次。推荐数据返回 5–6 项；播放器取到 96.01 秒媒体，出现 3 次 `player.media.playing`，最终 `bufferedEnd=96.01` 且 `errorCode=0`。预读接口返回 200，6 集均 ready；边缘缓存统计 `stored=3`、`skipped=0`、`failed=0`、`scheduled=3`。因此此份实测支持 Pages 首页 API、CENC 播放与预读链路已恢复。
- 诊断包中的 `edge` 顶层数组虽然为空，但 `frontend` 数组包含 8 次 `edge.trace.received`，以及 `edge.upstream.response`、`edge.sdk.client.ready`、`edge.media.cenc.range`、`edge.media.edge-cache.ready` 等每次响应携带的 trace 事件；这不是 API 完全没有边缘日志。
- 22 条 `image.heic.raw-source.display-failed` 均有对应的 `image.heic.client-convert.started` 和 `image.heic.client-convert.success`，转换成功事件由转换后的 IMG `load` 触发；没有 `image.heic.client-convert.failed` 或 `image.heic.client-convert.display-failed`。因此不能把这 22 条直接判作封面最终显示失败：它们表示 Chrome 先无法显示上游原始 HEIC，随后本地 HEIC→JPEG 回退成功。当前 `handleGridImageError` 将这类预期的回退触发记录为 `error`，并且全局资源错误捕获再记 `image.resource.error`，日志级别偏吵但不代表转换失败；可另行考虑降为 `debug`/`info`，不应因此改动成功的转换链路。
- 本次用户证据证明的是 `p.hiu.us.kg` 的 Pages 环境。它**不能**证明 `w.hiu.us.kg` 的独立 Workers 生产部署已同步或正常；Worker 的版本/构建状态仍需单独检查。

### 最新 CI 红叉排查（新增，2026-11-29）
- 用户反馈 0.1.24 的 CI 显示红叉。复查 `scripts/test-image-client-fallback.mjs` 发现两个资源地址断言仍硬编码匹配 `0.1.23`，但主页资源 URL 已按发布版本升至 `0.1.24`；因此该测试会在版本检查处失败。这是本轮版本同步遗漏，不应归咎于生产或缓存。
- 先把断言字面量改成 0.1.24（提交 `9fc0cf388d9f7753d0f214cf0a8850f2f0770c7e`），随后进一步改成依据 `pkg.version` 动态检查 `/assets/app.js?v=` 与 `/assets/app.css?v=`，避免下次升版再次出现同类失败（提交 `13f792f0b4b2c6fbf4a7b53175b23810d557e05e`）。
- 当前连接未提供推送触发的 GitHub Actions workflow run 列表/Checks API 读取能力（`fetch_commit_workflow_runs` 仅覆盖 PR 触发运行，combined commit status 也不包含这类 Actions checks），因此最新提交的完整 CI 是否转绿仍是**未知**。不能把这次代码修正本身当作 CI 通过。应在 [GitHub Actions](https://github.com/xiaobei206/beixiaoguo-CF/actions) 检查最新 main 提交的全部 job。
### 部署边界与下一步第一动作
- 部署 fork `qmancf206/beixiaoguo-CF` 最新核验已前进到 `b648254adc2c472d9c4557b1d2761bacb7b7b896`（版本 0.1.24），包含恢复三项函数和版本同步；但 fork 中的 `scripts/test-image-client-fallback.mjs` 仍硬编码 `0.1.23` 资源断言，维护 main 后续的动态断言修复 `13f792f0b4b2c6fbf4a7b53175b23810d557e05e` 尚未同步。
- 当前连接对部署 fork 只有只读权限，不能替用户同步后续测试修正。fork 已包含 0.1.24 前端修复，但测试断言尚未与 main 同步。用户提供的日志已确认 Pages `p.hiu.us.kg` 运行 0.1.24 且实际推荐 API、播放、预读成功；Workers `w.hiu.us.kg` 的生产版本和运行状态仍未知。
- 第一动作：检查最终 0.1.24 维护仓库 commit 的全部必需 CI。通过后由有写权限的账号把维护 main 快进同步到部署 fork，等待 Cloudflare Worker Build 与 Pages 完成；再检查生产 `GET /api/v1/health` 返回 `version=0.1.24`，最后在真实页面确认首次数据加载、导航/搜索/排行榜/刷新/DEBUG 与播放状态均正常。

---

### 历史记录：0.1.19 上游图片探测 DEBUG 专版（2026-11-28)

- **生产真实证据：** 0.1.18 的封面 GET 返回 503 `IMAGE_TRANSFORM_UNAVAILABLE`，`X-BXG-Transform-Error-Code: 9516`，`X-BXG-Image-Cache: MISS`，`X-BXG-Image-Transform: unavailable`；trace `d8b61985-9bb0-4869-aed5-df8e2cac841b` 显示 Cloudflare 转换 HTTP 422，并明确为 HEIC 解码失败。
- **新版本代码：** 维护仓库提交 `31bf7de998402c1bede170e8aff0f55e8274b468`，版本 0.1.19；CI Run [#46127619086](https://github.com/xiaobei206/beixiaoguo-CF/actions/runs/46127619086) 已通过（Linux build-and-smoke、Windows npm test 均成功）。部署 fork 仍为 0.1.18 的 `cc94107d0cd0fcd4805234804775f6e3859ff665`；0.1.19 尚未部署。
- **诊断设计：** 主页增加“上游探测”按钮和独立弹窗，失败的原始 HEIC/HEIF URL 只暂存在页面内存中；后端用不带 `cf.image` 的普通 Worker GET 对同一 URL 测 7 组 Accept（WebP、AVIF、HEIC、JPEG/PNG、浏览器常见、全格式优先序、不显式设置），另测 .webp/.avif/.jpeg 路径变体和历史 `x-tos-process`/`x-oss-process` 参数。正常封面链路不变。
- **安全和判读：** 只允许 HTTPS `*.fqnovelpic.com`，手动跟随最多 2 次且重定向仍须在此域；最多 3 路并发、每项 5 秒、每会话 30 秒限一次；成功图片只读响应头后取消 body，错误文本限 512 字节；结果不会回显完整 URL、签名或 expiry。修改过 URL 的变体可能因签名校验返回 403，不能当作该格式不受支持。
- **接下来：** 等 CI Run #181 完成。通过后才同步部署 fork；验证生产健康接口为 0.1.19，点击“上游探测”并把结果报告带回。先以真实结果判断是否可直出 WebP/AVIF/JPEG，再决定后续是否改正式图片请求。当前不能说封面已经恢复。

## 历史排障交接：0.1.19 上游探测部署前状态

> **当前主线：0.1.19 上游图片探测诊断版已提交维护仓库且 CI 已通过，但尚未同步部署。** 用户最新真实生产 GET 确认应用运行 0.1.18，图片代理返回 503 `IMAGE_TRANSFORM_UNAVAILABLE`；诊断头 `X-BXG-Transform-Error-Code: 9516`，边缘 trace `d8b61985-9bb0-4869-aed5-df8e2cac841b` 的事件说明 Cloudflare 图片转换 HTTP 422，错误正文明确为 HEIC 解码失败。此问题未解决；0.1.19 不改正式图片代理，只添加独立探测工具。

> **Cloudflare 来源白名单结论保持不变：** Images source allowlist 针对 `/cdn-cgi/image/` URL 转换，不适用于 Worker `fetch()` 子请求上的 `cf.image`。不要为了这个故障新增来源白名单或开放 Any origin。VeImageX 格式自适应优先级为 HEIC > AVIF > WebP；官方文档也存在模板输出格式、旧式 `x-tos-process` / `x-oss-process` 图片处理参数。它们是待探测线索，并不证明当前签名模板支持改写。

### 1. 已证实的故障现象

- 生产地址：`https://w.hiu.us.kg/`；用户本次提供的 DEBUG 显示页面/应用版本 `0.1.18`，因此生产路由实际返回了 0.1.18。
- 用户最新失败 GET：HTTP 503；`X-BXG-Error-Code: IMAGE_TRANSFORM_UNAVAILABLE`；`X-BXG-Image-Cache: MISS`；`X-BXG-Image-Transform: unavailable`；`X-BXG-Transform-Error-Code: 9516`。trace 为 `d8b61985-9bb0-4869-aed5-df8e2cac841b`。
- `X-BXG-Debug` 事件顺序：`image.cache.miss`（format=`webp`）→ `image.transform.unavailable`（上游转换 HTTP 422、`text/plain`、错误码 `9516`）。错误文本明确为 `Error while decoding the HEIC file`，不是 9422 额度耗尽。
- 原始图片在 `p3-reading-sign.fqnovelpic.com`，路径使用 `~tplv-...:400:0.heic` 模板模式，签名/过期参数必须保密。只在浏览器内存中临时留存用于主动探测，不得写入日志、源码、交接文档或提交内容。
- 0.1.18 的源站 Accept 尝试未解决问题。下一步不再改正式代理；先运行 0.1.19 探针，比较同一 URL 的不同 Accept 返回格式，再把修改路径后缀和历史查询参数变体作为独立实验。改写后的 403/签名错误不能视为格式不支持。

### 2. 仓库与代码状态

- 维护仓库：`xiaobei206/beixiaoguo-CF`，`main` 代码提交 `31bf7de998402c1bede170e8aff0f55e8274b468`，版本 `0.1.19`；CI Run [#46127619086](https://github.com/xiaobei206/beixiaoguo-CF/actions/runs/46127619086) 已通过，包含 Linux build-and-smoke 与 Windows npm test。可以准备快进同步部署 fork，但生产验收必须等 Worker Build 完成。
- 部署 fork：`qmancf206/beixiaoguo-CF` 的 `main` 仍为 `cc94107d0cd0fcd4805234804775f6e3859ff665`，仅包含 0.1.18；Cloudflare 对该旧 SHA 的检查套件 [#124755836973](https://api.github.com/repos/qmancf206/beixiaoguo-CF/check-suites/124755836973) 曾报告成功，不能当成 0.1.19 已部署。
- 本次提交新增 `functions/image-probe.js`、`scripts/test-image-probe.mjs`、`POST /api/v1/debug/image-probe`、主页“上游探测”按钮和独立弹窗。正常的 `proxyCoverImage()` 正式图片请求流程没有改变。
- 探针限制：只接受 HTTPS `*.fqnovelpic.com`、无端口/凭据且 HEIC/HEIF 后缀的 URL；12 组 GET、最多 3 路并发、单项 5 秒、最多跟随 2 次同图片域重定向；每会话 30 秒一次；只读取响应头/Content-Length 和最多 512 字节错误文本；报告不含完整 URL、签名、过期值。改写路径/查询参数的实验可能被签名校验拒绝。
- 仓库连接没有部署 fork 的写权限。CI 通过之后由有权限的账号在部署 fork 执行 Sync fork → Update branch，再确认 Worker Build 成功及生产 `GET /api/v1/health` 返回 `0.1.19`；最后在生产主页运行探测、复制报告。未经这些步骤不得宣布已部署/已修复。

### 3. 用户 Windows VPS 环境（已实测）

- OS：Windows 10 IoT Enterprise LTSC，版本 10.0.19044，64-bit。
- CPU：4 个逻辑处理器，AMD EPYC-Rome Processor。
- RAM：8 GiB；当时可用约 4.44 GiB。
- 磁盘：C: 总 49.4 GiB / 剩余 9.2 GiB；D: 总 10.6 GiB / 剩余 9.7 GiB。
- 至 `github.com`、`api.github.com`、`nodejs.org`、`registry.npmjs.org`、`api.cloudflare.com` 的 DNS 和 TCP 443 检查均成功。
- 用户为了不污染 C 盘，把工具与项目放到 D 盘：
  - Node.js：`D:\tools\node\node-v22.23.5-win-x64`，版本 `v22.23.5`。
  - Go：`D:\tools\go\go`，版本 `go1.27.4 windows/amd64`。
  - 便携版 MinGit：`D:\tools\git`，版本 `2.56.1.windows.1`。
  - 项目克隆位置：`D:\beixiaoguo-CF`，远程为 `https://github.com/qmancf206/beixiaoguo-CF.git`，分支 main。
  - npm 版本 `10.9.9`；`npm.cmd install --no-audit --no-fund` 已完成，输出 `added 79 packages in 1m`，只有 `node-domexception` deprecated 警告。
  - 因 MinGit 缺少 `less`，普通 `git log` 会报 pager 错误；使用 `git --no-pager log ...` 或设置 `$env:GIT_PAGER='cat'`。
  - 环境变量曾在当前 PowerShell 会话中设置，包含 D 盘 TEMP/npm/Go cache 路径；新开终端时须重新设置。
- 用户已提供 Windows VPS 首次 `npm.cmd test` 失败日志。已定位并修复：Windows 文件权限测试错误地断言 POSIX `0600`；生成文件比较没有归一化 CRLF/LF；POSIX Shell 假播放器测试不能在 Windows 执行；`scripts/patch-openhongguo.mjs` 对 SDK 文件的精确字符串匹配未处理 CRLF。
- 修复已在用户自有 `xiaobei206/openhongguo` 的 main（SDK commit `dc453a4691f2d7e29b4c07c3385fab0bf00016e1`）与维护仓库 `xiaobei206/beixiaoguo-CF` 的 main（`6f9bfeed24aad316a4d78363d30b779685da3d46`）。Windows 上只跳过依赖 POSIX Shell 的模拟子进程测试；同一测试仍在 Linux CI 完整执行。其余 Go 单测、CENC 测试、WASM 构建和项目 smoke tests 均保留。
- GitHub Actions Run #162（`https://github.com/xiaobei206/beixiaoguo-CF/actions/runs/46043726448`）已成功：`windows-latest` 的 `npm test` 通过；Ubuntu 的 `npm test`、Pages Functions 构建与 WASM smoke test、Workers 构建与 WASM smoke test 全部通过。
- GitHub Actions 的 Windows／Linux CI #162 已通过；用户的 Windows VPS 在历史版本 67be601 时曾完整执行 `npm.cmd test` 并通过。随后生产 `BXG_MEDIA_SECRET` 已由 Wrangler 配置，真实受保护视频已开始播放；0.1.16、0.1.17 与 0.1.18 的 CI 均有成功记录。**本段中的 67be601 是历史测试基线，不是当前部署 fork SHA；当前代码基线为 cc94107。**

### 4. Windows VPS 图片修复验证（需要在本机重跑时）

在 PowerShell 中进入 VPS 的本地工作副本。先确认没有未提交改动，再从维护仓库 `main` 快进更新本地目录。此操作**只更新 VPS 本地工作副本，不会推送或同步 `qmancf206` 部署 fork**：

```powershell
Set-Location D:\beixiaoguo-CF
if (git status --porcelain) { throw '工作区有未提交改动；先保存，不要覆盖' }
git fetch https://github.com/xiaobei206/beixiaoguo-CF.git main
if ($LASTEXITCODE -ne 0) { throw 'fetch 维护仓库 main 失败' }
git merge --ff-only FETCH_HEAD
if ($LASTEXITCODE -ne 0) { throw '本地快进失败；停止，不要强制合并或推送部署 fork' }

$env:Path='D:\tools\node\node-v22.23.5-win-x64;D:\tools\go\go\bin;D:\tools\git\cmd;D:\tools\git\ucrt64\bin;D:\tools\git\usr\bin;'+$env:Path
$env:TEMP='D:\bxg-temp'
$env:TMP='D:\bxg-temp'
$env:npm_config_cache='D:\npm-cache'
$env:GOCACHE='D:\go-cache\build'
$env:GOMODCACHE='D:\go-cache\pkg\mod'
$env:GOMAXPROCS='2'
$env:GOFLAGS='-p=1'
$env:GIT_PAGER='cat'
npm.cmd test
```

维护仓库 main 的 Windows 与 Linux CI 均已通过。VPS 本地快进到维护仓库 main 后，重新执行一次 `npm.cmd test`，确认用户机器也通过。不要升级 npm（10.9.9 足够）、重装 Node/Go/Git、重新克隆或把整份长日志复制出来；若失败，只需提供最后一个真实错误及其前后约 30 行。

### 5. 历史待办：该项已由 0.1.19 上游探测报告更新

用户已提供最新 0.1.18 生产失败 GET；错误码 9516 与 HEIC 解码失败已经确认。0.1.19 是独立诊断工具版，CI 已通过但仍未同步部署，不能把 Mock 测试结果当成实际源站验证。

运行步骤：

1. 维护仓库 CI Run [#46127619086](https://github.com/xiaobei206/beixiaoguo-CF/actions/runs/46127619086) 已通过；接下来由有权限账号同步部署 fork，不能因 CI 通过而直接宣称生产已升级。
2. 将维护仓库的 0.1.19 快进同步到 `qmancf206/beixiaoguo-CF`；由 Cloudflare Worker Build 部署后访问 `GET /api/v1/health`，确认 `version=0.1.19`。
3. 打开主页“上游探测”。通常会自动带入本次失败的 HEIC 源 URL；如果为空，在页面上粘贴浏览器内的原始 URL。点击“开始 12 组 GET 探测”，复制探测报告即可，不要另行复制完整签名 URL。
4. 重点看未修改 URL 的 `accept-webp`、`accept-avif` 和 `accept-unset`：
   - 若 `accept-webp` 返回 `200 image/webp`，可证实普通 Worker fetch 能从源站直接获取 WebP，后续可评估绕开 `cf.image` 的正常路径改造。
   - 若只有 `image/avif` 成功，记录模板/Accept 对应结果，再决定客户端与正式返回格式。
   - 若所有 Accept-only 仍返回 HEIC，则查看模板/后缀与旧式参数试验；任何已改 URL 的 403/签名错误不能得出格式不支持结论。
   - 若原 URL 的 Accept-only 全部 403，先判断签名是否过期；那一轮无法判断格式协商行为。
5. 只有取得真实报告之后，才做正式封面链路的下一步修改；保持 Safari 17+ 原生 HEIC 兼容路径，所有非原生 HEIC 浏览器必须得到可显示格式。更新代码或测试后在同一轮再次同步本交接与开发日志。



### 6. 操作安全

- 不要把 Cloudflare API Token 或 `BXG_MEDIA_SECRET` 放入 Git、截图、DEBUG JSON 或聊天。
- 不要让用户继续重建/Rotate Secret 多次；先通过 Wrangler 对指定 Worker 做一次明确的配置部署，再验收。
- Oracle 免费 AMD 主机：Ubuntu 20.04 x86_64、2 vCPU、约 1 GiB RAM、2 GiB Swap、根盘约剩 29 GiB，网络检查通过；未安装或修改。用户后来选用 Windows VPS，本次后续应继续在 Windows 上，不必再指导 Oracle 安装。


| 文件 | 用途 |
|---|---|
| [AGENTS.md](AGENTS.md) | 后续 GPT／开发者必须遵守的开发、验证与交接规矩 |
| [PROTOCOL.md](PROTOCOL.md) | 后续对话 GPT 的逐轮操作协议与防回归清单 |
| [README.md](README.md) | 项目目标、功能状态与 Pages 部署 |
| [docs/architecture.md](docs/architecture.md) | Functions、匿名 SDK、API 映射与限制 |
| [DEVELOPMENT-LOG-CN.md](DEVELOPMENT-LOG-CN.md) | 单一累计开发日志 |
| [VERSION](VERSION) | 当前版本 |

## 当前版本

**0.1.23 — 2026-11-29**

- 修复主页启动中断回归风险；静态检查拒绝主页启动阶段直接绑定不存在的静态 DOM ID，并检查首次发现页加载调用仍保留。
- HTML 改用 `v=0.1.23` 的 JS/CSS 资源地址；不再引用旧的 0.1.22 缓存 URL。
- 保留 0.1.22 主页精简结果；DEBUG、搜索、榜单、详情、播放与收藏逻辑不应受影响。
- CI 与生产验收分别记录；自动测试通过不能替代生产资源版本及真实浏览器回归验收。

## Pages 部署参数

- Build command：npm run build
- Build output directory：public
- GitHub 仓库：xiaobei206/beixiaoguo-CF
- Production branch：main
- Workers 使用独立的 `worker.js` 与 `wrangler.worker.jsonc`；Pages 使用 Pages Functions 与 `wrangler.jsonc`。两种目标配置不要混用。


## 0.1.7：受保护分集边缘媒体处理

- 复用 N1 的 MP4 CENC 布局解析器，并在 CI 原生测试后构建独立 Go/WASM 模块。
- 受保护播放地址变为同源加密会话 URL；服务端内容密钥不出现在前端 JSON 或明文 URL 中。
- 新增 /api/v1/media/:token，支持单个 Range、Content-Range 校验、按需流式解密和短时会话过期。
- 生产 Worker 需设置 Secret BXG_MEDIA_SECRET（至少 32 个字符）。
- CI 覆盖解析器测试、媒体令牌保护、Range 处理和 Workers/WASM 初始化；真实上游分集端到端播放仍需验证。


## 0.1.8：修正前后端版本提示

- 修复播放器遗留的旧硬编码提示；后端若返回受保护标记却没有同源媒体地址，会明确提示更新 Cloudflare 部署，而不会谎称边缘解密尚未开发。
- 统一 HTML 资源缓存、API 诊断、`VERSION` 和 `package.json` 版本号。
- 静态检查新增回归规则，避免旧提示再次进入发布构建。


## 0.1.9：Secret 配置诊断

- `MEDIA_SECRET_REQUIRED` 错误按 Pages Functions／Workers 运行时显示对应控制台路径，避免 Pages 环境仍被提示去找“Worker Secrets”。
- 补齐 Pages `wrangler pages secret put` 与 Workers `wrangler secret put` 两条命令。
- Pages Production／Preview 和独立 Worker 的 Secret 分别配置；代码不会自动同步账号中的 Secret。


## 0.1.10：媒体停播诊断

- 将加密媒体会话里的诊断会话 ID 随令牌保存，解封后把原生 `<video>` 的媒体代理请求日志并回发起播放的 DEBUG 会话。
- 对流式输出中途失败／上游短读新增服务端诊断事件；浏览器侧记录 metadata、playing、waiting、stalled、pause 和 media error 状态。
- `APP_VERSION` 与实际版本统一，避免诊断包错误显示 0.1.6。
- 仍需部署后重新播放一次取得实际 Range／解密失败原因；本次不宣称已经验证真实上游播放恢复。


## 新对话无缝接手指令（2026-11-28；0.1.22）

新 GPT 接手时，先读 `AGENTS.md`、本文件顶部“当前维护状态”和 `DEVELOPMENT-LOG-CN.md` 最新记录，再重新核实维护仓库与部署 fork SHA。

- 当前功能代码提交：`ac8c99a8019f55a5490a336d289e2f8b1694bc9e`；最终全平台 CI [#46150983842](https://github.com/xiaobei206/beixiaoguo-CF/actions/runs/46150983842) 已全部通过。
- 当前版本 0.1.22。主页没有播放线路、上游探测或部署教程入口；不要恢复这些已撤下功能，除非用户明确提出新的、可验证的需求。
- DEBUG 必须保留：iPhone 13 / iOS 16.1 Safari 的 HEIC 本地解码真实验收尚未完成。失败时先使用现有阶段日志定位，不要重新增加旧上游探测器。
- 部署 fork `qmancf206/beixiaoguo-CF` 最近核实为 `98014d46d23ca6560b6f241548c00484c3466371`，不含 0.1.22；Worker Build 与生产实际版本未知。当前连接对部署 fork 只读，不要声称已同步或部署。
- 部署后先检查生产 `GET /api/v1/health` 是否返回 `0.1.22`，然后在 iPhone 13 / iOS 16.1 Safari、Chromium 和 Safari 17+ 验收 HEIC/普通图片及真实播放。
