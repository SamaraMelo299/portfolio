# Portfólio Samara Melo: versão para hospedagem

Site estático (HTML, CSS e JavaScript num único index.html). Não precisa de build.

## Arquivos
- index.html: o site inteiro
- assets/profile.jpg: foto do crachá
- cv-samara-melo.pdf: currículo do botão Baixar CV
- .nojekyll: evita que o GitHub Pages ignore arquivos

## Testar no computador
Na pasta do site, rode `python -m http.server 8000` e abra http://localhost:8000

## Publicação no GitHub Pages
- Repositório portfolio, ramo main, pasta raiz (Settings > Pages > Deploy from a branch > main / (root)).
- Endereço: https://samaramelo299.github.io/portfolio/

## Atenção
- O PDF do currículo traz telefone e bairro; com o site público, quem baixar verá esses dados.
- As tags canonical, og, twitter e o JSON-LD apontam para https://samaramelo299.github.io/portfolio/; troque se usar outro domínio.
