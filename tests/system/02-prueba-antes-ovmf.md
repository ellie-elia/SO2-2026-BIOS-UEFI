# Prueba “antes”: arranque con OVMF original

**Objetivo:** registrar el aspecto del firmware OVMF instalado antes de personalizarlo con el logo de UNIFRANZ.

## Evidencias

### Pantalla del firmware

![Pantalla de arranque del OVMF original con el logo TianoCore y sin un dispositivo de arranque](./evidencias/05-arranque-ovmf-original-tianocore.png)

La pantalla muestra el logo TianoCore y los mensajes `BdsDxe: No bootable option or device was found` y `Press any key to enter the Boot Manager Menu`.

### Comando y monitor de QEMU

![Comando QEMU utilizado para arrancar OVMF original y el monitor de QEMU](./evidencias/06-comando-prueba-ovmf-original.png)

## Preparación registrada

```bash
mkdir -p ~/bios-lab
cp /usr/share/OVMF/OVMF_VARS_4M.fd ~/bios-lab/OVMF_VARS_before.fd
```

- `mkdir -p ~/bios-lab` crea el directorio de laboratorio si todavía no existe. `-p` evita error si ya existía.
- `cp` copia la plantilla de variables UEFI a un archivo propio del laboratorio. El firmware de código compartido por Ubuntu permanece sin modificar; QEMU escribe sus variables en la copia del directorio personal.

## Comando de arranque ejecutado

```bash
qemu-system-x86_64 \
  -machine q35,accel=kvm \
  -m 1024 \
  -drive if=pflash,format=raw,unit=0,readonly=on,file=/usr/share/OVMF/OVMF_CODE_4M.fd \
  -drive if=pflash,format=raw,unit=1,file=$HOME/bios-lab/OVMF_VARS_before.fd \
  -vga std \
  -display gtk \
  -monitor stdio
```

### Explicación parámetro por parámetro

- `qemu-system-x86_64`: inicia el emulador QEMU para una máquina x86-64.
- `\`: continúa el mismo comando en la línea siguiente de la terminal.
- `-machine q35,accel=kvm`: usa el tipo de máquina virtual Q35 y solicita la aceleración KVM.
- `-m 1024`: asigna 1024 MiB de memoria RAM virtual.
- Primer `-drive if=pflash...`: presenta el archivo `OVMF_CODE_4M.fd` como firmware UEFI en memoria flash; `unit=0` identifica la unidad de código y `readonly=on` lo protege contra escritura.
- Segundo `-drive if=pflash...`: presenta `OVMF_VARS_before.fd` como la unidad de variables UEFI; `unit=1` la separa de la imagen de código y permite guardar cambios dentro de la copia del laboratorio.
- `-vga std`: proporciona el adaptador VGA estándar para la salida de video.
- `-display gtk`: muestra la pantalla de la máquina virtual en una ventana GTK.
- `-monitor stdio`: deja el monitor de comandos de QEMU en la terminal desde la que se inició.

## Resultado observado

- El OVMF original mostró el logo de TianoCore.
- El firmware indicó que no encontró una opción/dispositivo arrancable. El comando no conecta un disco con un sistema operativo, así que ese mensaje es coherente con esta prueba de firmware.
- La terminal mostró la advertencia `host doesn't support requested feature: CPUID[...].ECX.svm [bit 2]`. La VM continuó hasta mostrar el firmware; por tanto, la advertencia no impidió esta ejecución. La causa de la característica SVM no se determina con estas capturas.
- La imagen documenta el “antes”. Todavía no demuestra que el logo personalizado de UNIFRANZ funcione.

**Conclusión:** la prueba visual de referencia del firmware original quedó registrada. El siguiente resultado que falta es compilar OVMF/EDK2 con el logo institucional y repetir el arranque para comparar.
