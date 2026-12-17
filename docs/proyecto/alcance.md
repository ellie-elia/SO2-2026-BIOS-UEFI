# Alcance del proyecto

Este archivo conserva el alcance de la propuesta inicial. El resultado demostrado y el alcance de cierre se explican en [cierre-del-proyecto.md](cierre-del-proyecto.md).

## Fuera del alcance

El proyecto no realizará las siguientes actividades:

- No se desarrollará un firmware UEFI desde cero.
- No se modificará el código fuente del firmware de los equipos.
- No se implementará gestión remota centralizada de firmware.
- No se cubrirán equipos fuera de los laboratorios de Ingeniería de Sistemas.
- La personalización con EDK2 (logo institucional) es opcional y no forma parte del alcance obligatorio.

## Alcance demostrado al cierre

La demostración final personaliza OVMF/EDK2 con el logo UNIFRANZ y ejecuta el firmware en QEMU/Q35. También documenta el análisis del paquete MSI E17L2IMS.319 y el resultado de intentar cargarlo en QEMU. La personalización con EDK2 fue opcional en la propuesta inicial y se incorporó como resultado práctico de la demostración.

## Relación con el MVP

El MVP y sus límites están descritos en [mvp.md](mvp.md). Que una actividad quede fuera del MVP no significa necesariamente que esté fuera del proyecto completo. Por ejemplo, el Gantt contempla el mecanismo de respaldo y rollback como una actividad de desarrollo posterior al MVP.
