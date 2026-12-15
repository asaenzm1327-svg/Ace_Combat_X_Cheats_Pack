# Ace Combat X: Skies of Deception — CWCheat Gameplay Pack (EUR, `UCES-00423` v1.00)

CWCheat pack for **Ace Combat X: Skies of Deception** (PSP), for use with **PPSSPP**.

This pack contains **gameplay codes only** — there are no FPS patches. Every code was built for the **European** build `UCES-00423` v1.00 (English, Japanese, French, German, Spanish, Italian, Korean). Two label versions are provided, **English** and **Spanish**, with the same codes and translated cheat names.

The instruction patches were reverse-engineered from the decrypted `UCES00423_EBOOT.BIN` and verified word-by-word against it. The data writes (money, ammo, mission points) target fixed runtime fields in `.bss`; those fields are not stored in the ELF, so they are taken from the community **CWCheat Database Plus** set and documented as such.

---

## English Version

### What is included

| Region | Game ID | Version | English file | Spanish file |
|---|---|---|---|---|
| EUR | `UCES-00423` | v1.00 | `Ace_Combat_X_Skies_of_Deception/ACX_English/UCES00423.ini` | `Ace_Combat_X_Skies_of_Deception/ACX_Spanish/UCES00423.ini` |

Both INIs contain the same codes. Only the cheat names differ.

### Language versions

The game stores all of its text in the same executable, and the codes patch fixed instructions and fixed memory fields, so the addresses do **not** depend on the in-game language. `ACX_English` and `ACX_Spanish` exist only so the PPSSPP cheat menu can be read in your preferred language, following the same organization as the other packs in this account: **one language, one INI**.

### Codes

| Code | What it does | Type |
|---|---|---|
| **Money (99,999,999)** | Sets the money field to 99,999,999. | Data write (`.bss`) |
| **Mission Points (Max)** | Sets the mission-points field to `0x6FFFFFFF`. | Data write (`.bss`) |
| **Machine Gun Ammo (999)** | Sets the machine-gun ammo field to 999 (16-bit). | Data write (`.bss`) |
| **Missiles (99)** | Sets the missile count byte to 99. | Data write (`.bss`) |
| **Special Weapons (99)** | Sets the special-weapon count byte to 99. | Data write (`.bss`) |
| **Infinite Missiles** | NOPs the missile-count decrement, so the count never drops. | Instruction patch (verified) |
| **Infinite Special Weapons** | NOPs the special-weapon-count decrement, so the count never drops. | Instruction patch (verified) |
| **Disable Map Borders** | NOPs the four boundary checks that set the out-of-bounds flag `0x800`, so no "return to the battlefield" warning is triggered. | Instruction patch (verified) |
| **Remove Analog Deadzone** | NOPs the store that forces the analog axis to zero inside the deadzone, so the stick responds over its full travel. | Instruction patch (verified) |
| **[De-Activate]** | Writes the exact original instruction words back for every persistent instruction patch. | Restore block |

All cheats are `_C0`, i.e. **disabled by default**. The restore block is also `_C0`.

### CWCheat address table

`_L 0x20XXXXXX 0xVVVVVVVV` writes 32 bits, `_L 0x10XXXXXX` writes 16 bits and `_L 0x00XXXXXX` writes 8 bits. CWCheat address = ELF virtual address + `0x4000`.

| Code | CW address | Width | Value | ELF vaddr |
|---|---|---|---|---|
| Money (99,999,999) | `0x20280E38` | 32-bit | `0x05F5E100` | `0x27CE38` (`.bss`) |
| Mission Points (Max) | `0x20280C4C` | 32-bit | `0x6FFFFFFF` | `0x27CC4C` (`.bss`) |
| Machine Gun Ammo (999) | `0x1028BC24` | 16-bit | `0x000003E7` | `0x287C24` (`.bss`) |
| Missiles (99) | `0x0028BA12` | 8-bit | `0x00000063` | `0x287A12` (`.bss`) |
| Special Weapons (99) | `0x0028BA13` | 8-bit | `0x00000063` | `0x287A13` (`.bss`) |
| Infinite Missiles | `0x20079954` | 32-bit | `0x00000000` | `0x75954` (`.text`) |
| Infinite Special Weapons | `0x200782C0` | 32-bit | `0x00000000` | `0x742C0` (`.text`) |
| Disable Map Borders — A | `0x2015EB10` | 32-bit | `0x00000000` | `0x15AB10` (`.text`) |
| Disable Map Borders — B | `0x2015EB34` | 32-bit | `0x00000000` | `0x15AB34` (`.text`) |
| Disable Map Borders — C | `0x2015EB58` | 32-bit | `0x00000000` | `0x15AB58` (`.text`) |
| Disable Map Borders — D | `0x2015EB7C` | 32-bit | `0x00000000` | `0x15AB7C` (`.text`) |
| Remove Analog Deadzone | `0x201D81DC` | 32-bit | `0x00000000` | `0x1D41DC` (`.text`) |

### Verified original instructions

Every instruction patch was checked against `UCES00423_EBOOT.BIN` before writing the INI. The `[De-Activate]` block reuses these exact words.

| ELF vaddr | Original word | Disassembly | Patch |
|---|---|---|---|
| `0x75954` | `0x2442FFFF` | `addiu $v0, $v0, -1` | `0x00000000` (NOP) |
| `0x742C0` | `0x2442FFFF` | `addiu $v0, $v0, -1` | `0x00000000` (NOP) |
| `0x15AB10` | `0x4501001E` | `bc1t 0x15AB8C` | `0x00000000` (NOP) |
| `0x15AB34` | `0x45010015` | `bc1t 0x15AB8C` | `0x00000000` (NOP) |
| `0x15AB58` | `0x4501000C` | `bc1t 0x15AB8C` | `0x00000000` (NOP) |
| `0x15AB7C` | `0x45010003` | `bc1t 0x15AB8C` | `0x00000000` (NOP) |
| `0x1D41DC` | `0xA0400000` | `sb $zero, ($v0)` | `0x00000000` (NOP) |

### How it was done

1. Started from the decrypted `UCES00423_EBOOT.BIN` (ELF, MIPS32 little-endian). No ISO or other game data was used or distributed.
2. Parsed the ELF header and the two `PT_LOAD` segments:
   - Segment 0: file offset `0x80`, vaddr `0x0`, size `0x24DEC0`
   - Segment 1: file offset `0x24DF40`, vaddr `0x24DEC0`, file size `0x13388`

   Both map with the same rule, **file offset = ELF vaddr + `0x80`**, which was verified against every section (`.text`, `.rodata`, `.data`).
3. Applied the PSP/CWCheat address relation:
   - PSP user load base: `0x08804000`
   - CWCheat base: `0x08800000`
   - **CWCheat address = ELF vaddr + `0x4000`**
4. Located the ammo counters by disassembling the weapon-fire routines with **Capstone** (MIPS32 LE). The missile count is a byte read with `lbu $v0, 2(...)`, decremented with `addiu $v0, $v0, -1` and written back with `sb`; the special-weapon count is the same pattern at offset `3`. The two decrement sites (`0x75954` and `0x742C0`) match the community data fields `0x28BA12` and `0x28BA13`, which confirmed the mapping.
5. Located the out-of-bounds check by scanning for the `0x800` flag store. Four `bc1t` branches (`0x15AB10`, `0x15AB34`, `0x15AB58`, `0x15AB7C`) jump to the block that ORs `0x800` into the status word; NOPing all four means the flag is never set, so the map-border warning/return logic is disabled.
6. Located the analog deadzone by disassembling the stick-normalisation routine at `0x1D4194`–`0x1D41DC`. Values in the range `-0x2F <= x < 0x30` are zeroed by `sb $zero, ($v0)`; NOPing that store lets the raw axis value through.
7. Verified **every original instruction word** against the ELF (`0x2442FFFF`, `0x4501001E`, `0x45010015`, `0x4501000C`, `0x45010003`, `0xA0400000`) and reused those exact words in the `[De-Activate]` block.
8. For the data writes, the EUR entries of **CWCheat Database Plus** were used as the reference. These fields live in `.bss` (vaddr `0x261280`–`0x39C2F0`), which is zero-initialised at load and is **not file-backed**, so their original values cannot be read from the ELF. They are stable fixed addresses, not dynamic pointers, and are written with the correct width (32-bit money/points, 16-bit machine gun, 8-bit missile/special bytes) so that adjacent fields are not overwritten.
9. Cross-region porting by byte-exact context matching was **not** performed: the USA (`ULUS-10176`) and Japanese (`ULJS-00086`) EBOOT files were not available, and downloading copyrighted game executables was out of scope. All codes here are EUR-derived and EUR-only.
10. Split the final codes into English and Spanish label versions with the same addresses.

### Files

```
Ace_Combat_X_Cheats_Pack/
├── README.md
└── Ace_Combat_X_Skies_of_Deception/
    ├── ACX_English/
    │   └── UCES00423.ini      (EUR, English labels)
    └── ACX_Spanish/
        └── UCES00423.ini      (EUR, Spanish labels)
```

### How to use in PPSSPP

1. Open PPSSPP and go to **Settings → System**, then enable **"Enable cheats"**.
2. Locate your emulator directory and open the `PSP` folder.
3. Inside `PSP`, open (or create) the `Cheats` folder.
4. Copy the `.ini` for the language you want into that `Cheats` folder:
   - English labels: `ACX_English/UCES00423.ini`
   - Spanish labels: `ACX_Spanish/UCES00423.ini`
5. Start the game, pause it, open the **Cheats** menu and enable the codes you want. All codes start disabled.

### Important notes

- **Disabling a cheat does not undo it.** PPSSPP stops applying the code, but values already written remain in memory. For the instruction patches, enable `[De-Activate]` to write the original instructions back (then disable the patch and the restore block).
- Do **not** enable a patch and `[De-Activate]` at the same time. Enable the restore block only after you have disabled the patch, and disable the restore block afterwards.
- The English and Spanish INIs share the same file name, so keep only **one** of them in the `Cheats` folder at a time (they overwrite each other).
- The money code uses the EUR database address `0x20280E38`. Some community lists report `0x20280E78` for this build; if the money value does not change in-game, that variant is the alternative. Do not enable both at once.
- `Mission Points (Max)` and the money/ammo codes are data writes to `.bss`. They cannot be verified against the ELF because those fields are not stored in it; they come from the EUR community set and are stable fixed addresses.
- `Disable Map Borders` removes the out-of-bounds warning/return logic. If a mission script depends on that return, keep the code disabled for that mission.
- `Remove Analog Deadzone` affects all analog input, including menus that read the stick; this is intended.
- The codes target **EUR `UCES-00423` v1.00** only. USA (`ULUS-10176`) and Japanese (`ULJS-00086`) builds have different addresses and are not covered.
- No game files are included in this repository.

### Tools used

- **PPSSPP** — decrypted EBOOT extraction and cheat testing environment
- **Python 3** — ELF parsing, address mapping, pattern scanning and CWCheat line generation
- **Capstone Engine** — MIPS32 little-endian disassembly
- **Git / GitHub** — version control and distribution

### Credits

- **AM SA ([@asaenzm1327-svg](https://github.com/asaenzm1327-svg))** — ELF analysis, disassembly, verification of every instruction patch, generation of the English/Spanish INIs, documentation and pack authoring.
- **CWCheat Database Plus** ([Saramagrean/CWCheat-Database-Plus-](https://github.com/Saramagrean/CWCheat-Database-Plus-), also mirrored by [skyksit/ppsspp-cheat](https://github.com/skyksit/ppsspp-cheat)) — EUR gameplay data codes used as the reference for money, mission points and ammo.
- **GameHacking.org** — EUR entry `game/106478` and USA entry `game/106881`, used to cross-check the money and special-weapon addresses.
- **Capstone Engine** and **PPSSPP** projects for their open-source tools.
- The PSP/PPSSPP homebrew community for documenting the CWCheat format and address mapping.

### Legal notice

This pack contains only cheat codes and documentation. It does not include game code, ISOs, EBOOT files or copyrighted assets. Use it only with a copy of the game that you legally own.

---

## Versión en Español

### Qué incluye

Pack CWCheat para **Ace Combat X: Skies of Deception** (PSP), para usar con **PPSSPP**.

Este pack contiene **solo códigos de jugabilidad** — no hay parches de FPS. Todos los códigos están hechos para la versión **europea** `UCES-00423` v1.00 (inglés, japonés, francés, alemán, español, italiano, coreano). Se incluyen dos versiones de etiquetas, **inglés** y **español**, con los mismos códigos y los nombres de truco traducidos.

Los parches de instrucciones se obtuvieron por ingeniería inversa del `UCES00423_EBOOT.BIN` desencriptado y se verificaron palabra por palabra contra él. Las escrituras de datos (dinero, munición, puntos de misión) apuntan a campos fijos en `.bss`; esos campos no están guardados en el ELF, así que se tomaron del conjunto comunitario **CWCheat Database Plus** y se documentan como tales.

### Qué incluye cada archivo

| Región | ID del juego | Versión | Archivo en inglés | Archivo en español |
|---|---|---|---|---|
| EUR | `UCES-00423` | v1.00 | `Ace_Combat_X_Skies_of_Deception/ACX_English/UCES00423.ini` | `Ace_Combat_X_Skies_of_Deception/ACX_Spanish/UCES00423.ini` |

Ambos INI contienen los mismos códigos. Solo cambian los nombres de los trucos.

### Versiones de idioma

El juego guarda todos sus textos en el mismo ejecutable, y los códigos parchean instrucciones fijas y campos de memoria fijos, por lo que las direcciones **no** dependen del idioma del juego. `ACX_English` y `ACX_Spanish` existen solo para que el menú de trucos de PPSSPP se pueda leer en el idioma que prefieras, siguiendo la misma organización que los demás packs de esta cuenta: **un idioma, un INI**.

### Códigos

| Código | Qué hace | Tipo |
|---|---|---|
| **Dinero (99.999.999)** | Fija el campo de dinero en 99.999.999. | Escritura de datos (`.bss`) |
| **Puntos de Misión al Máximo** | Fija el campo de puntos de misión en `0x6FFFFFFF`. | Escritura de datos (`.bss`) |
| **Munición de Ametralladora (999)** | Fija la munición de ametralladora en 999 (16 bits). | Escritura de datos (`.bss`) |
| **Misiles (99)** | Fija el contador de misiles en 99. | Escritura de datos (`.bss`) |
| **Armas Especiales (99)** | Fija el contador de armas especiales en 99. | Escritura de datos (`.bss`) |
| **Misiles Infinitos** | Convierte en NOP el decremento del contador de misiles, así nunca baja. | Parche de instrucción (verificado) |
| **Armas Especiales Infinitas** | Convierte en NOP el decremento del contador de armas especiales, así nunca baja. | Parche de instrucción (verificado) |
| **Desactivar Bordes del Mapa** | Convierte en NOP las cuatro comprobaciones de límite que activan la bandera de fuera de zona `0x800`, así no se dispara el aviso de "volver al campo de batalla". | Parche de instrucción (verificado) |
| **Quitar Zona Muerta del Analógico** | Convierte en NOP el almacenamiento que fuerza el eje del analógico a cero dentro de la zona muerta, así el stick responde en todo su recorrido. | Parche de instrucción (verificado) |
| **[Desactivar]** | Vuelve a escribir las palabras de instrucción originales exactas de cada parche persistente. | Bloque de restauración |

Todos los trucos son `_C0`, es decir, **desactivados por defecto**. El bloque de restauración también es `_C0`.

### Tabla de direcciones CWCheat

`_L 0x20XXXXXX 0xVVVVVVVV` escribe 32 bits, `_L 0x10XXXXXX` escribe 16 bits y `_L 0x00XXXXXX` escribe 8 bits. Dirección CWCheat = dirección virtual ELF + `0x4000`.

| Código | Dirección CW | Ancho | Valor | vaddr ELF |
|---|---|---|---|---|
| Dinero (99.999.999) | `0x20280E38` | 32 bits | `0x05F5E100` | `0x27CE38` (`.bss`) |
| Puntos de Misión al Máximo | `0x20280C4C` | 32 bits | `0x6FFFFFFF` | `0x27CC4C` (`.bss`) |
| Munición de Ametralladora (999) | `0x1028BC24` | 16 bits | `0x000003E7` | `0x287C24` (`.bss`) |
| Misiles (99) | `0x0028BA12` | 8 bits | `0x00000063` | `0x287A12` (`.bss`) |
| Armas Especiales (99) | `0x0028BA13` | 8 bits | `0x00000063` | `0x287A13` (`.bss`) |
| Misiles Infinitos | `0x20079954` | 32 bits | `0x00000000` | `0x75954` (`.text`) |
| Armas Especiales Infinitas | `0x200782C0` | 32 bits | `0x00000000` | `0x742C0` (`.text`) |
| Desactivar Bordes del Mapa — A | `0x2015EB10` | 32 bits | `0x00000000` | `0x15AB10` (`.text`) |
| Desactivar Bordes del Mapa — B | `0x2015EB34` | 32 bits | `0x00000000` | `0x15AB34` (`.text`) |
| Desactivar Bordes del Mapa — C | `0x2015EB58` | 32 bits | `0x00000000` | `0x15AB58` (`.text`) |
| Desactivar Bordes del Mapa — D | `0x2015EB7C` | 32 bits | `0x00000000` | `0x15AB7C` (`.text`) |
| Quitar Zona Muerta del Analógico | `0x201D81DC` | 32 bits | `0x00000000` | `0x1D41DC` (`.text`) |

### Instrucciones originales verificadas

Cada parche de instrucción se comprobó contra `UCES00423_EBOOT.BIN` antes de escribir el INI. El bloque `[Desactivar]` reutiliza estas palabras exactas.

| vaddr ELF | Palabra original | Desensamblado | Parche |
|---|---|---|---|
| `0x75954` | `0x2442FFFF` | `addiu $v0, $v0, -1` | `0x00000000` (NOP) |
| `0x742C0` | `0x2442FFFF` | `addiu $v0, $v0, -1` | `0x00000000` (NOP) |
| `0x15AB10` | `0x4501001E` | `bc1t 0x15AB8C` | `0x00000000` (NOP) |
| `0x15AB34` | `0x45010015` | `bc1t 0x15AB8C` | `0x00000000` (NOP) |
| `0x15AB58` | `0x4501000C` | `bc1t 0x15AB8C` | `0x00000000` (NOP) |
| `0x15AB7C` | `0x45010003` | `bc1t 0x15AB8C` | `0x00000000` (NOP) |
| `0x1D41DC` | `0xA0400000` | `sb $zero, ($v0)` | `0x00000000` (NOP) |

### Cómo se hizo

1. Se partió del `UCES00423_EBOOT.BIN` desencriptado (ELF, MIPS32 little-endian). No se usó ni se distribuyó ninguna ISO ni otro dato del juego.
2. Se parsearon la cabecera ELF y los dos segmentos `PT_LOAD`:
   - Segmento 0: offset de archivo `0x80`, vaddr `0x0`, tamaño `0x24DEC0`
   - Segmento 1: offset de archivo `0x24DF40`, vaddr `0x24DEC0`, tamaño de archivo `0x13388`

   Ambos se mapean con la misma regla, **offset de archivo = vaddr ELF + `0x80`**, verificada contra todas las secciones (`.text`, `.rodata`, `.data`).
3. Se aplicó la relación de direcciones PSP/CWCheat:
   - Base de carga de usuario PSP: `0x08804000`
   - Base CWCheat: `0x08800000`
   - **Dirección CWCheat = vaddr ELF + `0x4000`**
4. Se localizaron los contadores de munición desensamblando las rutinas de disparo con **Capstone** (MIPS32 LE). El contador de misiles es un byte que se lee con `lbu $v0, 2(...)`, se decrementa con `addiu $v0, $v0, -1` y se guarda con `sb`; el de armas especiales sigue el mismo patrón en el offset `3`. Los dos sitios de decremento (`0x75954` y `0x742C0`) coinciden con los campos comunitarios `0x28BA12` y `0x28BA13`, lo que confirmó el mapeo.
5. Se localizó la comprobación de fuera de zona buscando el almacenamiento de la bandera `0x800`. Cuatro ramas `bc1t` (`0x15AB10`, `0x15AB34`, `0x15AB58`, `0x15AB7C`) saltan al bloque que hace OR de `0x800` en la palabra de estado; convertir las cuatro en NOP hace que la bandera nunca se active, así se desactiva el aviso/retorno de borde del mapa.
6. Se localizó la zona muerta del analógico desensamblando la rutina de normalización en `0x1D4194`–`0x1D41DC`. Los valores en el rango `-0x2F <= x < 0x30` se ponen a cero con `sb $zero, ($v0)`; convertir ese almacenamiento en NOP deja pasar el valor crudo del eje.
7. Se verificó **cada palabra de instrucción original** contra el ELF (`0x2442FFFF`, `0x4501001E`, `0x45010015`, `0x4501000C`, `0x45010003`, `0xA0400000`) y se reutilizaron esas palabras exactas en el bloque `[Desactivar]`.
8. Para las escrituras de datos se tomaron como referencia las entradas EUR de **CWCheat Database Plus**. Esos campos viven en `.bss` (vaddr `0x261280`–`0x39C2F0`), que se inicializa a cero al cargar y **no está respaldado por el archivo**, por lo que sus valores originales no se pueden leer del ELF. Son direcciones fijas estables, no punteros dinámicos, y se escriben con el ancho correcto (32 bits dinero/puntos, 16 bits ametralladora, 8 bits misiles/especiales) para no sobrescribir campos adyacentes.
9. **No** se hizo port entre regiones por coincidencia exacta de contexto: no se disponía de los EBOOT de USA (`ULUS-10176`) ni de Japón (`ULJS-00086`), y descargar ejecutables con derechos de autor quedaba fuera del alcance. Todos los códigos son derivados de EUR y solo para EUR.
10. Los códigos finales se dividieron en versiones de etiquetas en inglés y español con las mismas direcciones.

### Archivos

```
Ace_Combat_X_Cheats_Pack/
├── README.md
└── Ace_Combat_X_Skies_of_Deception/
    ├── ACX_English/
    │   └── UCES00423.ini      (EUR, etiquetas en inglés)
    └── ACX_Spanish/
        └── UCES00423.ini      (EUR, etiquetas en español)
```

### Cómo usar en PPSSPP

1. Abre PPSSPP, ve a **Ajustes → Sistema** y activa **"Habilitar trucos"**.
2. Localiza el directorio del emulador y abre la carpeta `PSP`.
3. Dentro de `PSP`, abre (o crea) la carpeta `Cheats`.
4. Copia el `.ini` del idioma que quieras dentro de esa carpeta `Cheats`:
   - Etiquetas en inglés: `ACX_English/UCES00423.ini`
   - Etiquetas en español: `ACX_Spanish/UCES00423.ini`
5. Inicia el juego, pausa la partida, abre el menú **Trucos** y activa los códigos que quieras. Todos empiezan desactivados.

### Notas importantes

- **Desactivar un truco no lo deshace.** PPSSPP deja de aplicar el código, pero los valores ya escritos permanecen en memoria. Para los parches de instrucciones, activa `[Desactivar]` para volver a escribir las instrucciones originales (luego desactiva el parche y el bloque de restauración).
- **No** actives un parche y `[Desactivar]` a la vez. Activa el bloque de restauración solo después de haber desactivado el parche, y desactívalo después.
- Los INI en inglés y español comparten el mismo nombre de archivo, así que mantén solo **uno** de ellos en la carpeta `Cheats` a la vez (se sobrescriben entre sí).
- El código de dinero usa la dirección EUR de la base de datos `0x20280E38`. Algunas listas comunitarias indican `0x20280E78` para esta versión; si el dinero no cambia en el juego, esa variante es la alternativa. No actives las dos a la vez.
- `Puntos de Misión al Máximo` y los códigos de dinero/munición son escrituras de datos en `.bss`. No se pueden verificar contra el ELF porque esos campos no están guardados en él; provienen del conjunto comunitario EUR y son direcciones fijas estables.
- `Desactivar Bordes del Mapa` elimina el aviso/retorno de fuera de zona. Si una misión depende de ese retorno, mantén el código desactivado en esa misión.
- `Quitar Zona Muerta del Analógico` afecta a toda la entrada analógica, incluidos los menús que leen el stick; es lo esperado.
- Los códigos son solo para **EUR `UCES-00423` v1.00**. Las versiones USA (`ULUS-10176`) y Japón (`ULJS-00086`) tienen direcciones distintas y no están cubiertas.
- Este repositorio no incluye archivos del juego.

### Herramientas usadas

- **PPSSPP** — extracción del EBOOT desencriptado y entorno de prueba de trucos
- **Python 3** — parseo ELF, mapeo de direcciones, escaneo de patrones y generación de líneas CWCheat
- **Capstone Engine** — desensamblado MIPS32 little-endian
- **Git / GitHub** — control de versiones y distribución

### Créditos

- **AM SA ([@asaenzm1327-svg](https://github.com/asaenzm1327-svg))** — análisis del ELF, desensamblado, verificación de cada parche de instrucción, generación de los INI en inglés/español, documentación y autoría del pack.
- **CWCheat Database Plus** ([Saramagrean/CWCheat-Database-Plus-](https://github.com/Saramagrean/CWCheat-Database-Plus-), también espejado en [skyksit/ppsspp-cheat](https://github.com/skyksit/ppsspp-cheat)) — códigos EUR de datos usados como referencia para dinero, puntos de misión y munición.
- **GameHacking.org** — entrada EUR `game/106478` y entrada USA `game/106881`, usadas para contrastar las direcciones de dinero y armas especiales.
- Proyectos **Capstone Engine** y **PPSSPP** por sus herramientas de código abierto.
- Comunidad homebrew de PSP/PPSSPP por documentar el formato CWCheat y el mapeo de direcciones.

### Aviso legal

Este pack contiene únicamente códigos de trucos y documentación. No incluye código del juego, ISOs, archivos EBOOT ni recursos con derechos de autor. Úsalo solo con una copia del juego que poseas legalmente.

---

## Changelog

**v1.0 — December 2026**
- Initial release for EUR `UCES-00423` v1.00.
- Added verified instruction patches: Infinite Missiles, Infinite Special Weapons, Disable Map Borders and Remove Analog Deadzone, with a `[De-Activate]` / `[Desactivar]` restore block containing the exact original words.
- Added stable fixed data writes from the EUR community set: Money, Mission Points, Machine Gun Ammo, Missiles and Special Weapons, written with the correct 32/16/8-bit width.
- Added English and Spanish label versions (`ACX_English`, `ACX_Spanish`); same codes, translated cheat names only.
- Documented the ELF/address mapping, the verification process, the `.bss` limitation and the PPSSPP usage notes in both languages.
