# Notes de développement — STM32F7308-DK-micro_v1

Carte : **32F7308DISCOVERY** (STM32F730I8K6, 216 MHz, 64 Ko de flash interne, 256 Ko de RAM)
Outils : STM32CubeIDE 2.1.1, GCC 14.3, firmware STM32Cube F7 V1.17.4 (pour les drivers BSP)

## 1. Ce que fait le programme

- Affiche **« Hello World! »** sur l'écran 240×240 (contrôleur ST7789H2, piloté par le FMC).
- Lit les **4 canaux micro** (2 paires de micros MEMS numériques DMIC1 et DMIC2) à travers le codec **WM8994** et le **SAI2** en TDM 4 slots, à **16 kHz**, avec un DMA circulaire.
- Affiche **4 vu-mètres** (M1 à M4) avec la valeur crête de chaque micro.

## 2. Organisation du code

| Fichier | Rôle |
|---|---|
| `Core/Src/main.c` | Application (tout est dans les blocs `USER CODE`) |
| `Core/Src/stm32f7xx_it.c` | Handlers `DMA2_Stream6_IRQHandler`, `EXTI15_10_IRQHandler`, diagnostic du MemManage |
| `Core/Inc/main.h` | Macro `QSPI_DATA` |
| `STM32F730I8KX_FLASH.ld` | Mémoire `QSPI` et section `.qspi_rodata` |
| `Drivers/BSP/STM32F7308-Discovery/` | Drivers ST de la carte : `discovery`, `lcd`, `audio`, `qspi` |
| `Drivers/BSP/Components/` | `st7789h2` (écran), `wm8994` (codec audio), `mx25l512` (flash QSPI), `Common` |
| `Utilities/Fonts/` | Polices du BSP, **incluses par `stm32f7308_discovery_lcd.c`**. Ne pas les ajouter à la compilation, sinon les symboles sont définis deux fois. |
| `backup_original/` | Fichiers d'origine avant toute modification |

Fonctions principales de `main.c` :
- `MPU_Config_FMC()` : ouvre les zones mémoire externes dans le MPU (voir §4).
- `App_QSPI_Init()` et `App_QSPI_CheckContent()` : activent le mapping mémoire de la QSPI et vérifient la signature (voir §5).
- `App_LCD_Init()` : initialise l'écran et dessine le texte et les cadres.
- `App_Mic_Init()` : initialise le codec et le SAI, puis lance l'enregistrement DMA.
- `App_Mic_ProcessHalf()` : **c'est là qu'on ajoute son propre traitement audio** (appelée sous interruption tous les 256 échantillons, soit 16 ms).
- `App_LCD_DrawLevels()` : dessine les vu-mètres, depuis la boucle principale.

L'ordre d'initialisation compte. Dans `USER CODE 2`, on libère d'abord le SAI configuré par CubeMX, puis on initialise la QSPI et on vérifie sa signature, ensuite l'écran, et enfin les micros.

## 3. Les micros

- Format du buffer `mic_buffer` : les trames sont entrelacées. L'échantillon `n` du micro `ch` est à `mic_buffer[n*4 + ch]`.
- Correspondance des slots selon le driver ST : slot 0 = DMIC1 gauche, slot 1 = DMIC2 gauche, slot 2 = DMIC1 droite, slot 3 = DMIC2 droite.
- Gain : `BSP_AUDIO_IN_SetVolume(85)`. L'échelle va de 0 (muet) à 80 (0 dB) puis à 100 (+17,6 dB).
- Le BSP **remplace** la config SAI2 de CubeMX : TDM 4 slots, maître en réception, horloge passée sur PLLI2S. C'est pour ça que `hsai_BlockA2` et `hsai_BlockB2` sont désinitialisés juste avant.
- Le BSP active l'interruption `EXTI15_10` (broche SAI2_INT, PG15) sans fournir de handler. Le projet en ajoute un minimal dans `stm32f7xx_it.c`, qui ne fait qu'acquitter les drapeaux. **Si un jour tu actives EXTI15_10 dans CubeMX, supprime ce handler**, sinon il sera défini deux fois.
- Les callbacks `BSP_AUDIO_IN_HalfTransfer_CallBack` et `BSP_AUDIO_IN_TransferComplete_CallBack` tournent sous interruption : il faut y rester bref.
- Le buffer DMA est en DTCM (0x2000xxxx), une zone sans cache. Si on active un jour le D-cache, il faudra veiller à la cohérence du cache ou placer le buffer dans une zone non cacheable.

## 4. MPU — piège n°1 (MemManage fault)

Le `MPU_Config()` généré par CubeMX crée une région 0 « no access » de 4 Go, avec un masque de sous-régions `0x87`. Il **interdit toute la plage 0x60000000‑0xDFFFFFFF**. `MPU_Config_FMC()`, appelée dans `USER CODE Init` donc avant `MX_FMC_Init()`, rouvre les zones nécessaires :

| Région | Adresse | Taille | Usage | Attributs |
|---|---|---|---|---|
| 1 | 0x60000000 | 512 Ko | PSRAM (FMC NE1) | Normale, non cacheable |
| 2 | 0x64000000 | 512 Ko | Écran LCD (FMC NE2) | Device |
| 3 | 0x90000000 | 64 Mo | Flash QSPI mappée en mémoire | Lecture seule, non exécutable |
| 4 | 0xA0000000 | 8 Ko | **Registres FMC (0xA0000000) + QUADSPI (0xA0001000)** | Device |

C'est la région 4 qui manquait au départ : sans elle, le programme part en MemManage dès `MX_FMC_Init()`. Le projet CubeMX d'origine avait déjà ce problème.

Pour diagnostiquer un MemManage fault, `MemManage_Handler` copie deux registres dans des variables :
- `mmfsr` (octet MMFSR de `SCB->CFSR`) : si le bit 7 vaut 1, `mmfar` contient l'adresse fautive ; si le bit 0 vaut 1, c'est une tentative d'exécution de code dans une zone interdite.
- `mmfar` (`SCB->MMFAR`).

Ces deux variables se lisent dans la vue *Variables*. CubeIDE propose aussi *Window → Show View → Fault Analyzer*.

## 5. Flash QSPI externe (MX25L512, 64 Mo) — piège n°2 (police illisible)

### Principe
- Le code reste en flash interne. Les **données constantes volumineuses** vont en QSPI, mappée à 0x90000000.
- La section `.qspi_rodata` du linker est placée **avant `.rodata`**, parce que le linker retient la première règle qui correspond. Elle contient :
  - les tables des polices (`*(.rodata.Font*_Table)`, environ 11 Ko) ;
  - tout ce qui est marqué `QSPI_DATA`, par exemple : `QSPI_DATA const uint8_t mon_image[] = { ... };`
- Ces données ne sont **lisibles qu'après** `BSP_QSPI_EnableMemoryMappedMode()`, appelée par `App_QSPI_Init()`. Il ne faut donc rien afficher avant.
- Le BSP reprend la main sur le QUADSPI configuré par CubeMX (`hqspi` est désinitialisé). Il passe la flash en mode QPI avec des adresses sur 4 octets, puis active le mapping mémoire.

### Programmer la QSPI
Un flashage CubeIDE « classique » **n'écrit que la flash interne**. Si la QSPI n'est pas programmée, elle contient encore la démo d'usine. Le programme dessine alors ces octets comme des caractères, ce qui donne des glyphes illisibles qui ressemblent à une écriture étrangère.

Loader externe à utiliser : `MX25L512G_STM32F7308-DISCO.stldr`. Il se trouve dans
`C:\ST\STM32CubeIDE_2.1.1\STM32CubeIDE\plugins\com.st.stm32cube.ide.mcu.externaltools.cubeprogrammer.win32_2.2.500.202603051304\tools\bin\ExternalLoader\`

**Méthode qui a fonctionné : la ligne de commande.** Faire d'abord *Build*, puis :
```
"C:\ST\STM32CubeIDE_2.1.1\STM32CubeIDE\plugins\com.st.stm32cube.ide.mcu.externaltools.cubeprogrammer.win32_2.2.500.202603051304\tools\bin\STM32_Programmer_CLI.exe" -c port=SWD mode=UR -el "C:\ST\STM32CubeIDE_2.1.1\STM32CubeIDE\plugins\com.st.stm32cube.ide.mcu.externaltools.cubeprogrammer.win32_2.2.500.202603051304\tools\bin\ExternalLoader\MX25L512G_STM32F7308-DISCO.stldr" -d "C:\Users\toussaij\Documents\STM32dev\STM32F7308-DK-micro_v1\Debug\STM32F7308-DK-micro_v1.elf" -v -rst
```
Cette commande programme la flash interne et la QSPI, vérifie l'écriture, puis redémarre la carte. Ensuite, les sessions de debug CubeIDE ne reflashent que la flash interne, et le contenu de la QSPI reste en place.

**Il faut relancer cette commande à chaque modification du contenu QSPI** : polices, nouvelles données `QSPI_DATA`, etc.

Autre méthode possible : dans *Debug Configurations → Debugger → External loaders → Add…*. Le loader n'apparaissait pas dans la liste de CubeIDE 2.1.1 ; on peut essayer de pointer directement le fichier `.stldr`.

### Auto-test au démarrage
- La chaîne `"QSPI-DATA-v1"` est stockée **à la fois** en QSPI (`qspi_build_id`) et en flash interne (`flash_build_id`), et `App_QSPI_CheckContent()` les compare.
- Si elles diffèrent, l'écran devient **rouge** et **LD2 clignote lentement**. Cela veut dire que la QSPI n'est pas programmée ; il faut relancer la commande ci-dessus.
- **Quand on modifie le contenu de la section QSPI, il faut incrémenter `BUILD_ID`** (dans `USER CODE PV` de `main.c`) **puis reprogrammer la QSPI**. Sinon, un ancien contenu ne serait pas détecté.
- Pour vérifier à la main : dans la vue *Memory* à l'adresse 0x90000000, on doit trouver 12 octets à `00` (l'espace de Font12), puis `00 10 10 10 10 10 00 00 10 00 00 00` (le « ! »).

## 6. Taille du code — piège n°3

- La flash interne ne fait que **64 Ko**. Le projet CubeMX généré avec tous les périphériques de la carte (USB Host compris) occupait déjà 54,6 Ko en -O0.
- Avec l'écran et l'audio, une compilation en -O0 atteint environ 83 Ko et **ne tient plus**.
- La config **Debug a été passée en -Og** (optimisation prévue pour le debug), soit environ 53 Ko (81 %). La config Release reste en -Os, environ 44 Ko.
- Pistes si on manque encore de place :
  - mettre plus de données en QSPI avec `QSPI_DATA` ;
  - retirer dans CubeMX les périphériques inutilisés (ADC, UART, SPI, TIM, USB Host…) ;
  - aller vers l'architecture des exemples ST, où le code entier s'exécute en QSPI. Elle repose sur le bootloader `Projects/STM32F7308-DISCO/Templates/ExtMem_Boot` en flash interne. Dans ce cas, les routines critiques (audio) seraient à placer en RAM ITCM.

## 7. Régénération avec CubeMX

- Le code applicatif est dans les blocs `USER CODE`, que CubeMX conserve.
- Le **`MPU_Config()` généré** garde la région 0 « no access ». Les régions ajoutées par `MPU_Config_FMC()` restent nécessaires.
- `MX_SAI2_Init()` et `MX_QUADSPI_Init()` sont toujours générés et appelés. Ils sont ensuite désinitialisés et remplacés par le BSP. On pourrait les désactiver dans le `.ioc`.
- Après une régénération, vérifier :
  - le script de linker : la mémoire `QSPI` et la section `.qspi_rodata` ;
  - les chemins d'include du `.cproject` : `../Drivers/BSP/STM32F7308-Discovery` et `../Drivers/BSP/Components/Common` ;
  - l'optimisation de la config Debug (-Og).

## 8. Diagnostic par les LED

| Symptôme | Cause |
|---|---|
| LD1 clignote vite (100 ms) | Écran non détecté (`BSP_LCD_Init` a échoué) |
| LD2 clignote très vite (50 ms) | La flash QSPI ne répond pas (`BSP_QSPI_Init` ou passage en mode mappé échoué) |
| Écran rouge + LD2 lente (500 ms) | QSPI non programmée ou périmée (voir §5) |
| Texte rouge « Erreur init audio » | Le codec WM8994 ne répond pas |
| Bloqué dans `MemManage_Handler` | Accès refusé par le MPU (voir §4, lire `mmfsr` et `mmfar`) |
