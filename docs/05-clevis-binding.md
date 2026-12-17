# 05 – Clevis-Bindung einrichten

[⬅ Zurück zu 04](04-client-installation.md) · [Übersicht](../README.md) · [Weiter zu 06 ➡](06-tests-und-diebstahl-simulation.md)

---

In diesem Kapitel wird die LUKS-Disk des Clients an den Tang-Server «gebunden». Danach kann der Client seine Disk beim Booten automatisch entsperren, solange Tang erreichbar ist.

> ✅ Voraussetzung: VM `tang` läuft. Snapshot `vor-clevis` existiert.

## 5.1 Clevis-Pakete installieren

**💻 Auf client:**

```bash
sudo dnf -y install clevis clevis-luks clevis-dracut
```

| Paket | Zweck |
|---|---|
| `clevis` | Grundframework |
| `clevis-luks` | Integration in LUKS (bind, unbind, list …) |
| `clevis-dracut` | Bringt Clevis in die frühe Bootphase (initramfs) |

## 5.2 Verschlüsselte Partition ermitteln

**💻 Auf client:**

```bash
LUKS_DEV=$(sudo blkid -t TYPE=crypto_LUKS -o device)
echo $LUKS_DEV
```

Erwartet: genau **eine** Zeile, z. B. `/dev/sda3` oder `/dev/nvme0n1p3`.

> 💡 Die Variable `LUKS_DEV` geht beim Abmelden verloren. Nach einem neuen Login einfach die erste Zeile nochmals ausführen.

Aktuellen Zustand anzeigen:

```bash
sudo cryptsetup luksDump $LUKS_DEV | grep -E "Version|Keyslots|^  [0-9]+: luks2|Tokens" -A1
```

Erwartet: `Version: 2` und genau **ein** belegter Keyslot (`0: luks2`) – das ist deine Passphrase.

## 5.3 Tang vom Client aus erreichen

**💻 Auf client:**

```bash
curl -s http://192.168.100.10/adv ; echo
```

Es muss ein JSON-Text erscheinen (beginnt mit `{"payload":`). Falls nicht → [Troubleshooting](07-troubleshooting.md#tang-vom-client-nicht-erreichbar).

## 5.4 Disk an Tang binden

**💻 Auf client:**

```bash
sudo clevis luks bind -d $LUKS_DEV tang '{"url":"http://192.168.100.10"}'
```

Es erscheinen zwei Abfragen:

**1. Thumbprint bestätigen**

```
The advertisement contains the following signing keys:

x1AIpMzK0nJmQ...

Do you wish to trust these keys? [ynYN]
```

➜ Den angezeigten Wert mit dem in [Kapitel 3.7](03-tang-server.md#37-thumbprint-notieren) notierten Thumbprint vergleichen.
➜ Nur wenn er **identisch** ist: `y` eingeben.

**2. Bestehende Passphrase eingeben**

```
Enter existing LUKS password:
```

➜ Die LUKS-Passphrase eingeben.

📸 *Screenshot: `05-clevis-bind.png`*

> 💡 Was passiert hier? Clevis erzeugt einen neuen, zufälligen Schlüssel, legt ihn in einem **zusätzlichen** LUKS-Keyslot ab und speichert in einem LUKS-Token die Information, wie der Schlüssel mit Tang wiederhergestellt wird. Deine Passphrase in Slot 0 bleibt unverändert als Notfallschlüssel erhalten.

## 5.5 Bindung kontrollieren

**💻 Auf client:**

```bash
sudo clevis luks list -d $LUKS_DEV
```

Erwartet:

```
1: tang '{"url":"http://192.168.100.10"}'
```

Zusätzlich im LUKS-Header:

```bash
sudo cryptsetup luksDump $LUKS_DEV | grep -A3 -E "^Keyslots|^Tokens"
```

Jetzt gibt es **zwei** Keyslots (0 = Passphrase, 1 = Clevis) und ein Token vom Typ `clevis`.

📸 *Screenshot: `05-luksdump.png`*

## 5.6 Entschlüsselung ohne Neustart testen

**💻 Auf client:**

```bash
sudo clevis luks pass -d $LUKS_DEV -s 1 > /dev/null && echo "OK: Tang-Entschlüsselung funktioniert"
```

Erwartet: `OK: Tang-Entschlüsselung funktioniert`

## 5.7 Netzwerk in der frühen Bootphase aktivieren

Damit der Client Tang **vor** dem Entsperren der Disk erreichen kann, braucht er schon im initramfs eine Netzwerkverbindung. Unter Rocky/RHEL 9 wird dazu der Kernel-Parameter `rd.neednet=1` gesetzt.

**💻 Auf client:**

```bash
sudo grubby --update-kernel=ALL --args="rd.neednet=1"

# Kontrolle: in jeder "args="-Zeile muss rd.neednet=1 stehen
sudo grubby --info=ALL | grep ^args
```

## 5.8 Initramfs neu erzeugen

**💻 Auf client:**

```bash
sudo dracut -fv --regenerate-all
```

Das dauert ca. 30–60 Sekunden. Danach prüfen, ob Clevis im initramfs enthalten ist:

```bash
sudo lsinitrd | grep -c clevis
```

Erwartet: eine Zahl **grösser als 0**.

## 5.9 Erster Neustart mit Clevis

**💻 Auf client:**

```bash
sudo reboot
```

In der **VMware-Konsole** beobachten:

- Die Passphrase-Abfrage erscheint eventuell kurz …
- … und verschwindet nach wenigen Sekunden **von selbst**.
- Das System startet bis zum Login-Prompt – **ohne Eingabe**. 🎉

📸 *Screenshot: `05-auto-unlock-login.png`*

Falls die Abfrage stehen bleibt: Passphrase eingeben und [Troubleshooting](07-troubleshooting.md) lesen.

## 5.10 Snapshot erstellen

VM `client` herunterfahren → **VM → Snapshot → Take Snapshot…** → Name: `clevis-fertig`.

## 5.11 Checkliste

- [ ] `clevis luks list` zeigt die Tang-Bindung
- [ ] `clevis luks pass` liefert «OK»
- [ ] `rd.neednet=1` ist in allen Kernel-Einträgen gesetzt
- [ ] Initramfs enthält Clevis
- [ ] Client bootet ohne Passworteingabe
- [ ] Snapshot `clevis-fertig` existiert

---

[⬅ Zurück zu 04](04-client-installation.md) · [Übersicht](../README.md) · [Weiter zu 06 ➡](06-tests-und-diebstahl-simulation.md)
