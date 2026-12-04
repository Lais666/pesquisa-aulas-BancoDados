# Fontes e registro de verificação

Pesquisa consultada na web em **04 de dezembro de 2026**. Material em português preparado para a Aula 4 de Banco de Dados — SENAI, Desenvolvimento de Sistemas. Alvo: **Firebird 5.0, SQL Dialect 3 e cliente isql Firebird**.

## Referências principais

1. **Firebird Project — Firebird 5.0 Language Reference**, versão 1.3, 10/06/2026. [Documento completo](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html). Base normativa da sintaxe, tipos, transações e privilégios. A edição web pode ser atualizada; o alvo da aula permanece 5.0.
2. **Firebird Project — Firebird 5 Quick Start Guide**, edição 0.3, 02/04/2024. [Guia](https://firebirdsql.org/file/documentation/html/en/firebirddocs/qsg5/firebird-5-quickstartguide.html). Instalação, caminhos, criação, conexão, credenciais, charset e aliases.
3. **Vadlamani, Vinkenoog, Dunbar e Rotteveel — Firebird’s isql Interactive SQL Utility**, versão 1.4, 04/05/2024. [Manual](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html). CONNECT, INPUT, SHOW, AUTODDL, BAIL, COMMIT, EXIT e QUIT.

## Seções oficiais para consulta direta

| Assunto | Referência |
|---|---|
| Identificadores, aspas e limite | [2.3 — Identifiers](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-structure-identifiers.html) |
| Banco e opções de criação | [5.1 — DATABASE, documento completo](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-ddl-database) |
| Domain e VALUE | [5.3 — DOMAIN](https://www.firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-domn.html) |
| Tabela, identity, constraints, ações e alterações | [5.4 — TABLE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html) |
| Índices normais, por expressão, parciais e manutenção | [5.5 — INDEX](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-index.html) |
| Sequence e generator | [5.14 — SEQUENCE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-sequence.html) |
| Diagnóstico SQLCODE/GDSCODE | [B.2 — catálogo oficial](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-appx02-sqlcodes.html) |
| NULL e constraints | [Firebird NULL Guide](https://www.firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html) — complemento histórico; prevalece a referência 5.0 |

## Complemento especializado

**Denis Simonov / IBSurgeon — Data access methods used in Firebird** (2025): [publicação do autor](https://www.ib-aid.com/download/docs/2025/data_access_paths/firebird-dataaccess-path-en.html), especialmente seção 2.2.2, índices parciais. Complementa as condições de uso pelo otimizador com demonstrações; não substitui a gramática oficial.

**IBSurgeon — Detailed New Features of Firebird 5** (2024): [publicação técnica](https://www.ib-aid.com/download/docs/2024/detailednewfeaturesoffirebird5.html), seção 9.4. Consulta complementar sobre UNIQUE parcial e índices computados parciais.

As explicações didáticas, exemplos, nomes da biblioteca, dados fictícios, quiz e exercícios foram elaborados para esta aula. As recomendações de modelagem e escolha de índices são decisões didáticas fundamentadas nas capacidades documentadas, não regras universais do SGBD.

## Mapa dos arquivos

| Arquivo | Conteúdo e base principal |
|---|---|
| 01-sql-e-ddl.md | SQL, subconjuntos, identificadores e DDL transacional; referência 5.0 + isql |
| 02-create-drop-database-connect.md | CREATE/DROP DATABASE, CONNECT, alias, charset/collation; referência + Quick Start + isql |
| 03-create-table-constraints.md | Tipos, regras e ações referenciais; TABLE |
| 04-identity-sequence-domain.md | Identity, sequence/generator e domain; TABLE + SEQUENCE + DOMAIN |
| 05-alter-drop-table.md | Migrações, dependências, DROP, RECREATE e limites de CREATE OR ALTER |
| 06-indices.md | Sintaxe e manutenção, seleção de índices; INDEX + Simonov |
| 07-isql-e-erros-comuns.md | Operação, erros e premissas do modelo; isql + catálogo de erros |
| 08-script-biblioteca.sql | Esquema completo, dados fictícios e consultas de verificação |
| 09-quiz-e-exercicios.md | 15 questões com explicação e três exercícios com SQL de gabarito |

## Validação prática realizada

Motor e utilitário usados: **Firebird 5.0.4.1812, Windows x64**, modo embedded, extraídos do [pacote oficial do projeto no GitHub](https://github.com/FirebirdSQL/firebird/releases/tag/v5.0.4). Nenhum serviço foi instalado. Bancos de teste são descartáveis e ficam fora da pasta de entrega.

| Verificação | Resultado observado |
|---|---|
| Script 08 integral em banco vazio, execução por -bail -input | Código de saída 0; sete tabelas criadas |
| Contagens: ALUNO / ALUNO_TELEFONE / EDITORA / LIVRO / AUTOR / LIVRO_AUTOR / EMPRESTIMO | 2 / 2 / 1 / 2 / 2 / 3 / 2 |
| Consulta de empréstimos abertos | Uma linha: Ana Silva, Fundamentos de Banco de Dados, 08/12/2026 |
| Blocos SQL positivos dos arquivos 01, 03, 04, 05 e 06, em sequência em outro banco novo | Código de saída 0 |
| Três gabaritos práticos do arquivo 09 em sequência após o script 08 | Código de saída 0 |
| Duplicidade de matrícula | Rejeitada por UQ_ALUNO_MATRICULA |
| Prazo anterior ao empréstimo | Rejeitado por CK_EMPRESTIMO_PRAZO |
| Telefone com aluno inexistente | Rejeitado por FK_ALUNO_TELEFONE_ALUNO |
| Nome obrigatório NULL | Rejeitado por validação NOT NULL |
| Segundo empréstimo aberto para o mesmo livro | Rejeitado por UX_EMPRESTIMO_LIVRO_ABERTO |
| Excluir aluno com histórico | Rejeitado por FK_EMPRESTIMO_ALUNO |
| DROP TABLE ALUNO com dependentes | Rejeitado para preservar integridade |
| Reserva ativa duplicada no exercício | Rejeitada por UX_RESERVA_ATIVA |
| ON DELETE SET NULL da editora | Dois livros ficaram sem editora na transação; ROLLBACK restaurou |
| ON UPDATE CASCADE do aluno | Dois telefones e um empréstimo acompanharam o novo ID; ROLLBACK restaurou |
| ON DELETE CASCADE de aluno descartável sem histórico | Telefone removido junto com aluno; teste revertido |
| Plano do laboratório de índices | Uso observado dos índices computado, parcial e descendente nas consultas correspondentes |

A primeira mensagem do isql iniciado sem banco, “Use CONNECT or CREATE DATABASE to specify a database”, é informativa e antecede a criação/conexão. Os testes negativos usam saída diferente de zero e conferência da mensagem/constraint; o isql não necessariamente imprime SQLCODE numérico para essas falhas. Os pares numéricos do arquivo 07 foram conferidos no catálogo oficial.

Os testes validam sintaxe e comportamento funcional no cenário didático, não desempenho em produção. Configuração de alias e conexão TCP com autenticação dependem do laboratório e foram conferidas documentalmente; os testes locais usaram embedded. DROP DATABASE não foi executado. Não foram realizados teste de carga ou simulação de concorrência. O script pressupõe banco vazio e conexão já aberta; o arquivo 02 fornece a preparação. Para repetir, use outro banco vazio.
