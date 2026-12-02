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
6. La aplicación se colocó en EFI/BOOT/BOOTX64.EFI en una imagen FAT32 de 256 MiB.
7. Con Secure Boot activado, OVMF encontró el USB e intentó cargar Boot0002. Mostró “Access Denied — rejected probably by Secure Boot” y “No bootable option or device was found”. Esto registra el mensaje del firmware; la prueba de control con Secure Boot desactivado aún debe confirmar si la misma aplicación puede ejecutarse en esa condición.

## Evidencias

La [galería de evidencias](./galeria-evidencias.md) contiene las 44 capturas disponibles y explica individualmente qué muestra cada una y qué permite concluir. Las capturas 42–44 documentan la preparación de la imagen FAT32, la copia independiente de variables con Secure Boot activado y el rechazo reportado por OVMF. La revisión encontró siete archivos incompletos; se reemplazaron por copias íntegras. La captura 20 es idéntica a la 19 y está identificada como duplicado.

## Próximo paso

Realizar la prueba de control con una copia separada de las variables, desactivar Secure Boot solo en esa copia e intentar arrancar exactamente la misma imagen FAT32. Registrar la pantalla observada antes de concluir el resultado comparativo.

## Preparación del disco de prueba

Se creó la imagen FAT32 `unsigned-test-secureboot.img` de 256 MiB. La lista del volumen confirmó que `EFI/BOOT/BOOTX64.EFI` está presente y ocupa 49 236 bytes. Esto confirma que el disco contiene la aplicación, pero por sí solo no prueba la política de Secure Boot.

## Copia de variables para el intento de arranque

Se creó `OVMF_VARS_unsignedtest.fd` como copia del almacén original. `cmp` confirmó que era idéntica y `virt-fw-vars` confirmó `SecureBootEnable ON`. Esta NVRAM independiente se usó para el intento de arranque con Secure Boot activado.

## Intento de arranque con Secure Boot activado

Se inició QEMU con `OVMF_CODE_4M.secboot.fd`, la copia independiente `OVMF_VARS_unsignedtest.fd` y la imagen `unsigned-test-secureboot.img`. La pantalla mostró que OVMF encontró el USB e intentó cargar Boot0002, luego informó “Access Denied — rejected probably by Secure Boot”. Para cerrar la comparación falta arrancar la misma imagen con Secure Boot desactivado en una copia distinta de las variables.
