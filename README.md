# Urzeit-Arena 3D

Rundenbasiertes 3D-Kampfspiel im Browser: Saurier, Eiszeit-Riesen, Meeresräuber und Flugsaurier treten gegeneinander an. Inspiriert von den Stop-Motion-Kämpfen aus „The Lost World“ (1925) – jede Runde wird als animierter Zusammenstoß gezeigt.

**Spielen:** https://vgreven-prog.github.io/uhrzeit-arena/

## Als App installieren
- **Android (Chrome):** Seite öffnen → Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“
- **ChromeOS / Chrome am PC:** Seite öffnen → Installieren-Symbol rechts in der Adressleiste (oder Menü ⋮ → „Streamen, speichern und teilen“ → „Seite als App installieren“)

Danach startet das Spiel als eigene App im Vollbild und läuft auch offline. Updates werden automatisch geladen; erscheint „Neue Version verfügbar“, einfach auf „Neu laden“ tippen.

## Spielprinzip
- Beide wählen geheim eine Aktion: **Angriff** schlägt **Packen**, **Packen** schlägt **Abwehr**, **Abwehr** kontert **Angriff**.
- **Brüllen** gibt Ausdauer, volle **Wut** schaltet den Spezialangriff frei.
- Gegen die KI (sie erkennt Muster) oder zu zweit an einem Gerät mit Sichtschutz.

## Tiere (29)
- **Land:** T-Rex, Triceratops, Ankylosaurus, Stegosaurus, Spinosaurus, Raptoren-Rudel, Pachycephalosaurus, Therizinosaurus, Carnotaurus, Parasaurolophus, Brachiosaurus, Giganotosaurus, Dilophosaurus, Titanoboa, Terrorvogel
- **Eiszeit:** Mammut, Säbelzahntiger, Wollnashorn, Höhlenbär
- **Wasser:** Mosasaurus, Plesiosaurus, Megalodon, Dunkleosteus, Archelon, Deinosuchus
- **Luft:** Pteranodon, Quetzalcoatlus, Dimorphodon, Hatzegopteryx

Jedes Tier hat eine eigene Fähigkeit (z. B. Blutung, Umschlingen, Betäubung, Todesrolle, Anlauf). Die Arena wählt sich nach der Paarung: Vulkan, Tundra, Küste, Ozean oder Felsen über den Wolken.

## Technik
- Eine HTML-Datei mit [Three.js](https://threejs.org/) r128 (lokal unter `vendor/`, MIT-Lizenz)
- Alle Tiere prozedural aus Querschnitten gebaut, Skelett-Animation, Low-Poly-Stil
- Klänge komplett im Browser erzeugt (Web Audio), keine Audiodateien
- Grafikstufen bis Ultra, Handy-Layout für Hoch- und Querformat
- Installierbare Web-App (PWA) mit Offline-Speicher (`sw.js`, `manifest.webmanifest`)

## Update veröffentlichen
1. `index.html` ersetzen
2. In `sw.js` die `VERSION` hochzählen (z. B. `urzeit-arena-v2`)
3. Committen – GitHub Pages veröffentlicht automatisch

Entstanden mit Claude (Anthropic) als Hackathon-Projekt, Dezember 2026.
