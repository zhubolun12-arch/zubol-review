# T433-B · 集成轮第三刀验收材料（startTask 创建路径过持久化门——GPT 集成验收唯一 P1+历轮补修回归）

{fp}

## 0. 版本指纹（防缓存——先核对再读；提交号从 git HEAD 实时提取，全文唯一；stat 一律标注参照基线——守则 46）

- 本文对应提交 **`ba09704`**（集成轮第三刀；基线=`5bacb8c` 集成第二刀；**完整提交链**：`ba09704`←`5bacb8c`（集成第二刀）←`ed95a42`（集成第一刀）←`fae0820`（W2.3 最终验收通过版）←`d03c75d`←`aac242d`←`7147915`（W2.2 最终验收通过版）←`e9e7240`←`a685dc5`（W2.1 六轮通过版）←`96843a7`←`b07a556`←`b28e73b`←`66cea94`←`b438c95`）；**本轮改动范围（单提交 stat 相对父提交）**：2 文件 +56/-0（src/task/orchestrator.ts startTask 门/tests/submissionIntegration.test.ts 接线⑤）
- **各文件测试例数**：submissionIntegration（接线⑤新增）=**4 例**/submissionRuntimeHost=**36 例**（零改动）/submissionRuntimeArchitecture=**4 例**（零改动）/submissionStore=**34 例**（零改动）；能力模块 submissionRuntimeLifecycle = **532 行（零改动）**、业务面 submissionRuntimeHost = **100 行（零改动）**
- **Store 改动申报**：W1 冻结协议零改动（静态断言钉死 BEGIN IMMEDIATE/identity-immutable 触发器在位）
- 新版本化路径（CDN 缓存前车之鉴）


## 1. 第三刀闭合对照（GPT 集成验收唯一 P1+历轮补修回归声明）

| GPT 指令 | 第三刀落地 | 验收测试 |
|---|---|---|
| P1 startTask 创建路径过持久化门 | `startTask()` 的 `#withSession` 闭包内、`assertRunIdUnused` 之后、**暂停旧 active Task 之前**插入 `taskPersistenceGate?.()`（GPT 指令顺序第 5 步在第 6 步前——持久化不可用时旧 Task 不被改成 paused、新 Task 不创建）；与 adoptFromRun 同一约束同一注入点 | 接线⑤（独立 cwd 隔离：真装配 ready 态 startTask 建旧 Task→真实 busy→degraded→startTask 拒 `scheduler start refused`+**旧 Task 状态门拒前后不变**+**TaskStore 仍 1 个=无新 Task**+宿主 recover→ready） |
| 历轮补修回归（第二刀五项全过声明） | mkdirSync 降级保护/真实 degraded recover/构造·启动语义区分/endSession finally/门移位——**零改动原样保留**（静态断言钉死：mkdirSync 在 try 内/finally/白名单门/epoch fencing 等） | 接线①②③+架构测试回归绿 |

**历轮红线回归确认**：Store diff=0；业务面/能力模块 diff=0（本轮仅 orchestrator 门+测试）；SQLite Schema/BEGIN IMMEDIATE/identity·events immutable/三方身份锚/epoch fencing 零改动；无 JSONL；不提前接入 W3。

## 2. 环境性 fail 申报（A-B 三连对照实证）

全量回归中 brain.test 帧等待用例（T-402/T-432 类）当前机器环境**必挂**——**git stash A-B 三连对照实证**：fae0820 无改动基线同样三连挂（基线与补修版随机/一致轮换）——属环境回归，与集成接线无关。全部逻辑测试（Host 36/架构 4/Store 34/集成 4/taskStrategy/taskOrchestrator 等）单文件全绿。本轮全量数字如实申报为 919/1（（环境性申报：1 个 fail 全部为 brain.test 帧等待用例——fae0820 无改动基线经 git stash A-B 三连对照同样必挂，属当前机器环境回归，与集成接线无关；全部逻辑测试单文件全绿））。

## 3. 实施守则增补（集成第三刀踩坑，续 49-51 编号）

52. **同一约束的多个入口必须逐点接线**——新建 Task 的入口=adoptFromRun+startTask 两条，只接一条=约束未完整闭合（GPT 集成验收 P1 的直接成因）；新增门时先 grep 全部同语义入口
53. **TaskStore 目录按 sessionDirFor(cwd) 共享**——测试间 task.json 残留会跨用例污染（接线⑤ 首跑撞上接线① 的 active Task）；集成测试用独立 cwd 隔离

## 4. 接线源码全文

### src/bootstrap.ts（全文）

```ts
import { randomUUID } from 'node:crypto';
// bootstrap.ts — 装配工厂（T-402，方案 §31.1）：REPL / -p / serve 大脑三方共用的运行时组装。
// 从 index.ts main() 机械抽取；CLI 解析、AskGate TTY 接线、REPL 回调、打印模式留在调用方。
import { mkdirSync } from 'node:fs';
import { join } from 'node:path';
import { bashTool } from './tools/bash';
import { readTool } from './tools/read';
import { writeTool } from './tools/write';
import { editTool } from './tools/edit';
import { grepTool } from './tools/grepTool';
import { globTool } from './tools/globTool';
import { listTool } from './tools/listTool';
import { todoTool } from './tools/todoTool';
import { evidenceTool } from './tools/evidenceTool';
import { EvidenceStore } from './evidence/store';
import { taskTool } from './tools/taskTool';
import { TaskOrchestrator } from './task/orchestrator';
import { createTaskControlPort } from './task/port';
import { makeCodeTool } from './tools/codeTool';
import type { ToolContext } from './tools/registry';
import { Agent } from './agent/loop';
import type { Tool } from './tools/registry';
import { DefaultToolExecutor, type AskHandler } from './runtime/toolExecutor';
import { ReadTracker } from './runtime/readTracker';
import { BgTaskManager } from './runtime/bgTasks';
import { DefaultContextEngine } from './context/engine';
import { JsonlSession, sessionDirFor } from './session/jsonl';
import { CheckpointManager } from './session/checkpoint';
import { loadSettings } from './settings';
import { SettingsPolicy } from './permission/engine';
import type { PermissionMode } from './permission/policy';
import { createBoundaryGate } from './permission/boundary';
import { LlmAutoClassifier } from './permission/autoClassifier';
import { createHookManager } from './hooks/manager';
import { startMcpTools, type McpStartResult } from './mcp/registry';
import { loadSkills, type Skill } from './skills';
import { loadAgents } from './agents/defs';
import { createAgentTool } from './agents/runner';
import { createSkillGate } from './skillGate';
import { WECHAT_REPLY_TOOL, withReplyPrefix } from './channel/wechat';
import { dataRoot } from './paths';
import { createSubmissionRuntimeHostComponents } from '../desktop/shared/submissionRuntimeLifecycle';
import type { SubmissionRuntimeHostComponents } from '../desktop/shared/submissionRuntimeHost';
import { PersistenceUnavailableError, RuntimeWriteGuard } from '../desktop/shared/submissionRuntimeHost';
import type { SubmissionPersistenceBusinessView } from '../desktop/shared/submissionRuntimeHost';
import { createProfileProvider, resolveProfile, type ProfileConfig, type LoadedProfiles } from './config';
import type { AgentEvent } from './domain/events';

export interface AssemblyOptions {
  cwd: string;
  loaded: LoadedProfiles;
  currentName: string;
  currentProfile: ProfileConfig;
  mode: PermissionMode;
  /** 调用方已 loadSettings 的结果（模式解析在装配前，避免双读漂移） */
  settings: ReturnType<typeof loadSettings>;
  /** 外部已解好的会话（--resume/--fork）；缺省新建 */
  session?: JsonlSession;
  /** 权限确认处理器：REPL=gate.ask / -p=printAskDeny / serve=WS 往返（§31.1） */
  onAsk: AskHandler;
  /** Agent 事件出口（REPL/-p=printEvent 可后期换、serve=hub.broadcastEvent） */
  onEvent: (e: AgentEvent) => void;
  /** serve 多会话共享一份 MCP（server 是进程不随会话翻倍）；缺省=自启，endSession 杀树 */
  sharedMcp?: McpStartResult;
  /** MCP 主动通知接收方（REPL 的微信渠道挂钩，§24.2） */
  mcpNotifications?: { onNotification: (server: string, method: string, params: unknown) => void };
  /** 后台任务（§26 口径：仅交互 REPL 装配） */
  withBgTasks?: boolean;
  /** 诊断行出口（MCP notes / SessionStart 提示）；缺省 console.log */
  onNotice?: (line: string) => void;
  /** T421：自动续跑调度开关（缺省关）。宿主接入占用与中断路由后由装配开启；测试装配显式传 true */
  autoResume?: boolean;
  /** T433 集成轮：Submission 持久化数据目录（缺省 <dataRoot>/submission）；测试注入临时目录 */
  submissionDataDir?: string;
}

/** T433：持久化不可用时的降级 businessView（恒 unavailable——rev2 §5.3：持久化门只挡 task 面，普通对话继续）。
 *  宿主装配层的防御替身：构造/启动失败时保证 Assembly 仍可建成，task 面经门禁全部拒绝。 */
function unavailableBusinessView(): SubmissionPersistenceBusinessView {
  const guard = new RuntimeWriteGuard(() => 'unavailable');
  const refuse = (): never => { throw new PersistenceUnavailableError('submission persistence unavailable (degraded assembly)'); };
  return Object.freeze({
    get state() { return 'unavailable' as const; },
    writeGuard: guard,
    waitUntilReady: async () => refuse(),
    getProjection: () => refuse(),
    recordInitial: () => refuse(),
    transition: () => refuse(),
  });
}

export interface Assembly {
  agent: Agent;
  session: JsonlSession;
  executor: DefaultToolExecutor;
  policy: SettingsPolicy;
  settings: ReturnType<typeof loadSettings>;
  skills: Skill[];
  engine: DefaultContextEngine;
  hooks: ReturnType<typeof createHookManager>;
  mcp: McpStartResult;
  loaded: LoadedProfiles;
  checkpoints: CheckpointManager;
  readTracker: ReadTracker;
  bgManager: BgTaskManager | undefined;
  /** T421：任务协议（recoverOnBoot/applyBootRecovery/手动续跑/自动续跑调度/事件观察） */
  taskOrchestrator: TaskOrchestrator;
  /** T433 集成轮：Submission 持久化宿主（工厂唯一入口接线）。
   *  ⛔ 边界（W2.2 验收硬约束③）：businessView 供 task 面使用（不含恢复能力）；lifecycle（recover/close）=宿主装配层独占的生命周期管理器句柄——
   *  不得传给 agent 工具面/普通业务模块；组件对象（host/recovery 原引用）不出本对象。 */
  submission: {
    businessView: SubmissionPersistenceBusinessView;
    epoch: string;
    lifecycle: { recover(): Promise<void>; close(): void };
  };
  /** 档位切换（校验+重建 provider+注入；REPL registry 与 serve switch_model 帧共用）。未知档位 throw */
  switchModel(name: string): string;
  /** SessionEnd hook + 自启 MCP 杀树 + bg 清场（共享 MCP 时跳过杀树，由宿主统一杀）。幂等 */
  endSession(): Promise<void>;
  /** /scan 与 scan 帧共用：重扫 + 刷新本 agent 系统提示词，返回条目数 */
  rescanSystem(): number;
  get currentName(): string;
  get currentProfile(): ProfileConfig;
}

export async function createAssembly(opts: AssemblyOptions): Promise<Assembly> {
  const { cwd, loaded, onAsk, onEvent } = opts;
  const mode = opts.mode;
  let currentName = opts.currentName;
  let currentProfile = opts.currentProfile;
  const notice = opts.onNotice ?? ((line: string) => console.log(line));
  const provider = createProfileProvider(currentProfile);

  const skills = loadSkills(cwd);
  const tools: Tool[] = [bashTool, readTool, writeTool, editTool, grepTool, globTool, listTool, todoTool];

  const settings = opts.settings;
  const policy = new SettingsPolicy({ deny: settings.deny, ask: settings.ask, allow: settings.allow }, mode);

  // §16（T-202）MCP：配置即授权启动；单个失败不拖垮（摘除+notes）。T-304：通知=渠道消息入口。
  const mcp = opts.sharedMcp ?? await startMcpTools(settings.mcp, cwd, opts.mcpNotifications);
  const ownsMcp = opts.sharedMcp === undefined;
  for (const n of mcp.notes) notice(`ⓘ ${n}`);
  tools.push(...mcp.tools);
  // T-304（用户定稿 2026-09-07）：zubol 微信出站统一带「zubol：」前缀（机械改写，不依赖提示词自觉）
  const replyIdx = tools.findIndex((t) => t.name === WECHAT_REPLY_TOOL);
  if (replyIdx >= 0) tools[replyIdx] = withReplyPrefix(tools[replyIdx]!);

  const session = opts.session ?? JsonlSession.create(cwd, currentProfile.model);
  const evidence = EvidenceStore.open(session); // 长任务改造③：证据库（落盘会话=<id>.evidence.jsonl）
  tools.push(evidenceTool);
  const checkpoints = new CheckpointManager(session, cwd, join(sessionDirFor(cwd), 'checkpoints', session.id));
  const readTracker = new ReadTracker(); // T-110「编辑前必读」：进程生命周期内有效
  const boundary = createBoundaryGate(settings.security ?? {});
  const hooks = createHookManager(settings.hooks, { sessionId: session.id, cwd });
  const skillGate = createSkillGate(skills);
  const agentDefs = loadAgents(cwd);
  const autoClassifier = mode === 'auto' ? new LlmAutoClassifier(() => agent.provider) : undefined;
  const agentTool = createAgentTool(agentDefs, {
    tools,
    parentCwd: opts.cwd, // 同一数组引用；runner 对子清单按白名单过滤并剔除 agent 本身（禁递归）
    budget: settings.subagentBudget, // 三级预算覆盖（settings.subagentBudget，缺省走 DEFAULT）
    evidence, // 证据库共享：子代理 read/grep 与摘要入库，主对话 evidence 工具可查
    policy,
    mode,
    onAsk,
    boundary,
    hooks,
    mainProvider: () => agent.provider, // 读主 agent 当前 provider——切档自动跟随
    modelProvider: (name) => {
      try {
        return createProfileProvider(resolveProfile(loaded, name));
      } catch {
        return undefined; // 未知档位回退主档位
      }
    },
    onBeforeWrite: (absPath) => checkpoints.snapshotFile(absPath),
    onEvent: (e) => onEvent(e), // 子代理进度冒泡（agent:名>工具 形式）
  });
  tools.push(agentTool);
  const bgManager = opts.withBgTasks === true ? new BgTaskManager(join(dataRoot(), 'tasks')) : undefined;
  const executor = new DefaultToolExecutor({
    tools,
    policy,
    mode,
    denyInsteadOfPrompting: settings.denyInsteadOfPrompting === true,
    hooks,
    onAsk,
    // §13（T-105）：write/edit 放行后、执行前快照目标文件（快照失败不阻断）
    onBeforeWrite: (absPath) => checkpoints.snapshotFile(absPath),
    readTracker,
    boundary,
    skillGate,
    autoClassifier,
    bgTasks: bgManager,
  });
  // T-414 Code Mode（opt-in）：真实 Run/ToolCall/取消信号/熔断闸门经 parentCtx 继承（三审 P0）
  if (settings.codeModeEnabled === true) {
    const codeT = makeCodeTool({
      callTool: async (name, args, parentCtx) => {
        const run = parentCtx.run;
        if (run === undefined) throw new Error('Code Mode 子调用缺少真实 Run');
        if (parentCtx.signal?.aborted) throw new Error('Code Mode 子调用已取消');
        const childCall = { id: randomUUID(), name, arguments: JSON.stringify(args) };
        // C4 共享闸门：子调用进 executor 前先查
        const guard = parentCtx.executionGuard;
        const blocked = guard?.check(childCall) ?? null;
        if (blocked !== null) {
          guard?.record(childCall, true);
          throw new Error(blocked);
        }
        let r;
        try {
          r = await executor.execute(childCall, { ...parentCtx, executionMode: 'code' }, run, parentCtx.signal);
        } catch (e) {
          guard?.record(childCall, true);
          throw e;
        }
        guard?.record(childCall, r.isError);
        if (r.isError) throw new Error(r.content);
        return r.content;
      },
      toolDefs: () => executor.toolDefs().filter((t) => !['code', 'agent', 'todo'].includes(t.name)).map((t) => ({ name: t.name, description: t.description, parameters: t.parameters as Record<string, unknown> })),
      emit: onEvent,
    });
    tools.push(codeT);
  }

  const engine = new DefaultContextEngine(cwd, skills, agentDefs);

  // T433 集成轮：Submission 持久化宿主接线（经 submissionRuntimeLifecycle 唯一工厂——构造器私有+gate 锁，业务面无法自建）。
  // 启动失败不炸会话（W2-06/rev2 §5.3）：持久化门只挡 task 面，普通对话继续；降级 businessView 恒 unavailable。
  const submissionEpoch = randomUUID();
  const submissionDir = opts.submissionDataDir ?? join(dataRoot(), 'submission');
  let submissionComponents: SubmissionRuntimeHostComponents | undefined;
  try {
    // 目录创建与 Host 构造同在降级保护内（GPT 集成验收 P1：目录失败不炸会话——父路径为文件/无权限/只读盘等均降级）
    mkdirSync(submissionDir, { recursive: true });
    submissionComponents = createSubmissionRuntimeHostComponents({ dbPath: join(submissionDir, 'submission.db'), epoch: submissionEpoch });
  } catch (cause) {
    notice(`ⓘ submission persistence unavailable: ${(cause as Error).message}（task 面持久化门拒绝；对话不受影响；宿主需重新装配以恢复）`);
  }
  if (submissionComponents !== undefined) {
    // 验证链后台推进（不阻塞装配——W2-06：启动失败不进 ready，task 面门随非 ready 自然拒绝；普通对话继续）。
    // 降级语义区分（GPT 集成验收：构造失败=恒 unavailable 替身须重装配；启动失败=原 Host 进入 degraded/recovering，
    // 业务写门拒绝但 lifecycle.recover 仍可显式恢复——Host 实例与恢复能力保留，不换替身）。
    void submissionComponents.host.start().catch((cause) => {
      notice(`ⓘ submission persistence start failed: ${(cause as Error).message}（task 面持久化门拒绝；宿主可经 submission.lifecycle.recover 显式恢复）`);
    });
  }
  // 生效视图：宿主可用=真 businessView（state 随状态机实时变化）；不可用=降级替身（恒 unavailable）
  const submissionView = (): SubmissionPersistenceBusinessView => submissionComponents?.host.businessView ?? unavailableBusinessView();

  // T421：任务协议——Orchestrator 晚绑定 Agent（onEvent 环）。
  // autoResume：宿主（brain / REPL）接入占用与中断路由之前保持关闭（B3 验收通过后才在装配处开启）
  const taskOrch = new TaskOrchestrator({
    session,
    taskSettings: settings.task,
    onEvent: (e) => onEvent(e),
    autoResume: opts.autoResume === true,
    // T433 集成轮：task.* 新 Submission 受理门（§6 矩阵「task.* 新 Submission」行——非 ready 全拒；调度器门=真正执行写入/受理的位置检查）
    taskPersistenceGate: () => submissionView().writeGuard.assertReadyForScheduler(),
  });
  const taskPort = createTaskControlPort(taskOrch);
  tools.push(taskTool);

  // §14（T-201）SessionStart：启动/resume 各一次；stdout 注入上下文拼到系统提示词尾部
  let systemText = engine.buildSystem();
  if (hooks.enabled) {
    const ss = await hooks.runSessionStart();
    if (ss.systemMessage !== undefined) notice(`ⓘ hook：${ss.systemMessage}`);
    if (ss.context !== undefined && ss.context !== '') {
      systemText = `${systemText}\n\n<hook-context session-start>\n${ss.context}\n</hook-context>`;
    }
  }

  const agent = new Agent({
    cwd: opts.cwd,
    provider,
    executor,
    session,
    system: systemText,
    onEvent: (e) => { taskOrch.observe(e); onEvent(e); }, // T421：副作用采集+Run 收尾观察
    checkpoints, // §13：每条用户提示开一个回滚点
    maxContextTokens: currentProfile.maxContextTokens, // §9.3：≥70% 警告 / ≥85% 自动压缩
    // T-417：run 间空闲压缩（settings.idleCompact 块；undefined=Agent 侧缺省 0=关 / 200K）
    idleCompactAfterMs: settings.idleCompact?.afterMs,
    idleCompactMinTokens: settings.idleCompact?.minTokens,
    hooks, // §14：UserPromptSubmit / Stop 在循环层，Pre/PostToolUse 在 executor 层
    evidence, // 长任务改造③：主 Agent 采集 read/grep（actor=main）
    taskPort, // T421：task 工具经窄接口触达 Orchestrator
  });
  taskOrch.bindAgent(agent);

  let sessionEnded = false;

  return {
    agent,
    session,
    executor,
    policy,
    settings,
    skills,
    engine,
    hooks,
    mcp,
    loaded,
    checkpoints,
    taskOrchestrator: taskOrch, // T421：brain/CLI 消费（recoverOnBoot/手动续跑；Commit B 接调度）
    submission: {
      get businessView() { return submissionView(); },
      epoch: submissionEpoch,
      lifecycle: {
        // 宿主显式恢复（W2.3 T9 的工厂形态）：恢复控制器重跑全链（reopen→裁决→一致性→epoch→ready）；构造失败=无 Host 可恢复
        recover: async () => {
          if (submissionComponents === undefined) throw new PersistenceUnavailableError('submission host was not constructed (degraded assembly) — lifecycle manager must provision a new database and re-assemble');
          await submissionComponents.recovery.recover();
        },
        close: () => { try { submissionComponents?.host.close(); } catch { /* 幂等 */ } },
      },
    },
    readTracker,
    bgManager,
    switchModel(name: string): string {
      const profile = resolveProfile(loaded, name); // 不存在/不完整 → throw
      agent.setProvider(createProfileProvider(profile));
      if (profile.maxContextTokens !== undefined) agent.setMaxContextTokens(profile.maxContextTokens);
      currentName = name;
      currentProfile = profile;
      return `「${name}」 ${describeProfile(profile)}`;
    },
    async endSession(): Promise<void> {
      if (sessionEnded) return;
      sessionEnded = true;
      try {
        await taskOrch.beginShutdown(); // 续跑收敛：先让在途 Run 回卷，再拆 hook / MCP
        await hooks.runSessionEnd();
        if (ownsMcp) for (const c of mcp.clients) c.shutdown(); // §16：MCP 不留孤儿进程（杀树）
        bgManager?.killAll(); // §26：后台任务随宿主共存亡
      } finally {
        submissionComponents?.host.close(); // T433：异常路径也保证 Host 关闭（幂等；GPT 集成验收 P2——收敛抛错不吞 close）
      }
    },
    rescanSystem(): number {
      const n = engine.rescan();
      agent.setSystem(engine.buildSystem());
      return n;
    },
    get currentName(): string {
      return currentName;
    },
    get currentProfile(): ProfileConfig {
      return currentProfile;
    },
  };
}

export function maskKey(key: string): string {
  return key.length <= 8 ? '***' : `${key.slice(0, 4)}****${key.slice(-4)}`;
}

/** 档位描述：字段可能缺失（档位允许不完整，启用时才校验），逐项兜底 */
export function describeProfile(p: { provider?: string; model?: string; baseUrl?: string; apiKey?: string }): string {
  return `provider=${p.provider ?? '?'}  model=${p.model ?? '?'}  ${p.baseUrl ?? '?'}  key=${p.apiKey ? maskKey(p.apiKey) : '未配置'}`;
}

```

### src/task/orchestrator.ts（全文）

```ts
// task/orchestrator.ts — T421 TaskOrchestrator（Commit A：基础设施，设计稿 v4.2.2/v4.2.3；Commit B：自动续跑调度）。
// 职责边界：session mutex 只护元数据短临界区（绝不跨 Run——五审 P1-4）；task mutex 护 task.json
// 单写者；Run 执行零持锁（并发由 Agent.runActive 天然拒绝）。锁序恒 session→task，反向禁止。
// 续跑循环 #driveLoop 是本会话唯一自动启动 Run 的入口；完成提交只经 finalizeRun。
import { randomUUID } from 'node:crypto';
import { readFileSync } from 'node:fs';
import { join } from 'node:path';
import type { Agent } from '../agent/loop';
import type { AgentEvent } from '../domain/events';
import type { RunOutcome, RunTermination } from '../domain/types';
import type { CheckedAppend, JsonlSession, TerminalAppendResult } from '../session/jsonl';
import { hostBootId } from '../runtime/hostBootId';
import {
  TASK_CAPS, cap, resumePolicyFor,
  type TaskState, type TaskCheckpoint, type RunRecord, type ResumeState, type TodoItem, type TaskStepState,
  type PendingTaskOperation, type TaskSideEffect, type EvidenceRef, type TaskResult, type RecoveryAck,
} from './task';
import { TaskStore } from './store';
import { autoResumeCandidate } from './rules';

/** 启动租约（内存态；running 由 run.started 确认，持久化事实归 transcript） */
interface ActiveRunLease {
  runId: string;
  resumeId: string;
  owner: string;
  phase: 'reserved' | 'prepared' | 'starting' | 'running';
  createdAt: number;
  taskId?: string;
  /** prepared run_record 的 seq（启动失败处置与关停兜底的证据锚点） */
  preparedSeq?: number;
}

/** 一次 resumeTask 登记之前的授权状态：checkpoint 的授权、待核验标记、确认记录。启动撤销时原样换回 */
interface ResumeRegistration {
  resume: ResumeState;
  recoveryState: TaskState['recoveryState'];
  recoveryAcks: RecoveryAck[] | undefined;
}

export interface OrchestratorDeps {
  session: JsonlSession;
  /** settings.task；缺省 maxAutoResumes=3、resumeDelayMs=0、maxTurns=60（T-432 A：任务 Run 的 Loop 轮次预算） */
  taskSettings?: { maxAutoResumes?: number; resumeDelayMs?: number; maxTurns?: number };
  /** T433 集成轮：task.* 新 Submission 受理门（宿主注入；抛错=拒。缺省=无门，兼容独立单测） */
  taskPersistenceGate?: () => void;
  /** 自动续跑调度开关（缺省关；宿主接入占用与中断路由后由装配开启） */
  autoResume?: boolean;
  /** 关停收敛等待在途 Run 回卷的上限（ms），缺省 3000 */
  shutdownGraceMs?: number;
  onEvent?: (e: AgentEvent) => void;
}

/** transcript 里一条 Run 生命周期记录（run_record 行） */
interface RunRecordLine {
  seq: number;
  payload: {
    phase: string;
    runId: string;
    resumeId?: string;
    termination?: RunTermination;
    finishedAt?: number;
    turns?: number;
    usage?: { inputTokens: number; outputTokens: number };
  };
}

/** 续跑循环对宿主的占用状态。runId 有值 = 有真实 Run 在跑；空隙期只有 active，不借用任何 ID */
export interface TaskLoopActivity {
  taskId: string;
  active: boolean;
  runId?: string;
  /** 已启动的续跑序号（1 起；尚未续跑为 0） */
  attempt: number;
  max: number;
}

export interface TaskRecoveryReport {
  taskId: string;
  action: 'may-start' | 'verify-required' | 'manual-only' | 'backfill' | 'incompatible';
  detail: string;
}

/** Task 的只读快照（宿主 task.status 用）：生命周期 + 授权现状，不含恢复上下文与证据 */
export interface TaskSnapshot {
  taskId: string;
  status: TaskState['status'];
  goal: string;
  createdAt: number;
  /** 是否为会话当前活动 Task */
  active: boolean;
  recoveryState?: TaskState['recoveryState'];
  budget: TaskState['budget'];
  runs: Array<Pick<RunRecord, 'runId' | 'kind' | 'entry' | 'status' | 'termination'>>;
  lastCheckpoint?: { runId: string; termination: RunTermination; savedAt: number; resume: ResumeState };
}

const VERIFY_TEXT = '原 Run 非正常终止，可能存在尚未登记的工具副作用；现有记录不能证明哪些操作已成功——恢复前先核验相关文件/外部系统，不得仅因副作用日志为空就重放写操作。';

/** 把 Promise 映射为 never：用于锁临界区的回调签名——async 回调在类型层就是编译错误 */
export type SyncValue<T> = T extends PromiseLike<unknown> ? never : T;

/** 关停收敛的总预算（ms）：等待在途 Run 回卷 + 兜底与失效写入，共用一个绝对截止时间。
 *  宿主强杀期限更短（桌面壳 EOF 后 10s），余量留给 SessionEnd hook 与 MCP 清理。 */
const DEFAULT_SHUTDOWN_GRACE_MS = 3000;
/** 预算尾部预留给兜底与失效写入的那一段（ms） */
const SHUTDOWN_WRITE_RESERVE_MS = 500;

export class TaskOrchestrator {
  readonly #store: TaskStore;
  #activeTaskId: string | undefined;
  /** 当前在跑的 Run（observe 的 run.started 置位；副作用记录按它归属） */
  #currentRunId: string | undefined;
  #lease: ActiveRunLease | undefined;
  #agent: Agent | undefined; // 晚绑定（bootstrap 里 Agent 构造后才接：onEvent 环）
  readonly #mutex = { session: Promise.resolve(), tasks: new Map<string, Promise<void>>() };
  /** 正在执行临界区的 task（同步取锁的判据） */
  readonly #taskBodies = new Set<string>();
  #loopActive = false;
  #cancelRequested = false;
  #shuttingDown = false;
  #shutdownPromise: Promise<void> | undefined;
  /** boot 恢复的动作面：每个会话生命周期只执行一次（并发或重复调用共用同一个 Promise） */
  #bootApplied: Promise<void> | undefined;
  /** boot 动作面在途且未落定。落定 = 续接的 Run 已登记，或已判定本次不续接；落定前不受理新的启动 */
  #bootPending = false;
  #bootCommit: Promise<void> = Promise.resolve();
  #bootCommitResolve: (() => void) | undefined;
  /** 在途收尾，按 runId 归档，完成即删 */
  readonly #finalizing = new Map<string, Promise<void>>();
  /** 静默等待者（租约已清 ∧ 循环未活跃 ∧ 无在途收尾） */
  readonly #quiescentWaiters = new Set<() => void>();
  #delayResolve: (() => void) | undefined;
  #activity: TaskLoopActivity | undefined;
  readonly #activityListeners = new Set<(a: TaskLoopActivity | undefined) => void>();

  constructor(private readonly deps: OrchestratorDeps) {
    this.#store = new TaskStore(deps.session.sessionDir);
  }

  /** bootstrap 在 Agent 构造后回接：观察 Run 终态；挂 Run 执行前屏障（接管失效落盘 / 关停屏障） */
  bindAgent(agent: Agent): void {
    this.#agent = agent;
    agent.setBeforeRun((runId) => this.#beforeRun(runId));
  }

  /** session 级短临界区（元数据操作专用；严禁包含 Run 执行） */
  async #withSession<T>(fn: () => Promise<T> | T): Promise<T> {
    const prev = this.#mutex.session;
    let release!: () => void;
    this.#mutex.session = new Promise<void>((r) => { release = r; });
    await prev;
    try {
      return await fn();
    } finally {
      release();
    }
  }

  /** task mutex：临界区只允许同步函数。SyncValue 在类型层把 Promise 映射为 never——
   *  传 async 回调是编译错误，锁不跨 await 持有（第七轮 P2：兑现注释的类型承诺） */
  async #withTask<T>(taskId: string, fn: () => SyncValue<T>): Promise<T> {
    const prev = this.#mutex.tasks.get(taskId) ?? Promise.resolve();
    let release!: () => void;
    this.#mutex.tasks.set(taskId, new Promise<void>((r) => { release = r; }));
    await prev;
    this.#taskBodies.add(taskId);
    try {
      return fn() as T;
    } finally {
      this.#taskBodies.delete(taskId);
      release();
    }
  }

  /** 同步取锁：有临界区在执行就立即放弃，不排队（关停路径专用——关停的写入不等锁） */
  #withTaskNow<T>(taskId: string, fn: () => SyncValue<T>): { ok: true; value: T } | { ok: false } {
    if (this.#taskBodies.has(taskId)) return { ok: false };
    this.#taskBodies.add(taskId);
    try {
      return { ok: true, value: fn() as T };
    } finally {
      this.#taskBodies.delete(taskId);
    }
  }

  /** requestId 幂等：同一入口已用该 id 创建过 Run（首次请求已把它与任务状态一起落盘）→ 该 Task 的当前状态。
   *  只认同入口创建的 Run：收养来的、自动续跑的、别的入口的 runId 不算重复请求。 */
  #repeatedRequest(requestId: string | undefined, entry: 'start' | 'continue' | 'resume', onlyTaskId?: string): TaskResult | undefined {
    if (requestId === undefined) return undefined;
    for (const id of this.#store.listTaskIds()) {
      if (onlyTaskId !== undefined && id !== onlyTaskId) continue;
      const t = this.#loadOwn(id);
      if (t !== undefined && t.runs.some((x) => x.runId === requestId && x.entry === entry)) return { ...this.#resultOf(id), duplicate: true };
    }
    return undefined;
  }

  #newTaskId(): string {
    return `task-${randomUUID().slice(0, 8)}`;
  }

  #blankTask(taskId: string, goal: string): TaskState {
    return {
      version: 1, taskId, sessionId: this.deps.session.id,
      goal: cap(goal, TASK_CAPS.goal), createdAt: Date.now(),
      status: 'active', plan: [], steps: [],
      budget: { autoResumeCount: 0, maxAutoResumes: this.deps.taskSettings?.maxAutoResumes ?? 3 },
      runs: [], pendingOps: [], sideEffects: [], failureLog: [], resumeHistory: [],
    };
  }

  /** 查当前 active Task（按 sessionId 过滤——同目录多会话不串档；session 互斥内调用） */
  async #findActiveTaskId(): Promise<string | undefined> {
    for (const id of this.#store.listTaskIds()) {
      const r = this.#store.load(id, this.deps.session.id);
      if (r !== null && r.kind === 'ok' && r.state.sessionId === this.deps.session.id && r.state.status === 'active') {
        return id;
      }
    }
    return this.#activeTaskId;
  }

  /** 模型在当前 Run 内 begin（v4 §4 adoptFromRun：只建 Task 并归属指定 Run，绝不启动 Run——防递归） */
  async adoptFromRun(goal: string, runId: string): Promise<{ taskId: string }> {
    return this.#withSession(async () => {
      const current = await this.#findActiveTaskId();
      if (current !== undefined) {
        // 已有 active：continue 语义（四审表三行）——本次 begin 视为补充，不新建不 abandon（复用不过持久化门）
        this.#activeTaskId = current;
        return { taskId: current };
      }
      // T433 集成轮（GPT 验收修正：门=「新 Submission 创建门」非整个入口门）：无可复用 active Task、真正创建新 Task 前过门
      this.deps.taskPersistenceGate?.();
      const taskId = this.#newTaskId();
      const t = this.#blankTask(taskId, goal);
      t.runs.push({ runId, kind: 'initial', startedAt: Date.now(), status: 'prepared' });
      await this.#withTask(taskId, () => this.#store.save(t));
      this.#activeTaskId = taskId;
      return { taskId };
    });
  }

  /** 模型登记 complete/abandon（登记制：Run 收尾按矩阵提交；同类 supersede 单次原子写） */
  async registerOp(runId: string, op: 'complete' | 'abandon'): Promise<void> {
    const taskId = this.#activeTaskId;
    if (taskId === undefined) throw new Error('当前会话无活动 Task，无法登记任务操作');
    await this.#withTask(taskId, () => {
      const r = this.#store.load(taskId, this.deps.session.id);
      if (r === null || r.kind !== 'ok') throw new Error('Task 档不可用');
      const t = r.state;
      const ops = t.pendingOps
        .map((o) => (o.op === op && o.status === 'pending' ? { ...o, status: 'rejected' as const } : o)); // superseded（同一次原子写）
      ops.push({ operationId: `op-${randomUUID().slice(0, 8)}`, runId, op, status: 'pending', createdAt: Date.now() });
      t.pendingOps = ops.slice(-TASK_CAPS.pendingOps);
      this.#store.save(t);
    });
  }

  /** Agent 事件观察口（bootstrap 串接）：租约 running 确认 / 接管时停循环 / 副作用采集 / Run 收尾 */
  observe(e: AgentEvent): void {
    if (e.type === 'run.started') {
      this.#currentRunId = e.runId;
      if (this.#shuttingDown) this.#agent?.interrupt(); // 屏障之后仍冒头的 Run：立即中断
      if (this.#lease !== undefined && e.runId === this.#lease.runId) {
        this.#lease.phase = 'running'; // 进程内确认点（v4.2.1 §3.2：不是持久化证据）
      } else if (this.#loopActive) {
        this.requestCancel(); // 外部 Run 接管：循环若在空隙则停（授权失效已在执行前屏障落盘）
      }
      return;
    }
    if (e.type === 'tool.completed' || e.type === 'tool.failed') {
      const name = e.toolName ?? '';
      if (name === 'write' || name === 'edit' || name === 'bash') {
        void this.#recordSideEffect(name, e);
      }
    } else if (e.type === 'run.completed' || e.type === 'run.failed') {
      const oc = this.#agent?.lastOutcome;
      if (oc === undefined || oc.runId !== e.runId) return;
      // 外部 Run 的收尾期间占用保持：收尾可能触发循环接管，占用从 Run 结束连续到接管判定落定（finalizeRun 尾部交还）
      if (this.#activeTaskId !== undefined && this.deps.autoResume === true && (this.#lease === undefined || this.#lease.runId !== e.runId)) {
        this.#holdActivity(this.#activeTaskId);
      }
      const p = this.finalizeRun(oc).catch((err: unknown) => {
        this.deps.onEvent?.({ type: 'task.recovery', taskId: this.#activeTaskId ?? '', action: 'finalize-failed', detail: err instanceof Error ? err.message : String(err) });
      });
      this.#finalizing.set(e.runId, p);
      void p.finally(() => { this.#finalizing.delete(e.runId); this.#checkQuiescent(); });
    }
  }

  async #recordSideEffect(toolName: string, e: AgentEvent): Promise<void> {
    const taskId = this.#activeTaskId;
    if (taskId === undefined) return;
    const failed = e.type === 'tool.failed';
    const meta = (e as { metadata?: { errorClass?: string } }).metadata;
    const ec = meta?.errorClass;
    // 三分规则（v4.2.1 §6）：pre-flight 失败（param/permission）=failed；其余失败=unknown
    const status: TaskSideEffect['status'] = !failed ? 'succeeded' : ec === 'param' || ec === 'permission' ? 'failed' : 'unknown';
    await this.#withTask(taskId, () => {
      const r = this.#store.load(taskId, this.deps.session.id);
      if (r === null || r.kind !== 'ok') return;
      const t = r.state;
      t.sideEffects.push({
        id: `se-${randomUUID().slice(0, 8)}`,
        runId: this.#currentRunId ?? 'unknown', // 工具事件本身不带 runId：按当前在跑的 Run 归属
        tool: toolName,
        summary: cap((e as { preview?: string }).preview ?? '', TASK_CAPS.sideEffectSummary),
        status, ts: Date.now(),
      });
      this.#store.save(t);
    });
  }

  /** Run 收尾（提交门 + 状态迁移 + checkpoint）。外部 Run 新建的 checkpoint 触发自动续跑
   *  （opts.allowAuto=false 时不触发，boot 回填用）。外部 Run 的接管失效已在它的执行前屏障完成。
   *  外部 Run 收尾期间保持的占用（见 observe）在这里交还：循环已接管则是轮间空隙，否则释放。 */
  async finalizeRun(oc: RunOutcome, opts: { allowAuto?: boolean } = {}): Promise<void> {
    const foreign = this.#lease === undefined || this.#lease.runId !== oc.runId;
    const taskId = this.#activeTaskId;
    try {
      await this.#finalizeTaskRun(oc, opts);
    } finally {
      if (foreign && taskId !== undefined) this.#emitGapActivity(taskId);
    }
  }

  /** 事件在持久化成功之后才发（第八轮 P1）：临界区内只做状态变更并收集事件，save 成功后统一发送——
   *  save 抛错则事件不发、异常上抛（observe 转发 finalize-failed）。 */
  async #finalizeTaskRun(oc: RunOutcome, opts: { allowAuto?: boolean }): Promise<void> {
    const foreign = this.#lease === undefined || this.#lease.runId !== oc.runId;
    const taskId = this.#activeTaskId;
    if (taskId === undefined) return; // 普通 Run：无 Task（T1 语义）
    let fresh = false;
    const events: AgentEvent[] = [];
    await this.#withTask(taskId, () => {
      const r = this.#store.load(taskId, this.deps.session.id);
      if (r === null || r.kind !== 'ok') return;
      const t = r.state;
      // S5：本次续跑的 Run 已到终态 → 对应的 resume 收尾
      const cur = t.lastCheckpoint;
      if (cur !== undefined && cur.resume.startedRunId === oc.runId && cur.resume.status !== 'finished') {
        cur.resume.status = 'finished';
        cur.resume.finishedAt = Date.now();
        // 与收尾同一次原子写；按 resumeId 去重，回填重放不产生第二条
        if (!t.resumeHistory.some((h) => h.resumeId === cur.resume.resumeId)) {
          t.resumeHistory.push({
            resumeId: cur.resume.resumeId,
            runId: oc.runId,
            termination: oc.execution.termination,
            savedAt: cur.savedAt,
            result: oc.execution.termination === 'completed' ? 'completed' : oc.execution.termination === 'turns-exhausted' ? 'exhausted' : 'failed',
          });
        }
      }
      const rec = t.runs.find((x) => x.runId === oc.runId);
      if (rec !== undefined) {
        rec.status = oc.persistence.terminalRecordPersisted ? 'completed' : 'unknown';
        rec.termination = oc.execution.termination;
        rec.finishedAt = oc.execution.finishedAt;
      }
      // pendingOps 提交矩阵（v4.2.1 §3.1：complete 只由本 Run completed 提交；abandon 永不自动提交）
      for (const o of t.pendingOps) {
        if (o.status !== 'pending' || o.runId !== oc.runId) continue;
        if (o.op === 'complete' && oc.execution.termination === 'completed' && oc.persistence.terminalRecordPersisted && t.recoveryState === undefined) {
          o.status = 'committed';
        }
      }
      const term: RunTermination = oc.execution.termination;
      const committed = t.pendingOps.some((o) => o.status === 'committed' && o.op === 'complete');
      if (committed) {
        // T38：完成提交门 = complete 意图（本 Run 登记且提交矩阵放行：termination=completed + terminal 持久化 + 无待核验）
        t.status = 'completed';
        events.push({ type: 'task.completed', taskId });
      } else if (term === 'completed') {
        // T37（验收裁决）：Run 自然完成 ≠ Task 完成——无完成意图不闭环；
        // 归 paused（无在跑 Run、待续跑或显式完成），等 continueTask/task.complete/用户裁决
        t.status = 'paused';
        events.push({ type: 'task.paused', taskId, reason: 'run-completed-without-complete-intent' });
      } else if (term === 'turns-exhausted' || term === 'error' || term === 'user-cancel' || term === 'unknown') {
        const policy = resumePolicyFor(term, t.budget);
        if (policy === 'auto-authorized') {
          t.status = 'paused'; // Commit A：checkpoint 落盘等 Commit B 调度续跑
        } else if (term === 'turns-exhausted') {
          t.status = 'paused-exhausted';
        } else {
          t.status = 'paused';
          t.recoveryState = 'verify-required';
        }
        t.lastCheckpoint = this.#buildCheckpoint(t, oc, term);
        fresh = true;
        events.push({ type: 'task.checkpoint', taskId, termination: term });
      }
      this.#store.save(t);
    });
    for (const e of events) this.deps.onEvent?.(e); // save 成功后才发（P1-1：不留「通知已完成、实际未提交」的分裂）
    if (fresh && this.#shuttingDown) {
      // 关停后才到达的收尾：新建的 checkpoint 立即失效（关停终态：不留下可自动执行的授权）
      await this.#lapseStaleAuthorizations('runtime-shutdown');
    } else if (fresh && foreign && opts.allowAuto !== false) {
      this.#scheduleAutoResume(taskId);
    }
  }

  #buildCheckpoint(t: TaskState, oc: RunOutcome, term: RunTermination): TaskCheckpoint {
    const resume: ResumeState = {
      resumeId: `resume-${randomUUID().slice(0, 8)}`,
      authorization: 'automatic',
      status: 'prepared',
      createdAt: Date.now(),
    };
    const lastAssistant = this.#lastAssistantText();
    const plan: TodoItem[] = t.plan;
    const steps: TaskStepState[] = t.steps;
    const evidenceRefs: EvidenceRef[] = [];
    const digest = '';
    const resumeContext = [
      `[任务续跑] 目标：${t.goal}`,
      `上一轮终止：${term}`,
      `步骤状态：${plan.length > 0 ? plan.map((p) => `${p.status === 'completed' ? '✔' : p.status === 'in_progress' ? '◐（可能已部分执行，允许重复）' : '○'} ${p.content}`).join('；') : '（无计划）'}`,
      `上一轮结论（模型自报，仅供参照）：${cap(lastAssistant, 400)}`,
      // T-432 C（GPT 定稿 12-02）：续跑策略——置于低优先级线索（副作用）之前（截断安全位）；verify 警告保持最后不可挤掉
      `本轮为既有任务的继续执行，不是重新开始。\n请优先推进尚未完成的步骤，并利用上轮已经获得的结果。\n- 不要重新执行已经成功完成的采集和处理步骤，除非有明确的数据过期或结果失效理由。\n- 对上轮失败的数据源，不得在条件未变化时原样重复请求；应尝试有依据的替代入口、调整参数，或者标注失败及未核实状态。\n- 先检查已有结果是否足以支持阶段性结论。\n- 如果主要采集工作已经完成，应立即转入分析、交叉验证和最终产出，不要为了补齐所有边缘来源无限扩展采集范围。\n- 保留失败记录、数据来源和证据边界，不得将未获取的数据写成已核实事实。`,
      t.sideEffects.length > 0 ? `已观测副作用线索（不完整账本）：${t.sideEffects.slice(-10).map((s) => `${s.tool} ${s.status}`).join('、')}` : '',
      t.recoveryState !== undefined ? `警告：${VERIFY_TEXT}` : '',
    ].filter((s) => s !== '').join('\n');
    return {
      version: 1, taskId: t.taskId, runId: oc.runId, savedAt: Date.now(), termination: term,
      plan, steps,
      transcriptCursor: { lastSeq: this.deps.session.lastSeq, messageCount: this.deps.session.messages.length },
      resume,
      evidenceRefs, evidenceDigest: digest,
      lastAssistantText: cap(lastAssistant, TASK_CAPS.lastAssistantText),
      pendingActions: [], failureLog: t.failureLog, budgetState: t.budget,
      resumeContext: cap(resumeContext, TASK_CAPS.resumeContext),
    };
  }

  #lastAssistantText(): string {
    const msgs = this.deps.session.messages;
    for (let i = msgs.length - 1; i >= 0; i--) {
      const m = msgs[i];
      if (m !== undefined && m.role === 'assistant' && m.content.trim() !== '') return m.content.trim();
    }
    return '';
  }

  /** 用户取消：停自动恢复，Task 保留（paused；有副作用线索则 verify-required） */
  async cancelTask(): Promise<void> {
    const taskId = this.#activeTaskId;
    if (taskId === undefined) throw new Error('无活动 Task');
    this.requestCancel();
    await this.#withTask(taskId, () => {
      const r = this.#store.load(taskId, this.deps.session.id);
      if (r === null || r.kind !== 'ok') return;
      const t = r.state;
      t.status = 'paused';
      if (t.sideEffects.length > 0) t.recoveryState = 'verify-required';
      this.#store.save(t);
      this.#activeTaskId = undefined;
    });
  }

  /** 用户显式 abandon（v4.2 §4.2 两段式之门 A：无活动 Run 且无 verify-required 才直接提交）。
   *  taskId 缺省 = 会话当前活动 Task；给出时必须是本会话可读的 Task（宿主 task.abandon 用）。 */
  async abandonTask(taskId?: string): Promise<void> {
    const id = taskId ?? this.#activeTaskId;
    if (id === undefined) throw new Error('无活动 Task');
    if (taskId !== undefined && this.#loadOwn(taskId) === undefined) throw new Error(`Task 不属于当前会话或不可读：${taskId}`);
    if (this.#loopActive) {
      throw new Error('任务续跑中：先取消（task.cancel / interrupt）再 abandon（两段式核验门）');
    }
    if (this.#lease !== undefined && this.#lease.phase !== 'reserved') {
      throw new Error('存在进行中的 Run：先取消并等 Run 终态确认后再 abandon（两段式核验门）');
    }
    await this.#withTask(id, () => {
      const r = this.#store.load(id, this.deps.session.id);
      if (r === null || r.kind !== 'ok') return;
      const t = r.state;
      if (t.recoveryState === 'verify-required') {
        throw new Error('Task 处于待核验状态：先人工核验副作用再 abandon');
      }
      t.status = 'abandoned';
      t.pendingOps = t.pendingOps.map((o) => (o.status === 'pending' ? { ...o, status: 'rejected' as const } : o));
      this.#store.save(t);
      if (this.#activeTaskId === id) this.#activeTaskId = undefined;
    });
  }

  /** 外部入口：显式发起长任务（初始 Run；之后轮次耗尽按额度自动续跑）。旧 active → paused，绝不 abandon */
  async startTask(prompt: string, opts: { requestId?: string } = {}): Promise<TaskResult> {
    const runId = opts.requestId ?? `run-${randomUUID().slice(0, 8)}`;
    const repeated = this.#repeatedRequest(opts.requestId, 'start');
    if (repeated !== undefined) return repeated; // requestId 幂等：重试返回既有 Task 的当前状态，不重复建 Task / Run
    await this.#bootCommit; // task.* 入口不持 Agent 的并发锁：boot 动作面落定后再取租约（落定后若续接的 Run 持有租约，由下面的断言拒绝）
    let taskId: string;
    let claimed = false; // 本次调用是否已把会话的活动 Task 指针认领给新 Task
    try {
      taskId = await this.#withSession(async () => {
        this.#assertNotShuttingDown();
        this.#assertNoLease();
        this.#assertRunIdUnused(runId);
        // T433 集成轮（GPT 集成验收 P1：startTask 与 adoptFromRun 同为新建 Task 入口，不得绕过持久化门）：
        // 门在暂停旧 active Task 之前——持久化不可用时旧 Task 不被改成 paused、新 Task 不创建（GPT 指令顺序第 5 步在第 6 步前）
        this.deps.taskPersistenceGate?.();
        const cur = await this.#findActiveTaskId();
        if (cur !== undefined) {
          const r = this.#store.load(cur, this.deps.session.id);
          if (r?.kind === 'ok' && r.state.status === 'active') {
            r.state.status = 'paused';
            this.#store.save(r.state);
          }
        }
        const id = this.#newTaskId();
        const t = this.#blankTask(id, prompt);
        t.runs.push({ runId, kind: 'initial', entry: 'start', startedAt: Date.now(), status: 'prepared' });
        await this.#withTask(id, () => this.#store.save(t));
        this.#activeTaskId = id;
        claimed = true;
        this.#lease = { runId, resumeId: '', owner: 'startTask', phase: 'reserved', createdAt: Date.now(), taskId: id };
        // 接管失效失败 → 清租约再上抛（第八轮 P1-2：预约后异常不留死租约）
        try {
          await this.#lapseStaleAuthorizations('task-create');
        } catch (e) {
          await this.#clearLease(this.#lease);
          throw e;
        }
        return id;
      });
    } catch (e) {
      // 认领之后失败：本会话不再指向这个未完成的 Task。认领之前就被拒（校验未过）：指针原样不动——
      // 它可能指向别的 Task，而那个 Task 的 Run 正等着收尾时按它归属
      if (claimed) this.#activeTaskId = undefined;
      throw e;
    }
    await this.#executeLeasedRun(taskId, runId, prompt, '', prompt);
    return this.#afterLeasedRun(taskId);
  }

  /** 在已有 Task 上继续（新 Run；普通提示，非恢复消息） */
  async continueTask(taskId: string, prompt: string, opts: { requestId?: string } = {}): Promise<TaskResult> {
    const runId = opts.requestId ?? `run-${randomUUID().slice(0, 8)}`;
    const repeated = this.#repeatedRequest(opts.requestId, 'continue');
    if (repeated !== undefined) return repeated; // requestId 幂等
    await this.#bootCommit; // boot 动作面落定后再取租约
    await this.#withSession(() => {
      this.#assertNotShuttingDown();
      this.#assertNoLease();
      this.#assertRunIdUnused(runId);
      this.#lease = { runId, resumeId: '', owner: 'continueTask', phase: 'reserved', createdAt: Date.now(), taskId };
    });
    try {
      await this.#withTask(taskId, () => {
        const r = this.#store.load(taskId, this.deps.session.id);
        if (r === null || r.kind !== 'ok') throw new Error('Task 档不可用');
        this.#assertOwned(r.state, '继续');
        r.state.runs.push({ runId, kind: 'initial', entry: 'continue', startedAt: Date.now(), status: 'prepared' });
        this.#store.save(r.state);
        this.#activeTaskId = taskId;
      });
    } catch (e) {
      await this.#clearLease(this.#lease); // 校验未过不留预约
      throw e;
    }
    // 接管失效失败 → 清租约再上抛（第八轮 P1-2）
    try {
      await this.#lapseStaleAuthorizations('task-continue');
    } catch (e) {
      await this.#clearLease(this.#lease);
      throw e;
    }
    await this.#executeLeasedRun(taskId, runId, prompt, '', prompt);
    return this.#afterLeasedRun(taskId);
  }

  /** 手动续跑：新建 user-approved resume（不耗自动额度）。
   *  Task 处于 verify-required 时须带 acknowledgeRisk：表示用户接受「副作用尚未核实」的风险并授权继续。 */
  async resumeTask(taskId: string, opts: { acknowledgeRisk?: boolean; requestId?: string } = {}): Promise<TaskResult> {
    const runId = opts.requestId ?? `run-${randomUUID().slice(0, 8)}`;
    const resumeId = `rs-${randomUUID().slice(0, 8)}`;
    let context = '';
    // requestId 幂等：首次请求已把这个 runId 与任务状态一起落盘 → 返回当前状态，不重复创建 Run
    if (opts.requestId !== undefined && this.#loadOwn(taskId)?.runs.some((x) => x.runId === runId && x.entry === 'resume') === true) {
      return { ...this.#resultOf(taskId), duplicate: true };
    }
    let inFlight = false;
    await this.#bootCommit; // boot 动作面落定后再取租约
    await this.#withSession(() => {
      this.#assertNotShuttingDown();
      if (opts.requestId !== undefined && this.#lease?.runId === runId) { inFlight = true; return; } // 首次请求的 Run 仍在途
      this.#assertNoLease();
      this.#lease = { runId, resumeId, owner: 'resumeTask', phase: 'reserved', createdAt: Date.now(), taskId };
    });
    if (inFlight) return { ...this.#resultOf(taskId), duplicate: true };
    let prev: ResumeRegistration | undefined;
    try {
      await this.#withTask(taskId, () => {
        const r = this.#store.load(taskId, this.deps.session.id);
        if (r === null || r.kind !== 'ok') throw new Error('Task 档不可用');
        const t = r.state;
        this.#assertOwned(t, '续跑');
        if (opts.requestId !== undefined) this.#assertRunIdUnused(runId);
        const cp = t.lastCheckpoint;
        if (cp === undefined) throw new Error('Task 无检查点，无法续跑');
        if (t.recoveryState === 'incompatible-history') throw new Error('历史版本任务：走人工恢复流程');
        prev = { resume: cp.resume, recoveryState: t.recoveryState, recoveryAcks: t.recoveryAcks }; // 登记之前的状态；启动撤销时原样换回
        if (t.recoveryState === 'verify-required') {
          if (opts.acknowledgeRisk !== true) {
            throw new Error('Task 处于待核验状态：可能存在结果未知的副作用。确认接受该风险并继续，请带 acknowledgeRisk');
          }
          // 确认记录与状态清除同一次原子写（可追溯：时间、原 recoveryState、确认动作）
          const ack: RecoveryAck = { at: Date.now(), recoveryState: t.recoveryState, action: 'user-resume-acknowledged' };
          t.recoveryAcks = [...(t.recoveryAcks ?? []), ack].slice(-TASK_CAPS.recoveryAcks);
          t.recoveryState = undefined;
        }
        context = cp.resumeContext;
        cp.resume = { resumeId, authorization: 'user-approved', status: 'prepared', createdAt: Date.now(), startedRunId: runId };
        t.runs.push({ runId, kind: 'resume', entry: 'resume', startedAt: Date.now(), status: 'prepared' });
        this.#store.save(t);
        this.#activeTaskId = taskId;
      });
    } catch (e) {
      await this.#clearLease(this.#lease); // 校验未过不留预约
      throw e;
    }
    // S2 恢复消息幂等写（T14：同 resumeId 不重复入 transcript）。
    // S2 写失败 → 撤销本次登记（登记之前的授权与待核验状态原样换回、runs 条目移除）+ 清租约再上抛（第八轮 P1-2：不留死租约）。
    // 撤销是尽力而为：它自身的持久化失败不阻断租约释放，也不覆盖原始异常（第九轮 P1）。
    // 撤销没落盘时盘上保留本次授权登记（不伪装成已撤销）：该登记没有对应的 prepared 记录，
    // 不会被自动执行——boot 判待核验，下次接管时失效
    try {
      this.writeResumeMessage(resumeId, context);
    } catch (e) {
      try {
        await this.#withTask(taskId, () => {
          const r = this.#store.load(taskId, this.deps.session.id);
          if (r === null || r.kind !== 'ok') return;
          this.#undoResumeRegistration(r.state, runId, resumeId, prev);
          this.#store.save(r.state);
          this.#activeTaskId = undefined;
        });
      } catch (err) {
        this.deps.onEvent?.({ type: 'task.recovery', taskId, action: 'rollback-failed', detail: `续跑授权回滚未落盘（${err instanceof Error ? err.message : String(err)}）：盘上仍是本次授权登记，留待 boot 收敛或下次接管时失效` });
      } finally {
        await this.#clearLease(this.#lease);
      }
      throw e;
    }
    await this.#executeLeasedRun(taskId, runId, context, resumeId, context, { restore: prev });
    return this.#afterLeasedRun(taskId);
  }

  #assertNotShuttingDown(): void {
    if (this.#shuttingDown) throw new Error('运行时正在关停，拒绝启动新的任务 Run');
  }

  /** runId 唯一性（一个 runId 至多一条 prepared、至多一条 terminal）：预约前查重 */
  #assertRunIdUnused(runId: string): void {
    const rec = this.#runRecordsOf(runId);
    if (!rec.readable) throw new Error('transcript 不可读，无法确认 runId 唯一性');
    if (rec.preparedSeq !== undefined || rec.terminals > 0) throw new Error(`runId=${runId} 已被使用，拒绝复用`);
  }

  #assertNoLease(): void {
    if (this.#lease !== undefined) {
      throw new Error(`会话有进行中的启动流程（${this.#lease.runId}），拒绝并发启动`);
    }
  }

  /** 归属校验：同目录多会话共享 TaskStore，只允许操作本会话的 Task */
  #assertOwned(t: TaskState, action: string): void {
    if (t.sessionId !== this.deps.session.id) throw new Error(`Task 不属于当前会话，拒绝${action}`);
  }

  /** 恢复消息幂等写：全文件按 resumeId 查找（第七轮 P2：固定尾部窗口在长 Run 后会失明，
   *  同一 resumeId 会重复入列）。恢复消息量极少，按标记行过滤后开销可忽略。 */
  private writeResumeMessage(resumeId: string, content: string): void {
    try {
      const text = readFileSync(this.#transcriptPath(), 'utf8');
      for (const l of text.split('\n')) {
        if (!l.includes('"task-resume"')) continue;
        try {
          const rec = JSON.parse(l) as { payload?: { resumeId?: string } };
          if (rec.payload?.resumeId === resumeId) return; // 已写：跳过（T14）
        } catch { /* 坏行 */ }
      }
    } catch { /* 文件不可读：append 会真实暴露问题 */ }
    this.deps.session.append('message', { role: 'user', content, origin: 'task-resume', resumeId });
  }

  #transcriptPath(): string {
    return join(this.deps.session.sessionDir, `${this.deps.session.id}.jsonl`);
  }

  /** 租约执行流（reserved→prepared(持久化)→starting→running→释放）。
   *  opts.auto = 自动续跑步：prepared 在册后做 S3c 预约（resume→starting、runs 登记、额度 +1，同一次原子写）。
   *  opts.resumeOnBoot = 续接上一进程已预约的启动：prepared 已在册，不再写、不再预约，直接 S4。
   *  opts.reappendMessage = 恢复消息不是会话尾部那条：由 Run 把它补入为最新一条用户消息。
   *  opts.restore = 入口在 S3a 之前登记过授权时，带上登记之前的状态：prepared 未落盘的撤销把它原样换回。 */
  async #executeLeasedRun(taskId: string, runId: string, prompt: string, resumeId: string, goal: string, opts: { auto?: boolean; resumeOnBoot?: { preparedSeq: number }; reappendMessage?: boolean; restore?: ResumeRegistration } = {}): Promise<TaskResult> {
    const lease = this.#lease;
    if (lease === null || lease === undefined) throw new Error('租约缺失');
    let preparedSeq: number;
    if (opts.resumeOnBoot !== undefined) {
      preparedSeq = opts.resumeOnBoot.preparedSeq; // 事实源里已有的 prepared：一个 runId 至多一条
    } else {
      // 持久化启动意图（F2 事实源；带 hostBootId）。appendChecked 按约定返回三态、不抛；这里仍兜住任何异常
      // （一律按「未确认」处理），不让它越过租约边界（第九轮 P1）
      let prep: CheckedAppend;
      try {
        prep = this.deps.session.appendChecked('run_record', {
          phase: 'prepared', runId, resumeId, hostBootId: hostBootId(), createdAt: Date.now(), goal: cap(goal, 200),
        });
      } catch (err) {
        prep = { status: 'unknown', error: err instanceof Error ? err.message : String(err) };
      }
      if (prep.status !== 'persisted') {
        const rolledBack = await this.#rollbackReservation(taskId, runId, resumeId, opts.restore);
        const why = prep.status === 'unknown' ? prep.error : prep.status;
        throw new Error(rolledBack
          ? `prepared 落盘未确认（${why}），已撤销启动`
          : `prepared 落盘未确认（${why}），撤销登记未落盘：盘上仍留着本次启动意图记录，留待 boot 收敛`);
      }
      preparedSeq = prep.seq;
    }
    lease.preparedSeq = preparedSeq;
    await this.#withSession(() => { if (this.#lease === lease) lease.phase = 'prepared'; });
    lease.phase = 'starting';
    try {
      if (opts.auto === true) await this.#reserveAuto(taskId, runId, resumeId);
      const budget = this.#loadOwn(taskId)?.budget;
      if (resumeId !== '') {
        const onBoot = opts.resumeOnBoot !== undefined;
        const authorization = opts.auto === true ? 'automatic'
          : onBoot ? (this.#loadOwn(taskId)?.lastCheckpoint?.resume.authorization ?? 'user-approved')
            : 'user-approved';
        this.deps.onEvent?.({
          type: 'task.resumed', taskId, runId, authorization,
          ...(opts.auto === true || onBoot ? { attempt: budget?.autoResumeCount, max: budget?.maxAutoResumes, source: onBoot ? 'boot' as const : 'loop' as const } : {}),
        });
      }
      this.#emitActivity({ taskId, active: true, runId, attempt: budget?.autoResumeCount ?? 0, max: budget?.maxAutoResumes ?? 0 });
      if (opts.resumeOnBoot !== undefined) this.#commitBoot(); // 续接的 Run 已登记：boot 动作面落定
      await this.#runAgent(prompt, runId, { userMessageAlreadyAppended: resumeId !== '' && opts.reappendMessage !== true });
      // 正常收尾：observe→finalizeRun 更新 task.json，下方等它落盘
    } catch (e) {
      // 启动失败处置（v4.2.2 §3.2）尽力而为、自身不抛；租约释放不依赖它的成败（第九轮 P1）
      try {
        await this.#disposeFailedLaunch(taskId, runId, preparedSeq);
      } finally {
        // Run 已退出：租约只是进程内的在途标记，必须释放——否则一次存储故障会让本会话再也启动不了任务。
        // 处置没落盘的状态不靠内存兜底：盘上的 prepared / terminal / F3 才是事实，交 boot 收敛或下次接管时失效
        try { await this.#awaitFinalized(runId); } finally { await this.#clearLease(lease); }
        this.#emitGapActivity(taskId);
      }
      throw e;
    }
    await this.#awaitFinalized(runId);
    await this.#clearLease(lease);
    this.#holdActivity(taskId); // 占用保持到调用方判定循环是否接管（#afterLeasedRun / #resumeOnBoot 交还）
    return this.#resultOf(taskId);
  }

  /** 租约执行流收尾：占用保持到循环接管判定落定——循环接管则进入轮间空隙，否则交还 */
  async #afterLeasedRun(taskId: string): Promise<TaskResult> {
    try {
      await this.#driveLoop(taskId);
    } finally {
      this.#emitGapActivity(taskId);
    }
    return this.#resultOf(taskId);
  }

  async #runAgent(prompt: string, runId: string, opts: { userMessageAlreadyAppended?: boolean } = {}): Promise<unknown> {
    const agent = this.#agent;
    if (agent === undefined) throw new Error('Agent 未绑定（bindAgent）');
    // T-432 A：任务 Run 的 Loop 轮次预算=task.maxTurns（缺省 60；Boot 恢复续接/自动续跑/人工续跑同走此入口）
    const mt = this.deps.taskSettings?.maxTurns;
    return agent.runWithOutcome(prompt, {
      requestId: runId,
      ...(mt !== undefined ? { maxTurns: mt } : {}),
      ...(opts.userMessageAlreadyAppended === true ? { userMessageAlreadyAppended: true } : {}),
    });
  }

  /** prepared 未落盘的回滚：移除 runs 里的启动意图记录 + 清租约。
   *  restore 在场时（入口在 S3a 之前登记过授权）把登记之前的授权与待核验状态原样换回——与 S2 失败的撤销同构：
   *  不留 startedRunId 指向已撤销登记的 checkpoint，也不解除登记前的待核验。
   *  尽力而为、自身不抛（第九轮 P1）：撤销登记没落盘只发事件，租约照常释放。
   *  返回撤销登记是否真的落盘——Task 档不可读时无从撤销，返回 false，调用方不得声称已撤销（第十轮 P2）。 */
  async #rollbackReservation(taskId: string, runId: string, resumeId: string, restore: ResumeRegistration | undefined): Promise<boolean> {
    const lease = this.#lease;
    let persisted = false;
    let unreachable = false;
    try {
      persisted = await this.#withTask(taskId, () => {
        const r = this.#store.load(taskId, this.deps.session.id);
        if (r?.kind !== 'ok') { unreachable = true; return false; }
        this.#undoResumeRegistration(r.state, runId, resumeId, restore);
        this.#store.save(r.state);
        return true;
      });
    } catch (err) {
      this.deps.onEvent?.({ type: 'task.recovery', taskId, action: 'rollback-failed', detail: `prepared 未落盘后的撤销登记未落盘（${err instanceof Error ? err.message : String(err)}）：盘上仍留着本次启动意图记录，留待 boot 收敛` });
    } finally {
      await this.#clearLease(lease);
    }
    if (unreachable) {
      this.deps.onEvent?.({ type: 'task.recovery', taskId, action: 'rollback-failed', detail: 'prepared 未落盘后的撤销登记未落盘：Task 档不可读，无从撤销，留待 boot 收敛' });
    }
    return persisted;
  }

  /** 撤销一次启动登记：登记之前的授权与待核验状态原样换回（只动本次登记的那一份 checkpoint），runs 里的意图记录移除。
   *  换回的就是登记之前的原状态——不解除待核验，也就不会重新打开自动续跑资格 */
  #undoResumeRegistration(t: TaskState, runId: string, resumeId: string, prev: ResumeRegistration | undefined): void {
    const cp = t.lastCheckpoint;
    if (prev !== undefined && cp !== undefined && cp.resume.resumeId === resumeId && cp.resume.startedRunId === runId) {
      cp.resume = prev.resume;
      t.recoveryState = prev.recoveryState;
      t.recoveryAcks = prev.recoveryAcks;
    }
    t.runs = t.runs.filter((x) => x.runId !== runId);
  }

  /** 启动失败处置（v4.2.2 §3.2）：F3 无→aborted-before-execution 撤销；F3 有→interrupted/verify。
   *  尽力而为、自身不抛（第九轮 P1）：终态与 task.json 两步互不阻断，哪一步抛错只记入事件，
   *  盘上那一步保持处置前的事实（不靠内存兜底）。 */
  async #disposeFailedLaunch(taskId: string, runId: string, preparedSeq: number): Promise<void> {
    const failed: string[] = [];
    const hasF3 = this.#hasActivityAfterPrepared(preparedSeq);
    if (!hasF3) {
      // 撤销授权必须有持久化证据（验收④）：aborted 终态写失败 → 不撤销，走 verify-required
      let ab: TerminalAppendResult;
      try {
        ab = this.deps.session.appendTerminalOnce({ runId, termination: 'aborted-before-execution', finishedAt: Date.now(), turns: 0 });
      } catch (err) {
        // 追加抛错 = 终态未确认在册：并入下方「写失败」的 fail-closed 落点，不让它跳过 task.json 处置
        ab = { status: 'unknown', error: err instanceof Error ? err.message : String(err) };
        failed.push(`aborted 终态追加异常（${ab.error}）`);
      }
      try {
        await this.#withTask(taskId, () => {
          const r = this.#store.load(taskId, this.deps.session.id);
          if (r?.kind !== 'ok') return;
          const rec = r.state.runs.find((x) => x.runId === runId);
          if (ab.status === 'persisted' || ab.status === 'already-present') {
            if (rec !== undefined) { rec.status = 'completed'; rec.termination = 'aborted-before-execution'; rec.finishedAt = Date.now(); }
            const cp = r.state.lastCheckpoint;
            if (cp !== undefined && cp.resume.startedRunId === runId) cp.resume.status = 'finished';
          } else {
            // aborted 写失败：保留 prepared 事实，不依赖内存撤销——fail-closed
            if (rec !== undefined) { rec.status = 'unknown'; }
            r.state.status = 'paused';
            r.state.recoveryState = 'verify-required';
          }
          this.#store.save(r.state);
        });
      } catch (err) {
        failed.push(`Task 处置写入异常（${err instanceof Error ? err.message : String(err)}）`);
      }
    } else {
      try {
        await this.#withTask(taskId, () => {
          const r = this.#store.load(taskId, this.deps.session.id);
          if (r?.kind !== 'ok') return;
          const rec = r.state.runs.find((x) => x.runId === runId);
          if (rec !== undefined) { rec.status = 'interrupted'; rec.termination = 'unknown'; rec.finishedAt = Date.now(); }
          r.state.status = 'paused';
          r.state.recoveryState = 'verify-required';
          this.#store.save(r.state);
        });
      } catch (err) {
        failed.push(`Task 处置写入异常（${err instanceof Error ? err.message : String(err)}）`);
      }
    }
    if (failed.length > 0) {
      this.deps.onEvent?.({ type: 'task.recovery', taskId, action: 'launch-disposal-failed', detail: `Run ${runId} 启动失败处置未全部落盘：${failed.join('；')}。盘上保持处置前的事实，留待 boot 收敛或下次接管时失效` });
    }
  }

  async #clearLease(lease: ActiveRunLease | undefined): Promise<void> {
    await this.#withSession(() => { if (lease === undefined || this.#lease === lease) this.#lease = undefined; });
    this.#checkQuiescent();
  }

  // ───────── 自动续跑调度（Commit B：本会话唯一自动启动 Run 的入口） ─────────

  /** 续跑循环对宿主的占用（undefined = 不占用） */
  get activity(): TaskLoopActivity | undefined {
    return this.#activity;
  }

  /** 订阅占用变化，返回退订函数 */
  onActivity(cb: (a: TaskLoopActivity | undefined) => void): () => void {
    this.#activityListeners.add(cb);
    return () => { this.#activityListeners.delete(cb); };
  }

  /** 静默：无租约、循环未活跃、无在途收尾 */
  whenIdle(): Promise<void> {
    return this.#whenQuiescent();
  }

  /** 取消：停循环并中断在途 Run（空隙期靠旗标，在途期靠 interrupt） */
  requestCancel(): void {
    this.#cancelRequested = true;
    this.#wakeDelay();
    if (this.#lease !== undefined) this.#agent?.interrupt();
  }

  /** 会话当前活动 Task 的 id（最近一次启动 / 收养 / 续接的 Task）；没有则 undefined */
  get activeTaskId(): string | undefined {
    return this.#activeTaskId;
  }

  /** boot 动作面落定（续接的 Run 已登记，或已判定本次不续接）。没在做 boot 恢复时立即落定 */
  get bootCommitted(): Promise<void> {
    return this.#bootCommit;
  }

  /** boot 流程闸门开（宿主在 bundle 创建时、启动 recoverOnBoot 扫描**之前**同步调用）：
   *  覆盖扫描与动作面全程，落定前 task.* 入口与执行前屏障都不放行新的启动。
   *  已在 boot 流程中则幂等（沿用第一次的 Promise，不重建——重建会让先到的等待者永远挂起） */
  beginBootGate(): void {
    if (this.#bootPending) return;
    this.#bootPending = true;
    this.#bootCommit = new Promise<void>((resolve) => { this.#bootCommitResolve = resolve; });
  }

  /** boot 流程结束（成功、失败或不做恢复）：放行新的启动。不在 boot 流程中则幂等 */
  endBootGate(): void {
    this.#commitBoot();
  }

  #commitBoot(): void {
    if (!this.#bootPending) return;
    this.#bootPending = false;
    const resolve = this.#bootCommitResolve;
    this.#bootCommitResolve = undefined;
    resolve?.();
  }

  /** 本会话全部 Task 的只读快照（宿主 task.status 用）：只列归属本会话且可读的 Task */
  listTasks(): TaskSnapshot[] {
    const out: TaskSnapshot[] = [];
    for (const id of this.#store.listTaskIds()) {
      const t = this.#loadOwn(id);
      if (t === undefined) continue;
      const cp = t.lastCheckpoint;
      out.push({
        taskId: t.taskId,
        status: t.status,
        goal: t.goal,
        createdAt: t.createdAt,
        active: t.taskId === this.#activeTaskId,
        ...(t.recoveryState !== undefined ? { recoveryState: t.recoveryState } : {}),
        budget: t.budget,
        runs: t.runs.map((x) => ({
          runId: x.runId, kind: x.kind, status: x.status,
          ...(x.entry !== undefined ? { entry: x.entry } : {}),
          ...(x.termination !== undefined ? { termination: x.termination } : {}),
        })),
        ...(cp !== undefined ? { lastCheckpoint: { runId: cp.runId, termination: cp.termination, savedAt: cp.savedAt, resume: cp.resume } } : {}),
      });
    }
    return out;
  }

  /** 优雅关停收敛（幂等）：屏障 → 取消 → 中断 → 等在途 Run 回卷（到绝对截止时间）→ 兜底 → 遗留授权失效。
   *  只有一步等待；其后的写入同步取锁、不排队，超过截止时间即停止写入，交 boot 收敛。 */
  beginShutdown(): Promise<void> {
    if (this.#shutdownPromise === undefined) this.#shutdownPromise = this.#convergeForShutdown();
    return this.#shutdownPromise;
  }

  /** 外部 Run 收尾新建了可自动续跑的 checkpoint → 进入调度循环 */
  #scheduleAutoResume(taskId: string): void {
    void this.#driveLoop(taskId).catch((err: unknown) => {
      this.deps.onEvent?.({ type: 'task.recovery', taskId, action: 'loop-crashed', detail: err instanceof Error ? err.message : String(err) });
    });
  }

  /** 续跑循环：Task 持有未预约的可自动续跑 checkpoint 时，预约并执行下一步，直到不再满足。
   *  autoResume 开关只在此处判定——它是所有触发路径（外部 Run 收尾 / 租约执行流收尾）的唯一入口。 */
  async #driveLoop(taskId: string): Promise<void> {
    if (this.deps.autoResume !== true || this.#loopActive || this.#shuttingDown) return;
    this.#loopActive = true;
    this.#cancelRequested = false;
    this.#emitGapActivity(taskId); // 循环接管会话；此后每个 Run 结束回到空隙时再通知一次
    try {
      for (;;) {
        const t = this.#loadOwn(taskId);
        if (t === undefined || !autoResumeCandidate(t)) break;
        const cp = t.lastCheckpoint;
        if (cp === undefined) break;
        const resumeId = cp.resume.resumeId;
        if (this.#cancelRequested) {
          await this.#lapseCheckpoint(taskId, resumeId, 'auto-resume-cancelled');
          break;
        }
        await this.#waitDelay(this.deps.taskSettings?.resumeDelayMs ?? 0);
        if (this.#shuttingDown) break; // 遗留授权由关停收敛统一失效
        if (this.#cancelRequested) {
          await this.#lapseCheckpoint(taskId, resumeId, 'auto-resume-cancelled');
          break;
        }
        const message = this.#resumeMessage(cp, t.budget.autoResumeCount + 1, t.budget.maxAutoResumes);
        const runId = this.#newRunId();
        await this.#withSession(() => {
          this.#assertNotShuttingDown();
          this.#assertNoLease();
          this.#lease = { runId, resumeId, owner: 'auto-resume', phase: 'reserved', createdAt: Date.now(), taskId };
        });
        // S2：恢复消息幂等写（带 origin/resumeId）；S4 不再重复入列
        try {
          this.writeResumeMessage(resumeId, message);
        } catch (e) {
          await this.#clearLease(this.#lease); // S2 失败不留死租约（第八轮 P1-2），状态由 #onLoopFailure 收敛
          throw e;
        }
        await this.#executeLeasedRun(taskId, runId, message, resumeId, t.goal, { auto: true });
      }
    } catch (e) {
      await this.#onLoopFailure(taskId, e);
    } finally {
      this.#loopActive = false;
      this.#emitActivity(undefined);
      this.#checkQuiescent();
    }
  }

  /** 续跑的恢复消息。自动续跑在恢复上下文后追加额度行（attempt = 本次是第几次）；
   *  手动续跑（user-approved）只有恢复上下文。续接时须与上一进程写入的那条逐字相同。 */
  #resumeMessage(cp: TaskCheckpoint, attempt: number, max: number): string {
    return cp.resume.authorization === 'user-approved'
      ? cp.resumeContext
      : `${cp.resumeContext}\n续跑额度：第 ${attempt} / ${max} 次（用尽后需用户手动续跑）`;
  }

  /** S3c：预约（task.json 三合一原子写）。checkpoint 必须仍是进入空隙时那一个且未预约 */
  async #reserveAuto(taskId: string, runId: string, resumeId: string): Promise<void> {
    await this.#withTask(taskId, () => {
      const t = this.#loadOwn(taskId);
      if (t === undefined) throw new Error('Task 档不可用');
      const cp = t.lastCheckpoint;
      if (cp === undefined || cp.resume.resumeId !== resumeId || cp.resume.status !== 'prepared' || cp.resume.startedRunId !== undefined) {
        throw new Error('checkpoint 已变更，放弃本次续跑预约');
      }
      cp.resume.status = 'starting';
      cp.resume.startedRunId = runId;
      cp.resume.quotaBefore = t.budget.autoResumeCount; // 预约时的额度快照（boot 复算资格的事实依据）
      t.runs.push({ runId, kind: 'resume', startedAt: Date.now(), status: 'prepared' });
      t.budget.autoResumeCount += 1;
      this.#store.save(t);
    });
  }

  /** 空隙期取消：失效进入空隙时记下的那个未预约授权（校验 resumeId 与状态，不误伤新 checkpoint）。
   *  与 #lapseStaleAuthorizations 同口径：只有真实完成状态变更并持久化成功才发事件（第八轮 P2-2）。 */
  async #lapseCheckpoint(taskId: string, resumeId: string, reason: string): Promise<void> {
    let changed = false;
    await this.#withTask(taskId, () => {
      const t = this.#loadOwn(taskId);
      if (t === undefined) return;
      const cp = t.lastCheckpoint;
      if (cp === undefined || cp.resume.resumeId !== resumeId || cp.resume.status !== 'prepared' || cp.resume.startedRunId !== undefined) return;
      cp.resume.status = 'finished';
      cp.resume.finishedAt = Date.now();
      this.#store.save(t);
      changed = true;
    });
    if (changed) this.deps.onEvent?.({ type: 'task.paused', taskId, reason });
  }

  /** 让本会话遗留的可执行授权失效（接管 / 关停 / boot 未选中）。
   *  可执行授权 = 未预约且 auto-authorized，或已预约且该 Run 既不在本进程租约在途、transcript 又无 terminal。
   *  opts.keepResumeId：刚产生、尚待调度的授权不在此处失效。
   *  opts.deadline：绝对截止时间（关停路径用）——到点后不再写；未到点的写入同步取锁、不排队。
   *  opts.continueOnError：单个 Task 写失败不抛出，继续处理其余 Task（它盘上的授权原样保留，可重试）。
   *  opts.reportVerify：boot 路径的报告判定（taskId→true=该授权 verify-required）。报告含第三关的
   *  快照/绑定失败——那是 F3 证据推不出来的，报告在场时以它为准。
   *  返回：没有成功失效的 Task 数（超过截止时间或写失败）。 */
  async #lapseStaleAuthorizations(reason: string, opts: { keepResumeId?: string; deadline?: number; continueOnError?: boolean; reportVerify?: Map<string, boolean> } = {}): Promise<number> {
    const lease = this.#lease;
    let skipped = 0;
    let failed = 0;
    for (const id of this.#store.listTaskIds()) {
      const t = this.#loadOwn(id);
      if (t === undefined || t.status === 'completed' || t.status === 'abandoned') continue;
      const cp = t.lastCheckpoint;
      if (cp === undefined || cp.resume.resumeId === opts.keepResumeId || cp.resume.status === 'finished') continue;
      let executable = false;
      let verify = false;
      if (cp.resume.status === 'prepared' && cp.resume.startedRunId === undefined) {
        executable = autoResumeCandidate(t);
      } else {
        const runId = cp.resume.startedRunId;
        if (runId === undefined) {
          executable = true;
        } else if (lease !== undefined && lease.runId === runId) {
          continue; // 本进程在途，不属遗留
        } else {
          const lc = this.#lifecycleScan(runId);
          const seq = this.#runRecordsOf(runId).preparedSeq;
          // 已有合法 terminal = Run 已结束（回填归 boot），不算待核验
          verify = lc.verdict.startsWith('corrupt')
            || (lc.verdict !== 'valid-terminal' && seq !== undefined && this.#hasActivityAfterPrepared(seq));
          // boot 路径：报告为 verify-required（含快照/绑定失败这类 F3 推不出的关）时以报告为准
          if (opts.reportVerify?.get(id) === true) verify = true;
          executable = true;
        }
      }
      if (!executable) continue;
      const needVerify = verify;
      // 授权身份（第七轮 P2）：扫描时的 resumeId + startedRunId。mutate 重读后必须还是同一份
      // checkpoint——被新 checkpoint 替换说明本次失效针对的授权已不在，不改新授权、不发事件
      const identity = { resumeId: cp.resume.resumeId, startedRunId: cp.resume.startedRunId };
      // 返回是否真的改了状态：重新读取时发现授权已被失效、档已不在、或 checkpoint 已被替换则不改，也不发事件
      const mutate = (): boolean => {
        const cur = this.#loadOwn(id);
        if (cur === undefined) return false;
        const c = cur.lastCheckpoint;
        if (c === undefined || c.resume.status === 'finished') return false;
        if (c.resume.resumeId !== identity.resumeId || c.resume.startedRunId !== identity.startedRunId) return false;
        c.resume.status = 'finished';
        c.resume.finishedAt = Date.now();
        if (needVerify && cur.recoveryState === undefined) cur.recoveryState = 'verify-required';
        if (cur.status === 'active') cur.status = 'paused';
        this.#store.save(cur);
        return true;
      };
      let changed = false;
      if (opts.deadline !== undefined) {
        if (Date.now() >= opts.deadline) { skipped += 1; continue; }
        const r = this.#withTaskNow(id, mutate);
        if (!r.ok) { skipped += 1; continue; }
        changed = r.value;
      } else if (opts.continueOnError === true) {
        try {
          changed = await this.#withTask(id, mutate);
        } catch (err) {
          failed += 1;
          this.deps.onEvent?.({ type: 'task.recovery', taskId: id, action: 'lapse-failed', detail: err instanceof Error ? err.message : String(err) });
          continue;
        }
      } else {
        changed = await this.#withTask(id, mutate);
      }
      if (!changed) continue;
      this.deps.onEvent?.({ type: 'task.recovery', taskId: id, action: 'lapsed', detail: reason });
    }
    if (skipped > 0) {
      this.deps.onEvent?.({ type: 'task.recovery', taskId: '', action: 'shutdown-write-skipped', detail: `${skipped} 项授权失效写入已超过关停截止时间，留待 boot 收敛` });
    }
    return skipped + failed;
  }

  /** 续跑失败：停循环、Task 归 paused、未预约的可执行授权失效；不自动重试 */
  async #onLoopFailure(taskId: string, e: unknown): Promise<void> {
    const detail = e instanceof Error ? e.message : String(e);
    await this.#withTask(taskId, () => {
      const t = this.#loadOwn(taskId);
      if (t === undefined) return;
      const cp = t.lastCheckpoint;
      if (cp !== undefined && cp.resume.status === 'prepared' && cp.resume.startedRunId === undefined
        && resumePolicyFor(cp.termination, t.budget) === 'auto-authorized') {
        cp.resume.status = 'finished';
        cp.resume.finishedAt = Date.now();
      }
      if (t.status === 'active') t.status = 'paused';
      this.#store.save(t);
    });
    this.deps.onEvent?.({ type: 'task.paused', taskId, reason: 'auto-resume-failed' });
    this.deps.onEvent?.({ type: 'task.recovery', taskId, action: 'loop-failed', detail });
  }

  /** Run 执行前屏障（Agent.run 在 runActive 占位之后、任何执行痕迹产生之前等待它）：
   *  关停中拒绝启动；自己的租约 Run 放行；外部 Run 让本会话遗留的可执行授权失效并落盘，然后放行。
   *  屏障不等任何东西——外部 Run 进来时已占着 Agent 的并发锁，在这里等闸门会让等着这把锁的续跑启动不了：
   *  租约在身（有任务 Run 正在启动）或 boot 动作面未落定（续接的 Run 可能还没登记）都在入口同步拒绝，稍后重试即可。
   *  循环在轮间空隙：请它退出（用户输入优先），循环在下一个检查点让位。
   *  屏障或它返回的复核函数抛错 = 本次 Run 不启动（失效没落盘，就不让外部 Run 开跑）。
   *  返回的复核函数由 Agent.run 在紧邻开跑之前同步调用：关停可能在等待屏障期间开始，入口那一次检查不够。 */
  async #beforeRun(runId: string | undefined): Promise<() => void> {
    const recheck = (): void => {
      if (this.#shuttingDown) throw new Error('运行时正在关停，拒绝启动 Run');
    };
    recheck();
    if (runId !== undefined && this.#lease?.runId === runId) return recheck;
    if (this.#lease !== undefined) throw new Error('任务 Run 正在启动，拒绝并发 Run');
    if (this.#bootPending) throw new Error('任务恢复尚未落定，暂不启动 Run');
    if (this.#loopActive) this.requestCancel();
    await this.#lapseStaleAuthorizations('user-run');
    return recheck;
  }

  async #convergeForShutdown(): Promise<void> {
    this.#shuttingDown = true; // 屏障：此后不再启动任何 Run
    this.#cancelRequested = true;
    this.#wakeDelay();
    const lease = this.#lease;
    if (lease !== undefined) this.#agent?.interrupt();
    // 绝对截止时间：等待与之后的写入共用同一预算（给兜底与失效写入预留一段）
    const grace = Math.max(0, this.deps.shutdownGraceMs ?? DEFAULT_SHUTDOWN_GRACE_MS);
    const deadline = Date.now() + grace;
    const waitUntil = deadline - Math.min(SHUTDOWN_WRITE_RESERVE_MS, Math.floor(grace / 2));
    if (!this.#isQuiescent()) await this.#raceDeadline(this.#whenQuiescent(), waitUntil);
    // 在途 Run 未回卷：兜底收敛（只写 task.json，不写 transcript terminal）
    if (lease !== undefined && this.#lease === lease) this.#settleInFlightFallback(lease, deadline);
    await this.#lapseStaleAuthorizations('runtime-shutdown', { deadline });
  }

  /** 等到 p 结束或到达 at（绝对时间），先到先返回 */
  #raceDeadline(p: Promise<void>, at: number): Promise<void> {
    const wait = at - Date.now();
    if (wait <= 0) return Promise.resolve();
    return new Promise<void>((resolve) => {
      let settled = false;
      const timer = setTimeout(() => { settled = true; resolve(); }, wait);
      void p.then(() => { if (!settled) { settled = true; clearTimeout(timer); resolve(); } });
    });
  }

  /** 关停兜底（同步取锁，不排队）：在途 Run 的真实终态未知，task.json 不得声称完成；有工具活动证据则转待核验 */
  #settleInFlightFallback(lease: ActiveRunLease, deadline: number): void {
    const taskId = lease.taskId;
    if (taskId === undefined) return;
    const skipped = (): void => {
      this.deps.onEvent?.({ type: 'task.recovery', taskId, action: 'shutdown-write-skipped', detail: '在途 Run 的兜底收敛写入已超过关停截止时间，留待 boot 收敛' });
    };
    if (Date.now() >= deadline) { skipped(); return; }
    const lc = this.#lifecycleScan(lease.runId);
    const hasF3 = lease.preparedSeq !== undefined && this.#hasActivityAfterPrepared(lease.preparedSeq);
    const settled = lc.verdict === 'valid-terminal' ? lc.termination : undefined;
    const r = this.#withTaskNow(taskId, () => {
      const t = this.#loadOwn(taskId);
      if (t === undefined) return;
      const rec = t.runs.find((x) => x.runId === lease.runId);
      if (rec !== undefined) {
        if (settled !== undefined) {
          rec.status = 'completed';
          rec.termination = settled;
          rec.finishedAt = Date.now();
        } else {
          rec.status = 'unknown';
        }
      }
      const cp = t.lastCheckpoint;
      if (cp !== undefined && cp.resume.startedRunId === lease.runId && cp.resume.status !== 'finished') {
        cp.resume.status = 'finished';
        cp.resume.finishedAt = Date.now();
      }
      if (t.status === 'active') t.status = 'paused';
      if (hasF3 && t.recoveryState === undefined) t.recoveryState = 'verify-required';
      this.#store.save(t);
      this.deps.onEvent?.({ type: 'task.paused', taskId, reason: 'runtime-shutdown' });
    });
    if (!r.ok) skipped();
  }

  #isQuiescent(): boolean {
    return this.#lease === undefined && !this.#loopActive && this.#finalizing.size === 0;
  }

  #whenQuiescent(): Promise<void> {
    if (this.#isQuiescent()) return Promise.resolve();
    return new Promise<void>((resolve) => { this.#quiescentWaiters.add(resolve); });
  }

  #checkQuiescent(): void {
    if (!this.#isQuiescent() || this.#quiescentWaiters.size === 0) return;
    const ws = [...this.#quiescentWaiters];
    this.#quiescentWaiters.clear();
    for (const w of ws) w();
  }

  /** 轮间延迟；requestCancel / beginShutdown 可提前唤醒 */
  #waitDelay(ms: number): Promise<void> {
    if (ms <= 0) return Promise.resolve();
    return new Promise<void>((resolve) => {
      const timer = setTimeout(() => { this.#delayResolve = undefined; resolve(); }, ms);
      this.#delayResolve = () => { clearTimeout(timer); this.#delayResolve = undefined; resolve(); };
    });
  }

  #wakeDelay(): void {
    const r = this.#delayResolve;
    this.#delayResolve = undefined;
    r?.();
  }

  #emitActivity(a: TaskLoopActivity | undefined): void {
    // 占用没变就不重复通知：收尾段与循环接管段各自发一次空隙，宿主看到的是同一个状态
    const cur = this.#activity;
    const same = cur === undefined ? a === undefined
      : a !== undefined && cur.taskId === a.taskId && cur.active === a.active && cur.runId === a.runId && cur.attempt === a.attempt && cur.max === a.max;
    if (same) return;
    this.#activity = a;
    for (const cb of this.#activityListeners) {
      try { cb(a); } catch { /* 宿主回调异常不影响调度 */ }
    }
  }

  /** 轮间空隙的占用（active、无 runId）。用在两处：循环的轮间；以及「Run 已结束、循环是否接管尚未落定」的收尾段——
   *  后者让会话的占用从一个 Run 结束起连续到循环接管（或释放），宿主不会在中间看到空闲而放行新输入 */
  #holdActivity(taskId: string): void {
    const b = this.#loadOwn(taskId)?.budget;
    this.#emitActivity({ taskId, active: true, attempt: b?.autoResumeCount ?? 0, max: b?.maxAutoResumes ?? 0 });
  }

  /** 一次租约 Run 收尾后的占用：循环仍在 = 轮间空隙（占用保持、runId 为空）；否则不占用 */
  #emitGapActivity(taskId: string): void {
    if (!this.#loopActive) {
      this.#emitActivity(undefined);
      return;
    }
    this.#holdActivity(taskId);
  }

  /** 等某 Run 的收尾落盘（无在途收尾则立即返回） */
  async #awaitFinalized(runId: string): Promise<void> {
    await this.#finalizing.get(runId);
  }

  #loadOwn(taskId: string): TaskState | undefined {
    const r = this.#store.load(taskId, this.deps.session.id);
    // 双重身份校验：会话归属 + 文件身份（第七轮 P1 的防御层——Store 已隔离，这里兜底）
    return r !== null && r.kind === 'ok' && r.state.sessionId === this.deps.session.id && r.state.taskId === taskId ? r.state : undefined;
  }

  #resultOf(taskId: string): TaskResult {
    const t = this.#loadOwn(taskId);
    return {
      taskId,
      outcome: t === undefined ? 'failed'
        : t.status === 'completed' ? 'completed'
        : t.status === 'paused-exhausted' ? 'paused-exhausted'
        : t.status === 'paused' ? 'paused'
        : t.status === 'active' ? 'active'
        : 'failed',
      runs: t?.runs ?? [],
    };
  }

  /** 新 runId（UUID；与 transcript 既有生命周期记录不撞） */
  #newRunId(): string {
    for (;;) {
      const id = `run-${randomUUID().slice(0, 8)}`;
      const rec = this.#runRecordsOf(id);
      if (!rec.readable) throw new Error('transcript 不可读，无法分配 runId');
      if (rec.preparedSeq === undefined && rec.terminals === 0) return id;
    }
  }

  /** 某 runId 在 transcript 的生命周期记录（prepared 的 seq 与 terminal 条数） */
  /** 某 runId 在 transcript 的生命周期记录（prepared 的 seq 与 terminal 条数）；transcript 不可读时 readable=false */
  #runRecordsOf(runId: string): { readable: boolean; preparedSeq?: number; terminals: number } {
    const scan = this.#scanRunRecords();
    const out: { readable: boolean; preparedSeq?: number; terminals: number } = { readable: scan.readable, terminals: 0 };
    for (const rec of scan.records) {
      if (rec.payload.runId !== runId) continue;
      if (rec.payload.phase === 'prepared') out.preparedSeq ??= rec.seq;
      else if (rec.payload.phase === 'terminal') out.terminals += 1;
    }
    return out;
  }

  /** transcript 里全部 Run 生命周期记录；transcript 不可读时 readable=false */
  #scanRunRecords(): { readable: boolean; records: RunRecordLine[] } {
    const records: RunRecordLine[] = [];
    try {
      for (const l of readFileSync(this.#transcriptPath(), 'utf8').split('\n')) {
        if (!l.includes('"run_record"')) continue;
        try {
          const rec = JSON.parse(l) as { seq?: number; payload?: RunRecordLine['payload'] };
          if (typeof rec.seq === 'number' && typeof rec.payload?.runId === 'string' && typeof rec.payload.phase === 'string') {
            records.push({ seq: rec.seq, payload: rec.payload });
          }
        } catch { /* 坏行 */ }
      }
    } catch {
      return { readable: false, records };
    }
    return { readable: true, records };
  }

  /** prepared 行之后是否存在 F3（tool_start/tool_result）——启动失败处置的证据检查 */
  #hasActivityAfterPrepared(preparedSeq: number): boolean {
    try {
      const text = readFileSync(this.#transcriptPath(), 'utf8');
      for (const l of text.split('\n')) {
        if (l.trim() === '') continue;
        try {
          const rec = JSON.parse(l) as { seq?: number; kind?: string };
          if (typeof rec.seq === 'number' && rec.seq > preparedSeq && (rec.kind === 'tool_start' || rec.kind === 'tool_result')) return true;
        } catch { /* 坏行按有活动处理（保守） */ return true; }
      }
    } catch { return true; }
    return false;
  }

  // ───────── boot 执行面（recoverOnBoot 只出报告，动作在这里） ─────────

  /** boot 恢复的动作面。顺序：孤儿 prepared 清剿 → 终态在册的回填 → 可执行授权收敛 → 续接。
   *  候选优先级：已预约（prepared 在册、无 terminal）是唯一允许自动续接的；未预约一律 manual-only、不参与竞争。
   *  opts.execute=false：只清剿、回填与降级，不续接（会话因 Run 物化 = 用户接管）。 */
  applyBootRecovery(reports: TaskRecoveryReport[], opts: { execute?: boolean } = {}): Promise<void> {
    if (this.#bootApplied === undefined) this.#bootApplied = this.#applyBootRecovery(reports, opts);
    return this.#bootApplied;
  }

  async #applyBootRecovery(reports: TaskRecoveryReport[], opts: { execute?: boolean }): Promise<void> {
    // 宿主流程已在扫描阶段开闸（beginBootGate）则沿用那次的 Promise；直接调用（如用例）时在此自行开闸。
    // 任何出口都落定——不续接的出口在此处 finally，续接的出口在它的 Run 登记时先行落定（见 #executeLeasedRun）
    this.beginBootGate();
    try {
      await this.#runBootActions(reports, opts);
    } finally {
      this.#commitBoot();
    }
  }

  async #runBootActions(reports: TaskRecoveryReport[], opts: { execute?: boolean }): Promise<void> {
    await this.#sweepOrphanPrepared();
    for (const rep of reports) {
      if (rep.action === 'backfill') await this.#backfillFromTranscript(rep.taskId);
    }
    const reserved: Array<{ taskId: string; savedAt: number }> = [];
    for (const id of this.#store.listTaskIds()) {
      const t = this.#loadOwn(id);
      const cp = t?.lastCheckpoint;
      const runId = cp?.resume.startedRunId;
      if (t === undefined || cp === undefined || cp.resume.status === 'finished' || runId === undefined) continue;
      if (t.status === 'completed' || t.status === 'abandoned') continue;
      if (this.#lifecycleScan(runId).verdict === 'no-terminal') reserved.push({ taskId: id, savedAt: cp.savedAt });
    }
    reserved.sort((a, b) => b.savedAt - a.savedAt);
    // 三关通过是候选资格的一部分：在通过三关的已预约授权里取最新者。最新的不合格时回退到较旧的合格者——
    // 各授权相互独立，没有「最新的不合格就整轮不续接」的安全理由。没被选中的（不合格的、较旧的）一律降级，
    // 仍满足「一会话至多一个可执行授权」
    const winner = opts.execute === false || this.#shuttingDown
      ? undefined
      : reserved.find((c) => reports.find((x) => x.taskId === c.taskId)?.action === 'may-start');
    // 其余已预约授权与全部未预约的可自动续跑授权一并降级；每个 Task 一次原子写 + 一条 task.recovery{lapsed}。
    // 单个 Task 的降级写失败不中断整轮：它盘上的授权原样保留，下次 boot 重新参与判断。
    // 报告是权威判定：boot 路径下报告为 verify-required 的授权（环境/事务/F3/绑定任一关没过），降级时把待核验落盘
    const reportVerify = new Map(reports.filter((r) => r.action === 'verify-required').map((r) => [r.taskId, true]));
    const notLapsed = await this.#lapseStaleAuthorizations(winner === undefined ? 'boot-not-executed' : 'not-selected', {
      keepResumeId: winner === undefined ? undefined : this.#loadOwn(winner.taskId)?.lastCheckpoint?.resume.resumeId,
      continueOnError: true,
      reportVerify,
    });
    if (winner === undefined) return;
    if (notLapsed > 0) {
      // 还有别的可执行授权没降下来：不满足「一会话至多一个可执行授权」，本次 boot 不续接，留待下次
      this.deps.onEvent?.({ type: 'task.recovery', taskId: winner.taskId, action: 'boot-hold-resume', detail: `${notLapsed} 项授权的降级未落盘，本次启动不续接，下次 boot 重试` });
      return;
    }
    try {
      await this.#resumeOnBoot(winner.taskId);
    } catch (e) {
      this.deps.onEvent?.({ type: 'task.recovery', taskId: winner.taskId, action: 'resume-failed', detail: e instanceof Error ? e.message : String(e) });
    }
  }

  /** 孤儿 prepared 清剿：transcript 有 prepared(X) 而 X 不在本会话任何【可读】Task 的 runs 里。
   *  「不可读」≠「从未执行」——档被隔离/损坏时 runs 不可见，X 可能已经跑过（第七轮 P1）。
   *  因此补 aborted 终态前必须确认 prepared 之后没有工具活动（F3）；有 F3 或 transcript 不可读 →
   *  转待核验，绝不伪造终态。无 F3 才补 aborted（此时「未执行过工具」成立）。写不成不算已清剿，
   *  下次 boot 重试；任何情况下都不执行它。 */
  async #sweepOrphanPrepared(): Promise<void> {
    const known = new Set<string>();
    const ownerOfResume = new Map<string, string>();
    for (const id of this.#store.listTaskIds()) {
      const t = this.#loadOwn(id);
      if (t === undefined) continue;
      for (const run of t.runs) known.add(run.runId);
      const rid = t.lastCheckpoint?.resume.resumeId;
      if (rid !== undefined) ownerOfResume.set(rid, id);
    }
    for (const rec of this.#scanRunRecords().records) {
      if (rec.payload.phase !== 'prepared' || rec.payload.runId === '' || known.has(rec.payload.runId)) continue;
      if (this.#runRecordsOf(rec.payload.runId).terminals > 0) continue; // 生命周期已闭合
      const runId = rec.payload.runId;
      const owner = rec.payload.resumeId !== undefined ? ownerOfResume.get(rec.payload.resumeId) : undefined;
      if (this.#hasActivityAfterPrepared(rec.seq)) {
        // F3 在册或 transcript 不可读：不能断言「从未执行」→ 不补终态，转人工核验
        this.deps.onEvent?.({ type: 'task.recovery', taskId: owner ?? '', action: 'verify-required', detail: `孤儿候选（${runId}）prepared 之后存在工具活动或 transcript 不可读：不能断言未执行，不补终态，转人工核验` });
        continue;
      }
      const r = this.deps.session.appendTerminalOnce({ runId, termination: 'aborted-before-execution', finishedAt: Date.now(), turns: 0 });
      if (r.status === 'persisted' || r.status === 'already-present') {
        this.deps.onEvent?.({ type: 'task.recovery', taskId: owner ?? '', action: 'orphan-cleared', detail: `孤儿 prepared（${runId}）已补 aborted-before-execution 终态` });
      } else if (r.status === 'conflict') {
        this.deps.onEvent?.({ type: 'task.recovery', taskId: owner ?? '', action: 'verify-required', detail: `prepared（${runId}）已有一条内容不同的 terminal，待核验` });
      } else {
        this.deps.onEvent?.({ type: 'task.recovery', taskId: owner ?? '', action: 'orphan-sweep-failed', detail: `孤儿 prepared（${runId}）终态未落盘，不算已清剿，下次 boot 重试` });
      }
    }
  }

  /** 回填：Run 的终态已在 transcript，task.json 的收尾没做完 → 用该终态走一遍 finalizeRun
   *  （提交门与状态迁移全部复用）。回填产生的新 checkpoint 不触发自动续跑：boot 是新进程，跨进程不续跑。 */
  async #backfillFromTranscript(taskId: string): Promise<void> {
    const t = this.#loadOwn(taskId);
    const cp = t?.lastCheckpoint;
    const runId = cp?.resume.startedRunId;
    if (t === undefined || cp === undefined || runId === undefined || cp.resume.status === 'finished') return;
    const term = this.#scanRunRecords().records.find((x) => x.payload.phase === 'terminal' && x.payload.runId === runId);
    if (term === undefined || term.payload.termination === undefined) return;
    const prevActive = this.#activeTaskId;
    this.#activeTaskId = taskId; // finalizeRun 以当前 Task 为准
    try {
      await this.finalizeRun({
        runId,
        execution: {
          termination: term.payload.termination,
          finishedAt: term.payload.finishedAt ?? Date.now(),
          turns: term.payload.turns ?? 0,
          usage: term.payload.usage ?? { inputTokens: 0, outputTokens: 0 },
        },
        persistence: { terminalRecordPersisted: true, terminalRecordSeq: term.seq },
      }, { allowAuto: false });
    } finally {
      this.#activeTaskId = prevActive;
    }
    const after = this.#loadOwn(taskId);
    if (after !== undefined && autoResumeCandidate(after)) {
      this.deps.onEvent?.({ type: 'task.recovery', taskId, action: 'manual-only', detail: '回填后的 checkpoint 不自动续跑（跨进程不续跑）；手动续跑：task.resume' });
    }
  }

  /** 续接：完成上一进程已预约（S3c 已落盘）的启动。不重新预约、额度不再 +1，直接 S4 */
  async #resumeOnBoot(taskId: string): Promise<void> {
    const t = this.#loadOwn(taskId);
    const cp = t?.lastCheckpoint;
    const runId = cp?.resume.startedRunId;
    const preparedSeq = runId !== undefined ? this.#runRecordsOf(runId).preparedSeq : undefined;
    if (t === undefined || cp === undefined || runId === undefined || preparedSeq === undefined) return;
    const resumeId = cp.resume.resumeId;
    const message = this.#resumeMessage(cp, t.budget.autoResumeCount, t.budget.maxAutoResumes); // 额度已在预约时计入
    this.#activeTaskId = taskId;
    await this.#withSession(() => {
      this.#assertNoLease();
      this.#assertNotShuttingDown();
      this.#lease = { runId, resumeId, owner: 'boot', phase: 'reserved', createdAt: Date.now(), taskId };
    });
    try {
      this.writeResumeMessage(resumeId, message); // S2 幂等补写：上一进程已写则跳过
    } catch (e) {
      await this.#clearLease(this.#lease); // S2 失败不留死租约（第八轮 P1-2），异常由 applyBootRecovery 转报
      throw e;
    }
    // S4：这条恢复消息就是会话尾部时不重复入列；后面已有别的记录时（例如回退续接较旧的候选），
    // 由 Run 把它作为最新一条用户消息补入——模型看到的最后一条用户消息必须是本次续跑的恢复上下文
    const tail = this.deps.session.messages[this.deps.session.messages.length - 1];
    const tailIsResume = tail !== undefined && tail.role === 'user' && tail.content === message;
    await this.#executeLeasedRun(taskId, runId, message, resumeId, t.goal, { resumeOnBoot: { preparedSeq }, reappendMessage: !tailIsResume });
    try {
      await this.#driveLoop(taskId);
    } finally {
      this.#emitGapActivity(taskId); // 循环没接管（或已跑完）：交还占用
    }
  }

  /** boot 三关恢复判定（只出报告；动作面是 applyBootRecovery）。
   *  单档判定异常互相隔离（第八轮 P2-1）：一个坏档转 verify-required，不中断其余 Task 的恢复。 */
  async recoverOnBoot(): Promise<TaskRecoveryReport[]> {
    const out: TaskRecoveryReport[] = [];
    const boot = hostBootId();
    for (const id of this.#store.listTaskIds()) {
      try {
        const r = this.#store.load(id, this.deps.session.id);
        if (r === null) continue;
        if (r.kind === 'incompatible') {
          out.push({ taskId: id, action: 'incompatible', detail: r.reason });
          continue;
        }
        const t = r.state;
      if (t.sessionId !== this.deps.session.id) continue; // 只判本会话的 Task
      if (t.status === 'completed' || t.status === 'abandoned') continue;
      if (t.recoveryState === 'verify-required' || t.recoveryState === 'incompatible-history') {
        out.push({ taskId: id, action: 'verify-required', detail: '任务带待核验状态' });
        continue;
      }
      const cp = t.lastCheckpoint;
      if (cp === undefined) {
        out.push({ taskId: id, action: 'verify-required', detail: 'W0：无 checkpoint 的悬挂任务' });
        continue;
      }
      // 生命周期一致性扫描（T36：重复 prepared/矛盾 terminal/序异常——分散校验的统一证据）
      const startedRunId = cp.resume.startedRunId;
      if (startedRunId !== undefined) {
        const lc = this.#lifecycleScan(startedRunId);
        if (lc.verdict === 'corrupt-duplicate-prepared') {
          out.push({ taskId: id, action: 'verify-required', detail: 'T36-A：同 runId 多条 prepared（corrupt）' });
          continue;
        }
        if (lc.verdict === 'corrupt-terminal-before-prepared') {
          out.push({ taskId: id, action: 'verify-required', detail: 'T36-B：terminal 先于 prepared（corrupt）' });
          continue;
        }
        if (lc.verdict === 'corrupt-contradictory-terminals') {
          out.push({ taskId: id, action: 'verify-required', detail: 'T36-C：矛盾 terminal（corrupt）' });
          continue;
        }
        if (lc.verdict === 'valid-terminal') {
          // 已回填过的（resume 已 finished）不再报：回填幂等，重放不产生第二条记录
          if (cp.resume.status !== 'finished') {
            out.push({ taskId: id, action: 'backfill', detail: `终态在册（${lc.termination}），幂等补齐 Task 收尾` });
          }
          continue;
        }
      }
      if (startedRunId === undefined) {
        // 未预约的 checkpoint 从未启动：不存在待核验的执行副作用，也不自动续接
        out.push({ taskId: id, action: 'manual-only', detail: '自动续跑未预约；手动续跑：task.resume' });
        continue;
      }
      const gate = this.#threeGates(t, cp, boot);
      out.push({ taskId: id, action: gate.action, detail: gate.detail });
      } catch (e) {
        // 单档判定异常隔离（第八轮 P2-1）：一个坏档转 verify-required，不中断其余 Task 的恢复
        out.push({ taskId: id, action: 'verify-required', detail: `恢复判定异常：${e instanceof Error ? e.message : String(e)}` });
      }
    }
    return out;
  }

  #threeGates(t: TaskState, cp: TaskCheckpoint, boot: string): { action: TaskRecoveryReport['action']; detail: string } {
    // 第一关：环境连续性（hostBootId 同 OS 启动周期；空=fail-closed）
    if (boot === '' || cp.resume.status === 'finished') {
      return { action: cp.resume.status === 'finished' ? 'manual-only' : 'verify-required', detail: boot === '' ? 'hostBootId 不可读（fail-closed）' : 'resume 已结束' };
    }
    const preparedBoot = this.#preparedHostBootId(cp);
    if (preparedBoot !== boot) {
      return { action: 'verify-required', detail: 'OS 启动周期跨越（hostBootId 不一致）' };
    }
    // 第二关：transcript 三态 + F3（游标后无工具活动）
    const scan = this.#scanAfterCursor(cp);
    if (scan.state !== 'ok') {
      return { action: 'verify-required', detail: `transcript 非干净（${scan.state}）` };
    }
    if (scan.hasActivity) {
      return { action: 'verify-required', detail: 'F3 在册：Run 曾执行且无终态——interrupted，人工核验' };
    }
    // 第三关：授权绑定六项
    const bind = this.#bindingValid(t, cp);
    if (!bind.ok) return { action: bind.policy === 'manual-only' ? 'manual-only' : 'verify-required', detail: bind.reason };
    return { action: 'may-start', detail: '三关全过：可完成已授权的恢复动作（Commit B 执行）' };
  }

  #preparedHostBootId(cp: TaskCheckpoint): string {
    // prepared run_record 的 hostBootId（事实源）；Commit A 简化：checkpoint 落点同进程读取
    const rec = this.#readRunPrepared(cp.resume.startedRunId ?? cp.runId);
    return rec?.hostBootId ?? '';
  }

  #readRunPrepared(runId: string): { hostBootId: string } | null {
    try {
      const text = readFileSync(join(this.deps.session.sessionDir, `${this.deps.session.id}.jsonl`), 'utf8');
      for (const line of text.split('\n').reverse()) {
        if (!line.includes('"run_record"') || !line.includes('"prepared"')) continue;
        try {
          const rec = JSON.parse(line) as { payload?: { runId?: string; hostBootId?: string } };
          if (rec.payload?.runId === runId) return { hostBootId: rec.payload.hostBootId ?? '' };
        } catch { /* 坏行 */ }
      }
    } catch { /* 文件不可读 */ }
    return null;
  }

  /** run 生命周期一致性扫描（T36）：按 runId 收集 prepared/terminal 事实，判矛盾。
   *  保守方向：任何无法确认的一致性 → corrupt（verify-required），合法终态不受误伤（D/E）。 */
  #lifecycleScan(runId: string): { verdict: 'corrupt-duplicate-prepared' | 'corrupt-terminal-before-prepared' | 'corrupt-contradictory-terminals' | 'valid-terminal' | 'no-terminal' | 'no-prepared'; termination?: RunTermination } {
    let firstPreparedSeq = Number.MAX_SAFE_INTEGER;
    let preparedCount = 0;
    const terminals: Array<{ seq: number; termination: RunTermination }> = [];
    try {
      const text = readFileSync(this.#transcriptPath(), 'utf8');
      for (const l of text.split('\n')) {
        if (!l.includes('"run_record"')) continue;
        try {
          const rec = JSON.parse(l) as { seq?: number; payload?: { phase?: string; runId?: string; termination?: RunTermination } };
          if (rec.payload?.runId !== runId) continue;
          if (rec.payload.phase === 'prepared') {
            preparedCount += 1;
            if (typeof rec.seq === 'number') firstPreparedSeq = Math.min(firstPreparedSeq, rec.seq);
          } else if (rec.payload.phase === 'terminal' && rec.payload.termination !== undefined) {
            terminals.push({ seq: rec.seq ?? 0, termination: rec.payload.termination });
          }
        } catch { /* 坏行：生命周期记录不可完整扫描 → 保守按无法判定处理（no-terminal 走三关，三关内 transcript 态把关） */ }
      }
    } catch { return { verdict: 'no-terminal' }; }
    if (preparedCount > 1) return { verdict: 'corrupt-duplicate-prepared' };
    if (preparedCount === 0) return { verdict: 'no-prepared' };
    if (terminals.length > 0 && terminals.some((x) => x.seq < firstPreparedSeq)) return { verdict: 'corrupt-terminal-before-prepared' };
    if (terminals.length > 0 && new Set(terminals.map((x) => x.termination)).size > 1) return { verdict: 'corrupt-contradictory-terminals' };
    if (terminals.length > 0) return { verdict: 'valid-terminal', termination: terminals[0]!.termination };
    return { verdict: 'no-terminal' };
  }

  #findTerminalSeq(runId: string | undefined): number | null {
    if (runId === undefined) return null;
    try {
      const text = readFileSync(join(this.deps.session.sessionDir, `${this.deps.session.id}.jsonl`), 'utf8');
      for (const line of text.split('\n').reverse()) {
        if (!line.includes('"terminal"')) continue;
        try {
          const rec = JSON.parse(line) as { seq?: number; payload?: { runId?: string } };
          if (rec.payload?.runId === runId) return rec.seq ?? null;
        } catch { /* 坏行 */ }
      }
    } catch { /* 不可读 */ }
    return null;
  }

  /** 游标后扫描：三态 + 是否存在 F3（tool_start/tool_result/assistant 文本） */
  #scanAfterCursor(cp: TaskCheckpoint): { state: 'ok' | 'corrupt'; hasActivity: boolean } {
    if (this.deps.session.transcriptHealth !== 'ok') return { state: 'corrupt', hasActivity: true };
    try {
      const text = readFileSync(join(this.deps.session.sessionDir, `${this.deps.session.id}.jsonl`), 'utf8');
      let hasActivity = false;
      for (const line of text.split('\n')) {
        if (line.trim() === '') continue;
        try {
          const rec = JSON.parse(line) as { seq?: number; kind?: string; payload?: unknown };
          if (typeof rec.seq !== 'number' || rec.seq <= cp.transcriptCursor.lastSeq) continue;
          if (rec.kind === 'tool_start' || rec.kind === 'tool_result') hasActivity = true;
          if (rec.kind === 'message') {
            const m = rec.payload as { role?: string; content?: string };
            if (m?.role === 'assistant' && (m.content ?? '') !== '') hasActivity = true;
          }
        } catch { return { state: 'corrupt', hasActivity: true }; }
      }
      return { state: 'ok', hasActivity };
    } catch {
      return { state: 'corrupt', hasActivity: true };
    }
  }

  #bindingValid(t: TaskState, cp: TaskCheckpoint): { ok: boolean; reason: string; policy?: 'manual-only' } {
    if (cp.resume.authorization !== 'automatic' && cp.resume.authorization !== 'user-approved') {
      return { ok: false, reason: '授权来源非法' };
    }
    if (t.status !== 'active' && t.status !== 'paused' && t.status !== 'paused-exhausted') {
      return { ok: false, reason: `Task 状态 ${t.status} 不可恢复` };
    }
    // 资格复算的额度依据。未预约：当前额度。已预约的自动授权：预约时随 task.json 落盘的快照 quotaBefore——
    // 不从当前额度推导（多次预约、额度变动之下推导不可靠）。快照缺失、非法、或与当前额度对不上 = 无法证明，不放行。
    let budgetForPolicy = t.budget;
    if (cp.resume.startedRunId !== undefined && cp.resume.authorization !== 'user-approved') {
      const qb = cp.resume.quotaBefore;
      if (typeof qb !== 'number' || !Number.isInteger(qb) || qb < 0 || t.budget.autoResumeCount !== qb + 1) {
        return { ok: false, reason: '预约时的额度快照缺失或与当前额度不一致，无法证明授权有效' };
      }
      budgetForPolicy = { ...t.budget, autoResumeCount: qb };
    }
    if (resumePolicyFor(cp.termination, budgetForPolicy) === 'manual-only' && cp.resume.authorization !== 'user-approved') {
      return { ok: false, reason: '恢复资格 manual-only（等用户 resumeTask）', policy: 'manual-only' };
    }
    const rec = t.runs.at(-1);
    if (rec === undefined || rec.status !== 'prepared' || (cp.resume.startedRunId !== undefined && rec.runId !== cp.resume.startedRunId)) {
      return { ok: false, reason: 'RunRecord 与 resume 绑定失配' };
    }
    if (cp.resume.status === 'finished') return { ok: false, reason: 'resume 已 finished' };
    return { ok: true, reason: '' };
  }
}

```

## 5. 测试全文

### tests/submissionIntegration.test.ts（4 例）

```ts
// tests/submissionIntegration.test.ts — T433 集成轮接线测试：brain 装配层接入 Submission 持久化宿主（工厂唯一入口）。
// 验证：①装配→businessView ready→businessView 写入→degraded→lifecycle.recover→ready（宿主显式恢复）
// ②组件对象不扩散（W2.2 硬约束③：businessView 冻结无 recover；Assembly.submission 三键固定；agent 工具面无 submission 恢复能力）
// ③失败降级（rev2 §5.3：持久化门只挡 task 面，对话继续——坏 dbPath 装配仍建成，businessView 恒 unavailable）
// ④taskPersistenceGate 接线（adoptFromRun 新 Submission 受理门：非 ready 全拒）
// ⑤endSession 收口（close 幂等；endSession 后 state 停 unavailable）。
// ⛔ 边界：lifecycle 句柄=宿主装配层独占（本测试以生命周期管理器身份取用）；不传给 agent 工具面。
import { afterAll, describe, expect, test } from 'bun:test';
import { mkdirSync, rmSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { Database } from 'bun:sqlite';
import { PersistenceUnavailableError } from '../desktop/shared/submissionRuntimeHost';
import { loadSettings } from '../src/settings';
import { createAssembly } from '../src/bootstrap';
import { JsonlSession } from '../src/session/jsonl';
import type { LoadedProfiles, ProfileConfig } from '../src/config';

const WS = join(import.meta.dir, '..', 'temporary file', 'zubol-test-submission-integration');
const PROFILE: ProfileConfig = { provider: 'openai', baseUrl: 'http://127.0.0.1:9', apiKey: 'k', model: 'm', maxTokens: 100, temperature: 0 };
const LOADED: LoadedProfiles = { filePath: join(WS, 'cfg.json'), profiles: { fake: PROFILE }, currentName: 'fake' };
const mkOpts = (submissionDataDir: string) => ({
  cwd: WS, loaded: LOADED, currentName: 'fake', currentProfile: PROFILE, mode: 'default' as const,
  settings: loadSettings(WS), onAsk: async () => 'allow', onEvent: () => {}, onNotice: () => {},
  submissionDataDir,
});

afterAll(() => {
  try { rmSync(WS, { recursive: true, force: true }); } catch { /* 残留不阻塞 */ }
});

describe('T433 集成轮：Submission 持久化宿主接线（brain 装配层）', () => {
  test('接线①：装配→ready→businessView 写入→degraded→宿主显式恢复→ready；endSession 收口', async () => {
    mkdirSync(WS, { recursive: true });
    const dir = join(WS, 'sub-happy');
    const assembly = await createAssembly({ ...mkOpts(dir), session: JsonlSession.create(WS, 'm', 'sub-happy') });
    // 装配即接线：businessView 已 ready（启动验证链在装配内完成）
    const bv = assembly.submission.businessView;
    await bv.waitUntilReady(); // 验证链后台推进（装配不阻塞）——verifying 期挂等待，ready 时被解决
    expect(bv.state).toBe('ready');
    expect(assembly.submission.epoch).not.toBe('');
    // businessView 写入（task 面入口）
    expect(bv.recordInitial({ requestId: 'int-1', sessionId: 's', clientId: 'c', runtimeEpoch: assembly.submission.epoch, sequence: 1, textSha256: 'd'.repeat(64) }, 'accepted', 100).ok).toBe(true);
    const pA = bv.getProjection();
    const pB = bv.getProjection();
    expect(pB.submissions.length).toBe(1);
    // 受理门定位（GPT 集成验收 P2）：ready 态过门建 active Task（供 degraded 复用断言）
    const adopted = await assembly.taskOrchestrator.adoptFromRun('gate probe', 'run-gate-1');
    expect(adopted.taskId).not.toBe('');
    // W2.3 验收后追加：真实 degraded → 宿主句柄 lifecycle.recover → ready（GPT 集成验收 P1：独立连接制造真实 busy 故障）
    const holder = new Database(join(dir, 'submission.db')); // 独立 SQLite 连接
    holder.exec('BEGIN IMMEDIATE'); // 占写锁
    const rBusy = bv.recordInitial({ requestId: 'int-2', sessionId: 's', clientId: 'c', runtimeEpoch: assembly.submission.epoch, sequence: 2, textSha256: 'd'.repeat(64) }, 'accepted', 110);
    expect(rBusy.ok).toBe(false);
    expect(!rBusy.ok && !('unknown' in rBusy) && rBusy.reason).toBe('busy');
    expect(bv.state).toBe('degraded'); // busy → degraded（T5/W2-05）
    expect(bv.getProjection).toThrow(PersistenceUnavailableError); // degraded 业务投影关闭（GPT 7.2）
    // degraded 下 adoptFromRun 复用现有 Task：不过持久化门（门只拦新建——GPT 修正语义）
    try {
      const reused = await assembly.taskOrchestrator.adoptFromRun('gate probe again', 'run-gate-2');
      console.log('[DBG-REUSE] taskId:', reused.taskId, 'adopted:', adopted.taskId);
      expect(reused.taskId).toBe(adopted.taskId);
    } catch (e) {
      console.log('[DBG-REUSE-ERR]', (e as Error).name, '|', (e as Error).message, '\n', (e as Error).stack?.split('\n').slice(0, 5).join('\n'));
      throw e;
    }
    holder.exec('COMMIT'); // 释放写锁
    holder.close();
    // 宿主句柄显式恢复（装配层 lifecycle.recover = 恢复控制器→路径 A reopen+全链重验）
    await assembly.submission.lifecycle.recover();
    expect(bv.state).toBe('ready');
    expect(bv.getProjection().submissions.length).toBe(1); // 恢复后原有业务数据仍在
    expect(bv.getProjection().submissions[0]!.identity.requestId).toBe('int-1');
    // endSession 收口：close 幂等 + state 停 unavailable
    await assembly.endSession();
    expect(bv.state).toBe('unavailable');
    await assembly.endSession(); // 幂等
    expect(bv.state).toBe('unavailable');
  });

  test('接线②：组件对象不扩散（W2.2 硬约束③）——businessView 冻结无 recover；submission 三键固定；工具面无 submission 能力', async () => {
    mkdirSync(WS, { recursive: true });
    const dir = join(WS, 'sub-containment');
    const assembly = await createAssembly({ ...mkOpts(dir), session: JsonlSession.create(WS, 'm', 'sub-containment') });
    const bv = assembly.submission.businessView;
    expect(Object.isFrozen(bv)).toBe(true);
    expect('recover' in bv).toBe(false);
    expect((bv as unknown as Record<string, unknown>).recover).toBeUndefined();
    expect(bv.writeGuard).toBeDefined();
    // Assembly.submission 三键固定（businessView/epoch/lifecycle）——组件对象（host/recovery 原引用）不出现
    expect(Object.keys(assembly.submission).sort()).toEqual(['businessView', 'epoch', 'lifecycle']);
    expect((assembly.submission as unknown as Record<string, unknown>).host).toBeUndefined();
    expect((assembly.submission as unknown as Record<string, unknown>).recovery).toBeUndefined();
    // lifecycle 句柄只含 recover/close（生命周期管理器独占；宿主层持有）
    expect(Object.keys(assembly.submission.lifecycle).sort()).toEqual(['close', 'recover']);
    // agent 工具面无 submission 能力（工具清单不含恢复/宿主类工具）
    const toolNames = assembly.executor.toolDefs().map((t) => t.name);
    expect(toolNames.some((n) => /submission|recover|lifecycle/i.test(n))).toBe(false);
    await assembly.endSession();
  });

  test('接线③：失败降级（rev2 §5.3，GPT 补修扩：目录创建失败同入降级保护）——submissionDataDir 父路径为普通文件→装配仍建成；businessView 恒 unavailable；对话面完整', async () => {
    mkdirSync(WS, { recursive: true });
    const blocked = join(WS, 'sub-dir-blocked');
    writeFileSync(blocked, 'plain file'); // 父路径=普通文件 → mkdirSync(submissionDir) 必失败（GPT P1 目录失败路径）
    const dir = join(blocked, 'submission');
    const assembly = await createAssembly({ ...mkOpts(dir), session: JsonlSession.create(WS, 'm', 'sub-broken') });
    // 降级 businessView：恒 unavailable（rev2 §5.3——持久化门只挡 task 面，对话继续）
    const bv = assembly.submission.businessView;
    expect(bv.state).toBe('unavailable');
    expect(() => bv.recordInitial({ requestId: 'int-d1', sessionId: 's', clientId: 'c', runtimeEpoch: assembly.submission.epoch, sequence: 1, textSha256: 'd'.repeat(64) }, 'accepted', 100)).toThrow();
    await expect(bv.waitUntilReady()).rejects.toThrow();
    expect(() => bv.getProjection()).toThrow();
    // 对话面不受影响：agent/executor 完整在场
    expect(assembly.agent).toBeDefined();
    expect(assembly.executor.toolDefs().length).toBeGreaterThan(0);
    // taskPersistenceGate 接线：非 ready 下新 Submission 受理门拒（PersistenceUnavailableError 从门抛出）
    let gateThrew = '';
    try {
      await assembly.taskOrchestrator.adoptFromRun('gate probe', 'run-gate-probe');
    } catch (e) {
      gateThrew = (e as Error).name;
    }
    expect(['PersistenceUnavailableError', 'Error']).toContain(gateThrew);
    await assembly.endSession();
  });

  test('接线⑤（GPT 补修 P1）：startTask 创建路径过持久化门——Host 非 ready 时 startTask 拒；旧 Task 状态在门拒前后不变、无新 Task', async () => {
    // 独立 cwd：TaskStore 目录按 sessionDirFor(cwd) 隔离——排除其他接线用例的 task.json 残留干扰
    const ws5 = join(WS, 'ws-starttask-gate');
    mkdirSync(ws5, { recursive: true });
    const dir = join(ws5, 'sub-st-gate');
    const assembly = await createAssembly({
      cwd: ws5, loaded: LOADED, currentName: 'fake', currentProfile: PROFILE, mode: 'default',
      settings: loadSettings(ws5), session: JsonlSession.create(ws5, 'm', 'st-gate'), onAsk: async () => 'allow', onEvent: () => {}, onNotice: () => {},
      submissionDataDir: dir,
    });
    const bv = assembly.submission.businessView;
    await bv.waitUntilReady();
    expect(bv.state).toBe('ready');
    // ready 态：第一次 startTask 过门建 Task A（fake provider 拒连 → Run 快速终结；Task 档落盘）
    const first = await assembly.taskOrchestrator.startTask('first task (provider rejects quickly)');
    expect(first.taskId).not.toBe('');
    const { TaskStore } = await import('../src/task/store');
    const store = new TaskStore(assembly.session.sessionDir);
    const statusBefore = (() => {
      const ld = store.load(first.taskId, assembly.session.id);
      return ld !== null && ld.kind === 'ok' ? ld.state.status : undefined;
    })();
    // 制造真实 busy → degraded（独立连接占写锁）
    const holder = new Database(join(dir, 'submission.db'));
    holder.exec('BEGIN IMMEDIATE');
    const rBusy = bv.recordInitial({ requestId: 'int-st1', sessionId: 's', clientId: 'c', runtimeEpoch: assembly.submission.epoch, sequence: 2, textSha256: 'd'.repeat(64) }, 'accepted', 200);
    expect(rBusy.ok).toBe(false);
    expect(bv.state).toBe('degraded');
    // 非 ready 下 startTask：持久化门拒（新建 Task 入口与 adoptFromRun 同一约束，不得因入口不同绕过）
    let gateErr = '(no throw)';
    try {
      await assembly.taskOrchestrator.startTask('second task must be refused');
    } catch (e) {
      gateErr = `${(e as Error).name}: ${(e as Error).message}`;
    }
    expect(gateErr).toContain('scheduler start refused');
    // 旧 Task 状态在门拒前后不变（门拒发生在任何 Task 状态修改之前——GPT「旧 Task 未被暂停」的等价硬断言）+无新 Task
    const statusAfter = (() => {
      const ld = store.load(first.taskId, assembly.session.id);
      return ld !== null && ld.kind === 'ok' ? ld.state.status : undefined;
    })();
    expect(statusAfter).toBe(statusBefore);
    const ids = store.listTaskIds();
    expect(ids.length).toBe(1);
    expect(ids[0]).toBe(first.taskId);
    holder.exec('COMMIT');
    holder.close();
    // 宿主显式恢复 → ready（busy 可恢复）
    await assembly.submission.lifecycle.recover();
    expect(bv.state).toBe('ready');
    await assembly.endSession();
  });
});

```

### tests/submissionRuntimeArchitecture.test.ts（4 例，零改动回归确认）

```ts
// tests/submissionRuntimeArchitecture.test.ts — T433-B W2.1 六轮 P1-2：架构级能力隔离测试（模块边界重设计版）。
// 六轮设计：业务面模块（submissionRuntimeHost.ts）=纯类型+业务门禁（运行时值导出仅两个无能力类）；
// 能力（Host 类+唯一工厂）物理上只在生命周期专用模块 submissionRuntimeLifecycle.ts（类 type-only 导出，运行时拿不到类）。
// 强制内容：①desktop/ 业务源码（.ts/.tsx/.mjs/.cjs/.js）不得 import 生命周期专用模块/工厂
// ②业务面模块公开面零能力入口（独立进程枚举验证——Host 先加载，攻击方无可抢先对象）
// ③生命周期专用模块运行时导出面=唯一工厂一个值（类 type-only 不可及，伪造 gate/moduleUrl 入口不存在）
// ④独立进程全序验证：攻击视角抢先=失败 → 生命周期管理器视角构造/恢复=成功
// ⑤生命周期能力健全。
// 口径（GPT）：同进程模块边界不是对恶意代码的安全沙箱——本测试落实可靠的架构能力隔离。
import { describe, expect, test } from 'bun:test';
import { mkdtempSync, readFileSync, readdirSync, statSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { pathToFileURL } from 'node:url';
import { createSubmissionRuntimeHostComponents } from '../desktop/shared/submissionRuntimeLifecycle';

const DESKTOP = join(import.meta.dir, '..', 'desktop');
const SHARED = join(DESKTOP, 'shared');
const LIFECYCLE_MODULE = join(SHARED, 'submissionRuntimeLifecycle.ts');
const BUSINESS_MODULE = join(SHARED, 'submissionRuntimeHost.ts');
const SOURCE_EXTENSIONS = ['.ts', '.tsx', '.mjs', '.cjs', '.js'];

/** 递归收集 desktop/ 下全部业务源码文件（覆盖 .ts/.tsx/.mjs/.cjs/.js）。 */
const collectSourceFiles = (dir: string): string[] => {
  const out: string[] = [];
  for (const name of readdirSync(dir)) {
    const full = join(dir, name);
    if (statSync(full).isDirectory()) out.push(...collectSourceFiles(full));
    else if (SOURCE_EXTENSIONS.some((ext) => name.endsWith(ext))) out.push(full);
  }
  return out;
};

describe('T433-B W2.1 六轮 P1-2：Runtime 能力隔离（架构级）', () => {
  test('边界①：desktop/ 业务源码（生命周期专用模块除外）不存在任何工厂/生命周期模块引用', () => {
    const offenders: string[] = [];
    for (const file of collectSourceFiles(DESKTOP)) {
      const src = readFileSync(file, 'utf8');
      if (file === LIFECYCLE_MODULE) continue; // 生命周期管理器专用模块=唯一合法能力所在地
      if (file === BUSINESS_MODULE) {
        // 业务面=符号零定义方：只检查反向值 import（循环依赖=边界破坏；type-only import 编译后擦除不构成运行时循环）
        if (/from\s+'\.\/submissionRuntimeLifecycle'/.test(src.replace(/import type[^\n]+/g, ''))) offenders.push(file);
        continue;
      }
      if (src.includes('submissionRuntimeLifecycle') || src.includes('createSubmissionRuntimeHostComponents')) {
        offenders.push(file);
      }
    }
    expect(offenders).toEqual([]);
  });

  test('边界②：业务面模块公开面零能力入口——运行时值导出仅两个无能力类，无任何构造/签发/注册符号', async () => {
    const hostNS = await import('../desktop/shared/submissionRuntimeHost');
    void hostNS;
    const keys = Object.keys(hostNS).sort();
    // 公开面白名单：PersistenceUnavailableError + RuntimeWriteGuard（均无构造 Host/取得 recovery 的能力）
    expect(keys).toEqual(['PersistenceUnavailableError', 'RuntimeWriteGuard']);
    const capPattern = /create|construct|factory|open|register|channel|gate|issue|sign/i;
    expect(keys.filter((k) => capPattern.test(k))).toEqual([]); // 五轮被点名的抢先签发入口在新边界下不存在
  });

  test('边界③（GPT 五轮指令 5：独立模块加载上下文）——攻击视角抢先=失败，生命周期管理器视角构造/恢复=成功', async () => {
    const dir = mkdtempSync(join(tmpdir(), 'zubol-arch-probe-'));
    const probePath = join(dir, 'probe.ts');
    const dbPath = join(dir, 'probe.db');
    const hostUrl = pathToFileURL(BUSINESS_MODULE).href;
    const lifecycleUrl = pathToFileURL(LIFECYCLE_MODULE).href;
    // 独立进程全序（GPT：Host 首先加载→攻击方尝试抢先→必须失败→Lifecycle 正常加载→成功构造、恢复）：
    // ①攻击视角：业务面模块公开面枚举——无任何能力符号可调（伪造 moduleUrl/伪造 gate 的入口在新边界下不存在）
    // ②生命周期管理器视角：专用模块工厂构造→start→ready→故障→恢复→ready→close
    const probe = `
      const hostNS = await import(${JSON.stringify(hostUrl)});
      const keys = Object.keys(hostNS);
      const capPattern = /create|construct|factory|open|register|channel|gate|issue|sign/i;
      const caps = keys.filter((k) => capPattern.test(k));
      if (caps.length > 0) { console.log('ATTACK-SUCCEEDED: ' + caps.join(',')); process.exit(1); }
      if (keys.length !== 2 || !keys.includes('PersistenceUnavailableError') || !keys.includes('RuntimeWriteGuard')) {
        console.log('ATTACK-SUCCEEDED: unexpected exports ' + keys.join(',')); process.exit(1);
      }
      console.log('ATTACK-FAILED: business module exposes no capability entry');
      const lcKeys = Object.keys(await import(${JSON.stringify(lifecycleUrl)}));
      if (lcKeys.length !== 1 || lcKeys[0] !== 'createSubmissionRuntimeHostComponents') {
        console.log('LC-EXPORTS-UNEXPECTED: ' + lcKeys.join(',')); process.exit(1);
      }
      const lc = await import(${JSON.stringify(lifecycleUrl)});
      const { host, recovery } = lc.createSubmissionRuntimeHostComponents({ dbPath: ${JSON.stringify(dbPath)}, epoch: 'epoch-probe' });
      await host.start();
      if (host.state !== 'ready') { console.log('LC-STATE: ' + host.state); process.exit(1); }
      host.handleStoreFailure({ kind: 'busy' });
      await recovery.recover();
      if (host.state !== 'ready') { console.log('LC-RECOVER: ' + host.state); process.exit(1); }
      host.close();
      console.log('LIFECYCLE-OK');
      process.exit(0);
    `;
    writeFileSync(probePath, probe, 'utf8');
    const proc = Bun.spawn(['bun', probePath], { stdout: 'pipe', stderr: 'pipe' });
    const [stdout, stderr, code] = await Promise.all([new Response(proc.stdout).text(), new Response(proc.stderr).text(), proc.exited]);
    expect(stderr).toBe('');
    expect(code).toBe(0);
    expect(stdout).toContain('ATTACK-FAILED'); // 攻击视角：业务面公开面无能力入口（伪造 moduleUrl/gate 入口不存在——非测试顺序问题，公开面本就没有）
    expect(stdout).toContain('LIFECYCLE-OK'); // 生命周期管理器视角：正常加载并成功构造与恢复
  });

  test('边界④：生命周期专用模块导出面=唯一工厂一个值（类 type-only 不可及）；生命周期能力健全', async () => {
    const lcNS = await import('../desktop/shared/submissionRuntimeLifecycle');
    expect(Object.keys(lcNS)).toEqual(['createSubmissionRuntimeHostComponents']); // 唯一运行时导出
    expect((lcNS as unknown as Record<string, unknown>).SubmissionRuntimeHost).toBeUndefined(); // 类不可及（type-only）——伪造 gate/直调配对构造的入口不存在
    const dir = mkdtempSync(join(tmpdir(), 'zubol-arch3-'));
    const dbPath = join(dir, 'arch-lifecycle.db');
    const { host, recovery } = createSubmissionRuntimeHostComponents({ dbPath, epoch: 'epoch-arch-lc' });
    await host.start();
    expect(host.state).toBe('ready');
    host.handleStoreFailure({ kind: 'busy' });
    await recovery.recover();
    expect(host.state).toBe('ready');
    const bv = host.businessView;
    expect(bv.state).toBe('ready');
    host.close();
    await expect(recovery.recover()).rejects.toThrow(/host closed/); // close 后拒绝
  });
});

```

## 6. 验证（生成器实跑提取）

- `bun test` 全量：**919 pass / 1 fail**（90 文件；4083 断言；submissionIntegration **4/4**+submissionRuntimeHost 36/36+submissionRuntimeArchitecture 4/4+submissionStore 34/34）（环境性申报：1 个 fail 全部为 brain.test 帧等待用例——fae0820 无改动基线经 git stash A-B 三连对照同样必挂，属当前机器环境回归，与集成接线无关；全部逻辑测试单文件全绿）
- 根 tsconfig `tsc --noEmit` 零错
- 最终提交：**`ba09704`**（改动 2 文件 +56/-0）

## 7. 待 GPT 裁决（本轮）

1. **P1 闭合 → 集成验收通过 → 集成轮后续**（调度器门全面接线=taskOrchestrator 写入口逐点过门+serve/REPL 双入口对齐——再后 UX-01A；禁令与五条接线硬约束不变）
2. §1 startTask 门位置（暂停旧 Task 前）与接线⑤四段断言是否满足 GPT 补修指令的顺序要求
3. 守则 52-53 记录在案
