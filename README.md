# Randu - Random Walk Trading Simulation

Simulador de gráfico de candles em um único arquivo HTML.

Sem backend, sem dados reais, sem build. É só abrir o arquivo no navegador e o gráfico começa a simular em tempo real.

Feito com [Lightweight Charts](https://www.tradingview.com/lightweight-charts/).

## Demo

1. Baixe / clone este repositório
2. Abra o `Index_021.html` no navegador
3. Pronto. O gráfico já abre com 100 candles de histórico e continua simulando.

> Não precisa de servidor, `npm install` ou qualquer dependência. A única dependência externa é o CDN do Lightweight Charts.

## O que o app faz

### Candles de 30s

- Cada candle dura 30 segundos no modo 30s
- O candle atual começa chapado no `close` da vela anterior: `open = close anterior`
- A cada 1 segundo, o preço faz 1 cálculo:
  ```
  preco += (Math.random() - 0.5) * 0.6
  ```
- Ou seja, **30 cálculos por candle**, igual ao real-time
- `high` = maior preço dos 30 ticks, `low` = menor, `close` = último

### Histórico inicial

Ao abrir, o app gera 100 candles com a mesma simulação de 30 ticks por candle. Não é um cálculo único por candle, é a mesma estatística do real-time.

### Aba inativa

Se a aba ficar inativa e depois voltar, no modo 30s:

- O app calcula todo o período inativo, candle por candle
- Cada candle perdido é simulado com os mesmos 30 cálculos do real-time
- Só o candle atual fica chapado, para recomeçar a formação tick a tick
- Não cria velas de 1 tick, que ficariam com `h = c` e `o = l`

Isso evita aquele efeito de vários traços seguidos quando você volta para a aba.

No modo M5, o tempo é simulado, não acompanha o relógio real. Aba inativa só pausa, retoma de onde parou.

### Layout por orientação

| Orientação | Layout | Velas visíveis |
|---|---|---|
| Horizontal | Gráfico 80% à esquerda + painel 20% à direita com controles | Últimas 80 |
| Vertical | Faixa 10% em cima com menu hambúrguer + gráfico 80% + faixa 10% embaixo | Últimas 36 |

O layout usa orientação da tela, não tipo de dispositivo.

No vertical, o botão hambúrguer abre um menu flutuante por cima do gráfico, do lado direito, com os mesmos controles do painel lateral. Clicar fora fecha o menu.

A faixa inferior continua reservada para funcionalidades futuras.

## Controles

Mesmos 4 controles no painel lateral (horizontal) e no menu flutuante (vertical).

### Reset

Reinicia tudo, como se fosse F5. Volta para Auto, 30s, ETH/RTH desabilitado.

### Auto / Manual

- **Auto:** 1 tick por segundo, 1 candle novo a cada 30s reais, gráfico andando sozinho.
- **Manual:** gráfico fica parado depois do histórico. Clique curto em qualquer parte do gráfico = gera 1 candle completo, com 30 ticks, e para de novo. Clique de novo = mais 1 candle.

Se estava no meio de uma vela em Auto e trocou para Manual, o clique completa os ticks que faltavam, não joga fora o que já tinha.

Long-press de 500ms continua abrindo a prévia de ordem, não avança candle. Clique que fecha menu ou prévia também não avança.

### 30s / M5

- **30s:** tempo real. 1 tick por segundo, 1 candle a cada 30s reais, eixo X em 30s. Nesse modo o botão ETH/RTH fica desabilitado.
- **M5:** só exibição, para treinar leitura de gráfico e se divertir. Continua com 30 ticks por candle, 1 candle a cada 30s reais, mas o eixo X pula de 5 em 5 minutos, como se fosse de 5 minutos.

Trocar de 30s para M5, de M5 para 30s, ou trocar de sessão, refaz o histórico e limpa ordens / triângulos / prévia, para não misturar preço de sessão antiga com nova. Trocar Auto / Manual não refaz nada.

### ETH / RTH

Só funciona com M5. Não funciona com 30s.

- **RTH:** sessão 09:00 às 18:00. O gráfico vivo começa em 09:00.
- **ETH:** sessão 19:00 às 18:00 do dia seguinte. O gráfico vivo começa em 19:00.

Horário simulado, exibido em UTC. Não tem fuso horário.

Histórico e candles vivos pulam o fora da sessão:

- Antes de 09:00 vem 17:55 do dia anterior, depois 17:50, 17:45... até 09:00 do dia anterior, depois 17:55, e assim retroagindo.
- Antes de 19:00 vem 17:55 do mesmo dia, depois 17:50... 00:00, 23:55 do dia anterior... até 19:00 do dia anterior, depois 17:55, e assim retroagindo.
- Depois de 17:55 vem 09:00 do dia seguinte em RTH, e 19:00 do mesmo dia em ETH. Não tem barra em 18:00, 18:55, 08:55.

Em M5 a janela usa range lógico, então as barras ficam coladas, sem buraco vazio de 15 horas entre 17:55 e 09:00.

## Ordens

Ordens são apenas visuais por enquanto. Não abrem posição.

### Como criar

1. Clique e segure **500ms** sem mover mais que **8px**, com mouse ou toque
2. Aparece uma linha tracejada no preço clicado, com os botões **Buy** acima da linha e **Sell** abaixo da linha, os dois à esquerda do ponto clicado
3. Clique em **Buy** ou **Sell** para confirmar
4. Clique em qualquer outro lugar antes de escolher para cancelar a prévia

### Ordem confirmada

- Linha cheia atravessando o gráfico inteiro
- **Buy = verde, Sell = vermelho**
- Rótulo esquerdo: `B 1` para compra, `S 1` para venda. O `1` é o volume, fixo por enquanto
- Rótulo de preço à direita, na cor da linha
- Botão **X** vermelho ao lado do rótulo para excluir a ordem e apagar a linha
- Pode ter várias ordens ao mesmo tempo

### Arrastar ordem

- Arraste só pelo **ponto azul no meio** da linha
- O preço atualiza na hora no rótulo da direita, com a mesma casa decimal do eixo
- Enquanto arrasta, o pan / zoom do gráfico fica travado

### Execução

- Se o preço cruzar a linha, a linha some
- Aparece um **triângulo branco** no tempo da execução, com a ponta exatamente no preço executado:
  - Para cima, se for compra
  - Para baixo, se for venda
- Por enquanto é só o sinal, sem abertura de posição

## Estrutura

```
.
├── Index_021.html   # app completo, arquivo único
└── README.md
```

Todo o código está no HTML: CSS, criação do gráfico, simulação, controles, ordens e backfill. Não há arquivos separados de JS / CSS.

## Tecnologias

- HTML + CSS + JavaScript puro
- Lightweight Charts 4.2.1 via CDN

## Roadmap

- [x] Candles de 30s em tempo real
- [x] Histórico inicial com mesma estatística do real-time
- [x] Backfill do período inativo (modo 30s)
- [x] Ordens visuais Buy / Sell com arraste
- [x] Execução com triângulo no preço executado
- [x] Layout com painel lateral / menu flutuante e controles
- [x] Reset, Auto / Manual
- [x] Timeframe M5 só exibição, com 30 ticks
- [x] Sessões RTH / ETH com histórico pulando o gap
- [x] Botões Buy acima e Sell abaixo da linha, à esquerda do ponto
- [ ] Escolher volume da ordem
- [ ] Abrir posição na execução
- [ ] Usar a faixa inferior

## Licença

Uso pessoal / estudo. Sinta-se à vontade para forkar e adaptar.
