# Aula 10 — Usuários e DCL no Firebird 5

**Alvo:** Firebird 5.0, Dialect 3. Pesquisa documental: 09/12/2026. Sintaxe conferida nas fontes indicadas; **[NÃO CONFIRMADO EM EXECUÇÃO]** os exemplos não foram executados em uma instância Firebird nesta pesquisa. Credenciais e caminhos são exemplos de laboratório, a substituir. Índice de evidências: [fontes.md](fontes.md).

## 1. Autenticar e autorizar

Uma conta identifica quem se conecta; os privilégios definem o que ela pode fazer. `SYSDBA` é o administrador especial. Não use essa conta como usuário cotidiano da aplicação. O proprietário do banco também tem poderes administrativos nesse banco; proprietário de um objeto não equivale a administrador global. As contas pertencem ao banco de segurança configurado; os privilégios sobre LIVRO pertencem ao banco BIBLIOTECA. Fonte: [segurança 5.0](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security.html).

**Contrato didático:** usar a preparação da [aula 09](../aula-09/07-exercicios-com-gabarito.md), somente a seção de preparação, em banco vazio. Há `EDITORA(ID,NOME)`, `ALUNO(MATRICULA,NOME)`, `LIVRO(ID,TITULO,EDITORA_ID,ANO,PRECO,ESTOQUE)` e `EMPRESTIMO(ID,MATRICULA,LIVRO_ID,DT_EMPRESTIMO,DT_PREVISTA,DT_DEVOLUCAO)`. O esquema da aula 05 tem outros nomes e não pode ser misturado a este. Objetos `A10_*` são extensões desta aula.

## 2. CREATE, ALTER e DROP USER

Conectado a um banco comum como administrador autorizado a gerenciar usuários:

```sql
CREATE USER A10_ANA PASSWORD 'Troque_A10_Ana!'
  FIRSTNAME 'Ana' LASTNAME 'Laboratorio';
CREATE USER A10_BRUNO PASSWORD 'Troque_A10_Bruno!';
ALTER USER A10_ANA PASSWORD 'Outra_Senha_A10!';
ALTER USER A10_BRUNO INACTIVE;
ALTER USER A10_BRUNO ACTIVE;
COMMIT;
```

Uma pessoa sem poderes administrativos pode alterar determinados atributos da própria conta, incluindo a senha:

```sql
ALTER CURRENT USER PASSWORD 'Minha_Nova_Senha_A10!';
COMMIT;
```

Remoção, somente ao finalizar o laboratório, como administrador:

```sql
DROP USER A10_BRUNO;
COMMIT;
```

`USING PLUGIN Srp` pode ser acrescentado se `Srp` estiver configurado em `UserManager`. Use o mesmo plugin ao criar, alterar e remover. `ACTIVE/INACTIVE` não funciona com `Legacy_UserManager`; não prometa desativação nesse caso. Não altere tabelas de `security5.fdb` manualmente. Criar/remover conta não cria/remove automaticamente os objetos e os grants associados ao nome nos bancos da aplicação. Confirme DDL com `COMMIT`; no isql o autocommit de DDL pode já estar ativo. Fonte: [gerenciamento SQL de usuários](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-user.html).

## 3. gsec: reconhecer o legado

O manual de segurança recomenda SQL em lugar de `gsec`, depreciado desde o Firebird 3. Há exemplos antigos no manual do utilitário; não transplante para Firebird 5 os nomes históricos `security.fdb`/`security2.fdb`.

```text
gsec -user SYSDBA -password SENHA_ADMIN -display
gsec -user SYSDBA -password SENHA_ADMIN -add A10_TESTE -pw SENHA_NOVA
gsec -user SYSDBA -password SENHA_ADMIN -modify A10_TESTE -pw OUTRA_SENHA
gsec -user SYSDBA -password SENHA_ADMIN -delete A10_TESTE
```

`-password` autentica o administrador; `-pw` define a senha da conta administrada. **[DEPENDENTE DO AMBIENTE]** plugin, servidor-alvo e autenticação precisam corresponder à instalação; estes comandos não fazem parte da sequência dos exercícios. Fonte: [manual gsec](https://firebirdsql.org/file/documentation/html/en/firebirddocs/gsec/firebird-gsec.html).

## 4. Privilégios sobre objetos

Execute os grants como proprietário/administrador ou concedente autorizado; confirme e abra outra conexão como usuário comum para verificar.

| Privilégio | Uso nesta aula |
|---|---|
| SELECT | Consultar tabela/view |
| INSERT | Inserir linhas |
| UPDATE | Alterar linhas ou colunas autorizadas |
| DELETE | Excluir linhas |
| REFERENCES | Definir FK que referencia tabela/colunas |
| EXECUTE | Executar procedure, função ou package |
| USAGE | Utilizar sequence/generator ou exception |

```sql
GRANT SELECT ON LIVRO TO USER A10_ANA;
GRANT INSERT, DELETE ON ALUNO TO USER A10_ANA;
GRANT UPDATE (TITULO, PRECO) ON LIVRO TO USER A10_ANA;
GRANT REFERENCES (ID) ON EDITORA TO USER A10_ANA;
COMMIT;
```

**Colunas:** no Firebird 5, a lista de colunas nessa sintaxe existe para `UPDATE` e `REFERENCES`. Não escreva `GRANT SELECT(TITULO)` nem `GRANT INSERT(NOME)`. Para leitura restrita, publique uma view:

```sql
CREATE VIEW A10_V_CATALOGO AS
  SELECT ID, TITULO, ANO FROM LIVRO;
GRANT SELECT ON LIVRO TO VIEW A10_V_CATALOGO;
GRANT SELECT ON A10_V_CATALOGO TO USER A10_BRUNO;
COMMIT;
```

Para que a view restrinja o acesso de Bruno, ele não deve receber também leitura da tabela inteira por outra via. `REFERENCES` não substitui o privilégio de criar a tabela filha nem concede leitura dos dados. Fonte: [GRANT e gramática por objeto](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-granting.html).

## 5. Delegação e PUBLIC

```sql
GRANT SELECT ON LIVRO TO USER A10_ANA WITH GRANT OPTION;
COMMIT;
-- Em conexão de A10_ANA:
GRANT SELECT ON LIVRO TO USER A10_BRUNO;
COMMIT;
-- De volta à conexão do concedente original:
REVOKE GRANT OPTION FOR SELECT ON LIVRO FROM USER A10_ANA;
COMMIT;
```

`WITH GRANT OPTION` permite repassar o privilégio. A revogação da opção preserva o direito de uso; revise também as concessões dependentes, sem presumir a permanência de grants derivados. Para roles, a opção correspondente é `WITH ADMIN OPTION`, tratada no próximo arquivo.

```sql
GRANT SELECT ON A10_V_CATALOGO TO PUBLIC;
REVOKE SELECT ON A10_V_CATALOGO FROM PUBLIC;
COMMIT;
```

`PUBLIC` alcança todos os usuários autenticados. Revogar de Bruno não neutraliza um grant dado a PUBLIC. Firebird não oferece um `DENY` por usuário que se sobreponha aos grants. Evite delegação a PUBLIC. Fonte: [GRANT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-granting.html).

## 6. Procedure, trigger, sequence e exception

Crie primeiro os objetos. A procedure permite corrigir preço sem conceder UPDATE direto ao chamador; a trigger registra a mudança na mesma transação.

```sql
CREATE SEQUENCE A10_SEQ_LOG;
CREATE EXCEPTION A10_EX_PRECO 'Preco deve ser nao negativo';
CREATE TABLE A10_LOG_PRECO (
  ID BIGINT PRIMARY KEY,
  LIVRO_ID INTEGER NOT NULL,
  PRECO_ANTIGO NUMERIC(10,2),
  PRECO_NOVO NUMERIC(10,2)
);
COMMIT;
SET TERM ^ ;
CREATE PROCEDURE A10_SP_PRECO (P_ID INTEGER, P_PRECO NUMERIC(10,2))
SQL SECURITY INVOKER
AS
BEGIN
  IF (P_PRECO IS NULL OR P_PRECO < 0) THEN EXCEPTION A10_EX_PRECO;
  UPDATE LIVRO SET PRECO = :P_PRECO WHERE ID = :P_ID;
END^
CREATE TRIGGER A10_TR_PRECO
ACTIVE AFTER UPDATE ON LIVRO POSITION 50
SQL SECURITY INVOKER
AS
BEGIN
  IF (NEW.PRECO IS DISTINCT FROM OLD.PRECO) THEN
    INSERT INTO A10_LOG_PRECO (ID, LIVRO_ID, PRECO_ANTIGO, PRECO_NOVO)
    VALUES (NEXT VALUE FOR A10_SEQ_LOG, NEW.ID, OLD.PRECO, NEW.PRECO);
END^
SET TERM ; ^
COMMIT;
GRANT SELECT ON LIVRO TO PROCEDURE A10_SP_PRECO;
GRANT UPDATE (PRECO) ON LIVRO TO PROCEDURE A10_SP_PRECO;
GRANT USAGE ON EXCEPTION A10_EX_PRECO TO PROCEDURE A10_SP_PRECO;
GRANT INSERT ON A10_LOG_PRECO TO TRIGGER A10_TR_PRECO;
GRANT USAGE ON SEQUENCE A10_SEQ_LOG TO TRIGGER A10_TR_PRECO;
GRANT EXECUTE ON PROCEDURE A10_SP_PRECO TO USER A10_BRUNO;
COMMIT;
```

Grant **ao módulo** permite que seu corpo acesse o objeto; grant **de EXECUTE ao usuário** permite a chamada. Uma trigger dispara pelo evento: não existe `GRANT EXECUTE ON TRIGGER`. Em `SQL SECURITY INVOKER`, os grants ao próprio módulo são uma forma de satisfazer suas dependências; `DEFINER` usa o contexto de privilégios do definidor. Não trate qualquer procedure como automaticamente privilegiada. Aqui o contexto é explícito, evitando depender do padrão herdado. Fontes: [CREATE PROCEDURE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-procedure.html), [CREATE TRIGGER](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-trigger.html).

Teste como Bruno, sem UPDATE direto:

```sql
EXECUTE PROCEDURE A10_SP_PRECO(1, 105.00);
ROLLBACK;
```

A atualização e o log devem ser desfeitos juntos. A sequence pode ter consumido um número mesmo com rollback: não a use para numeração sem lacunas. A procedure é didática: ID inexistente afeta zero linhas; uma API real deve definir como reportar esse caso.

## 7. REVOKE e diagnóstico

```sql
REVOKE UPDATE (TITULO, PRECO) ON LIVRO FROM USER A10_ANA;
REVOKE INSERT, DELETE ON ALUNO FROM USER A10_ANA;
REVOKE EXECUTE ON PROCEDURE A10_SP_PRECO FROM USER A10_BRUNO;
REVOKE USAGE ON SEQUENCE A10_SEQ_LOG FROM TRIGGER A10_TR_PRECO;
COMMIT;
-- isql:
SHOW GRANTS;
```

Os exemplos de revogação são uma etapa de desmontagem, não devem preceder os testes. Confira o concedente de cada grant; administradores podem precisar de `GRANTED BY` para revogar concessões atribuídas a outra pessoa. Revogar uma via não elimina outras vias de acesso. Para validar a política, use novas conexões e teste operações permitidas e proibidas. Fonte: [REVOKE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-revoking.html).
