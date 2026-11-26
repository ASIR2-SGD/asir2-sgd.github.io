---
layout: default
title: TrueNAS
---
# Network Attached Storage (TrueNAS)

## Contexto
En el marco de actuación de la seguridad lógica, debemos proteger nuestra información ante pérdidas, manipulación indebida o rotura soportes de almacenamiento o catástrofes. Una forma de proteger nuestros datos es mediante copias de seguridad y redundancia de los mismos. 
Un RAID es un conjunto de soportes de almacenamiento combinados en una única unidad lógica para mejorar el rendimiento y la tolerancia a fallos o ambos.
Las copias de seguridad(backup) es un duplicado de archivos que permite guardarlos en otro lugar para poder restaurarlos si se pierden o daña.

## Objetivos
* Entender un RAID y sus diferentes tipos
* Implementar y configurar un RAID en un NAS (TrueNAS)
## Pasos previos

### Creación y manejo de volúmenes en incus VM
Para trabajar con dispositivos de bloques es necesario crear una **máquina virtual** en incus, esta a diferencia de los contenedores de sistema dispone de su propio kernel, pero desde el punto de vista del usuario la interfaz de comandos es la misma.
```bash
incus$ incus init  TrueNAS --vm --empty -c limits.memory=8GiB -c limits.cpu=4 -c security.secureboot=false 
```

Incus almacena los datos (imágenes,máquinas virutales, contenedores y custom) en _pools_ divididos en _volúmenes_ de diferentes tipos. Por defecto incus crea un pool denominado _default_. Podemos hacer uso de este pool para crear nuestros volumenes que simularán los discos de nuestro RAID.

Para crear los dispositivos de bloques (discos) utilizaremos los siguientes comandos en incus
```bash
incus$ incus storage volume list <pool>
incus$ incus storage volume create <pool> disk_a size=10MiB --type=block
incus$ incus storage volume delete <pool> disk_a
incus$ incus storage volume list <pool> -c tnc

```

| TYPE   | NAME   |
| ------ | ------ |
| custom | disk_b |
| custom | disk_c |
| custom | disk_d |
| custom | disk_e |
| custom | disk_f |
| custom | disk_g |

Una vez creado el volumen, lo asociamos a una instancia
```bash
$ incus config device add <instance> disk_a disk pool=default source=disk_a
$ incus config device removeº <instance> disk_a 
```
Alternativamente
```bash
$ incus storage volume attach <pool> disk_a <instance>
$ incus storage volume detach <pool> disk_a <instance>
```


## Actividad

Crea una instancia de **máquina virtual** denominada _TrueNAS_ y añadele cinco volúmenes de 5GiB

```bash
##lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   10G  0 disk 
├─sda1   8:1    0  100M  0 part /boot/efi
└─sda2   8:2    0  9.9G  0 part /
sdb      8:16   0   10M  0 disk 
sdc      8:32   0   10M  0 disk 
sdd      8:48   0   10M  0 disk 
sde      8:64   0   10M  0 disk 
```

```bash
incus config device add TrueNAS install disk source=~/Downloads/TrueNAS-27.0.0-RC.1.iso boot.priority=10
incus config device remove TrueNAS install
```

Vamos a simular que los dispositivos son de diferente naturaleza física y unos son discos duros magnéticos HDD y otros SSD.

| Device | Type |
| ---------- | -------- |
| /dev/sdb | HDD |
| /dev/sdc | HDD |
| /dev/sdd | HDD |
| /dev/sde | SSD |
| /dev/sdf | SSD |

Utilizaremos los dispositivos SSD para las aplicaciones que requieran acceso más rápido al sistema de almacenamiento.
Utiliza _lvm_ para crear el siguiente esquema de almacenamiento.

![lvm schema]({% link /resources/img/lvm.png %})



## Evaluable
* Entrega el _taskfile_ denominado _taskfile.yml_ que cree la instancia _lvm_ y configure los discos según el esquema indicado en clase. 
* El fichero `Taskfile` entregado debe tener como mínimo las siguienes tareas:
* __init__: creación y aprovisionamiento de la instancia denominada _acl_
* __destroy__: destrucción de la instancia _acl_
* __build__: construye la práctica (estrucutra de ficheros y directorios necesarios, usuarios, grupos, permisos)
* __clean__: Elimina todo lo creado en la tarea _build_
* __test__: Ejecuta los tests.
* 
## Anexo I. Comandos LVM
Se enumeran a continuación los comandos relacionados con la creción, eliminación y visualización de los volúmenes físicos, grupo de volúmenes y volúmenes lógicos.

**Volúmenes lógicos**
```bash
pvcreate /dev/sdX /dev/sdX
pvremove /dev/sdX
pvdisplay /dev/sdX
pvscan
pvs
```

```bash
root@lvm:~# pvs
  PV         VG Fmt  Attr PSize  PFree 
  /dev/sdb      lvm2 ---  10.00m 10.00m
  /dev/sdc      lvm2 ---  10.00m 10.00m
  /dev/sdd      lvm2 ---  10.00m 10.00m
  /dev/sde      lvm2 ---  10.00m 10.00m

```

**Grupo de volúmenes**
Cuando se utilizan volúmenes físicos para crear un grupo de volumen, sl espacio de disco se divide en extensiones de 4MB de forma predeterminada. El valor de la extensión es la cantidad mínima por la cual el volumen lógico puede ser incrementado o reducido. 

Si el valor predeterminado no es el deseado, el tamaño de la extensión puede ser especificado con la opción `-s` del comando `vgcreate`

```bash
vgcreate -s <PE_size> <volumen group> /dev/sdX /dev/sdX
vgreduce <volumen group> <phisical volume>
vgextend <volumen group> <phisical volume>
vgremove <volumen group>
vgdisplay <volumn group>
vgs
```

**Volúmenes lógicos**
```bash
lvcreate -L 10G -n <name> <volumen group>
lvcreate -l 20%VG -n <name> <volumen group>
lvcreate -l 100%FREE -n <name> <volumen group>
lvextend -l +10%VG <path logical volume> #/dev/volumen_group/logical_volumen
lvs
```

**Crea y monta sistema de archivos**

```bash
mkfs.ext4 /dev/volume_group/logical_volume
mount /dev/volume_group/logical_volume <local_mount_point>

```
Edita el fichero _/etc/fstab_ para hacer el punto de montaje permanente.

**Implementación RAID de LVM**
```bash
lvcreate --type raid1 -m 1 -L 1G -n raid1 my_vg
#three stripes + 1 parity
lvcreate --type raid5 -i 3 -L 1G -n raid5 my_vg 
#three stripes + 2 parity
lvcreate --type raid6 -i 3 -L 1G -n raid6 my_vg
```
## Anexo II. Referencias
* [An Introduction to LVM Concepts, Terminology, and Operations](https://www.digitalocean.com/community/tutorials/an-introduction-to-lvm-concepts-terminology-and-operations)
* [5.4.16. RAID Logical Volumes](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/6/html/)
* [5.4.3. Creating Mirrored Volumes](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/6/html/logical_volume_manager_administration/mirror_create)
