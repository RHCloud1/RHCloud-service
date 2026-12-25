# RHCloud1 修改说明

本仓库基于 [clash-verge-rev/clash-verge-service-ipc](https://github.com/clash-verge-rev/clash-verge-service-ipc) v2.7.7，是 RHCloud Windows 客户端（[RHCloud1/RHCloud](https://github.com/RHCloud1/RHCloud)）用的 TUN 服务。客户端打包时直接从本仓库的 tag 编译，不使用原作者的服务。

## 相比原项目改了什么

| 改动 | 位置 | 说明 |
|---|---|---|
| 服务改名 | `Cargo.toml`、`src/`、`resources/` | 服务名 `rhcloud_service`，程序 `rhcloud-service*.exe`，管道 `\\.\pipe\rhcloud-service`，避免和电脑上装的官方 Clash Verge 冲突（commit `d5eb59b`） |
| geo 数据库读回修复 | `src/core/runtime_generation/` | 允许读回内核自己更新过的 geo 数据库（commit `3ed2970`） |
| 依赖改到 RHCloud1 | `Cargo.toml`、`Cargo.lock` | `sysproxy` → `RHCloud1/sysproxy-rs`，`tracing-estuary` → `RHCloud1/tracing-estuary`，固定在原作者当时的同一 commit |
| 内核改名 | `src/` | 内核程序从 `verge-mihomo` 改名为 `rhcloud-mihomo`，内核的管道名也一起改。以前和官方 Clash Verge 同名，两个软件同时开时会互相拒绝启动内核。协议号升到 7，客户端遇到旧服务会要求重装；安装时会删掉旧名字的内核（2.7.8 起） |
| 自己的发布流程 | `.github/workflows/rhcloud-release.yml` | 打 `v*` 标签时编译 Windows 版服务并发 release |

上游自带的 `release.yml`、`service-integration.yml` 等工作流未改，里面还是原项目的名字，只给原作者用，不影响我们。

## 依赖的 RHCloud1 仓库

- `RHCloud1/sysproxy-rs`（fork 自 clash-verge-rev/sysproxy-rs）
- `RHCloud1/tracing-estuary`（fork 自 Tunglies/tracing-estuary）

其余依赖来自 crates.io，不另外备份。

## 如果把这个项目备份到其他账号或位置

假设新账号叫 `NEWOWNER`：

1. 把本仓库和上面两个依赖仓库都复制到新账号，**所有分支和标签都要推**（锁定的 commit 必须在某个分支上）。
2. `Cargo.toml` 里两个 `git = "https://github.com/RHCloud1/..."` 改成新地址，rev 不变。
3. `Cargo.lock` 里对应的两行 `source = "git+https://github.com/RHCloud1/..."` 同样替换（只改地址，commit 不变）。
4. RHCloud 客户端仓库里 `clash_verge_service_ipc` 的地址也要改（见那边的 RHCLOUD-FORK.md）。

检查有没有漏改：`git grep -n -i rhcloud1`

## 同步原作者更新

```bash
git remote add upstream https://github.com/clash-verge-rev/clash-verge-service-ipc
git fetch upstream
git merge <原作者新版本标签>   # 冲突时保留 rhcloud 服务名和 RHCloud1 依赖地址
git grep -n -E "clash-verge-rev/sysproxy|Tunglies/tracing" -- Cargo.toml   # 应无输出
```

版本号从 2.7.8 起是我们自己的编号，和原作者的版本无关；`src/lib.rs` 的 `PROTOCOL_REVISION` 合并时取两边较大的再加 1。

合并后打新标签，再到 RHCloud 客户端里更新 `clash_verge_service_ipc` 的 tag。
