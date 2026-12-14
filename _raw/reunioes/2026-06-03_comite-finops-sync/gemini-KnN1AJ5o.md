# ð Observações  

 jun. 3, 2026

## Comitê FinOps - Sync

convidado <pedro.correia@creditas.com> [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Marina Vital](mailto:marina.vital@creditas.com.br) [Lucas Oliveira Bispo](mailto:lucas.bispo@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rodrigo Fidelles](mailto:rodrigo.fidelles@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Paulo Henrique Amorim](mailto:paulo.amorim@creditas.com) <daniela.borges@creditas.com> [Maiara Silva De Oliveira](mailto:maiara.oliveira@creditas.com) [Douglas Oliveira Apolinario](mailto:douglas.apolinario@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Renato Rodrigo Chinaglia](mailto:renato.chinaglia@creditas.com) [Julia Franco Grimaldi](mailto:julia.grimaldi@creditas.com) [Adriano Goncalves Da Silva](mailto:adriano.silva1@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Foundation Tribe](mailto:foundation-tribe@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Victor De Macedo Leme](mailto:victor.leme@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com) [Hithalo Da Silva Borges](mailto:hithalo.borges@creditas.com) [Sathya Quatrina](mailto:sathya.quatrina@creditas.com) [Julia Chiba](mailto:julia.chiba@creditas.com) [Jessica Bazilio](mailto:jessica.bazilio@creditas.com) [Olívia Gabardo](mailto:olivia.cruz@creditas.com) [Giovanna Almeida Sousa](mailto:giovanna.sousa@creditas.com) [~~augusto.ikuta@creditas.com~~](mailto:augusto.ikuta@creditas.com) [~~Leandro Zacarias~~](mailto:leandro.zacarias@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Carlos Henrique Esquinelato~~](mailto:carlos.esquinelato@creditas.com) [~~Idamar Bochnia~~](mailto:idamar.bochnia@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br) [~~Fernanda Romano Teixo~~](mailto:fernanda.teixo@creditas.com) [~~Victor Valar~~](mailto:victor.valar@creditas.com) [~~Felipe Dias~~](mailto:felipe.dias@creditas.com.br) [~~Igor Oliveira~~](mailto:igor.oliveira@creditas.com) [~~Matheus Albarello~~](mailto:matheus.albarello@creditas.com) [~~Chinnon Santos~~](mailto:chinnon.santos@creditas.com) [~~Mateus Malvar~~](mailto:mateus.malvar@creditas.com) [~~Sone \[Fabio Sonehara\]~~](mailto:fabio.sonehara@creditas.com)

Anexos [Comitê FinOps - Sync](https://calendar.google.com/calendar/event?eid=a3N2cmpydmh1ODJ0a2EwbXJqaWxoNjhiNXJfMjAyNjA2MDNUMTQwMDAwWiBtYXJpbmEudml0YWxAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Gravação](https://drive.google.com/file/d/1u-nR2XA-UTx-7zF86b2tHmrXp_IdBjEe/view?usp=drive_web) 

  
  

### Resumo

A reunião abordou o panorama financeiro de maio e as estratégias para otimização de custos e ferramentas.  
  
**Panorama de Custos Mensais**  
A fatura total de maio atingiu 581.000 dólares, com variações em serviços como Config, RDS e EKS. Equipes foram orientadas a monitorar detalhadamente o consumo via Cloud Cost Management.  
  
**Estratégias de Otimização Financeira**  
A implementação da ferramenta Level 4 oferecerá recomendações automatizadas de economia. Medidas adicionais focam na redução do suporte estendido para EKS, RDS e ElastiCache em todas as frentes.  
  
**Ajustes em Serviços Específicos**  
O aumento nos custos do Data Dog e do Bedrock motivou correções imediatas de logs e modelos. Ficou decidido manter a meta global de redução em 55.800 dólares.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Victor De Macedo Leme\] Validar custo Config: Contatar a equipe de segurança da informação para investigar o aumento recente nos custos do serviço de configuração e retornar com uma resposta para o comitê.
  - \[O grupo\] Investigar RDS: Entrar em contato com a tribo de Financial Risk para verificar a causa do aumento nos custos de armazenamento de snapshots de RDS e buscar otimizações.
  - \[O grupo\] Finalizar upgrade ElastiCache: Validar as solicitações de mudança pendentes, realizar o merge e executar o apply da infraestrutura para concluir a atualização de versão e sair do suporte estendido.
  - \[Adriano Goncalves Da Silva\] Reportar ações Data: Registrar as iniciativas de redução de custos realizadas pela equipe de dados na planilha oficial do FinOps ou comunicar os resultados diretamente para Marina e Julia.
  - \[O grupo\] Sinalizar anomalias: Notificar sobre eventuais irregularidades de custos caso sejam detectadas no monitoramento.

  
  

### Detalhes

  - **Abertura e Problemas Técnicos**: A reunião começou com uma verificação de desempenho dos equipamentos dos participantes, observando-se que o uso do recurso de nuvem (Cloud) estava impactando a memória e a bateria dos dispositivos, com recomendações para fechar o aplicativo caso não estivesse em uso.
  - **Processos de FinOps e Acompanhamento**: Julia Franco Grimaldi enfatizou a importância do canal no Slack para avisos e orientações, bem como o uso de uma planilha de sumarização de ações FinOps no Canvas, que serve como fonte da verdade para o rastreio de reduções. Foi ressaltada a necessidade de adicionar a etiqueta "FinOps" em tarefas no Jira para que o comitê possa acompanhar o progresso das ações em andamento.
  - **Visão Geral da Fatura de Maio**: O custo total bruto de maio foi de $581.000, representando um aumento de cerca de $4.000 (aproximadamente 0,7%) em relação aos $577.000 de abril, variação influenciada pelo fato de maio ter 31 dias.
  - **Detalhamento das Organizações**: A "Credit Organization" fechou com $525.000, e a "Acreditas SCD Organization" com $55.000, notando-se uma variação maior na SCD. Identificou-se que contas como SD Prod e SD Staging apresentaram custos maiores devido a configurações no serviço de Config e à expiração de Savings Plans no final de maio, cujas renovações foram processadas posteriormente.
  - **Análise de Serviços - Config**: O serviço Config registrou um aumento de 30% em custos, totalizando cerca de $4.000 extras em relação a abril. Julia Franco Grimaldi explicou que esse aumento está ligado à quantidade de recursos inventariados e ao Config Aggregator, sendo necessário investigar com a equipe de Infosec se esse crescimento é esperado.
  - **Análise de Serviços - RDS e PostgreSQL**: O custo do RDS aumentou, em parte devido ao número de dias do mês, mas também devido ao suporte estendido de versões antigas do PostgreSQL, especificamente a versão 11, que está no terceiro ano de suporte e com custos crescentes, exigindo um plano de atualização.
  - **Análise de Serviços - EKS**: Houve uma redução de quase 6% no custo do EKS em maio, resultado da atualização de clusters da equipe de Foundation que estavam em suporte estendido.
  - **Custos por Tribe e Data Engineering**: Marina Vital apresentou os custos das tribes, destacando que a equipe de Foundation fechou com $1.000.000 e a de Data Engineering com $304.000. As equipes foram incentivadas a revisar seus custos, pois o CCM oferece detalhamento que permite identificar comportamentos atípicos internamente.
  - **Growth Tribe e Redshift Serverless**: A tribe Growth apresentou um aumento de 230% nos custos em maio, saltando de $900 para $3.000, devido à adoção do Redshift Serverless. Alexandre Keller Albalustro confirmou que este é o novo patamar de base (baseline) devido à habilitação do recurso para as frentes de tecnologia e produto.
  - **Financial Risk e RDS**: A tribe Financial Risk teve um aumento de 32%, chegando a $2.700, relacionado ao uso de armazenamento para snapshots no RDS, sugerindo uma necessidade de revisão nas configurações de retenção.
  - **Data Engineering e Concurrency Scaling**: Adriano Goncalves Da Silva relatou que ações de gestão, incluindo desligamentos de aproximadamente 3.500 instâncias, resultaram em redução de custos no Concurrency Scaling do Redshift. Por outro lado, houve um aumento inesperado no S3, que está sob investigação, pois esperava-se uma queda correlacionada à redução no Redshift.
  - **Estratégia de Suporte Estendido**: Jefferson Schwantes reforçou a meta de não exceder três meses em suporte estendido para EKS, RDS e ElastiCache. Marina Vital informou que foram criadas Pull Requests (PRs) nos repositórios de cada tribe para facilitar a atualização de versões e mitigar esses custos, lembrando que, após o merge, é necessário aplicar as mudanças (apply) para efetivar a atualização.
  - **Ações Finalizadas em Maio**: As ações concluídas incluíram a deleção de Node over-provisioning ($176), deleção de app sem uso de acquisition ($81), desativação de cluster de lab fora do horário comercial ($153) e upgrade de cluster EKS ($492), resultando em um total de $4.234 de redução mensal.
  - **Onboarding da Ferramenta Level 4**: Marina Vital anunciou o início do processo com uma nova ferramenta, Level 4, que visa complementar o CCM oferecendo recomendações de otimização automatizadas, incluindo opções de automação via repositório e verificação em Pull Requests (checks) antes da criação de recursos.
  - **Expectativas com a Nova Ferramenta**: Jefferson Schwantes destacou que a ferramenta ajudará a encontrar oportunidades de economia invisíveis nos processos atuais, como backups esquecidos que geram custos, exemplificando um caso de $2.500 mensais economizáveis. O acesso será liberado gradualmente para as equipes após a conclusão do onboarding de Foundation em junho.
  - **Progresso da Meta de Redução**: Julia Franco Grimaldi informou que o faturamento reduzido até o momento é de $19.600, faltando $36.000 para atingir a meta de $55.800, alcançando 35% do objetivo proposto.
  - **Custos do Data Dog**: Joseph Lopes reportou um aumento de 7,4% nos custos do Data Dog (de $51.000 para $55.000), atribuído a um incidente com o Redis em 13/05 que gerou um volume de logs 15 vezes superior ao normal. Está em negociação com o Data Dog um desconto integral sobre esse volume atípico.
  - **Otimizações no Data Dog**: O time de Communication reduziu o sampling de logs do WhatsApp Border, diminuindo a indexação diária de 50 milhões para 3 milhões de logs. Adicionalmente, a equipe de MLE desabilitou uma funcionalidade de LLM Observability (economia de $400) e corrigiu um aumento de 400% nos custos de Custom Metrics (OpenMetrics), retornando ao baseline anterior.
  - **Bedrock e IA Factory**: Alexandre Keller Albalustro explicou que o salto de custos no Bedrock, de $1.000 para $9.000, foi causado por um uso massivo do modelo Claude 3.5 para avaliação de prompts pela IA Factory. A equipe já adotou um novo modelo de avaliação, o que garantirá que os custos retornem ao patamar anterior em junho.
  - **Considerações Finais**: Jefferson Schwantes encerrou reforçando a importância de monitorar as variações de custo e distinguir entre picos pontuais e mudanças de comportamento (baseline), agradecendo a colaboração de todos no esforço de eficiência financeira.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=sn_dmRy59Peyib8Vs-dcDxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis