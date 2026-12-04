# APTV 国内电视订阅

由 Hermes 每日早晚（`06:00` / `18:00`）自动维护的个人 APTV 播放列表，覆盖 CCTV-1 至 CCTV-17、CCTV-5+ 与 20 个主要省级卫视（共 38 个频道）。

## 订阅地址

- **IPv6 主源（移动 `2409:8087` 优先，推荐具备 IPv6 的播放端放最前）**：
  `https://raw.githubusercontent.com/Max4ev1r/iptv-subscription/main/tv-ipv6.m3u`
- **IPv6 异节点备源**：
  `https://raw.githubusercontent.com/Max4ev1r/iptv-subscription/main/tv-ipv6-backup.m3u`
- **IPv4 快速源（国内直连实测快启）**：
  `https://raw.githubusercontent.com/Max4ev1r/iptv-subscription/main/tv-fast.m3u`
- **IPv4 主源（国内直连优先，全量 38 台）**：
  `https://raw.githubusercontent.com/Max4ev1r/iptv-subscription/main/tv.m3u`
- **IPv4 备用一**：
  `https://raw.githubusercontent.com/Max4ev1r/iptv-subscription/main/tv-backup-1.m3u`
- **IPv4 备用二**：
  `https://raw.githubusercontent.com/Max4ev1r/iptv-subscription/main/tv-backup-2.m3u`
- **EPG 节目单**：
  `https://raw.githubusercontent.com/Max4ev1r/iptv-subscription/main/epg.xml.gz`
- **状态报告**：`status.json`

## 推荐 APTV 聚合顺序

1. 具备 IPv6 的家庭宽带（尤其是中国移动）：按「`tv-ipv6` → `tv-ipv6-backup` → `tv-fast` → `tv` → `tv-backup-1` → `tv-backup-2`」创建聚合配置。
2. 仅 IPv4 环境：按「`tv-fast` → `tv` → `tv-backup-1` → `tv-backup-2`」创建聚合配置。

所有列表共享统一的频道名、`tvg-id` 与 EPG，APTV 会自动合并同名频道并在单路波动时无缝切换。

播放地址来自第三方公开候选库，本仓库不存储或转播视频。可用性、授权状态和地域限制由各上游负责。
