# Skills da Rebase

As skills da mentoria Rebase para a candidatura internacional: montar o seu Núcleo, gerar o CV de
cada vaga em inglês e escrever a cover letter.

## A ordem de uso

As três etapas são encadeadas. Cada uma usa a saída da anterior, então vale fazer na ordem.

**1. Núcleo** (`01-nucleo/`). São 4 skills que te entrevistam para montar e manter o seu Núcleo, o
documento com a sua carreira inteira separada entre o que você sustenta numa entrevista e o que
ainda precisa ser conferido.

| skill | o que faz | entrada |
|---|---|---|
| `/nucleo-montar` | a entrevista completa: quem sou, fontes, confirmado, pendentes por risco | você, e os seus CVs e o PDF do LinkedIn numa pasta `fontes/` |
| `/nucleo-pendentes` | extrai cada afirmação dos seus materiais antigos, marca conflito e exagero | CVs antigos, LinkedIn, formulários que você já respondeu |
| `/nucleo-validar` | o hot seat de um item por vez: puxa o número e decide se ele sobe, é corrigido ou sai | o seu `nucleo.md`, com Pendentes para validar |
| `/nucleo-vaga` | compara a vaga com o Núcleo inteiro e diz o que validar nesta semana | o seu `nucleo.md` e a descrição da vaga |

Saída: `nucleo.md`, um documento pessoal seu, que alimenta as duas etapas seguintes.

**2. CV por vaga** (`02-cv-por-vaga/`). Gera a versão do CV em inglês para uma vaga específica, no
template da Rebase, e entrega junto a lista do que mudou e por quê, mais as lacunas que sobraram
para você decidir. Entrada: o seu CV base no template da Rebase, o Núcleo inteiro e a descrição da
vaga colada.

**3. Cover letter** (`03-cover-letter/`). Escreve em inglês uma cover letter curta e específica,
no tamanho do canal onde ela vai (campo do formulário, e-mail, mensagem direta), e serve também
para responder as perguntas de formulário que fazem esse papel. Entrada: o CV daquela vaga, o
Núcleo inteiro e algo concreto que você leu ou usou da empresa.

## Instalar no Claude Code

Um projeto só para a candidatura, com as três etapas juntas. Por exemplo `~/candidatura/`:

```bash
git clone https://github.com/rebasedevbr/skills.git
mkdir -p ~/candidatura/.claude/skills
cp -R skills/01-nucleo/skills/* ~/candidatura/.claude/skills/
cp -R skills/02-cv-por-vaga     ~/candidatura/.claude/skills/cv-por-vaga
cp -R skills/03-cover-letter    ~/candidatura/.claude/skills/cover-letter
```

Abra o Claude Code dentro de `~/candidatura/` e chame `/nucleo-montar`. Depois, `/cv-por-vaga` e
`/cover-letter`.

Os seus arquivos pessoais ficam no seu projeto, fora deste repositório: o `nucleo.md` na raiz de
`~/candidatura/`, o CV base e o PDF do LinkedIn numa subpasta `fontes/`.

Para instalar em qualquer pasta, e não só nesse projeto, troque `~/candidatura/.claude/skills/` por
`~/.claude/skills/` nos comandos acima.

## Instalar num Projeto do Claude

Em um Projeto do Claude (claude.ai), as skills entram como instruções e arquivos, porque não há
pasta `.claude/`:

1. Crie um Projeto, por exemplo "Minha candidatura".
2. Nas instruções do projeto, cole o conteúdo do `SKILL.md` da etapa em que você está. Uma etapa por
   vez funciona melhor do que as três ao mesmo tempo, porque as instruções competem entre si.
3. Nos arquivos do projeto, suba o que a etapa usa: para o Núcleo,
   `01-nucleo/skills/nucleo-montar/references/guia-do-nucleo.md`,
   `01-nucleo/skills/nucleo-montar/assets/template-nucleo.md` e
   `01-nucleo/skills/nucleo-validar/references/exemplos-de-numeros.md`; para o CV,
   `02-cv-por-vaga/template.md` e `02-cv-por-vaga/template-cv-rebase.pdf`.
4. O seu Núcleo mora num Notion ou num Google Doc e faz o papel do `nucleo.md`. No começo de cada
   conversa, cole o documento.

**ChatGPT.** Para o Núcleo há um caminho já documentado, com as 4 skills num texto só de instruções
para um Projeto, em `01-nucleo/chatgpt/`. Serve igual para um Projeto do Claude. As etapas de CV e
de cover letter ainda não têm essa versão: use o `SKILL.md` direto, como no passo 2 acima.

## Privacidade

O `nucleo.md` e os seus CVs nunca sobem neste repositório. Eles têm a sua pretensão salarial, a sua
carreira inteira e os seus dados de contato. Este repositório é público e guarda só o método.

Se você quiser versionar o seu material, use um repositório privado, separado do código do seu
trabalho. Se preferir trabalhar dentro do clone deste repositório, o `.gitignore` da raiz já ignora
`nucleo.md` e `fontes/`.

## Dentro desta pasta

- `01-nucleo/` · as 4 skills do Núcleo, em `01-nucleo/skills/`, mais a versão para ChatGPT em
  `01-nucleo/chatgpt/` e um README com o detalhe de como usar bem
- `02-cv-por-vaga/` · a skill do CV da vaga, o esqueleto em texto (`template.md`), o template
  oficial em PDF e um exemplo em `exemplos/`
- `03-cover-letter/` · a skill da cover letter

## O template de CV

O template oficial em PDF está em `02-cv-por-vaga/template-cv-rebase.pdf`, e também no Drive:
https://drive.google.com/file/d/1xTWhKZ5Zzmzd_mi3UORVeWQZbm4WZlD9/view

Em `02-cv-por-vaga/exemplos/cv-rebeca-exemplo.pdf` tem um CV de exemplo, já montado no template. A
Rebeca é uma pessoa fictícia e o CV foi inventado para a aula, então dá para olhar à vontade.
