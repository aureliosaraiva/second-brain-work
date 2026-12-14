# **ð Observações**  

 set. 2, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com) [~~Thiago Kido~~](mailto:thiago.kido@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjA5MDJUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### **Resumo**

Discussão sobre ajustes no painel de métricas e alinhamento técnico da gestão de débitos via Loan Application.  
  
**Otimização do painel métrico**  
A revisão do painel métrico confirmou a necessidade de ajustes na contagem de contratos para eliminar duplicidades. A lógica de dependência de dados continua sendo validada pelo time.  
  
**Gestão de débitos simplificada**  
A equipe definiu a simplificação do gerenciamento de débitos, permitindo edição e remoção manual direta com a atualização das permissões de acesso para a equipe de formalização.  
  
**Padronização técnica e operacional**  
A configuração do modal de débitos e a padronização dos motivos estabeleceram diretrizes claras para a implementação das APIs e a consistência dos dados de formalização.

  
  

### **Decisões**

## **Alinhada**

  - **Meta de contratos adicionada ao dashboard** A meta de 550 contratos pagos será incluída no dashboard para permitir o acompanhamento do progresso em relação ao alvo.
  - **Funcionalidade de marcar como pago fora do escopo** A funcionalidade de marcar débitos como pagos está excluída do escopo desta iniciativa por não ser uma prioridade atual.
  - **Escopo da iniciativa definido** A iniciativa focará exclusivamente na capacidade de cadastrar quatro tipos de débitos manualmente e na exclusão de débitos criados manualmente.
  - **Regra de anexo de comprovante definida** A obrigatoriedade de anexo de comprovante de pagamento foi definida como dinâmica, sendo necessária apenas para o tipo de débito 'IQ externo'.
  - **Edição permitida para todos os débitos** A edição de débitos foi liberada para todos os registros, independentemente de terem sido criados manual ou automaticamente.
  - **Configuração dos campos do modal de débito** O modal de adicionar débito foi definido com os campos de Tipo, Nome da Instituição, CNPJ (opcional), Valor, Vencimento e Descrição (opcional).
  - **Atualização da lógica de soma de débitos** A lógica de cálculo da soma de débitos na tela será atualizada para contabilizar todos os tipos de débito disponíveis, não apenas débitos veiculares.
  - **Mapeamento de tracking de segmentos** O tracking de comunicações via Segment deve ser mapeado e implementado na nova tela para garantir a captura das métricas.
  - **Validação comercial da lista de motivos** A lista consolidada de motivos de recuperação será enviada ao time comercial para validação da relevância dos itens.

  
  

### **Próximas etapas**

  - \[Ronaldo Dias\] Adicionar meta ao dashboard: Incluir o número alvo de assinaturas de contratos e a quantidade atual para monitorar a conversão.
  - \[Ronaldo Dias\] Ajustar dashboard: Solicitar uma nova versão do painel para corrigir o cálculo dos passos e a exibição correta dos novos steps.
  - \[Gustavo Bertolino\] Apoiar atualização do dashboard: Colaborar na visualização e implementação dos novos passos de contrato no painel.
  - \[Mariana Munari\] Criar documento de débitos: Elaborar um documento contendo as dúvidas técnicas e definições sobre a marcação de débitos como pagos ou removidos.
  - \[Vinicius Rodrigues\] Atualizar autorizações: Configurar permissões no projeto de autorizações para que o time de formalização possa criar e deletar débitos.
  - \[Erika Miwa Takahama\] Atualizar layout: Ajustar o design no Figma para incluir opções de edição e remoção de débitos. Refletir as novas regras de obrigatoriedade de anexos conforme discutido.
  - \[Vinicius Rodrigues\] Implementar anexos dinâmicos: Implementar a regra dinâmica para obrigatoriedade de anexos no BFF. Exigir o upload de comprovante apenas para débitos do tipo IQ externo.
  - \[Erika Miwa Takahama\] Alinhar layout IQ: Consultar Giovana para revisar o layout existente do IQ. Verificar a estrutura de exibição desses débitos na tela de revisão.
  - \[Renan Santos, Mateus Alcova\] Exibir texto Quitação: Implementar a lógica de exibição de texto específico na tela de revisão quando o tipo de transação for Quitação.
  - \[Mateus Alcova\] Ajustar soma débitos: Ajustar a soma da tela para incluir todos os débitos da lista completa, em vez de somar apenas o débito do veículo.
  - \[Mateus Alcova\] Mapear eventos Segment: Mapear e incluir eventos de comunicação no Segment para os novos passos da esteira.
  - \[Mariana Munari\] Consolidar artefatos técnicos: Condensar o resumo técnico da conversa em artefatos ou histórias de usuário, integrando os temas de Quitação e Débitos.
  - \[Vinicius Rodrigues\] Validar filtro contratos: Confirmar tecnicamente com o time de contratos se eles filtram os tipos de débitos ou se recebem a lista completa conforme esperado.
  - \[Erika Miwa Takahama\] Validar lista distratos: Exportar e enviar a lista de motivos de distrato para a equipe comercial validar quais itens fazem sentido para exibição no front.

  
  

### **Detalhes**

  - **Atualização do Dashboard e Steps**: Ronaldo Dias consultou Renato Filippelli sobre a implementação correta dos novos passos no dashboard, especificamente sobre a transição do "Contract Signature" antigo (em fase de \*sunset\*) para o novo fluxo, visando evitar contagens duplicadas. Ronaldo Dias observou disparidades nos eventos de formalização, notando que, de quatro leads aprovados, dois rodaram o processo antigo e um seguiu o novo, indicando uma falha na visibilidade da tela de escolha da proposta. Ronaldo Dias revisou a lógica com o objetivo de garantir que o dashboard somasse apenas os passos relevantes, sem sobrepor dados antigos e novos.
  - **Métricas do Funil e Baseline**: Ronaldo Dias apresentou métricas do dia 31, destacando uma taxa de escolha de proposta de 34% (28 leads) e um comportamento oscilante de métricas como OTP e biometria, mas com 13 clientes chegando à formalização e 5 continuando o processo. Para o dia anterior, a taxa de escolha de proposta foi menor que o pico, porém ainda acima do \*baseline\* de 26-27%. O grupo discutiu a necessidade de ajustar o dashboard para exibir indicadores de progresso mais claros, incluindo a meta de 550 contratos pagos sugerida por Gustavo Bertolino, para facilitar o acompanhamento do time.
  - **Gestão e Versionamento do Dashboard**: Gustavo Bertolino propôs versionar o código do dashboard em um repositório para evitar dependência exclusiva da máquina de Ronaldo Dias e facilitar a evolução da ferramenta. Ronaldo Dias explicou que o dashboard roda em Appscript e que a lógica atual foi validada pelos outputs, não pelo código em si, que é gerenciado pelo Cloud. Renan Santos questionou a necessidade de manutenção manual contínua, sugerindo que o Analytics deveria prover essas métricas de forma centralizada e oficial, embora tenha reconhecido que a solução atual é superior à disponível internamente.
  - **Correção de Bugs na Contagem**: Ronaldo Dias identificou que o dashboard estava apresentando erros de contagem nos passos de "Contract Generation" devido a uma falha na lógica de dependência de passos anteriores. O time concluiu que o dashboard provavelmente está esperando a conclusão do processo antigo para contar as assinaturas, causando a discrepância. Ronaldo Dias comprometeu-se a ajustar o script para considerar corretamente os novos passos, com Gustavo Bertolino se oferecendo para ajudar na validação dos dados.
  - **Gestão de Débitos na LAP**: Renan Santos discutiu a mudança no fluxo de débitos, onde, em vez de deletar registros, o sistema deve marcar como "pago" ou remover apenas quando necessário. A discussão focou em um dilema: se o débito veio do fornecedor, deve ser mantido ou sinalizado, mas se foi inserido manualmente pelo backoffice com erro, deve permitir a remoção completa (hard delete). Renan Santos defendeu manter a opção de deleção simples, pois o sistema de asset retém o histórico original, simplificando a interface para o time de formalização.
  - **Sincronização entre Asset e LAP**: Foi esclarecido que os débitos são listados no sistema "Asset" (origem) e copiados para a "LAP" (Loan Application) conforme regras de negócio fixas no backend ("formalization analysis"). Renan Santos explicou que a política de contrato apenas verifica se existem débitos, não os detalhes, e que o sistema consulta o fornecedor para buscar os dados. Existe um cenário onde débitos não são retornados pelo fornecedor, forçando um cadastro manual na LAP, o que justifica a necessidade de uma ferramenta para esse fim.
  - **Edição e Exclusão de Débitos**: Vinicius Rodrigues e Renan Santos debateram se seria necessário um indicador de "débito automático" para impedir a exclusão acidental de dados provenientes de bureaus. A conclusão foi simplificar o escopo da iniciativa: permitir o cadastro e a remoção manual para cenários onde a automatização falhou ou não foi possível. O time concordou que não seria necessário, por ora, criar uma lógica complexa de "status de pago" dentro da LAP, mantendo o foco na viabilização do cadastro manual.
  - **Riscos Operacionais na Deleção**: Vinicius Rodrigues questionou se o time de formalização poderia deletar indevidamente um débito necessário para a alienação do veículo. Renan Santos e Marcelo Rodrigues explicaram que a alienação exige a quitação dos débitos, e caso o time deletasse algo crucial, o problema seria identificado pelo sistema da BSP (Bolsa de Valores/Detran) durante o processo, agindo como uma rede de segurança.
  - **Obrigatoriedade de Anexos**: O grupo discutiu se seria obrigatório anexar comprovantes (boletos) para novos débitos. Foi decidido que não é necessário anexar documentos para a maioria dos casos, mas que para "IQ externo", o sistema deve exigir o anexo de um boleto. Vinicius Rodrigues esclareceu que o front-end e o BFF deverão tratar essa regra de obrigatoriedade de forma dinâmica baseada no tipo de débito selecionado.
  - **Edição de Campos**: Foi decidido que todos os campos dos débitos cadastrados manualmente serão editáveis, permitindo flexibilidade para o backoffice. O time concluiu que, caso um débito automático precise ser alterado, ele poderá ser editado ou removido e recadastrado manualmente, não havendo necessidade de criar um fluxo de edição complexo para origens distintas, pois não existe um processo de sincronização contínua que sobrescreveria essas edições.
  - **Manutenção de Artefatos e Acessibilidade**: Renan Santos notou problemas de contraste e acessibilidade no artefato de design apresentado por Erika Miwa Takahama, prometendo adicionar regras de acessibilidade. Vinicius Rodrigues instruiu o time sobre como utilizar a ferramenta de comentários no artefato, permitindo que as decisões tomadas na reunião sejam incorporadas diretamente à documentação técnica.
  - **Permissões de Acesso**: Vinicius Rodrigues destacou que, como o time de formalização passará a ter a responsabilidade de cadastrar e deletar débitos, as permissões no sistema de autorizações deverão ser atualizadas. O time confirmou que, além das permissões atuais de "visualizar" e "editar", será necessário adicionar as permissões de "criar" e "deletar" débito para o perfil da formalização.
  - **Configuração do modal para adição de débitos**: A equipe definiu os campos necessários para o modal de inclusão de débitos, que incluem tipo, nome da instituição, CNPJ, valor, vencimento e descrição. Ficou estabelecido que o CNPJ e o campo de descrição serão opcionais. Além disso, para qualquer débito adicionado, incluindo os automáticos, haverá um botão de remoção acompanhado de um modal de confirmação, e um botão de detalhes para visualizar as informações do débito.
  - **Funcionalidade de edição de débitos**: Foi discutido o comportamento da edição de débitos já cadastrados. O sistema permitirá que o usuário altere os campos e, caso haja alguma modificação, o botão de salvar será habilitado para efetivar a atualização. Não haverá bloqueio de edição enquanto o usuário não interagir com o formulário, evitando complexidade desnecessária na interface.
  - **Integração e exibição do débito do tipo IQ (Quitação)**: O grupo debateu a inclusão do tipo IQ (Quitação) na listagem de débitos. Como o IQ é um débito externo identificado após a assinatura do contrato, sua presença na tela de revisão de propostas é rara, ocorrendo apenas em casos de distrato ou reestruturação. Ficou decidido que, caso surja a necessidade de exibição, a interface deverá tratar o IQ com um rótulo específico (como "dívida do financiamento"), dado que o campo de descrição pode ser genérico.
  - **Ajuste na lógica de soma de débitos**: Foi identificado que a funcionalidade de soma na tela de revisão atualmente considera apenas débitos veiculares. Mateus realizará a alteração necessária para que a soma considere a lista completa de débitos, incluindo o IQ e outros tipos de débitos, garantindo que o valor total da proposta seja calculado corretamente.
  - **Verificação de filtros no sistema de contratos**: Vinicius e Renan levantaram a dúvida sobre se a equipe de contratos filtra os tipos de débitos recebidos ou se processa todos os itens. A equipe decidiu realizar testes diretamente na API para confirmar se o sistema de contratos está recebendo todos os débitos, assegurando que não haja perda de dados por falta de suporte a novos tipos.
  - **Padronização da lista de motivos de débitos**: Renan apresentou um levantamento consolidado de 79 motivos de débitos extraídos de diferentes sistemas (MDO, Core e AutoRefin), notando inconsistências e itens ausentes em certas plataformas. Erika ficará responsável por exportar essa lista em formato de planilha para que o time comercial valide quais itens devem permanecer, garantindo uma fonte única da verdade para a aplicação.
  - **Planejamento e paralelização de tarefas**: Renan orientou sobre o fluxo de desenvolvimento, sugerindo a criação de um artefato técnico para orientar a implementação das histórias de usuário e a paralelização das tarefas de IQ e débitos, caso o time identifique viabilidade operacional. Mariana ficou responsável por consolidar as definições técnicas desta reunião para direcionar o início do desenvolvimento.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=-DFzRgila9BbCMCedOezDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis