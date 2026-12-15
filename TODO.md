# TODO, doze-ecg

App interativo de ECG para doenças tempo-sensíveis (Doze por Oito Cardiologia). Parado desde 28/06/2026; falta decidir onde o deploy vive.

---

## STATUS ATUAL DO ROADMAP

### Concluido e deployado
- [x] **Versão inicial do ECG interativo** (commit `f91d47d`, 15/05/2026)
- [x] **vercel.json com rewrites de SPA** (commit `e170a36`, 15/05/2026)
- [x] **Identidade visual Doze por Oito e correção de acentuação** (commit `73df814`, 15/05/2026)
- [x] **.gitignore e package-lock atualizados** (commit `2a19c43`, 28/06/2026)

### EM PROGRESSO (parado aqui, para retomar)
- Nada em andamento. Árvore limpa em origin/main (`2a19c43`).
  - **Como retomar:** `cd ~/Projetos/doze-ecg && npm install && npm run dev -- --port 5200`

### PROXIMOS PASSOS NA ORDEM
- [ ] **Decidir o deploy (Pages ou Vercel)**: `vercel.json` e `base: '/'` no `vite.config.ts` indicam Vercel; o script `deploy` (gh-pages), o README e o ARQUITETURA.md (`base: '/ecg-learning/'`) indicam Pages. Depois, alinhar README, ARQUITETURA.md e scripts à escolha. Fonte: package.json, vite.config.ts, vercel.json.
- [ ] **Corrigir a versão do React no ARQUITETURA.md**: cita React 18, o package.json usa React 19. Fonte: ARQUITETURA.md linha 5 e package.json.

---

## INFRA
- Vite, React, TypeScript e Tailwind v4; SVG puro, sem biblioteca de gráfico.
- Deploy: ambíguo, ver PROXIMOS PASSOS. Não publicar sem ok do Fabiano.
- Sem CI no repositório (conferido: não há .github).

## HISTORICO
- 15/05/2026: versão inicial, vercel.json e identidade visual (f91d47d, e170a36, 73df814).
- 28/06/2026: .gitignore e package-lock (2a19c43). Último commit.
