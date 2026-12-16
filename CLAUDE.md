# Site Solo Verde Ambiental

Site institucional da Solo Verde Ambiental (hidrossemeadura, revegetação e controle de erosão em MG).

## Publicação
- Repositório: github.com/rommeldias20-pixel/solo-verde-ambiental
- **Push na `main` publica o site no ar** (soloverdeambiental.com.br, Hostinger, deploy automático para `public_html`). Só fazer push de mudanças conferidas.
- GitHub Pages foi abandonado; não reativar.

## Estrutura
- `index.html` — o site inteiro em um único arquivo, sem build. A hero é uma animação em canvas (função `hero()`: terreno plano de terra, jato, gramado crescendo), não usar vídeo no lugar (pesava 13 MB).
- Tom dos textos: vendedor, direto, linguagem simples para quem não conhece hidrossemeadura. Foco no problema e no resultado do cliente, não na marca. Sem travessões e sem números, prazos, garantias ou depoimentos inventados.
- `Solo Verde Ambiental.md` — conteúdo do site em texto.
- `obras/` — fotos do portfólio (diário de obra de Iapu e Igarapé).
- `proposta.html` — versão antiga da proposta comercial; a versão em uso fica no app (`../solo-verde-app`).
- Fora do git (ver `.gitignore`): `video hero.MP4` (original de 79 MB), `antes.jpeg`, `durante.jpeg`, `IAPU-MG/`, `IGARAPÉ-MG/` (fotos brutas).

## Identidade visual
- Fonte oficial da marca: canvas "Solo Verde Ambiental — Identidade Visual" — https://claude.ai/artifact/PiVLFUfzHijbHxA6oHCUs2 (paleta, tipografia, logotipo, ícones, padrões, papelaria, social, website).
- Antes de criar ou mudar qualquer peça visual, ler o canvas e seguir as cores, fontes e logos dele. Não inventar cores nem fontes.
- O canvas está sendo atualizado pelo usuário; o que já está no ar não deve ser alterado para segui-lo sem pedido explícito.

## Regras
- Preços e dados de clientes nunca vão para o repositório.
- Domínio e e-mail ficam na Hostinger: nunca alterar registros MX, SPF, DMARC ou DKIM.
- Imagens novas: comprimir em WebP antes de colocar no site.

## Testar
Preview `site` em `.claude/launch.json` (python3 -m http.server 8765). Conferir também em largura de celular.
