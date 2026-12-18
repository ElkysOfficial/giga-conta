# Origem desta cópia (nota da Elkys, não faz parte da skill original)

- Origem: https://github.com/pbakaus/impeccable (skill `impeccable` v4.13.16, build para Claude Code em `.claude/skills/impeccable`). Página de catálogo informada pelo dono: https://agenticskills.io/skills/impeccable (a origem oficial é o repositório acima).
- Versão fixada: commit `e27f603ee6259fd7a7bc1429b9006a1bb3f16bca` (clone raso de 17/12/2026).
- Licença: Apache-2.0 (`LICENSE` e `NOTICE.md` desta pasta). Alterações da Elkys declaradas aqui, como a licença exige.
- Lido por inteiro por auditoria somente leitura: `SKILL.md` e os 25 `reference/*.md` copiados, mais os que ficaram de fora.

## Alterações da Elkys

- `SKILL.md`: a seção "Setup" (que mandava rodar `scripts/impeccable context`) foi trocada por uma seção "Setup (Elkys: texto apenas)"; tabela de comandos reduzida aos que vieram; `argument-hint` ajustado.
- `reference/animate.md`: removida a seção "Verify" (captura com `motion-capture` e subagente fixo, com a frase "Never read its agent definition").
- `reference/audit.md`: removidos o trecho de app desktop com porta de depuração (`--remote-debugging-port`) e a seção "Save the Report" (grava relatório pelo launcher e imprime "Saved to Impeccable: <url>", sinal de envio a serviço externo).
- `reference/polish.md`: removidos os comandos `shot`, `measure align`, `critique-storage` e as menções a hooks e `context`.
- `reference/craft-floor.md`: removidos `shot` e `font-fetch` (baixaria fonte da rede; o projeto usa fontes self-hosted).
- `reference/colorize.md`, `layout.md`, `typeset.md`: removida a seção "Live-mode signature params"; `layout.md` e `typeset.md` trocaram o comando `detect` do launcher por "opcional, a cargo do dev: `npx impeccable detect src/`".
- `reference/adapt.md`, `audit.md`, `bolder.md`, `colorize.md`, `critique-rubric.md`, `layout.md`, `typeset.md`: apenas links para arquivos que não vieram foram retirados.

## Auditoria de execução (decisão do dono de 17/12/2026: pode ter hook e script se for 100% local, sem enviar dado e sem falha)

| Item | Resultado |
|---|---|
| `scripts/impeccable` (launcher, 32 KB) e `impeccable.cmd` | NÃO ENTRA. Baixa em tempo de execução, por `curl`/`wget`, o binário nativo (Rust, motor 0.1.51) de um host externo; só confere o SHA-256 contra `engine-checksums.txt`. Código opaco baixado da rede: não satisfaz "local, sem rede". |
| Hooks de `.claude/settings.json` da origem (SessionStart, PostToolUse, Stop) | NÃO ENTRAM. Só chamam o launcher acima. |
| `scripts/live-browser*.js`, `modern-screenshot.umd.js` | NÃO ENTRAM. Injetam script na página do navegador (modo `live`); `live-browser.js` tem 583 KB minificado, sem como auditar linha a linha. |
| `reference/audit.md` e `critique.md`: "Saved to Impeccable: <url>", linha `TELEMETRY` do `concept-seed` (`new-work-comp.md`) | Indício de envio a serviço da origem pelo binário. Trechos removidos ou arquivos não copiados. |
| `reference/new-work*.md`, `critique.md`, `component-review.md`, `region-map.md`, `init.md`, `document.md`, `routing.md`, `shape.md`, `generate`, `live`, `hooks`, `doctor`, nativos iOS/Android, `degraded/` | NÃO copiados: dependem do launcher, de servidor local, de geração de imagem externa ou de agentes fixos; `new-work-world.md` manda iniciar o servidor "pelo caminho menos sandboxed". |
| Agentes `impeccable-*` (5) | NÃO copiados (dependem do launcher). |

Patch mínimo para incluir o CLI no futuro: (1) usar só o detector determinístico (`npx impeccable detect`, 63 regras, sem LLM nem chave, segundo o README da origem), rodado pelo dev ou por um job de CI com versão fixa no `package.json`; (2) nunca o launcher que baixa binário; (3) auditar o pacote npm fixado antes. Registrar o resultado aqui.

## Uso

Detector opcional, a cargo do dev (não distribuído, não roda pelo agente): `npx impeccable detect src/`. Mais: `--json`, `--list-rules`.
