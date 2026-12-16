# Site pessoal de Desiree Santos — guia rápido

## O que tem aqui
- `index.html` — página inicial (foto, artigos recentes, temas, sobre)
- `artigos.html` — lista com todos os artigos
- `artigos/` — uma página por artigo (`exemplo-de-artigo.html` é o modelo para novos)
- `css/style.css` — visual do site (cores no topo do arquivo)
- `img/` — fotos e imagens

## Publicação
O site está no Cloudflare Pages, ligado a este repositório do GitHub. Todo commit na
branch `main` é publicado automaticamente em poucos minutos.

## Publicar um novo artigo
1. Copie `artigos/exemplo-de-artigo.html` e renomeie, por exemplo `artigos/meu-novo-artigo.html` (sem acentos nem espaços).
2. Troque título, data, tema e texto.
3. Adicione um card do artigo no início da lista em `artigos.html` (copie um bloco `card-artigo`: tema, data, título e resumo, sem imagem). O primeiro card leva a classe `destaque`; tire essa classe do card que era o primeiro.
4. Faça o mesmo nos 4 cards de "Artigos recentes" no `index.html` (o destaque e mais 3).
5. Faça o commit no GitHub.

## Trocar fotos
- `img/foto-perfil.jpg` — foto do topo da página inicial (vertical, 1000 px de largura).
- `img/foto-sobre.jpg` — foto quadrada da seção "Sobre".
- `img/og-desiree.jpg` — imagem que aparece quando o link é compartilhado (1200 x 630 px).

## Ao registrar um domínio próprio
As páginas de artigo usam o endereço `https://desireesantos.tech` nas tags
`og:image` e `og:url` (prévia de links no LinkedIn). Troque pelo novo endereço em todos os
arquivos de `artigos/` e no `index.html`.
