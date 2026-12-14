---
title: GT Estratégico Novo AE
date: 2026-09-18
datetime_madrid: "2026-09-18 16:00"
datetime_brt: "2026-09-18 11:00"
source: gemini-meet-notes
drive_id: 1d79aFQol16Zxs2mz3KZ8s6ON84jS90E1A9P83V8Hwm4
drive_url: null
owner: null
language: null
guests: [Aline Pacheco Ferreira, Andre Sanches Baliulevicius, Aurelio Saraiva, Beatriz Sanches Da Silva, Carolina Gancev, Eduardo Costa, Eduardo Maçan, Fabio Zveibil, Felipe Bergamin, Flávio Costa Schechter, Gabriela Marques, Guilherme Dekker, Guilherme Malinski, Karina Lima Guimarães Firmino, Leonardo Sciola, Lucas Satiro, Lucas Souza, Luccas Speranzini, Maria Moreira, Paula Carolina Silva, Raquel Freitas, Renan Santos, Renato Gonçalves, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thiago Goncalves, Tiago Corga, Vinicius Goromar]
absent: [Ana Lucia, Henrique Luiz Sousa, Igor Oliveira, Leonardo Cruz, Marcos Masuchi]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-18_gt-estrategico-novo-ae/gemini-83V8Hwm4.md
raw_id: reu-2026-09-18-gt-estrategico-novo-ae
---

# GT Estratégico Novo AE

## Resumo

Estabilidade do sistema Infocar e validação do fornecedor Nortx

**Instabilidade e fornecedor alternativo**
Decisão tomada para prosseguir com a validação do fornecedor Nortx para garantir estabilidade.

**Metricas de conversao**
Conversao baixa afetada por problemas na esteira e instabilidade.

**Migracao CRM**
Planejamento focado na migracao das reguas transacionais para o Braze.

## Detalhes

- **Instabilidade do Infocar e Fornecedor Alternativo**: A instabilidade do sistema Infocar no início da semana gerou problemas nas aprovações automáticas de contratos e impactou a esteira como um todo, conforme apontado por Tatiana Nogueira. Flávio Costa Schechter informou que a equipe está estudando um fornecedor alternativo chamado Nortx, com contrato e produto já precificados, para colocar em produção o mais rápido possível e garantir maior estabilidade. A decisão é prosseguir com a validação deste novo fornecedor para mitigar futuras quedas.
  - **Análise do Funil de Conversão e Métricas de Setembro**: Lucas Satiro apresentou os dados gerais do mês, indicando que a unidade de negócios está capturando 5.4% dos aprovados totais e 11% dos aprovados diretos em setembro. O problema central discutido foi a baixa conversão após a escolha da proposta, intensificada pela instabilidade do Infocar e pela entrada do público com IQ, o que gerou erros de formalização e queda de leads. Tatiana Nogueira esclareceu que o IQ externo foi implantado e os ajustes restantes devem ser concluídos entre hoje e segunda-feira para normalizar 100% dos casos. Gabriela Marques questionou se a quebra de tela era um bug da nova esteira, e Tatiana Nogueira respondeu que a taxa de 30% é similar à esteira atual, exigindo um trabalho futuro de melhoria de experiência e convencimento.
  - **Implementação de Débitos Veiculares e IQ Externo**: Tatiana Nogueira detalhou as entregas recentes, incluindo a viabilização do tratamento de débitos veiculares combinados com outras restrições e a entrada do IQ externo. Luccas Speranzini questionou como funciona a jornada do cliente, ao que Tatiana Nogueira explicou que a pessoa cliente identifica o débito na tela de resumo, dá o aceite, e o pagamento é realizado via BSP sem passar pela formalização. Sobre o IQ externo, Tatiana Nogueira explicou que o fluxo depende do comercial e da formalização para solicitar o boleto e quitar via BSP. Luccas Speranzini solicitou o compartilhamento do mapeamento atualizado dessas jornadas no grupo, pedido atendido por Tatiana Nogueira.
  - **Evolução do Agente de Inteligência Artificial e Documentos**: Tatiana Nogueira relatou que o agente de inteligência artificial agora consegue atuar em documentos de identidade e realizar transbordo para consultores via planilha, permitindo que consultores enviem documentos solicitados por WhatsApp e avancem de etapa. Guilherme Dekker complementou que, para perfis ouro, o fechamento de pastas é automático pelo agente, mas apontou como problema a alta taxa de rejeição de documentos na política de formalização. Andre Sanches Baliulevicius e Guilherme Dekker discutiram exemplos específicos de rejeição por documentoscopia, como RGs sem o número do CPF escrito, e Andre Sanches Baliulevicius sugeriu revisar a política junto ao time de formalização, além de mencionar testes com um segundo fornecedor de documentoscopia automática para melhorar a conversão.
  - **Ajustes na Esteira, Experiência de Telas e Descarte de Leads**: Luccas Speranzini levantou dúvidas sobre o baseline adequado para medir o desempenho do agente de inteligência artificial na nova esteira de Auto Equity e sugeriu trazer casos reais de experiência gravada para discussão. Tatiana Nogueira confirmou que casos já foram compartilhados e serão trazidos para este fórum na próxima reunião. Tatiana Nogueira também mencionou melhorias na assinatura em tela para evitar perdas de token, e a equipe de Guilherme Dekker disponibilizou o histórico de conversas para os consultores. Lucas Satiro questionou sobre o descarte de leads pelo agente, e Guilherme Dekker explicou que o agente insiste com a pessoa cliente antes de descartar, mas a equipe pode alterar esse comportamento se desejado.
  - **Elegibilidade e Gargalos no Fluxo de Aprovação**: Luccas Speranzini fez um apanhado sobre a elegibilidade atual, apontando que a ausência de atuação em parcerias (cerca de 50%) e garantidores (cerca de 30%) resulta em uma elegibilidade combinada de aproximadamente 35%, o que explica o baixo percentual de aprovados. Luccas Speranzini argumentou que o share baixo decorre da baixa conversão e da necessidade de otimizar o atendimento comercial e o agente de inteligência artificial, além de corrigir pequenas fricções na esteira e regras de política de contrato. Tatiana Nogueira concordou e destacou que a próxima semana trará refinamentos para perfis de garantidores, B2B e top-up, com a expectativa de aumentar o tráfego e a conversão.
  - **Desenvolvimento e Regras do Produto Top-Up**: Fabio Zveibil questionou o andamento e a solução técnica do produto top-up, focando em garantir que funcione com um clique para a pessoa cliente. Tatiana Nogueira explicou que a experiência online usa o autoatendimento, exigindo apenas biometria, confirmação de chave Pix e assinatura de contrato, com aprovação majoritariamente automática e quitação via BSP. Fabio Zveibil expressou preocupação com possíveis travamentos na política de contrato, sugerindo a criação de uma política específica para top-up (fast track), ponto reforçado por Gabriela Marques e Andre Sanches Baliulevicius, que mencionou que o time de motores está revisando o caminho das políticas. Flávio Costa Schechter informou que um banco de dados organizado de políticas está sendo montado, o que dará visibilidade a Luccas Speranzini e demais participantes.
  - **Planejamento do CRM: Migração do Customer.io para o Braze**: Aline Pacheco Ferreira apresentou o planejamento do time de CRM, dividindo-o em relacional e transacional, e destacando que o foco atual é migrar as réguas transacionais da Customer.io para a ferramenta oficial Braze para obter maior controle analítico e personalização. Aline Pacheco Ferreira detalhou o cronograma, que inclui validação de conceitos e eventos com Renan Santos, revisão de jornadas e conteúdos anteriores, criação de um IP exclusivo para transacional com aquecimento previsto até o início de novembro, e posterior migração completa. Guilherme Dekker pontuou que o atendimento por inteligência artificial dentro da janela de 24 horas da Meta pode reduzir a necessidade de mensagens transacionais tradicionais, embora Aline Pacheco Ferreira tenha ressaltado que as réguas estruturais precisam existir caso a pessoa cliente não responda.
  - **Limitações de Janela de Mensagens do WhatsApp e Atuação da Inteligência Artificial**: Luccas Speranzini, Aline Pacheco Ferreira e Guilherme Dekker discutiram as limitações impostas pela Meta no WhatsApp, onde o primeiro contato exige o envio de templates antes de abrir a janela de conversação de 24 horas. Guilherme Dekker argumentou que a inteligência artificial pode manter o engajamento ativo dentro de 24 horas para evitar o encerramento da janela, enquanto Aline Pacheco Ferreira confirmou que as réguas de cadência continuam necessárias estruturalmente para lidar com a falta de resposta das pessoas clientes.
  - **Retomada de Clientes e Identificação de Leads Recorrentes**: Renato Gonçalves, Luccas Speranzini e Eduardo Maçan debateram como manter o canal aberto e evitar o limbo para pessoas clientes que retornam após semanas sem interagir. Luccas Speranzini propôs estimular o início conversacional via web com botões chamativos para que a pessoa usuária fale diretamente com o agente de inteligência artificial sem passar por CRM transacional. Tatiana Nogueira confirmou que há um desenho de botão na escolha de oferta para direcionar ao WhatsApp. Eduardo Maçan e Andre Sanches Baliulevicius discutiram a complexidade e os riscos de segurança ao abrir dados de lead com base em sessões de login ou marcações de navegador para reconhecer a mesma pessoa em dispositivos diferentes.
  - **Estratégia de CRM Relacional e Fim do Fallback**: Aline Pacheco Ferreira e Tatiana Nogueira abordaram o bloco relacional do CRM, que atualmente atende leads descartados vindos da esteira antiga por meio de fallback. Tatiana Nogueira explicou que o objetivo é eliminar o fallback e realizar os descartes diretamente na nova esteira, exigindo a criação de regras relacionais específicas para a nova arquitetura. Aline Pacheco Ferreira confirmou que a fase inicial replicará a estratégia existente, enquanto a personalização avançada com motivos de descarte ficará para uma segunda fase. Luccas Speranzini e Tatiana Nogueira encerraram a reunião combinando o compartilhamento de jornadas no canal do grupo.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=CP0F-DgX2vFRShecG8y_DxIYOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
