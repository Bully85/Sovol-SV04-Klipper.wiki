# Installation mit vorkonfiguriertem OS Image
Das Betriebssystem für den Raspberry findet ihr im Verzeichnis "[image Raspberry PI 3_4](https://drive.google.com/drive/folders/1rZepxzwUR5QTXRXcv5EBYin_gFiMcKVD)". 
Dieses wird mit Hilfe des [Raspberry Pi Imagers](https://www.raspberrypi.com/software/) auf die MicroSD-Karte gespielt. 
Achtet darauf gleich eure Wifi-Einstellungen anzupassen (diese findet ihr wenn ihr unten rechts auf das Zahnrad klickt). 
Hier findet ihr eine gute Anleitung dazu [Pi Imager Guide](https://raspberrytips.com/raspberry-pi-imager-guide/).

## Download der Konfigurationsdaten
Ladet bitte die Dateien (Source code (zip)) oder (Source code (tar.gz)) aus dem aktuellen Repository über die **Latest Release** Funktion rechts herunter.

![Download 1](https://github.com/Bully85/Sovol-SV04-Klipper/blob/main/docs/img/download1.png)


![Download 2](https://github.com/Bully85/Sovol-SV04-Klipper/blob/main/docs/img/download2.png)

Extrahiert die Archivdatei dann auf Eurer Workstation / PC.


## Flashen der Firmware
Es gibt 2 Optionen innerhalb dieses Repositorys.
Der Drucker kann mit funktionierendem und aktivierten Display betrieben werden. Er kann aber auch ohne das Display betrieben werden.

### Flashen der Firmware ohne funktionierendes Display

Die "firmware.bin" im Verzeichnis "Firmware bin" kommt auf die (große)SD-Karte und wird mit ausgestecktem original Display (wird vorerst nicht mehr benötigt, da es nicht mehr funktioniert) auf den Drucker geflasht. 
Nach erfolgreichem flashen geht es weiter mit "Transferieren der Konfig-Files"

### oder flashen der Firmware mit aktiviertem Display

Als erstes wird der Drucker mit der "firmware.bin" aus dem Verzeichnis "Firmware bin" geflashed. Dazu die Datei auf die (große) SD kopieren und mit ausgestecktem Display flashen.
Damit das Display mit Klipper funktioniert, muss auch das Display geflashed werden. Dazu muss das Display vom Drucker demontiert werden.

- Bereitet eine microSD Karte vor. Formatiert die Karte mit dem **FAT32 Filesystem** und einer Sektor Größe von **4096 bytes**. Diese Parameter sind wichtig. Ansonsten kann der Flash-Prozess fehlschlagen.
- Ladet den Display Code über den grünen Knopf "Code" als "Download as ZIP-File" von [Bully85/DGUS-SV04 repository](https://github.com/Bully85/DGUS-SV04/tree/master) auf Eurenen PC / Workstation.
- Extrahiert den Ordner **DWIN_SET** aus dem Ordner **\DGUS-SV04-master\project** der Zip-Datei auf die vorher vorbereitete microSD-Karte. **DWIN_SET** muss sich dabei auf der obersten Ebene des Dateisystems der Karte befinden und alle Dateien beinhalten.
- Werft die Karte sicher aus und entnehmt sie dem Karenleser.
- Schaltet nun den Drucker aus und entfernt ALLLE Kabel. Also Strom und auch das USB-Kabel zum MiniPC/Raspi.
- Baut das Display vom Drucker ab und entfernt die hintere Abdeckung des Displays. Dort befindet sich der Kartenleser.
- Setzt die microSD-Karte in den Kartenleser. Steckt auch das Kabel vom Display zum Drucker wieder an, falls es entfernt worden ist. Lasst das USB-Kabel zum MicroPC abgezogen.
- Schaltet den Drucker ein.
- Nach wenigen Sekunden startet der Flash-Vorgang. Das Display ändert die Farbe auf blau. Schaltet den Drucker während dieses Vorganges auf keinen Fall aus.
- Wenn der Flash-Vorgang beendet ist, zeigt das Display eine **END MESSAGE** und eine Zusammenfassung des Flash-Vorganges am oberen Display an. Jetzt kann der Drucker ausgeschaltet werden.
- Entfernt die microSD Karte nun und baut das Display wieder an.
- Ein gutes Video des Flash-Prozesses gibt es auf [Youtube](https://www.youtube.com/watch?v=R-G8LymhiGI&t=2s). Bitte verwendet auf keinen Fall die im Video gezeigten Dateien. Schaut Euch nur den Vorgang an.


# Transferieren der Konfig-Files
Die Konfigurationsfiles müssen nun auf den MiniPC übertragen werden.
- Kopiert die Dateien aus **Config/Sv04-works-with-origin-Klipper** wenn das Display **nicht** benutzt wird.
- **ODER** kopiert die Dateien aus **Config/SV04-with-display** wenn das Display zuvor **geflashed** wurde.

Die Dateien müssen in das Verzeichnis Eurer Klipper Instanz kopiert werden. Standard ist "printer_data". Sollte dies bei Euch anders sein, müsst ihr die Pfade Eurer config und .sh Dateien anpassen.

Der einfachste Weg die Dateien zu transferieren ist mit einem SFTP oder SCP Programm. FileZilla oder WinSCP funktionieren gut. Es ist aber auch möglich, die "Upload File" Funktion des Web-Interfaces Eurer neuen Mainsail Instanz zu benutzen. Ihr kommt mit http://*ip-deiner-instanz*/config auf die Oberfläche.
- Der Hostname ist der Name den ihr in den WiFi Einstellungen im Pi Imager angegeben habt.
- Die IP Adresse findet ihr auf Eurem Router
