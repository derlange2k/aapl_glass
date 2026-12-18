# aapl_glass – skindesigner-Skin nach „reufer“ im Liquid-Glass-Stil

Ein Skin für das VDR-Plugin **skindesigner**:

> Der Name enthält einen Unterstrich statt eines Bindestrichs. VDR trennt in Theme-Dateien (`<skin>-<thema>.theme`) Skin und Thema am Bindestrich und lehnt Dateien mit mehr als einem Bindestrich ab. Mit `aapl-glass` wären die Themen nicht auswählbar.


- **Aufbau** wie im Skin **reufer** von Thomas Reufer.
- **Gestaltung** nach Apples **Liquid Glass** aus iOS 27.

Ausgelegt ist der Skin für **1920×1080**. Alle Größen sind relativ angegeben, deshalb skaliert er frei auf andere Auflösungen. Auch Radien und Randstärken sind relativ, anders als die festen Pixelwerte im Original.

## Screenshots

| | |
|---|---|
| ![Hauptmenü](screenshots/hauptmenue.jpg) | ![Kanalinfo](screenshots/kanalinfo.jpg) |
| Hauptmenü | Kanalinfo |
| ![Programm – Jetzt](screenshots/programm_jetzt.jpg) | ![Kanäle](screenshots/kanaele.jpg) |
| Programm – Jetzt | Kanäle |
| ![Aufzeichnungen](screenshots/aufzeichnungen.jpg) | ![Einstellungen](screenshots/einstellungen.jpg) |
| Aufzeichnungen | Einstellungen |

## Was von reufer übernommen ist

- **Kanalinfo und Wiedergabe:**
  - breites Panel unten (5 % Rand, 22 % hoch)
  - Logo-Spalte links
  - Inhalt in der Mitte
  - Uhrzeit, Wochentag und Datum in einer eigenen Spalte rechts
  - senkrechte Trennlinien
- **Kanalinfo im Detail:**
  - Zeiten links, Titel rechts daneben
  - aktuelle Sendung weiß, die nächste grau
  - kleiner Fortschrittsbalken unter der Startzeit, daneben die Restminuten (z. B. `74'`)
  - Untertitel kursiv
- **Wiedergabe:** Steuersymbol links neben dem Titel, Fortschrittsbalken mit Schnittmarken, darunter vergangene und gesamte Zeit.
- **Menü:**
  - schwebendes Fenster (reufer: 10 % Rand; hier 5 % links/rechts und 6 % oben/unten, damit mehr Platz für Inhalt bleibt)
  - Kopf mit Titel und Zeile „Video Disk Recorder (Belegung)“, rechts Uhrzeit und Datum
  - Liste links, Details der Auswahl rechts, Scrollbalken in der Mitte
  - Farbtasten am unteren Rand
- **Lautstärke, Meldungen, Tonspuren:** an den gleichen Stellen wie bei reufer.

## Was Liquid Glass daraus macht

VDR kann keinen echten Weichzeichner über das TV-Bild legen. Der Glas-Eindruck entsteht deshalb so:

- **Durchscheinende, leicht getönte Glasflächen.** Das TV-Bild bleibt sichtbar.
- **Lichtkante:** Statt reufers weißem 2-px-Rahmen hat jede Glasfläche eine feine Kante. Sie ist oben hell und blendet nach unten aus. So wirkt die Fläche, als falle Licht von oben darauf.
- **Große Radien und Kapselformen** für Panels, Knöpfe und Balken.
- **Auswahl als Glas-Linse:** Die markierte Zeile ist eine hellere Glasfläche mit eigener Lichtkante. Bei reufer war das ein grauer Balken.
- **Zweite Glasebene:** Detailbereich und Karten im Hauptmenü liegen als hellere Glasschicht auf dem Fenster.
- **Farbtasten als getönte Glasknöpfe:** Rot, Grün, Gelb und Blau sind eingefärbtes Glas.

### Themen

Die Themen entsprechen dem neuen Liquid-Glass-Regler in iOS 27 (Klar ↔ Getönt):

| Thema | Wirkung |
|---|---|
| **Glas Standard** | ausgewogen, etwas stärker getönt (wie der neue Standard in iOS 27) |
| **Glas Klar** | sehr durchsichtig, kräftigere Lichtkante |
| **Glas Getönt** | fast deckend, am besten lesbar bei unruhigem Bild |
| **Glas Hell** | helles Glas mit dunkler Schrift, Auswahl in Blau |

## Was enthalten ist

| Ansicht | Inhalt |
|---|---|
| Kanalinfo | wie reufer; rechts eine Spalte mit umrandeten Kürzeln (REC, TXT, Dolby, 16:9, HD/UHD/SD), links neben dem untersten ein Schloss für verschlüsselte Sender, Kanalgruppen, optional Poster und Signalstärke; keine Kanalliste beim Zifferneingeben |
| Lautstärke | Glas-Kapsel mit Lautsprecher-Symbol, Balken und Prozentwert |
| Meldungen | Glas-Kapsel mit farbigem Punkt je nach Art (Info, Warnung, Fehler) |
| Tonspuren | Glas-Panel links, Liste von unten aufgebaut |
| Wiedergabe | wie reufer, dazu Steuersymbol in einer runden Glas-Linse mit Geschwindigkeit (2×, ½× …), Timeshift mit LIVE-Plakette, Endzeit, Infos nach längerer Pause, Kurzansicht ohne Titel |
| Hauptmenü | Liste links; rechts schmalere Glas-Karten „Jetzt läuft“, „Timer“ (mit Senderlogos), „Speicher“, „System“ |
| Programm, Kanäle, Timer, Aufnahmen | Liste links, Detailkarte rechts (Logo, Zeiten, Fortschritt, Beschreibung, Poster) |
| Einstellungen und Plugin-Menüs | Bezeichnung links, Wert rechtsbündig |
| EPG- und Aufnahme-Details | Kopf mit Poster und Logo, Tabs als Glas-Segmente (Beschreibung, Wiederholungen, Film/Serie, Technik) |

### epgsearch

- **Favoriten, „Was läuft jetzt/als Nächstes“:** Diese Listen werden erkannt und mit Senderlogo, Zeit, Fortschrittsbalken und Timer-Punkt gezeigt (rot = Timer, orange = Teil-Timer).
- **Suchergebnisse und eigene epgsearch-Listen:** Sie laufen über das Standardmenü. Die Textbalken von epgsearch („[|||   ]“) werden als echte Fortschrittsbalken gezeichnet.
- **EPG-Detail:** Der Tab „Wiederholungen“ listet die Wiederholungen, die epgsearch findet.
- **Aufnahme-Detail:** Der Tab „Technik“ nennt den Suchtimer, der die Aufnahme angelegt hat.
- **Hauptmenü:** Es gibt ein eigenes Lupen-Symbol für epgsearch (auch für „Suchtimer“ und „Programm“).

### Senderlogos

Logos erscheinen in:
- Kanalinfo
- Programm-, Kanal- und Timerlisten
- epgsearch-Listen
- Detailkarten
- Wiederholungen
- Timer-Karte im Hauptmenü
- Kanal-Hinweisen

Hinter jedem Logo liegt eine Kachel wie bei reufer. Im Hell-Thema ist sie dunkel, damit weiße Logos lesbar bleiben.

So sucht skindesigner die Logos: im gemeinsamen Logo-Verzeichnis (Plugin-Parameter `-l`, Standard `<ResourceDirectory>/plugins/skindesigner/logos/`).

Dateiname ist der **Kanalname in Kleinbuchstaben** (z. B. `das erste hd.png`) oder die **Channel-ID** (z. B. `s19.2e-1-1019-10301.png`). PNG und SVG werden unterstützt.

Achtung: Ein Ordner `aapl_glass/themes/<thema>/logos/` schaltet das gemeinsame Verzeichnis für dieses Thema **komplett** ab. Den Ordner also nicht anlegen.

## Installation

1. **Skin kopieren.** Den Ordner `aapl_glass` in das Skin-Verzeichnis von skindesigner kopieren, meist:
   ```bash
   sudo cp -r aapl_glass /usr/share/vdr/plugins/skindesigner/skins/
   ```
   Das Verzeichnis `dtd` von skindesigner muss **eine Ebene über** dem Skin liegen (`.../skindesigner/dtd`). Bei einer normalen Installation ist das so.

2. **Theme-Dateien kopieren.** Die vier Dateien aus `themes/` gehören in das Theme-Verzeichnis von VDR, meist `/var/lib/vdr/themes/`:
   ```bash
   sudo cp themes/aapl_glass-*.theme /var/lib/vdr/themes/
   ```

3. **Schrift installieren.** Der Skin nutzt **Inter** (Light, Regular, Italic, Medium, SemiBold, Bold). Die Schrift ist frei (SIL Open Font License) und dem Apple-Systemfont sehr ähnlich. Die sechs benötigten Schnitte liegen im Paket unter `fonts/inter/` (Inter 4.1, offizielles Release von github.com/rsms/inter):
   ```bash
   sudo mkdir -p /usr/local/share/fonts/inter
   sudo cp fonts/inter/*.ttf fonts/inter/LICENSE.txt /usr/local/share/fonts/inter/
   sudo fc-cache -f
   ```
   Kontrolle (es müssen sechs Zeilen mit „Inter“ erscheinen):
   ```bash
   fc-list | grep -i "/inter/"
   ```
   Danach VDR neu starten. Den Namen, unter dem VDR die Schrift kennt, zeigt
   ```bash
   svdrpsend plug skindesigner LSTF
   ```
   im Systemlog. Heißt die Schrift dort anders, die Zeilen unter `<fonts>` in `aapl_glass/globals.xml` anpassen. Fehlt eine Schrift, nimmt skindesigner die VDR-OSD-Schrift.

   Alternativ geht `sudo apt install fonts-inter`. Neuere Pakete enthalten aber oft nur die variable Schrift („Inter Variable“). Dann passen die Namen in `globals.xml` nicht, deshalb liegen die festen Schnitte bei.

4. **Auswählen.** Im VDR-Menü *Einstellungen → OSD*: Skin **aapl_glass**, Thema **Glas Standard**, **Glas Klar**, **Glas Getönt** oder **Glas Hell**.

5. **Anpassen.** Unter *Einstellungen → Plugins → skindesigner → aapl_glass*:
   - Poster
   - Signalstärke
   - Infos bei Pause
   - Menüsymbole
   - einzelne Karten im Hauptmenü
   - Senderlogos in Listen
   - Poster in Detailansichten

**Durchsichtigkeit:** Das Ausgabegerät muss Alpha-Transparenz im OSD unterstützen. Bei softhddevice, vaapidevice und den meisten modernen Ausgaben ist das so. Ohne Unterstützung erscheinen die Glasflächen deckend.

## Testen und Fehlersuche

- Skin nach Änderungen neu laden (dabei muss das OSD geschlossen sein):
  ```bash
  svdrpsend plug skindesigner RELD
  ```
- Log mitlesen:
  ```bash
  journalctl -f | grep skindesigner
  ```
- Erscheint statt aapl_glass der LCARS-Skin, hat skindesigner einen Fehler gefunden. Die Ursache steht im Log. Dann bitte die Zeilen mit „skindesigner“ schicken.

## Technische Hinweise

- **Glasflächen ohne Bilder:** Glas, Ecken und Lichtkante bestehen nur aus VDR-Rechtecken und Viertelellipsen. skindesigner übergibt Bilder mit vormultiplizierter Farbe an VDR (Daten direkt aus cairo, `extensions/imageloader.c`). Halbtransparente Bilder werden dadurch dunkler. In der ersten Version waren die Ecken SVG-Bilder und erschienen deshalb als dunkle Quadrate. Die Lichtkante in den Ecken ist ein Ring: eine Viertelellipse in Kantenfarbe, darin eine kleinere transparente. Nachteil: VDR glättet Ellipsen nicht, die Rundungen sind also minimal treppig, wie bei reufer.
- **Ebenen:** VDR kopiert Bilder ohne Alpha-Mischung in eine Area. Deshalb liegen Glas, Lichtkante, Logo-Kachel, Logos und Text in getrennten Ebenen (1–2 Fenster, 3–4 Auswahl/Karten, 5 Kacheln, 6 Bilder und Text, 7 Meldungen).
- **Icons:** Alle Icons sind eigene, schlichte Linien-Symbole. Es werden keine Grafiken von Apple oder aus reufer verwendet.
- **Nicht eigens gestaltet:**
  - Zapcockpit-Ansichten
  - Wetter- und Geräteanzeigen
  - Ansichten für tvguideng und weatherforecast

  Diese Elemente bleiben leer. reufer bringt eigene tvguideng-Dateien mit, die hier nicht übernommen sind.

## Lizenz und Dank

- **Lizenz:** GPL-2.0-or-later, wie das Original (Text in `COPYING`). Die Schrift Inter steht unter der SIL Open Font License (`fonts/inter/LICENSE.txt`).
- **Vorlage:** Der Aufbau folgt dem Skin **reufer** von Thomas Reufer (© 2016, GPL-2+, <https://reufer.ch/vdr/skin-reufer/>). Aus reufer stammt nur das Layout. XML, Grafiken und Code sind neu geschrieben.
- **Gestaltung:** Liquid Glass ist eine Designsprache von Apple. Dieser Skin ist eine eigenständige Nachempfindung, nicht von Apple und ohne Apple-Grafiken.
