# Hyper-V

## VM-Konsole öffnen

Die Konsole zeigt eine VM wie am Bildschirm – auch ohne Netzwerk in der VM und schon beim Booten.

1. Neue Verbindung, Art **RDP**.
2. Haken **Hyper-V-Konsole einer VM (Host = Hyper-V-Host)**.
3. Host: der Hyper-V-Host, z. B. `fahrwerk-hv01.fahrwerk.local`.
4. VM-ID: die GUID der VM. Auf dem Host: `(Get-VM 'FW-SQL01').Id`
5. Benutzer/Passbolt-Eintrag: ein Konto mit Rechten **auf dem Hyper-V-Host**.

Es gibt zwei Anmeldungen:
1. **Am Hyper-V-Host** – das macht Tether mit dem Passbolt-Eintrag der Verbindung.
2. **An Windows in der VM** – passiert danach im Konsolenbild, wie am echten Bildschirm.

Mit Passwort startet Tether den Remotedesktop-Client auf Port 2179, ohne Passwort VMConnect (falls installiert).

**Erweiterte Sitzung** (Haken) bringt Zwischenablage und Laufwerke, braucht aber die Gastdienste in der VM.

## VMs automatisch abgleichen

Statt jede VM von Hand anzulegen: **Einstellungen → Abgleich → Hyper-V**. Hosts eintragen (z. B. `fahrwerk-hv01, fahrwerk-hv02`), Zielordner wählen, **Vorschau**, **Übernehmen**. Jede VM wird eine Konsolen-Verbindung; wandert sie auf einen anderen Knoten, zieht die Verbindung mit. Kein SCVMM nötig.

Braucht das PowerShell-Modul Hyper-V (Hyper-V-Verwaltungstools) und Rechte auf den Hosts. Mehr unter [Import und Abgleich](Import-und-Abgleich).
