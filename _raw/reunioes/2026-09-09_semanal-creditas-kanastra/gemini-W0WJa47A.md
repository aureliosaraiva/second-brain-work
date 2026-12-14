# **ð Observações**  

 set. 9, 2026

## **Semanal Creditas \<\> Kanastra**

convidado [Rafael Macedo](mailto:rafael.macedo@creditas.com) <thiago.caetano@kanastra.com.br> [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Ingrid Rodrigues](mailto:ingrid.rodrigues@creditas.com) [Guilherme Moreira](mailto:guilherme.moreira@creditas.com.br) <daniel.bastos@kanastra.com.br> [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com) [~~Fabio Margulies~~](mailto:fabio.margulies@creditas.com.br) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Semanal Creditas \<\> Kanastra](https://calendar.google.com/calendar/event?eid=NmtwOXR0MGVyOHZtZnNsNm0yZW1vdGc4dmRfMjAyNjA5MDlUMTIzMDAwWiBmYWJpby5tYXJndWxpZXNAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1qYaHSEh6mBjSVCdBP1S4uF70EVp3XyTrlSnW0WJa47A/edit?usp=drive_web&tab=t.33ag8rqzlx9c) 

  
  

### **Resumo**

Revisão de testes técnicos e validação de fluxos de renegociação via API  
  
**Validação de Certificado e Erros**  
Validação da configuração de certificado iniciada com nova massa de testes. Tratamento de erros literais aplicado para sessões e registros.  
  
**Fluxo de Renegociação e Juros**  
Manutenção do processo operacional atual para renegociação e pagamento de boletos. Operação de taxas pré-fixadas realizada através da baixa de parcelas antigas.  
  
**Exceções e Custas de Retomada**  
Exceções de taxas mínimas adiadas para a segunda fase de implementação. Forma atual de recebimento e contabilização das custas de retomada mantida.

  
  

### **Decisões**

## **Alinhada**

  - **Tratamento literal de erros da Serasa** Ficou alinhado que o tratamento de erros, tanto para sessão quanto para registro, será feito utilizando diretamente o literal recebido da Serasa de acordo com a tabela fornecida.
  - **Manutenção do fluxo operacional de renegociação avançada via API** A operação de renegociação avançada continuará sendo enviada via API apenas com o novo plano de parcelas, mantendo a geração do boleto e o fluxo operacional atuais sem alterações estruturais profundas.
  - **Dispenso do envio explícito de taxa em renegociações fixas** Ficou acordado que para renegociações de taxa fixa não será necessário enviar a nova taxa pela API, pois o sistema recalculará o valor a partir do novo valor nominal e da data de vencimento.

  
  

### **Próximas etapas**

  - \[Adriano Joaquim\] Validar certificado: Validar as configurações do certificado de MTLS para viabilizar testes.
  - \[Elisa Basbaum De Souza Vieira, Guilherme Moreira\] Alinhar renegociação: Alinhar internamente o fluxo de renegociação avançada para garantir a operação via API.
  - \[Thiago Caetano\] Investigar renegociação: Investigar a existência de processos de renegociação por decisão judicial ou outros cenários específicos para identificar possíveis lacunas.
  - \[Rodrigo Silva De Carvalho\] Documentar processos: Abrir uma thread no canal de comunicação para documentar o processo de renegociação e acelerar a tomada de decisão.

  
  

### **Detalhes**

  - **Validação da Configuração de Certificado e Massa de Testes**: Adriano Joaquim informou que a validação da configuração do certificado ocorreria no período da manhã para viabilizar o início dos testes. Sobre o reenvio de dados retroativos, Adriano Joaquim esclareceu que não será possível enviar o histórico anterior, pois nada estava configurado previamente, sendo necessário o envio de uma nova massa de testes solicitada por Rodrigo Silva De Carvalho.
  - **Mapeamento e Tratamento de Erros**: Adriano Joaquim explicou que os erros recebidos utilizam códigos de status 400 com mensagens literais baseadas no sistema antigo, visto que a Serasa não fornece uma coletânea exaustiva de códigos específicos. A pessoa participante Rodrigo Silva De Carvalho confirmou com Adriano Joaquim que o tratamento dos erros literais deve ser aplicado em conjunto para sessões e registros.
  - **Fluxo de Renegociação Avançada e Pagamento de Boletos**: Guilherme Moreira levantou uma questão sobre o fluxo de renegociação em que clientes pagam um boleto para renegociar, questionando se a baixa de juros seria suportada na nova versão do sistema da Kanastra. Adriano Joaquim sugeriu receber o valor como juros para gerar o efeito contábil sem alterar o estoque. Thiago Caetano mencionou que o processo atual ocorre por instrução ou raspagem de saldo. Após a ponderação de Elisa Basbaum De Souza Vieira sobre o prazo de um mês para a entrega, o grupo decidiu manter o processo operacional atual, enviando a nova renegociação por meio de API com um novo plano de parcelas, enquanto a geração do boleto segue igual, adiando alterações sistêmicas mais complexas para uma fase posterior.
  - **Tratamento de Renegociações com Alteração de Taxa de Juros**: Guilherme Moreira questionou sobre o endpoint de renegociação de títulos quando há alteração na taxa de juros do contrato, visto que a API não possui um campo específico para a taxa. Adriano Joaquim esclareceu que, para taxas pré-fixadas, o valor exato da taxa não importa para o sistema da Kanastra, pois a operação consiste em baixar as parcelas antigas e subir as novas com os novos valores nominais e datas de vencimento calculados, conforme complementado por Thiago Caetano.
  - **Exceções de Taxas Mínimas e Decisões Judiciais em Renegociações**: Rodrigo Silva De Carvalho levantou dúvidas sobre como lidar com fundos que possuem valor mínimo de taxa em casos de decisões judiciais ou reestruturações compulsórias. Thiago Caetano argumentou que esse cenário representa uma exceção e deveria ser tratado em uma segunda fase de implementação, dependendo de validações adicionais com o time de operações e com Rafa Macedo, sem impactar a entrega inicial.
  - **Contabilização das Custas de Retomada**: Rodrigo Silva De Carvalho abordou o tema das custas de retomada, apontando que o sistema atual apenas reporta o valor total do pagamento via CNAB sem segregar as custas detalhadamente. Elisa Basbaum De Souza Vieira e Thiago Caetano confirmaram, com base em alinhamentos anteriores com João Machado, que o processo é manual do lado deles e que as custas entram no saldo devedor do cliente após a retomada. O consenso foi manter a forma atual de recebimento e contabilização, uma vez que o valor total já está embutido, registrando eventuais dúvidas pendentes em uma thread no canal para ganho de velocidade.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=N7ARacxFbAg3mUX20fyuDxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 9, 2026

## **Semanal Creditas \<\> Kanastra - Transcrição**

### **00:00:09**

  

**Rodrigo Silva De Carvalho:** Ja. Ei, bom dia, M.

**Ingrid Rodrigues:** Bom dia, Ja.

**Guilherme Moreira:** Se eu tô olhando aqui o o Aurélio deu sim no papo de J. Tem comum. Não pode ter sido

**Rodrigo Silva De Carvalho:** Sei se entra.

**Guilherme Moreira:** automático, né? Verdade.

**Rodrigo Silva De Carvalho:** Não. Mais uns minutos aí. O time da Kanastra deve estar chegando já.

**Maíra Pincerato:** Bom dia, gente. Sim.

**Rodrigo Silva De Carvalho:** Bom dia, Yeah.

**Guilherme Moreira:** Imagine.

**Adriano Joaquim:** Bom dia, pessoal.

**Rodrigo Silva De Carvalho:** Bom dia,

**Maíra Pincerato:** Bom dia, Ja.

**Ingrid Rodrigues:** Bom dia,

**Rodrigo Silva De Carvalho:** Elisa comentou alguma coisa. Você vem? Maioria do lado de vocês, o Gon vai participar ou a gente segue aqui?

**Maíra Pincerato:** Eu tô tô olhando para ele agora aqui,

**Rodrigo Silva De Carvalho:** Já passaram 5 minutos.

**Maíra Pincerato:** tá?

**Rodrigo Silva De Carvalho:** Tá bom.

**Elisa Basbaum De Souza Vieira:** Bom dia.

**Ingrid Rodrigues:** B

**Rodrigo Silva De Carvalho:** Bom dia, Ja.

**Elisa Basbaum De Souza Vieira:** O Rafa vai atrasar uns minutos também.

**Rodrigo Silva De Carvalho:** Mhm.

**Maíra Pincerato:** Thiago tá entrando também, gente. Só mais uns minutinhos aqui.

  
  

### **00:05:25**

  

**Ingrid Rodrigues:** Ja. Так.

**Rodrigo Silva De Carvalho:** Enquanto o Gol vai entrando aí, aproveitar a presença do Adriano. Adriano, eu vi que você respondeu a mensagem aqui pedindo pro time validar. Você acredita que na parte da manhã o pessoal tenha validado ainda a configuração do certificado?

**Adriano Joaquim:** Rodrigo, eu acho que sim, tá? Eh, eu acabei não conseguindo ajudar vocês antes ontem. Eu peço desculpas,

**Rodrigo Silva De Carvalho:** Uhum.

**Adriano Joaquim:** mas eu acho que agora na parte da manhã o pessoal já deve deve olhar se tá tudo certinho pra gente começar já testar, tá? M.

**Rodrigo Silva De Carvalho:** Tá? E aí os disparos começam a partir da configuração e a gente sobe uma nova massa aqui. Ou você acha que dá para enviar o o retroativo lá?

**Adriano Joaquim:** do retroativo a gente não vai conseguir, teria que enviar uma nova massa de testes mesmo, tá? Eu posso testar eh manualmente aqui, fazendo alguns envios direto pro serviço aqui para enviar para vocês e a gente pode testar antes também. Mas o que eu o que que já aconteceu antes eu não vou conseguir enviar porque já tava antes não tava nada configurado, né? Então não vou conseguir fazer o revio,

**Rodrigo Silva De Carvalho:** Tá bom, beleza.

  
  

### **00:07:30**

  

**Adriano Joaquim:** tá bom?

**Rodrigo Silva De Carvalho:** E e aí sobre as devolutivas ali de erros, eu vi que você mandou alguns que já estão mapeados, né, com relação às percorrências de sessão. Não.

**Adriano Joaquim:** Isso. Eu passei para vocês o que a gente os que a gente recebeu em algum momento, né, na no sistema antigo. Eh, eu não consegui com a Serque uma coletânia de erros mais exaustiva, tá? aqueles que eu enviei, eu acredito que já seja o suficiente. Eu acho que não vai fugir muito daquilo. Eh, a certo que ela não manda um código específico, ela manda mais as mensagens de eu com status de 400, né? Então, eu acho que aquilo vai ser o suficiente pra gente, tá? Tenho tenho quase certeza ali. Eh, mas eu eu realmente não tenho toda toda a relação de erros que eles enviam, tá?

**Rodrigo Silva De Carvalho:** Entendi. E aí, só para eu entender, que eu até tinha feito a pergunta ali, mas eu não sei se você chegou a ver. Na no detalhe do erro, a gente vai receber uma identificação ali ou a gente trata o o literal de acordo com aquela tabelinha que você passou?

**Adriano Joaquim:** Seria tratar o literal mesmo.

  
  

### **00:08:47**

  

**Adriano Joaquim:** Seria tratar o literal mesmo ali. Tá. Eh,

**Rodrigo Silva De Carvalho:** Para ambos,

**Adriano Joaquim:** é até um Isso para ambos.

**Rodrigo Silva De Carvalho:** né? Tanto paraa sessão quanto paraa registro.

**Adriano Joaquim:** Isso para ambos.

**Rodrigo Silva De Carvalho:** Beleza. Fala, Gainão. Beleza. Ver que você chegou aí agora,

**Thiago Caetano:** E aí,

**Rodrigo Silva De Carvalho:** não tinha visto.

**Thiago Caetano:** doutor?

**Rodrigo Silva De Carvalho:** Tudo bom? A gente acabou adiantando um pouco aqui, aproveitando a presença do Adriano, falando sobre o MTLS e o mapeamento dos erros, tá? Do que volta ali via web hook aí, Elisa, não sei se você tem algum ponto que tá em aberto aqui pra gente falar.

**Elisa Basbaum De Souza Vieira:** Eu confesso que ontem voltando de férias ainda não consegui pegar o que tava em aberto. Não sei se Moreira tem pontos. Eu não tô atualizando aqui. He.

**Guilherme Moreira:** Ah, eu posso trazer alguns. Eu não sei se é o fórum mais adequado para para essa reunião, mas acho que bom aproveitar aí que a presença do Adriano, do Cainão. H, a gente discutiu em uma das trades ali sobre o caso de um dos tipos de renegociação que a gente tem, certo?

  
  

### **00:10:09**

  

**Guilherme Moreira:** que é é um é uma modalidade que o cliente ele paga um boleto para fazer a renegociação. E aí da evolução desse assunto vocês falaram sobre a baixa de juros e que esse fluxo não estaria feito. Aí eu queria entender com vocês se a ideia é que esse fluxo seja implementado, se ele não vai ser suportado no na nova versão aí do sistema da Canastra. se a gente deve fazer o envio dessa renegociação de outra forma.

**Adriano Joaquim:** Eh, ô, Guilherme,

**Thiago Caetano:** M. M.

**Adriano Joaquim:** eu acho que do lado sistemático aqui, eh,

**Elisa Basbaum De Souza Vieira:** Ка.

**Adriano Joaquim:** o que eu consegui enxergar melhor seria a parte de receber como como uns juros mesmo, né? Porque a gente não vai dar o efeito no ativo, no estoque e ele dá um efeito contábil. Eu aí se eu entendi certo, né, o cliente paga o boleto, mas ele não dá nenhuma baixa, né? Ele não efetua nenhum, né, nenhuma mudança no no direito creditório, né, só para falar, ó, tô pagando aqui para poder renegociar, né, e esse dinheiro entra no fundo, eh, como se fosse um ganho contábil. E aí, sistematicamente, se a gente receber como juros, a gente já consegue fazer esse mesmo efeito na prática.

  
  

### **00:11:26**

  

**Adriano Joaquim:** Eu não sei se vai ser o mais correto. Aí o GA não pode me ajudar. Se vai ser o mais correto pra gente ter os controles no fundo, tá? Se a gente precisaria receber de alguma outra forma ou não. Mas na prática esse esse efeito de juros que a gente consegue receber funcionaria, né?

**Thiago Caetano:** Ô, ô, ô, Moreira,

**Adriano Joaquim:** He.

**Thiago Caetano:** desculpa. Eh, cara, eu acho que tá mais do lado de vocês, tá? Eu eu conversaria internamente com o Rafa Macedo e a Renata Freitas, se eu não me engano. Esse fluxo é feito eh via ali eles comandam uma raspagem de saldo de val, que é basicamente a gente tá liberando o saldo da conta do conta resultado do fundo, que é o mesmo efeito de uma baixa contábel de juros, tá? Eh, eu sei que eles consolidam isso e enviam no e-mail pra gente. O negócio é entender se isso vai mudar internamente, igual o Didi falou, eh, a gente consegue sistematicamente aqui fazer. Aí é mais um alinhamento de vocês aí se vai mudar como é feito hoje,

**Elisa Basbaum De Souza Vieira:** Mas aí são dois assuntos diferentes, não é?

  
  

### **00:12:38**

  

**Elisa Basbaum De Souza Vieira:** Que o que a gente tá falando é da Reneg avançada normal o cliente só renegociando que ele dá a

**Guilherme Moreira:** Isto.

**Elisa Basbaum De Souza Vieira:** entrada e faz a renegata ali é retomada.

**Thiago Caetano:** na verdade que Renato é vários temas Elisa, mas assim eu entendo que o ou não tá sendo feito hoje Hoje esse de Reneg com com juros eu entendi que tava sendo feito e a gente raspava a estivalista. Foi isso que eu tinha perguntado pra turma aqui semana passada.

**Elisa Basbaum De Souza Vieira:** Hum.

**Thiago Caetano:** Agora, como não tem nada sistemático fazendo, eu entendi que a gente tava fazendo por instrução, tá?

**Elisa Basbaum De Souza Vieira:** É porque hoje eu acho é que é um volume bem expressivo para tá sendo feito o manual. Eu acho pouco. Bom, eu acho que a gente pode conversar aqui, Moreira, entender um pouco melhor e aí volta com eles depois as dúvidas.

**Guilherme Moreira:** Eh

**Thiago Caetano:** É o o

**Elisa Basbaum De Souza Vieira:** Mas não tem nada automatizado, nada porque ali pelo time da Jéssica que manda de Reneg avançada.

**Thiago Caetano:** Não, não. Renegs, a gente faz agora se ela tá mandando alguma, porque como que a gente podia tá fazendo hoje, tá?

  
  

### **00:13:54**

  

**Thiago Caetano:** Eh, vamos supor que a Reneg era de R$ 100, se ela mandar 200, esses de diferença vai entrar como juros por fundo automaticamente. Eu confesso que eu não sei se ela faz assim hoje, tá? Eu acho que não.

**Elisa Basbaum De Souza Vieira:** É que a Reneg avançada, o cliente ele dá uma entrada, aí a gente bota ele em dia e aí reestrutura o contrato. entrada, ela é paga por um boleto que vai direto na conta do fundo.

**Thiago Caetano:** Perfeito.

**Elisa Basbaum De Souza Vieira:** E aí, será que a gente não tá, vocês não estão pegando dinheiro na hora? A gente tá só restruturando esse contrato. Acho que eu tô achando estranho como que tá operacional.

**Thiago Caetano:** Não, não. A a a Reneg do contrato, eu acho que ela passa normal pelo fluxo de RENeg normal. Esse saldo que a gente recebe pré-renegociação que é o problema, porque senão isso fica pendurado dentro do fundo como valor identificado. Eu não sei o que que é esse recebimento.

**Elisa Basbaum De Souza Vieira:** Tá.

**Thiago Caetano:** Então, recebo uma instrução dizendo,

**Guilherme Moreira:** Exato.

  
  

### **00:14:48**

  

**Thiago Caetano:** cara,

**Guilherme Moreira:** Hum.

**Thiago Caetano:** esse recebimento aí,

**Elisa Basbaum De Souza Vieira:** Ah.

**Thiago Caetano:** ele é de uma antecipação aqui do remédio

**Elisa Basbaum De Souza Vieira:** Ah, tá. Mas aí então na minha cabeça pensando aqui, aí a gente valida aqui com o nosso lado operacional, mas aí a gente mandaria, continuaria mandando a Reneg, só que é pela PI. A parte, né, da operação da RENG avançada, a gente segue mandando pela PI só um novo plano de parcelas, o boleto vai continuar sendo gerado e o operacional segue igual.

**Guilherme Moreira:** Era isso que eu queria entender. Ne.

**Adriano Joaquim:** É, é,

**Thiago Caetano:** Eh,

**Adriano Joaquim:** pode até pode até ser alterado, tá? Se for para deixar o fluxo mais automático e a gente pode receber uma, por exemplo, baixando por juros a primeira parcela, né, que visto que não vai ter efeito de estoque, né, a gente só vai receber essa informação. A gente poderia receber ela logo após a Reneg ou antes da RENEG, que seja. E aí o pessoal de processamento ia enxergar aquilo como juros ou o Gainon, e eles iam conseguir fazer fazer a baixa conta valide, tá? Eh,

  
  

### **00:15:52**

  

**Thiago Caetano:** Não,

**Adriano Joaquim:** daria para fazer dessa forma.

**Thiago Caetano:** is

**Adriano Joaquim:** Eu acho que é só fazer um alinhamento interno, acreditas mesmo, para ver se vai ser realmente esse fluxo pra gente se adequar, né? Faz sentido?

**Thiago Caetano:** total. Eu concordo com você, mas assim, eu acho que o que tá nebuloso aqui é como que tá sendo feito hoje, tá?

**Adriano Joaquim:** Entendi,

**Thiago Caetano:** Eh,

**Adriano Joaquim:** entendi.

**Elisa Basbaum De Souza Vieira:** É, e eu penso que como o nosso prazo tá relativamente curto, o quanto menos a gente mexer no processo, eu acho que é melhor. Se ele funcionar depois a gente pode evoluir. Mas se a gente conseguir manter, eu pelo menos locomotar certas coisas para pelo menos a gente conseguir colocar no ar, liberar, funcionar e tal e depois a gente evolui esse fluxo, eu acho que é um caminho mais tranquilo, por isso que a gente tem um mês ali pela frente só para fazer. Então a gente pode nosso lado aqui,

**Thiago Caetano:** Conf.

**Elisa Basbaum De Souza Vieira:** então a gente entende como a gente tá mandando para vocês essa informação e aí a gente consegue então garantir aqui que a gente manda numa RENG avançada para vocês da forma que a gente manda, só que pela PI, né?

  
  

### **00:16:52**

  

**Elisa Basbaum De Souza Vieira:** Então o que a gente mandaria no no arquivo ali da do bucket, a gente manda pela PI e vai funcionar.

**Adriano Joaquim:** Sim, vai funcionar.

**Elisa Basbaum De Souza Vieira:** Então beleza.

**Guilherme Moreira:** Boa. Última pergunta sobre Reneg, perdão se eu cortei alguém, eh, ainda sobre a PI também, né? Eu notei que no end point de renegociar título a gente não recebe não tem um campo onde a gente passa, por exemplo, taxa de juros e em algumas renegociações a gente altera a taxa de juros do contrato. Queria saber como que vocês lidam com isso na nova API ali.

**Thiago Caetano:** Parece que que caiu.

**Rodrigo Silva De Carvalho:** Adriano até saiu da cola.

**Maíra Pincerato:** Deve ter caído.

**Guilherme Moreira:** Eitando ele ele foi fazer,

**Maíra Pincerato:** É, valeu bem na hora.

**Rodrigo Silva De Carvalho:** Só pergunta.

**Maíra Pincerato:** Já já ele volta.

**Guilherme Moreira:** ele foi implementar.

**Thiago Caetano:** Descobri.

**Maíra Pincerato:** Deve ter caído uns minutinhos.

**Thiago Caetano:** M.

**Maíra Pincerato:** Ele volta. M.

**Guilherme Moreira:** Tá bom.

**Maíra Pincerato:** É ele aí.

**Guilherme Moreira:** Aí, boa.

**Adriano Joaquim:** Oi, gente, eu caí,

  
  

### **00:18:06**

  

**Guilherme Moreira:** Mas Adriano chegou a ouvir a pergunta,

**Adriano Joaquim:** desculpa, eu eu não não cheguei a ouvir. Se puder repedir, por favor.

**Guilherme Moreira:** tá? É sobre o end point de renegociar a título, né? A gente tem a reneg de taxa que altera a taxa do contrato,

**Adriano Joaquim:** Certo?

**Guilherme Moreira:** mas a P não tem um campo onde a gente passa essa informação. Só o plano de parcelas baixado e o novo, né?

**Adriano Joaquim:** Esses seriam os casos de remeg de pósfixado.

**Guilherme Moreira:** de alteração de taxa,

**Adriano Joaquim:** É porque se altera a taxa, a gente vai ter uma alteração no valor nominal das parcelas, certo?

**Guilherme Moreira:** certo?

**Adriano Joaquim:** É, então aí no na alteração de taxa, se a gente altera também o nominal das parcelas, eu não sei se vai repetir a quantidade de parcelas, mas seria o mesmo caso. Vocês vão baixar as parcelas antigas que estão no valor nominal antigo e subir as parcelas novas com valor nominal novo e as datas de vencimentos novas, se for o caso,

**Guilherme Moreira:** Tá,

**Adriano Joaquim:** tá?

**Guilherme Moreira:** o valor da taxa nova não importa para vocês.

**Adriano Joaquim:** Não, no final não, porque o acrô que a gente faz eh os títulos no estoque não não vai fazer a diferença, tá?

  
  

### **00:19:13**

  

**Adriano Joaquim:** Faria a diferença só se fosse uma taxa pósfixada. Se é pré, não vai importar tanto.

**Thiago Caetano:** Ô,

**Guilherme Moreira:** Okay.

**Thiago Caetano:** ô, Moreira, dúvida. Essa negociação com taxa, geralmente a taxa é menor ou a taxa maior?

**Guilherme Moreira:** menor.

**Thiago Caetano:** Tá. É porque dependendo do fundo aqui a Renegu acho que tempos dois, tempos quatro não tem mínima ali, mas a 11, se eu não me engano, tem a Reneg, ela tem que ela tem que passar pelos critérios de eligibilidade também, tá? E aí,

**Guilherme Moreira:** Sim,

**Thiago Caetano:** Didico,

**Guilherme Moreira:** sim.

**Thiago Caetano:** às vezes a gente deveria estar recebendo isso, tá, para validar o critério.

**Adriano Joaquim:** Mas se a gente recebeu o novo valor de aquisição, novo valor de novo valor nominal e a data de vencimento a gente mesmo consegue calcular,

**Thiago Caetano:** A gente calcula verdade

**Adriano Joaquim:** né? Isso. Então não precisa receber a taxa, tá? Aí é só uma questão de parametrizar o critério de elegibilidade paraa renegociação, pra gente conseguir validar isso toda vez que tiver.

**Thiago Caetano:** boa. Perfeito.

  
  

### **00:20:31**

  

**Adriano Joaquim:** О.

**Rodrigo Silva De Carvalho:** Mas eu eu fiquei com dúvida com relação a isso. Se a gente tem valor mínimo de acordo com o fundo, se for uma decisão judicial, n se for uma reestruturação compulsória, a gente precisa fazer uma resolução e depois vender de novo. É isso? Porque aquele fundo tem um valor mínimo de taxa.

**Thiago Caetano:** Não. Yeah. Não, acho, acho que não, Rodrigo, acho que é tema diferente, tá? Eh, seria uma RENG por decisão judicial, o caso que você tá falando.

**Rodrigo Silva De Carvalho:** Uhum.

**Thiago Caetano:** E aí a taxa vai ficar menor do que a taxa mínima de sessão do fundo.

**Rodrigo Silva De Carvalho:** Isso.

**Thiago Caetano:** É isso?

**Rodrigo Silva De Carvalho:** Esse seria o cenário. Exato.

**Thiago Caetano:** E isso pode acontecer no auto 11.

**Rodrigo Silva De Carvalho:** Eu acho que não depende muito de fundo, né? decisão judicial. Eu não sei se a gente teve volume desse cenário,

**Thiago Caetano:** Ah.

**Rodrigo Silva De Carvalho:** Elisa, mas eu só tô pensando aqui se isso eventualmente acontecer. Se for um volume pequeno, a gente trata de uma forma, né, medida de contorno, ou se isso efetivamente acontece no maior volume, como é que a gente trataria isso para não deixar pendurado aqui na engenharia?

  
  

### **00:21:47**

  

**Rodrigo Silva De Carvalho:** E aí seria um fluxo sistêmico para isso, né? faz a resolução, depois vende de novo. Enfim, só tô exercitando aqui. M.

**Elisa Basbaum De Souza Vieira:** Eu confesso que eu não sei.

**Thiago Caetano:** Eu eu acho que isso é extra, tá, Rodrigão? Seria um passo dois aqui da implementação, porque teria que rever processos daqui e daí também. Concorda? Tipo, um se se existe esse cenário, dois, qual volumetria? três. Qual que é a taxa do fundo? Se realmente fica baixo ou não?

**Elisa Basbaum De Souza Vieira:** É que o problema, o medo, Thiago, se acontecer, a gente vai ter como contornar contornar

**Thiago Caetano:** Tem tem como

**Elisa Basbaum De Souza Vieira:** via tecnologia ou por exemplo num front de vocês, as pessoas conseguem fazer coisas também?

**Thiago Caetano:** assim?

**Elisa Basbaum De Souza Vieira:** É, é que o nosso medo é a gente lançar o essa nova todo aqui, a gente descobrir que tem processos que não vão funcionar e nosso time ficarado tendo que ficar fazendo isso até a gente talvez conseguir resolver. Caso então não tenha resolvido, tenha no fronte da da canasta lá que te hub e tal, eles conseguem fazer alguma ação em cima dos contratos ou tudo vai ter que ser para PI?

  
  

### **00:23:08**

  

**Thiago Caetano:** Ah, assim, a gente eles, você diz a gente ou eles acreditam?

**Elisa Basbaum De Souza Vieira:** a operação creditas, fazer alguma a coisa que precisa fazer, não está contemplado o que a gente vai entregar, por exemplo.

**Thiago Caetano:** Não vejo esse cenário não. Acho que independente a gente consegue ajustar aqui no fluxo. Seria algo que eu não eraria vocês, não, tá? pelo menos de pronto mouse eu não vejo um cenário onde isso vai acontecer muito.

**Rodrigo Silva De Carvalho:** Mas é uma validação que você precisa fazer, Gon ou isso aqui é uma certeza? Só pra gente tirar isso aqui do nosso radar,

**Thiago Caetano:** Não,

**Rodrigo Silva De Carvalho:** não não trazer isso pra primeira entrega,

**Thiago Caetano:** eu eu não.

**Rodrigo Silva De Carvalho:** entendeu?

**Thiago Caetano:** Então eu acho que a Elise tá falando de termos mais gerais e você um caso específico, né?

**Rodrigo Silva De Carvalho:** Sim.

**Thiago Caetano:** Ou você também tá perguntando de termos gerais. Yeah.

**Rodrigo Silva De Carvalho:** em termos gerais, mas pegando esse caso como exemplo,

**Thiago Caetano:** Cara, eu não consigo bater esse martelo porque eh eu não conheço 100% dos processos de vocês. Por isso que eu inclusive eu até mandei mensagem pro Rafa mais cedo.

  
  

### **00:24:15**

  

**Thiago Caetano:** Eh, acho que ele tá entrando aqui, a gente pode tirar essa dúvida com ele, porque do que a gente mapeou ali, desenhou no começo da reestrinturação, tava tudo comportado, tá? Agora, se vai ter algum casinho específico extra que passou do nosso radar, eu acho que ele tem mais contexto do que eu aqui para falar para vocês, mas independente se tiver ou não, eu acho que desenvolvimento do nosso ladro de vocês aí vai ser coisa rápida.

**Elisa Basbaum De Souza Vieira:** Beleza. Mais alguma coisa, gente? Pronto. Nossa.

**Rodrigo Silva De Carvalho:** Tem um tema que eu não sei, eu não entendi na última agenda se ele vai ficar para uma fase dois ou se a gente ainda precisa discutir esse processo internamente e depois junto com o time canastra, que é com relação às custas da retomada. O Macedo deu uma pincelada aqui na última semana, falou que a gente não tem isso no detalhe, que não é um fluxo sistêmico nosso ainda. Elisa, eh, não sei se você tem essa visão de como isso funciona hoje, mas aparentemente não há essa segregação ali. A gente só reporta o valor total do pagamento

**Elisa Basbaum De Souza Vieira:** Como pelo Knab ou fora do Knab?

**Rodrigo Silva De Carvalho:** pelo Knab.

  
  

### **00:25:56**

  

**Rodrigo Silva De Carvalho:** Uhum.

**Elisa Basbaum De Souza Vieira:** Hum. É, eu lembro que eu tinha perguntado, mas eu não tenho contexto de como é não.

**Rodrigo Silva De Carvalho:** Tá. E é,

**Elisa Basbaum De Souza Vieira:** Daí na PI falta saber como vai mandar pela PI.

**Rodrigo Silva De Carvalho:** não, não tem essa separação, né? Em teoria isso não seria um problema para essa primeira fase.

**Elisa Basbaum De Souza Vieira:** Так.

**Rodrigo Silva De Carvalho:** E aí, ô Gão, não sei se do lado de vocês seria um problema ou a gente vai seguir com o exis.

**Thiago Caetano:** Existe. Eh, se eu não me engano, Rod, quem vai ter contexto isso é o João Machado do lado de vocês. É um Machadão,

**Elisa Basbaum De Souza Vieira:** João,

**Thiago Caetano:** não é João Machadão.

**Elisa Basbaum De Souza Vieira:** que era aqui?

**Thiago Caetano:** AFA Machado. Fa machado. Eu acho que é um processo manual lá do dado do lado deles, tá? Essas custas de retomada. E aí eles enviam as notas pro fundo pagar.

**Elisa Basbaum De Souza Vieira:** Ah, não, mas não não há essa parte. A gente, tá falando da parte tá retomada em si.

  
  

### **00:27:00**

  

**Elisa Basbaum De Souza Vieira:** Depois que retomou, que a gente tem que fazer o provisionamento depois abaixo da venda.

**Thiago Caetano:** Sim,

**Elisa Basbaum De Souza Vieira:** As custas elas entram porque nessa parte do ra Machado eu entendo que a parte de quando o fundo tá pagando pelas custas, né? Então durante o processo ou não?

**Thiago Caetano:** isso. É isso que eu quis dizer.

**Elisa Basbaum De Souza Vieira:** Ou é depois?

**Thiago Caetano:** É isso que eu quis dizer.

**Elisa Basbaum De Souza Vieira:** Mas aí a gente aqui tá na dúvida do depois do depois que a gente já retomou o veículo, onde a gente enfia elas, porque aí a gente tem que o fundo já pagou por elas, mas não necessariamente o cliente quitou,

**Thiago Caetano:** F. Yeah.

**Elisa Basbaum De Souza Vieira:** é uma aumenta na dívida, então ele entra ali no saldo devedor do cliente.

**Thiago Caetano:** Realmente não sai de tipo pelo Rodrigo que falou, entendi que não é algo sistêmico aí do lado de vocês, né?

**Rodrigo Silva De Carvalho:** Ah.

**Elisa Basbaum De Souza Vieira:** É no kinab debaixo de venda.

**Thiago Caetano:** Ah, não. Então, se tá embutido o valor ali, não tem problema. A gente continua recebendo e contabilizando da mesma maneira que tá hoje.

**Elisa Basbaum De Souza Vieira:** Так.

**Rodrigo Silva De Carvalho:** É o que o Macedo falou na última agenda é que a gente só reporta o valor total.

**Guilherme Moreira:** M.

**Rodrigo Silva De Carvalho:** O que a gente não faz é especificar quais foram os valores,

**Thiago Caetano:** Essa essa segregação,

**Rodrigo Silva De Carvalho:** só isso.

**Thiago Caetano:** né, pra gente não tem problema nenhum.

**Guilherme Moreira:** Perfetto.

**Elisa Basbaum De Souza Vieira:** Então tá bom. Então, fechou.

**Thiago Caetano:** Beleza.

**Elisa Basbaum De Souza Vieira:** Uhum. É chato.

**Thiago Caetano:** Fechou, turma. Eu vou vou atrás dessa dúvida sua aqui, Rodrigo, pra gente ver se tem algum gap aqui no

**Rodrigo Silva De Carvalho:** Tá, a gente abre uma trad ali no canal só para ficar documentado e a gente vai tratando no SIM para ganhar mais velocidade.

**Thiago Caetano:** fechou,

**Rodrigo Silva De Carvalho:** Beleza?

**Thiago Caetano:** valeu, turma.

**Rodrigo Silva De Carvalho:** Valeu pessoal, bom dia.

**Elisa Basbaum De Souza Vieira:** No.

**Rodrigo Silva De Carvalho:** Até mais.

**Adriano Joaquim:** Valeu,

**Rodrigo Silva De Carvalho:** M.

**Adriano Joaquim:** obrigado.

**Maíra Pincerato:** Gente,

**Adriano Joaquim:** Tchau.

**Maíra Pincerato:** tchau.

**Ingrid Rodrigues:** Obrigada,

  
  

### **A transcrição foi encerrada após 00:29:16**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr