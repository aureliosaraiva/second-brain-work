# **ð Observações**  

 ago. 3, 2026

## **Pressure Test**

convidado [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com)

Anexos [Pressure Test](https://calendar.google.com/calendar/event?eid=M2s1MXFqc3BncDFqaWIzcmZlYW1pZ2ZrYW8gcm9uYWxkby5kaWFzQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?usp=drive_web&tab=t.w958qc2d3f83) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1I03gn8wrQqSDlpqKGjBzOW4g73L0xy-U9blaXteAYks/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Revisão do roadmap de testes de pressão e complexidade técnica, culminando na definição de foco no ativo.  
  
**Roadmap e metas definidos**  
Roadmap de testes de pressão prioriza impactos de negócio sobre chamadas técnicas de API. Framework demonstrou sucesso na detecção de falhas críticas em ambiente de produção.  
  
**Complexidade técnica e versionamento**  
Sincronização de dados entre produtos distintos gera desafios na gestão de versões e segurança. Processamento de atualizações exige validação rigorosa para evitar atritos na experiência do usuário.  
  
**Foco inicial no ativo**  
Uso de técnicas de desenvolvimento guiado por comportamento assegura maior cobertura de cenários. Decisão de limitar o 1 esforço de teste ao ativo simplifica a complexidade inicial.

  
  

### **Próximas etapas**

  - \[Marcelo Rodrigues (Marcelinho)\] Apoiar I Factory: Atuar como ponto focal para suporte e esclarecimento de dúvidas da I Factory visando maior tração no desenvolvimento.
  - \[A equipe\] Validar refluxo endereço: Efetuar o desenvolvimento de um caso de uso para alteração de endereço no orquestrador e aplicar testes de estresse para validar o comportamento do sistema.
  - \[Ronaldo Dias, Marcelo Rodrigues (Marcelinho)\] Focar teste em assets: Focar o desenvolvimento de cenários de teste na garantia (asset) para validar o redirecionamento de fluxo em caso de alterações. Iniciar com esse escopo para estressar o cenário antes de avançar para casos mais granulares.
  - \[Marcelo Rodrigues (Marcelinho)\] Estudar BDD: Estudar a abordagem BDD (Behavior Driven Development) para integrar aos testes de pressão (pressure tests). O objetivo é facilitar a criação de testes e permitir que o progresso seja reportado e compreendido pelas áreas de negócio.
  - \[Eduardo Maçan\] Atualizar Ricardo: Informar ao Ricardo sobre o status do projeto, incluindo a conclusão do fluxo linear e a prontidão das decisões assistidas. Comunicar que a equipe está refinando os fluxos e iniciando o uso de ativos para testes de redirecionamento.

  
  

### **Detalhes**

  - **Atraso e Início da Reunião**: Ronaldo Dias pediu desculpas pelo atraso devido a um alinhamento sobre o "orchestration" com Renan, enquanto Eduardo Maçan e Marcelinho discutiam o roadmap do "pressure test". Eduardo destacou que o framework de teste já demonstrou sucesso ao identificar um bug em produção ([00:00:03](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.wyxukrvntfnu)).
  - **Roadmap do Pressure Test**: O grupo revisou o planejamento de julho, confirmando que o fluxo linear e o refluxo de decisões assistidas estão concluídos. Foi observado que o atendimento comercial ainda não está desenhado, o que causou inversões nas entregas planejadas anteriormente ([00:01:58](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.bui6x4jiwa0r)) ([00:07:24](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.riz3psobbf3e)).
  - **Especificação de Testes de Negócio**: Eduardo e Ronaldo debateram que a forma de especificar os testes deve focar no impacto de negócio, e não apenas em chamadas técnicas de API. O objetivo é compreender como o orquestrador e a aplicação de empréstimo (Loan Application) absorvem impactos, como a invalidação de uma garantia ([00:03:10](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.bd3z8znpubkk)).
  - **Complexidade em Cenários de Home e Auto**: Ronaldo Dias pontuou que cenários como o surgimento de um cônjuge no final do processo impactam a análise de crédito e risco. Essas situações exigem que o sistema seja capaz de reiniciar etapas ou ajustar o fluxo automaticamente ([00:08:51](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.qf261v5t8c6y)).
  - **Limitações do Teste Caixa Preta**: Foi discutido que o "pressure test" atua como um sistema de caixa preta e depende da implementação prévia das funcionalidades na Loan Application e no orquestrador. Portanto, a alteração de dados só pode ser testada após o desenvolvimento dessas funcionalidades ([00:12:23](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.12ws4kngwkpj)).
  - **Alinhamento com Atuação Comercial**: Ronaldo Dias sugeriu integrar a edição de dados com a atuação do comercial, permitindo que consultores realizem alterações e mitigando o risco de o agente não performar em cenários onde a funcionalidade não está disponível, garantindo que a feature entregue tenha valor real ([00:14:33](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.113dufjfzmmr)).
  - **Estratégia de Casos de Uso**: Eduardo Maçan e Ronaldo Dias acordaram em focar inicialmente em um caso de uso específico, como a alteração de endereço, para validar como o orquestrador reage. A ideia é evitar a tentativa de prever todos os cenários possíveis de imediato, focando na arquitetura de resposta ([00:15:44](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.iao360uua8zs)).
  - **Gestão da I Factory**: Ronaldo Dias propôs que Marcelinho atue como ponto focal para alinhar a comunicação com a equipe de I Factory. O objetivo é reduzir o ciclo de perguntas e respostas, permitindo que o trabalho ganhe tração mais rapidamente ([00:19:04](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.ps5e6ekww6h)).
  - **Granularidade das Alterações de Dados**: O grupo discutiu que, para entidades como endereço, a granularidade deve ser simplificada, tratando qualquer alteração como um evento de revalidação para simplificar a lógica de teste e a resposta do sistema ([00:21:05](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.cccb5mx6qpnn)).
  - **Comunicação de Sinais e Complexidade**: Foi abordada a dificuldade técnica de como a Loan Application deve enviar sinais ao orquestrador sobre alterações de dados. Como produtos diferentes (Home e Auto) possuem políticas distintas, a reação do sistema depende do contexto específico do produto ([00:22:46](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.j0q2g2fd53cr)).
  - **Versionamento de Pessoas (Person)**: Houve uma discussão profunda sobre o versionamento de dados de pessoa ("Person"). O sistema mantém versões distintas associadas a diferentes produtos (Auto vs. Home), o que cria complexidade na sincronização quando dados são alterados, pois a estrutura de controle é baseada no histórico de cada aplicação ([00:25:10](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.fnfnqsdpq6el)).
  - **Controle de Versões e Ponteiros**: Ronaldo Dias e Marcelinho explicaram que cada produto possui ponteiros separados para a versão da pessoa. Eles discutiram como o sistema lida com o versionamento (V1, V2, etc.) e a dificuldade de realizar a reconciliação entre versões de produtos distintos quando ocorrem alterações ([00:27:53](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.huan17yo09va)).
  - **Processamento de Atualizações**: Foi esclarecido que, ao processar um "put" ou "post" de dados, o sistema sobrescreve as informações. O versionamento é gerido pelo framework subjacente, o que pode ou não incrementar o número da versão dependendo se houve uma alteração real ou se os dados permanecem idênticos ([00:29:36](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.fkcpt6p7j36o)).
  - **Validação e Segurança de Dados**: Marcelinho pontuou a diferença de segurança entre versões de dados (V1 vs. V2), onde a V2 possui validação mais rigorosa (autenticada), enquanto a V1 é usada no início do processo. A necessidade de evitar atritos na experiência do cliente, como pedir OTP muito cedo, justifica essa complexidade ([00:32:04](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.sdopfcwiywwl)).
  - **Adopção de BDD e TDD**: Marcelinho sugeriu adotar a abordagem BDD (Behavior Driven Development) nos testes para facilitar a leitura por parte da área de negócios. Adicionalmente, Eduardo propôs utilizar práticas de TDD (Test Driven Development), implementando o teste antes da funcionalidade para garantir que os cenários de refluxo sejam cobertos desde o início ([00:34:46](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.n6go9g8rul1a)) ([00:41:45](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.sw76d9rp9ij0)).
  - **Escopo Inicial para Pressure Test**: O grupo decidiu focar o primeiro esforço de "pressure test" no ativo (Asset). Qualquer alteração nos dados do ativo deve disparar um refluxo para estressar o cenário, deixando granularidades menores para uma evolução futura ([00:39:39](https://docs.google.com/document/d/1Iy7P_T1Sx2rVDvgzQbkjjPDlqOMPaNrg8Mogy__j2HM/edit?ouid=108913238464406425154#heading=h.gff6s65l07sf)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=RvLnZiAow3qHtB785y7tDxIVOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 3, 2026

## **Pressure Test - Transcrição**

### **00:00:03**

  

**Ronaldo Dias:** Opa, desculpa o atraso, gente.

**Marcelo Rodrigues (Marcelinho):** Ronaldo, tá tranquilo.

**Ronaldo Dias:** Tava organizando ali o sniper no orchestration com

**Marcelo Rodrigues (Marcelinho):** O Ah,

**Ronaldo Dias:** Renan.

**Marcelo Rodrigues (Marcelinho):** boa. É uma foi só pegar uma água rapidinho e já volto. Eh,

**Ronaldo Dias:** Belê.

**Marcelo Rodrigues (Marcelinho):** aí ele tava só explicando aqui que a ideia é a gente olhar um pouco mais, né, para para esse world map ali, né, do pressure test.

**Ronaldo Dias:** Aham.

**Marcelo Rodrigues (Marcelinho):** pressure over pressure. Опа. Там

**Ronaldo Dias:** Opa, tá no mudo você.

**Eduardo Maçan:** Eu escutei sua voz no momento em que eu saí buscar uma água ali que você não tinha entrado ainda.

**Marcelo Rodrigues (Marcelinho):** ма

**Ronaldo Dias:** Não, mas foi mal pelo atraso ali. Tava com Renan num num papo rápido,

**Eduardo Maçan:** Isso.

  
  

### **00:00:47**

  

**Ronaldo Dias:** estendeu.

**Eduardo Maçan:** Eh, vamos lá. Eu tive agora na sexta-feira, eu mandei uma mensagem lá pro pro Ricardo, falei que o pressure test, é, um framework de testes, né? Eu não tô tão convencido no nome, mas foi o nome que pegou. Eu tava falando isso pro Marcelinho, né? O ele pegou primeiro bug em produção. Então isso acho fenomenal, sinal que uma boa evidência de que vale a gente investir, especialmente agora que a gente vai ficar mais complexo, né? E eu tava conversando com Mazuk agora a pouco, né? Com Aurélio também. Eu coloquei o horário como opcional aqui porque aí ele recebe o o transcription ali.

**Ronaldo Dias:** o transcription da da reunião, né?

**Eduardo Maçan:** Deixa eu achar onde é que eu deixei. aquela apresentação que a gente tinha feito, que eu apresentei pro pro Mazuk, ele tava ele tava ele começou a perguntar algumas coisas que a gente já tinha colocado ali naquela apresentação. Agora onde? Ah,

**Ronaldo Dias:** Será que é essa aqui,

**Eduardo Maçan:** tá aqui.

**Ronaldo Dias:** moça? Pera aí.

**Eduardo Maçan:** Não, eu já achei.

  
  

### **00:01:58**

  

**Ronaldo Dias:** Ou você achou?

**Eduardo Maçan:** Achei tudo tranquilo que eu como eu tinha apresentado,

**Ronaldo Dias:** Achou?

**Eduardo Maçan:** eu tinha tirado a aba da minha aba principal e ela tinha se perdido no meio das outras janelas ali. Deixei ela apresent uma em cada agora. Achei. Então, vai lá. Isso aqui foi que eu apresentei para para ele, foi o que a gente apresentou no começo do mês de julho. Opa, já tôendo. Obrigado aqui. Vamos lá, né? A gente falou, né, da independência de adquistrador, do do work, da replicação do workflow, relatórios automáticos. Essa parte eu não passei muito,

**Ronaldo Dias:** Угуm.

**Eduardo Maçan:** eh, mas aqui tá bem entendido, principalmente o foco em robustez tanto do da plataforma, eh, mas como mas principalmente dos fluxos, né, e da e das regras que orquestram esses fluxos. Esse é o o foco. E aí, Marcelinho, o que eu tava, a gente tava falando antes do Ronaldo entrar aqui, ã, como o foco não é carga, o foco não é é muito mais a robusteza ali da das decisões e do que a o a combinação low, application e orquestrador oferecem possibilidades de tratar

  
  

### **00:03:10**

  

**Marcelo Rodrigues (Marcelinho):** Вот.

**Eduardo Maçan:** refluxo. A especificação desses testes, ela tem que ser realmente no nível de de negócio.

**Ronaldo Dias:** Угуm.

**Eduardo Maçan:** A gente tava falando, Ronaldo, que o Marcelin tava comentando que a maneira de especificar o teste é muito eh técnica. Então, sei lá, eh, imagina que se você chamar uma API da da do low application e remover a garantia e depois passar isso pro próximo, seria o equivalente de de pedir para uma para trocar a garantia do do negócio,

**Ronaldo Dias:** Isso.

**Eduardo Maçan:** entendeu? Mas assim,

**Marcelo Rodrigues (Marcelinho):** Oh.

**Eduardo Maçan:** não interessa pra gente que isso vai gerar uma chamada de API, ela pode falhar ou não. E tem diferentes contornos na chamada da PI. interessa é o seguinte, a gente o cliente, seja um, seja um agente, seja o cliente no auterviço, seja uma pessoa, eh, um no interface de administração lá do comercial, né, no portal de operações, alguém invalidou uma uma garantia, eh, como é que o orquestrador e a L application absorvem esse impacto? Eh, eu imagino que se a pessoa anular o a garantia que tá na lua, Mano, tá tá na véspera do tá ali pronta para ir pro pra etapa da da assinatura de contrato.

  
  

### **00:04:47**

  

**Eduardo Maçan:** Ah, a pessoa simplesmente diz assim: "Ah, essa garantia não é válida". A gente de alguma maneira deveria perceber isso, orquestrador e loa, né? Jogar essa LOA para um status inicial ali de solicitar a garantia, obviamente não descartando os as outras informações que ela que ela

**Ronaldo Dias:** Já foram,

**Eduardo Maçan:** colheu coletores,

**Ronaldo Dias:** já foram cor capt uradas antes,

**Eduardo Maçan:** né? talvez, exceto do daquele, né, porque ele tá inválido para aquela lua.

**Ronaldo Dias:** né?

**Eduardo Maçan:** E aí a gente deveria ter assim de alguma maneira expressado que o próximo passo nesse caso seria solicitar uma garantia.

**Ronaldo Dias:** Eh, você tga uma uma cadeia, na verdade, né? Você solicita uma garantia, eh, você roda, no caso da garantia ali, ah, política de isenção de vistoria novamente, porque a anterior poderia ser isenta e essa talvez não seja disso aí. Vai, pode derivar fazer vistoria ou não. E aí, olhando para esteira de alta como ela é hoje, né, falando só da garantia, bate de novo na política de contrato, caso o cliente tivesse lá no final para verificar se não tem alguma outra pendência, algum outras coisas. Então, dispara uma cadeia de de coisas, uma mudança desse tipo,

**Eduardo Maçan:** É, e aí eu não sei se a gente aí no se a gente vai se a gente define o teste como

  
  

### **00:06:04**

  

**Ronaldo Dias:** né?

**Eduardo Maçan:** uma uma lista de eventos a acontecerem do tipo, ah, vai trocar garantia e essa garantia precisa de de uma vistoria ou vai trocar garantia e essa garantia não precisa de uma vistoria. são são cenários,

**Ronaldo Dias:** Cenários possíveis ali, né?

**Eduardo Maçan:** eu acho que é muito mais a gente ter para cada etapa essas esses cenários,

**Ronaldo Dias:** Угуm.

**Eduardo Maçan:** eh, e aí tentar rodar o o end to end para ver qual foi o estágio final do da da, né, daquela daquele cenário desenhado para todos os componentes. é um caminho, porque aí a gente teria uma explosão combinatória que garanti a de tudo, né? Mas a o que se quer, deixa eu avançar aqui, né? E eu a gente ficou debatendo essa esse slide aqui e depois uma descrição que é você, você viu esse material, Marcelinho? Eu só viu,

**Marcelo Rodrigues (Marcelinho):** Enfim, eu me basei nele.

**Eduardo Maçan:** tá? Então assim,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Eduardo Maçan:** e isso daqui, né, 10/07 a gente estaria, eu acho que a gente tá Dani já eh nesse do fluxo linear.

**Marcelo Rodrigues (Marcelinho):** Isso. Uhum.

  
  

### **00:07:24**

  

**Eduardo Maçan:** Agora a gente estaria olhando isso daqui foi impactado pela pelas férias do do Marcelinho. É,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Eduardo Maçan:** a gente imagino que a gente deveria estar trabalhando nisso daqui.

**Marcelo Rodrigues (Marcelinho):** mas refluxo independência de breakofice também tá contemplado isso.

**Ronaldo Dias:** Tá contemplado já.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Eduardo Maçan:** Ah,

**Marcelo Rodrigues (Marcelinho):** O foi desse,

**Ronaldo Dias:** Aquele o dono do Marcelinho foi

**Eduardo Maçan:** a gente já

**Marcelo Rodrigues (Marcelinho):** é, foi desse segundo.

**Ronaldo Dias:** disso.

**Marcelo Rodrigues (Marcelinho):** O primeiro só teve o deslize de um dia,

**Eduardo Maçan:** Ah,

**Marcelo Rodrigues (Marcelinho):** na verdade. Eh, eu vim segunda-feira, saí correndo, a gente terminou.

**Eduardo Maçan:** mas esse daqui também a gente já tá

**Marcelo Rodrigues (Marcelinho):** Isso.

**Ronaldo Dias:** Já tá Dani

**Eduardo Maçan:** dando,

**Marcelo Rodrigues (Marcelinho):** Esse foi o que foi dando na semana passada que eu te falei ali,

**Ronaldo Dias:** tá

**Marcelo Rodrigues (Marcelinho):** já acho que é, foi semana passada.

**Eduardo Maçan:** incluindo do refluxo de decisões

**Marcelo Rodrigues (Marcelinho):** Exato. O refluxo de decisão assistida tá lá.

  
  

### **00:08:04**

  

**Eduardo Maçan:** existidas,

**Ronaldo Dias:** isso.

**Marcelo Rodrigues (Marcelinho):** O que não tá contemplado ainda é aquela questão do atendimento do comercial que hoje não ligou ainda. O Vin tá começando, tá trabalhando agora. Então eu acho que ele não tá nem desenhado,

**Eduardo Maçan:** que seria esse da Esse daqui é o

**Ronaldo Dias:** Acho que não tá nem desenhado.

**Eduardo Maçan:** que

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** Foi uma uma uma evolução que surgiu depois,

**Marcelo Rodrigues (Marcelinho):** É isso.

**Ronaldo Dias:** acho que até desse desenho,

**Eduardo Maçan:** então

**Marcelo Rodrigues (Marcelinho):** É porque a gente inverteu algumas entregas.

**Ronaldo Dias:** né?

**Marcelo Rodrigues (Marcelinho):** Isso que é complicado. Às vezes a gente inverte entrega e quebra o nosso roadmap aqui do que a gente tá

**Eduardo Maçan:** Tá? Então,

**Marcelo Rodrigues (Marcelinho):** falando.

**Eduardo Maçan:** então vou vou ignorar um pouquinho esse daqui, refluxo de alteração de dados, mas eu vou voltar para cá. O que a gente ficou falando é eh,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Eduardo Maçan:** eu fiquei de checar, eu achava que isso aqui tinha ficado pronto e esse aqui a gente devia estar trabalhando.

  
  

### **00:08:51**

  

**Eduardo Maçan:** Então, melhor do que do que isso, a gente a gente tá pronto no nos dois. E aí o a gente ficou nesse quatro que era justamente o que interessava a todo mundo. Por quê? Porque a gente tá nessa nesse debate da jornada de eh consideração. A gente decidiu que não faria não não investiria na jornada de consideração em autos no momento. a gente vai olhar para isso em seguros e a Mas em altos e sabendo que que a gente tem essa eh, a gente tem esse desejo e e essa e essa necessidade da flexibilidade do do da do das jornadas, eventualmente o o usuário tá no no meio pro fim da da originação ali do processo e ele resolve Ah,

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Eduardo Maçan:** não. Eu tinha esque o exemplo que deu, né? Eu esqueci que eu tinha quitado o meu carro já. Sabe alguma coisa assim que faz a muda completamente as premissas daquela que a Luan tá tá

**Ronaldo Dias:** É, em home tem o mais maluco de todos.

**Eduardo Maçan:** conduzindo?

**Ronaldo Dias:** Eh, eu sou casado, aparece no final, aí muda todo o jogo.

**Marcelo Rodrigues (Marcelinho):** esqueci que eu casei,

**Ronaldo Dias:** Esqueci que eu caso.

  
  

### **00:10:23**

  

**Ronaldo Dias:** Esqueci de falar que eu sou casado.

**Marcelo Rodrigues (Marcelinho):** né?

**Eduardo Maçan:** Ah, tem

**Ronaldo Dias:** Tem essa pessoa precisa falar.

**Eduardo Maçan:** essa.

**Ronaldo Dias:** vez que não vai compor renda, precisa falar que é casado bastante volta bastante

**Eduardo Maçan:** Mas isso não volta. Volta tudo mesmo.

**Ronaldo Dias:** coisa. Pode ser que a operação caia até se o cônjuge tiver muita dívida, tive muito mesmo ele com pondo render, ele derruba a

**Eduardo Maçan:** Porque aí tem que entrar o tem que fazer análise de de crédito,

**Ronaldo Dias:** operação.

**Eduardo Maçan:** incluindo o cônjuge, mesmo que ele não participe do contrato ali, porque ele pode eh porque aquela pessoa pode estar indiretamente

**Marcelo Rodrigues (Marcelinho):** Compromete.

**Ronaldo Dias:** Exato. Ele não compõe renda,

**Eduardo Maçan:** comprometida.

**Ronaldo Dias:** mas ele compõe dívida. E a análise jurídica entra também,

**Marcelo Rodrigues (Marcelinho):** Ja.

**Ronaldo Dias:** porque pode ser que, sei lá, eu tô limpo, sem nenhum processo, nada, mas a minha esposa tem uma empresa, vamos dizer que ela tem um processo trabalhista. A a garantia corre risco, então volta de novo. Análise de crédito, análise de risco. Nesse caso só pula a garantia. Então é, faz um rebolío e às vezes surge quase lá na reta final esses esse cônjuge aí,

  
  

### **00:11:19**

  

**Eduardo Maçan:** o cuge,

**Ronaldo Dias:** esse cônje.

**Eduardo Maçan:** né?

**Ronaldo Dias:** Bde que é casado até as

**Eduardo Maçan:** Tá.

**Ronaldo Dias:** últimas.

**Eduardo Maçan:** Não, beleza. Mas então, voltando, né? Eh, bom, em home a gente, pelo jeito, vai ter mais cenários para fazer pressure test.

**Ronaldo Dias:** Vai,

**Eduardo Maçan:** Então,

**Ronaldo Dias:** vai.

**Eduardo Maçan:** assim, eh o que a gente tem que fazer eh dar um um prazo para esse para esse quatro, quando que a gente vai tá pronto para fazer a especificação do teste nesses cenários mais complexos do tipo eh, e a gente precisa entender como é que a gente expressa esse teste, né? eh,

**Marcelo Rodrigues (Marcelinho):** M.

**Eduardo Maçan:** do tipo alteração de dados, o cliente, o cliente é é é mais complexo, né? Porque vai depender muito de que dados ele tem, para que dados ele pode alterar e para que novas condições que vão ser realizadas,

**Ronaldo Dias:** Exato. E acho que o momento que ele tá também interfere se ele vai abrir uma nova,

**Eduardo Maçan:** né?

**Ronaldo Dias:** se ele mantém a que ele já tem. Se for mais cedo, pode ser que ele, sei lá, troquei a troquei a garantia, mas eu tô lá no começo.

  
  

### **00:12:23**

  

**Ronaldo Dias:** Eh, eu não preciso reabrir um monte de tarefa porque eu já tenho essas tarefas abertas, sabe? Então, tem esses cenários também.

**Eduardo Maçan:** Nesse caso, o que eu sugeriria, né, a gente a gente eh não fazer a a de repente a o teste end to end, mas a gente garantir que quando a gente pode até aproveitar os testes end e no meio de um deles, né, tipo a fazer alteração de um dos dados.

**Marcelo Rodrigues (Marcelinho):** É, o ponto só, Marcela, é que assim, a construção do teste é muito simples, tá? Assim, aí a tira de letra aqui e aí a gente só tem que ficar, eu preciso prestar muita atenção porque às vezes ela assumia, às vezes tem que nem aconteceu aqui, ah, era um bug de comportamento, ela documentou como verdade, aí o teste da verde. Aí você presta atenção,

**Eduardo Maçan:** Eh

**Marcelo Rodrigues (Marcelinho):** ué, não, mas não era acontecer isso, né? O único detalhe, mas o ponto é que isso depende da construção do sistema. Como a gente tá fazendo um teste caixa preta, precisa desenvolvido. Então o que que atrasou aqui até nossa implementação?

  
  

### **00:13:33**

  

**Marcelo Rodrigues (Marcelinho):** O refluxo de decisão assistida precisava estar pronto na Lua Application para eu conseguir simular na Lua Application o completar. da tela para ele desencadear tudo no

**Eduardo Maçan:** Tá? Então,

**Marcelo Rodrigues (Marcelinho):** orquestrador.

**Eduardo Maçan:** a alteração de dados a gente não conseguiria começar a trabalhar

**Ronaldo Dias:** o PR, a gente não consegue trabalhar o pressure test até a gente implementar a orquestração.

**Eduardo Maçan:** com

**Marcelo Rodrigues (Marcelinho):** Exato, porque a gente trabalha em Blackbox, né?

**Ronaldo Dias:** Eh,

**Marcelo Rodrigues (Marcelinho):** Então a gente joga lá na no sistema, só que a gente precisa ter no sistema como é que é a estrutura.

**Ronaldo Dias:** o máximo que deria para fazer, mas acho que aí tem um é um TDD grande,

**Eduardo Maçan:** sabe por quê?

**Ronaldo Dias:** né? Porque se você faz tudo o teste antes e bota para validar depois a estrutura, aí pode ser uma forma de validar, mas você pode ter algum erro de implementação do do pressure test que você acabou não pegando. Mas acho que pode ser um caminho pra gente experimentar também, porque até dividindo maçã, a gente vai tá eh vai ter uma definição importante essa semana que é da atuação do comercial, tá? até troquei uma figurinha rápida na dele ali com Aurélio.

  
  

### **00:14:33**

  

**Ronaldo Dias:** Ele trouxe até uma visão eh que eu acho que é importante. Então ele até tá com a gente ali que ele trouxe uma visão da gente, ele vê que é importante sim a gente priorizar ali o o backoffice, talvez como ele é hoje, pensando em mitigar risco eh do agente não performar em todos os cenários, né? Ele tem um receito, o pessoal tá olhando para um cenário muito específico, né? na hora de comparar com o baseline ali no o o agente de sals, tá? A gente entrando com atuação do comercial, a gente casa junto com a alteração de dados, né? Porque é é uma jornada esquisita o cliente falando com o consultor pedir para mudar alguma coisa e o consultor não ter como fazer isso, né? Então, a gente pensou em casar junto com esse momento, essa edição de dados, eh, e isso dá sempre em conjunto, obviamente, com refluxo para ela. Então, a partir do momento que eu permito trocar algum da garantia, por exemplo, no no backoffice, eh, eu tenho que pensar em estruturar esse refluxo. Se eu reestruturo esse refluxo, mas eu não tenho como trocar a garantia no de forma alguma, eu entreguei uma feature que ela não traz valor de curto prazo pra gente. Então, é esse o balanço que a gente precisa encontrar, tá?

  
  

### **00:15:44**

  

**Eduardo Maçan:** Tá, mas assim, o que o negócio tá interessado ali, o que o o Sérgio, o Ricardo, eles querem, é saber assim, eu vou poder trocar o o dado da garantia, sei lá, o que que o o a arquitetura tá preparada para lidar com essa exceção. Então a gente não, como meu ver, a gente, assim, se a gente tem API de escrita da Long Application e a gente pode fazer esse essa alteração, eh, a gente poderia fazer o teste eh, de, sei lá, alteração de nome. Eh, inventei um aqui que não faz muito sentido.

**Ronaldo Dias:** Aham.

**Eduardo Maçan:** Alteração de endereço.

**Ronaldo Dias:** Boa. Essa esse pode acontecer.

**Eduardo Maçan:** A pessoa pode alterar o endereço. Eh, eu só preciso da teoricamente da API do estado, da alteração de estado e checar se a pessoa no meio do processo eh alterou o endereço, por exemplo, eh o que que acontece? Qual que é a decisão do próximo passo do orquestrador? Eh, eh,

**Ronaldo Dias:** Ага.

**Eduardo Maçan:** e se a decisão do próximo passo do orquestrador foi jogar pro começo, a gente teria como simular até a primeiro que a gente poôde jogar pro começo e segundo de eu pensar pensando alto aqui com vocês, por isso tô meio confuso aqui.

  
  

### **00:17:12**

  

**Ronaldo Dias:** Não, mas eu acho que eu acho que eu peguei a ideia,

**Marcelo Rodrigues (Marcelinho):** Угу.

**Ronaldo Dias:** moça.

**Eduardo Maçan:** Isso.

**Ronaldo Dias:** Acho que talvez aqui seria tá pegar um use case. Minha sugestão,

**Eduardo Maçan:** Aham.

**Ronaldo Dias:** talvez pegamos um use case, pode ser até o de endereço que a gente já tem a p no backend para fazer isso. E tem teoria tem até tela, né? é que hoje a gente não tá ofertando ela no backoffice para fazer a qualquer momento. A momentos que a gente sabe que pode fazer, né? Eh,

**Eduardo Maçan:** Isso.

**Ronaldo Dias:** mas vamos pegar talvez endereço. A gente evoluir o orquestrador para lidar com esse esses refluxos de endereço. Monto o per teste para validar esses cenários e a gente já mostra, né, já a calidade de como a arquitetura se comporta nesse

**Eduardo Maçan:** Qual vai ser o comportamento?

**Ronaldo Dias:** usífico. A gente não precisa prever todos porque acho que todos vai ter a complicidade, não faz sentido a gente evoluir o o orquestrador para lidar com qualquer edição se a gente não pode editar tudo ainda. Então, a gente talvez pega um que a gente já consegue fazer. estressa ele em todos os cenários e mostra, né, o o que acontece como orquestrador lida com isso.

  
  

### **00:18:10**

  

**Ronaldo Dias:** Pressure

**Marcelo Rodrigues (Marcelinho):** É, eu acho que nós por

**Eduardo Maçan:** E nos e nos caminhos e nos casos identificados como caminho feliz,

**Ronaldo Dias:** T.

**Eduardo Maçan:** eventualmente a gente poderia aqui, eu tô viajando um pouquinho na maionese, tá? a gente poderia fazer um espécie de caos engineering, eh, fal assim, vamos fazer eh esse caminho feliz de novo, só que em algum momento aleatório dele, vamos ou no final, sei lá, vamos alterar uma coisa aleatória e aí assim ver como é que é a coisa se

**Ronaldo Dias:** É, eu acho que aqui o de endereço dá para dá para brincar,

**Eduardo Maçan:** ou

**Ronaldo Dias:** né? Se eu trocar o endereço em qualquer step da L application, que que acontece?

**Marcelo Rodrigues (Marcelinho):** Então,

**Eduardo Maçan:** entendeu?

**Marcelo Rodrigues (Marcelinho):** eh, só que a gente precisa tomar cuidado com o negócio,

**Ronaldo Dias:** É,

**Marcelo Rodrigues (Marcelinho):** tá? Que acontece.

**Ronaldo Dias:** ele escala exponencialmente.

**Marcelo Rodrigues (Marcelinho):** Não, não, não é nem isso. Eh, o orquestrador acho que é o menor dos problemas. Eu não tô nem preocupado com a complexidade ali. A minha complexidade que eu tô mais preocupado é como o sistema se comunica, porque o orquestrador ele não tá no vácuo.

  
  

### **00:19:04**

  

**Marcelo Rodrigues (Marcelinho):** Quem que vai dar o sinal é a lo application ou o asset. Como que a gente faz um canal da application, por exemplo, reconhecer que esse dado é importante e essa organização de sinais, ó, tudo isso aqui é o endereço. Ah, então qualquer coisa do endereço eu mando um sinal. Acho que é mais entender como que faz essa interface para injetar, porque o refluxo acho que é de boa. fluxo bateu no orquestrador,

**Ronaldo Dias:** Eh,

**Marcelo Rodrigues (Marcelinho):** a gente

**Ronaldo Dias:** mas Marcelinho,

**Marcelo Rodrigues (Marcelinho):** F.

**Ronaldo Dias:** acho que agora pensando eh em priorização, o que eu vejo, tá? Acho que até para dividir com você aqui, maçã, tá? Marcelinho, você tava no GT de sexta,

**Eduardo Maçan:** Otáv Так.

**Ronaldo Dias:** ou seja, tava Eh, a gente combinou de ter um um foi a mão refriv.

**Eduardo Maçan:** ou não? Não, porque sexta foram os reviews.

**Ronaldo Dias:** Isso. Então, só para te passar um resumo rápido aqui, tá? Eh, pessoal de A Factor tava comentando, pô, a gente tá com muitas descobertas e tudo mais, né? Eh, estamos rodando spike faz duas semanas, por enquanto que a gente já uma piou de tarefas, tem trabalho para um mês, né?

  
  

### **00:20:01**

  

**Ronaldo Dias:** E aí a ideia que a gente sugeriu aqui, talvez para encurtar caminho, foi criar um ponto focal nosso para se aproximar mais de de factory e fazer a coisa ganhar tração sem precisar ficar, ah, descobrimos um negócio, pergunta, a gente responde e fica nesse ping-pong, sabe? Então, a ideia era colocar alguém e a pessoa que a gente pensou em relação a isso foi o Marcelinho, tá? Então, o que que eu pensando aqui em alocação de trabalho talvez para Marcelinho? fazer esse apoio paraa I Factory, tá próximo lá. Acho que não precisa ser exclusivamente o Marcelinho, mas ser o primeiro ponto de contato ali de dúvidas e poder fazer a coisa tracionar, tá? Eh, e um outro tema, acho que isso não vai alocar 100% dele, né? O outro tema que poderia ser a bola da vez é justamente avançar nesse ponto que você falou aqui, Marcelinho, de da gente, sei lá, vamos pegar um use case que a gente consegue mapear com negócio. Acho que endereço pode ser um bom exemplo, tá? Todos os refluxos possíveis. o que precisa, o que mudar, o que precisa gerar refluxo ou não. Mudei o complemento, será que precisa? Não sei. Eh, talvez a gente aceite seguir do jeito que tá.

  
  

### **00:21:05**

  

**Ronaldo Dias:** Eh,

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Ronaldo Dias:** então, pegar todas essas definições e a gente já estruturar como que a gente faz o sistema responder a isso para evoluir nesse case específico no pressury

**Eduardo Maçan:** Tá,

**Ronaldo Dias:** test.

**Eduardo Maçan:** mas curiosidade, a gente tem essa nível de granularidade do tipo,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Eduardo Maçan:** se for só a mudança no número do apartamento?

**Ronaldo Dias:** Eh, dá para saber que mudou. Tem o DIF diversão, né?

**Eduardo Maçan:** É porque assim teria que porque eu não sei lá se eu meu eu escrevi assim meu endereço é rua, blá blá blá AP146 que é inclusive o número do meu apartamento, se eu mudei para apto 146, tipo,

**Ronaldo Dias:** Aí a gente não vai conseguir.

**Eduardo Maçan:** eu não mudei absolutamente nada,

**Ronaldo Dias:** Aí é sistêmico.

**Marcelo Rodrigues (Marcelinho):** Eh,

**Ronaldo Dias:** A gente vai entender que mudou e vai rodar refluxo,

**Eduardo Maçan:** entendeu?

**Ronaldo Dias:** tá? É isso aí. Não tem

**Eduardo Maçan:** É, é meio, é meio insano.

**Ronaldo Dias:** jeito.

**Eduardo Maçan:** Eu acho que assim, tudo bem, eu, eu, eu tenderia a entender o endereço como uma entidade única.

  
  

### **00:22:01**

  

**Marcelo Rodrigues (Marcelinho):** o qualquer coisa do endereço,

**Ronaldo Dias:** Pode ser. Simplificaria.

**Marcelo Rodrigues (Marcelinho):** né, que às vezes não tem nem relação,

**Ronaldo Dias:** Simplificaria.

**Marcelo Rodrigues (Marcelinho):** né,

**Ronaldo Dias:** É.

**Marcelo Rodrigues (Marcelinho):** pro produto.

**Eduardo Maçan:** É porque assim,

**Marcelo Rodrigues (Marcelinho):** Sim,

**Eduardo Maçan:** se se mudar para de AP146 para PTO 146 gerar um refluxo,

**Marcelo Rodrigues (Marcelinho):** é mais fácil.

**Eduardo Maçan:** pô, então quer dizer que eu deveria tratar o endereço inteiro, como qualquer coisa que mude ali eu deveria revalidar.

**Ronaldo Dias:** É,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Ronaldo Dias:** acho que o endereço é uma entidade mais fechadinha, talvez a gente vai ter outras que esse desafio aumenta, né? Tem entidades que são mais abertas,

**Marcelo Rodrigues (Marcelinho):** Eh,

**Ronaldo Dias:** aí a gente vai ter que talvez olhar mais o micro

**Eduardo Maçan:** Então, mas aí a gente aí talvez a gente tenha que ter eventos diferentes e testes

**Ronaldo Dias:** mesmo.

**Eduardo Maçan:** diferentes,

**Ronaldo Dias:** É.

**Eduardo Maçan:** mas eu acho que, por exemplo, o endereço, mudança de endereço poderia ser M. Porque porque tem tem nuances mesmo no endereço, né? Se eu mudar de endereço e mudar o

  
  

### **00:22:46**

  

**Marcelo Rodrigues (Marcelinho):** É, então é, e tipo,

**Ronaldo Dias:** A UEF muda um monte de

**Marcelo Rodrigues (Marcelinho):** será que o complemento impacta?

**Eduardo Maçan:** F.

**Marcelo Rodrigues (Marcelinho):** O complemento vai impactar?

**Ronaldo Dias:** coisa.

**Marcelo Rodrigues (Marcelinho):** Será? Será que tem variação por produto? É um ponto que a gente não discutiu, por isso que me preocupa mais, porque assim, a o ponto é qual como é o sinal que eu vou dar pro orquestrador, porque quem tem a responsabilidade do dado é a L application, né? As entidades, né? L application, asset person. Como é que essas entidades vão dar o sinal pro orquestrador? Opa, olha, teve alteração e eu reago. Acho que é só esse ponto. A gente resolvendo isso de lá de dentro do orquestrador, é resto é código. A gente passar esse

**Eduardo Maçan:** É porque aí é porque sei lá do

**Marcelo Rodrigues (Marcelinho):** virar.

**Eduardo Maçan:** do acho que teria

**Marcelo Rodrigues (Marcelinho):** A gente tem que ver muitos sinais,

  
  

### **00:23:28**

  

**Eduardo Maçan:** Vamos lá porque assim o sinal seria mudança de endereço.

**Marcelo Rodrigues (Marcelinho):** né?

**Eduardo Maçan:** Se mudou a UEF,

**Marcelo Rodrigues (Marcelinho):** Isso

**Eduardo Maçan:** não seria o trabalho de uma política?

**Marcelo Rodrigues (Marcelinho):** aqu é que depende do produto,

**Ronaldo Dias:** A gente vai,

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** é,

**Marcelo Rodrigues (Marcelinho):** A gente vai ter que jogar porque

**Ronaldo Dias:** a gente pode chamar de novo a política, né? Pensando em alto, né? Mas para simplificar, pensando em alto, a gente pode chamar de novo a política, mas o que muda, por exemplo, é, sei lá,

**Marcelo Rodrigues (Marcelinho):** esador.

**Ronaldo Dias:** em mudam as taxas de Detran quando você muda de um estado pro outro, né? Então você vai ver isenção e tudo mais. Talvez você vai ter que, se mudou o F, você vai ter que chamar de novo, eh, cálculo de de oferta, porque vai mudar um pouco ali os as custas dessa operação, né? Mas talvez a gente tem que rodar de qualquer jeito, porque mudou a garantia, pode ser que mudou o valor da garantia,

**Marcelo Rodrigues (Marcelinho):** Ah.

**Ronaldo Dias:** então talvez não seja um problema, sabe?

**Marcelo Rodrigues (Marcelinho):** Mas e mas varia por produto

**Eduardo Maçan:** Mas muda só o F,

  
  

### **00:24:16**

  

**Marcelo Rodrigues (Marcelinho):** também a UF.

**Eduardo Maçan:** mas aí mudou garantia também. Não,

**Marcelo Rodrigues (Marcelinho):** Mas se muda

**Eduardo Maçan:** você é que é que ele falou de garantia, eu me confundi

**Ronaldo Dias:** É que se você mudou é a UEF,

**Eduardo Maçan:** porque

**Ronaldo Dias:** é se você mudou a sua UF, né, que eu misturei com o da garantia porque tem endereço da garantia também, por isso que acho que eu misturei as blog, mas se eu mudei a minha UF,

**Marcelo Rodrigues (Marcelinho):** M.

**Ronaldo Dias:** pode dar o problema da UEF divergente do veículo. Aí se já um ponto.

**Eduardo Maçan:** Да.

**Ronaldo Dias:** Agora se eu mudar a UF do veículo, que a gente tava falando de asset, né? Então tem o endereço do asset, muda os custos de Detran. E aí isso por si só tem um efeito de eu só de transferir de Minas para São Paulo mudou os custos.

**Eduardo Maçan:** Então, mas aí uma mudança,

**Ronaldo Dias:** Ainda que o veículo seja o mesmo no asset,

**Eduardo Maçan:** mas isso chama mudança do asset.

**Ronaldo Dias:** o endereço do

**Marcelo Rodrigues (Marcelinho):** Isso é outra

**Eduardo Maçan:** Então assim, então assim para mim,

**Ronaldo Dias:** asset.

**Marcelo Rodrigues (Marcelinho):** entidade.

**Eduardo Maçan:** no meu ver, mudou o asset e aí assim teria que ver todas as políticas de novo do relativas

  
  

### **00:25:10**

  

**Ronaldo Dias:** Pode ser pode ser.

**Marcelo Rodrigues (Marcelinho):** Exato. É, eu imagino que seja assim mesmo, tipo uma para asset, uma para alguns dados de personizados. Não sei se a gente pega uma granularidade ali. E outra para Só que o complicado da da person, enfim, a a person tem a característica da sincronização na lap, mas beleza. Enfim, porque ela é global, ela ela é mais global, né?

**Ronaldo Dias:** A gente tem que ver se a nossa versão da LAP,

**Marcelo Rodrigues (Marcelinho):** Ela é chave única assim.

**Ronaldo Dias:** porque o asset é por operação,

**Eduardo Maçan:** Ja.

**Marcelo Rodrigues (Marcelinho):** É.

**Ronaldo Dias:** né?

**Marcelo Rodrigues (Marcelinho):** M.

**Ronaldo Dias:** M. Agora a Lap ela é geral,

**Marcelo Rodrigues (Marcelinho):** Isso, isso.

**Ronaldo Dias:** então eu tenho que ver se foi a minha versão da Lap que mudou, a minha versão de person que tá associada à minha Lap que mudou. Essa que é uma orquestração mais complexa aqui de de person.

**Marcelo Rodrigues (Marcelinho):** Sì.

**Eduardo Maçan:** Como é que

**Ronaldo Dias:** Então vamos lá, ó. Eu tenho eu tenho um cadastro na Creditas,

**Eduardo Maçan:** é?

**Ronaldo Dias:** tá? De person.

  
  

### **00:25:58**

  

**Ronaldo Dias:** O meu cadastro ele é global, tá? Eh, vamos dizer que eu entrei inicialmente em alto, então a minha person versão 1 tá associada à minha láp de alto. Se eu vier em home, eu vou criar uma lap, que é uma lap de home, e vou gerar uma versão nova de person. Vai criar uma V2 de person que pode ter mais dados ou menos dados que a versão de auto, tá?

**Eduardo Maçan:** E pode ser dados diferentes também

**Ronaldo Dias:** E dados diferentes, conflitantes,

**Eduardo Maçan:** daquel.

**Ronaldo Dias:** pode ter outra vida. Então, a lapid home ela ela faz referência à minha versão dois de person, só que a lápido, ela não passa a olhar pr pra latest que é a V2, ela segue olhando paraa V1 e tudo que ela faz é evolução dessa V1, tá? Ela sempre parte do baseline.

**Marcelo Rodrigues (Marcelinho):** Ela mata a V2, a

**Ronaldo Dias:** Se eu mudar um dado, eu tô mudando o dado da V1,

**Marcelo Rodrigues (Marcelinho):** V3.

**Ronaldo Dias:** gerando uma V3 que é baseada nessa nesse nessa linha do dessa raiz que veio da V1 e ela ignora V2 completamente.

**Eduardo Maçan:** Так.

**Ronaldo Dias:** É meio complexo de explicar. Talvez desenhando fica mais

**Marcelo Rodrigues (Marcelinho):** Eh,

**Eduardo Maçan:** Entendi.

  
  

### **00:26:58**

  

**Eduardo Maçan:** Mas eh vamos usando exemplos de timeline,

**Ronaldo Dias:** fácil.

**Eduardo Maçan:** de linha do de multiverso aqui, tipo,

**Ronaldo Dias:** Isso,

**Eduardo Maçan:** eu abri um universo novo em que eu moro no moro no no Rio de Janeiro e e assim para todos os efeitos,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Ronaldo Dias:** isso.

**Marcelo Rodrigues (Marcelinho):** Sì.

**Eduardo Maçan:** Rome tá vivendo nesse nessa minha versão do multiverso aqui.

**Ronaldo Dias:** Exato. E para Rome você, para Rome tudo que evoluí da sua persão de Rome você é carioca. Para alto, você é paulista. Tá? E pode modificar n coisas ali, vai evoluindo você com

**Eduardo Maçan:** E e eu e eu eventualmente posso chegar em Olha só que loucura.

**Ronaldo Dias:** Paulista.

**Eduardo Maçan:** Me corrigir se tiver errado. Eu posso marcinho Rio porque sabe onde eu vou chegar. Eu eu tô eu sou carioca em home. Eu sou paulista e eu criei um branch aqui da minha vida em Persona. Aí em algum momento aqui eu resolvi dizer para autos que eu sou carioca

**Ronaldo Dias:** Isso.

**Eduardo Maçan:** também.

**Marcelo Rodrigues (Marcelinho):** Ja. É. Ah, não,

  
  

### **00:27:53**

  

**Ronaldo Dias:** Aí pode ser que elas fiquem iguais,

**Marcelo Rodrigues (Marcelinho):** mas é

**Ronaldo Dias:** mas ainda assim a gente versiona o controle de versão é para é para aquela lap.

**Eduardo Maçan:** Mas então,

**Marcelo Rodrigues (Marcelinho):** independente.

**Eduardo Maçan:** mas

**Ronaldo Dias:** A gente volta, pode ficar igual,

**Eduardo Maçan:** mas

**Ronaldo Dias:** mas vai surgir uma V5 que você é igual nos dois e aí a gente usa essa V5 em alta.

**Eduardo Maçan:** então a gente faz a reconciliação quando quando eu tenho duas versões coisas.

**Ronaldo Dias:** Não, não, não, não reconcilia ainda que elas são

**Eduardo Maçan:** Não,

**Marcelo Rodrigues (Marcelinho):** Eh

**Eduardo Maçan:** então V continua existindo a a V5 e a sei lá,

**Ronaldo Dias:** iguais.

**Eduardo Maçan:** V2 que ficou igual, elas passaram a ter os mesmos dados, mas para todos os efeitos são duas versões diferentes. Personal,

**Ronaldo Dias:** Isso até onde eu

**Marcelo Rodrigues (Marcelinho):** então aí é que eu tenho dúvida. Eu eu tô achando que não,

**Ronaldo Dias:** sei.

**Marcelo Rodrigues (Marcelinho):** Ronaldo.

**Eduardo Maçan:** porque assim,

**Marcelo Rodrigues (Marcelinho):** Acho que é bem um ponto que o Mar falou

**Eduardo Maçan:** a gente a gente checa em algum momento e reconcilia.

**Ronaldo Dias:** Por que a gente não checa para juntar?

  
  

### **00:28:40**

  

**Marcelo Rodrigues (Marcelinho):** não,

**Ronaldo Dias:** M.

**Marcelo Rodrigues (Marcelinho):** mas a quando tem os dados lá, se você faz um pet vazio, ele não incrementa o número porque ele usa o invers por baixo do pano. É o próprio framework que reconhece isso.

**Eduardo Maçan:** E

**Marcelo Rodrigues (Marcelinho):** Agora eu não lembro se em person exatamente tá,

**Eduardo Maçan:** aí

**Ronaldo Dias:** Ah.

**Marcelo Rodrigues (Marcelinho):** mas por exemplo alum application a gente sabe que se você mandar a mesma coisa, ele não incrementa o número. Ele fala: "Ó, teu número continua igual".

**Eduardo Maçan:** tira uma, tira uma, tira essa dúvida porque assim, se eh porque aí o que aconteceria se eu tô em a versão,

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Eduardo Maçan:** eu sou a versão dois em em que eu sou carioca lá em home. Eu sou eu tô na versão cinco que eu sou paulista em autos. Eu alterei, eu devia ter usado os outros números, mas tudo bem. Eu alterei ali o o meu o meu endereço e agora eu sou carioca em autos também. Em autos isso geraria uma versão seis. Ou eu atualizo pra versão seis em home ou eu dou,

**Marcelo Rodrigues (Marcelinho):** Isso.

  
  

### **00:29:36**

  

**Eduardo Maçan:** sei lá, um bump dos dois para uma versão sete que concilia tudo.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Eduardo Maçan:** M.

**Marcelo Rodrigues (Marcelinho):** Mas é que a ideia é que eu tenho ponteiros separados. A isso que é muito doido, né? A brente é única. A minha brente de alterações é única. Cada alteração que você vai fazendo pet, ele vai sempre na mesma brint. 1 2 3 4 5. Só que o ponteiro dos produtos é separado. Ele tá em cada lápis de cada produto. Então uma mexida que você faz aqui, você faz nesse. Toda vez que você vai alterar, você primeiro lê, pega esses dados, altera em memória e depois bota ele e não pete.

**Ronaldo Dias:** devolve tudo.

**Marcelo Rodrigues (Marcelinho):** Você faz um post, um put, sobrescreve tudo. Então ele empilha sobrescrevendo sempre. Eventualmente pode ser que os ponteiros, se a gente tem esse comportamento do inverso, realmente, eventualmente o ponteiro vai apontar igual, porque você falou lá, não alterou nada, mas conversão aqui é número três, as duas estão apontando para três, beleza?

  
  

### **00:30:29**

  

**Marcelo Rodrigues (Marcelinho):** Só que se você fizer alguma alteração aqui, eu vou fazer essa leitura, vou fazer um put aqui e vou ficar com a versão quatro. Então já vou ter o descasamento do ponteiro de novo, versão quatro. Ah, se eu fiz essa alteração aqui igualzinho lá, aí beleza, ele vai só bater lá no número, ele vai, ele vai fazer o delta, ele vai ficar igual.

**Eduardo Maçan:** Isso só vai acontecer se eu fizer a mesma alteração.

**Marcelo Rodrigues (Marcelinho):** Isso. Exato. Igual.

**Eduardo Maçan:** nos dois.

**Ronaldo Dias:** Os

**Eduardo Maçan:** Mas se eu for seguir,

**Ronaldo Dias:** dois.

**Marcelo Rodrigues (Marcelinho):** Exatamente.

**Eduardo Maçan:** se digamos que eu não alterei só o meu endereço, eu alterei duas coisas,

**Marcelo Rodrigues (Marcelinho):** Ah, sim.

**Ronaldo Dias:** Ah,

**Marcelo Rodrigues (Marcelinho):** Não, aí já foi. É,

**Ronaldo Dias:** ele vai gerar uma nova.

**Marcelo Rodrigues (Marcelinho):** aí já gera uma nova.

**Eduardo Maçan:** entendeu?

**Marcelo Rodrigues (Marcelinho):** Sim.

**Eduardo Maçan:** Eu alterei duas coisas e eu vou eu vou fazer com que eu eu tenho os mesmos dados, mas usando dois caminhos diferentes, sabe?

  
  

### **00:31:11**

  

**Eduardo Maçan:** Tipo, eu altero primeiro um, depois o outro.

**Marcelo Rodrigues (Marcelinho):** Вот.

**Eduardo Maçan:** Eu, tipo, eu altero primeiro a informação A na versão 1, 2 e a informação B na versão 5. Aí depois eu altero a informação B na versão 2 e a E na versão 5, sabe? Tipo, é,

**Ronaldo Dias:** Ne.

**Eduardo Maçan:** é meio estranho. Eu não acho que a gente, eu não acho que a gente esteja lidando com o, uma reconciliação em algum momento pra última versão conhecida de

**Marcelo Rodrigues (Marcelinho):** Não,

**Ronaldo Dias:** Não,

**Marcelo Rodrigues (Marcelinho):** não, não, mas é não é nem objetivo assim por enquanto.

**Eduardo Maçan:** Person.

**Ronaldo Dias:** não.

**Marcelo Rodrigues (Marcelinho):** Eu acho que tipo, eh, não tem como. É que o que a gente tem lá é tem aquela questão de de conhecimento dos dados, né, de segurança dos dados, né? Eh, é person que tem isso. Agora, deixa eu lembrar.

**Ronaldo Dias:** Person de person.

**Marcelo Rodrigues (Marcelinho):** Acho que é person.

**Ronaldo Dias:** É que é que agora a versionamento é diferente,

**Marcelo Rodrigues (Marcelinho):** Isso

**Ronaldo Dias:** tá? A gente tá falando versionamento da do do dado daquela pessoa que é versionamento de API mesmo.

  
  

### **00:32:04**

  

**Marcelo Rodrigues (Marcelinho):** é isso.

**Eduardo Maçan:** Tá, mas agora vamos lá. Eu tô com a Eu eu eu tô com essas duas divergências. O meu,

**Marcelo Rodrigues (Marcelinho):** Tudo

**Eduardo Maçan:** a minha lápide de home morreu. Agora eu só tenho a lápid de alta. Aliás, eu vou criar uma nova, uma nova lap de em home. Anos depois, eu vou reaproveitar esse dado de Person. Vou pedir tudo de

**Ronaldo Dias:** Não, tudo de novo.

**Marcelo Rodrigues (Marcelinho):** hoje pede tudo de novo, mas existiria a possibilidade de você aproveitar se você quiser,

**Ronaldo Dias:** Так.

**Eduardo Maçan:** novo.

**Marcelo Rodrigues (Marcelinho):** porque aí o que o Renaldo falou, o Ronaldo falou, a gente tem outra questão de versionamento, não confunda com esse daí. tem um versionamento de API, a gente tem V1, V2 hoje. A V2 ela é são os dados que a gente tem mais eh tipo foi autenticada, a a pessoa alterou de forma autenticada, a gente sabe que realmente é ela, tem mais segurança que foi ela que deu esses dados, não o fraudador. Por isso que a gente tem essa diferença.

  
  

### **00:33:04**

  

**Marcelo Rodrigues (Marcelinho):** V1, ela não tem essa validação. Então, qualquer pessoa que chegou lá, ó, eu botei o CPF de um amigo meu, eu tô alterando. Eu não posso confiar nesses dados porque eu posso estar passando por outra pessoa. Eu não tenho essa validação. A V2 já não,

**Eduardo Maçan:** Aqui, aqui a gente só tá usando

**Marcelo Rodrigues (Marcelinho):** você já tem uma segurança maior. Então aqui a gente usa V1 no início porque a gente nasce com ela ali, a gente não tem, é, parece que a garantia é só quando chega até o OTP, então a gente roda todo aquele processo, roda PQ e tal, até chegar no ATP. Chegou no ATP,

**Ronaldo Dias:** T,

**Marcelo Rodrigues (Marcelinho):** aí sim a gente evoluiu para dois.

**Ronaldo Dias:** a gente tem certeza que ele é ele mesmo.

**Marcelo Rodrigues (Marcelinho):** Isso,

**Ronaldo Dias:** E aí a gente passa os AV2.

**Marcelo Rodrigues (Marcelinho):** porque isso conflita com a experiência que você tem do cliente na tela. Ah, colocar o o TP no início vai dar muito drop, entendeu? Gera esse conflito.

  
  

### **00:33:50**

  

**Marcelo Rodrigues (Marcelinho):** Então, a gente também não podia já nascer com V2. Assim, é uma discussão muito complexa. Por causa desse nível de complexidade, acaba impactando outras coisas. Por isso que a gente fala que algumas coisas são mais complicadas da gente alterar, né? que tem essas nuances aí

**Eduardo Maçan:** Não. Beleza.

**Marcelo Rodrigues (Marcelinho):** técnicas.

**Eduardo Maçan:** Bom, Persons pelo jeito, vai ser o lugar mais legal aqui pra gente

**Marcelo Rodrigues (Marcelinho):** Vai ser o pressure test do pressure

**Eduardo Maçan:** resolver, tá?

**Marcelo Rodrigues (Marcelinho):** test.

**Eduardo Maçan:** Eh, vocês acham que dá para Eu vou devolver então que a gente já tá completo aqui no refluxo de decisões assistidas. Só a gente ainda precisa de de implementar outras decisões existidas para incluir aqui ou já é genérico o suficiente para dizer

**Marcelo Rodrigues (Marcelinho):** Precisamos incluir porque assim, toda vez que eu entrego uma um cenário novo, na verdade a estrutura ela tá pronta,

**Eduardo Maçan:** que

**Marcelo Rodrigues (Marcelinho):** tá? Yeah. Assim, o básico ali da a gente tem a parte estrutural e tem a parte dos testes, os cenários, né?

  
  

### **00:34:46**

  

**Marcelo Rodrigues (Marcelinho):** Os cenários são hard também, a parte do hardness, tudo tá tudo perfeito lá, já tá funcionando e reaproveitável. Agora, a parte do teste, a gente precisa criar mais cenários para cobrir os novas novas funcionalidades que vierem. Então é bem mais fácil isso.

**Ronaldo Dias:** É porque você tem que falar qual o que que acontece quando algo modifica, né? Então para passar para ele tem uma tem uma escrita de código aqui,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Eduardo Maçan:** Tá?

**Ronaldo Dias:** tá?

**Eduardo Maçan:** Então assim,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Eduardo Maçan:** para cada a gente já tá pronto, só que a gente não tem todos os cenários implementados porque a gente ainda precisa desenvolver alguma funcionalidade e depois implementar os cenários à medida que essa funcionalidade vai sendo desenvolvida

**Ronaldo Dias:** Eh,

**Eduardo Maçan:** ou usar inverter

**Marcelo Rodrigues (Marcelinho):** ou até daria, né?

**Eduardo Maçan:** CDD.

**Marcelo Rodrigues (Marcelinho):** É. Ou daria. Exato. Já coloca agora. Ele vai ficar falhando lá. Eh, ele nem vai ter, né, esse negócio e aí ele fica quebrando aqui para fazer também dessa forma.

  
  

### **00:35:34**

  

**Marcelo Rodrigues (Marcelinho):** Eu não tinha pensado nesse ponto.

**Eduardo Maçan:** Eh

**Ronaldo Dias:** e acho que eu vejo,

**Marcelo Rodrigues (Marcelinho):** É

**Ronaldo Dias:** eu vejo aqui, mostra,

**Marcelo Rodrigues (Marcelinho):** que

**Ronaldo Dias:** talvez vez eh a evolução do do pressure test por decisões assistidas, ela vai ser conforme a gente adiciona uma decisão assistida nova. Então é parte do escopo de adicionar uma decisão assistida é corrigir os testes.

**Marcelo Rodrigues (Marcelinho):** isso

**Ronaldo Dias:** Esse é basicamente um teste da aplicação, só não é um teste de unidade. Então é, a gente adicionou um novo, a gente tem teste agora pro que tá desenvolvido. Adicionamos um novo, parte do ciclo de desenvolvimento de adicionar um novo vai ser adicionar teste para ele aqui, tá?

**Eduardo Maçan:** Eu diria Vamos adicionar o teste antes de de fazer a funcionalidade.

**Ronaldo Dias:** Boa. Tá melhor o

**Eduardo Maçan:** E aí vamos usar essa essa definição,

**Marcelo Rodrigues (Marcelinho):** Не.

**Ronaldo Dias:** TD.

**Eduardo Maçan:** tá? A gente vai fazer uma nova funcionalidade, a gente adiciona o teste no e aí a gente já vai antecipando esses cenários com na hora de que a gente tiver que pensar para implementar o teste, a gente esse tipo de coisa já vai aparecer.

**Marcelo Rodrigues (Marcelinho):** Sim, é verdade.

  
  

### **00:36:30**

  

**Eduardo Maçan:** E aí, e no caso da da dos refluxos de alterações de dados,

**Marcelo Rodrigues (Marcelinho):** pensando.

**Eduardo Maçan:** vamos tentar vamos tentar fazer essa em grandes blocos. Teve uma alteração de person, eh, ele vai ser capaz de de capturar e tal, tá tende alteração de pers. Não, tudo bem. Eh, vamos vamos deixar a granularidade para depois.

**Marcelo Rodrigues (Marcelinho):** Угу.

**Eduardo Maçan:** Eh, o que acontece se a pessoa se mudar o o endereço?

**Marcelo Rodrigues (Marcelinho):** Угу.

**Eduardo Maçan:** A gente vai ser capaz e a gente vai mostrar que o que o que o orquestrador vai ser capaz de detectar essa mudança de endereço e redirecionar para um step anterior, que seria rodar políticas e pegar o endereço novo, sabe? É, vamos tentar começar com uma granularidade maior, mas para demonstrar que na eh eh na na visão geral a gente atende esses cenários.

**Marcelo Rodrigues (Marcelinho):** Sim,

**Ronaldo Dias:** Boa

**Marcelo Rodrigues (Marcelinho):** é uma boa. É, o endereço já é uma também uma particularidade,

**Ronaldo Dias:** No.

**Marcelo Rodrigues (Marcelinho):** né? A LAP, um dos itens da Lap é o endereço, né? A gente trata já com essa particularidade conhecida, né?

  
  

### **00:37:43**

  

**Eduardo Maçan:** Que outros itens que a gente tem na lápo, a garantia, a

**Marcelo Rodrigues (Marcelinho):** Lá tem tudo,

**Ronaldo Dias:** dado de proposta tem ela,

**Marcelo Rodrigues (Marcelinho):** dá de tem muita,

**Ronaldo Dias:** ela trai alguns dados materializados nela ali.

**Eduardo Maçan:** o

**Marcelo Rodrigues (Marcelinho):** é tudo que da operação, tudo relacionado à operação, até os dados, por exemplo, de consulta de birô.

**Eduardo Maçan:** tá, mas aí, tipo, se um dado de consulta de birôno vai ser uma coisa e aí aí tem dois propósitos ali, um que que é a o armazenamento de para reaproveitamento de informações ao longo do

**Marcelo Rodrigues (Marcelinho):** Eh,

**Eduardo Maçan:** processo e o outro é armazenamento e o outro é a máquina de estados, pelo que eu entendi.

**Marcelo Rodrigues (Marcelinho):** Alô,

**Eduardo Maçan:** É porque assim a a máquina de estados tem coisas,

**Marcelo Rodrigues (Marcelinho):** application.

**Eduardo Maçan:** alterações, tem sinais que influenciam nessa máquina de estados para onde que ela vai depois.

**Marcelo Rodrigues (Marcelinho):** Ah, sim.

**Eduardo Maçan:** E o o então existem dois tipos de informação que estão atrelados a ela, algumas que t um potencial de mudar a máquina de estado e outros que são, sei lá, resultados de passos anteriores que estão sendo a proposta. Eh, a proposta é uma coisa que é da gente pro cliente final.

  
  

### **00:38:50**

  

**Eduardo Maçan:** Eh, ela muda, ela ela poderia mudar no meio do caminho em que cenários, por exemplo,

**Marcelo Rodrigues (Marcelinho):** อ proposta, o que que ela pode mudar se,

**Eduardo Maçan:** uma vez que ela

**Marcelo Rodrigues (Marcelinho):** por exemplo, é é só se mais se o cliente mudar, né? Porque a nossa esteira ela já prevê algumas coisas, né? Ela já roda umas validações, ela já dá proposta, por exemplo, já sabendo lá, a gente não tem nenhuma, a gente não dá proposta enquanto a gente não tem certeza. A gente roda a análise de crédito inteira com todas as consultas de birô, então a gente já tem certeza. Então a gente não tem essas dúvidas,

**Ronaldo Dias:** Eh, isso para alto,

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** para home acontece, tá? O valor da garantia é é incerto no começo do do funil até a gente passar pela pelo pela etapa de

**Marcelo Rodrigues (Marcelinho):** acontece.

**Ronaldo Dias:** vistoria,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Ronaldo Dias:** porque é difícil de precificar, né?

**Marcelo Rodrigues (Marcelinho):** entendi.

**Ronaldo Dias:** Você você estima no começo ou o uso que o usuário informou,

**Marcelo Rodrigues (Marcelinho):** Não tem

**Ronaldo Dias:** então você começa com a proposta inicial e aí você conforme vai avançando na esteira e tem certeza

  
  

### **00:39:39**

  

**Marcelo Rodrigues (Marcelinho):** fip.

**Ronaldo Dias:** de algumas informações, você recalibra isso, né? Então lá pode acontecer. Eh, gente, acho que só para mostrar só rapidinho,

**Eduardo Maçan:** Bomba

**Ronaldo Dias:** eu e o Marcelinho temos reunião uma hora com o pessoal da Efector sobre a gente conversacional.

**Eduardo Maçan:** vai lá, vai lá.

**Ronaldo Dias:** Podemos fechar no escopo da gente focar? Minha sugestão é asset. A gente faz essa estratégia, vamos botar o qualquer coisa que mudou no asset, a gente tga um refluxo como se tivesse trocado a garantia toda pra gente já estressar esse cenário. Depois a gente evolui para algo mais micro.

**Eduardo Maçan:** Tá bom.

**Ronaldo Dias:** Pode ser pra gente ter um um start aqui.

**Eduardo Maçan:** E aí?

**Ronaldo Dias:** Aí a gente refina e consegue passar uma estimativa melhor de quanto que a gente implementa também para mapear aqui no controle, tá,

**Eduardo Maçan:** Beleza?

**Ronaldo Dias:** maçã?

**Eduardo Maçan:** E aí depois se sobrar esse tempo eu uso o endereço que parece ser mais simples.

**Ronaldo Dias:** Talvez também. Aí, Mar, você viu que a te complicou demais ou gerou muito fusu na esteira quando a gente mapear o cenário?

**Marcelo Rodrigues (Marcelinho):** Так.

**Ronaldo Dias:** endereço talvez seja mais controlado.

  
  

### **00:40:43**

  

**Eduardo Maçan:** Tá? Então depois vocês me passam então uma para eu dar uma atualização lá. Eh, amanhã eu posso dar pro Ricardo só um e essas atualizações aqui que a gente já o o fluxo linear já tá pronto e já pegou esse problema em Prod. A gente também já tá pronto com os refluxos, decisões assistidas paraas decisões assistidas que a gente tem. E aí a gente tá agora refinando isso daqui e vamos e vamos e

**Ronaldo Dias:** Boa.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Eduardo Maçan:** estamos avaliando se eh assets como primeira opção,

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Eduardo Maçan:** tipo que se uma mudar tiver alguma mudança na garantia, o que acontece?

**Marcelo Rodrigues (Marcelinho):** Eu acho que o AT vai ser mais simples, tal,

**Eduardo Maçan:** Beleza?

**Marcelo Rodrigues (Marcelinho):** eu imagino. Vamos ver. Mas a gente testa.

**Eduardo Maçan:** Porque provavelmente tem uma eh não tem esses detalhes como a gente tava falando de um UF diferente,

**Ronaldo Dias:** О.

**Eduardo Maçan:** tal, mas beleza. Eh, vocês sigam pelo asset e me digam depois.

**Marcelo Rodrigues (Marcelinho):** E eu vou também estudar uma abordagem BDD de bevor driven para ver se a gente consegue colocar isso no pressure test para facilitar,

  
  

### **00:41:45**

  

**Ronaldo Dias:** ficar mais friendly,

**Eduardo Maçan:** É porque a gente tem a gente tem que reportar isso e mostrar isso para pessoas de negócio.

**Marcelo Rodrigues (Marcelinho):** né,

**Ronaldo Dias:** né?

**Eduardo Maçan:** Então tem que ser uma coisa mais alto nível mesmo.

**Marcelo Rodrigues (Marcelinho):** isso é que o BDD na verdade até input, até facilita pro desenvolvedor,

**Eduardo Maçan:** Sim, sim,

**Marcelo Rodrigues (Marcelinho):** né?

**Eduardo Maçan:** sim.

**Marcelo Rodrigues (Marcelinho):** E aí também depois a gente coloca acho que as duas pontas, né? a entrada e depois a saída no relatório de que que funcionou, o que

**Eduardo Maçan:** É porque quando eu brinquei com BDD era lá 10 anos atrás,

**Marcelo Rodrigues (Marcelinho):** quebrou.

**Eduardo Maçan:** era com tipo definição em rails lá do do da listinha de coisas atender e aí o o framer que o com o Cber e a vida toda

**Ronaldo Dias:** Ô maçã,

**Eduardo Maçan:** passar

**Ronaldo Dias:** você me deu uma saudade dos meus tempos de QA, hein? Pior que eu usei bastante também com cover,

**Eduardo Maçan:** BDD.

**Ronaldo Dias:** com BDD ali no rub.

**Eduardo Maçan:** Valeu, gente. Vamos lá.

**Ronaldo Dias:** Valeu, pessoal.

**Marcelo Rodrigues (Marcelinho):** Fechou.

**Ronaldo Dias:** Falou.

**Marcelo Rodrigues (Marcelinho):** Valeu, pessoal. Paris.

  
  

### **A transcrição foi encerrada após 00:42:40**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr