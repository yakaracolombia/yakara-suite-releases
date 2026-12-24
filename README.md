# yakara-suite-releases

Releases de la suite de apps YAKARIZADO. Sin código fuente: cada app publica aquí sus binarios
compilados por versión, como adjunto de su propia Release de GitHub (tag `<App>-vX.Y.Z`).

Este repo también puede guardar, como carpeta real en `main` (no como adjunto de Release), lo que
alguna app necesite junto a su `.exe` y que no venga incluido dentro del binario.

## YK-Runner

Primera app de la suite: herramienta de lectura/escritura/reparación de NAND RGH3 para Xbox 360.

![YK-Runner](yk-runner-screenshot.png)

- `.exe` de cada versión: pestaña **Releases**, tag `YK-Runner-vX.Y.Z`.
- Desde la v0.1.0, xeBuild va empaquetado dentro del propio `.exe` (sin cifrar: es código abierto),
  así que no hace falta descargar ni colocar nada aparte.
- Hardware compatible: [PicoFlasher-yakarizado](https://github.com/yakaracolombia/PicoFlasher-yakarizado),
  nuestro fork del PicoFlasher con lectura de NAND de 4 GB (eMMC) y de la CPU key por UART.
