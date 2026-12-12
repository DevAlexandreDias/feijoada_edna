# Panela da Edna — Feijoada & Afeto

Um cardápio navegável responsivo, com HTML, Tailwind CSS, JavaScript e efeitos 3D. A identidade visual e a ilustração da feijoada foram criadas para este projeto. As fotos externas são ilustrativas.

## Como abrir

1. Abra `index.html` em um navegador moderno (Chrome, Edge, Safari ou Firefox).
2. Clique em **Nosso cardápio** e adicione os itens à sacola.
3. Para ajustar preços e cadastrar o WhatsApp de pedidos **neste navegador**, clique em **Personalizar cardápio ⚙** no rodapé.
4. Para publicar com os valores reais para todos os visitantes, edite diretamente o `index.html` nos arrays `DEFAULT_CONFIG` e `DEFAULT_PRODUCTS` e hospede a página. As alterações feitas no painel da página são locais ao navegador (localStorage), e não são um painel administrativo remoto.

## O que precisa ser confirmado com a Edna antes de publicar

- Nomes e tipos dos pratos efetivamente oferecidos.
- Porções, acompanhamentos, preços e bebidas reais.
- Número de WhatsApp que receberá pedidos (com DDD, sem o 55, ou com 55).
- Se haverá entrega, taxa, horário e região atendida.
- Fotografias dos pratos reais, caso disponíveis. Até lá, considere todas as imagens ilustrativas.

Os preços do projeto são **somente exemplos**. Nenhuma venda ou pagamento é processado automaticamente. O botão de finalizar apenas abre uma mensagem pré-preenchida no WhatsApp depois que o número é configurado; sem número, copia o texto do pedido.

## Tecnologias e arte

- HTML5, Tailwind CDN e CSS autoral para o layout.
- JavaScript sem framework para filtros, busca, sacola, cálculo e personalização.
- Three.js para detalhes animados em WebGL (com fallback 3D em CSS se o CDN falhar).
- Design responsivo, animações respeitando a preferência de movimento reduzido, tipografia Fraunces + DM Sans.
- Ilustração original de feijoada incorporada no HTML como imagem de segurança para quando as fotos externas não carregarem.
- Fotografias ilustrativas do Pexels: https://www.pexels.com (licença: https://www.pexels.com/license/ ). Para melhor uso comercial, substituir pelas fotos dos pratos da Edna.

## Hospedagem

É uma página estática, sem backend. Você pode publicar o `index.html` em Cloudflare Pages, Netlify ou GitHub Pages. É necessário conexão à internet para carregar as fotos externas, as fontes, o Tailwind CDN e o Three.js; sem conexão, a página conserva o estilo principal e utiliza a ilustração integrada.