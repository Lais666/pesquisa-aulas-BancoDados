# Aula 2 — Relacionamentos, grau e cardinalidade

## 1. Relacionamentos representam fatos

Um relacionamento associa ocorrências de entidades: “Ana realiza o empréstimo 104”. ALUNO — REALIZA — EMPRESTIMO representa o tipo desse relacionamento; a associação entre Ana e 104 é uma instância dele. Nomear com verbos ajuda a ler o DER.

Um atributo pertence ao fato que descreve: data de devolução descreve EMPRESTIMO, não ALUNO. Em uma associação TRABALHA_EM entre pessoa e projeto, horas semanais podem pertencer à associação, pois variam conforme o par. [Elmasri e Navathe, ER](https://cis.csuohio.edu/~sschung/cis430/Elmasri_6e_Ch07.pdf).

## 2. Grau e papéis

| Grau | Participação | Exemplo autoral | Observação |
|---|---|---|---|
| Unário/recursivo | Um mesmo tipo participa em papéis diferentes | FUNCIONARIO supervisiona FUNCIONARIO | Nomear supervisor e supervisionado |
| Binário | Dois tipos participantes | EDITORA publica LIVRO | Caso mais frequente na aula |
| Ternário | Três participantes no mesmo fato | FORNECEDOR fornece PECA para PROJETO | Registrar a combinação dos três |

Na terminologia introdutória, o relacionamento recursivo é chamado unário por envolver um tipo. Há formalizações que contam seus papéis como participações distintas; não confunda essa diferença terminológica com cardinalidade.

**Grau não é cardinalidade:** uma associação entre ALUNO e LIVRO é binária mesmo quando tem cardinalidade N:N.

### Por que um ternário não equivale automaticamente a três binários?

Suponha apenas estas entregas: F1 fornece P1 ao projeto J1; F1 fornece P2 ao projeto J2. Três listas independentes de pares informam que F1 fornece P1 e atende J2, mas não provam que F1 forneça P1 a J2. O ternário preserva o fato completo.

Em um ternário, um rótulo “1” pode significar que, fixado um par dos outros participantes, existe no máximo um participante naquele papel. É necessário declarar essa leitura; não transpor mecanicamente as regras dos binários. A literatura analisa conjuntamente grau e restrições mínimas e máximas. [Dullea, Song e Lamprou, 2003](https://doi.org/10.1016/S0169-023X(03)00049-1).

## 3. Cardinalidade máxima de relacionamentos binários

| Classe | Leitura dos máximos | Exemplo autoral com regra explícita |
|---|---|---|
| 1:1 | Cada A associa-se a no máximo um B e vice-versa | Uma escola possui no máximo uma biblioteca central, e cada biblioteca central pertence a uma escola |
| 1:N | Um A pode associar-se a muitos B; cada B a no máximo um A | Uma editora publica vários livros; cada livro do recorte tem uma editora |
| N:N | Muitos em ambos os sentidos | Um livro tem vários autores; um autor pode escrever vários livros |

O exemplo 1:1 só vale sob a regra declarada. Se houver bibliotecas por campus, outro modelo será necessário. Cardinalidade deriva de requisitos, não da aparência dos nomes.

## 4. Participação mínima e máxima

Neste material, um par **junto a uma entidade**, na convenção textual min–máx por participação, informa quantas associações **uma ocorrência daquela entidade** pode ter naquele relacionamento.

| Par | Leitura |
|---|---|
| (0,1) | Pode não participar; se participar, no máximo uma vez |
| (1,1) | Participa exatamente uma vez |
| (0,N) | Pode não participar ou participar muitas vezes |
| (1,N) | Participa ao menos uma vez, podendo participar muitas vezes |

Mínimo zero = participação opcional/parcial. Mínimo um = obrigatória/total. N não é uma quantidade fixa; se o negócio estabelecer limite 3, registre (0,3) ou a regra adicional correspondente.

Exemplo na convenção acima:

```text
EDITORA (0,N) — PUBLICA — LIVRO (1,1)
```

Leia: uma EDITORA pode participar de zero a muitas publicações; cada LIVRO participa de exatamente uma. Logo, a cardinalidade máxima global é EDITORA 1:N LIVRO.

**Atenção:** essa disposição não coincide visualmente com os marcadores de Crow's Foot. Em Pé de Galinha, o marcador perto de LIVRO indica quantos livros se associam a uma editora. Em variantes Chen com rótulos 1/N, a disposição também pode seguir a contagem de entidades do lado marcado. Use a legenda e leia uma frase em cada direção.

## 5. Como descobrir a cardinalidade

Para cada relacionamento A–B, responda:

1. Para **um A**, quantos B podem existir no mínimo e no máximo?
2. Para **um B**, quantos A podem existir no mínimo e no máximo?
3. A regra vale no instante atual ou para todo o histórico?
4. Há alguma exceção relevante?

No histórico, um livro pode aparecer em muitos empréstimos. No instante atual, uma cópia física só pode ter um empréstimo aberto. São restrições distintas: o DER histórico 1:N não garante sozinho a exclusividade temporal.

## 6. Validação rápida com instâncias

Para EDITORA–LIVRO, tente cadastrar:

- editora sem livro: válido neste recorte;
- livro sem editora: inválido neste recorte;
- dois livros da mesma editora: válido;
- um livro ligado simultaneamente a duas editoras: inválido neste recorte.

Testar os limites zero, um e dois ajuda a detectar inversões. Não deduza a regra geral olhando apenas os dados de hoje.

**Continuação:** [Chen e Pé de Galinha](04-notacoes-chen-pe-de-galinha.md). [Bibliografia](fontes.md).
