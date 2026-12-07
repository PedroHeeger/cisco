# Packet Tracer - Implementar DHCPv4 (Lab)   <img src="./0-aux/logo_course.png" alt="pkt_118" width="auto" height="45">

### Cisco: <a href="../../../">cisco   <img src="https://github.com/PedroHeeger/my_tech_journey/blob/main/platforms/img/cisco.png" alt="cisco" width="auto" height="25"></a>
### Cisco Networking Academy: cna   <img src="https://github.com/PedroHeeger/my_tech_journey/blob/main/platforms/img/cna.png" alt="cna" width="auto" height="25"></a>
### Training Category: <a href="../../../pkt/">pkt</a>
### Software/Subject: network   <img src="https://github.com/PedroHeeger/main/blob/main/0-aux/logos/content/network.jpg" alt="network" width="auto" height="25"></a>
### Course: <a href="./">pkt_118 (Packet Tracer - Implementar DHCPv4 (Lab))   <img src="./0-aux/logo_course.png" alt="pkt_118" width="auto" height="25"></a>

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
  - ftp   <img src="https://github.com/PedroHeeger/main/blob/main/0-aux/logos/software/ftp.png" alt="ftp" width="auto" height="25">
  - nslookup   <img src="https://github.com/PedroHeeger/main/blob/main/0-aux/logos/software/nslookup.webp" alt="nslookup" width="auto" height="25">
  - ping   <img src="" alt="iputils" width="auto" height="25">

---

<h3><a name="item00">Course Strcuture:</a></h3>

1. <a href="#item01">Parte 1: Criar a rede e definir as configurações básicas do dispositivo</a><br>
  1.1 <a href="#item01.01">Etapa 1: Estabelecer um esquema de endereçamento</a><br>
  1.2 <a href="#item01.02">Etapa 2: Instale os cabos da rede conforme mostrado na topologia.</a><br>
  1.3 <a href="#item01.03">Etapa 3: Defina as configurações básicas de cada Roteador.</a><br>
  1.4 <a href="#item01.04">Etapa 4: Configurar o roteamento entre VLANs no R1</a><br>
  1.5 <a href="#item01.05">Etapa 5: Configurar G0/0/1 em R2, depois G0/0/0 e roteamento estático para ambos os roteadores</a><br>
  1.6 <a href="#item01.06">Etapa 6: Defina as configurações básicas de cada switch.</a><br>
  1.7 <a href="#item01.07">Etapa 7: Crie VLANs em S1.</a><br>
  1.8 <a href="#item01.08">Etapa 8: Atribua VLANs às interfaces corretas do switch.</a><br>
  1.9 <a href="#item01.09">Etapa 9: Configurar manualmente a interface F0/5 do S1 como um tronco 802.1Q.</a><br>
2. <a href="#item02">Parte 2: Configurar e verificar dois servidores DHCPv4 em R1</a><br>
  2.1 <a href="#item02.01">Etapa 1: Configure R1 com pools DHCPv4 para as duas sub-redes suportadas. Somente o Pool DHCP para a sub-rede A é fornecido abaixo</a><br>
  2.2 <a href="#item02.02">Etapa 2: Salve sua configuração</a><br>
  2.3 <a href="#item02.03">Etapa 3: Verifique a configuração do servidor DHCPv4</a><br>
  2.4 <a href="#item02.04">Etapa 4: Tentativa de adquirir um endereço IP do DHCP no PC-A</a><br>
3. <a href="#item03">Parte 3: Configurar e verificar um reencaminhamento DHCP no R2</a><br>
  3.1 <a href="#item03.01">Etapa 1: Configurar o R2 como um agente de retransmissão DHCP para a LAN no G0/0/1</a><br>
  3.2 <a href="#item03.02">Etapa 2: Tentativa de adquirir um endereço IP do DHCP no PC-B</a><br>

---

### Objective:
O objetivo desta atividade consistiu na implementação de uma rede do zero, abrangendo a construção da topologia, as configurações básicas de switches e roteadores, além da criação e parametrização de VLANs. Adicionalmente, foram configurados o roteamento inter-VLAN (Router-on-a-Stick) em R1, um servidor DHCP centralizado com múltiplos pools e um agente de retransmissão (DHCP Relay) em R2, culminando na validação do endereçamento dinâmico e da conectividade dos dispositivos finais.

### Folder Structure:
- [README.md](./README.md): Este documento de README, escrito em **Markdown**, com o conteúdo do laboratório.
- [0-aux](./0-aux/): Pasta auxiliar com imagens utilizadas na construção dos arquivos de README desse curso.

### Development:

<a name="item01"><h4>1. Parte 1: Criar a rede e definir as configurações básicas do dispositivo</h4></a>[Back to summary](#item00)

Na Parte 1, você configurará a topologia de rede e as configurações básicas nos hosts e switches do PC.

<a name="item01.01"><h4>1.1 Etapa 1: Estabelecer um esquema de endereçamento</h4></a>[Back to summary](#item00)

Sub-rede a rede 192.168.1.0/24 para atender aos seguintes requisitos:

- a. Uma sub-rede, “Sub-rede A”, com suporte a 58 hosts (a VLAN cliente em R1).
  - Sub-rede A: `192.168.1.0/26`.
- a. Registre o primeiro endereço IP na Tabela de Endereçamento para R1 G0/0/1.100. Registre o segundo endereço IP na Tabela de Endereços para S1 VLAN 200 e insira o gateway padrão associado.
  - R1 G0/0/1.100: `192.168.1.1` - `255.255.255.192`.
  - S1 VLAN 200: `192.168.1.2` - `255.255.255.192`.
- b. Uma sub-rede, “Sub-rede B”, com suporte a 28 hosts (a VLAN de gerenciamento em R1).
  - Sub-rede B: `192.168.1.64/27`.
- b. Registre o primeiro endereço IP na Tabela de Endereçamento para R1 G0/0/1.200. Registre o segundo endereço IP na Tabela de Endereços para S1 VLAN 1 e insira o gateway padrão associado.
  - R1 G0/0/1.200: `192.168.1.65` - `255.255.255.224`.
  - S1 VLAN 1: `192.168.1.66` - `255.255.255.224`.
- c. Uma sub-rede, “Sub-rede C”, com suporte a 12 hosts (a rede cliente em R2).
  - Sub-rede C: `192.168.1.96/28`.
- c. Registre o primeiro endereço IP na Tabela de Endereçamento para R2 G0/0/1.
  - R2 G0/0/1: `192.168.1.97` - `255.255.255.240`.

<a name="item01.02"><h4>1.2 Etapa 2: Instale os cabos da rede conforme mostrado na topologia.</h4></a>[Back to summary](#item00)

- a. Conecte os dispositivos como mostrado no diagrama da topologia e cabei-os se necessário.

<a name="item01.03"><h4>1.3 Etapa 3: Defina as configurações básicas de cada Roteador.</h4></a>[Back to summary](#item00)

- a. Atribua um nome de dispositivo ao roteador.
  - `enable` -> `configure terminal` -> `hostname R1`.
  - `enable` -> `configure terminal` -> `hostname R2`.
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
  - `banner motd #Unauthorized access is prohibited!#` -> `exit`.
- h. Salve a configuração atual no arquivo de configuração inicial.
  - `copy running-config startup-config`.
- i. Defina o relógio no roteador para a hora e data de hoje. Nota: Use o ponto de interrogação (?) Para ajudar na seqüência correta de parâmetros necessários para executar este comando.
  - `clock set 12:30:00 07 Dec 2026`.

<a name="item01.04"><h4>1.4 Etapa 4: Configurar o roteamento entre VLANs no R1</h4></a>[Back to summary](#item00)

- a. Ative a interface G0/0/1 no roteador.
  - `configure terminal` -> `interface g0/0/1` -> `no shutdown`.
- b. Configure subinterfaces para cada VLAN conforme exigido pela tabela de endereçamento IP. Todas as sub-interfaces usam o encapsulamento 802.1Q e recebem o primeiro endereço utilizável do pool de endereços IP que você calculou. Certifique-se de que a subinterface da VLAN nativa não tenha um endereço IP atribuído. Inclua uma descrição para cada sub-interface.
  - `interface g0/0/1.100` -> `encapsulation dot1q 100` -> `ip address 192.168.1.1 255.255.255.192` -> `description Subinterface VLAN 100` -> `no shutdown` -> `exit`.
  - `interface g0/0/1.200` -> `encapsulation dot1q 200` -> `ip address 192.168.1.65 255.255.255.224` -> `description Subinterface VLAN 200` -> `no shutdown` -> `exit`.
  - `interface g0/0/1.1000` -> `encapsulation dot1q 1000` -> `no ip address` -> `description Subinterface Native VLAN 1000` -> `no shutdown` -> `end`.
- c. Verifique se as sub-interfaces estão operacionais.
  - `show ip interface brief`.

<a name="item01.05"><h4>1.5 Etapa 5: Configurar G0/0/1 em R2, depois G0/0/0 e roteamento estático para ambos os roteadores</h4></a>[Back to summary](#item00)

- a. Configure o G0/0/1 no R2 com o primeiro endereço IP da Sub-rede C calculado anteriormente.
  - `interface g0/0/1` -> `ip address 192.168.1.97 255.255.255.240` -> `exit`.
- b. Configure a interface G0/0/0 para cada roteador com base na tabela de endereçamento IP acima.
  - R1: `interface g0/0/0` -> `ip address 10.0.0.1 255.255.255.252` -> `no shutdow` -> `exit`.
  - R2: `interface g0/0/0` -> `ip address 10.0.0.2 255.255.255.252` -> `no shutdown` -> `exit`.
- c. Configure uma rota padrão em cada roteador apontado para o endereço IP de G0/0/0 no outro roteador.
  - R1: `ip route 0.0.0.0 0.0.0.0 10.0.0.2`.
  - R2: `ip route 0.0.0.0 0.0.0.0 10.0.0.1`.
- d. Verifique se o roteamento estático está funcionando fazendo ping ao endereço G0/0/1 do R2 a partir de R1.
  - `ping 192.168.1.97`.
- e. Salve a configuração atual no arquivo de configuração inicial.
  - `copy running-config startup-config`.

A imagem 01 evidencia que todas as interfaces dos roteadores foram configuradas corretamente, contemplando o roteamento entre VLANs (Router-on-a-Stick) e a implementação das rotas estáticas. Além disso, o teste de conectividade comprova que dispositivos em diferentes redes já se comunicam com sucesso.

<div align="center"><figure>
    <img src="./0-aux/img01.png" alt="img01"><br>
    <figcaption>Imagem 01.</figcaption>
</figure></div><br>

<a name="item01.06"><h4>1.6 Etapa 6: Defina as configurações básicas de cada switch.</h4></a>[Back to summary](#item00)

- a. Atribua um nome de dispositivo ao comutador.
  - `enable` -> `configure terminal` -> `hostname S1`.
  - `enable` -> `configure terminal` -> `hostname S2`.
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
  - `banner motd #Unauthorized access is prohibited!#` -> `end`.
- h. Salve a configuração atual no arquivo de configuração inicial.
  - `copy running-config startup-config`.
- i. Acerte o relógio no interruptor para a hora e a data de hoje. Nota: Use o ponto de interrogação (?) Para ajudar na seqüência correta de parâmetros necessários para executar este comando. 
  - `clock set 12:40:00 07 Dec 2026`.
- j. Copie a configuração atual para a configuração de inicialização.
  - `copy running-config startup-config`.

<a name="item01.07"><h4>1.7 Etapa 7: Crie VLANs em S1.</h4></a>[Back to summary](#item00)

Nota: S2 é configurado apenas com configurações básicas.

- a. Crie e nomeie as VLANs necessárias no switch 1 na tabela acima.
  - `VLAN 100` -> `name Clients`.
  - `VLAN 200` -> `name Management`.
  - `VLAN 999` -> `name Parking_Lot`.
  - `VLAN 1000` -> `name Native`.
- b. Configure e ative a interface de gerenciamento no S1 (VLAN 200) usando o segundo endereço IP da sub-rede calculado anteriormente. Além disso, defina o gateway padrão em S1.
  - `interface VLAN 200` -> `ip address 192.168.1.2 255.255.255.192` -> `no shutdown` -> `exit` -> `ip default-gateway 192.168.1.1`.
- c. Configure e ative a interface de gerenciamento no S2 (VLAN 1) usando o segundo endereço IP da sub-rede calculado anteriormente. Além disso, defina o gateway padrão no S2.
  - `interface VLAN 1` -> `ip address 192.168.1.98 255.255.255.240` -> `no shutdown` -> `exit` -> `ip default-gateway 192.168.1.97`.
- d. Atribua todas as portas não utilizadas no S1 à VLAN Parking_Lot, configure-as para o modo de acesso estático e desative-as administrativamente. No S2, desative administrativamente todas as portas não utilizadas. Observação: O comando interface range é útil para realizar esta tarefa com o menor número de comandos necessário.
  - `interface range f0/1-4,f0/7-24,g0/1-2` -> `switchport mode access` -> `switchport access vlan 999` -> `shutdown` -> `exit`.

<a name="item01.08"><h4>1.8 Etapa 8: Atribua VLANs às interfaces corretas do switch.</h4></a>[Back to summary](#item00)

- a. Atribua portas usadas à VLAN apropriada (especificada na tabela VLAN acima) e configure-as para o modo de acesso estático.
  - S1: `interface f0/6` -> `switchport mode access` -> `switchport access vlan 100` -> `exit`.
- b. Verifique se as VLANs estão atribuídas às interfaces corretas. 
  - `show vlan brief`.
- b. Por que a interface F0/5 está listada na VLAN 1?
  - Porque ela não foi atribuída a nenhuma VLAN, logo prevalece a VLAN padrão.

<a name="item01.09"><h4>1.9 Etapa 9: Configurar manualmente a interface F0/5 do S1 como um tronco 802.1Q.</h4></a>[Back to summary](#item00)

- a. Mude o modo de porta de comutação na interface para forçar o entroncamento.
  - `interface f0/5` -> `switchport mode trunk`.
- b. Como parte da configuração do tronco, defina a VLAN nativa como 1000.
  - `switchport trunk native vlan 1000`.
- c. Como outra parte da configuração do tronco, especifique que as VLANs 100, 200 e 1000 têm permissão para atravessar o tronco.
  - `switchport trunk allowed vlan 100,200,1000` -> `end`.
- d. Salve a configuração atual no arquivo de configuração inicial.
  - `copy running-config startup-config`.
- e. Verifique o status do entroncamento.
  - `show interfaces trunk`.
- e. Neste ponto, qual endereço IP teria os PCs se estivessem conectados à rede usando DHCP?
  - O PC-A teria endereço de IP 192.168.1.3, enquanto o PC-B teria endereço de IP 192.168.1.99.

A imagem 02 mostra a correta configuração dos switches, contemplando a criação das VLANs e sua respectiva atribuição às interfaces.

<div align="center"><figure>
    <img src="./0-aux/img02.png" alt="img02"><br>
    <figcaption>Imagem 02.</figcaption>
</figure></div><br>

<a name="item02"><h4>2. Parte 2: Configurar e verificar dois servidores DHCPv4 em R1</h4></a>[Back to summary](#item00)

Na Parte 2, você configurará e verificará um Servidor DHCPv4 no R1. O servidor DHCPv4 servirá duas sub-redes, Sub-rede A e Sub-rede C. 

<a name="item02.01"><h4>2.1 Etapa 1: Configure R1 com pools DHCPv4 para as duas sub-redes suportadas. Somente o Pool DHCP para a sub-rede A é fornecido abaixo</h4></a>[Back to summary](#item00)

- a. Exclua os primeiros cinco endereços utilizáveis de cada pool de endereços.
  - `cisco` -> `enable` -> `class` -> `configure terminal`.
  - `ip dhcp excluded-address 192.168.1.1 192.168.1.5`.
  - `ip dhcp excluded-address 192.168.1.97 192.168.1.101`.
- b. Crie o pool DHCP (Use um nome exclusivo para cada pool).
  - `ip dhcp pool R1_Client_LAN`.
- c. Especifique a rede que este servidor DHCP está suportando.
  - `network 192.168.1.0 255.255.255.192`.
- d. Configure o nome de domínio como ccna-lab.com
  - `domain-name ccna-lab.com`.
- e. Configure o gateway padrão apropriado para cada pool DHCP.
  - `default-router 192.168.1.1`.
- f. Configure o tempo de concessão para 2 dias 12 horas e 30 minutos.
  - `lease 2 12 30 (Nâo funciona)` -> `exit`.
- g. Em seguida, configure o segundo Pool DHCPv4 usando o nome do pool R2_Client_LAN e a rede calculada, o roteador padrão e use o mesmo nome de domínio e tempo de concessão do pool DHCP anterior.
  - `ip dhcp pool R2_Client_LAN` -> `network 192.168.1.96 255.255.255.240` -> `domain-name ccna-lab.com` -> `default-router 192.168.1.97` -> `lease 2 12 30 (Nâo funciona)` -> `end`.

<a name="item02.02"><h4>2.2 Etapa 2: Salve sua configuração</h4></a>[Back to summary](#item00)

- a. Salve a configuração atual no arquivo de configuração inicial.
  - `copy running-config startup-config`.

<a name="item02.03"><h4>2.3 Etapa 3: Verifique a configuração do servidor DHCPv4</h4></a>[Back to summary](#item00)

- a. Execute o comando show ip dhcp pool para examinar os detalhes do pool.
  - `show ip dhcp pool`.
- b. Execute o comando show ip dhcp bindings para examinar atribuições de endereço DHCP estabelecidas
  - `show ip dhcp bindings`.
- c. Execute o comando show ip dhcp server statistics para examinar mensagens DHCP.
  - `show ip dhcp server statistics`.

A imagem 03 evidencia que o servidor DHCP foi configurado no roteador R1, contemplando dois pools de endereçamento distintos.

<div align="center"><figure>
    <img src="./0-aux/img03.png" alt="img03"><br>
    <figcaption>Imagem 03.</figcaption>
</figure></div><br>

<a name="item02.04"><h4>2.4 Etapa 4: Tentativa de adquirir um endereço IP do DHCP no PC-A</h4></a>[Back to summary](#item00)

- a. Abra um prompt de comando no PC-A e emita o comando ipconfig /renew.
  - `ipconfig /renew`.
- b. Quando o processo de renovação estiver concluído, execute o comando ipconfig para exibir as novas informações de IP.
  - `ipconfig`.
- c. Teste a conectividade por ping do endereço IP da interface G0/0/1 do R1.
  - `ping 192.168.1.1`.

A imagem 04 mostra que o PC-A obteve seu endereço IP dinamicamente via DHCP, apresentando plena conectividade com o respectivo gateway.

<div align="center"><figure>
    <img src="./0-aux/img04.png" alt="img04"><br>
    <figcaption>Imagem 04.</figcaption>
</figure></div><br>

<a name="item03"><h4>3. Parte 3: Configurar e verificar um reencaminhamento DHCP no R2</h4></a>[Back to summary](#item00)

Na Parte 3, você configurará o R2 para retransmitir solicitações DHCP da rede local na interface G0/0/1 para o servidor DHCP (R1).

<a name="item03.01"><h4>3.1 Etapa 1: Configurar o R2 como um agente de retransmissão DHCP para a LAN no G0/0/1</h4></a>[Back to summary](#item00)

- a. Configure o comando ip helper-address no G0/0/1 especificando o endereço IP G0/0/0 do R1.
  - `cisco` -> `enable` -> `class` -> `configure terminal`.
  - `interface g0/0/1` -> `ip helper-address 10.0.0.1` -> `end`.
- b. Salve sua configuração.
  - `copy running-config startup-config`.

<a name="item03.02"><h4>3.2 Etapa 2: Tentativa de adquirir um endereço IP do DHCP no PC-B</h4></a>[Back to summary](#item00)

- a. Abra um prompt de comando no PC-B e emita o comando ipconfig /renew.
  - `ipconfig /renew`.
- b. Quando o processo de renovação estiver concluído, emita o comando ipconfig para visualizar as novas informações de IP.
  - `ipconfig`.
- c. Teste a conectividade por ping do endereço IP da interface G0/0/1 do R1.
  - `ping 192.168.1.1`.
- d. Execute a ligação show ip dhcp em R1 para verificar as ligações DHCP.
  - `show ip dhcp binding`.
- e. Execute as estatísticas do servidor show ip dhcp em R1 e R2 para verificar as mensagens DHCP.
  - `show ip server dhcp statistics`.

A imagem 05 exibe o roteador R2 configurado como agente de retransmissão (DHCP Relay), bem como o PC-2 obtendo seu endereço IP dinamicamente e estabelecendo conectividade com a rede.

<div align="center"><figure>
    <img src="./0-aux/img05.png" alt="img05"><br>
    <figcaption>Imagem 05.</figcaption>
</figure></div><br>