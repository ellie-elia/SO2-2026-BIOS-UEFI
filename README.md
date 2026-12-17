# SO2-2026-BIOS-UEFI

Proyecto semestral de Sistemas Operativos sobre la personalización y estandarización de BIOS/UEFI para equipos de laboratorios universitarios.

## Problema

El documento del proyecto reporta que los equipos de los laboratorios de UNIFRANZ, sede Cochabamba, mantienen configuraciones BIOS/UEFI de fábrica. Describe riesgos relacionados con el arranque desde medios externos, la falta de contraseñas de administrador diferenciadas y el uso no aprovechado de Secure Boot.

## Objetivo

Diseñar e implementar una propuesta de personalización y estandarización del firmware BIOS/UEFI de los equipos del laboratorio universitario para mejorar la seguridad, gestión y control de la infraestructura.

## Solución desarrollada

El planteamiento inicial propuso estandarizar parámetros BIOS/UEFI para laboratorios universitarios. La demostración final documentada se enfocó en OVMF/EDK2 en QEMU y en el análisis de compatibilidad de la BIOS MSI. La relación entre el planteamiento inicial y el resultado final está explicada en [cierre del proyecto](docs/proyecto/cierre-del-proyecto.md).

El proyecto se cerró con una demostración de personalización de firmware UEFI en QEMU mediante OVMF/EDK2 y el logo institucional UNIFRANZ. La VM inicia con firmware creado para la plataforma virtual y puede continuar al sistema invitado.

También se analizó la imagen BIOS MSI E17L2IMS.319 del Crosshair 17 A11UDK. Al probarla en QEMU/Q35, el emulador informó que la imagen combinada de firmware excede su límite de 8 MiB. La prueba confirma que una imagen SPI completa de fabricante está diseñada para su placa y no se carga como firmware genérico de QEMU. El resultado no indica que la BIOS MSI esté defectuosa en el portátil original.

La personalización mostrada en la VM modifica OVMF; no modifica ni reemplaza la BIOS MSI/HP de un equipo físico. La presentación final documenta el resultado, la evidencia y las alternativas para equipos reales.

## Alcance y entregables

- Diagnóstico y análisis del firmware MSI E17L2IMS.319.
- Personalización de OVMF/EDK2 con el logo institucional para la demostración en QEMU.
- Evidencias de ejecución y análisis de compatibilidad del firmware MSI en QEMU.
- Documentación técnica, decisiones del proyecto y presentación final.
- Propuesta de consideraciones para una personalización de BIOS de fabricante en equipos físicos compatibles.

Los [criterios de éxito y aceptación](docs/proyecto/criterios-exito.md) describen los objetivos del proyecto. Consulta también el [detalle del alcance](docs/proyecto/alcance.md).

## Herramientas utilizadas

Ubuntu; QEMU con OVMF; EDK2; Git; herramientas de análisis de firmware. Para configurar equipos físicos se consideran utilidades del fabricante, como HP BIOS Configuration Utility (BCU) y Dell Command | Configure (CCTK), según el modelo y soporte disponible.

## Cierre del proyecto

La solución demostrada para la VM es OVMF/EDK2 personalizado y ejecutado sobre QEMU/Q35. El intento de iniciar la imagen MSI en QEMU permitió documentar la diferencia entre una imagen SPI específica de una placa real y un firmware preparado para una plataforma virtual. Para una personalización en hardware físico se requiere el modelo exacto y el procedimiento admitido por su fabricante.

## Integrantes

- Elia Solis Escobar — Scrum Master.
- Juan Manuel Chacon Villarroel — Documentación y control de calidad.
- Gabriel Ruben Oconor Aruquipa — Desarrollador técnico.

## Documentos del proyecto

- [Cierre del proyecto](docs/proyecto/cierre-del-proyecto.md)
- [Presentación final: OVMF, logo UNIFRANZ, BIOS MSI y HP](presentaciones/semestre/Proyecto-OVMF-Logo-UNIFRANZ-v9-BIOS-MSI-HP.pptx)
- [Presentación del semestre (versión inicial)](presentaciones/semestre/presentacion-bios-uefi-2026-10-07.pptx)
- [Prueba BIOS MSI en QEMU: análisis, límites y evidencias OVMF](tests/system/04-prueba-firmware-msi-en-qemu.md)
- [Verificación del paquete BIOS MSI Crosshair 17 A11UDK](docs/informes/verificacion-bios-msi-crosshair-17-a11udk.md)
- [Documento del proyecto](docs/proyecto/documento-proyecto-bios-uefi.pdf)
- [MVP](docs/proyecto/mvp.md)
- [Alcance y exclusiones](docs/proyecto/alcance.md)
- [Criterios de éxito y aceptación](docs/proyecto/criterios-exito.md)
- [Decisiones tecnológicas](docs/proyecto/decisiones-tecnologicas.md)
- [Auditoría de madurez](docs/proyecto/auditoria-madurez.md)
- [Requisitos del proyecto](docs/proyecto/requisitos-pendientes.md)
- [Riesgos y acuerdos](gestion/riesgos-y-acuerdos.md)
- [Cronograma Gantt transcrito](gestion/gantt/cronograma.csv)
- [Dependencias del Gantt](gestion/gantt/dependencias-gantt.md)
- [Equipo](gestion/equipo.md)
- [Contribuir](CONTRIBUTING.md)
