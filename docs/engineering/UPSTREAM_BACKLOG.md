# Upstream Backlog

Ledger for upstream issue/PR reconciliation. Updated conservatively from fork worktree state and `/tmp/dcp-issues-full.json` + `/tmp/dcp-prs-full.json` snapshots; do not treat as authoritative without refreshing against GitHub.

## Legend

- **Priority**: `P0` critical correctness/security/data-loss; `P1` high correctness/compat; `P2` useful fix/feature; `P3` cleanup/docs; `TBD` needs triage.
- **Disposition**: `integrated` landed in fork; `ported` adapted from upstream PR; `partial` incomplete; `deferred` intentionally postponed; `blocked` external dependency; `upstream-candidate` suitable for upstream PR; `fork-only` not upstreamed; `TBD` untriaged.
- **Evidence/Notes**: commit SHA, test/check, or reason for defer/block. No fabricated dispositions.

## Issues

| # | Title | Labels | Author | Comments | Category | Priority | Owner | Disposition | Commit | Upstream | Evidence/Notes |
|---|---|---:|---|---:|---|---|---|---|---|---|---|
| #687 | [Bug]: Anchored nudge / message-ID text is inserted between a `reasoning` part and its `tool-call`, breaking OpenAI Responses sessions ("function_call was provided without its required 'reasoning' item") | bug | mysterfr | 0 | bug,provider | P0 | orchestrator | partial | a722509 |  | no synthetic text before tool-call in inject/restore |
| #666 | TUI renders internal <dcp-system-reminder> nudges and message-ID markers in user-visible chat (OpenCode 2.1.4, DCP 3.2.0) |  | lutfykumar | 6 | bug,metadata | P0 | orchestrator | partial | a722509,e9d963a |  | nudge moved to system prompt; strip hardening |
| #650 | [Bug] V1 entrypoint writes one session's compression blocks into another session's state file when sessions are concurrently active |  | gmnstr | 2 | bug,state | P0 | orchestrator+state-worker | partial | 6c2f2dd,562fe41 |  | init lock + V1 getState wiring; compress tool proxy still limited |
| #642 | [Bug]: Stray message number like @12@ shows up at the end of replies on OpenCode V2 |  | iamhenry | 2 | bug,metadata | P0 | orchestrator | partial | e9d963a |  | strip compact tags always |
| #632 | [Bug]: GPT models copy compact @N@ reference tags into their replies on OpenCode v2 |  | kernel-oops | 6 | bug,metadata | P0 | orchestrator | partial | a722509,e9d963a |  | nudge moved to system prompt; strip hardening; V2 json sanitizer |
| #608 | [Bug]: Nudge text and message ID tags render visibly in UI at end of assistant messages |  | brdcastro | 6 | bug,metadata | P0 | orchestrator | partial | a722509,e9d963a |  | nudge moved to system prompt; clone V1 transform |
| #688 | opencode 2.3.0: CLI-side reconciliation fails with 'RPC is unavailable: dcp' (setup calls ctx.rpc.register in hosts without RPC) |  | mouhammad-raddad | 1 | bug,host | P1 | orchestrator | partial | a722509 |  | V2 RPC guarded |
| #672 | [Bug]: Protected task/subagent outputs re-appended verbatim on every recompression — duplicate notifications and net-negative context growth |  | diogoideguchi | 0 | bug,compress | P1 | compress-worker | integrated | 2655cbb |  | protected tool lineage dedupe across recompression |
| #664 | V2 server plugin never displays compression notifications - report() is a debug-log no-op |  | skyforrun | 0 | bug,ux | P1 | host-worker | open |  |  | assigned to host workstream |
| #659 | Token counting can block OpenCode's event loop for minutes on long single-character runs |  | kernel-oops | 2 | perf,token | P1 | state-worker | integrated | 6c2f2dd |  | tokenizer bounds/fallback |
| #692 | [Bug]: DCP prunes OpenCode's synthetic "NO LONGER in Plan mode" message, leaving stale Plan-mode instructions |  | mikfilldev | 0 | bug,prune | P1 | compress-worker | integrated | bf58980 | #696 | preserve Plan-mode transition messages; landed bf58980/2655cbb |
| #690 | [Feature]: Let the agent read or question a compressed block without decompressing it |  | jflowers | 0 | TBD | TBD | TBD | open |  |  |  |
| #689 | Is the Plugin Development Dead ? |  | Rahulsharma0810 | 1 | TBD | TBD | TBD | open |  |  |  |
| #685 | [Bug]: `/btw` side questions bypass pruning — `session.generate` is never pruned, so they fail at the provider limit |  | Ariche2 | 0 | TBD | TBD | TBD | open |  |  |  |
| #676 | bug: Prompt text overlaying input field |  | 3dyuval | 0 | TBD | TBD | TBD | open |  |  |  |
| #667 | [Bug]: orged user/system reminder referencing opencode.md (plugin 3.1.14 + opencode 1.19.1) | bug | tannin-dragon | 0 | TBD | TBD | TBD | open |  |  |  |
| #662 | [Bug]: Nudge reminders are persisted into assistant message text, rendering system-reminder blobs in the chat transcript |  | codemonstur | 1 | TBD | TBD | TBD | open |  |  |  |
| #658 | [Bug]: Percent context thresholds evaluate against a stale cached limit (200000) instead of the merged registry limit (1000000) |  | cristoslc | 0 | bug,token | P1 | backlog-worker | deferred |  |  | not ported: no upstream PR ref fetched (issue-only); needs reproduction/targeted fix in context limit resolution |
| #654 | [Bug]: compress tool throws "Attempted to assign to readonly property" on OpenCode V2 (in-place mutation of readonly host message objects) |  | 3573b4n | 1 | TBD | TBD | TBD | open |  |  |  |
| #640 | [v2] createSystemPromptHandler pushes a bare string into output.system, which violates the v2 SystemPart schema — latent now, silently corrupting when reached |  | famewolf | 0 | TBD | TBD | TBD | open |  |  |  |
| #631 | Getting DCP working on OpenCode 2.0.16 — verified setup + two config-handling issues |  | famewolf | 0 | TBD | TBD | TBD | open |  |  |  |
| #615 | [Bug]: Tool call IDs are not globally unique across messages | bug | Crazyphil | 0 | TBD | TBD | TBD | open |  |  |  |
| #614 | [Bug] injectMessageIds can double-inject dcp-message-id tags into mid-conversation messages, permanently breaking prompt prefix cache |  | xiaoqiong0v0 | 0 | TBD | TBD | TBD | open |  |  |  |
| #611 | Consider Manual mode as the default to prevent destructive autonomous compression |  | 1kUnD0G | 0 | TBD | TBD | TBD | open |  |  |  |
| #609 | /dcp-compress slash command not registered on recent OpenCode versions (command snapshot timing) |  | 1kUnD0G | 0 | TBD | TBD | TBD | open |  |  |  |
| #595 | [Bug]: Resuming a subagent via task_id silently rewrites all previous task results with the latest reply | bug | jensenojs | 1 | TBD | TBD | TBD | open |  |  |  |
| #591 | [Feature]: Make the DCP panel usable with the keyboard |  | cairodavila | 0 | TBD | TBD | TBD | open |  |  |  |
| #588 | [Bug]: The command /dcp is not registered, eventhough it is referenced for (re-)enabling auto compression mode | bug | asyncEleven | 0 | TBD | TBD | TBD | open |  |  |  |
| #585 | [Bug]: Plugin silently fails to load — runtime value-import of @opencode-ai/plugin unresolved in plugin cache | bug | jwhandy3 | 2 | TBD | TBD | TBD | open |  |  |  |
| #579 | [Bug]: Plugin UI crashes the OpenCode desktop (Electron) renderer, headless engine is fine |  | Moore2877 | 0 | TBD | TBD | TBD | open |  |  |  |
| #578 | [Feature]: Add sweep/decompress/recompress action buttons to TUI panel | enhancement | Gedof | 0 | TBD | TBD | TBD | open |  |  |  |
| #577 | [Feature]: Expose compaction/compression hooks for cross-plugin compatibility (e.g., Engram memory persistence) |  | Milor123 | 1 | TBD | TBD | TBD | open |  |  |  |
| #575 | [Bug]: Plugin silently fails to load — missing transitive dep 'tiktoken' (3.1.13) |  | licat2023 | 1 | TBD | TBD | TBD | open |  |  |  |
| #573 | [Bug]: compress feedback loop burns 738K tokens in one session — summary grows monotonically while accepting stale endId |  | js-sknk | 0 | TBD | TBD | TBD | open |  |  |  |
| #563 | Bug: Stale stats and incorrect token breakdown after /Compaction |  | licat2023 | 0 | TBD | TBD | TBD | open |  |  |  |
| #562 | [Bug]: Angle brackets at the end of message | bug | lootbugger | 0 | TBD | TBD | TBD | open |  |  |  |
| #561 | [Feature]: optionally run sweep before automatic compression |  | Sboursen | 0 | TBD | TBD | TBD | open |  |  |  |
| #560 | [Bug]: Context compaction may replay stale approval text as latest user input, causing PLAN agent to bypass mode restrictions | bug | lichzeta | 0 | TBD | TBD | TBD | open |  |  |  |
| #558 | [Feature]: document jsonc examples | enhancement | sbe-arg | 0 | TBD | TBD | TBD | open |  |  |  |
| #557 | [Feature]: delete session state file when session is deleted |  | tomasWade | 0 | TBD | TBD | TBD | open |  |  |  |
| #553 | Stepping In Temporarily to Maintain the Project |  | LeXwDeX | 0 | TBD | TBD | TBD | open |  |  |  |
| #552 | [Meta] Comparison to cortexkit/magic-context | bug | HaleTom | 3 | TBD | TBD | TBD | open |  |  |  |
| #551 | [Bug]: "compress" boundary IDs orphaned after auto-compaction; error wording misleads the agent |  | ricardo-js-santos | 2 | TBD | TBD | TBD | open |  |  |  |
| #549 | [Bug]: "Message ID alias capacity exceeded" persists in v3.1.12 — regression of #452, session permanently unusable past 9999 messages |  | ricardo-js-santos | 3 | TBD | TBD | TBD | open |  |  |  |
| #548 | [Bug]: Compression triggers below minCompressionThreshold (system-level override bypasses configured threshold) |  | YoungJurry | 1 | TBD | TBD | TBD | open |  |  |  |
| #520 | [BUG] Anthropic doesnt like DCP -- still having this issue regularly (assistant message prefill) |  | caleb-reyes-op | 2 | TBD | TBD | TBD | open |  |  |  |
| #505 | [Feature]: Compound Context Thresholds and Provider-Level Model Limits | enhancement | Benedek45 | 2 | TBD | TBD | TBD | open |  |  |  |
| #497 | [Feature]: Allow removing tools from default protected tools list | enhancement | sergeyk-symbiotic | 1 | TBD | TBD | TBD | open |  |  |  |
| #490 | [Bug]: AI said the compress is blocked by manual mode given it is a manual trigger /dcp compress | bug | allanchan339 | 2 | TBD | TBD | TBD | open |  |  |  |
| #489 | [Feature]: Re-Compress or Re-Compaction of old history | enhancement | tisDDM | 3 | TBD | TBD | TBD | open |  |  |  |
| #475 | [Feature]: Force re-reading of AGENTS.md after each compaction | enhancement | bogorad | 2 | TBD | TBD | TBD | open |  |  |  |
| #457 | [Bug]: DCP context window may leak pre-fork messages after `/fork message` (model issue uncertain) | bug | InCerryGit | 4 | TBD | TBD | TBD | open |  |  |  |
| #439 | [Feature] per-model manualMode |  | Skeptomenos | 2 | TBD | TBD | TBD | open |  |  |  |
| #437 | [Feature] LLM compression efficiency metrics |  | DanielusG | 1 | TBD | TBD | TBD | open |  |  |  |
| #424 | [Feature]: Context offload along with compression ( RLM like ) |  | manorit2001 | 0 | TBD | TBD | TBD | open |  |  |  |
| #393 | DCP Commands only work in TUI client |  | attkri | 7 | TBD | TBD | TBD | open |  |  |  |
| #258 | [Feature] Considering adding pruning thinking token |  | Steve37vn | 12 | TBD | TBD | TBD | open |  |  |  |

## PRs

| # | Title | Labels | Author | Comments | Category | Priority | Owner | Disposition | Commit | Upstream | Evidence/Notes |
|---|---|---:|---|---:|---|---|---|---|---|---|---|
| #694 | fix(v1): register /dcp command in opencode config hook |  | s1reyash | None | bug,commands | P1 | orchestrator | ported | 5eb678e |  | port PR#694 registerV1Commands |
| #663 | perf: reuse one tokenizer and bound the cost of counting huge inputs |  | aiev | None | perf,token | P1 | state-worker | integrated | 6c2f2dd |  | reuse tokenizer/bound cost |
| #639 | fix: reuse one tokenizer instead of building one per countTokens call |  | kernel-oops | None | perf,token | P1 | state-worker | integrated | 6c2f2dd |  | reuse tokenizer |
| #597 | fix: preserve per-round subagent task results on resume |  | LHMQ878 | None | bug,subagent | P1 | compress-worker | integrated | 2655cbb |  | seed task results from stored output on resume |
| #582 | fix: account for current context growth in token usage |  | bittylicious | None | bug,token | P1 | state-worker | integrated | 6c2f2dd |  | account for context growth |
| #564 | fix: stale stats and incorrect token breakdown after Compaction |  | licat2023 | None | bug,state | P1 | backlog-worker | ported |  | #564 | ported: skip compacted assistants in context stats + reset stats/timing on compaction (lib/commands/context.ts, lib/state/utils.ts); targeted tests pass |
| #696 | fix(prune): preserve OpenCode Plan-mode transition messages |  | s1reyash | None | bug,prune | P2 | compress-worker | integrated | 2655cbb |  | preserve plan-mode transition messages |
| #695 | fix(v2): prune messages on session.generate hook without injecting prompts |  | s1reyash | None | feat,v2 | P2 | orchestrator | ported | 5ffa49a |  | generate hook guard no prompt injection |
| #671 | fix(config): default context limits to a share of the model window |  | Jonakss | None | fix,config | P2 | host-worker | integrated | cad5757 |  | percentage context limits |
| #670 | fix: resolve the model context limit before injecting nudges on a fresh process |  | plfavreau | None | fix,config | P2 | orchestrator | ported | 5ffa49a |  | fresh-process context limit lookup |
| #651 | build: bump @opencode/plugin, move OpenTUI and solid-js to peer dependencies |  | amnesiaof | None | build,deps | P2 | host-worker | partial | cad5757 |  | OpenTUI/solid-js peer deps; @opencode/plugin bump pending review |
| #628 | fix: register /dcp-compress in the OpenCode v2 slash palette |  | ScoFan-official | None | feat,ux | P2 | orchestrator | ported | 5eb678e |  | port PR#628 v2 slash palette |
| #616 | fix: coerce mis-wrapped compress content args and teach format on rejection |  | kido5217 | None | bug,compress | P2 | compress-worker | integrated | 2655cbb |  | coerce mis-wrapped content args |
| #648 | chore(scripts): remove unreferenced Python analysis CLIs |  | amnesiaof | None | chore,maint | P3 | host-worker | integrated | cad5757 |  | removed unreferenced python CLIs |
| #698 | fix(compress): deduplicate protected tool outputs across recompression |  | s1reyash | None | None | None | bug,compress | P1 | compress-worker | integrated | cf3cdb1 |  | merged in cf3cdb1 backlog workstream; dedup protected tool outputs across recompressions |
| #697 | fix(messages): append injected text after tool parts to preserve reasoning pairing |  | s1reyash | None | None | None | bug,messages | P1 | backlog-worker | integrated |  |  | reasoning/tool-call pairing already preserved in current v1 inject + v2 messages; added v2 regression test (tests/v2-messages.test.ts) |
| #693 | fix(state): preserve compression state across native compaction (compress-only guard) |  | Jj202307 | None | None | None | bug,state,compaction | P1 | backlog-worker | deferred |  | #693 | not ported: conflicts with current resetOnCompaction semantics and touches hot hooks/state/v2 paths; needs careful design pass |
| #691 | feat: add read_original and investigate tools for compressed blocks |  | jflowers | None | None | None | TBD | TBD | TBD | open |  |
| #669 | fix(v2): avoid blocking TUI setup on RPC and prevent inotify watcher loop |  | thehaven | None | None | None | bug,v2,perf | P1 | host-worker | integrated | cf3cdb1 |  | merged in cf3cdb1 backlog workstream; avoid blocking TUI setup on RPC/prevent inotify watcher loop |
| #660 | Count tokens in a killable child process so a slow encode cannot block OpenCode |  | kernel-oops | None | None | None | TBD | TBD | TBD | open |  |
| #649 | refactor: collapse duplicated prune, inject, state hydration and nudge helpers |  | amnesiaof | None | None | None | refactor | P3 | backlog-worker | deferred |  |  | not landed; only port truly safe non-hot-file refactors, defer risky dedupe |
| #647 | fix: preserve tool results when call IDs are reused | Y | March-7 | None | None | None | bug,tools | P1 | backlog-worker | deferred |  | #647 | not ported this pass: cross-cutting (11 files, tool-id lineage/prune/cache/v2); needs dedicated careful port + tests |
| #627 | Opencode v2 compatibility improvements |  | sasa-tomic | None | None | None | TBD | TBD | TBD | open |  |
| #621 | feat: reclaimable cost map, in-place recondense, and long-session freeze fix |  | Ther-zh | None | None | None | TBD | TBD | TBD | open |  |
| #594 | Optional learning pass prior to compression |  | Malkovsky | None | None | None | TBD | TBD | TBD | open |  |
| #589 | fix: reconstruct compression state after fork and compaction |  | omri1100 | None | None | None | TBD | TBD | TBD | open |  |
| #569 | fix: move assignMessageRefs after prune to prevent orphan alias leak |  | zhexulong | None | None | None | TBD | TBD | TBD | open |  |
| #559 | feat: delete session state file when session is deleted |  | tomasWade | None | None | None | feat,state | P2 | backlog-worker | ported |  | #559 | ported deleteSessionState on session.deleted (lib/hooks.ts, lib/state/persistence.ts); ENOENT ignored; targeted tests pass |
| #530 | fix: preserve DCP state across compaction, protect reasoning signatures, resolve ignored boundary refs |  | tracycam | None | None | None | TBD | TBD | TBD | open |  |
| #525 | feat: delegate compression | Y | loss-and-quick | None | None | None | TBD | TBD | TBD | open |  |
| #510 | Harden DCP chat transforms and clarify compacted output |  | gmnstr | None | None | None | TBD | TBD | TBD | open |  |
| #473 | all time stats tweaks |  | spoons-and-mirrors | None | None | None | TBD | TBD | TBD | open |  |
| #423 | DCP TUI | Y | Tarquinen | None | None | None | TBD | TBD | TBD | open |  |
