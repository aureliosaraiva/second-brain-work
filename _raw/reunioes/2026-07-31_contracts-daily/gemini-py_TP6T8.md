# **ð Observações**  

 jul. 31, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MzFUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1TK0PHQVxznSVxygWY7n9tmMXizL65TMfHDlpy_TP6T8/edit?usp=drive_web&tab=t.jn4glpyveptm) 

  
  

### **Resumo**

Discussão sobre integrações de sistemas, resoluções de problemas técnicos e análise de resultados operacionais de contratos.  
  
**Atualizações de integrações técnicas**  
Integrações de Auto Equity avançam e testes de top up ocorrem em produção. Correções de falhas em assinaturas e links de garantidores seguem em andamento.  
  
**Otimização de processos operacionais**  
Discutiu-se a automação da consulta de documentos para eliminar dependências manuais e o status da migração para Finetec. Avalia-se a necessidade de verificar incidentes na versão 3 do Clicks.  
  
**Desempenho e metas contratuais**  
O volume de 25 contratos acumulados no mês superou o período anterior. Decidiu-se estabelecer a meta de 550 contratos para o próximo mês.

  
  

### **Próximas etapas**

  - \[Renata Dias Batista\] Investigar V3 Clicks: Analisar se o problema reportado pelo time de componentes esta relacionado a virada da versao 3 da Clicks. Avaliar a necessidade de realizar rollback para a versao 1 caso o erro persista.
  - \[Maicon Barbosa Fiuza\] Agendar Reuniao Spike: Organizar uma chamada na segunda-feira para discutir questoes de banco de dados relacionadas a migracao de SCD para Finetec.
  - \[Erika Miwa Takahama\] Classificar Documentos CJ2: Realizar a classificacao do upload de documentos no fluxo de CJ2. Habilitar a sinalizacao de IK para liberar o publico.
  - \[Ronaldo Dias\] Contatar LAS Automacao: Verificar com o time de LAS a possibilidade de automatizar o acesso ao MDO. Discutir a remocao da necessidade da planilha de controle.
  - \[Maicon Barbosa Fiuza\] Finalizar Integracao 247: Concluir a integracao com Flexmit referente a tarefa 247.
  - \[Maicon Barbosa Fiuza\] Mover 248 Review: Alterar o status da tarefa 248 para code review.

  
  

### **Detalhes**

  - **Entrega e Integração de Auto Equity**: Natan Rodrigues De Oliveira e Renato Filippelli discutiram a entrega e integração de \*Auto Equity\* ([00:00:37](https://docs.google.com/document/d/1TK0PHQVxznSVxygWY7n9tmMXizL65TMfHDlpy_TP6T8/edit?ouid=108913238464406425154#heading=h.wujg6ykqmfop)). Foi confirmado que o time de reestruturação já iniciou o trabalho em paralelo e, embora não tenham realizado testes formais de interface, o entendimento de ambos é que o produto e os casos de uso são os mesmos, permitindo a continuidade do fluxo ([00:01:40](https://docs.google.com/document/d/1TK0PHQVxznSVxygWY7n9tmMXizL65TMfHDlpy_TP6T8/edit?ouid=108913238464406425154#heading=h.btdljet5vuj8)).
  - **Status de Testes em Produção**: Renato Filippelli informou que os fluxos de \*top up\* já estão sendo testados em ambiente de produção ([00:02:39](https://docs.google.com/document/d/1TK0PHQVxznSVxygWY7n9tmMXizL65TMfHDlpy_TP6T8/edit?ouid=108913238464406425154#heading=h.j7c8elmlna2c)).
  - **Problemas com Link do Garantidor**: Renata Dias Batista relatou a investigação de um problema onde o garantidor não recebia o link de assinatura, causado por uma falha no \*endpoint\* e no salvamento de regras no \*BSP Complex\*. A correção para este caso já está em fase de testes ([00:05:04](https://docs.google.com/document/d/1TK0PHQVxznSVxygWY7n9tmMXizL65TMfHDlpy_TP6T8/edit?ouid=108913238464406425154#heading=h.j5zsa2yzwzj5)).
  - **Investigação de Falhas na Assinatura do Click**: Renata Dias Batista descreveu a análise de um problema em que o sistema exigia que a mesma pessoa assinasse quatro vezes o contrato. Embora tenham sido identificados ajustes potenciais no \*additional requirement\*, a causa raiz específica ainda está sob investigação ([00:05:04](https://docs.google.com/document/d/1TK0PHQVxznSVxygWY7n9tmMXizL65TMfHDlpy_TP6T8/edit?ouid=108913238464406425154#heading=h.j5zsa2yzwzj5)).
  - **Validação de Inner Search**: Renata Dias Batista e Renato Filippelli estão investigando um problema na \*inner search\* que bloqueia testes de outras tarefas, com o código relevante já submetido ao ambiente de \*stage\* ([00:06:31](https://docs.google.com/document/d/1TK0PHQVxznSVxygWY7n9tmMXizL65TMfHDlpy_TP6T8/edit?ouid=108913238464406425154#heading=h.2tjtq3qlw5ow)).
  - **Progresso em Consignado**: Natan Rodrigues De Oliveira confirmou a conclusão dos testes do \*card\* 247 e a submissão do \*card\* 248 para revisão de código, destacando que a integração dos \*endpoints\* do \*BFF\* até a configuração do \*Flexmit\* está operando sem bloqueios ([00:06:31](https://docs.google.com/document/d/1TK0PHQVxznSVxygWY7n9tmMXizL65TMfHDlpy_TP6T8/edit?ouid=108913238464406425154#heading=h.2tjtq3qlw5ow)).
  - **Migração de SCD para Finetec**: Maicon Barbosa Fiuza relatou que está finalizando o \*Spike\* de migração de \*SCD\* para \*Finetec\* e aguarda respostas do time de \*DBRE\* sobre questões de banco de dados. Foi sugerida a realização de uma reunião na segunda-feira para detalhar a análise e estressar os pontos pendentes ([00:07:43](https://docs.google.com/document/d/1TK0PHQVxznSVxygWY7n9tmMXizL65TMfHDlpy_TP6T8/edit?ouid=108913238464406425154#heading=h.qyz0jzx1laj5)).
  - **Investigação de Problemas na V3 do Clicks**: Henrique Luiz Sousa e Natan Rodrigues De Oliveira debateram um chamado sobre possíveis problemas relacionados à virada para a \*V3\* do \*Clicks\*. Decidiram priorizar a verificação se o caso reportado é isolado ou recorrente para determinar a necessidade de \*rollback\* para a \*V1\* ([00:10:07](https://docs.google.com/document/d/1TK0PHQVxznSVxygWY7n9tmMXizL65TMfHDlpy_TP6T8/edit?ouid=108913238464406425154#heading=h.29rx22efxlpx)).
  - **Integração de IQ Externo no CJ2**: Ronaldo Dias propôs antecipar iniciativas de \*IQ\* externo na jornada \*CJ2\* (\*Customer Journey 2\*), sugerindo a criação de uma sinalização de \*IQ\* na \*LAP\* (\*Loan Application\*) para eliminar a dependência operacional de uma planilha manual utilizada pelo \*BSP\* para a localização de boletos ([00:11:52](https://docs.google.com/document/d/1TK0PHQVxznSVxygWY7n9tmMXizL65TMfHDlpy_TP6T8/edit?ouid=108913238464406425154#heading=h.v71hvdso5imt)).
  - **Automação do Processo de IQ**: Natan Rodrigues De Oliveira esclareceu que o \*Contracts\* já processa \*IQ\* externo, mas a integração atual ainda requer que o \*BSP\* consulte uma planilha para localizar o \*MDO\*. Ronaldo Dias e Erika Miwa Takahama discutiram a viabilidade de automatizar o acesso ao \*MDO\* via botão no sistema, embora a priorização desta melhoria junto ao time de \*Laç\* (orquestração) continue um desafio ([00:15:19](https://docs.google.com/document/d/1TK0PHQVxznSVxygWY7n9tmMXizL65TMfHDlpy_TP6T8/edit?ouid=108913238464406425154#heading=h.2b8phcnxvh5x)) ([00:18:25](https://docs.google.com/document/d/1TK0PHQVxznSVxygWY7n9tmMXizL65TMfHDlpy_TP6T8/edit?ouid=108913238464406425154#heading=h.qdxp08ezid4k)).
  - **Definição de Backlog para CJ2**: Ronaldo Dias sugeriu classificar o \*upload\* de documentos na \*CJ2\* como um habilitador para o \*IQ\* externo ou focar em calculadoras para o simulador no \*backoffice\*, visando otimizar a operação antes de mover essas tarefas para o \*orchestration\* ([00:22:48](https://docs.google.com/document/d/1TK0PHQVxznSVxygWY7n9tmMXizL65TMfHDlpy_TP6T8/edit?ouid=108913238464406425154#heading=h.47v3uh2g3ujv)).
  - **Resultados e Metas de Contratos**: Ronaldo Dias celebrou um desempenho positivo, com 14 contratos fechados na semana atual, superando o total das quatro semanas anteriores (8 contratos) e alcançando 25 contratos acumulados no mês. Foi estabelecida a meta de 550 contratos para o próximo mês, o que exigirá uma atuação mais intensa do comercial ([00:25:17](https://docs.google.com/document/d/1TK0PHQVxznSVxygWY7n9tmMXizL65TMfHDlpy_TP6T8/edit?ouid=108913238464406425154#heading=h.91uawtjxk8ea)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=87DcvMCrjim9AOxRWkJ5DxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 31, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:37**

  

**Natan Rodrigues De Oliveira:** E aí, Renato? Bom,

**Renato Filippelli:** Beleza,

**Natan Rodrigues De Oliveira:** beleza, pô. Você estou,

**Renato Filippelli:** testou?

**Natan Rodrigues De Oliveira:** velho. Graças a Deus, tarefas estão andando. Só uns probleminhas aí que a gente tem que ver,

**Renato Filippelli:** Ah,

**Natan Rodrigues De Oliveira:** né?

**Renato Filippelli:** mas aí tem que ter, né? Senão não tem

**Natan Rodrigues De Oliveira:** Cara, eu não não tô lembrando.

**Renato Filippelli:** graça.

**Natan Rodrigues De Oliveira:** A gente considerou a questão de top para entrega de auto equity.

**Renato Filippelli:** Hum.

**Natan Rodrigues De Oliveira:** Considerou?

**Renato Filippelli:** Eh, não, mas em paralelo o time de estruturação, reestruturação começou a fazer. Então, tá rodando. Não sei que status que tá, sabe?

**Natan Rodrigues De Oliveira:** Ah, entendi. Porque pelo que eu lembro, o Felipe até tinha estava tendo uns problemas quando ele tava implementando lá e aí eles passavam pelo mesmo local de autoecity, autoecity forcilor, né, nova esteira. E aí ele veio me perguntar aqui no privado se a gente tá olhando para isso.

  
  

### **00:01:40**

  

**Natan Rodrigues De Oliveira:** Eu falei que a gente tá implementando com a com a Renata. E aí quando chegar a hora, né, de fazer os testes ali, a gente vai fazer a a interface com eles, né, para ver se tá tudo certo. Mas ô ô, Renata, agora que você chegou, perguntar para ti, a gente a gente considerou no refinamento, é que eu não tô lembrando, tá? A gente considerou no refinamento migrar não só firstilowa, mas topap também de autoe equity na besteira. Você tá no mudo.

**Renata Dias Batista:** Acho que não. M.

**Renato Filippelli:** É, na prática não tem não teria diferença ali, né?

**Natan Rodrigues De Oliveira:** Exato. Esse é o ponto.

**Renato Filippelli:** né?

**Natan Rodrigues De Oliveira:** Aí teria que testar e fazer uma uma ponte ali com eles, né?

**Renato Filippelli:** Sim,

**Natan Rodrigues De Oliveira:** Para para ver se tá tudo certinho.

**Renato Filippelli:** porque acho que são os mesmos us cases e aí é o mesmo produto que chega,

**Natan Rodrigues De Oliveira:** Passa no mesmo lugar.

**Renato Filippelli:** mas na prática não tem de desenvolvimento.

**Renata Dias Batista:** Так.

**Renato Filippelli:** No meu ponto de vista não tem diferença

  
  

### **00:02:39**

  

**Renata Dias Batista:** Угу.

**Natan Rodrigues De Oliveira:** É,

**Renato Filippelli:** não.

**Natan Rodrigues De Oliveira:** eu eu também tava com isso na cabeça mesmo. Era mais validar e testar, tal.

**Renato Filippelli:** É que eles não tão quer dizer, tão testando agora em produção, né? pelo que eu tô vendo

**Natan Rodrigues De Oliveira:** Ah, já tão em produção. Caramba,

**Renato Filippelli:** já,

**Natan Rodrigues De Oliveira:** legal.

**Renato Filippelli:** mas eu não tô acompanha de perto o fluxo de top não.

**Henrique Luiz Sousa:** E aí, pessoal? Bom

**Renato Filippelli:** Bom

**Natan Rodrigues De Oliveira:** Bom dia,

**Maicon Barbosa Fiuza:** Bom dia,

**Erika Miwa Takahama:** Bom dia,

**Renato Filippelli:** dia,

**Natan Rodrigues De Oliveira:** M.

**Henrique Luiz Sousa:** dia,

**Renato Filippelli:** tá?

**Henrique Luiz Sousa:** Acho que a gente pode começar, né?

**Maicon Barbosa Fiuza:** Boa. Deixa eu mandar aqui pra genteou gira, né? diferente aqui, ó. A bo tem dois com aqui no pequenas evoluções.

**Renata Dias Batista:** Eh, esse de baixo, esses dois foram reportados ontem pelo time do dos meninos lá.

**Maicon Barbosa Fiuza:** Isso.

**Renata Dias Batista:** Eh, o de baixo a gente tá tá gerando, eles falaram que o garantidor não de não recebeu o link paraa assinatura.

  
  

### **00:05:04**

  

**Renata Dias Batista:** a gente tá tá gerando o link certinho na busca deles. Eh, não tá vindo porque tá com eles estão o end point lá realmente não não tá certo. E aí a gente viu ali um problema que era o que o Natan falou mesmo, a questão do grupo lá e e da Rul, ele não tá especificando e aí o BSP Complex não tá salvando direitinho ali.

**Renato Filippelli:** Так.

**Renata Dias Batista:** E aí a correção já tá aqui em andamento, já tô na fase de teste dela já. Essa outra de cima foi um problema que na Click eh tinha eh várias repetições lá de, né, uma pessoa tinha que assinar quatro vezes o mesmo contrato para poder liberar lá. E aí, esse aí eu investiguei, eh, vi ali algumas ajustes que talvez melhorem, mas nada que justifique ter dado esse problema, não. Então, lá na hora de fazer o adicional requirement, eh,

**Henrique Luiz Sousa:** aqui.

**Renata Dias Batista:** deve ter entrado ali em luvito ali mais algumas vezes do que não deveria. Esse aí eu tô dando mais uma olhadinha mais a fundo para poder achar mesmo que pode ter causado problema.

**Maicon Barbosa Fiuza:** que sair três. Acho que não tem agora o da iner search lá ti dois em validação, dois aqui contigo, Renato.

  
  

### **00:06:31**

  

**Henrique Luiz Sousa:** Окей.

**Renata Dias Batista:** Eh, esse aí a Flagonou aqui comigo. Eh, tô ali olhando com o Renato o que é que pode estar acontecendo.

**Renato Filippelli:** Oh.

**Renata Dias Batista:** Eu acabei de subir o código, mandei ele para ele para ver se tá em stage mesmo. Eh, apesar de que os logs também eu tinha enviado, mostrado para ele a tela. Não, não, não falei. Tô falando aqui agora eh que se os logos apareceram, talvez estava em stage, mas enfim, vamos continuar investigando. E aí, esse aí tá tá bastante eh bloqueante há bastante tempo e eu preciso liberar esse para poder conseguir testar o resto das outras tarefas.

**Maicon Barbosa Fiuza:** Beleza. Alguns com Natã aqui na parte do consiga nada.

**Natan Rodrigues De Oliveira:** Eh, o 247 foi testado, eu subi. Se tu puder fechar, por favor, a integração com Flexmit. Eh, o próximo ali, o 248, eu acabei de testar, tá? Você pode arrastar para code review, por favor. Eu vou mandar o link ali pro pessoal de consignado, dar uma revisada.

  
  

### **00:07:43**

  

**Natan Rodrigues De Oliveira:** Ele já ele faz o link ali dos end points do BFF até chegar no na configuração do Flexmit do card anterior, tá? Aí os outros eu vou testando em sequência ali antes de começar voltar a implementar o resto porque tem bastante alteraçãozinha aí eu vou carregar essas alterações até o final ali, tá? Mas tá indo OK, sem bloqueios.

**Maicon Barbosa Fiuza:** Boa, mano. E por último, tem o da Migrade SCD para Finetec. Tô aqui com o Spike. Eu abri um chamado ontem pro time de DBRE, peg perguntando algumas questões ali de banco de dados para complementar no Spike e tô terminando esse cara. Então eu acho que hoje eu consigo terminar já esse spike e só ficar aí aberto essas questões de banco ali, né, que eu acho que são importantes também para considerar ali na na ideia da migração. Não sei se eu marco uma, já deixo marcado a cal pra segunda pra gente estressar um pouco ali, mas aí eu vou avisando vocês.

**Renato Filippelli:** A gente pode ir discutindo nos refinamentos ali, mano. Não sei se funcionar.

**Maicon Barbosa Fiuza:** Boa, mano. Tem muita coisinha

  
  

### **00:09:08**

  

**Renato Filippelli:** É,

**Maicon Barbosa Fiuza:** nesse

**Renato Filippelli:** isso aí vai ser bem eh, como eu posso falar?

**Maicon Barbosa Fiuza:** aquela questão de tá amarrado com o banquinho lá tá bem bem chatinha,

**Renato Filippelli:** É,

**Maicon Barbosa Fiuza:** tá?

**Renato Filippelli:** a análise vai ser bem, não vai ser tão rápida no meu ponto de vista,

**Natan Rodrigues De Oliveira:** extenso.

**Renato Filippelli:** mas a gente pode ir refinando, não sei se diariamente ou a gente usa a agenda de terça e quinta que a gente tem, mas se quiser marcar uma na segunda, não tem problema. Se for tá travada alguma parte a gente pode fazer.

**Maicon Barbosa Fiuza:** Ei, Ronaldo

**Ronaldo Dias:** Bom, gente, cheguei atrasado,

**Henrique Luiz Sousa:** Fala Ronaldo.

**Ronaldo Dias:** mas vindo a hora da graça aqui.

**Maicon Barbosa Fiuza:** pegou

**Ronaldo Dias:** Eu cheguei no fim da dele, né, galera? Já tô assim. Então é isso aí.

**Renato Filippelli:** Feliz Julo.

**Ronaldo Dias:** Feliz Júnior. Não, mas eu aproveitar tirar umas dúvidas com vocês, mas pode ser no fim da dele, se vocês ainda não não terminaram dele.

**Henrique Luiz Sousa:** Acho que já terminamos, né?

**Ronaldo Dias:** Já terminaram?

**Henrique Luiz Sousa:** Alguém tem mais algum ponto?

  
  

### **00:10:07**

  

**Ronaldo Dias:** Então,

**Natan Rodrigues De Oliveira:** Acho que não.

**Henrique Luiz Sousa:** Eh,

**Ronaldo Dias:** eu cheguei nisso aí.

**Henrique Luiz Sousa:** eu eu só tenho um ponto rapidinho.

**Natan Rodrigues De Oliveira:** M.

**Henrique Luiz Sousa:** Eh, o pessoal lá de Components comentou que eles pegaram um chamado eh que eles estão desconfiando que seja relacionada a virada ali paraa V3 da Clicks, tá? Não sei. Eh, o Gabriel abriu trad com com a naquele canal que a gente tem em conjunto, né, falando dele, mas para que tá todo mundo fique ciente aí da de que tem esse esse

**Renato Filippelli:** O sea,

**Henrique Luiz Sousa:** caso. Fala aí,

**Natan Rodrigues De Oliveira:** Não,

**Henrique Luiz Sousa:** Natã.

**Natan Rodrigues De Oliveira:** eu só queria eh levantar a mão ali para pra Renata. Ô, ô, rei, se você puder só ver, eh, tentar adiantar um pouco para ver se o problema tá relacionado com a V3, porque aí a gente faz rollback, a gente a gente muda para V1 para não causar mais problemas, tá?

**Renata Dias Batista:** Beleza.

**Natan Rodrigues De Oliveira:** Valeu,

**Ronaldo Dias:** Boa. Mas V3,

**Henrique Luiz Sousa:** Boa.

**Ronaldo Dias:** vocês estão falando estera antiga ou estera nova?

  
  

### **00:11:08**

  

**Ronaldo Dias:** Foi na estera nova que subiu, né? Opa,

**Henrique Luiz Sousa:** A gente virou para todo mundo,

**Ronaldo Dias:** tô falando todo mundo,

**Henrique Luiz Sousa:** né?

**Ronaldo Dias:** tá?

**Natan Rodrigues De Oliveira:** Sim, todo mundo.

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** É porque na nova não sei se for um problema não parece um problema impeditivo, porque virou ontem cedo,

**Natan Rodrigues De Oliveira:** M.

**Henrique Luiz Sousa:** Угу.

**Ronaldo Dias:** não foi? Porque a gente fechou o contrato ou subiu bem tarde. A gente fechou o contrato até o fim do dia ali. Pingou dois contratos na esteira nova depois 18.

**Natan Rodrigues De Oliveira:** A gente virou para V3,

**Ronaldo Dias:** Vai ter nada.

**Natan Rodrigues De Oliveira:** a gente virou para V3, acho que na quarta até. Eh,

**Ronaldo Dias:** Ah,

**Natan Rodrigues De Oliveira:** vimos alguns contratos passar tanto de alto quanto consignado,

**Ronaldo Dias:** então

**Natan Rodrigues De Oliveira:** mas aí é mais para ver mesmo se pode ser algum problema ali com a V3 e talvez medir a quantidade de de contratos que estão com problema, porque se for grande aí acho que vale a pena voltar para V1

**Ronaldo Dias:** Ah, tá boa.

**Henrique Luiz Sousa:** Uhum. É,

**Ronaldo Dias:** Talvez algum impediritivo,

  
  

### **00:11:52**

  

**Henrique Luiz Sousa:** era,

**Natan Rodrigues De Oliveira:** ali.

**Henrique Luiz Sousa:** acho que é um um contrato só que chegou lá,

**Ronaldo Dias:** né?

**Henrique Luiz Sousa:** né? Pode ser algum caso de borda também, mas vale a gente

**Natan Rodrigues De Oliveira:** É, exatamente.

**Ronaldo Dias:** ali quer chegar. Não.

**Natan Rodrigues De Oliveira:** É isso que eu queria saber,

**Ronaldo Dias:** Belê.

**Natan Rodrigues De Oliveira:** se é caso de bordo ou se tem mais.

**Henrique Luiz Sousa:** Угуm.

**Ronaldo Dias:** Boa, gente. Eh, tô aproveitando aqui tirar uma dúvida com vocês. Talvez vocês não saibam responder de bateponto, talvez já esteja até no radar de vocês, tá? Eh, eu comecei a dar uma acelerada nesse tema porque em jeitus a gente ficou no cenário sem backlog, estamos sem PM, né? Então ficou mais caótico lá. E aí eu tava tentando jogar um tema para eles tentarem dar uma adiantada. Até marquei uma reunião com você à tarde aí, Érica. Tô tentando furar uma fila aqui de discovery para tentar antecipar alguma coisa lá, tá? Aí vê se você a Tati topam aí o que eu tô propondo ou tem uma sugestão diferente. Mas qual que é o a questão, tá? Eh, minha sugestão era tentar antecipar algumas coisas de IQ lá em CJ2, lead com IQ.

  
  

### **00:12:52**

  

**Ronaldo Dias:** Eh, pelo que a gente viu do processo, tem toda uma questão que a gente tem que receber um documento, subir ali um um boleto, contrato, algumas coisas que a gente precisa subir e o pessoal se comunica na operação eh por uma planilha, né? Então, marca-se numa planilha eh que esse boleto que tem que ser feito e ao pessoal de formalização lá de BSP lá no banquinho lê essa planilha e quita antes de fazer o desembolso no fluxo antigo. É isso, né? Eh, e aí a dúvida de milhões, eu não sei se rolou alguma discussão já desse tipo, eu não participei do checkpoint ontem. Eh, teria alguma marcação em contracts que a gente faz para, tipo, sinalizar que esse lead tem um um IQ, a gente tá pronto para cont lidar com o IK e repassar isso, eh, sinalizar isso lá pro banquinho na interação ali com o BSP, só para ver se, tipo, ele tem um trampo muito grande que talvez vha a pena priorizar outra coisa em CJ2. ou se minimamente tem cara que tem tem sinales, um sinal de que dá pra gente seguir por aqui.

**Henrique Luiz Sousa:** Aí você você tá falando sobre o IK externo, né, que é aquele fluxo manual que eles tá

**Ronaldo Dias:** Isso. Isso. Porque sei lá, entendo que a gente marcaria na lap que tem um IQ também, né?

  
  

### **00:14:15**

  

**Ronaldo Dias:** Tem um boleto e marcaremos a lap que tem o IQ.

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** Aí é mais saber se cont recebendo essa essa lap com essa marcação,

**Henrique Luiz Sousa:** Sim.

**Ronaldo Dias:** se ele pararia o cliente na no step ali de de pagamento de débito. Não sei se seria esse step exatamente, mas se ele não avançaria pro desembolso, porque o desembolso nesse caso deveria ser o troco, né?

**Henrique Luiz Sousa:** Mhm.

**Ronaldo Dias:** Se for um enrosco muito grande, talvez a uma iniciativa que tem que ser mais orquestrada e é melhor eu puxar outra coisa lá em CJ to, tá?

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** Por isso que era mais para ter esse feeling aqui.

**Henrique Luiz Sousa:** É, eu eu acho que tinha alguns detalhes que precisava rever. Eu eu lembro que o Gui puxou esse tema junto com a Tati e com outras pessoas no passado e tinha questão ali de o local onde o onde o boleto ia subir para

**Renato Filippelli:** M.

**Henrique Luiz Sousa:** para que ele precisa ser quitado, né? Tinha detalhes ainda que não tavam bem definidos. Fala aí, Natã.

**Natan Rodrigues De Oliveira:** Boa. Eh, sobre isso, Contracts tá tá transparente já, tá? Todos os débitos que chega pra gente, a gente processa e manda pro pro banquinho, inclusive que é externo, tá?

  
  

### **00:15:19**

  

**Natan Rodrigues De Oliveira:** Então, hoje a gente já tem alguns exemplos de auto equity esteira atual barra antiga que tá vindo com

**Ronaldo Dias:** antiga,

**Natan Rodrigues De Oliveira:** IK externo.

**Ronaldo Dias:** né?

**Natan Rodrigues De Oliveira:** A gente tá mandando para lá o doc ID ou alguma outra informação que esteja em referência ID, document ID, uma coisa assim lá na Lap, né? O único ponto é que eh eles ainda precisam hoje bater na planilha porque eh o banquinho não tá integrado com documents parachar para puxar esse boleto. Então é isso que teria que desenvolver. Só que lá do lado de bank aqui em contro que está tudo

**Ronaldo Dias:** Ah, então acho que esse é o ponto.

**Natan Rodrigues De Oliveira:** certinho.

**Ronaldo Dias:** Acho que a gente não precisa nascer resolvendo também esses enroscos. Eu acho que dá para rodar mais ou menos como é na esteira antiga, né?

**Natan Rodrigues De Oliveira:** Uhum.

**Ronaldo Dias:** Eh, e na antiga já tá usando via low application também esses o envio desses parâmetros, né? Ah, então acho que não parece ter tanto em rusco. Acho que obviamente tem oportunidade de melhorias, mas eu acho que não seria um problema. Vale checar com mais calma, mas não parece ser um problema a gente talvez começar já pôr o pé aqui.

  
  

### **00:16:23**

  

**Ronaldo Dias:** Não deveria ter um blocker tão grande aqui em contes, pelo menos. Renato está bem

**Renato Filippelli:** Não,

**Ronaldo Dias:** reflexivo.

**Renato Filippelli:** a gente conversou ontem sobre isso no checkpoint e até mandei pra Érica algumas informações, mas aí eu fiquei mais feliz ainda que hoje já tem gente usando Érica, o a estrutura ali, então de fato tem o COP para fazer,

**Ronaldo Dias:** Tá rodando,

**Renato Filippelli:** você precisa Aí,

**Erika Miwa Takahama:** Mas aonde que tá isso? Você sabe?

**Ronaldo Dias:** então.

**Renato Filippelli:** Natã, o que a Érica tá perguntando é que como que grava na Lap débitos o o pessoal da esteira antiga. barra atual. Você sabe

**Natan Rodrigues De Oliveira:** Não sei, mas eu posso indicar o André Nerry, o André Ner que tá que tava olhando para isso com mais foco ali, tá?

**Ronaldo Dias:** É, até para dar o check, a esteira antiga de autoecity, todos os perfis passam por contracts agora, né?

**Natan Rodrigues De Oliveira:** Eu

**Ronaldo Dias:** ou ainda tá limitado ao perfil ouro, porque o débito, o IK não não será foge do perfil ouro. Não sei se vocês sabem desse ponto.

**Natan Rodrigues De Oliveira:** não sei se todos são todos.

**Ronaldo Dias:** Acho que é todos, né? Eu lembro que tinha rolado do nosso lado para expandir os perfis e acho que o pessoal de cartões,

  
  

### **00:17:24**

  

**Natan Rodrigues De Oliveira:** Legal. Uhum.

**Ronaldo Dias:** até para cartões funcionar precisava passar por contracts. Então eles também iam expandir do lado deles ali o uso. Eu só não tinha certeza se tava no mesmo formato que a gente aqui ou em versões semelhantes de

**Natan Rodrigues De Oliveira:** Eu

**Ronaldo Dias:** API e tudo mais.

**Natan Rodrigues De Oliveira:** sei, eu sei que garantidor e débitos tá passando aí. Eu não sei se isso já abrange todos os perfis, mas que bom,

**Ronaldo Dias:** Ah, provavelmente sim.

**Natan Rodrigues De Oliveira:** que bom,

**Ronaldo Dias:** Acho que são os mais enroscados, eu acho.

**Natan Rodrigues De Oliveira:** boa. M.

**Erika Miwa Takahama:** Eh, Natã, o quando você falou da planilha, que precisa mandar ali os dados,

**Natan Rodrigues De Oliveira:** Eu

**Erika Miwa Takahama:** eh, Yeah. Eh, qual planilha é essa que você tá falando,

**Natan Rodrigues De Oliveira:** também não sei, mas eu posso passar o nome de quem talvez

**Erika Miwa Takahama:** tá? Porque eu tô com uma planilha aqui que é de quê que eu tava entendendo com a galera que eles no final acabam colocando tudo

**Natan Rodrigues De Oliveira:** saiba.

**Erika Miwa Takahama:** lá. E nessa planilha, pelo que eu tô entendendo, só tem o número do contrato e o link do MDO, eh, que é pro time de eh BSP conseguir localizar esse IQ, né?

  
  

### **00:18:25**

  

**Erika Miwa Takahama:** Eh, e aí ele estava falando que Calma, deixa eu resgatar aqui a mensagem dele para eu não falar besteira.

**Natan Rodrigues De Oliveira:** Mhm.

**Erika Miwa Takahama:** Eh, e agora, cadê o canal? A gente tem tanto canal,

**Ronaldo Dias:** E pior que o nome que não é um campo nome fácil de busca.

**Erika Miwa Takahama:** é pequeno.

**Natan Rodrigues De Oliveira:** Tem vários canais, deve ter várias coisas que também,

**Erika Miwa Takahama:** Eh,

**Ronaldo Dias:** É.

**Erika Miwa Takahama:** pois é,

**Natan Rodrigues De Oliveira:** né?

**Erika Miwa Takahama:** porque eles falaram que a gente pediu o time da Miriam para um botão no nosso sistema da BSP que ao clicar abriia diretamente o MDO de formalização, mas isso não foi possível priorizar. Isso resolveria a necessidade dessa planilha existir. Então, não é verdade isso. Tem outras funções nessa planilha, talvez.

**Ronaldo Dias:** Não, não é que essa essa planeira ela só diz do que eu entendo do processo, tá? Eu participi de uma reunião lá atrás do Inerson, que eu acho que talvez é um pouco tanto que o Henrique comentou ali, que a Tati, o Gui tavam vendo. E eu lembro que eh acho que foi até para viabilizar o IK no na historia antiga via Contrix.

  
  

### **00:19:20**

  

**Ronaldo Dias:** Eu acho que foi foi isso, se eu não me engano. Eh, essa planeira ela tem o link do MDO para facilitar que o a pessoa no banquinho, ela abre o navegador, cola o link e já cai na página para ela poder pegar o boleto. Então esse botão seria para eliminar essa necessidade de saber aonde ele precisa cair no lead certo,

**Erika Miwa Takahama:** Ah,

**Ronaldo Dias:** tá?

**Erika Miwa Takahama:** tá.

**Ronaldo Dias:** É para isso que eles usam a planilha

**Erika Miwa Takahama:** Nossa.

**Ronaldo Dias:** hoje.

**Erika Miwa Takahama:** Tá, mas então se a gente fizesse esse essa adição de ter já no portal isso não precisaria mais a planir então

**Ronaldo Dias:** Aparentemente não,

**Erika Miwa Takahama:** tá

**Ronaldo Dias:** mas aí o ponto é que ali não é necessariamente o nosso scope. Se fosse seria meio que um inner sece,

**Erika Miwa Takahama:** entendi.

**Ronaldo Dias:** tá?

**Erika Miwa Takahama:** Tá

**Ronaldo Dias:** E apesar de falar, pô, é só um link,

**Erika Miwa Takahama:** beleza.

**Ronaldo Dias:** aí só tem o desafio das variações, porque podem ser links diferentes para cada produto, né?

**Erika Miwa Takahama:** Tá

**Ronaldo Dias:** Eh, até pro autoect,

**Erika Miwa Takahama:** beleza.

**Ronaldo Dias:** né? Então, tem um autoacte antigo, teria que ser um link pro MDO, que aí tem um padrão próprio dele de link, tem o o novo Autocit, que seria pro backoffice e sei lá, consignado, talvez hoje é backofice também, mas talvez não é o não é o nosso mesmo visualizador de lápis,

  
  

### **00:20:28**

  

**Ronaldo Dias:** sabe? seriam próprio deles

**Erika Miwa Takahama:** É, então tô vendo que no V0 vai ter que nascer com essa planilha do mesmo jeito,

**Ronaldo Dias:** lá,

**Erika Miwa Takahama:** vai ficar eternamente com ela.

**Ronaldo Dias:** mas acho que é no mundo ideal, minha opinião, não deveria nem ter motivo paraa pessoa de BSP precisar acessar o backoffice da BU. A gente, eles deveriam conseguir renderizar esse documento lá, né? var.

**Renato Filippelli:** M.

**Ronaldo Dias:** Essa seria a melhor solução, mas acho que talvez a ideia do botão seria meio que um quick win para não ter todo esse trabalho, tá? Eu

**Renato Filippelli:** Mas acho que vale quem que faria isso ajuste no banquinho, Ronaldo? Las, né?

**Ronaldo Dias:** acho que tá com pessoal de laç

**Renato Filippelli:** Talvez vale a gente só trocar uma figurinha para ver se já não puxa

**Ronaldo Dias:** minha.

**Renato Filippelli:** esse do modelo ideal,

**Ronaldo Dias:** É,

**Renato Filippelli:** sabe?

**Ronaldo Dias:** é,

**Renato Filippelli:** Acho que não vale a soja,

**Ronaldo Dias:** eu, eu não colocaria como impeditivo, mas eu acho que vale dar cutucada, né?

**Renato Filippelli:** hein?

**Ronaldo Dias:** Vai que cola, vai que passa.

**Henrique Luiz Sousa:** É, e a Miriam acho que tá fazendo jogo duro, hein?

  
  

### **00:21:38**

  

**Henrique Luiz Sousa:** Difícil conseguir uma uma priorização do lado deles lá. Só

**Ronaldo Dias:** É, no fim do dia o maior, os maiores interessados são eles, porque é já é um capacity deles alocado

**Henrique Luiz Sousa:** nurce.

**Ronaldo Dias:** ali. Então, se eles têm algum foco de redução de custo, automação, aí eu acho que eh poderia ser um gatilho deles. Pra gente, o contrato já foi assinado. Tem só um pouco da experiência do cliente, né, que a gente o desembolso ser mais rápido é melhor,

**Henrique Luiz Sousa:** Mhm.

**Ronaldo Dias:** mas eu não sei o quanto também ter a planilha torna o desembolso necessariamente mais rápido ou mais lento, sabe? Se ela não traz erro operacional, a gente tá falando de, sei lá, 2, 3 minutos. Não é isso que muda o processo de de desembolso pro cliente de forma mais significativa,

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** sabe? Mas, pô, a gente é uma empresa grande,

**Henrique Luiz Sousa:** Boa.

**Ronaldo Dias:** não deveria estar dependendo de planilha para lá e para cá, né? Então, acho que a gente tem que perseguir um pouco dessa maturidade. Então, o não a gente já tem, acho que eu provocaria, tá?

**Henrique Luiz Sousa:** Faz

**Ronaldo Dias:** Mas eu não impediria também se eles não toparem fazer, tá?

  
  

### **00:22:48**

  

**Ronaldo Dias:** E acho que é isso.

**Henrique Luiz Sousa:** sentido.

**Ronaldo Dias:** E acho que Éricas tomou um pouquinho de spoiler, tá? Porque a minha proposta era tentar classificar esse upload de documentos lá por CJ to porque hoje não tem classificação, que me parece ser um enabler pra gente poder sinalizar isso na lap e liberar esse público, tá? Se não for isso, eu tentaria colocar alguma coisa de calculadora ali do simulador no backoffice que a gente também colocando comercial seria interessante ter. Mas como o comercial tem discussões mais amplas aí sobre atuação de comercial e agentes, eh, eu tô olhando com mais bons olhos pro perfil do OK.

**Erika Miwa Takahama:** Ok.

**Ronaldo Dias:** Tá?

**Erika Miwa Takahama:** M.

**Ronaldo Dias:** Ou talvez, já te adiantando já você pensar um pouquinho, aquela marcação eh se o L é top, first lowan e o canal do backofice, não sei se você já pensou alguma forma de sinalizar isso. Poderia ser um tema legal pra gente encaixar ali toque de caixa em CJ to. Tá bom? Se nada tiver tranquilo, aí eu vou jogar eles lá pro orquestration para puxar back logo junto com orquestration, tá bom? M. E é isso, gente. Desculpa desvirtuar dele aqui p\*\*\*\* dele extended,

**Henrique Luiz Sousa:** Imagina

  
  

### **00:24:05**

  

**Ronaldo Dias:** mas obrigado aí. Vocês mataram várias

**Renato Filippelli:** Só contemplando um um ponto que você trouxe,

**Ronaldo Dias:** dúvidas.

**Renato Filippelli:** Ronaldo, além de fazer o upload ou na jornada ou operação assistida desse IK

**Henrique Luiz Sousa:** Ne.

**Renato Filippelli:** externo, tem o cadastro na lap desses dessas informações. É isso que eu tava trocando uma ideia com a Érica. Então,

**Ronaldo Dias:** Is

**Renato Filippelli:** ou se auto serviço componente fazer isso, né, de alguma forma, ou se for operação assistida, vai ter uns campos que vai precisar ser digitado manualmente.

**Ronaldo Dias:** boa. Eu acho que essa parte acho que a gente pode ir em steps, né? Eu, por mais que não dá para ligar, talvez e colher o valor de ter a classificação de documentos, eu acho que ela é um enabler. Aí eu acho que a gente ganha tempo se a gente for realmente para esse caminho para verificar o que a gente precisa atualizar na LAAP e aí já coloca na tarefa para para realizar esse preenchimento pro comercial ali. Belê? Valeu, gente. E divide boa notícia com vocês aí. Estamos semana boa aí. Foram 14 contratos essa semana, hein? A gente fez em uma semana quase o dobro do que a gente fez nas outras quatro primeiras semanas do mês e o mês,

  
  

### **00:25:17**

  

**Henrique Luiz Sousa:** Boa.

**Ronaldo Dias:** a semana não acabou, tá? Então até o fim do dia, quem sabe brota mais uns três aí pra gente comemorar um pouco

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** mais.

**Henrique Luiz Sousa:** A gente vai chegar perto de perto de 50. Quanto que a gente tá?

**Ronaldo Dias:** Não, a gente tá em 25 contratos,

**Henrique Luiz Sousa:** 25.

**Ronaldo Dias:** tá? Tá fechando por dia essa semana. Os dias bons, quatro, no dia mais fraco, dois. Nenhum dia foi menos que isso,

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** tá? Eh, tô chutando que a gente melhor cenário feche perto de de 30 ali, tá? Eh,

**Henrique Luiz Sousa:** Boa

**Ronaldo Dias:** o que torna o nosso desafio ainda maior pro para esse mês que agora a gente deveria perseguir, deveria, não, vamos perseguir eh 550 contratos, tá? Só que aí já entra um cenário de que pequenas melhorias de experiência, destraves ali, talvez não jogue a gente nesse patamar. Provavelmente a gente venha com uma atuação mais forte de comercial para convencer o cliente, principalmente no topo do funil ali para avançar mais,

**Henrique Luiz Sousa:** Boa.

**Ronaldo Dias:** tá?

**Natan Rodrigues De Oliveira:** Ô gente, Eh,

**Henrique Luiz Sousa:** Ah.

  
  

### **00:26:20**

  

**Natan Rodrigues De Oliveira:** desculpa ser chato, mas quando eu entrei, vocês estavam todos eh todos comemorando aí. Você pode repetir o que que foi falado?

**Ronaldo Dias:** Boa.

**Natan Rodrigues De Oliveira:** Só para eu comemorar feliz

**Ronaldo Dias:** Não, eu só só para você ficar feliz também. Tô, pô, tem um pouco do trabalho de todo mundo aqui,

**Natan Rodrigues De Oliveira:** também.

**Ronaldo Dias:** tá? Eh, a gente fez nessa semana, eh, pô, já vou vender o peixe já, tá? O dobro do que a de contratos fechados do que a gente fez nas três primeiras,

**Natan Rodrigues De Oliveira:** Что?

**Ronaldo Dias:** três, quatro, quatro primeiras semanas do mês. Esse mês tem cinco semanas, né? Eh, então assim, a gente tinha feito eh oito contratos até semana passada. dentro das sexta-feira da semana passada, que a gente colocou uma entrega importante ali na sexta e depois disso a gente voou aqui, já fizemos 14 contratos.

**Natan Rodrigues De Oliveira:** Legal. Que

**Ronaldo Dias:** Estamos um total de 25,

**Natan Rodrigues De Oliveira:** bom.

**Ronaldo Dias:** é um pouquinho menos da metade do que a gente deveria ter feito, que é 55, tá? Eh, mas agora é partir pras cabeças, porque agora a brincadeira começa a ficar séria, que a gente vai ter que fazer 50, 550, tá?

  
  

### **00:27:25**

  

**Ronaldo Dias:** Então vocês vão ver bastante para esse próximo mês.

**Natan Rodrigues De Oliveira:** para esse próximo mês em

**Ronaldo Dias:** Exato. Então agora o bicho pega para valer aqui.

**Natan Rodrigues De Oliveira:** agosto.

**Ronaldo Dias:** Então deve começar a ter comercial atuando, deve começar a ter um volume mais expressivo de leads passando na esteira pra gente chegar nesse resultado, tá?

**Natan Rodrigues De Oliveira:** Boa. Fechou.

**Ronaldo Dias:** Pra gente não ter uma curva tão vertiginosa pro final de setembro a gente chegar em 30% que daria uns 1600 e trol elite, tá? E que para não ser uma curva tão vertigenosa para no fim do ano a gente bater 90%, tá? Belê, turma. Então é isso, só para vocês dividirem aí também um pouco do orgulho. Eu sei que a gente não bateu a meta, mas avançamos, né? Estamos avançando e vamos que vamos aí pras cabeças pra gente chegar lá, tá bom?

**Henrique Luiz Sousa:** Maravilha.

**Ronaldo Dias:** Valeu galerinha,

**Henrique Luiz Sousa:** Beleza,

**Ronaldo Dias:** bom almoço aí para vocês.

**Natan Rodrigues De Oliveira:** Bom demais.

**Erika Miwa Takahama:** Valeu,

**Ronaldo Dias:** Falou.

**Erika Miwa Takahama:** gente.

**Henrique Luiz Sousa:** valeu gente.

**Renata Dias Batista:** Até mais.

  
  

### **A transcrição foi encerrada após 00:28:32**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr