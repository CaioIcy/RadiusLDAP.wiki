# Instalação

```ruby
$ apt-get install freeradius
$ apt-get install freeradius-ldap
```

# Configuração

Edite o arquivo `/etc/freeradius/clients.conf` e adicione os clientes ou as sub-redes, juntamente com a chave que será usado para se comunicar com esse servidor.  

```ruby
client 192.168.0.0/16 {
secret = testing123
shortname   = unb
nastype = other
}
```

No arquivo `/etc/freeradius/modules/ldap` adicione a configuração do servidor ldap.  

```ruby
ldap {
    server = "localhost"
    identity = "cn=admin,dc=example,dc=com"
    password = admin
    basedn = "dc=example,dc=com"
    set_auth_type = yes
}
```

No arquivo `etc/freeradius/eap.conf` na seção **eap**, defina:  

```ruby
default_eap_type = peap
```

Na seção **peap**, defina:  

```ruby
copy_requests_to_tunnel=yes
use_tunneled_reply=yes
```

No arquivo `/etc/freeradius/sites-available/default` na seção **authorize**, descomente:

```ruby
ldap
```

Na seção **authentication**, descomente:

```ruby
Auth-Type LDAP {
    ldap
}
```

No arquivo `/etc/freeradius/sites-available/inner-tunnel` na seção **authorize**. descomente:  

```ruby
ldap
```

Na seção **authentication**, descomente:  

```ruby
Auth-Type LDAP {
    ldap
}
```