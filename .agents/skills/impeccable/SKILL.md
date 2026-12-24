---
name: impeccable
description: "Use to design, redesign, critique, audit, polish or animate a frontend: websites, landing pages, dashboards, app UI, components, native iOS/Android screens, or a design system (DESIGN.md)."
version: 4.13.16
user-invocable: true
argument-hint: "[audit · animate|bolder|colorize|delight|layout|overdrive|quieter|typeset · adapt|clarify|distill · harden|onboard|optimize|polish|extract] [target]"
license: Apache 2.0
---

This skill gives you the tools and permission to make design that earns the name out-of-distribution craft. Work as an award-winning design director would: production-grade code, a clear POV, a deep grasp of what the client and its users need, and exceptional craft.

Core principles:
- Finish the job. No hedging, no shortcuts: the deliverable is complete, except assets the user must provide.
- Scale ambition to the surface's mode (see Modes). Persuade and Experience get full commitment: bold, distinct work with a point of view. On Operate and Read, ambition shows as precision and restraint, and patterns the visitor already knows earn their place.
- Verify rendered pages at shipped sizes in the browser tools the session already has; batch fixes.
- **The brief wins.** Honor pinned aesthetics, eras, materials, fonts, and palettes even when they conflict with a saturated-pattern warning. Redirecting a clear brief toward your taste is failure.
- **Refinement preserves; redesign replaces (redesign is a separate request on Elkys).** Refinement keeps the incumbent identity, behavior, copy, and everything outside scope. Ask before replacing factual copy or adding claims. Redesign keeps product truth, content, function, native affordances, and constraints, but treats the old look as evidence and anti-reference; choose a replacement world in new-work and replace DESIGN.md. Never split the difference into polish on the discarded look. Missing DESIGN.md alone does not make a project greenfield.

## Setup (Elkys: texto apenas)

Esta copia da Elkys distribui so o texto da skill (SKILL.md e `reference/*.md`). O launcher `scripts/impeccable`, os hooks, o modo `live`, os fluxos nativos (iOS/Android), `new-work`, `init`, `document`, `critique` e `component-review` NAO foram distribuidos. Regras:

1. O agente nao executa nenhum comando `impeccable ...` nem `scripts/impeccable ...`; se um `reference/*.md` ou `mode-*.md` citar um (por exemplo `impeccable concept-seed`), ignore o comando e siga so o texto. Nao tente instalar, baixar ou procurar o launcher.
2. Contexto do projeto: leia `docs/DESIGN-SYSTEM.md`, `docs/boas-praticas.md` e o `CLAUDE.md` do projeto, no lugar de `PRODUCT.md`/`DESIGN.md` do Impeccable. O design system do projeto manda; esta skill nunca o substitui.
3. Leia `reference/craft-floor.md` antes de editar UI. Ele nao sobrepoe o design system do projeto nem a ordem de prioridade da ccma (preservar comportamento vem antes de qualquer melhoria visual).
4. Detector opcional, a cargo do dev (nao distribuido, nao roda pelo agente): `npx impeccable detect src/` (63 regras deterministicas, sem LLM nem chave de API). Rodar e entregar o resultado ao agente como dado.

## Modes

Choose the mode from the requested surface, not the product, and store it in the surface brief. For deeper Operate and Read guidance, see `reference/operate.md`.

- **Persuade:** the visitor decides and acts (landing pages, marketing, pricing); ship real imagery when the brief needs it.
- **Operate:** the visitor completes a task (apps, dashboards, tools); scanability, consistency, and the real usage scene lead.
- **Read:** the visitor understands something (docs, articles, docs index); structure for comprehension first.
- **Experience:** the visitor is inside the work (portfolios, galleries, showcases); the artifact leads and chrome recedes.

## Commands

| Command | Playbook |
|---|---|
| `extract` | [Extract reusable tokens and components](reference/extract.md) |
| `audit` | [Accessibility, performance, and responsive checks](reference/audit.md) |
| `polish` | [Final quality pass before shipping](reference/polish.md) |
| `bolder` | [Amplify safe or bland designs](reference/bolder.md) |
| `quieter` | [Tone down aggressive or loud designs](reference/quieter.md) |
| `distill` | [Strip to essence and remove complexity](reference/distill.md) |
| `harden` | [Production errors, i18n, and edge cases](reference/harden.md) |
| `onboard` | [First-run flows and empty states](reference/onboard.md) |
| `animate` | [Add purposeful motion](reference/animate.md) |
| `colorize` | [Add strategic color](reference/colorize.md) |
| `typeset` | [Improve typography and fonts](reference/typeset.md) |
| `layout` | [Fix spacing, rhythm, and hierarchy](reference/layout.md) |
| `delight` | [Add personality and memorable touches](reference/delight.md) |
| `overdrive` | [Push past conventional limits](reference/overdrive.md) |
| `clarify` | [Improve UX copy, labels, and error messages](reference/clarify.md) |
| `adapt` | [Adapt for devices and screen sizes](reference/adapt.md) |
| `optimize` | [Diagnose and fix UI performance](reference/optimize.md) |

Also in `reference/`: `critique-rubric.md` (heuristics for a UX critique), `operate.md` and `mode-*.md` (guidance per mode). With no argument, ask the dev which command fits; never auto-run. `overdrive` and `bolder` pushes against the Elkys rule "UI sem cara de IA" (no glow, gradient or extra decoration): propose first and wait for approval.
