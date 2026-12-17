
## Ziel: Der Client entsperrt seine Disk beim Booten selbst, sobald Tang erreichbar ist.

> Starte zuerst tang und warte, bis der Login-Prompt erscheint. Starte dann client und gib die Passphrase in der VMware-Konsole ein.


## Schritt 1: Per SSH auf den Client

ssh admin@192.168.100.130

(deine Client-IP aus UP3 einsetzen)

Alle weiteren Befehle laufen auf dem Client.

## Schritt 2: Clevis installieren

sudo dnf -y install clevis clevis-luks clevis-dracut

## Schritt 3: Verschlüsselte Partition finden

LUKS_DEV=$(sudo blkid -t TYPE=crypto_LUKS -o device)
echo $LUKS_DEV

Es muss genau eine Zeile erscheinen, z. B. /dev/nvme0n1p3.

Nach jedem neuen Login musst du die erste Zeile nochmals eingeben.


## Schritt 4: Tang vom Client aus testen

curl http://192.168.100.10/adv

Es muss JSON erscheinen. Wenn nicht: Läuft tang? Sind beide VMs auf NAT?

## Schritt 5: Disk an Tang binden

sudo clevis luks bind -d $LUKS_DEV tang '{"url":"http://192.168.100.10"}'

Zwei Abfragen:

«Do you wish to trust these keys?» → Vergleiche den angezeigten Wert mit dem Thumbprint aus UP2. Nur wenn er gleich ist: y
«Enter existing LUKS password» → deine Disk-Passphrase

## Schritt 6: Bindung prüfen

sudo clevis luks list -d $LUKS_DEV

Erwartet: 1: tang '{"url":"http://192.168.100.10"}'

sudo cryptsetup luksDump $LUKS_DEV

Unter Keyslots stehen jetzt zwei Einträge: 0 ist deine Passphrase, 1 gehört zu Clevis. Unter Tokens steht clevis.












