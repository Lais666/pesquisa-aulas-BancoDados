# Aula 08 — Subconsultas no Firebird 5

Referência: Firebird **5.0**, SQL Dialect **3**. Pesquisa em **07/12/2026**. Exemplos autorais; regras confrontadas com a documentação oficial. **[NÃO CONFIRMADO — execução]** Os exemplos não foram executados em um motor Firebird 5 nesta pesquisa. Isso não significa sintaxe desconhecida: as construções usadas estão documentadas. Tipos, restrições e dados reais não foram fornecidos.

## 1. Contrato do banco desta aula

Usaremos exclusivamente:

```text
ALUNO(MATRICULA, NOME)
LIVRO(ID, TITULO, EDITORA_ID, ANO, PRECO)
EDITORA(ID, NOME)
EMPRESTIMO(ID, MATRICULA, LIVRO_ID, DATA_EMP, DATA_DEV)
```

Hipóteses didáticas: MATRICULA identifica ALUNO; ID identifica cada uma das outras tabelas; EMPRESTIMO.MATRICULA referencia ALUNO; LIVRO_ID referencia LIVRO; EDITORA_ID referencia EDITORA. Matrículas são tratadas como texto; preços, como números decimais. DATA_DEV IS NULL significa empréstimo em aberto. PRECO e EDITORA_ID podem ser NULL. Não existe coluna de hierarquia nem de prazo de devolução nesse esquema.

**[HIPÓTESE — conferir no DDL real]** Chaves, tipos e nulabilidade acima não são fatos verificados do banco. Não reutilize diretamente scripts anteriores que usam ALUNO_ID, ID_LIVRO, ANO_PUBLICACAO ou VALOR_REPOSICAO.

## 2. O que uma subconsulta devolve?

Uma subconsulta é uma consulta dentro de outra instrução. O contexto decide a cardinalidade permitida:

| Contexto | Colunas | Linhas | Uso |
|---|---:|---:|---|
| Expressão escalar | 1 | zero ou uma | Comparar com uma média, buscar um atributo |
| IN / ANY / SOME / ALL | 1 | zero a muitas | Comparar com um conjunto |
| EXISTS | Uma ou mais | zero a muitas | Testar existência |
| Tabela derivada no FROM | Uma ou mais | zero a muitas | Consultar um resultado intermediário |
| CTE | Uma ou mais | zero a muitas | Nomear uma expressão da consulta |

Correlacionada é uma classificação de **dependência**, não de quantidade: ela usa uma coluna da consulta externa. Uma subconsulta pode ser escalar e correlacionada ao mesmo tempo. Fontes: [F1, F2 e F3](fontes.md).

## 3. Subconsulta escalar

### Comparação com agregado global

```sql
SELECT l.ID, l.TITULO, l.PRECO
FROM LIVRO l
WHERE l.PRECO > (SELECT AVG(x.PRECO) FROM LIVRO x)
ORDER BY l.ID;
```

AVG ignora preços NULL. Sem preços conhecidos, a média é NULL e a comparação não seleciona linhas. O agregado sem GROUP BY produz uma linha, mesmo com entrada vazia; COUNT retorna zero, mas AVG, MIN e MAX retornam NULL nesse caso.

### Coluna calculada por busca escalar

```sql
SELECT l.ID, l.TITULO,
       (SELECT e.NOME
        FROM EDITORA e
        WHERE e.ID = l.EDITORA_ID) AS NOME_EDITORA
FROM LIVRO l
ORDER BY l.ID;
```

A unicidade de EDITORA.ID deve garantir no máximo uma linha. Zero linhas resulta em NULL; duas ou mais linhas causam erro de cardinalidade. Se houver muitos livros, um LEFT JOIN também expressa essa busca e deve ser comparado pelo plano e pelas medições, sem presumir vencedor. Fonte: [F1 — Subqueries](fontes.md).

### Erro “multiple rows in singleton select”

Este exemplo é deliberadamente problemático:

```sql
-- ERRO INTENCIONAL se houver mais de um livro com preço conhecido:
SELECT l.ID, l.TITULO
FROM LIVRO l
WHERE l.PRECO > (
    SELECT x.PRECO FROM LIVRO x WHERE x.PRECO IS NOT NULL
);
```

Não basta selecionar uma coluna: é necessário produzir no máximo uma linha. O catálogo confirma sing_select_err, GDSCODE 335544652, SQLCODE -811. Não confunda esse erro com o de selecionar várias colunas em uma expressão escalar.

A correção depende da pergunta:

- Acima da média: use AVG.
- Acima de todos: use > ALL e decida o tratamento de NULL e conjunto vazio.
- Há algum preço menor: use > ANY.
- Procurar um único livro: filtre por uma chave única.
- Escolher o mais caro: limite com critério de ordenação determinístico.

```sql
SELECT l.ID,
       (SELECT FIRST 1 x.TITULO
        FROM LIVRO x
        WHERE x.PRECO IS NOT NULL
        ORDER BY x.PRECO DESC, x.ID) AS TITULO_MAIS_CARO
FROM LIVRO l;
```

FIRST 1 sem ORDER BY só oculta o problema de multiplicidade e não define qual linha será escolhida. Não use MIN ou MAX apenas para fazer uma inconsistência desaparecer. Fontes: [F1, F3 e F10](fontes.md).

## 4. IN: pertinência a um conjunto

```sql
SELECT a.MATRICULA, a.NOME
FROM ALUNO a
WHERE a.MATRICULA IN (
    SELECT em.MATRICULA
    FROM EMPRESTIMO em
    WHERE em.DATA_DEV IS NULL
)
ORDER BY a.MATRICULA;
```

Cada aluno externo aparece uma vez, mesmo que tenha vários empréstimos em aberto. Não é necessário DISTINCT na subconsulta para produzir esse efeito. IN aceita uma subconsulta de uma coluna; não use SELECT * se houver várias colunas. É equivalente a = ANY para esse tipo de comparação.

NULL exige lógica de três valores: ausência de correspondência com um NULL no conjunto pode produzir UNKNOWN. A forma NOT IN é particularmente perigosa; veja [erros e pegadinhas](04-erros-e-pegadinhas.md). Fontes: [F2 e F9](fontes.md).

## 5. EXISTS e NOT EXISTS

```sql
SELECT a.MATRICULA, a.NOME
FROM ALUNO a
WHERE EXISTS (
    SELECT 1
    FROM EMPRESTIMO em
    WHERE em.MATRICULA = a.MATRICULA
      AND em.DATA_DEV IS NULL
)
ORDER BY a.MATRICULA;
```

EXISTS verifica se há pelo menos uma linha. SELECT 1 documenta a intenção; SELECT * também é válido. Isso não justifica afirmar que SELECT 1 é sempre mais rápido: a lista projetada não é o teste de existência. Mesmo uma linha cuja projeção seja NULL satisfaz EXISTS.

```sql
SELECT l.ID, l.TITULO
FROM LIVRO l
WHERE NOT EXISTS (
    SELECT 1
    FROM EMPRESTIMO em
    WHERE em.LIVRO_ID = l.ID
)
ORDER BY l.ID;
```

Essa antijunção encontra livros nunca emprestados. EXISTS e NOT EXISTS retornam TRUE ou FALSE, não UNKNOWN. As comparações internas ainda obedecem às regras de NULL; uma igualdade com NULL não cria correspondência. Fonte: [F2](fontes.md).

## 6. ANY, SOME e ALL

Sintaxe confirmada, em notação de gramática — os sinais de alternativa não são SQL para copiar:

```text
expressao operador ANY  (SELECT uma_coluna ...)
expressao operador SOME (SELECT uma_coluna ...)
expressao operador ALL  (SELECT uma_coluna ...)
```

ANY e SOME são sinônimos: basta uma comparação verdadeira. ALL exige que todas sejam verdadeiras. Operadores usuais: =, <>, >, >=, < e <=.

```sql
-- Mais caro que pelo menos um livro da editora 1:
SELECT l.ID, l.TITULO, l.PRECO
FROM LIVRO l
WHERE l.PRECO > ANY (
    SELECT x.PRECO
    FROM LIVRO x
    WHERE x.EDITORA_ID = 1 AND x.PRECO IS NOT NULL
)
ORDER BY l.ID;
```

Substituir ANY por SOME preserva o resultado.

```sql
-- Mais caro que todos os preços conhecidos da editora 1:
SELECT l.ID, l.TITULO, l.PRECO
FROM LIVRO l
WHERE l.PRECO IS NOT NULL
  AND l.PRECO > ALL (
      SELECT x.PRECO
      FROM LIVRO x
      WHERE x.EDITORA_ID = 1 AND x.PRECO IS NOT NULL
  )
ORDER BY l.ID;
```

Se a editora não tiver nenhum preço conhecido, ALL sobre o conjunto vazio é TRUE. Se a regra exigir uma base de comparação, acrescente:

```sql
AND EXISTS (
    SELECT 1 FROM LIVRO x
    WHERE x.EDITORA_ID = 1 AND x.PRECO IS NOT NULL
)
```

Esse AND deve integrar o WHERE anterior, antes de ORDER BY; não é uma instrução independente.

| Comparações obtidas | ANY / SOME | ALL |
|---|---|---|
| Nenhuma, conjunto vazio | FALSE | TRUE |
| Pelo menos uma TRUE e nenhuma FALSE | TRUE | TRUE ou UNKNOWN, conforme haja UNKNOWN |
| Pelo menos uma FALSE e nenhuma TRUE | FALSE ou UNKNOWN | FALSE |
| Mistura de TRUE e FALSE | TRUE | FALSE |
| Só UNKNOWN, conjunto não vazio | UNKNOWN | UNKNOWN |

Regras mais diretas: ANY é TRUE se existir TRUE; sem TRUE, será UNKNOWN se houver UNKNOWN, senão FALSE. ALL é FALSE se existir FALSE; sem FALSE, será UNKNOWN se houver UNKNOWN, senão TRUE.

**Pegadinhas:** <> ANY não equivale a NOT IN; 10 <> ANY de {10, 20} é TRUE. A equivalência é <> ALL com NOT IN, inclusive na lógica de NULL. > ALL não pode ser trocado indiscriminadamente por > MAX: no conjunto vazio ALL dá TRUE, mas MAX dá NULL. Fontes: [F2 e F9](fontes.md).

## 7. Correlacionada: depende da linha externa

```sql
SELECT l.ID, l.TITULO, l.PRECO, l.EDITORA_ID
FROM LIVRO l
WHERE l.PRECO > (
    SELECT AVG(x.PRECO)
    FROM LIVRO x
    WHERE x.EDITORA_ID = l.EDITORA_ID
)
ORDER BY l.ID;
```

A pergunta é “acima da média da própria editora”. O alias l pertence à consulta externa; x, à interna. Livros com EDITORA_ID NULL não formam um grupo nessa igualdade, porque NULL = NULL não é TRUE.

Se a regra exigir tratar livros sem editora como um grupo único, use explicitamente:

```sql
WHERE x.EDITORA_ID IS NOT DISTINCT FROM l.EDITORA_ID
```

A alteração é semântica: não é uma correção automática. A explicação “executa uma vez por linha” é um modelo lógico útil, mas não uma promessa sobre o plano físico. O otimizador pode transformar a consulta. Fontes: [F1 e F2](fontes.md).

## 8. Tabela derivada: subconsulta no FROM

```sql
SELECT a.MATRICULA, a.NOME, d.QTD_ABERTOS
FROM ALUNO a
JOIN (
    SELECT em.MATRICULA, COUNT(*) AS QTD_ABERTOS
    FROM EMPRESTIMO em
    WHERE em.DATA_DEV IS NULL
    GROUP BY em.MATRICULA
) d ON d.MATRICULA = a.MATRICULA
WHERE d.QTD_ABERTOS >= 2
ORDER BY a.MATRICULA;
```

O agrupamento forma uma tabela intermediária com uma linha por matrícula. As colunas precisam ter nomes; dê alias a expressões e agregados. Se fornecer uma lista de aliases de coluna, forneça a lista completa. O alias da tabela derivada é opcional no Firebird, mas usado aqui para clareza e portabilidade.

Derivadas podem conter agregações, junções e outras subconsultas. Não presuma materialização ou persistência. Uma derivada comum não pode simplesmente acessar qualquer fonte irmã do FROM. No Firebird 5, LATERAL autoriza a referência a fontes anteriores:

```sql
SELECT a.MATRICULA, a.NOME, u.ID AS ULTIMO_EMPRESTIMO
FROM ALUNO a
LEFT JOIN LATERAL (
    SELECT FIRST 1 em.ID
    FROM EMPRESTIMO em
    WHERE em.MATRICULA = a.MATRICULA
    ORDER BY em.DATA_EMP DESC NULLS LAST, em.ID DESC
) u ON TRUE
ORDER BY a.MATRICULA;
```

O desempate por ID torna a escolha definida, supondo ID único. Fonte: [F3 — FROM e LATERAL](fontes.md).

## 9. CTE com WITH

```sql
WITH ABERTOS AS (
    SELECT em.MATRICULA, COUNT(*) AS QTD
    FROM EMPRESTIMO em
    WHERE em.DATA_DEV IS NULL
    GROUP BY em.MATRICULA
)
SELECT a.MATRICULA, a.NOME, COALESCE(ab.QTD, 0) AS QTD_ABERTOS
FROM ALUNO a
LEFT JOIN ABERTOS ab ON ab.MATRICULA = a.MATRICULA
ORDER BY a.MATRICULA;
```

WITH introduz definições da forma NOME [(COLUNAS)] AS (consulta), separadas por vírgula. Não coloque ponto e vírgula entre a CTE e o SELECT principal. O nome vale só para aquela instrução e pode ser referenciado mais de uma vez.

CTE não cria view persistente nem tabela temporária. Não há garantia geral de que será calculada uma única vez. No Firebird, uma definição de CTE não pode conter outro preâmbulo WITH próprio; organize múltiplas definições no mesmo preâmbulo. Referências entre CTEs não devem criar ciclos; recursão própria exige as regras seguintes. Fonte: [F3 §6.1.17](fontes.md).

## 10. WITH RECURSIVE no Firebird

Como BIBLIOTECA não tem uma relação pai–filho, o exemplo gera anos e depois os associa a LIVRO:

```sql
WITH RECURSIVE ANOS (ANO) AS (
    SELECT CAST(2020 AS INTEGER)
    FROM RDB$DATABASE
    UNION ALL
    SELECT a.ANO + 1
    FROM ANOS a
    WHERE a.ANO < 2026
)
SELECT a.ANO, COUNT(l.ID) AS QTD_LIVROS
FROM ANOS a
LEFT JOIN LIVRO l ON l.ANO = a.ANO
GROUP BY a.ANO
ORDER BY a.ANO;
```

A âncora produz 2020. O membro recursivo produz o próximo ano até 2026. RDB$DATABASE é a tabela de sistema usada para produzir uma única linha; SELECT sem FROM não é a forma utilizada nesta referência.

Regras documentadas:

1. RECURSIVE aparece logo depois de WITH.
2. Ao menos um membro não recursivo deve vir antes dos membros recursivos.
3. A ligação do membro recursivo usa UNION ALL.
4. Cada membro recursivo só pode fazer uma autorreferência, no FROM.
5. A referência recursiva não pode participar de outer join.
6. Não use DISTINCT, GROUP BY, HAVING ou funções agregadas no membro recursivo.
7. A profundidade máxima documentada é 1024; não use esse limite como condição de parada normal.
8. Tipos das colunas precisam ser compatíveis entre os membros. Para caminhos textuais, reserve largura suficiente com CAST na âncora.

O LEFT JOIN e a agregação do exemplo estão na consulta final, fora do membro recursivo. Não há sintaxe MAXRECURSION do SQL Server nesses exemplos. Fonte: [F3 — Recursive CTEs](fontes.md).

## 11. Escolher a ferramenta pela pergunta

| Pergunta | Construção inicial |
|---|---|
| Um valor único garantido? | Escalar |
| O valor pertence a um conjunto? | IN |
| Existe alguma linha relacionada? | EXISTS |
| Não existe relacionamento? | NOT EXISTS |
| Compara com algum ou todos? | ANY / SOME / ALL |
| Precisa agregar antes de juntar? | Derivada ou CTE |
| Quer nomear partes de uma instrução? | CTE |
| Há repetição por relação hierárquica ou sequência? | CTE recursiva com parada explícita |

Para desempenho, observe seletividade, volume, índices e plano. Não há confirmação de que EXISTS sempre supere IN, nem de que CTE sempre acelere uma consulta. **[NÃO CONFIRMADO — desempenho]** Não foi realizado benchmark. Próxima leitura: [views](02-views.md) e [exercícios](05-exercicios-com-gabarito.md).
