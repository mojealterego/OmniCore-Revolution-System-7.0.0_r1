# OmniCore Revolution System Ω — Android 7.0

Źródło: OCRS-N7-SPEC-001 rev. 1.0, rozdziały 01–24. Wyłącznie main. Identyfikator specyfikacji pozostaje stabilny. Wszystkie wymagania i bramki źródłowej specyfikacji pozostają obowiązujące.

- [ ] F0 (P0) — REQ-N7-00: bazowy lock, main, kompletność manifestu, odchylenia blobów, symlinków, modes, prebuilts, BSP i licencji; source-lock.json.
- [ ] F1 (P0) — REQ-N7-02: hermetyczny baseline build, powtarzalność, boot i SDK 24.
- [ ] F2 (P0) — REQ-N7-03/04, ARCH/IPC/EXEC/SEC: core, policy, kontrakty, UID, deadline i cancel.
- [ ] F3 (P0) — REQ-N7-01, OPS/DST: worker, resource broker, izolacja, recovery i replay.
- [ ] F4 (P1) — PUI/AI: interfejs, zgody, media, eksport i dostępność.
- [ ] F5 (P1) — MEM/NET/XPLAT: pamięć, federacja, retencja, kompatybilność API 24/27/37.
- [ ] F6 (P0) — REQ-N7-06, SEC/REL: hardening, CVE, OTA, podpisy, rollback i recovery.
- [ ] F7 (P1) — REQ-N7-05, HAL/AI: sprzęt, BSP, akceleracja i kontrakty.
- [ ] F8 (P0) — REL/XPLAT: release gate, wszystkie GATE-01..09, SHA, manifest, dowody.

## F0 — dowód 2026-12-02
HEAD audytu: ade3b4c98539b4cbf75db1153822c6475f579ba8. Drzewo cb0c7c9254fea684f03d8c744708ab42d83be7d1. Baseline 4bd4cb29853dd0335dc1b04800bc5224f9232e31; root identyczny poza AGENTS.md. Manifest aosp-mirror/platform_manifest, commit b299c955daf3ebd3a8d016263b5c0027d960fa0c, blob default.xml 81297007c9f1db2f0a2ec0595e8b8e118ac99846. Z 519 projektów 294 mają potwierdzoną ścieżkę tree, 7 nieobecnych, 218 niesprawdzonych; 8 drzew nadrzędnych odczytano bez błędu. Braki default: external/archive-patcher, external/donuts, external/lld, system/nvram. Braki notdefault: external/adt-infra, external/jline, prebuilts/eclipse-build-deps. Obecność ścieżki nie oznacza identyczności zawartości. F0 pozostaje otwarte: pełny lock, porównanie upstream, symlinki, modes, binaria, BSP, licencje. Nie przechodzić do F1 przed odbiorem F0. Wszystkie testy systemowe NOT RUN.

GATE-01 wymagania; GATE-02 architektura; GATE-03 implementacja; GATE-04 testy; GATE-05 integracja; GATE-06 bezpieczeństwo; GATE-07 recovery; GATE-08 dowody; GATE-09 odbiór. Każdy test musi posiadać ID, SHA, środowisko, polecenie, wynik i dowód; NATIVE/DST/HYBRID. Symulacja nie dowodzi fizycznego wdrożenia.
