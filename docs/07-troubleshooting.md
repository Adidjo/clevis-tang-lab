# 07 – Troubleshooting

[⬅ Zurück zu 06](06-tests-und-diebstahl-simulation.md) · [Übersicht](../README.md) · [Weiter zu 08 ➡](08-hintergrund-und-sicherheit.md)

---

> 💡 Vorab immer: `LUKS_DEV=$(sudo blkid -t TYPE=crypto_LUKS -o device)`

## Notfall: Nichts geht mehr

1. Beim Booten die **LUKS-Passphrase** eingeben – sie funktioniert immer (Keyslot 0).
2. Falls auch das nicht hilft: In VMware **VM → Snapshot → Revert to Snapshot** → `vor-clevis` und Kapitel 05 neu beginnen.

---

## Passphrase-Abfrage bleibt stehen, obwohl Tang läuft

Nacheinander prüfen:

**1. Ist Tang aus dem laufenden Client erreichbar?**

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://192.168.100.10/adv
```

Nicht `200`? → siehe [Tang vom Client nicht erreichbar](#tang-vom-client-nicht-erreichbar).

**2. Ist die Bindung vorhanden?**

```bash
sudo clevis luks list -d $LUKS_DEV
```

Leer? → Kapitel 5.4 wiederholen.

**3. Ist `rd.neednet=1` aktiv?**

```bash
cat /proc/cmdline | grep -o rd.neednet=1
```

Keine Ausgabe? → Kapitel 5.7 wiederholen, dann `sudo dracut -fv --regenerate-all` und neu starten.

**4. Ist Clevis im initramfs?**

```bash
sudo lsinitrd | grep -c clevis
```

`0`? → `sudo dnf -y install clevis-dracut` und `sudo dracut -fv --regenerate-all`.

**5. Logs des letzten Starts ansehen**

```bash
sudo journalctl -b | grep -iE "clevis|tang|cryptsetup" | head -50
```

---

## Tang vom Client nicht erreichbar

| Prüfung | Befehl | Lösung |
|---|---|---|
| Läuft Tang? | **🖥️ tang:** `systemctl status tangd.socket` | `sudo systemctl enable --now tangd.socket` |
| Firewall offen? | **🖥️ tang:** `sudo firewall-cmd --list-services` | `http` hinzufügen (Kapitel 3.5) |
| Richtige IP? | **🖥️ tang:** `ip -4 addr` | Muss `192.168.100.10` sein |
| Gleiches Netz? | VMware → Settings → Network Adapter | Beide VMs auf **NAT** |
| Ping möglich? | **💻 client:** `ping -c 3 192.168.100.10` | Netzwerk-Einstellungen prüfen |

---

## `clevis luks bind` meldet einen Fehler

| Meldung (sinngemäss) | Ursache | Lösung |
|---|---|---|
| *Error communicating with server* | Tang nicht erreichbar | Siehe oben |
| *No key available with this passphrase* | Falsche LUKS-Passphrase | Tastaturlayout prüfen, nochmals versuchen |
| *Device … is not a valid LUKS device* | Falsches Gerät | `echo $LUKS_DEV` prüfen, Variable neu setzen |
| Thumbprint stimmt nicht | Falscher Server oder falsche IP | **Mit `n` abbrechen!** IP und Tang-Schlüssel prüfen |

---

## Boot dauert ohne Tang sehr lange

Das ist normal. Der Client versucht im initramfs Tang zu erreichen. Die Passphrase kann **jederzeit** eingegeben werden, auch während er noch wartet.

---

## Passphrase wird beim Booten nicht akzeptiert

Meist liegt es am Tastaturlayout:

- `y` und `z` sind auf Schweizer und englischen Tastaturen vertauscht.
- Sonderzeichen und Umlaute liegen an anderen Stellen.

Layout der Konsole prüfen:

```bash
localectl status
```

Bei Bedarf auf Schweizerdeutsch stellen und initramfs neu bauen:

```bash
sudo localectl set-keymap ch
sudo dracut -fv --regenerate-all
```

---

## Gerätename ist anders (sda / nvme0n1 / vda)

Je nach VMware-Version wird die Disk als SCSI (`sda`) oder NVMe (`nvme0n1`) angelegt. Die Anleitung verwendet deshalb immer die Variable `$LUKS_DEV`, die das richtige Gerät automatisch findet.

---

## Nach einem Kernel-Update entsperrt der Client nicht mehr

Prüfen, ob der neue Kernel-Eintrag `rd.neednet=1` hat:

```bash
sudo grubby --info=ALL | grep -E "^kernel|^args"
```

Falls nicht:

```bash
sudo grubby --update-kernel=ALL --args="rd.neednet=1"
sudo dracut -fv --regenerate-all
```

---

## Clevis-Bindung wieder entfernen

```bash
sudo clevis luks unbind -d $LUKS_DEV -s 1
sudo dracut -fv --regenerate-all
```

Danach muss beim Booten wieder die Passphrase eingegeben werden.

---

[⬅ Zurück zu 06](06-tests-und-diebstahl-simulation.md) · [Übersicht](../README.md) · [Weiter zu 08 ➡](08-hintergrund-und-sicherheit.md)
