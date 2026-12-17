# Testprotokoll – NBDE mit Clevis und Tang

[⬅ Zurück zur Übersicht](README.md) · Testbeschreibungen: [docs/06-tests-und-diebstahl-simulation.md](docs/06-tests-und-diebstahl-simulation.md)

| | |
|---|---|
| **Getestet von** | _Name_ |
| **Datum** | _TT.MM.JJJJ_ |
| **Rocky-Linux-Version** | _Ausgabe von `cat /etc/rocky-release`_ |
| **Clevis-Version** | _Ausgabe von `rpm -q clevis`_ |
| **Tang-Version** | _Ausgabe von `rpm -q tang`_ |
| **Client-IP** | _z. B. 192.168.100.130_ |

---

## Testfälle

| ID | Szenario | Erwartetes Ergebnis | Tatsächliches Ergebnis | Bestanden | Screenshot |
|---|---|---|---|:---:|---|
| T1 | Tang vom Client erreichbar | HTTP `200` | | ☐ | – |
| T2 | `clevis luks pass` im laufenden System | `OK` | | ☐ | – |
| T3 | Neustart im eigenen Netz, Tang läuft | Bootet ohne Passphrase-Eingabe | | ☐ | `06-T3-auto-unlock.png` |
| T4 | Neustart, Tang ausgeschaltet | Passphrase-Abfrage bleibt; Notfall-Passphrase funktioniert | | ☐ | `06-T4-passphrase-bleibt.png` |
| T5 | Neustart in fremdem Netz (Host-only) | Passphrase-Abfrage bleibt; Daten nicht zugänglich | | ☐ | `06-T5-diebstahl-host-only.png` |
| T6 | Klartextsuche auf Rohpartition | Entschlüsselt: gefunden / Rohdisk: nicht gefunden | | ☐ | `06-T6-rohdisk.png` |

---

## Beobachtungen und Probleme

_Hier festhalten, was bei der Umsetzung aufgefallen ist, welche Fehler aufgetreten sind und wie sie gelöst wurden._

| Problem | Ursache | Lösung |
|---|---|---|
| | | |

---

## Fazit

_Wurden alle Erfolgskriterien aus dem [README](README.md#projektziel) erfüllt? Was wurde gelernt? Was würde man in einer produktiven Umgebung anders machen?_
