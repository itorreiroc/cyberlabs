# Cyberlabs – Preparación del almacenamiento para virtualización

## 1. Objetivo

Preparar un almacenamiento dedicado para alojar las máquinas virtuales del laboratorio Cyberlabs sobre el equipo principal con Arch Linux.

La infraestructura de virtualización estará basada en:

- **Hipervisor:** KVM/QEMU.
- **Gestión de virtualización:** libvirt.
- **Interfaz gráfica:** virt-manager.
- **Sistema de archivos del almacenamiento:** ext4.
- **Formato de discos virtuales:** QCOW2.

Se ha decidido utilizar una partición independiente para las imágenes de las máquinas virtuales, manteniendo intactos los discos NVMe que contienen el sistema operativo Arch Linux.

## 2. Inventario del almacenamiento

Antes de realizar modificaciones, se identificaron los dispositivos de almacenamiento mediante:

```bash
lsblk -o NAME,FSTYPE,FSVER,LABEL,UUID,FSAVAIL,FSUSE%,MOUNTPOINTS,SIZE
```

La distribución relevante del equipo era la siguiente:

| Dispositivo | Tamaño | Sistema de archivos | Uso |
|---|---:|---|---|
| `/dev/nvme0n1` | 953,9 GiB | Btrfs | Sistema Arch Linux |
| `/dev/nvme1n1` | 931,5 GiB | Ext4 / Btrfs / FAT32 | Sistema Arch Linux, boot y EFI |
| `/dev/sdc` | 931,5 GiB | — | Almacenamiento secundario |
| `/dev/sdc1` | 50 GiB | ext4 | `/var` |
| `/dev/sdc2` | 300 GiB | ext4 | `/mnt/torrent` |

El dispositivo `/dev/sdc` disponía de espacio libre suficiente para crear una partición dedicada a las máquinas virtuales.

## 3. Creación de la partición

Se decidió reservar aproximadamente 250 GiB para el almacenamiento de las máquinas virtuales.

La distribución resultante de `/dev/sdc` queda de la siguiente manera:

| Partición | Tamaño aproximado | Uso |
|---|---:|---|
| `/dev/sdc1` | 50 GiB | `/var` |
| `/dev/sdc2` | 300 GiB | Torrents |
| `/dev/sdc3` | 250 GiB | Máquinas virtuales |
| Espacio sin asignar | 331,5 GiB | Reserva futura |

Se conserva el espacio restante sin particionar para futuras ampliaciones o necesidades del laboratorio.

**Nota:** la creación de la partición se realizó sobre el espacio libre del disco, sin modificar las particiones existentes.

## 4. Creación del sistema de archivos

Para la nueva partición se eligió **ext4**.

La elección responde a varios criterios:

- Estabilidad y madurez.
- Buen comportamiento con archivos de gran tamaño.
- Compatibilidad con QEMU, libvirt y QCOW2.
- Administración sencilla.
- Adecuado para un almacenamiento dedicado a imágenes de máquinas virtuales.

Se creó el sistema de archivos y se asignó una etiqueta identificativa:

```bash
sudo mkfs.ext4 -L CYBERLABS-VM /dev/sdc3
```

El sistema de archivos del host será ext4. Esto no condiciona el sistema de archivos que utilizarán las máquinas virtuales, ya que cada una tendrá su propio disco virtual.

### 4.1. Formato de los discos virtuales

Se utilizará QCOW2 (*QEMU Copy On Write*) para las imágenes de disco de las máquinas virtuales.

Entre sus características destacan:

- Aprovisionamiento dinámico (*thin provisioning*).
- Compatibilidad con snapshots.
- Posibilidad de utilizar imágenes base y discos derivados.
- Gestión eficiente del espacio disponible.

Es importante diferenciar ambos niveles:

| Nivel | Tecnología |
|---|---|
| Sistema de archivos del host | ext4 |
| Formato de los discos virtuales | QCOW2 |

## 5. Punto de montaje

Se ha elegido el directorio estándar de almacenamiento de imágenes de libvirt:

```text
/var/lib/libvirt/images
```

Se creó el directorio:

```bash
sudo mkdir -p /var/lib/libvirt/images
```

La utilización de esta ubicación facilita la integración posterior con los pools de almacenamiento de libvirt.

## 6. Configuración de `/etc/fstab`

Para garantizar que la partición se monte automáticamente durante el arranque, se incorporó una entrada en `/etc/fstab`.

Primero se identificó el UUID:

```bash
sudo blkid /dev/sdc3
```

UUID obtenido:

```text
0a601a6d-17b0-419e-91f2-660cebd7cd0f
```

Se añadió la siguiente entrada:

```fstab
# Imagenes VM
UUID=0a601a6d-17b0-419e-91f2-660cebd7cd0f /var/lib/libvirt/images ext4 rw,relatime 0 2
```

Se utiliza el UUID en lugar del nombre del dispositivo para evitar depender de la asignación dinámica de nombres `/dev/sdX`.

## 7. Verificación del montaje

Para comprobar que la configuración de `/etc/fstab` era correcta, se ejecutó:

```bash
sudo mount -a
```

El comando terminó sin errores.

A continuación, se verificó el montaje:

```bash
findmnt /var/lib/libvirt/images
```

Resultado:

```text
TARGET                  SOURCE    FSTYPE OPTIONS
/var/lib/libvirt/images /dev/sdc3 ext4   rw,relatime
```

También se comprobó la capacidad disponible:

```bash
df -h /var/lib/libvirt/images
```

Resultado:

```text
S.ficheros     Tamaño Usados  Disp Uso% Montado en
/dev/sdc3        246G    36K  233G   1% /var/lib/libvirt/images
```

### 7.1. Estado final del almacenamiento

| Propiedad | Valor |
|---|---|
| Dispositivo | `/dev/sdc3` |
| Etiqueta | `CYBERLABS-VM` |
| Sistema de archivos | ext4 |
| Capacidad | 246 GiB |
| Espacio disponible | 233 GiB |
| Punto de montaje | `/var/lib/libvirt/images` |
| Montaje persistente | Sí |
| Estado | Operativo |

La partición se encuentra correctamente montada y preparada para alojar las imágenes de las máquinas virtuales.

## 8. Organización prevista de las imágenes

Se propone organizar las máquinas virtuales mediante directorios independientes:

```text
/var/lib/libvirt/images/
├── windows-server-2025/
│   └── cl-dc01.qcow2
├── windows-11/
│   └── cl-win11-01.qcow2
└── debian-13/
    └── cl-debian01.qcow2
```

Esta estructura permitirá identificar fácilmente las imágenes y mantener una organización coherente conforme crezca el laboratorio.

## 9. Planificación de las máquinas virtuales

La primera fase del laboratorio contempla las siguientes máquinas:

| Máquina virtual | Identificador | vCPU | RAM | Disco virtual |
|---|---|---:|---:|---:|
| Windows Server 2025 | `CL-DC01` | 4 | 4 GiB | 80 GiB |
| Windows 11 | `CL-WIN11-01` | 4 | 6 GiB | 80 GiB |
| Debian 13 | `CL-DEBIAN01` | 2 | 2 GiB | 30 GiB |
| **Total** | | **10** | **12 GiB** | **190 GiB** |

Los discos virtuales se crearán con aprovisionamiento dinámico QCOW2. Por tanto, su capacidad máxima conjunta no implica que ocupen inmediatamente los 190 GiB físicos.

## 10. Próxima fase: instalación del entorno de virtualización

Con el almacenamiento preparado, el siguiente paso será configurar la infraestructura de virtualización en Arch Linux.

Componentes previstos:

| Componente | Función |
|---|---|
| KVM | Virtualización asistida por hardware |
| QEMU | Emulación y ejecución de máquinas virtuales |
| libvirt | Administración de máquinas virtuales, redes y almacenamiento |
| virt-manager | Administración gráfica |
| OVMF | Firmware UEFI para las máquinas virtuales |
| swtpm | Emulación de TPM 2.0, necesario para determinados requisitos de Windows 11 |

Antes de comenzar la instalación se comprobará:

1. Disponibilidad de las extensiones de virtualización de la CPU.
2. Carga de los módulos KVM del kernel.
3. Disponibilidad y versiones de los paquetes en los repositorios de Arch Linux.
4. Configuración de los servicios de libvirt.

Posteriormente se configurarán las redes virtuales aisladas del laboratorio, el almacenamiento de libvirt y las primeras máquinas virtuales.

---

**Estado de esta fase:** almacenamiento dedicado creado, formateado, montado y verificado correctamente.

**Proyecto:** Cyberlabs – Hybrid Infrastructure  
**Sistema anfitrión:** Arch Linux  
**Almacenamiento de virtualización:** `/dev/sdc3` (ext4)
