
## Ziel: Ein festes Netz in VMware mit zwei vorbereiteten VMs.



## Schritt 1: ISO herunterladen

rockylinux.org/download öffnen
Rocky Linux 9 → x86_64 → Minimal ISO herunterladen


## Schritt 2: NAT-Netz einstellen
VMware: Edit → Virtual Network Editor
Unten rechts Change Settings klicken
VMnet8 auswählen
Subnet IP: 192.168.100.0 / Mask: 255.255.255.0
NAT Settings → Gateway: 192.168.100.2 → OK
DHCP Settings → Start: 192.168.100.128 / Ende: 192.168.100.254 → OK
Apply → OK





























