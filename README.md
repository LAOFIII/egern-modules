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

### 2026-12-25 更新：移除高德 `[URL Rewrite]`

原合集的 `[URL Rewrite]` 有两条高德规则（`m5.amap.com/ws/valueadded/ - reject` 和 `amap-aos-info-nogw.amap.com/ws/aos/alimama/splash_screen_rt - reject`），会和 AmapPure 模块对同一 URL 的 Map Local 抢请求，导致高德开屏广告仍可能出现。已删除这两条 URL Rewrite 及对应注释；高德的 `[Rule]` 广告域名拦截和 `[Map Local]` 保留。高德去广告由 AmapPure 负责。

### 2026-12-25 审计修复

- 修正肯德基 `[URL Rewrite]` 的非法正则：`res\.kfc\.com.\cn` 改为 `res\.kfc\.com\.cn`。
- 补上脚本引用但 `[MITM]` 缺失的两个主机名：`data-collector.soulapp.cn`（Soul 信息收集替换请求）和 `page-info.zhihu.com`（知乎首页推广脚本的接口之一），并同步注释里的主机名列表。
- 补全 `#!arguments` 的默认值：原模块只声明了 `12306_enable`，但脚本里引用了贴吧、Spotify、网易云音乐、YouTube 的参数占位符。默认值取自同仓库 Loon 插件的 `[Argument]`。
- 修正网易云音乐两处参数格式：`/link/home/framework/tab` 与首页推荐脚本需要带 `MY`/`DT`/`FX`、`PRGG`/`PRRK` 等键的 JSON 对象，原模块分别写成了数组和未替换的单花括号占位符。现已改为对象并接入上面的参数默认值。

其余未改动的统计：`[Rule]` 2994 条；`[URL Rewrite]` 517 条；`[Body Rewrite]` 88 条（其中 64 条 jq 全部可编译）；`[Map Local]` 808 条（JSON 返回值全部可解析）；`[Script]` 230 条引用 84 个唯一脚本，实测 URL 全部 HTTP 200 且 JS 语法检查全部通过；`[MITM]` 966 个唯一主机名。

---

# 哔哩哔哩增强（Sparkle 兼容旧版）

来源：[kokoryh/Sparkle](https://github.com/kokoryh/Sparkle) 的 `release/surge/module/bilibili.sgmodule`，固定在上游 commit [`28c47d9`](https://github.com/kokoryh/Sparkle/commit/28c47d9cd52dc77bb5227b6a051e106fb905fbde)（2026-12-08）。模块里的 7 个 Sparkle 脚本地址全部钉到该 commit，不跟随 `master`。

## 为什么需要这个版本

上游自 commit [`6d8f4eb`](https://github.com/kokoryh/Sparkle/commit/6d8f4eb)（2026-12-08）起移除了 HTTP trailer 的兼容处理，新版 protobuf 脚本改写 gRPC 响应后不再补 `grpc-status: 0`。客户端如果不支持读写 HTTP trailer，响应会被判为调用失败，B 站视频页表现为视频能播，但下方推荐和评论区骨架屏卡几秒才恢复（[上游 issue #16](https://github.com/kokoryh/Sparkle/issues/16)）。

- Surge：需 4034 及以上；
- Egern：需 2.22.0 及以上（2026-12-12 发布，更新说明为「支持读取和修改 HTTP trailer（$response.trailers、ctx.response.trailers），经脚本修改的 gRPC 响应不再被判为调用失败」）。

本模块回滚到上游作者推荐的 `28c47d9`。旧脚本在 `response.trailers` 不存在时会补上 `grpc-status: 0`，因此不支持 trailer 的旧版 Egern 也能正常加载。新版客户端请直接使用上游原版模块；如果已升级到 Egern 2.22.0+ 仍卡顿，不要用本兼容版掩盖问题，先排查其他原因。

## 导入地址

raw GitHub：

```
https://raw.githubusercontent.com/LAOFIII/egern-modules/main/bilibili-sparkle-compat/bilibili.sgmodule
```

jsDelivr：

```
https://cdn.jsdelivr.net/gh/LAOFIII/egern-modules@main/bilibili-sparkle-compat/bilibili.sgmodule
```

使用前先在 Egern → 工具 → 模块里停用或删除原来的「哔哩哔哩增强」（上游 master 版），避免两个模块同时生效。MITM 主机与上游一致：`grpc.biliapi.net, app.bilibili.com, api.bilibili.com, api.live.bilibili.com, www.bilibili.com, line3-h5-mobile-api.biligame.com`。

## 与上游的差异

- 脚本地址固定到 `28c47d9`；
- 模块名改为「哔哩哔哩增强（兼容旧版）」，方便与上游区分；
- 不含上游 2026-12-09 之后的改动：网页脚本优化（`3ab26b4`）、protobuf 脚本体积优化（`5e580b2`）、正则与说明修正（`12eccc4`）、「屏蔽热搜」开关（`ac5cc2a`）、新版 iPad 布局适配（`5fa1f4c`）等；
- 上游更新后不会自动跟进；等客户端升级到支持 trailer 的版本后，换回上游原版即可。
