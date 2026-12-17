# 01 – Voraussetzungen und Downloads

[⬅ Zurück zur Übersicht](../README.md) · [Weiter zu 02 ➡](02-vmware-netzwerk-und-vms.md)

---

## 1.1 Hardware

| Anforderung | Minimum | Hinweis |
|---|---|---|
| RAM | 16 GB | Beide VMs zusammen brauchen ca. 4 GB. |
| Freier Speicher | 50 GB | 2 × 20 GB virtuelle Disks plus Snapshots |
| CPU | 4 Kerne | Virtualisierung (Intel VT-x / AMD-V) muss im BIOS/UEFI aktiv sein. |

## 1.2 Software

| Software | Version | Bezug |
|---|---|---|
| VMware Workstation Pro | 17.x | bereits installiert |
| Rocky Linux | 9.x, **Minimal-ISO**, x86_64 | <https://rockylinux.org/download> |
| SSH-Client | – | Unter Windows ist `ssh` in PowerShell bereits enthalten. |

### Rocky Linux herunterladen

1. <https://rockylinux.org/download> öffnen.
2. Bei **Rocky Linux 9** die Architektur **x86_64** wählen.
3. Die **Minimal ISO** herunterladen (Dateiname ähnlich `Rocky-9.x-x86_64-minimal.iso`, ca. 1,5–2 GB).
4. Die ISO an einem Ort ablegen, den du wiederfindest, z. B. `C:\ISO\`.

> 💡 Optional: Prüfsumme kontrollieren. In PowerShell:
> `Get-FileHash C:\ISO\Rocky-9.x-x86_64-minimal.iso -Algorithm SHA256`
> und mit dem Wert in der Datei `CHECKSUM` auf der Download-Seite vergleichen.

## 1.3 Konventionen in dieser Anleitung

- **🖥️ Auf tang:** Befehl auf der VM `tang` ausführen.
- **💻 Auf client:** Befehl auf der VM `client` ausführen.
- **🪟 Auf dem Host:** Befehl auf deinem Laptop (Windows) ausführen.
- Befehle mit `sudo` werden als normaler Admin-Benutzer ausgeführt.
- Zeilen, die mit `#` beginnen, sind Kommentare und müssen nicht abgetippt werden.

### Feste Werte in diesem Lab

| Was | Wert |
|---|---|
| Subnetz VMnet8 | `192.168.100.0/24` |
| Gateway / DNS | `192.168.100.2` |
| DHCP-Bereich | `192.168.100.128` – `192.168.100.254` |
| Tang-Server | `192.168.100.10` |
| Tang-URL | `http://192.168.100.10` |
| Benutzername in beiden VMs | `admin` |

> ⚠️ Wenn du ein anderes Subnetz verwendest, musst du `192.168.100` in **allen** Befehlen ersetzen.

## 1.4 Passwörter vorbereiten

Du brauchst drei Passwörter. Notiere sie dir **vor** der Installation (z. B. in einem Passwort-Manager):

| Passwort | Wofür |
|---|---|
| Admin-Passwort tang | Login auf der Tang-VM |
| Admin-Passwort client | Login auf der Client-VM |
| **LUKS-Passphrase client** | Disk-Verschlüsselung = **Notfallschlüssel** |

> ⚠️ **Tipp für die LUKS-Passphrase:** Verwende nur Kleinbuchstaben `a–x` und Ziffern (z. B. `notfall2026labor`). Die Zeichen `y`, `z`, Umlaute und Sonderzeichen liegen auf Schweizer und englischen Tastaturen an unterschiedlichen Stellen. Beim Booten kann sonst ein anderes Tastaturlayout aktiv sein als erwartet – dann klappt die Eingabe nicht.

## 1.5 Vorwissen

Hilfreich, aber nicht zwingend:

- Grundlegende Linux-Befehle (`cd`, `ls`, `cat`, `sudo`)
- Was eine IP-Adresse und ein Subnetz ist
- Wie man sich per SSH verbindet

---

[⬅ Zurück zur Übersicht](../README.md) · [Weiter zu 02 ➡](02-vmware-netzwerk-und-vms.md)
