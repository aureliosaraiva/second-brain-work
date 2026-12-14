# **ð Observações**  

 dez. 2, 2026

## **Semanal Creditas \<\> Kanastra**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Rafael Macedo](mailto:rafael.macedo@creditas.com) <thiago.caetano@kanastra.com.br> [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Ingrid Rodrigues](mailto:ingrid.rodrigues@creditas.com) [Guilherme Moreira](mailto:guilherme.moreira@creditas.com.br) <joana.dias@kanastra.com.br> <adriano.birnfeld@kanastra.com.br> <pedro.nogueira@kanastra.com.br> <daniel.bastos@kanastra.com.br> [~~Fabio Margulies~~](mailto:fabio.margulies@creditas.com.br) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Semanal Creditas \<\> Kanastra](https://calendar.google.com/calendar/event?eid=NmtwOXR0MGVyOHZtZnNsNm0yZW1vdGc4dmRfMjAyNjEyMDJUMTIzMDAwWiBmYWJpby5tYXJndWxpZXNAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?usp=drive_web&tab=t.kw3mvtf2kxwo) 

  
  

### **Resumo**

Revisão do cronograma e ajuste de webhooks com alinhamento de conciliação e lastro  
  
**Atraso no Cronograma Polígono**  
Falta de acesso ao ambiente de testes atrasou o cronograma planejado para o dia 18 em 1 semana. Negociações continuam em andamento para liberar o acesso.  
  
**Ajuste de Webhooks Bancários**  
Limites de taxa foram equalizados entre sistemas após análise de volumetria no Datadog. A solicitação foi encaminhada para validação final.  
  
**Configuração de Lastro**  
Prioridade de desenvolvimento foi alterada para entregar correções pendentes sem o uso do front, deslocando o lastro. Configuração de fundos ocorrerá via feature flags.

  
  

### **Decisões**

## **Alinhada**

  - **Igualação dos limites de taxa do Tempus** Ficou alinhado entre Elisa e Thiago que o limite de taxa do Tempus 2 será aumentado para equiparar-se ao do Tempus 4.
  - **Definição do fundo inicial para lastro** Ficou acordado que o primeiro fundo para a validação e liberação do lastro e conciliação será o Auto 11.
  - **Definição de frequência quinzenal de envio** Rafael e Thiago estabeleceram que o envio automatizado dos dados do agente de cobrança será realizado de forma quinzenal.

  
  

### **Próximas etapas**

  - \[Thiago Caetano\] Ajustar Limites: Ajustar os limites de taxa dos webhooks de Tempus 2 para igualar aos níveis do Tempus 4. Solicitar a alteração técnica junto ao responsável.
  - \[Thiago Caetano\] Investigar Sessões: Investigar o status das sessões 440 e 439 que permanecem pendentes de baixa desde 17/11. Solicitar verificação interna com o Pedro e retornar o diagnóstico.
  - \[Thiago Caetano\] Integrar Itaú: Solicitar ao banco Itaú o token de API necessário para conectar as contas de todos os fundos. Viabilizar a integração para recepção de dados de conciliação.
  - \[O grupo\] Liberar Conciliação: Realizar a liberação do desenvolvimento do lastro e da conciliação até sexta-feira, 11/1. Notificar a equipe no canal de comunicação após a conclusão.
  - \[Rafael Macedo\] Identificar Responsáveis: Informar ao Thiago Caetano quais integrantes devem ser adicionados ao novo chat de atualizações do agente de cobrança. Finalizar o alinhamento com a Érica sobre a resolução do tema.
  - \[Thiago Caetano\] Criar Chat: Criar o canal de comunicação para envio das atualizações automáticas sobre o agente de cobrança. Adicionar os responsáveis indicados pelo Rafael.

  
  

### **Detalhes**

**Atualização sobre Cronograma e Testes da Polígono**: Rafael Macedo informou a Elisa Basbaum De Souza Vieira que conversou com Érica sobre a negociação em curso e a ausência de acesso ao ambiente de testes. Devido a esse impedimento, o cronograma planejado para o dia 18 sofreu um atraso de uma semana ([00:00:03](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?ouid=108913238464406425154#heading=h.ki0ka1rerdeu)).

-----

**Validação de Limites de Taxa de Webhooks**: Elisa Basbaum De Souza Vieira e Ingrid Rodrigues discutiram a checagem de limite de taxa dos recebimentos de webhooks informada por Adriano. Diante da necessidade de validação, Ingrid Rodrigues sugeriu extrair a volumetria de demanda no Datadog e enviar os dados para alteração ([00:00:03](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?ouid=108913238464406425154#heading=h.ki0ka1rerdeu)) ([00:07:56](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?ouid=108913238464406425154#heading=h.l20y7j4htwcb)). Thiago Caetano apontou que o rate limit do Tempus 4 está configurado em 50 requisições por segundo e do Tempus 2 em 10 requisições por segundo. Como o volume do Tempus 2 é maior, Thiago Caetano concordou com Elisa Basbaum De Souza Vieira em igualar os limites de ambos e encaminhou a solicitação para Adriano ([00:11:19](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?ouid=108913238464406425154#heading=h.p03aou7rp1v2)).

-----

**Análise de Sessões de Venda sem Baixa**: Guilherme Moreira identificou duas sessões de venda pendentes de baixa criadas em 17/11 e 18/11, correspondentes aos códigos 439 e 440 do Tempus 2 para o Bank ([00:02:26](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?ouid=108913238464406425154#heading=h.3rjcsl4i7byw)) ([00:12:07](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?ouid=108913238464406425154#heading=h.vth8f2skeat9)). Elisa Basbaum De Souza Vieira relatou que, conforme informações de LAES, o Kanastra retornou apenas sobre as parcelas já pagas, faltando o retorno da remessa ([00:03:07](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?ouid=108913238464406425154#heading=h.olwihnamccwu)). Thiago Caetano comprometeu-se a solicitar que Pedro verifique esses códigos específicos e retorne com uma posição ([00:13:25](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?ouid=108913238464406425154#heading=h.yenzxax7ekkb)).

-----

**Integração Bancária e Prazos de Conciliação**: Thiago Caetano consultou o andamento da conciliação end-to-end ([00:13:25](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?ouid=108913238464406425154#heading=h.yenzxax7ekkb)). Elisa Basbaum De Souza Vieira esclareceu que a parte de desenvolvimento está pronta, mas depende de conexão com as contas bancárias e obtenção de chaves de API do Itaú para todos os fundos ([00:14:43](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?ouid=108913238464406425154#heading=h.aopm21fs980r)). Thiago Caetano concordou em alinhar o tema com Adriano para viabilizar a liberação ([00:15:40](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?ouid=108913238464406425154#heading=h.qfwb0086m3iq)). Além disso, Guilherme Moreira e Elisa Basbaum De Souza Vieira confirmaram com Thiago Caetano que os dados enviados na conciliação consistem no número do boleto para boletos e no TXID para PIX, após validação com Ítalo ([00:19:11](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?ouid=108913238464406425154#heading=h.ts8guufg878j)).

-----

**Cronograma de Desenvolvimento de Lastro e Baixas**: Elisa Basbaum De Souza Vieira explicou que a prioridade de desenvolvimento foi alterada para entregar ao time de Rafael Macedo a correção de baixas pendentes e renegociações pendentes sem o uso do front, o que deslocou a entrega do lastro para a semana seguinte. Thiago Caetano lembrou que as validações de lastro e conciliação estão desligadas do lado de Thiago Caetano, exigindo alinhamento de datas para configurar os fundos por meio de feature flags, começando pelo fundo Auto 11 ([00:16:29](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?ouid=108913238464406425154#heading=h.b8r9xwuk0ly)). As baixas parciais e correções de juros ficaram programadas para a semana seguinte, enquanto as baixas judiciais foram adiadas para um momento posterior devido à necessidade de avaliação de escopo ([00:18:11](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?ouid=108913238464406425154#heading=h.6sd3us7yt6xa)).

-----

**Configuração de Dados de Agente de Cobrança**: Thiago Caetano confirmou com Rafael Macedo que os dados de agente de cobrança apresentados são suficientes e solicitou os nomes dos responsáveis para a criação de um canal de comunicação. Rafael Macedo indicou que o envio será automático pelo sistema com programação realizada por Luiz, acordando a periodicidade quinzenal. Thiago Caetano procedeu à criação do chat incluindo Thiago Caetano, Rafael Macedo, Pedro e Ian, enquanto Rafael Macedo informou que notificaria Érica sobre a solução do tema ([00:21:08](https://docs.google.com/document/d/1PJQDVlMiw72NwhuPMpYbwCHb9yph3-WzuH2TBJJTb1s/edit?ouid=108913238464406425154#heading=h.p84mfj5rfna0)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=wBndxO-u4ob650sMPqgdDxISOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 2, 2026

## **Semanal Creditas \<\> Kanastra - Transcrição**

### **00:00:03**

  

**Rafael Macedo:** Bom dia,

**Elisa Basbaum De Souza Vieira:** Bom dia. Te perguntei ali, Rafa, não sei se tem, pode me responder se tem algum update da polígono.

**Rafael Macedo:** pera aí, mas não não tive

**Elisa Basbaum De Souza Vieira:** Não, tá bom.

**Guilherme Moreira:** Bom dia, pessoal.

**Elisa Basbaum De Souza Vieira:** Aí não vai atrasar alguns minutos.

**Rafael Macedo:** Ah, falei com a Érica ontem, a segue negociação e expliquei também que a gente tava sem acesso ao ambiente de testes, tá bom?

**Elisa Basbaum De Souza Vieira:** Tá

**Rafael Macedo:** Provavelmente o nosso cronograma ali que iria pro dia 18 semana, tudo respindo uma semana para frente.

**Ingrid Rodrigues:** Não.

**Elisa Basbaum De Souza Vieira:** Boa.

**Ingrid Rodrigues:** M.

**Rafael Macedo:** Bom dia, Ja.

**Guilherme Moreira:** B

**Elisa Basbaum De Souza Vieira:** Não está atrasado.

**Ingrid Rodrigues:** M.

**Elisa Basbaum De Souza Vieira:** Eh, aproveitam vocês aqui sobre as coisas que a gente tinha. A gente olhou a checagem de limite de taxa dos recebimentos de Hook Moreira.

**Ingrid Rodrigues:** Ah, o Adriano passou pra gente a taxa. Aí, o que eu acho que não rolou a validação é se a gente tá batendo nesse limite ou não.

  
  

### **00:01:35**

  

**Elisa Basbaum De Souza Vieira:** Tá.

**Guilherme Moreira:** Isso eu confio aqui de alguma forma ou é do lado deles? Eu posso ver a taxa que a gente tá recebendo que fui pegar alguma métrica.

**Elisa Basbaum De Souza Vieira:** que meu Claudinho, meu Claudinho falou que sem isso a carça pode desvolver. O problema é nosso. Não queria saber.

**Ingrid Rodrigues:** Então, eu acho que no fundo vai ter que ser isso mesmo. validar se esse limite que o Adriano passou pra gente é real ou não. Sabe se tem algum outro gap no meio do caminho.

**Elisa Basbaum De Souza Vieira:** Tá.

**Guilherme Moreira:** Так.

**Rodrigo Silva De Carvalho:** E aí, pessoal, bom dia.

**Elisa Basbaum De Souza Vieira:** Bom dia.

**Rafael Macedo:** Bom dia,

**Rodrigo Silva De Carvalho:** Esse limite aí é web hook.

**Elisa Basbaum De Souza Vieira:** Uhum. Mas pelo que eu entendi com o L ontem melhorou, tá? Parece que parece que algo foi feito.

**Rodrigo Silva De Carvalho:** Melhorou, piorou? Entendi.

**Elisa Basbaum De Souza Vieira:** Melhorou.

  
  

### **00:02:26**

  

**Elisa Basbaum De Souza Vieira:** Parou. Parece que,

**Rodrigo Silva De Carvalho:** Ah.

**Elisa Basbaum De Souza Vieira:** tipo, as sessões não estão ficando. As que ainda estão com problemas são antigas.

**Ingrid Rodrigues:** M.

**Elisa Basbaum De Souza Vieira:** Mas aí eu até confirmei ali com um galão ontem, mas ele não respondeu.

**Guilherme Moreira:** É,

**Elisa Basbaum De Souza Vieira:** Ver se eles deram algo lá.

**Guilherme Moreira:** hoje não é só endossaço.

**Elisa Basbaum De Souza Vieira:** Oi, pode falar.

**Guilherme Moreira:** Hoje a gente tá com duas paradas em aguardando baixo.

**Elisa Basbaum De Souza Vieira:** Então, retiro tudo que eu disse.

**Guilherme Moreira:** Deixa eu ver se ô eu ia falar que esse número era bom,

**Elisa Basbaum De Souza Vieira:** Esquece.

**Guilherme Moreira:** pô.

**Elisa Basbaum De Souza Vieira:** É que não deveria, né?

**Guilherme Moreira:** Deixa eu ver de quando elas são também. Mas elas não são não foram criadas ontem. Elas foram criadas dia 18/11.

**Elisa Basbaum De Souza Vieira:** Ah\! Ah\! Então são duas de home.

**Guilherme Moreira:** Hum.

  
  

### **00:03:07**

  

**Elisa Basbaum De Souza Vieira:** Eu falei qual lei dessas ontem. É as tem os códigos aí.

**Guilherme Moreira:** 439 e 440.

**Elisa Basbaum De Souza Vieira:** É, essas eu não sei. Uma delas falou que a Kanastra não respondeu. Deixa eu achar aqui. Eu ia trazer inclusive o que que a gente precisa para eles olharem. Eu ia trazer essas duas hoje aqui, mas eu não sei se a gente passar o número 439 resolve.

**Guilherme Moreira:** Da última vez era suficiente assim passar

**Elisa Basbaum De Souza Vieira:** Tá? Então é a 440 e 439.

**Guilherme Moreira:** aqui.

**Elisa Basbaum De Souza Vieira:** Segundo o LAES, o Kanastra não mandou nenhum retorno da remessa, só das parcelas.

**Guilherme Moreira:** Uhum. saindo do TV.

**Elisa Basbaum De Souza Vieira:** Eles retornaram para as parcelas das duas sessões que elas já estão pagas lá. Provavelmente já fizeram a baixa, só faltou o retorno, tá?

**Guilherme Moreira:** Hum.

**Elisa Basbaum De Souza Vieira:** Mas novas então não tá tendo, aparentemente.

  
  

### **00:04:35**

  

**Elisa Basbaum De Souza Vieira:** sempre acho que alguém e o Cláudio da Ingrid.

**Ingrid Rodrigues:** Pior que eu gostei dele para ajudar em reunião.

**Elisa Basbaum De Souza Vieira:** É, mas ele chega meio atrasado,

**Ingrid Rodrigues:** A ele bom.

**Elisa Basbaum De Souza Vieira:** né? Às vezes

**Ingrid Rodrigues:** Esse que ele funciona melhor se você vai nele e e pede para ele tipo entrar agora bem no comecinho.

**Elisa Basbaum De Souza Vieira:** que eu acho que ele tenta entrar, daí se a gente não libera,

**Rafael Macedo:** Eu eu me identifico com

**Elisa Basbaum De Souza Vieira:** ele desiste. Ele tenta de novo.

**Ingrid Rodrigues:** Pode ser isso.

**Rafael Macedo:** ele em algumas reuniões, viu?

**Elisa Basbaum De Souza Vieira:** Quero só agora.

**Rafael Macedo:** Pelo amor de Deus.

**Elisa Basbaum De Souza Vieira:** Mas o pior é que sempre que a gente tá esperando alguém, eu falo: "Ah, chegou a pessoa". Aí eu vou ver o Cláudio CR.

**Rafael Macedo:** E você já entrou no looping, por exemplo, você tá aqui no Meet, aí você vê que ninguém entrou, aí você pega, sai do me clica qualquer outra aba, aí ele faz um bendito de um de um sininho, aí você volta achando que entrou alguém, aí não tem ninguém.

  
  

### **00:05:29**

  

**Rafael Macedo:** Aí você sai da aba,

**Ingrid Rodrigues:** Eu

**Rafael Macedo:** ele faz o mesmo barulho. p\*\*\*, meu, eu c\*\*\*\*\*\*, não tem ninguém aqui. Aí que eu fui entender que o Chrome notifica que você saiu da aba e fica dando ensino como se tivesse entrando

**Elisa Basbaum De Souza Vieira:** Nossa.

**Rafael Macedo:** alguém.

**Ingrid Rodrigues:** não

**Elisa Basbaum De Souza Vieira:** Nossa, isso eu nunca ouvi.

**Rafael Macedo:** Não quer ver? Ó, vai no seu Chrome, clica em qualquer outra aba do navegador, só escutar um barulho.

**Elisa Basbaum De Souza Vieira:** Eu não faz não. Não,

**Rafael Macedo:** Não faz não.

**Elisa Basbaum De Souza Vieira:** o meu ele bota vocês pequenininho aqui.

**Rafael Macedo:** que além de colocar pequenino, ele fica sininho como se tivesse gente tentando entrar, sabe?

**Elisa Basbaum De Souza Vieira:** Tipo, ô, você tá aqui ainda, hein? Tô imaginando você uns 5 minutos saindo, entrando, saindo entrando.

**Rafael Macedo:** Complicado tecnologia. Eu devia ter vendido mianga na praia, qualquer outra coisa.

**Elisa Basbaum De Souza Vieira:** Ai, Deus. Difícil.

  
  

### **00:06:29**

  

**Elisa Basbaum De Souza Vieira:** Será que ele vem? Não quer travar. Mas

**Rafael Macedo:** Ele me confirmou aqui que vai entrar. Só tá atrasado.

**Elisa Basbaum De Souza Vieira:** tá, tá no trânsito de Uberlândia. Já

**Rafael Macedo:** Tem um limite de você ficar mencionando a pessoa no Slack, né? Meu Deus.

**Ingrid Rodrigues:** Você

**Elisa Basbaum De Souza Vieira:** tem um limite de mensagem que você pode receber por dia.

**Rafael Macedo:** Caraca, cara, vai ser que nem token esse negócio, né? Put, chegou no meu limite aqui.

**Elisa Basbaum De Souza Vieira:** Tu te perguntei pro Sle quantas mensagens eu recebo por dia de DMs e aí tava uma média de 25. Fiquei preocupada. Falei: "Gente, 25 pessoas falam comigo todos os dias. Não é possível.

**Ingrid Rodrigues:** já imaginou se leg faz tipo Spotify que faz aquela retrospectiva de final de ano,

**Elisa Basbaum De Souza Vieira:** Eu

**Ingrid Rodrigues:** aí vai ter lá os big numbers do

**Elisa Basbaum De Souza Vieira:** acho que tava em depressão. Eu nunca mais consegui baixar meu número aqui de notificação.

  
  

### **00:07:56**

  

**Elisa Basbaum De Souza Vieira:** Eu

**Guilherme Moreira:** Nossa, mas pera aí, o templos dois tem um rate limite menor que o quatro.

**Elisa Basbaum De Souza Vieira:** lembro que ele falou disso mesmo, mas porque eu me até me fiquei confusa.

**Guilherme Moreira:** Perdão, uma virada absurda de assunto aí,

**Ingrid Rodrigues:** Ah, não.

**Guilherme Moreira:** repentindo.

**Ingrid Rodrigues:** A fonte do dado é o Adriana.

**Elisa Basbaum De Souza Vieira:** É, mas eu eu lembro que eu vi isso me deu um uma um negócio assim do tipo por que isso tá assim,

**Guilherme Moreira:** S

**Elisa Basbaum De Souza Vieira:** mas também passou, entrou na minha cabeça e ele foi embora. Eu não não mencionei porque não faz sentido, né? Esse limite para qualquer tipo de hook, certo?

**Ingrid Rodrigues:** que eu entendo.

**Elisa Basbaum De Souza Vieira:** Então piorou

**Ingrid Rodrigues:** A gente pode pegar, é, a gente pode pegar quanto a gente tem de demanda ali no datadog e enviar o valor para eles e pedir para alterar.

**Guilherme Moreira:** Oita, muito obrigado. Quer torradinha?

**Thiago Caetano:** Ei, turma,

**Elisa Basbaum De Souza Vieira:** Bom dia,

  
  

### **00:09:19**

  

**Rodrigo Silva De Carvalho:** Yeah.

**Rafael Macedo:** dias

**Thiago Caetano:** dia. Desculpa o atraso aí, tá?

**Elisa Basbaum De Souza Vieira:** problemas.

**Thiago Caetano:** Bora lá então.

**Elisa Basbaum De Souza Vieira:** Bora. Eh, acho que o primeiro tema que eu tenho, que é aquele que a gente já trouxe nas outras semanas, é o retorno dos abrook de sessão. Eh, não sei se vocês fizeram alguma coisa lado de vocês, Thiago, eu mandei uma mensagem ontem,

**Guilherme Moreira:** Oi,

**Elisa Basbaum De Souza Vieira:** eh, o time de tecnologia de vocês mexeu em algo, fez algo para para isso?

**Thiago Caetano:** Então, eh, É,

**Elisa Basbaum De Souza Vieira:** Não,

**Thiago Caetano:** a última atualização que eu peguei é que eles tinham reportado para vocês os rate límites ali que estava por fundo. E aí, se eu não me engano, o Diana até questionou se fazia sentido aumentar para algum mundo ou não. Não lembro se vocês retornaram, ó, marcar vocês aqui. Acho que ele ficou sem resposta.

**Elisa Basbaum De Souza Vieira:** mas aí mesmo, eh, então vocês não fizeram nada.

  
  

### **00:10:25**

  

**Elisa Basbaum De Souza Vieira:** É porque a gente sentiu uma leve melhora. Só que eu não sei se é uma coincidência ou se vocês fizeram algo.

**Thiago Caetano:** Não, não. A gente tá fazendo mais para sessão, tá, de venda,

**Elisa Basbaum De Souza Vieira:** Não, então vocês mexeram.

**Thiago Caetano:** menos para sessão de originação.

**Elisa Basbaum De Souza Vieira:** Ah, não.

**Thiago Caetano:** Sim,

**Elisa Basbaum De Souza Vieira:** Tá beleza.

**Thiago Caetano:** a gente tá tem algumas melhorias assim muito internas que impactam vocês aí, sabe? de performance assim, eh, autonomia paraa gente mesmo conseguir forçar uma sessão de venda, ou para cancelada ou para concluída, porque às vezes a a CERC não retornou ou às vezes a sessão foi concluída depois que a PI da CERC fechou. Então, a gente tá mexendo em algumas melhorias ali de sessão de compra, nem tanto, mas eu tinha entendido que eh a maioria dos retornos que vocês não recebiam da sessão é porque de fato a sessão não tinha sido finalizada,

**Elisa Basbaum De Souza Vieira:** Isso,

**Thiago Caetano:** né?

**Elisa Basbaum De Souza Vieira:** isso.

  
  

### **00:11:19**

  

**Thiago Caetano:** Eh, mas pelo que eu vi ali, eu eu não tinha lido a mensagem do Didico, o rate limite tempo 4 tá 50 por segundo e do tempos 2 10 por segundo. E eu acho que a volumetria do dois é maior.

**Elisa Basbaum De Souza Vieira:** Uhum.

**Thiago Caetano:** Faria sentido os dois tá com o mesmo,

**Elisa Basbaum De Souza Vieira:** É,

**Thiago Caetano:** né?

**Elisa Basbaum De Souza Vieira:** a gente tava até falando isso que tem os dois é o maior de todos que ele tá

**Thiago Caetano:** Eu já vou até falando.

**Elisa Basbaum De Souza Vieira:** menor.

**Thiago Caetano:** Então,

**Elisa Basbaum De Souza Vieira:** Então, se puder então aumentar desse, eu acho que já fala aí,

**Thiago Caetano:** eu vou mandar para ele aqui já. Ча.

**Elisa Basbaum De Souza Vieira:** Rafa.

**Rafael Macedo:** Ô gente, em que sentido vocês estão avaliando que o tempos dois é maior? Desculpa, eu não entendo desse tema. Bom, só tô pensando que eh a gente passa muito mais sessões de contratos pelo Tempus 4 do que pelo Tempos dois, tá bom?

**Elisa Basbaum De Souza Vieira:** É que é todos os web hooks, então baixa também tudo.

  
  

### **00:12:07**

  

**Rafael Macedo:** E tá bom.

**Elisa Basbaum De Souza Vieira:** Eu acho que é só deixar os dois iguais, não por deixar um menor, sabe?

**Rafael Macedo:** Perfeito.

**Elisa Basbaum De Souza Vieira:** Eh, aí um outro ponto, Thago, são duas sessões que tão antigas que eu queria ajuda para olhar, porque é isso, não temos novas que estão nesse status de não baixadas, mas tem duas que tão e aí precisávamos entender. Aí eu vou mandar aqui, não precisa olhar agora, mas são essas daqui. Eh, são duas de homem, tá? desde o dia 18. E aí a gente não recebeu nenhum retorno delas, tá?

**Thiago Caetano:** Compra vendo é

**Elisa Basbaum De Souza Vieira:** É venda.

**Thiago Caetano:** 0040. É porque geralmente é cinco números.

**Elisa Basbaum De Souza Vieira:** Eu não sei de ser pra gente aqui é só 440, mas era do tempos dois pro bank. As duas.

**Thiago Caetano:** Deixa eu ver aqui.

**Elisa Basbaum De Souza Vieira:** A data foi 17/11, tá?

**Thiago Caetano:** Muito bem, parceiro.

**Elisa Basbaum De Souza Vieira:** É, tá criação 17 e é 17 ou 18, não sei qual que vai aparecer para você aí a data.

  
  

### **00:13:25**

  

**Thiago Caetano:** É de home. Tô em qual? De boa.

**Elisa Basbaum De Souza Vieira:** É, eu acho que princípio eram é são de home.

**Thiago Caetano:** Ó, 440 que eu achei é venda de home e a

**Elisa Basbaum De Souza Vieira:** É isso aí. Tá certo.

**Thiago Caetano:** 439 também.

**Elisa Basbaum De Souza Vieira:** É, essas daí a gente não recebeu nada de retorno.

**Thiago Caetano:** Tá, vou olhar aqui,

**Elisa Basbaum De Souza Vieira:** Boa,

**Thiago Caetano:** pedir pro Pedro olhar aqui, eu te retorno.

**Elisa Basbaum De Souza Vieira:** boa. Obrigada.

**Thiago Caetano:** Boa. Eh, me, eu, eu me atualizei com o Rafa sexta-feira, eu acho que vocês fizeram a apresentação aí internamente, né, sobre os próximos desenvolvimentos que estão acontecendo do lado de vocês. Eu só queria alinhar os prazos para eu poder deixar anotado aqui eh daqueles temas que a gente vem conversando, né, de validação de lá, envio das conciliações de end to end lá, das transações pra gente fazer a conciliação. Como é que ficou?

**Elisa Basbaum De Souza Vieira:** tá da conciliação tava pronto, mas aí quando a gente ligou com vocês, o Ítalo trouxe que vocês precisavam fazer coisas com os bancos.

  
  

### **00:14:43**

  

**Thiago Caetano:** Eu

**Elisa Basbaum De Souza Vieira:** Aí eu ia até tratar esse ponto porque não sei se vocês têm que puxar isso aí, porque quando a gente porque vocês têm que estar integrado no banco para receber a informação para quando a gente mandar vocês baterem elas aí. Isso para todos os fundos, porque pra gente tá pronto, tá? É só a hora que vocês falarem que tá pronta essa parte do banco, a gente liga.

**Thiago Caetano:** acredito que do nosso lado esteja pronto, tá? A gente tem vários clientes que operam com e tal.

**Elisa Basbaum De Souza Vieira:** Ah, não, mas o pronto é uma coisa tá desenvolvido, outra coisa vocês estarem ligados na nossa conta, que era isso que tava faltando. Ter a chave de API da própria conta do Itaú. Isso para todos os fundos, né?

**Thiago Caetano:** Como assim da conta de vocês? Fala da conta do fundo ou de alguma conta essa?

**Elisa Basbaum De Souza Vieira:** É a de você, a nossa. Eu digo a que a gente onde tá o boleto.

  
  

### **00:15:40**

  

**Elisa Basbaum De Souza Vieira:** Então vocês têm a conexão com o Itaú, só que você tem a conexão do Itaú para contas que vocês já estão ligados. Essas daí provavelmente vocês não tão. Daí tem que chamar o Itaú, pedir esse token e aí conectar. Aí vocês vão começar a ouvir da mesma forma e quando a gente mandar informação vai bater. O Itítalo falou que isso tava pendente e aí como a gente já tem para todos os fundos, eu acho que já faz sentido fazer isso para todos.

**Thiago Caetano:** Boa. Eu vou falar com o Adriano hoje, mas eu acredito que seja rápido aqui do nosso lado, tá, né, Elisa?

**Elisa Basbaum De Souza Vieira:** Tá. É, esse assunto a gente falou, mas aí confesso que nas outras, como a gente tava preocupado com essa história da sessão, esse assunto passou, mas o desenvolvimento tá pronto, tá? Então é só a hora que tiver OK das contas a gente liga.

**Thiago Caetano:** Boa.

**Elisa Basbaum De Souza Vieira:** Eh,

  
  

### **00:16:29**

  

**Thiago Caetano:** Validação de L.

**Elisa Basbaum De Souza Vieira:** sobre o lastro,

**Thiago Caetano:** Угу.

**Elisa Basbaum De Souza Vieira:** eh, lastro ficou para semana que vem. A gente teve que mudar uma ordem aqui de desenvolvimento porque a gente precisava entregar ali pro time do Rafa a questão do como eles corrigem baixas pendentes e renegociações pendentes sem usar o front de vocês, porque a gente tava gastando muito tempo do nosso time de desenvolvimento arrumando essas coisas e aí a gente não tinha tempo para desenvolver e aí ficou nesse looping eterno. Então a gente trocou a ordem, mas o lastro tá praticamente pronto, fica pronto na semana que vem, tá? Tanto Lastro quanto o time a baixa do time da Renata ali que

**Thiago Caetano:** 11/1, sexta ou começo da semana,

**Elisa Basbaum De Souza Vieira:** Eh,

**Ingrid Rodrigues:** 11/1 porque a gente vai ter ainda fase de teste, etc. Então, considera sexta-feira.

**Thiago Caetano:** tá?

**Ingrid Rodrigues:** Provavelmente a gente libera antes, mas considera sexta.

**Thiago Caetano:** É só só para vocês ter visibilidade, tanto o laço conciliação, a validação tá desligada do nosso lado.

  
  

### **00:17:30**

  

**Thiago Caetano:** Então, pra gente testar se o laço tá correto, se o envio tá sendo feito de forma certa, a gente precisa saber, tipo, o time certinho para combinar, para eu configurar os fundos aqui, para poder ler o laço, tá?

**Elisa Basbaum De Souza Vieira:** Uhum.

**Thiago Caetano:** Tanto o laço quanto os da das conciliações.

**Ingrid Rodrigues:** É, vamos deixar a data na sexta e aí assim que a gente liberar aqui, a gente manda lá no canal, ó. Liberamos o lastro,

**Elisa Basbaum De Souza Vieira:** É,

**Ingrid Rodrigues:** tudo certinho.

**Elisa Basbaum De Souza Vieira:** a gente tinha combinado de fazer por fundo, né? Tanto é que a gente botou fit flag aqui.

**Thiago Caetano:** Sim.

**Elisa Basbaum De Souza Vieira:** Qual que era o mesmo primeiro que a gente tinha falado? tá falada. Era o 11.

**Thiago Caetano:** É auto 11.

**Elisa Basbaum De Souza Vieira:** Tá bom,

**Thiago Caetano:** Auto 11.

**Elisa Basbaum De Souza Vieira:** tá bom.

**Thiago Caetano:** Eh, eu acho que de baixo poderia ser por fundo também, tá? Conciliação

**Elisa Basbaum De Souza Vieira:** Eu acho que já tá também o Fitfag.

  
  

### **00:18:11**

  

**Elisa Basbaum De Souza Vieira:** A gente inclusive a gente ligou pro AO 11 ou tempos quatro e aí viu que tava algum problema e desligou. Tá.

**Thiago Caetano:** eh, envio de laço, conciliação. Aí tinha o ponto das baixas judiciais, né, e de juros.

**Elisa Basbaum De Souza Vieira:** É, as judiciais a gente vai ficar um pouco mais para frente, mas abaixa parcial e lá semana que vem.

**Thiago Caetano:** Ah, baixa parcial semana que vem.

**Elisa Basbaum De Souza Vieira:** É que na verdade tava feito, né? Mas aí a gente descobriu aquele problema da questão dos juros e a gente vai ter que

**Thiago Caetano:** Uhum.

**Elisa Basbaum De Souza Vieira:** arrumar baixo judicial.

**Thiago Caetano:** e baixas judiciais copac

**Elisa Basbaum De Souza Vieira:** A gente vai ter que entender se vai ser na próxima semana ou na outra.

**Thiago Caetano:** duas sessões.

**Elisa Basbaum De Souza Vieira:** Tudo depende do tamanho. A gente não teve tempo ainda para parar para entender o tamanho do desenvolvimento, tá?

**Thiago Caetano:** Tranquilo. Tinha algum outro tema que eu não tô achando aqui nas minhas anotações,

  
  

### **00:19:11**

  

**Elisa Basbaum De Souza Vieira:** Eu não tenho

**Thiago Caetano:** mas eu lembro que era um quarto.

**Elisa Basbaum De Souza Vieira:** quatro não. Para mim eram esses.

**Ingrid Rodrigues:** É, eu tô com três aqui. aqui também.

**Thiago Caetano:** Será que eu tô doido?

**Elisa Basbaum De Souza Vieira:** É que pra gente era quatro porque tinha a questão do CSV pro time do Rafa, mas isso não impactaria vocês não.

**Thiago Caetano:** Fechou. Vou ver aqui. Se eu achar, eu aviso vocês.

**Ingrid Rodrigues:** M.

**Elisa Basbaum De Souza Vieira:** Tá aí do da conta da conciliação. É, talvez você talvez você tá contando a conciliação, não sei. Eh, mas a conciliação vocês dando o OK da conta, a gente conseguiria ligar essa semana se tiver OK, tá?

**Thiago Caetano:** Tá. E aí, tanto tanto o Pix quanto o boleto eles Pix?

**Elisa Basbaum De Souza Vieira:** Sim, sim tem.

**Thiago Caetano:** Vocês mandam um end to end, né? E boleto é um ID da da francesinha. alguma coisa assim, não é?

  
  

### **00:20:07**

  

**Elisa Basbaum De Souza Vieira:** Hum. Não, boleto, a gente manda as informações. Boleto é o nosso número. Eh, tem mais algum dado?

**Thiago Caetano:** Ah,

**Elisa Basbaum De Souza Vieira:** Moreira, você lembra? Boleto?

**Guilherme Moreira:** Boleto é o nosso número e pix é o TXID.

**Elisa Basbaum De Souza Vieira:** Isso

**Guilherme Moreira:** Ok.

**Elisa Basbaum De Souza Vieira:** é, não era o end to end,

**Thiago Caetano:** beleza?

**Elisa Basbaum De Souza Vieira:** tá? Do pic, é o TXID. A gente conversou com o Ítalo e ele falou que tudo bem, se puder dar esse double check, talvez, porque a gente não guarda o ano

**Thiago Caetano:** Não, tranquilo. Beleza. Do meu lado eram esses pontos. Que mais? M.

**Elisa Basbaum De Souza Vieira:** que era isso, né? Yeah. É isso, né? Dove o Rafa já alinou com você ontem, pelo que eu entendi, pra gente vai ser só mudar, não vai ter nada aqui.

  
  

### **00:21:08**

  

**Thiago Caetano:** Uhum.

**Elisa Basbaum De Souza Vieira:** É isso, Rafas. Tem algum ponto?

**Rafael Macedo:** Nenhum ali. Ninhei já com Thagão na sexta. Só os pontos.

**Thiago Caetano:** Ô, ô, Rafa, só, só um ponto de atualização de sexta para hoje. Validei lá de agente de cobrança, é aqueles dados são suficientes. Só preciso que você me passe quem serão os responsáveis para eu criar um chat. Eu acho que tá funcionando legal a os directs nossos aqui. E, cara, eu acho que mensal, não sei o quanto só era vocês. Queria ver com vocês. Eu tinha pensado em quinzenal. Se for algo que vai honerar muito vocês,

**Rafael Macedo:** Vai ficar automático do nosso lado,

**Thiago Caetano:** a gente faz mensal.

**Rafael Macedo:** viu?

**Thiago Caetano:** Então a gente pode pôr quinzenal o envio.

**Rafael Macedo:** Uhum. Vai ser o Luiz envi na verdade Luiz só vai programar, tá bom? Mas eu envio automático.

**Thiago Caetano:** Vou criar aqui. Então ele consegue enviar tanto no slack quanto no e-mail automático.

**Rafael Macedo:** Uhum.

**Thiago Caetano:** Tô pondo eu, você, o Pedro, Ian, quem mais eu coloco?

**Rafael Macedo:** Cara, do nosso lado, só isso. Eu já notifico aqui a Éca que a gente já resolveu o tema.

**Thiago Caetano:** Agente de cobrança. Fechou. Tô criando lá já.

**Rafael Macedo:** Beleza, então

**Thiago Caetano:** Fechou. Então, turma,

**Rafael Macedo:** chamos gente.

**Thiago Caetano:** obrigadão aí pela ajuda de vocês, viu? Valeu.

**Elisa Basbaum De Souza Vieira:** Alô,

**Rafael Macedo:** Obrigadão,

**Elisa Basbaum De Souza Vieira:** gente.

**Rafael Macedo:** professor.

**Rodrigo Silva De Carvalho:** Valeu,

**Thiago Caetano:** Tchau.

**Rodrigo Silva De Carvalho:** até mais.

**Thiago Caetano:** Ciao.

  
  

### **A transcrição foi encerrada após 00:22:54**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr