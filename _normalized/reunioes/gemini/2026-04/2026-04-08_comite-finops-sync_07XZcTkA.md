---
title: Comitê FinOps - Sync
date: 2026-04-08
datetime_madrid: "2026-04-08 17:06"
datetime_brt: "2026-04-08 12:06"
source: gemini-meet-notes
drive_id: 18I61iC70bMkrOsUNsm94OFGp8AuWNNMYwxe07XZcTkA
drive_url: "https://docs.google.com/document/d/18I61iC70bMkrOsUNsm94OFGp8AuWNNMYwxe07XZcTkA/edit?usp=drivesdk&ouid=108913238464406425154"
owner: null
language: null
guests: [Adriano Goncalves Da Silva, Alexandre Keller Albalustro, Alexandre Santos, Carlos Henrique Esquinelato, Cleonice Dos Santos Cavalcante, Daniely Luz Santos, Douglas Oliveira Apolinario, Foundation Tribe, Igor Oliveira, Ivan Domingos Francisco, Jefferson Schwantes, Jonattas Pedroso, Julia Franco Grimaldi, Leandro Varella Tocachelis, Maiara Silva De Oliveira, Manoel Jose De Freitas Neto, Marina Vital, Matheus Albarello, Paulo Henrique Amorim, Rafael Leonardo, Rafael Poltronieri Xavier Borges, Renato Rodrigo Chinaglia, Renato Zannon, Rodrigo Fidelles, Rodrigo Silva De Carvalho, Ronaldo Dias, Sergio Orugian Scudelari Telles, Thyago Ranzula Nemeth]
absent: [Augusto Ikuta, Aurelio Saraiva, Bel Reis, Felipe Dias, Fernanda Romano Teixo, Idamar Bochnia, Leandro Mendes Ferreira, Leandro Zacarias, Lucas Oliveira Bispo, Renato Filippelli, Victor Valar]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-08_comite-finops-sync/gemini-07XZcTkA.md
raw_id: reu-2026-04-08-comite-finops-sync
---

# Comitê FinOps - Sync

## Resumo

Revisão do FinOps abordou o aumento de 11% no faturamento de março totalizando $600.000, detalhando os *drivers* de custo em Data e Foundation, e apresentando a ferramenta Perfect Scale para otimização de recursos.

**Faturamento de Março e Aumento**
O faturamento de março atingiu $600.000, um aumento de 11% em relação a fevereiro, com a conta Fintec em $546.000 e a SCD em $53.800. É essencial usar a *label* FinOps-action-item no Jira para rastrear ações de redução de custos.

**Drivers de Custo e Otimização**
Os custos em Data e Foundation aumentaram devido ao Redshift ($169K) e instâncias EC2 EKS, incluindo custos de suporte estendido. O aumento de 50% no S3 Foundation foi devido ao armazenamento de *logs* no *bucket* do DataDog, necessitando de otimização de armazenamento.

**Perfect Scale e Reduções**
A ferramenta Perfect Scale foi apresentada para demonstrar o redimensionamento automático e recomendações de otimização de recursos de CPU e memória. Três ações de redução foram finalizadas, gerando um *saving* mensal combinado de $3.697 com a desativação de Security Hub, Inspector e instâncias RDS não utilizadas.

## Detalhes

- **Orientações Gerais e Faturamento de Março**: A reunião de FinOps começou com Julia Franco Grimaldi apresentando a pauta, que incluía orientações gerais, faturamento de março, progresso das reduções, ações finalizadas e uma demonstração do Perfect Scale. Marina Vital, iniciando a discussão sobre faturamento, destacou que o valor fechado para março foi de $600.000, abrangendo as duas contas da organização, e reforçou a importância do canal FinOps, do uso da \*label\* \`FinOps-action-item\` no Jira, e do preenchimento de uma planilha para rastrear ações e \*savings\* relacionados à redução de custos AWS.
  - **Análise do Aumento de Faturamento de Março**: O faturamento de março de $600.000 representou um aumento de $60.000 (11%) em comparação com fevereiro, que havia fechado em $540.000, e esse aumento não foi atribuído apenas aos dias adicionais em março. Julia Franco Grimaldi detalhou que a conta Fintec atingiu $546.000 (aumento de 10%) e a SCD $53.800 (aumento de 16%), sendo que as três contas principais – Bank Fácil, Organization e Creditas Prod – registraram aumentos percentuais entre 9% e 12%.
  - **\*\*Custos por \*Tribe\* e Alocação\*\***: Marina Vital apresentou os custos por \*tribe\*, com Data e Foundation alocados com $313.000 (aumento de 9%) e $85.000 (aumento de 21%), respectivamente. Outras \*tribes\* com aumentos significativos incluíram Insurn ($66.000, aumento de 9%), Fossec ($12.000, aumento de 9%), BSP Benefit (aumento de 10%), e Home Equity, que teve um aumento percentual de 87% e seria analisado posteriormente no \*open space\*. Manoel Jose De Freitas Neto, ex-membro da BSP, solicitou uma análise mais aprofundada dos \*drivers\* de custo da BSP no \*open space\*.
  - **Drivers de Custo em Data e Foundation**: Em Data, os principais \*drivers\* de custo foram Redshift ($169K, aumento de 8%) devido ao \*concurrency scaling\* e instâncias reservadas, S3 (aumento de 11%) devido a operações no \*data lake\*, e RDS (aumento de $1.9K) devido à adição de suporte estendido para PostGreSQL 13. Em Foundation, o aumento de custo (13%) foi associado principalmente a instâncias EC2 EKS, incluindo instâncias otimizadas para armazenamento em \*spot\* e otimizadas para rede em \*on-demand\*, além do custo de suporte estendido de EKS a partir de 22 de março.
  - **\*\*Discussão sobre Uso de Instâncias \*Spot\*\*\***: Foi destacado que o aumento de instâncias \*spot\* não é o comportamento esperado, pois deveriam reduzir custos, mas novos \*workloads\* estavam requisitando essas instâncias, resultando em custos adicionais, e seria monitorado nos próximos meses. Antonio Gean Rodrigues De Sousa complementou que o uso de instâncias \*spot\* é balanceado em 50% \*spot\* e 50% \*on-demand\*, garantindo que as aplicações não sofram \*downtime\*, o que é um dispositivo de segurança.
  - **Otimização de Armazenamento e Logs**: Um aumento de 50% nos custos de S3 para Foundation foi atribuído ao armazenamento de \*logs\* no \*bucket\* usado pelo DataDog, impulsionado pela implementação do \*otel collector\* em janeiro. Existe uma atividade pendente para otimizar o armazenamento e reduzir esse custo, que também sofreu impacto de uma mudança na classe de ciclo de vida de \*standard\* para \*glacier\*, gerando uma operação e custo de quase $500.
  - **Análise de Custos de Serviços e Ações Finalizadas**: Julia Franco Grimaldi chamou a atenção para o aumento no AWS Config na conta Bank Fácil, potencialmente devido à criação de novos recursos ou ativação de novas regras, e o aumento do GuardDuty, correlacionado ao aumento de requisições no S3 e à criação de \*buckets\*. Três ações de redução foram finalizadas em março: a desativação do Security Hub e Inspector em \*staging\*, gerando um \*saving\* mensal de $1.400, e a desativação de duas instâncias RDS sem conexões (uma em Communication e uma em Data), totalizando um \*saving\* mensal combinado de $2.297.
  - **Redução Contínua de Custos do QuickSight**: Foi notada uma redução consistente de 10% no custo do QuickSight em março, fechando em $12.400, como resultado do trabalho contínuo de gestão de licenças. Marina Vital solicitou que as ações relacionadas a essa redução fossem marcadas com a \*label\* \`FinOps-action-item\` no Jira para rastreamento e visibilidade.
  - **Demonstração da Ferramenta Perfect Scale**: Julia Franco Grimaldi apresentou a ferramenta Perfect Scale, que realiza o redimensionamento automático de recursos em aplicações e oferece recomendações de otimização de CPU e memória. A ferramenta permite filtrar por \*cluster\* (como \*Prod\* ou \*Staging\*), \*workload\* e mostra \*waste\* e oportunidades de \*saving\*. Foi ressaltado que quando a automação está ativa, o Perfect Scale não exibe recomendações ou \*savings\*, pois já os implementou automaticamente.
  - **Uso e Confiança na Automação do Perfect Scale**: Rafael Leonardo explicou que a abertura do acesso à UI do Perfect Scale visa aumentar a confiança na automação (\*auto resource tuning\*), atuando como um excelente catalisador para redução de custos e resiliência, corrigindo problemas como \*CPU throttling\* e riscos de \*out of memory\*. Marina Vital demonstrou que a automação é habilitada no manifesto da aplicação por meio da \*flag\* \`auto resource tuning\` definida como \*true\*.
  - **Análise dos Custos da BSP e Home Equity no CCM**: Ao analisar os custos da BSP no CCM, notou-se que a variação percentual de custo se deve, em grande parte, à diferença no número de dias entre fevereiro e março. No entanto, foram identificadas oportunidades em RDS, com instâncias em São Paulo, e EC2, devido a um possível aumento de volume de processamento relacionado ao produto Benefits. Para Home Equity, o aumento de 87% foi confirmado como resultado do novo \*cluster\* Redshift, o qual passou a ser corretamente tagueado para a \*tribe\*.
  - **Visibilidade e Próximos Passos no KTLO e DataDog**: Jefferson Schwantes comunicou que os custos da AWS, especialmente aqueles concentrados em Data e Foundation, estão sendo discutidos no comitê de KTLO, e que será necessário encontrar uma forma de distribuir esses custos. Foi anunciado que as reuniões de FinOps começarão a incluir o acompanhamento dos custos do DataDog, que é o segundo maior contrato de tecnologia, com a intenção de aumentar a visibilidade sobre o uso e custos de suas funcionalidades.

## Próximos passos

- \[Marina Vital\] Otimizar S3: Puxar atividade para otimizar armazenamento de logs S3. Reduzir custos elevados do bucket Foundation.
  - \[Julia Franco Grimaldi\] Analisar Config: Investigar aumento de custo AWS Config. Determinar se ocorreu por novos recursos ou regras alteradas.
  - \[Adriano Goncalves Da Silva\] Atualizar JIRA: Incluir etiqueta FinOps no card de gerenciamento de licenças Quicksite no JIRA.
  - \[O grupo\] Documentar Reduções: Compartilhar ações de redução de custo com FinOps. Adicionar ações na planilha de tracking; incluir label finops-action-item nos cards JIRA.
  - \[Julia Franco Grimaldi\] Acesso Perfect Scale: Ajustar acesso à ferramenta Perfect Scale. Enviar comunicado no canal Prodtec com documentação.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=G69GbmoEhmYFCsrVqQsRDxIYOAIIigIgABgFCA&detailid=standa
