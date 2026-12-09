# Aula 10 — Erros e pegadinhas

**Escopo:** Firebird 5.0, Dialect 3. Conferência documental em 09/12/2026; exemplos completos nos arquivos 01–04. **[NÃO CONFIRMADO EM EXECUÇÃO]** mensagens e testes não foram capturados de servidor local. O texto exato do erro pode variar com versão, driver e idioma. [Fontes](fontes.md).

## 1. Segurança e usuários

| Engano | Consequência | Correção |
|---|---|---|
| “Conectou, pode consultar tudo” | Login passa, SELECT falha | Conceder privilégios nos objetos necessários |
| Testar como SYSDBA | Falta de grants fica invisível | Abrir conexão com usuário comum |
| CREATE USER cria aluno | Mistura identidade técnica e cadastro de negócio | Criar registros em ALUNO separadamente |
| DROP USER limpa tudo | Grants por nome/objetos podem permanecer | Auditar propriedade e concessões antes de reutilizar o nome |
| Esquecer COMMIT | Outra sessão não vê a alteração | Controlar transação e autocommit da ferramenta |
| INACTIVE com Legacy_UserManager | Opção ignorada | Conferir plugin e mecanismo de desativação |
| Senha real no exemplo | Segredo em histórico/log/repositório | Usar marcadores e mecanismo de segredo |

Base: [usuários SQL](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-user.html) e [segurança](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security.html).

## 2. DCL: quatro correções que evitam material incorreto

```sql
-- CORRETO: privilégio de coluna suportado
GRANT UPDATE (PRECO) ON LIVRO TO USER A10_ANA;
GRANT REFERENCES (ID) ON EDITORA TO USER A10_ANA;
-- CORRETO: leitura parcial mediante view
GRANT SELECT ON A10_V_CATALOGO TO USER A10_BRUNO;
-- CORRETO: privilégio recebido pela trigger
GRANT INSERT ON A10_LOG_PRECO TO TRIGGER A10_TR_PRECO;
```

**Formas incorretas, não executar:**

```text
GRANT SELECT (TITULO) ON LIVRO TO A10_ANA;
GRANT INSERT (NOME) ON ALUNO TO A10_ANA;
GRANT EXECUTE ON TRIGGER A10_TR_PRECO TO A10_ANA;
GRANT USAGE ON TABLE LIVRO TO A10_ANA;
```

EXECUTE se aplica a procedure/função/package, e USAGE a sequence/generator/exception. A trigger recebe os grants de que precisa para seu corpo; ela dispara pelo evento. Fonte: [gramática GRANT 5.0](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-granting.html).

## 3. Revogar não significa negar por todas as vias

```sql
REVOKE SELECT ON LIVRO FROM USER A10_ANA;
```

Esse comando não elimina automaticamente acesso por PUBLIC, uma role ativa ou poderes administrativos. Também importa quem concedeu o privilégio. Para retirar o que foi dado a PUBLIC, revogue de PUBLIC. Para revogar delegação sem retirar uso, use GRANT OPTION FOR; para roles, ADMIN OPTION FOR. Fonte: [REVOKE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-revoking.html).

A inspeção deve abranger usuário, PUBLIC, roles default, herança, proprietário, RDB$ADMIN e grants aos módulos. Reconectar reduz dúvidas sobre estado e cache; não conclua que um teste feito na mesma sessão prova revogação em todas as conexões existentes.

## 4. Role concedida, mas consulta negada

Causas comuns: role não ativada; privilégio dado no banco errado; nome diferente por identificador delimitado; objeto diferente do concedido. Testar:

```sql
SELECT CURRENT_USER, CURRENT_ROLE FROM RDB$DATABASE;
SELECT RDB$ROLE_IN_USE('A10_R_CONSULTA') FROM RDB$DATABASE;
SET ROLE A10_R_CONSULTA;
```

CURRENT_ROLE = NONE não comprova ausência de roles default. SET ROLE NONE não remove grants diretos nem todas as defaults. Fonte: [CURRENT_ROLE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-contextvars-current-role.html) e [SET ROLE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-management-role.html).

## 5. RDB$ADMIN e privilégios de sistema

- GRANT RDB$ADMIN no banco BIBLIOTECA concede administração ali.
- ALTER USER ... GRANT ADMIN ROLE atua na administração de contas do banco de segurança.
- USER_MANAGEMENT somente no banco comum não basta para gerenciar contas.
- ALTER ROLE ... SET SYSTEM PRIVILEGES TO substitui a lista, em vez de acrescentar.
- USE_GBAK_UTILITY não substitui permissões do sistema de arquivos ou toda autorização de criação/restauração.

Uma descrição inconsistente da tabela ALTER ROLE na referência é discutida em [02-roles.md](02-roles.md); não copie a alegação de que somente RDB$ADMIN pode receber qualquer ALTER ROLE. Fontes: [roles 5.0](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-role.html) e [Release Notes 4.0](https://firebirdsql.org/file/documentation/release_notes/Firebird-4.0.0-ReleaseNotes.pdf).

## 6. Procedure compila, mas execução falha

EXECUTE para o usuário e acesso às dependências são questões diferentes. Conferir SQL SECURITY, acesso à tabela, USAGE na sequence/exception e grants ao próprio módulo. Em INVOKER, não presuma poderes do proprietário; em DEFINER, avaliar cuidadosamente o que o módulo permite fazer com os poderes do dono. Fonte: [SQL Security](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-sql-security.html).

Não amplie a política para ALL só para suprimir um erro. Identifique o objeto referido e a operação exata.

## 7. Backup: nomes parecidos, efeitos diferentes

| Engano | Correção |
|---|---|
| -r significa replace | No gbak atual, significa recreate; sobrescrita exige OVERWRITE |
| -c aceita destino existente | Deve criar destino inexistente |
| gbak -v valida o banco | É saída de andamento; validação estrutural é tarefa do gfix |
| Copiar .fdb em uso basta | Usar backup consistente ou procedimento físico coordenado |
| .fbk e .nbk são equivalentes | Restaurar com a ferramenta correspondente |
| Backup do usuário inclui contas do servidor | Contas do banco de segurança precisam de plano separado |
| Pipeline passa por texto sem perdas | Preservar bytes; evitar Windows PowerShell 5.1 para o exemplo binário |
| Arquivo existe, backup está aprovado | Restaurar e testar |
| -z sozinho só mostra versão | Dependendo dos argumentos, gbak também pode efetuar backup |

Fonte: [manual gbak, opções e caveats](https://firebirdsql.org/file/documentation/html/en/firebirddocs/gbak/firebird-gbak.html).

## 8. Migração e recuperação

Renomear .fdb não converte ODS. nbackup preserva páginas; não é o caminho de migração lógica de versão. O Firebird 5 trabalha com ODS 13.1 e admite 13.0 com limitações. gfix -upgrade não converte universalmente ODS antigos. Fonte: [Release Notes 5.0](https://firebirdsql.org/file/documentation/release_notes/html/en/5_0/rlsnotes50.html).

gfix -validate sem -no_update pode modificar o banco. -mend não “conserta tudo”: pode causar perda de registros; não usar como rotina preventiva. nbackup -F não substitui -N no original em backup mode. Fontes: [gfix](https://firebirdsql.org/file/documentation/html/en/firebirddocs/gfix/firebird-gfix.html), [nbackup](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nbackup/firebird-nbackup.html).

## 9. CSV e EXTERNAL FILE

| Sintoma/engano | Diagnóstico |
|---|---|
| CSV vira registros incompreensíveis em EXTERNAL FILE | Layout é fixo/binário, sem parser CSV |
| External file access denied | Conferir ExternalFileAccess e permissões no host servidor |
| ROLLBACK não retirou linha do arquivo externo | Arquivo externo não tem a semântica transacional da tabela interna |
| OUTPUT gerou colunas e sublinhados | Saída padrão do isql é relatório, não CSV |
| INPUT arquivo.csv dá erro | INPUT executa script SQL |
| Texto truncado na exportação montada | Conferir largura de exibição e tamanho da expressão |
| ç/ã viram caracteres estranhos | Conferir encoding do arquivo e charset da conexão/colunas |
| 03/04 muda de sentido | Declarar formato e normalizar para data tipada |
| Importação duplicou linhas | Definir chave e política de reprocessamento |
| Grid exportou só parte da tabela | Verificar seleção, linhas carregadas e modo de extração |

Fontes: [tabelas externas](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html), [isql](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html), [DBeaver exportação](https://dbeaver.com/docs/dbeaver/Data-export/).

## 10. Protocolo de investigação para a turma

1. Registrar comando sem senha, versão, usuário, role e banco-alvo.
2. Identificar se é SQL, comando isql ou comando do terminal.
3. Ler o objeto e a operação citados no erro.
4. Reproduzir em cópia pequena, mantendo o esquema correto.
5. Consultar a seção oficial e distinguir erro sintático de falta de autorização.
6. Corrigir minimamente e repetir também o teste negativo.

**Não confirmado:** menus das ferramentas instaladas, mensagens literais de todos os erros e execução dos exemplos no ambiente da escola. A sintaxe documental confirmada não substitui essa verificação prática.

