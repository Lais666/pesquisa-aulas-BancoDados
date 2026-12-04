# Instalação e configuração do Firebird 5 no Windows

SENAI — Desenvolvimento de Sistemas. Consulta: 04/12/2026. Roteiro de laboratório elaborado a partir da documentação; não foi realizada instalação nesta pesquisa. Substitua caminhos e senhas de exemplo antes de executar.

## 1. Download e preparação

1. Acesse o [download oficial da série 5](https://www.firebirdsql.org/en/firebird-5-0). Na consulta, a página apresentou **5.0.4**, com pacotes datados de 17/04/2026; verifique a manutenção disponível no dia da instalação.
2. Para Windows de 64 bits, escolha o instalador executável x64. ZIP é destinado à instalação manual. Confira os requisitos da versão e a procedência do pacote.
3. Antes de alterar uma instalação existente, faça backup e registre serviços, portas e clientes utilizados. Não remova DLLs de outros programas indiscriminadamente.
4. Execute o instalador como administrador e mantenha o caminho padrão, normalmente C:\Program Files\Firebird\Firebird_5_0. Instale como serviço para o laboratório.

Fontes: [F12 — Download Firebird 5](https://www.firebirdsql.org/en/firebird-5-0); [F10 — Firebird 5 Quick Start Guide](https://firebirdsql.org/file/documentation/html/en/firebirddocs/qsg5/firebird-5-quickstartguide.html).

## 2. Arquiteturas do servidor

| Modo | Processos e threads | Cache e acesso ao arquivo |
|---|---|---|
| SuperServer | Um processo, conexões atendidas por threads | Cache compartilhado por banco; o processo mantém acesso exclusivo ao arquivo aberto |
| Classic | Processo ouvinte e processo por conexão | Cache por conexão; admite compartilhamento coordenado entre processos |
| SuperClassic | Um processo com threads por conexão | Cache por conexão; admite outros processos acessando o mesmo banco, sob coordenação |

Para começar, mantenha o padrão do instalador. A escolha ideal em produção depende da carga e de medições. Mudar arquitetura não exige recriar o banco. [F10 — Firebird 5 Quick Start Guide](https://firebirdsql.org/file/documentation/html/en/firebirddocs/qsg5/firebird-5-quickstartguide.html)

No firebird.conf, os valores de ServerMode são Super, Classic e SuperClassic. A referência também aceita os sinônimos ThreadedDedicated, MultiProcess e ThreadedShared, respectivamente. Para o exercício, use os nomes curtos acima. Para mudar o modo, altere a configuração em uma janela de manutenção e reinicie o serviço. [F11 — Firebird Configuration Reference](https://firebirdsql.org/docs/html/en/refdocs/fbconf/firebird-configuration-reference.html)

## 3. SYSDBA e diretório de dados

Defina uma senha própria para SYSDBA quando o instalador solicitar. Não presuma que masterkey seja a senha da instalação. Guarde a credencial administrativa e use uma conta diferente nas aplicações. [F10 — Firebird 5 Quick Start Guide](https://firebirdsql.org/file/documentation/html/en/firebirddocs/qsg5/firebird-5-quickstartguide.html); [F15 — Segurança](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security.html)

Crie C:\DadosFirebird e C:\BackupsFirebird para o exercício. Conceda à conta que executa o serviço as permissões necessárias no diretório de dados; confirme essa identidade em services.msc. Permissão do usuário interativo não garante permissão do serviço. O banco deve ficar em armazenamento local do servidor, fora de pastas de sincronização. O acesso dos clientes ocorre pelo servidor, não por compartilhamento do .fdb.

## 4. firebird.conf e databases.conf

firebird.conf reúne configurações gerais; databases.conf define aliases e admite opções específicas por banco. Faça cópia dos arquivos antes de editar. Exemplo de configuração deliberada para um servidor de laboratório isolado:

~~~ini
# firebird.conf: exemplos, não é preciso alterar todos os padrões
ServerMode = Super
RemoteServicePort = 3050
~~~

~~~ini
# databases.conf: caminho pertencente ao servidor
escola = C:\DadosFirebird\escola.fdb
~~~

O cliente conecta em localhost/3050:escola. O alias permite mudar o caminho no servidor sem distribuí-lo aos programas. Ele não substitui autenticação nem concessões de acesso. A configuração também inclui DatabaseAccess, AuthServer e WireCrypt: não desative autenticação moderna ou criptografia para contornar erro de cliente antigo; atualize o driver. Reinicie o serviço após alterações que exijam reinicialização e confira o log. [F11 — Firebird Configuration Reference](https://firebirdsql.org/docs/html/en/refdocs/fbconf/firebird-configuration-reference.html)

## 5. Serviço e porta TCP 3050

Verifique o serviço Firebird em services.msc e confira o executável/caminho para distinguir instalações paralelas. No PowerShell:

~~~powershell
Get-Service *Firebird*
Test-NetConnection -ComputerName localhost -Port 3050
Get-NetTCPConnection -LocalPort 3050 -State Listen
~~~

Porta respondendo comprova conectividade TCP, não autenticação nem existência do banco. Para clientes em outra máquina, use o nome/IP do servidor. Se a rede do laboratório exigir, libere entrada TCP 3050 no firewall somente para os computadores autorizados. Não publique a porta diretamente na Internet. Em instalações paralelas, configure portas diferentes e informe a porta explicitamente na conexão. [F10 — Firebird 5 Quick Start Guide](https://firebirdsql.org/file/documentation/html/en/firebirddocs/qsg5/firebird-5-quickstartguide.html); [F11 — Firebird Configuration Reference](https://firebirdsql.org/docs/html/en/refdocs/fbconf/firebird-configuration-reference.html)

## 6. isql e CREATE DATABASE

Abra o isql que acompanha o Firebird 5. No PowerShell, ajuste o caminho se necessário:

~~~powershell
& 'C:\Program Files\Firebird\Firebird_5_0\isql.exe' -z
& 'C:\Program Files\Firebird\Firebird_5_0\isql.exe'
~~~

A mensagem inicial de que não há banco conectado é esperada. No prompt SQL>, execute usando a senha definida na instalação:

~~~sql
SET SQL DIALECT 3;
SET NAMES UTF8;
CREATE DATABASE 'localhost/3050:escola'
  USER 'SYSDBA' PASSWORD 'SUBSTITUA_PELA_SENHA_REAL'
  PAGE_SIZE 8192
  DEFAULT CHARACTER SET UTF8;
SHOW DATABASE;
SELECT RDB$GET_CONTEXT('SYSTEM', 'ENGINE_VERSION') AS versao
FROM RDB$DATABASE;
COMMIT;
~~~

O alias deve ter sido cadastrado e o arquivo escola.fdb ainda não deve existir. CREATE DATABASE cria o banco e estabelece a conexão. UTF8 define o padrão do banco; a conexão também precisa usar codificação adequada. [F13 — isql](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html); [F02 — Firebird 5.0 Language Reference](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html)

Para conectar em outra sessão:

~~~sql
SET NAMES UTF8;
CONNECT 'localhost/3050:escola'
  USER 'SYSDBA' PASSWORD 'SUBSTITUA_PELA_SENHA_REAL';
SHOW DATABASE;
SHOW TABLES;
~~~

Crie a tabela do [capítulo 3](03-estrutura-e-tipos-firebird.md), insira a linha e consulte. SHOW TABLE aluno; exibe a estrutura. COMMIT; confirma. QUIT; encerra desfazendo o trabalho ainda não confirmado; EXIT; confirma o trabalho pendente e encerra. Evite deixar credenciais em scripts compartilhados ou no histórico de comandos. [F13 — isql](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html)

## 7. Clientes gráficos

**DBeaver:** crie uma conexão Firebird, informe host localhost, porta 3050, database/alias escola, usuário e senha. Autorize o download do driver JDBC Jaybird quando solicitado e escolha uma versão compatível com Firebird 5 e com o Java utilizado. Teste a conexão e confira o charset UTF8 nas propriedades disponibilizadas pelo driver. Os nomes dos campos da interface podem variar. DBeaver é cliente; o serviço Firebird continua necessário. [F31 — DBeaver — drivers](https://dbeaver.com/docs/dbeaver/Database-drivers/)

**FlameRobin:** alternativa especializada em Firebird. Cadastre o servidor e registre o banco pelo alias ou caminho no servidor, preenchendo credenciais e charset. Ao usar cliente nativo, a arquitetura da aplicação e de fbclient.dll deve coincidir; um programa de 32 bits requer biblioteca cliente de 32 bits, mesmo que o servidor seja de 64 bits. O site oficial não pôde ser carregado pela ferramenta de pesquisa: os passos são orientações gerais e os rótulos de interface devem ser conferidos na versão instalada. [Site oficial para obtenção e conferência](https://www.flamerobin.org/).

## 8. Primeiro backup e restauração de teste

No terminal, dentro da pasta de instalação, com diretório de backup existente e senha substituída:

~~~powershell
.\gbak.exe -b -v -user SYSDBA -password 'SENHA_REAL' 'localhost/3050:escola' 'C:\BackupsFirebird\escola.fbk'
.\gbak.exe -c -v -user SYSDBA -password 'SENHA_REAL' 'C:\BackupsFirebird\escola.fbk' 'localhost/3050:C:\DadosFirebird\escola_teste.fdb'
~~~

O caminho do .fbk pertence ao computador onde gbak está executando nessa forma de uso; o caminho após host/porta pertence ao servidor. A restauração cria outro banco, cujo arquivo não deve existir. Se DatabaseAccess estiver restrito, cadastre também um alias de destino autorizado. Conecte ao banco restaurado e confira tabelas e dados. Não sobrescreva o banco original para testar. [F17 — gbak](https://firebirdsql.org/file/documentation/html/en/firebirddocs/gbak/firebird-gbak.html)

## 9. Diagnóstico orientado

| Sintoma | Verificação inicial |
|---|---|
| Não conecta na porta | Serviço, host, porta configurada e firewall |
| Usuário/senha rejeitados | Credenciais e compatibilidade de autenticação do driver |
| Erro ao criar/abrir arquivo | Alias, diretório existente e permissões da conta do serviço |
| Caracteres incorretos | Charset da conexão, do banco e da coluna |
| Tipo desconhecido no cliente | Versão do servidor efetivo e driver compatível com tipos do Firebird 5 |
| CREATE DATABASE falha por arquivo existente | Conectar ao banco existente ou escolher outro destino; não excluir o arquivo sem análise |

**Critério de conclusão:** serviço ativo, conexão TCP, versão consultada, banco UTF8 criado, linha persistida após reconexão e backup restaurado em outro destino.
