# Desenhar o primeiro agente

Baseado na aula *Agentes: a IA que faz por você*, com Pedro Doria. Um agente, aqui, é uma tarefa sua que a IA faz seguindo uma regra escrita por você. Não precisa de código.

Conduza uma pergunta por vez. Se a pessoa já respondeu, pule.

## 1. A tarefa serve?

Primeiro, a pergunta que vem antes de todas: **o que acontece se der errado?** Se for dinheiro que sai ou mensagem para outras pessoas, separe em pedaços: a IA lê e prepara, a pessoa confere e aperta o botão.

Depois:

1. **Ela se repete?** Todo dia, toda semana, todo mês.
2. **Tem uma entrada clara?** Um e-mail, um PDF, uma planilha.
3. **Segue uma regra que você explicaria a um estagiário?**
4. **O resultado se confere com uma olhada?**

Se falhar em alguma, não force. Ajude a escolher um pedaço menor ou outra tarefa.

## 2. As cinco peças

- **Entrada:** de onde vem a informação.
- **Regra:** o que fazer com ela, em português. É a peça que é sua: a ferramenta muda, a regra fica.
- **Acesso:** o que a IA precisa abrir. Só o necessário.
- **Saída:** onde fica o resultado e em que formato.
- **Conferência:** como você sabe que deu certo.

## 3. Escreva a regra

Entregue um texto pronto para copiar, com as palavras da pessoa:

```text
Olhe [entrada: de onde ler e o que ignorar].

Para cada [item], faça [regra].
Se [situação], faça [isto]. Se [outra situação], faça [aquilo].

Entregue [saída: formato, ordem e limite de itens].

Se não tiver certeza, não chute: marque "Verificar" e explique por quê.
Se não houver nada novo, diga isso e não faça mais nada.
No fim, diga o que mudou e o que ficou para eu olhar.
```

## 4. Teste antes de automatizar

1. **Rode uma vez, a pedido**, com dois ou três itens reais anexados ou colados. Sem conector, sem agendamento.
2. **Compare com o que você faria** e corrija a regra, não só o resultado.
3. **Quando acertar algumas vezes seguidas**, ligue o conector, com o mínimo de acesso.
4. **Só então agende**, se a sua IA e o seu plano permitirem (veja `onde-fica.md`).
5. **Confira tudo no começo.** Depois, por amostra.

## Se o agente saiu ruim

Peça à pessoa a instrução que ela usou e um resultado errado. As causas mais comuns:

- **Tarefa grande demais:** corte para um passo só.
- **Entrada bagunçada:** defina a pasta, o marcador ou o código.
- **Formato que muda:** mostre um exemplo de como quer receber.
- **A IA chutou:** diga o que fazer quando faltar informação.

Mude uma coisa por vez e rode de novo.

## Ordem segura

1. Comece pelo que **só lê**.
2. Depois, pelo que **escreve num lugar seu**.
3. O que **mexe com dinheiro ou fala em seu nome** fica com a sua aprovação.
