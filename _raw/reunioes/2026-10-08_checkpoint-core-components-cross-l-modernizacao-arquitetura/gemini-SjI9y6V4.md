# **ð Observações**  

 out. 8, 2026

## **Checkpoint Core Components & Cross l Modernização Arquitetura**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) <tulio.freitas@creditas.com> [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) <andre.paz@creditas.com> [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Jovana Caetano](mailto:jovana.peres@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com.br) [Maria Moreira](mailto:maria.moreira@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Max Barroso](mailto:max.barroso@creditas.com) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) <ivan.francisco@creditas.com> [Victor Barros Maciel](mailto:victor.maciel@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Ana Brun](mailto:ana.brun@creditas.com.br) [Felipe Bergamin](mailto:felipe.bergamin@creditas.com) [Walace Silva](mailto:walace.silva@creditas.com) [Marcela Esteves Brito](mailto:marcela.brito@creditas.com) [Adrielly Pacheco](mailto:adrielly.silva@creditas.com.br) [~~Lucas Souza~~](mailto:lucas.souza2@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Miriam Komatsu~~](mailto:miriam.komatsu@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com) [~~Chinnon Santos~~](mailto:chinnon.santos@creditas.com) [~~Leonardo Cruz~~](mailto:leonardo.cruz@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Vinicius Gomes Felipe~~](mailto:vinicius.felipe@creditas.com) [~~Yasmin Alves~~](mailto:yasmin.alves@creditas.com.br) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com) [~~Natasha Barros~~](mailto:natasha.barros@creditas.com) [~~Thais Matos~~](mailto:thais.matos@creditas.com.br) [~~Julia Chiba~~](mailto:julia.chiba@creditas.com) [~~Guilherme Mello Santos~~](mailto:guilherme.santos@creditas.com)

Anexos [Checkpoint Core Components & Cross l Modernização Arquitetura](https://calendar.google.com/calendar/event?eid=aTg1M2R0dXN1bDRlcmQwN3BoZnBnamNybjlfMjAyNjEwMDhUMTMzMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Alinhamento Core Components l Novo Auto Equity](https://docs.google.com/document/d/1AIThuhFuoMZMvcm7uLXH3AAgoN-Nszz-9KUTXP_Tu_E/edit)

  
  

### **Resumo**

Reunião de alinhamento cobrindo integrações de botões e atualizações operacionais e decisões de arquitetura e migração.  
  
**Integração do Botão WhatsApp**  
Botão do WhatsApp integrado em todas as telas de experiência para estimular inteligência artificial. Topups liberados de forma controlada para evitar perdas.  
  
**Aprovações Manuais e IQ Externo**  
Decisão tomada para pautar falhas em aprovações manuais em discussão separada. Trava de elegibilidade de IQ mantida desligada na primeira habilitação.  
  
**Carteira Comercial e Migração**  
Carteira comercial em testes finais de integração. Roadmap apresentado para equalizar as esteiras até outubro com foco na migração total.

  
  

### **Decisões**

## **Alinhada**

  - **Ajuste do Histórico de Documentoscopia** O limite histórico de registro para consulta de documentoscopia anterior será estendido de 30 para 375 dias para evitar erros nos top-ups.
  - **Configuração de Tráfego para CCB Mãe** A arquitetura nova operará com 100% dos leads com CCB mãe e 1% sem CCB mãe para mitigar riscos de perda de originação em casos de greyzone.
  - **Manutenção da Trava de IQ Desligada** A trava que libera bloqueios baseados no IQ informado no lead será mantida desligada nesta primeira habilitação.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Ajustar Flag de Dados: Ajustar o sinalizador de data na política de contrato para 375 dias, permitindo a consulta do histórico de documentoscopia anterior e evitando erros.
  - \[Dalton Concencio\] Monitorar Fluxo Renda: Acompanhar de perto a execução do novo fluxo de validação de renda com o time de crédito para garantir que os casos estejam sendo processados corretamente.
  - \[Tatiana Nogueira\] Definir Prazo Greyzone: Definir a data de conclusão do desenvolvimento do tratamento para casos de Greyzone com o time responsável, visando a escala na nova arquitetura.
  - \[Tatiana Nogueira\] Discutir Integração Documentoscopia: Organizar uma reunião separada para discutir a integração de dados de documentoscopia aprovados manualmente com o objetivo de evitar dependências com a esteira antiga.
  - \[Tatiana Nogueira\] Alinhar Resumo Financeiro: Confirmar com o time comercial o alinhamento sobre a exibição de valores descontados na tela de resumo do cliente antes da subida da entrega do novo fluxo externo.
  - \[Tatiana Nogueira\] Religar Trava IQ: Reabrir o ticket para religar a trava de IQ na esteira nova após a estabilização e validação dos processos.
  - \[The group\] Cobrar Dados de Gestão: Cobrar o time de dados para a entrega dos indicadores necessários para a gestão da carteira comercial e de formalização.
  - \[Tatiana Nogueira\] Verificar Réguas CRM: Verificar com o time de CRM a situação das réguas de comunicação relacionais para garantir a transição antes do desligamento da arquitetura antiga.

  
  

### **Detalhes**

  - **Integração do Botão do WhatsApp e Status da Implementação de Topup**: Tatiana Nogueira relatou que um botão do WhatsApp foi integrado em todas as telas de experiência na segunda-feira para estimular o uso do agente de inteligência artificial, o qual transfere diretamente para um consultor caso o atendimento automatizado não consiga responder. Adicionalmente, os topups foram liberados de forma controlada, com 100% habilitados para casos com CCB mãe e 1% sem CCB mãe para evitar perdas de originação, cabendo a Fernando verificar se a subida na lista de clientes ocorreu corretamente.
  - **Ajuste na Janela de Histórico de Documentoscopia para Topups**: Tatiana Nogueira e Bruna Iosimura discutiram um erro recorrente nas consultas de documentoscopia de topup, causado pelo fato de o histórico no sistema estar restrito a 30 dias, enquanto o ciclo médio de topup varia de seis meses a um ano. Tatiana Nogueira concordou em solucionar o problema alterando uma flag no sistema para estender a consulta do histórico para até 375 dias ou mais, evitando falhas na obtenção do resultado da lapa anterior.
  - **Atualizações no Fluxo Operacional de DUT, Renda e Análise de Greyzone**: Tatiana Nogueira apresentou atualizações operacionais informando que as atualizações de DUT já estão em execução por meio de tarefas no portal de operações comerciais, e o envio de comprovação de renda foi disponibilizado para eliminar solicitações manuais via Slack. O item pendente restante é o tratamento de análise de Greyzone para Topup e Pilon, cujo desenvolvimento foi iniciado pela equipe, devendo Tatiana Nogueira confirmar uma data com o time na semana seguinte para viabilizar a escalabilidade dos topups na nova arquitetura.
  - **Aprovações Manuais de Documentoscopia e Lacuna de Integração com o Legado**: Felipe Lopes Cuore e Bruna Iosimura levantaram o problema de que 20% a 30% dos casos de documentoscopia aprovados manualmente por analistas (via Fichilon ou formalização) falham na nova arquitetura devido à restrição da política a validações automatizadas anteriores. Bruna Iosimura explicou que as aprovações manuais ficam registradas em sistemas legados como MDO ou Serasa, e não na estrutura Trust. Diante do impacto na conversão, Tatiana Nogueira decidiu pautar o tema em uma discussão separada para desenhar uma solução técnica adequada.
  - **Implementação do IQ Externo e Decisão sobre a Trava no Funil**: Tatiana Nogueira anunciou que a entrega do IQ externo, refeita para mitigar desistências de clientes pós-assinatura devido ao valor líquido recebido, tem previsão de subida entre hoje e amanhã. Paula Carolina Silva e Felipe Bergamin pontuaram que os consultores precisarão calcular manualmente os descontos de boletos, uma vez que a tela de resumo exibe apenas o valor bruto. Além disso, Tatiana Nogueira decidiu manter a trava de elegibilidade de IQ desligada nesta primeira habilitação para os clientes que não o declararam, encaminhando-os provisoriamente para a esteira antiga para testar o volume reduzido com segurança.
  - **Entrega da Carteira Comercial e Fluxos de Refluxo para Pendências Documentais**: Tatiana Nogueira informou que a funcionalidade da carteira comercial, contemplando o transbordo do agente para o consultor, está em fase final de testes de integração e deve ser disponibilizada no início da semana seguinte. Paula Carolina Silva questionou como os retornos de pendências (como formatos incorretos de renda ou residência) podem retornar à equipe comercial em vez de ficarem retidos no autoatendimento de risco. Tatiana Nogueira reconheceu que fluxos de biometria e documentoscopia ainda carecem de refluxo automatizado e planeja incorporar esses casos à carteira comercial após o lançamento para mitigar a baixa taxa de conversão na aprovação de renda, atualmente em torno de 40%.
  - **Prevenção de Riscos de Duplicidade de Esteiras e Estratégia de Migração**: Tatiana Nogueira abordou um incidente em que um cliente quase obteve o desembolso simultâneo na esteira antiga e na nova devido a uma falha na geração de fichas via MDO. Embora uma trava de criação tenha sido implementada para pausar leads na esteira antiga antes da geração da ficha, o caso específico contornou o mecanismo. Sobre os clientes de segunda garantia, Tatiana Nogueira esclareceu que eles são direcionados automaticamente para a esteira antiga para evitar conflitos de duplicidade até que a arquitetura legada seja desativada, reforçando a meta de migrar todos os perfis para a nova arquitetura até o final do ano.
  - **Roteiro de Equalização de Arquiteturas, Funcionalidades Pendentes e Regras de Comunicação**: Tatiana Nogueira apresentou o roadmap para equalizar as esteiras até outubro, priorizando o tratamento de Greyzone, a jornada do garantidor, leads de repetição, migração de PQ, edição de dados, gestão de fluxo de distrato/descarte e recursos do portal de operações de crédito e comercial. Tatiana Nogueira solicitou que as equipes de comercial e formalização revisem a lista de funcionalidades para garantir que nenhuma demanda diária tenha sido omitida. Adicionalmente, Felipe Bergamin questionou sobre as réguas transacionais e relacionais, levando Tatiana Nogueira a esclarecer que, enquanto as transacionais utilizam o Customer.IO, a frente de regras relacionais está sob a responsabilidade da equipe de CRM liderada por Aline para garantir a entrega antes do desligamento da arquitetura antiga.
  - **Alinhamento de Entregas de Dados e Encerramento da Reunião**: Tatiana Nogueira orientou os participantes a cobrarem diretamente o colaborador EV, pertencente à equipe de dados, para a obtenção dos dados necessários à gestão das carteiras comercial e de formalização. Após os alinhamentos finais, os participantes concluíram a reunião com cumprimentos mútuos.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=QqtlCnIooYcClQFIn7GEDxITOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis