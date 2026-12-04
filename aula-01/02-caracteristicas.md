# Características de um SGBD e sua aplicação no Firebird

SENAI — Desenvolvimento de Sistemas. Consulta: 04/12/2026. Exemplos autorais; SQL direcionado ao Firebird 5, Dialect 3.

## 1. ACID

Uma transação reúne operações que representam uma unidade de trabalho. Considere transferir R$ 100 entre duas contas:

| Propriedade | Significado | Aplicação ao exemplo |
|---|---|---|
| Atomicidade | O conjunto confirma ou é desfeito | Não confirmar somente o débito |
| Consistência | Regras declaradas e invariantes devem ser preservadas | Valores e referências precisam continuar válidos |
| Isolamento | Controla a interferência entre transações simultâneas | Outra sessão não deve usar uma alteração ainda não confirmada |
| Durabilidade | Uma confirmação deve persistir após falhas cobertas pelo sistema | O valor confirmado precisa sobreviver ao reinício |

COMMIT confirma; ROLLBACK desfaz alterações pendentes. ACID depende também da correta delimitação da transação pela aplicação. O SGBD não deduz sozinho todas as regras comerciais. [F33 — PostgreSQL — transações, apoio conceitual](https://www.postgresql.org/docs/15/tutorial-transactions.html); [F14 — Controle de transações](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-transacs.html)

Exemplo autoral, após criar CONTA(id INTEGER PRIMARY KEY, saldo NUMERIC(12,2) NOT NULL CHECK (saldo >= 0)) e cadastrar as contas 1 e 2:

~~~sql
SET AUTODDL OFF;
COMMIT;
SET TRANSACTION READ WRITE WAIT ISOLATION LEVEL SNAPSHOT;
UPDATE conta SET saldo = saldo - 100.00 WHERE id = 1;
UPDATE conta SET saldo = saldo + 100.00 WHERE id = 2;
COMMIT;
~~~

Em uma aplicação, confirmar somente se ambas as operações atingirem exatamente uma linha e todas as validações passarem. Se ocorrer erro, executar ROLLBACK. O roteiro presume saldo suficiente e contas existentes; executar comandos isoladamente sem tratar erros não implementa uma transferência segura.

## 2. Concorrência

Firebird usa MVCC: mantém versões para que cada transação leia dados compatíveis com seu isolamento. SNAPSHOT e READ COMMITTED têm regras de visibilidade diferentes. Duas escritas sobre o mesmo registro podem esperar ou falhar; WAIT/NO WAIT e timeouts influenciam o comportamento. A aplicação deve tratar conflitos e repetir a transação inteira quando adequado. Transações longas podem reter versões antigas. [F14 — Controle de transações](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-transacs.html); [F21 — Ann Harrison — A not-so-very technical discussion of MVCC](https://firebirdsql.org/file/documentation/papers_presentations/Multi_version_concurrency_control.pdf)

Prática em duas sessões: confirme um aluno; abra uma transação SNAPSHOT em A e consulte; altere e confirme o aluno em B; consulte novamente em A. Encerre A e abra nova transação para observar o valor atualizado. Comece com COMMIT para não reaproveitar transações anteriores.

## 3. Integridade

| Mecanismo | Regra de exemplo |
|---|---|
| PRIMARY KEY | Cada aluno tem identificador único e não nulo |
| FOREIGN KEY | Uma matrícula referencia aluno existente |
| UNIQUE | Um código institucional não se repete |
| NOT NULL | Nome deve ser informado |
| CHECK | Carga horária deve ser positiva |
| Tipo de dados | Uma data deve ser representável como DATE |

Essas restrições ficam no banco e protegem diferentes aplicações que o acessam. Uma CHECK não substitui NOT NULL: uma expressão desconhecida por causa de NULL pode passar na verificação. Triggers podem implementar regras adicionais, mas aumentam a complexidade de manutenção. [F16 — Tabelas e restrições](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html)

## 4. Segurança

Autenticação responde quem se conecta; autorização define o que essa identidade pode fazer. Firebird fornece usuários, papéis e privilégios SQL. Prefira usuários próprios para aplicações e concessões mínimas; reserve SYSDBA para administração. [F15 — Segurança](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security.html)

Exemplo, conectado como administrador em um banco de laboratório que já contém ALUNO:

~~~sql
CREATE USER consulta PASSWORD 'Troque_Esta_Senha_42';
CREATE ROLE leitor;
GRANT SELECT ON aluno TO leitor;
GRANT leitor TO USER consulta;
COMMIT;
~~~

Conecte como consulta e selecione o papel leitor. Não reutilize a senha de exemplo. Proteja também arquivos, cópias de segurança e acesso à rede: privilégios SQL não substituem permissões do Windows. Na aplicação, use parâmetros para valores recebidos do usuário, evitando concatená-los ao SQL.

## 5. Independência de dados

Independência física permite modificar aspectos de armazenamento sem reescrever a lógica de negócio; criar um índice é um exemplo. Independência lógica busca reduzir o impacto das mudanças no esquema sobre consumidores; uma view pode manter uma interface estável. Isso é uma meta arquitetural, não garantia de que qualquer alteração será transparente. Renomear ou remover coluna usada pelo programa pode quebrá-lo. [F01 — Database — Wikipedia](https://en.wikipedia.org/wiki/Database); [F16 — Tabelas e restrições](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html)

## 6. Backup e recuperação

Gbak produz backup lógico; nbackup trabalha com páginas e permite níveis incrementais. Não copie um arquivo .fdb em uso como se fosse um documento comum. Uma cópia física exige procedimento consistente, como o modo de backup apropriado. Testar restauração é parte do processo. [F17 — gbak](https://firebirdsql.org/file/documentation/html/en/firebirddocs/gbak/firebird-gbak.html); [F18 — nbackup](https://firebirdsql.org/file/documentation/html/en/firebirddocs/nbackup/firebird-nbackup.html)

Defina com o negócio quanto dado pode ser perdido (RPO) e quanto tempo a recuperação pode levar (RTO). Mantenha cópias protegidas fora do equipamento principal, retenção e registro das restaurações de teste. Replicação não substitui automaticamente backup: uma exclusão indevida também pode ser propagada.

Durabilidade também exige armazenamento confiável. Verifique a configuração de escrita síncrona/Forced Writes e não a desative apenas para acelerar um exercício. [F10 — Firebird 5 Quick Start Guide](https://firebirdsql.org/file/documentation/html/en/firebirddocs/qsg5/firebird-5-quickstartguide.html)
