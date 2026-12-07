# Aula 07 — INNER JOIN com ON

## Ideia e leitura

INNER JOIN produz pares que satisfazem ON; JOIN sem tipo explícito usa INNER. Uma linha pode participar de vários pares. [F1, §6.1.4.1](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

Exemplo autoral — localizar a editora de cada livro que possui correspondência:

```sql
SELECT l.ID_LIVRO, l.TITULO,
       e.ID_EDITORA, e.NOME AS NOME_EDITORA
FROM LIVRO l
INNER JOIN EDITORA e
  ON e.ID_EDITORA = l.ID_EDITORA
ORDER BY l.ID_LIVRO;
```

Leia: para cada par livro/editora, aceite o par quando os identificadores comparados forem iguais. Não significa “juntar por posição” nem “pegar só a primeira editora”.

## Microexemplo autoral

Dados fictícios: editoras (1, Aurora), (2, Horizonte), (3, Vazia); livros (10, SQL, editora 1), (11, Redes, editora 1), (12, Lógica, editora NULL).

| ID_LIVRO | TITULO | ID_EDITORA | NOME_EDITORA |
|---|---|---|---|
| 10 | SQL | 1 | Aurora |
| 11 | Redes | 1 | Aurora |

Derivação: a editora 1 participa de dois pares. A editora 3 não aparece. O livro 12 não encontra igualdade com uma editora; sua existência só é possível se o DDL permitir FK nula. Igualdade comum não faz NULL corresponder a NULL. [F1, §6.1.4.5](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

## ON e WHERE

Exemplo autoral de vínculo mais filtro de negócio:

```sql
SELECT a.MATRICULA, a.NOME, em.ID_EMPRESTIMO
FROM ALUNO a
JOIN EMPRESTIMO em ON em.MATRICULA = a.MATRICULA
WHERE a.TURMA = 'BD1';
```

Para este INNER JOIN, mover a condição da turma para ON preserva os pares selecionados. Isso não autoriza fazer a mesma transformação indiscriminadamente em OUTER JOIN. [S1](https://stackoverflow.com/questions/354070/sql-join-what-is-the-difference-between-where-clause-and-on-clause/354095)

## Mais do que igualdade

ON aceita predicados, não apenas vínculo PK/FK. Exemplo autoral de livros diferentes em que o primeiro é mais barato:

```sql
SELECT barato.ID_LIVRO AS LIVRO_BARATO,
       caro.ID_LIVRO AS LIVRO_CARO
FROM LIVRO barato
JOIN LIVRO caro ON barato.PRECO < caro.PRECO;
```

Esse self join tem sentido distinto de empréstimos ou editoras; pode gerar muitos pares. O guia de Eder discute junções por predicados e distingue a ordem lógica da execução escolhida pelo otimizador. [B2](https://blog.jooq.org/a-probably-incomplete-comprehensive-guide-to-the-many-different-ways-to-join-tables-in-sql/)

## O que não concluir

Ver o mesmo aluno três vezes pode significar três empréstimos legítimos. Antes de usar DISTINCT, defina a unidade do relatório: aluno, empréstimo ou par aluno/livro. O comportamento de todas as combinações correspondentes é documentado; a escolha da unidade é decisão de modelagem do exercício. [F1, §6.1.4.1](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

Leitura complementar: Alan Beaulieu, *Learning SQL*, 3ª edição, capítulo 5. A página da editora confirma os tópicos produto cartesiano, INNER JOIN, múltiplas tabelas e self join; não foi pressuposto acesso integral ao livro. [L1](https://www.oreilly.com/library/view/learning-sql-3rd/9781492057604/)

