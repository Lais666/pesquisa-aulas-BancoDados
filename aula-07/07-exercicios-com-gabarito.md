# Aula 07 — 20 exercícios com gabarito

Os enunciados e as soluções são autorais. Use o esquema BIBLIOTECA e as hipóteses explícitas de [01](01-juncao-no-where-e-cross.md). Cada exercício tem exatamente uma consulta de gabarito. Não há resultados reais presumidos; a ordem só é garantida quando pedida por ORDER BY. Fontes identificadas por código estão ligadas em [fontes.md](fontes.md).

**[NÃO CONFIRMADO]** Não houve execução destes comandos em um servidor Firebird 5 nesta pesquisa. A sintaxe foi revisada contra a referência; tipos, collations, restrições e conteúdo do banco real precisam ser conferidos.

## Enunciados

1. **Junção implícita:** Liste ID e título dos livros com o nome da respectiva editora usando vírgula e WHERE.
2. **Todas as possibilidades:** Liste todos os pares possíveis de matrícula de aluno e identificador de livro, mesmo sem empréstimo.
3. **INNER explícito:** Reescreva o exercício 1 com INNER JOIN e ON.
4. **Filtro de editora:** Liste livros de editoras da cidade de São Paulo, mostrando título e editora.
5. **Alunos e empréstimos, com ausência:** Liste todos os alunos, seus nomes e os IDs dos empréstimos quando existirem.
6. **RIGHT JOIN:** Resolva o exercício 5 com RIGHT JOIN.
7. **FULL JOIN:** Liste livros e editoras preservando livros sem editora e editoras sem livros; mostre identificadores dos dois lados.
8. **Nunca emprestaram:** Liste os alunos que não possuem nenhum empréstimo registrado.
9. **Livros nunca emprestados:** Liste ID e título dos livros sem qualquer registro em EMPRESTIMO.
10. **Filtro no ON:** Liste todos os alunos e apenas seus empréstimos com DT_EMPRESTIMO a partir de 01/01/2026, inclusive.
11. **USING:** Liste livros e editoras usando USING; mostre a coluna mesclada ID_EDITORA.
12. **NATURAL com análise de risco:** Para exatamente o esquema informado, associe LIVRO a EDITORA por NATURAL JOIN e explique a fragilidade.
13. **Self join:** Liste uma vez cada par de alunos diferentes da mesma turma, com suas matrículas e nomes.
14. **Três tabelas:** Liste cada empréstimo com matrícula, nome do aluno e título do livro.
15. **Tabela associativa:** Liste todos os vínculos entre livros e autores, com seus IDs e nomes/títulos.
16. **Quatro tabelas, empréstimos em aberto:** Liste empréstimos em aberto com aluno, livro e editora; preserve empréstimos que não encontrem editora.
17. **Contagem incluindo zero:** Conte todos os empréstimos por aluno, incluindo quem nunca emprestou.
18. **Contagem de abertos incluindo zero:** Conte empréstimos em aberto por aluno, mantendo também alunos com apenas devoluções ou nenhum empréstimo.
19. **Livros por editora:** Conte os livros cadastrados por editora, incluindo editoras sem livros; não conte QTD de exemplares.
20. **Contar após multiplicar por autores:** Por aluno, conte empréstimos distintos cujo livro tenha ao menos um vínculo de autor; mantenha todos os alunos, inclusive com zero.

## Gabarito comentado

### 01 — Junção implícita

```sql
SELECT l.ID_LIVRO, l.TITULO, e.NOME AS EDITORA
FROM LIVRO l, EDITORA e
WHERE e.ID_EDITORA = l.ID_EDITORA;
```

Uma linha por livro com editora correspondente. É a forma antiga do exercício 3.

Fundamento: F1 §6.1.4.4.1; I1 — [URLs e seções](fontes.md).

### 02 — Todas as possibilidades

```sql
SELECT a.MATRICULA, l.ID_LIVRO
FROM ALUNO a
CROSS JOIN LIVRO l;
```

Quantidade = número de alunos × número de livros. Não consultar EMPRESTIMO.

Fundamento: F1 §6.1.4.4; B2 — [URLs e seções](fontes.md).

### 03 — INNER explícito

```sql
SELECT l.ID_LIVRO, l.TITULO, e.NOME AS EDITORA
FROM LIVRO l
INNER JOIN EDITORA e ON e.ID_EDITORA = l.ID_EDITORA;
```

Deve selecionar os mesmos pares do exercício 1.

Fundamento: F1 §6.1.4.2.1; I1 — [URLs e seções](fontes.md).

### 04 — Filtro de editora

```sql
SELECT l.ID_LIVRO, l.TITULO, e.NOME AS EDITORA
FROM LIVRO l
JOIN EDITORA e ON e.ID_EDITORA = l.ID_EDITORA
WHERE e.CIDADE = 'São Paulo';
```

O texto da cidade é critério do exercício; resultados dependem dos dados e da collation.

Fundamento: F1 §6.1.5 — [URLs e seções](fontes.md).

### 05 — Alunos e empréstimos, com ausência

```sql
SELECT a.MATRICULA, a.NOME, em.ID_EMPRESTIMO
FROM ALUNO a
LEFT JOIN EMPRESTIMO em ON em.MATRICULA = a.MATRICULA;
```

Aluno sem empréstimos aparece com ID_EMPRESTIMO NULL; aluno com vários aparece várias vezes.

Fundamento: F1 §6.1.4.1 — [URLs e seções](fontes.md).

### 06 — RIGHT JOIN

```sql
SELECT a.MATRICULA, a.NOME, em.ID_EMPRESTIMO
FROM EMPRESTIMO em
RIGHT JOIN ALUNO a ON a.MATRICULA = em.MATRICULA;
```

Mesmo conjunto de linhas do 5, desconsiderando a ordem.

Fundamento: F1 §6.1.4.1 — [URLs e seções](fontes.md).

### 07 — FULL JOIN

```sql
SELECT l.ID_LIVRO, l.TITULO, l.ID_EDITORA AS FK_EDITORA,
       e.ID_EDITORA AS PK_EDITORA, e.NOME AS EDITORA
FROM LIVRO l
FULL OUTER JOIN EDITORA e ON e.ID_EDITORA = l.ID_EDITORA;
```

Livros sem editora só serão possíveis se o DDL permitir; não exigir violação de FK para testar.

Fundamento: F1 §6.1.4.1 — [URLs e seções](fontes.md).

### 08 — Nunca emprestaram

```sql
SELECT a.MATRICULA, a.NOME
FROM ALUNO a
LEFT JOIN EMPRESTIMO em ON em.MATRICULA = a.MATRICULA
WHERE em.ID_EMPRESTIMO IS NULL;
```

O teste usa o identificador assumido não nulo, não DT_DEVOLUCAO.

Fundamento: F1 §6.1.4.1; derivação em 03 — [URLs e seções](fontes.md).

### 09 — Livros nunca emprestados

```sql
SELECT l.ID_LIVRO, l.TITULO
FROM LIVRO l
LEFT JOIN EMPRESTIMO em ON em.ID_LIVRO = l.ID_LIVRO
WHERE em.ID_EMPRESTIMO IS NULL;
```

Um livro que foi emprestado e devolvido não satisfaz o pedido.

Fundamento: F1 §6.1.4.1; derivação em 03 — [URLs e seções](fontes.md).

### 10 — Filtro no ON

```sql
SELECT a.MATRICULA, a.NOME, em.ID_EMPRESTIMO
FROM ALUNO a
LEFT JOIN EMPRESTIMO em
  ON em.MATRICULA = a.MATRICULA
 AND em.DT_EMPRESTIMO >= DATE '2026-01-01';
```

Quem possui somente empréstimos anteriores também precisa aparecer com NULL.

Fundamento: S1; S2; F1 §6.1.4 — [URLs e seções](fontes.md).

### 11 — USING

```sql
SELECT ID_EDITORA, l.ID_LIVRO, l.TITULO, e.NOME AS EDITORA
FROM LIVRO l
JOIN EDITORA e USING (ID_EDITORA);
```

USING recebe o nome compartilhado sem prefixo de alias. Dialect 3.

Fundamento: F1 §6.1.4.2.2 — [URLs e seções](fontes.md).

### 12 — NATURAL com análise de risco

```sql
SELECT l.ID_LIVRO, l.TITULO, e.NOME AS EDITORA
FROM LIVRO l
NATURAL JOIN EDITORA e;
```

Hoje o nome comum é ID_EDITORA. Uma nova coluna homônima acrescentaria condição; preferir ON/USING em manutenção.

Fundamento: F1 §6.1.4.3 — [URLs e seções](fontes.md).

### 13 — Self join

```sql
SELECT a1.MATRICULA AS MAT_1, a1.NOME AS ALUNO_1,
       a2.MATRICULA AS MAT_2, a2.NOME AS ALUNO_2, a1.TURMA
FROM ALUNO a1
JOIN ALUNO a2 ON a2.TURMA = a1.TURMA
             AND a1.MATRICULA < a2.MATRICULA;
```

A ordem estrita elimina pares reflexivos e espelhados. Turmas NULL não correspondem por igualdade.

Fundamento: B2; F1 §6.1.4.5 — [URLs e seções](fontes.md).

### 14 — Três tabelas

```sql
SELECT em.ID_EMPRESTIMO, a.MATRICULA, a.NOME AS ALUNO,
       l.ID_LIVRO, l.TITULO
FROM EMPRESTIMO em
JOIN ALUNO a ON a.MATRICULA = em.MATRICULA
JOIN LIVRO l ON l.ID_LIVRO = em.ID_LIVRO;
```

Sob as PKs/FKs assumidas, uma linha por empréstimo.

Fundamento: F1 §6.1.4; L1 capítulo 5 — [URLs e seções](fontes.md).

### 15 — Tabela associativa

```sql
SELECT l.ID_LIVRO, l.TITULO, au.ID_AUTOR, au.NOME AS AUTOR
FROM LIVRO l
JOIN LIVRO_AUTOR la ON la.ID_LIVRO = l.ID_LIVRO
JOIN AUTOR au ON au.ID_AUTOR = la.ID_AUTOR;
```

Um livro com dois autores aparece em dois vínculos.

Fundamento: B2 — [URLs e seções](fontes.md).

### 16 — Quatro tabelas, empréstimos em aberto

```sql
SELECT em.ID_EMPRESTIMO, a.NOME AS ALUNO,
       l.TITULO, e.NOME AS EDITORA
FROM EMPRESTIMO em
JOIN ALUNO a ON a.MATRICULA = em.MATRICULA
JOIN LIVRO l ON l.ID_LIVRO = em.ID_LIVRO
LEFT JOIN EDITORA e ON e.ID_EDITORA = l.ID_EDITORA
WHERE em.DT_DEVOLUCAO IS NULL;
```

O LEFT está na editora. O WHERE testa a tabela base EMPRESTIMO, seguindo a convenção de empréstimo aberto.

Fundamento: F1 §6.1.4; hipótese em 01 — [URLs e seções](fontes.md).

### 17 — Contagem incluindo zero

```sql
SELECT a.MATRICULA, a.NOME,
       COUNT(em.ID_EMPRESTIMO) AS TOTAL
FROM ALUNO a
LEFT JOIN EMPRESTIMO em ON em.MATRICULA = a.MATRICULA
GROUP BY a.MATRICULA, a.NOME
ORDER BY a.MATRICULA;
```

COUNT da PK direita gera zero para ausência; COUNT(*) geraria um.

Fundamento: F3 §9.2.2; F1 §6.1.6 — [URLs e seções](fontes.md).

### 18 — Contagem de abertos incluindo zero

```sql
SELECT a.MATRICULA, a.NOME,
       COUNT(em.ID_EMPRESTIMO) AS EM_ABERTO
FROM ALUNO a
LEFT JOIN EMPRESTIMO em
  ON em.MATRICULA = a.MATRICULA
 AND em.DT_DEVOLUCAO IS NULL
GROUP BY a.MATRICULA, a.NOME;
```

Não colocar apenas DT_DEVOLUCAO IS NULL no WHERE: alunos que só têm devoluções poderiam desaparecer.

Fundamento: S1; F3; derivação em 03 — [URLs e seções](fontes.md).

### 19 — Livros por editora

```sql
SELECT e.ID_EDITORA, e.NOME,
       COUNT(l.ID_LIVRO) AS TOTAL_TITULOS
FROM EDITORA e
LEFT JOIN LIVRO l ON l.ID_EDITORA = e.ID_EDITORA
GROUP BY e.ID_EDITORA, e.NOME;
```

O pedido conta registros de LIVRO. Somar QTD responderia outra pergunta.

Fundamento: F3 §9.2.2; F1 §6.1.6 — [URLs e seções](fontes.md).

### 20 — Contar após multiplicar por autores

```sql
SELECT a.MATRICULA, a.NOME,
       COUNT(DISTINCT em.ID_EMPRESTIMO) AS TOTAL
FROM ALUNO a
LEFT JOIN (
  EMPRESTIMO em
  JOIN LIVRO_AUTOR la ON la.ID_LIVRO = em.ID_LIVRO
) ON em.MATRICULA = a.MATRICULA
GROUP BY a.MATRICULA, a.NOME;
```

O INNER entre empréstimo e ponte delimita os empréstimos elegíveis; o LEFT externo preserva alunos. DISTINCT impede contar um empréstimo várias vezes por seus autores. A validade dos vínculos de AUTOR pressupõe as FKs informadas como hipótese.

Fundamento: F1 §6.1.4 e sintaxe de joined-table; F3 — [URLs e seções](fontes.md).

## Roteiro de conferência em sala

Crie uma base descartável com o DDL validado pelo professor. Inclua, no mínimo: aluno sem empréstimo; aluno só com devoluções; aluno com dois empréstimos; dois alunos homônimos; livro nunca emprestado; editora vazia; livro com dois autores. Se permitido pelo DDL, inclua livro com ID_EDITORA nulo. Não crie órfão que viole a FK para conseguir uma demonstração.

Conferências propostas: exercícios 1 e 3 devem produzir os mesmos pares; 5 e 6 devem concordar; 2 deve ter |ALUNO| × |LIVRO| linhas; 17 deve ter uma linha por matrícula; o aluno sem empréstimo deve ter zero em 17 e 18. No exercício 20, um empréstimo de livro com dois autores conta uma vez, e um de livro sem autor conta zero.

Microcenário autoral para conferência manual: Ana/1 não tem empréstimos; Beto/2 tem empréstimo 100 devolvido, de livro com dois autores; Caio/3 tem empréstimos 101 aberto e 102 devolvido, ambos de livro sem autor. Resultado 17: (1,0), (2,1), (3,2); resultado 18: (1,0), (2,0), (3,1); resultado 20: (1,0), (2,1), (3,0). Esses são resultados deduzidos, não uma transcrição de execução.

