---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-11-05
datetime_madrid: "2026-11-05 15:02"
datetime_brt: "2026-11-05 11:02"
source: gemini-meet-notes
drive_id: 1Ltix1PU7T0hdEG3B4SEM_LkDb58vTlgiUn1EMZ5XB8E
drive_url: null
owner: tatiana.nogueira@creditas.com
language: null
guests: [Ana Brun, Andre Da Silva Cardoso, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Dalton Concencio, Daniel Gonçalves, Daniely Luz Santos, Eduardo Costa, Eduardo Maçan, Felipe Bergamin, Felipe Lopes Cuore, Flávio Costa Schechter, Francisco Tega (Tega), Guilherme Malinski, Guilherme Mello Santos, Gustavo De Paschoa Nolasco De Castro, Henrique Carreira, Henrique Luiz Sousa, Jovana Caetano, Leonardo Cruz, Lilian Celeguim, Lucas Satiro, Lucas Souza, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Maria Moreira, Miriam Komatsu, Natasha Barros, Paula Carolina Silva, Raul Sobota, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thais Matos, Victor Barros Maciel, Vinicius Gomes Felipe, Vitor Ribeiro, Walace Silva]
absent: [Adrielly Pacheco, Angelica Souza Silva, Carolina Gancev, Chinnon Santos, Erika Miwa Takahama, Fernando Guimaraes De Andrade Ferreira Dos Santos, Gabriela Marques, Guilherme Dekker, Marcela Esteves Brito, Max Barroso, Yasmin Alves]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-11-05_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-EMZ5XB8E.md
raw_id: reu-2026-11-05-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

Reunião de validação de documentoscopia e políticas de residência com ajustes técnicos aprovados.

**Validação de Documentoscopia**
Consenso estabelecido para assumir aprovação anterior em contratos antigos.

**Política de Residência**
Decisão tomada para realizar ajustes na Trust visando consumir nova política.

**Adequações Técnicas**
Manutenção do retorno em zona cinzenta sem automação de aprovação.

## Detalhes

**Validação de Documentoscopia para Leads Top**: O problema discutido foi que cerca de 20% dos leads de Topatre passam por documentoscopia manual no primeiro empréstimo, mas essa validação não é localizada no lead Top. Bruna Iosimura sugeriu que a aprovação fosse tratada sem envio para a formalização, o que recebeu o aval de Raquel. Eduardo Costa ponderou que contratos com mais de dois anos não possuem histórico de consulta LAP, exigindo soluções alternativas de coleta para casos antigos. O consenso estabelecido foi assumir temporariamente que a documentoscopia anterior foi aprovada para esses casos, com Bruna Iosimura abrindo um chamado com o time de motores para ajustar a regra na semana seguinte, aceitando um risco operacional baixo alinhado com a formalização.

-----

**Mudança na Política de Isenção de Residência**: A discussão abordou a necessidade de migrar da política de contrato de dados mínimos para uma política específica de validação de residência integrada com a solução \`verify docs\` da \`Trust\` e \`acerta\`. Bruna Iosimura apresentou o fluxo em tela compartilhada, indicando que endereços não informados (cerca de 15%) são direcionados diretamente para \*gray zone\*. Henrique Luiz Sousa esclareceu que, em um primeiro momento, a política retornará \*gray zone\* substituindo o \*mock\*, enquanto validações de aprovação e rejeição via OCR da \`acerta\` ficarão para próximas etapas. O consenso foi realizar os ajustes necessários na \`BIU\` e na \`Trust\` para consumir a nova política.

-----

**Adequações no Orquestrador e Políticas de Motores**: O tema envolveu a avaliação técnica das mudanças necessárias no orquestrador e nos motores para suportar a nova política de residência. Ronaldo Dias e Renato Filippelli discutiram a simplicidade da alteração, visto que a nova política utiliza a LAP como input da mesma forma que a anterior. Henrique Carreira confirmou que a nova política já está atualizada para ler a LAP. A decisão técnica foi manter o retorno em \*gray zone\* no curto prazo, sem acionar fluxos automatizados de aprovação ou rejeição até que a solução de OCR seja validada.

-----

**Integração do Agente de Endereço em Shadow Mode**: O ponto central foi o andamento do agente de endereço que está rodando em \*shadow mode\* para \*auto equity\* na nova arquitetura. Maria Moreira explicou que a ferramenta realiza OCR completo, verificação de fraude e análise de documentos em nome de terceiros para embasar futuras decisões automáticas. Henrique Luiz Sousa questionou sobre a integração com a \`Trust\`, e Maria Moreira confirmou que a versão generalista já está disponível a partir do que roda em \*shadow mode\*. Guilherme Mello Santos confirmou que essas alterações arquiteturais não geram impacto imediato no aumento do percentual de isenção.

-----

**Andamento da Política do Garantidor e Alinhamentos Finais**: Tatiana Nogueira levantou o status da política do garantidor. Henrique Carreira relatou que o desenvolvimento avançou, restando apenas ajustes nos campos visíveis para a execução manual da política, com previsão de conclusão para o início da próxima semana. Tatiana Nogueira informou que a reunião com o time de formalização foi antecipada para o mesmo dia para realizar um mergulho profundo nos motivos de \*callback\* e recusas. Ficou combinado que as equipes alinharão a data de subida da política do garantidor para o começo da semana seguinte.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=p0E3anEv7Z2Ce4DnrQ9VDxITOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
