# Aula 10 — Roles e privilégios de sistema

**Alvo:** Firebird 5.0, Dialect 3. Consulta em 09/12/2026. **[NÃO CONFIRMADO EM EXECUÇÃO]**: exemplos revisados documentalmente. Esquema e contas: [01-usuarios-e-dcl.md](01-usuarios-e-dcl.md). Fontes completas em [fontes.md](fontes.md).

## 1. Política por função de trabalho

Uma role reúne privilégios. O desenho didático separa consulta, atendimento e manutenção: a pessoa recebe a função necessária, em vez de uma lista de concessões individuais difícil de auditar.

```sql
CREATE ROLE A10_R_CONSULTA;
CREATE ROLE A10_R_ATENDIMENTO;
GRANT SELECT ON A10_V_CATALOGO TO ROLE A10_R_CONSULTA;
GRANT SELECT ON ALUNO TO ROLE A10_R_ATENDIMENTO;
GRANT SELECT, INSERT ON EMPRESTIMO TO ROLE A10_R_ATENDIMENTO;
GRANT UPDATE (DT_DEVOLUCAO) ON EMPRESTIMO TO ROLE A10_R_ATENDIMENTO;
GRANT A10_R_CONSULTA TO USER A10_ANA;
GRANT A10_R_ATENDIMENTO TO USER A10_ANA;
COMMIT;
```

A view precisa existir, conforme arquivo 01. Este perfil de atendimento é simplificado: INSERT direto permite contornar uma procedure de empréstimo; no projeto final, se a regra estiver encapsulada em procedure, conceda EXECUTE e retire o DML direto correspondente.

Role é local ao banco. O mesmo nome em outro banco é outro objeto. Fonte: [CREATE/ALTER/DROP ROLE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-role.html).

## 2. Ativação explícita com SET ROLE

Na conexão de Ana:

```sql
SET ROLE A10_R_CONSULTA;
SELECT CURRENT_USER, CURRENT_ROLE FROM RDB$DATABASE;
SET ROLE A10_R_ATENDIMENTO;
SET ROLE NONE;
```

Somente uma role é selecionada explicitamente por vez. Não existe `SET ROLE papel1, papel2`. A mudança não apaga grants diretos nem grants de outras origens. Uma role ausente ou indisponível produz erro em SET ROLE. No isql também é possível conectar com `-role A10_R_CONSULTA`. Fonte: [SET ROLE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-management-role.html).

## 3. DEFAULT role e herança

No Firebird 4+, e mantido no 5:

```sql
-- Como concedente:
GRANT DEFAULT A10_R_CONSULTA TO USER A10_ANA;
COMMIT;
-- Em uma nova conexão de Ana:
SELECT CURRENT_ROLE,
       RDB$ROLE_IN_USE('A10_R_CONSULTA') AS CONSULTA_ATIVA
FROM RDB$DATABASE;
```

A posição correta é `GRANT DEFAULT nome_da_role TO USER nome`, não `ALTER USER ... DEFAULT ROLE`. É possível ter várias roles default ativas. CURRENT_ROLE mostra a role explícita; pode retornar NONE enquanto uma default está ativa. SET ROLE NONE limpa a role explícita e **não é uma maneira de remover os privilégios das roles default**. Fonte: [default roles](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-granting.html).

```sql
-- Retira apenas a propriedade default, mantendo a associação:
REVOKE DEFAULT A10_R_CONSULTA FROM USER A10_ANA;
COMMIT;
-- Retira a associação:
REVOKE A10_R_CONSULTA FROM USER A10_ANA;
COMMIT;
```

Fonte da distinção: [REVOKE, DEFAULT](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security-revoking.html).

Herança opcional:

```sql
GRANT A10_R_CONSULTA TO ROLE A10_R_ATENDIMENTO;
COMMIT;
```

Ativando explicitamente atendimento, a pessoa recebe também os privilégios da role concedida a ele. Para ativação automática por uma cadeia, não presuma que um DEFAULT no último elo resolva todos os anteriores: verifique as regras de default em cada concessão e teste RDB$ROLE_IN_USE.

## 4. Delegar administração de uma role

```sql
GRANT A10_R_ATENDIMENTO TO USER A10_BRUNO WITH ADMIN OPTION;
COMMIT;
-- Retira somente a capacidade de repassar:
REVOKE ADMIN OPTION FOR A10_R_ATENDIMENTO FROM USER A10_BRUNO;
COMMIT;
```

WITH ADMIN OPTION delega a associação à role; não é equivalente a WITH GRANT OPTION sobre cada objeto. Não confunda o nome dessa opção com o poder administrativo total de RDB$ADMIN.

## 5. RDB$ADMIN: dois escopos

**Banco comum:** a role predefinida RDB$ADMIN confere administração nesse banco quando ativa. Não precisa ser criada:

```sql
-- Exemplo de administração; não necessário ao perfil comum:
GRANT RDB$ADMIN TO USER A10_BRUNO;
COMMIT;
-- Na conexão de Bruno:
SET ROLE RDB$ADMIN;
-- Mais tarde, como administrador concedente:
REVOKE RDB$ADMIN FROM USER A10_BRUNO;
COMMIT;
```

**Banco de segurança:** a concessão administrativa de gerenciamento de contas usa outra operação:

```sql
ALTER USER A10_BRUNO GRANT ADMIN ROLE;
COMMIT;
ALTER USER A10_BRUNO REVOKE ADMIN ROLE;
COMMIT;
```

Não são comandos intercambiáveis. No Firebird 5, quem tem RDB$ADMIN no banco de segurança pode gerenciar contas através de uma conexão a banco comum; não é necessário conceder RDB$ADMIN nesse banco comum só para isso. Isso difere de orientações para versões antigas. Fonte: [RDB$ADMIN, segurança 5.0](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security.html).

## 6. Administração granular no Firebird 4+

Os privilégios de sistema foram introduzidos no Firebird 4 para delegar tarefas administrativas específicas. A lista abaixo é uma seleção didática, não uma lista de permissões a conceder em bloco.

| Privilégio | Finalidade |
|---|---|
| USE_GBAK_UTILITY | Operações privilegiadas do gbak |
| USE_NBACKUP_UTILITY | Uso administrativo do nbackup |
| USE_GFIX_UTILITY | Operações privilegiadas do gfix |
| USE_GSTAT_UTILITY | Uso administrativo do gstat |
| IGNORE_DB_TRIGGERS | Ignorar triggers de banco quando solicitado |
| MONITOR_ANY_ATTACHMENT | Monitorar conexões de outros usuários |
| TRACE_ANY_ATTACHMENT | Trace de conexões de outros usuários |
| CHANGE_SHUTDOWN_MODE | Alterar estado de shutdown/online |
| ACCESS_SHUTDOWN_DATABASE | Acesso ao banco em shutdown |
| CHANGE_HEADER_SETTINGS | Alterar configurações do cabeçalho |
| USER_MANAGEMENT | Gerenciar contas, no banco de segurança |
| CREATE_DATABASE | Criar banco, no contexto de segurança apropriado |
| CREATE_PRIVILEGED_ROLES | Configurar roles com privilégios de sistema |
| SELECT_ANY_OBJECT_IN_DATABASE | Leitura ampla; muito além de uma view de catálogo |

Fonte: [Firebird 4 Release Notes, segurança](https://firebirdsql.org/file/documentation/release_notes/Firebird-4.0.0-ReleaseNotes.pdf), conferida com [segurança 5.0](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-security.html).

```sql
-- Como administrador; usuário dedicado de laboratório:
CREATE USER A10_BACKUP PASSWORD 'Troque_A10_Backup!';
CREATE ROLE A10_R_BACKUP
  SET SYSTEM PRIVILEGES TO USE_GBAK_UTILITY;
GRANT A10_R_BACKUP TO USER A10_BACKUP;
COMMIT;
```

No utilitário, informe a role se ela não for default:

```text
gbak -b localhost:BIBLIOTECA C:\backup\biblioteca_role.fbk -user A10_BACKUP -pas SENHA_BACKUP -role A10_R_BACKUP
```

**[DEPENDENTE DA OPERAÇÃO]** USE_GBAK_UTILITY não é garantia de todas as modalidades de restore. Criar um banco novo, ignorar triggers ou acessar arquivos pode exigir outras permissões/contextos. Teste backup e restore separadamente com a conta dedicada.

```sql
-- Substitui a lista completa; não acrescenta a ela:
ALTER ROLE A10_R_BACKUP
  SET SYSTEM PRIVILEGES TO USE_GBAK_UTILITY, IGNORE_DB_TRIGGERS;
COMMIT;
-- Remove todos os privilégios de sistema dessa role:
ALTER ROLE A10_R_BACKUP DROP SYSTEM PRIVILEGES;
COMMIT;
```

No exemplo final, o backup privilegiado deixa de estar disponível. ALTER ROLE ... SET substitui a lista; para manter uma permissão antiga, repita-a na nova lista. Grants normais sobre objetos são administrados separadamente.

USER_MANAGEMENT concedido apenas no banco BIBLIOTECA não basta para administrar contas: o privilégio precisa estar no banco de segurança. Se este é separado, a documentação exige também role homônima e associação no banco usado para conexão, para ativá-la. Esse é um procedimento de administração da instalação, fora do laboratório comum.

**Ressalva documental:** a tabela de parâmetros de ALTER ROLE na referência 5.0 contém uma descrição que parece restringir qualquer alteração a RDB$ADMIN, mas a própria seção traz exemplos de roles comuns. A restrição a RDB$ADMIN aplica-se a AUTO ADMIN MAPPING; exemplos de SET/DROP SYSTEM PRIVILEGES em roles comuns são corroborados pelas Release Notes 4.0. Não generalize a frase da tabela.

## 7. Verificação da política

1. Confirmar os grants como administrador e reconectar o usuário comum.
2. Conferir CURRENT_USER, CURRENT_ROLE e RDB$ROLE_IN_USE.
3. Testar leitura, atualização permitida e atualização proibida.
4. Examinar grants diretos, PUBLIC, roles default e roles herdadas.
5. Repetir após revogar uma via, para localizar acessos residuais.

```sql
-- isql, como administrador:
SHOW ROLES;
SHOW GRANTS;
```

Não avalie uma política usando SYSDBA: seus poderes mascaram faltas de concessão.

