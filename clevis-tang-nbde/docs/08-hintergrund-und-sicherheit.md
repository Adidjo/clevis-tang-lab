# 08 – Hintergrund und Sicherheitsbetrachtung

[⬅ Zurück zu 07](07-troubleshooting.md) · [Übersicht](../README.md) · [Weiter zu 09 ➡](09-erweiterungen.md)

---

## 8.1 Das Problem

Server in Rechenzentren oder Büros haben oft verschlüsselte Disks. Das schützt bei Diebstahl. Es hat aber einen Haken: Nach jedem Neustart muss jemand die Passphrase eintippen. Bei vielen Servern oder bei Neustarts in der Nacht ist das nicht praktikabel.

**NBDE (Network-Bound Disk Encryption)** löst das: Der Server entsperrt sich selbst, aber nur, wenn er sich im vertrauenswürdigen Netzwerk befindet.

## 8.2 Die Komponenten

| Komponente | Rolle |
|---|---|
| **LUKS2** | Linux-Standard für Disk-Verschlüsselung. Die Daten werden mit einem *Master Key* verschlüsselt. Dieser ist in bis zu 32 *Keyslots* durch verschiedene Passphrasen geschützt. |
| **Clevis** | Framework für automatisches Entschlüsseln. Verwendet austauschbare «Pins» (z. B. `tang`, `tpm2`, `sss`). |
| **Tang** | Server, der beim Wiederherstellen des Schlüssels hilft. Speichert keine Client-Daten und kennt die Schlüssel der Clients nicht. |
| **José** | Bibliothek für JSON-Web-Kryptografie (JWK, JWE), die Clevis und Tang verwenden. |

## 8.3 Ablauf – vereinfacht erklärt

Clevis und Tang verwenden den **McCallum-Relyea-Austausch**, eine Variante des Diffie-Hellman-Schlüsselaustauschs.

### Beim Binden (`clevis luks bind`, einmalig)

```mermaid
sequenceDiagram
    participant C as Client (Clevis)
    participant T as Tang-Server
    C->>T: GET /adv
    T-->>C: Öffentlicher Tang-Schlüssel (signiert)
    Note over C: Admin bestätigt den Thumbprint
    Note over C: Erzeugt eigenes Schlüsselpaar<br/>berechnet daraus + Tang-Schlüssel<br/>ein Geheimnis K
    Note over C: Neue zufällige LUKS-Passphrase<br/>wird mit K verschlüsselt<br/>und in Keyslot 1 eingetragen
    Note over C: Privater Client-Schlüssel und K<br/>werden verworfen. Im LUKS-Header<br/>bleiben nur öffentliche Infos.
```

### Beim Booten

```mermaid
sequenceDiagram
    participant C as Client (initramfs)
    participant T as Tang-Server
    Note over C: Liest öffentliche Infos aus LUKS-Header<br/>und «verblendet» sie mit einer<br/>Zufallszahl
    C->>T: POST /rec (verblendeter Wert)
    Note over T: Rechnet mit seinem<br/>privaten Schlüssel
    T-->>C: Ergebnis (immer noch verblendet)
    Note over C: Entfernt die Verblendung<br/>➜ erhält K zurück
    Note over C: Entschlüsselt die Passphrase<br/>➜ öffnet die LUKS-Disk
```

### Was bedeutet das?

- **Tang erfährt den Schlüssel K nie.** Er sieht nur verblendete Werte.
- **Über das Netzwerk wird kein Geheimnis übertragen.** Deshalb reicht einfaches HTTP. Ein Mithörer kann mit den Daten nichts anfangen.
- **Tang ist zustandslos.** Er führt keine Liste der Clients. Neue Clients brauchen keine Konfiguration auf dem Server.
- **Ohne Tang kein K.** Der Client allein kann den Schlüssel nicht berechnen, da ihm der private Tang-Schlüssel fehlt.

## 8.4 Wovor schützt NBDE?

| Szenario | Geschützt? | Begründung |
|---|---|---|
| Disk wird ausgebaut und gestohlen | ✅ Ja | Ausserhalb des Netzes ist Tang nicht erreichbar. |
| Ganzer Server wird gestohlen | ✅ Ja | Gleiche Begründung. |
| Defekte Disk wird entsorgt oder eingeschickt | ✅ Ja | Daten bleiben verschlüsselt. |
| Neustart in der Nacht | ✅ Komfort | Server startet ohne Eingabe. |
| Angreifer hat Zugriff auf das interne Netz | ❌ Nein | Er kann Tang erreichen und die Disk entsperren. |
| Angreifer hat Zugriff auf das laufende System | ❌ Nein | Im Betrieb sind die Daten entschlüsselt. |
| Tang-Server **und** Disk werden zusammen gestohlen | ❌ Nein | Mit den Tang-Schlüsseln lässt sich die Disk entsperren. |

## 8.5 Grenzen dieses Labs

- Beide VMs laufen auf **demselben Laptop**. Wird der Laptop gestohlen, sind Tang und Client gemeinsam weg. In der Praxis stehen Tang-Server auf separater Hardware an einem geschützten Ort.
- Es gibt nur **einen** Tang-Server. Fällt er aus, braucht jeder Client die Passphrase. In der Praxis werden mindestens zwei Tang-Server betrieben (siehe [Kapitel 09](09-erweiterungen.md)).
- Die Diebstahl-Simulation erfolgt über einen Netzwerkwechsel in VMware, nicht über echtes Ausbauen einer Disk. Das Prinzip ist aber identisch.

## 8.6 Empfehlungen für den produktiven Einsatz

1. Tang **nur im internen Netz** erreichbar machen (Firewall, keine Portweiterleitung ins Internet).
2. **Mindestens zwei Tang-Server** betreiben und mit dem `sss`-Pin kombinieren.
3. **Tang-Schlüssel regelmässig rotieren** und `/var/db/tang` sicher sichern.
4. Die **Notfall-Passphrase** sicher aufbewahren (z. B. Tresor oder Passwort-Manager mit Zugriffsregeln).
5. Optional **TPM2 und Tang kombinieren**: Die Disk entsperrt sich dann nur auf der richtigen Hardware **und** im richtigen Netz.

## 8.7 Vergleich: Tang vs. TPM2

| | Tang (Netzwerk) | TPM2 (Hardware) |
|---|---|---|
| Bindet an | Netzwerk | Mainboard / Firmware-Zustand |
| Disk ausgebaut | gesperrt | gesperrt |
| Ganzer Server gestohlen | gesperrt | **entsperrt** |
| Zusätzliche Infrastruktur | Tang-Server nötig | keine |
| Kombinierbar | ✅ über `sss`-Pin | ✅ über `sss`-Pin |

---

[⬅ Zurück zu 07](07-troubleshooting.md) · [Übersicht](../README.md) · [Weiter zu 09 ➡](09-erweiterungen.md)
