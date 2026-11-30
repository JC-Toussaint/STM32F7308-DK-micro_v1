# STM32F7308-DK — Hello World + 4 micros MEMS

Projet STM32CubeIDE pour la carte **32F7308DISCOVERY** (STM32F730I8K6). Il :

- affiche **« Hello World! »** sur l'écran LCD 240×240 ;
- acquiert en continu les **4 canaux micro** (2 paires de micros MEMS numériques) à travers le codec audio WM8994 ;
- affiche en temps réel **4 vu-mètres**, un par micro, avec leur valeur crête.

Ce projet sert de point de départ pour du traitement audio multi-micros sur la carte.

## Matériel et logiciels

| | |
|---|---|
| Carte | STMicroelectronics 32F7308DISCOVERY (STM32F7308-DK) |
| MCU | STM32F730I8K6 — Cortex-M7 à 216 MHz, **64 Ko de flash interne**, 256 Ko de RAM |
| Écran | 1,54" 240×240, contrôleur ST7789H2, relié par le FMC |
| Audio | Codec WM8994 (I2C1 + SAI2), micros MEMS numériques DMIC1 et DMIC2 |
| Flash externe | Macronix MX25L512, 64 Mo, en Quad-SPI, mappée en mémoire à 0x90000000 |
| IDE | STM32CubeIDE 2.1.1 (GCC 14.3) |
| Drivers BSP | STM32Cube_FW_F7 V1.17.4 |

## Fonctionnement

```
 DMIC1 (G/D) ─┐                       SAI2 bloc B (TDM 4 slots, 16 bits)
              ├─► WM8994 ──────────►  DMA2 Stream6 circulaire ──► mic_buffer[]
 DMIC2 (G/D) ─┘   (I2C1)                                             │
                                          IT demi-buffer / buffer plein
                                                                     ▼
                                                       App_Mic_ProcessHalf()
                                                       (valeur crête par micro)
                                                                     │
                                                    boucle principale ▼
 Écran ST7789H2 ◄── FMC ◄── App_LCD_DrawLevels()  ◄── polices lues en QSPI
```

- Fréquence d'échantillonnage : **16 kHz** par micro, blocs de 256 échantillons (16 ms).
- Format du buffer : l'échantillon `n` du micro `ch` est à `mic_buffer[n*4 + ch]`.
- Pour ajouter ton propre traitement (filtrage, beamforming, détection…), c'est dans **`App_Mic_ProcessHalf()`** de `Core/Src/main.c`.

## Compiler

1. Dans STM32CubeIDE : *File → Open Projects from File System…*, puis choisir le dossier du dépôt.
2. Lancer *Build* (configuration **Debug**).

La config Debug est compilée en **-Og** et non en -O0 : en -O0, le code ne tient pas dans les 64 Ko de flash interne.

## Flasher la carte

Le programme utilise **deux mémoires** :
- la **flash interne** (0x08000000), qui contient le code ;
- la **flash QSPI externe** (0x90000000), qui contient les polices de caractères et les données marquées `QSPI_DATA`.

Un flashage CubeIDE standard n'écrit que la flash interne. **La première fois**, et à chaque modification du contenu QSPI, il faut programmer les deux avec le loader externe de la carte :

```bat
set CUBEPROG=C:\ST\STM32CubeIDE_2.1.1\STM32CubeIDE\plugins\com.st.stm32cube.ide.mcu.externaltools.cubeprogrammer.win32_2.2.500.202603051304\tools\bin
"%CUBEPROG%\STM32_Programmer_CLI.exe" -c port=SWD mode=UR ^
  -el "%CUBEPROG%\ExternalLoader\MX25L512G_STM32F7308-DISCO.stldr" ^
  -d "Debug\STM32F7308-DK-micro_v1.elf" -v -rst
```

Adapte le chemin à ta version de CubeIDE. Ensuite, le debug classique depuis CubeIDE suffit : il reflashe uniquement la flash interne.

**Écran rouge et LED LD2 qui clignote lentement au démarrage** : la QSPI n'est pas programmée. Relance la commande ci-dessus.

## Organisation du dépôt

```
Core/                         Code applicatif (main.c, interruptions, config HAL)
Drivers/BSP/STM32F7308-Discovery/   Drivers ST de la carte : écran, audio, QSPI
Drivers/BSP/Components/       Composants : st7789h2, wm8994, mx25l512
Drivers/STM32F7xx_HAL_Driver/ HAL ST
Drivers/CMSIS/                CMSIS
Middlewares/, USB_HOST/       USB Host (généré par CubeMX)
Utilities/Fonts/              Polices du BSP (incluses par le driver LCD, à ne pas compiler à part)
STM32F730I8KX_FLASH.ld        Script de linker (mémoire QSPI, section .qspi_rodata)
STM32F7308-DK-micro_v1.ioc    Configuration STM32CubeMX
backup_original/              Fichiers d'origine générés par CubeMX, avant modification
dev-note.md                   Notes de développement détaillées
```

Tout le code ajouté se trouve dans les blocs `/* USER CODE BEGIN … */` : il est conservé quand on régénère le projet avec CubeMX.

## Points d'attention

Le détail figure dans **[dev-note.md](dev-note.md)**. En résumé :

- **MPU** : le `MPU_Config()` généré par CubeMX interdit la plage 0x60000000‑0xDFFFFFFF. `MPU_Config_FMC()` rouvre l'écran, la PSRAM, la QSPI et les registres FMC/QUADSPI. Sans ça, le programme part en MemManage fault.
- **QSPI** : les données placées en QSPI ne sont lisibles qu'après le passage en mode mappé (`App_QSPI_Init()`). Si on modifie leur contenu, il faut incrémenter `BUILD_ID` dans `main.c` puis reprogrammer la QSPI.
- **Taille** : la flash interne est utilisée à environ 81 % en -Og. Les grosses données (images, tables, sons) doivent aller en QSPI avec `QSPI_DATA`.
- **Régénération CubeMX** : après une régénération, vérifier le script de linker, les chemins d'include BSP et l'optimisation de la config Debug.

## Diagnostic

| Symptôme | Cause probable |
|---|---|
| LD1 clignote vite | Écran non détecté |
| LD2 clignote très vite | La flash QSPI ne répond pas |
| Écran rouge + LD2 lente | QSPI non programmée (voir *Flasher la carte*) |
| « Erreur init audio » | Le codec WM8994 ne répond pas |
| Bloqué dans `MemManage_Handler` | Accès refusé par le MPU : lire `mmfsr` et `mmfar` en debug |

## Licences

Les drivers et middlewares de STMicroelectronics (HAL, CMSIS, BSP, composants, USB Host, polices) sont soumis à leurs licences respectives. Les fichiers `LICENSE.txt` se trouvent dans les dossiers correspondants sous `Drivers/` et `Middlewares/`.
