# Cierre del proyecto

## Evolución del objetivo

El planteamiento inicial propuso estandarizar parámetros BIOS/UEFI para equipos de laboratorios universitarios y estudiar su configuración automatizada. Durante el trabajo práctico, la validación se enfocó en un resultado reproducible y visible: personalizar OVMF/EDK2 con el logo UNIFRANZ y ejecutarlo en QEMU. El análisis de la BIOS MSI permitió documentar por qué una imagen de firmware de fabricante se comporta distinto al firmware creado para una VM.

Los documentos de alcance, MVP y criterios conservan el planteamiento inicial como contexto del proyecto. Este cierre registra el resultado que se presenta.

## Resultado demostrado

- Se compiló OVMF/EDK2 con el recurso gráfico UNIFRANZ y se ejecutó en QEMU/Q35. La VM mostró el logo y continuó al sistema invitado Alpine.
- Se verificó el paquete MSI E17L2IMS.319 para Crosshair 17 A11UDK. La imagen interna es un volcado SPI de 32 MiB asociado a la plataforma MSI.
- En la prueba con QEMU/Q35, el intento de usar la imagen MSI no completó el arranque. QEMU reportó que el tamaño combinado del firmware excedía 8,388,608 bytes; el registro de otra ejecución mostró la CPU en estado de reset.
- La evidencia describe el resultado de esa configuración virtual. No implica que la BIOS MSI sea defectuosa en su equipo de origen.

## Alcance de la conclusión

OVMF/EDK2 es el método demostrado para personalizar el inicio de la VM. La imagen MSI sirve para análisis y corresponde al firmware de su plataforma física; no se convierte en firmware genérico de QEMU por ser del mismo fabricante o del mismo modelo.

La guía sobre equipos HP presenta el procedimiento que debe evaluarse según el modelo y las herramientas admitidas por HP. La demostración del proyecto es virtual; no representa un cambio de BIOS aplicado a computadoras físicas del laboratorio.

## Evidencias y documentos

- [Presentación final OVMF, MSI y HP](../../presentaciones/semestre/Proyecto-OVMF-Logo-UNIFRANZ-v9-BIOS-MSI-HP.pptx)
- [Prueba MSI en QEMU y evidencias OVMF](../../tests/system/04-prueba-firmware-msi-en-qemu.md)
- [Verificación del paquete oficial MSI](../informes/verificacion-bios-msi-crosshair-17-a11udk.md)
- [Alcance de la propuesta inicial](alcance.md)
- [MVP inicialmente propuesto](mvp.md)
- [Criterios inicialmente definidos](criterios-exito.md)
