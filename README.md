# Desinflama 7X - Página de vendas

Página estática (HTML + CSS + JS puro) do e-book **Protocolo Desinflama 7X**.
Domínio: https://desinflamax.suarotinaprime.com.br

## Estrutura
- `index.html`: a página inteira (CSS e JS dentro do arquivo)
- `images/`: imagens em WebP (capa, páginas de prévia, fotos do cardápio) e `og-image.jpg` (imagem de compartilhamento)
- `fonts/`: Anton e Fira Sans (hospedadas aqui, sem depender do Google)
- `vercel.json`: cache e URLs limpas

## Onde editar
- Link de checkout da Cakto: variável `CHECKOUT_URL` no final do `index.html` e o `href` dos botões `data-cta`
- Pixel (Meta/TikTok/Google) ou UTMify: no `<head>`, onde está comentado
- Rodapé: links de Termos, Privacidade e e-mail de contato

## Publicar
Cada `git push` na branch `main` publica automaticamente na Vercel (com o repositório conectado ao projeto).

## Importante
Este repositório contém SOMENTE a página de vendas. O PDF do produto fica na Cakto.

## Checklist se as imagens não aparecerem
1. No GitHub, a pasta `images` precisa estar na RAIZ do repositório, junto do `index.html`, com os 10 arquivos dentro.
2. Abra `https://SEU-DOMINIO/images/pag-capa.webp` no navegador: se der 404, o arquivo não foi enviado.
3. Os nomes são em minúsculas e precisam ser idênticos (o servidor diferencia maiúsculas de minúsculas).
4. Depois de enviar, aguarde o deploy da Vercel terminar e recarregue com Ctrl+Shift+R.
