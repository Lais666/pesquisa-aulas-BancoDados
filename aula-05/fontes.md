# Fontes da pesquisa — Aula 05

Consulta: 04/12/2026. Escopo normativo: Firebird 5.0 e dialeto 3. Cada arquivo traz links junto dos fatos ou blocos de exemplos; esta lista centraliza todas as fontes utilizadas. Exemplos SQL e dados são de autoria didática, não transcrições de acervos.

## Método e hierarquia
1. A Language Reference 5.0 fundamenta sintaxe e semântica.
2. Manuais oficiais isql, Null Guide e Quick Start complementam pontos específicos. Fontes históricas são identificadas como tais.
3. IBExpert, blogs, material IBSurgeon e Stack Overflow foram pesquisados e confrontados com fontes primárias; não substituem a especificação.
4. Livros foram pesquisados por catálogo bibliográfico. [NÃO CONFIRMADO] Acesso integral e verificação de trechos internos. Não são citados como prova de novidades do Firebird 5.

Não há alegação de ensaio no motor: [NÃO CONFIRMADO] execução local. Os gabaritos são deduções sobre uma base fictícia explícita.

## Fontes primárias

### Language Reference 5.0 — DML/SELECT

[Language Reference 5.0 — DML/SELECT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

Uso: Classificação DML; AS; DISTINCT; ORDER BY; FIRST/SKIP; ROWS; OFFSET/FETCH. Atenção à ressalva do padrão implícito de NULL em DESC.

### Language Reference 5.0 — INSERT

[Language Reference 5.0 — INSERT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-insert.html)

Uso: Gramática de VALUES; INSERT SELECT; DEFAULT; RETURNING e diferenças DSQL/PSQL.

### Language Reference 5.0 — UPDATE

[Language Reference 5.0 — UPDATE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-update.html)

Uso: WHERE/ROWS; SET; valores antigos e novos; RETURNING.

### Language Reference 5.0 — DELETE

[Language Reference 5.0 — DELETE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-delete.html)

Uso: Conjunto afetado; WHERE/ROWS; RETURNING.

### Language Reference 5.0 — UPDATE OR INSERT

[Language Reference 5.0 — UPDATE OR INSERT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-update-or-insert.html)

Uso: MATCHING; PK; correspondência com NULL; possibilidade de vários alvos.

### Language Reference 5.0 — MERGE

[Language Reference 5.0 — MERGE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-merge.html)

Uso: USING/ON/WHEN; ações; BY SOURCE; conflitos de correspondência; RETURNING.

### Language Reference 5.0 — Common Language Elements

[Language Reference 5.0 — Common Language Elements](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-commons.html)

Uso: Literais; apóstrofos; concatenação; operadores e precedência.

### Language Reference 5.0 — Predicates

[Language Reference 5.0 — Predicates](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-commons-predicates.html)

Uso: BETWEEN; IN; LIKE/ESCAPE/collation; CONTAINING; STARTING WITH; SIMILAR TO; IS NULL; IS DISTINCT FROM.

### Language Reference 5.0 — SQL Language Structure

[Language Reference 5.0 — SQL Language Structure](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-structure.html)

Uso: Dialetos, identificadores e DSQL/PSQL.

### Language Reference 5.0 — TABLE

[Language Reference 5.0 — TABLE](https://www.firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html)

Uso: Sintaxe do esquema; PK, FK e nulabilidade.

### Language Reference 5.0 — BOOLEAN

[Language Reference 5.0 — BOOLEAN](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-booleantypes.html)

Uso: TRUE, FALSE, UNKNOWN e testes IS.

### Language Reference 5.0 — Conditional Functions

[Language Reference 5.0 — Conditional Functions](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-conditional.html)

Uso: COALESCE, NULLIF.

### Language Reference 5.0 — Mathematical Functions

[Language Reference 5.0 — Mathematical Functions](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-math.html)

Uso: MOD como função de resto.

### Language Reference 5.0 — Transaction Control

[Language Reference 5.0 — Transaction Control](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-transacs.html)

Uso: COMMIT, ROLLBACK, SAVEPOINT, isolamento.

### Firebird’s isql Interactive SQL Utility

[Firebird’s isql Interactive SQL Utility](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html)

Uso: SHOW, INPUT, SET COUNT, SET BAIL, charset, AUTODDL, EXIT e QUIT.

### Firebird Null Guide, Paul Vinkenoog, versão 1.3

[Firebird Null Guide, Paul Vinkenoog, versão 1.3](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html)

Uso: Lógica de três valores; IN e NULL; buscas; concatenação; ordenação. Identifica diferenças históricas.

### Firebird 2 Quick Start — Working with databases

[Firebird 2 Quick Start — Working with databases](https://www.firebirdsql.org/manual/qsg2-databases.html)

Uso: Fonte oficial histórica sobre divisão de inteiros. Não é execução de teste no Firebird 5.

### Firebird 2 Migration & Installation — Known Compatibility Issues

[Firebird 2 Migration & Installation — Known Compatibility Issues](https://www.firebirdsql.org/file/documentation/release_notes/html/install210.html)

Uso: Fonte oficial histórica: NULL no início em ASC e no fim em DESC.

## Fontes especializadas e discussão pública

### IBExpert — Comparison operators
[Tabela de operadores](https://www.ibexpert.net/ibe/index.php?n=Doc.ComparisonOperators)

Tabela encontrada por busca; abertura direta oscilou. O conteúdo indexado apresenta descrições inadequadas para IS NULL/IS NOT NULL. A correção foi fundamentada na referência oficial, não nessa tabela.

### IBSurgeon — Detailed New Features of Firebird 5
[Artigo técnico, especialmente §9.3](https://ib-aid.com/download/docs/2024/detailednewfeaturesoffirebird5.html)

Material de participantes da comunidade Firebird com exemplos da mudança de RETURNING. Foi confrontado com INSERT/UPDATE/DELETE 5.0. Não se reproduzem promessas comerciais de desempenho.

### Blog Firebird SQL — Eligiendo entre LIKE y CONTAINING en los SELECT
[wrov, 05/01/2014](https://firebird21.wordpress.com/2014/01/05/eligiendo-entre-like-y-containing-en-los-select/)

Exemplos de busca textual. A simplificação sobre caixa é contextualizada pela regra de collation na referência oficial. É fonte secundária histórica, não especificação 5.0.

### Stack Overflow — Firebird update tableA set a=10/3 with 6 decimals
[Pergunta e discussão, setembro de 2017](https://stackoverflow.com/questions/46354299/firebird-update-tablea-set-a-10-3-with-6-decimals)

Caso real de confusão entre divisão, dialeto, armazenamento e apresentação. A discussão menciona Firebird 3 e dialetos 1/3; não comprova execução no Firebird 5. Fundamento técnico adotado: manual oficial e exemplos explicitamente deduzidos.

## Livros e limites de consulta

### Helen Borrie — The Firebird Book, Second Edition
[Catálogo oficial de livros do projeto](https://firebirdsql.org/en/books/); [Página da editora IBPhoenix](https://ibphoenix.fr/products/publications/fbook/)

O catálogo oficial identifica a edição impressa de 2013 em três volumes. Para esta aula, o volume 2, **Developing with Firebird Data**, ISBN-13 **9781482767308**, é a indicação bibliográfica pertinente. A página IBPhoenix foi encontrada indexada, mas sua abertura direta falhou nesta consulta.

O catálogo oficial descreve cobertura histórica até 2.5; a página mais recente da editora menciona aprimoramentos de 3.0. Portanto a abrangência depende da atualização/edição. [NÃO CONFIRMADO] Conteúdo integral da cópia atual, páginas de DML e equivalência com a versão impressa. Nenhuma regra de Firebird 5 foi atribuída a um trecho não lido.

### Helen Borrie — The Firebird Book: A Reference for Database Developers
[Registro oficial da edição Apress de 2004](https://firebirdsql.org/en/books/)

ISBN-13 **9781590592793**. O catálogo descreve foco em Firebird 1.5. É bibliografia histórica; [NÃO CONFIRMADO] leitura integral de capítulos nesta pesquisa. Não sustenta novidades de RETURNING 5.0.

## Links gerais e alternativas de formato consultados
- [Language Reference 5.0, HTML integral](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html)
- [Language Reference 5.0, índice em capítulos](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/firebird-50-language-reference.html)
- [Language Reference 5.0, PDF](https://www.firebirdsql.org/file/documentation/pdf/en/refdocs/fblangref50/firebird-50-language-reference.pdf)
- [Null Guide, PDF](https://firebirdsql.org/file/documentation/pdf/en/firebirddocs/nullguide/firebird-null-guide.pdf)
- [Practical Migration Guide to Firebird 5.0](https://ib-aid.com/download/docs/fb5migrationguide.html)
- [IBExpert, Predicates](https://www.ibexpert.net/ibe/index.php?n=Doc.Predicates) — resultado secundário encontrado; as regras foram verificadas na referência 5.0.
- [Catálogo de livros, URL portuguesa que redirecionou](https://firebirdsql.org/pt/books/)

## URLs tentadas sem conteúdo utilizável
Não foram usadas como prova; estão registradas para tornar o percurso auditável:
- https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-commons-expressions.html
- https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-select.html

As seções correspondentes foram lidas nos capítulos Common Language Elements e DML. A indisponibilidade de uma URL não foi interpretada como inexistência do recurso SQL.
