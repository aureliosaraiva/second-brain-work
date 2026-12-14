# **ð Observações**  

 out. 5, 2026

## **\<AF-SD\> Planning**

convidado [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Karoline Benatti](mailto:karoline.benatti@creditas.com) [~~Evandro Chimatti de Camargo~~](mailto:evandro.camargo@creditas.com)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=dGhjc3JyY3JwcjduZ3M1MDhrcHFibTk5Z25fMjAyNjEwMDVUMTMwMDAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?usp=drive_web&tab=t.njja2st2lpdo) 

  
  

### **Resumo**

Ajustes no Harness com transição para 4 trimestre via planejamento e métricas  
  
**Ajustes no Fluxo de Tarefas**  
Remoção do comando task para agilizar solicitações pull. Limpeza de sessão adicionada.  
  
**Roadmap do 4 Trimestre**  
Planejamento downstream estipula etapas até dezembro. Redução do tempo de entrega definida como indicador-chave.  
  
**Divisão de Tarefas Finais**  
Aleff focará no X e no zelador. Manoel absorverá demandas do Harness.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Cronograma downstream para o Q4** Alinhada a proposta de roadmap para o quarto trimestre com aceite técnico em outubro, homologação em novembro e hypercare em dezembro, pendente de validação com stakeholders.

  

## **Alinhada**

  - **Adoção de plugin para plano de rollback** Decidido criar um plugin dedicado para o plano de rollback em vez de inflar o escopo do Harness principal.
  - **Foco em lead time como KPI no Q4** Estabelecida a redução do lead time de PRs como a métrica e o indicador-chave de desempenho principal para o quarto trimestre.

  
  

### **Próximas etapas**

  - \[Manoel Jose De Freitas Neto\] Finalizar Tarefas: Finalizar as tarefas pendentes de portar o Evalu e revisar se são necessárias alterações após a portabilidade.
  - \[Aleff Alves Porto\] Ajustar Fluxo: Ajustar o fluxo de tarefas para remover a geração de especificações internas e focar apenas na execução da tarefa e abertura do Pull Request.
  - \[Aleff Alves Porto\] Reiniciar Sessão: Implementar uma forma de limpar a sessão ou o contexto acumulado após o comando de execução.
  - \[Aleff Alves Porto\] Rodar Backtests: Realizar os testes novamente conforme o planejamento de backtests.
  - \[Aleff Alves Porto\] Testar Zelador: Ler os Pull Requests e a documentação do Zelador para realizar os testes de integração e assumir a responsabilidade sobre essa frente.
  - \[Manoel Jose De Freitas Neto\] Criar Plugin: Criar um plugin para o rollback automático, permitindo que o Harness realize essa função de forma independente.
  - \[Aleff Alves Porto\] Estudar Custos: Elaborar um estudo comparativo real sobre custos e vantagens entre usar Inteligência Artificial versus o processo manual de code review.
  - \[Aleff Alves Porto\] Convidar Apresentador: Entrar em contato com Evandro ou Vini para convidá-los a apresentar o uso prático do Harness local.
  - \[Manoel Jose De Freitas Neto\] Organizar Cards: Abrir e organizar os cards no quadro referentes à integração entre o TI e o Zelador.

  
  

### **Detalhes**

  - **Ajustes no Fluxo de Tarefas do Harness**: Manoel Jose De Freitas Neto apontou que o Harness atingiu maturidade e a sustentação não deve ser o foco exclusivo ([00:06:03](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.qezjsuo32epa)). Aleff Alves Porto explicou que o comando \`/task\` gera mini-specs desnecessários e propôs removê-lo para que a revisão extraia os critérios diretamente da tarefa ou de texto livre, agilizando a abertura de solicitações pull ([00:08:30](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.52ll0t12gnqk)). Além disso, Aleff sugeriu adicionar a limpeza de sessão para evitar o acúmulo excessivo de contexto ([00:09:32](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.5t4g67coua7j)). Ficou decidido que Manoel concluirá a portabilidade do Evalu hoje ([00:07:21](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.1lp92le5nu8v)), enquanto Aleff ajustará o fluxo de tarefas, com Manoel assumindo o restante das demandas do Harness para permitir que Aleff mude de foco ([00:09:32](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.5t4g67coua7j)).
  - **Transição de Foco para o X e o Zelador**: Manoel Jose De Freitas Neto sugeriu que Aleff Alves Porto assuma a leitura de solicitações pull, documentação e testes das ferramentas X e zelador, visto que Aleff expressou desgaste em continuar evoluindo o Harness ([00:10:34](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.4kawp1s0yd5z)). Manoel apresentou uma visão do ciclo de desenvolvimento de produtos para o quarto trimestre focada em uma abordagem agênica, integrando o Harness, o X e o zelador com dados do Mixpanel e Datadog para realimentar os ciclos de descoberta e desenvolvimento ([00:11:37](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.133x9lpggj7)). Aleff concordou com a transição e assumirá essa frente ([00:10:34](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.4kawp1s0yd5z)).
  - **Roadmap Downstream para o Quarto Trimestre**: Manoel Jose De Freitas Neto apresentou o planejamento downstream para o quarto trimestre, estipulando etapas específicas: aceite técnico e aprovação de solicitações pull em outubro, homologação e aprovação de revisões em novembro, implementação de HyperCare e reversão em dezembro, e a operação de um Harness online com gatilhos não humanos no primeiro trimestre ([00:14:23](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.f06lq4ts3ruf)). Carol e Azuki darão suporte às frentes upstream. O grupo alinhou o planejamento que será apresentado a Thiago ([00:15:28](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.uf1k3t8h3rme)).
  - **Criação de Plugin de Reversão e Paralelização**: Manoel Jose De Freitas Neto e Daniel Gonçalves discutiram a inclusão de planos de reversão no ecossistema, com Daniel sugerindo a criação de um plugin específico para o Harness em vez de sobrecarregar a ferramenta principal. Manoel concordou e destacou que a atividade pode ser paralelizada ([00:17:35](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.9so2u9h23rop)) ([00:20:04](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.vf99o4txkzrl)). Ficou decidido que Manoel priorizará e desenvolverá esse plugin após concluir suas tarefas atuais, permitindo testar a integração enquanto Aleff trabalha nas ferramentas X e zelador ([00:18:49](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.272bageor7z)).
  - **Análise Comparativa de Custos e Métricas de Code Review**: Manoel Jose De Freitas Neto solicitou que Aleff Alves Porto realize uma análise real de custos, vantagens e desvantagens entre o CodeRabbit e as ferramentas X para fornecer evidências à diretoria ([00:21:23](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.hfxp2obdtfs6)). Aleff apontou que utilizarão painéis existentes e dados de licenças para o estudo ([00:22:50](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.ndao2lfewdaf)). Simultaneamente, Manoel indicou que o principal indicador-chave de desempenho para o quarto trimestre deixa de ser a adoção de inteligência artificial e passa a ser a redução da mediana do tempo de entrega de solicitações pull, apontando que as etapas de revisão levam em média de 50 a 58 horas ([00:24:01](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.g4fp2yz7q4uu)) ([00:28:01](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.sclfqqnjlufw)).
  - **Acompanhamento de Métricas Secundárias e Créditos do CodeRabbit**: Manoel Jose De Freitas Neto e Aleff Alves Porto avaliaram métricas secundárias como a taxa de pré-trabalho e a taxa de falha em alterações, sendo esta última considerada muito baixa e raramente reportada por reversões. Além disso, discutiram os créditos adicionais e novas ferramentas de segurança fornecidas pelo CodeRabbit, com Aleff comentando que a equipe atuará como cobaia para testar os recursos. A equipe registrou essas informações para acompanhamento ([00:30:04](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.1zt0us3cmwrp)).
  - **Demonstrações do Harness para Outros Times**: Manoel Jose De Freitas Neto propôs utilizar as reuniões quinzenais para demonstrar o uso do Harness e comandos de fluxo para outras equipes ([00:32:26](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.9tpssqomlguo)). Aleff Alves Porto sugeriu convidar Evandro ou Vini, que utilizam bastante a ferramenta nas equipes de alta, para realizar a apresentação técnica. Ficou combinado que Aleff contatará Evandro e Vini para verificar a disponibilidade de apresentação, planejando demonstrar as ferramentas X e zelador em encontros futuros ([00:33:34](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.sa19m0n94q4o)).
  - **Divisão de Tarefas Finais e Integração do Zelador**: Manoel Jose De Freitas Neto alinhou a distribuição final das atividades, definindo que Aleff Alves Porto concluirá suas tarefas pendentes e em seguida focará no X e no zelador, enquanto Manoel absorverá o restante das demandas do Harness ([00:36:00](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.ymostnny2t6j)). Para a validação, Manoel explicou que testarão a integração do zelador diretamente em ambiente de homologação utilizando tags em solicitações pull, onde o X aplica a tag, o zelador corrige e as ferramentas interagem de forma autônoma ([00:37:15](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.lmoeq22q6rtq)). Aleff lerá as documentações e conduzirá os testes com o apoio de Aurélio e Evandro ([00:38:25](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.rwh9pi5wpzi6)) ([00:40:57](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.vjiv4ythufj3)).
  - **Limpeza do Board do Jira e Próximas Entradas no Equipe**: Manoel Jose De Freitas Neto e Aleff Alves Porto revisaram e fecharam epics e cartões desatualizados no Jira, como o endpoint de execução autônoma e spikes de avaliação de ferramentas agênicas ([00:42:15](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.6z1wttbtcqef)). Além disso, Manoel anunciou a entrada de Mateus Castro a partir dos dias 15 ou 19 para estruturar a frente de catálogo junto à fábrica, zelador e Harness. A equipe limpou os registros antigos e preparou-se para a chegada da nova pessoa participante ([00:43:26](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.4mtol9tjw25k)) ([00:48:08](https://docs.google.com/document/d/1-3ex3B6i6PGqm0d2GI2LoU9tq5ZEwRbIiTxzQdgPu-M/edit?ouid=108913238464406425154#heading=h.2w03q7c1hfzc)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=rY6OWva3bXwY6SXAv6-yDxIOOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 5, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:00:32**

  

**Aleff Alves Porto:** Não.

**Daniel Gonçalves:** Ah, e aí, Aleff?

**Aleff Alves Porto:** Opa, fala Dani. Bom dia.

**Daniel Gonçalves:** Tudo certo?

**Aleff Alves Porto:** Tudo certo por aí?

**Daniel Gonçalves:** Beleza. Também muito ruim,

**Aleff Alves Porto:** Ó,

**Daniel Gonçalves:** né?

**Aleff Alves Porto:** esse fundo aí é é de verdade.

**Daniel Gonçalves:** Ah, esse é de verdade,

**Aleff Alves Porto:** Eh,

**Daniel Gonçalves:** né? Tem o Não,

**Aleff Alves Porto:** o céu tá claro ou a impressão minha?

**Daniel Gonçalves:** tá saindo para caramba.

**Aleff Alves Porto:** Ah, tá. Tá igual aqui, então. Fala, Manu.

**Daniel Gonçalves:** E aí,

**Manoel Jose De Freitas Neto:** Pô, você quer mutar? Muta o seu aí. O meu tá mutado já. Mas aí tá pegando por onde? tá pegando pelo Dá um alô aí.

**Aleff Alves Porto:** Alô. Alô.

**Manoel Jose De Freitas Neto:** É,

**Aleff Alves Porto:** Estão me ouvindo?

**Manoel Jose De Freitas Neto:** tá saindo primeiro aqui. Estamos, estamos te ouvindo.

  
  

### **00:06:03**

  

**Aleff Alves Porto:** Beleza.

**Manoel Jose De Freitas Neto:** Bom, eh,

**Aleff Alves Porto:** Nó tá bem baixo, viu, Dani? Pera aí, deixa eu ver se o aumento aí. Pode falar agora.

**Manoel Jose De Freitas Neto:** pegando tá pegando,

**Aleff Alves Porto:** Boa. Eu aumentei que acho que ficou bom.

**Manoel Jose De Freitas Neto:** bom. Eh, eu acho que de planning, eu tava até trocando uma ideia com maninho ali antes da gente vir para cá. Eh, aqui eu eu acho que a gente poderia trabalhar, né? Deixa eu compartilhar pela aqui. Eu acho que a gente já fez uma algumas rodadas de melhorias do Harners. né? Tipo, até o Manu fez uma, trabalhou bastante semana com com Harness aí também. Eh, e assim, acho que como é um produto vivo, né, tipo, a galera tá usando e vai continuar usando, eh, a gente sempre vai ter uma sustentação para fazer dele, né? Tipo, feedbacks, dependendo do cenário ali, pode ser que esteja atendendo ou não algum time e tal.

  
  

### **00:07:21**

  

**Manoel Jose De Freitas Neto:** Eh, só que eu acho que a gente já atingiu uma certa maturidade do Harness que não acho que a gente talvez devesse ficar num foco tão exclusivo dele assim. Eh, aí assim, eu não sei se a gente ainda tem algumas atividades ali, até esqueci de olhar isso no nosso board, que já estavam planejadas.

**Aleff Alves Porto:** Всё.

**Manoel Jose De Freitas Neto:** Eh, essas duas eu fecho hoje, velho. É só o essas essas essa que tá em duen aí é para eu terminar de portar o o Evalu, aquele que tá em tudo, eu vou ver se eu não se precisa mexer depois que eu portei. Provavelmente não. Aí eu vou cancelar, eu vou resolver ela, mas é só hoje. Eu hoje eu termino essas duas. Uhum.

**Aleff Alves Porto:** Boa. É, da minha parte quer falar,

**Manoel Jose De Freitas Neto:** E pode falar,

**Aleff Alves Porto:** Dan falar. Ah, tá.

**Manoel Jose De Freitas Neto:** não pode falar.

  
  

### **00:08:30**

  

**Aleff Alves Porto:** Da minha parte, o que falta é eu ajustar agora o fluxo de tesque, reduzir ali o contexto também, o do plan já foi, e a gente mudar o fluxo ali. É um meio que até um feedback que o Manu deu do tesk, só executar a tesque mesmo. Hoje quando o cara chama o barra tesc, ele gera um mini spec ali dentro do fluxo. Então a ideia é remover isso. O cara chamou barratesc e ele passou um link de tarefa, ele vai o a gente tem o builder e o review. O review vai pegar os aceites lá da tarefa. Então já vai reduzir um escopo de mini spec. E se ele passou tipo três texto livre, então basicamente eh a gente vai só executar e abrir o PR. E aí acho que vai ganhar velocidade, talvez uma uma dinâmica maior ali nesse nesse fluxo. E aí eu já tô ajustando agora que eu vi que o Manu, tipo, agora a gente não é comando mais, né?

  
  

### **00:09:32**

  

**Aleff Alves Porto:** A gente chama chama o comando e tem skills. Eu acho que isso aí também vai ganhar mais velocidade, já vai ficar na memória ali. Então é isso aí. E a partir depois disso aí tem outra tarefa que seria, por exemplo, quando vai lá e faz chama tudo e quebrar meio que reiniciar a sessão ali no meio, tipo, sei lá, rodar um barra clear, instruir isso, achar alguma maneira para para esse contexto não ficar acumulado, muito acumulado. E no mais, é isso aí. Depois eu acho que tinha uma tarefa só para rodar os backtests de novo. Ah,

**Manoel Jose De Freitas Neto:** É isso aí. Sei que você tá falando baixo daquelas ondas lá que a gente tinha planejado.

**Aleff Alves Porto:** isso

**Manoel Jose De Freitas Neto:** Entendi. Pô, posso dar uma sugestão? Eh, você não quer que eu eu você não quer que eu pegue esse restante do trabalho não? Ó, e aí você foca lá no que?

  
  

### **00:10:34**

  

**Aleff Alves Porto:** pode, pode, pode ser também. Tô comigo tranquilo.

**Manoel Jose De Freitas Neto:** Porque o em seguindo aquela linha lá da gente pô o Aleffpara trampar trampar no TI, a gente já tem ali os os PRs mergeados no ti para conversar com o zelador e tem o zelador, né? O zelador ele precisa ser testado lá também. Aí o que é que que é que eu acho que vale mais a pena? Seria a você, El já tomar essa iniciativa de ler, ler aqueles PRs lá que eu te mandei,

**Aleff Alves Porto:** Beleza.

**Manoel Jose De Freitas Neto:** que eu já mandei para eles p a documentação e realmente fazer esse teste. Uhum. Que aí já deixa o ANF tomando conta do Ti, sabe? Pô, que que você acha, ANF?

**Aleff Alves Porto:** Concordo.

**Manoel Jose De Freitas Neto:** Você tinha me falado meio cansado já de evoluir o Harness aí também.

**Aleff Alves Porto:** Verdade. Não, mas concordo.

  
  

### **00:11:37**

  

**Aleff Alves Porto:** Acho que vai ser legal ali pegar o X já. Tranquilo.

**Manoel Jose De Freitas Neto:** B aí desses pontos, né? Esse aqui é uma visão de praia do ciclo de desenvolvimento de produto. Tipo, eu já mostrei isso aqui para vocês, né? Eh, acho que eu só mudei um pouco. Eu tenho essa interface building aqui, dependendo do cenário do customing. Eh,

**Aleff Alves Porto:** M.

**Manoel Jose De Freitas Neto:** e assim, eh, de alguma forma para Q4, né, não é nem para essa semana, foi a gente perseguir esse essa visão aí, né, tipo de uma forma agênica. Eu acho que igual o Manu tá trabalhando esses dias no o Harness para funcionar com Codex, Open Henis, eh, e ah, uma vez que a gente coloca esse development loop online, né, sem depender necessariamente de um uma máquina local, eh, a gente começa a pensar numa possibilidade de um de um loop mesmo, né? Tipo, eh, o time de produto ali, eles estão trabalhando nesses products aqui, signos, que é pegar dado ali do mixpen do Dog, o o Zelador já pega dados do data Dog ali também, né, para pegar eh sugerir melhorias e afins.

  
  

### **00:13:01**

  

**Manoel Jose De Freitas Neto:** E aí o nosso harness, ele também começa a poder participar desse loop também, né? Tipo a partir de um sinal do produto, pena, de dog, qualquer coisa aqui, ele volta pra esteira do discovery ou do kinition, dependendo do quefi, e vai trabalhando, né? E pro nosso caso, quando chegar no development clop, se é harness, se é zelador, se é tipo, não importa muito. Eh, até tem uma leitura de que o zelador ele é parte do Harness Credits, tipo, acho que eventualmente até os PRs do Harne, do zelador, ele deveria tá no bolo de Harley, sabe? Uhum. Uma visão ali. Eh, e aí, né, tipo, tendo essa visão. E aí, por isso que eu acho legal você trabalhar nesse ponto. que aí tipo o o próximo desafio nosso é após o development loop a gente entregar um artefato ali no ambiente debil coerente,

**Aleff Alves Porto:** Угу.

**Manoel Jose De Freitas Neto:** né, que é ter o a revisão do PR, seja autônoma por pelo XI, pelo Coby Rit, pelo que for ali, ou assistida por humano, mas tendo esse instrumental de ferramenta ali para auxiliar ele.

  
  

### **00:14:23**

  

**Manoel Jose De Freitas Neto:** que aí, tipo, uma vez que a gente resolve esse problema do code review, aí a gente começa a trabalhar em cima desse ambiente de preview mesmo para ver tipo a que tipo de validação que a gente precisa fazer ali, vai ser humano, eh, não vai, que aí mano tinha até comentado ali mais cedo comigo, né, que é tipo o que que a gente vai precisar validar de falar um ambiente preview, tipo se a API quebrou, se o o botão tá funcionando, se sei lá, qualquer qualquer coisa ali. Uhum. para aí depois a gente começar a seguir na esteira, né, no Hyper Care, que eu acho que aqui vai ter bem mais sinergia com foundation, entendendo? Eh, e aí é isso, sabe? Tipo, eh, olhando pro roadmap Q4, para o nosso caso de downstream, tem upstam também. Carol, eh, acho que ela ainda tá chegando aqui, não acredito, mas ela vai trabalhar bem ali com a gente na questão do system e afins.

  
  

### **00:15:28**

  

**Manoel Jose De Freitas Neto:** Eh, aí em outubro é isso, né, pra gente trabalhar nessa questão da aceite técnico. Aceite técnico é um tema que eu tô usando para a gente destravar esse ambiente de pro ambiente de preview. Aí depois em novembro a gente trabalhar com a homologação, né, que a gente ia aprovar a implementação preview e em dezembro a gente trabalhar com HyperC, né, que aí eu achei que vai ter algumas coisas bem desafiadoras pra gente. E tem um último aqui que não dá tá dando para ver, mas é o delivery. delivery em si, a gente não tem muita atuação, eh, meio que entregado a a FIT Pro de ali mesmo. Mas aí ficou seguindo esse fluxo, né? Eh, queria até bater para vocês, vocês concordam. Eh, isso aqui ainda não tá batido. Eu tenho uma agenda com o Thiago essa semana e acho que for vai participar também que eles querem ver de parede.

  
  

### **00:16:26**

  

**Manoel Jose De Freitas Neto:** O que que vocês estão pensando para Q4, né, como time, como estudo, eh, que a idade do nosso time, o cap hoje que nós temos, né, o que eu tinha pensado é isso. Em outubro, esse aqui é só no downstam, né, stream tem outras frentes ali, eh, que aí eu tô batendo com a Carol e com azuki também. Eh, a gente vai ter alguma interface aqui, mas é mais um time de produto ali, eh, para evoluir alguns pontos. Eh, mas aqui pro nosso downstream seria isso, né? Tipo, em outubro a gente trabalhar em cima desse aceite técnico que é o approve do PR, eh, em novembro a homologação, o aprove do Turbiew, em dezembro a gente tem o rollback ali, né? E em Q1, a gente de fato tem um harness online ali que eh o trigger deixa de ser totalmente humano e a gente tem aquele loop funcional de alguma forma ali para flux os mínimos que sejam, sabe? Não é para mim todo sentido, cara.

  
  

### **00:17:35**

  

**Manoel Jose De Freitas Neto:** Como é que vocês veem? Está mutada.

**Aleff Alves Porto:** Ah, entendi. Acho que faz sentido também minha visão aqui.

**Manoel Jose De Freitas Neto:** Boa. Aí eu queria só ver, Manu, se essa semana eh não sei se a gente tem esse desenho também, né? Да. filmar. Mas o quando você tava de férias aquela semana, o Rodrigo e a Ju, a Júlia, eles você ouviu o plano de callback dentro do Harness? Como é que a gente coloca esse cara? Eh, só que eu não sei se a gente tem uma ideia já de como incorporar isso, né? Pô, cara, eu tenho a gente eu posso criar um plugin novo ali para trabalhar nisso, mas é é que eu tava, honestamente, eu não tava priorizando, eu posso priorizar hoje, depois que eu terminar esses dois e aí eu toco em paralelo as mudanças do hard, porque são meio que dá para paralelizar mesmo, que é mais executado, né?

  
  

### **00:18:49**

  

**Manoel Jose De Freitas Neto:** É exato, porque o se o Aleffe bicho desenrol não. Se o alf ele tocar o ti, o ti lá e as mudanças ali do zelador, que é mais testar, ver se tá tudo funcionando, tem que tem que encher o saco do Aurélio. Aí eu acho que dá pra gente tipo mudar as frentes, sabe? Uhum. que aí eu consigo paralelizar muita coisa ali do do Harners. Faça esse plugin aí, faça o RNAS conversar com ele e testo. Casa também nosso objetivo de querer, eu imagino o plano de PBEC ele sendo uma dependência aqui desse poback automático. Chegar nesse ponto é o que lá vai ser um um Robback meio que manual, né? Uhum. Vai gastar. Mas aquele artefato ele pode ser utilizado por evento. Acho que nem tá pronta e é

**Aleff Alves Porto:** No caso serias tipo indicando comandos do Creditas, På

  
  

### **00:20:04**

  

**Manoel Jose De Freitas Neto:** não é é porque nesse sentido o é porque assim tem acredit uns planos uns uns planos de gemude, né, que a gente estava falando. E aí esse plano ele tem um rollback, tem um plano debeck. que é basicamente dizer, se der errado, o que é que o que é que o os o engenheiro precisa fazer. E aí tem um roback automático, que é um roback padrão, sempre vai ter, só que para cada mudança pode ser gerado um plano de rollback personalizado, sabe? E aí é isso, é isso que eles estão querendo, sabe? A ideia que eu tive era, ao invés de colocar isso no harness, na verdade quem teve, quem teve foi o o Dani, em vez de colocar isso no Harness, criar um plugin pra He. e não colocar, não encher o harness de tanta coisa.

**Aleff Alves Porto:** Entendi.

**Manoel Jose De Freitas Neto:** E aí quando for necessário abrir um PR, o harness ele vai usar esse plugin se for, se precisar assim, e aí nesse plugin vai ter tudo e aí a pessoa pode usar o pode usar só o plugin também se quiser.

  
  

### **00:21:23**

  

**Manoel Jose De Freitas Neto:** E aí não tem e aí você não tem, aí é o harness, ele não fica tão gigantesco, sabe?

**Aleff Alves Porto:** Entendi. Mas já tem tipo esse GM, ele já tem um padrão ali de do que ele do que a gente entende que deveria ter esse esse artefato, tá?

**Manoel Jose De Freitas Neto:** Já, já. Sim.

**Aleff Alves Porto:** Show.

**Manoel Jose De Freitas Neto:** Aí, olha, nesse ponto do fi da

**Aleff Alves Porto:** Угу.

**Manoel Jose De Freitas Neto:** eh eu queria que dentro do escopo seu ali a gente pudesse fazer um comparativo bem eh real ali, tipo questão de custos, vantagens, desvantagens e web eh tem a questão do custo ali da dos reviews e afins, que eu acho que a gente já tem alguns algumas hipótese de ah é melhor o chiar isso, é melhor eh o que não é suficiente para isso, tal, só pra gente já ter um um parecer técnico mesmo, eh, para eventualmente se a gente precisar, vamos finalizar essa fisando e tá tudo certo, pra gente ter uma evidência Thaago chegar na direção e aquele tem isso aqui.

  
  

### **00:22:50**

  

**Manoel Jose De Freitas Neto:** Eh, aí eu acho que se você puder colocar isso também, acho que é importante a gente tomar uma decisão, sabe?

**Aleff Alves Porto:** Não, show de bola. Entendi. Pegar a mediana, eu acho que tem algo estruturado já, né? Pelo menos o Evand postou um painel lá de de acompanhamento do do Shi. Então acho que dá para ter uma base do que o Xi gasta e e o que a gente gasta de code rabbit a gente é é meio que licença, né? Eu acho que dá para para entender, fazer um estudo legal já.

**Manoel Jose De Freitas Neto:** É, é por licença, mas pensando que a gente eventualmente vai total aquela e tem o precedente né, que acho que é 25 c de dólar por prisão, alguma coisa assim. Aí tem esse cenário também, sabe? Com Xia a gente gasta tanto review com rabit, isso vai ser até em questão de volume de apontamento que cada uma levanta.

**Aleff Alves Porto:** Ne. Yes. sentido.

  
  

### **00:24:01**

  

**Aleff Alves Porto:** Qual quanto quanto tempo, quantas revisões médias eles demoram para aprovar, né, um PR, né, também acho que nesse sentido entender isso. Então, beleza,

**Manoel Jose De Freitas Neto:** Sim.

**Aleff Alves Porto:** foi de bola.

**Manoel Jose De Freitas Neto:** Aí trabalhar nessa questão do code review, que o nosso KPI até então era primeiro adoção de IA, isso foi lá no primeiro semestre o no em T3 a é a adoção do Ras que a gente ainda tá batendo no T4 e tal, só que a métrica a ser perseguida Eh, o grande Kim nosso aqui do do quarto, ela volta agora pro pro Lin. Fez isso aí, ela volta pro L time, né, que é do a mediana, né, do PR. E conforme a gente já tem ciência, né, que depois que a gente começou a utilizar IA, isso foi ali em maio, a nossa etapa de revisão, ela tá cada vez subindo mais. Isso aqui em outubro ainda tá baixo, porque o mês começou agora.

  
  

### **00:25:23**

  

**Manoel Jose De Freitas Neto:** Eh, tudo indica também que a gente vai ter um um time alto aqui com Então, a o indicador chave pra gente bater em Q4 é claro que a gente ainda tem o a respeito que eu percebi, a gente tá batendo 45%. Só que isso aqui é muito mais lideranças. Eh, insistindo ali com pessoal, tem claro que a gente pega feedback, fazendorias filmes, mas é muito mais lideranças ali forçado. E o indicador chave pra gente perseguir em Q4 é reduzir esse B time. Que lembrando, isso aqui é uma mediana. Se a gente olhar média, isso aqui é aquilo PR do Aurélio lá de 2022, alguns ele fechou a linha bolsa. Essa cara aqui foi para cima, mas a média entrevistas ela tá em 58 horas, eh, 50 horas e a 15. Se a gente olha aqui também a abertura de review, sair, ele continua ou ele ter que sair? Teve que sair mais, mas o vê a abertura do review aí.

  
  

### **00:26:42**

  

**Manoel Jose De Freitas Neto:** Passo 36. Isso é aquele é aquela métrica lá de first first review. É o review mer review. Review merge. O review merge é assim. Ah, tá. Então, Daí é o first review. É estranho que o first review tá tá leva tanto tempo, né? Sim. É porque também essas ferramentas de X Cod, ela não tá difundida para todo mundo. É, é verdade.

**Aleff Alves Porto:** Sì.

**Manoel Jose De Freitas Neto:** Aí, tipo, mas independente da mediana ou média, onde tá o gargalo, é a etapa de gasta mais tempo. Oha média o aqui ele também eh 12 horas aí aí, tipo, é a grande meta a ser batida em P4, assim, não tem uma meta de tipo, ah, vamos reduzir isso aqui para alguma hora. Eu acho que não foi nenhum benchmark ainda para para a gente conseguir afirmar alguma coisa, mas eh eu acho legal a gente trabalhar com indicadores, sabe?

  
  

### **00:28:01**

  

**Manoel Jose De Freitas Neto:** Uhum. O que a gente quer fazer? A gente quer resolver o review. Por quê? Eh, para reduzir esse tempo pro código passar ali da revisão. Claro que é a métrica tem uma métrica maior, né? tipo, só que não é o foco de P4, sei lá, desde a concepção de uma ideia ali de produto, design até ela chegar em crédito. Eh, aí não passa só em código, né? Mas aqui é pro nosso cenário onde a gente tem o controle como é que a gente otimiza esse código para chegar em flexão depois que ele virou o código. Entendi. Esse cara aqui também tá errado, eu acho, cara. O o o tempo do primeiro comite até a abertura do PR, ele tá em minutos, 3, 4 minutos. Se a gente fosse pegar o tempo do Harness trabalhando, por exemplo, é eh, de horas.

  
  

### **00:29:03**

  

**Manoel Jose De Freitas Neto:** Exato. Estranho, né?

**Aleff Alves Porto:** Mas é do é do primeiro comite a abertura do PR.

**Manoel Jose De Freitas Neto:** Isso.

**Aleff Alves Porto:** Ah, tá.

**Manoel Jose De Freitas Neto:** Mas já que eu acho que tem algumas paradas tipo uns rebase que rola cois assim que aí zera lá dentro.

**Aleff Alves Porto:** Ah,

**Manoel Jose De Freitas Neto:** É, muito provavelmente é isso mesmo. Mas dá pra gente evoluir isso daí. Dá pra gente evoluir. Se eu deixar uma pessoa focada no tipo, a gente consegue fazer com que ele ele fique em mais lugares, né? Uhum. Tá aí tua missão.

**Aleff Alves Porto:** Boa. Começar a entrar dentro do do mundo do X ali. Beleza.

**Manoel Jose De Freitas Neto:** Boa. Aí não é foco de P4. quatro, né? Mas tem outras que a gente pode eventualmente percebindo.

  
  

### **00:30:04**

  

**Manoel Jose De Freitas Neto:** Eh, prework rate aqui, que é aquela operação que a gente fez ali também nacul. Uhum. Eh, eventualmente esse cara aqui a gente precisa olhar para ele para garantir que a gente não tá refazendo o mesmo código várias vezes. Sim. A gente até tá num patamar saudável aqui, me outro também que é o change fail rate. É incrivelmente baixo, mas é porque eu acho que a gente não reporta muito bem se FR ali raramente os PR são do tipo Hervert. Quando a gente vai corrigir um um B problema, né? Não sei, mas é isso. Acho que T4 a gente olhar pro pro L time.

**Aleff Alves Porto:** Show, show de bola. Che Rabbit deu um, deu uns créditos pra gente.

**Manoel Jose De Freitas Neto:** Pois é. Eh, vamos ver o que que eles vão querer em troca, né? Porque ninguém dá 1.000 aí, tipo, beleza?

  
  

### **00:31:17**

  

**Manoel Jose De Freitas Neto:** É verdade.

**Aleff Alves Porto:** Mas, mas aquilo ali é é tipo excedente pra gente gastar após o rate limit? Eu não entendi.

**Manoel Jose De Freitas Neto:** Eles ainda não falaram, né? Mas ali tem um negócio de code, Code Rapturity. Você viu? Deve ser alguma coisa de segurança,

**Aleff Alves Porto:** Ah, deve ser alguma feature nova que eles estão dando crédito pra gente testar. Entendi.

**Manoel Jose De Freitas Neto:** provavelmente.

**Aleff Alves Porto:** Ah, ó.

**Manoel Jose De Freitas Neto:** Evandroque vai empurrar coisa pra gente?

**Aleff Alves Porto:** Nós nós somos as cobaias que vão testar.

**Manoel Jose De Freitas Neto:** Eh, aí um outro ponto, eh, eu eu acho que a gente tá com uma semana até cheia já, né? Mas é porque a gente tem uma aquela agenda nas cada 15 dias, né, que é para demonstrar o Har para Polytec e tal. Eh, eu penso se a gente conseguiria trazer alguém para falar do uso do Harness local ali, sabe?

  
  

### **00:32:26**

  

**Manoel Jose De Freitas Neto:** Eh, eu tô pensando no botão de comunication que ele usa bem. Ele já apresentou para pra Evandro,eu acho, agenda, cara, aquela que vocês viram, né, do CL with me. Ali eu acho que foi para alto. Não foi alto? Acho que foi, mas independente. Eu penso, eu não sei se ficaria repetitivo porque aquela agenda eu acho que ela é grande também, né? E uma outra possibilidade seria a gente demonstrar os comandos stream ali, sabe? Eh, e como era novidade Acho que é legal demonstrar também na prática como que usa, por e tal. Só que aí, nesse caso, eu não sei se a gente vai ter pessoas de outros times usando aí. Vocês que que vocês acham ou se fica caso fosse a gente apresentar se muito apertado. Não, acho que estaria, acho que seria legal trazer alguém. Se a gente conseguir seria máximo,

  
  

### **00:33:34**

  

**Aleff Alves Porto:** É verdade ainda. Eu acho que

**Manoel Jose De Freitas Neto:** senão faça aqui coisa. Fala aí, fala aí.

**Aleff Alves Porto:** a de alto ali, eu sei que quem usa bastante é o Evandroe o e o Vini. Não sei se vocês conhecem. Eu posso dar um toquinho nenhum dos dois se eles animam. Tipo,

**Manoel Jose De Freitas Neto:** O Evandro,se puder dar um toque, eu acho que acho que ele tá aqui também. Eu vou ver se ele tem disponibilidade para falar. Eh, mas se puder pingar ele também, que eu acho que o Vin, que eu acho que eu não conheço.

**Aleff Alves Porto:** é o Vini é é da equipe do Evandro.Eu acho que você conversar com ele, se ele não apresentar, o Vini poderia apresentar. O Vini já apresentou umas coisas lá em alta, ele apresenta bem legal também assim, sabe? técnico.

**Manoel Jose De Freitas Neto:** Boa, acho que é legal a gente mostrar que a última foi o Aleffque mostrou uso do R. Acho que é legal para perder outro time uma frase pessoa.

  
  

### **00:34:39**

  

**Manoel Jose De Freitas Neto:** Concordo, vejo. Depois eh, depois desse aqui, talvez seria interessante a gente mostrar o TI. Uhum. E aí eu acho que seria pra gente pra gente perseguir a média aí do do review, que se todo mundo, se a gente ensinar, pô, sei lá, duas coisas para as pessoas, eh, pô, eh, pô, e como é que, como é que aciona o Ti e como é que o TI, eh, aprende as coisas, pô, acho que nossa para caramba, as pessoas vão gostar, sim.

**Aleff Alves Porto:** Verdade.

**Manoel Jose De Freitas Neto:** É porque é mais uma coisa pra galera aprender a mexer, tipo aumentar PR, revisão de PR. Exato. Tenho que aprender a cobar aí.

**Aleff Alves Porto:** Ja.

**Manoel Jose De Freitas Neto:** Mas é isso mesmo. É bom que é bom a gente fazer depois porque agora a gente mostra aí uma pessoa usando daqui a mais daqui a 21 dias nesse caso, né? A gente mostra o TI e, provavelmente, a gente já até integrou o TI ao zelador.

  
  

### **00:36:00**

  

**Manoel Jose De Freitas Neto:** Então, pô, aí vai ser massa para caramba essa integração. Com certeza. Bom, acho que fizemos speed loginhos, mas é 30 minutinhos.

**Aleff Alves Porto:** Cleaning.

**Manoel Jose De Freitas Neto:** Mas aí,

**Aleff Alves Porto:** Vamos.

**Manoel Jose De Freitas Neto:** mas aí só para fechar, eh, o, o Alef, ele cuida do termina que você tá terminando aí, Ale, da de agora. Depois foca no ti e no zelador lá. E aí eu pego, depois que você terminar o que você fez, o que você tá fazendo agora, eu pego o restante das suas tarefas.

**Aleff Alves Porto:** Não fechou. Combinado? Já em paralelo aqui, vou dando uma analisada no X também. Vai, vai dar certo.

**Manoel Jose De Freitas Neto:** Pronto. Tá, tá bom demais. Sobre o chi, eh, e o zelador, a gente precisa ver alguma coisa para Evandro e Aurélio ou tipo o material que existe já conseguiria trabalhar? A gente virou os pais desse caras, desses caras mesmo?

  
  

### **00:37:15**

  

**Manoel Jose De Freitas Neto:** Ah, virou, né, bicho? Tipo, o ti ele já tá o Eu já peguei, a gente já fez coisa ali no ti já de mudança, né? Uhum. Aí com o Aurélio é mais a questão do de testar, ver como é que funciona ali ainda. Mas o Evandro ainda tá mexendo no TI. O, e o Aurélio ainda tá mexendo no zelador. Acho que vai, eles vão continuar mexendo, mas a gente já tá deixando a sendo os principais aunas ali, sabe?

**Aleff Alves Porto:** Entendi.

**Manoel Jose De Freitas Neto:** P. É, é mais paraa gente não sei lá, se a gente tá fazendo alguma coisa, eles vão lá e alteram ou fio ou zelador e quebra nosso nossa estratégia aqui. Mas como eles estão no canal, eles estão sempre participando para também, então acho que não vai ser muito bom. É, não, também acho que não. Vai ser, vai ser tranquilo.

  
  

### **00:38:25**

  

**Aleff Alves Porto:** Boa. O caso, ô, ô, mano, quando você fala testar o zelador, seria o fluxo do zelador a partir do X ou

**Manoel Jose De Freitas Neto:** Uhum.

**Aleff Alves Porto:** inversamente?

**Manoel Jose De Freitas Neto:** Não seria pegar um PR e testar com e testar o TI chamando zelador. Só que eu preciso,

**Aleff Alves Porto:** Sì.

**Manoel Jose De Freitas Neto:** a gente precisa ver com o Aurélio que ele falou lá que tem um uma maneira de testar o zelador só em stage, apontando direto pr pra tag lá que ele fez. M. Mas o X chamando para alto fim que você falou. Uhum. Exato.

**Aleff Alves Porto:** Entendi. Tipo, a gente a gente Ah, eu vou ler os perros lá. Aí depois eu te pergunto mais propriedade.

**Manoel Jose De Freitas Neto:** Beleza. Mas é é basicamente isso mesmo, sabe? É, é só entender como é que sobe o zelador lá pr pra stage e se precisa meiar e se precisa mear o o coisa, precisa mejar os PRs.

  
  

### **00:39:36**

  

**Manoel Jose De Freitas Neto:** Se não entender como é que não mejeando os PRs sobe o sobe os teste zelador, sabe?

**Aleff Alves Porto:** Ah, arquitetura é meio que tipo assim, o o chip coloca a tag no PR.

**Manoel Jose De Freitas Neto:** E o zelador vai lá e e corrige.

**Aleff Alves Porto:** Show, tá? Aí, tipo assim, aí tem esse fluxo contínuo, aí ele remove a tag depois que tá

**Manoel Jose De Freitas Neto:** Os dois se a partir disso que os dois se conversam. Oi, o zalador chama o ti de novo e aí ele faz o review de novo e aí a partir disso os dois vão se conversando.

**Aleff Alves Porto:** bacana. Beleza.

**Manoel Jose De Freitas Neto:** Aí, ó, caso depois que você começar a ler sobre ler os PR, ler essas coisas, se quiser invocar uma agenda de refine pra gente trocar uma ideia,

**Aleff Alves Porto:** Beleza.

**Manoel Jose De Freitas Neto:** é, dá uma dá um honor também para falar, a gente ama.

**Aleff Alves Porto:** Tá. Eu acho, eu acho que é viável mesmo a gente pelo menos pôr o o Aurélio Evandro, só para falar um pouquinho do Chido do Zelador ali pra gente.

  
  

### **00:40:57**

  

**Manoel Jose De Freitas Neto:** Uhum. É porque aqu já estão com com as docs lá tudo certinha, sabe? Como é que é o como é que é o fluxo deles? Ah, de de ambos os de ambos os dois. É, de ambos, né? E aí é mais saber como testa. O TI ele já tá em produdas do TI. Aí tem que subir as mudanças do zalador.

**Aleff Alves Porto:** Show de bola. Deixa com nós.

**Manoel Jose De Freitas Neto:** Acho que é isso. Então então fechou. Ganhamos aí 20 minutos. Ah, mas não tem não tem card para esse negócio do tiro isolador, velho. É, é bom. Será que vale? Deixa eu ver como é que está gênico. Ah, várias, mas eu eu posso criar aqui esse porque já tem coisa aí feita na mulesta, né?

  
  

### **00:42:15**

  

**Manoel Jose De Freitas Neto:** Ah, deixa eu eu fala aí, fala aí. Esse époco aqui, eh, tem um card aberto que vai lá e faz. A gente vai encerrar esse essa história.

**Aleff Alves Porto:** Vai lá e faz. Cadê?

**Manoel Jose De Freitas Neto:** Qual é?

**Aleff Alves Porto:** Ahã.

**Manoel Jose De Freitas Neto:** End point status de upload. Não, sobe aí, sobe aí, sobe aí. É o Ah, o comando execução autônom. Entendi. É, essa época já terminou. Não tem um car

**Aleff Alves Porto:** É, eu não tô lembrando essa aí não.

**Manoel Jose De Freitas Neto:** aberto

**Aleff Alves Porto:** Vamos ver. Hum.

**Manoel Jose De Freitas Neto:** de plataforma de documentos.

**Aleff Alves Porto:** Que viagem é essa?

**Manoel Jose De Freitas Neto:** que é nosso.

**Aleff Alves Porto:** Ah, tá.

**Manoel Jose De Freitas Neto:** Val.

**Aleff Alves Porto:** Não, não. Acho que isso aí era tipo, isso é tipo do evil do evil do Harness.

  
  

### **00:43:26**

  

**Aleff Alves Porto:** Aí meio que ele criou uma tarefa para ele testar, sabe? Na na hora que eu tava rodando os back tests, aí ele tava olhando essa tarefa aí. Então pode fechar isso aí. fechar

**Manoel Jose De Freitas Neto:** Ah, a gente concluir esse carro. Eu acho que a gente pode criar um eco sobre o xador. Uhum. Zero. Acho que ela acaba também, né?

**Aleff Alves Porto:** Sim.

**Manoel Jose De Freitas Neto:** Vê essas melhorias aí no Esse aqui acho que tá um um coisa. Ah, tá. Não, eu eu eu fecho. É bom fechar. Eu fecho todas essas daí. Ah, tá. que isso daí é tipo essa essa daí são aquelas melhorias mesmo que a gente já tava fazendo. Aí a gente vai é são as coisas que tá faltando mesmo de fazer.

  
  

### **00:44:43**

  

**Manoel Jose De Freitas Neto:** Uhum. Aí eu vou fechar e aí eu fecho esse. Tem um outro ali de que eu acho que esse aí é centralizar por eu acho que já pode fechar essa época também. Já tá tudo centralizado em andamento que levou alguém. Ah, não. Então esse daí falta falta terminar mesmo. Tô terminando, fazendo o baby fit do PR agora. Isso permitir funcionar acho que é tem a ver com o ambiente perdeu, né? Ah, já tá fechado, né? Já tinha só uma história nesse aí. SP

**Aleff Alves Porto:** garantir avaliar a ferramenta de garantia pós aprovação de PR. Ah, eu acho que foi uma spike que a gente criou para entender, fui eu que eu toquei ela para entender como que o mercado tá usando aí ferramentas de de que agênicas. Aí eu acho que eu criei um uma página no Confluence, não sei se eu comentei aí, mas tá fechado já.

  
  

### **00:45:59**

  

**Aleff Alves Porto:** Eu acho que acho que

**Manoel Jose De Freitas Neto:** Va,

**Aleff Alves Porto:** vou

**Manoel Jose De Freitas Neto:** deixa essa daí, ó, que que tem um link aí, ó. Cadê? Baixa aí. Aí constante. Ah, boa.

**Aleff Alves Porto:** é do pro quer ver

**Manoel Jose De Freitas Neto:** Deve est no SP aqui.

**Aleff Alves Porto:** aí, ó. Isso aí.

**Manoel Jose De Freitas Neto:** Mas acho que isso aqui talvez envelheceu, né? Você vai usar

**Aleff Alves Porto:** É, não foi meio que um estudo ali de algumas coisas. Eu acho que quando a gente voltar para até no ponto ali do previewer, que que a gente quer usar de de agentes, a gente pode olhar e se basear por isso, né,

**Manoel Jose De Freitas Neto:** boa.

**Aleff Alves Porto:** para começar para começar um caminho ali.

**Manoel Jose De Freitas Neto:** É, eu acho que legal ser um ambiente,

**Aleff Alves Porto:** Isso

**Manoel Jose De Freitas Neto:** então como não é o foco agora do YouTube, então talvez a gente pode finalizar já

  
  

### **00:46:57**

  

**Aleff Alves Porto:** acho. Aham. Acho que pode fechar isso

**Manoel Jose De Freitas Neto:** tô de vista do que é só tinha um card,

**Aleff Alves Porto:** aí.

**Manoel Jose De Freitas Neto:** né? E o card foi esse redução de custos do R. Acho que tem algumas coisas mapeadas, então não sei se não. Eu eu vou fechar essas aí só para eu ver o o eu eu me eu vou ver, eu olho esse esse daí e vejo se a gente ainda precisa fazer e aí eu resolvo essas essas tes que deixar boa. Esse cara aqui acho que já era. Ah, cara, tô incomodado com esse rabit, gente. Tá bem. Ah, eu olho, eu vejo essa daí também se se a gente pode fechar ou não, porque já ajustar o review a gente já, já sabe, já fez isso daí, né? Eu vou só Não, mas não fecha agora não. Vou só confirmar.

  
  

### **00:48:08**

  

**Manoel Jose De Freitas Neto:** É isso aí. A gente abre o ético do do X e zelador, integração. X zador. É, mas aí pode deixar que eu abro ali quando eu quando a gente sentar ali, porque já tem muita coisa pronta, né? Já tem muita, já tem coisa, tem produção disso daí. Aí é f\*\*\*. É, vai ter que ser uma abertura de cardio retroativo. Eu vou abrir e fechar uma porrada de card.

**Aleff Alves Porto:** Ah, aí aí ajudando a gente, ó. velocidades.

**Manoel Jose De Freitas Neto:** Ai, mano, tá bom, deu bom. Beleza. Acho que é isso. Várias coisas. E dia 15, a partir do dia 15, vai ser dia 19, né? Dia 15 é na quinta-feira. Eh, ali o Mateus Castro, ele começa a participar com a gente aqui também da parte. Eh, só que ele deve ficar bem mais, devechar bem mais coisas ali de catelor, eh, mas pra gente estruturar a frente cató junto aqui com a Factory, com zelador, com Harness. Eh, mas eu acho que assim, vai ser mais uma cabeça pensante aí pra gente

**Aleff Alves Porto:** Boa

**Manoel Jose De Freitas Neto:** aumentar, né? Vai ser bom. Simora.

**Aleff Alves Porto:** bom.

**Manoel Jose De Freitas Neto:** Até

**Aleff Alves Porto:** Tem mais.

  
  

### **A transcrição foi encerrada após 00:49:52**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr