# ThinkCentre-M720q-MacOS-Tahoe-EFI


OpenCore-EFI-Konfiguration für Lenovo ThinkCentre M720q mit Intel UHD Graphics 630

> **Hinweis:** Diese EFI dient als Referenz und Ausgangspunkt. Nutze eigene SMBIOS-Seriennummern und prüfe Kexte sowie `config.plist` nach macOS- oder OpenCore-Updates.

---

![Setup Übersicht](https://raw.githubusercontent.com/RAXhomelab/ThinkCentre-M720q-MacOS-Tahoe-EFI/refs/heads/main/Bildschirmfoto%202026-12-13%20um%2018.05.10.png)

## Meine Hardware-Übersicht

| Komponente | Details |
| :--- | :--- |
| **CPU** | Intel® Core™ i5-8500T |
| **GPU** | Intel® UHD Graphics 630  |
| **Mainboard / Modell** | ThinkCentre M720q |
| **RAM** | 8GB @ 2666MHz] |
| **Bootloader / Version** | OpenCore 1.0.8 |
| **Getestete macOS-Versionen** | macOS Sequoia 15.8.3 und macOS Tahoe 26.7.3 |

---

## Was funktioniert / Was nicht

* **Funktioniert:**
  * Grafikbeschleunigung / Metal
  * Audio / LAN 
  * USB-Ports


---

## Vor dem ersten Booten (Wichtig)

1. **SMBIOS generieren:** Eigene Werte für `MLB`, `SystemSerialNumber` und `SystemUUID` (sowie ggf. `ROM`) mit Tools wie *CorpNewt/GenSMBIOS* oder *OCAuxiliaryTools* erzeugen und in `PlatformInfo -> Generic` eintragen.
2. **BIOS / UEFI prüfen:** z. B. Above 4G Decoding, CSM aus, Secure Boot aus.
3. **Backup anlegen:** Immer eine funktionierende EFI auf einem separaten USB-Stick bereithalten.

---

## Ordnerstruktur (`EFI/`)

```text
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── ACPI/          # SSDTs / AML-Dateien
    ├── Drivers/       # UEFI-Treiber (.efi)
    ├── Kexts/         # Kernel-Extensions (.kext)
    ├── Resources/     # Icons / Audio / Fonts (optional)
    └── config.plist
```

---

## Changelog / Notizen


---

## Haftungsausschluss & Credits

* Nutzung auf eigene Gefahr. Keine Garantie für Datenverlust oder Boot-Probleme.
* Danke an die OpenCore- und Hackintosh-Community sowie die Entwickler der verwendeten Kexte und Tools.
