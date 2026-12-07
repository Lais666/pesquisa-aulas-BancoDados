# Aula 07 — Erros, pegadinhas e diagramas de Venn

## Ambiguidade: erro real documentado

Consulta autoral incorreta, pois NOME existe em ALUNO e AUTOR:

```sql
SELECT NOME
FROM ALUNO a
CROSS JOIN AUTOR au;
```

O catálogo oficial do Firebird 5 registra:

```text
SQLCODE: -204
GDSCODE: 336003085
Símbolo: dsql_ambiguous_field_name
Ambiguous field name between @1 and @2
```

Essa é a mensagem real parametrizada do catálogo, não uma captura inventada de execução. @1 e @2 são substituídos pelos contextos envolvidos. **[NÃO CONFIRMADO]** O texto integral apresentado por um cliente para a consulta acima não foi capturado em Firebird 5 local. [F4, apêndice B.2](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-appx02-sqlcodes.html)

Correção autoral:

```sql
SELECT a.NOME AS ALUNO, au.NOME AS AUTOR
FROM ALUNO a
CROSS JOIN AUTOR au;
```

Qualificar resolve a ambiguidade, mas não torna esse produto cartesiano um relacionamento de empréstimos. Firebird também rejeita coluna homônima não qualificada em INNER JOIN com ON; USING/NATURAL permitem a referência não qualificada à coluna mesclada de ligação. [F1, §6.1.4.6](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html)

## Misturar vírgula e JOIN

Exemplo autoral propositalmente inválido:

```sql
SELECT a.NOME, l.TITULO
FROM ALUNO a, LIVRO l
JOIN EMPRESTIMO em ON em.MATRICULA = a.MATRICULA
WHERE em.ID_LIVRO = l.ID_LIVRO;
```

O ON desse JOIN não enxerga a fonte a separada pela vírgula. A referência documenta para esse padrão a mensagem “Column does not belong to referenced table”. Reescreva tudo explicitamente:

```sql
SELECT a.NOME, l.TITULO
FROM ALUNO a
JOIN EMPRESTIMO em ON em.MATRICULA = a.MATRICULA
JOIN LIVRO l ON l.ID_LIVRO = em.ID_LIVRO;
```

Fonte: [F1, §6.1.4.4.2](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html). A mensagem completa do cliente para este exemplo não foi testada.

## Revisão de equívocos frequentes

| Equívoco | Correção e fundamento |
|---|---|
| “Todo WHERE depois de LEFT vira INNER” | Só filtros que rejeitam as linhas sem correspondência produzem esse efeito; ver [S1](https://stackoverflow.com/questions/354070/sql-join-what-is-the-difference-between-where-clause-and-on-clause/354095). |
| “DT_DEVOLUCAO IS NULL acha quem nunca emprestou” | Pode achar empréstimo em aberto; use identificador não nulo da linha direita como marcador de ausência. Dedução do exemplo de [03](03-outer-joins.md). |
| “COUNT(*) dá zero para aluno sem empréstimo no LEFT” | Conta a linha estendida; use COUNT(em.ID_EMPRESTIMO), supondo PK. [F3](https://www.firebirdsql.org/docs/chunk/en/refdocs/fblangref50/fblangref50-aggfuncs-general.html) |
| “NATURAL descobre PK e FK” | Descobre nomes comuns, não intenção de relacionamento. [F1, §6.1.4.3](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html) |
| “NULL = NULL é verdadeiro” | Igualdade não faz essa correspondência; use os predicados apropriados. [F1, §6.1.4.5](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html) |
| “DISTINCT conserta qualquer JOIN” | Pode esconder a projeção repetida e não corrige ligação errada; raciocínio autoral sobre os pares de [02](02-inner-join.md). |
| “A ordem escrita é a ordem executada” | O otimizador pode reorganizar operações preservando o resultado. [B2](https://blog.jooq.org/a-probably-incomplete-comprehensive-guide-to-the-many-different-ways-to-join-tables-in-sql/) |

## Venn: utilidade limitada e crítica

O artigo visual de Alvin Alexander é exemplo da popular representação de JOINs com círculos. Pode servir como lembrete de quais lados preservar, depois que o aluno já domina correspondências. Isso é uma recomendação pedagógica desta pesquisa, não uma regra de SQL. [D1](https://alvinalexander.com/photos/sql-select-joins-as-venn-diagrams-unions/)

A crítica de Lukas Eder: Venn representa operações entre conjuntos de elementos comparáveis; JOIN constrói pares e combina colunas. Sua proposta são diagramas de linhas correspondentes. [B1](https://blog.jooq.org/say-no-to-venn-diagrams-when-explaining-joins/)

A discussão no Stack Overflow examina precisamente a validade da interpretação dos círculos como conjuntos de linhas das tabelas. É debate técnico complementar, não especificação do Firebird. [S3](https://stackoverflow.com/questions/61685512/is-it-appropriate-to-use-venn-diagrams-to-depict-sql-joins-where-the-tables-are)

Contraexemplo autoral de multiplicidade:

```text
Esquerda                  Direita
A1: chave 7               B1: chave 7
A2: chave 7               B2: chave 7
                           B3: chave 7

ON esquerda.chave = direita.chave
Resultado: A1-B1, A1-B2, A1-B3, A2-B1, A2-B2, A2-B3
```

São seis pares, apesar de haver apenas duas linhas à esquerda e três à direita. Uma “interseção de linhas” não explica isso. Tampouco explica que cada linha resultante tem colunas dos dois lados. Este exemplo é criação didática baseada na semântica de correspondência.

Proposta para a sala: desenhe as linhas e os seis conectores; para LEFT, acrescente uma linha esquerda sem conectores e mostre a saída com NULL à direita. Para CROSS, conecte todas as linhas, inclusive chaves diferentes. Não explique FULL como simples UNION de tabelas: as colunas, os pares e a multiplicidade importam. [B1](https://blog.jooq.org/say-no-to-venn-diagrams-when-explaining-joins/)

## Crítica das próprias fontes

O IBExpert começa sua seção OUTER JOIN com uma frase que descreve apenas linhas correspondentes, contradizendo a preservação detalhada logo abaixo; há também parêntese solto e ORDERBY em um exemplo. A referência oficial consultada, em §6.1.4.2.1, comenta que um LEFT incluiria não compradores, mas mantém um filtro s.year no WHERE: esse exemplo também exige crítica. Pela regra do filtro, linhas sem venda são removidas. Use o filtro no ON quando quiser preservar o cliente. Fontes confrontadas: [I1](https://www.ibexpert.net/ibe/index.php?n=Doc.JOIN), [F1](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html), [S1](https://stackoverflow.com/questions/354070/sql-join-what-is-the-difference-between-where-clause-and-on-clause/354095).

O artigo clássico de Jeff Atwood apresenta tabelas de entrada e saída ao lado dos círculos e reconhece que CROSS JOIN não cabe bem em Venn. Use essas tabelas para discutir a limitação, em vez de tratar a ilustração como definição formal. [D2](https://blog.codinghorror.com/a-visual-explanation-of-sql-joins/)

A resposta de S3 usa JOIN sem ON em seu contraexemplo: essa forma não deve ser transcrita como SQL Firebird. Aqui, o produto cartesiano é escrito explicitamente com CROSS JOIN. A conclusão pedagógica deve ser separada da validade da sintaxe de cada dialeto.

