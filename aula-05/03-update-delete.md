# UPDATE, DELETE e desfazer no isql

## Selecionar antes de alterar
UPDATE atribui valores com SET; WHERE limita o conjunto. Sem WHERE e sem ROWS, altera todas as linhas. DELETE remove linhas; nas mesmas condições, remove todas. Fontes: [UPDATE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-update.html); [DELETE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-delete.html).

Prática proposta: confira os IDs com o mesmo predicado antes da alteração.

```sql
SELECT ID_LIVRO, PRECO FROM LIVRO WHERE ID_LIVRO = 2;

UPDATE LIVRO
SET PRECO = PRECO + 5
WHERE ID_LIVRO = 2
RETURNING ID_LIVRO, OLD.PRECO AS ANTES, NEW.PRECO AS DEPOIS;

SELECT ID_LIVRO, PRECO FROM LIVRO WHERE ID_LIVRO = 2;
ROLLBACK;
SELECT ID_LIVRO, PRECO FROM LIVRO WHERE ID_LIVRO = 2;
```

Sobre a carga intacta, espera-se 50 antes, 55 durante e 50 após ROLLBACK. Dedução didática, não saída executada. RETURNING de UPDATE permite OLD/NEW; nomes sem prefixo retornam o novo valor. Fonte: [RETURNING](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-update.html).

## Exclusão de uma linha de teste
```sql
INSERT INTO ALUNO (ID_ALUNO, NOME, EMAIL, ATIVO)
VALUES (90, 'Teste', NULL, FALSE);
DELETE FROM ALUNO
WHERE ID_ALUNO = 90
RETURNING ID_ALUNO, NOME;
ROLLBACK;
```

DELETE ... RETURNING informa dados removidos. UPDATE e DELETE pesquisados podem retornar zero ou mais linhas em DSQL no Firebird 5; PSQL mantém a restrição de singleton. Fontes: [RETURNING](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-update.html); [RETURNING](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-delete.html). Clientes antigos podem exigir adaptação ao cursor retornado; confira o driver, sem presumir compatibilidade. Fonte: [§9.3](https://ib-aid.com/download/docs/2024/detailednewfeaturesoffirebird5.html).

## Demonstração do perigo sem WHERE
Execute somente no laboratório, sem trabalho pendente. Os comandos estão comentados para evitar execução por cópia automática:

```sql
-- UPDATE LIVRO SET PRECO = 0 RETURNING ID_LIVRO, PRECO;
-- ROLLBACK;
-- DELETE FROM EMPRESTIMO RETURNING ID_EMPRESTIMO;
-- ROLLBACK;
```

Uma FK pode impedir a exclusão de pais referenciados, conforme a ação referencial definida; ela não substitui WHERE. Neste esquema não há ON DELETE CASCADE. Fonte: [restrições referenciais](https://www.firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html); decisão de esquema no arquivo 01.

## Controle no isql
O isql inicia transações conforme necessário. AUTODDL controla confirmação de DDL, **não** confirmação automática de DML. EXIT confirma trabalho pendente e sai; QUIT desfaz trabalho pendente e sai. Fonte: [manual, Ending a Session e SET AUTODDL](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html).

Roteiro em sessão exclusiva de laboratório:

```sql
SHOW VERSION;
SHOW SQL DIALECT;
SET SQL DIALECT 3;
SET COUNT ON;
-- Comece sem alterações pendentes de outros exercícios.
UPDATE LIVRO SET PRECO = 55 WHERE ID_LIVRO = 2;
SELECT ID_LIVRO, PRECO FROM LIVRO WHERE ID_LIVRO = 2;
ROLLBACK;
SELECT ID_LIVRO, PRECO FROM LIVRO WHERE ID_LIVRO = 2;
-- Se a intenção for salvar uma alteração revisada, use COMMIT.
```

ROLLBACK afeta a transação inteira, não apenas o último comando. Para desfazer uma parte, use SAVEPOINT e ROLLBACK TO SAVEPOINT. Fonte: [transações e savepoints](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-transacs.html).

```sql
SAVEPOINT AJUSTE;
UPDATE LIVRO SET PRECO = 55 WHERE ID_LIVRO = 2;
ROLLBACK TO SAVEPOINT AJUSTE;
ROLLBACK;
```

No SET com várias atribuições, expressões à direita usam os valores antigos da linha. Fonte: [SET](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-update.html). Não interprete SET como instruções sequenciais de uma linguagem imperativa.
