# ð Observações  

 mai. 11, 2026

## \[User Account\] Daily

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com)

Anexos [\[User Account\] Daily](https://calendar.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjA1MTFUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit)

  
  

### Resumo

Revisão do status do ATP, refinamento estratégico e alinhamento sobre dependências com Autovist e Planetum.  
  
**Status ATP e Refinamento**  
Desenvolvimento do ATP progride com validação inicial de autenticação e planejamento de testes adicionais. Proposta de pré-refinamento visa mapear requisitos pendentes e organizar responsabilidades das equipes.  
  
**Integração Autovist e Credenciais**  
Definida solicitação de criação de produtos em ambiente de homologação e resolução de erros no portal. Decidido replicar configurações existentes no perfil de usuário para gerenciar múltiplos produtos.  
  
**Estratégia Planetum e Nimblu**  
Implementação de funcionalidade via chave de controle prioriza Autovist diante da ineficácia de comunicação da Planetum. Formalização contratual com a empresa Nimblu prossegue para facilitar integrações futuras via interface de programação de aplicações.

  
  

### Próximas etapas

  - \[David Alves Pereira\] Testes ATP: Realizar testes adicionais na ATP do app utilizando 2 novos leads. Após concluir os testes, mover o item para Code Review.
  - \[Erika Miwa Takahama\] Revisar Dúvidas: Analisar as dúvidas enviadas por David no Core Component Prodtech sobre vistoria. As sugestões incluem adicionar um botão fora do iframe e iniciar um pulling.
  - \[Lucas Souza\] Formalizar Pedidos: Enviar email à Autovist solicitando a criação de produtos em staging e o reparo do portal de homologação (erro 500). Incluir questões sobre credenciais de analistas e replicar a sequência de fotos existente.
  - \[Lucas Souza\] Validar Estratégia: Validar com a equipe a proposta de priorizar o desenvolvimento usando apenas a Autovist. Manter a Planetum para uma fase 2 posterior à obtenção de todas as respostas necessárias.
  - \[Lucas Souza\] Contrato Nimblu: Puxar a formalização com Edu para avançar na contratação da Nimblu. Falta a assinatura do contrato.

  
  

### Detalhes

  - **Atualização de Tarefas e Testes do ATP:**:  David Alves Pereira confirmou que está testando a funcionalidade do ATP e conseguiu validar o primeiro caso de uso com sucesso, com o fluxo de autenticação funcionando corretamente e validado. Eles mencionaram a obtenção de informações com Renato para navegar pelo fluxo de Autocut, como a criação de um lead. David Alves Pereira planeja realizar mais testes com mais dois leads e, em seguida, mover a tarefa para revisão de código (Code Review), indicando que o desenvolvimento está quase finalizado.
  - **Proposta de Pré-Refinamento Semanal:**:  Thiago Kido sugeriu realizar um pré-refinamento antes da sessão de refinamento de hoje, com o objetivo de mapear as definições existentes e identificar o que está faltando para as equipes Autovist e Planetum. A intenção é definir o que pode ser desenvolvido imediatamente, o que requer aprovação de outras partes (como Aurélio ou Autoequity), e levar os tópicos para discussão no refinamento das 17h, definindo as responsabilidades para cada item. Lucas Souza e Andre Da Silva Cardoso concordaram que o pré-refinamento é uma abordagem que faz sentido.
  - **Pontos de Atenção para a Vistoria da Autovist:**:  David Alves Pereira levantou três pontos importantes, começando com a necessidade de solicitar à equipe da Autovist a criação de um produto em ambiente de 'staging' para permitir a realização de testes. O segundo ponto é a sugestão de Renan de adicionar um botão fora do iframe para o cliente confirmar o fim da vistoria, o que evitaria o \*polling\* contínuo para sempre, sendo que, neste caso, o cliente seria obrigado a clicar no botão. Um terceiro ponto discutido foi a funcionalidade de vistoria da Autovist, que opera apenas em dispositivos móveis, levantando a necessidade de definir o que será apresentado aos clientes que acessam via web, como a opção de fornecer um QR Code para acesso via celular, conforme sugerido por Erika Miwa Takahama e Lucas Souza.
  - **Coordenação com a Autovist para Homologação e Credenciais:**:  Lucas Souza confirmou que solicitarão à Autovist a criação de produtos em homologação, utilizando o nome sugerido por Thiago Kido, para permitir o teste imediato da inspeção. Eles também pediram a resolução de um erro 500 no portal de homologação. Thiago Kido informou que a Autovist provavelmente gerará novas credenciais, pois existem credenciais separadas para o portal da Autovist para Autovin e, presumivelmente, para a Autoequity. David Alves Pereira levantou uma dúvida sobre como um analista que trabalha em ambos os produtos acessaria o portal com credenciais diferentes.
  - **Resolução de Dúvidas sobre Credenciais e Permissões:**:  David Alves Pereira e Lucas Souza discutiram o gerenciamento de credenciais da Autovist para diferentes produtos, como Auto Fin e Autoequity, e a possibilidade de o controle de permissões ser ativado no perfil do usuário. Lucas Souza planeja formalizar por e-mail a dúvida sobre como o acesso de um analista seria gerenciado entre os diferentes portais. Thiago Kido sugeriu que a Autovist pode manter o que existe hoje e simplesmente criar o novo produto dentro do mesmo perfil de usuário, replicando a sequência de fotos. Lucas Souza informou que pedirá à Autovist para replicar a configuração existente, alterando apenas o nome do produto.
  - **Estratégia de Desenvolvimento e Dependência da Planetum:**:  David Alves Pereira levantou a preocupação com a falta de respostas da Planetum após a reunião, que prometeu retornar com informações sobre várias questões. Eles sugeriram que, para dar início ao desenvolvimento, poderia ser implementada uma \*feature flag\* que priorize o lançamento com a Autovist e adapte a integração com a Planetum em uma segunda fase, quando as respostas necessárias estiverem disponíveis. Lucas Souza e Andre Da Silva Cardoso concordaram com a proposta, observando que há um sentimento compartilhado de que a Planetum está sendo ineficaz nas comunicações e que os participantes da reunião pareciam desinteressados.
  - **Avanço com a Contratação da Nimblu:**:  Lucas Souza informou que eles tiveram uma conversa com a Nimblu para avançar em sua contratação e que o serviço da Nimblu utiliza APIs, o que facilitaria muito o desenvolvimento. Embora a Nimblu não faça parte da vistoria V0 ou V1, Lucas Souza fará a formalização com Edu para dar andamento à assinatura do contrato. Lucas Souza mencionou que, com a Nimblu, a Planetum seria a provável integradora.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=s-882UrbnkJoOpY7McIaDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis