## Ziel: Der Client entsperrt seine Disk beim Booten selbst, sobald Tang erreichbar ist.

> Starte zuerst **tang** und warte, bis der Login-Prompt erscheint. Starte dann **client** und gib die Passphrase in der VMware-Konsole ein.

## Schritt 1: Per SSH auf den Client

```powershell
ssh admin@192.168.100.130
```

(deine Client-IP aus UP3 einsetzen)

Alle weiteren Befehle laufen auf dem Client.

## Schritt 2: Clevis installieren

```bash
sudo dnf -y install clevis clevis-luks clevis-dracut
```

## Schritt 3: Verschlüsselte Partition finden

```bash
LUKS_DEV=$(sudo blkid -t TYPE=crypto_LUKS -o device)
echo $LUKS_DEV
```

Es muss genau eine Zeile erscheinen, z. B. `/dev/nvme0n1p3`.

Nach jedem neuen Login musst du die erste Zeile nochmals eingeben.

## Schritt 4: Tang vom Client aus testen

```bash
curl http://192.168.100.10/adv
```

Es muss JSON erscheinen. Wenn nicht: Läuft **tang**? Sind beide VMs auf **NAT**?

## Schritt 5: Disk an Tang binden

```bash
sudo clevis luks bind -d $LUKS_DEV tang '{"url":"http://192.168.100.10"}'
```

Zwei Abfragen:

- «Enter existing LUKS password» → deine Disk-Passphrase
- «Do you wish to trust these keys?» → Vergleiche den angezeigten Wert mit dem Thumbprint aus UP2. Nur wenn er gleich ist: `y`

## Schritt 6: Bindung prüfen

```bash
sudo clevis luks list -d $LUKS_DEV
```

**Erwartet:**

```text
1: tang '{"url":"http://192.168.100.10"}'
```

```bash
sudo cryptsetup luksDump $LUKS_DEV
```

Unter **Keyslots** stehen jetzt zwei Einträge: `0` ist deine Passphrase, `1` gehört zu Clevis. Unter **Tokens** steht `clevis`.

<img width="635" height="628" alt="image" src="https://github.com/user-attachments/assets/66dc231c-23db-4c9b-96a9-eb7cd7e880b3" />

## Schritt 7: Test ohne Neustart

```bash
sudo clevis luks pass -d $LUKS_DEV -s 1 > /dev/null && echo OK
```

**Erwartet:** `OK`

## Schritt 8: Netzwerk beim frühen Booten einschalten

Der Client muss Tang erreichen, bevor die Disk offen ist. Dafür braucht er schon in dieser Phase Netzwerk:

```bash
sudo grubby --update-kernel=ALL --args="rd.neednet=1"
sudo grubby --info=ALL | grep args
```

In jeder `args`-Zeile muss `rd.neednet=1` stehen.

## Schritt 9: Boot-Image neu erstellen

```bash
sudo dracut -fv --regenerate-all
sudo lsinitrd | grep -c clevis
```

Die Zahl am Schluss muss grösser als 0 sein.

## Schritt 10: Der grosse Moment

```bash
sudo reboot
```

Schau in die VMware-Konsole: Die Passphrase-Abfrage erscheint kurz und verschwindet nach ein paar Sekunden von selbst. Der Client startet bis zum Login, ohne dass du etwas eingibst.

