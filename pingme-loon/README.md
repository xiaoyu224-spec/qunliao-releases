# PingMe 自动签到（Loon 版）

PingMe 每日签到 + 5 次视频奖励，Loon 插件。

原版 QX 脚本：[ZenmoFeiShi/Qx pingme.js](https://github.com/ZenmoFeiShi/Qx/blob/main/pingme.js)（v1.0.1）
本仓为 Loon 移植：`$prefs` → `$persistentStore`，`$task.fetch` → `$httpClient.get`，`$notify` → `$notification.post`，其余逻辑与原版一致。

## 导入

在 Loon 插件页添加插件，粘贴链接：

```
https://raw.githubusercontent.com/xiaoyu224-spec/qunliao-releases/main/pingme-loon/PingMe.plugin
```

## 使用

1. 启用插件，确认 Loon 的 VPN、MitM 开着，证书已信任；
2. 打开 PingMe 进「我的」页，等余额加载，弹「CK 已获取」即抓参成功（QX 里抓的参数带不过来，必须在 Loon 里重新抓一次）；
3. 手动运行一次「PingMe自动签到」验证，之后每天 08:25 自动签到 + 视频奖励。
