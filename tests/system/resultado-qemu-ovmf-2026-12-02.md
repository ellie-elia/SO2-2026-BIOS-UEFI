# Registro técnico de pruebas QEMU/OVMF

## Objetivo y alcance

Preparar una VM UEFI y documentar pruebas de variables Secure Boot y una aplicación EFI de laboratorio. Las pruebas se realizaron con QEMU/OVMF en Ubuntu. No se modificó el firmware BIOS/UEFI del equipo físico.

## Entorno confirmado

- Ubuntu 26.04.1 LTS.
- QEMU 10.2.1 y OVMF instalados desde paquetes de Ubuntu.
- python3-virt-firmware 25.12-1, gcc 15.2.0, gnu-efi 4.0.0-1, mtools 4.0.49-1 y dosfstools 4.2-1.2build1.

## Resultados técnicos observados

1. QEMU inició OVMF y mostró el menú UEFI en una VM sin sistema operativo invitado.
2. La copia de variables Secure Boot mostró SecureBootEnable ON y las bases PK, KEK, db y dbx.
3. Se creó un respaldo de las variables virtuales y se verificó que era idéntico al archivo original.
4. En una copia de prueba, SecureBootEnable se cambió a OFF y OVMF mostró Disabled. Después se restauró a ON y OVMF mostró Enabled.
5. Se compiló una aplicación EFI de prueba sin firma y se convirtió a PE32+ EFI x86-64. file confirmó el formato del archivo.

**Pendiente:** arrancar el disco FAT virtual con Secure Boot activado. Todavía no se ha observado si OVMF rechaza la aplicación sin firma; no se afirma ese resultado.

## Evidencias

La [galería de evidencias](./galeria-evidencias.md) muestra en línea las 41 capturas y explica individualmente qué acredita cada una. La revisión encontró siete archivos incompletos; se reemplazaron por copias íntegras. La captura 20 es idéntica a la 19.

## Próximo paso

Preparar una imagen FAT virtual con unsigned-test.efi, iniciar QEMU con una copia independiente de las variables Secure Boot y observar el resultado del intento de arranque. Registrar la pantalla observada antes de concluir si Secure Boot bloqueó el archivo.


## Preparación del disco de prueba

Se creó la imagen FAT32 unsigned-test-secureboot.img de 256 MiB. La lista del volumen confirmó que EFI/BOOT/BOOTX64.EFI está presente y ocupa 49 236 bytes. Esto confirma que el disco contiene la aplicación, pero aún no prueba la política de Secure Boot.


## Copia de variables para el intento de arranque

Se creó OVMF_VARS_unsignedtest.fd como copia del almacén original. cmp confirmó que era idéntica y virt-fw-vars confirmó SecureBootEnable ON. Esta NVRAM independiente se usará en el intento de arranque; el resultado de aceptación o rechazo de la aplicación sigue pendiente.
