# 🍔 Cardápio Digital — Restaurante / Lanchonete

Cardápio digital interativo com tema dark, filtros por categoria, carrinho de compras e envio de pedido direto pelo WhatsApp.

## ✨ Funcionalidades
- Filtros por categoria (Burgers, Porções, Bebidas, Sobremesas)
- Badge "NOVO" para itens em destaque
- Carrinho de compras com adição/remoção de itens
- Cálculo automático do total
- Botão que abre o WhatsApp com o pedido já montado
- Barra de carrinho flutuante
- Design dark mode responsivo

## 🛠️ Tecnologias
- HTML5
- CSS3 (variáveis, Grid, Flexbox, backdrop-filter)
- JavaScript puro (Vanilla JS)
- Google Fonts (Bebas Neue + Inter)

## 🚀 Como usar
Abra o arquivo `index.html` no navegador. Não precisa de servidor.

## ⚙️ Configurar para um cliente real
1. Edite o array `MENU` no JavaScript com os produtos reais
2. Troque o número do WhatsApp na função `fazerPedido()`:
```js
const url = `https://wa.me/5541999999999?text=...`
//                    ↑ coloque o número real aqui
```
3. Ajuste as cores em `:root` para a identidade do cliente

## 💰 Valor sugerido para clientes
- Cardápio básico (até 20 itens): **R$ 200 – R$ 400**
- Com personalização completa: **R$ 400 – R$ 700**
