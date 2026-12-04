# Aula 06 — GROUP BY, WHERE e HAVING

Alvo: Firebird 5, dialeto 3. Exemplos autorais; [NÃO CONFIRMADO] execução no banco real. [Fontes](fontes.md).

## 1. Definir o grão do relatório

GROUP BY reúne combinações de valores; as agregações operam em cada grupo. Itens selecionados que variam por linha e não são agregados precisam estar cobertos pelo agrupamento. São aceitos expressão, alias não agregado e posição numérica. Constantes independentes das linhas não exigem agrupamento. Fonte: [§6.1.6][G1].

```sql
SELECT EDITORA, COUNT(*) AS TITULOS, SUM(QTD) AS EXEMPLARES
FROM LIVRO
GROUP BY EDITORA;
```

Pergunta autoral: “Quantos registros de livro e exemplares há por editora?” O esquema não garante que cada registro corresponda a uma obra distinta; por isso COUNT(*) conta registros. [NÃO CONFIRMADO] Unicidade de TITULO e semântica de QTD.

```sql
-- Agora uma linha por combinação editora/ano.
SELECT EDITORA, ANO, COUNT(*) AS REGISTROS
FROM LIVRO
GROUP BY EDITORA, ANO;

-- Agrupar expressão: variantes válidas por G1.
SELECT UPPER(TRIM(EDITORA)) AS EDITORA_NORMALIZADA, COUNT(*) AS N
FROM LIVRO
GROUP BY UPPER(TRIM(EDITORA));

SELECT UPPER(TRIM(EDITORA)) AS EDITORA_NORMALIZADA, COUNT(*) AS N
FROM LIVRO
GROUP BY EDITORA_NORMALIZADA;
```

Agrupar valores NULL coloca-os juntos [Null Guide, agrupamento][N1]; isso não torna `NULL = NULL` verdadeiro. Recomendação autoral: mostrar “não informada” na apresentação, sem confundir esse grupo com uma editora real.

## 2. WHERE filtra linhas; HAVING filtra grupos

Essa distinção é confirmada pelo [IBExpert — Data retrieval][I1]. Mudar o filtro de lugar pode mudar a pergunta.

```sql
-- Editoras com ao menos três livros publicados desde 2020.
SELECT EDITORA, COUNT(*) AS N
FROM LIVRO
WHERE ANO >= 2020
GROUP BY EDITORA
HAVING COUNT(*) >= 3
ORDER BY EDITORA;
```

Leitura didática: retirar anos anteriores, formar grupos, contar os sobreviventes e manter grupos com três ou mais.

```sql
-- Outra pergunta: editoras cuja média de preço é maior que 50.
SELECT EDITORA, AVG(PRECO) AS MEDIA
FROM LIVRO
GROUP BY EDITORA
HAVING AVG(PRECO) > 50;

-- Outra pergunta ainda: média apenas dos preços individuais acima de 50.
SELECT EDITORA, AVG(PRECO) AS MEDIA
FROM LIVRO
WHERE PRECO > 50
GROUP BY EDITORA;
```

No Firebird 5, HAVING exige GROUP BY e não aceita aliases da lista de seleção nem posições de colunas; repita a agregação. Fonte: [§6.1.6.1][G1].

## 3. Ordem lógica, sintática e física

Modelo lógico simplificado para as consultas desta aula:

1. FROM/JOIN: formar as linhas de entrada.
2. WHERE: filtrar linhas.
3. GROUP BY: formar grupos.
4. Agregações: calcular resumos.
5. HAVING: filtrar grupos.
6. SELECT: produzir expressões de saída.
7. DISTINCT: remover duplicatas da projeção, quando solicitado.
8. UNION/UNION ALL: combinar os resultados das consultas.
9. ORDER BY final: ordenar a saída.
10. OFFSET/FETCH ou limitação equivalente: recortar a saída.

Fonte conceitual primária: [Lukas Eder, autor do jOOQ][J1]. Adaptação didática ao subconjunto desta aula; funções de janela não estão representadas. A ordem física depende do otimizador [J1]. A regra específica de aliases em GROUP BY no Firebird continua valendo [G1].

A ordem de escrita é diferente:

```sql
SELECT EDITORA, SUM(QTD) AS TOTAL
FROM LIVRO
WHERE ANO >= 2020
GROUP BY EDITORA
HAVING SUM(QTD) > 10
ORDER BY TOTAL DESC;
```

## 4. Exercício de diagnóstico

```sql
-- Inválida: qual título representaria cada editora?
SELECT EDITORA, TITULO, COUNT(*)
FROM LIVRO
GROUP BY EDITORA;

-- Correção para a pergunta “contar por editora”.
SELECT EDITORA, COUNT(*) AS N
FROM LIVRO
GROUP BY EDITORA;
```

A correção é escolhida pela pergunta. Adicionar TITULO ao GROUP BY mudaria o grão; usar MAX(TITULO) escolheria um extremo textual. Veja a mensagem documentada em [07](07-erros-e-pegadinhas.md).

[G1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html
[I1]: https://www.ibexpert.net/ibe/index.php?n=Doc.DataRetrieval
[N1]: https://www.firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html
[J1]: https://blog.jooq.org/a-beginners-guide-to-the-true-order-of-sql-operations/
