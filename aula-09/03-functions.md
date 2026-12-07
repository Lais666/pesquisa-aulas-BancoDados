# Aula 09 — Funções armazenadas, UDF e UDR

**Alvo:** Firebird 5.0, Dialect 3. Conferência documental em 07/12/2026; exemplos não executados no servidor. Fontes F7, F8, F14 e F15 em [fontes.md](fontes.md).

## 1. CREATE FUNCTION a partir do Firebird 3

Funções PSQL armazenadas foram introduzidas no Firebird 3.0, conforme suas notas de versão. Elas devolvem **um valor escalar**, podendo ser usadas em expressões SQL. Para várias colunas/linhas, use uma procedure selecionável.

Sintaxe reduzida:

~~~text
CREATE [OR ALTER] FUNCTION nome [(entrada tipo, ...)]
RETURNS tipo
[DETERMINISTIC]
AS
  [declaracoes]
BEGIN
  RETURN expressao;
END
~~~

RETURNS informa **um tipo**, sem uma lista de nomes entre parênteses. RETURN devolve o valor e encerra a função. Planeje todos os caminhos para alcançar RETURN. SUSPEND não é permitido em funções.

## 2. Função pura de desconto

Decisão didática: preço ou percentual NULL produz NULL; faixa inválida gera exceção; zero e cem por cento são aceitos.

~~~sql
CREATE OR ALTER EXCEPTION EX_A09_DESCONTO
  'Preco ou percentual fora da faixa';
COMMIT;

SET TERM ^ ;
CREATE OR ALTER FUNCTION FN_A09_PRECO_DESCONTO (
  P_PRECO NUMERIC(10,2),
  P_PERCENTUAL NUMERIC(5,2)
)
RETURNS NUMERIC(10,2)
DETERMINISTIC
AS
BEGIN
  IF (P_PRECO IS NULL OR P_PERCENTUAL IS NULL) THEN
    RETURN NULL;

  IF (P_PRECO < 0 OR P_PERCENTUAL < 0 OR P_PERCENTUAL > 100) THEN
    EXCEPTION EX_A09_DESCONTO;

  RETURN CAST(
    ROUND(P_PRECO * (1 - P_PERCENTUAL / 100.00), 2)
    AS NUMERIC(10,2)
  );
END^
SET TERM ; ^
COMMIT;

SELECT FN_A09_PRECO_DESCONTO(100.00, 10.00) AS PRECO_FINAL
FROM RDB$DATABASE;

SELECT L.ID, L.TITULO, L.PRECO,
       FN_A09_PRECO_DESCONTO(L.PRECO, 10.00) AS PROMOCAO
FROM LIVRO L
ORDER BY L.ID;
~~~

Primeiro resultado esperado: 90,00, sujeito à formatação do cliente. A função é chamada dentro da lista de seleção, e não com EXECUTE PROCEDURE.

Testes sugeridos: (100,0) → 100; (100,100) → 0; (NULL,10) → NULL; (100,101) → exceção. O tipo de retorno limita os valores representáveis; teste também preços próximos do limite.

## 3. O que DETERMINISTIC promete

Mesmas entradas devem produzir o mesmo resultado. A função de desconto satisfaz isso: depende apenas dos argumentos.

Não marque como determinística uma função cujo resultado dependa de RAND(), usuário, data atual ou de tabelas mutáveis. Receber uma data de referência como argumento pode transformar um cálculo de prazo em uma função pura.

A referência 5 esclarece uma sutileza: não há memoização geral de todos os pares entrada/resultado. A marcação permite tratar a expressão como invariante no nível de execução da instrução. **Não prometa ganho de desempenho sem medir.** A marcação também não valida matematicamente a promessa feita pelo autor.

Exemplo de projeto adequado para atraso:

~~~sql
SET TERM ^ ;
CREATE OR ALTER FUNCTION FN_A09_DIAS_ATRASO (
  P_PREVISTA DATE,
  P_REFERENCIA DATE
)
RETURNS INTEGER
DETERMINISTIC
AS
BEGIN
  IF (P_PREVISTA IS NULL OR P_REFERENCIA IS NULL) THEN
    RETURN NULL;
  IF (P_REFERENCIA <= P_PREVISTA) THEN
    RETURN 0;
  RETURN DATEDIFF(DAY FROM P_PREVISTA TO P_REFERENCIA);
END^
SET TERM ; ^
COMMIT;

SELECT E.ID,
       FN_A09_DIAS_ATRASO(
         E.DT_PREVISTA, COALESCE(E.DT_DEVOLUCAO, CURRENT_DATE)
       ) AS DIAS
FROM EMPRESTIMO E;
~~~

É a aplicação/consulta que escolhe a referência variável CURRENT_DATE; a função calcula de forma estável sobre os valores recebidos.

## 4. PSQL, UDF e UDR

| Forma | Declaração | Implementação | Aplicação nesta aula |
|---|---|---|---|
| Função armazenada PSQL | CREATE FUNCTION ... AS BEGIN ... END | SQL procedural no banco | Desconto e atraso |
| UDF legada | DECLARE EXTERNAL FUNCTION | Biblioteca externa, ABI antiga | Reconhecer código antigo |
| UDR | CREATE FUNCTION ... EXTERNAL NAME ... ENGINE ... | Rotina por mecanismo externo | Extensões modernas |

UDF legada não é um sinônimo preciso de função PSQL. No Firebird 4+, UDFs foram fortemente desaconselhadas: UdfAccess tem padrão None, e as antigas bibliotecas ib_udf/fbudf deixaram de ser distribuídas. Prefira função interna, função PSQL ou UDR conforme o caso.

UDR significa User-Defined Routine. O mecanismo suporta também procedures e triggers; não se limita a funções escalares. O guia oficial em Pascal explica parâmetros, factories, contexto de conexão e de transação.

A forma abaixo é **metassintaxe; não é um exemplo instalável**:

~~~text
CREATE FUNCTION nome (parametro tipo)
RETURNS tipo
EXTERNAL NAME 'modulo!rotina'
ENGINE UDR;
~~~

A declaração só funciona se módulo, rotina, engine e configuração correspondentes existirem. **Não confirmado neste ambiente:** instalação de biblioteca, ABI, permissões e comportamento de uma UDR específica. Não invente um nome de DLL e trate-o como rotina disponível.

## 5. Escolha e revisão

Para calcular um valor em SELECT, comece com uma expressão SQL ou função interna. Extraia uma função PSQL quando houver uma regra reutilizável. Prefira procedures executáveis para operações com efeitos deliberados; funções chamadas em consultas devem evitar efeitos colaterais.

Não assuma que envolver uma coluna em função mantém acesso por índice. Compare plano e tempo com os dados reais antes de alegar otimização.

**Fontes diretas:** [FUNCTION no Firebird 5](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-function.html), [UDF legada](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-extfunc.html), [notas do Firebird 3](https://firebirdsql.org/file/documentation/release_notes/html/en/3_0/rlsnotes30.html), [guia oficial de UDR](https://firebirdsql.org/file/documentation/html/en/firebirddocs/udr-pascal/udr-pascal.html).

