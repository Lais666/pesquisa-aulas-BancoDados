# SELECT, ordenação e paginação

## Projeção, AS e DISTINCT
AS nomeia uma expressão ou tabela. DISTINCT elimina duplicatas da combinação de colunas projetadas, não apenas da primeira; não garante ordem. ORDER BY ordena; ASC é crescente, DESC decrescente. Fonte: [SELECT 5.0, §§6.1.2 e 6.1.10](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html).

```sql
SELECT L.ID_LIVRO AS CODIGO, L.TITULO AS "Título"
FROM LIVRO AS L
ORDER BY CODIGO;

SELECT DISTINCT ID_EDITORA
FROM LIVRO
ORDER BY ID_EDITORA NULLS LAST;
```

O segundo exemplo deve produzir 1, 2, 3 e NULL sobre a carga intacta. É dedução didática. SELECT DISTINCT ID_EDITORA, ID_LIVRO não tem a mesma finalidade: a PK deixa cada par diferente.

## Ordenar NULL explicitamente
```sql
SELECT ID_LIVRO, PRECO FROM LIVRO
ORDER BY PRECO ASC NULLS LAST, ID_LIVRO;

SELECT ID_LIVRO, PRECO FROM LIVRO
ORDER BY PRECO DESC NULLS FIRST, ID_LIVRO;
```

NULLS FIRST/LAST posiciona nulos antes/depois dos valores, independentemente de ASC/DESC. Fonte: [§6.1.10](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html).

**Divergência documental:** a seção 5.0 consultada afirma genericamente que NULLS FIRST é o padrão. As [notas oficiais de migração](https://www.firebirdsql.org/file/documentation/release_notes/html/install210.html) descrevem NULL no início em ASC e no fim em DESC; o [Null Guide, Sorts](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html) registra a mesma regra desde 2.0. [NÃO CONFIRMADO] Verificação em execução do padrão implícito em DESC no Firebird 5 neste ambiente. Não ensine “NULL sempre vem primeiro” com base naquela frase isolada; os exemplos especificam a posição.

## Três formas equivalentes
Objetivo: pular dois livros e obter os três seguintes, por ID.

```sql
SELECT FIRST 3 SKIP 2 ID_LIVRO, TITULO
FROM LIVRO ORDER BY ID_LIVRO;

SELECT ID_LIVRO, TITULO
FROM LIVRO ORDER BY ID_LIVRO
ROWS 3 TO 5;

SELECT ID_LIVRO, TITULO
FROM LIVRO ORDER BY ID_LIVRO
OFFSET 2 ROWS FETCH NEXT 3 ROWS ONLY;
```

Esperado nas três: IDs 3, 4, 5. FIRST limita quantidade; SKIP descarta quantidade. ROWS m TO n usa posições inclusivas iniciadas em 1. OFFSET descarta quantidade; FETCH limita quantidade. Fonte: [§§6.1.1, 6.1.11 e 6.1.12](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html).

| Desejo | FIRST/SKIP | ROWS | OFFSET/FETCH |
|---|---|---|---|
| Primeiros 3 | FIRST 3 | ROWS 3 | FETCH FIRST 3 ROWS ONLY |
| Pular 2, pegar 3 | FIRST 3 SKIP 2 | ROWS 3 TO 5 | OFFSET 2 ROWS FETCH NEXT 3 ROWS ONLY |

FIRST/SKIP e ROWS são específicos do Firebird; OFFSET/FETCH é a forma padrão recomendada na referência. Não misture mecanismos no mesmo nível de consulta. FIRST 0 e ROWS 0 retornam conjunto vazio; negativos não são atalhos para contar do fim. Fonte: [limitação de linhas](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html).

OFFSET/FETCH aceita literais inteiros ou parâmetros; calcule o deslocamento na aplicação: página de tamanho k, numerada desde 1, usa (página − 1) × k. A fórmula é dedução aritmética; a restrição de sintaxe vem de [§6.1.12](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html).

## Ordem estável
Use chave de desempate, por exemplo PRECO, ID_LIVRO. Sem ORDER BY não há ordem garantida. Fonte: [ORDER BY](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html). A recomendação de incluir a PK decorre de precisar distinguir empates.

Paginar entre transações com alterações concorrentes não representa necessariamente o mesmo conjunto; o isolamento define a visão transacional. Fonte: [isolamento](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-transacs.html). Os exercícios assumem dados imóveis.
