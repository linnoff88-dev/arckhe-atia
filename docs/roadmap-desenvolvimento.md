# ðŸ—ºï¸ ROADMAP DE DESENVOLVIMENTO - ATIA

**Ãšltima atualizaÃ§Ã£o:** 2025-11-04
**Status:** Em Desenvolvimento Ativo

---

## âœ… COMPLETADO

### Fase 1: FundaÃ§Ã£o (100%)
- [x] Inicializar Git
- [x] Criar estrutura de diretÃ³rios
- [x] Desenvolver landing page (index.html)
- [x] Criar CSS customizado (main.css)
- [x] Desenvolver JavaScript interativo (app.js)
- [x] Configurar GitHub repository
- [x] Publicar no GitHub Pages
- [x] Criar README.md completo
- [x] Documentar proposta (docs/proposta-curso-atia.md)

### Fase 2: Curadoria Inicial (25%)
- [x] Estruturar video-references.json
- [x] Curar vÃ­deos CapÃ­tulo 1 (3 vÃ­deos)
- [x] Curar vÃ­deos CapÃ­tulo 2 (3 vÃ­deos)
- [x] Curar vÃ­deos CapÃ­tulo 3 (4 vÃ­deos)
- [x] Definir canais recomendados PT-BR e EN

### Fase 3: PÃ¡ginas de NÃ­veis (33%)
- [x] Criar nivel-fundamentos.html (5 capÃ­tulos)
- [ ] Criar nivel-aplicacao.html (5 capÃ­tulos)
- [ ] Criar nivel-estrategico.html (4 capÃ­tulos)

---

## ðŸ”„ EM ANDAMENTO

### PRÃ“XIMAS AÃ‡Ã•ES (Ordem Recomendada)

#### **1. Completar PÃ¡ginas de NÃ­veis** â³
- [ ] **nivel-aplicacao.html**
  - Caps 6-10: GPTs, ProfissÃµes, Marketing, Vendas, EducaÃ§Ã£o
  - Estilo: Azul (#3B82F6)
  - Cards com imagens e descriÃ§Ãµes

- [ ] **nivel-estrategico.html**
  - Caps 11-14: Ã‰tica, ImplementaÃ§Ã£o, Futuro, Guia PrÃ¡tico
  - Estilo: Roxo (#8B5CF6)
  - Foco em lideranÃ§a e estratÃ©gia

**Tempo estimado:** 15-20 min
**Prioridade:** ALTA
**Bloqueador:** NÃ£o

---

#### **2. Dividir Manual em CapÃ­tulos MD** â³
Extrair do `doc/manual_ia_oportunidades_digitais (4).md` â†’ 14 arquivos:

**Fundamentos:**
- [ ] `content/capitulo-01-tsunami-ia.md`
- [ ] `content/capitulo-02-mercado-trabalho.md`
- [ ] `content/capitulo-03-engenharia-prompt.md`
- [ ] `content/capitulo-04-engenharia-contexto.md`
- [ ] `content/capitulo-05-automacao-processos.md`

**AplicaÃ§Ã£o:**
- [ ] `content/capitulo-06-gpts-personalizados.md`
- [ ] `content/capitulo-07-novas-profissoes.md`
- [ ] `content/capitulo-08-marketing-digital.md`
- [ ] `content/capitulo-09-vendas-automatizadas.md`
- [ ] `content/capitulo-10-educacao-ia.md`

**EstratÃ©gico:**
- [ ] `content/capitulo-11-etica-governanca.md`
- [ ] `content/capitulo-12-implementacao-estrategica.md`
- [ ] `content/capitulo-13-futuro-trabalho.md`
- [ ] `content/capitulo-14-guia-pratico.md`

**AÃ§Ãµes por capÃ­tulo:**
1. Extrair seÃ§Ã£o do manual original
2. Adicionar front matter (metadata)
3. Formatar com callouts e recursos
4. Adicionar seÃ§Ã£o "Recursos Complementares" com vÃ­deos
5. Incluir exercÃ­cios prÃ¡ticos

**Tempo estimado:** 30-40 min
**Prioridade:** ALTA
**Bloqueador:** NÃ£o

---

#### **3. Implementar Sistema de Leitura** â³
Criar `capitulo.html` (template dinÃ¢mico):

**Funcionalidades:**
- [ ] Carregar Markdown via JavaScript
- [ ] Parser com marked.js
- [ ] Reading progress bar
- [ ] NavegaÃ§Ã£o anterior/prÃ³ximo
- [ ] Ãndice flutuante (TOC)
- [ ] SeÃ§Ãµes expansÃ­veis
- [ ] Tooltips de glossÃ¡rio
- [ ] Sistema de notas do usuÃ¡rio
- [ ] BotÃµes de compartilhamento
- [ ] Estimativa de tempo de leitura

**Arquivos a criar:**
- [ ] `js/markdown-loader.js`
- [ ] `js/reading-progress.js`
- [ ] `capitulo.html`

**IntegraÃ§Ã£o:**
- [ ] Adicionar marked.js (CDN ou local)
- [ ] Conectar com video-references.json
- [ ] Implementar LocalStorage para progresso

**Tempo estimado:** 25-35 min
**Prioridade:** ALTA
**Bloqueador:** Precisa dos MDs do passo 2

---

#### **4. Completar Curadoria de VÃ­deos** â³
Buscar e adicionar vÃ­deos para capÃ­tulos 4-14:

**Pendentes:**
- [ ] Cap 4: Engenharia de Contexto (3-4 vÃ­deos)
- [ ] Cap 5: AutomaÃ§Ã£o de Processos (3-4 vÃ­deos)
- [ ] Cap 6: GPTs Personalizados (3-4 vÃ­deos)
- [ ] Cap 7: Novas ProfissÃµes (3-4 vÃ­deos)
- [ ] Cap 8: Marketing Digital (3-4 vÃ­deos)
- [ ] Cap 9: Vendas Automatizadas (3-4 vÃ­deos)
- [ ] Cap 10: EducaÃ§Ã£o IA (3-4 vÃ­deos)
- [ ] Cap 11: Ã‰tica e GovernanÃ§a (3-4 vÃ­deos)
- [ ] Cap 12: ImplementaÃ§Ã£o (3-4 vÃ­deos)
- [ ] Cap 13: Futuro do Trabalho (3-4 vÃ­deos)
- [ ] Cap 14: Guia PrÃ¡tico (3-4 vÃ­deos)

**CritÃ©rios:**
- Idioma: PT-BR prioritÃ¡rio
- DuraÃ§Ã£o: 8-20 min
- Qualidade: Profissional
- Atualidade: 2023-2025

**Tempo estimado:** 25-35 min
**Prioridade:** MÃ‰DIA
**Bloqueador:** NÃ£o (pode ser paralelo)

---

## ðŸ”® BACKLOG (Futuro)

### Fase 4: Interatividade AvanÃ§ada
- [ ] Quizzes por capÃ­tulo
- [ ] Sistema de badges/gamificaÃ§Ã£o
- [ ] Certificado digital
- [ ] Sistema de notas avanÃ§ado
- [ ] Modo dark/light toggle
- [ ] Busca global de conteÃºdo
- [ ] Favoritos e bookmarks

### Fase 5: ConteÃºdo Complementar
- [ ] Criar PDFs para download
- [ ] Templates prÃ¡ticos
- [ ] Checklists interativos
- [ ] 100 prompts library
- [ ] Casos de estudo reais

### Fase 6: PWA e Offline
- [ ] Service Worker
- [ ] App Manifest
- [ ] Offline caching
- [ ] Install prompt

### Fase 7: Comunidade
- [ ] IntegraÃ§Ã£o Discord/Slack
- [ ] FÃ³rum por capÃ­tulo
- [ ] ComentÃ¡rios (Disqus)
- [ ] Newsletter

---

## ðŸ“Š MÃ‰TRICAS DE PROGRESSO

### PÃ¡ginas Principais
- [x] Landing page (100%)
- [x] NÃ­vel Fundamentos (100%)
- [ ] NÃ­vel AplicaÃ§Ã£o (0%)
- [ ] NÃ­vel EstratÃ©gico (0%)
- [ ] Template CapÃ­tulo (0%)

### ConteÃºdo
- [ ] CapÃ­tulos MD: 0/14 (0%)
- [ ] VÃ­deos curados: 3/14 (21%)
- [ ] Downloads criados: 0/14 (0%)

### Features
- [x] NavegaÃ§Ã£o responsiva (100%)
- [x] Design system (100%)
- [x] AnimaÃ§Ãµes scroll (100%)
- [ ] Sistema leitura MD (0%)
- [ ] Progress tracking (30%)
- [ ] GamificaÃ§Ã£o (0%)

### Deploy
- [x] GitHub Repository (100%)
- [x] GitHub Pages (100%)
- [ ] DomÃ­nio customizado (0%)
- [ ] Analytics (0%)

---

## ðŸŽ¯ MARCOS (MILESTONES)

### Milestone 1: MVP NavegÃ¡vel âœ…
**Meta:** Site navegÃ¡vel com estrutura completa
**Status:** 80% completo
**Faltam:**
- 2 pÃ¡ginas de nÃ­veis

### Milestone 2: ConteÃºdo Completo â³
**Meta:** Todos os 14 capÃ­tulos acessÃ­veis
**Status:** 0% completo
**Precisa:**
- Dividir manual em MDs
- Implementar sistema de leitura
- Completar vÃ­deos

### Milestone 3: ExperiÃªncia Rica â³
**Meta:** Features interativas funcionando
**Status:** 20% completo
**Precisa:**
- Quizzes
- GamificaÃ§Ã£o
- Certificado

### Milestone 4: LanÃ§amento PÃºblico â³
**Meta:** Marketing e divulgaÃ§Ã£o
**Status:** 0% completo
**Precisa:**
- Tudo anterior completo
- Analytics configurado
- SEO otimizado

---

## ðŸš€ COMANDOS ÃšTEIS

### Git
```bash
# Status
cd /c/Users/neima/projetosCC/ATIA
git status

# Commit rÃ¡pido
git add . && git commit -m "feat: descriÃ§Ã£o" && git push

# Ver histÃ³rico
git log --oneline
```

### Desenvolvimento
```bash
# Servidor local
python -m http.server 8000
# ou
npx http-server

# Abrir no navegador
start index.html
```

### URLs Importantes
- **RepositÃ³rio:** https://github.com/linnoff88-dev/ITIA
- **Site:** https://linnoff88-dev.github.io/
- **Fundamentos:** https://linnoff88-dev.github.io/

---

## ðŸ“ NOTAS

### DecisÃµes TÃ©cnicas
- **Framework:** Vanilla JS (sem React/Vue)
- **CSS:** Tailwind CDN + Custom CSS
- **Markdown:** marked.js para parsing
- **Storage:** LocalStorage para progresso
- **Deploy:** GitHub Pages (free)

### PadrÃµes de CÃ³digo
- Mobile-first design
- Semantic HTML5
- Acessibilidade WCAG 2.1 AA
- Commits com Conventional Commits
- Co-autoria com Claude

### Arquivos Base Manual
- **Original:** `doc/manual_ia_oportunidades_digitais (4).md` (594KB)
- **PDF:** `doc/manual_ia_oportunidades_digitais (2).pdf`
- **Imagens:** `doc/imagens/` (17 imagens PNG)

---

## âš¡ MODO RÃPIDO (YOLO)

**Status:** ATIVADO ðŸš€

Quando ativado:
- âœ… NÃ£o pedir confirmaÃ§Ãµes
- âœ… Executar tarefas em sequÃªncia
- âœ… Commits automÃ¡ticos
- âœ… Push apÃ³s cada milestone

**Para retomar de onde parou:**
1. Ler este arquivo
2. Ver seÃ§Ã£o "EM ANDAMENTO"
3. Continuar da primeira tarefa nÃ£o marcada

---

**Ãšltima sessÃ£o:** 2025-11-04
**PrÃ³xima aÃ§Ã£o:** Criar nivel-aplicacao.html e nivel-estrategico.html
