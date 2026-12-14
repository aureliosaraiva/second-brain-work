# **ð Observações**  

 ago. 14, 2026

## **\[Contracts\] Daily**

convidado [Core Components Contracts](mailto:core-components-contracts@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MTRUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/14GHpKTQv5TZgLvsNhYZvYuOJg_iRMS86BWg80LO81Yk/edit?usp=drive_web&tab=t.kxnfftxx7f4k) 

  
  

### **Resumo**

Reunião validou ciclo de vida do CCB, propôs migração para Kafka e confirmou prontidão de endpoints.  
  
**Atualizações e Testes CCB**  
Implementações no ciclo de vida foram finalizadas, definindo o foco em testes do FGTS com massa de dados de benefícios.  
  
**Infraestrutura e Código**  
Proposta de migração de sistema para Kafka foi apresentada. Revisão de código avançou com ajustes nos campos dos projetos.  
  
**Prontidão de Endpoint**  
Funcionalidade para gerenciamento de ciclos de vida do CCB foi disponibilizada. O acesso permite a execução de tarefas operacionais externas.

  
  

### **Próximas etapas**

  - \[Maicon Barbosa Fiuza\] Compartilhar Documento: Disponibilizar o documento atualizado sobre comunicações e infraestrutura no canal para revisão da equipe.
  - \[O grupo\] Discutir Infraestrutura: Realizar reunião na terça-feira para alinhar os próximos passos da migração da infraestrutura.
  - \[Natan Rodrigues De Oliveira\] Enviar Instruções: Enviar o exemplo de cURL e o funcionamento do endpoint do ciclo de vida no grupo de componentes.
  - \[Guilherme Malinski\] Notificar Catel: Marcar Samuel e Gabriel no grupo de componentes para fornecer o contexto sobre a abertura de tickets.

  
  

### **Detalhes**

  - **Organização e Conectividade do Ambiente**: No início da reunião, Natan Rodrigues De Oliveira, Renato Filippelli, Maicon Barbosa Fiuza e Erika Miwa Takahama alinharam questões técnicas de conexão e acesso a repositórios e canais de comunicação. Os participantes discutiram a localização de canais específicos, como o 'component-contract', e a necessidade de validar o acesso aos componentes do projeto, resolvendo pequenas intercorrências técnicas de áudio e configuração antes de prosseguir com a pauta ([00:02:58](https://docs.google.com/document/d/14GHpKTQv5TZgLvsNhYZvYuOJg_iRMS86BWg80LO81Yk/edit?ouid=108913238464406425154#heading=h.vwhhzuud7bmx)).
  - **Ciclo de Vida do CCB e Testes de FGTS**: Natan Rodrigues De Oliveira relatou a implementação das atualizações referentes ao cancelamento e à finalização do ciclo de vida do CCB. Foi estabelecido que o foco atual é a realização de testes utilizando uma massa de dados gerada pela equipe de benefícios para garantir o correto funcionamento do FGTS, além da utilização de um "firstilow" para realizar um "refim", visando a habilitação dessas funcionalidades em produção ([00:13:07](https://docs.google.com/document/d/14GHpKTQv5TZgLvsNhYZvYuOJg_iRMS86BWg80LO81Yk/edit?ouid=108913238464406425154#heading=h.2xqsjnn1s8te)).
  - **Migração de Infraestrutura**: Maicon Barbosa Fiuza informou sobre uma atualização realizada na documentação das comunicações da aplicação. Foi sugerida uma abordagem para fragmentar o sistema que opera com SQS, utilizando Kafka. O plano é compartilhar o documento no canal da equipe para revisão, reservando um espaço na agenda da terça-feira para discutir os próximos passos dessa migração ([00:13:07](https://docs.google.com/document/d/14GHpKTQv5TZgLvsNhYZvYuOJg_iRMS86BWg80LO81Yk/edit?ouid=108913238464406425154#heading=h.2xqsjnn1s8te)).
  - **Revisão de Código do Banquinho**: Maicon Barbosa Fiuza comunicou avanços no processo de revisão de código do projeto "banquinho", mencionando o suporte recebido de Onofle em um Pull Request (PR) e os ajustes realizados no tamanho dos campos conforme as orientações recebidas. Adicionalmente, Zagueto adicionou Maicon a um canal específico de revisão, o que facilitou o fluxo de validação. No momento, o primeiro item está em "stage" e o segundo está em fase de revisão ([00:14:17](https://docs.google.com/document/d/14GHpKTQv5TZgLvsNhYZvYuOJg_iRMS86BWg80LO81Yk/edit?ouid=108913238464406425154#heading=h.vgogqav105tv)).
  - **Disponibilização de Endpoint para o Time de Catel**: Guilherme Malinski questionou sobre a disponibilidade do endpoint para o acionamento e encerramento do ciclo de vida do CCB, com o objetivo de instruir Samuel e Gabriel, da equipe de Catel, sobre a abertura de tickets para a baixa desses ciclos. Natan Rodrigues De Oliveira confirmou a disponibilidade da funcionalidade e comprometeu-se a enviar o "CURL" e as instruções necessárias no grupo de componentes, permitindo que Guilherme marque os responsáveis para que eles recebam o contexto adequado para a execução das tarefas ([00:15:08](https://docs.google.com/document/d/14GHpKTQv5TZgLvsNhYZvYuOJg_iRMS86BWg80LO81Yk/edit?ouid=108913238464406425154#heading=h.wmb6vx5f9f7c)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=YT0dnXV8bGBpCTchaQUFDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 14, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:02:58**

  

**Renato Filippelli:** M. Так.

**Natan Rodrigues De Oliveira:** Eita, mentira. E aí, Renato?

**Renato Filippelli:** Ei, belê

**Natan Rodrigues De Oliveira:** Oita, perdão, tava conectando o fone.

**Renato Filippelli:** belê

**Natan Rodrigues De Oliveira:** Bele,

**Renato Filippelli:** belê.

**Natan Rodrigues De Oliveira:** subiu lá, deu certo. Então tem

**Renato Filippelli:** Bravo.

**Natan Rodrigues De Oliveira:** preocupação.

**Renato Filippelli:** A gente subiu umpante também.

**Natan Rodrigues De Oliveira:** Subimos tanto para cancelamento quanto para finalização. Finish. Eita\! Cara, o que que é uma reunião flop?

**Renato Filippelli:** Eh, follow

**Natan Rodrigues De Oliveira:** Ah.

**Maicon Barbosa Fiuza:** E aí, gente?

**Natan Rodrigues De Oliveira:** E aí, Maicon?

**Renato Filippelli:** E aí, fala de novo, Tá

**Maicon Barbosa Fiuza:** Oi,

**Natan Rodrigues De Oliveira:** Tá bem

**Renato Filippelli:** estranha.

**Natan Rodrigues De Oliveira:** baixo.

**Maicon Barbosa Fiuza:** melhorou

**Renato Filippelli:** Melhorou,

**Natan Rodrigues De Oliveira:** Tá um pouquinho baixo ainda,

**Renato Filippelli:** né? É, não tá bom,

**Natan Rodrigues De Oliveira:** mas não,

**Maicon Barbosa Fiuza:** conectar aqui.

  
  

### **00:09:27**

  

**Renato Filippelli:** mas melhorou.

**Maicon Barbosa Fiuza:** Pera aí.

**Natan Rodrigues De Oliveira:** agora foi.

**Maicon Barbosa Fiuza:** Agora eu conectei de novo.

**Natan Rodrigues De Oliveira:** Sim.

**Maicon Barbosa Fiuza:** Foi aí.

**Renato Filippelli:** Oi.

**Natan Rodrigues De Oliveira:** Oi,

**Maicon Barbosa Fiuza:** Bu

**Renato Filippelli:** V

**Erika Miwa Takahama:** Bom dia,

**Renato Filippelli:** Bom dia.

**Maicon Barbosa Fiuza:** Bom dia,

**Renato Filippelli:** A remandou mensagem em algum lugar, mas eu não tô achando onde. Acho que ela não vai entrar.

**Natan Rodrigues De Oliveira:** Não foi no components.

**Renato Filippelli:** Ah, tá. Eu procurei no Prodtecch contra Develop Prodtech Core Compon.

**Natan Rodrigues De Oliveira:** Eu

**Renato Filippelli:** Faltou esse aí. componentes. Não tenho component.

**Natan Rodrigues De Oliveira:** tenho um que é component traço contract.

**Renato Filippelli:** Ah, não tá pinado aqui. Boa. opinar, eu acho.

**Natan Rodrigues De Oliveira:** Bora começar. Vou compartilhar aqui. Perdão. Cadê o Gir? Aí, pequenas evoluções. Tem o ciclo de vida do CCB mãe comigo.

  
  

### **00:13:07**

  

**Natan Rodrigues De Oliveira:** Colocar em Dani, tá? Já acompanhei um pouco ali o ambiente. Parece que deu tudo certinho. Indo pro Ah, vamos mais rápido aqui. Eh, e aí esse cara que eu vou voltar a testar hoje,

**Guilherme Malinski:** M.

**Natan Rodrigues De Oliveira:** tá? O pessoal de benefício gerou uma massa para mim de garantir FGTS. Vou testar. E eu passei um firstilow ontem, de manhã eu vou usar ele para fazer um refim. E aí com isso a gente já consegue habilitar em produção. Beleza, Michael, pequenas evoluções não tem. Isso aqui pulou. Eh, migração da

**Maicon Barbosa Fiuza:** Boa, boa.

**Natan Rodrigues De Oliveira:** infraestrutura.

**Maicon Barbosa Fiuza:** Eu dei uma atualizada nesse doc ali com a parte das comunicações que a gente tem, né, nessa aplicação. Aí deixei algumas sugestões ali de como a gente pode quebrar esse cara que tá hoje em dia em SQS com KFCA, né? Aí vou mandar ali no canal pra gente dar uma revisada e na terça dá para usar a agenda ali pra gente conversar ali sobre os próximos passos desse cano.

  
  

### **00:14:17**

  

**Natan Rodrigues De Oliveira:** Fechou esse aqui debaixo do endereços.

**Maicon Barbosa Fiuza:** Boa, boa. Esse do que tem code review do banquinho, eu consegui ajuda ali. O Onofle deu uma olhada no PR, só pedi para ajustar o tamanho ali do dos campos.

**Natan Rodrigues De Oliveira:** M.

**Maicon Barbosa Fiuza:** Eu ajustei, pedi para ele revisar novamente. Aí nesse meio tempo ali também o Zagueto me botou no canal lá de review do banquinho. Aí tá mais fácil ali conseguir o os code reviews lá.

**Natan Rodrigues De Oliveira:** Что?

**Maicon Barbosa Fiuza:** Agora eu tô mandando lá direto no canal.

**Renato Filippelli:** Nossa.

**Maicon Barbosa Fiuza:** Aí tem aquele primeiro ali que está em stage. Eu vou abrir ele agora. Acabei de validar. Tô conseguindo mandar o campo ali e o de baixo ali mergiando, aquele que tá em code review. Consigo fazer a validação dele.

**Renato Filippelli:** Yeah.

**Natan Rodrigues De Oliveira:** Beleza, gente, de board. É isso, tá?

**Renato Filippelli:** Ô,

**Guilherme Malinski:** Natã, eu tô

  
  

### **00:15:08**

  

**Renato Filippelli:** nem vai passar comigo, mano.

**Guilherme Malinski:** com

**Natan Rodrigues De Oliveira:** Ô, perdão,

**Maicon Barbosa Fiuza:** Ка.

**Natan Rodrigues De Oliveira:** perdão.

**Renato Filippelli:** Eu não tenho

**Natan Rodrigues De Oliveira:** Ah, filha da

**Renato Filippelli:** nada.

**Guilherme Malinski:** Ô, Natan, tô com uma dúvida ali.

**Natan Rodrigues De Oliveira:** mãe.

**Guilherme Malinski:** Você falou que chegou a a finalizar o ajuste ali do ciclo de vida, já tá disponível o end point para poder acionar, encerrar o ciclo ali também, caso alguém entre em contato com a gente,

**Natan Rodrigues De Oliveira:** Sim, tá sim.

**Guilherme Malinski:** tá? Eh,

**Natan Rodrigues De Oliveira:** Tá.

**Guilherme Malinski:** se você puder me mandar lá como que funciona para eu poder mandar lá pro Samuel e pro Gabriel lá de Catel que os tickets vão ser abertos lá para eles poderem fazer a baixa, tá? Do ciclo de

**Natan Rodrigues De Oliveira:** Ah, beleza.

**Guilherme Malinski:** vida.

**Natan Rodrigues De Oliveira:** Eu vou eu vou pegar o cur aqui e aí eu mando naquele grupo de components que tá todo mundo.

**Guilherme Malinski:** Boa,

**Natan Rodrigues De Oliveira:** Pode

**Guilherme Malinski:** boa. Beleza. Daí eu já marco eles lá também pra gente poder passar o contexto ali,

**Natan Rodrigues De Oliveira:** ser.

**Guilherme Malinski:** que daí quando começar a abrir os tickets vai ser direcionado lá pro time de Cató, tá? para eles poderem fazer a

**Natan Rodrigues De Oliveira:** Tá, fechou.

**Guilherme Malinski:** abaixa

**Natan Rodrigues De Oliveira:** É isso, então.

**Guilherme Malinski:** só tudo isso. Então,

**Natan Rodrigues De Oliveira:** Valeu,

**Guilherme Malinski:** belêu,

**Natan Rodrigues De Oliveira:** gente.

**Guilherme Malinski:** galera. Bom,

**Renato Filippelli:** Ho.

**Natan Rodrigues De Oliveira:** Boa se vocês.

**Renato Filippelli:** Ok.

**Guilherme Malinski:** você

**Natan Rodrigues De Oliveira:** Falou. M.

**Erika Miwa Takahama:** pessoal.

**Maicon Barbosa Fiuza:** Valeu,

  
  

### **A transcrição foi encerrada após 00:16:18**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr