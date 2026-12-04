# Aula 2 — Entidades, instâncias e atributos

## 1. Entidade e instância

Uma **entidade** é algo distinguível no domínio sobre o qual queremos registrar informações. Pode ser pessoa, objeto, organização ou evento. No desenho, ALUNO normalmente nomeia um **tipo de entidade**; uma pessoa específica matriculada é uma **instância**, também chamada ocorrência. O conjunto das instâncias em determinado momento é o conjunto de entidades.

Exemplo autoral: ALUNO é o tipo; matrícula A017, nome Ana Souza e nascimento em 2010-04-12 descrevem uma instância. O esquema especifica a estrutura; os dados atuais compõem seu estado. Nomes iguais não tornam duas pessoas a mesma instância.

## 2. Forte, fraca e associativa

| Categoria | Critério | Exemplo didático | Cuidado |
|---|---|---|---|
| Forte | Dispõe de identificação própria no modelo | ALUNO identificado por matrícula | “Forte” não significa mais importante |
| Fraca | Sua identificação exige o identificador de uma entidade proprietária e uma chave parcial | DEPENDENTE identificado por (matrícula do responsável, número do dependente) | Dependência de existência, sozinha, não basta para classificar como fraca |
| Associativa | Reifica uma associação, permitindo tratá-la como objeto do modelo | MATRICULA entre ALUNO e TURMA, com data e situação | Não é sinônimo de entidade fraca; sua identificação depende das regras |

Uma entidade fraca tem participação total no relacionamento identificador: cada DEPENDENTE do exemplo precisa estar ligado ao seu responsável. O número 1 pode aparecer em famílias diferentes; ele só distingue dependentes dentro de uma família. Na notação Chen estendida usual, empregam-se retângulo duplo, losango duplo e sublinhado tracejado na chave parcial. [Elmasri e Navathe, material didático ER](https://cis.csuohio.edu/~sschung/cis430/Elmasri_6e_Ch07.pdf).

Uma associativa também pode receber identificador próprio. No exemplo da biblioteca, EMPRESTIMO registra um evento entre ALUNO e LIVRO, com datas e número próprio. Essa escolha admite o mesmo aluno retirar o mesmo livro em ocasiões diferentes; o par aluno–livro sozinho não identifica o evento.

## 3. Tipos de atributos e símbolos usuais

| Tipo | Significado | Exemplo autoral | Representação Chen estendida usual |
|---|---|---|---|
| Simples ou atômico | Não se decompõe de maneira útil para o domínio | matrícula | Elipse simples |
| Composto | Possui componentes com significado próprio | endereço → logradouro, número, cidade | Elipse principal ligada a elipses componentes |
| Monovalorado | Uma ocorrência tem, no máximo, um valor do atributo | data de nascimento | Elipse simples |
| Multivalorado | Uma ocorrência pode ter vários valores | telefones do aluno | Elipse dupla |
| Armazenado | Seu valor é mantido diretamente | data de nascimento | Elipse simples |
| Derivado | Pode ser calculado a partir de outros dados | idade em uma data de referência | Elipse tracejada |
| Identificador | Distingue unicamente as ocorrências | matrícula do aluno | Nome sublinhado |
| Chave parcial | Distingue ocorrências apenas dentro do proprietário | número do dependente | Nome com sublinhado tracejado |

Essas classificações se combinam: um atributo pode ser simples e multivalorado; um identificador pode reunir vários atributos. “Simples” não significa “obrigatório”. A classificação depende do uso: nome completo pode ser atômico para uma aplicação e composto para outra. As convenções gráficas variam; declare a legenda. [Síntese terminológica e notações](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model).

### Exemplos para decidir em aula

- **Telefone:** um texto único basta se só houver um telefone por aluno. Se vários forem necessários, represente a multiplicidade; não crie telefone1, telefone2 e telefone3 como limite arbitrário.
- **Idade:** muda com o tempo. Prefira nascimento e calcule a idade na data pertinente; uma idade histórica informada em uma pesquisa pode ser um fato próprio.
- **Endereço:** ser composto não o torna automaticamente uma entidade. Ele ganha identidade própria se o domínio precisar compartilhá-lo, referenciá-lo ou manter seu histórico.
- **Nome:** geralmente não identifica, pois pode repetir e mudar.
- **ISBN:** identifica uma publicação/edição em seu contexto, não uma cópia física específica. Não substitui o número de tombo de um exemplar.

## 4. Identificador, chave candidata e chave primária

Um identificador deve ser único e mínimo para o domínio. Se matrícula já distingue todos os alunos, juntar matrícula e nome não produz um identificador mínimo.

No modelo relacional, conjuntos mínimos que identificam linhas são chaves candidatas; uma é escolhida como chave primária. Uma chave estrangeira representa uma referência a uma chave de outra tabela ou da própria tabela. Evite espalhar campos FK pelo DER conceitual apenas para imitar a implementação: o relacionamento já expressa a associação.

## 5. Especialização e generalização — MER estendido (EER)

**Especialização:** partir de um supertipo e definir subtipos. Exemplo autoral: USUARIO → ALUNO e SERVIDOR.
**Generalização:** reconhecer características comuns de tipos e organizá-los sob um supertipo.

Subtipos herdam identidade, atributos e relacionamentos do supertipo. ALUNO “é um” USUARIO; EMPRESTIMO “é realizado por” ALUNO. A primeira relação expressa classificação; a segunda é uma associação de negócio.

Há duas decisões independentes:

| Restrição | Alternativas | Pergunta |
|---|---|---|
| Cobertura | Total ou parcial | Toda instância do supertipo está em algum subtipo? |
| Exclusividade | Disjunta ou sobreposta | Uma instância pode estar em mais de um subtipo? |

Se todo usuário da biblioteca for aluno ou servidor, a cobertura é total. Se uma pessoa puder estudar e trabalhar na escola, a especialização é sobreposta. Se só um papel for permitido, é disjunta. Nas convenções EER com círculo, “d” pode indicar disjunção, “o” sobreposição e linha dupla cobertura total; outras usam triângulo ISA. Sempre inclua legenda. [UCT, Enhanced Entity-Relationship Modelling](https://www.cs.uct.ac.za/mit_notes/database/htmls/chp07.html).

Não crie subtipos apenas para categorias sem diferenças relevantes: um atributo categoria pode ser suficiente. O modelo conceitual também não obriga uma única estratégia de tabelas para herança.

**Continuação:** [Relacionamentos e cardinalidade](03-relacionamentos-cardinalidade.md). [Bibliografia](fontes.md).
