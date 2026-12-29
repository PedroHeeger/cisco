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
Esta atividade teve como objetivo configurar um grupo HSRP entre dois roteadores, definir o endereço IP virtual como gateway padrão dos dispositivos finais e verificar o funcionamento da redundância diante da falha e do restabelecimento de um dos enlaces.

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
  - Roteador R1 (G0/1), Roteador R2 (G0/0), I-Net (G0/1) e Servidor Web.

<a name="item01.02"><h4>1.2 Etapa 2: Rastreie o caminho para o servidor Web do PC-B.</h4></a>[Back to summary](#item00)

- a. Repita o processo na Etapa 1 do PC-B. 
  - `tracert 209.165.200.226`.
- a. Quais dispositivos estão no caminho do PC-B para o servidor Web?
  - Roteador R3 (G0/0), Roteador R2 (G0/0), I-Net (G0/1) e Servidor Web.

<a name="item01.03"><h4>1.3 Etapa 3: Observe o comportamento de rede quando R3 se torna indisponível.</h4></a>[Back to summary](#item00)

- a. Selecione a ferramenta de exclusão na barra de ferramentas Rastreador de pacotes e exclua o link entre R3 e S3.
- b. Abra um prompt de comando no PC-B. Execute o comando tracert com o servidor Web como destino. 
  - `tracert 209.165.200.226`.
- c. Compare a saída atual com a saída do comando da Etapa 2.
- c. Quais são os resultados?
  - Diferente da Etapa 2 — em que os saltos até o Servidor Web eram exibidos normalmente —, agora não há resposta ICMP e o tracert geralmente exibe Request timed out. a partir do primeiro salto. Isso acontece porque a remoção do enlace entre R3 e S3 isola o PC-B de seu gateway padrão (R3), impedindo o tráfego de chegar aos demais roteadores.
- d. Clique no ícone Conexões no canto inferior esquerdo da janela do Packet Tracer. Localize e selecione o ícone Copper Straight-Through no palete de tipos de conexão.
- e. Clique no S3 e selecione a porta GigBitetherNet0/2. Clique em R3 e selecione a porta GigabitetherNet0/0.
- f. Depois que as luzes de link na conexão estiverem verdes, teste a conexão fazendo ping no servidor Web. O ping deve obter êxito.
  - `ping 209.165.200.226`.

A imagem 02 apresenta as saídas do tracert nos dois dispositivos, evidenciando que a remoção do enlace entre S3 e R3 impede o PC-B de alcançar seu gateway padrão (R3) e as demais redes. Um ponto de atenção no rastreamento do PC-B é que o segundo salto exibiu o IP 10.1.1.2, referente à interface G0/0 de R2 — conectada fisicamente a R1, e não a R3. Esse comportamento sugere um possível roteamento assimétrico: embora o pacote de ida entre em R2 pelo enlace de R3, a resposta ICMP Time Exceeded sai provavelmente por G0/0 (via R1) em função de uma rota na tabela de roteamento de R2.

<div align="center"><figure>
    <img src="./0-aux/img02.png" alt="img02"><br>
    <figcaption>Imagem 02.</figcaption>
</figure></div><br>

<a name="item02"><h4>2. Parte 2: Configurar roteadores HSRP ativos e em espera</h4></a>[Back to summary](#item00)

<a name="item02.01"><h4>2.1 Etapa 1: Configure o HSRP em R1.</h4></a>[Back to summary](#item00)

- a. Configure o HSRP na interface LAN G0/1 do R1.
  - `enable` -> `configure terminal` -> `interface g0/1`.
- b. Especifique o número da versão do protocolo HSRP. A versão mais recente é a versão 2. Observação: Standby versão 1 suporta apenas endereçamento IPv4.
  - `standby version 2`.
- c. Configure o endereço IP do gateway padrão virtual. Esse endereço deve ser configurado em qualquer host que exija os serviços do gateway padrão. Ele substitui o endereço da interface física do roteador que foi configurado anteriormente nos hosts.
- c. Várias instâncias de HSRP podem ser configuradas em um roteador. Você deve especificar o número do grupo HSRP para identificar a interface virtual entre roteadores em um grupo HSRP. Esse número deve ser consistente entre os roteadores no grupo. O número do grupo para esta configuração é 1.
  - `standby 1 ip 192.168.1.254`.
- d. Designe o roteador ativo para o grupo HSRP. É o roteador que será usado como dispositivo gateway, a menos que ele falhe ou o caminho para ele se torne inativo ou inutilizável. Especifique a prioridade da interface do roteador. O valor padrão é 100. Um valor maior determinará qual roteador é o roteador ativo. Se as prioridades dos roteadores no grupo HSRP forem as mesmas, o roteador com o endereço IP configurado mais alto se tornará o roteador ativo.
  - `standby 1 priority 150`.
- d. O R1 funcionará como o roteador ativo e o tráfego das duas LANs o usará como gateway padrão.
- e. Se for desejável que o roteador ativo retome essa função quando ficar disponível novamente, configure-a para antecipar o serviço do roteador em espera. O roteador ativo assumirá a função de gateway quando ele se tornar operacional novamente.
  - `standby 1 preempt` -> `end`.
- e. Qual será a prioridade de HSRP do R3 quando ele for adicionado ao grupo HSRP 1?
  - Será 100, que é o valor padrão do HSRP quando nenhuma prioridade é configurada manualmente.

<a name="item02.02"><h4>2.2 Etapa 2: Configure o HSRP em R3.</h4></a>[Back to summary](#item00)

Configure o R3 como o roteador em espera. 

- a. Configure a interface R3 conectada à LAN 2.
  - `enable` -> `configure terminal` -> `interface g0/0`.
- b. Repita apenas as etapas 1b e 1c acima.
  - `standby version 2` -> `standby 1 ip 192.168.1.254` -> `end`.

<a name="item02.03"><h4>2.3 Etapa 3: Verifique a configuração HSRP</h4></a>[Back to summary](#item00)

- a. Verifique o HSRP, emitindo o comando show standby em R1 e R3. Verifique os valores da função HSRP, grupo, endereço IP virtual do gateway, preempção e prioridade. Observe que o HSRP também identifica os endereços IP do roteador ativo e em espera para o grupo.
  - `show standby`.
- a. Usando a saída mostrada acima, responda as seguintes perguntas: Qual é o roteador ativo?
  - Roteador R1.
- a. Qual é o endereço MAC do endereço IP virtual?
  - O endereço MAC virtual é o 0000.0C9F.F001.
- a. Qual é o endereço IP e a prioridade do roteador em standby?
  - O endereço IP do roteador em standby é 192.168.1.3, com prioridade 100. Já 192.168.1.254 é o endereço IP virtual do grupo HSRP 1.
- b. Use o comando show standby brief em R1 e R3 para exibir um resumo do status do HSRP. A saída de exemplo é exibida abaixo.
  - `show standby brief`.
- c. Altere o endereço do gateway padrão para PC-A, PC-C, S1 e S3.
  - PC-A e PC-C: `192.168.1.254`.
  - S1 e S3: `enable` -> `configure terminal` -> `ip default-gateway 192.168.1.254`.
- c. Qual endereço você deve usar?
  - Os dispositivos devem usar como gateway padrão o endereço IP virtual do grupo HSRP 1 (192.168.1.254).
- c.Verifique as novas configurações. Emita um ping de PC-A e PC-C para o servidor Web.
  - `ping 209.165.200.226`.
- c. Os pings foram bem-sucedidos?
  - Sim. Ambos os pings foram bem-sucedidos.

A imagem 03 evidencia a configuração correta do grupo HSRP 1 nas interfaces LAN de R1 e R3 e confirma que os dispositivos finais alcançaram o Servidor Web com sucesso.

<div align="center"><figure>
    <img src="./0-aux/img03.png" alt="img03"><br>
    <figcaption>Imagem 03.</figcaption>
</figure></div><br>

<a name="item03"><h4>3. Parte 3: Observar Operação HSRP</h4></a>[Back to summary](#item00)

<a name="item03.01"><h4>3.1 Etapa 1: Tornar o roteador ativo indisponível.</h4></a>[Back to summary](#item00)

- a. Abra um prompt de comando no PC-B e digite o comando tracert 209.165.200.226. 
  - `tracert 209.165.200.226`.
- a. O caminho é diferente do caminho usado antes da configuração do HSRP?
  - Sim. Agora o primeiro salto é R1 (G0/1), pois ele foi definido como roteador ativo do grupo HSRP 1.

<a name="item03.02"><h4>3.2 Etapa 2: Quebre o link para R1.</h4></a>[Back to summary](#item00)

- a. Selecione a ferramenta de exclusão na barra de ferramentas Rastreador de Pacotes e exclua o cabo que conecta R1 a S1.
- b. Retorne imediatamente ao PC-B e execute o comando tracert 209.165.200.226 novamente. Observe a saída do comando até que o comando conclua a execução. Talvez seja necessário repetir o rastreamento para ver o caminho completo. 
  - `tracert 209.165.200.226`.
- b. Qual é a diferença entre os vestígios anteriores?
  - O primeiro salto voltou a ser R3 (G0/0), pois, após a remoção do enlace entre R1 e S1, R3 deixou o estado de standby e assumiu como roteador ativo do grupo HSRP 1.
- b. O HSRP passa por um processo para determinar qual roteador deve assumir quando o roteador ativo se torna indisponível. Esse processo leva tempo. Quando o processo estiver concluído, o roteador de espera R3 fica ativo e é usado como gateway padrão para hosts na LAN 1 e LAN 2.

<a name="item03.03"><h4>3.3 Etapa 3: Restaure o link para R1.</h4></a>[Back to summary](#item00)

- a. Reconecte R1 a S1 com um cabo direto de cobre.
- b. Execute a trace from PC-B to the Web Server. Talvez seja necessário repetir o rastreamento para ver o caminho completo. 
  - `tracert 209.165.200.226`.
- b. Qual caminho é usado para alcançar o Servidor Web?
  - O caminho voltou a passar por R1 (G0/1), pois ele tem prioridade maior que R3 (150 contra 100) e possui preempt configurado, reassumindo como ativo do grupo HSRP 1.
- b. Se o comando preempt não foi configurado para o grupo HSRP em R1, os resultados teriam sido os mesmos?
  - Não. Sem o comando preempt em R1, ele retornaria em estado de standby, mesmo com prioridade maior (150 contra 100), e o tráfego continuaria passando por R3 (G0/0) até que R3 falhasse.

A imagem 04 mostra o rastreamento de rota do PC-B até o Servidor Web nesses três momentos, evidenciando a troca automática do roteador de primeiro salto.

<div align="center"><figure>
    <img src="./0-aux/img04.png" alt="img04"><br>
    <figcaption>Imagem 04.</figcaption>
</figure></div><br>