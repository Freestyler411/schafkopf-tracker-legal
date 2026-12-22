# schafkopf-tracker-legal

Website zu **schafkopf-tracker.de** (GitHub Pages) – Landingpage plus die
rechtlich notwendigen Seiten der App „Schafkopf Tracker“ (iPhone, iPad und Android).

## Dateien

| Datei | Zweck |
| --- | --- |
| `index.html` | Onepage-Landingpage (Hero, Nutzen, Features, Screenshots, Ablauf, CTA, Footer) |
| `assets/css/landing.css` | Styles der Landingpage – kein Framework, kein JavaScript |
| `assets/screenshots/*.svg` | App-Ansichten der Screenshot-Sektion (Treffen, Spiel eintragen, Spielerprofil) |
| `assets/badges/*.svg` | Offizielle Store-Abzeichen, unverändert: App Store (dunkel, im Hero und Abschluss-CTA; helle Variante derzeit ungenutzt) und Google Play (deutsch) |
| `assets/og/og-image.jpg` | Social-Vorschaubild (1200 × 630) für Open Graph und Twitter Card |
| `assets/og/og-vorlage.html` | Quelle des Vorschaubilds – wird nicht verlinkt |
| `assets/og/render-og.mjs` | Rendert die Vorlage zu `og-image.jpg` |
| `schafkopf-abrechnen.html` | Erreichbar unter `/schafkopf-abrechnen` (ohne Endung; Canonical, Links und Sitemap nutzen diese Adresse). Ratgeber zur Abrechnung: Augen, Tarife mit Preistabelle, Laufende, Verdopplungen, Ramsch, Glossar und FAQ. FAQ und Glossar stehen auch im JSON-LD (FAQPage, DefinedTermSet) – beide Stellen gleich halten |
| `datenschutz.html`, `impressum.html`, `support.html` | Rechtliches und Kontakt; Seitennavigation am Ende, bei allen drei gleich halten |
| `404.html` | Fehlerseite für unbekannte Adressen, von GitHub Pages automatisch ausgeliefert |
| `robots.txt`, `sitemap.xml` | Suchmaschinen-Basics, KI-Crawler ausdrücklich erlaubt |
| `llms.txt` | Kurzfassung der Seite in Markdown für Sprachmodelle |
| `logo.svg`, `logo.png`, `apple-touch-icon.png` | App-Icon, Favicon, Social-Preview |

App-Store-Link: <https://apps.apple.com/de/app/schafkopf-tracker/id6790808695>  
Google-Play-Link: <https://play.google.com/store/apps/details?id=de.adrianpomayr.schafkopftracker>

Inhalte, die bei Änderungen an der App mitgepflegt werden müssen: die
Spielarten-Zeile und die Statistik-Sektion in `index.html`, der Abschnitt
„Kostenlos & Premium“ samt Preis (Karten-Badge, Einleitungstext und `offers`
im JSON-LD) sowie die drei Screenshots.

Die häufigen Fragen stehen doppelt: als `<details>` im Markup und als
`FAQPage` im JSON-LD. Beides muss übereinstimmen, sonst wertet Google die
strukturierten Daten ab. Ebenfalls mitzuführen bei inhaltlichen Änderungen:
`llms.txt` und `dateModified` im `WebPage`-Knoten.

## Mikro-Animationen

Reines CSS, kein JavaScript. Ohne Animation (ältere Browser oder
„Bewegung reduzieren“ im System) steht überall sofort der fertige
Endzustand.

- **Hero „Spiel eintragen“:** Die Grafik trägt beim Laden einmal ein Spiel
  ein. Die Animation steckt in `assets/screenshots/spiel-eintragen.svg`
  selbst; die Attribute dort beschreiben den Endzustand.
- **Screenshots „Dein Treffen“ und „Dein Spielerprofil“:** Linien zeichnen
  sich, Ringe füllen sich beim Scrollen (scroll-getriebene Animationen,
  Chrome/Edge/Safari 26+). Dafür stehen beide Grafiken als Kopie inline in
  `index.html` – wer die SVG-Datei ändert, muss die Kopie nachziehen.
- **Kleinere Effekte:** Häkchen der Faktenzeile, weiches Einblenden der
  FAQ-Antworten, Auftauchen der Karten beim Scrollen, Eindrück-Effekt beim
  Antippen von Buttons.

Alle Regeln stehen in `assets/css/landing.css` im Abschnitt
„Mikro-Animationen“.

## Lokale Vorschau

```sh
python3 -m http.server 8000
# http://localhost:8000
```

Die Seite muss über den Server aufgerufen werden – CSS und Bilder sind mit
absoluten Pfaden eingebunden und laden per `file://` nicht.

## Social-Vorschaubild neu erzeugen

Nötig, wenn sich Claim, Logo oder Screenshot ändern. Das Skript wartet die
Animation der Hero-Grafik ab, damit der ausgefüllte Endzustand im Bild ist:

```sh
npm install playwright        # einmalig
pip install Pillow            # einmalig
python3 -m http.server 8000   # in einem zweiten Terminal
node assets/og/render-og.mjs
```

Das Skript rendert `assets/og/og-vorlage.html` mit doppelter Pixeldichte,
rechnet auf exakt 1200 × 630 px herunter und speichert als JPEG (~100 KB).
Nach einer Änderung des Bildes den Cache der Plattformen erneuern lassen –
etwa über den [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/)
oder den [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/).
