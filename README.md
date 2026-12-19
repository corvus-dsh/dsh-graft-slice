# dsh-graft-slice — 会话切片与交接

Graft 负责彼岸的会话切片与交接处理，将当前会话中需要延续的内容整理为交接信息，供后续会话读取和续接。

主要功能：

- 会话日志切片与代际记录
- 交接内容构造与历史回查
- 当前任务位置与相关约束的整理
- Tape 数据组织
- 切片事务与中断恢复

Graft 负责会话交接过程，不拥有任务图，也不负责任务调度。

## 安装

四个包都发布在 `@corvus-dsh/*` 作用域下，当前通道是 **beta**。npm 上的裸名 `dsh-memory` / `dsh-observer` 已被第三方注册，请始终使用带作用域的名字。

```bash
# 路线 A：npm registry（已发布产物，可复现具体版本）
dsh plugin add @corvus-dsh/dsh-graft-slice@beta

# 同一生态的另外三个包
dsh plugin add @corvus-dsh/dsh-paradise@beta
dsh plugin add @corvus-dsh/dsh-memory@beta
dsh plugin add @corvus-dsh/dsh-observer@beta
```

也可以直接从 GitHub 安装仓库当前状态：

```bash
dsh plugin add github:corvus-dsh/dsh-graft-slice
```

`dsh-paradise` 是内核，其余三个依赖它提供的协议：先装内核，再装业务插件。

装完确认：

```bash
dsh plugin list
```

四行都应为 `active`。某个插件为 `null` 或显示异常时，先看宿主日志里该包的启动错误，最常见的原因是 Node 版本过低。

卸载：

```bash
dsh plugin remove dsh-observer
dsh plugin remove dsh-graft-slice
dsh plugin remove dsh-memory
dsh plugin remove dsh-paradise
```

要求：

| 项 | 版本 |
|---|---|
| Node | ≥ 22.5.0（`node:sqlite` 需要） |
| DSH | ≥ 0.2.1-rc.5 |
| 外部依赖 | 零。全部只用 Node 内置模块 |

## 工具

| 工具 | 作用 |
|---|---|
| `graft_prepare` | 两阶段切片的第一步：只读，产出可审阅的交接摘要与内容哈希 |
| `graft_commit` | 第二步：校验 preparedId、哈希与源会话未漂移后才写盘并退休源 |
| `graft_slice_and_inject` | 一步完成切片并注入目标会话（不经过审阅） |
| `graft_resume_session` | 撤销一次迁移，让源会话重新可用 |
| `graft_read_result` | 按 seq 读回源会话日志中的工具结果或助手消息 |
| `graft_search_history` | 在源会话日志中搜索，返回可回读的 seq |
| `graft_constraint` | 声明、拒绝、提升或降级工作区的长期约束 |
| `graft_update_goal` | 提议更新本会话目标（由任务图权威决定是否接受） |
| `graft_debug_status` | 只读诊断：水位、锁、记忆库、切片待办 |

切片在源会话最后一个 `turn/end` 处进行，生成零继承、可冷恢复的交接会话；不 fork，不单独注入 `tool/result`。迁移使用写前事务日志（`.txn/`），中断后重启会幂等地恢复，任何时刻保持「源可用或目标可用」。

## 配置

配置写在 `cordis.patch.yml` 的 `config` 下，常用键（以源码中的类型定义为准）：

| 键 | 含义 |
|---|---|
| `dataDir` | 插件数据目录 |
| `recentTurns` | 交接中逐字保留的最近轮数 |
| `adaptiveDepth` | 是否按任务复杂度自适应调整回顾深度 |
| `autoGraft` | 水位到达时是否自动切片 |
| `autoGraftAtRatio` | 自动切片的上下文水位比例 |
| `workspaceRedline` | 是否启用工作目录红线（默认开） |
| `handoverEditable` | 是否允许在 `graft_prepare` 中手写交接内容 |

## 技术文档索引

- [ARCHITECTURE.md](ARCHITECTURE.md)：架构与技术债记录。
- [ARCHITECTURE-INVARIANTS.md](ARCHITECTURE-INVARIANTS.md)：不可退让的架构不变量。
- [COMPAT-0.2.2-rc.1.md](COMPAT-0.2.2-rc.1.md)：宿主兼容性说明。
- [docs/CONTENT-TAXONOMY.md](docs/CONTENT-TAXONOMY.md)：内容分类。
- [docs/维护手册.md](docs/维护手册.md)：维护手册。
- [docs/新进程启动清单.md](docs/新进程启动清单.md)：新进程启动清单。
- [docs/替换真机旧版-交接说明.md](docs/替换真机旧版-交接说明.md)：替换真机旧版的交接说明。
- [RELEASE_NOTES.md](RELEASE_NOTES.md)：已发布版本记录。
- [docs/history/](docs/history/)：已归档的阶段性研发报告（不再维护，仅作历史参考）。

## 项目状态与限制

- 默认分支版本以 `package.json` / `manifest.json` 为准。
- 本插件不是任务调度器，也不拥有任务图；任务状态由 `dsh-memory` 维护。
- 已迁移的源默认禁止再次切片（`allowReslice: true` 显式放行），否则同一源会产生多个分叉目标。
- 开放轮次的尾部在切片后仍可能增长；`graft_commit` 会检测并如实报告「提交的 tape 比你审阅的那份更新」。
- 交接是物理迁移，不是无损压缩：源日志不被改写，旧内容靠 seq 指针回查。

## 开发

```bash
node scripts/build.mjs
node --test test/*.test.mjs
node scripts/check-docs.mjs
```

`index.js` 是构建产物，由 `scripts/build.mjs` 生成；改动能力时请同步更新本文档与相关技术文档。

## 许可

MIT
