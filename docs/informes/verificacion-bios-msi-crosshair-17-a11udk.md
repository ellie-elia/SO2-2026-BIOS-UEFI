# Verificación del paquete BIOS MSI Crosshair 17 A11UDK

**Fecha de comprobación:** 9 de diciembre de 2026  
**Modelo consultado:** MSI Crosshair 17 A11UDK  
**Firmware:** E17L2IMS.319  
**Placa indicada en las notas:** MS-17L2

## Resultado

La página de soporte de MSI para el Crosshair 17 A11UDK lista la versión **E17L2IMS.319**, publicada el **11 de agosto de 2023**. El ZIP descargado desde MSI tenía un SHA-256 coincidente con el valor publicado/registrado para ese archivo:

```text
8f89f24a9d88d43b6449a73e228a99ec607343320bb04563b24383d06a9c37e6
```

La prueba local `unzip -t` no encontró errores. El paquete ZIP contiene un archivo de firmware `E17L2IMS.319` de **33,554,432 bytes (32 MiB)**, notas de versión y guías de actualización. Las notas identifican la placa como MS-17L2 e incluyen el modelo Crosshair 17 A11UDK. La herramienta `file` reconoció el firmware como `Intel serial flash for PCH ROM`.

El tamaño de 32 MiB corresponde al archivo de firmware dentro del ZIP; no debe confundirse con el tamaño que MSI muestra para la descarga del paquete.

## Comandos de verificación

```bash
sha256sum E17L2IMS.319.zip
unzip -t E17L2IMS.319.zip
unzip -l E17L2IMS.319.zip
unzip -o E17L2IMS.319.zip 'E17L2IMS.319/E17L2IMS.319' 'E17L2IMS.319/E17L2IMS.3xx.txt' -d extraido
file extraido/E17L2IMS.319/E17L2IMS.319
```

Estos comandos verifican el paquete y permiten inspeccionar el tipo y las notas del firmware. No flashean ni modifican la laptop.

## Alcance y precaución

Esta comprobación identifica el paquete oficial asociado al modelo y verifica su integridad local. **No demuestra que la imagen arranque en QEMU, no modifica la BIOS de la laptop y no prueba que el logo del equipo físico haya sido cambiado.** La prueba QEMU se documenta por separado en [Prueba exploratoria: BIOS MSI en QEMU](../../tests/system/04-prueba-firmware-msi-en-qemu.md).

Para una actualización de la laptop se debe usar el paquete y las instrucciones oficiales correspondientes al modelo exacto. No se debe escribir una imagen modificada como parte de esta demostración.

## Fuentes oficiales

- [Soporte MSI para Crosshair 17 A11UDK](https://www.msi.com/Laptop/Crosshair-17-A11UX/support?sub_product=Crosshair-17-A11UDK)
- [Paquete BIOS E17L2IMS.319](https://download.msi.com/bos_exe/nb/E17L2IMS.319.zip)
- [Guía MSI para BIOS de notebooks](https://www.msi.com/us/faq/nb-2394)
