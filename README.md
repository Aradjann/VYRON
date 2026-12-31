<p align="center">
  <img src="banner.jpg" alt="Vyron – Music · Radio · More" width="100%">
</p>

# Vyron

**Vyron** – Ein eigener Musik- und Radio-Player für Android mit YouTube-Suche, automatischen Musik-Mixes und Offline-Bibliothek.

Vyron arbeitet direkt auf dem Gerät. Die App benötigt keinen eigenen Server und keine zusätzliche Discord-Verbindung.

Die Musik wird über YouTube gefunden. Für die Wiedergabe wird NewPipe Extractor verwendet, während yt-dlp die Suche, Radio-Mixes und das Speichern von Titeln übernimmt.

## Download

Die aktuelle APK findest du hier:
[Vyron herunterladen](https://github.com/Aradjann/VYRON/releases/tag/vyron-latest)

Die App kann den Download-Link auch selbst teilen: *Reiter Info → App teilen*.

## VYRON Assistent

Zu Vyron gibt es den [VYRON Assistenten](https://github.com/Aradjann/VyronAssistent). Du erreichst ihn auch direkt über den Reiter *Info*.

## Funktionen

### Player

- Wiedergabe von YouTube-Musiktiteln mit Titel, Interpret und Cover
- Pause, Weiter, Zurück, Zufall und Wiederholen
- Fortschrittsanzeige mit drehender Schallplatte, Springen durch Drehen
- Sleep-Timer mit sanftem Ausblenden
- Automatisches Überspringen fehlerhafter Titel
- Einstellbare Audioqualität, Lautstärke angleichen und Surround (je nach Gerät)
- Anzeige des zuletzt gespielten Titels beim Start, getrennt für Radio-Mix und Offline-Modus

### Warteschlange

- Eigener Tab mit allen Titeln der aktuellen Wiedergabe
- Antippen spielt sofort ab, gedrückt halten spielt als Nächstes oder entfernt den Titel
- Im Querformat und am TV zeigt der Player die nächsten 5 Titel

### Radio und automatische Musik-Mixes

- Automatische YouTube-Mixes passend zu Suchbegriff oder Link
- Findet die Suche nur lange Videos, dient eines davon als Startpunkt für den Mix
- Ähnliche Titel werden automatisch nachgeladen, Doppelte aussortiert
- Vorladen kommender Titel
- Einstellbare maximale Titellänge
- Offline-Radio mit gespeicherten Titeln

### Suche und Links

- Suche nach Titeln, Künstlern und Genres mit Suchverlauf
- Direkte Eingabe von YouTube-Links
- YouTube-Links über die Android-Teilen-Funktion an Vyron übergeben
- Kopierte YouTube-Links erkennt Vyron beim Öffnen und bietet die Wiedergabe an

### Offline-Bibliothek

- Ansichten: **Ordner**, **Alben**, **Interpreten**, **Titel**, **Playlists** und **Verlauf**
- Favoriten und eigene Playlists
- Zufällige Wiedergabe aus der gesamten Bibliothek
- Eigener Speicher- und Bibliotheksordner inklusive Unterordner
- Gespeicherter Bibliotheks-Index, neu einlesen unter *Einstellungen → Bibliothek & Speicher*

### Downloads

- Einzelnen Titel oder die ganze Warteschlange speichern
- Eigener Ordnername beim Speichern der Warteschlange
- MP3, M4A oder Opus mit Cover und Titelinformationen
- Bis zu drei Downloads gleichzeitig
- Download-Warteschlange mit Fortschritt, Abbrechen und erneutem Versuch

### Visualizer

- Animierte Neon-Balken über dem Cover
- Einstellbare Empfindlichkeit und Farbe

Die Audioaufnahme-Berechtigung wird ausschließlich für den Visualizer benötigt. Es werden keine Mikrofonaufnahmen erstellt.

### Android Auto und Android TV

- Integration als Medien-App für Android Auto
- Zugriff auf Radio und gespeicherte Musik
- Unterstützung von Android TV mit eigenem Banner und Fernbedienung

### Weitere Funktionen

- Automatische Aktualisierung von yt-dlp
- Update-Prüfung beim Start (höchstens einmal pro Stunde) und Installation direkt aus der App
- Backup: Einstellungen, Playlists, Statistiken und Download-Warteschlange exportieren und importieren
- Rundgang durch die wichtigsten Funktionen
- Diagnoseprotokoll zur Fehlersuche

## Technischer Aufbau

| Komponente | Aufgabe |
|---|---|
| Kotlin | Programmiersprache |
| AndroidX Media3 | Audiowiedergabe und Mediensitzung |
| NewPipe Extractor | Auflösung direkter YouTube-Audiostreams |
| yt-dlp | Suche, Radio-Mixes und Downloads |
| FFmpeg | Verarbeitung und Konvertierung von Audiodateien |
| Kotlin Coroutines | Hintergrundaufgaben |

## Voraussetzungen

- Android 8.0 (API 26) oder neuer
- Internetverbindung für Suche und Online-Wiedergabe
- Ausreichend Speicherplatz für Offline-Musik

Die App unterstützt ARM64- und ARMv7-Geräte.

## Installation

1. Die aktuelle APK aus dem [GitHub-Release](https://github.com/Aradjann/VYRON/releases/tag/vyron-latest) herunterladen.
2. Die APK auf dem Android-Gerät öffnen.
3. Falls erforderlich, die Installation aus unbekannten Quellen erlauben.
4. Vyron starten.

Spätere Updates erkennt die App selbst. Manuell suchst du unter *Info → Nach App-Update suchen*.

## Entwicklung und Build

- JDK 17
- Gradle 8.9
- Android SDK mit Compile SDK 35

Entwickler: [Aradjann](https://github.com/Aradjann)

## Datenschutz

- Die App benötigt keinen eigenen Server.
- Wiedergabe und Verarbeitung erfolgen direkt auf dem Android-Gerät.
- Die Zwischenablage wird nur gelesen, um kopierte YouTube-Links anzubieten.
- Für Online-Funktionen ist eine Internetverbindung nötig.
- Der Visualizer erstellt keine Mikrofonaufnahmen.

Bei der Nutzung von YouTube werden entsprechende Anfragen an YouTube über die verwendeten Extraktionsbibliotheken gestellt.

## Hinweise

Vyron ist ein unabhängiges Projekt und steht in keiner offiziellen Verbindung zu YouTube oder Google.

Die Nutzung und das Speichern von Inhalten müssen den geltenden Urheberrechtsbestimmungen sowie den Nutzungsbedingungen der jeweiligen Plattform entsprechen.

## Drittanbieter und Lizenzen

Dieses Projekt verwendet unter anderem:

- [NewPipe Extractor](https://github.com/TeamNewPipe/NewPipeExtractor)
- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [FFmpeg](https://ffmpeg.org/)
- [AndroidX Media3](https://developer.android.com/media/media3)

---

**Vyron – Music · Radio · More**
