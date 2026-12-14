# **ð Observações**  

 ago. 17, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MTdUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1O6M0-PZE-pTieUzSBuUT-NSwmuxneYDV5sAVHi4JNtM/edit?usp=drive_web&tab=t.xlkra0tpef2v) 

  
  

### **Resumo**

Discussão sobre status de desenvolvimento técnico e alinhamento estratégico para novo fluxo de crédito automatizado.  
  
**Atualizações Técnicas e GitHub**  
Problemas no GitHub persistem com aumento de componentes afetados. O card 283 aguarda liberação para 10% dos usuários após ajustes de design.  
  
**Validação de Contratos Back-end**  
A validação de contratos prossegue com ajustes em campos e correções de bugs na função de reexecução. Back-end passará por testes para assegurar estabilidade.  
  
**Estratégia de Discovery Definida**  
O fluxo de perfil de crédito exige integração técnica complexa. Decidiu-se realizar alinhamento prévio com a diretoria e stakeholders antes da apresentação ao time.

  
  

### **Próximas etapas**

  - \[Natan Rodrigues De Oliveira\] Subir Ajuste: Subir ajuste de espaçamento em produção e liberar 10% de tráfego para teste.
  - \[Maicon Barbosa Fiuza\] Revisar Spike: Revisar comentário deixado no card do Spike e responder o Natan.
  - \[Maicon Barbosa Fiuza\] Finalizar Validação: Finalizar testes do ajuste de validação de campo e liberar para review do time.
  - \[Renata Dias Batista\] Corrigir Bug: Corrigir bug na funcionalidade de tentativa de reenvio de contrato e liberar para code review.
  - \[Renato Filippelli\] Validar Back End: Validar os novos passos do back end no período da tarde.
  - \[Guilherme Malinski\] Alinhar Fluxo: Agendar reunião com Renato e Henrique para alinhar o fluxo de crédito e a solução mapeada antes de levar ao time.
  - \[The group\] Realizar Treinamento: Concluir o treinamento de segurança do trabalho durante esta semana.

  
  

### **Detalhes**

  - **Situação do GitHub**: Natan Rodrigues De Oliveira informa que estão recebendo atualizações do GitHub indicando um aumento no número de componentes afetados, expressando preocupação com a persistência do problema ([00:01:59](https://docs.google.com/document/d/1O6M0-PZE-pTieUzSBuUT-NSwmuxneYDV5sAVHi4JNtM/edit?ouid=108913238464406425154#heading=h.zedqdus08cha)).
  - **Card 283 e Ajustes de Design**: Natan Rodrigues De Oliveira está retornando o card 283 para code review após realizar um ajuste no espaçamento entre textos, solicitado por João. Após a conclusão do review, Natan Rodrigues De Oliveira planeja subir a alteração para produção e liberar a funcionalidade para 10% dos usuários com o objetivo de monitorar o desempenho antes de expandir a liberação ([00:05:51](https://docs.google.com/document/d/1O6M0-PZE-pTieUzSBuUT-NSwmuxneYDV5sAVHi4JNtM/edit?ouid=108913238464406425154#heading=h.k459sfsfengc)).
  - **Atualização do Spike e Contratos**: Maicon Barbosa Fiuza comenta sobre o Spike, que recebeu alterações e aguarda a revisão de Natan Rodrigues De Oliveira. Quanto à parte de contratos, Maicon Barbosa Fiuza informa que a versão de validação foi subida na sexta-feira, mas que está realizando um ajuste solicitado por Jorge referente à validação de campo antes de liberar para o próximo code review ([00:07:36](https://docs.google.com/document/d/1O6M0-PZE-pTieUzSBuUT-NSwmuxneYDV5sAVHi4JNtM/edit?ouid=108913238464406425154#heading=h.78q7h6qjtn9m)).
  - **Correção de Bug no Pull Request de Contratos**: Renata Dias Batista informa que o pull request de contratos está pronto para review, embora o acesso ao GitHub tenha limitado a visualização. Renata Dias Batista identificou um bug relacionado à função de retry, onde o sistema não está retornando o erro 409 esperado, e está trabalhando na correção desse ponto antes de liberar para revisão ([00:08:43](https://docs.google.com/document/d/1O6M0-PZE-pTieUzSBuUT-NSwmuxneYDV5sAVHi4JNtM/edit?ouid=108913238464406425154#heading=h.oqnwnzlny16e)).
  - **Validação de Back-end**: Renato Filippelli planeja validar os novos passos do back-end durante o período da tarde, aproveitando uma agenda mais livre. Renato Filippelli e Renata Dias Batista conversam brevemente sobre a coordenação de possíveis correções encontradas durante esse processo ([00:09:50](https://docs.google.com/document/d/1O6M0-PZE-pTieUzSBuUT-NSwmuxneYDV5sAVHi4JNtM/edit?ouid=108913238464406425154#heading=h.bgtin7cmqgf)).
  - **Discovery do Perfil de Crédito Home**: Guilherme Malinski está mapeando o fluxo do primeiro perfil de contratação de crédito da casa. Guilherme Malinski destaca a complexidade do processo atual, onde analistas geram minutas de contratos manualmente, diferentemente do processo automatizado de auto equity. Guilherme Malinski está desenhando esse fluxo no Miro e busca orientação sobre como integrar a solução técnica, sugerindo a necessidade de envolver stakeholders como Aurélio e Ronaldo ([00:10:48](https://docs.google.com/document/d/1O6M0-PZE-pTieUzSBuUT-NSwmuxneYDV5sAVHi4JNtM/edit?ouid=108913238464406425154#heading=h.xjrcl6tj9ck)).
  - **Alinhamento da Estratégia de Discovery**: Renato Filippelli e Henrique Luiz Sousa sugerem que, antes de apresentar o tema ao time, é necessário realizar um alinhamento prévio com a diretoria e stakeholders para definir o cenário atual e os objetivos de curto prazo. Henrique Luiz Sousa propõe uma reunião específica entre Guilherme Malinski, Renato Filippelli, e o próprio Henrique Luiz Sousa para refinar o fluxo e os detalhes técnicos antes de uma discussão mais ampla com a equipe ([00:11:59](https://docs.google.com/document/d/1O6M0-PZE-pTieUzSBuUT-NSwmuxneYDV5sAVHi4JNtM/edit?ouid=108913238464406425154#heading=h.37ox9nekt0yy)).
  - **Treinamento de Segurança do Trabalho**: Henrique Luiz Sousa solicita que todas as pessoas presentes reservem um tempo para realizar o treinamento de segurança do trabalho que deve ocorrer nesta semana ([00:14:56](https://docs.google.com/document/d/1O6M0-PZE-pTieUzSBuUT-NSwmuxneYDV5sAVHi4JNtM/edit?ouid=108913238464406425154#heading=h.ebwa3u7tjgvb)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=G7HCILK10y2yNtf4D3GMDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 17, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:01:59**

  

**Renato Filippelli:** Угу.

**Maicon Barbosa Fiuza:** E aí, Renato? Beleza?

**Natan Rodrigues De Oliveira:** E aí, gente,

**Renato Filippelli:** Hello.

**Natan Rodrigues De Oliveira:** bom dia. Estão

**Maicon Barbosa Fiuza:** Não,

**Natan Rodrigues De Oliveira:** bem?

**Renato Filippelli:** Sì.

**Maicon Barbosa Fiuza:** certo, mano.

**Natan Rodrigues De Oliveira:** Certinho.

**Maicon Barbosa Fiuza:** Você

**Natan Rodrigues De Oliveira:** Ô, eu tô recebendo atualização.

**Renata Dias Batista:** M.

**Natan Rodrigues De Oliveira:** Cada vez tem mais componentes afetados, cara. tristeza.

**Renato Filippelli:** o quê?

**Natan Rodrigues De Oliveira:** Eh, eu tô tô recebendo a atualização do GitHub, né, pelos status lá. E a a cada nova atualização é mais componentes afetados.

**Renato Filippelli:** Hum.

**Natan Rodrigues De Oliveira:** Eu fico na expectativa de que resolveram, mas o problema tá

**Maicon Barbosa Fiuza:** não aguentou a chegar da da segunda-feira,

**Natan Rodrigues De Oliveira:** piorando.

**Maicon Barbosa Fiuza:** desmaiou ao vivo.

**Natan Rodrigues De Oliveira:** Ah, nenhum Git Humby tancou essa segunda-feira. Ai ai. Парампарампам. Miriam.

  
  

### **00:05:51**

  

**Natan Rodrigues De Oliveira:** Não.

**Guilherme Malinski:** E aí, galera? Bom

**Natan Rodrigues De Oliveira:** E aí,

**Renato Filippelli:** Oi,

**Maicon Barbosa Fiuza:** Bom dia,

**Guilherme Malinski:** dia,

**Renata Dias Batista:** Bom dia,

**Henrique Luiz Sousa:** Yeah.

**Natan Rodrigues De Oliveira:** Só para começar, né? Vou puxar aqui. Cadê o gira?

**Henrique Luiz Sousa:** E aí, gente, bom dia.

**Natan Rodrigues De Oliveira:** Bom

**Renato Filippelli:** Bom dia,

**Henrique Luiz Sousa:** Ja.

**Maicon Barbosa Fiuza:** Bom dia,

**Natan Rodrigues De Oliveira:** dia.

**Renato Filippelli:** M.

**Natan Rodrigues De Oliveira:** Beleza. Eh, começando comigo, tá? Esse esse cara aqui, gente, eh, tem um ajuste para fazer. Eu vou voltar até o 283 para code review. Tô usando esse card aqui. Eh, tem um ajuste para fazer que o João, designer de consignado, notou ali, mas é uma coisa bem simples, é só um espaçamento entre textos ali. Eh, aí assim que o GitHub voltar, que o pessoal conseguir fazer o code review, eu subo em produção e já ligo 10% ali pra gente ver se tá tudo certinho, tá?

  
  

### **00:07:36**

  

**Natan Rodrigues De Oliveira:** Com a assinatura em tela. Eh, estando tudo certinho, a gente conversa em conjunto aqui para ver de subir essa porcentagem ao longo da semana, tudo bem? Mas esse cara aqui já tá todo em produção, com exceção dessa desse ajuste que é bem pequeno e eu libero hoje. Beleza, Maicon quer comentar

**Maicon Barbosa Fiuza:** Boa,

**Natan Rodrigues De Oliveira:** aí.

**Maicon Barbosa Fiuza:** boa, boa. Tem um do Spike ali, eu mandei ali no canal de novo, acho que teve algumas alterações. Eu vi que tu deixou até um comentário lá, Natan. Eu já vou dar uma revisada lá. Eu já lhe respondo por lá mesmo. Aí o do asset ali, né? Eu consegui subir aquele que tá em validation ali na sexta no banquinho. O pessoal ajudou ali no code review e eu abri agora de manhã para review ali a parte do Contracts que é o envio desse campo, né? E tô terminando de testar ali, mas já já testei com sucesso ali já no banquinho, né? Só tô fazendo um ajuste que o Jorge tinha pedido de validação ali do campo.

  
  

### **00:08:43**

  

**Maicon Barbosa Fiuza:** Aí vou liberar paraa review lá também da parte do banquinho, né? Aí já fica pronto esse esse cara.

**Natan Rodrigues De Oliveira:** Beleza. que para Ren Put. aqui paraa Renata R. Manda

**Renata Dias Batista:** Eh, esse aí tá para Code Review.

**Natan Rodrigues De Oliveira:** aí.

**Renata Dias Batista:** Eh, ele tava, o P já tava aberto, mas tava em draft ainda. E aí eu já liberei hoje para, né, logo hoje pra galera dar uma olhada que o Kit Rob não tá deixando ninguém olhar. Eh, e aí falta olhar. Então eu testei, eh, tava tudo OK. Eu só achei um bug aqui que eu tô corrigindo, que é na questão do retry na hora de de fazer o o é de tentar de novo, né? O contract eh ele não tá caindo lá no 409 que a gente já tinha colocado lá como default, mas já tô corrigindo esse aí também. E já já eu libero também para code review.

**Natan Rodrigues De Oliveira:** Beleza. E agora, Renato? Não esqueci de você dessa vez. Manda aí,

  
  

### **00:09:50**

  

**Renato Filippelli:** Boa. Eh,

**Natan Rodrigues De Oliveira:** mano.

**Renato Filippelli:** eu vou validar essa parte do back endos novos steps. É, não consegui ver semana passada. A ideia é conseguir agora de tarde. É, de tarde a minha agenda tá mais tranquila. Aí rei, não sei se você conseguiu eh fazer algum teste.

**Natan Rodrigues De Oliveira:** Beleza.

**Renata Dias Batista:** Então,

**Renato Filippelli:** Depois você me passa alguma coisa se deu se você acha algum algum

**Renata Dias Batista:** tá, o que eu achei foi só isso,

**Renato Filippelli:** ponto.

**Renata Dias Batista:** mas eu já tô corrigindo ali, eh, que também precisava mexer no nos outros lugares, mas eu converso com você ali direitinho. M.

**Renato Filippelli:** Beleza,

**Natan Rodrigues De Oliveira:** Fechou. Eh, debord. Parece que é isso,

**Renato Filippelli:** valeu.

**Natan Rodrigues De Oliveira:** gente. algum comentário, algum ponto

**Guilherme Malinski:** Boa. Eu tô com uma dúvida só. Eh, eu f eu tô fazendo um desenho lá paraa home já do primeiro perfil que a gente achou, que é o de primeira contratação de de crédito com a casa.

  
  

### **00:10:48**

  

**Guilherme Malinski:** Eu vou mapear o de top lá também, que parece que é mais simples, mas eu tô com dúvida em como que a gente pode aí pedindo uma ajuda aqui de como que a gente consegue organizar para tentar passar o contrax lá por home. A gente tem a gente a gente que puxa o spike do nosso lado sobre a arquitetura que eles têm lá para ver aonde que a gente consegue, não sei, sabe? Eu eu mapei lá, eles usam muitas coisas lá para fazer os contratos. Eu tô desenhando tudo aqui no Miro para ficar mais fácil de enxergar. Devo puxar na agenda de terça ali para mostrar para vocês também como que é o fluxo deles, mas em resumo são os próprios analistas que geram a minuta final do contrato manualmente. É muito louco assim, sabe? A em autoe equity a gente já tem as minutas pré-definidas e aí são preenchidas as variáveis do contrato, né? Operação de crédito, parcela, tudo isso lá em home, eles que incluem cláusulas manualmente na operação a depender do caso, sabe? E aí gera uma final lá, uma minuta final, que é essa que eles gera um contrato. Só que lá eles têm muitas outras coisa, sabe? E eu não sei se eles teriam como apoiar a gente lá, dado que eles estão olhando só paraa KLO lá em home, né?

  
  

### **00:11:59**

  

**Guilherme Malinski:** Yeah. Home, Alta, Autofim, eles estão numa estrutura mais cató, eles têm sim um espaço para jornada de inovação lá, mas é uma, tem que priorizar, sabe? E aí eu tô indo mais pelo que o Aurélio sugeriu da gente tentar mapear algum perfil Ronaldo trouxe pra gente também um perfil mais simples que eu acho que é o top mesmo, falando com as meninas ali na sexta. E aí eu só não sei como que dá para organizar pra gente começar a olhar para lá, sabe? É mais um pedido de ajuda aí. Fala aí,

**Renato Filippelli:** Gui,

**Guilherme Malinski:** Renato.

**Renato Filippelli:** stakeholders e talvez mais os a diretoria pra gente alinhar meu ponto de vista antes de vir pro time, mas a gente entendeu o fluxo e se a gente tá no caminho certo ali,

**Guilherme Malinski:** Tá

**Renato Filippelli:** acho que o Aelia consegue ajudar bastante nessa parte. Eu também, mas é, eu ainda acho muito cru pra gente tentar trazer alguma coisa para cá.

**Guilherme Malinski:** boa.

**Renato Filippelli:** A gente precisa entender o cenário atual e versus o que que a gente vai tentar fazer a curto prazo para ver se a gente, qual desenho a gente sugere, sabe? que não envolve só contra senão o Ronaldo também acho que vale a gente participar

  
  

### **00:12:56**

  

**Guilherme Malinski:** Tá boa.

**Renato Filippelli:** mais nesse fórum minha sugestão.

**Guilherme Malinski:** Acho aí,

**Renato Filippelli:** Não sei se o Henrique tem uma visão

**Henrique Luiz Sousa:** Jo.

**Renato Filippelli:** diferente.

**Guilherme Malinski:** você acha que nesse mesmo fórum eu tenho que trazer alguém de home lá também para ajudar a

**Renato Filippelli:** É, se tiver dúvidas no processo de como é hoje,

**Guilherme Malinski:** gente?

**Renato Filippelli:** entendo que sim, mas acho que nesse momento é melhor ter a galera porque é bem novo o tema assim, né?

**Guilherme Malinski:** Uhum.

**Renato Filippelli:** Vamos dizer.

**Guilherme Malinski:** Isso. E aí, um dev, alguém de negócio. Ó, eu traria o Ronaldo na agenda, que o Ronaldo tem bastante contexto técnico lá. Ele ele é o único que acompanhou todas as evoluções da esteira de home. Ele sabe bastante lá. E eu traria alguém de negócio para discussão, sabe? Pra gente mapear as esteiras lá. Eu já tô desenhando isso no Miro, toda etapa que o analista faz lá. Hoje eu tenho uma agenda só paraa etapa de assinatura, que daí é outro outro time que cuida, que aí eu entendo que é só o finalzinho ali da esteira, mas eu vou entender lá também.

  
  

### **00:13:54**

  

**Guilherme Malinski:** Vou desenhar isso no Miro. Eu eu quero apresentar na terça ali aí com a Aurélio participando também para ajudar a gente a mapear algum outro fluxo que eu não enxerguei ali,

**Renato Filippelli:** Mas na terça,

**Guilherme Malinski:** só pra gente nessa que a gente tem de refinamento,

**Renato Filippelli:** qual agenda, Gu? Desculpa,

**Guilherme Malinski:** discovery,

**Renato Filippelli:** cara. Para mim é etapa antes,

**Guilherme Malinski:** pré-refinho.

**Renato Filippelli:** mano. Acho muito muito macro a gente trazer pro time já isso,

**Guilherme Malinski:** Não, mas é discovery,

**Renato Filippelli:** sabe?

**Guilherme Malinski:** pô, na agenda de terça. Essa agenda aqui é para discovery também, não é?

**Renato Filippelli:** Se tiver de fato mais evoluído a parte de de negócio, sabe? Acho que a gente tem caminhos para seguir antes ainda. Mas deixa o Henrique falar aí. Vamos ver se eu tô viajando muito.

**Henrique Luiz Sousa:** Boa. Então, eh, com relação a a à sugestão do Renato da gente puxar uma agenda antes ali stakeholders e bater um papo com Aurélio, Ronaldo, faz sentido. Acho que a gente pode puxar uma primeiro, ô Gui, eh, entre, não sei, você, eu e o e o Renato aí, mas para pra gente tentar ver como que encaixa antes de trazer pro time.

  
  

### **00:14:56**

  

**Guilherme Malinski:** M.

**Henrique Luiz Sousa:** É, acho que faz sentido. a gente explorar um pouquinho essa linha do fluxo de top que você comentou, né? Eh, você já tá com uma visão, se você já tá com a visão completa ali de como funciona e e do de todos os processos que executa, né? Acho que dá eh, compensa a gente já fazer uma uma rodada de validação e refinar um pouco melhor para trazer depois pro pro time já mais mais bem desenhada a solução.

**Guilherme Malinski:** Fecha

**Henrique Luiz Sousa:** Mas se você é se você sentir que precisa de apoio ainda para entender como isso se encaixaria dentro do contexto do time, né? Eh, por exemplo, sei lá, ah, tem eh o perfil de top precisa, qual parte de contracts ele precisaria interagir, sei lá, com a nossa PI, com com a API de contrato ela atenderia, precisaria de alguma coisa nova? Detalhes mais técnicos, se você tiver essa necessidade, vale puxar uma agenda eh com com a gente também para para discutir, tá? E aí pode trazer o time também para trazer para dividir um pouco dessa visão, mas eu refinaria um pouquinho melhor no começo aí para antes de trazer para cá.

**Guilherme Malinski:** Não. Beleza. Então eu vou marcar essa com vocês que daí eu consigo mostrar ali para vocês. Aí vocês vão me ajudando. Então no que eu mapei, tá?

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Antes de levar aqui pra galera também. Fechou?

**Henrique Luiz Sousa:** Beleza.

**Guilherme Malinski:** Beleza. Acho que é isso, galera, do meu lado aqui.

**Henrique Luiz Sousa:** Bom, eu tenho um ponto rápido. Eh, a gente tem um treinamento essa semana de segurança do trabalho, né? Então, reservem um tempinho aí para matar esse esse treinamento quanto antes.

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** Boa. Alguém tem mais algum ponto? Não. Então, valeu, gente. Bom, bom almoço. Boa semana para todos.

**Natan Rodrigues De Oliveira:** Valeu, gente.

**Henrique Luiz Sousa:** Valeu,

**Erika Miwa Takahama:** Valeu,

**Natan Rodrigues De Oliveira:** Abraço.

**Erika Miwa Takahama:** pessoal.

**Renata Dias Batista:** Tem mais.

**Maicon Barbosa Fiuza:** Valeu,

**Renato Filippelli:** Valeu,

  
  

### **A transcrição foi encerrada após 00:17:11**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr