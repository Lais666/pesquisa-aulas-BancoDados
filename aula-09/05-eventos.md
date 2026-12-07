# Aula 09 — POST_EVENT e notificações assíncronas

**Alvo:** Firebird 5.0. Conferência documental em 07/12/2026; integração com um driver não executada. Fonte F9 em [fontes.md](fontes.md), com apoio F1/F10 para transações e triggers.

## 1. O que POST_EVENT faz

~~~sql
POST_EVENT 'BIBLIOTECA_EMPRESTIMO';
~~~

POST_EVENT registra um nome de evento no mecanismo de eventos. Os clientes que registraram interesse nesse nome são notificados **quando a transação confirma**. O nome pode ser literal, variável ou expressão textual, com limite de **127 bytes**, não necessariamente 127 caracteres. O assinante deve usar o nome exato.

“Assíncrono” descreve a notificação ao cliente: o trigger que chama POST_EVENT ainda executa no fluxo da operação SQL. POST_EVENT não inicia um job SQL em segundo plano.

## 2. Exemplo de produtor

Pré-requisito: EMPRESTIMO no esquema do [caderno](07-exercicios-com-gabarito.md).

~~~sql
SET TERM ^ ;
CREATE OR ALTER TRIGGER TR_A09_EMPRESTIMO_EVENTO
ACTIVE AFTER INSERT OR UPDATE OR DELETE ON EMPRESTIMO POSITION 30
AS
BEGIN
  POST_EVENT 'BIBLIOTECA_EMPRESTIMO';
END^
SET TERM ; ^
COMMIT;
~~~

A escolha de um nome estável permite à interface saber que deve reler a lista de empréstimos. Não é necessário colocar matrícula, nome ou título no nome do evento.

A notificação não leva uma linha NEW/OLD como payload. Para saber o que mudou, a aplicação consulta as tabelas. **Recomendação de projeto:** mantenha dados de negócio em tabelas; use o evento como sinal de atualização.

## 3. Ordem observável

| Etapa | Produtor | Consumidor |
|---|---|---|
| 1 | Nenhuma mudança ainda | Conecta e registra interesse |
| 2 | Inicia alteração em EMPRESTIMO | Aguarda |
| 3 | Trigger chama POST_EVENT | Não deve tratar a alteração como confirmada |
| 4a | COMMIT | Recebe notificação e pode consultar |
| 4b | ROLLBACK em vez de COMMIT | Não há notificação daquela alteração revertida |

O tempo de chegada depende do cliente e da rede; não é um prazo garantido.

## 4. Teste com duas conexões

Na conexão B, use um cliente/driver que documente suporte a eventos e assine `BIBLIOTECA_EMPRESTIMO` **antes** da alteração. Mantenha o listener ativo.

Na conexão A, a preparação do caderno fornece o empréstimo 1:

~~~sql
-- Não modifica a data, mas dispara o trigger de UPDATE por linha.
UPDATE EMPRESTIMO
SET DT_PREVISTA = DT_PREVISTA
WHERE ID = 1;
-- Observe o listener antes do COMMIT.
COMMIT;

-- Segunda rodada:
UPDATE EMPRESTIMO
SET DT_PREVISTA = DT_PREVISTA
WHERE ID = 1;
ROLLBACK;
~~~

Resultados esperados, ainda não observados neste ambiente: a primeira rodada sinaliza após COMMIT; a segunda não sinaliza por essa alteração. Se o cliente tiver autocommit, o intervalo entre UPDATE e confirmação pode ser praticamente invisível.

## 5. Consumidor: contrato a implementar

O algoritmo abaixo é **pseudocódigo**, sem API de driver confirmada:

~~~text
conectar
registrar_interesse("BIBLIOTECA_EMPRESTIMO")
enquanto conectado:
    aguardar_notificacao
    sinalizar_atualizacao_para_o_fluxo_da_aplicacao
    abrir_ou_renovar_transacao_de_leitura
    consultar_emprestimos
    atualizar_interface
ao_reconectar:
    registrar_interesse_novamente
    reler_estado_atual
~~~

**NÃO CONFIRMADO:** nomes de métodos, threads/callbacks, necessidade de rearme, contagem/agregação de notificações e parâmetros de rede de um driver específico. Nenhum driver foi solicitado; por isso não há código Python/Java/Delphi fictício apresentado como pronto.

Recomendação de projeto: o callback deve apenas sinalizar trabalho ao fluxo apropriado. Confirme no driver se a mesma conexão pode ser usada durante o callback.

## 6. Consistência e confiabilidade

Mesmo após o commit do produtor, uma transação SNAPSHOT antiga do consumidor pode continuar vendo o estado anterior. Renove a leitura conforme o isolamento escolhido. “Recebi um evento” e “minha consulta enxerga a versão nova” são problemas diferentes.

POST_EVENT não oferece, por esta instrução, um contrato de fila persistente com payload, confirmação individual e reprocessamento. Não dependa da hipótese “um callback = um empréstimo”. A contagem e o agrupamento devem ser verificados na API escolhida.

Se o sistema precisa recuperar cada alteração após uma desconexão, uma alternativa de projeto é gravar uma tabela de mudanças/outbox na mesma transação e consumi-la por chave/estado. Essa é uma proposta arquitetural, não uma funcionalidade implícita de POST_EVENT.

**Fonte direta:** [POST_EVENT na referência 5](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html#fblangref50-psql-postevent). Veja também [triggers e transações](04-triggers.md).

