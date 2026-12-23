---
title: "Exercício 5: Iterando no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciamento de agentes][previous-lesson] |
|:--|

## Revise o trabalho

Durante este laboratório, você trabalhou com o GitHub Copilot em tarefas para melhorar a experiência do usuário e adicionar funcionalidades. Você pediu ao Copilot que documentasse o código, criasse uma funcionalidade de jogos relacionados para a equipe de design avaliar e implementasse recursos de acessibilidade, incluindo opções de alto contraste e modo claro. Vamos revisar as alterações e, se necessário, orientar o Copilot para aprimorá-las.

### Cenário

Como já destacamos, os fundamentos de design de software e DevOps não mudam com a IA generativa. Sempre devemos revisar o código gerado e seguir o processo normal de DevOps. Vamos revisar as sugestões do GitHub Copilot para documentação, jogos relacionados e acessibilidade antes de liberar a revisão para o restante da equipe.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem trabalha de forma assíncrona e sem supervisão, há restrições de segurança para manter o ambiente protegido:

- O Copilot tem acesso de leitura ao repositório e acesso de gravação **somente** à branch que usará para o código.
- O agente de nuvem é executado no GitHub Actions, em um ambiente separado e temporário.
- Uma pessoa precisa aprovar os fluxos de trabalho do GitHub Actions antes da execução.
- [O acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluindo servidores MCP.

## Revise a documentação gerada

Vamos examinar o primeiro pull request (PR) criado pelo agente de nuvem do GitHub Copilot: o que adiciona documentação ao código.

> [!NOTE]
> O PR pode mostrar um aviso de que o Copilot está bloqueado por um firewall. Isso é **esperado**, pois o acesso a recursos externos, incluindo servidores MCP, é limitado por padrão. Se quiser, você pode [personalizar ou desabilitar o firewall do agente de nuvem][agent-firewall].

1. Volte ao repositório no github.com.
2. Selecione **Pull Requests**.
3. Abra o PR com um título semelhante a **Add missing documentation**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, o PR terá a indicação **[WIP]**. Aguarde a conclusão, que pode levar alguns minutos.

4. Quando o PR estiver pronto, selecione **Files changed** e revise as alterações.

    ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Examine o código atualizado, que pode incluir comentários TSDoc e outra documentação. As alterações exatas variam. Procure comentários TSDoc, convenções de TypeScript e cabeçalhos de comentário; eles são orientados pelos arquivos de instruções personalizados vistos no início do Exercício 2.
6. Quando terminar, volte à guia **Conversation** e role a página.
7. Se algum fluxo de trabalho estiver aguardando aprovação, selecione **Approve and run workflows**.

    ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

8. Os fluxos serão enfileirados na seção de verificações do PR. Aguarde as verificações do aplicativo Astro serem aprovadas; isso pode levar alguns minutos.

## Peça alterações ao GitHub Copilot

O trabalho com o Copilot em um pull request não é unilateral. Você pode mencioná-lo em comentários gerais ou em comentários associados a trechos do código. O Copilot verá esses comentários e iniciará outra sessão para atendê-los. Como os resultados não são determinísticos, não há um prompt único obrigatório. Você pode pedir, por exemplo:

- adicionar um breve cabeçalho explicativo ao início de cada arquivo de código.
- adicionar comentários TSDoc a arquivos TypeScript e Astro.
- criar um README que descreva a estrutura do aplicativo Astro.

1. Adicione um comentário marcando **@copilot** e solicite uma alteração na documentação gerada.
2. Selecione **View Session** para acompanhar a nova sessão do Copilot.
3. Selecione **Back to pull request** para voltar ao PR.

    ![Voltar ao pull request](../../../_images/ex7-back-to-pr.png)

4. Quando o Copilot terminar, deverá aparecer um novo commit no PR.
5. Selecione **Files changed** e revise as alterações.

Continue iterando até ficar satisfeito. Depois, marque o PR como pronto para revisão e faça o merge.

![Marcar PR como pronto](../../../_images/ex7-ready-for-review.png)

## Revise a funcionalidade de jogos relacionados

Agora, volte ao PR criado pelo Copilot para mostrar jogos relacionados na página de detalhes de cada jogo.

1. Volte ao repositório no GitHub.com e selecione **Pull Requests**.
2. Abra o PR com um título semelhante a **Show related games on the game details page**.
3. Selecione **Files changed** e revise o código.
4. Volte à guia **Conversation**. Se algum fluxo estiver aguardando aprovação, selecione **Approve and run workflows**.
5. Aguarde as verificações do aplicativo Astro serem aprovadas.
6. **Opcional:** teste manualmente a funcionalidade no Codespace. Substitua `<branch-name>` pelo nome da branch criada pelo Copilot, como `copilot/fix-8`:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

O Copilot implementou a funcionalidade de jogos relacionados. Você pode continuar iterando com comentários na guia **Conversation**, por exemplo, para alterar o número de jogos exibidos ou adicionar cabeçalhos e comentários TSDoc. Lembre-se de que essa tarefa foi atribuída antes de atualizar as instruções personalizadas.

## Revise os recursos de acessibilidade

Por fim, revise os recursos de acessibilidade implementados pelo agente personalizado. O PR deve incluir o modo de alto contraste atribuído no Exercício 3 e o modo claro solicitado no painel de agentes do Exercício 4.

1. Volte ao repositório no GitHub.com e selecione **Pull Requests**.
2. Abra o PR com um título semelhante a **Add high contrast mode to website**. Se houver a indicação **[WIP]**, aguarde a conclusão.
3. Selecione **Files changed** e revise o código, prestando atenção a:
   - componentes da interface para alternar os modos.
   - uso do armazenamento local para persistir as preferências.
   - alterações de CSS e estilos para os modos de alto contraste e claro.
   - atributos de acessibilidade, como rótulos ARIA e navegação por teclado.
   - código JavaScript/TypeScript que controla a alternância.
4. Volte à guia **Conversation**. Se os fluxos aguardarem aprovação, selecione **Approve and run workflows** e aguarde a aprovação das verificações.
5. **Opcional:** teste os recursos no Codespace. Busque a branch criada pelo Copilot:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Inicie o aplicativo e teste os modos de alto contraste e claro no navegador. Confirme que funcionam e continuam selecionados após recarregar a página.

Observe como o agente personalizado de acessibilidade orientou o Copilot a implementar esses recursos seguindo práticas recomendadas. Se encontrar problemas ou melhorias de acessibilidade, mencione **@copilot** em um comentário para solicitar alterações.

## Exercício opcional — continue delegando

O agente de nuvem é mais útil quando recebe itens reais do backlog enquanto você se dedica a outras atividades. Para criar esse hábito, registre mais algumas issues no repositório e atribua-as ao Copilot. Por exemplo:

- criar um formulário de interesse de apoiadores na página de detalhes do jogo.
- implementar paginação na lista de jogos.
- adicionar validação de entrada e tratamento de erros aos auxiliares de acesso a dados.

## Resumo

Você concluiu o roteiro do agente de nuvem. Ao longo das lições, você:

- **Inspecionou os arquivos de instruções personalizados do repositório** para observar seu efeito no trabalho do agente.
- **Atribuiu issues ao agente de nuvem do Copilot** e acompanhou a preparação do ambiente, o planejamento e a execução assíncrona.
- **Criou e usou um agente personalizado** de acessibilidade para adicionar os modos de alto contraste e claro.
- **Usou a página de agentes do Copilot como painel de controle** para monitorar e orientar uma sessão ativa.
- **Revisou e aprimorou pull requests do agente de nuvem**, mencionando `@copilot` para solicitar alterações e aprovando fluxos de trabalho.

## Revisão e próximos passos

Você concluiu o roteiro do agente de nuvem. Para continuar explorando, os outros roteiros complementam o que aprendeu:

- **[Roteiro do VS Code](../../vscode/)** — explore o modo de agente do Copilot Chat e a integração com MCP no IDE.
- **[Roteiro do CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com os modos Plan e Autopilot, skills, um agente de QA, Playwright MCP, Agent Merge e a opção `/delegate` para voltar ao agente de nuvem.

No próprio repositório, experimente estas ideias:

- atribuir ao agente de nuvem uma issue de refatoração ou cobertura de testes.
- criar um agente personalizado para outro domínio.
- configurar `copilot-setup-steps.yml` para outra pilha de tecnologias.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre os agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o fluxo de configuração do agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem do Copilot][agent-firewall]

---

| [← Lição anterior: Gerenciamento de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
