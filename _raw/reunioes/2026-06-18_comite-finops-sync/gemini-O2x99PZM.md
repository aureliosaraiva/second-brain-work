# ð Observações  

 jun. 18, 2026

## Comitê FinOps - Sync

convidado <pedro.correia@creditas.com> [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) <augusto.ikuta@creditas.com> [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Marina Vital](mailto:marina.vital@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [Rodrigo Fidelles](mailto:rodrigo.fidelles@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Carlos Henrique Esquinelato](mailto:carlos.esquinelato@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Paulo Henrique Amorim](mailto:paulo.amorim@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) <daniela.borges@creditas.com> [Maiara Silva De Oliveira](mailto:maiara.oliveira@creditas.com) [Douglas Oliveira Apolinario](mailto:douglas.apolinario@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com) [Renato Rodrigo Chinaglia](mailto:renato.chinaglia@creditas.com) [Julia Franco Grimaldi](mailto:julia.grimaldi@creditas.com) [Victor Valar](mailto:victor.valar@creditas.com) [Adriano Goncalves Da Silva](mailto:adriano.silva1@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Foundation Tribe](mailto:foundation-tribe@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Victor De Macedo Leme](mailto:victor.leme@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com) [Hithalo Da Silva Borges](mailto:hithalo.borges@creditas.com) [Sathya Quatrina](mailto:sathya.quatrina@creditas.com) [Jessica Bazilio](mailto:jessica.bazilio@creditas.com) [Olívia Gabardo](mailto:olivia.cruz@creditas.com) [Giovanna Almeida Sousa](mailto:giovanna.sousa@creditas.com) [Vinicius Rodrigues](mailto:vinicius.rodrigues@creditas.com) [Felipe Streese Evangelista](mailto:felipe.evangelista@creditas.com) [Hudson Douglas Pereira](mailto:hudson.pereira@creditas.com) [~~Lucas Oliveira Bispo~~](mailto:lucas.bispo@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br) [~~Fernanda Romano Teixo~~](mailto:fernanda.teixo@creditas.com) [~~Ivan Domingos Francisco~~](mailto:ivan.francisco@creditas.com) [~~Felipe Dias~~](mailto:felipe.dias@creditas.com.br) [~~Igor Oliveira~~](mailto:igor.oliveira@creditas.com) [~~Julia Chiba~~](mailto:julia.chiba@creditas.com) [~~Chinnon Santos~~](mailto:chinnon.santos@creditas.com) [~~Mateus Malvar~~](mailto:mateus.malvar@creditas.com) [~~Sone \[Fabio Sonehara\]~~](mailto:fabio.sonehara@creditas.com)

Anexos [Comitê FinOps - Sync](https://calendar.google.com/calendar/event?eid=a3N2cmpydmh1ODJ0a2EwbXJqaWxoNjhiNXJfMjAyNjA2MTdUMTQwMDAwWiBtYXJpbmEudml0YWxAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Gravação](https://drive.google.com/file/d/1qhQjfqOMmAQXb1OUflBK-A8QJCH32nnZ/view?usp=drive_web) 

  
  

### Resumo

A reunião quinzenal de FinOps apresentou a ferramenta Level For e atualizou metas de redução de custos.  
  
**Adoção da ferramenta Level For**  
A implementação da plataforma Level For permitiu a identificação de 35 oportunidades de redução de custos. Testes iniciais geraram economias através da automação em recursos de armazenamento e processamento.  
  
**Atualizações de infraestrutura crítica**  
A otimização de logs e a atualização de versões de Elasticache e EKS visam mitigar despesas recorrentes. A atualização para a versão 7 do Elasticache é necessária para eliminar custos de suporte estendido.  
  
**Gestão de custos DataDog**  
A amostragem de logs resultou em uma redução de 12% nos custos do DataDog comparado ao mês anterior. O comitê definiu a priorização da correção de etiquetas em métricas para garantir maior controle financeiro.

  
  

### Próximas etapas

  - \[O grupo\] Ajustar VPC End Point: Implementar endpoint para S3 na conta Minuto durante a próxima semana para reduzir custos.
  - \[Engenharia\] Atualizar ElastiCache: Aplicar a alteração de versão do Redis nos manifestos do Creditas para evitar custos com suporte estendido.
  - \[Engenharia\] Atualizar EKS: Finalizar a atualização dos componentes do cluster restante para a versão 1.33 e planejar a migração para a 1.34.
  - \[Joseph Lopes\] Otimizar APM: Revisar configurações antigas e reduzir gastos relacionados ao desempenho das aplicações no DataDog.
  - \[O grupo\] Responder formulário: Preencher o questionário da guilda de observabilidade enviado anteriormente para alinhar melhorias e configurações.
  - \[O grupo\] Preencher planilha: Registrar todas as ações de economia de custos realizadas na planilha de acompanhamento.
  - \[O grupo\] Criar monitores CCM: Configurar alertas personalizados no Cloud Cost Management para monitorar despesas de forma proativa.

  
  

### Detalhes

  - **Início da Reunião e Problemas Técnicos**: A reunião começou com uma breve interação informal sobre problemas técnicos de conexão, com Rafael Leonardo agradecendo a Vinicius Rodrigues por ajudar a solucionar a situação.
  - **Objetivos e Ferramentas do Comitê**: Marina Vital deu início à reunião quinzenal de FinOps, cujo objetivo é compartilhar atualizações e insights sobre as ações em andamento em junho. A agenda inclui tópicos sobre AWS e DataDog, além de um espaço para colaboração entre as tribos. As diretrizes gerais incluem utilizar o canal do Slack para discussões que não podem ser tratadas na reunião, adicionar etiquetas específicas nos cartões do Jira para rastreabilidade e manter a planilha de ações atualizada com os valores de economia parciais e totais. O comitê utiliza o Cloud Cost Management para relatórios de custos e espera a participação ativa de todos.
  - **Introdução da Ferramenta Level For**: Rafael Leonardo apresentou a "Level For", uma nova ferramenta de FinOps contratada para identificar e implementar oportunidades de redução de custos. O time de Foundation está atuando como testador inicial da plataforma, que visa não apenas identificar savings, mas também auxiliar na visualização e acompanhamento de custos, complementando o uso do DataDog. Embora os primeiros testes tenham focado em grandes recursos, como instâncias do EMR, com o suporte de Lucas Bispo e Paulo Henrique Amorim, e clusters do Redshift em colaboração com o time de engenharia de banco de dados, o objetivo é que toda a engenharia utilize a plataforma futuramente. A ferramenta permite a aplicação de correções tanto manualmente quanto através de solicitações de pull request para infraestrutura como código.
  - **Processo de Adoção e Resultados Iniciais da Level For**: Marina Vital explicou que o trabalho com a Level For começou com a concessão de acessos ao time de Foundation e, após duas semanas de uso em ambientes produtivos, já foram identificados 35 achados (findings). A equipe já realizou a exclusão de snapshots antigos do Redshift e de clusters do EMR que não estavam em uso, gerando economia financeira e de tempo através da automação. Para o futuro próximo, planejam um ajuste na rede para endpoints de VPC na conta da Minuto. Jefferson Schwantes ressaltou que o diferencial da ferramenta é a identificação de oportunidades não detectáveis pelos meios atuais e o seu modelo de pagamento baseado em resultados, onde uma parte do valor economizado é paga ao fornecedor.
  - **Otimização de Logs e Armazenamento**: Marina Vital reportou a desativação de uma pipeline de logs brutos em ambientes de staging, pois o armazenamento de longo prazo de logs não mascarados não agregava valor. Além disso, foi implementada uma política para expirar objetos em buckets de staging e laboratório, evitando custos desnecessários com a transição de classes de armazenamento para dados antigos.
  - **Atualizações de ElastiCache e EKS**: Marina Vital reforçou que a organização está pagando mensalmente 3.4 mil dólares por suporte estendido do ElastiCache, um custo que pode ser evitado com a atualização para a versão 7. Quanto ao EKS, a maior parte das atualizações foi concluída, restando apenas um cluster que gera 60 dólares mensais de custo de suporte estendido, sendo a prioridade do time finalizar a atualização para a versão 1.33 e, em seguida, para a 1.34.
  - **Status das Atualizações de Redis por Tribo**: Marina Vital detalhou que, dos 141 clusters de ElastiCache, 42 são gerenciados pela Creditas e precisam de atualização. Embora 22 solicitações de pull request tenham sido abertas e 17 mergeadas, apenas 12 clusters foram efetivamente atualizados. A tribo de Insurance possui 17 recursos pendentes, a de Benefits tem três, a de Communication tem três e as tribos de Auto Equity, Collections e Data Engineering possuem pendências menores. É necessário que os responsáveis apliquem os manifestos via ferramenta de deploy, pois apenas o merge do pull request não conclui a atualização.
  - **Funcionamento Técnico da Level For**: Renato Filippelli questionou se a notificação da Level For é baseada em Terraform, e Rafael Leonardo esclareceu que a ferramenta analisa o uso real de recursos e padrões de gastos na nuvem. A ferramenta cruza esses dados com a infraestrutura como código (como Terraform ou manifestos do Creditas) para fornecer recomendações precisas, como a alteração de tipos de instância, diretamente nos pull requests.
  - **Relatório de Custos do DataDog**: Joseph Lopes informou que os custos do DataDog até o dia 15 de junho totalizaram cerca de 27 mil dólares, uma redução de 12% em comparação ao mesmo período de maio. Essa diminuição deve-se principalmente ao ajuste de amostragem de logs do bot do WhatsApp, que reduziu o custo diário de 44 dólares para menos de 3 dólares.
  - **Gestão de Métricas e Observabilidade**: Joseph Lopes destacou que houve um aumento no custo de métricas customizadas para 130 dólares no dia 5 de junho devido a novas configurações, e que novas amostragens foram aplicadas para mitigar esse valor. Foi identificado um desafio na gestão de custos devido à falta de etiquetas (tags) e proprietários em muitas métricas, o que impede a eficácia dos alertas. Joseph Lopes pediu que todos respondam ao formulário da guilda de observabilidade para melhorar a visibilidade e o gerenciamento desses recursos. Próximos passos incluem focar na redução de custos de APM e contar com o apoio de Woodson, que se juntará ao time para auxiliar com melhores práticas e redução de custos.
  - **Considerações Finais e Ações Proativas**: Marina Vital encerrou a reunião incentivando as equipes a utilizarem os monitores do Cloud Cost Management para criar alertas proativos, em vez de depender apenas das reuniões quinzenais. Reiterou a importância de preencher a planilha de ações com as iniciativas das tribos para garantir que os times recebam o devido crédito por suas contribuições nas reuniões mensais.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=mLQ_NOj_qJAGoEffv9WKDxIQOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis