# Installation auf einem Raspberry Pi

## Das Basis-Betriebssystem

Als Betriebssystem für diese Anleitung wird Raspberry Pi OS verwendet. Zum Zeitpunkt des Schreibens dieser Anleitung war auf der Webseite https://www.raspberrypi.org/software/operating-systems/ die aktuelle Version 2021-05-07 veröffentlicht. Diese Anleitung kann auch mit neueren Versionen funktionieren, je nachdem, wie viel im Unterbau des Betriebssystems in der Zwischenzeit verändert wurde.

Das SD-Karten-Abbild wurde von der Webseite heruntergeladen, entpackt und gemäß der Anleitung unter https://www.raspberrypi.org/software/ auf eine SD-Karte mit mindestens 8 Gigabyte Speicher geschrieben. Auch wenn es so scheint, als könnte das Abbild auf eine SD-Karte mit 4 Gigabyte Kapazität passen, schlägt der Kopiervorgang aber kurz vor Ende fehl.

Beim ersten Booten wird das Raspbian einmal neustarten, weil es das ca. 4 Gigabyte große Abbild auf die komplette Größe der SD-Karte anpasst.

## Aktivieren von SSH und serieller Schnittstelle

Ab Werk ist der SSH-Zugang deaktiviert und die serielle Schnittstelle auf dem GPIO-Header von einer Boot-Konsole belegt. Mit Hilfe des Tools `raspi-config` können diese beiden Eigenschaften geändert werden.

Dazu muss man in einem Terminal den Befehl

```
sudo raspi-config
```

aufrufen und über das nun angezeigt Menü die entsprechenden Einstellungen vornehmen. Die Cursor-Tasten nach oben und unten können für die Navigation innerhalb der Auswahlliste benutzt werden. Die Cursor-Tasten links und rechts dienen zum Wechsel zwischen den Schaltflächen im aktiven Fenter. Die Return-Taste wählt die Zeile oder Schaltfläche aus, die gerade blau hinterlegt ist.

### SSH

Unter `Interfacing Options` gibt es den Punkt `SSH`. Wird dieser Punkt ausgewählt, erscheint ein Dialogfenster mit der Frage `Would you like the SSH server to be enabled?`. Diese Frage sollte man mit `Yes` beantworten. Nach kurzer Zeit erscheint die Meldung `The SSH server is enabled`. Durch Auswahl von `OK` gelangt man wieder in das Hauptmenü.

### Serielle Schnittstelle

Ebenfalls unter `Interfacing Options` gibt es den Punkt `Serial`. Wird dieser Punkt ausgewählt, erscheint eine Folge von Dialogfenstern. Das erste fragt `Would you like a login shell to be accessible over serial?` und sollte mit `No` beantwortet werden. Das zweite fragt `Would you like the serial port hardware to be enabled?`. Dieses sollte mit `Yes` beantwortet werden. Danach erscheint ein Fenster, das meldet, dass die gewünschten Schritte durchgeführt wurde. Durch Auswahl von `OK` gelangt man in das Hauptmenü zurück.

Mit Hilfe der Cursor-Taste nach rechts kann die Schaltfläche `Finish` ausgewählt werden, um das Programm zu verlassen.

Die durchgeführten Änderungen an der seriellen Schnittstelle werden erst nach einem Neustart des Pis aktiv, der im Terminal mit dem Befehl

```
sudo reboot
```

ausgelöst werden kann.

## Installation und Konfiguration der Datenbank

Die MySQL-kompatible Datenbank "MariaDB" gehört nicht zum Standardinstallationsumfang von Raspbian und muss manuell nachinstalliert werden.

Dafür führt man im Terminal zuerst den Befehl

```
sudo apt-get update
```

aus, um die betriebssystem-interne Liste der installierbaren Pakete zu aktualisieren.

Danach kann man mit dem Befehl

```
sudo apt-get install mariadb-server
```

die Installation des MariaDB-Servers beginnen.

Während der Installation wird man gebeten, der Passwort des Datenbank-Benutzers "root" anzugeben.

Nachdem der Datenbankserver installiert ist, kann man mit dem mysql-Kommandozeilenwerkzeug die weiteren Schriite durchführen. Wenn man bei der Installation des Datenbankservers ein Passwort für den Datenbank-Benutzer "root" angegeben hat, muss man das Werkzeug mit dem Parameter -p starten:

```
mysql -u root -p
```

Nach Aufruf des Befehls muss dann das Passwort eingegeben werden. Wenn man das Passwort nicht gesetzt hat, kann der Parameter -p weggelassen werden.

Wenn man das mysql-Kommandozeilenwerkzeug gestartet hat, kann man im nächsten Schritt die Datenbank erzeugen, in der die Daten gespeichert werden sollen.

Das geht über den Befehl

```
CREATE DATABASE heizungdb;
```

Zusätzlich sollte man noch einen Datenbank-Benutzer speziell für den Zugriff auf diese Datenbank erstellen, um nicht immer mit dem "root"-Benutzer arbeiten zu müssen:

```
GRANT ALL PRIVILEGES ON heizungdb.* TO 'heizunguser'@'localhost' IDENTIFIED BY 'heizungpasswort';
```

Um die neue Datenbank und ihren Benutzer zu testen, kann man mit dem exit-Befehl das mysql-Kommandozeilenwerkzeug verlassen und es mit den neuen Zugangsdaten wieder aufrufen

```
mysql -u heizunguser -p heizungdb
```

Nach der Abfrage des Passworts muss man jetzt noch die Tabelle in der Datenbank erzeugen, in der die Daten gespeichert werden sollen. Dabei gibt es ein paar Dinge, auf die geachtet werden müssen:

Der Name der Tabelle sollte data sein, weil dieser Name fest in dem Tool hinterlegt ist, das die VBus-Daten später dort einträgt. Wenn ein anderer Tabellenname gewählt wird, muss dieser auch entsprechend in dem Tool geändert werden.

Die Tabelle muss eine Primärschlüssel-Spalte mit dem Namen id und eine Zeitstempel-Spalte mit dem Namen timestamp enthalten.

In der Tabelle muss für jeden Wert, der später aus den VBus-Daten in die Tabelle geschrieben werden soll, eine Spalte vom Typ double erzeugt werden.

Der SQL-Befehl für die Erstellung einer Tabelle, in der zwei Temperaturen und zwei Relais-Betriebsstunden-Werte pro Aufzeichnungsintervall gespeichert werden sollen, würde wie folgt aussehen:

```
CREATE TABLE `data` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `timestamp` datetime DEFAULT NULL,
  `temp_sp_1` double DEFAULT NULL,
  `temp_sp_2` double DEFAULT NULL,
  `betrieb_relais_1` double DEFAULT NULL,
  `betrieb_relais_2` double DEFAULT NULL,
  PRIMARY KEY (`id`)
);
```

Damit sind die Datenbank-Vorbereitungen abgeschlossen, das Kommandozeilenwerkzeug kann wieder mit dem exit Befehl verlassen werden.

## Installation der Rust-Toolchain

Das Tool zum Empfangen von VBus-Daten und Speicherung in die Datenbank ist in der Programmiersprache Rust geschrieben. Um den Quellcode des Tools in eine vom Raspberry ausführbare Form zu übersetzen, muss der Rust-Compiler und die passende Standardbibliothek installiert werden. Zusammengefasst werden diese häufig "Toolchain" genannt.

Die Installation der aktuellen Rust-Toolchain ist auf der Webseite https://www.rust-lang.org/learn/get-started beschrieben.

In einem Terminal muss lediglich die Zeile

```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

ausgeführt werden. Diese Befehlsfolge lädt ein Installationsskript herunter und führt es aus. Das Skript wird dann zuerst das Hilfprogramm `rustup` installieren und dann anbieten, die aktuelle Rust-Toolchain für den Raspberry zu installieren. Das kann man durch Eingabe von 1 für `Proceed with installation` bestätigen.

Nachdem die Einzelkomponenten der Toolchain heruntergeladen und installiert wurden, kann man das Ergebnis durch Eingabe des Befehls

```
rustc --version
```

kontrollieren. Die Ausgabe sollte (abhängig von der wirklich installierten Version) in etwa so aussehen:

```
rustc 1.55.0 (c8dfcfe04 2021-09-06)
```

## Herunterladen und Bauen des Tools

Der Quellcode für das VBus-Datenlogging-Tool ist auf der Entwicklerplatform GitHub verfügbar:

```
git clone https://github.com/danielwippermann/rpi-vbus-logger.rs
cd rpi-vbus-logger.rs
cargo build
```

Dieser Vorgang kann je nach Raspberry-Modell und Internetverbindung mehrere Stunden dauern.

Wenn der Vorgang abgeschlossen ist, sollte im Terminal etwas stehen wie:

```
Finished dev [unoptimized + debuginfo] target(s) in 4195.72 secs
```

## Konfiguration und Start des Tools

Die Informationen zur Konfiguration des Tools und den Ausgaben beim Start befinden sich in der README-de.md im Verzeichnis des Tools.

Das beim aktuellen Raspbian Jessie der Pfad zur seriellen Schnittstelle vereinheitlicht wurde, kann in der Sektion [[serial]] für den Wert path einfach "/dev/serial0" angegeben werden.
