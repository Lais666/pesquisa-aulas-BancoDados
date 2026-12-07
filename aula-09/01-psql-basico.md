# Aula 09 — PSQL básico no Firebird 5

**Alvo:** Firebird 5.0, SQL Dialect 3. **Conferência:** documental, em 07/12/2026. Os exemplos são autorais; execução no servidor não foi confirmada. Fontes F1–F4 e F9 em [fontes.md](fontes.md).

## 1. Para que serve PSQL

PSQL acrescenta variáveis, decisões, laços e tratamento de erros ao SQL. Seu código pode estar em procedures, funções, triggers e blocos anônimos. Uma consulta que já resolve o problema com JOIN ou agregação costuma ser mais simples que percorrer registros manualmente. Nesta aula usamos laços também para aprender a linguagem.

Todos os exemplos com tabelas seguem o esquema **desta solicitação**. A preparação reproduzível está em [07-exercicios-com-gabarito.md](07-exercicios-com-gabarito.md). Ela difere do esquema da aula 04 deste repositório.

## 2. SET TERM no isql

`SET TERM` pertence ao cliente **isql**, não à linguagem enviada ao motor:

~~~text
SET TERM novo_terminador terminador_atual
~~~

Exemplo completo, executável no editor de scripts do isql:

~~~sql
SET TERM ^ ;

EXECUTE BLOCK RETURNS (MENSAGEM VARCHAR(40))
AS
BEGIN
  MENSAGEM = 'Ola, PSQL';
  SUSPEND;
END^

SET TERM ; ^
~~~

O primeiro comando termina com `;`; o último termina com `^`. Os comandos internos continuam usando `;`. O bloco `BEGIN ... END` não ganha ponto e vírgula próprio: o `^` depois do último END encerra a instrução no cliente.

Em uma API, envie apenas `EXECUTE BLOCK ... END` como uma instrução. Não envie `SET TERM` nem o delimitador `^`. Ferramentas gráficas podem interpretar scripts de outra maneira: **não confirmado para uma ferramenta não especificada**. Consulte sua opção “executar script”.

## 3. BEGIN/END, declarações e atribuição

~~~sql
SET TERM ^ ;
EXECUTE BLOCK RETURNS (TOTAL INTEGER)
AS
  DECLARE VARIABLE V_A INTEGER = 2;
  DECLARE VARIABLE V_B INTEGER DEFAULT 3;
  DECLARE VARIABLE V_TITULO TYPE OF COLUMN LIVRO.TITULO;
BEGIN
  TOTAL = V_A + V_B;
  BEGIN
    TOTAL = TOTAL * 2;
  END
  SUSPEND;
END^
SET TERM ; ^
~~~

Resultado esperado por cálculo: `TOTAL = 10`.

- Declare variáveis depois de `AS`, antes do primeiro `BEGIN`; uma declaração por variável.
- Sem inicialização, a variável começa como NULL. Inicialização declarativa aceita literal ou variável de contexto; faça cálculos em uma atribuição no corpo.
- `TYPE OF COLUMN` acompanha tipo, conjunto de caracteres e collation da coluna, sem herdar suas constraints/default.
- Atribuição usa `=`, não `:=`. Dentro de SQL, use `:V_VARIAVEL`; em atribuições e condições PSQL, use o nome diretamente. Aliases das tabelas evitam ambiguidades.

## 4. IF/THEN/ELSE

~~~sql
SET TERM ^ ;
EXECUTE BLOCK RETURNS (SITUACAO VARCHAR(20))
AS
  DECLARE VARIABLE V_ESTOQUE INTEGER = 0;
BEGIN
  IF (V_ESTOQUE IS NULL) THEN
    SITUACAO = 'NAO INFORMADO';
  ELSE IF (V_ESTOQUE > 0) THEN
    SITUACAO = 'DISPONIVEL';
  ELSE
    SITUACAO = 'ESGOTADO';
  SUSPEND;
END^
SET TERM ; ^
~~~

Para várias ações em um ramo, use BEGIN/END. Não escreva `END IF`. Uma condição NULL não é verdadeira: teste `IS NULL` quando essa situação for relevante. O ELSE corresponde ao IF sem ELSE mais próximo; blocos explícitos tornam a intenção clara.

## 5. WHILE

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

Resultado esperado: pares (1,1), (2,4), (3,9), (4,16), (5,25). A condição é avaliada antes de cada repetição: pode haver zero iterações. Um incremento esquecido pode impedir a conclusão do bloco.

## 6. FOR SELECT ... INTO ... DO

~~~sql
SET TERM ^ ;
EXECUTE BLOCK
RETURNS (
  O_ID TYPE OF COLUMN LIVRO.ID,
  O_TITULO TYPE OF COLUMN LIVRO.TITULO,
  O_VALOR NUMERIC(18,2)
)
AS
  DECLARE VARIABLE V_PRECO TYPE OF COLUMN LIVRO.PRECO;
  DECLARE VARIABLE V_ESTOQUE TYPE OF COLUMN LIVRO.ESTOQUE;
BEGIN
  FOR SELECT L.ID, L.TITULO, L.PRECO, L.ESTOQUE
      FROM LIVRO L
      ORDER BY L.ID
      INTO :O_ID, :O_TITULO, :V_PRECO, :V_ESTOQUE
  DO
  BEGIN
    O_VALOR = COALESCE(V_PRECO, 0) * COALESCE(V_ESTOQUE, 0);
    SUSPEND;
  END
END^
SET TERM ; ^
~~~

INTO recebe, na mesma ordem, as colunas da consulta. O corpo roda uma vez por linha; conjunto vazio produz zero iterações. Não altere dentro do laço as variáveis usadas para filtrar a própria consulta: isso dificulta prever o conjunto percorrido.

Contraste com leitura de no máximo uma linha:

~~~sql
SET TERM ^ ;
EXECUTE BLOCK RETURNS (O_NOME TYPE OF COLUMN ALUNO.NOME)
AS
BEGIN
  O_NOME = NULL;
  SELECT A.NOME FROM ALUNO A
    WHERE A.MATRICULA = 'A001'
    INTO :O_NOME;
  SUSPEND;
END^
SET TERM ; ^
~~~

Mais de uma linha em SELECT ... INTO provoca erro. Zero linhas não atribui um novo valor à variável; inicializá-la evita reutilizar um valor anterior.

## 7. SUSPEND e EXECUTE BLOCK

`SUSPEND;` entrega os parâmetros de saída como uma linha e permite continuar no próximo fetch. Não confirma a transação. Em bloco anônimo com saídas, sem SUSPEND nenhuma linha é entregue. Em procedures, sua presença define uma procedure selecionável; veja [02-procedures.md](02-procedures.md).

`EXECUTE BLOCK` executa PSQL sem criar uma rotina persistente. Pode apenas alterar dados ou devolver um conjunto:

~~~text
EXECUTE BLOCK [(parametro tipo = ?, ...)]
[RETURNS (saida tipo, ...)]
AS
  [declaracoes]
BEGIN
  comandos
END
~~~

A entrada `= ?` exige preparação e binding pela aplicação; **o isql não fornece esse binding**. Não substitua o placeholder por `= 10` no cabeçalho. Para estudar no isql, declare uma variável local inicializada.

## 8. EXCEPTION e WHEN ... DO

Primeiro crie o objeto de exceção; depois use-o no PSQL:

~~~sql
CREATE OR ALTER EXCEPTION EX_A09_VALOR
  'Valor invalido: @1';
COMMIT;

SET TERM ^ ;
EXECUTE BLOCK RETURNS (STATUS VARCHAR(80))
AS
  DECLARE VARIABLE V_PRECO NUMERIC(10,2) = -5;
BEGIN
  BEGIN
    IF (V_PRECO IS NULL OR V_PRECO < 0) THEN
      EXCEPTION EX_A09_VALOR USING (V_PRECO);
    STATUS = 'VALIDO';
    WHEN EXCEPTION EX_A09_VALOR DO
      STATUS = 'REJEITADO';
  END
  SUSPEND;
END^
SET TERM ; ^
~~~

A validação e o retorno estão em blocos diferentes para deixar explícito onde o fluxo continua. Resultado esperado: REJEITADO.

Formas de seleção do tratador:

~~~text
WHEN EXCEPTION nome DO comando
WHEN GDSCODE nome_simbolico DO comando
WHEN SQLSTATE 'xxxxx' DO comando
WHEN SQLCODE numero DO comando
WHEN ANY DO comando
~~~

Os tratadores ficam **no fim do bloco**, antes de END. Não se retoma na instrução seguinte à que falhou, dentro daquele bloco. `EXCEPTION;` dentro do tratador relança o erro original. Evite WHEN ANY vazio: transforma falhas em aparente sucesso.

O alcance do rollback depende da origem do erro e dos blocos. A referência registra uma limitação importante para erros de instruções não DML e EXECUTE PROCEDURE; detalhes e teste dirigido estão em [06-erros-e-pegadinhas.md](06-erros-e-pegadinhas.md).

## 9. Transação e prática

BEGIN/END agrupa comandos; não abre uma nova transação. Não coloque COMMIT, ROLLBACK ou SET TRANSACTION no corpo PSQL. A aplicação controla a transação externa. A transação autônoma é um recurso específico, não usado nos exercícios de estoque desta aula.

**Prática:** execute os exercícios 1–6 e 15 do [caderno](07-exercicios-com-gabarito.md). Observe tanto os valores devolvidos quanto o que muda ao remover SUSPEND.

**Fontes diretas:** [estrutura e SET TERM](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-psql.html), [comandos PSQL](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-psql-coding.html), [EXECUTE BLOCK](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml-execblock.html), [exceções](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-psql-handleexceptions.html).

