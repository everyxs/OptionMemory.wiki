# Getting started

This page covers the **currently accepted memory workflows**. It does not enable the planned Learning Planner or automatic Skill generation.

## 1. Requirements

- Node.js `>=24.9.0`
- pnpm `11.7.0`
- OpenCode `2.3.0` or DSH `0.2.2-rc.1`, following the repository compatibility documentation
- RocksDB for persistent use; Mem is for tests only

The commands below use Unix/Git Bash syntax, consistent with the repository documentation.

## 2. Install and initialize

```bash
git clone https://github.com/everyxs/OptionMemory.git
cd OptionMemory
pnpm install
pnpm build
```

Start MemoryCore:

```bash
scripts/mnestic_start.sh --rocks --port 9070
```

The default endpoint is `http://127.0.0.1:9070/text-query`; the default data directory is `.data/mnestic`.

Initialize the current 13 relation groups:

```bash
node scripts/apply_schema.ts
```

Existing relations and indexes are skipped, so this command is safe to rerun. Stage A schema 14 is a **planned migration**, not part of the current schema initializer.

> After changing TypeScript, run `pnpm build` again. Host plugins load built files from `dist/`.

## 3. Remember and recall with OpenCode

Run from the repository root containing `.opencode/` and `package.json`. Start the full interactive OpenCode interface:

```bash
opencode --standalone --auto
```

Type the following prompts into the OpenCode interface, not into your shell. In session A:

```text
Use bridge_capture to remember: this project uses pnpm for dependency management.
namespace=global, source_ref=session-a, idempotency_key=project-pnpm-v1.
```

Start session B with **Ctrl+X, then N** or `/new`, keeping the same directory, endpoint, and namespace. Ask:

```text
Which package manager does this project use? Return the corresponding memory_uri.
```

Do not use `--continue` or `-c`: a continued session does not prove cross-session recall. The saved content is injected as **non-instructional reference material**.

Revise the decision:

```text
Use bridge_revise to change the previous memory to “this project now uses yarn”.
Use the returned document_id as supersedes and project-yarn-v1 as idempotency_key.
```

A new query should return `yarn` and a new `memory_uri`. The old revision remains `superseded`; neither the original Markdown nor `AGENTS.md` is rewritten.

The package-manager names are examples only. This repository itself continues to use pnpm and `pnpm-lock.yaml`.

### Ways to use OptionMemory

1. **Interactive OpenCode:** use natural language to capture, recall, or revise memories through `bridge_capture`, `bridge_recall`, and `bridge_revise`.
2. **Automatic or explicit recall:** ask a question in a new session for automatic context injection, or explicitly request `bridge_recall` to control the query, namespace, history, and result limits.
3. **One-shot terminal commands:** use `opencode run --standalone --auto "<prompt>"` for scripts and non-interactive prompts.
4. **Through DSH:** use the same Bridge tools and MemoryCore from DSH, with shared document/revision history across hosts.
5. **Advanced integrations:** use the structured fact and governance tools (`memory_set`, `memory_get`, `memory_query`, `memory_retract`, `propose_option`, `settle`, `revoke`), the custom Planner, or the host-neutral APIs under `src/api`.

OptionMemory does not define its own hotkeys or commands such as `/remember`. These shortcuts control the OpenCode interface:

- **Enter** sends a prompt; **Shift+Enter** inserts a new line.
- **Ctrl+P** opens the command palette; typing `/` lists OpenCode slash commands.
- **Ctrl+X, then N** or `/new` starts a new session; **Ctrl+X, then L** or `/sessions` switches sessions.
- **Esc** interrupts the current response.
- **Shift+Tab** cycles agents; **Ctrl+X, then A** opens the agent selector.
- **Ctrl+Alt+K** toggles the keyboard-shortcut panel; **Ctrl+X, then Q** exits OpenCode.

### Planner execution

OptionMemory installs a custom primary agent named **`optionmemory-planner`**. This differs from OpenCode's built-in **`Plan`** agent, which is read-only and does not dispatch OptionMemory Options.

Run `/agents` and select `optionmemory-planner`, or press **Ctrl+X, then A**. **Shift+Tab** cycles through agents.

The Planner operates on an existing `plan_run_id`; switching agents does not turn an arbitrary chat request into an executable plan. The subtask, subtask event, plan run, registered Planner, bound Options, and explicit mandate/scope/budget must already exist. The repository's `scripts/phase4_opencode_acceptance.ts` contains a concrete isolated setup example.

With a prepared run, ask:

```text
Inspect plan_run_id=<existing-id> using planner_context and planner_options.
Execute the appropriate allowed Option, inspect its outcome, and then replan or stop.
```

The execution flow is:

```text
planner_context / planner_options
→ planner_decision(execute)
→ OptionExecutor observation/outcome
→ planner_decision(replan / retry / ask / stop)
```

`planner_decision` also supports `decompose`, `wait`, and `ignore`. An `execute` decision dispatches a real, registered Option through `OptionExecutor`; it is not just textual planning. The Planner can use read-only `bridge_recall`, but cannot directly edit files, run shell commands, invoke subagents, capture/revise memories, or settle/revoke assets. Only permitted Options bound to the subtask can execute.

See the [detailed OpenCode guide](https://github.com/everyxs/OptionMemory/blob/main/docs/opencode-memory-guide.md) for decision fields and the full contract.

## 4. Use DSH with the same MemoryCore

Link the checkout to a profile, adjusting the path:

```bash
dsh plugin --profile materials-agent add /absolute/path/to/optionmemory
```

Capture a memory:

```bash
dsh --profile materials-agent --patch ./cordis.patch.yml "Use bridge_capture to remember: this project uses pnpm. namespace=global, source_ref=session-a, idempotency_key=project-pnpm-v1."
```

Use `bridge_recall` and `bridge_revise` for the same document. OpenCode and DSH share its document/revision history rather than maintaining independent copies.

## 5. Work with existing Markdown

The three Bridge tools do **not** directly ingest arbitrary files. External Markdown first goes through the controlled `memory_parse_markdown_note` Option.

The current workflow provides:

- An allowed `markdownRoot` and namespace.
- Path-traversal, symlink, excluded-directory, and sensitive-path protections.
- Read-only parsing that leaves the source Markdown unchanged.
- Content-hash verification on Recall when `markdownRoot` is configured.
- New chunk versions after source changes; old chunks become `mapping_stale`.
- Source `memory_uri` values and preserved revision history.

Follow the complete configuration and ingestion script in [README Example 2](https://github.com/everyxs/OptionMemory/blob/main/README.md#example-2-use-the-new-value-after-an-experiment-note-changes). For conflicts and cross-host revision, see Examples 3 and 4 in the same document.

A Markdown update does **not** automatically revise an independent declarative fact. Structured facts retain their own evidence-governance path.

## 6. Configuration

Override the MemoryCore endpoint when necessary:

```bash
export OPTIONMEMORY_ENDPOINT='http://127.0.0.1:9070/text-query'
```

Select Simplified Chinese runtime messages:

```bash
export OPTIONMEMORY_LOCALE='zh-CN'
```

Machine identifiers and statuses remain unchanged. Localized messages and scoped cross-language recall do not imply a general multilingual semantic guarantee.

See the [bilingual policy](https://github.com/everyxs/OptionMemory/blob/main/docs/i18n.md) and [bilingual acceptance](https://github.com/everyxs/OptionMemory/blob/main/docs/bilingual-acceptance.md).

## 7. Verify the installation

```bash
pnpm build
pnpm test
```

The current documented baseline is **38 files and 137/137 tests passing**. Tests use isolated instances and do not require a production 9070 service.

Additional accepted workflows:

```bash
node scripts/phase4_csv_acceptance.ts
node scripts/phase4_memory_stomp_acceptance.ts
```

Read [Phase 4 acceptance](https://github.com/everyxs/OptionMemory/blob/main/docs/phase4-acceptance.md) and the [memory regression requirements](https://github.com/everyxs/OptionMemory/blob/main/docs/memory-regression-acceptance.md) before changing existing behavior.

## 8. Upgrade and safety

For an older database, follow the documented backup, migration, verification, and rollback procedure in the [README upgrade section](https://github.com/everyxs/OptionMemory/blob/main/README.md#5-upgrade-an-existing-database) and [field-authority policy](https://github.com/everyxs/OptionMemory/blob/main/docs/phase4-field-authority.md).

- Do not run migration, crash, cancellation, or failure-injection tests against production data.
- Use isolated RocksDB directories, ports, and Markdown roots for development.
- Do not modify real `AGENTS.md`, host profiles, or user configuration as a test side effect.
- Keep secrets and excluded file contents out of events, projections, logs, fixtures, and review attachments.
- Stage A acceptance scripts and pass tokens described in the roadmap are **not current installation tests**.
