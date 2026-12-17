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
O objetivo desta atividade foi realizar o acesso local a dispositivos Cisco (Switch e Roteador) através de uma conexão via porta Console. A prática envolveu o cabeamento físico e o uso de um emulador de terminal para estabelecer a comunicação entre a estação de trabalho e o hardware. Após o acesso, foram executados procedimentos de inspeção de parâmetros do sistema e a configuração manual do relógio interno (clock), consolidando o entendimento sobre o acesso de gerenciamento inicial "out-of-band".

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

<a name="item01.01"><h4>1.1 Etapa 1: Explore o layout físico dos data centers.</h4></a>[Back to summary](#item00)



<a name="item01.02"><h4>1.2 Etapa 2: Explore as convenções de nomeação e endereçamento no Data Center 1 e no Data Center 2.</h4></a>[Back to summary](#item00)





<a name="item01.03"><h4>1.3 Etapa 3: Explore a tecnologia redundante da camada 2 do data center.</h4></a>[Back to summary](#item00)






<a name="item01.04"><h4>1.4 Etapa 4: Explore a tecnologia redundante da camada 3 do data center.</h4></a>[Back to summary](#item00)





A imagem 02 exibe a conclusão da Parte 1.

<div align="center"><figure>
    <img src="./0-aux/img02.png" alt="img02"><br>
    <figcaption>Imagem 02.</figcaption>
</figure></div><br>

<a name="item02"><h4>2. Parte 2: Criar um plano para expandir o data center atual</h4></a>[Back to summary](#item00)

<a name="item02.01"><h4>2.1 Etapa 1: Determine quais equipamentos são necessários para adicionar um novo rack de equipamentos ao Data Center 1 e ao Data Center 2.</h4></a>[Back to summary](#item00)








A imagem 03 exibe a conclusão da Parte 2.

<div align="center"><figure>
    <img src="./0-aux/img03.png" alt="img03"><br>
    <figcaption>Imagem 03.</figcaption>
</figure></div><br>

<a name="item03"><h4>3. Parte 3: Configurar os dispositivos do data center para expandir a capacidade</h4></a>[Back to summary](#item00)

<a name="item03.01"><h4>3.1 Etapa 1: Instale o equipamento necessário em Rack_5</h4></a>[Back to summary](#item00)




<a name="item03.02"><h4>3.2 Etapa 2: Configurar o endereçamento IP para os servidores em Rack_5.</h4></a>[Back to summary](#item00)





<a name="item03.03"><h4>3.3 Etapa 3: Configurar o nome de exibição e o nome de host para os switches em Rack_5.</h4></a>[Back to summary](#item00)





<a name="item03.04"><h4>3.4 Etapa 4: Conecte os cabos para o equipamento Rack 5.</h4></a>[Back to summary](#item00)



<a name="item03.05"><h4>3.5 Etapa 5: Configurar o LACP entre o Switch mestre DC1 A e o Switch A do Rack 5 DC1.</h4></a>[Back to summary](#item00)


<a name="item03.06"><h4>3.6 Etapa 6: Repita o acima para agregar as portas apropriadas entre DC1R5_SwitchB e DC1_MasterSwitchB.</h4></a>[Back to summary](#item00)



<a name="item03.07"><h4>3.7 Etapa 7: Verifique se as portas foram agregadas.</h4></a>[Back to summary](#item00)



A imagem 04 exibe a conclusão da Parte 3.

<div align="center"><figure>
    <img src="./0-aux/img04.png" alt="img04"><br>
    <figcaption>Imagem 04.</figcaption>
</figure></div><br>

<a name="item04"><h4>4. Perguntas para reflexão</h4></a>[Back to summary](#item00)









