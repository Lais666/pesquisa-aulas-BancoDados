# Aula 2 — Ferramentas gratuitas e erros comuns

**Verificação das fontes:** 4 de dezembro de 2026. As opções abaixo têm uso gratuito ou edição gratuita; isso não significa que todos os recursos e integrações sejam gratuitos.

## 1. Comparação para o laboratório

| Ferramenta | Modalidade gratuita | Melhor uso nesta sequência didática | Limites e cuidados |
|---|---|---|---|
| brModelo / brModelo Web | Projeto aberto voltado à modelagem ER; versão Web acessível pelo navegador | Construir o primeiro modelo conceitual e discutir sua conversão | Desktop e Web não devem ser tratados como versões com menus idênticos; revisar a conversão |
| draw.io / diagrams.net | Editor Web e aplicativo desktop gratuitos | Desenhar Chen manualmente ou usar conectores Crow's Foot | O editor permite desenhos inconsistentes; a validação semântica é responsabilidade da equipe |
| dbdiagram.io | Recursos básicos gratuitos, outros em planos pagos | Diagramas relacionais a partir de texto DBML | Ênfase em tabelas e referências; não é substituto direto do Chen conceitual; conferir limites e privacidade do plano |
| DBeaver Community | Edição gratuita e de código aberto | Explorar tabelas e referências do banco implementado; comparar esquema e projeto | Recursos avançados do produto PRO não estão todos na Community; engenharia reversa não recupera integralmente as intenções do negócio |

Fontes de funcionalidade e gratuidade: [brModelo Web](https://www.brmodeloweb.com/), [documentação brModelo](https://docs.brmodeloweb.com/), [draw.io](https://www.drawio.com/), [dbdiagram Docs](https://docs.dbdiagram.io/), [DBeaver Community](https://dbeaver.io/) e [documentação ER do DBeaver](https://github.com/dbeaver/dbeaver/wiki/ER-Diagrams).

A recomendação didática é começar em brModelo ou draw.io; depois usar dbdiagram para a transformação relacional e DBeaver para observar o esquema implementado no laboratório. Não é necessário utilizar as quatro ferramentas na mesma aula.

## 2. Roteiros de uso

### brModelo Web

1. Acessar a aplicação indicada na documentação.
2. Criar um modelo conceitual.
3. Inserir e nomear entidades, atributos e relacionamentos.
4. Configurar identificadores e cardinalidades.
5. Salvar o modelo e conferir se o compartilhamento atende à entrega.
6. Se converter ao lógico, revisar tabelas e associações produzidas.

A documentação explica operações do canvas e separa a modelagem lógica da conversão para projeto físico. Isso ajuda a evitar que “gerou SQL” seja entendido como “validou os requisitos”. [Guia oficial](https://docs.brmodeloweb.com/).

### draw.io

1. Abrir [app.diagrams.net](https://app.diagrams.net/) e escolher onde salvar.
2. Para Chen, usar retângulos, elipses e losangos, incluindo a legenda.
3. Para Crow's Foot, habilitar **More Shapes / Mais formas → Software → Entity Relation**.
4. Selecionar os conectores e conferir os dois extremos.
5. Guardar o arquivo editável .drawio, além de eventual imagem de apresentação.

A biblioteca e os conectores são descritos no [tutorial de ERD](https://drawio-app.com/blog/entity-relationship-diagrams-with-draw-io/). A versão desktop é útil para trabalho sem conexão. [Documentação oficial](https://www.drawio.com/docs/security/desktop-secure-diagrams/).

### dbdiagram.io

Escrever tabelas e referências em DBML gera o diagrama. Este trecho é uma **ponte lógica**, não SQL Firebird:

```text
Table aluno {
  matricula varchar [pk]
  nome varchar [not null]
}

Table emprestimo {
  numero int [pk]
  matricula varchar [not null]
}

Ref: emprestimo.matricula > aluno.matricula
```

O exemplo expressa a referência obrigatória de cada empréstimo a um aluno. Não expressa todas as regras da biblioteca. A documentação registra suporte a relações opcionais/obrigatórias no plano gratuito. [Introdução](https://docs.dbdiagram.io/) e [nota oficial sobre opcionalidade](https://docs.dbdiagram.io/release-notes/2025-03-zero-to-many-relationship-relationship-color/).

### DBeaver ER

Após configurar uma conexão de laboratório compatível com o servidor Firebird e seu driver, abrir o diagrama de uma tabela ou esquema. Conferir tabelas, PKs e FKs e comparar com o desenho planejado. Uma ligação ausente pode revelar FK não declarada; uma regra ausente no diagrama também pode existir apenas na aplicação ou em outra restrição.

Diagramas de esquemas existentes e diagramas personalizados constam na documentação. Exportações e edição avançada variam conforme a edição; por exemplo, a documentação atual marca exportação SVG como recurso PRO. [ER Diagrams](https://github.com/dbeaver/dbeaver/wiki/ER-Diagrams).

## 3. Erros comuns dos alunos

Os exemplos e as recomendações abaixo são uma lista didática autoral; não constituem estatística de frequência.

| Erro | Por que atrapalha | Como corrigir |
|---|---|---|
| Começar por CREATE TABLE sem esclarecer o domínio | Consolida uma interpretação ainda ambígua | Escrever primeiro as regras e validar um exemplo |
| Tratar MER e DER como termos perfeitamente intercambiáveis | Confunde conceitos com sua representação | Explicar o modelo e declarar a notação do desenho |
| Transformar todo substantivo em entidade | Cria objetos sem identidade ou necessidade própria | Perguntar quais fatos e referências precisam ser mantidos |
| Usar nome como identificador | Homônimos e alterações quebram a identificação | Procurar identificador estável e único |
| Considerar toda entidade dependente como fraca | Confunde dependência de existência e identificação | Verificar se a chave do proprietário é necessária para identificar |
| Confundir grau com cardinalidade | Faz chamar um N:N de ternário | Contar tipos/papéis participantes separadamente dos limites |
| Marcar só o máximo | Oculta se a participação é obrigatória | Determinar também zero ou um no mínimo |
| Inverter extremos no Pé de Galinha | Inverte o significado da associação | Ler “para um A, quantos B?” em ambos os sentidos |
| Misturar Chen, IE e símbolos de ferramenta sem legenda | Torna a interpretação incerta | Escolher uma convenção e documentar exceções |
| Criar telefone1, telefone2 e telefone3 | Impõe limite arbitrário e repete estrutura | Modelar atributo multivalorado e depois fazer o mapeamento adequado |
| Guardar autores como lista em um campo de LIVRO | Dificulta consulta e identidade de autor | Modelar AUTOR e a associação N:N |
| Achar que N:N é inválido no conceitual | Antecipação indevida da transformação relacional | Preservar a semântica; resolver no modelo lógico quando necessário |
| Usar aluno–livro como chave de todo empréstimo | Impede repetir a retirada no histórico | Dar identidade ao evento ou definir identificador que inclua sua ocorrência |
| Confundir título com cópia física | Pode permitir retirar a mesma cópia duas vezes | Introduzir EXEMPLAR quando houver múltiplas cópias |
| Guardar idade e disponibilidade sem regra de atualização | Pode produzir valores desatualizados | Definir cálculo, data de referência e fontes dos dados |
| Criar três binários no lugar de um ternário sem análise | Pode admitir combinações que nunca ocorreram | Validar os fatos completos e possíveis perdas de informação |
| Achar que FK garante todos os mínimos | “Livro precisa de autor” pode continuar violado | Conferir a direção de cada restrição e regras adicionais |
| Criar subtipos sem regra de cobertura/exclusividade | Não esclarece quem pode pertencer a cada grupo | Declarar total/parcial e disjunta/sobreposta |

## 4. Revisão antes de entregar

O aluno deve conseguir ler todos os relacionamentos nos dois sentidos, apontar identificadores, justificar mínimos e máximos, explicar uma instância de cada entidade e distinguir histórico de estado atual. Diagramas consistentes também exigem analisar restrições em conjunto, como discute [Dullea, Song e Lamprou](https://doi.org/10.1016/S0169-023X(03)00049-1).

Como leitura introdutória em português, a [DevMedia](https://www.devmedia.com.br/conceitos-de-mer-e-der-sql-server-2008-parte-1/18383) apresenta MER, DER e relacionamentos. Para história e rigor conceitual, priorize Chen e os livros: modelo ER e modelo relacional são modelos distintos.

**Continuação:** [Quiz e exercícios](07-quiz-e-exercicios.md). [Bibliografia](fontes.md).
