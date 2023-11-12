# Weitere Schritte nach der Installation


Nach der erfolgreichen Installation und dem Flashen Eures Druckers, sind weitere, Klipper spezifische Schritte, zu erledigen.
Du musst die spezifischen Konfigurationen und Einstellungen für Deinen Drucker vornehmen.

Hauptsächlich sind dies:

- Kalibrieren der Temperatur Einstellungen (PID Einstellungen) für die Extruder und das Heizbett.
- Kalibrieren der E-Steps der Stepper Motoren
- Kalibrieren des Touch Sensors
- Ermitteln und einstellen der Resonanzwerte
- "Pressure Advance" und Flow Werte ermitteln und einstellen
- Einstellen der X, Y und Z- Offsets der Extruder
- ...

Die meisten dieser Schritte werden auf der Klipper Homepage detailliert erläutert [Klipper Homepage](https://www.klipper3d.org/)
Die meisten Einstellungen werden in der _printer.cfg_ Datei vorgenommen. Diese enthält weiter Kommentare.

## Prüfe die korrekte Einstellung für die Z-Tilt Funktion.

Solltest Du Probleme mit der Z-Tilt Funktion haben, sind die Maschinen Einstellungen in der _printer.cfg_ für Deinen Drucker nicht korrekt.
In diesem Fall müssen die Einstellungen vom STM32 auf die GD32 Version bzw. anders herum geändert werden. 
Hintergrund: die Drucker werden mit verschieden Chips ausgeliefert, welche unterschiedliche Konfigurationen benötigen.

## Nicht vergessen: Die Startcodes in Deiner Slicer Software anpassen.

Außerdem ist es sehr wichtig, die Start Codes in Eurer Slicer Software anzupassen. Bitte schaut dazu in die **Cura Profile** oder **Prusaslicer Profile** Verzeichnisse.
Bitte beachtet, das derzeit nur Cura bis Version <= 5.2 unterstützt wird. Bei höheren Versionen kommt es derzeit noch zu Problemen mit Copy, Mirror und Dual Modus.
