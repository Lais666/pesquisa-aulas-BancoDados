# Aula 07 — Junção no WHERE e CROSS JOIN

Pesquisa em 04/12/2026. Público: curso técnico de Banco de Dados, Firebird 5, SQL Dialect 3. Leia também [fontes e critérios](fontes.md). Os exemplos são autorais, aplicando as regras citadas; não representam dados reais fornecidos.

## Contrato do banco BIBLIOTECA

Esquema recebido:

```text
EDITORA(ID_EDITORA,NOME,CIDADE)
LIVRO(ID_LIVRO,TITULO,ANO,PRECO,ID_EDITORA,QTD)
AUTOR(ID_AUTOR,NOME)
LIVRO_AUTOR(ID_LIVRO,ID_AUTOR)
ALUNO(MATRICULA,NOME,TURMA)
EMPRESTIMO(ID_EMPRESTIMO,ID_LIVRO,MATRICULA,DT_EMPRESTIMO,DT_PREVISTA,DT_DEVOLUCAO)
```

**[NÃO CONFIRMADO]** Não foram entregues DDL, tipos, restrições ou registros. Para os exemplos, adotamos como hipótese didática: os identificadores individuais são PK; LIVRO_AUTOR tem chave composta (ID_LIVRO, ID_AUTOR); as colunas de ligação são FKs para seus identificadores homônimos; DT_DEVOLUCAO nula significa empréstimo em aberto. Essas são convenções desta aula, a conferir no banco real. Nenhuma FK é inferida como efetivamente criada apenas pelo nome da coluna.

## Sintaxe antiga

A lista com vírgulas e o predicado no WHERE expressam uma junção implícita. A referência recomenda a escrita explícita. [F1, §6.1.4.4](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

```sql
SELECT l.ID_LIVRO, l.TITULO, e.NOME AS EDITORA
FROM LIVRO l, EDITORA e
WHERE l.ID_EDITORA = e.ID_EDITORA
  AND l.ANO >= 2020;
```

Reescrita autoral equivalente para este INNER JOIN:

```sql
SELECT l.ID_LIVRO, l.TITULO, e.NOME AS EDITORA
FROM LIVRO l
INNER JOIN EDITORA e ON e.ID_EDITORA = l.ID_EDITORA
WHERE l.ANO >= 2020;
```

O IBExpert apresenta essa separação entre vínculo e filtro; sua página contém exemplos antigos e erros tipográficos, portanto não deve ser copiada sem revisão. [I1](https://www.ibexpert.net/ibe/index.php?n=Doc.JOIN)

## Produto cartesiano explícito

```sql
SELECT a.MATRICULA, l.ID_LIVRO
FROM ALUNO a
CROSS JOIN LIVRO l;
```

Cada aluno é combinado com cada livro, independentemente de empréstimo. Com 3 alunos e 4 livros, são 12 pares; se uma entrada está vazia, são zero. É uma construção útil para gerar possibilidades, mas não prova uma associação registrada. [B2](https://blog.jooq.org/a-probably-incomplete-comprehensive-guide-to-the-many-different-ways-to-join-tables-in-sql/)

Comparação autoral com alunos A1/A2 e livros L1/L2:

| Aluno | Livro |
|---|---|
| A1 | L1 |
| A1 | L2 |
| A2 | L1 |
| A2 | L2 |

## Riscos e revisão

Exemplo propositalmente incorreto para “livros e suas editoras”:

```sql
SELECT l.TITULO, e.NOME
FROM LIVRO l, EDITORA e
WHERE l.ANO >= 2020;
```

Faltou o vínculo: cada livro selecionado combina com todas as editoras. O filtro de ano não corrige isso. Esta é uma dedução da semântica de produto cartesiano [F1, §6.1.4.4](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html).

Recomendação didática: escreva uma ligação por JOIN e revise a granularidade esperada. Em três tabelas, uma ligação esquecida pode deixar uma delas multiplicando o resultado inteiro. Não apresente “JOIN explícito é sempre mais rápido”: clareza de escrita não constitui medição de desempenho. Ordem lógica também não determina ordem física de execução. [B2](https://blog.jooq.org/a-probably-incomplete-comprehensive-guide-to-the-many-different-ways-to-join-tables-in-sql/)

Questão oral: 10 alunos × 7 livros, com nenhum empréstimo registrado, retornam quantos pares no CROSS JOIN? **70**, pois EMPRESTIMO nem participa dessa consulta.

