# Aula 4 — SQL e DDL no Firebird 5

SENAI • Desenvolvimento de Sistemas • SQL Dialect 3 • pesquisa em 04/12/2026.

## Objetivo e roteiro

Construir e evoluir o esquema de uma biblioteca escolar, escolhendo tipos, chaves e regras de integridade. Leia os arquivos 01 a 07; execute o arquivo 08 em um banco vazio; resolva o arquivo 09. Os exemplos menores usam tabelas próprias ou indicam quando dependem da biblioteca. Trechos de sintaxe com colchetes e reticências são modelos, não comandos executáveis.

## O que é SQL

SQL significa Structured Query Language: linguagem declarativa para definir estruturas, consultar e modificar dados e controlar acesso e transações em bancos relacionais. Escrevemos o resultado desejado; o SGBD escolhe um plano de execução. SQL tem um padrão e implementações com particularidades. Não transportar automaticamente sintaxe de MySQL, SQL Server ou PostgreSQL para Firebird.

| Subconjunto didático | Finalidade | Exemplos no Firebird |
|---|---|---|
| DDL — Data Definition Language | Definir objetos e regras | CREATE TABLE, ALTER TABLE, DROP TABLE, CREATE DOMAIN |
| DML — Data Manipulation Language | Consultar e modificar linhas | SELECT, INSERT, UPDATE, DELETE, MERGE |
| DCL — Data Control Language | Conceder e retirar privilégios | GRANT, REVOKE |
| TCL — Transaction Control Language | Controlar unidades de trabalho | COMMIT, ROLLBACK, SAVEPOINT, SET TRANSACTION |

Alguns materiais separam SELECT em DQL; a referência Firebird o inclui em DML. DDL/DML/DCL/TCL são uma classificação didática; não confundir com DSQL (SQL dinâmico), PSQL (linguagem procedural) e ESQL (SQL embutido), que descrevem contextos de uso. [Referência: estrutura e capítulos 5, 6, 10 e 12](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html).

## Primeiro experimento: estrutura e dados

No isql conectado a um banco de laboratório:

~~~sql
SET AUTODDL OFF;
CREATE TABLE TESTE_DDL (
    ID INTEGER NOT NULL,
    DESCRICAO VARCHAR(60),
    CONSTRAINT PK_TESTE_DDL PRIMARY KEY (ID)
);
COMMIT;
INSERT INTO TESTE_DDL (ID, DESCRICAO) VALUES (1, 'Estrutura criada');
COMMIT;
SELECT * FROM TESTE_DDL;
DROP TABLE TESTE_DDL;
ROLLBACK;
SHOW TABLE TESTE_DDL;
~~~

Resultado: a linha 1 existe e o DROP é desfeito; SHOW ainda exibe a tabela. O DDL de objetos é transacional. No isql, AUTODDL ON é o padrão e confirma DDL automaticamente; desligá-lo torna COMMIT/ROLLBACK explícitos. CREATE DATABASE e DROP DATABASE são operações especiais de ciclo de vida: não usar DROP DATABASE para demonstrar ROLLBACK. [Manual isql, Transaction Handling e SET AUTODDL](https://firebirdsql.org/file/documentation/html/en/firebirddocs/isql/firebird-isql.html).

## Identificadores: nomes de objetos

No Firebird 5, o limite usual é 63 caracteres (até 252 bytes UTF8). Sem aspas, nomes são convertidos para maiúsculas: aluno, Aluno e ALUNO identificam ALUNO. Identificadores regulares começam com letra ASCII e continuam com letras, números, sublinhado ou cifrão. Evite palavras reservadas.

Aspas duplas delimitam um identificador e preservam a caixa. Aspas simples delimitam texto:

~~~sql
CREATE TABLE "Aluno Especial" ("nomeCompleto" VARCHAR(100));
COMMIT;
INSERT INTO "Aluno Especial" ("nomeCompleto") VALUES ('Ana');
SELECT "nomeCompleto" FROM "Aluno Especial";
DROP TABLE "Aluno Especial";
COMMIT;
~~~

A tabela ALUNO é acessível como "ALUNO", mas não como "aluno". Para o curso, prefira nomes sem aspas, sem acentos e com sublinhado. [Referência 5.0, Identifiers](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-structure-identifiers.html).
