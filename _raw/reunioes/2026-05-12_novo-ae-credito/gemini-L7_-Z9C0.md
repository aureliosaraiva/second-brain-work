# ð Observações  

 mai. 12, 2026

## Novo AE - crédito

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Silvio Luiz Gualberto Junior](mailto:silvio.gualberto@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com) [~~Vinicius Rodrigues~~](mailto:vinicius.souza1@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Lilian Celeguim~~](mailto:lilian.celeguim@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com)

Anexos [Novo AE - crédito](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjA1MTJUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### Resumo

Equipe discutiu otimização de timeouts com fornecedores e implementação da segmentação de perfis na nova esteira.  
  
**Otimização de timeouts fornecedores**  
A equipe analisou taxas de erro elevadas de fornecedores e decidiu aumentar o timeout do Carbig Data para 2 minutos como teste na nova esteira.  
  
**Flexibilidade da jornada**  
Foi discutida a adoção de fluxos assíncronos e processos de refluxo para evitar o descarte automático de leads durante falhas de conexão.  
  
**Segmentação de perfis**  
A incorporação das regras de segmentação de perfis Turbo e Inspection na nova arquitetura foi validada como essencial para manter consistência com a esteira vigente.

  
  

### Próximas etapas

  - \[Tatiana Nogueira\] Falar Fornecedores: Contatar Sony para verificar progresso do mapeamento de fornecedores. Puxar conversa para avaliar melhorias nos temas.
  - \[Gustavo De Paschoa Nolasco De Castro\] Validar Infra: Consultar Edu para confirmar impacto do aumento do timeout no consumo de infraestrutura. Verificar se há atraso geral na esteira.
  - \[O grupo\] Aumentar Timeout: Aumentar timeout do Car Big Data para 2 minutos (120 segundos) para teste. Observar resultados e diferenças no fluxo.
  - \[Gustavo De Paschoa Nolasco De Castro\] Definir Regras: Falar com Vitor e equipe para obter regras específicas de isenção de inspeção. Fazer levantamento detalhado das regras do segmentador.
  - \[Tatiana Nogueira\] Coletar Métricas: Obter números/métricas mais precisas para facilitar a discussão sobre erros.
  - \[Raquel Freitas\] Puxar Equipe: Pedir à equipe para contatar Tatiana sobre os problemas do Car Big Data.

  
  

### Detalhes

  - **Introdução e Pautas da Reunião**: A reunião começou com saudações e contou com a participação da Helena, assistente da Tatiana Nogueira, que tem um ano e um mês de idade. Duas pautas principais foram definidas para a discussão: a gestão de \*leads\* que estão sendo descartados devido a erros de fornecedores e a segmentação de perfis para a inspeção de veículos.
  - **\*\*Descarte de \*Leads\* devido a Erros de Fornecedores\*\***: O primeiro ponto de discussão focou nos \*leads\* que estão sendo descartados na nova esteira devido a falhas na execução das políticas com os fornecedores. No fluxo atual, esses \*leads\* caem para a esteira de \*fallback\*, onde provavelmente ocorrerá o mesmo erro e eles serão descartados.
  - **Identificação dos Fornecedores e Taxas de Erro**: Gustavo De Paschoa Nolasco De Castro identificou três fornecedores principais envolvidos: Zapay, Carbig Data e Enfocar. Andre Sanches Baliulevicius apontou que o Enfocar, em particular, relatou que mais de 30% das requisições voltam com erro. Mais tarde, foi mencionado que a taxa de erro do Enfocar chegou a 50% no dia anterior, o que é considerado um número "absurdo demais".
  - **Estratégias para Mitigação de Erros de Fornecedores**: Andre Sanches Baliulevicius sugeriu que a solução para os altos erros não reside apenas em buscar novos fornecedores, mas também em ajustar o \*timeout\*, a quantidade de tentativas e o momento da chamada para dar mais tempo de resposta. Gustavo De Paschoa Nolasco De Castro mencionou que o Enfocar pode demorar mais, o que é sabido, e questionou se o aumento do \*timeout\* poderia ajudar, mas isso precisa ser validado para não impactar a jornada do cliente.
  - **\*\*Dúvidas sobre o Descarte de \*Leads\* na Nova Jornada\*\***: Gustavo De Paschoa Nolasco De Castro expressou preocupação sobre se descartar o \*lead\* é a única alternativa na nova jornada, visto que o \*lead\* descartado cairá para a arquitetura vigente, rodando a mesma política e potencialmente sendo descartado novamente. Eles estão buscando alternativas para tornar a nova arquitetura mais flexível para o cliente.
  - **Impacto da Segmentação de Perfis na Indisponibilidade**: Ronaldo Dias sugeriu que a implementação da segmentação de perfis, que deve entrar na \*sprint\* atual, pode mitigar o efeito da indisponibilidade. Na esteira antiga, essa segmentação filtra parte do público; caso a regra não seja atendida, a inspeção é solicitada.
  - **Alternativas de Refluxo e Flexibilização da Jornada**: A equipe discutiu se vale a pena pensar em um refluxo ou processo para garantir que o cliente passe pela jornada e torná-la mais flexível. Renan Santos concordou que a flexibilização está no plano, mas será implementada em fases, visto que a jornada atual exige que o cliente seja isento de tudo para seguir.
  - **Estratégia para Lidar com Erros do Fornecedor**: Renan Santos afirmou que, se o fornecedor for o único e retornar erros de forma consistente, a equipe pode ter que conviver com isso, considerando-os como rejeições e solicitando uma ação manual ao cliente. No entanto, a equipe concordou que é necessário entender o erro e discutir a questão com os fornecedores para melhoria.
  - **\*\*Discussão sobre \*Timeout\* Dinâmico e Prevenção à Fraude\*\***: Andre Sanches Baliulevicius sugeriu ter regras diferentes para \*timeout\* e tentativas, dependendo da região da consulta, devido à variação no tempo de resposta do Detran. Eles também destacaram que as fontes de dados são usadas para diversas partes da esteira, incluindo prevenção à fraude, mencionando que quase 300.000 em fraude poderiam ter sido evitados no mês passado.
  - **\*\*\*Timeout\* para Teste e Aprendizado\*\***: Gustavo De Paschoa Nolasco De Castro propôs estender os \*timeouts\* para o 1% de \*leads\* que estão passando pela nova jornada, a fim de medir a efetividade da jornada e aprender o tempo que o fornecedor leva para responder. Ronaldo Dias concordou que isso pode ser um caminho para aprendizado, mas alertou para o desafio do custo, já que o Carbig Data é um serviço caro.
  - **Teste com Outros Fornecedores e Problemas de Base de Dados**: Raquel Freitas informou que testes com outros fornecedores (Cheque Tudo e NortX) para Enfocar mostraram que 98% dos problemas persistiam, sugerindo que a questão é a indisponibilidade do site do Detran. Ela também mencionou dificuldades de contingência com a ZAPi e que o Carbig Data não está preparado para o volume de originação.
  - **Ações Futuras sobre Erros e Flexibilidade de Jornada**: Tatiana Nogueira concordou que o problema deve ser entendido com os fornecedores e apoiou a sugestão de Ronaldo Dias de trabalhar de forma assíncrona, reprocessando em vez de descartar. Luccas Speranzini reforçou que uma porcentagem dos problemas de Detran não será resolvida e a equipe deve focar na experiência do usuário para lidar com esses erros, como buscar soluções de refluxo.
  - **Proposta de Fluxo Assíncrono com Documentoscopia como Exemplo**: Ronaldo Dias usou o processo de documentoscopia como exemplo de fluxo assíncrono. Nesse fluxo, a validação é iniciada e, enquanto se espera, o usuário é entretido com outras etapas, com o resultado da validação sendo verificado antes de seguirem.
  - **\*\*Discussão sobre \*Timeout\* e Configurações no Crivo e na Plataforma de \*Financial Risk\*\*\***: A equipe discutiu os \*timeouts\* atuais: 90 segundos no \*DASH\* para a esteira antiga e 120 segundos no Crivo para Carbig Data. Eles identificaram uma oportunidade de aumentar o tempo de \*timeout\* no Crivo e no \*DASH\* para a Esteira Nova, a fim de aprender se o fornecedor responderia em um tempo maior.
  - **\*\*Proposta para Aumento do \*Timeout\* e Teste no Carbig Data\*\***: Gustavo De Paschoa Nolasco De Castro confirmou que o Carbig Data está configurado para 90 segundos e o Enfocar para 60 segundos. Renan Santos sugeriu que o time de Gustavo De Paschoa Nolasco De Castro aumente o \*timeout\* do Carbig Data para 2 minutos para um teste na Esteira Nova. Gustavo De Paschoa Nolasco De Castro deverá verificar o impacto na infraestrutura antes de implementar.
  - **\*\*Discussão sobre Segmentação de Perfis (\*Segmentador\*)\*\***: A segunda pauta tratou da incorporação das regras do \*Segmentador\* (perfis como "Turbo" ou "Inspection") na política de inspeção da Esteira Nova. A segmentação da esteira antiga isenta automaticamente de vistoria os perfis "Turbo" ou "Inspection", o que atualmente não está disponível na nova esteira.
  - **\*\*Desafios de Homologação do \*Segmentador\*\*\***: Gustavo De Paschoa Nolasco De Castro levantou a preocupação de que, como a segmentação está no \*backend\* da arquitetura vigente, a homologação na nova arquitetura será difícil, pois eles não têm visibilidade dos resultados da segmentação no \*front\*. O desafio é garantir que as novas regras implementadas reflitam o comportamento da antiga.
  - **\*\*Próximos Passos para o \*Segmentador\*\*\***: Vitor Ribeiro ofereceu o auxílio do time de Raquel Freitas para o time de Gustavo De Paschoa Nolasco De Castro na implementação e parametrização do \*Segmentador\*. O processo já está em desenvolvimento, e a equipe de Gustavo De Paschoa Nolasco De Castro manterá o grupo informado.
  - **Conclusão e Próximas Conversas**: A equipe concordou em seguir o plano da V1 enquanto aborda em paralelo as melhorias relacionadas aos erros de fornecedores. Tatiana Nogueira fará o acompanhamento com o Sony para entender o mapeamento com os fornecedores e obter dados mais precisos, com Raquel Freitas solicitando acompanhamento do Carbig Data.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=pz9vChFPJqZD4031YrmgDxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis