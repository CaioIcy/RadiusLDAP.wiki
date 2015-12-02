# Populando a base

Vamos popular a nossa base com alguns dados, criando dois grupos e dois usuários.  
Abaixo dados para criar um grupo. Crie um arquivo chamado `group.ldif`, com os seguintes dados:

```ruby
dn: ou=tech,dc=example,dc=com
ou: Group
objectClass: organizationalUnit
```

Após criar o arquivo, devemos executar o comando ldapadd para adicionar esses dados a base do OpenLDAP.  

```ruby
$ ldapadd -x -W -D "cn=admin,dc=example,dc=com" -f ~/group.ldif
```

Crie um arquivo chamado `user.ldif` para criar dois usuários que contenha os dados abaixo:  

```ruby
dn: uid=jon,ou=tech,dc=example,dc=com
objectClass: top
objectClass: account
objectClass: posixAccount
objectClass: shadowAccount
cn: Jon Holmes
uid: jon
uidNumber: 10000
gidNumber: 10000
homeDirectory: /home/jon
loginShell: /bin/bash
gecos: jon,director,Wall streat,435-555-555,801-555-555
userPassword: pass
shadowLastChange: 0
shadowMax: 0
shadowWarning: 0

dn: uid=arya,ou=tech,dc=example,dc=com
objectClass: top
objectClass: account
objectClass: posixAccount
objectClass: shadowAccount
cn: Arya Watson
uid: arya
uidNumber: 20000
gidNumber: 20000
homeDirectory: /home/arya
loginShell: /bin/bash
gecos: arya,director,Wall streat,435-555-555,801-555-555
userPassword: pass
shadowLastChange: 0
shadowMax: 0
shadowWarning: 0
```

Adicionando os dois usuários na base, com o comando `ldapadd`:  
```ruby
$ ldapadd -x -W -D "cn=admin,dc=example,dc=com" -f ~/user.ldif
```

Execute o seguinte comando para verificar se o grupo e os usuários foram cadastrados com sucesso:  
```ruby
$ ldapsearch -x -b dc=example,dc=com
```

---