# 09 – Optionale Erweiterungen

[⬅ Zurück zu 08](08-hintergrund-und-sicherheit.md) · [Übersicht](../README.md)

---

Diese Erweiterungen sind **nicht** nötig, damit das Projekt funktioniert. Sie zeigen aber, wie NBDE in der Praxis betrieben wird.

> ⚠️ Vor jeder Erweiterung einen Snapshot von **beiden** VMs erstellen.

---

## 9.1 Tang-Schlüssel rotieren

Schlüssel sollten regelmässig erneuert werden. Die alten Schlüssel bleiben dabei vorerst erhalten, damit bestehende Clients weiterhin booten.

**🖥️ Auf tang:**

```bash
# Neue Schlüssel erzeugen, alte werden zu versteckten Dateien (.*.jwk)
sudo /usr/libexec/tangd-rotate-keys -v -d /var/db/tang

sudo ls -la /var/db/tang
sudo tang-show-keys          # neuen Thumbprint notieren
```

**💻 Auf client:**

```bash
LUKS_DEV=$(sudo blkid -t TYPE=crypto_LUKS -o device)

# Prüfen, ob die Bindung veraltet ist
sudo clevis luks report -d $LUKS_DEV -s 1

# Bindung mit den neuen Tang-Schlüsseln erneuern
sudo clevis luks regen -d $LUKS_DEV -s 1
```

Neustart testen (T3 aus Kapitel 06). Erst wenn **alle** Clients erneuert sind:

**🖥️ Auf tang:**

```bash
cd /var/db/tang
sudo rm .*.jwk
```

---

## 9.2 Zwei Tang-Server für Ausfallsicherheit (SSS)

Mit dem `sss`-Pin (*Shamir's Secret Sharing*) lassen sich mehrere Tang-Server kombinieren. Der Wert `t` legt fest, wie viele davon erreichbar sein müssen.

**Vorbereitung:** Eine zweite Tang-VM nach Kapitel 03 aufsetzen mit Hostname `tang2.lab` und IP `192.168.100.11`.

**💻 Auf client:**

```bash
# Alte Einzelbindung entfernen
sudo clevis luks unbind -d $LUKS_DEV -s 1

# Neue Bindung: einer von zwei Tang-Servern reicht (t=1)
sudo clevis luks bind -d $LUKS_DEV sss \
  '{"t":1,"pins":{"tang":[{"url":"http://192.168.100.10"},{"url":"http://192.168.100.11"}]}}'

sudo dracut -fv --regenerate-all
```

**Test:** Je einen der beiden Tang-Server ausschalten und den Client neu starten. Er muss in beiden Fällen automatisch booten.

> 💡 Mit `"t":2` müssten **beide** erreichbar sein. Das erhöht die Sicherheit, verringert aber die Verfügbarkeit.

---

## 9.3 Kombination Tang + TPM2

Damit entsperrt sich die Disk nur, wenn sie **im richtigen Netz** und **in der richtigen Hardware** steckt.

**Voraussetzung in VMware:** Die Client-VM braucht ein virtuelles TPM (**VM → Settings → Add… → Trusted Platform Module**). Dafür verlangt VMware Workstation, dass die VM verschlüsselt wird (**Options → Access Control → Encrypt**) und dass sie mit UEFI-Firmware läuft.

**💻 Auf client:**

```bash
sudo dnf -y install clevis-pin-tpm2 2>/dev/null || true   # Bei Rocky 9 oft schon in clevis enthalten

sudo clevis luks unbind -d $LUKS_DEV -s 1

# Beide Bedingungen müssen erfüllt sein (t=2)
sudo clevis luks bind -d $LUKS_DEV sss \
  '{"t":2,"pins":{"tang":[{"url":"http://192.168.100.10"}],"tpm2":{"pcr_bank":"sha256","pcr_ids":"7"}}}'

sudo dracut -fv --regenerate-all
```

> ⚠️ Fortgeschritten: Bei Änderungen an Firmware oder Secure-Boot-Einstellungen ändern sich die PCR-Werte. Dann entsperrt das TPM nicht mehr und die Notfall-Passphrase wird benötigt.

---

[⬅ Zurück zu 08](08-hintergrund-und-sicherheit.md) · [Übersicht](../README.md)
