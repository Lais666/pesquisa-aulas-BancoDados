# Exercícios — 20 consultas com gabarito

Use somente o esquema 01 e a carga 07 intacta, com COMMIT concluído. Não execute antes as alterações dos exemplos sem ROLLBACK. Cada exercício tem uma consulta principal, uma resposta SQL e resultado esperado.

Os enunciados e gabaritos são de autoria didática. Todos os resultados abaixo são **deduzidos manualmente** da carga fictícia. [NÃO CONFIRMADO] Execução no Firebird 5 neste ambiente. Os IDs são usados para evitar dependência da ordenação alfabética regional. As buscas textuais pressupõem a collation do esquema fornecido; veja arquivo 06.

## Enunciados
1. Listar os livros com código e título em ordem de código.
2. Exibir código como CODIGO e preço reajustado em 10% como PRECO_NOVO, sem gravar.
3. Obter editoras distintas dos livros, incluindo a ausência por último.
4. Encontrar preços de 50 a 80, incluindo os extremos.
5. Listar livros das editoras 1 ou 3 com IN.
6. Localizar títulos que começam com SQL usando LIKE.
7. Encontrar aluno cujo nome tem cinco caracteres, começa com B e termina em uno.
8. Buscar títulos com porcentagem literal.
9. Buscar títulos com sublinhado literal.
10. Buscar firebird em qualquer posição sem diferenciar caixa.
11. Buscar prefixo Guia com STARTING WITH.
12. Buscar títulos iniciados por SQL ou Guia usando SIMILAR TO.
13. Listar alunos com e-mail ausente e mostrar rótulo para a ausência.
14. Listar somente alunos com e-mail vazio, excluindo NULL.
15. Listar alunos cujo e-mail é distinto de vazio, incluindo ausência.
16. Buscar livros das editoras 1 ou 2, exigindo preço mínimo de 60 para ambas.
17. Listar alunos que não são comprovadamente ativos: FALSE ou UNKNOWN.
18. Localizar empréstimos não devolvidos cujo prazo venceu antes de 01/02/2026.
19. Listar IDs dos livros associados à autora Lia Costa e o nome da autora.
20. Obter a segunda página de três livros, ordenados por ID, com OFFSET/FETCH.

## Gabarito comentado

### Consulta 01

Listar os livros com código e título em ordem de código.

```sql
SELECT ID_LIVRO, TITULO FROM LIVRO ORDER BY ID_LIVRO;
```

Esperado: 8 linhas; IDs 1, 2, 3, 4, 5, 6, 7, 8.

Fundamento da sintaxe: [Language Reference 5.0, SELECT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html). Resultado: derivação sobre o arquivo 07.

### Consulta 02

Exibir código como CODIGO e preço reajustado em 10% como PRECO_NOVO, sem gravar.

```sql
SELECT ID_LIVRO AS CODIGO, PRECO * 1.10 AS PRECO_NOVO
FROM LIVRO ORDER BY ID_LIVRO;
```

Esperado: (1,88.00), (2,55.00), (3,NULL), (4,77.00), (5,99.00), (6,66.00), (7,132.00), (8,0.00). Casas exibidas podem variar.

Fundamento da sintaxe: [Language Reference 5.0, expressões](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-commons.html). Resultado: derivação sobre o arquivo 07.

### Consulta 03

Obter editoras distintas dos livros, incluindo a ausência por último.

```sql
SELECT DISTINCT ID_EDITORA FROM LIVRO
ORDER BY ID_EDITORA NULLS LAST;
```

Esperado: 1, 2, 3, NULL; 4 linhas.

Fundamento da sintaxe: [Language Reference 5.0, SELECT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html). Resultado: derivação sobre o arquivo 07.

### Consulta 04

Encontrar preços de 50 a 80, incluindo os extremos.

```sql
SELECT ID_LIVRO, PRECO FROM LIVRO
WHERE PRECO BETWEEN 50 AND 80 ORDER BY ID_LIVRO;
```

Esperado: (1,80), (2,50), (4,70), (6,60).

Fundamento da sintaxe: [Language Reference 5.0, predicados](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html). Resultado: derivação sobre o arquivo 07.

### Consulta 05

Listar livros das editoras 1 ou 3 com IN.

```sql
SELECT ID_LIVRO FROM LIVRO
WHERE ID_EDITORA IN (1, 3) ORDER BY ID_LIVRO;
```

Esperado: 1, 3, 4, 6, 7.

Fundamento da sintaxe: [Language Reference 5.0, predicados](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html). Resultado: derivação sobre o arquivo 07.

### Consulta 06

Localizar títulos que começam com SQL usando LIKE.

```sql
SELECT ID_LIVRO FROM LIVRO
WHERE TITULO LIKE 'SQL%' ORDER BY ID_LIVRO;
```

Esperado: 2, no esquema fornecido.

Fundamento da sintaxe: [Language Reference 5.0, predicados](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html). Resultado: derivação sobre o arquivo 07.

### Consulta 07

Encontrar aluno cujo nome tem cinco caracteres, começa com B e termina em uno.

```sql
SELECT ID_ALUNO FROM ALUNO
WHERE NOME LIKE 'B_uno' ORDER BY ID_ALUNO;
```

Esperado: 2 (Bruno). _ corresponde exatamente a um caractere.

Fundamento da sintaxe: [Language Reference 5.0, predicados](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html). Resultado: derivação sobre o arquivo 07.

### Consulta 08

Buscar títulos com porcentagem literal.

```sql
SELECT ID_LIVRO FROM LIVRO
WHERE TITULO LIKE '%#%%' ESCAPE '#' ORDER BY ID_LIVRO;
```

Esperado: 5.

Fundamento da sintaxe: [Language Reference 5.0, predicados](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html). Resultado: derivação sobre o arquivo 07.

### Consulta 09

Buscar títulos com sublinhado literal.

```sql
SELECT ID_LIVRO FROM LIVRO
WHERE TITULO LIKE '%#_%' ESCAPE '#' ORDER BY ID_LIVRO;
```

Esperado: 6.

Fundamento da sintaxe: [Language Reference 5.0, predicados](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html). Resultado: derivação sobre o arquivo 07.

### Consulta 10

Buscar firebird em qualquer posição sem diferenciar caixa.

```sql
SELECT ID_LIVRO FROM LIVRO
WHERE TITULO CONTAINING 'FIREBIRD' ORDER BY ID_LIVRO;
```

Esperado: 1, 7.

Fundamento da sintaxe: [Language Reference 5.0, predicados](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html). Resultado: derivação sobre o arquivo 07.

### Consulta 11

Buscar prefixo Guia com STARTING WITH.

```sql
SELECT ID_LIVRO FROM LIVRO
WHERE TITULO STARTING WITH 'Guia' ORDER BY ID_LIVRO;
```

Esperado: 6.

Fundamento da sintaxe: [Language Reference 5.0, predicados](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html). Resultado: derivação sobre o arquivo 07.

### Consulta 12

Buscar títulos iniciados por SQL ou Guia usando SIMILAR TO.

```sql
SELECT ID_LIVRO FROM LIVRO
WHERE TITULO SIMILAR TO '(SQL|Guia)%' ORDER BY ID_LIVRO;
```

Esperado: 2, 6.

Fundamento da sintaxe: [Language Reference 5.0, predicados](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html). Resultado: derivação sobre o arquivo 07.

### Consulta 13

Listar alunos com e-mail ausente e mostrar rótulo para a ausência.

```sql
SELECT ID_ALUNO, NOME || ': ' || COALESCE(EMAIL, '(ausente)') AS CONTATO
FROM ALUNO WHERE EMAIL IS NULL ORDER BY ID_ALUNO;
```

Esperado: (2,'Bruno: (ausente)'), (5,'Eva: (ausente)').

Fundamento da sintaxe: [Language Reference 5.0, funções condicionais](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-conditional.html). Resultado: derivação sobre o arquivo 07.

### Consulta 14

Listar somente alunos com e-mail vazio, excluindo NULL.

```sql
SELECT ID_ALUNO FROM ALUNO WHERE EMAIL = '' ORDER BY ID_ALUNO;
```

Esperado: 4. EMAIL IS NULL retornaria 2 e 5.

Fundamento da sintaxe: [Firebird Null Guide](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html). Resultado: derivação sobre o arquivo 07.

### Consulta 15

Listar alunos cujo e-mail é distinto de vazio, incluindo ausência.

```sql
SELECT ID_ALUNO FROM ALUNO
WHERE EMAIL IS DISTINCT FROM '' ORDER BY ID_ALUNO;
```

Esperado: 1, 2, 3, 5, 6.

Fundamento da sintaxe: [Language Reference 5.0, predicados](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html). Resultado: derivação sobre o arquivo 07.

### Consulta 16

Buscar livros das editoras 1 ou 2, exigindo preço mínimo de 60 para ambas.

```sql
SELECT ID_LIVRO FROM LIVRO
WHERE (ID_EDITORA = 1 OR ID_EDITORA = 2) AND PRECO >= 60
ORDER BY ID_LIVRO;
```

Esperado: 1, 5, 6. Sem parênteses, a precedência admite também o livro 3.

Fundamento da sintaxe: [Language Reference 5.0, expressões](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-commons.html). Resultado: derivação sobre o arquivo 07.

### Consulta 17

Listar alunos que não são comprovadamente ativos: FALSE ou UNKNOWN.

```sql
SELECT ID_ALUNO FROM ALUNO
WHERE ATIVO IS NOT TRUE ORDER BY ID_ALUNO;
```

Esperado: 3, 5, 6. NOT ATIVO sozinho retornaria 3, 6.

Fundamento da sintaxe: [Language Reference 5.0, BOOLEAN](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-booleantypes.html). Resultado: derivação sobre o arquivo 07.

### Consulta 18

Localizar empréstimos não devolvidos cujo prazo venceu antes de 01/02/2026.

```sql
SELECT ID_EMPRESTIMO, ID_ALUNO, ID_LIVRO FROM EMPRESTIMO
WHERE DATA_DEVOLUCAO IS NULL
  AND DATA_PREVISTA < DATE '2026-02-01'
ORDER BY ID_EMPRESTIMO;
```

Esperado: (1,1,1), (5,4,5). Definição didática: prazo anterior à data de referência e devolução ausente.

Fundamento da sintaxe: [Language Reference 5.0, predicados](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html). Resultado: derivação sobre o arquivo 07.

### Consulta 19

Listar IDs dos livros associados à autora Lia Costa e o nome da autora.

```sql
SELECT L.ID_LIVRO, A.NOME
FROM LIVRO L
JOIN LIVRO_AUTOR LA ON LA.ID_LIVRO = L.ID_LIVRO
JOIN AUTOR A ON A.ID_AUTOR = LA.ID_AUTOR
WHERE A.ID_AUTOR = 1
ORDER BY L.ID_LIVRO;
```

Esperado: (1,'Lia Costa'), (6,'Lia Costa'), (7,'Lia Costa').

Fundamento da sintaxe: [Language Reference 5.0, SELECT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html). Resultado: derivação sobre o arquivo 07.

### Consulta 20

Obter a segunda página de três livros, ordenados por ID, com OFFSET/FETCH.

```sql
SELECT ID_LIVRO, TITULO FROM LIVRO
ORDER BY ID_LIVRO
OFFSET 3 ROWS FETCH NEXT 3 ROWS ONLY;
```

Esperado: IDs 4, 5, 6. Desafio: reescreva como FIRST 3 SKIP 3 ou ROWS 4 TO 6; veja arquivo 04.

Fundamento da sintaxe: [Language Reference 5.0, SELECT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html). Resultado: derivação sobre o arquivo 07.

## Critério de correção sugerido
Cada consulta vale 1 ponto: 0,5 pela condição/projeção correta, 0,25 pelo resultado e 0,25 pela ordem quando exigida. Total: 20 pontos. É uma proposta pedagógica, não regra do Firebird.

Para conferir paginação, compare conjuntos e ordem. Para conferir NULL, distinga célula sem valor de string vazia: a aparência na ferramenta pode esconder essa diferença. Confirme com IS NULL e CHAR_LENGTH, em vez de apenas olhar a grade.
