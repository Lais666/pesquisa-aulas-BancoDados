# Aula 08 — 20 exercícios com gabarito

Firebird **5.0**, SQL Dialect **3**. Pesquisa em **07/12/2026**. Enunciados, carga e soluções autorais. **[NÃO CONFIRMADO — execução]** SQL revisado contra a documentação, sem execução em servidor Firebird 5. Resultados esperados foram deduzidos da carga abaixo; não são registros reais do usuário.

Fontes de cada solução identificadas por códigos em [fontes.md](fontes.md). Use exatamente o contrato de [01](01-subconsultas.md). Não substitua os nomes pelas variantes de aulas anteriores.

## Preparação opcional e reproduzível

A lista de colunas enviada não define tipos ou constraints. O DDL abaixo é uma **proposta didática explícita**, para banco novo/vazio de laboratório já conectado no isql. Não execute sobre um banco que já contém essas tabelas. Não há DROP ou limpeza automática.

```sql
SET SQL DIALECT 3;
SET AUTODDL OFF;

CREATE TABLE ALUNO (
    MATRICULA VARCHAR(20) NOT NULL PRIMARY KEY,
    NOME VARCHAR(120) NOT NULL
);

CREATE TABLE EDITORA (
    ID INTEGER NOT NULL PRIMARY KEY,
    NOME VARCHAR(120) NOT NULL
);

CREATE TABLE LIVRO (
    ID INTEGER NOT NULL PRIMARY KEY,
    TITULO VARCHAR(160) NOT NULL,
    EDITORA_ID INTEGER,
    ANO SMALLINT,
    PRECO NUMERIC(10,2),
    CONSTRAINT FK_LIVRO_EDITORA FOREIGN KEY (EDITORA_ID)
        REFERENCES EDITORA (ID)
);

CREATE TABLE EMPRESTIMO (
    ID INTEGER NOT NULL PRIMARY KEY,
    MATRICULA VARCHAR(20) NOT NULL,
    LIVRO_ID INTEGER NOT NULL,
    DATA_EMP DATE NOT NULL,
    DATA_DEV DATE,
    CONSTRAINT FK_EMP_ALUNO FOREIGN KEY (MATRICULA)
        REFERENCES ALUNO (MATRICULA),
    CONSTRAINT FK_EMP_LIVRO FOREIGN KEY (LIVRO_ID)
        REFERENCES LIVRO (ID)
);
COMMIT;

INSERT INTO ALUNO (MATRICULA, NOME) VALUES ('A001', 'Ana');
INSERT INTO ALUNO (MATRICULA, NOME) VALUES ('A002', 'Bruno');
INSERT INTO ALUNO (MATRICULA, NOME) VALUES ('A003', 'Carla');
INSERT INTO ALUNO (MATRICULA, NOME) VALUES ('A004', 'Diego');

INSERT INTO EDITORA (ID, NOME) VALUES (1, 'Aurora');
INSERT INTO EDITORA (ID, NOME) VALUES (2, 'Horizonte');
INSERT INTO EDITORA (ID, NOME) VALUES (3, 'Sem livros');

INSERT INTO LIVRO (ID, TITULO, EDITORA_ID, ANO, PRECO)
VALUES (1, 'SQL', 1, 2024, 80.00);
INSERT INTO LIVRO (ID, TITULO, EDITORA_ID, ANO, PRECO)
VALUES (2, 'Modelagem', 1, 2021, 120.00);
INSERT INTO LIVRO (ID, TITULO, EDITORA_ID, ANO, PRECO)
VALUES (3, 'Redes', 2, 2020, 60.00);
INSERT INTO LIVRO (ID, TITULO, EDITORA_ID, ANO, PRECO)
VALUES (4, 'Dados', 2, 2025, NULL);
INSERT INTO LIVRO (ID, TITULO, EDITORA_ID, ANO, PRECO)
VALUES (5, 'Logica', NULL, 2019, 40.00);
INSERT INTO LIVRO (ID, TITULO, EDITORA_ID, ANO, PRECO)
VALUES (6, 'Firebird', 2, 2026, 100.00);

INSERT INTO EMPRESTIMO (ID, MATRICULA, LIVRO_ID, DATA_EMP, DATA_DEV)
VALUES (1, 'A001', 1, DATE '2026-12-01', NULL);
INSERT INTO EMPRESTIMO (ID, MATRICULA, LIVRO_ID, DATA_EMP, DATA_DEV)
VALUES (2, 'A001', 2, DATE '2026-11-01', DATE '2026-11-10');
INSERT INTO EMPRESTIMO (ID, MATRICULA, LIVRO_ID, DATA_EMP, DATA_DEV)
VALUES (3, 'A002', 3, DATE '2026-11-02', DATE '2026-11-12');
INSERT INTO EMPRESTIMO (ID, MATRICULA, LIVRO_ID, DATA_EMP, DATA_DEV)
VALUES (4, 'A003', 1, DATE '2026-10-01', DATE '2026-10-10');
INSERT INTO EMPRESTIMO (ID, MATRICULA, LIVRO_ID, DATA_EMP, DATA_DEV)
VALUES (5, 'A003', 4, DATE '2026-12-02', NULL);
COMMIT;
```

Confira ALUNO = 4, EDITORA = 3, LIVRO = 6 e EMPRESTIMO = 5. Se qualquer comando falhar, examine a falha e desfaça a transação pendente; não continue confirmando uma preparação parcial.

Os exercícios 1–14 só leem. Os 15–16 criam views. Os 17–18 desfazem as mudanças de preço. O 19 confirma uma mudança e inclui restauração. O 20 usa duas sessões e desfaz as alterações. Execute cada teste isoladamente; não junte todos os blocos em um único script, pois há erros intencionais.

## Enunciados

1. **Escalar:** liste livros com preço acima da média global, ignorando preços desconhecidos.
2. **Escalar correlacionada:** mostre cada livro e o nome de sua editora por subconsulta na projeção, preservando livros sem editora.
3. **IN:** liste alunos que possuem algum empréstimo em aberto.
4. **EXISTS:** liste alunos que possuem qualquer empréstimo no histórico.
5. **NOT EXISTS:** liste alunos que nunca emprestaram.
6. **Antijunção filtrada:** liste alunos sem empréstimo em aberto, inclusive quem tem apenas devoluções.
7. **ANY e SOME:** liste livros mais caros que pelo menos um preço conhecido da editora 2; explique a troca por SOME.
8. **ALL:** liste livros mais caros que todos os preços conhecidos da editora 2; exija ao menos um preço de referência.
9. **Correlação por grupo:** liste livros acima da média da própria editora; exclua livros sem editora.
10. **Derivada no FROM:** liste alunos com dois ou mais empréstimos no histórico, mostrando a contagem.
11. **WITH:** mostre todos os alunos com a quantidade total de empréstimos, incluindo zero.
12. **WITH RECURSIVE:** gere os anos de 2020 a 2026 e conte livros em cada ano, incluindo anos sem livros.
13. **NULL:** explique por que NOT IN pode falhar ao buscar editoras sem livros e escreva uma solução correta.
14. **Singleton:** diagnostique uma subconsulta escalar que retorna todos os preços da editora 1 e corrija para obter o maior preço dessa editora.
15. **View de relatório:** crie ou altere uma view de empréstimos em aberto com ID do empréstimo, matrícula, aluno, livro e DATA_EMP. Consulte e avalie sua atualização automática.
16. **View e CHECK OPTION:** crie view atualizável de livros com ANO >= 2020. Compare mudar o livro 1 para 2019 com e sem CHECK OPTION, desfazendo cada teste.
17. **Savepoint:** acrescente 10 ao preço do livro 1, marque o ponto, acrescente 20, volte ao ponto, libere-o e desfaça toda a transação. Explique os preços.
18. **RELEASE ONLY:** crie dois savepoints e demonstre que liberar somente o primeiro conserva o segundo. Explique o resultado sem ONLY.
19. **Isolamento:** em duas sessões, compare duas leituras de A entre as quais B altera e confirma o preço. Contraste SNAPSHOT com READ COMMITTED READ CONSISTENCY e explique COMMIT RETAIN.
20. **Concorrência:** reproduza um conflito NO WAIT e um ciclo de espera com WAIT; descreva limpeza e tratamento correto.

## Gabarito comentado

### 01 — Média global

```sql
SELECT l.ID, l.TITULO, l.PRECO
FROM LIVRO l
WHERE l.PRECO > (SELECT AVG(x.PRECO) FROM LIVRO x)
ORDER BY l.ID;
```

Média = (80 + 120 + 60 + 40 + 100) / 5 = 80. Esperados IDs **2 e 6**. AVG ignora NULL; não transforma preço desconhecido em zero. Fontes: F1 e F11.

### 02 — Nome da editora por escalar

```sql
SELECT l.ID, l.TITULO,
       (SELECT e.NOME
        FROM EDITORA e
        WHERE e.ID = l.EDITORA_ID) AS EDITORA
FROM LIVRO l
ORDER BY l.ID;
```

Esperadas seis linhas. Livro 5 tem EDITORA NULL. A PK da preparação garante uma linha no máximo para cada busca. Fontes: F1.

### 03 — Alunos com empréstimos abertos por IN

```sql
SELECT a.MATRICULA, a.NOME
FROM ALUNO a
WHERE a.MATRICULA IN (
    SELECT em.MATRICULA
    FROM EMPRESTIMO em
    WHERE em.DATA_DEV IS NULL
)
ORDER BY a.MATRICULA;
```

Esperados **A001 e A003**. Duplicatas internas não multiplicam a linha externa. Fontes: F2.

### 04 — Alunos com histórico por EXISTS

```sql
SELECT a.MATRICULA, a.NOME
FROM ALUNO a
WHERE EXISTS (
    SELECT 1
    FROM EMPRESTIMO em
    WHERE em.MATRICULA = a.MATRICULA
)
ORDER BY a.MATRICULA;
```

Esperados **A001, A002 e A003**. A correlação é indispensável. Fontes: F1 e F2.

### 05 — Alunos sem histórico

```sql
SELECT a.MATRICULA, a.NOME
FROM ALUNO a
WHERE NOT EXISTS (
    SELECT 1 FROM EMPRESTIMO em
    WHERE em.MATRICULA = a.MATRICULA
)
ORDER BY a.MATRICULA;
```

Esperado **A004 / Diego**. Fontes: F2.

### 06 — Alunos sem empréstimo aberto

```sql
SELECT a.MATRICULA, a.NOME
FROM ALUNO a
WHERE NOT EXISTS (
    SELECT 1 FROM EMPRESTIMO em
    WHERE em.MATRICULA = a.MATRICULA
      AND em.DATA_DEV IS NULL
)
ORDER BY a.MATRICULA;
```

Esperados **A002 e A004**. Filtrar DATA_DEV IS NULL dentro da antijunção procura ausência de abertos, sem exigir ausência de todo o histórico. Fontes: F2.

### 07 — ANY / SOME

```sql
SELECT l.ID, l.TITULO, l.PRECO
FROM LIVRO l
WHERE l.PRECO > ANY (
    SELECT x.PRECO
    FROM LIVRO x
    WHERE x.EDITORA_ID = 2 AND x.PRECO IS NOT NULL
)
ORDER BY l.ID;
```

Preços de referência: 60 e 100. Esperados **1, 2 e 6**. Basta superar 60. Trocar ANY por SOME mantém a semântica. Sem preços de referência, nenhum livro passa. Fontes: F2 e F9.

### 08 — ALL e referência obrigatória

```sql
SELECT l.ID, l.TITULO, l.PRECO
FROM LIVRO l
WHERE l.PRECO IS NOT NULL
  AND EXISTS (
      SELECT 1 FROM LIVRO x
      WHERE x.EDITORA_ID = 2 AND x.PRECO IS NOT NULL
  )
  AND l.PRECO > ALL (
      SELECT x.PRECO FROM LIVRO x
      WHERE x.EDITORA_ID = 2 AND x.PRECO IS NOT NULL
  )
ORDER BY l.ID;
```

Esperado **2**, preço 120. EXISTS impede aceitar todos os livros quando não há referência; ALL sozinho seria TRUE no conjunto vazio. Fontes: F2 e F9.

### 09 — Média da própria editora

```sql
SELECT l.ID, l.TITULO, l.PRECO
FROM LIVRO l
WHERE l.EDITORA_ID IS NOT NULL
  AND l.PRECO > (
      SELECT AVG(x.PRECO)
      FROM LIVRO x
      WHERE x.EDITORA_ID = l.EDITORA_ID
  )
ORDER BY l.ID;
```

Aurora: média 100; Horizonte: média 80. Esperados **2 e 6**. Fontes: F1 e F11.

### 10 — Derivada com contagem

```sql
SELECT a.MATRICULA, a.NOME, d.QTD
FROM ALUNO a
JOIN (
    SELECT em.MATRICULA, COUNT(*) AS QTD
    FROM EMPRESTIMO em
    GROUP BY em.MATRICULA
) d ON d.MATRICULA = a.MATRICULA
WHERE d.QTD >= 2
ORDER BY a.MATRICULA;
```

Esperados **A001 = 2 e A003 = 2**. O alias QTD nomeia a coluna agregada da derivada. Fontes: F3 e F11.

### 11 — CTE e zero

```sql
WITH TOTAIS AS (
    SELECT em.MATRICULA, COUNT(*) AS QTD
    FROM EMPRESTIMO em
    GROUP BY em.MATRICULA
)
SELECT a.MATRICULA, a.NOME, COALESCE(t.QTD, 0) AS QTD
FROM ALUNO a
LEFT JOIN TOTAIS t ON t.MATRICULA = a.MATRICULA
ORDER BY a.MATRICULA;
```

Esperados **A001 = 2, A002 = 1, A003 = 2, A004 = 0**. O LEFT JOIN preserva Diego e COALESCE converte ausência de grupo em zero. Fontes: F3 e F11.

### 12 — Anos por recursão

```sql
WITH RECURSIVE ANOS (ANO) AS (
    SELECT CAST(2020 AS INTEGER)
    FROM RDB$DATABASE
    UNION ALL
    SELECT a.ANO + 1
    FROM ANOS a
    WHERE a.ANO < 2026
)
SELECT a.ANO, COUNT(l.ID) AS QTD
FROM ANOS a
LEFT JOIN LIVRO l ON l.ANO = a.ANO
GROUP BY a.ANO
ORDER BY a.ANO;
```

Esperados:

| ANO | QTD |
|---:|---:|
| 2020 | 1 |
| 2021 | 1 |
| 2022 | 0 |
| 2023 | 0 |
| 2024 | 1 |
| 2025 | 1 |
| 2026 | 1 |

COUNT(l.ID) conta correspondências, não a linha preservada do ano. A agregação fica fora do membro recursivo. Fontes: F3 e F11.

### 13 — NOT IN contaminado por NULL

```sql
-- Consulta de diagnóstico, semanticamente inadequada para o objetivo:
SELECT e.ID, e.NOME
FROM EDITORA e
WHERE e.ID NOT IN (SELECT l.EDITORA_ID FROM LIVRO l)
ORDER BY e.ID;
```

Com a carga, retorna **zero linhas**. A editora 3 não encontra correspondência, mas o conjunto contém NULL por causa do livro 5. O teste resulta em UNKNOWN.

```sql
SELECT e.ID, e.NOME
FROM EDITORA e
WHERE NOT EXISTS (
    SELECT 1 FROM LIVRO l WHERE l.EDITORA_ID = e.ID
)
ORDER BY e.ID;
```

Esperado **3 / Sem livros**. Outra solução é remover NULL da subconsulta do NOT IN, já que e.ID é PK não NULL. Fontes: F2 e F9.

### 14 — Singleton e correção

```sql
-- ERRO INTENCIONAL, executar separadamente:
SELECT
    (SELECT l.PRECO FROM LIVRO l WHERE l.EDITORA_ID = 1) AS PRECO
FROM RDB$DATABASE;
```

A subconsulta produz 80 e 120: várias linhas em contexto escalar. A pergunta corrigida pede um agregado:

```sql
SELECT
    (SELECT MAX(l.PRECO) FROM LIVRO l WHERE l.EDITORA_ID = 1) AS MAIOR_PRECO
FROM RDB$DATABASE;
```

Esperado **120**. MAX resolve porque o enunciado foi definido como máximo; não serve para mascarar uma chave duplicada. Fontes: F1, F10 e F11.

### 15 — View de relatório

```sql
CREATE OR ALTER VIEW VW_REL_ABERTOS (
    ID, MATRICULA, ALUNO, LIVRO, DATA_EMP
) AS
SELECT em.ID, em.MATRICULA, a.NOME, l.TITULO, em.DATA_EMP
FROM EMPRESTIMO em
JOIN ALUNO a ON a.MATRICULA = em.MATRICULA
JOIN LIVRO l ON l.ID = em.LIVRO_ID
WHERE em.DATA_DEV IS NULL;
COMMIT;

SELECT ID, MATRICULA, ALUNO, LIVRO, DATA_EMP
FROM VW_REL_ABERTOS
ORDER BY ID;
```

Esperados empréstimos **1 (Ana / SQL)** e **5 (Carla / Dados)**. Não é automaticamente atualizável por envolver várias tabelas. Triggers poderiam definir encaminhamento de DML, mas não foram criados. Fontes: F4.

### 16 — View atualizável e CHECK OPTION

Primeiro, crie sem verificação:

```sql
CREATE OR ALTER VIEW VW_LIVROS_2020 (
    ID, TITULO, EDITORA_ID, ANO, PRECO
) AS
SELECT l.ID, l.TITULO, l.EDITORA_ID, l.ANO, l.PRECO
FROM LIVRO l
WHERE l.ANO >= 2020;
COMMIT;

UPDATE VW_LIVROS_2020 SET ANO = 2019 WHERE ID = 1;
SELECT ID, ANO FROM LIVRO WHERE ID = 1;
SELECT ID FROM VW_LIVROS_2020 WHERE ID = 1;
ROLLBACK;
```

Na mesma transação, a tabela mostra 2019 e a view não mostra o livro 1. ROLLBACK restaura 2024.

Depois acrescente a verificação:

```sql
CREATE OR ALTER VIEW VW_LIVROS_2020 (
    ID, TITULO, EDITORA_ID, ANO, PRECO
) AS
SELECT l.ID, l.TITULO, l.EDITORA_ID, l.ANO, l.PRECO
FROM LIVRO l
WHERE l.ANO >= 2020
WITH CHECK OPTION;
COMMIT;
```

```sql
-- ERRO INTENCIONAL: executar interativamente, fora de script com BAIL ON.
UPDATE VW_LIVROS_2020 SET ANO = 2019 WHERE ID = 1;
ROLLBACK;
```

Esperado: rejeição da alteração. O livro permanece com 2024. A view projeta todas as colunas da tabela didática, sem JOIN, expressões ou agrupamento; atende à regra de atualização automática. Fontes: F4 e F8.

### 17 — Rollback parcial e integral

```sql
SET TRANSACTION READ WRITE WAIT ISOLATION LEVEL SNAPSHOT;

UPDATE LIVRO SET PRECO = PRECO + 10 WHERE ID = 1;
SAVEPOINT SP_PRECO;
UPDATE LIVRO SET PRECO = PRECO + 20 WHERE ID = 1;
SELECT PRECO FROM LIVRO WHERE ID = 1;

ROLLBACK TO SAVEPOINT SP_PRECO;
SELECT PRECO FROM LIVRO WHERE ID = 1;
RELEASE SAVEPOINT SP_PRECO;
ROLLBACK;
```

Preço inicial 80; depois 90; depois 110; rollback parcial retorna a 90; RELEASE mantém 90 pendente; rollback integral restaura 80. Consulte em nova transação para confirmar o estado e finalize-a. Fontes: F5.

### 18 — RELEASE SAVEPOINT ONLY

```sql
SET TRANSACTION READ WRITE WAIT ISOLATION LEVEL SNAPSHOT;

SAVEPOINT SP_A;
UPDATE LIVRO SET PRECO = PRECO + 5 WHERE ID = 1;
SAVEPOINT SP_B;
UPDATE LIVRO SET PRECO = PRECO + 7 WHERE ID = 1;

RELEASE SAVEPOINT SP_A ONLY;
ROLLBACK TO SAVEPOINT SP_B;
SELECT PRECO FROM LIVRO WHERE ID = 1;

RELEASE SAVEPOINT SP_B;
ROLLBACK;
```

Esperado antes do rollback final: **85**, pois o +7 foi desfeito e o +5 permanece. No fim, preço 80. Sem ONLY, RELEASE SP_A também remove SP_B, então o ROLLBACK TO SP_B falharia. Esse erro não equivale a desfazer automaticamente o +5 e o +7; execute ROLLBACK integral para limpar o teste. Fontes: F5.

### 19 — Duas sessões e visibilidade

Comece com preço 80 e sem transações pendentes.

**Sessão A:**

```sql
SET TRANSACTION READ ONLY WAIT ISOLATION LEVEL SNAPSHOT;
SELECT PRECO FROM LIVRO WHERE ID = 1;
```

**Sessão B, após a primeira leitura de A:**

```sql
SET TRANSACTION READ WRITE WAIT
    ISOLATION LEVEL READ COMMITTED READ CONSISTENCY;
UPDATE LIVRO SET PRECO = 81 WHERE ID = 1;
COMMIT;
```

**Sessão A, após o commit de B:**

```sql
SELECT PRECO FROM LIVRO WHERE ID = 1;
COMMIT RETAIN;
SELECT PRECO FROM LIVRO WHERE ID = 1;
COMMIT;
SET TRANSACTION READ ONLY WAIT ISOLATION LEVEL SNAPSHOT;
SELECT PRECO FROM LIVRO WHERE ID = 1;
COMMIT;
```

Esperados em A: primeira leitura 80; segunda 80; após RETAIN ainda 80; após encerramento completo e nova transação, 81.

**Restauração em B:**

```sql
SET TRANSACTION READ WRITE WAIT
    ISOLATION LEVEL READ COMMITTED READ CONSISTENCY;
UPDATE LIVRO SET PRECO = 80 WHERE ID = 1;
COMMIT;
```

Repita o experimento usando em A READ COMMITTED READ CONSISTENCY no lugar de SNAPSHOT: depois do commit de B, o novo SELECT de A passa a 81. Finalize as duas sessões e restaure 80 novamente.

Explique: snapshot da transação versus snapshot da instrução; COMMIT RETAIN confirma trabalho sem renovar a visão SNAPSHOT. Se a configuração ReadConsistency = 1 estiver ativa, pedir RECORD_VERSION ou NO RECORD_VERSION não muda para o comportamento antigo. **[NÃO CONFIRMADO]** Valor real dessa configuração não foi inspecionado. Fontes: F5, F6 e F8.

### 20 — Conflito imediato e ciclo

**Parte A: escritor concorrente, sem ciclo.**

Sessão A:

```sql
SET TRANSACTION READ WRITE WAIT ISOLATION LEVEL SNAPSHOT;
UPDATE LIVRO SET PRECO = PRECO + 1 WHERE ID = 1;
```

Sem encerrar A, execute em B:

```sql
SET TRANSACTION READ WRITE NO WAIT ISOLATION LEVEL SNAPSHOT;
-- ERRO INTENCIONAL:
UPDATE LIVRO SET PRECO = PRECO + 1 WHERE ID = 1;
ROLLBACK;
```

Depois, execute ROLLBACK em A. Esperado: B recebe conflito, sem necessidade de um ciclo. Não fixe a cadeia literal de mensagens sem observar o cliente.

**Parte B: ciclo com duas linhas.**

Em cada sessão, inicie:

```sql
SET TRANSACTION READ WRITE WAIT
    ISOLATION LEVEL SNAPSHOT
    LOCK TIMEOUT 30;
```

Intercale:

| Ordem | Sessão | Comando |
|---:|---|---|
| 1 | A | UPDATE LIVRO SET PRECO = PRECO + 1 WHERE ID = 1; |
| 2 | B | UPDATE LIVRO SET PRECO = PRECO + 1 WHERE ID = 2; |
| 3 | A | UPDATE LIVRO SET PRECO = PRECO + 1 WHERE ID = 2; |
| 4 | B, enquanto A aguarda | UPDATE LIVRO SET PRECO = PRECO + 1 WHERE ID = 1; |

Há dependência circular. O detector ou o timeout interrompe uma operação; o resultado e o tempo dependem da configuração. Desfaça primeiro a transação que recebeu erro e depois a outra, usando ROLLBACK nas duas. Preços finais esperados: livro 1 = 80, livro 2 = 120.

Tratamento: preservar a cadeia de erro, desfazer a unidade afetada, reler em nova transação e limitar tentativas de repetição. Ordenar atualizações por ID reduz a chance de ciclo. A palavra deadlock em uma mensagem isolada não prova um ciclo. Fontes: F5, F6, A2 e A3.

## Critérios de correção

Considere resultado, cardinalidade e casos de borda. Uma consulta que funciona só sem NULL não satisfaz um enunciado que admite NULL. Verifique ausência de correlação, duplicatas, conjunto vazio, empate de ordenação e o estado da transação após erro.

Nos testes de concorrência, a ordem das sessões faz parte da solução. Nos de view, UPDATE com zero linhas não comprova CHECK OPTION. Os resultados tabelados supõem que a carga permaneça íntegra e que os testes anteriores tenham sido desfeitos/restaurados conforme indicado.
