# Fork 二开补丁台账

> 只保留当前有效结论与下一次升级必需信息；完整历史看 git history 与 `../vps/vm2api-部署指南.md`。

## 基线

| 项 | 值 |
|---|---|
| 上游 | 最新 release `v1.5.090`（2026-12-04，commit `b5e83b8a9`），本地准备分支从该 tag cherry-pick rebase |
| 线上基线 | VPS10 生产 `vm2api:v1.4.188-fp1`（2026-11-24 切换，schema 067）；对外实例 `vm2api:v1.4.056-fp1-test-prep`（源码 `21d5aeef`，schema 054，`KIN_SLOT_CONTAINER_PREFIX=test-`） |
| 分支 | 本地准备分支 `fork-patches-v1.5.090-prep`（worktree `../vm2api-v1.5.090-prep`），源码提交 `47cd75a69`（"fix: re-port fork patches 4/9/12/14 onto v1.5.090"，15 文件 +549/−35 vs tag）+ 台账提交 `287bd3033`；**已推送 `origin/fork-patches-v1.5.090-prep`**（2026-12-04，普通 push 非强推）。。纯净对照分支 `origin/baseline-v1.5.090`（`b5e83b8a9`，仅用于 CI 对照，无 fork 提交） |
| 保护点 | 纯净对照 worktree `../vm2api-v1.5.090-baseline`（`b5e83b8a9`）。1.4.188 / 156 的 prep/baseline worktree 与候选镜像保留（可作中途备选），083 系列在闭环前保留 |
| 镜像 | 候选 `vm2api:v1.5.090-fp1` = `sha256:4c518c23212bb2c4c16e0b9875168fcc12b97301394f930a488a681250058ce5`（1,046,587,127B，VERSION=1.5.090），2026-12-04 VPS10 独立 Docker 构建（`--network host`，Rust 1.86 阶段编 `kin-scheduler`；构建日志 `/var/tmp/vm2api-v15090-build.log`）。镜像内 `image-bin/` 哈希与 `deploy/payload.json` 逐项一致：`kin-kernel=7acccf26…`、`kin-worker=2c773228…`、`kin-egress=7dcae417…`（未变）、`kin-oauth-auth=83d300d0…`、`kin-computer=930d6c6e…`、`kin-codex-kernel=443067cf…`、`kin-slot-gate=99233d86…`；`image-wrap-cli/cli-node=36431425…`、`image-wrap-cli/kin-kernel.bin=7acccf26…`；Go 自编 `kin-api-kernel=f5e95cbe…`、`kin-redact=8bef3a1b…`；`kin-scheduler --help` 可执行。**注意**：镜像内 `bin/` 为空，entrypoint 启动时才把 `image-bin/*` 同步进 `bin/`，切换脚本的前置检查必须查 `image-bin/`。 |
| 生产备份/回滚 | 切换脚本内做面板 hold + `VACUUM INTO` 一致性快照（预期 schema 067）+ unit/runtime.env/routing/distill/vms JSON 保护目录；回滚 tag 按实际旧镜像生成（`vm2api:v1.4.188-fp1-pre-15090`）。迁移 068–080 全 additive，紧急回滚可切旧镜像容忍新列 |
| 对外备份/回滚 | **28G 库 + ~26G 剩余磁盘无法整库冷备**。改做小表 dump + `/opt/vm2api-test` config/vms/runtime.env/unit 文件备份；回滚=切回旧镜像 tag（additive 列可容忍，两版都支持槽名前缀） |
| 已解决上游问题 | #817 官方 first-use hello（v1.4.028）；OAuth 400 调度保护（v1.4.045，候选补丁 10 关闭）；CRAG print 采样 400（v1.4.136，见补丁 13）；`native stdin write blocked`（v1.4.166 内核）；**补丁 13 的采样对齐被 v1.5.090 原生 `alignSamplingWithThinking` + `gateCragBody` 正面覆盖（2026-12-04 裁决退役）** |

## v1.4.188→v1.5.090 变化（跨大版本）

1. **Rust 调度 SSOT（本版最大结构变更）**：新增 `scheduler/`（`scheduler-core` + `scheduler-daemon`，Rust 1.86），控制面通过 `bin/kin-scheduler` 做槽位租约、粘性、健康与准入；**缺失时 fail-closed 全 503 `scheduler_unavailable`**。Docker 镜像由 `Dockerfile` 的 `rust:1.86-bookworm` 阶段预编译，本机 Node/systemd 部署需 `npm run build:scheduler`。v1.5.085 起迁移/排空/热刷新改为向调度器取权威快照，不可达拒绝关停（`migration_drain_unavailable`）。
2. **新增 Go helper**：`protofront/`（`kin-proto-front`）、`redact/`（`kin-redact`）、`api-kernel/`（`kin-api-kernel`）。三者随控制面镜像构建，不随 `deploy/payload.json` 分发。
3. **PostgreSQL 支持（可选）**：新增 `pg`/`ioredis` 依赖、`deploy/install-pg.sh`、`deploy/replace-db-to-pg.sh`、`src/lib/db/pg/*`。**普通 `upgrade` 保留 SQLite**，只有 `--auto-migrate` 才切 PG；本工作区升级不切 PG。
4. **DB 迁移 068–080（13 个，全部 additive，无 DROP/RENAME）**：068 多级 Key 权限、069 日志错误详情与 hop 关联、070 usage_logs advisor 计费、071 调度中心、072 池 prompt 默认、073 body_policy 默认、074 Codex 槽运行时、075 池必需能力、076 风控索引、077 VM 日会话创建、078 槽位身份与凭证生命周期、079 拒答证据归档、080 通知审计。两实例目标 schema **080**（生产 067→080，对外 054→080）。
5. **payload 翻新**：`release=payload-2026.12.02-cli-node-cache-prefix-v2`（**`cli-node` 换 cache-prefix-v2 重编**，`kin-kernel.bin`=`7acccf26`）、`kin-worker`→`2c773228`、`kin-oauth-auth`→`83d300d0`、`kin-computer`→`930d6c6e`、`kin-codex-kernel`→`443067cf`；`kin-egress`/`kin-slot-gate`/glibc 未变。CRAG `5.0.3`（`payload-2026.12.02-crag-5.0.3`）、Gemini `0.6.11`（`payload-2026.12.04-gemini-0.6.11`）、新增 `crag_debian13_release`（`payload-2026.11.28-crag-debian13-1.1.0`）。
6. **wrap 刷新会重启槽内核**：`cli-node` 与 `kin-kernel.bin` 均变，`KIN_AUTO_SYNC_WRAP=1` 启动同步会重启活跃槽；日志串 `vm2api: wrap-cli slot sync complete (N/M, failed=X)` 不变（服务器端为 `wrap-cli slot sync`）。
7. **新能力不使用不激活**：PostgreSQL/Redis、CRAGGemini 常驻池、蓝绿部署（`deploy/bluegreen/`）、KVM 客机体系（`docker/kin-kvm`）、kernel-lease、batch-group、通知通道（Telegram/钉钉/飞书）、TOTP。升级后不购买 CRAG 订阅、不切 PG、不开 Gemini、不动 proxy DNS 开关。
8. **架构语义变化需知**：`native-handoff` 新增 openBlocks/max_tokens 收尾；`refusal-guard` 新增 `context_too_long` 分类（上游 400 路径）；`stream-error-status` 仍**不含**上下文溢出映射（补丁 4 继续覆盖内核流式路径）；`upstream-error-policy` 仍**不含** `local_capacity`（补丁 14 继续覆盖）。

## Active patches

### 补丁 4：cli-hop 输出上限与超长上下文错误语义

- 保留。v1.5.090 移植：`stream-error-status.mjs` 加 `CONTEXT_OVERFLOW_TEXT`/`isContextOverflowMessage`，`semanticStatusForStreamError` 对上下文溢出返回 400；`go-worker-client.mjs` 的 `restoreKernelErrorStatus`/`restoreUncommittedHop` 在 400 上下文溢出时改写为 `prompt is too long` 结构化 400；`streamGoWorkerRaw` 用 `openBlocks` + `handleLine`/`passLine`/`closeAtOutputCap` 把 wrap CLI 的 `exceeded the N output token maximum` 错误改写成 `stop_reason=max_tokens` 的合法收尾（终态后不再重复关闭）。
- 与上游 v1.5.090 新代码的关系：上游 `native-handoff.mjs` 的 openBlocks/max_tokens 收尾在**原生 CRAG 路径**，Go worker cli-hop 路径仍缺；`refusal-guard` 的 `context_too_long` 分类只覆盖上游 400，不覆盖内核流式 `api_error`。两处并存不冲突。
- 测试：`go-worker-client.test.mjs` 新增 7 例（上下文溢出 400、输出上限改写、工具块收尾、重复关闭、非 cli-hop 保持原行为、提交前 400）。

### 补丁 9：硬正则否定/防御语境豁免

- 保留。v1.5.090 的 `matchHardPolicy` 仍是 context-free 匹配（仅 distill 有 `isNegatedExtraction`），fork 的从句级防御线索检查（`isDefensivePolicyMatch`，48 字符窗口 + 近距离后缀）原样移植；`compileRule` 新增 `extra` 标记，`extra` 自定义规则不享受豁免的契约不变。
- 测试：`jev-intercept.test.mjs` 新增 1 例（7 条防御样本放行 + 4 条直接请求仍拦截）。

### 补丁 12：并行控制面 Docker 槽名前缀

- 保留（仅对外实例设置 `KIN_SLOT_CONTAINER_PREFIX=test-`，生产不设置）。v1.5.090 仍无 control-plane 容器命名空间；`container-name.mjs` 为 fork 专属文件上游不存在；三个生成点（`rust-kernel-supervisor.slotContainerName` / `slot-exec.slotExecContainer` / `vm-runtime.containerName`）全部经 `withSlotContainerPrefix` 收口，v1.5.090 新增的 shared-egress / KVM 代码路径也都走这三个函数。
- 切换脚本带前缀保命检查（env 恰好 1 处 `^test-$`、unit 0 处、切换后 `test-kin-*` 在列且无裸 `kin-*`）。
- 下线条件：测试实例改用独立 Docker daemon，或上游提供等价隔离能力。

### 补丁 14：本地容量拒绝不进 provider circuit

- 保留。v1.5.090 仍未给 kernel admission 的 `no_capacity`/`runtime overloaded` 分类；`isLocalCapacityRefusal` 分支落位在 `classifyUpstreamResultRaw` 的 #1562 SOCKS/proxy 502 分支之后、fable 超时分支之前（SOCKS 拨号失败换出口，本地容量满换 unit 不开闸）。`schedule-state` 无状态集合补 `local_capacity`（`thinking_incompatible` 已由上游 v1.5.090 原生覆盖，不重复）；`unit-decision.decisionOrigin` 把 worker 域 `local_capacity` 归 `local`。
- 测试：`upstream-error-policy.test.mjs` 新增 1 例（本地容量 continue 不开 circuit vs 上游 overloaded 开 circuit）；`schedule-state.test.mjs` 无状态表补一行。

## Retired patches

| 补丁 | 下线版本 | 结论 |
|---:|---|---|
| 1 egress 自回路 | v1.3.123 | 上游原生 self-destined guard 覆盖 |
| 2 quota retry-after | v1.3.123 | 上游原生 retry-after 覆盖 |
| 5 idle watchdog | v1.3.126 | 上游 `stream_idle_timeout_ms` / `JOB_IDLE_SECS` 覆盖 |
| 7 thinking-display token | v1.3.125 | 上游 beta/body 管线重写后失效 |
| 8 lift total_tokens 钉值 | v1.3.209 | 上游稳定官方 system/messages 前缀与 lift 模型覆盖 |
| 11 official_full user 断点 | v1.4.025 | 上游 #797 shapedFallback 覆盖；保留 fork 测试作回归 |
| 3 cli-hop 小 max_tokens 保底 | v1.4.056 | 上游 `min_max_tokens` 契约覆盖；无条件保底违反 preserve，维持下线 |
| 候选 10 OAuth 400 自动停调度 | v1.4.045 | 上游区分致命 grant 401 与非致命 400 冷却，维持关闭 |
| **13 最终 worker payload 的 thinking sampling 对齐** | **v1.5.090** | **上游新增 `src/lib/protocol/anthropic-policy.mjs` 的 `alignSamplingWithThinking`（`thinkingLocksSampling`：enabled/adaptive/能力表），并在 `gateCragBody` 顶部原生调用，且 print thinking 注入发生在其之前——与 fork 契约等价且更完整（strictPassthrough 路径由官方 CC 拥有）。fork 的 `alignExplicitSamplingForThinking` 与对应用例一并下线。** |

## 当前验证结论（v1.5.090 准备态）

- rebase：fork 提交 `8d3c54f7`（188 版）语义按 v1.5.090 新结构重做，冲突面较大的 `go-worker-client`（+1149）、`jev-intercept`（+1221）、`vm-runtime`（+837）、`rust-kernel-supervisor`（+431）逐处按「上游新结构 + fork 补丁语义」解决；结果提交 `47cd75a69`（15 文件 +549/−35）。
- 补丁裁决：保留 4、9、12、14；**补丁 13 退役**（上游原生覆盖）；补丁 3 与候选 10 维持下线。
- Windows 六文件专项（gwc/cli-hop-body/container-name/jev-intercept/schedule-state/upstream-error-policy）：**214 tests / 214 pass / 0 fail / 66 skip**（skip 为 Windows 下 unix socket 用例；188 为 251/187/0 的平台差异来自上游 v1.5.090 测试文件扩增）。
- Biome：fork 改动 15 文件全部通过；仓库内另有 15 处**上游既有** format 报错（`crag-subscription-files`、`account-warmup`、`codex-models` 等，非 fork 改动，未修）。
- 全量隔离单测（GitHub Actions，`workflow_dispatch full=true`）：prep **554 文件 / 6 失败**，纯净 baseline **553 文件 / 6 失败**，**失败集合逐文件完全一致 → fork 零新增失败**。6 个均为上游基线红：`bench-20k`、`issue-1776-active-usage-reconcile`、`zero-caller-system`、`zero-template-compatibility`（发布说明已承认）+ `zero-cache-breakpoints`（fixture 缺 `eager_input_streaming` 字段）、`crag-local-capability-runtime`（断言写 `node_cooldown`，代码已改 `model_cooldown`）。prep 多出的 1 个文件是 fork 专属 `container-name.test.mjs`（通过）。CI：`ci` run 47267605328（prep）/ 47268958912（baseline），`pg-redis-integration` 两侧均 **success**（真实 PostgreSQL 18 + Redis 8 迁移/读写）。
- Go：本机无 Go 工具链，`worker/internal` 上游改动需在 VPS10 `golang:1.25-bookworm` 容器 `--network host` 下跑 `go test -race ./...`（fork 未改 worker）。
- 镜像：待 VPS10 独立 Docker 构建（`--network host`，Rust 1.86 阶段编译 `kin-scheduler`）；构建脚本 `../vps/vm2api-build-v15090.sh` 已就位（含 `bin/kin-scheduler` 等 helper 存在性与 `--version` 校验）。
- **性能相关（本次升级的主诉求）**：`cli-node` 换 cache-prefix-v2（`5ad2a938`/`#2540` 解决 sessionless 候选快照哈希）、调度收敛 Rust SSOT（`51994367`/`89d8ca11`）、egress 探测离事件循环（`08731a1c`）、连续性诊断哈希走请求上下文（`92b7515c`）、`kin-egress` 进程扫描 200ms→5ms（`1b4b5b3`/`#2610`）。这些正是对外实例 5–7 秒 R 态停顿的候选根因修复。

## 下次升级标准门槛（VPS10）

1. 默认选择 04:00–08:00 空窗，且最近 5 分钟业务请求为 0；用户明确要求立即部署时可跳过等待，但必须记录切换窗口在途请求结果。对外实例另需避开其使用方高峰（历史观测 09:00–12:00 SGT）。
2. rebase 后由用户审查并执行 `--force-with-lease` 推送；若只是追加热修提交，可普通 push。
3. 生产：脚本内 hold + `VACUUM INTO` 一致性备份 + 文件保护目录；对外：小表 dump + 文件备份（整库冷备受磁盘限制）。
4. 独立 Docker 从纯净 `git archive <commit>` 构建，必须 `--network host`；不得动 nerdctl 系统 containerd，确认成功前不得重启 Docker。**镜像必须含 `bin/kin-scheduler`，否则数据面 fail-closed**。
5. 切 unit 镜像 tag 后重启控制面：验收 health、启动日志、迁移到 **080**、`restart=no` 语义；本版 wrap 刷新会换 `kin-kernel.bin`（`7acccf26`）与 `cli-node`（`364314258c1e`），`KIN_AUTO_SYNC_WRAP=1` 触发启动槽位同步，必须等 `wrap-cli slot sync complete (N/N, failed=0)`；kin-egress helper 未变，不再断旧连接。
6. 验收 health、槽位状态、schema 080、公网 401/200、真实小请求、15 分钟观察；对外实例另验收 `test-kin-*` 前缀与封禁面板可见性。升级后观察 `/health` 停顿与 PRE 分布是否改善。
7. 升级闭环后 `git worktree remove` 清理历史 baseline/prep，只保留最新；`git worktree prune` 复核。
8. 升级前确认 telemetry 全关、全部槽绑定出口不变；#817 已闭环，不重复官方 force 初装。

## 2026-12-04 v1.5.090 准备结论

1. 用户指令：读取上游最新 release v1.5.090，评估升级路径，完成**部署前全部任务**，等明确部署指令。
2. 上游范围为跨大版本：`v1.4.188`（`f9ba1a60`）→ `v1.5.090`（`b5e83b8a9`），**1791 提交 / 1332 文件 / +471577/−37548**；新增 Rust scheduler、Go protofront/redact/api-kernel、PostgreSQL 支持。
3. 补丁重做：13 退役、其余四条按新结构落地，六文件专项全绿；全量单测与 Go 测试待完成；镜像待构建。
4. 风险窗口：`kin-scheduler` 缺失即全 503（镜像构建必须验证）；迁移 067/054→080 不可逆（additive 容忍回滚）；wrap 同步会重启活跃槽内核（生产 3 槽 / 对外 4 槽冷启动代价）。

## 2026-11-24 v1.4.188 生产切换结论（对外实例未切）

1. 用户指令：先切生产主实例，对外实例暂不切；fork 已由用户推送（`origin/fork-patches=296f94c0`，保护 tag `pre-rebase-14188-b6fb9b0e`）。
2. 执行（11:15-11:16 SGT，`/var/tmp/vm2api-switch-v14188-primary.sh`）：preflight 通过（primary=083-fp1、候选 ID 一致、无槽前缀、双 health 200）→ 备份 53 个 vm JSON + 054 一致性快照 104MB（quick_check ok）→ hold drained（held=2 inflight=0）→ unit 改 tag 重启 → health ~10s 恢复 200 → **wrap sync `complete (3/3, failed=0)`**（生产现为 kin-02/06/08 三槽；三槽 `/home/kincli/.kin/kin-kernel.bin` 实测 `25cd83e3…08ca` 一致）→ schema 054→067（063 `body_policy`、064 `dns_disable_svcb_https`、066 `device_host`、067 `activation_error_code` 全过）→ resume 200。保护目录 `pre-14188fp1-switch-20261124T031540Z`，回滚 tag `vm2api:v1.4.083-fp1-pre-14188`。对外实例未动（仍 056，TEST_TAGS_OK 校验通过）。
3. 验收：vm-06/vm-08 `rust_health.healthy=true`、`cli_restarts=0`（vm-02 为用户手动停调度，Verification Portal 事未了）；公网 health 200、无 key 401；master key 最小真实请求 200（"OK"、4 output tokens、2s，`temperature=0.2` 无 thinking → 出站归一，补丁 13 契约有效）。
4. **切换后 11:23-11:28 宿主机硬崩溃重启一次**（journal 无关机序列骤停、11:22:56 起出站先被 reset、11:27:56 重启；切换 11:16 已完成且全程容器级操作，判定无关；11-15 与 11-23 起的 steal 异常为背景）。重启后 systemd/watchdog 自愈全部容器（两控制面、生产三槽、对外四槽、nginx、litellm），DB `quick_check=ok`、schema 067 完好；恢复窗口 2 条 503 `kernel_unavailable` 属槽冷启动代价。待向供应商开单并观察复发。
5. 后续：对外实例切换脚本 `/var/tmp/vm2api-switch-v14188-test.sh` 待指令；观察 `native stdin write blocked` 是否归零（v1.4.166 内核修复已上线三槽）。

## 2026-11-24 v1.4.188 准备结论

1. 用户指令：两实例升级到上游最新 v1.4.188，完成部署前全部准备，等明确部署指令；对外实例带补丁 12（槽名前缀），生产不带。同一镜像两用（env 门控）。v1.4.156 准备（2026-11-19）被 188 取代，156 候选镜像保留在 VPS10 作备选。
2. 切换脚本已上传 VPS10 并通过 `bash -n`：`/var/tmp/vm2api-switch-v14188-primary.sh`（`CONFIRM=SWITCH-VPS10-PRIMARY-14188`，支持从 083/156 动态切换）与 `/var/tmp/vm2api-switch-v14188-test.sh`（`CONFIRM=SWITCH-VPS10-TEST-14188`，支持从 056/156，含前缀保命检查）。本地留档 `../vps/vm2api-switch-v14188-*.sh`。
3. 部署顺序建议与风险窗口（wrap sync 重启槽内核、kin-egress helper 首替断旧连接）随预案提交用户裁决。
4. 本版特别收益：v1.4.166 `kin-kernel` 的 stdin 看门狗只计实际写入时间——生产 11-20 起的 `native stdin write blocked for 10s` → `kernel_unavailable` 停顿对（CPU steal 下的误触发）预期在升级后消失；167 起 VPS10 高 steal 时的停顿成因被正面修复。

## 2026-11-19 v1.4.156 准备结论（未部署，被 188 取代）

1. 候选 `vm2api:v1.4.156-fp1` = `sha256:de99562f…88cba5`（966,990,337B）构建并验证；补丁裁决同为 4/9/12/13/14；两套切换脚本（`/var/tmp/vm2api-switch-v14156-*.sh`）就位但从未执行。
2. 生产/对外始终停留在 083/056（schema 054）。若走 156→188 两跳，188 脚本已兼容（OLD_TAGS_OK 含 156）。

## 2026-11-13 v1.4.083 准备与切换（历史）

1. 候选 `vm2api:v1.4.083-fp1` = `sha256:b9e6ad97…3b25a4`；15:51 SGT 经 `/var/tmp/vm2api-switch-v14083-primary.sh` 切换生产（保护目录 `pre-14083fp1-switch-20261113T075127Z`），schema 047→054，wrap sync 完成；对外实例未随切。
2. Windows 五文件专项 203/153/0/50；Docker golang:1.25 `go test -race ./...` 退出码 0。

## 2026-11-10 v1.4.056-fp1-test-prep 部署结论（历史）

1. 对外实例 14:25 切换，schema 至 054，`PRAGMA quick_check=ok`；公网 health 200、无 key 401；补丁 13 真实回归（入站 `temperature=0.2` → 出站 `temperature=1 + adaptive`）上游 200。14:25–14:41 观察 99 条请求全部 200。
2. 2026-11-18 起该实例定位为对外实例（外部团队使用），内置整库备份停用。

## 2026-11-09 v1.4.041-fp2-test 槽名前缀部署结论（历史）

1. 事故根因：共享 Docker daemon + 全局 `kin-*` 容器名，测试实例同名 VM 接管生产槽容器致生产 503。补丁 12 后测试槽以 `test-kin-*` 运行，生产恢复。
