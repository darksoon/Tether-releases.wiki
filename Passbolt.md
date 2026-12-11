# Passbolt

Tether holt Passwörter beim Verbinden direkt aus Passbolt. Gespeichert wird in Tether nur, **welcher Eintrag** zu einer Verbindung gehört – nie das Passwort.

## Einrichten (einmalig)

1. In Passbolt im Browser: **Profil → Desktop-App einrichten → Account-Kit herunterladen** (Datei `account-kit.passbolt`).
2. In Tether: **Einstellungen → Passbolt → Account-Kit importieren …** und die Datei wählen.
3. Beim ersten Verbinden fragt Tether nach deiner **Passbolt-Passphrase**.
4. Danach die heruntergeladene Datei löschen.

> Das Account-Kit enthält deinen privaten Passbolt-Schlüssel (mit deiner Passphrase geschützt). Nicht per Mail oder Chat weitergeben.

## Passwort einer Verbindung zuordnen

1. Verbindung bearbeiten.
2. Unter Benutzer: **Aus Passbolt wählen …**
3. Im Suchfeld z. B. `krume-dc01` tippen – Einträge, die zum Host passen, stehen oben.
4. Eintrag anklicken, speichern.

Ab dann meldet Tether dich beim Verbinden automatisch an. Ist das Benutzerfeld leer, nimmt Tether den Benutzernamen aus dem Passbolt-Eintrag.

Bei vielen Einträgen zeigt die Liste höchstens 200 Treffer – lieber gezielt suchen.

## sudo, su und Co.

Fragt im Terminal ein Programm nach einem Passwort (z. B. `sudo systemctl restart nginx`), erscheint die Abfrage-Karte:
- **„‹Name des Eintrags›“ senden** – der zur Verbindung gehörende Eintrag, oder
- **Aus Passbolt wählen …** – beliebigen Eintrag suchen.

Das Passwort geht direkt an die Sitzung, ohne Zwischenablage, und steht im Audit-Log.

## Ein Konto für viele Server

Domänen-Admin & Co. nicht an jede Verbindung einzeln hängen, sondern als [Zugangsdaten](Zugangsdaten-und-LAPS) mit Passbolt-Eintrag anlegen und dem Kundenordner zuweisen.

## Team-Liste

Nutzt eine Verbindung aus der [Team-Liste](Team-Liste) einen Passbolt-Eintrag, fragt Tether beim ersten Mal, **an welchen Host** das Passwort gehen darf. Ändert jemand Host, Benutzer oder Weg (Jump-Host, Gateway, Automate-Tunnel), fragt Tether erneut.
