# ð Observações  

 mai. 4, 2026

## \[Weekly\] - User Account tática

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [\[Weekly\] - User Account tática](https://calendar.google.com/calendar/event?eid=NWRxOWF2bjBvNzNpbjY1OHBkb2pyaXFyZjZfMjAyNjA1MDRUMTMwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Reunião discutiu modelos de trabalho, bloqueios com fornecedores de vistoria e o plano técnico semanal.  
  
**Discussão sobre trabalho remoto**  
Participantes criticaram a obrigatoriedade do modelo presencial e a resistência corporativa ao trabalho remoto eficiente. Consenso de que deslocamentos longos prejudicam a produtividade e a qualidade de vida.  
  
**Bloqueios na jornada vistoria**  
Equipe aguarda resposta de fornecedores para avançar com a vistoria. Decisão tomada de implementar uma versão externa via link se não houver retorno imediato.  
  
**Plano técnico da semana**  
Equipe focará na implementação de One Time Password sem senha e iniciará prototipagem para o Portal de Operações. Gestão de fornecedores será escalada se o contato atual falhar.

  
  

### Próximas etapas

  - \[Lucas Souza\] Confirmar OTP: Checar com Aurélio no canal a viabilidade da implementação do endpoint verify.
  - \[Lucas Souza\] Cobrar OTP Telefone: Fazer acompanhamento na thread e cobrar equipe sobre escrita do telefone em Alf.
  - \[Andre Da Silva Cardoso\] Sondar OTP Telefone: Ajudar Lucas a sondar o tema de desbloqueio do OTP por telefone.
  - \[Erika Miwa Takahama\] Fechar Definições: Fechar tarefas e campos editáveis para residência até quarta-feira.
  - \[Erika Miwa Takahama\] Validar Definição: Falar com Gui para validar o ponto de localização das definições.
  - \[Lucas Souza\] Cobrar Vistoria: Cobrar novamente a turma (fornecedores) por e-mail e Slack para agendar reunião de vistoria.
  - \[Lucas Souza\] Contatar Compras: Pingar Corey sobre fornecedores; acionar Núbia, pessoa de compras, se não houver resposta hoje.
  - \[O grupo\] Estruturar Spike: Estruturar spike para discutir a implementação básica do portal de operações.

  
  

### Detalhes

  - **Comentários Iniciais e Cultura de Trabalho Remoto**: Andre Da Silva Cardoso e Lucas Souza iniciaram a reunião com saudações, fazendo um breve desvio sobre sotaques e a experiência de trabalhar com pessoas de diferentes regiões do Brasil. Andre Da Silva Cardoso destacou seu apreço pela diversidade de pensamento proporcionada pelo trabalho remoto, citando uma iniciativa de EVP (Employee Value Proposition) na Globo que visava formalizar o trabalho remoto como um benefício, apesar da resistência da gerência que preferia o modelo híbrido. Eles concordaram que a resistência ao trabalho totalmente remoto, ou mesmo a exigência de um dia presencial por semana, é "bizarro" e "loucura".
  - **Desafios do Modelo Presencial e Deslocamento**: A discussão sobre trabalho presencial continuou, com Lucas Souza e Andre Da Silva Cardoso mencionando os longos tempos de deslocamento como o principal motivo de reclamação, e Andre Da Silva Cardoso notando que, muitas vezes, os proponentes do presencial moram perto do escritório. Andre Da Silva Cardoso relatou uma experiência pessoal no trânsito, comparando seu conforto no carro com o cenário "surreal" das pessoas superlotando o transporte público (BRT) no Rio, o que reforçou sua visão sobre a complexidade da situação.
  - **Status da Vistoria e Próximos Passos**: Lucas Souza informou que a \*spike\* de vistoria relacionada ao Quido foi finalizada, e a equipe está aguardando a resposta dos fornecedores para agendar a discussão sobre o tema. A sugestão imediata para preencher o tempo da equipe enquanto aguardam é trabalhar no tema "OTP passwordless", especificamente na implementação do \*endpoint\* de verificação, dependendo da confirmação de Aurélio. Lucas Souza expressou preocupação de que, se os fornecedores não derem uma resposta em breve, a equipe corre o risco de atrasar a entrega final da jornada de vistoria.
  - **Estratégia para a Jornada de Vistoria**: Se não houver progresso com os fornecedores (preferencialmente até o final do dia), a equipe deve considerar uma abordagem alternativa para a vistoria. A sugestão é implementar uma primeira versão da vistoria mais parecida com o que já existe (experiência sem ser \*embedada\*, via link externo), o que permitiria a primeira entrega do componente na nova arquitetura. Andre Da Silva Cardoso concordou que, embora essa não seja a solução ideal, pode ser o único caminho disponível, e eles devem começar a pensar em como evitar dependências de terceiros no futuro, abordando-as proativamente.
  - **Acompanhamento do OTP por Telefone**: Lucas Souza trouxe à tona a necessidade de reativar o OTP por telefone, que foi desativado anteriormente, e que depende de a equipe de \*channels\* (\*acquisition\*) começar a escrever o telefone como um método de \*login\* em Auth. Lucas Souza comprometeu-se a acompanhar a \*thread\* e pediu a ajuda de Andre Da Silva Cardoso para investigar o tema.
  - **Protótipo e Edição de Dados no Portal de Operações**: A edição de dados no Portal de Operações é outro item na fila que pode ser abordado pela equipe, desde que haja um protótipo inicial pronto. Erika Miwa Takahama explicou que as últimas semanas foram dedicadas à definição de "tarefador" e "decisão assistida" em relação ao LEP, e que esperam finalizar os requisitos de residência e campos editáveis até quarta-feira, após a validação com Gui.
  - **Dúvidas sobre o Portal de Vistoria e Terceiros**: Erika Miwa Takahama perguntou se faria sentido iniciar uma \*spike\* para o Portal de Operações focado em vistoria, já que as definições de "decisão assistida" estão mais claras. O grupo concordou que uma \*spike\* é válida para o básico, mas o avanço depende da resolução de impasses com os fornecedores, especificamente o compartilhamento de fotos e se a Planetum fornece o laudo em HTML. Lucas Souza e Andre Da Silva Cardoso expressaram frustração com a lentidão dos terceiros.
  - **Gestão de Fornecedores e Ações Imediatas**: Eles discutiram a necessidade de descobrir quem é o responsável pela gestão de fornecedores após a saída de Icuta. Lucas Souza informou que o canal de compras indicou Núbia Basso como a nova responsável, e a estratégia será fazer um último contato com Corey e, se não houver resposta hoje, acionar Núbia.
  - **Plano de Trabalho da Semana**: Lucas Souza resumiu o plano de trabalho para a semana: verificar com Aurélio se podem prosseguir com a \*spike\* de \*passwordless\* do OTP; cobrar a resposta dos fornecedores de vistoria por e-mail e Slack; e estruturar uma \*spike\* para o Portal de Operações, mesmo que aborde apenas o básico, enquanto aguardam a definição de compartilhamento de fotos e do laudo HTML da Planetum.
  - **Melhoria de Produtividade**: Andre Da Silva Cardoso finalizou a discussão lamentando a impossibilidade de implementar um esquema de "segunda em foco" (sem reuniões pela manhã) e "sexta leve" (sem reuniões à tarde), um modelo que usavam na Globo para organizar a semana e desacelerar, devido ao alto volume de reuniões recorrentes.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=3MTzEPIGUvmnOcvMBnwJDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis