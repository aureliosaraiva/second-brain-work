# **ð Observações**  

 nov. 12, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Luiz Morais](mailto:luiz.morais@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjExMTJUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?usp=drive_web&tab=t.np9oeortna7r) 

  
  

### **Resumo**

Reunião abordou planejamento de front-end com priorização de crédito e alinhamento de fluxos de UF.  
  
**Planejamento e Priorização de Iniciativas**  
Planejamento do front-end focou em microentregas e priorização da conversão de crédito. Demandas do garantidor ficaram em espera.  
  
**Bloqueios e Configurações no DES**  
Tarefa de residência foi pausada devido a bloqueios na política e necessidade de identificar participantes. Política de garantidor foi cadastrada no DES.  
  
**Riscos da UF Divergente**  
Debate sobre UF divergente revelou conflitos entre formalização e comercial. Equipe decidiu realizar reunião conjunta para validar regras de precificação.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Definição do fluxo de UF divergente** A decisão sobre o tratamento correto da UF divergente e o modelo de recálculo foi adiada para um alinhamento conjunto com as áreas de formalização e comercial.

  

## **Alinhada**

  - **Escopo inicial de telefone e e-mail** A equipe alinhou realizar a primeira entrega apenas com telefone e e-mail, sem refluxo ou alterações no orquestrador.
  - **Pausa temporária na tarefa do garantidor** Ficou acordado colocar a tarefa do garantidor em espera para dar ênfase às iniciativas de edição de dados.
  - **Adiamento da edição de data de nascimento** A equipe decidiu não mexer na data de nascimento agora, deixando-a como a terceira etapa do projeto.

  
  

### **Próximas etapas**

  - \[Vinicius Rodrigues\] Verificar cadastro política: Validar com o Vila se é possível realizar o cadastro da mesma política duas vezes para o mesmo produto.
  - \[Tatiana Nogueira\] Agendar alinhamento formalização: Marcar uma reunião com as equipes de formalização e comercial para discutir a divergência nas unidades federativas.
  - \[O grupo\] Validar funcionalidade UEF: Testar casos adicionais da funcionalidade de unidade federativa divergente para garantir o funcionamento correto do recálculo.
  - \[O grupo\] Alinhar com CJ Tools: Conversar com a equipe de CJ Tools para garantir que as opções na tela sejam habilitadas apenas quando estiverem totalmente funcionais.
  - \[Luiz Morais\] Submeter ajustes review: Enviar para revisão os ajustes da tarefa de reaproveitamento de biometria e as correções baseadas nos novos entendimentos do projeto.
  - \[O grupo\] Verificar regra UF: Consultar a equipe de formalização para compreender a obrigatoriedade da unidade federativa coincidente.
  - \[Naionara Ramos De Maceda\] Alinhar regra UF: Realizar um alinhamento com a equipe para compreender a regra de divergência de unidade federativa.

  
  

### **Detalhes**

**Planejamento de Edições do Front-end e Microentregas**: Marcelo Rodrigues (Marcelinho) apresentou o andamento da planilha de edições, indicando que a entrega inicial do front-end pode ser feita sem refluxo ou alteração no orquestrador. A princípio, os ajustes envolverão apenas telefone e e-mail como microentregas, exigindo apenas o tempo de ajuste do PR e testes. Outros pontos, como nome completo, foram deixados para formalização, pois atualmente são preenchidos pelo enfocar ([00:00:45](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.9iktji6m096i)).

-----

**Priorização de Iniciativas de Conversão de Crédito**: Tatiana Nogueira orientou focar nas iniciativas que melhoram a conversão de crédito, colocando as demandas do garantidor em segundo plano ou em regime de espera (\*on hold\*). Vinicius Rodrigues mencionou o alinhamento para reduzir o número de pessoas atuando em edições, mantendo apenas uma pessoa na vertente de backend (no orquestrador) e outra no frontend ([00:01:40](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.tner1z9g3u6w)). Marcelo Rodrigues (Marcelinho) e Tatiana Nogueira discutiram a divisão de duplas para dados pessoais, enquanto a edição da data de nascimento foi movida para a terceira etapa por impactar a análise de crédito ([00:02:27](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.do2tu0ytfwk)).

-----

**Gargalos do Sistema e Status de Revisões**: Vinicius Rodrigues e Tatiana Nogueira apontaram que os principais gargalos do momento são o licenciamento de UF (que exige recálculo e refluxo) e a edição de dados ([00:03:08](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.8o2rnec77q3e)). Mariana Munari enviou tarefas de revisão uma a uma, relatando ajustes em PRs relacionados à pessoa (ligada a LAAP) e upload, além de trabalhar em paralelo na mensagem do garantidor. Marcelo Rodrigues (Marcelinho) informou que concluiu o teste de pressão após superar conflitos de \*merge\* ([00:04:03](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.5rbczw65877t)).

-----

**Bloqueios na Política de Residência e Configurações no DES**: Vinicius Rodrigues relatou que colocou a tarefa de residência em regime de espera (\*on hold\*) devido a dois bloqueios principais trazidos por Ronaldo: a política de residência atual trata apenas o solicitante e não está preparada para outros participantes, além da necessidade de identificar qual participante executou a política quando houver reaproveitamento. Vinicius Rodrigues também informou que cadastrou a política de garantidor no DES, com PR pronto para testes, e enviou um PR para adicionar o \*mock\* no ARMOC para simular cenários de aprovação e rejeição ([00:05:15](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.tnk4rusnkj5)).

-----

**Alternativas para Cadastro da Política no DES**: Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) discutiram se devem duplicar a política ou cadastrar a mesma no DES para múltiplos participantes. Vinicius Rodrigues comprometeu-se a verificar com Vila se é possível cadastrar a mesma política duas vezes para o mesmo produto como uma alternativa mais barata, acreditando ser viável ([00:06:56](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.8my8ybdqlwcz)).

-----

**Atualizações de Tarefas de Edição e Biometria**: Luiz Morais compartilhou atualizações de tarefas, informando o envio para a dona da tarefa 1419 de edição de e-mail e telefone do titular, conclusão do step de biometria do garantidor com recebimento do evento do Trust (tarefa 1434), e envio para produção da rota que gera o link da biometria do garantidor no BFF. Luiz Morais também mencionou estar testando a tarefa 1407 de reaproveitar a biometria pendente do garantidor com checagem de pessoa e validade, além de assistir ao vídeo de Marcelo Rodrigues (Marcelinho) para alinhar-se à nova quebra de entregas ([00:07:53](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.rh3ksgash70w)).

-----

**Contextualização da UF Divergente e Fluxo Comercial**: Marcelo Rodrigues (Marcelinho) apontou confusão gerada pela ativação de opções na tela de CJ Tools, o que levou à discussão sobre o fluxo de UF divergente com a participação de Naionara Ramos De Maceda ([00:09:35](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.81fwekcezlnn)). Vinicius Rodrigues explicou que a aba de garantia foi criada para alterar a UF quando há divergência entre o emplacamento do veículo e a residência capturada na política de contrato, sendo que o consultor comercial oferece alternativas ao cliente (transferir o veículo ou assumir o risco da UF da residência) ([00:11:14](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.g310ehvmtbtn)).

-----

**Conflitos na Atualização e Recálculo da UF de Emplacamento**: Vinicius Rodrigues e Naionara Ramos De Maceda debateram um problema técnico e operacional: a equipe de formalização precisa da UF de emplacamento original (para o CET e baixa do gravame) e, ao mesmo tempo, precisa que o sistema recalcule com base na UF informada pelo comercial. Atualizar diretamente a UF de emplacamento corrompe a análise de formalização porque a UF original do veículo não mudou, gerando um conflito onde o veículo possui duas UFs distintas no sistema ([00:13:54](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.do4h6qxezduu)) ([00:17:05](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.gz8wt2zhwo5h)).

-----

**Debates sobre a Lógica de Recálculo e Precificação com Base na UF**: Tatiana Nogueira, Vinicius Rodrigues e Luiz Morais discutiram se o recálculo deveria ocorrer na tarefa comercial ou na formalização ([00:16:00](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.a09nhzx9wy8p)). Vinicius Rodrigues explicou que a precificação via \*proposal\* utiliza a UF do veículo para consultar a tabela de taxas do Detran, alertando que usar uma UF incorreta pode gerar prejuízos para a empresa (se cobrar a menos do que o Detran cobra) ou para o cliente (se cobrar a mais) ([00:18:19](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.7murx4ihpnw)).

-----

**Riscos de Negócio e Necessidade de Alinhamento entre Áreas**: Marcelo Rodrigues (Marcelinho), Vinicius Rodrigues e Luiz Morais debateram os riscos financeiros e operacionais de cobrar taxas do Detran baseadas na residência em vez da UF real de emplacamento, considerando que o gravame e a baixa exigem a UF original ([00:29:38](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.691pjsmmnsg)). A equipe concluiu que há desalinhamento na comunicação entre áreas e decidiu marcar uma reunião conjunta envolvendo formalização, comercial e desenvolvimento para validar a regra da UF divergente e definir o comportamento correto do sistema de precificação ([00:25:58](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.q6xsutudlb4h)) ([00:31:21](https://docs.google.com/document/d/1AeNZEiacpqA1U6jycdqamxqfHFwYaSujN-Yf1F_tC78/edit?ouid=108913238464406425154#heading=h.qnnjnnpu7zsi)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=kN3zyg5btWTBMiy8oUCqDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 12, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:00**

  

**Tatiana Nogueira:** Para mim é muito importante você lembrar de gravar para eu ter pro clô de usar aqui. Eh, ontem eu não consegui participar da edição, daí eu vi que deu certo, mas vocês vão quebrar a entrega da edição, se você quiser me dando um update.

**Marcelo Rodrigues (Marcelinho):** Ah, boa. Vamos falar. Eh, então, eu dei uma bagunçadinha lá na planilha até. Deixa eu compartilhar aqui,

**Tatiana Nogueira:** Uhum.

**Marcelo Rodrigues (Marcelinho):** ó. Mas basicamente o que que a gente entendeu lá? Eles têm o que eles precisam lá. Na real, não é nem questão relacionado a refluxo, é bem no início da esteira essa edição.

**Tatiana Nogueira:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Então a gente pode entregar o front sem refluxo ainda, sem alteração no orquestrador.

**Tatiana Nogueira:** Boa.

**Marcelo Rodrigues (Marcelinho):** E aí acho que vai ser muito rápido.

**Tatiana Nogueira:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Aí eu tava até falando com o Luiz lá disso daqui, né, pra gente só ajustar isso.

**Tatiana Nogueira:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Então a princípio ele só ajustar telefone e e-mail e pronto.

  
  

### **00:00:45**

  

**Marcelo Rodrigues (Marcelinho):** Então a primeira entrega seria isso,

**Tatiana Nogueira:** Tá boa.

**Marcelo Rodrigues (Marcelinho):** telefone, e-mail, microentregas.

**Tatiana Nogueira:** Tá bom.

**Marcelo Rodrigues (Marcelinho):** A gente já entrega tipo daqui a pouco, só o tempo ajustar ali o PR testar.

**Tatiana Nogueira:** Uhum. Maravilha. Manda bala.

**Marcelo Rodrigues (Marcelinho):** E aí depois a gente vai pros outros pontos, ó, que aí a gente só vai ter que ver esse aí esse aqui, ó, porque nome completo, por exemplo, eles falam para editar só por formalização,

**Tatiana Nogueira:** Uhum.

**Marcelo Rodrigues (Marcelinho):** porque ele só ele só preenche o enfocar, né? Assim, foi vai e vem na conversa, né? O time lá poderia já preencher isso certinho e não precisaria de refluxo também, né? Mas enfim,

**Tatiana Nogueira:** Tá beleza.

**Marcelo Rodrigues (Marcelinho):** é só esses detalhes.

**Tatiana Nogueira:** Eh, aí o Ronaldo alinhou com vocês ontem para priorizar as outras edições também.

**Marcelo Rodrigues (Marcelinho):** Não, a gente não chegou a falar das próximas.

**Tatiana Nogueira:** Ah, tá bom. Eh, eu acho que eu falei um pouquinho, mas não deu. Não sei se deu para pegar tudo que eu tava indo paraa outra reunião de tipo, eh, lembra aquele slide que eu mostrei das iniciativas que melhoram conversão de

  
  

### **00:01:40**

  

**Marcelo Rodrigues (Marcelinho):** Mhm.

**Tatiana Nogueira:** credit? Então, a ideia era a gente focar nelas e aí, tipo, o garantidor tudo bem se ficar mais devagar, sabe?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Tatiana Nogueira:** Ou até se vocês preferirem deixar um pouquinho on hold. pra gente conseguir terminar essa parte de edição.

**Marcelo Rodrigues (Marcelinho):** Acho melhor que aí a gente dá uma dá uma ênfase aqui nessas coisas, né?

**Vinicius Rodrigues:** M.

**Tatiana Nogueira:** Isimo.

**Vinicius Rodrigues:** a gente alinhou sobre isso, né? Eh, que a gente não combinou que na teoria não faz sentido ter tanta gente atuando

**Tatiana Nogueira:** Olha em edição.

**Vinicius Rodrigues:** porque é porque seria uma pessoa na vertente back no orquestrador e outra no

**Tatiana Nogueira:** Tá bom.

**Vinicius Rodrigues:** front,

**Tatiana Nogueira:** Pronto.

**Vinicius Rodrigues:** né?

**Tatiana Nogueira:** Tá bom.

**Vinicius Rodrigues:** Adicionando os campos de edição.

**Tatiana Nogueira:** Beleza.

**Marcelo Rodrigues (Marcelinho):** É,

**Tatiana Nogueira:** Vocês se organizaram aí como achar melhor.

**Marcelo Rodrigues (Marcelinho):** é que é que mais ou menos, né? Porque enquanto isso outras pessoas poderiam ir discutindo sobre os outros campos,

**Tatiana Nogueira:** É isso.

**Marcelo Rodrigues (Marcelinho):** sabe?

  
  

### **00:02:27**

  

**Tatiana Nogueira:** Por exemplo, sei lá, ó,

**Marcelo Rodrigues (Marcelinho):** Eu acho que se deixar em duas pessoas demora mais.

**Tatiana Nogueira:** Marcelo e é Marcelo e Luiz estão lá nos dados pessoais.

**Vinicius Rodrigues:** M.

**Tatiana Nogueira:** Daí você e a Mário poderiam estar, por exemplo, na placa nos dados da garantias.

**Marcelo Rodrigues (Marcelinho):** É, até porque, lembra que a gente falou aqui que algumas coisas impactam mais do que a gente imaginava? Por exemplo, edição de data de nascimento impacta análise de crédito,

**Tatiana Nogueira:** Uhum.

**Marcelo Rodrigues (Marcelinho):** que não tava previsto antes. Então, por isso que a gente até quebrou e colocou como passo três. Então, não mexer em data de nascimento agora. E fica como a terceira etapa.

**Tatiana Nogueira:** Bom, vamos passar no board aí no final a gente fala de novo disso.

**Marcelo Rodrigues (Marcelinho):** Вот.

**Tatiana Nogueira:** dele, então, e decide como vocês preferem seguir.

**Vinicius Rodrigues:** Pode ser. E no fim do pós dele, ô T, você conseguir ficar, eu queria falar sobre o F divergente, tá? Aparentemente a solução lá não não se aplica.

  
  

### **00:03:08**

  

**Tatiana Nogueira:** Deu ruim.

**Vinicius Rodrigues:** Eh,

**Tatiana Nogueira:** Que isso? Não fala isso,

**Vinicius Rodrigues:** eh,

**Tatiana Nogueira:** não.

**Vinicius Rodrigues:** triste. E tá caindo muito casa. É sempre assim,

**Tatiana Nogueira:** É muito caro assim,

**Vinicius Rodrigues:** né?

**Tatiana Nogueira:** ó. O gargalo do momento é o f de licenciamento que precisa recalcular e refluxo. Edição de dados também, mas ele aparece menos que esses dois.

**Vinicius Rodrigues:** Uhum. О.

**Tatiana Nogueira:** Então seria resolver esses três pra gente conseguir chegar lá na credit. Mas aí vamos falar então eh porque ontem chegou um caso de licenciamento, eu chamei a a Nai pra gente testar e realmente não deu certo. Aí ela viu que era um problema do V0 V1 e acho que ela corrigiu,

**Vinicius Rodrigues:** Sim,

**Tatiana Nogueira:** mas eu não peguei um outro caso para ver se deu certo.

**Vinicius Rodrigues:** boa.

**Tatiana Nogueira:** Mas vamos aí no bard. Yeah.

**Vinicius Rodrigues:** Vamos no B rapidão. Boa. Vai lá, Mari. M.

**Mariana Munari:** Bom dia. Eu tô mandando para vocês tarefas de review.

  
  

### **00:04:03**

  

**Mariana Munari:** Tô mandando uma por uma ali. E aí eu fiz um ajuste agora mais cedo de um comentário que o Vini deixou no PR da questão da person, né, ligada a LAAP e o do upload ligado a persono, né? E aí eu puxei também em paralelo a parte da hubir uma mensagem que tem o garantidor. Não tenho muitas atualizações no momento. E aí se vocês puderem validar novamente o PR, tá? porque já subiu.

**Vinicius Rodrigues:** Beleza.

**Marcelo Rodrigues (Marcelinho):** Bom, finalmente depois de muita batalha consegui fechar o pressure teste lá que a toda hora steck tava dando conflito de merge. Valeu aí, Vini, pessoal aí que fiz review. Eh, a gente conversou ontem sobre as questões lá do do que a gente entrega. a gente até viu uma quebra diferente ali da da entrega para entregar valor mais rápido. A gente fala no pós dele isso daí. Então eu tô focando nisso daí, nesse nessa edição de dados aí.

**Vinicius Rodrigues:** Beleza. Bem, eh, agora eu deixei a em um hold aqui a aquela de residência.

  
  

### **00:05:15**

  

**Vinicius Rodrigues:** Eh, o Ronaldo ontem trouxe alguns updates, né, que tem duas alternativas. Ou a gente vai ou o pessoal de fato de motores vai precisar alterar a política de residência. Eh, e ainda tem um outro ponto lá para tratar, né, da gente identificar quem é o participante. E então, devido a essa, devido a esses bloqueios, deixei aí a tesc. E aqui sobre a política de garantidor, ontem já cadastrei a política no 10, tá? Eh, e já tô com o PR ali pronto para testar também. Já adicionei já também já mandei um PR pra gente adicionar o MOC lá no ARMOC, né, pra gente conseguir conseguir simular os cenários aqui de approve de reject para essa política. E é isso. Para isso, sigo sem impedimentos. Oi, Tati, pode falar.

**Tatiana Nogueira:** Por que que você tá travado na outra on? Eu consigo ajudar?

**Vinicius Rodrigues:** Eh, então o Ronaldo tá tentando ajudar. Eh, essa de isenção tem dois problemas. Primeiro,

**Tatiana Nogueira:** É de residência.

**Vinicius Rodrigues:** a política de a de desculpa, de residência.

  
  

### **00:06:08**

  

**Vinicius Rodrigues:** Política de residência atualmente ela só trata eh eh solicitante,

**Tatiana Nogueira:** Sim,

**Vinicius Rodrigues:** então ela não tá preparada para lidar com outro participante.

**Tatiana Nogueira:** eu vou falar nessa,

**Vinicius Rodrigues:** Oi.

**Tatiana Nogueira:** eu vou falar na reunião das 10:30, vou te colocar, tá?

**Vinicius Rodrigues:** Uhum.

**Tatiana Nogueira:** que vai aí eu posso começar por essa pauta,

**Vinicius Rodrigues:** Beleza, tranquilo.

**Tatiana Nogueira:** tá bom? Mas se não puder participar,

**Vinicius Rodrigues:** E o outro não,

**Tatiana Nogueira:** não tem problema, tá? Te te dou update depois.

**Vinicius Rodrigues:** beleza, de boa. E tem outro bloqueio T que a gente também alinhou ontem, que é a agora com 10, tá? Porque se a gente for usar a mesma política para os dois participantes, quando a gente pegar o resultado, a gente tem que entender a que participante aquela política foi executada, porque a gente reage de formas diferentes. Então é esse outro bloqueio que a gente tá que a gente inclusive tem que eh eh ô Marcelinho, voltar na trad, né, que a gente combinou de marcar para conversar,

**Marcelo Rodrigues (Marcelinho):** assunto, né?

  
  

### **00:06:56**

  

**Vinicius Rodrigues:** então de fato tem que ter essa conversa, porque a gente tem que ter uma saída aqui para essa política e para outras que a gente pode potencialmente reaproveitar para outros participantes, tá?

**Marcelo Rodrigues (Marcelinho):** Mas aquela alternativa de duplicar, então não vamos seguir por ela, de criar uma nova entrada.

**Vinicius Rodrigues:** criar um eh cadastrar a mesma política no DES.

**Marcelo Rodrigues (Marcelinho):** Isso. Uhum.

**Vinicius Rodrigues:** É, tem eu posso ir atrás para entender se é possível pro mesmo pro mesmo produto, que aí você entende que é uma uma um alternativa mais barata ali, né?

**Marcelo Rodrigues (Marcelinho):** É, eu eu acho que sim,

**Vinicius Rodrigues:** E a gente faz boa.

**Marcelo Rodrigues (Marcelinho):** né? Porque já tá pronto, né? Aí é só a gente cadastrar e usar, né?

**Vinicius Rodrigues:** Eu vou vou vou puxar o Vila e entender se tem como cadastrar duas vezes pro mesmo

**Marcelo Rodrigues (Marcelinho):** Ah, boa.

**Vinicius Rodrigues:** produto.

**Marcelo Rodrigues (Marcelinho):** Uhum. Eu acredito que tenha, tá?

**Vinicius Rodrigues:** Ah, pois é. Então, fechou. Beleza.

**Luiz Morais:** Bom dia, pessoal.

  
  

### **00:07:53**

  

**Luiz Morais:** Não reparem minha voz que tô bem gripado. Tô rouco aqui só. Eh, ontem mandei pra don essa 1419, essa última aí, essa última de don, desculpa, que é de edição de e-mail, telefone titular. fiz uma ontem também essa 1434 que ele concluiu o step de biometria eh do garantidor recebeu o evento lá de Trust. Eh, subi também pra produção essa da rota que gera o link da biometria do garantidor. Isso aí no BFF. Aí em code review eu fiz e já testei, mandei para pra review também essa de concluir a coleta do documento eh de identidade do garantidor pelo trust, semelhante lá o da biometria. É, e essa que está em development, a 1407, reaproveitar a biometria pendente do garantidor com a checagem de pessoa e validade. Eu implementei também, tô fazendo os testes, já vou mandar para review. Eh, eu comecei também a assistir aquele vídeo do Marcelinho para entender lá a questão que a gente vai quebrar, Marcelinho. Como tinha algumas que tava em code review, eu fiquei em despachar logo elas e tô assistindo o vídeo agora para liberar logo a fila e mais rápido.

  
  

### **00:09:35**

  

**Marcelo Rodrigues (Marcelinho):** Isso é melhor a gente colocar lá porque não vai ser código perdido,

**Luiz Morais:** É isso aí.

**Marcelo Rodrigues (Marcelinho):** né? Você ajuste pequenos do que a gente já tinha, né?

**Luiz Morais:** É melhor noite ficar reabrindo PRs aí vai travar a fila. Então, terminar de subir logo. Na verdade, já subiram já aquelas.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Luiz Morais:** E agora mandar o ajuste aí conforme a nova o novo entendimento. Impedimentos. parte foi isso.

**Vinicius Rodrigues:** Boa. Beleza, beleza pessoal, acho que do board é isso. Pros pós deles aí, tá?

**Marcelo Rodrigues (Marcelinho):** Eh,

**Vinicius Rodrigues:** Desculpa, pode falar

**Marcelo Rodrigues (Marcelinho):** não só um ponto que ia falar, Tati. Eh, não sei como é que ficou com alinhamento lá com CJ Tools, mas eu percebi lá que causou uma certa confusão essa entrega lá. Acho que vale um alinhamento lá com o time de CJ Tools para só ativar as opções na tela quando de fato tiverem 100%, sabe? Gerou dúvida lá pro pessoal lá que a tela ainda não tava 100% lá ligada, né?

  
  

### **00:10:34**

  

**Tatiana Nogueira:** Quais opções?

**Marcelo Rodrigues (Marcelinho):** Pelo que eu entendi. Eh, lembra, Vini, que ela falou, né? A que que ela falou da da tela de lembra?

**Vinicius Rodrigues:** Ah. que o f divergente.

**Marcelo Rodrigues (Marcelinho):** Isso de divergente que ainda não tava na opção ainda de recálculo.

**Vinicius Rodrigues:** Hã?

**Marcelo Rodrigues (Marcelinho):** Isso,

**Vinicius Rodrigues:** Eh, mas é,

**Marcelo Rodrigues (Marcelinho):** essa daí.

**Vinicius Rodrigues:** mas eu tenho tenho update sobre esse assunto.

**Marcelo Rodrigues (Marcelinho):** Угу.

**Tatiana Nogueira:** É,

**Vinicius Rodrigues:** Eh,

**Tatiana Nogueira:** eu queria entender. Você quer que eu chame a Naia aqui?

**Vinicius Rodrigues:** boa.

**Tatiana Nogueira:** Ela que fez.

**Vinicius Rodrigues:** Pode ser. Bora.

**Tatiana Nogueira:** Deixa eu ver,

**Vinicius Rodrigues:** É bom é bom que fique todo mundo na mesma página,

**Tatiana Nogueira:** né? Deixa eu ver.

**Vinicius Rodrigues:** mas enquanto você chama já,

**Tatiana Nogueira:** Tá.

**Vinicius Rodrigues:** deixa eu dar um um contexto aqui. Que que eu entendi, tá,

**Tatiana Nogueira:** Угуm.

**Vinicius Rodrigues:** Tati? Eh, o consultor eh, ontem a a esqueci o nome dela agora que tava de formalização.

  
  

### **00:11:14**

  

**Marcelo Rodrigues (Marcelinho):** Tá isso, né? Tá isso.

**Vinicius Rodrigues:** Ah, isso,

**Marcelo Rodrigues (Marcelinho):** Só tentando lembrar.

**Vinicius Rodrigues:** tava eh tá tava nos explicando o contexto completo aqui de UEF, né? Essa placa de essa aba de garantia, ela foi criada pra gente alterar a UEF quando ela a UF quando ela diverge do a UF do emplacamento diverge da UF que a gente captura na

**Tatiana Nogueira:** A residência. Uhum.

**Vinicius Rodrigues:** política de contrato porque é uma fonte uma fonte mais assertiva.

**Tatiana Nogueira:** Uhum. Угуm.

**Vinicius Rodrigues:** Então eles fazam essa atualização aqui. Aí tem outro cenário que é quando a UEF é divergente, que é quando o cliente mora em um lugar e o e o veículo tem placado em outro estado. E aí eles precisam aí que aí eles precisam ajustar isso. Qual que eu entendi? O consultor começar a dar pro cliente duas alternativas. Yeah. que é ou você transfere o veículo ou você assume eh determinado F,

**Tatiana Nogueira:** Me passa o endereço.

**Vinicius Rodrigues:** correndo risco de, pô, a gente a gente vai dar baixa no gravame nesse nesse nesse estado.

  
  

### **00:12:12**

  

**Vinicius Rodrigues:** Se por acaso der ruim, você tem que ir lá na no Detran, você vai ter que ir no Detran do estado que você assumiu. Enfim,

**Tatiana Nogueira:** Uhum. É.

**Vinicius Rodrigues:** então,

**Tatiana Nogueira:** E ele tem que passar o endereço dessa UEF.

**Vinicius Rodrigues:** boa. Então, e quem faz isso é o consultor comercial. Então,

**Tatiana Nogueira:** Isso.

**Vinicius Rodrigues:** o que que acontecia? Qual foi a reclamação deles? E e essa UF de emplacamento aqui na aba de garantia, quando ela era atualizada funcionava, mas só resolve o problema de UF errada baseado no birô. Quando o consultor comercial atualizava o lá do endereço, não surgia efeito, não tinha um recálcoo automático.

**Tatiana Nogueira:** Mhm.

**Vinicius Rodrigues:** Então eu entendi que a saída para isso foi eles trouxeram aqui pra aba de garantia a UEF

**Tatiana Nogueira:** Угу.

**Vinicius Rodrigues:** informado pelo comercial, então é um campo mais de apoio para que o analista de formalização atualize a UEF de emplacamento.

**Tatiana Nogueira:** Угу.

**Vinicius Rodrigues:** Então, pô, então ficou a cargo do analista fazer esse trazer essa informação aqui pro emplacamento.

  
  

### **00:13:05**

  

**Vinicius Rodrigues:** Aí sim, aí acontece o a reprficação.

**Tatiana Nogueira:** É, eu ainda nem vi a tela, mas o que a Night, a o Ronaldo, na verdade, tinha me explicado era que quando o o consultor escolhesse lá outra UEF, apareceria pro analista de formalização as duas.

**Vinicius Rodrigues:** Essa tela aqui.

**Tatiana Nogueira:** Ah, então,

**Vinicius Rodrigues:** Aqui,

**Tatiana Nogueira:** mas daí,

**Vinicius Rodrigues:** tá vendo?

**Tatiana Nogueira:** cadê, né? Isso.

**Vinicius Rodrigues:** Antes tinha antes tinha um software silenciamento.

**Tatiana Nogueira:** Mas assim, na minha cabeça apareceria, é que eu não vi essa tela, tá?

**Vinicius Rodrigues:** Aham.

**Tatiana Nogueira:** Mas apareceria uma uma um bloco em cima falando ah, o F de Minas Gerais e um outro embaixo, o F da Bahia. E aí vamos supor que seria o F da Bahia. Ele selecionaria o de baixo, daria um OK. Fazendo isso aí, recalcularia, entendeu?

**Vinicius Rodrigues:** É isso aqui mesmo. Exatamente isso. Eh, eh, aí a a Nai chegou,

**Tatiana Nogueira:** Chegou.

**Vinicius Rodrigues:** então.

**Tatiana Nogueira:** Dá o contexto aí para ela.

**Vinicius Rodrigues:** Boa, Nai. Então, só para entender, Nai, acho que acho eu já até conversei com você ali, né?

  
  

### **00:13:54**

  

**Vinicius Rodrigues:** Então, é mais só para reconfirmar tudo que a gente já falou. Eh, a ideia que então é que a gente trouxe o campo da UEF formado pelo comercial paraa abaia para que o analista de formalização eh faça a atualização baseada no que o consultor comercial alinhou com o cliente, correto? Então ele vai fazer o mesmo processo que ele fazia antes, mas aqui agora em vez da UEF que tá no birô, ele ele vai olhar pra UF que o consultor comercial linha com o cliente, aí reprfica. Qual que é o problema disso? A tela tá OK. O problema é que formalização precisa dos dois, das duas UFs, precisa da UF da UF de emplacamento, que é a UEF que fica lá dentro do CET e precisa da UF eh e ao mesmo tempo precisa que o Detran calcule baseado na UF que o consultor comercial com cliente. Mas a gente não pode pegar o F do comercial e atualizar o F do emplacamento, porque isso corrompe lá, já até esqueci, isso corrompe a a análise formaliz Yeah. ação deles, porque a de emplacamento não mudou.

  
  

### **00:15:01**

  

**Vinicius Rodrigues:** O que tá o que tá mudando é que o cliente tá assumindo uma uma f do Detran de outro estado. Então, por isso essa foi essa essa divergência. Eles querem um F de emplacamento e ao mesmo tempo quer uma outro F que vai ser usada lá pro para baixo do Gravame. Então essa essa essa essa opção aqui de atualizar a UF de emplacamento baseado na UF que o consultor comercialou com o cliente não funciona para eles porque você unifica você perde a UEF de emplacamento original, né? E eles não querem perder essa informação. Não sei se ficou, sei se não sei se ficou claro.

**Naionara Ramos De Maceda:** Não muito, porque o Ronaldo tinham trazido pra gente que era esse formato que eles queriam,

**Vinicius Rodrigues:** Boa. É, então acho que teve teve uma teve uma falha na comunicação ali, né? É, é, é.

**Naionara Ramos De Maceda:** tanto que o original era pra gente recalcular na tarefa de comercial, né? na hora que eles têm a tarefa lá eh de atualizar endereço,

**Vinicius Rodrigues:** Uhum.

  
  

### **00:16:00**

  

**Naionara Ramos De Maceda:** a gente ia recalcular ali. Só que o Ronaldo falou que seria melhor trazer essa informação para cá para não precisar jogar o recálculo para lá, porque isso traria uma uma tarefinha mais pro comercial, pro pro para formalização, mas que eles preferiam que fosse assim, por isso que foi feito dessa forma

**Tatiana Nogueira:** É, na verdade eu entendi que foi feito dessa forma que o Ronaldo falou que seria mais fácil o nosso desenvolvimento, porque na ideia original era ser,

**Naionara Ramos De Maceda:** também.

**Tatiana Nogueira:** né, direto mesmo ali,

**Vinicius Rodrigues:** Sim.

**Naionara Ramos De Maceda:** Mas ele falou pra gente,

**Tatiana Nogueira:** quando o comercial mudasse já recalcularia. Aí o rotate, a gente vai fazer caindo paraa formalização, formalização, selecionando, dando OK, eh, porque é mais fácil nosso desenvolvimento. E falei: "OK, porque já cairia de forma para formalização, então não é uma tarefa mais, é uma coisinha mais para fazer, mas de qualquer forma já retornaria paraa formalização, né, validar. M.

**Naionara Ramos De Maceda:** não entendi porque eles precisariam do original se essa tarefa é justamente para alterar.

  
  

### **00:17:05**

  

**Vinicius Rodrigues:** Desculpa, é que eu tava tentando ouvir outro outro áudio enquanto tava o áudio da Thaí para entender exatamente o que ela queria, mas ela ela ela de fato eh eh a Taí de formalização de fato entendeu que não você a gente precisa das duas webs. E nessa tela aqui a gente acaba pegando a UF do comercial e jogando para emplacamento, mas a a UEF de emplacamento ela não muda, ela ela é verdadeira. Eh, mas assim, eh, a UEF do comercial é só a UF que que o cliente assumiu, ele ele ele optou por continuar naquela UEF pra gente gerar a taxa do Detran e fazer o gravam. Então, talvez essa solução que a gente bolou, apesar de estar funcionando aqui agora, o que o que foi alinhado funciona, não casa com que formalização espera, entende? Eh, o ideal é que a computação, o recálculo fosse baseado na informação eh do da UEF informada pelo comercial. E quando a gente traz para cá, para emplacamento, a gente consegue reprcificar, mas aí a gente perde a UF original de emplacamento.

**Luiz Morais:** Mas ele vai ter a placa vai ter uma UEF e vai calcular pela outra UEF.

  
  

### **00:18:19**

  

**Vinicius Rodrigues:** Isso, exatamente isso é o problema. A gente tá falando que um o mesmo veículo tem duas UFs, a UF original,

**Luiz Morais:** Vai bater esse cálculo? Vai bater ou vai ficar divergente?

**Vinicius Rodrigues:** o não, o o quando a gente manda calcular, quando a gente chama pricing, a gente passa a calcula o F do veículo. E ele não confere isso. É só eu quero, olha, eu quero que você precifique nessa F. E o que pron vai fazer é vai lá no vai lá numa tabela que ele tem fixa e olhar quanto custa a taxa do Detran para aquela determinado F. e ele traz essa taxa como uma das taxas da da eh da oferta. Então é só por isso, tá? Eh toda toda essa questão é só pra gente garantir de que o que o que a gente vai dar pro cliente uma oferta baseada na taxa do Detran correta para para mais e para menos, né? Eh, se for para menos, quem perde acreditas. Se for, se a gente mandar para frente errado, o cliente que pode estar pagando a mais por um, por uma, por um, eh, por uma proposta, né, que foi calculado com uma taxa do Detran de um estado que custa mais.

  
  

### **00:19:20**

  

**Vinicius Rodrigues:** Então, a gente tá, o ideal é é ir com com estado correto.

**Marcelo Rodrigues (Marcelinho):** Acho que fica bem confuso isso, porque como é que vai ficar? Vai ficar duas FS.

**Vinicius Rodrigues:** Pois é.

**Marcelo Rodrigues (Marcelinho):** Eu eu acho que esse processo ainda não tá muito claro, porque no contrato vai sair o quê? Acionado. Assinado. Vou ficar o que? O F lá no contrato tem esse campo F.

**Tatiana Nogueira:** vai ficar o F que ele escolher, tipo, se ele vai manter a UEF divergente, vai ter a gente,

**Luiz Morais:** Seria Ja.

**Tatiana Nogueira:** eu acho que não registrando o contrato, fica só o app, só fica o endereço de residência, mas a gente fica com o outro endereço armazenado. Se ele transferir, aí fica tudo o mesmo endereço.

**Vinicius Rodrigues:** Угу.

**Luiz Morais:** Então seria a UF original e a UF contratada que ele escolheu ali. M.

**Tatiana Nogueira:** é o F de residência e a F de emplacamento. A situação é assim, ó. Você mora em São Paulo e o seu veículo eh é lá da Bahia.

  
  

### **00:20:23**

  

**Tatiana Nogueira:** Eh, a gente vai identificar isso e a gente vai falar: "Ó, você vai querer manter seu veículo na Bahia?" "Vou". "Ah, então me passa o endereço da Bahia. Aonde onde você mora? Na Bahia, onde você tem casa na Bahia?" Aí ele vai ter que passar o endereço. A gente só vai eh registrar isso. E aí eh se na se na política já tivesse usando a Bahia,

**Vinicius Rodrigues:** Ora

**Tatiana Nogueira:** o cálculo tá certo. Eh se não tiver usando a Bahia e ele falou que vai manter, eu tenho que recalcular paraa Bahia, né? Aí vamos ou vamos ele não não vou transferir para São Paulo. Aí se já tivesse calculado para São Paulo, beleza. tivesse calculado paraa Bahia e ele mudou para São Paulo, a gente tem que recalcular para São Paulo.

**Marcelo Rodrigues (Marcelinho):** É que ficou meio esquisito esse essa tela,

**Luiz Morais:** Apesar de meio He.

**Marcelo Rodrigues (Marcelinho):** eu achei porque ó, licenciamento, o F de emplacamento e o F informado pelo comercial, eu entendi que é a mesma, tipo, a gente não tá falando do campo lá de Mas a gente não tá falando

  
  

### **00:21:13**

  

**Tatiana Nogueira:** Pode ser a mesma. Tipo, ó, esse exemplo que eu dei, ó, eu vi que tá em vou trocar a Bahia por Minas Gerais, tá? Eu vi que tá em Minas Gerais. Aí o consultor vai ligar pro cliente, viu, seu cliente, seu carro tá eh registrado em Minas Gerais. Eh, você vai querer trocar para São Paulo, que é onde você falou pra gente que onde você mora? Não, não vou manter em Minas.

**Marcelo Rodrigues (Marcelinho):** Ah, é isso.

**Tatiana Nogueira:** Ele vai deixar Minas e acabou.

**Vinicius Rodrigues:** Isso.

**Tatiana Nogueira:** Agora ele falou: "Não, eu vou mudar para São Paulo". Aí o comercial vai mudar para São Paulo. Isso vai chegar em formalização, né? E aí vai fazer a atualização dos valores.

**Marcelo Rodrigues (Marcelinho):** Isso. Mas seria o F de placamento e o F de residência do título, né? O F de residência informada pelo pelo comercial.

**Vinicius Rodrigues:** Sim.

**Tatiana Nogueira:** é que daí é que não necessar é que não necessariamente é de residência,

**Marcelo Rodrigues (Marcelinho):** Aí para mim ficaria mais claro assim.

  
  

### **00:22:04**

  

**Tatiana Nogueira:** né? Tipo, o emplacamento tá em Minas eh e ele mora eh em São Paulo. Aí ele vai falar: "Eu quero trocar para Minas". Eh, quer dizer, eu quero trocar para São Paulo. Ele vai trocar o F de licenciamento. É, pode ser.

**Vinicius Rodrigues:** É,

**Tatiana Nogueira:** Perdão.

**Vinicius Rodrigues:** é porque no fim das contas a gente a gente eh tem uma regra que o aff, o veículo tem que tá no mesmo estado do cliente.

**Tatiana Nogueira:** Não sei.

**Marcelo Rodrigues (Marcelinho):** Isso,

**Vinicius Rodrigues:** Isso é uma regra. E quando acontece de não estar no mesmo estado,

**Marcelo Rodrigues (Marcelinho):** isso a regra.

**Vinicius Rodrigues:** você tem duas opções. Ou você, o consultor falar: "Olha, você tem a opção de transferir o veículo pro estado que você mora". Ou eles deram essa outra opção que a gente ainda não conhecia, que é, ó, a gente vai assumir que o veículo tá na sua residência, então para isso, a gente vai precificar baseado no Detran desse estado que você mora. Então, essa é essa a questão,

**Marcelo Rodrigues (Marcelinho):** Isso.

  
  

### **00:22:52**

  

**Vinicius Rodrigues:** né? Tem a OF verdadeira do veículo, que é onde o veículo foi emplacado e tem essa UF de residência. Eh, que então o que que que precisa acontecer, tá? Eles precisam da UF de emplacamento porque é o UEF de licenciamento do veículo, isso não muda, mas na hora de precificar aí tem que ser com essa UF de SUF de endereço. Então é só isso que a gente precisa garantir aqui.

**Tatiana Nogueira:** Ah, tem que ser. Eu entendi que o cálculo tem que ser da UF da onde tá licenciada.

**Marcelo Rodrigues (Marcelinho):** Então, mas não vai mudar o F placamento. Esse é o ponto do Vini.

**Tatiana Nogueira:** É,

**Marcelo Rodrigues (Marcelinho):** A gente não vai mudar o cadastro Да.

**Tatiana Nogueira:** é licenciado emplacamento. A mesma posso mudar. Quer dizer, o cliente muda, entendeu? Só que eu tenho que registrar aqui que ele vai mudar.

**Vinicius Rodrigues:** เอ

**Tatiana Nogueira:** Mas pera aí, gente, tá acabando o tempo. Eu preciso saber uma a coisa principal. N tá funcionando o f divergente, porque ontem a gente pegou o caso lá, não funcionou, deu erro, você viu que era asset, não sei se corrigiu, não sei se passou algum caso que de fato precisaria mudar e recalcular, porque o caso que a gente pegou não precisava recalcular.

  
  

### **00:23:49**

  

**Tatiana Nogueira:** Meu ponto é esse.

**Naionara Ramos De Maceda:** S

**Tatiana Nogueira:** Tá funcionando.

**Vinicius Rodrigues:** T essa assim funciona,

**Tatiana Nogueira:** Hum.

**Marcelo Rodrigues (Marcelinho):** Não dá certo.

**Vinicius Rodrigues:** por exemplo,

**Marcelo Rodrigues (Marcelinho):** Так.

**Vinicius Rodrigues:** funciona de fato. Se você pegar aqui, pô,

**Tatiana Nogueira:** ครับ

**Vinicius Rodrigues:** você mora em São Paulo, né? Well, o comercial eh confirmou que é é São Paulo. Se eu vier aqui alterar para São Paulo, vai funcionar. Eh, cadê São Paulo aqui? Vai funcionar. Só que a partir do momento que eu fizer isso, eu perdi no meu banco a referência de onde o veículo tá licenciado, onde o veículo tá emplacado e e isso

**Marcelo Rodrigues (Marcelinho):** onde de fato tem placado que birou falou Isto

**Tatiana Nogueira:** Então, mas se você fizer essa, mas se você fizer essa mudança é porque o cliente vai mudar?

**Vinicius Rodrigues:** não, não, não, não é essa a questão. O cliente não vai mudar. O cliente só só aceitou de você assumir que o veículo tá naquela residência, naquele estado, mas ele não vai fazer a transferência do veículo.

  
  

### **00:24:34**

  

**Vinicius Rodrigues:** Então, inclusive tem um risco a su Não,

**Tatiana Nogueira:** Ele ele é um mentiroso. Ele falou que ia fazer e não fez.

**Marcelo Rodrigues (Marcelinho):** não,

**Tatiana Nogueira:** Não vai fazer.

**Marcelo Rodrigues (Marcelinho):** ele assumiu o risco.

**Vinicius Rodrigues:** na verdade eu eh ele assumiu o risco.

**Marcelo Rodrigues (Marcelinho):** E ele assumiu o risco.

**Tatiana Nogueira:** Ah, tá bom.

**Marcelo Rodrigues (Marcelinho):** Se der BO,

**Tatiana Nogueira:** Vou Ele falou vou manter divergente.

**Marcelo Rodrigues (Marcelinho):** ele vai ter que ir lá no outro estado levar o carro.

**Vinicius Rodrigues:** Vou manter.

**Tatiana Nogueira:** Ele falou vou manter divergente.

**Marcelo Rodrigues (Marcelinho):** Não é isso?

**Vinicius Rodrigues:** Eh, inclusive a a Thí ontem explicou pra gente, né? Se der ruim, se der algum bloqueio, o cara vai ter que ir lá no estado,

**Tatiana Nogueira:** Ah,

**Vinicius Rodrigues:** outro estado,

**Tatiana Nogueira:** tudo bem.

**Vinicius Rodrigues:** para resolver no Detran.

**Tatiana Nogueira:** Mas daí é problema dele. O nosso problema é o cálculo da do valor assim.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** Não. Sim. Perfeito.

**Tatiana Nogueira:** Eh, tadinho, né? Deixa eu refazer minha frase aqui.

  
  

### **00:25:03**

  

**Tatiana Nogueira:** É, mas foi uma escolha dele. Isso que eu quis dizer, não é problema dele. Foi uma escolha dele. Eh,

**Vinicius Rodrigues:** Uhum.

**Tatiana Nogueira:** eh, se ele vai,

**Marcelo Rodrigues (Marcelinho):** Essa é a proposta.

**Tatiana Nogueira:** então, a o nosso problema é recalcular.

**Vinicius Rodrigues:** Угу.

**Tatiana Nogueira:** Eu preciso fazer a conta certa de acordo de onde está ou vai estar, ele falou que vai estar licenciado esse veículo. Se é o que tá aparecendo aqui, é o que já tá calculado. Então entendo que não precisa fazer nada. Agora se ele falar que vai mudar, aí tem que mudar aqui, atualizar, vai chegar paraa formalização e aí formalização dando OK, aí recalcula. Se isso não estiver funcionando, aí n tem que voltar pra prancheta porque daí não foi entregue o que precisava, não foi desenvolvido, né?

**Naionara Ramos De Maceda:** Mas aí no caso, se jogar o recálculo lá paraa tarefa do comercial e retirar essa essa esse novo campo aqui, resolveria o assunto?

**Tatiana Nogueira:** É, eu acho melhor a gente marcar papo com alguém de formalização comercial e agente, sabe?

  
  

### **00:25:58**

  

**Tatiana Nogueira:** Eh,

**Naionara Ramos De Maceda:** Uhum.

**Tatiana Nogueira:** aí eu vou puxar, daí a gente só eh valida ali, pega mais algum caso que tiver passado, vê se tá funcionando, se não tá, eh que que precisa ajustar,

**Vinicius Rodrigues:** Mas,

**Naionara Ramos De Maceda:** Beleza.

**Vinicius Rodrigues:** mas realmente seria isso mesmo, tá? Deixar com comercial,

**Tatiana Nogueira:** tá? Deixa eu ver se aconselo.

**Vinicius Rodrigues:** atualizar e já surtir efeito na na precificação. Informalização só confere, mas sem ter que atualizar nada, entende?

**Naionara Ramos De Maceda:** Hum. Boa.

**Vinicius Rodrigues:** Eh,

**Naionara Ramos De Maceda:** Beleza.

**Vinicius Rodrigues:** que acho entendo que acho que a gente já sabia dessa solução, mas ela era mais difícil, né?

**Tatiana Nogueira:** Uhum.

**Vinicius Rodrigues:** Mas de fato a gente vai ter que seguir por ela.

**Marcelo Rodrigues (Marcelinho):** Então,

**Tatiana Nogueira:** Tá bom.

**Marcelo Rodrigues (Marcelinho):** mas e esse fim placamento da onde que ele tira? Do asset.

**Vinicius Rodrigues:** É do asset. Isso aqui tá confirmado lá na nos dados de endereço do

**Marcelo Rodrigues (Marcelinho):** E aí, onde que comercial atualiza?

**Vinicius Rodrigues:** veículo.

**Marcelo Rodrigues (Marcelinho):** Ah, entendi.

  
  

### **00:26:41**

  

**Marcelo Rodrigues (Marcelinho):** Não, não entendi. É no também,

**Vinicius Rodrigues:** Tem tem é no asset,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** mas é é porque no asset não não é o mesmo campo.

**Marcelo Rodrigues (Marcelinho):** Então é no mesmo campo.

**Vinicius Rodrigues:** Dentro do asset e a gente tem um campo F. E agora recentemente a gente adicionou um outro bloco que é endereço de licenciamento.

**Marcelo Rodrigues (Marcelinho):** Ah, entendi.

**Vinicius Rodrigues:** Aí eles altera esse endereço de licenciamento. Então tem duas UFS no no tá loucura,

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Vinicius Rodrigues:** cara. E aí,

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Vinicius Rodrigues:** Nai?

**Tatiana Nogueira:** É confuso.

**Vinicius Rodrigues:** É,

**Marcelo Rodrigues (Marcelinho):** Mas não faz menor sentido.

**Vinicius Rodrigues:** é, não faz,

**Marcelo Rodrigues (Marcelinho):** Mas beleza.

**Vinicius Rodrigues:** cara. É, tá, tá confuso.

**Marcelo Rodrigues (Marcelinho):** É.

**Vinicius Rodrigues:** Eh, aí na hora que vocês forem,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** se forem pela solução ideal, que é consultor, que é precificar no comercial, aí vocês podem me procurar para entender como que essa essa UF vai chegar lá para Pricing, tá? Eh, porque hoje tá cravado que quando a gente precifica via proposal, ele vai pegar a UF, a UF, a UF de emplacamento.

  
  

### **00:27:29**

  

**Vinicius Rodrigues:** Então, a gente vai ter que meio que sobrescrever essa, esse comportamento, né? Ele vai ter que também olhar paraa o F do bloquinho lá de license address. Então, a gente vai ter que entender como que o sistema vai se comportar para esses dois cenários. Não sei se ficou claro na teoria, que que que eu que que eu tô imaginando? Você tem só a UF original lá de placamento, é ela que deve ser usada para calcular a taxa do Detran. É, só tem ela, não tem outra. Pô, mas agora apareceu outro F aqui, ó, dentro do bloquinho de license address. Então essa f de license address tem prioridade, então ela que deve ser usada. Então a gente só precisa alterar esse comportamento ali, entende? Não sei se faz sentido para todos ou se ou se alguém consegue enxergar alguma outra algum outro cenário que isso pode dar ruim.

**Marcelo Rodrigues (Marcelinho):** Já

**Vinicius Rodrigues:** Mas se o consultor comercial imputou a web de licenciamento, entendo que é ela que deve ser considerada na precificação. É uma

  
  

### **00:28:31**

  

**Marcelo Rodrigues (Marcelinho):** fico com receio de uma tela ser usada por mais de um time,

**Vinicius Rodrigues:** tela.

**Marcelo Rodrigues (Marcelinho):** porque aí cada time tem a sua leitura sobre isso.

**Luiz Morais:** Eu acho que deveria ficar claro e por qual teria feito o cálculo,

**Vinicius Rodrigues:** É,

**Luiz Morais:** ficar explícito também exibido.

**Vinicius Rodrigues:** mas acho que tá dá até para isso é um, isso é um ponto interessante porque ontem a ontem a Thaís estava me falando que no MDO você consegue ver aqui, ó. Cadê tá tudo do Detran? Aparece aqui? Não aparece, mas eh dá pra gente adicionar aqui na proposta qual é a taxa do Detran e qual foi a UF utilizada.

**Luiz Morais:** OF boa

**Vinicius Rodrigues:** Então eles vão ter, pô, tá claro aqui, ó, gente, ó. E eh e a precificação foi baseada nessa UF e ele vai saber se foi a UF original de emplacamento ou a UF que o time de comercial definiu. Mas assim, cara, eu acho é meio zoado esse esse esse ponto aí, tá? Eu tô até achando estranho formalização da opção pro cliente assumir uma qualquer, que é UEF onde ele mora, se o veículo não tá lá, sabe?

  
  

### **00:29:38**

  

**Marcelo Rodrigues (Marcelinho):** Não,

**Vinicius Rodrigues:** É,

**Luiz Morais:** E o veículo nem pode ser transferido para aquela web, né? que ela tá vai tá alienada.

**Vinicius Rodrigues:** aí que é não,

**Marcelo Rodrigues (Marcelinho):** transferência de UF Pod

**Luiz Morais:** Pode.

**Vinicius Rodrigues:** aí que eh não, mas aí que tá um ponto interessante, Luiz, eh, na hora que a gente for alienar o veículo da baixa no Gravame, vai ser na UEF de emplacamento. Isso. Então, por isso,

**Luiz Morais:** Vai ficar fica travado.

**Vinicius Rodrigues:** que eles não podem isso não.

**Luiz Morais:** O documento não pode mudar.

**Vinicius Rodrigues:** Então por isso que eles não podem perder aquela de placamento, porque na hora que eles forem dar fazer o gravam é na UF original, só na hora de precificar que aí sim eles querem usar o F do de residência.

**Luiz Morais:** Mas para que serve essa precipicação? e diferente vai ser usado, vai ser útil mesmo.

**Marcelo Rodrigues (Marcelinho):** É, então vai vai cobrar imposto como depois como é que vai ser calculado esse imposto aí? Essa informação tá fluindo pro sistema que vai cobrar esse imposto depois.

  
  

### **00:30:29**

  

**Vinicius Rodrigues:** É como assim? É porque para a informação não vai paraa frente, né?

**Luiz Morais:** Se ele é impemplacado num estado, vai ser útil calcular pelo outro.

**Marcelo Rodrigues (Marcelinho):** Não, porque assim, eh, como que você calcula aqui? O F tá indo para lá para ele saber se cálculo certo? Onde que é feito esse cálculo?

**Vinicius Rodrigues:** o cálculo de pricing.

**Marcelo Rodrigues (Marcelinho):** Depois para pagar o imposto de fato, tu acreditas, vai lá e desembolça o imposto.

**Luiz Morais:** posto real.

**Vinicius Rodrigues:** Ah, pode crer. Entendi. Que é onde poderia eh eh encontrar que tá eh que é o cenário que tava acontecendo, né, que era a gente tava mandando leads, pagando leads com errada,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** tá?

**Marcelo Rodrigues (Marcelinho):** Quem que faz esse processo de pagamento? Vai ver esse banquinho que vai fazer isso aí, né?

**Vinicius Rodrigues:** Verdade. É, e a e tem outra pergunta também, né? Qual o sentido de você cobrar uma taxa do Detran que não é a F de emplacamento,

**Luiz Morais:** que é diferente da real.

  
  

### **00:31:21**

  

**Vinicius Rodrigues:** é onde ele mora?

**Marcelo Rodrigues (Marcelinho):** Ah,

**Vinicius Rodrigues:** Pô, que sabe, tipo,

**Marcelo Rodrigues (Marcelinho):** é? Então,

**Luiz Morais:** Aí é uma bela para ter prejuízo.

**Marcelo Rodrigues (Marcelinho):** como é que cobrou diferente?

**Vinicius Rodrigues:** 10.

**Luiz Morais:** Se você se você cobra menos e paga mais,

**Marcelo Rodrigues (Marcelinho):** Será que não e o problema,

**Luiz Morais:** você vai acumular o prejuízo aí.

**Marcelo Rodrigues (Marcelinho):** será que não tá lá no pagamento da BSP? Tá considerando o F errado,

**Luiz Morais:** Eh,

**Marcelo Rodrigues (Marcelinho):** sei lá. Entendi.

**Vinicius Rodrigues:** É, acho que tem que dar um passo atrás aqui e e ver se se tudo isso faz sentido, né?

**Luiz Morais:** ver se vai ser na prática. É assim mesmo.

**Vinicius Rodrigues:** Eh,

**Luiz Morais:** Não vai cobrar menos,

**Marcelo Rodrigues (Marcelinho):** Geralmente as pessoas,

**Luiz Morais:** pagar mais.

**Marcelo Rodrigues (Marcelinho):** os problemas que a gente vê é que assim eles não se comunicam entre as áreas, a gente precisa fazer essa ponte. Então a gente precisa lá coloca as áreas na reunião e conversa, né? que aí a gente começa a perceber uns detalhes.

  
  

### **00:32:03**

  

**Vinicius Rodrigues:** Mas esse esse lance de UF divergente, ele não ele não é um problema antigo.

**Marcelo Rodrigues (Marcelinho):** Pro antigo, né?

**Vinicius Rodrigues:** Lembra que até no MDO era um dos um dos principais motivos que dava refluxo?

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** Então tem algum tem alguma coisa que obriga a UF ser a mesma do onde o cliente mora. Isso é uma regra. Agora, o motivo da regra eu não sei.

**Marcelo Rodrigues (Marcelinho):** Isso não, mas o que preocupa é a exceção.

**Vinicius Rodrigues:** Eh, sim.

**Marcelo Rodrigues (Marcelinho):** O que tá travando a gente aqui é essa exceção a regra. Porque que que eu tinha entendido lá no início, eu tinha entendido lá pelo quando o Ronaldo falou que a gente nem ia fazer essa atualização,

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** ia ficar parado, o Lid ia ficar lá decantando até terminar a transferência, porque se tá com diferença, a única opção que ele tem é fazer transferência. Eu tinha entendido que era a única opção, ou seja, ah, meu carro não tá na mesma UEF que o meu. Ah, e aí você vai ter que transferir para tua UF.

  
  

### **00:32:52**

  

**Marcelo Rodrigues (Marcelinho):** Era obrigatório fazer essa transferência. Entendido isso? Ia ficar o lead lá até esperar a transferência lá.

**Vinicius Rodrigues:** Угу.

**Marcelo Rodrigues (Marcelinho):** Yeah. Ah, não, desculpa, confundi.

**Luiz Morais:** Mas aí com certeza vai gerar dropof aí porque demora demais esse processo aí.

**Marcelo Rodrigues (Marcelinho):** É garantidor. Eu viajei. Não, eu esqueci disso.

**Luiz Morais:** O cara vai

**Marcelo Rodrigues (Marcelinho):** Eh, na verdade, o problema era do garantidor. É isso que eu confundi. Esse cenário é do garantidor. Quando não tá no nome do garantidor ainda, aí ele vai ficar esperando lá parada. É outra coisa. Esquece que eu falei.

**Vinicius Rodrigues:** É boa.

**Luiz Morais:** calcula logo pela UF de emplacamento e segue a vida assim. Seria mais fácil não?

**Vinicius Rodrigues:** É, deve ter, acho que a gente tem que ver isso com formalização, hein?

**Marcelo Rodrigues (Marcelinho):** Mhm.

**Vinicius Rodrigues:** deve ter algum motivo muito forte para isso, porque isso já é antigo, desde a estira antiga,

**Marcelo Rodrigues (Marcelinho):** Угу.

  
  

### **00:33:42**

  

**Vinicius Rodrigues:** ele já ele já tem essa tratativa. A diferença é que lá eh na na no MDO a precificação ela ela acontecia na na hora que a gente ia gerar o contrato. Então, não sei se você vai lembrar, Marcelinho, mas lá na abrinha de contrato, quando a gente clicava em gerar, reprficava aquela calculadora lá, ela ela era acionada. Então, pô, eu vou acatar essa última F que você definiu aqui. Então, lá eles tinham uma forma de corrigir. Aqui já não funciona bem assim, né? A gente eh já define a a precificação logo no início, não? E não faz esse recálculo automático antes de gerar o contrato. Boa. Mas acho que desse ponto, desse tema aqui, é isso, pessoal. Aí, Nai, eh, se precisar de alguma ajuda para para mim, para eu te confundir ainda mais sobre esse tema, é só me chamar, tá?

**Naionara Ramos De Maceda:** ter que fazer um bolão ali com todo mundo, né, para entender a regra.

**Vinicius Rodrigues:** Sim.

**Naionara Ramos De Maceda:** Mas beleza, eu vou parar o que eu tô fazendo aqui, que eu tava ajustando isso e ver a reunião, ver o que que resulta da reunião de patate,

**Vinicius Rodrigues:** Beleza, perfeito.

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Naionara Ramos De Maceda:** pessoal.

**Marcelo Rodrigues (Marcelinho):** Valeu, pessoal.

**Luiz Morais:** Valeu,

**Vinicius Rodrigues:** Valeu,

**Marcelo Rodrigues (Marcelinho):** Ча.

**Vinicius Rodrigues:** tchau. Então,

  
  

### **A transcrição foi encerrada após 00:35:08**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr