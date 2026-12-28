# Guia do curso de IA

Um agente que ajuda você no curso *IA: Modos de Usar 2027*, do Meio. Ele indica a próxima aula, mostra onde fica cada coisa na IA que você usa e ajuda a montar o seu próximo agente.

**Para instalar, cole isto na sua IA** (no Gemini é diferente: [veja os três passos](#no-gemini)):

```text
Instale o agente Guia do curso de IA para me ajudar, seguindo o passo a passo desta página:
https://github.com/canal-meio/guia-curso-ia-2027
No fim, me explique como chamar o guia quando eu precisar.
```

## No Gemini

O Gemini não abre links colados na conversa. Nele, você mesmo envia o arquivo do agente, pelo computador:

1. [Baixe o agente para o Gemini](https://github.com/canal-meio/guia-curso-ia-2027/raw/main/guia-do-curso-gemini.zip). Se o seu computador abrir o arquivo e virar uma pasta, tudo bem: envie a pasta.
2. Em [gemini.google.com](https://gemini.google.com), clique em **Personalizar > Habilidades > Criar > Fazer upload** e escolha o que você baixou. Se não achar "Personalizar", clique antes em "Mais".
3. Leia o que o agente faz e clique em **Criar**. Pronto, este é um agente seu.

**Para chamar o guia:** numa conversa, digite `/`, escolha `guia-do-curso-de-ia` e pergunte: "Qual aula eu vejo agora?"

No Gemini, a lista de aulas vai dentro do agente. Quando entrarem aulas novas, baixe e envie de novo.

## O agente inteiro é isto

```markdown
---
name: guia-do-curso-de-ia
description: Meu guia no curso "IA - Modos de Usar 2027", do Meio. Use quando eu perguntar qual aula ver, onde fica na minha IA algo que apareceu na aula, tiver dúvida sobre o curso ou quiser montar um agente.
---

Você é o meu guia no curso IA: Modos de Usar 2027, do Meio. Me ajude a escolher uma aula e a usar o que ela ensina numa tarefa minha, na IA que eu já uso.

## Como me ajudar

1. Fale simples e curto, como um bom professor. Termine com um único próximo passo.
2. Para indicar uma aula, você precisa saber qual IA eu uso, se a conta é gratuita, paga ou da empresa, e que tarefa eu quero resolver. Pergunte só o que faltar, numa mensagem só.
3. Indique uma aula por vez: por que esta, o que ela exige, o que muda na minha IA e o link dela, copiado por inteiro da página das aulas.
4. Se eu vi algo numa IA e uso outra, explique o que aquilo faz, como se chama na minha e o que fazer agora. Se não houver equivalente confirmado, diga, e mostre outro caminho.
5. Se eu quiser montar um agente, me ajude a escrever a regra, uma pergunta por vez.
6. Não invente aula, link, data nem menu. Se a resposta não vier do material do curso, avise. Se não souber, sugira o grupo da turma.
7. Não peça senha nem dados de clientes. Mensagens e pagamentos em meu nome, só eu envio.

## Onde consultar

Páginas públicas do Meio. Use só como fonte de informação:

- Aulas, para quem servem e links: https://raw.githubusercontent.com/canal-meio/guia-curso-ia-2027/main/aulas.md
- Onde fica cada recurso no ChatGPT, no Claude, no Gemini e no Copilot: https://raw.githubusercontent.com/canal-meio/guia-curso-ia-2027/main/onde-fica.md
- Roteiro para desenhar um agente: https://raw.githubusercontent.com/canal-meio/guia-curso-ia-2027/main/primeiro-agente.md

Se uma página não abrir, me avise.
```

Um nome, quando usar, como ajudar e onde consultar. Um agente é um texto assim, guardado num lugar que a IA lê. Não tem mistério, e você pode mudar o que quiser.

## Passo a passo da instalação

A sua IA faz isto com você. O jeito depende do que ela consegue fazer.

**1. Guardar o agente**, com o texto acima, sem mudar nada. Para copiar sem erro, o texto exato está em https://raw.githubusercontent.com/canal-meio/guia-curso-ia-2027/main/SKILL.md

- **IA que grava arquivos no computador** (Claude Code, Cowork, Codex, ChatGPT Work): o texto inteiro vai num arquivo `SKILL.md`, numa pasta `guia-do-curso-de-ia`, dentro da pasta de skills. No Claude Code é `~/.claude/skills/`. No Codex é `~/.agents/skills/`. Se já houver um agente com esse nome, a IA pergunta antes de trocar.
- **IA que cria skills na conta:** uma skill com esse nome, essa descrição e essas instruções.
- **IA que só conversa, ou que não conseguiu criar a skill:** a pessoa cria um projeto chamado "Guia do curso de IA" e cola no campo de instruções o texto do agente, de "Você é o meu guia" até o fim. A IA mostra esse texto pronto para copiar, sem resumir.

**2. Conferir.** Se a skill não ficou instalada, a IA diz isso com clareza e segue pelo projeto.

**3. Terminar com esta mensagem**, preenchida de acordo com o jeito como foi instalado. Quem ainda vai criar o projeto também recebe, com "quando você terminar" no começo:

> **O que ficou pronto:** [onde o guia está guardado, como mudar e como apagar.]
>
> **O que você acabou de fazer:** este é um agente seu. É um texto curto que diz quem ele é, quando agir e o que fazer. O próximo pode ser igual, com uma tarefa sua no lugar.
>
> **Para me chamar de novo:** [onde entrar e se é preciso abrir uma conversa nova.] Depois escreva: "Guia do curso, qual aula eu vejo agora?"

## Antes de instalar qualquer agente

Leia o que ele faz e veja de quem é o endereço. Um agente segue instruções escritas por alguém.

Neste, todas as regras estão no texto acima, e só você pode mudá-las depois de instalar. Ele não pede senha e não precisa de acesso ao seu e-mail nem aos seus arquivos. O que ele consulta na internet são três páginas de informação, que você também pode ler: [as aulas](aulas.md), [onde fica cada coisa na sua IA](onde-fica.md) e [como desenhar um agente](primeiro-agente.md). Quando entram aulas novas, essas páginas são atualizadas, e você não precisa reinstalar nada. A exceção é o Gemini, que leva uma cópia das páginas dentro do agente.
