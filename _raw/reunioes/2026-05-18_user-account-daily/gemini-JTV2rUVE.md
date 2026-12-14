# ð Observações  

 mai. 18, 2026

## \[User Account\] Daily

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com)

Anexos [\[User Account\] Daily](https://calendar.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjA1MThUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit)

  
  

### Resumo

Reunião de alinhamento técnico cobrindo status de funcionalidades, decisões de design e prioridades do portal operacional.  
  
**Status de Autovist e inspeção**  
Desativação de SMS na Autovist foi orientada para alinhar o ambiente. Funcionalidade de inspeção foi aprovada após correção de credenciais.  
  
**Planejamento operacional e técnico**  
Equipe focará no portal de operações e alinhará decisões assistidas com o CJ Tools. Spike foi adiado para evitar falta de clareza.  
  
**Decisão sobre telas de erro**  
Equipe definiu o uso de telas genéricas de erro como proteção padrão. Isso evita a criação de interfaces específicas desnecessárias.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Lucas Souza\] Falar com Autovist: Entrar em contato com o time da Autovist para solicitar a desativacao do envio de mensagens SMS no ambiente de producao.
  - \[David Alves Pereira\] Enviar PR: Finalizar os testes do post de inspecao apos o almoco e enviar o pedido de revisao de codigo.
  - \[O grupo\] Compartilhar contexto: Reunir com o time de CJ Tools na quarta-feira para discutir decisoes assistidas e compartilhar o contexto obtido com a equipe.
  - \[Erika Miwa Takahama\] Finalizar tela generica: Desenvolver o layout da tela generica para estados de erro ou conclusao de capturas e enviar para os demais participantes.

  
  

### Detalhes

  - **Ausência de Thiago Kido**: Thiago Kido comunicou que precisará se ausentar hoje, por volta das 16 horas, para realizar uma ressonância magnética no joelho.
  - **Configurações de SMS na Autovist**: Thiago Kido orientou que a equipe desative os SMS na plataforma Autovist para garantir que as configurações do ambiente de produção estejam adequadas e alinhadas, evitando o recebimento de mensagens desnecessárias.
  - **Progresso na funcionalidade de inspeção**: Thiago Kido informou que o Marcelinho aprovou a inspeção e que os problemas anteriores nos pedidos de revisão, decorrentes de questões de credenciais, foram solucionados após a liberação da Autovist. David Alves Pereira relatou que testou a funcionalidade pela manhã, realizou ajustes nos erros encontrados e planeja enviar o pedido de revisão após o almoço, após validar cenários de erro adicionais.
  - **Alinhamento sobre a experiência de vistoria**: Lucas Souza informou que apresentou o planejamento para a experiência de vistoria com iFrame para a liderança de auto na sexta-feira. A liderança demonstrou estar de acordo com a proposta, mesmo ciente dos riscos e das ressalvas técnicas associadas ao uso de iFrame.
  - **Planejamento do Portal de Operações e CJ Tools**: Lucas Souza definiu que a equipe focará no portal de operações nesta semana. Na quarta-feira, Lucas Souza, André Da Silva Cardoso e Erika Miwa Takahama participarão de uma reunião com a equipe de CJ Tools para alinhar as decisões assistidas e definir como as frentes de trabalho irão colaborar.
  - **Avaliação sobre a criação de um spike**: Erika Miwa Takahama sugeriu iniciar um spike para o portal de operações, porém, Lucas Souza recomendou aguardar a reunião de quarta-feira para evitar decisões sem clareza de contexto. Erika Miwa Takahama mencionou que Kauan, do time de DevJito, possui uma documentação detalhada sobre decisões assistidas que poderá ser compartilhada após a reunião.
  - **Definição de prioridades de refinamento**: David Alves Pereira pontuou que a equipe possui três frentes para refinamento sequencial: as telas do frontend com iFrame, o backoffice de somente leitura e as decisões assistidas.
  - **Design e UX das telas de captura**: Erika Miwa Takahama apresentou o progresso das telas de captura, incluindo o carregamento do fornecedor e a função de tentar novamente em caso de falha na chamada. Erika Miwa Takahama questionou se o usuário conseguiria acessar o componente após o envio das imagens ou caso a proposta fosse cancelada.
  - **Decisão sobre telas genéricas de erro**: Erika Miwa Takahama e Thiago Kido concluíram que, como é pouco provável que o usuário acesse o componente após o envio da captura ou em casos de reprovação, a equipe utilizará uma tela genérica como proteção, dispensando a criação de interfaces específicas para cada status de resultado.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=s9spuJCWb5Rj2gSFyMiUDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis