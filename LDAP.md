              
# LDAP

## Introdução

No início da década de 80, houve a necessidade de desenvolver um protocolo que organizasse entradas num serviço de nomes de forma hierárquica, capaz de suportar grandes quantidades de informação e com uma enorme capacidade de procura de informação. Esse serviço foi apresentado em 1988, denominando-se X.500, juntamente com um conjunto de recomendações e das normas ISO 9594.

O X.500 especificava que a comunicação entre o cliente e o servidor do Diretório usava o Directory Access Protocol (DAP) que era executado sobre a pilha de protocolos do modelo Open Source Initiative (OSI). O fato de o X.500 ser muito complexo, levou os pesquisadores da Universidade de Michigan a criar um servidor Lightweight Directory Access Protocol (LDAP), o slapd, que atuava diretamente sobre o TCP/IP, evitando o overhead das camadas superiores da pilha de protocolos OSI.
Atualmente varias empresas oferecem produtos LDAP, incluindo a Microsoft, Netscape e Novell. A OpenLDAP Foundation mantém e disponibiliza uma implementação Open Source do Serviço de Diretório LDAP, que inclui os seguintes módulos: slapd, slurpd, bibliotecas que implementam o protocolo LDAP, utilitários, ferramentas e exemplos de clientes LDAP.
No LDAP a maioria dos elementos de dados são representados como cadeias de caracteres

## Características do LDAP

### Diretório  

A palavra Diretório que normalmente é usada para as pastas de um disco rígido, neste contexto, tem um significado diferente. Um Diretório é uma base de dados especializada definida de forma hierárquica, otimizado para leitura suportando sofisticados métodos de pesquisa, com o objetivo de proporcionar uma resposta rápida a um enorme volume de consultas e onde são armazenadas informações estáticas de objetos. Não existe restrições quanto aos objetos que podem ser guardados num Diretório.
Esses objetos podem ser pessoas, organizações, endereços de email, impressoras, etc.

### Schema  

Os schemas em LDAP permitem manter a consistência dos dados do Diretório. Uma importante característica é serem extensíveis e assim podemos adicionar mais atributos ou classes dependente das necessidades. Os schemas definem:

1. Quais as object classes que podem ser inseridas num Diretório;
2. Quais os atributos de uma determinada object class;
3. Os valores possíveis para os atributos;

Se um objeto (entrada), não obedecer às regras do schema, este não pode ser inserido no diretório. Portanto cada entrada estará condicionada a uma hierarquia de armazenamento dos dados na base LDAP. Isto é especificado através do Distinguished Name (DN).

### Distinguished Names

O Distinguished Name (DN) é usado para identificar uma entrada de forma não ambígua num Serviço de Diretório. Os DN ́s são compostos por uma sequência de Relative Distinguished Name (RDN) ́s separados por vírgulas. Por exemplo:
```
dn: uid=1050,ou=people,dc=mundotibrasil,dc=com,dc=br
```

### Atributos  

Os atributos são identificados por um nome ou acrônimo, possuem um tipo e um ou mais valores. O tipo de atributo está associado a uma sintaxe. A sintaxe define que tipo de valor pode ser armazenado no atributo. Um conjunto de atributos pode ser observado na tabela a seguir:

Abreviatura |  Nome do atributo                 
------------|-------------------
dn          | distinguishedName
cn          | commonName
sn          | surName
gn          | givenName
o           | organizationName
ou          | organizationalUnitName
st          | stateOrProvinceName
l           | localityName
c           | country
dc          | domainComponent
ui          | userID 

### Serviços  

* __Slapd - Stand-alone LDAP Daemon__  

O slapd é um serviço LDAP autônomo (desenhado para executar como um servidor único), responsável por escutar ligações nas portas definidas, que podem ser uma ou mais (tipicamente é usada a porta 389).

* __Slurpd - Stand-alone LDAP Update Replication Daemon__  

O slurpd é também um serviço LDAP autônomo de atualização e replicação de dados entre as Bases de Dados dos vários servidores. Permite propagar as alterações de uma Base de Dados slapd para outra. Se o slapd estiver configurado para produzir um log de replicação com alterações, então o slurpd lê a partir desse log e envia as alterações para as outras instâncias slapd, via protocolo LDAP. Obs.: Versões mais novas no LDAP não utilizam mais o slurpd para replicação, para o seu lugar há o syncrepl.

Algumas características que se deve considerar no sldap são:
Autenticação     e Segurança: O slapd fornece protecção de privacidade, integridade e autenticação     através do uso do Transport Layer Security (TLS) ou de Secure Sockets Layer (SSL). A implementação TLS do slapd utiliza software OpenSSL;

SSL: É um sistema de codificação para proporcionar a máxima confidencialidade dos dados pela Internet. Os dados são encriptados no ponto de envio e decifrados no ponto de destino.

TLS: É semelhante ao SSL, porém possui algumas normas diferentes e um algoritmo de criptografia mais forte.
    
**Configuração**:     O slapd é altamente configurável através de um único arquivo de     configuração (slapd.conf), a partir do qual é possível efetuar as alterações pretendidas.     Novas     versões do LDAP agora utilizam a própria base de dados para armazenagem de suas configurações (cn=config) mas ainda é possível a utilização do arquivo de configuração mediante um     parâmetro fornecido ao Daemon do LDAP.

### Diferencial

A grande diferença entre o LDAP e as Bases de Dados Relacionais, é que no LDAP a informação está guardada segundo uma estrutura em árvore, raramente se efetuam atualizações, está otimizado para responder a um grande número de pesquisas e têm um alto nível de segurança.

Para obter este alto nível de segurança o LDAP irá controlar todos os três aspectos da Authentication, Authorization, Accounting (AAA) através de Listas de Controle de Acesso, isto é, ACLs. As ACLs podem ser usadas para autorizar o acesso baseado em muitos fatores diferentes. Elas podem ser usadas para forçar tipos específicos de autenticação. Uma vez que o cliente esteja autenticado como válido, as ACLs são usadas para autorizar o cliente. O cliente quando chama a operação “bind” fornece a sua identificação (distinguished name), credenciais de autenticação, password, chaves privadas, etc. Uma lista de controle de acesso é usada para determinar que entradas do Diretório o cliente pode ver e que alterações ele tem permissão para fazer. Há a possibilidade de um cliente não se identificar, ou seja, ter acesso ao Diretório como anônimo. Nesse caso as regras de controle de acesso também determinarão o que o cliente poderá ou não fazer.

## OpenLDAP

OpenLDAP é uma suíte de aplicativos LDAP open-source, que inclui todas as ferramentas necessárias para fornecer um serviço de diretório LDAP em um ambiente de rede (clientes, servidores, utilitários e ferramentas de desenvolvimento), disponível para várias plataformas (Linux, Solaris, MacOS). É uma solução considerada madura hoje em dia e possui amplo suporte, sendo largamente utilizada como alternativa às implementações comerciais existentes (Microsoft Active Directory, Novell eDirectory, Sun Java System Directory Server, etc.).

Ele implementa a versão 3 do LDAP, a versão mais recente do protocolo e que é o padrão atualmente, e suporta LDAP em IPv4, IPv6 e Unix IPC. O projeto OpenLDAP é uma continuação do servidor LDAP da Universidade de Michigan.
O OpenLDAP possui suporte a threads para aumentar a performance de seu servidor, reduzindo o overhead requerido para atender as múltiplas requisições que chegam dos clientes.

O slapd pode ser configurado para servir a múltiplos bancos de dados ao mesmo tempo, ou seja, um único servidor slapd pode responder a requisições de várias porções diferentes da árvore LDAP, usando o mesmo ou vários backends de base de dados.
O OpenLDAP vem com várias opções de backends de armazenamento. Eles incluem BDB, um backend transacional de alta performance; HDB, um backend transacional hierárquico de alta performance; LDBM, um backend leve baseado no DBM; SHELL, uma interface de backend para scripts shell arbitrários; e PASSWD, uma interface simples de backend para o arquivo /etc/passwd. Os backends BDB e HDB utilizam o BD Sleepycat Berkeley. O LDBM utiliza o Berkeley ou o GDBM.
