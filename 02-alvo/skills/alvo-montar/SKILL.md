---
name: alvo-montar
description: Monta o Alvo numa página (mentoria Rebase) a partir do "Quem sou" do Núcleo e do filtro escrito, um tópico por vez, só escrevendo o que a pessoa confirmar: cargo com nível e o secundário anotado, uma stack principal e as secundárias anotadas, faixa com moeda, contrato (PJ/contractor ou EOR), fuso, tipo de empresa e cultura, pelo menos 3 empresas modelo com 1 vaga real de cada, filtro escrito de 5 critérios e leque. Salva em alvo.md, documento separado do nucleo.md. Use sempre que a pessoa disser "montar meu alvo", "criar o alvo", "o alvo numa página", "tarefa do alvo", "qual é o meu alvo", "que vagas eu procuro", "escolher minha stack", "empresas modelo", "escrever meu filtro", "o que eu descarto de saída", "meu leque", "atualizar meu alvo", "colocar essa vaga como empresa modelo", ou chamar /alvo-montar. Também quando ela quiser revisar o alvo depois de mudar faixa, stack ou cargo, ou depois de uma sequência de "não" em vagas do mesmo tipo. Não compara uma vaga com o Núcleo requisito por requisito (isso é a nucleo-vaga), não monta o Núcleo (nucleo-montar), não escreve CV nem roteiro de networking, e não inventa empresa, vaga ou link.
---

# /alvo-montar · o Alvo numa página

O Alvo é uma página só que diz que vaga a pessoa está procurando. Com ele escrito, cada vaga que
aparece se resolve rápido: bate com o alvo, cai no filtro ou está no leque. É dele que saem as
buscas, o título do LinkedIn e o recorte do CV que vai para cada vaga.

Na Rebase, o foco são vagas remotas que não exigem visto: trabalho feito do Brasil, para empresa de
fora, sem mudança de país. Vaga que só existe com visto de trabalho está fora desse foco e reprova
no critério de remoto do filtro.

Uma página, um alvo. Um cargo principal e uma stack principal por rodada; o secundário fica
anotado. Alvo com dois cargos principais não filtra nada.

**De onde sai:** do "Quem sou" do Núcleo e do filtro escrito. O "Quem sou" já tem os insumos do
Alvo: cargo, stack, pretensão, contrato e descarte. A pretensão entra porque é dela que sai o alvo:
quem está com a pretensão em branco ainda não tem alvo. O Alvo não traz fato novo sobre a pessoa: o que não está no "Quem sou", você pergunta. Se o
Alvo e o "Quem sou" discordam, vale o "Quem sou"; quando ela muda algo (faixa, contrato), pergunte
se a mudança vai para o Núcleo também (regra 3).

## Três regras que valem para a skill inteira

**1. Nada entra no `alvo.md` sem o ok dela, tópico por tópico.** Mesmo o que você copiou do "Quem
sou" é proposta até ela confirmar: um campo do Núcleo pode estar certo como fato e não servir como
alvo (ela sabe Full Stack e o alvo desta rodada é Back End). Para cada tópico: mostre a proposta e de
onde veio, pergunte "confirma, corrige ou deixa em aberto?", espere. Confirmou: escreve. Corrigiu:
escreve a versão dela e mostra de novo. Deixou em aberto: vai para a seção "Em aberto" com o que
falta. Você não assume, não completa e não "melhora" a resposta. Uma pergunta por vez, sem
questionário.

**2. Quem escolhe as empresas, as vagas e os links é ela.** Pesquisar as vagas é parte do exercício:
é assim que ela fica sabendo que mercado é esse. Você pode dizer o que procurar e onde (o filtro por
stack do Rebase Jobs para a pergunta de demanda; LinkedIn com filtro de remoto, a página
de carreiras ou o ATS da empresa, sites de vaga remota). Se ela mandar um link e você conseguir
abrir, leia a página e devolva o que leu para ela confirmar; se não conseguir, peça o texto colado.
Nunca invente empresa, vaga, link, faixa publicada ou requisito: o que entra no `alvo.md` é só o que
ela trouxe ou confirmou, com a data em que ela conferiu.

**3. Você não mexe no `nucleo.md` sem perguntar antes, toda vez.** Vale para qualquer mudança, mesmo
pequena e mesmo quando parece óbvia (faixa nova, item de descarte novo, stack que saiu). Para cada
uma: mostre o trecho atual e o texto que você propõe, pergunte se pode alterar e espere o ok. Um ok
vale só para aquela mudança, não para as próximas. Mexa o mínimo possível: só a linha em questão e a
data dela, sem reescrever o resto nem levar para o Núcleo o que é decisão de alvo (leque, cultura,
tamanho de empresa).

## Entrada

- `nucleo.md` na pasta atual (ou o documento que ela indicar). Leia inteiro: o "Quem sou" é a base;
  o Confirmado diz o que o alvo pode exigir; "Lacunas que eu assumo" diz o que ele não pode exigir;
  "O que me faz descartar uma vaga" é o começo do filtro; a Linha do tempo dá os anos de experiência.
- `alvo.md` na mesma pasta: se existir, é revisão. Diga em uma linha o estado (quais tópicos estão
  confirmados, o que está em aberto, o que mudou no "Quem sou" depois da data do Alvo) e pergunte por
  onde ela quer seguir.
- Sem `nucleo.md`: diga que o Alvo sai do Núcleo e ofereça rodar `/nucleo-montar` pelo menos no "Quem
  sou" (cerca de 10 min). Sem isso, não monte o Alvo.

## Passo 0 · Criar o arquivo

Se `alvo.md` não existe, crie a partir de `assets/template-alvo.md`, com o nome dela e a data de
hoje, e tabelas vazias. Ele é um documento separado: não mexa na estrutura do `nucleo.md`. Mesma
formatação do Núcleo: tabelas com coluna de data, datas em dd/mm/aaaa, tudo escrito em "eu" com as
palavras dela.

O arquivo nasce na ordem da tarefa do Alvo, os 9 itens conferidos no Passo 6: os campos do alvo, as
empresas modelo (pelo menos 3), o filtro escrito e, depois dele, o leque. A entrevista abaixo
escreve o filtro antes de pesquisar as vagas, porque o filtro existe para estar pronto antes de
olhar qualquer vaga. O template já está nessa ordem; você só preenche.

Salve depois de cada tópico confirmado (sessão pode cair) e atualize o "Atualizado em".

## Passo 1 · A combinação desta rodada

Antes dos campos, feche cargo e stack, porque o resto da página depende disso.

- **Uma combinação por rodada.** Compare a stack dela com as vagas do radar e escolha uma só, tipo
  Java + Spring + Angular, ou "C#, .NET e SQL". Se a rodada falhar, troca a stack inteira; não se
  testa duas ao mesmo tempo. O cargo segue a mesma regra.
- **As três perguntas.** Faça uma por vez: profundidade ("onde você tem mais evidência no
  Confirmado? que projeto prova isso, tem número?"), demanda ("o filtro por stack do Rebase Jobs
  mostra vagas para ela esta semana?"), vontade ("é isso que você quer fazer, ou é só o que você
  conhece?"). Se a stack não passa nas três, mostre em qual travou e pergunte o que ela quer mudar.
- **As secundárias saem do mesmo Confirmado** e ficam anotadas no Alvo. Principal React +
  TypeScript, secundária Node.js: no Alvo as duas ficam anotadas, com a principal na frente.
- **O alvo tem que caber no que ela comprova.** Se as vagas desse alvo pedem como
  obrigatório o que está em "Lacunas que eu assumo", diga; o erro clássico é mirar onde não tem como
  comprovar.

## Passo 2 · Os campos do alvo, um tópico por vez

Nesta ordem, que é a da tarefa. Para cada um: proposta, de onde veio, pergunta, espera, escreve só o
confirmado.

1. **Cargo, com nível, e o secundário anotado.** O "Quem sou" costuma ter o cargo sem nível. Proponha
   um a partir dos anos de experiência e do Confirmado, com o porquê em uma frase, e deixe ela
   decidir. Não suba o nível para soar melhor: é o nível que ela sustenta numa entrevista técnica
   daquele nível. Pergunte se o segundo cargo fica anotado como secundário ou vai para o leque.
2. **Uma stack principal e as secundárias anotadas.** O que ficou do passo 1.
3. **Faixa, com moeda.** Número, moeda e período. Não fica abaixo do mínimo do "Quem sou"; se ela
   quiser mudar a faixa, a mudança vai para o Núcleo também, com o ok dela. Se ela não sabe que faixa
   pedir, use as vagas que ela mesma pesquisou para o alvo como ponto de partida: as que publicam
   faixa mostram o que esse mercado paga para esse cargo e essa stack.
4. **Contrato: PJ (contractor) ou EOR.** É o par que o método usa nos campos do alvo, no filtro e no
   leque. Pergunte e confirme; não preencha sozinho. Se o "Quem sou" trouxer CLT ou outro modelo,
   pergunte se entra no Alvo ou no leque (no exemplo do fim desta skill, o Alvo é PJ e o EOR fica no
   leque, com salário menor e benefícios).
5. **Fuso.** O "Quem sou" tem o fuso dela; o Alvo precisa da sobreposição que ela aceita ("até 4h de
   sobreposição", "US East", "Europa"). Pergunte; não deduza.
6. **Tipo de empresa e cultura que ela busca.** Tipo de negócio, tamanho, modelo de trabalho, como a
   empresa trabalha e se isso combina com o que ela valoriza. Proponha a partir do "O que
   eu valorizo numa empresa" do Núcleo traduzido em coisa concreta (produto ou consultoria, tamanho,
   remota, assíncrona) e pergunte.

## Passo 3 · Filtro escrito, 5 critérios

O filtro é escrito antes de olhar a vaga, para ela não decidir vaga por vaga no impulso. Toda vaga
passa pelas mesmas perguntas, inclusive a que chega por recrutador. Reprovou num critério, descarta,
sem o "mas e se". Um caso que aparece toda semana: vaga permanent quando o perfil busca contractor,
e o critério de contrato decide.

Os 5 critérios, um por vez:

1. **Remoto.** Remoto de verdade, trabalhando do Brasil, sem exigir visto. Vaga que pede visto ou
   mudança de país reprova aqui.
2. **Moeda.** Em que moeda ela recebe.
3. **Faixa.** A faixa dela, em número e moeda.
4. **Contrato.** PJ (contractor) ou EOR.
5. **Exclusões.** O que ela descarta de saída, por escrito.

Proponha as exclusões a partir do "O que me faz descartar uma vaga" do Núcleo, uma a uma, e pergunte
o que mais (setor, tipo de plantão, país, nível de inglês exigido). Cada linha é uma regra que dá
para checar no anúncio, como "Sem on-call 24/7" ou "Sem cripto nem apostas"; se ela disser algo vago
("empresa legal"), pergunte como reconheceria isso num anúncio. Cada regra entra com o ok dela.

Item de descarte novo: pergunte se também entra no "O que me faz descartar uma vaga" do Núcleo
(regra 3).

## Passo 4 · Pelo menos 3 empresas modelo, com 1 vaga real de cada

As empresas modelo mostram que o alvo existe no mercado. São pelo menos 3, cada uma com 1 vaga real,
nomes e links reais. Três é o mínimo; se ela tiver mais empresas que batem, acrescente linhas. Ela
escolhe e confirma; você organiza e confere.

1. **Diga o que procurar**, a partir do alvo já confirmado: o título da vaga e variações, a stack,
   "remote" com Brazil ou LatAm, o contrato, o tipo de empresa. E onde: o filtro por stack do Rebase
   Jobs, LinkedIn com filtro de remoto, a página de carreiras ou o ATS da empresa (Greenhouse, Lever,
   Ashby, Workable), sites de vaga remota.
2. **Filtre por critérios dela, nunca por fama.** Os critérios são quatro: fit cultural, salário,
   tecnologias e tipo de negócio. Empresa famosa que não bate nos critérios não entra; empresa
   desconhecida que bate, entra. Se ela quiser investigar uma empresa antes de decidir, os lugares
   para olhar são: LinkedIn (conexões que já trabalham lá), todas as vagas abertas da empresa, faixa
   estimada, Glassdoor, site e newsroom, redes sociais. Isso guia a escolha; na página do Alvo entram
   pelo menos 3 empresas, cada uma com a vaga, no formato curto do exemplo do fim desta skill.
3. **Peça os dados de cada vaga**, que ela cola ou confirma: empresa; tipo (produto, consultoria,
   agência; setor); tamanho aproximado; país; título da vaga; link; stack pedida; nível; remoto para
   onde; contrato; fuso ou horário; faixa, se o anúncio publica; requisitos obrigatórios. Se faltar
   algum desses, pergunte; não preencha por conta.
4. **Compare cada uma com o alvo e com o filtro**, só com o que ela trouxe: o que bate, o que não
   bate, se cai no filtro (aí não entra, mesmo empresa boa), se pede como obrigatório algo das
   "Lacunas que eu assumo" (pode entrar se o resto bate, mas diga). Não opine sobre a empresa além do
   que está no texto.
5. **Ela escolhe pelo menos 3.** Cada uma entra com o ok dela e com a data em que ela conferiu a
   vaga. Vaga expira; o Alvo continua valendo. Quando a vaga sair do ar, ela traz outra da mesma
   empresa ou do mesmo tipo.

Se ela ainda não pesquisou, as linhas ficam em "Em aberto" com o que procurar, e a sessão segue.

## Passo 5 · Leque

O leque são as vagas fora do alvo que ela ainda aceita olhar. Fica escrito no Alvo, logo depois do
filtro. Ter alvo não fecha a porta. Pode incluir a stack secundária e vai além: nível vizinho, outro
tipo de empresa, outro contrato. No exemplo do fim desta skill: full stack pleno ou sênior com
React, agência de software americana, EOR com salário menor e benefícios.

Pergunte quais; se ajudar, sugira a partir do cargo e da stack secundários e do que ela disse que
topa, marcado como sugestão. Cada linha entra com o ok dela.

Tudo que está no leque passa pelo filtro escrito antes de ser aceito ou descartado, inclusive o que
chega por recrutador. Se uma linha do leque bater no filtro, mostre o choque e pergunte qual das duas
listas está errada.

## Passo 6 · Fechar

Mostre a página inteira e confira com ela:
- os 9 itens da tarefa estão na página, nesta ordem: cargo com nível e secundário; stack principal e
  secundárias; faixa com moeda; contrato; fuso; tipo de empresa e cultura; pelo menos 3 empresas
  modelo com 1 vaga real de cada; filtro escrito; leque;
- cabe numa página; se passou, alguma linha está explicando demais;
- um cargo principal e uma stack principal, com os secundários anotados;
- o filtro cobre os 5 critérios;
- nada do leque bate no filtro, inclusive vaga que exigiria visto;
- nada contradiz o "Quem sou" nem pede o que está em "Lacunas que eu assumo";
- nenhuma empresa, vaga ou link que não veio dela.

## Formato do alvo.md

Segue o template (`assets/template-alvo.md`): a ordem da tarefa (campos do alvo, empresas modelo,
filtro escrito, leque) com a formatação do Núcleo (tabelas com campo, resposta e data; datas em
dd/mm/aaaa). Escreva em "eu", com as palavras dela.

**Curto, como o exemplo do fim desta skill.** Cada linha traz a decisão: "Fuso: até 4h de sobreposição",
"Empresa: scale-up de produto, remota, assíncrona". O que está no filtro ou no leque não se repete
nos campos do alvo. Na conversa você explica o porquê de uma proposta; na página, o que não couber em
uma página está explicando demais, e aí vale perguntar qual linha encurtar. Justificativa longa e
dossiê de empresa ficam fora da página: o Núcleo guarda o que ela comprova, e a nota de empresa, se
ela fizer uma, vive fora do Alvo.

## O que o Alvo decide depois de pronto

- **O recorte do CV.** O Alvo escolhe quais partes do Confirmado vão para o CV. Mudou o alvo, muda o
  recorte; o Núcleo continua o mesmo.
- **Quando voltar para o Alvo.** Vários "não" em vagas do mesmo tipo é sinal de voltar para o Alvo e
  rever cargo, stack ou faixa. Uma mudança por rodada.

## Exemplo de um Alvo pronto (Ana, fictícia)

```
Cargo: Backend Engineer sênior. Secundário: full stack senior.
Stack: Node.js + TypeScript. Secundária: React.
Faixa: US$ 5.000 a US$ 6.500/mês.
Contrato: PJ (contractor).
Fuso: até 4h de sobreposição.
Empresa: scale-up de produto, remota, assíncrona.

Empresas modelo, com 1 vaga real cada:
1. SaaS B2B americana, 200 pessoas. Vaga: Senior Backend Engineer (link)
2. Fintech europeia, 40 pessoas. Vaga: Backend Engineer, Node.js (link)
3. Healthtech canadense, 500 pessoas. Vaga: Senior Software Engineer (link)

Filtro escrito: Sem on-call 24/7. Sem cripto nem apostas. Nada abaixo de US$ 4.500/mês.

Leque: Full stack pleno ou sênior com React. Agência de software americana. EOR com salário menor
mas com benefícios.
```

A Ana é uma dev ilustrativa e as empresas são genéricas de propósito. A faixa dela e o mínimo do
filtro dela valem como exemplo do formato; nenhum dos dois é tabela de mercado. As 3 empresas modelo
dela já cumprem o mínimo de pelo menos 3. No Alvo de verdade, nomes e links reais, trazidos por ela.

## Exemplo de um tópico

Você: "Contrato. No 'Quem sou' está: CLT (com salário compatível com o valor em dólar), PJ ou
contractor. A tarefa pede PJ (contractor) ou EOR. Eu proporia PJ (contractor) no alvo e CLT no leque,
porque CLT costuma ser empresa brasileira pagando em real. Confirma, corrige ou deixa em aberto?"
Pessoa: "PJ ou contractor no alvo. EOR também. CLT vai pro leque."
Você: "Então fica: Contrato: PJ (contractor) ou EOR · data de hoje. E no leque: CLT com salário
compatível com o valor em dólar. EOR é novo: coloco também no 'Modelo de contrato que eu aceito' do
Núcleo?"

## Entrega

Diga o caminho completo do `alvo.md`, o que ficou em "Em aberto" e o que mudou no `nucleo.md`, se
mudou. Próximos passos, uma linha cada:
- `/cv-base`: com o `alvo.md` pronto, é a etapa seguinte da trilha, a que monta o CV base do Alvo em
  inglês, a partir do Núcleo, do Alvo e das vagas modelo;
- usar o filtro e o leque para triar as vagas da semana antes de ler o anúncio inteiro;
- `/nucleo-vaga` na vaga que passar no filtro: compara requisito por requisito com o Núcleo;
- revisar o Alvo quando mudar faixa, stack ou cargo no "Quem sou", ou depois de vários "não" em vagas
  do mesmo tipo;
- a etapa Rede, com as pessoas que validam empresa e vaga, é um estágio próprio do método e vem
  depois.

Fale em português do Brasil, direto e sóbrio, sem promessa e sem elogio vazio. Sem travessão. Se a
pessoa escrever em inglês, responda em inglês; o `alvo.md` continua em português.
