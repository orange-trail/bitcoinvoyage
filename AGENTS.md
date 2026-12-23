# Bitcoin Voyage – Leitfaden für Entwickler und KI-Assistenten

Diese Datei erklärt in 5 Minuten, wie die Website aufgebaut ist, welche Regeln gelten
und wie man Änderungen sicher macht. Sie richtet sich an Menschen **und** KI-Assistenten.

## 1. Worum geht es?

**Bitcoin Voyage** (bitcoinvoyage.de) ist eine kostenlose, spielerische Lernwelt für
Bitcoin-Einsteiger, auf Deutsch und Englisch. Nutzer folgen einem **Lernpfad** aus
6 Welten mit je 5–9 Levels (plus Profi-Vertiefungen), lösen Quiz, besiegen Bosse und
steigen im Rang auf (Perlen-Reihe: Sandkorn → Perle der Tiefsee).
Maskottchen ist **Sepi**, ein türkises Seepferdchen (im Code heißen seine Bilder aus
historischen Gründen noch `pk_plankton*`, Kommentare sprechen teils noch von „Planki“).

Kernidee: Einsteiger sollen nicht von Fachbegriffen erschlagen werden, sondern Schritt
für Schritt verstehen und dranbleiben.

## 2. Technik in einem Satz

Reine **statische Website** (HTML, CSS, Vanilla-JS), ohne Build-Schritt, ohne Framework, ohne Cookies.
Fortschritt liegt nur im `localStorage`. Der Code liegt bei **GitHub** (`orange-trail/bitcoinvoyage`);
ausgeliefert wird die Seite vom **netcup-Webspace** (Plesk holt jede Änderung per Git-Webhook automatisch,
`main` → `httpdocs`). Server-Regeln (404-Seite, Sicherheits-Header, Caching) stehen in `.htaccess`.

## 3. Dateien

| Datei / Ordner | Inhalt |
| --- | --- |
| `index.html` | Startseite: Lernpfad-Karte, Rang, Tagesfrage, Wiederholen, Intro-Film, DEV-Menü |
| `<thema>/index.html` | **Ein Level pro Ordner** (z. B. `mining/`): eigener Stil, Inhalt, Quiz, englische Texte |
| `lern.js` | Gemeinsame Logik aller Seiten (Inhaltsverzeichnis am Dateianfang, Abschnitte mit `// ----------`) |
| `lern.css` | Gemeinsamer Stil (nur Systemschriften) |
| `i18n-en.js` | Englische Texte für alles, was `lern.js` erzeugt (nur geladen, wenn Englisch gewählt ist) |
| `bitlib.js` | Echte Bitcoin-Kryptografie im Browser (SHA-256, secp256k1, BIP39/32 …) für Profi-Level |
| `suche.js` | Suchindex, **automatisch erzeugt** – nicht von Hand bearbeiten |
| `sw.js` | Service Worker (Offline), **automatisch erzeugt** – Cache-Name `satsland-vNNN` |
| `e/` | Emojis als eigene SVG-Dateien (werden zur Laufzeit gegen Emoji-Zeichen getauscht) |
| `og/` | Vorschaubilder für geteilte Links (automatisch erzeugt) |
| `impressum/`, `datenschutz/`, `ueber/`, `faq/` | Rechtliches und Infos |
| `ausruestung/`, `kaufen/`, `tresor/`, `kurzweg/`, `lexikon/` | Seiten ohne Level-Quiz bzw. Sonderseiten |
| `riff/` | Unterstützer-Riff: Perlen mit Spitznamen der Unterstützer. Namen in `window.BV_RIFF` (ganz oben in lern.js), nur mit Zustimmung; ab dem ersten Eintrag automatisch verlinkt (Menü und Unterstützungs-Box) |
| `dev/` | Interne Vorschau-Dateien (nur über das DEV-Menü verlinkt; nach dem Start per `robots.txt` gesperrt) |
| `.htaccess` | Server-Regeln für netcup (Apache): 404-Seite, Sicherheits-Header, Caching, interne Dateien sperren |
| `robots.txt` / `sitemap.xml` | Seit dem Start (23.12.2026) für Suchmaschinen freigegeben, nur `/dev/` gesperrt. Neue Seite → in `sitemap.xml` eintragen. `noindex` nur noch auf 404, DEV und Weiterleitungsseiten |
| `.well-known/security.txt` | Kontakt für Sicherheitsmeldungen |

Werkzeuge (Testskripte, Generatoren für `sw.js`, `suche.js`, `og/`, der eigene Besucherzähler)
liegen in einem **separaten privaten Repository** und sind nicht Teil dieser Website.

## 4. Aufbau einer Level-Seite

Jede Level-Seite ist gleich aufgebaut:

1. `<head>`: Titel, Beschreibung, Open-Graph-Bild, seitenspezifisches `<style>`.
2. `<main class="wrap">`: Kopf (`h1` mit `<span class="btc">` für das orange Wort), dann
   `section.card`-Blöcke mit Text, interaktiven Grafiken und dem Merk-Kasten (`.learn`).
3. `const QUIZ = [...]`: Quizfragen `[Frage, [Antwort A, B, C], Index der richtigen Antwort, Erklärung]`.
   Texte stehen zweisprachig als `Lern.t("deutsch", "english")` direkt im Quiz.
4. Seitenskript für die Interaktionen.
5. `<script type="application/json" id="i18n">`: **englische Fassung** aller Texte, die im
   HTML mit `data-i="kNN"` markiert sind (Schlüssel `kNN` ↔ englischer Text, HTML erlaubt).
6. `<script src="../lern.js?v=NNN">`: hängt Lernpfad, Quiz-Logik, Sepi, Bosse usw. an.

Die Icon-Kachel über dem Titel und die Zeile „Welt X · … · Level x/y“ erzeugt `lern.js`
automatisch aus `CARD`, `CHAPTERS` und `MIN`.

## 5. Wichtige Stellen in `lern.js`

| Stichwort | Bedeutung |
| --- | --- |
| `CHAPTERS` | Die 6 Welten: Icon, Name, Beschreibung, Level-IDs in Reihenfolge |
| `PRO` | Profi-Vertiefungen je Welt |
| `TITLES`, `PATH` | Titel aller Levels; `PATH` = Lernpfad in Reihenfolge |
| `KURZ` | „Sicher starten“-Kurzweg (5 Level) |
| `ART`, `art()` | Alle Comic-Zeichnungen als SVG (viewBox 0–100, Kontur `SK`) |
| `CARD` | Welche Zeichnung ein Level als Kachel bekommt |
| `TIPS` | Was Sepi auf welcher Seite sagt |
| `PARTNER`, `PBIS` | Hersteller-Partnerlinks (siehe Abschnitt 7) |
| `bvCount` | Besucherzählung (siehe Abschnitt 8) |
| `DSTAND`, `SNAP` | Feste Monatswerte (Kurs, Netzwerkdaten) statt Live-Abfragen |

Wichtige `localStorage`-Schlüssel: `bv-lang` (de/en), `bv-bew` (eigene Level-Bewertungen),
`bv-dev` (Entwicklergerät, sendet keine Bewertungen), `satsland-*` (Fortschritt, Bosse, Tresor, Ansicht).

## 6. Zweisprachigkeit (DE/EN)

- Standard ist Deutsch. Die Sprache wird beim ersten Besuch aus der Browsersprache gesetzt
  und in `bv-lang` gespeichert.
- Seitentexte: `data-i="kNN"` im HTML + JSON-Block `id="i18n"` in derselben Seite.
- Von `lern.js` erzeugte Texte: Funktion `t("deutsch", "english")` oder Daten in `i18n-en.js`.
- **Jede Textänderung immer in beiden Sprachen** machen und den JSON-Block danach auf
  Gültigkeit prüfen (`json.loads`).

## 7. Partnerlinks (Affiliate)

- Links zu Herstellern tragen `data-hw="<schlüssel>"`; `lern.js` setzt die echte URL aus `PARTNER`.
- Leerer Eintrag = normaler Link mit `rel="noopener"`. Echter Partnerlink = `rel="sponsored noopener"`
  und Kennzeichnung als Werbung auf der Seite.
- `PBIS` = Ablaufdatum eines Angebots; danach automatisch wieder normaler Link.
- Regeln: nur eigene Partner, Hardware nur in **Bitcoin-only**-Versionen, Preise und Fakten
  müssen stimmen, keine Logos ohne Erlaubnis des Herstellers.

## 8. Besucherzählung (Datenschutz)

- Gezählt wird **auf dem Server** aus den Plesk-Zugriffsprotokollen (`logs.php` im privaten Repository,
  stündlich und beim Öffnen des Dashboards auf `stats.bitcoinvoyage.de`). Im Browser läuft dafür **kein Skript**,
  es gibt deshalb **keine Einwilligungsfrage** (Rechtsgrundlage: berechtigtes Interesse).
- Gespeichert werden nur Tagessummen (Seiten, Besuche = Aufrufe eines Geräts ohne 30 Min. Pause, Neuladen zählt nicht, Herkunfts-Domain, `?von=`-Kennung,
  Geräteart aus dem User-Agent, Uhrzeit, 404-Adressen). Keine IP-Adressen, keine Profile. Bots werden ausgefiltert.
- Der Service Worker lädt Seiten vorab mit `?sw=1`; diese Abrufe zählt die Auswertung nicht.
- Übertragungen aus dem Browser: Level-Bewertung 👍/👎 (`bvCount.rate`), nur beim Antippen. Nur auf dem Gerät des Betreibers (Schlüssel `bv-ich` aus dem Dashboard-Link `?ich=`): Abmelde-Signal `count.php?own=` bei jedem Seitenaufruf, damit er nicht mitgezählt wird.
- Jede Änderung hier muss in der **Datenschutzerklärung (DE und EN)** nachgezogen werden.

## 9. Feste Regeln (nicht verhandelbar)

1. **Privatsphäre:** keine Cookies, keine fremden Skripte, Schriften, CDNs oder Tracker.
   Keine privaten Daten (Wohnadresse, private E-Mail, Benutzernamen) in Code, Commits oder Dateien.
   Im Impressum steht bewusst eine c/o-Geschäftsadresse.
2. **Keine Anlage- und keine Steuerberatung**, keine Kursprognosen.
3. **Keine fremden Inhalte übernehmen**; Quellen korrekt angeben.
4. **Nichts Wichtiges wegkürzen**, wenn vereinfacht wird.
5. Die Seite ist seit dem 23.12.2026 öffentlich (für Suchmaschinen freigegeben). Neue echte Seiten ohne `noindex`, Weiterleitungen und DEV mit `noindex`.

## 10. Änderungen machen – Checkliste

1. Änderung in DE **und** EN.
2. Bei Änderungen an `lern.js` / `lern.css`: `?v=NNN` in **allen** Seiten erhöhen und den
   Cache-Namen in `sw.js` (`satsland-vNNN`) hochzählen.
3. Lokal testen (`python3 -m http.server`): alle Seiten bei **320, 390 und 1280 px**, in
   **Deutsch und Englisch** – keine Konsolenfehler, nichts ragt über den Rand, keine toten Links.
   Abläufe (Quiz, Regler, Knöpfe) wirklich durchklicken, nicht nur Texte prüfen.
4. Commits mit neutralem Autor (keine privaten E-Mail-Adressen).
5. Datenschutzerklärung anpassen, wenn sich Datenflüsse ändern.

## 11. Neues Level hinzufügen

1. Ordner `<id>/index.html` nach dem Muster eines bestehenden Levels anlegen (Abschnitt 4).
2. In `lern.js` eintragen: `CHAPTERS` (Welt + Position), `TITLES`, `CARD` (Kachel-Bild),
   `TIPS` (Sepi-Satz), `MIN` (Minuten) – und die englischen Gegenstücke in `i18n-en.js`.
3. Suchindex, Service Worker und Vorschaubild mit den Generatoren neu erzeugen.
4. Komplett testen (Abschnitt 10).
