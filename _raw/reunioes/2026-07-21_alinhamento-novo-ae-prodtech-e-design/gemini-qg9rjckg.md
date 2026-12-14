# **ð Observações**  

 jul. 21, 2026

## **Alinhamento Novo AE \[prodtech e design\]**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [~~Rafaela Grochewski~~](mailto:rafaela.grochewski@creditas.com)

Anexos [Alinhamento Novo AE \[prodtech e design\]](https://calendar.google.com/calendar/event?eid=anNmZ21nMG9hZG9lNXM1NDhwNzBkYWZrNHNfMjAyNjA3MjFUMTMzMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - Alinhamento Novo AE \[prodtech e design\]](https://docs.google.com/document/d/1jHKGX2QiyQ43q8fQeR3cNvQki5Clp-hBNYJItagp1lU/edit)

  
  

### **Resumo**

Reunião abordou instabilidades técnicas e métricas de leads, resultando na decisão de pausar a iniciativa de débitos.  
  
**Análise de leads e instabilidades**  
Equipes investigam volumes inconsistentes de leads na nova arquitetura e falhas de ambiente causadas por mudanças em tokens JWT. Discrepâncias entre esteiras exigem isolamento técnico para correta análise de dados.  
  
**Erros e estratégia operacional**  
Debateu-se a reclassificação de erros conceituais e a implementação de retentativas para falhas externas. Decidiu-se pausar a iniciativa de débitos para integrar ativos via APIs.  
  
**Fluxos de dados e integração**  
Alinhou-se o processo de tratamento para casos de unidade federativa divergente via time comercial. Discutiu-se a necessidade de validação técnica sobre o armazenamento e consumo de dados de endereço.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Marcar Lucas Satiro: Notificar Lucas Satiro na thread do BOP sobre o baixo volume de leads.
  - \[Ronaldo Dias\] Contatar Aurélio: Marcar Aurélio na discussão sobre mudanças de token JWT em staging para buscar apoio político.
  - \[Ronaldo Dias\] Compartilhar relatório: Disponibilizar o material da base de dados com erros para o time.
  - \[Tatiana Nogueira\] Enviar Excel: Encaminhar para Ronaldo o arquivo com os percentuais de Grayzone da esteira nova.
  - \[O grupo\] Alinhar prioridades: Realizar acompanhamento com o time de motores para revisar pautas e priorização de tarefas na tarde de hoje.
  - \[Tatiana Nogueira\] Validar fluxo: Conversar com Renan para esclarecer dúvidas sobre o novo fluxo da política de contratos.
  - \[Tatiana Nogueira e Renan Santos\] Alinhar comercial: Discutir com o time comercial a viabilidade da comunicação direta com clientes durante a esteira nova.
  - \[Renan Santos\] Criar spike: Definir onde salvar e como consumir o endereço do cliente em casos de divergência de UF.
  - \[Ronaldo Dias\] Consultar Gui Henrique: Verificar com Gui Henrique sobre o mapeamento de endereços para o registro de gravame.
  - \[Ronaldo Dias\] Atualizar Trust: Obter status atualizado do time de Trust sobre as iniciativas de renda.

  
  

### **Detalhes**

  - **Volume de Leads na Nova Arquitetura**: Tatiana Nogueira informa que a equipe está investigando um volume baixo de leads na nova arquitetura, o que gerou a abertura de um chamado (BOP). Lucas Satiro comenta que, na semana anterior, houve um pico de volume, alcançando cerca de 1.100 leads, superando a expectativa de 700 a 800, enquanto hoje apenas dois leads foram registrados. Ronaldo Dias relata que o time está verificando se o problema está na esteira antiga ou na nova, considerando possíveis falhas no filtro de elegibilidade ou mudanças na política.
  - **Problemas com Tokens JWT em Staging**: Ronaldo Dias relata uma instabilidade no ambiente de staging causada por mudanças na forma de lidar com tokens JWT, implementadas por Zanon, o que impactou a capacidade da equipe de realizar testes. Ronaldo Dias pretende solicitar apoio de Aurélio para garantir que futuras mudanças nesse ambiente sejam planejadas e comunicadas com antecedência, evitando que o time trabalhe de forma reativa.
  - **Análise de Erros na Política de Contrato**: Ronaldo Dias apresenta dados sobre erros na política de contrato, indicando que 15,6% dos casos, ou 23 ocorrências, estão classificados como erro, enquanto 116 regras resultam em "Gray Zone". Os erros principais envolvem documentoscopia, débitos, biometria e situação do gravame. Ronaldo Dias propõe tratar esses erros de forma diferenciada, argumentando que a classificação como "Gray Zone" para erros conceituais não é adequada.
  - **Tratamento de Erros e Retentativas**: Há um debate sobre a estratégia de tratar erros como "Gray Zone". Ronaldo Dias sugere que erros deveriam resultar em uma mensagem de erro e possibilitar novas tentativas, especialmente em casos de instabilidade ou timeout em consultas externas, como na Zapi, problema que Lucas Satiro confirma ter ocorrido na esteira antiga. Eduardo Maçan questiona a responsabilidade pela resiliência do sistema, e Ronaldo Dias esclarece que a plataforma "Financial Risk" possui configuração de retentativa, sendo necessária uma ação com o time de motores para ajustar o comportamento e as configurações no sistema "10".
  - **Fluxo de Dados e Crio**: Lucas Satiro questiona se o fluxo de dados via Crio e APIs está impactando a análise dos motivos de rejeição e "Gray Zone". Ronaldo Dias esclarece que erros não são armazenados em cache e que é necessário isolar as execuções da política entre a esteira antiga e a nova para evitar confusão nos dados, visto que a parametrização no sistema "10" difere entre elas.
  - **Revisão de Prioridades e Iniciativa de Débitos**: Tatiana Nogueira e Ronaldo Dias discutem a priorização de tarefas com o time de motores. É decidido pausar a iniciativa de "débitos" porque a estratégia mudou para integrar os ativos diretamente nas APIs, em vez de depender da política de contrato. Os participantes concordam em agendar uma reunião para realinhar as prioridades do projeto.
  - **Processo para UF Divergente**: Tatiana Nogueira detalha o fluxo para lidar com casos de "UF Divergente", onde o time comercial entrará em contato com o cliente para obter a confirmação ou alteração do endereço da garantia. Após a captura dessa informação pelo time de formalização, o processo de política será concluído, visando remover o caso da "Gray Zone".
  - **Integração Técnica e Endereçamento**: Renan Santos levanta a necessidade de definir onde o endereço obtido pelo time comercial será salvo e como o sistema "BSP" consumirá essa informação durante o registro do gravame. Ronaldo Dias e Renan Santos discutem a necessidade de verificar com Gui Henrique se essa questão já foi resolvida na esteira antiga para evitar problemas na nova implementação.
  - **Comunicação com Clientes e Renda**: Ronaldo Dias sugere testar a comunicação via Twilio com um cliente de exemplo da nova esteira para validar a viabilidade sem causar efeitos colaterais na esteira antiga. Renan Santos expressa preocupação sobre possíveis reativações de leads antigos devido a regras de comunicação de 30 dias. Ronaldo Dias informa que o time de "Trust" possui dois desenvolvedores alocados para a questão da renda, visando aumentar as aprovações, e que o grupo buscará viabilizar essas soluções ao longo da semana.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Hsx-5cWC8VhKkg9AZoEXDxISOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis