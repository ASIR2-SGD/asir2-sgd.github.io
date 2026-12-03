---
layout: default
title: lldap
---
# LLDAP

# TODO
```bash
incus file pull --project LAB-UTIL ca/etc/step/certs/root_ca.crt - | incus file push --project LAB-UTIL - sssd-cli/usr/local/share/ca-certificates/root_ca.crt
```

```
openssl s_client -connect :6360
```

LDAPTLS_REQCERT=never ldapsearch -H ldaps://10.82.0.35:6360 -D cn=admin,ou=people,dc=ies,dc=grao -w password -b dc=ies,dc=grao -s base  -LLL
ldapsearch -d1 -H ldaps://10.82.0.35:6360 -D cn=admin,ou=people,dc=ies,dc=grao -w password -b dc=ies,dc=grao -s base  -LLL


## Anexo I. Links

* [lldap - Light LDAP implementation for authentication](https://github.com/lldap/lldap/tree/main)

* [Getting Started with UNIX PAM using SSSD](https://github.com/lldap/lldap/blob/main/example_configs/pam/README.md)






