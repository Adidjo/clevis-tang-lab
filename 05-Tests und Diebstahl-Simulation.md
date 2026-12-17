## Ziel: Du zeigst, dass die Disk sich nur im eigenen Netz öffnet.

**Nach jedem Login auf dem Client setzt du zuerst die Variable:**

```bash
LUKS_DEV=$(sudo blkid -t TYPE=crypto_LUKS -o device)
```

> Die Variable `LUKS_DEV` ist nur eine Abkürzung für den Namen deiner verschlüsselten Partition, zum Beispiel `/dev/nvme0n1p3`. So musst du den Namen nicht in jedem Befehl abtippen.

## Test 1: Automatisch entsperren im eigenen Netz

1. **Client:** `sudo reboot`
2. VMware-Konsole beobachten

**Erwartet:** Der Client startet bis zum Login, ohne Passphrase.

<img width="1026" height="131" alt="image" src="https://github.com/user-attachments/assets/198ed1f8-aa0b-4e07-8ef4-19ea65b364a5" />

## Test 2: Tang-Server fällt aus

1. **Auf tang:** `sudo poweroff`
2. **Client:** `sudo reboot`
3. In der VMware-Konsole 2 Minuten warten

**Erwartet:** Die Passphrase-Abfrage bleibt stehen.

<img width="786" height="69" alt="image" src="https://github.com/user-attachments/assets/28c21797-d644-44fb-ac31-b1da2fe5176a" />

4. Gib die Passphrase ein. Der Client startet normal, weil dein Notfallschlüssel weiter funktioniert.
5. Starte **tang** wieder.

## Test 3: Diebstahl – Client in einem fremden Netz

> Du tust so, als hätte jemand den Server gestohlen und woanders eingesteckt. **tang** läuft weiter, ist aber nicht erreichbar.

1. **Client:** `sudo poweroff`
2. **VMware:** **Client → VM → Settings → Network Adapter**
3. **Host-only** wählen → **OK**
4. Client starten und 2 Minuten warten

**Erwartet:** Die Passphrase-Abfrage bleibt stehen. Ohne Passphrase kommt niemand an die Daten.

<img width="1027" height="73" alt="image" src="https://github.com/user-attachments/assets/a301bafe-e267-41f6-9bf4-b084eb6d9555" />

5. **VM → Power → Power Off**
6. **Network Adapter** wieder auf **NAT** stellen
7. Client starten → er bootet wieder automatisch

