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
- [Verificación oficial del paquete MSI Crosshair 17 A11UDK](../../docs/informes/verificacion-bios-msi-crosshair-17-a11udk.md)

## Análisis técnico ampliado: por qué no arrancó y qué alternativa corresponde

### 1. Qué se modificó en la demostración que sí funciona

El proyecto no reemplaza el BIOS de una laptop. Se personalizó el recurso gráfico del firmware EDK2/OVMF, una implementación abierta preparada para ejecutarse con el hardware virtual de QEMU.

En este árbol de EDK2, `MdeModulePkg/Logo/Logo.inf` empaqueta `Logo.bmp` dentro del firmware. Al compilar OVMF, ese recurso queda integrado en una imagen `OVMF_CODE.fd`. Durante el flujo UEFI, el BDS (Boot Device Selection) usa los servicios gráficos disponibles (GOP) para mostrar el logo en pantalla. Para QEMU se cargan por separado el código de firmware y las variables persistentes, normalmente como dos dispositivos pflash: CODE de solo lectura y VARS escribible.

En la prueba del proyecto se ejecuta OVMF en una máquina virtual Q35. La secuencia observada es: QEMU presenta los dispositivos virtuales → OVMF ejecuta sus fases SEC/PEI/DXE/BDS → el BDS muestra el logo UNIFRANZ → el firmware continúa hacia el medio de arranque virtual y Alpine. La captura final de Alpine prueba ese arranque posterior.

### 2. Por qué la imagen MSI no arrancó en la VM

La imagen examinada fue `E17L2IMS.319`, de 32 MiB, identificada durante el análisis como firmware serial flash para la plataforma Intel PCH de la placa MS-17L2. No es un firmware OVMF genérico.

Hay dos diferencias importantes:

- **Plataforma esperada:** el firmware OEM inicializa una configuración de placa concreta: chipset/PCH, memoria y su entrenamiento, GPIO, buses y dispositivos de la placa, entre otros. QEMU Q35 expone una plataforma virtual distinta y no reproduce esa placa MSI ni todos sus controladores. Que el procesador o el nombre comercial se parezcan no hace que la VM sea el mismo equipo.
- **Formato de carga:** OVMF para QEMU se entrega como firmware de VM con CODE y VARS separados para pflash. Un archivo de fabricante de 32 MiB puede ser una imagen SPI con regiones y estructura propias; no se convierte en CODE/VARS por pasarlo a `-bios`. Los paquetes de actualización también pueden usar cápsulas u otros formatos.

La evidencia registrada para el ensayo es una ventana sin interfaz UEFI y el estado de CPU en el vector de reset (`CS=F000`, `EIP=0000FFF0`, `CR0=60000010`, con GDT/IDT sin inicializar), tal como aparece en `msi_qemu.log`. Eso confirma que **esta ejecución con Q35 no completó el arranque**. El registro por sí solo no identifica una instrucción o componente único como causa ni demuestra que la BIOS esté defectuosa en la laptop MSI original. La explicación compatible con los datos es la diferencia entre la plataforma para la que se preparó el firmware y la plataforma virtual probada.

Las protecciones como Intel Boot Guard o HP Sure Start pertenecen a otro asunto: pueden afectar la aceptación de firmware modificado en determinados equipos físicos. No son la causa que se ha demostrado para el reinicio de esta prueba QEMU.

### 3. ¿Funcionaría sin virtualizador?

Depende del equipo:

- **En la MSI compatible (Crosshair 17 A11UDK / placa MS-17L2):** la imagen oficial correspondiente es el firmware destinado a ese modelo, siempre que la variante y revisión coincidan y se siga el procedimiento oficial del fabricante.
- **En otra computadora física:** no se debe esperar que arranque. El firmware se prepara para una placa concreta; una PC distinta tiene chipset, memoria, controladores y dispositivos diferentes. Que sea una computadora real no elimina esa incompatibilidad.
- **Para ejecutar una modificación del firmware en hardware real:** editar o extraer una imagen no basta. El firmware modificado tendría que ser aceptado e instalado en el chip SPI por un método compatible con el equipo. Las comprobaciones de firma, Boot Guard, Sure Start u otras protecciones dependen del modelo y pueden rechazarlo o restaurar una copia. Un flasheo incorrecto puede dejar el equipo sin arrancar y requerir recuperación física. Por eso este proyecto no modificó ni flasheó el portátil.
- **Alternativa de firmware abierto:** coreboot puede personalizarse en placas expresamente soportadas, pero eso sustituye el firmware OEM en hardware compatible; no es una edición del BIOS MSI/HP y no es una opción universal para laptops.

En resumen: la BIOS original MSI es útil para identificar y analizar firmware y está destinada a su plataforma correspondiente; para demostrar el cambio de logo dentro de QEMU, la ruta validada es recompilar OVMF para QEMU. El mecanismo de OVMF se puede repetir con otro gráfico (por ejemplo, un logo HP), pero la VM seguiría ejecutando OVMF, no el BIOS original de HP.

### 4. Opciones si el requerimiento fuera “con HP”

1. **Demostración en VM (la opción que corresponde a este proyecto):** mantener OVMF/EDK2, reemplazar el BMP por una imagen autorizada, recompilar y ejecutar QEMU con CODE/VARS. Se mostraría el logo elegido y después el menú o el sistema invitado. Es una demostración de personalización de OVMF, no de arranque del firmware HP original.
2. **Modificar una HP física:** requeriría el firmware exacto del modelo y una ruta de actualización compatible. La edición puede ser bloqueada por firmas o mecanismos de recuperación del modelo. Solo tendría sentido con autorización, equipo de prueba, copia recuperable y procedimiento técnico específico. No se ha realizado en este proyecto.
3. **Usar firmware abierto en hardware compatible:** evaluar coreboot únicamente si la placa exacta aparece como soportada y se comprenden sus requisitos y riesgos. No equivale a poner el BIOS HP en QEMU.

Además, la imagen de BIOS de fabricante sí se puede **analizar** con herramientas como UEFITool/UEFIExtract y se pueden inspeccionar recursos. Analizar una imagen no significa que pueda arrancarse en cualquier hipervisor ni que se haya instalado en hardware.

### 5. Evidencia visual existente en el repositorio

Las siguientes imágenes son capturas reales guardadas en `tests/system/evidencias/`: la captura 39 documenta el rechazo de la imagen SPI MSI al cargarla como pflash; las capturas 35–38 documentan la compilación y el flujo funcional OVMF/QEMU.

#### Rechazo de la imagen MSI al cargarla como pflash

En esta ejecución QEMU sí recibió el comando completo y reportó que el tamaño combinado del firmware excedía 8,388,608 bytes (8 MiB). La imagen MSI analizada es de 32 MiB. La VM no llegó a arrancar con ese archivo; el mensaje es un rechazo de carga por tamaño/layout, no una pantalla de firmware ni una prueba de falla en hardware real.

![Salida real de QEMU al rechazar la imagen MSI de 32 MiB como pflash](evidencias/39-rechazo-pflash-bios-msi-8mib.png)

#### Compilación OVMF

La captura documenta que la compilación terminó y que se generaron/verificaron los archivos de firmware de QEMU.

![Compilación y verificación de OVMF](evidencias/35-compilacion-exitosa-verificacion.png)

#### Comando de ejecución QEMU/OVMF

La captura muestra el comando de la VM con OVMF. Sirve para repetir la demostración en vivo; no representa el intento con `-bios` MSI.

![Comando de QEMU con OVMF UNIFRANZ](evidencias/36-prueba-qemu-comando-ovmf-unifranz.png)

#### Logo UNIFRANZ mostrado por OVMF

La captura confirma visualmente que el firmware personalizado muestra el logo institucional dentro de QEMU.

![Logo UNIFRANZ en QEMU](evidencias/37-prueba-qemu-logo-unifranz.png)

#### Continuación del arranque en Alpine

La captura muestra que, después de la pantalla de firmware, el flujo continúa hasta Alpine dentro de la VM.

![Alpine iniciado en QEMU](evidencias/38-arranque-alpine-qemu.png)

La captura 39 muestra el rechazo de QEMU por tamaño al cargar la imagen MSI como pflash. La captura 40, compartida por el estudiante, muestra la salida de `tail -20 ~/bios-lab/msi_qemu.log`: el volcado final de registros (incluidos `CR0=60000010` y GDT/IDT sin inicializar) y el retorno al prompt de la terminal. Es evidencia visual complementaria del estado registrado en el ensayo separado con `-bios`; no muestra por sí sola todos los marcadores `CPU Reset` ni identifica una causa interna. Las capturas 35–38 documentan la ruta OVMF que sí se ejecutó.

## Conclusiones detalladas solicitadas

### Por qué no arranca el BIOS OEM de MSI/HP en esta VM

Un BIOS de fabricante no es un firmware genérico: se construye para una familia de placas y una configuración concretas.

- **Hardware esperado:** inicializa el chipset/PCH, la memoria mediante su training específico de placa, GPIO, SMBus, controladores USB, GPU integrada o discreta y, según el equipo, el EC (controlador integrado) o Super I/O. QEMU Q35 expone dispositivos virtuales diferentes y no reproduce la placa MS-17L2. Si el firmware espera registros o componentes que la VM no ofrece, la inicialización puede detenerse o fallar. Esta es la explicación probable del ensayo, no una rutina interna identificada por el log.
- **Empaquetado y carga:** OVMF para QEMU se entrega habitualmente como `OVMF_CODE.fd` (código de solo lectura) y `OVMF_VARS.fd` (variables/NVRAM escribibles), mapeados como pflash. La E17L2IMS.319 analizada es una imagen serial flash de 32 MiB de la plataforma MSI, no ese par de imágenes. Según fabricante y paquete, una actualización puede ser una cápsula o una imagen con regiones de flash como descriptor Intel, ME y BIOS. Pasar una imagen OEM con `-bios` no la convierte en firmware construido para QEMU.
- **Tablas y dispositivos:** las tablas ACPI/SMBIOS, identificadores y rutas de dispositivos describen el equipo de destino. No corresponden necesariamente al conjunto de dispositivos presentado por una VM. El log disponible no muestra hasta qué punto de inicialización llegó ni demuestra que ACPI/SMBIOS hayan sido la causa.
- **Seguridad:** firmas, Intel Boot Guard y mecanismos como HP Sure Start pueden influir en aceptar firmware modificado en un equipo físico compatible. Son una consideración para flasheo real; no se han demostrado como causa del reset observado en QEMU.

### Qué demuestra y qué no demuestra la prueba MSI

En el intento documentado con QEMU Q35 se observó pantalla sin menú UEFI y un estado de CPU en el vector de reset (`CS=F000`, `EIP=0000FFF0`, `CR0=60000010`, GDT/IDT sin inicializar) en el registro. Esto permite concluir que **ese intento no completó el arranque**. No basta para afirmar que la BIOS esté dañada, que el mismo archivo no arranque en su placa MSI compatible, ni para atribuir la causa a una rutina concreta.

Se compartieron dos resultados distintos que no se deben mezclar:

1. **La captura nueva 39 muestra un comando QEMU de una sola línea que sí se procesó.** QEMU respondió `combined size of system firmware exceeds 8388608 bytes` al intentar mapear como pflash el archivo MSI. El paquete analizado contiene una imagen SPI de 32 MiB; en esta configuración QEMU la rechazó antes de iniciar la VM. Por tanto, esta captura prueba un rechazo por tamaño/layout de firmware en ese intento; no muestra un arranque ni un reset causado por ejecución del BIOS.
2. **Otro pegado multilínea sí falló en Bash**, con esta salida:

```text
Gtk-WARNING: 'border-spacing' is not a valid property name
qemu-system-x86_64: Could not open ' ': No such file or directory
-drive: command not found
-vga: command not found
```

En ese caso, una barra invertida seguida de espacios no une la siguiente línea. Bash trató `-drive` y `-vga` como órdenes independientes y QEMU recibió un argumento vacío/con espacios. Ese pegado no probó el firmware. La advertencia GTK tampoco diagnostica la BIOS.

La observación del vector de reset citada en este informe proviene del registro del intento separado con `-bios`. El rechazo pflash de la captura 39, el error de Bash y el estado de reset son resultados diferentes y cada uno tiene su propio alcance.

### En una computadora física

La BIOS oficial E17L2IMS.319 está destinada a la plataforma MSI indicada en sus notas, MS-17L2/Crosshair 17 A11UDK, y debe usarse solo con la variante exacta siguiendo las instrucciones de MSI. No es intercambiable con la BIOS de otra computadora física. El firmware de fabricante se puede inspeccionar con UEFITool/UEFIExtract, pero editar el archivo no cambia por sí solo lo que ejecuta la laptop.

Para que una versión modificada arranque en el equipo físico tendría que instalarse en su flash SPI mediante un procedimiento compatible con ese modelo. El mecanismo OEM puede exigir firmas, rechazar el archivo o restaurar una copia; un error de escritura puede dejar el equipo sin arranque. Este proyecto no modificó ni flasheó la laptop MSI. En un equipo moderno la ruta prudente es el firmware oficial; la modificación personalizada requiere autorización, copia recuperable y un procedimiento específico de la placa.

### Solución demostrada y opciones HP

La solución que sí se ejecuta en este proyecto es OVMF/EDK2, compilado para QEMU. En EDK2, `MdeModulePkg/Logo/Logo.inf` incorpora `Logo.bmp`; el firmware construido incluye ese recurso, y el BDS lo dibuja mediante GOP. QEMU carga CODE y VARS como pflash; después aparece el logo UNIFRANZ y continúa el arranque de Alpine.

Para un ejemplo HP en la VM se puede repetir el mismo proceso con un gráfico HP autorizado. La pantalla resultante sería **OVMF con un logo HP**, seguida del menú o sistema invitado; no estaría ejecutándose el BIOS HP original.

Si el objetivo fuera una HP física, haría falta identificar el modelo exacto y su paquete oficial. La modificación dependería de la estructura y protecciones de ese modelo (por ejemplo, las funciones de seguridad presentes en algunos equipos HP); aquí no se ha probado. Otra alternativa, distinta del BIOS HP/MSI, es coreboot en una placa que esté expresamente soportada.

### Ubicación de las capturas auténticas

Las capturas están en [`tests/system/evidencias/`](evidencias/). Las imágenes **35–38** documentan la compilación y la ruta funcional OVMF/QEMU. La imagen **39** es el rechazo real de pflash por tamaño. La imagen **40** corresponde al registro del intento separado con `-bios`.

![Captura del tail del registro MSI/QEMU compartida por el estudiante](evidencias/40-log-msi-qemu-reset-vector.png)

Esta imagen muestra la salida de `tail -20` con el volcado final de registros y el retorno a la terminal; se interpreta junto al registro descrito arriba. No debe confundirse con la imagen 39 ni con el error de Bash `-drive: command not found`, que fue un pegado multilínea fallido y no probó el firmware.


## Cierre técnico para la defensa: comparación y decisión

Esta sección resume el resultado con la tabla comparativa del informe. Distingue el firmware que corresponde a una máquina virtual del firmware OEM de una placa física.

### Comparación de alternativas

| Opción | ¿Arranca en QEMU/VM? | ¿Cambia el logo? | Riesgo o límite | Uso recomendado en esta defensa |
|---|---|---|---|---|
| **OVMF recompilado (este proyecto)** | Sí, en QEMU | Sí | Bajo: los cambios quedan dentro de la VM | **Ruta validada**: logo UNIFRANZ y continuación hacia Alpine |
| **BIOS MSI original en QEMU** | No en los intentos documentados | No | La carga como pflash fue rechazada; el intento separado con `-bios` no completó el arranque | Mostrarlo como evidencia de incompatibilidad de esta configuración, no como BIOS defectuosa |
| **BIOS MSI/HP modificada en equipo físico** | No aplica a una VM | En teoría, si el modelo y el método lo permiten | Alto y específico del equipo: validación de firma, recuperación y posibilidad de dejarlo sin arranque | No se realizó; no flashear como parte de esta demostración |
| **coreboot en hardware compatible** | No aplica a la VM; se ejecuta en la placa compatible | Sí, según el soporte de la plataforma | Depende de la placa exacta y su configuración | Alternativa distinta; solo sirve si el modelo está expresamente soportado |

### Qué ocurrió en las pruebas MSI

Hay que presentar por separado los dos intentos válidos y el pegado de comandos con error:

1. **Carga pflash:** QEMU leyó el comando completo, pero rechazó el firmware antes de arrancar la VM con `combined size of system firmware exceeds 8388608 bytes` (8 MiB). El paquete analizado contiene una imagen de 33,554,432 bytes (32 MiB), 24 MiB por encima del tamaño indicado por ese mensaje. La captura [39](evidencias/39-rechazo-pflash-bios-msi-8mib.png) prueba ese rechazo de carga; no muestra ejecución del firmware ni un fallo de la laptop.
2. **Intento separado con `-bios`:** la ventana no llegó al menú UEFI y el registro guardado muestra el estado de CPU en el vector de reset (`CS=F000`, `EIP=0000FFF0`, `CR0=60000010`, GDT/IDT sin inicializar). La captura [40](evidencias/40-log-msi-qemu-reset-vector.png) muestra el `tail -20` del log. Es evidencia del estado final registrado, pero no identifica por sí sola una rutina concreta como causa.
3. **Comando multilínea mal pegado:** los mensajes `-drive: command not found` y `-vga: command not found` significan que Bash recibió esas opciones como órdenes separadas. Esa ejecución no probó el firmware. La advertencia GTK tampoco explica el resultado de QEMU.

### Por qué no equivale a cargar una BIOS MSI/HP en QEMU

`E17L2IMS.319` es una imagen serial flash de plataforma MSI, no el conjunto de imágenes de firmware preparado para una VM. Un firmware OEM inicializa y configura un modelo concreto de placa, con su chipset/PCH, memoria, buses y dispositivos. QEMU Q35 ofrece una plataforma virtual distinta. Además, OVMF se entrega para QEMU como código y variables UEFI separados (`OVMF_CODE.fd` y `OVMF_VARS.fd`) que se cargan como pflash; pasar un archivo OEM a `-bios` no lo convierte a ese formato.

La diferencia de plataforma es la explicación técnica probable, pero las capturas solo permiten afirmar lo observado: el intento pflash fue rechazado por el tamaño indicado y el intento `-bios` separado no completó el arranque. No se demostró que el archivo falle en la placa MSI compatible ni que esté dañado. Las protecciones como firmas, Boot Guard o Sure Start son relevantes al modificar firmware en hardware real; no se han demostrado como causa del resultado QEMU.

### Qué sí se debe hacer

- **Para esta VM:** conservar OVMF/EDK2 construido para QEMU. El proyecto integra `Logo.bmp` en EDK2, recompila OVMF y lo ejecuta con CODE/VARS. Las capturas [35–38](evidencias/) muestran compilación, comando, logo UNIFRANZ y arranque de Alpine. Si se eligiera un gráfico HP, la VM mostraría **OVMF con un logo HP**; no estaría ejecutando el BIOS original de HP.
- **Para el equipo MSI físico:** usar únicamente firmware oficial correspondiente a la variante y revisión exactas, siguiendo el procedimiento MSI. La prueba de este proyecto no modificó ni flasheó la laptop.
- **Para personalizar firmware en un equipo físico:** primero identificar el modelo y la placa exactos, confirmar soporte y mecanismo de recuperación, y trabajar solo mediante un procedimiento autorizado y específico. Un archivo editado no basta para que el equipo lo acepte; un flasheo incorrecto puede impedir el arranque.
- **Para coreboot:** comprobar que la placa exacta esté soportada. Es una alternativa de firmware para hardware compatible, no una forma de convertir la BIOS MSI/HP en firmware genérico de VM.

### Respuesta corta para la defensa

> La BIOS MSI original no arrancó en la configuración QEMU probada: la carga pflash se rechazó porque el firmware de 32 MiB excedió el tamaño de 8 MiB indicado por QEMU; en un intento independiente con `-bios`, la VM no completó el arranque y el log quedó en el vector de reset. Eso no demuestra que la BIOS esté defectuosa en el portátil. Para mostrar un logo dentro de QEMU usamos OVMF, que sí está construido para la máquina virtual y cuyo flujo funcional hacia Alpine está evidenciado.


## Conclusión final para la presentación

No se logró arrancar la BIOS MSI en la prueba QEMU q35. En el intento pflash, QEMU rechazó la imagen de 32 MiB con el mensaje `combined size of system firmware exceeds 8388608 bytes` (8 MiB). En un intento independiente con `-bios`, la VM tampoco completó el arranque y el registro quedó en el vector de reset.

La imagen examinada es firmware SPI OEM preparado para una plataforma MSI, mientras que QEMU presentó hardware virtual genérico. Para personalizar y demostrar un logo en esta VM, la solución adecuada es recompilar OVMF/EDK2 para QEMU. El firmware MSI/HP corresponde al hardware físico compatible y al procedimiento específico de ese fabricante.

**Alcance de la conclusión:** los ensayos se hicieron con QEMU/q35. No se probó esta imagen en todos los hipervisores ni se flasheó hardware físico; por tanto, los resultados no demuestran que la BIOS MSI esté defectuosa en su equipo original. La frase “ningún virtualizador” debe entenderse como que una BIOS OEM no es firmware portable para una VM genérica, no como una comparación experimental de todos los hipervisores.
