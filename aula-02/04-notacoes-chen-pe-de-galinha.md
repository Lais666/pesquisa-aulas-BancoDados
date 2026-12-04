# Aula 2 — Notações Chen e Pé de Galinha

## 1. Modelo e notação são coisas diferentes

Um mesmo conjunto de regras pode ser comunicado por notações distintas. Chen destaca entidades, atributos e relacionamentos com formas separadas. Crow's Foot, muito usado na família Information Engineering (IE), usa marcadores nas extremidades das conexões e frequentemente lista atributos dentro das caixas.

Há variantes de ambas. Os símbolos de atributos derivados, multivalorados e EER apresentados aqui pertencem à tradição Chen e suas extensões; não se deve atribuir todo esse repertório ao artigo original de 1976. [Chen, artigo original](https://doi.org/10.1145/320434.320440). Para uma visão geral das variantes: [Wikipedia, Entity–relationship model](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model).

## 2. Tabela comparativa de símbolos

| Conceito | Chen e extensões usuais | Crow's Foot / IE usual |
|---|---|---|
| Entidade | Retângulo com nome | Caixa com nome; atributos podem ficar dentro |
| Entidade fraca | Retângulo duplo | Depende da ferramenta; dependência identificadora pode ser representada por linha específica |
| Relacionamento | Losango nomeado e linhas | Linha entre caixas, preferencialmente nomeada |
| Relacionamento identificador | Losango duplo | Muitas variantes usam linha contínua; conferir legenda |
| Atributo simples | Elipse ligada à entidade | Item dentro da caixa |
| Atributo composto | Elipse ligada às elipses componentes | Sem símbolo universal; explicitar componentes ou documentação |
| Atributo multivalorado | Elipse dupla | Sem equivalente universal; anotar no conceitual ou desdobrar no lógico |
| Atributo derivado | Elipse tracejada | Anotação textual, quando suportada |
| Identificador | Atributo sublinhado | Marcação de identificador; PK/UK são usuais em diagramas relacionais |
| Chave parcial | Sublinhado tracejado | Depende da variante e da representação de dependência |
| Participação total | Linha dupla na tradição Chen | Marcador de mínimo 1 |
| Participação parcial | Linha simples na tradição Chen | Círculo de mínimo 0 |
| Máximo 1 | Rótulo 1 ou par min–máx | Barra próxima à entidade contada |
| Máximo N | Rótulo N/M ou par min–máx | Ramificação com três pontas, o “pé de galinha” |
| Entidade associativa | Reificação da associação; símbolo varia, podendo combinar retângulo e losango | Caixa conectada às entidades participantes |
| Especialização | Convenção EER: círculo d/o ou triângulo ISA | Varia por ferramenta; documentar cobertura e exclusividade |

Não presuma que linhas contínuas e tracejadas tenham o mesmo significado em todas as ferramentas. A biblioteca Entity Relation do draw.io oferece conectores de Crow's Foot. [Documentação do fornecedor](https://www2.drawio.com/blog/crows-foot-notation).

## 3. Legenda prática de Crow's Foot

As sequências abaixo são aproximações em texto para a extremidade **direita** de uma conexão. O sinal mais perto da caixa expressa o máximo; o outro expressa o mínimo.

| Extremidade em texto | Intervalo | Leitura da quantidade na entidade dessa extremidade |
|---|---|---|
| `o|` | 0..1 | Zero ou uma |
| `||` | 1..1 | Exatamente uma |
| `o{` | 0..N | Zero ou muitas |
| `|{` | 1..N | Uma ou muitas |

Na extremidade esquerda, os sinais aparecem espelhados. Em Mermaid, `}` e `{` representam a ramificação. A legenda deve acompanhar o desenho se o público não conhece a notação.

## 4. A mesma regra em duas leituras

**Regra:** uma EDITORA pode publicar zero ou muitos LIVROS. Cada LIVRO tem exatamente uma EDITORA no recorte adotado.

Chen estendido com **pares de participação junto à entidade que participa**:

```text
[EDITORA] (0,N) — <PUBLICA> — (1,1) [LIVRO]
```

Crow's Foot:

```mermaid
erDiagram
    EDITORA ||--o{ LIVRO : publica
```

Perto de EDITORA há “exatamente uma”, porque contamos editoras **por livro**. Perto de LIVRO há “zero ou muitos”, porque contamos livros **por editora**.

Não copie os pares de participação de um desenho para a mesma extremidade em outro. Primeiro escreva as duas frases; depois escolha os marcadores.

## 5. Qual usar na aula?

Como orientação didática, use Chen para tornar atributos e relacionamentos visíveis no primeiro contato. Refaça um trecho em Pé de Galinha para praticar a leitura das extremidades e preparar a transição ao modelo relacional.

A escolha da notação não determina sozinha o nível de modelagem: é possível produzir um diagrama conceitual com Crow's Foot. Já um desenho com tabelas, tipos SQL e FKs contém decisões do projeto lógico ou da implementação.

**Atividade curta:** represente “um aluno pode ter vários empréstimos; cada empréstimo pertence a um aluno” nas duas notações, incluindo os mínimos.

**Continuação:** [Biblioteca e passo a passo](05-exemplo-biblioteca-e-passo-a-passo.md). [Bibliografia](fontes.md).
