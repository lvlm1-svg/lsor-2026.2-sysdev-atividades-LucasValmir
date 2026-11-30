# Relatório

## Identificação
**Nome:** Lucas Valmir Lopes de Melos  
**Matrícula:** 2024333016  
**Turma:** 913A  
**Data:** 26/10/2026  
**Título:** Laboratório de Sistemas Operacionais e Redes (LSOR)

---


## Informações Gerais do Laboratório

Para manter a padronização das práticas, a compatibilidade de redes e a segurança nos testes, adotamos as seguintes diretrizes de ambiente de hardware e credenciais:

*   **Hipervisor:** [VirtualBox](https://www.virtualbox.org/)
*   **Sistema Operacional Guest:** Ubuntu Server 26.04 LTS (64-bit) .
*   **Hardware Padrão da VM:** 2048 MB de Memória RAM, 2 CPU Virtual e 32 GB de Disco Rígido.


---


## O que foi realizado nessa aula
Configuração de acesso remoto via SSH à sua VM Ubuntu Server, usando o Redirecionamento de Portas do modo NAT. Simplificando... Realizar configurações para acessar o Ubuntu Server em outro ambiente. Nessa aula o Windows foi usado para acessar o Sistema. 






## Teorias Iniciais

### Modo NAT
Quando a VM está configurada no Modo NAT, ela recebe como endereço IP algo parecido com "10.0.2.15". Além disso, o acesso à internet é feito pela conexão do host e o host não alcança o IP diretamente, pois é isolado pelo roteador virtual.  

### Secure Shell e Port Forwarding
O SSH (também conhecido como Secure Shell) usa a porta TCP 22 e permite gerar um servidor de forma segura. 






## Análise e Preparação
Para as ações seguintes, é preciso ligar a Máquina Virtual e entrar com a conta `administrador`.  

### netplan status
![legenda](./imagens/aula4_passo1_diag-rede.png)   
Aqui as informações apresentadas na imagem devem corresponder com as de baixo:  
- Interface: enp0s3
- Endereço IP: 10.0.2.15/24
- Protocolo: DHCP

É possível perceber que está OK.

### OpenSSH e Utilitários
Outro comando que vamos usar é: `dpkg -l | grep openssh-server`. Ele analisa se o pacote do servidor SSH está instalado.  
![legenda](./imagens/aula4_passo2_dpkg.png)  

### Update no Apt
Agora é necessário atualizar aonde o Sistema pega os pacotes. Já vimos esse comando nas aulas anteriontes, mas vale lembrar, já que atualizações vem com frequência.  
![legenda](./imagens/aula4_passo2_apt-update.png)  

### Utilitários para Aula
Vamos instalar alguns pacotes para podemos proseguir nessa aula. São eles: openssh-server, net-tools e traceroute. É possível instalar eles com apenas uma linha de comando:  
`sudo apt install -y openssh-server net-tools traceroute`  
![legenda](./imagens/aula4_passo2_install-pacotes.png)  

### Status do SSH
Após isso tudo, o próximo passo é ter certeza que o serviço SSH está ativo: active (runnig).  
Isso se faz com o comando a seguir:  
![legenda](./imagens/aula4_passo2_status.png)  





## Interfaces e Suas Informações
Executando `ifconfig` é possível analisar algumas informações, como IP, MAC e loopback.  
![legenda](./imagens/aula4_passo3_ifconfig.png)  

### O Netmask
Depois do endereço IP, é notável a presença de `netmask 255.255.255.0`. Isso equivale a /24

### Endereço MAC
Para quem tem interesse em saber o MAC, ele está localizado logo depois de ether: 08:00:27:ff:a7:0c  

### Endereço de LOOPBACK
Na sessão `lo`, depois de `inet`, vemos `127.0.0.1`. Esse é o endereço de `loopback` da Máquina.





## Gateway Padrão

### route -n
![legenda](./imagens/aula4_passo4_route--n.png)  
A linha `0.0.0.0` está apontando para o gateway `10.0.2.2` via a própria inerface de rede (enp0s3).