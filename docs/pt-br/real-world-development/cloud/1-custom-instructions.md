---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: agente de nuvem do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa precisa ser feita de determinada forma — ou há informações de contexto que o Copilot deve conhecer — você precisa garantir que esse contexto esteja acessível. Os [arquivos de instruções][instruction-files] são a maneira de fornecer essa orientação, para que o Copilot entenda não apenas *o que* você quer, mas *como* você quer que seja feito.

Neste exercício, você vai:

- explorar como contexto específico do projeto, diretrizes de programação e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo por caminho;
- adicionar um novo padrão global ao `.github/copilot-instructions.md`.

> [!NOTE]
> Diferentemente dos ambientes de VS Code e CLI, você não executará aqui um prompt de *antes/depois* — o agente de nuvem do Copilot trabalha de forma assíncrona em issues do GitHub, portanto o impacto é mais difícil de demonstrar lado a lado em tempo real. Você verá a influência do arquivo de instruções depois neste ambiente, ao revisar os pull requests produzidos pelo agente de nuvem.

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

- `.github/copilot-instructions.md`, um único arquivo de instruções enviado ao Copilot em **cada** solicitação feita ao repositório. Esse arquivo deve conter informações de nível do projeto — contexto relevante para a maioria das solicitações enviadas ao Copilot no chat ou na CLI. Isso pode incluir a pilha tecnológica usada, uma visão geral do que está sendo criado, melhores práticas e outras orientações globais.
- Arquivos `.github/instructions/*.instructions.md` podem ser criados para tarefas específicas ou tipos de arquivos. Use-os para fornecer diretrizes a linguagens específicas, como TypeScript ou Astro, ou a tarefas como criar um componente de interface ou um novo conjunto de testes unitários.

> [!NOTE]
> Ao trabalhar em sua IDE, os arquivos de instruções são usados apenas para geração de código no Copilot Chat — não para conclusão de código ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem do Copilot usam os arquivos no nível do repositório e os arquivos `*.instructions.md` (com frontmatter `applyTo`) ao gerar código.
>
> Por fim, o Copilot [também oferece suporte a arquivos de instruções em outros padrões][custom-instructions-support], incluindo arquivos AGENTS.md e CLAUDE.md.

### Melhores práticas para gerenciar arquivos de instruções

Uma conversa completa sobre como criar arquivos de instruções está além do escopo deste workshop. Entretanto, os exemplos fornecidos no projeto de amostra mostram uma abordagem representativa. Em linhas gerais:

- Mantenha as instruções em `copilot-instructions.md` focadas em orientações de nível do projeto, como uma descrição do que está sendo criado, a estrutura do projeto e padrões globais de código.
- Use arquivos `*.instructions.md` para fornecer instruções específicas a tipos de arquivos (testes unitários, componentes Astro, camada de dados) ou a tarefas específicas.
- Use linguagem natural. Deixe as orientações claras. Forneça exemplos de como o código deve — e não deve — ser escrito.

Não existe uma única forma correta de criar arquivos de instruções, assim como não existe uma única forma correta de usar IA. Por meio da experimentação, você descobrirá o que funciona melhor para seu projeto.

> [!TIP]
> Todo projeto que usa GitHub Copilot deve ter uma coleção robusta de arquivos de instruções. Ao explorar os deste projeto, você pode notar arquivos para vários tipos de tarefas, incluindo [atualizações de interface][ui-instructions] e [Astro][astro-instructions].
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
2. Explore o arquivo, observando a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Em **Code standards**, observe a orientação aninhada para **GitHub Actions Workflows**. Ela se aplica a todas as interações que você tiver com o Copilot.
3. Abra a pasta `.github/instructions` e examine-a. Observe que há instruções para arquivos Astro, a camada de dados Drizzle, testes e muito mais.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início — ele define um glob (relativo à raiz do repositório) que determina quais arquivos recebem essas instruções. Aqui, qualquer arquivo de teste TypeScript (por exemplo, um que corresponda a `**/*.test.ts`) será incluído.
5. Observe as instruções específicas para criar testes unitários deste projeto.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e vá até o final. Observe os links para outros arquivos de instruções (como `unit-tests.instructions.md`) e arquivos existentes no projeto. Isso permite dividir conjuntos maiores de instruções em arquivos menores e reutilizáveis e apontar o Copilot para exemplos a serem seguidos ao gerar código. (Os caminhos ali são relativos ao arquivo de instruções, não à raiz do repositório.)

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de código do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de comentários nos arquivos.
## Adicionar um novo padrão ao repositório

A próxima etapa é a única edição que você fará aqui: adicione uma regra global que exige que a documentação fique no código na forma de comentários TSDoc e um cabeçalho de comentário no nível do arquivo. O agente de nuvem a considerará ao trabalhar nas issues atribuídas a ele posteriormente neste ambiente.

Antes de editar, configure uma branch para trabalhar nela (o agente de nuvem lerá suas instruções da branch definida como alvo da issue, mas você mesmo fará o commit das alterações):

1. No terminal do codespace, crie e mude para uma nova branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como destacado anteriormente, `.github/copilot-instructions.md` foi criado para fornecer informações de nível do projeto ao Copilot. Vamos garantir que os padrões de código do repositório estejam documentados para melhorar as sugestões de código.

1. Abra novamente `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, que deve ficar perto da linha 27. Observe como ela documenta os padrões de código do projeto — mas ainda não tem uma regra para documentação no código, razão pela qual o helper gerado não tinha comentários TSDoc.
3. Adicione estas linhas de Markdown logo abaixo dos padrões existentes para instruir o Copilot a adicionar cabeçalhos de comentários nos arquivos e comentários TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Como você viu na lição anterior, os arquivos de instruções podem ser criados no nível do repositório (`.github/copilot-instructions.md`) para orientação global ou como arquivos `*.instructions.md` para linguagens específicas, tipos de arquivos ou tarefas. O arquivo no nível do repositório é o local adequado para padrões globais do projeto, como a regra de comentários de documentação que você acabou de adicionar.
## Registrar o commit, enviar e mesclar a atualização de instruções

O agente de nuvem lê os arquivos de instruções da branch definida como alvo da issue. Quando você atribuir uma issue ao Copilot no próximo exercício, o Copilot criará uma branch a partir de `main` — portanto, suas alterações nas instruções precisam chegar a `main` para que ele possa considerá-las.

1. Prepare e registre as alterações:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra um pull request de `custom-instructions-cloud` para `main` no github.com e mescle-o. O agente de nuvem lerá essas instruções ao trabalhar nas issues atribuídas no próximo exercício.

> [!TIP]
> Se preferir trabalhar diretamente em `main` neste workshop, pode ignorar a criação da branch e registrar o commit diretamente em `main`. A etapa da branch está aqui para que o workshop reflita a forma como você faria isso em um projeto real.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções deste projeto e adicionou um novo padrão global a `.github/copilot-instructions.md`. Você verá esse padrão aplicado nos pull requests que o agente de nuvem gerar ao longo deste ambiente.

Em seguida, você [atribuirá sua primeira issue ao agente de nuvem do Copilot][next-lesson].

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — uma coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
