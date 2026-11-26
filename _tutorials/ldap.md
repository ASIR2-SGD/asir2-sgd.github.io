---
layout: default
title: ldap
---
# OpenLDAP

## Definiciónes
* **Identity Provider (IdP)** 
Actúa como un sistema centralizado que almacena, gestiona y autentica las identidades digitales de los usuarios

* **LDAP. Lightweight Directory Access Protocol**
Protocolo estandar abierto usado para el acceso y manejo de un directory de información a traves de una red IP. su uso principal es para la centralización de autenticación de usuarios, autorización y almacenamiento de información sobre usuarios,dispositivos organizados de forma jerárquica (árbol)

## Conceptos

* _Estructura de Árbol (DIT)_: Los datos se guardan en un árbol jerárquico llamado Directory Information Tree
Inserta el diagrama de red dibujado en papel donde se representa:

* _Nodo_: Es cada objeto individual dentro del directorio, como un usuario, un grupo o una impresora.

* _Attributes_: Son los datos concretos que describen a una entrada (por ejemplo, el correo electrónico, el número de teléfono o el nombre de usuario)

* _DN (Distinguished Name)_: Es la dirección única y completa de una entrada dentro del árbol, que indica exactamente dónde está situada

* _Schema/ObjectClass/Tipo_: Determina las características del nodo, en particular conjunto de atributos se pueden guardar en un nodo
    * _Structural_: Define la naturaleza principal del nodo. Toda entrada debe tener una y solu una clase estructural principal. 
    * Auxiliar: Añade atributos adicionales opcionales a una entrada existente. puden tener cero o varias.
    * Abstract: Sirve como base en la jerarquía. La clase universal **top** es de este tipo.

**Ejemplo DIT**
![DIT example](https://www.openldap.org/doc/admin21/intro_dctree.gif)


## Instalación

```bash
apt-get install slapd ldap-utils
```

> **note** Note
> Para cambiar el sufijo de nuestro directorio de información (DIT) así como establecer la contraseña de administrador ejecutamos el comando _dpkg-reconfigure slapd_

### Config tree
Las nuevas versiones de _slapd_ se configuran desde el propio servicio por un DIT separado, permitiendo configuración dinámica sin necesidad de parar el servicio.
El DIT de configuración tiene el sufijo **cn=config** e inicialmente únicamente se puede acceder desde de forma local con un usuario privilegiado.

```bash
$ sudo ldapsearch -Q -LLL -Y EXTERNAL -H ldapi:/// -b cn=config dn
$ sudo ldapsearch -Q -LLL -Y EXTERNAL -H ldapi:/// -b cn=config
$ sudo ldapsearch -Q -LLL -Y EXTERNAL -H ldapi:/// -b olcDatabase={1}mdb,cn=config olcsuffix

```

Las consultas anteriores al _config tree_ producen la siguiente salida reflejando lo más relevante, `olcDatabase={0}config,cn=config` es el disntinguished name, _dn_ o identificador único del config tree, mientras que `olcDatabase={1}mdb,cn=config` es el de nuestro _DIT_ creado.
```bash
...
dn: olcDatabase={0}config,cn=config
dn: olcDatabase={1}mdb,cn=config
...
```
**Remote RootDN access**
Para permitir el acceso al _config tree_ de forma remota, debemos asignar una contraseña al cn=admin,cn=config

```bash
#password: SAD
$ldapmodify -Q -Y EXTERNAL -H ldapi:/// <<EOF
dn: olcDatabase={0}config,cn=config
add: olcRootPW
olcRootPW: {SSHA}01WgRvp52nkg3K4q5ERLUGuWVQZhVgGA 
EOF
```

> **note** Note
> Para generar el hash de la contraseña utilizaremos la utilidad `slappasswd`

```bash
$ldapsearch -H ldap://ldap.incus -x -D cn=admin,cn=config -w SAD -b cn=config '(cn=config)'

$ldapsearch -H ldap://ldap.incus -x -D cn=admin,cn=config -w SAD -b cn=config '(olcDatabase={1}mdb)'

```
>  **warning** Warning
> Muchos tutoriales existentes en la red usan el método antiguo de configuración basado en la modificación del fichero /etc/slapd.conf
> 

### Data tree
Tras la instalación de _slap_ se configura y crea el árbol de datos basándose en el domino detectado en el servidor

```bash
$ldapwhoami -x
$dapwhoami -x -D cn=admin,dc=nodomain -w 1234
$ldapsearch -x -LLL -H ldap:/// -b dc=nodomain
$sudo ldapwhoami -Y EXTERNAL -H ldapi:/// -Q
```


## TLS

Cuando nos autentiquemos con un servidor LDAP es convieniente utilizar conexiones cifradas.

**Generar certificados**

Utilizaremos nuestra PKI _step_ para obtener los certificados

```bash
$mkdir /etc/ldap/ssl
$step ca  certificate ldap.local --san=_<ip>_  --san=ldap.incus --san=ldap --san=localhost --san=127.0.0.1 \
	/etc/ldap/ssl/ldap.crt /etc/ldap/ssl/ldap.key
$chown -R openldap:openldap /etc/ldap/ssl/
$cp ~/.step/certs/root_ca.crt /etc/ldap/ssl/root_ca.crt
```

Es necesario instalar el certificado raíz tanto en el servidor ldap como en el cliente, esto se puede hacer mediente la utilidad _step_
```bash
step certificate install ca_root.crt
```

O mediante el comando _uptade-ca-certificates_ del sistema operativo.

```bash
cp ca_root.crt /usr/local/share/ca-certificates/
update-ca-certificates
```

Una vez tenemos los certificados en la carpeta deseada, debemos configurar _slapd_ para que haga uso de ellos.
```bash
ldapmodify -x -D cn=admin,cn=config -w <passwd> -H http://ldap.incus <<EOF
	dn: cn=config
	changetype: modify
	add: olcTLSCACertificateFile
	olcTLSCACertificateFile: /etc/ldap/ssl/root_ca.crt
	-
	add: olcTLSCertificateKeyFile
	olcTLSCertificateKeyFile: /etc/ldap/ssl/ldap.key
	-
	add: olcTLSCertificateFile
	olcTLSCertificateFile: /etc/ldap/ssl/ldap.crt
	EOF
```

Reiniciamos el servicio y comprobamos la conexión tanto desde el cliente como desde el propio servidor con la opción _-ZZ_

```bash
$ldapwhoami -x -ZZ -H ldap://localhost
$ldapwhoami -x -ZZ -H ldap://ldap.incus
```

## Creamos la base de datos dc=ies,dc=grao
```bash
ldapadd -ZZ -D cn=admin,cn=config  -w SAD <<EOF
dn: olcDatabase=mdb,cn=config
objectClass: olcDatabaseConfig
objectClass: olcMdbConfig
olcDatabase: {2}mdb
olcSuffix: dc=ies,dc=grao
olcDbDirectory: "/var/lib/ldap/"
olcRootDN: cn=admin,dc=ies,dc=grao
olcRootPW: {SSHA}MFzAx+rGAvKqrVTtPJIXqXmNJdCH45I4
olcLastMod: TRUE
olcDbCheckpoint: 512 30
olcDbIndex: objectClass eq
olcDbIndex: cn,uid eq
olcDbIndex: uidNumber,gidNumber eq
olcDbIndex: member,memberUid eq
olcDbMaxSize: 1073741824

olcAccess: to attrs=userPassword by dn="cn=admin,dc=ies,dc=grao" write by anonymous auth by self write by * none
olcAccess: to * by dn.exact="gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth" manage by dn="cn=admin,dc=ies,dc=grao" manage by users read by * none
olcAccess: to dn.base="" by * read
EOF
```

```bash
ldapdelete -ZZ -D cn=admin,cn=config  -w SAD "olcDatabase={2}mdb,cn=config"
```


### Advanced

Queremos mantener una relación entre el usuario y el grupo al que pertenece, esto se puede conseguir de forma automática activando el _overlay_ member of. Un overlay es un módulo que extiende la funcionalidad del _core_ sin necesidad de modificarlo. Se instala entre el frontend y el backend y maneja funciones específicas como la política de contraseñas, integridad refencial en grupos, monitoreo.
El atributo _member_ neceario para llevar a cabo la referencia inversa de grupos, es decir el usuario X pertenece al grupo Y pertenece al _objectClass_ groupOfNames y mientras que atributo _memberUID_ es parte de _posixGroup_ usado por servicios de autenticación al sistema como [sssd](https://stackoverflow.com/questions/60275276/openldap-configuration-using-posixgroup-and-groupofnames), ambos son _structurales_ por lo que no pueden coexistir juntos, para solventar el problema, es necesario usar el esquema [rfc2307bis](https://github.com/jtyr/rfc2307bis) . 

![groupOfNames](https://i0.wp.com/unofficialaciguide.com/wp-content/uploads/2019/07/ldap-schema-1.png?w=540&ssl=1)
**links**
* https://github.com/palw3ey/rfc2307bis
* https://github.com/jtyr/rfc2307bis
* https://serverfault.com/questions/631652/openldap-how-to-remove-the-nis-schema-from-the-current-configuration/631938#631938
* [activate memberof overlay](https://devops-db.com/openldap-activation-of-the-memberof-module/)
* [OpenLDAP memberOf overlay](https://tylersguides.com/guides/openldap-memberof-overlay/)
* [Resolving groups with memberOf only](https://github.com/SSSD/sssd/issues/7574)

**Install rfc2307bis**

```bash
sudo wget https://github.com/palw3ey/rfc2307bis/releases/download/latest/rfc2307bis.ldif -O /etc/ldap/schema/rfc2307bis.ldif

# ldapdelete -Y external -H ldapi:/// cn={2}nis,cn=schema,cn=config
# ldapadd -Y external -H ldapi:/// -f /etc/ldap/schema/rfc2307bis.ldif
```


**[Activate memberof module](https://devops-db.com/openldap-activation-of-the-memberof-module/)**
```bash
ldapadd  -Y EXTERNAL -H ldapi:/// <<EOF
dn: cn=module{0},cn=config
changetype: modify
add: olcModuleLoad
olcModuleLoad: memberof.la
EOF
```

Verify
```bash
ldapsearch -LLL -Y EXTERNAL -H ldapi:/// -b cn=config  | grep -i module
```


**Añadimos memberof overlay to database**

```bash
ldapadd  -Y EXTERNAL -H ldapi:/// <<EOF
dn: olcOverlay=memberof,olcDatabase={1}mdb,cn=config
objectClass: olcMemberOf
objectClass: olcOverlayConfig
objectClass: olcConfig
objectClass: top
olcOverlay: memberof 
olcMemberOfRefInt: TRUE
olcMemberOfDangling: ignore
olcMemberOfGroupOC: groupOfNames
olcMemberOfMemberAD: member
olcMemberOfMemberOfAD: memberOf
EOF
```

Keep integrity with memberOf
```bash
ldapadd  -Y EXTERNAL -H ldapi:/// <<EOF
dn: cn=module{0},cn=config
changetype: modify
add: olcModuleLoad
olcModuleLoad: refint.la
EOF
```

**Update database**

```bash
##Teacher group
dn: cn=teacher,ou=groups,dc=ies,dc=grao
cn: teacher
objectClass: posixGroup
objectClass: groupOfNames
objectClass: top
gidNumber: 10101
member: uid=c.sanchezgarcia2,ou=People,dc=ies,dc=grao
member: uid=teacher,ou=People,dc=ies,dc=grao

# TEACHER USER
dn: uid=profesor,ou=People,dc=ies,dc=grao
uid: profesor
objectClass: inetOrgPerson
objectClass: posixAccount
cn: Profesor genérico
sn: profesor
givenName: profesor
mail: profesor@ies.grao
userPassword: {SSHA}MFzAx+rGAvKqrVTtPJIXqXmNJdCH45I4
uidNumber: 10002
gidNumber: 10101
loginShell: /bin/bash
homeDirectory: /home/profesor
```

Comprobamos que se ha generado el atributo _memberOf_ en el usuario

```bash
ldapsearch -ZZ -D cn=admin,dc=ies,dc=grao -w 1 -b uid=profesor,ou=People,dc=ies,dc=grao +
...
```

> **note** Note
> Notar la opción ‘+‘ en la búsqueda para obtener el atributo memberOf (atributo operacional)


## Query examples
```bash
ldapsearch -x -D cn=admin,dc=ies,dc=grao -w 1 -LLL -H ldaps://ldap.ies.grao -b 'dc=ies,dc=grao' 'uid=profesor'
```




$step certificate install /etc/ldap/ssl/root_ca.crt
L https://download.opensuse.org/repositories/home:Masgalor:LLDAP/xUbuntu_24.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_Masgalor_LLDAP.gpg > /dev/null
sudo apt update
sudo apt install lldap

-----
```bash
$incus launch images:ubuntu/noble authelia
$incus exec authelia -- apt-get install -y  bash-completion wget aptitude curl unzip gnupg
$incus exec authelia curl -fsSL https://www.authelia.com/keys/authelia-security.gpg -o /usr/share/keyrings/authelia-security.gpg
$incus exec authelia -- bash -c 'echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/authelia-security.gpg] https://apt.authelia.com stable main" | \
  sudo tee /etc/apt/sources.list.d/authelia.list > /dev/null'
$incus exec authelia -- apt update && apt install authelia
```

## Configuración
La configuración de lldap está en el fichero _/etc/lldap/lldap_config.toml_


## Administración
LLdap dispone de una WebUI en el puerto 17170 para la creación sencilla de usuarios y grupos. El servidor _ldap_ está asociado al puerto 3890
> **note** Note
> El usuario por defecto para la WebUI es admin/password

### lldap-cli
La aplicación de cliente lldap-cli permite administrar el servidor desde la consola.

**Instalación**
```bash
sudo apt-get install jq bsdmainutils
wget https://raw.githubusercontent.com/Zepmann/lldap-cli/refs/heads/main/lldap-cli
```

**Ejemplos de uso [full commands](https://github.com/Zepmann/lldap-cli)**
```bash
lldap-cli -D admin -w password login
LLDAP_CONFIG=/etc/lldap/lldap_config.toml;export LLDAP_CONFIG
lldap-cli user list
lldap-cli user info admin
lldap-cli user group add <UID> <GROUPNAME>
lldap-cli group list
lldap-cli group info
lldap-cli group add <GROUPNAME>

lldap-cli schema attribute user list
lldap-cli user add <UID> <EMAIL ADDRESS> [-p <PASSWORD>|-P] \
      [-d <DISPLAYNAME>] [-f <FIRSTNAME>] [-l <LASTNAME>] [-a <AVATARJPEGFILE>]
      
lldap-cli logout
```


## Links
* [Install and configure LDAP](https://ubuntu.com/server/docs/how-to/openldap/install-openldap/)
* [LDAP and Transport Layer Security (TLS)](https://ubuntu.com/server/docs/how-to/openldap/ldap-and-tls/)


>[!Caution]
>Si se detecta la utilización de la IA para resolver las **actividades** propuestas, se contará la práctica como nula.
>Se tendrá en cuenta el formato utilizado así como la estructura del documento, siendo este un marcador del interés y dedicación por la realización de la actividad.



>[!Caution] Actividades 2
> * **[lab03_act07]** Indica y explica la secuencia de comandos utilizados para configurar el servidor web apache para que use el protocolo _https_
> * **[lab03_act08]** Muestra la parte relevante del fichero de configuración del sitio web que configura el certificado.

**Respuestas actividades**

* **[lab03_act07]**
* **[lab03_act08]**


## Comprobación
* Deberás instalar el certificado raiz en tu/s navegador/es para evitar la advertencia
* Instala el certificado raiz en el sistema para hacer uso del comando curl y visualizar tu página web

>[!Caution] Actividades 3
> * **[lab03_act09]** Adjunta una captura de tu navegador una vez accedido a tu servidor web mediante _https_ mostrado el certificado
> ¿Quíen emite/firma el certificado?
> ¿Para quíen es el certificado?, idica el nombre/s ip/s para los cuales el certificado es válido.
> * **[lab03_act10]** ¿Cómo compruebas que tu servidor dns esta operativo y bien configurado? Indica y **explíca** los comandos utilizados.

**Respuestas actividades**

* **[lab03_act09]**
* **[lab03_act10]**


## Anexo I. Justfile

* [Lab03.just](https://mega.nz/file/aWQWDbIK#Np8hbCTkQXvdpt4Y5kkgUPLeX5zDQh5DhCgKUsz3uk0)
















Solicitar el certificado para TLS
```bash
step ca  certificate ldap.local --san=10.149.165.198 \
	--san 192.168.10.221 --san=ldap \
	--san=localhost --san=127.0.0.1 \
	/etc/ldap/ldap.crt /etc/ldap/ldpa.key 
```





