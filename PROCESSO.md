# Loja Demantos — resumo do projeto

## O que é
Catálogo público de camisas de futebol (Brasileirão e Europeus), preto e branco, para celular e computador.
Site: https://kaueteste8-crypto.github.io/projeto1/ · Domínio planejado: demantos.com.br

## Como o site funciona
- `index.html`: a página (filtros por categoria e time, filtro Retro, busca, botão de preço que abre o WhatsApp).
- `produtos.json`: a lista de camisas. Para adicionar, mudar preço ou esconder (`ativo: false`), edite esse arquivo.
- `fotos/`: fotos de frente e costas.
- `CNAME`: domínio personalizado. `SECURITY.md`: regras de segurança e privacidade.
- `logo-animada/`: logo animada (HTML, SVG, MP4 para PC e MP4 para Stories).

## Regras do catálogo
- Camisas 2026/27: R$ 179,00 · mangas longas: R$ 209,00 · preço vazio mostra "Consulte o valor".
- Camisas retrô só aparecem no botão "Retro", com "(Retrô)" no nome.
- Frete grátis para todo o Brasil.

## Como atualizar
1. Colocar as fotos em `fotos/` e ajustar `produtos.json` (ou pedir ao Claude).
2. Enviar ao GitHub. O GitHub Pages republica em 1 a 2 minutos.

## Pendências
- CNPJ ou nome da loja no rodapé; preços das camisas retrô; conferir nomes/tipos das camisas vindas de fotos;
  fotos de costas do Atlético-MG Away e do Corinthians Away; trocar a imagem do logo que ainda diz "Loja de Mantos";
  ligar o domínio no Registro.br; marca d'água nas fotos (opcional).

## Checkout (teste)
`checkout-teste.html` é um protótipo de checkout (camisa, tamanho, quantidade, Pix ou cartão, resumo). Não cobra nada e não aparece no catálogo. Para vender de verdade, é preciso ligar um provedor de pagamento (por exemplo Pix com a chave da loja, ou link de pagamento do Mercado Pago ou InfinitePay).
