# ð Observações  

 mai. 29, 2026

## GT Estratégico Novo AE

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Fabio Zveibil](mailto:fabio.zveibil@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Karina Lima Guimarães Firmino](mailto:karina.firmino@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Igor Oliveira~~](mailto:igor.oliveira@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com) [~~Marcos Masuchi~~](mailto:marcos.masuchi@creditas.com) [~~Vinicius Goromar~~](mailto:vinicius.goromar@creditas.com.br) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Renato Gonçalves~~](mailto:renato.goncalves@creditas.com.br)

Anexos [GT Estratégico Novo AE](https://calendar.google.com/calendar/event?eid=Yms4MWs4ZG9sb3JldTlsN3EyanZ2bGUzNDdfMjAyNjA1MjlUMTMwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - GT Estratégico Novo AE](https://docs.google.com/document/d/1ieSmxd6hkSrBozvV4BOzRP_IwdoA9JU0Xrq7nxtwNl4/edit)

  
  

### Resumo

O grupo alinhou metas de conversão e arquitetura de dados via roadmap unificado para o terceiro trimestre.  
  
**Análise de conversão inicial**  
A baixa conversão nas propostas foi atribuída à ausência de direcionamento aos clientes. O time de CRM implementará correções imediatas no fluxo de comunicação.  
  
**Arquitetura e Governança Técnica**  
Decidiu-se pela padronização do orquestrador para centralizar decisões de risco. Implementações de eventos de dados seguirão maior rigor para evitar problemas de latência.  
  
**Roadmap e Prioridades Estratégicas**  
O foco permanece nas funcionalidades de pós-oferta e reestruturação, postergando simuladores de crédito. Foi decidido que um roadmap único via PMO será estruturado.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Carolina Gancev\] Corrigir dados Mixpanel: Investigar a implementação dos dados de front do Mixpanel com o time de dados para resolver inconsistências, duplicações e latência de eventos.
  - \[Carolina Gancev\] Compartilhar diagnóstico de dados: Compartilhar com Luccas Speranzini o diagnóstico completo sobre as inconsistências de dados do Mixpanel encontrados em diversos produtos.
  - \[Tatiana Nogueira\] Alinhar política crédito: Realizar o alinhamento sobre a política de crédito e a proxy do Banco Central com o time de motores e Nolasco.
  - \[Rafaela Grochewski\] Analisar gravações Hotjar: Analisar as gravações do Hotjar para identificar possíveis causas dos problemas nos eventos do front.
  - \[Carolina Gancev, Rafaela Grochewski\] Criar treinamento operacional: Elaborar um material de apoio e treinamento para operacionalizar a transição dos usuários para o novo portal de operações.
  - \[Aurelio Saraiva\] Revisar fluxo backoffice: Realizar uma conversa técnica com o time da A Factory para entender o fluxo de solução do backoffice e avaliar a compatibilidade dos componentes.
  - \[Tatiana Nogueira\] Alinhar roadmap: Organizar alinhamento sobre o planejamento com Deck e Maria.
  - \[Luccas Speranzini\] Investigar calculadora: Analisar limitações da ferramenta atual com base nos dados do conversacional.
  - \[Tatiana Nogueira\] Organizar isenções: Estruturar as frentes de trabalho para vistoria, renda e residência.
  - \[O grupo\] Analisar fallback: Levantar volumetrias e casos de uso para definir a necessidade de um fluxo para consultor.
  - \[Carolina Gancev\] Apresentar experiência: Demonstrar a experiência dos casos de uso na reunião da próxima semana.
  - \[Tatiana Nogueira\] Roadmap consolidado: Apresentar o planejamento genérico atualizado de todas as frentes na próxima semana.

  
  

### Detalhes

  - **Abertura e Agenda da Reunião**: Tatiana Nogueira iniciou a reunião apresentando as pautas, que incluem os resultados da primeira entrega, o status da próxima e o planejamento para trazer datas mais firmes para as entregas.
  - **Gargalo na Seleção de Propostas**: Lucas Satiro identificou um problema de volumetria, no qual apenas 11% dos clientes chegam a escolher a proposta, enquanto o esperado para esse público no autoserviço seria 32%.
  - **Causa Provável da Baixa Conversão**: A hipótese levantada é que a baixa conversão ocorre porque os clientes não recebem direcionamento ou mensagens avisando sobre a tela de proposta disponível.
  - **Correção no Fluxo de Comunicação**: O time de CRM abriu um chamado com o time de comunicação para resolver a falta de avisos, com a expectativa de que a correção seja implementada entre o dia da reunião e a próxima segunda-feira.
  - **Desafios nos Dados de Front-end**: Lucas Satiro pontuou que o time de analytics está construindo tabelas a partir do Mixpanel e Bird para obter melhor visibilidade, com a consolidação dos dados de front-end tendo sido finalizada recentemente.
  - **Governança na Implementação de Dados**: Carolina Gancev alertou para a necessidade de maior rigor na implementação de eventos no Mixpanel, visto que problemas de duplicação, latência e eventos incorretos estão afetando a análise de diversos produtos, incluindo Home Equity e seguros.
  - **Análise do Funil e Fluxo de Fallback**: Lucas Satiro e Tatiana Nogueira notaram uma leve melhora na conversão do fluxo de fallback, mas a performance ainda está abaixo do esperado, sendo necessário monitorar a maturação dos leads após a regra de descarte ter sido ajustada para 7 dias.
  - **Divergências na Política de Crédito**: Ronaldo Dias e Lucas Satiro identificaram que leads estão sendo negados indevidamente na esteira antiga devido a uma divergência na política de crédito comparada à esteira nova, especificamente no tratamento de dívidas declaradas (IQ).
  - **Ajuste Técnico no IQ**: Ronaldo Dias explicou que leads que declaram possuir IQ já serão filtrados para a esteira antiga antes de entrarem na nova, mas ainda há um desafio de alinhamento com a política de proxy do BACEN que precisa ser resolvido.
  - **Análise de Gravações do Hotjar**: Rafaela Grochewski propôs a utilização das 340 gravações do Hotjar coletadas até o momento para analisar inconsistências e entender melhor os comportamentos dos usuários que levam às quedas no funil.
  - **Atualização do Roadmap de Ferramentas**: Tatiana Nogueira confirmou que as funcionalidades de cartão estão prontas para lançamento, os eventos de front-end foram finalizados e o portal de operações com decisões assistidas já foi implantado.
  - **Implementação de Design System**: Carolina Gancev reforçou a importância de utilizar o novo design system e o MCP para integração, com disponibilidade de acesso dev mode para desenvolvedores que necessitarem.
  - **Planejamento Automatizado via PMO**: Para evitar a sensação de tarefas que duram meses sem entregas parciais, Tatiana Nogueira se comprometeu a criar um roadmap único automatizado via PMO, detalhando as fases de cada entrega.
  - **Progresso em Vistoria e Portal de Operações**: Lucas Souza detalhou que o projeto de vistoria foi dividido em três partes (componente front, portal de operações e decisões assistidas), com a finalização do componente de front prevista para o início da próxima semana.
  - **Migração de API e Contratos**: Guilherme Malinski informou que a migração da API da versão 1.9 para 3.0 foi concluída, restando apenas a criação dos componentes de assinatura de contrato na tela.
  - **Mudança no Fluxo de Formalização**: Luccas Speranzini e Andre Sanches Baliulevicius discutiram a mudança na lógica de formalização para um modelo baseado em tarefas, exigindo alinhamento rigoroso com os times de fraude e política de decisões.
  - **Arquitetura e Decisões Assistidas**: Aurelio Saraiva confirmou que o retorno do orquestrador será padronizado, permitindo que a política de risco rode independente de a tarefa ser realizada por um humano ou por um agente de IA.
  - **Treinamento Operacional**: Carolina Gancev sugeriu a criação de materiais de apoio e treinamento para que os operadores se adaptem ao novo portal, reduzindo a curva de aprendizado decorrente das mudanças no fluxo de trabalho.
  - **Integração com Agentes de Backoffice**: Tatiana Nogueira e Aurelio Saraiva discutiram a integração com agentes de backoffice, ressaltando que, embora seja uma iniciativa prevista para o final do Q3, a implementação requer análise técnica de governança e componentes.
  - **Centralização da Tomada de Decisão**: Aurelio Saraiva enfatizou a importância de garantir que o processo de decisão seja centralizado e consistente, independentemente de ser executado por humanos ou agentes, para evitar julgamentos divergentes.
  - **Solicitação de Simulador de Crédito**: Tatiana Nogueira e Gabriela Marques trouxeram a pauta de criar uma calculadora ou simulador para clientes em momento de consideração, mas o grupo decidiu não priorizar isso agora para não desviar o foco da migração da nova arquitetura.
  - **Aprendizados sobre Simuladores**: Ronaldo Dias relembrou que experimentos anteriores com simuladores de taxa não trouxeram bons resultados, sugerindo cautela e uma abordagem baseada em dados atuais antes de propor novas ferramentas.
  - **Foco no Pós-Oferta**: Luccas Speranzini concluiu que o grupo deve manter o foco nas funcionalidades de pós-oferta e no refinamento da arquitetura atual, tratando demandas de pré-oferta como uma discussão separada.
  - **Prioridades do Time de Reestruturação**: Amanda Martins Castanheira informou que o foco para junho será a reestruturação e refinanciamento de CCB Filhote, com a antecipação da entrega de débitos veiculares para a próxima semana.
  - **Evolução de Top-ups**: Amanda Martins Castanheira detalhou que as próximas etapas de top-ups incluirão a migração para a versão CCB Mãe e a inclusão de casos complexos como renda, residência e vistoria.
  - **Premissas para Clientes Internos**: Aurelio Saraiva estabeleceu a premissa de que clientes internos em dia são considerados "clientes ouro", devendo o processo minimizar a solicitação de novos dados e focar no reaproveitamento de informações existentes.
  - **Adaptação para o consultor com CCB mãe**: Amanda Martins Castanheira afirmou que os formatos existentes atualmente não atendem ao consultor com CCB mãe, sendo necessário realizar algum desenvolvimento ou adaptação. Tatiana Nogueira propôs retomar o assunto na próxima semana para analisar os casos sugeridos por Carolina Gancev. O grupo discutiu a possibilidade de descartar a criação de um fluxo de callback caso o impacto na originação não seja alto, evitando assim um esforço temporário, e Amanda Martins Castanheira confirmou que Zé já está monitorando essa volumetria. Ficou definido que, na próxima semana, o grupo trará a volumetria e os casos para decidir sobre a necessidade do fluxo de callback, integrando essa análise ao tema geral de impacto na originação.
  - **Apresentação da experiência**: Carolina Gancev informou que não seria possível apresentar a experiência durante a reunião atual por falta de tempo, ficando acordado que a apresentação será realizada na semana seguinte.
  - **Status de aquisição e roadmap**: Carolina Gancev solicitou a apresentação do status de aquisição pelo menos uma vez a cada 15 dias, alinhando a comunicação com Tatiana Nogueira. Tatiana Nogueira mencionou que, no momento, essas informações estão concentradas em parcerias. O grupo decidiu que Tatiana Nogueira utilizará a reunião do PMO realizada à tarde para alinhar item a item e estruturar um roadmap geral, com o compromisso de apresentar esse roadmap para todos os participantes na semana seguinte.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=GlRp7BC7O8NAEDxtOqDgDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis