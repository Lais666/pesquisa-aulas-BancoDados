# Aula 05 — DML e operadores no Firebird 5
Pesquisa em português, consultada em 04/12/2026. Escopo: Firebird 5.0, dialeto 3, comandos enviados pelo cliente (DSQL), salvo indicação contrária.

## Como ler e reproduzir
A referência oficial classifica SELECT como DML, junto de INSERT, UPDATE, DELETE, UPDATE OR INSERT e MERGE. DSQL é enviado por clientes; PSQL é usado em módulos procedurais. Fontes: [Language Reference 5.0, capítulo 6](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html); [capítulo 2](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-structure.html).

Leia os arquivos 02–06, crie o esquema abaixo em um banco de laboratório vazio, confirme a criação e carregue o arquivo 07. Resolva o arquivo 08 antes de ler os gabaritos. O arquivo 09 reúne os erros; fontes.md registra procedência, limites e divergências.

Os registros, nomes, títulos e valores são **fictícios, de autoria didática**. Não representam um acervo real. Não foi encontrado esquema anterior nesta pasta; este contrato de colunas é uma escolha explícita, não uma descoberta sobre aulas anteriores.

**Validação:** pesquisa documental e revisão de coerência. [NÃO CONFIRMADO] Execução dos scripts e dos resultados em uma instância Firebird 5 neste ambiente. Resultados esperados são deduções sobre os dados fornecidos, não saídas capturadas do motor.

## Esquema de laboratório
Execute uma vez, antes dos INSERTs. Não execute sobre tabelas existentes sem comparar suas definições. Tipos, PK, FK e nulabilidade seguem a sintaxe de [CREATE TABLE 5.0](https://www.firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html); a modelagem específica é didática.

```sql
CREATE TABLE EDITORA (
  ID_EDITORA INTEGER NOT NULL PRIMARY KEY,
  NOME VARCHAR(80) CHARACTER SET UTF8 NOT NULL
);
CREATE TABLE AUTOR (
  ID_AUTOR INTEGER NOT NULL PRIMARY KEY,
  NOME VARCHAR(80) CHARACTER SET UTF8 NOT NULL
);
CREATE TABLE LIVRO (
  ID_LIVRO INTEGER NOT NULL PRIMARY KEY,
  TITULO VARCHAR(120) CHARACTER SET UTF8 NOT NULL,
  ANO_PUBLICACAO INTEGER,
  PRECO NUMERIC(10,2),
  ID_EDITORA INTEGER REFERENCES EDITORA(ID_EDITORA)
);
CREATE TABLE LIVRO_AUTOR (
  ID_LIVRO INTEGER NOT NULL REFERENCES LIVRO(ID_LIVRO),
  ID_AUTOR INTEGER NOT NULL REFERENCES AUTOR(ID_AUTOR),
  PRIMARY KEY (ID_LIVRO, ID_AUTOR)
);
CREATE TABLE ALUNO (
  ID_ALUNO INTEGER NOT NULL PRIMARY KEY,
  NOME VARCHAR(80) CHARACTER SET UTF8 NOT NULL,
  EMAIL VARCHAR(120) CHARACTER SET UTF8,
  ATIVO BOOLEAN
);
CREATE TABLE EMPRESTIMO (
  ID_EMPRESTIMO INTEGER NOT NULL PRIMARY KEY,
  ID_ALUNO INTEGER NOT NULL REFERENCES ALUNO(ID_ALUNO),
  ID_LIVRO INTEGER NOT NULL REFERENCES LIVRO(ID_LIVRO),
  DATA_EMPRESTIMO DATE NOT NULL,
  DATA_PREVISTA DATE NOT NULL,
  DATA_DEVOLUCAO DATE
);
COMMIT;
```

Conecte o cliente com charset UTF8. No isql, confira versão e dialeto com `SHOW VERSION;` e `SHOW SQL DIALECT;`. O comando `SET SQL DIALECT 3;` configura a sessão, não migra o banco. Fontes: [manual isql](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html); [dialetos](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-structure.html).

## Mapa das operações
| Intenção | Comando | Exemplo no material |
|---|---|---|
| Acrescentar registros | INSERT | Nova editora |
| Modificar registros | UPDATE | Corrigir preço |
| Remover registros | DELETE | Excluir aluno de teste |
| Ler registros | SELECT | Livros ordenados |
| Inserir ou atualizar por correspondência | UPDATE OR INSERT | Editora por ID |
| Conciliar origem e destino | MERGE | Editora recebida de uma consulta |

Fonte semântica da tabela: [capítulo 6](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html). Exemplos e sequência de estudo são propostas didáticas.

## Transação como unidade de trabalho
COMMIT confirma; ROLLBACK desfaz mudanças ainda não confirmadas da transação. ROLLBACK não desfaz um COMMIT anterior. Fonte: [controle de transações](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-transacs.html). O roteiro do arquivo 03 mostra o uso no isql.
