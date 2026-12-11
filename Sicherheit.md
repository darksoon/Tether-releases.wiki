# Sicherheit

## Was Tether speichert

| Was | Wo | Wie |
|---|---|---|
| Verbindungen, Ordner, Einstellungen | Datenordner (normal im Benutzerprofil, portabel neben der exe) | verschlüsselt |
| Chat-Verlauf | Datenordner | verschlüsselt |
| Gespeicherte Passwörter (falls erlaubt) | Windows-Anmeldeinformationen bzw. Tresor | verschlüsselt, abschaltbar |
| Passbolt | nur der Verweis auf den Eintrag; dein Account-Kit verschlüsselt | Passwort wird beim Verbinden geholt, nicht gespeichert |
| Microsoft 365 | nichts für die PowerShell; Edge-Profil pro Tenant für die Portale | wie ein normales Browser-Profil |

## Diagnose-Log

Für die Fehlersuche merkt sich Tether Fehlermeldungen und wichtige Schritte (z. B. die Anmeldeschritte in M365-Tabs) – verschlüsselt, die letzten zehn Starts, ohne Passwörter und Tokens. Es verlässt den Rechner nur, wenn du es unter **Einstellungen → Über / Beta → Diagnose exportieren** selbst als Textdatei speicherst.

## Master-Passwort

Ohne Master-Passwort ist die Verschlüsselung an dein Windows-Konto gebunden. Mit Master-Passwort (**Einstellungen → Sicherheit & Protokolle**) ist Tether nach dem Start und nach dem Sperren nur damit zu öffnen – und ein portabler Ordner lässt sich auf einen anderen Rechner mitnehmen.

## Audit-Log

Jede Anmeldung mit gespeicherten oder Passbolt-Passwörtern, jede Aktion der KI, jeder Portal-Aufruf, jeder Automate-Start steht im Audit-Log (**Einstellungen → Sicherheit & Protokolle**).

## Host-Schlüssel

Tether prüft SSH-Host-Schlüssel. Meldet es „Host-Schlüssel hat sich geändert“ und du weißt, dass der Server neu aufgesetzt wurde: alten Eintrag unter **Einstellungen → Bekannte Hosts** entfernen. Sonst nicht – die Warnung kann einen Angriff bedeuten.

## Updates

Updates sind signiert; Tether installiert nur, was dazu passt, und nie eine ältere Version.

## Empfehlungen für die Firma

- Passwörter in Passbolt, Speichern in Tether abschalten (**Einstellungen → Passwörter**).
- Master-Passwort setzen, besonders bei der portablen Version.
- Team-Liste auf einer Freigabe, auf die nur das IT-Team schreiben darf.
- Automate-Tunnel nach Gebrauch schließen (siehe [Automate-Tunnel](Automate-Tunnel)).
