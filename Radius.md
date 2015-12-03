# RADIUS


## Introdução

RADIUS (Remote Authentication Dial in User Service) é um protocolo de rede - sistema que define regras e convenções para cumunicação entre dispositivos de rede - que provê de forma centralizada autenticação, autorização e contabilização (accounting) no processo de gerenciar computadores que se conectarão e usarão um determinado serviço de redes. Comumente utilizado por ISPs (Internet Service Providers), provedores de internet para celular, e redes corporativas e educacionais, o protocolo RADIUS têm 3 funções principais:

* Autentica usuários ou dispositivos antes de permitir que tenham acesso à rede.
* Autoriza estes usuários ou dispositivos para serviços de rede específicas.
* Contabiliza a utilização destes serviços.

### Benefícios

* Uma solução aberta e escalável;
* Amplo suporte por uma grande base de fornecedores;
* Fácil modificação;
* Separação de segurança e comunicação de processos;
* Adaptável à maioria dos sitemas de segurança;
* Viável com qualquer dispositivo de comunicação que suporta o protocolo cliente RADIUS;

A arquitetura cliente-servidor RADIUS  provê uma solução aberta e escalável que é amplamente suportado por um grande comunidade. Pode ser facilmente modificado para se encaixar na variedade de situações. Clientes podem modificar o servidor de autenticação baseado em RADIUS para trabalhar com um número grande de sistemas de segurança no mercado. Servidores RADIUS  trabalham com qualquer dispositivos de comunicação que suporta o protocolo cliente RADIUS.

Além disso, a flexibilidade dos mecanismos de autenticação RADIUS permite uma organização manter qualquer investimento que eles devem ter feito em um tecnologia de segurança existente: clientes podem modificar o servidor RADIUS para executar juntamente com qualquer tipo de tecnologia de segurança. Os mecanismos de autenticação de flexibilidade inerente ao servidor RADIUS facilita sua integração com sistemas legados e sistemas existentes quando necessário.

Outra vantagem da arquitetura RADIUS é que qualquer componente de sistema de sgurança que suporta o protocolo RADIUS pode derivar autenticação e autorização do servidor central RADIUS. Alternativamente, o servidor central pode integrar com mecanismo de autenticação separado.

A utilizadade do procolo RADIUS se extende para além desses sistemas que utilizam dispositivos de acesso à rede e servidores terminais para acesso à rede. RADIUS tem sido amplamente aceito por ISPs (Internet Service Providers) para prover serviços VPN (Virtual Private Network). Nesse contexto, a tecnologia RADIUS permite uma organização usar uma infraestrutura ISP para comunicações seguras.

A natureza distributiva de RADIUS efetivamente separa os processos de segurança (realizada no servidor de autenticação) dos processos de comunicação (implementado pelo pool de modem pelo NAS (Network Access Server)), permitindo um único armazenamento de informação centralizada para informação de autorização e autenticação. Essa centralização pode significamente diminuir o fardo administrativo de prover controle de acesso apropriado para um número grade demost widely usuários remotos. Se garantia de alta disponibilidade não é prioridade, então redudância não é necessária; essa centralização pode assim ser maximizado, uma vez que tmost widelyodo hardware compativél com RADIUS em uma LAN possa derivar serviços de autenticação de um único servidor.


## FREERADIUS

FreeRADIUS é o mais popular e o mais amplamente implantado servidor RADIUS open source no mundo. Serve como base para múltiplas ofertas comerciais, e fornece necessidades de autenticação, autorização e contabilização (accounting) (AAA) para muitas empresas Fortune 500 e Tier 1 ISPs. É também amplamente utilizado por comunidades acadêmcias (por exemplo, eduroam, acesso ao serviço roaming à escala mundial desenvolvido pela pesquisa internacional e comunidade de aducação, utiliza FreeRADIUS software).

FreeRADIUS começou em Agosto de 1999 por Alan DeKok e Miquel van Smoorenburg Miquel escreveu anteriormente o Cistron RADIUS server software, que tem sido amplamente adotado quando o servidor Livingston já não estava em serviço. FreeRADIUS foi desenvolvido usando uma estrutura modular, para encorajar mais envolvimento de comunidade ativa.

### Benefícios
A popularidade de FreeRADIUS pode ser atribuída à infinidade de benefícios que ele oferece, muito acima e além daqueles encontrados na mais varieadades de outros servidores RADIUS. FreeRADIUS é baseado em um recurso-rico, modular, e protocolo de estrutura escalável, que fornece os seguintes benefícios e vantagens para administradores de rede:

* __Funcionalidades__  

Tipos de autenticação são mais suportados pelo FreeRADIUS do que por qualquer outro servidor open source. Por exemplo, FreeRADIUS é o único servidor open source RADIUS que suporta EAP (Extensible Authentication Protocol).

FreeRADIUS é também o único servidor open source RADIUS que suporta servidores virtuais. A utilização de servidores virtuais significa que implementações complexas são simplificadas e suporte contínuo e custos de manutenção para administradores de rede são bastante reduzidas; assim, a capacidade de FreeRADIUS de suportar servidores virtuais lhe dá uma enorme vantagem sobre a concorrência.

* __Modularidade__  

O protocolo de estrutura modular faz do FreeRADIUS fácil de entender. A interface modular também simplifica a adição e remoção de módulos - por exemplo, se uma funcionalidade não é necessária para uma configuração particular, o módulo pode ser facilmente removido. Uma vez o módulo removido, não afeta o desempenho do servidor, uso da memória, ou a segurança. Essa flexibilidade permite o servidor executar em plataformas desde sistemas embarcados até em máquinas multi-core com gigabytes de RAM.

* __Escalabilidade__  

Um único servidor RADIUS pode facilmente fazer a transição desde tratamento de uma requisição a cada poucos segundos até o tratamento de centenas de requisições por segundo, simplesmente reconfigurando umas poucas configurações padrão. Muitas grandes organizações (essas com mais de 10 milhões de clientes) são dependentes do FreeRADIUS para suas necessidades AAA. Frequentemente, um único servidor FreeRADIUS é necessário para preencher as necessidades dessas grandes organizações.

Enquanto muitos servidores comerciais oferecem diferentes versões de seus softwares para tratar diferentes necessidades, somente a última versão do FreeRADIUS é necessário para se obter o melhor desempenho, mais domínios, mais clientes de RADIUS, e mais outras funcionalidades, sem necessidade de adquirir licenças de produtos.

## Protocolo AAA

AAA é uma sigla para Authentication, Authorization, Accounting.

###  Autenticação

Autenticação se refere ao processo de validação da identidade do usuário combinando as credenciais fornecidas pelo usuário (por exemplo, nome, senha) com aqueles configurados no servidor AAA. Se as credenciais batem, o usuário é autenticado e ganha acesso à rede. Caso contrário, a autenticação falha e o acesso à rede é negado.

Autenticação pode também falha caso as credenciais do usuário foram digitadas incorretamente. Por exemplo, a política local pode permitir que um usuário acesse à rede  a partir de um ponto no local usando uma senha em texto claro. Contudo, se a mesma senha é digitada pelo usuário por um ponto remoto, o acesso pode ser negado.

Uma ISP pode também escolher negar acesso à rede para autenticar usuários se a conta do usuário estiver suspensa. Um administrador pode escolher permitir acesso limitado à rede para usuários desconhecidos também. Por exemplo, um administrador pode fornecer acesso para uma área onde o usuário pode adquirir uma conectividade adicional. Neste último exemplo, é mais frequentemente vista em pontos de acesso WiFi pagas.

### Autorização

Autorização se refere ao processo de determinar quais permissões serão concedidas ao usuário. Por exemplo, o usuário pode não ser permitido certos tipos de acesso à rede ou permitido à emitir certos comandos.

O NAS envia uma “requisição” - um pacote de informação sobre o usuário - e o servidor RADIUS concede ou nega autorização baseado unicamente na informação na “requisição” enviada pelo NAS. Em cada caso, o servidor RADIUS gerencia a política de autorização e o NAS aplica a política.

A ‘“requisição” do NAS é na verdade um conjunto de afirmações. Por exemplo, o NAS pode enviar ao servidor RADIUS uma “requisição” contendo a seguinte informação do usuário:

```
user name is Bob
password is Hello
ip address is 192.0.2.34
```

Uma vez que o servidor receba a requisição, ele utiliza essa informação para descobrir quais propriedades o usuário deve ter (por exemplo, “Bob” está dizendo que ele tem endereço de IP 192.0.2.34. Os registros do servidor contradiz essa afirmação?).

O servidor então envia uma resposta ao NAS. A resposta contém uma série de afirmações sobre qual propriedade o usuário deve ter:
```
user name is Bob
ip address is 192.0.2.78
```

Note que o servidor RADIUS não pode requisitar informações adicionais a partir do NAS. Ao contrário de sistemas SQL, RADIUS é limitado, pois não pode realizar consultas complexas. Em SQL, consultas tais como `SELECT name FROM table WHERE ipaddress = 192.0.2.34` são comuns. RADIUS não tem essa capacidade. Ao invés disso, RADIUS apenas faz afirmações sobre o que é e o que deve ser.

Após recebimento de uma resposta do servidor, o NAS tenta aplicar essas propriedades no usuário. Se as propriedades não puderem ser aplicadas, o NAS fecha a conexão.

### Accounting (Contabilização)

Contabilização se refere à gravação de recursos que o usuário consome durante o tempo que ele está na rede. A informação coletada pode incluir o total de tempo de utilização do sistema, o total de dados enviados, ou a quantidade de dados recebidos pelo usuário durante uma sessão.

Durante uma sessão de rede, o NAS periodicamente envia uma contabilização da atividade do usuário ao servidor. Essa contabilização é um resumo, ao invés de uma cópia completa de todo o tráfego. Estes dados são usados para fins de cobrança.

ISPs são um grande consumidores de contabilização de dados, porque cada usuário é sobrado por cada minuto de acesso à rede. Contudo, corporações não se baseiam, historicamente, em informações coletadas de contabilização de rede pelo RADIUS porque empregados não são tradicionalmente cobrados pelo acesso à rede. Como sua necessidade de contínuo monitoramento da rede aumenta, porém, o mesmo acontece com a necessidade de armazenar e processar informações de contabilização.

O resumo de contabilização enviado pelo NAS para o servidor não inclui informação detalhada tal como sites visitados ou até quantos bytes foram transferidos utilizando um protocolo particular (SMTP, HTTP, etc). Esse tipo de detalhe é disponível apenas para o NAS, e ele não envia esses dados para o servidor.

Se informação detalhada sobre a atividade do usuário é necessária, os administradores de rede podem obtê-lo através de outros protocolos tais como sFlow ou NetFlow. Contudo, esses protocolos não são integrados com sistemas do RADIUS. Administradores de rede muitas vezes encontram dificuldade para juntar as peças para obter uma compreensão mais abrangente da atividade do usuário.

### Auditoria

Auditoria se refere à análise proativa de logs de contabilidade e outros dados (tais como sFlow ou NetFlow). Esta análise é um processo de longo prazo e é parte de uma contínua manutenção e monitoramento. Auditoria fornece informação sobre pós-autenticação do usuário. Ela fornece uma visão sobre quando atualizar a política local para melhor combinação com comportamento do usuário.

Auditoria pode também ser usado para determinar quando um NAS foi comprometido, monitorando a execução do NAS das políticas de autorização necessárias. Por exemplo, se um usuário consegue modificar uma política local e entrar em um servidor particular quando a intenção da política local era de negar o acesso ao usuário, uma auditoria dos registros de AAA seria um forte indício de violação de política.  Desde que a intenção da política local - negar esse acesso ao usuário - foi anulada pelo usuário, a auditoria indicaria que a política local deve ser revista pelo administrador de rede para prevenir futuras violações da política. Auditorias posteriores iria monitorar comportamento de longo prazo e, assim, garantir que a política está sendo aplicada.



