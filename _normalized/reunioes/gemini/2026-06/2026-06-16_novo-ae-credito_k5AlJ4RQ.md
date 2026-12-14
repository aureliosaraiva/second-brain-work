---
title: Novo AE - crédito
date: 2026-06-16
datetime_madrid: "2026-06-16 21:12"
datetime_brt: "2026-06-16 16:12"
source: gemini-meet-notes
drive_id: 1VqqofHDawLf8pMv4gkQfakCjcsBUmYm1Kh0k5AlJ4RQ
drive_url: "https://docs.google.com/document/d/1VqqofHDawLf8pMv4gkQfakCjcsBUmYm1Kh0k5AlJ4RQ/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Caio Quini, Eduardo Costa, Eduardo Maçan, Erika Miwa Takahama, Fernando Guimaraes De Andrade Ferreira Dos Santos, Filipe Zonatto Gusson, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Gustavo De Paschoa Nolasco De Castro, Ivan Domingos Francisco, Leonardo Sciola, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Luccas Speranzini, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Rafaela Grochewski, Raquel Freitas, Renan Santos, Renato Filippelli, Ronaldo Dias, Silvio Luiz Gualberto Junior, Tatiana Nogueira, Vitor Ribeiro]
absent: [Guilherme Malinski, Gustavo Bertolino, Rodrigo Silva De Carvalho, Vinicius Rodrigues]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-16_novo-ae-credito/gemini-k5AlJ4RQ.md
raw_id: reu-2026-06-16-novo-ae-credito
---

# Novo AE - crédito

## Resumo

A equipe alinhou processos de integração técnica, automação de topup e padronização de scripts para melhor eficiência.

**Integração de Sistemas Técnicos**
A centralização dos drivers visa eliminar a fragmentação de dados e otimizar as consultas de sistemas. A automação total do fluxo de topup é o objetivo central para reduzir exceções manuais.

**Padronização de Scripts**
O time decidiu implementar um padrão de nomenclatura nos scripts de elegibilidade para garantir a integridade dos dados. Esta alteração será realizada mantendo as regras de negócio originais.

**Estratégia de Políticas**
Discussões sobre a unificação ou fragmentação de políticas indicaram que a estratégia deve equilibrar a performance técnica com a percepção de velocidade pelo cliente. A jornada do usuário será o guia principal para essas definições.

## Detalhes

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
