# Aula 07 — USING, NATURAL JOIN, aliases e self join

## USING

USING lista colunas de mesmo nome nos dois lados, com tipos compatíveis. Com SELECT *, a coluna de ligação aparece uma vez; em OUTER JOIN, a coluna mesclada pode esconder qual lado estava ausente. USING e NATURAL JOIN não são suportados em Dialect 1. [F1, §§6.1.4.2.2–6.1.4.3](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

Exemplo autoral:

```sql
SELECT ID_EDITORA, l.TITULO, e.NOME AS EDITORA
FROM LIVRO l
JOIN EDITORA e USING (ID_EDITORA);
```

Compare, para inspecionar cada lado:

```sql
SELECT l.ID_EDITORA AS FK_LIVRO,
       e.ID_EDITORA AS PK_EDITORA, l.TITULO, e.NOME
FROM LIVRO l
FULL JOIN EDITORA e USING (ID_EDITORA);
```

No segundo exemplo, os dois identificadores continuam acessíveis qualificados. Não escreva USING (l.ID_EDITORA): a lista contém nomes de coluna, sem qualificação. [F1, §6.1.4.2.2](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

## NATURAL JOIN: o esquema vira condição

NATURAL usa todas as colunas homônimas; sem nomes comuns, produz CROSS JOIN. [F1, §6.1.4.3](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

Aplicações autorais ao esquema recebido:

```sql
-- Hoje, o único nome comum é ID_EDITORA
SELECT l.ID_LIVRO, l.TITULO, e.NOME
FROM LIVRO l NATURAL JOIN EDITORA e;

-- Perigoso: o nome comum é NOME, não uma chave de relacionamento!
SELECT a.MATRICULA, a.NOME, e.ID_EDITORA
FROM ALUNO a NATURAL JOIN EDITORA e;

-- Sem coluna comum no esquema informado: todas as combinações
SELECT a.MATRICULA, l.ID_LIVRO
FROM ALUNO a NATURAL JOIN LIVRO l;
```

Se amanhã LIVRO ganhar CIDADE, o primeiro NATURAL passará a exigir também igualdade de CIDADE. Essa previsão é dedução da regra de nomes comuns. Recomendação didática: prefira ON ou USING explícito em consultas mantidas ao longo do tempo.

## Aliases

Exemplo autoral de nomes curtos para fontes e nomes claros para saída:

```sql
SELECT a.NOME AS NOME_ALUNO, em.ID_EMPRESTIMO
FROM ALUNO AS a
JOIN EMPRESTIMO AS em ON em.MATRICULA = a.MATRICULA;
```

O alias da fonte substitui seu nome na qualificação da consulta. Não misture ALUNO.NOME com FROM ALUNO a. Alias de coluna nomeia a saída; alias de tabela identifica uma ocorrência da fonte. [F1, §6.1.3.1](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

## Self join sem inventar uma hierarquia

O esquema não contém chefe, responsável ou aluno supervisor. Use um relacionamento realmente expressável: pares de alunos da mesma turma.

```sql
SELECT a1.MATRICULA AS MATRICULA_1, a1.NOME AS ALUNO_1,
       a2.MATRICULA AS MATRICULA_2, a2.NOME AS ALUNO_2,
       a1.TURMA
FROM ALUNO a1
JOIN ALUNO a2
  ON a2.TURMA = a1.TURMA
 AND a1.MATRICULA < a2.MATRICULA;
```

Derivação autoral: a desigualdade estrita elimina o par do aluno consigo mesmo e mantém só uma orientação de cada par. Para matrículas textuais, vale a ordem definida pelo tipo/collation, não uma ordem numérica presumida. Turmas NULL não casam por igualdade. Self join é uso repetido da mesma fonte com papéis distintos, não uma nova palavra-chave. [B2](https://blog.jooq.org/a-probably-incomplete-comprehensive-guide-to-the-many-different-ways-to-join-tables-in-sql/), [F1, §6.1.4.5](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

