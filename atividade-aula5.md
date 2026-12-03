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
Explicação prática da árvore de diretórios padrão do Linux e entender as principais pastas do Sistema. Além disso, foi montada uma estrutura de departamento, onde as equipes só podemos acessar seus diretórios.  






## Teoria Inicial
No Linux todos os arquivos ficam em uma única árvore que começa na raiz, representada por `/`. Existem os diretórios, como `/etc`, `/tmp`, `/home`. Veja abaixo a tabela completa.  

| Diretório | Função |
| :--- | :--- |
| **`/`** | Raiz do sistema. Tudo começa aqui. |
| **`/etc`** | Arquivos de configuração do sistema e serviços. |
| **`/var`** | Dados que mudam com frequência: logs, caches... |
| **`/srv`** | Dados dos serviços gerados pelo servidor (ex.: pastas compartilhadas, sites). |
| **`/tmp`** | Arquivos temporários. Costuma ser limpo a cada reinicialização. |
| **`/bin`** | Comandos básicos, como `ls`, `mkdir`, `cp`... |
| **`/sbin`** | Comandos de administração do sistema, normalmente usados com `sudo`. |
| **`/home`** | Pastas pessoais dos usuários. |





## Começo da Exploração

### ls na raiz, /bin e /sbin
![legenda](./imagens/aula5_passo1_ls-raiz.png)   
Dando um ls na raiz, é possível ver aqueles diretórios já apresentados. E, se parar para observar, /bin e /sbin estão com uma cor diferente. Isso mostra que não são diretórios, mas são atalhos.  

### head e tail no /etc
Se rodar `ls -F | head -n 15` no terminal, podemos ver os primeiros itens do diretório `/etc`.  
![legenda](./imagens/aula5_passo1_etc-head.png)  
E se rodar `sudo tail -n 10 /var/log/auth.log`, iremos ver as 10 últimas linhas do arquivo de log de autenticação. É nesse arquivos que fica o histórico de logins e usos do sudo.   
![legenda](./imagens/aula5_passo1_etc-tail.png)  






## Novos Caminhos
Vamos criar mais 2 diretórios dentro de /srv:  
- ti-dept/projetos
- vendas-dept/relatorios  

O comando a ser usado é `mkdir -p`, onde `-p` é para criar as pastas tudo certo. Depois vamos conferir com o `ls -R`, onde `-R` é para conferir a árvore completa criada.  
![legenda](./imagens/aula5_passo2_dir-novos.png)  






## Novos Grupos e Seus Integrantes
Para cada departamento abaixo, terá um grupo.  
- ti-group
- vendas-group  

Fulano pertencerá a ti-group. Já cicrano, vendas-group.   
Para finalizar, `id` no fulano e cicrano.  
![legenda](./imagens/aula5_passo3_groups-users.png)  






## Definições
Vamos agora aplicar as seguintes regras: administrador ter acesso total aos grupos, vendas-group acesso total a vendas-dept, ti-group acesso total a ti-dept e Outros nenhuma permissão.   
![legenda](./imagens/aula5_passo4_groups-users_def.png)   






## Um Arquivo Confidencial
Agora é criar um arquivo chamado "arquitetura_rede.txt" dentro de `/srv/ti-dept/projetos`, usando o comando `sudo touch`.  
É interessante mudar os proprietários do arquivo: administrador e ti-group. Além de colocar a regra 660 nele.  
![legenda](./imagens/aula5_passo5_confidencial.png)  






## Realizações de Testes de Isolamento

### Testes com Fulano
![legenda](./imagens/aula5_teste_a.png)  
Notas: 
- `whoami` é pra ver o usuário atual
- `pwd`, para ver o diretório atual

Perceba que conseguimos acessar, ler e escrever em `projetos`. Isso é bom! Sucesso!!!

### Testes com Cicrano
![legenda](./imagens/aula5_teste_b.png)  
Com a conta de Cicrano, tentamos entrar na pasta `ti-dept`, mas deu permissão negada. Isso é bom, já que cicrano tem apenas pemissão para acessar a pasta `vendas-dept`.  

### Testes com Novato
![legenda](./imagens/aula5_teste_c.png)  
Nenhuma permissão tem novato (pertence a nenhum grupo), então acesso negado em tudo.  







## Um desafio
O próximo passo é desenvolver as habilidades: 
- Definir o grupo `diretoria-group` e adicionar belcrano nele.
- Criar o diretório `/srv/diretoria` que pertença ao administrador e ao grupo criado, com a regra 770.
- Escrever um arquivo de texto chamado `orcamento` no novo diretório.
- Testar se belcrano e fulano conseguem acessar.  

![legenda](./imagens/aula5_desafio_dir-def.png)  
![legenda](./imagens/aula5_desafio_testes.png)  
Grupo e diretório definidos e testes com belcrano e fulano realizados. Belcrano conseguiu acesso, mas fulano não. Sucesso!!!  