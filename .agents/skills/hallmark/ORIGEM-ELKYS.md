# Origem desta cópia (nota da Elkys, não faz parte da skill original)

- Origem: https://github.com/Nutlope/hallmark (site https://www.usehallmark.com/, informado pelo dono), skill `hallmark` 2.0.0, "design skill que recusa parecer gerada por IA". Gratuita e de código aberto.
- Versão fixada: commit `04977e15f3dfd6ee4b74c887dac3eb52665d6c92` (clone raso de 17/12/2026).
- Licença: MIT, Copyright (c) 2026 Hallmark contributors (`LICENSE` desta pasta). Não é SaaS e não exige chave para o uso copiado.

## O que veio

`SKILL.md`, `references/**/*.md` (guias, gêneros, macroestruturas, 47 temas em `references/themes/*.md` e `index.json`), `scripts/sloplint.mjs` (linter local de "slop"), `scripts/sloplint-render.mjs`, `scripts/theme.mjs`, `scripts/photos.json` (dados) e o hook `padrao-agentes/hooks/hallmark-lint.mjs` (de `scripts/lint-hook.mjs`), ligado em `settings-plugins.json` (PostToolUse em Edit|Write|MultiEdit).

## Auditoria de execução

| Arquivo | Resultado |
|---|---|
| `scripts/sloplint.mjs` (231 KB) | Passa na varredura: sem `fetch`, `http`, `child_process`, `eval`/`new Function`; só lê arquivos do projeto e grava `.hallmark/` dentro do projeto (snapshot e `every.txt`). Importa `sloplint-render.mjs` só com `--render`. Leitura integral linha a linha não foi feita (4.4 mil linhas); a varredura de padrões perigosos e a execução sobre o fixture `slopped.html` (24 FAIL, saída coerente) foram feitas. |
| `scripts/sloplint-render.mjs` (100 KB) | Passa: renderiza com `puppeteer-core`/`puppeteer` se já instalado (não instala nada); `npm root -g` por `execSync` só para achar o puppeteer; o `fetch` dentro de `page.evaluate` roda na página local sobre as folhas de estilo dela. Sem puppeteer, o modo de renderização fica `off`. |
| `scripts/theme.mjs` | PATCH APLICADO. Tinha `photos --save`, que baixava imagens de `upload.wikimedia.org`. Trocado por mensagem de recusa (`saveDir` fixo vazio); o `fetch` restante ficou inalcançável. Resto: lê/grava `.hallmark/` e `tokens.css` no projeto. |
| `hooks/hallmark-lint.mjs` | Passa. Lê o JSON do hook (stdin), só age se o arquivo for html/css/jsx/tsx/vue/svelte/astro e tiver o carimbo "Hallmark" (ou `.hallmark/` acima), roda `sloplint.mjs` local (timeout 4 s) e devolve texto. Sem rede, sem escrita. PATCH: caminho do `sloplint.mjs` ajustado para `../skills/hallmark/scripts/` (a origem o procurava ao lado do hook). |
| `scripts/imagegen.mjs` | NÃO entra: envia prompt à API da Together AI (`api.together.xyz`) com `TOGETHER_API_KEY`. Rede e chave. |
| `scripts/install.mjs`, `install-hook.mjs` | NÃO entram: gravam em `~/.claude` (home do dev, fora do projeto). |
| `scripts/capture.mjs`, `picture.mjs`, `refcheck.mjs`, testes e `fixtures/` | NÃO entram: capturas e ferramentas de manutenção da própria skill (`picture.mjs` regera as imagens dos temas). |
| `references/themes/*.jpg`, `docs/`, `site/`, `eval/` | NÃO copiados (imagens e site de demonstração; 6 MB só de referências). |

## Notas de uso

- `SKILL.md` cita `imagegen.mjs`, `capture.mjs` e `install`: ignore os comandos, as imagens vêm do dono ou de banco licenciado. `photos.json` aponta fotos da Wikimedia Commons: não use hotlink em produção, baixe uma imagem licenciada e hospede no projeto.
- O hook é inerte em projeto que não use o carimbo Hallmark. O sloplint também pode ser rodado à mão: `node .claude/skills/hallmark/scripts/sloplint.mjs <arquivo> --genre <genero>`.
- Hallmark e o design system do projeto: o `docs/DESIGN-SYSTEM.md` manda (ver `ccma`).
