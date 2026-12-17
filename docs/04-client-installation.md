# 04 – Client mit verschlüsselter Disk installieren

[⬅ Zurück zu 03](03-tang-server.md) · [Übersicht](../README.md) · [Weiter zu 05 ➡](05-clevis-binding.md)

---

## 4.1 Rocky Linux auf «client» installieren

1. VM `client` starten → **Install Rocky Linux 9.x**.
2. **Sprache:** *English (United States)* → **Continue**.

### Keyboard

- *German (Switzerland)* hinzufügen und an die **erste Stelle** schieben → **Done**.

> ⚠️ Wichtig: Dieses Layout gilt später auch bei der Passphrase-Abfrage beim Booten.

### Installation Destination – **hier wird verschlüsselt**

1. Die 20-GB-Disk auswählen.
2. **Storage Configuration:** *Automatic*
3. ✅ **Encrypt my data** anhaken.
4. **Done** → Es erscheint ein Fenster *Disk Encryption Passphrase*.
5. Die vorbereitete **LUKS-Passphrase** zweimal eingeben → **Save Passphrase**.

📸 *Screenshot: `04-client-encrypt-my-data.png`*

### Software Selection

- **Minimal Install** → **Done**.

### Network & Host Name

1. **Host Name:** `client.lab` → **Apply**.
2. Netzwerkadapter auf **ON** stellen (IPv4 bleibt auf *Automatic (DHCP)*).
3. Kontrollieren, dass eine Adresse aus `192.168.100.128–254` angezeigt wird → **Done**.

### Time & Date

- *Europe / Zurich* → **Done**.

### Root Password / User Creation

- Root gesperrt lassen.
- Benutzer `admin` anlegen, ✅ **Make this user administrator**, Passwort setzen.

3. **Begin Installation** → warten → **Reboot System**.

## 4.2 Erster Start: Passphrase wird abgefragt

Beim Booten erscheint jetzt:

```
Please enter passphrase for disk luks-xxxxxxxx-xxxx-...:
```

Das ist **richtig so** – die Disk ist verschlüsselt und Clevis ist noch nicht eingerichtet.
LUKS-Passphrase eingeben → das System startet.

📸 *Screenshot: `04-client-passphrase-prompt.png`*

## 4.3 IP-Adresse herausfinden und per SSH verbinden

In der VMware-Konsole mit `admin` anmelden und die IP anzeigen:

```bash
ip -4 addr show | grep inet
```

Die Adresse im Bereich `192.168.100.x` notieren (z. B. `192.168.100.130`).

**🪟 Auf dem Host:**

```powershell
ssh admin@192.168.100.130   # deine Client-IP einsetzen
```

## 4.4 System aktualisieren

**💻 Auf client:**

```bash
sudo dnf -y update
sudo reboot
```

> Nach dem Neustart wieder die LUKS-Passphrase in der VMware-Konsole eingeben und danach erneut per SSH verbinden.

## 4.5 Verschlüsselung kontrollieren

**💻 Auf client:**

```bash
lsblk -f
```

Erwartete Ausgabe (vereinfacht, Gerätename kann `sda` oder `nvme0n1` sein):

```
NAME                FSTYPE      ...
sda
├─sda1              vfat        ...  /boot/efi
├─sda2              xfs         ...  /boot
└─sda3              crypto_LUKS ...
  └─luks-xxxxxxxx   LVM2_member
    ├─rl-root       xfs              /
    └─rl-swap       swap             [SWAP]
```

Wichtig ist die Zeile mit **`crypto_LUKS`**. Das ist die verschlüsselte Partition.

📸 *Screenshot: `04-client-lsblk.png`*

## 4.6 Snapshot erstellen

> ⚠️ **Nicht überspringen!** Falls beim Binden etwas schiefgeht, kommst du so in Sekunden zurück.

VM `client` herunterfahren (`sudo poweroff`) → **VM → Snapshot → Take Snapshot…** → Name: `vor-clevis`.
Danach die VM wieder starten (Passphrase eingeben).

## 4.7 Checkliste

- [ ] Beim Booten wird die LUKS-Passphrase abgefragt
- [ ] `lsblk -f` zeigt eine `crypto_LUKS`-Partition
- [ ] Client hat eine IP aus `192.168.100.0/24`
- [ ] Snapshot `vor-clevis` existiert

---

[⬅ Zurück zu 03](03-tang-server.md) · [Übersicht](../README.md) · [Weiter zu 05 ➡](05-clevis-binding.md)
