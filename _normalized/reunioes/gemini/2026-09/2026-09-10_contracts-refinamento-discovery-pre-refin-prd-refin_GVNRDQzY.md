---
title: "[Contracts] - Refinamento (Discovery, Pre-refin, PRD, refin)"
date: 2026-09-10
datetime_madrid: "2026-09-11 08:40"
datetime_brt: "2026-09-11 03:40"
source: gemini-meet-notes
drive_id: 1zP3JhyCtFmXIl1Ak9P0STSRIyF-8Cf-JI2TGVNRDQzY
drive_url: null
owner: guilherme.malinski@creditas.com
language: null
guests: [Core Components Contracts, Guilherme Malinski]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-10_contracts-refinamento-discovery-pre-refin-prd-refin/gemini-GVNRDQzY.md
raw_id: reu-2026-09-10-contracts-refinamento-discovery-pre-refin-prd-refin
---

# [Contracts] - Refinamento (Discovery, Pre-refin, PRD, refin)

## Resumo

Reunião de alinhamento com foco em contratos e validação de fluxos e conversão

**Contratos e Fluxos Operacionais**
Bloqueio temporário da remoção de CCB Mãe e criação de spike para corrigir o preenchimento automático em BSP.

**Autenticação e Assinatura Digital**
Investigação de falhas em tokens por SMS e análise de quedas na conversão da assinatura em tela.

## Detalhes

- **Status da Demanda de Remoção de CCB Mãe**: Guilherme Malinski informou que o item referente à remoção de CCB Mãe em contratos permanece temporariamente bloqueado para análise, dependendo de uma agenda com o time de discovery para a tomada de decisão sobre o fluxo, com previsão de reavaliação para a semana seguinte.
  - **Ajuste no Fluxo e Preenchimento de Dívidas Extras em BSP**: Guilherme Malinski apresentou um problema na esteira de BSP, na qual o valor total dos débitos é preenchido automaticamente de forma incorreta no campo inferior, liberando indevidamente o botão de solicitar pagamento antes da validação do analista. O erro decorre do fato de o sistema de auto nem sempre enviar corretamente todos os débitos, gerando confusão operacional e exigindo conferência manual no backoffice. Guilherme Malinski detalhou que criará uma "spike" para corrigir o comportamento, exibindo apenas o alerta no banner e o valor total sem o preenchimento automático que destrava o botão.
  - **Monitoramento de Variáveis e Tratamento de Falhas em Templates de Contrato**: Guilherme Malinski relatou que alterações não controladas em cláusulas de contratos de consignado — especificamente referentes a garantias de FGTS — geraram riscos e foram temporariamente bloqueadas. Para solucionar falhas recentes em que variáveis foram incluídas nos templates mas omitidas nas configurações ou no código (como ocorreu em consignado e "Auto Equity"), Natan Rodrigues De Oliveira abriu um "PR" para validar automaticamente os endpoints de criação e edição de templates quanto às variáveis obrigatórias cadastradas. Henrique Luiz Sousa e Guilherme Malinski concordaram que essa validação de curto prazo é essencial para garantir a consistência dos parâmetros.
  - **Processo Atual de Revisão Jurídica de Contratos**: Guilherme Malinski descreveu o fluxo vigente, no qual qualquer alteração contratual é inicialmente submetida ao time jurídico para criação de cláusulas e campos em formato PDF, sendo repassada ao produto somente após a aprovação do conteúdo. Renato Filippelli argumentou que a plataforma ainda carece de validações automatizadas e robustas antes da aplicação em produção, provocando reflexões sobre a maturidade da gestão de contratos.
  - **Proposta de Evolução da Plataforma de Ciclo de Vida de Contratos**: Renato Filippelli propôs a evolução da plataforma para gerenciar o ciclo de vida dos templates de forma mais flexível e integrada, com aprovações formais e gestão de versões, visando mitigar riscos de falhas humanas. Henrique Luiz Sousa ponderou sobre a necessidade de avaliar se a ferramenta deve abranger a concepção anterior ou focar na recepção de modelos validados pelo jurídico. Natan Rodrigues De Oliveira sugeriu que a criação de uma interface no backoffice permitiria a alteração de cláusulas sem dependência de engenharia para casos que não envolvam variáveis. Guilherme Malinski concordou em desenhar o fluxo e mapear o processo atual antes de avançar com essa solução de médio e longo prazo.
  - **Investigação de Chamados sobre Falhas no Envio de Token por SMS**: Natan Rodrigues De Oliveira levantou um problema de aumento de chamados nos últimos 30 dias relacionados a falhas no recebimento de tokens por SMS em contratos, totalizando quase quinhentos casos. Henrique Luiz Sousa pontuou que o problema é latente e ocorre há bastante tempo, especialmente em benefícios, sendo reportado ao fornecedor sem uma causa definitiva mapeada. Guilherme Malinski observou que a nova esteira não valida o número de telefone informado, o que pode contribuir para os insucessos.
  - **Discussão sobre Troca de Canais de Autenticação e Alternativas de Envio**: Natan Rodrigues De Oliveira mencionou que a arquitetura legada permitia alterar o canal de envio de token para e-mail por meio de automações, funcionalidade ausente na nova estrutura. Renata Dias Batista explicou que a edição de usuários e requisitos na tabela atual exige exclusão e recriação de registros devido à integração com a versão 3. Henrique Luiz Sousa e Guilherme Malinski questionaram a necessidade de disparar SMS quando o e-mail já foi validado pelo OTP, sugerindo o envio do token pelo canal correspondente à validação prévia. Guilherme Malinski decidiu alinhar o tema com Renato e Tati para entender a recorrência antes de implementar soluções pontuais.
  - **Análise de Conversão da Assinatura em Tela para Consignado**: Natan Rodrigues De Oliveira expressou dificuldades em melhorar os índices de conversão da assinatura em tela em comparação ao formato tradicional por e-mail em consignado. Erika Miwa Takahama sugeriu agendar uma reunião com Malu e o time de benefícios para apresentar os dados consolidando as taxas e avaliar decisões conjuntas. Guilherme Malinski solicitou que Natan Rodrigues De Oliveira compartilhe os dashboards de monitoramento para analisar eventuais fricções na experiência do cliente.
  - **Proposta de Investigação de Amostras e Métricas de Conversão**: Henrique Luiz Sousa defendeu a ativação do componente "run" na jornada para rastrear os pontos de desistência e obter insumos sobre o problema. Erika Miwa Takahama ponderou que o componente "run" não exibe o "iframe" da ClickSign, o que pode limitar a visibilidade analítica completa. Renato Filippelli propôs acionar o time de "CX" para contatar uma pequena amostra de clientes que não concluíram a assinatura, investigando os motivos das quedas. Natan Rodrigues De Oliveira detalhou que um teste recente isolando o fluxo de tela elevou a conclusão de cinquenta e cinco para okej oitenta e seis porcento, mas a conversão global ainda permanece inferior aos noventa por cento obtidos exclusivamente por e-mail.
  - **Comportamento da Feature Flag de Assinatura em Tela**: Natan Rodrigues De Oliveira explicou que a flag de assinatura estava configurada em 0%, direcionando as pessoas usuárias para o componente. Henrique Luiz Sousa levantou a hipótese de que a variação percentual pode ocorrer porque as pessoas usuárias deixam para assinar depois e encontram barreiras ao retornar. Renato Filippelli relatou problemas técnicos com o ID único do Flagsmith, afirmando que o comportamento determinístico não funcionou corretamente nos testes e gerou resultados divergentes para o mesmo ID. Natan Rodrigues De Oliveira defendeu que o Flagsmith garante comportamento determinístico por meio de segmentos e \*buckets\*, embora reconhecesse que o teste prático foi limitado.
  - **Verificação de Esteiras e Análise de Funil no Datadog**: Renata Dias Batista questionou se a verificação entre esteira antiga e nova ocorria via API. Natan Rodrigues De Oliveira esclareceu que o controle é realizado exclusivamente pelo segmento do Flagsmith e chaves de \*hash\*. Erika Miwa Takahama solicitou os dados do funil no Datadog referentes às pessoas que passaram pelo teste de assinatura em tela. Natan Rodrigues De Oliveira confirmou que puxou os dados para realizar a análise de artefatos.
  - **Análise de Abandono na Click Sign**: Natan Rodrigues De Oliveira detalhou que a grande maioria das pessoas usuárias abandona o processo após o carregamento do \*widget\* da Click Sign (após clicar em ler e assinar), antes de alcançar o evento de sucesso de assinatura (\`signature\_success\`). Natan Rodrigues De Oliveira levantou a hipótese de problemas relacionados ao \*token\*, já que as pessoas usuárias precisam sair da tela para obtê-lo. Guilherme Malinski relatou dificuldades de acesso aos artefatos devido à separação de organizações entre engenharia e produto/design, e Erika Miwa Takahama orientou que a exportação em HTML ou a criação de um script soluciona o problema de visualização.
  - **Definição de Próximos Passos e Testes**: Guilherme Malinski definiu novas hipóteses e tarefas para testar, incluindo manter a assinatura em tela ativada por uma semana para acompanhar o retorno das pessoas usuárias para assinatura, conversar com Malu para validar a experiência das pessoas clientes, e solicitar a atualização de scripts para acesso aos artefatos. Ficou alinhado que, no momento, a funcionalidade de assinatura em tela permanece desativada, operando apenas por e-mail.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=2bfEjhUlLZvMBtthiCBwDxIUOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
