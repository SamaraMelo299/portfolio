# Portfólio Samara Melo: versão para hospedagem

Site estático (HTML, CSS e JavaScript num único index.html). Não precisa de build.

## Arquivos
- index.html: o site inteiro
- assets/profile.jpg: foto do crachá
- cv-samara-melo.pdf: currículo do botão Baixar CV
- .nojekyll: evita que o GitHub Pages ignore arquivos

## Testar no computador
Na pasta do site, rode `python -m http.server 8000` e abra http://localhost:8000

## Publicar no GitHub Pages (quando decidir)
1. Envie todos os arquivos desta pasta para a raiz do repositório portfolio-pessoal.
2. No GitHub: Settings > Pages > Deploy from a branch > main / (root).
3. O endereço fica https://samaramelo299.github.io/portfolio-pessoal/

## Atenção
- O PDF do currículo traz telefone e bairro; com o site público, quem baixar verá esses dados.
- As tags canonical/og já apontam para o endereço do GitHub Pages; troque se usar outro domínio.
