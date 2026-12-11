# Installation und Updates

## Herunterladen

Alle Versionen liegen unter **[Releases](https://github.com/darksoon/Tether-releases/releases)**. Es gibt:

| Datei | Für wen |
|---|---|
| `Tether-windows-amd64.zip` | Windows, normale Installation – Einstellungen im Benutzerprofil |
| `Tether-windows-amd64-portable.zip` | Windows portabel – Einstellungen im Ordner neben der `Tether.exe` (z. B. USB-Stick, Terminalserver-Laufwerk) |
| `Tether-linux-amd64*.tar.gz` | Linux, normal und portabel |

Zu jeder Datei gibt es eine `.sha256` mit der Prüfsumme.

> macOS wird derzeit nicht unterstützt.

## Starten

1. ZIP entpacken (ganzen Ordner, nicht nur die exe).
2. `Tether.exe` starten.
3. Beim ersten Start fragt Windows SmartScreen eventuell nach („Unbekannter Herausgeber“) – **Weitere Informationen → Trotzdem ausführen**.

### Portable Version

- Die Einstellungen liegen im Unterordner `data` neben der exe.
- Ohne Master-Passwort ist die Verschlüsselung an **dein Windows-Konto** gebunden. Einen portablen Ordner von einem anderen Rechner oder Konto kann Tether dann nicht öffnen.
- Willst du den Ordner mitnehmen: vorher unter **Einstellungen → Sicherheit & Protokolle** ein Master-Passwort setzen.

## Updates

Tether sucht beim Start und danach alle sechs Stunden nach einer neuen Version.

- Gibt es eine, erscheint unten links **„Tether X ist da“** und die Versionsnummer unten rechts bekommt einen blauen Punkt.
- **Jetzt aktualisieren** lädt die neue Version, tauscht die exe aus und startet Tether neu. Offene Verbindungen werden dabei getrennt, Einstellungen und Chats bleiben.
- **Was ist neu?** – Klick auf die Versionsnummer unten rechts zeigt die Änderungen aller Versionen.
- Jedes Update ist **signiert**. Ein verändertes Paket oder eine ältere Version installiert Tether nie.
- Automatische Suche abschalten oder von Hand suchen: **Einstellungen → Über / Beta**.

Ein Update ist immer die komplette neue exe (rund 10 MB), keine Teil-Updates.
