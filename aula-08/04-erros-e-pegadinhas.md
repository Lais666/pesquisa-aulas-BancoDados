# Aula 08 — Erros e pegadinhas

Firebird **5.0**, Dialect **3**; pesquisa em **07/12/2026**. Fontes em [fontes.md](fontes.md). **[NÃO CONFIRMADO — execução]** Resultados abaixo são deduções documentais e exemplos autorais, sem reprodução em servidor Firebird 5. O esquema é o definido em [01](01-subconsultas.md).

## 1. NOT IN com NULL

Considere EDITORA.ID e esta subconsulta:

```sql
SELECT e.ID, e.NOME
FROM EDITORA e
WHERE e.ID NOT IN (SELECT l.EDITORA_ID FROM LIVRO l);
```

Se LIVRO tiver algum EDITORA_ID NULL, uma editora sem correspondência não terá um teste TRUE: o resultado pode ser UNKNOWN, descartado pelo WHERE. Isso pode fazer a consulta retornar zero linhas mesmo havendo editoras sem livros.

Exemplo lógico: 3 NOT IN (1, 2, NULL) equivale a 3 <> 1 AND 3 <> 2 AND 3 <> NULL. Os dois primeiros termos são TRUE; o último é UNKNOWN. TRUE AND UNKNOWN é UNKNOWN, não TRUE.

### Correção por existência

```sql
SELECT e.ID, e.NOME
FROM EDITORA e
WHERE NOT EXISTS (
    SELECT 1 FROM LIVRO l WHERE l.EDITORA_ID = e.ID
)
ORDER BY e.ID;
```

### Correção filtrando NULL no conjunto

```sql
SELECT e.ID, e.NOME
FROM EDITORA e
WHERE e.ID NOT IN (
    SELECT l.EDITORA_ID
    FROM LIVRO l
    WHERE l.EDITORA_ID IS NOT NULL
)
ORDER BY e.ID;
```

Para o ID externo não NULL, ambas atendem à pergunta. Para uma expressão externa que possa ser NULL, não são equivalentes em todos os casos: NOT EXISTS com igualdade pode incluir a linha externa NULL, enquanto NOT IN contra conjunto não vazio produz UNKNOWN. Decida se NULL deve ser incluído, excluído ou comparado por IS NOT DISTINCT FROM.

**Conjunto vazio:** NOT IN de uma subconsulta vazia é TRUE; IN é FALSE. Não confunda com IN (), lista literal vazia, que não é a forma de sintaxe mostrada aqui. Fontes: [F2 e F9](fontes.md).

## 2. Comparações com NULL e quantificadores

| Expressão lógica | Resultado esperado |
|---|---|
| NULL = NULL | UNKNOWN |
| NULL IS NULL | TRUE |
| 10 > ANY de {5, NULL} | TRUE |
| 10 > ALL de {5, NULL} | UNKNOWN |
| 10 > ALL de {20, NULL} | FALSE |
| 10 <> ANY de {10, 20} | TRUE |
| 10 NOT IN {10, 20} | FALSE |
| 10 > ALL de conjunto vazio | TRUE |
| 10 > MAX de entrada vazia | UNKNOWN, pois MAX retorna NULL |

As chaves acima descrevem conjuntos na explicação, não são sintaxe SQL copiável. SOME equivale a ANY. Trocar ANY por ALL, ou ALL por MAX, muda a pergunta. Filtrar NULL altera a regra de negócio; não é um passo obrigatório em toda comparação.

Use IS NULL, não = NULL. Use IS NOT DISTINCT FROM quando a igualdade deve tratar dois NULL como equivalentes. Fontes: [F2, F9 e F11](fontes.md).

## 3. “multiple rows in singleton select”

Problema: uma expressão escalar tenta receber várias linhas.

```sql
-- ERRO INTENCIONAL se houver vários livros da editora 1:
SELECT
    (SELECT l.PRECO FROM LIVRO l WHERE l.EDITORA_ID = 1) AS PRECO
FROM RDB$DATABASE;
```

Diagnóstico: execute a subconsulta isoladamente e observe sua cardinalidade. Se a pergunta pede um conjunto, use IN/ANY/ALL/EXISTS; se pede um resumo, use agregado; se pede uma entidade, filtre por uma chave.

Não aplique FIRST 1 ao acaso. Se o requisito é “o livro mais recente”, ordene por ANO e desempate por ID. Uma subconsulta escalar sem linhas resulta em NULL; isso é diferente do erro de várias linhas.

**Firebird 5:** não generalize que todo DML com RETURNING só admite uma linha. Em DSQL, há suporte a múltiplas linhas em operações documentadas, incluindo INSERT ... SELECT ... RETURNING; PSQL com RETURNING ... INTO continua sujeito à cardinalidade singleton. O contexto importa. Fontes: [F1, F10 e F12](fontes.md).

## 4. Correlação ausente ou alias errado

```sql
-- LOGICAMENTE ERRADO para "alunos com empréstimo em aberto":
SELECT a.MATRICULA, a.NOME
FROM ALUNO a
WHERE EXISTS (
    SELECT 1 FROM EMPRESTIMO em WHERE em.DATA_DEV IS NULL
);
```

Se qualquer empréstimo estiver em aberto, todos os alunos passam. Falta a correlação:

```sql
SELECT a.MATRICULA, a.NOME
FROM ALUNO a
WHERE EXISTS (
    SELECT 1 FROM EMPRESTIMO em
    WHERE em.MATRICULA = a.MATRICULA
      AND em.DATA_DEV IS NULL
);
```

A armadilha em.MATRICULA = em.MATRICULA não correlaciona nada. Qualifique as colunas e use aliases diferentes por escopo. Um alias interno pode esconder um externo com o mesmo nome. Fonte: [F1 e F2](fontes.md).

## 5. Derivada, CTE e recursão

- Derivada no FROM deve expor nomes de colunas; nomeie agregados com AS.
- Referência a fonte irmã anterior exige LATERAL; não basta colocar parênteses.
- WITH não é uma instrução independente: o SELECT consumidor faz parte dela.
- CTE não persiste depois do ponto e vírgula nem promete materialização.
- Não aninhe preâmbulo WITH dentro da definição de outra CTE no Firebird.
- No membro recursivo, use UNION ALL, uma autorreferência no FROM e condição de parada.
- Não use agregações nem a referência recursiva em outer join.
- A profundidade máxima documentada é 1024, e tipos devem ser compatíveis.

Um caminho textual ancorado com string curta pode ficar sem largura para os passos seguintes; use CAST com tamanho adequado. Se o esquema não contém pai/filho, não invente LIVRO.PAI_ID para ensinar recursão: a sequência de anos em [01](01-subconsultas.md) usa apenas o contrato disponível. Fonte: [F3](fontes.md).

## 6. View que deixa a linha desaparecer

Sem WITH CHECK OPTION, alterar o campo usado no WHERE pode remover a linha do resultado da view sem removê-la da tabela.

Com CHECK OPTION, a mudança incompatível deve falhar, **se uma linha tiver sido atingida**. UPDATE com zero linhas não comprova validação. Execute SELECT na view antes de testar.

Outras falhas comuns:

| Situação | Diagnóstico ou correção |
|---|---|
| CREATE VIEW já existente | Use CREATE OR ALTER se a intenção for manter o objeto |
| JOIN ou agregação e tentativa de DML | Não é view automaticamente atualizável |
| CHECK OPTION sem WHERE | Não atende à regra documentada |
| Subconsulta com CHECK OPTION | Restrição expressa no catálogo de erros |
| INSERT omite campo da view com CHECK OPTION | Pode encaminhar NULL e impedir default da base |
| Trigger da view definido | Não presuma encaminhamento automático para a tabela |
| Ordem esperada da view | Ordene no SELECT consumidor |

WITH CHECK OPTION não substitui as constraints da tabela nem impede escrita direta por quem tem esse privilégio. Fontes: [F4 e F10](fontes.md).

## 7. “deadlock” nem sempre significa ciclo de espera

Distinga três situações:

1. **Update conflict:** outra transação alterou o registro de maneira incompatível com a gravação atual.
2. **Lock conflict/timeout:** a transação não espera, ou esperou além do limite.
3. **Deadlock por ciclo:** A segura recurso que B precisa, e B segura recurso que A precisa.

Uma cadeia de mensagens pode conter “deadlock” mesmo sem ciclo. Registre a cadeia completa de status, SQLSTATE/GDSCODE, transação, isolamento e instrução; não classifique a falha pela primeira palavra da interface.

Os artigos [A2 e A3](fontes.md) mostram essa ambiguidade e o uso de trace para localizar os escritores envolvidos. São textos de 2019: úteis para diagnóstico e exemplos históricos, mas suas regras de READ COMMITTED não substituem o Firebird 5 com READ CONSISTENCY.

## 8. Reprodução de conflito simples

Em duas sessões de uma base de laboratório, com LIVRO.ID = 1 existente e PRECO conhecido:

```sql
-- Sessão A:
SET TRANSACTION READ WRITE WAIT ISOLATION LEVEL SNAPSHOT;
UPDATE LIVRO SET PRECO = PRECO + 1 WHERE ID = 1;
-- NÃO encerrar ainda.
```

```sql
-- Sessão B, depois do UPDATE de A:
SET TRANSACTION READ WRITE NO WAIT ISOLATION LEVEL SNAPSHOT;
UPDATE LIVRO SET PRECO = PRECO + 2 WHERE ID = 1;
-- Esperado: conflito imediato, pois A ainda detém a escrita.
ROLLBACK;
```

```sql
-- Sessão A:
ROLLBACK;
```

O roteiro não precisa de um ciclo. Se B usar WAIT, poderá aguardar; use LOCK TIMEOUT positivo para limitar um laboratório. Se A confirmar, SNAPSHOT de B não passa a enxergar automaticamente a mudança e pode continuar sem poder atualizá-la. Se A desfizer, a escrita de B pode prosseguir.

**[NÃO CONFIRMADO — mensagem literal]** A cadeia exata apresentada depende do cliente e do caminho do conflito; não foi capturado um log local. Regras do comportamento: [F5](fontes.md).

## 9. Reprodução de ciclo de espera

Use duas linhas, IDs 1 e 2, e duas sessões com SNAPSHOT e WAIT. Configure LOCK TIMEOUT 30 para limitar a espera; o detector pode agir antes.

| Passo | A | B |
|---:|---|---|
| 1 | Inicia transação | Inicia transação |
| 2 | UPDATE LIVRO SET PRECO = PRECO + 1 WHERE ID = 1; | — |
| 3 | — | UPDATE LIVRO SET PRECO = PRECO + 1 WHERE ID = 2; |
| 4 | UPDATE LIVRO SET PRECO = PRECO + 1 WHERE ID = 2; fica aguardando | — |
| 5 | A ainda aguardando | UPDATE LIVRO SET PRECO = PRECO + 1 WHERE ID = 1; |
| 6 | Uma operação recebe erro e permite desfazer a unidade | Desfazer a outra unidade também |

Execute ROLLBACK nas duas sessões para restaurar o estado, tratando primeiro a sessão que recebeu o erro. Não dependa de qual será escolhida, nem de um prazo exato sem observar a configuração. Não se afirma que o motor sempre desfaça automaticamente **toda** a transação vítima.

Mitigação: adquirir recursos em ordem consistente, encurtar transações, criar índices adequados aos acessos e reavaliar a unidade após falha. WAIT sozinho não resolve ciclos. Fontes: [F5, F6 e A2](fontes.md).

## 10. Erro de uma instrução não desfaz necessariamente tudo

A transação pode conter trabalho válido anterior a uma instrução que falhou. Savepoints internos suportam atomicidade de instruções. Não capture erro e execute COMMIT indiscriminadamente: poderia confirmar a parte anterior de uma operação que deveria ser indivisível.

Escolha um fluxo explícito: rollback integral da unidade, ou rollback a savepoint se a falha parcial for prevista pelo requisito. Em PSQL, há tratamento de exceções e savepoints internos; não insira COMMIT ou ROLLBACK cliente no corpo do bloco. Fonte: [F5 — Internal Savepoints / Savepoints and PSQL](fontes.md).

## 11. ROLLBACK não é “voltar no tempo”

| Expectativa equivocada | Regra |
|---|---|
| Desfazer COMMIT anterior | Não pode |
| Desfazer COMMIT RETAIN anterior | Também não pode |
| RELEASE SAVEPOINT confirma | Apenas remove marcador |
| ROLLBACK TO renova snapshot | Não renova |
| Gerador volta ao número anterior | Consumo de sequência não é revertido |
| Chamada externa é desfeita | Só se houver mecanismo transacional próprio |
| Erro de FK sempre destrói a transação inteira | Não generalizar; trate a instrução e o contexto |

Lacunas em IDs gerados não provam perda de linhas. Fontes: [F5 e F13](fontes.md).

## 12. Autocommit, isql e sessão

SET AUTODDL OFF controla DDL, não um autocommit geral de DML. SET TRANSACTION ... AUTO COMMIT é outra coisa, implementada como retenção após as instruções. O autocommit de uma biblioteca cliente depende da API.

Para sair do isql: EXIT confirma; QUIT desfaz pendências. Verifique o destino antes de sair. SET TRANSACTION não é incluído na ajuda dos SET específicos porque é SQL do Firebird. SET KEEP_TRAN_PARAMS pode reaproveitar opções nas transações implícitas seguintes.

**[NÃO CONFIRMADO]** SET AUTOCOMMIT ON/OFF como comando do isql não está sustentado pelo manual consultado; não é apresentado como sintaxe válida. Fontes: [F5 e F8](fontes.md).

## 13. “Verificar disponibilidade e inserir” tem corrida

Dois clientes podem executar NOT EXISTS para empréstimos abertos e ambos obter TRUE antes de inserir. Sob MVCC, essa consulta não garante exclusividade de uma regra de negócio.

A regra “um empréstimo em aberto por livro” pode ser protegida, se for o modelo desejado, por índice único parcial no Firebird 5:

```sql
-- Proposta opcional de esquema; NÃO foi aplicada ao banco do usuário.
CREATE UNIQUE INDEX UX_EMPRESTIMO_ABERTO
ON EMPRESTIMO (LIVRO_ID)
WHERE DATA_DEV IS NULL;
```

Isso exige LIVRO_ID apropriado, dados existentes sem duplicidade e revisão das regras. Não se afirmou que essa constraint já existe no contrato. Ela também não modela vários exemplares físicos de uma mesma edição; nesse caso, o empréstimo precisa identificar o exemplar. Fonte: [F14 — Partial Indexes / UNIQUE](fontes.md).

## 14. Desempenho não se confirma por estilo de SQL

“EXISTS sempre é mais rápido”, “CTE sempre materializa” e “READ COMMITTED nunca bloqueia” são generalizações inadequadas. Identifique cardinalidade, plano, índices e isolamento efetivo.

No isql, SET PLAN ON e SET STATS ON ajudam a observar acesso e custo. Compare consultas semanticamente equivalentes e o mesmo estado de dados. **[NÃO CONFIRMADO — desempenho]** Nenhum benchmark foi realizado; não há promessa de ganho percentual. Fontes: [F3 e F8](fontes.md).

Prática: [20 exercícios com gabarito](05-exercicios-com-gabarito.md).
