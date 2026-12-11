# Team-Liste

Verbindungen, Ordner und Zugangsdaten, die das ganze Team teilt – in **einer Datei auf einer Freigabe**.

## Einrichten

1. **Einstellungen → Team-Liste**
2. Datei wählen, z. B. `\\fileserver\it\tether\team.json`
3. Gibt es die Datei noch nicht: **Neue, leere Team-Liste hier anlegen**.
4. Name des Team-Ordners in der Seitenleiste festlegen (Standard „Team“).

Jeder im Team trägt dieselbe Datei ein.

## Wer darf was

- **Lesen**: alle, die die Datei lesen können.
- **Ändern**: wer auf die Datei schreiben darf – das regeln die Rechte der Freigabe.
- Gleichzeitige Änderungen überschreiben sich nicht. Jede Änderung steht mit altem und neuem Wert im Protokoll („Letzte Änderungen“).

## Eigene Werte

Bei einer Team-Verbindung kannst du über das Schlüssel-Symbol **persönliche Werte** setzen, z. B. deinen eigenen Benutzer oder Passbolt-Eintrag. Die gelten nur für dich auf deinem Rechner.

## Was die Team-Liste nie bestimmt

- **Passwörter** stehen nie darin – nur Verweise auf Passbolt-Einträge.
- KI-Zugriff, lokale Konsolen, Agent-Weiterleitung, Port-Weiterleitungen, geteilte Laufwerke und Drucker, Dateien auf Netzwerkpfaden.
- **Externe Programme** aus der Team-Liste fragen vor dem ersten Start mit der genauen Befehlszeile.
- **Passbolt-Einträge** an Team-Verbindungen fragen beim ersten Mal, an welchen Host das Passwort gehen darf – und erneut, wenn jemand Host, Benutzer oder Weg ändert.
