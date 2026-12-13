# ThinkCentre-M720q-MacOS-Tahoe-EFI


OpenCore-EFI-Konfiguration für Lenovo ThinkCentre M720q mit Intel UHD Graphics 630
> [!WARNING]
> **Eingeschränkte Weiterentwicklung:** Da Intel-CPUs bzw. Intel-Macs ab **macOS 27 Golden Gate** nicht mehr unterstützt werden, wird es für diese EFI-Konfiguration keine großen neuen Funktions-Updates mehr geben (maximal noch kleinere Anpassungen oder Kext-Updates).

---

![Setup Übersicht](https://raw.githubusercontent.com/RAXhomelab/ThinkCentre-M720q-MacOS-Tahoe-EFI/refs/heads/main/Bildschirmfoto%202026-12-13%20um%2018.05.10.png)
> **Hinweis:** Diese EFI dient als Referenz und Ausgangspunkt. Nutze eigene SMBIOS-Seriennummern und prüfe Kexte sowie `config.plist` nach macOS- oder OpenCore-Updates.

## Meine Hardware-Übersicht

| Komponente | Details |
| :--- | :--- |
| **CPU** | Intel® Core™ i5-8500T |
| **GPU** | Intel® UHD Graphics 630  |
| **Mainboard / Modell** | ThinkCentre M720q |
| **RAM** | 8GB @ 2666MHz] |
| **Bootloader / Version** | OpenCore 1.0.8 |
| **neuste Getestete macOS-Version** | macOS Tahoe 26.7.3 |

---

## Was funktioniert / Was nicht

* **Funktioniert:**
  * Grafikbeschleunigung / Metal
  * Audio / LAN 
  * USB-Ports
* **Teilweise / Workarounds:**
  * AirDrop nur mit bestimmten Karten
* **Funktioniert nicht / Nicht getestet:**
  * Intel I226-V 2,5GB/s Ethernet Controller

## Getestete macOS-Versionen

| macOS Version | Status |
| :--- | :---: |
| macOS 10.14 Mojave | ❓ |
| macOS 10.15 Catalina | ❓ |
| macOS 11 Big Sur | ❓ |
| macOS 12 Monterey | ❓ |
| macOS 13 Ventura | ❓ |
| macOS 14 Sonoma | ❓ |
| macOS Sequoia 15.8.3 | ✅ |
| macOS Tahoe 26.7.3 | ✅ |
| macOS 27 Golden Gate *(Intel nicht unterstützt)* | ❌ |
| Others | N/A |

---

## Vor dem ersten Booten (Wichtig)

1. **SMBIOS generieren:** Eigene Werte für `MLB`, `SystemSerialNumber` und `SystemUUID` (sowie ggf. `ROM`) mit Tools wie *OCAuxiliaryTools* erzeugen und in `PlatformInfo -> Generic` eintragen.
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
## Troubleshooting & Lessons Learned

### 1. Boot von der internen SSD funktioniert nicht
- **Problem:** Der Rechner bootet nur vom USB-Stick, ignoriert aber die EFI auf der internen SSD.
- **Lösung:** Auf der EFI-Partition muss exakt die verschachtelte Ordnerstruktur `EFI/OC/...` liegen (nicht direkt lose Dateien oder Unterordner ohne übergeordneten `EFI`-Ordner im Root der EFI-Partition).

### 2. Rote Markierung (`apfs_aligned.efi` / Sync) in OCAuxiliaryTools
- **Problem:** Nach dem Update auf OpenCore 1.0.8 und dem Sync der Kexts/Treiber wird `apfs_aligned.efi` bzw. ein APFS-Eintrag rot markiert.
- **Lösung:** Prüfen, ob die Datei tatsächlich unter `EFI/OC/Drivers` vorhanden ist, und statt der roten Sync-Farbe auf **OC Validate** achten (0 Fehler), speichern und **Reset NVRAM** nutzen.

### 3. UI-Ruckler bei 4K 60 HDR auf YouTube
- **Problem:** Die Oberfläche laggt bei laufendem 4K-60-HDR-Video, obwohl die CPU-Auslastung niedrig ist und kaum Swap genutzt wird.
- **Lösung:** Zusammenspiel aus 8 GB RAM, iGPU-Speicher/HDR-Compositing auf der UHD 630 und Browser-Rendering. 16gb RAM wird empfohlen.


### 5. USB-Bluetooth-Dongle (Realtek)
- **Problem:** Der vorhandene Realtek-Bluetooth-5.0-Adapter läuft unter macOS nicht sinnvoll/nativ.
- **Lösung:** Stattdessen einen kompatiblen Broadcom-USB-Dongle (`BrcmPatchRAM3.kext`, `BrcmFirmwareData.kext`, `BlueToolFixup.kext`) oder ein passendes internes M.2-Modul verwenden.

### 6. 2,5-GbE-Netzwerkkarte (Intel I226-V, `en1`) mit `169.254.x.x`-IP
- **Problem:** Die Karte wird als `Intel(R) Ethernet Controller I226-V` (`0x125c`) mit geladenem `AppleIGC`-Treiber erkannt, bekommt per DHCP aber nur eine selbst zugewiesene IP (`169.254.x.x`).
- **Lösung:** **noch keine** 

---

## Changelog / Notizen


---

## Haftungsausschluss & Credits

* Nutzung auf eigene Gefahr. Keine Garantie für Datenverlust oder Boot-Probleme.
* Danke an die OpenCore- und Hackintosh-Community sowie die Entwickler der verwendeten Kexte und Tools.
