# LP-Banco_de_Imoveis
Pagina/Landing Page do BANCO DE IMOVEIS

Site estático: não tem instalação nem etapa de build.

## Publicar no Cloudflare Pages

1. No painel da Cloudflare: **Workers & Pages → Create → Pages → Connect to Git**.
2. Escolha o repositório `LP-Banco_de_Imoveis`.
3. Configure:
   - Production branch: `main`
   - Framework preset: `None`
   - Build command: deixe vazio
   - Build output directory: `/`
4. **Save and Deploy**.

Depois disso, todo envio para a `main` publica sozinho.

## Arquivos

- `index.html`: a página
- `404.html`: endereço que não existe
- `bdi-img/`: imagens
- `favicon.png`, `apple-touch-icon.png`: ícones
- `_headers`: cabeçalhos de segurança e cache do Cloudflare
- `robots.txt`: liberado para buscadores
