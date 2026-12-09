# Aula 10 — 20 exercícios com gabarito: BIBLIOTECA

**Alvo:** Firebird 5.0, Dialect 3. Pesquisa documental em 09/12/2026. Gabaritos autorais. **[NÃO CONFIRMADO EM EXECUÇÃO]**: os comandos não foram executados em servidor Firebird nesta pesquisa; resultados esperados são deduções, não capturas do motor. [Fontes](fontes.md).

## Preparação e regras de execução

Em um banco **novo e descartável**, com charset UTF8, execute somente a seção “Preparação e convenções” da [aula 09](../aula-09/07-exercicios-com-gabarito.md), até a criação das duas exceptions. Não execute os exercícios daquela aula: suas triggers adicionais modificariam os testes daqui.

Contrato usado:

| Tabela | Colunas |
|---|---|
| EDITORA | ID, NOME |
| ALUNO | MATRICULA, NOME |
| LIVRO | ID, TITULO, EDITORA_ID, ANO, PRECO, ESTOQUE |
| EMPRESTIMO | ID, MATRICULA, LIVRO_ID, DT_EMPRESTIMO, DT_PREVISTA, DT_DEVOLUCAO |

Carga inicial esperada: 2 editoras, 3 alunos, 4 livros, 3 empréstimos; livro 1 com preço 100 e estoque 2. Não usar aqui o esquema ID_LIVRO/ID_ALUNO da aula 05.

Execute na ordem. ADMIN significa conexão como proprietário/SYSDBA autorizado; LEITOR e OPERADOR são conexões separadas com as contas criadas no exercício 1. Confirme cada alteração de segurança como ADMIN e abra/reabra a conexão comum antes do teste. DML de teste termina em ROLLBACK. As senhas são exemplos públicos de laboratório e devem ser trocadas. Não rode este roteiro contra produção.

No isql:

```sql
SET SQL DIALECT 3;
SET AUTODDL OFF;
-- Em scripts de criação:
SET BAIL ON;
```

Faça os testes que devem falhar interativamente, fora de um script com BAIL ON. Um erro esperado não deve interromper a preparação posterior.

## Enunciados

| Nº | Tarefa |
|---|---|
| 1 | Criar duas contas, alterar uma senha e planejar remoção |
| 2 | Criar role de leitura e ativá-la |
| 3 | Tornar a role default e remover apenas essa propriedade |
| 4 | Permitir atualização somente do preço |
| 5 | Revogar UPDATE e verificar a perda do acesso |
| 6 | Conceder REFERENCES apenas à chave de EDITORA |
| 7 | Delegar SELECT e retirar somente a delegação |
| 8 | Demonstrar acesso por PUBLIC após revogação individual |
| 9 | Publicar view com leitura parcial |
| 10 | Encapsular correção de preço em procedure e conceder EXECUTE |
| 11 | Auditar preço com trigger, sequence e grants ao módulo |
| 12 | Explicar INVOKER, DEFINER e erro de EXECUTE ON TRIGGER |
| 13 | Criar role operacional com privilégio de sistema e alterá-la |
| 14 | Distinguir os dois escopos de RDB$ADMIN |
| 15 | Gerar backup lógico de BIBLIOTECA |
| 16 | Restaurar em banco novo e validar com gfix |
| 17 | Clonar por streaming preservando os bytes |
| 18 | Fazer nbackup completo/incremental e restaurar a cadeia |
| 19 | Exportar catálogo, importar SQL e rejeitar confusão com EXTERNAL FILE |
| 20 | Planejar migração e demonstrar recuperação do projeto |

## Gabarito 1 — Contas

Como ADMIN:

```sql
CREATE USER A10_EX_LEITOR PASSWORD 'Troque_Leitor_A10!';
CREATE USER A10_EX_OPERADOR PASSWORD 'Troque_Operador_A10!';
ALTER USER A10_EX_OPERADOR PASSWORD 'Nova_Operador_A10!';
COMMIT;
```

Resultado esperado: ambas autenticam com a senha vigente. A conta OPERADOR não deve autenticar usando a senha anterior após a alteração. Ainda não se concedeu leitura das tabelas. A remoção deve ficar para o fim:

```sql
-- Somente depois dos demais exercícios, como ADMIN:
-- DROP USER A10_EX_LEITOR;
-- DROP USER A10_EX_OPERADOR;
-- COMMIT;
```

Drop de conta não é sinônimo de limpeza de todos os metadados associados ao nome.

## Gabarito 2 — Role explícita

ADMIN:

```sql
CREATE ROLE A10_EX_R_LEITURA;
GRANT SELECT ON LIVRO TO ROLE A10_EX_R_LEITURA;
GRANT A10_EX_R_LEITURA TO USER A10_EX_LEITOR;
COMMIT;
```

LEITOR:

```sql
SET ROLE A10_EX_R_LEITURA;
SELECT ID, TITULO FROM LIVRO ORDER BY ID;
SELECT CURRENT_USER, CURRENT_ROLE FROM RDB$DATABASE;
ROLLBACK;
```

Esperado: quatro livros e role explícita A10_EX_R_LEITURA. Sem a role ativa e sem outra via de acesso, SELECT em LIVRO deve ser negado.

## Gabarito 3 — Default

ADMIN:

```sql
GRANT DEFAULT A10_EX_R_LEITURA TO USER A10_EX_LEITOR;
COMMIT;
```

Em **nova conexão** de LEITOR, sem role explícita:

```sql
SELECT CURRENT_ROLE,
       RDB$ROLE_IN_USE('A10_EX_R_LEITURA') AS EM_USO
FROM RDB$DATABASE;
SELECT COUNT(*) FROM LIVRO;
ROLLBACK;
```

Esperado: CURRENT_ROLE pode ser NONE, EM_USO verdadeiro e contagem 4. ADMIN retira só o default:

```sql
REVOKE DEFAULT A10_EX_R_LEITURA FROM USER A10_EX_LEITOR;
COMMIT;
```

Após reconectar, SET ROLE A10_EX_R_LEITURA continua disponível, pois a associação não foi removida.

## Gabarito 4 — UPDATE de coluna

ADMIN:

```sql
GRANT SELECT ON LIVRO TO USER A10_EX_OPERADOR;
GRANT UPDATE (PRECO) ON LIVRO TO USER A10_EX_OPERADOR;
COMMIT;
```

OPERADOR:

```sql
UPDATE LIVRO SET PRECO = 110 WHERE ID = 1;
SELECT PRECO FROM LIVRO WHERE ID = 1;
ROLLBACK;
-- Em operação separada, deve falhar:
UPDATE LIVRO SET ESTOQUE = 20 WHERE ID = 1;
ROLLBACK;
```

Esperado: preço 110 dentro da primeira transação e 100 depois do rollback; atualização de ESTOQUE negada. SELECT foi concedido para leitura e uso dos dados no teste.

## Gabarito 5 — Revogação efetiva

ADMIN:

```sql
REVOKE UPDATE (PRECO) ON LIVRO FROM USER A10_EX_OPERADOR;
COMMIT;
```

OPERADOR, reconectado:

```sql
UPDATE LIVRO SET PRECO = 110 WHERE ID = 1;
ROLLBACK;
```

Esperado: negação. SELECT continua autorizado. Se UPDATE funcionar, procurar outros grants/roles/poderes administrativos antes de concluir que REVOKE falhou.

## Gabarito 6 — REFERENCES

ADMIN:

```sql
GRANT REFERENCES (ID) ON EDITORA TO USER A10_EX_OPERADOR;
COMMIT;
```

O direito permite referenciar EDITORA.ID em uma FK, mas não concede SELECT na tabela nem poder de criar tabelas. Para o teste completo da FK, dar explicitamente o privilégio DDL separado:

```sql
GRANT CREATE TABLE TO USER A10_EX_OPERADOR;
COMMIT;
```

OPERADOR:

```sql
CREATE TABLE A10_EX_CITACAO (
  ID INTEGER NOT NULL PRIMARY KEY,
  EDITORA_ID INTEGER REFERENCES EDITORA(ID)
);
COMMIT;
DROP TABLE A10_EX_CITACAO;
COMMIT;
```

ADMIN, ao terminar:

```sql
REVOKE CREATE TABLE FROM USER A10_EX_OPERADOR;
REVOKE REFERENCES (ID) ON EDITORA FROM USER A10_EX_OPERADOR;
COMMIT;
```

Não usar GRANT SELECT(ID): essa forma de privilégio por coluna não existe no Firebird 5.

## Gabarito 7 — Delegação

ADMIN:

```sql
GRANT SELECT ON LIVRO TO USER A10_EX_OPERADOR WITH GRANT OPTION;
COMMIT;
```

OPERADOR:

```sql
GRANT SELECT ON LIVRO TO USER A10_EX_LEITOR;
COMMIT;
```

ADMIN:

```sql
REVOKE GRANT OPTION FOR SELECT ON LIVRO FROM USER A10_EX_OPERADOR;
COMMIT;
```

Esperado: OPERADOR ainda consegue consultar, mas não pode criar uma nova concessão equivalente com base nessa opção. O aluno deve identificar o concedente no SHOW GRANTS e auditar concessões derivadas; não presumir que todos os grants dependentes permaneceram.

## Gabarito 8 — PUBLIC

Para evitar interferência das leituras anteriores, usar ALUNO:

```sql
-- ADMIN:
GRANT SELECT ON ALUNO TO PUBLIC;
GRANT SELECT ON ALUNO TO USER A10_EX_LEITOR;
COMMIT;
REVOKE SELECT ON ALUNO FROM USER A10_EX_LEITOR;
COMMIT;
```

LEITOR, reconectado, ainda lê três alunos:

```sql
SELECT COUNT(*) FROM ALUNO;
ROLLBACK;
```

ADMIN:

```sql
REVOKE SELECT ON ALUNO FROM PUBLIC;
COMMIT;
```

Após nova conexão, a leitura deve ser negada se não houver outra via. Revogar de um indivíduo não equivale a DENY contra PUBLIC.

## Gabarito 9 — View de catálogo

ADMIN:

```sql
CREATE VIEW A10_EX_V_CATALOGO AS
SELECT ID, TITULO, ANO FROM LIVRO;
GRANT SELECT ON LIVRO TO VIEW A10_EX_V_CATALOGO;
GRANT SELECT ON A10_EX_V_CATALOGO TO USER A10_EX_LEITOR;
COMMIT;
```

LEITOR:

```sql
SELECT ID, TITULO FROM A10_EX_V_CATALOGO ORDER BY ID;
ROLLBACK;
```

Esperado: quatro livros. **Nesta sequência**, LEITOR ainda recebeu caminhos de leitura de LIVRO nos exercícios anteriores; a view sozinha não os remove. Para provar restrição de preço, testar uma conta nova que receba apenas SELECT na view, ou retirar todas as vias de leitura da tabela e reconectar. Esse é parte do diagnóstico, não uma falha da view.

## Gabarito 10 — Procedure

ADMIN:

```sql
SET TERM ^ ;
CREATE PROCEDURE A10_EX_SP_PRECO (
  P_ID INTEGER, P_PRECO NUMERIC(10,2)
)
SQL SECURITY INVOKER
AS
BEGIN
  UPDATE LIVRO SET PRECO = :P_PRECO WHERE ID = :P_ID;
END^
SET TERM ; ^
COMMIT;
GRANT SELECT ON LIVRO TO PROCEDURE A10_EX_SP_PRECO;
GRANT UPDATE (PRECO) ON LIVRO TO PROCEDURE A10_EX_SP_PRECO;
GRANT EXECUTE ON PROCEDURE A10_EX_SP_PRECO TO USER A10_EX_OPERADOR;
COMMIT;
```

OPERADOR:

```sql
EXECUTE PROCEDURE A10_EX_SP_PRECO(1, 125);
SELECT PRECO FROM LIVRO WHERE ID = 1;
ROLLBACK;
```

Esperado: procedure funciona com os privilégios do módulo, sem devolver UPDATE direto ao OPERADOR; SELECT mostra 125 dentro da transação. A constraint do esquema rejeita preço negativo/NULL. Como melhoria, reportar ID inexistente, que nesta versão didática altera zero linhas.

## Gabarito 11 — Trigger e USAGE

ADMIN:

```sql
CREATE SEQUENCE A10_EX_SEQ_LOG;
CREATE TABLE A10_EX_LOG (
  ID BIGINT PRIMARY KEY,
  LIVRO_ID INTEGER NOT NULL,
  ANTES NUMERIC(10,2),
  DEPOIS NUMERIC(10,2)
);
COMMIT;
SET TERM ^ ;
CREATE TRIGGER A10_EX_TR_PRECO
ACTIVE AFTER UPDATE ON LIVRO POSITION 60
SQL SECURITY INVOKER
AS
BEGIN
  IF (NEW.PRECO IS DISTINCT FROM OLD.PRECO) THEN
    INSERT INTO A10_EX_LOG (ID, LIVRO_ID, ANTES, DEPOIS)
    VALUES (NEXT VALUE FOR A10_EX_SEQ_LOG,
            NEW.ID, OLD.PRECO, NEW.PRECO);
END^
SET TERM ; ^
COMMIT;
GRANT INSERT ON A10_EX_LOG TO TRIGGER A10_EX_TR_PRECO;
GRANT USAGE ON SEQUENCE A10_EX_SEQ_LOG TO TRIGGER A10_EX_TR_PRECO;
COMMIT;
```

OPERADOR chama e confirma apenas neste teste:

```sql
EXECUTE PROCEDURE A10_EX_SP_PRECO(1, 130);
COMMIT;
```

ADMIN, após iniciar nova transação:

```sql
SELECT LIVRO_ID, ANTES, DEPOIS FROM A10_EX_LOG ORDER BY ID;
ROLLBACK;
```

Esperado: registro (1,100,130), se todos os testes anteriores fizeram rollback. A trigger não exige INSERT no log para o usuário chamador porque recebeu o grant necessário. Depois, se desejar recuperar os valores para testes de contagem/soma, restaure o laboratório; não apague auditoria para simular que o evento não ocorreu.

## Gabarito 12 — Contexto de execução

Resposta conceitual:

- INVOKER avalia o contexto de chamada; grants ao módulo podem atender suas dependências.
- DEFINER usa os privilégios do dono para o corpo; quem chama continua precisando de EXECUTE na rotina.
- EXECUTE ON TRIGGER é inválido. A operação DML dispara a trigger.
- USAGE ON EXCEPTION permite usar uma exception, não executá-la como procedure.

Exemplo de mudança deliberada, como ADMIN, repetindo assinatura e corpo conforme a gramática de ALTER PROCEDURE do Firebird 5:

```sql
SET TERM ^ ;
ALTER PROCEDURE A10_EX_SP_PRECO (
  P_ID INTEGER, P_PRECO NUMERIC(10,2)
)
SQL SECURITY DEFINER
AS
BEGIN
  UPDATE LIVRO SET PRECO = :P_PRECO WHERE ID = :P_ID;
END^
SET TERM ; ^
COMMIT;
```

Isso é mudança de política; exige revisar o que o dono pode fazer. A sintaxe foi conferida em ALTER PROCEDURE; o resultado precisa ser testado com a conta comum.

## Gabarito 13 — Privilégio de sistema

ADMIN:

```sql
CREATE ROLE A10_EX_R_BACKUP
  SET SYSTEM PRIVILEGES TO USE_GBAK_UTILITY;
GRANT A10_EX_R_BACKUP TO USER A10_EX_OPERADOR;
COMMIT;
ALTER ROLE A10_EX_R_BACKUP
  SET SYSTEM PRIVILEGES TO USE_GBAK_UTILITY, IGNORE_DB_TRIGGERS;
COMMIT;
```

A segunda lista substitui a primeira; USE_GBAK_UTILITY foi repetido para preservá-lo. Para retirar todos:

```sql
ALTER ROLE A10_EX_R_BACKUP DROP SYSTEM PRIVILEGES;
COMMIT;
```

Não execute a remoção antes de um teste que dependa da role. Restore para banco novo pode exigir permissões adicionais; esta role não é uma promessa de administração global.

## Gabarito 14 — Dois escopos administrativos

Comparação de comandos, **não necessários aos perfis comuns**:

```sql
-- Administração do banco BIBLIOTECA:
GRANT RDB$ADMIN TO USER A10_EX_OPERADOR;
COMMIT;
REVOKE RDB$ADMIN FROM USER A10_EX_OPERADOR;
COMMIT;
-- Administração de contas no banco de segurança:
ALTER USER A10_EX_OPERADOR GRANT ADMIN ROLE;
COMMIT;
ALTER USER A10_EX_OPERADOR REVOKE ADMIN ROLE;
COMMIT;
```

No primeiro caso, o usuário assume RDB$ADMIN no banco comum. No segundo, a autoridade é de gerenciamento de contas. Não crie RDB$ADMIN manualmente; ela já existe. Faça esse exercício como análise se não tiver um servidor de laboratório sob seu controle.

## Gabarito 15 — Backup lógico

Terminal, com diretório existente e alias BIBLIOTECA configurado:

```text
gbak -b -v localhost:BIBLIOTECA C:\backup\a10_ex.fbk -user SYSDBA -pas SENHA_ADMIN
```

Esperado: processo termina com sucesso e arquivo é criado. Registrar código de saída e inventário do banco no momento do backup. Não tratar -v como validação estrutural nem sobrescrever o único backup anterior. O .fbk não migra sozinho as contas do security database.

## Gabarito 16 — Restore e validação

Terminal; o arquivo de destino não pode existir:

```text
gbak -c C:\backup\a10_ex.fbk localhost:C:\dados\a10_ex_restore.fdb -user SYSDBA -pas SENHA_ADMIN
gfix -validate -full -no_update localhost:C:\dados\a10_ex_restore.fdb -user SYSDBA -password SENHA_ADMIN
```

Conectar ao **banco restaurado**, não ao original:

```sql
SELECT COUNT(*) FROM LIVRO;
SELECT COUNT(*) FROM ALUNO;
SELECT COUNT(*) FROM EMPRESTIMO;
```

Esperado: 4, 3 e 3 se não houve outras cargas. Repetir chamada da procedure e teste de permissão. O preço do livro 1 será 130 após exercício 11, e não 100. Se o destino existir, use outro nome; não troque automaticamente por -r overwrite.

## Gabarito 17 — Streaming

Em cmd.exe, com ISC_USER e ISC_PASSWORD previamente configurados:

```bat
gbak -b localhost:BIBLIOTECA stdout | gbak -c stdin localhost:C:\dados\a10_ex_stream.fdb
```

Esperado: clone restaurado em caminho novo. Conferir ambos os processos e as contagens. Não usar Windows PowerShell 5.1 para transportar esses bytes nem colocar log no stdout do backup. Não há arquivo .fbk retido nessa operação.

## Gabarito 18 — nbackup

No host do banco, para arquivo único, caminhos locais e destinos novos:

```text
nbackup -user SYSDBA -password SENHA_ADMIN -B 0 C:\dados\biblioteca.fdb C:\backup\a10_n0.nbk
nbackup -user SYSDBA -password SENHA_ADMIN -B 1 C:\dados\biblioteca.fdb C:\backup\a10_n1.nbk
nbackup -R C:\dados\a10_nrestore.fdb C:\backup\a10_n0.nbk C:\backup\a10_n1.nbk
```

Esperado: recuperação da cadeia ordenada. Não restaurar com gbak e não usar nbackup como conversor de ODS. Mesmo que o incremento não tenha novos dados, ele deve pertencer à base correta.

## Gabarito 19 — Exportar e importar

Exportar a consulta abaixo pelo assistente CSV da ferramenta cliente, configurando UTF-8, cabeçalho, delimitador e aspas:

```sql
SELECT ID, TITULO, ANO FROM LIVRO ORDER BY ID;
```

Esperado: quatro registros mais cabeçalho. Alternativa de estudo com isql/OUTPUT e suas limitações está em [04-importacao-exportacao.md](04-importacao-exportacao.md); não inventar SET CSV.

Criar editoras_ex.sql com:

```sql
INSERT INTO EDITORA (ID, NOME) VALUES (101, 'Edições União');
```

Como ADMIN no isql:

```sql
INPUT 'C:\carga\editoras_ex.sql';
SELECT NOME FROM EDITORA WHERE ID = 101;
ROLLBACK;
```

Esperado: texto preservado dentro da transação; sem registro após rollback. INPUT executa SQL. CSV comum não pode ser usado diretamente como EXTERNAL FILE porque não tem o layout fixo/binário exigido. Para importar CSV, usar staging e parser/assistente.

## Gabarito 20 — Migração e projeto recuperável

Entregar um plano com origem, destino, charset, tipos, IDs, FKs, rotinas, contas e janela de corte. Para Firebird → Firebird, gbak na origem e restore no destino; para outro SGBD, adaptar DDL e transferir dados, sem supor que .fbk será aceito.

Consulta de conferência:

```sql
SELECT COUNT(*) AS TOTAL_LIVROS,
       SUM(PRECO * ESTOQUE) AS VALOR_DISPONIVEL
FROM LIVRO;
SELECT E.ID FROM EMPRESTIMO E
LEFT JOIN LIVRO L ON L.ID = E.LIVRO_ID
WHERE L.ID IS NULL;
```

Esperado, após exercício 11 e sem outras alterações: 4 livros e valor 670,00 (130×2 + 80×0 + 120×3 + 50×1); nenhuma linha órfã. Comparar o banco original ao restaurado, incluindo acentos, datas, grants e execução das rotinas. Se a carga real divergir, registrar o inventário real, sem forçar esse resultado.

Critério de aprovação: outro colega restaura em caminho novo, autentica com conta comum e comprova pelo menos um acesso permitido e um negado. Rubrica: [05-projeto-final.md](05-projeto-final.md).

## Procedência dos gabaritos

1–9 e 13–14: gerência de usuários, GRANT/REVOKE e ROLE da Language Reference 5.0. 10–12: PROCEDURE, TRIGGER e SQL Security. 15–18: manuais gbak/gfix/nbackup. 19: isql e documentação oficial das ferramentas clientes. 20: roteiro autoral de integração e migração. URLs e limites de confirmação em [fontes.md](fontes.md).

