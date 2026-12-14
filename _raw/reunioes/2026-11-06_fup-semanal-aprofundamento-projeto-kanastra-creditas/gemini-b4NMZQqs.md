# **ð Observações**  

 nov. 6, 2026

## **FUP semanal - Aprofundamento projeto Kanastra-Creditas**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com) [Erica De Goes Stols](mailto:erica.stols@creditas.com) <thiago.caetano@kanastra.com.br> [Ana Lucia](mailto:ana.lucia@creditas.com) [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Lucas Giampietri](mailto:lucas.giampietri@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Rafael Macedo](mailto:rafael.macedo@creditas.com) <manuel.netto@kanastra.com.br> <daniel.bastos@kanastra.com.br> [~~Kaique Alves~~](mailto:kaique.alves@creditas.com) [~~Maria Cazorla~~](mailto:maria.cazorla@creditas.com) [~~Marcos Masuchi~~](mailto:marcos.masuchi@creditas.com)

Anexos [FUP semanal - Aprofundamento projeto Kanastra-Creditas](https://calendar.google.com/calendar/event?eid=bzJyODA0bzY5ZGJxMjN0NnU0NGtvM2kzcjJfMjAyNjExMDZUMTczMDAwWiBlcmljYS5zdG9sc0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1QtTYkWXchEtKgRf9JuryiFzPJ3W6HFyTj6Db4NMZQqs/edit?usp=drive_web&tab=t.u39x3aut5q0u) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1a8Twi52yB5SlGBZZLPN057Mr9XnHBV8isXKjzBbLwDQ/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Confirmação do lote e parametrização de envios com validação de dados.  
  
**Confirmação do Lote Auto 10**  
Lote Auto 10 confirmado para segunda-feira após testes. Envio simultâneo de compras e vendas definido.  
  
**Validação de CNPJ e CPF**  
Falhas no Orchestrator exigem preenchimento obrigatório de CPF ou CNPJ. Campos serão fornecidos para validação.  
  
**Atualização de Contratos Banguelas**  
Desmarcação postergada por impedimento técnico no estoque. Canal no Slack e planilha adotados para reversão.

  
  

### **Decisões**

## **Alinhada**

  - **Confirmação de virada do auto 10 para segunda-feira** Ficou acordado que o lote 'auto 10' será virado na próxima segunda-feira, após validação do estoque e fluxo.
  - **Envio simultâneo de informações de baixa e sessão** Ficou decidido que as informações de baixa de venda e de sessão serão enviadas ao mesmo tempo no mesmo intervalo, mantendo o fluxo atual e caindo a prioridade do ajuste parametrizado separado.
  - **Obrigatoriedade de preenchimento de campos no CNAB** Ficou acordado que o time do Rafa preencherá os campos de CNPJ/CPF do sacado nos CNABs conforme a nova exigência do orquestrador do sistema.
  - **Criação de canal específico no Slack para banguelas** Ficou decidido criar um canal dedicado no Slack para o acompanhamento e controle das marcações de banguelas.
  - **Implementação de planilha de substituição para reversão** Ficou acordado que o time de operações fará um teste na segunda-feira utilizando uma planilha de substituição para realizar a reversão de banguelas.
  - **Organização de prioridades para demandas de CERC** Ficou acordado que o time do Rafa organizará e enviará na segunda-feira as demandas de CERC e reaberturas estruturadas por ordem de prioridade.

  
  

### **Próximas etapas**

  - \[Thiago Caetano\] Comunicar status do Stock 10: Informar se o processamento do Stock 10 foi bem-sucedido até a manhã de segunda-feira.
  - \[Renata\] Submeter teste CERC: Realizar o envio de um teste no início da segunda-feira para validar os ajustes feitos no sistema.
  - \[Thiago Caetano\] Processar marcações de banguelas: Direcionar a equipe para realizar as marcações e desmarcações de banguelas conforme os lotes recebidos.
  - \[Rafael Macedo\] Criar canal de comunicação: Configurar um canal no Slack com Sara, Jéssica e Alexandre para centralizar os temas sobre banguelas.
  - \[Thiago Caetano\] Validar reversão de banguelas: Realizar o teste de substituição na segunda-feira e, caso funcione, explicar o processo para a equipe.
  - \[Rafael Macedo\] Priorizar demandas de CERC: Organizar as solicitações de CERC por prioridade e valor, enviando o plano consolidado na segunda-feira.
  - \[Rafael Macedo\] Organizar reabertura de contratos: Iniciar um novo tópico de discussão para centralizar e padronizar o processo de reabertura de contratos.
  - \[Rafael Macedo\] Validar contratos: Validar contratos de reativação contra a base de dados bloqueada anteriormente por Thiago.
  - \[Rafael Macedo\] Organizar temas: Separar os contratos de reabertura entre aqueles que existem no sistema e os que não existem para seguir com o fluxo normal de reativação.
  - \[Rafael Macedo\] Alinhar fluxo PD: Alinhar o fluxo de PD com o time de Thiago.

  
  

### **Detalhes**

**Confirmação do Lote Auto 10**: Thiago Caetano informou que o lote Auto 10 está confirmado para a próxima segunda-feira, após testes de estresse bem-sucedidos realizados com a colaboração de Miguel. Elisa Basbaum De Souza Vieira solicitou que qualquer problema de estoque seja comunicado o mais cedo possível para evitar reprocessamentos e permitir a virada de chave antes do início do expediente da equipe de Rafael Macedo. Thiago Caetano comprometeu-se a enviar uma posição até o final da noite ou na manhã seguinte sobre o status do script. Além disso, Elisa Basbaum De Souza Vieira lembrou que as informações de baixa de venda e sessão serão enviadas em intervalo curto e de forma sequencial.

-----

**Parametrização do Envio de Compras e Vendas**: Thiago Caetano questionou se a prioridade de parametrizar o envio de compras apenas após a oferta de vendas seria reduzida. Elisa Basbaum De Souza Vieira explicou que aguardar esse status aumentaria significativamente o esforço de desenvolvimento, visto que o sistema não armazena as informações do payload, optando por enviar as informações simultaneamente a partir do input da equipe de Rafael Macedo. Thiago Caetano concordou que o formato funcionará adequadamente, decidindo priorizar um ajuste posterior apenas se surgirem problemas operacionais.

-----

**Validação de CNPJ e CPF em Kinabs no Novo Sistema**: Thiago Caetano relatou que, ao testar a parametrização de kinabs no novo sistema Orchestrator, houve falhas porque o sistema exige o preenchimento do CPF ou CNPJ do sacado, diferentemente do sistema legado que ignorava o campo preenchido ou vazio. Rafael Macedo esclareceu que a ausência de preenchimento em alguns casos manuais ocorria para economizar consultas e agilizar o processo pela equipe, mas concordou em fornecer os campos obrigatórios para que a equipe de Rafael Macedo realize o preenchimento, enquanto a equipe técnica implementa a validação temporária.

-----

**Feedback sobre o Processo de Renegociação**: Thiago Caetano pediu um panorama sobre as mudanças no fluxo de renegociação para analisar pendências e legados na semana seguinte. Rafael Macedo e Elisa Basbaum De Souza Vieira indicaram que não acompanham a operação diária de novos casos, mas confirmaram que os retornos da API estão funcionando corretamente, sem erros inesperados além dos problemas previstos de estoque.

-----

**Atualização e Reversão de Contratos Banguelas**: Rafael Macedo apontou falhas na atualização e desmarcação semanal de contratos banguelas, citando cobranças da equipe de Lucas. Thiago Caetano explicou que a desmarcação foi postergada para priorizar balanços e detalhou um impedimento técnico: a marcação altera a regra de provisão para devedores duvidosos sem data de referência, gerando distorções históricas no estoque em caso de retrocessamentos. Para resolver, Thiago Caetano propôs criar um canal específico no Slack com a participação de Sara, Jéssica, Alexandre, Rafael Macedo e Thiago Caetano, além de adotar uma planilha de substituição para garantir autonomia na reversão por parte da equipe de Rafael Macedo, com testes previstos para segunda-feira. Thiago Caetano também sugeriu a criação de uma coluna binária (sim/não) para identificar banguelas no sistema.

-----

**Consulta e Divergências de Registros na CERC**: Rafael Macedo constatou que os lotes Auto 10 e Auto 11 ainda não apareciam disponíveis para consulta no cockpit da CERC. Em relação aos contratos desconciliados ou sem registro reportados pela equipe de Lê, Thiago Caetano pontuou a necessidade de uma ordem de prioridade devido ao alto volume de planilhas imprecisas enviadas, o que consome tempo de validação técnica. Rafael Macedo comprometeu-se a organizar e categorizar os temas por ordem de valor e vencimento, enviando uma demanda centralizada na segunda-feira. Adicionalmente, discutiu-se a ocorrência de sessões sem CERC, cujo registro depende de comandos via API da equipe de tecnologia.

-----

**Reabertura de Contratos e Ajustes do Sistema**: Rafael Macedo levantou o tema de reabertura de contratos divergentes ou ausentes no estoque, mencionando um volume expressivo de 869 contratos no Tempus 2 e 6 no Tempus 4. Thiago Caetano relatou ter barrado uma reativação de R$ 14 milhões solicitada anteriormente por falta de validação robusta. Rafael Macedo concordou em centralizar os temas de CERC, reabertura e fluxo de provisão para devedores duvidosos em um novo canal de comunicação para recomeçar o processo de alinhamento. Por fim, Elisa Basbaum De Souza Vieira avisou que a correção da data da IDT já foi aplicada em produção, permitindo que a equipe de Pedro Nogueira receba os campos personalizados corretamente nas novas sessões.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=qIWZNFaJePNyzJu5OajzDxIWOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 6, 2026

## **FUP semanal - Aprofundamento projeto Kanastra-Creditas - Transcrição**

### **00:00:36**

  

**Thiago Caetano:** Hello.

**Rafael Macedo:** Alô,

**Elisa Basbaum De Souza Vieira:** Oh.

**Thiago Caetano:** E aí, beleza?

**Rafael Macedo:** tudo certo com você?

**Thiago Caetano:** Imagino que deva ser um sinal bom quantidade de pessoas nesse sol diminuindo ao longo do tempo.

**Rafael Macedo:** Cara, meu meu meu objetivo aqui é conseguir diminuir os fóruns, viu? Número de fóruns, número de pessoas.

**Thiago Caetano:** Tô com você.

**pedro nogueira:** Fala pessoal,

**Rafael Macedo:** E aí, Pedrão? Boa limpar.

**pedro nogueira:** vocês o cachorrinho del aí graça.

**Thiago Caetano:** Gracinha bonitinho,

**Elisa Basbaum De Souza Vieira:** É amora normalmente é

**Thiago Caetano:** cara. Você é cachorro de filme. Você é cachorro de filme.

**Elisa Basbaum De Souza Vieira:** o igual do máscara, só que ela tem pelo.

**Thiago Caetano:** É verdade.

**pedro nogueira:** Verdade.

**Thiago Caetano:** Sabia que eu já tinha visto.

**Elisa Basbaum De Souza Vieira:** Normalmente ela tá aqui, só que vocês não estão vendo que ela tá no meu colo.

**pedro nogueira:** Apoio emocional. M.

**Thiago Caetano:** Boa.

**pedro nogueira:** Não.

**Elisa Basbaum De Souza Vieira:** Exato.

**Thiago Caetano:** Eu acho que o nosso lado hoje é só a gente, tá?

  
  

### **00:01:52**

  

**Thiago Caetano:** Não sei se iss quer esperar alguém entrar aí para pensar.

**Elisa Basbaum De Souza Vieira:** No nosso não sei se a a Érica confirmou, mas acho que ela não deve vir não, né, Rafa?

**Rafael Macedo:** Acho que dá para começando. M.

**Elisa Basbaum De Souza Vieira:** Boa. Eh, eu vi ali que você marcou, né, Thiago, que aí auto 10 tá confirmado para segunda-feira, certo?

**Thiago Caetano:** Boa. A gente tava em em em contato com o Miguel lá. Eles subiram um lote bem maior hoje para testar, fazer meio que um stress teste ali, passou 100% de contratando. Eh, eu acho que não tem que não impedimento, não vejo nenhum risco aqui de tombar o fundo hoje, não, tá? Stock tá validado e o fluxo para tá validado. Então é só seguir mesmo

**Elisa Basbaum De Souza Vieira:** Tá aí. Se vocês encontrarem igual das outras vezes, algum problema daquela questão de estoque, qualquer coisa do gênero, vocês conseguem avisar o quanto antes, por favor?

**Thiago Caetano:** com certeza.

**Elisa Basbaum De Souza Vieira:** E quanto antes, desculpa,

  
  

### **00:02:52**

  

**Thiago Caetano:** Mas a mas aqui não deve acontecer aquele problema de tempos porque não

**Elisa Basbaum De Souza Vieira:** pode falar.

**Thiago Caetano:** nunca teve incorporação e é cara acho que quase nunca ou nunca né Raf vai comprar um comprar acho já foi dele mesmo.

**Elisa Basbaum De Souza Vieira:** Mhm.

**Thiago Caetano:** passa por outro.

**Rafael Macedo:** Nem deveria acontecer isso,

**Elisa Basbaum De Souza Vieira:** Tá,

**Rafael Macedo:** viu?

**Elisa Basbaum De Souza Vieira:** tá. Não, só para na segunda, porque quanto antes a gente souber que está funcional, mais cedo a gente consegue ligar aqui, enfim, mais cedo a gente consegue andar com as outras coisas, tá?

**Thiago Caetano:** Eu não sei quanto tempo o script tá levando, mas se, cara, se até o fim da noite tiver finalizado, a gente manda hoje ainda, senão amanhã cedo eu já mando lá se deu certo ou não, tá?

**Elisa Basbaum De Souza Vieira:** Tá bom. É chato.

**Rafael Macedo:** Amanhã cedo mesmo.

**Thiago Caetano:** É só para não, eu não sei se vocês t que configurar com um tempo antes. Aí a próxima segunda virada de de chave aí do lado de vocês,

  
  

### **00:03:53**

  

**Rafael Macedo:** Entendi.

**Thiago Caetano:** é algo rápido.

**Elisa Basbaum De Souza Vieira:** É, é rápido, mas é que quanto antes a gente sabe, menos a gente tem que reprocessar coisa, menos a gente tem que fazer, porque se a gente consegue subir a chave antes do time do Rafa começar a trabalhar, é melhor. Se a gente esperar ali pras 9:30, 10 horas, aí já começa, enfim,

**Thiago Caetano:** Entendi.

**Elisa Basbaum De Souza Vieira:** tem muita coisa que já aconteceu que deveríamos já ter visto e mandado mais tarde, entendeu?

**Thiago Caetano:** Perfeito. Eu te aviso assim, tá? M.

**Elisa Basbaum De Souza Vieira:** Tá? Eh, aí sobre o assunto da sessão de ontem, final do dia, a gente começou a desenvolver já os ajustes aqui. A gente vai fazer aquilo que a gente falou, a gente vai mandar as duas informações ao mesmo tempo, então tanto da baixa da venda quanto da sessão, obviamente uma primeiro da outra, mas elas vão ser no intervalo bem curto entre elas, tá?

  
  

### **00:04:49**

  

**Elisa Basbaum De Souza Vieira:** E aí vocês lidam do lado de vocês e depois a gente só ouve os retornos.

**Thiago Caetano:** Perfeito. Aquela questão do parametrizar para enviar da compras só depois que o da venda ofertou, isso vai cair prioridade aí do lado de vocês, né? Eu entendo que do jeito que vocês estão dizendo vai funcionar bem,

**Elisa Basbaum De Souza Vieira:** É,

**Thiago Caetano:** mas o cenário dela que seria aqui.

**Elisa Basbaum De Souza Vieira:** é que se a gente esperar um status pra gente, o desenvolvimento aumenta muito mais. Eu digo pelas informações,

**Thiago Caetano:** Entendi.

**Elisa Basbaum De Souza Vieira:** porque o payload que a gente vai mandar, a gente não guarda a informação dele. Então a gente mandaria mesmas informações ao mesmo tempo a partir do input do time do Rafa. Então, ontem quando a gente começou a fazer esse refinamento, eh, como a gente já tá com as coisas em produção e aí seria um ajuste, a gente basicamente pegaria um negócio que tá feito assim e faria assim, eh, não é tão simples.

  
  

### **00:05:41**

  

**Elisa Basbaum De Souza Vieira:** E aí, como a gente tem um prazo relativamente curto, já que já estão funcionando, se a gente seguir dessa forma é melhor, tá? Aí eu acho que a gente coloca dessa forma, se a gente entender que está dando algum problema, aí a gente entende aqui e aí e aí prioriza esse ajuste, tá?

**Thiago Caetano:** Show. Acho que vai funcionar bem.

**Elisa Basbaum De Souza Vieira:** Beleza?

**Thiago Caetano:** Isso foi comprar. Eu falei hoje com a Renata mais cedo, Elisa. Eh, aí eu queria até trazer um para vocês. Ontem eu mandei lá no canal que a gente parametrizou todos os fundos para receber eh os kinabs e os códigos que estavam parametrizados no sistema antigo. Aí à noite eu falei: "Cara, vamos fazer um teste aqui. Eu peguei um qualquer lá, pedi pro pra Sara do time do Rafa me enviar um exemplo e não deu certo, tá? Eh, aí ontem à noite a gente estava entendendo por que não deu certo. Eh, o orchestrator, que é o sistema novo, ele faz algumas validações que o sistema legado não fazia.

  
  

### **00:06:46**

  

**Thiago Caetano:** Por exemplo, aí, Rafa, eu queria até entender com você o porquê disso. Tem alguns quabs que vocês mandam que vocês enviam o CNPJ do sacado, CPF, CNPJ, enfim, pegar 100% CPF. Eh, e tem alguns que não no sistema antigo, se esse campo estava preenchido, ele lia e guardava e se não, ele ignorava. O sistema novo não existe essa configuração, essa lógica. É o que eles estão criando hoje para vocês conseguir subir os quines, tá? Eh, hoje ele só consegue ler se vem vazio, ele barra. Foi o que aconteceu ontem quando a gente subiu o teste. Aí, Rafa, eu queria entender por que por que que é assim do lado de vocês. Não tô falando que é errado, tá? Só para eu entender mais, para eu dar contexto pro pessoal aqui, porque eles me questionaram.

**Rafael Macedo:** Contexto bem direto, viu Tia? É trabalho parado pela metade, tá bom? assim,

**Thiago Caetano:** О.

**Rafael Macedo:** se processou 100 e para eu avançar, eu rodo uma query a menos para trazer os dados do cliente.

  
  

### **00:07:47**

  

**Rafael Macedo:** Simplesmente assim, eu poderia contar uma história mais bonita, não gerador tem isso não. Provavelmente são geradores que cada um tem aqui do time e aí alguns perceberam que rodava 100 e acabou deixando 100, sem ter que preencher. Tá bom,

**Thiago Caetano:** Ah,

**Rafael Macedo:** mas se tiver que ser preenchido,

**Thiago Caetano:** eu acho que era mais uma achei que era mais uma questão de produto,

**Rafael Macedo:** não,

**Thiago Caetano:** tipo de produto diferente do lado de você.

**Rafael Macedo:** não, porque esses casos ali normalmente são quando o time gera na mão, né? Então assim, o que vem do sistema da Elisa vai est completo. Às vezes quando o time vai fazer um manualmente, putz, não preciso do dado, não é obrigatório, então não vou rodar essa quer para pulverizar o dado. E eles mandam sim, tá bom? Mas se for obrigatório, só manda pra gente quais são todos os campos que devem ser preenchidos, a gente preenche.

**Thiago Caetano:** É, eu liberei pro pessoal ontem à noite deles desenvolverem isso. Eles falou que não achava que ia ser algo eh demorado, que hoje ia finalizar, porque já existia no sistema antigo.

  
  

### **00:08:39**

  

**Rafael Macedo:** Tá bom.

**Thiago Caetano:** Eh, se não der certo, que eu acho que vai dar, aí eu falo para eles, falo: "Turma, aí eu volto com você". Falou: "Pessoal, agora vocês precisam sempre sendo os queinados mandar esses campos aqui. Em alguns casos vocês não mandavam no sistema legado." Aí eu entendo que vocês conseguem adicionar ele lá de vocês também,

**Rafael Macedo:** Sim, sim.

**Thiago Caetano:** né?

**Rafael Macedo:** É super tranquilo, viu? Bem tranquilo mesmo.

**Thiago Caetano:** Não, fechou. Então, menos mal do que eu tava esperando.

**Elisa Basbaum De Souza Vieira:** É, e lembrando que é temporário também, né? É só a gente até a gente adicionar ali decisão judicial os tipos para paraa

**Thiago Caetano:** É, mas a questão do legado também,

**Elisa Basbaum De Souza Vieira:** Renata conseguir.

**Thiago Caetano:** ele eu não sei como é que é ir para vocês, mas na minha cabeça o ajuste legado ele é mais rápido. Se a gente for analisando, enviando e vocês for forem mandando os finários,

**Elisa Basbaum De Souza Vieira:** Ah, é que sim,

**Thiago Caetano:** sabe?

**Elisa Basbaum De Souza Vieira:** é que eu achei que estava falando do os de decisão judicial ali do time da R,

  
  

### **00:09:33**

  

**Thiago Caetano:** É, é tudo que nada.

**Elisa Basbaum De Souza Vieira:** o legado. Ah, é. Tá, tá.

**Thiago Caetano:** Tava falando de tudo que é que

**Elisa Basbaum De Souza Vieira:** Ah, tá. Eu achei que era alguns tipos de aqui. A, a gente falou de tanta coisa aqui esses últimos dias.

**Thiago Caetano:** não, eu só aproveitei que eu falei da Renata porque eu falei isso para ela mais cedo,

**Elisa Basbaum De Souza Vieira:** Bom.

**Thiago Caetano:** tá?

**Elisa Basbaum De Souza Vieira:** Ah, tá. Tá bom.

**Thiago Caetano:** Eu eu pedi para inclusive na segunda ela já subir um teste cedo para ver se o se o ajuste aqui vai ter dado certo. Eu

**Elisa Basbaum De Souza Vieira:** Tá bom. É. E aí o de retomada eu entendi que está tudo certo. Ela que fez confusão ali, o time delas foi sem querer, usaram uma ferramenta antiga e por isso que a baixa foi errada.

  
  

### **00:10:06**

  

**Elisa Basbaum De Souza Vieira:** Então a baixa tá certa. Eh, eu acho que de pendências, eu acho que a gente tinha só isso, né?

**Thiago Caetano:** eu queria perguntar, eu confesso que eu não tô não tô tendo tempo essa semana suficiente para entrar tanto no detalhe da das operações dos fundos.

**Elisa Basbaum De Souza Vieira:** Так.

**Thiago Caetano:** Eu queria só ver assim se vocês têm algum feeling do que mudou no processo de renegociação, que vai ser um dos meus focos semana que vem, vai ser analisar tudo que tá pendente, ver como que a gente envia os legados, ver se tem alguma melhoria já de curto prazo que tem ser feita no fluxo. Vocês sentiram aí que os envios a partir do tombamento melhoraram, se os retornos estão feitos. Queria um feedbackzão assim para eu levar pra turma. M.

**Elisa Basbaum De Souza Vieira:** V falar, Rafa.

**Rafael Macedo:** Eu eu não tô acompanhando ele, então eu não sei sobre como que tá as renegs nos envios.

**Elisa Basbaum De Souza Vieira:** É, eu não sei do dia a dia as novas, mas as antigas a gente tá conseguindo ajustar.

  
  

### **00:11:14**

  

**Elisa Basbaum De Souza Vieira:** Mas eu acho que a gente vai ter que pegar um feedback ali com a com a Jéssica e o time dela,

**Thiago Caetano:** Não,

**Elisa Basbaum De Souza Vieira:** que eu também não acompanho o dia a dia operacional,

**Thiago Caetano:** tranquilo.

**Elisa Basbaum De Souza Vieira:** só acompanho quando dá problema, então.

**Rafael Macedo:** É,

**Thiago Caetano:** Mas, mas assim,

**Rafael Macedo:** não, não, não apa, então.

**Thiago Caetano:** o que você você tá o que você tá enviando tá tendo retorno certinho, tipo,

**Elisa Basbaum De Souza Vieira:** Sim, sim,

**Thiago Caetano:** não tá tendo erros ali na PI ou falta de comunicação, alguma coisa nesse sentido.

**Elisa Basbaum De Souza Vieira:** não. O que eu sei que a gente tá pegando é o que a gente já esperava, que é erro de do estoque mesmo, que por um tempo a gente ainda vai pegar.

**Thiago Caetano:** Aham.

**Elisa Basbaum De Souza Vieira:** Eh,

**Thiago Caetano:** Sim,

**Elisa Basbaum De Souza Vieira:** não achamos nenhum outro erro bizarro assim que não esperava ter, não.

**Thiago Caetano:** boa. Menos mal. Então, ah, acho que você queria falar de outro tema,

  
  

### **00:11:55**

  

**Elisa Basbaum De Souza Vieira:** He.

**Thiago Caetano:** né?

**Rafael Macedo:** Eh,

**Thiago Caetano:** Pode puxar aí.

**Rafael Macedo:** Se não, se não tiver mais nada aqui de Reneg, eu vou puxar alguns, tá bom?

**Thiago Caetano:** Pode puxar.

**Rafael Macedo:** Acho que o primeiro que tem aqui,

**Thiago Caetano:** M.

**Rafael Macedo:** que eu acho que a gente precisa melhorar a operação, é a atualização da marcação das banguelas, tá bom? Eh, a gente tinha combinado de mandar toda a sexta para vocês e vocês nos retornavam ali na sexta ainda. Pelo que eu tô acompanhando aqui junto com o time, não sei se tá rolando de fato todo o processamento do lado de vocês. Inclusive até o time aqui do Lucas tá me cobrando se teve algum retorno de vocês do lote que a gente mandou na semana passada. Eh, como que a gente pode melhorar esse processo e dar as expectativas, porque assim, tem tanto o lado de marcar mais contratos com banguela, a gente vai reduzir a PD, quanto também, se eu não me engano, no último lote que a gente enviou, a gente tá removendo algumas marcações.

  
  

### **00:12:40**

  

**Rafael Macedo:** E eu não sei se vocês conseguiram fazer isso. É,

**Thiago Caetano:** Boa.

**Rafael Macedo:** vamos falar só um pouquinho do processo, só pra gente melhorar aqui.

**Thiago Caetano:** Boa. Eh, realmente tem que melhorar, tá? Rafa do do jeito que é feito hoje, eu discuti esse ponto ontem com o pessoal, a gente não conseguiu fazer a reversão. Na verdade, a gente consegue, mas ia tomar tempo e esse tempo ia ser e eu priorizei os balanços do fundo do que fazer a desmarcação das banguelas.

**Rafael Macedo:** Mhm.

**Thiago Caetano:** Falei: "Cara, a gente já segurou dois dias, se eu segurar mais um, eu vou atrasar toda a cadeia e eu não quero fazer isso." Então, eu não fiz o ajuste para liberar os balanços. Aí a gente faz ao longo da próxima semana. Mas por que que levou tempo? Eh, eu acho que, sendo bem sincero, o pessoal não tinha muito pensado como como seria a desmarcação.

**Rafael Macedo:** Entendi. Entendi.

**Thiago Caetano:** E aí quando a gente foi fazer, eu vi que tinha um impeditivo ali, tá?

  
  

### **00:13:35**

  

**Thiago Caetano:** Que que acontece quando eles marcam a banguela? Eh, ele meio que faz uma alteração na regra de PDD daquele tipo, tá? somente. Só que essa alteração, ela não tem uma data de referência. Por exemplo, marquei uma banguela hoje no meu histórico do do título, não vai ter lá, cara. Ele tinha PDD até o dia 5 e a partir do dia 6 ele tem banguela.

**Rafael Macedo:** Mm. M.

**Thiago Caetano:** Meio que ele faz essa alteração para sempre. Então, se eu retiro a marcação, eu retiro para todo o histórico do título. Vai mudar alguma coisa no passado? Não, mas se eu tiver qualquer retrocessamento, tanto da minha base interna, quanto da minha base externa, que eu chamo e a base interna, se a gente tem as tabelas analíticas, a base externa é o estoque que vocês veem. Se eu tiver qualquer retrocessamento de qualquer data anterior à remarcação, ele vai pegar a faixa antes de eu ter marcado.

**Rafael Macedo:** Entendi.

**Thiago Caetano:** Ele vai calcular a PDD e vai mudar o histórico do estoque, vai descasar com a carteira, vai descasar todo os números do fundo.

  
  

### **00:14:39**

  

**Thiago Caetano:** Eu acho que o pessoal não tinha pensado nessa regra quando eles foram fazer a marcação.

**Rafael Macedo:** Uhum.

**Thiago Caetano:** Então assim, você falou que eh a gente tinha combinado toda sexta, mas eu não lembro pelo menos sexta passada a gente ter recebido uma base para marcar, tá?

**Rafael Macedo:** foi enviado.

**Thiago Caetano:** Isso é rápido. Isso é rápido do nosso lado. Se não foi feito, pode marcar aí que eu direciono aqui pro pessoal fazer isso.

**Rafael Macedo:** Tá bom, tá bom.

**Thiago Caetano:** Tem que ser D0, D mais 1, assim, no máximo.

**Rafael Macedo:** É assim, eu tô tô vendo aqui, normalmente o quem manda é a Sara, tá bom? A Sara e o Lu fica acompanhando junto com a Jéssica.

**Thiago Caetano:** Mas manda no e-mail ou no?

**Rafael Macedo:** Eu acho que é no slack que eles estão mandando. Tá bom. Eu vou pegar aqui e eu te mando certinho.

**Thiago Caetano:** Tá.

**Rafael Macedo:** Assim, eu tô falando só pelo tema como me cobraram aqui, porque a gente,

**Thiago Caetano:** Não, tudo bem.

**Rafael Macedo:** eu lembro que nessa última base a gente tinha mais contratos para marcar, quanto também seria a primeira leva para desmarcar.

  
  

### **00:15:29**

  

**Rafael Macedo:** E aí hoje é novo envio e eu não sei se o da semana passada foi feito ainda,

**Thiago Caetano:** É,

**Rafael Macedo:** tá bom?

**Thiago Caetano:** gente, tá passando a base que o Lu me mandou que eu analisei, era só para desmarcar,

**Rafael Macedo:** É,

**Thiago Caetano:** tá?

**Rafael Macedo:** e tenho as novas marcações também.

**Thiago Caetano:** Marcar,

**Rafael Macedo:** Eu vou fazer o seguinte, eu vou puxar aqui a Sara porque também eu não sei se faz sentido se não tiver feito da semana passada. tem que ser desconsiderado e fazer a nova dessa, tá bom?

**Thiago Caetano:** tá?

**Rafael Macedo:** Eh,

**Thiago Caetano:** Eh,

**Rafael Macedo:** qual que é o melhor caminho pra gente mandar para vocês?

**Thiago Caetano:** eu por Slack,

**Rafael Macedo:** Por e-mail ou por slack trad?

**Thiago Caetano:** por Slack Trad, eu acho que num canal específico, se eu não me engano, a gente tinha aberto um canal só para discutir banguela.

**Rafael Macedo:** Uhum.

**Thiago Caetano:** A gente pode usar aquele lá ou criar um novo,

**Rafael Macedo:** Você sabe o nome do canal?

**Thiago Caetano:** fica mais fácil da gente controlar aqui. Se eu não me engano, era que as banguela, um negócio assim,

  
  

### **00:16:12**

  

**Rafael Macedo:** Criativo.

**Thiago Caetano:** banguela. Tempo e recompra consignado, banguelado. Nossa, ficou muito longo assim,

**Rafael Macedo:** p\*\*\* que pariu. Esse aqui é o tipo de canal que a gente nunca vai achar. Temp.

**Thiago Caetano:** não é? É mais que o time de tecnologia de vocês. Eu acho que é melhor a gente criar um ou um se for poucas pessoas do lado de você,

**Rafael Macedo:** Tá.

**Thiago Caetano:** Rafa,

**Rafael Macedo:** Pode ser uma conversa. A gente só põe um título na conversa.

**Thiago Caetano:** a gente pode uma igual é do ressorcimento de ágil,

**Rafael Macedo:** Aham.

**Thiago Caetano:** porque chega a gente direciona,

**Rafael Macedo:** Tá bom.

**Thiago Caetano:** não tem não tem que ficar procurando, olhando nas 200 notificação que a gente recebe aqui.

**Rafael Macedo:** Tá bom. Tá bom.

**Thiago Caetano:** é mais fácil acompanhar.

**Rafael Macedo:** Eu vou eu vou colocar então é é só a Sara, a Jéssica e eu vou colocar o Alexandre ali do time do Lucas que acompanha, tá bom?

**Thiago Caetano:** Beleza.

**Rafael Macedo:** Tava me perguntando se a gente já sabe o tamanho do impacto que vai ter na PDD do último lote que a gente enviou, tanto de novas marcações quanto de reversão, né?

  
  

### **00:17:02**

  

**Rafael Macedo:** A gente não tem essa visão ali que ainda não teve processamento ou se teve a gente não viu, tá bom?

**Thiago Caetano:** Eu eu só achei a reversão com uma quantidade de títulos bizarra assim para tempo. Não sei se na primeira marcação que a gente fez, a gente marcou errado. Eles estão revertendo o processo ou se de fato eles deixaram ser parcelas banguelas

**Rafael Macedo:** boa parte que tinha deixado de ser banguela.

**Thiago Caetano:** aí.

**Rafael Macedo:** Tá bom?

**Thiago Caetano:** Tá.

**Rafael Macedo:** Se a gente for ver que já é quase uma semana, é a virada, o que teve bastante desmarcação foi na virada da última, do último recebimento que a gente teve da data prévia. Então, normalmente ali no lote da semana do dia 20 deve ter reversão, tá bom? Nos outros lotes é só adição de novos contratos.

**Thiago Caetano:** Entendi.

**Rafael Macedo:** Entendeu?

**Thiago Caetano:** Isso,

**Rafael Macedo:** Então esse aqui era um primeiro ponto

**Thiago Caetano:** isso, isso é porque ou o cara saiu da Creditas ou pagou retroativamente o consignado.

**Rafael Macedo:** isso ou simplesmente a Caixa Econômica liberou pra gente o evento de pagamento, então a gente vê que não tem mais o furo e consegue fazer a conciliação, tá?

  
  

### **00:17:56**

  

**Thiago Caetano:** Entendi.

**Rafael Macedo:** Então tem esse ponto. Eh, e aí eu vou puxar então aqui a conversa. Eu acho que o que a gente poderia fazer do lado de vocês, quando vocês fazem a marcação, vocês conseguem ter a visão do quanto aumenta ou diminui a PDD?

**Thiago Caetano:** Tem que fazer um estudo. Isso é f\*\*\*. O que o que que eu pedi pro pessoal, ah, e eu que eu acho que vocês vão precisar de do lado de vocês, é uma identificação. Assim, dá para fazer uma regra rápida, né, para saber se o título tá marcado a banguela ou não. Simplesmente pegar todos os títulos vencidos que estão sem atraso, né, vamos dizer assim, que estão sem PD. Esse cara a gente tem a certeza que é banguela, mas para mim faria muito mais sentido eu ter uma marcação, uma coluna banguela. Sim, não.

**Rafael Macedo:** É, eu eu concordo.

**Thiago Caetano:** O binário para para tanto fazer essas análises quanto para vocês acompanharem aí, ter um controle mais fácil.

**Rafael Macedo:** Seria fácil até de conseguir reverter, né?

  
  

### **00:18:50**

  

**Rafael Macedo:** Então, toda semana essa coluna seria atualizada. Olha, essa parcela é banguela,

**Thiago Caetano:** Seria atualizado.

**Rafael Macedo:** essa parcela não é banguela. E a partir disso ele faz o cálculo da PDD do contrato, né?

**Thiago Caetano:** Eh, eu tô discutindo aqui com o pessoal como que a gente vai melhorar isso, tá, Rafa? Por que que eu tô falando isso?

**Rafael Macedo:** Tá bom.

**Thiago Caetano:** O sistema de processamento que é o CR Asids, ele não tem uma configuração eh por fundo,

**Rafael Macedo:** Uhum.

**Thiago Caetano:** tá? Se eu criar uma regra de banguela para para os temps, ele vai ser aplicado para todos os outros fundos.

**Rafael Macedo:** Entendi.

**Thiago Caetano:** Então, teria que ver como que a gente faz sem impactar as outras operações. Tem outros clientes que que fizeram algumas solicitações parecidas, tá? Por isso que a gente já tava estudando assim como a usar esse sistema com configurações por di ali.

**Rafael Macedo:** Tá bom. Não,

**Thiago Caetano:** Eh,

**Rafael Macedo:** beleza.

**Thiago Caetano:** mas tá ruim. Eu acho que tá ruim para marcar, tá ruim para acompanhar e tá ruim para reverter.

  
  

### **00:19:43**

  

**Thiago Caetano:** e reverter.

**Rafael Macedo:** Eu acho que criando esse canal,

**Thiago Caetano:** Tá. Tipo,

**Rafael Macedo:** essa conversa ali, vai deixar a gente um pouco mais próximo ali, que eu acho que a a gente joga para vocês e aí vai surgindo tanto tema ali entre os dois times que acaba não sendo prioridade, mas o impacto é importante aqui pra gente. Tá bom?

**Thiago Caetano:** tem. E e assim, sendo bem sincero, eu quero jogar a parte da reversão para vocês, tá?

**Rafael Macedo:** Tá bom.

**Thiago Caetano:** Eh, da autonomia para vocês fazer. Como que vai ser feito hoje? Que que a gente vai fazer do nosso lar? A gente vai montar uma planilha de substituição, tá? Será? Então vou como se fosse uma Reneg, eu vou baixar esse título e vou entrar com o mesmo título. Só que quando eu baixo o título que tava bangelado e eu entro pro novo com o mesmo valor, mesmo dcimento, o sistema vai ler ele como se fosse um título qualquer e faz a desmarcação da banguela.

**Rafael Macedo:** Entendi.

  
  

### **00:20:29**

  

**Thiago Caetano:** eu não corro esse risco de alterar o o histórico que eu tinha comentado com você do reprocesso.

**Rafael Macedo:** A marcação poderia ser assim também.

**Thiago Caetano:** Então, e eu acho que não,

**Rafael Macedo:** pensando porque em algum momento seria legal Eli da gente,

**Thiago Caetano:** eu discuti isso,

**Rafael Macedo:** porque é ele que recebe também as comunicações do que é banguela ou não. A gente queria colocar no sistema. Se a gente começa já a pensar num futuro, seria uma forma até da PI se comunicar. Market marcar contrato,

**Thiago Caetano:** não eh,

**Rafael Macedo:** né?

**Thiago Caetano:** da PI, eu sei que a gente já tinha discutido com o Adriano, ele participou de todas as discussões aqui, ele já tava com algum plano de desenvolvimento com com os devs aqui para vocês conseguirem enviar VPI. Por isso que eu acho que a gente não focou tanto nessa questão da planilha,

**Rafael Macedo:** Entendi,

**Thiago Caetano:** tá,

**Rafael Macedo:** entendi.

**Thiago Caetano:** Rafa? Eh, eu não acho que vai dar para marcar com planilha, mas aí assim, cara, para marcar do nosso lado, igual te falei, tem que ser D0, D1, é rápido, não, não honera a gente aqui também.

  
  

### **00:21:23**

  

**Thiago Caetano:** Agora, para reverter, honera a gente, a gente tem que eh um ponto que eu ia comentar com o Luiz, que eu esqueci da base que ele mandou, eh, tinham vários títulos que estavam baixados. Por que que eu vou reverter a banguela de baixada?

**Rafael Macedo:** É, nesse caso não precisa Угу.

**Thiago Caetano:** Entendeu? Então tem que ter uma pré-validação aí do lado de vocês antes também dessa só essa verificação se o título ainda tá no estoque e vocês terem a autonomia de fazer a reversão do lado de vocês.

**Rafael Macedo:** Tá bom.

**Thiago Caetano:** A gente vai fazer o teste provavelmente segunda, tá? Eh, eu acho que não passa de segunda da da reversão, da substituição. Se der 100% certo, eh, eu vou entrar em call com vocês para para explicar como é que funciona. Bem simples a planilha e bem fácil e intuitivo de ver ali na tela o processamento.

**Rafael Macedo:** Beleza, fechou. Acho que segundo tema que eu tenho aqui é CERC. Eh, esse acho que vai ser continua no tema ali da CERC. Acho que eu vi ali que você respondeu ontem.

  
  

### **00:22:23**

  

**Rafael Macedo:** Eu entrei hoje no cockpit, ainda não tava o Auto 10 e o Auto 11 pra gente consultar. Tá bom. Eu vi que você tinha falado que tinha sido aprovado ali por vocês, mas que seria liberado ontem e não foi.

**Thiago Caetano:** Eu não entrei hoje.

**Rafael Macedo:** Acho que só para deixar no radar, tá?

**Thiago Caetano:** Eu não entrei hoje.

**Rafael Macedo:** Pelo menos de manhã quando eu entrei não tava. Entrei aqui pela, entrei na VPL, entrei para consultar e tava só o Tempus 2 e o Tempus 4.

**Thiago Caetano:** Vou f deveria estar já,

**Rafael Macedo:** Deixou. Não.

**Thiago Caetano:** mas eu tinha visto lá que tinha sido aprovado. Yeah. Угу.

**Rafael Macedo:** continua não aparecendo aqui. E a IT, eu vou compartilhar aqui a tela só para aproveitar um pouco mais a agenda, já que a gente tá aqui com um pouquinho mais de tempo, tá bom? Eh, quando a gente olha aqui o Tempos 4 melhorou muito. Eu vi que vocês conseguiram baixar bastante dos registros, mas antes de entrar nisso, eh, eu tô recebendo bastante feedback aqui do time, que eles estão enviando para vocês contratos desconciliados ou sem registro e a gente não tá tendo muito retorno.

  
  

### **00:23:18**

  

**Rafael Macedo:** Aqui eu tô falando do time da Lê, tá bom? Parece que eles estão enviando para vocês quase que duas vezes ali por semana dos contratos que eles vão identificando e acaba que não avança muito no tema. a gente tinha os contratos. E aí recapitulando aqui o que nós tínhamos? Nós tivemos aquela venda do Auto Veículos pro Tempus 2. E aí do Tempos 2 a gente tinha feito sem ser, né? Então a gente tava guardando aquele processo de cancelamento da Verte, a Verte ia cancelar, a gente registraria tudo no Tempos dois, Tempos dois a gente venderia pro alto do 12. Problemas nesse caminho também, a gente teve uma parte de alguns contratos que foram vendidos direto pro alto doce. Lembra dessa história? Boa.

**Thiago Caetano:** S

**Rafael Macedo:** A Vert fez o cancelamento dois meses depois. vocês conseguiram registrar a grande maioria dos contratos. E aí, só trazendo uma atualização ali em razão do que a Le trouxe ali no canal também. Eu não sei se vocês viram, quando a gente pediu o cancelamento paraa Vert, a Vert não cancelou todas as operações, aquela reversão que eles estavam.

  
  

### **00:24:11**

  

**Rafael Macedo:** Então a gente entrou em contato no final da semana passada ali de novo com a Verte, mostrou para eles que tinham mais contratos, então eles estão atuando novamente ali de mudar o status de liquidado para cancelá-lo, tá bom? Então, boa parte dos temas foram resolvidos ali em relação a essa operação, mas dos erros que vocês reportaram pra gente, acho que a Lei até mandou cerca de 40 e poucos contratos ali. Não faz sentido, porque na Vert tá como cancelado, vocês tomaram um erro e a gente não identificou esses contratos registrados no Auto 12, tá bom? Então a gente voltou ali para vocês. Então só vou pedir ajuda para ver se a gente avança nesse tema, tá bom? Além disso, ti,

**Thiago Caetano:** Ô,

**Rafael Macedo:** fala aí.

**Thiago Caetano:** desculpa,

**Rafael Macedo:** Não, não pode falar.

**Thiago Caetano:** eu eu só preciso de uma ordem de prioridade,

**Rafael Macedo:** Угу.

**Thiago Caetano:** tá? Não sei se como que é aí com as outras casas, mas tudo que envolve certo é um pouco mais demorado do nosso lado. Se eu recebo igual você falou duas, três solicitações por semana, eu tenho que escolher a ordem de prioridade que eu vou atacar ela.

  
  

### **00:25:09**

  

**Thiago Caetano:** Então se você falar, cara, verte é o mais prioritário, além de você olhar a base dos desconciliados e tentar arrumar, eu vou priorizar. Ah, as ofertas para auto 12 é mais prioritário, eu vou priorizar. É mais a gente fazer um plano de ação,

**Rafael Macedo:** Так.

**Thiago Caetano:** combinar as datas e fan,

**Rafael Macedo:** Tá bom.

**Thiago Caetano:** assim,

**Rafael Macedo:** Vou.

**Thiago Caetano:** eu sinto que tá um pouco desorganizado e e assim,

**Rafael Macedo:** Beleza.

**Thiago Caetano:** Rafa, eh não quero ser duro aqui, mas eh a maioria dos casos que o time da tá mandando, eu não posso simplesmente confiar de olho fechado e fazer, tá? Eu tenho que validar se o que eles estão enviando faz sentido ou não. E na maioria das vezes não está fazendo sentido.

**Rafael Macedo:** Hum. Vamos ver.

**Thiago Caetano:** Então o que o que torna um processo um pouco tolo do nosso lado. deu V. não faz sentido. Aí eu peço para voltar, eles falam: "Nossa, realmente tem alguma coisa errada. Aí volta com a base, vai lida a base de novo, continua não fazendo sentido." Então assim,

  
  

### **00:25:59**

  

**Thiago Caetano:** perde um pouco a tração do do fluxo aqui. Eh, então, cara, quando eu falo: "Nossa, eu vou sentar para resolver o todas as demandas que a lei me mandou". Aí tem 10 planilhas lá, eu passo uma por uma, tá todas erradas. Fala, pô, passei 3 horas aqui validando em vez de fazendo. Aí dá a impressão de que eu não tô atuando em cima da equipe,

**Rafael Macedo:** Uhum.

**Thiago Caetano:** entendeu?

**Rafael Macedo:** Entendi. Entendi. Tá bom.

**Thiago Caetano:** Eh,

**Rafael Macedo:** É, é um ótimo feedback, viu, tio? Eu tô trazendo o que eu tinha conversado ali junto com a Lê e ela me trouxe que tava sem retorno. Mas se o retorno também não tá sendo conclusivo, a indicação do que a gente tá pedindo também não tá fazendo sentido, a gente volta aqui do nosso lado. O da Vert eu analisei, então eu sei ali o caminho. Mas o que que eu vou fazer?

**Thiago Caetano:** pode

**Rafael Macedo:** Eu vou separar todos os temas que eles estão reportando e a gente define a ordem de prioridade e manda para vocês na segunda-feira, ó.

  
  

### **00:26:47**

  

**Rafael Macedo:** dos grupos que nós temos são esses os pontos que ainda me preocupam. Então, a gente tem da vert, que é um caso mais isolado, mas quando eu olho pro estoque, ainda temos contratos sem registro na CERC ou que estão ficando ainda desconciliados com relação a CERC. Desses dois, os 100 registros me preocupa, porque a gente tem tanto casos mais antigos quanto casos novos, que para mim não faz sentido nenhum não estar registrado na CERC, tá bom? Porque a gente fala: "Poxa, gente, acabou de CD para vocês, por que já descasou ou por que não tá registrado". Vou separar o grupo e acho que assim, se a leite mandou já 10 planilhas, cara, pegar uma única planilha, mandar as evidências para vocês, tá bom? Eh, mas eu vou definir a ordem de prioridade, eu te mando no máximo na segunda-feira ali junto com ela para centralizar a demanda sobre CERC,

**Thiago Caetano:** Вот.

**Rafael Macedo:** beleza? Por quê? Qual que é a nossa preocupação dos contratos que a gente vem acompanhando já há algumas semanas?

**Thiago Caetano:** Yeah.

**Rafael Macedo:** Tem alguns que agora estão inelegíveis.

  
  

### **00:27:45**

  

**Rafael Macedo:** Que que aconteceu? O cliente parou de pagar e aquilo que a gente podia ceder do Tempus 2 ou do Tempus 4, que a gente não tava conseguindo ceder porque tava desconciliado na CERC, agora além da desconciliação, ele tá inadimplente, então eu perdi a janela de sessão e esse é um dos indicadores que a gente tá puxando aqui no time da Lê de conseguir acompanhar essa vazão, tá bom? Então isso é uma preocupação pra gente, por o tempos, uma vez que o cliente fique na implant, a chance dele voltar a pagar ali é baixa e a gente fica com caixa parado. Tá bom?

**Thiago Caetano:** Entendi. Se ele tivesse conciliado,

**Rafael Macedo:** Vou é isso,

**Thiago Caetano:** você tinha cedido ele antes. Tempo tinha feito contaria outro.

**Rafael Macedo:** é isso. E é uma métrica agora do nosso time aqui, tá bom? da gente conseguir acompanhar essa vazão. Então, só por isso que eu tô trazendo ali,

**Thiago Caetano:** Beleza.

**Rafael Macedo:** mas eu acho que do nosso lado também tem um dever de casa de deixar assertivo quais são os contratos prioritários e putz, se eu tiver 100 contratos,

  
  

### **00:28:34**

  

**Thiago Caetano:** Mais um

**Rafael Macedo:** eu vou organizar para você em ordem de valor. Put, isso aqui é prioritário, eu vou colocar tanto em ordem de valor quanto do próximo vencimento. Assim, a gente define um grupo de atuação, tá bom? Ó, grupo um que vence nos próximos dias,

**Thiago Caetano:** show.

**Rafael Macedo:** ele é prioritário. Grupo dois vai ser esse aqui,

**Thiago Caetano:** Não.

**Rafael Macedo:** essa seleção. Eu vou te passando, tá bom? Eh,

**Thiago Caetano:** Boa.

**Rafael Macedo:** e um último tema que eu tô vendo aqui que o time tá resgatando,

**Thiago Caetano:** Desculpa, desculpa,

**Rafael Macedo:** mas eu vi ali que também pode falar,

**Thiago Caetano:** Rafa.

**Rafael Macedo:** fala aí.

**Thiago Caetano:** Tá, tá barulho aqui, né?

**Rafael Macedo:** Não, não tô ouvindo não.

**Thiago Caetano:** Só, só dando um passo atrás que você falou, cara, contrato sem registro, como que a gente tá cedendo agora e não tá tendo registro? Eh, tem algumas sessões que estão sendo feitas sem certo, inclusive uma de ontem, tá? Eh, e aí como que funciona quando a sessão é sem certo, cara?

  
  

### **00:29:20**

  

**Thiago Caetano:** A gente acata aqui, depois vocês tm que cancelar aí a gente registra daqui. A de ontem, por exemplo, a gente não conseguiu registrar, né? Né, Pedrei, me corri se eu tiver errado. Até onde eu tinha visto, a gente não tinha conseguido registrar,

**pedro nogueira:** Sim.

**Thiago Caetano:** tava dando que a chave poc já tava sendo utilizado.

**Rafael Macedo:** Entendi. Угу.

**Thiago Caetano:** E isso acontece quando o contrato não tá cancelado no no CED. E, se eu não me engano, essa foi uma uma sessão com SCD, tá? Eh, então assim, e eu acredito que os motivos sejam esses. E outra, até para te dar mais, antes do sistema antigo, como os sistemas eram independentes uns dos outros, a gente conseguia enviar um comando de registro nós do operacional para cer. Hoje a gente não consegue enviar isso. Depende 100% do time de tecnologia, enviar via PI esse comando de registro. Então, pode ser que demore mais um pouco quando você falar para mim, cara, eh, cancelei todos os contratos, não consigo mais fazer instantaneamente.

  
  

### **00:30:19**

  

**Thiago Caetano:** Eu preciso abrir um chamado pro pessoal de tecnologia, enviar a relação e eles fazem o registro, tá?

**Rafael Macedo:** Tá bom.

**Thiago Caetano:** Eh, mas é isso já para deixar no seu radar aí um pouco do do dos F.

**Rafael Macedo:** Beleza, vou entender porque a gente tá fazendo sessão sem certa, cara. Assim, é bem claro aqui do nosso lado não fazer. Entendo que às vezes na emergência a gente acaba fazendo, mas tá bom. Eu vou puxar aqui no radar e vou entender. Até então não tava assim sendo bem sincero. Tá bom,

**Thiago Caetano:** Mas pode não ser só isso também,

**Rafael Macedo:** beleza.

**Thiago Caetano:** tá? Precisa olhar aqui para dentro também.

**Rafael Macedo:** Tá bom.

**Thiago Caetano:** Esse esse é o que eu tinha visto.

**Rafael Macedo:** Vou tentar pegar dos dois lados ali, entender e passo ali junto. E acho que o último tema, tio, que eu vi que tá tá meio bagunçado esse, eu vou várias conversas sobre isso. Eu vou tentar centralizar numa única, que é reabertura de contratos. Ainda temos contratos que não estão no estoque de vocês, né?

  
  

### **00:31:15**

  

**Rafael Macedo:** E a gente já conseguiu, acho que há um mês e meio mais ou menos a gente resolveu uma leva. Ainda temos contratos. Eu acho que tá meio bagunçado ainda. E quando eu falo bagunçado é dos dois lados, tá bom? É a gente que manda um monte de informação, vocês que retornam, acho que temas vão surgindo, acaba não sendo prioritário. Eu vou tentar organizar esse tema numa única tradica ali, uma nova para esquecer esse histórico. A gente começa meio que do zero para organizar,

**Thiago Caetano:** Bo

**Rafael Macedo:** tá bom? Que eu não sei, não sei qual que é a impressão de vocês, mas eu peço contrato, vocês tiram dúvida e a gente analisa de novo e muda contrato e manda de novo e e e não chega na ação concreta,

**Thiago Caetano:** É perfeito.

**Rafael Macedo:** tá bom? Yeah. Tá bom.

**Thiago Caetano:** E tipo assim, não vai nem adiantar usar vocês fizeram as planilhas ou kinabes do modelo antigo também, porque muda um pouco o layout.

**Rafael Macedo:** Exatamente.

**Thiago Caetano:** Então seria bom ter uma nova mesmo.

  
  

### **00:32:01**

  

**Thiago Caetano:** Mas que eu tinha olhado hoje mais cedo, eram acho que dois ou três contratos só que ficou para trás.

**Rafael Macedo:** Não,

**Thiago Caetano:** O que eu sei,

**Rafael Macedo:** não,

**Thiago Caetano:** tá,

**Rafael Macedo:** não é não.

**Thiago Caetano:** tem algo que eu não que eu não olhei ainda.

**Rafael Macedo:** Угуm.

**Thiago Caetano:** Eh, nas minhas férias tinha uma base, cara, eu não lembro como mandou essa base, que o Pedro e o Ian aqui do nosso lado analisou e chegaram numa conclusão que teria que fazer uma reativação de 14 milhões em financeiro. Não sei quantos contratos eram isso. Eh, e eu barrei isso, tá? Se eu vou fazer reativação de 14 milhões, eu tô revertendo 14 milhões de caixa. Eh, e eu falei, cara, antes da gente ter uma tripla validação aqui, eu não quero fazer esse movimento.

**Rafael Macedo:** Tá,

**Thiago Caetano:** Pode ser que esses contratos de reativação que você tá pensando, esteja nessa relação que eu barrei e não finalizei a checagem aqui do meu lado também,

**Rafael Macedo:** tá bom.

**Thiago Caetano:** tá?

**Rafael Macedo:** Beleza. Eu vou ver se eu bato aqui e mando para você.

  
  

### **00:32:56**

  

**Rafael Macedo:** Mas, ó, aqui num radar com possíveis aberturas, aqui eu tô falando de forma, não tem histórico de Reneg, não tem histórico de retomada, mas o número de parcelas do lado de vocês tá menor do que do meu lado. Bom, bem continha de padeira aqui. Só no tempos dois nós temos 869 contratos com essa possibilidade. Pode ser que daí quando a gente começa a analisar ele reduza.

**Thiago Caetano:** Caiu o Rafa

**Elisa Basbaum De Souza Vieira:** A internet dele tá,

**Thiago Caetano:** caiu câmera.

**Elisa Basbaum De Souza Vieira:** é,

**Rafael Macedo:** Voltei,

**Elisa Basbaum De Souza Vieira:** voltou.

**Rafael Macedo:** voltei, voltei. Vocês escutaram até onde?

**Thiago Caetano:** Pode ser que a relação de venu aumente no se

**Rafael Macedo:** Ah, não é, eu tava trazendo ali. Então, no tempos dois são 8 69, eu acho. Deixa eu pegar aqui de novo.

**Thiago Caetano:** não. Então, Rafa,

**Rafael Macedo:** 869. Fale aí.

**Thiago Caetano:** só um adendo no que você falou. Você falou que é contratos que a número de parcela tá tá divergente, né?

**Rafael Macedo:** Uhum.

  
  

### **00:33:54**

  

**Thiago Caetano:** Se o contrato já está aqui, vocês podem seguir fluxo de reativação normal que a ST fazia, tá?

**Rafael Macedo:** Ah, é que aqui pode ser tanto estou com um número menor como também o contrato não existe. Tá bom? Então são os dois cenários que eu tô juntando.

**Thiago Caetano:** Então, mas você pode fazer essa separação no sistema de vocês,

**Rafael Macedo:** Sim,

**Thiago Caetano:** não consegue?

**Rafael Macedo:** sim, sim. Consigo,

**Thiago Caetano:** Tipo,

**Rafael Macedo:** consigo.

**Thiago Caetano:** o o que o contrato existe, você pode mandar normal,

**Rafael Macedo:** Não,

**Thiago Caetano:** não precisa esperar validar.

**Rafael Macedo:** a gente não espera aqui. É só trazendo nesse cenário de reabertura são tantos, tá bom? Assim, é um volume grande, principalmente na parte consignado. Ainda temos problemas disso. Quando eu falo do Tempos 4, é um volume muito menor. Tô falando de seis contratos ali, tá muito mais casado o tempos 4. O Tempos 2, para mim é muito claro que é diversas incorporações que foram feitas e tem erro ali na base ainda que não foi corrigido, tá bom?

  
  

### **00:34:43**

  

**Rafael Macedo:** Mas eu vou organizar esses temas. Acho que são três temas que eu vou pedir um pouco mais da ajuda de vocês. Então, o que é cerc reabertura e a gente alinhar um pouco melhor ali o fluxo da PD, tá bom?

**Thiago Caetano:** Opa, tava falando tanto. Beleza.

**Rafael Macedo:** Beleza, mas é isso.

**Thiago Caetano:** Então, o nosso problema maior continua sendo certo, hein? Querendo ou não volta,

**Rafael Macedo:** Continua sendo cer, pelo amor de Deus,

**Thiago Caetano:** volta.

**Rafael Macedo:** cara. Eh, se eu pudesse,

**Thiago Caetano:** Pesadel.

**Rafael Macedo:** eu juro que eu abri uma registradora só para ver se eu conseguia talvez tentar fazer um mínimo melhor. Não tô dizendo que eu consigo, tá bom?

**Thiago Caetano:** Começar do zero.

**Rafael Macedo:** Mas acho que começar do zero,

**Thiago Caetano:** Começar do zero.

**Rafael Macedo:** cara, baixar todos os registros e registrar de novo, pelo amor de Deus. Mas é isso.

**Elisa Basbaum De Souza Vieira:** Só trazendo, não posso mudar de assunto.

**Rafael Macedo:** Pode.

**Elisa Basbaum De Souza Vieira:** Só um aviso.

**Rafael Macedo:** Что?

**Elisa Basbaum De Souza Vieira:** A gente arrumou já a data da IDT, já subiu em produção. Aí, Pedro, eu não sei se do lado de vocês faz alguma coisa ou agora a gente manda na data certa vai funcionar, vocês vão conseguir pegar o campo certo.

**pedro nogueira:** É o do custom field lá,

**Elisa Basbaum De Souza Vieira:** Isso.

**pedro nogueira:** não é? Pode, pode enviar que a gente consegue fazer o envio DT direto.

**Elisa Basbaum De Souza Vieira:** Tá, já, já ajustamos. Então, as novas sessões já vão ter.

**pedro nogueira:** Top. Valeu,

**Elisa Basbaum De Souza Vieira:** Não tá. É isso.

**Rafael Macedo:** Fechamos por enquanto não.

**Thiago Caetano:** Algo máço.

**Rafael Macedo:** Uma sexta, né? trazer mais é para esquecer no final de semana e segunda ter que repetir tudo de novo.

**Thiago Caetano:** Depois desse call aqui para mim o dia acabou. Valeu, turma.

**Elisa Basbaum De Souza Vieira:** Valeu,

**Thiago Caetano:** Bo

**Rafael Macedo:** Valeu,

**Elisa Basbaum De Souza Vieira:** gente.

**Rafael Macedo:** gente. Ciao.

**pedro nogueira:** Valeu, pessoal.

**Elisa Basbaum De Souza Vieira:** Tchau.

**Rafael Macedo:** Ciao.

  
  

### **A transcrição foi encerrada após 00:36:34**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr