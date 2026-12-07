# Aula 07 — OUTER JOINs, NULL e ausência

## Preservação

| Operador | Linhas preservadas sem correspondência |
|---|---|
| LEFT [OUTER] JOIN | lado esquerdo |
| RIGHT [OUTER] JOIN | lado direito |
| FULL [OUTER] JOIN | ambos os lados |

As colunas do lado ausente recebem NULL; OUTER é opcional. [F1, §6.1.4.1](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

Exemplos autorais:

```sql
-- Todos os alunos, com seus empréstimos quando houver
SELECT a.MATRICULA, a.NOME, em.ID_EMPRESTIMO
FROM ALUNO a
LEFT JOIN EMPRESTIMO em ON em.MATRICULA = a.MATRICULA;

-- Mesma preservação, reescrita com RIGHT
SELECT a.MATRICULA, a.NOME, em.ID_EMPRESTIMO
FROM EMPRESTIMO em
RIGHT JOIN ALUNO a ON a.MATRICULA = em.MATRICULA;

-- Livros e editoras, preservando os dois lados
SELECT l.ID_LIVRO, l.TITULO, e.ID_EDITORA, e.NOME
FROM LIVRO l
FULL OUTER JOIN EDITORA e ON e.ID_EDITORA = l.ID_EDITORA;
```

Com FK obrigatória válida, todo livro já teria editora: nesse cenário, o FULL acrescentaria apenas editoras sem livros em relação ao INNER. Um livro com FK nula pode aparecer sem editora se a coluna permitir NULL. **[NÃO CONFIRMADO]** O DDL real não foi fornecido; não afirmar existência de órfãos.

## ON versus WHERE: a pegadinha

Considere a tarefa “todos os alunos e os empréstimos feitos a partir de 01/01/2026”. Data fixa escolhida para o exercício.

```sql
-- Correto para preservar todos os alunos
SELECT a.MATRICULA, a.NOME, em.ID_EMPRESTIMO
FROM ALUNO a
LEFT JOIN EMPRESTIMO em
  ON em.MATRICULA = a.MATRICULA
 AND em.DT_EMPRESTIMO >= DATE '2026-01-01';
```

```sql
-- Outro resultado: só alunos com empréstimo que passa no filtro
SELECT a.MATRICULA, a.NOME, em.ID_EMPRESTIMO
FROM ALUNO a
LEFT JOIN EMPRESTIMO em ON em.MATRICULA = a.MATRICULA
WHERE em.DT_EMPRESTIMO >= DATE '2026-01-01';
```

A segunda condição rejeita a linha estendida com NULL: seu efeito, neste caso, é o de um INNER JOIN com o mesmo filtro. Não é qualquer WHERE que provoca isso; WHERE sobre a turma do aluno ou IS NULL tem outra semântica. [S1](https://stackoverflow.com/questions/354070/sql-join-what-is-the-difference-between-where-clause-and-on-clause/354095), [S2](https://stackoverflow.com/questions/3256304/why-does-adding-certain-conditions-to-a-left-join-turn-it-into-an-inner-join)

Microexemplo autoral: Ana não tem empréstimos; Beto tem apenas um de 2025; Caio tem um de 2026. Filtro no ON: Ana/NULL, Beto/NULL, Caio/empréstimo. Filtro no WHERE: somente Caio/empréstimo.

Acrescentar “OR em.ID_EMPRESTIMO IS NULL” ao segundo WHERE não recupera Beto: ele teve correspondência no JOIN original, portanto não recebeu uma nova linha sintética com NULL. Esta conclusão é derivada do microexemplo, não uma execução no banco.

## Anti-join: quem não tem correspondência

Exemplo autoral — alunos que nunca emprestaram:

```sql
SELECT a.MATRICULA, a.NOME
FROM ALUNO a
LEFT JOIN EMPRESTIMO em ON em.MATRICULA = a.MATRICULA
WHERE em.ID_EMPRESTIMO IS NULL;
```

A coluna testada deve identificar com segurança uma linha existente: aqui se pressupõe ID_EMPRESTIMO como PK não nula. Testar DT_DEVOLUCAO IS NULL confundiria empréstimo em aberto com ausência de empréstimo. Derivação da preservação e do preenchimento com NULL de [F1, §6.1.4.1](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html).

Exemplo — alunos sem empréstimo em aberto:

```sql
SELECT a.MATRICULA, a.NOME
FROM ALUNO a
LEFT JOIN EMPRESTIMO em
  ON em.MATRICULA = a.MATRICULA
 AND em.DT_DEVOLUCAO IS NULL
WHERE em.ID_EMPRESTIMO IS NULL;
```

Isso inclui quem nunca emprestou e quem já devolveu tudo. “Em aberto” segue a hipótese didática de [01](01-juncao-no-where-e-cross.md).

## NULL de origem e NULL de extensão

NULL no resultado pode vir da tabela ou ser introduzido pelo OUTER JOIN. Por isso, uma coluna de dados anulável não é marcador confiável de ausência. Igualdade não considera dois NULLs iguais; Firebird oferece IS NOT DISTINCT FROM quando a regra de negócio pede comparação que considere dois NULLs correspondentes. Não substitua automaticamente o vínculo de uma FK por esse operador. [F1, §6.1.4.5](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

