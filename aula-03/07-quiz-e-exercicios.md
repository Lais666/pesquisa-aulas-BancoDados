# Aula 3 — Quiz e exercícios com gabarito

**SENAI · Desenvolvimento de Sistemas · Firebird 5**

As questões têm uma única alternativa correta. Aplicação sugerida: responder primeiro sem consultar o gabarito e justificar em dupla.

## Parte A — 15 perguntas de múltipla escolha

### 1. Onde colocar a FK em EDITORA 1:N LIVRO?

A. Em EDITORA, contendo uma lista de livros.  
B. Em LIVRO, referenciando EDITORA.  
C. Somente em AUTOR.  
D. Nenhuma FK é necessária.

### 2. Qual estrutura representa LIVRO N:N AUTOR?

A. AUTOR1 e AUTOR2 em LIVRO.  
B. Uma coluna com nomes separados por vírgula.  
C. Uma FK única em EDITORA.  
D. LIVRO_AUTOR com FKs para LIVRO e AUTOR.

### 3. O que define uma chave candidata?

A. Um conjunto mínimo de atributos que identifica unicamente cada linha.  
B. Qualquer coluna cujo nome começa com ID.  
C. O primeiro campo de uma tabela.  
D. Um índice criado para acelerar uma consulta.

### 4. Qual é a PK adequada para uma associação sem duplicação de autoria?

A. Apenas ID_LIVRO.  
B. Apenas ID_AUTOR.  
C. O par (ID_LIVRO, ID_AUTOR).  
D. NOME_AUTOR, porque toda pessoa tem nome.

### 5. Por que manter UNIQUE(MATRICULA) quando há ID_ALUNO como PK?

A. Para impedir um aluno de ter vários empréstimos.  
B. Para impedir duas linhas de aluno com a mesma matrícula.  
C. Para tornar NOME obrigatório.  
D. Para gerar a matrícula automaticamente.

### 6. Alterar o nome de uma editora em só parte das linhas redundantes é:

A. Anomalia de atualização.  
B. Dependência multivalorada obrigatoriamente válida.  
C. Uma ação ON DELETE.  
D. Uma normalização completa.

### 7. O que caracteriza dependência funcional X → Y?

A. X precisa ser uma FK.  
B. X e Y sempre têm o mesmo tipo SQL.  
C. X precisa ser uma única coluna.  
D. Linhas com o mesmo X devem ter o mesmo Y em todo estado válido.

### 8. Em R(ID_LIVRO, ID_AUTOR, TITULO), com PK do par e ID_LIVRO → TITULO:

A. TITULO depende totalmente da chave composta.  
B. A presença de PK garante 3FN.  
C. Há dependência parcial de TITULO.  
D. TITULO é obrigatoriamente uma chave candidata.

### 9. Qual situação contraria a 1FN no recorte da aula?

A. NOME armazenado como texto.  
B. AUTORES com vários pares código–nome na mesma célula.  
C. Uma tabela com duas colunas.  
D. Uma FK repetida em várias linhas.

### 10. Uma tabela em 1FN está em 2FN quando:

A. Não há atributo não primo dependente de parte própria de qualquer candidata composta.  
B. Todas as colunas são numéricas.  
C. Possui um ID, independentemente das outras candidatas.  
D. Tem no máximo duas FKs.

### 11. ID_LIVRO → ID_EDITORA → NOME_EDITORA sugere:

A. Eliminar toda FK de LIVRO.  
B. Copiar o nome em todas as linhas de autoria.  
C. Juntar ALUNO e AUTOR.  
D. Separar EDITORA, mantendo ID_EDITORA em LIVRO.

### 12. No Firebird 5, uma coluna com UNIQUE, sem NOT NULL:

A. É automaticamente uma PK.  
B. Nunca aceita NULL.  
C. Pode aceitar vários NULLs.  
D. Só aceita valores gerados por identity.

### 13. O que faz ON DELETE NO ACTION quando um pai ainda possui filhos que o referenciam?

A. Não propaga exclusão; a operação falha se invalidar a FK.  
B. Apaga todos os filhos.  
C. Remove a restrição.  
D. Aceita os órfãos até a próxima consulta.

### 14. Um campo opcional ANO_PUBLICACAO com CHECK(ANO_PUBLICACAO >= 1450):

A. Rejeita NULL porque todo CHECK implica NOT NULL.  
B. Aceita NULL, pois UNKNOWN não é rejeitado pelo CHECK.  
C. Preenche NULL com 1450 automaticamente.  
D. Cria uma FK para uma tabela de anos.

### 15. Qual prática é adequada para desnormalizar?

A. Fazer isso sempre antes de conhecer os requisitos.  
B. Retirar todas as chaves para reduzir custo.  
C. Duplicar nomes sem definir atualização.  
D. Medir o gargalo e definir fonte da verdade e sincronização.

## Gabarito comentado do quiz

| Questão | Resposta | Explicação |
| --- | --- | --- |
| 1 | B | O lado N guarda a referência à linha do lado 1. |
| 2 | D | A associativa representa um par por vínculo e suporta vários autores e livros. |
| 3 | A | Candidata é uma superchave sem atributo dispensável. |
| 4 | C | A combinação identifica o vínculo; cada componente isolado pode repetir. |
| 5 | B | Surrogate identifica a linha, mas a candidata de negócio também precisa ser protegida. |
| 6 | A | O mesmo fato passa a apresentar valores conflitantes após atualização incompleta. |
| 7 | D | DF é uma regra válida para todos os estados permitidos, não coincidência da amostra. |
| 8 | C | TITULO depende apenas de ID_LIVRO, parte da candidata composta. |
| 9 | B | A célula contém um grupo de valores que deve virar relação própria neste domínio. |
| 10 | A | A 2FN elimina dependências parciais de atributos não primos em todas as candidatas. |
| 11 | D | O nome descreve a editora e é transitivo em relação à chave do livro. |
| 12 | C | UNIQUE de uma coluna não torna o preenchimento obrigatório no Firebird. |
| 13 | A | NO ACTION mantém a validação e impede referência inválida. |
| 14 | B | CHECK rejeita FALSE; obrigatoriedade exige NOT NULL. |
| 15 | D | Redundância planejada exige evidência de ganho e mecanismo para evitar divergência. |

## Parte B — Três exercícios de normalização

Para cada exercício: declare o significado da linha e as candidatas; aponte anomalias e DFs; mostre as tabelas até 3FN com PKs e FKs; explique como reconstruir os dados. Os exemplos abaixo são independentes do caso central da biblioteca.

### Exercício 1 — Matrícula em cursos

Regras: um aluno pode cursar vários cursos; só existe uma matrícula de cada aluno por curso neste recorte. Curso tem um único professor responsável. Cada professor possui um nome de cadastro, não necessariamente exclusivo. IDs são os únicos identificadores garantidos.

| ID_ALUNO | NOME_ALUNO | ID_CURSO | NOME_CURSO | ID_PROFESSOR | NOME_PROFESSOR | NOTA |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Ana | 10 | SQL | 7 | Lia | 8,0 |
| 1 | Ana | 20 | Redes | 8 | Rui | 9,0 |
| 2 | Bruno | 10 | SQL | 7 | Lia | 7,5 |

Perguntas: qual é a chave? Onde há dependências parciais e transitivas? O que acontece ao excluir a última matrícula do curso 20?

### Gabarito 1

Uma linha representa a matrícula de um aluno em um curso. Única candidata: (ID_ALUNO, ID_CURSO).

DFs: ID_ALUNO → NOME_ALUNO; ID_CURSO → NOME_CURSO, ID_PROFESSOR; ID_PROFESSOR → NOME_PROFESSOR; (ID_ALUNO, ID_CURSO) → NOTA.

A entrada já está em 1FN. Há dependências parciais do nome do aluno e dos dados do curso. A dependência de NOME_PROFESSOR por ID_CURSO é transitiva via ID_PROFESSOR. Não se pode cadastrar curso sem matrícula; excluir a única matrícula do curso 20 perde seus dados na tabela original.

Em 2FN:

- ALUNO(ID_ALUNO PK, NOME).
- CURSO_2(ID_CURSO PK, NOME, ID_PROFESSOR, NOME_PROFESSOR).
- MATRICULA(ID_ALUNO PK/FK, ID_CURSO PK/FK, NOTA), PK do par.

Em 3FN, separar professor de CURSO_2:

**ALUNO**

| ID_ALUNO (PK) | NOME |
| --- | --- |
| 1 | Ana |
| 2 | Bruno |

**PROFESSOR**

| ID_PROFESSOR (PK) | NOME |
| --- | --- |
| 7 | Lia |
| 8 | Rui |

**CURSO**

| ID_CURSO (PK) | NOME | ID_PROFESSOR (FK) |
| --- | --- | --- |
| 10 | SQL | 7 |
| 20 | Redes | 8 |

**MATRICULA — PK (ID_ALUNO, ID_CURSO), ambos também FKs**

| ID_ALUNO | ID_CURSO | NOTA |
| --- | --- | --- |
| 1 | 10 | 8,0 |
| 1 | 20 | 9,0 |
| 2 | 10 | 7,5 |

Reconstrução: MATRICULA JOIN ALUNO por ID_ALUNO, JOIN CURSO por ID_CURSO, JOIN PROFESSOR por ID_PROFESSOR. As ligações a chaves recuperam os nomes correspondentes, sem multiplicação indevida sob as regras declaradas. NOTA poderia ser NUMERIC(4,2) com CHECK entre 0 e 10; nulabilidade depende de admitir avaliação pendente.

### Exercício 2 — Pedidos com grupo repetitivo

Regras: cada pedido pertence a um cliente, pode conter vários produtos e não repete o mesmo produto em dois itens. Nome de produto é cadastral. PRECO_PRATICADO é o preço negociado naquele item; pode mudar entre pedidos e **não** é determinado somente pelo produto.

| ID_PEDIDO | DATA | ID_CLIENTE | NOME_CLIENTE | ITENS: (ID_PRODUTO, NOME, QTD, PRECO_PRATICADO) |
| --- | --- | --- | --- | --- |
| 501 | 2026-11-01 | 1 | Ana | (10, Teclado, 2, 80,00); (20, Mouse, 1, 40,00) |
| 502 | 2026-11-02 | 2 | Bruno | (10, Teclado, 1, 75,00) |

Perguntas: transforme em 1FN; identifique a candidata da relação achatada; leve a 3FN sem perder o preço histórico.

### Gabarito 2

Na entrada há uma linha por pedido com lista de itens. Após expansão em 1FN, cada linha representa um item de pedido, com candidata (ID_PEDIDO, ID_PRODUTO).

**PEDIDO_ITEM_1 — 1FN**

| ID_PEDIDO | DATA | ID_CLIENTE | NOME_CLIENTE | ID_PRODUTO | NOME_PRODUTO | QTD | PRECO_PRATICADO |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 501 | 2026-11-01 | 1 | Ana | 10 | Teclado | 2 | 80,00 |
| 501 | 2026-11-01 | 1 | Ana | 20 | Mouse | 1 | 40,00 |
| 502 | 2026-11-02 | 2 | Bruno | 10 | Teclado | 1 | 75,00 |

DFs: ID_PEDIDO → DATA, ID_CLIENTE; ID_CLIENTE → NOME_CLIENTE; ID_PRODUTO → NOME_PRODUTO; (ID_PEDIDO, ID_PRODUTO) → QTD, PRECO_PRATICADO.

Em 2FN: PEDIDO_2(ID_PEDIDO PK, DATA, ID_CLIENTE, NOME_CLIENTE), PRODUTO(ID_PRODUTO PK, NOME), ITEM_PEDIDO(ID_PEDIDO PK/FK, ID_PRODUTO PK/FK, QTD, PRECO_PRATICADO). Em 3FN, extrair CLIENTE de PEDIDO_2.

**CLIENTE**

| ID_CLIENTE (PK) | NOME |
| --- | --- |
| 1 | Ana |
| 2 | Bruno |

**PEDIDO**

| ID_PEDIDO (PK) | DATA | ID_CLIENTE (FK) |
| --- | --- | --- |
| 501 | 2026-11-01 | 1 |
| 502 | 2026-11-02 | 2 |

**PRODUTO**

| ID_PRODUTO (PK) | NOME |
| --- | --- |
| 10 | Teclado |
| 20 | Mouse |

**ITEM_PEDIDO — PK (ID_PEDIDO, ID_PRODUTO), ambos FKs**

| ID_PEDIDO | ID_PRODUTO | QTD | PRECO_PRATICADO |
| --- | --- | --- | --- |
| 501 | 10 | 2 | 80,00 |
| 501 | 20 | 1 | 40,00 |
| 502 | 10 | 1 | 75,00 |

PRECO_PRATICADO continua no item porque depende do par no negócio definido. Transferi-lo para PRODUTO apagaria a diferença histórica de 80,00 para 75,00. A junção ITEM_PEDIDO → PEDIDO → CLIENTE e ITEM_PEDIDO → PRODUTO recupera a 1FN.

Anomalias da versão achatada: não cadastrar produto sem item; alterar parcialmente nome de cliente; perder dados do pedido ao remover o último item. Na implementação, QTD pode ser INTEGER CHECK(QTD > 0) e preço NUMERIC(10,2) CHECK(PRECO_PRATICADO >= 0), ambos NOT NULL.

### Exercício 3 — PK simples não resolve transitividade

Regras: cada funcionário pertence a um departamento. Cada departamento possui um gerente; cada gerente tem um nome e pode gerenciar mais de um departamento. IDs são os únicos identificadores garantidos; nomes não são únicos.

| ID_FUNCIONARIO | NOME_FUNCIONARIO | ID_DEPARTAMENTO | NOME_DEPARTAMENTO | ID_GERENTE | NOME_GERENTE |
| --- | --- | --- | --- | --- | --- |
| 1 | Ana | 10 | TI | 100 | Lia |
| 2 | Bruno | 10 | TI | 100 | Lia |
| 3 | Carla | 20 | Compras | 200 | Rui |

Perguntas: a tabela já está em 2FN? Está em 3FN? Demonstre a decomposição e o caso de exclusão problemática.

### Gabarito 3

Uma linha representa um funcionário e seu departamento atual. A candidata ID_FUNCIONARIO é simples; não há outras candidatas no enunciado. A tabela está em 1FN e 2FN, mas não em 3FN.

DFs: ID_FUNCIONARIO → NOME_FUNCIONARIO, ID_DEPARTAMENTO; ID_DEPARTAMENTO → NOME_DEPARTAMENTO, ID_GERENTE; ID_GERENTE → NOME_GERENTE.

Há caminhos transitivos da chave para nomes de departamento e gerente. Se Carla sair e sua linha for apagada, a tabela original perde também os dados do departamento Compras e seu vínculo com Rui.

Resultado em 3FN:

**FUNCIONARIO**

| ID_FUNCIONARIO (PK) | NOME | ID_DEPARTAMENTO (FK) |
| --- | --- | --- |
| 1 | Ana | 10 |
| 2 | Bruno | 10 |
| 3 | Carla | 20 |

**DEPARTAMENTO**

| ID_DEPARTAMENTO (PK) | NOME | ID_GERENTE (FK) |
| --- | --- | --- |
| 10 | TI | 100 |
| 20 | Compras | 200 |

**GERENTE**

| ID_GERENTE (PK) | NOME |
| --- | --- |
| 100 | Lia |
| 200 | Rui |

Ligações: FUNCIONARIO.ID_DEPARTAMENTO → DEPARTAMENTO.ID_DEPARTAMENTO; DEPARTAMENTO.ID_GERENTE → GERENTE.ID_GERENTE. ID_GERENTE não deve ser UNIQUE em DEPARTAMENTO, pois um gerente pode gerenciar vários departamentos. A junção pelas duas FKs recompõe as três linhas iniciais. Se gerentes forem também funcionários do mesmo cadastro, outro modelo pode usar referência a FUNCIONARIO; isso demanda regras adicionais e não é exigido neste exercício.

## Critérios de correção

| Critério | Evidência esperada |
| --- | --- |
| Significado e candidatas | Identificação da linha e unicidade baseada no enunciado |
| Dependências | Setas corretas, sem inferir regras só pela amostra |
| Formas normais | Distinção entre grupos, parcialidade e transitividade |
| Decomposição | Fatos em relações apropriadas, sem perder atributos |
| Integridade | PKs, FKs e unicidade compatíveis com as regras |
| Reconstrução | Junções pelas chaves, sem combinações espúrias |
| Justificativa | Anomalia concreta resolvida e limites reconhecidos |

Questões e exercícios são autorais, construídos para esta aula. Fundamentação: [Codd, 1971](https://forum.thethirdmanifesto.com/wp-content/uploads/asgarosforum/987737/00-efc-further-normalization.pdf) e [Firebird 5, restrições](https://firebirdsql.org/file/documentation/chunk/en/refdocs/fblangref50/fblangref50-ddl-table.html). Leituras de Elmasri/Navathe, Heuser e Date: [fontes.md](fontes.md).
