# 📖 Haupt-Spezifikation: Matteänglisch-Dolmetscher (IST-Zustand)

**Stand:** Version `1.7.17`  
**Live-App:** https://vige57.github.io/Matteaenglisch-Dolmaetscher/  
**Zweck:** Interaktiver Übersetzer und Lernhelfer für Matteänglisch (Berner Geheimsprache), nutzbar im Browser und installierbar als App (PWA) auf Smartphone & Desktop.

---

## 1. Projektprinzipien & Technik (Rahmenbedingungen)

- **Maximal einfaches Setup:** Reines HTML, CSS und JavaScript — **kein `npm`, kein Build-Prozess, keine externen Bibliotheken**.
- **App-Dateien liegen ausschliesslich in `src/`:**
  - `src/index.html` – Gesamte App (HTML, CSS und JavaScript in einer Datei).
  - `src/sw.js` – Service Worker (Caching, Offline-Verhalten, Versionsauskunft).
  - `src/manifest.json` – PWA-Metadaten (App-Name, Farben, Icons, Version).
  - `src/offline.html` – Fallback-Seite bei fehlender Verbindung.
  - `src/images/` – Favicon und PWA-Icons (`icon-192.png`, `icon-512.png`).
- **Automatisierung über GitHub Actions:**
  - Änderungen an `src/` auf dem `main`-Branch lösen automatisch einen Patch-Version-Bump (`auto-version.yml`) in `src/sw.js` und `src/manifest.json` aus.
  - Danach veröffentlicht `deployment.yml` den Ordner `src/` auf GitHub Pages.
- **Datenschutz / Speicherung:** Alles läuft komplett lokal im Browser; es werden keine Texte an Server gesendet. Einstellungen und Favoriten liegen im `localStorage` des Browsers.

---

## 2. Übersetzungsregeln (Kernlogik)

### 2.1 Zerlegung von Text
- Der Eingabetext wird an Leerzeichen (` `), Bindestrichen (`-`) und Zeilenumbrüchen (`\n`) in einzelne Teile zerlegt.
- Bindestriche trennen Vorsilben und zusammengesetzte Wörter, sodass jeder Wortteil einzeln übersetzt wird (z. B. `Bäre-grabe → Ire'be-Ibe'gre`, `ver-choufe → ir've-iufe'che`).
- Führende und nachfolgende Sonder-/Satzzeichen ausserhalb von `a-zA-ZäöüÄÖÜ` werden vom Wort getrennt und nach der Übersetzung wieder angefügt. Apostrophe (`'`) im Eingabewort werden vor der Übersetzung entfernt.

### 2.2 Standard-Übersetzung (Bärndütsch → Matteänglisch)
Vokale sind: `a, e, i, o, u, ä, ö, ü, y` (Gross- und Kleinschreibung).

1. **Anfangskonsonanten (`a`)** bis zum ersten Vokal abtrennen.
2. **Ersten Vokal (`b`)** abtrennen. Folgt direkt derselbe Vokal (z. B. `aa`, `ee`) oder ein `h` (Dehnung, z. B. `eh`, `oh`), gehört dieser mit zu `b`.
3. **Wortrest (`c`)** ist alles nach `b`.
4. **Zusammensetzen:**
   - Vorne steht `I` (wenn das Ursprungswort gross beginnt) bzw. `i` (wenn klein), gefolgt vom Wortrest `c`.
   - Danach folgt ein Apostroph `'`, dann die Anfangskonsonanten `a` in Kleinbuchstaben und ein Schluss-`e`.
   - Schema: `[I/i][Rest]'[Konsonanten]e`

### 2.3 Sonderfälle & Warnungen
- **Einzelner Vokal vor Bindestrich** (z. B. `a-fange`): Wird zu `Ie` bzw. `ie`.
- **Wörter mit 1 Buchstaben oder ohne Vokal:** Werden unverändert übernommen.
- **2-buchstabige Wörter:**
  - Ist die Option *„2-buchstabige Wörter nicht übersetzen“* aktiv (und folgt kein `-`), bleiben sie unverändert.
  - Besteht das Wort aus zwei gleichen Vokalen (z. B. `Aa`, `ee`), wird es zu `Ie` / `ie`.
- **Vokalstart (kein Konsonant am Anfang):** Vokal durch `I / i` ersetzen und `'e` anhängen (z. B. `öppis → ippis'e`).
- **`y`-Regel im Wortrest:** Steht ein `y` zwischen zwei Vokalen, wird es zu `j` (`J`), sonst zu `i` (`I`).
- **Unerlaubte Vokale im Wortrest (`a, o, ä, ö, ü`):**
  - **Genau 1 unerlaubter Vokal:** Wird durch `e` ersetzt, und unterhalb der Ausgabe erscheint eine Warnung.
  - **Mehr als 1 unerlaubter Vokal:** Das Wort wird **nicht** übersetzt, und eine Warnung weist darauf hin, das Wort mit `-` zu trennen (z. B. `Salat → Sa-lat`).

### 2.4 Beispiele (Referenz)
| Eingabe (Bärndütsch) | Ausgabe (Matteänglisch) | Hinweis |
|---|---|---|
| `Mättu` | `Ittu'me` | Standardfall |
| `Bäre-grabe` | `Ire'be-Ibe'gre` | Mit Bindestrich getrennt |
| `ver-choufe` | `ir've-iufe'che` | Vorsilbe getrennt |
| `öppis` | `ippis'e` | Vokalstart |
| `Tschou` | `Iu'tsche` | Mehrere Anfangskonsonanten |
| `Salat` | `Salat` *(+ Warnung)* | 2 unerlaubte Vokale (`a` im Rest) → trennen: `Sa-lat → Ise-it'le` |

### 2.5 Rückumstellung (Matteänglisch → Hilfsansicht)
Über **⇄ Rückumstellung** werden die zuvor übersetzten Wörter wieder umgestellt:
- Die nach hinten verschobenen Konsonanten wandern wieder nach vorne (mit ursprünglicher Gross-/Kleinschreibung), das `i` bzw. `I` wird rot hervorgehoben (`Ittu'me → Mittu`), sodass man nur noch den passenden Vokal erraten muss.
- Bei Vokalstart wird das führende `I / i` rot markiert.

---

## 3. Funktionsbereiche der Benutzeroberfläche

1. **Kopfzeile:** App-Logo und Titel *„Matteänglisch-Dolmätscher“*.
2. **Eingabebereich (Bärndütsch):**
   - Textfeld (`#input`) mit Live-Übersetzung bei jedem Tastendruck.
   - Aktionen: **★ Speichern** (in Textbibliothek), **📚** (Textbibliothek öffnen), **✕ Löschen** (Eingabe & Ausgabe leeren).
3. **Ausgabebereich (Matteänglisch / Rückumstellung):**
   - Ausgabefeld (`#output`) mit Anzeige der Übersetzung.
   - Warnungsbereich (`#warnings`) für Hinweise zu ersetzten Vokalen oder fehlenden Bindestrichen.
   - Umschalter **Lernmodus** und **⇄ Rückumstellung**.
4. **Lernmodus (aufklappbares Panel `#lernpanel`):**
   - Macht jedes Wort in der Ausgabe anklickbar und hebt das ausgewählte Wort hervor.
   - Zerlegt das Wort visuell in **Kons.**, **1. Vokal** und **Rest** und animiert Schritt 1 & Schritt 2 bis zum Resultat.
   - Zeigt bei Bedarf Sonderhinweise (Vokalstart) und **Aussprache-Hinweise**:
     - Vokalstart → `'(h)e` (gehauchtes `h`)
     - Rest beginnt mit `u` → `I(e)u...`
     - Rest beginnt mit `i` → `I(e)...`
   - Steuerung: Zurück (`◀`), Start (`▶`), Weiter (`▶`), Stop (`■`) sowie Geschwindigkeitsregler (`0.4×` bis `3.0×`).
5. **Optionen & Werkzeuge:**
   - Checkbox **2-buchstabige Wörter nicht übersetzen** (`#skipShort`).
   - Checkbox **Konsonanten markieren** (`#markConsonants` – färbt die verschobenen Konsonanten rot).
   - Buttons: **❓** (Anleitung), **📖 Regeln** (Regel-Übersicht), **📋 Kopieren** (Ausgabe in Zwischenablage).
   - **Schriftgrösse:** 5 Stufen (`A` bis `A`), gespeichert im Browser.
6. **Textbibliothek / Favoriten (`#modalFavs`):**
   - Speichert jede nicht-leere Zeile aus dem Eingabefeld als einzelnen Favoriten (Duplikate werden vermieden).
   - Gespeicherte Texte lassen sich an der letzten Cursor-Position ins Eingabefeld einfügen, einzeln löschen, gesammelt kopieren oder zeilenweise importieren.
7. **Fusszeile:** Link zum Matteänglisch-Club Bärn, aktuelle App-Version (`#app-version`), Links zu Web, Mail und Kontakt.

---

## 4. Gespeicherte Daten im Browser (`localStorage`)

| Schlüssel | Inhalt |
|---|---|
| `matteFS` | Gewählte Schriftgrösse (Index `0` bis `4`, Standard `2`) |
| `matte_favs` | JSON-Liste der Favoriten (`[{ title, text }, ...]`) |
