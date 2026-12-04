# isql, transações e erros comuns

## Comandos úteis

Conectado ao banco da biblioteca:

~~~sql
SHOW TABLES;
SHOW TABLE ALUNO;
SHOW INDEX;
SHOW INDEX EMPRESTIMO;
SHOW INDEX IX_EMPRESTIMO_ABERTO_PRAZO;
SHOW DATABASE;
SHOW SQL DIALECT;
COMMIT;
~~~

SHOW INDEX sem argumento mostra índices; com nome de tabela, os índices daquela tabela; com nome de índice, sua definição. SHOW é comando do isql, não instrução SQL enviada por qualquer driver.

~~~sql
INPUT 'C:/curso/08-script-biblioteca.sql';
~~~

INPUT lê o arquivo no computador do cliente isql. Pode usar caminho absoluto com aspas simples, inclusive com espaços. Salve scripts em UTF8 e configure SET NAMES UTF8 antes da leitura de dados textuais.

Em PowerShell, ajustando a instalação e as credenciais:

~~~powershell
& 'C:\Program Files\Firebird\Firebird_5_0\isql.exe' -ch UTF8 -user SYSDBA -password SUA_SENHA -bail -input 'C:\curso\08-script-biblioteca.sql' 'localhost:biblioteca'
~~~

O caminho de instalação varia. -bail é especialmente útil em execução por -input: interrompe ao ocorrer erro. SET BAIL ON vale para sessões não interativas; não confiar nele para abortar uma sequência colada no prompt interativo. No prompt, execute os experimentos de erro um por vez.

| Encerramento/controle | Efeito |
|---|---|
| COMMIT; | Confirma a transação atual |
| ROLLBACK; | Desfaz a transação atual |
| EXIT; ou EOF | Sai confirmando alterações pendentes |
| QUIT; | Sai desfazendo alterações pendentes |
| SET AUTODDL OFF; | Desliga confirmação automática de DDL |
| SET AUTODDL ON; | Padrão do isql: confirma DDL automaticamente |

Confirme explicitamente antes de sair; não depender de comportamento de outro cliente. DDL de objetos no Firebird é transacional, mas um cliente pode confirmar automaticamente. Metadados ainda não confirmados também podem causar problemas de dependência e visibilidade. Separe a criação do esquema da carga de dados por COMMIT, como no arquivo 08. Valores consumidos por sequences não voltam com ROLLBACK; DROP DATABASE não é desfeito. [Manual isql, Transaction Handling, Script Handling, EXIT, QUIT, SET AUTODDL e SET BAIL](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html).

## Como ler uma falha

Leia toda a cadeia: SQLSTATE, mensagem principal e detalhes de objeto/constraint. Um erro DDL pode conter uma mensagem genérica e um código específico depois. SQLCODE é um agrupamento legado (desaconselhado para código novo); GDSCODE numérico/simbólico identifica a condição do motor. Não há relação um para um entre SQLCODE e GDSCODE. isql normalmente imprime SQLSTATE e mensagens; um driver ou ferramentas de diagnóstico podem expor o vetor de status/GDSCODE.

Os pares abaixo são os do catálogo oficial, não uma promessa de que todo cliente mostrará apenas esse código:

| SQLCODE | GDSCODE / símbolo | Sinal observado e correção |
|---|---|---|
| -104 | 335544634 / dsql_token_unk_err | Token desconhecido: rever vírgulas, parênteses, terminador e sintaxe de outro SGBD |
| -204 | 335544580 / dsql_relation_err | Tabela desconhecida: conferir conexão, nome, aspas e COMMIT de criação |
| -206 | 335544578 / dsql_field_err | Coluna desconhecida: conferir grafia e identificador delimitado |
| -607 | 335544351 / no_meta_update | Atualização de metadados falhou: ler a causa seguinte; não é diagnóstico suficiente |
| -601 | 335544646 / db_or_file_exists | Arquivo de banco já existe: conectar ao existente ou escolher caminho novo |
| -901 | 336068740 / dyn_dup_table | Tabela já existe: revisar migração; não trocar automaticamente por RECREATE |
| -383 | 336068814 / dyn_dependency_exists | Coluna tem dependência: alterar/remover objeto dependente antes |
| -617 | 335544544 / cnstrnt_fld_rename | Renomeação impedida por constraint: planejar retirada e recriação |
| -551 | 335544352 / no_priv | Privilégio insuficiente: usar proprietário ou obter o privilégio necessário |
| -803 | 335544665 / unique_key_violation | Violação de PK/UNIQUE: corrigir duplicidades antes de ADD CONSTRAINT |
| -803 | 335544349 / no_dup | Duplicidade em índice UNIQUE avulso, inclusive parcial: conferir a chave e as linhas ativas |
| -530 | 335544466 / foreign_key | Referência inválida: corrigir órfãos ou operação no pai |
| -297 | 335544558 / check_constraint | Regra CHECK violada: corrigir dados/valores sem enfraquecer a regra por conveniência |
| -625 | 335544347 / not_valid | Valor incompatível com validação, frequentemente NULL proibido: preencher dados |
| -901 | 335544510 / lock_timeout | Espera por lock expirou: coordenar transações e tentar em janela apropriada |
| -104 | 335544798 / depend_on_uncommitted_rel | Dependência indireta em metadados não confirmados: ROLLBACK e executar migração com commits planejados |

[Catálogo Firebird 5, SQLCODE e GDSCODE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-appx02-sqlcodes.html). Falhas de sistema de arquivos, conexão e autenticação têm outras cadeias: conferir caminho NO SERVIDOR, pasta existente, conta do serviço, host/porta e credenciais. Não confundir senha errada com falta de privilégio DDL.

## Diagnósticos reproduzíveis

Após o arquivo 08, execute isoladamente (falhas intencionais):

~~~sql
-- Nome inexistente: Table unknown
SELECT * FROM TABELA_QUE_NAO_EXISTE;
-- Token de outro SGBD
USE biblioteca;
-- Tabela duplicada (a cadeia pode começar por mensagem genérica)
CREATE TABLE ALUNO (X INTEGER);
-- Dependência de constraints
ALTER TABLE ALUNO ALTER COLUMN ID TO CODIGO;
~~~

Antes de criar uma restrição, procure dados conflitantes:

~~~sql
SELECT MATRICULA, COUNT(*) AS QUANTIDADE FROM ALUNO
GROUP BY MATRICULA HAVING COUNT(*) > 1;
SELECT E.ID FROM EMPRESTIMO E
LEFT JOIN ALUNO A ON A.ID = E.ALUNO_ID
WHERE A.ID IS NULL;
SELECT ID FROM EMPRESTIMO WHERE PREVISTO_EM < EMPRESTADO_EM;
~~~

No banco do arquivo 08, todas retornam zero linhas. Não alterar diretamente tabelas RDB$ para contornar dependências.

## Modelo e limites da biblioteca

ALUNO → ALUNO_TELEFONE é 1:N; EDITORA → LIVRO é 1:N opcional no livro; LIVRO ↔ AUTOR é N:N por LIVRO_AUTOR; ALUNO e LIVRO têm histórico 1:N com EMPRESTIMO. Telefones não são lista em uma célula e autores não são colunas AUTOR1/AUTOR2. A ordem de autoria depende da associação. Nomes e outros atributos dos pais não são copiados para empréstimos.

Premissa didática: existe um exemplar por edição/ISBN cadastrada. Uma biblioteca com múltiplos exemplares requer separar LIVRO (edição) e EXEMPLAR (tombo), referenciando EXEMPLAR no empréstimo. Email tem unicidade literal sob a collation usada, não valida formato completo. ISBN e telefone validam formato numérico; ISBN não valida dígito verificador. Limite de ano é regra fixa do laboratório. A FK não verifica se ALUNO está ativo; essa regra exige lógica adicional. A unicidade parcial de empréstimo aberto, por outro lado, é garantida no banco inclusive sob concorrência.
