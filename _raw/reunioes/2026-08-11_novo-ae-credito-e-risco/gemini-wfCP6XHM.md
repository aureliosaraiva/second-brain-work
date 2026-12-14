# **ð Observações**  

 ago. 11, 2026

## **Novo AE - crédito e risco**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Filipe Zonatto Gusson](mailto:filipe.gusson@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com.br) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Vitor Ribeiro~~](mailto:vitor.ribeiro@creditas.com.br) [~~Gustavo Bertolino~~](mailto:gustavo.bertolino@creditas.com) [~~Silvio Luiz Gualberto Junior~~](mailto:silvio.gualberto@creditas.com) [~~Guilherme Malinski~~](mailto:guilherme.malinski@creditas.com) [~~Luiz Miguel Marques~~](mailto:luiz.marques@creditas.com) [~~Guilherme Mello Santos~~](mailto:guilherme.santos@creditas.com)

Anexos [Novo AE - crédito e risco](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjA4MTFUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### **Resumo**

Debates sobre políticas de débitos, estratégias de crédito para TOPUP e otimização da experiência em pagamentos Pix.  
  
**Arquitetura de débitos veiculares**  
Estruturar nova arquitetura para permitir que clientes com débitos veiculares sejam elegíveis sob condições específicas. Casos exclusivos seguem para quitação enquanto outros passam pelo fluxo de análise.  
  
**Estratégias de crédito TOPUP**  
Debater a necessidade de segmentação clara de leads e análise de contratos ativos na plataforma. Reforçar a importância de políticas específicas por segmento para evitar fluxos genéricos.  
  
**Melhoria jornada de pagamento**  
Investigar redução de atrito no fluxo de chaves Pix através da oferta de múltiplas opções de seleção. Analisar a implementação de indicadores de progresso para clarificar etapas.

  
  

### **Próximas etapas**

  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos e Eduardo Costa\] Ajustar politica contrato: Implementar variavel de identificacao de debitos veiculares na politica de contrato para suportar casos com multiplas restricoes.
  - \[Tatiana Nogueira\] Validar fluxo formalizacao: Aguardar o retorno de Guilherme sobre a subida do fluxo para prosseguir com a implementação.
  - \[Renan Santos\] Atualizar portal operacoes: Priorizar a exibicao dos debitos que precisam ser quitados diretamente no portal de operacoes.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Ajustar card TOP: Incluir a separacao de tipos de contrato de reestruturacao e aditivo no card de parametrização de TOP.
  - \[Renan Santos\] Definir segmentacao leads: Definir e documentar as regras de negocio para a segmentacao de leads na LP com base nas necessidades das areas.
  - \[Tatiana Nogueira\] Revisar definicoes segmentacao: Resgatar e validar as definicoes anteriores de segmentacao acordadas com as areas de formalizacao e comercial.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Ajustar regra credito: Ajustar a politica de analise de credito para ignorar contratos de inadimplencia de fatura ao comparar o contrato da campanha com o ultimo ativo.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Filtrar inadimplência: Filtrar contratos com inadimplencia de cartão na politica de concessao de topup.
  - \[Tatiana Nogueira\] Alinhar política: Alinhar com Tega a regra de oferta de topup para perfis com inadimplencia de cartao.
  - \[Flávio Costa Schechter\] Obter parecer regulatório: Obter formal de Camila Bianco sobre a cobrança de tag e viabilidade de reavaliacao de garantia.
  - \[Flávio Costa Schechter\] Agendar reunião: Puxar agenda envolvendo Lucas e Camila Bianco para retomar a decisao sobre cobranca de tag.
  - \[Tatiana Nogueira\] Consolidar dados: Consolidar numeros de conversao e sugestoes do grupo para apoiar a meta de assinaturas.
  - \[Lilian Celeguim\] Mapear aprovação: Mapear causas da baixa taxa de aprovacao em analise de renda e residencia.
  - \[Tatiana Nogueira\] Agendar fórum: Puxar forum para tratar das dificuldades em validacao de documentos e aprovacao.
  - \[Tatiana Nogueira\] Testar experiência Pix: Testar novas opcoes de experiencia na tela de Pix para a plataforma e direcionar para Erika.

  
  

### **Detalhes**

  - **Elegibilidade para Débitos Veiculares**: Foi decidido estruturar a nova arquitetura para que clientes com débitos veiculares sejam elegíveis, mesmo quando essa não é a única restrição, desde que se faça um ajuste na política de contrato. A ideia é que casos com restrições exclusivas de débitos sigam diretamente para o time de BSP para quitação, enquanto casos com restrições adicionais passem pelo fluxo de análise estruturado.
  - **Ajuste Técnico na Política de Contratos**: Eduardo Costa explicou que é necessário implementar uma nova variável que indique a presença de débitos, permitindo que a política trate casos independentemente de haver um ou mais motivos de Grey Zone. Esse ajuste permitirá que, ao derivar para a mesa, os débitos já estejam coletados e o time de formalização possa focar nos outros restritivos.
  - **Flexibilidade na Identificação de Motivos de Grey Zone**: Durante a discussão, foi debatida a necessidade de, a longo prazo, ter uma solução mais flexível para identificar todos os motivos de Grey Zone, como uma variável com lista separada por vírgulas, em vez de apenas variáveis booleanas simples, para facilitar futuras decisões automáticas.
  - **Rollout da Iniciativa de Débitos Veiculares**: Tatiana Nogueira esclareceu que o plano é iniciar com o grupo de casos onde a única restrição é o débito veicular, aguardando apenas o aval de Guilherme da formalização para prosseguir com a ativação via feature flag.
  - **Visualização de Débitos no Portal de Operações**: Ficou definido que o time deve priorizar a exibição dos débitos no portal de operações para que a equipe de formalização tenha visibilidade clara sobre o que precisa ser quitado, mantendo o alinhamento com a iniciativa de quitação em curso.
  - **Implementação de TOP (Top-up) com CCB Mãe**: O time discutiu a necessidade de habilitar o TOP para clientes que possuem "CCB mãe", o que exige ajustes na política de análise de crédito para lidar com cenários específicos, como clientes que possuem cartões de crédito.
  - **Desafios na Análise de Crédito para TOP**: Filipe Zonatto Gusson e Fernando Guimaraes De Andrade Ferreira Dos Santos destacaram um problema onde a política de crédito falha ao comparar o contrato da campanha com o último contrato ativo, especialmente quando há inadimplência de fatura de cartão de crédito.
  - **Segmentação de Leads de TOP**: Há uma necessidade de clareza na segmentação de leads (ex: reestruturação, aditivo, volta comigo, segunda garantia) na Loan Application Platform (LAP), pois atualmente a falta de diferenciação dificulta a aplicação de políticas de crédito específicas para cada caso.
  - **Definição de Regras de Negócio por Segmento**: Renan Santos reforçou a importância de definir se as segmentações devem ser tratadas como "tipos de operação" diferentes ou etiquetas adicionais, garantindo que o sistema de análise de crédito e a formalização saibam como processar cada tipo de lead.
  - **Política Diferenciada para Segmentos**: Lilian Celeguim enfatizou que a intenção é aplicar políticas distintas para cada segmento (ex: quitados, segunda garantia), evitando que todos caiam no mesmo fluxo genérico e garantindo uma análise mais precisa.
  - **Acesso a Dados Históricos via LAP**: Bruna Iosimura levantou a necessidade de que Fernando Guimaraes De Andrade Ferreira Dos Santos consiga consultar a LAP antiga para validar informações como e-mail, telefone e endereço, evitando a necessidade de revalidação de dados que o cliente já forneceu anteriormente.
  - **Estratégia para CCB Mãe e Quitação**: Eduardo Costa e Felipe Lopes Cuore alinharam que, para a nova esteira com CCB mãe, o foco será no modelo de quitação. A política deve ser ajustada para ignorar a regra do Gravame se a proposta for proveniente de uma CCB mãe, tratando-a como uma reestruturação.
  - **Mapeamento de Necessidades de Segmentação**: Luccas Speranzini sugeriu criar uma matriz completa de segmentação por área (crédito, formalização, comercial), considerando nuances como "quitados com CCB mãe ativa", para que todas as áreas estejam alinhadas sobre como proceder com cada tipo de reestruturação.
  - **Filtragem de Casos de Inadimplência**: Foi discutido que o sistema deve filtrar casos de inadimplência de cartão de crédito no momento da oferta de TOPUP, evitando que perfis de "mau pagador" sigam para análise de crédito.
  - **Visão Holística dos Contratos Ativos**: Ronaldo Dias e Luccas Speranzini propuseram que a política de crédito passe a analisar todos os contratos ativos do cliente, em vez de focar apenas no último, para evitar falhas em casos complexos com múltiplos contratos.
  - **Cobrança de Tarifas (TC e Tag) em TOPUP**: Tatiana Nogueira informou que, para o início do TOPUP com CCB mãe, a cobrança de TC está zerada. O status da cobrança de "Tag" ainda aguarda um parecer de compliance.
  - **Riscos Financeiros e Decisão de Compliance**: Luccas Speranzini expressou preocupação com a perda de receita ao zerar as tarifas. Flávio Costa Schechter comprometeu-se a buscar um posicionamento formal com Camila Bianco para definir se a cobrança pode ser implementada.
  - **Metas de Conversão e Desempenho**: Tatiana Nogueira reportou que o time está longe da meta de 550 contratos/mês. O grupo discutiu a necessidade de estratégias para melhorar a conversão, incluindo possível suporte do time comercial.
  - **Ações para Aumento de Conversão**: Felipe Lopes Cuore sugeriu que o time comercial entre em contato com os clientes para avisar que o contrato foi direcionado, uma estratégia que provou reduzir a perda de conversão em outros perfis, como o "Ouro".
  - **Problemas com Documentação de Renda e Residência**: Lilian Celeguim identificou que 50% dos casos de insucesso ocorrem porque os clientes enviam documentos incorretos (como fotos de extratos errados), sugerindo a criação de filtros ou melhores instruções para o cliente.
  - **Otimização da Validação de Pix**: Ronaldo Dias analisou que a etapa de validação de Pix causa desistências (drop-off). A equipe planeja otimizar o fluxo sugerindo as chaves (CPF, telefone, e-mail) automaticamente para reduzir a fricção na tarefa.
  - **Estatísticas atuais de uso das chaves Pix**: Ronaldo Dias apresenta os dados do período, indicando que, de 392 usuários, 45% utilizaram o CPF como chave, 38,8% usaram o telefone, 14% o e-mail e 1,8% utilizaram uma chave aleatória.
  - **Proposta de preenchimento automático do CPF e rejeição**: Tatiana Nogueira sugere que, para aumentar a conversão, o CPF do cliente seja preenchido automaticamente como a chave Pix padrão na tela, permitindo que o usuário apenas confirme ou altere o dado. Bruna Iosimura rejeita a sugestão, explicando que a empresa não pode deduzir a chave do cliente, pois usuários podem possuir contas diferentes para tipos de chaves distintas. Bruna relata um caso anterior em que a correção automática de uma chave levou ao depósito em uma conta bloqueada judicialmente, causando a retenção do valor.
  - **Consenso sobre a não automação da escolha da chave**: O grupo concorda que presumir a chave do cliente é arriscado e inadequado, decidindo que a plataforma deve exigir que o próprio usuário confirme a chave que deseja utilizar para evitar problemas com contas vinculadas.
  - **Exploração de alternativas de interface (UX)**: Tatiana Nogueira propõe adicionar uma caixa de seleção na interface para que o usuário confirme a chave Pix, mas a equipe debate formas de facilitar o processo sem induzir o usuário a erros.
  - **Proposta de exibição de múltiplas opções de chaves**: Ronaldo Dias sugere exibir as opções de chave disponíveis (CPF, telefone, e-mail) para que o usuário selecione a de sua preferência, em vez de assumir uma automaticamente. Bruna Iosimura e Renan Santos concordam em mostrar todas as opções para o usuário escolher.
  - **Validação e tratamento de erros**: Renan Santos levanta a questão sobre como proceder caso um usuário selecione um e-mail que não possua uma conta associada. Bruna Iosimura e Renan Santos confirmam que o sistema Netrin realizará a validação e, caso a chave selecionada não seja encontrada, o sistema enviará o retorno correto informando que não há conta associada, permitindo que o usuário escolha outra opção.
  - **Inclusão da chave aleatória como opção**: O grupo discute a inclusão da chave aleatória como uma quarta opção. Renan Santos defende que essa opção deve estar disponível, e Ronaldo Dias, embora inicialmente cauteloso, reconhece que é um recurso válido hoje. A equipe confirma que a validação via Netrin continuará sendo aplicada para garantir que a chave esteja vinculada ao CPF do usuário.
  - **Decisão sobre a nova experiência do usuário**: A equipe define que apresentará as quatro opções (CPF, telefone, e-mail e chave aleatória) para o usuário. Caso o usuário precise inserir um dado diferente, haverá um campo para digitação manual. Tatiana Nogueira e Ronaldo Dias decidem seguir sem a realização de um teste A/B, optando por implementar a mudança diretamente, dado que o volume de usuários é pequeno e o objetivo é priorizar a conversão.
  - **Métricas de conversão e justificativa para mudança**: Ronaldo Dias informa que, no período do dia 1º ao dia 10, houve aproximadamente 100 clientes, com 71 concluindo o processo e 29 abandonando a etapa. A equipe concorda que, por não se tratar de uma etapa que deveria ser burocrática, a alteração é necessária para entender e facilitar a jornada do usuário.
  - **Crítica à metodologia de resolução de problemas**: Luccas Speranzini expressa preocupação com a abordagem de "tentativa e erro" adotada na discussão, sugerindo que a equipe deveria compreender melhor o problema antes de implementar soluções pontuais. Renan Santos responde que as mudanças na interface serão realizadas em paralelo com a investigação contínua para entender o cenário e o motivo do abandono dos usuários.
  - **Investigação sobre clareza do fluxo (Steppers)**: Ronaldo Dias questiona se a ausência de indicadores de progresso (steppers) pode estar prejudicando a compreensão do usuário, levando-os a não saber se aquela é a etapa final ou se há processos subsequentes. A equipe concorda em investigar este ponto, reconhecendo que a alteração da interface pode ajudar a confirmar se a dificuldade reside na experiência de pagamento ou em outros fatores.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=SYUHQi6o20YvS2gUeoBlDxIWOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis