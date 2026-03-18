# 🗂️ Portfolio Pessoal — Documentação

> Portfólio visual e interativo construído com **HTML, CSS e JavaScript puro**, sem frameworks ou dependências externas além de fontes e ícones via CDN. Os dados dos projetos são carregados em tempo real diretamente da **GitHub API REST pública**.

---

## 📌 O que é este projeto?

Este projeto é uma **página de portfólio pessoal de desenvolvedor** com foco em visual moderno e interatividade. Ele combina dados automáticos vindos do GitHub (repositórios públicos) com dados manuais configurados pelo próprio usuário (projetos privados), tudo renderizado dinamicamente no navegador — sem backend, sem banco de dados, sem build tools.

O objetivo é ter **um único arquivo `portfolio.html`** que qualquer pessoa possa baixar, editar com suas informações e hospedar gratuitamente em plataformas como GitHub Pages ou Vercel.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Versão / Fonte | Uso |
|---|---|---|
| HTML5 | Nativo | Estrutura e semântica da página |
| CSS3 | Nativo | Layout, animações, responsividade |
| JavaScript (ES6+) | Nativo | Lógica, fetch da API, renderização dinâmica |
| Google Fonts | CDN | Fontes `Syne` (títulos) e `Space Mono` (código) |
| Font Awesome 6 | CDN | Ícones sociais e de interface |
| GitHub REST API v3 | Pública/gratuita | Dados dos repositórios públicos |

---

## 📁 Estrutura do projeto

O projeto é composto por **um único arquivo HTML** autocontido. Internamente, está organizado em três blocos principais:

```
portfolio.html
│
├── <head>
│   ├── Meta tags (charset, viewport, título)
│   ├── Google Fonts (Syne + Space Mono)
│   └── Font Awesome (ícones)
│
├── <style> — Todo o CSS em bloco único
│   ├── Variáveis CSS (paleta de cores, fontes)
│   ├── Reset e base
│   ├── Cursor personalizado
│   ├── Navegação fixa
│   ├── Seção Hero
│   ├── Seção Stack
│   ├── Seção Projetos (cards + filtros)
│   ├── Seção Sobre
│   ├── Rodapé
│   ├── Animações (@keyframes)
│   └── Responsividade (@media queries)
│
├── <body> — Estrutura HTML semântica
│   ├── #loading-bar (barra de progresso no topo)
│   ├── #cursor e #cursor-ring (cursor customizado)
│   ├── <nav> (navegação fixa)
│   ├── .hero (apresentação + foto)
│   ├── #stack (tecnologias)
│   ├── #projects (projetos com filtros)
│   ├── #about (sobre + estatísticas)
│   └── <footer>
│
└── <script> — Todo o JavaScript em bloco único
    ├── CONFIG (objeto de configuração do usuário)
    ├── LANG_COLORS (mapeamento de cores por linguagem)
    ├── Cursor personalizado
    ├── Barra de progresso
    ├── renderStack()
    ├── buildCard() + renderProjects()
    ├── buildFilters()
    ├── fetchGitHub() — integração com a API
    ├── initReveal() — animações de scroll
    └── Inicialização geral
```

---

## 🎨 Design e estética

O portfólio adota um tema **dark de alta densidade visual**, inspirado em interfaces de desenvolvimento e terminais modernos.

### Paleta de cores

| Variável | Valor | Uso |
|---|---|---|
| `--bg` | `#080c10` | Fundo principal (quase preto) |
| `--bg2` | `#0e1318` | Fundo de seções alternadas |
| `--card-bg` | `#0d1520` | Fundo dos cards de projeto |
| `--accent` | `#00e5ff` | Destaque principal (ciano elétrico) |
| `--accent2` | `#7b61ff` | Destaque secundário (violeta) |
| `--accent3` | `#ff4d6d` | Destaque de alerta (vermelho/rosa) |
| `--text` | `#cdd9e5` | Texto padrão |
| `--text-dim` | `#5a7184` | Texto secundário / atenuado |
| `--border` | `#1e2a35` | Bordas de cards e separadores |

### Tipografia

- **Syne** (800, 700, 600, 400) — títulos e headings, fonte geométrica moderna
- **Space Mono** (700, 400) — labels, tags, código e elementos de interface, fonte monoespaçada

### Efeitos visuais

- **Grid de fundo** — linhas sutis em perspectiva na seção hero via CSS `background-image`
- **Overlay de ruído** — textura grain aplicada via `::before` com SVG inline + `feTurbulence`
- **Cursor personalizado** — ponto ciano + anel suave que segue o mouse com delay via `requestAnimationFrame`
- **Gradiente na borda dos cards** — linha de destaque no topo aparece no hover via `::before` + `scaleX`
- **Badges flutuantes** — dois badges animados com `@keyframes float` ao redor da foto de perfil

---

## ⚙️ Como funciona

### 1. Configuração inicial

Ao carregar a página, o JavaScript lê o objeto `CONFIG` no topo do script:

```js
const CONFIG = {
  github_user: 'seu-usuario',   // Usuário do GitHub
  private_projects: [ ... ],    // Projetos privados manuais
  repos_limit: 12,              // Quantos repos públicos buscar
  exclude_repos: [],            // Repos a ignorar
  stack: [ ... ],               // Suas tecnologias
};
```

### 2. Busca na GitHub API

A função `fetchGitHub()` faz duas requisições à API REST pública do GitHub:

```
GET https://api.github.com/users/{usuario}/repos?sort=updated&per_page=12&type=public
GET https://api.github.com/users/{usuario}
```

**Dados extraídos dos repositórios:**
- `name` — nome do repositório
- `description` — descrição definida no GitHub
- `language` — linguagem principal detectada automaticamente
- `topics` — tags definidas no repositório
- `stargazers_count` — número de estrelas
- `forks_count` — número de forks
- `html_url` — link para o repositório
- `homepage` — link para o site (se configurado no repo)

### 3. Combinação com projetos privados

Após buscar os dados públicos, a função combina os resultados com o array `private_projects` do `CONFIG`:

```js
allProjects = [...publicProjects, ...CONFIG.private_projects];
```

Projetos privados exibem um badge vermelho **"privado"** e não têm link para repositório, apenas para o site.

### 4. Renderização dos cards

A função `buildCard(projeto)` gera o HTML de cada card dinamicamente, incluindo:
- Ícone inferido automaticamente pelo tipo de projeto / linguagem
- Cor da linguagem via mapeamento `LANG_COLORS`
- Links para repositório e/ou site
- Tags/tópicos formatados
- Estatísticas de estrelas e forks

### 5. Filtros por linguagem

A função `buildFilters()` lê as linguagens únicas de todos os projetos e cria botões de filtro dinamicamente. Ao clicar, `renderProjects()` é chamado novamente com a lista filtrada.

### 6. Estatísticas em tempo real

Os dados do usuário e dos repositórios são usados para preencher a seção "Sobre":
- Total de repositórios públicos
- Soma de todas as estrelas
- Número de linguagens diferentes usadas

### 7. Animações de scroll

A função `initReveal()` usa a **Intersection Observer API** para adicionar a classe `.visible` a elementos com `.reveal` quando eles entram na viewport, disparando animações CSS de entrada suaves.

---

## 🔧 Como personalizar

### Passo 1 — Editar as informações pessoais

Abra o arquivo `portfolio.html` e edite diretamente no HTML:

```html
<!-- Seção hero: nome, bio, links -->
<h1>Seu<br><em>Nome</em></h1>
<p class="hero-bio">Sua bio aqui...</p>
<a href="https://github.com/seu-usuario" ...>seu-usuario</a>
```

### Passo 2 — Editar o CONFIG no JavaScript

```js
const CONFIG = {
  github_user: 'seu-usuario-github',

  private_projects: [
    {
      name: 'Nome do Projeto',
      description: 'Descrição do projeto.',
      site_url: 'https://seusite.com',
      tags: ['React', 'Node.js'],
      language: 'TypeScript',
      icon: '🚀',
      private: true,
    },
  ],

  stack: [
    { icon: '⚛️', name: 'React' },
    { icon: '🟢', name: 'Node.js' },
    // adicione quantos quiser
  ],

  exclude_repos: ['nome-do-repo-ignorar'],
};
```

### Passo 3 — Adicionar sua foto

Localize no HTML o elemento `<div class="photo-placeholder">` e substitua por:

```html
<img src="sua-foto.jpg" alt="Seu Nome" style="width:100%;height:100%;object-fit:cover;border-radius:6px;" />
```

A foto pode ser um arquivo local na mesma pasta ou uma URL externa.

---

## 🌐 Como hospedar (gratuitamente)

### GitHub Pages

1. Renomeie o arquivo para `index.html`
2. Crie um repositório no GitHub (pode ser público)
3. Suba o arquivo e a sua foto
4. Vá em **Settings → Pages → Branch: main → Save**
5. Acesse em `https://seu-usuario.github.io/nome-do-repo`

### Vercel

1. Acesse [vercel.com](https://vercel.com) e faça login com GitHub
2. Clique em **Add New → Project**
3. Importe o repositório com o `index.html`
4. Clique em **Deploy** — pronto, URL gerada automaticamente

---

## ⚠️ Limitações conhecidas

| Situação | Detalhe |
|---|---|
| Limite de requisições sem token | 60 req/hora por IP — mais do que suficiente para um portfólio |
| Tópicos dos repos | Para aparecerem na API, precisam ser adicionados manualmente no GitHub em cada repositório (aba "About") |
| Foto local em produção | Se hospedar no GitHub Pages, certifique-se de subir a foto junto ao repositório |
| Token no frontend | Nunca exponha um Personal Access Token em código frontend público — use apenas localmente ou via variável de ambiente em um backend |

---

## 📄 Licença

Projeto de uso pessoal e livre. Sinta-se à vontade para modificar, distribuir e usar como base para o seu próprio portfólio.
