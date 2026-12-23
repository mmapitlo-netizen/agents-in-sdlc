---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Poucas organizações não enfrentam dívida técnica: problemas de segurança não resolvidos, código legado que precisa de atualização ou solicitações de funcionalidades esquecidas no backlog por falta de tempo. O agente de nuvem do GitHub Copilot pode atualizar código e adicionar funcionalidades de forma autônoma. Ao concluir o trabalho, ele cria um pull request de rascunho para uma pessoa desenvolvedora revisar. Assim, você pode delegar tarefas repetitivas, acelerar o desenvolvimento e se concentrar em questões mais amplas.

Neste exercício, você explorará:

- a personalização do ambiente de geração de código.
- como garantir que as operações sejam realizadas com segurança.
- a importância de issues com escopo claro.
- como atribuir issues ao Copilot.

## Cenários

A Tailspin Toys quer resolver algumas dívidas técnicas. Os prestadores de serviço que criaram a primeira versão do site deixaram a documentação em um estado insatisfatório: ela praticamente não existe. Como primeiro passo, a equipe quer adicionar comentários TSDoc às funções exportadas do aplicativo.

A equipe de design também quer melhorar a descoberta de jogos. Cada página de detalhes deve mostrar outros jogos da mesma categoria para que as pessoas continuem explorando. Ainda não é necessário criar uma implementação refinada; basta algo que permita testar a experiência. Embora isso seja um bloqueio, há issues mais prioritárias.

Esses são exemplos de tarefas que costumam perder prioridade e que podem ser atribuídas ao agente de nuvem do Copilot. Ele trabalha de forma assíncrona enquanto você cuida de outras atividades e, depois, você revisa o trabalho.

## Conheça o agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) executa tarefas em segundo plano de maneira semelhante a uma pessoa desenvolvedora. Você pode iniciar o trabalho, por exemplo, [atribuindo uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria um pull request de rascunho para acompanhar o progresso, prepara o ambiente e inicia a tarefa. Você pode acompanhar a sessão enquanto o trabalho acontece ou depois de concluído. Quando a solução estiver pronta para revisão, o Copilot mencionará você no pull request.

## A importância de instruções com escopo claro

Não há mágica no GitHub Copilot: não é possível pular a etapa de pensar. Mesmo tarefas aparentemente simples podem esconder complexidade. Por isso, [defina com atenção o escopo das tarefas para o agente de nuvem][cloud-agent-best-practices]. Trate-o como uma pessoa parceira de programação com IA: trabalhe por etapas, aprenda, experimente e adapte a abordagem. Os fundamentos do desenvolvimento de software não mudam com a IA generativa.

## Instruções personalizadas neste repositório

Nas lições anteriores, você conheceu as instruções personalizadas. Se já concluiu o exercício prático, viu `.github/copilot-instructions.md` em ação; caso contrário, aproveite para examiná-lo. Antes de atribuir trabalho ao agente de nuvem, leia os arquivos de instruções incluídos no repositório:

- `.github/copilot-instructions.md`: examine **Code standards**, especialmente as convenções de TypeScript e os comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observe o frontmatter `applyTo`, que limita essas instruções aos arquivos `**/*.test.ts`.

Na próxima seção, quando atribuir a issue `Code lacks documentation` ao agente, observe os comentários TSDoc, as convenções de TypeScript e os cabeçalhos nos arquivos do pull request. Eles vêm desses arquivos de instruções.

## Configure o ambiente de desenvolvimento do agente de nuvem

Para criar código, geralmente é preciso preparar um ambiente específico e executar scripts de configuração. Isso também se aplica às tarefas atribuídas ao Copilot, que trabalha de maneira semelhante a uma pessoa engenheira de software.

O agente de nuvem usa o [GitHub Actions][github-actions] como ambiente de trabalho. Você pode personalizá-lo com um [fluxo de configuração especial][setup-workflow] em `.github/workflows/copilot-setup-steps.yml`, executado antes do início da tarefa. O fluxo instala as ferramentas e dependências necessárias. O projeto já foi configurado para este laboratório: o Copilot terá acesso ao Node.js, às dependências, aos binários de navegador para testes de ponta a ponta e ao banco de dados SQLite migrado e preenchido do aplicativo Astro.

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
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

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

O arquivo se parece com qualquer fluxo do GitHub, mas há alguns pontos importantes:

- Ele contém um único trabalho chamado `copilot-setup-steps`, executado no GitHub Actions antes de o Copilot começar a trabalhar no pull request.
- O gatilho `workflow_dispatch` permite executar o fluxo manualmente na guia **Actions** do repositório para confirmar que ele funciona, sem esperar o Copilot.

## Adicione documentação

Embora todos reconheçam a importância da documentação, muitos projetos têm informações desatualizadas ou não têm documentação. Esse tipo de dívida técnica reduz a produtividade e dificulta a manutenção da base de código e a integração de novas pessoas à equipe. O Copilot é útil para criar documentação, então esta é uma boa issue para atribuir ao agente de nuvem. Mais adiante, você revisará o trabalho.

1. Em uma nova guia do navegador, acesse seu repositório no github.com.
2. Selecione **Issues** e, em seguida, **New issue**.
3. Selecione **Blank issue**.
4. Defina **Title** como `Code lacks documentation`.
5. Defina **Description** como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

6. Selecione **Create** para criar a issue.
7. À direita, selecione **Assign to Copilot** e, depois, **Assign**.

    ![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

8. Selecione a guia **Pull Requests** e abra o novo PR, que terá um título semelhante a `[WIP]: Code lacks documentation`. Se ele ainda não aparecer, aguarde um pouco e atualize a página.
9. Depois de alguns minutos, o Copilot deverá criar uma lista de tarefas.

> [!NOTE]
> A lista pode levar alguns minutos para aparecer. O Copilot está preparando o ambiente (executando o fluxo de configuração descrito acima), analisando o projeto e definindo uma abordagem.

10. Revise as tarefas planejadas.
11. Na linha do tempo do PR, observe a atualização de que o Copilot começou a trabalhar na issue.
12. Selecione **View session**.

    ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Talvez seja necessário atualizar a página para ver o indicador atualizado.

13. Acompanhe a sessão para observar o Copilot explorar o código, entender o estado do projeto, planejar e criar código.

Isso pode levar vários minutos. Uma das vantagens do agente de nuvem é executar tarefas de forma assíncrona, enquanto você se concentra em outras atividades. Vamos aproveitar esse recurso atribuindo outra tarefa e, em seguida, voltando ao desenvolvimento do aplicativo.

## Adicione uma seção de jogos relacionados

Uma vantagem do agente de nuvem é dividir o trabalho: você pode cuidar de uma tarefa enquanto o agente cuida de outra. Vamos atribuir ao agente a solicitação da equipe de design para mostrar jogos relacionados.

1. Volte ao repositório no github.com.
2. Selecione **Issues**, **New issue** e **Blank issue**.
3. Defina **Title** como `Show related games on the game details page`.
4. Defina **Description** como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

5. Selecione **Create** e, no painel à direita, **Assign to Copilot**.
6. Selecione **Assign**.

    ![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

Pouco depois, um emoji 👀 deverá aparecer no primeiro comentário da issue, indicando que o Copilot está trabalhando nela.

![O Copilot usa o emoji de olhos para indicar que está trabalhando na issue](../../../_images/ex4-issue-eyes-emoji.png)

O agente de nuvem está trabalhando na segunda solicitação. Como ele opera de forma semelhante a uma pessoa engenheira de software, não é necessário monitorá-lo continuamente; revise o resultado quando estiver pronto. Agora, vamos criar e usar agentes personalizados.

## Resumo e próximos passos

Esta lição apresentou o [agente de nuvem do GitHub Copilot][copilot-agents]. Você pode atribuir issues ao Copilot para execução assíncrona e usá-lo para resolver dívida técnica, criar funcionalidades ou ajudar na migração de código entre frameworks.

Você explorou:

- como personalizar o ambiente de geração de código.
- como garantir que as operações sejam realizadas com segurança.
- a importância de issues com escopo claro.
- como atribuir issues ao Copilot.

Enquanto o agente de nuvem trabalha, vamos criar e usar agentes personalizados. O [agente de nuvem também pode usar servidores MCP][cloud-agent-mcp] e instruções personalizadas, que já exploramos nas lições anteriores.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o fluxo de configuração do agente de nuvem][cloud-agent-best-practices]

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
