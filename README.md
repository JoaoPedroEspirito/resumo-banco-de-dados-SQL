📘 README — Criando um Banco de Dados SQL no Microsoft Azure (Passo a passo)

Este README mostra, de forma prática e passo a passo, como criar e configurar um banco de dados SQL no Azure (Azure SQL Database) pelo Portal do Azure, além de oferecer comandos az úteis, dicas de segurança, como conectar (SSMS / Azure Data Studio / app) e boas práticas. Ideal para estudantes e para documentar um laboratório.

🔎 O que é o Azure SQL Database?

O Azure SQL Database é um serviço de banco de dados relacional gerenciado (PaaS) — baseado no mecanismo do SQL Server — que cuida de manutenção, backups automáticos, escalabilidade e alta disponibilidade, permitindo que você foque na aplicação.

🧭 Resumo do fluxo

Criar recurso Azure SQL (Banco + Servidor lógico)

Configurar firewall do servidor (permitir seu IP)

Definir nível de desempenho / plano de preço

Criar base e usuários (ou usar administrador)

Conectar via SSMS / Azure Data Studio / app

Configurar segurança, backups e monitoramento

✋ Pré-requisitos

Conta no Azure (portal.azure.com)

Permissão para criar recursos (assinatura ativa)

Ferramentas opcionais: SSMS, Azure Data Studio, Azure CLI (az)

1) Criar um Banco de Dados SQL pelo Portal (Passo a passo)
1.1 Acessar o Portal

Entre em https://portal.azure.com
 e faça login.

1.2 Criar recurso

No canto superior esquerdo: Criar um recurso → buscar SQL Database → Criar.

1.3 Aba: Básicos

Assinatura: selecione sua assinatura.

Grupo de recurso: crie um novo (ex: rg-sql-lab) ou reutilize.

Nome do banco de dados: ex: db-lab-azure.

Servidor: clique em Criar novo para criar o Servidor lógico (nome único global):

Nome do servidor: sqlsrv-lab (exemplo)

Login do administrador: sqladmin

Senha: defina uma senha forte

Localização/Região: escolha próxima (ex: Brazil South)

Pool elástico: deixe vazio a menos que queira compartilhar recursos entre DBs.

Compute + storage: clique em Configurar para escolher o tier (DTU ou vCore / Basic, Standard, Premium / General Purpose, Business Critical). Para testes, escolha o plano mais barato (ex: Basic / vCore menor).

1.4 Rede e Conectividade

Opções de conectividade: deixe como público, habilite conexões do portal se desejar.

Após criação, não esqueça do firewall (próximo passo).

1.5 Regras adicionais e tags

Configure tags se desejar (para custo/organização).

Revisar + Criar → aguarde deploy.

2) Configurar o Firewall do Servidor SQL (para permitir conexões externas)

No recurso do Servidor SQL (não o banco), vá em Firewall e redes virtuais.

Adicione seu Endereço IP público (ou intervalo) em Regras de firewall do servidor.

Marque Permitir conexões de serviços Azure se suas aplicações Azure precisam acessar.

Salve.

Observação: se usa Azure Data Studio/SSMS do seu PC, precisa liberar o IP público do seu provedor.

3) Conectar ao Banco de Dados
3.1 Conectar pelo Portal - Query Editor

No recurso do Banco de Dados → Query editor (preview) → login com o usuário administrador criado. Execute T-SQL direto no navegador.

3.2 Conectar com SSMS / Azure Data Studio

Server name: nome-do-servidor.database.windows.net (ex: sqlsrv-lab.database.windows.net)

Autenticação: SQL Authentication

Usuário: sqladmin@nome-do-servidor ou apenas sqladmin (dependendo da ferramenta)

Senha: senha definida na criação

3.3 Conexão via linha de comando (sqlcmd)
sqlcmd -S sqlsrv-lab.database.windows.net -U sqladmin -P "SuaSenha" -d db-lab-azure -N

4) Comandos T-SQL úteis (exemplo inicial)

Conecte e execute:

-- Criar tabela exemplo
CREATE TABLE Clientes (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    Nome NVARCHAR(100),
    Email NVARCHAR(200),
    DataCriacao DATETIME2 DEFAULT GETUTCDATE()
);

-- Inserir dados
INSERT INTO Clientes (Nome, Email) VALUES ('João Pedro', 'joao@exemplo.com');

-- Consultar
SELECT * FROM Clientes;

5) Exemplos de connection string
A. ADO.NET (C#)
Server=tcp:sqlsrv-lab.database.windows.net,1433;
Initial Catalog=db-lab-azure;
Persist Security Info=False;
User ID=sqladmin;
Password=SuaSenha;
MultipleActiveResultSets=False;
Encrypt=True;
TrustServerCertificate=False;
Connection Timeout=30;

B. JDBC
jdbc:sqlserver://sqlsrv-lab.database.windows.net:1433;
database=db-lab-azure;
user=sqladmin@sqlsrv-lab;
password=SuaSenha;
encrypt=true;
trustServerCertificate=false;
hostNameInCertificate=*.database.windows.net;
loginTimeout=30;

6) Azure CLI — comandos úteis

Antes: az login

Criar servidor e banco com CLI (exemplo)
# Variáveis
RG="rg-sql-lab"
LOCATION="brazilsouth"
SERVER="sqlsrv-lab"
ADMIN="sqladmin"
PASSWORD="SuaSenhaForte123!"
DB="db-lab-azure"

# Criar grupo
az group create -n $RG -l $LOCATION

# Criar servidor lógico
az sql server create -l $LOCATION -g $RG -n $SERVER -u $ADMIN -p $PASSWORD

# Criar banco de dados (DTU basic)
az sql db create -g $RG -s $SERVER -n $DB --service-objective Basic

# Abrir firewall para seu IP atual
MYIP=$(curl -s https://ipinfo.io/ip)
az sql server firewall-rule create -g $RG -s $SERVER -n AllowMyIP --start-ip-address $MYIP --end-ip-address $MYIP

7) Segurança e boas práticas

Encrypt (TLS): o Azure exige criptografia TLS nas conexões; force Encrypt=True nas connection strings.

Autenticação com Azure AD (recomendado em produção): habilite autenticação integrada no servidor e use identidades gerenciadas.

Transparent Data Encryption (TDE): ativada por padrão — protege os dados em repouso.

Vulnerability Assessment e Advanced Threat Protection: habilite para detecção de ameaças e recomendações.

Least Privilege: crie logins com permissões mínimas para aplicações.

Key Vault: armazene segredos/chaves fora do código.

8) Backups, alta disponibilidade e recuperação

Backups automáticos são gerenciados pelo Azure (point-in-time restore).

Retenção padrão depende do tier (padrões: 7-35 dias); ajuste conforme necessidade.

Para recuperar: Restore → escolha ponto no tempo.

Para ambiente crítico, use Geo-replication (read replicas / failover groups).

9) Escalabilidade e custo

Para alterar performance: vá em Configurações → Compute + storage e mude o nível (DTU/vCore).

Para múltiplos DBs com custos otimizados, considere Elastic Pool.

Para testes e aprendizado: desligue / delete recursos quando não usar para economizar.

10) Monitoramento e manutenção

Azure Monitor: métricas (DTU, CPU, I/O).

Query Performance Insight: identificar consultas lentas e índices faltantes.

Auditing: registre operações e logs por compliance.

Advisor: veja recomendações de custo e performance.

11) Limpeza (apagar recursos criados)

Se for apenas um laboratório e desejar remover tudo:

az group delete -n rg-sql-lab --yes --no-wait


(Isto deleta o grupo e todos os recursos dentro.)

12) Checklist rápido (pré-produção)

 Firewall configurado corretamente (somente IPs necessários)

 Autenticação com Azure AD / identidades gerenciadas configurada

 Backups e retenção definidos

 Monitoramento (Alertas) configurado

 TDE habilitado (padrão)

 Auditoria e vulnerability assessment ativados

 Aplicações usando connection strings seguras (Key Vault)

📚 Referências Rápidas (links úteis)

Portal: https://portal.azure.com

Documentação Azure SQL: https://learn.microsoft.com/azure/azure-sql/

Azure CLI docs: https://learn.microsoft.com/cli/azure/sql
