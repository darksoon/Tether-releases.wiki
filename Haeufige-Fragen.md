# Häufige Fragen

> **Etwas geht nicht?** Einstellungen → Über / Beta → **Diagnose exportieren …** (oder Strg+K → „Diagnose exportieren“). Die Textdatei enthält Fehlermeldungen und Schritte, keine Passwörter oder Tokens. Kurz durchsehen und an den Support schicken.

### Windows warnt beim Start („Unbekannter Herausgeber“)
Tether ist noch nicht mit einem Firmenzertifikat signiert. **Weitere Informationen → Trotzdem ausführen.** Die Updates selbst sind signiert.

### RDP fragt trotz Passbolt nach Benutzer und Passwort
- Ist ein Passbolt-Eintrag gewählt? (Verbindung bearbeiten → „Passwort aus Passbolt: …“)
- Hat der Eintrag einen Benutzernamen, oder steht einer im Feld „Benutzer“?
- Bei der Domäne: `KRUME\admin` oder `admin@krume.local` – nicht beides doppelt.
- Bei [Automate-Tunnel](Automate-Tunnel): über einen schon vorher offenen Tunnel verbindet Tether bewusst ohne Anmeldedaten.

### Hyper-V-Konsole fragt nach dem Passwort
Der Passbolt-Eintrag muss zum **Hyper-V-Host** gehören, nicht zur VM. Die Anmeldung in der VM kommt danach im Konsolenbild.

### Der Automate-Tunnel verbindet nicht
- Läuft ConnectWise? Bei einer Störung nimmt der Port Verbindungen an, aber nichts kommt an.
- Zielport im Tunnel 3389?
- Ist RDP auf dem Gerät an und von der Firewall erlaubt?

### Der M365-Tab bleibt bei „Exchange Online …“ stehen
Das Anmeldefenster liegt vermutlich hinter Tether (Alt+Tab) oder kommt nicht. Mit Strg+C abbrechen, in der Verbindung **Anmeldung per Gerätecode** einschalten und neu öffnen. Ab Version 0.12.2 meldet sich Tether ohne den Windows-Anmeldedienst (WAM) an, der in Tabs nicht funktioniert.

### M365: Anmeldung kreist zwischen „Konto auswählen“ und „Anmeldung wird versucht“
Passiert im Tether-Tab, wenn Edge automatisch mit dem eigenen Firmenkonto anmeldet. In der Verbindung **In eigenem PowerShell-Fenster öffnen** einschalten (ab 0.12.4 Standard für neue Verbindungen).

### Im M365-Tab steht „Modul … fehlt“
Den angezeigten `Install-Module`-Befehl im Tab ausführen, Tab schließen, neu öffnen.

### Ich lande im Portal im falschen Tenant
Im eigenen Edge-Profil des Tenants ist noch ein anderes Konto angemeldet. Dort abmelden und mit dem Konto des Tenants anmelden.

### Der CSV-Abgleich meldet „keine Spalte für den Host“
Die erste Zeile braucht eine Spalte wie `host`, `hostname`, `adresse`, `ip` oder `computername`. Die Meldung nennt die gefundenen Spalten. Siehe [Import und Abgleich](Import-und-Abgleich#csv-format).

### Portable Version öffnet die Daten auf einem anderen PC nicht
Ohne Master-Passwort ist die Verschlüsselung an das Windows-Konto gebunden. Auf dem alten PC ein Master-Passwort setzen, dann mitnehmen.

### Wo sehe ich, was neu ist?
Klick auf die Versionsnummer unten rechts.
