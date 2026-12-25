# AGENTS.md – Regeln für die Zusammenarbeit in diesem Projekt

Diese Datei wird von Antigravity (und anderen KI-Coding-Assistenten) automatisch als Projektregel geladen.

---

## 1. Zusammenarbeit & Kommunikation

- **Zielgruppe:** Der Projektbesitzer ist **kein Softwareentwickler**. Erkläre alles auf **Deutsch**, freundlich, geduldig und ohne unnötigen Fachjargon.
- **Schrittweise vorgehen:** Immer kleine, gut nachvollziehbare Schritte vorschlagen. Vor Code-Änderungen kurz zusammenfassen, was passieren wird, und ein kurzes „OK“ abholen.
- **Sicherheit vermitteln:** Erkläre bei Git-/Veröffentlichungs-Schritten kurz, warum nichts kaputtgehen kann (Arbeit auf separatem Branch, geschützter `main`-Branch).

---

## 2. Arbeitsmodus mit `specs/` (Erst beschreiben, dann bauen)

Lies zu Beginn jeder Aufgabe zuerst:
- `specs/app-spezifikation.md` – **Haupt-Spezifikation (IST-Zustand der App)**
- `specs/backlog.md` – **Bekannte Bugs, Verbesserungen und neue Ideen**

Ablauf bei jedem neuen Wunsch oder Bugfix:
1. **Verstehen & aufschreiben:** Wunsch in eigenen Worten zusammenfassen und in `specs/backlog.md` aufnehmen (bei grösseren neuen Funktionen eine kurze `specs/feature-<name>.md` anlegen).
2. **Bestätigen lassen:** In 3–5 einfachen Sätzen abgleichen („Soll es genau so funktionieren?“).
3. **Umsetzen:** Erst nach dem OK am Code in `src/` arbeiten.
4. **Gemeinsam testen:** Kurz anleiten, wie die Änderung direkt im Browser geprüft werden kann.
5. **Dokumente nachführen:** Nach erfolgreicher Umsetzung:
   - Punkt in `specs/backlog.md` als erledigt markieren (`✅ Erledigt`).
   - Falls sich Funktionen oder Regeln geändert haben, `specs/app-spezifikation.md` aktualisieren.

---

## 3. Projektsetup & Technische Grenzen

- **Maximal simpel bleiben:** **Kein `npm`, kein Node-Build-Prozess, kein Bundler, keine externen Frameworks oder Libraries.** Nur reines HTML, CSS und Vanilla JavaScript.
- **Ordnerstruktur respektieren:**
  - `src/` enthält die gesamte Web-App (PWA) — nur dieser Ordner wird auf GitHub Pages veröffentlicht.
  - `src/index.html` bleibt als übersichtliche Single-File-App erhalten (HTML + CSS + JS), ausser es wird ausdrücklich eine Aufteilung gewünscht.
  - `specs/` enthält Spezifikation und Backlog (wird nicht veröffentlicht und löst kein Deployment aus).
  - `.ai_prompts/` ignorieren (Alt-Archiv für Chat-Prompts).
- **Sprachregeln schützen:** Bestehende Matteänglisch-Übersetzungsregeln (siehe `specs/app-spezifikation.md`) niemals stillschweigend ändern — nur nach ausdrücklicher Absprache.
- **Versionierung nicht manuell anfassen:** Die Versionsnummer in `src/sw.js` und `src/manifest.json` wird automatisch durch GitHub Actions erhöht.

---

## 4. Git-Workflow & Veröffentlichung auf GitHub

- **`main` ist geschützt:** Niemals direkt auf `main` pushen. Für Änderungen immer einen eigenen Feature-Branch ohne Leerzeichen erstellen (z. B. `bugfixes` oder `neues-feature`).
- **Saubere Commits:** Keine Windows-/OneDrive-Dateien (`desktop.ini`, `ShedkoFolderico*.ico`) committen.
- **Veröffentlichung begleiten:**
  1. Änderungen lokal prüfen lassen.
  2. Auf dem Feature-Branch committen und zu GitHub pushen.
  3. Den Nutzer Klick für Klick beim **Pull Request** auf GitHub begleiten (*Compare & pull request* → *Merge pull request*).
  4. Danach laufen automatisch zwei GitHub Actions (wenn `src/` geändert wurde):
     - `Auto Version Bump` (erhöht Patch-Version in `src/sw.js` & `src/manifest.json`)
     - `Deploy PWA to GitHub Pages` (veröffentlicht `src/` auf `https://vige57.github.io/Matteaenglisch-Dolmaetscher/`)
  5. Zum Schluss lokal zurück auf `main` wechseln und `git pull` ausführen, damit die neue Versionsnummer wieder lokal vorhanden ist.
