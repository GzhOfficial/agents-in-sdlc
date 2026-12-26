---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Ao longo deste laboratório, você trabalhou com o GitHub Copilot em várias tarefas voltadas a melhorar a experiência do usuário e adicionar funcionalidades. Você pediu ao Copilot que adicionasse documentação ao código, criasse um recurso de jogos relacionados para a equipe de design iterar e implementasse recursos de acessibilidade, incluindo controles de alto contraste e modo claro. Vamos explorar as alterações de código e, se necessário, fornecer feedback ao Copilot para melhorar o trabalho.

### Cenário

Como já foi destacado muitas vezes, os fundamentos do design de software e do DevOps não mudam com a IA generativa. Sempre devemos revisar o código gerado e seguir nosso processo normal de DevOps. Com isso em mente, vamos revisar as sugestões do GitHub Copilot para criar a documentação, o recurso de jogos relacionados e os recursos de acessibilidade antes de ativar a revisão para o restante da equipe.
## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem do Copilot executa suas tarefas de forma assíncrona e sem supervisão, certas restrições de segurança foram implementadas para manter tudo seguro. Elas incluem:

- O Copilot tem apenas acesso de leitura ao repositório e acesso de escrita **somente** à branch que utilizará para o código.
- O agente de nuvem é executado dentro do GitHub Actions, em que cria um ambiente separado e temporário.
- Qualquer workflow do GitHub Actions exige aprovação humana antes da execução.
- [O acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), inclusive para servidores MCP.
## Revisar a documentação gerada

Vamos começar explorando o primeiro pull request (PR) gerado pelo agente de nuvem do GitHub Copilot — a adição de documentação ao código. Você realizará esta tarefa usando a interface padrão de PR no github.com.

> [!NOTE]
> Ao explorar o PR, talvez observe um aviso indicando que o GitHub Copilot foi bloqueado por um firewall. Isso **é esperado**, pois o Copilot tem acesso limitado a recursos externos por padrão, inclusive chamadas a servidores MCP externos. Se quiser, você pode [personalizar ou desativar o firewall do agente de nuvem do Copilot][agent-firewall].

1. Retorne ao repositório em github.com.
2. Selecione **Pull Requests** para abrir a lista de pull requests.
3. Abra o pull request com título semelhante a **Add missing documentation** ou algo mais específico.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request exibirá o indicador **[WIP]**. Nesse caso, aguarde a conclusão do trabalho. Isso pode levar alguns minutos; use esse tempo para fazer uma pausa ou refletir sobre tudo que aprendeu.

4. Depois que o pull request estiver pronto, selecione a guia **Files changed** e revise as alterações.

    ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Explore o código atualizado, que inclui os novos comentários TSDoc e outras documentações. As alterações exatas podem variar.

    Ao examinar as alterações, procure comentários TSDoc, convenções TypeScript e cabeçalhos de comentários. Eles vêm dos arquivos de instruções personalizados revisados no início do Exercício 2.

6. Depois de revisar as atualizações e confirmar que estão corretas, retorne à guia **Conversation** e role a página.
7. Você verá um indicador indicando que alguns workflows aguardam aprovação.
8. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)
9. Os workflows entrarão na fila na seção de checks do pull request. Com sorte, os checks do único aplicativo Astro passarão. Isso pode levar alguns minutos.

## Solicitar alterações ao GitHub Copilot

Trabalhar com o Copilot em um pull request não é apenas uma via de mão única. Você também pode marcar o Copilot em comentários — como faria com outros membros da equipe — no pull request ou em comentários inline no código. O Copilot verá esses comentários e iniciará outra sessão para atendê-los. Como os resultados são não determinísticos, não podemos fornecer um texto prescritivo do que solicitar. Algumas ideias de alterações incluem:

- Adicionar cabeçalhos de comentários no início de cada arquivo de código, com uma breve descrição da finalidade.
- Adicionar comentários TSDoc a arquivos TypeScript e Astro.
- Criar um README descrevendo a estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada e marque **@copilot**, como faria com qualquer usuário. Use uma das ideias acima ou outra melhoria que queira ver no código.
2. Selecione **View Session** para acompanhar o trabalho do Copilot. Observe que ele inicia uma nova sessão para fazer as atualizações.
3. Selecione **Back to pull request** para retornar ao pull request.

    ![Retornar ao pull request](../../../_images/ex7-back-to-pr.png)

4. Quando o Copilot concluir as alterações, um novo commit aparecerá no pull request.
5. Selecione a guia **Files changed** para revisar as alterações.

Você pode continuar iterando até ficar satisfeito. Quando estiver pronto, converta o PR de rascunho para pronto para revisão e mescle-o à branch main.

![Converter PR em pronto](../../../_images/ex7-ready-for-review.png)

## Revisar o recurso de jogos relacionados

Vamos retornar ao PR criado pelo Copilot para resolver a issue sobre mostrar jogos relacionados na página de detalhes.

1. Retorne ao repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Selecione o PR com título semelhante a **Show related games on the game details page** ou algo mais específico.
4. Selecione a guia **Files changed** para revisar o código gerado.
5. Depois de revisar as atualizações e confirmar que estão corretas, retorne à guia **Conversation** e role a página.
6. Você verá um indicador informando que alguns workflows aguardam aprovação.
7. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)
8. Os workflows entrarão na fila na seção de checks do pull request. Com sorte, os checks do único aplicativo Astro passarão. Isso pode levar alguns minutos.
9. **Opcional:** Você pode mudar para essa branch em seu Codespace e testar manualmente o recurso de jogos relacionados. Acesse o Codespace, abra o terminal e execute:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

O Copilot criou o recurso de jogos relacionados! Como antes, você pode trabalhar iterativamente com ele para solicitar atualizações. Por exemplo, talvez queira pedir que ele ajuste a quantidade de jogos relacionados exibidos ou que adicione cabeçalhos de comentários e comentários TSDoc — lembre-se de que isso foi atribuído **antes** de você atualizar as instruções personalizadas. Como antes, faça essas solicitações adicionando um novo comentário na guia **Conversation**; o Copilot iniciará uma nova sessão.

## Revisar os recursos de acessibilidade

Por fim, vamos revisar os recursos de acessibilidade implementados pelo agente personalizado de acessibilidade. Este PR deverá incluir o modo de alto contraste atribuído no Exercício 3 e o modo claro solicitado no centro de comando no Exercício 4.

1. Retorne ao repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Selecione o PR com título semelhante a **Add high contrast mode to website** ou algo mais específico.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request exibirá o indicador **[WIP]**. Nesse caso, aguarde a conclusão do trabalho.

4. Selecione a guia **Files changed** para revisar o código gerado.
5. Revise a implementação, prestando atenção especial a:
   - Os componentes de interface dos controles para alternar os modos;
   - O uso do armazenamento local para persistir as preferências do usuário;
   - As alterações de CSS ou estilos dos modos de alto contraste e claro;
   - Os atributos de acessibilidade (rótulos ARIA, navegação por teclado etc.);
   - Qualquer código JavaScript/TypeScript que gerencie a alternância de modos.

6. Depois de revisar as atualizações e confirmar que estão corretas, retorne à guia **Conversation** e role a página.
7. Você verá um indicador informando que alguns workflows aguardam aprovação.
8. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)
9. Os workflows entrarão na fila na seção de checks do pull request. Com sorte, os checks do único aplicativo Astro passarão.
10. **Opcional:** Você pode mudar para essa branch no Codespace e testar manualmente os recursos de acessibilidade. Acesse o Codespace, abra o terminal e execute:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Em seguida, inicie o aplicativo e teste no navegador os controles de alto contraste e modo claro para confirmar que funcionam como esperado e persistem após recarregar a página.

Observe como o agente personalizado de acessibilidade ajudou a orientar o Copilot para implementar esses recursos seguindo as melhores práticas de acessibilidade. Se encontrar alguma questão ou melhoria, marque **@copilot** em um comentário para solicitar atualizações, como fez nos PRs anteriores.

## Exercício opcional — continue delegando

O agente de nuvem funciona melhor quando você pode entregar itens reais do backlog e direcionar sua atenção para outro lugar. Para criar o hábito, registre algumas issues no repositório e atribua-as ao Copilot. Algumas ideias:

- Criar um formulário de interesse de apoiadores na página de detalhes do jogo.
- Implementar paginação na lista de jogos.
- Adicionar validação de entrada e tratamento de erros às funções auxiliares de acesso a dados.

## Resumo

Você concluiu o ambiente do agente de nuvem. Ao longo destas lições, você:

- **Inspecionou os arquivos de instruções personalizados fornecidos por este repositório** para ver seus efeitos na saída do agente de nuvem.
- **Atribuiu issues ao agente de nuvem do Copilot** e acompanhou a configuração do ambiente, o planejamento e a execução assíncrona.
- **Criou e usou um agente personalizado** de acessibilidade para adicionar os modos de alto contraste e claro.
- **Usou a página de agentes do Copilot como centro de comando** para monitorar e orientar a sessão de acessibilidade em andamento.
- **Revisou e iterou nos pull requests do agente de nuvem**, marcando `@copilot` para solicitar alterações e aprovando workflows.

## Revisão e próximos passos

Você concluiu o ambiente do agente de nuvem. Se quiser continuar explorando, os outros ambientes complementam o que você praticou aqui:

- 🖥️ **[Ambiente de VS Code](../../vscode/)** — explore o modo de agente do Copilot Chat e a integração MCP diretamente no IDE.
- 💻 **[Ambiente de CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com os modos Plan e Autopilot, skills de agentes, um agente personalizado de QA, MCP do Playwright, Agent Merge e uma ponte opcional `/delegate` para o agente de nuvem.

No seu próprio repositório, experimente estas ideias:

- Atribuir ao agente de nuvem uma issue de refatoração ou cobertura de testes.
- Criar um agente personalizado para outra área.
- Configurar `copilot-setup-steps.yml` para outra pilha.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas do workflow de configuração do agente de nuvem do Copilot][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem do Copilot][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
