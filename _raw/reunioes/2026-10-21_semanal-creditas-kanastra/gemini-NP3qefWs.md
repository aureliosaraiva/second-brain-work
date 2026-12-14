# **ð Observações**  

 out. 21, 2026

## **Semanal Creditas \<\> Kanastra**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com.br) [Rafael Macedo](mailto:rafael.macedo@creditas.com) <thiago.caetano@kanastra.com.br> [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Ingrid Rodrigues](mailto:ingrid.rodrigues@creditas.com) [Guilherme Moreira](mailto:guilherme.moreira@creditas.com.br) <joana.dias@kanastra.com.br> <adriano.birnfeld@kanastra.com.br> <pedro.nogueira@kanastra.com.br> <daniel.bastos@kanastra.com.br> [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Semanal Creditas \<\> Kanastra](https://calendar.google.com/calendar/event?eid=NmtwOXR0MGVyOHZtZnNsNm0yZW1vdGc4dmRfMjAyNjEwMjFUMTIzMDAwWiBmYWJpby5tYXJndWxpZXNAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/17QqlTtNSBUYJB1Jez1ALwmNzhqcudKl2-1dNP3qefWs/edit?usp=drive_web&tab=t.l3plyf6urylu) 

  
  

### **Resumo**

Reunião abordou regularização do fundo e exigências de conciliação e cronograma de migração  
  
**Regularização e Conciliação**  
Fundo Times 4 regularizado com debates sobre exigências técnicas de conciliação.  
  
**Cronograma de Migração**  
Migração em andamento mantendo prazos ágeis para notificações de pagamento sem riscos.  
  
**Termos de Crédito**  
Inclusão de termos de crédito consignado avaliada para estimativa de prazo futura.

  
  

### **Decisões**

## **Alinhada**

  - **Envio imediato de avisos de pagamento** Ficou acordado que as comunicações de pagamento serão enviadas no momento em que o banco avisar, sem aguardar D+1.
  - **Inclusão de termos de crédito consignado** Ficou decidido que a validação de termos de CCB de crédito consignado será incluída no desenvolvimento junto aos termos de home.
  - **Prioridade para conciliação automática** A equipe alinhou que a conciliação automática terá prioridade sobre o lastro, com estimativas de prazo a serem apresentadas na semana seguinte.

  
  

### **Próximas etapas**

  - \[Elisa Basbaum De Souza Vieira\] Estimar prazos de desenvolvimento: Estimar o tempo necessário para implementar a conciliação automática de pagamentos um para um e o envio das informações de lastro para as operações de Home e Auto Consignado.
  - \[Elisa Basbaum De Souza Vieira\] Comunicar estimativas: Notificar a equipe de Maíra Pincerato sobre as estimativas de desenvolvimento para as mudanças de conciliação e lastro na próxima semana.
  - \[Elisa Basbaum De Souza Vieira\] Ajustar conciliação: Implementar a conciliação automática de pagamentos de forma que o envio das informações ocorra imediatamente após o aviso do banco.

  
  

### **Detalhes**

**Status do Fundo Times 4 e Requisitos de Conciliação**: Maíra Pincerato iniciou a discussão informando que o fundo Times 4 está regularizado no que tange ao lado de lá ([00:03:00](https://docs.google.com/document/d/17QqlTtNSBUYJB1Jez1ALwmNzhqcudKl2-1dNP3qefWs/edit?ouid=108913238464406425154#heading=h.cbtmc1qgtr1p)). Elisa Basbaum De Souza Vieira questionou a obrigatoriedade do envio de informações detalhadas de pagamento, como o número do boleto e identificadores de ponta a ponta, para as conciliações, argumentando que a exigência não havia sido informada no início das integrações e que implementá-la demandará um esforço técnico considerável que vai além de uma simples alteração no payload ([00:03:52](https://docs.google.com/document/d/17QqlTtNSBUYJB1Jez1ALwmNzhqcudKl2-1dNP3qefWs/edit?ouid=108913238464406425154#heading=h.babwz6c0hxmk)).

-----

**Importância da Conciliação Um para Um**: Maíra Pincerato explicou que a conciliação individualizada de um para um é essencial para prevenir problemas históricos de conciliação, duplicidades e falhas operacionais em operações de alta volumetria, ressaltando que essa diretriz faz parte da documentação padrão da interface de programação de aplicações ([00:05:20](https://docs.google.com/document/d/17QqlTtNSBUYJB1Jez1ALwmNzhqcudKl2-1dNP3qefWs/edit?ouid=108913238464406425154#heading=h.eogxbq5sphsg)). Maíra Pincerato também destacou que o endurecimento das exigências regulatórias torna indispensável a mitigação de erros operacionais por meio desse modelo de conciliação ([00:06:35](https://docs.google.com/document/d/17QqlTtNSBUYJB1Jez1ALwmNzhqcudKl2-1dNP3qefWs/edit?ouid=108913238464406425154#heading=h.yi13ykq5nuga)).

-----

**Cronograma de Migração e Envio de Notificações de Pagamento**: Ingrid Rodrigues perguntou se a implementação da conciliação poderia ser postergada para após a migração dos fundos, ao que Maíra Pincerato ponderou que o tombamento já está em andamento (com o fundo Auto Homes já migrado e o Times 4 migrando no dia), orientando que a equipe trabalhe em um prazo ágil sem que isso paralise o cronograma ([00:08:11](https://docs.google.com/document/d/17QqlTtNSBUYJB1Jez1ALwmNzhqcudKl2-1dNP3qefWs/edit?ouid=108913238464406425154#heading=h.smmnfqqtzmb5)). Elisa Basbaum De Souza Vieira propôs antecipar o envio das comunicações de pagamento do formato D mais um para o momento em que o banco notifica a quitação do boleto, recebendo confirmação de Maíra Pincerato de que o sistema executa novas tentativas de correspondência para dois dias anteriores e posteriores ([00:09:08](https://docs.google.com/document/d/17QqlTtNSBUYJB1Jez1ALwmNzhqcudKl2-1dNP3qefWs/edit?ouid=108913238464406425154#heading=h.vncn6top5yy)). Rafael Macedo questionou sobre riscos de saldo negativo no caixa do fundo, e Maíra Pincerato esclareceu que não há riscos, pois a baixa só ocorre após a confirmação efetiva do saldo junto ao banco ([00:09:55](https://docs.google.com/document/d/17QqlTtNSBUYJB1Jez1ALwmNzhqcudKl2-1dNP3qefWs/edit?ouid=108913238464406425154#heading=h.la81x8lfzrb3)).

-----

**Inclusão de Termos de Crédito Consignado e Estimativa de Esforço**: Maíra Pincerato solicitou que, concomitantemente ao desenvolvimento das cédulas de crédito bancário de home equity, a equipe também inclua os termos de crédito consignado, visto que a empresa IDT não disponibiliza esses dados posteriormente e a validação de lastro deve ocorrer obrigatoriamente no momento da entrada ([00:10:42](https://docs.google.com/document/d/17QqlTtNSBUYJB1Jez1ALwmNzhqcudKl2-1dNP3qefWs/edit?ouid=108913238464406425154#heading=h.malmmtgp7qrh)). Elisa Basbaum De Souza Vieira afirmou que avaliará o esforço necessário para a extração desses dados e se comprometeu a apresentar uma estimativa de prazo na semana seguinte para definir o cronograma de transição do fluxo atual ([00:12:34](https://docs.google.com/document/d/17QqlTtNSBUYJB1Jez1ALwmNzhqcudKl2-1dNP3qefWs/edit?ouid=108913238464406425154#heading=h.yyhyvlm38i63)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=N7-h1y_UCpYSQ9VTOboJDxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 21, 2026

## **Semanal Creditas \<\> Kanastra - Transcrição**

### **00:00:06**

  

**Elisa Basbaum De Souza Vieira:** E aí?

**Ingrid Rodrigues:** Ja.

**Elisa Basbaum De Souza Vieira:** Ai

**Ingrid Rodrigues:** Nossa pauta é o lote de hoje, a questão dos boletos, né? Ela

**Elisa Basbaum De Souza Vieira:** eu não sei o que eu vou fazer com amor eu entro em reunião

**Ingrid Rodrigues:** não gosta de reunião.

**Elisa Basbaum De Souza Vieira:** Não, também não gosto da ona. Tá muito jant.

**Ingrid Rodrigues:** com

**Guilherme Moreira:** Bom dia. Bom dia.

**Ingrid Rodrigues:** Bom dia.

**Elisa Basbaum De Souza Vieira:** Bom dia.

**Ingrid Rodrigues:** Como é que você tá?

**Guilherme Moreira:** Melhor, melhor. Nossa, de manhã se eu não conseguia pisar no chão, velho.

**Ingrid Rodrigues:** Gripu.

**Guilherme Moreira:** Acho que sim.

**Elisa Basbaum De Souza Vieira:** Ixe,

**Guilherme Moreira:** Sinusite assim na cara. Nossa,

**Rodrigo Silva De Carvalho:** E aí,

**Elisa Basbaum De Souza Vieira:** mas melhor euou remédio.

**Rodrigo Silva De Carvalho:** Ja.

**Guilherme Moreira:** de cabeça pouquinho melhor.

**Rafael Macedo:** Bom dia,

**Elisa Basbaum De Souza Vieira:** Bom dia,

**Ingrid Rodrigues:** Tá bom.

**pedro nogueira:** Bom dia, pessoal.

**Ingrid Rodrigues:** Bom dia, M.

**Elisa Basbaum De Souza Vieira:** Como é que o Pedro tem poderes de entrar na nossa agenda sem a gente precisar liberar ele?

  
  

### **00:02:09**

  

**Maíra Pincerato:** Olá,

**pedro nogueira:** Boa pergunta.

**Elisa Basbaum De Souza Vieira:** Bom dia.

**Maíra Pincerato:** bom dia, gente.

**Rodrigo Silva De Carvalho:** Deve ser a configuração do invite que não tá bloqueando quem é guest.

**Rafael Macedo:** Bom dia, Ja.

**Elisa Basbaum De Souza Vieira:** É, pode ser, mas a maioria eu tive que porque a gente teve que liberar. Loucura.

**Maíra Pincerato:** Mas sabe por eu acho que é isso? Porque apesar de você, o meu link, você me manda pro meu e-mail canastra, eu não entro aqui com o meu e-mail canastra porque por algum motivo o meu Chrome ele tá linkado no meu e-mail,

**Elisa Basbaum De Souza Vieira:** Ah,

**Maíra Pincerato:** sabe aquelas coisas assim? Deve ser isso até,

**Elisa Basbaum De Souza Vieira:** pode ser.

**Maíra Pincerato:** gente, eu tô meio tô torcindo, tá? Então, se eu começar a torcer aqui, peço até desculpas adiantadas, que acho que a virose me pegou.

**Rafael Macedo:** He.

**Elisa Basbaum De Souza Vieira:** Tudo bem, São Paulo, né? Não, nem São Paulo, né?

**Maíra Pincerato:** É,

**Elisa Basbaum De Souza Vieira:** Mas então o clima.

  
  

### **00:03:00**

  

**Maíra Pincerato:** mas mesmo assim eu acho que que a minha imunidade já tava meio baixa, sabe? E aí,

**Elisa Basbaum De Souza Vieira:** Aham.

**Maíra Pincerato:** enfim, fui pega.

**Elisa Basbaum De Souza Vieira:** É melhoras. Eh, vai alguém lado da canastra,

**Maíra Pincerato:** Eh, talvez o Adriano entre, mas eu não tenho certeza. Elisa,

**Elisa Basbaum De Souza Vieira:** tá? Então, acho que a gente pode começar.

**Maíra Pincerato:** acho que a gente pode ir começando. E aí, eu queria até começar falando que tá OK o tempos quatro. Você pode virar do lado de vocês, tá? Eu ia escrever ali, acabei de sair de uma outra reunião, por isso que eu não consegui voltar contigo ainda. Belê,

**Elisa Basbaum De Souza Vieira:** Beleza. Aí a gente vai ligar aqui, aí a gente acompanha. Era meu primeiro também para entender.

**Maíra Pincerato:** beleza.

**Elisa Basbaum De Souza Vieira:** E se teve algum demora maior,

**Maíra Pincerato:** Boa.

**Elisa Basbaum De Souza Vieira:** alguma coisa?

**Maíra Pincerato:** Não, na verdade foi muito mais assim a gente pegar e executar todos os pontos.

  
  

### **00:03:52**

  

**Maíra Pincerato:** E inclusive uma dúvida que eu tô aqui, que eu acho que para esse fundo a gente vai ter exatamente o mesmo cenário, é a questão das conciliações ali, né?

**Elisa Basbaum De Souza Vieira:** Sim.

**Maíra Pincerato:** Que é o que eu tava discutindo e explicando pro pessoal onde a gente tava. Acho que é um dos temas que a gente que eu até queria ver com vocês, assim, acho que para isso talvez Adriana fosse importante, mas se você puder atualizar o que que você tem tratado ali com eles, eu te agradeço, Elisa,

**Ingrid Rodrigues:** Ja.

**Maíra Pincerato:** que que você precisa do nosso lado para estimar,

**Elisa Basbaum De Souza Vieira:** Nej.

**Maíra Pincerato:** enfim, pra gente tentar entender time até paraa gente ter aqui dentro e saber como que a gente vai fazer, por quanto tempo e tudo mais, né?

**Elisa Basbaum De Souza Vieira:** É, eu acho que é mais entender o por que a gente precisa mandar, porque não lá no começo, quando a gente começou a fazer as integrações, não foi informado pra gente que isso era uma coisa obrigatória que a gente informasse para vocês, o pagamento, nosso número do boleto, essas informações.

  
  

### **00:04:43**

  

**Maíra Pincerato:** Sto

**Elisa Basbaum De Souza Vieira:** E pra gente puxar aqui, dá para fazer? Tá, só que tem um esforço que a gente vai ter que fazer para que isso funcione. Não é um esforço baixo, tá?

**Maíra Pincerato:** Угуm.

**Elisa Basbaum De Souza Vieira:** Não é algo simples. Não é só pegar uma informação que a gente já tem simplesmente adicionar no payload.

**Maíra Pincerato:** Угу.

**Elisa Basbaum De Souza Vieira:** E aí o que eu queria mais era entender o por que a gente precisa mandar, já que a gente consegue pular essa parte, então por que ela é tão importante e aí pra gente entender e encaixar aqui, porque a gente já vai ter que fazer aquela parte ali de home, de mandar CCB no Pelad, que também não é algo tão simples pra gente.

**Maíra Pincerato:** Uhum.

**Elisa Basbaum De Souza Vieira:** Então é mais organizar tudo que a gente ainda tem que fazer isso.

**Maíra Pincerato:** Tempo desenvolvimento. Uhum.

**Elisa Basbaum De Souza Vieira:** E aí prioridades aí, enfim, é mais isso que a gente precisa entender,

  
  

### **00:05:20**

  

**Maíra Pincerato:** Tá.

**Elisa Basbaum De Souza Vieira:** tá?

**Maíra Pincerato:** Vamos lá.

**Elisa Basbaum De Souza Vieira:** M.

**Maíra Pincerato:** Eh, primeiro, a gente tá pulando a conciliação, não é o ideal. O certo é a gente ter a conciliação um para um.

**Ingrid Rodrigues:** Sì.

**Maíra Pincerato:** Acho que grande parte da gente ter problemas de conciliação históricos é justamente porque a gente não

**Ingrid Rodrigues:** Что?

**Maíra Pincerato:** faz o um para um, tá? Então, a partir do momento que a gente consegue fazer ter essa informação do end to endetos e das dos nos pagamentos, a gente consegue fazer uma conciliação para um que inclusive vai melhorar nossa vida em termos de desconciliação de de estoques. Beleza? Então, é muito importante a gente tá fazendo isso ativamente de passar. O certo é a gente sempre buscar fazer um para um e não por saldo, porque isso evita muito desconciliação, conciliações erradas, duplicidades e n outras coisas que a gente enfrenta bastante nessas operações de alta volumetria. Então é muito importante, tá? É uma das coisas, eu não sei te dizer porque que isso não foi tratado desde lá de trás, porque a maioria das nossas operações que rodam com conciliação automática, aliás, todas que rodam com conciliação automática e que tem um resultado muito positivo, elas têm essa característica do envio, do end to end, eh, dos pagamentos.

  
  

### **00:06:35**

  

**Maíra Pincerato:** Então eu não sei te dizer, vou até atrás, porque foi algo que me causou estranheza. Quando você virou, falou assim: "Ah, isso não foi falado, me causou bastante estranheza, uma vez que a gente trabalha até antes, tá? Antes no Tech Hub, com quem já era integrado via API, a gente já trabalhava com o envio dessas informações para que a conciliação aconteça de forma automática. Então, eh, é por isso que a gente precisa. A gente não pode manter dessa forma. a gente tá caminhando, o regulador tá cada vez mais exigente, a gente tá caminhando cada vez para um lugar em que a gente mitigue mais os erros operacionais e qualquer ponto. E isso eh da conciliação C1 para um tá intrínseco aí, tá?

**Elisa Basbaum De Souza Vieira:** Tá.

**Maíra Pincerato:** Para todas elas.

**Elisa Basbaum De Souza Vieira:** Não,

**Maíra Pincerato:** Eh,

**Elisa Basbaum De Souza Vieira:** eu acho que não foi fal assim, talvez não foi falado porque como a gente nunca mandou,

**Maíra Pincerato:** pode ser.

**Elisa Basbaum De Souza Vieira:** a gente também não perguntou e aí também ficou isso,

  
  

### **00:07:21**

  

**Maíra Pincerato:** É isso.

**Elisa Basbaum De Souza Vieira:** tipo,

**Maíra Pincerato:** E do nosso lado,

**Elisa Basbaum De Souza Vieira:** não e que funciona assim.

**Maíra Pincerato:** como pra gente É isso. Pro nosso lado, como intrínseco na PI, o que que eu até ontem até perguntei pro Dani, o Dani falou assim: "Cara, na nossa documentação tinha, só que eu acho que como vocês não mandam, talvez ficou esse Miss Understú aí. Eu acho que agora a gente sentar e ver quanto tempo vocês precisam para fazer esse ajuste." Na minha opinião, até te adiantando, tá?

**Elisa Basbaum De Souza Vieira:** M.

**Maíra Pincerato:** em relação a lastro. Para mim, esse é mais importante, porque a gente tem muito problema de conciliação. Eu acho que isso já vai ajudar bastante. E uma vez feito, você acaba eh ajudando todas as estruturas, tá? Acho que a gente ficar bypassando isso e continuar por saldo, a gente pode encorrer em perpetuar problemas de conciliação,

**Ingrid Rodrigues:** Eu

**Maíra Pincerato:** que eu acho que é algo que a gente tem um valor agregado maior. Enquanto os lastros, bem ou mal, a gente já troca.

  
  

### **00:08:11**

  

**Maíra Pincerato:** E se a gente precisar, vocês têm, a gente vai trocar. Então, se a gente for falar numa ordem de prioridade, com certeza eu cons colocaria a conciliação automática primeiro.

**Elisa Basbaum De Souza Vieira:** Tá bom.

**Ingrid Rodrigues:** acho que tem mais uma questão aqui que são os prazos, né? A gente tá correndo o cronograma aqui para fazer a migração dos fundos. Seria um problema se isso ficasse para depois das migração dos fundos?

**Maíra Pincerato:** Não, porque já tá ficando, né? a gente já migrou o o Auto Homes e a gente tá migrando hoje ao Tempos 4,

**Ingrid Rodrigues:** Uhum.

**Maíra Pincerato:** então eu entendo que não tá inrid. Eh,

**Ingrid Rodrigues:** Tá bom.

**Maíra Pincerato:** acho que só a gente trabalhar num prazo assim o mais rápido possível, porque é como eu te disse, isso vai ser muito bom para todas as operações, mas eu não vejo o problema, uma vez que a gente já começou os tombamentos sem isso mesmo,

**Ingrid Rodrigues:** Sim.

**Maíra Pincerato:** tá?

**Elisa Basbaum De Souza Vieira:** Tá. Eh, aí uma dúvida. dúvida que aí então aí eu não sei até se resolveria uma das coisas que a gente colocou, já que a gente tá falando disso, o a gente pegou um processo que existia que era feito com KNAB e a gente meio que moveu ali paraa API

  
  

### **00:09:08**

  

**Maíra Pincerato:** Так.

**Elisa Basbaum De Souza Vieira:** e aí o operacional a gente também é uma questão também de não mudar simplesmente tudo que a gente já fazia de uma forma para fazer agora, mas aí talvez com essa conciliação a gente até resolva um ponto que a gente colocou aqui. Hoje a gente tá deixando para enviar as comunicações de pagamento em D mais um, porque quando o dinheiro cai na conta do fundo.

**Maíra Pincerato:** Tá bom.

**Elisa Basbaum De Souza Vieira:** Eh, com isso da gente mandar essa conciliação que vocês vão ter a visibilidade também de boleto e etc, precisamos continuar fazendo isso ou a gente pode avisar na hora que o banco avisa pra gente que o boleto foi pago, a gente também pode avisar isso,

**Maíra Pincerato:** você já pode avisar, porque assim, a gente olha dois dias para trás, dois dias paraa frente o tempo inteiro. Então,

**Elisa Basbaum De Souza Vieira:** tá?

**Maíra Pincerato:** se você mandar o comando ele descasar um dia paraa frente, a hora que bater eu vou continuar conciliando até eu conseguir. Eu faço retry dois dias para trás, dois dias paraa frente.

  
  

### **00:09:55**

  

**Maíra Pincerato:** Defult. Então você pode você pode mandar no tempo que você conseguir, a hora que o recurso cair a gente vai bater, vai conciliar.

**Elisa Basbaum De Souza Vieira:** Tá.

**Maíra Pincerato:** Tá

**Elisa Basbaum De Souza Vieira:** Tá. Então fica até mais fácil, melhor até porque hoje a gente tá esperando.

**Maíra Pincerato:** legal.

**Elisa Basbaum De Souza Vieira:** Então a gente pode tirar mais um e aí a partir do momento que o banco avisar a gente a gente já vai disparar para vocês ao mesmo na hora o pagamento,

**Maíra Pincerato:** Boa.

**Elisa Basbaum De Souza Vieira:** tá bom? M.

**Maíra Pincerato:** Oi, Rafa. Diga aí.

**Rafael Macedo:** Não tem risco do caixa do fundo ficar negativo, mano.

**Maíra Pincerato:** Não tem. Porque você vai me mandar o a conciliação. Eu só vou baixar a hora que eu tiver saldo, a hora que eu bater no banco e eu tiver o saldo. Então, ó, se a baixa chegar antes, o que vai acontecer é que ela vai ficar assim em standby aqui para mim, até que eu consiga bater no banco e achar ela, entendeu?

  
  

### **00:10:42**

  

**Rafael Macedo:** Tá bom? E o retorno pra gente vai ser só quando você tiver sucesso,

**Maíra Pincerato:** Perfeito. Só quando eu tiver sucesso,

**Rafael Macedo:** tá bom?

**Maíra Pincerato:** tá?

**Rafael Macedo:** M.

**Maíra Pincerato:** Então a gente não tem esse risco aí, não. É mais que a gente olha para uma janelinha um pouco maior. Eu acho que isso acaba ajudando, tá?

**Elisa Basbaum De Souza Vieira:** Beleza? Então a gente então vai focar nisso e depois a gente vai fazer a parte da CCB de home, que é o que era o ponto principal.

**Maíra Pincerato:** Isso. E aí, Elisa, eh, até trazer uma coisa que a gente discutiu na nossa reunião de Ops Management semana passada, que a gente tinha falado em que a gente ia verificar o que que a gente conseguia fazer para descer os termos de auto do IDT, né, pra gente conseguir fazer essa leitura e não precisar do envio dos de alto. a gente entrou com eles, cara, a gente não tem como puxar, eles não disponibilizam, tá? O que a gente deveria estar fazendo no fluxo normal aqui é a gente fazer a validação disso antes mesmo da sessão, porque isso é uma é um lastro, né?

  
  

### **00:11:46**

  

**Maíra Pincerato:** Então eu deveria estar olhando para isso antes mesmo de fazer a sessão. É, então, considerando que vocês vão ter que ver pr as de home, a gente queria muito que vocês colocassem também pra as de alto, tá? Tá? Porque qual é o fluxo ideal? O fluxo ideal é você me mandar isso no momento da sessão, do mesmo jeito que a gente vai precisar das de home, para que eu faça a validação do lastro no momento da entrada. Esse é o fluxo correto e ideal. Então, como a gente tem essa problemática de não conseguir buscar na IDT, tá? A gente, enfim, explorou com eles e tudo mais, a gente não consegue descer esses termos depois, a gente teria que fazer uma validação posterior de lastro. E como a gente vai ter que fazer esse desenvolvimento, eu queria que você programasse para colocar também os de

**Elisa Basbaum De Souza Vieira:** e consegui nada, né?

**Maíra Pincerato:** conseguir.

**Elisa Basbaum De Souza Vieira:** Tá bom,

**Maíra Pincerato:** Perfeito.

**Elisa Basbaum De Souza Vieira:** tá bom,

**Maíra Pincerato:** Você entendeu?

  
  

### **00:12:34**

  

**Elisa Basbaum De Souza Vieira:** tá bom. É,

**Maíra Pincerato:** Vai por aí.

**Elisa Basbaum De Souza Vieira:** a gente a gente vê aqui que pra gente são lugares diferentes, mas eu acho que é mais simples as de alto consignado do que as de home.

**Maíra Pincerato:** Beleza. E aí eu eu de verdade eu volto a dizer que eu acho que é mais importante a gente trabalhar primeiro na conciliação e depois nessa questão do lastro, porque eventualmente a gente vai se ajudar aqui se a gente tiver alguma necessidade disso antes, tá? Eu acho que é mais importante,

**Elisa Basbaum De Souza Vieira:** Tá bom.

**Maíra Pincerato:** tá?

**Elisa Basbaum De Souza Vieira:** Tá bom.

**Maíra Pincerato:** Eu

**Elisa Basbaum De Souza Vieira:** Aí a gente a gente vai ter que entender aqui o esforço que a gente vai ter para pegar esses dados. Mas aí eu acho que a gente continua migrando, deixa da forma que tá pulando a pontilhação. A hora que a gente conseguir, não é que a gente não vai fazer isso agora, tá?

  
  

### **00:13:14**

  

**Elisa Basbaum De Souza Vieira:** Que a gente vai esperar fazer outra coisa primeiro,

**Maíra Pincerato:** ent Não, eu entendi.

**Elisa Basbaum De Souza Vieira:** mas é o o timing de quanto tempo a gente vai levar para fazer,

**Maíra Pincerato:** Entendi.

**Elisa Basbaum De Souza Vieira:** tá?

**Maíra Pincerato:** Não, tá super claro.

**Elisa Basbaum De Souza Vieira:** Aí a gente avisa.

**Maíra Pincerato:** Se você na semana que vem conseguir trazer uma estimativa para eu alinhar com o pessoal aqui também, porque são duas coisas que a gente vai alinhar. Quanto tempo a gente vai conviver com esse fluxo do bypassés aí das conciliações e quanto tempo que a gente ainda convive com o fluxo meio errado em relação aos lastros.

**Elisa Basbaum De Souza Vieira:** Tá bom.

**Maíra Pincerato:** Tá beleza,

**Elisa Basbaum De Souza Vieira:** Beleza.

**Maíra Pincerato:** isso. Não sei se vocês têm mais algum ponto.

**Elisa Basbaum De Souza Vieira:** Do meu também. Sei se Rafa,

**Maíra Pincerato:** Chamos,

**Elisa Basbaum De Souza Vieira:** Rafa tem algum ponto ali

**Maíra Pincerato:** Rafa.

**Rafael Macedo:** Nenhum aqui do meu lado.

**Maíra Pincerato:** Maravilha. Então gente, vocês precisaram, ó, hoje o que vocês precisarem de suporte, chama o Pedro, pode me chamar também. Eu tô com uma uma agenda bem travada aqui, mas aí qualquer coisa o Pedro me pinga aqui. A gente tá com o Adriano olhando também que vocês tiverem de problema. Teoricamente as primeiras parametrizações que tiveram que ser feitas quando a gente fez o tombamento do do Alto 11 já foram feitas. A gente não deveria ter mais nenhum problema dos que a gente pegou no primeiro, mas qualquer coisa a gente tá com o time aqui. Pode chamar o Pedro que ele vai acionando a gente em paralelo. Beleza?

**Elisa Basbaum De Souza Vieira:** Fechado. Muito obrigado.

**Maíra Pincerato:** Tá bom, gente. Obrigada, viu? Até mais.

**Elisa Basbaum De Souza Vieira:** É.

**Maíra Pincerato:** Ciao.

**Elisa Basbaum De Souza Vieira:** É,

**Maíra Pincerato:** Ciao.

**Elisa Basbaum De Souza Vieira:** tchau.

**pedro nogueira:** Tem mais, turma. M.

  
  

### **A transcrição foi encerrada após 00:14:47**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr