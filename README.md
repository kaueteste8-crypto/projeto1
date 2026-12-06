# Catálogo Loja Demantos

## Como adicionar uma camisa nova
1. Coloque as fotos na pasta `fotos/` (frente e, se tiver, costas). Use fotos quadradas de 800x800 em formato WebP (ou peça ao Claude para converter): ficam leves e o site abre rápido.
2. Abra `produtos.json` e copie uma das linhas, trocando os dados:
   - `ativo`: `true` mostra, `false` esconde a camisa
   - `categoria` e `time`: criam os botões do site sozinhos
   - `retro`: `true` para camisa retrô (aparece só no botão "Retro" dentro da categoria; ponha "(Retrô)" no fim do nome); `false` para as demais
   - `preco`: por exemplo `"R$ 179,00"`; deixe `""` para mostrar "Consulte o valor"
   - `liga` (opcional, só para Europeus): por exemplo `"Premier League"`, `"La Liga"`, `"Serie A"`, `"Bundesliga"` ou `"Ligue 1"`; cria o botão da liga sozinho, com os times dela
   - `personalizar` (opcional): `false` esconde a opção de nome e número naquela camisa; se não colocar, a opção aparece
   - `tamanhos` (opcional): lista de tamanhos da camisa, por exemplo `["M","G","GG"]`; se não colocar, aparece P, M, G, GG e 2G
   - `foto_frente` e `foto_costas`: caminho das fotos, como `fotos/santos_home_frente.webp`
3. Envie os arquivos ao GitHub (ou peça ao Claude). O site se atualiza sozinho em 1 a 2 minutos.

Contato: WhatsApp (51) 98027-2413 · Instagram @lojademantos

## Carrinho
O cliente escolhe tamanho (e, se quiser, nome e número), toca em "Adicionar ao carrinho" e finaliza pelo WhatsApp com a lista dos itens e o total. O carrinho fica salvo só no aparelho do cliente (nada é enviado para o servidor).
