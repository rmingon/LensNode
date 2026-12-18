<div align="center">

# LensNode

**Caméra vision pour machine Pick & Place, basée sur le RISC-V WCH CH32V317**

![Status](https://img.shields.io/badge/status-prototype-orange)
![MCU](https://img.shields.io/badge/MCU-CH32V317VCT6-blue)
![Arch](https://img.shields.io/badge/arch-RISC--V-283272)
![EDA](https://img.shields.io/badge/KiCad-10-314CB0?logo=kicad&logoColor=white)
![PCB](https://img.shields.io/badge/PCB-4%20couches-2e7d32)

<img src="docs/images/3d-iso.png" alt="Rendu 3D de la carte LensNode" width="760">

</div>

---

## Présentation

**LensNode** est une carte caméra compacte conçue pour les machines de placement de composants (Pick & Place). Elle sert de caméra *up-looking* ou *down-looking* : capture des composants sur la buse, recalage des fiduciaires, contrôle d'alignement.

L'objectif est de remplacer les caméras USB génériques, souvent difficiles à intégrer mécaniquement et peu déterministes en latence, par un module dédié :

- capteur d'image piloté directement par l'interface **DVP** du microcontrôleur ;
- sortie des images via **Ethernet** (PHY intégré au CH32V317) ou **USB-C** ;
- commande d'**éclairage** (anneau LED) synchronisée avec la capture ;
- format compact (46 × 59 mm) avec **trous de fixation M3** pour un montage direct sur la tête ou le bâti.

## Caractéristiques

| Domaine | Détail |
| --- | --- |
| **Microcontrôleur** | WCH **CH32V317VCT6**, cœur RISC-V, boîtier LQFP-100 |
| **Capteur image** | Connecteur FPC 24 broches, pas de 0,5 mm (brochage type OV2640 / OV5640) |
| **Interface caméra** | DVP 8 bits (D0 à D7, PCLK, HREF, VSYNC), horloge XCLK fournie par le MCU, SCCB/I²C |
| **Réseau** | Ethernet via PHY intégré au MCU, RJ45 Hanrun HR911105A avec magnétiques et LEDs |
| **USB** | USB-C 2.0 (alimentation et données) |
| **Éclairage** | Connecteur JST-SH 6 broches : 2 sorties LED (LED_A / LED_B), I²C, 3,3 V |
| **Alimentation** | 5 V USB-C, régulateur 3,3 V (AMS1117), LDO 2,8 V (AVDD capteur), LDO ajustable (DVDD capteur) |
| **Programmation** | Connecteur 2×5 : SWD (SWDIO / SWCLK), UART de programmation, reset |
| **Boot** | Connecteur 2×3 de sélection BOOT0 / BOOT1 |
| **Divers** | Bouton reset, LED de statut, quartz HSE 3225 |
| **PCB** | 46 × 59 mm, 4 couches, 4 trous de fixation M3 |

## Architecture

```mermaid
flowchart LR
    USB[USB-C 5 V] --> LDO33[AMS1117<br/>3,3 V]
    LDO33 --> MCU
    LDO33 --> LDO28[AP2127K<br/>2,8 V AVDD]
    LDO33 --> LDOADJ[AP2127K-ADJ<br/>DVDD capteur]

    subgraph MCU[CH32V317VCT6]
        DVP[DVP 8 bits]
        ETH[PHY Ethernet]
        USBD[USB FS]
        GPIO[GPIO / I²C]
    end

    CAM[Capteur image<br/>FPC 24P] -- D0..D7, PCLK,<br/>HREF, VSYNC --> DVP
    GPIO -- XCLK, SCCB,<br/>PWDN, RESET --> CAM
    LDO28 --> CAM
    LDOADJ --> CAM
    ETH --> RJ45[RJ45]
    USBD --> USB
    GPIO --> LED[Éclairage<br/>JST-SH 6P]
```

## Schéma

<p align="center">
  <a href="docs/images/schematic.svg"><img src="docs/images/schematic.png" alt="Schéma électronique LensNode" width="100%"></a>
</p>

> Cliquer sur l'image pour ouvrir la version vectorielle. Le schéma est aussi disponible en [PDF](docs/schematic.pdf).

Points de conception notables :

- **Alimentation du capteur** : deux LDO AP2127K dédiés, activés par `CAM_EN`. L'un fournit l'AVDD 2,8 V, l'autre la tension cœur `CAM_DVDD`. Le cavalier à souder **JP1** court-circuite une résistance du pont diviseur pour adapter `CAM_DVDD` au capteur choisi (≈ 1,5 V ouvert, ≈ 1,2 V fermé).
- **Découplage** : un condensateur 100 nF par broche d'alimentation du MCU, plus un bulk 4,7 µF / 10 µF sur chaque rail.
- **Ethernet** : paires TX/RX reliées directement au PHY interne du MCU, LEDs de liaison et d'activité câblées sur les sorties LED dédiées du PHY.
- **I²C** : pull-ups 10 kΩ partagés entre le bus SCCB du capteur et le connecteur d'éclairage.

### Brochage DVP

| Signal capteur | Broche MCU | Signal capteur | Broche MCU |
| --- | --- | --- | --- |
| D0 | PA9 | D6 | PB8 |
| D1 | PA10 | D7 | PB9 |
| D2 | PC8 | HREF | PA4 |
| D3 | PC9 | VSYNC | PA5 |
| D4 | PC11 | PCLK | PA6 |
| D5 | PB6 | XCLK | PA8 (MCO) |
| RESETB | PE4 | PWDN | PE5 |
| CAM_EN | PE6 | | |

## PCB

<p align="center">
  <img src="docs/images/pcb-layout.png" alt="Routage du PCB, toutes couches cuivre" width="48%">
  &nbsp;
  <img src="docs/images/3d-top.png" alt="Rendu 3D face avant" width="48%">
</p>

- Empilement **4 couches** : signaux / plan GND (In1) / plan +3V3 (In2) / signaux.
- Le capteur et son connecteur FPC sont placés en bord de carte, à proximité immédiate des LDO caméra pour limiter le bruit sur l'AVDD.
- Le bus DVP est routé en faisceau parallèle pour garder des longueurs homogènes.
- Zone de dissipation via-stitchée sous le régulateur 3,3 V.

## Rendus 3D

<table>
  <tr>
    <td align="center"><img src="docs/images/3d-top.png" alt="Vue de dessus" width="100%"><br><sub>Face avant</sub></td>
    <td align="center"><img src="docs/images/3d-bottom.png" alt="Vue de dessous" width="100%"><br><sub>Face arrière</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="docs/images/3d-iso.png" alt="Vue isométrique" width="80%"><br><sub>Vue isométrique</sub></td>
  </tr>
</table>

## Structure du dépôt

```
LensNode/
├── hardware/
│   ├── hardware.kicad_pro    Projet KiCad
│   ├── hardware.kicad_sch    Schéma
│   └── hardware.kicad_pcb    Routage
└── docs/
    ├── schematic.pdf         Schéma imprimable
    └── images/               Captures schéma, PCB et rendus 3D
```

## Mise en route

### Ouvrir le projet

Le projet nécessite **KiCad 10** ou supérieur. Ouvrir `hardware/hardware.kicad_pro`.

### Programmer la carte

1. Relier un **WCH-LinkE** au connecteur SWD 2×5 (J3) : `SWDIO`, `SWCLK`, `GND`, `3V3`.
2. Alimenter la carte par l'USB-C.
3. Flasher avec **MounRiver Studio** ou `wlink` :

   ```sh
   wlink flash firmware.bin
   ```

À défaut de sonde, le bootloader ISP est accessible en plaçant BOOT0 à l'état haut via J1, puis en programmant par l'UART (`TX-PROG` / `RX-PROG`) ou l'USB avec `WCHISPTool`.

### Régénérer les visuels

Les images de ce README sont produites avec `kicad-cli` :

```sh
kicad-cli sch export svg -o docs/images hardware/hardware.kicad_sch
kicad-cli sch export pdf -o docs/schematic.pdf hardware/hardware.kicad_sch
kicad-cli pcb render -o docs/images/3d-top.png --side top --quality high hardware/hardware.kicad_pcb
kicad-cli pcb render -o docs/images/3d-iso.png --rotate '-40,0,30' --perspective --quality high hardware/hardware.kicad_pcb
```

## Feuille de route

- [x] Schéma électronique
- [x] Routage PCB 4 couches
- [ ] Revue DRC / ERC finale et fabrication du prototype
- [ ] Bring-up : alimentations, horloge, SWD
- [ ] Firmware : acquisition DVP et configuration SCCB du capteur
- [ ] Streaming des images (Ethernet UDP / USB)
- [ ] Synchronisation éclairage et capture
- [ ] Intégration avec OpenPnP
- [ ] Support mécanique imprimable

## Licence

À définir.
