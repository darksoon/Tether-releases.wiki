# Verbindungsarten

Beim Anlegen wählst du oben die Art. Alle Arten liegen in derselben Liste, in denselben Ordnern.

## SSH
Eigenes Terminal mit Dateimanager (SFTP), Jump-Hosts, Port-Weiterleitungen, Makros und Snippets.

- Anmeldung per Passwort, Schlüssel (OpenSSH oder PuTTY `.ppk`), Agent oder Passbolt-Eintrag.
- **Jump-Host:** unter „Erweitert & Tunnel“ eine gespeicherte Verbindung oder `user@host:port` wählen, auch mehrere hintereinander.
- **sudo, su, ssh im Terminal:** Fragt ein Programm nach einem Passwort, erscheint eine Abfrage-Karte – dort tippen oder **Aus Passbolt wählen …** (siehe [Passbolt](Passbolt)).
- Host-Schlüssel werden geprüft; eine Warnung „Host-Schlüssel hat sich geändert“ kann einen Angriff bedeuten.

## RDP
Tether startet den Remotedesktop-Client von Windows (mstsc), unter Linux FreeRDP, im eigenen Fenster.

- Benutzer, Domäne, Passwort aus Passbolt, LAPS oder [Zugangsdaten](Zugangsdaten-und-LAPS).
- Anzeige: Vollbild, mehrere Monitore, Auflösung; Zwischenablage, Laufwerke, Drucker.
- **Anmeldung am Server:** Normal, LAPS, Restricted Admin oder Remote Credential Guard.
- **RD-Gateway** und Jump-Host möglich.
- **Sitzungen auf dem Server** (Computer-Symbol an der Verbindung, nur Windows): angemeldete Benutzer anzeigen, spiegeln, übernehmen, abmelden.
- Sonderfälle: [Hyper-V-Konsole](Hyper-V) und [Automate-Tunnel](Automate-Tunnel).

## Microsoft 365
PowerShell-Tab, der sich an Exchange Online, Graph (Entra/Intune), Teams und Power Platform eines Tenants anmeldet, dazu die Admin-Portale. Siehe [Microsoft 365](Microsoft-365).

## Telnet
Für alte Switches und Geräte. **Unverschlüsselt** – Passwörter laufen im Klartext durchs Netz.

## Seriell
Konsolenkabel an Switch, Firewall oder USV: COM-Port wählen, Baudrate (meist 9600 oder 115200), Datenbits, Parität, Stoppbits.

## FTP
FTP und FTPS (explizit/implizit) mit Dateimanager.

## Lokal
Eine PowerShell, cmd oder Shell **auf dem Rechner, auf dem Tether läuft** – praktisch, wenn Tether auf einem Terminalserver läuft. Optional darf dort der [KI-Chat](KI-Chat) mitarbeiten.

## Programm
Startet ein externes Programm mit Platzhaltern wie `{host}`, `{port}`, `{user}`. Vorlagen gibt es für Citrix Workspace, Parallels Client, VNC, WinBox, PuTTY und WinSCP.

Beispiel VNC zum Kassen-PC der Bäckerei:
- Programm: `C:\Program Files\TightVNC\tvnviewer.exe`
- Argumente: `{host}::{port}`
- Host `krume-kasse01`, Port `5900`

Ein Passwort kommt nie in die Befehlszeile.

## Für alle Arten
- **Notizen**, **Tags** (`#firewall`), **Tab-Farbe**, **Weboberfläche** (Knopf öffnet sie im Browser).
- **Verbindung testen** prüft vorab, ob der Dienst antwortet.
