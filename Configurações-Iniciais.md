# Configurando a placa de Rede

Primeiro vamos colocar a placa de rede da máquina virtual em modo bridge (para sabr mais sobre o modo bridge acesse: [Bridge - rede de computadores](https://pt.wikipedia.org/wiki/Bridge_(redes_de_computadores))) com o a placa de rede da máquina física. Este processo criará uma ponto, conectando duas ou mais redes entre si. No contexto de máquinas virtuais, isso significa que a placa de rede física do host se torna um ponto de passagem para o tráfego de rede da máquina virtual.

* Para aplicar a configuração, basta selecionar sua máquina virtual e abrir as configurações da mesma selecionand a opção -Rede- e então alterar pra o modo -Bridge-, após confirme.

![image](https://github.com/Romaildo-sn/LINUX_SERVER_REDESII/assets/37676708/8095c9b3-79cd-45a0-b680-85b657bbfe7c)  

# Instalação e Atualização de Pacotes
## Atualização de Pacotes
Vamos efetuar a atualização do gerenciado de pacotes do sistema. Os comandos no sistema deverão ser executados com permissão de superusuário (root) então usaremos o comando `sudo -i` para entrar no terminal em modo root e prosseguirmos com os comandos. 
Agora atualizaremos o gerenciador de pacotes através do comando ``apt update && apt upgrade``, confirme para prosseguir. Aguarde a conclusão.  

![image](https://github.com/Romaildo-sn/LINUX_SERVER_REDESII/assets/37676708/9bd58f0f-5777-4330-acc8-2f6a7ad81707)  

## Instalando pacotes adicionais

No Ubuntu Server temos a opção de instalar uma diversidade de aplicações (softwares) para atendender necessidade diversas. Utilizando o gerenciador de pacotes apt, podemos instalar, atualizar e remover pacotes de forma simples e eficiente.
Para nosso servidor instalaremos os pacotes nano, inetutils-ping, net-tools, iptables, iptraf-ng, man-db, openssh-server e zip. usaremos a instrução abaixo:
```
apt install nano inetutils-ping net-tools iptables iptraf-ng man-db openssh-server zip
```
 
Aguardaremos a conclusão da instalação dos pacotes
![image](https://github.com/Romaildo-sn/LINUX_SERVER_REDESII/assets/37676708/0466fae2-a6ec-417d-b6d1-550e74721c3c)

**Nano:** é um editor de texto simples e fácil de usar, com recursos básicos como edição, busca e substituição de texto.

**Inetutils-ping:** é uma ferramenta que permite testar a conectividade da rede, enviando pacotes de dados para um endereço IP e esperando por uma resposta.

**Net-tools:** é um conjunto de ferramentas de rede que inclui comandos como ifconfig, route e netstat, que permitem visualizar informações de rede, como endereços IP, rotas e conexões abertas.

**Ip-tables:** é um utilitário de linha de comando para gerenciamento de firewall, que permite bloquear ou permitir o tráfego de rede com base em regras definidas pelo usuário.

**Iptarf-ng:** é uma ferramenta de monitoramento de rede que exibe informações em tempo real sobre o tráfego de rede em uma interface gráfica do usuário.

**Man-db:** é um sistema de gerenciamento de manuais de usuário do Linux, que permite visualizar informações detalhadas sobre comandos e programas do sistema.

**OpenSSH-server:** é um servidor de protocolo SSH que permite o acesso remoto seguro a um computador ou servidor Linux.

**Zip:** é uma ferramenta de compactação de arquivos que permite criar, extrair e manipular arquivos ZIP.

## Navegador Links

Para uma navegação em ambientes limitados e/ou em ambientes via terminal, dispomos do links, onde através de linhas de comandos podemos acessar páginas web, explorar sites, efetuar download de arquivos entre outras possiblidades.

Para instalar o links Ubuntu Server, utilizaremos o comando: `apt install links`.