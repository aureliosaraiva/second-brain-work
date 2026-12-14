# **ð Observações**  

 ago. 4, 2026

## **Novo AE - crédito e risco**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Silvio Luiz Gualberto Junior](mailto:silvio.gualberto@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Danilo Anastacio Da Silva](mailto:danilo.anastacio@creditas.com) [Filipe Zonatto Gusson](mailto:filipe.gusson@creditas.com) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Gustavo Bertolino~~](mailto:gustavo.bertolino@creditas.com) [~~Guilherme Malinski~~](mailto:guilherme.malinski@creditas.com) [~~Rafaela Grochewski~~](mailto:rafaela.grochewski@creditas.com) [~~Luiz Miguel Marques~~](mailto:luiz.marques@creditas.com)

Anexos [Novo AE - crédito e risco](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjA4MDRUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### **Resumo**

Reunião focada na coordenação técnica, priorização de funcionalidades do sprint e mitigação de falhas em dados.  
  
**Alinhamento técnico e sprints**  
Coordenação de CRO e dados foi estabelecida junto à priorização das demandas de renda mínima e topup. A funcionalidade de renda mínima foi publicada para validação.  
  
**Soluções para dados externos**  
Instabilidades no serviço de dados exigiram estratégias de contingência e otimização de consultas. Decidiu-se implementar uma trava de leads para evitar propostas duplicadas entre arquiteturas.  
  
**Estratégia de longo prazo**  
A internalização dos dados de vistoria foi identificada como solução definitiva para eliminar dependências e custos. Discussões sobre renovação de contrato com fornecedores seguem em andamento.

  
  

### **Próximas etapas**

  - \[Gustavo De Paschoa Nolasco De Castro\] Analisar tabelas dados: Verificar informações sobre ofertas não finalizadas nas tabelas de dados e funil. Garantir que esses registros estejam disponíveis no lake.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Responder Renda Mínima: Sanar dúvidas sobre o tema com Renan e enviar a resposta pendente.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Implementar isenção vistoria: Realizar a subida dos perfis na política conforme solicitado pelo Dalton. Concluir a tarefa até quinta-feira.
  - \[Felipe Lopes Cuore\] Abrir chamado TopUp: Formalizar a abertura de chamado para as regras de IQ externo. Garantir que as garantias sejam incluídas na leitura.
  - \[Rodrigo Silva De Carvalho\] Criar cards aditivo: Combinar os detalhes da regra de aditivo e equitativo com Tati para posterior criação dos cards na próxima sprint.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Atualizar driver Transunion: Solicitar suporte da Transunion para atualizar o driver. Coordenar com a equipe de engenharia para acompanhamento do procedimento.
  - \[Flávio Costa Schechter\] Participar reunião renovação: Comparecer à reunião com a equipe de compras para discutir a renovação contratual.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Notificar Renda Mínima: Comunicar o time assim que a funcionalidade estiver finalizada para revisão em produção.
  - \[Renan Santos\] Enviar detalhes card: Encaminhar as informações referentes ao card para Luis.

  
  

### **Detalhes**

  - **Coordenação de CRO e dados**: Gustavo De Paschoa Nolasco De Castro e Francisco Tega (Tega) alinharam a coordenação sobre o CRO, incluindo a verificação de dados de clientes que não finalizaram a oferta e a garantia de que as informações estão sendo gravadas corretamente na tabela de dados e no "lake".
  - **Sincronização da Esteira Nova e Esteira Antiga**: Francisco Tega (Tega) e Marcelo Rodrigues (Marcelinho) discutiram os ajustes necessários para equalizar a Esteira Nova e a Esteira Antiga, visando evitar falhas críticas e garantir que as alterações de política não resultem em dados incorretos.
  - **Correção de falha na política de crédito**: Marcelo Rodrigues (Marcelinho) e Francisco Tega (Tega) trataram de um caso levantado por Júlia, onde uma política de crédito aprovou incorretamente uma proposta. O problema foi identificado como uma questão na base (Bassen), que já foi corrigida na Esteira Nova.
  - **Planejamento de Sprint - Renda Mínima**: Fernando Guimaraes De Andrade Ferreira Dos Santos iniciou a discussão sobre a nova sprint, pontuando que a demanda de renda mínima é prioritária e que eles precisam esclarecer dúvidas com Renan Santos para prosseguir.
  - **Planejamento de Sprint - Isenção de Vistoria**: Fernando Guimaraes De Andrade Ferreira Dos Santos planeja iniciar o card referente à isenção de vistoria para o perfil Turbo (demanda do Dalton) nesta semana, provavelmente entre quarta e quinta-feira.
  - **Definição de regras para IQ Externo**: Felipe Lopes Cuore mencionou que as regras para IQ externo ainda não estão definidas. A equipe tem uma reunião com o time de risco na quinta-feira para tratar do assunto e, embora provavelmente não entre nesta sprint, será necessário abrir um chamado para formalização e aprovação.
  - **Priorização do projeto TopUp**: O projeto TopUp está priorizado na sprint atual, mas o time identificou a ausência de cards essenciais relacionados às regras de aditivo versus equitativo e à leitura da CCB mãe.
  - **Alinhamento sobre Aditivo e Equitativo**: Rodrigo Silva De Carvalho e Gustavo De Paschoa Nolasco De Castro discutiram a necessidade de formalizar a estratégia de negócio para diferenciar aditivo de equitativo, uma vez que a discussão anterior foi apenas superficial.
  - **Atualização do driver para leitura da CCB mãe**: Felipe Lopes Cuore esclareceu que é necessária a leitura da CCB mãe para o TopUp. Eduardo Costa confirmou que a TransUnion finalizou a entrega necessária e que resta apenas a atualização do driver do lado da empresa, o que pode ser feito rapidamente.
  - **Workflow de comunicação com TransUnion**: Eduardo Costa e Gustavo De Paschoa Nolasco De Castro alinharam que, para futuras atualizações de drivers, a equipe deve centralizar a solicitação e garantir que todos os envolvidos (engenharia, motores, etc.) sejam copiados na comunicação para manter a visibilidade do processo.
  - **Instabilidade do serviço Car Big Data**: Ronaldo Dias relatou problemas de performance com o Car Big Data, que afetaram a taxa de aprovação de isenção de vistoria. A equipe está adotando estratégias de tempo de espera e retentativas mais robustas para minimizar o impacto no funil.
  - **Estratégias de contingência para vistoria**: A equipe discutiu a dependência do fornecedor Car Big Data. André Sanches Baliulevicius e Raquel Freitas exploraram a busca por alternativas de mercado para contingência, embora reconheçam que internalizar os dados seria uma solução mais segura e estável.
  - **Otimização da consulta de dados**: Flávio Costa Schechter sugeriu explorar o uso da API bruta (2 segundos) ou da "base full" do fornecedor em vez da API completa, para verificar se isso atende aos casos de uso e reduz a latência no funil de conversão.
  - **Proposta de solução manual via Backoffice**: Felipe Lopes Cuore propôs que, em caso de falha da API, seja criada uma tarefa de backoffice para busca manual dos dados, evitando assim que o cliente precise realizar a vistoria e gerando menos fricção na jornada.
  - **Internalização estratégica de dados**: Gustavo De Paschoa Nolasco De Castro e Ronaldo Dias discutiram que internalizar os dados de vistoria permitiria rodar os processos no início do funil sem custo adicional, o que eliminaria grande parte dos problemas atuais de reprocessamento e tempo de espera.
  - **Renovação de contrato com Car Big Data**: Flávio Costa Schechter informou que a renovação do contrato com a Car Big Data ainda está em discussão, com previsão de conclusão possivelmente entre agosto e setembro, dependendo da evolução de novos produtos do fornecedor.
  - **Resolução de duplicação de leads**: Renan Santos e Felipe Lopes Cuore confirmaram que foi implementada uma trava na entrada de leads (actives) que impede a criação de propostas duplicadas entre a Esteira Antiga e a Esteira Nova, resolvendo o problema onde clientes seguiam em duas arquiteturas simultaneamente.
  - **Dívida técnica e segmentação de perfis**: Renan Santos destacou que a segmentação de perfis, especialmente para repetição, permanece como um ponto de dívida técnica que precisará ser revisto à medida que a nova arquitetura evolui.
  - **Disponibilidade da feature de Renda Mínima**: Ronaldo Dias e Fernando Guimaraes De Andrade Ferreira Dos Santos confirmaram que a funcionalidade de Renda Mínima está publicada e disponível. O time aguarda a entrada dos valores para validar a operação com o time de crédito.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Jb8ukRmSVbLv57EUzc0oDxIWOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis