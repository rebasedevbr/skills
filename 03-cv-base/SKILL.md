---
name: cv-base
description: Monta o CV base do Alvo em inglês, no template da Rebase, a partir do Núcleo, do Alvo e das vagas modelo do Alvo (3 é a recomendação; com menos, escreve mesmo assim e avisa), e entrega junto de onde saiu cada número, o que ficou de fora e as lacunas. Use quando o aluno quiser montar o primeiro CV no método, refazer o CV base depois de trocar o Alvo ou revisar um CV base já montado. Não gera a versão de uma vaga específica (isso é a skill cv-por-vaga), não escreve cover letter, não reescreve o Núcleo nem o Alvo e não procura vagas.
---

# CV base do Alvo (template da Rebase)

Esta skill monta o CV base do Alvo, em inglês, no template da Rebase, a partir do Núcleo, do Alvo e
das vagas modelo do Alvo. O CV base nasce com um alvo: um CV base que tenta cobrir todas as áreas
volta a ser um CV genérico.

Ele não é o CV de nenhuma vaga. Para uma vaga específica, use `/cv-por-vaga` depois, que parte deste
CV base e ajusta pela descrição da vaga.

Um alvo por rodada: um CV base por Alvo, nada de dois CVs ao mesmo tempo. Se a rodada não andar, o que
se troca é o Alvo, com o que a pessoa aprendeu anotado, e aí sai outro CV base.

A conversa com a pessoa sai em português. O CV sai em inglês.

## Materiais

- **`../_comum/cv-regras.md`** · as regras que valem para qualquer CV do método: fonte da verdade,
  estrutura, resumo, bullets com número, números sensíveis, checklist de escrita, formato que o parser
  lê, tamanho e teste de ATS. Leia antes de escrever qualquer linha. Valem as regras de lá.
- **`../_comum/template.md`** · o esqueleto em texto.
- **`../_comum/template-cv-rebase.pdf`** · o template oficial em PDF.
- **`../_comum/exemplos/cv-rebeca-exemplo.pdf`** · um CV fictício já montado no template, para ver o
  formato pronto.

## O que você precisa passar

1. **O `nucleo.md` inteiro** (na pasta atual, colado ou o link). A skill usa o "Quem sou", a Linha do
   tempo e o Confirmado. Se você passar um link e a IA não conseguir abrir, ela pede o conteúdo
   colado. Sem `nucleo.md`, a skill para e manda rodar `/nucleo-montar`, pelo menos até o "Quem sou" e
   a Linha do tempo.
2. **O `alvo.md`** (cargo com nível, stack principal, stacks secundárias, empresas modelo). Sem
   `alvo.md`, ou sem cargo e stack principal decididos, a skill para e manda rodar `/alvo-montar`.
   Alvo com lacuna já serve: se faltam outros itens (faixa, contrato, fuso), o que falta vai para o
   "Em aberto" e o CV base sai do que já está decidido. Sem cargo e sem stack principal não há título
   nem stack para pôr na frente.
3. **As vagas modelo do Alvo:** pelo menos 3 vagas reais das empresas modelo, com o texto colado
   inteiro (o link só se a IA conseguir abrir; se não, ela pede colado). O CV base parte de pelo
   menos 3 vagas modelo e nunca de uma vaga específica, porque moldar o CV a uma vaga só não seria o
   ideal. Com menos de 3, ou com nenhuma, a skill pede as que faltam e explica numa linha por que a
   recomendação é 3. Se você seguir mesmo assim, ela escreve o CV base e registra o aviso na saída:
   este CV nasceu de menos de 3 vagas modelo e precisa de revisão quando as outras aparecerem.
   Continua valendo que o CV base não se molda a uma vaga como se fosse candidatura. Essas vagas não
   são a vaga de uma candidatura: se você passar a vaga para a qual vai se candidatar no lugar das
   modelo, a skill explica que isso é o CV por vaga e manda para `/cv-por-vaga`, depois que o CV
   base existir.
4. **Os dados de contato que vão na linha de contato do CV:** telefone com +55, e-mail, LinkedIn e
   GitHub. Se não estiverem nos materiais que você passou (CV antigo, Referências do Núcleo), a skill
   pergunta na hora. Eles não entram no `nucleo.md` nem no `alvo.md`: ficam só no CV.
5. **Opcional: o seu CV antigo.** Serve só para a IA descrever em 2 linhas a distância entre ele e o
   Alvo (que cargo e que stack uma IA leria nele hoje). Ele nunca é fonte de fato: fato sai só do
   Confirmado. Se o CV antigo tem algo que não está no Confirmado, isso vai para a lista de lacunas.

Se faltar algo importante, a IA pergunta antes de escrever.

## Passos

1. **Ler o Alvo e fixar o topo.** Um cargo com nível por extenso, a stack principal e as
   secundárias. A forma do título é a do template em PDF, em até três blocos separados por "·":
   cargo com nível, stack e domínio, como em "Senior Software Engineer · Backend (Go, PostgreSQL) ·
   Fintech". O terceiro bloco entra só quando ajuda e pode ficar de fora. O cargo oficial de cada
   emprego continua como está na Linha do tempo. Cargo secundário e stacks secundárias não entram no
   título; as secundárias entram nas categorias de Skills, atrás da stack do Alvo. Se o Alvo tem 2
   cargos principais ou 2 stacks principais, pare e pergunte qual vale nesta rodada, porque o outro
   vira secundário. Se a dúvida é entre 2 stacks, escolhe-se 1 e a outra fica anotada como
   secundária. Para ajudar a escolher, 3 perguntas: profundidade (em qual área a pessoa sustenta uma
   conversa técnica em detalhe, em inglês, com quem trabalha com aquilo todo dia), demanda (o que
   aparece nas vagas que ela está vendo) e o que ela quer fazer nos próximos anos. Use essas
   perguntas só se o Alvo ainda não decidiu. Alvo já decidido não se reabre aqui: isso é da skill do
   Alvo.
2. **Ler as vagas modelo, como um conjunto.** Para cada vaga, liste os requisitos obrigatórios e os
   desejáveis, no vocabulário do anúncio. Depois cruze as vagas: o que se repete em 2 ou 3 delas é o
   que o mercado do Alvo pede. Os usos permitidos são só estes três: (a) conferir como o mercado chama
   o cargo e a stack, para escolher o nome de mercado do título e a ordem da stack em Skills, sem
   inventar nada; (b) decidir qual linha do Confirmado abre o CV; (c) listar como lacuna o requisito
   que se repete e não tem resposta no Confirmado. Proibido: moldar o CV a uma das vagas, copiar frase
   de anúncio ou acrescentar o que o anúncio pede e o Confirmado não tem. É aqui que esta etapa se
   separa da outra: aqui as vagas modelo calibram o CV base, e em `/cv-por-vaga` a vaga específica é o
   roteiro.
3. **Escolher o que entra, só do Confirmado.** Para cada experiência do Confirmado, a pergunta é se
   ela prova o cargo e a stack do Alvo. Nunca entram: Pendentes (P), "O que eu não digo", salário
   atual e pretensão. Receita, custo e preço de cliente em valor absoluto seguem a recomendação de
   `../_comum/cv-regras.md`: ficam se a pessoa sabe que pode expor o número, viram comparação, número
   relativo, contagem ou preço público (como "cut cloud cost by 30%") se ela sabe que é privado ou
   confidencial, e na dúvida ficam de fora. O que fica fora do Alvo entra contado do ponto de vista do
   Alvo: no exemplo do artigo "Currículo genérico", o pipeline de dados virou "os serviços que
   alimentam o pipeline", a infra virou "o deploy desses serviços" e o mobile foi para a última
   linha. Em Skills, a área fora do Alvo entra numa categoria depois, ou no fim da categoria
   certa, sem competir com a stack do Alvo no topo. Mostre a seleção à pessoa antes de escrever: o
   que entra, o que fica de fora e por quê. Espere o ok ou a correção, porque quem decide é ela; o
   CV é dela.
4. **Escolher a linha que abre o CV.** Dentro da experiência recente, o primeiro bullet é a linha do
   Confirmado que mais prova o cargo e a stack do Alvo, mesmo que outra linha tenha um resultado
   maior: quem quer backend abre com a linha de API, mesmo que a de mobile tenha o número mais
   impressionante. Confira duas coisas nessa linha: ela tem a stack do Alvo? Ela tem número? Se não
   tem número, tudo bem, o bullet fica sem número e sem advérbio, e a lacuna vai para a lista. Nunca
   inventar número. Experiência antiga continua depois da recente, e nada vem antes do título.
5. **Escrever de cima para baixo**, na ordem de leitura de quem abre o CV, seguindo
   `../_comum/cv-regras.md`: título, resumo (2 ou 3 linhas, mesma especialidade do título, com 1
   número tirado do corpo do CV), Work Experience com os bullets do Alvo primeiro, Skills (de 3 a 5
   categorias, com a stack do Alvo na frente), Projects & Open Source se houver prova pública
   relevante, Education e Languages com o nível. Confira que a timeline fecha a conta: os anos
   declarados no resumo aparecem no CV, e os anos iniciais podem ficar numa linha só. Cada bullet
   responde quanto, comparado com o quê e em quanto tempo.
6. **Passar o checklist de escrita** de `../_comum/cv-regras.md` em cada bullet e no resumo, e rodar
   as checagens abaixo.
7. **Entregar a saída** no formato abaixo e fechar com o próximo passo.

## Exemplo fictício: o topo do CV base

Exemplo fictício, números ilustrativos. A Rebeca é a pessoa inventada do exemplo em
`../_comum/exemplos/cv-rebeca-exemplo.pdf`, e os números abaixo são os dela.

Antes, genérico:

```
Rebeca Lima
Software Developer | Backend | Full Stack | DevOps

Passionate developer with experience in many technologies. Contributed to several projects
and always eager to learn new tools.

Software Developer · NimbleBooks · 2020 to Present
• Responsible for improving the performance of the billing API.
• Worked on a webhook service for customers.

Skills: Node.js, TypeScript, JavaScript, React, Fastify, Express, PostgreSQL, Redis, Jest,
Docker, Grafana, REST APIs
```

Depois, com o Alvo "Senior Backend Engineer, Node.js":

```
Rebeca Lima
Senior Backend Engineer · Node.js, TypeScript · Billing and integrations

Backend engineer with 9 years building Node.js and TypeScript APIs across 4 companies.
Maintains a webhook that handles about 500k events per day for a B2B SaaS, and works in
English with a distributed product team since 2020.

Software Developer · NimbleBooks · 2020 to Present
• Maintain a webhook that handles about 500k events per day; added retries with exponential
  backoff and a dead-letter queue to make delivery more reliable (Node.js, TypeScript).
• Wrote the contract tests that ran for 6 weeks against the old and new billing API during
  the 2022 migration (Node.js, TypeScript).
[... cargos anteriores, no formato do template, até fechar os 9 anos ...]

SKILLS
Backend: Node.js, Fastify, Express, REST APIs, webhooks
Programming languages: TypeScript, JavaScript, SQL
Data: PostgreSQL, Redis
Frontend: React
Quality & operations: Jest, contract tests, Docker, Grafana

EDUCATION & LANGUAGES
Bachelor's degree in Computer Science · 2018
Languages: English (working language since 2020), Portuguese (native)
```

O título virou um cargo só, o do Alvo, em três blocos, com o cargo oficial ainda Software Developer.
O resumo puxa 1 número do corpo. Os dois primeiros bullets respondem ao Alvo com número. Skills tem 5
categorias, a de backend na frente, e o que está fora do Alvo entrou numa categoria depois, sem
competir com a stack do Alvo no topo. As linguagens de programação ficam numa categoria chamada
Programming languages; "Languages" sozinho é idioma e fica na seção Education & Languages, com o
cabeçalho visível, para ninguém ler o idioma como categoria de Skills. A linha entre colchetes marca
onde o resto da timeline entra. Na linha de Languages, o nível entra quando está no Núcleo, no
formato "English (C1), working language since 2020".

## Saída

1. **O CV base em inglês**, no formato do template, pronto para colar no Google Docs ou no Word, e
   salvo como `cv-base.md` na pasta atual, ao lado do `nucleo.md` e do `alvo.md`. Se já existir um
   `cv-base.md`, pergunte antes de sobrescrever; para um Alvo novo, sugira guardar o anterior com a
   data no nome.
2. **De onde saiu cada número**, em português, numa lista curta: o número no CV, o item C do Núcleo e
   como a pessoa sabe. É a conferência de cada número contra a tabela de Confirmados.
3. **O que ficou de fora e por quê**, em 3 a 6 linhas curtas: Pendentes com número que subiria se
   validado (indicando `/nucleo-validar`), absolutos que viraram relativos, áreas fora do Alvo que
   entraram numa categoria de Skills depois da stack do Alvo.
4. **Lacunas e avisos**, em português: requisito que se repete nas vagas modelo e não tem resposta
   no Confirmado, números que faltam, qualquer dúvida da IA. A pessoa decide; a IA deixa em aberto.
   Se o CV base nasceu de menos de 3 vagas modelo, o aviso abre a lista: o CV saiu de menos vagas do
   que a recomendação e precisa de revisão quando as outras aparecerem.
5. **Próximo passo:** para cada vaga desse Alvo, `/cv-por-vaga` parte deste CV base e se ajusta pela
   descrição da vaga. Mais o teste de ATS, abaixo.

## Checagens

As de escrita, formato e tamanho estão em `../_comum/cv-regras.md`. Aqui ficam as do CV base, que a
IA confere e relata antes de entregar:

- Um título só, e igual ao cargo do Alvo.
- O resumo e o título falam da mesma especialidade.
- Todo número tem um item C correspondente.
- Nada de Pendentes (P).
- Nada de "O que eu não digo".
- Datas e cargos oficiais iguais à Linha do tempo do Núcleo.
- A stack do Alvo está na frente: Skills tem de 3 a 5 categorias e a primeira é a do Alvo. O CV não
  virou lista de áreas. Se o topo de novo parece o "antes" do artigo "Currículo genérico", com 4
  áreas no título e mais de 20 skills, refaça.
- **Teste dos 20 segundos:** se uma pessoa lesse só o título e o resumo, que cargo e que stack ela
  identificaria? Tem que bater com o Alvo. A IA responde em 2 linhas e a pessoa julga.
- Nenhuma frase copiada de vaga modelo.

## Depois da IA, com você

Rode o teste de ATS em 4 passos de `../_comum/cv-regras.md`, que a IA não consegue fazer por você.

Quem tem acesso ao Rebase Jobs pode usar descrições reais de vagas do Alvo para montar e testar as
versões, depois que o CV base estiver pronto.

## O que a IA deve evitar

- Completar uma lacuna com um fato plausível. A pergunta certa é "isso está no seu Confirmado?".
- Usar uma vaga modelo como se fosse a vaga da candidatura.
- Gerar CV base para dois Alvos ao mesmo tempo.
- Reescrever o Núcleo ou o Alvo. Se perceber que um dos dois está errado, aponte e mande para a skill
  certa, sem mexer no arquivo.
- Pesquisar vaga na internet pela pessoa. As vagas modelo são as que ela trouxe do Alvo.
- Espelhar o anúncio.
