# Super Dieter – Bauplan

Ein eigenes Hüpfspiel von links nach rechts für den Handy-Browser. Das Genre ist das
Vorbild, sonst nichts: Held, Gegner, Welten, Grafik, Level und Musik sind selbst
erfunden. Keine Klempner, Pilze, Schildkröten, Fragezeichen-Blöcke, Röhren,
Fahnenmasten oder nachgebauten Level und Melodien. Texte auf Deutsch.

## Geschichte
Dieter ist Kleingärtner in der Kolonie Morgentau: gelbe Regenjacke, Gummistiefel,
Bommelmütze. Über Nacht haben die Gartenroboter der Firma Blitzblank sein ganzes Gemüse
eingesaugt. Dieter holt es zurück, durch Gärten, Moorwald und über Dächer bis ins Werk.

## Spiel in Kürze
- Laufen, springen (kurz tippen: klein, halten: hoch), auf Gegner springen, Kisten von
  unten oder oben zerbrechen. Ziel jedes Levels ist das Gartentor.
- **Radieschen** sammeln und gegen Mützen tauschen, je Level drei versteckte
  **Gartenzwerge** finden, Bestzeiten schlagen.
- **Hilfsmittel:** Thermoskanne (schneller), Gießkanne (Wasser spritzen), Regenschirm
  (gleiten).
- **Regentonnen** sind Haltepunkte. Drei Schwierigkeitsgrade ändern Herzen, Tempo der
  Gegner und den Neustart. Keine begrenzten Leben, kein Spielende.

## Technik
Statische Dateien ohne Build-Step, ES-Module mit relativen Pfaden und `.js`-Endung,
Canvas 2D, `localStorage`, GitHub Pages. Hoch- und Querformat.

## Grafikstil (Wunsch von Nick: „wie auf dem Gameboy, nur farbenfroh“)
- Echte Pixelgrafik: 16 × 16 Pixel je Feld (`VIEW` in config.js), kleine Leinwand mit
  rund 144 Pixeln Höhe, ohne Glättung und in ganzen Gerätepixeln vergrößert.
- Je Figur oder Kachel höchstens drei Farben plus durchsichtig, dunkle Umrisse, große
  klare Formen, zwei bis vier Bilder je Bewegung. Keine Verläufe, keine Transparenz.
- Farbenfroh: kräftige Farben, jede Welt mit eigener Palette. Dieters gelbe Jacke hebt
  sich überall vom Hintergrund ab.
- Schrift und Anzeigen im gleichen Pixelstil, aber gut lesbar. Eigene Pixelbilder als
  Daten im Code, keine Bilddateien und nichts aus alten Spielen.
- Der Ton passt dazu: zwei Rechteckstimmen, eine Bassstimme, Rauschen.
- Etwa neun Felder sind in der Höhe sichtbar. Die Kamera folgt auch senkrecht; kein
  Sprung ins Ungewisse unterhalb des Bildrands.

## Pakete (jedes geht durch Thread Q)
`main` bekommt die Pakete einzeln nach der Freigabe; spielbar ist es ab Paket 5.

1. **Daten und Spielstand:** `manifest.json`, `js/config.js` (Bewegung, Zeichen der
   Karten, Gegner, Hilfsmittel, Mützen), `js/state.js` (Fortschritt, Einstellungen, Lauf
   am letzten Haltepunkt).
2. **Spielmechanik:** `js/engine.js`, rein rechnend, ohne DOM. Feste Rechenschritte,
   Laufen und Springen mit Nachsicht an Kanten, Zusammenstöße ohne Durchfallen bei hohem
   Tempo, Gegner, Kisten, Bretter, Trampoline, Hilfsmittel, Haltepunkte, Endgegner.
   Eingabe als Objekt `{ left, right, jump, action }`; Ereignisse (Sprung, Treffer,
   Radieschen …) als Liste für Ton und Effekte. Gleiche Eingaben ergeben denselben Lauf.
3. **Level und Balancing:** `js/levels.js`, je Level
   `{ id, rev, world, name, rows, powers }`, dazu Reihenfolge und Freischaltung. Zwölf
   Level in vier Welten, das letzte mit Endgegner; das erste erklärt die Steuerung durch
   seinen Aufbau. Jede Karte prüfen: gleiche Zeilenlänge, bekannte Zeichen, genau ein
   Start, ein Tor, drei Zwerge. Ein Programm muss jedes Level schaffen können, auch auf
   „Knackig“. Bei jeder Änderung einer Karte `rev` erhöhen.
4. **Grafik, Oberfläche, Ton:** `index.html`, `style.css`, `js/render.js` (Kamera,
   Hintergründe in Ebenen), `js/sprites.js` (eigene Pixelfiguren mit Bewegung, siehe
   Grafikstil),
   `js/icons.js`, `js/sound.js` (selbst erzeugte Klänge und eigene Melodien mit WebAudio,
   erst nach der ersten Berührung). Titelbild, Levelauswahl, Pause, Sieg, Mützen,
   Einstellungen.
5. **Zusammenbau und Steuerung:** `js/input.js`, `js/ui.js`, `js/main.js`. Tasten auf dem
   Bildschirm für beide Daumen, mehrere Finger gleichzeitig, Rutschen von links nach
   rechts ohne Absetzen; dazu Tastatur. Pause beim Verlassen des Tabs, Weiterspielen am
   Haltepunkt, `?v=` und Import-Map gegen alten Browser-Cache.

## Prüfpunkte für Thread Q
- Läuft ohne Build-Step; alle Importe relativ mit `.js`.
- Nur eigene Grafiken, Klänge und Level; nichts erinnert an eine bestehende Figur.
- Mechanik übersteht große Zeitsprünge, volle Karten und widersprüchliche Eingaben, und
  niemand bleibt in Wänden stecken oder fällt hindurch.
- Pixel bleiben scharf und gleich groß, auch beim Scrollen und in jeder Bildschirmgröße.
- Steuertasten mindestens 56 × 56 px, übrige Touch-Ziele 44 × 44 px; nichts überdeckt den
  Helden; brauchbar von 360 × 640 bis 932 × 430 px.
- Kein ungewolltes Zoomen, Scrollen oder Textmarkieren beim Spielen.
- Kein Ton vor der ersten Berührung und keiner bei Stummschaltung.
- Leerer oder kaputter Spielstand wird abgefangen.

## Veröffentlichen
In `index.html` alle `?v=…` gemeinsam hochzählen und neue Module in die Import-Map
eintragen.
