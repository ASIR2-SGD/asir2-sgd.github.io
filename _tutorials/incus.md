---
layout: default
title: "Incus"

---
# Incus 
## Introducción
Incus es un software de gestión de contenedores y máquinas virtuales. Con *incus* puedes gestiónar tus instancias mediante la linea de comandos haciéndolo muy útil para el despliegue de aplicaciónes y máquinas virtuales.

## Virtual machines vs. system containers
![virtual machines vs system containers](https://linuxcontainers.org/incus/docs/main/_images/virtual-machines-vs-system-containers.svg)

## Incus commands
### Instalation
 ```bash
$ wget -q -O - https://pkgs.zabbly.com/key.asc | gpg --show-keys --fingerprint
$ wget -O /etc/apt/keyrings/zabbly.asc https://pkgs.zabbly.com/key.asc

$ sh -c 'cat <<EOF > /etc/apt/sources.list.d/zabbly-incus-stable.sources
Enabled: yes
Types: deb
URIs: https://pkgs.zabbly.com/incus/stable
Suites: $(. /etc/os-release && echo ${VERSION_CODENAME})
Components: main
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/zabbly.asc

EOF'
 
```
### Init setup
```bash
$ sudo usermod -a -G incus-admin <user>
$ newgrp incus-admin
```
### Initial configuration
```bash
$ incus admin init
```
### Create instance
```bash
$ incus image list images:
$ incus launch images:ubuntu/24.04 <instance name>
$ incus launch images:ubuntu/24.04 <instance name> --network <network>
$incus launch images:ubuntu/noble host1 --storage <pool> --device root,size=40GiB

$ incus launch --vm images:ubuntu/noble/desktop desktop -c limits.memory=3GiB -c limits.cpu=4 --console=vga
$ incus copy <source instance> <dst instance>
```
### Import/export containers
```bash
$ incus export <instance_name> backup0.tar.gz
$ incus import backup0.tar.gz [<instance_name>]
```

### Basic provisioning
```bash
$ incus exec <instance> -- bash -c 'apt-get update && apt-get -y install  aptitude wget bash-completion gpg nano xsel vim' 
```


### List instances

 ```bash
$ incus list -c ns4t
$ incus list -c n -f csv
``` 
 ### Exec commands
 ```bash
$ incus exec <instance> -- <command> --force-noninteractive
$ incus exec <instance> -- <command>
```

### Global config
 ```bash
$ incus config show
$ incus config set core.http-address :8443
$ incus config set core.dns-address <ip>
$ incus config trust list
$ incus config trust add-certificate <file>
``` 
 
### File push
```bash
$ incus file push <source path> <instance>/<path>
$ incus file push /etc/hosts foo/etc/hosts
$ incus file push <source file> <instance>/<path> --gid 1001 --uid 1001

``` 
### Profiles
 ```bash
$ incus profile list
$ incus profile show default
$ incus profile edit <profile_name>
$ incus profile create <profile_name> << EOF
devices:
	shared_dir:
		path: /shared_container
		shift: "true"
		type: disk
		source: /source_host
EOF


``` 
### Shared folders
```bash
$ incus config device add <instance> mysharedfolder disk source=/home/<host_user>/incus_shared/ path=<instance path> shift=true
$ incus config set <instance> raw.idmap="both 1000 2000"
$ incus config set <instance> raw.idmap="uid 50-60 500-510"
$ incus config set <instance> raw.idmap="gid 100000-110000 10000-20000"
```

### Incus TLS
Obtenemos un certificado de nuestra CA

```bash
$step ca  certificate incus --san=incus.ies.grao --san=server.ies.grao --san=incus.casacam.net --san=localhost --san=127.0.0.1 /tmp/server.crt /tmp/server.key

$cp /tmp/server.key /var/lib/incus/
$cp /tmp/server.crt /var/lib/incus/
```


### Autenticacion OIDC

```bash
config:
  core.https_address: :8443
  oidc.audience: https://server.ies.grao:8443
  oidc.claim: preferred_username
  oidc.client.id: incus
  oidc.issuer: https://authelia.ies.grao:9091
  oidc.scopes: openid,email,profile,groups
```

Actualizamos el fichero de nuestro _IdP_ (authelia)

```yaml
      - client_id: 'incus'
        client_name: 'Incus'
        public: true
        authorization_policy: 'one_factor'
        require_pkce: false
        pkce_challenge_method: ''
        redirect_uris:
          - 'https://incus.ies.grao/oidc/callback'
          - 'https://incus.ies.grao:8443/oidc/callback'
        audience:
          - 'https://incus.ies.grao:8443'
          - 'https://incus.ies.grao'
        scopes:
          - 'openid'
          - 'offline_access'
          - 'profile'
          - 'email'
          - 'groups'
        response_types:
          - 'code'
        grant_types:
          - 'authorization_code'
          - 'refresh_token'
        access_token_signed_response_alg: 'RS256'
        userinfo_signed_response_alg: 'none'
        token_endpoint_auth_method: 'none'
        consent_mode: 'auto'
        pre_configured_consent_duration: '1 week'
```

```bash

```


### Network
#### Managed bridged network
> [!NOTE]
> Incus `managed bridged network` crea una subred para cada máquina virtual, la ip la obtiene de un servidor DHCP que crea para dicho segmento.
---
```bash
$ incus network list
$ incus network show incusbr0
$ incus network create asirnetwork \
      ipv4.address=<ip/prefix> \
      ipv6.address=none ipv4.nat=true \ 
      ipv4.dhcp.ranges = <ip-first>-<ip-last> \
      ipv4.dhcp.routes=<network>,<next-hop>, 0.0.0.0/0,<default_gw> 
$ incus network attach <network> <instance> [<device_name>] [<interface_name>]
$ incus config device add <instance_name> <device_name> nic network=<network_name>
$ incus network delete <network>
$ incus config device set <instance> eth0 ipv4.address=x.x.x.x

```
**Ejemplos**
* Crea red _LAN_ (192.168.82.0/24)
```bash
$ incus network create LAN \
	 ipv4.address=192.168.82.1/24 \
	 ipv6.address=none ipv4.nat=true \
	 ipv4.dhcp.ranges=192.168.82.150-192.168.82.220
```

* Cambiar la ip de una instancia
```bash
$ incus config device set <instance> eth0 ipv4.address=x.x.x.x
```

* Asocia network _LAN_ con nuevo interfaz _eth2_
```bash
$ incus network attach LAN c1 eth2
$ incus config device add c1 eth1 nic network=LAN
```

* Asocia mediante una conexion _macvlan_ la interfaz física _enp1s0_ con _eth2_
```bash
$ incus network attach enp1s0 c1 eth2
$ incus network detach enp1s0 c1
$ incus config device add c1 eth3 nic name=eth3 nictype=macvlan parent=enp1s0
$ incus config device remove c1 eth3
```
* Asocia mediante una conexion _physical_ la interfaz física _enp1s0_ con _eth2_
```bash
$ incus config device add c1 eth3 nic name=eth3 nictype=pyshical parent=enp1s0
$ incus config device remove c1 eth
```


 #### Unmanaged bridged network (using `nmcli` (NetworkManager))
>[!NOTE]
> Incus `unmanaged bridged network` necesita de configuración adicional en el _host_ (crear un bridge). obtiene la IP de la LAN donde se encuentra el _host_
 
* Create bridge
	 ```bash
	 $ nmcli con show
	 $ nmcli connection show --active
	 $ sudo nmcli con add ifname br0 type bridge con-name br0
	 $ sudo nmcli con add type bridge-slave ifname eno1 master br0
	 $ nmcli -f bridge con show br0
	 $ brctl show	 
	 ```
* Disable "Wired connection 1" and turn no br0
	 ```bash
	 $ sudo nmcli con down "Wired connection 1"
	 $ sudo nmcli con up br0  
	 ```
	 - Create a bridge profile
	 ```bash
	 $ incus create profile bridge
	 $ incus profile device add bridge eth0 nic name=eth0 nictype=bridged parent=br0
	 ``` 
* Launch image with bridge profile
	 ```bash
	 $ incus launch images:ubuntu/noble lan --profile default --profile bridge
	 ```
### Macvlan 
>[!NOTE]
> Incus `macvlan network` **NO** requiere de configuración adicional, esta basada en un modulo del kernel de linux _legacy_.  obtiene la IP de la LAN donde se encuentra el _host_ pero la limitación es que las comunicaciónes entre el _host_ y la _VM_ no son posibles.

* Create a `macvlan` network
```bash
$ incus network create macvlan --type=macvlan parent=enp1s0
$ incus config device override <instace> eth0 network=macvlan
``` 
 
* Create a `macvlan` profile
```bash
	 $ incus create profile bridge
	 $ incus profile device add bridge eth0 nic name=eth0 nictype=macvlan parent=br0
``` 
* Launch image with `macvlan` profile
	 ```bash
	 $ incus launch images:ubuntu/noble lan --profile default --profile macvlan
	 ```

### Storage
```bash
$ incus storage show
$ incus storage info <pool_name>
$ incus storage set <pool_name> size=<new_size>GiB
 ``` 

 * Load iso as a volume
 ```bash
 $ incus storage volume import default ~/Download/file.iso file.iso --type=iso
 $ incus config device add <insance> boot-media disk pool=default source=file.iso boot.priority=10
 ```
* USB
Acceder al dispositivo USB desde la instancia 
```bash
$ lsusb
Bus 002 Device 002: ID 30de:6545 KIOXIA TransMemory
$ incus config device add <instance> ext-usb usb vendorid=39de productid=6545 boot.priority=10
```

Boot from USB
```bash
incus config device add <instance> usb-boot disk source=/dev/sdd boot.priority=10
```

Boot from UEFI USB with QEMU (testing purposes)
```bash
sudo qemu-system-x86_64 --enable-kvm -m 4096 -bios /usr/share/ovmf/OVMF.fd -drive file=/dev/sdd,format=raw -boot menu=on
```

Legacy VM (CSM not UEFI)
```bash
incus config set <vm-name> security.csm=true security.secureboot=false
```



### Projects
Podemos agrupar las instancias relacionadas en projectos. Cada projecto puede tener perfiles, networks, storege and images específicas.

[!NOTE]
> Para mantener nuestras networks aisladas en cada projecto, tenemos que activar `features.networks` en el projecto.
`incus project set <project_name> features.networks=true`

```bash
$ incus project create <project_name>
$ incus project create <project_name> --config features.networks=true  #isolate networks
$ incus project set <project_name> limits.containers=5
$ incus project list
$ incus project switch <project_name>
$ incus project show <project_name>
 ```

 [!NOTE]
> Por defecto los _profiles_ son aislados por projecto, por lo tanto no tienen acceso al perfil por defecto. Será necesario copiar el perfil por defecto para poder crear instancias.
`incus profile show default --project default | incus profile edit default`

 
### Custom images 

#### Install Freedos in USB through incus VM
```bash
$ incus init broker --empty --vm -c security.csm=true security.secureboot=false
$ incus init broker --empty --vm -c security.csm=true security.secureboot=false
$ incus init broker --empty --vm -c security.csm=true security.secureboot=false


```

#### [Linux based images](https://discussion.scottibyte.com/t/incus-virtual-machine-custom-installation/407)
```bash
$ incus init mint --empty --vm
$ incus config device override mint root size=20GiB
$ incus config set mint limits.cpu=4 limits.memory=4GiB
$ incus config device add mint install disk source=<mint.iso> boot.priority=10
$ incus start mint --console=vga
$ incus config device remove mint install
$ incus console mint --type=vga
$ incus publish mint --alias mint22-image
$ incus launch --vm mint22-image mint22 -c limits.memory=4GiB -c limits.cpu=4 -c security.secureboot=false --console=vga

```
#### [Windows based](https://discussion.scottibyte.com/t/super-easy-windows-11-install-in-an-incus-vm/679)
```bash
$ wget https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/virtio-win-0.1.271-1/virtio-win-0.1.271.iso
$ incus init win11 --empty --vm
$ incus config device override win11 root size=85GiB
$ incus config set win11 limits.cpu=4 limits.memory=8GiB
$ incus config device add win11 vtpm tpm path=/dev/tpm0
$ incus config device add win11 disk install source=<windows11.iso> io.bus=usb boot.priority=10
$ incus config device add win11 virtio disk source=/home/<user>/Downloads/virtio-win-0.1.271.iso io.bus=usb boot.priority=5
$ incus start win11 --console=vga
$ incus console win11 --type=vga
$ incus config device remove win11 install
$ incus config device remove win11 virtio
$ incus publish win11 --alias win11-image
```
### Running Graphical Applications in Incus Containers

**Opción 1. Creando un perfil**
* Descargar _X11.profile_
```bash
$ wget -O ~/X11.profile https://raw.githubusercontent.com/ASIR2-SGD/asir2-sgd.github.io/refs/heads/main/resources/files/X11-mini.profile
```
* Crear un perfil para poder ejecutar aplicaciones gráficas en un contenedor

```bash
$ incus profile create X11 < X11-mini.profile
```
* Lanzar la imagen con el nuevo _profile_ o asignarlo a algun contenedor existente
```bash
$ incus launch images:ubuntu/noble/ --profile default --profile X11 <instance>
$ incus profile add profile <instance> X11 
```
* Activar X11 socket y display
```bash
incus exec <instance> -- bash -c 'cat > /etc/profile.d/lxc-x11.sh << EOF
export DISPLAY=:0
export PULSE_SERVER=/mnt/pulse.sock
export XDG_SESSION_TYPE=x11
ln -fs /mnt/X0 /tmp/.X11-unix/X0
EOF
'
```

> [!WARNING]
> El socket X11 creado en el _profile_ estable que tanto el usuario en el contendor como en el host tengan el valor uid y gid igual a 
> 1000, esto quiere decir que para ejecutar aplicaciones _X11_ debemos loguearnos con el usuario _ubuntu_ (uid:1000) y del mismo modo, en 
> en nuestro host deberemos loggearnos con el usuario _uid:1000_. Esto último no será posible en mucho casos, por lo que deberemos 
> modificar la directiva _security.uid_ y _security.gid_ tanto en el socket _x11_ como en el _pulse_.

```bash
incus profile edit X11
```

**Opción 2. Sin crear perfil**
```bash
    incus config device add lan3 X11 proxy bind=instance connect=unix:/tmp/.X11-unix/X0 \
    uid=1000 gid=1000 mode=0700 \
    listen=unix:/tmp/.X11-unix/X0 \
    security.gid=$(id -u) security.uid=$(id -g)
```

```bash
incus exec <instance> -- bash -c 'cat > /etc/profile.d/lxc-x11.sh << EOF
export DISPLAY=:0
export XDG_SESSION_TYPE=x11
EOF
'
```

Para comprobar que las aplicaciones gráficas y el audio funciona desde el contenedor, instalaremos las siguientes aplicaciones y utilidades
```bash
sudo apt-get install x11-apps mesa-utils pulseaudio pulseaudio-utils alsa-utils
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt -y install ./google-chrome-stable_current_amd64.deb
```
Para comprobar el correcto funcionamiento de los gráficos podemos utilizar las utilidades _xclock_ _glxgears_. Para el audio _speaker-test_





 ### Anexo I. Links
 * [linux containers](https://images.linuxcontainers.org/)
 * [# Running Graphical Applications in Incus Containers](https://regrow.earth/blog/2024-10-29_gui-apps-in-incus-containers/)
 
 