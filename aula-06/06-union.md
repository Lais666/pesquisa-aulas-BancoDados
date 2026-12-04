# Aula 06 — UNION e UNION ALL

Alvo: Firebird 5, dialeto 3. Exemplos autorais; [NÃO CONFIRMADO] execução no banco real. [Fontes](fontes.md).

## 1. Compatibilidade e duplicatas

UNION combina linhas de consultas com a mesma quantidade de colunas e tipos correspondentes compatíveis; use CAST para explicitar o tipo comum. UNION remove linhas duplicadas; UNION ALL preserva-as. A comparação considera a linha projetada inteira. Confronto de compatibilidade e semântica: [IBExpert — UNION][I1].

Os nomes das colunas vêm do primeiro SELECT. ORDER BY global fica no final e, diretamente no UNION, usa posições inteiras iniciadas em 1; ASC/DESC e NULLS FIRST/LAST são permitidos. Uma tabela derivada permite ordenar por nomes externamente. Fonte: [Firebird 5, §6.1.9][U1].

## 2. Experimento com sobreposição

```sql
-- IDs dos livros antigos ou baratos, sem repetir a mesma linha.
SELECT ID_LIVRO, TITULO
FROM LIVRO
WHERE ANO < 2000
UNION
SELECT ID_LIVRO, TITULO
FROM LIVRO
WHERE PRECO < 30
ORDER BY 2, 1;
```

Se um livro satisfizer ambos os filtros, a linha ID_LIVRO/TITULO entra uma vez. Trocando por UNION ALL, entra duas vezes. Dedução das regras de [I1][U1].

```sql
-- Relatório em que a origem faz parte da linha.
SELECT ID_LIVRO, CAST('ANTIGO' AS VARCHAR(12)) AS CRITERIO
FROM LIVRO
WHERE ANO < 2000
UNION ALL
SELECT ID_LIVRO, CAST('BARATO' AS VARCHAR(12))
FROM LIVRO
WHERE PRECO < 30
ORDER BY 1, 2;
```

Mesmo com UNION, o mesmo ID com critérios distintos não seria uma duplicata de linha inteira. Exemplo autoral para mostrar por que “remover duplicatas” não significa “deduplicar pela chave”.

## 3. Tipos explícitos e NULL tipado

```sql
-- Duas métricas na mesma estrutura textual/numérica.
SELECT CAST('LIVROS' AS VARCHAR(20)) AS METRICA,
       CAST(COUNT(*) AS BIGINT) AS TOTAL
FROM LIVRO
UNION ALL
SELECT CAST('EMPRESTIMOS' AS VARCHAR(20)),
       CAST(COUNT(*) AS BIGINT)
FROM EMPRESTIMO
ORDER BY 1;
```

```sql
-- Demonstrar uma coluna ausente em um dos conjuntos.
SELECT ID_LIVRO, CAST(PRECO AS DECIMAL(18,2)) AS VALOR
FROM LIVRO
WHERE PRECO IS NOT NULL
UNION ALL
SELECT ID_LIVRO, CAST(NULL AS DECIMAL(18,2))
FROM LIVRO
WHERE PRECO IS NULL
ORDER BY 1;
```

CAST é documentado em [§8.5.1][C1]. Os tamanhos e escalas acima são escolhas didáticas; [NÃO CONFIRMADO] adequação aos maiores valores existentes na BIBLIOTECA.

## 4. Ordenar por nome usando consulta externa

```sql
SELECT U.ID_LIVRO, U.TITULO
FROM (
  SELECT ID_LIVRO, TITULO FROM LIVRO WHERE ANO < 2000
  UNION
  SELECT ID_LIVRO, TITULO FROM LIVRO WHERE PRECO < 30
) U
ORDER BY U.TITULO, U.ID_LIVRO;
```

Para a forma simples da aula, basta um ORDER BY final. Isso não significa proibir toda ordenação interna: Firebird 5 documenta operandos entre parênteses com ORDER BY/FETCH para selecionar subconjuntos [U1]. Eles não garantem a ordem global.

## 5. Decisão de uso

- Proposta autoral: escolher UNION quando a pergunta pede conjunto sem repetição.
- Proposta autoral: escolher UNION ALL quando cada ocorrência/origem importa.
- [NÃO CONFIRMADO] Ganho de desempenho de uma variante no banco do aluno. Não há plano nem medição; não apresentar percentuais ou regra de “sempre mais rápido”.

[I1]: https://www.ibexpert.net/ibe/index.php?n=Doc.DataRetrieval
[U1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html
[C1]: https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-casting.html
