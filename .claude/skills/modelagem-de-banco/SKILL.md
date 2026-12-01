---
name: modelagem-de-banco
description: Roteiro obrigatório para criar ou reestruturar tabela em qualquer projeto da Elkys - escolha do modelo estrutural (relacional, dimensional, documento, chave-valor, colunar, grafo, EAV) e as três etapas de modelagem (conceitual, lógica e física), cada uma documentada e aprovada antes da seguinte. Use ao criar tabela, coleção ou view, ao escrever migration que cria ou reestrutura tabela, ao revisar PR com migration, e quando pedirem "modelar", "criar tabela", "nova entidade" ou "mudar o banco".
---

# Modelagem de banco em três níveis

Toda tabela nasce do negócio, não da migration. Antes de qualquer `create table` (ou coleção,
índice de documento, bucket de chave-valor), o modelo passa por três etapas, nesta ordem, cada uma
escrita e aprovada antes da seguinte. Vale para todo projeto, SDK e template da Elkys.

A skill de banco do projeto (`<projeto>-banco`, por exemplo `elkys-banco`) manda no detalhe:
idioma, tipos, convenções e onde ficam os documentos. Esta skill manda no processo.

## Quando vale

| Alteração                                                                                                                   | O que é obrigatório                                                   |
| --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Tabela, coleção ou view nova (por menor que seja, inclusive configuração e ligação)                                           | Passo 0 e as três etapas                                              |
| Mudança de estrutura: juntar ou separar tabela, mudar cardinalidade, trocar enum por tabela, lista virar relacionamento     | Passo 0 e as três etapas, com o efeito na migração dos dados escrito |
| Coluna nova, índice, constraint ou política numa tabela que já existe                                                       | Atualizar o lógico e o físico da tabela no mesmo PR                   |
| Só dado (carga, correção de linha) ou função sem mudança de estrutura                                                       | Nada desta skill; segue o CCMA                                        |

"É só uma tabelinha" não é exceção: tabela sem modelagem é exatamente a que vira dívida.

## Passo 0: escolher o modelo estrutural

Escolha e escreva o porquê antes do conceitual. O padrão é **relacional**; os demais precisam de
motivo concreto.

| Modelo                                         | Use quando                                                                                       | Não use para                                                        |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| **Relacional** (tabelas e chaves)              | Sistema transacional, regra de integridade, relacionamento entre entidades. É o padrão           | -                                                                   |
| **Dimensional** (fato e dimensão, estrela)     | Análise e BI sobre volume grande, separado do transacional (esquema ou banco próprio)            | Tela do sistema; antes disso, view ou view materializada resolvem   |
| **Documento** (JSON, `jsonb`)                  | Payload externo guardado como veio, foto histórica (antes e depois), estrutura lida sempre inteira | Dado que é filtrado, ligado ou validado campo a campo               |
| **Chave-valor**                                | Configuração, cache, sessão, contador, linha única de parâmetros                                 | Entidade de negócio                                                 |
| **Colunar** e **grafo**                        | Analítico em larga escala; relacionamento de muitos saltos (rede, recomendação)                  | Projeto que um relacional com índice atende                         |
| **EAV, hierárquico, rede, orientado a objetos** | Só com justificativa escrita e aprovada (atributos definidos pelo usuário em tempo de execução) | Atalho para "não sei as colunas ainda"                              |

Proibidos por padrão, porque tiram a integridade do banco: **EAV**, **lista de ids** (`uuid[]`,
array em JSON) no lugar de tabela de ligação, e **referência polimórfica** (`tipo` + `id` sem
chave estrangeira) fora de trilha de auditoria ou de eventos. Quem precisar de um deles registra a
exceção e a razão no lógico.

## Etapa 1: conceitual

Skill de apoio: `conceptual-modeling`. O negócio sem tecnologia: alguém do negócio precisa
conseguir ler e dizer "está certo".

- Entidades, com o **critério de identidade** (o que torna duas coisas a mesma).
- Relacionamentos com nome que se lê em voz alta, **cardinalidade** e **participação**.
- Especialização (disjunta ou sobreposta, total ou parcial) e agregação ou composição.
- Regras de negócio que o modelo carrega.
- Sem tabela, coluna, chave, tipo ou índice.
- **Aprovação:** o dono do negócio confirma, com pelo menos um cenário negativo. Pergunta em
  aberto fica em aberto e escrita; não se decide sozinho.

## Etapa 2: lógica e normalização

Skills de apoio: `relational-database-design`, `entity-relationship-modeling` e
`data-modeling-fundamentals`. Ainda sem SGBD específico.

- Tabelas, atributos, chave primária, chaves candidatas e estrangeiras.
- Relacionamento 1:N com a chave do lado N; N:N com tabela de ligação.
- **Regra de exclusão** de cada chave estrangeira (restringir, cascata, anular) e por quê.
- Integridade nas quatro camadas: domínio, entidade, referencial e regra de negócio, dizendo
  onde cada regra mora (constraint, trigger, aplicação).
- **Normalização** com as dependências funcionais: até a 3FN, ou BCNF quando possível.
  Toda desnormalização vai justificada (desempenho de consulta, foto histórica) com o mecanismo
  que mantém a cópia correta.
- Diagrama ER (mermaid) da parte nova e de como ela se liga ao resto.

## Etapa 3: física

Skills de apoio: `postgresql-table-design` (Postgres), `supabase-postgres-best-practices`
(Supabase) e o checklist de `database-schema-designer` (ignore os exemplos de outro SGBD).

- Tipos reais: data e hora com fuso, dinheiro em decimal exato, texto com limite por constraint.
- Constraints: `not null`, `check`, `unique`, chave estrangeira com a regra de exclusão do lógico.
- **Índices:** toda chave estrangeira indexada; índice para cada consulta frequente, justificado.
- **Particionamento:** decidir e escrever. Só para tabela de volume grande ou com retenção por
  data; o normal é "não particiona", e isso também se escreve.
- Permissão: RLS ou equivalente, negar por padrão, menor privilégio.
- Triggers, funções e jobs que a tabela traz, e a **reversão** da migration, testada.
- A migration sai do **único repositório dono daquele banco**. Dois repositórios aplicando
  migration no mesmo banco geram um histórico que nenhum dos dois reproduz.
- A versão da migration é maior que a última já aplicada naquele banco (o momento real, se ele já
  for maior) e nunca repete número de outra migration: versão repetida faz uma das duas ficar
  aplicada sem registro. Migration aplicada não se edita: a correção é outra migration.
- Antes do primeiro `push` de uma migration nova, confira o histórico do banco (`migration list`
  ou equivalente): versão que só existe no banco ou só no repositório é divergência, e se resolve
  antes de aplicar qualquer coisa.

## Onde fica escrito

O projeto define o lugar (a skill `<projeto>-banco` manda). Sem definição, use
`docs/banco/01-conceitual.md`, `02-logico.md` e `03-fisico.md`, com uma seção por domínio. A parte
nova entra como seção nesses arquivos, não em documento solto; a migration cita a seção.

## Como entra no CCMA

- Criar ou reestruturar tabela é superfície sensível (schema): **nível 3**.
- O `planner` entrega o passo 0 e as três etapas (ou aponta onde já estão aprovadas) antes do código.
- O `reviewer` **bloqueia** migration que cria ou reestrutura tabela sem o passo 0 e as três etapas
  documentadas no mesmo PR ou já mergeadas, e trata documentação defasada em relação à migration
  como achado "Deveria corrigir".
- Uma etapa por vez: o lógico só começa com o conceitual aprovado; a migration, com o físico.

## Conferência rápida (antes de abrir o PR)

- [ ] Modelo estrutural escolhido e justificado (passo 0)
- [ ] Conceitual: identidade, relacionamentos com nome, cardinalidade, aprovação do dono
- [ ] Lógico: chaves, regra de exclusão, integridade, forma normal e desnormalização justificada
- [ ] Físico: tipos, constraints, índice em toda FK, particionamento decidido, permissão, reversão
- [ ] Sem EAV, lista de ids ou referência polimórfica fora de trilha, salvo exceção registrada
- [ ] Documentos atualizados no mesmo PR da migration
