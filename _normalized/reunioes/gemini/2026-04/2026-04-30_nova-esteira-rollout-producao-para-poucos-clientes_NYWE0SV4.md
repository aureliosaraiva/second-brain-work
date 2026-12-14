---
title: Nova Esteira - Rollout Produção (Para poucos clientes)
date: 2026-04-30
datetime_madrid: "2026-04-30 17:31"
datetime_brt: "2026-04-30 12:31"
source: gemini-meet-notes
drive_id: 1xfdtlMlMMNO3Cxj_2NDRw-rbsEQRisT0gnvNYWE0SV4
drive_url: "https://docs.google.com/document/d/1xfdtlMlMMNO3Cxj_2NDRw-rbsEQRisT0gnvNYWE0SV4/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Andre Sanches Baliulevicius, Aurelio Saraiva, Eduardo Costa, Erika Miwa Takahama, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Guilherme Malinski, Gustavo Bertolino, Gustavo De Paschoa Nolasco De Castro, Henrique Luiz Sousa, Julia Santos, Lilian Celeguim, Lucas Satiro, Lucas Souza, Mariana Munari Sampaio, Marina Prevot, Natan Rodrigues De Oliveira, Raul Sobota, Renan Santos, Renato Filippelli, Ronaldo Dias, Silvio Luiz Gualberto Junior, Tatiana Nogueira, Thiago Kido, Vinicius Rodrigues, Yasmin Alves]
absent: [David Gomes, Marcelo Rodrigues (Marcelinho), Mateus Alcova]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-30_nova-esteira-rollout-producao-para-poucos-clientes/gemini-NYWE0SV4.md
raw_id: reu-2026-04-30-nova-esteira-rollout-producao-para-poucos-clientes-2
---

# Nova Esteira - Rollout Produção (Para poucos clientes)

## Resumo

O grupo analisou falhas de conversão nas políticas de titularidade e definiu ajustes nas retentativas operacionais.

**Análise de erros e retentativas**
As falhas na política de titularidade foram atribuídas ao tempo insuficiente de resposta da fonte. A equipe sugeriu aumentar o espaçamento das retentativas para 30 segundos.

**Monitoramento e experiência**
Problemas na tela de oferta foram associados ao abandono do usuário durante o processamento. O monitoramento foi aprimorado para identificar melhor o comportamento do cliente no frontend.

**Decisão de testes**
O grupo decidiu manter os testes ativos durante o dia com desativação prevista das funcionalidades ao final do período. Os testes retornarão na segunda-feira em 35% do tráfego.

## Detalhes

- **Análise Inicial de Leads e Tela de Oferta**: Vinicius Rodrigues e Renato Filippelli discutiram um caso de cliente que passou por quatro políticas, mas não avançou para a tela de oferta, ficando parado na tela de escolha. Foi observado que o \*endpoint\* de simulação não foi acionado, indicando que a tela de oferta não foi carregada, e a suspeita é que o cliente pode ter abandonado a proposta devido ao tempo de espera. Foi mencionado que o Open Telemetry no DataDog agora expõe o \*operation\* Toncat, o que permite visualizar corretamente os \*endpoints\*.
  - **Sugestões para Retentativas de Políticas**: A política de titularidade, que depende da Enfocar, está gerando muitos erros. O pessoal de motores sugeriu que as retentativas aconteçam com um espaçamento de 30 segundos, pois esse é o tempo de contrato para a Enfocar. Atualmente, as retentativas estão ocorrendo em poucos segundos, o que é considerado muito rápido, e a sugestão é aguardar um tempo maior para obter uma resposta da fonte.
  - **Ajuste de Descarte e Volumetria**: Renato Filippelli mencionou ter feito um ajuste para ignorar mensagens se o \*lead\* já estiver descartado, e este ajuste funcionou. Contudo, eles identificaram que a contagem no \*log\* ainda está estranha, com o número de aprovados (27) sendo maior que o número de pendentes (22), o que sugere que o problema está ocorrendo.
  - **Problemas com Log e Cloud Code**: Renato Filippelli e Vinicius Rodrigues discutiram um problema onde o mesmo contador está sendo logado quando uma solicitação é descartada. Renato Filippelli mencionou que, para um ajuste pontual como remover esse \*log\* extra que afeta a volumetria, seria mais rápido abrir o código do que usar o Cloud Code.
  - **Comportamento do Cliente e Rota de Erro**: Renan Santos afirmou que, para o caso que não avançou para a tela de oferta, não houve registro na rota de erro. O mais provável é que o cliente tenha ficado na tela de processamento e saído, possivelmente devido à mensagem exibida que informa que alguém entrará em contato via WhatsApp, o que pode não ser verdade na esteira atual.
  - **Comunicação e Retorno à Experiência**: A comunicação via WhatsApp deve conter um link de redirecionamento para a experiência, mas a entrega da mensagem pode ser incerta devido às restrições atuais do WhatsApp para mensagens de empresas. Renan Santos destacou que o WhatsApp não se compromete a informar se a mensagem foi entregue ou não.
  - **Esquema de Cores do Dashboard e Sugestão de Mudança**: Renan Santos compartilhou que alterou o esquema de cores de dois dashboards para garantir consistência visual para os status \*pending\* e \*approved\*. A sugestão deles é aplicar esse novo esquema de cores para todos os outros dashboards, embora o processo de mudança seja manual, sendo o problema que Renato Filippelli está sem \*tokens\*.
  - **Eficácia das Retentativas e Política de Titularidade**: Vinicius Rodrigues identificou que o principal fator que impede os \*leads\* de chegarem à tela de oferta é a política de titularidade, visto que a Enfocar está com problemas. Ronaldo Dias questionou se o orquestrador poderia gerenciar algum tratamento de \*reject\* (e não de erro) localmente, mas a discussão se concentrou na eficácia de aumentar e espaçar as retentativas do lado do Decision.
  - **Implementação de Tempo de Retentativa**: O grupo discutiu que o ideal é abrir um chamado para a equipe de Decision para alterar as configurações de retentativa, baseando-se no estudo de tempo de motores, que sugeriu 30 segundos. Renan Santos questionou se seria problemático adotar um padrão de 30 segundos imediatamente, mesmo sem o estudo completo, apenas para melhorar a situação atual de descarte rápido.
  - **Análise de Inconsistência no Tempo de Retentativa**: Vinicius Rodrigues mostrou dados da política de titularidade, destacando que o número de tentativas (duas ou três) e o espaçamento de tempo entre elas estão inconsistentes. Eles concluíram que o tempo de espera pode não ser um espaçamento do Decision, mas sim o tempo de execução da política, ou seja, o tempo de resposta da Enfocar, que pode levar até 20 segundos.
  - **Configuração e Reutilização da Política**: Ronaldo Dias perguntou se a política de titularidade era nova ou reaproveitada da esteira antiga, e Vinicius Rodrigues confirmou que ela é reaproveitada, mas com configurações de retentativa independentes no Decision, aplicadas apenas à nova esteira. Eles refletiram que a Enfocar, embora traga muitas informações, tem muitas falhas, e a dependência do Detran (que pode ser acessado via proxy) explica a quantidade de falhas.
  - **Cache e Risco de Informação Desatualizada**: Renan Santos e Vinicius Rodrigues discutiram o cache de um ano que eles mantêm para dados veiculares, reconhecendo o risco de usarem informações desatualizadas (como o estado do veículo) em caso de transferência. Contudo, a Enfocar aparentemente mantém os dados quentes (atualizados em 24 horas após a transferência), o que explica a quantidade de falhas.
  - **Identificação de Usuário e Timeline de Eventos**: Renan Santos informou que está explorando uma forma de identificar o usuário do DataDog e associar a \*lápide\* de aplicação para permitir a filtragem de eventos de \*frontend\* por \*lápide\*. Eles também analisaram um caso onde a diferença de tempo entre o primeiro evento e o último (o \*pending\*) foi de dois minutos, sugerindo que o usuário caiu na tela de aguarde.
  - **Decisão sobre Manter o Teste Ligado**: O grupo concordou em manter os testes ligados durante a tarde, conforme pedido do Maçã, com a intenção de desligar a \*flag\* no final do dia. A ideia para a próxima semana é deixar rodando de forma mais perene com segurança, talvez reduzindo a necessidade de acompanhamento constante com a criação de alertas para os status \*proposal choice\* ou \*pending\*.
  - **Diferença na Lógica da Tela de Oferta**: Vinicius Rodrigues perguntou por que a tela de oferta na nova esteira depende das políticas de isenção, e Renan Santos explicou que eles optaram por barrar os \*leads\* não isentos no início do processo. A estratégia atual visa a experiência do usuário, evitando que eles cheguem ao final da esteira sabendo que seriam descartados por não serem isentos.
  - **Confirmação de Envio de Comunicação**: Ronaldo Dias informou que dois clientes receberam a comunicação via WhatsApp, ajustada pela Yasmin, sem erros de envio. Embora o conteúdo da mensagem não possa ser confirmado, eles esperam que ela contenha o link de redirecionamento para a experiência, permitindo que os clientes que saíram voltem ao processo.
  - **Preocupação com Comunicação Incorreta**: Renan Santos expressou preocupação com a possibilidade de os clientes receberem comunicações da esteira antiga, que possuem links e informações para a experiência desatualizada. Ronaldo Dias confirmou a necessidade de almoçar, mas sugeriu manter a \*thread\* aberta por DM, e Renan Santos planejou desligar a \*flag\* do teste às 17h, com a retomada na segunda-feira em 35% do tráfego.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=uMkrie_T4Twh9XW2f34mDxIWOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
