# SimTrading RDG

Simulador de gráfico de candles de 30 segundos em um único arquivo HTML.

Sem backend, sem dados reais, sem build. É só abrir o arquivo no navegador e o gráfico começa a simular em tempo real.

Feito com [Lightweight Charts](https://www.tradingview.com/lightweight-charts/).

## Demo

1. Baixe / clone este repositório
2. Abra o `Index-016-Gh.html` no navegador
3. Pronto. O gráfico já abre com 100 candles de histórico e continua simulando.

> Não precisa de servidor, `npm install` ou qualquer dependência. A única dependência externa é o CDN do Lightweight Charts.

## O que o app faz

### Candles de 30s

- Cada candle dura 30 segundos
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

Se a aba ficar inativa e depois voltar:

- O app calcula todo o período inativo, candle por candle
- Cada candle perdido é simulado com os mesmos 30 cálculos do real-time
- Só o candle atual fica chapado, para recomeçar a formação tick a tick
- Não cria velas de 1 tick, que ficariam com `h = c` e `o = l`

Isso evita aquele efeito de vários traços seguidos quando você volta para a aba.

### Layout por orientação

| Orientação | Layout | Velas visíveis |
|---|---|---|
| Horizontal | Gráfico 80% à esquerda + painel 20% à direita | Últimas 80 |
| Vertical | Faixa 10% em cima + gráfico 80% + faixa 10% embaixo | Últimas 36 |

O layout usa orientação da tela, não tipo de dispositivo. As faixas / painel lateral estão reservados para funcionalidades futuras.

## Ordens

Ordens são apenas visuais por enquanto. Não abrem posição.

### Como criar

1. Clique e segure **500ms** sem mover mais que **8px**, com mouse ou toque
2. Aparece uma linha tracejada no preço clicado, com os botões **Buy** e **Sell**
3. Clique em **Buy** ou **Sell** para confirmar
4. Clique em qualquer outro lugar antes de escolher para cancelar a prévia

### Ordem confirmada

- Linha cheia atravessando o gráfico inteiro
- **Buy = verde, Sell = vermelho**
- Rótulo esquerdo: `C 1` para compra, `V 1` para venda. O `1` é o volume, fixo por enquanto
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
├── Index.html   # app completo, arquivo único
└── README.md
```

Todo o código está no HTML: CSS, criação do gráfico, simulação, ordens e backfill. Não há arquivos separados de JS / CSS.

## Tecnologias

- HTML + CSS + JavaScript puro
- Lightweight Charts 4.2.1 via CDN

## Roadmap

- [x] Candles de 30s em tempo real
- [x] Histórico inicial com mesma estatística do real-time
- [x] Backfill do período inativo
- [x] Ordens visuais Buy / Sell com arraste
- [x] Execução com triângulo no preço executado
- [ ] Escolher volume da ordem
- [ ] Abrir posição na execução
- [ ] Usar as faixas / painel lateral

## Licença

Uso pessoal / estudo. Sinta-se à vontade para forkar e adaptar.
