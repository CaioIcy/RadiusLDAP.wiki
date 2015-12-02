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