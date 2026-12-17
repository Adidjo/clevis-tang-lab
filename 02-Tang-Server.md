## Ziel: Ein Tang-Server mit fester IP 192.168.100.10, der im Netz erreichbar ist.

## Schritt 1: Rocky Linux installieren

1. VM **tang** starten → **Install Rocky Linux 9**
2. **Sprache:** **English** → **Continue**
3. **Keyboard:** **+** klicken → **Swiss German** hinzufügen und mit dem Pfeil an die erste Stelle schieben → **Done**
4. **Installation Destination:** Disk wählen → **Automatic** → **Encrypt my data** NICHT anhaken → **Done**
5. **Software Selection:** **Minimal Install** → **Done**
6. **Network & Host Name:**
   - **Host Name:** `tang.lab` → **Apply**
   - Adapter auf **ON** stellen
   - **Configure → IPv4 Settings:**
     - **Method:** **Manual**
     - **Add:** `192.168.100.10` / `24` / `192.168.100.2`
     - **DNS:** `192.168.100.2`
     - **Save**
   - Adapter **OFF** und wieder **ON** schalten → oben muss jetzt `192.168.100.10` stehen → **Done**
7. **Time & Date:** **Europe / Zurich** → **Done**
8. **Root Password:** gesperrt lassen
9. **User Creation:** Name `admin`, ✅ **Make this user administrator**, Passwort setzen → **Done**
10. **Begin Installation** → danach **Reboot System**

## Schritt 2: Per SSH verbinden

Mit SSH kannst du die Befehle kopieren und einfügen. In Windows PowerShell öffnen:

```powershell
ssh admin@192.168.100.10
```

> Die Frage mit `yes` beantworten und dann das Passwort eingeben.

## Schritt 3: System aktualisieren

```bash
sudo dnf -y update
sudo reboot
```

Danach wieder per SSH verbinden.

## Schritt 4: Tang installieren und starten

```bash
sudo dnf -y install tang
sudo systemctl enable --now tangd.socket
systemctl status tangd.socket
```

Dort muss `active (listening)` stehen. Mit <kbd>q</kbd> kommst du wieder raus.

## Schritt 5: Firewall öffnen

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
```

In der Liste muss `http` stehen.

## Schritt 6: Tang testen

```bash
curl http://localhost/adv
sudo ls /var/db/tang
```

`curl` muss einen langen JSON-Text ausgeben (beginnt mit `{"payload":`).
Im Ordner müssen zwei `.jwk`-Dateien liegen.

Ist der Ordner leer, erzeugst du die Schlüssel so:

```bash
sudo /usr/libexec/tangd-keygen /var/db/tang
```

## Schritt 7: Thumbprint notieren

```bash
sudo tang-show-keys
```

Schreib dir die ausgegebene Zeichenkette auf. In UP4 prüfst du damit, dass der Client mit deinem Tang-Server spricht. Sieht z. B. so aus:

```text
58fONrBOnExh6SqoTsGR0Pip-oftKeI2qzXWcHOiWSo
```

## Schritt 8: Snapshot

**VMware:** **VM → Snapshot → Take Snapshot** → **Name:** `UP2-fertig`
