# Origem desta cópia (nota da Elkys, não faz parte da skill original)

- Origem: https://github.com/Leonxlnx/taste-skill (skill `design-taste-frontend`, "Taste Skill 2.6"). Licença MIT, Copyright (c) 2026 Leonxlnx (`LICENSE` desta pasta).
- Versão fixada: commit `bada7b70eb0c0f0d59ebfeac5c3022d54646b0eb` (clone raso de 17/12/2026).
- Veio: `SKILL.md` (reescrito, ver abaixo), `references/writing.md` e `references/craft.md`.

## Alterações da Elkys

- `SKILL.md`: removido o bloco `hooks: Stop` do cabeçalho, as chamadas `node "<skill>/scripts/..."` e os parágrafos que dependem dos scripts; mantidos os princípios (direção, construção, acabamento); acrescentada nota da Elkys e três marcadores de modo (portfólio, dashboard, interação).
- As demais 8 referências (`kit`, `perf`, `interactions`, `motion`, `layouts`, `icons`, `type-elements`, `frameworks`) não vieram: dependem dos scripts e dos assets.

## Auditoria de execução: NÃO ENTRA o hook Stop nem os scripts (pendente de decisão do dono)

| Item | Resultado |
|---|---|
| Hook `Stop` do `SKILL.md` | Roda `node gate.mjs --hook claude` ao fim de TODO turno (timeout de 600 s) procurando o arquivo em vários caminhos, inclusive `$HOME`. Local, mas executaria qualquer `gate.mjs` achado e abre Chrome. Não entra. |
| `scripts/` (5,1 MB, cerca de 200 arquivos `.mjs`; `consistency.mjs` tem 12 mil linhas) | Auditoria linha a linha NÃO foi possível. Varredura de padrões: rede só por `scripts/lib/net.mjs` (lista fixa de hosts: Wikimedia Commons, picsum.photos, cdn.jsdelivr.net, Overpass, Google Fonts/gstatic) e só por comando explícito (`photos.mjs`, `icons.mjs`, `type.mjs`, `bake.mjs`); `child_process` só em `lib/proc.mjs` (node, Chrome, ffmpeg, powershell/taskkill); servidor HTTP local em `lib/serve.mjs`. Baixar fontes do Google contraria a regra do projeto (fonte self-hosted). |
| `assets/` (111 MB), `library/` (2,7 MB), `tools/`, `subskills/` | Não copiados: o robô espelharia 111 MB em todo repositório, e os scripts dependem deles. |

Patch mínimo para incluir no futuro: copiar `scripts/` sem `photos.mjs`, `icons.mjs`, `type.mjs` e sem `lib/net.mjs`; trocar o hook por um `gate.mjs` local do projeto; instalar os 111 MB de assets só na máquina do dev (fora do espelho do robô); e fazer a auditoria completa dos scripts com `security-auditor` e varredura antes. Decisão do dono.
