# **ð Observações**  

 nov. 17, 2026

## **Novo AE - crédito e risco**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Guilherme Mello Santos](mailto:guilherme.santos@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com) [Eduardo Mallet](mailto:eduardo.mallet@creditas.com) [Vilka Beckler](mailto:vilka.beckler@creditas.com) [Julia Santos](mailto:julia.santos@creditas.com) [Natasha Barros](mailto:natasha.barros@creditas.com) [Vinny Albuquerque](mailto:marcos.albuquerque@creditas.com) [Adrielly Pacheco](mailto:adrielly.silva@creditas.com.br) [Henrique Carreira](mailto:henrique.carreira@creditas.com) [Thais Matos](mailto:thais.matos@creditas.com.br) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Fernando Guimaraes De Andrade Ferreira Dos Santos~~](mailto:fernando.ferreira@creditas.com) [~~Vinicius Rodrigues~~](mailto:vinicius.souza1@creditas.com) [~~Silvio Luiz Gualberto Junior~~](mailto:silvio.gualberto@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com) [~~Luiz Miguel Marques~~](mailto:luiz.marques@creditas.com) [~~Carolina Panissa~~](mailto:carolina.panissa@creditas.com)

Anexos [Novo AE - crédito e risco](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjExMTdUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### **Resumo**

Revisão da política de residência e alinhamento arquitetural do motor de crédito com a plataforma de precificação.  
  
**Atualização de Políticas e Fluxos**  
A equipe implementará a validação de residência por OCR para substituição da checagem anterior. O fluxo de edição de dados foi priorizado para garantir entregas antes de novas etapas.  
  
**Integração de Crédito e Precificação**  
O motor de crédito operará de forma integrada com a precificação para otimizar o cálculo de limitadores. A decisão foi manter a configuração atual de filtros e reavaliar cenários futuros.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Tratamento de alteração na atividade profissional** A necessidade de reexecutar políticas e precificação quando houver alteração de atividade profissional foi debatida, mas os gatilhos exatos e o fluxo automatizado continuam em aberto para definição conjunta.
  - **Direcionamento de casos de alto risco** A proposta de direcionar casos de alto risco e Gray Zone diretamente para o crédito na nova arquitetura foi levantada, mas a viabilidade e o fluxo definitivo necessitam de validação posterior entre os times.

  

## **Alinhada**

  - **Adoção da nova política de residência** Ficou alinhado que a chamada da política de Trust será alterada de contratos dados mínimos para a política de validação de residência com OCR assim que o time de orquestração finalizar as entregas atuais.
  - **Manutenção de tarefas apartadas para garantidor** Ficou acordado manter a política e a análise do garantidor em tarefas apartadas durante a etapa atual de desenvolvimento, avaliando a unificação futura em objeto de análise.
  - **Restrição de edição de dados cadastrais** Estabeleceu-se que a edição de dados pelo comercial fica restrita até a etapa de New Customer, passando a ser exclusiva dos analistas de formalização a partir desse ponto.
  - **Ativação parcial do filtro de limites** A equipe alinhou a ativação parcial do filtro de limites de crédito para direcionar à mesa apenas os leads que não ultrapassem o CR total.

  
  

### **Próximas etapas**

  - \[Ronaldo Dias\] Trocar política de residência: Trocar a política de validação de residência na BU de Contrato Dados Mínimos para a nova política definida. Iniciar o teste de OCR do verify para comparar com a IAFORY.
  - \[Bruna Iosimura\] Alinhar política: Alinhar os detalhes de datas para a transição da nova política de residência e validação. Realizar o alinhamento com a equipe de tecnologia.
  - \[O grupo\] Definir gatilhos de refluxo: Debater com a equipe de crédito a criação de gatilhos automáticos para refluxo em caso de mudanças de atividade profissional. Avaliar se o refluxo deve ser automático ou manual para evitar sobrecarga na mesa.
  - \[O grupo\] Otimizar fluxo de alto risco: Analisar a possibilidade de enviar casos de alto risco de KYC diretamente para crédito na nova arquitetura. Evitar processos paralelos via Slack e otimizar o fluxo de análise.
  - \[Marcelo Rodrigues (Marcelinho), Vinicius Rodrigues\] Revisar Integração: Revisar a lógica de funcionamento entre o motor de crédito e o Pricing para garantir que ambos operem em conjunto corretamente.
  - \[Julia Santos\] Ajustar Regra Alçada: Investigar a viabilidade de colocar a regra de alçada de aprovação dentro do proposal plan para evitar derivações desnecessárias.
  - \[Marcelo Rodrigues (Marcelinho)\] Ajustar Calculadora: Verificar a necessidade de ajuste na calculadora para trazer as informações de limitadores ofendidos durante as simulações.
  - \[Vinicius Rodrigues\] Confirmar débitos internos: Verificar se a equipe de mesa está ciente sobre a inclusão de débitos internos no cálculo de comprometimento de renda total.
  - \[O grupo\] Estudar Credit Limiters: Analisar o funcionamento dos limitadores de crédito na esteira nova após a ativação parcial. Definir as próximas etapas para o ajuste fino do fluxo de proposta.
  - \[O grupo\] Ajustar filtro: Corrigir o filtro de leads para garantir que apenas o CR total seja considerado no descarte automático antes do envio para a mesa.
  - \[Marcelo Rodrigues (Marcelinho)\] Ajustar métrica: Realizar um ajuste na métrica para permitir a análise detalhada do Lap ID. O objetivo é investigar casos de cardinalidade infinita.
  - \[Marcelo Rodrigues (Marcelinho)\] Treinar IA para revisão: Treinar o modelo de inteligência artificial utilizado para revisar as solicitações de pull request. O objetivo é melhorar a precisão das revisões e a entrega das métricas de observabilidade.

  
  

### **Detalhes**

**Mudança de Política de Residência**: Bruna Iosimura apresentou a necessidade de atualizar a política de residência utilizada pela unidade de negócios, substituindo a política de contratos de dados mínimos pela política de validação de residência. O problema central é que clientes não isentos passam atualmente apenas por uma validação básica de documentos via Verify Docs. Como solução, será implementada a validação por OCR para comparação com o A-Factor e avaliação de ganhos. Além disso, o próximo passo prevê a substituição da isenção de renda pela política de validação de renda, onde o Verify enviará os dados para análise na formalização sem tomar decisões automáticas diretas.

-----

**Cronograma e Priorização da Edição de Dados**: Ronaldo Dias explicou que a equipe possui capacidade limitada e está concentrada em finalizar o fluxo de edição de dados até o final do mês, de modo que a priorização da nova política de residência ocorrerá logo após essa entrega. Bruna Iosimura sugeriu e o grupo concordou que o Trust continuará chamando a política em modo \*shadow\* (A-Factor versus Verify) para permitir futuras comparações, mesmo que o resultado não seja consumido de imediato.

-----

**Referência da Política de Residência na Edição de Dados**: Dalton Concencio questionou se a mudança de referência da política de isenção de residência deveria ser refletida na edição de dados voltada ao endereço. Bruna Iosimura confirmou que todas as chamadas da política em edição de dados e novas solicitações devem ser direcionadas para a nova política unificada. Ronaldo Dias acrescentou que, por se tratar de um ponto único de chamada centralizado, a alteração abrangerá todo o fluxo após a finalização da etapa atual.

-----

**Estrutura da Política de Garantidor**: Bruna Iosimura levantou pontos sobre a complexidade da política do garantidor desenvolvida pelo motor, questionando se ela deve ser mantida separada ou integrada como um objeto de análise de contratos. Ronaldo Dias esclareceu que a adoção atual mantém uma tarefa apartada e específica para o garantidor na formalização — avaliando biometria e documentos de vínculo —, enquanto a política de contratos avalia a operação geral. Guilherme Mello Santos e Bruna Iosimura discutiram que, embora a unificação como objeto seja pertinente no futuro quando o garantidor realizar biometria e documentoscopia de forma autônoma, a separação atual faz sentido. Guilherme Mello Santos confirmou que a consulta de garantia restringe-se a verificar se o veículo está em nome do garantidor.

-----

**Desaceleração da Implementação do Garantidor**: Ronaldo Dias informou que a equipe reduziu o ritmo de desenvolvimento do garantidor para priorizar a conclusão das funcionalidades de edição de dados. O objetivo é melhorar a conversão do público atual e evitar que novos públicos com conversão naturalmente inferior sejam afetados por falhas operacionais existentes na edição de dados.

-----

**Disponibilização de Campos para Edição de Dados na Formalização**: Guilherme Mello Santos questionou o status da liberação de edição de dados para a formalização, citando apontamentos anteriores de Marcelo Rodrigues (Marcelinho) sobre telefone e e-mail. Ronaldo Dias respondeu que um pacote inicial de dados pessoais foi liberado e que a edição de dados comerciais, de renda e de endereço será disponibilizada em breve. Essa liberação conferirá autonomia às equipes comercial e de formalização para ajustar divergências em comprovantes de residência sem a necessidade de recusar a operação. Guilherme Mello Santos perguntou se todos os campos que acionam a reexecução de políticas estão mapeados, ao que Ronaldo Dias confirmou e propôs uma validação conjunta com a equipe.

-----

**Impacto da Alteração de Atividade Profissional nas Políticas**: Ronaldo Dias apresentou um caso prático sobre a alteração de dados profissionais durante a esteira — como a mudança de um cliente cadastrado como CLT/bancário para autônomo —, questionando quais etapas devem ser reexecutadas. A avaliação inicial indicava a necessidade de repetir a checagem de renda presumida, a comprovação de renda e o envio do caso para a análise de crédito. Flávio Costa Schechter e Lilian Celeguim ponderaram sobre os reflexos dessa mudança na precificação e na esteira.

-----

**Perspectivas sobre o Refluxo de Crédito por Mudança de Perfil**: Vilka Beckler argumentou que clientes autônomos possuem precificação e políticas de restritivos diferenciadas em relação a trabalhadores com atividade estável, exigindo novo cálculo. Francisco Tega (Tega) complementou que tal divergência pode resultar na recusa da proposta com base em pontos de corte específicos, sugerindo um refluxo automático para prevenir manobras e sobrecarga. Lilian Celeguim sugeriu que o motor execute a regra automaticamente para evitar burocracia e sobrecarga da mesa de crédito. Vilka Beckler lembrou que o motor de crédito já possui capacidade para processar esses perfis sem exigir intervenção manual constante.

-----

**Limitações do Motor de Crédito em Refluxos Manuais**: Marcelo Rodrigues (Marcelinho) explicou que o motor de crédito atual não recebe como parâmetro de entrada o motivo do refluxo nem a contagem de análises manuais prévias, exigindo adaptações sistêmicas. Francisco Tega (Tega) destacou a complexidade de armazenar dados em \*buffer\* para evitar novas cobranças de consultas, reforçando a importância de definir critérios claros para refluxos automáticos versus autonomia da mesa.

-----

**Integração entre Precificação e Motor de Crédito em Alterações**: Julia Santos questionou se o recálculo de valor máximo e taxa de juros após uma alteração traria dados atualizados ou anteriores. Marcelo Rodrigues (Marcelinho) concluiu que o sistema precisará obrigatoriamente acionar o motor e a precificação (\*pricing\*), visto que a precificação depende do perfil de risco gerado pela política de crédito. A decisão foi implementar inicialmente um mecanismo simplificado de derivação para recálculo, evoluindo posteriormente para a injeção dos motivos de refluxo.

-----

**Restrições de Acesso à Edição de Dados por Etapa**: Ronaldo Dias esclareceu que a edição de dados pelo comercial no visualizador de propostas é permitida apenas até a etapa de \*New Customer\*, sendo bloqueada e restrita exclusivamente aos analistas de formalização a partir desse ponto para evitar retrabalho na reexecução de validações. Bruna Iosimura perguntou qual telefone é enviado à política de contratos quando o comercial atualiza a informação, e Ronaldo Dias junto a Marcelo Rodrigues (Marcelinho) confirmaram que o sistema envia o dado mais atualizado.

-----

**Tratamento de Casos de Alto Risco e Gray Zones em New Customer**: Ronaldo Dias levantou dúvidas sobre como proceder com ocorrências de \*Gray Zone\* na etapa de \*New Customer\* (casos de alto risco de AML), que passaram a surgir em baixo volume. Lilian Celeguim e Guilherme Mello Santos explicaram que esses casos atualmente vão para a formalização e exigem um comitê com crédito via Slack. Guilherme Mello Santos defendeu que a nova arquitetura encamine tais casos diretamente à equipe de crédito para eliminar fluxos paralelos e ineficiências.

-----

**Arquitetura de Precificação e o Papel do Proposal Plan**: Gustavo De Paschoa Nolasco De Castro, Marcelo Rodrigues (Marcelinho) e Marcelo Lucio Onofre Nogueira discutiram o fluxo de encaminhamento para análise de crédito e a etapa de \*Proposal Plan\*, responsável por consultar a precificação (\*pricing\*) e verificar a existência de parcelas válidas. Marcelo Rodrigues (Marcelinho) explicou que, caso nenhuma parcela atenda aos limites estabelecidos pelo motor, o \*lead\* é descartado automaticamente na esteira. Gustavo De Paschoa Nolasco De Castro pontuou que esse descarte gera um ponto cego nas análises de funil do motor, o que foi corroborado por Marcelo Lucio Onofre Nogueira, que esclareceu que a visão completa do funil requer o cruzamento de dados da esteira com os do motor.

-----

**Tratamento de Limites e Ofertas Inválidas na Esteira**: Julia Santos sugeriu incorporar regras de alçada diretamente no \*Proposal Plan\* para evitar descartes automáticos e permitir que a mesa de crédito avalie exceções ou realize contraofertas. Vilka Beckler argumentou que os cálculos de \*pricing\* já esgotam as possibilidades de limite disponíveis para o perfil, tornando desnecessário o encaminhamento à mesa em casos onde não há limite, ressalvadas mudanças estruturais de perfil.

-----

**Princípios Arquiteturais entre Motor de Decisão e Plataforma de Precificação**: Marcelo Lucio Onofre Nogueira reiterou a premissa arquitetural de que o motor de decisão deve limitar-se à tomada de decisões, enquanto a simulação e a formulação de contraofertas pertencem à plataforma de precificação (\*Pricing\*), que concentra os algoritmos e limitadores aplicáveis. Gustavo De Paschoa Nolasco De Castro questionou se inserir regras de comprometimento de renda fora do motor violaria tal premissa, gerando debate sobre a separação de responsabilidades.

-----

**Alinhamento Técnico sobre o Funcionamento Conjunto de Risco e Precificação**: Julia Santos e Vilka Beckler argumentaram que a tomada de decisão assertiva pelo motor exige que risco e precificação operem de forma integrada, apontando que o motor opera atualmente com valores nulos em determinadas etapas, gerando falsos positivos. Marcelo Rodrigues (Marcelinho) reconheceu a necessidade de ajuste e detalhou uma proposta de evolução onde o motor gera um dossiê com limites e parâmetros operacionais sem emitir a decisão final imediata, permitindo que etapas subsequentes avaliem os débitos e validem os limites antes do encaminhamento ou descarte do caso.

-----

**Divergências Técnicas sobre Endpoints Max e Simple na Consulta de Limites**: Vinicius Rodrigues, Marcelo Rodrigues (Marcelinho) e Marcelo Lucio Onofre Nogueira discutiram divergências técnicas no uso dos \*endpoints\* de cálculo (\*Max\* versus \*Simple\*). Vinicius Rodrigues apontou que o endpoint \*Max\* retorna apenas ofertas válidas e omite quais limitadores foram violados, ao contrário do \*Simple\*, que retorna todas as ofertas para filtragem sistêmica. Diante da incompatibilidade da lógica apresentada com o funcionamento do \*Max\*, Marcelo Rodrigues (Marcelinho) concordou que a equipe precisará revisar o desenho técnico da solução e ajustar a calculadora para assegurar o tratamento adequado dos limitadores excedidos.

-----

**Funcionamento dos Limitadores e Algoritmos de Chute**: Marcelo Rodrigues (Marcelinho) e Marcelo Lucio Onofre Nogueira discutem como o algoritmo de pricing utiliza limitadores como \*guardrails\* em um processo de chute, freando caso não consiga atingir o valor exato sem ultrapassá-los. Marcelo Rodrigues (Marcelinho) aponta que o limitador simples serve apenas para cálculo e verificação de estouro, enquanto o Grazon descarta o lead quando não há oferta disponível.

-----

**Identificação de Causa Raiz e Parâmetros de Saída**: Marcelo Lucio Onofre Nogueira explica que algoritmos de chute podem estourar limitadores diferentes em tentativas distintas, dificultando a identificação exata da causa raiz, embora seja possível rastrear problemas originados no Bassem. Marcelo Rodrigues (Marcelinho) destaca que o motor precisa fornecer outputs claros, definindo se a proposta está aprovada, reprovada (descartada) ou em zona cinzenta (\*gray zone\*), sendo esta última direcionada obrigatoriamente para a mesa de crédito.

-----

**Alinhamento Arquitetural entre Análise de Crédito e Motor**: Marcelo Lucio Onofre Nogueira propõe estruturar o fluxo para integrar o cálculo de limitadores e a política de crédito sem sobrecarregar o motor com regras de simulação desnecessárias. Marcelo Rodrigues (Marcelinho) concorda que o motor deve apenas fornecer os parâmetros de saída definidos pela política, enquanto a busca por preços e loops de preço fica a cargo de uma solução compartilhada entre a esteira e o pricing.

-----

**Orquestração de Workflows com o Motor Assertive**: Marcelo Lucio Onofre Nogueira detalha a utilização do motor Assertive para orquestrar fluxos no produto topup, permitindo empregar o método simples, valor máximo com o prazo solicitado pelo cliente, ajuste de prazo até o máximo, ou prazo máximo com valor máximo. O motor retorna \*workflow handles\* que estruturam a esteira com base em suas respostas, conferindo autonomia ao motor e direcionando o uso para o Assertive.

-----

**Geração de Contrapropostas e Ajuste de Prazos**: Marcelo Lucio Onofre Nogueira explica que a contraproposta via Assertive permite esticar o prazo (até 60 parcelas) para encontrar um valor máximo quando o prazo inicial solicitado pelo cliente estoura algum limitador. Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues apontam preocupações quanto à compatibilidade das calculadoras simples com essas contrapropostas e à experiência na apresentação das ofertas.

-----

**Implementação de Simulações e Alinhamento com a Mesa**: Marcelo Lucio Onofre Nogueira relata que no topup foram realizadas quatro chamadas no Assertive com prazos diferentes para gerar contrapropostas, gerando inicialmente certa confusão no time de mesa devido à discrepância entre o prazo consultado e o proposto. Marcelo Rodrigues (Marcelinho) sugere reduzir o valor limite e aumentar os prazos para encontrar uma proposta viável que respeite os limitadores antes de acionar a calculadora simples.

-----

**Configuração de Valores Máximos e Salvamento na LAP**: Marcelo Lucio Onofre Nogueira explica que no topup é executada uma simulação com valor máximo e prazo máximo de 60 parcelas, salvando um identificador de máximo (\*max conditions\*) na LAP para permitir a navegação do cliente mantendo o uso do Assertive. Marcelo Rodrigues (Marcelinho) reforça que o objetivo é enviar leads à mesa mesmo batendo em limitadores, desde que o motor indique que a mesa possui capacidade de \*override\*, como no caso do LTV.

-----

**Validação de Crédito Total (CRT) e Débitos Internos**: Marcelo Rodrigues (Marcelinho) esclarece que, caso o limitador de crédito total (CRT) estoure o limite, o lead deve ser descartado imediatamente sem envio à mesa, devido a regras de mercado que vedam aumentos de limite do Bassem. Marcelo Lucio Onofre Nogueira acrescenta que o CRT também valida contratos internos da Creditas, somando-os ao valor do Bassem para calcular o comprometimento de renda total por meio da coleta de dados da ferramenta RDA.

-----

**Habilitação Parcial de Filtros e Fluxo Pré-Mesa**: Vinicius Rodrigues aponta que, na implementação atual, o sistema rejeita leads sem valor máximo liberado pelo pricing, tornando a regra do Bassem redundante na prática, mas permitindo ativar o filtro parcial para encaminhar à mesa apenas leads sem comprometimento excessivo de CRT. Marcelo Rodrigues (Marcelinho) confirma que a chamada para o pricing atua como um \*proposal plan\* para filtrar o volume antes de direcionar à mesa.

-----

**Aprimoramento dos Logs de Erro e Resposta do Pricing**: Marcelo Lucio Onofre Nogueira propõe sumarizar as respostas de erro do pricing para detalhar a causa raiz dos chutes e os limitadores ofendidos, facilitando a análise. Marcelo Rodrigues (Marcelinho) reforça que o intuito é filtrar o envio à mesa verificando a existência de propostas viáveis, e Vinicius Rodrigues confirma o uso do Max para dar suporte a essa dinâmica.

-----

**Comparação com a Esteira Antiga e Casos de Ouvidoria**: Vinicius Rodrigues questiona se a esteira antiga possuía mecanismo similar, concluindo que o pricing operava de forma distinta sem validar limitadores na ponta. Marcelo Rodrigues (Marcelinho) e Vinicius Rodrigues discutem o tratamento de casos de ouvidoria, concordando que tais leads não podem ser descartados automaticamente para evitar impactos negativos no NPS.

-----

**Contexto Histórico de Arquitetura e Confiabilidade de Dados**: Marcelo Lucio Onofre Nogueira aponta que aplicações legadas como BSP e payments sofriam com dados inseridos incorretamente na originação, duplicando chamadas ao pricing pela falta de confiança na esteira. Marcelo Rodrigues (Marcelinho) destaca que a nova esteira agrega valor ao executar a análise de crédito antes dos limitadores de pricing, embora demande ajustes contínuos de alinhamento.

-----

**Tratamento de Exceções e Controle de Volume na Mesa**: Marcelo Rodrigues (Marcelinho) sugere o uso de uma flag de ouvidoria para ignorar regras automáticas e direcionar casos específicos diretamente à mesa. Após debater se o filtro de limites deve ser mantido para controlar o volume enviado à mesa, Marcelo Lucio Onofre Nogueira e Marcelo Rodrigues (Marcelinho) decidem manter a configuração atual e reavaliar cenários específicos futuramente.

-----

**Apresentação de Novo Dashboard de Funil no Mixpanel**: Marcelo Lucio Onofre Nogueira apresenta um novo dashboard estruturado no Mixpanel para o funil de restauração, detalhando etapas como análise de crédito, biometria, termos, cliques mortos e métricas de frustração do usuário extraídas do front-end. Marcelo Rodrigues (Marcelinho) elogia a iniciativa e ressalta a utilidade dos filtros por LAP ID para rastrear ocorrências específicas.

-----

**Encerramento da Reunião e Revisão de Código**: A reunião é finalizada com agradecimentos mútuos entre Marcelo Rodrigues (Marcelinho), Marcelo Lucio Onofre Nogueira e Vinicius Rodrigues, acompanhados de breves comentários sobre os desafios nas revisões de código de \*pull requests\* e o uso de ferramentas de inteligência artificial.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=1y1YlD8fOGrS88ehqCBbDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis