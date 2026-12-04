# Aula 06 — Agregação e NULL

Alvo: Firebird 5, dialeto 3. [NÃO CONFIRMADO] Execução no banco real. Exemplos e conjuntos de dados deste arquivo são autorais. [Fontes](fontes.md).

## 1. O que cada função mede

| Expressão | Cálculo | Vazio ou só NULL na expressão |
|---|---|---|
| COUNT(*) | Linhas, inclusive com NULL | 0 se vazio; conta linhas existentes |
| COUNT(col) | Ocorrências não NULL | 0 |
| COUNT(DISTINCT col) | Valores diferentes não NULL | 0 |
| SUM(col) | Soma não NULL | NULL |
| AVG(col) | Média não NULL | NULL |
| MIN(col) | Menor não NULL | NULL |
| MAX(col) | Maior não NULL | NULL |

Fonte de cada linha: [Language Reference 5, §9.2][A1]. COUNT retorna BIGINT. SUM e AVG dependem do tipo de entrada; MIN/MAX conservam seu tipo. DISTINCT em SUM/AVG elimina valores repetidos antes do cálculo. [A1]

Agregação transforma um conjunto em resumo; GROUP BY aplica isso por grupo. Confronto: [IBExpert — Aggregate functions][I1]. NULL é ignorado no cálculo, não convertido automaticamente em zero. [Null Guide, cap. 8][N1]

## 2. Experimento com valores repetidos e NULL

```sql
WITH AMOSTRA (VALOR) AS (
  SELECT CAST(10 AS INTEGER) FROM RDB$DATABASE
  UNION ALL SELECT 10 FROM RDB$DATABASE
  UNION ALL SELECT 21 FROM RDB$DATABASE
  UNION ALL SELECT CAST(NULL AS INTEGER) FROM RDB$DATABASE
)
SELECT COUNT(*) AS LINHAS,
       COUNT(VALOR) AS INFORMADOS,
       COUNT(DISTINCT VALOR) AS DIFERENTES,
       SUM(VALOR) AS SOMA,
       AVG(VALOR) AS MEDIA_INTEIRA,
       AVG(CAST(VALOR AS DECIMAL(18,4))) AS MEDIA_DECIMAL,
       MIN(VALOR) AS MENOR,
       MAX(VALOR) AS MAIOR
FROM AMOSTRA;
```

Resultados previstos: LINHAS=4, INFORMADOS=3, DIFERENTES=2, SOMA=41, MEDIA_INTEIRA=13, MEDIA_DECIMAL=13.6666, MENOR=10, MAIOR=21. São deduções para esse conjunto artificial [A1][F1], não resultados observados na BIBLIOTECA.

## 3. AVG de inteiros: converter antes

SMALLINT/INTEGER/BIGINT em AVG retornam BIGINT [A1]. A implementação oficial 5.0.3 divide acumulador inteiro por contagem em `AvgAggNode::aggExecute`; o ramo inteiro remove a parte fracionária em direção a zero. Evidência primária: [AggNodes.cpp, linhas 682–712][F1].

```sql
SELECT AVG(QTD) AS MEDIA_INTEIRA,
       AVG(CAST(QTD AS DECIMAL(18,4))) AS MEDIA_COM_CASAS,
       CAST(AVG(QTD) AS DECIMAL(18,4)) AS CONVERSAO_TARDIA
FROM LIVRO;
```

Se QTD contiver apenas 1 e 2, esperam-se 1, 1.5000 e 1.0000. Converter o resultado não recupera a fração já perdida. A escala escolhida também limita as casas da média decimal. [A1][F1]

## 4. NULL muda o denominador

Para os preços artificiais 20, 40, NULL:

| Expressão | Resultado previsto |
|---|---|
| AVG(CAST(PRECO AS DECIMAL(18,2))) | 30.00 |
| AVG(COALESCE(CAST(PRECO AS DECIMAL(18,2)),0)) | 20.00 |

Na segunda expressão, o professor **decidiu** tratar preço desconhecido como zero; isso muda a pergunta. Fontes das regras: [N1] e [COALESCE][C1].

```sql
SELECT COUNT(*) AS LIVROS,
       COUNT(PRECO) AS COM_PRECO,
       COUNT(*) - COUNT(PRECO) AS SEM_PRECO,
       COUNT(DISTINCT EDITORA) AS EDITORAS_INFORMADAS,
       SUM(PRECO * QTD) AS VALOR_CONHECIDO,
       AVG(PRECO) AS MEDIA_PRECO,
       MIN(PRECO) AS MENOR_PRECO,
       MAX(PRECO) AS MAIOR_PRECO
FROM LIVRO;
```

PRECO*QTD nulo fica fora da soma [N1]. Por isso o alias proposto diz VALOR_CONHECIDO; não garante avaliação integral do acervo.

## 5. Conjunto vazio

```sql
SELECT COUNT(*) AS N,
       SUM(PRECO) AS SOMA,
       COALESCE(SUM(PRECO), 0) AS SOMA_EXIBIDA,
       AVG(PRECO) AS MEDIA
FROM LIVRO
WHERE 1 = 0;
```

Previsão: uma linha com 0, NULL, 0, NULL [A1; DML §6.1.6][G1]. Com GROUP BY, não há grupos de entrada nesse caso; não espere uma linha por editora inexistente. Essa conclusão é derivada do agrupamento descrito em [G1].

[A1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-aggfuncs-general.html
[F1]: https://raw.githubusercontent.com/FirebirdSQL/firebird/v5.0.3/src/dsql/AggNodes.cpp
[N1]: https://www.firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html
[C1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-conditional.html
[I1]: https://www.ibexpert.net/ibe/index.php?n=Doc.AggregateFunctions
[G1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html
