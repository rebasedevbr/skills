---
name: cv-por-vaga
description: Gera a versão do CV em inglês para uma vaga específica, partindo do CV base da Rebase (no template da Rebase) e da descrição da vaga, e entrega também uma lista curta do que mudou e por quê. Use quando o aluno quiser adaptar o CV a uma vaga, montar a versão de uma candidatura ou revisar uma versão já feita.
---

# CV por vaga (template da Rebase)

Esta skill transforma o seu CV base em uma versão para uma vaga específica. A ideia do método: o Núcleo é a fonte e a descrição da vaga é o roteiro. Os fatos são sempre os mesmos. O que muda é a escolha, a ordem e o nome que você dá a eles.

O CV sai em inglês. A conversa com você e a lista de mudanças saem em português.

## Materiais da Rebase

O template oficial em PDF é a referência principal. A skill segue a estrutura dele:

- **Template de CV Rebase (PDF):** `template-cv-rebase.pdf`, ao lado deste arquivo. Também está no
  Drive: https://drive.google.com/file/d/1xTWhKZ5Zzmzd_mi3UORVeWQZbm4WZlD9/view
- **Exemplo fictício já montado no template:** `exemplos/cv-rebeca-exemplo.pdf`. É um CV inventado,
  serve pra ver o formato pronto.

Como referência adicional, as páginas do Notion da Rebase:

- **Template de CV Rebase (SWE Pleno/Sênior, EUA remoto):** https://app.notion.com/p/42b9f540a32c81dcb49cd6fe4a30877b
- **Exemplo real de CV adaptado ao template (anonimizado):** https://app.notion.com/p/42b9f540a32c81fd8c96c15d7dd376b8

O esqueleto em texto está em `template.md`, ao lado deste arquivo.

## O que você precisa passar

1. **O CV base** e o **Núcleo inteiro** (colado ou o link, por exemplo um link do Notion). Só entra no CV o que está Confirmado no Núcleo: o que você sustenta em detalhe numa entrevista. O que ainda não foi conferido pode esperar. A IA usa a parte Confirmado como fonte da verdade; você não precisa recortar essa parte. Se você passar um link e a IA não conseguir abrir, ela pede o conteúdo colado.
2. **A descrição da vaga**, colada inteira, com o link se tiver.
3. **Opcional:** o seu Alvo (cargo, stack, faixa, contrato) e as outras versões que você já mandou.

Se faltar algo importante, a IA pergunta antes de escrever. Perguntar custa menos do que corrigir um CV inventado.

## O template em resumo

Uma coluna, de cima para baixo (detalhes em `template.md`):

1. **Nome e cargo-alvo logo abaixo**, com a stack da vaga quando couber. O nível aparece em 2 segundos, mesmo que o seu título na empresa fosse outro.
2. **Contato numa linha só:** cidade, Brazil, "Remote (UTC-3)", telefone com +55, e-mail, LinkedIn e GitHub. Sem tabela no cabeçalho, sem foto, idade, estado civil, CPF ou endereço completo.
3. **Summary de 3 linhas, sem "I":** nível, anos e stack, um resultado com número e a experiência com times de fora. Se a candidatura muda de rota, uma frase de transição no fim ("Returning to...", "Moving into...").
4. **Work Experience** antes de Skills. Cargo antes da empresa, uma frase de contexto da empresa antes dos bullets (só nos 2 ou 3 cargos recentes), vários cargos embaixo da mesma empresa quando houve promoção, de 3 a 5 bullets no cargo atual e 1 a 2 nos antigos. Os anos iniciais ficam numa linha ("Earlier career").
5. **Skills** em 3 a 5 categorias, com a stack da vaga na frente. Só o que você defende numa entrevista.
6. **Projects & Open Source**, só se for prova pública relevante.
7. **Education & Languages**, curta, no final. O inglês aparece pelo uso ("working language with US teams since 2019"), mais do que pelo nível.

**Tamanho recomendado pela Rebase:** pleno de 1 a 2 páginas; sênior de 2 a 3 páginas, com 2 como tamanho ideal. Em qualquer caso a primeira página precisa convencer sozinha. Se passar do tamanho, recomendo cortar os bullets mais fracos para essa vaga antes de reduzir a fonte (corpo entre 10,5 e 11 pt).

## Passos

1. **Ler a vaga.** Marcar os 3 a 5 requisitos que mais pesam, separar obrigatório de desejável e anotar a pergunta implícita que a vaga faz (por exemplo "essa pessoa já operou isso em escala?").
2. **Cruzar com o Confirmado.** Para cada requisito, apontar qual item responde. Requisito sem resposta vai para a lista de lacunas. Não vale preencher com algo que soa bem.
3. **Partir do CV base e trocar só o que a vaga pede.** Cinco movimentos, nesta ordem de importância:
   - **Escolher:** reordenar bullets e skills para pôr na frente o que a vaga pede. É o grosso do trabalho e não cria nada novo. Se faltar um bullet para um requisito, ele sai do Confirmado do Núcleo, de 3 a 5 por vaga.
   - **Nomear:** se você fez algo que a vaga chama de outro nome, usar o nome do mercado, desde que descreva o que você fez de verdade. Se a vaga lista uma ferramenta pelo nome (por exemplo Claude Code ou Cursor), vale citar a ferramenta pelo nome, e só se você a usa.
   - **Cortar:** o que não ajuda nesta vaga sai, para sobrar espaço ao que ajuda.
   - **Ajustar o topo:** cargo-alvo, summary (abertura mais a frase de transição certa) e primeiro bullet respondem à pergunta da vaga, com as suas palavras.
   - **Não acrescentar:** nenhuma skill, responsabilidade, número, data ou cargo que não esteja no Confirmado.
4. **Escrever os bullets** com verbo de ação, o que você fez, a tecnologia e o resultado com número (quanto, comparado com o quê, em quanto tempo). Sem número exato, uma estimativa honesta ("about half", "~300 a month") serve, desde que você saiba explicar de onde veio. Se não há número no Confirmado, o bullet fica sem número e sem advérbio ("significantly" não prova nada), e isso vai para as lacunas.
5. **Rodar as checagens** abaixo.
6. **Entregar a saída** no formato abaixo.

## Saída

1. **O CV da vaga, em inglês**, no formato do template, pronto para colar no Google Docs ou no Word e exportar em PDF.
2. **O que mudou e por quê**, em português, em 4 a 8 linhas curtas. Exemplo: "Cargo-alvo: de X para Y, porque a vaga é de Y." Cada linha liga a mudança a um requisito da vaga.
3. **Lacunas e perguntas**, em português: requisitos que o Confirmado não cobre, números que faltam e qualquer ponto em que a IA teve dúvida. Essa parte é para você decidir. A IA deixa em aberto em vez de resolver sozinha.

## Checagens

Antes de entregar, a IA confere cada ponto e diz o que encontrou. Recomendo que você refaça a conferência dos números, porque na entrevista quem vai estar lá é você.

- **Fatos, datas e cargos oficiais.** Nada foi inventado e nada mudou. O cargo-alvo do topo pode ser o da vaga, mas o título oficial de cada emprego e as datas ficam como são. Cada número tem um item correspondente no Confirmado.
- **Sem espelho perfeito.** Não copiar frases da vaga. Um CV que repete a descrição palavra por palavra tende a parecer gerado por IA e perde valor como sinal. Use a palavra da vaga quando você realmente fez aquilo, escrita como na vaga, e conte o resto com as suas palavras.
- **Compatível com as outras versões.** A mesma empresa pode ver mais de uma versão. Título, datas, números e a forma de contar cada história precisam bater. Muda a ênfase, nunca o fato. Se você tem "decisões já tomadas", elas valem mais do que a memória da IA. Vale também comparar com o LinkedIn e o site pessoal antes de enviar, porque quem recruta compara os três.
- **Datas sobrepostas.** Se há dois trabalhos ao mesmo tempo, tenha uma resposta pronta, principalmente em vagas que não aceitam outro emprego em paralelo.
- **Contratação.** Escrever "contractor" ou "via EOR" (por exemplo "Available as contractor (Brazilian company) or via EOR"), em vez de "PJ", porque quem lê fora do Brasil não conhece a sigla.
- **Números sensíveis.** Receita e custo absolutos ficam de fora. Recomendo razão, contagem ou percentual ("cut cloud cost by 30%").
- **Prova no bullet, não adjetivo no summary.** Se o summary diz "careful" ou "reliable", algum bullet precisa provar isso.
- **Escrita.** Sem verbos de drama (championed, spearheaded), sem clichê de IA (passionate, results-driven, leveraged), sem "I" nem "my" nos bullets, números em dígitos, inglês simples e americano.
- **Tamanho e formato.** Dentro do tamanho recomendado acima, datas no mesmo formato do começo ao fim (Mon YYYY to Mon YYYY), uma fonte só, texto selecionável no PDF.

## Depois da IA, com você

O teste de ATS em 4 passos serve para saber se o arquivo é lido direito. A IA não consegue fazer isso por você:

1. Exporte em PDF e tente selecionar o texto com o mouse. Se não seleciona, o PDF virou imagem.
2. Cole o texto num editor de texto puro e confira ordem, nome, cargos e datas. Fora de ordem costuma ser layout.
3. Confira o tamanho do arquivo, de preferência abaixo de 2,5 MB.
4. Suba num formulário real com preenchimento automático e veja o que veio. O que veio errado é o que o leitor automático não entendeu. Não precisa enviar a candidatura para fazer esse teste.

Se você tem acesso ao Rebase Jobs, registre a versão na vaga em Minhas Vagas e anexe o PDF. Daqui a algumas semanas, quando o recrutador ligar, você sabe qual versão mandou. Sem o Rebase Jobs, uma planilha simples com vaga, data e nome do arquivo resolve.

## O que a IA deve evitar

- Completar uma lacuna com um fato plausível. A pergunta certa é "isso está no seu Confirmado?".
- Reescrever o CV inteiro quando 3 a 5 mudanças resolvem.
- Gerar a mesma versão para 5 vagas diferentes. O melhor retorno vem de poucas candidaturas bem adaptadas, uma de cada vez.
