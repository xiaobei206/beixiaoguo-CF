# 通用局域网接力协议 v1（Cloudflare 字段契约）

此仓库的公共 Cloudflare Pages Functions / Workers 复用协议 v1 的字段约定，以便浏览器后续通过同一局域网的 N1 或本地助手完成真实接力。公共边缘函数自身不具备访问用户家庭 LAN 的 mDNS/TCP 网络路径。

## 设备列表能力声明

`GET /api/v1/tv/devices` 在 Cloudflare 上返回空列表，并明确能力边界：

```json
{
  "protocol": 1,
  "type": "device_list",
  "devices": [],
  "capabilities": {
    "deviceInfo": "device_info/device_info_ack",
    "playbackAck": "play_ack",
    "localNetworkDiscovery": false,
    "directTcp": false,
    "localBridgeRequired": true
  },
  "message": "公共 Cloudflare 边缘函数无法访问你的家庭局域网 mDNS/TCP。"
}
```

## 播放负载（浏览器至本地助手）

当用户浏览器通过 N1 / 本地助手进行接力时，采用与 Android / iOS / TV 相同的字段名，Web 的 HTTP API 使用 snake_case 映射：

```json
{
  "protocol": 1,
  "device_id": "target-stable-device-id",
  "series_id": "series-key",
  "series_title": "短剧名",
  "episode": 5,
  "position_ms": 83000,
  "sender_name": "iPhone 浏览器",
  "sender_device_id": "stable-browser-install-id",
  "sender_device_type": "phone",
  "sender_platform": "ios"
}
```

N1 负责将请求转成 TCP JSON-lines `play`，并校验目标 ID / `transferId`。对端返回 `play_ack` 后，如果包含 `state`，只有 `playing` 可作为成功；重复、失败、取消或超时不算成功。设备查询必须使用独立、无副作用的 `device_info/device_info_ack`。

## 安全与部署边界

- 协议 v1，TCP JSON line 最大 8KiB；集数 1–100000；播放位置 0 到七天（毫秒）。
- 只传剧集标识、剧名、集数、进度与设备元数据，不传视频直链或解密密钥。
- 本仓库的 CF Functions 只声明/返回云端能力；实际 LAN 发现、TCP 和播放回执须由同 LAN 的 N1/本地助手完成。当前不宣称 CF 页面本身已实现直连投屏。
