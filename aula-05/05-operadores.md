# Operadores: expressões e condições

## Aritmética e concatenação
| Operação | Sintaxe |
|---|---|
| Sinais unários | +x, -x |
| Multiplicação/divisão | x * y, x / y |
| Soma/subtração | x + y, x - y |
| Concatenar texto | a || b |
| Resto | MOD(a, b), função |

Unários precedem multiplicação/divisão, que precedem soma/subtração. Parênteses explicitam agrupamento; operadores de mesmo nível são avaliados da esquerda para a direita. Concatenação precede aritmética; comparação precede lógica. Fontes: [§4.1.2](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-commons.html); [MOD](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-math.html).

```sql
SELECT 2 + 3 * 4 AS A, (2 + 3) * 4 AS B,
       MOD(7, 3) AS RESTO
FROM RDB$DATABASE;
-- Esperado: 14, 20, 1 (dedução didática).

SELECT ID_LIVRO, PRECO, PRECO * 1.10 AS PRECO_REAJUSTADO
FROM LIVRO ORDER BY ID_LIVRO;

SELECT NOME || ' <' || COALESCE(EMAIL, 'sem email') || '>' AS CONTATO
FROM ALUNO ORDER BY ID_ALUNO;
```

COALESCE escolhe o primeiro argumento não nulo. Fonte: [COALESCE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-conditional.html). O preço calculado no SELECT não atualiza a coluna; UPDATE é o comando de alteração. Fonte: [UPDATE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-update.html).

## Divisão inteira no dialeto 3
Inteiro dividido por inteiro perde a parte fracionária; converter o resultado depois não a recupera. Converta um operando antes. Fontes primárias: [Quick Start, Division of an integer by an integer](https://www.firebirdsql.org/manual/qsg2-databases.html); [dialeto 3](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-structure.html). A [discussão no Stack Overflow](https://stackoverflow.com/questions/46354299/firebird-update-tablea-set-a-10-3-with-6-decimals) foi consultada como caso de depuração, não como especificação do Firebird 5.

```sql
SELECT
  7 / 2 AS INTEIRA,
  CAST(7 AS DOUBLE PRECISION) / 2 AS FRACIONARIA,
  CAST(7 / 2 AS DOUBLE PRECISION) AS CONVERSAO_TARDIA,
  1.000 / 3 AS ESCALADA
FROM RDB$DATABASE;
-- Esperado: 3; 3.5; 3.0; valor fracionário.
-- Formatação e quantidade de casas exibidas dependem do cliente/tipo.
```

O Quick Start é histórico; [NÃO CONFIRMADO] reprodução local dessa consulta no Firebird 5. Não confunda uma coluna decimal com a avaliação decimal de todos os operandos de uma expressão.

## Relacionais e lógica
Comparações usuais: =, <>, !=, <, >, <=, >=. NOT nega; AND exige condições verdadeiras; OR aceita alguma verdadeira. Precedência lógica: NOT, depois AND, depois OR. Fonte: [comparação e operadores lógicos](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-commons.html). Existem UNKNOWN e exceções com NULL: arquivo 06.

```sql
SELECT ID_LIVRO FROM LIVRO
WHERE ID_EDITORA = 1 OR ID_EDITORA = 2 AND PRECO >= 60
ORDER BY ID_LIVRO;
-- Equivale a editora 1 OR (editora 2 AND preço >= 60).
-- Esperado: 1, 3, 5, 6.

SELECT ID_LIVRO FROM LIVRO
WHERE (ID_EDITORA = 1 OR ID_EDITORA = 2) AND PRECO >= 60
ORDER BY ID_LIVRO;
-- Esperado: 1, 5, 6.
```

Resultados deduzidos da carga. Use parênteses para comunicar intenção; precedência não deve ser confundida com promessa de curto-circuito para evitar erros.

## BETWEEN e IN
BETWEEN inclui as duas extremidades; não troca limites invertidos automaticamente. IN verifica pertencimento à lista ou ao resultado de uma subconsulta. Fontes: [BETWEEN e IN](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html).

```sql
SELECT ID_LIVRO FROM LIVRO
WHERE PRECO BETWEEN 50 AND 80 ORDER BY ID_LIVRO;
-- Esperado: 1, 2, 4, 6.

SELECT ID_LIVRO FROM LIVRO
WHERE ID_EDITORA IN (1, 3) ORDER BY ID_LIVRO;
-- Esperado: 1, 3, 4, 6, 7.

SELECT ID_LIVRO FROM LIVRO
WHERE ID_EDITORA IN (
  SELECT ID_EDITORA FROM EDITORA WHERE ID_EDITORA <= 2
) ORDER BY ID_LIVRO;
```

NOT IN com NULL requer cuidado; veja o arquivo 06. Fonte: [§5.1](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html).
