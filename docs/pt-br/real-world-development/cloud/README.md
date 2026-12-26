---
slug: pt-br/real-world-development/cloud
title: "Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O **[agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** permite que o GitHub Copilot trabalhe de forma assíncrona na nuvem. Você atribui trabalho no GitHub, e o agente de nuvem o pega em segundo plano — explorando o repositório, fazendo alterações e abrindo um pull request — enquanto você fica livre para fazer outras coisas.

Nestes exercícios, você adicionará instruções personalizadas que o agente de nuvem seguirá, atribuirá uma issue do GitHub e permitirá que ele implemente o trabalho. Você revisará o trabalho e usará agentes personalizados para moldar sua abordagem, acompanhará e orientará sessões no painel de agentes e terminará revisando seus pull requests e iterando sobre os resultados.

## Exercícios

| Exercício | Tema | Descrição |
|-----------|------|-----------|
| [0. Pré-requisitos][ex0] | Configuração | Criar seu repositório e codespace |
| [1. Instruções personalizadas][ex1] | Contexto | Adicionar instruções personalizadas que o agente de nuvem seguirá |
| [2. Agente de nuvem][ex2] | Agente assíncrono | Atribuir issues ao agente de nuvem do Copilot |
| [3. Agentes personalizados][ex3] | Agentes especializados | Revisar e usar agentes personalizados |
| [4. Gerenciar agentes][ex4] | Monitoramento | Monitorar e orientar sessões de agentes |
| [5. Iteração][ex5] | Revisão | Revisar PRs, iterar sobre o trabalho do Copilot e escolher próximos passos |

## Pré-requisitos

Antes de participar deste workshop, confirme que você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] O agente de nuvem do Copilot habilitado para sua conta ou organização

> [!TIP]
> Não tem plano pago? Estudantes verificados podem obter o GitHub Copilot gratuitamente pelo [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui os recursos de agente, MCP, revisão de código e Copilot CLI usados neste workshop — para que você possa concluir todos os exercícios com ele.

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> O agente de nuvem está disponível nos planos **Copilot Student, Pro, Pro+, Business e Enterprise** — todos, exceto o Copilot Free. No Copilot Business ou Enterprise, um administrador precisa habilitá-lo para sua organização.

> [!NOTE]
> O MCP não é abordado neste formato. Para explorar o uso de servidores MCP com o Copilot, consulte o [formato de CLI](../cli/) ou o [formato de VS Code](../vscode/).

## Começar

**[Começar pelo Exercício 0: Pré-requisitos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
