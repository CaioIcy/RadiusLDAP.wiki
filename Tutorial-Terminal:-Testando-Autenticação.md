# Teste

A maneira mais fácil de testar é abrir uma segunda janela de terminal para o cliente e use o comando radtest. Você será capaz de assistir a saída de depuração em sua outra janela.  

Terminal 1:  
```ruby
$ freeradius -X
// Obs: se houver algum erro, tente:
$ service freeradius stop
```

Terminal 2:  
```ruby
$ radtest arya pass localhost 1812 testing123
```

O resultado deverá ser parecido com o seguinte:  
```ruby
Sending Access-Request of id 66 to 127.0.0.1 port 1812
    User-Name = "arya"
    User-Password = "pass"
    NAS-IP-Address = 127.0.1.1
    NAS-Port = 1812
    Message-Authenticator = 0x00000000000000000000000000000000
rad_recv: Access-Accept packet from host 127.0.0.1 port 1812, id=66, length=20
```