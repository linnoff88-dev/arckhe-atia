# âš™ï¸ FEP - Front-End Specification

> **EspecificaÃ§Ã£o TÃ©cnica de Front-End do projeto FEP (Fundamentos e Engenharia de Prompt)**

---

## ðŸ“‹ Ãndice

1. [VisÃ£o Geral](#visÃ£o-geral)
2. [Arquitetura](#arquitetura)
3. [Stack TecnolÃ³gica](#stack-tecnolÃ³gica)
4. [Estrutura de Arquivos](#estrutura-de-arquivos)
5. [Componentes e MÃ³dulos](#componentes-e-mÃ³dulos)
6. [Sistema de Dados](#sistema-de-dados)
7. [Interatividade e JavaScript](#interatividade-e-javascript)
8. [Responsividade e Layout](#responsividade-e-layout)
9. [Performance](#performance)
10. [SEO e Meta Tags](#seo-e-meta-tags)
11. [Acessibilidade](#acessibilidade)
12. [Build e Deploy](#build-e-deploy)
13. [PrÃ³ximos Passos](#prÃ³ximos-passos)

---

## ðŸŽ¯ VisÃ£o Geral

### PropÃ³sito

O FEP (Fundamentos e Engenharia de Prompt) Ã© uma plataforma educacional estÃ¡tica que oferece um curso completo e gratuito de Engenharia de Prompt, estruturado em trÃªs nÃ­veis de aprendizado.

### Tipo de AplicaÃ§Ã£o

**Static Website / SPA Hybrid**
- PÃ¡ginas HTML estÃ¡ticas com conteÃºdo dinÃ¢mico carregado via JavaScript
- Sem backend (conteÃºdo em arquivos Markdown e JavaScript)
- RenderizaÃ§Ã£o client-side

### Tecnologia Principal

**Vanilla JavaScript + Tailwind CSS**
- Sem frameworks pesados (React, Vue, Angular)
- Performance otimizada
- Baixa complexidade de deployment

---

## ðŸ—ï¸ Arquitetura

### Modelo de Arquitetura

**JAMstack Simplificado**
- **J**avaScript: LÃ³gica e interatividade client-side
- **M**arkdown: ConteÃºdo dos mÃ³dulos
- **Static Files**: HTML, CSS, JS hospedados diretamente

### Fluxo de Dados

```
[Markdown Files] â†’ [Parser (remark/unified)] â†’ [JavaScript Data Objects]
                                                        â†“
                                            [RenderizaÃ§Ã£o DinÃ¢mica]
                                                        â†“
                                                   [DOM/HTML]
```

### PadrÃ£o de RenderizaÃ§Ã£o

1. **PÃ¡ginas EstÃ¡ticas**: `index.html`, `nivel-*.html`, `exercicios.html`, etc.
2. **ConteÃºdo DinÃ¢mico**: MÃ³dulos carregados de arquivos `.md` via JavaScript
3. **Modais**: ConteÃºdo renderizado dinamicamente em overlay
4. **PÃ¡ginas de Detalhes**: `topico-detalhes.html` com query params

---

## ðŸ› ï¸ Stack TecnolÃ³gica

### Core Technologies

| Tecnologia | VersÃ£o | Uso |
|------------|--------|-----|
| **HTML5** | - | Estrutura semÃ¢ntica |
| **CSS3** | - | Estilos customizados |
| **JavaScript (ES6+)** | - | LÃ³gica e interatividade |
| **Tailwind CSS** | Latest (CDN) | Utility-first styling |
| **Markdown** | - | ConteÃºdo dos mÃ³dulos |

### Libraries e DependÃªncias

#### Front-End

1. **Tailwind CSS**
   - **Source**: CDN (`https://cdn.tailwindcss.com`)
   - **Purpose**: Utility classes para estilizaÃ§Ã£o rÃ¡pida
   - **Configuration**: Via `tailwind.config` inline (se necessÃ¡rio)

2. **Google Fonts - Inter**
   - **Source**: Google Fonts CDN
   - **Weights**: 400, 500, 600, 700
   - **Purpose**: Tipografia consistente

#### Markdown Processing

1. **Remark/Unified**
   - **Package**: `remark`, `remark-parse`, `remark-stringify`
   - **Purpose**: Parsing de Markdown para HTML
   - **Location**: `node_modules/` (dev dependencies)

2. **Markdown Tree Parser**
   - **Package**: `@kayvan/markdown-tree-parser`
   - **Purpose**: Estruturar conteÃºdo Markdown em Ã¡rvore navegÃ¡vel

#### Utilities

1. **Lodash** (opcional)
   - FunÃ§Ãµes utilitÃ¡rias
   - FP (Functional Programming) module

### Dev Dependencies

```json
{
  "devDependencies": {
    "remark": "^latest",
    "remark-parse": "^latest",
    "unified": "^latest",
    "@kayvan/markdown-tree-parser": "^latest"
  }
}
```

---

## ðŸ“ Estrutura de Arquivos

### DiretÃ³rio Root

```
FEP/
â”œâ”€â”€ index.html                  # Homepage principal
â”œâ”€â”€ nivel-iniciante.html        # PÃ¡gina do nÃ­vel Iniciante
â”œâ”€â”€ nivel-tecnico.html          # PÃ¡gina do nÃ­vel TÃ©cnico
â”œâ”€â”€ nivel-masterclass.html      # PÃ¡gina do nÃ­vel Masterclass
â”œâ”€â”€ exercicios.html             # PÃ¡gina de exercÃ­cios
â”œâ”€â”€ recursos.html               # PÃ¡gina de recursos adicionais
â”œâ”€â”€ 100-prompts.html            # Biblioteca de 100 prompts
â”œâ”€â”€ topico-detalhes.html        # Template para pÃ¡ginas de tÃ³pico
â”‚
â”œâ”€â”€ styles.css                  # Estilos customizados globais
â”œâ”€â”€ script.js                   # JavaScript global
â”œâ”€â”€ topicos-data.js             # Dados de todos os tÃ³picos
â”œâ”€â”€ topicos-modal.js            # LÃ³gica do modal de tÃ³picos
â”œâ”€â”€ prompts-data.js             # Dados dos prompts (100 prompts)
â”œâ”€â”€ prompts-app.js              # LÃ³gica da app de prompts
â”‚
â”œâ”€â”€ conteudo/                   # ConteÃºdo Markdown dos mÃ³dulos
â”‚   â”œâ”€â”€ modulo1-fundamentos-llms.md
â”‚   â”œâ”€â”€ modulo2-tecnicas-fundamentais.md
â”‚   â”œâ”€â”€ modulo3-tecnicas-avancadas.md
â”‚   â”œâ”€â”€ ...
â”‚   â””â”€â”€ modulo8-etica-seguranca.md
â”‚
â”œâ”€â”€ docs/                       # DocumentaÃ§Ã£o do projeto
â”‚   â”œâ”€â”€ prd.md
â”‚   â”œâ”€â”€ architecture.md
â”‚   â”œâ”€â”€ style-guide.md
â”‚   â””â”€â”€ frontend-specification.md
â”‚
â”œâ”€â”€ .bmad-core/                 # ConfiguraÃ§Ã£o BMad
â”œâ”€â”€ node_modules/               # DependÃªncias npm
â”œâ”€â”€ package.json                # ConfiguraÃ§Ã£o npm
â””â”€â”€ README.md                   # DocumentaÃ§Ã£o principal
```

### Arquivos HTML Principais

| Arquivo | PropÃ³sito |
|---------|-----------|
| `index.html` | Landing page com hero, cards de nÃ­veis, sobre |
| `nivel-iniciante.html` | MÃ³dulos 1-2 (Iniciante) |
| `nivel-tecnico.html` | MÃ³dulos 3-5 (TÃ©cnico) |
| `nivel-masterclass.html` | MÃ³dulos 6-8 (Masterclass) |
| `topico-detalhes.html` | Template para pÃ¡ginas individuais de tÃ³pico |
| `exercicios.html` | Lista de exercÃ­cios prÃ¡ticos |
| `recursos.html` | Recursos adicionais (ferramentas, links) |
| `100-prompts.html` | Biblioteca de prompts com filtros |

### Arquivos JavaScript

| Arquivo | PropÃ³sito | DependÃªncias |
|---------|-----------|--------------|
| `script.js` | JavaScript global (nav, animaÃ§Ãµes, progress tracking) | - |
| `topicos-data.js` | Objeto com dados de todos os tÃ³picos | - |
| `topicos-modal.js` | LÃ³gica para abrir/fechar modais e renderizar Markdown | `topicos-data.js` |
| `prompts-app.js` | LÃ³gica da app de 100 prompts (filtros, busca, favoritos) | `prompts-data.js` |
| `prompts-data.js` | Array de objetos com os 100 prompts | - |

### Arquivos Python (Scripts Auxiliares)

| Arquivo | PropÃ³sito |
|---------|-----------|
| `add-topic-buttons.py` | Adiciona botÃµes Modal/PÃ¡gina aos tÃ³picos |
| `list-modules-topics.py` | Lista mÃ³dulos e tÃ³picos para debug |
| `extract-content-to-md.py` | Extrai conteÃºdo para Markdown |

---

## ðŸ§© Componentes e MÃ³dulos

### 1. Navigation Component

**Arquivo**: Inline em cada HTML

**Estrutura**:
```html
<nav class="sticky top-0 z-50 bg-white shadow-sm">
  <div class="container mx-auto px-4 py-4">
    <!-- Logo -->
    <!-- Desktop Menu -->
    <!-- Mobile Menu Button -->
    <!-- Mobile Menu (hidden) -->
  </div>
</nav>
```

**Funcionalidades**:
- Menu desktop com dropdown (hover)
- Menu mobile com toggle (click)
- Sticky positioning
- Links ativos

**JavaScript**:
- `script.js`: Toggle mobile menu
- Event listener para fechar menu ao clicar fora

---

### 2. Hero Section

**Arquivo**: `index.html`

**Estrutura**:
```html
<section class="bg-gradient-to-br from-blue-600 via-blue-700 to-purple-700">
  <h1>TÃ­tulo Principal</h1>
  <p>SubtÃ­tulo</p>
  <a href="#niveis" class="cta-button">CTA</a>
</section>
```

**CaracterÃ­sticas**:
- Gradiente de fundo
- Texto centralizado
- CTA com scroll suave

---

### 3. Level Cards

**Arquivo**: `index.html`

**Componente ReusÃ¡vel**: 3 instÃ¢ncias (Iniciante, TÃ©cnico, Masterclass)

**Estrutura**:
```html
<div class="level-card bg-gradient-to-br from-[color]-50 to-white">
  <div class="text-6xl">[Emoji]</div>
  <h3>[TÃ­tulo]</h3>
  <div class="badge-[nivel]">[Horas]</div>
  <p>[DescriÃ§Ã£o]</p>
  <ul>[TÃ³picos]</ul>
  <a href="nivel-[nome].html" class="btn-[nivel]">CTA</a>
</div>
```

**Estados**:
- Default
- Hover (elevaÃ§Ã£o + sombra)
- Focus (outline)

---

### 4. Module Cards

**Arquivo**: `nivel-*.html`

**RenderizaÃ§Ã£o**: DinÃ¢mica via JavaScript

**Estrutura**:
```html
<div class="module-card border-2 border-[nivel]-200">
  <span class="badge-[nivel]">[NÃ­vel]</span>
  <h3>[TÃ­tulo do MÃ³dulo]</h3>
  <p>[DescriÃ§Ã£o breve]</p>

  <!-- Lista de tÃ³picos -->
  <ul id="modulo-N-topicos">
    <li class="topic-item">
      <strong>[TÃ³pico]</strong>
      <div class="topic-buttons">
        <button class="btn-modal">ðŸ“– Ver em Modal</button>
        <a href="topico-detalhes.html?id=X" class="btn-page">ðŸ“„ Abrir PÃ¡gina</a>
      </div>
      <div class="topic-explanation hidden">[ExplicaÃ§Ã£o]</div>
    </li>
  </ul>

  <!-- BotÃ£o expandir (se > 5 tÃ³picos) -->
  <button class="expand-topics">Ver todos os tÃ³picos (N) â–¼</button>
</div>
```

**Funcionalidades**:
1. **BotÃ£o Modal**: Abre conteÃºdo em modal overlay
2. **BotÃ£o PÃ¡gina**: Navega para pÃ¡gina dedicada
3. **Expand/Collapse**: Mostra/oculta tÃ³picos extras
4. **ExplicaÃ§Ã£o Toggle**: Toggle inline de explicaÃ§Ã£o breve

---

### 5. Modal Component

**Arquivo**: `topicos-modal.js`

**Estrutura**:
```html
<div id="modal" class="fixed inset-0 bg-black bg-opacity-50 hidden">
  <div class="modal-container bg-white rounded-lg max-w-4xl">
    <div class="modal-header">
      <h2 id="modalTitulo">[TÃ­tulo]</h2>
      <button id="closeModal">Ã—</button>
    </div>
    <div id="modalConteudoCompleto" class="modal-body">
      <!-- ConteÃºdo Markdown renderizado -->
    </div>
  </div>
</div>
```

**Funcionalidades**:
- Abrir modal via botÃ£o "ðŸ“– Ver em Modal"
- Fechar via:
  - BotÃ£o Ã— (close)
  - Clique fora do modal (overlay)
  - Tecla ESC
- Scroll interno
- RenderizaÃ§Ã£o de Markdown â†’ HTML

**JavaScript**:
```javascript
function abrirModalTopico(topicoId) {
  const topico = topicosData[topicoId];
  renderMarkdown(topico.conteudo);
  modal.classList.remove('hidden');
}
```

---

### 6. Topic Details Page

**Arquivo**: `topico-detalhes.html`

**URL Pattern**: `topico-detalhes.html?id=modulo1-fundamentos-llms`

**Funcionalidades**:
- Query param `id` identifica o tÃ³pico
- JavaScript carrega dados de `topicos-data.js`
- Breadcrumb dinÃ¢mico
- RenderizaÃ§Ã£o de Markdown
- BotÃµes de navegaÃ§Ã£o (anterior/prÃ³ximo)

---

### 7. Prompts Library (100 Prompts)

**Arquivo**: `100-prompts.html` + `prompts-app.js`

**Estrutura**:
```html
<div id="prompts-app">
  <!-- Filtros por categoria -->
  <div class="category-filters">
    <button class="category-filter" data-category="all">Todos</button>
    <button data-category="criativo">Criativo</button>
    <!-- ... -->
  </div>

  <!-- Busca -->
  <input type="text" id="search-prompts" placeholder="Buscar prompts...">

  <!-- Grid de prompts -->
  <div id="prompts-grid" class="grid grid-cols-1 md:grid-cols-2 gap-6">
    <!-- Cards de prompts renderizados dinamicamente -->
  </div>
</div>
```

**Funcionalidades**:
1. **Filtros**: Por categoria (Criativo, TÃ©cnico, AnÃ¡lise, etc.)
2. **Busca**: Texto livre nos tÃ­tulos e conteÃºdo
3. **Favoritos**: LocalStorage para salvar favoritos
4. **Copy to Clipboard**: Copiar prompt com um clique

**Dados**:
```javascript
// prompts-data.js
const promptsData = [
  {
    id: 1,
    categoria: "criativo",
    titulo: "Gerador de HistÃ³rias",
    prompt: "Crie uma histÃ³ria sobre...",
    tags: ["storytelling", "criatividade"]
  },
  // ...
];
```

---

### 8. Breadcrumbs

**Arquivo**: Inline em pÃ¡ginas de detalhe

**Estrutura**:
```html
<nav class="breadcrumb">
  <a href="index.html">InÃ­cio</a>
  <span>/</span>
  <a href="nivel-iniciante.html">Iniciante</a>
  <span>/</span>
  <span>Fundamentos de LLMs</span>
</nav>
```

**GeraÃ§Ã£o DinÃ¢mica**: Via JavaScript baseado na pÃ¡gina atual

---

### 9. Progress Indicator

**Arquivo**: `script.js`

**Funcionalidades**:
- Rastreia mÃ³dulos visitados (LocalStorage)
- Atualiza barra de progresso
- Marca mÃ³dulos como "visitados" com checkmark

**Estrutura**:
```html
<div class="progress-bar" data-total="8">
  <div class="progress-fill" style="width: 0%"></div>
</div>
<p>Progresso: <span id="progress-text">0/8</span> mÃ³dulos</p>
```

**JavaScript**:
```javascript
// Salvar progresso
function trackModuleVisit(moduleId) {
  const visited = JSON.parse(localStorage.getItem('visitedModules') || '[]');
  visited.push(moduleId);
  localStorage.setItem('visitedModules', JSON.stringify(visited));
  updateProgressIndicators();
}
```

---

### 10. Footer

**Arquivo**: Inline em cada HTML

**Estrutura**:
```html
<footer class="bg-gray-900 text-white py-12">
  <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
    <div><!-- Sobre --></div>
    <div><!-- Links RÃ¡pidos --></div>
    <div><!-- Comunidade --></div>
  </div>
  <div class="border-t pt-8 text-center">
    <p>&copy; 2025 FEP</p>
  </div>
</footer>
```

---

## ðŸ’¾ Sistema de Dados

### Formato de Dados

#### 1. TÃ³picos (MÃ³dulos)

**Arquivo**: `topicos-data.js`

**Estrutura**:
```javascript
const topicosData = {
  "modulo1-fundamentos-llms": {
    id: "modulo1-fundamentos-llms",
    titulo: "Fundamentos de LLMs",
    nivel: "iniciante",
    modulo: 1,
    descricao: "DescriÃ§Ã£o breve do mÃ³dulo",
    duracao: "4-5 horas",
    topicos: [
      {
        nome: "O que sÃ£o LLMs",
        explicacao: "Breve explicaÃ§Ã£o inline",
        conteudo: "# O que sÃ£o LLMs\n\n[ConteÃºdo Markdown completo]"
      },
      // ...
    ]
  },
  // ...
};
```

**Fonte de Dados**: ExtraÃ­do de arquivos Markdown em `conteudo/`

**Parsing**: Scripts Python processam `.md` â†’ `.js`

---

#### 2. Prompts (100 Prompts)

**Arquivo**: `prompts-data.js`

**Estrutura**:
```javascript
const promptsData = [
  {
    id: 1,
    categoria: "criativo",
    titulo: "Gerador de HistÃ³rias Interativas",
    descricao: "Cria narrativas interativas com escolhas",
    prompt: `VocÃª Ã© um contador de histÃ³rias interativo...`,
    tags: ["storytelling", "interativo", "criatividade"],
    dificuldade: "intermediÃ¡rio"
  },
  // ...
];
```

**Categorias**:
- Criativo
- TÃ©cnico
- AnÃ¡lise
- Educacional
- Produtividade
- CÃ³digo

---

### LocalStorage

**Chaves Utilizadas**:

| Chave | Tipo | ConteÃºdo |
|-------|------|----------|
| `visitedModules` | Array | IDs dos mÃ³dulos visitados |
| `favoritePrompts` | Array | IDs dos prompts favoritados |
| `darkMode` | Boolean | PreferÃªncia de dark mode (futuro) |

**Exemplo**:
```javascript
localStorage.setItem('visitedModules', JSON.stringify(['modulo1', 'modulo2']));
```

---

## ðŸŽ›ï¸ Interatividade e JavaScript

### Script Global (`script.js`)

#### Funcionalidades Implementadas

1. **Mobile Menu Toggle**
   ```javascript
   menuButton.addEventListener('click', () => {
     mobileMenu.classList.toggle('hidden');
   });
   ```

2. **Smooth Scroll**
   - Links Ã¢ncora (`href="#section"`) scrollam suavemente
   - `scroll-behavior: smooth` no CSS

3. **Intersection Observer (Scroll Animations)**
   ```javascript
   const observer = new IntersectionObserver((entries) => {
     entries.forEach(entry => {
       if (entry.isIntersecting) {
         entry.target.classList.add('fade-in');
       }
     });
   });

   document.querySelectorAll('.animate-on-scroll').forEach(el => {
     observer.observe(el);
   });
   ```

4. **Module Progress Tracking**
   - Salva em LocalStorage
   - Atualiza barra de progresso
   - Marca cards como visitados

5. **Keyboard Navigation**
   - ESC: Fecha menu mobile e modais
   - Tab: NavegaÃ§Ã£o por foco

6. **External Links**
   - Adiciona `target="_blank"` e `rel="noopener"`
   - Ãcone de link externo (â†—)

7. **Lazy Load Images**
   - Intersection Observer para `img[data-src]`
   - Fallback para navegadores antigos

---

### Topicos Modal (`topicos-modal.js`)

#### Funcionalidades

1. **Abrir Modal**
   ```javascript
   function abrirModalTopico(topicoId) {
     const topico = topicosData[topicoId];
     modalTitulo.textContent = topico.titulo;
     modalConteudo.innerHTML = renderMarkdown(topico.conteudo);
     modal.classList.remove('hidden');
   }
   ```

2. **Fechar Modal**
   - BotÃ£o Ã—
   - Clique no overlay
   - Tecla ESC

3. **Renderizar Markdown**
   - OpÃ§Ã£o 1: Library (marked.js, remarkable.js)
   - OpÃ§Ã£o 2: PrÃ©-processado em HTML

4. **Toggle ExplicaÃ§Ãµes**
   ```javascript
   topicButton.addEventListener('click', () => {
     explanation.classList.toggle('hidden');
   });
   ```

---

### Prompts App (`prompts-app.js`)

#### Funcionalidades

1. **Filtrar por Categoria**
   ```javascript
   function filterByCategory(category) {
     const filtered = category === 'all'
       ? promptsData
       : promptsData.filter(p => p.categoria === category);
     renderPrompts(filtered);
   }
   ```

2. **Busca em Tempo Real**
   ```javascript
   searchInput.addEventListener('input', (e) => {
     const query = e.target.value.toLowerCase();
     const filtered = promptsData.filter(p =>
       p.titulo.toLowerCase().includes(query) ||
       p.prompt.toLowerCase().includes(query)
     );
     renderPrompts(filtered);
   });
   ```

3. **Copy to Clipboard**
   ```javascript
   function copyPrompt(promptText) {
     navigator.clipboard.writeText(promptText);
     showToast('Prompt copiado!');
   }
   ```

4. **Favoritos**
   ```javascript
   function toggleFavorite(promptId) {
     let favorites = JSON.parse(localStorage.getItem('favoritePrompts') || '[]');
     if (favorites.includes(promptId)) {
       favorites = favorites.filter(id => id !== promptId);
     } else {
       favorites.push(promptId);
     }
     localStorage.setItem('favoritePrompts', JSON.stringify(favorites));
   }
   ```

---

### Event Delegation

Para elementos renderizados dinamicamente:

```javascript
document.addEventListener('click', (e) => {
  // Modal buttons
  if (e.target.closest('.btn-modal')) {
    const topicoId = e.target.dataset.topicoId;
    abrirModalTopico(topicoId);
  }

  // Expand topics
  if (e.target.closest('.expand-topics')) {
    const targetId = e.target.dataset.target;
    toggleTopics(targetId);
  }
});
```

---

## ðŸ“± Responsividade e Layout

### Abordagem

**Mobile-First Design**
- Estilos base para mobile
- Media queries para telas maiores

### Breakpoints (Tailwind)

```css
/* sm: 640px */
@media (min-width: 640px) { }

/* md: 768px */
@media (min-width: 768px) { }

/* lg: 1024px */
@media (min-width: 1024px) { }

/* xl: 1280px */
@media (min-width: 1280px) { }
```

### Layout Grid

**Container**:
```html
<div class="container mx-auto px-4">
  <!-- ConteÃºdo -->
</div>
```

**Grid de Cards**:
```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
  <!-- Cards -->
</div>
```

### Componentes Responsivos

| Componente | Mobile | Desktop |
|------------|--------|---------|
| **Navigation** | Hamburger + Menu vertical | Menu horizontal + Dropdown |
| **Hero** | 1 coluna, texto menor | 1 coluna, texto grande |
| **Level Cards** | 1 coluna | 3 colunas |
| **Module Cards** | 1 coluna | 2-3 colunas (depende da pÃ¡gina) |
| **Stats Section** | 2 colunas | 4 colunas |
| **Footer** | 1 coluna | 3 colunas |

---

## ðŸš€ Performance

### OtimizaÃ§Ãµes Implementadas

1. **CSS**
   - Tailwind via CDN (produÃ§Ã£o deve usar build)
   - Custom CSS minificado
   - Critical CSS inline (futuro)

2. **JavaScript**
   - Vanilla JS (sem frameworks pesados)
   - Event delegation para elementos dinÃ¢micos
   - Debounce em busca (se necessÃ¡rio)

3. **Images**
   - Lazy loading nativo: `<img loading="lazy">`
   - Intersection Observer fallback
   - WebP format (se aplicÃ¡vel)

4. **Fonts**
   - Google Fonts com `display=swap`
   - Preconnect para faster loading

5. **Scroll Animations**
   - Apenas `transform` e `opacity` (GPU-accelerated)
   - Respeita `prefers-reduced-motion`

6. **LocalStorage**
   - Dados pequenos (IDs, nÃ£o conteÃºdo completo)
   - Evita re-fetch desnecessÃ¡rio

### MÃ©tricas Alvo

| MÃ©trica | Alvo | Ferramenta |
|---------|------|------------|
| **LCP** (Largest Contentful Paint) | < 2.5s | Lighthouse |
| **FID** (First Input Delay) | < 100ms | Lighthouse |
| **CLS** (Cumulative Layout Shift) | < 0.1 | Lighthouse |
| **TTI** (Time to Interactive) | < 3.8s | Lighthouse |

### Futuras OtimizaÃ§Ãµes

- [ ] Build do Tailwind (apenas classes usadas)
- [ ] Service Worker para cache
- [ ] Code splitting (lazy load de mÃ³dulos)
- [ ] PrÃ©-renderizaÃ§Ã£o de pÃ¡ginas crÃ­ticas
- [ ] Bundler (Webpack, Vite, Parcel)

---

## ðŸ” SEO e Meta Tags

### Meta Tags PadrÃ£o

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="FEP - Curso completo e gratuito de Engenharia de Prompt. Do zero ao especialista em 97-120 horas de conteÃºdo estruturado.">
  <title>FEP - Engenharia de Prompt | Do Zero ao Especialista</title>

  <!-- Open Graph -->
  <meta property="og:title" content="FEP - Engenharia de Prompt">
  <meta property="og:description" content="Curso completo e gratuito de Engenharia de Prompt">
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://[seu-dominio].com">
  <meta property="og:image" content="https://[seu-dominio].com/og-image.png">

  <!-- Twitter Card -->
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="FEP - Engenharia de Prompt">
  <meta name="twitter:description" content="Curso completo e gratuito de Engenharia de Prompt">
  <meta name="twitter:image" content="https://[seu-dominio].com/twitter-image.png">
</head>
```

### Structured Data (Schema.org)

**Course Schema**:
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Course",
  "name": "FEP - Fundamentos e Engenharia de Prompt",
  "description": "Curso completo de Engenharia de Prompt do zero ao avanÃ§ado",
  "provider": {
    "@type": "Organization",
    "name": "FEP",
    "sameAs": "https://github.com/linnoff88-dev/FEP"
  },
  "educationalLevel": "Beginner to Advanced",
  "coursePrerequisites": "Nenhum conhecimento prÃ©vio necessÃ¡rio",
  "hasCourseInstance": [
    {
      "@type": "CourseInstance",
      "courseMode": "online",
      "courseWorkload": "PT97H"
    }
  ]
}
</script>
```

### Sitemap

**Gerar sitemap.xml**:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://[dominio].com/</loc>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://[dominio].com/nivel-iniciante.html</loc>
    <priority>0.8</priority>
  </url>
  <!-- ... -->
</urlset>
```

### Robots.txt

```
User-agent: *
Allow: /

Sitemap: https://[dominio].com/sitemap.xml
```

---

## â™¿ Acessibilidade

### PadrÃ£o

**WCAG 2.1 Level AA**

### ImplementaÃ§Ãµes

1. **HTML SemÃ¢ntico**
   ```html
   <nav>, <main>, <article>, <section>, <footer>
   ```

2. **ARIA Labels**
   ```html
   <button aria-label="Abrir menu">â˜°</button>
   ```

3. **Keyboard Navigation**
   - Tab: NavegaÃ§Ã£o sequencial
   - Enter/Space: Ativar botÃµes
   - ESC: Fechar modais/menu

4. **Focus Management**
   ```css
   *:focus-visible {
     outline: 2px solid #3B82F6;
     outline-offset: 2px;
   }
   ```

5. **Skip to Main**
   ```html
   <a href="#main" class="skip-to-main">Pular para conteÃºdo</a>
   ```

6. **Alt Text**
   - Todas as imagens possuem `alt` descritivo
   - Decorativas: `alt=""`

7. **Color Contrast**
   - Texto: MÃ­nimo 4.5:1
   - Verificado com ferramentas WCAG

8. **Reduced Motion**
   ```css
   @media (prefers-reduced-motion: reduce) {
     * { animation-duration: 0.01ms !important; }
   }
   ```

### Testes

- **Ferramentas**: axe DevTools, WAVE, Lighthouse
- **Navegadores**: Teclado, Screen readers (NVDA, JAWS)

---

## ðŸ”§ Build e Deploy

### Ambiente de Desenvolvimento

**Sem build process** (atualmente)
- Serve arquivos estÃ¡ticos diretamente
- Edita HTML/CSS/JS manualmente

**Local Server**:
```bash
# OpÃ§Ã£o 1: Python
python -m http.server 8000

# OpÃ§Ã£o 2: Node.js (http-server)
npx http-server

# OpÃ§Ã£o 3: VS Code Live Server
```

### Build Process (Recomendado para ProduÃ§Ã£o)

**Etapas sugeridas**:

1. **Minificar CSS**
   ```bash
   npx tailwindcss -i styles.css -o dist/styles.min.css --minify
   ```

2. **Minificar JS**
   ```bash
   npx terser script.js -o dist/script.min.js
   ```

3. **Otimizar Imagens**
   - Usar ImageOptim, Squoosh, etc.

4. **Gerar Sitemap**
   - Script automatizado

### Deploy

**Plataformas Recomendadas**:

1. **GitHub Pages**
   - Free, simples
   - Commit â†’ Deploy automÃ¡tico
   - URL: `username.github.io/FEP`

2. **Netlify**
   - CI/CD integrado
   - SSL gratuito
   - DomÃ­nio customizado

3. **Vercel**
   - Deploy instantÃ¢neo
   - Edge network
   - Serverless functions (se necessÃ¡rio no futuro)

4. **Cloudflare Pages**
   - CDN global
   - Performance otimizada

**GitHub Pages Deploy**:
```bash
# 1. Push para branch main
git add .
git commit -m "Deploy"
git push origin main

# 2. Habilitar GitHub Pages
# Settings â†’ Pages â†’ Source: main branch â†’ /root
```

### CI/CD Pipeline (Opcional)

**GitHub Actions**:
```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2

      - name: Build
        run: |
          npm install
          npm run build

      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

---

## ðŸ”® PrÃ³ximos Passos

### Curto Prazo

- [ ] **Build Process**: Implementar Tailwind build (apenas classes usadas)
- [ ] **Markdown Rendering**: Integrar library de Markdown (marked.js)
- [ ] **Dark Mode**: Toggle entre light/dark mode
- [ ] **Service Worker**: Cache para offline-first
- [ ] **Analytics**: Integrar Google Analytics ou Plausible

### MÃ©dio Prazo

- [ ] **Search**: Busca global por mÃ³dulos/tÃ³picos
- [ ] **Certificates**: Gerar certificados de conclusÃ£o
- [ ] **Progress Dashboard**: PÃ¡gina dedicada ao progresso do usuÃ¡rio
- [ ] **Exercises**: Sistema interativo de exercÃ­cios com validaÃ§Ã£o
- [ ] **Comments**: Sistema de comentÃ¡rios (Disqus ou similar)

### Longo Prazo

- [ ] **Backend**: API para autenticaÃ§Ã£o, progresso, certificados
- [ ] **CMS**: Painel admin para editar conteÃºdo sem tocar cÃ³digo
- [ ] **Mobile App**: PWA ou React Native
- [ ] **AI Tutor**: Chatbot integrado para tirar dÃºvidas
- [ ] **Community**: FÃ³rum ou Discord integrado

---

## ðŸ“š ReferÃªncias TÃ©cnicas

### DocumentaÃ§Ã£o

- **Tailwind CSS**: https://tailwindcss.com/docs
- **MDN Web Docs**: https://developer.mozilla.org
- **Web Accessibility**: https://www.w3.org/WAI/WCAG21/quickref/
- **Schema.org**: https://schema.org/Course

### Tools

- **Lighthouse**: Performance audit
- **axe DevTools**: Acessibilidade
- **Can I Use**: Compatibilidade de navegadores

---

## ðŸ“ Changelog

| VersÃ£o | Data | AlteraÃ§Ãµes |
|--------|------|------------|
| 1.0 | 2025-11-04 | VersÃ£o inicial da especificaÃ§Ã£o |

---

**Ãšltima atualizaÃ§Ã£o**: 2025-11-04
**VersÃ£o**: 1.0
**Autor**: FEP Team
**Revisores**: Sally (UX Expert)
