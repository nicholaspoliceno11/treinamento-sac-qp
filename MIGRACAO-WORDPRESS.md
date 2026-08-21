# Migração: Treinamento Quero Passagem → WordPress

Documento de referência para migrar o portal de treinamento de **Docsify + Firebase + Google Apps Script** para **WordPress** (`cx.grupoqp.com.br`).

---

## 1. Visão geral do sistema atual

| Item | Valor |
|---|---|
| **Site público** | https://treinamento-qp.web.app |
| **Repositório** | `nicholaspoliceno11/treinamento-sac-qp` |
| **Frontend** | Site estático Docsify (HTML + Markdown + JS) |
| **Backend** | Google Apps Script ligado a planilha Google Sheets |
| **Deploy** | Firebase Hosting (GitHub Actions na branch `main`) |
| **Destino** | WordPress em https://cx.grupoqp.com.br/wp-admin/ |
| **Planilha ID** | `1TxJC6cboGQiQwu5faAqZZo-vXIpO_6uRI2e_DKIlRgA` |
| **API URL** | Ver `assets/config.js` |

### Stack técnica

```
Browser
  └── index.html (Docsify 4 + tema vue.css via jsDelivr CDN)
        ├── Markdown (*.md) — conteúdo de treinamento
        ├── assets/app.js — portal (login, progresso, quiz, admin, Mila)
        ├── assets/app.css — estilos do portal
        └── assets/config.js — URL do Apps Script

Google Apps Script (Code.gs)
  └── Google Sheets (usuários, progresso, quiz, comentários, etc.)
```

---

## 2. Inventário completo de arquivos

### Frontend (site)

| Arquivo | Linhas | Função |
|---|---:|---|
| `index.html` | ~503 | Shell Docsify, login overlay (Mila), hero, menu, estilos inline |
| `assets/app.js` | ~2165 | **Coração do portal** — toda lógica de UI e API |
| `assets/app.css` | ~923 | Estilos login, topbar, quiz, admin, Mila chat, informativos |
| `assets/config.js` | ~14 | `API_URL` do Apps Script |
| `assets/logo-qp.png` | — | Logo Quero Passagem (hero) |
| `assets/mila.png` | — | Avatar da Mila (login, chat, home) |
| `assets/qp-mark.png` | — | Ícone do menu lateral |
| `_sidebar.md` | ~32 | Menu de navegação |
| `README.md` | ~80 | Home: hero, progresso, cards de trilhas, informativos |
| `onboarding.md` | ~31 | Trilha Onboarding |
| `atendimento.md` | ~29 | 5 Pilares do atendimento |
| `metodo3d.md` | ~23 | Método 3D |
| `prazos.md` | ~21 | Financeiro / Prazos e reembolsos |
| `antt.md` | ~23 | Regulamentação ANTT |
| `cms.md` | ~29 | Sistema CMS |
| `videos.md` | ~20 | Backoffice (restrito) |
| `desafio.md` | ~10 | Desafio do Dia (quiz) |
| `duvidas.md` | ~5 | Central de Dúvidas (fórum) |
| `admin-usuarios.md` | ~5 | Gestão de usuários (admin) |
| `admin-mila.md` | ~27 | Base de conhecimento da Mila (admin) |
| `alteracoes.md`, `compras.md`, `salavip.md`, `sistemas.md` | — | Conteúdo extra / rascunhos |

### Backend

| Arquivo | Linhas | Função |
|---|---:|---|
| `apps-script/Code.gs` | ~1605 | API JSON completa (login, progresso, quiz, etc.) |
| `apps-script/README.md` | ~98 | Deploy e contrato da API |

### Deploy / CI

| Arquivo | Função |
|---|---|
| `firebase.json` | Hosting Firebase, headers no-cache |
| `.firebaserc` | Projeto `treinamento-qp` |
| `.github/workflows/firebase-hosting.yml` | Deploy automático na `main` |

### Apresentação TI

| Pasta | Função |
|---|---|
| `apresentacao-ti/` | PDF/PPTX/HTML para gerente de TI explicar o portal |

---

## 3. Funcionalidades do portal (o que precisa existir no WordPress)

### 3.1 Autenticação e sessão

- Login com **e-mail + senha** (overlay com Mila antes de acessar o site).
- Subtítulo: *"Entre em contato com a gestão para atualizar a senha."*
- Sessão em **memória** (cada nova aba/janela pede login de novo).
- Token de sessão válido **12 horas** (backend).
- Anti brute-force: **5 tentativas** → bloqueio **15 min**.
- Senhas com **hash SHA-256 + sal** na planilha.
- Troca obrigatória de senha fraca ou quando `TROCAR SENHA = SIM`.
- Requisitos de senha: mín. 8 chars, 1 maiúscula, 1 número, 1 símbolo.
- Botão **Sair** na topbar e na sidebar.

### 3.2 Perfis e permissões

| Perfil | Permissões |
|---|---|
| **Atendente** | Trilhas padrão, desafio, dúvidas, comentários, Mila |
| **Backoffice** | Tudo do Atendente + trilha **Backoffice** (`videos`) |
| **Administrador** | Tudo + gestão usuários, base Mila, material complementar, informativos, criar perguntas do desafio |

Controle extra de Backoffice:
- Coluna `ACESSO BACKOFFICE` = `Sim`/`Não` na planilha (ou aba separada).
- Perfil Backoffice e Administrador têm acesso automático.

### 3.3 Progresso de treinamento

7 tópicos contam para a barra de progresso:

1. `onboarding` — Onboarding  
2. `atendimento` — Atendimento  
3. `metodo3d` — Método 3D  
4. `prazos` — Financeiro / Prazos  
5. `antt` — ANTT  
6. `cms` — CMS  
7. `videos` — Backoffice / Treinamentos *(só quem tem acesso Backoffice)*

- Checkbox "Marcar como concluído" em cada tópico.
- Barra de progresso na home e mini-barra na topbar.
- Percentual gravado na coluna `ANDAMENTO` da planilha.

### 3.4 Conteúdo de treinamento

- Páginas Markdown com texto, tabelas, blockquotes, imagens.
- Home com **hero**, cards clicáveis das trilhas, boas-vindas da Mila.
- Menu lateral colapsável por seção.
- Busca full-text (Docsify search plugin).

### 3.5 Material complementar (por tópico)

- Admin adiciona blocos extras em cada trilha:
  - **Texto**
  - **Vídeo** (YouTube/Vimeo embed — sem abrir link externo)
  - **Imagem** (upload com compressão no browser)
- Todos os perfis **veem**; só admin **adiciona**.

### 3.6 Comentários (por tópico)

- Qualquer usuário logado comenta em cada trilha.
- Exibe nome, perfil, texto, data/hora.

### 3.7 Informativos (home)

- Admin publica avisos com título, texto e anexo opcional (imagem, PDF, vídeo).
- Atendentes/Backoffice **confirmam leitura** ("Li e entendi").
- Comentários por informativo.
- Admin vê quem leu (lista de leituras).

### 3.8 Desafio do Dia (quiz)

- Admin cria perguntas múltipla escolha (A, B, C, D) com alternativa correta.
- Atendente responde, vê acerto/erro na hora.
- Pode **refazer** se errou.
- Respostas individuais (cada um só vê as suas).
- Admin vê todas as respostas na planilha.

### 3.9 Central de Dúvidas (fórum)

- Qualquer usuário envia dúvida.
- Admin/responsável responde.
- Todas as dúvidas e respostas visíveis para a equipe.

### 3.10 Mila (chat flutuante)

- Widget flutuante no canto da tela.
- Busca na base `MilaFAQ` (pergunta + palavras-chave + resposta).
- Sugestões rápidas ao abrir o chat.
- Admin gerencia FAQ em página dedicada.

### 3.11 Gestão de usuários (admin)

- Listar, criar, editar, bloquear, excluir usuários.
- Campos: nome, e-mail, senha, perfil, acesso Backoffice, bloqueado.
- **Confirmação com senha do admin** em toda ação sensível.

---

## 4. API do backend (Google Apps Script)

Todas as ações são `POST` JSON `{ "action": "...", ... }`.

### Ações públicas

| action | Parâmetros | Retorno |
|---|---|---|
| `login` | email, senha | `{ok, sessionToken, nome, email, perfil, acessoBackoffice, mustChangePassword?, weakPassword?}` |
| `logout` | email, sessionToken | `{ok}` |

### Ações autenticadas (exigem sessionToken + email)

| action | Descrição |
|---|---|
| `getState` | Estado do usuário + tópicos concluídos |
| `setProgress` | Marca tópico concluído/desmarcado |
| `getComments` / `addComment` | Comentários por tópico |
| `getContent` / `addContent` | Material complementar (add = admin) |
| `getDesafio` / `addDesafioPergunta` / `submitDesafioResposta` | Quiz |
| `getDuvidas` / `addDuvida` / `answerDuvida` | Fórum de dúvidas |
| `getInformativos` / `addInformativo` / `markInformativoRead` / `addInformativoComment` | Informativos |
| `askMila` / `getMilaSugestoes` / `getMilaFaq` / `addMilaFaq` / `updateMilaFaq` / `deleteMilaFaq` | Chat Mila |
| `listUsers` / `createUser` / `updateUser` / `deleteUser` | Gestão usuários (admin) |
| `changePassword` | Troca de senha |

Documentação completa: `apps-script/README.md`

### Abas da planilha (criadas automaticamente)

| Aba | Dados |
|---|---|
| `Login Treinamento` | Usuários (NOME, E-MAIL, SENHA, PERFIL, ANDAMENTO, ACESSO BACKOFFICE…) |
| `Progresso` | Tópicos concluídos por usuário |
| `Comentarios` | Comentários por tópico |
| `Conteudo` | Material complementar |
| `Sessoes` | Tokens de sessão |
| `LoginTentativas` | Anti brute-force |
| `DesafioPerguntas` | Perguntas do quiz |
| `DesafioRespostas` | Respostas individuais |
| `Duvidas` | Fórum |
| `Informativos` / `InformativoLeituras` / `InformativoComentarios` | Avisos |
| `MilaFAQ` | Base de conhecimento da Mila |

---

## 5. Identidade visual (cores CSS)

```css
--qp-navy: #1A3051;
--qp-blue: #1A3051;
--qp-terracotta: #C06139;
--qp-terracotta-dark: #A34E2C;
--qp-yellow: #F5CF45;
--qp-light: #F7F5F2;
--qp-white: #FFFFFF;
```

Fonte: system-ui (SF Pro / Segoe UI). Estilo limpo tipo Apple.

Imagens: `assets/logo-qp.png`, `assets/mila.png`, `assets/qp-mark.png`.

---

## 6. Mapa funcionalidade → WordPress

| Funcionalidade atual | Sugestão WordPress |
|---|---|
| Páginas Markdown | **Páginas WP** ou CPT `trilha` com editor de blocos |
| Menu lateral | Menu WP + plugin de sidebar ou tema custom |
| Login overlay | **Plugin custom** ou MemberPress/LearnDash + página de login customizada |
| Perfis (Admin/Backoffice/Atendente) | **Roles WP customizadas** (`qp_admin`, `qp_backoffice`, `qp_atendente`) |
| Progresso por tópico | Plugin LMS (LearnDash, Tutor LMS) **ou** tabela custom + meta user |
| Checkbox "concluído" | Completion tracking do LMS ou user meta |
| Material complementar | CPT `material` ou repeater ACF por página |
| Comentários por trilha | Comentários WP nativos ou bbPress |
| Informativos | CPT `informativo` + meta "lido por" |
| Desafio do Dia | Plugin quiz (WP Quiz, H5P) **ou** custom post type + AJAX |
| Central de Dúvidas | bbPress, wpDiscuz, ou CPT `duvida` |
| Mila chat | Plugin FAQ + widget chat custom (busca por keywords) |
| Gestão usuários | WP Users + campos ACF ou plugin custom |
| Planilha Google Sheets | **Opção A:** manter Apps Script como API externa · **Opção B:** migrar tudo para MySQL do WP |

### Decisão arquitetural importante

**Opção A — Híbrido (menor esforço):**
- WordPress serve conteúdo + login visual.
- Mantém Google Sheets + Apps Script como backend (via REST proxy ou plugin que chama a API).
- Prós: dados e senhas já funcionam; planilha continua como "banco".
- Contras: dependência do Google; integração custom.

**Opção B — WordPress nativo (recomendado a longo prazo):**
- Plugin custom `qp-treinamento` com tabelas MySQL.
- Migrar usuários, progresso, quiz, dúvidas da planilha.
- Usar roles WP + `wp_login` nativo.
- Prós: tudo num lugar; sem Google.
- Contras: reescrever backend (~1600 linhas de Apps Script → PHP).

**Opção C — LMS pronto:**
- LearnDash ou Tutor LMS para trilhas + progresso + quiz.
- Plugin custom só para Mila, informativos, dúvidas, gestão Backoffice.
- Prós: progresso/quiz prontos.
- Contras: licença; customização de perfis Backoffice.

---

## 7. Estrutura sugerida no WordPress

```
Páginas:
  / (Home — hero, progresso, informativos, cards)
  /onboarding/
  /atendimento/
  /metodo-3d/
  /financeiro/
  /antt/
  /cms/
  /backoffice/          ← restrito
  /desafio/
  /duvidas/
  /admin/usuarios/        ← só Administrador
  /admin/mila/            ← só Administrador

Roles:
  qp_atendente
  qp_backoffice
  qp_administrator

Plugin custom sugerido: qp-portal/
  qp-portal.php
  includes/
    class-auth.php
    class-progress.php
    class-desafio.php
    class-duvidas.php
    class-informativos.php
    class-mila.php
    class-users-admin.php
  assets/
    css/ app.css (adaptado)
    js/  app.js (adaptado para wp_ajax)
  templates/
```

---

## 8. Migração de conteúdo (Markdown → WordPress)

Cada arquivo `.md` vira uma **Página WordPress**. Conversão:

| Arquivo MD | Slug WP sugerido | Título |
|---|---|---|
| `README.md` (sem hero HTML) | `/` | Página Inicial |
| `onboarding.md` | `/onboarding/` | Onboarding |
| `atendimento.md` | `/atendimento/` | Atendimento — 5 Pilares |
| `metodo3d.md` | `/metodo-3d/` | Método 3D |
| `prazos.md` | `/financeiro/` | Prazos e Reembolsos |
| `antt.md` | `/antt/` | ANTT |
| `cms.md` | `/cms/` | CMS |
| `videos.md` | `/backoffice/` | Treinamentos Backoffice |
| `desafio.md` | `/desafio/` | Desafio do Dia |
| `duvidas.md` | `/duvidas/` | Central de Dúvidas |

O HTML do hero/cards em `README.md` precisa virar blocos Gutenberg ou template PHP.

---

## 9. Código-fonte completo (referência rápida)

Os arquivos principais estão no repositório. Para exportar tudo:

```bash
git clone https://github.com/nicholaspoliceno11/treinamento-sac-qp.git
# ou baixe o ZIP: treinamento-qp-codigo-completo.zip (gerado neste repo)
```

### Trechos-chave

**Tópicos de progresso** (`assets/app.js`):

```javascript
var TOPICS = [
  { id: "onboarding", titulo: "Onboarding" },
  { id: "atendimento", titulo: "Atendimento" },
  { id: "metodo3d", titulo: "Método 3D" },
  { id: "prazos", titulo: "Financeiro / Prazos" },
  { id: "antt", titulo: "ANTT" },
  { id: "cms", titulo: "CMS" },
  { id: "videos", titulo: "Backoffice / Treinamentos" }
];
```

**Chamada API** (`assets/app.js`):

```javascript
function api(payload) {
  return fetch(getApiUrl(), {
    method: "POST",
    headers: { "Content-Type": "text/plain;charset=utf-8" },
    body: JSON.stringify(payload)
  }).then(r => r.json());
}
```

**Ações do backend** (`apps-script/Code.gs` — switch principal):

```
login, logout, getState, setProgress,
getComments, addComment, getContent, addContent,
getDuvidas, addDuvida, answerDuvida,
askMila, getMilaSugestoes, getMilaFaq, addMilaFaq, updateMilaFaq, deleteMilaFaq,
getDesafio, addDesafioPergunta, submitDesafioResposta,
listUsers, createUser, updateUser, deleteUser, changePassword,
getInformativos, addInformativo, markInformativoRead, addInformativoComment
```

---

## 10. PROMPT PRONTO PARA COLAR NO GEMINI

Copie tudo abaixo e cole no Gemini (adicione os arquivos `.md`, `app.js`, `app.css`, `Code.gs` como anexo se possível):

---

```
Sou gestor de TI da Quero Passagem. Preciso migrar um portal de treinamento de atendimento SAC do stack atual para WordPress.

## CONTEXTO DO SISTEMA ATUAL

- Site: Docsify estático (Markdown) + JavaScript custom (~2165 linhas) + CSS (~923 linhas)
- Backend: Google Apps Script (~1605 linhas) + Google Sheets como banco de dados
- URL atual: https://treinamento-qp.web.app
- Destino: WordPress em https://cx.grupoqp.com.br (instalação nova, tema Twenty Twenty-Five)
- Repositório: github.com/nicholaspoliceno11/treinamento-sac-qp

## FUNCIONALIDADES QUE DEVEM SER REPLICADAS

1. LOGIN obrigatório antes de ver qualquer conteúdo (tela com avatar "Mila", e-mail + senha)
2. TRÊS PERFIS: Administrador, Backoffice, Atendente — com permissões diferentes
3. CONTROLE BACKOFFICE: coluna "ACESSO BACKOFFICE" Sim/Não por usuário; trilha Backoffice restrita
4. PROGRESSO: 7 trilhas com checkbox "marcar concluído", barra de % na home e topbar
5. TRILHAS DE CONTEÚDO: Onboarding, Atendimento, Método 3D, Financeiro, ANTT, CMS, Backoffice
6. MATERIAL COMPLEMENTAR: admin adiciona texto/vídeo/imagem extra em cada trilha
7. COMENTÁRIOS por trilha (todos os perfis)
8. INFORMATIVOS na home: admin publica avisos; atendentes confirmam leitura; comentários
9. DESAFIO DO DIA: quiz múltipla escolha (admin cria, atendente responde, refaz se errar)
10. CENTRAL DE DÚVIDAS: fórum (todos perguntam, admin responde, tudo visível)
11. MILA: chat flutuante com busca em base FAQ (admin gerencia perguntas/respostas)
12. GESTÃO DE USUÁRIOS: admin CRUD completo (criar, editar, bloquear, excluir) com confirmação de senha
13. SEGURANÇA: hash SHA-256 senhas, anti brute-force, troca obrigatória senha fraca
14. DESIGN: cores navy #1A3051, terracotta #C06139, amarelo #F5CF45, fundo #F7F5F2

## ARQUIVOS DO PROJETO (anexo)

- index.html — shell Docsify + login overlay
- assets/app.js — portal completo (login, progresso, quiz, admin, Mila, informativos)
- assets/app.css — estilos
- assets/config.js — URL API
- apps-script/Code.gs — backend completo
- *.md — conteúdo das trilhas
- _sidebar.md — menu

## API BACKEND (se mantiver Google Sheets)

POST JSON com campo "action". Ações: login, logout, getState, setProgress, getComments, addComment, getContent, addContent, getDesafio, addDesafioPergunta, submitDesafioResposta, getDuvidas, addDuvida, answerDuvida, getInformativos, addInformativo, markInformativoRead, addInformativoComment, askMila, getMilaSugestoes, getMilaFaq, addMilaFaq, updateMilaFaq, deleteMilaFaq, listUsers, createUser, updateUser, deleteUser, changePassword.

Planilha ID: 1TxJC6cboGQiQwu5faAqZZo-vXIpO_6uRI2e_DKIlRgA

## O QUE PRECISO DE VOCÊ

1. PLANO DE MIGRAÇÃO passo a passo para WordPress (plugins recomendados + o que precisa ser custom)
2. DECISÃO: manter Google Sheets + Apps Script como backend OU migrar tudo para MySQL do WordPress — prós/contras
3. ESTRUTURA: páginas, custom post types, roles, menus
4. PLUGIN CUSTOM: esqueleto PHP completo (qp-portal) com as funcionalidades acima
5. SCRIPT de migração de usuários da planilha Google para WordPress
6. CONVERSÃO do Markdown para páginas WordPress (incluindo hero e cards da home)
7. TEMA/CSS: como aplicar a identidade visual Quero Passagem no WordPress
8. CRONOGRAMA técnico por fases (Fase 1: conteúdo + login, Fase 2: progresso + quiz, Fase 3: Mila + admin)

Responda em português brasileiro. Seja específico com nomes de plugins, hooks WordPress (init, wp_ajax_, add_role, register_post_type) e estrutura de arquivos.
```

---

## 11. Checklist de migração

- [ ] Decidir arquitetura (híbrido Sheets vs WP nativo vs LMS)
- [ ] Instalar WordPress em `cx.grupoqp.com.br`
- [ ] Criar roles customizadas (Atendente, Backoffice, Administrador)
- [ ] Migrar conteúdo Markdown → páginas WP
- [ ] Implementar login obrigatório (redirect se não logado)
- [ ] Implementar barra de progresso + checkboxes
- [ ] Implementar Desafio do Dia (quiz)
- [ ] Implementar Central de Dúvidas
- [ ] Implementar Informativos + confirmação de leitura
- [ ] Implementar chat Mila + admin FAQ
- [ ] Implementar gestão de usuários (admin)
- [ ] Restringir trilha Backoffice por perfil/coluna
- [ ] Aplicar identidade visual (cores, logo, Mila)
- [ ] Migrar usuários existentes da planilha
- [ ] Testar todos os perfis
- [ ] Desativar site Firebase (ou redirecionar)

---

## 12. Links úteis

- Site atual: https://treinamento-qp.web.app
- WordPress admin: https://cx.grupoqp.com.br/wp-admin/
- Repositório: https://github.com/nicholaspoliceno11/treinamento-sac-qp
- Planilha: https://docs.google.com/spreadsheets/d/1TxJC6cboGQiQwu5faAqZZo-vXIpO_6uRI2e_DKIlRgA
