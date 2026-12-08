# Inventario de paquetes para preparar OVMF/EDK2

**Fecha del registro:** 8 de diciembre de 2026  
**Objetivo:** distinguir las herramientas que ya estaban instaladas de la única que aparece como pendiente antes de personalizar el logo de inicio de OVMF.

## Evidencias

### Consulta directa del estado y las versiones con dpkg

![Salida de dpkg-query con el estado y versión de los paquetes](./evidencias/01-verificacion-paquetes-dpkg-query.png)

### Resumen de paquetes mostrado por OpenCode

![Tabla de OpenCode que resume paquetes instalados y la propuesta pendiente](./evidencias/02-resumen-paquetes-opencode.png)

La primera captura es la salida del gestor local de paquetes. La segunda es una tabla de resumen generada por OpenCode; sirve para leer el panorama de forma rápida, pero la verificación de estado y versión se basa en la salida de `dpkg-query`.

## Comando ejecutado

```bash
dpkg-query -W -f='${binary:Package}: ${Status} — ${Version}\n' qemu-system-x86 qemu-utils ovmf build-essential uuid-dev acpica-tools git nasm python3 imagemagick
```

### Qué hace cada parte

- `dpkg-query` consulta la base de datos local del gestor de paquetes Debian/Ubuntu.
- `-W` solicita información de los paquetes indicados.
- `-f='…'` define el formato de salida:
  - `${binary:Package}`: nombre del paquete.
  - `${Status}`: estado registrado, por ejemplo `install ok installed`.
  - `${Version}`: versión registrada.
- Los nombres al final son los paquetes revisados. La consulta no instala, actualiza ni elimina software.

## Resultado observado

| Paquete | Estado y versión observados | Para qué se necesita |
| --- | --- | --- |
| `qemu-system-x86` | Instalado — `1:10.2.1+ds-1ubuntu3.3` | Ejecuta la máquina virtual x86-64. |
| `qemu-utils` | Instalado — `1:10.2.1+ds-1ubuntu3.3` | Incluye utilidades de QEMU para trabajar con discos e imágenes virtuales. |
| `ovmf` | Instalado — `2025.11-3ubuntu7.4` | Proporciona firmware UEFI OVMF para máquinas virtuales. |
| `build-essential` | Instalado — `12.12ubuntu2.26.04.2` | Instala el conjunto básico de compilación, como GCC y Make. |
| `uuid-dev` | Instalado — `2.41.3-3ubuntu2.4` | Proporciona archivos de desarrollo para UUID que pueden requerir componentes de EDK2. |
| `acpica-tools` | Instalado — `20251212-1` | Incluye herramientas ACPI, como `iasl`, usadas en compilaciones de firmware. |
| `git` | Instalado — `1:2.53.0-1ubuntu1.2` | Permite descargar y administrar el código fuente EDK2 y sus submódulos. |
| `nasm` | Instalado — `3.01-1` | Ensamblador que usan componentes del proceso de compilación EDK2. |
| `python3` | Instalado — `3.14.3-0ubuntu2` | Ejecuta scripts y herramientas del sistema de compilación EDK2. |
| `imagemagick` | No está instalado en la base local de dpkg; la consulta no mostró versión. | Se planea usar para convertir el logo a BMP sin compresión. |

## Cómo interpretar el resumen de OpenCode

- La tabla coincide en que QEMU, sus utilidades, OVMF y las herramientas de compilación ya están instalados.
- La mención `3.3 → 3.4` se refiere al sufijo de revisión del paquete Ubuntu de QEMU, no a que la versión principal de QEMU sea 3.3 o 3.4. La versión del paquete registrada por dpkg es `1:10.2.1+ds-1ubuntu3.3`.
- La indicación de que `imagemagick` “se instalará” describe la propuesta de instalación de OpenCode. La consulta de dpkg-query confirmó que no estaba instalado antes del intento de instalación documentado más abajo.
- `dpkg-query` revisa la base local; que no lo registre no determina si el paquete está disponible en los repositorios configurados. Eso se verificará por separado antes de intentar instalarlo.

## Conclusión de este paso

Nueve de los diez paquetes solicitados aparecían instalados en la consulta inicial, con las versiones que aparecen en la tabla. `imagemagick` figuraba como pendiente. Después se ejecutó el comando de instalación descrito abajo. La verificación posterior confirma que ImageMagick quedó instalado y que los paquetes de QEMU consultados quedaron en la revisión Ubuntu `3.4`.

**Siguiente comprobación:** revisar qué paquete de ImageMagick está disponible en los repositorios de esta versión de Ubuntu y, si corresponde, instalar únicamente lo que falte. No se debe actualizar QEMU solo por una revisión opcional sin necesidad para esta prueba.


## Progreso de la instalación solicitada

![Progreso de apt-get durante la instalación de ImageMagick y la actualización de dependencias](./evidencias/03-instalacion-paquetes-progreso.png)

### Comando ejecutado

```bash
sudo apt-get update && sudo apt-get install -y qemu-system-x86 qemu-utils ovmf build-essential uuid-dev acpica-tools git nasm python3 imagemagick
```

- `sudo` solicita permisos de administración.
- `apt-get update` actualiza los índices locales de paquetes desde los repositorios configurados; no instala por sí solo los paquetes de la lista.
- `&&` ejecuta la segunda parte únicamente si la actualización de índices termina correctamente.
- `apt-get install` pide instalar los paquetes enumerados o llevarlos a la versión disponible en los índices.
- `-y` responde afirmativamente de forma automática a la confirmación de apt.

### Qué muestra la captura

- La actualización de índices terminó y apt resolvió las dependencias.
- Los paquetes previamente instalados aparecen como versiones actuales en ese momento.
- Apt planificó instalar cuatro paquetes nuevos: `imagemagick`, `imagemagick-7.q16` y sus dependencias `libnetpbm11t64` y `netpbm`.
- Apt planificó actualizar ocho paquetes, incluidos componentes de QEMU y `ubuntu-virt`.
- El resumen indica una descarga de 18,4 MB y 10,2 MB de espacio adicional; 120 paquetes quedaron sin actualizar.
- En el momento de la captura la descarga iba por el 12%.

**Estado de la evidencia:** esta captura registra el progreso de descarga. El resultado final se verifica en la sección siguiente.


## Verificación final del paso 2

![Consulta final del estado de ImageMagick, QEMU y OVMF](./evidencias/04-verificacion-final-paquetes.png)

### Comando de verificación ejecutado

```bash
dpkg-query -W -f='${binary:Package}: ${Status} — ${Version}\n' imagemagick imagemagick-7.q16 qemu-system-x86 qemu-utils ovmf
```

Esta consulta lee la base de datos local de paquetes y muestra el nombre, el estado y la versión de cada paquete indicado. No instala ni actualiza software.

### Resultados observados

| Paquete | Estado | Versión |
| --- | --- | --- |
| `imagemagick` | `install ok installed` | `8:7.1.2.18+dfsg1-1` |
| `imagemagick-7.q16` | `install ok installed` | `8:7.1.2.18+dfsg1-1` |
| `qemu-system-x86` | `install ok installed` | `1:10.2.1+ds-1ubuntu3.4` |
| `qemu-utils` | `install ok installed` | `1:10.2.1+ds-1ubuntu3.4` |
| `ovmf` | `install ok installed` | `2025.11-3ubuntu7.4` |

### Interpretación

- `imagemagick` y `imagemagick-7.q16` figuran instalados. ImageMagick queda disponible para preparar el BMP del logo; la conversión aún es un paso posterior.
- QEMU y sus utilidades quedaron instalados en la versión de paquete Ubuntu `1ubuntu3.4`. Antes figuraban como `1ubuntu3.3`; la aplicación QEMU reporta su versión aparte.
- OVMF sigue instalado en `2025.11-3ubuntu7.4`.
- La línea anterior a la consulta, `(qemu) qemu: terminating on signal 2`, corresponde al proceso QEMU previo. La señal 2 es SIGINT, normalmente una interrupción del proceso; no es un error de dpkg-query ni de la verificación de paquetes.
- Esta consulta verifica cinco paquetes clave. Los otros paquetes solicitados ya aparecían instalados en la consulta inicial y apt informó que estaban en sus versiones disponibles.

**Estado del paso 2:** la instalación y actualización terminaron y la verificación de los paquetes mostrados fue satisfactoria. La prueba “antes” con el firmware original todavía está pendiente.
