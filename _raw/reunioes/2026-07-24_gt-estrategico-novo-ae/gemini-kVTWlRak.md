# **ð Observações**  

 jul. 24, 2026

## **GT Estratégico Novo AE**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Karina Lima Guimarães Firmino](mailto:karina.firmino@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Vinicius Goromar](mailto:vinicius.goromar@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renato Gonçalves](mailto:renato.goncalves@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com) [~~Igor Oliveira~~](mailto:igor.oliveira@creditas.com) [~~Fabio Zveibil~~](mailto:fabio.zveibil@creditas.com) [~~Marcos Masuchi~~](mailto:marcos.masuchi@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com) [~~Leonardo Sciola~~](mailto:leonardo.sciola@creditas.com) [~~Thiago Goncalves~~](mailto:thiago.goncalves@creditas.com)

Anexos [GT Estratégico Novo AE](https://calendar.google.com/calendar/event?eid=Yms4MWs4ZG9sb3JldTlsN3EyanZ2bGUzNDdfMjAyNjA3MjRUMTMwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - GT Estratégico Novo AE](https://docs.google.com/document/d/1ieSmxd6hkSrBozvV4BOzRP_IwdoA9JU0Xrq7nxtwNl4/edit)

  
  

### **Resumo**

Discutiu a arquitetura de novos contratos de crédito via estratégias de garantia e abordou métricas de desempenho.  
  
**Estratégia de garantia CCB**  
A nova arquitetura de Cédula de Crédito Bancário mãe foi definida para simplificar processos de alienação de veículos. Incidentes operacionais recentes motivaram a revisão dos protocolos de monitoramento e integração de dados.  
  
**Métricas e ajustes operacionais**  
A conversão do Perfil Ouro superou a arquitetura anterior apesar das dificuldades em fluxos de comprovante de residência. O atendimento automatizado via WhatsApp gerou preocupações sobre a retenção e resposta aos clientes.  
  
**Automação e fluxo assistido**  
Decidiu-se utilizar análise manual em zona cinzenta como solução paliativa para acelerar a liberação de Topup e clientes TOP. A implementação da Cédula de Crédito Bancário mãe permanece como prioridade técnica.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Informar Formalização: Contatar o time de formalização para alinhar o fluxo Volta Comigo e a manutenção da alienação na CCB mãe.
  - \[Tatiana Nogueira\] Discutir Reprocessamento: Discutir com Malvar a implementação do reprocessamento automático de leads para a nova arquitetura.
  - \[Andre Sanches Baliulevicius\] Investigar BOPE: Investigar a causa raiz do problema na política de contrato para melhorar a governança técnica e evitar falhas futuras.
  - \[Lucas Satiro\] Atualizar Indicadores: Incluir indicadores comparativos de conversão entre a esteira nova e a antiga na apresentação.
  - \[Zé\] Bater Números: Bater os números da formalização e fraude com os times responsáveis na reunião de segunda-feira para garantir o alinhamento da estratégia.
  - \[Renan Santos\] Avaliar Respostas WhatsApp: Avaliar o que ocorre com o lead quando o cliente responde a mensagem no WhatsApp e verificar a necessidade de um plano de contingência manual.
  - \[The group\] Analisar Volumetria: Analisar a volumetria de respostas dos clientes no canal de WhatsApp para determinar a viabilidade e o esforço de uma solução de contingência.
  - \[Leonardo Cruz\] Alinhar Fluxo Serasa: Alinhar com J o novo fluxo de mensagens da Serasa antes de iniciar a operação na segunda-feira para evitar impacto na comunicação com o parceiro.
  - \[Leonardo Cruz\] Discutir Parceria: Preparar e levar o tema da experiência com o parceiro Serasa para discussão na próxima reunião de parcerias.
  - \[Andre Sanches Baliulevicius\] Resolver Gargalo Risco: Investigar e resolver o gargalo de aprovação do Rômulo sobre a política de crédito para permitir a automatização do TopUp.

  
  

### **Detalhes**

  - **Modalidades de Repetição e Produto**: O grupo discutiu as modalidades de "volta comigo", "segunda garantia" e "refim do fim". Luccas Speranzini esclareceu que esses termos referem-se a produtos de repetição e "upsell", não sendo tecnicamente "topups". Foi estabelecido que, embora a Cédula de Crédito Bancário (CCB) seja nova, a análise deve considerar o comportamento anterior do cliente.
  - **Arquitetura de CCB Mãe e Filhote**: Foi debatida a nova estratégia de alienação de veículos para a nova arquitetura de CCB. O objetivo é manter a alienação na "CCB mãe" ("alienação guarda-chuva") para facilitar novos contratos ("CCB filhote") sem a necessidade de desenquadrar e readequar a garantia caso o cliente deseje um novo crédito, visando simplificar processos futuros.
  - **Visibilidade e Inteligência de Alienação para Volta Comigo**: Luccas Speranzini destacou a importância de o sistema identificar se um cliente possui uma CCB mãe ativa ou alienação vinculada antes de iniciar um contrato de "volta comigo". Tatiana Nogueira indicou que buscará informações com o time de formalização para garantir que o perfil seja contemplado na nova arquitetura, visto que casos com CCB mãe ativa exigem uma jornada diferenciada, como a geração apenas de uma CCB filhote.
  - **Incidentes e Monitoramento (BOPs)**: Renan Santos revisou os recentes "BOPs" (incidentes operacionais). O primeiro foi causado por uma falha na "API Acquisition" que limitava leads, enquanto o segundo decorreu de um ajuste na política que impactou o processamento na "PQ". Houve um terceiro incidente relacionado a um fornecedor externo (B3) que também afetou fluxos de política.
  - **Automação de Reprocessamento de Leads**: Tatiana Nogueira questionou se a automação de reprocessamento existente para a esteira legada é aplicável à nova arquitetura. Renan Santos explicou que o reprocessamento atual foi feito para a esteira antiga para evitar efeitos colaterais. Luccas Speranzini ressaltou a necessidade de verificar se essa automação pode ser estendida, dado que indisponibilidades no "Crio" ou "PQ" impactam a originação de leads na nova esteira.
  - **Governança de Alterações e Impactos em Motores**: Luccas Speranzini manifestou preocupação com a governança técnica e de risco ao realizar alterações na política de decisão dos "Motores". Foi debatida a necessidade de prever efeitos colaterais em integrações de entrada e saída de dados. Andre Sanches Baliulevicius comprometeu-se a investigar o incidente recente para melhorar o processo de homologação e diagnóstico de mudanças.
  - **Previsibilidade e Testes de Políticas**: O grupo concordou em utilizar o incidente recente como aprendizado. Andre Sanches Baliulevicius reforçou que, embora alterações de política passem por ambientes de homologação e "shadow mode", a integração entre a equipe de tecnologia de risco e os sistemas de dados exige maior precisão na previsão de impactos para evitar falhas em produção.
  - **Desempenho da Nova Arquitetura e Conversão**: Lucas Satiro apresentou os dados da semana, observando um volume de 794 leads. O "Perfil Ouro" apresenta uma conversão melhor na etapa de "Know Your Customer" na nova arquitetura (14%) em comparação à antiga (10%), embora haja dificuldades na etapa de contrato devido à "grey zone" na política. Houve debate sobre a definição de "Know Your Customer" e a necessidade de métricas comparáveis entre as esteiras.
  - **Comparabilidade de Métricas e Perfil Ouro**: Discutiu-se a diferença entre os critérios de "Perfil Ouro" nas esteiras antiga e nova, especialmente quanto à obrigatoriedade do "auto serviço". Luccas Speranzini sugeriu criar indicadores artificiais que somem regras necessárias para fechar a pasta, permitindo uma comparação justa entre as duas arquiteturas, independentemente dos status de sistema.
  - **Percentual de Elegibilidade e Originação**: A equipe discutiu o percentual de elegibilidade, atualmente fixado em 10% da esteira. Tatiana Nogueira explicou a redução da taxa de elegibilidade dos pré-elegíveis de 35% para 18% para evitar impactos negativos na originação. O cálculo indica que, com esses parâmetros, a empresa mantém um volume consistente de originação.
  - **Problemas com Comprovante de Residência**: Lucas Satiro e Renan Santos abordaram leads travados na etapa de comprovante de residência. O problema ocorre quando o CEP não retorna endereço completo (logradouro/bairro), exigindo que o cliente preencha manualmente. A solução planejada envolve a implementação de edição de endereço e ajustes no refluxo.
  - **Discrepância em Dados de Isenção de Residência**: Luccas Speranzini e Andre Sanches Baliulevicius notaram números estranhos nas métricas de isenção de residência apresentadas. Renan Santos explicou que as isenções não são cumulativas da forma simplificada e que a análise requer cuidado. O grupo decidiu validar esses dados com o time de formalização e fraude na próxima reunião para garantir a precisão do diagnóstico.
  - **Validação de Aprovação e Isenções**: Renan Santos confirmou via "Datadog" que a taxa de aprovação na isenção de residência está em torno de 70%, o que é considerado normal. Ficou acordado que o time deve alinhar os cálculos com o time de formalização, que possui os números detalhados, para confirmar se a taxa de isenção e o impacto da edição de endereço estão corretamente mapeados.
  - **B2B Serasa e Renda Instável**: Tatiana Nogueira comunicou a entrada da API B2B da Serasa e o fluxo de renda instável. Para a Serasa, foi adotada uma fatia de 10% dos leads em "shadow mode". A elegibilidade foi mantida em 18% para preservar a originação na casa dos 2 milhões, com expectativa de aumento conforme novas funcionalidades, como edição de dados, forem implementadas.
  - **Fluxo de Leads Serasa e Atendimento**: Leonardo Cruz e outros participantes expressaram preocupação com a nova dinâmica de leads da Serasa, que passarão a ser contatados por mensagens automáticas (WhatsApp) em vez de atendimento comercial direto. Paula Carolina Silva explicou que o atendimento inicial é automático, com transbordo para consultores se necessário.
  - **Risco de "Limbo" no Atendimento Automático**: O grupo debateu o risco de clientes ficarem sem resposta por 7 dias caso respondam às mensagens automáticas de WhatsApp sem que haja um direcionamento eficaz. Renato Gonçalves defendeu a necessidade de uma contingência ou monitoramento manual da volumetria, enquanto Luccas Speranzini ponderou sobre a necessidade de não sobrecarregar o time técnico com desenvolvimentos excessivos neste momento.
  - **Próximas Entregas e Portal de Operações**: Tatiana Nogueira listou as prioridades para a próxima semana: renda mínima, edição de endereço, fluxos de "great zone" e melhorias no portal de operações. Foi confirmado que o time comercial já possui um analista dedicado para atuar nas decisões assistidas da nova arquitetura.
  - **Jornada do Cliente e Friction na Serasa**: Rafaela Grochewski destacou a fricção na jornada da Serasa, onde o cliente vê uma simulação assertiva e, ao ser reengajado pela Creditas, precisa selecionar uma nova oferta. A equipe discutiu a necessidade de criar réguas de comunicação específicas para parceiros e, futuramente, buscar jornadas embedadas para melhorar a conversão.
  - **Estratégia de Melhoria com Parceiros**: Leonardo Cruz e Ana Lucia sugeriram que o envio de identificadores de origem do parceiro poderia permitir a personalização da tela de oferta na Creditas, reduzindo a confusão do cliente. Ficou acordado que, se o teste AB demonstrar conversão superior, a equipe terá mais força para solicitar melhorias no backlog do parceiro.
  - **Topup com CCB Mãe e Fluxo de Grey Zone**: Tatiana Nogueira explicou que o Topup com CCB mãe não terá auto serviço completo inicialmente, pois aguarda aprovação de risco. Como solução temporária, os casos cairão em "grey zone" e serão analisados pelo time de formalização no portal de operações. A equipe de motores priorizará a política automática para a primeira semana de agosto.
  - **Debate sobre Processos de Aprovação**: Luccas Speranzini criticou a morosidade do processo de aprovação pelo time de risco (Rômulo) como um gargalo para o desenvolvimento. Eduardo Costa esclareceu que a equipe de risco foi surpreendida pelo escopo da entrega. Apesar do descontentamento com o atraso, a equipe concordou em seguir com a solução de "grey zone" assistida enquanto aguarda a aprovação formal para a automação total.
  - **Validação de Regras e Aprovação para Clientes TOP**: Eduardo Costa pontuou que existem regras específicas que precisam ser adicionadas à política de contrato para clientes TOP, gerando questionamentos internos sobre a viabilidade de aprovações automáticas sem a revisão manual por um time de mesa. Andre Sanches Baliulevicius esclareceu que, caso a necessidade seja apenas de formalização, eles podem coordenar com Bruna e Raquel para acelerar o processo sem a necessidade de aprovação de Rômulo; contudo, ressaltou que, se o tema envolver riscos de fraude ou crédito, o time tem autonomia para prosseguir sem esperar por Rômulo.
  - **Automação do Segmento TOP**: Andre Sanches Baliulevicius expressou a importância de automatizar integralmente o segmento TOP, argumentando que este deveria ser o padrão para esses clientes. Tatiana Nogueira reforçou que Bruna e Vitinho acreditam que as condições para aprovação automática já estão presentes, indicando que a pendência se resume essencialmente à formalização do processo.
  - **Dependência da Iniciativa CCB Mãe**: Tatiana Nogueira informou que a implementação para clientes TOP está conectada à iniciativa de CCB mãe, a qual está sendo conduzida por outro time e possui um desenvolvimento previsto de uma a duas semanas. Esse cronograma foi identificado como um possível gargalo para o início da operação de clientes TOP com a nova política.
  - **Priorização e Urgência na Implementação**: Luccas Speranzini determinou que a iniciativa de CCB mãe não deve se tornar um gargalo para a política de contrato TOP, argumentando que a existência prévia de uma política de contrato para "first loan" torna o processo para o segmento TOP algo que deveria estar pronto rapidamente, independentemente de outros projetos. O time entrou em acordo sobre a necessidade de urgência em todas as etapas, com Eduardo Maçan acrescentando que a gestão de gargalos é um processo contínuo, onde a resolução de um problema naturalmente revela o próximo.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=9Ded54SPK04ltCfPc634DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis