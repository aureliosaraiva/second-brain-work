# ð Observações  

 mai. 14, 2026

## \[Contracts\] Daily

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA1MTRUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1eZFf54cF4V4SfnxPRuna--rCWJqD6txJzen65qd7fOk/edit?usp=drive_web&tab=t.3zo134k3spvb) 

  
  

### Resumo

Reunião de alinhamento técnico abordou status de API, testes de ambiente e planejamento de épicos futuros.  
  
**Status API e ambiente**  
Configuração da plataforma BSP exige ajustes manuais em staging por falta de automação. Testes de microserviços avançam após resolução de dificuldades iniciais.  
  
**Planejamento e suporte**  
Equipe aguarda criação de épicos para iniciar atividades. Impedimentos de execução serão coordenados para viabilizar o fluxo de trabalho.  
  
**Falhas e padrões contratuais**  
Investigação de logs identificou problemas em pagamentos e configurações de fila. Decisão tomada: validar template do contrato CCB Filha via comparação documental.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Maicon Barbosa Fiuza\] Reenviar Revisão: Subir ajuste de código novamente.
  - \[Maicon Barbosa Fiuza\] Enviar Item: Mandar item recém-aberto para revisão.
  - \[Renata Dias Batista\] Executar Testes: Fazer testes em microserviços no ambiente stage.
  - \[Gu\] Mapear Atividades: Mapear novas atividades de trabalho.
  - \[Henrique Luiz Sousa\] Criar Épicos: Contatar Gu sobre a criação de épicos. Criar novos itens, se necessário.
  - \[Renato Filippelli\] Compartilhar Contrato: Enviar PDF do template de contrato recebido via Slack ou e-mail.
  - \[Renato Filippelli\] Rodar Teste: Executar teste com a flag do sistema ligada.
  - \[Natan Rodrigues De Oliveira\] Compartilhar Atualização: Avisar Renato sobre respostas do Gabriel ou da SCD.

  
  

### Detalhes

  - **Acesso à plataforma BSP e ambiente de staging**: Renato Filippelli e Natan Rodrigues De Oliveira discutiram o status da API, relatando que ainda não haviam recebido o evento de "debit payment". Natan orientou que a configuração deveria ser realizada na plataforma BSP, acessando o link staging.creditascd.com.br, onde os débitos devem ser configurados como zerados e a gravação deve ser realizada ([00:00:00](https://docs.google.com/document/d/1eZFf54cF4V4SfnxPRuna--rCWJqD6txJzen65qd7fOk/edit?ouid=108913238464406425154#heading=h.s6amqu1w3c67)). Renato questionou o motivo de tais procedimentos serem executados no ambiente de staging, ao que Natan explicou que ainda não possuem automação para esse processo ([00:05:37](https://docs.google.com/document/d/1eZFf54cF4V4SfnxPRuna--rCWJqD6txJzen65qd7fOk/edit?ouid=108913238464406425154#heading=h.jn7g0xbjqzzj)).
  - **Atualizações de desenvolvimento e testes**: Maicon Barbosa Fiuza informou que as evoluções estão avançando, com a "invalidation" aguardando o aceite final e os ajustes para a "encod review" já tendo sido enviados para revisão ([00:05:37](https://docs.google.com/document/d/1eZFf54cF4V4SfnxPRuna--rCWJqD6txJzen65qd7fOk/edit?ouid=108913238464406425154#heading=h.jn7g0xbjqzzj)). Renata Dias Batista mencionou que encontrou dificuldades em subir os microserviços no ambiente de staging, mas conseguiu resolver a situação e iniciou a execução de testes para verificar a necessidade de correções adicionais ([00:08:51](https://docs.google.com/document/d/1eZFf54cF4V4SfnxPRuna--rCWJqD6txJzen65qd7fOk/edit?ouid=108913238464406425154#heading=h.kskwhey9yk96)).
  - **Planejamento de épicos e novas atividades**: Maicon Barbosa Fiuza pontuou que Gu realizará o mapeamento das novas atividades hoje para que a equipe possa iniciar os "spikes". Natan Rodrigues De Oliveira confirmou que a equipe aguarda a criação dos épicos para dar início à implementação ([00:08:51](https://docs.google.com/document/d/1eZFf54cF4V4SfnxPRuna--rCWJqD6txJzen65qd7fOk/edit?ouid=108913238464406425154#heading=h.kskwhey9yk96)) ([00:11:11](https://docs.google.com/document/d/1eZFf54cF4V4SfnxPRuna--rCWJqD6txJzen65qd7fOk/edit?ouid=108913238464406425154#heading=h.urytzh832a8c)). Henrique Luiz Sousa juntou-se à discussão para verificar a existência de bloqueios, confirmando que, na ausência de impedimentos, coordenará com Gu a criação dos épicos necessários ([00:10:03](https://docs.google.com/document/d/1eZFf54cF4V4SfnxPRuna--rCWJqD6txJzen65qd7fOk/edit?ouid=108913238464406425154#heading=h.ipcefgdo502l)).
  - **Investigação de falhas em pagamentos e logs**: Natan Rodrigues De Oliveira relatou dificuldades com pagamentos que não apareciam no sistema "Bings" ([00:10:03](https://docs.google.com/document/d/1eZFf54cF4V4SfnxPRuna--rCWJqD6txJzen65qd7fOk/edit?ouid=108913238464406425154#heading=h.ipcefgdo502l)). A equipe analisou logs referentes a um erro de "Gravame automático", constatando que, embora o evento de alienação tenha sido enviado, o processo estava aguardando o desembolso ([00:11:11](https://docs.google.com/document/d/1eZFf54cF4V4SfnxPRuna--rCWJqD6txJzen65qd7fOk/edit?ouid=108913238464406425154#heading=h.urytzh832a8c)). Além disso, Natan identificou um erro na fila de "Baking Payments" indicando que ela não existe, levantando a hipótese de ser uma questão de configuração do ambiente de staging e optando por abstrair esse ponto no momento ([00:12:23](https://docs.google.com/document/d/1eZFf54cF4V4SfnxPRuna--rCWJqD6txJzen65qd7fOk/edit?ouid=108913238464406425154#heading=h.gowr3r8cxq77)).
  - **Análise do template de contrato**: Renato Filippelli levantou dúvidas sobre novas cláusulas identificadas em um contrato, questionando se eram esperadas, visto que não faziam parte do padrão "AutoCT" ([00:12:23](https://docs.google.com/document/d/1eZFf54cF4V4SfnxPRuna--rCWJqD6txJzen65qd7fOk/edit?ouid=108913238464406425154#heading=h.gowr3r8cxq77)). Natan Rodrigues De Oliveira esclareceu que o documento está utilizando o template da "CCB Filha". Ficou acordado que Renato enviará o PDF do template recebido para que Natan possa realizar uma comparação com outros documentos disponíveis ([00:13:36](https://docs.google.com/document/d/1eZFf54cF4V4SfnxPRuna--rCWJqD6txJzen65qd7fOk/edit?ouid=108913238464406425154#heading=h.8m0vejgdca15)).
  - **Próximos passos e alinhamento**: Devido a compromissos de almoço e possíveis instabilidades na ferramenta Slack, Renato Filippelli e Natan Rodrigues De Oliveira concordaram em pausar as atividades e retomar os testes e a comunicação no período da tarde. Eles reafirmaram que, caso o Slack continue apresentando problemas, utilizarão o e-mail para comunicação e manterão o alinhamento assim que houver retorno da equipe da SCD sobre as questões pendentes ([00:13:36](https://docs.google.com/document/d/1eZFf54cF4V4SfnxPRuna--rCWJqD6txJzen65qd7fOk/edit?ouid=108913238464406425154#heading=h.8m0vejgdca15)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=wToklcZi6EN4nPaCuiXxDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 14 de mai. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Renato Filippelli:** Так.  
**Natan Rodrigues De Oliveira:** E Renato tá tá dando certo aí,  
**Renato Filippelli:** Belê, cara. Acabei de rodar a API lá,  
**Natan Rodrigues De Oliveira:** mano?  
**Renato Filippelli:** de aprovar e eu tô dando uma olhada nos logs se passou para algum lugar, mas ainda não recebemos o evento de debit payment.  
**Natan Rodrigues De Oliveira:** Ah,  
**Renato Filippelli:** Ainda.  
**Natan Rodrigues De Oliveira:** vai ter que é vai ter que fazer lá no lá no plataforma BSP. Você tem acesso?  
**Renato Filippelli:** Ah, acho que esteja tem. Deixa eu  
**Natan Rodrigues De Oliveira:** Tá boa.  
**Renato Filippelli:** ver.  
**Natan Rodrigues De Oliveira:** Aí tem que falar que os débitos é zerado e colocar o gravando.  
**Maicon Barbosa Fiuza:** E aí, gente?  
**Natan Rodrigues De Oliveira:** Bom  
**Renato Filippelli:** Bom dia.  
**Natan Rodrigues De Oliveira:** dia.  
**Renato Filippelli:** Alguma coisa CD, né? o link  
**Natan Rodrigues De Oliveira:** Stage stagem creditas sccdombr. Staging.creditascd.com.br. BR  
**Renata Dias Batista:** Bom dia,  
**Renato Filippelli:** manda o link para mim, mano. Não tô conseguindo, por favor.  
**Natan Rodrigues De Oliveira:** mandar.  
   
 

### 00:05:37

   
**Erika Miwa Takahama:** Bom dia,  
**Renato Filippelli:** Bom  
**Natan Rodrigues De Oliveira:** Bom dia.  
**Renata Dias Batista:** Bom dia,  
**Renato Filippelli:** dia.  
**Renata Dias Batista:** He.  
**Natan Rodrigues De Oliveira:** Mandei.  
**Renato Filippelli:** Valeu, não tenho.  
**Natan Rodrigues De Oliveira:** Não, eu faço  
**Renato Filippelli:** Ja.  
**Natan Rodrigues De Oliveira:** aqui.  
**Renato Filippelli:** sabe se tá com IAM para pedir acesso.  
**Natan Rodrigues De Oliveira:** Eu acho que tá. Eu acho que tá. Eu posso compartilhar contigo, tá? O o meu meu acesso que eu pedi é o 11. Atualizei os débitos. Salvei Gravam  
**Renato Filippelli:** Por que que a gente tá fazendo isso no stage assim?  
**Natan Rodrigues De Oliveira:** esteja assim. Ainda não tenho uma automação. Que mais? Tem que fazer pagamento agora. Ô, bora lá. Alguém manda aí a tela.  
**Maicon Barbosa Fiuza:** Meg aparecendo já, né? Vou começar aqui pequenas evoluções. Tem esse invalidation. Tá para dar o último aceite ali pr pra pad, né?  
   
 

### 00:08:51

   
**Maicon Barbosa Fiuza:** Já tá publicado. Esse encod review eu subi o ajuste lá que você comentou. Natan, só esqueci de mandar de novo lá na trad. Aí eu já eu mando lá novamente. Mas já tá já tá com o ajust lá. E esse aqui eu acabei de abrir ele. Aí eu vou mandar lá também para revisão frame. Bom dia, R.  
**Renata Dias Batista:** Bom dia. tava com um problema ali nas micro para poder subir em stage, conseguir agora e aí eu vou fazer uns testes aqui para poder ver se tem alguma coisa para corrigir ou não.  
**Maicon Barbosa Fiuza:** Beleza. Tem um aqui, mas acho que a ti do ainda, né? Se do guia. Então, de quadro, eu acho que é isso. Gu vai mapear hoje, né, as novas atividades. Aí, acho que a gente já começa os  
**Natan Rodrigues De Oliveira:** Isso aí, ele me mandou aqui falando que já já manda,  
**Maicon Barbosa Fiuza:** spikes.  
**Natan Rodrigues De Oliveira:** né? Já já vai criar os épicos e a gente começa, tá?  
   
 

### 00:10:03

   
**Natan Rodrigues De Oliveira:** Beleza,  
**Maicon Barbosa Fiuza:** Beleza,  
**Renata Dias Batista:** Beleza,  
**Natan Rodrigues De Oliveira:** fechou, gente. Bom dia para vocês e bom trabalho, viu?  
**Erika Miwa Takahama:** Vadê, pessoal?  
**Natan Rodrigues De Oliveira:** Valeu,  
**Renata Dias Batista:** vale,  
**Maicon Barbosa Fiuza:** gente.  
**Natan Rodrigues De Oliveira:** falou, mano. Eu tô tentando pagar aqui, mas não tá aparecendo no Bings.  
**Renato Filippelli:** Isso é bom ou ruim? Ruim,  
**Natan Rodrigues De Oliveira:** É ruim,  
**Renato Filippelli:** né?  
**Natan Rodrigues De Oliveira:** mas eu vou eu vou pagar direto no banquinho ali e já já  
**Renato Filippelli:** Mas será que é alguma coisa que a gente  
**Natan Rodrigues De Oliveira:** mato.  
**Renato Filippelli:** mudou?  
**Natan Rodrigues De Oliveira:** Posso ver  
**Henrique Luiz Sousa:** Aí,  
**Renato Filippelli:** Bish alation  
**Henrique Luiz Sousa:** gente,  
**Natan Rodrigues De Oliveira:** aí, Henrique? Bom,  
**Henrique Luiz Sousa:** ele já acabou,  
**Renato Filippelli:** Cou  
**Natan Rodrigues De Oliveira:** já ele acabou.  
**Henrique Luiz Sousa:** tava em outra agenda, fiquei fiquei preso lá.  
**Renato Filippelli:** Угу.  
**Henrique Luiz Sousa:** Beleza. Eh, tem algum algum bloque, alguma coisa que eu ajude?  
   
 

### 00:11:11

   
**Natan Rodrigues De Oliveira:** Não tá de boa. A,  
**Henrique Luiz Sousa:** Não.  
**Natan Rodrigues De Oliveira:** a gente só tá esperando que criar os épicos ali pra gente poder implementar, né? Mas tirando isso,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** nenhum  
**Henrique Luiz Sousa:** Ah,  
**Natan Rodrigues De Oliveira:** bloque.  
**Henrique Luiz Sousa:** boa. Beleza. Eu vou dar um ping nele sobre os épicos e aí qualquer coisa eu crio também. Boa.  
**Natan Rodrigues De Oliveira:** Что?  
**Henrique Luiz Sousa:** Então, beleza, gente. Eu vou salvar uns minutinhos aqui para tentar correr com outros outros temas aqui. Valeu, gente.  
**Renato Filippelli:** Boa.  
**Henrique Luiz Sousa:** Valeu. Bom dia,  
**Renato Filippelli:** Valeu.  
**Natan Rodrigues De Oliveira:** Flor,  
**Renato Filippelli:** Será que tem a ver com isso aqui de erro de  
**Natan Rodrigues De Oliveira:** não,  
**Renato Filippelli:** gravandame?  
**Natan Rodrigues De Oliveira:** esse daí o esse daí foi o erro o erro Gravame automático lá, né? Aí eu mandei logo em cima,  
**Renato Filippelli:** Uhum.  
**Natan Rodrigues De Oliveira:** tem gravame recebido com sucesso, tal. Aí ele manda, é, ele mandou o aiting disbursement, disbursing with fix mandou evento de alienação.  
   
 

### 00:12:23

   
**Natan Rodrigues De Oliveira:** Deixa eu ver o que mais temos aqui, ó. Tem um erro aqui em baking payments. Kill does not exist. Ué, não tem a a fila inst. Meu Deus. Não, beleza. Isso aqui não é erro nosso não, mano. Eu lembro que tinha tinham falado sobre algum ponto de stage não ter uma parte de finance ali. Eu vou eu vou abstrair isso por enquanto. Eu vou confirmar no banquinho, tá?  
**Renato Filippelli:** Так. O contrato ele, eu não cheguei a comparar o de hoje versus o que você mandou lá, né? Mas eu pelo que eu observei, ele tá, deixa eu pegar ele aqui que é mais fácil. Ele veio com umas cláusulas que eu não tinha visto, mas é que a Tati deu OK, né? Que o garantidor não tinha isso aqui, né? Em AutoCT ou tinha?  
**Natan Rodrigues De Oliveira:** Acho não.  
**Renato Filippelli:** Tô  
**Natan Rodrigues De Oliveira:** Acho que não.  
**Renato Filippelli:** maluco,  
**Natan Rodrigues De Oliveira:** Acho que não. Mas esse daí não é o esse daí é o template que eu mandei,  
   
 

### 00:13:36

   
**Renato Filippelli:** tá  
**Natan Rodrigues De Oliveira:** tá?  
**Renato Filippelli:** aparecendo  
**Natan Rodrigues De Oliveira:** Então ele já tá pegando o template da CCB filha nova, né?  
**Renato Filippelli:** mesmo não criando o CCB Fig. Ou ele talvez criou o CCB  
**Natan Rodrigues De Oliveira:** Não,  
**Renato Filippelli:** Fig.  
**Natan Rodrigues De Oliveira:** eu eu acho que não tem a estrutura CCB mãe, mano. Então o contrato que tem é só ele mesmo. Mas é um ponto pra gente ver. chamar aqui o Guinho. Put, como é que confirma, bicho? Ah, tem um confirm aqui. ID, meu Deus. Stage, pelo amor de Deus. Mano, tá tá estranho. Ele não ele não montou uma requisição de pagamento. Tá estranho. Deixa eu ver quem pode me ajudar. Você  
**Renato Filippelli:** Ос.  
**Natan Rodrigues De Oliveira:** pode me mandar o o template que você recebeu, por favor. Aí eu vou comparar com os outros aqui também. Aí o R, enquanto enquanto a gente espera ali o Gabriel responder ou alguém da SCD, eh, se quiser rodar o teste com a flag ligada, aí a gente vê os ambos os casos em paralelo.  
**Renato Filippelli:** Tá bom. Pô, eu vou fazer isso, mas eu vou precisar me ausentar e acho que você vai almoçar também,  
**Natan Rodrigues De Oliveira:** Não, de boa, de boa.  
**Renato Filippelli:** né?  
**Natan Rodrigues De Oliveira:** A gente continua à tarde,  
**Renato Filippelli:** Aí a gente boa. Aí eu te mando uma mensagem e eu te mando,  
**Natan Rodrigues De Oliveira:** tá?  
**Renato Filippelli:** eu te mando o PDF. Acho que o slack tá quebrado. Não sei se já voltou não,  
**Natan Rodrigues De Oliveira:** Sério?  
**Renato Filippelli:** mas não tava dando para anexar.  
**Natan Rodrigues De Oliveira:** Hum. Tá, tá tranquilo.  
**Renato Filippelli:** Senão eu te mando por e-mail e te aviso.  
**Natan Rodrigues De Oliveira:** Beleza,  
**Renato Filippelli:** Boa.  
**Natan Rodrigues De Oliveira:** mano.  
**Renato Filippelli:** Obrigado,  
**Natan Rodrigues De Oliveira:** Valeu.  
**Renato Filippelli:** hein.  
**Natan Rodrigues De Oliveira:** Quando eles responderem lá também, eu te aviso, tá? Para saber o que que aconteceu.  
**Renato Filippelli:** Fechou.  
**Natan Rodrigues De Oliveira:** Falou.  
**Renato Filippelli:** Falou.  
**Natan Rodrigues De Oliveira:** M.  
**Renato Filippelli:** M.  
   
 

### A transcrição foi encerrada após 00:17:20

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr