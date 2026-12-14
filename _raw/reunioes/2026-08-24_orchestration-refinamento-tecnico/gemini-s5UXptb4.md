# **ð Observações**  

 ago. 24, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjA4MjRUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?usp=drive_web&tab=t.qfr8tyo4fzfg) 

  
  

### **Resumo**

Discussão sobre a persistência de dados em sistemas legados e ajustes necessários na integração de fluxos.  
  
**Estratégia de persistência dados**  
O sistema LAP será mantido como repositório de condições para atender auditorias e Backoffice. O uso do identificador de precificação garante a integridade da origem das informações.  
  
**Gerenciamento estado das propostas**  
A persistência de alterações ocorrerá via salvamento manual pelo usuário. A reexecução da política de contrato será delegada integralmente ao back-end para assegurar a consistência dos dados.  
  
**Integração novas rotas contratuais**  
As etapas de revisão e assinatura exigirão mapeamento de rotas exclusivas. A lógica de fluxo foi ajustada para suportar a transição entre o web e os widgets.

  
  

### **Decisões**

## **Alinhada**

  - **Persistência de dados mantida na LAP** A estratégia de armazenamento das condições de oferta será mantida na entidade \`conditions\` da LAP para garantir acesso histórico e auditoria, em vez de depender de consultas diretas ao serviço de \`pricing\`.
  - **Inclusão de campos faltantes em conditions** Os campos de simulação ausentes, como Detran e taxas de juros, serão adicionados ao schema da entidade \`conditions\` para suprir as necessidades de exibição da nova tela de revisão.
  - **Validação de proposta via back-end** A verificação de validade e alteração da proposta será realizada pelo back-end, utilizando a versão da LAP, e não através do front-end.
  - **Mapeamento de rotas por step** O sistema de roteamento do CJ Web passará a utilizar rotas específicas mapeadas individualmente para cada novo step, eliminando a utilização de uma rota genérica para o contrato.
  - **Migração integral para novo fluxo** A transição para o novo fluxo será completa (100%), descontinuando o fluxo antigo após a validação e estabilização do novo modelo.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=ziJWRDNejsHxh4O-ZrfVDxIVOBABMgUIigIgABgBCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=ziJWRDNejsHxh4O-ZrfVDxIVOBABMgUIigIgABgBCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Ronaldo Dias\] Validar dados em Analytics: Confirmar se a base analítica de Pricing possui os eventos de simulação replicados para garantir a disponibilidade histórica dos dados.
  - \[Gustavo Bertolino\] Consultar Pricing: Consultar a equipe de Pricing sobre a política de replicação e a disponibilidade futura dos eventos de simulação gerados pelas propostas.
  - \[Renato Filippelli\] Verificar integridade da L\_A\_P: Verificar se a L\_A\_P permite alterações diretas via pet ou se há bloqueios que garantam a integridade dos dados vinculados ao Price ID.
  - \[Vinicius Rodrigues\] Incluir campos LAP: Incluir os campos faltantes na LAP e realizar o mapeamento dentro de conditions.
  - \[Vinicius Rodrigues\] Atualizar graphic: Alterar o graphic para viabilizar o uso da query que traz todos os dados de conditions.
  - \[Mateus Alcova\] Configurar busca dados: Utilizar a query para trazer todos os dados de conditions durante a busca de revisão.
  - \[O grupo\] Avaliar Pricing: Avaliar com a equipe de Pricing a viabilidade de manter os dados oficiais em uma estrutura consultável para futuro refatoramento.
  - \[Vinicius Rodrigues\] Definir Campos: Definir os nomes dos campos que serão adicionados em conditions. Adiantar essa definição para permitir a continuidade do desenvolvimento.
  - \[Mateus Alcova\] Abrir Pull Request: Abrir o pull request no Critas Lab incluindo os campos definidos. Garantir que as alterações estejam prontas para utilização.
  - \[Gustavo Bertolino\] Atualizar CJ Web: Mapear o step de proposal review para completed no CJ Web. Implementar a lógica de direcionamento para o próximo passo de contrato.
  - \[Gustavo Bertolino\] Alinhar Pull Request: Entrar em contato com os desenvolvedores responsáveis pela PR para esclarecer o propósito das rotas revisao contrato e assinatura contrato, verificando se o novo componente de revisão de proposta se alinha ao fluxo de proposta.
  - \[Gustavo Bertolino\] Revisar Pull Request: Realizar um review detalhado na PR da equipe, questionando a estrutura de rotas e enviando a planilha de referência sobre o step proposal review customer como guia.
  - \[Gustavo Bertolino\] Analisar regra da Hub: Investigar a regra da Hub para os novos steps e determinar como ela deve se comportar após a conclusão da revisão da proposta.
  - \[Gustavo Bertolino\] Implementar callback: Adicionar o callback on complete no CJ Web para disparar o gatilho necessário e testar o fluxo completo de conclusão das tarefas.

  
  

### **Detalhes**

  - **Discrepância sobre a fonte de dados da simulação**: Gustavo Bertolino e Renato Filippelli discutem a necessidade de decidir entre buscar dados diretamente do sistema de "Pricing" ou utilizar o recurso "Conditions" no sistema LAP. Inicialmente, a equipe considerou alterar o fluxo para obter todos os dados necessários diretamente de "Pricing", mas notaram que o recurso "Conditions" no LAP está incompleto, faltando campos essenciais.
  - **"Pricing" como Fonte da Verdade**: Marcelo Rodrigues reforça que "Pricing" é a fonte oficial da verdade. Eles argumentam que é fundamental utilizar o "Pricing ID" (identificador de precificação) para garantir que os dados da simulação foram gerados oficialmente pelo motor de "Pricing", evitando a inserção manual de dados não verificados na LAP ([00:02:33](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.v05kyzelisk1)).
  - **Uso do "Conditions" na tela de oferta**: Vinicius Rodrigues esclarece que a tela de oferta do Front-end não consulta o recurso "Conditions" do LAP durante a simulação em tempo real. O recurso "Conditions" é alimentado apenas após a escolha da oferta e a gravação dos dados, servindo como uma etapa subsequente ([00:04:17](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.57qlyo5hj00k)) ([00:06:48](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.qededvz7w0ix)).
  - **Retenção de dados e partição em "Pricing"**: Marcelo Rodrigues e Vinicius Rodrigues discutem que os dados em "Pricing" possuem uma estratégia de partição semanal e um expurgo de 5 meses. Ronaldo Dias expressa preocupação de que essa retenção possa ser insuficiente para auditorias ou consultas históricas de longo prazo, caso a equipe dependa apenas do motor de precificação ([00:07:49](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.eeieqvrr0h2m)) ([00:23:41](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.bxkdrr713wxr)).
  - **Preocupações com Analytics**: Ronaldo Dias levanta a questão de como a equipe de Analytics consultará os dados se eles deixarem de popular o sistema LAP. A equipe conclui que é necessário garantir que esses dados estejam disponíveis em um ambiente analítico, seja via "Pricing" ou replicação, para evitar lacunas na visão histórica dos negócios ([00:09:56](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.eqyqduktvz4)) ([00:13:43](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.jezt7uil5hem)).
  - **Mapeamento de campos necessários**: A equipe identifica os campos que precisam ser mapeados e exibidos, incluindo taxas do Detran (identificadas como "additional costs" em "Pricing"), taxas de juros (diárias, mensais e anuais), valor solicitado, IOF e o custo efetivo total ([00:15:37](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.m9zib9tatmbv)) ([00:19:29](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.g55f8aujaz3x)).
  - **Consenso sobre a estratégia de persistência**: A equipe decide que não eliminará o uso de "Conditions" no LAP. O consenso é continuar utilizando o LAP para armazenar as condições, incluindo os novos campos faltantes, para atender às necessidades de auditoria e do Backoffice, enquanto utilizam o "Pricing ID" para garantir a origem da informação ([00:13:43](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.jezt7uil5hem)) ([00:34:20](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.avqgt4yf3f8o)).
  - **Acesso a dados históricos**: Ronaldo Dias e os demais participantes debatem a importância de manter dados persistidos para propostas antigas. Eles concordam que, embora a simulação seja volátil, a foto da proposta escolhida precisa ser preservada para consultas futuras de contratos ou processos de "Topup" ([00:24:47](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.fqpd82a3xhtz)) ([00:31:18](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.anfbw3bjmuun)).
  - **Workflow de edição de proposta**: Vinicius Rodrigues, Mateus Alcova e Renato Filippelli discutem o fluxo de edição da proposta. Eles esclarecem que a confirmação da alteração ocorrerá no modal de edição, que disparará a atualização dos dados no LAP vinculando ao novo "Pricing ID" ([00:42:02](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.q4c379ymxrew)) ([00:44:41](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.f9ytxj1bvo2f)).
  - **Comportamento do botão "Salvar"**: O time alinha que o botão "Salvar Alterações" no modal de edição realizará a persistência dos dados no LAP. Ao retornar à tela principal, a interface carregará os dados recém-imputados, garantindo que o estado visual da proposta esteja atualizado e consistente com a nova simulação escolhida pelo cliente ([00:45:27](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.rllcx3cik7op)) ([00:48:23](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.sn8ol5gzxavv)).
  - **Persistência da Simulação e Fluxo de Alteração**: Gustavo Bertolino esclarece que a simulação realizada não é persistida imediatamente até que o usuário selecione a opção de salvar alterações. Se o usuário confirmar a alteração, um fluxo distinto é disparado, relacionado ao passo de personalização, o qual requer uma diferenciação clara do fluxo de salvamento atual ([00:51:28](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.ku6tt18n2qi1)). Caso uma proposta já esteja aprovada, qualquer alteração do usuário submete a proposta a uma reanálise, exigindo que ela passe novamente pela política de contrato ([00:52:12](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.m6lvlf4vjxhk)).
  - **Identificação de Status da Proposta**: A equipe discute como definir se uma proposta é "válida" ou "aprovada" para determinar o estado da tela. Vinicius Rodrigues destaca a dificuldade em identificar se uma proposta foi validada, uma vez que não existe uma fonte de dados clara para essa verificação ([00:52:52](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.xesyb94phgb1)). Marcelo Rodrigues (Marcelinho) ressalta a ausência de um ID da última proposta aprovada ou de um meio para comparar os dados atuais com os anteriores ([00:53:30](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.vlouih6ofkmt)).
  - **Gerenciamento de Estado no Front-end**: O grupo avalia a possibilidade de usar armazenamento local no front-end ou condições lógicas para rastrear alterações na proposta durante a sessão. Marcelo Rodrigues (Marcelinho) sugere que um rótulo visual pode ser suficiente, observando que o estado volta a ser considerado válido caso o usuário desfaça as alterações ([00:54:05](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.m7hxfnihu819)). Vinicius Rodrigues menciona que a solução funciona bem em uma mesma sessão, mas alerta para casos em que o usuário troca de dispositivo e perde a referência ([00:54:37](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.jotyy4gbar2o)).
  - **Lógica de Reexecução da Política**: Marcelo Rodrigues (Marcelinho) explica que o objetivo é apenas exibir um rótulo na tela, e a política de contrato será reexecutada pelo sistema de qualquer forma, garantindo segurança no processo ([00:55:16](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.hwb1clu3l72c)). Vinicius Rodrigues e Gustavo Bertolino confirmam que a determinação de rodar ou não a política será feita via back-end, utilizando a versão da LAP, e não baseada no front-end ([00:56:17](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.cnzmlaqk8g6g)).
  - **Coordenação de Nomenclatura de Campos**: Vinicius Rodrigues planeja compartilhar os nomes dos novos campos de condições para que Mateus Alcova possa avançar com os pull requests nos repositórios "Critas Lab" e "Plataforma Grafical". Gustavo Bertolino se dedicará às tarefas no CJ Web, focando na transição do passo de "revisão de proposta" para "concluído" e na lógica de navegação para a etapa de contrato ([00:56:54](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.ncvtfh8u950k)).
  - **Desafios de Roteamento para Etapas de Contrato**: Mateus Alcova explica que o CJ Web utiliza um arquivo de configuração de jornada para definir caminhos iniciais, o que gera desafios de roteamento para as novas etapas de contrato, já que o widget atual não renderiza automaticamente as novas telas ([00:57:42](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.os5auiikxi6m)). O grupo avalia a necessidade de adaptar a lógica de roteamento ou criar propriedades personalizadas para mapear essas novas etapas ([00:58:58](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.ude2riglkais)).
  - **Implementação de Novas Rotas**: Mateus Alcova observa que Renata submeteu um pull request no CJ Web definindo rotas específicas, como "revisão contrato" e "assinatura contrato", com o objetivo de eliminar a dependência da rota genérica do widget de contrato ([01:00:08](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.39083z968scu)). Gustavo Bertolino conclui que o mapeamento direto dessas novas rotas para os novos passos resolverá os conflitos de roteamento anteriores ([01:01:09](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.sqtzsej62lnk)).
  - **Controle de Navegação entre Widget e Web**: A equipe debate a responsabilidade pelo controle de roteamento, concluindo que o CJ Web acionará a estrutura conforme a conclusão das etapas ([01:02:39](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.pq8ac9o3zwew)). Mateus Alcova esclarece que a revisão de proposta e a assinatura são fluxos distintos, e a conclusão de um passo disparará automaticamente a próxima etapa ([01:03:39](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.dhg9xch4c152)).
  - **Definições de Nomenclatura de Etapas**: A equipe define os nomes das etapas como "contract review customer" (após a revisão de proposta) e "contract signature customer" (a tela final de sucesso com instruções de assinatura), confirmando a necessidade de rotas exclusivas para cada uma ([01:04:36](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.20j7b23897gr)).
  - **Estrutura de Widgets**: Mateus Alcova aponta que o widget possui roteamento interno, o que exige atenção especial na integração com o CJ Web ([01:06:24](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.2jpryvi1wa48)). É confirmado que a antiga página de revisão de proposta será descontinuada em favor da nova estrutura ([01:08:06](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.ut9jjeynrnms)).
  - **Análise Técnica do Widget de Assinatura**: Mateus Alcova analisa o código do novo widget, o "Contract Sinatory App", para entender seu funcionamento interno de rotas ([01:08:50](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.t3ozktjotu8a)). Eles identificam que o widget utiliza parâmetros de "modo" e caminhos específicos para decidir qual tela renderizar ao ser carregado ([01:10:42](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.stvc6rg1kztn)).
  - **Geração de Contrato e Identificação de Plataforma**: A equipe discute o uso do "platformID" (CTC) necessário para a renderização correta do widget ([01:12:30](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.fac41katoo1a)). Mateus Alcova esclarece que o número do contrato é obtido via requisição POST ou GET ao carregar a tela, similar aos fluxos de biometria ou documentoscopia ([01:14:51](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.mzhyqvxm4tox)).
  - **Fluxo Atual e Regras da Hub**: O grupo revisa o fluxo atual de "Contract Onboarding", "Generation" e "Signature", controlado pela Hub ([01:15:58](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.2yo3v4i4cjgf)). Mateus Alcova explica que a Hub abstrai essas etapas hoje, redirecionando o usuário para a tela de contrato, mas esse comportamento será ajustado para integrar o novo passo de revisão de proposta ([01:18:46](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.czb02aa2ik8o)).
  - **Contexto de Sessão do Usuário**: Gustavo Bertolino questiona como o CJ Web diferenciará a necessidade de exibir uma tela de preview ou uma de assinatura pendente caso o usuário reinicie o processo ([01:22:33](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.owd9v7okwp9c)). Mateus Alcova explica que a Hub utiliza lógica baseada em passos pendentes para essa distinção, e a equipe precisa garantir que o novo passo de revisão de proposta seja incorporado a essa lógica ([01:24:26](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.dmxclogvjhcf)).
  - **Alinhamento sobre a Revisão de Proposta**: Gustavo Bertolino e Mateus Alcova planejam alinhar com as equipes responsáveis as nomenclaturas de "contract review" nos pull requests, para garantir que o novo passo de revisão de proposta seja corretamente tratado e não gere conflitos com implementações de compatibilidade ([01:25:39](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.y435zr84mpv8)).
  - **Estratégia de Revisão de Pull Requests**: A equipe decide realizar uma revisão detalhada dos pull requests existentes no CJ Web para compreender se as rotas estão sendo criadas corretamente para cada tela, evitando rotas genéricas ([01:31:17](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.a16mn9qx3r6r)). Eles também planejam verificar como a lógica das flags de funcionalidade afetará o fluxo ([01:34:25](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.7a0v4a4zcxec)).
  - **Planejamento Final**: A equipe define o uso de "use callbacks" em React para disparar a conclusão de tarefas ([01:35:45](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.mgoejodkcqsm)). As próximas ações incluem finalizar as revisões dos pull requests e assegurar que a lógica da Hub contemple todas as novas etapas desenvolvidas ([01:36:59](https://docs.google.com/document/d/1SuAOINxFJmlwi8lU61T4XC4J5fvwLdVbtcVs5UXptb4/edit?ouid=108913238464406425154#heading=h.s1j8jikwrgeq)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ziJWRDNejsHxh4O-ZrfVDxIVOBABMgUIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 24, 2026

## **\[Orchestration\] Refinamento Técnico - Transcrição**

### **00:00:00**

  

**Gustavo Bertolino:** pegar do da simulação de

**Renato Filippelli:** Ah, então eu tinha entendido que a gente ia abrir uma discussion para avaliar se de fato faz sentido a gente continuar normalizando os

**Mateus Alcova:** Что?

**Gustavo Bertolino:** price.

**Renato Filippelli:** dados de prings, mas a primeiro momento a gente iria alterar hoje o conditions para ter todos os dados que a gente precisa para não precisar bater em price

**Gustavo Bertolino:** Não, a gente não,

**Renato Filippelli:** mais.

**Gustavo Bertolino:** a gente e alteraria só a gente iria por esse caminho se tivesse só o Detran faltando ali, mas como a gente viu que tem mais campos que a LAP não tem conditions,

**Renato Filippelli:** Não

**Gustavo Bertolino:** aí a gente entendeu, a gente foi pelo outro caminho, ó. Então vamos pegar da simulação de pring mais se basear no que tá em conditions ali,

**Mateus Alcova:** É,

**Gustavo Bertolino:** entendeu?

**Renato Filippelli:** era só o

**Mateus Alcova:** tem a Não era,

**Renato Filippelli:** Dra.

**Mateus Alcova:** Renato. Eu achava que era, mas tinha eh valores eh como posso falar? aquele textinho pequeno, por exemplo, aquela porcentagem eh dos juros ali mensais e anuais, sabe?

**Renato Filippelli:** Mas isso tem

**Mateus Alcova:** Eh,

**Vinicius Rodrigues:** até até mesmo IOF não Hein?

  
  

### **00:00:57**

  

**Mateus Alcova:** na Lap não tem isso,

**Renato Filippelli:** Ah.

**Mateus Alcova:** ó. O que tem na Lap é o CT total, que é é lá embaixo. Aí vai ter, Renato,

**Vinicius Rodrigues:** Eh,

**Mateus Alcova:** aquele ali ele é o o sobre o valor financiado, os juros sobre o valor financiado. É um algo bem específico ali da das conditions da de price mesmo. Eh, e tem até o valor total a pagar também,

**Gustavo Bertolino:** É,

**Mateus Alcova:** né?

**Gustavo Bertolino:** é aqui dessa tela aqui, eu acho que a única coisa que tem lá na lap seria essa taxa de cadastro aqui. Ô ô Mateus,

**Vinicius Rodrigues:** E e o e o CT,

**Mateus Alcova:** O o CT,

**Gustavo Bertolino:** ô Marcelo,

**Vinicius Rodrigues:** né?

**Mateus Alcova:** o IOF, o valor solicitado.

**Vinicius Rodrigues:** EF não tem LAP

**Mateus Alcova:** Não, não tem.

**Gustavo Bertolino:** e não é,

**Mateus Alcova:** Ah, tá, tá bom. Vi, achava que tinha

**Gustavo Bertolino:** tem aí a gente viu que tem os campos defasados lá,

**Mateus Alcova:** vir.

**Gustavo Bertolino:** deprecados,

**Vinicius Rodrigues:** não.

**Gustavo Bertolino:** né, que a gente também pensou que daria para reaproveitar, mas a gente não viu que não são preenchidos, né, que estão lá dentro da LAP e não no no responso de

  
  

### **00:01:51**

  

**Renato Filippelli:** A onde vocês estão?

**Gustavo Bertolino:** praz.

**Renato Filippelli:** Qual, qual informação vocês estão pegando da Lap? Eh, qual objeto?

**Gustavo Bertolino:** Então vamos lá,

**Renato Filippelli:** Desculpa.

**Gustavo Bertolino:** ó.

**Mateus Alcova:** É

**Gustavo Bertolino:** Atualmente o que o Mateus fez a de montagem de querer é para alimentar essa parte aqui.

**Mateus Alcova:** condicions.

**Gustavo Bertolino:** Tudo isso aqui ele consegue pegar da láp. Aí para esse modal aqui tem coisas que não conseguimos pegar da láp e não era só o Detran, tá? Se fosse só o Detran, a gente a gente qual que era o plano?

**Mateus Alcova:** Isso.

**Gustavo Bertolino:** Gravar na lap e seguir a vida. Só que depois o o Mateus levantou eh outros campos que ele que ele que ele entendeu que também não estão lá na Lapi, tal como ele tinha pensado. Então aí a gente hum eu não acho o melhor caminho.

**Renato Filippelli:** E porque a gente não inclui também,

**Gustavo Bertolino:** Eu acho que Price Sim é a fonte da verdade. Ela que tem a simulação ali,

**Renato Filippelli:** Mas não,

**Gustavo Bertolino:** a foto da simulação. Por que que a

**Renato Filippelli:** esse é um problema médio e longo prazo.

  
  

### **00:02:33**

  

**Gustavo Bertolino:** gente

**Renato Filippelli:** Hoje a gente não consulta prem assim nesse esquema de de detalhe,

**Mateus Alcova:** There we

**Renato Filippelli:** sabe?

**Gustavo Bertolino:** a simulação é toda baseada em no responso de price

**Renato Filippelli:** Eu eu isso, mas a gente não bate em pring de novo,

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** hoje.

**Marcelo Rodrigues (Marcelinho):** não,

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** Pat, a gente quando a gente faz a integração para BSP, a gente não passa esses dados abertos, a gente passa o ID, o simulation ID.

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** E através desse, Simulation ID que tem a garantia que não foi qualquer pessoa que gravou na lap.

**Renato Filippelli:** Não, não entendi esses passos paraa frente, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Eh, porque assim,

**Gustavo Bertolino:** Eu

**Marcelo Rodrigues (Marcelinho):** a gente tem duas situações, certo? A LAP, ela mostra a foto ali da operação, o que que foi eh feito na operação. Se a gente começa a colocar esses dados externos, a gente não tem garantia que esses dados aí realmente foram computados por dentro de price. Então, a gente tem inclusive uma questão até meio que legal ali, né?

  
  

### **00:03:23**

  

**Marcelo Rodrigues (Marcelinho):** Eh, como é que é garantido que eu fiz essa emulação por pricing? Eu preciso de um pricing ID, porque a nossa plataforma oficial é pricing, ela tem o regulatório lá dela. Ah, não, você tem o pricing ID, tem. Então, ó, oficialmente foi simulado por lá. Aí quando chegar na BSP, você recebe esse simulation ID aí, certo? E aí você vai, ele eles vão consultar os as condições através desse simulation ID,

**Renato Filippelli:** Price ID,

**Marcelo Rodrigues (Marcelinho):** do pring ID. Isso.

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** Então, é um identificador que tá lá, porque é a única jeito de você saber que aquilo foi gerado por pricing. Você não tem,

**Renato Filippelli:** Uhum.

**Marcelo Rodrigues (Marcelinho):** você tem a garantia da origem.

**Renato Filippelli:** É, mas os condistos estão normalizados ali para facilitar a busca do das informações ali como consulta mesmo.

**Marcelo Rodrigues (Marcelinho):** Então,

**Renato Filippelli:** Eu talvez uma sugestão minha eh seria é que assim a gente tá pensando em parar de usar conditions, pelo que eu tô entendendo. Não faz sentido a gente fazer os dois, ou é um ou é outro.

  
  

### **00:04:17**

  

**Gustavo Bertolino:** É, eu entendo que

**Renato Filippelli:** Ou a gente deixa normalizados os dados onde já tão,

**Gustavo Bertolino:** é

**Renato Filippelli:** ou a gente vira tudo para de fato olhar para pre.

**Marcelo Rodrigues (Marcelinho):** Isso é

**Renato Filippelli:** Agora ter os dois eu acho ruim,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** Legal, gente.

**Renato Filippelli:** tá?

**Gustavo Bertolino:** é porque assim a a oferta já se baseia todo em no response e todo

**Marcelo Rodrigues (Marcelinho):** Да.

**Gustavo Bertolino:** de pricing. Por quê? Porque a chamada de simulation é feita usando como interface ali proposos, mas o response para alimentar todos os campos de oferta ali, ele é ele vem do do response de price, ele não vem da dos campos ali de conditions.

**Renato Filippelli:** Ele não vê conditions da lap.

**Gustavo Bertolino:** Eu, pelo que eu analisei,

**Vinicius Rodrigues:** Ja.

**Renato Filippelli:** O front,

**Vinicius Rodrigues:** Vamos lá ver.

**Gustavo Bertolino:** não,

**Renato Filippelli:** o front pega conditions da lap.

**Marcelo Rodrigues (Marcelinho):** A tela

**Vinicius Rodrigues:** É,

**Gustavo Bertolino:** não.

**Vinicius Rodrigues:** a tela não precisa, né?

**Marcelo Rodrigues (Marcelinho):** não,

**Vinicius Rodrigues:** Porque o que ela o que ela exibe em tela foi a a simulação que ela acabou de fazer.

  
  

### **00:04:58**

  

**Gustavo Bertolino:** Essa tela aqui não precisa.

**Vinicius Rodrigues:** Então já é o retorno da simulação, não é o retorno do que Amazonia Conditions.

**Marcelo Rodrigues (Marcelinho):** isso

**Renato Filippelli:** Não.

**Vinicius Rodrigues:** Depois que a gente seleciona uma oferta e clica em salvar, aí a gente armazena em conditions. Só que só que depois disso a gente já vai pra próxima etapa, né? Que depois da tela de oferta. Então a gente não precisa ler de conditions. A gente fez tudo ali em simulação, em tempo de comunicação com pricing. Condition salvou.

**Marcelo Rodrigues (Marcelinho):** Só essa tela de revisão, né?

**Vinicius Rodrigues:** É, agora seria tela de revisão.

**Gustavo Bertolino:** É, tanto é que no meu,

**Marcelo Rodrigues (Marcelinho):** Só essa tela de revisão faz a consulta.

**Gustavo Bertolino:** tanto é que na minha quebra inicial a ideia era tipo basicamente pegar o que tem aqui de estrutura inclusive do dos campos que estão aqui mapeados e replicar isso para pra tela de

**Renato Filippelli:** Essa

**Gustavo Bertolino:** revisão. Mas aí a gente tem que pegar a foto dessa simulação que foi gerada, não gerar uma nova, mas a

**Renato Filippelli:** dúvida, essa essa tela a gente não pega nada de lap.

**Gustavo Bertolino:** estrutura

**Renato Filippelli:** Conditions mesmo?

  
  

### **00:05:53**

  

**Vinicius Rodrigues:** Não,

**Mateus Alcova:** Aparentemente não era,

**Vinicius Rodrigues:** Não precisa.

**Gustavo Bertolino:** pelo que analisei do código,

**Mateus Alcova:** sabe?

**Gustavo Bertolino:** não é todo baseado no No.

**Mateus Alcova:** Yeah.

**Gustavo Bertolino:** do que proposal os chama lá do do kit e e o to kit ele ele ele tem esse método do não tudo bem,

**Renato Filippelli:** Não, mas o front não é o kit.

**Gustavo Bertolino:** mas assim ele chama o proposal e o proposal chama price, ele não faz busca de dados pela pelo recurso de conditions ali.

**Mateus Alcova:** e galáp,

**Gustavo Bertolino:** Ele se baseia exclusivamente no responso de pricing.

**Mateus Alcova:** né? Eh, e trazendo mais insumos,

**Gustavo Bertolino:** M.

**Mateus Alcova:** Renato, ele faz isso porque esse WID foi uma cópia de um de um componente já existente em Prod, né, na esteira antiga. Então, né, Mar, ele foi muito copiado de lá, né, tipo e adequado pro, acho que só mudou o back end, né, que a gente tá usando o low application proposo daí, né, né, Mariana? Acho que na outra lá não sei se usava também,

**Vinicius Rodrigues:** Não, e e não só esse,

**Mateus Alcova:** se tem contexto também.

**Vinicius Rodrigues:** né?

  
  

### **00:06:48**

  

**Vinicius Rodrigues:** A gente não usa conditions porque não tem como usar conditions na tela de oferta. Conditions é um subrecurso que é alimentado depois com oferta escolhida. Então,

**Ronaldo Dias:** Yeah.

**Vinicius Rodrigues:** enquanto o cliente tá simulando e eh enquanto ele tá na tela de oferta, condicions ainda não existe. Selecionou, gravou, próxima etapa e armazena em conditions e vai pra próxima etapa. E então então essa tela de revisão seria o primeiro case que olharia pro para pro recurso

**Mateus Alcova:** Boa

**Vinicius Rodrigues:** conditions, né?

**Mateus Alcova:** isso.

**Vinicius Rodrigues:** A gente viu que é um subcurso ainda muito anêmico, né? Ainda não contém todas as informações que a gente precisa exibir em tela.

**Mateus Alcova:** Exato.

**Vinicius Rodrigues:** Aí por isso que veio o questionamento, pô, é melhor eu eu acrescentar em conditions informações de pricing ou é melhor bater direto em pricing já dado que eu tenho aqui o ID que tem a foto dessa dessas dessa dessa condição. E aí talvez a gente só usa hoje por questões, é, históricas, né, que foi aquela discussão que eu mandei ali hoje na dele, porque acho que anteriormente a gente realmente não não gravava por muito tempo a essa foto e a gente tinha a gente tinha que fazer essa gravação do nosso lado, né?

  
  

### **00:07:49**

  

**Vinicius Rodrigues:** o o a BU que ficar responsável por gravar essa condição. Aí o pessoal lá de Price, o Marcelo, eh até até comentou, né, que essa tabela de simulação, ela tem uma um particionamento semanal, então durante 7 dias você consegue bater e recuperar isso rapidamente. Depois ele vai paraa outra partição onde essas esses dados continuam existindo, só um pouco mais lenta, mas ainda não torna inviável consultar direto de pricing, tá? Então a informação existe, vai ficar gravada lá. Eh, para sempre, para sempre não,

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** eu acho que no no resumo no resumo da ópera,

**Vinicius Rodrigues:** Não sei

**Renato Filippelli:** Так.

**Gustavo Bertolino:** eu acho que nem a médio nem a curto prazo essa Eh,

**Vinicius Rodrigues:** se

**Gustavo Bertolino:** solução seria o um caminho para pra gente, tipo, eh, não fazer agora, sabe? M.

**Vinicius Rodrigues:** outra grande vantagem, tá? se a gente for realmente usar esse ter um end point para trazer as as condições ali via price, eh a as mesmas informações que a gente usou na tela de oferta, a gente vai usar na tela de revisão, porque o end point vai trazer a mesma informação com a mesma Não. fatura, porque é a mesma coisa, né?

  
  

### **00:09:01**

  

**Vinicius Rodrigues:** Tanto quando você quando você simula, você traz n condições, quando você bate pro prende, você traz uma, mas são os mesmos campos com os mesmos nomes. Então a gente só ia a gente só vai, como são ídlicar ali o BFF, mas praticamente fazendo a mesma chamada. Então fica até fácil na hora de montar essa próxima tela, que é você só tem, você tem que montar exatamente como foi feito a tela de oferta.

**Renato Filippelli:** Faz sentido.

**Vinicius Rodrigues:** Mas essa provocação,

**Marcelo Rodrigues (Marcelinho):** Mas a tua provocação é muito boa.

**Vinicius Rodrigues:** se a gente não,

**Marcelo Rodrigues (Marcelinho):** É desculpa

**Vinicius Rodrigues:** desculpa, Marcelinho,

**Marcelo Rodrigues (Marcelinho):** falando.

**Vinicius Rodrigues:** só ia falar que a provocação do Renato deve continuar alimentando conditions é válida, né?

**Marcelo Rodrigues (Marcelinho):** Exatamente isso que eu tava falando agora.

**Vinicius Rodrigues:** Ah, boa.

**Marcelo Rodrigues (Marcelinho):** É isso mesmo. Concordo. Porque a gente deveria mandar tudo como depercated de lá e deixar externo. Que nem o que nem a gente faz com person.

**Gustavo Bertolino:** Eu

**Marcelo Rodrigues (Marcelinho):** A gente tem um person ID e a version apontando lá. O pricing ID é como se fosse um identificador único que aponta para lá.

  
  

### **00:09:56**

  

**Renato Filippelli:** tá Talvez, talvez foi pensado nisso, em alguma coisa de de analíticos, fazer alguma coisa com esse

**Marcelo Rodrigues (Marcelinho):** Exato. Aí que é a

**Renato Filippelli:** dado.

**Marcelo Rodrigues (Marcelinho):** treta.

**Gustavo Bertolino:** acho que é mais para atender a esteira antiga, na verdade. Porque lá eles passam ainda os campos abertos, só no final ali que é usado o fluxo de BSP cont que aí já vira para premir,

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Renato Filippelli:** Mas mesmo Pricing Ed,

**Gustavo Bertolino:** né?

**Renato Filippelli:** eu acho que Pricing não é evento, não, não dá para fazer esse link, sabe,

**Ronaldo Dias:** Eh,

**Gustavo Bertolino:** Como assim não dá para

**Ronaldo Dias:** eu eu vi eu vim entrar aqui para provocar um pouco disso e perguntar de dados também,

**Gustavo Bertolino:** fazer?

**Renato Filippelli:** deixa

**Ronaldo Dias:** gente. Tô aproveitando a deixa. É, eu quando a gente começou a discutir me ver esse ponto de preocupação, porque como que a Analytics vai consultar o dado? Eu não sei, eu não conheço as bases de price, eu não sei se tem. Aí, esse era um ponto que eu ia vir perguntar se vocês conhecem. Base analítica de Price. Isso tem evento replicado na events.

  
  

### **00:10:56**

  

**Ronaldo Dias:** Porque hoje não é uma dor,

**Marcelo Rodrigues (Marcelinho):** Acho que não. M.

**Ronaldo Dias:** porque analíticas consegue ver tipo as condições da proposta porque tá replicado na LAP, na esteira nova, mas se a gente passar não usar, eu vou ter que direcionar eles para pegar de algum outro lugar, muito provavelmente alguma base de pricing. E aí eu ia ver se vocês manjam, senão a gente teria que perguntar pra galera, porque temos que além de pensar desse aspecto funcional, pensar também ponto de vista de de dados analíticos ali. Não é um problema se não tiver, talvez a gente só tem que pedir pra datita replicar alguma coisa e garantir que tenha, mas só pra gente costurar a entrega como um todo, porque senão a gente gera um buraco em analytics que perde essa

**Gustavo Bertolino:** Mas como é?

**Ronaldo Dias:** visão.

**Gustavo Bertolino:** Hoje a gente passa tudo via Price na hora que a gente gera simulação e e persiste o price,

**Renato Filippelli:** Não tenho conditions,

**Marcelo Rodrigues (Marcelinho):** Não, mas mas a gente grava em conditions.

**Renato Filippelli:** né?

**Ronaldo Dias:** Como disf.

**Marcelo Rodrigues (Marcelinho):** É. Mas a ideia aqui não é a gente tirar, tá, Ronaldo?

**Gustavo Bertolino:** hum.

**Marcelo Rodrigues (Marcelinho):** Assim, pelo menos não, médio prazo, eu também não vejo a gente parar de

  
  

### **00:11:44**

  

**Ronaldo Dias:** Tá.

**Renato Filippelli:** é que mas talvez seja um problema a gente não colocar esses dados

**Marcelo Rodrigues (Marcelinho):** gravar esses

**Renato Filippelli:** lá que a gente tá falando de pegar direto de

**Marcelo Rodrigues (Marcelinho):** novos. Ah, sim. Então, mas aí seria um ponto de evolução se eles realmente precisam entrar nesse nível de detalhe. E aí? Aí, cara, a gente já tá explorando o online, eu acho que a gente já tá errado. O online não deveria se preocupar com dados analíticos, já tem um problema de dados aí bem grande. A gente ficou nerando online porque a gente precisa de dado analítico, cara. Não faz o menor sentido assim, a gente tem que ter uma réplica mais robusta,

**Renato Filippelli:** É,

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** mas eu quebraria tipo,

**Ronaldo Dias:** E

**Renato Filippelli:** será que hoje a gente usa esses dados se a gente deixar de colocar esses que a tá colocando em tela,

**Marcelo Rodrigues (Marcelinho):** É.

**Renato Filippelli:** vai ser um problema. Acho que o maior desafio é entender isso, né? Porque hoje tem condicions por algum motivo, talvez motivo nenhum, ou talvez de fato, como o Ronaldo trouxe analíticos alguma

  
  

### **00:12:33**

  

**Marcelo Rodrigues (Marcelinho):** Ja.

**Ronaldo Dias:** É, eu acho que é um mix, tá?

**Renato Filippelli:** coisa.

**Ronaldo Dias:** Porque eu até tava vendo o eu fui procurar assim essa questão dos dados, né, que que eu lembrava que tinha a questão da retenção, né, por um período, depois não achava que não tinha, mas que o Vinicius comentou tem, só muda a performance ali do do retorno do dado. E essa mensagem de do desses dessas persistência de dados em pricing, ela é relativamente recente. É coisa de do ano passado isso aí eu encontrei o o releases lá de fin risk,

**Marcelo Rodrigues (Marcelinho):** Exato. Varí.

**Ronaldo Dias:** é coisa que eles emitiram ano passado, então até antes disso é precisava do dado tá replicado em algum lugar. Então acho que eh naquela época fazia sentido e talvez por isso continuou-se. Aí acho que esse é um ponto. O outro problema é eh além dessa questão histórica que talvez a gente não precise ir paraa aplicação, pode ser que alguém construiu alguma visão de dados pensando nisso, né? Eu imagino eu que os controles do Zé da Estera nova, ele deve estar usando as queres que eu passei para ele. Se eu não sei qual é a querer de pricing, muito provavelmente ele não deve tá sabendo, não saberia de onde consultar, de outro lugar.

  
  

### **00:13:43**

  

**Ronaldo Dias:** Mas eh eu acho que a gente, eu não adicionaria campos novos. Se a gente vê que esse não é o futuro, o futuro deveria ser o price, eu não adicionaria campos novos na LAP. Eu deixaria, eu garantia que os que estão lá seguem. E aí acho que a outra batalha é como que a gente disponibiliza em ambiente analítico os dados de price caso eles não existam.

**Renato Filippelli:** อ

**Ronaldo Dias:** Eu acho que é o caminho melhor é esse. Aí a galera faz os joins nas queres que precisarem lá do que a gente ficar replicando muito dado do nosso lado, tá? Eu iria numa linha

**Gustavo Bertolino:** Tá? Então, a pergunta a ser feita é para Pricing e é quanto a eh a o disparo desses eventos no que

**Ronaldo Dias:** dessa.

**Gustavo Bertolino:** a em cada proposta que é gerada lá via Priceend, certo?

**Marcelo Rodrigues (Marcelinho):** Então, a gente tem evento lá, vocês sabem.

**Gustavo Bertolino:** Não faço ideia.

**Ronaldo Dias:** Não sei se eu tô abrindo eventos agora aqui.

**Gustavo Bertolino:** Eu queria é queria entender a pergunta sem feita.

**Ronaldo Dias:** Pera aí, já

**Marcelo Rodrigues (Marcelinho):** É, deixa eu pedir para ir aqui.

**Ronaldo Dias:** descobriu.

**Gustavo Bertolino:** Eu preciso perguntar isso para ele, certo? Quanta replicação.

  
  

### **00:14:37**

  

**Renato Filippelli:** Eles não vão entender a nossa pergunta. A gente precisa dar umas voltas um pouco maior,

**Ronaldo Dias:** É.

**Renato Filippelli:** pegar o contexto de analytics e entender,

**Gustavo Bertolino:** Então

**Renato Filippelli:** gente, a gente precisa ter isso normalizado nesse evento ou a gente pode partir para outro que talvez não esteja replicado hoje e a gente precisa pedir para sem replicar.

**Gustavo Bertolino:** então aí eu volto uma casa para trás que é tipo, vamos usar a estrutura ali de conditions para alimentar Yeah.

**Vinicius Rodrigues:** Так.

**Gustavo Bertolino:** ar essa tela principal e a gente se resguardar quanto a emissão de evento. E para essa parte aqui a gente usaria os dados de

**Renato Filippelli:** Não, mas o conditions hoje a gente não mudaria,

**Gustavo Bertolino:** pricing.

**Renato Filippelli:** Gu, assim, o que tá tem, o que tem hoje a gente nem tiraria, deixaria, mas a provocação é essas informações que a gente tá lendo de price,

**Gustavo Bertolino:** Uhum.

**Renato Filippelli:** elas deveriam estar em conditions. Acho que essa provocação

**Gustavo Bertolino:** Ah, sim. Eu a eu acho que quanto a isso não tenho dúvida.

**Renato Filippelli:** só,

**Gustavo Bertolino:** Não não não deveria ter um descasamento entre o que tá em pricing e o que tá lá gravado em conditions.

  
  

### **00:15:37**

  

**Gustavo Bertolino:** Porque assim, uma vez que ele persistiu ali na oferta, ele gravou um price ID. O que vier de simulação de condições desse pr tem que bater com o que tá vindo na láp ali.

**Renato Filippelli:** acho que as informações continuam sendo replicadas, isso não muda. Só que esses atributos novos a gente precisa.

**Marcelo Rodrigues (Marcelinho):** os novos é que a gente não persiste hoje,

**Renato Filippelli:** Exato. Acho que a provocação é mais essa, tipo esses

**Marcelo Rodrigues (Marcelinho):** a gente precisa criar os novos campos, né?

**Ronaldo Dias:** Eh, esses campos, vocês têm ideia de como eles, qual que é o nome? Desculpa, Vini, fura fila. Qual que é o nome dos campos novos que a gente tá falando no na Page Price? Só para ver se existe na última versão do evento,

**Vinicius Rodrigues:** Hum. Deixa eu

**Marcelo Rodrigues (Marcelinho):** É todos dessa telinha,

**Ronaldo Dias:** que existe um evento de Simulation Summary Tabajara,

**Vinicius Rodrigues:** pegar,

**Renato Filippelli:** Tá

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** bajara.

**Ronaldo Dias:** o

**Vinicius Rodrigues:** ó. Vamos lá. Primeira de Detran que é Detran

**Ronaldo Dias:** Works.

**Vinicius Rodrigues:** Fi.

**Gustavo Bertolino:** É aqui em pricing, tá dessa maneira aqui.

  
  

### **00:16:36**

  

**Ronaldo Dias:** Vamos lá. Tem registration fee

**Vinicius Rodrigues:** Não, perdão. Eh, tô tô lendo o nome que que a gente que a gente deu.

**Ronaldo Dias:** value.

**Vinicius Rodrigues:** Eh, additional additional cust. É, é custos adicionais. Acho que tava lá.

**Mateus Alcova:** Ah,

**Vinicius Rodrigues:** Essa acho que você tava É.

**Mateus Alcova:** tava embaixo ali. Ah, o detrf é esse valor então, né, Vini?

**Vinicius Rodrigues:** Isso são dados,

**Mateus Alcova:** Ah,

**Vinicius Rodrigues:** são custos tradicionais.

**Mateus Alcova:** você tinha falado.

**Ronaldo Dias:** Ah,

**Vinicius Rodrigues:** É porque para no contexto de alto é Detran,

**Mateus Alcova:** Ah,

**Ronaldo Dias:** vale.

**Vinicius Rodrigues:** no contexto de outra BU vai ser outro outra taxa,

**Mateus Alcova:** faz sentido. Eh,

**Vinicius Rodrigues:** né?

**Mateus Alcova:** legal.

**Ronaldo Dias:** E aí, qual era o outro? Só pra gente confirma se tem tudo aqui. Aí eu só bato uma quer e ver se retorna. Talvez o problema está resolvido e a gente não precisa nem

**Mateus Alcova:** Aí, Ronaldo, os outros são bem difíceis de saber o nome exato,

**Ronaldo Dias:** sofrer.

**Mateus Alcova:** porque são taxas de juros, tipo, eh, é uma taxa.

  
  

### **00:17:22**

  

**Mateus Alcova:** Calma aí, você consegue ver, Igor no Ah, não, eu pego aqui.

**Gustavo Bertolino:** Mas vocês querem ver em pricing, não é isso?

**Mateus Alcova:** Isso. de todos os campos estão tá tendo na no evento lá.

**Ronaldo Dias:** É.

**Mateus Alcova:** Eh, é, são taxas de juros, eh, Ronaldo, em cima do valor financiado. Então, eu não sei como ver aí em price sobre isso

**Gustavo Bertolino:** Não,

**Mateus Alcova:** aí.

**Gustavo Bertolino:** vamos ver em simulation

**Ronaldo Dias:** Mas de onde a gente tá pegando?

**Gustavo Bertolino:** primeiro.

**Ronaldo Dias:** Ah, tá. A gente tá batendo em Simulation. no Simul tá

**Gustavo Bertolino:** Não, pera aí.

**Ronaldo Dias:** traduzindo.

**Gustavo Bertolino:** Vamos, vamos por partes. É esses campos aqui que a gente tá discutindo,

**Mateus Alcova:** É exato.

**Gustavo Bertolino:** certo? M.

**Mateus Alcova:** Pera aí que vamos ver mais a sua tela. Go.

**Ronaldo Dias:** voltar.

**Mateus Alcova:** Acho que você parou de compartilhar aí.

**Ronaldo Dias:** Foi mal, acho que eu roubei

**Mateus Alcova:** Aí tá aí.

**Gustavo Bertolino:** Boa.

**Ronaldo Dias:** tela.

**Gustavo Bertolino:** Então,

  
  

### **00:18:07**

  

**Mateus Alcova:** Ahã.

**Gustavo Bertolino:** ó, o o front aqui, a parte de oferta, ele bate no propôo que replica o que tá vindo de pricing, certo? Então aqui, ó, esse detran é a taxa do Detran,

**Mateus Alcova:** Isso.

**Gustavo Bertolino:** que aqui vai ser detran, fi, mas lá no no em pricing é tá dentro de additional posts

**Ronaldo Dias:** Additional.

**Gustavo Bertolino:** composition.

**Ronaldo Dias:** Pera aí.

**Mateus Alcova:** Isso mesmo.

**Ronaldo Dias:** Será que então? Acho que não era bem o que eu tava vendo,

**Mateus Alcova:** Eh,

**Ronaldo Dias:** hein?

**Mateus Alcova:** não, não. É, acho que a composição ele quer dizer o o costs valonaldo, acho que é a soma de de todos, né? Não. Ah, agora fiquei na dúvida também.

**Ronaldo Dias:** É porque eu tenho additional costs vale. Additional costs.

**Mateus Alcova:** Você tem um composition?

**Ronaldo Dias:** Não, acho que esse é o Será que esse não é um pós-processamento?

**Mateus Alcova:** No,

**Renato Filippelli:** Оп.

**Ronaldo Dias:** Porque eu tenho um additional costs aqui que eu acredito que pode ter mais de um. Será que esse não é um pós-processamento nosso em algum canto que tá agrupando?

**Vinicius Rodrigues:** Ja.

  
  

### **00:19:29**

  

**Vinicius Rodrigues:** Eu eu tenho eu tenho o mapeamento aqui dos campos de o que que a gente o nome que a gente deu e o nome que tá na em pring. Qual que vocês estão querendo saber agora?

**Ronaldo Dias:** Eh,

**Gustavo Bertolino:** é o você quer saber de

**Ronaldo Dias:** taxa do Detran, né, que a gente tá tentando seguir a ordem aqui, pelo que eu entendi,

**Vinicius Rodrigues:** Ah, mandei alguns aí, né? Tipo valor receber IOF também já deixei aí.

**Ronaldo Dias:** né?

**Mateus Alcova:** Jesus.

**Vinicius Rodrigues:** Tarifa de cadastro. Detran é aquele additional. É o additional aqui, ó. Detran seria esse. Qual que seria o próximo da lista ali?

**Mateus Alcova:** seria os juros aí daí eh Vini que tá num textinho menor ali, ó, eh sobre os juros,

**Vinicius Rodrigues:** Perfeito.

**Mateus Alcova:** sobre o valor financiado. Então são as as porcentagens em cima

**Vinicius Rodrigues:** É,

**Mateus Alcova:** disso.

**Vinicius Rodrigues:** esses aí é o inter rate e diário, mensal anual.

**Mateus Alcova:** Ah, tá ali,

**Vinicius Rodrigues:** Esse,

**Mateus Alcova:** né?

**Vinicius Rodrigues:** isso,

**Mateus Alcova:** Tá 2.34.

**Vinicius Rodrigues:** esse fica dentro de pricing,

  
  

### **00:20:19**

  

**Mateus Alcova:** Isso, isso mesmo. Inter rate. OK.

**Vinicius Rodrigues:** ele vai seguindo esse padrão aqui, tá? Total rate. Aí tem o mensal, o diário e o anual, monthly, daily e o anual.

**Gustavo Bertolino:** que é isso aqui, certo?

**Vinicius Rodrigues:** Perfeito. Isso daí. Isso. Exatamente isso aí.

**Mateus Alcova:** Isso.

**Vinicius Rodrigues:** Inter

**Gustavo Bertolino:** Consegue ver aí,

**Mateus Alcova:** Вот.

**Vinicius Rodrigues:** R.

**Ronaldo Dias:** Pera aí, deixa eu voltar aqui de novo.

**Gustavo Bertolino:** Ronaldo?

**Ronaldo Dias:** Ó, então o low amount e o additional costo. Agora eu tava vendo a parte de taxa.

**Gustavo Bertolino:** Tá. É o que taxa?

**Ronaldo Dias:** Não é o interest

**Gustavo Bertolino:** É o set, é o taxa de cadastro.

**Ronaldo Dias:** ratefly valy, né? Eu tô vendo o valor mensal aqui. Eu acho que deve ficar lindo dessa estrutura aqui, né? Porque ela é uma lista, né?

**Gustavo Bertolino:** Isso. Interest rate.

**Ronaldo Dias:** Então eu devo ter vários tipos.

**Gustavo Bertolino:** Aí tem o diário, mensal e o anual.

**Ronaldo Dias:** Ah, tem um monfle aqui, ó.

  
  

### **00:21:28**

  

**Ronaldo Dias:** Monfle value.

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** É isso mesmo.

**Ronaldo Dias:** Então tem a taxa mensal. Qual seria o outro aí que a gente teria?

**Mateus Alcova:** O anual daí taxa anual

**Ronaldo Dias:** É, o anual não parece ter aqui não, hein?

**Mateus Alcova:** critéria. Tem mais para baixo ali,

**Ronaldo Dias:** Ou será que ele vem com

**Vinicius Rodrigues:** Ele vem preenchido, né? É, é,

**Ronaldo Dias:** o

**Vinicius Rodrigues:** é porque ali você tem o arrei,

**Mateus Alcova:** Ronaldo.

**Vinicius Rodrigues:** o esquema do arrei, né? Mas em vez de ser mensal, ali estaria o valor, a informação anual.

**Ronaldo Dias:** Ah, tá. Seria um anual aqui, né? Esse aqui é só um exemplo,

**Mateus Alcova:** Ah, tá.

**Ronaldo Dias:** então. E são esses, gente?

**Vinicius Rodrigues:** Isso. Total apagar, que é o é o valor total, né? Incluindo juros,

**Mateus Alcova:** Verifica.

**Vinicius Rodrigues:** é o total payments. Deixa eu ver qual que é o nome aqui. Total payments.

**Ronaldo Dias:** Total payments desse campo

**Vinicius Rodrigues:** Total. Ah, aí, ó. Fechou.

**Ronaldo Dias:** aqui.

  
  

### **00:22:26**

  

**Vinicius Rodrigues:** E por fim, eh, curso efetivo total ao mês e ao ano.

**Ronaldo Dias:** A sete mensal tá aqui.

**Gustavo Bertolino:** Set não tem

**Vinicius Rodrigues:** Mesmo mesmo esquema, né? Você vai ter que Ele vem com isso.

**Ronaldo Dias:** É, ele deve ter um outro aqui porque ele é um rei.

**Gustavo Bertolino:** sos.

**Ronaldo Dias:** Pera aí. Beleza. E esse era o último que aí eu vou pra pergunta de 1 milhão. Isso aqui tá replicado.

**Renato Filippelli:** Eu

**Ronaldo Dias:** Não, mas essa essa que eu vou descobrir agora.

**Mateus Alcova:** B

**Renato Filippelli:** lembro que o pessoal é eu gosto de causar, né, gente? Vou causar. Eu lembro que alguém do backoffice precisou salvar alguma coisa em conditions, porque não tinha price nem credit experience. Luiz, eu do nome aí dos os as features de pessoas, né?

**Gustavo Bertolino:** Mas aí mínima, né? Eu acho que é alguma coisa de renda lá que ele prestou para assistir na

**Renato Filippelli:** Tá em

**Gustavo Bertolino:** LAP.

**Vinicius Rodrigues:** conditions é um mínimo incomodo,

**Gustavo Bertolino:** Isso porque não vinha de pring.

**Vinicius Rodrigues:** né?

**Renato Filippelli:** conditions.

**Gustavo Bertolino:** Aí ele fez o cálculo em long proposal e aí deu aquela discussão toda.

  
  

### **00:23:41**

  

**Gustavo Bertolino:** Ah, não pode morar em proposal porque é cálculo e aí morou em propôo e ele persistiu na lata em alguma em algum recurso lá.

**Renato Filippelli:** Acho que a partir daí que eu me confundi que a gente pegava de conditions o resto, mas não é só para esse cenário. O front, o backof, você pega da onde?

**Mateus Alcova:** daap, eu acho.

**Renato Filippelli:** Opa, então já temos um da lá de price.

**Mateus Alcova:** Sim,

**Renato Filippelli:** Sì.

**Mateus Alcova:** tem, teria que confirmar. Acho que é bom confirmar, né? Antes de baixar aqui. Pera aí.

**Vinicius Rodrigues:** Uma coisa que me preocupou que vi na mensagem é que ele fala que é eles, o Marcelo explica sobre esse ponto aí do paronamento semanal e aí com estratégia de espurgo de 6 meses. Aí fala, se não me engano,

**Ronaldo Dias:** Ah, então esses que o dado dura seis meses.

**Vinicius Rodrigues:** esse espurgo de 6 meses significa espurgar 5 meses, perdão, tá? 5 meses. Então, penso de vida de uma proposta tá de boa, porque nenhuma proposta dura cinco meses, né? Mas para consultas futuras aí

**Renato Filippelli:** Depende.

  
  

### **00:24:47**

  

**Ronaldo Dias:** Hum. É. E depende,

**Vinicius Rodrigues:** complicaria.

**Renato Filippelli:** E se for proposta de proposta?

**Ronaldo Dias:** depende.

**Renato Filippelli:** proposta de proposta,

**Vinicius Rodrigues:** Proposta de proposta.

**Renato Filippelli:** sei lá, o topup que tá fazendo a que precisa pegar informações,

**Vinicius Rodrigues:** Perfeito.

**Renato Filippelli:** não sei se vem o caso.

**Mateus Alcova:** Ah, entendi.

**Ronaldo Dias:** Eh, a gente pode, nesse caso, a gente poderia buscar em loa, né, para pro top, mas eu tenho um pouco de receio porque home é longa essa esteira de home.

**Renato Filippelli:** Eu

**Ronaldo Dias:** A proposta não dura tudo isso, mas se um cliente voltar e a gente quiser, sei lá, saber o valor que ele pediu na época e só reexecutar análise de crédito de novo, eh, não sei, hein, que imagina em home, por exemplo, sei lá, o cliente não tem o abitóvel dele,

**Renato Filippelli:** Nossa,

**Ronaldo Dias:** aí ele parou operação lá no final.

**Renato Filippelli:** dá umas um medo quando você fala dessas coisas porque ele me dá lembranças. Desculpa.

**Ronaldo Dias:** Porque você não tinha uma bit ou não saiu do seu apartamento?

**Renato Filippelli:** Sei lá. Isso aí é só rolo. Isso aí.

**Ronaldo Dias:** Aí a pessoa tem que correr atrás para regularizar e não é rápido essas paradas demora.

  
  

### **00:25:46**

  

**Ronaldo Dias:** E o L tá lá, tá tudo bonitinho. Provavelmente quando essa pessoa volta a condição dela já expirou, ela vai passar de novo para uma análise de crédito, mas aí você minimamente sabe quanta a pessoa tava querendo, né? Você já tem informação, informação não sumiu, né? Pode não ser um problema, tá? Mas eu acho que pro fim histórico, tipo de auditoria e tudo mais, eh, eu acho que é ruim o dado sumir,

**Vinicius Rodrigues:** Pois é,

**Marcelo Rodrigues (Marcelinho):** É bem ruim.

**Ronaldo Dias:** tá?

**Marcelo Rodrigues (Marcelinho):** É que eu acho que a volumetria é gigantesca. Imagina,

**Vinicius Rodrigues:** é isso que eu ia

**Marcelo Rodrigues (Marcelinho):** cada simulação vai ser guardada para sempre.

**Vinicius Rodrigues:** perguntar.

**Ronaldo Dias:** É simuloso. É,

**Marcelo Rodrigues (Marcelinho):** Se a pessoa ficar lá brincando lá de clica clica, tá gerando um monte.

**Mateus Alcova:** É, é complicado mesmo.

**Ronaldo Dias:** pô, realmente, hein? Se olhar por essa ótica,

**Mateus Alcova:** Não, Ronaldo, é até estranho. Ah, por exemplo,

**Ronaldo Dias:** caramba.

**Mateus Alcova:** hoje na no de oferta, a gente faz um post paraa simulação, né, para, pô, começar todo o cálculo ali, né?

  
  

### **00:26:40**

  

**Mateus Alcova:** Aí se a gente for e querer eh trazer esse esse end point também para pra revisão, a gente vai ter que fazer um point get low low application proposal para trazer os dados, né?

**Gustavo Bertolino:** É, eu acho que essa seria esse é eu eu entendo que seria o melhor caminho, porque aí eu tô pegando a foto do que foi gerado de simulação ali e aí a foto que que a proposta passou a a a catar, né?

**Mateus Alcova:** É, mas essa foto também ela não vai bater em price e também daqui 5 meses não pode ser verdade.

**Gustavo Bertolino:** É aí

**Marcelo Rodrigues (Marcelinho):** uma réplica de

**Mateus Alcova:** Isso é uma réplica de É uma réplica mesmo,

**Marcelo Rodrigues (Marcelinho):** pricing.

**Mateus Alcova:** né? salvo na base. Então, em uma outra base.

**Renato Filippelli:** É um Jason no na L application.

**Marcelo Rodrigues (Marcelinho):** Ó,

**Renato Filippelli:** A gente salva condições de algumas condições de pring

**Marcelo Rodrigues (Marcelinho):** isso é,

**Mateus Alcova:** Isso.

**Marcelo Rodrigues (Marcelinho):** talvez o caso seja trava na application de repente.

**Renato Filippelli:** hoje.

**Marcelo Rodrigues (Marcelinho):** Por qual a treta que eu levantei aqui? Pô, primeira coisa, o dado ele é externo, então eu não tenho garantia que realmente a gente atualizou de da lap da da de pricing.

  
  

### **00:27:44**

  

**Marcelo Rodrigues (Marcelinho):** Onde vem esse dado? A gente não tem confiança. É um dado qualquer. Se eu colocar, se alguém for lá dar um pet na lap, eu troquei o

**Renato Filippelli:** Não, não, mas, ô Marcelinho,

**Marcelo Rodrigues (Marcelinho):** número.

**Renato Filippelli:** hoje o a Lápis só faz a publicação do dos dados de objeto com base na resposta de price ID. Então,

**Marcelo Rodrigues (Marcelinho):** Mas o pet bloqueia isso.

**Renato Filippelli:** meio não tem

**Marcelo Rodrigues (Marcelinho):** Pelo que eu lembro, não tem nenhum bloqueio em pet.

**Renato Filippelli:** petitions na V1.

**Marcelo Rodrigues (Marcelinho):** Na lap não tem. Certeza, cara. Para mim era tudo aberto na lápis que eu

**Renato Filippelli:** AV1 não,

**Marcelo Rodrigues (Marcelinho):** lembrava.

**Renato Filippelli:** AV1 só o recurso

**Marcelo Rodrigues (Marcelinho):** Porque na pet raiz você consegue fazer algumas coisas, né? Ela é bloqueada mesmo. Certeza?

**Renato Filippelli:** tem que

**Marcelo Rodrigues (Marcelinho):** Eu acho que não, hein, cara.

**Vinicius Rodrigues:** Mas baseado nesses purgos de 5 meses, a gente fica sem saída, hein?

  
  

### **00:28:33**

  

**Vinicius Rodrigues:** A não ser eh armazenar em conditions,

**Gustavo Bertolino:** de forma aberta.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** É, então para que que serve exatamente isso? Daí eu não entendi se é para 5 meses

**Vinicius Rodrigues:** Essa acho que é só para precificação, né? Ele é um motor de precificação,

**Marcelo Rodrigues (Marcelinho):** só.

**Vinicius Rodrigues:** mas ele não é um motor de consulta futura.

**Marcelo Rodrigues (Marcelinho):** Então, mas para que que ele grava então?

**Gustavo Bertolino:** É porque dada o ciclo de vida das das propostas aqui e a possibilidade de fazer top em cima,

**Vinicius Rodrigues:** Pronto.

**Renato Filippelli:** Não,

**Vinicius Rodrigues:** É para quem gravar,

**Renato Filippelli:** porque ele grava. Mas pergunta de novo, Marcelinho.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** É, não. Qual que é a a qual que é o benefício de ter isso do lado deles?

**Renato Filippelli:** Desculpa.

**Gustavo Bertolino:** Mano,

**Marcelo Rodrigues (Marcelinho):** Então, se a persistência não é maior, eu acho que talvez você, sei lá, acho que eles colocaram com base meio genérica, falar, vamos deixar isso daqui nesse limite, qual coisa a gente aumenta, porque eu não vejo o ganho, né?

  
  

### **00:29:20**

  

**Marcelo Rodrigues (Marcelinho):** Então vamos tirar o pring ID. Qual que é o ganho que a gente tem do pring ID edit?

**Renato Filippelli:** Não faz isso

**Marcelo Rodrigues (Marcelinho):** A gente vai colocar na lá.

**Vinicius Rodrigues:** e

**Marcelo Rodrigues (Marcelinho):** Se a gente vai colocar na láp,

**Renato Filippelli:** não.

**Marcelo Rodrigues (Marcelinho):** qual que é o ganho do predi?

**Gustavo Bertolino:** É, eu acho que precisa de alguém de PR responder isso.

**Ronaldo Dias:** Ele ele ele

**Renato Filippelli:** São são dois critérios. Acho que para esteira ele tem que rodar o price ID,

**Ronaldo Dias:** simplifica.

**Renato Filippelli:** porque a gente não precisa eh nas demais aplicações a gente não passa o campo aberto, ele pega de uma fonte real. Isso durante o ciclo de vida da proposta.

**Marcelo Rodrigues (Marcelinho):** Certo?

**Renato Filippelli:** Agora o nosso

**Marcelo Rodrigues (Marcelinho):** Mas em home pode demorar bastante assim, por exemplo, para fechar a operação.

**Ronaldo Dias:** Calma,

**Marcelo Rodrigues (Marcelinho):** Fiquei enrolando, vou fechar

**Ronaldo Dias:** não é se esse prazo de 5 meses se perdurar aí nenhuma

**Renato Filippelli:** Tu

**Marcelo Rodrigues (Marcelinho):** operação.

**Ronaldo Dias:** proposta na Creditos dois tem validade de tanto tempo.

**Marcelo Rodrigues (Marcelinho):** É menos que esses 5 meses.

  
  

### **00:30:06**

  

**Ronaldo Dias:** É menos que 5 meses.

**Marcelo Rodrigues (Marcelinho):** Ah, então beleza.

**Ronaldo Dias:** Então deveria ser um problema.

**Marcelo Rodrigues (Marcelinho):** Eu acho que

**Ronaldo Dias:** Só ninguém pode diminuir isso,

**Marcelo Rodrigues (Marcelinho):** serve.

**Ronaldo Dias:** né? Que aí aí vira um problema.

**Marcelo Rodrigues (Marcelinho):** Entendi. É o ponto. Então, acho que é só paraa proposta. Acho que foi pensado só paraa proposta mesmo.

**Vinicius Rodrigues:** para não ficar trafegando dado de um lugar pro outro, né? Por exemplo,

**Ronaldo Dias:** Eh

**Vinicius Rodrigues:** na se não tivesse, se não armazenasse nada em pricing,

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** tudo que tá na tela de oferta, a gente ia ter que jogar para para pagar para LAP,

**Marcelo Rodrigues (Marcelinho):** não.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** E o problema é que você não tem garantia. Quem disse que aquele cara foi feito em pricing?

**Ronaldo Dias:** podia ter calculado aqui e salvado,

**Marcelo Rodrigues (Marcelinho):** Como é que é?

**Ronaldo Dias:** né?

**Vinicius Rodrigues:** Isso é verdade.

**Ronaldo Dias:** Eu não tenho um rastreio disso, né?

**Renato Filippelli:** A API hoje bloqueia.

**Marcelo Rodrigues (Marcelinho):** Exato.

  
  

### **00:30:40**

  

**Ronaldo Dias:** É.

**Renato Filippelli:** Eu tô confiante no que eu tô falando.

**Marcelo Rodrigues (Marcelinho):** Não, não. Então, mas para LAP,

**Vinicius Rodrigues:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** mas pensa que pricing é uma coisa genérica, né? Se a gente falar para BSP,

**Renato Filippelli:** Hum.

**Marcelo Rodrigues (Marcelinho):** por exemplo, olha, nem todo mundo quer mexer com LP aqui, vamos supor, mas lá na BSP você integra com Pricing ID, porque eles confiam no Price ID.

**Renato Filippelli:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** Não, deixa aqui. Eu vou verificar lá em pricing que a fonte da verdade se tá lá e não eu vou confiar na sua fonte aí que eu saí lá da onde

**Renato Filippelli:** Isso.

**Marcelo Rodrigues (Marcelinho):** veio.

**Renato Filippelli:** Exato.

**Marcelo Rodrigues (Marcelinho):** É meio

**Gustavo Bertolino:** Não,

**Renato Filippelli:** É, eles usam tudo ID, tudo pra frente usa

**Marcelo Rodrigues (Marcelinho):** isso.

**Gustavo Bertolino:** mas com esse prazo eles parecem ter entend terem eh

**Renato Filippelli:** ID.

**Gustavo Bertolino:** entendido a necessidade disso só para gerar a proposta, porque como que eles vão lidar com topup?

**Marcelo Rodrigues (Marcelinho):** Isso. É,

  
  

### **00:31:18**

  

**Gustavo Bertolino:** Não precisa resgat Não precisa resgatar a simulação que foi feita para para fazer um

**Marcelo Rodrigues (Marcelinho):** não acho que de fato a gente vai ter que duplicar.

**Gustavo Bertolino:** top.

**Marcelo Rodrigues (Marcelinho):** Então, mas é que aí é que é complicado que assim pra gente não interessa simulação a longo prazo. O que interessa é o que foi fechado. Uma coisa é simulação, outra coisa o que que eu fechei na operação, a escolha da simulação. Então, nessa nessa foto acho que faz sentido. Aí a gente abre na lap essa essa todos esses dados lá que não é simulação, é escolha.

**Vinicius Rodrigues:** Mas é bom, é bom aí escolha aí já não, já não é simulação, né? Fica, ficaria em low, então, como fonte para consultar essas informações de uma proposta

**Gustavo Bertolino:** Exato.

**Vinicius Rodrigues:** fechada.

**Gustavo Bertolino:** no contrato vai est persistindo os campos abertos lá e Topap se basearia nisso agora não mais no price por exemplo

**Marcelo Rodrigues (Marcelinho):** Sim, mas aí entra aquele ponto que a gente fala, né? Eh, assim, que acho que não tá muito bem resolvido ainda. Eh, quem que tem a fonte da verdade?

  
  

### **00:32:17**

  

**Marcelo Rodrigues (Marcelinho):** A gente vai tratar tudo na L application agora, mas e o resto da esteira que depois que eu fiz onboarding la não tem mais controle dali pra frente. A L application deveria ser volátil,

**Ronaldo Dias:** Loan não, mas deans paraa frente falando desse dado de proposta,

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** tá? Eles têm uma carga inicial de dados, mas eles espelham um dado dentro deles. Eles geram uma foto dado do lado

**Marcelo Rodrigues (Marcelinho):** Sim, mas eles evoluem.

**Ronaldo Dias:** deles.

**Marcelo Rodrigues (Marcelinho):** A gente não volta na L application, atualiza alguma condição que foi atualizada lá na frente.

**Renato Filippelli:** Não, porque a L ampliation é tipo a proposta,

**Ronaldo Dias:** É,

**Gustavo Bertolino:** É,

**Renato Filippelli:** a ideia ela ela morrer

**Ronaldo Dias:** o ciclo de vida dela é até esse mesmo.

**Gustavo Bertolino:** é uma aplicação,

**Marcelo Rodrigues (Marcelinho):** Isso a proposta.

**Gustavo Bertolino:** é uma requisição de proposta. Agora, quando a proposta foi criada,

**Renato Filippelli:** aí.

**Ronaldo Dias:** M.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** a sessão foi aberta, aí é uma outra entidade. Isso aqui não precisa mais ser

**Marcelo Rodrigues (Marcelinho):** Exato. Só que aí imagina que eu vou chegar e fazer um topup e se eu pegar os dados da L application,

  
  

### **00:32:57**

  

**Gustavo Bertolino:** atualizado

**Marcelo Rodrigues (Marcelinho):** vão tá desatualizados.

**Renato Filippelli:** Mas acho que é como o Ronaldo falou, o topup ideal seria pegar de low.

**Gustavo Bertolino:** de lança.

**Marcelo Rodrigues (Marcelinho):** Exatamente, Dilo.

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Exatamente. Esse é o

**Gustavo Bertolino:** ou peg pegar os dados de do contrato,

**Marcelo Rodrigues (Marcelinho):** ponto.

**Gustavo Bertolino:** as condições lá, o que tiver,

**Vinicius Rodrigues:** А

**Gustavo Bertolino:** pode até reaproveitar algum dado de low application, mas não do que foi, não do que foi acordado contratualmente ali, termos,

**Marcelo Rodrigues (Marcelinho):** Então,

**Gustavo Bertolino:** condições, taxas e tudo mais, porque aí dessa parte teria que pegar de longas. Ó, o contrato tá aqui, ó.

**Marcelo Rodrigues (Marcelinho):** isso, exatamente. Se eu quero pegar as fotos, as coisas que estão lá, seria depois.

**Renato Filippelli:** Tá, mas aí vamos num cenário que eu tô no backofice,

**Marcelo Rodrigues (Marcelinho):** Você

**Renato Filippelli:** eu quero ver uma proposta do Renato de um ano atrás. Preciso ver isso. Se eu preciso esses dados não vai ter mais em

**Marcelo Rodrigues (Marcelinho):** quer ver a foto exata?

  
  

### **00:33:45**

  

**Marcelo Rodrigues (Marcelinho):** É, isso é fato.

**Renato Filippelli:** pricing,

**Marcelo Rodrigues (Marcelinho):** Você vai querer ver a foto exata. Isso é um requerimento. Sim,

**Mateus Alcova:** É,

**Renato Filippelli:** então a gente precisa normalizar na L application.

**Marcelo Rodrigues (Marcelinho):** isso aí. Só o ponto que a gente tem que tomar cuidado é com essa questão da repescagem de não pegar daí,

**Mateus Alcova:** caraca.

**Gustavo Bertolino:** Valeu, Oi,

**Marcelo Rodrigues (Marcelinho):** tem que pegar de lance.

**Renato Filippelli:** Ah, isso é um bom

**Marcelo Rodrigues (Marcelinho):** A gente não tá resolvido ainda com isso.

**Renato Filippelli:** ponto.

**Marcelo Rodrigues (Marcelinho):** É outro. É que eu eu lembro disso daí porque eu tava conversando com lá com Felipe lá em NR que ele me perguntou umas

**Mateus Alcova:** Sì.

**Renato Filippelli:** Eu acho que eles pegam de ser assim, pegam da geralmente pós originação,

**Marcelo Rodrigues (Marcelinho):** coisas.

**Renato Filippelli:** Marcelinho, para pegar o status, o valor atual, eles batem nas diferencia de low application,

**Marcelo Rodrigues (Marcelinho):** Bate lá, né?

**Renato Filippelli:** bate nas nas coisas que acontece para lá.

  
  

### **00:34:20**

  

**Marcelo Rodrigues (Marcelinho):** Uhum. Ah,

**Gustavo Bertolino:** Ó,

**Marcelo Rodrigues (Marcelinho):** show.

**Gustavo Bertolino:** o backoffice ele pega de conditions mesmo. Tanto é que os outros campos que não tem lá estão vindo vazios aqui, ó.

**Marcelo Rodrigues (Marcelinho):** Ah, ó lá, ó. Boa. É isso mesmo. Então,

**Renato Filippelli:** Então,

**Marcelo Rodrigues (Marcelinho):** logo voltamos a estacairo.

**Gustavo Bertolino:** Então vai ter quear tudo que tem.

**Renato Filippelli:** volto cão arrependido.

**Gustavo Bertolino:** Caramba,

**Vinicius Rodrigues:** Então, seria adicionar os campos na na Lap mesmo,

**Gustavo Bertolino:** meu

**Mateus Alcova:** Caraca, que volta.

**Vinicius Rodrigues:** né?

**Renato Filippelli:** Tem que mapear dentro de conditions.

**Mateus Alcova:** Gente, sensacional. Valeu pelo papo. Vários

**Vinicius Rodrigues:** Eu já abri o PR,

**Renato Filippelli:** E o Mate não vai bater em pricing,

**Vinicius Rodrigues:** pô.

**Mateus Alcova:** aprendizadas.

**Gustavo Bertolino:** como que

**Vinicius Rodrigues:** Tem que fechar um PR,

**Renato Filippelli:** mas não

**Vinicius Rodrigues:** ó. ter que fechar meu PR expondo o o a busca pro

  
  

### **00:34:54**

  

**Gustavo Bertolino:** é?

**Vinicius Rodrigues:** prentão,

**Renato Filippelli:** a

**Vinicius Rodrigues:** mas beleza, faz sentido. Acho que a gente

**Gustavo Bertolino:** Não, mas como que a gente vai fazer aqui então?

**Vinicius Rodrigues:** encontrou

**Gustavo Bertolino:** lá em oferta vai gravar os dados que que estão faltando e a gente só pegaria da LAP aqui no momento de de revisão,

**Renato Filippelli:** for editar,

**Vinicius Rodrigues:** isso.

**Gustavo Bertolino:** certo?

**Renato Filippelli:** vai fazer tudo de novo.

**Marcelo Rodrigues (Marcelinho):** E eu entendo que esse negó,

**Renato Filippelli:** grava o par ID e normaliza os dados tudo de

**Vinicius Rodrigues:** Sim.

**Marcelo Rodrigues (Marcelinho):** esse é o ponto que eu ia perguntar.

**Renato Filippelli:** novo.

**Marcelo Rodrigues (Marcelinho):** A gente não vai ter algo centralizado que faça as duas coisas?

**Renato Filippelli:** Editar e visualizar.

**Vinicius Rodrigues:** Угуm.

**Renato Filippelli:** Não

**Marcelo Rodrigues (Marcelinho):** É que é na verdade que ele já já vai fazer as duas coisas,

**Renato Filippelli:** entendi.

**Marcelo Rodrigues (Marcelinho):** né? Ele vai ter que gravar o pricing ID e todos os

**Renato Filippelli:** É, aí de novo,

**Marcelo Rodrigues (Marcelinho):** detalhes.

**Renato Filippelli:** tem um recurso ali da Lap que ele ele monta o todas as conditions.

  
  

### **00:35:43**

  

**Renato Filippelli:** Hoje ele é um post, né? Que que ele pede de informação?

**Marcelo Rodrigues (Marcelinho):** Ah, verdade.

**Renato Filippelli:** O price é edit.

**Marcelo Rodrigues (Marcelinho):** Você põe o Price ID.

**Renato Filippelli:** Só isso aí com isso,

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Renato Filippelli:** com o retorno de pricing de pricing,

**Gustavo Bertolino:** Vamos lá.

**Renato Filippelli:** aí ele vomita todos os dados dentro de

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Vinicius Rodrigues:** Você

**Gustavo Bertolino:** E isso tá no tool kit,

**Renato Filippelli:** conditions.

**Mateus Alcova:** M.

**Gustavo Bertolino:** né? Essa essa lógica, certo?

**Renato Filippelli:** Não tá de fato na low

**Marcelo Rodrigues (Marcelinho):** Vai lá, P.

**Gustavo Bertolino:** Na lap.

**Renato Filippelli:** application.

**Marcelo Rodrigues (Marcelinho):** Ela busca.

**Vinicius Rodrigues:** só consegue alimentar o recurso de congitions através do prent, né? É, a segurança que a gente tem é essa,

**Renato Filippelli:** Isso.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Vinicius Rodrigues:** que você não vai botar qualquer groséria lá nas

**Gustavo Bertolino:** Entendi.

**Renato Filippelli:** Exato.

**Marcelo Rodrigues (Marcelinho):** Tá,

**Renato Filippelli:** Aí a dúvida do Marcelinho, dá para fazer um putting em conditions.

  
  

### **00:36:08**

  

**Vinicius Rodrigues:** condições.

**Marcelo Rodrigues (Marcelinho):** então.

**Renato Filippelli:** Hum. Não, eu vou colocar minha mão no fogo, mas idealmente teoria não, porque ele tá de fato só nesse recurso de price, sabe,

**Marcelo Rodrigues (Marcelinho):** Sim, sim. É, faz

**Renato Filippelli:** Marcelin?

**Mateus Alcova:** Ah, entendi. também,

**Marcelo Rodrigues (Marcelinho):** sentido.

**Mateus Alcova:** galera.

**Vinicius Rodrigues:** M.

**Gustavo Bertolino:** É, o request body aqui do conditions é só para incendi. Não entendi qual que é o a o ponto de furo aqui.

**Marcelo Rodrigues (Marcelinho):** Não é se tiver um pet, porque tem um pet da Lap.

**Renato Filippelli:** É um pet geral.

**Gustavo Bertolino:** Ah, de qualquer entendi.

**Mateus Alcova:** Isso.

**Gustavo Bertolino:** Dado que o patch é para qualquer campo,

**Mateus Alcova:** Consigo.

**Marcelo Rodrigues (Marcelinho):** Isso é,

**Gustavo Bertolino:** ele poderia fazer um patch para para condition.

**Marcelo Rodrigues (Marcelinho):** mas aí é só mais um detalhe ali que a gente tem que ver se realmente tá travando. Deveria tá,

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** mas é um bom ponto.

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** Já tem até esse recurso aí.

  
  

### **00:36:55**

  

**Marcelo Rodrigues (Marcelinho):** Eu não lembrava disso daí.

**Vinicius Rodrigues:** Boa. Mas fechou. Então vou só redirecionar e recalcular minhas rotas aqui e aí em vez do end

**Marcelo Rodrigues (Marcelinho):** Угу.

**Vinicius Rodrigues:** point e do in point vi parcendir a gente continua a lenda da lap, tá? Então vou incluir os campos lá e também já alterar lá no graphic que é tá mat,

**Gustavo Bertolino:** É aí,

**Vinicius Rodrigues:** eh porque já fica pronto para você

**Gustavo Bertolino:** Mat, mantenha o que você tá, é, mantenha o que o Mat tá fazendo,

**Mateus Alcova:** Tá

**Gustavo Bertolino:** né,

**Vinicius Rodrigues:** usar

**Mateus Alcova:** bom.

**Gustavo Bertolino:** da query trazer todos os dados de conditions na busca que ele tá fazendo para alimentar os campos ali de

**Mateus Alcova:** Fechou. Ficou claro agora o escopo aqui,

**Gustavo Bertolino:** review.

**Vinicius Rodrigues:** uma consulta.

**Mateus Alcova:** galera.

**Vinicius Rodrigues:** Não, mas eh eh a gente encontrou várias várias várias interpretações aí da onde a informação deveria estar, né?

**Mateus Alcova:** É muito doido, cara. Mas os acho que Marcelinho, Renato, vocês trouxeram você, é bem legal a visão pós, né? O Ronaldo também trouxe, né, top e outros tipos de home também vindo aí, né?

  
  

### **00:37:49**

  

**Mateus Alcova:** Então, acho que a parte do backoffice histórico ali matou, né? Muito top. Tem que tem que pensar a lei mesmo. Tem

**Vinicius Rodrigues:** Ó, mas aí vem uma provocação,

**Mateus Alcova:** como.

**Vinicius Rodrigues:** ó. Vamos supor que hoje não não tem não fosse ter a tela de revisão de proposta. Eh, hoje o que a gente tem lá armazenado em Conditions não carrega tudo que envolve uma escolha de

**Mateus Alcova:** É,

**Vinicius Rodrigues:** oferta. A gente acabou de encontrar um gap porque viu que tá tá faltando informação.

**Mateus Alcova:** né?

**Vinicius Rodrigues:** Então a gente tem tem que ficar atento a isso,

**Mateus Alcova:** Até no backof aí,

**Marcelo Rodrigues (Marcelinho):** É, toda vez que tinha

**Mateus Alcova:** ó.

**Renato Filippelli:** É,

**Gustavo Bertolino:** É

**Renato Filippelli:** mas acho que faltou uma piada mesmo,

**Marcelo Rodrigues (Marcelinho):** um não,

**Mateus Alcova:** Acho que até o

**Vinicius Rodrigues:** né?

**Renato Filippelli:** né?

**Gustavo Bertolino:** off.

**Vinicius Rodrigues:** É, sem ficar

**Renato Filippelli:** Porque no B não tá aparecendo.

**Mateus Alcova:** É.

**Marcelo Rodrigues (Marcelinho):** mas toda a informação nova que a gente tiver lá, a gente vai ter que atualizar aí na lap.

  
  

### **00:38:29**

  

**Marcelo Rodrigues (Marcelinho):** A gente tá duplicando, a gente tá fazendo um cash, uma foto

**Gustavo Bertolino:** É, ainda assim vale trazer esse tema para pro pessoal de pricing,

**Marcelo Rodrigues (Marcelinho):** mesmo.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** Mas o o

**Gustavo Bertolino:** Porque a gente vai ficar fazendo essa réplica para cada campo que eles adicionarem lá,

**Marcelo Rodrigues (Marcelinho):** que?

**Gustavo Bertolino:** a gente vai ter que replicar na lap.

**Marcelo Rodrigues (Marcelinho):** Então é aí que tá aquele negócio de deixar o dado aberto ou ter o ID, né?

**Renato Filippelli:** Mas esse campo que eles estão expondo hoje não é novo, né?

**Vinicius Rodrigues:** Qual o campo?

**Marcelo Rodrigues (Marcelinho):** Não,

**Renato Filippelli:** Já existe hoje em Price.

**Marcelo Rodrigues (Marcelinho):** ele criou um mais um, né, Vini?

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** Não criou lá total,

**Vinicius Rodrigues:** é,

**Marcelo Rodrigues (Marcelinho):** não sei o

**Vinicius Rodrigues:** não é nem que eles criaram um campo, né? Eles eh jogaram para dentro de premutação da informação,

**Marcelo Rodrigues (Marcelinho):** quê.

**Mateus Alcova:** Ol

**Vinicius Rodrigues:** que é basicamente o valor total que o cliente paga menos o valor que ele pediu.

**Gustavo Bertolino:** Ja.

**Vinicius Rodrigues:** Isso é, esse é o valor dos juros.

  
  

### **00:39:13**

  

**Vinicius Rodrigues:** É só isso que eles fizeram.

**Renato Filippelli:** É campo novo.

**Ronaldo Dias:** Ó,

**Vinicius Rodrigues:** Campo novo.

**Ronaldo Dias:** esse evento ele não é tão tão estável assim,

**Marcelo Rodrigues (Marcelinho):** Так.

**Ronaldo Dias:** porque ele já tá na versão 2.7, então ele muda, né? Teve mudança dois meses atrás. Eh, talvez o que dá para provocar pringa gente não ficar nessa dependência tão grande é se eles não vêm algum cenário em que eh a gente, sei lá, chutando coisas aqui. Reter por um longo período todas as simulações me parece loucura, mas talvez reter uma simulação em que eu evoluí por uma proposta poderia ser um caminho para poder reter um volume melhor de dados. Eu só não sei se eles querem ter essa identificação do que é só uma simulação avulsa do que foi uma proposta que foi escolhido ou avançou ou se isso realmente fica no controle aqui da da BU e da Lap,

**Gustavo Bertolino:** Да. Бе.

**Ronaldo Dias:** né?

**Vinicius Rodrigues:** ou propôs armazenar isso um dia,

**Ronaldo Dias:** Acho que essa talvezou.

**Vinicius Rodrigues:** né? O intuito não era esse também.

**Ronaldo Dias:** Talvez,

**Mateus Alcova:** Entendi.

**Ronaldo Dias:** talvez. Você,

**Renato Filippelli:** Não, sem banco,

**Marcelo Rodrigues (Marcelinho):** Mas é quem é que tá

  
  

### **00:40:12**

  

**Ronaldo Dias:** talvez esteja o papel de Acabou de matar o banco dele,

**Renato Filippelli:** sem banco de dados.

**Marcelo Rodrigues (Marcelinho):** proposel?

**Ronaldo Dias:** você tá querendo vontade de não virem.

**Renato Filippelli:** tirar 200 o salário do Vini.

**Ronaldo Dias:** Ia dar dinheiro, hein?

**Mateus Alcova:** Caraca,

**Ronaldo Dias:** Você é

**Mateus Alcova:** tá dó.

**Vinicius Rodrigues:** Vou ficar devendo então.

**Mateus Alcova:** Nossa.

**Ronaldo Dias:** louco.

**Gustavo Bertolino:** Mas alguma estrutura deveria armazenar toda a parte de conditions ali,

**Renato Filippelli:** Ка.

**Gustavo Bertolino:** eh, sem que isso precise ficar na Lap, né? lá pessoa precisaria precisaria conhecer um ID igual é feito com os outros recursos, né? Person

**Ronaldo Dias:** É só que aí nessa linha ou pricing guarda tudo. E aí, talvez a ideia que eu sugeri ali para ser um meio do

**Gustavo Bertolino:** não. Aí para esse armazenaria só o que foi de fato o que o que progrediu.

**Ronaldo Dias:** caminho

**Gustavo Bertolino:** ou se não propôs faria essa

**Ronaldo Dias:** ou proposals. É isso. É que hoje a gente não fala pr pra pringi.

**Gustavo Bertolino:** essação.

**Ronaldo Dias:** Ó, esse price aqui evoluiu, esse price evoluiu, a gente só pega e do mesmo jeito que a gente pegou um e seguiu, a gente pegou outros 20 que a gente largou, né?

  
  

### **00:41:11**

  

**Ronaldo Dias:** Eh, e pô, ele guardar os 20 para todos os clientes que circulam aqui é um volume absurdo de dados.

**Gustavo Bertolino:** É, e não e não faz sentido porque é um é uma calculadora,

**Ronaldo Dias:** É muito caro manter tudo isso.

**Gustavo Bertolino:** né, para se não ficar armazenando esse tipo de

**Ronaldo Dias:** É.

**Gustavo Bertolino:** coisa.

**Mateus Alcova:** Dito isso, pessoal,

**Gustavo Bertolino:** Eu entendo que na minha, pelo menos na minha visão, propôsos poderia armazenar

**Renato Filippelli:** É, acho que bom,

**Gustavo Bertolino:** isso.

**Renato Filippelli:** são dois temas. o de imediato a gente definiu que a gente vai ter que fazer e depois a gente avaliar com pricing se alguma forma

**Gustavo Bertolino:** Sim.

**Renato Filippelli:** de dados que a gente realmente oficializou, se vale a pena manter, se eles conseguem trazer, deixar isso numa estrutura consultável pra gente refaturar o nosso lado.

**Marcelo Rodrigues (Marcelinho):** Че?

**Renato Filippelli:** Так.

**Mateus Alcova:** É, acho que tem daí, Renato, tem uma terceira que a gente não pode esquecer. Acho que essa semana, final dessa semana, semana que vem aí E já é edição mesmo, né? Onde o usuário vai simular,

**Renato Filippelli:** Mas que não,

**Mateus Alcova:** né?

  
  

### **00:42:02**

  

**Renato Filippelli:** qual que é o ponto?

**Mateus Alcova:** Como que isso não não é?

**Renato Filippelli:** Não, isso já tá mapeado.

**Marcelo Rodrigues (Marcelinho):** É,

**Renato Filippelli:** É,

**Mateus Alcova:** Tá.

**Marcelo Rodrigues (Marcelinho):** é porque faz parte do proposal também.

**Renato Filippelli:** é como se fosse selecionar a proposta. Não é a

**Mateus Alcova:** Mas ó, o Vini lá em em low propôs o aplication,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Renato Filippelli:** mesma.

**Mateus Alcova:** não, low low application propôs. Meu Deus. Eh, ô Vini, você vai colocar, ele escolheu a oferta ali,

**Gustavo Bertolino:** propos

**Mateus Alcova:** você vai colocar um trigger para mapear lá em na lap, né? Em condition, certo? Assim que ele passar pela oferta. É isso.

**Renato Filippelli:** É, ô Mate, é a mesma coisa de selecionar a oferta.

**Mateus Alcova:** Os novos?

**Marcelo Rodrigues (Marcelinho):** Mesma tela.

**Renato Filippelli:** É a mesma,

**Marcelo Rodrigues (Marcelinho):** É mesma.

**Renato Filippelli:** o mesmo processo de selecionar oferta.

**Marcelo Rodrigues (Marcelinho):** É, não a tela não, né? Mesmo back end, né?

  
  

### **00:42:37**

  

**Mateus Alcova:** Entendi

**Gustavo Bertolino:** que quando ele salvar a proposta lá em oferta, ele vai salvar com campos a mais, entendeu? que é é só isso.

**Mateus Alcova:** isso.

**Gustavo Bertolino:** A única

**Renato Filippelli:** Não,

**Mateus Alcova:** Mas aí essa na

**Renato Filippelli:** mas não tem diferença porque já vai tá assim desde o começo,

**Gustavo Bertolino:** diferença

**Mateus Alcova:** edição.

**Renato Filippelli:** gente. A gente sempre vai salvar esses dados a mais a partir quando a gente implementar.

**Marcelo Rodrigues (Marcelinho):** Sì.

**Mateus Alcova:** Hum.

**Gustavo Bertolino:** isso.

**Renato Filippelli:** É a mesma rota de de de condição nova da proposta que a gente vai usar na

**Mateus Alcova:** Perfeito.

**Renato Filippelli:** na primeira seleção de proposta versus a que ele vai editar.

**Mateus Alcova:** Não, entendi.

**Renato Filippelli:** É mesmo caminho.

**Mateus Alcova:** Então, na revisão vai ser o mesmo capinho, então. Perfeito.

**Vinicius Rodrigues:** É, é um proposal,

**Mateus Alcova:** Legal

**Vinicius Rodrigues:** é um proposal choice,

**Mateus Alcova:** demais.

**Marcelo Rodrigues (Marcelinho):** Ele vai trocar o pring ID.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** O que vai funcionar na prática é que aquele conditions lá, ele vai ganhar um novo pricing ID e vai jogar tudo fora e na hora que você dá um post lá pring lá, ele vai trocar os dados, jogar tudo fora e pegar o

  
  

### **00:43:24**

  

**Mateus Alcova:** Então é aí que tá. Eh,

**Marcelo Rodrigues (Marcelinho):** novo.

**Mateus Alcova:** isso que eu queria enfatizar, tipo,

**Vinicius Rodrigues:** Isso.

**Mateus Alcova:** quem faz o papel do post, nesse caso, é a tela ao confirmar ali a proposta na tela. É que hoje tá,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** entendi. É que hoje o Widget ele Ah, entendi.

**Vinicius Rodrigues:** Bom, pera aí,

**Marcelo Rodrigues (Marcelinho):** Hoje é isso que ele faz,

**Vinicius Rodrigues:** Mat.

**Mateus Alcova:** Tá.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Você falou um ponto importante.

**Mateus Alcova:** É isso.

**Gustavo Bertolino:** É,

**Mateus Alcova:** Isso que tô quer isso.

**Gustavo Bertolino:** eu vou gerar,

**Marcelo Rodrigues (Marcelinho):** Price

**Mateus Alcova:** Ponto que eu tô querendo dizer.

**Vinicius Rodrigues:** É.

**Gustavo Bertolino:** eu vou gerar uma nova proposta porque aí eu vou est mudando, tipo,

**Marcelo Rodrigues (Marcelinho):** não vai sobresc.

**Gustavo Bertolino:** o pring por que que eu preciso mudar o pring

**Vinicius Rodrigues:** p\*\*\*,

**Marcelo Rodrigues (Marcelinho):** Você vai ter que trocar o prinho aqui.

**Vinicius Rodrigues:** não, mas é, mas é porque tem são duas telas ali, não? Eh, você consegue abrir aí o o Figma ou Ô, o É porque tem tem a tela inicial.

  
  

### **00:44:00**

  

**Gustavo Bertolino:** É, eu acho que deveria

**Vinicius Rodrigues:** Isso, tem essa tela inicial que é quando ele chega,

**Mateus Alcova:** Isso.

**Vinicius Rodrigues:** ele pede para editar. Vamos supor que ele edita, ele vai para esse draw aí da direita.

**Renato Filippelli:** Esse drau nada mais é que a tela hoje que existe lá no começo, gente. Não deveria ser muito

**Vinicius Rodrigues:** Perfeito. Aí a pergunta é, ele vai ele vai confirmar que a as a nova proposta nessa telinha,

**Renato Filippelli:** diferente.

**Vinicius Rodrigues:** nesse modal nesse nesse modalzinho ou na ou na outra tela ali, na tela inicial?

**Marcelo Rodrigues (Marcelinho):** É nesse modalzinho

**Vinicius Rodrigues:** Porque é e sabe por

**Mateus Alcova:** É, eu acho que era no modal também, cara,

**Renato Filippelli:** É,

**Mateus Alcova:** sinceramente.

**Marcelo Rodrigues (Marcelinho):** simplificadinho.

**Renato Filippelli:** não, mas é é tipo as informações,

**Vinicius Rodrigues:** quê?

**Renato Filippelli:** o processo são os mesmos as APIs. A gente tem que bater em pricing para pegar os valores e a gente tem que chamar LAP para persistir o pricing que a gente

**Vinicius Rodrigues:** Não, perfeito. É porque se ele é porque eh se ele se se a gente se se a confirmação acontecer acontecer na tela

**Marcelo Rodrigues (Marcelinho):** Ка.

  
  

### **00:44:41**

  

**Renato Filippelli:** escolheu.

**Vinicius Rodrigues:** inicial, eh a mudança que ele faz na proposta aqui nessa segunda tela deve refletir quando ele voltar paraa primeira tela. Só que a primeira tela a gente tá lendo de conditions e conditions ainda não armazenou essa informação para depois ele confirmar. Então,

**Renato Filippelli:** Ja.

**Vinicius Rodrigues:** então por isso que a confirmação tem que ser no modalzinho da direita,

**Mateus Alcova:** Isso.

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** porque quando ele voltar pra primeira tela,

**Marcelo Rodrigues (Marcelinho):** mas

**Vinicius Rodrigues:** os dados já vão estar carregados com a nova proposta que ele escolheu,

**Marcelo Rodrigues (Marcelinho):** aí

**Vinicius Rodrigues:** entendeu? Tem uma nuance aqui.

**Renato Filippelli:** Não, não

**Marcelo Rodrigues (Marcelinho):** Ah, mas

**Vinicius Rodrigues:** Tela da tela da direita é simulação em pricing,

**Renato Filippelli:** entendi.

**Marcelo Rodrigues (Marcelinho):** é

**Vinicius Rodrigues:** simulação ao vivo.

**Mateus Alcova:** Isso.

**Vinicius Rodrigues:** Tela da esquerda são os dados de

**Mateus Alcova:** Simulação.

**Renato Filippelli:** Tá,

**Vinicius Rodrigues:** conditions.

**Marcelo Rodrigues (Marcelinho):** os dados persistidos.

**Renato Filippelli:** eu cliquei em salvar, eu cliquei em salvar alteração. O que que acontece?

**Marcelo Rodrigues (Marcelinho):** Uhum.

  
  

### **00:45:27**

  

**Vinicius Rodrigues:** Boa.

**Mateus Alcova:** Eu vi um post pra simulação gravando ela em

**Vinicius Rodrigues:** A isso.

**Renato Filippelli:** Aí quando volta vai ter os dados que não foi

**Vinicius Rodrigues:** Perfeito. É uma confirmação que a a isso.

**Mateus Alcova:** conditions da lap. Isso foi mal

**Vinicius Rodrigues:** A salvar a proposta vai ser no modal.

**Renato Filippelli:** selecionado.

**Vinicius Rodrigues:** Não não tem como ser na primeira tela,

**Mateus Alcova:** ouvido.

**Vinicius Rodrigues:** entendeu? Esse essa é a é só uma a gente só tá eh eh confirmando informação, entendeu? De que a confirmação da proposta vai acontecer na modal e não na tela

**Renato Filippelli:** O que eu quero dizer,

**Marcelo Rodrigues (Marcelinho):** Não,

**Renato Filippelli:** esse botão é,

**Marcelo Rodrigues (Marcelinho):** mas lá também é é porque assim,

**Gustavo Bertolino:** Não,

**Vinicius Rodrigues:** inicial.

**Renato Filippelli:** esse botão é o mesmo de lá,

**Gustavo Bertolino:** pera aí, pera aí.

**Renato Filippelli:** gente. É um, é o mesmo chamada.

**Marcelo Rodrigues (Marcelinho):** você vai ter basicamente um if. Eu acho que as telas têm que funcionar de forma indepotente. Você tem um if para você ficar na tela de simulação, ó, ele já selecionou alguma coisa?

  
  

### **00:46:01**

  

**Marcelo Rodrigues (Marcelinho):** Não, então não aparece nada. A gente tipo, não tem nada. Vamos supor que a gente fosse reaproveitar a mesma tela, certo? Eu tenho pring ID lá em conditions,

**Vinicius Rodrigues:** Hum.

**Marcelo Rodrigues (Marcelinho):** não tenho. Então me seleciona aí na tela. Ah, tenho pring ID, então ele já apareceria com radio já checado naquela

**Vinicius Rodrigues:** Não, mas é que aqui sempre vai ter sempre vai ter um procendi,

**Marcelo Rodrigues (Marcelinho):** condição. Isso nessa segunda etapa.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Sim, é que só não é a mesma tela porque ela é mais simples, ela tem menos coisinha,

**Vinicius Rodrigues:** He.

**Marcelo Rodrigues (Marcelinho):** né? A outra é mais explicativa, mais detalhada, mas o funcionamento é igualzinho.

**Renato Filippelli:** É a mesma

**Marcelo Rodrigues (Marcelinho):** A única diferença é que ela vai dar um get antes, realmente para mostrar isso aí.

**Renato Filippelli:** rota.

**Marcelo Rodrigues (Marcelinho):** Vai dar um get no conditions e tá lá. Só que aí o que que acontecer? Quando você abrir a calculadora, você vai ter outro ID, você só vai ter que saber lidar com essa parada aí, porque quando você consulta lá pringo, vai ter outros IDs com a mesma condição, né?

  
  

### **00:46:49**

  

**Marcelo Rodrigues (Marcelinho):** Eu tô com a condição exatamente igual,

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** eu vou ter outro ID.

**Vinicius Rodrigues:** sim. Mas é que é,

**Gustavo Bertolino:** Então aí aí que aí que volta o ponto,

**Renato Filippelli:** Não,

**Vinicius Rodrigues:** deixa

**Renato Filippelli:** mas pera aí, gente. Pera aí, pera aí, pera aí, gente. Vamos lá. Eh, nesse processo do cliente,

**Vinicius Rodrigues:** falar

**Gustavo Bertolino:** então

**Renato Filippelli:** ele tá selecionando a proposta hoje na tela inicial lá. Que que ele faz hoje? Ele chama um recurso que passa o pr e a lápis se vira para atualizar os dados,

**Marcelo Rodrigues (Marcelinho):** É aquele post de prided, não é? Como como que ele seleciona hoje?

**Renato Filippelli:** certo?

**Marcelo Rodrigues (Marcelinho):** Aquele post, né, na lap.

**Vinicius Rodrigues:** isso.

**Gustavo Bertolino:** é aquele post simulation que bate lá em pron.

**Vinicius Rodrigues:** Так.

**Gustavo Bertolino:** lá em pricing para pegar todo o toda a simulação feita. Quando ele confirma, ele grava o pricing ed e depois tem uma replicação que o Renato falou aí de dados lá em conditions.

**Renato Filippelli:** Não, não é depois.

  
  

### **00:47:34**

  

**Gustavo Bertolino:** Quando ele confirma lá,

**Renato Filippelli:** É no é no mesmo momento isso aí.

**Gustavo Bertolino:** não, ele simula primeiro, depois ele confirma, certo?

**Renato Filippelli:** Você passa o pared aí com pared ele faz o save na lap e

**Gustavo Bertolino:** Pronto.

**Vinicius Rodrigues:** Perfeito.

**Mateus Alcova:** M.

**Gustavo Bertolino:** Isso.

**Renato Filippelli:** conditions.

**Marcelo Rodrigues (Marcelinho):** isto.

**Gustavo Bertolino:** Isso.

**Renato Filippelli:** Aqui vai acontecer a mesma coisa nesse botão da widget. Eu tô brincando ali nos valores para pra frente para pôs ID é aquele ali do valor 1000.

**Mateus Alcova:** F.

**Gustavo Bertolino:** Beleza.

**Vinicius Rodrigues:** Perfeito.

**Renato Filippelli:** Eu vou mandar para essa rota e ele vai fazer toda a persistência de

**Gustavo Bertolino:** Então os dados que são apresentados aqui tem que se basear em simulations lá do que vem em pricing,

**Renato Filippelli:** dados.

**Gustavo Bertolino:** não do que vem em conditions.

**Marcelo Rodrigues (Marcelinho):** Tanto faz. É igual.

**Vinicius Rodrigues:** Não é,

**Gustavo Bertolino:** Porque porque aí aí entra no ponto do V.

**Marcelo Rodrigues (Marcelinho):** São iguais.

**Vinicius Rodrigues:** vai dar, vai dar na mesa, né?

**Gustavo Bertolino:** Quando eu entrar aqui, beleza? A primeira foto que eu tiver aqui, eu tenho que me basear no que foi buscado em pric da simulação.

  
  

### **00:48:23**

  

**Renato Filippelli:** Não, mas gente, ele salvou a alteração, gente.

**Vinicius Rodrigues:** Não é como não é não é porque meu question não vamos lá o

**Renato Filippelli:** Não, não tô

**Marcelo Rodrigues (Marcelinho):** Ele salvou tanto mais.

**Renato Filippelli:** entendendo.

**Gustavo Bertolino:** Não.

**Vinicius Rodrigues:** o questionamento que eu trouxe é o seguinte você é usuário, aí você entrou na tela de revisão de propósito, beleza? Aí te dá a opção ali,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** ó, de editar a sua proposta. Aí você vai pra telinha da direita. Na telinha da direita você vai poder fazer simulações.

**Renato Filippelli:** Uhum.

**Mateus Alcova:** Yes.

**Vinicius Rodrigues:** Então são simulações ali que você faz igual na tela de oferta.

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Renato Filippelli:** Vou sim.

**Vinicius Rodrigues:** O ponto é onde o usuário vai confirmar que ele vai alterar a sua proposta.

**Renato Filippelli:** Salvar alterações.

**Vinicius Rodrigues:** Seria nessa nessa telinha da direita, né?

**Renato Filippelli:** Botão salvar

**Vinicius Rodrigues:** Por quê?

**Marcelo Rodrigues (Marcelinho):** Ah, sim, sim.

**Vinicius Rodrigues:** É porque então é esse era o questionamento,

**Renato Filippelli:** alterações.

**Vinicius Rodrigues:** porque isso pro cliente talvez não fique tão claro, porque uma vez que ele clicar ali, ele alterou a proposta, clicou, ele perdeu aquela proposta inicial dele.

  
  

### **00:49:08**

  

**Renato Filippelli:** É, eu salvei as

**Marcelo Rodrigues (Marcelinho):** Não,

**Vinicius Rodrigues:** Porque quando a gente não não clicar em salvar é porque tem que

**Marcelo Rodrigues (Marcelinho):** mas só se ele clicam em salvar alterações. Se ele clicar em cancelar,

**Renato Filippelli:** alterações.

**Vinicius Rodrigues:** aqui tem dois botões de de continuar,

**Marcelo Rodrigues (Marcelinho):** não

**Vinicius Rodrigues:** né? Tem um salvar alterações, que é esse esse da linha da direita e lá na frente tem um continuar. Pô, ele ele pode levar ao usuá,

**Marcelo Rodrigues (Marcelinho):** confirmar,

**Vinicius Rodrigues:** induzir ao usuário de que de que a confirmação só acontece na primeira tela.

**Marcelo Rodrigues (Marcelinho):** né? que você fala

**Vinicius Rodrigues:** Aquilo que ele selecionou ali na segunda tela não era para efetivar

**Renato Filippelli:** Mas na segunda, nessa, quando continuar já vai ter os novos dados

**Vinicius Rodrigues:** nada,

**Marcelo Rodrigues (Marcelinho):** continua é para gerar o contrato.

**Vinicius Rodrigues:** não. Então é, não é só um questionamento mesmo,

**Renato Filippelli:** dele.

**Vinicius Rodrigues:** entendeu? Eh, eh, tá tudo certo. Quando ele clicar ali em salvar a proposta, quando ele voltar para, paraa tela, para, para tela, paraa primeira tela, vai carregar os dados que tá na lap.

  
  

### **00:49:49**

  

**Vinicius Rodrigues:** Só a diferença é que serão dados recém imputados, né? Serão dados

**Renato Filippelli:** É, vamos usar os valores ali só pra gente eh seguir um diagrama.

**Vinicius Rodrigues:** atualizados.

**Renato Filippelli:** 27.154. Eu cliquei em editar, eu selecionei 50.000, certo?

**Vinicius Rodrigues:** Uhum.

**Renato Filippelli:** Cliquei em salvar na tela da direita ali que é o o resumão de novo, é 50.000 que vai aparecer porque é a nova proposta que que eu selecionei.

**Vinicius Rodrigues:** Não,

**Renato Filippelli:** Ah, não quero. Cliquei em editar de novo, posso brincar. Cliquei em salvar, vou para pro resumão de novo. Ah, é essa que eu quero

**Mateus Alcova:** Isso mesmo.

**Renato Filippelli:** continuar.

**Mateus Alcova:** Até o status da lápe vai mudar.

**Vinicius Rodrigues:** boa.

**Mateus Alcova:** O Raul deixou bem explícito ali em cima, né? Eh, proposta não não aprovada.

**Vinicius Rodrigues:** Ah, olha só.

**Mateus Alcova:** Isso depend eh o um é proposta aprovada e o outro não.

**Vinicius Rodrigues:** Legal.

**Mateus Alcova:** E aí que fica a dúvida também, mas isso é papo para quando a gente estressar esse ponto.

  
  

### **00:50:34**

  

**Marcelo Rodrigues (Marcelinho):** Não aprovado.

**Mateus Alcova:** Galera,

**Renato Filippelli:** Mas qual dúvida, gente? Eu não, não tô

**Mateus Alcova:** a é que eu tô falando,

**Marcelo Rodrigues (Marcelinho):** Eu

**Mateus Alcova:** as coisas que eu tô falando aqui agora é paraa edição de proposta mesmo,

**Renato Filippelli:** entendendo.

**Mateus Alcova:** eh, na simulação ali. Então acho que cabe num num refim futuro aí, mas é mais tipo salvei ali a LAP ela vai sair de proposta aprovada para pendente, mas esse ponto mesmo

**Marcelo Rodrigues (Marcelinho):** não entendi por que a proposta No.

**Gustavo Bertolino:** Não, não, pera aí. Pera aí, a gente tá no proposal review, ele tá pendente aqui. Quando eu apertar esse confirmar aqui,

**Mateus Alcova:** Так.

**Gustavo Bertolino:** eu vou fazer o desse step de customer. Agora, a, tipo, quando você salvou a proposta, você tá salvando aqui, ó, salvar alterações. Quando você tá simulando, você tá só imputando dados aqui. Aí altera os dados aqui,

**Mateus Alcova:** Isso.

**Gustavo Bertolino:** você tá chamando aquela tela de simulação lá, aquele, quer ver, ó.

**Mateus Alcova:** Ah, não é isso ficou claro.

  
  

### **00:51:28**

  

**Gustavo Bertolino:** tá simplesmente alterando, alterando a simulação.

**Mateus Alcova:** Isso.

**Gustavo Bertolino:** Você não tá persistindo ainda essa simulação que você fez,

**Mateus Alcova:** Uhum. É nada.

**Gustavo Bertolino:** tá?

**Mateus Alcova:** Isso

**Gustavo Bertolino:** Aí quando você apertar salvar alterações,

**Mateus Alcova:** é

**Vinicius Rodrigues:** Угуm.

**Gustavo Bertolino:** aí você tá fazendo aquele aquele aquele save que é feito na oferta atualmente. Beleza?

**Mateus Alcova:** isso mesmo.

**Gustavo Bertolino:** Quando você, quando o usuário for aqui ou aqui e confirmar,

**Mateus Alcova:** Aham.

**Gustavo Bertolino:** aí é um outro é um outro é um outro fluxo que é disparado. Aqui vai ser o complicit do step de custom, né? Então é bom ter essa diferenciação,

**Mateus Alcova:** Isso. Uhum. Não, ficou ficou bem claro. Eu quer dizer mais os labels ali em cima de proposta aprovada e

**Gustavo Bertolino:** tá?

**Vinicius Rodrigues:** Uma

**Marcelo Rodrigues (Marcelinho):** Isso é lembro que eu não entendi,

**Mateus Alcova:** e é tipo o que que define proposta aprovada,

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** sabe, eh,

**Vinicius Rodrigues:** proposta aprovada é uma proposta que já foi validada pela política de

  
  

### **00:52:12**

  

**Mateus Alcova:** fica difícil,

**Gustavo Bertolino:** Ah, tá.

**Vinicius Rodrigues:** contrato.

**Gustavo Bertolino:** É, aqui é a proposta que já tava previamente aprovada para ele,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Mateus Alcova:** entendeu?

**Gustavo Bertolino:** né? Se ele alterar, ele vai entrar nessa tela aqui no modal e aí ele alterou,

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** ele vai vir para ele vai vir pra tela de review de novo.

**Mateus Alcova:** É.

**Gustavo Bertolino:** Só que aí a proposta já vai tá já vai ter sido eh alterada, né?

**Mateus Alcova:** Sim,

**Gustavo Bertolino:** Ou seja,

**Mateus Alcova:** mas é um bom

**Gustavo Bertolino:** ela tá ela tá sujeita a uma a uma reanálise de fato,

**Mateus Alcova:** ponto.

**Gustavo Bertolino:** porque depois ele vai confirmar e vai reexecutar a política de contrato, que aí é a fase dois, que é na edição, não é na

**Mateus Alcova:** É exato.

**Marcelo Rodrigues (Marcelinho):** Pode ficar em

**Gustavo Bertolino:** revisão.

**Mateus Alcova:** Por isso que eu tô adiantando aqui algum papo que não precisaria,

**Vinicius Rodrigues:** Não,

**Mateus Alcova:** sabe?

**Vinicius Rodrigues:** mas Ah,

**Marcelo Rodrigues (Marcelinho):** greyzone.

**Mateus Alcova:** Foi mal, galera. Eh, mas esse ponto,

  
  

### **00:52:52**

  

**Vinicius Rodrigues:** mas é

**Gustavo Bertolino:** Não,

**Mateus Alcova:** se o que a gente tá fazendo agora,

**Gustavo Bertolino:** mas um bom ponto.

**Vinicius Rodrigues:** é

**Mateus Alcova:** se realmente já tem impacto. Hoje tem um campo status, né, da Lap. Talvez é ele

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** não, mas eh eh eh não tem eh esse é o ponto.

**Marcelo Rodrigues (Marcelinho):** mas não tem a ver com lápis.

**Vinicius Rodrigues:** Inclusive questionar isso, né? Porque se não fosse o status a gente ia usar a mesma tela, porque a tela a que mudou que a gente vai dar um refresh ali porque atualizou os dados, né? Mas agora tem esse status.

**Mateus Alcova:** Ага.

**Vinicius Rodrigues:** Como que a gente vai saber eh que se trata de uma proposta válida, de uma não válida, se a gente não tem em nenhum lugar que traz essa

**Marcelo Rodrigues (Marcelinho):** É

**Gustavo Bertolino:** Não, aqui é Só para dizer que ele alterou,

**Vinicius Rodrigues:** informação?

**Marcelo Rodrigues (Marcelinho):** verdade.

**Gustavo Bertolino:** é, é mais sentido. Ele alterou, uma vez que ele alterou, ele tá sujeito à reanálise. Então,

**Marcelo Rodrigues (Marcelinho):** Onde que a gente vê que ele alterou?

  
  

### **00:53:30**

  

**Vinicius Rodrigues:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** Esse é o

**Vinicius Rodrigues:** Na hora de montar, na hora de montar a tela, como é que você define o status?

**Marcelo Rodrigues (Marcelinho):** ponto.

**Vinicius Rodrigues:** Você não tem da onde tirar se é uma proposta validada ou não.

**Gustavo Bertolino:** é

**Vinicius Rodrigues:** Essa é a questão aí.

**Marcelo Rodrigues (Marcelinho):** Você não tem o ID da último, do último aprovado.

**Vinicius Rodrigues:** que que eh eh

**Marcelo Rodrigues (Marcelinho):** Você não tem o pring para comparar,

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** é diferente e mostrar a

**Mateus Alcova:** é isso que eu queria já trazer de imediato.

**Marcelo Rodrigues (Marcelinho):** tela.

**Vinicius Rodrigues:** e coisa e eh mas é mas é um bom ponto,

**Mateus Alcova:** Foi mal, galera. Isso aí é pro futuro aí,

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** Boa volta,

**Vinicius Rodrigues:** Porque a única,

**Mateus Alcova:** Mas

**Vinicius Rodrigues:** como não tem a fonte,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** você teria que ter uma segunda tela, que é exatamente igual a primeira. Só que você sabe que essa tela só é chamada depois que ele faz uma alteração, né?

**Mateus Alcova:** é ou um wif mesmo.

**Vinicius Rodrigues:** E aí você próprio ali,

**Mateus Alcova:** É,

  
  

### **00:54:05**

  

**Marcelo Rodrigues (Marcelinho):** É, ou passar,

**Mateus Alcova:** foi malv uma condição mesmo.

**Marcelo Rodrigues (Marcelinho):** é isso. Na segunda, ele enfiar algum input lá falando,

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** ó, foi alterado,

**Mateus Alcova:** Exato. Algum histórico no frontend mesmo ali de estado,

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** alguma coisa ali no storage,

**Gustavo Bertolino:** é,

**Mateus Alcova:** sei lá, ir para storage,

**Gustavo Bertolino:** ele pode pegar o pode pegar o primeiro send que chegou para ele nessa tela e ter isso

**Mateus Alcova:** sabe?

**Gustavo Bertolino:** como base, né? Então, se ele foi para uma tela seguinte e fez a simulação,

**Mateus Alcova:** Pô, diferente, né?

**Gustavo Bertolino:** aí ele alterou paraend,

**Mateus Alcova:** Foi diferente.

**Gustavo Bertolino:** ele já tem uma alteração de

**Mateus Alcova:** Muito bom.

**Gustavo Bertolino:** proposta.

**Mateus Alcova:** Go. Pode ser algo só visual no front end, né? A gente pode

**Marcelo Rodrigues (Marcelinho):** É, até porque se ele falar,

**Gustavo Bertolino:** Isso.

**Marcelo Rodrigues (Marcelinho):** não, quero voltar para trás,

**Gustavo Bertolino:** Is como que

  
  

### **00:54:37**

  

**Marcelo Rodrigues (Marcelinho):** ele fica válido de

**Mateus Alcova:** depois

**Vinicius Rodrigues:** Hum.

**Marcelo Rodrigues (Marcelinho):** novo.

**Vinicius Rodrigues:** Funciona. Isso funciona muito bem enquanto o cliente tá na mesma sessão ali,

**Gustavo Bertolino:** é?

**Vinicius Rodrigues:** né? Porque a gente tá usando um storage, mas sei lá,

**Marcelo Rodrigues (Marcelinho):** Eh,

**Vinicius Rodrigues:** aí só estressando, tá? Ah, entrei por outra, entrei por outro, outro outra outro outro aparelho.

**Marcelo Rodrigues (Marcelinho):** eh.

**Vinicius Rodrigues:** Aí você pede a referência.

**Mateus Alcova:** já era também. É,

**Vinicius Rodrigues:** Aí já era. Mas aí é um cornicase muito

**Mateus Alcova:** perdeu a referência.

**Gustavo Bertolino:** É que para mim eu tinha pensado no price como a fonte da a fonte da verdade para isso, né? Mas agora como essa vai ter essa questão de de gerar uma simul tem que pensar nisso, pessoal, não tô confuso porque para mim é tipo,

**Mateus Alcova:** É, não vou deixar depois. Isso aí acho que vai trazer

**Marcelo Rodrigues (Marcelinho):** É, depois te

**Gustavo Bertolino:** eu teria foto nessa tela e eu só eu conseguiria ter esse controle pelo price, então se ele gerasse uma simulação que eh que que

  
  

### **00:55:16**

  

**Mateus Alcova:** complexidade.

**Vinicius Rodrigues:** um

**Gustavo Bertolino:** ocasionasse uma mudança de pr, eu teria de de bate pronto aqui um uma um identificador, algo que me garantisse que a o cliente alterou a proposta em tela, sabe?

**Vinicius Rodrigues:** umf,

**Mateus Alcova:** M.

**Vinicius Rodrigues:** né?

**Marcelo Rodrigues (Marcelinho):** É, mas assim,

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** É.

**Marcelo Rodrigues (Marcelinho):** não precisa ter uma assertividade nossa, tal, cara. Put, paciência. É só para mostrar o lembro na tela, entendeu?

**Vinicius Rodrigues:** Eh,

**Marcelo Rodrigues (Marcelinho):** Bota alguma coisa aí local, ah, tá, tá diferente, tá? Ele vai, a única coisa que ele vai falar, a proposta não tá aprovada e ele vai aprovar, entendeu? Então, faz, não tem prejuízo nenhum, vai rodar política do mesmo jeito para ele sempre,

**Vinicius Rodrigues:** sim.

**Marcelo Rodrigues (Marcelinho):** até com a proposta já aprovada, entendeu?

**Vinicius Rodrigues:** Ah, é verdade, né?

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** Tem eh,

**Marcelo Rodrigues (Marcelinho):** é só um lebo na tela só.

**Vinicius Rodrigues:** a gente não vai não, pera aí.

  
  

### **00:56:17**

  

**Vinicius Rodrigues:** A gente vai eh rodar a a política mesmo para quem não alterou a

**Marcelo Rodrigues (Marcelinho):** Sim,

**Vinicius Rodrigues:** proposta?

**Marcelo Rodrigues (Marcelinho):** porque como é que o orquestrador vai saber que não alterou? Ele vai rodar política de novo, ele vai soltar lá,

**Vinicius Rodrigues:** A gente a gente teve uma conversa sobre isso e a gente entendeu que era para usar o

**Gustavo Bertolino:** Não, pera aí.

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** A gente falou de de olhar de olhar a versão da Lap,

**Vinicius Rodrigues:** version.

**Gustavo Bertolino:** né, para ver se ia rodar ou não.

**Marcelo Rodrigues (Marcelinho):** Ah, sim, verdade. Versão da LAP. É isso, mas vai ser via back end,

**Vinicius Rodrigues:** É isso.

**Marcelo Rodrigues (Marcelinho):** não vai ser o front que vai falar isso.

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** Não.

**Marcelo Rodrigues (Marcelinho):** É realmente, ele não precisa rodar toda vez,

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** Boa,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** galera. Mas fechou agora.

**Vinicius Rodrigues:** Beleza.

**Mateus Alcova:** Beleza, ficou claro? Bora que bora.

  
  

### **00:56:54**

  

**Vinicius Rodrigues:** Daí, daí, Mat. Eh, eu vou logo já vou tentar adiantar aqui o nome dos campos que eu vou dar ali ali para pros que vão ser adicionados dentro de conditions,

**Mateus Alcova:** Tá,

**Vinicius Rodrigues:** porque aí também enquanto eu faço você já consegue assumir que eles existem e já dar continuidade aí,

**Mateus Alcova:** beleza. Eu vou lá no Critas Lab também abrir os o a PR lá também com esses campos já

**Vinicius Rodrigues:** tá?

**Mateus Alcova:** daí que você for fazer. Beleza?

**Vinicius Rodrigues:** Tá perfeito.

**Mateus Alcova:** Lá no plataforma grafical na Carryan.

**Vinicius Rodrigues:** Mas eu eu posso fazer isso também, tá?

**Mateus Alcova:** Ah, é? Beleza, você que sabe.

**Vinicius Rodrigues:** contemplar é para quem contempla a parte do da edição e a parte do graf e só foca

**Mateus Alcova:** Vai até fechou mostrar os dados.

**Vinicius Rodrigues:** no nas celas

**Mateus Alcova:** Beleza.

**Gustavo Bertolino:** Ô, Mat,

**Vinicius Rodrigues:** О.

**Gustavo Bertolino:** aí eu vou eh focar naquela tarefa do,

**Mateus Alcova:** Beleza.

**Gustavo Bertolino:** eu acho que vai ser, vai ter que ser no, no CJ Web, no CJ web. Eu tinha, eh, mapeado de fazer dentro da tarefa que vai pegar o o step de proposal review para

  
  

### **00:57:42**

  

**Mateus Alcova:** Isso

**Gustavo Bertolino:** completed e já ver como que o o CJ Web faz a lógica para ir pro inv contrato,

**Mateus Alcova:** pro próximo. Aham.

**Gustavo Bertolino:** entendeu?

**Mateus Alcova:** Beleza. Eh, fechou.

**Gustavo Bertolino:** Aí tem aquela questão lá que você falou da rota,

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** né?

**Mateus Alcova:** sim. Eu acho que eh, deixa eu pensar aqui

**Gustavo Bertolino:** Porque na na minha cabeça, tipo,

**Mateus Alcova:** no

**Gustavo Bertolino:** uma vez que ele for pro do proposal review pro pro step de contrato, é fazer com que o CJ web determine, ó, dado esse step aqui de contrato, contrato assinado,

**Mateus Alcova:** Mhm.

**Gustavo Bertolino:** por exemplo, jogue para essa tela aqui de de assinatura de contrato.

**Mateus Alcova:** Entendi. É, o problema é que eu no no no controle de fluxo lá, eu tenho um journey, um arquivo chamado Journey Config, né, no lado do frontend, que ele configura o PEF inicial e aí quando o Widgit que monta, ele que controla a rota dele interna, como se fosse assim. Então, para dar met para renderizar o de contrato, eu falo só barra contrato. Eh, tudo que for barra contrato, carrega o widget de contrato.

  
  

### **00:58:58**

  

**Mateus Alcova:** Aí que entra a questão, ele não eh o widgat hoje de contrato não vai saber renderizar essa tela final de imediato. É, o desafio vai ser eh ou a gente fala para ou faz um inner sece lá de criar uma custom prop e fazer o roteamento interno doigate já carregar essa tela ou a gente faz alguma alguma adaptação do nosso falar gambiar uma adaptação no nosso lado para realmente dar mat e dar um RL por completo, entendeu? Eh, esse é o desafio,

**Gustavo Bertolino:** Entendi.

**Mateus Alcova:** sacou? Como é um step novo,

**Gustavo Bertolino:** Vão

**Mateus Alcova:** Gu, que vai ser mapeado, né, hoje não vai ser mais aqueles três steps que geram, vão para contrato, né? Vai ser um step novo, certo?

**Gustavo Bertolino:** ser steps novos.

**Mateus Alcova:** Exato. Isso nos facilita também de abrir uma nova condição para talvez já redirecionar para uma rota fixa, sabe? Ah.

**Gustavo Bertolino:** Mas como que é feito hoje, por exemplo, como que o web sabe quando que é uma tela de conta de assinatura e quando é uma tela de preview,

**Mateus Alcova:** eh,

**Gustavo Bertolino:** sendo que sendo que é a mesma,

**Mateus Alcova:** com uma tela de assinatura de preview.

  
  

### **01:00:08**

  

**Gustavo Bertolino:** você falou que é a mesma rota contrato,

**Mateus Alcova:** Isso.

**Gustavo Bertolino:** como que ele sabe que ele tem que cair na tela de assinatura de contrato e não nas naquela tela de preview que a que

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** hoje é BSP que que fornece ou não é BSP que fornece

**Mateus Alcova:** boa. Perfeito. Eh,

**Gustavo Bertolino:** somos nós? nós que

**Mateus Alcova:** isso, ó. Até então não existia isso, né, no nosso fluxo, não. Eh, então o que que aconteceu?

**Gustavo Bertolino:** fornecemos

**Mateus Alcova:** Foram várias mudanças que fizeram. A Renata já trouxe uma PR eh no CJ Web, não sei se emergeu ainda, mas ela definiu os steps lá para parar de cair no widget de contrato, entendeu? Ele tá persistido aqui do nosso lado. Então, entenda assim, o no front end é é step tela,

**Gustavo Bertolino:** H

**Mateus Alcova:** né? Um mapeamento de step e tela. Eh, como são novos steps, a gente teve que criar uma se adaptar ali. Não sei se ficou muito claro minha resposta. Ah,

**Gustavo Bertolino:** é, vai ter que fazer uma coisa determinística, né,

  
  

### **01:01:09**

  

**Mateus Alcova:** isso,

**Gustavo Bertolino:** para onde saiba em qual tela ele vai pousar o o

**Mateus Alcova:** isso.

**Gustavo Bertolino:** usuário ali.

**Mateus Alcova:** Deixa eu ver aqui a se a PR dela foi em mergeada.

**Gustavo Bertolino:** A PR dela tá dela tá controlando esse roteamento, certo? pro fluxo atual ou pro fluxo novo.

**Mateus Alcova:** Eh, deixa eu pegar aqui. A PR dela só acrescenta novos novos novas rotas pro widgit dela mesmo. Eh, que é isso aqui, ó. É o Ah, eu deveria ter mandado diretamente no link. Pera aí. que é ela criou uma rota chamado revisão contrato com lap ID ali e assinatura contrato.

**Gustavo Bertolino:** Ah, então isso já responde a nossa à nossa dúvida, né?

**Mateus Alcova:** Então,

**Gustavo Bertolino:** Vão ter rotas que eu vou controlar para em que momento que elas vão ser acionadas pelo step que eu tiver aqui. Então,

**Mateus Alcova:** isso

**Gustavo Bertolino:** o CJ web ele vai passar a conhecer os steps novos de contrato e para cada step eu vou vou determinar uma rota distinta. Eu não vou ter mais essa essa colisão de rota que você falou, ó, pelo pela rota contrato, eu não sei qual que o web vai precisar reinerizar, mas pelo que eu tô entendendo, a gente tem sim, a gente tem o agora as rotas específicas e aí eu tenho um mapeamento de um para um.

  
  

### **01:02:39**

  

**Gustavo Bertolino:** Cada rota vai ter um step correspondente. Se eu tô entendendo corretamente essa estrutura que ela fez aí, agora só falta determinar os steps ali no novos dentro do CJ web.

**Mateus Alcova:** Ah.

**Gustavo Bertolino:** Aí seria a ponta que amarra as rotas que ela criou aqui do do lado do no no PR dela, né? Entende? Eu tô, eu tô tentando trazer a o ponto de que o seu, o, o, a sua preocupação parece que ela não se sustenta do tipo, a gente não vai ter esse cenário em que o web não vai saber qual rota roteiriar, porque a gente vai ter essas rotas novas e vão ter os steps também. A gente precisa precisa adicionar esses steps novos no se web. É isso que eu que eu vou puxar agora, que é quando der o completed ali do step.

**Marcelo Rodrigues (Marcelinho):** Então, mas a gente vai criar, mas a gente vai criar rota nova mesmo de fronte ou a gente vai deixar a mesma rota e o idget vai se resolver sozinho? Eu entendi que o idget ia dar um get no step para se resolver sozinho, não é? Ou não é

**Gustavo Bertolino:** É,

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** talvez eu talvez eu não soube explicar a melhor estrutura se é o widget ou se é o web,

  
  

### **01:03:39**

  

**Marcelo Rodrigues (Marcelinho):** assim?

**Gustavo Bertolino:** mas tipo, em algum momento o web vai consultar o step e o widget vai e vai repassar isso pro widget e ele vai saber qual é a rota que precisa renderizar, não.

**Mateus Alcova:** Eh, acho que a gente tem que separar as coisas ali um pouquinho. Eh, eu tô me confundindo um pouco. Tipo, a gente tá falando de a tela de revisão de proposta ou de contrato?

**Gustavo Bertolino:** Ó,

**Mateus Alcova:** Tipo,

**Gustavo Bertolino:** tipo, é a de revisão e a de assinatura,

**Mateus Alcova:** revisão, assinatura. Beleza, ó. revisão vai ser um PEF novo,

**Gustavo Bertolino:** tipo

**Mateus Alcova:** tá Marcelinho? É revisão de proposta mesmo,

**Marcelo Rodrigues (Marcelinho):** B

**Mateus Alcova:** que ao carregar carrega o widgit nosso de revisão. Beleza?

**Gustavo Bertolino:** isso.

**Mateus Alcova:** Cliquei ali em confirmar. Eu vou completar a step que eu tô e eu vou aguardar uma próxima customer ficar pend. Eh, isso vai ser automático, tá go? Então, ó, cliquei em confirmar, fico aguardando a próxima pend. A próxima pend vai ser uma a nova de contrato, certo?

  
  

### **01:04:36**

  

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** Eh,

**Marcelo Rodrigues (Marcelinho):** Então é uma nova rota também de contrato.

**Mateus Alcova:** então depende eh esse aí depende se como é o novo

**Marcelo Rodrigues (Marcelinho):** Então,

**Mateus Alcova:** step, eh, a gente tem que atrelar ele a uma rota mesmo. Então, acho que sim, vai ser uma nova rota mesmo, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** a gente vai ter que inventar outro nome só para conseguir lidar com isso, para não ter que fazer work

**Mateus Alcova:** Exato. E foi isso que a Renata fez,

**Marcelo Rodrigues (Marcelinho):** around.

**Mateus Alcova:** eu acho. Qual é o nome do step, pessoal? novo é o contract review customer.

**Gustavo Bertolino:** Tem o contract signature customer que é depois de contrato de contrato gerado, ó. Então,

**Mateus Alcova:** Então a a

**Gustavo Bertolino:** depois de propos review, a gente vai ter o contractic, que vai ser a geração do contrato.

**Mateus Alcova:** tela

**Gustavo Bertolino:** Aí a gente vai ter o contract signature customer, que é justamente para para pro momento em que o usuário precisa, é boa pergunta aqui,

**Marcelo Rodrigues (Marcelinho):** Não é, mas é isso mesmo.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** É o proposal review e o contract generation.

  
  

### **01:05:34**

  

**Marcelo Rodrigues (Marcelinho):** são só esses dois aí. O resto é o detalhe do é que na verdade ele vai ficar em back end, né? O contract signature customer que é o de

**Mateus Alcova:** Tá. Então, contract signature customer é a tela final de sucesso ali,

**Marcelo Rodrigues (Marcelinho):** assinatura.

**Mateus Alcova:** dando instruções para ele pro e-mail, né?

**Gustavo Bertolino:** Eh,

**Mateus Alcova:** Assinar é essa aí.

**Marcelo Rodrigues (Marcelinho):** Isso para ele assinar o contrato.

**Mateus Alcova:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** E aí ela fez um map aqui, ela chamou essa rota de assinatura contrato para

**Gustavo Bertolino:** Então, Por isso que eu tô dizendo, para cada rota que ela,

**Mateus Alcova:** eh

**Gustavo Bertolino:** para essa rota que ela criou, precisa ter um um step amarrado a essa rota para Isso.

**Mateus Alcova:** isso no CJ Web. Eu entendi seu ponto, foi mal cortar. Eh, sim, a gente vai então de novo, né? Eh, no CJ web eu criei essa essa funcionalidade para ela dar

**Gustavo Bertolino:** Угу.

**Mateus Alcova:** metício da rota, eh, que é a assinatura de contrato. Ela vai dar met e vai carregar o edit de contrato.

  
  

### **01:06:24**

  

**Mateus Alcova:** Perfeito. Ao carregar, ele tem um roteamento interno lá também. Se ele carregar, eh, quer ver? Ó, ele tá usando o ID de contrato novo, né?

**Gustavo Bertolino:** Угуm.

**Mateus Alcova:** Eu não sei se ele vai ser inteligente de de ter o roteamento e mandar direto para essa tela, porque ele o Widgir tem um roteamento, você entende? Ele tem uma não, ele tem um arquivo de hs que ele tem um PF raiz mapeando um componente, uma um componente de página, entendeu? Então, uma coisa da met para renderizar o widget e a outra é que tela eu mostro dentro do meu roteamento do widget. Não sei se ficou claro, tipo, é um pouco chato mesmo.

**Gustavo Bertolino:** É,

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** não,

**Mateus Alcova:** tá f\*\*\*. Tá,

**Gustavo Bertolino:** é, ficou um pouquinho abstrato, mas beleza.

**Mateus Alcova:** entendi.

**Gustavo Bertolino:** Acho que dá

**Marcelo Rodrigues (Marcelinho):** Mas vão tá as duas,

**Gustavo Bertolino:** para

**Marcelo Rodrigues (Marcelinho):** a tela antiga de contrato e a nova não tá no mesmo? Ah,

**Mateus Alcova:** Sim.

**Marcelo Rodrigues (Marcelinho):** então esse é o pulo do

  
  

### **01:07:24**

  

**Gustavo Bertolino:** Então aí que vai ter que ter um

**Mateus Alcova:** Calma aí, calma aí, calma aí, galera. Talvez eu tô esteja confundindo as coisas.

**Gustavo Bertolino:** um

**Marcelo Rodrigues (Marcelinho):** gato.

**Mateus Alcova:** Então, até hoje, né, em pro de agora, eles não viraram a chave ainda, né? Eles,

**Gustavo Bertolino:** isso aí.

**Mateus Alcova:** a gente tá usando o componente antigo.

**Gustavo Bertolino:** Uma

**Mateus Alcova:** Será que eles no novo, no idgate agora, dá pra gente ver na master aqui,

**Marcelo Rodrigues (Marcelinho):** Se eles criaram um novo

**Mateus Alcova:** será que eles não trouxeram a página?

**Marcelo Rodrigues (Marcelinho):** idg.

**Mateus Alcova:** Se eles não trouxeram a página, é bom daí pra gente, né?

**Marcelo Rodrigues (Marcelinho):** Como assim? Acho que não

**Mateus Alcova:** Tá. Eh,

**Marcelo Rodrigues (Marcelinho):** entendi.

**Mateus Alcova:** eles não trouxeram a página antiga deles de revisão de proposta. Isso que eu quis dizer. pro novo widget.

**Marcelo Rodrigues (Marcelinho):** Ah, entendi.

**Mateus Alcova:** Agora você entendeu isso?

**Marcelo Rodrigues (Marcelinho):** Não era antes, não era, era direto lá, né?

  
  

### **01:08:06**

  

**Mateus Alcova:** Era no componente muito antigo deles.

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Mateus Alcova:** É, era o Só se eles não trouxeram.

**Marcelo Rodrigues (Marcelinho):** Eu acho que eles não trouxeram.

**Mateus Alcova:** Aí é bom para nós,

**Marcelo Rodrigues (Marcelinho):** Ah, não faz sentido, né? Não faz sentido, porque a gente já ia migrar para coisa nova, não

**Mateus Alcova:** né?

**Gustavo Bertolino:** É porque a virada vai ser 100%.

**Marcelo Rodrigues (Marcelinho):** é

**Gustavo Bertolino:** Uma vez que a gente estressar esse fluxo e ele estiver OK, não vai ser usado mais o fluxo antigo.

**Mateus Alcova:** Aham. Eh,

**Marcelo Rodrigues (Marcelinho):** isso?

**Mateus Alcova:** Gu, entra aqui nesse link para você entender. Eh, na na callal aí.

**Marcelo Rodrigues (Marcelinho):** É verdade. É que ele usava aquela coisa velha

**Mateus Alcova:** Eh,

**Marcelo Rodrigues (Marcelinho):** lá.

**Mateus Alcova:** ó. Eita, carregou. Deixa eu ver. Carregou certo. Eita, não, carregou errado. Eh, eu mandei com eh pesquisa então essa palavrachave aqui, ó.

  
  

### **01:08:50**

  

**Mateus Alcova:** Pera aí. Kit Hub. Obrigado. Eu eu criei para comentar e não foi. Copia essa. Eu mandei um texto no chat aqui que é o Contract Sinatory App. Ó, esse é o novo nome do novo microfone change, que é o widget deles, né? Aí aí que eles fazem a implementação dele, né? Então eles queram componente,

**Gustavo Bertolino:** M.

**Mateus Alcova:** né? O contra signatory ali em cima. E aí ao carregar esse widget, a gente precisa entender depois lá no no repositório de Widget se ele possui um controle de rota interno, tá Gu? Se ele possuir o controle de rota interno, ele claramente assim que o Widgit carregar, ele vai carregar a rota raiz dele, você entendeu? no roteamento interno dele.

**Gustavo Bertolino:** M.

**Mateus Alcova:** Eh,

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** deixa

**Marcelo Rodrigues (Marcelinho):** é porque assim os os o componente quando você carrega o por exemplo de biometria,

**Mateus Alcova:** eu

**Marcelo Rodrigues (Marcelinho):** ele vai ter a rota raiz de biometria, mas vamos supor a agora segunda parte agora que vamos supor que biometria tivesse mais coisa.

  
  

### **01:09:53**

  

**Mateus Alcova:** isso.

**Marcelo Rodrigues (Marcelinho):** Ah, agora você vai precisar meio confirmar essa informação também, mas tudo isso é o mesmo componente, ele não devolveu ainda, ele tá navegando dentro do idget até chegar na última tela. Chegou na última tela, ele devolve pro web. E aí o web vai. Opa, próximo

**Gustavo Bertolino:** M.

**Mateus Alcova:** Isso mesmo. Eh,

**Marcelo Rodrigues (Marcelinho):** step.

**Mateus Alcova:** eu acho que o o contractory talvez segue algo nessa nessa linha. Eu teria que olhar o código aqui para ver como eles estão fazendo. Eh, tá em app.

**Marcelo Rodrigues (Marcelinho):** Sim.

**Mateus Alcova:** Eu tô achando aqui.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** Tá,

**Gustavo Bertolino:** Beleza.

**Marcelo Rodrigues (Marcelinho):** Muito bom. Mas é isso mesmo. Bom, vou ter que ir lá paraa outra também. Falou,

**Mateus Alcova:** beleza.

**Marcelo Rodrigues (Marcelinho):** pessoal.

**Mateus Alcova:** Valeu.

**Marcelo Rodrigues (Marcelinho):** M.

**Mateus Alcova:** Valeu, mano. Ó, Go, isso que eu queria.

  
  

### **01:10:42**

  

**Mateus Alcova:** Ah, deixa eu compartilhar agora. Acho que é mais fácil.

**Gustavo Bertolino:** Se eu quiser pegar até

**Mateus Alcova:** Peguei aqui, tá? Só para, ó,

**Gustavo Bertolino:** Pronto.

**Mateus Alcova:** low request details, eles chamaram essa rota. Tá vendo que tem um PEF, um uma um PF raiz aqui? E Long request details, tá aqui, ó. Ele vai carregar essa tela de início, sabe? Aqui tá aonde é o é o controle de rota do do widget dele, sabe? Só que aqui no router ele vai, deixa eu ver, é, ele vai carregar por rota mesmo, ó. Ele tem um solicitação negada. O assinar assinar contrato. Jornada dois, tela de sucesso pós assinatura. Tá vendo? As rotas estão todas mapeadas aqui, Go. A questão de ao renderizar esse widget, se vai carregar qual é a rota aqui, vai muito do que eles controlam aqui, ó, nesse modo aqui. Olha só, cara, respondeu a nossa dúvida aqui, cara. Se você passar, lembra da tela que eu te mandei aqui, ó?

  
  

### **01:12:30**

  

**Mateus Alcova:** Tá vendo que você tá passando modo modo app? Se você passar o modo widgate,

**Gustavo Bertolino:** Aha.

**Mateus Alcova:** eles vão usar um outro sistema de de roteamento que se você passar o ó lá inicia direto em plataforma de assinar. H, quando passa esse plataform ID aqui, ó, eles já fizeram isso, cara. Então, aqui,

**Gustavo Bertolino:** M.

**Mateus Alcova:** eh, deveria ser, não, apps, deveria ser o widget aqui, ó, aparentemente, para conseguir renderizar ele cair direto para cá,

**Gustavo Bertolino:** para essa rota,

**Mateus Alcova:** para essa rota. Aí tem que ver os corner cases de ser o widget,

**Gustavo Bertolino:** né?

**Mateus Alcova:** né? Eu não sei se eh eu tinha criado o padrão de todos os widgats serem no modo application, porque ele consegue controlar melhor a rota, né? Ele fica, ele expõe a rota, ele carrega como uma aplicação total, sabe? Ele carrega header, footer e tudo mais. Tem, eu não sei como que tá esse render no lado do Widgate, né? Mas já teve uma iniciativa do lado deles de mudar isso, tá vendo? E esse plataforma de aqui é deles, tá?

  
  

### **01:13:56**

  

**Mateus Alcova:** É um deles lá. Eh, eu estou chamando meio genérico aqui de plataforma de, né? Pode ser vários IDs,

**Gustavo Bertolino:** Então o plataforma ID não é o número de contrato ou é a

**Mateus Alcova:** né? Não, é aquele CTC mesmo deles lá.

**Gustavo Bertolino:** LAP?

**Mateus Alcova:** É CTC, é isso? Eu não sei o ID deles lá.

**Gustavo Bertolino:** Pelo que eu sei, o ID deles é o AR, não é?

**Mateus Alcova:** Eh, deixa eu pegar um negócio aqui.

**Gustavo Bertolino:** Deixa eu botar.

**Mateus Alcova:** Pera aí rapidinho. É o Natan, né?

**Gustavo Bertolino:** Eu vou vou consultar aqui o end point de BSP para dar uma

**Mateus Alcova:** Pera aí. Não, quer ver? Ó,

**Gustavo Bertolino:** olhada.

**Mateus Alcova:** ele tinha mandado um link para mim no data do Dog de uma dúvida dele. O P, se não me engano, o P aqui, ó, esse plataforma de isso aqui deles, ó, CTC, que eu nunca ouvi falar.

**Gustavo Bertolino:** Ah, porque é de contrato, deve ser mesmo um ID específico deles.

**Mateus Alcova:** É.

**Gustavo Bertolino:** Tá, entendi.

  
  

### **01:14:51**

  

**Gustavo Bertolino:** Mat.

**Mateus Alcova:** Tá. Então,

**Gustavo Bertolino:** Mas aí como que tipo esse A gente vai ter que passar isso.

**Mateus Alcova:** Eh, a gente já passa, tá? A gente aqui, ó, a gente assim que a tela carrega,

**Gustavo Bertolino:** Ah.

**Mateus Alcova:** a gente faz um post, eh, indo buscar o número de contrato, eh, como se fosse em biometria, em documentoscopia, que é criar intenção, né? A gente faz isso para contrato também. Então, a gente faz um post e gera o contrato, né? Nesse caso não é um post, né um get, né? Ele vai consultar mesmo. É formal. Eh, isso isso que muda, né? Um é o get, outro é o push.

**Gustavo Bertolino:** Mas isso é feito em qual etapa hoje? É no contract onboarding.

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** Deixa eu ver

**Mateus Alcova:** sim. hoje. Eh, tá. Deixa eu entender em que etapa que era.

**Gustavo Bertolino:** aqui.

**Mateus Alcova:** Pera aí. Vamos fazer o seguinte, ó.

  
  

### **01:15:58**

  

**Mateus Alcova:** No

**Gustavo Bertolino:** Eu tô olhando aqui para ver qual que é a etapa que gera essa intenção.

**Mateus Alcova:** Uhum. Nossa, o Customer Web sumiu do meu diretório aqui, cara. Pera aí. Vou dar um code aqui. Customer web. Pera aí, eu já vou te mostrar aí. Então, no Journey config. Ah, é no contract on board mesmo, tá? No cont board ele começa o processo, né?

**Gustavo Bertolino:** Uhum. É, eu tô vendo aqui ele o momento que gera o

**Mateus Alcova:** Boa.

**Gustavo Bertolino:** o momento que que é acionado o end point, o primeiro end point ali de BSP.

**Mateus Alcova:** Isso. Eh, mas aí a hub tem uma regra dentro dela que ela contempla além do contcton board, né? Então, era uma regra bem específica lá de tipo eh quando ele tá cont board em approved, tem o próximo, né, que é qual? Eh, eu esqueci agora.

**Gustavo Bertolino:** Aí é contract generation.

**Mateus Alcova:** Control generation, né, que ele ele é automático,

**Gustavo Bertolino:** Isso.

**Mateus Alcova:** tá? E aí quando é contacte também vai para contrato, tá?

  
  

### **01:17:40**

  

**Mateus Alcova:** Eh, vai além dessa regra aqui, tá? é uma regra na hub mesmo e a gente deixa aí também para contrato, tá? Eh, ou seja, a hub ela desenha o PEF direto e quando cai nessa rota, o eu tenho um guarda de rota no front end que ele vai falar, esse usuário deveria estar nesse pf mesmo.

**Gustavo Bertolino:** M.

**Mateus Alcova:** Aí a gente autoriza ele tá nesse PF, tá? Eh, e aí beleza, tem um contract de generation e tem mais um outro,

**Gustavo Bertolino:** Tem aí,

**Mateus Alcova:** não tem isso para gerar a

**Gustavo Bertolino:** tem o contract signatur aí já é pro

**Mateus Alcova:** proposta mesmo, certo? Mas esse também vai para contrato,

**Gustavo Bertolino:** Entendi.

**Mateus Alcova:** tá? Então assim, tá vendo? é um caso de uso hoje em produção nosso. Eh, esse é o único step que ele tem, como ele, como é BSP que controla esses nomes, eh, a gente teve que se moldar isso e esses três steps mandam para contrato. Eh,

**Gustavo Bertolino:** E quando que vai pra tela de assinatura, aquela tela que falou:

**Mateus Alcova:** entendeu?

**Gustavo Bertolino:** "Ah, foi enviado no SMS do contrato para você." Aí é no contract,

  
  

### **01:18:46**

  

**Mateus Alcova:** Isso aí. Aí, eh,

**Gustavo Bertolino:** certo?

**Mateus Alcova:** aí não é com a gente, é com é com eles, com o pessoal de BSP. Quando eu clico em confirmar,

**Gustavo Bertolino:** Ah,

**Mateus Alcova:** é o é uma tela deles, né? Dentro do widget é uma tela deles, entendeu?

**Gustavo Bertolino:** tá bom, entendi. Então, aquela tela de de review,

**Mateus Alcova:** Aí,

**Gustavo Bertolino:** a a tela de proposta de revisão de proposta hoje, esquece a que a gente tá desenvolvendo,

**Mateus Alcova:** tá?

**Gustavo Bertolino:** ela é de BSP ou não tá

**Mateus Alcova:** Isso é de BSP. Perfeito. É de BSP.

**Gustavo Bertolino:** aí?

**Mateus Alcova:** Isso,

**Gustavo Bertolino:** tá falando que essa guarda de rota, ela fica olhando os três steps ali de contrato independente, ela vai e ela vai mostrar essa tela independente desses steps iniciais

**Mateus Alcova:** isso, isso, independente deles mesmo,

**Gustavo Bertolino:** aqui,

**Mateus Alcova:** eh, vai mostrar se tiver nesses três aí como pendo com a lógica ali, tá?

**Gustavo Bertolino:** tá?

**Mateus Alcova:** Eh, essa é a lógica.

**Gustavo Bertolino:** Mas tem algum tem um tem um tem um dos steps ali que faz a virada, tipo que aí ele não vai mostrar mais aquela tela de de preview, mas sim a tela de assinatura de contrato de contrato pendente para

  
  

### **01:19:54**

  

**Mateus Alcova:** Eh, é o próprio.

**Gustavo Bertolino:** assinatura.

**Mateus Alcova:** Eh, perfeito. Eh, a gente não, a gente faz o seguinte, imagine que ele sabe encontrar, eh, quais são? Tá, deixa eu pegar a planilha ali rapidinho. Planilha

**Gustavo Bertolino:** É que que eu não tô compartilhando,

**Mateus Alcova:** do Nossa,

**Gustavo Bertolino:** mas eu tava aqui.

**Mateus Alcova:** nem lembro mais o nome aqui do Nem tá salvo. Ah, tava indo com você, né? Eh, form aqui, ó. Ah, ou será substituído, né?

**Gustavo Bertolino:** é tipo, vamos diferenciar o hoje e o que a gente vai implementar.

**Mateus Alcova:** Beleza,

**Gustavo Bertolino:** falando do hoje. Hoje a gente tem o contraption boarding,

**Mateus Alcova:** isso,

**Gustavo Bertolino:** oeren e depois o cento.

**Mateus Alcova:** generation e o signator. Isso. O que que ocorre? Tá. Eh, assim que ele fica. Eh, com contract boarding como pending, ele pended, se não me engano. Acho que é pend, ele já tem direito ir pra tela, então a gente já manda para contrato.

  
  

### **01:21:16**

  

**Mateus Alcova:** Aí contrato tem um loading, gera o contrato, passa para isso aqui, gera automático, né? Eh, ele fica aguardando gerar fazendo load no oig carregou no próprio loading deles, tá? Gerou o contrato, ele muda para esse step aqui, ó, contract signatory, entendeu? Eh, isso pra gente a gente fala assim, a gente abstrai essas três regras e sempre manda para contrato, eh,

**Gustavo Bertolino:** sempre manda para tela de preview do contrato.

**Mateus Alcova:** por isso. E aí tem uma uma regra eh aqui do nosso lado que é o quê? Se ele dá contatory completed, a gente continua mandando para contrato, entendeu? É porque não tem para onde mandar o usuário,

**Gustavo Bertolino:** Nossa\!

**Mateus Alcova:** tipo, e lá ele mostra a tela final, sabe? Eh, eu não sei, eu acho que a hub vai não ter mais não vai ter nada para redirecionar o usuário, sabe? Porque hoje, entendo assim,

**Gustavo Bertolino:** Ага.

**Mateus Alcova:** hoje tudo a partir de oferta vai paraa hub. Desculpa, pós OTP vai para desculpa, vai paraa hub, entendeu? Então a hub que controla onde o usuário também pode ver, né?

  
  

### **01:22:33**

  

**Mateus Alcova:** O a gente mudou isso,

**Gustavo Bertolino:** É, é porque assim,

**Mateus Alcova:** né?

**Gustavo Bertolino:** tipo, pensa que eu desloguei e vou logar de novo.

**Mateus Alcova:** Tá.

**Gustavo Bertolino:** Quando que o CJ web vai entender que, ah, eu preciso que eu eu preciso colocar esse cara, eu preciso pousar esse cara na tela de preview de contrato. Ah, não, agora esse cara já tá na tela de assinatura pendente. Quando que ele consegue diferenciar uma coisa da outra? É essa minha dúvida, sabe?

**Mateus Alcova:** Perfeito,

**Gustavo Bertolino:** É tipo,

**Mateus Alcova:** entendi.

**Gustavo Bertolino:** é no, eu entendo que é no step de signatur, se tiver pendente, ele ainda deixa ali, tipo, ele deixa,

**Mateus Alcova:** Eh

**Gustavo Bertolino:** pensar aqui, se tiver assinatura pendente, ele vai jogar na tela de eh de assinatura, daquela tela de da BSP, mas mostrando ali o aquela mensagem:"Ah, sua assinatura está pendente", etc. Agora, se nem fori gerado o o step de contract signature, ele vai ainda pra tela de preview ali, porque ele precisa apertar o botão para gerar o para para engatilhar

**Mateus Alcova:** Aprovar, né?

**Gustavo Bertolino:** o processo ali, a solicitação de

  
  

### **01:23:45**

  

**Mateus Alcova:** Sim.

**Gustavo Bertolino:** assinatura.

**Mateus Alcova:** Vai no proposo review customer, né? Antes aqui cai antes, né? No propôs review customer. Clicou em confirmar,

**Gustavo Bertolino:** Não é que propósito não tem não tenho hoje,

**Mateus Alcova:** ele passa pro Ah,

**Gustavo Bertolino:** entendeu?

**Mateus Alcova:** sim. É, não, não tem hoje. Entendi. O que você tá falando?

**Gustavo Bertolino:** É, eu tô falando assim, entrou em contract on board,

**Mateus Alcova:** É hoje.

**Gustavo Bertolino:** eu vou gerar intenção, beleza? foi para contract generation,

**Mateus Alcova:** Isso,

**Gustavo Bertolino:** ele ainda tá gerando contrato ali, mas se ele tiver nesse step aí,

**Mateus Alcova:** isso,

**Gustavo Bertolino:** tipo, ele tá pendente, desculpa, ele foi, ele está completed o contract generation,

**Mateus Alcova:** isso. Uhum.

**Gustavo Bertolino:** o usuário vai cair em qual tela ali

**Mateus Alcova:** Beleza. De contrato ainda.

**Gustavo Bertolino:** na

**Mateus Alcova:** Por isso que eu falei para você que é uma regra da hub que contempla esses três steps,

**Gustavo Bertolino:** tá

**Mateus Alcova:** entendeu?

  
  

### **01:24:26**

  

**Mateus Alcova:** Então, a hub tem uma condicional na no cardzinho de contrato que ela olha para três steps, entendeu?

**Gustavo Bertolino:** Entendi.

**Mateus Alcova:** É o único passo que olha para três caras e ela sabe de redirecionar para contrato sempre. Tá esse cenário de drop que você trouxe, né? Porque hoje a gente, a nossa esteira tá assim, né? O usuário dropou, ele avançou a partir do ATP. Se sim, ele na hora do da volta dele, ele cai direto na hub. Então, a hub que dita agora tipo, beleza, o que que você quer fazer aqui? E aí a gente a gente abriu também todos os steps pend, mano. A gente abriu, tipo, ó, escolhe aí o fluxo que você quer, entendeu? Eh, esse tá o nosso fluxo hoje, beleza?

**Gustavo Bertolino:** Entendi.

**Mateus Alcova:** Então, como o que entra de tarefa, que seria legal talvez você já pegar também para esses steps novos, como ficaria a hub, sabe? A a hub precisa eh se eu completei o na verdade eh o step de contrato vai contemplar esse propôo review customer também aqui, né? E você vai ter

**Gustavo Bertolino:** É porque ele vai ser o novo step de ele

  
  

### **01:25:39**

  

**Mateus Alcova:** que

**Gustavo Bertolino:** vai ser o novo step ali. de revisão de proposta, entendeu? De que é a que é gerenciado hoje por esses três steps que você falou

**Mateus Alcova:** sim, sim.

**Gustavo Bertolino:** aí.

**Mateus Alcova:** É

**Gustavo Bertolino:** Agora, quando ele completa o o step de proposal review

**Mateus Alcova:** beleza.

**Gustavo Bertolino:** customer, aí eu precisia entender como que ele como que o web vai fazer, né?

**Mateus Alcova:** É,

**Gustavo Bertolino:** web vai chamar aquela estrutura daquele PR que a que a moça abriu,

**Mateus Alcova:** ó. Eh, isso,

**Gustavo Bertolino:** né?

**Mateus Alcova:** Go. Eh, só que eu tô na dúvida agora também aqui. Eh, ela tá em review, não foi emergeado ainda e ela já tá contemplando aqui que eu achei muito estranho. Ela tá contemplando, cara. Eh, tá aqui na PR, ela já tá completando revisão de de contrato, ó. Esse revisão de contrato. Ah, tá. Isso é coisa delas, né? Deles lá. Contract customer, né?

**Gustavo Bertolino:** Então esse cont customer No. Eu propos o review customer.

  
  

### **01:27:00**

  

**Gustavo Bertolino:** Acho que é isso que a gente precisa, que eu vou precisar alinhar com eles lá,

**Mateus Alcova:** É,

**Gustavo Bertolino:** entendeu?

**Mateus Alcova:** cara. Será que ele sabe que a gente tá criando a tela,

**Gustavo Bertolino:** Não, eles sabem,

**Mateus Alcova:** velho?

**Gustavo Bertolino:** só que eles não sabem o que mudou esse nome do step aí, entendeu?

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** Eu acho que é isso.

**Mateus Alcova:** entendi. Eh, eu acho que ela já quis se adiantar aqui em alguma coisa, né? Entendi. Mas, ó, se você for ver bem esse revisão de de contrato, vamos pesquisar ele aqui na review. Ahã. Láó, ela chamou de contract review, o nome do componente, ó. Que que esse componente faz? Contract TSX. Ele ó lá, ó. Ele tá abrindo o Widgat. Por quê? Tipo, só falta eles ter criado a tela lá,

**Gustavo Bertolino:** Então aí então esse widget não vai justamente mostrar a tela de aquela tela

**Mateus Alcova:** né, dentro deles.

**Gustavo Bertolino:** de assinatura pendente porque

  
  

### **01:28:01**

  

**Mateus Alcova:** Calma aí. Quer a revisão de proposta?

**Gustavo Bertolino:** ó é um é para lidar com handle completed já ó então a revisão de propostas já ocorreu nesse momento.

**Mateus Alcova:** F

**Gustavo Bertolino:** O cliente já confirmou a proposta que ele já revisou. Nesse momento ele vai engatilhar o edit de contrato aí, de assinatura para ele fazer todo o processo de gerar contrato e tal. E quando ele tiver já com o contrato pendente de assinatura, aí vai mostrar aquele modal lá que é mostrado hoje de assinatura pendente e tudo mais. Para mim o o fluxo seria mais ou menos esse,

**Mateus Alcova:** Não,

**Gustavo Bertolino:** entendeu?

**Mateus Alcova:** putz, eu não entendi isso não, cara. Ó, ela mapeou uma rota aqui no front end chamada assinar. Assinar, né? Revisar proposta. Esqueci agora o nome da rota. Eh, cadê? Aqui, ó. revisão contrato. Beleza.

**Gustavo Bertolino:** Beleza.

**Mateus Alcova:** Ela chamou isso. Eu não sei o que significa isso. Revisão de contrato para ela. Talvez é uma Ah, tá.

  
  

### **01:29:09**

  

**Mateus Alcova:** Eu acho que eu já entendi. É a esse contract aqui é o componente antigo deles antes de virar é o microfrontend antigo deles antes de virar um widget, tá?

**Gustavo Bertolino:** Ja.

**Mateus Alcova:** que é o que a gente tá em prod, ó, que é o barra contrato. Eu acho que esse revisão de contrato ele é o novo midgate, só sem essa sem a revisão, talvez.

**Gustavo Bertolino:** sem a revisão, só teria a parte de assinatura, porque a revisão passaria a ser nossa, né?

**Mateus Alcova:** É. Ah, não sei. Não tô tendo um contexto suficiente aqui para te responder.

**Gustavo Bertolino:** Tá, eu vou eu vou puxar essa pergunta lá para para eles,

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** Mate,

**Mateus Alcova:** não, tranquilo. É

**Gustavo Bertolino:** para não tirar seu foco aí,

**Mateus Alcova:** isso.

**Gustavo Bertolino:** porque aí eu vejo com eles que que eles estão querendo entender, o que que eles estão querendo dizer com esse revisão de contrato. Yeah. Porque a gente que tá puxando essa parte de proposal review, entendeu?

**Mateus Alcova:** Sim,

**Gustavo Bertolino:** Senão não faria sentido a gente puxar toda essa parte do da revisão de

  
  

### **01:30:04**

  

**Mateus Alcova:** eu acho que eh sabe o que eu acho que é? Eh, foi um pedido que eu tinha feito na PR,

**Gustavo Bertolino:** proposta.

**Mateus Alcova:** eu acho, de ela fazer um PEF novo. Que que eu tô achando? É uma compatibilidade assim, ó. A gente tem que fazer o merge disso aqui para adicionar novos steps, certo?

**Gustavo Bertolino:** Угуm.

**Mateus Alcova:** eh pro CJ web entender novos steps, os novos steps, mesmo que o orquestrador não informe ainda. Então, ela quis falar que como eles, esses dois componentes estão na nova estrutura de wid que chega agora, mesmo carregando o mesmo conteúdo, eh, ao carregar em tela, ela quis passar um PEF diferente do que tá em pro de hoje. Não sei se ficou claro, só para mergear, sabe?

**Gustavo Bertolino:** Угу.

**Mateus Alcova:** e continuar como que tá hoje. Então, se eu cair em revisão de contrato, eu vou cair hoje na como se fosse na tela de contrato com o exatamente como é a tela, você entendeu? E aí eu clico em confirmar lá. Deixa eu achar o Figma aqui. Eh, não é essa tela que eu tô falando, tá, G?

  
  

### **01:31:17**

  

**Mateus Alcova:** Não é a revisão ainda,

**Gustavo Bertolino:** Não entendi.

**Mateus Alcova:** tá? Entendeu?

**Gustavo Bertolino:** Ele só,

**Mateus Alcova:** Eu acho

**Gustavo Bertolino:** ela só mudou a rota para usar para acionar a mesma estrutura de hoje,

**Mateus Alcova:** isso,

**Gustavo Bertolino:** que é a estrutura que vai

**Mateus Alcova:** isso.

**Gustavo Bertolino:** morrer.

**Mateus Alcova:** Eu eu acho que foi isso, sabe? Só para mergear, você entende? Eh,

**Gustavo Bertolino:** Entendi.

**Mateus Alcova:** se não me engano, foi algo desse desse tipo aí. Eu só não entendi se a cintura do contrato aqui,

**Gustavo Bertolino:** É, acho que acho que vale perguntar de qualquer maneira,

**Mateus Alcova:** a diferença,

**Gustavo Bertolino:** né? Porque aí a assinatura de contrato seria para aquela tela com assinatura,

**Mateus Alcova:** né?

**Gustavo Bertolino:** aquela tela de assinatura

**Mateus Alcova:** É,

**Gustavo Bertolino:** pendente.

**Mateus Alcova:** isso eu não entendi não. Mas beleza, mano. Acho que é bastante detalhes aí pra

**Gustavo Bertolino:** Não é que tipo essa parte eu entendi. Por exemplo, se ela tá só mudando as rotas para atender o que tem hoje,

  
  

### **01:32:00**

  

**Mateus Alcova:** gente.

**Gustavo Bertolino:** o revisão contrato seria pro para aquela tela de preview em que ele tem o botão só de confirmar ali e a tela de de assinatura pendente seria para essa outra rota aí, assinatura contrato. Então ela colocou em rotas diferentes o que hoje tá numa rota só.

**Mateus Alcova:** Faz

**Gustavo Bertolino:** Me parece que é isso, tá? Não sei os detalhes ali,

**Mateus Alcova:** sentido.

**Gustavo Bertolino:** mas na minha cabeça é esse o racional que faz sentido. Mas cabe de de todo modo a cabe a gente perguntar para ela, né, no próprio review. Eu acho que dá pra gente questionar isso.

**Mateus Alcova:** É, acho que é válido mesmo, cara. Ja.

**Gustavo Bertolino:** Porque aí de todo modo vai ter que o CJ web em algum momento acionar essa estrutura nova aí, né?

**Mateus Alcova:** Ó lá, ó. Ela já até tem uma regra aqui, ó. Ó a regra aqui, ó. Se o plataforma de retornado é igual ao URL, plataforma de, não sei onde que tem isso aqui, ele manda parago, ó, diretamente,

**Gustavo Bertolino:** Hum.

**Mateus Alcova:** ó, que é o que a sua tarefa, basicamente, você entendeu?

  
  

### **01:33:26**

  

**Mateus Alcova:** Eh, então assim,

**Gustavo Bertolino:** Entendi.

**Mateus Alcova:** parece que ela já eles já estão resolvendo isso.

**Gustavo Bertolino:** Coisa que a gente faria aqui dentro do CJ web, por exemplo.

**Mateus Alcova:** Já é no CJ web,

**Gustavo Bertolino:** É isso.

**Mateus Alcova:** tá?

**Gustavo Bertolino:** Ah,

**Mateus Alcova:** Já é no CJ Web a PR dela.

**Gustavo Bertolino:** tá.

**Mateus Alcova:** Por isso que eu falei que ela fez o winner CC mesmo, sabe?

**Gustavo Bertolino:** Tá.

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** É, se for isso, a gente tá em vantagem, né? Porque ela tá fazendo uma coisa que a gente tá tentando, tá justamente quebrando a cabeça aqui, né?

**Mateus Alcova:** exato.

**Gustavo Bertolino:** É, acho que um review ali

**Mateus Alcova:** Seria bom dar um é um review,

**Gustavo Bertolino:** bem é entender isso

**Mateus Alcova:** entender esse comportamento como a gente pode testar também.

**Gustavo Bertolino:** bem bem a fundo assim.

**Mateus Alcova:** É USL plataforma de onde que ela pega isso? Par. Ah, vem na URL. Entendi. Nossa, confuso isso aqui. Ela vai pegar todos os parâmetros. Ah, tá.

  
  

### **01:34:25**

  

**Mateus Alcova:** O parâmetro que é hã isso aqui não entendi não. Tá, vai criar um arrei por split na barra e vai filtrar os que são true no índice zero. Beleza? É, acho que seria bom trocar uma ideia com eles mesmo. Que pack tá isso aqui, acho que eles já querem emergear, tá?

**Gustavo Bertolino:** Boa.

**Mateus Alcova:** Aí entra aquela questão de tipo do orquestrador ligar flaging stage, né, que é o que você fez também, né? E

**Gustavo Bertolino:** É porque uma vez que acionar os steps novos lá, eu entendi que esse PR do CJ Web passaria a escutar esses steps

**Mateus Alcova:** isso, isso, isso aí daria para testar até o compete,

**Gustavo Bertolino:** novos.

**Mateus Alcova:** sabe? Daria, daria até para colocar o complit. Eh, você mesmo pega e coloca o compit na tela que a Mari já fez. Você chama um, fala para ir chamar um hook no react chamado use callbacks, né? Que todo widgish ele usa esses callbacks. Que que é o callback, né? O conceito de JavaScript, mas é que você passa uma função como parâmetro e dentro de outro componente você executa essa função.

  
  

### **01:35:45**

  

**Mateus Alcova:** Tipo, eh, o que que você passa como parâmetro? A a o CJ web ele passa o on complete,

**Gustavo Bertolino:** Угуm.

**Mateus Alcova:** né, para ele completar a tarefa. Então, quando no widget, quando o usuário clica, eu chamo completed, que é o callback, e no CJ web ele dá o trigger e dispara. Eh, é mais isso que faltaria daí também,

**Gustavo Bertolino:** C.

**Mateus Alcova:** entendeu?

**Gustavo Bertolino:** É porque aí esse PR estando mergeado ali em stage já daria para testar esse fluxo que aciona os steps novos

**Mateus Alcova:** Isso. Exato.

**Gustavo Bertolino:** ali.

**Mateus Alcova:** É com essa PR aqui também. Exato.

**Gustavo Bertolino:** Beleza?

**Mateus Alcova:** Ele até colocou uma uma fiture flag aqui também.

**Gustavo Bertolino:** É, então eu tô eu tô entendendo que eles vão deixar eles querem subir esse per, mas sem a gente ter pronta a nossa estrutura, né? Porque eles vão ter uma uma coisa meio que uma estrutura de convivência,

**Mateus Alcova:** Isso,

**Gustavo Bertolino:** né?

**Mateus Alcova:** exatamente. Eh, por isso que eu nos meus reviews aqui, eu fiz uns três reviews nessa PR aqui semana passada, tá demora,

  
  

### **01:36:59**

  

**Gustavo Bertolino:** Hum,

**Mateus Alcova:** tá bem estacionada essa PR aqui já quase uma semana ligou.

**Gustavo Bertolino:** entendi.

**Mateus Alcova:** Eh, o que que ocorre aqui, ó? Eh, na parte de contrato, ela tinha feito uma condicional aqui, ou carrega esse componente ou esse aqui, sabe? Eu falei, pô, não é melhor você colocar isso no componente, uma rota nova? Aí não tem condicional aqui no loadouter, né? O react ele é bem assim, né? Tipo, meio complicado você ficar fazendo condicionais para carregar um ou outro no arquivo de rota. Tipo, acho que é melhor talvez criar uma rota nova. Só que eu não entendi isso aqui, sabe? Eh, isso aqui que eu não peguei o assinar contrato aqui, tipo, é o contexto só que eles sabem lá,

**Gustavo Bertolino:** É,

**Mateus Alcova:** né?

**Gustavo Bertolino:** eu tô achando que é para aquela tela do assinatura pendente,

**Mateus Alcova:** Final, né?

**Gustavo Bertolino:** porque aí ela ela consegue dividir as coisas e ficam fica mais amarrado, né? Não fica uma rota só e genérica aí, ó, para tanto para aquela tela de preview como a tela de assinatura pendente.

  
  

### **01:38:04**

  

**Gustavo Bertolino:** Agora, cada rota fica amarrada com uma tela específica. Eu acho que ela tá tentando resolver esse tipo de de situação,

**Mateus Alcova:** Entendi. Aham.

**Gustavo Bertolino:** sabe?

**Mateus Alcova:** É que poderia ser tudo centralizado aqui também, você entende? Tipo, e trazer essa rota aqui, ó, o essa condicional aqui que a gente viu, era só ter colocado naquele outro componente lá, sabe, da declaração, sabe? Eh, isso aqui não ficou claro para mim.

**Gustavo Bertolino:** Hum.

**Mateus Alcova:** Eh, posso até mandar um review ali depois.

**Gustavo Bertolino:** É, acho que vale vale vale questionar sim,

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** cara.

**Mateus Alcova:** sim. Ah, que o step muda,

**Gustavo Bertolino:** É isso.

**Mateus Alcova:** né? Ó, o step muda

**Gustavo Bertolino:** É o nome aí é proposal review.

**Mateus Alcova:** também.

**Gustavo Bertolino:** Se eles estão já se antecipando ao que a gente tá fazendo aqui. Dá até para mandar na a planilha lá como referência, sabe? Ó, pessoal, na verdade eu proposo o review

**Mateus Alcova:** Sim.

**Gustavo Bertolino:** customer. É, eu vou fazer um review mais detalhado desse desse PR, porque isso determina se vai ter alguma se vai ter minha tarefa de fato, sabe,

**Mateus Alcova:** Exato, Go.

**Gustavo Bertolino:** para mexer nessa parte mais final aí da geração do

**Mateus Alcova:** Aham. Ou também você,

**Gustavo Bertolino:** contrato.

**Mateus Alcova:** beleza, pós isso, se não tiver tarefa, você poderia ver a regra da hub daí também, sabe?

**Gustavo Bertolino:** É, tem a questão da hub,

**Mateus Alcova:** É. Nossa,

**Gustavo Bertolino:** né?

**Mateus Alcova:** tem muitas pontas soltas, cara. Mas demorou. Deixa eu renderizar os dados em tela aqui que nem consegui tocar nisso

**Gustavo Bertolino:** Tá beleza,

**Mateus Alcova:** ainda. Acho que eu vou dar um foco aqui.

**Gustavo Bertolino:** fechou, Mat. Valeu,

**Mateus Alcova:** Fechou.

**Gustavo Bertolino:** cara.

**Mateus Alcova:** Valeu pelo papo aí. Valeu.

**Gustavo Bertolino:** Valeu,

**Mateus Alcova:** Falou. Yeah.

  
  

### **A transcrição foi encerrada após 01:40:01**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr