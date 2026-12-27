# 📖 Haupt-Spezifikation: Matteänglisch-Dolmetscher (IST-Zustand)

**Stand:** Version `1.7.18`  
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
- **Token-basierte Architektur:** Der Übersetzer zerlegt den Text in eine Liste von Tokens (`{ type, leadPunc, prefix, mid, cons, vowel, punc, upper, isAllCaps }`). Übersetzung, Rückumstellung und Lernmodus speisen sich alle aus derselben Datenstruktur; `renderTokens()` rendert den HTML-Output zustandslos für beide Ansichten.
- **Automatisierung über GitHub Actions:**
  - Änderungen an `src/` auf dem `main`-Branch lösen automatisch einen Patch-Version-Bump (`auto-version.yml`) in `src/sw.js` und `src/manifest.json` aus.
  - Danach veröffentlicht `deployment.yml` den Ordner `src/` auf GitHub Pages.
- **Datenschutz / Speicherung:** Alles läuft komplett lokal im Browser; es werden keine Texte an Server gesendet. Einstellungen und Favoriten liegen im `localStorage` des Browsers.

---

## 2. Übersetzungsregeln (Kernlogik)

### 2.1 Zerlegung von Text (Worttrenner vs. Wortteil-Trenner)
- Der Eingabetext wird an Leerzeichen (` `), Bindestrichen (`-`) und Zeilenumbrüchen (`\n`) in einzelne Teile zerlegt.
- Das Programm unterscheidet bewusst zwischen **Worttrenner (Leerzeichen)** und **Wortteil-Trenner (Bindestrich)**:
  - Bindestriche trennen Vorsilben und zusammengesetzte Wörter, sodass jeder Wortteil einzeln übersetzt wird (z. B. `Bäre-grabe → Ire'be-Ibe'gre`, `ver-choufe → ir've-iufe'che`).
  - Die Unterscheidung ist wichtig für einbuchstabige Vorsilben vor `-` (siehe 2.3), für die Option „2-buchstabige Wörter nicht übersetzen“ (Wortteile vor `-` werden trotzdem übersetzt) und für die Rückumstellung.
- Führende und nachfolgende Sonder-/Satzzeichen ausserhalb von `a-zA-ZäöüÄÖÜ` werden vom Wort getrennt und nach der Übersetzung wieder angefügt.
- **Apostrophe (`'`, `’`, `‘`):** Werden (inkl. typografischer Apostrophe von Smartphone/Word) vor der Übersetzung aus den Originalwörtern entfernt, **bleiben im Eingabefeld aber unverändert stehen** (damit z. B. `geht's` / `geht’s` zu `its'ge` wird statt `it's'ge`).

### 2.2 Standard-Übersetzung (Bärndütsch → Matteänglisch)
Vokale (Selbstlaute) sind: `a, e, i, o, u, ä, ö, ü, y` (Gross- und Kleinschreibung).

Jedes Wort besteht aus drei Teilen:
1. **A) Anfangskonsonanten (`a`):** Alle Konsonanten vor dem ersten Vokal.
2. **B) Erster Vokal (`b`):** Der erste Selbstlaut **inklusive Doppelvokal oder Dehnungs-`h`**.
   - **Wichtig:** Ein Doppelvokal dient der Dehnung und besteht immer aus **zwei gleichen Vokalen** (`aa`, `ee`, `ii`, `oo`, `uu` …) oder Vokal + `h` (`ah`, `eh`, `ih`, `oh` …).
   - **Diphthonge gehören nicht dazu!** Beispiel `Tschou`: A = `Tsch`, B = `o`, C = `u` → `Iu'tsche` (das `u` bleibt im Wortrest).
3. **C) Wortrest (`c`):** Alle restlichen Buchstaben nach dem ersten Vokal (inkl. Doppelvokal/Dehnung).

**Zusammensetzen (Gross- und Kleinschreibung):**
- `A + B` werden durch `I` (wenn das Urwort gross beginnt) bzw. `i` (wenn klein) ersetzt.
- Daran hängen: Wortrest `c`, ein Apostroph `'`, die Anfangskonsonanten `a` (falls vorhanden) und das Schluss-`e` / `E`.
- **Anpassung an die Gross- und Kleinschreibung des Ursprungsworts:**
  - *Alles kleingeschrieben* (`mättu`): alles klein (`ittu'me`).
  - *Nur Anfangsbuchstabe gross* (`Mättu`): `I` vorne gross, nach dem Apostroph klein (`Ittu'me`). Grossbuchstaben im Wortrest bleiben erhalten (z. B. `BärnChind → IrnChind'be`).
  - *Ganzes Ursprungswort GROSSGESCHRIEBEN* (`MÄTTU`, `TSCHOU`, `ÖPPIS`): Das gesamte übersetzte Wort wird grossgeschrieben — also auch die verschobenen Anfangskonsonanten nach dem Apostroph, das Schluss-`E` sowie allfällige Ersatz- und Sonderfälle (`ITTU'ME`, `IU'TSCHE`, `IPPIS'E`, `PANDA → INDE'PE`, `AA → IE`, `A-MACHE → IE-ICHE'ME`).
- Schema: `[I/i][Rest]'[Konsonanten][e/E]`

### 2.3 Sonderfälle & Warnungen
- **Einzelner Selbstlaut vor Bindestrich (Vorsilbe):** Folgt auf einen einzelnen Vokal ein `-`, wird er mit `ie` bzw. `Ie` (oder `IE`, wenn der gesamte Ausdruck grossgeschrieben ist, z. B. `A-MACHE → IE-ICHE'ME`) übersetzt, weil es sich um eine Vorsilbe handelt (z. B. `y-schlafe → ie-ife'schle`, `a-mache → ie-iche'me`, `i-luege`; gilt einheitlich für alle Vokale).
- **Wörter mit nur 1 Buchstaben** (ohne nachfolgenden `-`): Werden unverändert übernommen.
- **Wörter ohne Vokal** (z. B. `km`, `ds`, `d`, `z`): Werden nicht übersetzt und unverändert übernommen.
- **2-buchstabige Wörter:**
  - Ist die Option *„2-buchstabige Wörter nicht übersetzen“* aktiv (und folgt kein `-`), bleiben sie unverändert.
  - Besteht das Wort aus zwei gleichen Vokalen (z. B. `aa`, `Aa`, `AA`), wird es zu `ie` / `Ie` / `IE`.
- **Vokalstart (kein Konsonant am Anfang):** Vokal durch `I / i` ersetzen und `'e` anhängen (z. B. `öppis → ippis'e`).
- **`y`-Regel im Wortrest:**
  - Steht ein `y` im ganzen Wort **zwischen zwei Vokalen**, wird es zu `j` (`J`), z. B. `Meyer → Ijer'me`.
  - Steht ein `y` im Wortrest **nicht** zwischen zwei Vokalen, wird es zu `i` (`I`), z. B. `Lisy → Isi'le`.
- **Unerlaubte Vokale im Wortrest (`a, o, ä, ö, ü`):**
  - **Genau 1 unerlaubter Vokal:** Wird ausnahmsweise durch `e` ersetzt, und unterhalb der Ausgabe erscheint eine Warnung (`"Wort": Vokal "X" durch "e" ersetzt.`), z. B. `Panda → Inde'pe`.
  - **Mehr als 1 unerlaubter Vokal:** Das Wort wird **nicht** übersetzt, und eine Warnung weist darauf hin, das Wort mit `-` zu trennen (`"Wort": Zu viele unerlaubte Selbstlaute: Wort mit "-" trennen.`), z. B. `Salat → Sa-lat → Ise-it'le`.

### 2.4 Beispiele (Referenz)
| Eingabe (Bärndütsch) | Ausgabe (Matteänglisch) | Regel / Hinweis |
|---|---|---|
| `Mättu` / `MÄTTU` | `Ittu'me` / `ITTU'ME` | Standardfall & Grossschreibung (ALL CAPS) |
| `Tschou` / `TSCHOU` | `Iu'tsche` / `IU'TSCHE` | Diphthong `ou` ≠ Doppelvokal (`o` = 1. Vokal, `u` = Rest) |
| `Bäre-grabe` / `BÄRE-GRABE` | `Ire'be-ibe'gre` / `IRE'BE-IBE'GRE` | Zusammengesetztes Wort mit Bindestrich |
| `ver-choufe` | `ir've-iufe'che` | Vorsilbe mit Bindestrich |
| `y-schlafe` / `A-MACHE` | `ie-ife'schle` / `IE-ICHE'ME` | Einzelner Selbstlaut vor `-` (Vorsilbe → `ie` / `IE`) |
| `öppis` / `ÖPPIS` | `ippis'e` / `IPPIS'E` | Vokalstart (kein Konsonant am Anfang) |
| `geht's` | `its'ge` | Apostroph entfernt (bleibt im Eingabefeld) + Dehnungs-`eh` |
| `Meyer` | `Ijer'me` | `y` zwischen zwei Vokalen → `j` |
| `Lisy` | `Isi'le` | `y` im Wortrest (nicht zwischen zwei Vokalen) → `i` |
| `Panda` / `PANDA` | `Inde'pe` / `INDE'PE` *(+ Warnung)* | 1 unerlaubter Vokal (`a`/`A`) im Rest durch `e`/`E` ersetzt |
| `Salat` | `Salat` *(+ Warnung)* | >1 unerlaubter Vokal → mit `-` trennen (`Sa-lat → Ise-it'le`) |
| `km`, `ds`, `d`, `z` | `km`, `ds`, `d`, `z` | Kein Vokal / nur 1 Buchstabe → unverändert |

### 2.5 Rückumstellung (Matteänglisch → Hilfsansicht)
Über **⇄ Rückumstellung** werden die zuvor übersetzten Wörter wieder umgestellt:
- Die nach hinten verschobenen Konsonanten wandern wieder nach vorne (mit ursprünglicher Gross-/Kleinschreibung), sodass man nur noch das `i` / `I` durch den passenden Vokal ersetzen muss (`Ittu'me → Mittu`, `ITTU'ME → MITTU`).
- **Farbmarkierung:** In der Rückumstellung wird **ausschliesslich das erste `i` bzw. `I` im Wort rot markiert** — die Konsonanten werden dort **nicht** mehr rot eingefärbt (auch wenn *„Konsonanten markieren“* aktiv ist).
- Bei Vokalstart wird das führende `I` / `i` rot markiert.

---

## 3. Benutzeroberfläche & Design-Vorgaben

- **Erscheinungsbild:** Bewusst **helle, gut lesbare Oberfläche** (Creme-Hintergrund, weisse Karte, Berner Rot & Blau).
- **Ein- und Ausgabefeld:** `#input` und `#output` sind bewusst **gleich hoch (`8rem`)**.
- **Responsive Breakpoints:** Drei Stufen — Smartphone (`≤ 520 px`), Tablet (`521–1024 px`) und Desktop (`> 1024 px`). Auf Smartphones (inkl. schmaler Geräte wie iPhone 12 mini mit `375 px`) bleiben sowohl der Club-Banner (`🐻 MATTEÄNGLISCH-CLUB BÄRN`) als auch die Fusszeilen-Knöpfe (`Version`, `Web`, `Mail`, `Kontakt`, Teilen-Signet) jeweils sauber einzeilig ohne Umbruch.

### Funktionsbereiche
1. **Kopfzeile:** App-Logo und Titel *„Matteänglisch-Dolmätscher“*.
2. **Eingabebereich (Bärndütsch):**
   - Textfeld (`#input`) mit Live-Übersetzung bei jedem Tastendruck.
   - Aktionen: **★ Speichern** (in Textbibliothek), **📚** (Textbibliothek öffnen), **✕ Löschen** (Eingabe & Ausgabe leeren).
3. **Ausgabebereich (Matteänglisch / Rückumstellung):**
   - Ausgabefeld (`#output`) mit Anzeige der Übersetzung.
   - Warnungsbereich (`#warnings`) direkt unter dem Ausgabefeld.
   - Umschalter **Lernmodus** und **⇄ Rückumstellung**.
4. **Lernmodus (aufklappbares Panel `#lernpanel`):**
   - Macht jedes Wort in der Ausgabe anklickbar und hebt das ausgewählte Wort hervor.
   - Zerlegt das Wort in einem animierten Grid (**Kons.**, **1. Vokal**, **Rest**) mit Pfeilen (`↳ ↓ ↓ ↴`) bis zum Resultat.
   - **Ablauf & Steuerung:** Sequenzielle Wiedergabe im **Loop** über alle Wörter mit Player-Tasten (`◀` Zurück, `▶` Start, `▶` Weiter, `■` Stop) und Geschwindigkeitsregler (`0.4×` bis `3.0×`). Pause zwischen Wörtern: **2,5 Sek.** (**+2 Sek.** bei Sondermeldung wie Vokalstart, **+1 Sek.** bei Aussprache-Hinweis). **Stop bleibt beim aktuellen Wort stehen.**
   - **Aussprache-Hinweise:**
     - Vokalstart → `'(h)e` (gehauchtes `h`)
     - Rest beginnt mit `u` → `I(e)u...`
     - Rest beginnt mit `i` → `I(e)...`
5. **Optionen & Werkzeuge:**
   - Checkbox **2-buchstabige Wörter nicht übersetzen** (`#skipShort`).
   - Checkbox **Konsonanten markieren** (`#markConsonants` – färbt verschobene Konsonanten im Matteänglisch-Text rot).
   - Buttons: **❓** (Anleitung), **📖 Regeln** (Regel-Übersicht), **📋 Kopieren** (Ausgabe in Zwischenablage).
   - **Schriftgrösse:** 5 Stufen (`A` bis `A`), gespeichert im Browser.
6. **Textbibliothek / Favoriten (`#modalFavs`):**
   - Speichert jede nicht-leere Zeile aus dem Eingabefeld als einzelnen Favoriten (Duplikate werden vermieden).
   - Gespeicherte Texte lassen sich an der letzten Cursor-Position ins Eingabefeld einfügen, einzeln löschen, gesammelt kopieren oder zeilenweise importieren.
7. **Fusszeile:** Banner/Link zum Matteänglisch-Club Bärn neben der aktuellen App-Version (`#app-version`), den Kontaktlinks (Web, Mail, Kontakt) und einem kompakten **Teilen-Signet** (öffnet auf Smartphones das native Teilen-Menü mit dem App-Link und Begleittext *„Entdecke den Matteänglisch-Dolmätscher – der Übersetzer für die Berner Geheimsprache“*; auf Desktop-Browsern ohne Teilen-Menü wird der Link in die Zwischenablage kopiert mit kurzem Toast-Hinweis).

---

## 4. Gespeicherte Daten im Browser (`localStorage`)

| Schlüssel | Inhalt |
|---|---|
| `matteFS` | Gewählte Schriftgrösse (Index `0` bis `4`, Standard `2`) |
| `matte_favs` | JSON-Liste der Favoriten (`[{ title, text }, ...]`) |
