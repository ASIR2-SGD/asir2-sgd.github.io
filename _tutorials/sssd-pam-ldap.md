---
layout: default
title: sssd-pam-ldap
---
# Autenticación en linux con ldap

## Definiciónes
* **Identity Provider (IdP)** 
Actúa como un sistema centralizado que almacena, gestiona y autentica las identidades digitales de los usuarios

* **LDAP. Lightweight Directory Access Protocol**
Protocolo estandar abierto usado para el acceso y manejo de un directory de información a traves de una red IP. su uso principal es para la centralización de autenticación de usuarios, autorización y almacenamiento de información sobre usuarios,dispositivos organizados de forma jerárquica (árbol)

* **PAM. Plugable Authentication Module**
Es un componente de software en sistemas Linux y Unix que gestiona cómo las aplicaciones verifican la identidad de los usuarios sin tener que programar la seguridad desde cero.

* **SSSD. System Security Services Daemon**
Es un servicio en sistemas Linux que actúa como un intermediario para gestionar el acceso y la autenticación de usuarios con servidores centrales.

* **NSS. Name Service Switch**
Define de dónde y en qué orden obtiene Linux información como usuarios, grupos, nombres de host o servicios


## Componentes

### NSS 
NSS define donde y en que orden debe el sistema buscar información de los usuarios, grupos o nombres de domino(hosts)

La configuración del servicio está en el fichero `/etc/nsswitch.conf`

Podemos utilizar el comando `getent` para obtener información de los usuarios/grupos/hosts y comprobar si el servicio está configurado correctamente.

```bash
getent passwd <user>
getent group <group>
getent hosts <host>
```

### PAM
PAM actúa como un intermediario entre las aplicaciones y los métodos de autenticación (contraseñas locales, huella digital, tarjetas inteligentes, LDAP, autenticación en dos pasos, etc.).
En lugar de que cada programa (como login, ssh, o sudo) tenga su propio sistema de contraseñas, todos le delegan esa tarea a PAM.

La configuración del mismo se encuentra en `/etc/pam.d`

Ejemplos, el fichero `/etc/pam.d/login` además otras de muchas mas opciones tiene la siguiente:
```bash
auth    [success=2 default=ignore]      pam_unix.so nullok
auth    [success=1 default=ignore]      pam_ldap.so
auth    requisite                       pam_deny.so
auth    required                        pam_permit.so
```
Con estas lineas, estamos cofigurando el programa `login` para que lleve a cabo una autenticación con los usuarios locales, en caso de fallar, la llevará a cabo con los usuarios de ldap.


### SSSD
 Es un servicio del sistema que permite acceder a directorios remotos y mecanismos de autenticación. Puede conectar un sistema local, o a un provider, por ejemplo un directorio LDAP. 
 La configuración del mismo se lleva a cabo mediante el fichero `/etc/sssd/sssd.conf`


## Práctica

El objetivo de la práctica es que un cliente linux sea capaz de autenticarse con un usuario existente en ldap.
Para ello deberemos haber activado TLS/LDAPS en nuestro servidor ldap

Podemos comprobarlo desde el cliente linux instalando `ldap-utils` y ejecutando el siguiente comando

```bash
ldapwhoami -ZZ -H ldap://10.148.0.30 -x
```

Para integrar la autenticación en ldap instalaremos el paquete sssd y modificaremos el fichero de configuración `/etc/sssd/sssd.conf`

Podemos comprobar el correcto funcionamiento del sistema de autenticación con ldap mediante el comando
```bash
getent passwd alumno_asir2
getent passwd alumno
getent passwd profesor
```

## Anexo I. Links

* [How to set up SSSD with LDAP](https://ubuntu.com/server/docs/how-to/sssd/with-ldap/)



## Anexo II. sssd.conf
[sssd]
config_file_version = 2
domains = ies.grao

[domain/ies.grao]
enumerate = true
id_provider = ldap
auth_provider = ldap
ldap_uri = ldap://ldap.ies.grao
cache_credentials = True
ldap_search_base = dc=ies,dc=grao
ldap_default_bind_dn = cn=admin,dc=ies,dc=grao
ldap_default_authtok_type = password
ldap_default_authtok = 1
ldap_schema = rfc2307
ldap_group_member = memberUid

