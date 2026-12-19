# Packet Tracer - Configurar DHCPv6 (Lab)   <img src="./0-aux/logo_course.png" alt="pkt_119" width="auto" height="45">

### Cisco: <a href="../../../">cisco   <img src="https://github.com/PedroHeeger/my_tech_journey/blob/main/platforms/img/cisco.png" alt="cisco" width="auto" height="25"></a>
### Cisco Networking Academy: cna   <img src="https://github.com/PedroHeeger/my_tech_journey/blob/main/platforms/img/cna.png" alt="cna" width="auto" height="25"></a>
### Training Category: <a href="../../../pkt/">pkt</a>
### Software/Subject: network   <img src="https://github.com/PedroHeeger/main/blob/main/0-aux/logos/content/network.jpg" alt="network" width="auto" height="25"></a>
### Course: <a href="./">pkt_119 (Packet Tracer - Configurar DHCPv6 (Lab))   <img src="./0-aux/logo_course.png" alt="pkt_119" width="auto" height="25"></a>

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
  - ping   <img src="" alt="iputils" width="auto" height="25">

---

<h3><a name="item00">Course Strcuture:</a></h3>

1. <a href="#item01">Parte 1: criar a rede e implementar as configurações básicas do dispositivo</a><br>
  1.1 <a href="#item01.01">Etapa 1: Instale os cabos da rede conforme mostrado na topologia.</a><br>
  1.2 <a href="#item01.02">Etapa 2: Defina as configurações básicas de cada switch. (Opcional)</a><br>
  1.3 <a href="#item01.03">Etapa 3: Defina as configurações básicas de cada Roteador.</a><br>
  1.4 <a href="#item01.04">Etapa 4: Configurar interfaces e roteamento para ambos os roteadores.</a><br>
2. <a href="#item02">Parte 2: Verificar a atribuição de endereço SLAAC a partir de R1</a><br>
3. <a href="#item03">Parte 3: Configurar e verificar um servidor DHCPv6 sem estado no R1</a><br>
  3.1 <a href="#item03.01">Etapa 1: Examine a configuração do PC-A com mais detalhes.</a><br>
  3.2 <a href="#item03.02">Etapa 2: Configure o R1 para fornecer DHCPv6 sem estado para PC-A.</a><br>
4. <a href="#item04">Parte 4: Configurar e verificar um servidor DHCPv6 com estado no R1</a><br>
5. <a href="#item05">Parte 5: Configurar e verificar um reencaminhamento DHCPv6 no R2</a><br>
  5.1 <a href="#item05.01">Etapa 1: Ligue o PC-B e examine o endereço SLAAC que ele gera.</a><br>
  5.2 <a href="#item05.02">Etapa 2: Configure o R2 como um agente de retransmissão DHCP para a LAN no G0/0/1.</a><br>
  5.3 <a href="#item05.03">Etapa 3: Tente adquirir um endereço IPv6 do DHCPv6 no PC-B.</a><br>

---

### Objective:
O objetivo desta atividade foi configurar a atribuição dinâmica de endereços IPv6 nos três modos, alternando as flags da mensagem de RA: SLAAC, DHCPv6 stateless (endereço via SLAAC e DNS via DHCPv6) e DHCPv6 stateful (endereço e DNS fornecidos pelo servidor DHCPv6). Nesse último modo, também foi prevista a configuração de um agente de retransmissão (relay) para encaminhar as mensagens DHCPv6 entre os hosts de uma rede e o servidor localizado em outra rede.

### Folder Structure:
- [README.md](./README.md): Este documento de README, escrito em **Markdown**, com o conteúdo do laboratório.
- [0-aux](./0-aux/): Pasta auxiliar com imagens utilizadas na construção dos arquivos de README desse curso.

### Development:

<a name="item01"><h4>1. Parte 1: criar a rede e implementar as configurações básicas do dispositivo</h4></a>[Back to summary](#item00)

Na Parte 1, você configurará a topologia de rede e as configurações básicas nos hosts e switches do PC.

<a name="item01.01"><h4>1.1 Etapa 1: Instale os cabos da rede conforme mostrado na topologia.</h4></a>[Back to summary](#item00)

- a. Conecte os dispositivos como mostrado no diagrama da topologia e cabei-os se necessário.

<a name="item01.02"><h4>1.2 Etapa 2: Defina as configurações básicas de cada switch. (Opcional)</h4></a>[Back to summary](#item00)

- a. Atribua um nome de dispositivo ao comutador.
  - `enable` -> `configure terminal`.
  - S1: `hostname S1`.
  - S2: `hostname S2`.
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
- h. Desative todas as portas não utilizadas.
  - S1: `interface range f0/1-4,f0/7-24,g0/1-2` -> `shutdown` -> `exit`.
  - S2: `interface range f0/1-4,f0/6-17,f0/19-24,g0/1-2` -> `shutdown` -> `exit`.
- i. Salve a configuração atual no arquivo de configuração inicial.
  - `copy running-config startup-config`.

<a name="item01.03"><h4>1.3 Etapa 3: Defina as configurações básicas de cada Roteador.</h4></a>[Back to summary](#item00)

- a. Atribua um nome de dispositivo ao roteador.
  - `enable` -> `configure terminal`.
  - R1: `hostname R1`.
  - R2: `hostname R2`.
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
- h. Ativar o roteamento IPv6.
  - `ipv6 unicast-routing`.
- i. Salve a configuração atual no arquivo de configuração inicial.
  - `do copy running-config startup-config`.

<a name="item01.04"><h4>1.4 Etapa 4: Configurar interfaces e roteamento para ambos os roteadores.</h4></a>[Back to summary](#item00)

- a. Configure as interfaces G0/0/0 e G0/0/1 em R1 e R2 com os endereços IPv6 especificados na tabela acima.
  - R1: `interface g0/0/0` -> `no shutdown` -> `ipv6 address 2001:db8:acad:2::1/64` -> `ipv6 address fe80::1 link-local` -> `exit`.
  - R1: `interface g0/0/1` -> `no shutdown` -> `ipv6 address 2001:db8:acad:1::1/64` -> `ipv6 address fe80::1 link-local` -> `exit`.
  - R2: `interface g0/0/0` -> `no shutdown` -> `ipv6 address 2001:db8:acad:2::2/64` -> `ipv6 address fe80::2 link-local` -> `exit`.
  - R2: `interface g0/0/1` -> `no shutdown` -> `ipv6 address 2001:db8:acad:3::1/64` -> `ipv6 address fe80::1 link-local` -> `exit`.
- b. Configure uma rota padrão em cada roteador apontado para o endereço IP de G0/0/0 no outro roteador.
  - R1: `ipv6 route ::/0 2001:db8:acad:2::2` -> `exit`.
  - R2: `ipv6 route ::/0 2001:db8:acad:2::1` -> `exit`.
- c. Verifique se o roteamento está funcionando fazendo ping ping ao endereço G0/0/1 do R2 a partir de R1.
  - `ping 2001:db8:acad:3::1`.
- d. Salve a configuração atual no arquivo de configuração inicial. 
  - `copy running-config startup-config`.

A imagem 01 apresenta as interfaces dos quatro dispositivos de rede devidamente configuradas, bem como a comprovação da comunicação entre as redes.

<div align="center"><figure>
    <img src="./0-aux/img01.png" alt="img01"><br>
    <figcaption>Imagem 01.</figcaption>
</figure></div><br>

<a name="item02"><h4>2. Parte 2: Verificar a atribuição de endereço SLAAC a partir de R1</h4></a>[Back to summary](#item00)

Na Parte 2, você verificará se o Host PC-A recebe um endereço IPv6 usando o método SLAAC. 

- a. Ligue o PC-A e verifique se a NIC está configurada para a configuração automática do IPv6. Depois de alguns momentos, os resultados do comando ipconfig devem mostrar que o PC-A atribuiu a si mesmo um endereço da rede 2001:db8:acad:1::/64.
  - `ipconfig`.
- b. De onde veio a parte do host-id do endereço?
  - A mensagem de anúncio de roteador (RA) enviada pelo R1 instruiu o uso do SLAAC (flags A=1, O=0, M=0) e forneceu o prefixo de rede (2001:db8:acad:1::/64) e o gateway padrão (fe80::1). A partir desse aviso, o host-id (Interface ID) em si foi gerado localmente pelo próprio PC-A (de forma aleatória pelo sistema operacional ou via EUI-64 a partir do endereço MAC).

<a name="item03"><h4>3. Parte 3: Configurar e verificar um servidor DHCPv6 sem estado no R1</h4></a>[Back to summary](#item00)

Na Parte 3, você configurará e verificará um servidor DHCP sem estado no R1. O objetivo é fornecer PC-A com informações de servidor DNS e domínio.

<a name="item03.01"><h4>3.1 Etapa 1: Examine a configuração do PC-A com mais detalhes.</h4></a>[Back to summary](#item00)

- a. Execute o comando ipconfig /all no PC-A e dê uma olhada na saída.
  - `ipconfig /all`.
- b. Observe que não há nenhum sufixo DNS primário. Observe também que os endereços de servidor DNS fornecidos são endereços de “local anycast”, e não endereços unicast, como seria esperado.

A Imagem 02 mostra que o PC-A obteve o prefixo de rede e o gateway padrão por meio da mensagem de RA e configurou seu endereço IPv6 via SLAAC (com o host-id gerado localmente por EUI-64), porém sem receber sufixo nem servidor DNS.

<div align="center"><figure>
    <img src="./0-aux/img02.png" alt="img02"><br>
    <figcaption>Imagem 02.</figcaption>
</figure></div><br>

<a name="item03.02"><h4>3.2 Etapa 2: Configure o R1 para fornecer DHCPv6 sem estado para PC-A.</h4></a>[Back to summary](#item00)

- Crie um pool DHCP IPv6 no R1 chamado R1-STATELESS. Como parte desse pool, atribua o endereço do servidor DNS como 2001:db8:acad::1 e o nome de domínio como stateless.com. 
  - `ipv6 dhcp pool R1-STATELESS` -> `dns-server 2001:db8:acad::1` -> `domain-name Stateless.com` -> `exit`.
- b. Configure a interface G0/0/1 em R1 para fornecer o sinalizador de configuração OTHERE para a LAN R1 e especifique o pool DHCP que você acabou de criar como o recurso DHCP para esta interface.
  - `interface g0/0/1` -> `ipv6 nd other-config-flag` -> `ipv6 dhcp server R1-STATELESS` -> `exit`.
- c. Salve a configuração atual no arquivo de configuração inicial. 
  - `do copy running-config startup-config`.
- d. Reinicie o PC-A.
- e. Examine a saída do ipconfig /all e observe as alterações.
  - `ipconfig /all`.
- f. Teste a conectividade fazendo ping no endereço IP da interface G0/0/1 do R2.
  - `ping 2001:db8:acad:3::1`.

A imagem 03 evidencia que o PC-A passou a obter as informações de DNS por meio do servidor DHCPv6, enquanto o endereçamento IPv6 permaneceu configurado via SLAAC (caracterizando o método DHCPv6 Stateless), além de comprovar a conectividade com a rede remota.

<div align="center"><figure>
    <img src="./0-aux/img03.png" alt="img03"><br>
    <figcaption>Imagem 03.</figcaption>
</figure></div><br>

<a name="item04"><h4>4. Parte 4: Configurar e verificar um servidor DHCPv6 com estado no R1</h4></a>[Back to summary](#item00)

Na Parte 4, você configurará o R1 para responder às solicitações DHCPv6 da LAN no R2.

- a. Crie um pool DHCPv6 em R1 para a rede 2001:db8:acad:3:aaaa::/80. Isso fornecerá endereços para a LAN conectada à interface G0/0/1 no R2. Como parte do pool, defina o servidor DNS para 2001:db8:acad::254 e defina o nome de domínio como StateFul.com.
  - `ipv6 dhcp pool R2-STATEFUL` -> `address prefix 2001:db8:acad:3:aaaa::/80` -> `dns-server 2001:db8:acad::254` -> `domain-name Stateful.com` -> `exit`.
- b. Atribua o pool DHCPv6 que você acabou de criar para interface g0/0/0 em R1.
  - `interface g0/0/0` -> `ipv6 dhcp server R2-STATEFUL` -> `exit`.

A imagem 04 exibe os dois pools DHCPv6 configurados no roteador R1 para atuar como servidor sem estado (stateless) na rede local e com estado (stateful) na rede remota. Observe que, no pool stateless, o prefixo de alocação de endereços não é configurado.

<div align="center"><figure>
    <img src="./0-aux/img04.png" alt="img04"><br>
    <figcaption>Imagem 04.</figcaption>
</figure></div><br>

<a name="item05"><h4>5. Parte 5: Configurar e verificar um reencaminhamento DHCPv6 no R2</h4></a>[Back to summary](#item00)

Na Parte 5, você configurará e verificará o reencaminhamento DHCPv6 no R2, permitindo que o PC-B receba um endereço IPv6.

<a name="item05.01"><h4>5.1 Etapa 1: Ligue o PC-B e examine o endereço SLAAC que ele gera.</h4></a>[Back to summary](#item00)

- a. Ligue o PC-B e examine o endereço SLAAC que ele gera.
  - `ipconfig /all`.
- a. Observe na saída que o prefixo usado é 2001:db8:acad:3::.

<a name="item05.02"><h4>5.2 Etapa 2: Configure o R2 como um agente de retransmissão DHCP para a LAN no G0/0/1.</h4></a>[Back to summary](#item00)

- a. Configure o comando ipv6 dhcp relay na interface R2 G0/0/1, especificando o endereço de destino da interface G0/0/0 em R1. Configure também o comando managed-config-flag.
  - `interface g0/0/1` -> `ipv6 dhcp relay destination 2001:db8:acad:2::1 g0/0/0` -> `ipv6 nd managed-config-flag` -> `exit`.
- b. Salve sua configuração.
  - `do copy running-config startup-config`.

<a name="item05.03"><h4>5.3 Etapa 3: Tente adquirir um endereço IPv6 do DHCPv6 no PC-B.</h4></a>[Back to summary](#item00)

- a. Reinicie o PC-B. 
- b. Abra um prompt de comando no PC-B e emita o comando ipconfig /all e examine a saída para ver os resultados da operação de retransmissão DHCPv6.
  - `ipconfig /all`.
- c. Teste a conectividade por ping do endereço IP da interface G0/0/1 do R1.
  - `ping 2001:db8:acad:1::1`.

A imagem 05 comprova que o segundo pool criado foi direcionado à rede remota, com a configuração de um agente de retransmissão (relay) em R2 para encaminhar a comunicação DHCPv6 entre os hosts dessa rede e o servidor.

As duas últimas etapas não puderam ser concluídas com êxito, embora os comandos estejam corretos. Os roteadores Cisco 4321 e e 4331 no Packet Tracer têm uma limitação na implementação do DHCPv6 relay que impede sua configuração. Para testar o funcionamento do DHCPv6 stateful, as definições foram ajustadas na interface da rede local, substituindo o primeiro pool criado por um pool stateful e alterando as flags da mensagem de RA para que o endereçamento IPv6 passasse a ser obtido via DHCPv6 no roteador R1. Os comandos abaixo foram executados no R1 e a imagem 05 foi substituída.
  - `ipv6 dhcp pool R1-STATEFUL` -> `address prefix 2001:db8:acad:1:aaaa::/80` -> `dns-server 2001:db8:acad::1` -> `domain-name Stateful.com` -> `exit`.
  - `interface g0/0/1` -> `no ipv6 nd other-config-flag` -> `no ipv6 dhcp server R1-STATELES` -> `ipv6 nd managed-config-flag` -> `ipv6 dhcp server R1-STATEFUL` -> `exit`.
  - `end` -> `copy running-config startup-config` -> `reload`.

<div align="center"><figure>
    <img src="./0-aux/img05.png" alt="img05"><br>
    <figcaption>Imagem 05.</figcaption>
</figure></div><br>