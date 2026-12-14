# ð Observações  

 abr. 17, 2026

## Alinhamento Core Components l Novo Auto Equity

convidado [Lucas Souza](mailto:lucas.souza2@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Jovana Caetano](mailto:jovana.peres@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) <cintia.soares@creditas.com> [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [~~Tulio Coelho Lemos Freitas~~](mailto:tulio.freitas@creditas.com) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [Alinhamento Core Components l Novo Auto Equity](https://calendar.google.com/calendar/event?eid=MTV0NjMxZmgyOWNjaHFsMmJrOWt2YTcwcjFfMjAyNjA0MTdUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Alinhamento Core Components l Novo Auto Equity](https://docs.google.com/document/d/1AIThuhFuoMZMvcm7uLXH3AAgoN-Nszz-9KUTXP_Tu_E/edit)

  
  

### Resumo

A definição do Perfil Ouro para testes em produção e a estratégia para autoatendimento de refluxo na hub dominaram a discussão.  
  
**Definição do Perfil Ouro**  
Os critérios essenciais para o Perfil Ouro foram confirmados, incluindo veículo quitado, registrado em nome próprio, sem dívidas, e aplicante CLT do estado de São Paulo. Foi definido que os testes em produção devem aguardar a aprovação da equipe de motores, e contornos foram sugeridos para o reuso de CPF interno.  
  
**Estratégia de Autoatendimento na Hub**  
Foi discutido como tratar o refluxo na experiência do cliente, com a decisão de que a política de validação ocorrerá na hub após o OCR inicial. A hub centralizará as mensagens de erro detalhadas, direcionando o cliente de volta ao componente para refazer a ação.  
  
**Melhorias de Design e Fluxo**  
O design da hub precisa ser refeito para indicar melhor os erros e a ação pendente, e um novo design foi proposto mostrando a razão da recusa e a ação lado a lado. O desenvolvimento da hub e do fluxo sequencial será feito em paralelo no Q2, com reuso de experiências existentes sugerido para otimizar o tempo.

  
  

### Próximas etapas

  - \[Tatiana Nogueira\] Verificar Veículo: Confirmar se o carro do marido pode ser usado no teste de perfil ouro.
  - \[Ronaldo Dias\] Preparar Testes: Organizar grupo de teste, obter CPF de Rafaela Grochewski, e passar lista para Pessoal de motores. Pessoal de motores deve criar lista branca de CPFs para testes.
  - \[Guilherme Malinski\] Checar Retornos: Verificar com time o que pode ser antecipado sobre retornos de renda e residência no componente.
  - \[Tatiana Nogueira\] Alinhar OCR: Falar com Decker, possivelmente incluindo Gui, para alinhar a conexão do fornecedor OCR/AI Factory com o portal de operações.
  - \[Raul Sobota\] Refinar Hub: Alinhar com Erika Miwa Takahama sobre protótipos de refluxo e tratamento de múltiplos erros na próxima semana.
  - \[Tatiana Nogueira\] Validar B2B: Entender com Lucas, Gabriela Marques e Eduardo Maçan se B2B pode ser adiado para o final do Q3, devido à volumetria.
  - \[Tatiana Nogueira, Renan Santos\] Ajustar Roadmap: Conversar para mapear itens não implementados e ajustar o roadmap de desenvolvimento.
  - \[Tatiana Nogueira, Erika Miwa Takahama\] Mapear Ganhos: Realizar mapeamento de ganhos operacionais com os times de formalização, comercial e crédito. Compartilhar os resultados do mapeamento com o grupo.

  
  

### Detalhes

  - **Boas-vindas e Assuntos Pessoais**: A reunião começou com Tatiana Nogueira e Andre Da Silva Cardoso cumprimentando os participantes e discutindo brevemente assuntos pessoais, incluindo a saúde de Tatiana Nogueira e o hipertiroidismo suspeito, que causa queda de cabelo. Eles também conversaram sobre a amamentação e o desmame do bebê de Tatiana Nogueira, que ocorreu de forma natural, e as dificuldades que Andre Da Silva Cardoso teve com a alimentação de sua criança.
  - **Abertura da Reunião e Reconhecimento de Ausências**: Tatiana Nogueira abriu a reunião perguntando quem estava cansado e expressando sentir falta da presença de Aurelio Saraiva e Raul Sobota. Aurelio Saraiva respondeu que lamentava ter perdido o início da reunião e mencionou ter participado de reuniões que se estenderam até meia-noite.
  - **Reconhecimento do Trabalho de Aurelio Saraiva**: Rafaela Grochewski e Raul Sobota reconheceram o trabalho de Aurelio Saraiva, referindo-se a eles como uma "entidade" e a pessoa que era a solução para problemas, especialmente quando o assunto ficava sério e era escalado. Aurelio Saraiva brincou dizendo que não era um "bot".
  - **Identidade da Ferramenta de Transcrição "Claudia"**: Tatiana Nogueira iniciou a transcrição da reunião para ajudar com a ferramenta que eles estavam usando, que eles confirmaram ser "Claudia" e não "Cláudio". Gabriela Marques comentou que, por ser uma ferramenta tão boa, "tinha que ser mulher".
  - **Definição de "Perfil Ouro" para Teste de Produção**: A primeira pauta da reunião foi definir o perfil "Ouro" para testes em produção, que seriam ligados e desligados devido a feriados e fins de semana. Tatiana Nogueira tentou usar a Claudia para descrever o perfil, mas o resultado não foi satisfatório.
  - **Características Essenciais do Perfil Ouro (Veículo e Dívidas)**: Ronaldo Dias e Tatiana Nogueira definiram as primeiras características do Perfil Ouro, que incluem ter um veículo quitado, sem dívidas e registrado no próprio nome. Eles destacaram que o veículo não pode estar no nome de terceiros.
  - **Requisitos de Cadastro e Comunicação para o Perfil Ouro**: Para o cadastro, é necessário usar um e-mail que nunca foi utilizado anteriormente na Creditas, o que pode ser contornado com um recurso do Gmail (usando o sinal de mais no e-mail). O telefone e a residência também devem ser reais, e o aplicante deve ser CLT.
  - **Requisito de Renda e Localização do Veículo para Perfil Ouro**: A renda informada deve ser real para coincidir com a checagem interna do \*renditas\*. Existe a sugestão de que, para fins de vistoria, o veículo deve ser do estado de São Paulo, o que limita o público.
  - **Sensibilidade das Informações de Renda e Sugestões de Contorno**: Eduardo Maçan levantou a preocupação com o acesso às informações de renda, que não são logadas, mas ficam no registro. Ronaldo Dias sugeriu a possibilidade de pedir à equipe de "motores" para ajustar a informação de renda para evitar validações.
  - **Confirmação dos Critérios do Perfil Ouro e Regras Adicionais**: Guilherme Malinski e Ronaldo Dias confirmaram os critérios principais: veículo quitado, sem débitos, no nome do proprietário, de São Paulo (estado, não capital) e o aplicante deve ser CLT. Guilherme Malinski também mencionou que o veículo de São Paulo é um critério de segmentação inicial, mas pode ser isento pela ferramenta \*car bigidato\*.
  - **Idade Máxima do Veículo e Potenciais Testadores Internos**: Ronaldo Dias perguntou sobre a idade máxima permitida para o carro, com Guilherme Malinski sugerindo que a regra muda, mas que geralmente é até 10 anos de fabricação. Rafaela Grochewski se ofereceu para testar, pois já criou LDs pela Creditas anteriormente e é isenta de vistoria.
  - **Desafio do Reuso de CPF para Teste Interno e Contorno Proposto**: Aurelio Saraiva expressou preocupação sobre Rafaela Grochewski usar seu CPF, já que ela já fez um cadastro. Ronaldo Dias sugeriu que eles poderiam contornar essa checagem de primeiro login na PQ (Policy Query).
  - **Avanço dos Testes em Produção e Próximos Passos**: Foi decidido que os testes em produção devem aguardar a aprovação da equipe de "motores". Ronaldo Dias solicitou o CPF de Rafaela Grochewski para inclusão em uma lista.
  - **\*\*Discussão sobre Refluxo e Autoatendimento na \*Hub\*\*\***: Tatiana Nogueira levantou a próxima pauta sobre como tratar o refluxo na experiência do cliente, permitindo que eles resolvam problemas via autoatendimento na \*hub\*. A discussão envolveu a Érica e a Rafaela Grochewski, mas ainda faltavam protótipos.
  - **Estratégias de Prevenção de Refluxo e Componentes**: Os principais refluxos foram levantados, e a ideia é usar o componente de vistoria para evitar os problemas marcados em laranja. Há uma discussão em aberto sobre criar uma página de débitos separada ou incluí-la na vistoria.
  - **\*\*Validação de Documentos e Dinâmica Síncrona vs. \*Hub\*\*\***: Raul Sobota questionou se a validação dos documentos seria síncrona (imediata) ou se o tratamento do erro ocorreria na \*hub\* posteriormente. Guilherme Malinski explicou que haverá validação em dois momentos: OCR imediato para verificar o tipo de documento, e consulta à política, que dependerá da \*hub\*.
  - **Decisão sobre o Tratamento de Refluxo pela Política**: A política, que verifica o resultado final do documento (aprovado, \*G-zone\*, ou recusa), virá depois na \*hub\*. Guilherme Malinski explicou que a tentativa é resolver o máximo possível sem depender da política, mas o que depender dela ficará na \*hub\*.
  - **Integração da Política na Jornada do Cliente e Tempo de Resposta**: Erika Miwa Takahama sugeriu que a orquestração da Autopecid poderia puxar a política durante o carregamento (\*loading\*) para dar um resultado imediato. Contudo, o tempo de resposta da política é um fator crítico, já que pode levar até um minuto, o que afetaria a experiência.
  - **Autonomia da BU e Flexibilidade do Fluxo de Negócio**: Aurelio Saraiva reforçou que o componente não deve chamar a política; a BU (Business Unit) é quem deve executar isso via orquestrador, mantendo a flexibilidade para decidir se o erro será exibido imediatamente ou no final do processo.
  - **Precedente de OCR e Custos**: Eduardo Maçan mencionou uma iniciativa do AI Factory que já está usando OCR e extração de dados de documentos, com um custo de 80 centavos por execução. Tatiana Nogueira e Guilherme Malinski concordaram que essa seria uma boa alternativa se a solução do fornecedor não funcionar.
  - **Definição da Hub e Integração com Componentes**: Tatiana Nogueira e Raul Sobota iniciaram a definição de como será a conversa entre os componentes e a \*hub\* para a experiência \*web\* e, futuramente, o portal de operações. A expectativa é que a \*hub\* indique o erro e direcione o cliente de volta ao componente para refazer a ação.
  - **\*\*Estrutura da \*Hub\* e Feedback de Erro\*\***: Raul Sobota apresentou a estrutura atual da \*hub\*, com o bloco de próxima ação e a linha do tempo. Ele deu um exemplo de refluxo de comprovante de residência, mas Tatiana Nogueira sentiu falta de uma explicação mais detalhada sobre o motivo do erro e o que o cliente precisa fazer.
  - **\*\*Centralização de Mensagens de Erro na \*Hub\*\*\***: Tatiana Nogueira sugeriu que os detalhes do erro fiquem na \*hub\* para evitar modificar cada componente individualmente para tratar o refluxo. Renan Santos alertou que as mensagens de erro devem vir de uma lista fixa, usando códigos, para não expor informações confidenciais do \*birô\*.
  - **Tratamento de Múltiplos Refluxos e Navegação**: Renan Santos levantou a preocupação sobre o que acontece se houver mais de um refluxo pendente e como garantir que o cliente retorne à \*hub\* após completar uma etapa pendente. Aurelio Saraiva reforçou a necessidade de mapear códigos de erro para mensagens específicas e pensar no tratamento de múltiplos erros simultâneos.
  - **\*\*Melhorias no Design da \*Hub\* e Ações Pendentes\*\***: Raul Sobota reconheceu, com base em testes de usabilidade, que a tela precisa ser refeita para indicar melhor que houve um erro. Rafaela Grochewski explicou a lógica de design da \*hub\*, onde a setinha indica uma ação possível e a ausência dela abre um \*modal\* com mais informações.
  - **Proposta de Design Aprimorado para Refluxo**: Raul Sobota apresentou uma exploração de design que mostra o motivo da recusa e a ação a ser tomada lado a lado (ex: "Documento está fora da validade, envie um comprovante e a ação do lado"), o que foi bem recebido por Tatiana Nogueira e Aurelio Saraiva.
  - **Fluxo de Autoatendimento para Refluxo**: O fluxo definido é que alguns refluxos serão mostrados e resolvidos imediatamente no componente, enquanto outros (que dependem de análise) serão comunicados na \*hub\*, que direcionará o cliente de volta ao componente.
  - **\*\*\*Hub\* como Acompanhamento Contínuo do Processo\*\***: Rafaela Grochewski confirmou que a \*hub\* não ficará disponível apenas em caso de refluxo, mas sempre que o usuário precisar retornar à experiência, servindo como uma linha do tempo completa do processo.
  - **Pós-Assinatura do Contrato e Direcionamento para Aplicativo**: Erika Miwa Takahama sugeriu que, após a assinatura do contrato, o cliente seja direcionado ao aplicativo para acompanhamento, o que foi considerado uma boa oportunidade por Eduardo Maçan. Raul Sobota confirmou que a \*hub\* também acompanhará a liberação do crédito.
  - **\*\*Fluxo de Avanço Automático para Perfil Ouro (Sem \*Hub\*)\*\***: Renan Santos e Aurelio Saraiva discutiram que, no caso de um cliente Perfil Ouro corrigindo um único refluxo (como residência), o processo deveria avançar automaticamente, pulando a \*hub\*, para a geração do contrato, se não houver outras pendências.
  - **\*\*Paralelismo entre \*Hub\* e \*Fall\* e Próximos Passos de Desenvolvimento\*\***: Foi decidido que o desenvolvimento da \*hub\* e do \*fall\* (fluxo sequencial) será feito em paralelo no Q2. Renan Santos explicou que a tela (\*front-end\*) da \*hub\* pode ser construída primeiro, e o tratamento dos refluxos e mensagens será implementado em seguida.
  - **Sugestões de Reuso de Experiências Existentes (México e Micro-sites)**: Andre Da Silva Cardoso sugeriu que a equipe analise o \*hub\* que o México já desenvolveu e a solução de \*micro-sites\* que eles criaram para refluxos específicos, o que pode economizar tempo de desenvolvimento.
  - **Status dos Componentes (Residência, Vistoria e Renda)**: Tatiana Nogueira e Guilherme Malinski confirmaram que Residência, Vistoria e Renda estão planejados para o Q2. A equipe de Renda priorizará a solução de \*documentoscopia\* primeiro para obter ganhos.
  - **Próximos Passos: Portal de Operações e B2B**: O time planeja mapear os ganhos no Portal de Operações para o time de Formalização, Crédito e Comercial na próxima semana. Aurelio Saraiva lembrou a importância de começar a planejar a habilitação B2B para o Q3, que tem alta volumetria.
  - **Iniciativa B2B Embedada e Situação Profissional**: Renan Santos mencionou a iniciativa de aplicação \*embedada\* para parceiros como o PicPay. Guilherme Malinski perguntou se a BU enviaria a profissão, mas Renan Santos esclareceu que a LapID já contém a informação de \*status profissional\* (CLT, empresário), que é o que o \*Trust\* precisa para direcionar a experiência de comprovação de renda.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=_oMtjtX2mv1G3Kjca9xpDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis