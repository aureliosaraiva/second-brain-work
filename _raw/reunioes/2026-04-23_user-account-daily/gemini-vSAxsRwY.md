# ð Observações  

 abr. 23, 2026

## \[User Account\] Daily

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com)

Anexos [\[User Account\] Daily](https://calendar.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjA0MjNUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit)

  
  

### Resumo

Revisão de processos técnicos, autenticação, validação de dados e planejamento estratégico para novas ferramentas de vistoria.  
  
**Revisão técnica e autenticação**  
Implementação de assets aguarda aprovação de code review. Análise de autenticação revelou bloqueios críticos na obtenção de tokens necessários para verificação de usuários.  
  
**Investigação de validação CEP**  
Problemas de CEP no consignado indicam origem em cadastros externos. Validações externas foram descartadas na V2 de Person, direcionando investigações para fluxos de cadastro.  
  
**Modernização da vistoria**  
Decidido iniciar spikes para testar novo fornecedor de vistoria. A transição foca em integrar inteligência artificial e OCR para validar ganhos de eficiência operacional.

  
  

### Próximas etapas

  - \[Lucas Souza\] Confirmar Vistoria: Perguntar a Cláudio ou Bry sobre os casos específicos de vistoria que exigem foto do motor ou painel.
  - \[David Alves Pereira\] Aguardar Resposta: Aguardar retorno de Aristóteles referente às dúvidas sobre documentação de autenticação. Verificar como obter o proof token sem usar endpoint de autenticação.
  - \[Lucas Souza\] Notificar Equipe: Incluir Thiago e David no loop de comunicação sobre o problema de sessão de contrato com CPF inválido.
  - \[Thiago Kido\] Investigar V2: Analisar adicionalmente os endpoints específicos da V2 (contato, endereço). Verificar como a chamada de criação está chegando para tentar adiantar o entendimento do fluxo.

  
  

### Detalhes

  - **Questão da Vistoria e Fotos de Motor/Painel**: Erika Miwa Takahama perguntou a Lucas Souza sobre a necessidade de fotos de motor e painel durante a vistoria, um requisito mencionado anteriormente por uma colega. Lucas Souza afirmou que não se lembrava dos casos específicos, mas se comprometeu a perguntar a Cláudio, ou a "Bry," que é a pessoa responsável pela vistoria e que deve saber a informação. Eles concordaram que Lucas Souza iria questionar essa pessoa imediatamente para obter uma resposta sobre a exigência.
  - **\*\*Atualizações sobre o \*Code Review\* de \*Assets\*\*\***: Thiago Kido relatou que o único item em \*code review\* relacionado a \*Assets\* era a discussão anterior sobre o \*fallback\* para a V0 na V1. David Alves Pereira já mapeou e enviou os campos, e a implementação está em \*code review\* aguardando aprovação para ser lançada. A questão dos \*owners\*, que Thiago Kido enviou, depende do retorno de Manuel para saber se a equipe precisa da informação na V1 ou não.
  - **Análise do Fluxo de Autenticação**: David Alves Pereira compartilhou uma análise sobre o processo de autenticação, destacando que a tela de troca de e-mail foi temporariamente desativada. Atualmente, o fluxo envolve chamar um \*endpoint\* para obter o e-mail, chamar o \*passwordless\* para pegar um \*ticket\* e enviar o código OTP, e, subsequentemente, fazer uma chamada de autenticação para obter um \*proof token\*. O \*proof token\* é crucial para atualizar os dados de \*person\* do tipo \*personal\* como \*verified\*, pois, no fluxo atual, apenas contatos do tipo \*account\* ficam como \*verified\*.
  - **\*\*Problemas com o Novo \*Endpoint\* de Autenticação\*\***: David Alves Pereira levantou uma preocupação sobre a documentação de um novo \*endpoint\* que não pode ser usado na autenticação, o que impediria a obtenção do \*proof token\* e, consequentemente, a atualização dos dados do tipo \*personal\*. Além disso, David Alves Pereira não compreendeu como o código que o cliente recebe é validado junto com o \*verification ticket\* sem a chamada de autenticação. David Alves Pereira está aguardando uma resposta de Aristóteles para determinar se a documentação está incorreta ou se existe outro caminho, evitando o gasto de tempo em investigações sem essa informação.
  - **Discussão sobre Validação de CEP no Fluxo de Consignado**: Lucas Souza relatou que a equipe de Consignado identificou um problema na cessão de contrato, onde o CEP do cliente estava sendo alegado como inválido, levando a dúvidas sobre a responsabilidade do time de Person. Thiago Kido e David Alves Pereira concordaram que Person, especialmente na V2, não realiza validações externas para verificar se um CEP existe. Eles observaram que, se o CEP for inválido, o problema provavelmente está na origem da informação, como no \*lead form\*, que não o validou.
  - **Próximos Passos na Investigação do Problema de CEP**: Lucas Souza informou que Miriam está investigando a questão do CEP com a equipe de Cadastro para entender como o registro está sendo feito em Person. Thiago Kido planeja dar uma olhada adicional nos \*endpoints\* específicos de contato e endereço na V2 para tentar identificar como a chamada está chegando durante a criação. A investigação visa adiantar o processo, mas a próxima etapa de Lucas Souza depende do retorno de Miriam sobre o fluxo de cadastro e pós-originação.
  - **Planejamento da Próxima Discussão sobre Vistoria**: Lucas Souza mencionou que a equipe discutirá a vistoria à tarde para iniciar \*spikes\* . Eles estão discutindo com um novo fornecedor para Repossession, cujas ferramentas de vistoria são superiores aos fornecedores atuais (Autovist e Planet), incluindo validação com IA e OCR . O debate atual envolve como comparar a esteira nova com a antiga para isolar se o ganho de eficiência é devido à modernização ou à troca do fornecedor .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=jbvsW5DQfBqztZTL35BdDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis