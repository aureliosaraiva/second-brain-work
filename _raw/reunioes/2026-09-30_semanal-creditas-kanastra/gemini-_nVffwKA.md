# **ð Observações**  

 set. 30, 2026

## **Semanal Creditas \<\> Kanastra**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com.br) [Rafael Macedo](mailto:rafael.macedo@creditas.com) <thiago.caetano@kanastra.com.br> [Ana Lucia](mailto:ana.lucia@creditas.com) [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Ingrid Rodrigues](mailto:ingrid.rodrigues@creditas.com) [Guilherme Moreira](mailto:guilherme.moreira@creditas.com.br) <daniel.bastos@kanastra.com.br>

Anexos [Semanal Creditas \<\> Kanastra](https://calendar.google.com/calendar/event?eid=NmtwOXR0MGVyOHZtZnNsNm0yZW1vdGc4dmRfMjAyNjA5MzBUMTIzMDAwWiBmYWJpby5tYXJndWxpZXNAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1gJCySo4YjK_xMbaTlJR1aR4nDVGNUCqYumu_nVffwKA/edit?usp=drive_web&tab=t.smdbwdq821i6) 

  
  

### **Resumo**

Atualização de cronograma com alinhamento de migração e testes operacionais.  
  
**Integração e Cronograma de Rollout**  
Equipe do Angar exigiu comunicação por arquivo para validação de sessões. Cronograma pode sofrer impactos se o desenvolvimento não estiver pronto até outubro.  
  
**Migração de Dados e Produção**  
Procedimentos de transição mantêm o padrão do sandbox. Webhook utilizará MTLS com novas credenciais e migração interna.  
  
**Tratamento de Parcelas Especiais**  
Estudo de caso será realizado para definir o fluxo de parcelas banguelas. Reestruturação de portfólio planejada para o dia 15.

  
  

### **Decisões**

## **Alinhada**

  - **Cronograma de migração de estoque e rollout** Ficou acordado que a migração do estoque será realizada no dia anterior à virada, permitindo iniciar a operação em produção na manhã do dia 13 com acompanhamento assistido.

  
  

### **Próximas etapas**

  - \[Thiago Caetano\] Atualizar API Angar: Solicitar atualização da API ao pessoal do Angar para possibilitar a migração do fundo.
  - \[Elisa Basbaum De Souza Vieira\] Agendar teste assistido: Agendar teste assistido em ambiente de homologação na semana anterior ao rollout.
  - \[Elisa Basbaum De Souza Vieira\] Definir data teste: Definir a data dos testes da Canastra via Slack.
  - \[Thiago Caetano\] Validar fluxo banguelas: Conversar com Eli sobre o funcionamento das banguelas e validar a necessidade de alteração no fluxo.
  - \[Thiago Caetano\] Estudar cenário banguelas: Estudar o cenário das banguelas para confirmar se a marcação atual de provisão de devedores duvidosos atende ao requisito.

  
  

### **Detalhes**

  - **Integração com a equipe do Angar e Cronograma de Rollout**: Elisa Basbaum De Souza Vieira informou que a equipe do Angar comunicou a impossibilidade de validar sessões via API diretamente, exigindo a comunicação por arquivo para essa parte específica, enquanto as demais funções operam por API. A questão levantada foi se a equipe do Angar precisará atualizar a API para a migração de fundos. Thiago Caetano mencionou manter contato direto com a equipe do Angar e destacou menor preocupação por envolver apenas um fundo, mas alertou sobre possíveis impactos no cronograma e na ordem dos rollouts caso o desenvolvimento não esteja pronto até meados de outubro ([00:05:31](https://docs.google.com/document/d/1gJCySo4YjK_xMbaTlJR1aR4nDVGNUCqYumu_nVffwKA/edit?ouid=108913238464406425154#heading=h.fuz4x7cd5q7u)).
  - **Migração de Dados e Operação no Ambiente de Produção**: Guilherme Moreira questionou sobre o comportamento dos processos, como MTLS, escolha de fundos e migração de dados, na transição da versão um para a versão dois em ambiente de produção. Daniel Bastos esclareceu que o procedimento equivale ao ambiente de sandbox e não deve apresentar diferenças. Adriano Joaquim confirmou que a comunicação no webhook continuará por MTLS, a autenticação exigirá apenas novas credenciais e a migração de dados do sistema anterior ocorrerá internamente, sem mudanças estruturais ([00:07:34](https://docs.google.com/document/d/1gJCySo4YjK_xMbaTlJR1aR4nDVGNUCqYumu_nVffwKA/edit?ouid=108913238464406425154#heading=h.ng9dc5jc752u)).
  - **Organização para o Dia do Rollout e Testes Assistidos**: Elisa Basbaum De Souza Vieira perguntou sobre a organização logística para o dia do rollout. Adriano Joaquim detalhou que a migração do estoque ocorrerá no dia anterior (dia 12), utilizando o mesmo serviço de processamento anterior, com a população de dados na nova plataforma, permitindo iniciar as operações na manhã do dia 13 com suporte de produção assistida de uma a duas horas ([00:08:48](https://docs.google.com/document/d/1gJCySo4YjK_xMbaTlJR1aR4nDVGNUCqYumu_nVffwKA/edit?ouid=108913238464406425154#heading=h.h4djz4qcizj)). Rafael Macedo confirmou a viabilidade de manter contratos em sessão para testes e resguardar novas renegociações surgidas na semana sem impactar a experiência dos clientes. Adicionalmente, Elisa Basbaum De Souza Vieira mencionou a intenção de agendar um teste assistido completo em estágio na semana anterior ([00:10:06](https://docs.google.com/document/d/1gJCySo4YjK_xMbaTlJR1aR4nDVGNUCqYumu_nVffwKA/edit?ouid=108913238464406425154#heading=h.g4bcsrgjp4u)).
  - **Testes de Ponta a Ponta do Projeto Canastra**: Thiago Caetano questionou sobre o cronograma de início dos testes de ponta a ponta para o projeto Canastra. Elisa Basbaum De Souza Vieira respondeu que a fase de abertura está sendo finalizada e ocorrerá na próxima semana, com a data exata a ser definida em conjunto com a equipe via canal no Slack. Thiago Caetano destacou a importância de acompanhar os primeiros dias de teste para mitigar eventuais problemas e evitar extensões nos prazos de migração ([00:11:04](https://docs.google.com/document/d/1gJCySo4YjK_xMbaTlJR1aR4nDVGNUCqYumu_nVffwKA/edit?ouid=108913238464406425154#heading=h.lk3g9sprcqn2)). Elisa Basbaum De Souza Vieira pontuou que cada etapa anterior já passou por validações intensivas, trazendo maior tranquilidade para o processo conjunto ([00:12:27](https://docs.google.com/document/d/1gJCySo4YjK_xMbaTlJR1aR4nDVGNUCqYumu_nVffwKA/edit?ouid=108913238464406425154#heading=h.tkjknhcbkwi4)).
  - **Tratamento de Parcelas Banguelas e Provisão para Crédito de Duvidosa Liquidação**: Elisa Basbaum De Souza Vieira levantou dúvidas sobre o tratamento de parcelas chamadas de "banguelas", onde parcelas com desconto em folha prévia conviverão temporariamente com parcelas sem essa condição, gerando questionamentos sobre a aplicação de provisão para créditos de duvidosa liquidação (PDD) no mesmo contrato ([00:13:42](https://docs.google.com/document/d/1gJCySo4YjK_xMbaTlJR1aR4nDVGNUCqYumu_nVffwKA/edit?ouid=108913238464406425154#heading=h.drzj9vo1039j)). Thiago Caetano explicou que marcações de provisão exigem previsão regulamentar estrita, sendo aplicadas da mesma forma para crédito consignado com banguela, enquanto outros tipos de ativos exigem avaliação detalhada do time de riscos e alteração regulamentar ([00:14:54](https://docs.google.com/document/d/1gJCySo4YjK_xMbaTlJR1aR4nDVGNUCqYumu_nVffwKA/edit?ouid=108913238464406425154#heading=h.wnbufrdsd6u6)). Após Elisa Basbaum De Souza Vieira esclarecer que se trata de crédito consignado com atrasos pontuais na averbação, Thiago Caetano concordou em estudar o caso para definir o fluxo, mantendo o processo padrão de renegociação seguido pela marcação das parcelas banguelas, com reestruturação de portfólio planejada para o dia 15 ([00:16:15](https://docs.google.com/document/d/1gJCySo4YjK_xMbaTlJR1aR4nDVGNUCqYumu_nVffwKA/edit?ouid=108913238464406425154#heading=h.hy4jqw7umy9a)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=y4dTV-i9VvJ_u8nGGxCyDxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 30, 2026

## **Semanal Creditas \<\> Kanastra - Transcrição**

### **00:00:32**

  

**Rafael Macedo:** Bom dia.

**Ingrid Rodrigues:** Bom dia, Rafael. Tudo bom?

**Rafael Macedo:** Tudo bem com você?

**Ingrid Rodrigues:** Certo. Так.

**Rafael Macedo:** Bom dia.

**Rodrigo Silva De Carvalho:** E aí, pessoal? Bom dia,

**Thiago Caetano:** Cara, obrigadão. Ó, pessoal, bom dia.

**Elisa Basbaum De Souza Vieira:** Bom dia.

**Thiago Caetano:** Vem,

**Adriano Joaquim:** Bom dia,

**Rafael Macedo:** Bom dia, M.

**Daniel Bastos:** Yeah.

**Thiago Caetano:** vocês conseguem.

**Elisa Basbaum De Souza Vieira:** de começar, né?

**Thiago Caetano:** El

**Elisa Basbaum De Souza Vieira:** Aí, ué.

**Thiago Caetano:** o vídeo tava travado.

**Elisa Basbaum De Souza Vieira:** Ah, é minha internet acho que tá meio ruim. Falo reunião com vocês. Eu vi a internet fica ruim.

**Thiago Caetano:** Boa. Eu queria aproveitar que o Adriano tá aqui e perguntar para vocês se tem alguma dúvida pendente do nosso lado, alguma coisa que tá gravando vocês aí a gente consegue

**Elisa Basbaum De Souza Vieira:** tá travando ou não, mas tem alguns pontos que a gente queria avalizar com vocês. Eh, o primeiro ponto aí eu acho que é mais o contexto pra gente saber como falar ali com o pessoal do Angar.

  
  

### **00:05:31**

  

**Elisa Basbaum De Souza Vieira:** A gente teve a reunião com eles na segunda-feira e aí a ideia deles passarem, a gente passar pela para vocês o a sessão e eles validarem na com vocês, eles falaram que não é possível, então a gente teria que fazer continuar fazendo a comunicação da sessão por arquivo para eles e eles estão comunicados com você por API, com vocês por API. Isso na sessão, né? As outras partes funcionam. Ja. Aí vem a grande dúvida aqui, eh, como a gente vai migrar o fundo todo, eles vão precisar atualizar essa PI deles, vocês sabem? Então, aí a gente precisa só fazer a solicitação para eles, para eles conseguirem colocar ali no planejamento deles, para eles começarem esse desenvolvimento quanto antes. Pelo que eu entendi, eles têm sprint de duas semanas,

**Thiago Caetano:** É,

**Elisa Basbaum De Souza Vieira:** eles vão começariam na próxima.

**Thiago Caetano:** tá. Eh, beleza. Assim, a gente tem contato com eles direto também, tá?

  
  

### **00:06:28**

  

**Thiago Caetano:** Eles a gente pode puxar eles aqui, marcar qual se necessário, a gente vai estar em cima disso também, tá? Eu já imaginei que ia ser isso. Eh, o o que menos me preocupa é que é só uma só um f, né? seria mais problemático. Se fosse todos iria atrasar muito, mas a gente vai puxar eles aqui então tá para começar os desenvolvimentos.

**Elisa Basbaum De Souza Vieira:** Tá. É porque aí dependendo do prazo deles, a gente vai ter que trocar a ordem dos follouts. A gente vai ter que fazer 11, tempos do tempos quatro, aí esperar o treimento deles ao 11 e tempos dois ou a gente troca também. Enfim, a gente talvez tenha que trocar se eles não conseguirem estar prontos ali para meio de outubro,

**Thiago Caetano:** Beleza.

**Elisa Basbaum De Souza Vieira:** tá? Eh, aí a segunda pergunta que a gente tem a parte de do rollout. A Moreira, você quer tirar mais dúvidas? Так.

  
  

### **00:07:34**

  

**Guilherme Moreira:** Bom, só vou ter que fechar o vídeo aqui, só um segundo. Eh, são perguntas mais amplas assim do processo mesmo. A gente já fez bastante das etapas ali em homolog, mas é só entender se vai tudo se comportar da mesma forma ali, né? processo do MTLS, a escolha dos fundos, queria entender se tem algum montão na migração dos dados do lado de vocês. Então são são bem amplas mesmo, só pra gente fazer começar a fazer o planejamento dessa virada do nosso lado também, sabe?

**Daniel Bastos:** Sua pergunta é do ambiente de sandbox para ambiente de produção. É isso?

**Guilherme Moreira:** Isso da gente fazer, na verdade, da PV V1 para V2, né, no ambiente de produção.

**Daniel Bastos:** Não deveria ter diferença não, tá? Guilherme.

**Adriano Joaquim:** Isso não não muda nada não. A gente vai continuar comunicando com vocês no B, na no web Hook por MTLS. A autenticação do nosso lado também é só ter credenciais novas. Eh, nada muda muito, tá? E aí a migração de dados que a gente tem do outro sistema, para esse sistema agora, a gente faz tudo interno também, não tem nenhum problema, tá?

  
  

### **00:08:48**

  

**Adriano Joaquim:** tem nenuma mudança. Co?

**Elisa Basbaum De Souza Vieira:** Tá aí. Uma dúvida a nesse dia então do rollout, na dia A gente vai fazer ali, ó, 11. Aí a gente vai alinhar com vocês uma um horário. A gente faz isso, como é que normalmente isso acontece? Como que a gente tem que se organizar para isso?

**Adriano Joaquim:** Geralmente no dia anterior ali, no dia 12, a gente faz toda a migração do estoque, tá? Eh, do para pra nossa plataforma nova, tá? A o o que faz o processamento por trás do estoque em si, ele não muda, tá? É o mesmo serviço que a gente já utilizava. que vai mudar que a gente vai precisar só popular os dados de estoque na plataforma nova pra gente ter como vocês mandarem baixa e não e não ter nenhum problema. Então, no dia anterior a gente migra tudo e no dia 13 mesmo de manhã a gente já pode começar a operar já em produção, tá? Aí a gente faz uma uma produção assistida ali pra gente pode ir mandando junto, marca um horário, faz umas uma, duas horas ali e vocês vão enviando e a gente vai acompanhando de cá para ver se tá tudo certo ou não, tá?

  
  

### **00:10:06**

  

**Adriano Joaquim:** Eu acho que a gente pode fazer dessa forma.

**Elisa Basbaum De Souza Vieira:** Beleza aí, Rafa, tem como a gente deixar de sessão alg uns dois contratos, um para ir, um para entrar e um para sair nesse dia?

**Rafael Macedo:** Super tranquilo, Vieira.Uhum.

**Elisa Basbaum De Souza Vieira:** Tá, René que a gente vai ter que esperar, né, se alguém vai solicitar,

**Rafael Macedo:** Sim,

**Elisa Basbaum De Souza Vieira:** mas acho que deve ter alguma operação,

**Rafael Macedo:** mas a gente pode segurar alguma que surgir na semana porque não impacta a experiência do cliente, tá bom? A gente segura desde que não tenha pagamento próximo e quando fizer a virada a gente usa como teste. Mas assim,

**Elisa Basbaum De Souza Vieira:** tá?

**Rafael Macedo:** sempre tem Reneg nova, tá bom? Não acho que vai ser um problema.

**Elisa Basbaum De Souza Vieira:** É,

**Rafael Macedo:** Yeah.

**Elisa Basbaum De Souza Vieira:** é, eu acho que pelo menos uma alteração de data de vencimento alguém vai fazer, né, na segunda, então tá bom. Tá. Então acho que e aí depois também na semana antes ali a gente marca com vocês, a gente vê uma data pra gente fazer um teste assistido em stage, pra gente fazer o completo lado nosso com de vocês de todas as etapas.

  
  

### **00:11:04**

  

**Adriano Joaquim:** Beleza. Ótimo.

**Elisa Basbaum De Souza Vieira:** Beleza? Eh, do do projeto da Canastra, vocês têm mais dúvida, gente, aqui acreditas porque eu ia mudar para bangel.

**Thiago Caetano:** Eu tenho.

**Elisa Basbaum De Souza Vieira:** Ah,

**Thiago Caetano:** Ah, quando vocês começam os testes trend? Eu não lembro o cronograma de vocês.

**Elisa Basbaum De Souza Vieira:** eh, a gente tá finalizando a parte de abertura. É a semana ali do dia da semana que vem, né? Aí o matapo eu ainda não consigo te passar, mas a gente que a gente que a gente vai ter certeza que vai estar tudo pronto pra gente conseguir testar, não sei qual exatamente o dia da semana, tá? Mas acho que a gente pode falar, Thago, no Slack, a gente define uma data e aí a gente marca esse esse teste.

**Thiago Caetano:** Não é só só para ter alguém mais próximo aqui no no dias que vocês foram começar e os problemas que forem acontecendo, a gente já vai atacando, estender o prazo da migração.

  
  

### **00:12:27**

  

**Elisa Basbaum De Souza Vieira:** Tá, não é que todas as partes que a gente tá fazendo, a gente tá testando já bastante com vocês. Então, cada etapa a gente já tá testando bem ali. Então agora aí seria só ver realmente total junto, mas eu acho que como a gente tá testando bem em cada etapa,

**Thiago Caetano:** Maravil.

**Elisa Basbaum De Souza Vieira:** né? Então eu acho que vai tá mais tranquilo.

**Thiago Caetano:** do meu lado é isso sobre imigração, tá? falar das mandelas.

**Elisa Basbaum De Souza Vieira:** Olá. Eh, das Banguelas, eu não sei se você conseguiu ver a mensagem que eu mandei explicando o que que qual que é o qual que é o tema, como é que ele funciona. Eu mandei naquele canal que a gente tinha sobre Banguelos.

**Thiago Caetano:** Sim, eu ver.

**Elisa Basbaum De Souza Vieira:** Aí vocês sabem como é que vai precis como é que a gente vai poder fazer essa parte,

**Thiago Caetano:** Deixa ver.

**Elisa Basbaum De Souza Vieira:** se precisa mudar algo, se não.

  
  

### **00:13:42**

  

**Thiago Caetano:** Eu vou vou ver. Eu e o Eli não conversou sobre isso ainda. Elinho, vou falar com ele mais tarde. Eh, mas pelo que eu tinha lido ali, eu tinha entendido que não tá, não ia precisar alterar alguma coisa no fluxo, porque assim, na minha cabeça pelo menos, tá?

**Elisa Basbaum De Souza Vieira:** M.

**Thiago Caetano:** Eh, não foge daquilo que eu falei de renegociação ou de marcação da banguela, né? Então, cara, eu não sei se eu tô travando no

**Elisa Basbaum De Souza Vieira:** Não, eu tô ouvindo, mas eu tô travada. Deixa eu desligar minha câmera para ver se melhora. Mas eu tô te ouvindo.

**Thiago Caetano:** Eh, eu não sei se vai mudar alguma coisa do nosso lado, tá? pelo que eu entendi assim mais por cima, não vai fugir de uma renegociação ou de uma marcação de manguela, né? E ambos a gente já tá fazendo hoje.

**Elisa Basbaum De Souza Vieira:** É, ali é o conceito é mais entendimento, porque como vai ter parcelas que vão estar averbadas a data prévia, ou seja, elas vão ter o desconto em folha e por um período a gente vai ter parcelas que não estarão Eh, elas são uma é como se fosse um pessoal ali, né?

  
  

### **00:14:54**

  

**Elisa Basbaum De Souza Vieira:** Um crédito pessoal. Eh, a dúvida é mais a questão de PDD dessa diferença, que vai ter no mesmo contrato essas diferenças. Então, era mais entender isso para vocês, a marcação que vocês criaram das banguelas já serviria para essa mesma coisa, que aí seria aquela marcação por parcela ou se precisaríamos ter uma marcação diferente para este outro cenário também sobre banguelas.

**Thiago Caetano:** É de de marcação de PD é um pouco mais específica aqui, tá? Tipo, tudo que envolve provisão tem que tá prescrito no regulamento, tá? Não posso simplesmente sair marcando o que eu quiser aqui sem tá previsto lá. Eh,

**Elisa Basbaum De Souza Vieira:** Sì.

**Thiago Caetano:** se é um crédito consignado que tem uma banguela, a gente vai marcar do mesmo jeito que as outras, tá? Se for um tipo de crédito diferente, se for outro tipo de ativo, enfim, não vai fazer essa marcação porque não tá eh não tá previsto no regulamento, a não ser que a gente tenha que avaliar eh no detalhe como que vai funcionar e tem que envolver todo o nosso time de riscos aqui para ver se precisa de uma faixa diferente de marcação de PDT, eh, e aí alterar o regulamento e fazer essa marcação diferente para para esse caso,

  
  

### **00:16:15**

  

**Elisa Basbaum De Souza Vieira:** Да.

**Thiago Caetano:** tá? Mas assim,

**Elisa Basbaum De Souza Vieira:** Tá,

**Thiago Caetano:** acho que falta a gente estudar um pouco aqui o caso para entender melhor, tá?

**Elisa Basbaum De Souza Vieira:** tá. É, não, não, não é um tipo de crédito diferente. Ele vai ser em algum momento averbado, mas é que por um período pode ser que não, pode ser que seja no mês seguinte ou no outro, sabe?

**Thiago Caetano:** Mas é possignado.

**Elisa Basbaum De Souza Vieira:** Pode demorar um mês. Continua não conseguir nada.

**Thiago Caetano:** É, então, então acho que daria para fazer antes querer falar alguma coisinha. levantou a mão.

**Elisa Basbaum De Souza Vieira:** desistiu de falar.

**Thiago Caetano:** Deve ter sido sem querer.

**Elisa Basbaum De Souza Vieira:** Eh

**Thiago Caetano:** Eh, eu eu vou dar uma estudada melhor nesse caso eh pra gente discutir depois, mas se for isso que eu tô imaginando, a gente vai fazer normalmente igual do dos outros contratos que a gente tá começando a marcar aqui, tá?

  
  

### **00:17:15**

  

**Elisa Basbaum De Souza Vieira:** Tá bom.

**Thiago Caetano:** Vocês fazem o fluxo de renegociação normal e depois que que a que a renegociação entrar, a gente marca as parcelas banguela ali.

**Elisa Basbaum De Souza Vieira:** Tá. É, eu pensando aqui parece o mesmo conceito, só em atraso, outra não. Eh, eu acho que a gente é só dar essa validação, porque a gente vai tá desenvolvendo isso aqui agora. E aí a ideia é no dia 15 a gente reestruturar todo o portfólio de banguelas dessa forma. Então é importante que a gente saiba pelo menos o que que a gente tem que enviar para vocês, seja no fluxo atual ou depois pela PI, porque isso vai virar uma coisa recorrente aqui, tá? Eu

**Thiago Caetano:** Beleza.

**Elisa Basbaum De Souza Vieira:** acho que do meu lado era isso que eu tinha de pontos. Não sei se tem outros.

**Guilherme Moreira:** da minha parte nenhum.

**Thiago Caetano:** Fechou. Então, turma.

**Elisa Basbaum De Souza Vieira:** Acho que fechou.

**Thiago Caetano:** Beleza. Ля.

**Daniel Bastos:** Boa. Valeu então pessoal.

**Rafael Macedo:** Valeu, gente.

**Elisa Basbaum De Souza Vieira:** Gente,

**Rafael Macedo:** Tchau.

**Adriano Joaquim:** Bom, valeu, gente. Tchau.

**Rodrigo Silva De Carvalho:** Valeu, até mais.

  
  

### **A transcrição foi encerrada após 00:18:51**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr