# Liquid Glass Booth

Aplicativo web/PWA para criar elementos Liquid Glass com fotos ou câmera ao vivo.

## Testar no computador

1. Extraia o ZIP.
2. Execute `python -m http.server 8000` na pasta do projeto.
3. Acesse `http://localhost:8000`.
4. Para testar a câmera, permita o acesso quando solicitado. O localhost é considerado contexto seguro pelos navegadores.

## Publicar no GitHub Pages

1. Envie todos os arquivos e pastas deste projeto para a raiz do repositório.
2. Em **Settings → Pages**, selecione a branch `main` e a pasta raiz.
3. Aguarde a publicação e abra o endereço HTTPS gerado.
4. No iPhone, abra no Safari, toque em Compartilhar e escolha **Adicionar à Tela de Início**.

## Câmera

A câmera frontal/traseira é exibida dentro do próprio visor Liquid Glass. A permissão é solicitada somente quando você toca em **Ativar câmera**. É necessário HTTPS (GitHub Pages atende) ou localhost. O vídeo é processado localmente no navegador e não é enviado a um servidor.

## Identidade visual

- Nome: **Liquid Glass Booth**.
- Interface Liquid Glass translúcida, com papel de parede visível através das superfícies e botões.
- Ícone e wallpaper incluídos no pacote.
