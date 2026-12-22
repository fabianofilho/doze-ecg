# doze-ecg

## Estado e turno da noite
- Estado: ler TODO.md (EM PROGRESSO, depois PROXIMOS PASSOS NA ORDEM) e BACKLOG.md na raiz antes de agir. A /stop atualiza o TODO.md.
- Turno da noite (/night-review): branch noite/AAAA-MM-DD, relatório NOITE-AAAA-MM-DD.md na raiz, só commit local.
- Push de branch própria e PR em rascunho, quando o Fabiano pediu o trabalho: ok. Push na main, merge, deploy, publicação e envio externo: só com ok explícito dele (no turno da noite, nada disso).
- Segredo, .env e dado de paciente nunca entram em TODO, BACKLOG, CLAUDE.md ou relatório.

## Sobre
App interativo de aprendizado de ECG com foco em doenças tempo-sensíveis (isquemias, bloqueios, arritmias e síndromes especiais), feito para a Doze por Oito Cardiologia. React, TypeScript, Vite e Tailwind v4, com SVG puro para o traço e a anatomia do coração. Conteúdo didático estático, sem dado de paciente.

## Comandos
- `npm run dev`: servidor de desenvolvimento. A porta 5200 vem do `.claude/launch.json` (`npm run dev -- --port 5200`); o script em si é só `vite`.
- `npm run build`: `tsc -b && vite build`, saída em `dist/`.
- `npm run lint`: ESLint.
- `npm run deploy`: `gh-pages -d dist` (roda o build antes). O deploy real é ambíguo, ver a próxima seção.

## Estrutura
- `src/data/`: ischemias.ts, bloqueios.ts, arritmias.ts, sindromes.ts e index.ts. Para adicionar uma anomalia, incluir um objeto `Anomaly` no arquivo da categoria.
- `src/components/`: TabNav, AnomalySelector, AnomalyDetail, ECGStrip, HeartAnatomy, CriteriaCard.
- `src/types/ecg.ts`: tipos centrais. `src/App.tsx`: estado (categoria e anomalia ativas).
- `ARQUITETURA.md` descreve o desenho; `README.md` descreve as categorias clínicas.
- Deploy ambíguo (a conferir): `vercel.json` (rewrites SPA) e `vite.config.ts` com `base: '/'` apontam para a Vercel; o script `deploy`, o README (GitHub Pages) e o ARQUITETURA.md (`base: '/ecg-learning/'`) apontam para o Pages. O ARQUITETURA.md também cita React 18, enquanto o package.json usa React 19.
