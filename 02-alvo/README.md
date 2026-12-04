# Skill do Alvo · Rebase

Uma skill pra montar o Alvo numa página, a partir do "Quem sou" do Núcleo e do filtro escrito. A IA
entrevista tópico por tópico e só escreve o que a pessoa confirmar. Quem pesquisa as empresas
modelo (pelo menos 3) é a pessoa, não a IA.

Skill criada por Beatriz, aluna da Turma Fundadora, a partir das skills do Gabs, e adaptada ao método da Rebase.

A pasta é a `02-alvo` porque, no método, o Alvo vem logo depois do Núcleo (`01-nucleo`) e antes do CV
base (`03-cv-base`), do CV por vaga (`04-cv-por-vaga`) e da cover letter (`05-cover-letter`).

| skill | quando usar | o que faz |
|---|---|---|
| `/alvo-montar` | o Núcleo já tem o "Quem sou", ou pra revisar o Alvo | monta o `alvo.md`: cargo e stack, faixa, contrato, fuso, empresa, filtro, leque e pelo menos 3 empresas modelo |

## Instalar

Junto com as outras etapas, num projeto só, por exemplo `~/candidatura/`. O README da raiz traz os
comandos das cinco etapas; só esta é assim:

```bash
git clone https://github.com/rebasedevbr/skills.git
mkdir -p ~/candidatura/.claude/skills
cp -R skills/02-alvo/skills/* ~/candidatura/.claude/skills/
```

O `alvo.md` fica na raiz do projeto, ao lado do `nucleo.md`. Os dois são pessoais e não sobem neste
repositório.

Com o `alvo.md` pronto, a etapa seguinte é `/cv-base`, em `03-cv-base/`.

## Dentro desta pasta

- `skills/alvo-montar/` · a entrevista completa e o template (`assets/template-alvo.md`)
