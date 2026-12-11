# Zugangsdaten und LAPS

## Zugangsdaten

Ein **Zugangsdaten-Eintrag** ist ein Login, den viele Verbindungen nutzen – z. B. „Krume Domänen-Admin“.

1. **Einstellungen → Zugangsdaten → Neu**
2. Name: `Krume Domänen-Admin`, Benutzer: `admin.tether`, Domäne: `KRUME`
3. **Aus Passbolt wählen …** → Eintrag „Krume Domain Admin“
4. Speichern.

Nutzen:
- an einer Verbindung unter **Zugangsdaten** auswählen, oder
- am **Ordner** setzen (Zahnrad) – dann gilt er für alle Verbindungen darin.

Tether speichert hier **kein Passwort**; es kommt aus Passbolt oder wird abgefragt.

## LAPS

Für Server und Clients mit Windows LAPS holt Tether das Passwort des lokalen Administrators aus dem Active Directory – mit deinem Windows-Konto und deinen AD-Rechten.

1. RDP-Verbindung bearbeiten.
2. **Anmeldung am Server → LAPS** (oder „LAPS mit Restricted Admin“).
3. Verbinden.

Voraussetzungen: Windows, Rechner in der Domäne (oder Sicht auf das AD), Leserecht auf das LAPS-Passwort.

## Passwörter in Tether speichern – oder nicht

Unter **Einstellungen → Passwörter** lässt sich das Speichern ganz abschalten. Dann bietet keine Abfrage mehr „Merken“ an und Tether nutzt keine gespeicherten Passwörter mehr. In der Firma ist das der empfohlene Weg: Passwörter gehören in Passbolt.
