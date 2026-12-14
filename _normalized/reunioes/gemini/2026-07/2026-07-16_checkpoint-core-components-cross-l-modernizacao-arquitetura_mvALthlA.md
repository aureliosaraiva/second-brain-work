---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-07-16
datetime_madrid: "2026-07-16 16:47"
datetime_brt: "2026-07-16 11:47"
source: gemini-meet-notes
drive_id: 1clXbROE0EQ_BLzuVsC-ujOvJCiRkNMpfAI6mvALthlA
drive_url: "https://docs.google.com/document/d/1clXbROE0EQ_BLzuVsC-ujOvJCiRkNMpfAI6mvALthlA/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Daniel Gonçalves, Daniely Luz Santos, Eduardo Costa, Eduardo Maçan, Felipe Lopes Cuore, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Guilherme Malinski, Henrique Luiz Sousa, Ivan Domingos Francisco, Jovana Caetano, Leonardo Sciola, Lucas Satiro, Lucas Souza, Marcelo Rodrigues (Marcelinho), Maria Moreira, Max Barroso, Miriam Komatsu, Paula Carolina Silva, Rafaela Grochewski, Raul Sobota, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Victor Barros Maciel, Vitor Ribeiro, Yasmin Alves]
absent: [André Paz, Chinnon Santos, Erika Miwa Takahama, Guilherme Dekker, Gustavo De Paschoa Nolasco De Castro, Leonardo Cruz, Marcelo Lucio Onofre Nogueira, Marina Prevot, Vinicius Gomes Felipe]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-16_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-mvALthlA.md
raw_id: reu-2026-07-16-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

O time revisou status de entregas, refinou políticas operacionais e endereçou falhas técnicas críticas na esteira.

**Status do Milestone 3**
O grupo repriorizou pendências do Milestone 3 para o final do quarter. Metas de conversão e elegibilidade serão estruturadas em breve.

**Ajustes de Política Operacional**
Decidiu-se focar na resolução de casos da área cinzenta ao invés da filtragem antecipada. A formalização assumirá a análise de restrições antes do contato comercial.

**Correções e Integrações Técnicas**
A equipe implementará o download do relatório do Crivo no portal para eliminar acessos externos. Eventos ausentes no Customer IO serão investigados via logs.

## Detalhes

- **Introdução e Abertura**: A reunião começou com uma breve interação descontraída sobre o clima da Copa do Mundo na Espanha, observada por Aurelio Saraiva, que notou a ausência de celebrações públicas nas ruas em comparação ao Brasil, seguida pela entrada dos demais integrantes da equipe para dar início à pauta.
  - **PMO - Status do Milestone 3**: Leonardo Sciola apresentou o status das entregas do Milestone 3. Foi identificado um item pendente, referente à integração do componente do garantidor, que não está priorizado e, por sugestão de Tatiana Nogueira, será movido para o final do quarter, conforme a repriorização baseada em conversão e elegibilidade.
  - **PMO - Atualização de Pendências**: Leonardo Sciola pontuou a existência de diversos itens no Milestone 3 sem definição de datas de início e conclusão. Ronaldo Dias esclareceu que a linha de "Parcerias B2B" (item 84) já teve o desenvolvimento concluído e aguarda apenas ajustes de motores, com previsão para a próxima semana, estando dependente de filtros na PQ para a seleção de parceiros.
  - **Priorização de Novas Iniciativas**: Tatiana Nogueira informou que surgiram novas demandas não mapeadas inicialmente, especificamente a edição de dados de residência no portal de operações e o ajuste na política para tornar leads de renda instável elegíveis. O time de motores realizará ajustes na flag da PQ para viabilizar essa categoria de renda.
  - **Metas de Q3 e Rollout**: O grupo discutiu a necessidade de definir metas de rollout e métricas de conversão e elegibilidade para o Q3. Tatiana Nogueira, Ronaldo Dias e Aurelio Saraiva combinaram uma reunião adicional para estruturar essas metas e as datas de entrega, visando evitar projeções de longo prazo e focar em alinhamentos de curto prazo.
  - **Grey Zone na Política de Contrato**: Tatiana Nogueira apresentou o mapeamento de casos de "Grey Zone" (área cinzenta) na política de contratos, onde clientes estão caindo em fluxos de fallback. O objetivo é reduzir esse volume para atingir a meta de 30% no Q3, necessitando de viabilização de funcionalidades para os times de formalização, crédito e comercial.
  - **Fluxo de Tratamento de Restrições**: A equipe debateu a atuação em casos de restrições (judiciais, administrativas, etc.). Felipe Lopes Cuore e Ronaldo Dias esclareceram que o fluxo ideal envolve a formalização analisar a restrição antes de direcionar para o comercial ou o cliente, para evitar erros em casos que requerem resolução manual, como débitos não pagáveis via API.
  - **Papel da Formalização e Mesa**: Foi reforçado que, em casos de garantias, a responsabilidade de análise recai sobre a formalização. O grupo discutiu que a política deve detalhar o restritivo no portal de operações para que a formalização ou o comercial saibam exatamente o que solicitar ao cliente, priorizando a intervenção da mesa antes do contato com o cliente em casos complexos.
  - **Tratamento vs. Filtragem de Cenários**: Renato Filippelli questionou a possibilidade de antecipar validações para filtrar casos antes de entrarem na nova esteira. No entanto, Ronaldo Dias e o grupo concordaram em focar prioritariamente no tratamento dos casos (resolução), em vez da filtragem imediata, para não comprometer o objetivo de curto prazo.
  - **Fluxo de Retorno do Cliente**: Sobre o processo de retorno do cliente após resolução de restrições, o consenso é que a formalização deve receber o caso na decisão assistida, sinalizar a pendência ao comercial, e apenas após a confirmação de que o cliente resolveu, rodar a política novamente.
  - **Política de Dados Mínimos**: Bruna Iosimura sugeriu o resgate da política de "Dados Mínimos" para realizar uma filtragem prévia de clientes inelegíveis (ex: casos de fraude) antes das etapas de biometria e documentoscopia. Embora o grupo reconheça o benefício de custo e eficiência, Tatiana Nogueira e Marcelo Rodrigues alertaram para o risco de impactar negativamente a experiência do cliente ao colocar empecilhos muito cedo no funil.
  - **Situação do Gravame e IQ**: O grupo discutiu o tratamento de restrições de gravame, especificamente casos de IQ (Indicação de Quitação) e débitos externos. Foi esclarecido que, atualmente, a esteira não aceita IQ externo, e a estratégia será sinalizar ao cliente a necessidade de regularização ou troca de garantia, sem rodar a política completa até que o cliente confirme a resolução.
  - **Configuração de Top/AP**: Felipe Lopes Cuore mencionou que as regras para Top/AP já estão escritas, mas não foram configuradas. A equipe alinhou que essas regras podem ser configuradas no motor para validar documentos e gravames, mantendo o fluxo de formalização para aprovação.
  - **Experiência de Autoserviço**: Rafaela Grochewski expressou preocupação com a complexidade da interface ao oferecer múltiplas opções de resolução para o usuário. Foi discutido que o objetivo é simplificar as alternativas apresentadas, utilizando aprendizados de fluxos anteriores onde o time comercial copiava frases padronizadas para alinhar com o cliente.
  - **Caso de UF Divergente**: O time analisou o caso de "UF Divergente" (licenciamento do veículo em estado diferente da residência do cliente), que representa 12% dos casos. Discutiu-se a necessidade de o cliente informar o endereço do veículo caso decida manter a divergência, devido a riscos de retomada e fiscalização, além da complexidade de taxas tributárias que motivam o cliente a manter o licenciamento em outro estado.
  - **Documentoscopia**: Ronaldo Dias apontou falhas (erros) na consulta de documentoscopia em 8 dos 44 casos analisados na nova esteira. Flávio Costa Schechter comprometeu-se a priorizar a análise técnica desses erros para evitar que clientes sejam prejudicados, dada a importância de garantir a integridade do processo na esteira nova.
  - **Políticas de Re-execução e Alertas Bassem**: Tatiana Nogueira, Felipe Lopes Cuore e Bruna Iosimura debatem quando reexecutar políticas de crédito, enfatizando a necessidade de definir prazos e volume de dados para evitar custos desnecessários. Sobre os Alertas Bassem, Bruna Iosimura aponta que 15% dos casos envolvem fraude ou vítimas com situações sensíveis, como falsificação de identidade, o que inviabiliza a automação, sendo necessário envio para análise manual ou mesa de crédito conforme o nível de risco.
  - **Visibilidade de Dados de Crédito no Portal**: Ronaldo Dias reporta problemas na aba de análises, onde dados de certas políticas não retornam via "external ID", dificultando a consulta. Flávio Costa Schechter observa que, como a automação de crédito ainda está em fase de teste, o time de formalização utiliza o Crivo para obter informações adicionais, embora essa não seja uma solução viável a longo prazo.
  - **Correções na Aba de Análises**: Aurelio Saraiva, Ronaldo Dias e Renan Santos discutem a falta de retorno de dados na interface de programação de aplicações (API) para certos leads, levantando a possibilidade de erro na chamada ou permissões de acesso. Decidiu-se ajustar a interface para que os dados sejam exibidos de forma colapsada, incluindo o nome da política para facilitar a identificação, e Renan Santos propõe a liberação da aba de análises para formalização e crédito para permitir o download do PDF do Crivo diretamente, eliminando a necessidade de acesso externo.
  - **Automação de Topup na Nova Arquitetura**: Felipe Lopes Cuore questiona a previsão de implementação do Topup na nova arquitetura. Renan Santos esclarece que a expectativa era iniciar essa semana e que a automação deve aproveitar os dados da primeira operação, mantendo a consistência sem necessidade de reprocessamento manual, caso a configuração esteja correta.
  - **Desafios Técnicos na Sincronização de Ativos em Topup**: Guilherme Malinski e Marcelo Rodrigues detalham que, na esteira antiga, a automação da Molicar causava divergências em fluxos de Topup ao rodar novamente a aplicação sobre a placa. Renan Santos explica que a nova esteira deve capturar os dados da Enfocar na entrada, evitando essa recriação. Marcelo Rodrigues alerta sobre a complexidade de manter o "asset ID" correto e a necessidade de validar se a troca de veículo ou de versão altera a lógica da esteira.
  - **Alinhamento do Fluxo de Topup**: Renan Santos, Marcelo Rodrigues e Felipe Lopes Cuore concordam em confirmar com Tatiana Nogueira e Eduardo Costa a correta implementação do fluxo de Topup na nova arquitetura. Felipe Lopes Cuore assume a responsabilidade de alinhar com os times de motores e crédito para garantir que regras como gravame, documentoscopia e a automação da Molicar estejam integradas adequadamente, visto que o time de desenvolvimento atual pode não ter o contexto histórico da esteira anterior.
  - **Falhas de Disparo de Eventos no Customer IO**: Ronaldo Dias identifica a ausência de disparos de eventos como "contract generation" no Customer IO, afetando o reengajamento de clientes que não avançam na jornada. Aurelio Saraiva explica que existem filtros baseados em produto, vínculo de pessoa na aplicação e necessidade de contato no Hermes, mas nota que mesmo passos esperados como "formalization analysis" e "contract onboarding" não aparecem na lista.
  - **Investigação de Logs e Filtros de Comunicação**: O time, incluindo Renato Filippelli, Ronaldo Dias, Aurelio Saraiva e Renan Santos, analisa a falta de logs dos eventos. Aurelio Saraiva esclarece que os eventos enviados ao Active Campaign são assíncronos e o problema pode residir no processamento ou em um filtro desconhecido. Renan Santos sugere verificar se existe um limite de eventos por usuário ou filtros específicos nos passos.
  - **Plano de Debugging para Comunicação**: O grupo decide que Renato Filippelli tentará acionar alguém da equipe de comunicação para analisar possíveis filtros. Em paralelo, Aurelio Saraiva sugere disparar o evento manualmente para testar o recebimento. Ronaldo Dias menciona que continuará investigando com a equipe de risco a falha no retorno de dados via "external ID" na API de Decisioning.
  - **Acesso ao Crivo**: A reunião encerra com o consenso de que, idealmente, o acesso direto de formalização ao Crivo deve ser descontinuado assim que a visualização de documentos e relatórios estiver totalmente funcional dentro do portal.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=VlzQcPmGXEoZulnz_Fb6DxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
