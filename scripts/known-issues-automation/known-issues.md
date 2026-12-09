---
helpx_url: "https://helpx.adobe.com/de/substance-3d-painter/release-notes/know-issues.html"
breadcrumb-title: ""
description: Informieren Sie sich über bekannte Probleme bei Substance 3D Painter , um über die aktuellen Einschränkungen und Problemumgehungen in der neuesten Version auf dem Laufenden zu bleiben.
helpx_creative_field: ""
helpx_description: Substance 3D Painter
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Bekannte Probleme
user-guide-description: ""
user-guide-title: ""
source-git-commit: b3f1628354631ca5297217cac7895b242f8b9392
workflow-type: tm+mt
source-wordcount: '1010'
ht-degree: 0%
---

# Bekannte Probleme

Auf dieser Seite werden alle aktiven bekannten Probleme in Version 12.2.0 von Substance 3D Painter aufgeführt:

* `[Baking]` Falsche AO bei einfachen Würfeln
* `[Baking]` Die Interpretation des Namensuffixes stimmt nicht überein.
* `[Baking]` UV-Nähte werden nach dem erneuten Importieren von Mes nicht angezeigt
* `[Baking]` Raster-ähnliche Artefakte mit einigen Einstellungen
* `[Baking]` Käfig-Geometrielöcher beim Malen auf einer UV-Insel
* Käfig &quot;`[Baking]`&quot; verschwindet beim Wechsel vom Malen-Käfig- zum Automatikmodus

* `[Engine]` Fehler bei der Verwendung von Intelligenten Materialien, wenn der Textursatz keine Kachel 1001 hat
* `[Engine]` Malen mit dem Klon-Werkzeug in normalen Kanalverschiebungsfarben falsch
* `[Engine]`-Geometriemaske zeigt Artefakte an UV-Rändern mit instanzierten Ebenen.
* `[Engine]` GPU-Gerät verloren, wenn bestimmte Ebenenstapel neu berechnet werden
* `[Engine]` Farbprobleme mit Benutzerkanälen, die in benutzerdefinierten Filtern mit Ankerpunkt verwendet werden

* `[Substance]` Mehrere Rechtschreibfehler in Ressourcen
* `[Substance]` Bedingung für leere Leerraumunterbrechungen für Sichtbarkeit
* Das Laden von `[Substance]`-Vorgaben für einige Materialien dauert zu lange
* `[Substance]` Ressource mit gemischten Verwendungen kann nicht importiert werden.

* `[Color Management]` Inkompatible Bindungen mit Generator werden nicht in der Maske verwendet
* `[Color Management]` Filterausgabe wird nicht ordnungsgemäß berücksichtigt.
* `[Color Management]` HDR. Farbraumkonvertierungen mit ACE unter Linux erzeugen eingeklemmte Farben

* `[Mac]` `[OpenPBR]` Texturen-Artefakte im Viewport mit bestimmten Werten für den Radius des Untergrunds
* `[Mac]` `[Baking]` Leistungsproblem beim Baking im Viewport mit dem Käfig-Malen
* `[Mac]` Mipmap-Vorurteile aus Textur-Filterungen in den Anzeigeeinstellungen haben keine Auswirkungen.

* `[Shelf]` Ressourcen erhalten die falsche Verwendung, wenn sie in einen Ordner mit einem bestimmten Namen platziert werden
* `[Shelf]` `[Substance]` Benutzerdaten werden für die Generierung von Regal-Miniaturansichten nicht berücksichtigt

* `[Shader]` Parameter &quot;Kamera_vp_matrix_inverse&quot; wird nicht erkannt.
* Der `[Shader]`-Benutzerkanal 0 kann immer nicht als sRGB mit einem bestimmten Shader gelesen werden.

* `[Scripting]` `[Javascript]` Tippfehler &quot;deaktiviert&quot; beim Angeben des Dithering-Parameters in Exportfunktionen
* `[Scripting]` `[Python]` Verschiedene Tippfehler im Modul substance_painter.project

* `[Export]` GLTF-Exporte in der falschen Größe
* `[Export]` Sbsar aus einem Projekt mit OpenPBR-End-up mit ASM-Verwendung exportiert

* `[Path]` Height-Überblendung vieler Pfade kann Artefakte verursachen
* `[Path]` Problem mit der Sichtbarkeit der blauen Quadrate

* Das in der Grundfarbe-Ansicht gespeicherte Projekt &quot;`[Single Channel View]`&quot; sieht nach dem Versionsupdate von Painter dunkler aus
* Das in der Grundfarbe-Ansicht gespeicherte Projekt &quot;`[Single Channel View]`&quot; sieht nach dem Versionsupdate von Painter dunkler aus

* `[Viewport]` Cursor-Verzögerung am unteren Rand des Viewports im Baking-Modus
* `[Viewport]` Das Ziehen der Polygonfüllauswahl von einem Fenster in ein anderes kann zu Verzögerungen beim Viewport führen

* `[Python]` Einige veraltete Funktionen lösen eine Warnung aus, sagen aber nicht, wer sie sind
* `[Python]` `[Documentation]` Falsche Kanalnamen in der OpenPBR11-Klasse

* `[gltf]` Dateien, die über Babylon Exporter exportiert wurden, können nicht geöffnet werden
* `[Displacement]` Störung beim Malen
* `[Polygon Fill Tool]` Falsche Auswahl mit Symmetrie
* `[2D view]` Striche werden beim Malen manchmal nicht angezeigt
* `[Console]` Symbole, die mit dem Tastaturbefehl verknüpft sind, können nicht geschrieben werden.
* `[LOG]` Fehlermeldung ist falsch, wenn der Export fehlschlägt
* `[3D View]` Schablone funktioniert nicht bei duplizierten Objekten
* `[Resource updater]` Verschiedene Ressourcen im Regal mit demselben Namen werden als eine Ressource gelesen.
* `[Sample]` Fehlerhafte Kamera im Vorschaubeispiel
* `[Instancing]` `[Projection]` Wenn Sie eine Instanz in einem planaren Projekt auswählen, wird ein anderes planares Projekt auf einem anderen Textursatz ausgewählt.
* `[Slider]` Numerische Eingaben werden deaktiviert, wenn der Cursor das Fenster verlässt
* `[Anchor point]` Fehlerhafte Verweise beim Kopieren und Einfügen von Maskeninhalten
* `[Mesh export]` Die Namen neuer Textursatz werden nicht berücksichtigt.
* `[Anchor Points]` Falsche Farbe bei Verwendung im Generator
* `[Bakers]` ID-Map-Baker berücksichtigt kein physisches Material der 3ds Max 2021-Version
* `[UV Tiles]` Keine Fehlermeldung beim Überlappen von UV-Leerzeichen mit einem bestimmten Mesh
* `[GLTF]` `[Crash]` Das Erstellen eines Projekts mit einer komprimierten GLTF-Datei verursacht einen Absturz
* `[UV Tile sequence]` Positionszuordnungen werden nicht korrekt importiert
* Die `[UVTiles]`-Height-Kombinationsmaske wird nicht mit der UV-Kachel aktualisiert.
* `[Import]` Die OBJ-Datei mit &quot;nan&quot;-Werten kann nicht importiert werden.
* Der Name &quot;`[Texture Set]`&quot; kann leer sein.
* `[Layer stack]` In Maske kopieren wechselt zu Materialmodi
* `[UI]` Tippfehler in den Einstellungen der Pinselerstellung
* `[Texture Set Settings]` Falscher Name der Shader-Instanz nach einer Umbenennung
* `[Blending]` Farbe und Sättigungsmischmodus ändern auch die Helligkeit.
* `[Librairies]` Breite der gespeicherten Suchen und Filter nach Pfadfenstern, die bei Änderung nicht gespeichert wurden
* `[Geometry mask]` Problem beim erneuten Importieren von Mesh und instanzierter Ebene
* `[Color management]` Farbraum nicht gefunden, wenn Kachel 1001 fehlt
* `[Export mesh]` Versatz wurde nicht mit eingerichteten bestimmten UV-Kacheln exportiert.
* `[RedHat]` Probleme mit der Farbauswahl
* `[Regression]` `[UI]` Das Kontextmenü ist auf dem HD-Bildschirm zu klein.
* `[Resources]` importierte Mesh-Map werden von der automatischen Aktualisierung ignoriert.
* `[User Channels]` Vorschau des Farbmischraums ist falsch
* Die Geometrieauswahl &quot;`[Mask]`&quot; ist nach dem Wechsel in den Baking-Modus noch aktiv.
* `[Sonoma]` Symbole werden nicht in Menüs angezeigt
* `[USD]` Falsche Benutzerzuweisung in einigen Fällen
* `[Polygon Fill]` Durch Ändern des Farbraums der Grundfarbe wird die Farbauswahl nicht aktualisiert
* `[UV Padding]` Artefakte beim Hochskalieren der Textur von 4K auf 8K beim Export
* `[FBX]` Größenprobleme
* `[Texture set list]` UV-Kacheln können gleichzeitig mit einem Textursatz ausgewählt werden.
* `[Paint Properties]` Durch Rechtsklick im Fenster mit den Malen-Eigenschaften wird das Popup-Menü für die Vorgabe nicht geöffnet
* Das Popup &quot;Speichern&quot; (`[Project]`) wird beim Schließen angezeigt, auch wenn das Projekt nicht geändert wurde.
* `[Library]` Painter kann beim Generieren von Miniaturansichten von Umgebungs-Map hängen bleiben
* `[Windows]` `[Nvidia]` Die Generierung von Pinsel- und Material-Vorschauen kann zu einem TDR führen.
* `[Mesh import]` Falsche Bitangenten werden nicht identifiziert.
* Nicht quadratische Ressourcen werden gedehnt, wenn sie in den Steckplätzen des Pinselkanals verwendet werden
* Substanz konnte nicht decodiert werden
* Nicht perfekt überlagerte UVs können Artefakte erzeugen
* Ungültige Mesh-Normalwerte mit einigen fbx
* Ansicht wird nicht aktualisiert, wenn der Kanal geändert wird, der von einer Ebene betroffen ist
* Projekte mit einem Textursatz werden im Grundfarbe-Solomodus erneut geöffnet
* Die Benutzeroberfläche der Kanalschaltfläche in den Material-/Malen-Eigenschaften kann unterbrochen werden.
* Die Reihenfolge der Kanäle in den Eigenschaften kann unterbrochen werden.
* Konturen in L16F und RBG16F können Artefakte anzeigen
* Das Verhalten der Schaltfläche &quot;Wiederherstellen&quot; interagiert nicht mit dem Sperrschlüssel in den Einstellungen der Kamera
* Beim Exportieren in Photoshop wird die Auswahl von Geometriemasken ignoriert.
* Die Steigung des Weichzeichners und der Verkrümmungsfilter hängen von der Auflösung des Textursatzes ab
* Karten ohne Namen werden außerhalb des Exportordners erstellt
* Schablone wird beim Ändern der Pinselvorgabe nicht aktualisiert
* Problem mit der Transparenz auf PSD von Dateien
* Pinselparameter, die von der kontextabhängigen Symbolleiste geändert werden, werden im Verlauf nicht angezeigt
* Exportvorgaben können nicht umbenannt oder gelöscht werden, wenn Sie sie in dieser Sitzung bereits gelöscht und neu erstellt haben
* Kanalzuordnung funktioniert in einigen Fällen nicht für die Vorschau des Projektion-Tools
* Wenn die Auflösung des Textursatzes bei umfangreichen Projekten von 2.000 auf 4.000 erhöht wird, gehen die Kanalinformationen verloren.

## Stabilität

* `[Crash]` Das Klicken auf die Liste der Textursatz nach der fehlgeschlagenen Projekterstellung verursacht einen Absturz
* Absturz &quot;`[Crash]` Kritischer Fehler&quot;, wenn dasselbe Projekt zweimal geöffnet ist
* `[Crash]` &quot;Mesh exportieren&quot; auswählen, wenn der Mesh nicht geladen werden konnte
* `[Crash]` Klicken auf &quot;Malen beginnen&quot;, nachdem versucht wurde, ein altes Projekt zu öffnen
* `[Crash]` Absturz beim Erstellen sehr langer Texte im Menüband.
* `[Crash]` Rückkehr zum Malmodus nach Geräteverlust im Baking
* `[Crash]` Beenden Sie Painter nach dem Abbrechen des Kartenexports
* `[Crash]` Das Exportieren von Mesh mit einigen Sonderzeichen im Namen der Kamera kann zu einem Absturz führen
* `[Crash]` Mesh nach dem Kopieren des Inhalts erneut importieren
