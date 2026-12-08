# Verificación inicial de virtualización KVM y espacio

**Fecha de la evidencia:** 8 de diciembre de 2026  
**Objetivo:** comprobar las condiciones básicas del equipo Ubuntu antes de continuar con la compilación de OVMF/EDK2 para mostrar el logo de UNIFRANZ.

## Evidencia

![Terminal con las comprobaciones de virtualización, dispositivo KVM y espacio libre](./evidencias/00-verificacion-kvm-espacio.png)

La captura muestra los tres comandos ejecutados y sus salidas.

## Explicación comando por comando

### 1. Revisar si Linux ve las funciones de virtualización del procesador

```bash
egrep -c '(vmx|svm)' /proc/cpuinfo
```

- `/proc/cpuinfo` contiene información que Linux expone sobre los procesadores.
- `egrep` busca líneas que coincidan con la expresión indicada.
- `vmx` identifica la extensión de virtualización de Intel; `svm`, la de AMD.
- `-c` pide contar las coincidencias.

**Resultado observado:** `32`.

**Qué permite concluir:** Linux ve 32 entradas de procesador con una de esas extensiones. Esto es una señal favorable para la virtualización por hardware, pero por sí solo no demuestra que el usuario pueda abrir KVM.

### 2. Comprobar que exista el dispositivo de KVM

```bash
ls -l /dev/kvm
```

- `ls` lista un archivo o dispositivo.
- `-l` presenta detalles como permisos, propietario y grupo.
- `/dev/kvm` es el dispositivo que usan QEMU y KVM para la aceleración de virtualización.

**Resultado observado:** `crw-rw----+ 1 root kvm 10, 232 Dec 8 17:30 /dev/kvm`.

**Qué permite concluir:** el dispositivo KVM existe. La salida muestra que pertenece a `root` y al grupo `kvm`; el signo `+` señala que hay información adicional de permisos ACL. Esta captura no verifica por sí sola si la cuenta actual tiene permiso de acceso, así que se comprobará antes de iniciar QEMU con KVM.

### 3. Revisar el espacio libre en la carpeta personal

```bash
df -h ~
```

- `df` informa el espacio de los sistemas de archivos.
- `-h` muestra los tamaños en unidades fáciles de leer (G, M).
- `~` representa la carpeta personal del usuario.

**Resultado observado:** sistema de archivos `/dev/nvme0n1p6`, tamaño `50G`, usado `27G`, disponible `21G`, uso `57%`, montado en `/`.

**Qué permite concluir:** hay 21 GB disponibles, por encima del mínimo de 15 GB definido para este trabajo.

## Resumen de esta comprobación

- El procesador expone funciones de virtualización a Linux.
- El dispositivo `/dev/kvm` está presente.
- El espacio libre reportado es 21 GB; se cumple el umbral solicitado de 15 GB.
- Estos comandos solo consultan información: no instalan paquetes ni modifican archivos.
- Falta comprobar el permiso efectivo de la cuenta sobre `/dev/kvm` antes de usar la aceleración KVM.

**Estado:** comprobación inicial completada; aún no se ha instalado software ni se ha compilado OVMF en este paso.
