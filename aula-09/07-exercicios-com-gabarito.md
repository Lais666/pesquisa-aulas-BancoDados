# Aula 09 — 20 exercícios com gabarito: BIBLIOTECA

**Alvo:** Firebird 5.0, SQL Dialect 3. Conferência documental em 07/12/2026; gabaritos autorais, **não executados no Firebird 5 nesta pesquisa**. Saídas indicadas são deduções sobre a carga abaixo. Fontes e limites em [fontes.md](fontes.md).

## Preparação e convenções

Este caderno é autocontido. Use um **banco de laboratório novo, já criado e conectado**, com charset UTF8. Não execute a preparação por cima do script da aula 04: ele tem outro esquema. Aqui seguimos exatamente os nomes pedidos:

- ALUNO(MATRICULA,NOME);
- LIVRO(ID,TITULO,EDITORA_ID,ANO,PRECO,ESTOQUE);
- EDITORA(ID,NOME);
- EMPRESTIMO(ID,MATRICULA,LIVRO_ID,DT_EMPRESTIMO,DT_PREVISTA,DT_DEVOLUCAO).

Os tipos e constraints abaixo são escolhas didáticas, pois o enunciado não forneceu tipos. ESTOQUE significa **saldo disponível**, já ajustado pelos empréstimos históricos. Os IDs de livros/empréstimos são explícitos; as procedures recebem o novo ID. Em aplicação real, considere IDENTITY/sequence. Uma unidade emprestada corresponde a uma linha de EMPRESTIMO.

No isql, faça a preparação:

~~~sql
SET SQL DIALECT 3;
SET NAMES UTF8;
SET AUTODDL OFF;
SET BAIL ON;

CREATE TABLE ALUNO (
  MATRICULA VARCHAR(20) NOT NULL PRIMARY KEY,
  NOME VARCHAR(120) NOT NULL
);

CREATE TABLE EDITORA (
  ID INTEGER NOT NULL PRIMARY KEY,
  NOME VARCHAR(120) NOT NULL
);

CREATE TABLE LIVRO (
  ID INTEGER NOT NULL PRIMARY KEY,
  TITULO VARCHAR(160) NOT NULL,
  EDITORA_ID INTEGER REFERENCES EDITORA(ID),
  ANO SMALLINT,
  PRECO NUMERIC(10,2) NOT NULL CHECK (PRECO >= 0),
  ESTOQUE INTEGER NOT NULL CHECK (ESTOQUE >= 0)
);

CREATE TABLE EMPRESTIMO (
  ID INTEGER NOT NULL PRIMARY KEY,
  MATRICULA VARCHAR(20) NOT NULL REFERENCES ALUNO(MATRICULA),
  LIVRO_ID INTEGER NOT NULL REFERENCES LIVRO(ID),
  DT_EMPRESTIMO DATE NOT NULL,
  DT_PREVISTA DATE NOT NULL,
  DT_DEVOLUCAO DATE,
  CONSTRAINT CK_A09_PRAZO
    CHECK (DT_PREVISTA >= DT_EMPRESTIMO),
  CONSTRAINT CK_A09_DEVOLUCAO
    CHECK (DT_DEVOLUCAO IS NULL OR DT_DEVOLUCAO >= DT_EMPRESTIMO)
);
COMMIT;

INSERT INTO EDITORA VALUES (1, 'Editora Escola');
INSERT INTO EDITORA VALUES (2, 'Editora Horizonte');
INSERT INTO ALUNO VALUES ('A001', 'Ana');
INSERT INTO ALUNO VALUES ('A002', 'Bruno');
INSERT INTO ALUNO VALUES ('A003', 'Carla');

INSERT INTO LIVRO VALUES (1, 'SQL Essencial', 1, 2024, 100.00, 2);
INSERT INTO LIVRO VALUES (2, 'Modelagem de Dados', 1, 2023, 80.00, 0);
INSERT INTO LIVRO VALUES (3, 'Redes', 2, 2022, 120.00, 3);
INSERT INTO LIVRO VALUES (4, 'Algoritmos', NULL, 2025, 50.00, 1);

INSERT INTO EMPRESTIMO VALUES
  (1, 'A001', 1, DATE '2026-11-01', DATE '2026-11-08', NULL);
INSERT INTO EMPRESTIMO VALUES
  (2, 'A002', 2, DATE '2026-11-02', DATE '2026-11-09', DATE '2026-11-10');
INSERT INTO EMPRESTIMO VALUES
  (3, 'A001', 3, DATE '2026-12-01', DATE '2026-12-08', NULL);
COMMIT;

CREATE OR ALTER EXCEPTION EX_A09_REGRA
  'Operacao recusada: @1';
CREATE OR ALTER EXCEPTION EX_A09_DUPLICADO
  'Identificador de emprestimo ja utilizado';
COMMIT;
~~~

Execute os exercícios na ordem. As definições usam nomes EX09_* para não depender dos exemplos teóricos. Após criar cada rotina/trigger, confirme o DDL com COMMIT. Os testes que alteram dados usam ROLLBACK para conservar a carga.

Se a ferramenta ativar autocommit de DML, desative-o para os testes com rollback. Não copie os cercamentos Markdown para o isql.

## Enunciados

| Nº | Tarefa |
|---|---|
| 1 | Retornar a quantidade de alunos em EXECUTE BLOCK |
| 2 | Classificar o estoque do livro 2 com IF/ELSE |
| 3 | Listar 1 a 5 e seus quadrados usando WHILE |
| 4 | Listar ID/título dos livros com estoque positivo via FOR SELECT |
| 5 | Somar PRECO × ESTOQUE em laço, devolvendo uma única linha |
| 6 | Rejeitar percentual 110 e tratar a exceção em subbloco |
| 7 | Criar procedure executável que conta empréstimos abertos de um aluno |
| 8 | Criar procedure selecionável que lista livros de uma editora |
| 9 | Chamar a procedure 7 em PSQL com RETURNING_VALUES |
| 10 | Criar função determinística de preço com desconto |
| 11 | Criar função determinística de dias de atraso com referência explícita |
| 12 | Usar a função 11 em relatório com ALUNO/LIVRO/EMPRESTIMO |
| 13 | Normalizar título em BEFORE INSERT/UPDATE |
| 14 | Auditar somente mudanças de preço, incluindo casos com NULL |
| 15 | Capturar duplicidade de ID com WHEN SQLCODE e traduzir o erro |
| 16 | Notificar mudanças de EMPRESTIMO com POST_EVENT e testar commit/rollback |
| 17 | Validar datas do empréstimo em trigger BEFORE |
| 18 | Emprestar uma unidade com baixa condicionada de estoque |
| 19 | Devolver empréstimo uma única vez e repor uma unidade |
| 20 | Criar triggers de conexão, commit e DDL para observação controlada |

## Gabarito 1 — Contagem em bloco

~~~sql
SET TERM ^ ;
EXECUTE BLOCK RETURNS (TOTAL BIGINT)
AS
BEGIN
  SELECT COUNT(*) FROM ALUNO INTO :TOTAL;
  SUSPEND;
END^
SET TERM ; ^
~~~

Esperado: uma linha, TOTAL = 3. Sem SUSPEND: nenhuma linha de saída do bloco.

## Gabarito 2 — Decisão

~~~sql
SET TERM ^ ;
EXECUTE BLOCK RETURNS (SITUACAO VARCHAR(20))
AS
  DECLARE VARIABLE V_ESTOQUE INTEGER;
BEGIN
  V_ESTOQUE = NULL;
  SELECT L.ESTOQUE FROM LIVRO L WHERE L.ID = 2 INTO :V_ESTOQUE;
  IF (V_ESTOQUE IS NULL) THEN
    SITUACAO = 'NAO ENCONTRADO';
  ELSE IF (V_ESTOQUE > 0) THEN
    SITUACAO = 'DISPONIVEL';
  ELSE
    SITUACAO = 'ESGOTADO';
  SUSPEND;
END^
SET TERM ; ^
~~~

Esperado: ESGOTADO. A ausência é identificável por NULL porque a coluna é NOT NULL nesta preparação.

## Gabarito 3 — WHILE

~~~sql
SET TERM ^ ;
EXECUTE BLOCK RETURNS (N INTEGER, QUADRADO INTEGER)
AS
BEGIN
  N = 1;
  WHILE (N <= 5) DO
  BEGIN
    QUADRADO = N * N;
    SUSPEND;
    N = N + 1;
  END
END^
SET TERM ; ^
~~~

Esperado: (1,1), (2,4), (3,9), (4,16), (5,25).

## Gabarito 4 — FOR SELECT

~~~sql
SET TERM ^ ;
EXECUTE BLOCK RETURNS (O_ID INTEGER, O_TITULO VARCHAR(160))
AS
BEGIN
  FOR SELECT L.ID, L.TITULO FROM LIVRO L
      WHERE L.ESTOQUE > 0
      ORDER BY L.ID
      INTO :O_ID, :O_TITULO
  DO
    SUSPEND;
END^
SET TERM ; ^
~~~

Esperado: IDs 1, 3 e 4, com seus títulos.

## Gabarito 5 — Acumulador

~~~sql
SET TERM ^ ;
EXECUTE BLOCK RETURNS (TOTAL NUMERIC(18,2))
AS
  DECLARE VARIABLE V_PRECO NUMERIC(10,2);
  DECLARE VARIABLE V_ESTOQUE INTEGER;
BEGIN
  TOTAL = 0;
  FOR SELECT L.PRECO, L.ESTOQUE FROM LIVRO L
      INTO :V_PRECO, :V_ESTOQUE
  DO
    TOTAL = TOTAL + V_PRECO * V_ESTOQUE;
  SUSPEND;
END^
SET TERM ; ^
~~~

Esperado: 610,00 = 200 + 0 + 360 + 50. Em uso comum, `SELECT COALESCE(SUM(PRECO * ESTOQUE), 0) FROM LIVRO` resolve sem laço.

## Gabarito 6 — Exceção tratada

~~~sql
SET TERM ^ ;
EXECUTE BLOCK RETURNS (STATUS VARCHAR(20))
AS
  DECLARE VARIABLE V_PERCENTUAL INTEGER = 110;
BEGIN
  BEGIN
    IF (V_PERCENTUAL IS NULL
        OR V_PERCENTUAL < 0 OR V_PERCENTUAL > 100) THEN
      EXCEPTION EX_A09_REGRA USING ('percentual');
    STATUS = 'ACEITO';
    WHEN EXCEPTION EX_A09_REGRA DO
      STATUS = 'REJEITADO';
  END
  SUSPEND;
END^
SET TERM ; ^
~~~

Esperado pela estrutura pretendida: REJEITADO. A referência registra limitações de rollback para erros não DML; valide esse cenário no servidor antes de depender de valores atribuídos em um tratador. Este exercício não modifica tabelas. Para uma regra cujo erro deve chegar à aplicação, simplesmente lance a exceção sem capturá-la.

## Gabarito 7 — Executável com RETURNS

~~~sql
SET TERM ^ ;
CREATE OR ALTER PROCEDURE EX09_ABERTOS (P_MATRICULA VARCHAR(20))
RETURNS (O_TOTAL BIGINT)
AS
BEGIN
  SELECT COUNT(*)
  FROM EMPRESTIMO E
  WHERE E.MATRICULA = :P_MATRICULA AND E.DT_DEVOLUCAO IS NULL
  INTO :O_TOTAL;
END^
SET TERM ; ^
COMMIT;
EXECUTE PROCEDURE EX09_ABERTOS('A001');
~~~

Esperado: 2. Para A003 ou matrícula inexistente: 0; esta rotina conta, não valida existência do aluno.

## Gabarito 8 — Selecionável

~~~sql
SET TERM ^ ;
CREATE OR ALTER PROCEDURE EX09_LIVROS_EDITORA (P_EDITORA INTEGER)
RETURNS (O_ID INTEGER, O_TITULO VARCHAR(160))
AS
BEGIN
  FOR SELECT L.ID, L.TITULO FROM LIVRO L
      WHERE L.EDITORA_ID = :P_EDITORA
      INTO :O_ID, :O_TITULO
  DO
    SUSPEND;
END^
SET TERM ; ^
COMMIT;
SELECT * FROM EX09_LIVROS_EDITORA(1) ORDER BY O_ID;
~~~

Esperado: livros 1 e 2. `EXECUTE PROCEDURE EX09_LIVROS_EDITORA(1)` encerraria no primeiro SUSPEND; sem ORDER BY não se promete qual registro viria primeiro.

## Gabarito 9 — Chamada aninhada

~~~sql
SET TERM ^ ;
EXECUTE BLOCK RETURNS (O_TOTAL BIGINT, O_ALERTA VARCHAR(30))
AS
BEGIN
  EXECUTE PROCEDURE EX09_ABERTOS('A001')
    RETURNING_VALUES :O_TOTAL;
  IF (O_TOTAL >= 2) THEN
    O_ALERTA = 'DOIS OU MAIS EM ABERTO';
  ELSE
    O_ALERTA = 'MENOS DE DOIS';
  SUSPEND;
END^
SET TERM ; ^
~~~

Esperado: 2 e DOIS OU MAIS EM ABERTO.

## Gabarito 10 — Função de desconto

~~~sql
SET TERM ^ ;
CREATE OR ALTER FUNCTION EX09_DESCONTO (
  P_PRECO NUMERIC(10,2), P_PCT NUMERIC(5,2)
)
RETURNS NUMERIC(10,2)
DETERMINISTIC
AS
BEGIN
  IF (P_PRECO IS NULL OR P_PCT IS NULL) THEN
    RETURN NULL;
  IF (P_PRECO < 0 OR P_PCT < 0 OR P_PCT > 100) THEN
    EXCEPTION EX_A09_REGRA USING ('desconto');
  RETURN CAST(
    ROUND(P_PRECO * (1 - P_PCT / 100.00), 2) AS NUMERIC(10,2)
  );
END^
SET TERM ; ^
COMMIT;
SELECT ID, EX09_DESCONTO(PRECO, 10) AS FINAL
FROM LIVRO ORDER BY ID;
~~~

Esperado por ID: 90,00; 72,00; 108,00; 45,00. NULL devolve NULL; percentual 101 gera EX_A09_REGRA.

## Gabarito 11 — Função de atraso

~~~sql
SET TERM ^ ;
CREATE OR ALTER FUNCTION EX09_ATRASO (P_PREVISTA DATE, P_REF DATE)
RETURNS INTEGER
DETERMINISTIC
AS
BEGIN
  IF (P_PREVISTA IS NULL OR P_REF IS NULL) THEN
    RETURN NULL;
  IF (P_REF <= P_PREVISTA) THEN
    RETURN 0;
  RETURN DATEDIFF(DAY FROM P_PREVISTA TO P_REF);
END^
SET TERM ; ^
COMMIT;
SELECT EX09_ATRASO(DATE '2026-11-08', DATE '2026-11-10') AS DIAS
FROM RDB$DATABASE;
~~~

Esperado: 2. Referência anterior/igual à prevista: 0. Data NULL: NULL.

## Gabarito 12 — Relatório

~~~sql
SELECT E.ID, A.NOME, L.TITULO,
       EX09_ATRASO(
         E.DT_PREVISTA,
         COALESCE(E.DT_DEVOLUCAO, DATE '2026-12-07')
       ) AS DIAS_ATRASO
FROM EMPRESTIMO E
JOIN ALUNO A ON A.MATRICULA = E.MATRICULA
JOIN LIVRO L ON L.ID = E.LIVRO_ID
ORDER BY E.ID;
~~~

Esperado: empréstimo 1/Ana/SQL Essencial: 29 dias; 2/Bruno/Modelagem de Dados: 1 dia; 3/Ana/Redes: 0 dias. A data fixa torna o resultado reproduzível; CURRENT_DATE seria uma opção para relatório do dia.

## Gabarito 13 — Normalização BEFORE

~~~sql
SET TERM ^ ;
CREATE OR ALTER TRIGGER EX09_LIVRO_TITULO
ACTIVE BEFORE INSERT OR UPDATE ON LIVRO POSITION 0
AS
BEGIN
  NEW.TITULO = TRIM(NEW.TITULO);
  IF (NEW.TITULO IS NULL OR CHAR_LENGTH(NEW.TITULO) = 0) THEN
    EXCEPTION EX_A09_REGRA USING ('titulo vazio');
END^
SET TERM ; ^
COMMIT;

UPDATE LIVRO SET TITULO = '  SQL Essencial  ' WHERE ID = 1;
SELECT TITULO, CHAR_LENGTH(TITULO) AS TAMANHO FROM LIVRO WHERE ID = 1;
ROLLBACK;
~~~

Esperado: SQL Essencial, tamanho 13. Não use UPDATE LIVRO no corpo para normalizar a mesma linha: atribua NEW no BEFORE.

## Gabarito 14 — Auditoria de preço

Preparação adicional, somente uma vez:

~~~sql
CREATE TABLE EX09_AUD_PRECO (
  ID BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  LIVRO_ID INTEGER,
  ANTES NUMERIC(10,2),
  DEPOIS NUMERIC(10,2),
  USUARIO VARCHAR(63),
  MOMENTO TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
COMMIT;

SET TERM ^ ;
CREATE OR ALTER TRIGGER EX09_AUD_PRECO
ACTIVE AFTER UPDATE ON LIVRO POSITION 20
AS
BEGIN
  IF (NEW.PRECO IS DISTINCT FROM OLD.PRECO) THEN
    INSERT INTO EX09_AUD_PRECO (LIVRO_ID, ANTES, DEPOIS, USUARIO)
    VALUES (NEW.ID, OLD.PRECO, NEW.PRECO, CURRENT_USER);
END^
SET TERM ; ^
COMMIT;

UPDATE LIVRO SET PRECO = 110 WHERE ID = 1;
SELECT LIVRO_ID, ANTES, DEPOIS FROM EX09_AUD_PRECO ORDER BY ID;
ROLLBACK;
SELECT COUNT(*) AS RESTANTES FROM EX09_AUD_PRECO;
~~~

Esperado antes do rollback: 1/100,00/110,00; depois: zero registros, se esse for o primeiro teste.

A comparação é segura para NULL, embora a coluna PRECO desta preparação seja NOT NULL. Não remova a constraint apenas para testar NULL: discuta o comportamento da expressão separadamente. UPDATE que conserva o preço não gera log.

## Gabarito 15 — Duplicidade e WHEN

~~~sql
SET TERM ^ ;
CREATE OR ALTER PROCEDURE EX09_COPIAR_EMPRESTIMO (
  P_ORIGEM INTEGER, P_NOVO_ID INTEGER
)
AS
BEGIN
  INSERT INTO EMPRESTIMO
    (ID, MATRICULA, LIVRO_ID, DT_EMPRESTIMO, DT_PREVISTA, DT_DEVOLUCAO)
  SELECT :P_NOVO_ID, E.MATRICULA, E.LIVRO_ID,
         E.DT_EMPRESTIMO, E.DT_PREVISTA, E.DT_DEVOLUCAO
  FROM EMPRESTIMO E WHERE E.ID = :P_ORIGEM;

  IF (ROW_COUNT = 0) THEN
    EXCEPTION EX_A09_REGRA USING ('origem inexistente');

  WHEN SQLCODE -803 DO
    EXCEPTION EX_A09_DUPLICADO;
END^
SET TERM ; ^
COMMIT;

-- Teste negativo: execute isoladamente; SET BAIL ON interrompe script no erro.
-- EXECUTE PROCEDURE EX09_COPIAR_EMPRESTIMO(1, 2);
-- ROLLBACK;
~~~

Esperado para origem 1 e novo ID 2: EX_A09_DUPLICADO; ID 2 já existe. SQLCODE -803 abrange violação de unicidade, não apenas a PK: a tradução só é tão específica porque esta preparação não tem outra chave única em EMPRESTIMO.

Esta rotina é exercício de tratamento, **não uma API de empréstimo**: copiar histórico não deve debitar estoque. Não a use para operação de produção.

## Gabarito 16 — Evento de mudança

~~~sql
SET TERM ^ ;
CREATE OR ALTER TRIGGER EX09_EVENTO
ACTIVE AFTER INSERT OR UPDATE OR DELETE ON EMPRESTIMO POSITION 30
AS
BEGIN
  POST_EVENT 'BIBLIOTECA_EMPRESTIMO';
END^
SET TERM ; ^
COMMIT;

-- Registrar listener em outra conexão antes destes comandos.
UPDATE EMPRESTIMO SET DT_PREVISTA = DT_PREVISTA WHERE ID = 1;
COMMIT;
UPDATE EMPRESTIMO SET DT_PREVISTA = DT_PREVISTA WHERE ID = 1;
ROLLBACK;
~~~

Esperado: sinalização após o primeiro commit; nenhuma sinalização pela alteração revertida na segunda rodada. **NÃO CONFIRMADO por integração:** callback/contagem do driver. Não se presume um callback por linha. Ver [eventos](05-eventos.md).

## Gabarito 17 — Datas válidas

~~~sql
SET TERM ^ ;
CREATE OR ALTER TRIGGER EX09_VALIDAR_DATAS
ACTIVE BEFORE INSERT OR UPDATE ON EMPRESTIMO POSITION 0
AS
BEGIN
  IF (NEW.DT_EMPRESTIMO IS NULL OR NEW.DT_PREVISTA IS NULL) THEN
    EXCEPTION EX_A09_REGRA USING ('datas obrigatorias');

  IF (NEW.DT_PREVISTA < NEW.DT_EMPRESTIMO) THEN
    EXCEPTION EX_A09_REGRA USING ('prazo anterior ao emprestimo');

  IF (NEW.DT_DEVOLUCAO IS NOT NULL
      AND NEW.DT_DEVOLUCAO < NEW.DT_EMPRESTIMO) THEN
    EXCEPTION EX_A09_REGRA USING ('devolucao anterior ao emprestimo');
END^
SET TERM ; ^
COMMIT;

-- Teste negativo, isolado:
-- UPDATE EMPRESTIMO SET DT_PREVISTA = DATE '2026-10-01' WHERE ID = 1;
-- ROLLBACK;
~~~

Esperado: EX_A09_REGRA com mensagem sobre prazo. A preparação já protege as datas por constraints; a trigger é exercício de mensagem de negócio. Não se proíbe devolver antes do prazo, somente antes do empréstimo.

## Gabarito 18 — Empréstimo com estoque

~~~sql
SET TERM ^ ;
CREATE OR ALTER PROCEDURE EX09_EMPRESTAR (
  P_ID INTEGER,
  P_MATRICULA VARCHAR(20),
  P_LIVRO INTEGER,
  P_DATA DATE,
  P_PREVISTA DATE
)
AS
BEGIN
  IF (P_ID IS NULL OR P_MATRICULA IS NULL OR P_LIVRO IS NULL
      OR P_DATA IS NULL OR P_PREVISTA IS NULL) THEN
    EXCEPTION EX_A09_REGRA USING ('parametro obrigatorio');

  IF (P_PREVISTA < P_DATA) THEN
    EXCEPTION EX_A09_REGRA USING ('prazo invalido');

  IF (NOT EXISTS(
      SELECT 1 FROM ALUNO A WHERE A.MATRICULA = :P_MATRICULA
  )) THEN
    EXCEPTION EX_A09_REGRA USING ('aluno inexistente');

  UPDATE LIVRO L
  SET ESTOQUE = L.ESTOQUE - 1
  WHERE L.ID = :P_LIVRO AND L.ESTOQUE >= 1;

  IF (ROW_COUNT = 0) THEN
    EXCEPTION EX_A09_REGRA USING ('livro inexistente ou sem estoque');

  INSERT INTO EMPRESTIMO
    (ID, MATRICULA, LIVRO_ID, DT_EMPRESTIMO, DT_PREVISTA, DT_DEVOLUCAO)
  VALUES (:P_ID, :P_MATRICULA, :P_LIVRO, :P_DATA, :P_PREVISTA, NULL);
END^
SET TERM ; ^
COMMIT;

EXECUTE PROCEDURE EX09_EMPRESTAR(
  100, 'A003', 1, DATE '2026-12-07', DATE '2026-12-14'
);
SELECT ESTOQUE FROM LIVRO WHERE ID = 1;
SELECT ID, MATRICULA, LIVRO_ID FROM EMPRESTIMO WHERE ID = 100;
ROLLBACK;
SELECT ESTOQUE FROM LIVRO WHERE ID = 1;
~~~

Esperado: estoque 1 antes do rollback e 2 depois; empréstimo 100 existe apenas antes do rollback. Para livro 2, a operação é recusada por saldo zero.

A rotina não tem SUSPEND nem tratador que esconda falha. Se o INSERT falhar, a chamada deve propagar o erro; a aplicação deve fazer rollback da operação/transação. Não adicione outra trigger que também baixe estoque.

**Teste concorrente a realizar:** usar o livro 4 (saldo 1), duas conexões e IDs diferentes. A primeira segura a alteração sem commit; a segunda pode esperar/falhar conforme isolamento/WAIT. Após resolver o conflito, não devem existir duas baixas bem-sucedidas para a mesma unidade. **Não executado nesta pesquisa.**

## Gabarito 19 — Devolução idempotente por recusa

Contrato: primeira devolução aceita; segunda chamada é recusada, sem repor estoque novamente. A data deve ser válida.

~~~sql
SET TERM ^ ;
CREATE OR ALTER PROCEDURE EX09_DEVOLVER (P_ID INTEGER, P_DATA DATE)
AS
  DECLARE VARIABLE V_LIVRO INTEGER;
BEGIN
  IF (P_ID IS NULL OR P_DATA IS NULL) THEN
    EXCEPTION EX_A09_REGRA USING ('parametro obrigatorio');

  UPDATE EMPRESTIMO E
  SET DT_DEVOLUCAO = :P_DATA
  WHERE E.ID = :P_ID
    AND E.DT_DEVOLUCAO IS NULL
    AND E.DT_EMPRESTIMO <= :P_DATA
  RETURNING E.LIVRO_ID INTO :V_LIVRO;

  IF (ROW_COUNT = 0) THEN
    EXCEPTION EX_A09_REGRA
      USING ('inexistente, ja devolvido ou data invalida');

  UPDATE LIVRO L
    SET ESTOQUE = L.ESTOQUE + 1
    WHERE L.ID = :V_LIVRO;
END^
SET TERM ; ^
COMMIT;

EXECUTE PROCEDURE EX09_DEVOLVER(1, DATE '2026-12-07');
SELECT DT_DEVOLUCAO FROM EMPRESTIMO WHERE ID = 1;
SELECT ESTOQUE FROM LIVRO WHERE ID = 1;
ROLLBACK;
~~~

Esperado: devolução em 07/12/2026, estoque 3; após rollback, devolução NULL e estoque 2. Para testar duplicação, repita a chamada antes do rollback, isoladamente: deve gerar EX_A09_REGRA e não elevar o saldo a 4.

Em PSQL, UPDATE ... RETURNING ... INTO é singleton; o filtro pela PK garante no máximo uma linha. A reposição é responsabilidade desta rotina. Se houver erro posterior, a aplicação deve abortar a operação. A conta da aplicação deve ter um caminho controlado para alterar empréstimos; UPDATE direto pode contornar o contrato.

## Gabarito 20 — Eventos de banco e DDL

Preparação auxiliar única:

~~~sql
CREATE TABLE EX09_LOG (
  ID BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  EVENTO VARCHAR(100),
  OBJETO VARCHAR(63),
  USUARIO VARCHAR(63),
  MOMENTO TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
COMMIT;

SET TERM ^ ;
CREATE OR ALTER TRIGGER EX09_CONNECT
INACTIVE ON CONNECT POSITION 0
AS
BEGIN
  INSERT INTO EX09_LOG (EVENTO, USUARIO)
  VALUES ('CONNECT', CURRENT_USER);
END^

CREATE OR ALTER TRIGGER EX09_COMMIT
INACTIVE ON TRANSACTION COMMIT POSITION 0
AS
BEGIN
  INSERT INTO EX09_LOG (EVENTO, USUARIO)
  VALUES ('TRANSACTION COMMIT', CURRENT_USER);
END^

CREATE OR ALTER TRIGGER EX09_DDL
INACTIVE AFTER CREATE TABLE POSITION 0
AS
BEGIN
  INSERT INTO EX09_LOG (EVENTO, OBJETO, USUARIO)
  VALUES (
    RDB$GET_CONTEXT('DDL_TRIGGER', 'DDL_EVENT'),
    RDB$GET_CONTEXT('DDL_TRIGGER', 'OBJECT_NAME'),
    CURRENT_USER
  );
END^
SET TERM ; ^
COMMIT;
~~~

Teste um recurso por vez, com usuário autorizado:

1. Ative EX09_CONNECT, confirme e abra nova conexão; espere um registro CONNECT.
2. Desative EX09_CONNECT e confirme. Ative EX09_COMMIT, confirme e faça um commit de teste; examine o log em outra transação. Não presuma contagem exata: comandos do cliente podem abrir/confirmar transações.
3. Desative EX09_COMMIT e confirme. Ative EX09_DDL e confirme; crie `CREATE TABLE EX09_TESTE (ID INTEGER);`, confirme e procure OBJETO = EX09_TESTE.
4. Desative EX09_DDL, confirme e remova apenas a tabela EX09_TESTE com DROP TABLE.

Não use transações autônomas no trigger de commit. Uma falha em CONNECT pode bloquear novas conexões; administradores têm a opção isql -nodbtriggers para recuperação. Esses testes são **roteiros ainda não executados**.

## Critérios para correção

Cada exercício vale 1 ponto, total 20. Considere a tarefa atendida quando: a sintaxe corresponde ao Firebird 5, os resultados concordam com a carga, a rotina trata os casos previstos e o teste respeita commit/rollback. Nos exercícios 16 e 20, explicar o que deve ser observado não substitui uma demonstração real quando o laboratório tiver servidor e listener disponíveis.

Casos adicionais: matrícula ausente, livro sem estoque, ID repetido, data inválida, desconto NULL/fora de faixa, chamada selecionável por EXECUTE PROCEDURE, consumo parcial de resultados e disputa por uma unidade.

## Rastreabilidade dos gabaritos

| Exercícios | Base documental |
|---|---|
| 1–5 | F1, F3, F4: estrutura, laços, INTO, SUSPEND |
| 6, 15 | F9: EXCEPTION, USING e WHEN ... DO |
| 7–9 | F5, F6: procedures e chamadas |
| 10–12 | F7, F14, F16: funções, RETURN, DATEDIFF/ROUND |
| 13–14, 17 | F10–F13: triggers, versões e comparação NULL |
| 16 | F9: POST_EVENT |
| 18–19 | F3, F17, F18: ROW_COUNT, UPDATE RETURNING e transações |
| 20 | F10: triggers de banco/DDL e DDL_TRIGGER |

Veja os URLs e as limitações em [fontes.md](fontes.md).

