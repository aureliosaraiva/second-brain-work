# **ð Observações**  

 jul. 13, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MTNUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Pjs9JrVKGBDha68liB58pHMjzyd2mp9qw2lhpbK6Uns/edit?usp=drive_web&tab=t.dt51pmkqsza7) 

  
  

### **Resumo**

Reunião de alinhamento técnico abordando status de testes e correções no sistema de assinaturas e épicos.  
  
**Status dos Testes**  
Decidiu-se manter a tarefa de testes inalterada até a definição sobre o rollout de Crédito Consignado Bancário.  
  
**Ajustes de Assinaturas**  
Correções na assinatura automática do Click Sign estão em andamento e atualizações foram aplicadas no ambiente de staging.  
  
**Visibilidade do Épico**  
Esclareceu-se que o Épico 223 não aparece no quadro devido à ausência de cartões associados a ele.

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza\] Gerar termo ClickSign: Gere um novo termo na plataforma Click Sign após o cancelamento do primeiro documento pelo time do Artur e envie o arquivo para a análise do departamento jurídico.
  - \[Renata Dias Batista\] Esclarecer dúvidas Kafka: Envie as questões técnicas sobre os eventos do Kafka para o Renato e avalie se é necessário consultar outros integrantes da equipe para o esclarecimento dos pontos pendentes.

  
  

### **Detalhes**

  - **Status da Tarefa de Testes**: Maicon Barbosa Fiuza questiona se a equipe deve finalizar a tarefa de testes ou aguardar por possíveis ajustes ([00:00:00](https://docs.google.com/document/d/1Pjs9JrVKGBDha68liB58pHMjzyd2mp9qw2lhpbK6Uns/edit?ouid=108913238464406425154#heading=h.kldzfbt9pjil)). Guilherme Malinski sugere manter a tarefa inalterada por enquanto, pois haverá uma reunião às 5:30 para tratar do rollout de CCB em outros perfis, momento em que será definido se a equipe precisará atuar ou não ([00:06:29](https://docs.google.com/document/d/1Pjs9JrVKGBDha68liB58pHMjzyd2mp9qw2lhpbK6Uns/edit?ouid=108913238464406425154#heading=h.j1l22qvyja4n)).
  - **Correção de Assinatura Automática no Click Sign**: Maicon Barbosa Fiuza relata um problema com a assinatura automática, onde o nome da empresa foi registrado incorretamente como "soluções financeiras LTDA" em vez do nome correto. Maicon Barbosa Fiuza abriu um chamado na Click Sign e o time de Artur está realizando o cancelamento do termo incorreto ([00:06:29](https://docs.google.com/document/d/1Pjs9JrVKGBDha68liB58pHMjzyd2mp9qw2lhpbK6Uns/edit?ouid=108913238464406425154#heading=h.j1l22qvyja4n)). Após a conclusão do cancelamento, Maicon Barbosa Fiuza gerará um novo termo e o enviará ao time Jurídico para revisão ([00:07:29](https://docs.google.com/document/d/1Pjs9JrVKGBDha68liB58pHMjzyd2mp9qw2lhpbK6Uns/edit?ouid=108913238464406425154#heading=h.syrg6mcp0kx1)).
  - **Atualizações no Staging e CCKS V3**: Maicon Barbosa Fiuza informa que está enviando uma atualização para o ambiente de staging com a flag desligada, o que manterá a assinatura automática desativada por enquanto. Adicionalmente, Maicon Barbosa Fiuza está aplicando um ajuste na CCKS V3 para garantir a disponibilidade do link de assinatura na funcionalidade "Pay Signatures", que não estava sendo exibido quando o contrato se encontrava no estado de "atiting signature" ([00:07:29](https://docs.google.com/document/d/1Pjs9JrVKGBDha68liB58pHMjzyd2mp9qw2lhpbK6Uns/edit?ouid=108913238464406425154#heading=h.syrg6mcp0kx1)).
  - **Visibilidade do Épico 223**: Renata Dias Batista, Maicon Barbosa Fiuza e Henrique Luiz Sousa discutem a ausência do Épico 223 no quadro de desenvolvimento ([00:08:29](https://docs.google.com/document/d/1Pjs9JrVKGBDha68liB58pHMjzyd2mp9qw2lhpbK6Uns/edit?ouid=108913238464406425154#heading=h.8y177ts0edpa)). Henrique Luiz Sousa esclarece que o épico não aparece na lista pois não possui nenhum card associado a ele. Henrique Luiz Sousa explica que o trabalho não é executado diretamente no épico, sendo necessário criar um "spike" associado a ele para atividades de discovery ou planejamento antes que as tarefas possam ser criadas ([00:09:20](https://docs.google.com/document/d/1Pjs9JrVKGBDha68liB58pHMjzyd2mp9qw2lhpbK6Uns/edit?ouid=108913238464406425154#heading=h.hfckdemrzy53)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=oF4Y0yI0i9HfiifyrGq5DxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 13, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:00**

  

**Maicon Barbosa Fiuza:** О.

**Renata Dias Batista:** Ev.

**Guilherme Malinski:** Ja. Galera, bom dia.

**Renata Dias Batista:** Bom dia,

**Maicon Barbosa Fiuza:** E aí,

**Renata Dias Batista:** Joanha.

**Maicon Barbosa Fiuza:** beleza? que nem

**Guilherme Malinski:** É,

**Maicon Barbosa Fiuza:** começou

**Guilherme Malinski:** acho que o Henrique não vem não.

**Renato Filippelli:** Hallo

**Maicon Barbosa Fiuza:** a invocamos eles.

**Guilherme Malinski:** Opa, é só falar, né?

**Renato Filippelli:** Oh.

**Guilherme Malinski:** Só falar os cara chega. What? Yeah.

**Henrique Luiz Sousa:** Henrique, três vezes eu apareço, hein,

**Maicon Barbosa Fiuza:** gente aqui pra gente.

**Henrique Luiz Sousa:** gente? Bom dia,

**Maicon Barbosa Fiuza:** Deixa eu ver o pequenas evoluções. Acho que não tem novidade. Já foi esse. Já foi. Dan também, né, Dan? Hum. Esse daqui dos testes, será que a gente dá um dano nele ou espera o pessoal falar se tem algum ajuste e tal?

**Guilherme Malinski:** Opa, esse daí boa.

**Maicon Barbosa Fiuza:** que diga

  
  

### **00:06:29**

  

**Guilherme Malinski:** Esse daí acho que deixa aí, ô Natã, porque hoje vai ter uma agenda,

**Maicon Barbosa Fiuza:** alguém

**Guilherme Malinski:** uma agenda 5:30 ali pra gente falar sobre esse rollout aí que vai ter de CCB mã em outros perfis. E aí, acho que de lá que eu vou saber se a gente vai precisar atuar em alguma coisa ou não, tá? Então, acho que deixa ele aí por enquanto só.

**Maicon Barbosa Fiuza:** beleza. Ah, office. Boa. Assinatura automática. Boa. O Gui me mandou ali na sexta, o pessoal de Liga tinha analisado ali o documento. Aí parece que o nome tava incorreto da, acredito, estava acho que é soluções ltda. Soluções financeiras LTDA. O correto era as soluções? Aí eu ajustei lá no painel da Click Sign. Aí eu fui gerar outro termo, só que deu erro porque tinha que cancelar o primeiro termo. Aí por aqui eu não tava conseguindo cancelar. Aí eu abri um chamado lá na Click Sign.

  
  

### **00:07:29**

  

**Maicon Barbosa Fiuza:** Aí já tá sendo feito esse cancelamento aqui pelo time do Artur. Aí cancelando eu gero outro termo lá guit mando de novo pro pessoal do legal ver se tá tudo

**Guilherme Malinski:** Beleza,

**Maicon Barbosa Fiuza:** certo.

**Guilherme Malinski:** show de bola.

**Maicon Barbosa Fiuza:** Boa. Esse aqui eu vou subir, ele já tá já tá em staging. Aí tá desligada a flag, então ainda vai continuar sem o assinatura automática. Aqui na CCKS V3, eu puxei esse cara hoje. É um ponto que o Natan tinha comentado antes de sair de férias, que na V3 da Crickn ali quando o contrato tava no estado de atiting

**Renato Filippelli:** Er

**Henrique Luiz Sousa:** Ja.

**Maicon Barbosa Fiuza:** signature, a gente não tava disponibilizando a o link de assinatura, né, na Pay Signatures, que é igual a gente faz hoje, que eu, se eu não me engano, eu acho que a gente utiliza esse cara em algum alguma tratativa de enviar esse link pro WhatsApp ou algo do tipo. Aí na V3 a gente não tava disponibilizando neste momento, né? Aí eu tô aplicando esse ajuste aqui agora.

  
  

### **00:08:29**

  

**Maicon Barbosa Fiuza:** Aí de quadro eu acho que é isso, mas eu sei que a retar com outro, né? Acho que só não tá aqui no no quadro,

**Renata Dias Batista:** Eh, não sei porque que não apareceu aí.

**Maicon Barbosa Fiuza:** né?

**Renata Dias Batista:** Eh, onde que ela tá? Reach to development. Acho que tem que ir para development, né?

**Maicon Barbosa Fiuza:** Aqui aparece por por aqui.

**Renata Dias Batista:** Já tenta atualizar aí para ver se vai

**Maicon Barbosa Fiuza:** Deixa eu ver.

**Renata Dias Batista:** aparecer.

**Maicon Barbosa Fiuza:** Deixa eu dar um F5.

**Henrique Luiz Sousa:** Ele tá em que Tá.

**Renata Dias Batista:** PBM Development, mas acho que ele ele épico, né?

**Maicon Barbosa Fiuza:** Ah.

**Renata Dias Batista:** Acho que não aparece não.

**Henrique Luiz Sousa:** É o épico, não é?

**Maicon Barbosa Fiuza:** Ah, tá.

**Henrique Luiz Sousa:** O épico aparece nessa lista. Deveria estar nessa lista,

**Guilherme Malinski:** É,

**Maicon Barbosa Fiuza:** Essa lista

**Renata Dias Batista:** Então,

**Guilherme Malinski:** devia tá aí também.

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** Tô tentando ver aqui o que que é.

**Maicon Barbosa Fiuza:** aí.

  
  

### **00:09:20**

  

**Henrique Luiz Sousa:** Qual é o número dele?

**Guilherme Malinski:** 2 2 3.

**Henrique Luiz Sousa:** 2 2 3. Deixa eu ver aqui também.

**Renata Dias Batista:** isso. Bom, então esse é o Stike. Tô eh já fiz aqui uma varredura nos serviços,

**Guilherme Malinski:** Isso.

**Renata Dias Batista:** dei uma olhadinha aqui no eh no contexto todo ali.

**Maicon Barbosa Fiuza:** Ja.

**Renata Dias Batista:** Ficou três questões aqui para eu perguntar para alguém. Eu tô acabando de reformular aqui como que eu pergunto para ficar eh melhor. Vou começar aqui com o Renato e aí eu vou vou ver se ele não respondeu ou o que que a gente se precisa perguntar para mais alguém.

**Maicon Barbosa Fiuza:** Ja.

**Renata Dias Batista:** E são só umas questões aqui que de como é que chama do Cafca, de eventos que hoje a gente não tá ouvindo, que a gente,

**Guilherme Malinski:** Sì.

**Renata Dias Batista:** então são só questões ali mais eh de código mesmo. E aí, essa também já

**Henrique Luiz Sousa:** Boa. É, o Éepico não tá aparecendo, não.

**Renata Dias Batista:** finalizo.

**Henrique Luiz Sousa:** Não apareceu naquela lista porque ele não tem nenhum card criado ainda.

**Guilherme Malinski:** О.

**Henrique Luiz Sousa:** Então aquele agrupamento mostra os épicos que têm algum card que estão em andamento do nosso board.

**Renata Dias Batista:** O épico deveria ser um um outro, um card, o primeiro card ou não?

**Henrique Luiz Sousa:** Hum. é que você não eh você não vai trabalhar diretamente no épico,

**Guilherme Malinski:** Spike, entendeu?

**Henrique Luiz Sousa:** aí você precisa de um spike associado ao épico. Se você tá fazendo um discovery ou uma atividade de de planejamento ali e

**Renata Dias Batista:** Ah, tá.

**Henrique Luiz Sousa:** aí depois sim os cards de a tesques que que a gente vai atuar, né? Uhum.

**Renata Dias Batista:** Uhum.

**Henrique Luiz Sousa:** О.

**Renata Dias Batista:** Beleza.

**Guilherme Malinski:** Boa. Vocês t algum ponto, alguma coisa?

**Henrique Luiz Sousa:** Não,

**Guilherme Malinski:** Então,

**Henrique Luiz Sousa:** também.

**Guilherme Malinski:** fechou, galera. Valeu aí. Boa semana.

**Renato Filippelli:** Valeu,

**Maicon Barbosa Fiuza:** Valeu, gente.

**Renata Dias Batista:** Valeu,

**Renato Filippelli:** pessoal.

**Maicon Barbosa Fiuza:** Acho que

**Renata Dias Batista:** até mais.

**Henrique Luiz Sousa:** Jo.

  
  

### **A transcrição foi encerrada após 00:11:27**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr