# Quiz — Banco de Dados com Firebird 5

SENAI — Desenvolvimento de Sistemas. 15 questões, quatro alternativas, uma correta. Questões autorais baseadas na pesquisa de 04/12/2026. Sugestão: responder antes de consultar o gabarito.

## 1. O que distingue banco de dados de SGBD?

A) Banco é o conjunto organizado de dados; SGBD é o software que o gerencia.

B) Banco é somente o programa gráfico.

C) SGBD é uma única tabela.

D) São sempre o mesmo conceito.

## 2. Qual combinação contém um SGBD relacional e um de documentos, nessa ordem?

A) Redis e Firebird.

B) Firebird e MongoDB.

C) Neo4j e Redis.

D) Cassandra e Firebird.

## 3. Qual exemplo representa acesso chave-valor?

A) Unir ALUNO e MATRICULA por JOIN.

B) Percorrer amizades em um grafo.

C) Recuperar uma sessão Redis pela chave sessao:abc.

D) Declarar uma chave estrangeira.

## 4. Sobre Cassandra e o termo colunar, qual afirmação é correta?

A) Qualquer armazenamento por colunas é necessariamente NoSQL.

B) Cassandra oferece todas as chaves estrangeiras do Firebird.

C) A linguagem CQL torna Cassandra um SGBD relacional.

D) Cassandra é wide-column e sua modelagem é orientada pelas consultas.

## 5. Qual propriedade ACID evita confirmar somente o débito de uma transferência?

A) Durabilidade.

B) Atomicidade.

C) Independência física.

D) Indexação.

## 6. Que restrição garante que uma matrícula referencie um aluno existente?

A) DEFAULT.

B) ORDER BY.

C) FOREIGN KEY.

D) VARCHAR.

## 7. Em uma tabela com 20 alunos e 5 atributos, quantos registros e colunas existem?

A) 20 registros e 5 colunas.

B) 5 registros e 20 colunas.

C) 100 tabelas.

D) 25 chaves primárias.

## 8. Qual é a faixa de SMALLINT no Firebird 5?

A) 0 a 65535.

B) −128 a 127.

C) −2147483648 a 2147483647.

D) −32768 a 32767.

## 9. Qual declaração é mais apropriada para um preço com centavos?

A) FLOAT, porque sempre representa exatamente qualquer decimal.

B) NUMERIC(12,2), com regras de negócio e arredondamento definidos.

C) TIME, porque permite casas decimais.

D) BOOLEAN, porque é compacto.

## 10. Qual afirmação sobre NUMERIC(4,2) é correta no Firebird 5 Dialect 3?

A) Sempre rejeita valores acima de 99.99.

B) Tem escala de quatro casas decimais.

C) Sua base SMALLINT permite −327.68 a 327.67; uma faixa comercial menor exige CHECK.

D) Usa sempre DOUBLE PRECISION.

## 11. Qual afirmação sobre VARCHAR(100) CHARACTER SET UTF8 é correta?

A) Declara até 100 caracteres, sujeito aos limites em bytes do tipo e do registro.

B) Sempre ocupa exatamente 100 bytes de conteúdo.

C) Aceita no máximo 25 caracteres.

D) Só aceita letras sem acento.

## 12. Qual tipo guarda data, hora e informação de fuso?

A) DATE WITH TIME ZONE.

B) TIME, mesmo sem data.

C) WITH TIME ZONE, isoladamente.

D) TIMESTAMP WITH TIME ZONE.

## 13. Qual procedimento testa um backup com maior confiança?

A) Copiar o .fdb em uso pelo Explorador e presumir consistência.

B) Gerar backup apropriado, restaurar em outro destino e conferir os dados.

C) Apenas renomear o banco para .fbk.

D) Apagar o banco original antes de qualquer verificação.

## 14. Qual associação de configuração está correta?

A) Porta padrão 5432; aliases em security5.fdb.

B) DBeaver é o serviço Firebird; SYSDBA é nome de tabela.

C) TCP 3050; opções gerais em firebird.conf e aliases em databases.conf.

D) masterkey é uma senha obrigatória que nunca pode ser alterada.

## 15. Qual afirmação combina história e concorrência corretamente?

A) Firebird deriva do código do InterBase 6 aberto em 2000; MVCC não impede todo conflito de escrita.

B) Firebird 5 foi lançado em 2000 e não usa transações.

C) Borland criou o SQL em 2024.

D) MVCC permite que todas as transações enxerguem alterações não confirmadas.

---

## Gabarito comentado

### 1 — A

Os dados e o software que administra esses dados têm papéis diferentes. Firebird é SGBD; os dados acadêmicos constituem um banco. Fonte: [F01 — Database — Wikipedia](https://en.wikipedia.org/wiki/Database).

### 2 — B

Firebird é relacional. MongoDB armazena documentos BSON; a sintaxe semelhante a JSON não o torna uma tabela relacional. Fonte: [F02 — Firebird 5.0 Language Reference](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html); [F26 — MongoDB — documentos](https://www.mongodb.com/docs/manual/core/document/).

### 3 — C

A chave identifica o valor a recuperar; Redis também oferece outras estruturas de dados. Fonte: [F27 — Redis — strings](https://redis.io/docs/latest/develop/data-types/strings/).

### 4 — D

Wide-column não é sinônimo de todo armazenamento analítico colunar; Cassandra exige planejamento de partições e acessos. Fonte: [F28 — Cassandra — modelagem](https://cassandra.apache.org/doc/stable/cassandra/developing/data-modeling/intro.html); [F29 — Cassandra — arquitetura](https://cassandra.apache.org/doc/latest/cassandra/architecture/overview.html).

### 5 — B

Atomicidade trata o conjunto como uma unidade: confirmar todas as operações válidas ou desfazê-las. A aplicação também precisa delimitar e tratar a transação corretamente. Fonte: [F33 — PostgreSQL — transações, apoio conceitual](https://www.postgresql.org/docs/15/tutorial-transactions.html); [F14 — Controle de transações](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-transacs.html).

### 6 — C

A chave estrangeira estabelece integridade referencial entre a matrícula e o aluno. Fonte: [F16 — Tabelas e restrições](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html).

### 7 — A

Cada aluno ocupa uma linha; cada atributo corresponde a uma coluna. O número de células não é o número de registros. Fonte: [F01 — Database — Wikipedia](https://en.wikipedia.org/wiki/Database); [F16 — Tabelas e restrições](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html).

### 8 — D

SMALLINT é um inteiro de 16 bits com sinal; não é um inteiro sem sinal. Fonte: [F03 — Tipos: visão geral](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes.html).

### 9 — B

Ponto fixo é adequado a valores com escala conhecida. FLOAT usa representação binária aproximada. A aplicação deve definir a política de arredondamento. Fonte: [F05 — Ponto fixo](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-fixedtypes.html); [F04 — Ponto flutuante](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-floattypes.html).

### 10 — C

A faixa efetiva vem do inteiro interno escalado; a precisão declarada não atua como o limite decimal que muitos iniciantes presumem. Fonte: [F05 — Ponto fixo](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-fixedtypes.html).

### 11 — A

O parâmetro n conta caracteres; UTF8 pode usar múltiplos bytes por caractere. Não se divide o tamanho declarado por quatro para obter o número permitido de caracteres. Fonte: [F06 — Caracteres](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-chartypes.html).

### 12 — D

O modificador acompanha TIMESTAMP ou TIME. DATE não possui a variante WITH TIME ZONE no Firebird 5. Fonte: [F07 — Datas e horas](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-datatypes-datetime.html).

### 13 — B

A restauração de teste verifica se o processo consegue recuperar estrutura e dados. Uma cópia comum do arquivo em uso não é backup consistente garantido. Fonte: [F17 — gbak](https://firebirdsql.org/file/documentation/html/en/firebirddocs/gbak/firebird-gbak.html); [F18 — nbackup](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nbackup/firebird-nbackup.html).

### 14 — C

O serviço usa normalmente TCP 3050. A senha é definida na instalação e não deve ser presumida. Os arquivos têm funções distintas. Fonte: [F10 — Firebird 5 Quick Start Guide](https://firebirdsql.org/file/documentation/html/en/firebirddocs/qsg5/firebird-5-quickstartguide.html); [F11 — Firebird Configuration Reference](https://firebirdsql.org/docs/html/en/refdocs/fbconf/firebird-configuration-reference.html).

### 15 — A

A abertura do InterBase 6 pela Inprise/Borland ocorreu em 25/07/2000; a série Firebird 5 veio depois. MVCC controla versões e visibilidade, mantendo possíveis conflitos entre escritores. Fonte: [F19 — Histórico oficial](https://www.firebirdsql.org/en/historical-reference/); [F14 — Controle de transações](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-transacs.html); [F21 — Ann Harrison — A not-so-very technical discussion of MVCC](https://firebirdsql.org/file/documentation/papers_presentations/Multi_version_concurrency_control.pdf).

## Quadro rápido

| Questão | Resposta | Questão | Resposta | Questão | Resposta |
|---|---|---|---|---|---|
| 1 | A | 6 | C | 11 | A |
| 2 | B | 7 | A | 12 | D |
| 3 | C | 8 | D | 13 | B |
| 4 | D | 9 | B | 14 | C |
| 5 | B | 10 | C | 15 | A |
