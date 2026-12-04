# Aula 06 — Erros e pegadinhas

Alvo: Firebird 5, dialeto 3. Exemplos negativos marcados como inválidos. [NÃO CONFIRMADO] Reprodução em servidor local; as mensagens abaixo foram verificadas nas fontes, não capturadas de uma execução desta pesquisa.

## 1. Coluna não agregada fora do GROUP BY

```sql
-- INVÁLIDA
SELECT EDITORA, TITULO, COUNT(*) AS N
FROM LIVRO
GROUP BY EDITORA;
```

Mensagem real, registrada em [How to use GROUP BY in Firebird?][E2]:

> Invalid expression in the select list (not contained in either an aggregate function or the GROUP BY clause).

O catálogo oficial Firebird 5 associa `dsql_agg_column_err` a GDSCODE **335544824** e SQLCODE **-104**; o modelo da mensagem usa um parâmetro para o contexto. Fonte: [apêndice B.2][E1]. Prefixos exibidos pelo cliente podem variar.

Correção autoral para contar por editora:

```sql
SELECT EDITORA, COUNT(*) AS N
FROM LIVRO
GROUP BY EDITORA;
```

Adicionar TITULO ao agrupamento responde outra pergunta; escolher MAX(TITULO) não recupera automaticamente “o título do livro mais caro”. A regra do agrupamento está em [DML §6.1.6][G1].

## 2. Agregado em WHERE ou GROUP BY

```sql
-- INVÁLIDA
SELECT EDITORA, COUNT(*) FROM LIVRO
WHERE COUNT(*) > 2
GROUP BY EDITORA;

-- CORREÇÃO
SELECT EDITORA, COUNT(*) AS N FROM LIVRO
GROUP BY EDITORA
HAVING COUNT(*) > 2;
```

O catálogo oficial identifica `dsql_agg_where_err`, 335544822, e `dsql_agg_group_err`, 335544823, ambos SQLCODE -104. Agregados/janelas no WHERE ou GROUP BY do mesmo contexto são rejeitados. [E1]

## 3. Alias em HAVING

```sql
-- INVÁLIDA neste contexto: HAVING N > 2
SELECT EDITORA, COUNT(*) AS N FROM LIVRO
GROUP BY EDITORA HAVING N > 2;

-- Use HAVING COUNT(*) > 2.
```

A proibição é explícita em [§6.1.6.1][G1]; não extrapolar a permissão de alias em GROUP BY.

## 4. Armadilhas que não precisam gerar erro

| Armadilha | Conduta proposta | Fonte da regra |
|---|---|---|
| AVG(QTD) inteiro perde fração | Converter QTD antes de AVG | [Agregações][A1], [implementação][F1] |
| CAST depois de AVG recuperaria fração | Não recupera informação já descartada | Dedução de [F1] |
| COUNT(PRECO) seria todos os livros | Usar COUNT(*) para linhas | [A1] |
| SUM vazio seria zero | Usar COALESCE se zero for a convenção desejada | [A1], [COALESCE][C1] |
| PRECO = NULL | Usar PRECO IS NULL | [Null Guide][N1] |
| COALESCE(EDITORA,...) trataria vazio | Combinar NULLIF/TRIM se essa for a regra desejada | [C1] |
| 'Livro: ' || TITULO preservaria texto com título NULL | Tratar TITULO com COALESCE | [N1] |
| ROUND(-2.5) daria -2 | Metades da função nativa afastam-se de zero | [Matemática][M1] |
| TRUNC(-2.9) seria FLOOR(-2.9) | -2 e -3 são resultados distintos | [M1] |
| MOD operaria frações sem conversão | Argumentos não inteiros são arredondados | [M1] |
| DATEDIFF(YEAR,...) seria idade completa | Verificar mês/dia conforme a regra de idade | [Data/hora][D1] |
| WEEK e YEAR sempre formariam ano/semana ISO | Tratar virada de ano explicitamente | [D1] |
| CURRENT_TIMESTAMP não teria fuso | No Firebird 5 retorna WITH TIME ZONE | [CURRENT_TIMESTAMP][D2] |
| LIST sairia alfabeticamente | Ordem interna não garantida | [A1] |
| ORDER BY fora de LIST ordenaria seus itens | Ordena as linhas, não garante conteúdo do agregado | Dedução de [A1][G1] |
| UNION ALL removeria repetidos | Preserva repetições | [G1] |
| UNION deduplicaria só ID_LIVRO | A linha inteira é relevante | [IBExpert][I1] |
| ORDER BY TITULO diretamente no UNION | Usar posição ou consulta externa | [G1] |

## 5. A multiplicação por JOIN

Exemplo autoral: um livro com QTD=5 e três empréstimos produz três linhas em um JOIN com EMPRESTIMO; SUM(L.QTD) poderia virar 15. A multiplicidade do JOIN está documentada em [DML, joins][G1]. Não corrigir mecanicamente com SUM(DISTINCT QTD): dois livros diferentes podem ter a mesma quantidade.

```sql
-- Contar empréstimos por livro, inclusive livros sem empréstimo.
SELECT L.ID_LIVRO, L.TITULO, COUNT(E.ID) AS EMPRESTIMOS
FROM LIVRO L
LEFT JOIN EMPRESTIMO E ON E.ID_LIVRO = L.ID_LIVRO
GROUP BY L.ID_LIVRO, L.TITULO;
```

[NÃO CONFIRMADO] ID é NOT NULL e ID_LIVRO identifica unicamente LIVRO no DDL real. Sob essas hipóteses, COUNT(E.ID) conta correspondências; COUNT(*) também contaria a linha estendida com NULL para livro sem empréstimo. Regras de LEFT JOIN: [G1]; regra de COUNT: [A1].

## 6. Lacunas da pesquisa e do ambiente

- [NÃO CONFIRMADO] Tipos, chaves, restrições e relacionamentos de AUTOR/ALUNO; nenhum foi inventado.
- [NÃO CONFIRMADO] DATA_DEVOLUCAO nula representa empréstimo aberto na aplicação real.
- [NÃO CONFIRMADO] Prazos de empréstimo, multas, moeda e política de preços.
- [NÃO CONFIRMADO] Resultados numéricos dos exercícios na base real, ausente.
- [NÃO CONFIRMADO] Leitura integral de The Firebird Book; foram consultados catálogo editorial e referência indireta do IBExpert. Detalhes em [fontes.md](fontes.md).

[E1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-appx02-sqlcodes.html
[E2]: https://stackoverflow.com/questions/19171901/how-to-use-group-by-in-firebird
[G1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html
[A1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-aggfuncs-general.html
[F1]: https://raw.githubusercontent.com/FirebirdSQL/firebird/v5.0.3/src/dsql/AggNodes.cpp
[C1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-conditional.html
[N1]: https://www.firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html
[M1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-math.html
[D1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-datetime.html
[D2]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-contextvars-current-timestamp.html
[I1]: https://www.ibexpert.net/ibe/index.php?n=Doc.DataRetrieval
