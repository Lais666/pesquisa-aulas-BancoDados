# Aula 06 — Strings, NULL e condicionais

Alvo: Firebird 5, dialeto 3. Exemplos autorais. [NÃO CONFIRMADO] Execução e character set do banco real. [Método e fontes](fontes.md).

## 1. Funções de texto

| Expressão | Finalidade |
|---|---|
| UPPER(s), LOWER(s) | Maiúsculas/minúsculas; resultado depende do character set |
| TRIM(s) | Remove espaços nas extremidades; padrão BOTH |
| TRIM(LEADING FROM s) | Remove somente à esquerda |
| TRIM(TRAILING '!' FROM s) | Remove repetições de ! no fim |
| SUBSTRING(s FROM inicio FOR tamanho) | Recorta; primeira posição é 1; FOR é opcional |
| CHAR_LENGTH(s) | Comprimento em caracteres; CHAR inclui preenchimento |
| POSITION(p IN s) | Posição inicial, baseada em 1; 0 se não encontrar |
| POSITION(p, s, inicio) | Busca a partir de inicio |
| REPLACE(s, busca, troca) | Substitui todas as ocorrências |
| LPAD(s,n,p), RPAD(s,n,p) | Preenche à esquerda/direita até comprimento n |
| LEFT(s,n), RIGHT(s,n) | Primeiros/últimos n caracteres |

Fonte de cada linha: [§8.3, seções pelos nomes das funções][S1]. LPAD/RPAD usam espaço se p for omitido e truncam quando n é menor. REPLACE com argumento NULL retorna NULL; troca vazia remove ocorrências. [S1]

```sql
SELECT UPPER('Firebird') AS A,
       LOWER('SQL') AS B,
       TRIM('  Livro  ') AS C,
       SUBSTRING('BIBLIOTECA' FROM 3 FOR 4) AS D,
       CHAR_LENGTH('Livro') AS E,
       POSITION('SQL' IN 'Curso SQL') AS F,
       REPLACE('SQL SQL', 'SQL', 'FB') AS G,
       LPAD('27', 5, '0') AS H,
       RPAD('FB', 5, '.') AS I,
       LEFT('Firebird', 4) AS J,
       RIGHT('Firebird', 4) AS K
FROM RDB$DATABASE;
-- Valores previstos: FIREBIRD; sql; Livro; BLIO; 5; 7;
-- FB FB; 00027; FB...; Fire; bird.
```

Os exemplos ASCII evitam pressupor conversão de acentos no banco do aluno.

## 2. Concatenar com ||

`||` concatena; um operando NULL torna a concatenação NULL. Não confundir texto vazio com ausência de valor. Fonte: [§8.3, ressalvas de BLOB_APPEND][S1] e [Firebird Null Guide][N1].

```sql
SELECT ID_LIVRO,
       CAST(ID_LIVRO AS VARCHAR(20)) || ' - ' ||
       COALESCE(TITULO, '[sem titulo]') AS ETIQUETA
FROM LIVRO;
```

## 3. COALESCE, NULLIF e IIF

| Expressão | Regra |
|---|---|
| COALESCE(a,b,...) | Primeiro não NULL; todos NULL produzem NULL; tipos compatíveis |
| NULLIF(a,b) | NULL se a=b; caso contrário a |
| IIF(condicao,a,b) | a quando condição é TRUE; b nos demais casos |

Fontes: [§8.9][N2]; confronto histórico: [IBExpert — conversão de NULL][N3]. COALESCE não substitui automaticamente `''`. IIF equivale a CASE pesquisado com ELSE. [N2]

```sql
SELECT ID_LIVRO,
       COALESCE(NULLIF(TRIM(EDITORA), ''), '[sem editora]') AS EDITORA_EXIBIDA,
       IIF(QTD > 0, 'COM ESTOQUE', 'SEM ESTOQUE OU DESCONHECIDO') AS SITUACAO,
       PRECO / NULLIF(QTD, 0) AS RAZAO_DIDATICA
FROM LIVRO;
```

A razão acima é apenas treino de NULLIF. Divisor zero vira NULL; o resultado segue a aritmética com NULL [N1]. Para uma razão decimal, converta o numerador se seus tipos forem inteiros; ver [04](04-agregacao.md).

## 4. CASE é uma expressão

CASE simples compara por igualdade; `WHEN NULL` não detecta NULL. CASE pesquisado escolhe o primeiro WHEN verdadeiro. Sem correspondência e sem ELSE, retorna NULL. Fonte: [§4.1.3.1][C1].

```sql
SELECT ID_LIVRO,
       CASE
         WHEN QTD IS NULL THEN 'DESCONHECIDO'
         WHEN QTD = 0 THEN 'ZERADO'
         WHEN QTD < 0 THEN 'REVISAR'
         ELSE 'DISPONIVEL'
       END AS ESTOQUE,
       CASE ANO
         WHEN 2026 THEN 'EDICAO 2026'
         WHEN 2025 THEN 'EDICAO 2025'
         ELSE 'OUTRO ANO OU NULL'
       END AS FAIXA
FROM LIVRO;
```

NULL não é zero. Comparações comuns com NULL não são verdadeiras; em filtros, use `IS NULL` ou `IS NOT NULL`. [N1]

## 5. LIST é agregação de texto

LIST reúne valores não NULL, com vírgula padrão ou separador informado; devolve BLOB, geralmente de texto. DISTINCT remove repetições, salvo entrada BLOB. Sem valores, retorna NULL. Não há garantia de ordem interna; pré-ordenar subconsulta é um expediente não garantido, especialmente no Firebird 5. Fonte: [§9.2.3][A1].

```sql
SELECT EDITORA, LIST(TITULO, '; ') AS TITULOS
FROM LIVRO
GROUP BY EDITORA;
```

O blog [Firebird SQL — La función LIST()][B1] apresenta o uso por grupos. A ressalva de ordenação deste material vem da referência 5, que prevalece sobre exemplos antigos. A ordenação das editoras no resultado não ordenaria os títulos dentro do BLOB.

[S1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-string.html
[N1]: https://www.firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html
[N2]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-conditional.html
[N3]: https://www.ibexpert.net/ibe/pmwiki.php?n=Doc.ConvertingToAndFromNULL
[C1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-commons.html
[A1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-aggfuncs-general.html
[B1]: https://firebird21.wordpress.com/2013/03/26/la-funcion-list/
