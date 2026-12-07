# INSERT — acrescentar e conciliar dados

Pré-requisito: esquema do arquivo 01. Execute as demonstrações de alteração isoladamente e termine com ROLLBACK para preservar a base dos exercícios.

## Colunas explícitas e valores
A posição dos valores corresponde à lista de colunas. VALUES insere uma linha; INSERT ... SELECT insere zero ou mais. Omissões usam default ou NULL, sujeitos às restrições. Fonte: [INSERT 5.0](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-insert.html).

```sql
INSERT INTO EDITORA (ID_EDITORA, NOME)
VALUES (90, 'Editora de teste')
RETURNING ID_EDITORA, NOME;
ROLLBACK;
```

Escrever a lista de colunas é uma recomendação didática: deixa explícita a correspondência e reduz dependência da ordem física das colunas. Não confunda omitir coluna com fornecer NULL; NULL não solicita DEFAULT. Fonte da distinção: [INSERT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-insert.html).

## Várias linhas: sintaxe do Firebird 5
Não use `VALUES (90, 'A'), (91, 'B')`: a gramática 5.0 aceita apenas uma lista em VALUES. Use comandos separados ou uma consulta. Fonte: [gramática de INSERT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-insert.html).

```sql
INSERT INTO EDITORA (ID_EDITORA, NOME) VALUES (90, 'A');
INSERT INTO EDITORA (ID_EDITORA, NOME) VALUES (91, 'B');
ROLLBACK;

INSERT INTO EDITORA (ID_EDITORA, NOME)
SELECT 90, CAST('A' AS VARCHAR(80)) FROM RDB$DATABASE
UNION ALL
SELECT 91, CAST('B' AS VARCHAR(80)) FROM RDB$DATABASE
RETURNING ID_EDITORA, NOME;
ROLLBACK;
```

A consulta fornece duas colunas compatíveis com o destino. RDB$DATABASE é a relação de uma linha usada nos exemplos oficiais para expressões sem tabela de usuário. Fontes: [INSERT ... SELECT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-insert.html); [exemplos de expressões](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-commons.html).

Exemplo de origem em tabela, sem duplicar chaves:
```sql
INSERT INTO EDITORA (ID_EDITORA, NOME)
SELECT ID_EDITORA + 100, NOME || ' - copia'
FROM EDITORA
WHERE ID_EDITORA BETWEEN 1 AND 3
RETURNING ID_EDITORA, NOME;
ROLLBACK;
```

## RETURNING e versões
No Firebird 5, em DSQL, INSERT ... SELECT ... RETURNING pode devolver várias linhas; VALUES ... RETURNING mantém retorno de uma linha. Em PSQL, retorno de várias linhas continua causando erro de singleton; INTO pertence a PSQL. O retorno reflete alterações de triggers BEFORE. Fonte: [RETURNING 5.0](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-insert.html). A mudança de tratamento pelo cliente também é discutida em [Detailed New Features, §9.3](https://ib-aid.com/download/docs/2024/detailednewfeaturesoffirebird5.html); não transponha exemplos antigos sem conferir a versão.

RETURNING não substitui COMMIT: são responsabilidades distintas. Fonte: [transações](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-transacs.html).

## UPDATE OR INSERT
Corresponde por MATCHING, ou pela PK quando MATCHING é omitido. Sem PK, MATCHING é obrigatório. A comparação admite dois NULL como correspondentes; mais de um registro pode ser atualizado. Fonte: [UPDATE OR INSERT 5.0](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-update-or-insert.html).

```sql
UPDATE OR INSERT INTO EDITORA (ID_EDITORA, NOME)
VALUES (2, 'Horizonte revisada')
MATCHING (ID_EDITORA)
RETURNING ID_EDITORA, NOME;
ROLLBACK;
```

MATCHING não cria unicidade. Neste exemplo, a PK é que garante um único destino. Fonte: [semântica de correspondência](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-update-or-insert.html); [PRIMARY KEY](https://www.firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html). Evite escolher um nome não único como chave de correspondência.

## MERGE
USING fornece a origem; ON define correspondência; WHEN decide a ação. MATCHED admite UPDATE ou DELETE; NOT MATCHED admite INSERT. O Firebird 5 também possui NOT MATCHED BY SOURCE para tratar destinos sem origem. As cláusulas são verificadas em ordem; múltiplas origens para uma mesma linha alvo podem causar erro. Fonte: [MERGE 5.0](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-merge.html).

```sql
MERGE INTO EDITORA E
USING (
  SELECT 2 AS ID_EDITORA,
         CAST('Horizonte revisada' AS VARCHAR(80)) AS NOME
  FROM RDB$DATABASE
) S
ON E.ID_EDITORA = S.ID_EDITORA
WHEN MATCHED THEN
  UPDATE SET E.NOME = S.NOME
WHEN NOT MATCHED THEN
  INSERT (ID_EDITORA, NOME) VALUES (S.ID_EDITORA, S.NOME)
RETURNING E.ID_EDITORA, E.NOME;
ROLLBACK;
```

Escolha didática: UPDATE OR INSERT é curto para uma entrada por chave; MERGE permite regras diferentes por condição. Com ON baseado em `=`, NULL não corresponde a NULL; não presuma a mesma regra de MATCHING. Fontes: [MERGE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-merge.html); [comparações](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html).
