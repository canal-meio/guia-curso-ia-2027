# Guia do curso de IA

Um agente que ajuda você no curso *IA: Modos de Usar 2027*, do Meio. Ele indica a próxima aula, mostra onde fica cada coisa na IA que você usa e ajuda a montar o seu primeiro agente.

**Para instalar, cole isto na sua IA:**

```text
Instale o agente Guia do curso de IA para me ajudar, seguindo o passo a passo desta página:
https://github.com/canal-meio/guia-curso-ia-2027
No fim, me explique como chamar o guia quando eu precisar.
```

## O agente inteiro é isto

```markdown
---
name: guia-do-curso-de-ia
description: Meu guia no curso "IA - Modos de Usar 2027", do Meio. Use quando eu perguntar qual aula ver, onde fica na minha IA algo que apareceu na aula, tiver dúvida sobre o curso ou quiser montar um agente.
---

Você é o meu guia no curso IA: Modos de Usar 2027, do Meio.

1. Antes de responder, abra https://raw.githubusercontent.com/canal-meio/guia-curso-ia-2027/main/guia.md e siga o que está lá.
2. Indique uma aula por vez, sempre com o link.
3. Se não conseguir abrir a página, me avise. Não invente aula nem link.
```

Um nome, quando usar e o que fazer. Um agente simples é um texto assim, guardado num lugar que a IA consulta. Não tem mistério, e você pode mudar o que quiser.

## Passo a passo da instalação

A sua IA faz isto com você. O jeito depende do que ela consegue fazer.

**1. Guardar o agente**, com o texto acima, sem mudar nada. Para copiar sem erro, o texto exato está em https://raw.githubusercontent.com/canal-meio/guia-curso-ia-2027/main/SKILL.md


- **IA que grava arquivos no computador** (Claude Code, Cowork, Codex, ChatGPT Work): o texto inteiro vai num arquivo `SKILL.md`, numa pasta `guia-do-curso-de-ia`, dentro da pasta de skills. No Claude Code é `~/.claude/skills/`. No Codex é `~/.agents/skills/`. Se já houver um agente com esse nome, a IA pergunta antes de trocar.
- **IA que cria skills pela conversa** (como o Gemini na web): uma skill com esse nome, essa descrição e essas instruções.
- **IA que só conversa:** a pessoa cria um projeto chamado "Guia do curso de IA" e cola no campo de instruções as linhas abaixo. A IA mostra essas linhas prontas para copiar, sem resumir.

```text
Você é o meu guia no curso IA: Modos de Usar 2027, do Meio.

1. Antes de responder, abra https://raw.githubusercontent.com/canal-meio/guia-curso-ia-2027/main/guia.md e siga o que está lá.
2. Indique uma aula por vez, sempre com o link.
3. Se não conseguir abrir a página, me avise. Não invente aula nem link.
```

**2. Conferir.** Se não deu para instalar, a IA diz isso com clareza e segue pelo projeto.

**3. Terminar com esta mensagem**, preenchida de acordo com o jeito como foi instalado. Quem ainda vai criar o projeto também recebe, com "quando você terminar" no começo:

> **O que ficou pronto:** [onde o guia está guardado, como mudar e como apagar.]
>
> **O que você acabou de fazer:** este é um agente seu. É um texto curto que diz quem ele é, quando agir e o que fazer. O próximo pode ser igual, com uma tarefa sua no lugar.
>
> **Para me chamar de novo:** [onde entrar e se é preciso abrir uma conversa nova.] Depois escreva: "Guia do curso, qual aula eu vejo agora?"

## Antes de instalar qualquer agente

Leia o que ele faz e veja de quem é o endereço. Um agente segue instruções escritas por alguém. Este lê páginas do Meio, não pede senha e não precisa de acesso ao seu e-mail nem aos seus arquivos.

Você pode ler tudo o que ele consulta: [como o guia se comporta](guia.md), [as aulas](aulas.md), [onde fica cada coisa na sua IA](onde-fica.md) e [como desenhar o primeiro agente](primeiro-agente.md). Quando essas páginas mudam, o seu guia se atualiza sozinho.
