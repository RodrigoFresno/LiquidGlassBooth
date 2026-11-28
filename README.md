# Liquid Glass Booth

Aplicativo web/PWA para criar elementos Liquid Glass com fotos ou câmera ao vivo.

## Testar no computador

1. Extraia o ZIP.
2. Abra a pasta no terminal e execute `python -m http.server 8000`.
3. Acesse `http://localhost:8000` no navegador.
4. Para testar a câmera, permita o acesso quando solicitado. O localhost é considerado contexto seguro pelos navegadores.

Também é possível abrir `index.html` diretamente para testar edição de fotos, mas a câmera normalmente exige HTTPS ou localhost.

## Publicar no GitHub Pages

1. Envie todos os arquivos e pastas deste projeto para a raiz do repositório.
2. Em **Settings → Pages**, selecione a branch e a pasta raiz.
3. Aguarde a publicação e abra o endereço HTTPS gerado.
4. No iPhone, abra no Safari, toque em Compartilhar e escolha **Adicionar à Tela de Início**.

## Câmera

A câmera frontal/traseira é exibida dentro do próprio visor Liquid Glass. A permissão é solicitada somente quando você toca em **Ativar câmera**. É necessário HTTPS (GitHub Pages atende) ou localhost. O vídeo é processado localmente no navegador e não é enviado a um servidor.

## Ícone

Os arquivos `icons/icon-180.png`, `icons/icon-192.png` e `icons/icon-512.png` são usados pelo iPhone, navegador e instalação PWA.


## Identidade visual atualizada
- Nome do aplicativo: **Liquid Glass Booth**.
- Cabeçalho centralizado em cápsula Liquid Glass, com transparência e desfoque de fundo.
- Papel de parede `wallpaper.jpg` aplicado no celular e estendido para telas desktop com uma camada de preenchimento em cover e a arte original centralizada.
- Ícone atualizado com a lente de vidro aprovada.
