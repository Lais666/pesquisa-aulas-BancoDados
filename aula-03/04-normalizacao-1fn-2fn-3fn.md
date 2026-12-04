# Aula 3 — Normalização: da planilha de biblioteca à 3FN

## 1. Objetivo e contexto histórico

Normalizar é analisar dependências e decompor relações para reduzir redundância problemática e anomalias. Não é simplesmente “criar mais tabelas”.

O artigo de 1970 introduziu o modelo relacional e a forma normal inicial. O relatório RJ909 de 31/08/1971 desenvolveu 2FN e 3FN; há referências à publicação posterior de 1972, que não deve ser confundida com a data do relatório. [Codd, 1970](https://research.ibm.com/publications/a-relational-model-of-data-for-large-shared-data-banks), [Codd, 1971, texto original](https://forum.thethirdmanifesto.com/wp-content/uploads/asgarosforum/987737/00-efc-further-normalization.pdf).

Este é **um único exemplo**, evoluindo de uma planilha para seis tabelas. Dados fictícios. Em todas as etapas:

- Um empréstimo possui exatamente um aluno e um livro.
- Um livro corresponde a uma edição catalográfica, com ISBN único e uma editora.
- Cada livro do exemplo tem pelo menos um autor; autoria não depende de quem o empresta.
- Um autor pode escrever vários livros. Nomes e títulos não são únicos.
- ID_ALUNO e MATRICULA são candidatas; ID_LIVRO e ISBN são candidatas.
- Datas de empréstimo e previsão são obrigatórias; devolução pode ser NULL.
- A chave de empréstimo é ID_EMPRESTIMO. O mesmo aluno pode pegar o mesmo livro novamente.
- O exemplo não controla exemplares físicos. Consulte as [premissas de mapeamento](01-modelo-logico-mapeamento.md).

## 2. Etapa zero — Planilha desnormalizada

A célula AUTORES guarda uma lista de pares (código, nome). Os códigos ISBN abaixo têm formato e dígito verificador de ISBN-13, mas são valores ilustrativos, sem afirmação de registro editorial real.

| ID_EMPRESTIMO | ID_ALUNO | MATRICULA | NOME_ALUNO | ID_LIVRO | ISBN | TITULO | ID_EDITORA | NOME_EDITORA | AUTORES | DT_EMPRESTIMO | DT_PREVISTA | DT_DEVOLUCAO |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1001 | 1 | A001 | Ana Lima | 10 | 9786500000016 | Dados na Prática | 100 | Horizonte | (1, Lia Costa); (2, Rui Alves) | 2026-11-01 | 2026-11-08 | 2026-11-07 |
| 1002 | 2 | A002 | Bruno Reis | 10 | 9786500000016 | Dados na Prática | 100 | Horizonte | (1, Lia Costa); (2, Rui Alves) | 2026-11-10 | 2026-11-17 | NULL |
| 1003 | 1 | A001 | Ana Lima | 20 | 9786500000023 | Redes em Ação | 200 | Farol | (3, Bia Luz) | 2026-11-12 | 2026-11-19 | NULL |

Problemas: autores agrupados em uma célula; dados cadastrais repetidos a cada operação; livro sem empréstimo sem lugar próprio. Trocar a lista por AUTOR1, AUTOR2 e AUTOR3 apenas cria um limite artificial.

## 3. Etapa 1 — Primeira Forma Normal (1FN)

**Ideia prática:** um valor por atributo no domínio definido, sem grupos repetitivos ou relações aninhadas no recorte tabular adotado. Atomicidade depende do domínio e das operações: um nome completo não precisa ser separado em palavras para satisfazer 1FN.

Extraímos a lista de autoria para uma relação própria. Como autoria pertence ao livro, a tabela de autoria tem uma linha por par livro–autor, e não por empréstimo–autor. Essa escolha usa a regra do negócio; não é uma separação arbitrária.

### EMPRESTIMO_1 — chave ID_EMPRESTIMO

| ID_EMPRESTIMO | ID_ALUNO | MATRICULA | NOME_ALUNO | ID_LIVRO | DT_EMPRESTIMO | DT_PREVISTA | DT_DEVOLUCAO |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1001 | 1 | A001 | Ana Lima | 10 | 2026-11-01 | 2026-11-08 | 2026-11-07 |
| 1002 | 2 | A002 | Bruno Reis | 10 | 2026-11-10 | 2026-11-17 | NULL |
| 1003 | 1 | A001 | Ana Lima | 20 | 2026-11-12 | 2026-11-19 | NULL |

### CATALOGO_AUTORIA_1 — chave primária (ID_LIVRO, ID_AUTOR)

| ID_LIVRO | ISBN | TITULO | ID_EDITORA | NOME_EDITORA | ID_AUTOR | NOME_AUTOR |
| --- | --- | --- | --- | --- | --- | --- |
| 10 | 9786500000016 | Dados na Prática | 100 | Horizonte | 1 | Lia Costa |
| 10 | 9786500000016 | Dados na Prática | 100 | Horizonte | 2 | Rui Alves |
| 20 | 9786500000023 | Redes em Ação | 200 | Farol | 3 | Bia Luz |

A outra candidata de CATALOGO_AUTORIA_1 é (ISBN, ID_AUTOR). ID_LIVRO sozinho não identifica a linha porque pode haver vários autores. O catálogo do livro 10 não é duplicado pelo segundo empréstimo: o par (10,1) ocorre uma vez nesta tabela.

As duas tabelas estão em 1FN. EMPRESTIMO_1 já está em 2FN, pois sua única candidata é simples; ainda tem dependências transitivas. CATALOGO_AUTORIA_1 não está em 2FN, porque título e nome do autor dependem de partes da chave composta.

**Reconstrução:** junte EMPRESTIMO_1 a CATALOGO_AUTORIA_1 por ID_LIVRO; surgem cinco linhas atômicas, duas para 1001, duas para 1002 e uma para 1003. Agrupar os autores de cada empréstimo reconstrói a visualização da planilha. As duas linhas de um empréstimo com dois autores não são dois empréstimos diferentes.

## 4. Etapa 2 — Segunda Forma Normal (2FN)

**Regra:** estar em 1FN e não ter atributo não primo dependente de parte própria de qualquer chave candidata composta. [Codd, 1971, seção 2.5](https://forum.thethirdmanifesto.com/wp-content/uploads/asgarosforum/987737/00-efc-further-normalization.pdf).

Em CATALOGO_AUTORIA_1:

- ID_LIVRO → ISBN, TITULO, ID_EDITORA, NOME_EDITORA.
- ISBN → ID_LIVRO, TITULO, ID_EDITORA, NOME_EDITORA.
- ID_AUTOR → NOME_AUTOR.

Título e dados da editora não precisam do autor para serem determinados. Nome do autor não precisa do livro. Separamos esses fatos.

### EMPRESTIMO_2 — igual a EMPRESTIMO_1, chave ID_EMPRESTIMO

| ID_EMPRESTIMO | ID_ALUNO | MATRICULA | NOME_ALUNO | ID_LIVRO | DT_EMPRESTIMO | DT_PREVISTA | DT_DEVOLUCAO |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1001 | 1 | A001 | Ana Lima | 10 | 2026-11-01 | 2026-11-08 | 2026-11-07 |
| 1002 | 2 | A002 | Bruno Reis | 10 | 2026-11-10 | 2026-11-17 | NULL |
| 1003 | 1 | A001 | Ana Lima | 20 | 2026-11-12 | 2026-11-19 | NULL |

### LIVRO_2 — PK ID_LIVRO; candidata alternativa ISBN

| ID_LIVRO | ISBN | TITULO | ID_EDITORA | NOME_EDITORA |
| --- | --- | --- | --- | --- |
| 10 | 9786500000016 | Dados na Prática | 100 | Horizonte |
| 20 | 9786500000023 | Redes em Ação | 200 | Farol |

### AUTOR — PK ID_AUTOR

| ID_AUTOR | NOME |
| --- | --- |
| 1 | Lia Costa |
| 2 | Rui Alves |
| 3 | Bia Luz |

### LIVRO_AUTOR — PK (ID_LIVRO, ID_AUTOR)

| ID_LIVRO | ID_AUTOR |
| --- | --- |
| 10 | 1 |
| 10 | 2 |
| 20 | 3 |

Todas estão em 2FN. Em LIVRO_AUTOR não há atributo não primo para depender parcialmente da chave. AUTOR e LIVRO_AUTOR já satisfazem 3FN. EMPRESTIMO_2 ainda repete dados de aluno; LIVRO_2 ainda guarda nome de editora.

**Por que o problema não desapareceu?** Com PK simples não há parte própria não vazia da PK para explicar a dependência parcial, mas podem existir dependências transitivas. Além disso, a análise geral precisa examinar candidatas alternativas: PK simples não assegura 2FN se houver outra candidata composta com dependências parciais.

## 5. Etapa 3 — Terceira Forma Normal (3FN)

**Explicação inicial:** além de 2FN, remova deste exemplo os dados não primos determinados por outro atributo que não é superchave.

- ID_EMPRESTIMO → ID_ALUNO → MATRICULA, NOME_ALUNO.
- ID_LIVRO → ID_EDITORA → NOME_EDITORA.
- ISBN → ID_EDITORA → NOME_EDITORA.

Separe ALUNO e EDITORA. As colunas de ligação permanecem como FKs.

### ALUNO — PK ID_ALUNO; candidata alternativa MATRICULA

| ID_ALUNO | MATRICULA | NOME |
| --- | --- | --- |
| 1 | A001 | Ana Lima |
| 2 | A002 | Bruno Reis |

### EDITORA — PK ID_EDITORA

| ID_EDITORA | NOME |
| --- | --- |
| 100 | Horizonte |
| 200 | Farol |

### LIVRO — PK ID_LIVRO; candidata alternativa ISBN; FK ID_EDITORA

| ID_LIVRO | ISBN | TITULO | ID_EDITORA |
| --- | --- | --- | --- |
| 10 | 9786500000016 | Dados na Prática | 100 |
| 20 | 9786500000023 | Redes em Ação | 200 |

### AUTOR — PK ID_AUTOR, mantida da etapa anterior

| ID_AUTOR | NOME |
| --- | --- |
| 1 | Lia Costa |
| 2 | Rui Alves |
| 3 | Bia Luz |

### LIVRO_AUTOR — PK composta; as duas colunas também são FKs

| ID_LIVRO | ID_AUTOR |
| --- | --- |
| 10 | 1 |
| 10 | 2 |
| 20 | 3 |

### EMPRESTIMO — PK ID_EMPRESTIMO; FKs ID_ALUNO e ID_LIVRO

| ID_EMPRESTIMO | ID_ALUNO | ID_LIVRO | DT_EMPRESTIMO | DT_PREVISTA | DT_DEVOLUCAO |
| --- | --- | --- | --- | --- | --- |
| 1001 | 1 | 10 | 2026-11-01 | 2026-11-08 | 2026-11-07 |
| 1002 | 2 | 10 | 2026-11-10 | 2026-11-17 | NULL |
| 1003 | 1 | 20 | 2026-11-12 | 2026-11-19 | NULL |

Agora é possível cadastrar aluno, livro, autor e editora sem criar empréstimo. Corrigir o nome de uma editora altera uma linha. Remover um empréstimo não remove o livro.

O dicionário acrescentará apenas atributos de implementação e documentação — como ATIVO, EMAIL, ANO_PUBLICACAO e OBSERVACAO — com dependências da respectiva chave. Eles não são novas etapas da normalização.

### Definição mais precisa e menção a BCNF

Para toda DF não trivial X → A, a 3FN exige que **X seja superchave ou A seja atributo primo**. A explicação “não depender de outro campo não chave” é apenas uma aproximação útil em exemplos simples.

A **Forma Normal de Boyce–Codd (BCNF)** exige que todo determinante de DF não trivial seja superchave; ela elimina a exceção de atributo primo admitida na 3FN. Sob as DFs declaradas, as seis tabelas finais também atendem BCNF. Isso não prova atendimento a todas as formas normais superiores nem substitui a análise de outros tipos de dependência.

Referência para aprofundar as distinções: Date, capítulos 11–13, e Elmasri/Navathe, capítulos 14–15, identificados em [fontes.md](fontes.md). [Sumário oficial de Elmasri/Navathe](https://www.pearson.de/media/muster/toc/toc_9781292097626.pdf).

## 6. Conferência: nenhuma informação foi perdida?

```sql
SELECT E.ID_EMPRESTIMO, A.MATRICULA, A.NOME AS ALUNO,
       L.TITULO, ED.NOME AS EDITORA, AU.NOME AS AUTOR,
       E.DT_EMPRESTIMO, E.DT_PREVISTA, E.DT_DEVOLUCAO
FROM EMPRESTIMO E
JOIN ALUNO A ON A.ID_ALUNO = E.ID_ALUNO
JOIN LIVRO L ON L.ID_LIVRO = E.ID_LIVRO
JOIN EDITORA ED ON ED.ID_EDITORA = L.ID_EDITORA
JOIN LIVRO_AUTOR LA ON LA.ID_LIVRO = L.ID_LIVRO
JOIN AUTOR AU ON AU.ID_AUTOR = LA.ID_AUTOR
ORDER BY E.ID_EMPRESTIMO, AU.ID_AUTOR;
```

Para os dados mostrados, o resultado tem cinco linhas porque o livro 10 possui dois autores. Para contar empréstimos, consulte EMPRESTIMO ou use uma estratégia que evite multiplicar operações pela autoria; COUNT(*) após essa junção não retornaria três.

Cada extração usa uma ligação cujo determinante identifica os dados separados: ID_ALUNO para ALUNO, ID_EDITORA para EDITORA, ID_LIVRO para LIVRO e ID_AUTOR para AUTOR. Assim, sob as regras declaradas, as junções recuperam os fatos originais sem combinações espúrias. As DFs relevantes podem ser controladas nas relações correspondentes.

O catálogo exige autoria no exemplo, mas duas FKs em LIVRO_AUTOR só asseguram a validade dos pares: não obrigam todo livro a ter autor. Se forem permitidos livros sem autor, use LEFT JOIN na consulta de relatório para não ocultá-los e revise a regra de cadastro.

## 7. Quando desnormalizar

Desnormalizar é introduzir redundância deliberada depois de compreender um modelo normalizado e medir uma necessidade. Pode ser útil em relatórios frequentes, cargas analíticas ou agregados custosos. Menos junções não asseguram melhor desempenho.

No caso da biblioteca, um painel pode manter um resumo de quantidade de empréstimos por dia. Antes disso:

1. Meça a consulta com volume representativo.
2. Revise filtros, plano e índices existentes.
3. Tente consulta ou view sobre a base normalizada; uma view comum não é, por si só, armazenamento redundante.
4. Se persistir o gargalo, defina a tabela de resumo e sua fonte da verdade.
5. Defina atualização transacional ou rotina de recomposição, atraso aceitável e responsável.
6. Teste divergência, recuperação e custo de escrita.

Duplicar NOME_ALUNO em EMPRESTIMO apenas para evitar uma junção cria uma obrigação de sincronização. Se o requisito for guardar o nome usado no momento do empréstimo, trata-se de um fato histórico com semântica própria, a ser nomeado e documentado como tal.

Leituras complementares solicitadas: [DevMedia: normalização e desnormalização](https://www.devmedia.com.br/normalizacao-e-desnormalizacao-de-dados/24345) e [Wikipedia: visão geral de normalização](https://en.wikipedia.org/wiki/Database_normalization). São fontes secundárias de apoio; as definições adotadas se apoiam nas referências primárias e bibliográficas indicadas em [fontes.md](fontes.md).
