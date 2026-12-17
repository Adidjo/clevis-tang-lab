## Ziel: Ein festes Netz in VMware mit zwei vorbereiteten VMs.

## Schritt 1: ISO herunterladen

1. `rockylinux.org/download` öffnen
2. **Rocky Linux 9 → x86_64 → Minimal ISO** herunterladen

## Schritt 2: NAT-Netz einstellen

1. **VMware:** **Edit → Virtual Network Editor**
2. Unten rechts **Change Settings** klicken
3. **VMnet8** auswählen
4. **Subnet IP:** `192.168.100.0` / **Mask:** `255.255.255.0`
5. **NAT Settings** → **Gateway:** `192.168.100.2` → **OK**
6. **DHCP Settings** → **Start:** `192.168.100.128` / **Ende:** `192.168.100.254` → **OK**
7. **Apply** → **OK**

## Schritt 3: VM «tang» erstellen

1. **File → New Virtual Machine** → **Typical**
2. **I will install the operating system later**
3. **Linux** → **Red Hat Enterprise Linux 9 64-bit**
4. **Name:** `tang`
5. **Disk:** `20 GB`, **Store as single file**
6. **Customize Hardware:**
   - **Memory:** `2048 MB`, **Processors:** `1`
   - **CD/DVD:** **Use ISO image** → Rocky-ISO wählen
   - **Network:** **NAT**
7. **Finish** (noch nicht starten)

## Schritt 4: VM «client» erstellen

Gleich wie Schritt 3, aber mit dem Namen `client` und `2` Processors.
