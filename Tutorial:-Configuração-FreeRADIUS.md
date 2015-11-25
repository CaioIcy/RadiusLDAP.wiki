## Configuração FreeRADIUS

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

## Verificando o status do serviço RADIUS

Em `Status > Services`:  
![](http://i.imgur.com/sWIZACc.jpg)  

Aqui é possível ver o status de cada serviço rodando no pfSense, incluindo o nosso serviço do FreeRADIUS `radiusd`:  
![](http://i.imgur.com/x4nhcXi.jpg)  

---
vum_RNw8U8w   