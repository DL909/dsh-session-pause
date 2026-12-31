# dsh-session-pause 设计说明

## 为什么必须 fork agent-loop

勘察结论：DSH 的执行状态**已经全部持久化**在会话日志里（`user/message`、`assistant/chunk`、`assistant/message`、`tool/call`、`tool/result`、`request/header`、`agent/inbox/spliced` 等事件），`Session.deriveMessages()` 与 `Inbox` 重放能在重启后重建下一次请求的全部消息。因此「暂停」不需要新的持久化格式，只需要循环在**步骤边界**优雅停下并在继续时跳过两个既有保护：

1. `turn()` 的空输入保护（`phase.step === 0 && decision.messages.length === 0` 直接结束 turn）——否则继续时新 turn 因无新消息而立刻空转结束；
2. 没有「无消息唤醒 driver」的公开入口——只有 `followup/steer`（都要带消息）。

纯外部插件无法无痕实现这两点（合成空消息会污染模型转录，preStep reject 会把 turn 记成 `blocked`），所以本 bundle 携带 agent-loop 的 fork（`lib/agent-loop.js`），由 bundle patch 禁用基础行、插入 fork 行。fork 的所有改动点都有 `// PAUSE` 标记，升级时照清单搬运即可。

## 依赖契约：bundle 禁止携带可安装的 DSH 运行时依赖

**教训（曾经的线上 bug）**：`dsh plugin add` 只是把参数转发给 profile 目录里的 `pnpm add`。如果 bundle 的 `package.json` 把任何 `@deepseek-ai/*` 包声明为普通 `dependencies`，pnpm 会在 profile 的 node_modules 里物化出这些包的**第二份模块实例**。fork 用这份副本的 `createScope` 给 agent ctx 打 scope 标签，而部署自带的 `dsh-agent-presets` 用自己副本的 `scopeOf` 读取——两个副本的私有 `kScope` Symbol 不是同一个，`scopeOf(agentCtx)` 恒为 `undefined`，于是每次创建会话都报：

```
agent-presets: refusing to compose an unscoped context; the scope key is what joins an agent to its preset
```

连带症状：新会话页选工作区/preset 立即闪跳回旧值（选择动作触发的 `session.create` 失败后 UI 回退）、新工作区无法创建会话。同理 `Service`/`SessionPreparation` 等 class 身份也会分裂，只是 scope 标签最先被踩到。

**规则**：
- `package.json` 的 `dependencies` 必须为空。`@deepseek-ai/*` 包只允许放在 `devDependencies`（供本地开发/测试解析，`files` 白名单本就不打包 node_modules，消费方不会安装 devDeps），且**不要**声明为 `peerDependencies`（其他 pnpm 配置可能自动安装 peer，同样物化副本）。
- 运行时解析依赖 DSH 的**进程内模块解析拦截表**（0.2.1-rc.5 起；旧版 `healProfilesModuleFallback` 已从部署中删除，实测全仓零命中）：`installRuntimeInterception`（`dsh-app-boot`）把安装依赖闭包登记为 `scope: "installation"` 条目，`routeScoped` 在解析时先看 profile 本地候选、再查该表并路由到安装实例——fork 与 `dsh-agent-presets` 因此共享同一份 `dsh-scope`。
- 注意本机遗留物：`$DSH_HOME/profiles/node_modules` 这份旧 symlink 指向早期 `_npx` 实例，与当前部署是两份物理拷贝。正常 boot 会被拦截表纠正，但**脱离 boot 的脚本**会拿到另一份（正是 `kScope` 分裂的复现条件）。本地跑测试时把 `node_modules` 链接到**当前安装目录**，不要照搬 `scripts/relink.ps1` 里的旧路径。
- fork 新增 import 前先确认目标包在部署依赖闭包内（能解析即证明在闭包内；否则 boot 时以明确模块解析错误失败，属于期望的 fail-loud 行为）。
- `test/dependency-contract.mjs` 静态断言 `dependencies` 为空并扫描 `lib/*.js` 的全部 import 都落在 devDependencies（或客户端模块表 `react`），运行时断言部署 `scopeOf` 能读到 fork 创建的 agent scope key——两重防回归。

## 0.4.0-rc.2 的架构变更（升级时踩到）

1. **Agent 工厂收敛为单一 `start` 入口**。`@deepseek-ai/dsh-agent-loop`（及 `ctx.agents` 背后的 `AgentFactory`）移除了 `createAgent`、`createFromData`、`resume` 三个方法，改为 `AgentFactory.start(ownerCtx, request: AgentStartRequest)`（`kind: 'create' | 'data' | 'resume'`）；`AgentLoop` 侧原先的 `create`、`createAgent`、`createFromData`、`resume`、`resumeWith` 全部删除，统一为 `acquireSessionData()` + `startAgent()`。`ctx.agentLoop.create()` 已不存在，插件与测试改用 `ctx.agents.create()`（返回 `AgentHandle`，`.agent` 取 Agent，`.dispose()` 释放）。
   - 旧 fork 在 0.4.0 下的直接症状：调用 `ctx.agents.create()` 抛 `TypeError: Function.prototype.apply was called on undefined`（注册表转调工厂时 `target.start` 为 `undefined`）。
   - `startAgent()`：`acquireSessionData()` 把调用方 signal、owner 生命周期与工厂卸载合并成一个 `AbortSignal`（`AbortSignal.any`）交给 `sessionData.create/open`；`data` 分支直接接管调用方交来的 writer；任何失败路径由 `finally` 统一 `closeWriter()`，不让 close 错误盖掉启动错误。`initializeAgent()` 内部仍是 `runMaintenance` → `enter` / `restoreInterrupted` → `setup` → `enter(agent)` → `announce(agent, source)` 的发布流程，`source` 为 `startup` 或 `resume`。
   - 对 fork 的影响：PAUSE 块不需要改 `startAgent`/`acquireSessionData`（二者与暂停相位无交集）；它们依赖的 `runMaintenance` 接受并恢复 paused 相位、以及 `cancel({kind:'disposed'})` 结算挂起 latch 两条保持不变。`source` 的 `resume` 分支仍走 `sessions.prepare(data, { mode: "restore" })`，构造 ReactLoopAgent 时检测 `turn/end reason.kind === "paused"` 的恢复逻辑照常生效。
2. **`Agent.wake()` 读取 `phase.abort`，与 paused 相位冲突**。0.4.0 新增 `Agent.wake()`（Session Controller 的 `resumeQueue()` 调用它唤醒空闲 Agent 消费待处理 inbox），实现为 `this.wakeDriver(this.phase.kind !== "idle" && this.phase.abort.signal.aborted)`。暂停相位没有 abort controller，直接调用会 `TypeError: Cannot read properties of undefined (reading 'signal')`。fork 将其守卫为 `this.phase.kind !== "paused" && this.phase.abort.signal.aborted`：paused 时按 false 传入 `wakeDriver`，后者第一层 `kind !== "idle"` 再走 `kind === "paused"` 分支直接 return，等价于「消息留在 inbox，继续按钮的 resume() 负责消费」，与既有 `send()` 的 paused 守卫语义一致。该守卫并入 `send/wakeDriver/startDriver` 所在 PAUSE hunk（总 hunk 数仍为 13）。
3. **`agent/request-finish` 取代 `agent/request-error`**。模型请求每次尝试结束后都会派发 waterfall `agent/request-finish`（payload 含 `reason: FinishReason`、`config`、`startTime`/`endTime`、`retryPolicy` 等），`action.kind === 'retry'` 可重发任意原因（含成功）的尝试并支持 `beforeResend`。这是 `step()` 内部变化，与 PAUSE 块无交集，按原样重拷贝即可。
4. **`runMaintenance` 里 `data.flush()` 等持久化时序**：`initializeAgent` 改为在 `runMaintenance` 内 `await data.flush()` 后再 `enter(session)` / `announce`，fork 的 paused 恢复通过 `runMaintenance` 的 `pausedBefore` 分支自然穿过，没有新增搬运点。
5. **依赖与版本声明**：`package.json` 版本升至 `0.5.0`，新增 `engines.dsh: "^0.4.0-rc.2"`（运行安装版为 `0.4.0-rc.2`，SemVer 下限必须带 prerelease 后缀才接受自身），devDependencies 全部对齐 `0.4.0-rc.2`（`@deepseek-ai/cordis` `~4.3.0`、`@deepseek-ai/schemastery` `~3.21.0`、`zod ^4.6.6`）；`dependencies` 仍为空，运行时依赖契约不变。
6. **测试迁移**：`test/dependency-contract.mjs` 探针改为 `root.agents.create({ sessionId, agentOptions, meta })` 取 `handle.agent`；`test/pause-loop.mjs` 场景 A–J 全部 `agentLoop.create/resume` 改为 `agents.create/resume`，新增场景 K 覆盖 0.4.0 新 API `wake()` 在 paused 相位不抛错不抢占队列、以及 `handle.dispose()` 结算挂起 latch。

## 0.3.0-rc.2 的架构变更（升级时踩到）

1. **工具执行器升级为根工具注册表**。0.3.0 起 `@deepseek-ai/dsh-tool-executor-native` 改名为 `@deepseek-ai/dsh-tool-registry-native`（插件名 `native-tool-registry`，`ctx.tools.setRoot(new NativeToolRegistry())`）。没有挂载根注册表的组合里，`ctx.tools` 查询会抛 `TOOL_REGISTRY_UNAVAILABLE`，工具调用无法运行；测试里表现为等待 `toolStarted` 超时。`ToolStep` 取代旧的 `ResolvedToolSet`，`ctx.tools.execute()` 的 `toolSet` 参数变为 `toolStep`。
2. **声明式 agent 配置移除，Session 数据层重构**。`AgentLoop` 不再接受 `config.agents`（空数组 `agents: []` 也得删除）；`ctx.sessions` 改由 `@deepseek-ai/dsh-session-store` 提供，Session 数据经 `ctx.sessionData`（`@deepseek-ai/dsh-session-data-persisted`）创建/打开，`Session` 构造只走 `ctx.sessions.prepare(data, { mode })`；`SessionPreparation`/`canonicalHeader`/`headerEquals` 改从 `dsh-session-store` 导入。fork 中新增的 `resume()` 直接沿用上游新的 `resumeWith(ownerCtx, options)` 路径，不再传入 persistence 句柄。
3. **Agent 构造函数签名扩张**（延续 0.2.2-rc.5）。`projections`（`modelSelection` / `inbox` 两个 reader 句柄）、`lastTurn`（由 `ctx.agents.turnBoundaryOf(session)` 提供）、`lifetimeSignal` 三个参数。因此 `wakeDriver()` 多了 `lifetimeSignal.aborted` 前置守卫，`cancel()` 被重写成 `try/finally`。PAUSE 块必须按新结构重新定位，不能照搬旧代码。

配套的搬运规则没变：以新版 `lib/index.js` 整份为底本，重贴 PAUSE 块，用 `scripts/verify-fork.sh` 卡住漂移。

## 暂停语义（fork 内部）

- **持久 latch**：`pauseRequested`/`pauseDone` 是 agent 级字段（不是运行相位上的临时标志）。`pause()` 幂等置位并返回 promise（idle 时也允许，等待下一次运行）；`pauseCancel()` 清位并以 `{paused:false, cancelled:true}` 结算。
- **边界**：`turn()` 在当前 step 完整结束（流式回答 + 全部工具调用 + 结果按序提交）后，若 latch 置位且 `turnEnds === null` → `turnEnds = {kind:"paused"}`；无条件 break；`turn/end` 落盘；`kick()` 的 finally 在 `settledPaused` 时**消费 latch**、phase 置 `paused`、flush 会话、resolve `{paused:true}`。
- **不放弃**：任何其他结局（completed / max-tokens / aborted / error / blocked）→ 转 idle，**不 resolve、不清 latch**；promise 保持 pending，下一次运行在其第一个步骤边界暂停（每轮最多跑一个 step 即暂停）。停止（`cancel({kind:'user'})`）不清 latch——停止 ≠ 取消暂停；仅 `disposed` 拆卸时结算清理。
- **继续**：`resume()`（paused → running，携带一次性 `resumePending`）跳过空输入保护；派生历史自带工具结果尾，模型直接续答；排队输入在同一边界被认领。latch 已被消费，续跑轮不会再次自动暂停。
- **重启恢复**：构造函数读最后一条 `turn/end`，reason 为 `"paused"` 时初始 phase 即为 paused（不自动运行）。armed 未暂停的 latch 不跨重启。
- **没有第三态**：`get status()` 把 paused 相位折进 `"idle"`。上游 `AgentStatus = 'idle' | 'running'` 且类型注释明确「不是第三种可观察状态」，`dsh-subagent` 的 `waitForChildren` 又用 `status !== "idle"` 判活跃——引入第三态会让被暂停的 subagent 永久等待。代价见下一条。
- **goal 会话的额外轮次：已在插件内消除（无需 fork）**。因为暂停的 agent 读作 `idle`，`goal-round-driver` 的 `drivable()` 会认为它可以自动续轮，从而多排入一轮 goal 消息。插件在 `/pause` 时调用 `ctx.goals.disarm(agent)`，把该 agent 的进程级 `activation` 从 `armed` 摘掉——`drivable()` 要求 `phase === "active" && activation === "armed"`，条件不成立即不再排轮。
  - **为什么用 `disarm` 而不是 `goals.pause()`**：后者会把持久 `phase` 也改成 `"paused"`，而那是**用户可见的目标状态**（goal 栏显示「已暂停的目标」）。会话暂停不应该悄悄改写用户的目标生命周期。`disarm` 只动进程级的续轮意图，正是「会话暂停」该挂起的东西；`phase` 保持 `"active"`。
  - 恢复对称：`/resume` 在启动 driver **之前**调用 `goals.resume(agent, ref)` 把 `activation` 还原为 `armed`；`/pause-cancel` 同样还原（因为根本没停）。持有一份 `Map<agentId, {goalId, revision}>` 记录「是我摘掉的」，并用 id+revision 守卫——用户期间编辑或替换了目标则不还原，`agent/disposed` 时清理。
  - 边界：无 goal 的会话完全不受影响（`goals.get()` 返回 `undefined` 即跳过）；goal 服务未挂载时 `ctx.get("goals")` 为 `undefined`，整段逻辑静默跳过；`disarm`/`resume` 失败只记 warn，**永不阻塞暂停本身**（最坏退化为「多一轮并自行再停」）。
- 供 UI/命令判断「是否真暂停」的唯一正确来源：持久投影 `pause`（`{paused}`）或 `agent.paused`（活相位）。**不要**用 `agent.status === "paused"`——它永远是 false。
- **守卫**：paused 相位无 abort controller——`wakeDriver` 直接返回（排队消息留给 resume）、`send` 不读 `phase.abort`、`cancel` 转回 idle（disposed 时静默赋值避免拆卸期触发 idle 事件）。

## 数据流

```
浏览器按钮 → session.command('/pause' | '/pause-cancel' | '/resume')   # client sessions binding → remote.commands.execute (typert)
          → commands.execute(agent, line)                            # 全局命令注册（本 bundle host 行）
          → agent.pause() / pauseCancel() / resume()                 # fork 的方法
状态回传   ← turn/end reason "paused" (会话日志)                       # 持久化标记
          ← sessionProjections key "pause"                           # apply(state,event) 折叠日志 → {paused}
          ← 客户端 useProjection('pause')                             # session/projection 帧（与 plan/goal 同机制）
转圈状态   ← 客户端本地 pausing（仅由 paused 达成或取消点击清除）        # 与 latch 的"等待"语义一致
```

## UI 定位（零 DSH 改动）

- 注册槽位 `conversation.input.right`（插件自治），再用插件自有 CSS 把按钮绝对定位到**发送/停止主按钮正左侧**：composer 卡片是 `position:relative`，`right:calc(32px + 12px + 8px)` 把按钮放到主按钮左邻、间隔 12px；`top:auto` 令其保持 trailing 行的静态垂直位置（abs 定位 + top:auto 的静态位置规则）。
- 为什么不在发送按钮右边：卡片右侧安全区仅 `--dsh-composer-side-clearance:16px`，任何 32px 按钮放右边必然伸出卡片造成横向溢出。
- 代价：定位依赖上游 4 个 CSS 常量（按钮 32、gap 12、行右内边距 8、卡片 border 1），集中在插件内 `PAUSE_RIGHT_OFFSET` 单点可调；上游 UI 改版需目视复核一次。

## 取消交互

- 转圈态（`pausing && !paused`）：默认 spinner；hover → ✕ 取消图标（移出恢复）；点击 → `/pause-cancel` 并清本地态。
- 1 秒防连击缓冲：点击暂停后 `setTimeout(1000)` 内取消点击被忽略，hover 图标降不透明度（`dsh-pause-btn-not-ready`）提示未就绪；计时随卸载/重新点击清理重置。
- 竞态：取消与暂停达成同时发生时，`pauseCancel()` 变 no-op（latch 已消费），UI 按投影显示继续，无副作用。

## 边界情况

- **排干中停止**：本轮 abort（abort 优先），latch 存活、转圈继续；下一条消息在边界暂停（测试 F）。
- **纯文本回合**：没有步骤边界 → 轮次自然结束，latch 继续等待；下一次出现工具步骤的边界才暂停（测试 D）——即"等待到可暂停时再暂停"。
- **暂停中排队消息**：消息留在 inbox（持久化 splice），继续时被认领（测试 G）。
- **排干中崩溃**：turn 无 `turn/end` → 重启时 crash-repair 补 `interrupted` 闭包，不提供继续；先等转圈完成再关机。
- **挂起的审批/提问**：阻塞当前 step，排干等待其完成（答复、停止或取消暂停解除）。
- **后台 jobs**：脱离 turn，不受影响（自有 session 持久化）。
- **插件内存变量**：跨重启状态在 DSH 中统一以「会话事件 / 存储域」为媒介；本方案持久化完整执行状态，不序列化任意插件闭包内存（与 DSH 整体设计一致）。
