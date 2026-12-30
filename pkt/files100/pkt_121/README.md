# Packet Tracer - Exploração do Data Center - Modo Físico   <img src="./0-aux/logo_course.png" alt="pkt_121" width="auto" height="45">

### Cisco: <a href="../../../">cisco   <img src="https://github.com/PedroHeeger/my_tech_journey/blob/main/platforms/img/cisco.png" alt="cisco" width="auto" height="25"></a>
### Cisco Networking Academy: cna   <img src="https://github.com/PedroHeeger/my_tech_journey/blob/main/platforms/img/cna.png" alt="cna" width="auto" height="25"></a>
### Training Category: <a href="../../../pkt/">pkt</a>
### Software/Subject: network   <img src="https://github.com/PedroHeeger/main/blob/main/0-aux/logos/content/network.jpg" alt="network" width="auto" height="25"></a>
### Course: <a href="./">pkt_121 (Packet Tracer - Exploração do Data Center - Modo Físico)   <img src="./0-aux/logo_course.png" alt="pkt_121" width="auto" height="25"></a>

---

### Theme:
- Network

### Used Tools:
- Operating System (OS): 
  - Cisco Internetwork Operating System (Cisco IOS)   <img src="https://github.com/PedroHeeger/main/blob/main/0-aux/logos/software/cisco_ios.jpg" alt="cisco_ios" width="auto" height="25">
  - Windows 11 <img src="https://github.com/PedroHeeger/main/blob/main/0-aux/logos/software/windows11.png" alt="windows11" width="auto" height="25">
- Cloud Services:
  - Google Drive <img src="https://github.com/PedroHeeger/main/blob/main/0-aux/logos/software/google_drive.png" alt="google_drive" width="auto" height="25">
- Language:
  - HTML   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" alt="html" width="auto" height="25">
  - Markdown   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/markdown/markdown-original.svg" alt="markdown" width="auto" height="25">
- Integrated Development Environment (IDE) and Text Editor:
  - Visual Studio Code (VS Code)   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vscode/vscode-original.svg" alt="vscode" width="auto" height="25">
- Versioning: 
  - Git   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" alt="git" width="auto" height="25">
- Repository:
  - GitHub   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg" alt="github" width="auto" height="25">
- Network:
  - Cisco Packet Tracer   <img src="https://github.com/PedroHeeger/main/blob/main/0-aux/logos/software/cisco_packet_tracer.webp" alt="cisco_packet_tracer" width="auto" height="25">

---

<h3><a name="item00">Course Strcuture:</a></h3>

1. <a href="#item01">Parte 1: Explore as características de um pequeno data center</a><br>
  1.1 <a href="#item01.01">Etapa 1: Explore o layout físico dos data centers.</a><br>
  1.2 <a href="#item01.02">Etapa 2: Explore as convenções de nomeação e endereçamento no Data Center 1 e no Data Center 2.</a><br>
  1.3 <a href="#item01.03">Etapa 3: Explore a tecnologia redundante da camada 2 do data center.</a><br>
  1.4 <a href="#item01.04">Etapa 4: Explore a tecnologia redundante da camada 3 do data center.</a><br>
2. <a href="#item02">Parte 2: Criar um plano para expandir o data center atual</a><br>
  2.1 <a href="#item02.01">Etapa 1: Determine quais equipamentos são necessários para adicionar um novo rack de equipamentos ao Data Center 1 e ao Data Center 2.</a><br>
3. <a href="#item03">Parte 3: Configurar os dispositivos do data center para expandir a capacidade</a><br>
  3.1 <a href="#item03.01">Etapa 1: Instale o equipamento necessário em Rack_5</a><br>
  3.2 <a href="#item03.02">Etapa 2: Configurar o endereçamento IP para os servidores em Rack_5.</a><br>
  3.3 <a href="#item03.03">Etapa 3: Configurar o nome de exibição e o nome de host para os switches em Rack_5.</a><br>
  3.4 <a href="#item03.04">Etapa 4: Conecte os cabos para o equipamento Rack 5.</a><br>
  3.5 <a href="#item03.05">Etapa 5: Configurar o LACP entre o Switch mestre DC1 A e o Switch A do Rack 5 DC1.</a><br>
  3.6 <a href="#item03.06">Etapa 6: Repita o acima para agregar as portas apropriadas entre DC1R5_SwitchB e DC1_MasterSwitchB.</a><br>
  3.7 <a href="#item03.07">Etapa 7: Verifique se as portas foram agregadas.</a><br>
4. <a href="#item04">Perguntas para reflexão</a><br>

---

### Objective:
O objetivo desta atividade foi analisar a infraestrutura física, a organização e a configuração dos equipamentos de rede dos data centers, com ênfase nos mecanismos de agregação e redundância de Camada 2 (EtherChannel/LACP) e de redundância de primeiro salto na Camada 3 (HSRP). A partir da validação dos padrões existentes, o Rack_5 foi adicionado e configurado de forma padronizada no Data Center 1 (Toronto).

### Folder Structure:
- [README.md](./README.md): Este documento de README, escrito em **Markdown**, com o conteúdo desta atividade.
- [0-aux](./0-aux/): Pasta auxiliar com imagens utilizadas na construção dos arquivos de README desse curso.

### Development:

<a name="item01"><h4>1. Parte 1: Explore as características de um pequeno data center</h4></a>[Back to summary](#item00)

A imagem 01 mostra a topologia inicial.

<div align="center"><figure>
    <img src="./0-aux/img01.png" alt="img01"><br>
    <figcaption>Imagem 01.</figcaption>
</figure></div><br>

Na Parte 1, você explorará as características dos data centers (DC) existentes.

<a name="item01.01"><h4>1.1 Etapa 1: Explore o layout físico dos data centers.</h4></a>[Back to summary](#item00)

- a. Como a filial está fisicamente conectada aos data centers?
  - A filial (Winnipeg) se conecta aos dois data centers por meio de fibra óptica multimodo.
- b. Que configuração lógica na filial fornece redundância?
  - O mais próximo de redundância lógica na filial é o STP controlando os dois enlaces físicos entre ALS1 e ALS2.
- c. Como o Data Center 1 está conectado ao Data Center 2?
  - O Data Center 1 (Toronto) e o Data Center 2 (Seattle) se conectam por meio de fibra óptica multimodo.
- d. Como os dispositivos no Data Center 1 são organizados fisicamente?
  - Os dispositivos são organizados em racks verticais lado a lado, cada um com distribuidor de energia e dois switches (em par redundante) no topo acima dos servidores. O primeiro rack concentra os equipamentos centrais (dois roteadores e um par de switches de agregação), além de dois switches locais e 4 servidores; os demais racks visíveis repetem o padrão de 2 switches e 6 servidores cada.
- e. O layout do equipamento do Data Center 2 difere do Data Center 1?
  - Não. Ambos seguem a mesma organização em racks verticais, com os roteadores e switches centrais no Rack_0 e pares de switches no topo dos demais racks acima dos servidores.
- f. Por que a organização física dos dispositivos do data center é importante?
  - Facilita a localização e a manutenção dos equipamentos, permite um cabeamento estruturado e melhora o fluxo de ar e a refrigeração nos racks.

<a name="item01.02"><h4>1.2 Etapa 2: Explore as convenções de nomeação e endereçamento no Data Center 1 e no Data Center 2.</h4></a>[Back to summary](#item00)

- a. Como os dispositivos são nomeados nos data centers? Dica: Rack é abreviado como R e Server é abreviado como S.
  - Os dispositivos seguem uma nomenclatura padronizada que identifica o data center (DC), o rack (R) e o equipamento — no caso dos servidores, no formato DC#-R#S# (por exemplo, DC1-R1S1).
- b. Como os dispositivos são endereçados nos data centers?
  - Os dispositivos finais são endereçados conforme o rack em que estão localizados, incrementando o terceiro octeto de 10 em 10 (finais .1.1, .11.1, .21.1, .31.1 e .41.1 para o primeiro servidor de cada rack).
- c. Por que a nomeação e o endereçamento dos dispositivos do data center são importantes?
  - A nomeação e o endereçamento padronizados são essenciais porque integram a organização física e lógica do data center: a nomenclatura agiliza a localização exata de um equipamento nos racks, enquanto o endereçamento hierárquico simplifica o roteamento (incluindo sumarização de rotas), a aplicação de políticas de segurança, a documentação, o diagnóstico de falhas (troubleshooting) e a escalabilidade para adicionar novos racks e servidores sem conflitos.

<a name="item01.03"><h4>1.3 Etapa 3: Explore a tecnologia redundante da camada 2 do data center.</h4></a>[Back to summary](#item00)

Examine DC1 R0 Switch A e DC1 R0 Switch B.

- a. Navegue até a Sala de Servidores do Data Center 1 em Toronto. De Rack_0, clique o interruptor DC1 R0 Switch A > a aba CLI e o interruptor DC1 R0 Switch B > a aba CLI. Organize as janelas lado a lado.
- b. Que tecnologia é usada para fornecer redundância e estabilidade em sua configuração?
  - A tecnologia utilizada é o Etherchannel, configurado com LACP.
- c. Qual é o propósito desta tecnologia?
  - O propósito do EtherChannel é agrupar múltiplos enlaces físicos entre os dispositivos em um único enlace lógico, aumentando a largura de banda agregada, permitindo balanceamento de carga e oferecendo redundância em caso de falha em um dos enlaces.
- d. Qual é a largura de banda total sobre Port-Channel1?
  - A largura de banda total agregada sobre o Port-Channel1 é de 200.000 Kbit/s (200 Mbps), resultado da soma dos dois enlaces físicos FastEthernet (Fa0/1 e Fa0/2, de 100 Mbps cada) que compõem o canal lógico.
- e. O que acontecerá se a porta FastEthernet 0/1 no switch A DC1 R0 falhar e por quê?
  - A conexão permanecerá ativa, mas a largura de banda cairá pela metade (de 200 Mbps para 100 Mbps) e não haverá mais redundância, pois apenas um enlace físico (Fa0/2) continuará operando no enlace lógico.

A imagem 02 exibe a configuração dos grupos EtherChannel nos switches DC1 R0 Switch A e DC1 R0 Switch B do Data Center 1 (Toronto).

<div align="center"><figure>
    <img src="./0-aux/img02.png" alt="img02"><br>
    <figcaption>Imagem 02.</figcaption>
</figure></div><br>

<a name="item01.04"><h4>1.4 Etapa 4: Explore a tecnologia redundante da camada 3 do data center.</h4></a>[Back to summary](#item00)

Examine o DC1a_Router e o DC1B_Router.

- a. De Rack_0, clique DC1A_Router > guia CLI e DC1B_Router > guia CLI. Organize as janelas lado a lado.
- b. Que tecnologia é usada para fornecer redundância e estabilidade em sua configuração?
  - A tecnologia utilizada é o HSRP (Hot Standby Router Protocol).
- c. Qual é o propósito desta tecnologia?
  - O propósito do HSRP é criar um gateway padrão virtual (com IP e MAC compartilhados) entre dois ou mais roteadores, permitindo que o roteador em standby assuma automaticamente caso o ativo ou sua interface falhe, mantendo a comunicação com redes remotas sem reconfigurar os dispositivos finais.
- d. Que roteador e interface serão usados como o gateway padrão para a rede 172.16.0.0/16 e por quê?
  - O tráfego destinado ao gateway virtual (172.16.0.254) será encaminhado por DC1B_Router (Fa0/0, IP 172.16.0.1), pois ele é o roteador ativo do grupo HSRP dessa rede por possuir a maior prioridade configurada.
- e. Que roteador e relação serão usados como o gateway padrão para a rede 10.16.0.0/16 e por quê?
  - O tráfego destinado ao gateway virtual (10.16.0.254) será encaminhado por DC1A_Router (Fa0/0, IP 10.16.0.2), pois ele é o roteador ativo do grupo HSRP dessa rede por possuir a maior prioridade configurada.

A imagem 03 apresenta a configuração do HSRP nos roteadores DC1A_Router e DC1B_Router do Data Center 1 (Toronto).

<div align="center"><figure>
    <img src="./0-aux/img03.png" alt="img03"><br>
    <figcaption>Imagem 03.</figcaption>
</figure></div><br>

<a name="item02"><h4>2. Parte 2: Criar um plano para expandir o data center atual</h4></a>[Back to summary](#item00)

Na Parte 2, você criará um plano para adicionar um novo rack de equipamentos aos data centers atuais.

<a name="item02.01"><h4>2.1 Etapa 1: Determine quais equipamentos são necessários para adicionar um novo rack de equipamentos ao Data Center 1 e ao Data Center 2.</h4></a>[Back to summary](#item00)

A partir da revisão dos dois data centers atuais na Parte 1, determine o equipamento necessário para adicionar um novo rack de equipamentos ao Data Center 1. Ao dimensionar a infraestrutura de uma construção de data center, é importante padronizar a construção e a configuração sempre que possível.  

- a. Quais novos switches são necessários?
  - São necessários dois switches Layer 2 (do mesmo modelo utilizado nos racks Rack_0 a Rack_4 — Catalyst 2960).
- a. Como eles devem estar conectados?
  - Os dois switches do Rack_5 não são conectados diretamente entre si nem a racks vizinhos (como o Rack_4). Eles devem ser posicionados no topo do rack e conectados, por meio de cabos de cobre direto (straight-through), aos switches centrais do Rack_0 e aos servidores do próprio Rack_5.
- a. Quais devem ser seus nomes?
  - DC1 Rack 5 Switch A e DC1 Rack 5 Switch B.
- b. Como os switches R5 estão conectados aos switches R0? 
  - Pelo padrão clássico de cabeamento entre switches, deveria ser usado cabo de cobre crossover (cruzado). No entanto, seguindo o padrão adotado nos demais racks — e com o suporte a Auto-MDIX em switches modernos —, a conexão é feita por meio de cabos de cobre direto (straight-through) entre os switches do Rack_5 e os switches centrais do Rack_0.
- c. Quantos servidores devem ser adicionados ao Rack_5? 
  - Seguindo a padronização dos demais racks de servidores (Rack_1 a Rack_4), devem ser adicionados 6 servidores.
- c. Como devem ser configurados e com quais endereços?
  - Os seis servidores (DC1-R5S1 a DC1-R5S6) devem ser configurados com endereços IPv4 estáticos e máscara de sub-rede 255.255.0.0 (/16): na interface FastEthernet0, IPs de 172.16.51.1 a 172.16.51.6, gateway padrão 172.16.0.254 e servidor DNS 172.16.1.1; na interface FastEthernet1, IPs de 10.16.51.1 a 10.16.51.6, gateway padrão 10.16.0.254 e servidor DNS 10.16.1.1. Observação: nos servidores pré-configurados do Data Center 1, o gateway exibido na interface FastEthernet0 está definido incorretamente como 10.16.0.254, embora essa interface pertença à rede 172.16.0.0/16.
- d. Como os servidores devem estar conectados à rede? 
  - Os servidores devem ser conectados aos switches do Rack_5 (Switch A e Switch B) por meio de cabos de cobre direto (straight-through), seguindo o padrão dos demais racks.
- e. Como as informações acima mudariam para adicionar um novo rack ao DC2?
  - A quantidade de equipamentos, a organização física e o cabeamento permaneceriam os mesmos (dois switches Catalyst 2960, seis servidores e cabos de cobre direto). Mudariam apenas os nomes dos dispositivos (de DC1 para DC2, como DC2 Rack 5 Switch A/B e DC2-R5S1 a DC2-R5S6) e o segundo octeto do endereçamento IPv4 (de 16 para 30, resultando em 172.30.51.1 a 172.30.51.6, máscara 255.255.0.0, gateway 172.30.0.254 e DNS 172.30.1.1 — ou 172.16.1.1, conforme o DNS adotado em DC2).

<a name="item03"><h4>3. Parte 3: Configurar os dispositivos do data center para expandir a capacidade</h4></a>[Back to summary](#item00)

Na Parte 3, você instalará e configurará o equipamento para o novo rack no DC1. Use as informações da Parte 2 para detalhes específicos.

<a name="item03.01"><h4>3.1 Etapa 1: Instale o equipamento necessário em Rack_5</h4></a>[Back to summary](#item00)

- a. Arraste dois 2960 switches para a parte superior de Rack_5. 
- b. Arraste seis servidores para Rack_5.  
- c. Clique no primeiro servidor em Rack_5 e, em MÓDULOS, clique e arraste uma segunda interface PT-HOST-NM-1CFE para o slot aberto. Clique no botão liga/desliga abaixo da segunda interface.
- d. Clique na guia Config e defina o nome de exibição DC1-R5S1. Feche a janela do servidor.
- e. Repita o passo 1c e 1d para os outros cinco servidores, incrementando o número do servidor conforme necessário (DC1-R5S2, DC1-R5S3, e assim por diante). 

<a name="item03.02"><h4>3.2 Etapa 2: Configurar o endereçamento IP para os servidores em Rack_5.</h4></a>[Back to summary](#item00)

- a. O que é o gateway padrão FastEtherNet0 e o endereço DNS para todos os servidores no Data Center 1? 
  - Na interface FastEthernet0, o gateway padrão dos servidores do Data Center 1 deveria ser 172.16.0.254, mas está configurado incorretamente como 10.16.0.254. Já o servidor DNS é 172.16.1.1.
- b. O que é o gateway padrão FastEtherNet1 e o endereço DNS para todos os servidores no Data Center 1? 
  - Na interface FastEthernet1, o gateway padrão é 10.16.0.254 e o servidor DNS é 10.16.1.1.
- c. Em conformidade com o esquema de endereçamento dos servidores em Rack_0 até Rack_4, complete a seguinte tabela de endereçamento para os servidores em Rack_5.
- d. Usando sua documentação, configure o endereçamento IP para os servidores em Rack_5. Certifique-se de configurar ambas as interfaces. Clique no servidor e, em seguida, na guia Config. Configurar o gateway padrão e o servidor DNS em Configurações Globais. Use o menu suspenso ao lado de Interfaces para alternar interfaces. Clique então FastEtherNet0 sob INTERFACES para configurar o endereço IP e a máscara de sub-rede. Repita para FastEtherNet1.
- d. Nota: Devido à limitação da simulação do serveridor do Packet Tracer, você será avisado sobre os endereços de gateway padrão e o 2º endereço DNS. Clique em OK para essas mensagens e continue. Além disso, somente o endereço DNS FastEtherNet0 é avaliado e somente o endereço de gateway padrão FastEtherNet1 é avaliado.

<div align="center">

#### Tabela 1 — Planejamento de Endereçamento IPv4 (Rack_5 — DC1)

| Servidor | Interface     | Endereço IP | Máscara de Sub-Rede | Gateway Padrão | Servidor DNS |
|:--------:|:-------------:|:-----------:|:-------------------:|:--------------:|:------------:|
| DC1-R5S1 | FastEthernet0 | 172.16.51.1 | 255.255.0.0         | 172.16.0.254   | 172.16.1.1   |
| DC1-R5S1 | FastEthernet1 | 10.16.51.1  | 255.255.0.0         | 10.16.0.254    | 10.16.1.1    |
| DC1-R5S2 | FastEthernet0 | 172.16.52.1 | 255.255.0.0         | 172.16.0.254   | 172.16.1.1   |
| DC1-R5S2 | FastEthernet1 | 10.16.52.1  | 255.255.0.0         | 10.16.0.254    | 10.16.1.1    |
| DC1-R5S3 | FastEthernet0 | 172.16.53.1 | 255.255.0.0         | 172.16.0.254   | 172.16.1.1   |
| DC1-R5S3 | FastEthernet1 | 10.16.53.1  | 255.255.0.0         | 10.16.0.254    | 10.16.1.1    |
| DC1-R5S4 | FastEthernet0 | 172.16.54.1 | 255.255.0.0         | 172.16.0.254   | 172.16.1.1   |
| DC1-R5S4 | FastEthernet1 | 10.16.54.1  | 255.255.0.0         | 10.16.0.254    | 10.16.1.1    |
| DC1-R5S5 | FastEthernet0 | 172.16.55.1 | 255.255.0.0         | 172.16.0.254   | 172.16.1.1   |
| DC1-R5S5 | FastEthernet1 | 10.16.55.1  | 255.255.0.0         | 10.16.0.254    | 10.16.1.1    |
| DC1-R5S6 | FastEthernet0 | 172.16.56.1 | 255.255.0.0         | 172.16.0.254   | 172.16.1.1   |
| DC1-R5S6 | FastEthernet1 | 10.16.56.1  | 255.255.0.0         | 10.16.0.254    | 10.16.1.1    |

</div>

<a name="item03.03"><h4>3.3 Etapa 3: Configurar o nome de exibição e o nome de host para os switches em Rack_5.</h4></a>[Back to summary](#item00)

Observação: Certifique-se de que seus nomes de exibição e host estejam em conformidade com o padrão. O Packet Tracer classificará suas conexões e configuração como incorretas se seus nomes de exibição estiverem incorretos.

- a. Clique no primeiro switch em Rack_5 e, em seguida, a aba Config.
- b. Defina o nome de exibição para DC1 Rack 5 Switch A e Hostname para DC1R5_SwitchA.
  - `DC1 Rack 5 Switch A`.
  - `enable` -> `configure terminal` -> `enable` -> `DC1R5_SwitchA` -> `end`.
c. Clique no segundo switch em Rack_5 e, em seguida, a aba Config. 
d. Defina o nome de exibição para DC1 Rack 5 Switch B e Hostname para DC1R5_SwitchB.
  - `DC1 Rack 5 Switch B`.
  - `enable` -> `configure terminal` -> `enable` -> `DC1R5_SwitchB` -> `end`.

<a name="item03.04"><h4>3.4 Etapa 4: Conecte os cabos para o equipamento Rack 5.</h4></a>[Back to summary](#item00)

Nota: Certifique-se de que suas conexões estejam em conformidade com o padrão estabelecido nos outros racks. O Packet Tracer classificará sua conexão como incorreta se você conecta à porta de switch errada.  

- a. Para cada servidor, conecte um cabo direto de cobre da porta FastEtherNet0 à porta correta em DC1R5_SwitchA e um cabo direto de cobre da porta FastEtherNet1 à porta correta no DC1R5_SwitchB. Dica: Complete ambas as conexões para DC1-R5S1 antes de prosseguir pelo rack.
- b. Conecte um cabo direto de cobre da porta FastEtherNet0/1 do switch A da cremalheira 5 DC1 à porta FastEtherNet0/23 do Comutador Mestre DC1 A e da porta FastEtherNet0/2 do switch A do Rack 5 DC1 ao Porta FastEtherNet0/24 do Comutador Mestre DC1 A. Nota: Após a conexão ao interruptor Rack_5, use a barra de rolagem inferior para rolar à esquerda para conectar ao interruptor mestre apropriado Rack_0.
- c. Conecte um cabo direto de cobre da porta FastEtherNet0/1 do switch B do Rack 5 DC1 à porta FastEtherNet0/23 do Comutador Mestre DC1 B e da porta FastEtherNet0/2 do Comutador B do Rack 5 DC1 para o Porta FastEtherNet0/24 do Comutador Mestre DC1 B.

<a name="item03.05"><h4>3.5 Etapa 5: Configurar o LACP entre o Switch mestre DC1 A e o Switch A do Rack 5 DC1.</h4></a>[Back to summary](#item00)

- a. Configurar o LACP entre o Switch mestre DC1 A e o Switch A do Rack 5 DC1.
  - `enable` -> `configure terminal`.
  - DC1_MasterSwitchA: `interface range f0/23-24` -> `switchport mode trunk` -> `switchport trunk native vlan 99` -> `channel-group 6 mode active` -> `no shutdown` -> `do show etherchannel summary`.
  - DC1R5_SwitchA: `interface range f0/1-2` -> `switchport mode trunk` -> `switchport trunk native vlan 99` -> `channel-group 1 mode passive` -> `no shutdown` -> `do show etherchannel summary`.

<a name="item03.06"><h4>3.6 Etapa 6: Repita o acima para agregar as portas apropriadas entre DC1R5_SwitchB e DC1_MasterSwitchB.</h4></a>[Back to summary](#item00)

- a. Repita o acima para agregar as portas apropriadas entre DC1R5_SwitchB e DC1_MasterSwitchB.
  - `enable` -> `configure terminal`.
  - DC1_MasterSwitchB: `interface range f0/23-24` -> `switchport mode trunk` -> `switchport trunk native vlan 99` -> `channel-group 6 mode active` -> `no shutdown` -> `do show etherchannel summary`.
  - DC1R5_SwitchB: `interface range f0/1-2` -> `switchport mode trunk` -> `switchport trunk native vlan 99` -> `channel-group 1 mode passive` -> `no shutdown` -> `do show etherchannel summary`.

A imagem 04 mostra os enlaces lógicos EtherChannel entre os switches do Rack_5 e os switches mestres do Data Center 1 (Toronto), além de parte da montagem física do Rack_5.

<div align="center"><figure>
    <img src="./0-aux/img04.png" alt="img04"><br>
    <figcaption>Imagem 04.</figcaption>
</figure></div><br>

<a name="item03.07"><h4>3.7 Etapa 7: Verifique se as portas foram agregadas.</h4></a>[Back to summary](#item00)

- a. Qual protocolo Po1 está usando para agregação de link?
  - O protocolo utilizado para agregação de enlaces em todos os Port-channels criados nos switches de todos os racks é o LACP (Link Aggregation Control Protocol). Como a numeração do grupo tem significância local em cada equipamento, as duas pontas de um mesmo enlace lógico podem usar números distintos — por exemplo, o Po1 nos switches do Rack_5 corresponde ao Po6 nos switches mestres do Rack_0.
- a. Quais portas são agregadas para formar Po1 no DC1R5_SwitchB? Grave o comando usado para verificar.
  - Nos switches de todos os racks — incluindo DC1R5_SwitchB e DC1R5_SwitchA —, as interfaces agregadas para formar seus respectivos Port-channels são FastEthernet0/1 e FastEthernet0/2. Já nos switches mestres, os Port-channels correspondentes utilizam numeração e portas de uplink próprias (por exemplo, o Po1 do Rack_5 corresponde ao Po6 no switch mestre, com FastEthernet0/23 e FastEthernet0/24 em DC1_MasterSwitchA). Comando de verificação: `show etherchannel summary`.

<a name="item04"><h4>4. Perguntas para reflexão</h4></a>[Back to summary](#item00)

- a. O que é um data center?
  - Um data center é uma instalação física que reúne infraestrutura de TI (servidores, armazenamento e equipamentos de rede) para processar, armazenar e distribuir dados e aplicações, além da infraestrutura de apoio — como energia elétrica, climatização, segurança física e combate a incêndio.
- b. Quais os benefícios que um data center oferece para uma organização?
  - Em um data center on-premises, os benefícios incluem baixa latência (pela proximidade física) e controle direto sobre dados, segurança e conformidade. Já na nuvem, a organização delega a gestão da infraestrutura física para focar no negócio, ganhando agilidade para testar e desenvolver, escalabilidade de recursos e cobrança sob demanda (pagando apenas pelo que usar).
- c. Por que a redundância é importante em um data center?
  - A redundância é essencial para evitar pontos únicos de falha e manter a alta disponibilidade, permitindo que os sistemas continuem operando normalmente mesmo se algum componente falhar.
- d. Quais elementos de um data center devem incorporar redundância?
  - Os elementos críticos tanto da infraestrutura de apoio quanto da camada de TI devem incorporar redundância: energia elétrica (múltiplas entradas, nobreaks/UPS e geradores), climatização/refrigeração e abastecimento de água (quando aplicável), além de servidores, armazenamento (storage), equipamentos e enlaces de rede e provedores de internet — mantendo a operação diante de falhas de hardware, conectividade, sistema ou aplicação.
- e. Qual é a importância do EtherChannel em um ambiente de data center?
  - O EtherChannel agrupa múltiplos enlaces físicos entre switches em um único enlace lógico, aumentando a largura de banda agregada, permitindo balanceamento de carga e oferecendo redundância automática. Assim, o Spanning Tree Protocol (STP) trata o conjunto como uma única conexão — sem bloquear portas redundantes — e, se um dos enlaces físicos falhar, o tráfego continua fluindo pelos demais.