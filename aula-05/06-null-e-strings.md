# NULL, strings e padrões

## Aspas
No dialeto 3, apóstrofos delimitam texto; aspas duplas delimitam identificadores. Identificadores delimitados preservam caixa; os regulares são tratados sem distinção de caixa. Fontes: [literais](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-commons.html); [dialetos e identificadores](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-structure.html).

```sql
SELECT 'O''Reilly' AS EDITOR, 'SQL' AS "Tema da aula"
FROM RDB$DATABASE;
-- Dois apóstrofos representam um apóstrofo dentro do texto.
-- WHERE NOME = "Ana" procuraria um identificador Ana, não o texto Ana.
```

## Busca textual
| Predicado | Significado |
|---|---|
| LIKE 'SQL%' | prefixo SQL seguido de zero ou mais caracteres |
| LIKE 'A_a' | um caractere entre A e a |
| LIKE '%#_%' ESCAPE '#' | sublinhado literal em qualquer posição |
| LIKE '%#%%' ESCAPE '#' | porcentagem literal em qualquer posição |
| CONTAINING 'bird' | substring, sem distinguir caixa |
| STARTING WITH 'SQL' | prefixo literal, sem curingas de LIKE |
| SIMILAR TO 'SQL[0-9]+' | padrão SQL para a string inteira |

Fonte da tabela: [§4.2.2](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html). Sensibilidade de LIKE/STARTING WITH depende da collation; CONTAINING ignora caixa, mas acentos ainda dependem da collation. ESCAPE usa um caractere. SIMILAR TO é regex SQL, não uma promessa de compatibilidade com PCRE/JavaScript.

```sql
SELECT ID_LIVRO FROM LIVRO
WHERE TITULO LIKE '%#%%' ESCAPE '#' ORDER BY ID_LIVRO;
-- Esperado: 5.
SELECT ID_LIVRO FROM LIVRO
WHERE TITULO LIKE '%#_%' ESCAPE '#' ORDER BY ID_LIVRO;
-- Esperado: 6.
SELECT ID_LIVRO FROM LIVRO
WHERE TITULO CONTAINING 'FIREBIRD' ORDER BY ID_LIVRO;
-- Esperado: 1, 7.
SELECT ID_LIVRO FROM LIVRO
WHERE TITULO STARTING WITH 'SQL' ORDER BY ID_LIVRO;
-- Esperado: 2.
SELECT ID_LIVRO FROM LIVRO
WHERE TITULO SIMILAR TO '(SQL|Guia)%' ORDER BY ID_LIVRO;
-- Esperado: 2, 6 na collation sensível usada no esquema.
```

As previsões usam o esquema do arquivo 01, sem collation CI explícita; não as generalize para qualquer banco. Para validar a collation, compare:
```sql
SELECT
  ('Firebird' LIKE 'fire%') AS TESTE_LIKE,
  ('Firebird' CONTAINING 'fire') AS TESTE_CONTAINING
FROM RDB$DATABASE;
```

Fontes secundárias consultadas: [blog com exemplos de LIKE/CONTAINING](https://firebird21.wordpress.com/2014/01/05/eligiendo-entre-like-y-containing-en-los-select/); [tabela do IBExpert](https://www.ibexpert.net/ibe/index.php?n=Doc.ComparisonOperators). A generalização do blog sobre caixa precisa da ressalva da referência 5.0. A tabela IBExpert contém descrições inadequadas para IS NULL/IS NOT NULL; use a fonte oficial.

## Ausência não é vazio
NULL indica ausência/valor desconhecido; não é zero nem string vazia. IS NULL e IS NOT NULL testam ausência. `= NULL` e `<> NULL` não resolvem esse teste. Fontes: [Null Guide](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html); [IS NULL](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html).

```sql
SELECT ID_ALUNO FROM ALUNO WHERE EMAIL IS NULL ORDER BY ID_ALUNO;
-- Esperado: 2, 5.
SELECT ID_ALUNO FROM ALUNO WHERE EMAIL = '' ORDER BY ID_ALUNO;
-- Esperado: 4.
SELECT ID_ALUNO, COALESCE(EMAIL, '(ausente)') AS EMAIL_EXIBIDO
FROM ALUNO ORDER BY ID_ALUNO;
```

COALESCE não trata '' como NULL; NULLIF(EMAIL, '') pode converter vazio em NULL quando essa for a regra de negócio. Fonte: [COALESCE e NULLIF](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-conditional.html).

Concatenação e aritmética ordinárias propagam NULL: 'A' || NULL resulta em NULL. Fonte: [operações](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html). Para apresentação, use COALESCE; não substitua ausência por zero indiscriminadamente.

## IS DISTINCT FROM
Diferentemente de = e <>, IS DISTINCT FROM nunca produz UNKNOWN. Dois nulos não são distintos; um nulo e um valor são distintos. IS NOT DISTINCT FROM inverte o teste. Fonte: [§4.2.2.1.6](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html).

| A e B | A = B | A IS DISTINCT FROM B |
|---|---|---|
| 5 e 5 | TRUE | FALSE |
| 5 e 6 | FALSE | TRUE |
| 5 e NULL | UNKNOWN | TRUE |
| NULL e NULL | UNKNOWN | FALSE |

```sql
SELECT ID_ALUNO FROM ALUNO
WHERE EMAIL IS DISTINCT FROM '' ORDER BY ID_ALUNO;
-- Esperado: 1, 2, 3, 5, 6. Inclui ausência e exclui somente vazio.
```

## Lógica de três valores
BOOLEAN admite TRUE, FALSE e, quando anulável, UNKNOWN. Fonte: [BOOLEAN 5.0](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-booleantypes.html). WHERE conserva apenas TRUE; FALSE e UNKNOWN não passam. Fonte: [Searches](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html).

Tabela completa; V = TRUE, F = FALSE, U = UNKNOWN. Fonte: [Boolean operations](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html).

| A | B | A AND B | A OR B |
|---|---|---|---|
| V | V | V | V |
| V | F | F | V |
| V | U | U | V |
| F | V | F | V |
| F | F | F | F |
| F | U | F | U |
| U | V | U | V |
| U | F | F | U |
| U | U | U | U |

NOT V = F; NOT F = V; NOT U = U.

```sql
SELECT ID_ALUNO FROM ALUNO WHERE NOT ATIVO ORDER BY ID_ALUNO;
-- Esperado: 3, 6. Não inclui o aluno 5, cujo ATIVO é NULL.
SELECT ID_ALUNO FROM ALUNO WHERE ATIVO IS NOT TRUE ORDER BY ID_ALUNO;
-- Esperado: 3, 5, 6.
```

O segundo teste inclui FALSE e UNKNOWN. Fonte: [BOOLEAN e IS](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-booleantypes.html).

## Armadilha de NOT IN
```sql
SELECT ID_LIVRO FROM LIVRO
WHERE ID_EDITORA NOT IN (1, NULL) ORDER BY ID_LIVRO;
-- Esperado: nenhuma linha.

SELECT L.ID_LIVRO FROM LIVRO L
WHERE NOT EXISTS (
  SELECT 1 FROM EDITORA E
  WHERE E.ID_EDITORA = 1 AND E.ID_EDITORA = L.ID_EDITORA
)
ORDER BY L.ID_LIVRO;
-- Esperado: 2, 4, 5, 7, 8.
```

No primeiro caso, fora do valor 1 a presença de NULL impede concluir a exclusão. NOT EXISTS explicita outra regra: nenhum destino correspondente à editora 1, incluindo livro sem editora. Fontes: [IN com NULL](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html); [EXISTS](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html). Não são reescritas equivalentes sem decidir como tratar ausência.
