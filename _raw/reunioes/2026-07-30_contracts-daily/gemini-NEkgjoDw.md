# **ð Observações**  

 jul. 30, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MzBUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1HRH70H8XxyqgZGJ_1-V6-LndgxuTLNr9CM9NEkgjoDw/edit?usp=drive_web&tab=t.iz7tnq59k3hv) 

  
  

### **Resumo**

Atualizações técnicas sobre endpoints e consignado junto com progresso no desenvolvimento do módulo Credit.  
  
**Endpoint e consignado ajustados**  
O campo do endpoint de assinatura tornou-se opcional, priorizando o payload. O consignado foi atualizado para a versão 3 e a funcionalidade foi habilitada.  
  
**Status de funcionalidades ativas**  
A assinatura automática aguarda lançamento, enquanto o Click Sign foi habilitado para dar continuidade ao épico. Tarefas de desenvolvimento seguem em fase de testes e revisão.  
  
**Evolução do módulo Credit**  
O desenvolvimento do spike foi iniciado com ajustes na URL para SCD. Identificou-se um risco crítico de falha na ativação de contratos via Simple Queue Service.

  
  

### **Próximas etapas**

  - \[Natan Rodrigues De Oliveira\] Verificar ambiente: Analisar o ambiente para validar a migracao do consignado para V3.
  - \[Renata Dias Batista\] Testar tarefa 222: Validar o segundo ponto de assinatura para garantir a funcionalidade correta do endpoint.
  - \[Renata Dias Batista\] Testar tarefa 230: Realizar testes funcionais para assegurar que a implementacao nao cause erros.
  - \[Natan Rodrigues De Oliveira\] Realizar testes: Executar fluxos de testes nos ambientes configurados com flags.
  - \[Natan Rodrigues De Oliveira\] Contatar Rodrigo: Solicitar auxilio ao Rodrigo sobre a arquitetura do consignado.
  - \[Maicon Barbosa Fiuza\] Refinar especificação: Adicionar detalhes a documentacao do Spike seguindo as orientacoes recebidas.

  
  

### **Detalhes**

  - **Uso do plano de saúde Alice**: Maicon Barbosa Fiuza questiona se os participantes já utilizaram o plano de saúde Alice e como recebem os encaminhamentos de exames, se via aplicativo ou e-mail ([00:00:07](https://docs.google.com/document/d/1HRH70H8XxyqgZGJ_1-V6-LndgxuTLNr9CM9NEkgjoDw/edit?ouid=108913238464406425154#heading=h.ye16cy6mqnga)). Renata Dias Batista e Natan Rodrigues De Oliveira confirmam que utilizam e que os encaminhamentos ficam disponíveis no próprio aplicativo. Renata Dias Batista comenta que, embora o aplicativo tenha melhorias, a interface ainda é pouco intuitiva para localizar certas informações ([00:02:25](https://docs.google.com/document/d/1HRH70H8XxyqgZGJ_1-V6-LndgxuTLNr9CM9NEkgjoDw/edit?ouid=108913238464406425154#heading=h.cjty23xq62jc)).
  - **Facilitação da reunião**: Renato Filippelli informa que Henrique não está presente e opta por não conduzir a reunião, sugerindo que o restante do grupo assuma a liderança, o que leva Renata Dias Batista a assumir a facilitação ([00:03:29](https://docs.google.com/document/d/1HRH70H8XxyqgZGJ_1-V6-LndgxuTLNr9CM9NEkgjoDw/edit?ouid=108913238464406425154#heading=h.4x737htum4fb)).
  - **Ajuste no endpoint de assinatura**: Renata Dias Batista relata a conclusão de duas pequenas evoluções, incluindo uma alteração no campo do endpoint de assinatura, que agora é opcional ([00:03:29](https://docs.google.com/document/d/1HRH70H8XxyqgZGJ_1-V6-LndgxuTLNr9CM9NEkgjoDw/edit?ouid=108913238464406425154#heading=h.4x737htum4fb)). Foi estabelecida uma regra onde o sistema prioriza o envio pelo payload; caso não esteja presente, busca no "lap" e, na ausência deste, utiliza os dias padrão para a expiração da assinatura do contrato ([00:04:52](https://docs.google.com/document/d/1HRH70H8XxyqgZGJ_1-V6-LndgxuTLNr9CM9NEkgjoDw/edit?ouid=108913238464406425154#heading=h.nl30kuff65np)).
  - **Transição do consignado para a versão 3**: Natan Rodrigues De Oliveira confirma a conclusão do ajuste para que o consignado passe pela versão 3 e menciona que habilitaram essa funcionalidade. Natan Rodrigues De Oliveira relata que, até o dia anterior, o processo ocorria sem erros e planeja verificar o estado do ambiente atual ([00:04:52](https://docs.google.com/document/d/1HRH70H8XxyqgZGJ_1-V6-LndgxuTLNr9CM9NEkgjoDw/edit?ouid=108913238464406425154#heading=h.nl30kuff65np)).
  - **Status da assinatura automática e Click Sign**: Renata Dias Batista esclarece que a assinatura automática ainda aguarda lançamento em produção ([00:04:52](https://docs.google.com/document/d/1HRH70H8XxyqgZGJ_1-V6-LndgxuTLNr9CM9NEkgjoDw/edit?ouid=108913238464406425154#heading=h.nl30kuff65np)). Em relação ao Click Sign, Natan Rodrigues De Oliveira confirma que habilitou a funcionalidade para permitir o avanço do épico, embora não tenha realizado a tarefa de refatorar e remover código relacionado ([00:05:56](https://docs.google.com/document/d/1HRH70H8XxyqgZGJ_1-V6-LndgxuTLNr9CM9NEkgjoDw/edit?ouid=108913238464406425154#heading=h.dorgoo3t7tvs)).
  - **Testes e tarefas de desenvolvimento**: Renata Dias Batista informa que a tarefa 228 está pronta para testes, após superar dificuldades técnicas com o "trainer" com o auxílio de Natan Rodrigues De Oliveira ([00:05:56](https://docs.google.com/document/d/1HRH70H8XxyqgZGJ_1-V6-LndgxuTLNr9CM9NEkgjoDw/edit?ouid=108913238464406425154#heading=h.dorgoo3t7tvs)). Renata Dias Batista menciona ter identificado um problema com uma flag, que Renato Filippelli está tratando, e que já está testando a tarefa 222 (segundo endpoint de assinatura) e implementando a 230. Adicionalmente, Renata Dias Batista está revisando a tarefa 32, referente à estrutura de templates ([00:07:01](https://docs.google.com/document/d/1HRH70H8XxyqgZGJ_1-V6-LndgxuTLNr9CM9NEkgjoDw/edit?ouid=108913238464406425154#heading=h.5tzag88ulcm0)).
  - **Arquitetura e configuração do consignado**: Natan Rodrigues De Oliveira confirma a criação de flags no FlagSmith e a configuração do ambiente, observando que está investigando um erro em seu Pull Request para acelerar os testes ([00:07:01](https://docs.google.com/document/d/1HRH70H8XxyqgZGJ_1-V6-LndgxuTLNr9CM9NEkgjoDw/edit?ouid=108913238464406425154#heading=h.5tzag88ulcm0)). Natan Rodrigues De Oliveira planeja buscar suporte de Rodrigo, o único membro da equipe de consignado que não está de férias, para progredir com as atividades ([00:08:25](https://docs.google.com/document/d/1HRH70H8XxyqgZGJ_1-V6-LndgxuTLNr9CM9NEkgjoDw/edit?ouid=108913238464406425154#heading=h.wr9ar6jwo1w4)).
  - **Desenvolvimento do Credit**: Maicon Barbosa Fiuza relata a criação da primeira versão do "spike" utilizando o Cloudinary e destaca que está refinando as especificações do banco de dados. Maicon Barbosa Fiuza aponta uma dependência de infraestrutura na conta da Amazon Web Services, onde a publicação para uma conta BSP causaria falhas caso a conta fosse alterada, e planeja ajustar a URL de "creditos" para "creditos S\_C\_D" seguindo recomendações de Renato Filippelli. Natan Rodrigues De Oliveira alerta que a comunicação do banco para a ativação do contrato via Simple Queue Service é um ponto crítico de falha que requer atenção ([00:08:25](https://docs.google.com/document/d/1HRH70H8XxyqgZGJ_1-V6-LndgxuTLNr9CM9NEkgjoDw/edit?ouid=108913238464406425154#heading=h.wr9ar6jwo1w4)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=xv-fQPkZkMYSQvpzj6ZcDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 30, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:07**

  

**Maicon Barbosa Fiuza:** Oj oj.

**Renata Dias Batista:** Acho que não ouvi não. Agora deixa

**Maicon Barbosa Fiuza:** Deixa eu ver Fui eu com o microfone lá para baixo

**Renata Dias Batista:** eu

**Maicon Barbosa Fiuza:** aí eu falando.

**Renata Dias Batista:** tem que meu vai no nariz. Vai subindo.

**Maicon Barbosa Fiuza:** Eu às vezes eu deixo assim, aí eu falo se pegar pegou. Aí depois que eu me toca d na boca o

**Renata Dias Batista:** É até que pega. Dá para ouvir direitinho?

**Maicon Barbosa Fiuza:** microfone.

**Natan Rodrigues De Oliveira:** E aí, gente, bom dia.

**Renata Dias Batista:** E aí?

**Natan Rodrigues De Oliveira:** Vocês estão bem?

**Maicon Barbosa Fiuza:** Aí,

**Renata Dias Batista:** Muito

**Maicon Barbosa Fiuza:** tô,

**Natan Rodrigues De Oliveira:** Graças a Deus.

**Renata Dias Batista:** tranquilo.

**Natan Rodrigues De Oliveira:** Que bom.

**Maicon Barbosa Fiuza:** vocês já usaram o plano da Alice lá, saúde?

**Renato Filippelli:** Hallo

**Maicon Barbosa Fiuza:** Quando passa exame,

**Renata Dias Batista:** Já

**Natan Rodrigues De Oliveira:** Ja.

**Maicon Barbosa Fiuza:** vem pelo app, a um encaminhamento ou tipo vem por e-mail, ou seja,

  
  

### **00:02:25**

  

**Renata Dias Batista:** para mim vem no app, fica no próprio app.

**Natan Rodrigues De Oliveira:** Para mim também.

**Renata Dias Batista:** Sei lá,

**Maicon Barbosa Fiuza:** e

**Renata Dias Batista:** tipo plano, sei lá,

**Maicon Barbosa Fiuza:** boa.

**Renata Dias Batista:** saúde, plano plano diabetes. Aí vem uns examezinhos, algumas coisas assim, sabe? Tipo, o que que você conversou lá na consulta?

**Maicon Barbosa Fiuza:** Ah, sim. Aí eu passei com a médica, aí falou, vou te mandar os exames lá para tu fazer.

**Renata Dias Batista:** Aí

**Maicon Barbosa Fiuza:** Eu beleza, já faz mais de um dia. Falei vai mandar por onde? Aí chegou nada.

**Renata Dias Batista:** é temção lá, mas tem mudado muito a interface deles. Algumas coisas t melhorado, Mas ainda acho pouco intuitivo para achar.

**Maicon Barbosa Fiuza:** Ó, e aí bom dia, mano.

**Renato Filippelli:** Hello. R. Tô vendo sua mensagem agora, tá? Eu tô fazendo

**Renata Dias Batista:** Sim, sim.

**Maicon Barbosa Fiuza:** Ho.

**Renata Dias Batista:** Beleza.

**Renato Filippelli:** aqui.

**Natan Rodrigues De Oliveira:** M.

  
  

### **00:03:29**

  

**Renato Filippelli:** Ó, o Henrique não vem hoje. Aí eu não sei o Deixa eu ver.

**Maicon Barbosa Fiuza:** que é nós,

**Renato Filippelli:** O pessoal confirmou,

**Maicon Barbosa Fiuza:** anjo.

**Renato Filippelli:** mas se vocês quiserem tocar aí. Eu nunca puxo mesmo. O cara de pau mesmo, gente. Vocês perceberam,

**Renata Dias Batista:** Ó que di que dia é que dia bom para puxar.

**Renato Filippelli:** né?

**Renata Dias Batista:** Já começou a falar, ó. Foi embora. Olha a cara de pau.

**Maicon Barbosa Fiuza:** Falei pro Choc até

**Renata Dias Batista:** Tá

**Maicon Barbosa Fiuza:** saiu.

**Renata Dias Batista:** louco.

**Renato Filippelli:** Tá ruim, gente. Não vou conseguir puxar. Vocês

**Renata Dias Batista:** Tô percebendo.

**Renato Filippelli:** verem.

**Renata Dias Batista:** Deixa eu deixa eu puxar aqui que acho que o meu,

**Maicon Barbosa Fiuza:** É estável.

**Renata Dias Batista:** o meu tá aberto aqui

**Maicon Barbosa Fiuza:** M.

**Renata Dias Batista:** já. Hum. Aqui em pequenas evoluções, eu fechei duas que foi a a alteração que eu fiz na na no campo lá da do end point de assinatura que eu coloquei como eh opcional.

  
  

### **00:04:52**

  

**Renata Dias Batista:** E aí ele tem uma regra que se você enviar pelo pelo payload a gente usa ele. Se não tiver no payload a gente busca na lap. Se não tiver na lap deixo o o os s dias como default lá. Então tem essa regrinha ali que ficou com a data de inspiração do da assinatura do contrato. Eh, então aqui você tem alguma coisa para falar? Alguém que fechou aqui? Não, né?

**Natan Rodrigues De Oliveira:** Posso comentar? Eh, ontem também fechei aquele ajuste, né, para pro consignado passar pelo V3. A gente habilita V3, todos estão passando. Ontem, pelo menos, não tinha dado nenhum erro, tá? Eh, e aí hoje eu confesso que eu ainda não olhei pro ambiente, mas vou dar uma olhada agora para ver se a gente tá OK. Beleza. Так.

**Renata Dias Batista:** que não assinatura automática ainda est esperando, né? Ou não? Já foi

**Maicon Barbosa Fiuza:** Isso ainda tá dó,

**Renata Dias Batista:** dono.

**Maicon Barbosa Fiuza:** mas não tá invalido, né? Que não rolou ainda uma produção ali pra gente ver.

  
  

### **00:05:56**

  

**Renata Dias Batista:** Ah, tá. Eu tô esperando só passar,

**Maicon Barbosa Fiuza:** M.

**Renata Dias Batista:** né, pelo introdução. OK. Ã, aqui tem essa da Click Sign, que é o que o Natan também puxou, né? ou não, você não chegou a puxar

**Natan Rodrigues De Oliveira:** Não, essa daí eu só eu só me preocupei para habilitar ali pra gente poder passar e também me destravar,

**Renata Dias Batista:** essa,

**Natan Rodrigues De Oliveira:** porque a minha o meu épico depende dele. Mas aquele card ali, refaturar, remover código ligado, eu não puxei não,

**Renata Dias Batista:** tá?

**Natan Rodrigues De Oliveira:** tá?

**Renata Dias Batista:** Eh, aqui com adaptar para Alave, meu resinador. Eh, eu tô com a minha tarefa 228 aqui completa pro Dori, mas na verdade ela ainda tá para testar, só pra gente conferir. E aí ontem eu antes de ontem, bom, eu sofri ali um pouquinho com os testes e aí foi só o Renato falar assim que faz. Aí o track funcionou, nunca mais deu erro, mas o Natan tá de prova aqui que de vez em quando esse trein não funciona, mas agora tá funcionando direitinho. Natan me ajudou ali na parte de eh desbloquear o o as últimas partes ali do contrato.

  
  

### **00:07:01**

  

**Renata Dias Batista:** Então agora tá bem mais rapidinho para testar, tá passando direitinho. Eh e aí eu vi ontem à tardinha que tinha uma um problema ali na flag, não tava passando o código que eu tava esperando. Conversei ali com o Renato, ele já falou que tava eh mexendo. Então já já testo essa a 22 2 22 também que é a segunda segunda point de assinatura e a parte do 230 também já tá quase já tá implementada aqui. Você só testar mesmo se não vai quebrar nada e aí fica mesmo a parte do a última parte para poder testar e tudo mais, mas eu acho que passando esse primeiro os outros vão passar aqui mais rapidinho. E aí, enquanto isso também eu já tô dando uma olhadinha aqui na 32 para ver ali eh o a parte de template, né, para ver eh a estrutura e tudo que que precisa alterar, se precisa mesmo. Eh, só dando uma olhada ali mesmo para ver o que que vai ficar essa tarefa. Ã, aqui a a arquitetura de do consignado com Natã.

**Natan Rodrigues De Oliveira:** Beleza. Eh, já vou fazer o teste, o primeiro teste ali. Aí, como eu já consegui criar flag no flag smith, consegui configurar o ambiente, só tô vendo ali um erro que tá acontecendo no meu PR, eh, aí eu vou começar a testar nos ambientes, vai começar a andar um pouco mais rápido, tá?

  
  

### **00:08:25**

  

**Natan Rodrigues De Oliveira:** Eu vou pedir ajuda também pro pessoal do consignado ali, pro Rodrigo. Acho que ele é o único que não tá de férias. E é isso. Acho que vai começar a andar um pouco mais rápido agora. Eu liberei de V3, consegui configurar as coisas e tal.

**Renata Dias Batista:** Hum. E aqui grada para Credit

**Maicon Barbosa Fiuza:** Boa,

**Renata Dias Batista:** Fec.

**Maicon Barbosa Fiuza:** boa. Girei a primeira versão do Spike ali utilizando o Cloudinho. Tô pedindo para especificar mais algumas partes ali que nem a parte de banco de dados tinha ficado bem errasa ali, mas de pontos positivos ali, por enquanto eu vi que tem só uma dependência de de infra ali que vai ser mais chatinha, que a nossa conta WS a gente publica, acho que pro BSP account, um evento que resolvem lá. Aí a gente saindo daqui, né, indo para outra contra a WS, aí quebraria, né? Mas de resto as dependências são mais em questão de pá bom demais, Renato, até fazer são mais de dependência de se mudar o RL, né? Ser a parar de ser creditos para queridos SCD. Mas eu vou fazer isso que o Renato falou curtir. Acho que vai ajudar a deixar mais rico ali também o spec para ser mais direcionado. E é isto,

**Natan Rodrigues De Oliveira:** Mano, só tem um outro ponto também, eh, que é importante ficar atento,

**Maicon Barbosa Fiuza:** gente.

**Natan Rodrigues De Oliveira:** que é a comunicação do banquinho pra gente na ativação do contrato também é SQS, tá? Então aí vai ser uma outro outro ponto outro ponto de quebra que a gente vai ter ali, que é um fluxo bem importante, a ativação do contrato, beleza?

**Renata Dias Batista:** Yes. Acho que de board. Então é isso. Mais alguma coisa para hoje? Então é isso, finalizamos aqui. Tchauzinho.

**Erika Miwa Takahama:** Valeu, pessoal.

**Renata Dias Batista:** Vamos.

**Erika Miwa Takahama:** M.

**Natan Rodrigues De Oliveira:** Beleza, valeu gente. Falou. M.

**Maicon Barbosa Fiuza:** Ч. M.

  
  

### **A transcrição foi encerrada após 00:10:50**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr