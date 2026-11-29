# 影视仓 / TVBox 自建配置

不依赖任何本机服务器的可直连配置。里面所有源地址都是公网托管的，填进电视就能用。

## 电视上填这一行

```
https://fastly.jsdelivr.net/gh/zhyfly214-web/tvbox-config@main/tvbox.json
```

影视仓 -> 设置 -> 配置地址 -> 粘贴 -> 确定。

## 备用线路（内容完全一致，md5 校验过）

```
https://jsd.onmicrosoft.cn/gh/zhyfly214-web/tvbox-config@main/tvbox.json
```

```
https://ghproxy.net/https://raw.githubusercontent.com/zhyfly214-web/tvbox-config/main/tvbox.json
```

三条线路实测耗时分别约 0.4s / 2.9s / 3.2s。

## 仓库文件

| 文件 | 用途 |
|---|---|
| tvbox.json | 主配置：7 个点播采集站 + 5 个直播源，不依赖 jar、不依赖外部解析接口 |
| tvbox-pro.json | 增强版：额外带 spider jar 与 4 个解析器 |
| storehouse.json | 多仓订阅：一次订阅 6 个多仓 |

## 源是怎么筛出来的

2026-11-28 在国内网络环境逐条实测：每个点播接口真请求拉列表 + 拉详情 + 试连播放地址；每个直播源等距抽样 15 个频道真实请求播放地址算可播率。网上流传的「2026 最新源」清单实测大部分已失效（饭太硬、肥猫、盒子迷、骚零、七星精选等），这里留下的都是实测当天可用的。

## 已知限制

- 点播源里只有**虎牙采集**和**淘片资源**直接返回 m3u8 播放地址；其余几个返回网页播放页地址，依赖影视仓自带的嗅探/解析。
- 公共解析接口（虾米 / PM / m3u8.tv / 8090 / 看看）实测已失效或需要 JS 渲染，因此主配置里没有收录。
- 直播源会衰减。2026-11-29 复测：国产直播 100%、新闻频道与央视 M3U 约 87%、全球直播约 50%。国内 IPTV 源本身存在频道级抖动，单个台点不开是常态。

## 更新配置

jsDelivr 对 main 分支有 CDN 缓存，改完可能不会立刻生效。两个办法：

1. 地址后面加时间戳强制刷新：`.../tvbox.json?v=20261129`
2. 用 commit SHA 固定版本：`https://fastly.jsdelivr.net/gh/zhyfly214-web/tvbox-config@<commit-sha>/tvbox.json`

## 注意

配置文件开头带一段 `/* ... */` 注释。TVBox/影视仓的解析器支持 JSONC 注释，能正常读取；这样写是为了让文件在各种 JSON 工具链里也能被识别为合法 JSONC。
