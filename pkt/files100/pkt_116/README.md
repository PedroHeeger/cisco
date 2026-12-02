# Packet Tracer - Implementar EtherChannel (Lab)   <img src="./0-aux/logo_course.png" alt="pkt_116" width="auto" height="45">

### Cisco: <a href="../../../">cisco   <img src="https://github.com/PedroHeeger/my_tech_journey/blob/main/platforms/img/cisco.png" alt="cisco" width="auto" height="25"></a>
### Cisco Networking Academy: cna   <img src="https://github.com/PedroHeeger/my_tech_journey/blob/main/platforms/img/cna.png" alt="cna" width="auto" height="25"></a>
### Training Category: <a href="../../../pkt/">pkt</a>
### Software/Subject: network   <img src="https://github.com/PedroHeeger/main/blob/main/0-aux/logos/content/network.jpg" alt="network" width="auto" height="25"></a>
### Course: <a href="./">pkt_116 (Packet Tracer - Implementar EtherChannel (Lab))   <img src="./0-aux/logo_course.png" alt="pkt_116" width="auto" height="25"></a>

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

1. <a href="#item01">Parte 1: Criar a rede e implementar as configurações básicas do dispositivo</a><br>
  1.1 <a href="#item01.01">Etapa 1: Instale os cabos da rede conforme mostrado na topologia.</a><br>
  1.2 <a href="#item01.02">Etapa 2: Defina as configurações básicas de cada switch.</a><br>
  1.3 <a href="#item01.03">Etapa 3: Configure os PCs hosts.</a><br>
2. <a href="#item02">Parte 2: Criar VLANs e atribuir portas de switch</a><br>
  2.1 <a href="#item02.01">Etapa 1: Crie VLANs nos switches.</a><br>
  2.2 <a href="#item02.02">Etapa 2: Atribua VLANs às interfaces corretas do switch.</a><br>
3. <a href="#item03">Parte 3: Configurar troncos 802.1Q entre os comutadores</a><br>
4. <a href="#item04">Parte 4: Implementar e verificar um EtherChannel entre os switches</a><br>

---

### Objective:
O objetivo desta atividade foi verificar o funcionamento do Spanning Tree Protocol (STP) antes e depois da configuração de um EtherChannel, por meio da agregação de dois links entre switches com configuração básica e VLANs previamente estabelecidas.

### Folder Structure:
- [README.md](./README.md): Este documento de README, escrito em **Markdown**, com o conteúdo desta atividade.
- [0-aux](./0-aux/): Pasta auxiliar com imagens utilizadas na construção dos arquivos de README desse curso.

### Development:

<a name="item01"><h4>1. Parte 1: Criar a rede e implementar as configurações básicas do dispositivo</h4></a>[Back to summary](#item00)

Na Parte 1, você configurará a topologia de rede e as configurações básicas nos hosts e switches do PC.

<a name="item01.01"><h4>1.1 Etapa 1: Instale os cabos da rede conforme mostrado na topologia.</h4></a>[Back to summary](#item00)

- a. Conecte os dispositivos como mostrado no diagrama da topologia e cabei-os se necessário.

<a name="item01.02"><h4>1.2 Etapa 2: Defina as configurações básicas de cada switch.</h4></a>[Back to summary](#item00)

- a. Atribua um nome de dispositivo ao comutador. 
  - S1: `enable` -> `configure terminal` -> `hostname S1`.
  - S2: `enable` -> `configure terminal` -> `hostname S2`.
- b. Desative a pesquisa do DNS para evitar que o roteador tente converter comandos inseridos incorretamente como se fossem nomes de host.
  - `no ip domain-lookup`.
- c. Atribua class como a senha criptografada do EXEC privilegiado.
  - `enable secret class`.
- d. Atribua cisco como a senha de console e habilite o login. 
  - `line console 0` -> `password cisco` -> `login` -> `exit`.
- e. Atribua cisco como a senha VTY e ative o login. 
  - `line vty 0 4` -> `password cisco` -> `login` -> `exit`.
- f. Criptografe as senhas em texto simples.
  - `service password-encryption`.
- g. Crie um banner para avisar às pessoas que o acesso não autorizado é proibido.
  - `banner motd #Unauthorized access is prohibited!#`.
- h. Salve a configuração atual no arquivo de configuração inicial. 
  - `exit` -> `copy running-config startup-config`.
- i. Defina o relógio no interruptor para a hora e data de hoje. Nota: Use o ponto de interrogação (?) para ajudar na seqüência correta de parâmetros necessários para executar este comando. 
  - `clock set 12:30:00 29 Nov 2026`.
- j. Copie a configuração atual para a configuração de inicialização.
  - `copy running-config startup-config`.

<a name="item01.03"><h4>1.3 Etapa 3: Configure os PCs hosts.</h4></a>[Back to summary](#item00)

- a. Consulte a Tabela de Endereçamento para obter informações de endereço do PC.
  - PC-A: `192.168.20.3` -> `255.255.255.0`.
  - PC-B: `192.168.20.4` -> `255.255.255.0`.

A imagem 01 mostra os dispositivos conectados e com a configuração básica realizada.

<div align="center"><figure>
    <img src="./0-aux/img01.png" alt="img01"><br>
    <figcaption>Imagem 01.</figcaption>
</figure></div><br>

<a name="item02"><h4>2. Parte 2: Criar VLANs e atribuir portas de switch</h4></a>[Back to summary](#item00)

Na Parte 2, você criará VLANs conforme especificado na tabela acima em ambos os switches. Em seguida, você atribuirá as VLANs à interface apropriada e verificará suas configurações. Conclua as seguintes tarefas em cada comutador. 

<a name="item02.01"><h4>2.1 Etapa 1: Crie VLANs nos switches.</h4></a>[Back to summary](#item00)

- a. Em ambos os switches, crie e nomeie as VLANs necessárias na Tabela de VLAN acima. 
  - `vlan 10` -> `name Management`.
  - `vlan 20` -> `name Clients`.
  - `vlan 999` -> `name Parking_Lot`.
  - `vlan 1000` -> `name Native`.
- b. Configure e ative a interface de gerenciamento em cada switch usando as informações de endereço IP na Tabela de Endereçamento.  
  - `interface vlan 10` -> `ip address 192.168.10.11 255.255.255.0` -> `no shutdown` -> `exit`.
  - `interface vlan 10` -> `ip address 192.168.10.12 255.255.255.0` -> `no shutdown` -> `exit`.
- c. Atribua todas as portas não utilizadas no switch à VLAN Parking_Lot, configure-as para o modo de acesso estático e desative-as administrativamente.
  - S1: `interface range f0/3-5,f0/7-24,g0/1-2` -> `switchport mode access` -> `switchport access vlan 999` -> `shutdown` -> `exit`.
  - S2: `interface range f0/3-17,f0/19-24,g0/1-2` -> `switchport mode access` -> `switchport access vlan 999` -> `shutdown` -> `exit`.

<a name="item02.02"><h4>2.2 Etapa 2: Atribua VLANs às interfaces corretas do switch.</h4></a>[Back to summary](#item00)

- a. Atribua portas usadas à VLAN apropriada (especificada na tabela VLAN acima) e configure-as para o modo de acesso estático. 
  - S1: `interface f0/6` -> `switchport mode access` -> `switchport access vlan 20` -> `no shutdown` -> `end`.
  - S2: `interface f0/18` -> `switchport mode access` -> `switchport access vlan 20` -> `no shutdown` -> `end`.
- b. Emita o comando show vlan brief e verifique se as VLANs estão atribuídas às portas corretas. 
  - `show vlan brief`.

A imagem 02 exibe as VLANs devidamente criadas e atribuídas às respectivas interfaces dos switches.

<div align="center"><figure>
    <img src="./0-aux/img02.png" alt="img02"><br>
    <figcaption>Imagem 02.</figcaption>
</figure></div><br>

<a name="item03"><h4>3. Parte 3: Configurar troncos 802.1Q entre os comutadores</h4></a>[Back to summary](#item00)

Na Parte 3, você configurará manualmente as interfaces F0/1 e F0/2 como troncos 802.1Q.

- a. Mude o modo de porta de comutação na interface para forçar o entroncamento. Use o comando interface range para reduzir o número de comandos necessários. Certifique-se de fazer isso em ambos os switches.
  - `configure terminal` -> `interface range f0/1-2` -> `switchport mode trunk` -> `no shutdown`.
- b. Como parte da configuração do tronco, defina a VLAN nativa como 1000 em ambos os switches. Você pode ver mensagens de erro temporariamente enquanto as duas interfaces estão configuradas para VLANs nativas diferentes. 
  - `switchport trunk native vlan 1000`.
- c. Como outra parte da configuração do tronco, especifique que as VLANs 10, 20 e 1000 têm permissão para atravessar o tronco. 
  - `switchport trunk allowed vlan 10,20,1000` -> `end`.
- d. Execute o comando show interfaces trunk para verificar as portas de entroncamento, a VLAN nativa e as VLANs permitidas no tronco.
  - `show interfaces trunk`.
- d. Por que a entrada “Vlans no estado de encaminhamento de árvore de abrangência e não podada (Vlans in spanning tree forwarding state and not pruned)” é diferente para F0/1 e F0/2?
  - Para evitar loops de camada 2, o protocolo Spanning Tree (STP) bloqueia um dos dois caminhos, que, neste caso, foi a interface F0/2. Dessa forma, as VLANs são encaminhadas apenas pela interface F0/1.

A imagem 03 evidencia a configuração de tronco entre as interfaces dos dois switches para o transporte das VLANs definidas, além de mostrar o STP em ação, bloqueando uma das interfaces para evitar loops de camada 2.

<div align="center"><figure>
    <img src="./0-aux/img03.png" alt="img03"><br>
    <figcaption>Imagem 03.</figcaption>
</figure></div><br>

<a name="item04"><h4>4. Parte 4: Implementar e verificar um EtherChannel entre os switches</h4></a>[Back to summary](#item00)

- a. Crie um EtherChannel baseado em LACP usando F0/1 e F0/2 usando o número de grupo 1, com ambos os switches negociando ativamente o protocolo EtherChannel. Use o comando interface range para reduzir o número de comandos necessários. 
  - `configure terminal` -> `interface range f0/1-2` -> `channel-group 1 mode active` -> `end`.
- b. Depois que o EtherChannel é configurado, uma interface virtual Port-Channel é criada automaticamente. Agora interface Port-Channel 1 representa a interface lógica das portas físicas empacotadas F0/1 e F0/2. Além disso, o Port-Channel herdará a configuração da primeira porta física adicionada ao EtherChannel.
- c. Execute o comando show interfaces trunk para verificar se o entroncamento ainda está em vigor.
  -  `show interfaces trunk`.
- c. O que representa a porta 'Po1'? 
  - Representa a interface lógica do EtherChannel (Port-Channel 1), criada pela agregação de múltiplas interfaces físicas.
- d. Use o comando show etherchannel summary para verificar a configuração do EtherChannel.
  - `show etherchannel summary`.

A imagem 04 exibe a interface lógica do EtherChannel, criada pela agregação das duas interfaces dos switches.

<div align="center"><figure>
    <img src="./0-aux/img04.png" alt="img04"><br>
    <figcaption>Imagem 04.</figcaption>
</figure></div><br>