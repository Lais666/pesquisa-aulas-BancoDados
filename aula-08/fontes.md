# Aula 08 — Fontes, rastreabilidade e limites

Pesquisa realizada em **07/12/2026**. Alvo: **Firebird 5.0**, SQL Dialect **3**. A referência integral consultada identifica-se como **Firebird 5.0 Language Reference, versão 1.3, 10 June 2026**. A versão do manual não é o número de manutenção do servidor.

## Arquivos

1. [Subconsultas](01-subconsultas.md)
2. [Views](02-views.md)
3. [Transações e TCL](03-transacoes-tcl.md)
4. [Erros e pegadinhas](04-erros-e-pegadinhas.md)
5. [20 exercícios com gabarito](05-exercicios-com-gabarito.md)

Os códigos F1–F15 e A1–A3 nos capítulos remetem às entradas abaixo. Os exemplos SQL, a carga e os exercícios são autorais. Resultados esperados são deduções sobre a carga didática, não logs de execução nem dados do usuário.

## Como foi verificado

A pesquisa priorizou gramáticas e restrições da referência oficial da versão 5. A semântica de READ CONSISTENCY foi confrontada com a referência de configuração e um documento técnico do próprio repositório do motor. Os artigos de IBSurgeon foram usados como relatos técnicos de seus autores, com identificação da data e do alcance.

Foram conferidos, em particular:

| Ponto | Evidência principal |
|---|---|
| Escalar, correlação e cardinalidade | F1, F10 |
| IN, EXISTS, ANY/SOME, ALL | F2 |
| NULL e conjuntos vazios | F2, F9 |
| FROM derivado, LATERAL, WITH e recursão | F3 |
| Views, atualização automática, CHECK OPTION | F4, F10 |
| TCL, savepoints, RETAIN, isolamento e timeout | F5 |
| ReadConsistency = 1 e compatibilidade | F6, F7, A1 |
| AUTODDL, AUTO COMMIT e API do cliente | F5, F8 |
| Erros de concorrência e rastreamento | F5, F10, A2, A3 |
| AVG/COUNT/MAX e NULL | F11 |
| RETURNING no Firebird 5 versus PSQL | F12 |
| Consumo de sequências não revertido | F13 |
| Índice único parcial para regra de abertos | F14 |

**[NÃO CONFIRMADO — execução]** Não foi executado SQL em um motor Firebird 5 nesta pesquisa. Foi encontrada uma instalação local identificada pela pasta Firebird_4_0; ela não foi usada para afirmar compatibilidade executada com a versão 5. A revisão é documental e lógica.

**[NÃO CONFIRMADO — ambiente]** Não foram obtidos DDL, dados, privilégios, triggers, configuração efetiva nem driver do banco real. A carga do arquivo 05 é uma proposta para laboratório novo e segue exatamente os nomes pedidos.

**[NÃO CONFIRMADO — desempenho]** Não houve benchmark. Nenhuma construção é apresentada como universalmente mais rápida.

### Marcadores

- **[HIPÓTESE]**: condição didática explícita a conferir no DDL ou nos dados.
- **[NÃO CONFIRMADO — execução/ambiente/desempenho]**: limite de verificação identificado, sem inventar resultado.
- **ERRO INTENCIONAL**: comando destinado a demonstrar uma falha; executar isoladamente, não como carga contínua.

Não há extensão SQL incerta apresentada como válida. Onde uma forma de outro produto não foi confirmada, o material fornece a alternativa documentada do Firebird.

## Referência oficial Firebird 5

### F0 — Manual integral e edição

[Firebird 5.0 Language Reference — HTML integral](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html)

Autores listados na edição integral consultada: Dmitry Filippov, Alexander Karpeykin, Alexey Kovyazin, Dmitry Kuzmenko, Denis Simonov, Paul Vinkenoog, Dmitry Yemanov e Mark Rotteveel. A consulta foi ao texto e às gramáticas, não apenas aos resultados de busca.

[Firebird 5.0 Language Reference — PDF oficial](https://www.firebirdsql.org/file/documentation/pdf/en/refdocs/fblangref50/firebird-50-language-reference.pdf)

PDF localizado como formato alternativo; as seções em HTML foram a base da conferência. Não se alega renderização ou leitura integral das páginas do PDF. Prefira o título da seção à paginação, que muda entre edições.

As páginas oficiais em formato chunk também foram consultadas quando disponíveis. A numeração pode divergir da edição integral — por exemplo, a página chunk de SEQUENCE se identifica como 5.14, enquanto a integral consultada usa 5.15. Essa diferença editorial não foi tratada como diferença de versão do SQL.

### F1 — Subqueries

[§4.1.5 — Subqueries](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-commons-subqueries)

[Capítulo 4 — Common Language Elements, formato chunk](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-commons.html)

Uso: subconsultas correlacionadas, escalar com no máximo uma linha/coluna e contextos de uso. O erro por várias linhas é corroborado em F10.

### F2 — Predicados, quantificadores e NULL

[§4.2 — Predicates](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-commons-predicates)

[IN](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-commons-in)

[EXISTS](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-commons-exists)

[ALL](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-commons-quant-all)

[ANY e SOME](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-commons-quant-anysome)

[NULL in Expressions](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-commons-null-in-expr)

[IS NOT DISTINCT FROM](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-commons-isnotdistinct)

Uso: formas sintáticas, equivalência ANY/SOME, TRUE de ALL sobre vazio, FALSE de ANY sobre vazio, existência e igualdade com NULL.

### F3 — SELECT, FROM, LATERAL e CTE

[Capítulo 6 — DML / SELECT, formato chunk](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

[§6.1.3.3 — Selecting FROM a derived table](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-dml-select-from-dt)

[§6.1.17 — Common Table Expressions](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-dml-select-cte)

[Recursive CTEs](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-dml-select-cte-recursive)

Uso: aliases, nomes de colunas da derivada, LATERAL, escopo da CTE, ausência de WITH aninhado em sua definição, âncora, UNION ALL, autorreferência, restrições do membro recursivo e profundidade máxima 1024.

A URL direta fblangref50-dml-select.html não foi acessível pela ferramenta de pesquisa. Para não depender de endereço indisponível, os capítulos citam a página DML e as âncoras verificadas da edição integral:

[Tentativa de página SELECT isolada — acesso não confirmado](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-select.html)

### F4 — VIEW

[§5.6 — VIEW, formato chunk](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-view.html)

[CREATE VIEW](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-ddl-view-create)

[Updatable Views](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-ddl-view-create-updatable)

[WITH CHECK OPTION](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-ddl-view-create-chkopt)

[CREATE OR ALTER VIEW](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-ddl-view-crtoralter)

Uso: nomes, lista de colunas, atualização automática, responsabilidade dos triggers, preservação de privilégios, filtro e verificação antes dos defaults/triggers da base.

A ressalva sobre campos omitidos é especificamente sobre campos da view omitidos do INSERT com CHECK OPTION. Não foi ampliada para toda coluna oculta da tabela base.

### F5 — Transaction Control

[Capítulo 13 — Transaction Control, formato chunk](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-transacs.html)

[SET TRANSACTION](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-transacs-settransac)

[Isolation Level](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-transacs-settransac-iso)

[Variants of READ COMMITTED](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-transacs-settransac-readcommit-opts)

[AUTO COMMIT](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-transacs-settransac-autocommit)

[COMMIT e RETAIN](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-transacs-commit)

[ROLLBACK](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-transacs-rollback)

[ROLLBACK TO SAVEPOINT](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-transacs-rollback-tosavepoint)

[SAVEPOINT](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-transacs-savepoint)

[RELEASE SAVEPOINT e ONLY](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-transacs-releasesp)

[Savepoints and PSQL](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-transacs-psqlandsp)

Uso: gramática DSQL versus ESQL, padrões do comando, WAIT/NO WAIT, incompatibilidade de timeout com NO WAIT, SNAPSHOT, TABLE STABILITY, READ COMMITTED, reinício de instruções, transações retidas e savepoints internos.

Nota de rigor: a referência também documenta RESTART REQUESTS, mas afirma que sua semântica exata não está clara e recomenda não usar. **[NÃO CONFIRMADO — semântica]** Não incluímos essa opção nos exemplos. A gramática didática de 03 é um subconjunto declarado, não transcrição integral de todas as opções.

### F6 — Configuração de ReadConsistency e detector de deadlocks

[Firebird Configuration Reference](https://firebirdsql.org/file/documentation/html/en/refdocs/fbconf/firebird-configuration-reference.html)

Localize “ReadConsistency” e “DeadlockTimeout”. O primeiro é booleano, global ou por banco, adicionado no Firebird 4 e padrão 1. Com zero, as opções históricas de READ COMMITTED voltam a ser respeitadas; READ CONSISTENCY explícito continua disponível.

A configuração real não foi lida. A referência de configuração não autoriza pressupor que LOCK TIMEOUT e o intervalo do detector sejam a mesma coisa.

### F7 — Documento técnico do motor, linha Firebird 5

[FirebirdSQL/firebird — doc/README.read_consistency.md, v5.0-release](https://github.com/FirebirdSQL/firebird/blob/v5.0-release/doc/README.read_consistency.md)

Uso: ordem de commits, snapshots, consistência por instrução e desenho de tratamento de conflitos. É fonte primária do projeto, não relato de terceiros. A URL aponta para uma branch de manutenção; seu conteúdo pode receber correções posteriores.

### F8 — Manual do isql

[Firebird’s isql Interactive SQL Utility](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html)

[Transaction Handling](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html#isql-transactions)

[SET AUTODDL](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html#isql-set-autoddl)

[SET KEEP_TRAN_PARAMS](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html#isql-set-keep-tran-params)

[SET TRANSACTION no contexto do isql](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html#isql-set-transaction)

[EXIT](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html#isql-command-exit) e [QUIT](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html#isql-command-quit)

Uso: autocommit apenas de DDL por AUTODDL, opção -n(oautocommit), parâmetros de transações implícitas, comandos SHOW/SET, plano/estatísticas e encerramento da sessão. A ajuda reproduzida no manual identifica Firebird 5.0.

Não foi encontrado suporte nesse manual para um comando isql SET AUTOCOMMIT ON/OFF. A opção AUTO COMMIT do motor está em F5 e não deve ser confundida com AUTODDL.

### F9 — Firebird Null Guide

[Firebird Null Guide: NULL behaviour and pitfalls in Firebird SQL](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html)

Uso: capítulo 5, tabelas de IN/NOT IN, conjuntos vazios e quantificadores. É guia oficial, mas também contém notas históricas de versões antigas. Os bugs anteriores ao Firebird 2 não foram apresentados como comportamento do Firebird 5.

### F10 — Catálogo de erros

[Appendix B — SQLCODE and GDSCODE Error Codes and Descriptions](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-appx02-sqlcodes)

Entradas conferidas:

| Nome simbólico | GDSCODE | SQLCODE | Uso |
|---|---:|---:|---|
| sing_select_err | 335544652 | -811 | multiple rows in singleton select |
| subquery_err | 335544605 | -810 | Proibição de subconsulta em view WITH CHECK OPTION |
| deadlock | 335544336 | -913 | Uma parte possível da cadeia de status de concorrência |

Não foi inventado um log completo de erro do servidor do usuário. SQLCODE está no catálogo por compatibilidade; aplicações devem registrar também SQLSTATE e a cadeia de status suportada pelo driver.

### F11 — Agregados

[General-purpose Aggregate Functions, formato chunk](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-aggfuncs-general.html)

[AVG](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-aggfuncs-avg)

[COUNT](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-aggfuncs-count)

[MAX](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-aggfuncs-max)

Uso: ignorar NULL, agregado em entrada vazia, COUNT(*) versus COUNT(coluna), médias da carga e máximos escalares.

### F12 — RETURNING no Firebird 5

[INSERT — RETURNING](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-dml-insert-returning)

[UPDATE — RETURNING](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-dml-update-returningclause)

Uso: distinguir DSQL com retorno de várias linhas dos contextos PSQL com INTO. Não foi repetida a regra histórica “todo RETURNING é singleton” como se ainda fosse universal.

### F13 — Sequências e transações

[SEQUENCE / GENERATOR, formato chunk](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-sequence.html)

[Firebird Generator Guide — seção “Generators and transactions”](https://firebirdsql.org/file/documentation/html/en/firebirddocs/generatorguide/firebird-generator-guide.html)

Uso: geradores fora do rollback transacional e lacunas em IDs. O guia é histórico: seus limites de identificadores e descrições de versões antigas não foram transplantados para o Firebird 5. A sintaxe atual deve ser conferida na Language Reference 5.

### F14 — Índices parciais e unicidade

[§5.5 — INDEX, formato chunk](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-index.html)

[Partial Indexes](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-ddl-idx-partial)

Uso: CREATE UNIQUE INDEX ... WHERE DATA_DEV IS NULL, apenas como proposta opcional para proteger a regra de um empréstimo aberto por livro. Nenhum índice foi aplicado ao banco real.

### F15 — DDL da preparação didática

[CREATE TABLE](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-ddl-tbl-create)

Uso: tipos, PK/FK e nulabilidade do laboratório do arquivo 05. O DDL é uma decisão didática nossa; não representa descoberta de constraints do banco do usuário. INSERT e literais DATE também foram confrontados com os capítulos DML e tipos da edição integral F0.

## Artigos técnicos complementares

### A1 — Migração para Firebird 5

[Denis Simonov — Practical Migration Guide to Firebird 5.0](https://www.ib-aid.com/download/docs/fb5migrationguide.html)

Versão identificada: 1.0, **23/02/2024**, apoio IBSurgeon. Usadas principalmente §6.3, “Consistent reading in READ COMMITTED transactions”, e §6.5 sobre RETURNING. Confirma o impacto da mudança introduzida no Firebird 4 e herdada pelo 5: consistência por instrução, reinícios e efeitos fora de controle transacional.

É relato técnico autoral e guia de migração; não substitui a gramática da Language Reference. O próprio texto informa licença Public Documentation License.

### A2 — Transações e conflitos

[Alexey Kovyazin, com apoio de Vlad Khorsun e Dmitry Kuzmenko — Transactions in Firebird: ACID, Isolation levels, Deadlocks, and Resolution of update conflicts](https://www.ib-aid.com/en/transactions-in-firebird-acid-isolation-levels-deadlocks-and-update-conflicts-resolution/)

Data indicada: **08/04/2019**. Usado para distinguir conflito simples, espera e ciclo de dependência; os autores apresentam seus próprios experimentos.

**Limite:** anterior ao Firebird 4/5. Não usamos suas descrições históricas de READ COMMITTED como prova do padrão atual. F5–F7 prevalecem. Também não adotamos a simplificação de que o motor sempre desfaz toda a transação vítima ao detectar um deadlock: a aplicação precisa tratar a unidade.

### A3 — Rastrear os escritores envolvidos

[Alexey Kovyazin — How to track deadlocks in Firebird](https://www.ib-aid.com/en/how-to-track-deadlocks-in-firebird/)

Data indicada: **08/05/2019**. Usado para a importância da cadeia completa de erro e a localização das transações e instruções concorrentes por trace. O artigo mostra ferramentas comerciais; elas não são pré-requisito dos exercícios nem foram usadas nesta pesquisa.

## Decisões de escopo e itens não presumidos

O contrato enviado usa ID, MATRICULA, ANO, PRECO, DATA_EMP e DATA_DEV. Há variantes desses nomes nas aulas anteriores do repositório; elas não foram mescladas silenciosamente.

Não existe prazo de devolução no contrato: não calculamos “atrasado” apenas pela data do empréstimo. Não existe pai/filho: recursão foi ensinada por geração de anos. Não existe número de exemplares: a proposta de exclusividade por livro tem alcance explicitamente limitado.

A revisão final verificou arquivos, links internos, contagem de 20 enunciados e 20 gabaritos, cobertura dos temas pedidos e resultados aritméticos da carga. Isso não foi apresentado como teste de execução SQL.
