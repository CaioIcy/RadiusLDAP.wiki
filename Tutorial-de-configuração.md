# Tutorial Radius + LDAP

intro  

### Necessário:
* ISO do pfSense
* VMware Player
* Ubuntu

## Instalação do pfSense

### Configurando a VM

S.O. = other (freebds)  
http://i.imgur.com/QOps7Gr.jpg  

disk size = 30gb  
http://i.imgur.com/dZ1fXAL.jpg  

2 network connection = bridged + bridged  
http://i.imgur.com/E8GI1oI.jpg  
http://i.imgur.com/RY3zLm3.jpg  
http://i.imgur.com/9kDjXwW.jpg  
http://i.imgur.com/UwdIxHv.jpg  

### Instalando a ISO do pfSense
default boot pfsense  
http://i.imgur.com/pnUaKE9.jpg

tecla i para invocar o instalador  
http://i.imgur.com/nr0o6QA.jpg

accept these settings  
http://i.imgur.com/q8Mgic1.jpg  

quick/easy install  
http://i.imgur.com/tqPZdHB.jpg  

ok  

reboot após instalar   
http://i.imgur.com/gWlq0dV.jpg  

set up VLANs? y  
parent interface name for the new VLAN: ENTER (nada)  
WAN? em0  
LAN? le0  
proceed? y  
http://i.imgur.com/FSPYbzv.jpg  

## Set interface(s) IP address  
http://i.imgur.com/hWNb3KP.jpg  
 
new LAN IPv4: 192.168.<de acordo com sua rede>.<1 até 254>  
new LAN IPv4 subnet bit count: 24  
WAN/LAN: ENTER (nada)  
new LAN IPv6: ENTER (nada)  
enable DHCP server on LAN? n  
revert to HTTP? n  
http://i.imgur.com/I3v5qFW.jpg  

## Máquina real na mesma rede

configurar maquina  
http://i.imgur.com/tcgVKL9.jpg

reinicia a rede pra poder acessar  

## Acessando a interface  

pra poder acessar a interface é necessário tirar o proxy do navegador, caso esteja configurado  

use o login default do pfsense  
Username: admin  
Password: pfsense  
http://i.imgur.com/uXQeFeS.jpg

## Configurando pfSense

use como Primary DNS Server o ip da sua WAN, assim como exibido no pfSense (http://i.imgur.com/rC3yAQR.jpg)  
http://i.imgur.com/P4RQ4z0.jpg  

na configuração da WAN, selecione o tipo como DHCP e deixe o resto como estiver  
http://i.imgur.com/J78rpHB.jpg

na configuração LAN, deixe como estiver  
http://i.imgur.com/ElyjsNw.jpg

por segurança, mude a senha do usuário admin  
http://i.imgur.com/XMVL4Lp.jpg

dê reload para aplicar as mudanças, pode demorar um pouco  
ao terminar, siga para o pfSense webConfigurator  
http://imgur.com/4WAsZM2
 
vá para a página de configuração da WAN  
http://i.imgur.com/6uT6oiX.jpg

salve a página do jeito que ela estiver, e clique em Apply Changes  
http://i.imgur.com/gjesqVb.jpg

## Instalação do FreeRadius  

agora, em System > Packages  
http://imgur.com/vSJFIQm

na aba Available Packages encontre o freeradius2 e o instale, clicando no botão da direita  
http://i.imgur.com/L7ZBttD.jpg

13:32 vum_RNw8U8w   