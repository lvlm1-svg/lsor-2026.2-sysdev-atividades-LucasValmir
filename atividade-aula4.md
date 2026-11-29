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






