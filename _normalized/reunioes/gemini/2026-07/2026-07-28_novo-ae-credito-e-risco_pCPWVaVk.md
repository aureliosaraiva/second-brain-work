---
title: Novo AE - crédito e risco
date: 2026-07-28
datetime_madrid: "2026-07-28 20:53"
datetime_brt: "2026-07-28 15:53"
source: gemini-meet-notes
drive_id: 1mwb1zPHyMZcqVDtCu9KyOYi6EhN-w-4OjSppCPWVaVk
drive_url: "https://docs.google.com/document/d/1mwb1zPHyMZcqVDtCu9KyOYi6EhN-w-4OjSppCPWVaVk/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Bruna Iosimura, Caio Quini, Eduardo Costa, Eduardo Maçan, Erika Miwa Takahama, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Filipe Zonatto Gusson, Flávio Costa Schechter, Gabriela Marques, Gustavo De Paschoa Nolasco De Castro, Leonardo Sciola, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Luccas Speranzini, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Rafaela Grochewski, Raquel Freitas, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Vinicius Rodrigues, Vitor Ribeiro]
absent: [Aurelio Saraiva, Francisco Tega (Tega), Guilherme Malinski, Gustavo Bertolino, Luiz Miguel Marques, Marcelo Lucio Onofre Nogueira, Silvio Luiz Gualberto Junior]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-28_novo-ae-credito-e-risco/gemini-pCPWVaVk.md
raw_id: reu-2026-07-28-novo-ae-credito-e-risco
---

# Novo AE - crédito e risco

## Resumo

Reunião abordou a automação do TopAP com otimização da isenção de vistoria via unificação de perfis técnicos.

**Eficiência na isenção**
Identificou-se queda nas isenções devido a diferenças arquiteturais entre esteiras. A unificação dos perfis de isenção foi aprovada para recuperar ganhos operacionais.

**Automação do TopAP**
Aprovou-se a automação do TopAP focada na diferenciação de CCB mãe. Demandas técnicas requerem atualização de drivers e tratamento de zonas cinzentas de dados.

**Priorização e fluxo**
Diferenciou-se crédito quitativo de aditivo para melhorar a experiência no cartão. O time reorganizou as prioridades para garantir alinhamento entre áreas de negócio e engenharia.

## Detalhes

- **Pauta da reunião e visão geral**: Tatiana Nogueira iniciou a reunião estabelecendo a agenda, que inclui as aprovações automáticas de Top (TopAP), a política de Top aditivo para leads com cartão, e a investigação sobre a diminuição de isenções de vistoria e renda na nova esteira.
  - **Investigação de isenções de vistoria e renda**: Tatiana Nogueira e Lucas Satiro identificaram uma queda nas isenções de vistoria (de 70% na esteira antiga para 60% na nova) e de renda (de 70% para 65%), com Ronaldo Dias sugerindo que a ausência do "perfil turbo" na nova arquitetura pode ser a causa dessa diferença. Renan Santos mencionou que, na esteira antiga, o perfil turbo e o perfil inspection permitiam isenções baseadas em dados internos e de crédito, e a equipe de Motores ficou responsável por verificar a possibilidade de unificar esses perfis na política atual.
  - **Unificação do perfil de isenção de vistoria**: Fernando Guimaraes De Andrade Ferreira Dos Santos informou que a iniciativa de unificar o perfil "Turbo/Inspection" na política de isenção não foi priorizada na sprint atual, mas existe uma tarefa aberta para esse desenvolvimento. Renan Santos explicou que o segmentador da esteira antiga permitia isentar a vistoria sem depender de fornecedores externos, e essa funcionalidade poderia ser replicada na nova esteira para recuperar ganhos de eficiência.
  - **Processo de priorização de demandas**: Flávio Costa Schechter explicou que o time de Motores está passando por uma reestruturação na mecânica de priorização, limpando cartões antigos e focando nos pontos essenciais alinhados com as áreas demandantes, com a intenção de incluir a priorização do perfil de isenção no próximo ciclo. Andre Sanches Baliulevicius ressaltou a importância de as áreas de negócio entenderem a relevância técnica dessas demandas para garantir que o time de Motores as priorize adequadamente, evitando que o desenvolvimento fique estagnado.
  - **Evolução do perfil único de isenção**: Bruna Iosimura recordou um trabalho colaborativo entre as áreas de Fraude e Formalização, iniciado em abril, que visava a criação de um perfil único de isenção de vistoria, simplificando regras e eliminando critérios obsoletos, como renda e residência, o qual obteve sucesso na época e foi aprovado pelo comitê. A equipe concordou em realinhar essa iniciativa com Fernando Guimaraes De Andrade Ferreira Dos Santos para retomar a construção desse perfil unificado.
  - **Taxas de erro na nova arquitetura**: Ronaldo Dias apresentou uma análise sobre taxas de erro na nova esteira, observando que, nos últimos dias, não houve erros em renda e residência, e o erro em vistoria caiu para 1,4%, um cenário melhor do que em períodos anteriores. Fernando Guimaraes De Andrade Ferreira Dos Santos contextualizou que a Carbigdata realizou melhorias em sua API em junho, o que contribui para a redução desses erros.
  - **Aprovação automática para TopAP**: Tatiana Nogueira confirmou que a aprovação automática para TopAP foi aprovada e a equipe está definindo os próximos passos para a priorização junto ao time de Motores. Bruna Iosimura levantou dependências técnicas, como a tipificação correta do TopAP para diferenciar "reestruturação e aditivo" (relacionados à Cédula de Crédito Bancário - CCB mãe) de outros grupos de clientes, garantindo que regras inadequadas não sejam aplicadas.
  - **Dependências técnicas para TopAP (Drivers e Dados)**: Eduardo Costa explicou que a implementação requer uma atualização de um driver na Transunion para permitir que a política tome decisões precisas sobre se a solicitação de TopAP depende ou não de uma CCB mãe. Além disso, Bruna Iosimura destacou a necessidade de informações da Molicar, que atualmente retornam como "Grayzone" (zona cinzenta) para TopAP, e a importância de gravar dados de contato e resultados de documentoscopia para manter a integridade da decisão automática.
  - **Diferenciação entre esteira antiga e nova**: Bruna Iosimura e Eduardo Costa discutiram que, para casos de TopAP na esteira antiga, o sistema atual não está preparado para a automação, sendo necessário encaminhar esses casos para análise manual, enquanto a nova esteira, com o uso da CCB mãe, permite a automação. Ronaldo Dias pontuou que a divergência entre as esteiras está aumentando, sugerindo que, em um futuro próximo, talvez seja necessário bifurcar formalmente as políticas para evitar o excesso de condicionais no sistema.
  - **Tratamento de débitos veiculares e fluxos de aprovação**: Tatiana Nogueira e Eduardo Costa esclareceram que, para leads com débitos veiculares como única restrição, o sistema foi desenhado para contornar o "Grayzone" e permitir a aprovação automática, com o orquestrador tratando o fluxo de pagamento. O sistema identifica o motivo do impedimento, aplica a inteligência para converter a zona cinzenta em aprovação quando viável, e encaminha o lead corretamente sem gerar tarefas de backoffice desnecessárias.
  - **Pagamento de débitos na BSP**: Renan Santos e Eduardo Costa confirmaram que, embora o lead seja aprovado automaticamente na política, ele passará pelo fluxo manual da BSP (Banco de Serviços e Produtos) caso existam débitos, visto que o pagamento desses encargos exige intervenção humana para acessar o site do Detran. Essa solução atende tanto à esteira de "First Flow" quanto à de Top, permitindo testes antes da ativação total em produção.
  - **Distinção entre crédito quitativo e aditivo**: Tatiana Nogueira, Andre Sanches Baliulevicius e Eduardo Costa discutiram a necessidade de diferenciar "quitativo" (crédito para quitação) e "aditivo" (aditivo de contrato), especialmente em cenários envolvendo cartão de crédito. Andre Sanches Baliulevicius enfatizou que, para o caso específico do cartão, o fluxo deve priorizar a aprovação automática sem causar atrito na experiência do cliente, enquanto Eduardo Costa mencionou que o time de reestruturação está realizando um "spike" para entender melhor o fluxo do cartão.
  - **Priorização e organização das demandas**: Fernando Guimaraes De Andrade Ferreira Dos Santos propôs refinar a ordem de prioridade dos quatro temas principais discutidos (TopAP, perfil de isenção de vistoria, débitos veiculares e cartão/aditivo) para ajustar o tamanho das demandas e a capacidade de pontuação do time de Motores. Tatiana Nogueira orientou que os detalhes sejam alinhados no canal de comunicação da equipe.
  - **Elegibilidade de IQ externo na nova esteira**: Tatiana Nogueira trouxe o tema da inclusão de leads com "IQ" (liquidação) externo como elegíveis à nova esteira. Bruna Iosimura explicou que o principal desafio para essa inclusão é o pós-processamento, que exige liberação manual e análise de boletos de quitação, pois não há um padrão de mercado ou solução automatizada disponível na Creditas para validar essa quitação instantaneamente.
  - **Atualização final sobre perfil único de isenção**: Bruna Iosimura atualizou o grupo informando que o perfil único de isenção foi aprovado em comitê, restando apenas alinhar a questão da base completa de dados da Carbigdata. O grupo concordou em dividir a entrega em duas partes, permitindo a implementação imediata dos benefícios disponíveis e, posteriormente, a integração com a nova base de dados.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=6lQaZxCMzohp2LAwH9-1DxIWOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
