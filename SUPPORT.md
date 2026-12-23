# Hilfe & Support

Kontakt: [emma@onlinemailservice.org](mailto:emma@onlinemailservice.org). Fehler oder Vorschläge kannst du über die [GitHub-Issues](https://github.com/maxmax404/EMMA-Datenspeicher/issues) melden. Bitte niemals Kennwörter, echte Serveradressen, persönliche Fotos, VPN-Konfigurationen oder Diagnoseprotokolle mit privaten Daten öffentlich teilen.

## 1. Einrichtung

Öffne **Einstellungen** und lege ein Profil an. Das Fotoupload-Ziel und die Dokumentenfreigabe sind getrennte Einstellungen. Gib die SMB-Adresse, Freigabe und Zugangsdaten deines NAS ein. Beispiel: `smb://192.0.2.10/Bilder` und `smb://192.0.2.10/Dokumente`. Diese Adressen sind reine Dokumentationsbeispiele; sie müssen durch deine eigenen Ziele ersetzt werden. Prüfe beide Ziele im Heimnetz. Alternativ kannst du einen Ordner über die iOS-Dateien-Auswahl verwenden.

## 2. VPN unterwegs

Installiere WireGuard und importiere deine eigene Tunnelkonfiguration. Erstelle in Apple **Kurzbefehle** einen Kurzbefehl mit der Aktion „VPN festlegen“ zum Aktivieren des gewünschten Tunnels; optional einen zweiten zum Deaktivieren. Trage beide Namen im Profil ein. Je nach Systemeinstellung kann iOS eine Bestätigung verlangen. EMMA kann bei nicht erreichbarem NAS den eingerichteten Kurzbefehl starten. Prüfe, dass der VPN-Tunnel das NAS-Netz routet. Ein optionaler Heimnetzbereich hilft bei der Erkennung. SMB sollte nicht direkt aus dem Internet erreichbar sein; nutze dafür VPN.

## 3. Fotos und Videos hochladen

Wähle in **Fotos** den gewünschten Monat, tippe auf den Upload-Pfeil und erlaube den Fotomediathekzugriff. Unterhalb des gewählten Fotoziels legt EMMA Jahres- und Monatsordner an, etwa `Bilder 2026/2026-12`. Die Monatsprüfung zeigt, was für diesen Monat zur Übertragung bereitsteht. Die Option zum neuesten Aufnahmemonat wechselt zum jüngsten Monat mit Aufnahmen auf dem Gerät. Originale werden hochgeladen; vorhandene Dateien werden nicht einfach überschrieben. Die iOS-Fotomediathek bleibt unverändert. Lass die App während eines längeren Transfers geöffnet.

## 4. Mediathek ansehen

Wähle Monat und Jahr über den Titel. Ziehe mit zwei Fingern das Raster größer oder kleiner; horizontaler Wisch wechselt den Monat, Ziehen nach unten aktualisiert die Liste. Tippe auf eine Aufnahme, wische zwischen Bildern oder nutze den Filmstreifen. Tippen blendet die Bedienelemente ein oder aus. Bilder lassen sich teilen und bearbeiten; Bearbeitungen werden als neue JPEG-Datei gespeichert.

## 5. Video ruckelt oder startet langsam

Die Wiedergabe hängt von Server, Netzwerk, Codec und Gerät ab. Mit **Lokal ansehen** kannst du ein Video vor der Wiedergabe herunterladen. Das Original bleibt auf dem NAS. Achte auf ausreichend freien Gerätespeicher.

## 6. Dateien

Öffne deine konfigurierte Dokumentenfreigabe im Tab **Dateien**. Ordner lassen sich öffnen; Dateien können in der Vorschau betrachtet, importiert oder geteilt werden. Langes Drücken öffnet die Dateiaktionen; über **Auswählen** sind Mehrfachaktionen möglich. Kopieren und Verschieben benötigen Schreibrechte am Ziel. Ordner können rekursiv gelöscht werden. Prüfe jede Löschbestätigung sorgfältig: Das Löschen im NAS kann endgültig sein. Dasselbe gilt für den roten Papierkorb in der Medienansicht.

## 7. Offline, Cache und Profile

Vorschaubilder und Monatslisten werden innerhalb des einstellbaren Cache-Limits lokal gehalten. Originale benötigen meist eine Verbindung. In Einstellungen lässt sich der Fotocache leeren und ein Profil entfernen. Dies löscht keine NAS-Dateien.

## 8. Verbindung schlägt fehl

- Prüfe, ob das NAS läuft und SMB aktiviert ist. Geräte und Freigabe müssen erreichbar sein.
- Prüfe lokale Netzwerkberechtigung, Benutzername, Passwort, Freigabename sowie Lese- und Schreibberechtigungen separat.
- Falls die Serverkennung abweicht, überprüfe das Netz und richte das Ziel erneut ein. Unbekannte Server nicht unbedacht bestätigen.
- Unterwegs: Prüfe in WireGuard, ob dein Tunnel verbunden ist und die richtige Route enthält.
- Wenn ein Video einen Fehler zeigt, versuche die lokale Wiedergabe. Bei weiterhin auftretendem Fehler nenne im Support Gerät, iOS-Version, App-Version und Dateiformat.

## 9. Ohne NAS ausprobieren

Unter Einstellungen kann das **Beispielprofil** angelegt werden. Seine Fotos, das Beispielvideo und die Dokumente liegen lokal; du brauchst dafür keinen Server, kein Konto und kein VPN.

## 10. Mac

Die VPN-Verwaltung läuft in der Menüleiste. Unter Bearbeiten kannst du Profile und installierte WireGuard-/eduVPN-Verbindungen auswählen, optional SMB- oder VNC-Adressen eintragen und den Start bei Anmeldung konfigurieren. Ein leeres Ziel bedeutet VPN-only. Finder bzw. Bildschirmfreigabe übernehmen die Verbindung. Verwende keine eingebetteten Kennwörter in URLs.

[Datenschutz](PRIVACY.md) · [Projektübersicht](README.md)
