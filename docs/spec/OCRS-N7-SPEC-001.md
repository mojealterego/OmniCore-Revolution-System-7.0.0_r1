# OCRS-N7-SPEC-001 — OmniCore Resolution System Ω
## Engineering specification and implementation register

**Source document:** `OmniCore_Resolution_Android_7_Specyfikacja_Inzynieryjna`  
**Revision:** 1.0 · **Date in source:** 2026-11-25 · **26 pages**  
**Target:** Android 7.0 Nougat / API 24 · NANO / LEGACY  
**Source baseline:** `4bd4cb29853dd0335dc1b04800bc5224f9232e31`  
**Directive:** OMEGA Autonomous Engineering Directive v2.3  
**Source status:** SPECIFICATION — requirements, not evidence of implementation.

> This repository document is a structured engineering transcription and work register of the supplied 26-page PDF. It preserves its identifiers, architecture, sequence, limits and acceptance requirements. The original PDF is the source artifact; this Markdown is not a claim that the PDF binary itself was committed.

## Governing rules

- Work only on `main`; no working branches, no force push, no destructive history changes. Before each write, compare current remote HEAD with the expected SHA; use a fast-forward/expected-SHA update and stop on conflict.
- Follow F0 → F1 → F2 → F3 → F4/F5 → F6/F7 → F8. Contract tests may be prepared early, but do not close or bypass a stage.
- Requirements are not statuses. A task is complete only with an implementation diff, commands, environment, source SHA, test ID, result/oracle and retained evidence.
- Tests with unavailable infrastructure may use deterministic simulation only for properties represented by the model. Label NATIVE, DST or HYBRID. DST does not prove physical boot, BSP/vendor compatibility, RF/modem/camera/TEE, thermals or real accelerator performance.
- Do not claim CTS/VTS, Google certification, release readiness, device compatibility or security-patch level without evidence.
- No APK milestone: this is a system-distribution transformation. The specified build outputs are system/boot/recovery/target-files images where supported by the actual target.
- Legacy Android is high risk. Keep it isolated; do not recommend it for banking, secrets or unrestricted internet until a documented backport and release qualification program is complete.

## Source structure — 24 chapters

### 01. Base audit and branch decision (PDF p.3)
Source facts: repository fork and baseline commit; Android 7.0/API 24/REL, NRD90M, historical security patch 2016-08-05; mirror root inventory. The source PDF's original branch observation is historical and must be reconciled with current repository state, not blindly replayed.
- [ ] REQ-N7-00: compare complete mirror with pinned android-7.0.0_r1 manifest.
- [ ] Inventory missing paths, blob mismatches, prebuilts, symlinks, executable modes, kernel/BSP and licenses.
- [ ] Record per-project deviations and immutable source references in `source-lock.json`.
- [ ] Verify branch/main policy and preserve historical refs without commits to master.

### 02. NANO hardware profile and budgets (p.4)
Design profile: ARMv7/32-bit, 512 MiB RAM, 480×854, 8 GB flash, Mali-400 example only—not confirmed device.
- [ ] REQ-N7-01: create explicit profile/config and mark all unverified device assumptions.
- [ ] Enforce planning RAM budget: 320 MiB OS/basic apps, 64 MiB system reserve, 64 MiB OmniCore PSS, 64 MiB margin; Core ≤16 MiB, PUI ≤24 MiB, worker ≤24 MiB (design targets, not measurements).
- [ ] Admission limits: one heavy job, two short jobs, queue ≤8, metadata ≤1 MiB/user-session.
- [ ] low-RAM product config, zRAM 128–256 MiB after measurement, preserve LMK.
- [ ] Validate GLES2/RGB565 only when supported; avoid full-screen blur/expensive layers.
- [ ] N7-RES-01: emulator 512 MiB, 1/2 clients, queue saturation, rotation and CPU throttle; device measurements separately.

### 03. Hermetic Nougat build and source reconstruction (p.5)
- [ ] REQ-N7-02: isolated x86_64 Linux historical build environment (documented Ubuntu 14.04/OpenJDK 8 baseline), restricted egress, pinned packages and SHA-256.
- [ ] Preserve make/Kati/Ninja and historical prebuilts; do not replace platform build wholesale with Soong.
- [ ] Pin separate Rust/NDK tooling if used; API24 ARMv7 target and Android.mk integration; no Rust unwind across FFI.
- [ ] Validate Git modes, symlinks, large objects and manifest alignment; identify kernel/emulator prebuilts.
- [ ] Build outside source tree with fixed OUT_DIR, LC_ALL=C, TZ=UTC.
- [ ] Baseline target only after inspecting actual lunch targets; no assumed device target.
- [ ] Save build log, module manifest, images, target_files, hashes and config.
- [ ] Two clean builds: compare outputs and document/remove nondeterminism.
- [ ] N7-BUILD gate: unmodified baseline build, emulator boot, SDK=24, boot_completed=1, no crash loop.

### 04. Surgical source integration map (p.6)
- [ ] REQ-N7-03: validate and create vendor/omnicore/{core,protocol,worker,policy,tests}.
- [ ] Add device/omnicore/nano product files only after BSP/product feasibility.
- [ ] Add packages/apps/OmniPUI and docs/ROADMAP.md.
- [ ] Minimal SystemServer registration behind feature flag; service facade/lifecycle separated from models.
- [ ] Private AIDL/Parcelable; avoid public SDK changes and exposing hidden APIs to arbitrary APKs.
- [ ] SystemUI limited to status/cancel/feature switch.
- [ ] Worker non-privileged UID; Android 7 SELinux policy, service/file contexts and neverallow.
- [ ] Android.mk/product package/copy rules and release keys separated from debug.
- [ ] Micro-diff rule: module compile + boot smoke after every integration slice.

### 05. Init, Binder, ART and ABI (p.7)
- [ ] REQ-N7-04: classic init/ServiceManager/Zygote/system_server architecture; register after required services.
- [ ] OnStart publishes Binder only; no network, heavy I/O or model load.
- [ ] Classic Java AIDL; explicit schema_major/minor and capabilities (no modern stable AIDL/APEX/VINTF assumptions).
- [ ] Native worker via bounded JNI or socket with peer credentials; prefer isolated process.
- [ ] JNI bounds, RAII FD/array handling, exception cleanup, attach/detach and panic/error mapping.
- [ ] ABI tests ARMv7 and x86; inspect ELF dependencies/symbols/API24 minimum.
- [ ] Boot without worker; native crash; FD leak; alignment; system_server/zygote restart and re-registration.

### 06. Legacy HAL, kernel, graphics and media (p.8)
- [ ] REQ-N7-05: retain pre-Treble libhardware HAL and device-specific Camera/Audio/gralloc integration.
- [ ] Separately qualify kernel, config, DTB, modem, firmware and proprietary blobs.
- [ ] Mali-400/ES2 capability probing; no assumptions of Vulkan/compute/NPU.
- [ ] Bounded tiled image decode (256/512px, max two tiles); validate dimensions before allocation.
- [ ] Camera API capability and fallback tests; no fabricated RAW capability.
- [ ] Audio PCM 16-bit/16 kHz mono STT baseline, ring-buffer bounds, focus/stop.
- [ ] Verify actual MediaCodec support; remote worker for large generation/RAW/video.
- [ ] Safe ContentResolver/SAF export compatible with API24.
- [ ] HAL tests: capabilities, software renderer fallback, audio focus, malformed media, device camera/modem/suspend.

### 07. Legacy security, updates and recovery (p.9)
- [ ] REQ-N7-06: vulnerability register for kernel/media/Bionic/Bluetooth/Wi-Fi/WebView/TLS/framework; backport and regression evidence.
- [ ] User build enforcing SELinux, no unnecessary debug/ADB/su/test keys.
- [ ] Identify actual Verified Boot/dm-verity, partition and recovery layout; do not assume AVB2/dynamic partitions/A-B.
- [ ] Determine FBE/FDE, Keystore hardware backing and limits; TLS policy and library capability.
- [ ] Signed target_files/OTA for actual device; recovery signature/fingerprint and power-loss tests.
- [ ] Track anti-rollback limitation as explicit release blocker if unsupported.
- [ ] Restrict legacy network, remote inference through trusted gateway, no silent data transfer, isolate outdated WebView.
- [ ] SEC-N7 tests: SELinux, bad signature, corrupt OTA/journal, approved boot/recovery, unresolved CVEs.

### 08. Reference architecture and trust boundaries (p.10)
- [ ] ARCH-01: Android control plane / isolated execution plane / resource-data plane.
- [ ] Request path: client/PUI → Binder facade → Policy Engine → scheduler/lease broker → worker → verifier.
- [ ] Carry request_id, user_id, capability, deadline, resource bounds and protocol version.
- [ ] Planner emits typed intents; executor only registered tools; verifier validates effects; critic cannot grant authority.
- [ ] Domain code independent of Android; API24/27/37 adapters isolated.
- [ ] Define TCB and treat models, plugins, documents, search results, remote replies and generated code as untrusted.
- [ ] Prove worker crash isolation, policy enforcement and cross-version contract.

### 09. IPC and wire protocol (p.11)
- [ ] REQ-IPC-01 protocol v1.0: submit/receipt, status, cancel, callback and capabilities.
- [ ] 128-bit request ID; user+operation-scoped idempotency key; same key/different payload hash → CONFLICT.
- [ ] Typed request/receipt/status schemas, monotonic deadline, consent reference.
- [ ] Inline payload ≤32 KiB (project policy); large media through bounded FD/stream with digest/length.
- [ ] Close FDs on cancel/timeout/peer death; never trust declared lengths or client paths.
- [ ] Typed error enum and sanitized exceptions; retry only transient/idempotent, ≤3 attempts with jitter/deadline.
- [ ] IPC-01 forged UID/user, Parcel overflow, invalid enum/null/FD; IPC-02 callback/sequence/terminal semantics; IPC-03 major/minor compatibility.

### 10. Orchestration, state and recovery (p.12)
- [ ] EXEC-01 state machine RECEIVED→VALIDATED→QUEUED→RUNNING→VERIFYING→SUCCEEDED; terminal REJECTED/FAILED/CANCELLED/EXPIRED.
- [ ] Atomic versioned transitions; terminal states never requeue; retry is an attempt under same request.
- [ ] Monotonic deadline tied to boot_id; wall time only for logs.
- [ ] Journal recovery revalidates consent; never replay irreversible effect blindly.
- [ ] Fair per-user scheduling, token buckets, admission for RAM/CPU/GPU/disk/network.
- [ ] Lease owner/expiry/generation and exactly-once release.
- [ ] SQLite transaction journal + outbox/idempotency; no exactly-once promise for uncontrolled external services.
- [ ] Bound max_steps/tool_calls/wall_time; zero orphan leases/duplicate terminal events.
- [ ] DST: 10,000 seeded interleavings, kill at write points, cancel-vs-commit, deadline/restart/full queue.

### 11. Policy, isolation and consent (p.13)
- [ ] SEC-01 capability = verb/resource/user scope/expiry/purpose; deny by default.
- [ ] Visible, revocable consent and audit for sensitive actions.
- [ ] Binder checks actual calling UID before identity clear; restore in finally; reauthorize at effect commit.
- [ ] Dedicated SELinux domains/labels, least-privilege rules; never global permissive/wildcard.
- [ ] File access via scoped FD/SAF, traversal/symlink/TOCTOU protections, digest/size and atomic publication.
- [ ] No model-provided arbitrary shell/exec.
- [ ] Egress allowlist, TLS validation, redirect/DNS/IP checks, block local/metadata endpoints.
- [ ] Prompt injection/tool output cannot modify policy or bypass consent.
- [ ] Tests cross-user, traversal, MITM/DNS rebinding, secret scanning/SBOM/CVE/signature; any failure blocks release.

### 12. Memory, privacy and RAG (p.14)
- [ ] MEM-01 short request context, local user memory, optional remote memory opt-in.
- [ ] Source deletion cascades chunks/index/cache and backup retention state.
- [ ] SQLite schema and compound user keys, parameterized queries, per-user quotas, atomic transactions.
- [ ] Version embeddings and rebuild index beside active index.
- [ ] Bounded/sanitized parser, chunking, budgeted top-k, source-range citations; inaccessible source yields no chunks.
- [ ] Typed graph edges with provenance/confidence; retain conflicts as versions.
- [ ] No raw prompts in default logs; hash/category/decision audit only.
- [ ] Keystore key separation and hardware-backed claims only with evidence.
- [ ] Tests cross-user/cache, delete during reindex, malformed PDF/ZIP/zip bomb, N-1 migration/full disk, partial-write integrity.

### 13. OmniBus federation, MCP and A2A (p.15)
- [ ] REQ-NET-01 authenticated node certificates, short leases, key rotation, ACL namespace; discovery off by default.
- [ ] Signed envelope fields, canonical JSON RFC8785, Ed25519 RFC8032, audience/expiry/nonce/revocation/replay cache.
- [ ] Content-addressed transfer, 256 KiB initial chunks, per-chunk/full digest, bounded window/backpressure.
- [ ] MCP server/tool allowlist, schemas, size limits; outputs untrusted.
- [ ] A2A identity/capability/task lifecycle against pinned version; do not claim full compatibility without tests.
- [ ] Offline selects local capabilities only; reconnect requires valid consent; circuit breaker and bounded probe.
- [ ] NET tests replay/signature, partition/loss/reorder/duplicate/reconnect, bandwidth, revoke-in-flight, malicious metadata.

### 14. Multimodal engines and result verification (p.16)
- [ ] AI-01 model registry: digest, license, modality, schemas, ABI, RAM/context/backend/runtime/policy/provenance.
- [ ] Reject model unless requirements met; no direct Binder authority.
- [ ] Text tokenizer/template/version, token budget, streaming backpressure and cancel.
- [ ] Tool-call JSON parsed into typed schema and policy checked.
- [ ] OmniPhoto non-destructive original, safe decode, EXIF/color, bounded tiles/export.
- [ ] OmniAudio consent-gated mic, PCM ring/resampling/time bounds, STT/TTS stream.
- [ ] OmniVideo worker progress/cancel and codec/FPS/resolution/duration validation.
- [ ] OmniRAW pinned decoder/fixtures; verifier type/size/hash/metadata/completeness.
- [ ] Backend choice by capability/privacy/RAM/thermal; no unsupported fake success; signed atomic model update/rollback.
- [ ] AI tests bad model/quant, cancel, absent accelerator, corrupt media, fixtures/uncertainty, data leakage.

### 15. PUI, interaction and accessibility (p.17)
- [ ] REQ-PUI-01 intent draft → proposed operations → risk/consent → execute → provenance/result.
- [ ] Visible remote/local status, consent, cancel and effects; no hidden background actions.
- [ ] UI never synchronously waits for inference; restore lifecycle state; cancel independent of render.
- [ ] Lock-screen privacy, keyboard/screen-reader full flow.
- [ ] SystemUI only lightweight adapter; PUI crash leaves standard launcher/settings.
- [ ] Never bypass system permission dialogs.
- [ ] PUI tests cold start/rotation, worker/UI crash, denial, TalkBack/font/contrast/focus, locked screen/user switch/revoke, full-disk export.

### 16. Observability, SRE and resource governance (p.18)
- [ ] OPS-01 structured event fields and redaction before sink; bounded rotating logs.
- [ ] Metrics queue/admission/leases/restarts/policy/latency/TTFT/tokens/PSS/RSS/thermal/network/journal recovery.
- [ ] Design SLO p95 control ≤100ms, cancel visible p95 ≤250ms, worker lease settle ≤2s; calibrate after baseline.
- [ ] Resource-pressure strategy: stop admission, evict cache, cancel batch, unload model, degrade backend; never kill system_server/random apps.
- [ ] Worker circuit open after 3 crashes/60s (design threshold), cooldown and one probe.
- [ ] OPS tests stress, restart, full log/disk, fake clock/thermal hysteresis, telemetry absence, p50/p95/p99 over ≥1000 events.

### 17. Deterministic Simulation Testbed (p.19)
- [ ] REQ-DST-01 production scheduler/parser/policy/broker/journal logic unchanged; replace only clock/network/resource/HAL/storage fault ports.
- [ ] Virtual event ordering (tick,priority,sequence); seed 0x4F4D4547 and campaign 0..999; JSONL schedule/digest/replay.
- [ ] Model bounded RAM/disk, I/O faults, network loss/dup/reorder, thermal, process crash; faults before/after commit points.
- [ ] Nominal, boundary, fault and adversarial scenarios with independent oracle.
- [ ] Assert no unauthorized effect, budgets, one terminal event, user isolation, no orphan FD, durability and finite convergence.
- [ ] Evidence includes source SHA, build hash, seed, event log, oracle, exit code, duration and replay command.
- [ ] Native thread-race tests supplement single-thread DST.

### 18. Pipeline, evidence, release and licensing (p.20)
- [ ] REL-01 pipeline: source lock → hermetic build → static analysis → unit/contract → integration → fault injection → security triage → signing → manifest verification → promotion.
- [ ] Evidence path `evidence/<source-sha>/`; tests/fixtures, tests/dst, tools/verify, ADR/architecture docs.
- [ ] Test record includes requirement/test ID, source SHA, environment, argv, seed, timestamps/duration, exit/result, output hashes and artifact paths.
- [ ] PASS only after actual execution and oracle; N/A requires rationale; unavailable environment = BLOCKED.
- [ ] Main-only fast-forward writes, no force, no requirement deletion/threshold retuning without ADR.
- [ ] SPDX/CycloneDX, pinned versions, NOTICE/license obligations, legal vendor blobs.
- [ ] Isolated release signer; test keys never release keys.
- [ ] No security patch date, CTS/VTS, certification or production claims without proof.

### 19. Risk register and stop conditions (p.21)
- [ ] R-01 critical unauthorized effect: capability/signature/UID/commit-point recheck; stop on bypass.
- [ ] R-02 bootloop/recovery: minimal hook, flag, isolated worker, smoke/recovery; stop if boot/recovery fails.
- [ ] R-03 resource exhaustion: broker/limits/backpressure/hysteresis; stop on budget/function regression.
- [ ] R-04 ABI/HAL/BSP mismatch: pinned target/symbol/capability probe; unsupported hardware feature denied.
- [ ] R-05 data loss/replay: journal/idempotency/nonce/recovery; stop on committed-data loss/repeated effect.
- [ ] R-06 source/dependency/test mismatch: lock/signature/SHA; mismatch BLOCKED.
- [ ] R-07 unavailable infrastructure: DST only for modeled property, physical claims excluded.
- [ ] R-08 model/blob license: provenance/distribution rights/notices; no unauthorized distribution.
- [ ] R-09 no transfer consent: local-only or DENIED.
- [ ] R-10 network unavailable: graceful degraded mode.

### 20. Integration across three OmniCore versions (p.22)
- [ ] REQ-XPLAT-01 shared platform-neutral domain/protocol; separate adapters and platform lockfiles/runners for Android API24/27/37.
- [ ] Shared JSON/binary fixtures; compatibility matrix 24↔27, 24↔37, 27↔37 both directions and loopback.
- [ ] Capability negotiation for unsupported modality; legacy never forced to exfiltrate or execute unsupported operation.
- [ ] Schema major migration coordinated; minor rollout backward compatible with ADR.
- [ ] Do not synchronize whole Android source trees.
- [ ] Android 8.1 baseline separately audited; do not infer integration from repo presence.
- [ ] COMPAT tests handshake, bounded hash transfer, revoke/cancel reconnect, unknown versions/features, offline journal, status/error enums.

### 21. Roadmap and dependencies (p.23)
- [ ] F0 P0: source lock + main branch, exact SHA, deviation list.
- [ ] F1 P0: clean baseline build/boot/SDK/logs, no regression.
- [ ] F2 P0: core/policy/IPC; ARCH/IPC/EXEC/SEC contracts, UID/deadline/cancel.
- [ ] F3 P0: worker/resource broker; RES/OPS isolation, leak-free recovery.
- [ ] F4 P1: PUI/media; UI/consent/photo/audio/export.
- [ ] F5 P1: memory/federation; MEM/NET isolation/replay/partition/retention.
- [ ] F6 P0: hardening/OTA; CVE/signatures/rollback/recovery.
- [ ] F7 P1: hardware/HAL/acceleration; BSP/drivers/measurements, contract-bound model support.
- [ ] F8 P0: Release Gate; all nine gates, manifest/SHA/evidence/limitations.
- Owners: ARCHITECT approves contracts; EXECUTOR implements; VERIFIER tests; SECURITY AUDITOR reviews trust boundaries; RELEASE GATE checks evidence. No external auditor required by source.

### 22. Test matrix (p.24)
- [ ] Expand each family to granular IDs (e.g. SEC-02.001), linked to requirement, command, SHA, environment and artifact.
- [ ] ARCH-01..03 NATIVE/DST; IPC-01..03 HYBRID; EXEC-01..04 DST+native.
- [ ] SEC-01..05 HYBRID; MEM-01..05 HYBRID; NET-01..05 DST+native.
- [ ] AI-01..06 HYBRID; PUI-01..06 NATIVE/DST; OPS-01..06 HYBRID; REL-01 HYBRID.
- [ ] Source PDF marks all test rows NOT RUN until actually executed.

### 23. Acceptance gates and evidence status (p.25)
- [ ] GATE-01 requirements: REQ→test ID→owner, full roadmap, approved criteria.
- [ ] GATE-02 architecture: ADR, TCB, diagrams, contracts, integration review/risk.
- [ ] GATE-03 implementation: real diff, no stubs, module compile/static checks.
- [ ] GATE-04 tests: NATIVE/DST/HYBRID, replay, result and evidence per test.
- [ ] GATE-05 integration: boot or explicitly bounded model, E2E, compatibility/regression.
- [ ] GATE-06 security: SELinux, SBOM, CVEs, policy, secrets, signing/isolation.
- [ ] GATE-07 reliability: recovery/fault injection/resources/watchdog/cancel/limits.
- [ ] GATE-08 docs: roadmap/SHA/manifest/logs/checksums/reproduction.
- [ ] GATE-09 acceptance: all required gates PASS, limitations/modes explicit.

### 24. Sources, limitations and immediate next step (p.26)
- [ ] Retain source baseline URLs and pinned commit/blob references in lock/evidence.
- [ ] Explicitly record that full source comparison, BSP, build and device checks are not proven until performed.
- [ ] Next source-defined action: establish/verify main at exact source SHA, audit mirror completeness, then reproduce clean historical baseline; do not modify master.
- [ ] No release until all mandatory gates pass.

## Acceptance state / status ledger

Status values: `NOT STARTED`, `IN PROGRESS`, `PASS`, `BLOCKED`, `NOT RUN`. Never infer PASS from a checklist, source reading, metadata, or a simulated result.

| Stage | Required evidence | Status at spec ingestion |
|---|---|---|
| F0 | exact lock, main, all source deviations, symlink/mode/blob/provenance/license audit | IN PROGRESS / OPEN |
| F1 | hermetic baseline build + emulator boot + SDK/log/image hashes | NOT RUN |
| F2–F7 | implementation diffs and linked test evidence | NOT STARTED / NOT RUN |
| F8 | GATE-01…09 all required PASS | BLOCKED |

See [project roadmap](../ROADMAP.md) and [source lock](../../source-lock.json). The roadmap is the progress ledger; this file is the requirements register.