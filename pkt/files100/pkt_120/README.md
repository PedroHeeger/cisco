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

- a. Configure o HSRP na interface LAN G0/1 do R1.
  - `interface g0/1`.
- b. Especifique o número da versão do protocolo HSRP. A versão mais recente é a versão 2. Observação: Standby versão 1 suporta apenas endereçamento IPv4.
  - `standby version 2`.
- c. Configure o endereço IP do gateway padrão virtual. Esse endereço deve ser configurado em qualquer host que exija os serviços do gateway padrão. Ele substitui o endereço da interface física do roteador que foi configurado anteriormente nos hosts.
- c. Várias instâncias de HSRP podem ser configuradas em um roteador. Você deve especificar o número do grupo HSRP para identificar a interface virtual entre roteadores em um grupo HSRP. Esse número deve ser consistente entre os roteadores no grupo. O número do grupo para esta configuração é 1.
  - `standby 1 ip 192.168.1.254`.
- d. Designe o roteador ativo para o grupo HSRP. É o roteador que será usado como dispositivo gateway, a menos que ele falhe ou o caminho para ele se torne inativo ou inutilizável. Especifique a prioridade da interface do roteador. O valor padrão é 100. Um valor maior determinará qual roteador é o roteador ativo. Se as prioridades dos roteadores no grupo HSRP forem as mesmas, o roteador com o endereço IP configurado mais alto se tornará o roteador ativo.
  - `standby 1 priority 150`.
- d. O R1 funcionará como o roteador ativo e o tráfego das duas LANs o usará como gateway padrão.
- e. Se for desejável que o roteador ativo retome essa função quando ficar disponível novamente, configure-a para antecipar o serviço do roteador em espera. O roteador ativo assumirá a função de gateway quando ele se tornar operacional novamente.
  - `standby 1 preempt`.
- e. Qual será a prioridade de HSRP do R3 quando ele for adicionado ao grupo HSRP 1?
  - 

<a name="item02.02"><h4>2.2 Etapa 2: Configure o HSRP em R3.</h4></a>[Back to summary](#item00)

Configure o R3 como o roteador em espera. 

- a. Configure a interface R3 conectada à LAN 2.
  - 
- b. Repita apenas as etapas 1b e 1c acima.
  - 

<a name="item02.03"><h4>2.3 Etapa 3: Verifique a configuração HSRP</h4></a>[Back to summary](#item00)

- a. Verifique o HSRP, emitindo o comando show standby em R1 e R3. Verifique os valores da função HSRP, grupo, endereço IP virtual do gateway, preempção e prioridade. Observe que o HSRP também identifica os endereços IP do roteador ativo e em espera para o grupo.
  - `show standby`.
- a. Usando a saída mostrada acima, responda as seguintes perguntas: Qual é o roteador ativo?
  - 
- a. Qual é o endereço MAC do endereço IP virtual?
  - 
- a. Qual é o endereço IP e a prioridade do roteador em standby?
  - 
- b. Use o comando show standby brief em R1 e R3 para exibir um resumo do status do HSRP. A saída de exemplo é exibida abaixo.
  - `show standby brief`.
- c. Altere o endereço do gateway padrão para PC-A, PC-C, S1 e S3. Qual endereço você deve usar?
  - 
- c.Verifique as novas configurações. Emita um ping de PC-A e PC-C para o servidor Web. Os pings foram bem-sucedidos?
  - 


A imagem 03 demonstra o envio bem-sucedido de um e-mail do PC 1-1 para o PC 2-3, após a configuração de suas respectivas contas de e-mail nos dispositivos e o cadastramento dos mesmos usuários no servidor de e-mail.

<div align="center"><figure>
    <img src="./0-aux/img03.png" alt="img03"><br>
    <figcaption>Imagem 03.</figcaption>
</figure></div><br>

<a name="item03"><h4>3. Parte 3: Observar Operação HSRP</h4></a>[Back to summary](#item00)

<a name="item03.01"><h4>3.1 Etapa 1: Tornar o roteador ativo indisponível.</h4></a>[Back to summary](#item00)

- a. Abra um prompt de comando no PC-B e digite o comando tracert 209.165.200.226. 
  - `tracert 209.165.200.226`.
- a. O caminho é diferente do caminho usado antes da configuração do HSRP?
  - 

<a name="item03.02"><h4>3.2 Etapa 2: Quebre o link para R1.</h4></a>[Back to summary](#item00)

- a. Selecione a ferramenta de exclusão na barra de ferramentas Rastreador de Pacotes e exclua o cabo que conecta R1 a S1.
- b. Retorne imediatamente ao PC-B e execute o comando tracert 209.165.200.226 novamente. Observe a saída do comando até que o comando conclua a execução. Talvez seja necessário repetir o rastreamento para ver o caminho completo. 
  - `tracert 209.165.200.226`.
- b. Qual é a diferença entre os vestígios anteriores?
  - 
- b. O HSRP passa por um processo para determinar qual roteador deve assumir quando o roteador ativo se torna indisponível. Esse processo leva tempo. Quando o processo estiver concluído, o roteador de espera R3 fica ativo e é usado como gateway padrão para hosts na LAN 1 e LAN 2.

<a name="item03.03"><h4>3.3 Etapa 3: Restaure o link para R1.</h4></a>[Back to summary](#item00)

- a. Reconecte R1 a S1 com um cabo direto de cobre.
- b. Execute a trace from PC-B to the Web Server. Talvez seja necessário repetir o rastreamento para ver o caminho completo. 
  - `tracert 209.165.200.226`.
- b. Qual caminho é usado para alcançar o Servidor Web?
  - 
- b. Se o comando preempt não foi configurado para o grupo HSRP em R1, os resultados teriam sido os mesmos?
  - 


A imagem 04 apresenta os quatro usuários cadastrados no servidor FTP, juntamente com suas respectivas permissões de acesso, além da relação de arquivos armazenados no servidor. Ao lado, são exibidas duas conexões remotas realizadas por usuários distintos: o usuário sukyi, acessando por meio do Net-Admin, com permissões completas, realizou o envio de um novo arquivo ao servidor; já o usuário malia, acessando pelo HQ-Laptop-1, não possuía permissão de exclusão, motivo pelo qual não conseguiu remover o arquivo, sendo capaz apenas de renomeá-lo.

<div align="center"><figure>
    <img src="./0-aux/img04.png" alt="img04"><br>
    <figcaption>Imagem 04.</figcaption>
</figure></div><br>