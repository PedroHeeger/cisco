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



<a name="item01.01"><h4>1.1 Etapa 1: Instale os cabos da rede conforme mostrado na topologia.</h4></a>[Back to summary](#item00)



<a name="item01.02"><h4>1.2 Etapa 2: Defina as configurações básicas de cada switch. (Opcional)</h4></a>[Back to summary](#item00)




<a name="item01.03"><h4>1.3 Etapa 3: Defina as configurações básicas de cada Roteador.</h4></a>[Back to summary](#item00)






<a name="item01.04"><h4>1.4 Etapa 4: Configurar interfaces e roteamento para ambos os roteadores.</h4></a>[Back to summary](#item00)


A imagem 01 apresenta os dispositivos intermediários com suas configurações básicas realizadas, além dos hosts com o respectivo endereçamento IP configurado.

<div align="center"><figure>
    <img src="./0-aux/img01.png" alt="img01"><br>
    <figcaption>Imagem 01.</figcaption>
</figure></div><br>

<a name="item02"><h4>2. Parte 2: Verificar a atribuição de endereço SLAAC a partir de R1</h4></a>[Back to summary](#item00)







A imagem 02 exibe as VLANs criadas e atribuídas às respectivas portas em cada switch.

<div align="center"><figure>
    <img src="./0-aux/img02.png" alt="img02"><br>
    <figcaption>Imagem 02.</figcaption>
</figure></div><br>

<a name="item03"><h4>3. Parte 3: Configurar e verificar um servidor DHCPv6 sem estado no R1</h4></a>[Back to summary](#item00)



<a name="item03.01"><h4>3.1 Etapa 1: Examine a configuração do PC-A com mais detalhes.</h4></a>[Back to summary](#item00)



<a name="item03.02"><h4>3.2 Etapa 2: Configure o R1 para fornecer DHCPv6 sem estado para PC-A.</h4></a>[Back to summary](#item00)


A imagem 03 evidencia as interfaces F0/1 e F0/5 do S1 e a interface F0/1 do S2 configuradas como trunk, com as respectivas VLANs permitidas e a VLAN nativa definida. A interface F0/5, entretanto, ainda não aparece como ativa, pois a interface correspondente no roteador está desativada.

<div align="center"><figure>
    <img src="./0-aux/img03.png" alt="img03"><br>
    <figcaption>Imagem 03.</figcaption>
</figure></div><br>

<a name="item04"><h4>4. Parte 4: Configurar e verificar um servidor DHCPv6 com estado no R1</h4></a>[Back to summary](#item00)



A imagem 04 exibe as subinterfaces configuradas no roteador, cada uma com seu respectivo endereço IP, permitindo o roteamento entre as diferentes VLANs. Além disso, a interface F0/5 do switch S1 passa a ser exibida como trunk, após a ativação da interface correspondente na outra extremidade do enlace, no roteador.

<div align="center"><figure>
    <img src="./0-aux/img04.png" alt="img04"><br>
    <figcaption>Imagem 04.</figcaption>
</figure></div><br>

<a name="item05"><h4>5. Parte 5: Configurar e verificar um reencaminhamento DHCPv6 no R2</h4></a>[Back to summary](#item00)

<a name="item05.01"><h4>5.1 Etapa 1: Ligue o PC-B e examine o endereço SLAAC que ele gera.</h4></a>[Back to summary](#item00)



<a name="item05.02"><h4>5.2 Etapa 2: Configure o R2 como um agente de retransmissão DHCP para a LAN no G0/0/1.</h4></a>[Back to summary](#item00)





<a name="item05.03"><h4>5.3 Etapa 3: Tente adquirir um endereço IPv6 do DHCPv6 no PC-B.</h4></a>[Back to summary](#item00)



A imagem 05 comprova que todos os testes de conectividade foram realizados com sucesso, além de apresentar o caminho percorrido pelo PC-B até o PC-A, evidenciando cada salto realizado.

<div align="center"><figure>
    <img src="./0-aux/img05.png" alt="img05"><br>
    <figcaption>Imagem 05.</figcaption>
</figure></div><br>