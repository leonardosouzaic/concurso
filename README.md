# Plano de Estudos – Escriturário (Prefeitura de Guaratinguetá / VUNESP)

App web para acompanhar o plano de 12 semanas (02/12/2026 a 21/02/2027): check dos dias estudados, questões e acertos, 12 simulados com nota automática e checklist do edital.

**Abas:** Plano (check diário) · ⏱ Foco (Pomodoro) · Progresso (streak, horas por matéria, acertos) · Simulados · Erros (caderno de erros) · Edital.

Sem build, sem dependências: HTML + JS puro. O progresso fica no `localStorage` do navegador (use **Exportar/Importar backup** para trocar de aparelho).

## Publicar no GitHub Pages
1. Crie um repositório no GitHub e envie estes arquivos (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`).
2. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Em ~1 minuto o app abre em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.
4. No celular, abra o link e use **Adicionar à tela inicial** para instalar como app.

## Editar o conteúdo
Os assuntos de cada semana ficam no objeto `T` no início do `<script>` do `index.html`; o edital fica em `ED`.
