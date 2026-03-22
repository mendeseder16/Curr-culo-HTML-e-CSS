# Curr-culo-HTML-e-CSS

Perfeito — vamos construir um roteiro prático e didático para você entender os pilares tecnológicos de Front‑end, estruturar um Currículo Online (site) com HTML e CSS, publicar no GitHub Pages e adicionar noções de CI/CD usando GitHub Actions. Também incluirei dicas para aproveitar sua presença na DIO (Digital Innovation One) para enriquecer o perfil. O guia a seguir é dividido em: 1) pilares tecnológicos; 2) estrutura do currículo online (HTML/CSS) com exemplos; 3) publicar no GitHub Pages passo a passo; 4) CI/CD básico com GitHub Actions acionado por mudanças; 5) dicas para perfil na DIO; 6) checklist prático e recursos.

1) Pilares tecnológicos da carreira de Front‑end
- HTML (estrutura e semântica)
  - Marcação semântica (header, nav, main, article, section, footer)
  - Acessibilidade básica (aria-*, landmarks, alt em imagens, labels)
- CSS (estilização e layout)
  - Box model, flexbox e grid
  - Responsividade (media queries, unidades relativas: rem, %, vw/vh)
  - Sistemas de design, variáveis CSS (custom properties)
- JavaScript (comportamento e manipulação DOM)
  - ES6+ (let/const, arrow functions, modules, promises/async)
  - DOM API, eventos, fetch/AJAX
  - Gerenciamento de estado simples (local state, localStorage)
- Ferramentas e build
  - NPM/Yarn, bundlers (esbuild/Vite, webpack para projetos maiores)
  - Transpilação (Babel) e polyfills quando necessário
- Versionamento e fluxo Git
  - Commits significativos, branches, pull requests
- Acessibilidade (A11y)
  - Contraste, foco, navegação por teclado, leitores de tela
- Performance
  - Minificação, compressão (gzip, brotli), lazy loading, otimização de imagens (WebP, srcset)
- Testes (básico)
  - Testes unitários simples (Jest), testes end‑to‑end (Cypress) — opcional para portfólio
- Deploy/CI-CD
  - GitHub Pages, Netlify, Vercel
  - Integração contínua com GitHub Actions para builds, testes e deploys automáticos

2) Estrutura do Currículo Online com HTML e CSS (modelo simples e semântico)
Sugestão de seções:
- Header com nome, profissão, foto e links sociais
- Sobre (resumo profissional + objetivos)
- Habilidades (skills técnicas — separar por categorias: Front, Tools, Soft)
- Experiência (projetos e empregos)
- Educação & Certificações (incluindo badges da DIO)
- Projetos (links para repositórios e deploys)
- Contato (email, LinkedIn, GitHub, formulário simples ou mailto)

Exemplo do esqueleto HTML (semântica; versão resumida)
- Use este HTML como base (copie/cole e personalize):
<!— index.html —>
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Nome — Currículo</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <img src="foto.jpg" alt="Foto de Nome Sobrenome" class="avatar" />
      <div>
        <h1>Nome Sobrenome</h1>
        <p class="subtitle">Front‑end Developer — React • HTML • CSS</p>
        <nav class="social">
          <a href="https://github.com/seuusuario" target="_blank" rel="noopener">GitHub</a>
          <a href="https://www.linkedin.com/in/seuusuario" target="_blank" rel="noopener">LinkedIn</a>
        </nav>
      </div>
    </div>
  </header>

  <main class="container">
    <section id="sobre" aria-labelledby="sobre-title">
      <h2 id="sobre-title">Sobre</h2>
      <p>Resumo curto e objetivo sobre experiência, interesses e metas.</p>
    </section>

    <section id="skills" aria-labelledby="skills-title">
      <h2 id="skills-title">Habilidades</h2>
      <ul class="skills-list">
        <li><strong>Front‑end:</strong> HTML5, CSS3, JS (ES6+), React</li>
        <li><strong>Ferramentas:</strong> Git, NPM, Vite, Chrome DevTools</li>
        <li><strong>Acessibilidade:</strong> WAI‑ARIA, boas práticas</li>
      </ul>
    </section>

    <section id="experiencia" aria-labelledby="exp-title">
      <h2 id="exp-title">Experiência</h2>
      <article class="job">
        <h3>Front‑end Developer — Empresa X</h3>
        <p class="meta">Jan 2023 — Presente</p>
        <p>Breve descrição do que fez: features, tecnologias e impacto (métricas).</p>
      </article>
    </section>

    <section id="projetos" aria-labelledby="proj-title">
      <h2 id="proj-title">Projetos</h2>
      <ul>
        <li><a href="https://seuprojeto.netlify.app" target="_blank" rel="noopener">Projeto A</a> — descrição curta</li>
        <li><a href="https://seurepo.github.io/..." target="_blank" rel="noopener">Projeto B</a> — descrição curta</li>
      </ul>
    </section>

    <section id="contato" aria-labelledby="contato-title">
      <h2 id="contato-title">Contato</h2>
      <p>Email: <a href="mailto:seu@email.com">seu@email.com</a></p>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>© Ano — Nome Sobrenome — Desenvolvedor Front‑end</p>
    </div>
  </footer>
</body>
</html>

Exemplo CSS simples (styles.css) — responsivo e limpo
/* styles.css */
:root{
  --bg:#f7f7fb;
  --card:#fff;
  --accent:#2563eb;
  --text:#0f172a;
  --muted:#6b7280;
  --radius:10px;
}
*{box-sizing:border-box}
body{
  margin:0;
  font-family:system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  background:var(--bg);
  color:var(--text);
  line-height:1.5;
}
.container{
  max-width:900px;
  margin:0 auto;
  padding:1rem;
}
.site-header{
  background:linear-gradient(90deg,#fff,#f3f4f6);
  border-bottom:1px solid #e6edf6;
}
.header-inner{display:flex;gap:1rem;align-items:center;padding:1rem 0}
.avatar{width:88px;height:88px;border-radius:999px;object-fit:cover}
h1{margin:0;font-size:1.5rem}
.subtitle{margin:0;color:var(--muted)}
.skills-list{list-style:none;padding:0;margin:0;display:grid;gap:.5rem}
.job{background:var(--card);padding:1rem;border-radius:var(--radius);box-shadow:0 1px 4px rgba(2,6,23,.06);margin-bottom:1rem}
.site-footer{padding:1rem 0;color:var(--muted);text-align:center;margin-top:2rem}

/* responsividade */
@media (min-width:800px){
  .header-inner{align-items:center}
  .site-header .container{display:flex;justify-content:space-between;align-items:center}
}

Dicas rápidas de UX e Acessibilidade:
- Use texto legível (mínimo 16px para corpo, contrastes adequados).
- Links possuem foco visível (outline) para navegação por teclado.
- Evite carrosséis automáticos; prefira listas de projetos com descrições claras.
- Forneça versões textuais de badges e selos (alt e aria-label).

3) Publicar no GitHub Pages — passo a passo
- Preparar repositório:
  1. Crie um repositório no GitHub (por ex. seuusuario/portfolio).
  2. Coloque os arquivos index.html, styles.css e assets (fotos) na branch main (ou gh-pages se preferir).
- Opção A — GitHub Pages via branch main (mais simples):
  1. Vá em Settings do repositório → Pages.
  2. Em "Build and deployment" escolha "Deploy from a branch", selecione branch main e pasta / (root) ou /docs se estiver usando docs/.
  3. Salve — o GitHub vai expor seu site em https://seuusuario.github.io/nomerepo ou se usar repositório com nome seuusuario.github.io, ele será site raiz.
- Opção B — Deploy via gh-pages branch:
  1. Criar branch gh-pages e colocar build final lá.
  2. Em Pages selecionar gh-pages.
- Teste localmente abrindo index.html no navegador antes de push.
- URLs e HTTPS: GitHub Pages fornece HTTPS automaticamente.

4) CI/CD básico com GitHub Actions (conceito + exemplo)
Conceito:
- CI (Integração Contínua): automatiza build/test a cada push ou PR.
- CD (Entrega/Deploy Contínuo): quando o build passa, automaticamente publica o site (no nosso caso, GitHub Pages pode ser acionado por push para branch usada no Pages).
- GitHub Actions permite criar workflows que rodem em eventos (push, pull_request) e executem passos: checkout, instalar dependências, build, testes e deploy.

Exemplo simples: se você usa um gerador/build (ex: Vite) e quer que a branch gh-pages seja atualizada automaticamente, você pode usar um workflow que faz build e faz commit para gh-pages ou usar actions específicas (peaceiris/actions-gh-pages).

Arquivo de workflow (ex.: .github/workflows/deploy.yml) — esquema resumido:
name: Deploy to GitHub Pages
on:
  push:
    branches: [ main ]
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Node
        uses: actions/setup-node@v4
        with: { node-version: '18' }
      - name: Install dependencies
        run: npm ci
      - name: Build
        run: npm run build
      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist

Observações:
- Se estiver usando apenas HTML/CSS puro (sem build), não precisa de build — o deploy pode simplesmente servir diretamente dos arquivos na branch main. Mas Actions ainda pode ser usada para rodar linters, testes de acessibilidade ou validar links antes do deploy.
- GitHub Pages por si só pode disparar builds internos (ex.: Jekyll). Ao usar Actions para gerar a pasta final e commitar numa branch gh-pages, você tem um fluxo CD completo.

5) Usando a DIO (Digital Innovation One) para enriquecer o perfil
- Adicione certificados e badges:
  - Coloque links diretos para suas certificações no seu currículo online (se a DIO permite link direto para os certificados).
  - Inclua pequenas imagens/badges com alt e link para a página da certificação.
- Projete projetos baseados em cursos:
  - Faça projetos finais dos bootcamps e coloque no GitHub com README detalhado.
  - No seu site, crie uma seção “Formação” ou “Certificações” e destaque cursos relevantes.
- Use os projetos para contar histórias:
  - Para cada projeto indique problema, solução, papel (o que você fez) e tecnologias.
  - Mostre métricas quando possível (ex.: "reduzi o tempo de carregamento em 30%").
- Networking e visibilidade:
  - Compartilhe seus projetos em perfis sociais; manchetes curtas e imagem destacada.
  - Contribua em projetos abertos e comente em discussões para visibilidade.

6) Boas práticas para o currículo online (portfólio)
- Mostre código: link para repositórios e commits significativos.
- README dos projetos: instruções claras, screenshots e como rodar local.
- Demonstre processos: storyboards, wireframes ou decisões de UX e acessibilidade.
- Mobile first: desenvolva pensando em celular primeiro.
- Atualize regularmente: mantenha Git e site sincronizados com suas novas habilidades e cursos.

7) Checklist prático para publicar (resumido)
- [ ] Criar repositório no GitHub
- [ ] Adicionar index.html, styles.css, assets
- [ ] Escrever README com contexto do site
- [ ] Testar localmente (responsividade, links, formulários)
- [ ] Commit/push para main
- [ ] Ativar GitHub Pages nas Settings (branch e pasta)
- [ ] (Opcional) Criar workflow GitHub Actions para build/test/deploy
- [ ] Adicionar links de certificações DIO e projetos com READMEs

8) Recursos recomendados
- MDN Web Docs (HTML, CSS, JS)
- A11y: WebAIM (contrast checker, keyboard navigation)
- GitHub Pages docs (deploy)
- GitHub Actions docs e exemplos (marketplace)
- Ferramentas: Lighthouse (performance/accessibility), Chrome DevTools
