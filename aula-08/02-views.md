# Aula 08 — Views no Firebird 5

Pesquisa em **07/12/2026**; Firebird **5.0**, Dialect **3**. Esquema e hipóteses em [01-subconsultas.md](01-subconsultas.md). **[NÃO CONFIRMADO — execução]** Exemplos conferidos documentalmente, sem execução em motor Firebird 5. Fontes e limites em [fontes.md](fontes.md).

## 1. View é uma definição persistente de consulta

A view fornece nome e colunas a uma consulta armazenada nos metadados. Consultá-la acessa os dados das relações subjacentes conforme a visibilidade da transação. Não armazena automaticamente uma cópia materializada dos resultados.

Use para expor uma projeção estável, encapsular uma consulta e conceder acesso a uma interface específica. O filtro de uma view não substitui sozinho uma política de privilégios: se o usuário também pode alterar a tabela diretamente, pode contornar essa interface. Fonte: [F4 — VIEW](fontes.md).

## 2. CREATE VIEW

Forma usada em DSQL:

```text
CREATE VIEW nome [(coluna1, coluna2, ...)]
AS consulta
[WITH CHECK OPTION]
```

A notação entre colchetes indica parte opcional; não a copie literalmente.

```sql
CREATE VIEW VW_EMPRESTIMOS_ABERTOS (
    ID, MATRICULA, LIVRO_ID, DATA_EMP, DATA_DEV
) AS
SELECT em.ID, em.MATRICULA, em.LIVRO_ID, em.DATA_EMP, em.DATA_DEV
FROM EMPRESTIMO em
WHERE em.DATA_DEV IS NULL;
COMMIT;
```

```sql
SELECT v.ID, a.NOME, l.TITULO, v.DATA_EMP
FROM VW_EMPRESTIMOS_ABERTOS v
JOIN ALUNO a ON a.MATRICULA = v.MATRICULA
JOIN LIVRO l ON l.ID = v.LIVRO_ID
ORDER BY v.DATA_EMP, v.ID;
```

A lista de colunas, quando presente, deve ter a mesma quantidade de itens da projeção. Sem ela, cada coluna ou expressão precisa fornecer um nome válido e único. Os nomes da lista explícita prevalecem sobre os aliases internos.

Outras regras:

- Identificadores têm limite de 63 caracteres no Firebird 5.
- O nome não pode colidir com nomes de tabelas, views ou procedures.
- CREATE VIEW falha se a view já existir.
- Uma view não é parametrizada; use WHERE na consulta que a chama.
- Defina ORDER BY na consulta consumidora se precisar de ordem garantida.
- Evite SELECT * na definição: liste a interface que pretende manter.

Fontes: [F4 §5.6.1 e F3](fontes.md).

## 3. CREATE OR ALTER VIEW e ALTER VIEW

```sql
CREATE OR ALTER VIEW VW_LIVROS_PRECOS (
    ID, TITULO, EDITORA_ID, ANO, PRECO
) AS
SELECT l.ID, l.TITULO, l.EDITORA_ID, l.ANO, l.PRECO
FROM LIVRO l
WHERE l.PRECO IS NOT NULL;
COMMIT;
```

CREATE OR ALTER cria quando não existe e altera quando já existe. Preserva privilégios existentes; não elimina as dependências como uma remoção seguida de criação. Isso não assegura compatibilidade de todo consumidor: alterar nomes, ordem ou tipos expostos pode exigir revisão de código dependente.

ALTER VIEW exige que o objeto exista. Ambas recebem a definição inteira, não uma edição parcial do WHERE:

```sql
ALTER VIEW VW_LIVROS_PRECOS (
    ID, TITULO, EDITORA_ID, ANO, PRECO
) AS
SELECT l.ID, l.TITULO, l.EDITORA_ID, l.ANO, l.PRECO
FROM LIVRO l
WHERE l.PRECO >= 50;
COMMIT;
```

A extensão confirmada é CREATE OR ALTER VIEW; não transplante CREATE OR REPLACE VIEW de outro SGBD. RECREATE VIEW possui semântica de recriação e pode falhar por dependências; não é um sinônimo operacional de CREATE OR ALTER. Fonte: [F4 §§5.6.2–5.6.5](fontes.md).

## 4. Views automaticamente atualizáveis

Atualizável significa que DML na view pode chegar à relação base. Não significa que toda inserção satisfaça NOT NULL, FK, UNIQUE ou demais regras.

O manual lista condições para atualização automática:

| Condição documentada | Consequência para a aula |
|---|---|
| Uma tabela ou uma view atualizável como fonte | Uma junção de tabelas não atende |
| Não chamar procedure selecionável | Não usar procedure como base automática |
| Colunas omitidas da base aceitam NULL, têm default não NULL ou trigger que forneça valor permitido | Inserção precisa conseguir formar uma linha válida |
| Projeção sem campos derivados de subconsultas ou outras expressões | Prefira referências diretas às colunas |
| Sem agregados, estatísticas, regressões ou funções de janela | Relatórios agrupados não atendem |
| Sem ORDER BY, GROUP BY ou HAVING | A ordenação deve ficar no consumidor |
| Sem DISTINCT ou limitadores ROWS, FIRST, SKIP, OFFSET, FETCH | Não usar paginação na definição atualizável |

Fonte: [F4 — Updatable Views](fontes.md). Essa é a regra conservadora documentada; não presuma exceções particulares para colunas calculadas sem validá-las.

Exemplo que projeta todas as colunas fornecidas de LIVRO:

```sql
CREATE OR ALTER VIEW VW_LIVROS_DESDE_2020 (
    ID, TITULO, EDITORA_ID, ANO, PRECO
) AS
SELECT l.ID, l.TITULO, l.EDITORA_ID, l.ANO, l.PRECO
FROM LIVRO l
WHERE l.ANO >= 2020;
COMMIT;
```

```sql
-- Roteiro isolado de laboratório: o UPDATE será desfeito.
UPDATE VW_LIVROS_DESDE_2020
SET PRECO = PRECO + 5
WHERE ID = 1;
ROLLBACK;
```

Isso altera a linha de LIVRO visível pela view, se ela existir e satisfizer o filtro. PRECO NULL continua NULL ao somar 5. A operação ainda precisa de privilégios e deve respeitar as restrições da base.

### Uma view de relatório

```sql
CREATE OR ALTER VIEW VW_TOTAL_LIVROS_EDITORA (
    EDITORA_ID, QTD_LIVROS
) AS
SELECT l.EDITORA_ID, COUNT(*)
FROM LIVRO l
GROUP BY l.EDITORA_ID;
COMMIT;
```

Essa view não é automaticamente atualizável. “Inserir uma contagem” não determina quais livros seriam criados. Views com junções também exigem uma regra explícita para converter DML em operações nas bases.

### Tornar atualizável com triggers

Firebird permite triggers em views para implementar o encaminhamento. A documentação alerta: depois de definir triggers, não conte com a escrita automática na base; o programador assume essa responsabilidade. Implemente e teste as operações necessárias e não suponha que um trigger BEFORE apenas valide sem afetar esse mecanismo.

A interação com RETURNING também exige cuidado: valores gerados na tabela base não são necessariamente refletidos automaticamente no NEW da view. Não foi incluído um trigger genérico porque o esquema e as regras de escrita completas não foram fornecidos. **[NÃO CONFIRMADO — aplicação]** Nenhum encaminhamento por triggers foi testado neste banco. Fonte: [F4 — Updatable Views e ressalva de RETURNING](fontes.md).

## 5. WITH CHECK OPTION

### O problema do filtro sem verificação

Na VW_LIVROS_DESDE_2020 sem CHECK OPTION, a seguinte operação pode ser válida:

```sql
UPDATE VW_LIVROS_DESDE_2020
SET ANO = 2019
WHERE ID = 1;
ROLLBACK;
```

A linha pode passar a existir na tabela base e desaparecer da view. O filtro seleciona linhas; sozinho não obriga a versão alterada a continuar satisfazendo-o.

### Exigir que a linha permaneça no domínio exposto

```sql
CREATE OR ALTER VIEW VW_LIVROS_DESDE_2020 (
    ID, TITULO, EDITORA_ID, ANO, PRECO
) AS
SELECT l.ID, l.TITULO, l.EDITORA_ID, l.ANO, l.PRECO
FROM LIVRO l
WHERE l.ANO >= 2020
WITH CHECK OPTION;
COMMIT;
```

Agora o UPDATE para 2019 deve ser rejeitado quando atingir uma linha. INSERT ou UPDATE pela view precisa produzir dados compatíveis com o WHERE. DELETE não cria nova versão para validar; a opção não impede excluir uma linha visível.

**Pré-condições do teste:** existe LIVRO.ID = 1 e seu ANO atual é pelo menos 2020. Se não houver linha visível, UPDATE afeta zero linhas e não demonstra a verificação. Fontes: [F4 — WITH CHECK OPTION](fontes.md).

### Regras específicas e cuidado com NULL/default

1. Use a opção em view atualizável com WHERE na consulta principal.
2. Uma view sem WHERE não satisfaz a exigência documentada.
3. Subconsultas na definição de uma view WITH CHECK OPTION são vedadas; o catálogo contém subquery_err: “No subqueries permitted for VIEW WITH CHECK OPTION”.
4. A sintaxe publicada não inclui as variantes LOCAL e CASCADED de outros produtos.
5. A verificação acontece antes de a entrada chegar à relação base. Não dependa de trigger da tabela para corrigir um valor que já reprova no filtro.
6. O manual destaca que campos **da view** omitidos no INSERT são encaminhados como NULL à base com CHECK OPTION; os defaults dessas colunas não são aplicados como seriam sem a opção. Isso não autoriza generalizar a afirmação a toda coluna da tabela que nem aparece na view.
7. Se uma regra exigir preço conhecido, escreva PRECO IS NOT NULL explicitamente; não interprete NULL como zero.

Exemplo de filtro explícito:

```sql
CREATE OR ALTER VIEW VW_LIVROS_PRECO_VALIDO (
    ID, TITULO, EDITORA_ID, ANO, PRECO
) AS
SELECT l.ID, l.TITULO, l.EDITORA_ID, l.ANO, l.PRECO
FROM LIVRO l
WHERE l.PRECO IS NOT NULL AND l.PRECO >= 0
WITH CHECK OPTION;
COMMIT;
```

Não use a view como único meio de garantir PRECO >= 0 para toda a tabela. Uma restrição na base atende todos os caminhos de escrita; a view atende o acesso por sua interface. Fontes: [F4 e F10](fontes.md).

## 6. DDL, transação e inspeção no isql

Para estudar confirmação e reversão do DDL, em sessão sem trabalho pendente:

```sql
SET AUTODDL OFF;
CREATE VIEW VW_EDITORAS_AULA AS
SELECT e.ID, e.NOME
FROM EDITORA e;
COMMIT;

SHOW VIEW VW_EDITORAS_AULA;

DROP VIEW VW_EDITORAS_AULA;
ROLLBACK;
```

SHOW VIEW e SET AUTODDL são comandos do isql; não são instruções SQL genéricas para enviar por qualquer driver. Com AUTODDL OFF, o DROP do exemplo é desfeito e a view permanece. Para removê-la definitivamente depois, execute DROP VIEW seguido de COMMIT.

Com AUTODDL ON, padrão do isql, DDL bem-sucedido é confirmado automaticamente. Uma confirmação já realizada não será desfeita por um ROLLBACK posterior. Não misture ensaios de DDL com alterações de negócio pendentes. Fontes: [F4, F5 e F8](fontes.md).

## 7. Privilégios para criar e expor a view

A referência permite CREATE VIEW a administradores ou usuários com o privilégio CREATE VIEW. O criador se torna proprietário. Para um usuário não administrador, a definição também exige SELECT nas tabelas/views referidas e EXECUTE em procedures selecionáveis usadas.

Para permitir escrita pela view, o proprietário precisa dos direitos correspondentes nas bases. Para conceder os direitos da view a outros usuários, precisa desses privilégios nas bases WITH GRANT OPTION, condição atendida quando também é proprietário delas. Não confunda criar a definição com ter autorização para qualquer DML futuro. Fonte: [F4 — Who Can Create a View?](fontes.md).

**[NÃO CONFIRMADO — permissões]** Não foram feitas concessões nem criado usuário de teste.

## 8. Revisão antes de publicar uma view

Verifique a consulta, nomes e tipos expostos; decida se ela é de leitura ou escrita; confira restrições omitidas; avalie CHECK OPTION; teste permissões com o usuário consumidor. Ordene na consulta externa e registre a estratégia de alteração da interface.

**[NÃO CONFIRMADO — ambiente]** Privilégios reais, triggers existentes, dependências e comportamento do driver não foram inspecionados. Para os experimentos, use o banco didático e a definição integral acima. Continue em [transações](03-transacoes-tcl.md) e [exercícios](05-exercicios-com-gabarito.md).
