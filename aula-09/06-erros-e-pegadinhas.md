# Aula 09 — Erros e pegadinhas

**Alvo:** Firebird 5.0, Dialect 3. Conferência documental em 07/12/2026. Os exemplos de erro abaixo são diagnósticos didáticos, não logs do servidor. Referências F1–F15 em [fontes.md](fontes.md).

## 1. Terminadores e estrutura

| Erro típico | Correção | Fonte |
|---|---|---|
| isql tenta executar CREATE PROCEDURE antes do END | Trocar terminador externo com SET TERM | F1, F2 |
| Enviar SET TERM pela API | Enviar uma única instrução ao motor | F1, F2 |
| DECLARE VARIABLE no meio do BEGIN | Declarar entre AS e BEGIN | F3 |
| Usar END IF/END WHILE | Encerrar blocos com END | F3 |
| Escrever atribuição com := | Usar = em atribuição PSQL | F3 |
| Trocar todos os ; internos por ^ | Manter ; no PSQL, ^ só no fim externo | F1 |

Não diagnostique somente pelo texto “Token unknown”: verifique primeiro a instrução completa que o cliente efetivamente enviou.

## 2. NULL e cardinalidade

`IF (V = NULL)` não testa ausência. Use `IS NULL`. Para comparar antes/depois, `IS DISTINCT FROM` considera NULL e evita ignorar uma mudança de NULL para valor.

SELECT ... INTO é singleton. Se houver duas linhas, há erro de cardinalidade; se houver zero, as variáveis não recebem valor novo. Inicialize-as e use uma chave única ou ROW_COUNT imediatamente após a leitura. Agregações como COUNT(*) têm outro comportamento: devolvem uma linha mesmo com conjunto de entrada vazio.

Exemplo seguro para leitura opcional:

~~~sql
SET TERM ^ ;
EXECUTE BLOCK
RETURNS (O_NOME TYPE OF COLUMN ALUNO.NOME, O_ENCONTRADO INTEGER)
AS
BEGIN
  O_NOME = NULL;
  SELECT A.NOME FROM ALUNO A
    WHERE A.MATRICULA = 'NAO_EXISTE'
    INTO :O_NOME;
  O_ENCONTRADO = ROW_COUNT;
  SUSPEND;
END^
SET TERM ; ^
~~~

ROW_COUNT precisa ser capturado antes de outra instrução que o atualize. Para percorrer muitas linhas, use FOR SELECT ... INTO ... DO.

## 3. RETURNS, RETURN e SUSPEND

| Elemento | Significado |
|---|---|
| RETURNS (O_TOTAL INTEGER) em procedure | Declara parâmetros de saída |
| RETURNS INTEGER em função | Declara tipo escalar |
| RETURN expressão; | Devolve valor e encerra função |
| SUSPEND; | Produz linha em procedure selecionável/bloco |
| EXIT; | Sai do módulo; não devolve uma expressão |

RETURNS não transforma procedure em selecionável. EXECUTE PROCEDURE numa selecionável termina no primeiro SUSPEND. EXECUTE BLOCK com saídas precisa de SUSPEND mesmo para uma linha.

**Atomicidade:** SUSPEND não é COMMIT. Entretanto operações antes do último SUSPEND não são automaticamente desfeitas por um erro posterior da procedure. Faça rollback da transação para desfazer o conjunto de alterações; evite efeitos colaterais em rotinas de relatório.

## 4. EXCEPTION e WHEN: alcance do tratamento

EXCEPTION nome exige o objeto previamente criado. WHEN ... DO só pode ocorrer no fim de seu bloco. O tratador mais interno aplicável recebe o erro; o fluxo não retorna à próxima instrução do trecho que falhou.

**Ponto documentado que exige cuidado:** a referência 5, §7.8.4, registra que erros de instruções não DML, incluindo EXECUTE PROCEDURE, podem reverter o bloco inteiro, inclusive operações do tratador. Não generalize que “tudo antes do erro fica” ou que “todo log escrito no WHEN sempre permanece”.

Um padrão conservador é dar uma finalidade pequena a cada bloco e relançar erros não resolvidos:

~~~sql
SET TERM ^ ;
EXECUTE BLOCK
AS
  DECLARE VARIABLE V_ESTADO CHAR(5);
BEGIN
  BEGIN
    UPDATE LIVRO SET ESTOQUE = ESTOQUE WHERE ID = 1;
    WHEN ANY DO
    BEGIN
      V_ESTADO = SQLSTATE;
      -- Capturar diagnóstico antes de outras ações, quando necessário.
      EXCEPTION;
    END
  END
END^
SET TERM ; ^
~~~

Esse padrão não oculta a falha nem promete persistir um log. SQLCODE é uma classificação antiga; prefira SQLSTATE ou GDSCODE conforme a necessidade. WHEN GDSCODE recebe nome simbólico; a variável GDSCODE contém código numérico.

Teste dirigido a realizar no Firebird 5: comparar erro de UPDATE por constraint, erro de atribuição e erro propagado por EXECUTE PROCEDURE, cada um dentro de subbloco, observando alterações no banco após tratamento e rollback. **NÃO CONFIRMADO por execução nesta pesquisa:** os resultados concretos desses três cenários.

## 5. Triggers

| Pegadinha | Consequência / solução |
|---|---|
| AFTER entendido como depois do commit | Ainda pode haver rollback; use para auditoria transacional |
| Alterar OLD | OLD é somente leitura |
| Alterar NEW em AFTER | Não permitido |
| Usar NEW no DELETE como registro existente | Não existe versão nova; separar com DELETING |
| Usar OLD no INSERT como registro existente | Não existe versão anterior; separar com INSERTING |
| Duas triggers com POSITION igual | Ordem entre elas não definida |
| UPDATE na própria tabela dentro de trigger | Pode disparar novas execuções; para normalizar use atribuição em BEFORE |
| Transação autônoma em ON TRANSACTION COMMIT | Pode causar recursão infinita |
| Erro em ON CONNECT | Pode impedir conexão |
| Alterar BEFORE/AFTER de trigger DDL com ALTER | A fase DDL não pode ser alterada |

Auditoria normal acompanha rollback; para preservar tentativas falhas, é necessário projeto específico. Conta de banco compartilhada não identifica automaticamente o usuário humano.

## 6. Estoque e concorrência

Este algoritmo é insuficiente sob concorrência:

~~~text
ler estoque
se estoque > 0:
    atualizar estoque para valor_lido - 1
~~~

Duas transações podem ler o mesmo saldo. Prefira UPDATE condicionado que debita o valor atual e confira ROW_COUNT imediatamente. Ainda trate conflitos de lock/update no cliente. Nunca use MAX(ID)+1 como gerador de identificadores concorrentes; use IDENTITY/sequence.

O esquema do usuário não determina sozinho se ESTOQUE significa total físico ou saldo disponível. **Convenção desta aula:** saldo disponível. A carga histórica já reflete os empréstimos abertos. Se a aplicação adotar outra semântica, as rotinas de débito precisam mudar.

Não debite tanto na procedure quanto na trigger de INSERT do empréstimo: isso desconta duas vezes. No gabarito, o débito é responsabilidade da procedure do exercício 18; triggers de eventos só notificam.

## 7. Functions e extensões

- DETERMINISTIC é promessa do autor; não garante validação da pureza nem cache global por parâmetros.
- Função PSQL usa CREATE FUNCTION; UDF antiga usa DECLARE EXTERNAL FUNCTION.
- UDR depende de engine/módulo instalado. Declarar EXTERNAL NAME não instala uma biblioteca.
- Funções internas devem ser consideradas antes de migrar uma UDF antiga.
- Erros numéricos podem resultar de precisão/escala: escolha tipos e arredondamento deliberadamente.

## 8. Eventos

POST_EVENT só notifica após commit; ROLLBACK descarta o evento daquela alteração. Nome diferente não é a mesma assinatura. O limite é 127 bytes. Listener deve estar registrado; a instrução não fornece replay durável.

Depois da notificação, uma leitura SNAPSHOT antiga pode continuar mostrando dados antigos. Reabra a transação de leitura conforme sua estratégia.

**NÃO CONFIRMADO:** entrega, agrupamento, threads e requisitos de rede para um driver não escolhido. O [capítulo de eventos](05-eventos.md) identifica explicitamente o pseudocódigo.

## 9. Roteiro de diagnóstico

1. Confirmar versão do servidor e SQL Dialect; não confundir versão do cliente com servidor.
2. Confirmar o esquema: nesta aula são ANO, PRECO, MATRICULA e DT_*.
3. Reproduzir uma instrução mínima, anotando parâmetros e transação.
4. Ler SQLSTATE/GDSCODE e a cadeia de mensagens; não reduzir tudo a SQLCODE.
5. Conferir permissões e dependências dos objetos.
6. Testar NULL, zero linhas, várias linhas, rollback e disputa em duas conexões.
7. Separar “sintaxe conferida no manual” de “execução observada no ambiente”.

A [lista de fontes](fontes.md) registra o que foi verificado e o que permanece sem confirmação.

