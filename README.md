# Skills da Rebase

As skills da mentoria Rebase para a candidatura internacional: montar o seu Núcleo, decidir o seu
Alvo, montar o CV base desse Alvo em inglês, gerar o CV de cada vaga e escrever a cover letter.

## A ordem de uso

As cinco etapas são encadeadas. Cada uma usa a saída da anterior, então vale fazer na ordem.

**1. Núcleo** (`01-nucleo/`). São 4 skills que te entrevistam para montar e manter o seu Núcleo, o
documento com a sua carreira inteira separada entre o que você sustenta numa entrevista e o que
ainda precisa ser conferido.

| skill | o que faz | entrada |
|---|---|---|
| `/nucleo-montar` | a entrevista completa: quem sou, fontes, confirmado, pendentes por risco | você, e os seus CVs e o PDF do LinkedIn numa pasta `fontes/` |
| `/nucleo-pendentes` | extrai cada afirmação dos seus materiais antigos, marca conflito e exagero | CVs antigos, LinkedIn, formulários que você já respondeu |
| `/nucleo-validar` | o hot seat de um item por vez: puxa o número e decide se ele sobe, é corrigido ou sai | o seu `nucleo.md`, com Pendentes para validar |
| `/nucleo-vaga` | compara a vaga com o Núcleo inteiro e diz o que validar nesta semana | o seu `nucleo.md` e a descrição da vaga |

Saída: `nucleo.md`, um documento pessoal seu, que alimenta as etapas seguintes.

**2. Alvo** (`02-alvo/`). A skill `/alvo-montar` entrevista tópico por tópico e monta o Alvo numa
página: cargo com nível, stack principal e secundárias, faixa com moeda, contrato, fuso, tipo de
empresa, pelo menos 3 empresas modelo com 1 vaga real de cada, o filtro escrito de 5 critérios e o
leque. Entrada: o `nucleo.md`, com o "Quem sou" preenchido. Saída: `alvo.md`.

**3. CV base** (`03-cv-base/`). A skill `/cv-base` monta o CV base do Alvo, em inglês, no template da
Rebase, e entrega junto de onde saiu cada número, o que ficou de fora e as lacunas. Entrada: o
`nucleo.md`, o `alvo.md` e as vagas modelo do Alvo coladas.

**4. CV por vaga** (`04-cv-por-vaga/`). A skill `/cv-por-vaga` gera a versão do CV para uma vaga
específica, partindo do CV base, e entrega a lista do que mudou e por quê, mais as lacunas que
sobraram para você decidir. Entrada: o CV base, o Núcleo inteiro e a descrição da vaga colada.

**5. Cover letter** (`05-cover-letter/`). A skill `/cover-letter` escreve em inglês uma cover letter
curta e específica, no tamanho do canal onde ela vai (campo do formulário, e-mail, mensagem direta),
e serve também para responder as perguntas de formulário que fazem esse papel. Entrada: o CV daquela
vaga, o Núcleo inteiro e algo concreto que você leu ou usou da empresa.

**O material comum** (`_comum/`). As regras de CV (`cv-regras.md`), o esqueleto em texto
(`template.md`), o template oficial em PDF (`template-cv-rebase.pdf`) e um exemplo fictício já
montado no template (`exemplos/cv-rebeca-exemplo.pdf`). As skills `cv-base` e `cv-por-vaga` leem
estes arquivos.

## Instalar no Claude Code

Um projeto só para a candidatura, com as cinco etapas juntas e o `_comum` ao lado delas. Por exemplo
`~/candidatura/`:

```bash
git clone https://github.com/rebasedevbr/skills.git
mkdir -p ~/candidatura/.claude/skills
cp -R skills/01-nucleo/skills/*   ~/candidatura/.claude/skills/
cp -R skills/02-alvo/skills/*     ~/candidatura/.claude/skills/
cp -R skills/03-cv-base           ~/candidatura/.claude/skills/cv-base
cp -R skills/04-cv-por-vaga       ~/candidatura/.claude/skills/cv-por-vaga
cp -R skills/05-cover-letter      ~/candidatura/.claude/skills/cover-letter
cp -R skills/_comum               ~/candidatura/.claude/skills/_comum
```

Abra o Claude Code dentro de `~/candidatura/` e chame `/nucleo-montar`. Depois, `/alvo-montar`,
`/cv-base`, `/cv-por-vaga` e `/cover-letter`.

**Por que o `_comum` fica ao lado das skills.** Dentro dos `SKILL.md`, os caminhos `../_comum/cv-regras.md`
e os outros `../_comum/...` são relativos à pasta da skill, não ao diretório de trabalho do projeto:
`.claude/skills/cv-base/../_comum/cv-regras.md` resolve para `.claude/skills/_comum/cv-regras.md`.
Por isso o `_comum` precisa ficar dentro de `.claude/skills/`, ao lado de `cv-base` e de
`cv-por-vaga`. Se ele for parar na raiz do projeto, as duas skills não acham as regras.

Os seus arquivos pessoais ficam no seu projeto, fora deste repositório: `nucleo.md`, `alvo.md` e
`cv-base.md` na raiz de `~/candidatura/`, e os CVs antigos e o PDF do LinkedIn numa subpasta
`fontes/`.

Para instalar em qualquer pasta, e não só nesse projeto, troque `~/candidatura/.claude/skills/` por
`~/.claude/skills/` nos comandos acima.

## Instalar num Projeto do Claude

Em um Projeto do Claude (claude.ai), as skills entram como instruções e arquivos, porque não há
pasta `.claude/`:

1. Crie um Projeto, por exemplo "Minha candidatura".
2. Nas instruções do projeto, cole o conteúdo do `SKILL.md` da etapa em que você está. Uma etapa por
   vez funciona melhor do que as cinco ao mesmo tempo, porque as instruções competem entre si.
3. Nos arquivos do projeto, suba o que a etapa usa: para o Núcleo,
   `01-nucleo/skills/nucleo-montar/references/guia-do-nucleo.md`,
   `01-nucleo/skills/nucleo-montar/assets/template-nucleo.md` e
   `01-nucleo/skills/nucleo-validar/references/exemplos-de-numeros.md`; para o Alvo,
   `02-alvo/skills/alvo-montar/assets/template-alvo.md`; para o CV base e o CV por vaga,
   `_comum/cv-regras.md`, `_comum/template.md`, `_comum/template-cv-rebase.pdf` e
   `_comum/exemplos/cv-rebeca-exemplo.pdf`.
4. O seu Núcleo mora num documento seu, num Notion ou num Google Doc, e faz o papel do `nucleo.md`.
   No começo de cada conversa, cole o documento.

**ChatGPT.** Para o Núcleo há um caminho já documentado, com as 4 skills num texto só de instruções
para um Projeto, em `01-nucleo/chatgpt/`. Serve igual para um Projeto do Claude. As outras etapas
ainda não têm essa versão: use o `SKILL.md` direto, como no passo 2 acima.

## Privacidade

O `nucleo.md`, o `alvo.md`, o `cv-base.md` e os seus CVs nunca sobem neste repositório. Eles têm a
sua pretensão salarial, a sua carreira inteira e os seus dados de contato. Este repositório é
público e guarda só o método.

Telefone e e-mail não entram no `nucleo.md` nem no `alvo.md`: as skills de CV pedem esses dados na
hora e usam só no CV.

Se você quiser versionar o seu material, use um repositório privado, separado do código do seu
trabalho. Se preferir trabalhar dentro do clone deste repositório, o `.gitignore` da raiz já ignora
`nucleo.md`, `alvo.md`, `cv-base.md` e `fontes/`.

## Dentro desta pasta

- `01-nucleo/` · as 4 skills do Núcleo, em `01-nucleo/skills/`, mais a versão para ChatGPT em
  `01-nucleo/chatgpt/` e um README com o detalhe de como usar bem
- `02-alvo/` · a skill do Alvo, em `02-alvo/skills/`, com o template do `alvo.md`
- `03-cv-base/` · a skill do CV base do Alvo
- `04-cv-por-vaga/` · a skill do CV de cada vaga
- `05-cover-letter/` · a skill da cover letter
- `_comum/` · as regras de CV, o esqueleto em texto, o template oficial em PDF e o exemplo

## O template de CV

O template oficial em PDF está em `_comum/template-cv-rebase.pdf`, neste repositório. Em
`_comum/exemplos/cv-rebeca-exemplo.pdf` tem um CV de exemplo, já montado no template. A Rebeca é uma
pessoa fictícia e o CV foi inventado para servir de exemplo, então dá para olhar à vontade.
