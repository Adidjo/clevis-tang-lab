## Ziel: Ein Client, dessen Systemdisk mit LUKS verschlüsselt ist. Nach diesem Unterprojekt fragt er beim Starten noch nach dem Passwort. Das ändert sich erst in UP4.

## Vorbereitung: Passphrase festlegen

Überleg dir die Disk-Passphrase vor der Installation und notiere sie. Sie ist später dein Notfallschlüssel.

> Nimm nur Kleinbuchstaben a–x und Ziffern, z. B. `notfall2026labor`. Die Buchstaben y und z, Umlaute und Sonderzeichen liegen nicht auf jeder Tastatur am gleichen Ort. Beim Booten kann dann die Eingabe scheitern.

## Schritt 1: Rocky Linux installieren

1. VM **client** starten → **Install Rocky Linux 9**
2. **Sprache:** **English** → **Continue**
3. **Keyboard:** **Swiss German** hinzufügen und an die erste Stelle schieben → **Done**
4. **Installation Destination:**
   - Disk wählen → **Automatic**
   - ✅ **Encrypt my data** anhaken
   - **Done** → Passphrase zweimal eingeben → **Save Passphrase**
5. **Software Selection:** **Minimal Install** → **Done**
6. **Network & Host Name:**
   - **Host Name:** `client.lab` → **Apply**
   - Adapter auf **ON** stellen (DHCP bleibt, also nichts weiter einstellen)
   - Prüfen, dass eine IP wie `192.168.100.1xx` angezeigt wird → **Done**
7. **Time & Date:** **Europe / Zurich** → **Done**
8. **Root Password:** gesperrt lassen
9. **User Creation:** `admin`, ✅ **Make this user administrator**, Passwort → **Done**
10. **KDUMP ausschalten:** Auf **KDUMP** klicken, das Häkchen bei **Enable kdump** entfernen und **Done** klicken. Kdump sammelt Daten bei Kernel-Abstürzen. Im Lab brauchst du das nicht und du sparst damit RAM.
11. **Begin Installation** → **Reboot System**

## Schritt 2: Erster Start

Beim Booten erscheint:

```text
Please enter passphrase for disk ...
```

Das ist richtig so. Gib die Passphrase ein und melde dich danach als `admin` an.

## Schritt 3: IP-Adresse herausfinden

In der VMware-Konsole eingeben:

```bash
ip -br a
```

Notiere dir die Adresse mit `192.168.100.` am Anfang (z. B. `192.168.100.130`).

## Schritt 4: Per SSH verbinden

In der PowerShell (deine IP einsetzen):

```powershell
ssh admin@192.168.100.130
```

## Schritt 5: System aktualisieren

```bash
sudo dnf -y update
sudo reboot
```

Nach dem Neustart gibst du die Passphrase wieder in der VMware-Konsole ein. Danach verbindest du dich erneut per SSH.

## Schritt 6: Verschlüsselung prüfen

```bash
lsblk -f
```

Du musst eine Zeile mit `crypto_LUKS` sehen (meist `sda3` oder `nvme0n1p3`). Darunter liegt eine Zeile `luks-...` mit dem Root-Dateisystem `/`.

## Schritt 7: Snapshot

Falls in UP4 etwas schiefgeht, kommst du so in Sekunden zurück.

```bash
sudo poweroff
```

**VMware:** **VM → Snapshot → Take Snapshot** → **Name:** `UP3-vor-clevis`


