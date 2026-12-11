# Erste Schritte

## Die Oberfläche

- **Links** die Verbindungsliste mit Suchfeld, darunter der Umschalter **Ordner / Art**.
- **Rechts** die Tabs der offenen Sitzungen (SSH, Telnet, lokale Konsole, M365 …).
- **Unten rechts** die Statusleiste mit Versionsnummer.
- **Strg+K** öffnet die Befehlspalette – fast alles lässt sich dort per Tastatur finden („Neue Verbindung“, „Einstellungen“, „Was ist neu?“ …).

Der farbige Punkt vor einer Verbindung zeigt, ob der Server erreichbar ist (grün), nicht antwortet (rot) oder nicht geprüft wird (grau, z. B. über Jump-Host oder Automate-Tunnel).

## Erste Verbindung anlegen

1. **+ Neu** unten links (oder Strg+K → „Neue Verbindung“).
2. Oben die Art wählen, z. B. **RDP**.
3. Ausfüllen – Beispiel:
   - Name: `KRUME-DC01`
   - Ordner: `Kunden/Bäckerei Krume`
   - Host: `krume-dc01.krume.local`
   - Benutzer: `KRUME\admin.tether` (oder leer lassen und einen Passbolt-Eintrag wählen)
4. **Verbindung testen** prüft, ob der Port antwortet.
5. **Speichern**. Doppelklick auf die Verbindung öffnet sie.

## Suchen und Schnellverbindung

Ins Suchfeld tippen filtert nach Name, Host, Benutzer, Ordner, Notizen und Tags (`#tag`).

**Enter** verbindet …
- mit dem einzigen Treffer, oder
- direkt mit dem, was du eingegeben hast: `root@10.20.0.5`, `rdp://krume-ts01`, `telnet://10.20.0.1`.

## Ordner oder Art

Mit dem Umschalter über der Liste:
- **Ordner** – deine Ordnerstruktur, z. B. pro Kunde.
- **Art** – gruppiert nach SSH, RDP, Hyper-V, Microsoft 365, Programme … Hinter jeder Verbindung steht ihr Ordner.

## Tipps

- Rechts an einer Verbindung (beim Darüberfahren): ▶ verbinden, Stift = bearbeiten, Kopieren, Löschen.
- Am Ordner: ▶ öffnet alle Verbindungen darin, **+** legt eine neue im Ordner an, Zahnrad = [Ordner-Einstellungen](Ordner-und-Vererbung).
- Weboberfläche eintragen (z. B. `https://krume-fw.krume.local:4444` für die Firewall) – dann gibt es an der Verbindung einen Knopf, der sie im Browser öffnet.
