# **ð Observações**  

 out. 5, 2026

## **\[Orchestration\] Monthly Planning**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Thiago Kido~~](mailto:thiago.kido@creditas.com)

Anexos [\[Orchestration\] Monthly Planning](https://calendar.google.com/calendar/event?eid=MGFpbzFodnJscmk0cWI0djk1cG4xYnIyczhfMjAyNjEwMDVUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[OLAAH\] Monthly Planning](https://docs.google.com/document/d/1gtYqr3tZ-ird5A60MO0XqdlBw7vIuShwAGs8yBkORzw/edit)

  
  

### **Resumo**

Planejamento estratégico trimestral apresentado com equalização de esteiras e debates sobre crédito  
  
**Metas para o Trimestre**  
Planejamento estratégico estabeleceu objetivo para atingir leads na nova arquitetura.  
  
**Análise de Crédito**  
Impasses surgiram na zona cinza devido a conflitos conceituais de originação.  
  
**Lacunas na Arquitetura**  
Discussão abordou fluxos legados e reativação para gerenciar descartes.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Impasse na soberania de políticas de preços** A equipe debateu o conflito entre a soberania da política de preços na nova arquitetura e a necessidade de simulações e sobreposições manuais de parâmetros de crédito, deixando a definição final pendente de alinhamentos adicionais.

  

## **Alinhada**

  - **Adoção de tags genéricas na LAP** O time definiu a utilização de tags genéricas na LAP para identificar leads de repetição e cross-sell sem a necessidade de criar estruturas complexas associadas a produtos específicos.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Verificar endpoint Acquisition: Validar com a equipe de Acquisition a criação do endpoint by acquisition na LAP para evitar dependência de sistemas externos.
  - \[Tatiana Nogueira\] Adicionar linha CJ Tools: Incluir Portal de Operações no roadmap logo após as melhorias do IQ.
  - \[Tatiana Nogueira\] Priorizar jornada garantidor: Atualizar roadmap antecipando o desenvolvimento da jornada do garantidor.
  - \[The group\] Discutir GR zone: Realizar reunião de alinhamento para definir o tratamento da análise de crédito sem comprometer as regras da política.
  - \[Tatiana Nogueira\] Alinhar lead de repetição: Consultar Ronaldo sobre as definições e possibilidades de reutilização de dados na jornada de leads de repetição.
  - \[Tatiana Nogueira\] Criar tags crossell: Solicitar à Transunion a criação de campos e drivers necessários para identificar leads de crossell.
  - \[Tatiana Nogueira, Marcelo Rodrigues (Marcelinho)\] Alinhar com NR: Discutir com a equipe de NR como identificar corretamente o tipo de operação para evitar inconsistências no fluxo.
  - \[Tatiana Nogueira\] Analisar Leads Revividos: Investigar e planejar o tratamento de leads revividos e do fluxo de baci fonado na nova arquitetura.
  - \[O grupo\] Apoiar Design Inicial: Colaborar com o desenho inicial e a priorização das funcionalidades para o restante do ano.
  - \[Renan Santos\] Testar Edição Dados: Realizar testes sobre os impactos da edição de dados de contato como e-mail e telefone nas fichas dos clientes.
  - \[Tatiana Nogueira\] Definir Descarte Lead: Estruturar o processo de descarte de leads com motivos específicos e a lógica de bloqueio de embargos.

  
  

### **Detalhes**

  - **Visão Geral do Fluxo e Metas para o Quarto Trimestre**: Marcelo Rodrigues (Marcelinho) e Gustavo Bertolino discutem a importância de olhar o fluxo como algo agnóstico à experiência e focado na tarefa do cliente. Tatiana Nogueira apresenta o planejamento estratégico para o quarto trimestre, estabelecendo o objetivo de atingir 90% dos leads de auto equity na nova arquitetura até dezembro, com uma meta de crédito win/d na casa dos 6%, ressalvando que o escopo e o cronograma podem sofrer alterações conforme novas demandas surgirem.
  - **Iniciativas e Épicos para Equalização das Esteiras**: Tatiana Nogueira lista os épicos essenciais para igualar a esteira atual de auto equity com a nova arquitetura, englobando melhorias de conversão, adaptação de OTP e IQ externo, jornada do garantidor, leads de repetição, migração de PQ, edição de dados e gestão de esteira. A migração de PQ prevê a criação da LAP por meio de um ponto de extremidade de aquisição (\*by-acquisition endpoint\*) sem depender de um sistema externo à plataforma.
  - **Impasse na Análise de Crédito e Zona Cinza**: Tatiana Nogueira aponta a urgência na zona cinza de análise de crédito (\*GR Zone\*) devido às originações de top-up, explicando o conflito conceitual em que a nova arquitetura considera a política soberana, enquanto a esteira antiga utilizava uma calculadora no \*core\* para simulações e preços manuais. O time de \*pricing\* discorda de abordagens que permitem sobrepor dados à política, gerando impasses sobre simulações, aprovações de pessoas politicamente expostas (\*PEP\*) e limites de alçada hierárquica por valor.
  - **Jornada do Garantidor e Integrações de Serviços**: Tatiana Nogueira e Marcelo Rodrigues (Marcelinho) debatem a jornada do garantidor, que representa cerca de 20% dos leads e exige ajustes em serviços como contratos, documentoscopia e biometria. Mateus Alcova relata que Luis, do time de \*Trust\*, já criou um link específico para biometria no novo widget, enquanto a equipe discute o vínculo por persona e o envio de contatos.
  - **Jornada de Leads de Repetição, Upsell e Cross-sell**: Tatiana Nogueira aborda a marcação de leads de repetição com tags de \*upsell\* e \*cross-sell\* para envio à política, diferenciando veículos quitados, segunda garantia e clientes retornantes. Renan Santos e Marcelo Rodrigues (Marcelinho) discutem se a identificação deve residir na LAP ou nos motoristas de dados, observando que o processo de \*cross-sell\* na esteira antiga passava por análise manual para validação de clientes com histórico de atraso.
  - **Consequências e Desafios da Edição de Dados e Troca de Garantia**: Marcelo Rodrigues (Marcelinho), Renan Santos e Tatiana Nogueira analisam as complexidades da edição de dados cadastrais—como e-mails, telefones e placas de veículos (troca de garantia)—que podem alterar o tipo de operação, convertendo-se em \*top-up\*, segunda garantia ou primeiro empréstimo. A discussão também pondera riscos de segurança e fraude na exposição acidental de informações sobre empréstimos existentes ao consultar placas em cadastros não logados.
  - **Avaliação de Lacunas e Próximos Passos na Nova Arquitetura**: Vinicius Rodrigues questiona sobre possíveis lacunas na nova arquitetura, levantando o fluxo legado de autorização telefônica (\*bacin fonada\*), o qual Marcelo Rodrigues (Marcelinho) aponta ter sido mantido anteriormente para proteger o NPS apesar do baixo volume e das limitações operacionais. Tatiana Nogueira e Marcelo Rodrigues (Marcelinho) concluem discutindo fluxos de reativação, listas de embargo e pontos de extremidade ativos (\*activ\*) para gerenciar descartes e listas de bloqueio sem o uso do \*fallback\* do \*core\*.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=PEN--U7g85aR4dbO2_pODxIROBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis