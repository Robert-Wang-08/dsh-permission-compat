# dsh-permission-compat

DSH（DeepSeek Harness）兼容工具：修复沙箱冗余提权声明，并在启动前检测/修复 `dsh-api-session-controller` Host 与客户端的控制基线混装问题。

## Web Provider / 模型切换无界面反馈

若客户端包含 `Object.entries(baseline.queues)`，但 Host 的 `baseline()` 未返回 `queues`，浏览器会报：

```text
[session-controller] control stream failed: TypeError: Cannot convert undefined or null to object
```

此时模型选择实际已经写入 Session（刷新后可见），但实时投影中断，表现为 provider / 模型点击后没有变化。`tools/ensure-dsh-session-control-compat.mjs` 会：

- 正常匹配的官方包直接 `PASS`；
- 仅在客户端明确要求 `baseline.queues` 且 Host 精确命中旧基线形状时备份并补齐空队列基线；
- 未知代码形状拒绝修改，避免跨版本盲改。

`tools/dsh-web-safe.ps1` 已在权限补丁前自动执行该检查。

## 历史会话（v3 → v4）无法加载

从 0.2.0 起，历史会话在读取时要迁移到 v4。部分早期导入会话的 `system/message` 不在表面首节点（例如导入时系统提示在 seq 614 才出现），迁移校验会以：

```text
Session migration from v3 to v4 refuses the transformed artifact: system/message requires a protected first surface head
```

拒绝整段迁移，表现为该历史会话无法展现。`tools/apply-dsh-session-format-compat.mjs` 放宽这一守卫（同时覆盖 `dsh-session-format-v3-to-v4`、`dsh-session-format-v2-to-v3`，以及 `dsh-session-persistence-jsonl/lib/worker.cjs` 内的内联副本），让这类历史会话可以迁移并展现；system 为首节点的正常会话行为不变。补丁标记 `DSH_SESSION_FORMAT_COMPAT_V1`。

完整分析报告见 1.logseq 工作区：`70-WorkSpace/dsh-provider-failover/docs/dsh权限问题完整分析与处理方案-20260923.md`。
本机复装 / dsh 升级恢复 runbook 见同工作区：`70-WorkSpace/dsh复装说明.md`。

## 子代理失败只剩一句 `subagent run failed`

进程内子代理（`provider: "spawn"`，即 `subagent_*` 工具在 Host 内建 Agent 上的执行档）失败时，调用方只能看到：

```text
Error: code run failed (exception): ToolCallError: subagent run failed
```

子会话自己的终局事件里**有**真因。实测 2026-10-16 会话 `c5e961a4`（`turn 28 / step 3`，工具 `subagent_codex_relay`）的 `turn/end`：

```json
{"kind":"error","error":{"code":"SERVER","message":"codex-relay API error (502): 502 status code (no body)"}}
```

随后接棒的 `openai-codex` 报额度用尽（`QUOTA`）、`kimi` 报 403 周额度（`AUTH`）。但 `@deepseek-ai/dsh-subagent-in-process-driver` 的 `readResult()` 只把这个 reason 折成裸 `stopReason`，从不填 `SubagentResult.diagnostic`；而 `@deepseek-ai/dsh-tool-subagent` 的 `stopReasonError()` 对 `stopReason: "error"` 返回固定文案，于是**三种完全不同的真因折叠成同一句话**。真因只留在会话日志里，必须事后翻 `session.v4.jsonl.zstd` 才能还原。

`tools/apply-dsh-subagent-diagnostic-compat.mjs` 把子会话终局 reason 的错误文本接到 `diagnostic` 上（`CODE: message`，无 code 则只有 message），并沿用进程外 seam 的 4096 字节上限与 `[diagnostic truncated]` 后缀，使 `dsh-tool-subagent` 现有的 `withDiagnosticAndPartialText()` 直接生效（输出 `Diagnostic: …` 后再附已产出的部分文本）。补丁标记 `DSH_SUBAGENT_DIAGNOSTIC_COMPAT_V1`。

- **只在结算后 `stopReason === 'error'` 时附带 diagnostic**；`completed` / `max-tokens` / `refusal` 形状不变。特别是**取消仍然结算为 `aborted` 且不带 diagnostic**，seam 的「`aborted` 且无 diagnostic ⇒ `killed`」语义不受影响。
- 是**整函数替换**而非行内改写：`ORIGINAL` 锚点必须逐字匹配且唯一，否则拒绝写入；上游改了 `readResult` 就失败退出，不会产出半截补丁。
- 回归：`node tools/test-dsh-subagent-diagnostic-compat.mjs`（15 条断言，用桩驱动**补丁后真实源码**里的 `readResult`：502/403 文案成 diagnostic、缺 code / 缺 message 的退化、取消不带 diagnostic、structured 优先、超长截断到 4096 字节）。
- 回滚：`--revert` 按当前 dsh 版本的备份字节级还原（已在隔离树上验证 revert 精确回到未打补丁的 `A169B6DA…`）。
- 已接入三个入口：`tools/dsh-web-safe.ps1`（日常启动）、ynm3000 的 `apply-dsh-compat.ps1` 与 `update-dsh-compat.ps1`（均为 revert → apply → verify）。**dsh 升级会覆盖安装目录，升级后必须经上述任一入口再打一次**，否则这条修复静默消失。

## 为什么是"补丁工具"而不是 cordis 运行时插件

DSH 工具管道在派发前把模型参数**冻结**，公开扩展点都无法修改参数：

- `tools/pre-execute`：只能 allow / deny / ask；
- `tools/execute`：around 包装，**只能替换 `exec.signal`**，参数与调用身份不可变；
- `tools/post-execute`：只能处理结果；
- 同名全局 `register()` 会报 duplicate；按 agent 作用域影子注册需要 agent 生命周期钩子（上游未公开）。

pwsh / bash / fs 三个工具族的提权判定收敛在 `@deepseek-ai/dsh-sandbox`，因此在该模块打补丁是唯一不吞失败、不越权的落点。

## 移植说明（重要）

本补丁最初针对**源码树构建**编写（当时锚点函数名为 `normalizeEscalationArgs`，返回归一化对象）。npm 上发布的 `@deepseek-ai/dsh`（0.1.5-rc.2 / rc.3、0.1.6-alpha、0.1.7-alpha、0.2.0-rc.2）代码形状不同，因此已按发布包形状移植：

| 差异点 | 源码树构建（原补丁） | 发布包（现补丁） |
|---|---|---|
| 参数判定函数 | `normalizeEscalationArgs`（有返回值） | `validateEscalationArgs`（纯校验，无返回值） |
| 空 justification 在哪抛 | `normalizeEscalationArgs` | `approveEscalation`（模式感知后才判） |
| 工具层是否跳过提权 | 无守卫 | `args.justification !== void 0` 守卫会**静默降级**，必须一并改写 |

因此现补丁改 **4 个文件、7 处锚点**：

| 文件 | 改动 |
|---|---|
| `dsh-sandbox/lib/index.js` | ① 新增 `MODE_RANK` 等级表；② `validateEscalationArgs` 只保留"只有 justification、没有 sandbox_permissions"的配对报错；③ `approveEscalation` 冗余声明归一化 + 真提权才校验理由 |
| `dsh-tool-pwsh/lib/index.js` | 提权守卫改为只看 `sandbox_permissions`，空理由不再静默降级 |
| `dsh-tool-bash/lib/index.js` | 同上 |
| `dsh-tool-fs/lib/index.js` | 去掉「请求模式等于常驻模式」的提前返回；`resolvePolicy` 守卫改为只看 `sandbox_permissions` |

`0.2.0-rc.2` 在 `approveEscalation` 中新增了 `if (mode === effectiveMode) return effectiveMode;`（上游对"同级冗余"的部分实现）。`0.2.2-rc.5` 把校验失败从 `Error` 改成 `SandboxEscalationError`（参数问题为 `SANDBOX_ESCALATION_INVALID_ARGUMENT`），并在 `dsh-tool-fs` 的 `resolvePolicy` 对「请求模式等于常驻模式」提前返回。补丁锚点按该发布包重写：同级提前返回与 `approveEscalation` 开头的同级判断都交给 `MODE_RANK`，因此同级与更窄的冗余声明仍输出 `redundant escalation normalized`，缺 justification 的真提权仍报错而不是静默降级。抛出的错误保持 `SandboxEscalationError` 与官方错误码。bash/pwsh 守卫在 `0.2.2-rc.5` 多一层缩进，锚点已跟着改。0.1.5 系列（rc.2 / rc.3）请使用分支 `compat-dsh-0.1.5-rc2-rc3`。

## 行为契约（补丁后）

模式等级 `read-only(0) < workspace-write(1) < danger-full-access(2)`：

| 场景 | 行为 |
|---|---|
| 未传 `sandbox_permissions` / 两字段全空 | 普通调用，原样执行 |
| `requestedRank <= effectiveRank`（冗余声明） | 按当前模式执行，`console.warn("[dsh-permission-compat] redundant escalation normalized: ...")`，**不弹审批** |
| `requestedRank > effectiveRank` 且 justification 非空 | 真提权：走 approval（rejected / cancelled / unavailable 仍报错，文案与官方逐字一致） |
| 真提权但 justification 为空白串 | 报 `invalid justification: expected a non-empty sentence`，不降级 |
| 真提权但 justification 缺失 | 报官方原文 `invalid escalation: sandbox_permissions requires a justification`，不降级 |
| 未知请求模式 / 未知生效模式 | 显式报错（`invalid sandbox escalation target` / `invalid effective sandbox mode`） |
| 工具真实失败（非零退出、写失败、`[sandbox: file access denied ...]`） | **原样返回，绝不改写** |

## 使用

```powershell
# 日常启动（session-control repair → permission apply → verify → dsh web，任一步失败即不启动）
tools\dsh-web-safe.ps1            # 可附 dsh web 参数，如 --no-open / --port 8080

# 单独应用 / 验证 / 回滚
node tools\apply-dsh-permission-compat.mjs
node tools\verify-dsh-permission-compat.mjs
node tools\apply-dsh-permission-compat.mjs --revert
```

`--revert` 按 `backups/` 中**当前 dsh 版本**的最新备份逐文件还原，还原后不要再经 `dsh-web-safe.ps1` 启动。

## 插件 0.2 版本

`tools/install-dsh-plugins.mjs` 把 web profile 里的 dsh 插件钉到当前运行时兼容的版本（`dsh-subagent-claude-code` / `dsh-subagent-codex` / `dsh-subagent-acp` / `dsh-mcp-client` → `0.2.2-rc.5`，`dsh-chat-import` → `0.25.2`）。幂等：已满足即 `SKIP`；只处理该 profile 已声明的依赖，不向其它 profile 注入；`--profile <name>` 指定 profile（默认 `web`）。`tools/dsh-web-safe.ps1` 与 ynm3000 的 `apply-dsh-compat.ps1` / `update-dsh-compat.ps1` 都会调用它。`apply-dsh-subagent-diagnostic-compat.mjs` 在 0.2.1+ 若找不到已退役的 `dsh-subagent-in-process-driver` 会 `SKIP`（不再失败）。

## 升级后重放

脚本、备份都在本仓库；dsh 升级只覆盖安装目录：

1. `tools\dsh-web-safe.ps1` 启动时自动定位全局 dsh（`NVM_SYMLINK` → `npm root -g` → `%APPDATA%\npm\node_modules`）；
2. 新版本**代码锚点**（`WIDER_MODES` 表、`validateEscalationArgs`、`approveEscalation`、三个工具提权守卫）全部匹配 → 重新打补丁（`APPLIED`）；任一不匹配 → 拒绝修改并失败退出，**绝不盲改**；
3. 已应用（`DSH_PERMISSION_COMPAT_V1` 标记在位）→ `SKIP`，幂等；
4. 上游若内置同类判定，锚点失配会阻止打补丁——届时从 `dsh-web-safe.ps1` 移除 apply 步骤即可。

## 回滚

```powershell
node tools\apply-dsh-permission-compat.mjs --revert
```

或手工把 `backups\<模块名>-index-<版本>-<时间戳>.js` 拷回：

```
<npm-global>\node_modules\@deepseek-ai\dsh\node_modules\@deepseek-ai\<模块名>\lib\index.js
```

恢复后不要再用 `dsh-web-safe.ps1` 启动（幂等脚本会再次打上补丁）。

## 验证基线

`tools/verify-dsh-permission-compat.mjs` 先断言 4 个文件都带补丁标记，再动态 import 补丁后的 `dsh-sandbox` 断言行为：普通调用 / 全空 → 原样；仅 justification → 报错；冗余声明（同级、以及生效模式更宽）→ 保留当前模式、**不触发审批**且输出 `redundant escalation normalized` 诊断；真提权缺理由 / 空白理由 → 继续报错且不弹窗；真提权 + 理由 → 走审批并返回更宽模式；审批 `rejected` → 继续 `the user rejected escalating`；未知请求模式 / 未知生效模式 / 无审批服务 → 各自显式报错。每次打补丁后自动运行。
