---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos últimos exercícios, você pediu ao agente de nuvem do Copilot que assumisse três tarefas separadas voltadas a melhorar a experiência do usuário e adicionar funcionalidades. Embora o agente de nuvem opere de forma assíncrona e autônoma, a capacidade de monitorar essas tarefas continua importante.

Há várias ferramentas disponíveis para gerenciar tarefas atribuídas ao agente de nuvem, incluindo [a página de agentes][agents-page] no GitHub.com. Nesse centro de comando, você pode ver todas as tarefas de agentes com pull requests (PRs) abertos. É possível explorar as operações realizadas e até orientar uma sessão em andamento para ajudar a direcionar o trabalho.

Nesta lição, você vai:

- explorar a página de agentes para monitorar tarefas do agente de nuvem;
- orientar uma sessão em andamento para solicitar uma funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a tarefa de criar um modo de alto contraste, a equipe percebeu que seria uma boa oportunidade para adicionar também um modo claro. Como o trabalho já incluía atualizar o estilo do site e adicionar controles de alternância, parecia lógico incluir essa funcionalidade. Você quer orientar o trabalho do agente para que ele adicione o modo claro além do alto contraste.

## Revisar as tarefas do agente de nuvem do Copilot

Vamos verificar o status atual de todas as tarefas atribuídas ao agente de nuvem do Copilot.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas, no painel principal e no painel esquerdo. Você deverá ver as tarefas que atribuiu ao Copilot, incluindo:
    - Atualização da documentação do código.
    - Geração de APIs para modificar jogos.
    - Adição de um modo de alto contraste ao site.
3. Selecione uma das tarefas em execução. Revise as etapas realizadas pelo Copilot. Elas podem incluir:
    - Fazer o checkout do código do repositório.
    - Criar o ambiente para o Copilot trabalhar.
    - Configurar servidores MCP.
    - Executar várias etapas para concluir a tarefa atribuída.

> [!NOTE]
> As etapas exatas variam conforme o estado do trabalho do Copilot e a abordagem utilizada.

4. Observe também o painel de pull request (PR) à direita. Ele permite ver o PR e os arquivos alterados para monitoramento adicional.

## Orientar o agente de nuvem

Agora que você viu as tarefas ativas, vamos pedir ao Copilot que inclua o controle do modo claro enquanto ele trabalha no modo de alto contraste.

1. Selecione a sessão relacionada à adição do modo de alto contraste. O título exato pode variar conforme o nome usado pelo Copilot e o estado atual do trabalho.

    ![Sessão de acessibilidade no centro de comando](../../../_images/ex6-accessibility-session.png)

2. Observe a sessão por alguns minutos, até indicar que a configuração foi concluída e que o trabalho começou. Você saberá que isso aconteceu quando começar a ver mensagens semelhantes às abaixo.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione o seguinte prompt:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de tela da tarefa do agente de nuvem na página de agentes com a caixa de diálogo de orientação da sessão ativa destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece o prompt e o incorpora ao fluxo.

## Deixar o Copilot fazer o trabalho

Como antes, o Copilot começará a trabalhar na tarefa atualizada! Ele incorporará a nova solicitação ao fluxo depois de concluir a etapa específica em que estava trabalhando quando você enviou a mensagem.

Como antes, isso levará alguns minutos, portanto é um bom momento para pausar e refletir sobre tudo que você aprendeu e explorou até agora.

## Resumo e próximos passos

Esta lição apresentou a página de agentes do Copilot, seu centro central para monitorar e orientar tarefas do agente de nuvem do GitHub Copilot. Com este centro de comando, você pode acompanhar todas as tarefas ativas e concluídas, revisar o trabalho realizado e até redirecionar tarefas em andamento para ajustar o escopo ou fornecer orientação adicional.

Você explorou estes conceitos:

- explorou o centro de comando e a página de agentes para monitorar tarefas do agente de nuvem;
- redirecionou uma sessão em andamento para solicitar uma funcionalidade adicional.

Com o Copilot concluindo o trabalho nos recursos de acessibilidade, agora podemos direcionar nossa atenção para [iterar nos pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
