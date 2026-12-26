---
title: "Exercício 2 - Adicionar novas funcionalidades com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Mesmo as atualizações mais simples em uma aplicação normalmente exigem alterações em vários arquivos e operações como executar testes. Como desenvolvedor, seu fluxo costuma envolver localizar todos os arquivos necessários, fazer as alterações, executar os testes, depurar, descobrir que um arquivo ficou de fora, fazer outra atualização... A lista continua.

É aqui que entra o modo de agente do Copilot.

O modo de agente do Copilot foi criado para agir de forma mais autônoma no IDE. Ele se comporta de maneira semelhante a uma pessoa desenvolvedora: começa explorando a estrutura do projeto, realiza as alterações necessárias, executa tarefas como testes e corrige automaticamente os erros encontrados. Vamos explorar como usar o modo de agente para introduzir novas funcionalidades no site.

> [!NOTE]
> Apesar dos nomes semelhantes, o modo de agente e o agente de nuvem foram criados para experiências diferentes. O modo de agente executa as tarefas no IDE, permitindo ciclos rápidos de feedback e interação. O agente de nuvem foi criado para atuar como par, trabalhando de forma assíncrona como um membro da equipe e interagindo por issues e pull requests.

Neste exercício, você aprenderá como:

- o modo de agente do Copilot pode explorar seu projeto, identificar arquivos relevantes e fazer alterações coordenadas;
- o modo de agente do GitHub Copilot pode implementar novos recursos na interface e na camada de dados;
- revisar alterações e testes gerados pelo modo de agente antes de mesclá-los na base de código.

## Cenário

À medida que a lista de jogos cresce, você quer permitir que os usuários filtrem por categoria e publisher. Você já adicionou um helper de publishers no exercício anterior e agora concluirá o restante do trabalho da camada de dados, da interface e dos testes com o modo de agente do Copilot.

## Executar o site da Tailspin Toys

Antes de fazer alterações, vamos explorar o site da Tailspin Toys para entender sua funcionalidade atual.

O site é uma plataforma de financiamento coletivo para jogos de tabuleiro com tema de desenvolvimento. Ele permite listar jogos e mostrar detalhes sobre eles. O site é um único aplicativo Astro que renderiza suas páginas como HTML estático no momento da compilação. As páginas consultam diretamente um banco SQLite local no frontmatter por meio do Drizzle ORM — não há uma API backend separada nem framework de interface do lado do cliente. Funções auxiliares reutilizáveis ficam em `src/lib/`, e qualquer interatividade é adicionada com um pequeno `<script>` Astro usando APIs DOM padrão.

### Iniciar o site

Para facilitar a execução do site, foi fornecida a tarefa `npm run dev`, que inicia o servidor de desenvolvimento do Astro. Você pode executá-lo no GitHub Codespace da seguinte forma:

1. Retorne ao codespace. Você deverá estar em `main` depois do exercício anterior.
2. Abra uma nova janela de terminal dentro do Codespace pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e mude para uma nova branch para este trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Execute o comando:

   ```bash
   npm run dev
   ```

   Quando o servidor de desenvolvimento estiver pronto, você verá um banner com o URL, semelhante a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se uma caixa de diálogo pedir para abrir uma janela do navegador em `http://localhost:4321`, feche-a selecionando o **x**.

5. Abra o site segurando <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecionando o endereço do servidor Astro `http://localhost:4321` no terminal.

> [!NOTE]
> Ao usar um codespace, selecionar o link do localhost no terminal redirecionará automaticamente para `https://<your-codespace-name>-4321.app.github.dev/`. Esse é um túnel privado para o codespace que hospeda seu servidor web.

### Explorar o site

Com o site em execução, você pode explorar suas funcionalidades. Os principais recursos incluem:

- **Página inicial**: mostra uma lista de jogos de tabuleiro com títulos, imagens e descrições.
- **Página de detalhes do jogo**: ao selecionar um jogo, você chega a uma página com mais informações, incluindo título, descrição, publisher e categoria.

## Explorar o backlog com o Copilot

> [!TIP]
> **Abra o Copilot Chat**
>
> Antes de iniciar os exercícios abaixo, retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.
A implementação inicial já funciona, mas queremos aprimorá-la com novos recursos. Vamos começar revisando o backlog. Ao configurar o projeto a partir do template, o backlog de issues é criado automaticamente — peça ao GitHub Copilot que mostre os itens.

1. Selecione **Agent** no seletor de agentes da visualização do Chat. O agente **Agent** planeja e implementa alterações em vários arquivos, executa comandos no terminal e invoca ferramentas de forma autônoma.

   ![Captura de tela mostrando o seletor de agentes no Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos disponíveis.

> [!CAUTION]
> Os autores deste workshop não indicam preferência por um modelo específico. Ao criar o workshop, usamos Claude Sonnet 4.5 e o incluímos nas instruções. Esperamos que as sugestões de código sejam relativamente consistentes para garantir uma boa experiência. No entanto, como os LLMs são probabilísticos, você pode receber sugestões diferentes das indicadas. Isso é normal e esperado.

> [!NOTE]
> Devido à natureza probabilística dos LLMs, o Copilot pode usar um comando MCP diferente, mas ainda deverá concluir a tarefa.

3. Pergunte ao Copilot sobre o backlog enviando o prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```
4. Selecione **Continue** para executar o comando que lista todas as issues.
5. Revise a lista gerada.

Observe que o Copilot também priorizou os itens com base no que considera mais útil ao usuário.

## Revisar os arquivos de instruções

Antes de iniciar o agente para gerar código, é uma boa hora para revisar os arquivos de instruções que fornecerão contexto ao Copilot. Você aproveitará o arquivo de [interface do usuário (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que contém orientação sobre como adicionar funcionalidade ao site.

1. No codespace, navegue até `.github/instructions/ui.instructions.md`.
2. Observe a orientação geral sobre como adicionar funcionalidades. Ela inclui:
   - Uma visão geral da arquitetura.
   - Princípios de design de componentes, testabilidade e acessibilidade.
   - Links para arquivos de instruções específicos de vários tipos de arquivo, incluindo:
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> Os arquivos de instruções permitem referenciar outros arquivos de instruções e arquivos do projeto. Os caminhos são relativos à localização do arquivo de instruções, o que permite reutilização e divisão de instruções complexas em partes menores e mais gerenciáveis.

## Implementar a funcionalidade de filtragem

Para concluir a filtragem, serão necessárias pelo menos três atualizações na aplicação:

- adicionar ou aprimorar a lógica de filtragem restante na camada de dados (`src/lib/`);
- adicionar ou atualizar testes para o comportamento da filtragem;
- atualizar a página de listagem de jogos para incluir a interface de filtragem.

Além disso, os testes precisam ser executados e aprovados antes da mesclagem. O modo de agente do Copilot pode realizar essas tarefas! Vamos adicionar a funcionalidade.

1. Continue na conversa atual ou inicie uma nova selecionando **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui**.

   ![Captura de tela mostrando um exemplo de seleção do arquivo de instruções da interface](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** permanece selecionado no seletor de agentes.

   ![Captura de tela mostrando o seletor de agentes no Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirme que **Claude Sonnet 4.5** continua selecionado como modelo.
5. Solicite ao Copilot que implemente a funcionalidade com base na issue relacionada no backlog:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe o Copilot começar explorando o projeto e localizando os arquivos associados à funcionalidade. Ele encontrará helpers da camada de dados, a interface e os testes, depois começará a alterar arquivos e executar testes.

   ![Captura de tela mostrando o Copilot explorando os arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> O Copilot realizará várias tarefas, como explorar o projeto, alterar arquivos e executar testes. Isso pode levar alguns minutos. Durante o processo, podem aparecer os botões **Keep** e **Undo** no editor. Ao terminar, você terá uma opção **Keep** ou **Undo** para todas as alterações.

7. Conforme solicitado pelo Copilot, selecione **Continue** para executar os testes.

   ![Captura de tela de uma caixa de diálogo no Copilot Chat solicitando confirmação para executar testes](../../../_images/ex3-agent-mode-run-tests.png)

8. Pode haver pausas e até falhas de teste. Isso é normal! O Copilot alterna entre geração de código e testes até concluir a tarefa sem erros.

   ![Captura de tela de uma sessão completa do modo de agente do Copilot](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explore o código gerado para identificar possíveis problemas.

> [!CAUTION]
> É sempre importante revisar o código gerado pelo Copilot ou por qualquer ferramenta de IA.

10. Retorne ao navegador com o site em execução e explore a nova funcionalidade!
11. Depois de confirmar que tudo funciona e revisar o código, selecione **Keep** no Copilot Chat.

## Resumo e próximos passos

Parabéns! Neste exercício, você explorou como usar o modo de agente do GitHub Copilot para adicionar novos recursos ao site da Tailspin Toys. Aprendeu como:

- o modo de agente do GitHub Copilot implementa novos recursos na interface e na camada de dados;
- o modo de agente pode explorar o projeto, identificar arquivos relevantes e fazer alterações coordenadas;
- revisar alterações e testes gerados pelo modo de agente antes da mesclagem.

Agora vamos [testar seu recurso com o servidor MCP do Playwright][next-lesson] e abrir um pull request.

### Exercício bônus — implementar paginação

À medida que a lista de jogos cresce, será necessário adicionar paginação. Usando as habilidades deste exercício, peça ao Copilot que atualize o site. Considere:

- seguir as melhores práticas existentes e usar os arquivos de instruções;
- decidir como implementar a paginação e se o usuário poderá escolher o tamanho da página ou se ele será fixo;
- fornecer orientação suficiente no prompt para que o Copilot implemente conforme desejado;
- talvez seja necessário iterar com o Copilot e fornecer contexto. Esse é o fluxo normal ao trabalhar com o Copilot.

## Recursos

- [Modos Ask, Edit e Agent do Copilot: o que fazem e quando usá-los][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
