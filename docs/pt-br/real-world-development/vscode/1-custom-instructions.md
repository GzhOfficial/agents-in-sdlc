---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo de agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa precisa ser feita de determinada forma — ou há informações de contexto que o Copilot deve conhecer — você precisa garantir que esse contexto esteja acessível. Uma das principais maneiras de compartilhar contexto específico é por meio de [arquivos de instruções][instruction-files], que orientam a geração de código.

Neste exercício, você vai:

- explorar como contexto específico do projeto, diretrizes de programação e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo por caminho;
- gerar a primeira fatia de dados para filtragem (um helper de publishers) com as instruções *atuais*;
- adicionar um novo padrão global ao `.github/copilot-instructions.md`;
- executar novamente o mesmo prompt e observar o código gerado adotar o novo padrão;
- registrar o commit da atualização das instruções e da fatia de filtragem em `main`, para que o Copilot possa usar a orientação atualizada no próximo exercício.

> [!CAUTION]
> O código gerado pode divergir de alguns padrões definidos. O Copilot não é determinístico. O objetivo deste exercício é observar a *mudança de tendência* no comportamento depois da atualização das instruções, não reproduzir a saída caractere por caractere.

## Arquivos de instruções

### Cenário

Como toda boa empresa de desenvolvimento, a Tailspin Toys tem um conjunto de diretrizes e requisitos para suas práticas de desenvolvimento. Elas incluem:

- A camada de dados deve ter sempre testes unitários.
- A interface deve usar o modo escuro e uma aparência moderna.
- A documentação deve ser incluída no código na forma de comentários TSDoc.
- Um bloco de comentários deve ser adicionado ao início de cada arquivo, descrevendo a finalidade dele.

Ao usar arquivos de instruções, você garantirá que o Copilot tenha as informações certas para executar as tarefas de acordo com as práticas destacadas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele compreenda melhor seu estilo de programação e seus requisitos. Esse recurso poderoso ajuda a orientar o Copilot e obter sugestões e trechos de código mais relevantes. Você pode definir convenções de código, bibliotecas e até os tipos de comentários que deseja incluir. É possível criar instruções para todo o repositório ou para tipos específicos de arquivos, com contexto voltado à tarefa.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot em **cada** solicitação feita ao repositório. Ele deve conter informações de nível do projeto — contexto relevante para a maioria das solicitações enviadas ao Copilot no chat ou na CLI. Isso pode incluir a pilha tecnológica, uma visão geral do que está sendo criado, melhores práticas e outras orientações globais.
- Arquivos `.github/instructions/*.instructions.md` podem ser criados para tarefas específicas ou tipos de arquivos. Use-os para fornecer diretrizes a linguagens específicas, como TypeScript ou Astro, ou a tarefas como criar um componente de interface ou um novo conjunto de testes unitários.

> [!NOTE]
> Ao trabalhar em sua IDE, os arquivos de instruções são usados apenas para geração de código no Copilot Chat — não para conclusão de código ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem do Copilot usam os arquivos no nível do repositório e os arquivos `*.instructions.md` (com frontmatter `applyTo`) ao gerar código.
>
> Por fim, o Copilot [também oferece suporte a arquivos de instruções em outros padrões][custom-instructions-support], incluindo arquivos AGENTS.md e CLAUDE.md.

### Melhores práticas para gerenciar arquivos de instruções

Uma conversa completa sobre como criar arquivos de instruções está além do escopo deste workshop. Os exemplos do projeto de amostra mostram uma abordagem representativa:

- Mantenha as instruções em `copilot-instructions.md` focadas em orientações de nível do projeto, como uma descrição do que está sendo criado, a estrutura do projeto e padrões globais de código.
- Use arquivos `*.instructions.md` para fornecer instruções específicas a tipos de arquivos (testes unitários, componentes Astro, camada de dados) ou a tarefas específicas.
- Use linguagem natural. Deixe as orientações claras. Forneça exemplos de como o código deve — e não deve — ser escrito.

Não existe uma única forma correta de criar arquivos de instruções, assim como não existe uma única forma correta de usar IA. Por meio da experimentação, você descobrirá o que funciona melhor para seu projeto.

> [!TIP]
> Todo projeto que usa GitHub Copilot deve ter uma coleção robusta de arquivos de instruções. Ao explorar os deste projeto, você pode encontrar arquivos para vários tipos de tarefa, incluindo [atualizações de interface][ui-instructions] e [Astro][astro-instructions].
>
> O Copilot também pode ajudar a gerar arquivos de instruções. Cada ambiente expõe esse recurso de forma diferente (por exemplo, **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI); a lição de cada ambiente destacará isso quando necessário.
>
> Procura modelos ou um ponto de partida? Explore o [awesome-copilot][awesome-copilot], um repositório repleto de arquivos de instruções, agentes personalizados e outros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
## Explore os arquivos de instruções personalizadas deste projeto

Reserve um momento para ler os arquivos de instruções fornecidos por este repositório — há um `copilot-instructions.md` central e uma coleção de arquivos `*.instructions.md` para várias tarefas. Abra-os no editor ou na interface web do GitHub.

1. Abra `.github/copilot-instructions.md`.
2. Explore o arquivo, observando a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Em **Code standards**, observe a orientação aninhada para **GitHub Actions Workflows**.
3. Abra a pasta `.github/instructions` e examine-a. Observe que há instruções para arquivos Astro, a camada de dados Drizzle, testes e muito mais.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início — ele define um glob que determina quais arquivos recebem essas instruções. Qualquer arquivo de teste TypeScript (por exemplo, `**/*.test.ts`) será incluído.
5. Observe as instruções específicas para criar testes unitários deste projeto.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e vá até o final. Observe os links para outros arquivos de instruções e arquivos existentes no projeto.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de código do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de comentários nos arquivos.
## Criar uma branch para as alterações

Vamos seguir uma boa prática e criar uma branch para as alterações.

1. Retorne ao codespace do exercício anterior.
2. Abra um novo terminal pressionando <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie e mude para uma nova branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot Chat *antes* de atualizar as instruções

> [!TIP]
> **Abra o Copilot Chat**
>
> Antes de iniciar os exercícios abaixo, retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.
Para ver o impacto das instruções personalizadas, envie um prompt com o arquivo de instruções atual. Depois, você o atualizará e reenviará o mesmo prompt para observar a diferença.

1. Feche as abas abertas em exercícios anteriores para que o Copilot considere apenas o contexto desejado.
2. Abra `src/lib/publishers.ts` para que o Copilot saiba onde o helper deve ficar.
3. Selecione **Agent** no seletor de agentes da visualização do Chat.

   ![Captura de tela mostrando o seletor de agentes na visualização do Chat](../../../_images/shared-chat-mode-selector.png)

4. Envie o seguinte prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explora o projeto e aplica alterações, geralmente abrangendo o arquivo helper e seus testes.
6. Observe que o helper proposto é uma função tipada que recebe um cliente `db` como primeiro argumento e retorna uma matriz tipada de publishers — isso vem das convenções da camada de dados em `.github/instructions/drizzle.instructions.md`.
7. Observe que o código proposto **não inclui** comentários TSDoc nem um cabeçalho de comentário no nível do arquivo.

> [!CAUTION]
> Como o Copilot é probabilístico, há chance de ele adicionar comentários TSDoc mesmo sem receber essa instrução. Nesse caso, tudo bem — o ponto continua sendo observar a melhoria de consistência depois da atualização.

## Adicionar um novo padrão ao repositório

Como destacado anteriormente, `.github/copilot-instructions.md` foi criado para fornecer informações de nível do projeto ao Copilot. Vamos garantir que os padrões de código do repositório estejam documentados.

1. Abra novamente `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, que deve ficar perto da linha 27.
3. Adicione estas linhas de Markdown logo abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Os arquivos de instruções podem ficar no nível do repositório ou em `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas. O arquivo no nível do repositório é adequado para padrões globais do projeto.
## Executar novamente o prompt e observar a mudança

1. Retorne ao Copilot Chat e selecione **New Chat**.
2. Volte a `src/lib/publishers.ts`.
3. Envie o **mesmo prompt** de antes:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observe que o arquivo proposto agora começa com um bloco de comentário semelhante a:

   ```typescript
   /**
    * Funções auxiliares de acesso a dados de publishers da plataforma Tailspin Toys Crowd Funding.
    * Fornece funções para recuperar informações de publishers do banco de dados.
    */
   ```

5. Observe que a função proposta agora inclui um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Retorna uma lista de todos os publishers com seus ID e nomes.
    *
    * @param db - O cliente de banco de dados Drizzle.
    * @returns Uma promessa que resolve para uma matriz de objetos publisher.
    */
   ```

Você orientou o Copilot a seguir um novo padrão e aplicou-o a código real que será usado no próximo exercício.

## Registrar as instruções e enviar a branch

Os arquivos de instruções são ativos do repositório e usam o mesmo fluxo de controle de versão de qualquer outro item.

1. Abra uma nova janela de terminal pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Confirme as alterações executando:

   ```bash
   git status
   ```

3. Prepare e registre as alterações:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envie a branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Criar e mesclar um pull request

Com a branch enviada, vamos criar um pull request associado à issue de atualização dos arquivos de instruções. Como você já trabalha com o Copilot, podemos pedir que ele faça isso.

> [!NOTE]
> Este é o primeiro exercício em que o Copilot atua no GitHub em seu nome. O projeto já conecta as ferramentas do GitHub ao workspace; na primeira vez que o Copilot usar uma delas, o VS Code pode solicitar login no GitHub.

1. Abra o Copilot Chat no codespace.
2. Pressione <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir o Copilot Chat e selecione **Agent**.
3. Peça ao Copilot que encontre a issue relacionada à atualização dos arquivos de instruções e crie uma PR a partir da branch atual:

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. O Copilot começará a encontrar a issue e criar o PR.
5. Quando solicitado a **Allow** que o Copilot execute ações no GitHub, revise o comando e autorize conforme apropriado.
6. Depois que o PR for criado, peça que ele mescle o PR e retorne a branch local para main:

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Autorize o uso das ações do GitHub e dos comandos de terminal conforme solicitado.

Agora você criou e mesclou um pull request com a ajuda do GitHub Copilot!

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções deste projeto e usou o Copilot Chat no VS Code para:

- enviar um prompt de geração de código e observar o que o Copilot produziu com as instruções *existentes*;
- adicionar um novo padrão global ao `.github/copilot-instructions.md`;
- executar novamente o mesmo prompt e observar o código adotar o novo padrão;
- registrar o commit da atualização das instruções e da base do helper em `main`, para que o próximo exercício possa se basear nelas.

Em seguida, você colocará essas instruções em ação no [modo de agente][next-lesson], enquanto o Copilot adiciona um novo recurso à base de código.

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas para o Copilot][copilot-instructions-five-tips]
- [Instruções personalizadas pessoais para o GitHub Copilot][personal-instructions]
- [Awesome Copilot — uma coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
