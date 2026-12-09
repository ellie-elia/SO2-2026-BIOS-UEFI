# Clonación de EDK2 y submódulos

**Objetivo:** preparar el código fuente EDK2 dentro de `~/bios-lab/edk2` para personalizar y compilar OVMF.

## Evidencia del intento

### Descarga del repositorio y submódulos

![Clonación inicial de EDK2 y descarga de varios submódulos](./evidencias/07-clonacion-edk2-submodulos.png)

![Continuación de la descarga de submódulos EDK2](./evidencias/08-clonacion-edk2-submodulos.png)

![Clonación de dependencias anidadas de OpenSSL](./evidencias/09-clonacion-edk2-submodulos.png)

![Progreso de dependencias anidadas y un error temporal de resolución DNS](./evidencias/10-clonacion-edk2-submodulos.png)

### Resultado final observado

![Advertencia final de Git: clonación realizada, pero checkout incompleto](./evidencias/11-clonacion-edk2-checkout.png)

## Comando ejecutado

```bash
git clone --recurse-submodules https://github.com/tianocore/edk2.git
```

- `git clone` descarga el repositorio y crea una carpeta de trabajo.
- `--recurse-submodules` pide clonar también los submódulos y los submódulos dentro de estos.
- La URL señala el repositorio oficial de EDK2.
- Como la terminal estaba en `/home/manumagnifico/bios-lab`, Git creó el destino `/home/manumagnifico/bios-lab/edk2`.

## Qué muestran las capturas

1. Git descargó los objetos del repositorio principal: 433 257 objetos y aproximadamente 339 MiB.
2. Empezó a clonar submódulos de EDK2, incluidos Brotli, MbedTLS, OpenSSL, libfdt y otros.
3. La opción recursiva siguió dentro del submódulo OpenSSL y comenzó dependencias anidadas, incluyendo Quiche y BoringSSL.
4. En un intento, Git mostró `Could not resolve host: github.com` para `oqs-provider` y reportó que reintentaría. Las capturas posteriores muestran que avanzó y descargó varios submódulos más.
5. Al final Git informó `Clone succeeded, but checkout failed`. Esto significa que la operación no terminó limpia: hay que revisar el estado exacto del repositorio antes de compilar o modificar el logo.

## Nota sobre el método recomendado por EDK2

El README oficial actual de EDK2 indica clonar el repositorio y luego ejecutar `git submodule update --init`. También advierte que `--recursive` no se recomienda para EDK2, porque intenta descargar código de submódulos anidados que el proyecto no usa. Por ese motivo no se repetirá el clonado recursivo.  
Fuente: [README oficial de EDK2, sección Submodules](https://github.com/tianocore/edk2#submodules).

## Estado y siguiente comprobación

- La carpeta `~/bios-lab/edk2` se creó.
- Hubo un error temporal de DNS que Git marcó para reintento.
- El último mensaje visible fue `Clone succeeded, but checkout failed`.
- **No se afirma que el árbol de trabajo ni todos los submódulos estén completos.**
- El siguiente paso es ejecutar `git status` dentro de `~/bios-lab/edk2` y revisar el resultado antes de intentar reparar o compilar.


## Verificación posterior y logo convertido

Después de revisar el checkout incompleto, se ejecutó:

```bash
cd "$HOME/bios-lab/edk2"
git submodule update --init
```

- `cd "$HOME/bios-lab/edk2"` entra a la carpeta del repositorio EDK2.
- `git submodule update --init` inicializa y coloca en la revisión requerida los submódulos declarados directamente por EDK2. No repite la descarga recursiva de submódulos anidados.
- La salida de la captura muestra los submódulos directos con `checked out`; eso documenta que esa operación terminó para los módulos mostrados.

Luego se comprobó el archivo BMP en `~/bios-lab`:

```bash
ls -l ~/bios-lab/*.bmp
file ~/bios-lab/Logo_UNIFRANZ_BMP3.bmp
```

- `ls -l` lista los BMP de la carpeta e informa tamaño y fecha.
- `file` identifica el tipo real del archivo, sin fiarse solo de la extensión.
- El resultado observado es un BMP Windows 3.x de **690 × 250 píxeles, 24 bits por píxel**, con datos de imagen de **518 000 bytes** y cabecera de **54 bytes**. El desplazamiento 54 corresponde al inicio de los píxeles en un BMP sin paleta.
- Esta comprobación confirma formato y dimensiones; por sí sola no confirma que EDK2 ya se haya compilado ni que QEMU muestre el logo.

![Submódulos directos inicializados y formato del BMP UNIFRANZ verificado](./evidencias/12-verificacion-submodulos-y-logo-bmp.png)


## Revisión del estado de tres submódulos

Se ejecutó una revisión de solo lectura desde `~/bios-lab/edk2`:

```bash
for p in \
  CryptoPkg/Library/OpensslLib/openssl \
  MdePkg/Library/BaseFdtLib/libfdt \
  UnitTestFrameworkPkg/Library/SubhookLib/subhook
do
  printf '\\n--- %s ---\\n' "$p"
  git -C "$p" status --short
  git -C "$p" rev-parse --short HEAD
done
```

- `git -C "$p" status --short` consulta el estado del repositorio indicado por `$p` sin cambiar la carpeta actual.
- `git rev-parse --short HEAD` muestra la revisión actual abreviada del submódulo.
- En OpenSSL aparecen varios submódulos internos con `M`; la salida indica diferencias en esos componentes internos.
- En `libfdt` y `subhook` aparecen archivos rastreados como `D` (ausentes del árbol de trabajo), aunque se muestra una revisión HEAD. Es una señal de checkout incompleto que queda documentada; no se borró ni restauró nada durante esta comprobación.
- Estas capturas no bastan para concluir si cada submódulo afecta o no a la compilación OVMF X64. Se revisará la configuración de compilación antes de decidir cómo proceder.

### Evidencias del diagnóstico

![Estado de submódulos internos de OpenSSL](./evidencias/13-diagnostico-openssl-submodulos.png)

![Archivos ausentes en el árbol de trabajo de libfdt](./evidencias/14-diagnostico-libfdt.png)

![Archivos ausentes en el árbol de trabajo de subhook](./evidencias/15-diagnostico-subhook.png)

## Paso siguiente pendiente: reemplazo del logo

La salida de la comprobación anterior confirmó que `MdeModulePkg/Logo/Logo.bmp` y `~/bios-lab/Logo_UNIFRANZ_BMP3.bmp` existen, pero que aún no se creó `Logo.bmp.original`. El reemplazo todavía no se ha ejecutado. La propuesta es guardar primero el logo TianoCore como respaldo y luego copiar el BMP UNIFRANZ sobre `Logo.bmp`; después se verificará con `ls -l` y `file`. La captura de la instrucción queda como referencia, no como evidencia de que el cambio ya ocurrió.

![Instrucciones pendientes para respaldar y reemplazar el logo](./evidencias/16-paso-pendiente-reemplazo-logo.png)


## Logo UNIFRANZ instalado en el código fuente

Se creó una copia del logo original de TianoCore y se copió el BMP de UNIFRANZ sobre `MdeModulePkg/Logo/Logo.bmp`. La secuencia ejecutada fue:

```bash
cd ~/bios-lab/edk2
cp MdeModulePkg/Logo/Logo.bmp MdeModulePkg/Logo/Logo.bmp.original
cp ~/bios-lab/Logo_UNIFRANZ_BMP3.bmp MdeModulePkg/Logo/Logo.bmp
ls -l MdeModulePkg/Logo/Logo.bmp
file MdeModulePkg/Logo/Logo.bmp
```

- La primera orden entra al código fuente de EDK2.
- La primera copia conserva el logo de TianoCore como `Logo.bmp.original` para poder recuperarlo.
- La segunda copia reemplaza `Logo.bmp` con el archivo UNIFRANZ.
- `ls -l` muestra el tamaño del archivo instalado; `file` comprueba su formato por el contenido.
- La salida observada confirma un BMP Windows 3.x de **690 × 250 píxeles**, **24 bits por píxel**, con tamaño total de **518 054 bytes** y datos de imagen de **518 000 bytes**.

Esto confirma el reemplazo del archivo en el árbol de fuentes. **Todavía no confirma la compilación del firmware ni la visualización del logo en QEMU.**

![Copia y verificación del logo BMP de UNIFRANZ en EDK2](./evidencias/17-reemplazo-logo-unifranz.png)


## Compilación de BaseTools: progreso observado

Se inició la compilación con el script recomendado por EDK2:

```bash
cd "$HOME/bios-lab/edk2"
OvmfPkg/build.sh -a X64
```

El script detectó GCC y comenzó por compilar BaseTools, el conjunto de utilidades que EDK2 necesita para procesar y construir el firmware. Las capturas registran varias partes de esa compilación:

1. Preparación de directorios y compilación del componente `Common`.
2. Compilación del codificador/descompresor Brotli usado por las herramientas.
3. Compilación de `VfrCompile` y componentes asociados de análisis de formularios.
4. GCC mostró una advertencia `-Wformat-overflow` en `mrhoist.c` sobre una llamada a `sprintf`. La salida continúa después de la advertencia; en estas capturas no se muestra que esa advertencia detenga el proceso.
5. Continúa la compilación de utilidades como `EfiRom`, `GenFfs`, `GenFv` y `GenSec`.
6. La última captura muestra verificaciones de Python con resultado `ok`.

**Estado según la evidencia disponible:** BaseTools avanzó por su proceso de compilación y algunas verificaciones terminaron correctamente. La última captura no muestra el mensaje final de `OvmfPkg/build.sh` ni el prompt de la terminal; por eso todavía no se marca la compilación completa de OVMF como exitosa. El archivo de firmware final debe confirmarse en la salida completa del terminal antes de iniciar QEMU.

![Inicio de la construcción de BaseTools desde OVMF](./evidencias/18-compilacion-basetools-inicio.png)

![Compilación del componente Brotli de BaseTools](./evidencias/19-compilacion-brotli.png)

![Compilación de VfrCompile y analizadores asociados](./evidencias/20-compilacion-vfrcompile.png)

![Advertencia de formato de cadena emitida por GCC durante la construcción](./evidencias/21-advertencia-mrhoist.png)

![Compilación de herramientas GenFv, GenFfs, GenSec y EfiRom](./evidencias/22-generacion-herramientas-basetools.png)

![Verificaciones de Python con resultados ok durante la construcción](./evidencias/23-pruebas-python-basetools.png)


## Compilación final de OVMF completada

Las capturas anteriores (18–23) muestran avances de BaseTools y verificaciones intermedias; en ese momento todavía no había evidencia del resultado final. Las capturas 24–35 documentan el siguiente comando de compilación y su finalización correcta.

Comando que aparece en la terminal:

```bash
cd ~/bios-lab/edk2
source edksetup.sh
build -a X64 -t GCC -b DEBUG -p OvmfPkg/OvmfPkgX64.dsc -n $(nproc)
```

- `cd` entra al checkout de EDK2 donde se reemplazó `MdeModulePkg/Logo/Logo.bmp`.
- `source edksetup.sh` carga en la terminal las rutas y variables del entorno EDK2, incluidas las herramientas BaseTools compiladas.
- `build` invoca el sistema de construcción de EDK2.
- `-a X64` selecciona firmware para arquitectura x86-64.
- `-t GCC` selecciona la cadena de herramientas GCC.
- `-b DEBUG` genera la variante de depuración.
- `-p OvmfPkg/OvmfPkgX64.dsc` selecciona la descripción de plataforma OVMF para X64.
- `-n $(nproc)` pide al sistema de compilación usar el número de procesadores lógicos que informa `nproc`, para realizar tareas en paralelo.

### Qué se ve durante el proceso

Las capturas 24–32 recorren metadatos de configuración y módulos/librerías de la plataforma (entre ellos BootLogoLib y BaseBmpSupportLib). Las líneas `make: Nothing to be done for 'tbuild'` indican que esos componentes ya estaban actualizados; no significan que la compilación haya fallado.

La captura 33 muestra la generación de volúmenes de firmware. La 34 muestra los archivos de firmware de código y variables. Finalmente, la 35 registra `- Done -`, la hora final, el tiempo total de **10 segundos**, el retorno al prompt y la verificación con `ls -l`.

### Resultado comprobado

La salida de `ls -l` confirma que se generaron:

- `Build/OvmfX64/DEBUG_GCC/FV/OVMF_CODE.fd`: **3 653 632 bytes**. Contiene el código ejecutable del firmware y se conecta a QEMU como dispositivo flash de solo lectura.
- `Build/OvmfX64/DEBUG_GCC/FV/OVMF_VARS.fd`: **540 672 bytes**. Es la plantilla de variables UEFI; para ejecutar una VM se usa una copia escribible, preservando esta plantilla.
- La captura 33 muestra además la generación de `OVMF.fd` y los volúmenes de firmware.

En BaseTools se había visto una advertencia del compilador sobre `sprintf` en `mrhoist.c`. La compilación continuó después y terminó con `- Done -`; por eso la registramos como advertencia observada, no como error fatal. Esta evidencia demuestra que el comando de build terminó y produjo los artefactos indicados.

### Evidencias de compilación

![Comando y configuración de la compilación OVMF X64](./evidencias/24-compilacion-comando-metadata.png)

![Construcción de librerías y servicios UEFI](./evidencias/25-compilacion-librerias-uefi.png)

![Módulos que incluyen BootLogoLib y librerías UEFI](./evidencias/26-compilacion-bootlogo-bmp.png)

![Construcción de componentes PEI y controladores](./evidencias/27-compilacion-pei-drivers.png)

![BaseBmpSupportLib y servicios de firmware](./evidencias/28-compilacion-bmp-support-services.png)

![Módulos de framebuffer y seguridad](./evidencias/29-compilacion-framebuffer-security.png)

![Módulos criptográficos y de red](./evidencias/30-compilacion-crypto-network.png)

![Librerías del administrador de arranque UEFI](./evidencias/31-compilacion-bootmanager-uefi.png)

![Controladores, BDS y UEFI Shell dentro de la construcción](./evidencias/32-compilacion-drivers-bds-shell.png)

![Generación de los volúmenes OVMF](./evidencias/33-compilacion-generacion-firmware.png)

![Archivos OVMF_CODE.fd y OVMF_VARS.fd generados](./evidencias/34-compilacion-archivos-code-vars.png)

![Compilación terminada y archivos verificados con ls](./evidencias/35-compilacion-exitosa-verificacion.png)

## Prueba final en QEMU: logo UNIFRANZ visible

Después de compilar OVMF con el BMP personalizado, se inició QEMU con el firmware recién generado. La captura de la terminal muestra el uso de `OVMF_CODE.fd` como flash de código en solo lectura y una copia `OVMF_VARS_after.fd` como flash de variables escribible. Así se evita modificar la plantilla de variables original del build.

La captura de la ventana de QEMU muestra el logo de UNIFRANZ en pantalla. Esto confirma que el firmware construido incluye y dibuja el logo reemplazado durante el inicio.

En la misma pantalla aparece `BdsDxe: No bootable option or device was found` y la invitación a abrir Boot Manager. Es el resultado esperado de esta prueba, que no adjunta un disco con sistema operativo: el firmware sí inicia y presenta el logo, pero luego no encuentra un sistema desde el cual continuar el arranque.

La terminal también muestra una advertencia de QEMU sobre la característica CPUID `svm` solicitada. Aunque el comando especificó `accel=kvm`, esa advertencia queda registrada; la evidencia visual confirma que la ventana de firmware arrancó y mostró el logo. No concluimos de esa imagen que la aceleración KVM haya usado todas las funciones de CPU solicitadas.

![Comando de QEMU con el OVMF compilado y archivo de variables separado](./evidencias/36-prueba-qemu-comando-ovmf-unifranz.png)

![QEMU muestra el logo de UNIFRANZ durante el inicio del firmware](./evidencias/37-prueba-qemu-logo-unifranz.png)

### Conclusión de esta etapa

Se reemplazó el BMP de TianoCore dentro del árbol EDK2, se compiló OVMF X64 en modo DEBUG y se arrancó el artefacto en QEMU. La ventana confirma visualmente el logo de UNIFRANZ. La ausencia de un dispositivo de arranque significa que esta demostración verifica el firmware y su splash, no el arranque de un sistema operativo.


## Arranque de Alpine Linux en QEMU

Después de verificar que OVMF personalizado muestra el logo, se adjuntó un disco virtual con Alpine Linux y se dejó continuar el arranque. Esta captura documenta una etapa posterior: ya no se ve solo el firmware, sino el sistema operativo invitado.

Lo que se observa en pantalla:

- La secuencia de inicio de Alpine continúa y varias tareas aparecen con estado `ok`.
- `fsck.fat` detecta diferencias entre el sector de arranque FAT y su copia de respaldo, y que el indicador de apagado sucio estaba activo.
- El sistema informa que limpió el indicador y reparó el sistema de archivos; luego completa el montaje y continúa el arranque.
- Aparece `Welcome to Alpine Linux 3.25`, la versión de kernel `7.3.8-0-lts`, el inicio de sesión como `root` y finalmente el prompt `unifranz-lab:~#`.

El mensaje de reparación indica que el volumen FAT no se había desmontado limpiamente antes de esta ejecución. La captura muestra que la reparación terminó y Alpine prosiguió hasta la sesión de root; no permite asegurar por sí sola el estado de todos los datos del disco. Si el aviso reaparece o el disco contiene datos importantes, conviene revisar la imagen del disco por separado antes de reutilizarla.

Esta prueba complementa el objetivo del proyecto: OVMF personalizado presenta el logo de UNIFRANZ y luego transfiere el control al medio de arranque, que llega a iniciar Alpine. La captura actual es de la consola del sistema ya iniciado, por lo que el logo del firmware ya no está en pantalla.

![Alpine Linux 3.25 inicia dentro de QEMU y llega al prompt root](./evidencias/38-arranque-alpine-qemu.png)
