# KI-Chat

Tether hat einen eingebauten Chat (Claude), der in deinen Sitzungen mitarbeiten kann – Logs lesen, Befehle vorschlagen, Fehler suchen. **Standardmäßig hat die KI auf keine Verbindung Zugriff.**

> Vor dem Einsatz mit Kundendaten klären, ob das in eurer Firma erlaubt ist (Datenschutz, Auftragsverarbeitung, Kosten).

## Einrichten

**Einstellungen → KI-Zugriff → Eingebauter Chat (Claude-API)**: API-Schlüssel eintragen. Er liegt verschlüsselt im Tresor wie die Server-Passwörter.

## Freigabe pro Verbindung

Im Verbindungsdialog unter **KI-Zugriff** legst du fest, was die KI auf diesem Server darf, z. B.:
- Terminal lesen
- Dateien lesen
- Befehle ausführen: **nie**, **nach Bestätigung** oder automatisch (nur bekannte Lesebefehle)

Jeder Befehl, den du bestätigen musst, erscheint mit genauem Wortlaut. Alles steht im Audit-Log.

## Im Chat

- Oben im Chat: **„Sieht: …“** – hier wählst du, welche offenen Sitzungen die KI sehen darf.
- Die Chats bleiben nach dem Schließen von Tether erhalten (verschlüsselt), bis du sie löschst. Nach einem Neustart die Sitzungen unter „Sieht“ neu zuweisen.
- Unter jeder Antwort stehen die geschätzten Kosten.

## Wo die KI nie hinkommt

- [Microsoft-365-Tabs](Microsoft-365)
- Verbindungen aus der [Team-Liste](Team-Liste) – die Liste kann keinen KI-Zugriff vorgeben.
- Gespeicherte Passwörter und Passbolt.
