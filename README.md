# Guia do curso de IA

Um agente que ajuda você no curso *IA: Modos de Usar 2027*, do Meio. Ele indica a próxima aula, mostra onde fica cada coisa na IA que você usa e ajuda a montar o seu primeiro agente.

**Para instalar, cole isto na sua IA:**

```text
Instale o agente Guia do curso de IA para me ajudar:
https://github.com/canal-meio/guia-curso-ia-2027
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

O resto fica nas páginas que ele consulta, e você pode ler todas: [como o guia se comporta](guia.md), [as aulas](aulas.md), [onde fica cada coisa na sua IA](onde-fica.md) e [como desenhar o primeiro agente](primeiro-agente.md). Quando elas mudam, o seu guia se atualiza sozinho.

## Instruções para a IA que está instalando

A pessoa pediu para instalar o agente acima. Ela pode nunca ter feito isso. Use palavras simples.

1. **Diga em duas frases** o que vai fazer: guardar o texto acima na ferramenta dela, sem pedir senha e sem mexer em outros arquivos.
2. **Instale do primeiro jeito que funcionar aqui:**
   - **Você consegue gravar arquivos no computador dela** (Claude Code, Cowork, Codex, ChatGPT Work): grave o texto como `SKILL.md` numa pasta `guia-do-curso-de-ia`, dentro da pasta de skills da sua ferramenta. No Claude Code é `~/.claude/skills/`. No Codex é `~/.agents/skills/`. Se ela indicou outra pasta, use a dela. Se já existir um agente com esse nome, pergunte antes de trocar. Se a ferramenta pedir autorização para gravar, explique à pessoa o que ela está autorizando.
   - **Você consegue criar skills nesta conta pela conversa** (como o Gemini na web): crie a skill com esse nome, essa descrição e essas instruções.
   - **Você não consegue nenhum dos dois:** diga isso com clareza e ajude a pessoa a criar um projeto chamado "Guia do curso de IA", um passo por vez. No campo de instruções do projeto, ela cola as linhas do agente, de "Você é o meu guia" até o fim. Entregue essas linhas prontas para copiar, **exatamente como estão, com o endereço**. Não resuma nem reescreva: é o endereço que dá ao guia as aulas e as atualizações.
   - **Nem projeto existe:** siga https://raw.githubusercontent.com/canal-meio/guia-curso-ia-2027/main/guia.md nesta conversa e avise que o guia vale só para ela.
3. **Nunca diga que instalou se não instalou.** Confira antes.

**Os passos 4, 5 e 6 são obrigatórios em todos os casos, inclusive quando a pessoa vai criar o projeto.** Coloque os três na mesma mensagem, nesta ordem:

4. **Mostre o que ficou pronto**, em poucas linhas: onde está guardado, como mudar e como apagar.
5. **Diga o que ela acabou de fazer.** Não pule: é o motivo desta página. Escreva algo como "Este é um agente seu: um texto curto que diz quem ele é, quando agir e o que fazer. O próximo pode ser igual, com uma tarefa sua no lugar". Se ainda falta ela criar o projeto, diga "quando terminar, você terá um agente seu".
6. **Termine explicando como chamar o guia quando ela precisar.** É a última coisa da mensagem, e nada vem depois, nem pergunta. Use o título "Para me chamar de novo". Você sabe como instalou, então explique o jeito que vale para este caso: onde ela entra, o que escreve e se precisa abrir uma conversa nova antes. Dê uma frase pronta para copiar, como "Guia do curso, qual aula eu vejo agora?". Se ela ainda precisa terminar algum passo, diga que isso vale depois dele. Diga que ela já pode mandar essa frase para começar. Não ensine o jeito de outras ferramentas.

## Antes de instalar qualquer agente

Leia o que ele faz e veja de quem é o endereço. Um agente segue instruções escritas por alguém. Este lê páginas do Meio, não pede senha e não precisa de acesso ao seu e-mail nem aos seus arquivos.
