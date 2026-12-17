# Netzwerkgebundene Festplattenverschlüsselung mit Clevis und Tang (NBDE)

> Server entsperren ihre verschlüsselte Disk nur im eigenen Netz.
> Wird eine Disk gestohlen, bleiben die Daten unlesbar.

Dieses Repository dokumentiert den Aufbau einer **Network-Bound Disk Encryption (NBDE)** in einer VMware-Laborumgebung. Es enthält eine 1:1 nachvollziehbare Schritt-für-Schritt-Anleitung, ein Testprotokoll und Hintergrundwissen.

---
## Projektziel

Ein Linux-Server (im Folgenden **Client**) hat eine vollständig verschlüsselte Systemdisk (LUKS2). Er soll beim Start **automatisch entsperrt** werden – aber **nur**, wenn er sich im eigenen Netzwerk befindet.

Dafür fragt der Client beim Booten einen **Tang-Server** im internen Netz an. Ist Tang nicht erreichbar (z. B. weil die Disk oder der ganze Server gestohlen wurde), bleibt die Disk gesperrt. Sie lässt sich dann nur noch mit der geheimen Notfall-Passphrase öffnen.


## Funktionsweise in Kürze

| Komponente | Aufgabe |
|---|---|
| **LUKS2** | Verschlüsselt die Systemdisk des Clients. Hat mehrere Schlüsselslots. |
| **Clevis** | Läuft auf dem Client. Legt einen zusätzlichen Schlüssel in einem LUKS-Slot ab, der nur mit Hilfe von Tang wiederhergestellt werden kann. |
| **Tang** | Kleiner, zustandsloser HTTP-Dienst im internen Netz. Hilft beim Wiederherstellen des Schlüssels, **kennt ihn aber selbst nie**. |
| **dracut / initramfs** | Bringt Netzwerk und Clevis schon in die frühe Bootphase, damit die Disk vor dem eigentlichen Systemstart entsperrt werden kann. |

Details zum kryptografischen Verfahren (McCallum-Relyea-Austausch) stehen in [docs/08-hintergrund-und-sicherheit.md](docs/08-hintergrund-und-sicherheit.md).

## Architektur


