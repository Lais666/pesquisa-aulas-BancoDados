# Índices no Firebird 5

## Sintaxe e exemplos

Modelo: escolher uma lista de colunas OU uma expressão; WHERE é opcional.

~~~text
CREATE [UNIQUE] [ASC[ENDING] | DESC[ENDING]] INDEX nome
ON tabela {(coluna [, coluna ...]) | COMPUTED BY (expressao)}
[WHERE condicao];
~~~

Laboratório independente:

~~~sql
SET AUTODDL OFF;
CREATE TABLE INDICE_DEMO (
    ID INTEGER PRIMARY KEY,
    CODIGO VARCHAR(20) NOT NULL,
    TITULO VARCHAR(100),
    DATA_CADASTRO DATE,
    DEVOLVIDO_EM DATE
);
CREATE UNIQUE INDEX UX_INDICE_CODIGO ON INDICE_DEMO (CODIGO);
CREATE ASC INDEX IX_INDICE_TITULO ON INDICE_DEMO (TITULO);
CREATE DESC INDEX IX_INDICE_DATA ON INDICE_DEMO (DATA_CADASTRO);
CREATE INDEX IX_INDICE_UPPER ON INDICE_DEMO COMPUTED BY (UPPER(TITULO));
CREATE INDEX IX_INDICE_ABERTO ON INDICE_DEMO (DATA_CADASTRO)
    WHERE DEVOLVIDO_EM IS NULL;
COMMIT;
INSERT INTO INDICE_DEMO VALUES (1, 'A1', 'SQL', DATE '2026-12-01', NULL);
COMMIT;
SET PLAN ON;
SELECT * FROM INDICE_DEMO WHERE UPPER(TITULO) = 'SQL';
SELECT * FROM INDICE_DEMO
    WHERE DEVOLVIDO_EM IS NULL AND DATA_CADASTRO < DATE '2026-12-31';
SELECT * FROM INDICE_DEMO ORDER BY DATA_CADASTRO DESC;
SET PLAN OFF;
~~~

Índices Firebird são unidirecionais; ASC é padrão. DESC atende a ordenação descendente compatível. O otimizador decide pelo custo: tabela com uma linha pode ter leitura natural mesmo com índice adequado. [Referência 5.0, INDEX](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-index.html).

COMPUTED BY indexa o resultado de uma expressão. A consulta precisa usar expressão correspondente; o índice de UPPER(TITULO) não garante aceleração de qualquer função aplicada ao título. Não misturar lista de colunas e COMPUTED BY no mesmo índice. BLOB e ARRAY não podem ser chaves convencionais; uma coluna computada não pode ser listada como coluna de índice — declare a expressão no COMPUTED BY.

## Índice parcial: novidade do Firebird 5

WHERE seleciona quais linhas entram no índice, sem excluir linhas da tabela. Exemplo da biblioteca: empréstimos ainda não devolvidos, indexados por data prevista. Um UNIQUE parcial também permite impor unicidade somente no subconjunto.

Para uso pelo otimizador, a condição da consulta deve corresponder à do índice. As regras documentadas incluem expressão booleana igual, um dos termos OR do índice explicitamente presente, ou índice IS NOT NULL com predicado que exclui NULL na mesma coluna. Não presumir que toda condição matematicamente equivalente será reconhecida. O predicado deve envolver colunas da própria tabela; evite subconsultas e dependência do relógio, como CURRENT_DATE, em definições de índice. [Referência 5.0, Partial Indexes](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-index.html); [Denis Simonov/IBSurgeon, demonstração de acesso por índices parciais](https://www.ib-aid.com/download/docs/2025/data_access_paths/firebird-dataaccess-path-en.html).

## Manutenção

~~~sql
ALTER INDEX IX_INDICE_TITULO INACTIVE;
COMMIT;
ALTER INDEX IX_INDICE_TITULO ACTIVE;
COMMIT;
SET STATISTICS INDEX IX_INDICE_TITULO;
COMMIT;
SHOW INDEX INDICE_DEMO;
DROP INDEX IX_INDICE_TITULO;
COMMIT;
~~~

INACTIVE retira o índice de uso; ACTIVE o reconstrói, inclusive quando já ativo. SET STATISTICS recalcula seletividade para o otimizador; não reconstrói a árvore do índice. Após cargas que mudam a distribuição, pode ser útil recalcular. Não desativar ou remover diretamente índices que sustentam PK, FK ou UNIQUE: mudar a constraint apropriada. [Referência, ALTER INDEX e SET STATISTICS](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-index.html).

## Escolher pelo trabalho real

| Pode justificar índice | Pode não justificar |
|---|---|
| Busca frequente por valor seletivo | Tabela minúscula |
| Junções e filtros recorrentes | Índice redundante com PK/FK/UNIQUE |
| Intervalo e ordenação compatíveis | Coluna de baixa seletividade consultada quase inteira |
| Pequeno subconjunto de pendências | Tabela com muitas escritas e pouca leitura beneficiada |
| Expressão usada frequentemente | Busca LIKE '%trecho%' supondo uso de índice B-tree comum |

Cada INSERT/UPDATE/DELETE pode precisar manter índices: há custo de CPU, I/O e espaço. Baixa cardinalidade não proíbe índice em todos os cenários, mas exige medição. Avalie plano e estatísticas com volume representativo.

PK, FK e UNIQUE criam índices automaticamente no Firebird, inclusive a FK na filha. Sem USING INDEX explícito, constraint nomeada recebe índice de mesmo nome. Não criar outro índice idêntico sobre ALUNO.ID ou EMPRESTIMO.ALUNO_ID. O arquivo 08 adiciona somente índices com finalidade distinta: título, autor normalizado, prazo de empréstimos abertos, unicidade de empréstimo ativo por livro e acesso descendente à data de empréstimo. [Referência 5.0, Key Indexes](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-index.html).
