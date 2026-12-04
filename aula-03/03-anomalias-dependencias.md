# Aula 3 — Anomalias e dependências

## 1. Uma tabela pode funcionar e ainda causar problemas

Considere este recorte da planilha de biblioteca que será normalizada no [arquivo 04](04-normalizacao-1fn-2fn-3fn.md). Cada linha é um empréstimo; nomes e títulos são fictícios.

| ID_EMPRESTIMO | ID_ALUNO | NOME_ALUNO | ID_LIVRO | TITULO | ID_EDITORA | NOME_EDITORA |
| --- | --- | --- | --- | --- | --- | --- |
| 1001 | 1 | Ana Lima | 10 | Dados na Prática | 100 | Horizonte |
| 1002 | 2 | Bruno Reis | 10 | Dados na Prática | 100 | Horizonte |
| 1003 | 1 | Ana Lima | 20 | Redes em Ação | 200 | Farol |

O problema é misturar fatos de aluno, livro, editora e empréstimo. A repetição do ID_ALUNO como FK em vários empréstimos será necessária; a repetição do nome atual do aluno em cada empréstimo é que cria manutenção redundante.

## 2. Três anomalias

| Anomalia | Situação concreta | Consequência | Solução no modelo final |
| --- | --- | --- | --- |
| Inserção | Cadastrar o livro 30 antes do primeiro empréstimo | A planilha exige inventar empréstimo ou preencher linha incompleta | Inserir diretamente em LIVRO |
| Atualização | Corrigir a editora 100 de “Horizonte” para “Horizonte Técnica” em apenas uma linha | O mesmo código passa a ter dois nomes | Atualizar uma linha de EDITORA |
| Exclusão | Apagar o único empréstimo do livro 20 | Perdem-se também título e vínculo com editora, se só existirem ali | Excluir empréstimo não apaga LIVRO nem EDITORA |

A anomalia de inserção não significa que o comando INSERT sempre falha: significa que o desenho obriga inserir um fato irrelevante ou incompleto para registrar outro fato. Na exclusão, a perda indesejada é de informação adicional. Codd já exemplificava essas dificuldades e a recuperação de dados por junção após decomposição. [Codd, 1971, seções 2 e 3](https://forum.thethirdmanifesto.com/wp-content/uploads/asgarosforum/987737/00-efc-further-normalization.pdf).

## 3. Dependência funcional — DF

**X → Y** significa: se duas linhas têm o mesmo X, devem ter o mesmo Y em todo estado válido do banco. X é o determinante; Y é determinado por X.

Explicação para a turma: “Sabendo o código do aluno, consigo saber qual nome de cadastro está associado a ele”.

No recorte da aula:

- ID_ALUNO → MATRICULA, NOME_ALUNO.
- MATRICULA → ID_ALUNO, NOME_ALUNO, pois matrícula é candidata.
- ID_LIVRO → ISBN, TITULO, ID_EDITORA.
- ISBN → ID_LIVRO, TITULO, ID_EDITORA, sob as premissas do catálogo.
- ID_EDITORA → NOME_EDITORA.
- ID_AUTOR → NOME_AUTOR.
- ID_EMPRESTIMO → ID_ALUNO, ID_LIVRO, DT_EMPRESTIMO, DT_PREVISTA, DT_DEVOLUCAO.

Não vale ID_ALUNO → ID_LIVRO: um aluno pode tomar vários livros. Não vale ID_LIVRO → ID_AUTOR: um livro pode ter vários autores. Não vale NOME_ALUNO → ID_ALUNO: nomes podem repetir.

DF é uma regra do domínio, não uma coincidência observada em três linhas. Ver um único livro por aluno hoje não prova que isso será obrigatório amanhã.

## 4. Dependência total e parcial

Considere a tabela de autoria achatada:

| ID_LIVRO | ID_AUTOR | TITULO | NOME_AUTOR |
| --- | --- | --- | --- |
| 10 | 1 | Dados na Prática | Lia Costa |
| 10 | 2 | Dados na Prática | Rui Alves |
| 20 | 3 | Redes em Ação | Bia Luz |

A chave é (ID_LIVRO, ID_AUTOR), no recorte sem ISBN. TITULO depende apenas de ID_LIVRO; NOME_AUTOR depende apenas de ID_AUTOR. São **dependências parciais**: atributos não primos dependem de parte própria de uma chave candidata composta.

Dependência **total** exige a chave inteira: se incluíssemos ORDEM_AUTORIA, a posição de um autor naquele livro dependeria do par, sob uma regra que permita ordens diferentes em livros diferentes. Saber só o autor ou só o livro não determina essa posição.

Um atributo **primo** participa de alguma chave candidata. “Não primo” significa que não participa de nenhuma. Essa distinção evita analisar apenas a primária. Adicionar ID_AUTORIA não elimina as dependências parciais do par candidato.

## 5. Dependência transitiva

Na planilha:

ID_EMPRESTIMO → ID_ALUNO → NOME_ALUNO.

O nome depende do empréstimo por intermédio do aluno. Outro caso:

ID_LIVRO → ID_EDITORA → NOME_EDITORA.

O nome da editora é um fato sobre a editora, não sobre o livro. Deixe ID_EDITORA em LIVRO e coloque o nome em EDITORA.

Para explicar a 3FN neste exemplo, procuramos caminhos da chave a um atributo não primo passando por um determinante que não é superchave. Nem toda cadeia de setas representa violação de 3FN: uma cadeia passando por outra chave candidata pode ser legítima.

## 6. Dependência funcional não é chave estrangeira

| Pergunta | DF | FK |
| --- | --- | --- |
| O que expressa? | Um conjunto de atributos determina outro | Um valor referencia uma chave existente |
| Exemplo | ID_ALUNO → NOME | EMPRESTIMO.ID_ALUNO → ALUNO.ID_ALUNO como referência |
| Como é usada? | Analisar redundância e formas normais | Impedir referências inválidas no SGBD |

A seta de referência do diagrama não deve ser confundida com a seta de DF. Uma FK não diz que um aluno tem apenas um empréstimo.

## 7. Decompor com critério

Separe fatos e mantenha atributos de ligação. Uma boa decomposição permite recompor os dados sem criar combinações espúrias (**junção sem perda**) e, quando possível, verificar as DFs nas tabelas separadas (**preservação de dependências**). Dividir colunas aleatoriamente pode perder essas propriedades.

O exemplo completo, com as mesmas pessoas e livros, segue no [arquivo 04](04-normalizacao-1fn-2fn-3fn.md). Elmasri/Navathe trata DFs, normalização e algoritmos de projeto nos capítulos 14 e 15; Date aborda DFs e formas normais nos capítulos 11 a 13. As edições e limites da consulta estão em [fontes.md](fontes.md).

Consulta complementar primária: [slides de Elmasri/Navathe, 5ª edição, capítulo 10, slides 7–20](https://www.cs.purdue.edu/homes/bb/cs448_Spring2014/lecture-files/pdf/ch10-Functional%20Dependencies%20and%20Normalization%20for%20Relational%20Databases.pdf), sobre significado dos atributos, anomalias, DFs e propriedades da decomposição.
