# Screenshots

Lege hier deine Screenshots ab. Mit diesen Dateinamen passen sie direkt zu den Verweisen in der Anleitung.

| Datei | Kapitel | Was zeigen? |
|---|---|---|
| `02-virtual-network-editor.png` | 02 | VMnet8 mit Subnetz 192.168.100.0 |
| `02-vms-uebersicht.png` | 02 | Beide VMs in der VMware-Bibliothek |
| `03-tang-network.png` | 03 | Statische IP im Installer |
| `03-tangd-socket-status.png` | 03 | `systemctl status tangd.socket` |
| `03-tang-thumbprint.png` | 03 | `tang-show-keys` |
| `04-client-encrypt-my-data.png` | 04 | Häkchen «Encrypt my data» |
| `04-client-passphrase-prompt.png` | 04 | Passphrase-Abfrage beim ersten Boot |
| `04-client-lsblk.png` | 04 | `lsblk -f` mit `crypto_LUKS` |
| `05-clevis-bind.png` | 05 | Thumbprint-Abfrage bei `clevis luks bind` |
| `05-luksdump.png` | 05 | Zwei Keyslots und Clevis-Token |
| `05-auto-unlock-login.png` | 05 | Login-Prompt ohne Passworteingabe |
| `06-T3-auto-unlock.png` | 06 | Test T3 |
| `06-T4-passphrase-bleibt.png` | 06 | Test T4 |
| `06-T5-diebstahl-host-only.png` | 06 | Test T5 inkl. Netzwerkeinstellung |
| `06-T6-rohdisk.png` | 06 | Test T6 |

Einbinden in Markdown (Beispiel):

```markdown
![Clevis-Bindung](../screenshots/05-clevis-bind.png)
```

> 💡 Unter Windows: `Win + Shift + S` für einen Bildschirmausschnitt.
