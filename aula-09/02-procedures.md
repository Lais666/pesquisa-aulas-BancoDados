# Aula 09 — Stored procedures

**Alvo:** Firebird 5.0, Dialect 3. Conferência documental em 07/12/2026; exemplos não executados no servidor. Fontes F1, F3, F5 e F6 em [fontes.md](fontes.md).

## 1. Definição e contrato

Uma procedure reúne operações sob um nome persistente. Seu contrato inclui ordem, tipo e significado dos parâmetros. Nesta aula, prefixos `P_` indicam entradas; `O_`, saídas; `V_`, variáveis locais.

Sintaxe reduzida válida para procedures PSQL:

~~~text
CREATE [OR ALTER] PROCEDURE nome
  [(entrada tipo [DEFAULT valor], ...)]
  [RETURNS (saida tipo, ...)]
AS
  [declaracoes]
BEGIN
  comandos
END
~~~

Os colchetes são metassintaxe, não devem ser digitados. CREATE falha se o objeto existir. CREATE OR ALTER cria ou altera e preserva privilégios existentes; mudanças de assinatura exigem revisar dependências e chamadas. RECREATE remove e recria, podendo falhar por dependências: não é um substituto automático.

Parâmetros com default ficam ao final da lista de entrada. Omitir um argumento usa o default; passar NULL explicitamente não usa o default. RETURNS declara variáveis de saída, sem inicializá-las com resultados de consultas.

## 2. Executável com saída: uma operação, um resultado

Pré-requisito: LIVRO no esquema do caderno de exercícios.

~~~sql
SET TERM ^ ;
CREATE OR ALTER PROCEDURE SP_A09_TOTAL_EDITORA (
  P_EDITORA_ID TYPE OF COLUMN EDITORA.ID
)
RETURNS (O_TOTAL BIGINT)
AS
BEGIN
  SELECT COUNT(*)
    FROM LIVRO L
    WHERE L.EDITORA_ID = :P_EDITORA_ID
    INTO :O_TOTAL;
END^
SET TERM ; ^
COMMIT;

EXECUTE PROCEDURE SP_A09_TOTAL_EDITORA(1);
~~~

Não há SUSPEND. COUNT devolve zero se não houver livros. A chamada DSQL recebe uma linha de saídas, exibida pelo isql.

Chamada dentro de PSQL:

~~~sql
SET TERM ^ ;
EXECUTE BLOCK RETURNS (TOTAL BIGINT)
AS
BEGIN
  EXECUTE PROCEDURE SP_A09_TOTAL_EDITORA(1)
    RETURNING_VALUES :TOTAL;
  SUSPEND;
END^
SET TERM ; ^
~~~

RETURNING_VALUES captura saídas em PSQL. Não é uma cláusula para anexar a SELECT; também não captura resultado de EXECUTE BLOCK.

## 3. Executável que modifica dados

~~~sql
CREATE OR ALTER EXCEPTION EX_A09_ESTOQUE
  'Livro inexistente, estoque insuficiente ou quantidade invalida';
COMMIT;

SET TERM ^ ;
CREATE OR ALTER PROCEDURE SP_A09_BAIXAR_ESTOQUE (
  P_ID TYPE OF COLUMN LIVRO.ID,
  P_QTD INTEGER DEFAULT 1
)
RETURNS (O_AFETADOS INTEGER)
AS
BEGIN
  IF (P_QTD IS NULL OR P_QTD <= 0) THEN
    EXCEPTION EX_A09_ESTOQUE;

  UPDATE LIVRO L
    SET ESTOQUE = L.ESTOQUE - :P_QTD
    WHERE L.ID = :P_ID AND L.ESTOQUE >= :P_QTD;
  O_AFETADOS = ROW_COUNT;
  IF (O_AFETADOS = 0) THEN
    EXCEPTION EX_A09_ESTOQUE;
END^
SET TERM ; ^
COMMIT;

-- Em cópia de laboratório; pressupõe ID 1 com estoque positivo.
EXECUTE PROCEDURE SP_A09_BAIXAR_ESTOQUE(1);
ROLLBACK;
~~~

Decisão de projeto: débito e teste de saldo estão no mesmo UPDATE. Ler o estoque e depois fazer uma atualização incondicional abre uma janela para disputa. Concorrência ainda pode produzir conflito; a aplicação deve encerrar/repetir a transação conforme sua política. Esta rotina demonstra débito, não registra um empréstimo completo.

## 4. Selecionável: linhas produzidas com SUSPEND

~~~sql
SET TERM ^ ;
CREATE OR ALTER PROCEDURE SP_A09_LIVROS_EDITORA (
  P_EDITORA_ID TYPE OF COLUMN EDITORA.ID
)
RETURNS (
  O_ID TYPE OF COLUMN LIVRO.ID,
  O_TITULO TYPE OF COLUMN LIVRO.TITULO,
  O_ESTOQUE TYPE OF COLUMN LIVRO.ESTOQUE
)
AS
BEGIN
  FOR SELECT L.ID, L.TITULO, L.ESTOQUE
      FROM LIVRO L
      WHERE L.EDITORA_ID = :P_EDITORA_ID
      INTO :O_ID, :O_TITULO, :O_ESTOQUE
  DO
    SUSPEND;
END^
SET TERM ; ^
COMMIT;

SELECT * FROM SP_A09_LIVROS_EDITORA(1)
ORDER BY O_ID;

SELECT P.O_TITULO
FROM SP_A09_LIVROS_EDITORA(1) P
WHERE P.O_ESTOQUE > 0
ORDER BY P.O_TITULO;
~~~

Nenhuma correspondência significa nenhuma linha. O consumidor pode filtrar e combinar a saída em SQL. Se a ordem importa, especifique ORDER BY na consulta externa.

## 5. Comparação

| Questão | Executável | Selecionável |
|---|---|---|
| Chamada usual | EXECUTE PROCEDURE nome(args) | SELECT * FROM nome(args) |
| Produção da saída | Ao terminar, uma linha se houver saídas | Cada SUSPEND fornece uma linha |
| Quantidade | Uma linha de saídas ou nenhuma saída declarada | Zero, uma ou várias linhas |
| Critério de classificação PSQL | Ausência de SUSPEND | Presença de SUSPEND |
| Uso didático | Operação de negócio | Relatório/conjunto calculado |

Uma procedure executável **pode ter RETURNS**. Não acrescente SUSPEND apenas para o isql mostrar saídas de EXECUTE PROCEDURE.

Se uma procedure selecionável for chamada por EXECUTE PROCEDURE, o primeiro SUSPEND funciona como EXIT: entrega a primeira linha e encerra essa chamada. Não é uma forma de percorrer o conjunto inteiro.

## 6. SUSPEND, consumo e atomicidade

SUSPEND pausa a execução até o consumidor pedir mais linhas. Uma aplicação que deixa de consumir o resultado não deve presumir que todo o código depois das suspensões executou.

A referência adverte que SUSPEND quebra a atomicidade do bloco: um erro posterior não desfaz automaticamente operações anteriores ao último SUSPEND. O rollback da transação continua sendo capaz de desfazê-las. Por isso os relatórios desta aula não alteram estoque nem registram empréstimos.

Não acrescente COMMIT no corpo da procedure. DDL e controle explícito da transação não pertencem ao PSQL estático; alterações são efetivadas pela transação chamadora.

## 7. Permissões e operação

Para uso por outra conta, conceda EXECUTE na rotina, por exemplo:

~~~sql
-- Exemplo administrativo: USUARIO_AULA deve existir.
GRANT EXECUTE ON PROCEDURE SP_A09_TOTAL_EDITORA TO USER USUARIO_AULA;
~~~

Os privilégios sobre os objetos internos e o contexto SQL SECURITY precisam ser avaliados conforme a política do banco. Não presuma que somente esse GRANT resolve qualquer combinação de INVOKER/DEFINER.

**Verificação sugerida:** criar as rotinas, confirmar DDL, usar chamadas com uma editora existente e outra ausente; testar quantidade zero, negativa e NULL; verificar o saldo após ROLLBACK. Resultados dependem dos dados; não são logs de execução desta pesquisa.

**Fontes diretas:** [CREATE/ALTER PROCEDURE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-procedure.html), [EXECUTE PROCEDURE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-execproc.html), [SUSPEND](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-psql-coding.html#fblangref50-psql-suspend).

