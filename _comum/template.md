# Esqueleto do CV da Rebase (CV base e versões)

Segue a estrutura do template oficial em PDF, `template-cv-rebase.pdf`, ao lado deste arquivo. Um exemplo fictício já montado no template está em `exemplos/cv-rebeca-exemplo.pdf`, também ao lado deste arquivo. Os dois ficam neste repositório; não há material fora dele.

Os textos entre colchetes são instruções. Troque tudo. O CV final fica em inglês, em uma coluna, sem tabela e sem caixa de texto.

```
[FULL NAME, grande]
[Target title: um cargo só, em até três blocos separados por "·", como no PDF do template: cargo com nível · stack · domínio. Ex.: "Senior Software Engineer · Backend (Go, PostgreSQL) · Fintech". O domínio entra só quando ajuda. No CV base, o cargo do Alvo; na versão por vaga, o da vaga ou o equivalente mais próximo, dentro do Alvo ou do leque]

[City], Brazil · Remote (UTC-3) · [+55 phone] · [email] · [linkedin.com/in/...] · [github.com/...]

[Summary, 2 ou 3 linhas, sem "I": nível + anos + stack; um resultado com número tirado do corpo do CV; experiência com times de fora ou remotos.
 Se a candidatura muda de rota, uma frase de transição no fim: "Returning to...", "Moving into...", "Looking to..."]

WORK EXPERIENCE

[Job title (Contractor, se for o caso)] · [Company]   [Mon YYYY to Present, à direita]
[Time ou área] · [Remote, HQ em Cidade, País]
[Uma frase de contexto: setor, estágio ou porte, clientes ou usuários, país. Só nos 2 ou 3 cargos recentes.]
- [Verbo de ação + o que fez + tecnologia + resultado com número. De 3 a 5 bullets no cargo atual; o bullet mais próximo do Alvo, ou da vaga, vai primeiro.]
- [...]
- [...]

[Company, uma vez, quando houve promoção]   [Mon YYYY to Mon YYYY]
[Job title mais recente]   [Mon YYYY to Mon YYYY]
- [2 a 3 bullets]
[Job title anterior]   [Mon YYYY to Mon YYYY]
- [1 a 2 bullets]

Earlier career · [países] · [YYYY to YYYY]
- [1 ou 2 bullets, sem detalhar]

SKILLS   (depois de Work Experience; 3 a 5 categorias, a stack do Alvo ou da vaga na frente)
- [Programming languages: ...]
- [Backend & Data: ...]
- [Cloud & DevOps: ...]
- [Practices ou AI tools: ...]

PROJECTS & OPEN SOURCE   (opcional, só prova pública relevante)
- [Nome do projeto · o que é e o resultado, com número de uso quando houver]

EDUCATION & LANGUAGES
- [Degree · Institution · YYYY to YYYY]
- [Languages: English (C1), working language with ... since YYYY; Portuguese (native)]
```

De 3 a 5 categorias, como no PDF do template: a stack do Alvo, ou da vaga, vai na frente. A categoria de linguagem de programação chama-se "Programming languages"; "Languages" sozinho é idioma e fica em Education & Languages, no fim. A regra está em `cv-regras.md`.

## Opcionais

**Sub-seções temáticas dentro de um cargo.** Quando um cargo tem 3 anos ou mais, ou mais de 6 bullets em áreas diferentes, agrupe em 2 a 4 temas de pelo menos 2 bullets cada, com nome curto e de preferência com uma palavra da vaga (por exemplo "Architecture & platform", "Reliability & on-call", "Mentoring & hiring"). Só no cargo atual ou no mais relevante para a vaga. Não use em cargo curto, nem em cargo antigo.

**Frase de transição no summary.** Use quando o CV levanta uma pergunta que quem recruta vai fazer de qualquer jeito: passo para trás no cargo, troca de área ou stack, período sem trabalhar, mudança de país. Uma frase só, no fim, sobre o que você quer daqui para frente e sem pedir desculpa.

## Formato, tamanho e checklist

Formato do arquivo, tamanho em páginas, regras de escrita e teste de ATS estão em `cv-regras.md`, ao lado deste arquivo. O checklist de cada etapa está no `SKILL.md` da etapa: `cv-base` para o CV base, `cv-por-vaga` para a versão de uma vaga.
