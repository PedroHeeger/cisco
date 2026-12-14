# Packet Tracer - Guia de configuração do HSRP   <img src="./0-aux/logo_course.png" alt="pkt_120" width="auto" height="45">

### Cisco: <a href="../../../">cisco   <img src="https://github.com/PedroHeeger/my_tech_journey/blob/main/platforms/img/cisco.png" alt="cisco" width="auto" height="25"></a>
### Cisco Networking Academy: cna   <img src="https://github.com/PedroHeeger/my_tech_journey/blob/main/platforms/img/cna.png" alt="cna" width="auto" height="25"></a>
### Training Category: <a href="../../../pkt/">pkt</a>
### Software/Subject: network   <img src="https://github.com/PedroHeeger/main/blob/main/0-aux/logos/content/network.jpg" alt="network" width="auto" height="25"></a>
### Course: <a href="./">pkt_120 (Packet Tracer - Guia de configuração do HSRP)   <img src="./0-aux/logo_course.png" alt="pkt_120" width="auto" height="25"></a>

---

### Theme:
- Network

### Used Tools:
- Operating System (OS): 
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

---

<h3><a name="item00">Course Strcuture:</a></h3>

1. <a href="#item01">Parte 1: Verificar a conectividade</a><br>
  1.1 <a href="#item01.01">Etapa 1: Rastreie o caminho para o servidor Web do PC-A.</a><br>
  1.2 <a href="#item01.02">Etapa 2: Rastreie o caminho para o servidor Web do PC-B.</a><br>
  1.3 <a href="#item01.03">Etapa 3: Observe o comportamento de rede quando R3 se torna indisponível.</a><br>
2. <a href="#item02">Parte 2: Configurar roteadores HSRP ativos e em espera</a><br>
  2.1 <a href="#item02.01">Etapa 1: Configure o HSRP em R1.</a><br>
  2.2 <a href="#item02.02">Etapa 2: Configure o HSRP em R3.</a><br>
  2.3 <a href="#item02.03">Etapa 3: Verifique a configuração HSRP</a><br>
3. <a href="#item03">Parte 3: Observar Operação HSRP</a><br>
  3.1 <a href="#item03.01">Etapa 1: Tornar o roteador ativo indisponível.</a><br>
  3.2 <a href="#item03.02">Etapa 2: Quebre o link para R1.</a><br>
  3.3 <a href="#item03.03">Etapa 3: Restaure o link para R1.</a><br>

---

### Objective:
O objetivo desta atividade foi implementar e validar mecanismos de controle de acesso em três serviços distintos: servidor RADIUS, servidor de e-mail e servidor de arquivos (FTP). Para isso, foram criadas contas de usuários com suas respectivas credenciais de autenticação em cada servidor. Em seguida, por meio de dispositivos finais, esses usuários foram utilizados para acessar os serviços, autenticar-se e interagir com os recursos disponibilizados, respeitando as permissões configuradas para cada perfil.

### Folder Structure:
- [README.md](./README.md): Este documento de README, escrito em **Markdown**, com o conteúdo do laboratório.
- [0-aux](./0-aux/): Pasta auxiliar com imagens utilizadas na construção dos arquivos de README desse curso.

### Development:

<a name="item01"><h4>1. Parte 1: Verificar a conectividade</h4></a>[Back to summary](#item00)

A imagem 01 mostra a topologia inicial.

<div align="center"><figure>
    <img src="./0-aux/img01.png" alt="img01"><br>
    <figcaption>Imagem 01.</figcaption>
</figure></div><br>

<a name="item01.01"><h4>1.1 Etapa 1: Rastreie o caminho para o servidor Web do PC-A.</h4></a>[Back to summary](#item00)

- a. Vá para a área de trabalho do PC-A e abra um prompt de comando. 
- b. Rastreie o caminho de PC-A para o servidor Web executando o comando tracert 209.165.200.226.
  - `tracert 209.165.200.226`.
- b. Quais dispositivos estão no caminho do PC-A para o servidor Web? Use a tabela de endereçamento para determinar os nomes dos dispositivos.
  - 


<a name="item01.02"><h4>1.2 Etapa 2: Rastreie o caminho para o servidor Web do PC-B.</h4></a>[Back to summary](#item00)

- a. Repita o processo na Etapa 1 do PC-B. 
  - `tracert 209.165.200.226`.
- a. Quais dispositivos estão no caminho do PC-B para o servidor Web?

<a name="item01.03"><h4>1.3 Etapa 3: Observe o comportamento de rede quando R3 se torna indisponível.</h4></a>[Back to summary](#item00)

- a. Selecione a ferramenta de exclusão na barra de ferramentas Rastreador de pacotes e exclua o link entre R3 e S3.
- b. Abra um prompt de comando no PC-B. Execute o comando tracert com o servidor Web como destino. 
  - `tracert 209.165.200.226`.
- c. Compare a saída atual com a saída do comando da Etapa 2.
- c. Quais são os resultados?
  - 
- d. Clique no ícone Conexões no canto inferior esquerdo da janela do Packet Tracer. Localize e selecione o ícone Copper Straight-Through no palete de tipos de conexão.
- e. Clique no S3 e selecione a porta GigBitetherNet0/2. Clique em R3 e selecione a porta GigabitetherNet0/0.
- f. Depois que as luzes de link na conexão estiverem verdes, teste a conexão fazendo ping no servidor Web. O ping deve obter êxito.
  - `ping`.

A imagem 02 exibe os dois laptops conectados à rede wireless HQ-INT, utilizando suas respectivas credenciais, previamente cadastradas no servidor RADIUS, responsável pela autenticação dos dispositivos para acesso à rede.

<div align="center"><figure>
    <img src="./0-aux/img02.png" alt="img02"><br>
    <figcaption>Imagem 02.</figcaption>
</figure></div><br>

<a name="item02"><h4>2. Parte 2: Configurar roteadores HSRP ativos e em espera</h4></a>[Back to summary](#item00)

<a name="item02.01"><h4>2.1 Etapa 1: Configure o HSRP em R1.</h4></a>[Back to summary](#item00)



<a name="item02.02"><h4>2.2 Etapa 2: Configure o HSRP em R3.</h4></a>[Back to summary](#item00)


<a name="item02.03"><h4>2.3 Etapa 3: Verifique a configuração HSRP</h4></a>[Back to summary](#item00)





A imagem 03 demonstra o envio bem-sucedido de um e-mail do PC 1-1 para o PC 2-3, após a configuração de suas respectivas contas de e-mail nos dispositivos e o cadastramento dos mesmos usuários no servidor de e-mail.

<div align="center"><figure>
    <img src="./0-aux/img03.png" alt="img03"><br>
    <figcaption>Imagem 03.</figcaption>
</figure></div><br>

<a name="item03"><h4>3. Parte 3: Observar Operação HSRP</h4></a>[Back to summary](#item00)

<a name="item03.01"><h4>3.1 Etapa 1: Tornar o roteador ativo indisponível.</h4></a>[Back to summary](#item00)



<a name="item03.02"><h4>3.2 Etapa 2: Quebre o link para R1.</h4></a>[Back to summary](#item00)





<a name="item03.03"><h4>3.3 Etapa 3: Restaure o link para R1.</h4></a>[Back to summary](#item00)






A imagem 04 apresenta os quatro usuários cadastrados no servidor FTP, juntamente com suas respectivas permissões de acesso, além da relação de arquivos armazenados no servidor. Ao lado, são exibidas duas conexões remotas realizadas por usuários distintos: o usuário sukyi, acessando por meio do Net-Admin, com permissões completas, realizou o envio de um novo arquivo ao servidor; já o usuário malia, acessando pelo HQ-Laptop-1, não possuía permissão de exclusão, motivo pelo qual não conseguiu remover o arquivo, sendo capaz apenas de renomeá-lo.

<div align="center"><figure>
    <img src="./0-aux/img04.png" alt="img04"><br>
    <figcaption>Imagem 04.</figcaption>
</figure></div><br>