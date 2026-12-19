# 通用局域网接力协议 v1：Cloudflare 网页直连电视

CF 网页只交接剧集标识、剧名、集数、播放进度和设备身份，电视自行解析、获取播放源并播放。任何接力路径均不传媒体 URL、签名地址、解密密钥或视频流，也不强制经 N1 中转。

## 浏览器到电视的直接控制通道

浏览器不能使用原始 TCP Socket 或自动浏览 mDNS；因此网页提供手动电视地址输入，通过电视局域网 HTTP 接收器传输控制信息：

- 电视需要运行支持浏览器直连的 hongguoTV / hongguoTV-next，并在前台打开「设备接力」页面。页面显示局域网 IPv4 地址、HTTP 端口 `38764` 和设备编号。
- 用户点击「检查电视」后，浏览器在新窗口内向 `http://电视IP:38764/api/v1/tv/device-info?transferId=...` 发起无副作用查询。电视以 HTML `postMessage` 回送 `device_info_ack`，不触发播放。
- 浏览器随后以 `application/x-www-form-urlencoded` 直接 POST 到 `http://电视IP:38764/api/v1/tv/handoff`，包括 `protocol=1`、`type=play`、`transferId`、`targetDeviceId`、`seriesId`、`seriesTitle`、`episode`、`positionMs`、发送方身份和电视页面显示的 `pairingCode`。
- 电视校验目标设备 ID、接力码、重复 transferId、集数 1–100000、进度 0–7 天和请求大小不超过 8 KiB，然后调用电视本地播放器。页面通过 `window.opener.postMessage` 返回回执；网页仅在 transferId/设备 ID 匹配且 `accepted=true`、`state=playing` 时提示成功。
- 浏览器可能阻止弹窗或本地网络访问；这类情况必须明确报错，不能伪报成功。网页不自动扫描 mDNS，用户需填写电视显示的地址和编号。

## Cloudflare API 边界

`GET /api/v1/tv/devices` 只声明功能能力，不谎称 Cloudflare 边缘环境能扫描家庭 LAN。`POST /api/v1/tv/handoff` 返回 `DIRECT_TV_CONNECTION_REQUIRED`，用于防止误将 CF 当作控制/媒体中转。真正的网页接力请求是浏览器向电视本地 HTTP 端口直发，**不需要 N1**。

## 原生客户端协议

iOS、Android 和 N1 Go 服务继续使用 TCP JSON-lines，使用同一协议 v1 的 `device_info/device_info_ack`、`play/play_ack` 字段约定、8 KiB 上限、1–100000 集和七天进度上限。网页传输仅是该控制字段的 HTTP 表单适配，不经过视频流。
