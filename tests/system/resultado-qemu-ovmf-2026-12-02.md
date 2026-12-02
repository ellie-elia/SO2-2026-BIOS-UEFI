# Registro de prueba QEMU/OVMF — 2026-12-02

## Objetivo

Comprobar que QEMU puede iniciar OVMF y mostrar el menú del firmware UEFI en una máquina virtual vacía, sin modificar el firmware del equipo físico.

## Entorno

- Sistema anfitrión: Ubuntu 26.04.1 LTS (codename `resolute`).
- QEMU: 10.2.1 (`1:10.2.1+ds-1ubuntu3.3`).
- OVMF: paquete instalado; archivos de firmware observados en `/usr/share/OVMF/`, incluidos `OVMF_CODE_4M.fd`, `OVMF_CODE_4M.secboot.fd` y `OVMF_VARS_4M.fd`.

## Preparación y ejecución

Actualización de índices e instalación de paquetes:

```bash
sudo apt update
sudo apt install qemu-system-x86 ovmf
```

Se creó una copia de variables UEFI para esta VM:

```bash
mkdir -p "$HOME/BIOS-UEFI-lab"
cp /usr/share/OVMF/OVMF_VARS_4M.fd "$HOME/BIOS-UEFI-lab/OVMF_VARS.fd"
```

Comando utilizado para iniciar QEMU con OVMF:

```bash
qemu-system-x86_64 -machine q35 -m 2048 -drive if=pflash,format=raw,readonly=on,file=/usr/share/OVMF/OVMF_CODE_4M.fd -drive if=pflash,format=raw,file="$HOME/BIOS-UEFI-lab/OVMF_VARS.fd" -display gtk
```

## Resultado observado

**Resultado: exitoso para la comprobación de inicio de OVMF.** La ventana de QEMU mostró el menú UEFI con las opciones `EFI Firmware Setup` y `EFI Internal Shell`.

La VM se inició sin disco ni sistema operativo invitado. Por tanto, este resultado confirma que QEMU cargó OVMF y presentó su menú UEFI; no demuestra todavía la aplicación de un perfil, la configuración de Secure Boot, el rollback ni la compatibilidad con herramientas de fabricantes en equipos físicos.

## Resultado de Secure Boot en la VM

**Estado observado: habilitado.** En Secure Boot Configuration, OVMF mostró `Current Secure Boot State: Enabled`, `Attempt Secure Boot` marcado y `Secure Boot Mode: Standard Mode`. Esto confirma el estado configurado del firmware virtual; no demuestra todavía que una imagen de arranque no firmada sea rechazada.

## Evidencias

Capturas recibidas y almacenadas en este directorio:

- [01-ubuntu-version.png](./01-ubuntu-version.png)
- [02-qemu-not-installed.png](./02-qemu-not-installed.png)
- [03-apt-update.png](./03-apt-update.png)
- [04-install-start.png](./04-install-start.png)
- [05-install-progress-1.png](./05-install-progress-1.png)
- [06-install-progress-2.png](./06-install-progress-2.png)
- [07-install-progress-3.png](./07-install-progress-3.png)
- [08-install-complete.png](./08-install-complete.png)
- [09-verification.png](./09-verification.png)
- [10-vars-copy-warning.png](./10-vars-copy-warning.png)
- [11-vars-copy-corrected.png](./11-vars-copy-corrected.png)
- [12-qemu-launch.png](./12-qemu-launch.png)
- [13-uefi-menu.png](./13-uefi-menu.png)
- [14-ovmf-setup-screen.png](./14-ovmf-setup-screen.png)
- [15-secureboot-enabled.png](./15-secureboot-enabled.png)
- [16-virt-fw-vars-install.png](./16-virt-fw-vars-install.png)
- [17-virt-fw-vars-help.png](./17-virt-fw-vars-help.png)
- [18-ovmf-secureboot-vars-read.png](./18-ovmf-secureboot-vars-read.png)
- [19-ovmf-secureboot-vars-read-repeat.png](./19-ovmf-secureboot-vars-read-repeat.png)
- [20-ovmf-secureboot-vars-read-review.png](./20-ovmf-secureboot-vars-read-review.png)
- [21-qemu-process-check-warning.png](./21-qemu-process-check-warning.png)
- [22-secureboot-vars-backup-created.png](./22-secureboot-vars-backup-created.png)
- [23-secureboot-vars-backup-verified.png](./23-secureboot-vars-backup-verified.png)
- [24-secureboot-vars-test-copy-created.png](./24-secureboot-vars-test-copy-created.png)
- [25-test-copy-secureboot-disabled.png](./25-test-copy-secureboot-disabled.png)
- [26-test-copy-secureboot-disabled-verified.png](./26-test-copy-secureboot-disabled-verified.png)
- [27-secureboot-test-copy-boot-menu.png](./27-secureboot-test-copy-boot-menu.png)
- [28-secureboot-test-copy-disabled.png](./28-secureboot-test-copy-disabled.png)
- [29-test-copy-secureboot-enabled-variable.png](./29-test-copy-secureboot-enabled-variable.png)

## Seguridad y alcance

La prueba usó firmware virtual OVMF y un archivo local de variables UEFI para la VM. No se ejecutaron herramientas de configuración del fabricante ni se modificó el firmware UEFI/BIOS del equipo físico.

## Inspección del archivo de variables OVMF

Se instaló la herramienta de Ubuntu `python3-virt-firmware` (versión 25.12-1) junto con su dependencia `python3-pefile`. La terminal confirmó que el ejecutable quedó en `/usr/bin/virt-fw-vars`.

Se consultó la ayuda y se ejecutó una lectura del archivo de variables de la VM Secure Boot:

```bash
virt-fw-vars -i "$HOME/BIOS-UEFI-lab/OVMF_VARS_secureboot.fd" --print
```

**Resultado observado:** la herramienta pudo leer el almacén de variables EFI. La salida mostró `SecureBootEnable: bool: ON`, variables `PK`, `KEK`, `db` y `dbx`, y el orden de arranque `0000, 0001`.

Esta fue una inspección de solo lectura. No se modificó el archivo de variables ni se aplicaron parámetros del perfil base. La presencia de estas variables en el archivo no demuestra por sí sola que una imagen de arranque no firmada sea rechazada.

## Respaldo del archivo Secure Boot de la VM

Con QEMU cerrado, se creó una copia del archivo de variables de la VM:

```bash
cp --no-clobber "$HOME/BIOS-UEFI-lab/OVMF_VARS_secureboot.fd" "$HOME/BIOS-UEFI-lab/OVMF_VARS_secureboot.backup.fd"
cmp -s "$HOME/BIOS-UEFI-lab/OVMF_VARS_secureboot.fd" "$HOME/BIOS-UEFI-lab/OVMF_VARS_secureboot.backup.fd" && echo "Respaldo idéntico"
```

**Resultado observado:** el comando respondió `Respaldo idéntico`; la copia ocupa 528 KB. El archivo original y su respaldo siguen sin modificaciones.

## Prueba controlada de edición de variables Secure Boot

Se creó una copia de trabajo `OVMF_VARS_secureboot.test.fd` y se comprobó que era idéntica al archivo original. Sobre esa copia se ejecutó:

```bash
virt-fw-vars --set-false SecureBootEnable --in-place "$HOME/BIOS-UEFI-lab/OVMF_VARS_secureboot.test.fd"
virt-fw-vars -i "$HOME/BIOS-UEFI-lab/OVMF_VARS_secureboot.test.fd" --print | grep -E '^(SecureBootEnable|PK|KEK|db|dbx|BootOrder)'
```

**Resultado observado:** la herramienta informó `set variable SecureBootEnable: False` y escribió la copia de prueba. La lectura posterior mostró `SecureBootEnable: bool: off`; también siguieron presentes las variables PK, KEK, `db` y `dbx`, y `BootOrder` permaneció en `0000, 0001`.

El cambio se limitó a la copia de prueba. El archivo original y su respaldo idéntico no se modificaron. QEMU estaba cerrado durante la operación. Esta prueba confirma la edición y lectura del almacén de variables, pero no demuestra todavía el efecto al iniciar una VM ni el rechazo de una imagen no firmada.


## Inicio de la VM con la copia de prueba

QEMU se inició con `OVMF_CODE_4M.secboot.fd` y `OVMF_VARS_secureboot.test.fd`. La captura [27-secureboot-test-copy-boot-menu.png](./27-secureboot-test-copy-boot-menu.png) muestra el menú UEFI con la entrada `EFI Firmware Setup`. La lectura del campo `Current Secure Boot State` en esta ejecución todavía está pendiente.


### Verificación visual con la copia modificada

Se inició QEMU con `OVMF_CODE_4M.secboot.fd` y `OVMF_VARS_secureboot.test.fd`. En Secure Boot Configuration, OVMF mostró `Current Secure Boot State: Disabled`, `Attempt Secure Boot: [ ]` y `Secure Boot Mode: Standard Mode`. La salida de la herramienta había mostrado `SecureBootEnable: bool: off` en ese mismo archivo de prueba.

**Resultado:** la prueba confirma que OVMF reflejó el cambio de la variable en el estado visual de la VM. No se probó todavía el arranque ni el rechazo de una imagen EFI sin firma.

Después se restauró la copia de prueba a Secure Boot activado:

```bash
virt-fw-vars --set-true SecureBootEnable --in-place "$HOME/BIOS-UEFI-lab/OVMF_VARS_secureboot.test.fd"
virt-fw-vars -i "$HOME/BIOS-UEFI-lab/OVMF_VARS_secureboot.test.fd" --print | grep '^SecureBootEnable'
```

**Resultado observado:** la lectura mostró `SecureBootEnable: bool: ON`. Se cambió el valor a `off`, se verificó visualmente como `Disabled` en OVMF y luego se restauró a `ON` en la copia de prueba. El archivo original y el respaldo idéntico no se tocaron. La restauración a `ON` se confirmó primero leyendo el archivo y luego visualmente: al iniciar QEMU con esta copia, OVMF mostró `Current Secure Boot State: Enabled`, `Attempt Secure Boot: [X]` y `Secure Boot Mode: Standard Mode`.

Capturas: [28-secureboot-test-copy-disabled.png](./28-secureboot-test-copy-disabled.png) y [30-test-copy-secureboot-enabled-visual.png](./30-test-copy-secureboot-enabled-visual.png).

## Próximo paso

Definir pruebas virtuales específicas para los parámetros que el MVP pueda aplicar y verificar en QEMU/OVMF.


## Preparación de una imagen EFI de prueba sin firma

Se instalaron herramientas para construir una aplicación EFI de prueba y preparar una imagen FAT virtual: `gcc` (15.2.0), `gnu-efi` (4.0.0-1) y `mtools` (4.0.49-1). `dosfstools` (4.2-1.2build1) ya estaba instalado. La instalación terminó correctamente y usó aproximadamente 136 MB. La captura 34 muestra que dpkg reporta `gnu-efi`, `dosfstools` y `mtools` como instalados; la consulta `gcc --version` no se ejecutó correctamente por un prefijo de pegado accidental en la terminal. La comprobación posterior confirmó `gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`. También se verificó la disponibilidad de `/usr/sbin/mkfs.fat`, `/usr/bin/mcopy` y `/usr/bin/mformat`. Evidencia: capturas 31–35; la versión de GCC se confirmó con la salida de terminal recibida.

La captura 36 confirma la presencia de los encabezados `/usr/include/efi/efi.h` y `/usr/include/efi/efilib.h`, además de los objetos y archivo de enlace para x86_64. La captura 37 confirma las bibliotecas `/usr/lib/libefi.a` y `/usr/lib/libgnuefi.a`. La captura 38 muestra el código fuente de la aplicación EFI de prueba abierto en nano. En esa captura el archivo aparecía sin guardar; luego se ejecutó la compilación desde la terminal. La compilación y el enlace terminaron, pero la conversión falló: `objcopy` informó `unsigned-test.so: file format not recognized`. La inspección confirmó que `unsigned-test.so` es ELF64 válido. La causa fue usar `--target`, que fija formato tanto de entrada como de salida; para convertir desde ELF se debe seleccionar solo el formato de salida con `--output-target`. Todavía no se obtuvo el archivo EFI final ni se probó su carga en Secure Boot. Las capturas 39–40 registran el diagnóstico.
