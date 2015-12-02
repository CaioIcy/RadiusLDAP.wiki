# Instalação

```ruby
$ apt-get update
$ apt-get install slapd ldap-utils
```

Após a completar a instalação, deve ser verificado se a instalação esta íntegra com o comando a seguir. A saída do comando deve retornar algumas configurações do LDAP.  

```ruby
$ ldapsearch -Y EXTERNAL -H ldapi:// -b cn=config
```

# Configuração

Reconfigurar o slapd com os dados do domínio, com o comando:  

```ruby
$ dpkg-reconfigure slapd
```

Opções da configuração:  
> Deseja sair e não reconfigurar o openldap: **No**  
> Nome do dominio: **example.com**  
> Nome da organização: **unb**  
> Senha do dominio: **admin**  
> Confirme a senha do dominio: **admin**  
> Banco de dados que será usado para armazenar os dados: **HDB**  
> Deseja que a base existente seja removida?: **No**  
> Deseja mover os arquivos antigos para uma pasta backup?: **Yes**  
> Deseja habilitar o protocolo LDAPv2? : **No**  


Para testarmos se a configuração teve exito, vamos fazer uma pesquisa rápida. A saída deste comando te dará certeza se está funcionando ou não:  
```ruby
$ ldapsearch -x -b dc=example,dc=com
```
