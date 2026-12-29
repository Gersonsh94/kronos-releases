# KronOS: descargas

Aquí se publican las versiones compiladas de KronOS, un sistema operativo para PC x86-64 escrito en Kron. El código no está en este repositorio.

**Es una versión de prueba.** Se ha probado en QEMU, no en un PC real.

## Actualizar un KronOS instalado

Clic derecho en el escritorio, "Update KronOS". KronOS mira aquí solo cuando se le pide, y no reinicia el PC por su cuenta. Cada versión va firmada: KronOS rechaza las que no lleven la firma correcta.

## Los archivos

- `latest.txt`: la fecha, el tamaño, la suma SHA-256 y la firma de la última versión.
- `kronos-FECHA-N.bin`: esa versión, en trozos. Unidos en orden son el archivo `BOOTX64.EFI`.

## Lo que lleva de otros

- El programa de las tarjetas Wi-Fi de Intel: `LICENCE.intel-wifi.txt`.
- Los tipos de letra: `FONT_LICENSES.txt`.
