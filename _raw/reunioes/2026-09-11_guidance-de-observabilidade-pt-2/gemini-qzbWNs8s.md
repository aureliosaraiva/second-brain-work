# **ð Observações**  

 set. 11, 2026

## **Guidance de observabilidade - pt.2**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Ingrid Rosselis](mailto:ingrid.rosselis@creditas.com) [Hudson Douglas Pereira](mailto:hudson.pereira@creditas.com) [Joseph Lopes](mailto:joseph.lopes@creditas.com) [Alexis Cvirkun Urbanskyy](mailto:alexis.urbanskyy@creditas.com) [~~Jefferson Schwantes~~](mailto:jefferson.schwantes@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com)

Anexos [Guidance de observabilidade - pt.2](https://calendar.google.com/calendar/event?eid=MDgxNzQyZzFpajhjNXF1Z2s1a2ZyZWo1ZWQgcmFmYWVsLmxlb25hcmRvQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/171bsos0PxVjUP7JS7Z365BSfxtx35Png2BOqzbWNs8s/edit?usp=drive_web&tab=t.rphwddj5c5ch) 

  
  

### **Resumo**

Reunião de observabilidade com melhorias de monitoramento e análise de dependências  
  
**Melhoria de Observabilidade e Monitoramento**  
Adocao de monitoramento sintetico para disponibilidade visando a perspectiva do cliente.  
  
**Analise de Dependencias e IA**  
Identificacao de pontos de extremidade indisponiveis e falhas no modelo de inteligencia artificial Cláudio.  
  
**Remarcacao de Reuniao**  
Decisao de remarcar a reuniao para a semana seguinte.

  
  

### **Próximas etapas**

  - \[Joseph Lopes\] Remarcar reunião: Agendar a reunião com os demais participantes para a próxima semana.

  
  

### **Detalhes**

  - **Status da Reunião e Itens de Observabilidade**: Hudson Douglas Pereira e Joseph Lopes iniciam discutindo a necessidade de avaliar a manutenção da reunião diante da ausência de Rafael e da recusa de Zannon. Na sequência, Joseph Lopes apresenta os pontos levantados em um pós-mortem para melhorar a observabilidade, englobando a adoção de monitoramento sintético e \*blackbox\* para disponibilidade (\*uptime\*) visando a perspectiva do cliente, bem como o monitoramento padrão da saúde de dependências de terceiros para evitar a dependência exclusiva de relatos de usuários ([00:00:07](https://docs.google.com/document/d/171bsos0PxVjUP7JS7Z365BSfxtx35Png2BOqzbWNs8s/edit?ouid=108913238464406425154#heading=h.afhc45dk9yvd)).
  - **Análise de Dependências Externas e Desempenho do Modelo de Inteligência Artificial**: Joseph Lopes relata que o monitoramento de dependências abrange a identificação de pontos de extremidade (\*endpoints\*) indisponíveis, citando a B3, com a ampliação da janela de análise de 90 dias para um ano. Ao analisar os dados de monitoramento de desempenho de aplicações, Hudson Douglas Pereira aponta falhas e inconsistências no comportamento do modelo de inteligência artificial Cláudio (versão Sonnet) ao tentar cruzar informações de \*logs\* e identificadores entre os ambientes de homologação e produção, onde há divergência na nomenclatura dos registros entre \*production\* e \*prod\* ([00:03:37](https://docs.google.com/document/d/171bsos0PxVjUP7JS7Z365BSfxtx35Png2BOqzbWNs8s/edit?ouid=108913238464406425154#heading=h.3sfij7p032eu)).
  - **Remarcação de Reunião e Alinhamento Presencial**: Com a entrada de Aurelio Saraiva na chamada, e constatando-se a ausência de Jefferson por motivo de férias e a falta de resposta de Rafael ao convite, o grupo decide remarcar a reunião para a semana seguinte. Adicionalmente, acerta-se a realização de um encontro presencial na Credditas na segunda-feira para dar continuidade às discussões ([00:05:04](https://docs.google.com/document/d/171bsos0PxVjUP7JS7Z365BSfxtx35Png2BOqzbWNs8s/edit?ouid=108913238464406425154#heading=h.ql8laeexwcr3)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Hs_3HD5IiF5X0ZMMGflyDxIPOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 11, 2026

## **Guidance de observabilidade - pt.2 - Transcrição**

### **00:00:07**

  

**Hudson Douglas Pereira:** E aí?

**Joseph Lopes:** E aí, beleza?

**Hudson Douglas Pereira:** Beleza, mano. Será que vai ter? Cara, eu vi que o Rafael tá fora. O Zannon legou.

**Joseph Lopes:** É, ainda colocou maybe, né? Eh, só Aurelio confirmou. Eu eu tava com a mesma dúvida que você. Vou entrar e aí qualquer coisa a gente só vê de remarcar.

**Hudson Douglas Pereira:** É, é exato. Eu vi que o Zannon eh recusou agora. O do Rafael já tinha visto.

**Joseph Lopes:** Porque eu acho que faz mais sentido, né? Se eu fosse o Aurelio do essa agenda, eu já teria remarcado, mas como tá tá com Rafael,

**Hudson Douglas Pereira:** Uhum. Угуm.

**Joseph Lopes:** não consigo. Então, mano, e sobre o você tinha pedido para mandar a lista ali do que eu peguei do pósmem, né, para melhorar a observabilidade. Para ser bem, você não vi muita coisa. Tipo, o que eu vi, ó, eh, monitoramento sintético e blackbox para optime fora do do Isso seria mais paraa visão do cliente, talvez aquele ponto do certificar coisa. Eh, e aí o segundo meio relacionado ao primeiro, saú de dependência de terceiro como padrão próprio, que aí seria para pegar esses casos aí que você tá me ouvindo normal,

  
  

### **00:01:46**

  

**Hudson Douglas Pereira:** Tô te ouvindo.

**Joseph Lopes:** que

**Hudson Douglas Pereira:** Tá travando um pouquinho, mas eu não sei se é a minha internet aqui, velho. Agora na hora do almoço tá tenso o negócio. Alô, alô. Tá bem,

**Joseph Lopes:** oh,

**Hudson Douglas Pereira:** cara. Eu acho que é a minha internet aqui,

**Joseph Lopes:** pera aí,

**Hudson Douglas Pereira:** tá?

**Joseph Lopes:** acho que é a minha. Eu vou eu vou deixar abrir. Pera aí. Yeah.

**Joseph Lopes:** Eh, acho que agora melhorou. Vamos ver. Eu eu não sei por minha internet fica desconectando e o fone vai junto. Bizarro.

**Hudson Douglas Pereira:** Ué,

**Joseph Lopes:** Eh, mas então o que eu vi ali, pelo menos que o Cláudio apontou, foram esses dois pontos aí de

**Hudson Douglas Pereira:** repete, repete para mim que tava travando bastante. Não entendi.

**Joseph Lopes:** Ah, então, eh, o primeiro e o segundo são sobre ter monitoramento dependência de terceiros. O primeiro é blackbox, que seria aquele monitoramento tipo de fora para dentro. E o segundo seria a gente monitorar parceiros para ver se tá disponível e aí não ficar dependendo de cliente, de usuário, né, do da aplicação. Eh,

**Hudson Douglas Pereira:** Угу.

  
  

### **00:03:37**

  

**Joseph Lopes:** a gente consegue determinar que, sei lá, B3 tá fora do ar determinados end points. Então, daí é pra gente seguir dessa forma. Foi foi os únicos pontos que que eu notei que o Cloud pegou, né? Só que ele só tinha olhado para 90 dias. Agora eu coloquei um ano.

**Hudson Douglas Pereira:** Угу.

**Joseph Lopes:** Vamos ver.

**Hudson Douglas Pereira:** Nossa, o Cláudio tá uma bosta hoje, velho.

**Joseph Lopes:** Sério?

**Hudson Douglas Pereira:** Nossa.

**Joseph Lopes:** Que que ele tá?

**Hudson Douglas Pereira:** Ah, ele tá viajando umas coisas que nada a ver. Ele fala que ele já vejo.

**Joseph Lopes:** Qual modelo?

**Hudson Douglas Pereira:** Nossa, Sonê. Sonê é o pior, né?

**Joseph Lopes:** Não, Haik é o mais simples.

**Hudson Douglas Pereira:** É, não,

**Joseph Lopes:** É o intermediário.

**Hudson Douglas Pereira:** o Opus é melhor, né?

**Joseph Lopes:** É.

**Hudson Douglas Pereira:** Ele, eu, eu entro no APM lá, acho os dados do do coiso, beleza? Aí eu falo para ele analisar a diferença entre Stage e Pro que Stage tá listando certo os logs, tá entendendo o certo e prod não. Aí fala assim, ó, eu tô vendo aqui, não tem histórico dessa aplicação nos 30 dos últimos 30 dias.

  
  

### **00:05:04**

  

**Joseph Lopes:** Ué. Eh, mas você tá olhando para log?

**Hudson Douglas Pereira:** É, eu tô fazendo aquele, eu tô vendo aquele esquema do event lá, que que ele que ele não tá vinculando os logs ao APM.

**Joseph Lopes:** Sei.

**Hudson Douglas Pereira:** E aí em Prod os logs tá com production e o APM tá prod. Em stage não. Stage tá certo.

**Joseph Lopes:** Ué, bizarro. Talvez ele não esteja vendo pela retenção.

**Aurelio Saraiva:** E aí, gente, tudo bom?

**Hudson Douglas Pereira:** Pode ser.

**Joseph Lopes:** E aí, Arel?

**Hudson Douglas Pereira:** Eh beleza?

**Joseph Lopes:** Beleza.

**Aurelio Saraiva:** E não vai aparecer mais ninguém.

**Hudson Douglas Pereira:** É, então,

**Joseph Lopes:** É, eles não, o Jefferson tá de férias e o Rafael não dando denai na agenda. A gente não conseguia remarcar, então entrou aqui para ver se faria sentido ter hoje ou se vale a gente remarcar para semana que vem.

**Aurelio Saraiva:** Uhum.

**Joseph Lopes:** Não sei.

**Aurelio Saraiva:** É, acho que a gente remarca semana que vem, então.

**Joseph Lopes:** Boa.

**Aurelio Saraiva:** É,

**Joseph Lopes:** Você vai personal.

**Aurelio Saraiva:** tem. Vou sim.

**Hudson Douglas Pereira:** É,

**Aurelio Saraiva:** Segunda, tô aí.

**Hudson Douglas Pereira:** eu ia perguntar a mesma coisa.

  
  

### **00:06:05**

  

**Aurelio Saraiva:** Segunda,

**Hudson Douglas Pereira:** Dá para dá pra gente fazer pessoalmente.

**Aurelio Saraiva:** segunda. Tá aí já.

**Hudson Douglas Pereira:** Então

**Aurelio Saraiva:** Sim, sim. A gente pode trocar uma ideia aí.

**Joseph Lopes:** Vai todo mundo vai tá lá. M.

**Aurelio Saraiva:** É, talvez algum horário de manhã ou no final do dia. Sim.

**Hudson Douglas Pereira:** você chega na segunda lá também.

**Aurelio Saraiva:** Sim.

**Hudson Douglas Pereira:** Boa. Eu vou chegar na segunda só à tarde.

**Aurelio Saraiva:** Acho que mais é mais 8 hor.

**Hudson Douglas Pereira:** Meu vô é uma

**Aurelio Saraiva:** É 8 horas da manhã devo estar aí já na Acreditas, né? Eu desembarco eh 4:30 da manhã, mais ou menos,

**Hudson Douglas Pereira:** Ah, tá.

**Aurelio Saraiva:** até chegar ali Guarulhos, né? Eu até acredito.

**Hudson Douglas Pereira:** É,

**Aurelio Saraiva:** Mais um mais um dia.

**Joseph Lopes:** É,

**Hudson Douglas Pereira:** você vai pegar o horário,

**Joseph Lopes:** é de Guarulhos acredita.

**Hudson Douglas Pereira:** você vai pegar o horário de bicico, né?

**Aurelio Saraiva:** É, não, agora até que tá bom, né? Porque o pior é quando eu acabo de verão aqui e aí eu chego eh eu chego 6 horas da manhã, tá?

  
  

### **00:06:51**

  

**Hudson Douglas Pereira:** Você tá onde?

**Aurelio Saraiva:** tá em Valência,

**Hudson Douglas Pereira:** Valência?

**Aurelio Saraiva:** né?

**Hudson Douglas Pereira:** Ah, tem um amigo,

**Aurelio Saraiva:** É,

**Hudson Douglas Pereira:** tem um cara que fez faculdade comigo e foi embora para ir final de semana, mudou o final de semana,

**Aurelio Saraiva:** foi embora.

**Hudson Douglas Pereira:** tá em Valência também.

**Aurelio Saraiva:** Ah, é, trabalho ETEC também.

**Hudson Douglas Pereira:** também.

**Aurelio Saraiva:** Nossa. E aí, horário de verão eu chego 6 horas, né? Aí nessa que eu chego 6 horas, aí eu fico 3 horas para chegar na Credditas de carro por causa

**Hudson Douglas Pereira:** Nossa,

**Joseph Lopes:** Essa é loucura.

**Aurelio Saraiva:** de por causa de uma meia hora para sair.

**Joseph Lopes:** Nem Guarulhos para São Paulo já.

**Hudson Douglas Pereira:** pega é não. E você pega bem o fluxo do pessoal que tá chegando em São Paulo para trabalhar, né? Pessoal que tá saindo de Guarulhos, indo para São Paulo trabalhar.

**Aurelio Saraiva:** Sim.

**Hudson Douglas Pereira:** É, eu vou chegar umas 2as da tarde em Congonhas, só que daí de Congonhas para pro escritório é pertinho. Aí eu acho que eu não vou pegar tanto trânsito,

**Aurelio Saraiva:** É,

**Hudson Douglas Pereira:** mas é, vamos ver.

**Aurelio Saraiva:** vamos ver. Beleza, gente, eu vou sair então, já que fechou,

**Hudson Douglas Pereira:** Beleza,

**Joseph Lopes:** Tá,

**Aurelio Saraiva:** então. Valeu,

**Joseph Lopes:** eu vou falar pro Rafael remarcar.

**Aurelio Saraiva:** gente.

**Joseph Lopes:** Valeu, pessoal.

**Aurelio Saraiva:** Co?

**Hudson Douglas Pereira:** valeu. Mas.

  
  

### **A transcrição foi encerrada após 00:08:04**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr