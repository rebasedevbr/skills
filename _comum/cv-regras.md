# Regras do CV da Rebase

As regras que valem para qualquer CV do método: o CV base do Alvo e cada versão por vaga. Duas skills
leem este arquivo, `cv-base` (monta o CV base) e `cv-por-vaga` (monta a versão de uma vaga), as duas
apontando para `../_comum/cv-regras.md`. O caminho funciona no repositório e também depois de instalar
a pasta `_comum` ao lado das skills.

Leia este arquivo antes de escrever qualquer linha de CV. O que é específico de cada etapa (como
montar o CV base, como ler a vaga, o que mudou e por quê) está no `SKILL.md` daquela etapa.

## Fonte da verdade

- Só entra no CV o que está no **Confirmado** do Núcleo (C1, C2, C3...), mais o "Quem sou", que conta
  como Confirmado. Tudo que está no CV a pessoa sustenta em detalhe numa entrevista.
- **Pendentes (P1, P2...) nunca entram.** Número que ainda não foi conferido espera; o caminho para
  subir é `/nucleo-validar`.
- **"O que eu não digo" nunca entra.**
- **"Lacunas que eu assumo" não viram pretensão do CV.** A lacuna que a pessoa assume fica na lista de
  lacunas da saída, nunca virando uma linha do CV.
- **Nada inventado:** nem skill, nem responsabilidade, nem número, nem data, nem cargo.
- Cite os itens do Núcleo com o prefixo (C4, P2), nunca só "o 4".

## Idioma

O CV sai em inglês. A conversa com a pessoa, as notas e as listas da saída saem em português.

## Template e materiais

- **Template oficial em PDF:** `template-cv-rebase.pdf`, nesta pasta `_comum`.
- **Esqueleto em texto:** `template.md`, nesta pasta.
- **Exemplo fictício já montado no template:** `exemplos/cv-rebeca-exemplo.pdf`. A Rebeca é uma pessoa
  inventada e o CV foi feito para servir de exemplo, então dá para olhar à vontade.

Os três arquivos ficam neste repositório, na pasta `_comum`. Não há material fora dele.

## A estrutura, de cima para baixo

A ordem abaixo é a ordem de leitura de quem abre o CV.

1. **Nome e título.** Um cargo só, com o nível por extenso ("Senior", nunca "Sr."). O formato é o do
   template em PDF, em até três blocos separados por "·": o cargo com nível, a stack e o domínio.
   Exemplo: "Senior Software Engineer · Backend (Go, PostgreSQL) · Fintech". O terceiro bloco entra
   só quando ajuda e pode ficar de fora. Nunca "Backend | Full Stack | DevOps". No CV base o título é
   o cargo do Alvo; na versão por vaga ele pode ser o da vaga, com as regras da skill `cv-por-vaga`.
2. **Contato numa linha só, no corpo do CV:** cidade, Brazil, "Remote (UTC-3)", telefone com +55,
   e-mail, LinkedIn e GitHub, fora de cabeçalho e de rodapé. Telefone e e-mail não ficam no
   `nucleo.md` nem no `alvo.md`: se não estiverem nos materiais que a pessoa passou (CV antigo, por
   exemplo), pergunte na hora e use só no CV. LinkedIn e GitHub saem das Referências do Núcleo ou do
   CV antigo; se faltarem, pergunte também, sem gravar no Núcleo.
3. **Summary** logo abaixo do contato.
4. **Work Experience**, antes de Skills.
5. **Skills**, depois de Work Experience.
6. **Projects & Open Source**, opcional, só se for prova pública relevante.
7. **Education** e **Languages**, curtas, no fim.

### Resumo

2 ou 3 linhas, da mesma especialidade do título, com nível, anos, stack e **1 número tirado do corpo
do CV**. Voz ativa, sem "I" e sem "contributed to": diga o que a pessoa fez e em qual área. Exemplo
fictício, só do formato: "Contributed to API development." vira "Built APIs for payment processing."
O número do resumo nunca é novo; ele repete um número que já está num bullet.

### Experiência

- A experiência recente vem primeiro, e dentro de cada cargo os bullets do Alvo (ou da vaga) vêm
  primeiro. Nada vem antes do título.
- Cargo antes da empresa. Quando houve promoção, a empresa aparece uma vez e cada cargo embaixo, com
  as próprias datas.
- Uma frase de contexto da empresa (setor, porte, clientes, país) antes dos bullets, só nos 2 ou 3
  cargos recentes.
- Quantidade de bullets: de 3 a 5 no cargo atual, de 2 a 3 nos cargos de uma promoção e de 1 a 2 nos
  cargos mais antigos. Quanto mais antigo, menos bullets.

### Skills

- O formato é o do template em PDF: de 3 a 5 categorias (Programming languages, Backend & Data,
  Cloud & DevOps, AI tools, ou os nomes que fizerem sentido para a pessoa), só com o que ela defende
  numa entrevista técnica.
- A categoria de linguagem de programação chama-se **Programming languages**. "Languages" sozinho
  fica para idioma, na seção Education & Languages (ou numa seção Languages no fim), nunca como
  categoria de Skills. Se as linguagens já aparecem dentro de outra categoria, como Backend, não
  crie uma categoria só para elas.
- A stack do Alvo (no CV base) ou da vaga (na versão) vai na frente: a primeira categoria e as
  primeiras skills de cada categoria relevante são as dela.
- Siglas por extenso uma vez (Amazon Web Services). Sem colunas e sem barras de nível.
- O "antes" do artigo "Currículo genérico" tem mais de 20 skills numa lista só, sem prioridade
  nenhuma. É exatamente o que esta regra evita.

### Languages (o idioma, no fim do CV)

- O inglês aparece com o nível, numa linha explícita: "English (C1)". Quem recruta não deveria
  adivinhar.
- Junto do nível, de onde ele vem pelo uso, quando a pessoa tem isso no "Quem sou": "English (C1),
  working language since 2020", "daily work language with a US team".
- Se o nível não está no Núcleo, pergunte. Não suponha um nível.

## A timeline fecha a conta

- Se o CV declara 8 anos, os 8 aparecem. Os anos iniciais podem ficar resumidos, mas não somem: uma
  linha só resolve, no formato do template, "Earlier career · Brazil · 2018 to 2021".
- Datas, cargos oficiais e nomes de empresa vêm da **Linha do tempo** do Núcleo e não mudam. Quando
  outra fonte (CV antigo, LinkedIn, blog) discordar, vale a Linha do tempo.
- O título do topo pode ser o do alvo mesmo com o cargo oficial diferente: cargo oficial Software
  Developer, título do topo "Senior Backend Engineer · Node.js, TypeScript".
- **Lacuna de datas:** não mexa no CV. A pessoa tem uma resposta curta pronta.
- **Datas sobrepostas:** o CV mostra as datas como foram, e a pessoa tem a resposta pronta.

## Bullet com número

- Cada bullet do Alvo (ou da vaga) responde 3 perguntas: **quanto, comparado com o quê e em quanto
  tempo.** Exemplo: de 900 ms para 250 ms, em 4 meses.
- A fórmula: "Accomplished X as measured by Y by doing Z."
- Verbo simples no começo (cut, built, moved), sem "Responsible for", "Worked with", "Helped".
- A stack vai no fim, entre parênteses.
- **Advérbio no lugar de número é erro.** Se há o número, escreva o número. Se não há, o bullet fica
  sem advérbio ("significantly" não prova nada) e a lacuna vai para a lista da saída.
- Sem número exato, uma estimativa honesta serve ("about half", "~300 a month"), e só quando a pessoa
  consegue explicar de onde ela veio.

Dois exemplos, os dois fictícios e com números ilustrativos:

```
Antes:  Reduced the latency of the orders API.
Depois: Cut the p95 latency of the orders API from 900 ms to 250 ms in 4 months, reworking queries
        and adding a Redis cache (Java, Spring Boot, PostgreSQL).

Antes:  Worked on batch jobs.
Depois: Cut daily report processing from 2 hours to 20 minutes by replacing repeated queries with a
        single batch.
```

O "antes" dos dois é verdade e não prova nada. O número transforma a afirmação em prova.

## Números sensíveis

- Receita, custo e preço de cliente em valor absoluto: se você sabe que pode expor o número, ele fica,
  inclusive em valor absoluto. Se sabe que é privado ou confidencial, ele sai e vira comparação, número
  relativo, contagem ou preço público: "cut cloud cost by 30%". Na dúvida, fica de fora.
- Salário atual e pretensão salarial não entram no CV.

## Seis padrões de escrita

1. **Número que a pessoa consegue contar.** Se foram 2 de 4, escreva "2 of 4" no CV em inglês, nunca "3 of 4".
2. **Tempo verbal certo.** Passado só para o que já rodou; o que está em andamento fica no presente.
3. **O que não foi conferido** fica conservador ou sai do CV.
4. **Jargão interno** vira palavra que alguém de fora da empresa entende: o nome interno do projeto
   vira "billing platform".
5. **Se a vaga pede escrita, mostre que a pessoa escreve:** doc técnico, RFC, post.
6. **Lacuna de datas:** não mexa no CV (a regra está em "A timeline fecha a conta").

A regra que fecha os seis: na dúvida, o número fica conservador ou sai.

## Checklist de escrita

Passe em cada bullet e no resumo:

- Sem verbos de drama: championed, drove, spearheaded. Troque pelo que a pessoa fez: cut, built,
  moved.
- Sem clichê de IA: passionate, results-driven, leveraged, in today's fast-paced.
- Números em dígitos: 4, nunca "four".
- Inglês simples e americano.
- Sem "I" e sem "my" nos bullets.
- Nunca inventar número.
- Todo bullet do cargo atual tem tecnologia e resultado.
- Inglês revisado por outra pessoa ou por uma ferramenta antes de enviar.
- Prova no bullet, não adjetivo no summary: se o summary diz "careful" ou "reliable", algum bullet
  precisa provar isso.

## Contratação

Escreva "contractor" ou "via EOR" (por exemplo "Available as contractor (Brazilian company) or via
EOR"). "PJ" fica de fora, porque quem lê fora do Brasil não conhece a sigla.

## O formato que o parser do ATS lê

1. Uma coluna, sem tabela, gráfico ou caixa de texto.
2. Contato no corpo do CV, fora do cabeçalho e do rodapé.
3. Seções com nome padrão: Work Experience, Skills.
4. PDF com texto selecionável. Google Docs e Word exportam texto de verdade; PDF escaneado,
   exportado como imagem ou com o texto achatado não tem texto para ler. CVs feitos no Canva e no
   Claude Design costumam ter esse problema.

Mesmo com texto, duas colunas, tabela, caixa de texto e contato no cabeçalho atrapalham.

Sem foto, sem idade, sem estado civil, sem CPF e sem endereço completo. O espaço do topo vai para o
cargo, para a stack e para o que a pessoa fez.

**Por quê:** o parser tira nome, cargos e datas do texto, e layout complicado faz os campos chegarem
errados ou vazios. Não diga que o robô rejeita tudo. O ponto é o campo chegar certo para quem recruta.
A IA da fila pode ordenar candidatos sem rejeitar ninguém, e o que acontece depois depende da empresa
e de como ela configurou o processo.

Sem truque para IA e sem encher o CV de palavra-chave. Use a palavra da vaga que a pessoa de fato
usou, escrita como na vaga.

## Tamanho e formato do arquivo

- **Tamanho:** o ideal são 2 páginas. Pleno de 1 a 2; sênior 2, e 3 só se a experiência justificar,
  sem crescer o CV à toa. Na Europa pode chegar a 4. A primeira página precisa convencer sozinha.
  Se passou do tamanho, corte os bullets mais fracos antes de reduzir a fonte. **Sênior:** mire em 2
  páginas quase cheias. Se a segunda ficar com menos de metade, use o espaço com o que responde à
  vaga, na versão por vaga, ou ao Alvo e às vagas modelo, no CV base (resultados com número, bullets
  de cargos relevantes que foram cortados, projetos ligados à stack), nunca com conteúdo só pra
  encher.
- Escreva no Google Docs ou no Word e exporte em PDF com texto selecionável. Página Letter, margens
  entre 0,5" e 0,75".
- Uma fonte só (Calibri, Arial, Inter ou Lato), corpo entre 10,5 e 11 pt, texto preto ou cinza bem
  escuro, uma cor de destaque só no nome e nos títulos de seção.
- Datas alinhadas à direita com tab stop, nunca com tabela nem com espaços, e no mesmo formato do
  começo ao fim: "Mon YYYY to Mon YYYY", "Mon YYYY to Present".
- Nome do arquivo com nome e cargo, no padrão `FirstName-LastName-Cargo.pdf`. Cada skill diz o nome
  que sugere para a sua saída.

## Teste de ATS em 4 passos

Serve para o CV base e para cada versão, e confere só se o arquivo é lido direito. A IA não consegue
fazer esse teste pela pessoa.

1. Exporte em PDF e tente selecionar o texto com o mouse. Se não seleciona, o PDF virou imagem.
2. Cole o texto num editor de texto puro e confira ordem, nome, cargos e datas. Fora de ordem
   costuma ser layout.
3. Confira o tamanho do arquivo, de preferência abaixo de 2,5 MB.
4. Suba num formulário real com preenchimento automático e veja o que veio. O que veio errado é o que
   o leitor automático não entendeu. Não precisa enviar a candidatura para fazer esse teste.

Se o CV combina com a vaga é outra checagem, a da versão por vaga, com a descrição da vaga como
roteiro.

## A IA organiza, a pessoa confere

- Cada número do CV precisa ter um item C correspondente no Núcleo. A IA mostra de onde saiu cada
  número, e a pessoa refaz a conferência, porque na entrevista quem está lá é ela.
- Nunca completar uma lacuna com um fato plausível. A pergunta certa é "isso está no seu Confirmado?".
- Perguntar custa menos do que corrigir um CV inventado: na dúvida, pergunte antes de escrever.
