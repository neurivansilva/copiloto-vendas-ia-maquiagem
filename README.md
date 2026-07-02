# 💄 Copiloto de Vendas com IA — Loja de Maquiagem no Instagram

Projeto do desafio **"Copiloto de Vendas com IA para Atendimento ao Cliente"** da DIO (trilha HEINEKEN — Inteligência Artificial Aplicada a Vendas).

---

## 🎯 Tema escolhido

Uma **loja de maquiagem que vende pelo Instagram e WhatsApp**, administrada por uma única pessoa. Todo o atendimento acontece pelo direct e pelo WhatsApp: dúvidas sobre produtos, indicação de cores e tons, negociação, objeções e fechamento da venda.

Escolhi esse tema porque é um caso real da minha família — o que me permitiu construir uma base de conhecimento autêntica, com as perguntas e objeções que realmente aparecem no dia a dia.

## 👤 Usuário principal

A **vendedora/dona da loja**, que atende sozinha, pelo celular, muitas vezes respondendo várias conversas ao mesmo tempo. Ela não é especialista em vendas nem em tecnologia — precisa de respostas prontas, rápidas e no tom certo.

## ❗ Problema que a solução resolve

- Demora para responder clientes (quem demora, perde a venda no Instagram);
- Insegurança na hora de responder objeções como "tá caro" ou "vou pensar";
- Respostas inconsistentes — cada hora a cliente recebe um tom diferente;
- Dificuldade de indicar o produto certo (tom de base, tipo de pele) sem parecer empurrar produto;
- Falta de padrão para informar frete, prazo, pagamento e trocas.

## 🛠️ Abordagem utilizada

Um **copiloto de vendas baseado em prompt + base de conhecimento**.

O copiloto é um prompt de sistema (em [`prompt/copiloto.md`](prompt/copiloto.md)) que transforma qualquer IA de chat (ChatGPT, Claude, Gemini) em um assistente de atendimento da loja. A vendedora cola o prompt junto com os arquivos da pasta `knowledge/` e, a partir daí, encaminha a mensagem da cliente para a IA e recebe **uma sugestão de resposta pronta**, no tom da loja.

O copiloto **não substitui a vendedora**: ele sugere, ela decide, ajusta e envia.

```
Fluxo de uso:

Cliente manda mensagem no direct
        │
        ▼
Vendedora cola a mensagem no copiloto
        │
        ▼
Copiloto consulta a base de conhecimento
(produtos, FAQ, objeções, contexto)
        │
        ▼
Sugere resposta pronta + próxima ação
        │
        ▼
Vendedora revisa, personaliza e envia
```

## 📚 Base de conhecimento

A pasta [`knowledge/`](knowledge/) contém as informações que dão contexto ao copiloto:

| Arquivo | Conteúdo |
|---|---|
| [`contexto-do-negocio.md`](knowledge/contexto-do-negocio.md) | Como a loja funciona, tom de voz, políticas de frete, pagamento e trocas |
| [`produtos.md`](knowledge/produtos.md) | Catálogo com produtos, preços e para quem cada um é indicado |
| [`perguntas-frequentes.md`](knowledge/perguntas-frequentes.md) | As dúvidas mais comuns das clientes com as respostas oficiais |
| [`objecoes.md`](knowledge/objecoes.md) | As principais objeções e a estratégia de argumentação para cada uma |

## 💬 Exemplo de conversa gerada

Veja a simulação completa em [`exemplos/conversa-exemplo.md`](exemplos/conversa-exemplo.md). Um trecho:

> **Cliente:** amei a paleta, mas achei um pouquinho cara 🥺
>
> **Sugestão do copiloto:** "Te entendo, amiga! 💕 Mas olha, essa paleta tem 12 cores super pigmentadas — dá pra montar look de dia e de noite com uma paleta só, sai bem mais em conta que comprar sombras separadas. E se te ajudar, dá pra parcelar em até 3x sem juros no cartão! Quer que eu separe a sua? Tenho só 2 em estoque 😱"
>
> **Próxima ação sugerida:** se a cliente não responder em 24h, enviar um follow-up leve perguntando se ficou alguma dúvida.

## 🚀 Possíveis melhorias futuras

- Automatizar o copiloto com a API do Claude ou do ChatGPT, integrado ao WhatsApp Business;
- Registrar as conversas em uma planilha para identificar as objeções mais frequentes;
- Criar uma lógica de priorização de leads (quem demonstrou mais interesse responde primeiro);
- Gerar sugestões de posts e stories a partir das dúvidas mais comuns das clientes;
- Expandir a base de conhecimento com fotos e vídeos dos produtos (IA multimodal).

## 🧪 Como testar

1. Abra o ChatGPT, Claude ou Gemini;
2. Cole o conteúdo de [`prompt/copiloto.md`](prompt/copiloto.md);
3. Cole o conteúdo dos 4 arquivos da pasta `knowledge/`;
4. Envie uma mensagem como se fosse uma cliente (ex.: *"oi, qual base vocês têm pra pele oleosa?"*);
5. Veja a sugestão de resposta gerada.

---

Feito como projeto de portfólio para a DIO 🚀
