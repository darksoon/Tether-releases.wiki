# Automate-Tunnel (ConnectWise Automate)

Geräte beim Kunden, die nur über den Automate-Agent erreichbar sind, öffnest du per RDP über den **Tunnel aus dem Automate Control Center**. Den Tunnel baut weiterhin Automate auf – Tether findet nur den lokalen Port und startet den Remotedesktop darüber, mit Passbolt- oder LAPS-Anmeldung.

Nur unter Windows.

## Einrichten

RDP-Verbindung zum Gerät anlegen, z. B.:
- Name/Host: `KRUME-KASSE01`
- Benutzer bzw. Passbolt-Eintrag des Geräts
- Haken **Über Automate-Tunnel**

Für einen ganzen Kunden einfacher: am Kundenordner (Zahnrad) **Über Automate-Tunnel** setzen.

RD-Gateway, Jump-Host, Proxy, Hyper-V-Konsole und Remote Credential Guard gehen damit nicht zusammen.

## Verbinden

1. Doppelklick auf die Verbindung. Tether zeigt: *„Starte jetzt im Automate Control Center den Tunnel zu KRUME-KASSE01, Port 3389.“*
2. Im Automate Control Center den Tunnel zum Gerät starten (Ziel-Port 3389).
3. Tether erkennt den **neuen** Tunnel von selbst und startet den Remotedesktop mit den Anmeldedaten des Geräts.

## Warum „nur neue Tunnel“?

Tether sieht nicht, **wohin** ein Tunnel führt. Ein Tunnel, der schon vor dem Klick offen war, kann noch zu einem anderen Kunden gehen. Darum:
- **Neuer Tunnel** → Verbindung mit Anmeldedaten.
- **Schon offener Tunnel** → lässt sich wählen („Port … ohne Anmeldedaten“), aber der Remotedesktop fragt dann selbst nach Benutzer und Passwort.

## Gut zu wissen

- Tether sucht nur Tunnel aus **deiner** Windows-Sitzung – auf einem Terminalserver nie die von Kollegen.
- Remotedesktop meldet beim Tunnel meist, dass das Zertifikat nicht zum Namen passt (die Verbindung läuft über eine lokale Adresse). Prüfe, ob der angezeigte Name zum Gerät passt.
- Der Tunnel hängt an der ConnectWise-Cloud. Ist ConnectWise gestört, nimmt der lokale Port zwar Verbindungen an, aber es kommt nichts beim Gerät an.
- **Sicherheitshinweis:** Automate öffnet den lokalen Tunnelport für das **ganze Netz**, nicht nur für deinen Rechner. Solange ein Tunnel offen ist, erreichen andere im Netz bzw. auf dem Terminalserver darüber das Kundengerät. Tunnel nach Gebrauch schließen; eine Firewall-Regel für `LTClient.exe` kann das abstellen.
