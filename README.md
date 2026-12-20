# PingMe 自动助手（Egern 兼容修正版）

把 [PingMe 自动助手](https://son.zhiaon.top/m/pingme-auto.sgmodule)（作者 6otho，v1.0.2）修到能在 Egern 里正常导入和运行。

## 修了什么

Egern 支持直接导入 Surge 模块，但它把模块里的脚本按**普通脚本**执行。原版 `pingme-getcookie.js` 在顶层 `try` 块里有一处 `return`，普通脚本不允许，于是报：

```
SyntaxError: Return statements are only valid inside functions
```

本仓库的修正：

- 把 `pingme-getcookie.js` 整体包进函数作用域，顶层 `return` 变为合法；
- 增加 `$done` 只回调一次的守卫，避免 `finally` 与提前返回重复回调；
- 补上 `capture=false` 时真正的提前返回（原版只调 `$done` 但会继续执行）；
- 存储与通知改为直接检测 `$persistentStore` / `$notification`，不再依赖 `$httpClient` 是否存在；
- 签到、解锁、清空三个脚本逻辑未改动。

## 在 Egern 里导入

Egern → 工具 → 模块 → `+` → 粘贴模块地址：

```
https://cdn.jsdelivr.net/gh/LAOFIII/egern-modules@main/pingme/pingme-auto.sgmodule
```

备用地址（raw GitHub，缓存刷新可能稍慢）：

```
https://raw.githubusercontent.com/LAOFIII/egern-modules/main/pingme/pingme-auto.sgmodule
```

使用前确认：

- 已生成、安装并信任 Egern 的根证书；
- 已开启 MITM（模块会自动追加 `api.pingmeapp.net`）；
- `policy` 参数默认 `DIRECT`（实测 `api.pingmeapp.net` 可直连）；如需走代理，改成你配置里实际存在的策略组名（如 `🚀 手动选择`、`♻️ 自动选择`）。

## 触发签到 / 视频奖励

签到和视频奖励都在同一个 `pingme-task.js` 里，不需要单独“看视频”：

- **自动**：`cron_time`（默认 `50 */2 * * *`，每两小时第 50 分）运行任务脚本，每个账号签到一次并最多领取 5 次视频奖励；`settle_time`（默认 23:50）推送当日汇总。
- **手动**：模块里的 `PingMe手动签到`（generic）可以在 Egern 的脚本列表里直接运行；也可以临时把 `cron_time` 改成 `*/5 * * * *`，等下一轮跑完再改回。
- **单账号测试**：把 `task_arg` 设为 `23:50,你的邮箱`，运行后只跑该账号，并且必定推送结果通知。
- **强制汇总**：把 `task_arg` 设为 `23:50,结算`。

## 参数

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `cron_time` | `50 */2 * * *` | 定时签到，五段 cron |
| `settle_time` | `50 23 * * *` | 夜间兜底汇总时间 |
| `task_arg` | `23:50` | 结算时间 / 指定邮箱 / `删除:邮箱` / `结算` |
| `capture` | `true` | 是否抓取并保存账号凭据 |
| `policy` | `DIRECT` | `api.pingmeapp.net` 使用的策略；可改成实际存在的代理组 |

参数含义与示例沿用原模块的说明。

## 文件

| 文件 | 说明 |
| --- | --- |
| `pingme-auto.sgmodule` | 模块本体（脚本地址已指向本仓库） |
| `pingme-getcookie.js` | 抓取账号凭据（Egern 兼容修正） |
| `pingme-unlock.js` | 拦截退出登录 / 登录时伪装设备号 |
| `pingme-task.js` | 定时签到与视频奖励 |
| `pingme-clean.js` | 清空本地账号缓存 |

## 说明

- 凭据只保存在本机 Egern 存储中，仓库不包含任何账号数据。
- 脚本中的 `SECRET` 来自原模块，用于计算 `api.pingmeapp.net` 的请求签名。
- 上游更新后如需同步，可对比 [zhiaon/Modules](https://github.com/zhiaon/Modules/tree/main/surge_scripts) 的 `pingme-*.js`。

---

# blockAds（去 B 站版）

来源：[fmz200/wool_scripts](https://github.com/fmz200/wool_scripts) 的 `Surge/module/blockAds.module`（2026-12-18 版）。只删除了 B 站相关内容，其余应用的规则原样保留。

删除内容：

- `[Rule]`、`[Header Rewrite]`、`[Body Rewrite]`、`[Map Local]`、`[Script]` 中全部“哔哩哔哩”和“哔哩哔哩漫画”条目（含 protobuf 请求/响应脚本）；
- `[MITM]` 中的 7 个主机名：`grpc.biliapi.net`、`app.bilibili.com`、`api.bilibili.com`、`api.live.bilibili.com`、`line3-h5-mobile-api.biligame.com`、`manga.bilibili.com`、`i*.hdslb.com`。

导入地址：

```
https://raw.githubusercontent.com/LAOFIII/egern-modules/main/blockAds/blockAds.module
```

上游更新后需要重新拉取并再次删除 B 站部分。
