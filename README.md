# Boost Açaí

> *Açaí natural, brasileiro e refrescante.*  
> “O frescor do Norte que levanta o espírito e sustenta a lida.”

Cardápio web estático para pedidos rápidos via WhatsApp em um sistema fechado de **potes retornáveis BPA-Free**.

## Arquivos

- `index.html` — Cardápio mobile-first com cálculo automático de tamanhos, acompanhamentos base, extras, política de caução/troca e redirecionamento direto para o WhatsApp.
- `etiquetas.html` — Grade de 8 etiquetas por folha A4 pronta para impressão (`Ctrl + P`) com instruções de lavagem dos potes.

## Configuração rápida

1. Em `index.html`, localize `CONFIG.whatsapp` e substitua `"5515999999999"` pelo seu número (DDI `55` + DDD + número, somente dígitos).
2. Ajuste preços, tamanhos, acompanhamentos base ou extras diretamente no objeto `CONFIG`.
3. Publique via **GitHub Pages** (`Settings` → `Pages` → branch `main`, pasta `/ (root)`).

## Política de potes retornáveis

- **Troca (R$ 0,00):** devolução do pote limpo e com tampa.
- **Caução (+R$ 5,00):** garantia reembolsável ou abatida no próximo pedido quando o pote retornar em bom estado.
- **Higienização:** água limpa, detergente e lado macio da esponja (evitar lado áspero e palha de aço).
