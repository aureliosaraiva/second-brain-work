# **ð Observações**  

 jul. 7, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA3MDdUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?usp=drive_web&tab=t.2hjs9zyetsxh) 

  
  

### **Resumo**

Reunião abordou padronização de logs, estratégias de implementação de widgets e alinhamento sobre avaliações de desempenho.  
  
**Monitoramento e Estratégia**  
Discussões sobre padronização de logs indicaram que o rastreamento atual via Segment e backend é suficiente. A equipe optou por implementações diretas de widgets devido ao baixo volume de tráfego.  
  
**Gerenciamento de Dependências**  
Decidiu-se aguardar a estabilização de mudanças no backoffice para evitar retrabalho. O acesso a métricas de negócio será centralizado via dashboards de referência.  
  
**Processos e Avaliações**  
A estratégia de rollout foi definida com liberação total de tráfego. Avaliações de desempenho e metas individuais foram destacadas como prioridade imediata para o ciclo vigente.

  
  

### **Próximas etapas**

  - \[Gustavo Akira Uekita\] Ajustar logs: Conversar com C sobre a falta de padronizacao de logs nos widgets.
  - \[Gustavo Akira Uekita\] Acesso Mixpanel: Conversar com Erica sobre a liberacao de acesso a ferramenta Mixpanel.
  - \[Gustavo Akira Uekita\] Ajustar logs frontend: Conversar com Cuba sobre a definicao de padroes de logs no frontend.
  - \[Erika Miwa Takahama\] Enviar dashboard: Compartilhar com Gustavo e Luiz o dashboard criado por Raul para referencia.
  - \[Luiz Morais\] Verificar documentacao: Analisar o padrao de eventos do Mixpanel na pasta Onboard do repositorio.
  - \[Thiago Lobo Da Silva\] Escrever documentacao: Redigir documento no Confluence referente as atividades realizadas.
  - \[Thiago Lobo Da Silva\] Compartilhar comprovante: Enviar a documentacao de comprovante de renda no canal Devis para revisao da equipe.
  - \[Thiago Lobo Da Silva\] Finalizar documentacao: Concluir o registro dos widgets no repositorio.
  - \[O grupo\] Avaliacao desempenho: Realizar autoavaliacao e avaliacao de lideranca no Culture Rocks ate o dia 17.

  
  

### **Detalhes**

  - **Falta de logs em widgets**: Gustavo Akira Uekita identificou que o widget de diário do cliente (customer journal widget) e outros widgets criados pela equipe não possuem logs padronizados. Foi definido que, embora não seja um impeditivo imediato, pois os dados já são rastreados via Segment e logs de backend (BFF), o tópico será discutido internamente para estabelecer um padrão ([00:04:52](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.3q200fuwzwah)).
  - **Acesso ao Mixpanel e Dashboards de negócio**: O time discutiu a necessidade de acesso ao Mixpanel para acompanhar métricas de negócio e funil, como passos de formulário de lead e interações com componentes, diferenciando este uso do monitoramento técnico feito no Datadog. Guilherme Malinski confirmou que perdeu o acesso por inatividade e precisará solicitar novamente ([00:06:07](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.xv38itzdjhn8)). Erika Miwa Takahama sugeriu consultar um dashboard criado por Raul, da equipe de orquestração, como referência, e mencionou a possibilidade de buscar orientação com Marina Prevote se houver dúvidas sobre o padrão de eventos ([00:13:02](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.vwnshts4zi7w)).
  - **Estratégia para mudanças em widgets**: Devido ao baixo volume de uso dos widgets na nova esteira, a equipe concordou que é possível realizar mudanças do tipo "big bang" sem grandes receios de impacto imediato ([00:06:53](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.awy4rskp66k8)).
  - **Gerenciamento de dependências no backoffice**: Luiz Morais informou que mudanças no backoffice estão gerando dependências para a equipe. Foi decidido aguardar alguns dias para que essas alterações estabilizem antes de realizar implementações próprias, evitando retrabalho e bloqueios, focando enquanto isso na conclusão dos dashboards ([00:08:09](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.u4l7avvvnpx5)).
  - **Testes em produção e validação**: Luiz Morais e Thiago Lobo Da Silva confirmaram que a validação direta em produção para o fluxo de documentos (Doc ID) não é necessária devido ao baixo volume. O consenso é realizar os testes em staging e prosseguir com a implementação diretamente, dado que o processo está validado ([00:09:53](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.rt9ditjcp81x)) ([00:16:26](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.sjwdy5jjtimi)).
  - **Atualizações de status e revisões de código**: Luiz Morais está aguardando revisão de um pull request e focando na criação do dashboard de observabilidade para o fluxo de documentos ([00:09:53](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.rt9ditjcp81x)). Gustavo Akira Uekita moveu widgets para validação em staging, revisou a documentação e observou que questões de rodapé (footer) dependem do time de orquestração ([00:11:17](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.7ibp5fo2emt)). Thiago Lobo Da Silva finalizou a documentação de comprovante de renda e está trabalhando na documentação dos widgets ([00:16:26](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.sjwdy5jjtimi)).
  - **Biometria via link**: O time definiu que a melhor estratégia para a biometria via link é aguardar a versão definitiva baseada em web, evitando o uso de componentes legados que exigiriam mudanças contratuais e de autenticação, prevenindo assim retrabalho ([00:17:56](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.caq8o9mzzr4w)).
  - **Estratégia de rollout**: Foi decidido que, devido à baixa volumetria, não é necessário utilizar feature flags para o rollout progressivo, podendo ser feita a liberação de 100% do tráfego ([00:17:56](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.caq8o9mzzr4w)).
  - **Avaliação de desempenho e métricas**: A equipe discutiu a preparação para as avaliações de desempenho, cujo prazo é dia 17 ([00:22:35](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.cs0i2mze6owk)). Foi enfatizada a importância de documentar métricas de entrega, mesmo para projetos que ainda não estão totalmente em produção, para justificar a performance individual ([00:20:57](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.15eohgqxhinv)).
  - **Política de day-off e avaliações no Cult Rocks**: Os participantes confirmaram que o day-off de aniversário pode ser tirado em qualquer data dentro do mês de aniversário ([00:22:35](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.cs0i2mze6owk)). Por fim, foi lembrado que todos devem realizar suas autoavaliações e as avaliações de liderança (incluindo a de Henrique) na plataforma Cult Rocks até o dia 17 ([00:23:58](https://docs.google.com/document/d/15nLFk3RnSKiMK6BqJO96mPTsPjpJVt_QeTGV4uI7uW4/edit?ouid=108913238464406425154#heading=h.vd6yg1tojz7v)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=rmVMH5GjmKLxUcDQ9h90DxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 7, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:56**

  

**Thiago Lobo Da Silva:** Beleza.

**Gustavo Akira Uekita:** Tchau.

**Thiago Lobo Da Silva:** Да.

**Gustavo Akira Uekita:** Eu olhando, olhando as coisas lá do projeto do de widit, fui perceber que não tem nenhum lock, praticamente vi só de bff.

**Thiago Lobo Da Silva:** Hum. Deixa passar. Bom dia, Luis. Tranquilo, Luiz.

**Luiz Morais:** Tô mostrando aí seu quadro de visualização, quadro de metu aí.

**Thiago Lobo Da Silva:** Ah, é verdade. Colei o desde que eu tinha mudado,

**Gustavo Akira Uekita:** M.

**Thiago Lobo Da Silva:** não tinha colocado na parede ainda. Eu coloquei aqui. Eu mudei a mesa de layout, por isso tá aparecendo agora.

**Luiz Morais:** Ninguém quis comentar o jogo, né?

**Thiago Lobo Da Silva:** Ah, agora é pensa. Teve teve Espanha e Portugal e mais quem ontem?

**Gustavo Akira Uekita:** Espanha, Portugal e Estados Unidos e

**Thiago Lobo Da Silva:** Estados Unidos e Bélgic.

**Gustavo Akira Uekita:** Bélgica.

**Thiago Lobo Da Silva:** É,

**Gustavo Akira Uekita:** Qual?

**Luiz Morais:** Portugal rodou já,

**Gustavo Akira Uekita:** Eu acho. Ah, Portugal rodou, Estados Unidos

**Luiz Morais:** né?

  
  

### **00:02:21**

  

**Gustavo Akira Uekita:** rodou.

**Thiago Lobo Da Silva:** amanhã não tem jogo, né? Hoje tem Argentina e Egito,

**Gustavo Akira Uekita:** Não.

**Thiago Lobo Da Silva:** Suíça e Colômbia, França e Marrocos, Espanha e Bélgica e Noruega e Inglaterra.

**Gustavo Akira Uekita:** É, já tá chegando no final, né?

**Luiz Morais:** О.

**Gustavo Akira Uekita:** Já são quarto, vai ser as últimas duas, os últimos dois jogos de oitavos, vai ser aí vai ser os 4 quartos,

**Thiago Lobo Da Silva:** É

**Gustavo Akira Uekita:** a semis e a final

**Thiago Lobo Da Silva:** terceiro lugar e final.

**Gustavo Akira Uekita:** é bom

**Guilherme Malinski:** E aí, galera? Bom dia.

**Gustavo Akira Uekita:** dia

**Luiz Morais:** Bom dia.

**Thiago Lobo Da Silva:** Bom dia.

**Guilherme Malinski:** Beleza?

**Thiago Lobo Da Silva:** Tudo bem, né? Tá acabando, tá acabando.

**Gustavo Akira Uekita:** tá acabando.

**Thiago Lobo Da Silva:** Não.

**Gustavo Akira Uekita:** Aí

**Luiz Morais:** Será que Henrique vem?

**Gustavo Akira Uekita:** Não sei. Tá rolando BOP agora também

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** que tá tendo problema lá em Contra, eu acho. É contra, tá tendo erro em contra TikTok.

  
  

### **00:04:52**

  

**Gustavo Akira Uekita:** Tava enviando sem score biométrico lá para data prévia. É, tá analisando do lado de trás.

**Thiago Lobo Da Silva:** M.

**Gustavo Akira Uekita:** Tá tranquilo, galera.

**Thiago Lobo Da Silva:** M.

**Gustavo Akira Uekita:** Não tem nenhum, não tem nada anormal do nosso lado. Eu acompanho, eu tô principalmente por causa de ontem, né? Eu conferi bastante as questões dos das do que é torna, o que que a gente tá salvando e tá tipo tudo normal, nada fora do que a gente já definiu como padrão de pródigo. Eu percebi que nos nos widgets a gente não tá o padrão tá sem logs. A maioria dos dos widgets que tá lá em lá em customer journal widget tá sem log. Eu vou na porque não tem limit

**Thiago Lobo Da Silva:** Угу.

**Gustavo Akira Uekita:** nossos no nossos que a gente criou, tanto os nossos criados quanto os dos outros também não tem nenhum tipo de padrão.

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** Então vou conversar com o C sobre isso. Não é impeditivo, tá pessoal? Por causa que a gente tem os tracks do segment, a gente tem outros, a gente tem os logos do BFF e tudo tá muito bem

  
  

### **00:06:07**

  

**Thiago Lobo Da Silva:** Угу.

**Luiz Morais:** até puxei a tarefa de dashboard agora.

**Gustavo Akira Uekita:** documentado.

**Luiz Morais:** Eu vou até precisar ver isso também. Eh, agora falar em dashboard. O alguém tem acesso ao mixpion pessoal? Dar uma olhadinha que não tem ainda.

**Gustavo Akira Uekita:** É, é,

**Luiz Morais:** Não tem,

**Gustavo Akira Uekita:** também não é conversa.

**Luiz Morais:** né? O Gui já tem Gui acesso ao mix panel?

**Thiago Lobo Da Silva:** O quê? Desculpa.

**Guilherme Malinski:** Não tem acesso não no mixpanel não.

**Luiz Morais:** Não, né?

**Gustavo Akira Uekita:** conversar com a Érica,

**Luiz Morais:** Você

**Guilherme Malinski:** Eu tinha eu tinha pedido quando lançou,

**Gustavo Akira Uekita:** então.

**Luiz Morais:** sabe?

**Guilherme Malinski:** mas parece que você fica um tempo sem usar, eles tiram, você tem que pedir de novo o acesso lá. Então eu perdi o

**Luiz Morais:** Alguém sabe como vai ser o padrão?

**Gustavo Akira Uekita:** Hum.

**Guilherme Malinski:** meu.

**Luiz Morais:** por exemplo, dashboard mais técnico, dat dog, eh, mais de negócio, Mixpay, né?

**Guilherme Malinski:** O Mixpen é mais para para de negócio, né?

  
  

### **00:06:53**

  

**Guilherme Malinski:** É mais para design ali,

**Luiz Morais:** Negócio,

**Guilherme Malinski:** para acompanhar métrica de funil. Eh,

**Luiz Morais:** né?

**Guilherme Malinski:** primeiro step de lead form, segundo step, botão, é mais essas interações com o componente, né?

**Luiz Morais:** Uhum.

**Guilherme Malinski:** Então,

**Gustavo Akira Uekita:** É tanto que a gente tem que colocar os o padrão novo no widget lá de biometria e documentoscopia para usar o segment lá para trackings pro

**Guilherme Malinski:** p\*\*\*\*,

**Gustavo Akira Uekita:** mixping.

**Luiz Morais:** É, olha, esse é

**Gustavo Akira Uekita:** Na verdade, o é assim, na verdade, não precisa nem se preocupar muito com a questão de padrão,

**Luiz Morais:** dashboard.

**Gustavo Akira Uekita:** tá pessoal? Tecnicamente a gente tá usando uma interface, então se mudar o padrão possivelmente no futuro, né?

**Thiago Lobo Da Silva:** M.

**Gustavo Akira Uekita:** H, não vai ter mudanças paraa nossa implementação.

**Luiz Morais:** Угуm.

**Gustavo Akira Uekita:** Então quem vai decidir isso vai no final vai ser o time lá de orquestration que é mais responsável pelo repositório.

**Luiz Morais:** Boa. Ó, esse dash aí dá para acompanhar os widgets que já estão na nova esteira, viu?

**Thiago Lobo Da Silva:** Go\!

  
  

### **00:08:09**

  

**Gustavo Akira Uekita:** E realmente é bem pouco, né?

**Luiz Morais:** É, tá, tá um volume bem baixo, por isso que eles não têm receio de fazer mudanças big bang aí

**Gustavo Akira Uekita:** O, o o Big Bang vai ser de oito pessoas. Realmente não faz muita diferença.

**Luiz Morais:** Eh

**Gustavo Akira Uekita:** É, é um bom ponto. Tá bom de Érica.

**Erika Miwa Takahama:** Bom dia.

**Luiz Morais:** dia que Henrique não vai chegar não. Conversar, né?

**Thiago Lobo Da Silva:** Bora

**Gustavo Akira Uekita:** M.

**Thiago Lobo Da Silva:** Começar com isto

**Luiz Morais:** A isso,

**Gustavo Akira Uekita:** Ja.

**Luiz Morais:** a Cov não veio, pessoal. Lá o a parte que nos toca do backofice, só repetindo de ontem. Eh, então eu já perguntei, eu conversei, propus da gente qualquer coisa eles alinharem o DM ou no canal pra gente não precisar entrar nos próximos dias. E mudando as demandas, a gente pode voltar as 10. Eh, ainda sobre esse ponto, o Bertolinho eh tá subindo uns PRS que era dependência paraa gente fazer a parte da deixar dinâmico o preenchimento automático daqueles motivos aqui. Só que eu acho interessante a gente deixar eles aguardar talvez um dia, dois ou mais para eles poderem liberar aí para ver se se fazem mudanças, porque eles estão mudando isso daí.

  
  

### **00:09:53**

  

**Luiz Morais:** Enquanto isso,

**Thiago Lobo Da Silva:** Так.

**Luiz Morais:** focar nesses dashboards do widget para a gente zerar ele. Quando a gente terminar, se tiver já estável lá, acho que já faz sentido. A gente já zerar essa parte também. Por agora acho que não é de mexer, senão a gente vai ficar com bloqueio. Falando dos meus cards, antes de falar os meus cards, né, eu até falei na última dele de ontem paraa Kira e Thiago e Henrique, mas paraa Érica e Gui, nós conversamos sobre biometria via link. Aliás, vou deixar isso pro pós ler, senão vai esticar demais. Vou bater aqui. Então, vou falar dos caros. Mov para don esse primeiro aí de realizar teste em produção do docid fluxo de auto. Ah, Felipe L passou que não estão fazendo validação direta de produção porque não é tranquilo, estão acompanhando só por esse dashboard. E dada baixa volumetria, a gente pode simplesmente só testar em texto, como já fizemos e mandar direto pra produção. Então, coloquei as anotações aí embaixo e já encerrei o card. Esses dois que estão em code review, ã, eram, eu já falei na da anterior sobre eles.

  
  

### **00:11:17**

  

**Luiz Morais:** Estamos esperando aí o o review desse segundo. Primeiro já tá aprovado, só fazer um eh rebase na brand e liberar ele também. Esse puxei agora o de criar dashboard de observabilidade paraet e documentoscopia. Tô nesse card agora. Até a próxima. A minha parte era só isso.

**Thiago Lobo Da Silva:** No.

**Gustavo Akira Uekita:** Opa, da minha parte eu eu movi para stange validation tanto a questão dos widgets ã quanto do widget de de renda, né? a gente já fez as alterações que pediu tanto só tem a última parte lá que era do Foter, mas tecnicamente isso é do time de orchestration, né, já que eles são donos do do Shar Component, que é usado por todas as todos os widgets. Então, tecnicamente a gente não a gente não pode mexer, né? em relação à documentação, é o que o Thiago já tinha pegado como base. Eu só dei uma revisada nela. Eu só dei uma revisada para ver se mudou alguma coisa, mas como não mudou, eu tô deixando este emação para vocês verem, mas acredito que eu não tenho mais nenhum tipo de mudança, nem questão de ã integração em si. E em relação a atualizar dashboards e monitores, eu, é o que eu comentei no Prad, eu verifiquei que não tá logando as coisas, principalmente em, eu verifiquei em stage, não tá logando muita coisa.

  
  

### **00:13:02**

  

**Gustavo Akira Uekita:** H, tanto de dos nossos widgets como dos outros widgets. Então, vou ter que vou conversar com Cuba sobre isso porque não tem nenhum tipo não é não tá no externals, né, como biblioteca padrão, datadogs e aparentemente não tem um padrão muito de bem definido. Vou conversar com eles pra gente poder fazer os dashboards e monitores em relação ao frontend, em relação ao BFF, tá tudo bem. E também tem o painel de criação do dashboard do mix panel. Eu acho que é um mix panel ou s, mas aí também tem que ver isso.

**Erika Miwa Takahama:** Eh,

**Gustavo Akira Uekita:** Pode falar

**Erika Miwa Takahama:** só só os de fronte, né? Tá. Eh, eu tava falando com o Ru Raul,

**Gustavo Akira Uekita:** isso.

**Erika Miwa Takahama:** que é o designer aqui da de eh orquestração também, ele fez um dashboard. Eu posso te mandar para você dar uma olhada como que é, tá?

**Gustavo Akira Uekita:** Tá bom.

**Erika Miwa Takahama:** Mas eh acho que vale sim conversar com o Alcovo para entender como eles estão fazendo lá tudo, a configuração e tal, mas se não me engano esse dashboard quem criou foi o Raul. Então,

**Gustavo Akira Uekita:** Uhum.

  
  

### **00:14:06**

  

**Erika Miwa Takahama:** se talvez se quiser fazer um separado para vocês, não sei, acho que vale conversar, mas eu vou te mandar ele.

**Gustavo Akira Uekita:** Beleza? Eh, eu só vou, a maior questão para mim dos logs nem é só os monitores, eh, nem é só os dashboards, mas sim os monitores. É, é pra gente ter pelo menos uma resposta rápida no frontend. Apesar de que, sendo bem sincero, no específico de unstructure document tanto erro assim. Eh, bem, vai ser bem comum, diferente dos que realmente eu tenho maior receio, que é a parte de biometria e documentoscopia, porque tem SBC casos externos.

**Luiz Morais:** Isso, isso mesmo. Passa também para mim, por favor. Vou precisar fazer do de documentoscopia agora. Agora vai faz sentido essa pergunta. Eh, aquela parte que tinha no dashboard sobre conversão da esteira, opof, isso vai pro mixp?

**Gustavo Akira Uekita:** Bem provável que vale, porque tecnicamente quem tá fazendo a parte de tracking de views, né, track page view, track de errors também, track de cliques, é a parte do segment, pelo menos nesse novo repositório.

**Luiz Morais:** Alguém sabe se já tem um padrão definido para não ter risco da gente fazer e depois tu

  
  

### **00:15:19**

  

**Gustavo Akira Uekita:** Ah, eu acho que a,

**Luiz Morais:** retrabalha?

**Gustavo Akira Uekita:** como a Érica falou, tem o dashboard do Raul, né? E a gente tem um padrão para colocar de nomes dentro dos eventos, principalmente de eventos de clique de botão dentro do formulário, page view também tem alguns padrões. Isso tem uma documentação dentro do próprio repositório lá no Onboard,

**Luiz Morais:** Ah,

**Gustavo Akira Uekita:** é na pasta de onboard.

**Luiz Morais:** boa. Vou olhar. Não entrei nessa parte ainda. Peguei, puxei o carro

**Erika Miwa Takahama:** Mas eu acho que se ficar com dúvida,

**Luiz Morais:** agora.

**Erika Miwa Takahama:** tô pensando aqui, talvez a gente pode falar com aquela Marina Prevote. Manira Prevote, não sei como falar o nome, saber o nome dela, eh, porque ela tá bem presente no nas discussões sobre mixpen segment e tudo mais, assim, eh, eu não lembro o que que ela é de dados, se ela é de marketing, sei lá, mas ela tava nas discussões, então talvez se tiver com dúvida, a gente pode abrir um grupo com ela. M.

**Luiz Morais:** Oh.

**Thiago Lobo Da Silva:** Beleza. Escrever doc no confluence.

  
  

### **00:16:26**

  

**Thiago Lobo Da Silva:** Essa aqui do comprovante de renda eu terminei, eu esqueci de mover para don aqui. Ahã. Usei ali como exemplo, né, o que o aqui já tinha feito de residência. Vou mandar no devis lá para vocês darem uma olhada também. E peguei eh, como a gente combinou ontem, né, de paralelizar aí junto com o Luiz. Ah, desculpa, passei também essa daqui que tava fazendo com o Luiz, que é realizar os testes de produção, né, no fluxo autoect, mesmo ponto que o Bertolini ali falou sobre, né, os testes estão vendo stage em produção, não dá para repetir manualmente agora. H, e peguei esse aqui digitalizado, documentação do widgets para no rapo. Eh, mais uma tarefa de documentação que pretendo me livrar aí ainda hoje, né, terminar ela e pegar a outra aí pra gente terminar esse to de B de no minha parte é isso. Угуm.

**Luiz Morais:** Daily vou chave tela presta aqui. Deixa ver. Eh, ó, só para deixar alinhado aqui com todo mundo. Thiago e Akira até já na última C de ontem já falamos, por isso eu vou resumir bastante aqui.

  
  

### **00:17:56**

  

**Luiz Morais:** a biometria via link, eh foi ventilado essas duas possibilidades, uma uma definitiva já com um AP um um MF shell e root, que é o que é servido pelo servidor web, que pode ser acessado via navegador, eh importando nosso novo widget. Isso aqui seria a versão definitiva. H vai ter que sair,

**Thiago Lobo Da Silva:** Ele foi outro.

**Luiz Morais:** né?

**Thiago Lobo Da Silva:** Beleza.

**Luiz Morais:** Pronto. Então vamos lá. Essa aqui seria a versão definitiva, mas o pessoal recomendou aguardar porque tem grande chance de mudança.

**Thiago Lobo Da Silva:** Isso.

**Luiz Morais:** Aqui foi levantada essa outra possibilidade aqui também usando ainda um componente legado da gente, só que isso aqui exigiria um custo de mudança de contrato, de autenticação e diferenças de dependências. Então, houve um consenso que é melhor aguardar para ver se o pessoal nos próximos dias tem uma definição já dessa parte e a gente já faz no caminho definitivo, evitando retrabalho. Em resumo, foi isso. Eh, a outra coisa sobre o rollout progressivo, seria até bom se tivesse aqui, mas para ele no privado. Rollout progressivo dos. Eh, não precisa de flag para fazer o percentual porque a volumetria tá baixa, então a gente pode subir 100%.

  
  

### **00:19:39**

  

**Luiz Morais:** Eu acabei fazendo uma análise das melhores três fluxos lá para colocar flag smip, tanto no front quanto no BFF, quanto eh no back, no nosso próprio contexto. A opção mais agnóstica, mais performática, mais segura foi no backso próprio contexto, mas nesse caso não vai ser necessário, por só aprendizado. Mais algum ponto? Alguém?

**Thiago Lobo Da Silva:** No meu lado. Não.

**Gustavo Akira Uekita:** É do meu lado, não é essa.

**Erika Miwa Takahama:** Checking performance tá

**Gustavo Akira Uekita:** É verdade,

**Thiago Lobo Da Silva:** É verdade. É

**Erika Miwa Takahama:** liberado.

**Gustavo Akira Uekita:** verdade.

**Luiz Morais:** Hum, boa.

**Gustavo Akira Uekita:** Não esqueça,

**Luiz Morais:** Primeiro que eu vou

**Thiago Lobo Da Silva:** verdade.

**Erika Miwa Takahama:** Olha só.

**Gustavo Akira Uekita:** pessoal.

**Erika Miwa Takahama:** Boa sorte. Eu sou péssima nesse negócio, então eu sempre

**Luiz Morais:** fazer

**Gustavo Akira Uekita:** Ah,

**Erika Miwa Takahama:** sofro.

**Gustavo Akira Uekita:** eu tô eu tô eu tô pegando dado agora. Nossa Senhora. para lembrar de, sei lá, número de TTA, time traction, questão de monitores.

  
  

### **00:20:57**

  

**Gustavo Akira Uekita:** Nossa.

**Erika Miwa Takahama:** Nossa, vocês tem que colocar isso no perfume.

**Gustavo Akira Uekita:** Ah, não. É bom. É só porque é bom. É que tipo assim, pra gente é bom a gente colocar métricas,

**Erika Miwa Takahama:** Uhum.

**Gustavo Akira Uekita:** o que que a gente melhorou, o que que a gente ajudou. Eh, é interessante pra gente justificar o nossa performance,

**Erika Miwa Takahama:** Entendi. Nossa,

**Gustavo Akira Uekita:** porque no final das contas,

**Erika Miwa Takahama:** é chato, né?

**Gustavo Akira Uekita:** porque no final das contas, né, o que que a gente tá fazendo é para melhorar alguma coisa. Se a gente tiver alguma métrica para provar isso, é melhor ainda.

**Erika Miwa Takahama:** Eh,

**Gustavo Akira Uekita:** Tipo, por exemplo, o a questão dos vídeos novos que o Luiz tá fazendo,

**Thiago Lobo Da Silva:** Угу.

**Gustavo Akira Uekita:** que o que o Thiago também tá que o Thiago tá fazendo também. a minha questão de a questão de melhorar monitores, que eu também tava fazendo isso, daí sempre vai ter alguma métrica envolvido. Se você tiver isso anotado, é melhor para você justificar, porque sem número é muito difícil, tipo, fica muito na no tipo no

  
  

### **00:21:47**

  

**Erika Miwa Takahama:** É,

**Gustavo Akira Uekita:** conversado.

**Erika Miwa Takahama:** eu Também eu coloco métricas das entregas, né, de tipo quanto melhorou conversão e tal,

**Gustavo Akira Uekita:** Uhum.

**Erika Miwa Takahama:** mas aí como eu coloco as métricas de entregas que nem tá no ar ainda, né, que é tipo renda, residência e a vistoria.

**Gustavo Akira Uekita:** É, é isso que eu tô em dúvida. Esse, nesse chatin que é literalmente,

**Erika Miwa Takahama:** Nossa.

**Gustavo Akira Uekita:** eu tenho dois uns qu trs meses só de fazendo coisa de

**Erika Miwa Takahama:** É,

**Gustavo Akira Uekita:** residência.

**Erika Miwa Takahama:** então f\*\*\*

**Gustavo Akira Uekita:** Tem nada para eu

**Erika Miwa Takahama:** isso.

**Gustavo Akira Uekita:** colocar.

**Thiago Lobo Da Silva:** É, vou usar o Cloud aqui e falar, vamos, vamos me defender. Pegue tu, pegue,

**Gustavo Akira Uekita:** Vamos defender a performance.

**Erika Miwa Takahama:** Me ajude a defender.

**Thiago Lobo Da Silva:** pegue dados do Git Hub do Atlas aí.

**Erika Miwa Takahama:** Eh, eu eu pedi pro JNA criar um promar na cláudar a fazer o performance review,

**Gustavo Akira Uekita:** Ah.

**Thiago Lobo Da Silva:** Vamos.

**Erika Miwa Takahama:** né?

  
  

### **00:22:35**

  

**Erika Miwa Takahama:** E aí eu achei legal que ele ele no final sugeriu de eu fazer eh com que o Cloud me entrevistasse, então ele vai me perguntando várias coisas para depois construir o performance review. Assim, achei bem bom.

**Thiago Lobo Da Silva:** Legal.

**Erika Miwa Takahama:** Tá funcionando por enquanto, mas não terminei ainda.

**Thiago Lobo Da Silva:** Não,

**Luiz Morais:** ter um prazo.

**Thiago Lobo Da Silva:** bem legal.

**Luiz Morais:** Você sabe,

**Thiago Lobo Da Silva:** Dia 17.

**Luiz Morais:** alguém sabe desse mês?

**Gustavo Akira Uekita:** Dia 17.

**Erika Miwa Takahama:** Até dia 17.

**Gustavo Akira Uekita:** Isso tem

**Erika Miwa Takahama:** Semana que vem.

**Thiago Lobo Da Silva:** Isso.

**Erika Miwa Takahama:** Sexta da semana que vem.

**Thiago Lobo Da Silva:** Eh,

**Gustavo Akira Uekita:** aqui.

**Thiago Lobo Da Silva:** aí uma pergunta para vocês. A gente, eu nem lembro, cara, mas a gente tem o dayof de aniversário.

**Gustavo Akira Uekita:** Tem

**Erika Miwa Takahama:** Tem,

**Thiago Lobo Da Silva:** Quando é final de semana, a gente pode tirar na semana?

**Erika Miwa Takahama:** não precisa eh ser no dia assim,

**Gustavo Akira Uekita:** pode é no

**Thiago Lobo Da Silva:** Ah,

**Erika Miwa Takahama:** pode ser acho que no mês é uma coisa

  
  

### **00:23:21**

  

**Thiago Lobo Da Silva:** tá.

**Gustavo Akira Uekita:** mês.

**Thiago Lobo Da Silva:** Ah, legal,

**Gustavo Akira Uekita:** Eu normalmente,

**Thiago Lobo Da Silva:** viu?

**Erika Miwa Takahama:** assim.

**Gustavo Akira Uekita:** como o meu pega em novembro, por exemplo, eu pego sempre no final de novembro.

**Luiz Morais:** No. Que dia?

**Gustavo Akira Uekita:** É meu é dia 11,

**Erika Miwa Takahama:** 1 de novembro.

**Luiz Morais:** Dia 28 de novembro

**Gustavo Akira Uekita:** é 11 de novo,

**Thiago Lobo Da Silva:** É,

**Gustavo Akira Uekita:** portanto.

**Luiz Morais:** também.

**Thiago Lobo Da Silva:** o meu dia 18 tá chegando desse mês,

**Erika Miwa Takahama:** Nossa,

**Gustavo Akira Uekita:** Boa.

**Erika Miwa Takahama:** tá aí

**Thiago Lobo Da Silva:** um sábado,

**Erika Miwa Takahama:** já.

**Gustavo Akira Uekita:** A é basicamente tá aí.

**Thiago Lobo Da Silva:** tem 27 anos.

**Erika Miwa Takahama:** Olha

**Gustavo Akira Uekita:** Boa. Nossa.

**Erika Miwa Takahama:** só.

**Gustavo Akira Uekita:** Mas é isso, pessoal. Tá na hora de defender nossa performance dos últimos meses. Tá na hora de pegar

**Erika Miwa Takahama:** É isso.

**Gustavo Akira Uekita:** argumento.

**Thiago Lobo Da Silva:** Boa.

  
  

### **00:23:58**

  

**Erika Miwa Takahama:** Boa sorte.

**Thiago Lobo Da Silva:** Se vocês vocês quiserem pedir lá para os feedbacks também lá para mim,

**Luiz Morais:** О.

**Thiago Lobo Da Silva:** fiquem à vontade,

**Gustavo Akira Uekita:** Fiquem à vontade também,

**Thiago Lobo Da Silva:** tá?

**Gustavo Akira Uekita:** tá pessoal? É, mas me avisem se vocês pedirem lá pelo Cult Rocks. Eu não olho. Eu olho só para colocar os check de one a

**Luiz Morais:** Fala nisso.

**Gustavo Akira Uekita:** one.

**Thiago Lobo Da Silva:** Não,

**Luiz Morais:** Fala, fala nisso. O chequin é no kit rocks

**Thiago Lobo Da Silva:** tranquilo.

**Gustavo Akira Uekita:** Isso é no Cach Rocks.

**Luiz Morais:** também.

**Gustavo Akira Uekita:** Ele você vai ter que lá as pontas de cultura, né? Você vai ter que você vai ter que fazer do Henrique também, tá? tem a sua autoavaliação e tem a avaliação do seu da sua liderança. Você vai ter que falar do Henrique, quais são os pontos fortes fracos. E eu e eu para falar dos outros eu pena um pouco.

**Thiago Lobo Da Silva:** É aqui, ó. Você vai aqui avaliações. Aí a de julho agora, né?

**Gustavo Akira Uekita:** É respostas

**Thiago Lobo Da Silva:** né? A do a do Henrique eu já fiz, a minha comecei, mas não tá 92% não,

**Gustavo Akira Uekita:** pendentes.

**Thiago Lobo Da Silva:** tá menos. Mas tem só esses dois até dia 17. Beleza, galera?

**Gustavo Akira Uekita:** Beleza, pessoal.

**Luiz Morais:** Beleza,

**Erika Miwa Takahama:** Fechou.

**Thiago Lobo Da Silva:** Fechou. Qualquer coisa,

**Gustavo Akira Uekita:** Deixou.

**Thiago Lobo Da Silva:** toma aí.

**Erika Miwa Takahama:** Valeu,

**Gustavo Akira Uekita:** Ol,

**Erika Miwa Takahama:** pessoal.

**Thiago Lobo Da Silva:** Valeu,

**Erika Miwa Takahama:** Ciao. Ciao.

**Luiz Morais:** valeu,

**Gustavo Akira Uekita:** pessoal,

**Luiz Morais:** pessoal.

**Gustavo Akira Uekita:** e quer continuar aqui ou bora pro pro nosso para nossa reunião?

**Luiz Morais:** É,

**Gustavo Akira Uekita:** É que aqui tá t transcrição.

**Luiz Morais:** vamos, vamos. É, vamos lá. M.

  
  

### **A transcrição foi encerrada após 00:25:37**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr