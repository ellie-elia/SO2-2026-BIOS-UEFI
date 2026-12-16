# Prueba exploratoria: BIOS MSI en QEMU

**Estado:** no arrancó en QEMU; prueba exploratoria, no validación aprobada.  
**Fecha:** 16 de diciembre de 2026.  
**Plataforma de origen:** MSI Crosshair 17 A11UDK, placa MS-17L2.  
**Firmware examinado:** paquete oficial E17L2IMS.319.

## Propósito

Se probó si la imagen de firmware MSI podía cargarse directamente como firmware de una máquina x86_64 genérica en QEMU. La prueba se hizo sin conectar el disco virtual habitual y sin flashear ni modificar el portátil físico.

La imagen de 33,554,432 bytes fue reconocida durante el análisis con UEFIExtract como una imagen Intel serial flash para PCH; el análisis identificó regiones de plataforma (incluidos descriptor, ME y BIOS). Por ello no debe tratarse como un archivo OVMF genérico intercambiable entre máquinas.

## Procedimiento y resultado observado

Se intentó iniciar QEMU con la máquina `q35`, memoria de 1024 MiB y `-bios` apuntando a `E17L2IMS.319`, con salida gráfica GTK, registro de CPU y `-no-reboot`. La ejecución no mostró una interfaz de firmware ni continuó con un sistema operativo; la ventana quedó negra y QEMU volvió a la terminal.

El registro guardado en `~/bios-lab/msi_qemu.log` terminó mostrando el estado de reinicio de CPU (por ejemplo, EIP en `fff0`, CS en `f000`, modo real). El código de salida `0` no prueba que el firmware haya arrancado. QEMU documenta que `-no-reboot` sale en lugar de reiniciar; el registro y la pantalla negra son evidencia de que esta ejecución no completó el arranque.

Una captura anterior también muestra una ejecución pegada con saltos de línea mal continuados: Bash ejecutó `-bios`, `-display` y `-D` como órdenes separadas. Esa salida es un error de sintaxis de shell y no debe confundirse con el intento de una sola línea.

## Interpretación y límites

El resultado comprobable es: **la imagen MSI no logró arrancar en la configuración genérica QEMU q35 probada**. La explicación técnica probable es que la imagen corresponde a la plataforma MS-17L2 y espera una combinación de chipset, dispositivos y estado de plataforma que QEMU no reproduce. La evidencia disponible no permite atribuir el fallo a una rutina específica ni afirmar que se haya probado con el hardware emulado exacto de MSI.

La BIOS tampoco se instaló en el equipo físico. No se debe flashear una imagen modificada como parte de esta prueba.

## Solución para la demostración funcional

Para mostrar el resultado funcional del proyecto, usar el firmware UEFI de EDK2/OVMF personalizado para QEMU:

```bash
cd "$HOME/bios-lab" && ./arrancar-alpine.sh
```

En la ventana de QEMU se debe ver primero el logo UNIFRANZ del OVMF personalizado y luego el traspaso del control al medio virtual, que continúa con el arranque de Alpine. La captura `37-prueba-qemu-logo-unifranz.png` documenta el logo y `38-arranque-alpine-qemu.png` documenta Alpine. Esas capturas corresponden a ejecuciones anteriores y sirven como evidencia visual; para una defensa en vivo, ejecutar el comando y mostrar el resultado actual.

OVMF es el firmware de la VM y está diseñado para el entorno virtual. Si el objetivo futuro es administrar parámetros en equipos HP reales, se debe seguir el procedimiento del fabricante para el modelo exacto (por ejemplo, herramientas de configuración HP compatibles), con autorización y equipo de prueba. Eso es distinto de cargar el firmware binario de una laptop HP en QEMU.

## Conclusión

La prueba MSI se registra como una **limitación de compatibilidad observada**, no como un arranque exitoso ni como el objetivo central del MVP. La demostración reproducible del proyecto es OVMF/QEMU: logo UNIFRANZ y arranque posterior del sistema invitado.

## Evidencias relacionadas

- [Compilación y verificación de OVMF](evidencias/35-compilacion-exitosa-verificacion.png)
- [Comando de prueba OVMF en QEMU](evidencias/36-prueba-qemu-comando-ovmf-unifranz.png)
- [Logo UNIFRANZ en QEMU](evidencias/37-prueba-qemu-logo-unifranz.png)
- [Alpine iniciado en QEMU](evidencias/38-arranque-alpine-qemu.png)
- [Verificación oficial del paquete MSI Crosshair 17 A11UDK](../../presentacion-ovmf-unifranz/insumos-msi/VERIFICACION-MSI-CROSSHAIR-17-A11UDK.md)
