# **ð Observações**  

 jul. 20, 2026

## **core-component- tech alignment**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com)

Anexos [core-component- tech alignment](https://calendar.google.com/calendar/event?eid=OWNnNWl0ZWIxNG83ZXBsNHRwbnFlamRjdTZfMjAyNjA3MjBUMTIxNTAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1qJ_iNwHVar85Tc8YSfIrNjzPSX_igGHtW2S6QLb1Eh0/edit?usp=drive_web&tab=t.hazrlbyh6doy) 

  
  

### **Resumo**

Discussão de políticas de dados, migração para Mixpanel e otimizações técnicas para melhorias de performance e qualidade.  
  
**Definição de políticas e métricas**  
Decidiu-se migrar as métricas de negócio do DataDog para o Mixpanel. Discutiu-se estabelecer limites de negócio antes de reexecutar políticas de validação.  
  
**Otimização e correções técnicas**  
Falhas no carregamento de biometria exigem ajustes técnicos. A migração do sistema reduziu arquivos para 500KB e priorizou a correção de execuções duplicadas no fluxo web.  
  
**Estruturação e dívida técnica**  
Ajustes na estrutura de dados da LAP permitem vincular resultados de renda por participante. O uso de inteligência artificial acelerou a limpeza de pendências técnicas no backlog.

  
  

### **Próximas etapas**

  - \[O grupo\] Estruturar Política de Refluxo: Definir limites de negócio e gatilhos técnicos para a reexecução de etapas conforme a alteração de dados do cliente. Estabelecer quais informações alteradas dispararão a reexecução de políticas específicas.
  - \[O grupo\] Estruturar Métricas de Produto: Conversar com o time de dados para estruturar um sistema analítico centralizado de métricas de produto. Evitar o uso de ferramentas de observabilidade de sistema para monitorar métricas de negócio.
  - \[Marcelo Rodrigues (Marcelinho)\] Migrar Painéis: Migrar os dashboards e métricas do DataDog para o Mixpanel para melhorar a análise de funil. Utilizar os conectores de dados disponíveis para consolidar a visão do produto.
  - \[Mateus Alcova\] Investigar Falhas de Carregamento: Investigar a causa raiz das falhas intermitentes no carregamento do pacote de biometria. Analisar possíveis problemas de rede que impedem o carregamento completo do bundle.
  - \[Mateus Alcova\] Verificar Compactaçao GZIP: Validar se os arquivos de pacote estao configurados com compactaçao GZIP no servidor. Garantir que a minificaçao e a compactaçao estejam atuando corretamente para reduzir o tamanho dos arquivos.
  - \[Mateus Alcova\] Corrigir Evento de Conclusao: Ajustar a logica do widget React para evitar a chamada dupla do evento de conclusao durante mudanças de estado. Garantir que a notificaçao de encerramento da tarefa seja enviada apenas uma vez.
  - \[Mateus Alcova, Renato Filippelli\] Investigar completude: Investigar se o componente de interface também está realizando uma chamada de completude de processo duplicada.
  - \[Renato Filippelli\] Consultar origem: Consultar a origem do ID de registro de renda para confirmar se provém do recurso de pessoa.
  - \[Marcelo Rodrigues (Marcelinho)\] Resolver ativos: Solicitar suporte técnico para focar na resolução do problema identificado no repositório de ativos.

  
  

### **Detalhes**

  - **Boas-vindas e atualizações pessoais**: Marcelo Rodrigues (Marcelinho) e Renato Filippelli iniciaram a reunião compartilhando atualizações sobre as férias de Marcelo Rodrigues (Marcelinho) e a gravidez de sua esposa, discutindo brevemente a experiência. Aurelio Saraiva juntou-se à conversa posteriormente, comentando sobre um evento recente, referindo-se a ele como de curta duração, mencionando a necessidade de retomar as atividades rapidamente ([00:00:29](https://docs.google.com/document/d/1qJ_iNwHVar85Tc8YSfIrNjzPSX_igGHtW2S6QLb1Eh0/edit?ouid=108913238464406425154#heading=h.wda89yr5ymsj)).
  - **Reexecução de políticas devido a alteração de dados**: Renato Filippelli propôs discutir a reexecução de políticas de validação quando dados de clientes são alterados. Marcelo Rodrigues (Marcelinho) argumentou que, antes de definir a tecnologia ou orquestração, é necessário estabelecer limites de negócio, como o número permitido de alterações, para evitar consumo excessivo de recursos. Aurelio Saraiva sugeriu que o planejamento técnico pode ocorrer em paralelo, focando em identificar quais alterações de dados específicos, como mudança de nome, realmente exigem a reexecução de etapas como biometria, evitando processos desnecessários ([00:05:05](https://docs.google.com/document/d/1qJ_iNwHVar85Tc8YSfIrNjzPSX_igGHtW2S6QLb1Eh0/edit?ouid=108913238464406425154#heading=h.b5orb7srzztr)).
  - **Desafios na política de contrato e domínio das regras**: Renato Filippelli expressou preocupação com a complexidade e a falta de visibilidade sobre a "política de contrato", que executa diversas funções de maneira opaca. Aurelio Saraiva recomendou cautela ao exigir alterações imediatas da equipe de Motores, sugerindo separar apenas o que é inegociável, como documentoscopia e biometria, em vez de reestruturar toda a política agora, visto que ela mantém as regras da esteira antiga ([00:14:03](https://docs.google.com/document/d/1qJ_iNwHVar85Tc8YSfIrNjzPSX_igGHtW2S6QLb1Eh0/edit?ouid=108913238464406425154#heading=h.avj5jhjmiblm)).
  - **Migração de métricas de negócio para o Mixpanel**: Marcelo Rodrigues (Marcelinho) destacou a necessidade de melhorar a análise de funil e métricas de negócio, sugerindo a migração do uso de DataDog, que é focado em observabilidade de sistema e causou problemas operacionais, para o Mixpanel. Renato Filippelli apoiou a ideia, citando que a equipe de Data Product reforçou em uma reunião anterior que métricas de negócio não devem residir no DataDog, e Mateus Alcova confirmou que uma conta no Mixpanel já foi criada ([00:17:27](https://docs.google.com/document/d/1qJ_iNwHVar85Tc8YSfIrNjzPSX_igGHtW2S6QLb1Eh0/edit?ouid=108913238464406425154#heading=h.ba9jr25zki7d)).
  - **Investigação de falhas no widget de biometria**: Mateus Alcova trouxe um problema intermitente onde o widget de biometria falha ao carregar no aplicativo nativo. Marcelo Rodrigues (Marcelinho) explicou que o bundle de biometria é significativamente maior que os outros, levantando a hipótese de que variações de rede ou perdas de pacote ao nível de TCP impedem o carregamento sem lançar exceções. A equipe discute soluções como melhorias no tratamento de erro de prefetch e possíveis otimizações de compactação, enquanto investigam se o problema afeta navegadores ou apenas o aplicativo nativo ([00:21:04](https://docs.google.com/document/d/1qJ_iNwHVar85Tc8YSfIrNjzPSX_igGHtW2S6QLb1Eh0/edit?ouid=108913238464406425154#heading=h.qptsoq4lfusr)) ([00:26:55](https://docs.google.com/document/d/1qJ_iNwHVar85Tc8YSfIrNjzPSX_igGHtW2S6QLb1Eh0/edit?ouid=108913238464406425154#heading=h.9zkexq5ydkyl)).
  - **Otimização do Design System e redução de tamanho dos bundles**: Mateus Alcova relatou que a migração da Hub para o Design System resultou em uma redução significativa no tamanho dos arquivos, passando de 1MB para 500KB. Foi discutida a possibilidade de remover fontes codificadas em base64 e movê-las para uma CDN para melhorar ainda mais o tempo de carregamento ([00:29:12](https://docs.google.com/document/d/1qJ_iNwHVar85Tc8YSfIrNjzPSX_igGHtW2S6QLb1Eh0/edit?ouid=108913238464406425154#heading=h.jvzyn1xgxrhz)).
  - **Resolução de bug na execução de etapas (onComplete)**: Mateus Alcova identificou um bug onde fluxos de documentoscopia e biometria estavam se sobrepondo ou repetindo devido a chamadas duplicadas da função onComplete no React. Renato Filippelli mencionou observar erros 409 em testes, reforçando a necessidade de implementar guardrails para garantir que o step só seja completado uma vez, com a equipe definindo como prioridade resolver isso no CJ web ([00:31:01](https://docs.google.com/document/d/1qJ_iNwHVar85Tc8YSfIrNjzPSX_igGHtW2S6QLb1Eh0/edit?ouid=108913238464406425154#heading=h.k3bjnfmobtw3)).
  - **Estruturação de dados de renda na LAP**: Marcelo Rodrigues (Marcelinho) explicou que, após conversas com Moreira, estão ajustando a estrutura de dados na LAP para incluir informações de renda diretamente, em vez de depender de buscas externas complexas. A nova estrutura permitirá vincular a versão da política e o resultado da análise de renda por participante, garantindo que os dados sejam sobrescritos corretamente se a política for reexecutada ([00:35:13](https://docs.google.com/document/d/1qJ_iNwHVar85Tc8YSfIrNjzPSX_igGHtW2S6QLb1Eh0/edit?ouid=108913238464406425154#heading=h.cr8j98jckn9b)).
  - **Manutenção e pendências técnicas**: Marcelo Rodrigues (Marcelinho) informou que utilizou tokens de IA excedentes para acelerar a resolução de diversas pendências técnicas abertas, incluindo ajustes no Kong, correções de Assets, migrações para o novo padrão de Dev Experience e atualização do orquestrador, centralizando o esforço na limpeza do backlog técnico ([00:38:05](https://docs.google.com/document/d/1qJ_iNwHVar85Tc8YSfIrNjzPSX_igGHtW2S6QLb1Eh0/edit?ouid=108913238464406425154#heading=h.p30nk8njpxoi)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=y5U7eKQHs2CqY-ioCIHwDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 20, 2026

## **core-component- tech alignment - Transcrição**

### **00:00:29**

  

**Marcelo Rodrigues (Marcelinho):** E aí, bom dia.

**Renato Filippelli:** Bom dia. Deixa eu ver se meu Bom, tá me ouvindo bem, né?

**Marcelo Rodrigues (Marcelinho):** Tô indo.

**Renato Filippelli:** Deixa eu só desenrolar o fone aqui, só um

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renato Filippelli:** minuto. Voltei. E aí, Marcelinho, como foram as férias?

**Marcelo Rodrigues (Marcelinho):** É bom, cara. Para correr atrás das coisas aí, de ajeito das coisas aí, acompanhando minha esposa lá, as consultas aí, mais consultas.

**Renato Filippelli:** Muito bom.

**Marcelo Rodrigues (Marcelinho):** Já tudo no jeito aí. Já rolou os ultraços aí. Deu

**Renato Filippelli:** Que legal.

**Marcelo Rodrigues (Marcelinho):** certo.

**Renato Filippelli:** Boa.

**Marcelo Rodrigues (Marcelinho):** Agora é só esperar o CI finalizar.

**Renato Filippelli:** Ai, engraçado.

**Marcelo Rodrigues (Marcelinho):** É, cara, os três primeiros são meio difíceis, cara. Coitado dá enjoo, né, cara? Cada uma, cada pessoa dá um jeito. Então,

**Renato Filippelli:** Uhum.

  
  

### **00:01:50**

  

**Marcelo Rodrigues (Marcelinho):** para ela foi meio pesado, muito em jogo. Ainda tá um pouquinho, né? Mas melhorou bastante. V tá no

**Renato Filippelli:** Quantos meses que que lá está?

**Marcelo Rodrigues (Marcelinho):** terceiro.

**Renato Filippelli:** É, tem um caminhãozinho ainda aí.

**Marcelo Rodrigues (Marcelinho):** Tem.

**Renato Filippelli:** Mas é isso aí, cara. Feliz por

**Marcelo Rodrigues (Marcelinho):** Ah, valeu,

**Renato Filippelli:** vocês.

**Marcelo Rodrigues (Marcelinho):** mano.

**Renato Filippelli:** Deixa eu ver se o pessoal aceitou.

**Marcelo Rodrigues (Marcelinho):** Semana 13

**Renato Filippelli:** Semana é por semana,

**Marcelo Rodrigues (Marcelinho):** 9 é por semana. Dá um N cabeça.

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** 97 dias. Eu fiz um aplicativo aqui no no coiso, cara. Aí só com um prompt na IA mesmo, cara. Olha a página que ele criou, cara. Fiquei impressionado mesmo. Você tem aqui que eu tenho até um scrollzinho,

**Renato Filippelli:** Sim.

**Marcelo Rodrigues (Marcelinho):** cara.

  
  

### **00:02:46**

  

**Marcelo Rodrigues (Marcelinho):** Vai mostrando. E aí tem mensagem.

**Renato Filippelli:** Da hora.

**Marcelo Rodrigues (Marcelinho):** Ele colocou mensagem. Interessante, né, cara?

**Renato Filippelli:** Sì.

**Marcelo Rodrigues (Marcelinho):** Faz tempo, hein, que eu fiz isso aqui.

**Renato Filippelli:** Você fez usando o

**Marcelo Rodrigues (Marcelinho):** Imagina agora com foi o code cloud code eu nem

**Renato Filippelli:** quê?

**Marcelo Rodrigues (Marcelinho):** lembro qual foi, cara. Se foi, acho que foi o Opus inclusive que eu fiz, que não tinha nem o Fable, né,

**Renato Filippelli:** Uhum.

**Marcelo Rodrigues (Marcelinho):** ainda.

**Renato Filippelli:** Cara, o Aurélio ele não aceitou, né? Declinou. Mate também não. O Renan, ele tá nas consultas do fisioterapia dele, né?

**Marcelo Rodrigues (Marcelinho):** Ah, deve tá comemorando aí.

**Renato Filippelli:** Pois é, né?

**Marcelo Rodrigues (Marcelinho):** Caramba, que jogo, cara. Você é

**Renato Filippelli:** Eu assisti alguns momentos,

**Marcelo Rodrigues (Marcelinho):** doido.

**Renato Filippelli:** foi, aí eu fiquei feliz.

**Marcelo Rodrigues (Marcelinho):** É também, cara. Nossa, cara, p parecia MMA, cara.

  
  

### **00:03:53**

  

**Marcelo Rodrigues (Marcelinho):** Chegou uma hora que o jogo parecia MMA, cara. Caramba, tal. E aí, F?

**Aurelio Saraiva:** E aí?

**Marcelo Rodrigues (Marcelinho):** Tá falando de você agora. Tá comemorando aí.

**Aurelio Saraiva:** Ah, pera aí só um pouquinho. Pera aí.

**Marcelo Rodrigues (Marcelinho):** Угу.

**Aurelio Saraiva:** E aí, me escuta? Ah, o cabo tava enroscado, tive que tirar e desce solta.

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** E aí,

**Renato Filippelli:** E as festa aí de de

**Aurelio Saraiva:** demorando? Durou pouco tempo, foi durou 4 horas só.

**Renato Filippelli:** copa.

**Aurelio Saraiva:** Hoje já é um dia normal e ninguém mais lembra que rolou um jogo direito.

**Marcelo Rodrigues (Marcelinho):** É que nem o Sérgio fala, né? Não, vamos comemorar rápido e já voltar logo pro ficar perdido.

**Aurelio Saraiva:** É isso aí. Não dá para esperar muito tempo não. Não ficar dois dias de festa.

**Renato Filippelli:** Bo cara,

**Aurelio Saraiva:** E aí, o que que temos para hoje?

  
  

### **00:05:05**

  

**Renato Filippelli:** eu não tenho nenhuma pauta específica. A gente conversou lá do sobre, só que na quinta ou sexta, não lembro, mas não consegui evoluir nenhum tema ali. Aí não sei se você tem alguma questão da semana passada, Marcelinho, eh, que você acompanhou mais de perto, que vale a pena a gente conversar. Senão eu ia sugerir de a gente falar um pouco de que eu tô escutando bastante sobre reexecução de políticas conforme alteração de

**Marcelo Rodrigues (Marcelinho):** Hum. Isso é não,

**Renato Filippelli:** dados.

**Marcelo Rodrigues (Marcelinho):** não tenho nada passado. Poderia esse aí seria a próxima próximo tipo de refluxo, né, que a gente precisava ver, né, como estruturar.

**Renato Filippelli:** Sim. Eh, qual que é o cenário, né? Eh, bom, a gente vai possibilitar a alteração de dados da pessoa, né? E acho que nas reuniões que a gente tá tendo com, não sei se é motores ou no ou com o time todo ali, né, a gente acho que é mais com motores. Eh, eles comentaram, talvez a gente eh de fato possibilitar a edição de dados da pessoa, mas de alguma forma o orquestrador trigar isso eh com base no dado que foi alterado, né?

  
  

### **00:06:20**

  

**Renato Filippelli:** Eh, então alguma política de validação de dados,

**Marcelo Rodrigues (Marcelinho):** Isso

**Renato Filippelli:** talvez.

**Marcelo Rodrigues (Marcelinho):** é, é que assim, eu acho que faz sentido, mas eu acho que a gente tem que ter primeiro uma verificação de negócio, sabe? Eu acho que antes da gente falar, ah, como vai ser o orquestrador tal, a gente tem uma noção melhor de negócio da onde a gente quer chegar. Por quê? Eu acho que não dá para fazer refluxo indiscriminado. A pessoa altera o negócio, vai lá, roda a política de novo, altera, roda. E aí, quanto que a gente vai gastar aqui? Sabe, eu acho que a gente precisa ter claro ali no negócio limites, ó. A gente vai ter regra aqui, ó, três vezes eu permito alterar. Como que é isso? Sabe, acho que um debate mais negócio do que tecnologia, cara, para depois a gente desmembrar isso paraa tecnologia.

**Aurelio Saraiva:** Tá, mas eu acho que eu concordo, mas eu acho que o limite a gente consegue colocar depois, né? Tipo, eu acho que enquanto o negócio tá planejando aí, né, eu acho que tecnicamente já dá para planejar, entender como é que isso vai funcionar, isso independente da do limite que vai ser aplicado, sabe?

  
  

### **00:07:22**

  

**Aurelio Saraiva:** Então dá acho que dá para andar

**Marcelo Rodrigues (Marcelinho):** Sim, sim, sim.

**Aurelio Saraiva:** paralelo.

**Marcelo Rodrigues (Marcelinho):** Mas do ponto de vista de entrega pra gente ativar em produção, eu acho perigoso a gente assir assim sem limite, sabe?

**Aurelio Saraiva:** Sim,

**Marcelo Rodrigues (Marcelinho):** Acho que a gente vai ter que viver,

**Aurelio Saraiva:** sim, sim. Não

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** concordo.

**Marcelo Rodrigues (Marcelinho):** Mas é realmente acho que tem em paralelo. Dá pra gente tocar assim, acho que

**Aurelio Saraiva:** É,

**Marcelo Rodrigues (Marcelinho):** independente.

**Aurelio Saraiva:** e tem que ter clara quais são o que que o que que vai triggar novamente, sabe? O que que alterou?

**Marcelo Rodrigues (Marcelinho):** É

**Aurelio Saraiva:** Alterou o nome da pessoa. Alterou o nome da pessoa.

**Marcelo Rodrigues (Marcelinho):** exato.

**Aurelio Saraiva:** Será que eu preciso rodar reexecutar quais etapas?

**Renato Filippelli:** Так.

**Aurelio Saraiva:** Sabe, não é todas, só algumas, né? Eu não vou pedir biometria novamente se a pessoa trocou o nome dela.

  
  

### **00:07:59**

  

**Aurelio Saraiva:** Até não faz muito sentido,

**Marcelo Rodrigues (Marcelinho):** Да.

**Aurelio Saraiva:** né? Porque assim, se eu Por que que eu aí por que que a pessoa vai alterar o nome se ela já passou na biometria? Ou seja, já teve documento validado, já teve tudo validado, não tem porquê. Então, tem que ver também o que que a gente quer eh editar de eh que tipo de edição de dados a gente quer que permitir a pessoa edite, sabe?

**Marcelo Rodrigues (Marcelinho):** Угу.

**Aurelio Saraiva:** Porque algum algumas informações não fazem muito sentido, já foi passado validação. Eu pedi para editar, só queria eu queria uma aflixão com cliente que não vai resolver nada.

**Marcelo Rodrigues (Marcelinho):** Exato. É até uma possibilidade que eu vejo para até para simplificar tudo isso, de repente a gente tem uma política de refluxo, sabe? Tipo, a gente informa para essa política, ela entende ali o que que precisa fazer ali de porque assim, o que que eu acho que tem um conflito, sabe? A parte do refluxo, ela diz mais sobre qual é a regra interna das políticas do que propriamente h é um fluxo de negócio, sabe? Por exemplo, depende do que tá parametrizado dentro do da análise de crédito.

  
  

### **00:09:08**

  

**Marcelo Rodrigues (Marcelinho):** Para eu falar precisa reabrir crédito, eu preciso saber quais,

**Aurelio Saraiva:** Uhum.

**Marcelo Rodrigues (Marcelinho):** o que que eles levam em consideração análise de crédito para eu ter que executar isso de novo, né?

**Aurelio Saraiva:** Sim. Antes a gente tinha mais visibilidade disso aí. Agora a gente não tem porque agora consulta via driver, né?

**Marcelo Rodrigues (Marcelinho):** Exato,

**Aurelio Saraiva:** Antes a gente tinha saber exatamente o que que a gente mandava para

**Marcelo Rodrigues (Marcelinho):** exatamente.

**Aurelio Saraiva:** lá.

**Marcelo Rodrigues (Marcelinho):** Então, como é uma caixinha preta, será que é melhor a gente já deixar também isso lá de alguma forma num time de motores para eles identificarem e a gente rodar mais no comando? que eu acho que não é bem workflow, isso é é muito na

**Aurelio Saraiva:** Tá. É,

**Marcelo Rodrigues (Marcelinho):** regra onde que tá parametrizada e isso vai variar por produto, né,

**Aurelio Saraiva:** é. Me preocupa,

**Marcelo Rodrigues (Marcelinho):** de acordo com a regra de campura.

**Aurelio Saraiva:** me preocupa como que a gente, a saída disso aí, né? Mas eu acho que é modelagem, né?

  
  

### **00:09:54**

  

**Marcelo Rodrigues (Marcelinho):** Isso aí a saída, a gente colocando algo genérico ali, é que a treta essa, né, que eu não sei se o cri até onde o crio suporta ali, mas não, acho que acho que ele até consegue, mas da gente colocar uma algo assim como se fosse uma lista de de códigos ali pré-acordados ali para falar: "Não, isso aqui vai ter que reabrir tal coisa, alguma coisa assim". e o orquestrador comandar a partir disso, mas não ele exatamente tomar decisão, que me parece que essas regras aí são mais internas e não regra de workflow, né?

**Renato Filippelli:** Mas, por exemplo, uma alteração de dados de uma proposta em andamento,

**Aurelio Saraiva:** Sì.

**Renato Filippelli:** dados da pessoa, o quem seria o trigger do aí falando mais técnico, né? a gente chamaria, teria um step, o orquestrador publicaria um step porque identificou uma alteração de person de uma low application em andamento ou não sei, não sei se tem outra alternativa. Na

**Marcelo Rodrigues (Marcelinho):** É, eu acho que o orquestrador,

**Renato Filippelli:** verdade,

**Marcelo Rodrigues (Marcelinho):** como ele tá ali no fluxo, eu acho que ele teria que participar disso, sim.

**Renato Filippelli:** mudou o person ali,

  
  

### **00:11:01**

  

**Marcelo Rodrigues (Marcelinho):** Eh,

**Renato Filippelli:** ele de alguma forma trigar alguma coisa, uma política que possa talvez identificar o que que foi alterado e dar um resultado,

**Marcelo Rodrigues (Marcelinho):** é, até porque ele vai ter que pausar o fluxo dele,

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** falar: "Opa, pera aí, daqui desse ponto, eu não posso continuar. Eu vou ter que primeiro terminar essa treta aqui do que teve o refluxo para depois mandar essas tarefas de novo, né? Então, acho que ele vai ter que ter esse controle, né? Aí, por exemplo, a LAP escuta esse negócio, dá esse sinal pro orquestrador, o orquestrador fala: "Opa, vou precisar fazer sem refluxo". Ele vai lá, dispara, por exemplo, aí autoe lance pega esse sinal aí do que tem que fazer aí de refluxo, chama essa política. Eh, só tem que tomar cuidado com essa questão também da da latência disso, né? Tem que analisar direito aqui.

**Aurelio Saraiva:** daquele de rodar política de novo.

**Marcelo Rodrigues (Marcelinho):** Isso. rodar uma política para analisar e depois reabrir.

  
  

### **00:11:59**

  

**Marcelo Rodrigues (Marcelinho):** Mas eu acho que também é ficaria mais

**Aurelio Saraiva:** Cara, ainda é menor é menor essa latência hoje é menor do que a operação fazendo esse refluxo manualmente

**Marcelo Rodrigues (Marcelinho):** construído,

**Aurelio Saraiva:** hoje.

**Marcelo Rodrigues (Marcelinho):** só é, né?

**Aurelio Saraiva:** Então assim, eh, a gente não deveria se preocupar tanto com isso nesse momento,

**Marcelo Rodrigues (Marcelinho):** É.

**Aurelio Saraiva:** sabe? o fato do de ter um consultor, fazer o processo manualmente, entrando na telinha, apertando o botão, analisando o que tem que fazer, cara, é pior do que a latência do que a gente tá falando aqui de colocar 3 segundos a mais na na execução.

**Marcelo Rodrigues (Marcelinho):** Ah, é, tem razão, mano,

**Renato Filippelli:** Ja.

**Marcelo Rodrigues (Marcelinho):** porque eu acho que aí a gente inverteria, sabe? A gente dá controle para onde tá tendo o controle. a regra continua no crivo. Então eles, se eles alterem, alteram a política a, por exemplo, alterei e coloquei um parâmetro em crédito, eles têm a governança do lado deles de lá também colocar na política de refluxo para reabrir.

  
  

### **00:12:41**

  

**Renato Filippelli:** Eu

**Marcelo Rodrigues (Marcelinho):** Então a gente não tem nada aqui do nosso lado, a não ser que seja uma um documento novo, mas aí seria uma coisa nova, né? Que que vocês acham aí desse ponto?

**Renato Filippelli:** acho que aí funciona. Eu só não sei se o quão se pausaria o fluxo atual, ou seja, o cliente deixaria de de continuar a jornada dele até onde ele consegue, sabe? Talvez and em

**Marcelo Rodrigues (Marcelinho):** Isso é, não é, aí é modelagem. Isso eu que eu falei em parar,

**Renato Filippelli:** paralelo.

**Marcelo Rodrigues (Marcelinho):** na verdade é assim, não pode rodar política de contrato ainda, porque não faz sentido de repente, porque eu preciso reexecutar algumas coisas antes, porque teve essa pendência aqui no meio. O legal da do de no tempor aula é isso, que ele é um código, né? Então, como ele é código, é fácil fazer essas intervenções. Aí abre tudo em paralelo, aí espera acontecer tal coisa.

**Renato Filippelli:** Bom, acho que é um caminho, sim. Aí você comentou uma coisa que me chamou atenção paraa outra trad, que é o a política de contrato.

  
  

### **00:14:03**

  

**Renato Filippelli:** Eu acho que a gente precisa quebrar mais o domínio das políticas, cara. Eh, não sei o time que a gente tá hoje, se a gente conseguiria de alguma forma entender ou abrir mais esse esse ponto, sabe? Porque hoje tá parando muito ali na política de contrato, ela faz muitas coisas que a gente nem sabe que faz, porque também é executado na esteira antiga e o time de motores não tem a visão assim, como eu posso dizer, não estão não tão tão dentro do processo, né?

**Marcelo Rodrigues (Marcelinho):** О.

**Renato Filippelli:** Então, acho que a gente tá aí até uma dor que eu tô sentindo, a gente tá deixando de fato de de originar por conta dessa complicação aí de não saber de fato que tá sendo executado na política de contrato e ela ser grande, ela estar grande hoje sem um domínio claro. Ja.

**Aurelio Saraiva:** Tá, mas eu separaria É, em dois momentos Isso aí, tá? Eh, eu quebraria o que tá na polícia do contrato, aquilo que faz sentido para esse momento e que é innegociável, tá? Como por exemplo, a gente já tinha discutido ali sobre ã documentoscopia, biometria, porque tava dentro do nosso workflow, precisava separar e tudo mais, sabe?

  
  

### **00:15:18**

  

**Aurelio Saraiva:** tem muito mais coisa dentro da política de contrato. Então, eh, não vale a pena, talvez, nesse momento, a gente bater no time de motoras para quebrar isso demais, porque se eles quebram isso demais, isso também devolve pra gente aqui. A gente tem que orquestrar mais eh mais políticas, tá? tem que colocar no orquestrador, tem que modificar o orquestrador, tem uma bateria de teste novamente. Então, eh, não é não é tão tão simples. É um negócio que se brigar vai voltar pra gente, tá? Eh,

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Aurelio Saraiva:** e aí a gente tem que ver o que que faz sentido, o que não faz sentido pra gente nesse momento, tá? Eh, sobre a política tá que barrando muita gente, é a mesma política hoje em AutoEC antigo, tá? É exatamente a mesma política. Claro, eh, muito provavelmente tem uma cópia ali, né, da da é uma cópia da estrutura, mas assim, as regras são as mesmas que tem hoje ali, tá? Então não necessariamente a gente tá deixando de originar mais, né? Por causa que a política tá barrando, ela a gente tá deixando de originar mais ali porque a gente tá tomando visibilidade dado o processo que o rollout que a gente tem, mas talvez é seja um um uma otimização no no funil que não vale a

  
  

### **00:16:35**

  

**Aurelio Saraiva:** pena nesse momento, sabe?

**Marcelo Rodrigues (Marcelinho):** Já é como na política,

**Aurelio Saraiva:** Por quê? Porque a gente tá brigando,

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** a gente vai tá brigando por uma uma política de formalização que já roda hoje com uma série de regras, né? Então eu escolheria as batalhas aí, tá? Com relação aos motores, tá? Eh, eles estão comprados já que tem que quebrar, tá? Então assim, se a gente fala para, cara, tem que quebrar, tem que quebrar, mas aí é eh isso vai atrasar outras coisas também.

**Marcelo Rodrigues (Marcelinho):** É, eu acho perigoso agora nessa etapa que a gente tá que a gente tem que aumentar a originação, né? Acho que a gente tem que ir pelo caminho de analisar uma coisa assim, uma dor que eu tô tendo, tá? Eh, eu não sei, eu não tô acompanhando, conseguindo acompanhar muito as métricas. Eu tô sentindo que a gente tá meio fraco ainda nas métricas. Eu não sei se tô com essa leitura certa. Inclusive, o que que eu tava pensando?

  
  

### **00:17:27**

  

**Marcelo Rodrigues (Marcelinho):** Eu tava aqui com a IA aqui mastigando algumas coisas para estudar mixpion. Eu vi que tem até conector de mixpenion aqui. Eh, eu não sei se o evento de step creator,

**Renato Filippelli:** Ja.

**Marcelo Rodrigues (Marcelinho):** esses eventos já estão conectados lá, mas talvez a gente inserir alguns mais de back end ali e a gente começar a pilotar a regra, sair do dat dog e ir pro mixpaniel, que dá para fazer muito mais coisa ali da gente elaborar as métricas, que aí a gente vai conseguir fazer um drill down, acho que mais assertivo. Ó, o problema tá aqui nessa métrica aqui que tá dando drop, sabe? Uma visão de funil melhorada. Yeah.

**Renato Filippelli:** É, eh, não sei se você participou do do TW, não, do Alls. O time de data producto falou exatamente o que você tá comentando.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renato Filippelli:** Data Dog não deveria ter métricas de negócio.

**Marcelo Rodrigues (Marcelinho):** Isso foi por causa

**Renato Filippelli:** Mixpel foi muito por uma ferramenta,

**Marcelo Rodrigues (Marcelinho):** desse.

**Renato Filippelli:** talvez a gente precise de fato começar a conversar com o time de data para estruturar um analytic de métricas do do nosso produto, que basicamente ou vai ser eventos ali do de cáfa,

  
  

### **00:18:23**

  

**Marcelo Rodrigues (Marcelinho):** Isso

**Renato Filippelli:** pode ser segment, mixpanel, pode ser um mix, mas estaria centralizado numa solução. Exatamente que é para isso, né?

**Marcelo Rodrigues (Marcelinho):** é, não, nasceu dessa desse negócio aí mesmo. Foi da foi daí que eu pensei, tá? Inclusive, pelo que eu tinha entendido, eles até tinham sugerido usar o mixpel que é mais barato. Foi essa mensagem que eles colocaram. A licença é muito mais barata daquele data do Dog,

**Mateus Alcova:** M.

**Marcelo Rodrigues (Marcelinho):** por exemplo, que realmente o dat do Dog não é para isso, é observabilidade de sistema, né?

**Aurelio Saraiva:** Ah, não. Fora isso, né? A gente já teve incidente, a gente já teve uma pessoa abrindo BOP por causa do Data Dog.

**Marcelo Rodrigues (Marcelinho):** Coisa

**Aurelio Saraiva:** Hum.

**Mateus Alcova:** Caraca.

**Aurelio Saraiva:** Porque porque eles tinham métrica lá com os carr em cima de logs e aí acabou a corda de log e os dashboard de negócio pararam de funcar. Tipo, não, a galera e ignorou o BOP, né, na verdade, né?

  
  

### **00:19:15**

  

**Aurelio Saraiva:** O problema da pessoa que do do time construiu o met, né, em cima ali, sabe? Mas eh esse é o tipo de coisa que a gente vai enfrentar aí se usar o data do Dog, né? senão aí o time vai começar a ter que em vez de mandar evento do

**Marcelo Rodrigues (Marcelinho):** Exato.

**Aurelio Saraiva:** segment do segmento para poder gerar métrica, o time vai ter que começar a mandar custom métrica do dat dog. Seja é cara, manda certo já manda pro segment.

**Marcelo Rodrigues (Marcelinho):** É, então, e pelo que eu entendi, o mixpel ele é a ferramenta ali meio que de BI, né, que vai ali na ponta, né,

**Aurelio Saraiva:** Sim,

**Marcelo Rodrigues (Marcelinho):** esses dados que estão fluindo lá.

**Aurelio Saraiva:** ele consegue fazer os funil tudo.

**Marcelo Rodrigues (Marcelinho):** É, então tá caminhando para isso, né? Mas eu acho que vale esse ponto mesmo, Renato, pra gente conversar com eles lá, cara. Mas eu acho que tá caminhando para essa questão do mixpel e é legal que ele integra com o cloud aqui, cara. Então já dá uma mega

**Renato Filippelli:** M.

**Mateus Alcova:** Eu criei a conta lá e tem o o MCP,

  
  

### **00:20:06**

  

**Marcelo Rodrigues (Marcelinho):** ajuda.

**Mateus Alcova:** né, Marcelinho? Acho que dá

**Marcelo Rodrigues (Marcelinho):** MCP não, ele já fez análise, eu pedi lá porque assim, eu tava de férias, né? Aí eu fiquei com um monte de token, né?

**Mateus Alcova:** para

**Marcelo Rodrigues (Marcelinho):** Uma reserva de token. Aí falei, cara, abri meu IP aqui fazendo tudo que a gente precisava fazer do backlog de já tal. E aí um deles foi isso daí, faz uma análise lá, tal, ele levantou quais as, ele fez um documento lá explicando o que a gente tem de métrica no mix panel lá e o que que dá pra gente fazer. Só que aí acabou, aí tocou, fui até o limite e aí eu só preciso perguntar um finalzinho ali para agora para ver se a gente tem uma métrica de de step. Se tiver aquela métrica de step created, a gente consegue migrar aquele painel lá, Renato, que você fez. Ficou muito bom a visão lá também, viu? Па. Não deita dog.

**Renato Filippelli:** É, ali é uma forma que não é correta, não,

  
  

### **00:21:04**

  

**Marcelo Rodrigues (Marcelinho):** É, mas ajudou a gente tá aqui.

**Renato Filippelli:** mas é o que a gente tem, né? É interessante a gente colocar numa visão de fato de de métricas mesmo,

**Marcelo Rodrigues (Marcelinho):** É.

**Renato Filippelli:** de de produto. Cara, acho que é isso. Não sei, Mat, você tem algum ponto para para trazer dessa semana? algum questão que você acha que valia alinhamento

**Mateus Alcova:** É, eu acho que tá muito eh tá muito recente ainda, né, Marcelin? problema na sexta lá, o pessoal de reestruturação na parte de biometria,

**Marcelo Rodrigues (Marcelinho):** О.

**Mateus Alcova:** um problema cabuloso que o as nossas soluções de microfrontend ali, acabou que no app nativo ele é intermitente,

**Aurelio Saraiva:** Ja.

**Mateus Alcova:** às vezes ele não carrega o de biometria, às vezes carrega. Aí a gente tava numa trada, né, Marcelinho? Tá problema cabuloso, cara. Eu nem você falou uns conceitos ali que eu nem sabia que existia, cara. Então, coisas novas aí da nossa nova estrutura,

**Aurelio Saraiva:** Mas o consignado não tinha sido transportado para pro app

  
  

### **00:22:04**

  

**Mateus Alcova:** né?

**Aurelio Saraiva:** via web viw também?

**Mateus Alcova:** Ele abriu um browser, eu acho, viu, Orélio?

**Renato Filippelli:** Não,

**Mateus Alcova:** Se não me engano.

**Renato Filippelli:** ele tá dentro mesmo.

**Marcelo Rodrigues (Marcelinho):** Év

**Mateus Alcova:** Não, não, ele era CTP. Ah, tá.

**Marcelo Rodrigues (Marcelinho):** também.

**Mateus Alcova:** Hoje ele tá dentro, né?

**Renato Filippelli:** O fluxo IF é

**Mateus Alcova:** Sim. Não, verdade. Ele tinha um fluxo dentro também.

**Aurelio Saraiva:** É,

**Renato Filippelli:** dentro.

**Aurelio Saraiva:** então,

**Mateus Alcova:** IF.

**Aurelio Saraiva:** mas lá isso e lá a gente tem microf os microfon também, né? Então,

**Mateus Alcova:** Exato,

**Aurelio Saraiva:** por que que lá não tá dando

**Mateus Alcova:** né? Bom ponto,

**Aurelio Saraiva:** problema?

**Marcelo Rodrigues (Marcelinho):** É, o o ponto que chegou assim,

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** a principal investigação é a análise que foi feita ali, é que o bundle só de bemetria ele é ordem de grandeza maior que os outros bundles, né? Então, já começa daí, primeira linha de investigação.

  
  

### **00:22:47**

  

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** E aí a teoria é que tem alguma flutuação ali de rede, alguma coisa que ele não consegue carregar o bando completo e ele simplesmente deixa de lado e não lança exception. Aí o loading fica

**Aurelio Saraiva:** Uhum. Tá.

**Marcelo Rodrigues (Marcelinho):** infinito.

**Aurelio Saraiva:** A gente não consegue fazer pré-load disso aí.

**Mateus Alcova:** Conseguimos.

**Marcelo Rodrigues (Marcelinho):** Então já tem,

**Mateus Alcova:** Eh, ah, falei,

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** Marcel.

**Marcelo Rodrigues (Marcelinho):** Ah, não.

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** Desculpa. Fal, falei. Pode

**Mateus Alcova:** Não, já tem. Mas aí eu acho que o problema maior,

**Aurelio Saraiva:** Ма

**Marcelo Rodrigues (Marcelinho):** falar.

**Mateus Alcova:** eu acho que parte do do pessoal lá fazer esse pré-bando, sabe? ou saber exatamente qual é o asset del deses lá das SDKs que são, é, eu acho que é o único Serasa, né? São algumas e exter externalizar isso. E aí o problema é que o CJ web teria que fornecer, sabe?

  
  

### **00:23:36**

  

**Aurelio Saraiva:** Tá, mas assim,

**Mateus Alcova:** Eh,

**Aurelio Saraiva:** mas a o cada widget tem o seu próprio bundle, certo?

**Mateus Alcova:** sim. Isso mesmo.

**Aurelio Saraiva:** Tentar tá isolado, né? Mas assim, mas eu não poderia fazer o pré-load do bundle inteiro do de biometria?

**Mateus Alcova:** Isso.

**Aurelio Saraiva:** Por que que eu preciso separar?

**Mateus Alcova:** Eh, boa. A gente já faz um pré-bando sim, quando ele tá na tapa. anterior, a gente já caixeia isso, quer dizer, fala pro browser baixar. Eh, aparentemente mesmo assim não foi suficiente aí,

**Aurelio Saraiva:** Uhum.

**Mateus Alcova:** né, por conta desse bug aí. Mas cara, é muito recente ainda. Acho que a gente finalizou sexta à noite assim análise e a gente vai focar nessa aqui essa semana para

**Marcelo Rodrigues (Marcelinho):** Ja.

**Aurelio Saraiva:** Tá.

**Mateus Alcova:** ver qual é o problema maior.

**Aurelio Saraiva:** Tá bom. Outra outra dúvida,

**Mateus Alcova:** Mas

**Aurelio Saraiva:** eh, eh,

**Mateus Alcova:** hum,

**Aurelio Saraiva:** provavelmente deve tá certo lá já tá Netfl, né, que a gente tá usando,

  
  

### **00:24:28**

  

**Mateus Alcova:** não,

**Aurelio Saraiva:** né,

**Mateus Alcova:** a gente tá usando o cloud. Eh, desculpa, o o cloud fireworker.

**Aurelio Saraiva:** Flyw.

**Mateus Alcova:** Isso

**Aurelio Saraiva:** Tá. Eh,

**Mateus Alcova:** mesmo.

**Aurelio Saraiva:** cara, deveria tá certo já, mas faz só o double check para ver se ele tá compactando também.

**Mateus Alcova:** Tá sim. Ah, sim. O Tá, tá sim.

**Aurelio Saraiva:** Tá dev tá usando eh

**Mateus Alcova:** Ele ele compacta assim. Eh, ele Ah,

**Aurelio Saraiva:** GIP que assim uma coisa,

**Marcelo Rodrigues (Marcelinho):** Gesip no header.

**Mateus Alcova:** tá.

**Aurelio Saraiva:** uma coisa é minificação, tá?

**Mateus Alcova:** Sim, sim.

**Aurelio Saraiva:** Outra coisa é a compactação, tá?

**Mateus Alcova:** Verdade,

**Aurelio Saraiva:** Então faz só um double check. Eh, eu acho que sim, tá?

**Mateus Alcova:** verdade.

**Aurelio Saraiva:** Mas só para porque geralmente o GZIP deveria reduzir drasticamente o tamanho da da dos band, né?

**Mateus Alcova:** Nossa, verdade. Bom ponto, viu?

  
  

### **00:25:10**

  

**Mateus Alcova:** Acho que faltou o GZIP.

**Marcelo Rodrigues (Marcelinho):** Sì.

**Mateus Alcova:** Acho que ele só minifica,

**Aurelio Saraiva:** Tá? É,

**Mateus Alcova:** cara.

**Aurelio Saraiva:** é que eu eu não sei se é eh eh é que geralmente esse é do próprio servidor, tá? Então é o próprio então não sei se a gente tem que habilitar alguma configuração,

**Mateus Alcova:** Aham.

**Aurelio Saraiva:** não sei se ele tá eh configurado pro padrão, né?

**Mateus Alcova:** Hum.

**Aurelio Saraiva:** Então eu acho que só para verificar o Netflix Fly, eu acho que configurava pro padrão já, tá?

**Mateus Alcova:** É, é uma boa dar uma pesquisada mesmo, cara.

**Renato Filippelli:** Nesse momento eles não poderiam seguir para um navegador externo,

**Mateus Alcova:** Beleza.

**Renato Filippelli:** não é o ideal, mas pelo menos destravariam ele enquanto a gente em conjunto analisa a causa raiz.

**Marcelo Rodrigues (Marcelinho):** É que eu acho que não, cara, porque ia ia complicar muito. Pelo que eu entendi lá,

**Mateus Alcova:** Ja.

**Marcelo Rodrigues (Marcelinho):** eles estão alterando em top, que já existe hoje, já é um sistema de top que existe hoje lá no web com web viw, sabe?

  
  

### **00:26:04**

  

**Marcelo Rodrigues (Marcelinho):** Vai vai impactar muito o time ali de restruction para refazer tudo isso daí,

**Renato Filippelli:** Так.

**Marcelo Rodrigues (Marcelinho):** né?

**Aurelio Saraiva:** Угуm.

**Mateus Alcova:** Acabei de ver aqui.

**Marcelo Rodrigues (Marcelinho):** Sim, mas pode ver com eles, mas eu acho que vai aumentar muito, né?

**Renato Filippelli:** Meu ponto de vista seria tipo open new rind. Seria só isso, mas não tá graficamente eu não sei.

**Mateus Alcova:** Não,

**Marcelo Rodrigues (Marcelinho):** É que aí tem que a vertical,

**Mateus Alcova:** acho que tem que ser lá no app mesmo.

**Renato Filippelli:** É, passou token.

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** Tem que ser lá no app mesmo.

**Renato Filippelli:** É,

**Mateus Alcova:** Daí, Renato,

**Renato Filippelli:** é,

**Mateus Alcova:** hoje o app

**Renato Filippelli:** a minha ideia era era mais tipo de destravar eles assim,

**Mateus Alcova:** ele

**Renato Filippelli:** não é o ideal, mas pelo menos entendo que funcionaria no navegador externo, porque é hoje como tá o fortil,

**Mateus Alcova:** Uhum. Sim.

**Renato Filippelli:** sabe?

**Marcelo Rodrigues (Marcelinho):** Mas é assim, tá intermitente esse negócio, tá? Não é que resolveu, o Felipe conseguiu pegar falhas até no browser, então não é exclusivo de mobile isso aí.

  
  

### **00:26:55**

  

**Marcelo Rodrigues (Marcelinho):** eventualmente dá uma falha. Eu acho que até muito relacionado com, não sei, talvez perda de pacote, coisa assim. Assim, tem teve um PR já que tá aberto aqui que a a gente colocou ali, eu coloquei pro Cláudio ali processar, tal, aproveitando o finalzinho do Fable lá, e ele encontrou que a gente não tava fazendo um tratamento lá de do

**Mateus Alcova:** Угуm.

**Marcelo Rodrigues (Marcelinho):** préfet quando dá algum erro, né? Então esse PR já adiciona isso. Então quando tiver algum erro ele lança o erro para trás, porque senão a Chrome se simplesmente para de rodar silenciosamente. Então essa é uma melhoria. Só que isso aí não resolveu tudo. Eu não se difícil falar se melhorou ou não, porque é difícil comparar um com o outro, né? Eu não consegui ainda, mas enfim. Aí também abrimos um outro ambiente aqui, aproveitei também os tokens lá de ainda de sexta e eu queria um ambiente que teoricamente dá pra gente reproduzir local. Ele faz umas configurações lá muito doidas lá que cria essa estabilidade e tenta reproduzir local em web.

  
  

### **00:27:56**

  

**Marcelo Rodrigues (Marcelinho):** Então a gente vai trabalhar em cima disso,

**Aurelio Saraiva:** Tá,

**Renato Filippelli:** Так.

**Aurelio Saraiva:** o Chrome ali tem a opção,

**Mateus Alcova:** B

**Marcelo Rodrigues (Marcelinho):** tá?

**Aurelio Saraiva:** tá, de você baixar a conexão de rede ali para simular,

**Marcelo Rodrigues (Marcelinho):** Então a gente tentou fazer isso,

**Aurelio Saraiva:** tá?

**Marcelo Rodrigues (Marcelinho):** só que lá ele simula só trle. Então, por exemplo, lá 3G,

**Mateus Alcova:** Eh,

**Marcelo Rodrigues (Marcelinho):** mas eu acho que ele não coloca perda de pacote, é mais nível TCP, sabe?

**Aurelio Saraiva:** Ah,

**Marcelo Rodrigues (Marcelinho):** Isso aí é algum problema nível TCP mesmo pelo que foi levantado ali com hipótese mais baixo

**Mateus Alcova:** é surreal, cara. Que isso? Aham.

**Marcelo Rodrigues (Marcelinho):** nível.

**Aurelio Saraiva:** é escreve uma lipa de HTTP.

**Mateus Alcova:** HTP TR já tem a dois aí, três

**Marcelo Rodrigues (Marcelinho):** Não, mas a teoria que tem isso também.

**Mateus Alcova:** já.

**Marcelo Rodrigues (Marcelinho):** Tem variação. Se ele tiver usando HTTP um tem uma limitação, dois é outra.

**Mateus Alcova:** Nossa, cara,

  
  

### **00:28:36**

  

**Marcelo Rodrigues (Marcelinho):** Tem uma uma coisinha assim.

**Mateus Alcova:** aí varia do browser que ele tá ali também, né?

**Marcelo Rodrigues (Marcelinho):** É, também varia.

**Mateus Alcova:** Quer dizer, da o se bem que ele vai tá na web viw, né? E a versão da web viw,

**Aurelio Saraiva:** Eh,

**Mateus Alcova:** né?

**Aurelio Saraiva:** dá já volto, tá? Você t entrar no cor rapidinho aqui.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Mateus Alcova:** Para lá lá.

**Marcelo Rodrigues (Marcelinho):** Beleza. É frontend não tem Docker, né, cara? Aí cada um tem uma versão,

**Mateus Alcova:** É sim,

**Marcelo Rodrigues (Marcelinho):** cara. Essa é a dor, né?

**Mateus Alcova:** verdade. Isso é um bom ponto mesmo. A gente deveria codar no Code Space do GitHub. É aquele

**Marcelo Rodrigues (Marcelinho):** Ah, no futuro talvez seja só tudo máquina virtual ali, todo mundo volta com a mesma versão de browser.

**Mateus Alcova:** É,

**Marcelo Rodrigues (Marcelinho):** Já

**Mateus Alcova:** cara, nos projetos pessoais eu tô usando muito Code Space, cara. Acredita?

  
  

### **00:29:12**

  

**Marcelo Rodrigues (Marcelinho):** era.

**Mateus Alcova:** no GitHub mesmo é muito legal porque é Windows eu e usando IA, cara, sei lá, instalar um monte de plugin aí, sei lá como funciona, eu uso o Code Space.

**Marcelo Rodrigues (Marcelinho):** É bom isol,

**Mateus Alcova:** Eh,

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** cara, mas aí eu acho que é mais isso aqui no lado do frontend. Deixa eu ver se tem mais alguma coisa. Eu a gente conseguiu lá migrar a hubo pro Design System e teve uma diminuição assim muito grande, cara, de um, o a hub tinha um MB também, viu, Marcelinho? Saiu para 500 MB agora,

**Marcelo Rodrigues (Marcelinho):** Caramba.

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** Caramba.

**Renato Filippelli:** Opa,

**Mateus Alcova:** E eh,

**Marcelo Rodrigues (Marcelinho):** Vai car mais rápido, hein, cara.

**Mateus Alcova:** desculpa, desculpa,

**Renato Filippelli:** um MB para quê?

**Mateus Alcova:** desculpa. 500 KB MB f 500 MB. Caraca, demorar um anoxar.

**Marcelo Rodrigues (Marcelinho):** Acho que piorou um pouquinho.

**Renato Filippelli:** Sou vereado.

**Mateus Alcova:** Desculpa, fui emocionado.

  
  

### **00:29:57**

  

**Marcelo Rodrigues (Marcelinho):** Eu

**Mateus Alcova:** Eh, eh, 500 KB e os KB aqui.

**Marcelo Rodrigues (Marcelinho):** nem percebi.

**Mateus Alcova:** E aí eu acho que tende a melhorar ainda mais, porque o pessoal do Design System lá, as fontes, eh, acabaram sendo base 64, cara, dentro do dentro do build. Aí base 64, cara, enche muito assim o arquivo de texto. Não não pode ser isso. E a gente já tem uma CDN com assets, sabe? do das fontes, né? Um arquivo bruto mesmo. Eh, aí aí se trocar para assim,

**Marcelo Rodrigues (Marcelinho):** Olha,

**Mateus Alcova:** sabe? Se trocar para CDN, né? Eh, eu tô pensando em fazer essa PR lá lá dentro, sabe? Mas tá tá legal.

**Marcelo Rodrigues (Marcelinho):** boa. É, deixa esse card na manga aí, cara, pra quando a gente fizer um dridal, vamos tentar assim, muito importante a gente operar agora na na miseralidade aqui de foco de atividade,

**Mateus Alcova:** Sim. Eh,

**Marcelo Rodrigues (Marcelinho):** porque a gente precisa escalar enormemente agora o que que realmente vai mover o ponteiro.

  
  

### **00:31:01**

  

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** Então, a gente precisa olhar, estruturar muito bem métricas. Eu acho que o primeiro ponto,

**Mateus Alcova:** Uhum.

**Marcelo Rodrigues (Marcelinho):** estruturar muito bem métrico para saber onde que tá o gargalo e a gente atacar esses gargalos pra gente colocar, senão a gente não atinge o objetivo. Então é bom rastrear isso daí,

**Mateus Alcova:** Aha.

**Marcelo Rodrigues (Marcelinho):** mas é bom a gente não tocar agora. Só se a gente vê que não, realmente olha, tem drop por causa de conexões lentas. Aí a gente vai lá e

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** faz.

**Mateus Alcova:** lembrei de uma coisa que eu cadastrei uma tarefa e eu vou atacar ainda essa semana. Eh, o Ronaldo mandou um bug em proda, aí ele foi para, desculpa, ele tava em documentoscopia, foi pra biometria e voltou pra documentoscopia de novo. Eu falei: "Ué, como assim, né?" voltou. E aí tem uma relação, eu usei logs ali do controle de fluxo também no DataDadog, dava para ver que ele tava em biometria eh um dia antes, não, em documentoscopia um dia antes.

  
  

### **00:32:06**

  

**Mateus Alcova:** Aí depois ele voltou no fluxo de novo, sabe? Eh, então pode ter relação com isso, mas a causa principal foi o pessoal ele colocar o novo widget lá, né? Eh, aparentemente eles emitiram duas vezes o on complete, sabe? Eh, tipo, por uma questão de mudança de estado ali no no React mesmo.

**Renato Filippelli:** Так.

**Mateus Alcova:** Eh, como ele é uma função que você tem que chamar ela e aí é muito se tem alguma mudança de estado, ele vai chamar de novo, sabe? Então tem que eh tem que fazer essa chamada bem quando

**Renato Filippelli:** Eu

**Mateus Alcova:** realmente tem certeza ali que tá tudo certo, sabe? É, fala aí, Renato.

**Renato Filippelli:** ia comentar que me chamou atenção que você falou e eu lembrei de um ponto. Eh, eu testando aqui, eh, no navegador vira e mexe, toma 409 no complete.

**Mateus Alcova:** Isso.

**Renato Filippelli:** E aí eu não sei se isso pode estar impactando no no app,

**Mateus Alcova:** Eh,

**Renato Filippelli:** porque ali é um pouco mais sensível essa parte, sabe, de Então,

**Mateus Alcova:** Aham.

**Renato Filippelli:** talvez eh sejam, não sei, mas tá me parecendo que talvez o, como vocês comentaram que o o app ele não tá tratando direito ali os as exceções, ele deve est se perdendo nessa nessa etapa, sabe?

  
  

### **00:33:25**

  

**Mateus Alcova:** Entendi. Eh,

**Renato Filippelli:** Não

**Mateus Alcova:** o Boa, o 409 foi um foi um guard rails mesmo que que salva a gente,

**Renato Filippelli:** sugestão.

**Mateus Alcova:** porque ele tá completando um step eh que não deveria ali, sabe? Ele já completou, então de novo alguma coisa executando de novo, sabe?

**Renato Filippelli:** Não, perfeito.

**Mateus Alcova:** E aí?

**Renato Filippelli:** Eu acho que a causa raiz que de fato que tem que atacar, né? não deveria chamar duas vezes ou quem tá chamando ter que otimizar esse

**Mateus Alcova:** Aham. Exato. E aí a tarefa foca justamente nisso, assim, a gente tentar, beleza, os idges lá,

**Renato Filippelli:** processo.

**Mateus Alcova:** o pessoal tá chamando compete duas vezes, vamos resolver aqui no CJ web, sabe? E aí a tarefa tá refinada para resolver isso, sabe? A gente vê uma forma de resolver aqui do nosso lado mesmo. Acho que foi mais isso mesmo. No lado de front end aqui,

**Renato Filippelli:** Na prática é o CJ web que deveria um complite mesmo,

**Mateus Alcova:** pessoal.

**Renato Filippelli:** né?

  
  

### **00:34:20**

  

**Renato Filippelli:** Com um success widget, certo?

**Mateus Alcova:** É, creio sim.

**Renato Filippelli:** Boa,

**Mateus Alcova:** Eu acho que sim, porque ele que,

**Renato Filippelli:** cara. Como a gente como a gente desenvolveu em paralelo,

**Mateus Alcova:** né?

**Renato Filippelli:** eu acho que pode ter a chance deles terem feito esse um complite também, sei lá. Perguntaria pro Cláudio.

**Marcelo Rodrigues (Marcelinho):** lá dentro do componente.

**Renato Filippelli:** Eh,

**Mateus Alcova:** Ah, tá. Será, cara? Não,

**Renato Filippelli:** será?

**Mateus Alcova:** é uma boa provocação,

**Renato Filippelli:** Não sei.

**Mateus Alcova:** mas vale investigar mesmo. Caraca.

**Renato Filippelli:** Boa. Ah, aí, Marcelinho, o o Moreira chegou me procurar a semana retrasada,

**Mateus Alcova:** Beleza.

**Renato Filippelli:** aí ele começou a lançar umas paradas de encame lá na Lap. Eu eu não acompanhei a trad, cara.

**Marcelo Rodrigues (Marcelinho):** Ah, sim,

**Renato Filippelli:** Eu vi que você puxou uma discussion ou e a gente teve

**Marcelo Rodrigues (Marcelinho):** sim.

**Renato Filippelli:** um um

**Marcelo Rodrigues (Marcelinho):** Sim,

**Renato Filippelli:** resultado

  
  

### **00:35:13**

  

**Marcelo Rodrigues (Marcelinho):** te o resultado já tá até me enviado lá. Eh,

**Renato Filippelli:** boa.

**Marcelo Rodrigues (Marcelinho):** que que ele tava propondo colocar um encame no nodes, só que eu falei, cara, vai ficar meio esquisito, né? Tipo, solta assim no de particip,

**Renato Filippelli:** Aham.

**Marcelo Rodrigues (Marcelinho):** que quer dizer isso? Aí entendi com ele, ele falou que aquilo ali é para representar o resultado da política de análise de de incame lá, né? a análise de e renda,

**Renato Filippelli:** de

**Marcelo Rodrigues (Marcelinho):** análise de renda.

**Renato Filippelli:** renda.

**Marcelo Rodrigues (Marcelinho):** Eu quero saber qual renda exatamente foi considerada na política. É isso que ele precisava saber. E aí eu falei para ele que a gente já tem aquele outro, tem um análises que tem dentro da LAP e ali a gente tava colocando essas

**Renato Filippelli:** Aham.

**Marcelo Rodrigues (Marcelinho):** fotos de resultados de política. lá dentro já tem rating, já tem várias coisas de de política que a gente considera ali dentro de colocar ali. Então, aí vai, ele vai colocar a estrutura ali dentro,

  
  

### **00:36:02**

  

**Renato Filippelli:** Oh.

**Marcelo Rodrigues (Marcelinho):** acho que ele já até o PR. Eh, vai ter lá eh Incame, um nozinho Incame lá dentro e dentro de Incame vai ter uma lista, então uma lista, né, de objetos que vai ter person, person. Então ele consegue ter vários registros, um para cada participante, qual foi a versão de person escolhida e qual o incame ID que foi usado. Ele vai linkar, amarrar tudo, sabe? Aí se você roda a política de novo, ele vai lá e sobrescreve esses dados ali. Então fica mais simples também. Ele não precisa buscar nada externo também, sabe? A gente quebra aquele vínculo que tinha na esteira antiga de ficar tendo que buscar o 10, sabe? Não faz sentido como é que você vai buscar o 10 lá. Aí faz aquele negócio que no meu ponto de vista é uma gambiarra, né? Ah, bota lá o a busca por external. Eh, que no caso colocar LAAP como externo ID, né? E aí o que vier veio, aí ele faz um merge de todos os outputs, de todas as políticas.

  
  

### **00:37:09**

  

**Marcelo Rodrigues (Marcelinho):** Cara, isso me parece uma gambiarra, então a gente evita essa coisa.

**Renato Filippelli:** Essa informação não não tá em person em

**Marcelo Rodrigues (Marcelinho):** Então o incame tá em person, só que ele tem renda informada,

**Renato Filippelli:** cam.

**Marcelo Rodrigues (Marcelinho):** renda eh aferida, renda confirmada. São três tipos de renda que tem. E aí a treta que eles não sabem qual política do produto escolheu. Eles ficavam tentando adivinhar.

**Renato Filippelli:** Ah, cada um usa um.

**Marcelo Rodrigues (Marcelinho):** Cada um usa um. E aí depende da política do produto aí para tomar decisão.

**Renato Filippelli:** Tá, entendi.

**Marcelo Rodrigues (Marcelinho):** Aí foi por isso que teve essa escolha, tá?

**Renato Filippelli:** E esse ID é uma plataforma Cam ID tem alguma ou é a política

**Marcelo Rodrigues (Marcelinho):** Boa pergunta, cara.

**Renato Filippelli:** mesmo?

**Marcelo Rodrigues (Marcelinho):** Eu não lembro quem que me perguntou isso também desse encame. Cara, eu acabei perdendo da onde que veio esse encam ID, cara. Tem algum eu não sei. Eu acho que é lá dentro, se eu não me engano, é dentro do mod de person.

  
  

### **00:38:05**

  

**Marcelo Rodrigues (Marcelinho):** dentro de person. Acho que ele tem um ID lá de registro de encam que ele aponta lá dentro, eu acho.

**Renato Filippelli:** É, tem um subcurso, né? o recurso incam e provavelmente ele tem uma ID,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** mas eu vou perguntar na tradira responde para nós e a gente fica

**Marcelo Rodrigues (Marcelinho):** Boa. Por favor.

**Renato Filippelli:** sabendo.

**Marcelo Rodrigues (Marcelinho):** Eh, eu esqueci, cara, que bombou tanto assunto, cara. E ainda mais que eu comecei a explorar,

**Renato Filippelli:** Ah.

**Marcelo Rodrigues (Marcelinho):** sabe que todos aqueles problemas que a gente tem aberto, eu já mandei aí a resolver, tá? que eu tava com uns token sobrando. Então, sabe aquele negócio de, ah, tem que reapontar o Kong,

**Renato Filippelli:** Угуm.

**Marcelo Rodrigues (Marcelinho):** aliás, nossas são vários. Tem o Kong, aquela treta do Kong que o Zanon falou que vai subir. Tem um problema que ele já levantou aqui em Asset. Aí a já fez uma análise dos nossos repositórios, ele encontrou um problema em asset.

  
  

### **00:38:55**

  

**Marcelo Rodrigues (Marcelinho):** Já tá aberto um PR aqui. Eu vou pedir uma ajuda pro Quido lá para ver se ele consegue focar nisso. Tenho outra treta que é aquela do que o Aurel ativou o Dev Experience, sabe? Para usar o Dev experience, o C do Dev Experience e não usar o próprio. Esse aí também abriu um monte de PR também. A já abriu um monte de PR aqui também para resolver,

**Renato Filippelli:** А

**Marcelo Rodrigues (Marcelinho):** para migrar os que não tavam. Orquestrador, tem alguns outros que não tavam, tá? E que mais? Deixa eu ver essa falha de biometria que a gente vai ver e um que tá em paralelo aqui que eu tô rodando, que é a questão do da do documentar os esses campos aí que tem na Lua Application para tomar um direcionamento melhor, tá? Tá isso aí que eu tô olhando, tá? E

**Renato Filippelli:** Boa.

**Marcelo Rodrigues (Marcelinho):** assunto.

**Renato Filippelli:** Fechou. É isso. Temos daqui a pouco.

**Marcelo Rodrigues (Marcelinho):** Fechou.

**Mateus Alcova:** É isso.

**Renato Filippelli:** Boa, pessoal. Boa semana para nós.

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Mateus Alcova:** Boa,

**Marcelo Rodrigues (Marcelinho):** pessoal.

**Mateus Alcova:** boa semana, pessoal.

**Renato Filippelli:** Falou. M.

**Mateus Alcova:** Valeu,

  
  

### **A transcrição foi encerrada após 00:40:01**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr