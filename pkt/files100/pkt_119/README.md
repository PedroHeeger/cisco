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
O objetivo desta atividade foi implementar uma pequena rede do zero, realizando as configurações básicas dos dispositivos de rede e o endereçamento IP dos hosts, além de criar e atribuir VLANs às respectivas portas. Também foram configurados os enlaces trunk entre os dispositivos de rede e o roteamento entre VLANs por meio da criação e configuração de subinterfaces no roteador, permitindo a comunicação entre dispositivos de VLANs distintas.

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
  - `enable` -> `configure terminal` -> `hostname S1`.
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
- h. Desative todas as portas não utilizadas
  - `interface range f0/1-24,g0/1-2` -> `shutdown` -> `exit`.
- i. Salve a configuração atual no arquivo de configuração inicial.
  - `copy running-config startup-config`.

<a name="item01.03"><h4>1.3 Etapa 3: Defina as configurações básicas de cada Roteador.</h4></a>[Back to summary](#item00)

- a. Atribua um nome de dispositivo ao roteador.
  - `enable` -> `configure terminal` -> `hostname R1`.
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
- h. Ativar o roteamento IPv6.
  - `ipv6 unicast-routing`.
- i. Salve a configuração atual no arquivo de configuração inicial.
  - `copy running-config startup-config`.

<a name="item01.04"><h4>1.4 Etapa 4: Configurar interfaces e roteamento para ambos os roteadores.</h4></a>[Back to summary](#item00)

- a. Configure as interfaces G0/0/0 e G0/0/1 em R1 e R2 com os endereços IPv6 especificados na tabela acima.
  - `interface g0/0/0` -> `ipv6 address `.
  - `interface g0/0/1` -> `ipv6 address `.
- b. Configure uma rota padrão em cada roteador apontado para o endereço IP de G0/0/0 no outro roteador.
- c. Verifique se o roteamento está funcionando fazendo ping ping ao endereço G0/0/1 do R2 a partir de R1.
- d. Salve a configuração atual no arquivo de configuração inicial. 


A imagem 01 apresenta os dispositivos intermediários com suas configurações básicas realizadas, além dos hosts com o respectivo endereçamento IP configurado.

<div align="center"><figure>
    <img src="./0-aux/img01.png" alt="img01"><br>
    <figcaption>Imagem 01.</figcaption>
</figure></div><br>

<a name="item02"><h4>2. Parte 2: Verificar a atribuição de endereço SLAAC a partir de R1</h4></a>[Back to summary](#item00)

Na Parte 2, você verificará se o Host PC-A recebe um endereço IPv6 usando o método SLAAC. 

- a. Ligue o PC-A e verifique se a NIC está configurada para a configuração automática do IPv6. Depois de alguns momentos, os resultados do comando ipconfig devem mostrar que o PC-A atribuiu a si mesmo um endereço da rede 2001:db 8:1::/64.
  - `ipconfig`.
- b. De onde veio a parte do host-id do endereço?





A imagem 02 exibe as VLANs criadas e atribuídas às respectivas portas em cada switch.

<div align="center"><figure>
    <img src="./0-aux/img02.png" alt="img02"><br>
    <figcaption>Imagem 02.</figcaption>
</figure></div><br>

<a name="item03"><h4>3. Parte 3: Configurar e verificar um servidor DHCPv6 sem estado no R1</h4></a>[Back to summary](#item00)

Na Parte 3, você configurará e verificará um servidor DHCP sem estado no R1. O objetivo é fornecer PC-A com informações de servidor DNS e domínio.

<a name="item03.01"><h4>3.1 Etapa 1: Examine a configuração do PC-A com mais detalhes.</h4></a>[Back to summary](#item00)

- a. Execute o comando ipconfig /all no PC-A e dê uma olhada na saída.
  - `ipconfig /all`.
- b. Observe que não há nenhum sufixo DNS primário. Observe também que os endereços de servidor DNS fornecidos são endereços de “local anycast”, e não endereços unicast, como seria esperado.

<a name="item03.02"><h4>3.2 Etapa 2: Configure o R1 para fornecer DHCPv6 sem estado para PC-A.</h4></a>[Back to summary](#item00)

- Crie um pool DHCP IPv6 no R1 chamado R1-STATESS. Como parte desse pool, atribua o endereço do servidor DNS como 2001:db8:acad: :1 e o nome de domínio como stateless.com. 
  - `ipv6 dhcp pool R1-STATELESS` -> `dns-server 2001:db8:acad::254` -> `domain-name Stateless.com`.
- b. Configure a interface G0/0/1 em R1 para fornecer o sinalizador de configuração OTHERE para a LAN R1 e especifique o pool DHCP que você acabou de criar como o recurso DHCP para esta interface.
  - `interface g0/0/1` -> `ipv6 nd other-config-flag` -> `ipv6 dhcp servidor R1-STATELS`.
- c. Salve a configuração atual no arquivo de configuração inicial. 
  - `copy running-config startup-config`.
- d. Reinicie o PC-A.
  - `a`.
- e. Examine a saída do ipconfig /all e observe as alterações.
  - `ipconfig /all`.
- f. Teste a conectividade fazendo ping no endereço IP da interface G0/0/1 do R2.
  - `ping `.

A imagem 03 evidencia as interfaces F0/1 e F0/5 do S1 e a interface F0/1 do S2 configuradas como trunk, com as respectivas VLANs permitidas e a VLAN nativa definida. A interface F0/5, entretanto, ainda não aparece como ativa, pois a interface correspondente no roteador está desativada.

<div align="center"><figure>
    <img src="./0-aux/img03.png" alt="img03"><br>
    <figcaption>Imagem 03.</figcaption>
</figure></div><br>

<a name="item04"><h4>4. Parte 4: Configurar e verificar um servidor DHCPv6 com estado no R1</h4></a>[Back to summary](#item00)

Na Parte 4, você configurará o R1 para responder às solicitações DHCPv6 da LAN no R2.

- a. Crie um pool DHCPv6 em R1 para a rede 2001:db8:acad:3:aaaa: :/80. Isso fornecerá endereços para a LAN conectada à interface G0/0/1 no R2. Como parte do pool, defina o servidor DNS para 2001:db8:acad: :254 e defina o nome de domínio como StateFul.com.
  - `ipv6 dhcp pool R2-STATELY` -> `address prefix 2001:db8:acad:3:aaa::/80` -> `dns-server 2001:db8:acad::254` -> `domain-name StateFul.com`.
- b. Atribua o pool DHCPv6 que você acabou de criar para interface g0/0/0 em R1.
  - `interface g0/0/0` -> `ipv6 dhcp servidor R2-STATELY`.

A imagem 04 exibe as subinterfaces configuradas no roteador, cada uma com seu respectivo endereço IP, permitindo o roteamento entre as diferentes VLANs. Além disso, a interface F0/5 do switch S1 passa a ser exibida como trunk, após a ativação da interface correspondente na outra extremidade do enlace, no roteador.

<div align="center"><figure>
    <img src="./0-aux/img04.png" alt="img04"><br>
    <figcaption>Imagem 04.</figcaption>
</figure></div><br>

<a name="item05"><h4>5. Parte 5: Configurar e verificar um reencaminhamento DHCPv6 no R2</h4></a>[Back to summary](#item00)

Na Parte 5, você configurará e verificará o reencaminhamento DHCPv6 no R2, permitindo que o PC-B receba um endereço IPv6.

<a name="item05.01"><h4>5.1 Etapa 1: Ligue o PC-B e examine o endereço SLAAC que ele gera.</h4></a>[Back to summary](#item00)

- a. Ligue o PC-B e examine o endereço SLAAC que ele gera.
  - `ipconfig /all`.
- a. Observe na saída que o prefixo usado é 2001:db8:acad:3::

<a name="item05.02"><h4>5.2 Etapa 2: Configure o R2 como um agente de retransmissão DHCP para a LAN no G0/0/1.</h4></a>[Back to summary](#item00)

- a. Configure o comando ipv6 dhcp relay na interface R2 G0/0/1, especificando o endereço de destino da interface G0/0/0 em R1. Configure também o comando managed-config-flag.
  - `interface g0/0/1` -> `ipv6 nd managed-config-flag` -> `ipv6 dhcp relay destination 2001:db8:acad:2::1 g0/0/0`.
- b. Salve sua configuração.
  - `copy running-config startup-config`.

<a name="item05.03"><h4>5.3 Etapa 3: Tente adquirir um endereço IPv6 do DHCPv6 no PC-B.</h4></a>[Back to summary](#item00)

- a. Reinicie o PC-B. 
- b. Abra um prompt de comando no PC-B e emita o comando ipconfig /all e examine a saída para ver os resultados da operação de retransmissão DHCPv6.
  - `ipconfig /all`.
- c. Teste a conectividade por ping do endereço IP da interface G0/0/1 do R1.
  - `ping `.

A imagem 05 comprova que todos os testes de conectividade foram realizados com sucesso, além de apresentar o caminho percorrido pelo PC-B até o PC-A, evidenciando cada salto realizado.

<div align="center"><figure>
    <img src="./0-aux/img05.png" alt="img05"><br>
    <figcaption>Imagem 05.</figcaption>
</figure></div><br>