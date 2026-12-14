# **ð Observações**  

 jul. 22, 2026

## **Comitê FinOps - Sync**

convidado <pedro.correia@creditas.com> [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) <augusto.ikuta@creditas.com> [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Marina Vital](mailto:marina.vital@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rodrigo Fidelles](mailto:rodrigo.fidelles@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Carlos Henrique Esquinelato](mailto:carlos.esquinelato@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Paulo Henrique Amorim](mailto:paulo.amorim@creditas.com) [Fernanda Romano Teixo](mailto:fernanda.teixo@creditas.com) <daniela.borges@creditas.com> [Maiara Silva De Oliveira](mailto:maiara.oliveira@creditas.com) [Douglas Oliveira Apolinario](mailto:douglas.apolinario@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Renato Rodrigo Chinaglia](mailto:renato.chinaglia@creditas.com) [Julia Franco Grimaldi](mailto:julia.grimaldi@creditas.com) [Victor Valar](mailto:victor.valar@creditas.com) [Adriano Goncalves Da Silva](mailto:adriano.silva1@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Foundation Tribe](mailto:foundation-tribe@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Victor De Macedo Leme](mailto:victor.leme@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com) [Hithalo Da Silva Borges](mailto:hithalo.borges@creditas.com) [Sathya Quatrina](mailto:sathya.quatrina@creditas.com) [Julia Chiba](mailto:julia.chiba@creditas.com) [Jessica Bazilio](mailto:jessica.bazilio@creditas.com) [Olívia Gabardo](mailto:olivia.cruz@creditas.com) [Mateus Malvar](mailto:mateus.malvar@creditas.com) <fabio.sonehara@creditas.com> [Giovanna Almeida Sousa](mailto:giovanna.sousa@creditas.com) [Vinicius Rodrigues](mailto:vinicius.rodrigues@creditas.com) [Felipe Streese Evangelista](mailto:felipe.evangelista@creditas.com) [~~Lucas Oliveira Bispo~~](mailto:lucas.bispo@creditas.com) [~~Manoel Jose De Freitas Neto~~](mailto:manoel.neto@creditas.com) [~~Leandro Zacarias~~](mailto:leandro.zacarias@creditas.com) [~~Idamar Bochnia~~](mailto:idamar.bochnia@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br) [~~Felipe Dias~~](mailto:felipe.dias@creditas.com.br) [~~Chinnon Santos~~](mailto:chinnon.santos@creditas.com)

Anexos [Comitê FinOps - Sync](https://calendar.google.com/calendar/event?eid=MHVwOXRiaDVobGMzbDlnYnVyZXZrZTNpNzhfMjAyNjA3MjJUMTQwMDAwWiBtYXJpbmEudml0YWxAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Gravação](https://drive.google.com/file/d/1TqHSbPhspw1XRgLi2wVQJsNzItDhT3U_/view?usp=drive_web) 

  
  

### **Resumo**

O comitê revisou gastos com ferramentas e nuvem enquanto consolidou estratégias de otimização financeira e custos.  
  
**Revisão e governança financeira**  
O grupo questionou o custo do Pipefy e alterou a frequência das reuniões do comitê para mensal. A rastreabilidade de custos será reforçada via marcações específicas no sistema.  
  
**Otimizações na nuvem**  
Foram identificadas economias significativas através de políticas de ciclo de vida em armazenamento e migrações de bancos de dados. Instâncias ociosas e endpoints desnecessários foram removidos para reduzir gastos.  
  
**Monitoramento e ferramentas**  
O uso de amostragem de logs reduziu despesas no Datadog. A adoção da ferramenta Level 4 demonstrou eficácia ao proporcionar visibilidade direta e economia mensal.

  
  

### **Próximas etapas**

  - \[Ingrid Rosselis\] Investigar Pipefy: Verificar a finalidade e o custo da ferramenta. Consultar o responsável na thread sobre a utilização específica do sistema.
  - \[O grupo\] Registrar Acoes de Custo: Adicionar a label FinOps nos tickets do Jira relacionados a redução de custos. Incluir as ações executadas ou pendentes na planilha de sumarização para garantir visibilidade.
  - \[O grupo\] Otimizar Datadog: Analisar a necessidade de sampling de logs em ambientes de lab e stage. Avaliar a possibilidade de redimensionar instâncias e reduzir o número de nós em ambientes não produtivos para otimizar custos.

  
  

### **Detalhes**

  - **Discussão sobre o Pipefy**: Ingrid Rosselis questionou o custo de 300.000 relacionado ao uso do Pipefy, expressando incerteza sobre a finalidade da ferramenta e se ela atua como um CRM ou uma solução de workflow sem código. Evandro Chimatti de Camargo, Hudson Douglas Pereira e Jeferson Silva (Jef) também compartilharam a percepção inicial de que o Pipefy era uma ferramenta de CRM, mencionando que a empresa parece ter pivotado para IA. Ingrid Rosselis e Evandro Chimatti de Camargo destacaram que o custo de 300.000 é significativo, especialmente em comparação com a conta da AWS, que atingiu 800.000. Ingrid Rosselis comprometeu-se a investigar a finalidade da ferramenta para entender a necessidade de suporte.
  - **Início do Comitê de FINOPS e Alterações Logísticas**: Julia Franco Grimaldi iniciou o comitê, estabelecendo o objetivo de discutir o mês de julho, ações de redução de custos e oportunidades. Foi anunciado que a frequência das reuniões será alterada de quinzenal para mensal a partir de agosto, com o objetivo de melhorar a participação, sendo o canal do Slack o meio de comunicação para atualizações intermediárias. A importância do uso da label no Gira para rastreamento de ações de redução de custos e a utilização da planilha de sumarização como fonte da verdade foram reforçadas.
  - **Oportunidades de Redução de Custos na AWS**: Julia Franco Grimaldi detalhou oportunidades mapeadas, incluindo a implementação de uma política de ciclo de vida em 20 buckets da Bank Fácil para expirar versões antigas de objetos, gerando uma economia estimada de 5.000 mensais. Adicionalmente, será aplicada uma política de ciclo de vida no bucket do Data Lake, movimentando 85% dos objetos para um armazenamento mais frio, com economia estimada de 1.000 mensais. Também está em curso o upgrade de versão do ElastiCache, que gera um custo de 3.400 mensais por suporte estendido, e a migração de um banco de produção de volumes IO1 para GP3, resultando em uma economia prevista de 4.600 mensais.
  - **Ações de Redução de Custos Finalizadas em Julho**: Foram desativadas duas instâncias EC2 e 20 volumes EBS ociosos na Minuto, além de um endpoint do Glue nomeado "test spark", totalizando uma economia de 3.300 mensais. Adicionalmente, foi ajustada a política de varredura do Inspector no ECR para considerar imagens de até 30 dias, gerando uma economia de 944 mensais. Também foi identificada a necessidade de exclusão de 50 workspaces ociosos na Shared Services, sem uso há 48 dias ou mais, cuja economia total será apurada após o dia 1 de agosto devido ao modelo de cobrança.
  - **Relatório de Custos do Datadog**: Hudson Douglas Pereira apresentou os resultados do Datadog, indicando um custo de 36.700 até o dia 15 de julho, em comparação aos 39.500 do mês anterior, representando uma redução de aproximadamente 2.800. Essa economia foi impulsionada pelo amostragem (sampling) de logs, que resultou em uma redução de 2.000, apesar de um aumento de 480 no uso de APM relacionado a GSPAN e 800 em outros produtos. Para otimização contínua, foram implementadas reuniões semanais de custos às sextas-feiras, analisando oportunidades como a redução da amostragem em ambientes não produtivos e o redimensionamento de instâncias (infrahosts) em ambientes de laboratório e staging. O time também passará a adicionar tags automaticamente para melhor rastreamento de métricas customizadas.
  - **Encerramento e Uso da Ferramenta Level 4**: Julia Franco Grimaldi destacou a eficácia da ferramenta Level 4, que já proporcionou uma economia de 8.000 mensais em um período inferior a dois meses de uso. A ferramenta permite visibilidade direta das ações e dos valores economizados baseados na fatura. O comitê foi encerrado, com um apelo aos times para que continuem colaborando nas ações disparadas através do canal dedicado no Slack para viabilizar novas reduções de custo.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=AipAjJtBQudDBCMAiZHjDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis