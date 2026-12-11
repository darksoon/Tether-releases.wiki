# Microsoft 365

Eine Verbindung pro Kunden-Tenant: PowerShell mit Exchange Online, Entra/Intune (Graph), Teams und Power Platform – und die Admin-Portale direkt im richtigen Tenant.

## Anlegen

1. **+ Neu → M365**
2. Ausfüllen, z. B. für das Autohaus Fahrwerk:
   - Tenant: `fahrwerk.onmicrosoft.com` (oder die Tenant-ID)
   - Konto: `admin@fahrwerk.onmicrosoft.com` – **dein** Konto in diesem Tenant
   - Ordner: `Kunden/Autohaus Fahrwerk`
3. Dienste anhaken:
   - **Exchange Online** – `Get-Mailbox`, `Set-Mailbox`, …
   - **Entra und Intune über Microsoft Graph** – `Get-MgUser`, `Get-MgDeviceManagementManagedDevice`, … Die **Graph-Berechtigungen** bestimmen, was du darfst; der Standard ist nur lesend.
   - **Microsoft Teams**
   - **Power Platform / PowerApps**
4. Speichern.

### Aus Passbolt übernehmen

- **Eine Verbindung:** im Dialog **Konto aus Passbolt übernehmen …**, Eintrag suchen – Konto und (falls leer) Tenant werden übernommen.
- **Viele auf einmal:** **Import → M365-Tenants aus Passbolt**. Tether listet alle Einträge, deren Benutzer eine Microsoft-365-Anmeldung ist (z. B. `admin@krume.onmicrosoft.com`), du wählst aus, gibst einen Ordner an und **anlegen**.

Übernommen werden nur Tenant, Konto und Name – kein Passwort. Das Passwort gibst du im Microsoft-Anmeldefenster ein (die Passbolt-Erweiterung im Browser hilft dabei).

## Öffnen

Doppelklick öffnet – unter Windows standardmäßig – ein **eigenes PowerShell-Fenster** (Option „In eigenem PowerShell-Fenster öffnen“). Die Anmeldung läuft dort wie in einer selbst geöffneten PowerShell über Windows und funktioniert am zuverlässigsten. Ohne die Option öffnet sich stattdessen ein PowerShell-Tab in Tether. Er meldet sich an den gewählten Diensten an – im normalen Microsoft-Anmeldefenster, **mit MFA**. Danach arbeitest du im Tab wie gewohnt:

```powershell
Get-Mailbox -ResultSize 10
Get-MgUser -Top 10
Get-MgDeviceManagementManagedDevice -Top 10 | Select DeviceName, OperatingSystem, ComplianceState
```

- **Im Tab kreist die Anmeldung** („Konto auswählen“ → „Anmeldung wird versucht“ → zurück)? Dann meldet Edge automatisch mit deinem eigenen Firmenkonto an, das der Kunden-Tenant ablehnt. Lösung: „In eigenem PowerShell-Fenster öffnen“ einschalten.
- **Kommt kein Anmeldefenster?** Es kann hinter Tether liegen (Alt+Tab). Sonst mit **Strg+C** abbrechen, in der Verbindung **Anmeldung per Gerätecode** einschalten und neu öffnen: Der Tab zeigt dann einen Code, den du auf <https://microsoft.com/devicelogin> eingibst. (Manche Kunden sperren das per Conditional Access.)
- Die Anmeldung gilt **nur für diesen Tab**. Zwei Tabs von zwei Kunden mischen sich nicht.
- Tether speichert dafür **keine Tokens**.
- Mit Power Platform läuft der Tab in Windows PowerShell 5.1 (das Modul kann nur das), sonst in PowerShell 7, wenn installiert.
- Die KI hat in Tenant-Tabs keinen Zugriff.

### Module fehlen?

Der Tab zeigt den passenden Befehl, z. B.:

```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser
Install-Module Microsoft.Graph -Scope CurrentUser
Install-Module MicrosoftTeams -Scope CurrentUser
Install-Module Microsoft.PowerApps.Administration.PowerShell -Scope CurrentUser
```

## Admin-Portale

Das **Globus-Symbol** an der Verbindung öffnet die Auswahl: Microsoft 365 Admin, Entra, Intune, Exchange Admin, Teams Admin, Power Platform Admin, Defender, Purview, Azure, SharePoint Admin und [cmd.ms](https://cmd.ms).

- Standardmäßig öffnen die Portale in einem **eigenen Edge-Profil pro Tenant**. So bleibst du bei jedem Kunden angemeldet, ohne dich ständig ab- und wieder anzumelden. Das Profil verhält sich wie ein normales Browser-Profil und wird mit der letzten Verbindung des Tenants gelöscht.
- Abschaltbar pro Verbindung (dann normaler Browser).
- Entra, Intune, Azure, Defender und Purview öffnen direkt im richtigen Tenant; bei den anderen bestimmt die Anmeldung im Profil den Tenant.
