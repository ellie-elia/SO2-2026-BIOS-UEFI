# Galería de evidencias QEMU/OVMF

Capturas organizadas por etapa. Cada una incluye una explicación de lo que muestra y del alcance de esa evidencia.

**Alcance:** pruebas en QEMU/OVMF; no se modificó el firmware físico.

## 1. Ubuntu y preparación
### 01. Ubuntu anfitrión

![Captura 01: Ubuntu anfitrión](./01-ubuntu-version.png)

Identifica el sistema anfitrión como Ubuntu 26.04.1 LTS, donde se ejecutan las herramientas del laboratorio.

### 02. QEMU y OVMF ausentes

![Captura 02: QEMU y OVMF ausentes](./02-qemu-not-installed.png)

Las comprobaciones iniciales no encontraron QEMU ni la carpeta OVMF; por eso se instalaron antes de crear la VM.

### 03. Actualización de índices

![Captura 03: Actualización de índices](./03-apt-update.png)

apt update actualizó los índices y mostró los repositorios consultados; este paso no instala programas.

### 04. Resumen de instalación QEMU/OVMF

![Captura 04: Resumen de instalación QEMU/OVMF](./04-install-start.png)

apt muestra los paquetes y dependencias que instalará para QEMU/OVMF, además del espacio previsto y la confirmación.

### 05. Descarga e instalación

![Captura 05: Descarga e instalación](./05-install-progress-1.png)

Se ve una parte de la descarga de paquetes necesaria para la instalación.

### 06. Instalación de dependencias

![Captura 06: Instalación de dependencias](./06-install-progress-2.png)

Continúa el desempaquetado de bibliotecas y componentes de virtualización.

### 07. Configuración de paquetes

![Captura 07: Configuración de paquetes](./07-install-progress-3.png)

Se están configurando los paquetes de QEMU y OVMF; esta imagen es evidencia del proceso.

### 08. Instalación completada

![Captura 08: Instalación completada](./08-install-complete.png)

La instalación terminó y volvió al prompt. La disponibilidad de comandos se comprobó después.

### 09. Verificación de QEMU y OVMF

![Captura 09: Verificación de QEMU y OVMF](./09-verification.png)

Confirma la versión de QEMU, el estado de paquetes instalados y la presencia de archivos CODE y VARS de OVMF.

### 10. Aviso en primera copia

![Captura 10: Aviso en primera copia](./10-vars-copy-warning.png)

El primer intento de copia usó cp -n y mostró una advertencia sobre su comportamiento portable.

### 11. Copia de variables corregida

![Captura 11: Copia de variables corregida](./11-vars-copy-corrected.png)

Se repitió la copia usando la ruta explícita bajo $HOME para guardar las variables de la VM en BIOS-UEFI-lab.

### 12. Inicio de QEMU

![Captura 12: Inicio de QEMU](./12-qemu-launch.png)

El comando carga OVMF_CODE como solo lectura y una copia escribible de OVMF_VARS. La VM todavía no tiene sistema operativo.

### 13. Menú de arranque UEFI

![Captura 13: Menú de arranque UEFI](./13-uefi-menu.png)

Como no hay disco de arranque, OVMF ofrece su firmware setup y su EFI Internal Shell.

### 14. Menú principal de OVMF

![Captura 14: Menú principal de OVMF](./14-ovmf-setup-screen.png)

El menú de configuración de OVMF permite entrar al gestor de dispositivos, arranque y mantenimiento.

### 15. Secure Boot habilitado

![Captura 15: Secure Boot habilitado](./15-secureboot-enabled.png)

OVMF muestra Enabled, Attempt Secure Boot marcado y Standard Mode. Esto confirma el estado del firmware virtual, no el bloqueo de un archivo sin firma.

## 2. Variables y Secure Boot virtual
### 16. Instalación de virt-fw-vars

![Captura 16: Instalación de virt-fw-vars](./16-virt-fw-vars-install.png)

Se instalaron python3-virt-firmware y su dependencia para leer y modificar variables EFI de la VM.

### 17. Ayuda de virt-fw-vars

![Captura 17: Ayuda de virt-fw-vars](./17-virt-fw-vars-help.png)

La ayuda enumera operaciones de lectura, escritura y administración de claves; esta captura no significa que se hayan usado todas.

### 18. Lectura de variables EFI

![Captura 18: Lectura de variables EFI](./18-ovmf-secureboot-vars-read.png)

La consulta de solo lectura muestra SecureBootEnable ON y las variables PK, KEK, db, dbx y BootOrder en el almacén de la VM.

### 19. Segunda lectura de variables

![Captura 19: Segunda lectura de variables](./19-ovmf-secureboot-vars-read-repeat.png)

Se repitió la lectura para revisar el mismo almacén EFI antes de comenzar las copias de prueba.

### 20. Captura duplicada de la lectura

![Captura 20: Captura duplicada de la lectura](./20-ovmf-secureboot-vars-read-review.png)

Esta captura es idéntica a la imagen 19 y se conserva como duplicado de una evidencia reenviada.

### 21. Advertencia de pgrep

![Captura 21: Advertencia de pgrep](./21-qemu-process-check-warning.png)

pgrep advierte que el nombre del proceso supera el límite del modo usado. Esa salida no basta para concluir si QEMU estaba abierto.

### 22. Creación del respaldo

![Captura 22: Creación del respaldo](./22-secureboot-vars-backup-created.png)

Se creó un archivo de respaldo independiente para conservar las variables Secure Boot originales de la VM.

### 23. Respaldo idéntico verificado

![Captura 23: Respaldo idéntico verificado](./23-secureboot-vars-backup-verified.png)

cmp respondió que el respaldo y el origen eran idénticos byte por byte.

### 24. Copia de trabajo creada

![Captura 24: Copia de trabajo creada](./24-secureboot-vars-test-copy-created.png)

Se creó una copia separada para las pruebas; el archivo original y el respaldo quedaron aparte.

### 25. Secure Boot desactivado en copia

![Captura 25: Secure Boot desactivado en copia](./25-test-copy-secureboot-disabled.png)

virt-fw-vars cambió SecureBootEnable a False en la copia de prueba, no en el archivo original.

### 26. Lectura confirma Secure Boot OFF

![Captura 26: Lectura confirma Secure Boot OFF](./26-test-copy-secureboot-disabled-verified.png)

La lectura posterior confirmó SecureBootEnable OFF y mostró que las claves y el orden de arranque seguían presentes.

### 27. Menú con copia de prueba

![Captura 27: Menú con copia de prueba](./27-secureboot-test-copy-boot-menu.png)

Con la copia de prueba se inició OVMF y se abrió el menú del firmware.

### 28. OVMF muestra Disabled

![Captura 28: OVMF muestra Disabled](./28-secureboot-test-copy-disabled.png)

La pantalla de OVMF muestra Secure Boot Disabled y Attempt Secure Boot sin marcar.

### 29. Variable restaurada a ON

![Captura 29: Variable restaurada a ON](./29-test-copy-secureboot-enabled-variable.png)

virt-fw-vars volvió a leer SecureBootEnable ON en la copia de prueba después de restaurar el valor.

### 30. OVMF muestra Enabled

![Captura 30: OVMF muestra Enabled](./30-test-copy-secureboot-enabled-visual.png)

Al iniciar de nuevo OVMF, la interfaz mostró Enabled y Attempt Secure Boot marcado.

## 3. Aplicación EFI de prueba
### 31. Resumen de instalación del compilador

![Captura 31: Resumen de instalación del compilador](./31-test-tools-install-summary.png)

apt presentó el resumen para instalar gcc, gnu-efi y mtools; dosfstools ya estaba instalado. Indicó 40 MB de descarga y 136 MB de espacio.

### 32. Progreso de instalación de herramientas

![Captura 32: Progreso de instalación de herramientas](./32-test-tools-install-progress.png)

Se ve el progreso intermedio de descarga y desempaquetado de dependencias.

### 33. Herramientas instaladas

![Captura 33: Herramientas instaladas](./33-test-tools-install-complete.png)

El terminal muestra la configuración final de los paquetes y regresa al prompt sin error visible.

### 34. Estado de paquetes

![Captura 34: Estado de paquetes](./34-test-tools-package-check.png)

dpkg-query informa que gnu-efi, dosfstools y mtools están instalados. La consulta de gcc en esta captura quedó precedida por caracteres extra.

### 35. GCC y utilidades FAT disponibles

![Captura 35: GCC y utilidades FAT disponibles](./35-test-tools-fat-utilities.png)

GCC informa versión 15.2.0 y se localizan mkfs.fat, mcopy y mformat, útiles para preparar el disco FAT virtual.

### 36. Archivos de desarrollo gnu-efi

![Captura 36: Archivos de desarrollo gnu-efi](./36-gnu-efi-development-files.png)

El listado confirma encabezados EFI y archivos de enlace x86_64 incluidos por gnu-efi.

### 37. Bibliotecas de gnu-efi

![Captura 37: Bibliotecas de gnu-efi](./37-gnu-efi-libraries.png)

Se ven libefi.a y libgnuefi.a en /usr/lib, necesarias para enlazar la aplicación EFI.

### 38. Código en nano

![Captura 38: Código en nano](./38-unsigned-efi-source-in-editor.png)

Se muestra el código C en nano. El asterisco indica que todavía no estaba guardado en ese instante; luego se guardó antes de compilar.

### 39. Primer intento de conversión

![Captura 39: Primer intento de conversión](./39-unsigned-efi-build-objcopy-error.png)

El primer intento de conversión falló: objcopy informó que unsigned-test.so no tenía un formato reconocido. La compilación y el enlace anteriores sí terminaron.

### 40. Inspección del ELF

![Captura 40: Inspección del ELF](./40-unsigned-efi-elf-inspection.png)

file y readelf identificaron unsigned-test.so como un ELF64 válido. Luego se corrigió objcopy para elegir solo el formato de salida EFI.

### 41. Conversión EFI correcta

![Captura 41: Conversión EFI correcta](./41-unsigned-efi-conversion-success.png)

file reconoce unsigned-test.efi como una aplicación EFI PE32+ x86-64. No se le aplicó firma; falta probar el arranque con Secure Boot.


### 42. Disco virtual FAT32 listo para la prueba

![Captura 42: Disco virtual FAT32 con BOOTX64.EFI](./42-fat-disk-efi-file.png)

Se creó la imagen FAT32 de 256 MiB y mdir muestra el archivo BOOTX64.EFI (49 236 bytes) en EFI/BOOT, la ruta de arranque extraíble x86-64. La captura confirma que el archivo está dentro de la imagen; el intento de arranque con Secure Boot todavía está pendiente.


### 43. Copia aislada de variables con Secure Boot activado

![Captura 43: Copia de variables verificada y SecureBootEnable ON](./43-secureboot-test-copy-enabled.png)

La captura muestra que la copia OVMF_VARS_unsignedtest.fd es idéntica al archivo de variables original y que SecureBootEnable está en ON. Esta es la NVRAM independiente que se usará para intentar arrancar la aplicación desde la imagen FAT.


### 44. OVMF deniega el arranque del archivo EFI sin firma

![Captura 44: OVMF muestra Access Denied al cargar BOOTX64.EFI](./44-unsigned-efi-secureboot-access-denied.png)

OVMF detectó el dispositivo USB, intentó cargar Boot0002 desde la ruta de arranque y mostró “Access Denied — rejected probably by Secure Boot”, seguido de “No bootable option or device was found”. Es evidencia directa de rechazo por el firmware; la prueba de control con Secure Boot desactivado todavía debe confirmar que el mismo archivo sí puede ejecutarse en esa condición.
