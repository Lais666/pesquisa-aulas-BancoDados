# Aula 06 — Funções de data e hora no Firebird 5

Pesquisa web: 04/12/2026. Alvo: DSQL, dialeto 3. Exemplos autorais; regras documentadas nas fontes indicadas. [NÃO CONFIRMADO] Execução no banco BIBLIOTECA: não foram fornecidos arquivo de banco, DDL, tipos ou dados. Veja [fontes e método](fontes.md).

## 1. Relógio da sessão

| Expressão | Resultado documentado |
|---|---|
| `CURRENT_DATE` | Data do servidor no fuso da sessão; tipo DATE |
| `CURRENT_TIMESTAMP` | Data e hora com fuso; TIMESTAMP WITH TIME ZONE |
| `CURRENT_TIMESTAMP(0)` | Precisão de segundos |
| `CURRENT_TIMESTAMP(3)` | Precisão padrão, milissegundos |
| `LOCALTIMESTAMP` | TIMESTAMP WITHOUT TIME ZONE |

Fontes: [CURRENT_DATE, §12.2][D1]; [CURRENT_TIMESTAMP, §12.5][D2]. Em PSQL, esses valores CURRENT permanecem constantes durante o módulo externo e suas chamadas; não são cronômetros de execução. [D1][D2]

```sql
SELECT CURRENT_DATE AS HOJE,
       CURRENT_TIMESTAMP AS INSTANTE,
       LOCALTIMESTAMP AS HORA_LOCAL
FROM RDB$DATABASE;
```

## 2. Extrair, somar e comparar

| Sintaxe | Uso |
|---|---|
| `EXTRACT(YEAR FROM valor)` | Extrair ano; MONTH e DAY extraem mês e dia |
| `EXTRACT(WEEKDAY FROM valor)` | 0=domingo, 6=sábado |
| `EXTRACT(YEARDAY FROM valor)` | 0=1º de janeiro |
| `DATEADD(7 DAY TO valor)` | Acrescentar sete dias |
| `DATEADD(DAY, -7, valor)` | Subtrair sete dias |
| `DATEDIFF(DAY FROM inicio TO fim)` | Diferença na unidade escolhida |

DATEADD/DATEDIFF aceitam YEAR, MONTH, WEEK, DAY, HOUR, MINUTE, SECOND e MILLISECOND; TIME restringe às unidades de hora ou menores. EXTRACT exige uma parte existente no tipo. DATEDIFF ignora unidades menores e considera maiores; inverter as datas pode tornar o resultado negativo. Portanto, diferença em anos não equivale automaticamente à idade completa. WEEK é ISO; YEAR é calendário e pode divergir perto da virada. Fonte: [§8.4][D3].

```sql
-- Exemplos autorais; resultados previstos pelas regras de D3.
SELECT
  EXTRACT(MONTH FROM DATE '2026-12-04') AS MES,
  DATEADD(7 DAY TO DATE '2026-12-04') AS MAIS_SETE,
  DATEDIFF(YEAR FROM DATE '2025-12-31' TO DATE '2026-01-01') AS ANOS,
  DATEDIFF(DAY FROM DATE '2025-12-31' TO DATE '2026-01-01') AS DIAS
FROM RDB$DATABASE;
-- MES=12; MAIS_SETE=2026-12-11; ANOS=1; DIAS=1.
```

## 3. CAST de datas

`CAST(expressao AS DATE)` converte o tipo; converter TIMESTAMP em DATE perde a hora. Conversibilidade não garante sucesso: texto inválido gera erro. Literais tipados representam valores fixos; desde Firebird 4, `DATE 'TODAY'` não é atalho permitido para data corrente. Fontes: [CAST, §8.5.1][D4] e [literais de data, capítulo 4][D5].

```sql
SELECT CAST('2026-12-04' AS DATE) AS DATA_A,
       DATE '2026-12-04' AS DATA_B,
       CAST(TIMESTAMP '2026-12-04 15:30:00' AS DATE) AS SEM_HORA
FROM RDB$DATABASE;
```

Sugestão didática: usar literais ano-mês-dia explícitos nos exercícios, evitando ambiguidade de leitura humana.

## 4. Aplicação em BIBLIOTECA

Hipótese didática: DATA_EMPRESTIMO e DATA_DEVOLUCAO são DATE ou TIMESTAMP sem fuso; devolução nula significa empréstimo aberto. [NÃO CONFIRMADO] Essa convenção e esses tipos precisam ser conferidos no DDL e na regra de negócio.

```sql
SELECT ID, ID_LIVRO,
       EXTRACT(YEAR FROM DATA_EMPRESTIMO) AS ANO,
       DATEADD(14 DAY TO DATA_EMPRESTIMO) AS REFERENCIA_14_DIAS,
       DATEDIFF(DAY FROM DATA_EMPRESTIMO
                TO COALESCE(DATA_DEVOLUCAO, CURRENT_DATE)) AS DIAS
FROM EMPRESTIMO;
```

Quatorze dias é uma regra inventada **para o exercício**, não um prazo atribuído à biblioteca. COALESCE está explicado em [03](03-funcoes-string-e-null.md).

```sql
-- Empréstimos de dezembro de 2026, incluindo horários do último dia.
SELECT ID, DATA_EMPRESTIMO
FROM EMPRESTIMO
WHERE DATA_EMPRESTIMO >= DATE '2026-12-01'
  AND DATA_EMPRESTIMO < DATE '2027-01-01';
```

O intervalo acima é uma escolha autoral para incluir todo o mês sem pressupor meia-noite nos registros.

[D1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-contextvars-current-date.html
[D2]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-contextvars-current-timestamp.html
[D3]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-datetime.html
[D4]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-casting.html

[D5]: https://firebirdsql.org/file/documentation/pdf/en/refdocs/fblangref50/firebird-50-language-reference.pdf#page=77
