# **ð Observações**  

 jun. 30, 2026

## **Alinhamento Semanal**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [Alinhamento Semanal](https://calendar.google.com/calendar/event?eid=MGN1dGdtbHVjZ2Q5cG1xcm9zbHQ5YWFzY2hfMjAyNjA2MzBUMTMwMDAwWiBhbmEubHVjaWFAY3JlZGl0YXMuY29t) [Notas - Alinhamento Semanal](https://docs.google.com/document/d/1TXdOGC6ZBqOiklA-6MShLadtA8oG-Nj7sLuEx2fpHe0/edit)

  
  

### **Resumo**

Revisões operacionais, incidentes técnicos e metas de modernização estratégica definiram o alinhamento da equipe para o semestre.  
  
**Ajustes operacionais e incidentes**  
Equipes devem organizar revisões antecipadamente com roteiros estruturados. Incidentes no componente de decisão evidenciaram a necessidade urgente de segregação de infraestrutura por produto.  
  
**Estratégia de modernização tecnológica**  
Metas de modernização focam na migração de jornadas para novas plataformas até o fim do ano. A implementação do orquestrador Temporal IO é fundamental para Consignado.  
  
**Alinhamento de projetos futuros**  
Prioridades como o programa de motoristas BNDES e a adoção de inteligência artificial foram definidas como foco imediato. A equipe busca consistência entre escopo técnico e prazos.

  
  

### **Próximas etapas**

  - \[Leandro Zacarias\] Alinhar com Anderson: Realizar alinhamento com Anderson sobre os temas pendentes. Informar Rodrigo Silva De Carvalho sobre o resultado da conversa após o contato.
  - \[Leandro Zacarias, Rodrigo Silva De Carvalho\] Compilar pos mortes: Criar página detalhada com a compilação dos pos mortes de todas as areas envolvidas. Colaborar entre si para consolidar as analises e garantir a visibilidade dos pontos de melhoria.
  - \[Rodrigo Silva De Carvalho\] Apresentar Gemude: Apresentar o modelo Gemude durante a proxima reunião semanal. Utilizar a apresentação de suporte para desenvolver discussões sobre o tema com os participantes.
  - \[O grupo\] Revisar Arquitetura: Realizar reunião com a presença de Aurelio para nivelar conceitos de LAP, Pricing e Proposal. Estabelecer e documentar os novos padrões de arquitetura para circulação entre as equipes.
  - \[Rodrigo Silva De Carvalho, Leandro Zacarias, Maria Luía\] Discutir Escopo Q3: Discutir o planejamento do terceiro trimestre sobre benefícios e consignado para alinhar expectativas antes de trazer as áreas de produto para a discussão.
  - \[O grupo\] Compartilhar Desafios IA: Compartilhar as dificuldades e os motivos da baixa adesão da Inteligência Artificial em suas respectivas equipes para fundamentar os indicadores de progresso.

  
  

### **Detalhes**

  - **Organização das Reviews e Preparação da Equipe**: Leandro Zacarias e Rodrigo Silva De Carvalho discutiram a dificuldade em realizar as reviews de projeto, citando problemas de agendamento e falta de preparo dos participantes, o que torna as reuniões ineficientes. Foi consensuado que, para as próximas reuniões, a equipe deve se organizar com antecedência, criando roteiros e gravando evidências, evitando que a review pareça um primeiro encontro entre as áreas.
  - **Pós-Mortes e Cronograma de Apresentações**: Ana Lucia definiu que Leandro Zacarias ficará responsável por compilar um grande relatório de pós-mortes para identificar melhorias em cada área. Ficou decidido que a apresentação sobre o modelo de "Gemude" será adiada para a próxima semana, permitindo a participação de outros membros da equipe como Eduardo e Aurélio, enquanto as discussões sobre o pós-morte do evento de sexta-feira continuarão em andamento.
  - **Incidente de Consignado e Carga no Crivo**: Ana Lucia e Rodrigo Silva De Carvalho debateram o incidente ocorrido na sexta-feira, atribuindo a instabilidade a um conjunto de fatores, incluindo o volume de chamadas para o componente Crivo (Decision Engine). Leandro Zacarias pontuou que o sistema não possui proteção adequada contra picos de volume, e Rodrigo Silva De Carvalho ressaltou que, tecnicamente, o Crivo deveria suportar a demanda, mas novos cenários de erro surgiram, pegando a equipe de surpresa.
  - **Renovação de Contrato e Infraestrutura**: Ana Lucia expressou preocupação com a qualidade da arquitetura de infraestrutura do fornecedor, dado o aumento de custos previsto na renovação do contrato. Foi destacado como um problema crítico a remoção automática de máquinas do balanceador, uma funcionalidade solicitada há dois anos e que agora tem previsão de entrega para o primeiro trimestre de 2027, o que a liderança considerou inaceitável.
  - **Estratégia de Segregação de Infraestrutura**: Rodrigo Silva De Carvalho propôs que a segregação da infraestrutura por produto é o caminho ideal para mitigar impactos de instabilidade, embora a TransUnion ainda não tenha apresentado uma solução definitiva. O grupo concordou que, enquanto não houver solução técnica, é necessário reforçar o processo com a criação de salas de guerra durante períodos críticos, como a abertura de competência da Data Prévia.
  - **Incidentes Operacionais Adicionais**: Leandro Zacarias relatou outros 15 incidentes ocorridos simultaneamente, incluindo discrepâncias entre ambientes de teste (staging) e produção da Data Prévia, erros em CNPJs alfanuméricos e falhas nas regras de garantia. O grupo confirmou que ajustes foram feitos para corrigir o valor das garantias em relação ao empréstimo, mitigando os problemas pontuais.
  - **Melhoria na Comunicação de Mudanças de APIs**: Ana Lucia sugeriu que, para evitar surpresas futuras, a organização deve estabelecer um canal ou procedimento para notificar mensalmente as áreas sobre suspensões de APIs ou mudanças de volumetria pela Data Prévia, visando maior prontidão dos times.
  - **Problemas de Pricing e Correlação de LAPs**: Leandro Zacarias levantou um problema técnico no "teto de 199", onde há um desencontro entre a proposta enviada à Data Prévia e as condições recebidas, possivelmente devido à confusão entre IDs de proposta e LAP (Loan Application). Ana Lucia sugeriu adiar o aprofundamento técnico, mas reforçou a necessidade de discutir os conceitos de LAP e Pricing com Aurélio na semana seguinte para alinhar a estratégia de criação dessas entidades.
  - **Índices de Modernização (OKRs)**: Ana Lucia apresentou o índice de modernização, detalhando as metas de migração de jornadas para Auto e Home Equity. Foi reportado que a meta de 1% de "first load" no Q2 para Auto não foi atingida, mas a expectativa para o Q3 é de 30%, visando 90% até o fim do ano.
  - **Evolução da Plataforma em Home Equity e Consignado**: A equipe discutiu que, para Home Equity, a modernização será gradual, com meta de 5% até o fim de 2026, enquanto Consignado já utiliza a nova plataforma, mas precisa adotar o componente de orquestrador (Temporal IO) para atingir 90% de conformidade com a nova arquitetura este ano.
  - **Metas de Seguros e Gestão de Conteúdo**: Ana Lucia informou que a modernização de seguros está atrasada, com expectativa de migrar toda a plataforma de cotação até o final do ano. Além disso, o projeto de consolidar 300 CMSs em uma ferramenta moderna foi destacado como essencial para a aquisição de leads e visibilidade da marca.
  - **Volume de Reestruturação de Contratos**: Foi discutido que as reestruturações de Auto Equity e Consignado representarão 90% do volume na nova plataforma, com 17% previsto para o Q3, ressaltando a importância estratégica dessa migração para a eficiência operacional.
  - **Alinhamento de Roadmap de Q4**: Rodrigo Silva De Carvalho questionou a entrada do Home Equity no planejamento de Q4, visto que o foco estava em Auto e Consignado. Ana Lucia esclareceu que é necessário aprofundar com a equipe de produto para entender a viabilidade técnica, pois a prioridade atual é o Auto.
  - **Sinergia entre Benefícios e NR**: A equipe discutiu a necessidade de unir as frentes de benefícios e NR (Novas Renegociações) para alinhar a estratégia de renegociação no Consignado. Ficou decidido que Leandro Zacarias e Maria Luísa trarão clareza sobre o escopo de Q3 e as restrições técnicas em uma reunião preliminar, para depois alinhar com a liderança de produto.
  - **Programa "Móvel" (BNDES)**: O grupo abordou o programa BNDES para motoristas de aplicativo, expressando preocupação com a incerteza do escopo e o prazo rigoroso até 15 de setembro. Ana Lucia classificou a iniciativa como uma "aposta" e defendeu que a equipe execute com o mínimo de esforço possível, focando em um lançamento rápido sem complexidade excessiva.
  - **Alinhamento do Programa FinCore**: Rodrigo Silva De Carvalho e Ana Lucia discutiram a confusão de escopo entre diversas frentes de trabalho, incluindo o programa "FinCore". Ana Lucia planeja alinhar as expectativas com Igor e Ricardo para garantir que a proposta final de capacidade e prazos seja consistente com a realidade técnica do time.
  - **Adoção de Inteligência Artificial**: Ana Lucia reforçou a importância da meta de 100% de adoção de IA até o final de junho . Foi solicitado que, caso existam times com desempenho abaixo do esperado, as lideranças apresentem justificativas fundamentadas para essa defasagem, em vez de apenas ignorar a métrica .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Wzuas-jkQJX2ETAtIb6JDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis