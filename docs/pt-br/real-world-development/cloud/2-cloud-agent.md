---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Provavelmente, poucas organizações — ou nenhuma — não enfrentam problemas de dívida técnica. Isso pode incluir vulnerabilidades de segurança não resolvidas, código legado que precisa ser atualizado ou solicitações de recursos que ficaram no backlog por falta de tempo. O agente de nuvem do GitHub Copilot foi criado para executar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Depois que o agente conclui o trabalho, ele gera um PR em rascunho pronto para revisão por um desenvolvedor humano. Isso permite delegar tarefas tediosas e acelerar o desenvolvimento, além de liberar os desenvolvedores para se concentrar em iniciativas mais amplas.

Você explorará os seguintes recursos com o agente de nuvem do Copilot:

- personalizar o ambiente usado para gerar código;
- garantir que as operações sejam realizadas com segurança;
- entender a importância de issues claramente delimitadas;
- atribuir issues ao Copilot.

## Cenários

A Tailspin Toys quer resolver parte de sua dívida técnica. Os contratados inicialmente responsáveis pela primeira versão do site deixaram a documentação em estado ruim — e você perceberá que ela está completamente ausente. Como primeiro passo, a empresa quer que comentários TSDoc sejam adicionados a todas as funções exportadas do aplicativo.

Além disso, a equipe de design está pronta para melhorar a descoberta de jogos. Eles querem que a página de detalhes de cada jogo mostre jogos relacionados — outros títulos da mesma categoria — para que as pessoas possam continuar navegando. Eles não precisam de uma implementação totalmente finalizada ainda; querem algo utilizável para testes de aceitação da experiência. Isso é um bloqueador, mas há issues com prioridade maior no momento.

São exemplos de tarefas que podem ser facilmente adiadas e são adequadas para o agente de nuvem do Copilot. Ele poderá trabalhar nelas de forma assíncrona, permitindo que o desenvolvedor faça outras tarefas e retorne para revisar o trabalho do Copilot e confirmar que está tudo certo.
## Apresentando o agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, assim como um desenvolvedor humano. Assim como no trabalho com uma pessoa desenvolvedora, isso pode ser feito de várias formas, incluindo a [atribuição de uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot criará um pull request em rascunho para acompanhar o progresso, configurará um ambiente e começará a trabalhar na tarefa. Você pode acompanhar a sessão do Copilot enquanto ela está em execução ou depois da conclusão. Quando estiver pronto para revisar a solução proposta, o Copilot o marcará no pull request!
## A importância de instruções bem delimitadas

Não existe mágica no GitHub Copilot — você não pode dispensar o raciocínio. Até operações aparentemente simples ganham complexidade quando você explora suas camadas, por isso [delimite cuidadosamente as tarefas do agente de nuvem do Copilot][cloud-agent-best-practices]. Trate-o como um copiloto de IA: trabalhe em etapas, aprenda, experimente e adapte. Os fundamentos do desenvolvimento de software não mudam com a IA generativa.

## Instruções personalizadas neste repositório

Os exercícios anteriores apresentaram instruções personalizadas e como elas orientam o Copilot. Se você já realizou o exercício prático de instruções personalizadas, viu `.github/copilot-instructions.md` em ação; caso contrário, este é um bom momento para dar uma olhada rápida. Antes de atribuir trabalho ao agente de nuvem, faça uma leitura dos arquivos de instruções já incluídos neste repositório para observar seus efeitos posteriormente.

Abra os arquivos a seguir na interface web do GitHub ou em um codespace já em execução:

- `.github/copilot-instructions.md` — revise a seção **Code standards**, especialmente as expectativas para convenções TypeScript e comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` — observe o frontmatter `applyTo`, que delimita essas instruções aos arquivos `**/*.test.ts`.

Quando você atribuir a issue `Code lacks documentation` ao agente de nuvem na próxima seção, observe no pull request resultante os comentários TSDoc, as convenções TypeScript e os cabeçalhos de comentários — eles vêm desses arquivos de instruções. Voltaremos a destacar isso ao revisar PRs em uma lição posterior.

## Configurar o ambiente de desenvolvimento do agente de nuvem do Copilot

Criar código, independentemente de quem esteja envolvido, geralmente exige um ambiente específico e scripts de configuração. Isso também vale ao atribuir tarefas ao Copilot, que executa tarefas de forma semelhante à de uma pessoa de engenharia de software.

O agente de nuvem usa [GitHub Actions][github-actions] como ambiente. Você pode personalizar esse ambiente criando um [workflow de configuração especial][setup-workflow], configurado no arquivo `.github/workflows/copilot-setup-steps.yml`, para executá-lo antes de o agente começar. Isso permite que ele tenha acesso às ferramentas e dependências necessárias. O ambiente já foi pré-configurado para o laboratório e permite ao Copilot acessar Node.js, as dependências do projeto, navegadores para testes ponta a ponta e o banco SQLite migrado e populado para o único aplicativo Astro:

```yaml
name: "Copilot Setup Steps"

# Permite testar as etapas de configuração na guia "Actions" do repositório
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Define as permissões mínimas necessárias para suas etapas. O Copilot receberá seu próprio token para as operações.
    permissions:
      # Para clonar o repositório como parte das etapas de configuração, por exemplo para instalar dependências, será necessária a permissão `contents: read`. Se você não fizer isso nas etapas, o Copilot clonará o repositório automaticamente depois que elas forem concluídas.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuração do frontend/aplicativo - Node.js (o aplicativo inteiro agora usa Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migre e popule o banco SQLite local para que builds e testes tenham dados.
      - name: Set up the database
        run: npm run db:setup
```

O arquivo parece outro workflow do GitHub, mas tem alguns pontos importantes:

- Ele contém um único job chamado `copilot-setup-steps`. Este job é executado no GitHub Actions antes o Copilot começar a trabalhar no pull request.
- Observe o gatilho `workflow_dispatch`, que permite executar o workflow manualmente na guia **Actions** do repositório. Isso é útil para testar se o workflow funciona sem esperar o Copilot executá-lo.

## Adicionar documentação

Embora todos compreendam a importância da documentação, muitos projetos têm informações desatualizadas ou não têm documentação nenhuma. Esse tipo de dívida técnica geralmente fica sem solução, reduzindo a produtividade e dificultando a manutenção do código ou a integração de novos desenvolvedores à equipe. Felizmente, o Copilot se destaca na criação de documentação, e esta é uma issue adequada para o agente de nuvem. Ele trabalhará em segundo plano para gerar a documentação necessária. Em um exercício futuro, você retornará para revisar o trabalho.

1. Acesse seu repositório em github.com em uma nova guia do navegador.
2. Selecione a guia **Issues**.
3. Selecione **New issue** para abrir a caixa de nova issue.
4. Selecione **Blank issue** para criar uma issue em branco.
5. Defina o **Title** como `Code lacks documentation`.
6. Defina a **Description** como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecione **Create** para criar a issue.
8. À direita, selecione **Assign to Copilot** para abrir a caixa de atribuição.

  ![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

  ![Detalhes da atribuição do Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecione a guia **Pull Requests**.
11. Abra o novo pull request gerado, cujo título será semelhante a `[WIP]: Code lacks documentation`. Se nenhum PR aparecer na lista, aguarde um instante e atualize a janela.
12. Depois de alguns minutos, o Copilot deverá criar uma lista de tarefas.

> [!NOTE]
> A lista de tarefas do Copilot pode levar vários minutos para aparecer no PR. O Copilot está criando o ambiente (executando o workflow destacado anteriormente), analisando o projeto e determinando a melhor abordagem para resolver o problema.

13. Revise a lista e as tarefas que ele realizará.
14. Role a linha do tempo do pull request e veja uma atualização indicando que o Copilot começou a trabalhar.
15. Selecione o botão **View session**.

  ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Pode ser necessário atualizar a janela para ver o indicador atualizado.

16. Observe que você pode percorrer a sessão ao vivo e ver como o Copilot resolve o problema. Isso inclui explorar o código e entender o estado, pausar para pensar e decidir o plano adequado e criar código.

Isso provavelmente levará vários minutos. Um dos principais objetivos do agente de nuvem do Copilot é permitir que ele execute tarefas de forma assíncrona, liberando-nos para focar em outras atividades. Vamos aproveitar esse recurso atribuindo outra tarefa ao agente de nuvem e, ao mesmo tempo, criar código para adicionar recursos ao aplicativo.

## Adicionar uma seção de jogos relacionados à página de detalhes

Como destacado, uma das grandes vantagens do agente de nuvem do Copilot é a capacidade de dividir o trabalho: você pode focar em um conjunto de tarefas enquanto ele trabalha em outro. Embora adicionar uma seção de jogos relacionados para a equipe de design talvez não leve muito tempo, esse tempo poderia ser usado em outras tarefas. Vamos atribuí-la ao agente de nuvem!

1. Retorne ao repositório em github.com.
2. Selecione a guia **Issues**.
3. Selecione **New issue** para abrir a caixa de nova issue.
4. Selecione **Blank issue**.
5. Defina o **Title** como `Show related games on the game details page`.
6. Defina a **Description** como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.

  ![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

Pouco depois, você verá um conjunto de 👀 no primeiro comentário da issue, indicando que o Copilot está trabalhando!

![O Copilot usa o emoji de olhos para indicar que está trabalhando na issue](../../../_images/ex4-issue-eyes-emoji.png)

O Copilot está trabalhando diligentemente na segunda solicitação! Ele funciona de forma semelhante a uma pessoa desenvolvedora, portanto não é necessário monitorá-lo continuamente; basta revisar o trabalho depois de concluído. Agora vamos criar e usar agentes personalizados.

## Resumo e próximos passos

Esta lição apresentou o [agente de nuvem do GitHub Copilot][copilot-agents]. Com ele, você pode atribuir issues ao Copilot para execução assíncrona. É possível usar o Copilot para resolver dívida técnica, criar novos recursos ou migrar código entre frameworks.

Você explorou estes conceitos:

- personalizar o ambiente usado para gerar código;
- garantir que as operações sejam realizadas com segurança;
- entender a importância de issues claramente delimitadas;
- atribuir issues ao Copilot.

Com o agente de nuvem trabalhando em segundo plano, podemos agora criar e usar agentes personalizados. [O agente de nuvem também pode usar servidores MCP][cloud-agent-mcp] e tem instruções personalizadas disponíveis, que exploramos nos módulos anteriores.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas do workflow de configuração do agente de nuvem do Copilot][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
