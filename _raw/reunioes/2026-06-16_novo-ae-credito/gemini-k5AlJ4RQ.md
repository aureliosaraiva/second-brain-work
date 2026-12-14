# ð Observações  

 jun. 16, 2026

## Novo AE - crédito

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Silvio Luiz Gualberto Junior](mailto:silvio.gualberto@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Filipe Zonatto Gusson](mailto:filipe.gusson@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [~~Gustavo Bertolino~~](mailto:gustavo.bertolino@creditas.com) [~~Vinicius Rodrigues~~](mailto:vinicius.souza1@creditas.com) [~~Guilherme Malinski~~](mailto:guilherme.malinski@creditas.com) [~~Rodrigo Silva De Carvalho~~](mailto:rodrigo.carvalho1@creditas.com)

Anexos [Novo AE - crédito](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjA2MTZUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### Resumo

A equipe alinhou processos de integração técnica, automação de topup e padronização de scripts para melhor eficiência.  
  
**Integração de Sistemas Técnicos**  
A centralização dos drivers visa eliminar a fragmentação de dados e otimizar as consultas de sistemas. A automação total do fluxo de topup é o objetivo central para reduzir exceções manuais.  
  
**Padronização de Scripts**  
O time decidiu implementar um padrão de nomenclatura nos scripts de elegibilidade para garantir a integridade dos dados. Esta alteração será realizada mantendo as regras de negócio originais.  
  
**Estratégia de Políticas**  
Discussões sobre a unificação ou fragmentação de políticas indicaram que a estratégia deve equilibrar a performance técnica com a percepção de velocidade pelo cliente. A jornada do usuário será o guia principal para essas definições.

  
  

### Próximas etapas

  - \[Ivan Domingos Francisco\] Ajustar script: Realizar ajustes no script de elegibilidade para garantir a padronização das nomenclaturas dos campos conforme acordado. Compartilhar a atualização com o time de estruturação e reestruturação para alinhamento.
  - \[Ivan Domingos Francisco\] Atualizar documentação: Acrescentar informações de identificação de plataforma nos campos do script. Incluir o descritivo de referência para garantir a documentação dos campos de preenchimento.
  - \[O grupo\] Alinhar política: Organizar uma reunião técnica para discutir os IDs necessários de entrada e saída na política de Topup e garantir a segurança na tomada de decisão. Realizar este alinhamento até o início da próxima semana.
  - \[Tatiana Nogueira\] Analisar impacto: Levantar o tempo médio de retorno dos clientes de Topup e identificar o impacto da eventual perda de originação. Trazer uma data mais consolidada para a equipe de orquestração e ferramentas de CJ.
  - \[Tatiana Nogueira\] Mapear Edição Dados: Analisar com o time de risco as permissões de edição de dados e definir o escopo de alterações permitidas na jornada.
  - \[Tatiana Nogueira\] Calcular Descarte Crédito: Calcular o percentual de propostas de crédito descartadas na nova esteira devido à ausência de fluxo de fallback.
  - \[Tatiana Nogueira\] Implementar Tarifa Garantia: Incluir a tarifa de avaliação de garantia no pricing e atualizar as regras de negócio para substituir a tarifa de concessão.
  - \[O grupo\] Mapear Garantidores: Identificar a quantidade de garantidores que solicitam top up para fundamentar o planejamento das próximas entregas.

  
  

### Detalhes

  - **Política de Topup e Integração com Transunion**: Tatiana iniciou a reunião destacando a necessidade de detalhar a política de topup e o mapeamento de dados para o pedido na Transunion. Gustavo informou que os tickets foram abertos, e o time está atualizando os drivers necessários, com a expectativa de que o prazo de entrega não ultrapasse 10 dias úteis. A equipe alinhou que o ticket foi aberto no dia 12, prevendo uma validação final para o dia 29 ou 30.
  - **Padronização do Script de Elegibilidade**: Ivan trouxe a questão de que o script atual de elegibilidade não segue o padrão de nomenclatura acordado, faltando a origem dos dados nos campos. O time decidiu alterar o script para manter o padrão sem alterar regras de negócio, e também incluir informações de ID de plataforma e campos adicionais (fillers). Francisco Tega (Tega) concordou com as alterações, reforçando a importância de compartilhar as mudanças para documentação e acompanhamento.
  - **Centralização de Drivers e Engenharia**: Eduardo explicou que a existência de múltiplos drivers espalhados em diferentes sistemas da Creditas causa duplicidade e dificulta o monitoramento. A engenharia está desenvolvendo uma aplicação centralizada que servirá como único serviço para todas as consultas do Crio, garantindo maior controle e reduzindo a fragmentação nos novos fluxos.
  - **Definições de Políticas de Análise de Crédito**: A equipe discutiu dúvidas sobre se as políticas de análise de crédito para topup demandarão campos adicionais ou dados novos além do que já é enviado. Gustavo esclareceu que a política deve nascer como "as is", migrando para o novo fluxo com as novas features, e evoluindo conforme o processo usual.
  - **Ajustes na Política e Parâmetros de Campanha**: Marcelo levantou a necessidade de passar informações como ID de campanha e registro do cliente na política para garantir a elegibilidade. Ficou acordado que o time deve realizar um "double check" detalhado, incluindo o time de Nolasco, para identificar se faltam campos de entrada ou saída, visando substituir futuramente o uso de tabelas externas (tabelão).
  - **Objetivo de Automação do Topup**: Flávio questionou se o objetivo é que o topup seja 100% automático, sem derivações para a mesa de crédito. Lilian e Tatiana explicaram que, embora a meta seja a automação total, alguns casos específicos (ex: PEP, valores acima de R$ 120.000) podem ainda exigir análise manual, mas o fluxo de fallback da arquitetura antiga não se aplicará ao topup, sendo o objetivo reduzir as exceções ao máximo.
  - **Tratamento de Exceções e Defasagem de Dados**: A discussão focou em evitar derivações manuais desnecessárias por defasagem de dados. Andre reforçou que o objetivo é automação total, tratando exceções apenas quando estritamente necessário, como em casos de mudança cadastral que acendam bandeiras de risco, e não por falhas no processo de atualização de dados.
  - **Processamento de Débitos Veiculares**: Tatiana esclareceu que, para débitos veiculares, a consulta será automática, mas o pagamento será manual pelo time de formalização inicialmente. Eduardo mencionou que o time de factoring está trabalhando em um processo automático para débitos, que poderá ser reaproveitado para o Auto Equity futuramente, embora a primeira versão permaneça manual.
  - **Vistoria e Avaria**: A equipe confirmou que não será realizada nova checagem de avaria do carro no topup, reaproveitando a vistoria realizada no primeiro lead, mantendo a isenção se o cliente já for isento.
  - **Dados Bancários e Pix**: Tatiana explicou que, na nova arquitetura, o cliente informará os dados bancários via componente de Pix, podendo editá-los. Se houver alteração, o orquestrador revalidará as políticas antifraude, mas não será necessário derivar para análise manual, pois o processo de validação (teste de 1 centavo) será automático.
  - **Edição de Dados Pessoais e Validação**: Bruna apontou que a alteração de dados sensíveis, como e-mail ou telefone, exige a reexecução das políticas de segurança, pois, caso contrário, o risco vinculado ao dado original permanece inalterado. A equipe concordou que é importante considerar a reexecução da política sempre que um dado for alterado, para garantir a precisão da decisão de crédito.
  - **Autenticação (ATP) e Validação de e-mail**: Discutiu-se a necessidade de ATP para topup, concluindo-se que, como o cliente já está logado no app, a autenticação de posse do telefone já é garantida. A equipe reforçou que, embora a edição de e-mail precise ser validada por sistemas antifraude internos, não há necessidade de um fluxo manual de ATP no momento do pedido de topup, pois a segurança deve ser tratada no momento da alteração do dado.
  - **Recapitulação das Decisões de Fluxo**: Luccas realizou uma revisão das decisões: o fluxo será via CCB filha (quitação), o aditivo fica para o Q3, o pagamento de débitos permanece manual inicialmente, e a interface solicitará dados bancários/Pix que poderão ser editados.
  - **Tarifa de Garantia e Precificação**: Luccas alertou que a Tarifa de Avaliação de Garantia deve substituir a Taxa de Cadastro (TC) na nova CCB, e isso precisa ser implementado na precificação. Flávio informou que a permissão oficial para essa mudança deve ocorrer por volta de 16 de julho, e a equipe de pricing precisa ser envolvida para configurar essa nova regra, além de exibir a informação na interface do cliente.
  - **Remoção de Dados Desnecessários**: A equipe concordou em não solicitar informações adicionais (como patrimônio) no fluxo de topup, caso já tenham sido coletadas no primeiro lead, buscando remover atritos desnecessários da jornada.
  - **Data de Vencimento**: Tatiana confirmou que a funcionalidade para o cliente trocar a data de vencimento está disponível e em fase de testes por Ivan na base de stage.
  - **Componente de Renda e Diretrizes de Política**: Flávio questionou sobre a organização do componente de renda e mencionou uma confusão sobre a diretriz de centralização de políticas. Andre esclareceu que o objetivo final é modelos de renda automáticos e robustos, visando eliminar pedidos de olerite, enquanto a questão da pulverização ou centralização de políticas será abordada em futuras reuniões para garantir alinhamento.
  - **Validação de Renda e Automatização**: Andre Sanches Baliulevicius discutiu a importância dos modelos de avaliação de renda e das regras de tolerância, sugerindo a automatização das validações atuais através de uma API já desenvolvida pelo pessoal das mesas. O objetivo estabelecido é integrar essa tecnologia para substituir a necessidade de solicitação manual de comprovantes enquanto se trabalha para que a validação de renda deixe de existir futuramente.
  - **Estratégia de AI Factory**: Tatiana Nogueira detalhou a estratégia da AI Factory, que consiste em dois agentes distintos: um focado em vendas para apoiar a experiência do cliente e outro no backoffice para a validação de comprovantes. Andre Sanches Baliulevicius pontuou que o agente de backoffice já existe, sendo necessário apenas realizar a integração do processo em vez de desenvolver um novo agente do zero.
  - **Discussão sobre Políticas: Unificação versus Fragmentação**: Andre Sanches Baliulevicius abordou o debate interno sobre a unificação de políticas versus sua fragmentação. Foi mencionado que o pessoal de motores defende a unificação, pois isso reduz o tempo total de execução entre 20% e 30% ao minimizar o número de chamadas ao sistema. Em contrapartida, existe o entendimento de que fragmentar políticas pode ser mais eficiente para outras partes da jornada, e Andre Sanches Baliulevicius reforçou a necessidade de promover discussões conjuntas com as equipes de jornada para convergir esses pensamentos divergentes.
  - **Alinhamento entre Experiência do Cliente e Performance Técnica**: Tatiana Nogueira e Andre Sanches Baliulevicius alinharam que a decisão sobre quebrar ou compactar as políticas deve levar em conta a jornada do cliente, não apenas o tempo de processamento técnico. Eles concluíram que, embora a unificação reduza o tempo de execução, uma jornada fragmentada em várias telas pode ser percebida como mais rápida pelo cliente do que um processo unificado que resulte em longos tempos de espera em uma única tela. Ficou acordado que as equipes devem elaborar uma proposta conjunta que considere tanto a eficiência técnica quanto a experiência do usuário final.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Fcjz2oWVxQv5GmVwLWtrDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis