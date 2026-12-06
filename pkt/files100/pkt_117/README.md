# Packet Tracer - Configurar DHCPv4   <img src="./0-aux/logo_course.png" alt="pkt_117" width="auto" height="45">

### Cisco: <a href="../../../">cisco   <img src="https://github.com/PedroHeeger/my_tech_journey/blob/main/platforms/img/cisco.png" alt="cisco" width="auto" height="25"></a>
### Cisco Networking Academy: cna   <img src="https://github.com/PedroHeeger/my_tech_journey/blob/main/platforms/img/cna.png" alt="cna" width="auto" height="25"></a>
### Training Category: <a href="../../../pkt/">pkt</a>
### Software/Subject: iot   <img src="https://github.com/PedroHeeger/main/blob/main/0-aux/logos/content/iot.jpg" alt="iot" width="auto" height="25"></a>
### Course: <a href="./">pkt_117 (Packet Tracer - Configurar DHCPv4)   <img src="./0-aux/logo_course.png" alt="pkt_117" width="auto" height="25"></a>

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

1. <a href="#item01">Parte 1: Configure um roteador como servidor DHCP</a><br>
  1.1 <a href="#item01.01">Etapa 1: Configure os endereços IPv4 excluídos.</a><br>
  1.2 <a href="#item01.02">Etapa 2: Crie um pool DHCP em R2 para a LAN de R1.</a><br>
  1.3 <a href="#item01.03">Etapa 3: Crie um pool DHCP em R2 para a LAN de R3.</a><br>
2. <a href="#item02">Parte 2: Configurar a retransmissão DHCP</a><br>
  2.1 <a href="#item02.01">Etapa 1: Configure R1 e R3 como um agente de retransmissão DHCP.</a><br>
  2.2 <a href="#item02.02">Etapa 2: Configure hosts para receber informações de endereçamento IP do DHCP.</a><br>
3. <a href="#item03">Parte 3: Configurar um roteador como um cliente DHCP</a><br>
4. <a href="#item04">Parte 4: Verificar o DHCP e a conectividade</a><br>
  4.1 <a href="#item04.01">Etapa 1: Verificar associações DHCP.</a><br>
  4.2 <a href="#item04.02">Etapa 2: Verifique as configurações.</a><br>

---

### Objective:
O objetivo desta atividade foi configurar um roteador como servidor DHCP para duas outras redes e configurá-lo como cliente DHCP do ISP.

### Folder Structure:
- [README.md](./README.md): Este documento de README, escrito em **Markdown**, com o conteúdo desta atividade.
- [0-aux](./0-aux/): Pasta auxiliar com imagens utilizadas na construção dos arquivos de README desse curso.

### Development:

<a name="item01"><h4>1. Parte 1: Configure um roteador como servidor DHCP</h4></a>[Back to summary](#item00)

A imagem 01 mostra a topologia inicial.

<div align="center"><figure>
    <img src="./0-aux/img01.png" alt="img01"><br>
    <figcaption>Imagem 01.</figcaption>
</figure></div><br>

<a name="item01.01"><h4>1.1 Etapa 1: Configure os endereços IPv4 excluídos.</h4></a>[Back to summary](#item00)

Os endereços que foram atribuídos estaticamente a dispositivos nas redes que usarão DHCP devem ser excluídos dos pools DHCP. Isso evita erros associados a endereços IP duplicados. Neste caso, os endereços IP das interfaces LAN R1 e R3 devem ser excluídos do DHCP. Além disso, nove outros endereços são excluídos para atribuição estática a outros dispositivos, tais como servidores e interfaces de gerenciamento de dispositivos.

- a. Configure o R2 para excluir os 10 primeiros endereços da LAN R1.
  - `enable` -> `configure terminal` -> `ip dhcp excluded-address 192.168.10.1 192.168.10.10`.
- b. Configure o R2 para excluir os 10 primeiros endereços da LAN R3.
  - `ip dhcp excluded-address 192.168.30.1 192.168.30.10`.

<a name="item01.02"><h4>1.2 Etapa 2: Crie um pool DHCP em R2 para a LAN de R1.</h4></a>[Back to summary](#item00)

- a. Crie um pool DHCP chamado R1-LAN (diferencia maiúsculas e minúsculas).
  - `ip dhcp pool R1-LAN`.
- b. Configure o DHCP pool para incluir o endereço de rede, o gateway padrão e o endereço IP do servidor DNS.
  - `network 192.168.10.0 255.255.255.0` -> `default-router 192.168.10.1` -> `dns-server 192.168.20.254`.

<a name="item01.03"><h4>1.3 Etapa 3: Crie um pool DHCP em R2 para a LAN de R3.</h4></a>[Back to summary](#item00)

- a. Crie um pool DHCP chamado R3-LAN (diferencia maiúsculas e minúsculas).
  - `ip dhcp pool R3-LAN`.
- b. Configure o DHCP pool para incluir o endereço de rede, o gateway padrão e o endereço IP do servidor DNS Consulte a Tabela de Endereçamento.
  - `network 192.168.30.0 255.255.255.0` -> `default-router 192.168.30.1` -> `dns-server 192.168.20.254`.

A imagem 02 apresenta os dois pools de DHCP configurados no roteador R2 para atender às respectivas redes.

<div align="center"><figure>
    <img src="./0-aux/img02.png" alt="img02"><br>
    <figcaption>Imagem 02.</figcaption>
</figure></div><br>

<a name="item02"><h4>2. Parte 2: Configurar a retransmissão DHCP</h4></a>[Back to summary](#item00)

<a name="item02.01"><h4>2.1 Etapa 1: Configure R1 e R3 como um agente de retransmissão DHCP.</h4></a>[Back to summary](#item00)

Para que os clientes DHCP obtenham um endereço de um servidor em um segmento de LAN diferente, a interface à qual os clientes estão conectados deve incluir um endereço auxiliar apontando para o servidor DHCP. Nesse caso, os hosts nas LANs que estão conectadas a R1 e R3 acessarão o servidor DHCP configurado no R2. Os endereços IP das interfaces seriais R2 anexadas a R1 e R3 são usados como endereços auxiliares. O tráfego DHCP dos hosts nas LANs R1 e R3 será encaminhado para esses endereços e processado pelo servidor DHCP configurado no R2.

- a. Configure o endereço auxiliar para a interface LAN em R1. 
  - `interface g0/0` -> `ip helper-address 10.1.1.2`. 
- b. Configure o endereço auxiliar para a interface LAN no R3. 
  - `interface g0/0` -> `ip helper-address 10.2.2.2`. 

<a name="item02.02"><h4>2.2 Etapa 2: Configure hosts para receber informações de endereçamento IP do DHCP.</h4></a>[Back to summary](#item00)

- a. Configure os hosts PC1 e PC2 para receber seus endereços IP de um servidor DHCP.
- b. Verifique se os hosts receberam seus endereços dos pools DHCP corretos.

A imagem 03 comprova que os dois PCs receberam seus endereços IP do servidor DHCP configurado no roteador R2, distribuídos pelas respectivas interfaces.

<div align="center"><figure>
    <img src="./0-aux/img03.png" alt="img03"><br>
    <figcaption>Imagem 03.</figcaption>
</figure></div><br>

<a name="item03"><h4>3. Parte 3: Configurar um roteador como um cliente DHCP</h4></a>[Back to summary](#item00)

Assim como um PC é capaz de receber um endereço IPv4 de um servidor, uma interface de roteador tem a capacidade de fazer o mesmo. O Roteador R2 precisa ser configurado para receber endereçamento do ISP. 

- a. Configure a interface Gigabit Ethernet 0/1 no R2 para receber o endereçamento IP do DHCP e ativar a interface. Observação: Use o recurso Fast Forward Time do Tracer de Pacotes para acelerar o processo. 
  - `interface g0/1` -> `ip address dhcp` -> `no shutdown` -> `end`.
- b. Use o comando show ip interface brief para verificar se R2 recebeu um endereço IP de DHCP.
  - `show ip interface brief`.

A imagem 04 demonstra que a interface do roteador R2 recebeu um endereço IP via DHCP fornecido pelo ISP.

<div align="center"><figure>
    <img src="./0-aux/img04.png" alt="img04"><br>
    <figcaption>Imagem 04.</figcaption>
</figure></div><br>

<a name="item04"><h4>4. Parte 4: Verificar o DHCP e a conectividade</h4></a>[Back to summary](#item00)

<a name="item04.01"><h4>4.1 Etapa 1: Verificar associações DHCP.</h4></a>[Back to summary](#item00)

- a. Verificar associações DHCP.
  - `show ip dhcp binding`.

<a name="item04.02"><h4>4.2 Etapa 2: Verifique as configurações.</h4></a>[Back to summary](#item00)

- a. Verifique se o PC1 e o PC2 agora podem fazer ping entre eles e para todos os outros dispositivos.
  - PC1 -> PC2: `ping 192.168.30.11`.
  - PC1 -> DNS Server: `ping 192.168.20.254`.
  - PC1 -> R2-S0/0/1: `ping 10.2.2.2`.
  - PC2 -> DNS Server: `ping 192.168.20.254`.
  - PC2 -> R2-S0/0/0: `ping 10.1.1.2`.
  - R2 -> ISP Gateway: `ping 209`.

A imagem 05 evidencia que todos os dispositivos conseguiram se comunicar entre si.

<div align="center"><figure>
    <img src="./0-aux/img05.png" alt="img05"><br>
    <figcaption>Imagem 05.</figcaption>
</figure></div><br>