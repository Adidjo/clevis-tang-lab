# 03 – Tang-Server installieren und einrichten

[⬅ Zurück zu 02](02-vmware-netzwerk-und-vms.md) · [Übersicht](../README.md) · [Weiter zu 04 ➡](04-client-installation.md)

---

## 3.1 Rocky Linux auf «tang» installieren

1. VM `tang` starten → im Bootmenü **Install Rocky Linux 9.x** wählen.
2. **Sprache:** *English (United States)* empfohlen (Fehlermeldungen lassen sich so besser im Internet suchen) → **Continue**.
3. Im Übersichtsbildschirm (*Installation Summary*) folgende Punkte einstellen:

### Keyboard

- **+** klicken → *German (Switzerland)* hinzufügen.
- Mit dem Pfeil nach **oben** an die erste Stelle schieben → **Done**.

### Installation Destination

- Die 20-GB-Disk auswählen → **Storage Configuration: Automatic**.
- **Encrypt my data** hier **NICHT** anhaken (der Tang-Server wird nicht verschlüsselt).
- **Done**.

### Software Selection

- **Minimal Install** → **Done**.

### Network & Host Name

1. Unten bei **Host Name** `tang.lab` eintragen → **Apply**.
2. Den Netzwerkadapter (z. B. `ens160`) auf **ON** stellen.
3. **Configure…** → Reiter **IPv4 Settings**:
   - **Method:** *Manual*
   - **Add** → Address `192.168.100.10`, Netmask `24`, Gateway `192.168.100.2`
   - **DNS servers:** `192.168.100.2`
   - → **Save**
4. Adapter einmal **OFF** und wieder **ON** schalten. Oben muss jetzt `192.168.100.10` stehen.
5. **Done**.

📸 *Screenshot: `03-tang-network.png`*

### Time & Date

- Region *Europe*, City *Zurich* → **Done**.

### Root Password

- Leer lassen bzw. **Lock root account** aktiviert lassen.

### User Creation

- **Full name / User name:** `admin`
- **Make this user administrator** ✅
- Passwort setzen → **Done**.

4. **Begin Installation** → warten → **Reboot System**.

## 3.2 Anmelden und per SSH verbinden

Nach dem Neustart in der VMware-Konsole mit `admin` anmelden.

Ab hier ist es bequemer, per SSH vom Laptop aus zu arbeiten (Copy & Paste funktioniert dann).

**🪟 Auf dem Host** (PowerShell):

```powershell
ssh admin@192.168.100.10
```

Die Frage nach dem Fingerprint mit `yes` bestätigen, dann das Passwort eingeben.

## 3.3 System aktualisieren

**🖥️ Auf tang:**

```bash
sudo dnf -y update
sudo reboot
```

Nach dem Neustart erneut per SSH verbinden.

## 3.4 Tang installieren und starten

**🖥️ Auf tang:**

```bash
# Paket installieren
sudo dnf -y install tang

# Tang wird über systemd-Socket-Aktivierung auf Port 80 gestartet
sudo systemctl enable --now tangd.socket

# Status prüfen – erwartet: "active (listening)"
systemctl status tangd.socket --no-pager
```

📸 *Screenshot: `03-tangd-socket-status.png`*

## 3.5 Firewall öffnen

**🖥️ Auf tang:**

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload

# Kontrolle: bei "services:" muss "http" stehen
sudo firewall-cmd --list-all
```

## 3.6 Funktion testen und Schlüssel prüfen

**🖥️ Auf tang:**

```bash
# Die "Advertisement" von Tang abrufen (öffentliche Schlüssel als JSON)
curl -s http://localhost/adv ; echo

# Tang-Schlüsselverzeichnis anzeigen – es sollten zwei .jwk-Dateien existieren
sudo ls -la /var/db/tang
```

Falls `/var/db/tang` **leer** ist, Schlüssel manuell erzeugen:

```bash
sudo /usr/libexec/tangd-keygen /var/db/tang
sudo ls -la /var/db/tang
```

## 3.7 Thumbprint notieren

Der Thumbprint ist der «Fingerabdruck» des Tang-Signaturschlüssels. Du brauchst ihn in Kapitel 05, um zu prüfen, dass der Client wirklich mit **deinem** Tang-Server spricht.

**🖥️ Auf tang:**

```bash
sudo tang-show-keys
```

Die Ausgabe ist eine Zeichenkette wie `x1AIpMzK0nJmQ…`. **Notiere sie.**

📸 *Screenshot: `03-tang-thumbprint.png`*

> 💡 Falls `tang-show-keys` nicht existiert, funktioniert auch:
> `for k in /var/db/tang/*.jwk; do sudo jose jwk thp -i "$k"; done`

## 3.8 Snapshot erstellen

In VMware: VM `tang` auswählen → **VM → Snapshot → Take Snapshot…** → Name: `tang-fertig`.

## 3.9 Checkliste

- [ ] `tang` hat die IP `192.168.100.10`
- [ ] `tangd.socket` ist *active (listening)*
- [ ] Firewall erlaubt `http`
- [ ] `curl http://localhost/adv` liefert JSON
- [ ] Thumbprint ist notiert
- [ ] Snapshot `tang-fertig` existiert

---

[⬅ Zurück zu 02](02-vmware-netzwerk-und-vms.md) · [Übersicht](../README.md) · [Weiter zu 04 ➡](04-client-installation.md)
