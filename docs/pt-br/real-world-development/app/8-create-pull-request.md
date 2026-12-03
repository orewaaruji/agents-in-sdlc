---
title: "Lição 8 - Criar e mesclar a PR do recurso"
description: "Revise em conjunto a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes; depois, crie a PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

A implementação de filtragem, as atualizações das instruções, a atualização da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em um único branch. Agora é hora de revisar tudo em conjunto e abrir uma pull request. Você mesmo mesclou a pull request (PR) de avaliações por estrelas; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, dividiríamos a funcionalidade, as atualizações das instruções, a atualização da skill e o agente de QA em algumas PRs separadas. Para simplificar o workshop, mantivemos todo o fluxo de filtragem e qualidade em uma sessão e um branch, com todas essas alterações incluídas nesta PR.

Nesta lição, você vai:

- aprender o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem;
- inspecionar toda a PR do recurso e as evidências de verificação;
- autorizar o Agent Merge somente depois da revisão e confirmar a mesclagem da PR.

## Cenário

Ao longo do fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar um recurso. Agora, a Tailspin Toys quer automatizar o trabalho restante da PR, mantendo a autorização de mesclagem sob o controle de quem desenvolve.

## Conheça o Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para concluir uma pull request no aplicativo GitHub Copilot. Quando você o habilita, a sessão do aplicativo lê a pull request e resolve o que estiver bloqueando a mesclagem — corrige verificações de integração contínua (CI) com falha, responde aos comentários de revisão e faz rebase quando necessário — e mescla assim que o GitHub permite. O Agent Merge é executado em segundo plano, continua funcionando após reinicializações do aplicativo e é desativado automaticamente quando a pull request é mesclada.

Até agora, você selecionou **Merge pull request** por conta própria. O Agent Merge pode assumir essa responsabilidade, mas sua capacidade de editar código e mesclar ainda exige autorização explícita. Revise as ações permitidas e o trabalho antes de conceder permissão para mesclar.

## Use o Agent Merge para gerenciar a PR

Com todo o código criado e revisado, vamos permitir que o Agent Merge gerencie o processo da PR.

1. Use o seletor de agentes para selecionar **Default agent**.
2. Selecione o menu suspenso ao lado de **Create PR**.
3. Selecione **Agent Merge**. O botão mudará para **Agent Merge**.
4. Selecione o botão **Agent Merge** para iniciar o processo. Selecionar a opção no menu suspenso, por si só, não inicia o processo.

O processo do Agent Merge começa. Ele vai:

- criar a pull request com título e descrição;
- se você iniciou a sessão a partir de uma issue, incluir uma referência à issue correspondente no corpo da descrição;
- fazer rebase ou lidar com possíveis conflitos de mesclagem com o branch de destino;
- acompanhar o processo de CI para garantir que todas as verificações sejam aprovadas;
- acompanhar a PR em busca de comentários de outras pessoas desenvolvedoras ou da revisão de código do Copilot e fazer alterações para resolvê-los;
- opcionalmente, mesclar a PR automaticamente quando tudo estiver concluído.

Vamos permitir que o Agent Merge também mescle a PR quando todas as verificações forem aprovadas.

5. Revise o diff da PR e as evidências de verificação antes de conceder permissão para mesclar.
6. Selecione o menu suspenso ao lado de **Agent Merge**.
7. Confirme se há uma marca ao lado de **Merge pull request**.
8. Peça explicitamente ao agente para fazer a mesclagem:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Acompanhe o progresso e resolva os bloqueios relatados. Antes de continuar, confirme que o status da PR é **Merged**; ter habilitado a permissão de mesclagem ou um agente em execução não confirma que a mesclagem foi concluída.

> [!IMPORTANT]
> O Agent Merge não ignora as proteções do repositório nem permissões ausentes. Resolva esses bloqueios antes de continuar.

## Resumo e próximas etapas

Você automatizou várias partes do processo de desenvolvimento, incluindo a geração, o teste e a validação do código e, agora, o processo da pull request. Você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem;
- inspecionou toda a PR do recurso e as evidências de verificação;
- autorizou o Agent Merge somente depois da revisão e confirmou a mesclagem da PR.

Em seguida, você [usará um canvas existente e criará um canvas de triagem][next-lesson] para explorar uma maneira mais completa de inspecionar, planejar e visualizar o trabalho com o agente.

## Recursos

- [Gerenciar issues e pull requests com o aplicativo GitHub Copilot][managing-issues-prs]
- [Sobre o aplicativo GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
