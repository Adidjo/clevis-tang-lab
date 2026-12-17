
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
