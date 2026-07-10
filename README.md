# Portfólio — Matheus Henrique

Portfólio de UX/UI Design, construído em HTML/CSS puro (sem frameworks, sem build).

## Estrutura

```
index.html                    → página inicial
case-erp.html                 → case: ERP corporativo modular
case-oncologia-sistema.html   → case: jornadas clínicas do sistema hospitalar
case-app-oncologia.html       → case: app de acompanhamento oncológico
case-prescricao.html          → case: prescrição eletrônica
assets/styles.css             → estilos compartilhados (se estiver usando a versão com CSS externo)
```

## Rodando localmente

Não precisa de `npm install` nem `npm run dev` — é um site estático.

**Opção mais simples:** abra `index.html` direto no navegador.

**Com live reload (recomendado ao editar):**
1. Abra a pasta no VS Code
2. Instale a extensão "Live Server"
3. Clique com botão direito em `index.html` → "Open with Live Server"

**Via terminal:**
```
npx serve
```

## Deploy na Vercel

Este projeto não precisa de configuração de build. Ao importar no painel da
Vercel, deixe o "Framework Preset" como **Other** e não defina Build Command
nem Output Directory — a Vercel serve os arquivos estáticos diretamente.
