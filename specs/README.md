# 📋 Specs & Gemeinsamer Arbeitsmodus

Dieser Ordner hilft dabei, die App gemeinsam mit der KI klar, nachvollziehbar und ohne Überraschungen weiterzuentwickeln.

> **Wichtig:** Alles in `specs/` bleibt im Repository und wird **nicht** auf GitHub Pages veröffentlicht (veröffentlicht wird nur `src/`). Änderungen hier lösen auch keinen automatischen Versions-Bump aus.

---

## Dateien in diesem Ordner

| Datei | Zweck |
|---|---|
| [app-spezifikation.md](app-spezifikation.md) | **Haupt-Spezifikation (IST-Zustand):** Beschreibt verständlich, was die App heute kann, wie die Sprachregeln funktionieren und welche technischen Grenzen gelten. |
| [backlog.md](backlog.md) | **Bugs, Verbesserungen & Ideen:** Liste aller bekannten Fehler, Optimierungen und neuer Wünsche — mit Status und Priorität. |
| *(optional)* `feature-<name>.md` | **Kurze Wunsch-Spec:** Bei einer grösseren neuen Funktion schreiben wir zuerst kurz auf, wie sie sich verhalten soll, bevor Code geändert wird. |

---

## So arbeiten wir zusammen (für Mensch & KI)

1. **Wunsch oder Problem besprechen**
   Du beschreibst in eigenen Worten, was dich stört oder was die App neu können soll.
2. **Kurz festhalten (erst schreiben, dann bauen)**
   Die KI ergänzt den Punkt in `backlog.md` (oder bei grösseren Ideen in einer kurzen `feature-<name>.md`) und fasst in 3–5 Sätzen zusammen, wie es funktionieren wird.
3. **Kurzes OK geben**
   Erst wenn du sagst „Ja, genau so!“, wird am Code in `src/` gearbeitet — immer auf einem eigenen Branch (nie direkt auf `main`).
4. **Gemeinsam ausprobieren**
   Du testest die Änderung lokal im Browser. Wenn etwas noch nicht ganz passt, feilen wir nach.
5. **Dokumente aktuell halten & veröffentlichen**
   - Erledigte Punkte wandern in `backlog.md` nach **✅ Erledigt**.
   - Neue oder geänderte Funktionen werden in `app-spezifikation.md` nachgeführt.
   - Danach geht der Branch als Pull Request auf GitHub → Auto-Versionierung und Veröffentlichung laufen automatisch.

---

## Regeln für KI-Assistenten

- Lies zu Beginn einer Aufgabe immer `specs/app-spezifikation.md` und `specs/backlog.md`, bevor du Code änderst.
- Halte das Projektsetup maximal simpel: **kein `npm`, kein Bundler, keine externen Frameworks**.
- Verändere bestehende Matteänglisch-Übersetzungsregeln nur, wenn es ausdrücklich gewünscht und in der Spec festgehalten ist.
- Aktualisiere nach abgeschlossenen Änderungen in `src/` sowohl `specs/app-spezifikation.md` (falls sich Verhalten geändert hat) als auch `specs/backlog.md`.
