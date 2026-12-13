# M2M Studio Web — site oficial

Site institucional da **M2M Studio Web** (www.m2mstudioweb.com.br): sites e páginas premium, apps personalizados sob medida, comunicação visual impressa, divulgação em redes sociais e marketing para empresas — com demonstração gratuita antes de fechar.

## Estrutura

Site estático, sem etapa de build. É só publicar a pasta como está:

```
index.html          ← página completa (HTML, CSS e JS em um arquivo só)
assets/             ← imagens, vídeos e favicons
  logo-m2m.png
  hero-background.mp4 / hero-poster.jpg     ← vídeo de fundo da abertura
  video-institucional.mp4 / poster.jpg      ← vídeo institucional (seção Assista)
  cena1.webp / cena2.webp
  portfolio-*.jpg                           ← miniaturas do portfólio
  og-m2m-studio-web.jpg                     ← prévia de compartilhamento
  favicon-*.png / apple-touch-icon.png      ← ícone da aba do navegador
robots.txt
sitemap.xml
```

Todos os caminhos são relativos (`assets/...`), então o site funciona em qualquer hospedagem estática.

## Como publicar (GitHub + Vercel)

1. Crie um repositório novo no GitHub (ex.: `m2m-studio-web`).
2. Envie **o conteúdo desta pasta** para a raiz do repositório — o `index.html` precisa ficar na raiz, ao lado da pasta `assets`. Não envie a pasta de fora nem o arquivo `.zip`.
3. Na Vercel, clique em **Add New → Project**, importe o repositório e clique em **Deploy**. Não precisa configurar nada: sem framework, sem comando de build, sem pasta de saída.
4. Em **Settings → Domains** do projeto na Vercel, adicione `www.m2mstudioweb.com.br` (e `m2mstudioweb.com.br`) e aponte o DNS do domínio conforme as instruções que a Vercel mostrar.

## Contato

- WhatsApp: (11) 96983-1007
- Instagram: [@m2mstudioweb](https://www.instagram.com/m2mstudioweb)
