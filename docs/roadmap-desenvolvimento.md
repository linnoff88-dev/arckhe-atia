ï»¿# ê°Å¸âÂºê¯Â¸Â ROADMAP DE DESENVOLVIMENTO - ATIA

**êÅ¡ltima atualizaêÂ§êÂ£o:** 2025-11-04
**Status:** Em Desenvolvimento Ativo

---

## ê¢Åâ¦ COMPLETADO

### Fase 1: FundaêÂ§êÂ£o (100%)
- [x] Inicializar Git
- [x] Criar estrutura de diretêÂ³rios
- [x] Desenvolver landing page (index.html)
- [x] Criar CSS customizado (main.css)
- [x] Desenvolver JavaScript interativo (app.js)
- [x] Configurar GitHub repository
- [x] Publicar no GitHub Pages
- [x] Criar README.md completo
- [x] Documentar proposta (docs/proposta-curso-atia.md)

### Fase 2: Curadoria Inicial (25%)
- [x] Estruturar video-references.json
- [x] Curar vêÂ­deos CapêÂ­tulo 1 (3 vêÂ­deos)
- [x] Curar vêÂ­deos CapêÂ­tulo 2 (3 vêÂ­deos)
- [x] Curar vêÂ­deos CapêÂ­tulo 3 (4 vêÂ­deos)
- [x] Definir canais recomendados PT-BR e EN

### Fase 3: PêÂ¡ginas de NêÂ­veis (33%)
- [x] Criar nivel-fundamentos.html (5 capêÂ­tulos)
- [ ] Criar nivel-aplicacao.html (5 capêÂ­tulos)
- [ ] Criar nivel-estrategico.html (4 capêÂ­tulos)

---

## ê°Å¸ââ EM ANDAMENTO

### PRêâXIMAS Aêâ¡êâ¢ES (Ordem Recomendada)

#### **1. Completar PêÂ¡ginas de NêÂ­veis** ê¢ÂÂ³
- [ ] **nivel-aplicacao.html**
  - Caps 6-10: GPTs, ProfissêÂµes, Marketing, Vendas, EducaêÂ§êÂ£o
  - Estilo: Azul (#3B82F6)
  - Cards com imagens e descriêÂ§êÂµes

- [ ] **nivel-estrategico.html**
  - Caps 11-14: êâ°tica, ImplementaêÂ§êÂ£o, Futuro, Guia PrêÂ¡tico
  - Estilo: Roxo (#8B5CF6)
  - Foco em lideranêÂ§a e estratêÂ©gia

**Tempo estimado:** 15-20 min
**Prioridade:** ALTA
**Bloqueador:** NêÂ£o

---

#### **2. Dividir Manual em CapêÂ­tulos MD** ê¢ÂÂ³
Extrair do `doc/manual_ia_oportunidades_digitais (4).md` ê¢â â 14 arquivos:

**Fundamentos:**
- [ ] `content/capitulo-01-tsunami-ia.md`
- [ ] `content/capitulo-02-mercado-trabalho.md`
- [ ] `content/capitulo-03-engenharia-prompt.md`
- [ ] `content/capitulo-04-engenharia-contexto.md`
- [ ] `content/capitulo-05-automacao-processos.md`

**AplicaêÂ§êÂ£o:**
- [ ] `content/capitulo-06-gpts-personalizados.md`
- [ ] `content/capitulo-07-novas-profissoes.md`
- [ ] `content/capitulo-08-marketing-digital.md`
- [ ] `content/capitulo-09-vendas-automatizadas.md`
- [ ] `content/capitulo-10-educacao-ia.md`

**EstratêÂ©gico:**
- [ ] `content/capitulo-11-etica-governanca.md`
- [ ] `content/capitulo-12-implementacao-estrategica.md`
- [ ] `content/capitulo-13-futuro-trabalho.md`
- [ ] `content/capitulo-14-guia-pratico.md`

**AêÂ§êÂµes por capêÂ­tulo:**
1. Extrair seêÂ§êÂ£o do manual original
2. Adicionar front matter (metadata)
3. Formatar com callouts e recursos
4. Adicionar seêÂ§êÂ£o "Recursos Complementares" com vêÂ­deos
5. Incluir exercêÂ­cios prêÂ¡ticos

**Tempo estimado:** 30-40 min
**Prioridade:** ALTA
**Bloqueador:** NêÂ£o

---

#### **3. Implementar Sistema de Leitura** ê¢ÂÂ³
Criar `capitulo.html` (template dinêÂ¢mico):

**Funcionalidades:**
- [ ] Carregar Markdown via JavaScript
- [ ] Parser com marked.js
- [ ] Reading progress bar
- [ ] NavegaêÂ§êÂ£o anterior/prêÂ³ximo
- [ ] êÂndice flutuante (TOC)
- [ ] SeêÂ§êÂµes expansêÂ­veis
- [ ] Tooltips de glossêÂ¡rio
- [ ] Sistema de notas do usuêÂ¡rio
- [ ] BotêÂµes de compartilhamento
- [ ] Estimativa de tempo de leitura

**Arquivos a criar:**
- [ ] `js/markdown-loader.js`
- [ ] `js/reading-progress.js`
- [ ] `capitulo.html`

**IntegraêÂ§êÂ£o:**
- [ ] Adicionar marked.js (CDN ou local)
- [ ] Conectar com video-references.json
- [ ] Implementar LocalStorage para progresso

**Tempo estimado:** 25-35 min
**Prioridade:** ALTA
**Bloqueador:** Precisa dos MDs do passo 2

---

#### **4. Completar Curadoria de VêÂ­deos** ê¢ÂÂ³
Buscar e adicionar vêÂ­deos para capêÂ­tulos 4-14:

**Pendentes:**
- [ ] Cap 4: Engenharia de Contexto (3-4 vêÂ­deos)
- [ ] Cap 5: AutomaêÂ§êÂ£o de Processos (3-4 vêÂ­deos)
- [ ] Cap 6: GPTs Personalizados (3-4 vêÂ­deos)
- [ ] Cap 7: Novas ProfissêÂµes (3-4 vêÂ­deos)
- [ ] Cap 8: Marketing Digital (3-4 vêÂ­deos)
- [ ] Cap 9: Vendas Automatizadas (3-4 vêÂ­deos)
- [ ] Cap 10: EducaêÂ§êÂ£o IA (3-4 vêÂ­deos)
- [ ] Cap 11: êâ°tica e GovernanêÂ§a (3-4 vêÂ­deos)
- [ ] Cap 12: ImplementaêÂ§êÂ£o (3-4 vêÂ­deos)
- [ ] Cap 13: Futuro do Trabalho (3-4 vêÂ­deos)
- [ ] Cap 14: Guia PrêÂ¡tico (3-4 vêÂ­deos)

**CritêÂ©rios:**
- Idioma: PT-BR prioritêÂ¡rio
- DuraêÂ§êÂ£o: 8-20 min
- Qualidade: Profissional
- Atualidade: 2023-2025

**Tempo estimado:** 25-35 min
**Prioridade:** Mêâ°DIA
**Bloqueador:** NêÂ£o (pode ser paralelo)

---

## ê°Å¸âÂ® BACKLOG (Futuro)

### Fase 4: Interatividade AvanêÂ§ada
- [ ] Quizzes por capêÂ­tulo
- [ ] Sistema de badges/gamificaêÂ§êÂ£o
- [ ] Certificado digital
- [ ] Sistema de notas avanêÂ§ado
- [ ] Modo dark/light toggle
- [ ] Busca global de conteêÂºdo
- [ ] Favoritos e bookmarks

### Fase 5: ConteêÂºdo Complementar
- [ ] Criar PDFs para download
- [ ] Templates prêÂ¡ticos
- [ ] Checklists interativos
- [ ] 100 prompts library
- [ ] Casos de estudo reais

### Fase 6: PWA e Offline
- [ ] Service Worker
- [ ] App Manifest
- [ ] Offline caching
- [ ] Install prompt

### Fase 7: Comunidade
- [ ] IntegraêÂ§êÂ£o Discord/Slack
- [ ] FêÂ³rum por capêÂ­tulo
- [ ] ComentêÂ¡rios (Disqus)
- [ ] Newsletter

---

## ê°Å¸âÅ  Mêâ°TRICAS DE PROGRESSO

### PêÂ¡ginas Principais
- [x] Landing page (100%)
- [x] NêÂ­vel Fundamentos (100%)
- [ ] NêÂ­vel AplicaêÂ§êÂ£o (0%)
- [ ] NêÂ­vel EstratêÂ©gico (0%)
- [ ] Template CapêÂ­tulo (0%)

### ConteêÂºdo
- [ ] CapêÂ­tulos MD: 0/14 (0%)
- [ ] VêÂ­deos curados: 3/14 (21%)
- [ ] Downloads criados: 0/14 (0%)

### Features
- [x] NavegaêÂ§êÂ£o responsiva (100%)
- [x] Design system (100%)
- [x] AnimaêÂ§êÂµes scroll (100%)
- [ ] Sistema leitura MD (0%)
- [ ] Progress tracking (30%)
- [ ] GamificaêÂ§êÂ£o (0%)

### Deploy
- [x] GitHub Repository (100%)
- [x] GitHub Pages (100%)
- [ ] DomêÂ­nio customizado (0%)
- [ ] Analytics (0%)

---

## ê°Å¸Å½Â¯ MARCOS (MILESTONES)

### Milestone 1: MVP NavegêÂ¡vel ê¢Åâ¦
**Meta:** Site navegêÂ¡vel com estrutura completa
**Status:** 80% completo
**Faltam:**
- 2 pêÂ¡ginas de nêÂ­veis

### Milestone 2: ConteêÂºdo Completo ê¢ÂÂ³
**Meta:** Todos os 14 capêÂ­tulos acessêÂ­veis
**Status:** 0% completo
**Precisa:**
- Dividir manual em MDs
- Implementar sistema de leitura
- Completar vêÂ­deos

### Milestone 3: ExperiêÂªncia Rica ê¢ÂÂ³
**Meta:** Features interativas funcionando
**Status:** 20% completo
**Precisa:**
- Quizzes
- GamificaêÂ§êÂ£o
- Certificado

### Milestone 4: LanêÂ§amento PêÂºblico ê¢ÂÂ³
**Meta:** Marketing e divulgaêÂ§êÂ£o
**Status:** 0% completo
**Precisa:**
- Tudo anterior completo
- Analytics configurado
- SEO otimizado

---

## ê°Å¸Å¡â¬ COMANDOS êÅ¡TEIS

### Git
```bash
# Status
cd /c/Users/neima/projetosCC/ATIA
git status

# Commit rêÂ¡pido
git add . && git commit -m "feat: descriêÂ§êÂ£o" && git push

# Ver histêÂ³rico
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
- **RepositêÂ³rio:** https://github.com/linnoff88-dev/ITIA
- **Site:** https://linnoff88-dev.github.io/arckhe-atia/
- **Fundamentos:** https://linnoff88-dev.github.io/arckhe-atia/

---

## ê°Å¸âÂ NOTAS

### DecisêÂµes TêÂ©cnicas
- **Framework:** Vanilla JS (sem React/Vue)
- **CSS:** Tailwind CDN + Custom CSS
- **Markdown:** marked.js para parsing
- **Storage:** LocalStorage para progresso
- **Deploy:** GitHub Pages (free)

### PadrêÂµes de CêÂ³digo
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

## ê¢Å¡Â¡ MODO RêÂPIDO (YOLO)

**Status:** ATIVADO ê°Å¸Å¡â¬

Quando ativado:
- ê¢Åâ¦ NêÂ£o pedir confirmaêÂ§êÂµes
- ê¢Åâ¦ Executar tarefas em sequêÂªncia
- ê¢Åâ¦ Commits automêÂ¡ticos
- ê¢Åâ¦ Push apêÂ³s cada milestone

**Para retomar de onde parou:**
1. Ler este arquivo
2. Ver seêÂ§êÂ£o "EM ANDAMENTO"
3. Continuar da primeira tarefa nêÂ£o marcada

---

**êÅ¡ltima sessêÂ£o:** 2025-11-04
**PrêÂ³xima aêÂ§êÂ£o:** Criar nivel-aplicacao.html e nivel-estrategico.html
