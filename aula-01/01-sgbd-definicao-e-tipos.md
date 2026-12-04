# Banco de dados, SGBD e modelos de dados

Pesquisa para SENAI — Desenvolvimento de Sistemas. Consulta: 04/12/2026. Exemplos autorais para uma aplicação escolar; produtos citados são sistemas reais. Referências completas em [fontes.md](fontes.md).

## 1. Banco de dados e SGBD

Um **banco de dados** é uma coleção organizada de dados relacionados, mantida para consulta e atualização. **SGBD** (Sistema Gerenciador de Banco de Dados; DBMS) é o software que define estruturas, armazena, consulta e controla o acesso aos dados. Uma aplicação utiliza o SGBD para trabalhar com um banco. [F01 — Database — Wikipedia](https://en.wikipedia.org/wiki/Database)

Exemplo: as matrículas, turmas e notas constituem os dados; Firebird é o SGBD; o sistema acadêmico é a aplicação; SQL é a linguagem usada para enviar comandos. Um arquivo escola.fdb é um possível armazenamento físico do banco Firebird, não o programa gerenciador.

Uma planilha pode organizar dados, mas isso não significa que ofereça os mecanismos de transação, integridade e concorrência de um SGBD. Não confundir o cliente gráfico DBeaver com o servidor Firebird.

## 2. Relacional

O modelo relacional representa informações por relações, normalmente apresentadas como tabelas. Chaves identificam linhas e ligam entidades. Firebird implementa SQL, restrições e consultas relacionais. Exemplos reais de SGBD relacionais: Firebird, PostgreSQL, MySQL, Oracle Database e SQL Server. [F02 — Firebird 5.0 Language Reference](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html); [F23 — DB-Engines — ranking](https://db-engines.com/en/ranking)

Modelo escolar autoral: ALUNO(id, nome), TURMA(id, descricao), MATRICULA(aluno_id, turma_id). Uma matrícula referencia um aluno e uma turma; uma consulta com JOIN combina as informações. Normalização ajuda a evitar repetição e anomalias de atualização. As escolhas de modelo devem partir das consultas e regras do negócio.

## 3. Não relacional: quatro famílias

| Família | Organização e produto real | Exemplo de aplicação e representação didática | Principal cuidado |
|---|---|---|---|
| Documento | Documentos com campos, listas e objetos; MongoDB usa BSON | Catálogo de cursos com atributos variados: {titulo: 'Banco de Dados', carga: 80, requisitos: ['Lógica']} | Planejar o que incorporar e o que referenciar; flexibilidade não dispensa validação |
| Chave-valor | Uma chave acessa um valor; Redis | Sessão: chave sessao:abc, valor com usuário e prazo de expiração | Consultas por atributos internos não equivalem automaticamente a uma consulta relacional |
| Colunar ampla / wide-column | Partições e linhas com colunas, modeladas por consulta; Apache Cassandra | Leituras de sensores organizadas por equipamento/dia e instante | Particionamento, duplicação controlada e padrões de acesso precisam ser planejados |
| Grafo | Nós, relacionamentos e propriedades; Neo4j | (Aluno)-[:MATRICULADO_EM]->(Curso), ou conexões entre contas para investigar fraude | Modelar os percursos necessários e estabelecer restrições adequadas |

Fontes de cada família: [F26 — MongoDB — documentos](https://www.mongodb.com/docs/manual/core/document/); [F27 — Redis — strings](https://redis.io/docs/latest/develop/data-types/strings/); [F28 — Cassandra — modelagem](https://cassandra.apache.org/doc/stable/cassandra/developing/data-modeling/intro.html); [F29 — Cassandra — arquitetura](https://cassandra.apache.org/doc/latest/cassandra/architecture/overview.html); [F30 — Neo4j — banco de grafos](https://neo4j.com/docs/getting-started/graph-database/).

O termo **colunar** é ambíguo: Cassandra é wide-column; armazenamento analítico por colunas é outra característica, que pode existir em sistemas relacionais. Logo, não classifique qualquer banco que armazene colunas como NoSQL. A presença de tabelas e de uma linguagem parecida com SQL (como CQL) também não torna Cassandra relacional. [F28 — Cassandra — modelagem](https://cassandra.apache.org/doc/stable/cassandra/developing/data-modeling/intro.html); [F29 — Cassandra — arquitetura](https://cassandra.apache.org/doc/latest/cassandra/architecture/overview.html)

## 4. Critérios para escolha

Pergunte: quais consultas são frequentes? Quais invariantes precisam valer? Qual volume, latência e distribuição são necessários? Quem vai operar e recuperar o sistema? Um cadastro com relações e regras transacionais é um bom exercício para Firebird; um serviço de cache pode justificar Redis; percursos extensos em conexões podem justificar grafo.

NoSQL não significa ausência de estrutura nem ausência de transações. MongoDB, por exemplo, oferece transações ACID. Também não existe regra universal de que um modelo seja sempre mais rápido: carga, índices, distribuição e implementação influenciam o resultado. [F35 — MongoDB — apresentação e transações](https://www.mongodb.com/docs/)

**Atividade:** descreva como modelaria aluno, matrícula e preferências de interface. Justifique a escolha com consultas e regras, sem escolher somente pela popularidade.
