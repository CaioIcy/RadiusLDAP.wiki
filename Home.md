# Tutorial Radius + LDAP

intro  

### Necessário:
* ISO do pfSense
* VMware Player
* Ubuntu

## Instalação do pfSense

S.O. = other (freebds)  
http://i.imgur.com/QOps7Gr.jpg  

disk size = 30gb  
http://i.imgur.com/dZ1fXAL.jpg  

2 network connection = bridged + bridged  
http://i.imgur.com/E8GI1oI.jpg  
http://i.imgur.com/RY3zLm3.jpg  
http://i.imgur.com/9kDjXwW.jpg  
http://i.imgur.com/UwdIxHv.jpg  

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