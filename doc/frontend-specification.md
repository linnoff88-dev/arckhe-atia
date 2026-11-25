ï»¿# ê¢Å¡â¢ê¯Â¸Â FEP - Front-End Specification

> **EspecificaêÂ§êÂ£o TêÂ©cnica de Front-End do projeto FEP (Fundamentos e Engenharia de Prompt)**

---

## ê°Å¸ââ¹ êÂndice

1. [VisêÂ£o Geral](#visêÂ£o-geral)
2. [Arquitetura](#arquitetura)
3. [Stack TecnolêÂ³gica](#stack-tecnolêÂ³gica)
4. [Estrutura de Arquivos](#estrutura-de-arquivos)
5. [Componentes e MêÂ³dulos](#componentes-e-mêÂ³dulos)
6. [Sistema de Dados](#sistema-de-dados)
7. [Interatividade e JavaScript](#interatividade-e-javascript)
8. [Responsividade e Layout](#responsividade-e-layout)
9. [Performance](#performance)
10. [SEO e Meta Tags](#seo-e-meta-tags)
11. [Acessibilidade](#acessibilidade)
12. [Build e Deploy](#build-e-deploy)
13. [PrêÂ³ximos Passos](#prêÂ³ximos-passos)

---

## ê°Å¸Å½Â¯ VisêÂ£o Geral

### PropêÂ³sito

O FEP (Fundamentos e Engenharia de Prompt) êÂ© uma plataforma educacional estêÂ¡tica que oferece um curso completo e gratuito de Engenharia de Prompt, estruturado em trêÂªs nêÂ­veis de aprendizado.

### Tipo de AplicaêÂ§êÂ£o

**Static Website / SPA Hybrid**
- PêÂ¡ginas HTML estêÂ¡ticas com conteêÂºdo dinêÂ¢mico carregado via JavaScript
- Sem backend (conteêÂºdo em arquivos Markdown e JavaScript)
- RenderizaêÂ§êÂ£o client-side

### Tecnologia Principal

**Vanilla JavaScript + Tailwind CSS**
- Sem frameworks pesados (React, Vue, Angular)
- Performance otimizada
- Baixa complexidade de deployment

---

## ê°Å¸Ââê¯Â¸Â Arquitetura

### Modelo de Arquitetura

**JAMstack Simplificado**
- **J**avaScript: LêÂ³gica e interatividade client-side
- **M**arkdown: ConteêÂºdo dos mêÂ³dulos
- **Static Files**: HTML, CSS, JS hospedados diretamente

### Fluxo de Dados

```
[Markdown Files] ê¢â â [Parser (remark/unified)] ê¢â â [JavaScript Data Objects]
                                                        ê¢â â
                                            [RenderizaêÂ§êÂ£o DinêÂ¢mica]
                                                        ê¢â â
                                                   [DOM/HTML]
```

### PadrêÂ£o de RenderizaêÂ§êÂ£o

1. **PêÂ¡ginas EstêÂ¡ticas**: `index.html`, `nivel-*.html`, `exercicios.html`, etc.
2. **ConteêÂºdo DinêÂ¢mico**: MêÂ³dulos carregados de arquivos `.md` via JavaScript
3. **Modais**: ConteêÂºdo renderizado dinamicamente em overlay
4. **PêÂ¡ginas de Detalhes**: `topico-detalhes.html` com query params

---

## ê°Å¸âºÂ ê¯Â¸Â Stack TecnolêÂ³gica

### Core Technologies

| Tecnologia | VersêÂ£o | Uso |
|------------|--------|-----|
| **HTML5** | - | Estrutura semêÂ¢ntica |
| **CSS3** | - | Estilos customizados |
| **JavaScript (ES6+)** | - | LêÂ³gica e interatividade |
| **Tailwind CSS** | Latest (CDN) | Utility-first styling |
| **Markdown** | - | ConteêÂºdo dos mêÂ³dulos |

### Libraries e DependêÂªncias

#### Front-End

1. **Tailwind CSS**
   - **Source**: CDN (`https://cdn.tailwindcss.com`)
   - **Purpose**: Utility classes para estilizaêÂ§êÂ£o rêÂ¡pida
   - **Configuration**: Via `tailwind.config` inline (se necessêÂ¡rio)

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
   - **Purpose**: Estruturar conteêÂºdo Markdown em êÂ¡rvore navegêÂ¡vel

#### Utilities

1. **Lodash** (opcional)
   - FunêÂ§êÂµes utilitêÂ¡rias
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

## ê°Å¸âÂ Estrutura de Arquivos

### DiretêÂ³rio Root

```
FEP/
ê¢âÅê¢ââ¬ê¢ââ¬ index.html                  # Homepage principal
ê¢âÅê¢ââ¬ê¢ââ¬ nivel-iniciante.html        # PêÂ¡gina do nêÂ­vel Iniciante
ê¢âÅê¢ââ¬ê¢ââ¬ nivel-tecnico.html          # PêÂ¡gina do nêÂ­vel TêÂ©cnico
ê¢âÅê¢ââ¬ê¢ââ¬ nivel-masterclass.html      # PêÂ¡gina do nêÂ­vel Masterclass
ê¢âÅê¢ââ¬ê¢ââ¬ exercicios.html             # PêÂ¡gina de exercêÂ­cios
ê¢âÅê¢ââ¬ê¢ââ¬ recursos.html               # PêÂ¡gina de recursos adicionais
ê¢âÅê¢ââ¬ê¢ââ¬ 100-prompts.html            # Biblioteca de 100 prompts
ê¢âÅê¢ââ¬ê¢ââ¬ topico-detalhes.html        # Template para pêÂ¡ginas de têÂ³pico
ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ styles.css                  # Estilos customizados globais
ê¢âÅê¢ââ¬ê¢ââ¬ script.js                   # JavaScript global
ê¢âÅê¢ââ¬ê¢ââ¬ topicos-data.js             # Dados de todos os têÂ³picos
ê¢âÅê¢ââ¬ê¢ââ¬ topicos-modal.js            # LêÂ³gica do modal de têÂ³picos
ê¢âÅê¢ââ¬ê¢ââ¬ prompts-data.js             # Dados dos prompts (100 prompts)
ê¢âÅê¢ââ¬ê¢ââ¬ prompts-app.js              # LêÂ³gica da app de prompts
ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ conteudo/                   # ConteêÂºdo Markdown dos mêÂ³dulos
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ modulo1-fundamentos-llms.md
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ modulo2-tecnicas-fundamentais.md
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ modulo3-tecnicas-avancadas.md
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ ...
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ modulo8-etica-seguranca.md
ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ docs/                       # DocumentaêÂ§êÂ£o do projeto
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ prd.md
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ architecture.md
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ style-guide.md
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ frontend-specification.md
ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ .bmad-core/                 # ConfiguraêÂ§êÂ£o BMad
ê¢âÅê¢ââ¬ê¢ââ¬ node_modules/               # DependêÂªncias npm
ê¢âÅê¢ââ¬ê¢ââ¬ package.json                # ConfiguraêÂ§êÂ£o npm
ê¢ââê¢ââ¬ê¢ââ¬ README.md                   # DocumentaêÂ§êÂ£o principal
```

### Arquivos HTML Principais

| Arquivo | PropêÂ³sito |
|---------|-----------|
| `index.html` | Landing page com hero, cards de nêÂ­veis, sobre |
| `nivel-iniciante.html` | MêÂ³dulos 1-2 (Iniciante) |
| `nivel-tecnico.html` | MêÂ³dulos 3-5 (TêÂ©cnico) |
| `nivel-masterclass.html` | MêÂ³dulos 6-8 (Masterclass) |
| `topico-detalhes.html` | Template para pêÂ¡ginas individuais de têÂ³pico |
| `exercicios.html` | Lista de exercêÂ­cios prêÂ¡ticos |
| `recursos.html` | Recursos adicionais (ferramentas, links) |
| `100-prompts.html` | Biblioteca de prompts com filtros |

### Arquivos JavaScript

| Arquivo | PropêÂ³sito | DependêÂªncias |
|---------|-----------|--------------|
| `script.js` | JavaScript global (nav, animaêÂ§êÂµes, progress tracking) | - |
| `topicos-data.js` | Objeto com dados de todos os têÂ³picos | - |
| `topicos-modal.js` | LêÂ³gica para abrir/fechar modais e renderizar Markdown | `topicos-data.js` |
| `prompts-app.js` | LêÂ³gica da app de 100 prompts (filtros, busca, favoritos) | `prompts-data.js` |
| `prompts-data.js` | Array de objetos com os 100 prompts | - |

### Arquivos Python (Scripts Auxiliares)

| Arquivo | PropêÂ³sito |
|---------|-----------|
| `add-topic-buttons.py` | Adiciona botêÂµes Modal/PêÂ¡gina aos têÂ³picos |
| `list-modules-topics.py` | Lista mêÂ³dulos e têÂ³picos para debug |
| `extract-content-to-md.py` | Extrai conteêÂºdo para Markdown |

---

## ê°Å¸Â§Â© Componentes e MêÂ³dulos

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
  <h1>TêÂ­tulo Principal</h1>
  <p>SubtêÂ­tulo</p>
  <a href="#niveis" class="cta-button">CTA</a>
</section>
```

**CaracterêÂ­sticas**:
- Gradiente de fundo
- Texto centralizado
- CTA com scroll suave

---

### 3. Level Cards

**Arquivo**: `index.html`

**Componente ReusêÂ¡vel**: 3 instêÂ¢ncias (Iniciante, TêÂ©cnico, Masterclass)

**Estrutura**:
```html
<div class="level-card bg-gradient-to-br from-[color]-50 to-white">
  <div class="text-6xl">[Emoji]</div>
  <h3>[TêÂ­tulo]</h3>
  <div class="badge-[nivel]">[Horas]</div>
  <p>[DescriêÂ§êÂ£o]</p>
  <ul>[TêÂ³picos]</ul>
  <a href="nivel-[nome].html" class="btn-[nivel]">CTA</a>
</div>
```

**Estados**:
- Default
- Hover (elevaêÂ§êÂ£o + sombra)
- Focus (outline)

---

### 4. Module Cards

**Arquivo**: `nivel-*.html`

**RenderizaêÂ§êÂ£o**: DinêÂ¢mica via JavaScript

**Estrutura**:
```html
<div class="module-card border-2 border-[nivel]-200">
  <span class="badge-[nivel]">[NêÂ­vel]</span>
  <h3>[TêÂ­tulo do MêÂ³dulo]</h3>
  <p>[DescriêÂ§êÂ£o breve]</p>

  <!-- Lista de têÂ³picos -->
  <ul id="modulo-N-topicos">
    <li class="topic-item">
      <strong>[TêÂ³pico]</strong>
      <div class="topic-buttons">
        <button class="btn-modal">ê°Å¸ââ Ver em Modal</button>
        <a href="topico-detalhes.html?id=X" class="btn-page">ê°Å¸ââ Abrir PêÂ¡gina</a>
      </div>
      <div class="topic-explanation hidden">[ExplicaêÂ§êÂ£o]</div>
    </li>
  </ul>

  <!-- BotêÂ£o expandir (se > 5 têÂ³picos) -->
  <button class="expand-topics">Ver todos os têÂ³picos (N) ê¢âÂ¼</button>
</div>
```

**Funcionalidades**:
1. **BotêÂ£o Modal**: Abre conteêÂºdo em modal overlay
2. **BotêÂ£o PêÂ¡gina**: Navega para pêÂ¡gina dedicada
3. **Expand/Collapse**: Mostra/oculta têÂ³picos extras
4. **ExplicaêÂ§êÂ£o Toggle**: Toggle inline de explicaêÂ§êÂ£o breve

---

### 5. Modal Component

**Arquivo**: `topicos-modal.js`

**Estrutura**:
```html
<div id="modal" class="fixed inset-0 bg-black bg-opacity-50 hidden">
  <div class="modal-container bg-white rounded-lg max-w-4xl">
    <div class="modal-header">
      <h2 id="modalTitulo">[TêÂ­tulo]</h2>
      <button id="closeModal">êâ</button>
    </div>
    <div id="modalConteudoCompleto" class="modal-body">
      <!-- ConteêÂºdo Markdown renderizado -->
    </div>
  </div>
</div>
```

**Funcionalidades**:
- Abrir modal via botêÂ£o "ê°Å¸ââ Ver em Modal"
- Fechar via:
  - BotêÂ£o êâ (close)
  - Clique fora do modal (overlay)
  - Tecla ESC
- Scroll interno
- RenderizaêÂ§êÂ£o de Markdown ê¢â â HTML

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
- Query param `id` identifica o têÂ³pico
- JavaScript carrega dados de `topicos-data.js`
- Breadcrumb dinêÂ¢mico
- RenderizaêÂ§êÂ£o de Markdown
- BotêÂµes de navegaêÂ§êÂ£o (anterior/prêÂ³ximo)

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
1. **Filtros**: Por categoria (Criativo, TêÂ©cnico, AnêÂ¡lise, etc.)
2. **Busca**: Texto livre nos têÂ­tulos e conteêÂºdo
3. **Favoritos**: LocalStorage para salvar favoritos
4. **Copy to Clipboard**: Copiar prompt com um clique

**Dados**:
```javascript
// prompts-data.js
const promptsData = [
  {
    id: 1,
    categoria: "criativo",
    titulo: "Gerador de HistêÂ³rias",
    prompt: "Crie uma histêÂ³ria sobre...",
    tags: ["storytelling", "criatividade"]
  },
  // ...
];
```

---

### 8. Breadcrumbs

**Arquivo**: Inline em pêÂ¡ginas de detalhe

**Estrutura**:
```html
<nav class="breadcrumb">
  <a href="index.html">InêÂ­cio</a>
  <span>/</span>
  <a href="nivel-iniciante.html">Iniciante</a>
  <span>/</span>
  <span>Fundamentos de LLMs</span>
</nav>
```

**GeraêÂ§êÂ£o DinêÂ¢mica**: Via JavaScript baseado na pêÂ¡gina atual

---

### 9. Progress Indicator

**Arquivo**: `script.js`

**Funcionalidades**:
- Rastreia mêÂ³dulos visitados (LocalStorage)
- Atualiza barra de progresso
- Marca mêÂ³dulos como "visitados" com checkmark

**Estrutura**:
```html
<div class="progress-bar" data-total="8">
  <div class="progress-fill" style="width: 0%"></div>
</div>
<p>Progresso: <span id="progress-text">0/8</span> mêÂ³dulos</p>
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
    <div><!-- Links RêÂ¡pidos --></div>
    <div><!-- Comunidade --></div>
  </div>
  <div class="border-t pt-8 text-center">
    <p>&copy; 2025 FEP</p>
  </div>
</footer>
```

---

## ê°Å¸âÂ¾ Sistema de Dados

### Formato de Dados

#### 1. TêÂ³picos (MêÂ³dulos)

**Arquivo**: `topicos-data.js`

**Estrutura**:
```javascript
const topicosData = {
  "modulo1-fundamentos-llms": {
    id: "modulo1-fundamentos-llms",
    titulo: "Fundamentos de LLMs",
    nivel: "iniciante",
    modulo: 1,
    descricao: "DescriêÂ§êÂ£o breve do mêÂ³dulo",
    duracao: "4-5 horas",
    topicos: [
      {
        nome: "O que sêÂ£o LLMs",
        explicacao: "Breve explicaêÂ§êÂ£o inline",
        conteudo: "# O que sêÂ£o LLMs\n\n[ConteêÂºdo Markdown completo]"
      },
      // ...
    ]
  },
  // ...
};
```

**Fonte de Dados**: ExtraêÂ­do de arquivos Markdown em `conteudo/`

**Parsing**: Scripts Python processam `.md` ê¢â â `.js`

---

#### 2. Prompts (100 Prompts)

**Arquivo**: `prompts-data.js`

**Estrutura**:
```javascript
const promptsData = [
  {
    id: 1,
    categoria: "criativo",
    titulo: "Gerador de HistêÂ³rias Interativas",
    descricao: "Cria narrativas interativas com escolhas",
    prompt: `VocêÂª êÂ© um contador de histêÂ³rias interativo...`,
    tags: ["storytelling", "interativo", "criatividade"],
    dificuldade: "intermediêÂ¡rio"
  },
  // ...
];
```

**Categorias**:
- Criativo
- TêÂ©cnico
- AnêÂ¡lise
- Educacional
- Produtividade
- CêÂ³digo

---

### LocalStorage

**Chaves Utilizadas**:

| Chave | Tipo | ConteêÂºdo |
|-------|------|----------|
| `visitedModules` | Array | IDs dos mêÂ³dulos visitados |
| `favoritePrompts` | Array | IDs dos prompts favoritados |
| `darkMode` | Boolean | PreferêÂªncia de dark mode (futuro) |

**Exemplo**:
```javascript
localStorage.setItem('visitedModules', JSON.stringify(['modulo1', 'modulo2']));
```

---

## ê°Å¸Å½âºê¯Â¸Â Interatividade e JavaScript

### Script Global (`script.js`)

#### Funcionalidades Implementadas

1. **Mobile Menu Toggle**
   ```javascript
   menuButton.addEventListener('click', () => {
     mobileMenu.classList.toggle('hidden');
   });
   ```

2. **Smooth Scroll**
   - Links êÂ¢ncora (`href="#section"`) scrollam suavemente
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
   - Tab: NavegaêÂ§êÂ£o por foco

6. **External Links**
   - Adiciona `target="_blank"` e `rel="noopener"`
   - êÂcone de link externo (ê¢â â)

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
   - BotêÂ£o êâ
   - Clique no overlay
   - Tecla ESC

3. **Renderizar Markdown**
   - OpêÂ§êÂ£o 1: Library (marked.js, remarkable.js)
   - OpêÂ§êÂ£o 2: PrêÂ©-processado em HTML

4. **Toggle ExplicaêÂ§êÂµes**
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

## ê°Å¸âÂ± Responsividade e Layout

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
  <!-- ConteêÂºdo -->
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
| **Module Cards** | 1 coluna | 2-3 colunas (depende da pêÂ¡gina) |
| **Stats Section** | 2 colunas | 4 colunas |
| **Footer** | 1 coluna | 3 colunas |

---

## ê°Å¸Å¡â¬ Performance

### OtimizaêÂ§êÂµes Implementadas

1. **CSS**
   - Tailwind via CDN (produêÂ§êÂ£o deve usar build)
   - Custom CSS minificado
   - Critical CSS inline (futuro)

2. **JavaScript**
   - Vanilla JS (sem frameworks pesados)
   - Event delegation para elementos dinêÂ¢micos
   - Debounce em busca (se necessêÂ¡rio)

3. **Images**
   - Lazy loading nativo: `<img loading="lazy">`
   - Intersection Observer fallback
   - WebP format (se aplicêÂ¡vel)

4. **Fonts**
   - Google Fonts com `display=swap`
   - Preconnect para faster loading

5. **Scroll Animations**
   - Apenas `transform` e `opacity` (GPU-accelerated)
   - Respeita `prefers-reduced-motion`

6. **LocalStorage**
   - Dados pequenos (IDs, nêÂ£o conteêÂºdo completo)
   - Evita re-fetch desnecessêÂ¡rio

### MêÂ©tricas Alvo

| MêÂ©trica | Alvo | Ferramenta |
|---------|------|------------|
| **LCP** (Largest Contentful Paint) | < 2.5s | Lighthouse |
| **FID** (First Input Delay) | < 100ms | Lighthouse |
| **CLS** (Cumulative Layout Shift) | < 0.1 | Lighthouse |
| **TTI** (Time to Interactive) | < 3.8s | Lighthouse |

### Futuras OtimizaêÂ§êÂµes

- [ ] Build do Tailwind (apenas classes usadas)
- [ ] Service Worker para cache
- [ ] Code splitting (lazy load de mêÂ³dulos)
- [ ] PrêÂ©-renderizaêÂ§êÂ£o de pêÂ¡ginas crêÂ­ticas
- [ ] Bundler (Webpack, Vite, Parcel)

---

## ê°Å¸âÂ SEO e Meta Tags

### Meta Tags PadrêÂ£o

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="FEP - Curso completo e gratuito de Engenharia de Prompt. Do zero ao especialista em 97-120 horas de conteêÂºdo estruturado.">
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
  "description": "Curso completo de Engenharia de Prompt do zero ao avanêÂ§ado",
  "provider": {
    "@type": "Organization",
    "name": "FEP",
    "sameAs": "https://github.com/linnoff88-dev/FEP"
  },
  "educationalLevel": "Beginner to Advanced",
  "coursePrerequisites": "Nenhum conhecimento prêÂ©vio necessêÂ¡rio",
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

## ê¢â¢Â¿ Acessibilidade

### PadrêÂ£o

**WCAG 2.1 Level AA**

### ImplementaêÂ§êÂµes

1. **HTML SemêÂ¢ntico**
   ```html
   <nav>, <main>, <article>, <section>, <footer>
   ```

2. **ARIA Labels**
   ```html
   <button aria-label="Abrir menu">ê¢ËÂ°</button>
   ```

3. **Keyboard Navigation**
   - Tab: NavegaêÂ§êÂ£o sequencial
   - Enter/Space: Ativar botêÂµes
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
   <a href="#main" class="skip-to-main">Pular para conteêÂºdo</a>
   ```

6. **Alt Text**
   - Todas as imagens possuem `alt` descritivo
   - Decorativas: `alt=""`

7. **Color Contrast**
   - Texto: MêÂ­nimo 4.5:1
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

## ê°Å¸âÂ§ Build e Deploy

### Ambiente de Desenvolvimento

**Sem build process** (atualmente)
- Serve arquivos estêÂ¡ticos diretamente
- Edita HTML/CSS/JS manualmente

**Local Server**:
```bash
# OpêÂ§êÂ£o 1: Python
python -m http.server 8000

# OpêÂ§êÂ£o 2: Node.js (http-server)
npx http-server

# OpêÂ§êÂ£o 3: VS Code Live Server
```

### Build Process (Recomendado para ProduêÂ§êÂ£o)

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
   - Commit ê¢â â Deploy automêÂ¡tico
   - URL: `username.github.io/FEP`

2. **Netlify**
   - CI/CD integrado
   - SSL gratuito
   - DomêÂ­nio customizado

3. **Vercel**
   - Deploy instantêÂ¢neo
   - Edge network
   - Serverless functions (se necessêÂ¡rio no futuro)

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
# Settings ê¢â â Pages ê¢â â Source: main branch ê¢â â /root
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

## ê°Å¸âÂ® PrêÂ³ximos Passos

### Curto Prazo

- [ ] **Build Process**: Implementar Tailwind build (apenas classes usadas)
- [ ] **Markdown Rendering**: Integrar library de Markdown (marked.js)
- [ ] **Dark Mode**: Toggle entre light/dark mode
- [ ] **Service Worker**: Cache para offline-first
- [ ] **Analytics**: Integrar Google Analytics ou Plausible

### MêÂ©dio Prazo

- [ ] **Search**: Busca global por mêÂ³dulos/têÂ³picos
- [ ] **Certificates**: Gerar certificados de conclusêÂ£o
- [ ] **Progress Dashboard**: PêÂ¡gina dedicada ao progresso do usuêÂ¡rio
- [ ] **Exercises**: Sistema interativo de exercêÂ­cios com validaêÂ§êÂ£o
- [ ] **Comments**: Sistema de comentêÂ¡rios (Disqus ou similar)

### Longo Prazo

- [ ] **Backend**: API para autenticaêÂ§êÂ£o, progresso, certificados
- [ ] **CMS**: Painel admin para editar conteêÂºdo sem tocar cêÂ³digo
- [ ] **Mobile App**: PWA ou React Native
- [ ] **AI Tutor**: Chatbot integrado para tirar dêÂºvidas
- [ ] **Community**: FêÂ³rum ou Discord integrado

---

## ê°Å¸âÅ¡ ReferêÂªncias TêÂ©cnicas

### DocumentaêÂ§êÂ£o

- **Tailwind CSS**: https://tailwindcss.com/docs
- **MDN Web Docs**: https://developer.mozilla.org
- **Web Accessibility**: https://www.w3.org/WAI/WCAG21/quickref/
- **Schema.org**: https://schema.org/Course

### Tools

- **Lighthouse**: Performance audit
- **axe DevTools**: Acessibilidade
- **Can I Use**: Compatibilidade de navegadores

---

## ê°Å¸âÂ Changelog

| VersêÂ£o | Data | AlteraêÂ§êÂµes |
|--------|------|------------|
| 1.0 | 2025-11-04 | VersêÂ£o inicial da especificaêÂ§êÂ£o |

---

**êÅ¡ltima atualizaêÂ§êÂ£o**: 2025-11-04
**VersêÂ£o**: 1.0
**Autor**: FEP Team
**Revisores**: Sally (UX Expert)
