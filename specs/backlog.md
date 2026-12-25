# 🛠️ Backlog: Bugs, Verbesserungen & Ideen

Dieses Dokument sammelt bekannte Fehler, technische Verbesserungen und neue Wünsche für den Matteänglisch-Dolmetscher.  
Status-Legende: `[ ]` Offen · `[~]` In Arbeit · `[x]` Erledigt

---

## 🔴 Bugs (Fehler im aktuellen Stand)

- [ ] **Offline-Modus lädt `offline.html` statt der gecachten App** *(hoch)*
  - **Wo:** `src/sw.js` (Fetch-Handler für Navigation)
  - **Problem:** Wenn keine Internetverbindung besteht, liefert der Service Worker direkt `offline.html` aus, ohne zuerst `index.html` aus dem Cache zu laden. Die App funktioniert offline daher faktisch nicht.
  - **Lösung:** Im Offline-Fallback zuerst `cache.match(req) || cache.match('./index.html')` versuchen und erst als letzte Reserve `offline.html` liefern. Zusätzlich `'./'` precachen und `if (netRes.ok)` vor `cache.put` prüfen.

- [ ] **Update-Banner erscheint nie & Seite lädt mitten beim Tippen neu** *(hoch)*
  - **Wo:** `src/sw.js` (`install`-Event) und `src/index.html` (`createUpdateBanner`)
  - **Problem:** `self.skipWaiting()` im `install`-Event aktiviert neue Versionen sofort. Das Update-Banner greift deshalb nie, und `controllerchange` lädt die Seite mitten während der Eingabe neu.
  - **Lösung:** `self.skipWaiting()` aus dem `install`-Event entfernen, sodass es erst beim Klick auf *„Jetzt neu laden“* ausgeführt wird.

- [ ] **Spitze Klammern (`<`) zerschiessen die Ausgabe (HTML-Injection / XSS)** *(hoch)*
  - **Wo:** `src/index.html` (`renderTokens`)
  - **Problem:** `t.leadPunc` wird im Gegensatz zu `t.punc` nicht mit `escHtml()` maskiert. Eingaben wie `<Hoi>` oder `2<3 Bärn` werden als HTML interpretiert.
  - **Lösung:** `const lead = escHtml(t.leadPunc || '');`.

- [ ] **Versionsanzeige crasht ohne Service Worker** *(mittel)*
  - **Wo:** `src/index.html` (`loadVersion`)
  - **Problem:** Fehlt eine Prüfung auf `if ('serviceWorker' in navigator)`. Beim lokalen Öffnen (`file://`) oder im privaten Modus entsteht ein Fehler und die Anzeige bleibt auf `...`.
  - **Lösung:** Service-Worker-Zugriff absichern und die bereits geladene Version aus `manifest.json` als direkten Fallback anzeigen.

- [ ] **Lernmodus läuft beim Tippen oder Löschen mit veralteten Wörtern weiter** *(mittel)*
  - **Wo:** `src/index.html` (`translate`, `clearInput`, `toggleLernmodus`)
  - **Problem:** Bei neuer Eingabe oder Klick auf *„✕ Löschen“* werden laufende Lernmodus-Animationen nicht gestoppt/aktualisiert. Bei leerem Eingabefeld öffnet sich ein leeres Lernpanel ohne Hinweis.
  - **Lösung:** Bei Textänderung/Löschen Timeouts stoppen und Lernpanel aktualisieren bzw. Hinweis *„Gib oben zuerst einen Text ein…“* anzeigen.

- [ ] **`Esc`-Taste schliesst die Textbibliothek nicht** *(klein)*
  - **Wo:** `src/index.html` (`keydown`-Listener)
  - **Problem:** `modalFavs` fehlt in der Liste `['modalAnleitung', 'modalRegeln']`.
  - **Lösung:** `'modalFavs'` ergänzen.

- [ ] **`handleY()` prüft bei wiederholten Teilstrings die falsche Stelle** *(klein)*
  - **Wo:** `src/index.html` (`handleY`)
  - **Problem:** `fullWord.indexOf(rest) + j` findet bei doppelten Wortteilen (z. B. `byby`) die erste statt die hintere Position.
  - **Lösung:** Startindex direkt berechnen: `(fullWord.length - rest.length) + j`.

- [ ] **Kopieren-Button meldet „Kopiert!“ auch bei Fehler** *(klein)*
  - **Wo:** `src/index.html` (`copyToClipboard`, `favCopyAll`)
  - **Problem:** `navigator.clipboard.writeText(...)` wird nicht abgewartet und Fehler werden nicht abgefangen.
  - **Lösung:** `async/await` mit `try/catch` (und Fallback-Hinweis, falls Kopieren blockiert ist).

- [ ] **Irreführender Text im Lernpanel für nicht übersetzte Wörter** *(klein)*
  - **Wo:** `src/index.html` (`showLernDetails`, `plain`-Fall)
  - **Problem:** Der Text nennt „Vokalstart ohne Konsonant“ als Grund für Nicht-Übersetzung, obwohl Vokalstart-Wörter übersetzt werden; dafür fehlt der Fall „zu viele unerlaubte Vokale“.
  - **Lösung:** Hinweis präzisieren (oder den genauen Grund am Token speichern).

---

## 🟡 Setup, Wartbarkeit & Qualität (weiterhin ohne npm)

- [x] **`.gitignore` für Windows-/OneDrive-Dateien erweitern** *(erledigt)*
- [ ] **Manuellen Start in `.github/workflows/auto-version.yml` reparieren**
  - `if: github.event_name == 'workflow_dispatch' || !contains(github.event.head_commit.message, '[skip ci]')`, damit ein manueller Lauf nicht übersprungen wird.
- [ ] **Toten und doppelten Code aufräumen**
  - `playerPauseResume()` entfernen, ungenutztes `isAllCaps` klären/entfernen, doppelte IDs in `runAnimation()` bereinigen, doppelten SW-`message`-Listener zusammenführen, ungenutztes `RUNTIME_CACHE` in `src/sw.js` entfernen.
- [ ] **Einfache Test-Seite (`tests.html` im Root, ohne npm)**
  - Eine kleine HTML-Datei ausserhalb von `src/` (wird nicht deployed), die per Doppelklick im Browser alle Matteänglisch-Regeln prüft, damit bei späteren Änderungen nichts kaputtgeht.

---

## 🟢 UX-, PWA- & Barrierefreiheits-Verbesserungen

- [ ] **Weitere Einstellungen im `localStorage` merken**
  - Neben Schriftgrösse & Favoriten auch *„2-buchstabige Wörter“*, *„Konsonanten markieren“* und *Lernmodus-Tempo* speichern.
- [ ] **Barrierefreiheit & Tastaturbedienung verbessern**
  - Checkboxen statt `display: none` als *visually hidden* stylen (mit Fokus-Rahmen für Tab-Bedienung).
  - `aria-label` für reine Icon-Buttons (`❓`, `📚`, `✕`, Player-Tasten), `role="dialog" aria-modal="true"` für Modals, `aria-live="polite"` für `#output`.
- [ ] **Mehr Platz bei langen Texten & grosser Schrift**
  - `resize: vertical` für `#input` und etwas grosszügigeres `max-height` für `#output`, besonders hilfreich auf Mobile bei grosser Schriftstufe.
- [ ] **Header-Logo verkleinern**
  - In `src/index.html` `images/icon-192.png` (17 KB) statt `images/icon-512.png` (63 KB) verwenden.
- [ ] **PWA-Manifest Icons sauber trennen**
  - In `src/manifest.json` `"any"` und `"maskable"` als getrennte Einträge statt kombiniert `"any maskable"` pflegen.
- [ ] **Akzentzeichen / Lehnwörter im Wort-Regex prüfen**
  - Klären, ob Zeichen wie `é, è, à, ê, ß` (z. B. *Café*, *Crème*) als Buchstaben erkannt werden sollen.

---

## 💡 Neue Feature-Ideen (Platz für deine Wünsche)

*Hier sammeln wir neue Ideen und Wünsche, bevor wir sie umsetzen:*

- [ ] *(Hier kommt dein nächster Wunsch rein – sag mir einfach, was du dir vorstellst!)*

---

## ✅ Erledigt

- [x] `AGENTS.md` und `specs/`-Struktur (`README.md`, `app-spezifikation.md`, `backlog.md`) angelegt.
- [x] `.gitignore` um Windows-/OneDrive-Hilfsdateien (`desktop.ini`, `Thumbs.db`, `.DS_Store`, `ShedkoFolderico*.ico`) erweitert.
