# Netzwerkgebundene Festplattenverschlüsselung mit Clevis und Tang (NBDE)

> Server entsperren ihre verschlüsselte Disk nur im eigenen Netz.
> Wird eine Disk gestohlen, bleiben die Daten unlesbar.

Dieses Repository dokumentiert den Aufbau einer **Network-Bound Disk Encryption (NBDE)** in einer VMware-Laborumgebung. Es enthält eine 1:1 nachvollziehbare Schritt-für-Schritt-Anleitung, ein Testprotokoll und Hintergrundwissen.

---

## Inhaltsverzeichnis

1. [Projektziel](#projektziel)
2. [Funktionsweise in Kürze](#funktionsweise-in-kürze)
3. [Architektur](#architektur)
4. [Lab-Umgebung](#lab-umgebung)
5. [Schritt-für-Schritt-Anleitung](#schritt-für-schritt-anleitung)
6. [Tests und Ergebnisse](#tests-und-ergebnisse)
7. [Repository-Struktur](#repository-struktur)
8. [Zeitaufwand](#zeitaufwand)
9. [Quellen](#quellen)

---

## Projektziel

Ein Linux-Server (im Folgenden **Client**) hat eine vollständig verschlüsselte Systemdisk (LUKS2). Er soll beim Start **automatisch entsperrt** werden – aber **nur**, wenn er sich im eigenen Netzwerk befindet.

Dafür fragt der Client beim Booten einen **Tang-Server** im internen Netz an. Ist Tang nicht erreichbar (z. B. weil die Disk oder der ganze Server gestohlen wurde), bleibt die Disk gesperrt. Sie lässt sich dann nur noch mit der geheimen Notfall-Passphrase öffnen.

**Erfolgskriterien**

- [ ] Client bootet im eigenen Netz ohne Passworteingabe.
- [ ] Client bootet ohne erreichbaren Tang-Server **nicht** automatisch.
- [ ] Die Notfall-Passphrase funktioniert weiterhin.
- [ ] Auf der Rohdisk sind keine Klartextdaten auffindbar.

## Funktionsweise in Kürze

| Komponente | Aufgabe |
|---|---|
| **LUKS2** | Verschlüsselt die Systemdisk des Clients. Hat mehrere Schlüsselslots. |
| **Clevis** | Läuft auf dem Client. Legt einen zusätzlichen Schlüssel in einem LUKS-Slot ab, der nur mit Hilfe von Tang wiederhergestellt werden kann. |
| **Tang** | Kleiner, zustandsloser HTTP-Dienst im internen Netz. Hilft beim Wiederherstellen des Schlüssels, **kennt ihn aber selbst nie**. |
| **dracut / initramfs** | Bringt Netzwerk und Clevis schon in die frühe Bootphase, damit die Disk vor dem eigentlichen Systemstart entsperrt werden kann. |

Details zum kryptografischen Verfahren (McCallum-Relyea-Austausch) stehen in [docs/08-hintergrund-und-sicherheit.md](docs/08-hintergrund-und-sicherheit.md).

## Architektur

```mermaid
flowchart LR
    subgraph INTERN["Eigenes Netz – VMnet8 (NAT) 192.168.100.0/24"]
        T["Tang-Server<br/>tang.lab<br/>192.168.100.10"]
        C["Client<br/>client.lab<br/>LUKS2 + Clevis<br/>IP per DHCP"]
        C -- "Boot: HTTP Port 80<br/>Schlüssel-Wiederherstellung" --> T
    end
    subgraph FREMD["Fremdes Netz – VMnet1 (Host-only)"]
        S["Gestohlener Client<br/>Tang nicht erreichbar<br/>➜ Disk bleibt gesperrt"]
    end
```

## Lab-Umgebung

| Komponente | Wert |
|---|---|
| Host | Laptop mit 16 GB RAM, VMware Workstation Pro 17 |
| Gast-Betriebssystem | Rocky Linux 9 (Minimal-Installation) |
| Internes Netz | VMnet8 (NAT), Subnetz `192.168.100.0/24`, Gateway `192.168.100.2` |
| Tang-Server | Hostname `tang.lab`, IP `192.168.100.10` (statisch), 2 GB RAM, 1 vCPU, 20 GB Disk |
| Client | Hostname `client.lab`, IP per DHCP, 2 GB RAM, 2 vCPU, 20 GB Disk, LUKS2-verschlüsselt |
| «Fremdes» Netz | VMnet1 (Host-only) zur Simulation eines Diebstahls |

## Schritt-für-Schritt-Anleitung

Die Kapitel bauen aufeinander auf und sollten in dieser Reihenfolge abgearbeitet werden:

| Nr. | Kapitel | Dauer (ca.) |
|---|---|---|
| 01 | [Voraussetzungen und Downloads](docs/01-voraussetzungen.md) | 20 min |
| 02 | [VMware-Netzwerk und VMs erstellen](docs/02-vmware-netzwerk-und-vms.md) | 20 min |
| 03 | [Tang-Server installieren und einrichten](docs/03-tang-server.md) | 45 min |
| 04 | [Client mit verschlüsselter Disk installieren](docs/04-client-installation.md) | 40 min |
| 05 | [Clevis-Bindung einrichten](docs/05-clevis-binding.md) | 30–60 min |
| 06 | [Tests und Diebstahl-Simulation](docs/06-tests-und-diebstahl-simulation.md) | 45 min |
| 07 | [Troubleshooting](docs/07-troubleshooting.md) | bei Bedarf |
| 08 | [Hintergrund und Sicherheitsbetrachtung](docs/08-hintergrund-und-sicherheit.md) | Lesen |
| 09 | [Optionale Erweiterungen (Schlüsselrotation, 2 Tang-Server, TPM)](docs/09-erweiterungen.md) | optional |

Alle Schritte werden bewusst **manuell** ausgeführt, damit jeder Schritt nachvollziehbar ist.

## Tests und Ergebnisse

Alle Tests sind im [Testprotokoll](testprotokoll.md) beschrieben. Dort werden auch die eigenen Ergebnisse und Screenshots eingetragen.

## Repository-Struktur

```
clevis-tang-nbde/
├── README.md                      ← diese Datei
├── testprotokoll.md               ← Testfälle und Ergebnisse
├── docs/
│   ├── 01-voraussetzungen.md
│   ├── 02-vmware-netzwerk-und-vms.md
│   ├── 03-tang-server.md
│   ├── 04-client-installation.md
│   ├── 05-clevis-binding.md
│   ├── 06-tests-und-diebstahl-simulation.md
│   ├── 07-troubleshooting.md
│   ├── 08-hintergrund-und-sicherheit.md
│   └── 09-erweiterungen.md
└── screenshots/
    └── README.md                  ← Liste der empfohlenen Screenshots
```

## Zeitaufwand

| Tätigkeit | Aufwand |
|---|---|
| Umsetzung (mit Linux-Grundkenntnissen) | 4–6 h |
| Umsetzung (als Linux-Einsteiger) | 6–10 h |
| Dokumentation und Screenshots | 2–4 h |

## Quellen

- Red Hat: [RHEL 9 Security Hardening – Configuring automated unlocking of encrypted volumes using policy-based decryption](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/security_hardening/configuring-automated-unlocking-of-encrypted-volumes-using-policy-based-decryption_security-hardening)
- Clevis-Projekt: <https://github.com/latchset/clevis>
- Tang-Projekt: <https://github.com/latchset/tang>
- Rocky Linux Download: <https://rockylinux.org/download>
- Man-Pages auf dem System: `man tang`, `man clevis`, `man clevis-luks-bind`, `man clevis-luks-unlockers`

---

**Autor:** _Dein Name_ · **Datum:** _Datum eintragen_ · **Kontext:** _z. B. Modul / Kurs / Firma_
