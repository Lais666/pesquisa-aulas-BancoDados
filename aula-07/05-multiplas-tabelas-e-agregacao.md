# Aula 07 — Múltiplas tabelas, agregação e índices

## Defina a unidade antes de juntar

Exemplo autoral: uma linha por empréstimo, com aluno, livro e editora.

```sql
SELECT em.ID_EMPRESTIMO, a.MATRICULA, a.NOME AS ALUNO,
       l.TITULO, e.NOME AS EDITORA, em.DT_EMPRESTIMO
FROM EMPRESTIMO em
JOIN ALUNO a ON a.MATRICULA = em.MATRICULA
JOIN LIVRO l ON l.ID_LIVRO = em.ID_LIVRO
LEFT JOIN EDITORA e ON e.ID_EDITORA = l.ID_EDITORA;
```

Com as PKs pressupostas em [01](01-juncao-no-where-e-cross.md), as ligações não multiplicam um empréstimo; INNER pode eliminá-lo se não houver aluno ou livro correspondente. O LEFT preserva a linha intermediária mesmo sem editora. Misturar INNER e LEFT exige avaliar cada resultado intermediário. [F1, §6.1.4.1](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

## Relação muitos para muitos

Exemplo autoral: uma linha por vínculo livro/autor.

```sql
SELECT l.ID_LIVRO, l.TITULO, au.ID_AUTOR, au.NOME AS AUTOR
FROM LIVRO l
JOIN LIVRO_AUTOR la ON la.ID_LIVRO = l.ID_LIVRO
JOIN AUTOR au ON au.ID_AUTOR = la.ID_AUTOR;
```

LIVRO_AUTOR é a ponte no esquema proposto. Dois autores produzem duas linhas do mesmo livro; isso não é duplicação indevida. A associação por tabela intermediária é ilustrada em [B2](https://blog.jooq.org/a-probably-incomplete-comprehensive-guide-to-the-many-different-ways-to-join-tables-in-sql/).

## Contar empréstimos por aluno, incluindo zero

```sql
SELECT a.MATRICULA, a.NOME,
       COUNT(em.ID_EMPRESTIMO) AS TOTAL_EMPRESTIMOS
FROM ALUNO a
LEFT JOIN EMPRESTIMO em ON em.MATRICULA = a.MATRICULA
GROUP BY a.MATRICULA, a.NOME
ORDER BY a.MATRICULA;
```

COUNT(expressão) ignora NULL; COUNT(*) conta linhas, inclusive as estendidas pelo LEFT. Assim, para um aluno sem empréstimos, o primeiro dá zero e COUNT(*) daria um. Agrupe a matrícula junto com o nome para não fundir homônimos. [F3, §9.2.2](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-aggfuncs-general.html), [F1, §6.1.6](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

Exemplo autoral: conte somente empréstimos em aberto, mantendo todos os alunos:

```sql
SELECT a.MATRICULA, a.NOME,
       COUNT(em.ID_EMPRESTIMO) AS EM_ABERTO
FROM ALUNO a
LEFT JOIN EMPRESTIMO em
  ON em.MATRICULA = a.MATRICULA
 AND em.DT_DEVOLUCAO IS NULL
GROUP BY a.MATRICULA, a.NOME;
```

Para mostrar somente alunos com ao menos dois empréstimos, acrescente HAVING COUNT(em.ID_EMPRESTIMO) >= 2 à primeira consulta, depois do GROUP BY e antes de ORDER BY. WHERE filtra linhas; HAVING filtra grupos. [F1, §§6.1.5–6.1.6.1](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

## Multiplicação antes de contar

Cenário autoral: um empréstimo refere-se a um livro com três autores. Se o relatório junta também LIVRO_AUTOR, esse empréstimo participa de três linhas. COUNT(em.ID_EMPRESTIMO) resulta em 3, embora tenha ocorrido um único empréstimo. É consequência da multiplicidade de pares, não defeito do COUNT. [F1, §6.1.4.1](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

Se a pergunta é quantos empréstimos distintos há por aluno depois dessa expansão:

```sql
SELECT a.MATRICULA, a.NOME,
       COUNT(DISTINCT em.ID_EMPRESTIMO) AS TOTAL
FROM ALUNO a
LEFT JOIN EMPRESTIMO em ON em.MATRICULA = a.MATRICULA
LEFT JOIN LIVRO_AUTOR la ON la.ID_LIVRO = em.ID_LIVRO
GROUP BY a.MATRICULA, a.NOME;
```

COUNT DISTINCT remove repetições do identificador contado. Não use SUM(DISTINCT l.PRECO) para “corrigir” multiplicação: livros diferentes podem ter o mesmo preço. Alternativa didática: agregue primeiro no nível correto e depois associe o resumo. [F3](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-aggfuncs-general.html)

```sql
SELECT a.MATRICULA, a.NOME, COALESCE(t.TOTAL, 0) AS TOTAL
FROM ALUNO a
LEFT JOIN (
  SELECT em.MATRICULA, COUNT(*) AS TOTAL
  FROM EMPRESTIMO em
  GROUP BY em.MATRICULA
) t ON t.MATRICULA = a.MATRICULA;
```

Neste exemplo autoral, não há grupo para quem nunca emprestou; COALESCE converte a ausência do resumo em zero. Sintaxe de tabela derivada: [F1, §6.1.3.3](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html).

## Desempenho e índices de FK no Firebird

Firebird cria índices para restrições PRIMARY KEY, UNIQUE e FOREIGN KEY; ter uma coluna chamada ID_EDITORA não cria a restrição nem seu índice. O DDL real precisa ser conferido. [F2, §5.5.1](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-index.html)

Checklist didático, sem prometer ganho medido:

1. Confira as FKs de LIVRO.ID_EDITORA, EMPRESTIMO.ID_LIVRO, EMPRESTIMO.MATRICULA e das duas ligações em LIVRO_AUTOR.
2. Confira índices já existentes antes de propor novos: evite repetir automaticamente o índice da FK.
3. Examine plano e medidas com dados representativos; “existe índice” não significa “este plano o usará”.
4. Após grandes alterações de volume, avalie atualização de estatísticas de seletividade; a referência explica seu efeito nas escolhas do otimizador. [F2, §5.5.4](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-index.html)

**[NÃO CONFIRMADO]** Não foram medidos tempo, leituras ou plano no BIBLIOTECA real. Não há recomendação universal de índice composto neste material.

A referência alerta que a coluna mesclada de USING em um filtro pode interferir no índice; qualificar a coluna de um lado pode mudar o plano. Em OUTER JOIN, antes de qualificar, confirme se você deseja a coluna de origem ou a mesclada, pois a semântica pode mudar. [F1, §6.1.4.2.2](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

Em um plano do Firebird, NATURAL descreve varredura natural da fonte; não confunda essa notação com NATURAL JOIN na consulta. Veja os exemplos de planos na referência, §6.1.8. [F1](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

Para inspecionar o plano no isql conectado ao seu banco, os comandos abaixo são do cliente isql, não instruções SQL para enviar por qualquer driver:

```text
SET PLAN ON;
SET EXPLAIN ON;
```

Execute então a consulta que deseja analisar. O plano simples e o detalhado ajudam a conferir os acessos; não foi gerado um plano fictício para BIBLIOTECA. [F1, §6.1.8](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

