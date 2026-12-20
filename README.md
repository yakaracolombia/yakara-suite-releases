# yakara-suite-releases

Releases de la suite de apps YAKARIZADO. Sin código fuente: cada app publica aquí sus binarios
compilados por versión, como adjunto de su propia Release de GitHub (tag `<App>-vX.Y.Z`).

Este repo también guarda, como carpeta real en `main` (no como adjunto de Release, y subida una
sola vez porque no cambia entre versiones), lo que cada app necesita junto a su `.exe` para
funcionar y que no viene incluido dentro del binario.

## YK-Runner

Primera app de la suite: herramienta de lectura/escritura/reparación de NAND RGH3 para Xbox 360.

- `.exe` de cada versión: pestaña **Releases**, tag `YK-Runner-vX.Y.Z`.
- [`YK-Runner/xeBuild/`](YK-Runner/xeBuild): la copia de xeBuild (y los kernels) que la app necesita
  junto a su `.exe`. Descárgala una sola vez y colócala al lado del `.exe` descargado.
