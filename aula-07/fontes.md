# Aula 07 — Fontes, rastreabilidade e limites

Pesquisa realizada em **04/12/2026** para Firebird **5.0**, com exemplos pensados para SQL Dialect **3**.

## Como usar o material

1. [Junção no WHERE e CROSS](01-juncao-no-where-e-cross.md)
2. [INNER JOIN](02-inner-join.md)
3. [OUTER JOINs](03-outer-joins.md)
4. [USING, NATURAL, aliases e self join](04-using-natural-alias-self.md)
5. [Múltiplas tabelas e agregação](05-multiplas-tabelas-e-agregacao.md)
6. [Erros, pegadinhas e crítica dos diagramas](06-erros-e-pegadinhas.md)
7. [20 exercícios com gabarito](07-exercicios-com-gabarito.md)

As citações próximas aos parágrafos apontam a regra documentada. Exemplos, tabelas e microcenários são autorais; seus resultados são deduções das regras, não registros obtidos do banco do usuário. No gabarito, cada item indica os códigos abaixo. **[NÃO CONFIRMADO]** indica precisamente uma lacuna de verificação, não uma tentativa de completar a informação com suposição oculta.

A referência de versão é a base normativa; IBExpert e artigos de seus próprios autores oferecem comparação e explicação. Stack Overflow registra discussões de participantes, não documentação normativa. As páginas dos livros confirmam bibliografia e prévias disponíveis: não foi alegada leitura integral de obras inacessíveis.

## Referência oficial Firebird 5

### F0 — Índice geral

[Firebird 5.0 Language Reference — índice](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/firebird-50-language-reference.html)

Autores listados: Dmitry Filippov, Alexander Karpeykin, Alexey Kovyazin, Dmitry Kuzmenko, Denis Simonov, Paul Vinkenoog e Dmitry Yemanov. Utilizado para localizar capítulos e a seção 6.1.4.

[PDF oficial completo](https://www.firebirdsql.org/file/documentation/pdf/en/refdocs/fblangref50/firebird-50-language-reference.pdf)

Consulta ao PDF também confirmou o catálogo de erro e os trechos indexados de JOIN, restrições e COUNT. Prefira a numeração de seção à página, que pode mudar conforme a revisão.

### F1 — SELECT, FROM e JOINs

[Capítulo 6 — Data Manipulation (DML) Statements](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

Mapa para localizar com busca do navegador:

| Seção | Título | Uso nesta aula |
|---|---|---|
| 6.1.3.1 | Selecting FROM a table or view | aliases e substituição do nome da fonte |
| 6.1.3.3 | Selecting FROM a derived table | agregação anterior à junção |
| 6.1.4 | Joins | sintaxe geral e fontes parentetizadas |
| 6.1.4.1 | Inner vs. Outer Joins | pares, multiplicidade, preservação, NULL |
| 6.1.4.2.1 | Explicit-condition joins | ON com predicado |
| 6.1.4.2.2 | Named columns joins | USING, colunas mescladas e ressalva de índices |
| 6.1.4.3 | Natural joins | nomes comuns e ausência de nomes comuns |
| 6.1.4.4 | Cross joins | produto e vírgula |
| 6.1.4.4.1 | Implicit Joins | sintaxe antiga |
| 6.1.4.4.2 | Mixing Explicit and Implicit Joins | escopo de ON e erro documentado |
| 6.1.4.5 | A Note on Equality | NULL e IS NOT DISTINCT FROM |
| 6.1.4.6 | Ambiguous field names in joins | qualificação e exceção USING/NATURAL |
| 6.1.5 | The WHERE clause | filtragem e UNKNOWN |
| 6.1.6 / 6.1.6.1 | GROUP BY / HAVING | agrupamento e filtro de grupos |
| 6.1.8 | The PLAN Clause | inspeção de plano e NATURAL no plano |

**Nota crítica:** o exemplo de clientes/vendas em §6.1.4.2.1 contém comentário de preservação incompatível com o filtro de ano no WHERE. Esse ponto é discutido em 06; não foi reproduzido como gabarito.

### F2 — Índices e restrições

[5.5 — INDEX](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-index.html)

Base para índices de restrições e seletividade. Em especial §5.5.1 e §5.5.4.

[Referência integral em HTML — CREATE TABLE, “Names for Constraints and Their Indexes”](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html)

Confirma a geração automática para PK, UNIQUE e FK. O nome ID_ de uma coluna não é uma restrição.

### F3 — COUNT e demais agregações

[9.2 — General-purpose Aggregate Functions](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-aggfuncs-general.html)

Seção 9.2.2: COUNT(expressão), COUNT(*), DISTINCT e zero. Também fundamenta a distinção entre somar preços e contar identificadores.

### F4 — Mensagem de ambiguidade

[B.2 — SQLCODE and GDSCODE Error Codes and Descriptions](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-appx02-sqlcodes.html)

O carregamento desta página foi intermitente; o catálogo e o PDF oficial foram confrontados. Registro confirmado: SQLCODE -204, GDSCODE 336003085, dsql_ambiguous_field_name. O texto parametrizado está transcrito em 06. Não foi simulado um log completo de cliente.

[PDF oficial, ponto de consulta do catálogo](https://www.firebirdsql.org/file/documentation/pdf/en/refdocs/fblangref50/firebird-50-language-reference.pdf#page=657)

## IBExpert

### I1 — JOIN

[IBExpert — Doc/JOIN](https://www.ibexpert.net/ibe/index.php?n=Doc.JOIN)

Página com seções de sintaxe antiga, INNER, OUTER, CROSS, múltiplas tabelas, self join, named columns e natural join. Usada como fonte técnica do próprio fornecedor. Contém inconsistências e exemplos tipográficos antigos: ver crítica em 06. As âncoras de subtópicos levaram à mesma página principal; não foram tratadas como publicações independentes.

## Artigos de autores e blogs

### B1 — Crítica aos círculos

Lukas Eder. [Say NO to Venn Diagrams When Explaining JOINs](https://blog.jooq.org/say-no-to-venn-diagrams-when-explaining-joins/). jOOQ, 2016.

Fundamenta a crítica e a proposta de ilustrar pares, multiplicidade e ausência. O SQL de reconstrução de operações do artigo não foi transplantado como garantia de equivalência para todos os casos de duplicatas.

### B2 — Visão sistemática dos JOINs

Lukas Eder. [A Probably Incomplete, Comprehensive Guide to the Many Different Ways to JOIN Tables in SQL](https://blog.jooq.org/a-probably-incomplete-comprehensive-guide-to-the-many-different-ways-to-join-tables-in-sql/). jOOQ, 2017, atualizado em 2019.

Produto cartesiano, predicados, tabela associativa e ordem lógica versus otimização física. O artigo usa vários SGBDs; não importar seus recursos específicos, como generate_series, para Firebird.

### D1 — Exemplo popular de representação visual

Alvin Alexander. [SQL joins as Venn diagrams](https://alvinalexander.com/photos/sql-select-joins-as-venn-diagrams-unions/). Atualização indicada: 21/03/2019.

Reproduz uma representação e aponta tanto atribuição do desenho quanto crítica de Eder. Foi usado como objeto de análise pedagógica, não como especificação.

### D2 — Exposição didática clássica

Jeff Atwood. [A Visual Explanation of SQL Joins](https://blog.codinghorror.com/a-visual-explanation-of-sql-joins/). Coding Horror, 11/10/2007.

Apresenta tabelas de entrada/saída e Venn; também ressalva o CROSS JOIN. Confrontado com B1 e o contraexemplo autoral em 06.

## Stack Overflow — discussões originais

### S1 — ON versus WHERE

[SQL JOIN: what is the difference between WHERE clause and ON clause?](https://stackoverflow.com/questions/354070/sql-join-what-is-the-difference-between-where-clause-and-on-clause/354095)

Usado para confrontar equivalência em INNER e diferença em OUTER. A explicação lógica não significa que o servidor materialize fisicamente cada etapa nessa ordem.

### S2 — Filtro que elimina a preservação

[Why does adding certain conditions to a left join turn it into an inner join?](https://stackoverflow.com/questions/3256304/why-does-adding-certain-conditions-to-a-left-join-turn-it-into-an-inner-join)

Apoia a discussão da rejeição de NULL. Evitar transformar a afirmação em “todo filtro do lado direito converte LEFT em INNER”.

### S3 — Interpretação dos diagramas

[Is It Appropriate to use Venn Diagrams to Depict SQL Joins where the Tables are Sets?](https://stackoverflow.com/questions/61685512/is-it-appropriate-to-use-venn-diagrams-to-depict-sql-joins-where-the-tables-are)

Discussão sobre o que representam os círculos e sua interseção. A resposta inclui JOIN sem ON; não usar essa sintaxe como exemplo Firebird. Ver 06.

## Livros — bibliografia e prévias verificadas

### L1 — Beaulieu

Alan Beaulieu. *Learning SQL*, 3ª edição. O'Reilly, 2020.

- [Página oficial do livro e sumário](https://www.oreilly.com/library/view/learning-sql-3rd/9781492057604/)
- [Capítulo 5 — Querying Multiple Tables, prévia](https://www.oreilly.com/library/view/learning-sql-3rd/9781492057604/ch05.html)
- [Capítulo 10 — Joins Revisited, prévia](https://www.oreilly.com/library/view/learning-sql-3rd/9781492057604/ch10.html)

Capítulo 5: produto, INNER, múltiplas tabelas e self join. Capítulo 10: revisão de joins e preservação. **[NÃO CONFIRMADO]** O conteúdo integral dos capítulos não foi acessado; apenas sumário e prévias. Seus exemplos usam outro banco/dialeto e não são as consultas BIBLIOTECA desta aula.

### L2 — Borrie

Helen Borrie. *The Firebird Book*, 2ª edição.

- [IBPhoenix — página oficial da publicação](https://www.ibphoenix.com/products/publications/fbook/)
- [Firebird — catálogo de livros](https://www.firebirdsql.org/en/books/)
- [Apress/Springer — edição original de 2004](https://link.springer.com/book/10.1007/978-1-4302-0743-6)

A página da IBPhoenix apresenta cobertura até aprimoramentos de Firebird 3.0; a primeira edição é anterior. Portanto, o livro é bibliografia de contexto, não prova isolada de comportamento novo do Firebird 5. **[NÃO CONFIRMADO]** Não se atribuem a páginas internas não lidas afirmações técnicas sobre JOINs.

## URLs alternativas tentadas sem leitura utilizável

Estas tentativas não sustentam afirmações técnicas. Falha de carregamento pela ferramenta não prova que o endereço está indisponível para todos.

- [SELECT — caminho alternativo tentado](https://www.firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-select.html)
- [JOINs — caminho alternativo tentado](https://firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-dml-select-joins.html)
- [DML — caminho alternativo tentado](https://firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-dml.html)
- [IBExpert — caminho NamedColumnsJoin tentado](https://www.ibexpert.net/ibe/index.php?n=Doc.NamedColumnsJoin)
- [IBExpert — caminho NaturalJoin tentado](https://www.ibexpert.net/ibe/index.php?n=Doc.NaturalJoin)
- [IBExpert — caminho CrossJoin tentado](https://www.ibexpert.net/ibe/index.php?n=Doc.CrossJoin)
- [IBExpert — caminho SelfJoinsReflexiveJoins tentado](https://www.ibexpert.net/ibe/index.php?n=Doc.SelfJoinsReflexiveJoins)
- [isql — caminho alternativo tentado](https://www.firebirdsql.org/docs/chunk/en/firebirddocs/isql/firebird-isql.html)

## Limitações e verificação

- Não foi disponibilizado arquivo de banco BIBLIOTECA nem DDL. PKs, FKs, nulabilidade, tipos e interpretação de empréstimo aberto são hipóteses declaradas em 01.
- Não houve execução em servidor Firebird 5. A mensagem real de ambiguidade foi verificada no catálogo oficial, não capturada de um cliente local.
- Não foram inventados números de desempenho, resultados reais, planos, páginas internas de livros ou garantias de índices.
- Houve revisão estática dos oito arquivos, da contagem dos 20 exercícios e dos links locais. Microresultados foram deduzidos manualmente.

