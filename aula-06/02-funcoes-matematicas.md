# Aula 06 — Funções matemáticas

Alvo: Firebird 5, dialeto 3. Exemplos autorais. [NÃO CONFIRMADO] Execução local e tipos reais de PRECO/QTD; consulte [fontes.md](fontes.md).

## 1. Referência rápida

| Função | Regra | Exemplo → valor numérico esperado |
|---|---|---|
| ROUND(n [, escala]) | Arredonda; metades afastam-se de zero | ROUND(-8.5) → -9 |
| TRUNC(n [, escala]) | Trunca em direção a zero | TRUNC(-8.9) → -8 |
| ABS(n) | Valor absoluto | ABS(-8) → 8 |
| MOD(a,b) | Resto da divisão inteira | MOD(17,5) → 2 |
| POWER(a,b) | Potência; retorna DOUBLE PRECISION | POWER(3,4) → 81 |
| CEILING(n), CEIL(n) | Menor inteiro maior ou igual a n | CEILING(-8.2) → -8 |
| FLOOR(n) | Maior inteiro menor ou igual a n | FLOOR(-8.2) → -9 |

Fonte de cada linha: [Language Reference 5, §8.2][M1], respectivamente §§8.2.22, 29, 1, 18, 20, 9 e 14.

Escala 2 significa centésimos; 0, unidades; -2, centenas. Com escala explícita, ROUND/TRUNC preservam características numéricas do primeiro argumento: arredondar casas não é formatar texto. MOD arredonda argumentos não inteiros antes da divisão; seu resto pode ser negativo. TRUNC nativa difere da antiga UDF TRUNCATE. [M1]

## 2. Experimentos para executar

```sql
SELECT ROUND(47.286, 2) AS ARREDONDADO,
       TRUNC(47.286, 2) AS TRUNCADO,
       ROUND(1486, -2) AS CENTENA,
       ABS(-31) AS ABSOLUTO,
       MOD(23, 4) AS RESTO,
       POWER(5, 3) AS POTENCIA
FROM RDB$DATABASE;
-- Valores previstos: 47.29; 47.28; 1500; 31; 3; 125.
-- A representação pode incluir casas adicionais conforme o tipo.
```

```sql
SELECT ROUND(-6.5) AS A,
       TRUNC(-6.5) AS B,
       CEILING(-6.5) AS C,
       FLOOR(-6.5) AS D,
       MOD(-23, 4) AS E
FROM RDB$DATABASE;
-- Valores previstos: -7; -6; -6; -7; -3.
```

Previsões deduzidas de [M1], não transcrições de execução. Pergunta ao aluno: qual operação ele escolheria para cortar centavos sem arredondar?

## 3. Aplicações autorais em BIBLIOTECA

Hipótese: PRECO é numérico e QTD é inteiro. [NÃO CONFIRMADO] Não há DDL para confirmar.

```sql
-- Simulação de reajuste de 8%, sem alterar dados.
SELECT ID_LIVRO, PRECO,
       ROUND(PRECO * 1.08, 2) AS PRECO_SIMULADO
FROM LIVRO;

-- Caixas de oito exemplares: converter antes da divisão.
SELECT ID_LIVRO, QTD,
       CEILING(CAST(QTD AS DECIMAL(18,2)) / 8) AS CAIXAS
FROM LIVRO
WHERE QTD >= 0;

-- Separação didática de IDs pares.
SELECT ID_LIVRO, TITULO
FROM LIVRO
WHERE MOD(ID_LIVRO, 2) = 0;
```

A caixa de oito e o reajuste são regras propostas para o exercício. Para divisão inteira e médias, veja [04](04-agregacao.md). Não aplique ABS a estoque negativo para esconder inconsistências: essa é uma recomendação de modelagem do material, não comportamento do servidor.

[M1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-math.html
