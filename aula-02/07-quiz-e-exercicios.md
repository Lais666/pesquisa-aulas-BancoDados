# Aula 2 — Quiz e exercícios com gabarito

**Material avaliativo autoral.** Referencial: [Chen](https://doi.org/10.1145/320434.320440), [Heuser](https://projbd.heuser.pro.br/), [Elmasri e Navathe](https://www.pearson.com/en-us/subject-catalog/p/fundamentals-of-database-systems/P200000003546) e os demais textos desta pasta. As respostas usam as regras expressas em cada enunciado.

## Parte A — Quiz de múltipla escolha

Cada questão tem **uma única alternativa correta**.

### 1. Qual decisão pertence principalmente à modelagem conceitual?

A) Escolher um índice para melhorar uma consulta.  
B) Definir que todo empréstimo pertence a exatamente um aluno.  
C) Configurar a porta do servidor Firebird.  
D) Escolher o diretório dos arquivos do banco.

### 2. Qual afirmação distingue MER e DER?

A) MER só serve para Firebird.  
B) DER é sempre um script SQL.  
C) MER é o modelo de conceitos e restrições; DER é sua representação gráfica.  
D) DER representa apenas processos e fluxos de execução.

### 3. Em ALUNO, o registro “matrícula A017, Ana Souza” representa:

A) Uma instância do tipo de entidade ALUNO.  
B) Uma nova notação de modelagem.  
C) Um relacionamento ternário.  
D) Um atributo derivado.

### 4. Qual situação caracteriza uma entidade fraca no sentido clássico?

A) Uma entidade com poucos atributos.  
B) Uma tabela sem índice de desempenho.  
C) Uma entidade opcional em qualquer relacionamento.  
D) DEPENDENTE identificado pela matrícula do responsável junto com seu número dentro da família.

### 5. ENDERECO é decomposto em logradouro, número e cidade. Sua classificação é:

A) Multivalorado, necessariamente.  
B) Composto.  
C) Derivado, necessariamente.  
D) Chave parcial, necessariamente.

### 6. Um aluno pode ter vários telefones. Na convenção Chen estendida usual, como representar esse atributo?

A) Losango duplo.  
B) Retângulo duplo.  
C) Elipse dupla.  
D) Linha de herança.

### 7. Qual é o melhor exemplo de atributo derivado?

A) Matrícula atribuída pela escola.  
B) Nome informado pelo aluno.  
C) Código atribuído à editora.  
D) Idade calculada a partir do nascimento e de uma data de referência.

### 8. FUNCIONARIO supervisiona FUNCIONARIO, com papéis supervisor e supervisionado. Na terminologia introdutória, o relacionamento é:

A) Unário ou recursivo.  
B) Ternário porque há dois papéis e uma ação.  
C) Sempre 1:1, independentemente das regras.  
D) Um atributo composto.

### 9. Cada livro tem uma editora; uma editora pode publicar vários livros. A cardinalidade máxima EDITORA–LIVRO é:

A) N:N.  
B) 1:1.  
C) 1:N.  
D) Um relacionamento ternário.

### 10. Um LIVRO participa de ESCREVE com par (1,N), na convenção min–máx por participação adotada nesta aula. Isso significa que:

A) Todo autor escreve exatamente um livro.  
B) Todo livro possui ao menos um autor, podendo possuir vários.  
C) Todo livro possui zero autores.  
D) Cada livro tem exatamente N autores, sendo N um número previamente fixado.

### 11. Em Crow's Foot, um círculo combinado com o pé de galinha junto a EMPRESTIMO indica:

A) Exatamente um empréstimo por ocorrência da entidade oposta.  
B) Relacionamento identificador obrigatório.  
C) Atributo composto do empréstimo.  
D) Zero ou muitos empréstimos por ocorrência da entidade oposta.

### 12. Na biblioteca, um aluno pode retirar o mesmo livro em datas diferentes. Qual identificador proposto admite esse histórico?

A) Número único do empréstimo.  
B) Apenas o par aluno–livro, sem distinguir a ocorrência.  
C) Apenas o nome do aluno.  
D) Apenas o título do livro.

### 13. USUARIO tem subtipos ALUNO e SERVIDOR. Todo usuário pertence a algum desses subtipos, e uma pessoa pode pertencer aos dois. A especialização é:

A) Parcial e disjunta.  
B) Total e disjunta.  
C) Total e sobreposta.  
D) Parcial e sobreposta.

### 14. Por que três relacionamentos binários podem não substituir um ternário?

A) Porque binários não admitem atributos.  
B) Porque os pares podem perder a informação sobre qual combinação dos três realmente ocorreu.  
C) Porque ternários são sempre 1:1:1.  
D) Porque o Firebird proíbe tabelas com três referências.

### 15. Qual afirmação sobre AUTOR–LIVRO N:N está correta?

A) É proibido no modelo conceitual.  
B) Obriga armazenar os nomes dos autores em uma lista textual.  
C) Deve ser convertido em especialização.  
D) Pode permanecer no conceitual e originar uma relação associativa no modelo lógico relacional.

## Gabarito comentado do quiz

| Questão | Resposta | Explicação |
|---|---|---|
| 1 | B | A regra descreve o domínio; índice, porta e diretório são decisões de implementação ou operação |
| 2 | C | O modelo expressa significado e restrições; o diagrama comunica esse modelo |
| 3 | A | A017 identifica uma ocorrência particular, enquanto ALUNO nomeia o tipo |
| 4 | D | A identificação exige a chave do proprietário e uma chave parcial local |
| 5 | B | Os componentes têm significado próprio; decomposição não equivale a multiplicidade |
| 6 | C | Elipse dupla é a convenção usual para atributo multivalorado |
| 7 | D | A idade resulta de cálculo e depende da data de referência |
| 8 | A | Um mesmo tipo participa em papéis diferentes; a cardinalidade exige uma regra separada |
| 9 | C | Uma editora pode estar ligada a muitos livros; cada livro está ligado a uma editora |
| 10 | B | O par define o mínimo e o máximo de participações de cada livro na autoria |
| 11 | D | O círculo indica mínimo zero e a ramificação indica máximo muitos na entidade marcada |
| 12 | A | O número distingue eventos repetidos para o mesmo aluno e livro |
| 13 | C | Total significa que todos estão cobertos; sobreposta permite pertencer aos dois subtipos |
| 14 | B | Conhecer os pares não garante preservar o fato conjunto fornecedor–peça–projeto |
| 15 | D | N:N é válido no conceitual; o mapeamento relacional introduz a estrutura associativa |

**Distribuição das respostas:** 1-B, 2-C, 3-A, 4-D, 5-B, 6-C, 7-D, 8-A, 9-C, 10-B, 11-D, 12-A, 13-C, 14-B, 15-D.

## Parte B — Três exercícios de modelagem

Em cada exercício, entregar: entidades e identificadores; atributos; DER em notação declarada; mínimos e máximos nos dois sentidos; regras adicionais que o desenho não expressa. Não é necessário escrever SQL.

### Exercício 1 — Cursos de extensão

A escola cadastra ALUNO com matrícula única e nome, e TURMA com código único, descrição e data de início. Um aluno pode não estar matriculado ou frequentar várias turmas. Uma turma pode ainda estar vazia ou receber vários alunos. Cada matrícula registra data de inscrição e nota final opcional. Nesta atividade, um aluno pode ter no máximo uma matrícula em cada turma.

**Tarefas:** modelar a associação com seus atributos, indicar sua identificação e explicar como seria o mapeamento relacional.

#### Gabarito 1

- ALUNO: matrícula (identificador), nome.
- TURMA: código_turma (identificador), descrição, data_início.
- MATRICULA: entidade associativa, identificada pelo par (ALUNO, TURMA), com data_inscrição e nota_final opcional.
- Para um ALUNO: 0..N MATRICULAS. Para uma MATRICULA: 1..1 ALUNO.
- Para uma TURMA: 0..N MATRICULAS. Para uma MATRICULA: 1..1 TURMA.

```mermaid
erDiagram
    ALUNO ||--o{ MATRICULA : realiza
    TURMA ||--o{ MATRICULA : recebe
```

É equivalente, no conceitual, representar ALUNO–TURMA N:N com atributos no relacionamento. No lógico, MATRICULA recebe as referências a ALUNO e TURMA e o par constitui uma chave candidata, escolhida como PK nesta solução.

**Regra adicional:** não duplicar o par aluno–turma. Se for usado número artificial de matrícula na associação, preservar a unicidade do par. Nota ainda não atribuída não é igual a nota zero.

### Exercício 2 — Dependentes e supervisão

Uma empresa cadastra FUNCIONARIO com matrícula única, nome e nascimento. Cada funcionário pode ter zero ou vários dependentes. Cada DEPENDENTE pertence a exatamente um funcionário e tem número sequencial único apenas dentro desse funcionário, nome e nascimento. Um funcionário pode supervisionar zero ou vários funcionários; cada funcionário pode ter zero ou um supervisor. Ninguém pode supervisionar a si próprio, e a hierarquia não pode conter ciclos.

**Tarefas:** representar a entidade fraca, sua identificação e o relacionamento recursivo com papéis.

#### Gabarito 2

- FUNCIONARIO é forte: matrícula (identificador), nome, nascimento.
- DEPENDENTE é fraca: número_sequencial (chave parcial), nome e nascimento.
- Identificador completo de DEPENDENTE: (matrícula do funcionário proprietário, número_sequencial).
- Para um FUNCIONARIO: 0..N DEPENDENTES. Para um DEPENDENTE: 1..1 FUNCIONARIO proprietário.
- No relacionamento SUPERVISIONA: para um funcionário no papel supervisor, 0..N supervisionados; para um funcionário no papel supervisionado, 0..1 supervisor.

```mermaid
erDiagram
    FUNCIONARIO ||--o{ DEPENDENTE : identifica
    FUNCIONARIO o|--o{ FUNCIONARIO : supervisiona
```

O Mermaid acima comunica cardinalidades, mas não substitui o símbolo Chen de entidade fraca. Em Chen, usar retângulo duplo em DEPENDENTE, losango duplo no relacionamento identificador, chave parcial com sublinhado tracejado e participação total de DEPENDENTE.

**Regras adicionais:** “não supervisionar a si próprio” e “não formar ciclos” precisam ser registradas e verificadas além da cardinalidade. Não usar o nome do dependente como chave parcial: irmãos podem ter nomes iguais, e o requisito já forneceu o número local.

### Exercício 3 — Biblioteca com exemplares e usuários especializados

Uma biblioteca registra PUBLICACAO com código único, título e ISBN opcional. Publicações podem estar cadastradas sem cópias físicas. Cada EXEMPLAR tem tombo global único e estado de conservação e pertence a exatamente uma publicação.

A biblioteca cadastra USUARIO com código único e nome. Todo usuário é ALUNO, SERVIDOR ou ambos. ALUNO tem matrícula escolar e SERVIDOR tem matrícula funcional. Cada tipo de matrícula é único no seu respectivo subtipo. Cada EMPRESTIMO possui número único, retirada, previsão e devolução opcional, envolve exatamente um usuário e um exemplar e preserva histórico. Usuários e exemplares podem não ter empréstimos. Um exemplar não pode ter dois empréstimos abertos simultaneamente.

**Tarefas:** desenhar o DER, classificar a especialização, explicar se EXEMPLAR é fraco e registrar a regra temporal.

#### Gabarito 3

| Entidade | Identificador principal | Atributos |
|---|---|---|
| PUBLICACAO | código_publicação | título, ISBN opcional |
| EXEMPLAR | tombo | estado_conservação |
| USUARIO | código_usuário | nome |
| ALUNO | Herdado de USUARIO | matrícula_escolar, identificador alternativo no subtipo |
| SERVIDOR | Herdado de USUARIO | matrícula_funcional, identificador alternativo no subtipo |
| EMPRESTIMO | número_empréstimo | retirada, previsão, devolução opcional |

Cardinalidades:

- PUBLICACAO → EXEMPLAR: 0..N; EXEMPLAR → PUBLICACAO: 1..1.
- USUARIO → EMPRESTIMO: 0..N; EMPRESTIMO → USUARIO: 1..1.
- EXEMPLAR → EMPRESTIMO: 0..N; EMPRESTIMO → EXEMPLAR: 1..1.

```mermaid
erDiagram
    PUBLICACAO ||--o{ EXEMPLAR : possui
    USUARIO ||--o{ EMPRESTIMO : realiza
    EXEMPLAR ||--o{ EMPRESTIMO : possui_historico
```

A especialização é **total e sobreposta**: todo USUARIO pertence a pelo menos um subtipo e pode pertencer aos dois. Complementar o DER com a construção EER:

```text
USUARIO
   └── especialização total e sobreposta (o)
       ├── ALUNO
       └── SERVIDOR
```

As linhas acima representam classificação, não relacionamentos de empréstimo nem cardinalidades 1:N. Em uma notação com círculo EER, ligar o supertipo por linha dupla ao círculo “o” e ligar os dois subtipos ao círculo.

EXEMPLAR não é fraco nesta solução porque tombo é globalmente único. O fato de pertencer obrigatoriamente a PUBLICACAO não torna sua identificação dependente.

**Regras adicionais:** devolução não anterior à retirada; previsão não anterior à retirada; empréstimo aberto é aquele sem devolução; no máximo um aberto por exemplar, inclusive diante de operações concorrentes. Um novo evento com o mesmo usuário e exemplar deve continuar possível depois da devolução.

## Critérios de correção sugeridos

Por exercício, distribuir 10 pontos: entidades e identificação (3), atributos (2), relacionamentos e cardinalidades nos dois sentidos (3), justificativas e regras adicionais (2). Aceitar soluções alternativas que preservem integralmente os requisitos e declarem as hipóteses; não exigir igualdade visual ao gabarito.

**Revisão:** [Exemplo da biblioteca](05-exemplo-biblioteca-e-passo-a-passo.md). [Bibliografia](fontes.md).
