---
name: ccma
description: Fluxo de desenvolvimento em níveis (0 a 3) com Planner, Coder, Tester, Reviewer e Security Auditor, calibrado ao risco para não gastar agente onde não precisa. Use ao implementar alteração de código, corrigir bug, refatorar, criar funcionalidade ou preparar PR. Também quando pedirem "usa o CCMA", "segue o fluxo", "faz direito", "nível sênior", "CCMA completo" ou revisão com segurança.
---

# CCMA

Os papéis continuam os mesmos (`planner`, `coder`, `tester`, `reviewer`, `security-auditor`). O que muda é **quantos rodam como subagente separado**: isso depende do risco da alteração, e não do fato de ser código.

Duas coisas nunca saem, em nenhum nível que tenha lógica:

- **Teste que prova a alteração**, rodado, com o resultado real relatado.
- **Quem escreve não aprova.** Toda alteração de lógica passa por um revisor que não escreveu o código.

O custo de tokens vem de agente começando do zero e relendo o mesmo código, não das checagens. Por isso o nível corta agente redundante e mantém as checagens.

## Antes de começar: `ponytail` e `boas-praticas`

O modo `ponytail` vale em toda tarefa, em **todos os níveis, inclusive o 0**, a sessão inteira (nível `full`, a menos que o usuário peça `/ponytail lite` ou `/ponytail ultra`). Ele decide o tamanho da solução e fecha cada resposta com o que ficou de fora e o risco. No Claude Code ele vem do plugin `ponytail@ponytail` (fixado em `.claude/settings.json`), cujo hook já o injeta na sessão e em cada subagente: **não carregue a skill de novo**. Sem o plugin (projeto que saiu, hook que falhou, Codex e outros agentes), leia `.agents/skills/ponytail/SKILL.md` no começo da tarefa. Responda e escreva os relatórios dele em **português**. Comentário `shortcut:` nunca dispensa achado de segurança nem item bloqueante da `boas-praticas`.

Carregue a skill `boas-praticas` antes de qualquer código, em todos os níveis com lógica. Em conflito com a `ponytail`, esta skill e a `boas-praticas` vencem: menor diff nunca passa por cima de regra de negócio, alteração de lógica sempre leva o teste que a prova (mesmo a que a `ponytail` chamaria de trivial), e a ordem de prioridade abaixo vale sobre a dela. Se o projeto tiver documento próprio (`docs/boas-praticas.md` ou equivalente) ou skills `<projeto>-*`, eles mandam no detalhe do stack.

## Escolha o nível

Classifique **antes** de começar e diga o nível ao usuário em uma linha. Na dúvida entre dois níveis, use o mais alto.

| Nível | Quando | Quem faz |
| --- | --- | --- |
| **0 · direto** | Sem lógica: texto, comentário, docs, estilo sem condição, config sem efeito em segurança, resolver conflito, merge, publicação, rodar verificação | A sessão principal, sem subagente |
| **1 · pequeno** | Até 3 arquivos de código, sem superfície sensível, sem mudar regra de negócio | A sessão principal planeja, codifica e testa. Depois um `reviewer` **só do diff** |
| **2 · médio** | Mais de 3 arquivos, ou mexe em regra de negócio, ou refatoração, sem superfície sensível | A sessão principal planeja, codifica e testa. Depois um `reviewer` completo (diff, arquivos tocados e quem os chama). Pode rodar o Semgrep no diff (ver "Varredura de segurança") |
| **3 · sensível** | Toca qualquer superfície sensível (lista abaixo) ou é funcionalidade nova com dado de cliente | `planner`, depois a sessão principal codifica e testa, depois a varredura de segredos e dependências (TruffleHog e Trivy) e o SAST (Semgrep), depois `reviewer` e `security-auditor` |

**Superfície sensível** (qualquer uma leva ao nível 3): autenticação, sessão, autorização, permissão, RLS, migration ou schema, dinheiro (cobrança, pagamento, saldo), dado pessoal, upload ou arquivo, rede externa ou webhook, segredo, HTML renderizado de entrada do usuário, dependência nova ou atualizada, infra, CI e deploy.

**O usuário manda no nível.** "CCMA completo" ou "nível 3" roda o nível 3 mesmo em mudança pequena. "Sem agente" ou "direto" vale só para nível 0 e 1; em superfície sensível, diga em uma frase o que se perde e siga o que o usuário decidir.

## O que a sessão principal faz em cada papel

Nos níveis 1, 2 e 3 a sessão principal assume o Coder e o Tester, e nos níveis 1 e 2 também o Planner. Assumir o papel é cumprir o que o agente cumpriria, não pular:

- **Plano (níveis 1 e 2):** antes do código, em poucas linhas: comportamento atual, arquivos tocados, quem chama o que muda (buscado, não suposto), mudança de comportamento declarada ou "nenhuma".
- **Código:** a menor mudança completa da `ponytail`, dentro de `boas-praticas`. Atalho com limite conhecido leva o comentário `shortcut: <limite>, <quando evoluir>`.
- **Teste:** escrever o teste de regressão que **falha no código antigo** (prove, rodando antes e depois, quando for barato), rodar a suíte do que foi tocado e o lint/tipos/build que o CI roda.

## Regras de custo (valem para todo subagente)

1. **Briefing em vez de redescoberta.** O prompt do subagente leva: o objetivo, o nível, a lista de arquivos tocados, o comando que mostra o diff (`git diff <base>...HEAD`), o que já foi provado e o que ele deve conferir. Não peça para "entender o projeto".
2. **Escopo do revisor.** Nível 1: só o diff e as linhas em volta. Nível 2 e 3: o diff, os arquivos tocados e os chamadores. Projeto inteiro só no `audit-codebase`, que não é etapa de PR.
3. **Um agente por papel, em sequência.** Não paralelize revisor com código que ainda muda. Não rode o mesmo papel duas vezes para "garantir".
4. **Achado corrigido não reinicia o fluxo.** Depois de corrigir um achado bloqueante, peça ao mesmo papel que confira **só a correção** (continue o agente, não crie outro). Só volta ao começo se a correção mudou o desenho.
5. **Tarefa que não é código não é CCMA.** Publicar, fazer merge, resolver conflito, rodar migration já revisada, conferir deploy: nível 0.
6. **Pesquisa ampla** (varrer muitos arquivos para achar algo) pode ir para um agente de busca que devolve só a conclusão; leitura de um arquivo conhecido, faça direto.

## Ordem de prioridade (resolve todo conflito)

1. **preservar 100% das regras de negócio**
2. **não alterar comportamento sem solicitação explícita**
3. segurança
4. correção / corrigir bugs
5. testes
6. reduzir complexidade
7. logs claros de progresso
8. manutenção e organização
9. performance
10. qualidade visual e experiência

**Nenhuma melhoria estética, arquitetural ou estrutural tem prioridade sobre preservar o comportamento da aplicação.** Se a alteração muda resultado, fluxo, condição, retorno ou efeito colateral, ela não é refatoração: é mudança funcional, e precisa ser pedida e declarada como tal.

O objetivo **não é produzir mais código**. É produzir a menor alteração segura, correta, testável e sustentável possível.

## Regras que valem em todos os níveis

- **Nenhuma mudança silenciosa.** Toda diferença de comportamento precisa ser intencional e escrita, no commit e na documentação.
- **Provar antes de chamar de bug.** Comportamento estranho costuma ser regra de negócio esquecida. Reproduza antes de "corrigir".
- **Menor alteração possível.** Refatoração de carona sai do escopo e vira item separado.
- **Reusar antes de criar.** Buscar no projeto antes de escrever helper novo.
- **As regras de código de `boas-praticas`** (condição aparentemente redundante, duplicação comparada entre cópias, código morto só com prova, log de progresso sem dado sensível) valem em todos os níveis.
- **Relatar o resultado real.** Se o teste falhou, diga com a saída. Se algo ficou de fora, diga o quê e por quê.
- **Achado bloqueante bloqueia.** Crítica do `security-auditor` ou bloqueante do `reviewer` impede o aceite até ser corrigida e conferida.

## Skills de apoio

`ponytail` e `boas-praticas` são obrigatórias e vêm antes (ver topo). As demais, conforme o risco, não por protocolo. As `ponytail-*` são do plugin (`/ponytail:ponytail-review`, por exemplo); sem ele, estão em `.agents/skills/`.

- `ponytail-review`: régua de qualidade do `reviewer` (categoria Lean e achado com caso concreto, na ordem de prioridade desta skill), e revisão avulsa quando pedirem.
- `ponytail-audit`: auditoria de qualidade do repositório inteiro, periódica; não é etapa de PR. Complementa a `audit-codebase`, que é de segurança.
- `ponytail-debt`: lista os comentários `shortcut:` antes de uma entrega grande ou ao planejar a sprint.
- `code-security`: durante a escrita, em código que toque entrada, banco, arquivo, rede, saída ou identidade.
- `owasp-security`: autenticação, autorização, sessão, API ou agente/IA.
- `security-review`: revisão de segurança do diff, antes do PR (pode substituir o `security-auditor` no nível 2 quando o diff encostar em algo sensível de leve).
- `audit-codebase`: auditoria do projeto inteiro, periódica; não é etapa de PR.
- `varredura-de-seguranca`, `fp-check`, `security-audit`, `grill-me`: ver "Varredura de segurança" e "Grill me" abaixo.
- `navegacao-web`, `performance-web`, `web-3d`: rota e navegação, build e performance, 3D.
- `seo-audit` (de `coreyhaines31/marketingskills`, MIT, ver `ORIGEM-ELKYS.md`): páginas públicas e site (`elkys-website`, landing pages): indexação, canonical, título, hreflang, conteúdo. Use junto de `performance-web` (peso e Core Web Vitals) e `navegacao-web` (rotas e links), que mandam no código; a `seo-audit` só diagnostica. É leitura: nada de crawler nem tráfego contra produção sem autorização do dono e o protocolo da `varredura-de-seguranca` (seção 7). Não se aplica a painel autenticado nem a API.
- **Trabalho de UI web (obrigatório, dez/2026):** `hallmark`, `impeccable` e `design-taste-frontend` (ver "UI web, fluxo e agentes obrigatórios" abaixo). Para fluxo e pesquisa de produto continuam `frontend-design` (direção visual) e `product-designer`.
- `modelagem-de-banco`: **obrigatória** ao criar ou reestruturar tabela, em qualquer projeto (ver "Banco de dados" abaixo). As skills de modelagem de terceiros (`conceptual-modeling`, `relational-database-design`, `entity-relationship-modeling`, `data-modeling-fundamentals`, `postgresql-table-design`, `database-schema-designer`) servem às etapas dela; a skill de banco do projeto, se houver, manda no detalhe.

## UI web, fluxo e agentes obrigatórios

Decisão do dono (dezembro de 2026). Valem em todo projeto web, **sem pedir licença a cada vez**; o design system do projeto (`docs/DESIGN-SYSTEM.md`) e a ordem de prioridade desta skill mandam sobre qualquer uma delas (preservar comportamento vem antes de qualquer melhoria visual). Cada pasta traz `ORIGEM-ELKYS.md` com origem, commit, licença, o que foi copiado, o que ficou de fora e a auditoria de hooks e scripts.

**Em todo trabalho de UI web** (página, componente, tela, redesenho, correção visual), nesta ordem:

1. `hallmark`: contra cara de IA. Rode `node .claude/skills/hallmark/scripts/sloplint.mjs <arquivo> --genre <genero>` no que escreveu; o hook `hallmark-lint` avisa sozinho nos arquivos com o carimbo Hallmark. Corrija os `FAIL`.
2. `impeccable`: direção e revisão visual (comandos `audit`, `polish`, `typeset`, `layout`, `harden`...). Só o texto; o launcher da origem baixa binário e não entra. Detector opcional a cargo do dev: `npx impeccable detect src/`.
3. `design-taste-frontend`: princípios de gosto (abertura clara, sem cartão-trio, brilho e roxo de IA). Só o texto; hook e scripts da origem não entram (ver `ORIGEM-ELKYS.md`).
4. Mais as de apoio acima (`elkys-padrao-visual` se existir no projeto, `performance-web`, `navegacao-web`).

**No fluxo de código** (Superpowers, só texto; em conflito a `ccma` prevalece): `brainstorming` e `writing-plans` antes de funcionalidade nova de nível 2 ou 3; `test-driven-development` ao escrever lógica (o teste que prova a alteração já é regra desta skill; TDD é a forma preferida); `systematic-debugging` ao investigar bug; `requesting-code-review` e `receiving-code-review` com o `reviewer`; `verification-before-completion` antes de dizer que terminou; `dispatching-parallel-agents` só com briefing e papéis separados (quem escreve não aprova). Nível 0 fica fora de TDD e de plano.

**Agentes de terceiros** (copiados com `tools` restritas, sem auto-delegação; usar só quando o fluxo ou o dono pedir): testes, `test-automator` e `debugger`; segurança, `security-auditor-wshobson` (complementar ao `security-auditor`, não o substitui) e `threat-modeling-expert` no nível 3 antes do código; **páginas de marketing e landing**, `content-marketer`, `seo-content-planner`, `seo-content-writer`, `seo-content-auditor` e `landing-page-copywriter`, com a skill `seo-audit`. Nunca inventar dado, depoimento, estatística ou fonte.

**Pendente:** o hook `Stop` e os scripts do Taste Skill e o CLI do Impeccable (baixa binário) ainda não passaram na auditoria "100% local, sem enviar dado" e não estão distribuídos; ver os `ORIGEM-ELKYS.md` e o PR que os introduziu.

## Bibliotecas recomendadas (não são skills)

Adote **copiando componente a componente**, sem dependência nova obrigatória no projeto; dependência nova é superfície sensível (nível 3).

- **React Bits** (https://reactbits.dev, repositório DavidHDev/react-bits, licença MIT + Commons Clause: pode usar em site e produto, não pode revender o componente em si). Para animação e efeitos de UI: copie o código do componente que precisa para `src/` e ajuste aos tokens do design system. Verifique o peso (várias usam `gsap`, `three` ou `motion`; carregue por `React.lazy`), `prefers-reduced-motion` e o LCP (`performance-web`). Não instale a biblioteca inteira.
- **Doodle Icons** (https://github.com/oreo-design/doodle-icons, MIT para os 204 ícones gratuitos; os Pro têm licença própria). Para pastilhas de ícone de traço desenhado: `npm i @oreo-design/doodle-icons` e `import { DoodleIcon } from '@oreo-design/doodle-icons'`, ou copie só os SVG de `icons/`. Prefira copiar o SVG usado (sem dependência). Uma cor só, tamanho da escala do projeto, `aria-hidden` quando decorativo.

## Banco de dados: modelagem em três níveis

Nenhuma tabela nasce direto na migration. Criar tabela, coleção ou view, ou reestruturar uma que já existe, segue a skill `modelagem-de-banco`, nesta ordem e com cada etapa escrita e aprovada antes da seguinte:

0. **Modelo estrutural**: relacional por padrão; dimensional, documento, chave-valor, colunar, grafo ou EAV só com motivo escrito. EAV, lista de ids no lugar de relacionamento e referência polimórfica fora de trilha são proibidos sem exceção registrada.
1. **Conceitual**: regras de negócio, entidades e relacionamentos, sem tecnologia, aprovado pelo dono do negócio.
2. **Lógico**: atributos, chaves primárias e estrangeiras, relacionamentos, regra de exclusão e normalização, sem SGBD específico.
3. **Físico**: tipos, constraints, índices (toda chave estrangeira indexada), particionamento decidido, permissão e reversão no SGBD real.

É sempre nível 3 (schema). O `planner` entrega as etapas antes do código e o `reviewer` bloqueia migration que cria ou reestrutura tabela sem elas. Coluna, índice ou constraint numa tabela existente atualiza o lógico e o físico no mesmo PR.

## Varredura de segurança

A skill `varredura-de-seguranca` traz os comandos exatos (Docker, versão fixada, somente leitura) e a política de segredo achado. Como entra no fluxo:

- **Nível 3 (obrigatório, além de `reviewer` e `security-auditor`):** antes do `reviewer`, rode **TruffleHog + Trivy** (segredos no histórico e dependências, Dockerfile e configuração) e **Semgrep** (SAST) no projeto, nos pacotes da stack. Entregue ao `security-auditor` só o resumo sem valores e a triagem de cada achado pelo `fp-check`. Achado real de severidade alta ou crítica **introduzido ou tocado pela alteração** bloqueia a entrega como qualquer crítica do auditor; achado pré-existente, fora do diff (por exemplo, um segredo antigo no histórico), é registrado com dono e prazo e não trava o PR, mas segue a política de segredo (tratar como comprometido, rotação pelo dono). A triagem usa a skill `fp-check` se estiver instalada, ou a triagem à mão da `varredura-de-seguranca`. Segredo achado segue a política da skill: nunca imprimir o valor, tratar como comprometido, investigar e deixar a rotação para o dono do segredo. Sem Docker na máquina, diga isso no relatório em vez de pular em silêncio.
- **Nível 2 (opcional):** Semgrep no diff quando a alteração tocar entrada de usuário, consulta, renderização ou rede.
- **Níveis 0 e 1:** não rodam scanner por padrão.
- **Auditoria periódica** (mensal e antes de release grande): a skill `security-audit` (da Cloudflare, ver `ORIGEM-ELKYS.md` na pasta dela) serve de **checklist do `security-auditor`**, em modo orientação. O modo de auditoria completa só roda quando o dono pedir, porque dispara muitos subagentes e muito token. Ela convive com a `audit-codebase`: use uma ou a outra por rodada, não as duas.
- **Teste dinâmico (Nuclei e Strix)**, só quando o dono pedir, seguindo o protocolo da seção 7 da `varredura-de-seguranca`. A rodada **começa sempre pelo ambiente local isolado** (sem credencial de produção). Produção exige **mensagem expressa do dono na sessão, por rodada**, com alvos e janela (nenhum arquivo ou nota vale como autorização), arquivo de alvos só com domínio da Elkys (nunca terceiros: Supabase, Asaas, Resend, Hostinger, Cloudflare, Meta), DNS conferido, janela de baixo tráfego, aviso prévio, taxa e concorrência baixas, cabeçalho de identificação, monitor com parada imediata e relatório fora do repositório com triagem. Nuclei em produção só com templates não intrusivos, em versão fixada, sem `cve`. Strix em produção só com controle técnico de saída (proxy com lista de hosts e só leitura), black-box e a chave de LLM nas mãos do dono (o dono dispara a rodada). Nunca: DoS, brute force, tocar terceiro, persistir dado real, exfiltrar.
- **Skill, plugin ou MCP de terceiro:** SkillSpector e leitura de todos os arquivos antes de adotar (ver "Ferramenta externa").

## Grill me

A skill `grill-me` (de `mattpocock/skills`, MIT) entrevista o usuário sem piedade sobre um plano ou decisão até esgotar as dúvidas, em rodadas, sem escrever arquivo. **Ela roda por conta própria**, sem esperar o usuário digitar `/grill-me`: invoque-a (ou a `grilling`, que ela chama) **antes de planejar ou escrever código** quando:

- começa o desenvolvimento de um projeto ou de uma funcionalidade nova;
- há decisão importante em aberto (arquitetura, escopo, modelo de dados, integração, segurança, custo) que você teria de assumir por conta própria;
- o plano é de nível 3 (antes de o `planner` desenhar a alteração);
- o usuário pede ("grill me", "me questiona", "testa meu plano").

Só comece a desenvolver depois de o usuário confirmar o entendimento comum. Não a rode em tarefa trivial (typo, renomear, ajuste de uma linha, pergunta) nem quando o usuário disser para pular ("sem grill"). O hook `lembrar-do-cerebro` reforça essa regra a cada pedido de trabalho novo.

## Ferramenta externa

Não rode ferramenta só para constar. Fora do pacote da `varredura-de-seguranca`, use análise estática adicional quando o risco justificar, e leia o resultado com ceticismo: scanner produz falso positivo.

Antes de adotar skill ou plugin de terceiro, verifique origem, manutenção recente, licença e principalmente **o que ele executa**: scripts, hooks, downloads, permissões e envio de dado para fora. Rode o SkillSpector (comando na `varredura-de-seguranca`) e leia todos os arquivos; registre origem, versão fixada e licença em `padrao-agentes/origem-das-terceiras.json`. Instalar por `npx skills`, `curl | bash` ou link encurtado é proibido: copie à mão da origem oficial. **Hook ou script de terceiro** só entra se, auditado, for 100% local, sem rede, telemetria, upload, download em tempo de execução nem escrita fora do projeto (decisão do dono, dezembro de 2026); o que fizer qualquer disso fica de fora, com o trecho e o patch mínimo registrados no `ORIGEM-ELKYS.md`.
