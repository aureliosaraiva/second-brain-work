# **ð Observações**  

 ago. 28, 2026

## **Daily CJ Tools - Backoffice Platform Squad**

convidado [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=MHZocnVpMzdjY2hocWk4MWxjMHV0Z2c2NDdfMjAyNjA5MDRUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1_w6Y3Qh2LitaUIXIE67FySs3mFtNTvWinFlGpqHTCKw/edit?usp=drive_web&tab=t.dlw843kue5ya) 

  
  

### **Resumo**

Reunião focada em priorização de clientes, otimização de fluxos técnicos e alinhamento do checklist comercial.  
  
**Priorização e Otimização Cloud**  
Decidiu-se priorizar clientes próximos ao fechamento via alertas automáticos em vez de discadores. A implementação de alertas diretos via nuvem foi validada para otimizar recursos técnicos.  
  
**Estruturação Técnica e Nomenclaturas**  
A equipe alinhou a paralelização de trabalho utilizando estruturas de abas padronizadas. Correções de nomenclatura de etapas foram submetidas para resolver inconsistências pós merge.  
  
**Comunicação e Componentes**  
O checklist foi disponibilizado para a equipe comercial com agendamento de apresentação definido. Decidiu-se manter temporariamente restrições de bloqueio no componente de proposta até futuras implementações.

  
  

### **Decisões**

## **Alinhada**

  - **Uso de alertas para priorização** O método de priorização de tarefas de final de jornada será alterado para alertas disparados por sistema, em vez de mudanças na cadência de polling, visando maior eficiência operacional.
  - **Remoção da etapa de nuvem** A etapa de processamento em nuvem para casos em fase final será removida, pois a notificação direta via alerta preencherá a planilha conforme necessário.
  - **Liberação de acesso ao comercial** O acesso à nova funcionalidade será liberado para o time comercial, com foco no acesso do Lucas Alves.
  - **Plano de comunicação de lançamento** A comunicação da atualização será realizada no canal "releases" com marcação dos interessados, com possível replicação no canal "rollout".
  - **Remoção de bloqueio em etapas** O bloqueio de conclusão de etapas para a funcionalidade de "escolher proposta" será removido, postergando essa restrição para quando o recurso de "reabrir" for implementado.

  
  

### **Próximas etapas**

  - \[Naionara Ramos De Maceda\] Investigar alertas: Verificar se o sistema de alertas consegue realizar chamadas para outros serviços sem sobrecarregar o Datadog.
  - \[Naionara Ramos De Maceda\] Puxar tarefa: Iniciar a implementação das abas com URLs específicas conforme definido na história do projeto.
  - \[Erika Miwa Takahama\] Comunicar Lucas e Ana: Apresentar a versão final do projeto e o funcionamento do checklist para Lucas e Ana.
  - \[Erika Miwa Takahama\] Comunicar lançamento: Realizar a comunicação do lançamento no canal releases e no canal de rollout.

  
  

### **Detalhes**

  - **Priorização de Tarefas de Clientes Próximos ao Contrato**: Ronaldo Dias pontuou que Lucas e Svabel sugeriram no grupo de trabalho conceder maior peso e prioridade para as tarefas de clientes mais próximos da conclusão de contrato, com a possibilidade de contato imediato ([00:00:00](https://docs.google.com/document/d/1_w6Y3Qh2LitaUIXIE67FySs3mFtNTvWinFlGpqHTCKw/edit?ouid=108913238464406425154#heading=h.otoyg4abhpeh)). Ronaldo Dias avaliou que uma cadência de um minuto exigiria um discador automático, sugerindo em vez disso a aplicação de um peso ou sinalização diferenciada. Naionara Ramos De Maceda sugeriu a criação de um alerta disparado quando o cliente atingisse essa fase para preencher automaticamente a planilha ([00:01:01](https://docs.google.com/document/d/1_w6Y3Qh2LitaUIXIE67FySs3mFtNTvWinFlGpqHTCKw/edit?ouid=108913238464406425154#heading=h.fpg12v9cde3)).
  - **Implementação de Alerta em Tempo Real e Otimização do Cloud**: Para evitar o esgotamento de tokens causado por consultas contínuas no Datadog, Naionara Ramos De Maceda propôs enviar um alerta direcionado a um canal específico capaz de preencher a planilha diretamente, contornando o cloud. Ronaldo Dias questionou a viabilidade de o alerta chamar outros serviços e encarregou Naionara Ramos De Maceda de verificar essa possibilidade sem destinar tempo excessivo à tarefa ([00:02:16](https://docs.google.com/document/d/1_w6Y3Qh2LitaUIXIE67FySs3mFtNTvWinFlGpqHTCKw/edit?ouid=108913238464406425154#heading=h.l9aletbfh09x)). Naionara Ramos De Maceda apontou que essa alteração permitiria remover a referida fase do cloud, enquanto Ronaldo Dias recomendou manter a simplicidade na solução, visto que as mecânicas atuais são de curto prazo e o futuro prevê atendimento automatizado por inteligência artificial ([00:03:07](https://docs.google.com/document/d/1_w6Y3Qh2LitaUIXIE67FySs3mFtNTvWinFlGpqHTCKw/edit?ouid=108913238464406425154#heading=h.1gpjlaux76dm)).
  - **Organização e Paralelização de Abas com URLs**: Kauan Takeda apresentou uma história relacionada à estruturação de abas com URLs individuais, destacando que a atividade é paralelizável, embora haja abas específicas para produtos como seguros. Diante da observação de Ronaldo Dias sobre a necessidade de uniformidade entre as abas, Kauan Takeda sugeriu utilizar os nomes próprios de cada aba ([00:04:14](https://docs.google.com/document/d/1_w6Y3Qh2LitaUIXIE67FySs3mFtNTvWinFlGpqHTCKw/edit?ouid=108913238464406425154#heading=h.emay76z0953f)). Naionara Ramos De Maceda alinhou com Ronaldo Dias e Kauan Takeda a paralelização das frentes de trabalho utilizando o cloud ([00:05:09](https://docs.google.com/document/d/1_w6Y3Qh2LitaUIXIE67FySs3mFtNTvWinFlGpqHTCKw/edit?ouid=108913238464406425154#heading=h.rci262mydgwl)).
  - **Correção de Padrão de Nomenclatura de Steps**: Kauan Takeda relatou um problema identificado após um merge, decorrente da ausência do padrão de nomenclatura \`underline customer\` em etapas mais antigas. Para solucionar a questão, Kauan Takeda submeteu uma correção que se encontra em revisão de código e validação, cuja conclusão permitirá liberar o uso das abas com as funções de copiar link e status pendente ([00:05:58](https://docs.google.com/document/d/1_w6Y3Qh2LitaUIXIE67FySs3mFtNTvWinFlGpqHTCKw/edit?ouid=108913238464406425154#heading=h.y84sjsgvvser)).
  - **Comunicação e Apresentação do Checklist para a Equipe Comercial**: Tratando da visibilidade para o comercial, Kauan Takeda confirmou que as restrições de acesso já permitem a visualização por parte de Lucas Alves. Erika Miwa Takahama assumiu a pendência de agendar uma reunião às 16 horas com Lucas Alves e Ana para demonstrar a versão final e o funcionamento da versão inicial do checklist ([00:07:00](https://docs.google.com/document/d/1_w6Y3Qh2LitaUIXIE67FySs3mFtNTvWinFlGpqHTCKw/edit?ouid=108913238464406425154#heading=h.j3fqzcget5ql)). Para formalizar a comunicação, Erika Miwa Takahama, Ronaldo Dias e Kauan Takeda alinharam o envio de um aviso no canal de releases marcando Lucas Alves, além de avaliar a publicação no canal de rollout ([00:08:01](https://docs.google.com/document/d/1_w6Y3Qh2LitaUIXIE67FySs3mFtNTvWinFlGpqHTCKw/edit?ouid=108913238464406425154#heading=h.cjtt17l6usqq)).
  - **Desenvolvimento e Lógica do Componente de Escolha de Proposta**: Kauan Takeda atualizou sobre o andamento da tarefa de desenvolvimento da primeira etapa de escolha de proposta, conduzida por Claudin com o uso de acordeões e o reaproveitamento de componentes da tela anterior ([00:08:50](https://docs.google.com/document/d/1_w6Y3Qh2LitaUIXIE67FySs3mFtNTvWinFlGpqHTCKw/edit?ouid=108913238464406425154#heading=h.nv46ui48ejbs)). Ronaldo Dias alertou para o risco de ações duplicadas caso o componente realize a conclusão automática da etapa. Adicionalmente, Kauan Takeda consultou sobre o bloqueio condicionado à etapa de análise e formalização, e Ronaldo Dias orientou manter a restrição temporariamente até que a funcionalidade de reabrir seja implementada ([00:10:17](https://docs.google.com/document/d/1_w6Y3Qh2LitaUIXIE67FySs3mFtNTvWinFlGpqHTCKw/edit?ouid=108913238464406425154#heading=h.g3zpv9ap5p7d)).
  - **Limpeza de Débitos Técnicos do Zoho**: Naionara Ramos De Maceda informou que concluiu a limpeza de cartões antigos de débitos técnicos relacionados ao Zoho que estavam obsoletos, reduzindo o volume pendente no histórico ([00:10:17](https://docs.google.com/document/d/1_w6Y3Qh2LitaUIXIE67FySs3mFtNTvWinFlGpqHTCKw/edit?ouid=108913238464406425154#heading=h.g3zpv9ap5p7d)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=1Jknw3C_HYw6qMSnUiKsDxIUOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 28, 2026

## **Daily CJ Tools - Backoffice Platform Squad - Transcrição**

### **00:00:00**

  

**Erika Miwa Takahama:** Liguei,

**Ronaldo Dias:** Ah, então não tava não. Pera aí. Nossa,

**Erika Miwa Takahama:** liguei.

**Ronaldo Dias:** eh, eu me confundi aqui.

**Naionara Ramos De Maceda:** Agora

**Ronaldo Dias:** Eu li o o presenting e a a no.

**Erika Miwa Takahama:** Ah, tá tá tá tá. É verdade,

**Ronaldo Dias:** Aí eu na minha cabeça transcrição tava ligada,

**Erika Miwa Takahama:** né?

**Ronaldo Dias:** mas não tá

**Erika Miwa Takahama:** É, mas é confuso mesmo esse negócio.

**Ronaldo Dias:** não.

**Naionara Ramos De Maceda:** eu acho que não vai ter mais edição nisso aqui, né? Pelo que eu entendi, o que do jeito que tá hoje já tá funcionando, pelo menos até a gente ter os resultados dessa dessa semana.

**Ronaldo Dias:** Eh, sim. E talvez surgiu mais uma ideia,

**Naionara Ramos De Maceda:** Então,

**Ronaldo Dias:** tá?

**Naionara Ramos De Maceda:** por então vou deixar ela ainda nessa nessa fila aqui para caso mude mais alguma coisa,

**Ronaldo Dias:** Tá,

**Naionara Ramos De Maceda:** mas aí eu não sei qual outra tarefa eu posso pegar.

**Ronaldo Dias:** mas tá, porque surgiu um ponto da gente dar um peso maior, mas eu nem sei se a gente precisa mudar aqui, se não poderia mudar só na planilha do do Lucas, tá?

  
  

### **00:01:01**

  

**Ronaldo Dias:** Eh, no GT, o o Lucas e o Svabel, eles comentaram de dar mais peso para as tarefas que estão no final. do cliente que já tá mais perto de de concluir. Eles falaram até de, ah, porque a gente, sei lá, o cliente que chegou no contrato, porque a gente não liga, não manda, não liga para ele no mesmo minuto? Para que esperar, né? Eh, acho que não adianta a gente mudar a cadência para um minuto,

**Naionara Ramos De Maceda:** Угуm.

**Ronaldo Dias:** porque o consultor não vai ser tão rápido assim de ver tudo mudando e e já atuando. Teria que ser um discador para fazer isso, eu acho. Eh, mas se a gente já tá levando a etapa para lá, pode ser que a gente só bota um peso diferente, uma sinalização diferente para ele priorizar esses casos, sabe?

**Naionara Ramos De Maceda:** Não daria para colocar tipo um um alerta para quando o cliente chegar nessa fase, aí ele já a gente já recebe alerta que nem quando eu chego de contrato assinado. Acho que

**Ronaldo Dias:** Ponto.

**Naionara Ramos De Maceda:** daria,

**Ronaldo Dias:** Daria, daria

**Naionara Ramos De Maceda:** mas aí manda pra planilha também.

**Ronaldo Dias:** pensando. Calma aí que a ideia é ver no freestyle aqui.

  
  

### **00:02:16**

  

**Erika Miwa Takahama:** É, eu acho que sim, né? Porque ele acaba visualizando tudo na planilha agora,

**Ronaldo Dias:** Tudo na planilha.

**Erika Miwa Takahama:** né? É.

**Ronaldo Dias:** É.

**Erika Miwa Takahama:** M.

**Ronaldo Dias:** Eh, agora como que a gente faz isso? Pensar porque a ideia seria real time aqui, né?

**Naionara Ramos De Maceda:** Uhum.

**Ronaldo Dias:** Aí é ruim você ficar fazendo um pulling no datadog ali. Aí não vai ter token que aguenta.

**Naionara Ramos De Maceda:** Mas se a gente mandar a aquele igual aquele alerta que já existe,

**Ronaldo Dias:** Eh, data dog

**Naionara Ramos De Maceda:** mas para um canal específico e aí essa essa mensagenzinha do do alerta já preenche a

**Ronaldo Dias:** mesmo.

**Naionara Ramos De Maceda:** planilha.

**Ronaldo Dias:** Eu É,

**Naionara Ramos De Maceda:** Nem precisaria passar pelo cloud.

**Ronaldo Dias:** então o alerta consegue fazer chamada de outro serviço? Consegue, né?

**Naionara Ramos De Maceda:** Eu acho que

**Ronaldo Dias:** Eu lembro que tinha uns alertas que tgavam processos. Nunca fiz.

**Naionara Ramos De Maceda:** sim. Posso tentar que

**Ronaldo Dias:** Dá uma olhada. Não gasto um tempo infinito, mas dá uma olhada.

  
  

### **00:03:07**

  

**Ronaldo Dias:** Acho que pode ser um

**Naionara Ramos De Maceda:** aí se a gente fizer isso já pode retirar essa fase também ali da do cloud,

**Ronaldo Dias:** caminho.

**Naionara Ramos De Maceda:** né? Porque ele olha até a parte de de contrato, assinatura de contrato, aí já nem precisaria que ele passasse por essa etapa também.

**Ronaldo Dias:** Eh, o pessoal falou de contrato, assinats, eh,

**Naionara Ramos De Maceda:** Угуm.

**Ronaldo Dias:** se tu essas etapas, como tipo já são mais etapas mais finais pra gente tentar convencer mais gente a seguir. Eu acho que pode ser interessante, mas não coloca muito tempo que também foi um dos direcionais que a gente ouviu lá assim da gente fazer algo mais simples aqui, porque o futuro não tá não tá no consultor, o futuro vai tá na IA atendendo ali boa parte dos casos, né? Então essas mecânicas que a gente tá querendo fazer aqui é é mais curto prazo, né? Então até um ponto Candarefas que tão ali do do backoffice tem atividades que seriam paralelizáveis, tipo você e aatura em conjunto?

**Kauan Takeda:** Tem eh tem uma que tá em tudo aí.

**Ronaldo Dias:** Tem,

**Kauan Takeda:** Eh, já fala agora já dessa aqui tá tá é

**Ronaldo Dias:** pode ser, pode ser. Coisas a gente revê o plano depois

  
  

### **00:04:14**

  

**Kauan Takeda:** aquela

**Naionara Ramos De Maceda:** Deixa eu abrir esse essa história aqui paraa gente poder ter a visão completa.

**Kauan Takeda:** de

**Ronaldo Dias:** aqui.

**Naionara Ramos De Maceda:** Não, essa aqui não.

**Kauan Takeda:** roxinha. É. Eh,

**Naionara Ramos De Maceda:** Isso.

**Kauan Takeda:** a que tá in é aquela lá que a gente falou eh que era as abas,

**Ronaldo Dias:** Ah, rota é por aba,

**Kauan Takeda:** cada aba tem um URL,

**Ronaldo Dias:** né?

**Naionara Ramos De Maceda:** Hum. Sim.

**Kauan Takeda:** sabe?

**Naionara Ramos De Maceda:** Beleza, eu vou puxar essa então.

**Kauan Takeda:** Eu acho que essa é paralelizável. Tem que ver que tem abas que são específicas, por exemplo, de eh sei lá, de um produto, eu não lembro qual que era produto que passa com acho que seguras, né? as seguras fizeram umas abas específicas para eles. Eh, eu acho que seria interessante também colocar ali, né, uma umas arrel para eles.

**Ronaldo Dias:** é o concretamento de uniforme entre todas as abas, né?

**Kauan Takeda:** É, talvez usar já o nome da, não sei se todas as abas t um nome, mas deve ter.

  
  

### **00:05:09**

  

**Ronaldo Dias:** Ah, eu acho que ainda

**Naionara Ramos De Maceda:** Senti uma trad de você e o e do Mateus, né, falando sobre isso ou eu tô enganada?

**Kauan Takeda:** recente.

**Naionara Ramos De Maceda:** Acho que sim.

**Kauan Takeda:** Se eu acho que era de steps,

**Naionara Ramos De Maceda:** Ah, tá confundi.

**Kauan Takeda:** a gente vai conversar sobre steps.

**Naionara Ramos De Maceda:** Beleza.

**Kauan Takeda:** É que foi um monte de nome ali,

**Naionara Ramos De Maceda:** Oi.

**Kauan Takeda:** né?

**Naionara Ramos De Maceda:** Aí eu vou já passar.

**Ronaldo Dias:** Boa,

**Naionara Ramos De Maceda:** Deixa eu dar um refresh

**Ronaldo Dias:** boa. E aí, N? Não sei o que você acha, tá? eh se é paralelizável o seu trabalho ali dessas duas frentes.

**Naionara Ramos De Maceda:** aqui.

**Kauan Takeda:** Ч.

**Ronaldo Dias:** Não, o que eu ia sugerir é, eu acho que eh finalizamos uma e iniciamos outra, mas se for tipo, bota no cloud, bota ele para trabalhar aí,

**Naionara Ramos De Maceda:** É, vai ser isso.

**Ronaldo Dias:** não.

**Naionara Ramos De Maceda:** Essa aqui tá no Cloud. Essa aqui também. Yeah.

  
  

### **00:05:58**

  

**Naionara Ramos De Maceda:** trabalha para mim hoje.

**Ronaldo Dias:** fechou. E calma, é, a primeira parte ali você já tá bem avançado já, né? Você já tá, já tá em validação,

**Kauan Takeda:** Aham. É, ele, na verdade,

**Ronaldo Dias:** né?

**Kauan Takeda:** eu tinha mergeado e daí eu percebi que alguns steps não estavam batendo lá, que eu joguei no canal, né, Underline Customer lá.

**Ronaldo Dias:** Aham.

**Kauan Takeda:** Eh, os antigos não tm esse underline customer aí eu fiz com eles. Eu pensava que só em stage tava faltando, tipo, um leado, faltando os leads que eu testei, não conseguia um inteiro, mas na verdade é porque não tem esse step mesmo.

**Ronaldo Dias:** Não tem esse pattern no nome,

**Kauan Takeda:** Não existe isso.

**Ronaldo Dias:** né? A gente não, nos primeiros não tinha esse esse conceito

**Kauan Takeda:** E daí eu tô subindo um fix, tá ali para code review para tá em validation,

**Ronaldo Dias:** mesmo.

**Kauan Takeda:** mas depois desse essa daí vai pra dona. Então já vai dar para começar a usar a aba com o copiar link. Acho que é só isso. A aba com as tarefas copiar link e os status pende.

  
  

### **00:07:00**

  

**Ronaldo Dias:** Boa. Tem alguma restrição de acesso já ou já daria para liberar pro pro Lucas quando

**Kauan Takeda:** Eh,

**Ronaldo Dias:** tiver?

**Kauan Takeda:** restrição tá para comercial,

**Ronaldo Dias:** Ah, então ele já conseguiria ver, né?

**Kauan Takeda:** então é aí já dá para falar.

**Ronaldo Dias:** Legal.

**Kauan Takeda:** É só se for só ele dá para fazer uma comunicação lá com DM, né? Talvez.

**Ronaldo Dias:** Eu acho que

**Erika Miwa Takahama:** Eh, eu eu tô pendente,

**Ronaldo Dias:** sim.

**Erika Miwa Takahama:** não consegui fazer isso porque eu tava querendo fechar todas as telas, mas eu tô pendente de chamar ele e a Ana para mostrar como que vai ficar a versão final. Eh, posso tentar chamar eles hoje à tarde e aí já mostro tudo e eu mostro como que vai ficar essa V0, essa V0 V1 de checklist, só que aí eu já explico como que é o funcionamento

**Kauan Takeda:** Aham.

**Erika Miwa Takahama:** lá.

**Kauan Takeda:** Pode ser. Daí em produção já vai, já deve estar para tarde, deve tá quem quiser mostrar em produção mesmo.

**Erika Miwa Takahama:** Que horas? Mas eu não se acho que eu

**Kauan Takeda:** Ah,

**Erika Miwa Takahama:** sobro.

**Kauan Takeda:** eu acho que a a Naí aprovando se ela acha que tá tudo OK, já sobe agora.

  
  

### **00:08:01**

  

**Erika Miwa Takahama:** Deixa eu tentar chegar pegar bem a agenda deles. Eu só conseguiria falar com eles às 4 horas. Bom, mas acho que não tem problema. Como achar só o checklist mesmo?

**Ronaldo Dias:** É, é informação extra. Se eles não preencherem o,

**Erika Miwa Takahama:** É,

**Ronaldo Dias:** se eles usarem ou não usarem pro curto prazo, não muda.

**Erika Miwa Takahama:** é.

**Ronaldo Dias:** Mas se eles usarem, é, provavelmente acho que traz uma vantagem para eles ali,

**Erika Miwa Takahama:** Uhum.

**Ronaldo Dias:** né?

**Erika Miwa Takahama:** É,

**Ronaldo Dias:** Já tem o link certinho para onde

**Erika Miwa Takahama:** então, eh,

**Ronaldo Dias:** cai.

**Erika Miwa Takahama:** eu acho que vale então a comunicação lá no canal que aí não sei quem que vocês querem puxar, Kauan, eh, porque aí eu só complemento que eu vou puxar eles à tarde e fazer o a visão

**Kauan Takeda:** Tá.

**Erika Miwa Takahama:** completa.

**Kauan Takeda:** Qual canal é o do isso mesmo.

**Ronaldo Dias:** Pode mandar no releases,

**Erika Miwa Takahama:** É,

**Ronaldo Dias:** aí a gente marca eles.

**Kauan Takeda:** Como aqui para

**Ronaldo Dias:** O Lucas Alves.

**Erika Miwa Takahama:** desculpa,

**Kauan Takeda:** mim?

**Ronaldo Dias:** Alves.

  
  

### **00:08:50**

  

**Ronaldo Dias:** Acho que é Lucas Alves.

**Kauan Takeda:** Teria um canal, outro canal.

**Erika Miwa Takahama:** então eu ia falar naquele Bem,

**Kauan Takeda:** Что?

**Erika Miwa Takahama:** rollout, mas eu nem sei se já tá faz sentido mostrar ali ainda

**Kauan Takeda:** Nova arkitetura aí, novos

**Erika Miwa Takahama:** porque as outras tarefas de comercial o Renan anunciou lá.

**Kauan Takeda:** perfis.

**Erika Miwa Takahama:** Eh, talvez seja bom dar um cross pot lá e colocar lá também.

**Ronaldo Dias:** É, estamos dois. Acho que bom vai fazer isso.

**Erika Miwa Takahama:** É. M.

**Kauan Takeda:** É Bruno, né? Tá aí. Daí essa que tá em desenvolvimento, que é a tarefa do a primeira primeira etapa ali de que escolher a proposta. Eh, tá andando e Claudin tá fazendo.

**Ronaldo Dias:** Ja.

**Kauan Takeda:** Daí eu vou fazer dessa forma que a Érica colocou lá com os acorde e tals.

**Ronaldo Dias:** Boa. E tá reaproveitando mesmo mesmo bloco ali do componente da outra tela. Calma o Ah,

**Kauan Takeda:** Aham. Todo os dois vai ser praticamente a maior parte dessa tarefa,

**Ronaldo Dias:** legal.

**Kauan Takeda:** na verdade, é adaptar para adaptar não é é fazer a parte de botão concluir eh essas lógicas atualizar quando concluí atualizar sozinho,

  
  

### **00:10:17**

  

**Ronaldo Dias:** Sim.

**Kauan Takeda:** né? Que vai funcionar para todas as tarefas. Na verdade, essa é a grande parte da tarefa.

**Ronaldo Dias:** Só não se esquece que o escolher proposta no componente antigo, ele também tá concluindo step, só para não ficar ação duplicada, porque se você colocar o botão concluir e ele clicar em escolher oferta e for exatamente o mesmo componente, ele vai ter esse comportamento e já dar o complete no step.

**Kauan Takeda:** Boa. E tem um outro ponto que antes a gente tava bloqueando pela etapa, era no máximo até a etapa de análise e formalização. A gente continua com esse bloqueio para eu concluir,

**Ronaldo Dias:** Isso.

**Kauan Takeda:** porque vai ficar uma coisa específica para essa tarefa. Acho que não precisa mais,

**Ronaldo Dias:** Enquanto não tem o reabrir,

**Kauan Takeda:** né?

**Ronaldo Dias:** não precisa. Depois que tiver,

**Kauan Takeda:** Tá.

**Ronaldo Dias:** pode ser que a gente precise.

**Kauan Takeda:** Daí o reabrir talvez fique bloqueado,

**Ronaldo Dias:** Talvez. É, talvez a gente tá ter reabrir.

**Kauan Takeda:** tá? Beleza. Era isso dessa.

**Naionara Ramos De Maceda:** Eh, ontem eu consegui fechar alguns alguns cardios antigos que a gente tinha como débito técnico, já que já não faziam mais sentido. Essa kit previu algumas coisas da Zorro também. Aí eu fechei, já deu uma limpadinha lá no na história de débitos. E é isso. Что?

**Ronaldo Dias:** Boa, show de bola,

**Kauan Takeda:** Fechamos.

**Ronaldo Dias:** galera. Mais recadinhos, mais algum ponto?

**Naionara Ramos De Maceda:** Что?

**Ronaldo Dias:** M.

**Naionara Ramos De Maceda:** Minha

**Ronaldo Dias:** Boa.

**Naionara Ramos De Maceda:** parte.

**Ronaldo Dias:** Então, valeu,

**Kauan Takeda:** Três.

**Ronaldo Dias:** turma. B de semana aí para vocês.

**Kauan Takeda:** Valeu, gente.

**Ronaldo Dias:** Se eu não falar mais com vocês.

**Erika Miwa Takahama:** Valeu,

**Naionara Ramos De Maceda:** Então, pessoal, até mais. Ciao.

**Ronaldo Dias:** Tchau.

**Naionara Ramos De Maceda:** Ciao.

  
  

### **A transcrição foi encerrada após 00:12:18**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr