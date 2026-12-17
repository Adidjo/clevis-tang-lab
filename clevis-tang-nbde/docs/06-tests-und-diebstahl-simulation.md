# 06 – Tests und Diebstahl-Simulation

[⬅ Zurück zu 05](05-clevis-binding.md) · [Übersicht](../README.md) · [Weiter zu 07 ➡](07-troubleshooting.md)

---

Die Ergebnisse jedes Tests werden im [Testprotokoll](../testprotokoll.md) eingetragen.

> 💡 Nach einem Login immer zuerst die Variable setzen:
> `LUKS_DEV=$(sudo blkid -t TYPE=crypto_LUKS -o device)`

---

## T1 – Tang ist vom Client erreichbar

**Ausgangslage:** Beide VMs laufen, beide im NAT-Netz.

**💻 Auf client:**

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://192.168.100.10/adv
```

**Erwartet:** `200`

---

## T2 – Clevis kann den Schlüssel wiederherstellen

**💻 Auf client:**

```bash
sudo clevis luks pass -d $LUKS_DEV -s 1 > /dev/null && echo "OK" || echo "FEHLGESCHLAGEN"
```

**Erwartet:** `OK`

---

## T3 – Automatisches Entsperren im eigenen Netz

**Ausgangslage:** Tang läuft, Client im NAT-Netz.

1. **💻 Auf client:** `sudo reboot`
2. In der VMware-Konsole beobachten.

**Erwartet:** Das System startet bis zum Login-Prompt, **ohne** dass eine Passphrase eingegeben werden muss.

📸 *Screenshot: `06-T3-auto-unlock.png`*

---

## T4 – Tang-Server ist ausgefallen

**Ausgangslage:** Client im NAT-Netz.

1. **🖥️ Auf tang:** `sudo poweroff`
2. **💻 Auf client:** `sudo reboot`
3. In der VMware-Konsole beobachten und **2 Minuten warten**.

**Erwartet:**

- Die Passphrase-Abfrage bleibt stehen. Die Disk wird **nicht** automatisch entsperrt.
- Nach Eingabe der LUKS-Passphrase startet das System normal (Notfallschlüssel funktioniert).

📸 *Screenshot: `06-T4-passphrase-bleibt.png`*

4. Danach VM `tang` wieder starten.

---

## T5 – Diebstahl-Simulation: Client in fremdem Netz

Wir simulieren, dass der Server (bzw. seine Disk) gestohlen und an einem anderen Ort gestartet wird. Dazu hängen wir den Client in ein anderes virtuelles Netz, in dem es keinen Tang-Server gibt. **Tang läuft dabei weiter** – er ist nur nicht erreichbar.

1. **💻 Auf client:** `sudo poweroff`
2. In VMware: VM `client` → **VM → Settings… → Network Adapter**
   → **Host-only: A private network shared with the host** → **OK**
3. VM `client` starten und **2 Minuten** beobachten.

**Erwartet:** Die Passphrase-Abfrage bleibt stehen. Ohne Passphrase kommt niemand an die Daten.

📸 *Screenshot: `06-T5-diebstahl-host-only.png`*

4. VM ausschalten (**VM → Power → Power Off**).
5. Netzwerkadapter wieder auf **NAT** stellen.
6. VM starten → bootet wieder automatisch (Kontrolle, dass alles wieder funktioniert).

> 💡 Variante: Statt Host-only kann im gleichen Menü auch **Connected** bzw. **Connect at power on** deaktiviert werden. Das simuliert einen Start ganz ohne Netzwerk.

---

## T6 – Beweis: Auf der Rohdisk sind keine Klartextdaten

Dieser Test zeigt, dass die Daten auf der physischen Disk wirklich verschlüsselt sind.

**💻 Auf client:**

```bash
# 1. Testdatei mit eindeutigem Inhalt anlegen
echo "GEHEIMNIS-NBDE-4711" | sudo tee /root/geheim.txt
sudo sync

# 2. Im ENTSCHLÜSSELTEN Gerät suchen – wird gefunden
MAPPER=$(lsblk -nrpo NAME,TYPE | awk '$2=="crypt"{print $1; exit}')
echo $MAPPER
sudo grep -a -q "GEHEIMNIS-NBDE-4711" $MAPPER && echo "Entschlüsselt: GEFUNDEN"

# 3. Auf der VERSCHLÜSSELTEN Rohpartition suchen – wird NICHT gefunden
sudo grep -a -q "GEHEIMNIS-NBDE-4711" $LUKS_DEV && echo "Rohdisk: GEFUNDEN" || echo "Rohdisk: NICHT gefunden"
```

> ⏳ Die Suche über die ganze Partition dauert je nach Laptop 1–3 Minuten pro Befehl.

**Erwartet:**

```
Entschlüsselt: GEFUNDEN
Rohdisk: NICHT gefunden
```

Zusätzlich lässt sich zeigen, dass die Rohdaten wie Zufall aussehen:

```bash
sudo dd if=$LUKS_DEV bs=1M skip=100 count=1 status=none | hexdump -C | head -n 8
```

📸 *Screenshot: `06-T6-rohdisk.png`*

Aufräumen:

```bash
sudo rm /root/geheim.txt
```

---

## Zusammenfassung

| Test | Szenario | Erwartetes Ergebnis |
|---|---|---|
| T1 | Tang erreichbar? | HTTP 200 |
| T2 | Schlüssel wiederherstellbar? | OK |
| T3 | Neustart im eigenen Netz | Automatisch entsperrt |
| T4 | Tang ausgefallen | Passphrase nötig, Notfallschlüssel funktioniert |
| T5 | Client in fremdem Netz (Diebstahl) | Disk bleibt gesperrt |
| T6 | Rohdisk durchsuchen | Kein Klartext auffindbar |

---

[⬅ Zurück zu 05](05-clevis-binding.md) · [Übersicht](../README.md) · [Weiter zu 07 ➡](07-troubleshooting.md)
