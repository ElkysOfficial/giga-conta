# Origem desta cópia (nota da Elkys, não faz parte da skill original)

- Origem: https://github.com/obra/superpowers (v7.1.0), pasta `skills/brainstorming`.
- Versão fixada: commit `522986dabe61efd8bee711a6ffe30df679cf6195` (clone raso de 17/12/2026).
- Licença: MIT (Copyright Jesse Vincent e colaboradores; texto em `skills/brainstorming/LICENSE-superpowers`).
- Lido por inteiro por auditoria somente leitura. Sem hook, sem script copiado, sem rede, sem escrita fora do projeto nos arquivos copiados.
Veio `SKILL.md` e `builder-check-prompt.md`.

## Alterações da Elkys
- Descrição deixa de ser "MUST use" e passa a gatilho opcional (nível 0 da ccma fica fora). Removido o `git add/commit` automático do documento de design (commit só se o dono pedir). Removida a seção "Visual Companion" (servidor HTTP local, `start-server.sh`). Nota da Elkys no topo.

## O que ficou de fora
Scripts (`*.sh`, `scripts/`, `.ts` de exemplo), o servidor do visual companion, e as skills irmãs `executing-plans`, `subagent-driven-development`, `using-git-worktrees`, `finishing-a-development-branch`, `using-superpowers` (hook de sessão que obriga uso de skills), `writing-skills` e `diagnosing-superpowers`. Referências a elas dentro do texto são dica; a `ccma` manda.
