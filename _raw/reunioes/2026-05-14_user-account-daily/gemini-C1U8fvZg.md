# ð Observações  

 mai. 14, 2026

## \[User Account\] Daily

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com)

Anexos [\[User Account\] Daily](https://calendar.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjA1MTRUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit)

  
  

### Resumo

Reunião de alinhamento técnico sobre feature flags e integração de módulos de vistoria e infraestrutura.  
  
**Status da Feature Flag**  
Ajuste da Feature Flag para 100% AutoVist foi solicitado em staging e produção. O Pull Request aguarda conclusão do AutoRefinement para finalizar o processo.  
  
**Integração do novo widget**  
Decisão de agendar reunião entre Thiago Kido e David Alves Pereira para alinhar a integração do novo widget de vistoria com o time de arquitetura.  
  
**Módulos e infraestrutura técnica**  
Módulos de inspeção foram enviados para produção e o desenvolvimento de verificação para veículos com mais de 10 anos foi iniciado. Definições de infraestrutura seguem pendentes.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Thiago Kido\] Solicitar Revisão: Pedir a Renan ou Marcelinho a aprovação do Pull Request da Feature Flag de autovist.
  - \[Lucas Souza, Erika Miwa Takahama\] Definir Tarefas: Finalizar a definição de tarefas da jornada de vistoria. Passar definições para orquestrador priorizar a criação de artefatos.
  - \[Lucas Souza\] Agendar Alinhamento: Coordenar C-call incluindo Kid e David. Garantir entendimento mútuo sobre a jornada de vistoria.
  - \[David Alves Pereira\] Enviar PR: Concluir o desenvolvimento da lógica de verificação de idade veicular. Enviar o Pull Request para avaliação.
  - \[Andre Da Silva Cardoso\] Consultar Definições: Perguntar à Aurélio via Slack ou Sinc sobre as definições necessárias para uso do Socket IO.
  - \[Andre Da Silva Cardoso\] Alinhar Infraestrutura: Bater com Zanon sobre as limitações de infraestrutura para implementação do Socket IO.

  
  

### Detalhes

  - **Conversa inicial e interação sobre a série Friends**: Andre Da Silva Cardoso, David Alves Pereira e Erika Miwa Takahama iniciaram o encontro com uma conversa informal sobre o bem-estar de seus familiares e a saúde de seus filhos, mencionando situações de febre e gripes. O grupo também discutiu a série "Friends", abordando a familiaridade de cada pessoa com o programa, as diferentes épocas em que assistiram e observações críticas sobre o envelhecimento de certos temas e personagens da trama, especificamente o personagem Ross.
  - **Status da Feature Flag de inspeção**: Thiago Kido informou que acionou Edu para ajustar a \*Feature Flag\* para 100% \*AutoVist\* no \*FlagSmith\*, tanto em ambiente de \*staging\* quanto em produção. O \*Pull Request\* já está em processo de revisão; embora Aurélio tenha aprovado, a equipe aguarda uma etapa de \*AutoRefinement\* para concluir o processo, sendo sugerido o contato com Renan ou Marcelinho para suporte.
  - **Integração do novo widget de vistoria**: Andre Da Silva Cardoso trouxe à tona uma preocupação levantada por Ronaldo sobre a necessidade de integrar o novo \*widget\* de vistoria desenvolvido pela equipe à jornada de \*auto\* do time de arquitetura. Foi sugerido realizar uma reunião sincronizada na próxima semana, durante o encontro presencial, para alinhar os processos e evitar retrabalho, garantindo que as entregas estejam preparadas para a integração. Lucas Souza explicou que o time está alinhado com o orquestrador, precisando apenas finalizar a definição das tarefas e artefatos necessários para que a equipe de arquitetura possa priorizar a implementação. Foi decidido que uma reunião com Thiago Kido e David Alves Pereira será agendada para assegurar que todos tenham o mesmo entendimento sobre essa integração.
  - **Criação de módulos e lógica de inspeção**: David Alves Pereira compartilhou o progresso na criação dos módulos para o aplicativo base e para a criação de \*inspect\* (inspeção), os quais já foram enviados para produção. Além disso, a pessoa iniciou o desenvolvimento de uma funcionalidade para verificar se o veículo tem mais de 10 anos, uma vez que essa informação não é armazenada atualmente na inspeção. A pessoa pretende buscar os dados necessários via \*GraphQL\* na \*low application\* e, assim que concluído, enviará o \*Pull Request\* para avaliação.
  - **Alinhamento sobre ownership e infraestrutura de Socket IO**: Lucas Souza sugeriu ignorar a reunião de \*refinement\* agendada para o dia. Foi reafirmado que a definição de quem ficará responsável pelas inspeções e veículos será discutida no encontro presencial da próxima semana com Edu e Aurélio. Adicionalmente, Andre Da Silva Cardoso pretende buscar definições com a equipe de infraestrutura sobre as limitações do \*Socket IO\* para planejar sua implementação no terceiro trimestre, visando melhorar a experiência do usuário, apesar de a funcionalidade atual estar operacional.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Jkj2yYFN_Nt8aD2aGV3pDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis