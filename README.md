# Panela da Edna — Feijoada & Afeto

Um cardápio navegável responsivo, com HTML, Tailwind CSS, JavaScript e efeitos 3D. A identidade visual e a ilustração da feijoada foram criadas para este projeto. As fotos são reais, de referência (Wikimedia Commons e Pexels), e não são dos pratos da Edna.

## Como abrir

1. Abra `index.html` em um navegador moderno (Chrome, Edge, Safari ou Firefox).
2. Clique em **Nosso cardápio** e adicione os itens à sacola.
3. Para ajustar preços e cadastrar o WhatsApp de pedidos **neste navegador**, clique em **Personalizar cardápio ⚙** no rodapé.
4. Para publicar com os valores reais para todos os visitantes, edite diretamente o `index.html` nos arrays `DEFAULT_CONFIG` e `DEFAULT_PRODUCTS` e hospede a página. As alterações feitas no painel da página são locais ao navegador (localStorage), e não são um painel administrativo remoto.

## O que precisa ser confirmado com a Edna antes de publicar

- Nomes e tipos dos pratos efetivamente oferecidos.
- Se os demais itens (Panela de Família, extras e bebidas) existem, e com quais preços. A individual e a de 2 pessoas já estão confirmadas.
- Taxa de entrega, horário e região atendida (combinados pelo WhatsApp a cada pedido).
- Fotografias dos pratos da Edna, caso disponíveis. Até lá, as fotos reais de referência ficam com os créditos no rodapé.

Preços confirmados: **Feijoada da Edna (individual) R$ 24,99**, **Feijoada a Dois (2 pessoas) R$ 44,99** e **Panela de Família (até 4 pessoas) R$ 99,00**, todas acompanhadas de arroz e farofa. Esses três itens aparecem com a etiqueta "PREÇO" no cardápio. Os demais itens e valores ainda são **somente exemplos** (etiqueta "VALOR ILUSTRATIVO"). Nenhuma venda ou pagamento é feito no site.

## Pedidos pelo WhatsApp

- WhatsApp da Edna: **(83) 9661-5966** (`558396615966` em `DEFAULT_CONFIG`). Link direto: https://wa.me/558396615966
- Na sacola, o cliente informa nome, endereço, bairro, ponto de referência (opcional), forma de pagamento na entrega (Pix, dinheiro com troco ou cartão) e observações.
- "Enviar pedido pelo WhatsApp" abre a conversa com a Edna já com a mensagem pronta: itens, subtotal, dados de entrega e pagamento, pedindo a confirmação da taxa e do horário.
- **O pagamento é feito somente na entrega.** O site só expõe o pedido; a entrega é combinada no WhatsApp da Edna.
- Os dados do cliente ficam salvos apenas no navegador dele (localStorage), para agilizar o próximo pedido.

## Tecnologias e arte

- HTML5, Tailwind CDN e CSS autoral para o layout.
- JavaScript sem framework para filtros, busca, sacola, cálculo e personalização.
- Three.js para detalhes animados em WebGL (com fallback 3D em CSS se o CDN falhar).
- Design responsivo, animações respeitando a preferência de movimento reduzido, tipografia Fraunces + DM Sans.
- Ilustração da Edna em versão boneca na seção "Sobre" (`img/edna-boneca.webp`), criada com IA (ChatGPT).
- Ilustração original de feijoada incorporada no HTML como imagem de segurança para quando as fotos externas não carregarem.
- Fotografias reais de referência, uma por item do cardápio, usadas sem alterações:
  - Wikimedia Commons, com autor e licença (CC BY, CC BY-SA ou CC0) listados em **Créditos das fotos**, no rodapé da página. As licenças CC BY e CC BY-SA exigem manter esses créditos enquanto as fotos estiverem no ar.
  - Pexels (refrigerante lata), licença https://www.pexels.com/license/ .
  - Para uso comercial, o ideal continua sendo trocar pelas fotos dos pratos da Edna: basta mudar o campo `img` (e `alt`) de cada item em `DEFAULT_PRODUCTS`, e as imagens do topo e da seção "Sobre".

## Hospedagem

É uma página estática, sem backend. Você pode publicar o `index.html` em Cloudflare Pages, Netlify ou GitHub Pages. É necessário conexão à internet para carregar as fotos externas, as fontes, o Tailwind CDN e o Three.js; sem conexão, a página conserva o estilo principal e utiliza a ilustração integrada.