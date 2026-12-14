# **ð Observações**  

 set. 23, 2026

## **Semanal Creditas \<\> Kanastra**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com.br) [Rafael Macedo](mailto:rafael.macedo@creditas.com) <thiago.caetano@kanastra.com.br> [Ana Lucia](mailto:ana.lucia@creditas.com) [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Ingrid Rodrigues](mailto:ingrid.rodrigues@creditas.com) [Guilherme Moreira](mailto:guilherme.moreira@creditas.com.br) <daniel.bastos@kanastra.com.br>

Anexos [Semanal Creditas \<\> Kanastra](https://calendar.google.com/calendar/event?eid=NmtwOXR0MGVyOHZtZnNsNm0yZW1vdGc4dmRfMjAyNjA5MjNUMTIzMDAwWiBmYWJpby5tYXJndWxpZXNAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1RsPAHLXDLFCzJRxcrqV6KF5lntm3N0r0GZEr_8kQU-0/edit?usp=drive_web&tab=t.vye3mts8kmc2) 

  
  

### **Resumo**

Atualizações operacionais com Endbank e Kanastra via alinhamentos e automação de fluxos.  
  
**Conciliação e Recompra**  
Endbank realiza conciliação na CERC para recompra e Kanastra ajusta o código.  
  
**Automatização de Vendas**  
Fluxo de venda de ativos será 100% automatizado exigindo envio de lote específico.  
  
**Status de Cronogramas**  
Processos de liquidação e abertura estão na fase final de conclusão.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Fluxo de integração do Auto 10** A proposta de manter a validação na Angá com disparo de eventos e aprovação de gestor via Kanastra-Acreditas para o Auto 10 ficou pendente de avaliação interna.

  
  

### **Próximas etapas**

  - \[Elisa Basbaum De Souza Vieira\] Alinhar nova metodologia: Alinhar a nova metodologia operacional para outubro com o Rafael após o término da reunião.
  - \[Guilherme Moreira, Elisa Basbaum De Souza Vieira\] Definir disparo API: Definir se o envio da chamada da API de baixa será uma ação manual do usuário ou automatizada via confirmação no sistema.
  - \[Rodrigo Silva De Carvalho, Guilherme Moreira, Elisa Basbaum De Souza Vieira\] Desenhar solução: Desenhar a solução operacional para a venda de ativos e alinhar o fluxo com a equipe da Kanastra na próxima semana.
  - \[Rafael Macedo\] Ajustar fluxo: Avaliar a necessidade de ajustar o fluxo de operações para incluir obrigatoriamente a passagem pelo sistema da Endbank.
  - \[Thiago Caetano\] Integrar Anga: Puxar a equipe da Anga para apresentar as novas funcionalidades e iniciar o desenvolvimento da integração direta com o sistema da Kanastra.

  
  

### **Detalhes**

  - **Atualização sobre a conciliação e recompra com Endbank e Kanastra**: Elisa Basbaum De Souza Vieira questiona sobre o contexto e o alinhamento necessário com Endbank e Kanastra em relação a um novo negócio ([00:00:04](https://docs.google.com/document/d/1RsPAHLXDLFCzJRxcrqV6KF5lntm3N0r0GZEr_8kQU-0/edit?ouid=108913238464406425154#heading=h.i5h5gpeeliw8)). Rafael Macedo responde que ambos já estão cientes e se organizando, detalhando que Endbank está realizando a conciliação na CERC para seguir com a recompra via CERC, enquanto Kanastra está ajustando o código. Sobre a nova metodologia prevista para outubro levantada por Elisa Basbaum De Souza Vieira, Rafael Macedo afirma desconhecer os detalhes práticos, combinando um alinhamento posterior ([00:01:20](https://docs.google.com/document/d/1RsPAHLXDLFCzJRxcrqV6KF5lntm3N0r0GZEr_8kQU-0/edit?ouid=108913238464406425154#heading=h.rdv4crjaq2i2)).
  - **Operacionalização e automatização do fluxo de venda de ativos**: Rodrigo Silva De Carvalho relata dúvidas sobre como funciona a operacionalização da segunda sessão ou venda de ativos, questionando se o gatilho ocorre via Credita ou Kanastra e se o processo é automatizado ou manual ([00:03:40](https://docs.google.com/document/d/1RsPAHLXDLFCzJRxcrqV6KF5lntm3N0r0GZEr_8kQU-0/edit?ouid=108913238464406425154#heading=h.arqkptv25y5b)). Thiago Caetano esclarece que o fluxo será 100% automatizado e idêntico ao fluxo de sessão de compra, exigindo apenas o envio de um lote com o subtipo de baixa específico para venda de ativos ([00:05:56](https://docs.google.com/document/d/1RsPAHLXDLFCzJRxcrqV6KF5lntm3N0r0GZEr_8kQU-0/edit?ouid=108913238464406425154#heading=h.elws1tbcb5xq)). Guilherme Moreira e Rafael Macedo discutem o momento do disparo da chamada de API, apontando a necessidade de validar previamente no cockpit da concessionária antes de enviar para a Kanastra ([00:07:19](https://docs.google.com/document/d/1RsPAHLXDLFCzJRxcrqV6KF5lntm3N0r0GZEr_8kQU-0/edit?ouid=108913238464406425154#heading=h.tdxve4seuroa)).
  - **Fluxo de transações entre dois fundos da Kanastra**: Guilherme Moreira pergunta como funciona o cenário de transações envolvendo dois fundos da Kanastra. Thiago Caetano explica que o processo exige o envio de duas remessas separadas — uma para o fundo concessionário de compra e outra para o fundo cedente —, pois o sistema não consegue processar uma remessa única com ambos os papéis em fluxos apartados ([00:10:01](https://docs.google.com/document/d/1RsPAHLXDLFCzJRxcrqV6KF5lntm3N0r0GZEr_8kQU-0/edit?ouid=108913238464406425154#heading=h.woz2zn6vslms)). Rodrigo Silva De Carvalho confirma a compreensão do fluxo operacional após a explicação de Thiago Caetano ([00:11:04](https://docs.google.com/document/d/1RsPAHLXDLFCzJRxcrqV6KF5lntm3N0r0GZEr_8kQU-0/edit?ouid=108913238464406425154#heading=h.qgk90cezmuoi)).
  - **Integração do fundo Auto 10 e sistemas da Angá**: Thiago Caetano levanta uma dúvida sobre os contatos com a Angá e o fundo Auto 10, observando que Miguel está de férias. Rafael Macedo e Thiago Caetano discutem se o Auto 10 deve passar obrigatoriamente pelos sistemas da Endbank ou Angá, ou se a comunicação pode ocorrer diretamente via Kanastra e Credita com a inclusão de uma etapa de aprovação do gestor ([00:12:18](https://docs.google.com/document/d/1RsPAHLXDLFCzJRxcrqV6KF5lntm3N0r0GZEr_8kQU-0/edit?ouid=108913238464406425154#heading=h.du6i8cflbvju)). Elisa Basbaum De Souza Vieira solicita contexto sobre o papel da Angá nas operações, e Rafael Macedo esclarece que a Angá atua apenas na validação da sessão ([00:14:05](https://docs.google.com/document/d/1RsPAHLXDLFCzJRxcrqV6KF5lntm3N0r0GZEr_8kQU-0/edit?ouid=108913238464406425154#heading=h.h6oksquemjgy)).
  - **Status do cronograma de projetos e prazos estendidos**: Rafael Macedo pergunta a Elisa Basbaum De Souza Vieira sobre o andamento dos cronogramas que haviam tido os prazos estendidos. Elisa Basbaum De Souza Vieira informa que os processos de liquidação e abertura estão na fase final, enquanto a renegociação, fundação e primeira sessão já foram concluídas ([00:14:51](https://docs.google.com/document/d/1RsPAHLXDLFCzJRxcrqV6KF5lntm3N0r0GZEr_8kQU-0/edit?ouid=108913238464406425154#heading=h.hckdu9y35069)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=TBPq3sHeVIql0Yw1VFPdDxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 23, 2026

## **Semanal Creditas \<\> Kanastra - Transcrição**

### **00:00:04**

  

**Elisa Basbaum De Souza Vieira:** E aí, senhor?

**Rafael Macedo:** E bem você.

**Elisa Basbaum De Souza Vieira:** Tudo bem? Tudo possível? Uma sinusitevorosa.

**Rafael Macedo:** p\*\*\* m\*\*\*\* sinusite vontade de tacar a cabeça na parede.

**Elisa Basbaum De Souza Vieira:** Exato. Não. E aí eu fico burra. Tipo, o básico não parece que o cérebro ele demora muito mais para raciocinar.

**Ingrid Rodrigues:** Bom dia,

**Elisa Basbaum De Souza Vieira:** Mas eu já tô um pouco melhor que já tá mais,

**Rafael Macedo:** Bom dia,

**Elisa Basbaum De Souza Vieira:** os neurônios estão um pouco mais funcionais que ontem.

**Ingrid Rodrigues:** na linha do off topic, cara, eu acabei de tomar café, preciso de outro café.

**Elisa Basbaum De Souza Vieira:** 9:30 da manhã.

**Ingrid Rodrigues:** 9:30 da manhã. Acabei de tomar um, tô precisando de mais um.

**Elisa Basbaum De Souza Vieira:** Eh, aproveitando aqui eh a história das banguelas, da nova nova negócio que vai ter das banguelas,

**Rafael Macedo:** Hum.

**Elisa Basbaum De Souza Vieira:** você tem contexto do que que Andbank Kanastrajá estão cientes, que que a gente tem que puxar eles para entender?

  
  

### **00:01:20**

  

**Elisa Basbaum De Souza Vieira:** Você tem algum contexto?

**Rafael Macedo:** Ambos estão cientes já e se organizando para isso. Tanto que lado Bank eles já estão fazendo a conciliação na CERC pra gente seguir com a recompra via CERC. E do lado de Kanastraeles já estão ajustando o código.

**Elisa Basbaum De Souza Vieira:** Ah, não, eu digo o novo, a nova metodologia, enfim, para outubro,

**Rafael Macedo:** Ah, não. Aí eu não sei. Nem eu sei qual que é a nova metodologia ainda de fato.

**Elisa Basbaum De Souza Vieira:** tá?

**Rafael Macedo:** Então,

**Elisa Basbaum De Souza Vieira:** Tá. Então, puxar você depois e a gente alinhar pra gente combinar.

**Thiago Caetano:** Ah, bom dia.

**Rafael Macedo:** bom dia,

**Rodrigo Silva De Carvalho:** E aí, pessoal?

**Rafael Macedo:** Ja.

**Rodrigo Silva De Carvalho:** Bom dia,

**Thiago Caetano:** Não, não tô escutando vocês.

**Guilherme Moreira:** Bom dia, pessoal.

**Ingrid Rodrigues:** Bom dia, Yeah.

**Elisa Basbaum De Souza Vieira:** Угу.

**Thiago Caetano:** Opa, meu, velho. Agora sim. Bom dia. Deixa eu ver se mais alguém já entrando aqui. Aparentemente hoje é só eu aqui.

  
  

### **00:03:40**

  

**Thiago Caetano:** Turma, tem mais alguém aí do lado de vocês?

**Rodrigo Silva De Carvalho:** Acho que não, né? Do nosso lado somos só nós.

**Elisa Basbaum De Souza Vieira:** Acho que não.

**Thiago Caetano:** Eh, sim. É importante a DMA, mas aí vocês vão podem me tirando as dúvidas que eu vou anotando aqui, vou direcionando para eles, tá? Se tiver boa. Vai puxar aí, tio.

**Elisa Basbaum De Souza Vieira:** Olha, do nosso lado a gente segue caminhando tranquilo. Não tem nenhum ponto de atenção, a não ser que Rodrigo queira de falar.

**Rodrigo Silva De Carvalho:** Não,

**Elisa Basbaum De Souza Vieira:** Так.

**Rodrigo Silva De Carvalho:** eu eh eu tenho uma e e talvez seja um grande exercício ou eu preciso me atualizar aqui e entender como é que isso funciona. Mas eu me lembro que quando a gente falou sobre segunda sessão ou venda de ativos, existia uma discussão de se a estrutura de APIs da Canastra estava pronta e aí entendi na agenda de sexta-feira que a gente usa o mesmo fluxo. Isso não muda absolutamente nada.

  
  

### **00:04:51**

  

**Rodrigo Silva De Carvalho:** Mas eu eu honestamente não entendi como é que a gente operacionaliza isso, como é que vai funcionar isso do nosso lado, se o gatilho é credita, se o gatilho é canastra por gerir os fundos e como isso vai funcionar na prática e se isso hoje é automatizado e a gente vai passar a fazer a PI ou se no começo a gente vai fazer isso de uma maneira mais operacional e menos sistematizada. Mas na agenda de sexta eu entendo que não era o fórum, a gente não ia discutir isso lá, mas aqui acho que é uma oportunidade pra gente fazer esse exercício, como isso funcionaria na prática e de repente na próxima semana a gente ter um desenho de solução e e bater aqui com a canastra como que vai funcionar.

**Thiago Caetano:** Boa, Rodrigão. Eh, fica meio estranho, né, a gente falar que tá desenvolvendo do nosso lado e depois falar para vocês que não vai mudar nada aí. Mas é porque é um fluxo muito mais interno nosso do que que a gente precisa ter uma rota nova para vocês eh consumirem do do que assim.

  
  

### **00:05:56**

  

**Thiago Caetano:** Vamos lá, dando um passo atrás aqui. Hoje, como é que funciona a venda de ativo, tá? Eh, a gente recebe um pinab de baixa, onde o tipo do ativo, o tipo da baixa, o subtale of, né? Venda de ativo. Basicamente é essa mesma informação que a gente precisa receber via PI. todo o fluxo nosso de ofertar na sede, criar sessão aqui, eh, fica tudo interno. Então, a gente só precisa receber esse lote com esse subtipo de baixo ali pra gente fazer a identificação e mudar qual que é a rota que que esse lote vai passar aqui internamente. Então, para vocês, em vez de enviarem um lote de baixas, etc., você vai mudar o subt ali mesmo, tá Rodrigo?E aí já entrando no na sua segunda pergunta se é a é um fluxo mais operacional, menosizado, eh vai ser 100% automatizado igual ao fluxo de sessão de compra, tá? Eh, assim, eu não vejo não vejo muitas preocupações aqui, não, tá? Basicamente a gente vai receber a remessa. Vocês vão enviar comando ali com subtítulo do Kanastra.

  
  

### **00:07:19**

  

**Thiago Caetano:** A gente vai fazer a oferta, vai retornar para vocês que foi ofertado e depois que a sessão for finalizada a gente retorna para vocês ali também que os títulos foram cedidos, né? Não sei se a gente alteraria alguma coisa nesse processo aqui.

**Guilherme Moreira:** Tá, o que eu consegui entender do da resposta é que na prática uma sessão para fora da canastra, sei lá, pegando por exemplo debank que é hoje não é operacionalizado ali pelo techub da canastra, né, seria o comando de baixa poressão, certo?

**Thiago Caetano:** Hoje é passa pelo hub também, tá? E é porque sim,

**Guilherme Moreira:** W bank também.

**Thiago Caetano:** uma sessão de venda, né? Se um fundo do Kanastratá cedendo, vocês tm que subir tanto o a remessa no endbank de compra quanto nos fundos de venda, entendeu?

**Guilherme Moreira:** Uhum. Então,

**Thiago Caetano:** E aí na no fluxo de certo tem oferta quem tá cedendo. Eh, seria o fundo Kanastra.Aí o endank finalizar a sessão de lá, quando assinar o termo pagar, eles acatam os títulos ali nac e é transferido os registros.

  
  

### **00:08:40**

  

**Thiago Caetano:** Então sim, passa pelo techub e pelo sistema deband. Mesma coisa com fundos externos, tá? Auto 10, eh, auto 12, auto 9, auto 8.

**Guilherme Moreira:** Mas o trabalho no Tech Hub é só a chamada da PI para fazer abaixo. tô enganado,

**Thiago Caetano:** Exatamente.

**Guilherme Moreira:** tá? E essa chamada, ela é no começo ou no final do processo?

**Thiago Caetano:** No começo na na verdade, Rafa, eh vocês validam antes no sessionário se vai passar todos os contratos. Depois que o sessionário dá o OK, vocês sobem na canasta. Não é assim?

**Rafael Macedo:** Isso aí que é aquele ponto que a gente tá tentando junto com o time do Andrade não fazer mais isso.

**Thiago Caetano:** É, mas aqui também tem bank, né? Olhando também deb vocês sobem lá antes, né?

**Rafael Macedo:** A gente tem que passar num cockpit deles primeiro. Ja.

**Thiago Caetano:** É isso, Gui. Tipo, sobe lá, valida, depois que validou, sobe de cá.

**Guilherme Moreira:** Tá o Rafa e Elisa do nosso lado. A gente tem que pensar em qual que é o momento que a gente faz esse disparo, então se é uma ação manual do usuário ou se é, por exemplo, quando a gente confirma a sessão no sistema credita e sabe

  
  

### **00:10:01**

  

**Elisa Basbaum De Souza Vieira:** Tá,

**Guilherme Moreira:** aí acho que é lição de casa pra gente,

**Elisa Basbaum De Souza Vieira:** é, a gente pensa e puxa depois ali o time do Rafa e vê melhor solução.

**Guilherme Moreira:** tá? Aí, aproveitando a deixa, então, eh, num cenário em que é entre dois fundos da canastra, dois fundos, né, operacionalizados ali pelo Tech Hub, né,

**Thiago Caetano:** Tá. Eh, cara,

**Guilherme Moreira:** consegue descrever?

**Thiago Caetano:** eu eu tive essa mesma dúvida, tá?

**Guilherme Moreira:** Так.

**Thiago Caetano:** Mas eh vai funcionar normalmente igual é hoje, tá? Você vai ter que enviar duas remessas, uma pro fundo do sessionário de compra e outra pro fundo do cedente de genda. Não tem como fugir muito disso aqui, não, tá? A gente não consegue receber uma remessa só com sonário cedente e fazer dois fluxos apartados para dois fundos aqui, tá? Então, cara, eu mesmo vou ofertar na CER e quando no outro fundo a sessão de compra você paga eu vou acatar lá.

**Guilherme Moreira:** Tá? É só a junção dos dois fluxos. Então ali o de Tá,

  
  

### **00:11:04**

  

**Thiago Caetano:** Exato. Mas precisa ter dois envios, tá? Cadê?

**Guilherme Moreira:** beleza.

**Thiago Caetano:** Beleza. Ô, ô,

**Rodrigo Silva De Carvalho:** Então,

**Thiago Caetano:** ô R.

**Rodrigo Silva De Carvalho:** em resum em resumo, eu tenho que validar, a gente valida hoje lá nocionário, no atual, e aí diante da resposta com sucesso, a gente submeteria para vocês via PI a baixa desse lote que a gente separou paraa venda.

**Thiago Caetano:** Perfeito.

**Rodrigo Silva De Carvalho:** No grande resumo. É isso.

**Thiago Caetano:** Sim. Só que pode ser que os sessionários seja nós mesmos, né?

**Rodrigo Silva De Carvalho:** Sim. Beleza.

**Thiago Caetano:** Ficou claro, Rodrigo, acho que sanou todas suas dúvidas, senão pode perguntar aí, cara. à vontade.

**Rodrigo Silva De Carvalho:** Não ficou. Era essa esse elo que na minha cabeça ainda não tinha fechado assim. Qual era o início da esteira do nosso lado, inclusive? E aí, tá?

**Thiago Caetano:** Uhum.

**Rodrigo Silva De Carvalho:** Vamos só fechar esse desenho para garantir que tá tudo certo.

**Thiago Caetano:** Beleza. Boa, Rafa.

  
  

### **00:12:18**

  

**Thiago Caetano:** Eu eu tenho uma dúvida aqui. Vou aproveitar a agenda.

**Rafael Macedo:** Manda aí.

**Thiago Caetano:** Você você e Fabio Margulieschegou entrando em contato comar. Eu acho que você pode ter comenta aqui mais cedo.

**Rafael Macedo:** Entrei em contato com Angá.

**Thiago Caetano:** que

**Rafael Macedo:** Sim, mas o Miguel tá de férias e ele quem encra nessa parte, viu? De Então eles não trouxeram nenhum retorno ainda pra gente.

**Thiago Caetano:** mas que que vocês estão expectativa de não ter que passar pelo sistema

**Rafael Macedo:** Assim, depende, viu Thiago?Agora que você trouxe o ponto da endbank, eu acho que era algo que a gente não tinha pensado. Se tiver obrigatoriedade de passar pelo end, eu acho que é ajustar o nosso fluxo de passar pelo também.

**Thiago Caetano:** É o

**Rafael Macedo:** Não sei o quanto complexo isso é do lado do Gui e da Elisa, mas eu entendo que a lógica seria a mesma. Tá bom?

**Thiago Caetano:** tá. É porque eh como vocês têm outros fundos para angar, vocês vão continuar fazendo sessão com eles de toda maneira, né?

  
  

### **00:13:09**

  

**Thiago Caetano:** Agora o Auto 10,

**Rafael Macedo:** Uhum.

**Thiago Caetano:** a gente poderia aproveitar o sistema, só que se eu migrar Auto 10 pro sistema novo, paraas fotas novas e vocês a continuar enviando os dados pra gente, a gente tem que começar a puxar eles aqui para apresentar as fotos novas para eles começar a desenvolver de lá, tá?

**Rafael Macedo:** Entendi.

**Thiago Caetano:** Entendeu?

**Rafael Macedo:** Tá bom.

**Thiago Caetano:** Por isso que por isso que é um pouco mais urgente que os outros fundos, porque agora se o envio vier de vocês,

**Rafael Macedo:** Угу.

**Thiago Caetano:** aí por exemplo mesmo fluxo combank, vocês sobem lá na angar, eles validam, só que quem envia pro hub é vocês, em vez de ser a própria angar, sabe? Eu acho que é o melhor cenário aqui na minha cabeça. Continua subindo lá normal, mas comunicação Kanastraacreditas mantém, entendeu? Em vez de ser angar Kanastra.

**Rafael Macedo:** Entendi. Poderia ser um de acordo do lado deles e a gente que dispara o evento.

**Thiago Caetano:** Isso aí.

**Rafael Macedo:** Tá bom. Acho que é pra gente pensar ali, viu?

  
  

### **00:14:05**

  

**Rafael Macedo:** Rafa.

**Thiago Caetano:** E aí a gente coloca uma uma etapa de aprovação do gestor ali onde o analista lá do fundo pode entrar e aprovar para ver se realmente são os mesmos contratos, mesmo valor que ele tinha validado no sistema dele. E aí não precisa dar enviar os comandos pra gente, tá?

**Rafael Macedo:** Tá bom.

**Elisa Basbaum De Souza Vieira:** Eu ia perguntar meio como que funciona hoje. Eu ten um pouco contexto dessa parte desse auto 10 que tá com Angel 10.

**Thiago Caetano:** que es teritado essa

**Elisa Basbaum De Souza Vieira:** Enfim, eh, é toda a comunicação passa por eles ou é só da sessão? Ou é eles só o que que eles fazem exatamente? Só para eu entender o que que a gente estaria mudando aqui.

**Rafael Macedo:** É só a validação da sessão.

**Elisa Basbaum De Souza Vieira:** Ah,

**Rafael Macedo:** As outras operações eles já nem olham mais,

**Elisa Basbaum De Souza Vieira:** só na sessão.

**Rafael Macedo:** tipo renegociação que você quer saber?

**Elisa Basbaum De Souza Vieira:** É tipo baixa renegociação,

  
  

### **00:14:51**

  

**Rafael Macedo:** Não.

**Elisa Basbaum De Souza Vieira:** tal. Isso já é direto com canastro,

**Rafael Macedo:** Direto com a Kanastra.

**Elisa Basbaum De Souza Vieira:** tá?

**Thiago Caetano:** Ele só vai ali dar uns critérios de elegibilidade do fundo. M. Beleza? Só que a gente consegue fazer isso tudo aqui, sabe? Por isso que você tentando nessa abordagem a gente já faz com auto 11 também,

**Elisa Basbaum De Souza Vieira:** Uhum.

**Thiago Caetano:** né?

**Elisa Basbaum De Souza Vieira:** Sim. Tá.

**Thiago Caetano:** E são os mesmos critérios, inclusive. Beleza,

**Elisa Basbaum De Souza Vieira:** Beleza.

**Thiago Caetano:** bom demais. Estamos avançando bem, então precisar aí só me ligar, mandar mensagem aqui. Se precisar movimentar a turma tiver alguma demora, não resposta, você me cham no privado aqui, eu me digo e a gente resolve, tá? Alguma coisa blocando aí. Что?

**Rodrigo Silva De Carvalho:** Ещё

**Rafael Macedo:** Oi, Elisacronograma tá tudo certo? Aqueles que tavam que a gente tinha estendido um pouco mais o prazo, agora eles estão alinhados. Tem algum em andamento ainda?

**Elisa Basbaum De Souza Vieira:** Tá em andamento agora, liquidação e abertura que já tava,

**Rafael Macedo:** Tá bom,

**Elisa Basbaum De Souza Vieira:** mas tá no finalmente.

**Rafael Macedo:** entendi.

**Elisa Basbaum De Souza Vieira:** Mas a gente já terminou a renegociação e a parte maior de todas, que é fundação e primeira sessão

**Rafael Macedo:** Fechou. Tá bom.

**Thiago Caetano:** Boa.

**Rafael Macedo:** Beleza, então.

**Rodrigo Silva De Carvalho:** Valeu pessoal,

**Rafael Macedo:** Valeu,

**Rodrigo Silva De Carvalho:** até mais.

**Rafael Macedo:** gente.

**Thiago Caetano:** Valeu, pessoal. Co?

  
  

### **A transcrição foi encerrada após 00:16:31**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr