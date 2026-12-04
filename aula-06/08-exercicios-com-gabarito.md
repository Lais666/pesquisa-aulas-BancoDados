# Aula 06 — 20 exercícios com gabarito

## Condições de uso

Banco informado pelo solicitante:

```text
LIVRO(ID_LIVRO,TITULO,ANO,PRECO,EDITORA,QTD)
AUTOR
EMPRESTIMO(ID,ID_LIVRO,ID_ALUNO,DATA_EMPRESTIMO,DATA_DEVOLUCAO)
ALUNO
```

[NÃO CONFIRMADO] Tipos, chaves, nulabilidade e dados reais. Hipóteses **didáticas**: dialeto 3; IDs, ANO e QTD inteiros; PRECO numérico; textos compatíveis com funções de string; datas DATE ou TIMESTAMP sem fuso; DATA_DEVOLUCAO nula indica empréstimo aberto. Nenhuma coluna de AUTOR ou ALUNO foi presumida: o exercício 19 usa apenas COUNT(*).

Os gabaritos são consultas autorais fundamentadas nas referências citadas. [NÃO CONFIRMADO] Execução na BIBLIOTECA e resultados concretos. Não há linhas de resposta inventadas. Quatorze dias, reajustes e limites monetários são regras propostas para treino, não políticas reais da biblioteca.

## Enunciados

1. Mostrar cada empréstimo aberto com a data atual e o instante atual.
2. Extrair ano, mês e dia da semana de cada empréstimo.
3. Simular uma data de referência de 14 dias após cada empréstimo.
4. Calcular dias transcorridos nos empréstimos já devolvidos.
5. Mostrar as datas de empréstimo sem hora e filtrar dezembro de 2026 inteiro.
6. Calcular preço reajustado em 8% com ROUND e TRUNC, valor absoluto da diferença para 50, resto da QTD por 8, potência do fator de reajuste em dois períodos e número de caixas de oito usando CEILING/FLOOR.
7. Mostrar títulos em maiúsculas, minúsculas e sem espaços nas pontas.
8. Mostrar os dez primeiros caracteres, comprimento sem espaços externos e posição de SQL no título em maiúsculas.
9. Montar uma etiqueta com ID preenchido com zeros, título abreviado e editora; substituir hífens do título por espaços e demonstrar LEFT/RIGHT e RPAD.
10. Normalizar editora NULL/vazia/espaços para uma legenda e calcular uma razão decimal PRECO/QTD protegida de divisor zero.
11. Classificar estoque com IIF e preço com CASE, distinguindo preço desconhecido.
12. Fazer um resumo geral: registros, preços preenchidos, editoras distintas, soma, média, menor e maior preço.
13. Comparar AVG de QTD inteiro com AVG após conversão decimal.
14. Contar livros e somar exemplares por editora.
15. Listar editoras com pelo menos três livros desde 2020 e preço médio desses livros acima de 50.
16. Contar empréstimos e devoluções conhecidas por ano/mês de empréstimo.
17. Concatenar os títulos de cada editora, separados por ponto e vírgula, sem prometer ordem interna.
18. Reunir os livros anteriores a 2000 com os livros de preço abaixo de 30, sem repetir a mesma linha.
19. Gerar quatro linhas de métricas: quantidades de LIVRO, AUTOR, EMPRESTIMO e ALUNO.
20. Produzir uma linha de evento para cada empréstimo e outra para cada devolução conhecida, preservando ocorrências, com ordenação global.

## Gabarito comentado

### 1. Relógio atual

```sql
SELECT ID, ID_LIVRO,
       CURRENT_DATE AS HOJE,
       CURRENT_TIMESTAMP AS INSTANTE
FROM EMPRESTIMO
WHERE DATA_DEVOLUCAO IS NULL
ORDER BY ID;
```

Conferir: somente abertos segundo a hipótese didática; INSTANTE tem fuso no Firebird 5. Fontes: [CURRENT_DATE][CD], [CURRENT_TIMESTAMP][CT], [NULL][N].

### 2. Partes da data

```sql
SELECT ID,
       EXTRACT(YEAR FROM DATA_EMPRESTIMO) AS ANO,
       EXTRACT(MONTH FROM DATA_EMPRESTIMO) AS MES,
       EXTRACT(WEEKDAY FROM DATA_EMPRESTIMO) AS DIA_SEMANA
FROM EMPRESTIMO
ORDER BY ID;
```

Conferir: WEEKDAY usa 0 para domingo, não 1. Fonte: [EXTRACT, §8.4.6][D].

### 3. Simulação de 14 dias

```sql
SELECT ID, DATA_EMPRESTIMO,
       DATEADD(14 DAY TO DATA_EMPRESTIMO) AS REFERENCIA
FROM EMPRESTIMO
ORDER BY ID;
```

Conferir: atravessar mês/ano não exige somar manualmente números do calendário. Fonte: [DATEADD, §8.4.4][D].

### 4. Duração dos devolvidos

```sql
SELECT ID,
       DATEDIFF(DAY FROM DATA_EMPRESTIMO
                TO DATA_DEVOLUCAO) AS DIAS
FROM EMPRESTIMO
WHERE DATA_DEVOLUCAO IS NOT NULL
ORDER BY ID;
```

Conferir: valores negativos merecem investigação dos dados; DAY ignora unidades menores. Fonte: [DATEDIFF, §8.4.5][D].

### 5. CAST e intervalo mensal

```sql
SELECT ID, CAST(DATA_EMPRESTIMO AS DATE) AS DATA_SEM_HORA
FROM EMPRESTIMO
WHERE DATA_EMPRESTIMO >= DATE '2026-12-01'
  AND DATA_EMPRESTIMO < DATE '2027-01-01'
ORDER BY DATA_EMPRESTIMO, ID;
```

Conferir: o filtro inclui horários de 31/12. A projeção perde a hora por escolha do exercício. Fontes: [CAST][C], [WHERE/ORDER BY][G].

### 6. Funções matemáticas

```sql
SELECT ID_LIVRO,
       ROUND(PRECO * 1.08, 2) AS REAJUSTE_ARREDONDADO,
       TRUNC(PRECO * 1.08, 2) AS REAJUSTE_TRUNCADO,
       ABS(PRECO - 50) AS DISTANCIA_DE_50,
       MOD(QTD, 8) AS RESTO_POR_8,
       POWER(1.08, 2) AS FATOR_DOIS_PERIODOS,
       CEILING(CAST(QTD AS DECIMAL(18,2)) / 8) AS CAIXAS_NECESSARIAS,
       FLOOR(CAST(QTD AS DECIMAL(18,2)) / 8) AS CAIXAS_COMPLETAS
FROM LIVRO
WHERE QTD >= 0
ORDER BY ID_LIVRO;
```

Conferir: QTD=9 implica duas caixas necessárias e uma completa. É uma previsão do exemplo artificial. Fonte: [funções matemáticas, §8.2][M].

### 7. Normalização visual

```sql
SELECT ID_LIVRO, UPPER(TITULO) AS MAIUSCULAS,
       LOWER(TITULO) AS MINUSCULAS,
       TRIM(TITULO) AS SEM_ESPACOS_EXTERNOS
FROM LIVRO
ORDER BY ID_LIVRO;
```

Conferir: conversão de caracteres acentuados depende do character set. Fonte: [UPPER/LOWER/TRIM, §8.3][S].

### 8. Recorte, tamanho e busca

```sql
SELECT ID_LIVRO,
       SUBSTRING(TITULO FROM 1 FOR 10) AS INICIO,
       CHAR_LENGTH(TRIM(TITULO)) AS TAMANHO,
       POSITION('SQL' IN UPPER(TITULO)) AS POSICAO_SQL
FROM LIVRO
ORDER BY ID_LIVRO;
```

Conferir: uma busca não encontrada retorna 0; a primeira posição é 1. Fonte: [SUBSTRING/CHAR_LENGTH/POSITION][S].

### 9. Etiqueta de catálogo

```sql
SELECT ID_LIVRO,
       LPAD(CAST(ID_LIVRO AS VARCHAR(20)), 8, '0') || ' | ' ||
       LEFT(COALESCE(TITULO, '[sem titulo]'), 30) || ' | ' ||
       RPAD(LEFT(COALESCE(EDITORA, '[sem editora]'), 15), 15, '.') AS ETIQUETA,
       REPLACE(TITULO, '-', ' ') AS TITULO_TRATADO,
       RIGHT(TITULO, 5) AS FINAL_TITULO
FROM LIVRO
ORDER BY ID_LIVRO;
```

Conferir: o preenchimento pode truncar valores maiores que o limite. O tamanho oito foi escolhido para treino, não validado para todos os IDs reais. Fontes: [string][S], [COALESCE][F].

### 10. Texto ausente e divisor zero

```sql
SELECT ID_LIVRO,
       COALESCE(NULLIF(TRIM(EDITORA), ''), '[sem editora]') AS EDITORA_EXIBIDA,
       CAST(PRECO AS DECIMAL(18,4)) / NULLIF(QTD, 0) AS RAZAO
FROM LIVRO
ORDER BY ID_LIVRO;
```

Conferir: a razão fica NULL para divisor zero ou NULL. Não foi definida uma interpretação financeira para essa razão. Fontes: [COALESCE/NULLIF][F], [aritmética com NULL][N].

### 11. Condicionais

```sql
SELECT ID_LIVRO,
       IIF(QTD > 0, 'COM ESTOQUE', 'SEM ESTOQUE OU DESCONHECIDO') AS ESTOQUE,
       CASE
         WHEN PRECO IS NULL THEN 'DESCONHECIDO'
         WHEN PRECO < 30 THEN 'ABAIXO DE 30'
         WHEN PRECO <= 80 THEN 'DE 30 A 80'
         ELSE 'ACIMA DE 80'
       END AS FAIXA_PRECO
FROM LIVRO
ORDER BY ID_LIVRO;
```

Conferir: PRECO=30 cai na segunda faixa; PRECO=80 também. Fontes: [IIF][F], [CASE][K].

### 12. Resumo geral

```sql
SELECT COUNT(*) AS REGISTROS,
       COUNT(PRECO) AS PRECOS_INFORMADOS,
       COUNT(DISTINCT EDITORA) AS EDITORAS_DISTINTAS,
       SUM(PRECO) AS SOMA_PRECOS,
       AVG(PRECO) AS MEDIA_PRECOS,
       MIN(PRECO) AS MENOR_PRECO,
       MAX(PRECO) AS MAIOR_PRECO
FROM LIVRO;
```

Conferir: SUM(PRECO) é soma dos preços de cadastro, não valor do estoque multiplicado por QTD. Fonte: [agregações][A]. Revisar o tipo de PRECO antes de interpretar casas de AVG.

### 13. Média de quantidade

```sql
SELECT AVG(QTD) AS MEDIA_INTEIRA,
       AVG(CAST(QTD AS DECIMAL(18,4))) AS MEDIA_DECIMAL
FROM LIVRO;
```

Conferir com a amostra artificial QTD=1 e QTD=2: previsão 1 e 1.5000. Fontes: [AVG][A] e [implementação oficial 5.0.3][FC]. Veja a discussão em [04](04-agregacao.md).

### 14. Resumo por editora

```sql
SELECT EDITORA, COUNT(*) AS LIVROS,
       SUM(QTD) AS EXEMPLARES
FROM LIVRO
GROUP BY EDITORA
ORDER BY EDITORA;
```

Conferir: cada linha representa uma editora agrupada; exemplares desconhecidos não viram zero automaticamente. Fontes: [GROUP BY][G], [SUM][A], [NULL no agrupamento][N].

### 15. Filtros em dois níveis

```sql
SELECT EDITORA, COUNT(*) AS LIVROS,
       AVG(CAST(PRECO AS DECIMAL(18,4))) AS PRECO_MEDIO
FROM LIVRO
WHERE ANO >= 2020
GROUP BY EDITORA
HAVING COUNT(*) >= 3
   AND AVG(CAST(PRECO AS DECIMAL(18,4))) > 50
ORDER BY EDITORA;
```

Conferir: média e quantidade referem-se aos livros sobreviventes ao WHERE. Fontes: [GROUP BY/HAVING][G], [AVG][A]. Não usar os aliases em HAVING.

### 16. Empréstimos e devoluções por mês de origem

```sql
SELECT EXTRACT(YEAR FROM DATA_EMPRESTIMO) AS ANO,
       EXTRACT(MONTH FROM DATA_EMPRESTIMO) AS MES,
       COUNT(*) AS EMPRESTIMOS,
       COUNT(DATA_DEVOLUCAO) AS DEVOLVIDOS,
       COUNT(*) - COUNT(DATA_DEVOLUCAO) AS SEM_DEVOLUCAO
FROM EMPRESTIMO
GROUP BY EXTRACT(YEAR FROM DATA_EMPRESTIMO),
         EXTRACT(MONTH FROM DATA_EMPRESTIMO)
ORDER BY 1, 2;
```

Conferir: DEVOLVIDOS é a situação dos empréstimos iniciados naquele mês, não o número de devoluções ocorridas naquele mês. Fontes: [EXTRACT][D], [COUNT][A], [agrupamento][G].

### 17. Títulos concatenados

```sql
SELECT EDITORA, LIST(TITULO, '; ') AS TITULOS
FROM LIVRO
GROUP BY EDITORA
ORDER BY EDITORA;
```

Conferir: resultado TITULOS é BLOB; pode exigir visualizador do cliente. Ordem dos títulos não garantida. Fontes: [LIST][A], [ORDER BY][G].

### 18. UNION sem duplicatas de linha

```sql
SELECT ID_LIVRO, TITULO
FROM LIVRO
WHERE ANO < 2000
UNION
SELECT ID_LIVRO, TITULO
FROM LIVRO
WHERE PRECO < 30
ORDER BY 2, 1;
```

Conferir: um livro que atende ambos os filtros contribui com uma única linha id/título. Fonte: [UNION, §6.1.9][G].

### 19. Quatro contagens com UNION ALL

```sql
SELECT CAST('LIVRO' AS VARCHAR(20)) AS ENTIDADE, COUNT(*) AS TOTAL
FROM LIVRO
UNION ALL
SELECT CAST('AUTOR' AS VARCHAR(20)), COUNT(*) FROM AUTOR
UNION ALL
SELECT CAST('EMPRESTIMO' AS VARCHAR(20)), COUNT(*) FROM EMPRESTIMO
UNION ALL
SELECT CAST('ALUNO' AS VARCHAR(20)), COUNT(*) FROM ALUNO
ORDER BY 1;
```

Conferir: quatro linhas, inclusive para tabelas vazias; nenhuma coluna desconhecida de AUTOR ou ALUNO foi criada. Fontes: [COUNT][A], [UNION][G], [CAST][C].

### 20. Linha do tempo de eventos

```sql
SELECT ID AS ID_EMPRESTIMO, ID_LIVRO,
       CAST(DATA_EMPRESTIMO AS TIMESTAMP) AS DATA_EVENTO,
       CAST('EMPRESTIMO' AS VARCHAR(12)) AS TIPO
FROM EMPRESTIMO
UNION ALL
SELECT ID, ID_LIVRO,
       CAST(DATA_DEVOLUCAO AS TIMESTAMP),
       CAST('DEVOLUCAO' AS VARCHAR(12))
FROM EMPRESTIMO
WHERE DATA_DEVOLUCAO IS NOT NULL
ORDER BY 3, 1, 4;
```

Conferir: número previsto de linhas = COUNT(*) de EMPRESTIMO + COUNT(DATA_DEVOLUCAO), sob as hipóteses iniciais. DATA_EVENTO tem o mesmo tipo nos dois braços; a ordenação é final. Fontes: [UNION][G], [CAST][C], [COUNT][A].

## Critério de correção sugerido

Proposta autoral: avaliar se a consulta responde ao enunciado, trata NULL conscientemente, mantém o grão pedido, converte antes de perder frações e ordena no nível correto. Não exigir uma quantidade de linhas da base real sem fornecer uma carga de dados de referência.

[A]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-aggfuncs-general.html
[C]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-casting.html
[CD]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-contextvars-current-date.html
[CT]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-contextvars-current-timestamp.html
[D]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-datetime.html
[F]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-conditional.html
[FC]: https://raw.githubusercontent.com/FirebirdSQL/firebird/v5.0.3/src/dsql/AggNodes.cpp
[G]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html
[K]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-commons.html
[M]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-math.html
[N]: https://www.firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html
[S]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-string.html
