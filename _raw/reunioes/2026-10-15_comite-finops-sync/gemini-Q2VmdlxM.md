# **ð Observações**  

 out. 15, 2026

## **Comitê FinOps - Sync**

convidado <pedro.correia@creditas.com> [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) <augusto.ikuta@creditas.com> [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Marina Vital](mailto:marina.vital@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) <rodrigo.fidelles@creditas.com> [Carlos Henrique Esquinelato](mailto:carlos.esquinelato@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Paulo Henrique Amorim](mailto:paulo.amorim@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Fernanda Romano Teixo](mailto:fernanda.teixo@creditas.com) <daniela.borges@creditas.com> <douglas.apolinario@creditas.com> [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Renato Rodrigo Chinaglia](mailto:renato.chinaglia@creditas.com) [Julia Franco Grimaldi](mailto:julia.grimaldi@creditas.com) [Victor Valar](mailto:victor.valar@creditas.com) [Adriano Goncalves Da Silva](mailto:adriano.silva1@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Foundation Tribe](mailto:foundation-tribe@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Victor De Macedo Leme](mailto:victor.leme@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com) [Chinnon Santos](mailto:chinnon.santos@creditas.com) [Jessica Bazilio](mailto:jessica.bazilio@creditas.com) [Mateus Malvar](mailto:mateus.malvar@creditas.com) <fabio.sonehara@creditas.com> [Giovanna Almeida Sousa](mailto:giovanna.sousa@creditas.com) [Vinicius Rodrigues](mailto:vinicius.rodrigues@creditas.com) [Felipe Streese Evangelista](mailto:felipe.evangelista@creditas.com) [~~Cleonice Dos Santos Cavalcante~~](mailto:cleonice.cavalcante@creditas.com) [~~Leandro Zacarias~~](mailto:leandro.zacarias@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Leandro Varella Tocachelis~~](mailto:leandro.tocachelis@creditas.com) [~~Felipe Dias~~](mailto:felipe.dias@creditas.com.br) [~~Julia Chiba~~](mailto:julia.chiba@creditas.com) [~~Olívia Gabardo~~](mailto:olivia.cruz@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com)

Anexos [Comitê FinOps - Sync](https://calendar.google.com/calendar/event?eid=dWNzZjluNnRyYjlmMG1lcmZwaGFiYmpvNjRfMjAyNjEwMTRUMTQwMDAwWiBtYXJpbmEudml0YWxAY3JlZGl0YXMuY29tLmJy) [Anotações do Gemini](https://docs.google.com/document/d/1tfCrqP3fyTtbYpCiuJrifxaHIEUPKGJNu0MhqjljvKg/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?usp=drive_web&tab=t.zbyrf787pmmv) [Gravação](https://drive.google.com/file/d/1vU1eRoIvkHIv2SYKFaWypDvRmjvWOnhh/view?usp=drive_web) 

  
  

### **Resumo**

Reunião mensal abordou faturamento da AWS e metas de redução com otimizações.  
  
**Resultados do Trimestre**  
Meta de redução superada com economia de 75 mil dólares mensais na fatura da AWS.  
  
**Otimizações por Tribos**  
Identificados desperdícios em instâncias ativas e problemas de armazenamento em buckets.  
  
**Ações e Faturamento**  
Faturamento fechou em 543 mil dólares com atualizações de versão de Redis concluídas.

  
  

### **Decisões**

## **Alinhada**

  - **Estratégia de não reserva em instâncias T3 micro** A equipe decidiu não realizar a reserva de 100% das instâncias T3 micro do RDS, optando pelo pagamento sob demanda até a conclusão da migração para Graviton.

  
  

### **Próximas etapas**

  - \[Paulo Henrique Amorim\] Ajustar Lifecycle Bucket: Investigar e ajustar o filtro de prefixo da política de ciclo de vida do bucket Creditas Cloud Fire Logs para garantir que a política seja aplicada corretamente.
  - \[The group\] Avaliar Instâncias DMS: Avaliar a necessidade das 5 instâncias de DMS que estão sem tarefas rodando e considerar a descontinuação se não estiverem em uso.
  - \[Toca\] Otimizar Storage Camunda: Verificar a necessidade do tamanho do storage de 10 teras em staging para o banco do Camunda e avaliar a redução do volume.
  - \[The group\] Excluir Caches Órfãos: Realizar o double check dos caches remanescentes em produção e proceder com a exclusão dos recursos órfãos.
  - \[The group\] Planejar Migração Redis: Desenvolver um plano de ação para a migração das instâncias de Redis na versão 6 que entrarão em suporte estendido a partir de janeiro ou fevereiro.

  
  

### **Detalhes**

**Abertura e Diretrizes do Comitê de Finops**: Marina Vital iniciou a reunião mensal do comitê de Finops apresentando o comparativo de faturamento entre setembro e agosto, além de um resumo do trimestre fechado ([00:03:44](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.58wqzzjpkgcy)). Para o rastreamento das ações de otimização de custo, Marina Vital lembrou que as squads e tribes devem utilizar a etiqueta \`finops action item\` nos cartões do Jira, permitindo o monitoramento no painel correspondente e na planilha de ações ([00:05:04](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.hyvrg89u6eih)). Além disso, Marina Vital destacou que o Cloud Cost Management no DataDog, conectado à AWS, serve como a principal fonte da verdade para a visualização de custos ([00:06:20](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.rn2k2f4bw7ah)).

-----

**Resumo do Terceiro Trimestre e Metas de Redução**: Durante o terceiro trimestre, foram concluídas 14 ações focadas principalmente no time de foundation, englobando platform engineering, enablement e DBRE. O ganho mensal acumulado nos três meses do trimestre foi de 19 mil dólares, representando uma economia anualizada de 230 mil dólares na fatura. A meta de redução de 55 mil dólares mensais foi superada, atingindo uma redução de 75 mil dólares mensais na fatura da AWS ao final de setembro ([00:07:31](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.rs31hrgcv8t)). Marina Vital apontou que o uso da ferramenta Level 4 ajudou a tracionar a identificação e aplicação de oportunidades de corte ([00:08:53](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.63p97d75et5t)).

-----

**Visão Geral do Faturamento da AWS em Setembro**: A fatura total da AWS fechou em setembro em 543 mil dólares, apresentando uma variação de menos 8 mil dólares em relação a agosto, influenciada também por ter um dia a menos no mês. A conta da Creditas Organization concentrou 490 mil dólares, enquanto a conta de staging e outras contas-membro totalizaram 53 mil dólares ([00:10:08](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.fxjfukqorv0w)). Joseph Lopes esclareceu que a conta da organização centraliza os planos de economia e reservas para todas as contas de fintech abaixo dela ([00:12:49](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.y5mb267oc7dv)).

-----

**Análise de Custos por Serviços Principais e Contas**: Na divisão por serviços principais, a conta de shift registrou 223 mil dólares (aumento de 2%), Creditas Prod fechou em 92 mil dólares com uma redução de quase 7% devido a cortes no processamento de NAT Gateway, e a Creditas Organization concentrou os saving plans e reservas ([00:11:32](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.af6z4uhjg7t9)). Nas tribos, Front liderou com 53 mil dólares, seguida por InfoSec com 13 mil dólares e Home Equity com 9 mil dólares. A tribo de Credit Experience apresentou um aumento de 31% devido a um processamento pontual de EMR e EC2, enquanto a infraestrutura teve Data Engineering em 293 mil dólares e Foundation em 63 mil dólares, restando 60 mil dólares em custos não alocados ([00:14:06](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.94a8gm3wsm0n)).

-----

**Oportunidades de Otimização na Tribo de Seguros**: Na tribo de seguros, cujos custos são predominantemente de instâncias EC2 e da conta herdada da Minuto Seguros, identificou-se que cinco instâncias do Database Migration Service estavam ativas sem nenhuma tarefa rodando, gerando um custo estimado de 400 dólares mensais ([00:16:58](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.vb1eha3dody0)) ([00:38:35](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.jb0zbd11ipqe)). Ronaldo Dias esclareceu que a nova arquitetura da unidade de negócios descontinuará essa infraestrutura até janeiro, migrando os bancos de dados SQL Server para eliminar esses custos recorrentes ([00:18:03](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.xbdh8n4w7784)).

-----

**Problema de Armazenamento na Tribo de Segurança da Informação**: Na análise da tribo de InfoSec, Marina Vital apontou que o bucket \`Creditas CloudTrail Logs\` possui 65 terabytes, mas sua política de ciclo de vida está configurada com um filtro para um prefixo inexistente, impedindo a transição de classes e acumulando um crescimento de 5 terabytes por mês em armazenamento standard ([00:20:12](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.tjeb9rsrkhgh)). Paulo Henrique Amorim assumiu o problema, afirmando que revisará e corrigirá a configuração do prefixo no mesmo dia ([00:21:27](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.v8k77652t23p)).

-----

**Otimizações na Tribo de Home Equity**: Na tribo de Home Equity, onde o Amazon RDS representa a maior parte dos custos, identificou-se que o banco de dados Camunda em staging possui 10 terabytes provisionados, embora a utilização real seja de aproximadamente 30%, gerando um desperdício de cerca de 700 dólares mensais ([00:22:42](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.ug2d9og9uu5h)). Ronaldo Dias comentou que avaliará o tamanho do staging com Toca para realizar reduções, pois não há justificativa para um volume tão alto em ambiente de testes ([00:23:56](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.7s7t4zv52bcb)).

-----

**Custos por Serviços e Atualização de Caches Redis**: O Redshift liderou os custos por serviço com 147 mil dólares, seguido por instâncias EC2, S3 com 81 mil dólares, RDS com 76 mil dólares e CloudWatch com 17 mil dólares. O custo de ElastiCache caiu quase 20% graças à migração das versões 4 e 5 para eliminar o suporte estendido em produção ([00:25:56](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.ykuecj7e5euv)). Restam alguns caches órfãos ou com arquivos de manifesto arquivados, cujos custos residuais de suporte estendido somam cerca de 800 dólares mensais e serão tratados separadamente para exclusão ([00:27:15](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.m5zw30hflhsz)).

-----

**Planejamento de Reservas e Custos de RDS e Redshift**: O Redshift teve variações decorrentes do aumento de 8% no concurrency scaling e de ajustes em serverless. No RDS, a redução pontual de reservas expiradas no fim de setembro levou ao aumento temporário de instâncias on-demand ([00:28:31](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.g3vatl84t2yl)). O time de DBRE optou por não reservar 100% das instâncias T3 micro, mas sim 80%, pagando on-demand até a migração para Graviton com base em estudo apresentado por Mari ([00:30:01](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.v35xskp5oxfv)). Além disso, o suporte estendido do PostgreSQL teve instâncias migradas, restando apenas uma instância do Authorizer ([00:31:08](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.80bee7h35nly)).

-----

**Ações Finalizadas em Setembro**: Em setembro, foram concluídas ações de atualização das versões do Redis com economia parcial de 670 dólares e total de 700 dólares a partir de outubro ([00:32:27](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.pvaki5soli9b)). Também foram adicionados VPC endpoints em staging e produção para cortar o tráfego e os custos do NAT Gateway, gerando uma economia parcial de 2.800 dólares em setembro e estimada em 6.000 dólares mensais combinados ([00:33:42](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.enxoavscqqsc)). Adicionalmente, Aurélio reportou o fechamento de 14 tickets de remoção de infraestrutura e aplicações, cuja economia total combinada das três frentes atingiu 7 mil dólares mensais ([00:34:50](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.hyb92q8iyqv1)).

-----

**Ações em Andamento e Lembretes Operacionais**: As iniciativas em andamento incluem a finalização da migração da última instância para encerrar o custo de suporte estendido do PostgreSQL conduzida junto ao time de DBRE ([00:36:07](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.z80smhloidrw)). Marina Vital reforçou a importância do preenchimento correto da planilha de ações e da adição da label nos tickets do Jira para garantir a visibilidade e o rastreamento adequado pelo comitê ([00:37:19](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.9i8qt234t54b)).

-----

**Esclarecimentos Finais e Uso de Ferramentas de Inteligência Artificial**: Allan Araujo questionou a diferença entre a tribo de seguros e a Minuto, sendo esclarecido por Ronaldo Dias que a Minuto foi adquirida pela Creditas e posteriormente unificada e renomeada internamente para seguros ([00:38:35](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.jb0zbd11ipqe)). Por fim, Marina Vital compartilhou o uso do Multi-Control Plane do DataDog via linguagem natural para consultar custos do Cloud Cost Management e montar relatórios de forma ágil ([00:39:46](https://docs.google.com/document/d/1znto5ogXlWuYn7ebPvvLiSaxUy5oaAIbd-tQ2VmdlxM/edit?ouid=108913238464406425154#heading=h.oex3179qbwqe)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=llREvOw84F_3-vp8_WNMDxIROBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 15, 2026

## **Comitê FinOps - Sync - Transcrição**

### **00:00:10**

  

**Hudson Douglas Pereira:** Olha ele aí.

**Evandro Chimatti de Camargo:** Salve.

**Hudson Douglas Pereira:** Olha ele. Tá bom.

**Evandro Chimatti de Camargo:** Bom,

**Hudson Douglas Pereira:** Bom também.

**Evandro Chimatti de Camargo:** e você não tá bom demais.

**Hudson Douglas Pereira:** Já quase cestou de novo.

**Evandro Chimatti de Camargo:** Sempre bom. Oi,

**Marina Vital:** E aí, gente,

**Giovanna Almeida Sousa:** Yeah.

**Marina Vital:** beleza?

**Evandro Chimatti de Camargo:** salve salve.

**Marina Vital:** Salve salve.

**Antonio Gean Rodrigues De Sousa:** Morning.

**Jeferson Silva (Jef):** pessoal.

**Hudson Douglas Pereira:** Eu

**Antonio Gean Rodrigues De Sousa:** Ninguém tá me ouvindo.

**Evandro Chimatti de Camargo:** installations.

**Antonio Gean Rodrigues De Sousa:** Agora sim. Agora sim. Acho que vocês estão me ouvindo direito.

**Jefferson Schwantes:** Não.

**Antonio Gean Rodrigues De Sousa:** Bom dia, pessoal. E aí?

**Evandro Chimatti de Camargo:** dia

**Jeferson Silva (Jef):** Bom dia, Ja.

**Hudson Douglas Pereira:** acho que você não tava ouvindo a gente direito, porque a hora que você entrou, a gente tava te ouvindo.

**Antonio Gean Rodrigues De Sousa:** Só que vocês estavam me ouvindo no microfone que tá voltado lá pro teto.

  
  

### **00:01:29**

  

**Antonio Gean Rodrigues De Sousa:** É que eu tenho eu tenho cinco microfone,

**Hudson Douglas Pereira:** Ah,

**Antonio Gean Rodrigues De Sousa:** cara, plugado no computador.

**Hudson Douglas Pereira:** o cara tá no estúdio de TV, né? Tem,

**Antonio Gean Rodrigues De Sousa:** É tipo isso.

**Hudson Douglas Pereira:** tá microfonado até até o corredor.

**Antonio Gean Rodrigues De Sousa:** Ai, uai. Não era daily não.

**Jeferson Silva (Jef):** Não,

**Antonio Gean Rodrigues De Sousa:** É. É, é ironia,

**Jeferson Silva (Jef):** pô.

**Antonio Gean Rodrigues De Sousa:** gente. Conta ironia.

**Evandro Chimatti de Camargo:** Gostei muito,

**Antonio Gean Rodrigues De Sousa:** Conta ironia.

**Evandro Chimatti de Camargo:** né?

**Jeferson Silva (Jef):** O cara o cara quer realmente ser ouvido, né? tem cinco microfones.

**Antonio Gean Rodrigues De Sousa:** Eu ten Não,

**Hudson Douglas Pereira:** Isso que é redundância, né?

**Antonio Gean Rodrigues De Sousa:** cara, eu tenho esse aqui que tá na minha frente. Tenho o do headset, tem o da webcam, tem o do MacBook, tem mais um que eu não sei onde é que tá.

  
  

### **00:02:02**

  

**Evandro Chimatti de Camargo:** Meu parceiro, a redundância tá aprendendo fazendo curso com ele.

**Antonio Gean Rodrigues De Sousa:** Tudo que eu falo, eu falo redundantemente.

**Evandro Chimatti de Camargo:** Então você mente bastante. Tem um pino aqui.

**Antonio Gean Rodrigues De Sousa:** Aí o cara descobriu meu segredo.

**Evandro Chimatti de Camargo:** Ah, saf na

**Antonio Gean Rodrigues De Sousa:** Oxe, quem vai puxar dele hoje?

**Hudson Douglas Pereira:** Eu

**Antonio Gean Rodrigues De Sousa:** Outra ironia,

**Evandro Chimatti de Camargo:** finops.

**Antonio Gean Rodrigues De Sousa:** desculpa. É outra ironia. Desculpa, eu não consigo.

**Evandro Chimatti de Camargo:** Ah,

**Jeferson Silva (Jef):** Pô, geralmente é quem pergunta, hein?

**Evandro Chimatti de Camargo:** tá bom.

**Jeferson Silva (Jef):** Conta ironia também.

**Evandro Chimatti de Camargo:** Cadê você?

**Marina Vital:** Seu Jean volta no Jean.

**Antonio Gean Rodrigues De Sousa:** Sou o mais votado,

**Alexis Cvirkun Urbanskyy:** Vamos,

**Antonio Gean Rodrigues De Sousa:** então.

**Hudson Douglas Pereira:** ia falar que eu tava sentindo falta da Júlia alfinetando lembrei que ela tá de férias,

**Antonio Gean Rodrigues De Sousa:** Ah,

**Hudson Douglas Pereira:** né?

**Antonio Gean Rodrigues De Sousa:** tá de férias.

  
  

### **00:02:51**

  

**Antonio Gean Rodrigues De Sousa:** Ela tá de férias. Só tá descansando.

**Hudson Douglas Pereira:** As deles já não são mais a mesma.

**Antonio Gean Rodrigues De Sousa:** Não, antigamente que era bom.

**Evandro Chimatti de Camargo:** Ai, ai. Antigamente quando a gente fazia a dele pelo telefone, né?

**Paulo Henrique Amorim:** Bom dia, pessoal.

**Antonio Gean Rodrigues De Sousa:** Bom dia, Yeah.

**Evandro Chimatti de Camargo:** Oba.

**Jefferson Schwantes:** Yeah.

**Jeferson Silva (Jef):** Ô,

**Evandro Chimatti de Camargo:** Tinha que pedir para operador.

**Jeferson Silva (Jef):** já trabalhei em time,

**Evandro Chimatti de Camargo:** Oi.

**Jeferson Silva (Jef):** já trabalhei em time de fazer a dele em té pra galera não se prolongar muito para falar e falar rápido. Так.

**Evandro Chimatti de Camargo:** Foi estratégia.

**Marina Vital:** rais

**Antonio Gean Rodrigues De Sousa:** Eu já trabalhei em time que fazia daily em pé e a galera se prolongava e a gente ficava com a perna doendo. Então também não foi uma estratégia muito boa,

**Evandro Chimatti de Camargo:** Eu trabalhei em time que

**Antonio Gean Rodrigues De Sousa:** cara.

**Alexis Cvirkun Urbanskyy:** E na frente.

  
  

### **00:03:44**

  

**Hudson Douglas Pereira:** No.

**Evandro Chimatti de Camargo:** o pessoal fazia dele em pé e quem não tava falando fazia polichinelo.

**Antonio Gean Rodrigues De Sousa:** Deus, cara, que inferno. Deus que me livre. No começo do scrun ali, quando todo mundo ficou maluco, né, que inundou a indústria. Não, a gente tem que fazer os ritos, tem que fazer os ritos. Ninguém sabia o que tava fazendo. Era muito engraçado, cara. Eu sofri bastante, mas era muito engraçado.

**Marina Vital:** Ô, eu vou, bora começar. Eu vou startar a gravação.

**Allan Araujo:** Que que é isso?

**Marina Vital:** Boa. Eh, pessoal, bom dia. A gente vai começar a a cinc desse mês do comitê de Finops. Aqui a ideia é a gente trazer toda a parte ali de faturamento, né, que a gente teve eh no mês de setembro, fazendo comparativo com agosto. Para iniciar ali, a gente vai ter um recap também. A gente fechou o quarter, então vamos dar uma olhada no que no que foi feito, que a gente tem eh mapeado dentro da planilha de ações e também passar ali pelo que a gente finalizou no mês de setembro, o que que tá em andamento e no final abrir um espaço ali pra gente poder eh discutir.

  
  

### **00:05:04**

  

**Marina Vital:** Se alguém quiser trazer algum ponto também, pode ficar à vontade. Boas recadinhos aqui paroquiais. Primeiro, a gente tem um canal Nislec, acabei de dar um arroba lá, então acho que quem tá aqui conhece. Eh, label não gira, então cada cardia dentro da sua eh squad, tribe ad e tem relação, né, com alguma ação que que envolva ali otimização de custo, adiciona a labelinops action item. Com essa label, a gente consegue traquear a ação que foi feita ali durante o mês e sumarizar ela dentro da planilha de ações, que é ali onde a gente eh busca realmente qual foi o o a redução, quanto que foi efetivo ali e depois a gente traz aqui pro comitê pra gente apresentar. Eh, a gente tem um dashboard também. H ali onde a gente consegue olhar pros cards do Gira, a gente também olha através da label de Ifnops action item, por isso que ela é bem importante pra gente conseguir eh capturar tudo que foi feito. E a gente usa a o cloud question management, é o CCM, tá ali dentro do data Dog.

  
  

### **00:06:20**

  

**Marina Vital:** Eh, qualquer pessoa que temha acesso ao ambiente ali do data Dog de produção, tem acesso ao CCM. Só olhar no menu à esquerda, vai ter lá o ícone do Cloud Cush. A gente tem usado ele aqui para trazer essa parte de visão de cursos, tá? Inclusive a parte de de relatório, ele tá conectado ali com a WS, então é uma ferramenta que a gente consegue eh ter mais informações ali da além do Co Explorer. Então a gente traz ela aqui com como fonte da verdade. expectativa aqui do comitê, eh, ter a participação de todos, eh, colaboração de forma geral, comentários, tirar dúvida, podem ficar à vontade aí sempre para interromper, levantar a mão e, e participar junto com a gente. Beleza? Começando com o recap aqui de de Q3, eh nós tivemos 14 ações concluídas. Isso dentro do que a gente tem dentro da planilha de de ações, tá? Eh, talvez a tribe aqui de alguém não esteja incluída porque não está na planilha e porque não tinha label. Então, por isso que é importante.

  
  

### **00:07:31**

  

**Marina Vital:** Então, a maioria dessas ações aqui, se não todas, são concentradas dentro do time de foundation, né, ali da squad de platformering, eh, enable e dbre. H save mensal aí acumulado desses 3 meses do quarter, a gente teve 19 cas, tá? Finalizando a partir de setembro ali, a gente sumarizou 19, tirado da fatura mensal. Esses 19K aí, olhando no período de 12 meses, a gente tá falando de 230K, eh, que não vão aparecer mais na fatura, porque foram ações realmente ali que eh não foram uma variação, né? foi alguma ação efetiva que a gente fez algum corte de custo e também a gente num Q3 a gente conseguiu atingir a nossa meta de redução. A gente tinha ali como expectativa reduzir 55k de fatura por mês e aí a gente conseguiu eh chegar em setembro, acho que até talvez em agosto ali pro final de agosto ou começo de agosto a gente tinha atingido a meta. E aí fazendo toda a parte de eh de outras ações que foram executadas até o final de setembro, a gente chegou aí a menos 75k mensal de fatura eh da WS.

  
  

### **00:08:53**

  

**Marina Vital:** Ali embaixo eu coloquei só a evolução do save. Então, Júlio, a gente começou ali fazendo algumas ações. final do mês ali a gente conseguiu capturar quase 8K de redução. Aí o acumulativo para agosto, somando, né? Então, julho e agosto a gente foi para 14. Setembro a gente finalizou 19K eh, de redução ali. E aí, e aqui é uma uma parte bem importante, né? a gente eh tinha começado acho que dois ali olhando pra ferramenta da Level for para ajudar a gente a dar tração, principalmente na parte de de localizar alguns finds ali, tipo que eh não eram tão visíveis dentro das ferramentas que a gente já usava e também para ajudar a gente a fazer o apply, né? porque às vezes você conseguia identificar que tinha uma oportunidade, mas eh faltava ali capacity pra gente conseguir eh efetivar essa essa redução. Então, principalmente nesse período de Q3 com a ferramenta da Level 4, a gente conseguiu dar bastante tração no que a gente tinha ali mapeado e e aí a gente conseguiu atingir esse valor aí de acumulado 19K, não é acumulado do ano todo, tá?

  
  

### **00:10:08**

  

**Marina Vital:** Que a gente tá falando de Q3. Então, em setembro, a gente chegou ali a 75k, eh, comumativo desde janeiro para cá. Alguém quer fazer algum comentário? Tá tranquilo até aqui. Beleza. Beleza. Eh, falando do da fatura de OWS, eh, desculpa, ali tá agosto, mas é setembro, tá? Eh, a gente fechou setembro com o valor total de 543K. Eh, ali em agosto a gente tinha fechado em 551, então a gente tem uma evolução de custo de 8K. teve algumas ações executadas e e lembrando também que em setembro a gente teve um dia a menos eh do que agosto, então tem uma parte aqui também que é referente a esse dia a menos, tá? Eu avaria o percentual em cima disso de menos 1,5 ali por quebrando aqui esse esse custo de fatura WS, a gente teve 490K na Creditas Organization, que é ali onde a gente tem concentrado principalmente os workloads eh de de produção, né, Creditas Prod, que é o maior. A gente tem a conta de de staging também.

  
  

### **00:11:32**

  

**Marina Vital:** E agosto a gente tinha fechado em 496K. Seguindo paraa Creditas Organization, a gente fechou em 53k. A gente teve uma redução ali de quase 3% eh ali em cima do valor e a gente tinha em agosto também ali fechado quase que uns 55. Passando pelos custos da das contas aqui à direita, eh, não muda muito assim o cenário de variação de conta, né? Acho que todos os meses a gente tem observado que a gente sempre tem ali no início a parte de bem fácil, que é onde tá concentrado principalmente shift, então eh acaba cobrindo grande parte do custo dessa conta. A gente fechou com 223K, teve um pequeno aumento ali, uma variação de 2%. Eh, vou falar das top três, tá? Eh, se alguém quiser que a gente comente de outro, eu acho que nos próximos slides a gente acaba falando um pouco mais sobre os serviços. E aí, Creditas Pro, eh, 92K fechamento, menos eh 6 quase 7% ali de redução. Teve muito a ver também com corte de processamento de Nat Gateway. Eh, foi uma das ações que a gente vai falar no final ali.

  
  

### **00:12:49**

  

**Marina Vital:** H, aí depois a gente tem Acreditas Organization, que é onde a gente tem as nossas reservas ali grande parte. E aí, por isso que ela tem um custo quase muito parecido ali com a parte de de Creditas Prod, tá? É porque ali a gente acaba concentrando eh saving plans e parte de reservas também de contas. É isso. Alguém quer fazer algum comentário? Claro.

**Joseph Lopes:** Uma dúvida, Mari, eh, ali na organization que a gente tem as saving plans, reservas que você comentou, eh, ele conta todas as orgs de fintec, no caso,

**Marina Vital:** Isto conta todas isto tudo tudo que a gente tem abaixo

**Joseph Lopes:** e aí concentra ali.

**Marina Vital:** acaba entrando dentro dessa conta. Só não lembro quantas contas são, mas eh sei lá, talvez 10 ou até mais. eh tem bastante conta e acaba eh a gente concentra nela, né? Então, sei lá, a parte de de saving pls que a gente tem contratado, acho quase 30k, 26K. E aí isso as outras contas membros ali, né, que tem um consumo, por exemplo, de computam consumindo esse valor.

  
  

### **00:14:06**

  

**Joseph Lopes:** Boa.

**Marina Vital:** Ã, seguindo aqui, parte de custo de tribe. Eh, eu queria ter invertido, na verdade era para ser custo de serviço, mas vamos deixar custo de tribe primeiro, depois a gente entra em serviço. A gente tem aqui também não mudou muito a ordem da do que a gente viu e de custo por tribe do da última C, né, de de agosto. A gente tem ali na frente, na frente, né, eh fechando com 53k mês de setembro. Depois a gente tem FOSEC com 13K e a gente tem Home Equity ali com 9K. Eh, tem ali também a parte de crash experience, é só o comentário, porque ali a gente tem uma variação de 31% de aumento de custo. Isso daqui é relacionado a um processamento que é feito ali junto com o EMAR, C2. Eh, acho que talvez o time de data tenha mais contexto, eh, mas acontece em períodos específicos ali do mês e aí ele acaba gerando essa variação alta, mas são coisas pontuais ali, é um processamento pontual que roda. E aí acho que já já tinha observado em outras em outras assim também eh essa variação para mais, mas é por isso assim não é um custo eh novo ou algo que ainda tá acontecendo.

  
  

### **00:15:35**

  

**Marina Vital:** E aí aqui do lado direito a gente tem a parte de infra, né, que é foundation e data engineering. Eh, data engineering ali fechando com 293K e foundation e com 63k. a Foundation, principalmente custo de EKS e EC2, eh, que acabam, eh, puxando esse número e data engineering, eh, parte de headshift ali também que tá tá locado para para data. A gente tem uma parte do custo também, tem aqui, a gente tá trazendo as top 10 tribes, né? não tem todas, mas as outras eh drives que a gente tem ali alocadas, elas somam 17K e a gente tem um custo eh não alocado e talvez tenha uma oportunidade aqui da gente olhar para isso também de 60k, tá? E aí tem outros recursos ali, eh, que que poderiam ser alocados assim para alguns times. E, e tem uma parte aqui também que é mais, eh, compartilhado aí, seria mais complexo conseguir fazer, mas tem essa oportunidade também de olhar para esse número. Ele tem sido estável, tá? esse esse essa eh parte de não locado por Tribe, mas é uma oportunidade que a gente tem aí para olhar depois mais para frente.

  
  

### **00:16:58**

  

**Marina Vital:** Eh, eu vou entrar aqui num detalhe das três primeiras tribes, tá? É só a parte ali de oportunidade que eu consegui identificar. Depois se alguém quiser comentar sobre outra, quiser que a gente olhe eh é junto, não precisa ser aqui nesse fórum que o que o período às vezes é curto, mas a gente pode olhar depois, tá? Eu vou trazer ali de Insury, Infosc e Home equity. A parte de insur aqui, eh, não sei se tem alguém da Tribe, mas depois se quiser fazer algum comentário ali, basicamente insuranc a o custo quase que total é de S2. Eh, e aí tem o custo da conta da minuto, que basicamente a gente une também. Então, por isso que a gente vê essa diferença tão grande de custo, né, de de trib, porque que isso é tanto e as outras tribes você vê eh uma locação menor, mas é por conta da conta ali que tem da minuto. É, e aí o resto, né, tá mais quebrado ali pra parte de S3, tem a parte de DMS também, eh, RDS e o Director Servers também que tem ali dentro da conta.

  
  

### **00:18:03**

  

**Marina Vital:** Aqui como oportunidade dessas instâncias que tem do DMS, eh, que estão criadas e foram criadas ali para fazer algum tipo de migração, eh, cinco delas não tem nenhuma tarefa rodando. Eh, tá? E aí, tipo, seria interessante dar uma olhada para ver se essas essas instâncias precisam realmente est ali up e se não faz sentido também descontinuar, tá? O valor aqui estimado dá $400 ali por mês. Eh, não é tão expressivo, mas já é um valor ali, se a gente não tiver usando, é só eh excluir as instâncias que tem ali. E e aí a gente consegue eh ter essa redução e ter menos recurso também ali eh abandonado, tá, dentro da conta.

**Ronaldo Dias:** aqui, Marina. E eu não tô no escopo do da BU em si de seguros, mas a nova arquitetura de seguros vai descontinuar toda essa infraestrutura.

**Marina Vital:** О.

**Ronaldo Dias:** Então aqui a gente já deve ter num futuro próximo aqui eh uma redução bem significativa de custo. Tanto que a gente já tá até como uma consultoria eh trabalhando para migrar ali, principalmente a parte de banco de dados também pra gente poder desligar essa esses SQL servers aí rodando, que também tem um custo significativo todos os meses.

  
  

### **00:19:21**

  

**Ronaldo Dias:** Então, se tudo der certo até janeiro,

**Marina Vital:** Boa.

**Ronaldo Dias:** a gente já consegue trazer um impacto importante aqui de de redução. M.

**Marina Vital:** Não, show. Beleza. Eu tinha, eu acho que o Toca tinha até mencionado ali no canal de Finops uns meses atrás. Eh, não sei se o toque ainda tá acompanhando o projeto, mas ele tinha até pedido ali uma estimativa, tinha algumas instâncias ali que eh eu acho que que fazem parte desse projeto que seriam descontinuadas, mas legal trazer o ponto. Vamos lá.

**Ronaldo Dias:** Boa. Na verdade, agora tá tudo com toca, tá? Então, eles estão focando nisso.

**Marina Vital:** Ah.

**Ronaldo Dias:** Eu eu não estou com seguros mais eh porque unificou a BU com arquitetura, né? Agora tá muito mais próximo, então tá tudo com toca. E faz sentido porque o impacto aqui vai ser pensando em custo, né? a o o a entrega da nova arquitetura vai mexer diretamente esse ponteiro aqui de custo da da arquitetura antiga.

**Marina Vital:** Show. Muito bom. Muito bom.

  
  

### **00:20:12**

  

**Marina Vital:** Então a gente, né, eh eh com o projeto finalizando aí a gente vai ver insur se reduzindo um pouco mais, chegando mais próximo ali das outras tribes, né, em questão de eh de custo ali por mês. Aí a gente tem Infossec aqui também. Eh Infossec fechou com 13. Teve uma pequena variação ali comparado com agosto, eh, bem pouca coisa. Eh, aí aqui tem um achado, tá? Tem um, sei se tem alguém aqui de Infosc, mas tem um bucket ali, eh, o Creditas Claud Fire Logs. Esse bucket ele tá com 65 teras. Ele tem uma política de life cycle, só que essa política ela tá olhando, ela tem um filtro ali por prefixo e ela tá olhando para um prefixo que não existe. Yeah. eh eh dentro ali do bucket, né? Então essa life cycle, basicamente ela não tá sendo aplicada. Eh, e aí esse custo de armazenamento em standar ali tem acumulado, crescendo aí 5 teras por mês. Então, seria interessante dar uma olhada eh e ajustar a parte do prefixo ali, ver qual faz sentido paraa gente ver esses objetos transitando ali entre as classes.

  
  

### **00:21:27**

  

**Paulo Henrique Amorim:** Perfeito, Marina. Eh, vou dar uma olhada aí. Não sabia disso. Tava mal configurado ali. Eu vou dar uma olhada hoje já e resolvo esse ponto.

**Marina Vital:** Show. Beleza, Paulo. Eh, é isso. E aí tem um outro ponto aqui que eu vi também, mas eu acredito que é para alta disponibilidade, né, Paulo? tem dois HSMs ativos ali, eu vi que eles estão eh em às vezes diferentes, então eh faz sentido. A princípio, só o que tinha me chamado atenção ali, eh aí eu não sei se foi alguma ação que foi feita dentro da conta de security, é que tava no mês de setembro teve algumas rotações ali de HSM, eh, de recurso que existia e foi excluído e criou, excluiu. E aí teve algumas eh teve essa rotatividade, mas no final ali esses dois permaneceram ativos. Boa. Seguindo aqui pra parte de home effort também, eh, aqui a gente vê que grande parte do custo dessa tribe é relacionado a RDS, então 52% ali armazenamento, 29% do custo relacionado à BECAP e custo de instância ali, eh, é uma fatia de 19%.

  
  

### **00:22:42**

  

**Marina Vital:** Aqui em home equity tem um storage ali desses bancos que que é o do o journeycamunda. Eh, ele tem 10 teras em staging. Eh, eu não sei se faz sentido se de repente foi só a questão de usar o mesmo template e acabar provisionando a mesma quantidade em prol de também esse valor. Eh, mas pode ser uma oportunidade. De repente, assim, o que tem ali em uso é basicamente 30% desse valor. Eh, eh, então, de repente tem eh pode ser vista essa questão de reduzir o tamanho desse banco, desse storage, né, na verdade, mas eh aí tem a observação aqui que precisaria eh recriar essa estância e fazer um resistor ali para usar um um tamanho de de disco menor, mas eh foi uma coisa que chamou um pouco atenção ali. Acabei, eu não lembro se eu trouxe. Ah, sim. Tá, tem ali, e são quase 700 por mês, tá? Só com essa parte de de mudança de storage desse banco que tá em stagem. Às vezes não, eu eu não conheço qual que é a criticidade do banco, mas eh seria uma oportunidade legal.

  
  

### **00:23:56**

  

**Marina Vital:** a parte ali em pró, é que eu trouxe. Isso aqui, eh, acho que faz sentido, é uma instância que a gente tem multiaz. Eh, e aí seria, eu trouxe esse ponto aqui só para checagem mesmo, né? Se faz sentido ter multiaz, se tá sendo utilizado, tal, mas é uma instância de de produção, tá? E aí tudo que a gente tem em multiaz, basicamente a gente dobra o custo, né? eh, de storage, de parte de armazenamento. Então, eh um ponto aqui a ser visto também.

**Ronaldo Dias:** Boa.

**Marina Vital:** Alguém quer fazer algum comentário?

**Ronaldo Dias:** Eu eu não tô em home, mas fiquei muito tempo lá.

**Marina Vital:** Lá.

**Ronaldo Dias:** Eu tenho contexto, tá? Eh, a gente fez um trabalho de espurgo bem grande já nesse banco do Camunda há uns anos atrás. Eh, muito provavelmente acho que essa questão de staging foi o ponto que você trouxe e acho que não, eu não vejo motivo para ser tão grande, não tem por eh ter tanto dado de staging pro uso normal ali. Então, acho que é uma coisa eu dou um toque no Toca.

  
  

### **00:24:56**

  

**Ronaldo Dias:** Eh, avisa o Tocamelhor, né? Senão fica com um trocadilho ruim. E porque a gente tá com ele e acho que tem oportunidade sim aqui, tá? De princialmente produção, acho que é mais complexo. Provavelmente tem como talvez reproduzir um trabalho de limpeza. Eh, não tem um espurgo de dados ali automático em todas os as áreas ali que usam o esse banco, mas em stage eu não vejo por ser tão grande, não teria motivo para para ter tanto volume de dado assim só para teste interno nosso.

**Marina Vital:** Uhum. Mas boa,

**Ronaldo Dias:** Eu mando uma mensagem para ele aqui ou se você puder também reforçar.

**Marina Vital:** eu vou eu vou inclusive. Ah, show. Ô Ronaldo, desculpa te interromper, mas eh eu comento, vou abrir a trad ali dentro do canal de Finops. Eu sei que Tocatá ali também, mas eu eu menciono lá também para para eles darem uma olhada e ver se consegue eh priorizar na link stage. Valeu pelos pontos. Boa. Eh, indo para serviços aqui, a gente também não mudou muito.

  
  

### **00:25:56**

  

**Marina Vital:** O Rift acaba despontando ali, fechou com 147K, eh, quase 3% a menos. Seguida a ES2, a gente teve uma pequena redução. Eh, e só lembrando, tá, aqui, eh, esses números um pouco menores, assim, é mais por conta de um mês, um dia menos ali em setembro. eh, não diretamente tem relação eh com algum corte de custo. Eh, S3 ali a gente fechou com 81, ã, RDS 76 e o Cloud Watch ali com 17K. Ã, a gente teve uma redução ali, tá? Já comentando dos pontos que que estão ali na esquerda. Eh, o Lest Cash aí caiu quase 20%. Aqui tá relacionado sim a uma ação. Então a gente já tava alguns meses falando sobre a questão do suporte estendido, eh, dos cashes ali que estavam tinham alguns na versão quatro, cinco. a gente focou nessas duas, né? E a gente fez um trabalho ali de migração. Eh, em setembro foi na na nas contas produtivas. Eh, em agosto a gente tinha ficado ali nas contas de staging e aí a gente conseguiu eh eh finalizar.

  
  

### **00:27:15**

  

**Marina Vital:** Ainda tem alguns alguns cashes ali no ambiente de produção, mas a gente optou por eh avaliar a exclusão desses cashes, tá? porque eh muitos ali a gente não conseguia atualizar porque o RA tava arquivado. Eh, tinha outros que pareciam ser recursos órfãos, né? Então a gente via que dentro da parte do manifesto tinha um cash e a gente contrabia na WS. Em algum momento alguém renomeou ou aplicou e deu algum problema, acabou criando novo e o recurso antigo continua existindo ali dentro da WS. Então, esses casos, a gente optou por não fazer a parte de de migração e sim eh tratar em uma tesque à parte pra gente poder fazer a exclusão. Então, hoje a gente ainda tem ali remanescente uns 800 eh dólares por mês de suporte estendido em produção, acho que talvez um pouquinho menos, mas eh são referente a esses outros cashs aí que a gente tem uma tarefa para fazer um double check e depois partir ali para pra exclusão, tá? para fazer backup, exclusão do cash. Eh, o Rihift eu tinha comentado ali, o que puxou um pouco esse mês foi o concorrência scale.

  
  

### **00:28:31**

  

**Marina Vital:** Eh, subiu, é só essa parte desse uso aí subiu eh 8%, né? Foi 3 quase 4K. Eh, teve também um pouco de aumento ali em serverless do headshift, subiu 1K. Hã, a gente não vê tanta diferença ali na soma total, porque a gente tem a gente tem reserva do Rift, né? Como foi um dia menos ali no mês, então esse dia menos de reserva eh não é cobrado, ele acaba batendo ali no total do headshift. Eh, mas pro headshift são esses pontos. E ali sobre o RDS, né, que a gente fechou em em 76K, a gente teve eh também uma redução ali de de 1.2. Ã, a gente teve a gente teve um pouco de eh teve uma uma redução em RDS reservado, porque a gente teve reservas expirando no final de setembro. Eh, e aí a gente renovou um pouco mais paraa frente. Então, a gente renovou no dia primeiro, então o valor reservado ele acabou caindo porque a partir dessa data o que foi inspirado ali foi rodado em um demen, né? Então, a gente vê eh reserva caindo ali, tipo eh, quase um ã quase 1.5k.

  
  

### **00:30:01**

  

**Marina Vital:** E aí depois eh a gente fez a a reserva, a reserva ali das instâncias na no começo de outubro. E mas assim, aí desse ponto aqui é que a gente vai observar um demen subindo até essa data, né? E aí teve alguns outros eh recursos depois não sei se a Mari quer comentar. Samari tá aqui de DBRE, mas eh a gente tem um plano ali também de a gente não reservou, por exemplo, 100% do que a gente tinha de T3 micro, porque a gente tem a ideia de migrar isso para gráviton. Não sei se a Mari ou alguém de DBR tá aqui, se pode me corrigir se eu tiver falando besteira. Então, a gente vai ver, a Mari fez um estudo ali e tal e viu que o ponto de equilíbrio ali seria a gente melhor, a gente pagar um demen até a gente conseguir migrar essas instâncias. Eh, seria mais eh econômico pra gente pagar até lá eh esse período ondem do que reservar o período de um ano, porque a gente eh teria um custo maior. Então a gente acabou não reservando 100%, acho que ficou em 80% dos T3 micro.

  
  

### **00:31:08**

  

**Marina Vital:** Então, a gente vai ver eh mais agora para talvez no próximo faturamento de de novembro, quando a gente olhar para R10, talvez a gente vê um pequeno aumento ali de custo on demand, mas é muito por isso. Eh, e a gente fez reserva também eh em SCD, a gente não tinha reserva lá e a gente reservou alguns alguns tipos da ali de de pro RDS, tá? Então, eh, em em SD a gente vai ver um pouco de redução e talvez em PRO tem um equilíbrio ali entre um demen e também o que a gente fez de reserva. Eh, também teve a parte eh de queda ali de de 1.000, né, referente às que o pessoalde DBR tem feito eh de suporte estendido do Post Gree, então eh ainda falta para finalizar essa iniciativa uma instância eh ali do acho que do Autorizer, fecha essa parte de de imigração eh em cima desse ponto. Então, sobre os serviços destaque são esses pontos. Eh, alguém quer comentar? Tá com alguma dúvida sobre algum outro? Tá tranquilo. Então, beleza.

  
  

### **00:32:27**

  

**Marina Vital:** Eh, indo aqui para as ações finalizadas. Eh, a gente teve em setembro, a linha ainda não finalizou a parte, né, que eu tinha comentado. Desculpa, confundi. A gente finalizou a parte do upgrade dos dos cashs do Redis, ã, né, dentro ali a gente ficou trabalhando em setembro no ambiente de produção, tem aquela questão dos cashes que a gente vai avaliar a exclusão, mas aqui essa soma a gente não tá trabalhando mais. Eh, e aí em setembro a gente teve ove parcial ali de 670. A gente fez bem no comecinho, finalizou ali, acho que no dia 2, 1 de setembro, então foi quase o saving eh completo. A partir de de outubro ali vai ser 700 em cima desses cashes que foram atualizados. A gente deixa de pagar por suporte estido. Eh, e aí a gente tem até final de janeiro ou fevereiro pra gente começar, aliás, até antes, né? um pouquinho antes, porque a gente tem as versões seis ali do Redis que entram em suporte estendido. Então, eh, a gente precisa começar a olhar para isso agora, para novembro, dezembro, para já fazer o plano de ação, eh, e migrar essas instâncias, tá?

  
  

### **00:33:42**

  

**Marina Vital:** a gente não priorizou em fazer elas nesse momento porque o foco era deixar de pagar o suporte estendido. Então a gente vai fazer uma segundação depois para olhar para essas versões seis que entram esporte estendido a partir do final de janeiro ou final de fevereiro. Eh, a gente teve as ações também ali de adicionar um VPC end point e para reduzir custo, cortar custo de Nat Gatway. Então, tanto na parte de fintech stage quanto Prod, a gente não tinha esses end points 23. Então, tudo que a gente tinha ali de tráfego, eles passavam pelo NAT,isso tinha custo, um custo alto, inclusive. Eh, e a configuração aqui foi muito simples. A gente adicionou esses, eh, ess gateway ali e aí isso não tem custo pela WS, tá? eh, parcial ali tanto de stage prod que a gente finalizou em setembro, ficou em $2.800 e aí mensal eh a soma dos dois ali vai dar uns $6.000. H, e aí a gente teve também ali dentro da nossa parte de service desk, né, o Aurélio abriu alguns tickets pra gente.

  
  

### **00:34:50**

  

**Marina Vital:** A gente finalizou eh grande parte deles ali em setembro a gente finalizou 14 tickets. Esse valor ainda tá sendo apurado, a gente precisa eh buscar ali. Foi uma remoção de infra. Então, eh tinha casos que envolvia parte de RDS ou qualquer outro recurso ali dentro da WS. E também tinha a parte de da e tinha coisas que às vezes era só a parte de app rodando dentro do cluster. Então a gente tá eh fazendo esse levantamento para entender também qual que foi o o saving aqui dessa ação, tá? Essa a ação que acabou virando ticket ali, na verdade, né? Eh, foi reportado pelo Aurélio. Eh, total mensal. Então, a gente eh tem 7K dessas eh três ações. E relembrando eh são ações eh que tão dentro da planilha ali que a gente tem e a gente faz a sumarização, tá? Se tiver alguma ação também que foi finalizada pelo seu time aí em setembro, é só adicionar dentro da planilha, pôr a label dentro do ticket, a gente consegue traquear também pra gente pôr ali, acabar não entrando tudo junto, Per Eh, a gente consegue às vezes destacar eh três ações, mas às vezes o a Tribe tá ali trabalhando em outro que acabou impactando também.

  
  

### **00:36:07**

  

**Marina Vital:** Ã, acho que finalizados. É isso. Em andamento, eu já tinha comentado, a gente tem o trabalho ali com DBRE, falta eh migrar uma instância ali para finalizar esse trabalho de de encerrar o custo por suporte estendido. Eh, então, basicamente é isso. Aqui a gente ainda vai apurar o custo. Eh, não é uma ação que começou até onde eu lembro, tá? essas meninas me corrigem de DBRE, mas eh é uma ação que já tem já tá vindo aí de alguns meses, começou em stagem, veio para Prod. Eh, lógico que cada mês que você consegue eh eh encerrar, fazer o upgrade do banco, você tem um save, mas a gente vai trazer eh esse save em total que foi acumulado nesses meses durante as ações, a gente traz ela como ação finalizada ali, quando ã se a gente finalizar esse mês, a gente traz no próximo de novembro. Eh, porque aí senão a gente fica trazendo recortes, pedaços aqui, mas a gente ainda boa, são em que três e mas aí a gente traz o acumulado, quanto que deu no total ali de tudo que foi que foi emigrado, tá bom?

  
  

### **00:37:19**

  

**Marina Vital:** Ã, acho que é isso. Alguém quer trazer algum comentário em cima desses esses pontos aqui que eu trouxe? Fica tranquilo? Então, beleza. Eh, aqui a gente traz um lembrete, a gente sempre fala no começo da CINC, né? A gente fala ali das da planilha, da questão da label. É super importante pra gente conseguir trazer e dar visibilidade aqui dentro do comitê. Eh, se alguém tiver dúvidas sobre a planilha, não souber como preencher, ah, não tenho certeza como que eu busco ali dentro do CCM a o recurso e como que eu faço os filtros para localizar quanto que fío geral de saving, eh, pode sinalizar ali pelo canal de FinOpsque a gente ajuda também. A parte da label e é bem tranquilo por dentro do card também ali na no campo de label e aí a gente já consegue filtrar também. É por isso que a gente sempre traz esse esse lembrete aqui em toda assim aqui, tanto no começo quanto no final. Bom, é isso, gente. Eh, eu deixo aberto aqui para se alguém quiser comentar eh fazer algum algum comentário, senão acho que a gente a tem um um tempo final.

  
  

### **00:38:35**

  

**Marina Vital:** Eu só queria eh ninguém se manifestou ainda, mas Opa, vai lá, Alan.

**Allan Araujo:** Eu quero fazer uma pergunta, talvez seja também uma pergunta meio aprendendo coisas, mas eu lembro de ter visto que eh inurice tem o valor bem alto. Aí eu faço a pergunta, qual qual que a diferença da de inú e da minuto? M.

**Marina Vital:** Pô,

**Ronaldo Dias:** É a mesma coisa,

**Marina Vital:** eu vou

**Ronaldo Dias:** tá? É Minuto é era o nome antigo. A Creditascomprou a Minuto Seguros, só que depois ela matou a marca e passou a chamar internamente de de ins seguros.

**Allan Araujo:** Tá tranquilo, só para entender. Yeah.

**Marina Vital:** Bom, inclusive a a conta, né, eu não tenho certeza, mas eu acho que a conta que a gente tem ali, que chama Minuto, eh é uma conta que já existia e ela só passou para dentro da nossa eh organization, né, quando a gente fez ali o merge das das empresas.

**Allan Araujo:** Entendi. Entendi.

**Marina Vital:** Boa, eu ia só comentar eh só trazer aqui. Eu tenho eu tenho usado bastante ali a parte do MCP do data Dog.

  
  

### **00:39:46**

  

**Marina Vital:** Eh, e aí eu não sei se todo mundo sabe, mas a gente consegue usar ele também para para buscar os custos do CCM, tá? Então, tipo, às vezes a gente acha que é só a parte ali de da parte de métricas relacionadas às apps e tal, aos serviços, mas, eh, eu uso bastante inclusive para montar aqui os os reports também. Eh, eu uso muito para puxar e uma coisa ou outra eu olho ali pela UI para poder eh validar ou ou poder ajustar. E aí eu tenho algumas skills também para isso, mas era só para compartilhar também. Eh, tem a parte ali do MCP acaba ajudando bastante e você não necessariamente precisa eh saber fazer os filtros lá na console eh para algumas coisas. Então, o MCP, você vai usar a linguagem natural e você consegue ajustar ali e tal, para pegar qual que é a sua tribe, eh, ou a tag ali que você tá buscando para puxar o custo. Eh, e aí eu não sei se se alguém aqui tem usado também ali para olhar para essa parte de custo dentro do data Dog. Ã, às vezes eu também uso a parte do da WS ali para pegar do Cush Explorer, mas muito mais focado no CCM porque o CCM já tá conectado lá. essa se for algo muito específico, mas eh é bem interessante aí para quem quiser dar uma uma olhada também para usar o MCP do Data Dog e aí ele consegue também puxar ali, você dá só e o input inicial para ele olhar pra parte de de custos ou do cloud Cust e aí ele consegue conectar lá e buscar também eh os meses valores que assim a gente consegue olhar pela console. Bom, pessoal, mais algum ponto? Fechamos esse mês. Boa. Eh, obrigada aí pela participação. Mês que vem a gente tá junto de novo. E é isso aí. Boa semana, gente.

**Paulo Henrique Amorim:** Valeu, pessoal.

**Jefferson Schwantes:** Valeu,

**Alexis Cvirkun Urbanskyy:** Olha,

**Jefferson Schwantes:** Maria.

**Ludmila Chagas:** Olha,

**Marina Vital:** Valeu.

**Ludmila Chagas:** pessoal.

**Alexis Cvirkun Urbanskyy:** Mar.

**Evandro Chimatti de Camargo:** Valeu,

  
  

### **A transcrição foi encerrada após 00:42:03**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr