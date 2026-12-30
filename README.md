# Guia prático de uso das skills

Guia rápido para decidir qual skill usar em cada tipo de tarefa, priorizando agilidade em uma única sessão (especialmente no Antigravity com Orchestrator) sem abrir mão de rigor quando o risco exige.

## Princípio geral

- **Padrão:** trabalhe em **uma sessão só** usando o Orchestrator (modelo planejador forte + modelo executor rápido no mesmo histórico).
- **No `AGENTS.md` global:** deixe apenas regras invariantes (como usar `commit-the-changes` e nunca commitar ou dar push sem pedido explícito). Não transforme skills de fluxo em esteira obrigatória para toda tarefa.
- **No dia a dia:** escolha as skills **sob demanda**, conforme o risco da mudança.

## Os 3 fluxos recomendados

### 1. Fluxo leve (infra, config, ajustes simples ou refatoração já coberta)

1. Alinhe o desenho em 1 turno de conversa.
2. Aprove para o Orchestrator executar na mesma sessão (com os sensores do repositório).
3. Quando pedir commit, `commit-the-changes` entra automaticamente pelo `AGENTS.md`.

### 2. Fluxo comportamental (feature nova, bug ou lacunas de cobertura)

1. **Dúvida de negócio ou design:** use `/grill-me` (do Antigravity) para fechar decisões em perguntas curtas.
2. **Bordas sutis de estado, tempo, contrato ou risco de teste fraco:** use `/plan-behavioral-acceptance` para definir exemplos concretos, fontes e o que realmente prova cada critério (direto no chat, sem criar ExecPlan).
3. **Execução em TDD estrito:** ao aprovar, dispare explicitamente `/tdd-behavior-autonomous-quiet` (por exemplo: *"aprovo, execute com `/tdd-behavior-autonomous-quiet`"*).
4. **Commit:** peça o commit normalmente (`commit-the-changes` já cuida do padrão do repositório).

> **Atenção ao combinar `/plan-behavioral-acceptance` + `/tdd-behavior-autonomous-quiet` no Orchestrator:**
> `/plan-behavioral-acceptance` define **o quê** testar e como provar, mas não impõe ciclos red, green e refactor. Pedir `/tdd-behavior-autonomous-quiet` na hora de aprovar garante que o planejador passe uma **fila ordenada de comportamentos** para o executor rodar um ciclo por vez, em vez de empacotar todas as edições em um lote único.

### 3. Fluxo reforçado (mudança grande em vários módulos)

Use a mesma base do fluxo comportamental e, depois que tudo ficar verde (antes de commitar ou abrir PR), acione sob demanda:

- `/refactor-design` para caçar e corrigir riscos estruturais preservando o comportamento;
- *"faz uma revisão fria do `git diff` com um subagente somente leitura"* quando quiser o olhar sem viés de quem não escreveu o código, sem abrir outra sessão.

## Mesma sessão vs. nova sessão vs. handoff

- **Fique na mesma sessão:** durante todo o ciclo de uma mesma entrega (alinhar, implementar, ajustar, revisar, commitar e abrir PR).
- **Abra sessão nova (ou rode `/compact`):** ao encerrar um PR e começar outra frente, ou quando o histórico acumular ruído antigo demais.
- **Use duas sessões manuais (`plan-handoff` + `review-handoff`):** apenas quando quiser cruzar ferramentas ou sessões separadas de propósito, não como fluxo padrão no Antigravity.

## Catálogo das skills deste repositório

| Skill | Para que serve | Quando usar |
|---|---|---|
| [`commit-the-changes`](commit-the-changes/SKILL.md) | Infere o estilo do histórico e cria commits limpos seguindo `AGENTS.md`. | Sempre ao commitar (regra global no `AGENTS.md`). |
| [`create-git-branch`](create-git-branch/SKILL.md) | Escolhe e cria uma branch segura antes de editar a partir da branch padrão. | Ao iniciar trabalho que altera código a partir de `main`/`master`. |
| [`plan-behavioral-acceptance`](plan-behavioral-acceptance/SKILL.md) | Fecha critérios comportamentais ancorados em fontes e valida se o teste realmente prova o comportamento. | Antes de implementar regras com estado, tempo, compatibilidade ou risco de teste verde fraco. |
| [`tdd-behavior-autonomous-quiet`](tdd-behavior-autonomous-quiet/SKILL.md) | Conduz TDD comportamental autônomo (um comportamento por ciclo, saída enxuta, sem testes de detalhe interno). | Ao implementar comportamento novo, corrigir bug ou fechar lacunas de teste. |
| [`refactor-design`](refactor-design/SKILL.md) | Revisa riscos estruturais em código já verde e aplica refatorações preservando comportamento. | Depois de concluir uma implementação verde em mudanças maiores. |
| [`heavy-scripts`](heavy-scripts/SKILL.md) | Faz scripts pesados rodarem em um grupo de CPU próprio e dividirem a CPU por igual com os outros projetos. | Ao criar, mudar ou rodar checks completos, suítes de teste, builds e mutação (regra global no `AGENTS.md`). |
| [`specify-issue`](specify-issue/SKILL.md) | Produz ou revisa especificação normativa completa em `.agent/specifications/`. | Quando um requisito complexo precisa de especificação formal antes de planejar. |
| [`walk-through-commit-tests`](walk-through-commit-tests/SKILL.md) | Explica os testes (e o diff de produção) de um commit ou PR um por vez, pausando para aprovação. | Quando quiser estudar ou revisar os testes de uma entrega passo a passo. |
| [`restructure-documentation`](restructure-documentation/SKILL.md) | Audita e reorganiza um conjunto existente de documentos por público, jornada e fonte canônica. | Quando a documentação de um projeto cresceu demais, duplicou regras ou perdeu navegação. |
| [`implement-execplan`](implement-execplan/SKILL.md) | Cria, mantém e executa ExecPlans autocontidos em disco. | Apenas em trabalhos muito grandes, arriscados ou sensíveis a troca de sessão. |
| [`plan-handoff`](plan-handoff/SKILL.md) | Planeja um ExecPlan em `.agent/execplans/` e gera o texto de handoff para outra sessão executar. | Manual (`/plan-handoff`), só quando for delegar a execução para outra sessão ou ferramenta. |
| [`review-handoff`](review-handoff/SKILL.md) | Audita somente leitura o diff entregue por outra sessão contra o ExecPlan. | Manual (`/review-handoff`), apenas como par do `plan-handoff`. |
