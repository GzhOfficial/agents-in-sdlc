---
title: "Lição 8 - Criar e mesclar o PR do recurso"
description: "Revise a filtragem, as instruções, a atualização da habilidade, o perfil de QA e os testes juntos; depois crie um PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Sua implementação de filtragem, atualizações das instruções, atualização da habilidade, perfil de garantia de qualidade (QA) e testes estão salvos em um branch. Agora é hora de revisá-los juntos e abrir um pull request. Você mesclou o pull request (PR) das classificações por estrelas manualmente; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, separaríamos o recurso, as atualizações das instruções, a atualização da habilidade e o agente de QA em vários PRs. Para simplificar o workshop, você manteve todo o fluxo de filtragem e qualidade em uma conversa e um branch, e todo esse trabalho será incluído neste PR.

Nesta lição, você vai:

- aprender o que é Agent Merge e como ele automatiza o ciclo de vida da mesclagem.
- inspecionar a alteração completa do recurso e as evidências de verificação.
- criar o PR da filtragem.
- habilitar o Agent Merge somente depois da revisão e confirmar que o PR foi mesclado.

## Cenário

Durante todo o fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar um recurso. Agora, a Tailspin Toys deseja automatizar o restante do trabalho do PR mantendo a autorização da mesclagem sob o controle da pessoa desenvolvedora.

## Introdução ao Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para concluir um pull request. Quando habilitado, o Copilot resolve o que está bloqueando o PR — corrige verificações falhas de integração contínua (CI), responde a comentários de revisão e faz rebase quando necessário — e depois habilita o auto-merge do GitHub, quando permitido pelo repositório.

Até agora, você selecionou **Merge pull request** manualmente. O Agent Merge pode assumir essa responsabilidade. Revise o trabalho e confirme que ele está pronto antes de habilitar o Agent Merge.

## Usar o Agent Merge para gerenciar o PR

Com todo o código criado, vamos revisar o conjunto, criar o PR e permitir que o Agent Merge gerencie o restante do processo.

1. Retorne ao seu Codespace.
2. Abra o diálogo do agente digitando `/agent`.
3. Selecione **Default** na lista e pressione <kbd>Enter</kbd>.
4. Crie um novo PR usando o comando `/pr create`.
5. Ative o agent merge com `/pr agentmerge`.
6. O Copilot acompanhará o processo de integração contínua no PR. Quando tudo for concluído, ele realizará a mesclagem.
7. Confirme que você recebeu uma mensagem do Copilot semelhante a "PR #14 was squash-merged successfully."

> [!IMPORTANT]
> O Agent Merge não ignora aprovações obrigatórias, proteção de branches, filas de mesclagem, configurações do repositório ou permissões ausentes. Se houver bloqueio, leia o motivo informado e conclua a mesclagem revisada manualmente quando seu repositório permitir.

## Resumo e próximos passos

Você automatizou várias partes do processo de desenvolvimento, incluindo geração de código, testes e validação e, agora, o processo de pull request. Você:

- aprendeu o que é Agent Merge e como ele automatiza o ciclo de vida da mesclagem;
- inspecionou a alteração completa do recurso e as evidências de verificação;
- criou o PR da filtragem;
- habilitou o Agent Merge somente após a revisão e confirmou que o PR foi mesclado.

Em seguida, você [explorará outros comandos de barra úteis do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional para a nuvem.

## Recursos

- [Gerenciar pull requests com o Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
