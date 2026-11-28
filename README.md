# sqol

Kleiner clientseitiger Fabric-Mod für Hypixel SkyBlock (Minecraft 26.2).
Funktionen: Profit-Tracker für Frozen Corpses und fürs Mining, Mineshaft- und Vanguard-Alarm,
Solver für Fetchur und Puzzler, Forge-Reminder, Timer für die Pickaxe-Fähigkeit, ein Weltall-Himmel,
Armor- und Pet-Changer (nur für dich sichtbar), eine Oberfläche mit Knöpfen und eigenen Farben und
ein Autoupdater. Alle Texte im Spiel sind englisch.

## Bauen

Voraussetzung: **JDK 25** und Internet (der erste Build lädt Minecraft und Fabric).

    # Windows
    gradlew.bat build
    # Linux / macOS
    ./gradlew build

Die fertige Datei liegt danach unter `build/libs/sqol-1.3.jar`.

Ohne eigenes JDK: den Ordner in ein GitHub-Repository hochladen. Der Workflow unter
`.github/workflows/build.yml` baut die Jar, du findest sie im Actions-Lauf unter "Artifacts".

In IntelliJ IDEA: Ordner öffnen, Gradle JVM auf JDK 25 stellen, Task `runClient` startet das Spiel zum Testen.

## Installieren

1. Fabric Loader für 26.2 installieren.
2. Fabric API (Version für 26.2) in den `mods`-Ordner legen.
3. `sqol-1.3.jar` ebenfalls in den `mods`-Ordner legen.

## Benutzen

`/sqol` öffnet die Oberfläche mit den Fenstern "Mining", "Visual" und "General":

* Linksklick auf ein Modul: an/aus
* Rechtsklick auf ein Modul: Einstellungen auf-/zuklappen
* Überschrift ziehen: Fenster verschieben; Rechtsklick darauf: einklappen
* Mausrad: in einem Fenster scrollen, wenn nicht alles hineinpasst

### Voraussetzungen in SkyBlock

| Funktion | Das muss aktiv sein |
| --- | --- |
| Mining-Tracker | Sack-Benachrichtigungen in den SkyBlock-Einstellungen |
| Forge-Reminder | Widget "Forges" in der Tab-Liste (`/widget`) |
| Pickaxe-Timer | Widget "Pickaxe Ability" in der Tab-Liste; ohne Widget nur die Chatmeldungen |
| Vanguard-Alarm | Widget "Frozen Corpses" in der Tab-Liste |

`/sqol status` zeigt, ob der Mod diese Daten empfangen hat.

### Befehle

| Befehl | Wirkung |
| --- | --- |
| `/sqol` | Oberfläche |
| `/sqol help` | Befehlsliste |
| `/sqol alarm` | Oberfläche mit aufgeklapptem Mineshaft-Alarm |
| `/sqol alarm test` | Alarm nach 5 Sekunden, um das Raustabben zu testen |
| `/sqol armor` | Armor-Changer |
| `/sqol pet` | Pet-Changer |
| `/sqol sky` | Weltall-Himmel einstellen |
| `/sqol colors` | Farben der Oberfläche |
| `/sqol update` | jetzt nach einer neuen Version suchen |
| `/sqol profit` | Fenster mit dem Mining-Profit |
| `/sqol forge` | Stand der Forge-Slots |
| `/sqol demo` | Beispiel-Overlays für 30 s (auch im Singleplayer) |
| `/sqol pos` | Bearbeitungsmodus: ziehen zum Verschieben, Ecke unten rechts für die Größe, ESC speichert |
| `/sqol scale <0.5-3>` | Größe des Corpse-Overlays |
| `/sqol toggle` | Corpse-Overlay an/aus |
| `/sqol mining` | Overlays nur in Mining-Gebieten an/aus |
| `/sqol view` | Corpse-Overlay: Session oder Lifetime |
| `/sqol prices` | Instasell/Instabuy oder Sell Offer/Buy Order |
| `/sqol refresh` | Preise neu laden |
| `/sqol status` | Version, Gebiet, Preise, Sack-Meldung, Widgets, Armor- und Pet-Changer, Update |
| `/sqol missing` | Items ohne Preis anzeigen |
| `/sqol reset` | Session zurücksetzen (Corpses und Mining) |
| `/sqol reset total confirm` | alle Corpse- und Mining-Daten löschen |

### Mineshaft-Alarm

Er reagiert auf die Meldung "You found a Glacite Mineshaft portal!", also auf eigene Portale.
Das Fenster wird kurz über alle anderen gelegt und fokussiert. Windows kann den Fokus verweigern,
dann blinkt die Taskleiste.

### Vanguard-Alarm

Steht in einer Mineshaft im Widget "Frozen Corpses" der Eintrag "Vanguard: NOT LOOTED", kommen einmal
pro Mineshaft Meldung und Glockenton, und das Fenster wird nach vorne geholt (abschaltbar).

### Fetchur und Puzzler

* **Fetchur:** Nennt er sein Rätsel im Chat, zeigt der Mod Item und Menge.
* **Puzzler:** Aus den zehn Pfeilen berechnet der Mod den Block und rahmt ihn ein, auch durch Wände
  sichtbar. Die Markierung verschwindet, wenn sich der Block ändert, du die Welt wechselst oder nach
  5 Minuten. Die Welt selbst wird nicht verändert; gehen und abbauen musst du selbst.

### Weltall-Himmel

`/sqol sky` oder `/sqol` → Visual → Space Sky. Standardmäßig aus.

* Vorlagen: Nebula Dream, Deep Space, Milky Way, Synthwave Sunset, Aurora Night, Galaxy Core,
  Crimson Void. Eigene Änderungen bleiben als "Custom" erhalten.
* Farbverlauf mit 2 bis 4 Farben, vier Richtungen und Weichheit.
* Nebel (Stärke, Dichte, Größe, zwei Farben), Sterne, Milchstraße, Funkeln, Sternschnuppen.
* Planeten mit Ringen, Spiralgalaxien, Polarlicht, jeweils mit eigener Farbe.
* Drehung und Tempo, Deckkraft, Sonne und Mond sichtbar oder verdeckt.
* Sichtbar in Gebieten mit Himmel (Oberwelt und End). Die Bilder werden auf deinem Rechner berechnet;
  nach einer Änderung dauert das ein paar Sekunden.

### Mining-Tracker

* Gezählt werden Zugänge in Mining-, Gemstone- und Dwarven-Säcke, solange du in einem
  Mining-Gebiet bist (oder bis 90 s danach), dazu der Loot aus Leichen abzüglich Keys.
* Leichen-Loot, der kurz darauf in einem Sack auftaucht, zählt nur einmal.
* Wird Material aus einem Sack zu einem Enchanted-Item (oder einer höheren Gemstone-Stufe)
  verarbeitet, zählt das Ergebnis nicht noch einmal. Dafür merkt sich der Mod Abgänge 10 Minuten.
  Nebenwirkung: Verkaufst du Rohmaterial, können in dieser Zeit einzelne Enchanted-Drops fehlen.
* Items, die du selbst in die Säcke zurücklegst, zählen mit.
* Die letzten 20 Sack-Meldungen stehen zur Fehlersuche in `config/skyqol/sacks-debug.txt`.
* Items, die nicht in Säcke wandern, und Powder zählen nicht.
* Kürzt Hypixel eine sehr lange Sack-Liste ab, fehlen die abgekürzten Items.

### Forge-Reminder

Der Mod liest die Restzeiten aus dem Tab-Widget und merkt sie sich, auch über einen Neustart.
Die Meldung erscheint nur im Spiel auf SkyBlock. Ohne sichtbares Widget kann sie um bis zu eine
angezeigte Zeiteinheit später kommen. Die Daten gelten für alle Profile gemeinsam.

### Armor-Changer

`/sqol armor`: je Rüstungsteil Farbe (Regler, Hex-Code oder Vorgaben), Material, Besatz,
Besatzfarbe und Glanz; beim Helm zusätzlich ein Kopf-Skin.

* Rein optisch beim eigenen Spieler (Welt und Inventar-Vorschau). Item-Symbole bleiben unverändert,
  und weder Server noch andere Spieler sehen etwas.
* Farben gehen bei jeder Rüstungsart; die Art ändert sich dabei nicht. Leder wird wie beim Färben
  eingefärbt, Metallrüstungen werden dafür beim Zeichnen entfärbt und dann getönt.
* Auch Köpfe lassen sich färben, getragene Skull-Helme genauso wie gewählte Helm-Skins. Dafür lädt der
  Mod die Kopf-Textur einmal von textures.minecraft.net und färbt sie ein; das dauert kurz.
* Die Skin-Auswahl ist ein Raster mit Suchzeile, Filter und Tooltip und enthält nur Helm-Skins und
  Helme. Alternativ eine Textur aus der Zwischenablage einfügen (Base64-Wert, Adresse von
  textures.minecraft.net oder Hash). Animierte Helm-Skins bewegen sich nicht.
* Einstellungen hängen am einzelnen Item (UUID) und bleiben beim Umziehen erhalten.

### Pet-Changer

`/sqol pet`: Pet wählen (oder "Detect nearby pet"), dann ein neues Aussehen aus den Pet-Skins und Pets
und/oder eine Farbe. Die Farbe geht auch auf den eigenen Kopf des Pets ("Original look").

* Rein optisch auf deinem Rechner.
* Pets tragen keinen Namen des Besitzers. Der Mod nimmt deshalb den passenden Pet-Kopf, der dir am
  nächsten ist (höchstens 6 Blöcke). Steht jemand mit demselben Pet dicht bei dir, kann es seines treffen.
* Erkannt werden Köpfe an Armor-Stands und Item-Displays, über ihre Textur oder das Namensschild
  ("[Lv100] Scatha") daneben.
* Klappt das nicht: Pet wählen, "Pick pet head by hand..." und den eigenen Kopf im Raster anklicken.
* "Detect" und "Pick" schreiben nach `config/skyqol/pet-debug.txt`, was in der Nähe ist (nur lokal).
* Animierte Skins werden abgespielt.

### Farben der Oberfläche

`/sqol` → General → Window Colors: Akzentfarbe, Farbe aktiver Module, Hintergrund und Deckkraft.

### Autoupdater

Beim Start fragt der Mod GitHub nach dem neuesten Release von `k1ngtekken420/sqol`. Ist es neuer,
lädt er die Jar, prüft Prüfsumme, Mod-ID und Version und tauscht sie **nach dem Beenden von Minecraft** aus.
Die alte Version liegt danach in `config/skyqol/update/backup/`, das Protokoll in `config/skyqol/update/updater.log`.
Abschalten: `/sqol` → General → Auto Update.

**Neue Version veröffentlichen** (das Repository muss öffentlich sein):

1. Version in `gradle.properties` erhöhen und bauen.
2. Auf GitHub: Releases → "Draft a new release", Tag genau wie die Version (z. B. `v1.3`).
3. `build/libs/sqol-1.3.jar` anhängen und "Publish release" (nicht als Pre-release).

Wer dein GitHub-Konto kontrolliert, kann damit Code auf jeden Rechner mit dem Mod bringen:
Zwei-Faktor-Anmeldung einschalten.

## Wie gerechnet wird

* Profit = Wert aller Items minus Kosten der verbrauchten Keys.
* Preise: Hypixel-Bazaar, sonst Lowest BIN (EliteSkyblock-API), sonst NPC-Preis.
* Bazaar-Steuer und AH-Gebühren sind **nicht** abgezogen.
* Powder und HOTM-XP zählen nicht.
* Hat "Resourceful" den Key gerettet, wird er nicht berechnet.
* Gespeichert werden nur Anzahlen, daher rechnet auch die Lifetime-Ansicht mit heutigen Preisen.

Daten liegen in `config/skyqol/` (`config.json`, `corpses.json`, `mining.json`, `forge.json`, `armor.json`, `pet.json`).
Die Lifetime-Daten gelten für alle SkyBlock-Profile gemeinsam.

## Aufbau

| Pfad (unter `src/main/java/de/skyqol`) | Inhalt |
| --- | --- |
| `SkyQolClient` | Start, Events, Verdrahtung |
| `SkyQolCommands` | Befehle |
| `SkyQolMenu`, `gui/` | Oberfläche mit Modulen |
| `MiningScreen` | Profit-Fenster |
| `armor/`, `mixin/` | Armor-Changer |
| `pet/` | Pet-Changer |
| `solver/` | Fetchur und Puzzler |
| `sky/` | eigener Himmel |
| `skins/` | mitgelieferte Kopf-Texturen |
| `update/` | Autoupdater |
| `AreaDetector` | Gebiet aus der Tab-Liste |
| `corpse/` | Chat-Parser, Daten, Profitrechnung, Overlay-Text |
| `mining/` | Sack-Meldungen und Mining-Profit |
| `forge/` | Forge-Slots und Erinnerung |
| `ability/` | Pickaxe-Fähigkeit |
| `alarm/` | Portal-Erkennung, Töne, Fenster nach vorne |
| `tab/` | Tab-Liste und Widgets lesen |
| `price/` | Preise laden und Item-IDs zuordnen |
| `hud/` | Overlays, Bearbeitungsmodus, Meldungen |
| `config/` | Einstellungen speichern |

## Danksagung

Die Liste der Helm-Skins, Helme und Pets (`assets/skyqol/heads.json`) wurde aus dem
[NotEnoughUpdates-REPO](https://github.com/NotEnoughUpdates/NotEnoughUpdates-REPO) erzeugt
(MIT-Lizenz, Copyright (c) 2020 Moulberry; Lizenztext in `assets/skyqol/heads-LICENSE.txt`).

Chat- und Tab-Formate sowie Spielwerte wurden mit Hilfe von
[SkyHanni](https://github.com/hannibal002/SkyHanni), [Skyblocker](https://github.com/SkyblockerMod/Skyblocker)
und dem Hypixel SkyBlock Wiki nachvollzogen; der Code ist selbst geschrieben.

## Hinweis

Der Mod sendet nichts an den Spielserver und führt keine Aktionen im Spiel aus. Er liest Chat,
Tab-Liste, die eigene Rüstung und Köpfe in der Nähe, ändert deren Darstellung nur lokal und fragt Preise (Hypixel,
EliteSkyblock) sowie Updates (GitHub) ab.
Mods auf Hypixel benutzt du trotzdem auf eigenes Risiko:
https://support.hypixel.net/hc/en-us/articles/6472550754962/
