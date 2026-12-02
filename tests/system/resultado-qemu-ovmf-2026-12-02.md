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

## Evidencia

Se recibieron capturas de pantalla de la salida de Ubuntu, la instalación, la verificación de paquetes y el menú UEFI de QEMU. Las capturas deben adjuntarse a este directorio del repositorio para quedar almacenadas como archivos de evidencia; este registro no afirma que las imágenes se hayan subido.

## Seguridad y alcance

La prueba usó firmware virtual OVMF y un archivo local de variables UEFI para la VM. No se ejecutaron herramientas de configuración del fabricante ni se modificó el firmware UEFI/BIOS del equipo físico.

## Próximo paso

Registrar las capturas como archivos en `tests/system/` y definir pruebas virtuales específicas para los parámetros que el MVP pueda aplicar y verificar en QEMU/OVMF.
