# 🛠️ Backlog: Bugs, Verbesserungen & Ideen

Dieses Dokument sammelt bekannte Fehler, technische Verbesserungen und neue Wünsche für den Matteänglisch-Dolmetscher.  
Status-Legende: `[ ]` Offen · `[~]` In Arbeit · `[x]` Erledigt

---

## 🔴 Bugs (Fehler im aktuellen Stand)

*(Aktuell keine offenen Bugs bekannt.)*

---

## 🟡 Setup, Wartbarkeit & Qualität (weiterhin ohne npm)

- [x] **`.gitignore` für Windows-/OneDrive-Dateien erweitern** *(erledigt)*
- [ ] **GitHub-Actions-Warnung beheben (`actions/checkout@v4`)**
  - `actions/checkout@v4` in `.github/workflows/auto-version.yml` und `.github/workflows/deployment.yml` bei Gelegenheit auf eine aktuelle Version aktualisieren, um die Node.js-20-Deprecation-Warnung zu entfernen.
- [ ] **Manuellen Start in `.github/workflows/auto-version.yml` reparieren**
  - `if: github.event_name == 'workflow_dispatch' || !contains(github.event.head_commit.message, '[skip ci]')`, damit ein manueller Lauf nicht übersprungen wird.
- [ ] **Toten und doppelten Code aufräumen**
  - `playerPauseResume()` entfernen, doppelte IDs in `runAnimation()` bereinigen, doppelten SW-`message`-Listener zusammenführen, ungenutztes `RUNTIME_CACHE` in `src/sw.js` entfernen.
- [ ] **Einfache Test-Seite (`tests.html` im Root, ohne npm)**
  - Eine kleine HTML-Datei ausserhalb von `src/` (wird nicht deployed), die per Doppelklick im Browser alle Matteänglisch-Regeln prüft, damit bei späteren Änderungen nichts kaputtgeht.

---

## 🟢 UX-, PWA- & Barrierefreiheits-Verbesserungen

- [ ] **Weitere Einstellungen im `localStorage` merken**
  - Neben Schriftgrösse & Favoriten auch *„2-buchstabige Wörter“*, *„Konsonanten markieren“* und *Lernmodus-Tempo* speichern.
- [ ] **Barrierefreiheit & Tastaturbedienung verbessern**
  - Checkboxen statt `display: none` als *visually hidden* stylen (mit Fokus-Rahmen für Tab-Bedienung).
  - `aria-label` für reine Icon-Buttons (`❓`, `📚`, `✕`, Player-Tasten), `role="dialog" aria-modal="true"` für Modals, `aria-live="polite"` für `#output`.
- [ ] **Mehr Platz bei langen Texten & grosser Schrift (optional)**
  - Bei sehr grosser Schriftstufe (v. a. auf Mobile) sind `8rem` recht knapp. Falls gewünscht, Höhe für beide Felder **gleichmässig** anpassen (Design-Vorgabe: `#input` und `#output` bleiben gleich hoch).
- [ ] **Header-Logo verkleinern**
  - In `src/index.html` `images/icon-192.png` (17 KB) statt `images/icon-512.png` (63 KB) verwenden.
- [ ] **PWA-Manifest Icons sauber trennen**
  - In `src/manifest.json` `"any"` und `"maskable"` als getrennte Einträge statt kombiniert `"any maskable"` pflegen.
- [ ] **Akzentzeichen / Lehnwörter im Wort-Regex prüfen**
  - Klären, ob Zeichen wie `é, è, à, ê, ß` (z. B. *Café*, *Crème*) als Buchstaben erkannt werden sollen.

---

## 💡 Neue Feature-Ideen (Platz für deine Wünsche)

*Hier sammeln wir neue Ideen und Wünsche, bevor wir sie umsetzen:*

- [ ] *(Platz für deinen nächsten Wunsch – sag mir einfach, was du dir vorstellst!)*

---

## ✅ Erledigt

- [x] **Teilen-Funktion (Signet neben „Kontakt“) & Mobile-Layout fürs iPhone 12 mini (`375 px`):**
  - Kompaktes Teilen-Signet rechts neben *„Kontakt“* (nutzt natives Teilen-Menü auf Smartphones mit Begleittext *„Entdecke den Matteänglisch-Dolmätscher – der Übersetzer für die Berner Geheimsprache“*; kopiert auf Desktop-Browsern den Link mit kurzem Toast-Hinweis).
  - Club-Banner (`🐻 MATTEÄNGLISCH-CLUB BÄRN`) und Fusszeilen-Knöpfe (`Version`, `Web`, `Mail`, `Kontakt`, Teilen-Signet) bleiben auf schmalen Smartphones (`375 px`) jeweils sauber einzeilig ohne Umbruch.
- [x] **Alle 10 Bugs aus dem Backlog behoben:**
  - Offline-Modus liefert gecachte `index.html` vor `offline.html` (`src/sw.js`).
  - Update-Banner funktioniert dank entferntem `skipWaiting()` im `install`-Event (`src/sw.js`).
  - Spitze Klammern (`<`) in `leadPunc` sauber mit `escHtml()` maskiert (`src/index.html`).
  - `loadVersion()` gegen fehlenden Service Worker abgesichert + Fallback aus `manifest.json` (`src/index.html`).
  - Lernmodus stoppt/aktualisiert sich beim Tippen & Löschen und zeigt Hinweis bei leerem Feld (`src/index.html`).
  - `Esc`-Taste schliesst auch die Textbibliothek (`modalFavs`).
  - `handleY()` berechnet die Position exakt über `(fullWord.length - rest.length) + j`.
  - Kopieren-Buttons prüfen Erfolg mit `async/await` + Fehlerhinweis.
  - Lernmodus-Hinweis für nicht übersetzte Wörter präzisiert.
  - Typografische Apostrophe (`’`, `‘`, `ʼ`) werden vor dem Übersetzen ebenfalls entfernt.
- [x] **Gross- und Kleinschreibung ans Ursprungswort anpassen:** Vollständig grossgeschriebene Wörter (inkl. Konsonanten nach Apostroph, Schluss-`E`, ersetzte Vokale, Doppelvokale `AA→IE`, Vorsilben `A-MACHE→IE-ICHE'ME`, Rückumstellung und Lernmodus) werden jetzt korrekt in Grossbuchstaben ausgegeben.
- [x] `AGENTS.md` und `specs/`-Struktur (`README.md`, `app-spezifikation.md`, `backlog.md`) angelegt.
- [x] `.gitignore` um Windows-/OneDrive-Hilfsdateien (`desktop.ini`, `Thumbs.db`, `.DS_Store`, `ShedkoFolderico*.ico`) erweitert.
