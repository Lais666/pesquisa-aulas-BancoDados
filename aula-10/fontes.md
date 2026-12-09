# Fontes — Aula 10: segurança, operação e projeto BIBLIOTECA

**Consulta web:** 09/12/2026. **Versão-alvo:** Firebird 5.0, SQL Dialect 3. Foram priorizados o projeto Firebird e os manuais dos próprios fabricantes/projetos. Explicações, roteiro de projeto, exemplos e exercícios são redação didática autoral; não são traduções integrais das fontes.

## 1. Método e significado das marcações

- **Conferido documentalmente:** a forma do comando ou comportamento foi confrontada com a documentação indicada. Não significa execução aprovada.
- **[NÃO CONFIRMADO EM EXECUÇÃO]:** nenhum dos scripts desta aula foi submetido a um motor Firebird nesta pesquisa; não há logs de execução como evidência.
- **[DEPENDENTE DO AMBIENTE]:** exige conferir autenticação, plugins, diretórios, permissões, ferramentas ou configuração da instalação.
- **[NÃO CONFIRMADO]:** afirmação, interface ou compatibilidade não estabelecida nas fontes consultadas; não é apresentada como garantia.

A pesquisa não encontrou um Operations Guide independente e atual para Firebird 5 no catálogo oficial. A entrada com esse nome está sob **InterBase 6.0 Manuals**. O guia histórico foi localizado e lido como contexto; os comandos modernos foram conferidos nos manuais atuais. Não chamar o documento histórico de “Operations Guide do Firebird 5”.

## 2. Language Reference 5.0

| ID | Fonte primária e URL | Seções/uso |
|---|---|---|
| F01 | [Firebird 5.0 Language Reference — índice](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/firebird-50-language-reference.html) | Navegação e delimitação de versão |
| F02 | [Security](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security.html) | SYSDBA, proprietário, RDB$ADMIN e privilégios de sistema |
| F03 | [SQL Statements for User Management](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-user.html) | CREATE/ALTER/DROP USER, ALTER CURRENT USER, plugin, ACTIVE/INACTIVE e commit |
| F04 | [ROLE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-role.html) | CREATE/ALTER/DROP ROLE e SET/DROP SYSTEM PRIVILEGES |
| F05 | [Statements for Granting Privileges](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-granting.html) | GRANT de dados/DDL, colunas, EXECUTE, USAGE, PUBLIC, delegação, roles e DEFAULT |
| F06 | [Statements for Revoking Privileges](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-revoking.html) | REVOKE, GRANT OPTION FOR, ADMIN OPTION FOR, DEFAULT e concedente |
| F07 | [Changing the Current Role](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-management-role.html) | SET ROLE nome/NONE, role inválida e trusted role |
| F08 | [CURRENT_ROLE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-contextvars-current-role.html) | Role explícita versus roles default |
| F09 | [PROCEDURE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-procedure.html) | CREATE/ALTER PROCEDURE e SQL SECURITY |
| F10 | [TRIGGER](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-trigger.html) | Trigger DML, grants necessários e SQL SECURITY |
| F11 | [SQL Security](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-sql-security.html) | INVOKER e DEFINER |
| F12 | [TABLE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html) | Constraints, External Tables, External File Format e ExternalFileAccess |
| F13 | [Character Data Types](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-chartypes.html) | UTF8, bytes/caractere e charset de campos |
| F14 | [Data Types for Dates and Times](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-datetime.html) | DATE/TIMESTAMP, Dialect 3 e fusos |

### Pontos de sintaxe conferidos

| Ponto | Conclusão adotada | Evidência |
|---|---|---|
| Privilégios de coluna | UPDATE e REFERENCES aceitam listas; SELECT/INSERT não têm essa forma | F05, gramática table_privilege |
| EXECUTE e USAGE | EXECUTE: procedure/function/package; USAGE: exception/sequence/generator | F05 |
| Privilégios ao módulo | TO PROCEDURE e TO TRIGGER são destinatários válidos | F05 e exemplos F09/F10 |
| Trigger como objeto executável pelo usuário | Não usar EXECUTE ON TRIGGER | F05/F10 |
| Role default | GRANT DEFAULT role TO USER usuario | F05 |
| Retirar só default | REVOKE DEFAULT role FROM USER usuario | F06 |
| CURRENT_ROLE | Não enumera roles ativas por default | F08 |
| Alteração de privilégios de sistema | SET substitui lista; DROP remove todos os de sistema | F04 |
| ALTER PROCEDURE no alvo 5.0 | Exemplos repetem assinatura/corpo ao alterar SQL SECURITY | F09 |
| Nome de usuário no GRANT | Não implica verificação da existência no banco de segurança | F05 |
| External file | Formato fixo/binário, sem parser CSV | F12 |

**Divergência interna observada:** F04, tabela de parâmetros de ALTER ROLE, descreve rolename de modo aparentemente restrito a RDB$ADMIN; a prosa e os exemplos da própria seção permitem SET/DROP SYSTEM PRIVILEGES em roles comuns. A leitura adotada restringe a RDB$ADMIN apenas AUTO ADMIN MAPPING, corroborada por F20. Essa inconsistência foi registrada no arquivo 02.

**SQL Security:** a visão geral F11 é resumida. Para demonstrar grants ao próprio módulo em INVOKER, foram usados também os exemplos específicos de F09/F10; não se interpretou o resumo como proibição de grants a procedures/triggers.

## 3. Manuais operacionais atuais

| ID | Documento e URL | Uso na aula |
|---|---|---|
| F15 | [Firebird’s gbak Backup and Restore Utility](https://firebirdsql.org/file/documentation/html/en/firebirddocs/gbak/firebird-gbak.html) | Opções, modo backup/restore, stdin/stdout, ODS, Services Manager e caveats |
| F16 | [Firebird’s gsec User Management Utility](https://firebirdsql.org/file/documentation/html/en/firebirddocs/gsec/firebird-gsec.html) | -user/-password versus -pw, display/add/modify/delete; contexto legado |
| F17 | [Firebird’s isql Interactive SQL Utility](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html) | INPUT/OUTPUT, SET, charset, largura, scripts, EXIT/QUIT e SHOW GRANTS |
| F18 | [Firebird’s gfix Database Housekeeping Utility](https://firebirdsql.org/file/documentation/html/en/firebirddocs/gfix/firebird-gfix.html) | Validation, full, no_update e riscos de mend |
| F19 | [Firebird’s nbackup tool](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nbackup/firebird-nbackup.html) | Backup físico completo/incremental, cadeia, acesso local e lock/unlock/fixup |
| F20 | [Firebird 4.0 Release Notes — PDF](https://firebirdsql.org/file/documentation/release_notes/Firebird-4.0.0-ReleaseNotes.pdf) | Introdução dos privilégios de sistema, capítulo Security, páginas impressas 73–74 |
| F21 | [Firebird 5.0 Release Notes](https://firebirdsql.org/file/documentation/release_notes/html/en/5_0/rlsnotes50.html) | ODS 13.1, abertura de 13.0 e minor ODS upgrade |
| F22 | [Firebird 5 Quick Start Guide](https://firebirdsql.org/file/documentation/html/en/firebirddocs/qsg5/firebird-5-quickstartguide.html) | Instalação, migração do banco de segurança e limites do upgrade |

Versões exibidas nas páginas consultadas: gbak 1.19, 28/05/2025; gsec 1.6, 24/02/2024; isql 1.4, 04/05/2024. As Release Notes 5.0 abertas identificaram-se como 5.0.4. Isso identifica a documentação consultada, não uma detecção da versão instalada nem garantia de que seja a última distribuição disponível.

**Atenção ao gsec:** há descrições históricas de nomes de bancos de segurança e autenticação no seu manual. A referência 5.0 F02 prevaleceu para RDB$ADMIN, security5.fdb e recomendação de SQL; gsec está depreciado desde 3.0. Não se generalizou o comportamento antigo de contas do sistema operacional.

**Backup:** F15 confirma -r como recreate_database e OVERWRITE como condição para substituição. O texto não adota receitas antigas que chamam -r de replace. F18 confirma que -no_update é necessário para a validação sem alteração. F19 documenta o risco de confundir fixup com unlock do original.

## 4. Operations Guide: consulta histórica e limite de aplicabilidade

| ID | Documento | Uso |
|---|---|---|
| H01 | [Catálogo oficial de manuais](https://firebirdsql.org/en/reference-manuals/) | Confirma a classificação em InterBase 6.0 Manuals |
| H02 | [InterBase 6 Operations Guide — PDF histórico, cópia hospedada pela iBase](https://www.ibase.ru/files/interbase/ib6/OpGuide.pdf) | Documento primário histórico, autoria Borland/Inprise; capítulos 5–7, especialmente backup e restore |
| H03 | [ZIP histórico apontado pelo catálogo](https://www.ibphoenix.com/files/60OpGuide.zip) | Link oficial de catálogo; abertura não foi possível pela ferramenta web |

H02 foi aberto como PDF de 314 páginas. Foram consultados os tópicos de segurança, utilitários, backup transportável e migração por backup na origem/restore no destino, em especial páginas impressas 146, 149 e 160. A cópia é hospedada por terceiro, mas o conteúdo se identifica como o manual original InterBase 6.

**Não confirmado como documentação moderna:** a sintaxe histórica do guia não foi tomada como prova de sintaxe do Firebird 5. Nomes como isc4.gdb, interfaces IBConsole e switches antigos pertencem ao contexto original. O guia fornece contexto para a estratégia operacional; F15–F22 sustentam os comandos atuais.

## 5. Ferramentas clientes e intercâmbio

| ID | Fonte do próprio projeto/fabricante | O que foi confirmado |
|---|---|---|
| T01 | [FlameRobin Manual, wiki do projeto](https://github.com/mariuz/flamerobin/wiki/Flamerobin-Manual) | Exportação do grid para CSV e geração de SQL; execução de scripts |
| T02 | [IBExpert Import Data](https://www.ibexpert.net/ibe/index.php?n=Doc.ImportData) | Assistente, prévia, mapeamento e limitações da Personal Edition |
| T03 | [IBExpert Documentation — Export data](https://www.ibexpert.net/ibe/uploads/Doc/all.html) | Formatos de exportação e restrições por edição |
| T04 | [DBeaver Data import](https://dbeaver.com/docs/dbeaver/Data-import/) | Importação CSV e configuração/mapeamento |
| T05 | [DBeaver Data export](https://dbeaver.com/docs/dbeaver/Data-export/) | Exportação de resultado/tabela, escolha de linhas e formatos |
| T06 | [DBeaver Data migration](https://dbeaver.com/docs/dbeaver/Data-migration/) | Transferência entre bancos e configuração do destino |

**Não confirmado:** importação CSV nativa geral do FlameRobin; compatibilidade de todo recurso com a edição instalada; nomes exatos dos menus nas máquinas da sala. Não se promete conversão automática de procedures/triggers entre SGBDs.

## 6. Rastreabilidade por arquivo

| Arquivo | Fontes principais | Parte autoral |
|---|---|---|
| 01-usuarios-e-dcl.md | F02/F03/F05/F06/F09/F10/F16 | Exemplos de contas, view, rotina e log |
| 02-roles.md | F02/F04–F08/F20 | Perfis didáticos e roteiro de teste |
| 03-backup-gbak.md | F15/F18/F19/F21/F22; H01/H02 para contexto | Política de recuperação e inventário |
| 04-importacao-exportacao.md | F12–F14/F17/T01–T06 | Layout externo, serialização e reconciliação |
| 05-projeto-final.md | F05/F09–F12/F15/F18 | Requisitos, entregas, rubrica e casos de teste |
| 06-erros-e-pegadinhas.md | F02–F22/T05 | Diagnóstico e organização dos erros |
| 07-exercicios-com-gabarito.md | F03–F12/F15–F21/T04–T06 | Enunciados, soluções e resultados deduzidos |

## 7. Base local e verificação realizada

O esquema foi lido diretamente de [aula 09, preparação](../aula-09/07-exercicios-com-gabarito.md). O esquema anterior da [aula 05](../aula-05/01-dml-visao-geral.md) também foi inspecionado e tem nomes diferentes. A aula 10 adota explicitamente o esquema da aula 09.

Foram revisados: presença dos oito arquivos, vinte enunciados com vinte gabaritos, links Markdown locais, fechamento dos blocos e coerência das contagens/resultados com a carga de referência. Isso não é teste de compilação SQL. A disponibilidade de isql/gbak no PATH não foi confirmada; não foi iniciada ou alterada uma instalação Firebird.

**Pendências práticas:** executar SQL/PSQL/DCL, testar cada perfil em conexão distinta, medir backup/restore real, conferir shell binário e validar menus/configuração da instalação. Os exemplos de streaming Windows usam cmd.exe; o transporte pelo Windows PowerShell 5.1 não é assumido como seguro para bytes. Nenhum resultado operacional foi marcado como medido.

