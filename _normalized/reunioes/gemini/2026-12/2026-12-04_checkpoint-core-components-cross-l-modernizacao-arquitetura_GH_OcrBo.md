---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-12-04
datetime_madrid: "2026-12-04 21:22"
datetime_brt: "2026-12-04 17:22"
source: gemini-meet-notes
drive_id: 120mx1l503ZB58-8Oon3XuuatqCY-le9-xEeGH_OcrBo
drive_url: null
owner: tatiana.nogueira@creditas.com
language: null
guests: [Adrielly Pacheco, Ana Brun, Andre Da Silva Cardoso, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Dalton Concencio, Daniel Gonçalves, Eduardo Maçan, Erika Miwa Takahama, Felipe Bergamin, Felipe Lopes Cuore, Flávio Costa Schechter, Francisco Tega (Tega), Guilherme Malinski, Guilherme Mello Santos, Gustavo De Paschoa Nolasco De Castro, Jovana Caetano, Julia Santos, Lais Helena Silva Froes, Lilian Celeguim, Lucas Satiro, Lucas Souza, Marcelo Lucio Onofre Nogueira, Miriam Komatsu, Paula Carolina Silva, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thais Matos, Vilka Beckler, Vinny Albuquerque, Vitor Ribeiro, Walace Silva, Weverton De Souza Cruz, Yasmin Alves]
absent: [Angelica Souza Silva, Chinnon Santos, Daniely Luz Santos, Eduardo Costa, Fernando Guimaraes De Andrade Ferreira Dos Santos, Gabriela Marques, Guilherme Dekker, Henrique Carreira, Henrique Luiz Sousa, Leonardo Cruz, Marcela Esteves Brito, Marcelo Rodrigues (Marcelinho), Maria Moreira, Max Barroso, Natasha Barros, Raul Sobota, Renan Santos, Renato Filippelli, Vinicius Gomes Felipe]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-12-04_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-GH_OcrBo.md
raw_id: reu-2026-12-04-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

Revisão da disponibilidade de dados para rollout e alinhamento de métricas críticas via cruzamento de tabelas

**Disponibilidade de dados**
Metade dos dados solicitados para o rollout já está disponível na nova arquitetura. A equipe priorizou a revisão de itens parciais e o detalhamento de casos pendentes.

**Cruzamento de tabelas**
A obtenção da data final de pagamento exigirá o cruzamento de tabelas na nova arquitetura. O grupo concordou que essa solução técnica é aceitável para o monitoramento diário.

**Alinhamento de métricas**
Métricas críticas como tempo de fila e reanálise foram debatidas para garantir o cálculo correto de SLA. Testes práticos foram definidos para validar a viabilidade estrutural atual.

## Detalhes

**Contexto e Panorama Geral da Disponibilidade de Dados para Rollout**: Tatiana Nogueira iniciou a reunião destacando a necessidade de alinhar os dados para a gestão das esteiras de rollout. Com base em uma planilha consolidada por Weverton De Souza Cruz, foi apresentado que 54% dos dados solicitados (18 itens) já estão disponíveis na nova arquitetura, 27% (9 itens) constam como parciais, 12% (4 itens) não possuem equivalente mas estão no radar, e há 2 casos a validar. A prioridade imediata do grupo é revisar os nove itens parciais, validar os dois pendentes e detalhar os quatro casos sem equivalente.

-----

**Avaliação de Dados Parciais e Cruzamento de Tabelas**: O grupo discutiu o item parcial referente ao lead pago e data de pagamento. Weverton De Souza Cruz explicou que a tabela \`application step\` possui a data de início, mas carece da data final de pagamento, exigindo um cruzamento de tabelas. Felipe Lopes Cuore destacou que a data final de pagamento é imprescindível para monitorar a originação diária, horários e cálculo de SLA. Matheus Costa Dos Santos pontuou que a informação existe na tabela de steps e pode ser obtida via join. Tatiana Nogueira e Felipe Lopes Cuore concordaram que, embora não seja o cenário ideal de tabela única, o cruzamento é aceitável e não representa um obstáculo para o andamento.

-----

**Status de Itens Sem Equivalente**: Weverton De Souza Cruz informou que os quatro itens classificados inicialmente como sem equivalente referem-se à caracterização. O dado já foi persistido por Ronaldo Dias, um chamado foi aberto no Cateló, e a equipe aguarda apenas a conclusão da liberação para que se tornem equivalentes.

-----

**Camadas de Arquitetura de Dados e Histórico**: Weverton De Souza Cruz explicou que os dados são armazenados na camada \`delivery\` ou \`trusted\`, dependendo do andamento das construções que sofreram uma pausa devido à migração do Databricks. Felipe Lopes Cuore questionou sobre a disponibilidade de dados de legado anteriores a julho, período em que iniciaram na nova arquitetura. Weverton De Souza Cruz confirmou que há garantia de dados na nova arquitetura a partir de julho, enquanto o histórico anterior ainda precisa ser verificado com a equipe. Tatiana Nogueira reforçou que pequenas lacunas de dados podem ser ajustadas pontualmente sob demanda.

-----

**Validação de Métricas Críticas de Fila e Reanálise**: A reunião abordou os itens pendentes de validação, focando no tempo do lead na fila antes da análise e na identificação de reanálises. Julia Santos e Paula Carolina Silva ressaltaram que esses pontos afetam diretamente formalização e crédito, pois o mesmo cliente pode retornar diversas vezes ao fluxo. Matheus Costa Dos Santos detalhou que para calcular o lead time são necessários os eventos de envio para a mesa e a conclusão da análise, enquanto a reanálise exige o rastreio de refluxos e rependências. Vilka Beckler acrescentou que a equipe utiliza o número da análise para acompanhar essa evolução. Tatiana Nogueira solicitou que Weverton De Souza Cruz realize testes com Ingrid antes da próxima reunião na terça-feira para definir se a estrutura atual é viável.

-----

**Planejamento da Reunião de Alinhamento de Terça-Feira**: Para a próxima reunião agendada para terça-feira, Felipe Lopes Cuore sugeriu estruturar a discussão dividindo por blocos de áreas na ordem da esteira (crédito, comercial e formalização) para facilitar a validação dos dados. Tatiana Nogueira acolheu a sugestão e estipulou a lição de casa para que os participantes revisem a planilha de dados antes do encontro decisivo.

-----

**Orientações Técnicas sobre Regras de Negócio Complexas**: Em conversa posterior, Matheus Costa Dos Santos orientou Weverton De Souza Cruz sobre como traduzir regras complexas, como lead time e reanálise, para as áreas de negócio. Matheus Costa Dos Santos explicou que conceitos como refluxo, reprovação e reenvio exigem explicações lúdicas e casos de uso reais com telas ou queries validadas, visto que as áreas de negócios podem ter dificuldades com a interpretação técnica bruta de múltiplas origens. Weverton De Souza Cruz ponderou sobre as limitações de criar novas colunas prontas, e Matheus Costa Dos Santos sugeriu o caminho alternativo de fornecer a regra da query acompanhada de validação prática com a participação de Julia Santos e Paula Carolina Silva para evitar contestações.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=bamX0IyK0W4BLRr882aDDxITOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
