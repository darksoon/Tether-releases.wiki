# Umstieg von Rocket

## Verbindungsliste übernehmen

1. In Rocket die Verbindungen als **CSV exportieren**.
2. In Tether: **Einstellungen → Abgleich → Neue Quelle → CSV**, Datei wählen, Zielordner z. B. `Rocket`.
3. **Vorschau** – zeigt, was angelegt wird. Ordner aus Rocket werden zu Unterordnern.
4. **Übernehmen**.

Einmalig statt dauerhaft: **Import → Aus CSV-Datei**.

Verbindungen, deren Protokoll Tether nicht hat (VNC, HTTP …), werden ausgelassen und in der Vorschau genannt. VNC lässt sich als [Programm-Verbindung](Verbindungsarten#programm) anlegen.

## Danach aufräumen

- **Passwörter** nicht aus Rocket übernehmen – stattdessen [Passbolt](Passbolt)-Einträge zuordnen, am besten über [Zugangsdaten](Zugangsdaten-und-LAPS) am Kundenordner.
- **Ordner-Einstellungen** setzen: Domäne, Zugangsdaten, Jump-Host pro Kunde (siehe [Ordner und Vererbung](Ordner-und-Vererbung)).
- **Hyper-V-VMs** nicht von Hand, sondern per [Abgleich](Hyper-V#vms-automatisch-abgleichen).

## Was anders ist

| Rocket | Tether |
|---|---|
| RDP im Tab eingebettet | RDP im eigenen mstsc-Fenster |
| SSH über PuTTY | eigenes Terminal mit SFTP, Jump-Hosts, sudo-Passwort aus Passbolt |
| Hyper-V-Abgleich über SCVMM | direkt über die Hosts, kein SCVMM nötig |
| AD-Abgleich löscht fehlende Rechner | Tether markiert sie nur als „verwaist“, Vorschau vor jedem Abgleich |
| gemeinsame Datenbank | [Team-Liste](Team-Liste) als Datei auf einer Freigabe, ohne Passwörter |
| — | [Microsoft 365](Microsoft-365), [Automate-Tunnel](Automate-Tunnel), [KI-Chat](KI-Chat), Auto-Updates |
