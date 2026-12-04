# História, MVCC e curiosidades sobre Firebird

SENAI — Desenvolvimento de Sistemas. Consulta: 04/12/2026. Dados de mercado são apresentados com o período efetivamente encontrado.

## 1. Linha do tempo

| Período/data | Marco e significado |
|---|---|
| Década de 1980 | A linhagem do InterBase está associada a Jim Starkey e à implementação de controle de concorrência por versões |
| 25/07/2000 | Inprise/Borland disponibilizou o código do InterBase 6 sob licença aberta; esse código originou o projeto independente Firebird |
| 2002 | Firebird 1.0, primeira versão principal do projeto |
| 11/01/2024 | Lançamento do Firebird 5.0 |
| 17/04/2026 | Data dos pacotes 5.0.4 encontrados na página oficial durante a pesquisa |

Fontes: [F19 — Histórico oficial](https://www.firebirdsql.org/en/historical-reference/); [F20 — História das versões — artigo técnico](https://www.firebirdsql.org/file/documentation/papers_presentations/html/paper-fbent-history.html); [F22 — EmberWings — desenvolvimento 2024/Q1](https://firebirdsql.org/file/emberwings/EmberWings-2024-01.pdf); [F12 — Download Firebird 5](https://www.firebirdsql.org/en/firebird-5-0).

Não confundir a abertura do código em 2000 com a primeira versão Firebird. Firebird e InterBase seguiram caminhos independentes; Firebird não é simplesmente a versão atual do produto comercial InterBase. [F20 — História das versões — artigo técnico](https://www.firebirdsql.org/file/documentation/papers_presentations/html/paper-fbent-history.html)

## 2. MVCC explicado com uma matrícula

MVCC significa Multi-Version Concurrency Control, ou controle de concorrência multiversão. Ao alterar uma linha, o mecanismo preserva informações de versões anteriores para oferecer a versão visível à transação leitora. O artigo técnico de Ann Harrison explica a abordagem e a diferença em relação à leitura dependente de bloqueios de escrita. [F21 — Ann Harrison — A not-so-very technical discussion of MVCC](https://firebirdsql.org/file/documentation/papers_presentations/Multi_version_concurrency_control.pdf)

Exemplo autoral usando SNAPSHOT:

1. O nome confirmado é Ana.
2. A inicia uma transação e lê Ana.
3. B altera para Ana Souza e confirma.
4. A continua vendo Ana dentro da mesma transação SNAPSHOT.
5. A encerra a transação; uma nova transação passa a enxergar Ana Souza.

O comportamento não deve ser generalizado a todo isolamento. Em READ COMMITTED, a visibilidade segue outras regras, incluindo opções de consistência de leitura. Escritas concorrentes na mesma linha continuam sujeitas a conflitos. É necessário encerrar transações: versões antigas precisam permanecer enquanto puderem ser necessárias, e transações longas podem prejudicar a coleta e o desempenho. [F14 — Controle de transações](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-transacs.html)

**Pergunta para discussão:** se a leitura não precisa bloquear a atualização do nome, por que ainda podem ocorrer conflitos ao duas pessoas atualizarem a mesma matrícula? Porque ler uma versão anterior e conciliar duas escritas são problemas diferentes.

## 3. Curiosidades técnicas verificáveis

- A linguagem procedural PSQL permite procedimentos, funções e triggers no banco. [F02 — Firebird 5.0 Language Reference](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html)
- O pacote inclui ferramentas de linha de comando; é possível aprender SQL sem depender de um cliente gráfico. [F13 — isql](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html)
- O banco de exemplo employee.fdb aparece na documentação, inclusive em exemplos com arrays. [F08 — Arrays](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-array.html)
- A série 5 trouxe melhorias de paralelismo e recursos de diagnóstico/profiling; avaliar ganho exige testes com a carga real. [F12 — Download Firebird 5](https://www.firebirdsql.org/en/firebird-5-0); [F34 — Firebird — retrospectiva de 2024](https://firebirdsql.org/pt/community-news/merry-christmas-and-happy-new-year-2025-and-review-of-what-happened-in-2024)
- A retrospectiva oficial de 2024 cita exemplos de migração de bases de 1,5 TB e 810 GB. São casos divulgados, não um limite do produto nem um benchmark independente. [F34 — Firebird — retrospectiva de 2024](https://firebirdsql.org/pt/community-news/merry-christmas-and-happy-new-year-2025-and-review-of-what-happened-in-2024)

## 4. Mercado: o que os números permitem concluir

O resultado consultado do **DB-Engines Ranking para novembro de 2026** apresentou Firebird em **33º lugar geral**, com **18,45 pontos**, em uma lista de **442 sistemas**. Embora a consulta tenha sido feita em 04/12/2026, esse é o mês exposto pela tabela recuperada; não atribuímos esses números a dezembro. [F23 — DB-Engines — ranking](https://db-engines.com/en/ranking)

A metodologia combina sinais como menções na web, interesse de busca, discussões técnicas, vagas e perfis profissionais. O índice mede popularidade relativa; não mede diretamente instalações, faturamento nem percentual de empresas usuárias. Portanto, 18,45 pontos não significa 18,45% de mercado. [F24 — DB-Engines — metodologia](https://db-engines.com/en/ranking_definition)

O perfil do Firebird no DB-Engines o classifica como relacional. O acesso direto ao perfil falhou, mas o resultado indexado e a tabela de ranking puderam ser consultados. Não há, nas fontes verificadas nesta pesquisa, base suficiente para afirmar um percentual de adoção no Brasil ou no SENAI. [F25 — DB-Engines — Firebird](https://db-engines.com/en/system/Firebird); [F23 — DB-Engines — ranking](https://db-engines.com/en/ranking)

Para orientar carreira, complemente o ranking com vagas da região, tecnologias usadas pelas empresas parceiras, requisitos do projeto e capacidade de operação. Um ranking global não determina qual SGBD é mais adequado para uma aplicação específica.

## 5. Cuidados com afirmações comuns

| Afirmação | Formulação tecnicamente mais precisa |
|---|---|
| MVCC elimina todos os bloqueios | Reduz interferência entre leituras e escritas; conflitos de escrita continuam possíveis |
| Firebird nasceu como produto da Borland em 2000 | O projeto deriva do código aberto do InterBase 6, disponibilizado pela Inprise/Borland naquele ano |
| Banco com arquivo único dispensa servidor e administração | Forma de armazenamento não elimina controle de acesso, recuperação e manutenção |
| NoSQL não tem ACID | Garantias dependem do produto e do escopo transacional |
| Popularidade é participação de mercado | O índice DB-Engines utiliza sinais indiretos de popularidade |

Fontes de conferência: [F14 — Controle de transações](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-transacs.html); [F19 — Histórico oficial](https://www.firebirdsql.org/en/historical-reference/); [F35 — MongoDB — apresentação e transações](https://www.mongodb.com/docs/); [F24 — DB-Engines — metodologia](https://db-engines.com/en/ranking_definition).
