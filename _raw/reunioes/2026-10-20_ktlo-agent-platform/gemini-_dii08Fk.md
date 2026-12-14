# **ð Observações**  

 out. 20, 2026

## **KTLO Agent Platform**

convidado [Lucas Souza](mailto:lucas.souza2@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com) [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [~~Murillo Sampaio Leite~~](mailto:murillo.leite@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br)

Anexos [KTLO Agent Platform](https://calendar.google.com/calendar/event?eid=NW10MjJuMDFmN3I1ODIybGI0Nm0zaW9yb2tfMjAyNjEwMjBUMTQzMDAwWiBpZ29yLm9saXZlaXJhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?usp=drive_web&tab=t.xvzm363t7uew) 

  
  

### **Resumo**

Reunião de alinhamento com validação técnica e planejamento de lançamento  
  
**Fase zero e testes**  
Fase zero finalizada com pendências de massas de teste. Validação definida via execução seca em staging.  
  
**Credenciais e aprovação PRR**  
Credenciais de staging em regeneração e PRR encaminhado para aprovação. Métricas de recuperação incluídas nos testes.  
  
**Cronograma de lançamento**  
Fase um prevista para a próxima semana e lançamento oficial agendado para novembro. Convivência entre equipes planejada para fase dois.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção de testes em staging via dry run** A equipe adotará cenários de teste em ambiente de staging rodando em modo dry run para validar a nova arquitetura.
  - **Manutenção obrigatória das marcações de métricas** Ficou estabelecido como premissa de lançamento da plataforma agnóstica a manutenção das marcações SH AI, SH full e SH partial.
  - **Cronograma de lançamento da plataforma** O lançamento oficial e assíncrono da plataforma ocorrerá na primeira semana de novembro, seguido de uma reunião de onboarding na segunda semana.

  
  

### **Próximas etapas**

  - \[Mateus Teixeira Castro\] Obter Massa de Teste: Obter massa de cenários de teste para os agentes de collections para garantir a validação da nova arquitetura em staging.
  - \[Henrique Luiz Sousa, Lucas Souza\] Coordenar Apoio: Coordenar com o Murilo para obter apoio do time de collections na validação dos cenários de teste e na definição da massa de dados.
  - \[Gabriel Mocelin\] Gerar Credenciais: Solicitar ao Zanon a execução da geração de credenciais de staging após o problema de sobrescrita.
  - \[Gabriel Mocelin\] Aprovar PRR: Enviar documento de PRR para o Aurélio revisar e aprovar, permitindo a subida da aplicação para produção.
  - \[O grupo\] Verificar Marcações: Incluir a verificação das marcações de self healing nas métricas da plataforma agnóstica como parte dos testes.

  
  

### **Detalhes**

**Status da Fase Zero e Dependência de Massa de Testes do Collections**: Lucas Souza relatou que a fase zero está nos finalmentes, restando pendências como a obtenção de cenários de teste junto ao time do Collections para garantir o funcionamento da nova arquitetura de agentes ([00:04:23](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?ouid=108913238464406425154#heading=h.7382z3vy6bsf)). Gabriel Mocelin explicou que a equipe de componentes centrais desconhece os domínios e requisitos específicos de entrada exigidos por cada agente (como números de contrato ou CPFs) para reproduzir os atendimentos em ambiente de staging ([00:07:14](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?ouid=108913238464406425154#heading=h.kydx9a29w6f3)). Como consenso, a equipe buscou apoio de Mateus Teixeira Castro para auxiliar na definição ou instrução da criação dessas massas de teste ([00:08:16](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?ouid=108913238464406425154#heading=h.l50q53s0k065)).

-----

**Estratégia de Validação via Execução Seca (Dry Run) em Staging**: Mateus Teixeira Castro explicou que, anteriormente, problemas em produção eram contornados executando os fluxos em modo de execução seca (\*dry run\*), onde a aplicação propõe as ações sem gravar em produção ([00:10:18](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?ouid=108913238464406425154#heading=h.8zga969jre32)). Henrique Luiz Sousa sugeriu adotar o mesmo roteiro em staging para validar a nova estrutura sem alterar dados reais, economizando tempo e esforço da equipe do Collections ([00:12:30](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?ouid=108913238464406425154#heading=h.h9uqipajtiai)). Gabriel Mocelin ponderou que não é o cenário ideal, mas aceitou a estratégia como um \*trade-off\* para garantir velocidade ([00:13:35](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?ouid=108913238464406425154#heading=h.4rexh5cun3zx)).

-----

**Ajuste de Credenciais de Staging com Zanon**: Lucas Souza apontou que as credenciais de staging sofreram sobrescrita e precisam ser geradas novamente ([00:15:26](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?ouid=108913238464406425154#heading=h.d50yxbf4n7q1)). Gabriel Mocelin relatou que já entrou em contato com Zanon para refazer o processo de geração das credenciais ([00:16:36](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?ouid=108913238464406425154#heading=h.guprd0ihv9k)). Eduardo Maçan colocou-se à disposição para escalar e negociar a prioridade com Zanon caso ocorram gargalos de segurança ou sobrecarga na operação ([00:17:35](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?ouid=108913238464406425154#heading=h.xctdf3vdhmfn)).

-----

**Processo de Aprovação de PRR para Subida em Produção**: Lucas Souza e Gabriel Mocelin discutiram a necessidade de envio do documento de Processo de Revisão de Requisitos (PRR) para revisão e aprovação de Aurélio, etapa obrigatória baseada em decisões de arquitetura para liberar a primeira subida da aplicação em produção ([00:18:38](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?ouid=108913238464406425154#heading=h.6j1ccwk1q01q)). Gabriel Mocelin confirmou que possui alinhamento prévio com Aurélio para cobrar a priorização dessa validação, e Igor Oliveira pontuou que, caso haja travamentos no processo, a demanda deve ser escalada para Eduardo Maçan ([00:19:37](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?ouid=108913238464406425154#heading=h.c20udwkl8r44)).

-----

**Manutenção das Marcações de Métricas de Self Healing**: Igor Oliveira alertou que os indicadores de aplicação (\*Self Healing\*) caíram na plataforma do Collections devido a falhas nas marcações e solicitou atenção para que a plataforma agnóstica mantenha obrigatoriamente as marcações de \`SH AI\`, \`SH full\` e \`SH partial\` no lançamento. Gabriel Mocelin confirmou que a inclusão dessas marcações é premissa e faz parte das decisões arquiteturais da aplicação, e a equipe incluiu a verificação na lista de testes ([00:21:28](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?ouid=108913238464406425154#heading=h.8me4e5ncpqp3)).

-----

**Cronograma para Conclusão da Fase Zero e Fase Um**: Gabriel Mocelin e Lucas Souza estimaram que a fase um, que inclui componentes e collections embarcados, poderá ser subida na semana seguinte ([00:23:17](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?ouid=108913238464406425154#heading=h.y398mddykmxw)). Igor Oliveira destacou que a fase dois consistirá em estruturar a convivência entre as equipes e analisar métricas de custo por atendimento e uso por agente para otimizar os recursos da aplicação ([00:24:36](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?ouid=108913238464406425154#heading=h.7izk14cb44fu)).

-----

**Planejamento para o Lançamento Oficial da Plataforma em Novembro**: Igor Oliveira detalhou o plano de lançamento para o mês de novembro, prevendo a publicação assíncrona do material na primeira semana através de canais como \*Catel Releases\* e \*Catel Prodtech Leadership\*. Na segunda semana de novembro, a equipe realizará uma reunião síncrona voltada ao \*onboarding\* dos times e à apresentação detalhada do \*starter kit\*, cronograma considerado viável e aprovado por Lucas Souza e Gabriel Mocelin ([00:25:47](https://docs.google.com/document/d/1D-qlCmDImpfG7HDSNIgJ-I7fuRlpjcIVBHv_dii08Fk/edit?ouid=108913238464406425154#heading=h.i745ynepmqgc)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=XZftFmTVJMxXdlJlhmgGDxIYOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 20, 2026

## **KTLO Agent Platform - Transcrição**

### **00:01:44**

  

**Gabriel Mocelin:** Opa, quanto tempo.

**Igor Oliveira:** Bom dia.

**Lucas Souza:** Ja

**Henrique Luiz Sousa:** Bom dia, Ja.

**Igor Oliveira:** Bom dia.

**Lucas Souza:** Aí Не.

**Igor Oliveira:** Percebe a diferença da classe social, né, do desenvolvedor pro coitado do cara de produto. Olha a casa dos caras aqui, ó. O Henrique mora no apartamento Brook, o Gabriel num loft lá na em Manhattan. Caramba, é outra história,

**Gabriel Mocelin:** Tô morando dele no escritório.

**Igor Oliveira:** né?

**Lucas Souza:** Eh Ja.

**Gabriel Mocelin:** Olha a quantidade de computador aqui.

**Henrique Luiz Sousa:** É,

**Igor Oliveira:** A minha estante de ferro.

**Henrique Luiz Sousa:** uma uma modesta biblioteca que atrás aqui alguns livros que eu já li.

**Gabriel Mocelin:** Ah, assim, ó, brevemente eu vou tirar aqui, vou mostrar a bagunça que tá aqui. Aí você vai se sentir abraçado. Só preciso lembrar como é que faz isso. Eh, backing effects.

**Igor Oliveira:** Próxima vida eu vou continuar sendo ó lá.

**Gabriel Mocelin:** Calma aí, calma aí.

**Igor Oliveira:** Esse é o fundo real.

**Lucas Souza:** Ó lá, ó lá. Essa é a verdade.

**Gabriel Mocelin:** Essa é a verdade.

  
  

### **00:03:08**

  

**Lucas Souza:** É a verdade.

**Gabriel Mocelin:** Ele aplicou outro. Eu tirei um, ele aplicou outro. What the f\*\*\*?

**Igor Oliveira:** Na verdade, eu tava fazendo me fazendo humilde.

**Gabriel Mocelin:** Ah, entendi. O que que tá acontecendo? Ah,

**Igor Oliveira:** É, isso aqui também é tudo desmentido.

**Gabriel Mocelin:** que o engradados.

**Igor Oliveira:** Lá, pronto. Aí tamos junto,

**Henrique Luiz Sousa:** M.

**Igor Oliveira:** Gabriel.

**Gabriel Mocelin:** gradados.

**Igor Oliveira:** Por muito tempo o meu foi assim também.

**Gabriel Mocelin:** É, então tem que jogar fora isso aí, na real.

**Henrique Luiz Sousa:** M.

**Gabriel Mocelin:** Só por pura comodidade agora.

**Igor Oliveira:** Quem mais vem?

**Lucas Souza:** Temos confirmado Aurélio, Maçã e Mateus, hein?

**Gabriel Mocelin:** Aurélio seria interessantíssimo que ele se fasse.

**Lucas Souza:** seria já ia receber uma cobrança ao vivo.

**Henrique Luiz Sousa:** Ah.

**Igor Oliveira:** Vamos dar os famosos 5 minutos iniciais aqui. Dá para estender um pouquinho mais, né? Aí dá mais três aí. Se termou entrar, a gente começa.

**Lucas Souza:** Beleza.

**Igor Oliveira:** Eu também tô curioso. Semana passada eu não consegui vir estava devidamente descansando, mas nessa aqui estamos reto final, acho.

  
  

### **00:04:23**

  

**Gabriel Mocelin:** Amin. Espero também que sim. Eu também

**Igor Oliveira:** Achei que era orelha.

**Gabriel Mocelin:** achei.

**Lucas Souza:** Calma, calma. Ele vai chegar. Eu tenho fé, eu tenho fé.

**Igor Oliveira:** A gente tá com a pessoa de férias em components. Ô, Lucas Henrique,

**Lucas Souza:** Угуm.

**Henrique Luiz Sousa:** Sim,

**Lucas Souza:** Yeah.

**Igor Oliveira:** estamos com 50.

**Henrique Luiz Sousa:** vol semana que vem.

**Igor Oliveira:** Ah, vamos começar. Vai, a turma pega a gente no meio do caminho aí. 5 minutos já.

**Lucas Souza:** Bora.

**Henrique Luiz Sousa:** Bora.

**Lucas Souza:** Eh,

**Igor Oliveira:** status

**Lucas Souza:** status zero. Como que a gente tá aí? Você Henrique podem me complementar aqui, mas a gente tá literalmente nos finalmentes da fase zero. O a gente tem duas pendências aqui. Pendência número um comid collections. É, na verdade são três pendências. Pendência número um, time de Collections. A gente precisa de cenários de teste pra gente testar o agente deles, a nova arquitetura, pra gente garantir que o que existe lá, o que funciona lá, vai funcionar aqui.

  
  

### **00:06:15**

  

**Lucas Souza:** Então, a gente ainda tá pendente desse dessa massa de teste, massa de cenários de teste pra gente poder reproduzir e garantir que tá tudo funcionando como deveria. Eh, quer já comentar desse cara,

**Henrique Luiz Sousa:** É,

**Lucas Souza:** Henrique?

**Henrique Luiz Sousa:** é sobre esse cara mesmo.

**Lucas Souza:** Perfeito. Manda aí.

**Henrique Luiz Sousa:** Mas a gente conseguiu um apoio deles ali, uma alguém para nos ajudar a fazer essa validação. Acho que a gente ganha bastante tempo, né? O os cenários ajuda com que o time faça, mas se tiver alguém de lá que já é o detentor do conhecimento, vai trazer um um um grande ganho para nós aqui de tempo, né, para para validar e fazer a virada.

**Igor Oliveira:** Não, pera,

**Gabriel Mocelin:** Ne.

**Igor Oliveira:** deixa eu entender bem que que é isso. A gente tá realmente no final da fase zero. Para relembrar, fase zero é é a plataforma agnóstica mais collections embarcado. Essa é a fase zero, certo? Tá? E o que que tá faltando? Então são as credenciais.

  
  

### **00:07:14**

  

**Igor Oliveira:** Me explica melhor um pouquinho aqui essa parte.

**Gabriel Mocelin:** Tá, eu posso tentar.

**Lucas Souza:** Manda aí

**Gabriel Mocelin:** Imagina que a gente tem oito agentes e ele atendem 12 tipos de ticketes, sei lá. Um exemplo hipotético, eu não sei. Eu, Gabriel ou o time de core components, não sabemos exatamente o que que ele, esses agentes estão atendendo. Ou seja, imagina que eu vou testar alguma coisa do recupera, que é um cenário que que eu sei que ele que ele trata e a gente tentou replicar. Eu não sei o que que ele precisa dentro de do ambiente de stagion para ele conseguir encontrar e resolver. Ou seja, eu não sei se ele precisa de uma person, eu não sei se ele precisa de alguma coisa lá no recupera, não sei se ele precisa de uma low application. Eu não faço a menor ideia disso.

**Igor Oliveira:** M.

**Gabriel Mocelin:** Eh, o que que acontece hoje? Eu criei, a gente fez um teste, eh, que ele tem que tem que preencher um CPF, o e um número de contrato. Se eu tentar, com o CPF que eu coloquei que foi 00, se eu tentar fazer acionamento do bote para resolver, né, para acionar o agente, ele vai dizer que ele não vai encontrar aquele CPF.

  
  

### **00:08:16**

  

**Gabriel Mocelin:** Ou seja, porque eu não tenho essa pessoa ali dentro. Eu não tenho esse esse cenário ali dentro. Ou seja, eu preciso de massa de teste. Qual que é o pedido pro time de de collections? Massa de teste pros cenários que esses agentes são aplicados hoje. É basicamente eh e resumidamente isso. Então, a gente não tem esse conhecimento para poder aplicar isso, porque os agentes são sobre são domínio deles e não nosso. Como mais claro?

**Igor Oliveira:** Super claro. Tô notando aqui. Eh,

**Lucas Souza:** Chegou.

**Gabriel Mocelin:** Chegou o cara que vai responder isso.

**Lucas Souza:** É ele.

**Henrique Luiz Sousa:** Ой.

**Igor Oliveira:** sonomado.

**Lucas Souza:** Caramb.

**Igor Oliveira:** Eu

**Lucas Souza:** Não podia chegar outra pessoa.

**Mateus Teixeira Castro:** Ô, vou ter que sair,

**Lucas Souza:** No.

**Mateus Teixeira Castro:** vou ter que sair aqui.

**Gabriel Mocelin:** Chegou chegou meia hora.

**Mateus Teixeira Castro:** Valeu, galera.

**Gabriel Mocelin:** conversar.

**Igor Oliveira:** estava abrindo o Sle para pedir ao Murilo que pedisse ao Mateus que viesse aqui falar com a gente.

**Gabriel Mocelin:** Eh, eh, boa.

  
  

### **00:09:06**

  

**Igor Oliveira:** Что?

**Gabriel Mocelin:** Resumo. Eh, Mateus, que que a gente precisa? Bom dia. Aliás, eh, a gente alterou toda a arquitetura e também trouxe os agentes de vocês, mas a gente precisa testar se a nossa arquitetura, aplicação, tá atendendo o que os agentes que de vocês estavam fazendo. Então, a gente precisa de massa de teste em staging, que foi uma mensagenzinha que eu tinha te mandado, mas você mencionou que tava eh resolvendo tudo em fazendo eh dry run ali em em produção, né? Então, ele não escrevia nada. Eh,

**Mateus Teixeira Castro:** Isso.

**Gabriel Mocelin:** não é o ideal que a gente gostaria, porque a gente quer manter isso funcionando 100% dentro de dentro do stage para ser um ambiente mais controlado. Então, a gente não tem o ponto é, a gente não tem conhecimento do que exatamente todos os agentes estão resolvendo e o que a gente precisa, se é uma person, se é uma low application, se é algum contrato, se é seja lá o que for.

**Igor Oliveira:** Ora Você

**Gabriel Mocelin:** Então, o pedido, eh, e daí acho que agora esse pedido passa a ser pro Murilo ou se você tiver fácil, isso seria de bom grado, eh criar essas massas de essa massa de teste ou nos instruir a como criar essa massa de teste para todos os cenários que os agentes atendem hoje, pra gente validar se tá funcionando.

  
  

### **00:10:18**

  

**Mateus Teixeira Castro:** Tá, pera aí, deixa eu só anotar isso aqui.

**Gabriel Mocelin:** Thanks.

**Igor Oliveira:** consegue ajudar a gente? Mateus, começa

**Mateus Teixeira Castro:** Eu posso tentar ver aqui. Eh, eu até tinha comentado isso com o Gabriel na época a gente tinha esse justamente esse problema, porque a gente tinha os erros dos clientes em Prod, mas a gente não conseguia replicar isso em stage. Então, pra gente contornar isso na época, para ter a solução ali mais rápida na época, foi rodar em dry hun, ou seja, ele propunha o que ia fazer, só que ele não escrevia realmente em prodia todo o fluxo ali como se tivesse rodando em prod, porém sem realmente executar o os end points ali que a gente precisava. Então, tenho que ver como é que faz essa questão das massas ali para cada pelo menos você acha que, Gabriel, pelo menos umas duas massas para cada gente ali,

**Gabriel Mocelin:** É, eu acho que já é o suficiente assim para a gente testar.

**Mateus Teixeira Castro:** tá?

**Gabriel Mocelin:** Tem coisas que a gente consegue testar, ah, não encontrar um CPF, alguma coisa que é só a gente colocar qualquer coisa,

  
  

### **00:11:20**

  

**Mateus Teixeira Castro:** Да.

**Gabriel Mocelin:** mas eh efetivamente eh seria seria interessante que a gente tivesse pelo menos dois e duas unidades de cada de cada cenário ali pra gente validar mesmo.

**Igor Oliveira:** Mas assim,

**Mateus Teixeira Castro:** Tá beleza.

**Igor Oliveira:** me tirei uma dúvida aqui bem básica. Eh, eu acho que tá tudo certo testar, mas sendo que a migração tá acontecendo de collections em uma plataforma meio que irmã gêmea da nossa. A transposição desses agentes da plataforma que Coloss acabou de entregar para nossa deveria ser o mais indolor possível também, certo?

**Gabriel Mocelin:** Concordo.

**Igor Oliveira:** Então, tipo, os testes por segurança, OK? Mas não deveríamos também eh ter uma complexidade muito grande nessa etapa de teste aqui. Nossa.

**Gabriel Mocelin:** É,

**Igor Oliveira:** É isso.

**Gabriel Mocelin:** é, eu não quero chamar de preciosismo esses testes, mas é de outras palavras é bem dizer isso. É porque a gente tá portando um para um ali. Não, não, a gente não tá mudindo o que os agentes fazem, mas eu acho que super importante que a gente teste.

**Igor Oliveira:** Não tá, tá, tá tudo certo.

  
  

### **00:12:30**

  

**Igor Oliveira:** Tá só, só pra gente não, exatamente isso. A gente não dourar muito a pílula ali, fazer uma coisa que nos deixe seguro e tá tudo certo. sa pra frente.

**Henrique Luiz Sousa:** Eh, eu acho que vale a gente pensar em seguir o mesmo roteiro que que o Mateus fez ali, o pessoal de collections, né? Seguir em dry run, validar. Eh, eh, a gente fez ali, acabou movendo existe de lá para cá, aplicou uma nova estrutura, né? Então a gente precisa garantir que a nova estrutura funciona, mas o modelo, como os prompts estão escritos, isso já é válido, já já sabemos que funciona. Então eu eu acho que a gente ganharia tempo seguindo um dry dry run em stage. não grava nada, mas valida que a nossa estrutura funciona e aí o o restante ali é é mais dentro do que Collections já fez e que já tá funcionando.

**Gabriel Mocelin:** Pode ser também, a gente volta eh tem que mudar provavelmente alguma variável de ambiente ali, né, Mateus, para puxar de prod,

**Mateus Teixeira Castro:** Isso.

  
  

### **00:13:35**

  

**Gabriel Mocelin:** mas não é não deve ser uma coisa extremamente complexa para pra gente alterar aqui. Assim,

**Henrique Luiz Sousa:** Oi.

**Gabriel Mocelin:** eu ainda defendo que não é o ideal, mas eu entendo a velocidade e a pressa que a gente a necessidade que a gente tem nesse momento. OK. Eh, tradeof mesmo.

**Henrique Luiz Sousa:** Eu eu concordo que não é o ideal, mas até honeraria menos ali o o Mateus ou alguém de collection que que iria olhar para isso, né? Então, talvez possa ser um um caminho win.

**Gabriel Mocelin:** De de qualquer forma, eu mesmo assim eu não sei quais são todos os cenários que os agentes atendem.

**Igor Oliveira:** Vocês

**Henrique Luiz Sousa:** Ah,

**Gabriel Mocelin:** Ponto.

**Henrique Luiz Sousa:** então aí era o ponto que eu comentei da gente ter alguém nos apoiando de lá de dentro do contexto, né? Eh, vai ser muito mais fácil alguém com o contexto olhar um output e entender que era o esperado do que a gente. A gente vai pegar o output, vai bater cabeça e vai ter que chamar alguém de collections para validar com a gente.

  
  

### **00:14:31**

  

**Henrique Luiz Sousa:** Por isso, precisamos desse apoio.

**Igor Oliveira:** conseguem? Tem coordenar com o Murilo ou quer que eu ajude a fonte aqui?

**Henrique Luiz Sousa:** A gente pode puxar o Murilo para para alinhar esse ponto.

**Igor Oliveira:** É, chama lá o ou você mesmo, Mateus, se você puder ajudar. Mas enfim, é melhor pegar o pessoal do time ali que acho que vai tá mais fácil de pilotar. E vamos embora. Aí é com vocês, tá? Vocês decidem o que que vocês acham melhor. fazer, mas para mim eu tô com a turma do Vamos mais rápido. Eh, e a gente tenta sair do outro lado com segurança, mas sai do lado rápido.

**Eduardo Maçan:** Vamos mais rápido e mais barato e com mais qualidade.

**Igor Oliveira:** Exatamente.

**Eduardo Maçan:** É sério,

**Henrique Luiz Sousa:** É isso.

**Lucas Souza:** Yeah.

**Igor Oliveira:** Aí botou a cereja no bolo.

**Eduardo Maçan:** gente. Desculpa o atraso,

**Igor Oliveira:** Tá.

**Eduardo Maçan:** eu acho que eu perdi um pouquinho o fio da meada do do da reunião aqui. Tô tentando pegar aqui o contexto,

  
  

### **00:15:26**

  

**Gabriel Mocelin:** Ah.

**Igor Oliveira:** Resumindo,

**Eduardo Maçan:** mas qual que é o ponto de de decisão que a gente tá

**Igor Oliveira:** resumindo, resumindo, resumido. Eh, estamos no final da fase zero, relembrando, fase zero, plataforma agnóstica mais collections embarcado. Gabriel levantou a mão, falou: "A única pendência que eu tenho é testar essa bagaça aqui, porque eu não sei qual que qual é o contexto direito, eu não tenho noção de que tem que ser testado. Eu preciso de ajuda. Mateus entrou bem na hora e agora a gente tá discutindo como testar. Eh, jeito A, B, eu sei aqui que a gente tá falando. E aí é isso que a que a gente tá saindo do outro lado aqui para tentar fazer mais rápido. Isso. É isso, né, turma?

**Gabriel Mocelin:** Exato.

**Lucas Souza:** É isso aí. Tem outras duas tendências, na verdade, que a gente tem mapeado, mas elas são relativamente, não, não vou falar menores, elas são diferentes.

**Igor Oliveira:** Так.

**Lucas Souza:** Uma pendência é referente às credenciais de staging. A gente já conseguiu a liberação ali da das credenciais de prod, das credenciais de stage, só que o time que as coisas aconteceram, acabou acontecendo uma uma sobreescrição do que usar não fez.

  
  

### **00:16:36**

  

**Gabriel Mocelin:** Oi,

**Lucas Souza:** a gente precisa que ele aperte o botão novamente para cheirar as credenciais. Mas aí o Mocelinjá tá tocando direto com os anon isso daí já tá falando com ele e não é um um blocker pra gente seguir com a subida paraa produção, tá? Pois é só um ajuste fino.

**Igor Oliveira:** Tá, mas se enroscar nos anão aí pede para maçã que tu cai.

**Lucas Souza:** О.

**Gabriel Mocelin:** Boa.

**Igor Oliveira:** Tá, man. Você ajuda a gente se dá uma enroscada ali. Às vezes no dia a dia ali o trem fica para trás.

**Gabriel Mocelin:** É, eu mandei mandei pro pro Zanom mensagenzinha ali, só para ele rerodar a a as credenciais ali. O ponto assim, resumidamente, o ticket tava demorando para para c\*\*\*\*\*\*, assim, o pessoal não sei se se perdeu, também mudou de estrutura, não tá mais com IAM, tá com Infosc. E aí eu puxei credenciais de stage de outra aplicação. Essa outra aplicação tava inativa. Beleza, vamos puxar da D Mateus. Quando a gente foi puxado do Mateus, nesse meio tempo, o Zanão aplicou e eu sobreescrevi por cima.

  
  

### **00:17:35**

  

**Gabriel Mocelin:** Então, ficou um um um probleminha ali de comunicação ali, porque foi bem na hora que o que o Zanão foi foi puxar ali para rodar, mas é só ele reescrever ali. É, é coisa de de um minutinho ali para ele, mas acho que vale muito mais só o momento que ele que ele olhar a mensagem que eu mandei assim, acho que em algum momento isso acontecer.

**Eduardo Maçan:** Tá. Qualquer coisa assim, eh, escala para mim que eu vejo o Zenon, tá? tá realmente, principalmente depois da saída da da Fadora, eu acho que ele assumiu muito mais coisas ali e a gente tá tendo algumas questões de segurança aqui ali que eu tô acompanhando com ele. Então, eh, é compreensível se ele não tiver olhando tudo assim que ele tá tendo que priorizar algumas coisas, mas fala comigo assim,

**Gabriel Mocelin:** Boa,

**Eduardo Maçan:** me dá visibilidade que a gente tenta achar o espaço e negociar se for o caso.

**Gabriel Mocelin:** boa. Perfeito.

**Igor Oliveira:** Eh, e aí tem outra, eu tenho uma pendência aqui, tá?

**Lucas Souza:** А Tipo, uma pendência que a gente tem aqui, eh, aí a aprovação do PRR que vai subir pro Aurélio.

  
  

### **00:18:38**

  

**Lucas Souza:** Ocelin tá aí, tá gerando esse esse documento basicamente para ele poder revisar. Aí, uma vez que o Auréliel aprove aí a gente tá liberado para subir pra produção esse cara.

**Igor Oliveira:** PRR é APR é a mesma coisa.

**Gabriel Mocelin:** É mais ou menos. PRR é um um processo ali que que foi estabelecido por uma ADR que o Zanon e o Aurélio, acho que hoje tá só a cargo deles, que eles validam se a aplicação tá atendendo todas as as decisões de de engenharia. Eh,

**Igor Oliveira:** É a tal da ADR.

**Gabriel Mocelin:** efetiv oi.

**Igor Oliveira:** É a tal da ADR.

**Gabriel Mocelin:** Isso. ADR é decisões de arquitetura que foram tomadas. Então tem uma série de de ADRs e uma PRR é subir a aplicação,

**Igor Oliveira:** Eu

**Gabriel Mocelin:** é uma validação deles para subir a aplicação pela primeira vez paraa produção. Então eles validam se tá com monitoria, se tem XPTO, tá atendendo uma série de critérios. É basicamente isso que eles estão que eles estão olhando de uma maneira muito mais resumida, tá?

  
  

### **00:19:37**

  

**Gabriel Mocelin:** É muito mais complexo do do que isso. Mas a a arquitetura,

**Igor Oliveira:** fico meu

**Gabriel Mocelin:** a aplicação tem que atender uma série de critérios ali para subir para prod. Basicamente é isso.

**Igor Oliveira:** cérebro, meu cérebro é muito mais simplista que ainda que isso no meu cé cérebro tá o Zanon e o Aurélio sentado numa bancada tipo um cartório com carimbo na mão carimbando.

**Lucas Souza:** É isso,

**Henrique Luiz Sousa:** É isso.

**Lucas Souza:** é isso.

**Henrique Luiz Sousa:** É, ele

**Lucas Souza:** Perfeito,

**Gabriel Mocelin:** É exatamente,

**Lucas Souza:** perfeito.

**Igor Oliveira:** É, é isso.

**Gabriel Mocelin:** é exatamente isso. Eh, claro, obviamente tem uma série de complexidades ali. Eu não, mas é é isso. A gente precisa mandar para lá porque eles aprovando o processo. OK, tá aprovado, pode subir eles e só eles têm essa permissão, aparentemente, talvez o time de foundation, mas não deve não devem utilizar, que é instanciar o namespace da aplicação em produção. Eh, se eu tentar executar aqui o comando, ele vai dizer que você eu não tenho permissão. É basicamente

  
  

### **00:20:30**

  

**Igor Oliveira:** Se os nossos amigos cartorares e se enroscarem, escala pro Eduardo também.

**Gabriel Mocelin:** sim. O Aurélio eu já tinha falado assim para ele, porque o Aurélio veio me chamar. E aí, como é que tá? Tá andando? Eu falei: "Cara, tá andando, mas eu vou precisar de um auxílio seu, de uma priorização para isso." Ele falou: "Beleza, pode me cobrar. E esse dia chegou.

**Igor Oliveira:** Tá

**Gabriel Mocelin:** Eu posso te m\*\*\*\*\*\* no cachorro?" Sim, mas eu vou cobrar ele. Eh,

**Igor Oliveira:** bem.

**Gabriel Mocelin:** eu vou mandar uma mensagenzinha falar, ó, chegou o dia, preciso do seu auxílio ali.

**Igor Oliveira:** Tá bom? E aí a minha pendência que eu fiquei para trazer para vocês, não é nenhuma pendência, tá? É um lembrete. Eh, mas a a plataforma de collections, ontem eu tava olhando o os dados e eu trouxe pro Murilo que os Kipis lá, os indicadores de aplicação do self healing caíram. E ele me contou que teve um problema de marcação. A gente não colocou as marcações do programa na plataforma de collections.

  
  

### **00:21:28**

  

**Igor Oliveira:** E ele inclusive, eu não sei, Mateus, se chegou para você ou se foi pro time, mas ele pediu para refazer as marcações retroativamente e aplicar nas que vem por aí. Eu pediria o mesmo atenção aqui pra plataforma agnóstica. Deve, é premissa do lançamento da plataforma agnóstica continuar marcando com SH AI, SH full e SH partial, tá? Então, só vamos ter certeza absoluta que isso não vai sair sem. Vocês estavam já planejando isso ou não?

**Gabriel Mocelin:** Eu tinha assumido isso em uma conversa e que a gente fez lá atrás, que ela continuasse fazendo essas marcações. Eu não tenho certeza se ela já o fazia, mas a gente pode, se não tiver fazendo, a gente adapta a isso. Mas eu acredito que tava fazendo. Mateus, pode confirmar que já tava

**Igor Oliveira:** Mas acho que teve algum soluço aí na subida última que parou de fazer, né, Mateus? a marcação,

**Mateus Teixeira Castro:** foi,

**Igor Oliveira:** mas aí já vou testar,

**Henrique Luiz Sousa:** Mas aí né?

**Mateus Teixeira Castro:** mas eu não, eu não sei se o pessoal puxou lá olhada aqui.

  
  

### **00:22:26**

  

**Igor Oliveira:** tá? Não tá com você. Se tiver, tá com o Murilo,

**Mateus Teixeira Castro:** Não vai.

**Igor Oliveira:** tá bom?

**Henrique Luiz Sousa:** Eh, de qualquer forma, eles atualizariam a estrutura atual para passar a fazer, né? E aí, uma vez que tem a PR no atual, a gente traz o PR cá também e é para para

**Igor Oliveira:** Tá,

**Gabriel Mocelin:** Isso.

**Igor Oliveira:** só bota na lista de testes de vocês as marcações,

**Henrique Luiz Sousa:** seguir.

**Igor Oliveira:** só isso, tá? Se não tiver, vamos fazer a mãofle na semana que vem, por isso que eu tô um pouco aflito. Então, eu não queria levar dado faltante na semana que vem. Eu queria levar o dado completo.

**Gabriel Mocelin:** Beleza. Aí o retroativo, eu não sei quais cards foram executados.

**Igor Oliveira:** É, não, aí vai ter que ser com a turma de collections lá. Deixa, deixa que eu tô tocando com Ul.

**Gabriel Mocelin:** Beleza,

**Igor Oliveira:** O importante é a gente não sair com faltando marcação aqui. É, e isso tem que ser uma premissa do onboarding das outras turmas, tá?

  
  

### **00:23:17**

  

**Gabriel Mocelin:** totalmente. Eh, concordo, concordo plenamente. Isso é ADR do própria aplicação. vai colocar a gente precisa estar fazendo isso, senão não não dá para subir

**Igor Oliveira:** Tá bom. fase zero. Estou entendendo que essa semana sai.

**Gabriel Mocelin:** com toda a certeza.

**Igor Oliveira:** A gente tinha um desejo barra eh eh esperança de que saísse a fase um também. Eu não entendo que isso vai acontecer.

**Gabriel Mocelin:** vai tentar. Eh, tem algumas coisas que a gente vai vai conseguindo tocar no paralelo em relação ao que o que depende de de Aurélio ou de outras pessoas assim, mas a gente vai tentar correr com com o mais rápido possível com isso.

**Lucas Souza:** É, a princípio a gente assumiu aqui uma estimativa de que na semana que vem a gente já consegue subir essa fase um também.

**Igor Oliveira:** Tá bom.

**Lucas Souza:** Bom,

**Igor Oliveira:** E aí teremos components e collections embarcados.

**Lucas Souza:** é isso aí.

**Igor Oliveira:** Esse timing vai ser bom se a gente conseguir fazer isso, porque a gente abre. Então, qual é o?

  
  

### **00:24:36**

  

**Igor Oliveira:** Então, uma vez que eu fiz agnóstico, coloquei collection, coloquei components, qual é a fase dois?

**Gabriel Mocelin:** eh estruturar a convivência efetivamente entre os times, né? Eh, a gente tem uma chave só, se a gente vai separar isso,

**Lucas Souza:** É verdade.

**Gabriel Mocelin:** se a gente não vai eh a chave com eh light ll. Então acho que é é é é esse esse é o ponto, mas isso não impede que outros times vão vá entrando. É mais uma questão marketual assim da da aplicação mesmo. Eh, eu acho que o o que auxilia isso é a questão das métricas que a gente falou lá atrás, né? A gente consegue ver se tal time tá usando para um agente XPTO, tá gastando $ para resolver um problema. Opa, beleza. Talvez isso seja demais por ticket. Não sei. Eu eu acho que esse é esse é o ganho efetivo dessa dessa fase, tá?

**Igor Oliveira:** Tá bom? No meu horizonte aqui, minhas expectativas para ver se a gente consegue se alinhar. Na semana, na primeira semana de novembro, eu gostaria de fazer o lançamento real oficial.

  
  

### **00:25:47**

  

**Igor Oliveira:** da plataforma para todo mundo no assíncrono. Então, a gente fazer um post direitinho lá no Catelor Releases, fazer um post eh no Catal Prodtech Leadership, fazer os times entenderem que já tem um caminho. Na semana seguinte, que é o Inerson, eu faria uma reunião lá do nosso cataltech leadership focada no onboarding dos times. explicando mais no detalhe eh como é que é, como é que não é, passando um pouco pelo starter kit. Vocês acham que dá para ter esse cronograma de de ação? Vocês vem em outro caminho?

**Lucas Souza:** Eu acho que parece viável. Parece bem viável até dentro do que a gente esperava. A gente quer finalizar a fase um ali que já vai viabilizar a entrada de outros times na semana que vem. Aí a gente fica com esse esse período para para organizar essa apresentação também, né?

**Igor Oliveira:** Então beleza. Então primeira semana de novembro vamos ter o starter kit montado e a divulgação montada no síncrono. Na segunda semana de novembro, vamos ter a apresentação do starter kit e aí vocês me ajudam a mostrar lá pra turma e engajá-los, tá?

  
  

### **00:27:05**

  

**Lucas Souza:** Perfeito. combinado.

**Gabriel Mocelin:** combinado.

**Henrique Luiz Sousa:** О. M.

**Igor Oliveira:** Very good. Mateus, do lado de collections, você já virou abóbora, já saiu totalmente ou você tá apoiando alguma coisa?

**Mateus Teixeira Castro:** Não, já sai algumas coisas lá já. Não tô mais no conteúo mais não.

**Igor Oliveira:** Tá bom.

**Mateus Teixeira Castro:** Tem mais focado aqui no tiro já de factory agora.

**Igor Oliveira:** É, eu sugiro até manter a proximidade aqui de alguma maneira com a gente, porque é um assunto relato e aí vamos seguir trocando aqui,

**Mateus Teixeira Castro:** Sim.

**Igor Oliveira:** tá? Principalmente você e o Gabriel ali.

**Mateus Teixeira Castro:** Uhum.

**Igor Oliveira:** Acho que vale você tá no radar para trazer pra gente e a gente levar para vocês também o que tá acontecendo aqui.

**Mateus Teixeira Castro:** Pronto. Pode voltar comigo aí.

**Igor Oliveira:** No final do dia é um primo do Harn, né, assim, de alguma maneira, né?

**Mateus Teixeira Castro:** É, é bem parecido com Harness, mas com alguns conceitos diferentes.

**Igor Oliveira:** Bom, bom, turma. Tô confiante. Apesar dos nossos engasgos aí, acho que a gente tá conseguindo e vai conseguir confiar. Maçan,algum ponto certo?

**Eduardo Maçan:** Não, gente, por enquanto não.

**Igor Oliveira:** Valeu,

**Lucas Souza:** Fechado. Então,

**Gabriel Mocelin:** Foi isso.

**Lucas Souza:** fô

**Gabriel Mocelin:** Valeu, galera.

**Henrique Luiz Sousa:** Valeu,

**Mateus Teixeira Castro:** pessoal.

**Henrique Luiz Sousa:** pessoal. M.

**Mateus Teixeira Castro:** Yeah.

  
  

### **A transcrição foi encerrada após 00:28:39**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr