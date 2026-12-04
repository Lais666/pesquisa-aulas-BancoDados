# Aula 2 — Níveis de modelagem, MER e DER

**Curso:** SENAI — Desenvolvimento de Sistemas. **SGBD de referência:** Firebird.
**Objetivo:** transformar regras de negócio em um modelo conceitual legível antes de escrever SQL.

## 1. O que estamos modelando?

Um banco de dados representa um recorte da realidade, chamado de domínio ou minimundo. Na biblioteca escolar, interessa saber quais alunos retiraram quais livros e em quais datas; a cor da parede da biblioteca não pertence ao recorte adotado.

O **Modelo Entidade-Relacionamento (MER)** fornece conceitos para descrever dados e suas restrições. O **Diagrama Entidade-Relacionamento (DER)** é uma representação gráfica desse modelo. Assim, o desenho comunica um modelo; não substitui o levantamento das regras. Peter Chen apresentou sua proposta no artigo de 1976, incorporando semântica do mundo real ao projeto de bancos de dados. [Chen, 1976](https://doi.org/10.1145/320434.320440).

## 2. Três níveis de projeto

| Nível | Pergunta principal | Conteúdo típico | Exemplo da biblioteca |
|---|---|---|---|
| Conceitual | Que informações e regras o negócio exige? | Entidades, atributos, identificadores, relacionamentos e restrições | Cada empréstimo pertence a exatamente um aluno |
| Lógico relacional | Como organizar essas informações no modelo relacional? | Relações/tabelas, colunas, chaves candidatas, PK, FK, domínios e integridade | EMPRESTIMO contém uma referência ao identificador de ALUNO |
| Físico | Como implementar e acessar os dados em um SGBD concreto? | DDL no dialeto escolhido, tipos concretos, índices, armazenamento e decisões de acesso | Tipos e comandos compatíveis com a versão do Firebird usada no laboratório |

A separação orienta o raciocínio, mas o processo é iterativo: uma descoberta no projeto lógico pode exigir revisão dos requisitos. A obra de Heuser trata a modelagem conceitual e a transformação para o projeto lógico como etapas centrais. [Heuser, apresentação da obra](https://projbd.heuser.pro.br/). Elmasri e Navathe também organizam o estudo em ER, EER e posterior mapeamento relacional. [Pearson, sumário da 7ª edição](https://www.pearson.com/en-us/subject-catalog/p/fundamentals-of-database-systems/P200000003546).

**Atenção à terminologia:** alguns materiais chamam todo o esquema específico de um SGBD de “modelo físico”. Em sentido mais estrito, projeto físico enfatiza armazenamento e caminhos de acesso. Declare a convenção utilizada. Também não confunda essa sequência de projeto com a arquitetura de três esquemas externo, conceitual e interno.

## 3. Por que modelar antes de codar?

Considere a frase “o aluno pega livros”. Ela deixa questões em aberto: pode pegar mais de um? Um livro pode ser emprestado novamente? Há várias cópias do mesmo título? O sistema precisa preservar devoluções?

Se o programador criar apenas ALUNO com um campo livro, poderá sobrescrever empréstimos anteriores. Se armazenar nomes de autores em uma única lista textual, terá dificuldade para localizar obras de um mesmo autor com precisão. Essas falhas começam como decisões sobre significado e estrutura, antes de serem problemas de SQL.

Modelar permite:

- confrontar ambiguidades com quem conhece o negócio;
- registrar o que é obrigatório, opcional, único ou repetível;
- simular casos válidos e inválidos sem preencher um banco inteiro;
- comunicar decisões entre equipe técnica, professor e usuários;
- reduzir retrabalho quando a estrutura muda.

A relação entre processos de trabalho, informações e atributos também é discutida em pesquisa aplicada brasileira. O artigo ajuda a contextualizar o levantamento de requisitos, sem estabelecer uma notação obrigatória para a aula. [Brandt e Vidotti, 2024](https://doi.org/10.1590/1808-5245.30.131304).

## 4. Onde entra o Firebird?

O DER conceitual não precisa de comando CREATE TABLE, índice ou configuração de conexão. Primeiro validamos “todo empréstimo registra um aluno”. Depois decidimos o esquema relacional e sua implementação no Firebird.

Uma chave estrangeira poderá garantir que o aluno referenciado exista; NOT NULL poderá tornar essa referência obrigatória. Contudo, “todo aluno deve ter ao menos um empréstimo” é outra regra e não decorre automaticamente dessas duas restrições. Consulte a referência da versão instalada ao implementar. [Firebird 5.0, referência da linguagem](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html).

## 5. Percurso de aprendizagem

1. Ler as regras e definir o domínio.
2. Identificar entidades, atributos e identificadores.
3. Determinar relacionamentos, papéis e cardinalidades.
4. Escolher uma notação e desenhar o DER.
5. Validar o desenho com exemplos.
6. Em outra etapa, transformar para o modelo lógico e implementar.

**Pergunta para discussão:** se o SGBD mudar de Firebird para outro produto relacional, quais regras da biblioteca continuam verdadeiras?

**Continuação:** [Entidades e atributos](02-entidades-atributos.md). Referências completas e limites da pesquisa: [fontes.md](fontes.md).
