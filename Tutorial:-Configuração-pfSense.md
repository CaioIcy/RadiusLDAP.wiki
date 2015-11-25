## Configuração inicial pfSense

Agora com tudo pronto para usar o pfSense, escolha a opção dois para configurar as interfaces IP:  
![](http://i.imgur.com/hWNb3KP.jpg)  


Será preciso inserir o LAN IPv4 de acordo com sua rede. Neste tutorial, usaremos 192.168.**70**.**87**.  
O **70** precisa estar de acordo com sua rede, o **87** deve ser um número entre 1 e 254.  
```
new LAN IPv4: 192.168.70.87  
new LAN IPv4 subnet bit count: 24  
WAN/LAN: ENTER (nada)  
new LAN IPv6: ENTER (nada)  
enable DHCP server on LAN? n  
revert to HTTP? n
```
![](http://i.imgur.com/I3v5qFW.jpg)  

## Máquina real na mesma rede

É necessário configurar a rede da sua máquina para acessar a interface web do pfSense:  
![](http://i.imgur.com/tcgVKL9.jpg)  

O **54** no final do endereço fica a sua escolha.  
Reinicie sua rede e estará pronto!  

## Acessando a interface  

Para poder acessar a interface web é necessário tirar o proxy do navegador, caso esteja configurado.  

Acesse 192.168.70.87 e use o login padrão do pfsense:  
```
Username: admin  
Password: pfsense  
```
![](http://i.imgur.com/uXQeFeS.jpg)  

## Configurando pfSense

Use como Primary DNS Server o IP da sua WAN, assim como exibido no pfSense (192.168.**58**.x):  
![](http://i.imgur.com/rC3yAQR.jpg)  
![](http://i.imgur.com/P4RQ4z0.jpg)  

Na configuração da WAN, selecione o tipo como DHCP e deixe o resto como estiver:  
![](http://i.imgur.com/J78rpHB.jpg)  

Na configuração LAN, deixe como estiver:  
![](http://i.imgur.com/ElyjsNw.jpg)  

Por segurança, mude a senha do usuário admin:  
![](http://i.imgur.com/XMVL4Lp.jpg)  

Dê reload para aplicar as mudanças, pode demorar um pouco.  
Ao terminar, siga para o pfSense webConfigurator:  
![](http://imgur.com/4WAsZM2)  
 
Vá para a página de configuração da WAN:  
![](http://i.imgur.com/6uT6oiX.jpg)  

Salve a página do jeito que ela estiver, e clique em "Apply Changes":  
![](http://i.imgur.com/gjesqVb.jpg)  

## Instalação do FreeRadius  

Agora, em `System > Packages`:  
![](http://imgur.com/vSJFIQm)  

Na aba "Available Packages" encontre o freeradius2 e o instale, clicando no botão da direita:  
![](http://i.imgur.com/L7ZBttD.jpg)  

É só aguardar a instalação ser concluída!