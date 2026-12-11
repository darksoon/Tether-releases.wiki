# Import und Abgleich

## Einmal importieren

Menü **Import** unten links:
- **Aus PuTTY** – gespeicherte Sitzungen
- **Aus ~/.ssh/config** – Host-Einträge, ProxyJump, Tunnel
- **Aus .rdp-Dateien** – Remotedesktop-Verbindungen (mehrere wählbar)
- **Aus mRemoteNG** – `confCons.xml`: SSH-Verbindungen, Ordner
- **Aus CSV-Datei** – legt die Zeilen als Verbindungen im Ordner „Import CSV“ an

Schon vorhandene Verbindungen werden nicht doppelt angelegt.

## Regelmäßig abgleichen

**Einstellungen → Abgleich** hält Verbindungen automatisch aktuell aus:
- **Active Directory** – Computerkonten einer OU, mit deinem Windows-Konto abgefragt.
- **Hyper-V-Hosts** – jede VM wird eine Konsolen-Verbindung (siehe [Hyper-V](Hyper-V)).
- **CSV-Datei** – z. B. ein Export aus der Inventarisierung oder aus Rocket.

Ablauf: Quelle anlegen (Name, Zielordner, Quelle) → **Vorschau** → prüfen → **Übernehmen**.

Regeln:
- Tether **löscht nie**. Was in der Quelle fehlt, wird als „verwaist“ markiert.
- Was du an einer Verbindung von Hand änderst, bleibt.
- Ein Rechner, der in eine andere OU wandert, wird verschoben statt neu angelegt.

## CSV-Format

Erste Zeile = Spaltennamen, getrennt mit `;` oder `,` (Excel geht). Erkannt werden u. a.:

| Bedeutung | Spaltennamen |
|---|---|
| Adresse | `host`, `hostname`, `adresse`, `ip`, `fqdn`, `computername`, `server` |
| Name | `name`, `anzeigename`, `bezeichnung` |
| Protokoll | `protocol`, `protokoll` (rdp, ssh, telnet; leer = RDP, beim Abgleich einstellbar) |
| Port | `port` |
| Benutzer / Domäne | `user`, `benutzer`, `domain`, `domäne` |
| Ordner | `folder`, `ordner`, `kunde`, `gruppe` |
| Notizen | `notes`, `notizen`, `beschreibung` |
| ID | `id` – damit erkennt Tether eine Zeile beim nächsten Abgleich wieder |

Beispiel:

```
name;host;protocol;user;kunde
KRUME-DC01;krume-dc01.krume.local;rdp;KRUME\admin.tether;Bäckerei Krume
krume-fw;10.20.0.1;ssh;admin;Bäckerei Krume
FW-SQL01;fw-sql01.fahrwerk.local;rdp;;Autohaus Fahrwerk
```

Zeilen mit einem Protokoll, das Tether nicht hat (z. B. VNC), werden ausgelassen und in der Vorschau genannt.

## Rocket-Export

Der CSV-Export von Rocket Remote Desktop wird direkt verstanden (Spalten wie `ConnectionName`, `ConnectionDestination`, `FolderName`). Ordnerpfade mit `\` werden zu Unterordnern. Mehr unter [Umstieg von Rocket](Umstieg-von-Rocket).
