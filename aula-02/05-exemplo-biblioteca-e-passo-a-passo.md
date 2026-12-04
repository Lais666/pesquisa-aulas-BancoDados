# Aula 2 — Do texto de requisitos ao DER: Biblioteca Escolar

**Estudo de caso autoral.** As decisões abaixo são hipóteses explícitas para a atividade, não regras universais de bibliotecas. O método segue a passagem de requisitos para modelos conceituais e destes ao projeto lógico descrita por [Heuser](https://projbd.heuser.pro.br/).

## 1. Texto de requisitos validado para a atividade

> A biblioteca cadastra alunos com matrícula única, nome, data de nascimento e, opcionalmente, vários telefones. Cadastra autores com código único, nome e país de origem opcional, e editoras com código único e nome. Cada livro do catálogo tem código único, título, ano de publicação e ISBN opcional. Todo livro possui ao menos um autor e exatamente uma editora. Autores e editoras podem ser cadastrados antes de seus livros.
>
> Um aluno pode realizar vários empréstimos ao longo do tempo, inclusive repetir o empréstimo de um livro já devolvido. Cada empréstimo possui número único, data de retirada, data prevista de devolução e data efetiva de devolução opcional. Cada empréstimo envolve exatamente um aluno e exatamente um livro. Alunos e livros podem existir sem empréstimos.
>
> Para este primeiro modelo, cada registro LIVRO corresponde a um único item emprestável, e há apenas uma cópia de cada publicação no acervo considerado. Uma retirada de três livros gera três registros de EMPRESTIMO. Um livro não pode ter dois empréstimos abertos simultaneamente. A biblioteca preserva o histórico de empréstimos.

## 2. Passo a passo para extrair o DER

### Passo 1 — Delimitar o domínio e esclarecer ambiguidades

Liste o que está fora do escopo: reservas, multas, funcionários, compras e perda de livros. Esclareça o significado de “livro” e “empréstimo”. Sem isso, dois desenhos diferentes podem estar corretos para interpretações diferentes.

Questões para uma entrevista real: há várias cópias do mesmo título? Uma operação pode agrupar vários itens? Publicações sem autoria conhecida são admitidas? Há coedição? Nesta atividade, as respostas já foram fixadas no texto.

### Passo 2 — Marcar candidatos a entidades

Os substantivos ALUNO, AUTOR, EDITORA, LIVRO e EMPRESTIMO sugerem tipos de entidades. Matrícula, nome e datas descrevem esses objetos ou eventos; são candidatos a atributos.

A heurística “substantivo = entidade” só gera candidatos. “Devolução” poderia ser um evento independente em um domínio mais complexo, mas aqui é representada pela data efetiva no empréstimo.

### Passo 3 — Escolher identificadores e atributos

| Entidade | Identificador | Demais atributos | Observações |
|---|---|---|---|
| ALUNO | matrícula | nome; data_nascimento; telefones | Telefones é multivalorado e opcional |
| AUTOR | código_autor | nome; país_origem | País é opcional; nome pode repetir |
| EDITORA | código_editora | nome | Não há regra de unicidade do nome |
| LIVRO | código_livro | título; ano_publicação; ISBN | ISBN é opcional e não identifica a cópia física |
| EMPRESTIMO | número_empréstimo | data_retirada; data_prevista; data_devolução | Data_devolução é opcional enquanto estiver aberto |

Os demais atributos são obrigatórios no recorte. Não se adicionam idade, quantidade de empréstimos ou disponibilidade como fatos independentes: podem ser calculados sob regras definidas. Por exemplo, “disponível para empréstimo” significa aqui ausência de empréstimo aberto; outras bibliotecas também precisariam considerar manutenção, reserva e perda.

### Passo 4 — Extrair verbos e associações

- EDITORA **PUBLICA** LIVRO.
- AUTOR **ESCREVE** LIVRO.
- ALUNO **REALIZA** EMPRESTIMO.
- EMPRESTIMO **REFERE-SE A** LIVRO.

EMPRESTIMO representa um evento associativo com identidade própria, e não apenas a ligação estática ALUNO–LIVRO. Dois eventos podem envolver o mesmo par em datas diferentes.

### Passo 5 — Perguntar mínimos e máximos nos dois sentidos

Na tabela, cada célula conta as ocorrências da segunda entidade para **uma ocorrência da primeira**.

| Direção | Mínimo..máximo | Evidência no requisito |
|---|---|---|
| EDITORA → LIVRO | 0..N | Editora pode ser cadastrada antes de qualquer livro |
| LIVRO → EDITORA | 1..1 | Todo livro tem exatamente uma editora |
| AUTOR → LIVRO | 0..N | Autor pode ser cadastrado antes de suas obras |
| LIVRO → AUTOR | 1..N | Todo livro tem ao menos um autor |
| ALUNO → EMPRESTIMO | 0..N | Aluno pode não ter retirado livro |
| EMPRESTIMO → ALUNO | 1..1 | Cada evento pertence a um aluno |
| LIVRO → EMPRESTIMO | 0..N | Livro pode nunca ter sido emprestado e pode ter histórico |
| EMPRESTIMO → LIVRO | 1..1 | Cada evento envolve um livro |

Assim, EDITORA–LIVRO é 1:N, AUTOR–LIVRO é N:N, ALUNO–EMPRESTIMO é 1:N e LIVRO–EMPRESTIMO é 1:N.

### Passo 6 — Desenhar o DER e declarar a notação

Diagrama em Crow's Foot, renderizável em leitores Markdown com Mermaid. A tabela anterior é a referência textual caso o leitor não renderize o diagrama.

```mermaid
erDiagram
    EDITORA ||--o{ LIVRO : publica
    AUTOR }|--o{ LIVRO : escreve
    ALUNO ||--o{ EMPRESTIMO : realiza
    LIVRO ||--o{ EMPRESTIMO : possui_historico
```

Leia a associação de autoria com cuidado: um LIVRO está ligado a um ou muitos AUTORES; um AUTOR está ligado a zero ou muitos LIVROS. Os atributos e identificadores estão no dicionário acima; foram omitidos das caixas para manter o desenho conceitual legível.

Equivalente textual Chen estendido com **pares de participação junto à ocorrência que participa**:

```text
EDITORA    (0,N) — PUBLICA     — (1,1) LIVRO
AUTOR      (0,N) — ESCREVE     — (1,N) LIVRO
ALUNO      (0,N) — REALIZA     — (1,1) EMPRESTIMO
LIVRO      (0,N) — E_OBJETO_DE — (1,1) EMPRESTIMO
```

Para desenhar os atributos em Chen, crie elipses e sublinhe os identificadores; use elipse dupla para telefones. Não misture a posição desses pares com a posição dos marcadores de Crow's Foot.

### Passo 7 — Registrar regras que o desenho não expressa sozinho

1. data_prevista deve ser igual ou posterior a data_retirada.
2. data_devolução, quando presente, deve ser igual ou posterior a data_retirada.
3. Um empréstimo está aberto quando não há data_devolução.
4. Um mesmo livro não pode ter dois empréstimos abertos simultaneamente.
5. Eventos passados permanecem no histórico.

A quarta regra é temporal e envolve múltiplas ocorrências. Um relacionamento 1:N histórico não a implementa. No Firebird, sua implementação exige projeto específico, com controle de concorrência; uma simples verificação na tela não basta para duas retiradas simultâneas.

### Passo 8 — Validar com dados de teste

| Situação | Resultado no modelo |
|---|---|
| Aluna A017 cadastrada, sem empréstimos | Válido |
| Editora E02 cadastrada, sem livros | Válido |
| Livro L10 com dois autores e uma editora | Válido |
| Livro L11 sem autor | Inválido pela regra da atividade |
| Empréstimo 104 sem aluno | Inválido |
| A017 retira L10, devolve e depois o retira novamente | Válido: dois números de empréstimo |
| A018 tenta retirar L10 enquanto há empréstimo aberto | Inválido pela regra temporal |
| Uma retirada envolve L10, L11 e L12 | Três eventos de EMPRESTIMO nesta simplificação |

## 3. Ponte para o modelo lógico — sem confundir os níveis

Uma transformação relacional possível é:

```text
ALUNO(matricula PK, nome, data_nascimento)
ALUNO_TELEFONE(matricula PK/FK, telefone PK)
AUTOR(codigo_autor PK, nome, pais_origem)
EDITORA(codigo_editora PK, nome)
LIVRO(codigo_livro PK, titulo, ano_publicacao, isbn, codigo_editora FK)
LIVRO_AUTOR(codigo_livro PK/FK, codigo_autor PK/FK)
EMPRESTIMO(numero_emprestimo PK, matricula FK, codigo_livro FK,
           data_retirada, data_prevista, data_devolucao)
```

Essa seção é **lógica**, não um DER conceitual: PK/FK mostram a implementação relacional das associações. ALUNO_TELEFONE transforma o multivalorado; LIVRO_AUTOR resolve o N:N. O par aluno–livro não é chave de EMPRESTIMO porque se repete no histórico.

FK obrigatória em LIVRO garante referência a uma editora existente. Já exigir ao menos um autor por livro precisa de uma estratégia adicional de integridade e transação: apenas criar LIVRO_AUTOR com FKs não garante que todo LIVRO tenha alguma associação. [Firebird, restrições relacionais](https://firebirdsql.org/file/documentation/html/en/refdocs/fblangref50/firebird-50-language-reference.html).

## 4. Extensão para uma biblioteca com várias cópias

Se houver dois exemplares da mesma edição, separe:

- **LIVRO:** registro bibliográfico da publicação/edição, com título, ano e ISBN.
- **EXEMPLAR:** cópia física, com tombo único e estado de conservação.
- Cada EXEMPLAR pertence a exatamente um LIVRO; cada LIVRO tem 0..N EXEMPLARES se o catálogo aceitar publicações ainda não adquiridas.
- Cada EMPRESTIMO envolve exatamente um EXEMPLAR; um EXEMPLAR tem 0..N empréstimos no histórico.

```mermaid
erDiagram
    LIVRO ||--o{ EXEMPLAR : possui
    EXEMPLAR ||--o{ EMPRESTIMO : possui_historico
    ALUNO ||--o{ EMPRESTIMO : realiza
```

A exclusividade de empréstimo aberto passa a ser por EXEMPLAR. Se EXEMPLAR tiver tombo global próprio, ele não é automaticamente fraco; se usar apenas número sequencial dentro de LIVRO, poderá ser identificado por (código_livro, número_sequencial), caracterizando uma entidade fraca no modelo adotado.

**Continuação:** [Ferramentas e erros comuns](06-ferramentas-e-erros-comuns.md). [Bibliografia](fontes.md).
