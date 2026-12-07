# Aula 08 — Transações e TCL no Firebird 5

Pesquisa em **07/12/2026**, Firebird **5.0**, Dialect **3**. Exemplos para **isql**, já conectado ao banco didático BIBLIOTECA. **[NÃO CONFIRMADO — execução]** Não houve execução em servidor Firebird 5; sintaxe e comportamento descritos foram confrontados com documentação. Tipos e dados reais dependem do [contrato da aula](01-subconsultas.md).

## 1. Unidade de trabalho e MVCC

Uma transação delimita uma unidade lógica: registrar uma operação por completo ou desfazê-la. Outras transações não enxergam suas alterações não confirmadas. A própria transação vê suas próprias alterações.

No MVCC, o Firebird mantém versões de registros. A leitura escolhe uma versão visível segundo o isolamento e o estado das transações. Atualizar um registro pode criar uma versão nova, mantendo versões anteriores necessárias a leitores. Isso permite concorrência entre leitura e escrita em muitos casos; não elimina conflitos entre escritores.

Consequências práticas:

- Um SELECT comum não “reserva” automaticamente a linha para uma alteração futura.
- Duas transações que alteram a mesma linha podem conflitar mesmo modificando colunas diferentes.
- Um snapshot estável não equivale a uma cópia física completa do banco.
- Transações e cursores prolongados podem reter versões necessárias e dificultar a coleta de lixo.
- Não se deve deixar a transação aberta enquanto se espera a pessoa preencher uma tela.

Fontes: [F5 — Transaction Control e F7 — documento técnico do motor](fontes.md). Em particular, F7 descreve a implementação moderna baseada na ordem de commits; não extrapole descrições históricas de cópia da TIP como se fossem o único mecanismo do Firebird 5.

## 2. Sintaxe essencial em DSQL

```sql
COMMIT;
COMMIT WORK;

ROLLBACK;
ROLLBACK WORK;

SAVEPOINT SP_ETAPA;
ROLLBACK TO SAVEPOINT SP_ETAPA;
RELEASE SAVEPOINT SP_ETAPA;
```

WORK é opcional e não cria outro comportamento. SAVEPOINT não é uma transação independente. Os comandos devem ser executados na transação apropriada; o driver pode exigir chamadas de API em vez de SQL.

Na referência, cláusulas como NAME, TRANSACTION nome e USING dbhandles têm contextos específicos de ESQL. Não as transforme em nomes de transação do isql/DSQL. TCL comum não é permitido dentro de procedures, triggers ou EXECUTE BLOCK em PSQL; BEGIN/END delimita bloco procedural, não uma transação cliente. Transações autônomas são outro recurso, fora do roteiro desta aula. Fontes: [F5](fontes.md).

## 3. COMMIT e ROLLBACK

COMMIT confirma o trabalho e encerra a transação normal. As novas versões ficam disponíveis para outras transações **se o isolamento delas permitir**. Uma transação SNAPSHOT antiga pode continuar vendo o estado anterior.

ROLLBACK desfaz o trabalho ainda não confirmado da transação e a encerra. Não desfaz alterações de outras transações nem um COMMIT anterior. O efeito sobre sequências/geradores é diferente: valores consumidos não são recuperados com rollback.

Roteiro isolado:

```sql
-- Conferir antes que existe LIVRO.ID = 1 com PRECO conhecido.
SET TRANSACTION READ WRITE WAIT ISOLATION LEVEL SNAPSHOT;

UPDATE LIVRO
SET PRECO = PRECO + 10
WHERE ID = 1;

SELECT ID, PRECO FROM LIVRO WHERE ID = 1;

ROLLBACK;
```

Depois, consulte em nova transação: o preço deve permanecer como antes. Para confirmar uma mudança, troque o ROLLBACK final por COMMIT. Não execute as duas alternativas como se ambas representassem um mesmo teste. Se houver erro no COMMIT, trate a falha; não anuncie sucesso só porque o UPDATE funcionou. Fonte: [F5 — COMMIT / ROLLBACK](fontes.md).

## 4. SAVEPOINT, ROLLBACK TO e RELEASE

```sql
SET TRANSACTION READ WRITE WAIT ISOLATION LEVEL SNAPSHOT;

UPDATE LIVRO SET PRECO = PRECO + 10 WHERE ID = 1;
SAVEPOINT SP_PRECO;

UPDATE LIVRO SET PRECO = PRECO + 20 WHERE ID = 1;
SAVEPOINT SP_DEPOIS;

ROLLBACK TO SAVEPOINT SP_PRECO;
-- O +20 foi desfeito; o +10 permanece pendente.
-- SP_DEPOIS foi eliminado; SP_PRECO continua válido.

ROLLBACK TO SAVEPOINT SP_PRECO;
-- É permitido voltar novamente ao mesmo ponto.

RELEASE SAVEPOINT SP_PRECO;
-- Remove o marcador, sem confirmar o +10.

ROLLBACK;
-- Desfaz também o +10.
```

Se o preço inicial for 100, a sequência lógica é 110, 130, 110, 110 e finalmente 100. **[HIPÓTESE do exemplo]** ID = 1 existe e seu preço não é NULL.

### Regras exatas

| Operação | Efeito |
|---|---|
| SAVEPOINT S | Cria o ponto na transação atual |
| Repetir SAVEPOINT S | Libera o ponto antigo e cria outro com esse nome |
| ROLLBACK TO SAVEPOINT S | Desfaz alterações posteriores, remove pontos posteriores e conserva S |
| RELEASE SAVEPOINT S | Remove S e, por padrão, os pontos posteriores |
| RELEASE SAVEPOINT S ONLY | Remove apenas S |
| COMMIT / ROLLBACK completo | Encerra a unidade e seus savepoints |

O Firebird também aceita ROLLBACK TO S, sem a palavra SAVEPOINT. Usaremos a forma longa para facilitar leitura.

Rollback parcial libera locks de registros obtidos depois do ponto, mas a documentação alerta que quem **já estava aguardando** pode não ser notificado até o encerramento da transação. Não use rollback parcial como mecanismo de sinalização de concorrência.

SAVEPOINT desfaz mutações transacionais, não ações externas nem o consumo de geradores; variáveis de contexto definidas por RDB$SET_CONTEXT não voltam automaticamente ao valor anterior. RELEASE não confirma nada. Fontes: [F5 — ROLLBACK TO SAVEPOINT / SAVEPOINT / RELEASE SAVEPOINT](fontes.md).

## 5. SET TRANSACTION

Forma didática, subconjunto da gramática oficial:

```text
SET TRANSACTION
  [READ ONLY | READ WRITE]
  [WAIT | NO WAIT]
  [ISOLATION LEVEL]
  {SNAPSHOT | SNAPSHOT TABLE STABILITY |
   READ COMMITTED [RECORD_VERSION | NO RECORD_VERSION | READ CONSISTENCY]}
  [LOCK TIMEOUT segundos]
```

Os colchetes e chaves acima indicam alternativas; não são caracteres literais. A palavra-chave RECORD_VERSION contém sublinhado. READ CONSISTENCY contém espaço. NO WAIT são duas palavras.

```sql
SET TRANSACTION
    READ WRITE
    WAIT
    ISOLATION LEVEL READ COMMITTED READ CONSISTENCY
    LOCK TIMEOUT 5;
```

SET TRANSACTION **inicia** e configura uma transação; não muda retroativamente o isolamento da transação que já executou trabalho. Em uma sessão usada, finalize conscientemente o trabalho anterior antes de iniciar o teste. Não acrescente um ROLLBACK genérico a um script real sem saber o que está pendente.

Se SET TRANSACTION não tiver opções, os padrões documentados são READ WRITE, WAIT e SNAPSHOT. **Drivers podem usar outros padrões**. Não deduza as opções efetivas de uma aplicação só por essa regra do comando SQL.

READ ONLY evita escrita em tabelas persistentes; existem particularidades para tabelas temporárias globais. O modo de acesso não é um nível de isolamento. Fonte: [F5 — SET TRANSACTION](fontes.md).

## 6. Três níveis de isolamento

| Nível | Visão dos dados de outras transações | Efeito principal |
|---|---|---|
| SNAPSHOT | Confirmados antes do início da transação | Visão estável durante a transação |
| SNAPSHOT TABLE STABILITY | Visão estável com proteção mais restritiva nas tabelas envolvidas | Maior bloqueio de concorrência |
| READ COMMITTED | Dados confirmados, com visibilidade que pode avançar entre instruções | Consulta seguinte pode ver commits novos |

Todos veem suas próprias alterações. Nenhum deles oferece leitura suja de alterações não confirmadas de outra transação. Não descreva SNAPSHOT como garantia universal de serialização de regras de negócio: atualizações em linhas diferentes podem permitir anomalias de decisão. Fonte: [F5 — Isolation Level](fontes.md).

### 6.1 SNAPSHOT

```sql
SET TRANSACTION READ WRITE WAIT ISOLATION LEVEL SNAPSHOT;
```

É também chamado concurrency. Repetir SELECT mantém a visão dos commits externos que existiam no início. Um ROLLBACK TO SAVEPOINT não renova o snapshot; COMMIT RETAIN também não o renova.

Atualizar uma linha que outra transação alterou e confirmou depois do seu snapshot pode gerar update conflict. Esperar a concorrente acabar não transforma automaticamente uma versão nova em uma versão gravável nesse snapshot. Para reavaliar a operação, encerre e reinicie a unidade, relendo os dados.

### 6.2 SNAPSHOT TABLE STABILITY

```sql
SET TRANSACTION
    READ WRITE
    NO WAIT
    ISOLATION LEVEL SNAPSHOT TABLE STABILITY;
```

Também chamado consistency. É mais restritivo e usa proteção em nível de tabela, além da visão estável. Não equivale a “bloquear instantaneamente todas as tabelas do banco para todos”. O conflito depende das tabelas usadas, alterações pendentes e reservas.

O manual descreve impedimento de alterações concorrentes em tabelas com alterações pendentes para essa transação. RESERVING permite especificar reservas e modos de acesso; o resultado depende da matriz de compatibilidade. Exemplo documentado de forma de reserva:

```sql
SET TRANSACTION
    READ WRITE WAIT
    ISOLATION LEVEL SNAPSHOT TABLE STABILITY
    RESERVING LIVRO FOR PROTECTED WRITE;
```

Use com critério: reservas amplas podem bloquear operações de outras sessões. **[NÃO CONFIRMADO — laboratório]** A matriz de conflitos dessa reserva não foi reproduzida no servidor do usuário. O roteiro de exercícios usa SNAPSHOT e READ COMMITTED para reduzir dependência de reservas preexistentes. Fonte: [F5 — SNAPSHOT TABLE STABILITY / RESERVING](fontes.md).

## 7. READ COMMITTED e suas variantes

### 7.1 A configuração muda o comportamento

**No Firebird 5, ReadConsistency = 1 é o padrão documentado.** Nessa configuração, pedir RECORD_VERSION ou NO RECORD_VERSION não restaura o comportamento antigo: ambos operam como READ CONSISTENCY.

Para estudar as variantes históricas, é necessário que o administrador configure ReadConsistency = 0 no escopo aplicável de firebird.conf ou databases.conf e abra transações apropriadas. Não alteramos configuração nesta pesquisa.

**[NÃO CONFIRMADO — configuração real]** O valor efetivo do servidor da turma não foi obtido. A tabela seguinte distingue explicitamente os contextos. Fontes: [F5 e F6](fontes.md).

| Opção SQL | Com ReadConsistency = 0 | Com ReadConsistency = 1 |
|---|---|---|
| READ COMMITTED RECORD_VERSION | Busca a versão confirmada mais recente por registro | Comporta-se como READ CONSISTENCY |
| READ COMMITTED NO RECORD_VERSION | Aguarda/falha diante de atualização pendente conforme WAIT/NO WAIT | Comporta-se como READ CONSISTENCY |
| READ COMMITTED READ CONSISTENCY | Snapshot por instrução solicitado explicitamente | Snapshot por instrução |

### 7.2 RECORD_VERSION

```sql
SET TRANSACTION READ ONLY WAIT
    ISOLATION LEVEL READ COMMITTED RECORD_VERSION;
```

No comportamento histórico, a leitura usa versões confirmadas sem esperar apenas porque há uma versão nova não confirmada. WAIT/NO WAIT não altera esse princípio para um SELECT comum; ainda afeta conflitos de escrita e outros bloqueios.

Sem consistência por instrução, um comando longo pode observar partes de mudanças concorrentes confirmadas durante sua execução. A ausência de leitura suja não garante um único instante consistente para todo o comando.

### 7.3 NO RECORD_VERSION

```sql
SET TRANSACTION READ ONLY NO WAIT
    ISOLATION LEVEL READ COMMITTED NO RECORD_VERSION;
```

Com ReadConsistency = 0, encontrar uma atualização pendente não conduz simplesmente à leitura da versão anterior: WAIT aguarda e NO WAIT falha. A escrita também é sujeita aos critérios de conflito do motor; o manual descreve condições envolvendo a ordem dos IDs das transações. Não prometa que aguardar sempre fará o UPDATE dar certo.

Com ReadConsistency = 0 e sem modificador, o manual indica NO RECORD_VERSION como padrão de READ COMMITTED. Isso não deve ser confundido com o padrão de uma API de conexão.

### 7.4 READ CONSISTENCY

```sql
SET TRANSACTION READ WRITE WAIT
    ISOLATION LEVEL READ COMMITTED READ CONSISTENCY;
```

Cada instrução de topo obtém uma visão consistente dos dados confirmados quando ela começa. Chamadas internas, triggers e subconsultas utilizam essa visão. A instrução seguinte pode obter visão mais recente, sem precisar encerrar a transação.

Portanto, SNAPSHOT é estabilidade **da transação**, enquanto READ CONSISTENCY em READ COMMITTED é estabilidade **da instrução**.

#### Reinício automático de instruções

Ao tratar determinados conflitos de atualização, o motor pode desfazer o trabalho da instrução de topo, obter novo snapshot e executá-la outra vez. A documentação aplica o mecanismo a UPDATE, DELETE, SELECT WITH LOCK e MERGE, com ressalvas para cursores posicionados, e informa erro após dez tentativas malsucedidas.

Triggers podem executar novamente. Efeitos não transacionais — como consumo de sequência, variáveis de contexto, ações externas ou transações autônomas — não devem depender da ideia de “o comando executou uma vez”. Isso é especialmente relevante em migrações de versões antigas. Fontes: [F5, F7 e A1](fontes.md).

## 8. WAIT, NO WAIT e LOCK TIMEOUT

```sql
SET TRANSACTION READ WRITE WAIT
    ISOLATION LEVEL SNAPSHOT
    LOCK TIMEOUT 3;
```

WAIT aguarda a resolução do bloqueio aplicável; com timeout, a espera é limitada. Sem limite explícito, não suponha um prazo de resposta da aplicação. O resultado depois da espera depende do isolamento e de a concorrente confirmar ou desfazer.

```sql
SET TRANSACTION READ WRITE NO WAIT
    ISOLATION LEVEL SNAPSHOT;
```

NO WAIT devolve erro imediatamente no conflito aplicável. Isso não torna as outras operações mais rápidas nem elimina conflitos.

**Não combine NO WAIT com LOCK TIMEOUT:** a referência informa incompatibilidade. LOCK TIMEOUT aceita segundos inteiros não negativos; use valores positivos claros nos laboratórios. DeadlockTimeout é configuração do detector de deadlocks, outro mecanismo; não confunda com LOCK TIMEOUT. Fontes: [F5 e F6](fontes.md).

## 9. Laboratório em duas sessões: snapshot e novos commits

Use uma base de laboratório, duas conexões A/B e um livro de ID 1, preço inicial conhecido P. Finalize outras transações antes. Na sessão isql, mantenha cada roteiro na ordem abaixo.

| Passo | Sessão A | Sessão B |
|---:|---|---|
| 1 | SET TRANSACTION READ ONLY WAIT ISOLATION LEVEL SNAPSHOT; | — |
| 2 | SELECT PRECO FROM LIVRO WHERE ID = 1; | — |
| 3 | — | SET TRANSACTION READ WRITE WAIT ISOLATION LEVEL READ COMMITTED READ CONSISTENCY; |
| 4 | — | UPDATE LIVRO SET PRECO = PRECO + 1 WHERE ID = 1; |
| 5 | — | COMMIT; |
| 6 | Repete o SELECT: continua P | — |
| 7 | COMMIT; | — |
| 8 | SET TRANSACTION READ ONLY WAIT ISOLATION LEVEL SNAPSHOT; | — |
| 9 | Repete o SELECT: passa a P + 1 | — |
| 10 | COMMIT; | — |

Repita trocando apenas o isolamento de A por READ COMMITTED READ CONSISTENCY: o SELECT do passo 6 deve ver P + 1. São resultados **esperados por dedução**, não capturas executadas. O experimento confirma uma alteração; restaure o preço inicial conscientemente no final ou descarte a base didática. Fonte: [F5](fontes.md).

## 10. AUTOCOMMIT no isql: três coisas diferentes

### 10.1 AUTODDL é o comando do isql

```sql
SET AUTODDL ON;
SET AUTODDL OFF;
SET;
```

O padrão do isql é AUTODDL ON: confirma DDL automaticamente. Não é um interruptor de autocommit para todo INSERT/UPDATE/DELETE. A opção de linha de comando -n ou -noautocommit corresponde a desligar essa confirmação de DDL.

**SET AUTOCOMMIT ON/OFF não é um comando do isql confirmado pelo manual. Não o use como solução.** A forma documentada para DDL é SET AUTODDL. Fonte: [F8](fontes.md).

### 10.2 AUTO COMMIT é opção SQL de SET TRANSACTION

```sql
SET TRANSACTION READ WRITE WAIT
    ISOLATION LEVEL READ COMMITTED READ CONSISTENCY
    AUTO COMMIT;
```

Há suporte no motor para AUTO COMMIT, duas palavras. O manual define seu efeito como equivalente interno a COMMIT RETAIN depois de cada instrução. Isso preserva contexto e não é a forma geral de autocommit que muitas aplicações esperam. Termine a transação depois do experimento.

Com SNAPSHOT, esse modo não passa a ver commits externos novos; em READ COMMITTED, uso prolongado também pode prejudicar coleta de versões. Fonte: [F5 — AUTO COMMIT](fontes.md).

### 10.3 Autocommit do driver

Um driver pode implementar autocommit como confirmação seguida de nova transação ou segundo sua própria API. O Jaybird/JDBC, por exemplo, deve ser controlado pela API correspondente. **[NÃO CONFIRMADO — cliente]** Nenhum driver da aplicação foi informado; não se afirma aqui qual modo ele usa.

No isql, SET KEEP_TRAN_PARAMS ON conserva os parâmetros do último SET TRANSACTION bem-sucedido para transações implícitas seguintes. Consulte SET para inspecionar a sessão. EXIT confirma pendências e sai; QUIT desfaz pendências e sai. Não use EXIT para sair de um teste que pretendia descartar. Fonte: [F8](fontes.md).

## 11. COMMIT RETAIN

Formas SQL documentadas:

```sql
COMMIT RETAIN;
COMMIT RETAIN SNAPSHOT;
```

RETAIN SNAPSHOT não é um nível de isolamento: é uma forma do encerramento com retenção. As alterações são confirmadas, mas o contexto é preservado. Para SNAPSHOT e SNAPSHOT TABLE STABILITY, a visão de commits de outras transações continua a original.

O nome de API CommitRetaining e a expressão informal “commit retaining” não substituem a sintaxe publicada RETAIN [SNAPSHOT]. Em scripts isql, use as formas acima; não transplante COMMIT WITH RETAIN.

```sql
-- Em sessão de laboratório sem trabalho prévio:
SET TRANSACTION READ WRITE WAIT ISOLATION LEVEL SNAPSHOT;
UPDATE LIVRO SET PRECO = PRECO + 1 WHERE ID = 1;
COMMIT RETAIN;

-- O +1 já está confirmado; ROLLBACK agora não o desfaz.
ROLLBACK;
```

Reter contexto pode ser útil para certos clientes, mas não renova um snapshot antigo nem substitui encerramentos completos. Evite ciclos indefinidos de retenção: versões e recursos podem ficar presos por mais tempo que o necessário. Fontes: [F5 — COMMIT Options, AUTO COMMIT; A1](fontes.md).

## 12. Tratamento de falhas na aplicação

Faça a unidade ser curta e clara: iniciar, ler/revalidar, alterar, confirmar. Em conflito recuperável, desfazer a unidade e recomeçar com nova leitura costuma ser mais correto do que repetir cegamente o último UPDATE em snapshot antigo.

Limite tentativas, use espera controlada e evite repetir efeitos externos sem proteção contra duplicação. A instrução que falha não equivale automaticamente a rollback completo de toda a transação: o Firebird possui savepoints internos. A decisão de confirmar ou desfazer o restante pertence ao fluxo da aplicação.

Não fornecemos código de retry específico porque o driver e a regra de negócio não foram informados. Veja [erros e pegadinhas](04-erros-e-pegadinhas.md) e [exercícios 17–20](05-exercicios-com-gabarito.md). Fontes: [F5 e A2–A3](fontes.md).
