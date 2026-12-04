# Evoluir ou remover tabelas

## ALTER TABLE: roteiro executável

Este laboratório tem nomes próprios e deve ser executado em ordem, uma vez:

~~~sql
SET AUTODDL OFF;
CREATE TABLE MIGRACAO_DEMO (
    ID INTEGER NOT NULL,
    DESCRICAO VARCHAR(40),
    CONSTRAINT PK_MIGRACAO_DEMO PRIMARY KEY (ID)
);
COMMIT;
ALTER TABLE MIGRACAO_DEMO ADD OBSERVACAO VARCHAR(80);
ALTER TABLE MIGRACAO_DEMO ALTER COLUMN OBSERVACAO TYPE VARCHAR(160);
ALTER TABLE MIGRACAO_DEMO ALTER COLUMN OBSERVACAO TO NOTA;
ALTER TABLE MIGRACAO_DEMO ALTER COLUMN NOTA POSITION 2;
ALTER TABLE MIGRACAO_DEMO ADD CONSTRAINT CK_MIGRACAO_DESC
    CHECK (DESCRICAO IS NULL OR CHAR_LENGTH(TRIM(DESCRICAO)) > 0);
COMMIT;
SHOW TABLE MIGRACAO_DEMO;
ALTER TABLE MIGRACAO_DEMO DROP CONSTRAINT CK_MIGRACAO_DESC;
ALTER TABLE MIGRACAO_DEMO DROP NOTA;
COMMIT;
~~~

Sintaxe correta para posição: `ALTER TABLE tabela ALTER COLUMN coluna POSITION n`. Não existe `ALTER POSITION` isolado. Posições começam em 1; isso muda a ordem lógica exibida e de SELECT *, não reorganiza fisicamente os registros. Use listas explícitas de colunas no código da aplicação.

## Cuidados e restrições

| Mudança | Verificação antes de executar |
|---|---|
| ADD coluna NOT NULL | Tabela com dados precisa de valor válido; prefira migração em etapas |
| ALTER COLUMN ... TYPE | Não reduzir comprimento, precisão ou capacidade com risco de perda; conversão deve ser permitida |
| Tipo de coluna em PK/FK/UNIQUE | Firebird bloqueia; planejar retirada e recriação das constraints envolvidas |
| ALTER COLUMN ... TO | Nome novo livre; não renomear coluna envolvida em constraints, view ou módulo PSQL dependente |
| DROP coluna | Remover ou adaptar constraints, índices, views e rotinas dependentes antes |
| ADD CONSTRAINT | Dados existentes precisam satisfazer a regra |
| SET NOT NULL | Corrigir NULLs existentes antes |

Arrays não podem ter seu tipo base ou dimensionalidade alterados por essa operação. Mudanças podem exigir locks de metadados; finalizar transações antigas e coordenar os outros clientes. Há contador de versões de formato por tabela, com limite de 255 alterações que incrementam o contador; migrações extensas podem exigir backup/restore. Nem toda alteração o incrementa (posição, por exemplo, não). [Referência 5.0, ALTER TABLE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html#fblangref50-ddl-tbl-alter).

Exemplo de migração gradual, após o laboratório acima:

~~~sql
ALTER TABLE MIGRACAO_DEMO ADD ATIVO BOOLEAN;
COMMIT;
UPDATE MIGRACAO_DEMO SET ATIVO = TRUE WHERE ATIVO IS NULL;
COMMIT;
ALTER TABLE MIGRACAO_DEMO ALTER COLUMN ATIVO SET DEFAULT TRUE;
ALTER TABLE MIGRACAO_DEMO ALTER COLUMN ATIVO SET NOT NULL;
COMMIT;
~~~

ADD CONSTRAINT e DROP CONSTRAINT:

~~~sql
ALTER TABLE MIGRACAO_DEMO ADD CONSTRAINT UQ_MIGRACAO_DESC
    UNIQUE (DESCRICAO);
COMMIT;
ALTER TABLE MIGRACAO_DEMO DROP CONSTRAINT UQ_MIGRACAO_DESC;
COMMIT;
~~~

Para NOT NULL, use ALTER COLUMN ... SET NOT NULL ou DROP NOT NULL; não use DROP CONSTRAINT esperando remover uma PK e automaticamente liberar NULL na coluna. Confirme a nulabilidade resultante com SHOW TABLE.

## DROP TABLE e dependências

~~~sql
DROP TABLE MIGRACAO_DEMO;
COMMIT;
~~~

Remove estrutura e dados. Índices e triggers da própria tabela são removidos, mas referências externas, como uma FK de outra tabela ou uma view dependente, podem bloquear. Remova primeiro as dependências deliberadamente. Firebird 5 não oferece DROP TABLE ... CASCADE para apagar todo o grafo.

Na biblioteca, uma ordem de desmontagem é EMPRESTIMO, LIVRO_AUTOR, ALUNO_TELEFONE, LIVRO, AUTOR, EDITORA, ALUNO; depois os domains. Use somente numa cópia descartável. [Referência, DROP TABLE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html#fblangref50-ddl-tbl-drop).

## RECREATE e CREATE OR ALTER não são sinônimos

~~~sql
RECREATE TABLE RASCUNHO_DEMO (ID INTEGER PRIMARY KEY, TEXTO VARCHAR(20));
COMMIT;
INSERT INTO RASCUNHO_DEMO VALUES (1, 'Descartavel');
COMMIT;
RECREATE TABLE RASCUNHO_DEMO (ID INTEGER PRIMARY KEY, TEXTO VARCHAR(40));
COMMIT;
SELECT COUNT(*) FROM RASCUNHO_DEMO; -- 0: os dados antigos se perderam
~~~

RECREATE TABLE cria se não existir; se existir, elimina e recria. Dependências podem impedir a operação. Não usar como estratégia de migração de dados.

**Não existe CREATE OR ALTER TABLE nem CREATE OR ALTER INDEX no Firebird 5.** A forma existe para objetos específicos, como VIEW, PROCEDURE, TRIGGER, FUNCTION, PACKAGE, EXCEPTION e SEQUENCE. Exemplo testável sobre o rascunho:

~~~sql
CREATE OR ALTER VIEW VW_RASCUNHO_DEMO AS
    SELECT ID, TEXTO FROM RASCUNHO_DEMO;
COMMIT;
~~~

[Referência, RECREATE TABLE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html#fblangref50-ddl-tbl-recreate); [CREATE OR ALTER VIEW](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-ddl-view-crtoralter).
