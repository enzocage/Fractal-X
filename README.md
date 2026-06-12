# FRAKTAL X — Kaleidoskopisches IFS-Studio

**Ein interaktives, psychedelisches Fraktal-Studio im Browser — komplett in einer einzigen HTML-Datei.**

FRAKTAL X rendert in Echtzeit kaleidoskopische Fraktale auf Basis eines iterierten Funktionensystems (IFS) direkt auf der GPU. Geometrie, Farbe und Bewegung lassen sich live über ein Panel, mit Maus-Gesten oder per Touch steuern — und das Ganze wird untermalt vom integrierten Soundtrack: dem Album **„Sinus" von Enzo Cage**.

> 🎨 Code by **Felix Schmidt** · 🎵 Music by **Enzo Cage**

---

## Galerie

Alle Bilder wurden direkt in FRAKTAL X mit der eingebauten Screenshot-Funktion (Taste `S`) aufgenommen:

![FRAKTAL X — Screenshot 1](gfx/fraktalx-1781253309845.png)

![FRAKTAL X — Screenshot 2](gfx/fraktalx-1781253352610.png)

![FRAKTAL X — Screenshot 3](gfx/fraktalx-1781253366733.png)

![FRAKTAL X — Screenshot 4](gfx/fraktalx-1781253443813.png)

---

## Inhaltsverzeichnis

- [Schnellstart](#schnellstart)
- [Was ist FRAKTAL X?](#was-ist-fraktal-x)
- [Wie der Fraktal-Algorithmus funktioniert](#wie-der-fraktal-algorithmus-funktioniert)
- [Bedienung](#bedienung)
  - [Maus (Desktop)](#maus-desktop)
  - [Touch (Mobil)](#touch-mobil)
  - [Tastatur-Shortcuts](#tastatur-shortcuts)
- [Das Control-Panel](#das-control-panel)
- [Farbwelten & Farb-Modi](#farbwelten--farb-modi)
- [Presets](#presets)
- [Screenshot & Video-Aufnahme](#screenshot--video-aufnahme)
- [🎵 Der Soundtrack: „Sinus" von Enzo Cage](#-der-soundtrack-sinus-von-enzo-cage)
- [Technik-Überblick](#technik-überblick)
- [Projektstruktur](#projektstruktur)

---

## Schnellstart

Keine Installation, kein Build, keine Abhängigkeiten zum Kompilieren:

1. **`index.html` im Browser öffnen** (Chrome, Edge, Firefox oder Safari — WebGL erforderlich).
2. Nach dem 2-sekündigen Intro läuft das Fraktal sofort los.
3. **Klicken & Ziehen** auf der Leinwand verformt das Fraktal, **Mausrad** zoomt.
4. Der **lilafarbene Play-Button unten links** startet die Musik von Enzo Cage. 🎧

> 💡 **Tipp:** Drück `H`, um das komplette Interface auszublenden, und `F` für Vollbild — so wird FRAKTAL X zur perfekten visuellen Begleitung für Musik, Partys oder einfach zum Abschalten.

---

## Was ist FRAKTAL X?

FRAKTAL X ist ein **generatives Echtzeit-Kunstwerkzeug**. Es kombiniert:

- **Kaleidoskop-Symmetrie** — der Raum wird in 2 bis 16 symmetrische Segmente gefaltet, wie in einem echten Kaleidoskop.
- **IFS-Iteration (Iterated Function System)** — dieselbe geometrische Transformation (falten, spiegeln, drehen, skalieren) wird bis zu 64-mal hintereinander angewendet. Daraus entsteht die fraktale Selbstähnlichkeit: Strukturen wiederholen sich in immer kleineren Maßstäben, scheinbar unendlich „in die Tiefe fallend".
- **GPU-Shader-Rendering** — jeder einzelne Pixel durchläuft den kompletten Algorithmus parallel auf der Grafikkarte, in jedem Frame neu. Dadurch läuft alles flüssig mit 60 fps, selbst bei hoher Iterationstiefe.
- **Lebendige Animation** — Eigenrotation, automatisches Morphing des Falt-Offsets auf einer Lissajous-Bahn, Farbzyklen und optionales Zoom-Pulsieren sorgen dafür, dass das Bild nie stillsteht.

Alles ist live manipulierbar — es gibt keinen „Render-Knopf", das Bild **ist** immer der aktuelle Zustand der Parameter.

---

## Wie der Fraktal-Algorithmus funktioniert

Der Kern ist ein GLSL-Fragment-Shader. Für jeden Pixel passiert pro Iterationsstufe Folgendes:

1. **Kaleidoskop-Faltung** — der Winkel des Pixels wird in eines von `n` Symmetrie-Segmenten gefaltet (`Achsen-Anzahl`). Ein relativer `Achsenwinkel` und ein `Winkel-Drift pro Iteration` verdrehen die Segmente zusätzlich gegeneinander.
2. **Spiegel-Faltung mit Falt-Offset** — `uv = abs(uv) - fold`. Der Falt-Offset (X/Y) bestimmt, **welcher räumliche Ausschnitt in die Tiefe fällt** — das ist der Parameter mit dem dramatischsten Einfluss auf die Form und der, den man per Drag direkt steuert.
3. **Eigenrotation** — der Raum dreht sich pro Stufe leicht versetzt weiter (`Dreh-Tempo`).
4. **Skalierung & Verzerrung** — `Skalierung pro Stufe` (1.05–1.9) kontrolliert, wie schnell die Strukturen schrumpfen; `Verzerrung` macht das Ganze anisotrop (gestaucht/gestreckt).

Während der Iteration werden vier Messwerte mitgeführt (Glow-Akkumulation, minimale Distanz, Orbit-Trap, letzter Winkel), aus denen die fünf [Farb-Modi](#farbwelten--farb-modi) ihre Färbung ableiten. Am Ende folgen Tone-Mapping (gegen Ausbrennen im Zentrum), Sättigung, Kontrast, Helligkeit und optionale Invertierung.

Alle interaktiven Parameter werden **framerate-unabhängig geglättet** (Lerp), sodass jede Eingabe butterweich ins Bild übergeht statt zu springen. Tempo-Änderungen (Rotation, Farbzyklus) arbeiten mit akkumulierten Phasen — auch ein abrupter Slider-Sprung erzeugt nie einen visuellen Ruck.

---

## Bedienung

### Maus (Desktop)

| Geste | Wirkung |
|---|---|
| **Drag** (linke Taste) | Falt-Offset X/Y — verformt das Fraktal direkt |
| **Shift + Drag** | Achsenwinkel (horizontal) / Winkel-Drift pro Iteration (vertikal) |
| **Strg + Drag** | Dreh-Tempo der Eigenrotation |
| **Rechtsklick-Drag** (oder Alt + Drag) | Bildausschnitt verschieben (Pan) |
| **Mausrad** | Zoom |
| **Strg + Mausrad** | Iterationstiefe ±1 |
| **Doppelklick** | Nächste Farbwelt |

### Touch (Mobil)

FRAKTAL X ist voll touch-fähig:

| Geste | Wirkung |
|---|---|
| **1 Finger ziehen** | Falt-Offset (Verformen) |
| **2 Finger: Pinch** | Zoom |
| **2 Finger: Drehen** | Achsenwinkel |
| **2 Finger: Schieben** | Pan |
| **3 Finger horizontal** | Dreh-Tempo |
| **Doppeltipp** | Nächste Farbwelt |

### Tastatur-Shortcuts

| Taste | Funktion |
|---|---|
| `H` | Interface ein-/ausblenden (inkl. Musik-Button) |
| `Leertaste` | Pause / Play der Animation |
| `R` | Zufalls-Fraktal würfeln 🎲 |
| `S` | Screenshot (PNG in voller Render-Auflösung) |
| `V` | Video-Aufnahme starten/stoppen |
| `F` | Vollbild |
| `C` | Nächste Farbwelt |
| `M` | Musik-Player öffnen/schließen |
| `↑` / `↓` | Iterationstiefe ±1 |

---

## Das Control-Panel

Das Panel rechts ist in vier Tabs gegliedert:

### Geometrie
- **Symmetrie-Achsen**: Achsen-Anzahl (2–16), relativer Achsenwinkel, Winkel-Drift pro Iteration
- **Tiefen-Iteration**: Iterationstiefe (1–64), Skalierung pro Stufe, anisotrope Verzerrung
- **Räumlicher Ausschnitt**: Falt-Offset X/Y — der „Form-Joystick" des Fraktals
- **Kamera**: Zoom (0.15–8.0)

### Farbe
- **Farbwelt**: 24 Paletten (siehe unten)
- **Farb-Modus**: 5 verschiedene Mapping-Verfahren
- **Farbanimation**: Farbzyklus-Tempo, Farbton-Versatz, Farb-Dichte (Bänder)
- **Bild-Tuning**: Glow-Intensität, Sättigung, Helligkeit, Kontrast, Invertierung

### Animation
- **Auto-Morph**: Der Falt-Offset wandert von selbst auf einer Lissajous-Bahn (Tempo & Radius einstellbar) — das Fraktal „atmet"
- **Dreh-Tempo**, **Achsenwinkel-Drift**, **Zoom-Pulsieren**
- **Video-Aufnahme** mit Qualitätswahl

### Presets
- 10 Werks-Presets und beliebig viele **eigene Presets**, die im Browser (localStorage) gespeichert werden

---

## Farbwelten & Farb-Modi

**24 Farbwelten** stehen zur Auswahl, von *Neon Psychedelic* über *Eisplanet*, *Cyberpunk*, *Smaragd-Matrix*, *Golden Hour*, *Tiefer Ozean*, *Toxic Waste*, *Sakura*, *Solar Flare*, *Synthwave Sunset*, *Lava-Lagune* bis *Schwarzlicht-Pink* und *Duotone Rot/Blau* — die meisten basieren auf kosinus-basierten Paletten (nach Íñigo Quílez), die ohne Bruchstellen endlos zyklen können.

Die **5 Farb-Modi** bestimmen, *woraus* die Farbe berechnet wird:

| Modus | Charakter |
|---|---|
| **Glow** | Weiches Leuchten aus der akkumulierten Nähe zu den Faltkanten — der Standard-Look |
| **Distanzfeld** | Scharfe Konturen entlang der Strukturkanten |
| **Iterations-Bänder** | Diskrete Farbringe je Iterationsstufe |
| **Orbit-Trap** | Psychedelisch-organische Flecken, klassische Fraktal-Ästhetik |
| **Winkel-Spektrum** | Farbe folgt der Winkellage — regenbogenartige Fächer |

---

## Presets

Die 10 Werks-Presets zeigen die Bandbreite des Systems:

**Neon Vortex** · **Supernova** · **Eiskathedrale** · **Cyber Gate** · **Digitaler Wald** · **Fraksl Klassik** · **Mandala-Puls** · **Orbit-Traum** · **Zebra Abstrakt** · **Tiefsee-Sog**

Eigene Einstellungen lassen sich unter beliebigem Namen speichern (Tab *Presets* → Name eingeben → *Speichern*). Sie bleiben über Browser-Sessions hinweg erhalten und können einzeln gelöscht werden. Der `R`-Shortcut würfelt jederzeit ein komplett zufälliges Fraktal.

---

## Screenshot & Video-Aufnahme

- **Screenshot (`S`)**: Speichert den aktuellen Frame als PNG in voller Render-Auflösung (inkl. Retina-Pixeldichte bis 2×). Die Bilder in der [Galerie](#galerie) oben sind genau so entstanden.
- **Video (`V`)**: Nimmt die Leinwand mit 60 fps als **WebM** (VP9/VP8) auf — wahlweise mit 8, 16 oder 35 Mbit/s. Ein roter REC-Indikator mit Timer zeigt die laufende Aufnahme; das fertige Video wird automatisch heruntergeladen. Perfekt für Visuals, Loops und Social-Media-Clips.

---

## 🎵 Der Soundtrack: „Sinus" von Enzo Cage

FRAKTAL X ist nicht nur ein visuelles, sondern ein **audiovisuelles** Erlebnis. Fest integriert ist das komplette Album **„Sinus" von Enzo Cage** — 15 elektronische Tracks, die wie geschaffen sind für die endlos morphenden, pulsierenden Fraktal-Welten. Schon der Albumtitel passt programmatisch: Die Sinusschwingung ist die Urform sowohl des elektronischen Klangs als auch der Rotations- und Morph-Bewegungen, die FRAKTAL X antreiben (`sin`/`cos` stecken buchstäblich in jeder Zeile des Shaders und der Lissajous-Morphbahn).

### Die Tracklist (15 Tracks)

| # | Track | | # | Track |
|---|---|---|---|---|
| 01 | **Sun** | | 09 | **Point** |
| 02 | **Bright** | | 10 | **Porlamar** |
| 03 | **Atari** | | 11 | **Snake** |
| 04 | **Cloth** | | 12 | **Snow** |
| 05 | **Glitter** | | 13 | **Tao** |
| 06 | **Koriander** | | 14 | **U3** |
| 07 | **Mud** | | 15 | **Weak** |
| 08 | **Particles** | | | |

Die Titel sprechen die gleiche Sprache wie die Visuals: *Glitter*, *Particles*, *Snow* und *Point* klingen nach den leuchtenden Punktwolken der Glow-Modi, *Snake* und *Cloth* nach den organisch fließenden Faltstrukturen, *Atari* und *U3* nach der digitalen Retro-Seite (Stichwort Synthwave-Palette), und *Sun* und *Bright* nach den ausbrennenden Zentren, die das Tone-Mapping im Shader bändigt.

### Der integrierte Musik-Player

Der Player ist vollwertig in die App eingebaut:

- **Intro-Overlay**: Beim Start begrüßt ein 2-sekündiges „Music by Enzo Cage"-Overlay mit direktem Link zum Album.
- **Schwebender Play-Button** (unten links, lila pulsierend): Ein Klick startet sofort die Musik und öffnet beim ersten Mal den Player. Beim Ausblenden des Interfaces (`H`) verschwindet er mit.
- **Voller Player** (Taste `M` oder Musik-Icon oben): Albumcover, Track-Anzeige, großer Play/Pause-Button, Fortschrittsbalken mit Spulen, Zeitanzeige, Vor/Zurück, **Shuffle**, Lautstärkeregler und eine **scrollbare Playlist** aller 15 Tracks zum direkten Anwählen.
- **Durchgehende Wiedergabe**: Am Trackende geht es automatisch weiter — linear oder im Shuffle-Modus.
- **Autostart**: Bei der ersten Interaktion mit der App (Browser verlangen eine User-Geste für Audio) wird Track 1 automatisch geladen.

Die Tracks werden von `enzocage.de` gestreamt — eine Internetverbindung ist für die Musik also nötig (das Fraktal selbst läuft auch offline, sofern die CDN-Bibliotheken gecacht sind).

### Album anhören & unterstützen

Das komplette Album „Sinus" gibt es auf Audiomack:

**▶ [audiomack.com/enzocage/album/sinus](https://audiomack.com/enzocage/album/sinus)**

---

## Technik-Überblick

| Bereich | Technologie |
|---|---|
| Rendering | [Three.js](https://threejs.org/) (r128) mit eigenem GLSL-Fragment-Shader auf einer Fullscreen-Plane |
| Fraktal-Algorithmus | Kaleidoskopisches IFS: Winkel-Faltung → `abs`-Spiegelung mit Offset → Rotation → Skalierung, bis 64 Iterationen pro Pixel |
| UI | [Tailwind CSS](https://tailwindcss.com/) (CDN) + [Lucide Icons](https://lucide.dev/) |
| Audio | Native HTML5 `Audio`-API, Streams von enzocage.de |
| Video-Export | `MediaRecorder` + `canvas.captureStream(60)` → WebM (VP9/VP8) |
| Persistenz | `localStorage` für eigene Presets |
| Glättung | Framerate-unabhängiges Lerp für alle interaktiven Parameter, akkumulierte Phasen für Rotations- und Farbtempo |
| Plattform | Läuft als einzelne HTML-Datei in jedem modernen Browser, Desktop & Mobil, ohne Build-Schritt |

---

## Projektstruktur

```
fraktal/
├── index.html      # Die komplette App: Markup, Styles, Shader, Logik, Musik-Player
├── cover.jpg       # Albumcover „Sinus" für den Musik-Player (optional, mit Fallback)
├── gfx/            # In der App aufgenommene Screenshots
│   ├── fraktalx-1781253309845.png
│   ├── fraktalx-1781253352610.png
│   ├── fraktalx-1781253366733.png
│   └── fraktalx-1781253443813.png
└── README.md       # Diese Datei
```

---

*FRAKTAL X — Code by Felix Schmidt · Music by Enzo Cage · Album „Sinus" auf [Audiomack](https://audiomack.com/enzocage/album/sinus)*
