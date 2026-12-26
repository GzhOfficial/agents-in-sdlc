---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de iniciar os exercícios do VS Code, você precisa preparar tudo. Criará sua própria cópia do repositório Tailspin Toys, iniciará um [codespace][codespaces] para trabalhar nele e confirmará que o GitHub Copilot Chat está funcionando no editor.

## Configurar o repositório do laboratório

Para criar uma cópia do repositório do código que você produzirá, crie uma instância a partir do [template][template-repository]. A nova instância conterá todos os arquivos necessários para o laboratório, e você a usará durante os exercícios.

1. Em uma nova janela do navegador, navegue até o [template da Tailspin Toys][tailspin-template].
2. Crie sua própria cópia do repositório selecionando o botão **Use este template** na página do repositório do laboratório. Depois, selecione **Create a new repository**.

    ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver participando do workshop como parte de um evento organizado pelo GitHub ou pela Microsoft, siga as instruções fornecidas pelos mentores. Caso contrário, crie o novo repositório em uma organização na qual tenha acesso ao GitHub Copilot.

    ![Configurações de entrada do repositório de template](../../../_images/ex0-repository-settings.png)

4. Anote o caminho do repositório criado (**organization-or-user-name/repository-name**), pois você o usará novamente no laboratório.

> [!NOTE]
> **Seu backlog está pronto**
>
> Quando você cria o repositório a partir do template, um backlog de issues do GitHub é criado automaticamente. Você trabalhará a partir dessas issues durante todo o workshop — não precisará criar nada manualmente.
## Criar um codespace

Em seguida, você usará um codespace para concluir os exercícios do laboratório.

[GitHub Codespaces][codespaces] é um ambiente de desenvolvimento baseado na nuvem que permite escrever, executar e depurar código diretamente no navegador. Ele oferece um IDE completo com suporte a várias linguagens de programação, extensões e ferramentas.

1. Navegue até o repositório recém-criado.
2. Selecione o botão verde **Code**.

    ![Selecionar o botão Code](../../../_images/ex0-code-button.png)

3. Selecione a guia **Codespaces** e o botão **+** para criar um novo Codespace.

    ![Criar um novo codespace](../../../_images/ex0-create-codespace.png)

A criação do codespace pode levar vários minutos, embora seja muito mais rápido do que instalar manualmente todos os serviços! Você pode usar esse tempo para explorar outros recursos do GitHub Copilot, aos quais voltaremos em seguida.

> [!CAUTION]
> Você retornará ao codespace em um exercício futuro. Por enquanto, deixe-o aberto em uma guia do navegador.

> [!NOTE]
> Este workshop foi criado para ser executado em um codespace ou em um [dev container][dev-containers] local. Ambos garantem que o ambiente tenha todos os pré-requisitos necessários instalados para uma experiência tranquila. Se preferir executar localmente, abra o repositório clonado no VS Code e selecione **Reopen in Container** quando solicitado — o VS Code criará o mesmo dev container usado pelo codespace.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
## Usar o GitHub Copilot Chat e o modo agente

Para acessar o modo agente do GitHub Copilot Chat, você precisa ter a extensão GitHub Copilot Chat instalada no IDE, o que já deve ser o caso se estiver usando um GitHub Codespace.

> [!TIP]
> Se não tiver a extensão GitHub Copilot Chat instalada, você pode [instalá-la a partir do Visual Studio Code Marketplace][copilot-chat-extension]. Ou abra a visualização Extensões no Visual Studio Code, procure por **GitHub Copilot Chat** e selecione **Install**.

Depois de instalar a extensão, pode ser necessário autenticar sua conta do GitHub para habilitá-la.

1. Retorne ao codespace.
2. Se ainda não vir o Copilot Chat no lado direito do editor, selecione o ícone do **Copilot Chat** na parte superior do codespace.
3. Digite uma mensagem como "Hello world" na janela do Copilot Chat e pressione Enter. Isso deve ativar o Copilot Chat.
4. Como alternativa, se você não estiver autenticado, receberá uma solicitação para entrar na sua conta do GitHub. Siga as instruções para autenticar.

    ![Exemplo de prompt de autenticação do Copilot Chat](../../../_images/ex1-copilot-authentication.png)

5. Após a autenticação, você verá a janela do Copilot Chat.

## Resumo

Parabéns, você criou uma cópia do repositório do laboratório! Também iniciou o processo de criação do seu codespace, que usará quando começar a escrever código.

## Próximo passo

Vamos começar a colocar o Copilot para trabalhar. Continue para o [Exercício 1 - Instruções personalizadas][next-lesson], onde você ensinará as convenções do projeto ao Copilot.

## Recursos

- [Visão geral do GitHub Codespaces][codespaces]
- [Criar um repositório a partir de um template][template-repository]
- [Introdução ao Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
