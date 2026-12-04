# Fontes — Aula 06: funções, agregação e conjuntos no Firebird 5

Pesquisa web realizada em **04/12/2026**. Material em português; fontes em inglês, português e espanhol.

## 1. Método e limites

1. As regras específicas de versão foram conferidas na **Firebird 5.0 Language Reference**, em firebirdsql.org.
2. IBExpert, blog Firebird SQL, blog do autor do jOOQ e relatos do Stack Overflow foram consultados para explicações, contraste e evidência de diagnóstico.
3. O comportamento inteiro de AVG foi confrontado com o código-fonte oficial da tag **v5.0.3**.
4. Livros foram pesquisados no catálogo oficial e na página editorial do IBPhoenix. O IBExpert atribui parte de seu material histórico de SELECT a The Firebird Book. Isso é uma referência indireta, não leitura integral do livro.
5. Os exemplos, enunciados e gabaritos foram elaborados para o esquema recebido. Resultados de conjuntos artificiais são **previsões deduzidas** das regras, não saídas de execução.
6. [NÃO CONFIRMADO] Execução em servidor Firebird 5 e na BIBLIOTECA real; não foram disponibilizados banco, DDL ou dados.
7. [NÃO CONFIRMADO] Tipos, restrições, relações de AUTOR/ALUNO, prazo de devolução e significado de datas nulas. Hipóteses didáticas estão sinalizadas.
8. [NÃO CONFIRMADO] Conteúdo integral dos livros e eventuais números de página sobre as funções desta aula. Nenhuma regra de versão 5 foi atribuída a página de livro não acessada.

As citações locais em cada arquivo apontam para URLs deste catálogo. Uma citação ao final de tabela cobre as linhas da tabela; exemplos SQL autorais indicam a regra usada. Trechos literais foram mantidos mínimos; a explicação é uma síntese própria.

## 2. Documentação oficial — fonte normativa da aula

| ID | Fonte/URL | Seções usadas e evidência |
|---|---|---|
| OF01 | [CURRENT_DATE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-contextvars-current-date.html) | §12.2: DATE, fuso da sessão e estabilidade em PSQL |
| OF02 | [CURRENT_TIMESTAMP](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-contextvars-current-timestamp.html) | §12.5: WITH TIME ZONE, precisão, LOCALTIMESTAMP |
| OF03 | [Date and Time Functions](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-datetime.html) | §8.4: DATEADD, DATEDIFF, EXTRACT, limites e calendário |
| OF04 | [Mathematical Functions](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-math.html) | §8.2: ABS, CEILING, FLOOR, MOD, POWER, ROUND, TRUNC |
| OF05 | [String and Binary Functions](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-string.html) | §8.3: funções de texto, preenchimento, posição e concatenação com NULL |
| OF06 | [Type Casting Functions](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-casting.html) | §8.5.1: CAST e literais de data/hora |
| OF07 | [Conditional Functions](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions-conditional.html) | §8.9: COALESCE, NULLIF e IIF |
| OF08 | [Common Language Elements](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-commons.html) | §4.1.3.1: CASE simples e pesquisado |
| OF09 | [General-purpose Aggregate Functions](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-aggfuncs-general.html) | §9.2: AVG, COUNT, LIST, MAX, MIN, SUM e tipos |
| OF10 | [Data Manipulation Statements](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-dml.html) | §6.1: JOIN/WHERE; §6.1.6 GROUP BY/HAVING; §6.1.9 UNION; §6.1.10 ORDER BY |
| OF11 | [SQLCODE and GDSCODE](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-appx02-sqlcodes.html) | Apêndice B.2: erros 335544822, 335544823 e 335544824 |
| OF12 | [Firebird Null Guide](https://www.firebirdsql.org/file/documentation/html/en/firebirddocs/nullguide/firebird-null-guide.html) | Capítulos de agregação, agrupamento, comparação e conversão de NULL; regras cruzadas com a referência 5 |
| OF13 | [Language Reference 5 — PDF](https://firebirdsql.org/file/documentation/pdf/en/refdocs/fblangref50/firebird-50-language-reference.pdf) | Consulta cruzada de AVG, LIST e literais de data; [página 77 do PDF consultado](https://firebirdsql.org/file/documentation/pdf/en/refdocs/fblangref50/firebird-50-language-reference.pdf#page=77) para a proibição de DATE TODAY; preferir seções por nome, pois paginação pode mudar |
| OF14 | [Language Reference 5 — HTML integral](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html) | Consulta cruzada da restrição de ordenação em UNION |
| OF15 | [Built-in Scalar Functions](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-functions.html) | Índice de contexto do capítulo 8 |
| OF16 | [Aggregate Functions](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-aggfuncs.html) | Contexto do capítulo 9; FILTER é uma extensão útil, não necessária aos exercícios |

Os PDFs e HTMLs são apresentações da mesma documentação, não fontes independentes. O Null Guide contém histórico de versões: detalhes específicos desta aula foram cruzados com a referência 5.

## 3. Código-fonte oficial

| ID | URL | O que foi verificado |
|---|---|---|
| COD01 | [FirebirdSQL/firebird — v5.0.3, AggNodes.cpp](https://raw.githubusercontent.com/FirebirdSQL/firebird/v5.0.3/src/dsql/AggNodes.cpp) | `AvgAggNode::aggExecute`, linhas 682–712 da versão consultada: ramo de divisão inteira do acumulador pela contagem |

O código é evidência da implementação na tag indicada. A tabela de tipos da referência 5 sustenta a regra didática geral; não se presumiu que todo tipo numérico produz média inteira.

## 4. IBExpert

| ID | URL | Uso e cuidado |
|---|---|---|
| IB01 | [Aggregate functions](https://www.ibexpert.net/ibe/index.php?n=Doc.AggregateFunctions) | Definição de agregação e funções usuais |
| IB02 | [Converting to and from NULL](https://www.ibexpert.net/ibe/pmwiki.php?n=Doc.ConvertingToAndFromNULL) | Confronto do uso de COALESCE e NULLIF; material histórico |
| IB03 | [Data retrieval](https://www.ibexpert.net/ibe/index.php?n=Doc.DataRetrieval) | WHERE/HAVING, compatibilidade de UNION e referência indireta a The Firebird Book |
| IB04 | [IBExpert and Firebird Documentation — PDF de 2008](https://www.ibexpert.net/download/IBExpert%20PDF%20documentation%202008/ibe_doc.pdf) | Consulta histórica de HAVING e LPAD; não usado como autoridade exclusiva para Firebird 5 |

A data antiga de parte do conteúdo importa: regras do material antigo não substituem a documentação atual da versão-alvo.

## 5. Blogs técnicos

| ID | URL | Uso e limite |
|---|---|---|
| BL01 | [Firebird SQL — La función LIST(), 26/03/2013](https://firebird21.wordpress.com/2013/03/26/la-funcion-list/) | Exemplo didático de LIST por grupo; a ressalva sobre ordem é da referência 5 |
| BL02 | [Lukas Eder — A Beginner’s Guide to the True Order of SQL Operations](https://blog.jooq.org/a-beginners-guide-to-the-true-order-of-sql-operations/) | Explicação do autor do jOOQ sobre ordem sintática, lógica e física; adaptada ao Firebird com as regras oficiais |

BL02 é uma fonte primária da explicação conceitual de seu autor, não documentação específica do Firebird. O material não importou regras de aliases de outros produtos.

## 6. Stack Overflow — relatos primários de erro

| ID | URL | Evidência consultada |
|---|---|---|
| SO01 | [How to use GROUP BY in Firebird?](https://stackoverflow.com/questions/19171901/how-to-use-group-by-in-firebird) | SQL inválido e mensagem com “select list”; confrontados com OF11 |
| SO02 | [Firebird can't recognize calculated column in group by clause](https://stackoverflow.com/questions/34999585/firebird-cant-recognize-calculated-column-in-group-by-clause) | Caso mais complexo envolvendo subconsulta e agrupamento; não convertido em regra geral sem a referência oficial |
| SO03 | [Porque não consigo agrupar dados nessa query?](https://pt.stackoverflow.com/questions/522163/porque-n%C3%A3o-consigo-agrupar-dados-nessa-query/522195) | Relato em português do mesmo erro e ausência de coluna no GROUP BY |

A mensagem real do arquivo 07 foi transcrita de SO01. O código e o símbolo foram confirmados no catálogo oficial 5. Não se afirmou que o relato antigo foi executado no Firebird 5.

## 7. Livros e evidência editorial

| ID | Referência e URL | Estado de consulta |
|---|---|---|
| LV01 | Helen Borrie, **The Firebird Book: A Reference for Database Developers**, Apress, 2004, ISBN 9781590592793 — [catálogo oficial](https://www.firebirdsql.org/en/books/) | Metadados e escopo histórico conferidos; conteúdo integral não acessado |
| LV02 | Helen Borrie, **The Firebird Book, 2nd Edition** — [IBPhoenix, página editorial](https://www.ibphoenix.com/products/publications/fbook/) | Autoria, escopo e disponibilidade editorial conferidos |
| LV03 | [IBPhoenix — produto The Firebird Book, 2nd Edition PDF](https://shop.ibphoenix.com/p/firebird-book-2nd-edition-pdf/) | Página comercial localizada; não foi realizado checkout/download integral |
| LV04 | [Catálogo de livros em português do projeto Firebird](https://firebirdsql.org/pt/books/) | Consulta bibliográfica complementar |

[NÃO CONFIRMADO] Páginas internas sobre cada função nos livros acima. A pesquisa bibliográfica e a referência indireta IB03 não permitem alegar leitura integral. As diferenças de versão, como CURRENT_TIMESTAMP com fuso e tipos ampliados de agregação, foram sustentadas por OF02/OF09, não pelos livros antigos.

## 8. Conclusões da verificação cruzada

| Ponto sensível | Evidência decisiva | Tratamento no material |
|---|---|---|
| AVG inteiro | OF09 + COD01 | Converter a entrada antes da média |
| Erro de GROUP BY | OF11 + SO01 | Mensagem real, SQLCODE e GDSCODE |
| LIST e ordem | OF09 | Não prometer ordem nem solução por pré-ordenação |
| CURRENT_TIMESTAMP com fuso | OF02 | Diferenciar de LOCALTIMESTAMP |
| Alias em HAVING | OF10 | Repetir a expressão agregada |
| ORDER BY em UNION | OF10 | Posição no UNION direto; nome na consulta externa |
| NULL na agregação | OF09 + OF12 + IB02 | Diferenciar contar linhas, contar valores e substituir por zero |

## 9. Arquivos produzidos

1. [Funções de data e hora](01-funcoes-data-hora.md)
2. [Funções matemáticas](02-funcoes-matematicas.md)
3. [Strings e NULL](03-funcoes-string-e-null.md)
4. [Agregação](04-agregacao.md)
5. [GROUP BY e HAVING](05-group-by-having.md)
6. [UNION](06-union.md)
7. [Erros e pegadinhas](07-erros-e-pegadinhas.md)
8. [20 exercícios com gabarito](08-exercicios-com-gabarito.md)
