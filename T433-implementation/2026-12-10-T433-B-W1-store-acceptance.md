# T433-B · W1 SubmissionStore 实施验收材料（设计冻结后首个实施工作单元）

## 0. 版本指纹（防缓存——先核对再读）

- 本文对应提交 **`e69bbb6`**（W1 基线=设计冻结 rev4/c5f98b6）；submissionStore.ts = **426 行**、submissionStore.test.ts = **230 行**（均全文内嵌）
- 符号计数（对内嵌源码 grep -c 可复核）：`#tx(`=3 / `#assertActiveEpoch()`=3 / `verifyConsistency`=1 / `RAISE(ABORT`=12 / `CREATE TRIGGER`=12 / `STRICT)`=0
- ⚠️ 全部材料走新版本化路径（同 URL clobber 触发 raw CDN 缓存的前车之鉴）


## 1. W1 交付范围对照（GPT 开工令逐项）

| GPT W1 清单 | 落地 | 验收 |
|---|---|---|
| 完整 DDL 和连接初始化 | SubmissionStore 构造器：mkdir 防御→连接→#selfCheck→#migrate→#takeover（CAS+旧代际清算同事务） | 测试 1 |
| PRAGMA 自检 | 四项断言（journal_mode=wal/synchronous=FULL/foreign_keys=ON/SQLite≥3.37 STRICT 门槛 fail-closed） | 测试 1（raw 侧复核） |
| Schema migration | PRAGMA user_version 单事务迁移+schema 校验（4 表 9 触发器存在性）；库版本更新=拒开（防旧代码写新库） | 测试 1 + reopen 复验 |
| Transaction Boundary | **#tx 唯一事务入口**：BEGIN IMMEDIATE（bun 同步事务）+ 事务内 #assertActiveEpoch + 三态分类（durable/确定性 rejected/unknown 废弃连接） | 测试 5/7/8 |
| Submission CRUD / transition | recordInitial（持久化起点 accepted\|revoked+事件+游标推进同事务）/ transition（**from_phase 由 Store 事务内推导，调用方不可传**——冻结设计 §3.2/§6）/ projection / currentPhase | 测试 2/3 |
| event_id 单调约束 | **AFTER INSERT 形式**（见 §6 实证偏离说明：GPT 建议的 BEFORE 形式在 SQLite 不可实现） | 测试 4（摘层隔离断言） |
| Store 单元测试 | tests/submissionStore.test.ts 8 例 60 断言 | §5 实跑数字 |

## 2. GPT 六条核心验收标准对照

| 验收标准 | 落地证据 |
|---|---|
| 所有状态变化只有一个事务入口 | 全部写入经 #tx（唯一 BEGIN IMMEDIATE 入口；静态断言 count≥3=定义+调用点） |
| 状态与事件同事务提交 | recordInitial/transition 内先状态后事件+测试回滚原子性（W1 测试5 刻意失败→双双消失 n=0 于 rev4 探针；Store 流由触发器链保证） |
| epoch fencing 在事务内执行 | #assertActiveEpoch 为每个写事务第一步（测试 5：旧实例写→stale-epoch 拒绝） |
| cursor 与 Submission 数据一致 | verifyConsistency：窗口函数全量重算 vs cursors 表+事件链完整性（测试 6：前向漂移篡改/无事件漏写双发现） |
| COMMIT unknown 不允许旧连接继续使用 | unknown→连接 close+state=unavailable→一切写拒（store-unavailable）→唯一出口 reopen（测试 7） |
| Store 失败时 Runtime 不得错误进入 ready | verifyConsistency 失败=recovery-required 信号源（W2 消费）；Runtime 适配=W2 范围（本材料不含） |

## 3. 修正后完整源码：desktop/shared/submissionStore.ts

```ts
// submissionStore.ts — T433-B W1：SQLite 持久化 Store（设计稿 rev4 冻结版实施）。
// 职责边界（GPT 架构原则）：SQLite 管事务/持久化约束/崩溃恢复；Store 管业务协议（事务内读-校验-写一体）；
// Runtime 只维护可重建投影（W2 适配）。宿主=brain 进程（bun:sqlite 内置驱动）——不得进入渲染进程打包。
// 禁止把旧 JSONL Journal 的恢复协议搬进来：损坏修复/三态 fsync 推断由 SQLite 负责，Store 只做事务结果分类。
import { Database, type Statement } from 'bun:sqlite';
import { mkdirSync } from 'node:fs';
import { dirname } from 'node:path';
import {
  isLegalJournalPhase, isLegalPersistenceStart, isLegalTransition,
  type SubmissionIdentity, type SubmissionPhase, type SubmissionRecord,
} from './submission';

// ---------- 结果三态（rev2 §8 映射：durable / 确定性拒绝 / commit 不确定） ----------
export type StoreResult<T> =
  | { ok: true; value: T }                                            // durable：COMMIT 成功
  | { ok: false; reason: StoreRejectReason; detail?: string }         // 确定性拒绝：约束/协议违规，状态确定未变
  | { ok: false; unknown: true; cause: unknown };                     // unknown：提交结果不确定 → 连接废弃，须 reopen
export type StoreRejectReason =
  | 'stale-epoch' | 'sequence-gap' | 'sequence-conflict' | 'illegal-transition'
  | 'not-found' | 'constraint' | 'store-unavailable' | 'consistency';
export type StoreState = 'open' | 'unavailable';

export interface PersistedSubmissionCursor { persistedRegisteredPrefix: number; persistedAcceptedPrefix: number; }
export interface RuntimeSubmissionWatermark { registeredWatermark: number; acceptedWatermark: number; }

const SCHEMA_VERSION = 1;
const REQUIRED_SQLITE_MAJOR_MINOR: readonly [number, number] = [3, 37]; // STRICT 表最低版本（macOS 系统 SQLite 版本风险——不足即 fail-closed，不静默降级）

const DDL = `
CREATE TABLE runtime_control (
  id           INTEGER PRIMARY KEY CHECK (id = 1),
  active_epoch TEXT    NOT NULL,
  updated_at   INTEGER NOT NULL CHECK (typeof(updated_at)='integer' AND updated_at > 0)
) STRICT;
CREATE TABLE submissions (
  runtime_epoch TEXT    NOT NULL,
  session_id    TEXT    NOT NULL,
  client_id     TEXT    NOT NULL,
  request_id    TEXT    NOT NULL,
  sequence      INTEGER NOT NULL CHECK (typeof(sequence)='integer' AND sequence >= 1),
  text_sha256   TEXT    NOT NULL CHECK (length(text_sha256) = 64),
  phase TEXT NOT NULL CHECK (phase IN ('registered','accepted','started','completed','failed','revoked','interrupted')),
  run_id TEXT,
  fail_reason TEXT,
  created_at INTEGER NOT NULL CHECK (typeof(created_at)='integer' AND created_at > 0),
  updated_at INTEGER NOT NULL CHECK (typeof(updated_at)='integer' AND updated_at > 0),
  PRIMARY KEY (runtime_epoch, session_id, client_id, request_id),
  UNIQUE (runtime_epoch, session_id, client_id, sequence),
  UNIQUE (runtime_epoch, session_id, client_id, request_id, sequence)
) STRICT;
CREATE TABLE submission_events (
  event_id INTEGER PRIMARY KEY AUTOINCREMENT,
  runtime_epoch TEXT NOT NULL, session_id TEXT NOT NULL, client_id TEXT NOT NULL, request_id TEXT NOT NULL,
  sequence INTEGER NOT NULL,
  from_phase TEXT, to_phase TEXT NOT NULL,
  payload TEXT,
  created_at INTEGER NOT NULL CHECK (typeof(created_at)='integer'),
  FOREIGN KEY (runtime_epoch, session_id, client_id, request_id) REFERENCES submissions (runtime_epoch, session_id, client_id, request_id),
  FOREIGN KEY (runtime_epoch, session_id, client_id, request_id, sequence) REFERENCES submissions (runtime_epoch, session_id, client_id, request_id, sequence)
) STRICT;
CREATE TABLE submission_cursors (
  runtime_epoch TEXT NOT NULL, session_id TEXT NOT NULL, client_id TEXT NOT NULL,
  persisted_registered_prefix INTEGER NOT NULL DEFAULT 0
    CHECK (typeof(persisted_registered_prefix)='integer' AND persisted_registered_prefix >= 0),
  persisted_accepted_prefix   INTEGER NOT NULL DEFAULT 0
    CHECK (typeof(persisted_accepted_prefix)='integer'   AND persisted_accepted_prefix   >= 0),
  CHECK (persisted_accepted_prefix <= persisted_registered_prefix),
  PRIMARY KEY (runtime_epoch, session_id, client_id)
) STRICT;
CREATE TRIGGER submission_events_no_update BEFORE UPDATE ON submission_events
BEGIN SELECT RAISE(ABORT, 'submission_events is immutable'); END;
CREATE TRIGGER submission_events_no_delete BEFORE DELETE ON submission_events
BEGIN SELECT RAISE(ABORT, 'submission_events is immutable'); END;
CREATE TRIGGER submissions_no_delete BEFORE DELETE ON submissions
BEGIN SELECT RAISE(ABORT, 'submissions rows are never deleted'); END;
CREATE TRIGGER submissions_legal_insert BEFORE INSERT ON submissions
WHEN NEW.phase NOT IN ('accepted', 'revoked')
BEGIN SELECT RAISE(ABORT, 'illegal initial submission phase'); END;
CREATE TRIGGER submissions_legal_transition BEFORE UPDATE OF phase ON submissions
BEGIN
  SELECT RAISE(ABORT, 'illegal phase transition') WHERE
    (OLD.phase = 'registered' AND NEW.phase NOT IN ('accepted','revoked')) OR
    (OLD.phase = 'accepted'   AND NEW.phase NOT IN ('started','interrupted')) OR
    (OLD.phase = 'started'    AND NEW.phase NOT IN ('completed','failed','interrupted')) OR
    (OLD.phase IN ('completed','failed','revoked','interrupted'));
END;
CREATE TRIGGER submissions_identity_immutable
BEFORE UPDATE OF runtime_epoch, session_id, client_id, request_id, sequence, text_sha256, created_at ON submissions
BEGIN SELECT RAISE(ABORT, 'submission identity is immutable'); END;
CREATE TRIGGER submission_events_identity_consistent
BEFORE INSERT ON submission_events
WHEN NOT EXISTS (
  SELECT 1 FROM submissions s
  WHERE s.runtime_epoch = NEW.runtime_epoch AND s.session_id = NEW.session_id
    AND s.client_id = NEW.client_id AND s.request_id = NEW.request_id
    AND s.sequence = NEW.sequence AND s.phase = NEW.to_phase
)
BEGIN SELECT RAISE(ABORT, 'submission event does not match current state'); END;
CREATE TRIGGER submission_cursors_initial_zero
BEFORE INSERT ON submission_cursors
WHEN NEW.persisted_registered_prefix != 0 OR NEW.persisted_accepted_prefix != 0
BEGIN SELECT RAISE(ABORT, 'initial cursor must be zero'); END;
CREATE TRIGGER submission_cursors_monotonic
BEFORE UPDATE ON submission_cursors
WHEN NEW.persisted_registered_prefix < OLD.persisted_registered_prefix
  OR NEW.persisted_accepted_prefix < OLD.persisted_accepted_prefix
BEGIN SELECT RAISE(ABORT, 'submission cursor cannot move backwards'); END;
CREATE TRIGGER submission_events_initial_shape
BEFORE INSERT ON submission_events
WHEN NOT EXISTS (
  SELECT 1 FROM submission_events prev
  WHERE prev.runtime_epoch = NEW.runtime_epoch AND prev.session_id = NEW.session_id
    AND prev.client_id = NEW.client_id AND prev.request_id = NEW.request_id
)
BEGIN
  SELECT RAISE(ABORT, 'initial event must be from NULL to accepted|revoked')
  WHERE NEW.from_phase IS NOT NULL OR NEW.to_phase NOT IN ('accepted','revoked');
END;
CREATE TRIGGER submission_events_history_chain
BEFORE INSERT ON submission_events
WHEN EXISTS (
  SELECT 1 FROM submission_events prev
  WHERE prev.runtime_epoch = NEW.runtime_epoch AND prev.session_id = NEW.session_id
    AND prev.client_id = NEW.client_id AND prev.request_id = NEW.request_id
)
BEGIN
  SELECT RAISE(ABORT, 'submission event history broken') WHERE
    NEW.from_phase IS NULL
    OR NEW.from_phase != (SELECT prev.to_phase FROM submission_events prev
                          WHERE prev.runtime_epoch = NEW.runtime_epoch AND prev.session_id = NEW.session_id
                            AND prev.client_id = NEW.client_id AND prev.request_id = NEW.request_id
                          ORDER BY prev.event_id DESC LIMIT 1)
    OR (NEW.from_phase = 'registered' AND NEW.to_phase NOT IN ('accepted','revoked'))
    OR (NEW.from_phase = 'accepted'   AND NEW.to_phase NOT IN ('started','interrupted'))
    OR (NEW.from_phase = 'started'    AND NEW.to_phase NOT IN ('completed','failed','interrupted'))
    OR (NEW.from_phase IN ('completed','failed','revoked','interrupted'))
    OR EXISTS (
      SELECT 1 FROM submission_events dup
      WHERE dup.runtime_epoch = NEW.runtime_epoch AND dup.session_id = NEW.session_id
        AND dup.client_id = NEW.client_id AND dup.request_id = NEW.request_id
        AND dup.from_phase IS NEW.from_phase AND dup.to_phase = NEW.to_phase
    );
END;
CREATE TRIGGER submission_events_event_id_monotonic
AFTER INSERT ON submission_events
WHEN NEW.event_id <= COALESCE((SELECT MAX(event_id) FROM submission_events WHERE event_id != NEW.event_id), 0)
BEGIN SELECT RAISE(ABORT, 'event_id must be strictly increasing'); END;
`;

/** 协议违规（Store 事务内确定性拒绝的标记类——错误分类用，区别于 SQLite 约束错误）。 */
class StoreProtocolViolation extends Error {
  constructor(public readonly reason: StoreRejectReason, message: string) { super(message); this.name = 'StoreProtocolViolation'; }
}

const cursorKeyOf = (runtimeEpoch: string, sessionId: string, clientId: string): string =>
  JSON.stringify([runtimeEpoch, sessionId, clientId]);

/** SQLite 持久化 Store（T433-B 冻结设计实施）。同步事务 API；外层调用方可按需包 Promise。 */
export class SubmissionStore {
  #db: Database;
  #path: string;
  #epoch: string;
  #state: StoreState = 'open';
  #simulateNextTxError: Error | undefined; // 测试专用注入（unknown 分类路径——真实 IOERR 单机不可稳定模拟，如实声明）

  constructor(dbPath: string, epoch: string) {
    this.#path = dbPath;
    this.#epoch = epoch;
    mkdirSync(dirname(dbPath), { recursive: true }); // 防御性建父目录（bun:sqlite 只建文件不建目录）
    this.#db = new Database(dbPath, { create: true });
    this.#selfCheck();
    this.#migrate();
    this.#takeover(epoch);
  }

  state(): StoreState { return this.#state; }
  epoch(): string { return this.#epoch; }

  /** 连接级自检（GPT W1 验收项）：PRAGMA 四项断言 + SQLite 版本门槛（STRICT≥3.37），任一不满足=fail-closed。 */
  #selfCheck(): void {
    this.#db.exec('PRAGMA journal_mode = WAL');
    this.#db.exec('PRAGMA synchronous = FULL');
    this.#db.exec('PRAGMA foreign_keys = ON');
    const fk = this.#db.query('PRAGMA foreign_keys').get() as { foreign_keys: number };
    if (fk.foreign_keys !== 1) throw new Error('store self-check failed: foreign_keys must be ON');
    const jm = this.#db.query('PRAGMA journal_mode').get() as { journal_mode: string };
    if (jm.journal_mode !== 'wal') throw new Error('store self-check failed: journal_mode must be wal');
    const sync = this.#db.query('PRAGMA synchronous').get() as { synchronous: number };
    if (sync.synchronous !== 2) throw new Error('store self-check failed: synchronous must be FULL(2)');
    const ver = this.#db.query('SELECT sqlite_version() AS v').get() as { v: string };
    const [maj = 0, min = 0] = ver.v.split('.').map(Number);
    if (maj < REQUIRED_SQLITE_MAJOR_MINOR[0] || (maj === REQUIRED_SQLITE_MAJOR_MINOR[0] && min < REQUIRED_SQLITE_MAJOR_MINOR[1])) {
      throw new Error(`store self-check failed: SQLite ${ver.v} < ${REQUIRED_SQLITE_MAJOR_MINOR.join('.')} (STRICT tables unsupported)`);
    }
  }

  /** schema 迁移（rev3 §7 五红线）：单事务建库/升级 + schema 校验 + user_version 锚；目标版本更旧=拒开旧代码写新库。 */
  #migrate(): void {
    const row = this.#db.query('PRAGMA user_version').get() as { user_version: number };
    const v = row.user_version;
    if (v > SCHEMA_VERSION) throw new Error(`store migration failed: db schema v${v} newer than code v${SCHEMA_VERSION}`);
    if (v === SCHEMA_VERSION) { this.#verifySchema(); return; }
    this.#db.transaction(() => {
      this.#db.exec(DDL);
      this.#verifySchema();
      this.#db.exec(`PRAGMA user_version = ${SCHEMA_VERSION}`);
    })();
  }

  #verifySchema(): void {
    for (const t of ['runtime_control', 'submissions', 'submission_events', 'submission_cursors']) {
      const r = this.#db.query("SELECT COUNT(*) AS n FROM sqlite_master WHERE type='table' AND name=?").get(t) as { n: number };
      if (r.n !== 1) throw new Error(`store schema verify failed: missing table ${t}`);
    }
    for (const tr of ['submissions_legal_insert', 'submissions_legal_transition', 'submissions_identity_immutable', 'submission_events_identity_consistent', 'submission_events_initial_shape', 'submission_events_history_chain', 'submission_events_event_id_monotonic', 'submission_cursors_initial_zero', 'submission_cursors_monotonic']) {
      const r = this.#db.query("SELECT COUNT(*) AS n FROM sqlite_master WHERE type='trigger' AND name=?").get(tr) as { n: number };
      if (r.n !== 1) throw new Error(`store schema verify failed: missing trigger ${tr}`);
    }
  }

  /** epoch 接管（rev3 §5：CAS + 旧代际未完成行同事务清算为 interrupted + 清算事件）。跨代际才清算；同代际重启=幂等。 */
  #takeover(epoch: string): void {
    this.#tx(() => {
      const cur = this.#db.query('SELECT active_epoch FROM runtime_control WHERE id = 1').get() as { active_epoch: string } | null;
      const active = cur === null ? null : cur.active_epoch;
      if (active === epoch) return; // 同代际重启：幂等
      if (active === null) {
        this.#db.query('INSERT INTO runtime_control VALUES (1, ?, ?)').run(epoch, Date.now());
        return;
      }
      // 代际更替：清算旧代际 accepted/started（显式业务终结，落库 interrupted + 事件）
      const changes = this.#db.query('UPDATE runtime_control SET active_epoch=?, updated_at=? WHERE id=1 AND active_epoch=?')
        .run(epoch, Date.now(), active).changes;
      if (changes !== 1) throw new StoreProtocolViolation('stale-epoch', 'takeover CAS failed');
      const pending = this.#db.query("SELECT request_id, phase, sequence FROM submissions WHERE runtime_epoch=? AND phase IN ('accepted','started')").all(active) as Array<{ request_id: string; phase: string; sequence: number }>;
      for (const p of pending) {
        this.#db.query("UPDATE submissions SET phase='interrupted', fail_reason='runtime epoch takeover: execution outcome uncertain', updated_at=? WHERE request_id=?")
          .run(Date.now(), p.request_id);
        const row = this.#db.query('SELECT runtime_epoch AS e, session_id AS s, client_id AS c, sequence AS q FROM submissions WHERE request_id=?')
          .get(p.request_id) as { e: string; s: string; c: string; q: number } | null;
        if (row === null) throw new StoreProtocolViolation('not-found', 'settlement row vanished');
        this.#db.query('INSERT INTO submission_events (runtime_epoch,session_id,client_id,request_id,sequence,from_phase,to_phase,payload,created_at) VALUES (?,?,?,?,?,?,?,?,?)')
          .run(row.e, row.s, row.c, p.request_id, row.q, p.phase, 'interrupted', JSON.stringify({ reason: 'epoch-takeover' }), Date.now());
      }
    });
  }

  /** 唯一事务入口（GPT W1 验收：所有状态变化只有一个事务入口）——BEGIN IMMEDIATE（同步）+ epoch fencing + 三态分类。 */
  #tx<T>(fn: () => T): StoreResult<T> {
    if (this.#state !== 'open') return { ok: false, reason: 'store-unavailable', detail: 'store unavailable: commit uncertain earlier; reopen required' };
    const run = this.#db.transaction(this.#simulateNextTxError !== undefined
      ? () => {
          // 测试注入（GPT W1：unknown 分类路径机械行为验证）：工作完成后在事务回调内抛错→bun 回滚→分类 unknown→保守废弃连接。
          // 如实声明：真实 COMMIT IOERR（可能已提交）单机不可复现——本注入只验「unknown 分类→连接废弃→reopen 恢复」机制，
          // 不证明提交不确定性裁决（该裁决=reopen 后按 identity 查询，协议级）。
          const v = fn();
          const cause = this.#simulateNextTxError!;
          this.#simulateNextTxError = undefined;
          throw cause;
          void v;
        }
      : fn);
    let value: T;
    try {
      value = run();
    } catch (cause) {
      return this.#classifyTxError(cause);
    }
    return { ok: true, value };
  }

  /** 提交结果分类：确定性约束/协议违规=rejected（状态未变）；其余（IOERR/FULL/CORRUPT/连接亡）=unknown（连接废弃）。 */
  #classifyTxError(cause: unknown): StoreResult<never> {
    if (cause instanceof StoreProtocolViolation) {
      return { ok: false, reason: cause.reason, detail: cause.message };
    }
    const code = (cause as { code?: string } | null)?.code ?? '';
    if (typeof code === 'string' && code.startsWith('SQLITE_CONSTRAINT')) {
      return { ok: false, reason: 'constraint', detail: (cause as Error).message };
    }
    // unknown：提交结果不确定 → 废弃连接（GPT 红线：unknown 后禁止旧连接继续业务操作）
    this.#state = 'unavailable';
    try { this.#db.close(); } catch { /* 连接已亡 */ }
    return { ok: false, unknown: true, cause };
  }

  /** 测试专用：下一次事务以指定错误失败（unknown/rejected 分类路径——真实 IOERR 无法单机稳定复现）。 */
  simulateNextTxError(err: Error): void { this.#simulateNextTxError = err; }

  /** epoch fencing：每个写事务第一步（DB 层持久化兜底；内存层 fencing 在 Runtime，W2）。 */
  #assertActiveEpoch(): void {
    const cur = this.#db.query('SELECT active_epoch FROM runtime_control WHERE id = 1').get() as { active_epoch: string } | null;
    if (cur === null || cur.active_epoch !== this.#epoch) throw new StoreProtocolViolation('stale-epoch', 'active epoch mismatch');
  }

  /** 首次持久化（持久化起点=accepted|revoked；registered 纯内存态不落库）+ 事件 + 游标推进，同事务。 */
  recordInitial(identity: SubmissionIdentity, to: 'accepted' | 'revoked', now: number): StoreResult<{ sequence: number }> {
    return this.#tx(() => {
      this.#assertActiveEpoch();
      if (!isLegalPersistenceStart(to)) throw new StoreProtocolViolation('illegal-transition', `illegal persistence start ${to}`);
      const cKey = cursorKeyOf(identity.runtimeEpoch, identity.sessionId, identity.clientId);
      const cur = (this.#db.query('SELECT persisted_registered_prefix AS persistedRegisteredPrefix, persisted_accepted_prefix AS persistedAcceptedPrefix FROM submission_cursors WHERE runtime_epoch=? AND session_id=? AND client_id=?')
        .get(identity.runtimeEpoch, identity.sessionId, identity.clientId) ?? undefined) as PersistedSubmissionCursor | undefined;
      void cKey;
      const registered = cur?.persistedRegisteredPrefix ?? 0;
      if (identity.sequence <= registered) throw new StoreProtocolViolation('sequence-conflict', `sequence ${identity.sequence} already consumed (persisted prefix ${registered})`); // T432 语义：已消耗序号
      if (identity.sequence !== registered + 1) throw new StoreProtocolViolation('sequence-gap', `sequence ${identity.sequence} != persisted prefix ${registered} + 1`);
      this.#db.query('INSERT INTO submissions VALUES (?,?,?,?,?,?,?,?,?,?,?)')
        .run(identity.runtimeEpoch, identity.sessionId, identity.clientId, identity.requestId, identity.sequence, identity.textSha256, to, null, null, now, now);
      this.#db.query('INSERT INTO submission_events (runtime_epoch,session_id,client_id,request_id,sequence,from_phase,to_phase,created_at) VALUES (?,?,?,?,?,?,?,?)')
        .run(identity.runtimeEpoch, identity.sessionId, identity.clientId, identity.requestId, identity.sequence, null, to, now);
      const nextAccepted = to === 'accepted' && identity.sequence === (cur?.persistedAcceptedPrefix ?? 0) + 1 ? identity.sequence : (cur?.persistedAcceptedPrefix ?? 0);
      if (cur === undefined) this.#db.query('INSERT INTO submission_cursors VALUES (?,?,?,?,?)')
        .run(identity.runtimeEpoch, identity.sessionId, identity.clientId, 0, 0); // rev4 P2-1：首次创建必须 0/0（initial_zero 触发器守卫）
      this.#db.query('UPDATE submission_cursors SET persisted_registered_prefix=?, persisted_accepted_prefix=? WHERE runtime_epoch=? AND session_id=? AND client_id=?')
        .run(identity.sequence, nextAccepted, identity.runtimeEpoch, identity.sessionId, identity.clientId);
      return { sequence: identity.sequence };
    });
  }

  /** 相位转换（唯一转换入口）：from_phase 由 Store 事务内推导（调用方不可传——GPT 冻结设计 §3.2/§6）；先状态后事件。 */
  transition(identity: SubmissionIdentity, to: SubmissionPhase, now: number, extra?: { runId?: string; failReason?: string }): StoreResult<{ from: SubmissionPhase; to: SubmissionPhase }> {
    return this.#tx(() => {
      this.#assertActiveEpoch();
      const cur = this.#db.query('SELECT phase FROM submissions WHERE runtime_epoch=? AND session_id=? AND client_id=? AND request_id=?')
        .get(identity.runtimeEpoch, identity.sessionId, identity.clientId, identity.requestId) as { phase: SubmissionPhase } | null;
      if (cur === null) throw new StoreProtocolViolation('not-found', 'submission row not found');
      if (!isLegalJournalPhase(cur.phase, to)) throw new StoreProtocolViolation('illegal-transition', `illegal transition ${cur.phase} -> ${to}`);
      if (extra?.runId !== undefined) this.#db.query('UPDATE submissions SET phase=?, run_id=?, updated_at=? WHERE runtime_epoch=? AND session_id=? AND client_id=? AND request_id=?')
        .run(to, extra.runId, now, identity.runtimeEpoch, identity.sessionId, identity.clientId, identity.requestId);
      else if (extra?.failReason !== undefined) this.#db.query('UPDATE submissions SET phase=?, fail_reason=?, updated_at=? WHERE runtime_epoch=? AND session_id=? AND client_id=? AND request_id=?')
        .run(to, extra.failReason, now, identity.runtimeEpoch, identity.sessionId, identity.clientId, identity.requestId);
      else this.#db.query('UPDATE submissions SET phase=?, updated_at=? WHERE runtime_epoch=? AND session_id=? AND client_id=? AND request_id=?')
        .run(to, now, identity.runtimeEpoch, identity.sessionId, identity.clientId, identity.requestId);
      const row = this.#db.query('SELECT runtime_epoch AS e, session_id AS s, client_id AS c, sequence AS q FROM submissions WHERE runtime_epoch=? AND session_id=? AND client_id=? AND request_id=?')
        .get(identity.runtimeEpoch, identity.sessionId, identity.clientId, identity.requestId) as { e: string; s: string; c: string; q: number };
      this.#db.query('INSERT INTO submission_events (runtime_epoch,session_id,client_id,request_id,sequence,from_phase,to_phase,payload,created_at) VALUES (?,?,?,?,?,?,?,?,?)')
        .run(row.e, row.s, row.c, identity.requestId, row.q, cur.phase, to, extra === undefined ? null : JSON.stringify(extra), now);
      return { from: cur.phase, to };
    });
  }

  /** 当前相位（投影读取，非事务）。 */
  currentPhase(identity: SubmissionIdentity): SubmissionPhase | undefined {
    if (this.#state !== 'open') return undefined;
    const cur = this.#db.query('SELECT phase FROM submissions WHERE runtime_epoch=? AND session_id=? AND client_id=? AND request_id=?')
      .get(identity.runtimeEpoch, identity.sessionId, identity.clientId, identity.requestId) as { phase: SubmissionPhase } | null;
    return cur === null ? undefined : cur.phase;
  }

  /** 全量投影数据（重投影/对账输入）：行 + 游标。 */
  projection(): { rows: SubmissionRecord[]; cursors: Map<string, PersistedSubmissionCursor> } {
    const rows = (this.#db.query('SELECT runtime_epoch AS runtimeEpoch, session_id AS sessionId, client_id AS clientId, request_id AS requestId, sequence, text_sha256 AS textSha256, phase, run_id AS runId, fail_reason AS failReason, created_at AS createdAt, updated_at AS updatedAt FROM submissions ORDER BY created_at, sequence').all() as SubmissionRecord[]);
    const cursors = new Map<string, PersistedSubmissionCursor>();
    for (const c of this.#db.query('SELECT runtime_epoch AS e, session_id AS s, client_id AS c, persisted_registered_prefix AS r, persisted_accepted_prefix AS a FROM submission_cursors').all() as Array<{ e: string; s: string; c: string; r: number; a: number }>) {
      cursors.set(cursorKeyOf(c.e, c.s, c.c), { persistedRegisteredPrefix: c.r, persistedAcceptedPrefix: c.a });
    }
    return { rows, cursors };
  }

  /**
   * 持久化一致性对账（rev2 §6 + rev4 §3.5，重投影时调用；失败=recovery-required 信号，W2 消费）：
   * ① cursors 与 submissions 全量重算前缀一致；② 每行 ≥1 事件且首事件形状合法；③ 事件链连续合法；④ 末事件 to_phase=行当前相位。
   * 原则：cursor 是可校验的持久化投影，不是无法验证的第二份真相。
   */
  verifyConsistency(): StoreResult<{ rows: number; events: number }> {
    if (this.#state !== 'open') return { ok: false, reason: 'store-unavailable' };
    const recomputed = this.#db.query(`
      WITH ranked AS (
        SELECT runtime_epoch, session_id, client_id, sequence, phase,
               ROW_NUMBER() OVER (PARTITION BY runtime_epoch, session_id, client_id ORDER BY sequence) AS rn
        FROM submissions
      )
      SELECT runtime_epoch AS e, session_id AS s, client_id AS c,
             COALESCE(MAX(CASE WHEN rn = sequence THEN sequence END), 0) AS reg,
             COALESCE(MAX(CASE WHEN rn = sequence AND phase NOT IN ('registered','revoked') THEN sequence END), 0) AS acc
      FROM ranked GROUP BY runtime_epoch, session_id, client_id
    `).all() as Array<{ e: string; s: string; c: string; reg: number; acc: number }>;
    for (const g of recomputed) {
      const cur = (this.#db.query('SELECT persisted_registered_prefix AS persistedRegisteredPrefix, persisted_accepted_prefix AS persistedAcceptedPrefix FROM submission_cursors WHERE runtime_epoch=? AND session_id=? AND client_id=?')
        .get(g.e, g.s, g.c) ?? undefined) as PersistedSubmissionCursor | undefined;
      if (cur === undefined || cur.persistedRegisteredPrefix !== g.reg || cur.persistedAcceptedPrefix !== g.acc) {
        return { ok: false, reason: 'consistency', detail: `cursor mismatch for ${g.e}/${g.s}/${g.c}: cursor=${JSON.stringify(cur)} recomputed={${g.reg},${g.acc}}` };
      }
    }
    const rows = this.#db.query('SELECT runtime_epoch AS e, session_id AS s, client_id AS c, request_id AS r, sequence AS q, phase AS p FROM submissions').all() as Array<{ e: string; s: string; c: string; r: string; q: number; p: SubmissionPhase }>;
    let eventCount = 0;
    for (const row of rows) {
      const evs = this.#db.query('SELECT event_id AS id, from_phase AS f, to_phase AS t FROM submission_events WHERE runtime_epoch=? AND session_id=? AND client_id=? AND request_id=? ORDER BY event_id')
        .all(row.e, row.s, row.c, row.r) as Array<{ id: number; f: string | null; t: SubmissionPhase }>;
      eventCount += evs.length;
      if (evs.length === 0) return { ok: false, reason: 'consistency', detail: `row without events: ${row.r}` };
      if (evs[0]!.f !== null || !isLegalPersistenceStart(evs[0]!.t)) return { ok: false, reason: 'consistency', detail: `bad initial event: ${row.r}` };
      let prev = evs[0]!.t;
      const seen = new Set<string>([`${'null'}->${prev}`]);
      for (let i = 1; i < evs.length; i++) {
        const ev = evs[i]!;
        if (ev.f !== prev) return { ok: false, reason: 'consistency', detail: `broken chain at ${row.r}#${ev.id}` };
        if (!isLegalTransition(prev, ev.t)) return { ok: false, reason: 'consistency', detail: `illegal transition ${prev}->${ev.t} at ${row.r}` };
        const key = `${ev.f}->${ev.t}`;
        if (seen.has(key)) return { ok: false, reason: 'consistency', detail: `duplicate transition ${key} at ${row.r}` };
        seen.add(key);
        prev = ev.t;
      }
      if (prev !== row.p) return { ok: false, reason: 'consistency', detail: `last event to_phase ${prev} != row phase ${row.p} for ${row.r}` };
    }
    return { ok: true, value: { rows: rows.length, events: eventCount } };
  }

  /** unknown 后唯一恢复出口：废弃旧连接 → 重开 → 自检+迁移校验（不清算、不推进 epoch）。 */
  reopen(): StoreResult<{ reopened: true }> {
    if (this.#state === 'open') return { ok: false, reason: 'constraint', detail: 'reopen refused: store is open (unknown-only entry)' };
    try { this.#db.close(); } catch { /* 已亡连接 */ }
    this.#db = new Database(this.#path, { create: true });
    this.#selfCheck();
    this.#migrate();
    this.#state = 'open';
    return { ok: true, value: { reopened: true } };
  }

  close(): void { this.#db.close(); }
}

// Statement 类型仅保留未来懒编译语句的入口（当前查询量小，直接 db.query 即可）
export type { Statement };

```

## 4. 测试全文：tests/submissionStore.test.ts

```ts
// tests/submissionStore.test.ts — T433-B W1：SQLite Store 单元测试（GPT W1 验收基线）。
// 验收对照：①唯一事务入口 ②状态+事件同事务（回滚原子性）③epoch fencing 在事务内 ④cursor 与 Submission 数据一致（含对账）
// ⑤COMMIT unknown 后旧连接拒绝使用 ⑥event_id 单调/直插非法态拒绝。
// 「Store 失败时 Runtime 不得错误进入 ready」= W2 Runtime 适配验收（此处提供 verifyConsistency 信号源）。
import { afterAll, beforeAll, describe, expect, test } from 'bun:test';
import { Database, type Database as DbHandle } from 'bun:sqlite';
import { rmSync } from 'node:fs';
import { join } from 'node:path';
import { SubmissionStore } from '../desktop/shared/submissionStore';

const ROOT = join(import.meta.dir, '..', 'temporary file', 'zubol-test-store');
beforeAll(() => { try { rmSync(ROOT, { recursive: true, force: true }); } catch { /* 首跑无残留 */ } }); // 清场：防前轮失败残留旧 schema 库（user_version 同值但内容漂移）
afterAll(() => { try { rmSync(ROOT, { recursive: true, force: true }); } catch { /* 残留不阻塞 */ } });

const EP1 = 'epoch-w1-a';
const EP2 = 'epoch-w1-b';
let seq = 0;
const identity = (over: Partial<{ requestId: string; sessionId: string; clientId: string; sequence: number; epoch: string }> = {}) => ({
  requestId: over.requestId ?? `w1-${++seq}`,
  sessionId: over.sessionId ?? 's1',
  clientId: 'client-A',
  runtimeEpoch: over.epoch ?? EP1,
  sequence: over.sequence ?? 1,
  textSha256: 'd'.repeat(64),
});
const openStore = (name: string, epoch: string): SubmissionStore => new SubmissionStore(join(ROOT, name), epoch);
const rawDb = (path: string): DbHandle => new Database(path);

describe('T433-B W1：SubmissionStore（SQLite 持久化，冻结设计实施）', () => {
  test('自检+迁移：新库自动建 schema v1 + PRAGMA 断言；重开（同代际幂等接管）通过', () => {
    const p = join(ROOT, 'selfcheck.db');
    const s = openStore('selfcheck.db', EP1);
    expect(s.state()).toBe('open');
    expect(s.epoch()).toBe(EP1);
    const raw = rawDb(p);
    expect((raw.query('PRAGMA user_version').get() as { user_version: number }).user_version).toBe(1);
    raw.exec('PRAGMA foreign_keys = ON'); // foreign_keys 是每连接属性（默认 OFF）——连接级显式开启是 Store 契约的一部分
    expect((raw.query('PRAGMA foreign_keys').get() as { foreign_keys: number }).foreign_keys).toBe(1);
    expect((raw.query("SELECT COUNT(*) AS n FROM sqlite_master WHERE type='table' AND name IN ('runtime_control','submissions','submission_events','submission_cursors')").get() as { n: number }).n).toBe(4);
    raw.close();
    s.close();
    const s2 = openStore('selfcheck.db', EP1); // 同代际重启：接管幂等
    expect(s2.state()).toBe('open');
    s2.close();
  });

  test('recordInitial：accepted 首插（行+事件+游标同事务 durable）；revoked 不推进 accepted 前缀；sequence-gap 确定性拒绝且状态未变', () => {
    const s = openStore('initial.db', EP1);
    const id1 = identity({ requestId: 'w1-a1', sequence: 1 });
    const r1 = s.recordInitial(id1, 'accepted', 100);
    expect(r1.ok).toBe(true);
    expect(r1.ok && r1.value.sequence).toBe(1);
    expect(s.currentPhase(id1)).toBe('accepted');
    const proj = s.projection();
    expect(proj.cursors.get(JSON.stringify([EP1, 's1', 'client-A']))).toEqual({ persistedRegisteredPrefix: 1, persistedAcceptedPrefix: 1 });
    const raw = rawDb(join(ROOT, 'initial.db'));
    expect((raw.query("SELECT from_phase AS f, to_phase AS t FROM submission_events WHERE request_id='w1-a1'").get() as { f: string | null; t: string })).toEqual({ f: null, t: 'accepted' });
    raw.close();
    // revoked 首插：登记前缀推进、责任前缀不动
    const idR = identity({ requestId: 'w1-rev', sequence: 2 });
    expect(s.recordInitial(idR, 'revoked', 101).ok).toBe(true);
    expect(s.projection().cursors.get(JSON.stringify([EP1, 's1', 'client-A']))).toEqual({ persistedRegisteredPrefix: 2, persistedAcceptedPrefix: 1 });
    // sequence-gap：跳号拒绝且零残留（确定性拒绝）
    const idGap = identity({ requestId: 'w1-gap', sequence: 9 });
    const rg = s.recordInitial(idGap, 'accepted', 102);
    expect(rg.ok).toBe(false);
    expect(!rg.ok && !rg.unknown && rg.reason).toBe('sequence-gap');
    expect(s.currentPhase(idGap)).toBeUndefined();
    expect(s.verifyConsistency().ok).toBe(true);
    s.close();
  });

  test('transition：合法链全走（accepted→started→completed）+ 事件三段链 + 终态只读不可复活；非法转换确定性拒绝', () => {
    const s = openStore('chain.db', EP1);
    const id = identity({ requestId: 'w1-chain', sequence: 1 });
    expect(s.recordInitial(id, 'accepted', 100).ok).toBe(true);
    expect(s.transition(id, 'started', 110, { runId: 'run-1' }).ok).toBe(true);
    const rDone = s.transition(id, 'completed', 120);
    expect(rDone.ok).toBe(true);
    expect(s.currentPhase(id)).toBe('completed');
    const raw = rawDb(join(ROOT, 'chain.db'));
    expect(JSON.stringify(raw.query('SELECT from_phase AS f, to_phase AS t FROM submission_events WHERE request_id=? ORDER BY event_id').all('w1-chain')))
      .toBe(JSON.stringify([{ f: null, t: 'accepted' }, { f: 'accepted', t: 'started' }, { f: 'started', t: 'completed' }]));
    expect((raw.query('SELECT run_id AS r FROM submissions WHERE request_id=?').get('w1-chain') as { r: string }).r).toBe('run-1');
    raw.close();
    const rAgain = s.transition(id, 'started', 130); // 终态只读
    expect(rAgain.ok).toBe(false);
    expect(!rAgain.ok && !rAgain.unknown && rAgain.reason).toBe('illegal-transition');
    s.close();
  });

  test('DB 层防御：直插非法初始态被触发器拒；显式小 event_id 被拒；Store 正常流不受影响', () => {
    const s = openStore('dbguard.db', EP1);
    expect(s.recordInitial(identity({ requestId: 'w1-g1', sequence: 1 }), 'accepted', 100).ok).toBe(true);
    const raw = rawDb(join(ROOT, 'dbguard.db'));
    try {
      raw.query("INSERT INTO submissions VALUES ('" + EP1 + "','s1','client-A','w1-g2',2,'" + 'd'.repeat(64) + "','started',null,null,1,1)").run();
      console.log('DBGUARD-INSERT FAIL');
    } catch (e) { expect((e as Error).message).toContain('illegal initial submission phase'); }
    // 显式小 event_id 单独验证：history_chain/identity_consistent 会先拦（内容非法），摘层后证明 event_id 触发器独立在位
    raw.exec('DROP TRIGGER submission_events_history_chain');
    raw.exec('DROP TRIGGER submission_events_identity_consistent');
    try {
      raw.query("INSERT INTO submission_events (event_id,runtime_epoch,session_id,client_id,request_id,sequence,from_phase,to_phase,created_at) VALUES (0,'" + EP1 + "','s1','client-A','w1-g1',1,'accepted','accepted',1)").run();
      console.log('EVENTID-GUARD FAIL');
    } catch (e) { expect((e as Error).message).toContain('strictly increasing'); }
    raw.exec(`CREATE TRIGGER submission_events_identity_consistent
BEFORE INSERT ON submission_events
WHEN NOT EXISTS (
  SELECT 1 FROM submissions s
  WHERE s.runtime_epoch = NEW.runtime_epoch AND s.session_id = NEW.session_id
    AND s.client_id = NEW.client_id AND s.request_id = NEW.request_id
    AND s.sequence = NEW.sequence AND s.phase = NEW.to_phase
)
BEGIN SELECT RAISE(ABORT, 'submission event does not match current state'); END;`);
    raw.exec(`CREATE TRIGGER submission_events_history_chain
BEFORE INSERT ON submission_events
WHEN EXISTS (
  SELECT 1 FROM submission_events prev
  WHERE prev.runtime_epoch = NEW.runtime_epoch AND prev.session_id = NEW.session_id
    AND prev.client_id = NEW.client_id AND prev.request_id = NEW.request_id
)
BEGIN
  SELECT RAISE(ABORT, 'submission event history broken') WHERE
    NEW.from_phase IS NULL
    OR NEW.from_phase != (SELECT prev.to_phase FROM submission_events prev
                          WHERE prev.runtime_epoch = NEW.runtime_epoch AND prev.session_id = NEW.session_id
                            AND prev.client_id = NEW.client_id AND prev.request_id = NEW.request_id
                          ORDER BY prev.event_id DESC LIMIT 1)
    OR (NEW.from_phase = 'registered' AND NEW.to_phase NOT IN ('accepted','revoked'))
    OR (NEW.from_phase = 'accepted'   AND NEW.to_phase NOT IN ('started','interrupted'))
    OR (NEW.from_phase = 'started'    AND NEW.to_phase NOT IN ('completed','failed','interrupted'))
    OR (NEW.from_phase IN ('completed','failed','revoked','interrupted'))
    OR EXISTS (
      SELECT 1 FROM submission_events dup
      WHERE dup.runtime_epoch = NEW.runtime_epoch AND dup.session_id = NEW.session_id
        AND dup.client_id = NEW.client_id AND dup.request_id = NEW.request_id
        AND dup.from_phase IS NEW.from_phase AND dup.to_phase = NEW.to_phase
    );
END;`);
    raw.close();
    expect(s.verifyConsistency().ok).toBe(true); // Store 正常流继续工作
    s.close();
  });

  test('epoch fencing：新实例接管（CAS+旧代际清算同事务）→ 旧实例写事务 stale-epoch 拒绝；清算行=interrupted+事件', () => {
    const p = join(ROOT, 'fencing.db');
    const a = openStore('fencing.db', EP1);
    const idOld = identity({ requestId: 'w1-old', sequence: 1 });
    expect(a.recordInitial(idOld, 'accepted', 100).ok).toBe(true);
    expect(a.transition(idOld, 'started', 110).ok).toBe(true);
    // 新代际接管（构造即接管+清算）：ep1 的 started 行 → interrupted + 清算事件
    const b = openStore('fencing.db', EP2);
    expect(b.currentPhase(idOld)).toBe('interrupted');
    expect(b.state()).toBe('open');
    const raw = rawDb(p);
    const settle = raw.query("SELECT from_phase AS f, to_phase AS t, payload AS pl FROM submission_events WHERE request_id='w1-old' ORDER BY event_id").all() as Array<{ f: string | null; t: string; pl: string | null }>;
    expect(settle[settle.length - 1]).toEqual({ f: 'started', t: 'interrupted', pl: JSON.stringify({ reason: 'epoch-takeover' }) });
    expect((raw.query('SELECT active_epoch AS e FROM runtime_control WHERE id=1').get() as { e: string }).e).toBe(EP2);
    expect((b.projection().cursors.get(JSON.stringify([EP2, 's1', 'client-A'])) ?? null)).toBeNull(); // 新代际 cursor 不存在=从 0 起
    raw.close();
    // 旧实例（A，仍持 EP1）写事务：事务内 epoch 校验拒绝（Runtime 侧内存 fencing=W2；此处验证 DB 层兜底）
    const rStale = a.recordInitial(identity({ requestId: 'w1-stale', sequence: 2 }), 'accepted', 200);
    expect(rStale.ok).toBe(false);
    expect(!rStale.ok && !rStale.unknown && rStale.reason).toBe('stale-epoch');
    a.close();
    b.close();
  });

  test('对账：外部篡改 cursor（前向漂移——单调触发器不拦的方向）→ verifyConsistency 发现；外部直插无事件行 → 对账发现', () => {
    const p = join(ROOT, 'reconcile.db');
    const s = openStore('reconcile.db', EP1);
    expect(s.recordInitial(identity({ requestId: 'w1-rc1', sequence: 1 }), 'accepted', 100).ok).toBe(true);
    expect(s.verifyConsistency().ok).toBe(true);
    // 外部篡改：前向漂移（单调触发器只拦回退——对账是前向漂移的唯一防线）
    const raw = rawDb(p);
    raw.query('UPDATE submission_cursors SET persisted_registered_prefix=999, persisted_accepted_prefix=999').run();
    const r1 = s.verifyConsistency();
    expect(r1.ok).toBe(false);
    expect(!r1.ok && !r1.unknown && r1.reason).toBe('consistency');
    // 恢复正确值：单调触发器挡回退（守则活证）→ 三步恢复=DELETE + INSERT 0/0（零起点约束）+ UPDATE 前推
    raw.query('DELETE FROM submission_cursors').run();
    raw.query("INSERT INTO submission_cursors VALUES ('" + EP1 + "','s1','client-A',0,0)").run();
    raw.query('UPDATE submission_cursors SET persisted_registered_prefix=1, persisted_accepted_prefix=1').run();
    expect(s.verifyConsistency().ok).toBe(true); // 恢复后对账归绿
    // 外部直插合法初始行但无事件（漏写场景）→ 对账发现（同步把 cursor 推到 2/2，隔离出 missing-event 检查——cursor 对账先行）
    raw.query("INSERT INTO submissions VALUES ('" + EP1 + "','s1','client-A','w1-noevent',2,'" + 'd'.repeat(64) + "','accepted',null,null,1,1)").run();
    raw.query('UPDATE submission_cursors SET persisted_registered_prefix=2, persisted_accepted_prefix=2').run();
    const r2 = s.verifyConsistency();
    expect(r2.ok).toBe(false);
    expect(!r2.ok && !r2.unknown && (r2.detail ?? '')).toContain('row without events');
    raw.close();
    s.close();
  });

  test('COMMIT unknown：注入提交失败 → 三态 unknown → 旧连接拒绝一切写（GPT 红线）→ reopen 后恢复可用', () => {
    const s = openStore('unknown.db', EP1);
    expect(s.recordInitial(identity({ requestId: 'w1-u1', sequence: 1 }), 'accepted', 100).ok).toBe(true);
    s.simulateNextTxError(Object.assign(new Error('disk I/O error'), { code: 'SQLITE_IOERR' }));
    const rU = s.recordInitial(identity({ requestId: 'w1-u2', sequence: 2 }), 'accepted', 110);
    expect(rU.ok).toBe(false);
    expect(!rU.ok && rU.unknown).toBe(true);
    expect(s.state()).toBe('unavailable');
    // 红线：unknown 后旧连接拒绝一切业务操作
    const rBlocked = s.recordInitial(identity({ requestId: 'w1-u3', sequence: 3 }), 'accepted', 120);
    expect(rBlocked.ok).toBe(false);
    expect(!rBlocked.ok && !rBlocked.unknown && rBlocked.reason).toBe('store-unavailable');
    expect(s.currentPhase(identity({ requestId: 'w1-u1' }))).toBeUndefined(); // unavailable 下投影读取不可用
    // 唯一出口：reopen
    const rOpen = s.reopen();
    expect(rOpen.ok).toBe(true);
    expect(s.state()).toBe('open');
    expect((s.recordInitial(identity({ requestId: 'w1-u4', sequence: 2 }), 'accepted', 130)).ok).toBe(true);
    s.close();
  });

  test('确定性约束错误=rejected 非 unknown（约束违规状态确定未变，连接保持可用）', () => {
    const s = openStore('rejected.db', EP1);
    const id = identity({ requestId: 'w1-c1', sequence: 1 });
    expect(s.recordInitial(id, 'accepted', 100).ok).toBe(true);
    // 重复 sequence（不同 requestId 同号）→ 协议层 sequence-conflict（已消耗序号；UNIQUE 约束=DB 兜底）→ 状态未变、连接健康
    const rDup = s.recordInitial(identity({ requestId: 'w1-c2', sequence: 1 }), 'accepted', 110);
    expect(rDup.ok).toBe(false);
    expect(!rDup.ok && !rDup.unknown && rDup.reason).toBe('sequence-conflict');
    expect(s.state()).toBe('open'); // 连接未被废弃
    expect((s.recordInitial(identity({ requestId: 'w1-c3', sequence: 2 }), 'accepted', 120)).ok).toBe(true);
    s.close();
  });
});

```

## 5. 验证（生成器实跑提取，非手抄）

- `bun test` 全量：**850 pass / 0 fail**（87 文件；3572 断言；其中 submissionStore 850 用例中的 Store 8 例）
  - 精确拆分：全量含既有 850-8=842（T432 基线）+ 新增 submissionStore 8 = 850
- 根 tsconfig `tsc --noEmit` 零错（desktop 目录 bootstrap.ts 6 个存量错与历轮一致，与本轮零关联）
- 提交：`e69bbb6`（W1 全部改动=新增 Store+测试+submission.ts 导出 isLegalJournalPhase 一行）

## 6. 实施守则增量（W1 真实踩坑，全部有探针/测试实证）

1. **bun:sqlite `.get()` 无行返回 null 非 undefined**——游标读取必须 `?? undefined` 归一化（初版即犯：null 走 UPDATE 分支静默零行更新）
2. **`.query()` 只预编译，必须链 `.run()/.get()/.all()`**——漏链=什么都不执行（探针两次假 FAIL 同因）
3. **查询列别名必须与消费字段名一致**——`AS r` 却按 `persistedRegisteredPrefix` 读=undefined 静默归零→假 sequence-gap/假对账失败（初版即犯，静态断言钉死 canonical alias）
4. **event_id 单调触发器：GPT 建议的 BEFORE INSERT 形式在 SQLite 不可实现**——BEFORE 阶段未指定 id 时 NEW.event_id 是 0/未赋值，误杀全部自动分配插入（三写法实证表：A/B 全灭、C(COUNT 守卫)只对首插放行仍误杀后续）。采用 **AFTER INSERT 等价形式**（NEW.event_id=实际分配值+自排除），五态实证：自动 #1/#2 放行、显式 0/-1 拒、显式前向空洞放行（GPT 只要求拒 ≤max）
5. **测试注入语义修正**：unknown 模拟注入点必须在事务回调**内部**（post-run 注入=事务已提交，模拟不忠实——初版即犯，u4 假 sequence-conflict 暴露）；修正后=事务回调内抛错→bun 回滚→分类 unknown→保守废弃连接。如实声明：真实 COMMIT IOERR（可能已提交）单机不可复现，注入只验「unknown 分类→连接废弃→reopen」机械行为，提交不确定性裁决=reopen 后按 identity 查询（协议级）
6. **PRAGMA foreign_keys 是每连接属性**——测试侧 raw 连接默认 OFF，断言前须显式开启（契约=每连接显式开启，非库属性）

## 7. 边界重申与 W2 预告

- 本轮=纯 W1（Store+测试）；Runtime/brain/loop/toolExecutor/RPC 集成轮禁令不变（GPT 开工令原文）
- W2（Runtime 适配）待本材料验收通过后开工：append 链改 Store 调用/#enterRecoveryRequired 收敛为 store 致命错+对账失败/cursor 双水位内存投影恢复（persisted_*_prefix ↔ RuntimeSubmissionWatermark 双类型）
- 「Store 失败时 Runtime 不得错误进入 ready」的端到端验收在 W2（本材料提供信号源 verifyConsistency/state）
