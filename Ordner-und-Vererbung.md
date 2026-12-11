# Ordner und Vererbung

Ordner sind mehr als Sortierung: Einstellungen, die du **am Ordner** festlegst, gelten für alle Verbindungen darin und in Unterordnern.

## Beispiel

Alle Server der Bäckerei Krume liegen in `Kunden/Bäckerei Krume` und nutzen dasselbe Admin-Konto, dieselbe Domäne und denselben Jump-Host.

1. Am Ordner **Kunden/Bäckerei Krume** auf das Zahnrad klicken.
2. Festlegen, z. B.:
   - Zugangsdaten: „Krume Domänen-Admin“ (siehe [Zugangsdaten](Zugangsdaten-und-LAPS))
   - RDP-Domäne: `KRUME`
   - Jump-Host: `krume-jump01`
3. Speichern.

Jede neue Verbindung im Ordner übernimmt das sofort. Ändert sich das Admin-Konto, änderst du es **einmal** am Ordner.

## Einzelne Verbindung anders

Im Verbindungsdialog zeigt der Block **„Vom Ordner“**, welche Werte übernommen werden. Haken abwählen → das Feld lässt sich für diese eine Verbindung selbst setzen.

## Was nicht in Ordner gehört

Passwörter. Dafür gibt es Zugangsdaten mit Passbolt-Eintrag – der Ordner verweist nur auf den Eintrag.

## Ordner auf einmal öffnen

▶ am Ordner öffnet alle Verbindungen darin (ab fünf mit Rückfrage). Verbindungen über [Automate-Tunnel](Automate-Tunnel) werden dabei ausgelassen, weil jeder Tunnel von Hand gestartet wird.
