# 02 – VMware-Netzwerk und VMs erstellen

[⬅ Zurück zu 01](01-voraussetzungen.md) · [Übersicht](../README.md) · [Weiter zu 03 ➡](03-tang-server.md)

---

## 2.1 NAT-Netz (VMnet8) auf ein festes Subnetz einstellen

Damit alle IP-Adressen in dieser Anleitung 1:1 passen, stellen wir das NAT-Netz von VMware auf `192.168.100.0/24` um.

> ⚠️ Falls du schon andere VMs im NAT-Netz hast, bekommen diese danach neue IP-Adressen.

1. VMware Workstation Pro öffnen.
2. Menü **Edit → Virtual Network Editor…**
3. Unten rechts auf **Change Settings** klicken (braucht Administratorrechte).
4. In der Liste **VMnet8** (Typ *NAT*) auswählen.
5. Unten eintragen:
   - **Subnet IP:** `192.168.100.0`
   - **Subnet mask:** `255.255.255.0`
6. Auf **NAT Settings…** klicken → **Gateway IP:** `192.168.100.2` → **OK**.
7. Auf **DHCP Settings…** klicken:
   - **Starting IP address:** `192.168.100.128`
   - **Ending IP address:** `192.168.100.254`
   - → **OK**
8. Sicherstellen, dass **Use local DHCP service to distribute IP address to VMs** angehakt ist.
9. **Apply** → **OK**.

📸 *Screenshot: `02-virtual-network-editor.png`*

Kontrolle **🪟 Auf dem Host** (PowerShell):

```powershell
ipconfig | Select-String -Context 0,4 "VMnet8"
```

Der Adapter **VMware Network Adapter VMnet8** sollte die IP `192.168.100.1` haben.

## 2.2 VM «tang» erstellen

1. **File → New Virtual Machine…**
2. **Typical (recommended)** → **Next**
3. **I will install the operating system later** → **Next**
   *(So verhinderst du, dass VMware eine «Easy Install» startet.)*
4. **Guest operating system:** *Linux*
   **Version:** *Red Hat Enterprise Linux 9 64-bit* (oder *Rocky Linux 64-bit*, falls vorhanden) → **Next**
5. **Virtual machine name:** `tang` → Speicherort wählen → **Next**
6. **Maximum disk size:** `20` GB, **Store virtual disk as a single file** → **Next**
7. **Customize Hardware…**
   - **Memory:** `2048` MB
   - **Processors:** `1`
   - **New CD/DVD:** *Use ISO image file* → Rocky-ISO auswählen, *Connect at power on* angehakt
   - **Network Adapter:** *NAT: Used to share the host's IP address*
   - **Sound Card / Printer:** entfernen (nicht nötig)
   - → **Close**
8. **Finish**

## 2.3 VM «client» erstellen

Gleiches Vorgehen wie bei 2.2, mit folgenden Unterschieden:

| Einstellung | Wert |
|---|---|
| Name | `client` |
| Memory | `2048` MB |
| Processors | `2` |
| Network Adapter | *NAT* |

> 💡 Die VMs noch **nicht** starten. Die Installation folgt in Kapitel 03 und 04.

## 2.4 Checkliste

- [ ] VMnet8 hat das Subnetz `192.168.100.0/24`
- [ ] VM `tang` existiert (2 GB RAM, NAT, ISO eingelegt)
- [ ] VM `client` existiert (2 GB RAM, NAT, ISO eingelegt)

📸 *Screenshot: `02-vms-uebersicht.png` (VMware-Bibliothek mit beiden VMs)*

---

[⬅ Zurück zu 01](01-voraussetzungen.md) · [Übersicht](../README.md) · [Weiter zu 03 ➡](03-tang-server.md)
