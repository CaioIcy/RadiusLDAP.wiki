# Tutorial Radius + LDAP

Usaremos o pfSense para a implementação Radius/LDAP. O pfSense é um sistema operacional de roteadores/_firewalls_ baseado no FreeBSD.

### Necessário:
* ISO do pfSense
* VMware Player
* Ubuntu

## Instalação do pfSense

### Configurando a VM

Escolha FreeBSD como a opção de sistema operacional:  
![](http://i.imgur.com/QOps7Gr.jpg)  

Aumente um pouco o tamanho padrão de disco, recomendamos 30GB:  
![](http://i.imgur.com/dZ1fXAL.jpg)  

Agora precisamos configurar nossa interface de rede com a máquina virtual. Escolha a opção "Customize Hardware":  
![](http://i.imgur.com/E8GI1oI.jpg)  

Selecione a opção "Bridged" para o adaptador de rede presente:  
![](http://i.imgur.com/RY3zLm3.jpg)  

Agora crie um novo adaptador de rede e também selecione a opção "Bridged:  
![](http://i.imgur.com/9kDjXwW.jpg)  
![](http://i.imgur.com/UwdIxHv.jpg)  

### Instalando a ISO do pfSense

Inicie a máquina virtual, e na tela de boot escolhe a opção default (aguarde alguns segundos):    
![](http://i.imgur.com/pnUaKE9.jpg)  

Tecle 'i' para invocar o instalador:    
![](http://i.imgur.com/nr0o6QA.jpg)  

Escolha a opção "Accept these settings":    
![](http://i.imgur.com/q8Mgic1.jpg)  

Escolha a opção "Quick/Easy install", dê OK:   
![](http://i.imgur.com/tqPZdHB.jpg)  

Dê reboot após a instalação:     
![](http://i.imgur.com/gWlq0dV.jpg)  

Segue as perguntas e respostas de configuração que aparecerão:
```
set up VLANs? y  
parent interface name for the new VLAN: ENTER (nada)  
WAN? em0  
LAN? le0  
proceed? y  
```
![](http://i.imgur.com/FSPYbzv.jpg)  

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

Após concluida a instalação, em `Services > FreeRADIUS` estará disponível a página de configuração:  
![](http://i.imgur.com/jupYedh.jpg)  

## Criando um usuário no FreeRadius

Na aba _Users_ clique no botão à direita para adicionar um novo usuário:  
![](http://i.imgur.com/jktinT1.jpg)  

As informações necessárias são o _Username_ e o _Password_, o resto da configuração está bem explicada na própria página e fica a critério do criador:  
![](http://i.imgur.com/QUgHCfM.jpg)  

## Adicionando um roteador no FreeRadius

Na aba _NAS/Clients_ clique no botão à direita para adicionar um novo cliente:  
![](http://i.imgur.com/3LsqPUk.jpg)  

Insira o IP do roteador, o nome que foi configurado para ele, e uma senha. As outras informações podem ser ignoradas no momento:  
![](http://i.imgur.com/uio0Uz0.jpg)  

## Criando uma interface

Na aba _Interfaces_ clique no botão à direita para adicionar uma nova interface:  
![](http://i.imgur.com/sWaniuV.jpg)  

Insira o endereço do pfSense, e a porta. Para cada tipo de interface escutando o mesmo IP é necessário portas diferentes:  
![](http://i.imgur.com/BrMlahU.jpg)  

## Verificando a configuração

Na aba _View config_ é possível ver os arquivos de configuração do jeito que estão. No arquivo `clients.conf` fica salvo as configurações que fizemos anteriormente, por exemplo:  
![](http://i.imgur.com/ABeAwrH.jpg)  


---
vum_RNw8U8w   