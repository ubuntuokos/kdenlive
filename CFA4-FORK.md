# CFA4-FORK: a CFA4 szabályai ebben a külső fork-tárolóban

Ez a tároló az **KDE/kdenlive** ágának forkja (alapértelmezett ág: `master`). Terv: `TAROLO-EGYSEGESITES-001` a CFA4-Plans tárolóban (C profil, jóváhagyva: István, 2026-12-19). A fájl a CFA4 szabályait rögzíti; a tároló saját fájljait (köztük az upstream `AGENTS.md`/`CLAUDE.md`, ha van) **nem írja felül**.

## Szerep
A Kdenlive videószerkesztő (C++/QML, KDE). A CFA4 az editor `docs/kdenlive-parity.md` szerinti funkció-referenciaként használja (R8.1); a szerepet jóváhagyott terv határozza meg.

## Szabályok
1. **Az upstream fájlokhoz nem nyúlunk a CFA4-szabályok miatt.** A CFA4 AGENTS.md-magját nem másoljuk ide (R0.7 eltérés, jóváhagyott terv: C profil).
2. **Beolvasztás:** csak a tároló beolvasztási gazdája olvaszt, a tulajdonos jóváhagyásával (R1.7): `cmsg_01Ak1oBrwhYbUNiWiRFJPMDpAwWjr4DP7opttQjVNAFEF2 (kdenlive gazda)`. Fejlesztő a `master` ágba nem olvaszt, mainnel és ütközéssel nem foglalkozik (R1.8).
3. **PR:** egy PR = egy téma; kész PR „Ready for review”; a leírásban `Munkamenet: …`, a commit végén `Claude-Session:` (R1.9); „Gazda: …” kezdetű Issue a beolvasztandó PR-ral (R1.12).
4. **Licenc:** A forrásfájlok `SPDX-License-Identifier: GPL-3.0-only OR LicenseRef-KDE-Accepted-GPL` (`LICENSES/`, `REUSE.toml`); egyes fájlok BSD-2/3-Clause. A GPL-3.0-only kód a CFA4 GPL-3.0-or-later kódjába átvéve a keveréket GPL-3.0-only-ra korlátozhatja: átvétel előtt külön licenc-vizsgálat (R8.3). Kódot **innen az editorba** csak R3.1 szerint lehet átvenni (fájlfejléc marad, sor az átvett-kód nyilvántartásba ugyanabban a commitban), GPL-2.0-only, AGPL, licenc nélküli vagy zárt kód soha (R3.2). Átvétel előtt a fájl licencfejlécét ellenőrizd.
5. **Nyelv:** A tároló C++/QML (R5.4 hatálya alatt); az editor GUI-ja PySide6 (R5.7), a kdenlive QML-je átvéve sem kerülhet közvetlenül a GUI-ba. Átvett kódot alapból Rustra portolunk, eredeti nyelven csak szerkesztőfolyamaton kívül, Rust-interfész mögött maradhat; az okot tervbe vagy ADR-be kell írni (R5.4).
6. **Platform:** új macOS/Windows/egyéb platformú munkafolyamat vagy csomagolás nem kerül be (R5.1); a meglévő upstream munkafolyamatok változatlanok maradnak, amíg külön terv nem dönt róluk.
7. **Márkanév:** az upstream neve **itt** természetes; az R3.5 (tiltott márkanevek) az editorra és az AI_modulesre vonatkozik, nem erre a forkra. A fork neve, jelei és szövegei **nem** kerülhetnek vissza az editorba.
8. **Tervek:** terv, jelentés, felmérés nem ebben a tárolóban, hanem a CFA4-Plans-ben készül, jóváhagyásra md fájlban, PR nélkül (R1.14, R1.14a).
9. **Upstream-szinkron:** a `master` követi az upstreamet; CFA4-változtatás külön ágon és PR-ban, az upstream-szinkron nem keveredik vele.

## Ellenőrizendő (NEM ELLENŐRZÖTT a fájl írásakor)
- A KDE-féle CI a GitLab-on fut (`.gitlab-ci.yml`): a GitHub-oldalon ellenőrzés nincs. Hogy a GPL-2.0-only fájl nincs-e a fában: nem vizsgáltam végig.
- A `master` ág védelme (ruleset): a REST-lekérdezés 404-et adott; István állítja be, ha kell.
