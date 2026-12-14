# **ð Observações**  

 ago. 25, 2026

## **\[CJ Tools\] Refinamento**

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com)

Anexos [\[CJ Tools\] Refinamento](https://calendar.google.com/calendar/event?eid=MGFoaG03ajczODdjOWhicHFlY2h0cmliMmRfMjAyNjA4MjVUMTcwMDAwWiBjX2I4ZmI1MzAwMzczY2Q2YjIyMjMyNjFiMDg0M2VkZGVjMmYxYjZiOTQwODI3ODQ0MGQ5M2NkMDZiMTc2NzUwYTFAZw)

  
  

### **Resumo**

A reunião revisou o backlog, definiu estratégias técnicas de roteamento e priorizou a análise de reabertura.  
  
**Priorização e Limpeza Backlog**  
O time identificou falhas na estruturação dos épicos e definiu a priorização de leads de alto valor. A integração de orientações sobre One-Time Password ao suporte foi estabelecida como essencial.  
  
**Decisões Técnicas de Implementação**  
A equipe definiu o roteamento do sistema, as permissões de acesso e a exibição de etapas via Back-end for Front-end. Ficou decidido adiar a funcionalidade de reabertura de tarefas para investigar riscos.  
  
**Planejamento de Desenvolvimento Ágil**  
O fluxo de execução foi organizado para garantir que a investigação técnica ocorra antes da criação de ofertas. O quadro de gestão será ajustado para refletir essas novas prioridades.

  
  

### **Decisões**

## **Alinhada**

  - **Notificações limitadas ao perfil ouro** As notificações na etapa de oferta serão enviadas exclusivamente para leads com perfil ouro, com base no histórico de isenção.
  - **Exclusão da etapa OTP nas notificações** A etapa de OTP será excluída das notificações de oferta neste momento, priorizando apenas o perfil ouro.
  - **Epico unificado para demandas comerciais** As demandas do time comercial serão consolidadas em um único épico, em vez de múltiplas estruturas fragmentadas.
  - **Implementação de tarefas em unidade única** As funcionalidades de rotas e checklists serão implementadas em uma única tarefa, sem a necessidade de divisão em sub-tarefas.
  - **Redirecionamento em rotas inválidas** O sistema redirecionará o usuário para a tela inicial ao detectar o acesso a rotas inexistentes ou sem autorização.
  - **Escopo abrangente para épico comercial** O escopo do épico comercial abrangerá todas as tarefas de edição, documentos, ofertas e checklists.
  - **Exibição fixa para etapas contratuais** As etapas de revisão e assinatura de contrato serão exibidas de forma fixa, mantendo o status indisponível até o momento adequado.
  - **Priorização centralizada no board** A priorização e a organização das demandas passarão a ser realizadas diretamente pelo board, em vez de pelo épico.

  

## **Arquivada**

  - **Exclusão da função de reabertura** A funcionalidade de reabertura de tarefas foi removida da entrega inicial e convertida em uma Spike para análise técnica.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=WtbGwCKuwKxGEaffSf1-DxIQOAIIigIgABgBCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=WtbGwCKuwKxGEaffSf1-DxIQOAIIigIgABgBCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[O grupo\] Revisar backlog: Revisar os itens duplicados e os épicos obsoletos presentes no backlog para limpeza do sistema.
  - \[Renan Santos\] Implementar perfil ouro: Criar filtro para identificar clientes com perfil ouro na etapa de oferta e configurar uma notificação específica para esse perfil.
  - \[Erika Miwa Takahama\] Documentar OTP: Incluir as etapas de resolução de problemas do OTP no documento oficial de tratativas.
  - \[Tatiana Nogueira\] Atualizar Épico: Atualizar a descrição do épico para contemplar todas as tarefas de checklist e de documentos.
  - \[Renan Santos\] Detalhar tarefas: Especificar os detalhes técnicos das tarefas relacionadas às rotas e às abas de checklist para a equipe de desenvolvimento.
  - \[O grupo\] Definir permissões: Estabelecer a regra de negócio para tratamento de erro em rotas não autorizadas, como redirecionamento para página inicial ou exibição de erro 404.
  - \[Renan Santos\] Configurar BFF: Implementar uma lista fixa de etapas no serviço BFF seguindo a ordem correta do layout definido.
  - \[Renan Santos\] Criar Spike: Elaborar spike para discutir a reabertura de etapas com o time de orquestração. Levar a discussão ao canal apropriado para alinhar as duvidas técnicas.
  - \[Naionara Ramos De Maceda\] Puxar tarefa Slack: Iniciar a tarefa relacionada ao Slack que estava no backlog. Ajustar o status da tarefa no board para colocá-la em movimento.
  - \[Renan Santos\] Organizar board: Priorizar as tarefas no board para garantir a ordem correta de desenvolvimento. Ocultar itens que ainda não estão prontos para desenvolvimento.

  
  

### **Detalhes**

  - **Limpeza do Backlog e Jira**: Renan Santos e Naionara Ramos De Maceda analisaram o backlog e as tarefas atuais, observando que existem 32 itens no backlog e 12 tarefas no total, sendo que muitas devem ser fechadas por terem sido criadas incorretamente. Eles identificaram que a caracterização de propostas como "épicos" para cada time foi um erro de estruturação que precisa ser corrigido, pois tais itens não deveriam ser tratados dessa forma.
  - **Priorização de Leads com Perfil Ouro**: Ronaldo Dias propôs a priorização do atendimento de leads identificados com "Perfil Ouro" para aumentar as taxas de conversão, já que o volume de propostas é alto. Renan Santos explicou que esse perfil consiste em usuários isentos de etapas anteriores (renda, residência e vistoria), que seriam verificados através de logs do Datadog para confirmar se os status anteriores foram aprovados.
  - **Integração de OTP no Suporte**: O time discutiu a necessidade de incluir orientações sobre o OTP (One-Time Password) no suporte consultivo, garantindo que o consultor saiba como instruir o cliente caso ocorram problemas, como o não recebimento de SMS. Tatiana Nogueira sugeriu que Erika Miwa Takahama documente essas tratativas para apoiar o direcionamento correto dos consultores.
  - **Ajuste no Escopo do Épico**: Tatiana Nogueira comprometeu-se a ajustar a descrição do épico para contemplar não apenas a lista de tarefas (checklist), mas também outros itens necessários, confirmando que revisariam o conteúdo com o apoio de Erika Miwa Takahama.
  - **Definição das Tarefas de Desenvolvimento**: Renan Santos delineou o planejamento das tarefas, que incluirá a criação de rotas específicas, uma aba de checklist baseada em fornecedores de clientes, e tarefas dedicadas para ofertas e documentos. Ficou acordado que estas podem ser agrupadas em tarefas únicas ou sub-tarefas para facilitar a revisão, conforme sugerido por Kauan Takeda.
  - **Roteamento e Permissões**: A equipe debateu a implementação técnica, decidindo que, ao acessar uma rota inexistente, o sistema deve redirecionar o usuário para a tela inicial para evitar telas de erro. Kauan Takeda enfatizou a importância de garantir que as permissões sejam configuradas corretamente para que apenas usuários autorizados tenham acesso às abas de tarefas.
  - **Estratégia de Exibição de Etapas**: Renan Santos propôs manter uma lista fixa das etapas no BFF (Back-end for Front-end) para garantir a ordem correta, em vez de depender exclusivamente da resposta da LAP (Laboratory/API). A regra estabelecida é exibir apenas as etapas que já atingiram o status "pending", com exceções para itens obrigatórios.
  - **Consistência de Nomenclatura**: Erika Miwa Takahama e o restante do grupo revisaram os nomes das etapas para assegurar consistência, discutindo que termos como "coleta biométrica" podem ser pouco intuitivos e poderiam ser alterados para "reconhecimento facial" ou similar no futuro, embora os nomes atuais sejam mantidos como referência por enquanto.
  - **Tratamento de Etapas Obrigatórias**: Ronaldo Dias e Renan Santos definiram que etapas como assinatura de contrato e revisão devem permanecer visíveis, porém indisponíveis, até que o cliente alcance o estágio correspondente, mesmo que não possuam um status "pending" no momento.
  - **Links Diretos para Tarefas**: Renan Santos decidiu não implementar links profundos (deep links) para tarefas individuais, pois o time concluiu que não há necessidade de compartilhar links específicos de tarefas no momento, mantendo a navegação principal baseada em abas.
  - **Fluxo de Conclusão de Tarefas**: Foi estabelecido que, ao concluir uma tarefa, o usuário receberá uma solicitação de confirmação; após a confirmação, o sistema atualizará o status e, se necessário, direcionará o fluxo para a etapa seguinte.
  - **Riscos de Reabertura de Tarefas**: Erika Miwa Takahama e Renan Santos discutiram os riscos de permitir a reabertura manual de tarefas, apontando que isso poderia gerar conflitos no orquestrador caso um usuário enviasse um novo documento enquanto uma análise estivesse em andamento.
  - **Decisão sobre a Funcionalidade de Reabertura**: Para esta entrega inicial, o grupo decidiu adiar a funcionalidade de reabertura de tarefas e criar uma "spike" para investigar as exigências de orquestração e possíveis problemas de concorrência. Ronaldo Dias observou que cerca de 80% dos casos de uso podem ser resolvidos sem essa funcionalidade, permitindo que o desenvolvimento siga sem bloqueios.
  - **Definição de Prioridades e Tarefas do Épico**: Renan Santos estabeleceu a priorização das atividades, destacando uma "spike" relacionada à reabertura de etapas ("steps") que deve ser tratada prioritariamente. Ficou definido que, após a "spike", a equipe avançará com a criação de rotas para abas de usuários e abas de tarefas, seguidas pela tarefa de criação de ofertas. Renan Santos orientou os participantes a consultarem o link do Figma e o bloco de notas disponibilizado para obterem contexto adicional sobre o trabalho.
  - **Definição de Fluxo de Trabalho e Atribuições**: Naionara Ramos De Maceda solicitou esclarecimentos sobre a ordem de execução entre uma tarefa pendente relacionada ao Slack e as novas tarefas discutidas. Renan Santos instruiu que a tarefa do Slack deve ser priorizada primeiro, com a devida atualização do status no backlog. Adicionalmente, ficou definido que Kauan Takeda seguirá a sequência das tarefas estabelecidas no épico, focando na "spike" e nas atividades subsequentes para desbloquear a criação de ofertas.
  - **Organização do Quadro de Gestão**: Renan Santos informou que realizará ajustes no quadro de gestão de tarefas ("board") para refletir as prioridades acordadas. O objetivo dessa ação é organizar a ordem correta das atividades e ocultar itens que ainda não estão prontos para desenvolvimento, garantindo que o gerenciamento do projeto ocorra de forma mais eficaz através do acompanhamento pelo board.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=WtbGwCKuwKxGEaffSf1-DxIQOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis