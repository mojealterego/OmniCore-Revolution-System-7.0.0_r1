# OmniCore Revolution System Ω — Android 7.0

> **Wiążący rejestr wymagań:** [OCRS-N7-SPEC-001 — pełny podział rozdziałów 01–24, wymagania, zadania i kryteria](spec/OCRS-N7-SPEC-001.md). Każdy punkt PDF jest rozpisany jako zadanie odbiorowe. Nie pomijaj pozycji ani nie zmieniaj statusu bez dowodu.
>
> **Stan źródła:** PDF 26 stron, rev. 1.0, 25.11.2026. Rejestr w repo zachowuje identyfikatory REQ/test/gate, architekturę, budżety, limity, ryzyka i procedury. Wymagania nie są dowodem wdrożenia.
>
> **Zasady:** wyłącznie `main`; bez branchy roboczych, force-push i kasowania; F0→F8 bez przeskakiwania. Każdy PASS wymaga diffu, SHA, komendy, środowiska, testu/oracle i artefaktu. Testy nie są RUN tylko dlatego, że opisano je w specyfikacji. To transformacja obrazu systemu Android, nie APK jako cel końcowy.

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


## F0 — aktualizacja dowodów 2026-12-07

F0 pozostaje OTWARTE. Audyt dotyczy przypiętego drzewa AOSP `4bd4cb29853dd0335dc1b04800bc5224f9232e31` (`ae67f2124074248be5b008c8dbde833ebd552087`). Aktualny HEAD `main` przed aktualizacją dowodów: `221f388b6a9960bb9802a7392488539d7624826c`. Porównanie baseline → HEAD wykazuje 3 commity i wyłącznie pliki organizacyjne `AGENTS.md`, `docs/ROADMAP.md`, `source-lock.json`; drzewo AOSP nie zostało zmienione. W repozytorium użytkownika lista gałęzi zawiera tylko `main`; nie wykonywano operacji na `master`.

**Manifest:** tag `android-7.0.0_r1` rozwiązuje się przez obiekt tagu `655a3766c70cb09ee7566a647a66830c9e695fe0` do commitu `b299c955daf3ebd3a8a016263b5c0027d960fa0c`. Odczyt `default.xml` potwierdził 519 wpisów projektu. Po rozbiciu dużych drzew na poddrzewa audyt obecności ścieżek obejmuje 498 potwierdzonych katalogów i 21 brakujących ścieżek; liczba pozycji niezweryfikowanych wynosi 0. Lista oraz klasyfikacja `default_group` są zapisane w `source-lock.json`. Nie usuwaj brakujących pozycji z manifestu bez osobnej decyzji i dowodu źródłowego.

**Porównanie zawartości upstream — próbka czterech dużych projektów:** `platform_build`, `platform_bionic`, `platform_frameworks_base` i `platform_system_core` porównano po przypiętych tagach i drzewach Git. W dopasowanych wpisach nie znaleziono różnic blobów ani trybów. Mirror nie zawiera 13 wpisów widocznych w upstream: 12 plików `.gitignore` oraz jednego pliku testowego MP4 w `frameworks/base/media/tests/contents/media_api/videoeditor/`. W porównaniu `platform_build` wyłączono z lokalnego drzewa trzy osobne projekty zagnieżdżone (`blueprint`, `kati`, `soong`), zgodnie z manifestem. To próbka, nie dowód zgodności wszystkich 519 projektów.

**Tryby i symlinki:** root ma 29 wpisów: 25 katalogów, 2 pliki zwykłe i 2 symlinki. Symlink `Android.bp` wskazuje `build/soong/root.bp`; `bootstrap.bash` wskazuje `build/soong/bootstrap.bash`. Pełna inwentaryzacja wszystkich trybów wykonywalnych i symlinków w całym drzewie nadal nie jest zakończona: odpowiedzi rekursywne dla `external/` i `prebuilts/` są ucinane i wymagają dalszego rozbicia.

**BSP i licencje:** nie wybrano konkretnego urządzenia NANO; nie potwierdzono zgodnego kernel/BSP, DTB/DTBO, firmware ani vendor blobs. Metadane repozytorium nie wskazują licencji, a pełny spis SPDX/CycloneDX, NOTICE i praw dystrybucyjnych nie został wykonany. Nie wolno deklarować fizycznej gotowości urządzenia ani prawa do dystrybucji niezweryfikowanych binariów.

**Build i testy:** baseline build, emulator boot, kontrola SDK 24 i testy systemowe pozostają NOT RUN. F0 nie przechodzi do F1; nie zmieniono checkboxa F0.


### F0 — kontrola manifestowych linków root

Zweryfikowano oba symlinki root i deklarację `copyfile` z manifestu: `Android.bp → build/soong/root.bp` (target istnieje), `bootstrap.bash → build/soong/bootstrap.bash` (target istnieje i ma tryb wykonywalny `100755`), a root `Makefile` ma identyczny blob SHA jak `build/core/root.mk`. Dowody i hashe targetów zapisano w `source-lock.json`.

Z 21 brakujących ścieżek manifestu 9 należy do grupy domyślnej, a 12 ma jawne grupy `notdefault`. Brakujące pozycje nie zostały usunięte ani zastąpione. Weryfikacja root linkfile/copyfile nie zamyka jeszcze pełnego spisu symlinków w całym drzewie.


### F0 — rozstrzygnięcie pustych projektów upstream i traversal drzew

Manifest `android-7.0.0_r1` nadal zawiera 519 projektów. W spłaszczonym mirrorze 21 ścieżek nie występuje, ale nie wszystkie oznaczają brak kodu. Dla 7 brakujących ścieżek domyślnej grupy uzyskano dokładne commity/tagi AOSP i potwierdzono puste drzewo Git `4b825dc642cb6eb9a060e54bf8d69288fbee4904`: `external/donuts`, `external/lld`, `frameworks/opt/emoji`, `frameworks/opt/inputconnectioncommon`, `hardware/intel/common/bd_prov`, `hardware/intel/sensors`, `packages/apps/Phone`. Nie należy tworzyć dla nich sztucznych katalogów ani placeholderów.

Pozostałe 2 brakujące pozycje z grupy domyślnej — `external/archive-patcher` i `system/nvram` — mają widoczne tagi `android-7.0.0_r1` w oficjalnym Gitiles, lecz nie uzyskano jeszcze wiarygodnego identyfikatora commitu i drzewa tagu. Pozostają nierozstrzygnięte. 12 brakujących pozycji `notdefault` jest jawnie poza domyślną grupą synchronizacji.

**Traversal Git tree:** wszystkie 25 katalogów root zostały odczytane. Duże drzewa rozbito na poddrzewa: `external/` = 235 bezpośrednich poddrzew, `prebuilts/` = 18; wszystkie zapytania poddrzew zwróciły kompletne wyniki bez truncation. Zliczenie wszystkich trybów plików i walidacja wszystkich celów symlinków nadal pozostają do wykonania. Root `Android.bp`, `bootstrap.bash` i manifestowy `Makefile` zostały zweryfikowane osobno.

F0 pozostaje OTWARTE: dwa źródła domyślne nie mają jeszcze rozstrzygniętego commitu/drzewa w tym audycie, a pełne porównanie blobów dla wszystkich projektów, walidacja symlinków, BSP i licencje nie są zamknięte. F1 nie został rozpoczęty.


### F0 — uzupełnienie audytu manifestu i pełnego spisu trybów (2026-12-07)

Przed aktualizacją dowodów potwierdzono ponownie `main` na HEAD `55ff30c17fb1f76660bb05e35c36d2831b7e4844`; repozytorium zawiera wyłącznie gałąź `main`. Historyczny commit bazowy specyfikacji pozostaje `4bd4cb29853dd0335dc1b04800bc5224f9232e31` i nie jest bieżącym HEAD repozytorium OmniCore.

**Rozstrzygnięcie brakujących ścieżek default:** wszystkie 9 brakujących ścieżek z grupy domyślnej ma teraz identyfikowalny stan upstream: 7 projektów ma już zapisane konkretne commity z pustym drzewem, a dla dwóch pozostałych potwierdzono tag `android-7.0.0_r1` i puste drzewo `4b825dc642cb6eb9a060e54bf8d69288fbee4904`:
- `external/archive-patcher`: tag object `aacb7de19e872489f288d8ea08127cfa0fa81cb0`, commit `81918d517897eb07da8eacbd03c57190c6d5edda`.
- `system/nvram`: tag object `214884da68ffb3bff4d24149f4f6cac58963babb`, commit `c8e2b037667539ddbde0a0a782b8258964ca4fce`.

Oba commity mają komunikat `Initial empty repository` i wskazują na puste drzewo Git. Referencje tagów i commitów są zapisane w `source-lock.json`. Nie należy tworzyć sztucznych katalogów ani placeholderów dla pustych projektów. Z 21 brakujących ścieżek manifestu: 9 należy do grupy default i jest pustych upstream; 12 należy do grup `notdefault`. Cały manifest nadal ma 519 projektów: 498 ścieżek istnieje w mirrorze, 21 nie występuje w drzewie mirroru, 0 pozostaje nierozstrzygniętych na poziomie obecności ścieżki.

**Pełny spis trybów drzewa źródłowego:** odczytano wszystkie 25 katalogów root; 23 drzewa odczytano wprost, a `external/` (235 bezpośrednich poddrzew) i `prebuilts/` (18 poddrzew) rozbito na kompletne, nieucięte odpowiedzi. Łącznie 276 rekursywnych odpowiedzi miało `truncated=false`. W spisie wpisów typu blob: 466 917 plików `100644`, 16 438 plików wykonywalnych `100755` i 1 157 symlinków `120000` (484 512 blobów łącznie). Dwie symlinki root zostały już zweryfikowane względem celów manifestu. Pozostałe 1 155 symlinków zostały zinwentaryzowane, ale ich payloady/celów jeszcze nie zweryfikowano — to pozostaje otwartą pozycją F0. Szczegóły per katalog znajdują się w `source-lock.json`.

**F0 nadal OTWARTE.** Nie zamykam etapu i nie przechodzę do F1: porównanie upstream obejmuje nadal tylko cztery reprezentatywne duże projekty, a nie wszystkie 519; nie zakończono walidacji 1 155 symlinków, proweniencji binariów/prebuilts, kwalifikacji konkretnego BSP ani pełnego spisu licencji/SPDX/CycloneDX. Baseline build, emulator boot, SDK 24 i testy systemowe pozostają `NOT RUN`. Checkbox F0 pozostaje niezaznaczony.


**Kontrola przykładowego symlinka upstream:** `external/boringssl/arm_arch.h` ma blob symlinka `39588873a9bb2f70aff4daec0f336dbd41f0952e`, którego payload to `src/crypto/arm_arch.h`. Tego celu nie ma w drzewie projektu, natomiast istnieje `src/include/openssl/arm_arch.h`. Ten sam blob linku i ta sama nierozwiązana ścieżka występują w tagowanym upstream `aosp-mirror-neo/platform_external_boringssl` (`android-7.0.0_r1`, commit `c79be54ba3206605350204e419e4078906456da6`). Klasyfikacja: anomalia obecna również w upstream, przyczyna jeszcze nieustalona (np. generated/build-time path nie została potwierdzona). Nie naprawiać automatycznie. Pozostałe 1 154 symlinki spoza root nie zostały jeszcze sprawdzone.
