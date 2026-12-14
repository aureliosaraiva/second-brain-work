# ð Observações  

 mai. 8, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MDhUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?usp=drive_web&tab=t.mucihjohlb33) 

  
  

### Resumo

Revisão do incidente Serasa com impacto operacional e alinhamento da estrutura técnica dos novos serviços.  
  
**Análise do Incidente Serasa**  
A exclusão indevida de um logon de produção causou falhas operacionais críticas nos serviços de biometria e documentoscopia. O acesso para deleção de logons será restrito a líderes.  
  
**Atualizações Técnicas e Conexões**  
A equipe implementou o módulo de captura biométrica e definiu o uso do BFF do monorepo como proxy para o Mini App. A decisão foca na manutenção do padrão arquitetural.  
  
**Mitigação e Ajustes Futuros**  
O time revisará as permissões de produção e unificará os logons do Serasa em CPFs estáveis. O diagnóstico da biometria via WhatsApp seguirá para resolução pelo time de Components.

  
  

### Próximas etapas

  - \[O grupo\] Revisar Configuração: Realizar revisão na tarefa MFE de configuração que está aguardando retorno.
  - \[Gustavo Akira Uekita\] Conversar Back Test: Falar com Guiderp e Gui para verificar a possibilidade de realizar o back test internamente.
  - \[Gustavo Akira Uekita\] Documentar Scripts: Colocar scripts de download de relatórios e documentos na documentação para armazenamento.
  - \[O grupo\] Revisar Thread: Analisar a thread de discussão sobre a nova abordagem de BFF proxy no monorepo.
  - \[O grupo\] Trocar Template: Trocar o template do WhatsApp devido ao problema de categorização como marketing.

  
  

### Detalhes

  - **Incidente de Produção Serasa (Exclusão de Logon)**: Ocorreu uma interrupção nos serviços do Serasa na Creditas, das 15h30 até aproximadamente 17h50, devido à exclusão do logon de produção por um funcionário interno ([00:01:19](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.6qf6o8npp887)). A causa raiz foi que um log de produção, usado para credenciais de chamadas de API, foi deletado por engano, resultando em 100% de erros em chamadas para o Serasa, o que afetou biometria e documentoscopia, entre outros serviços ([00:02:10](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.cwyebzw7u1jf)). O cache no Redis ajudou a salvar a situação por um tempo, mitigando perdas iniciais ([00:03:23](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.i37zvb47tskl)).
  - **Impacto e Mitigação do Incidente Serasa**: A exclusão do logon causou perda financeira e de clientes, resultando em aumento do Custo de Aquisição de Clientes (CAC) e custos adicionais devido à necessidade de recontatar clientes recusados pela biometria ([00:06:41](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.4olshelmx9d2)). Foi levantada a questão de que o logon estava vinculado a um funcionário que não estava mais na Creditas, e o acesso para apagar o logon deve ser limitado apenas a líderes de alto nível ([00:03:23](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.i37zvb47tskl)). O Serasa exige a vinculação a um CPF responsável pela integração, o que é uma limitação da própria Serasa ([00:05:32](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.kug4afo8u9pk)).
  - **Problemas com Biometria via WhatsApp**: Além do Serasa, houve problemas com a biometria via WhatsApp, pois o template foi novamente categorizado como "marketing" ([00:06:41](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.4olshelmx9d2)). Essa recategorização pode impedir ou dificultar o envio de mensagens pelo WhatsApp, causando problemas de fluxo de trabalho ([00:07:49](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.p3g1ygfgtfkq)). Foi decidido que o diagnóstico da situação seria encaminhado ao time de Components para resolução, dado o alto volume de trabalho deles ([00:06:41](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.4olshelmx9d2)).
  - **Acompanhamento de Tarefas e Refinamento de Estruturas**: Thiago Lobo Da Silva finalizou tarefas relacionadas a "Stroviers" e preparou as \*tasks\* para refinamento, planejando o trabalho até às 8h30 do dia atual para compensar o dia anterior ([00:08:59](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.t5omxy2rl9if)). Luiz Morais enviou para produção o módulo \*biometric capture\* e migrou variáveis de ambiente, além de enviar para \*code review\* a configuração dos \*code owners\* e um \*endpoint\* para limpeza de cache de tokens ([00:10:21](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.u9fbe9bdwae)). Gustavo Akira Uekita criou o MFE (Micro Frontend) e está aguardando revisão, além de estar conversando sobre a possibilidade de fazer um \*back test\* internamente para facilitar a obtenção de CPFs ([00:12:11](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.h9v8c95eefi6)).
  - **Alinhamento da Conexão Mini App e BFF**: Luiz Morais explicou a estrutura de conexão entre o MFE e o \*package\* do módulo, destacando que as configurações do MFE permitem a conexão com o orquestrador ([00:13:49](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.f6kwguwpxay1)). A abordagem recomendada é usar o BFF do monorepo como um \*proxy\* para o BFF existente, em vez de apontar o \*client\* do Mini App diretamente para o BFF ou bater no GraphQL, mantendo assim o padrão do projeto ([00:16:56](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.gj0u6h5l3bck)). Foi enfatizado que este \*proxy\* não deve repetir a lógica de negócios do BFF existente, respeitando o princípio da responsabilidade única ([00:18:07](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.yfey4lpn9fxc)).
  - **Medidas de Mitigação Futura para Logons do Serasa**: Em resposta ao incidente, o Serasa fará uma pesquisa dos CPFs vinculados aos logons para que a Creditas possa unificar ou vincular o logon a um CPF mais estável, como o de Aurélio ou de um líder, para mitigar futuras ocorrências ([00:18:07](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.yfey4lpn9fxc)). Essa vinculação de logon não é frequentemente alterada, mas é importante garantir que o responsável tenha as permissões necessárias ([00:19:47](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.uyrf548vw11f)). Além disso, o Serasa informou que os alarmes de integração que a equipe recebe não são diferenciados por cliente e devem ser ignorados, sendo mais confiável o monitoramento via WhatsApp e pela página de status do Serasa ([00:21:13](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.omoql0i9nyia)).
  - **Resolução do Incidente e Próximos Passos**: O incidente resultou na necessidade de criação de um novo logic flow, exigindo que solicitações de logon passem pelo líder de fraude ([00:24:01](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.1u0v6so4zir9)). O time de Components irá redigir o \*postmortem\* do incidente, e a Creditas está revisando quem tem permissão para deletar itens em produção ([00:22:32](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.i5dakdnilwao)). Gustavo Akira Uekita está ajudando a calcular os danos causados à originação, e a equipe provavelmente terá que trocar o \*template\* do WhatsApp devido a problemas de categorização ([00:24:01](https://docs.google.com/document/d/1G7tQ7MK_Cze4-W-GvaxuGPxUeeNy30LIXrDjhnErNOk/edit?ouid=108913238464406425154#heading=h.1u0v6so4zir9)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=byYQO6HLNtlqjgSkkR7vDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 8 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Ah, bom dia, Thaago. Onde  
**Thiago Lobo Da Silva:** Opa, agora tô te ouvindo. E aí, beleza? Bom  
**Gustavo Akira Uekita:** é?  
**Thiago Lobo Da Silva:** dia.  
**Gustavo Akira Uekita:** E aí, como foi a mudança?  
**Thiago Lobo Da Silva:** Ah, até que foi tranquilo, mas é cansativo, né? Entendi.  
**Gustavo Akira Uekita:** É, não tem jeito não. Mudança cansativa, não.  
**Thiago Lobo Da Silva:** É assim mesmo.  
**Gustavo Akira Uekita:** Uhum.  
**Thiago Lobo Da Silva:** Mas deu tudo certo.  
**Gustavo Akira Uekita:** Graças a Deus.  
**Thiago Lobo Da Silva:** Graças a Deus.  
**Luiz Morais:** Bom dia, pessoal.  
**Gustavo Akira Uekita:** Bom dia, Luiz.  
**Thiago Lobo Da Silva:** Bom  
**Luiz Morais:** tava contando Thago aí a pepino.  
**Gustavo Akira Uekita:** Ah, não.  
**Thiago Lobo Da Silva:** dia,  
**Gustavo Akira Uekita:** Eu tava perguntando sobre a mudança dele de ontem.  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** Vamos começar com uma coisa leve, gente. Cara, eu tava trabalhando até 7 horas, 8 7 horas da noite ontem. Nossa senhora, que dor de cabeça. Ontem foi punk.  
   
 

### 00:01:19

   
**Gustavo Akira Uekita:** Eh,  
**Thiago Lobo Da Silva:** Nossa, eu vi lá.  
**Gustavo Akira Uekita:** Thaago.  
**Thiago Lobo Da Silva:** É, atualiza, atualiza  
**Gustavo Akira Uekita:** Eh, então, opa,  
**Thiago Lobo Da Silva:** aí.  
**Gustavo Akira Uekita:** bom dia, Erica.  
**Erika Miwa Takahama:** Bom dia,  
**Luiz Morais:** Bom dia,  
**Gustavo Akira Uekita:** Então, o que que aconteceu ontem, galera? Ontem a gente teve eh o Serada fora do ar, entre aspas, ontem, né? Eh, durante a 3:30 até umas 5:50, eu acho que foi quando retornou, mas não foi culpa do Sera, tá? Vamos deixar bem claro, não é culpa do Serasa. O que que aconteceu ontem? Ontem foi culpa da nossa inf da de do nosso lado humano, né? Eh, em relação a que um dos funcionários aqui dentro da Creditos,  
**Luiz Morais:** Nossa,  
**Gustavo Akira Uekita:** não vou citar nomes,  
**Luiz Morais:** não truste, não truste.  
**Gustavo Akira Uekita:** não trust,  
**Luiz Morais:** Fala logo aí para ninguém ficar  
**Gustavo Akira Uekita:** mas não vou citar quem não foi trusth, não foi time de components,  
**Luiz Morais:** pensando.  
   
 

### 00:02:10

   
**Gustavo Akira Uekita:** vamos deixar bem claro, alguém aqui dentro da Creditas deletou o nosso logum de produção do Serasa.  
**Luiz Morais:** Só  
**Gustavo Akira Uekita:** O log de produção que a gente tá que a gente usa é o que a gente usa as credenciais para fazer as chamadas de apoasa.  
**Luiz Morais:** isso.  
**Gustavo Akira Uekita:** Sem ele a gente não tem acesso à biometria, documentoscopia, nãoia nada que o ceros nos oferece, certo? Então, a gente chama, ontem eu vi, eu alertei o pessoal, né, que eu chamei o time de compon os monitores tinham pegado que a gente tava com 75% de erros nas chamadas para peitar, aí subiu para 100%. Aí depois foi foi indo para outros serviços do CERS. Antes era só biometria consignada, depois foi biometria transacional, depois cadastral, depois do documentos copiar digital.  
**Luiz Morais:** Agora eu não entendi porque 70, porque não foi de  
**Gustavo Akira Uekita:** Ah, é por causa que o token,  
**Luiz Morais:** vez.  
**Gustavo Akira Uekita:** lembra que o o nosso Reds, o Red salvou durante um bom  
**Luiz Morais:** Hum.  
**Gustavo Akira Uekita:** tempo.  
**Luiz Morais:** A sorte, o pod que tava com cash lá. Deu bem,  
   
 

### 00:03:23

   
**Gustavo Akira Uekita:** Aham.  
**Luiz Morais:** né,  
**Gustavo Akira Uekita:** O o pode o cachê salvou nós por um bom tempo, porque assim,  
**Luiz Morais:** cara?  
**Gustavo Akira Uekita:** mas também foi até uma hora.  
**Luiz Morais:** Nessas horas a resiliência. Nessas horas a resiliência ajuda.  
**Gustavo Akira Uekita:** Não, eh, salvou muito, tipo, salvou muito dinheiro também. Mas assim,  
**Luiz Morais:** นะ  
**Gustavo Akira Uekita:** eh, com isso, eh, a gente foi fazer algumas reuniões com ceras para entender o que aconteceu, né? Descobrir quem foi, ã, o que que aconteceu realmente, por que que tem tanta gente que pode apagar logum? Não acredito. Também é outra questão. Isso para mim só tinha que ter tá na mão de chefe, chefe diretriz. Tá maluco,  
**Thiago Lobo Da Silva:** Chefe de estado.  
**Gustavo Akira Uekita:** chefe de estado. Porque assim, o que que aconteceu? Já que a pessoa não sabia o que que acontecia,  
**Thiago Lobo Da Silva:** Okay.  
**Gustavo Akira Uekita:** se apagasse, ela apagou. E como era revinculado a um funcionário que já não tá mais na Creditas a o logon, então meio que ela falou assim: "Ah, tá, essa pessoa não trabalha mais aqui, vou apagar o logom dela".  
   
 

### 00:04:37

   
**Gustavo Akira Uekita:** sem conversar com a gente antes, porque não faz sentido apagar logo no em lugar de terceiro sem dar uma conversada com a  
**Luiz Morais:** É, aí melhor deixar quieto.  
**Gustavo Akira Uekita:** gente.  
**Luiz Morais:** Onde é melhor deixar quieto as coisas do que saud  
**Gustavo Akira Uekita:** É por isso que a gente falou assim, não vou citar nomes, não vou certar times. Eh, foi erro interno aqui, não foi trust e não foi components. A gente nem tem acesso, na verdade.  
**Thiago Lobo Da Silva:** Que bom.  
**Gustavo Akira Uekita:** Esse é outro portal.  
**Luiz Morais:** Graças a Deus ter uma hora dessa  
**Erika Miwa Takahama:** Eh,  
**Gustavo Akira Uekita:** Uma hora dessa  
**Luiz Morais:** aí.  
**Erika Miwa Takahama:** teve uma coisa que aconteceu em C,  
**Gustavo Akira Uekita:** aí.  
**Erika Miwa Takahama:** foi bem parecida com isso, que a pessoa saiu do Acreditas e aí tiraram o acesso porque tava com o e-mail dela diretamente. Eh, eu lembro que na época a gente tinha sugerido de tentar usar um e-mail mais genérico de tipo você dá equipe. Não poderia ser aqui também?  
**Gustavo Akira Uekita:** Não, por causa que vincula com CPF.  
**Erika Miwa Takahama:** Putz. Tá.  
   
 

### 00:05:32

   
**Gustavo Akira Uekita:** Eu falei,  
**Luiz Morais:** Acho que da Serasa,  
**Gustavo Akira Uekita:** vamos colocar o Sérgio,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** gente.  
**Luiz Morais:** Deve ser o erro da Serasa.  
**Gustavo Akira Uekita:** Vou pedir pro dono da empresa.  
**Luiz Morais:** Aí serasa deveria ter pensado nisso, né?  
**Gustavo Akira Uekita:** Isso é o é limitação do próprio Sero, tá gente? Ela elas nos obrigam a colocar um CPF vinculado para ser responsável pela integração. Tanto que eu sou um dos CPFs que é responsável. Eu sou responsável pela segunda integração que é o logon de BRF. Por isso que não caiu a documentoscopia manager.  
**Erika Miwa Takahama:** Será que deveria ser tipo Aurélio responsável?  
**Gustavo Akira Uekita:** É bem possível, porque assim, tem eh a gente tem que levar em consideração, pode ser que alguma pessoa saia, pode ser que, sei lá, por algum motivo tenha acontecido algum erro no meio do processo, que assim, eu acho que nunca vão apagar o orios do Aurélio,  
**Erika Miwa Takahama:** Eu também acho que não, né? Mesmo que nossa, batei até em madeira aqui. Tr. Mesmo que ele saísse da acreditas, eu acho que ninguém ia tocar assim, sabe?  
   
 

### 00:06:41

   
**Erika Miwa Takahama:** Não,  
**Gustavo Akira Uekita:** na madeira porque parte da madeira.  
**Erika Miwa Takahama:** ele não vai sair.  
**Gustavo Akira Uekita:** Mas assim, eh, ontem foi uma questão com a gente teve duas questões ontem, tá, pessoal? Uma foi a questão dessa do Serasa que caiu 100%. A gente perdeu muito dinheiro e a gente perdeu também muita gente que queria fazer por causa que aí ficou retentando biometria, aí eles foram recusados, aí a gente vai ter que contatar de novo. Aumenta CAC, aumenta custo. Eh, e a gente também teve problemas com nosso biometria via de WhatsApp por causa que nosso template foi recategorizado de novo como marketing. Esse negócio de marketing é.  
**Thiago Lobo Da Silva:** O,  
**Gustavo Akira Uekita:** Aham.  
**Thiago Lobo Da Silva:** o Twitter.  
**Gustavo Akira Uekita:** É, é, eu já conversei com components, eles vão fazer isso pra gente, porque eu eu falei assim, eu vou fazer só o diagnóstico e vou mandar para Compon. Componentes faz isso. Eu nem devia estar fazendo diagnóstico,  
**Luiz Morais:** Что?  
**Gustavo Akira Uekita:** mas a gente faz para ajudar o time de componentes. Time de componentes é duas pessoas para muita coisa.  
   
 

### 00:07:49

   
**Gustavo Akira Uekita:** Então a gente dá uma a gente dá uma  
**Thiago Lobo Da Silva:** né?  
**Gustavo Akira Uekita:** ajuda.  
**Thiago Lobo Da Silva:** Eu lembro que quando tava em Autofim, isso aconteceu eh numa semana assim, frequentemente, recategorizaram para marketing e aí fica comissão,  
**Gustavo Akira Uekita:** Sim.  
**Thiago Lobo Da Silva:** né?  
**Gustavo Akira Uekita:** E às vezes nem envia pro WhatsApp quando fica como espanha.  
**Thiago Lobo Da Silva:** Não sei se acho que tem como sim, mas seria bom se ele tivesse um indicador, né?  
**Gustavo Akira Uekita:** Então,  
**Thiago Lobo Da Silva:** Porque lá no a gente tem a resposta se vai com authentication ou marketing, né? Se eles pudessem transparecer isso pra gente para facilitar o diagnóstico para todo mundo, né? Então até até para o fim assim ficaria lá, poxa, tá acontecendo erro no link porque não chegou. Acessa esse dash aqui e vê o indicador, né?  
**Gustavo Akira Uekita:** É que até eu descobri isso, na verdade. Depois eu vou mostrar para vocês como dá pra gente analisar isso. São logs temporários dentro do Hermes,  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** então eles desaparecem muito rápido. Eh, tanto que eu mostrei pro, eu mandei o link pro Gabriel ontem, ele não consegue mais ver.  
   
 

### 00:08:59

   
**Gustavo Akira Uekita:** Então, eh, isso são diagnósticos que a gente tem que fazer normalmente, manualmente, e a gente tem que ficar no live tail. Então é bem chatinho também,  
**Thiago Lobo Da Silva:** Não persiste nada.  
**Gustavo Akira Uekita:** não. Eh, tanto que tem os os códigos da Ted nem ficam salvos na maioria do tempo, que o código de erro que a gente tá tomando agora é o 6349. Mas isso aí acontece, pessoal. Acho que a gente vou paraa da Vocês estão conseguindo ver minha tela boa?  
**Luiz Morais:** Sim.  
**Thiago Lobo Da Silva:** Então isso boa. Eu finalizei ontem à noite esse aí do Stroviers.  
**Gustavo Akira Uekita:** Tiago.  
**Thiago Lobo Da Silva:** Eh, finalizei algumas tarefas ali que que a SK me ajudou a montar, né, mas ela se gran granular granularizou demais.  
**Gustavo Akira Uekita:** M.  
**Thiago Lobo Da Silva:** Então eu eh já montei as tesques lá e vou deixar em a gente passar pro refinamento, tá pessoal? Eu vou colocar um link aí no no card docard aí do do suporte que eu coloquei, mas imagino que seja muito próximo do que do que foi feito também na biometria V2, né? Então,  
**Luiz Morais:** tá cortando só para  
   
 

### 00:10:21

   
**Thiago Lobo Da Silva:** e aí hoje de manhã eu peguei, hã,  
**Luiz Morais:** mim.  
**Thiago Lobo Da Silva:** ah, desculpa, é minha rede, pessoal, não tô com Wi-Fi aqui ainda, tô no 5G, então sorry, mas vou colocar o link aí e hoje de manhã peguei atualizar unificar a collection do post, mandei para para fazer. Hoje também eu vou até às 8:30, tá? Porque compensar as horas de ontem, então qualquer coisa que precisar fazer ou analisar aí pode me mandar.  
**Gustavo Akira Uekita:** L  
**Luiz Morais:** Ontem eu mandei paraa produção primeiro primeiro card aí de criar módulo. criar módulo do edit. Eh, tem um tod dele porque pode se alongar po dele sobre ele. Eh, na verdade eu preciso criar o hábito de falar todo, né? Eu criar módulo, que é o package do mini app de biometric capital. Eh, lembrando que já existia um biometric e criamos um biometric capture para não dar conflito. Eh, depois eu fiz esse ã esse de cima aí que foi migrar as variáveis de ambiente, tá? Code review ainda para o de biometria biomet capture. Ah, acabei de enviar essa outra tesca aí de configurar os codeers do edit de biometria também do novo mono e ontem eu entrei na cal, a estava tendo aquele incidente lá do Cerasa, aquele falou mais cedo, e estavam aguardando a limpeza do cash.  
   
 

### 00:12:11

   
**Luiz Morais:** Então, a gente tinha conversado nessa ideia de criar esse end point paraa limpeza de cash. acabou voltando rápido, mas a gente concordou que ainda assim seria importante criar esse end point paraa limpeza de cash de tokens e eu enviei ali para code review já. Ahã vou puxar uma tesque acabei de enviar essa penúltima aí para code review. Até então, tudo tranquilo, sem impedimentos. Só tem esse voz dele, mas é mais para informação de vocês. Não chega a ser nenhum impedimento.  
**Gustavo Akira Uekita:** Muito bom. Eh, basicamente ontem eu coloquei para criar o MFE novo no menu Rle, que essa parte de configuração, o Luiz fez a parte do package, que vai ficar a parte de e de client. Eh, esse cara aqui ainda tá esperando revisão, tá, pessoal? Então, vocês puderem dar uma revisada. Eu fiz algumas atualizações depois que o Luiz fiz fez os comentários dele, mas ontem foi realmente um dia bem corrido. É, esse aqui tá em confle por causa que eu tô eu vou conversar com Guiderp, com Gui para ver se a gente pode fazer o back test do nosso lado, por causa que depender de pra gente pegar CPF da base que auto que auto e home fez antigamente é um parto.  
   
 

### 00:13:49

   
**Gustavo Akira Uekita:** F.  
**Luiz Morais:** Não, eh, seria bom até ter esse back test do nosso lado e ter esses scripts tudo armazenado, documentado. Não sei se eu, nem que seja num num drive, porque eh essas iniciativas que a gente tava falando do OCR futuramente, esse back test aí pode servir, né?  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** Aleluja.  
**Gustavo Akira Uekita:** Faz sentido. Eu já eu já tenho os scripts tanto de baixar essas baixar fazer os relatórios. Depois eu coloco em algum, eu acho que eu vou colocar em document porque faz mais sentido. Então cript para fazer baix baixar documento em documente, fazer algumas questões documento. Eh, e por fim, eu puxei essa hoje de manhã, que é conectar o edit ao seu pack de módulo, que é basicamente fazer a conexão entre o as configurações e o próprio MF. Beleza, pessoal? da isso pós  
**Luiz Morais:** Se eu tenho que ele pós dele, eu falei, ó, como a falou aí, eh, tem as configs do MFE que é da primeira testa aqui que ele fez. tem a o módulo também chamado de package, que é a segunda parte que eu fiz, e tem essa parte que conecta uma coisa na outra.  
   
 

### 00:15:29

   
**Luiz Morais:** Essas configes é basicamente para o orquestrador se conectar com o MF. Tudo do nosso, eu tô contextualizando, tá?  
**Gustavo Akira Uekita:** Угуm.  
**Luiz Morais:** tudo do nosso nossos mini apps, mini eh microfrontend fica dentro do módulo. E aí que vem o o ponto que eu preciso trazer para vocês. Nós tínhamos ventilado, que tem uma parte que divide para UI, a gente coloca um diretório de UI e outro diretório de client. Nós temos ventilado apontar o diretório de client direto pro nosso BFF. Eh, na implementação tem um validador que acusa isso como antipáter, então ele exige, eh, a gente poderia até burlar, mas ficaria obviamente como sujeira e detectando um antipadrão lá, mas ele exige que o client aponte para o app do BFF, que na estrutura normal do mono novo, ele esse BFF F, ele tem um CF, se CF, é onde fica as regras, e ele tem também um gate, que é onde aponta pro graphic. Só que nós não vamos fazer o gráfico agora devido o alto custo. Eh, abri uma tradhor abordagem e também para Aurélio, eh, Eduardo Costa, todo mundo que tá atuando aí no Monorrep também, ficar ciente.  
   
 

### 00:16:56

   
**Luiz Morais:** A gente ficar alinhado com eles. Eh, depois vocês puderem dar uma olhada na trad, mas a abordagem, né,  
**Gustavo Akira Uekita:** Угуm.  
**Luiz Morais:** que tá sendo mais recomendada é usarmos esse BFF do mono como um proxy pro nosso BFF. Então, em vez de apontarmos do client do nosso Mini direto pro BFF, a gente vai apontar pro BFF do monorp encaminhar pro nosso BFF em vez de bater no grafel. Então, é importante deixar isso aí porque nos no quando formos migrar, principalmente a parte do clientso, a gente vai precisar seguir essa abordagem. Era isso. Dúvidas?  
**Gustavo Akira Uekita:** Não,  
**Luiz Morais:** Não,  
**Gustavo Akira Uekita:** é bem simples até.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** A gente só vai, em vez de a gente apontar direto, a gente só vai pegar o intermediário no meio do caminho.  
**Luiz Morais:** É isso.  
**Gustavo Akira Uekita:** É basicamente um  
**Luiz Morais:** F tá fazendo duas duas requests quando poderia ser uma,  
**Gustavo Akira Uekita:** próximo.  
**Luiz Morais:** mas futura vai ficar mais fácil de virar chave futuramente. Então  
**Gustavo Akira Uekita:** E e também mantém o padrão do projeto, né? Bom, a gente como é um projeto novo e também como fiz padronizar todos os  
   
 

### 00:18:07

   
**Luiz Morais:** isso  
**Gustavo Akira Uekita:** microfrontends, é bom a gente seguir o padrão que todo mundo tá seguindo também. É.  
**Luiz Morais:** aí. Quem for pegar, é recomendável criar um proxy que ele ele seja ele não não  
**Gustavo Akira Uekita:** Yes.  
**Luiz Morais:** fique repetindo o que vai fazer no nosso próprio BFF. que ele simplesmente encaminhe realmente a a chamada pro nosso BFF, em vez de criar de ter duas camadas de inteligência, tanto tanto no nesse monorrepo novo quanto no nosso, porque o nosso já tem regra, já tem tudo aqui. também tem um um diretório de CS que coloca as regras, mas não faz sentido a gente usar ele, senão a gente vai eh quebrar o princípio da responsabilidade Tá.  
**Gustavo Akira Uekita:** Sim. Beleza. Eu só tenho, só para contextualizar, ontem a gente teve aqueles problemas com Sera, etc. A gente ficou em reunião com o Serasa, na verdade. Então, a gente ficou em reunião com o Serasa desde 4, 4:30, eu acho, quando eles vieram o e-mail, eu fui ajudar o Gabriel, né, em relação a isso. Tanto que a gente conversou com eles, eles falaram sobre as questões, né, que quem tinha feito ou a exclusão, tanto que também a gente vai, eles ficaram de fazer uma pesquisa, né, pra gente de quais CPFs estão vinculados aos logõons que a gente tá usando atualmente.  
   
 

### 00:19:47

   
**Gustavo Akira Uekita:** Para quê? pra gente primeiro, se precisar unificar o CPF, ou seja, deixar num CPF responsável só, e também deixar num CPF que a gente que seja mais estável possível, por assim dizer. Eh, só para deixar o pessoal ciente, né, que a gente possivelmente vai fazer essas mudanças no futuro para não ocorrer mais isso. Vou mitigar bastante isso. Vou falar  
**Luiz Morais:** B, eh, a gente estava ventilando deixando o CPF mais como de Aurélio,  
**Gustavo Akira Uekita:** isso.  
**Luiz Morais:** mas talvez fosse interessante também além do dele colocar o do talvez ou do do líder ou do do Henrique para facilitar Tá, né? Sen não pode que era uma dependência muito grande  
**Gustavo Akira Uekita:** É, o logum não é uma coisa que a gente mexe,  
**Luiz Morais:** externa.  
**Gustavo Akira Uekita:** deu para observar. Eu acho que tá tudo bem deixar bem acima, mas eh é que eu não sei se dá para vincular dois CPFs no mesmo logo.  
**Luiz Morais:** Hum.  
**Gustavo Akira Uekita:** Também tem essa tem essa eh amarra entre aspas com cerosa,  
**Luiz Morais:** É. Então, nesse  
**Gustavo Akira Uekita:** mas mas concordo se deixar com o líder também,  
**Luiz Morais:** caso,  
   
 

### 00:21:13

   
**Gustavo Akira Uekita:** se puder deixar com o líder também é ótimo, porque aí a gente tem permissão de aumentar, diminuir qualquer coisa.  
**Luiz Morais:** dá um problema. Aurélio tá lá no horário, o como é que se diz? Fuso horário dele já tá dormindo lá.  
**Gustavo Akira Uekita:** É, é realmente. Ã, e o Seras também deu uma devolutiva sobre os e-mails, tá, pessoal, que tá chegando pra gente. Ã, eles não tão diferenciando esses alarmes por eh por cliente. Então, meio que a gente tá recebendo alerta que era para ir para outras  
**Luiz Morais:** Você  
**Gustavo Akira Uekita:** instituições. Então, neste momento, aquilo ali é inútil. Com i maiúsculo, é inútil.  
**Luiz Morais:** tiveram coragem de confessar isso.  
**Gustavo Akira Uekita:** Só serve para confessar no meio da eu tenho o Gabriel e o Pitinho de prova. Eles falam no meio da reunião assim, não, isso daí é para outras instituições, a gente não tá fazendo diferenciação para instituição ainda. É um alerta geral. Eu falo assim, tá? Então quer dizer que se uma instituição fizer uma integração errada, eu vou tô eu vou ver os alarmes aqui do meu lado.  
   
 

### 00:22:32

   
**Gustavo Akira Uekita:** Eles falaram que é exatamente isso. Então a nossa recomendação foi ignorar isso. A recomendação deles foi literalmente ignorar isso, prestar atenção só nos no WhatsApp que porque tem  
**Luiz Morais:** profissional  
**Gustavo Akira Uekita:** vinculação via WhatsApp,  
**Luiz Morais:** S.  
**Gustavo Akira Uekita:** né, para fazer esses tipo de alarmes. E nos status blog que tem uma página de status lá do Seras. Eh, nem me diga. Eu eu ontem eu ontem cheguei na reunião querendo dar uma voadora no Ser porque eu pensei, pô, é culpa do Ser, certeza. O o Vitinho também pensou nisso, tipo assim, a gente já chega pensando que a culpa é Seraza, porque normalmente é, ontem não foi. Então, ontem eu dei braço perc, falei: "Não, tudo bem, acontece". Mas assim, eh eh o time lá de Components vai escrever o pósm do incidente. A gente não sabe exatamente como vai funcionar as consequências, etc. né, que tá tudo lá com o time de fraude, o diretor de fraude tá resolvendo isso. E a recomendação é que a a gente fique monitorando se não acontece mais isso, porque se acontecer de novo e vai ser bem é bem complicado.  
   
 

### 00:24:01

   
**Gustavo Akira Uekita:** E na verdade o que aconteceu ontem, a gente teve que criar um novo logiculou com o com o Víctor de o líder de fraude. Eu não sei como se chama os cargos na parte de negócios. Ele é tipo nosso, ele é ele é L do time de FR. Então, basicamente, se a gente precisar de alguma coisa em relação ao logom, a gente vai precisar pedir paraa fraude, que não é tão ruim, mas era melhor estar aqui dentro. Ah, e eles estão revendo quem pode deletar coisas em produção, porque eu falei, o todo mundo olhou meio, eh, tem muita gente por dentro para promodução, não pode não, senão a gente vai perder muita coisa. E depois eu vou eu tô ajudando o Gabriel também a calcular o os danos em relação à originação, etc. Mas isso a gente tá deixando mais para depois que tá com problema lá em Altofim com o WhatsApp. Eles estão então provavelmente a gente vai ter que trocar template hoje.  
**Thiago Lobo Da Silva:** Espera.  
**Gustavo Akira Uekita:** Boa pessoal, mais alguma coisa? Boa.  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** Um bom dia, um bom trabalho e tomara que essa e se estou.  
**Erika Miwa Takahama:** Semana que vem vai ser melhor.  
**Luiz Morais:** Verdade.  
**Gustavo Akira Uekita:** Tomara que vai fé.  
**Erika Miwa Takahama:** É isso.  
**Gustavo Akira Uekita:** Vamos ter fé. Vai, vai ficar tudo bem.  
**Erika Miwa Takahama:** É isso. Boa. Valeu, pessoal.  
**Gustavo Akira Uekita:** pessoal.  
**Luiz Morais:** Valeu, valeu,  
**Thiago Lobo Da Silva:** Valeu, pessoal.  
**Luiz Morais:** pessoal.  
**Thiago Lobo Da Silva:** Bom dia,  
   
 

### A transcrição foi encerrada após 00:26:02

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr