# ð Anotações  

 8 de abr. de 2025

## Minuto | Cartão de Crédito | Mitigação

Convidados [Eric Ferreira](mailto:eric.ferreira@creditas.com) [Diogo Nunes](mailto:diogo.nunes@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Gleison Silva](mailto:gleison.silva@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Marina Leal~~](mailto:marina.cardoso@creditas.com)

Anexos [Minuto | Cartão de Crédito | Mitigação](https://www.google.com/calendar/event?eid=M3BvOTg4cGxmdXNzbnFtaDlhNXViM2U5cDUgZXJpYy5mZXJyZWlyYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.drmn0semuvn8) 

  

### Resumo

Eduardo Maçan, Diogo Nunes, Jonattas Pedroso, Gleison Silva e Eric Ferreira discutiram um vazamento crítico de dados de cartão de crédito (660.000 registros) na Minuto, identificado por Eric Ferreira e confirmado por Jonattas Pedroso como prática comum no mercado, apesar de arriscada e não-conformidade PCI.  A solução imediata envolve armazenamento seguro temporário dos dados com posterior exclusão, utilizando KMS da AWS, além da limpeza de dados antigos e discussão com a área de negócios para reduzir o período de armazenamento, com o envolvimento de Diogo Nunes e da equipe de segurança de dados (Ida).  Os próximos passos incluem implementar a solução de curto prazo, conscientizar os consultores sobre canais seguros e avaliar soluções de longo prazo como migração para SRE com filas (SQS ou RabbitMQ) e uma tela de captura integrada ao sistema (ainda problemático para o negócio).

### Detalhes

  - **Apresentações e Introduções:** A reunião iniciou com apresentações dos participantes: Eduardo Maçan, Diogo Nunes, Jonattas Pedroso, Gleison Silva e Eric Ferreira ([00:00:00](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.lztu00nto5iz)).  Jonattas Pedroso, recém-chegado à equipe de seguros, descreveu sua experiência anterior em gestão e áreas técnicas em fintechs.  Os outros participantes apresentaram seus papéis na Creditas, incluindo segurança da informação e infraestrutura de nuvem ([00:06:57](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.ewqh8xwyse7)).
  - **Vazamento de Dados de Cartões:** Eric Ferreira relatou um problema crítico envolvendo o armazenamento de dados completos de cartões de crédito (número, nome, CVV e data de validade) no banco de dados da Minuto, com aproximadamente 660.000 registros.  Jonattas Pedroso confirmou a existência desses dados e explicou que essa prática é padrão no mercado de corretoras ([00:09:44](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.ntbnvhkknj4r)).
  - **Fluxo de Negócios e Armazenamento de Dados:** Jonattas Pedroso identificou dois problemas: um fluxo de negócios frágil, com dados de cartão sendo coletados por canais inseguros (WhatsApp, e-mail, telefone), e um problema técnico relacionado à forma como esses dados são armazenados. Eles explicaram que o dado é utilizado para transmissão à corretora e renovação automática, sendo posteriormente arquivado ([00:10:44](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.xbv8txfko8c)).
  - **Soluções Propostas:**  Eric Ferreira e Jonattas Pedroso apresentaram uma solução para mitigar o risco, envolvendo o armazenamento seguro dos dados por um curto período antes da transmissão e posterior exclusão.  Eles discutiram alternativas como o uso do KMS da AWS para criptografia e a possibilidade de eliminar a necessidade do armazenamento prolongado, impactando a renovação automática ([00:12:56](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.y7oldsdc0xqb)) ([00:14:40](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.v5dr0ue028lg)).
  - **Riscos e Conformidade PCI:** Jonattas Pedroso destacou os riscos de conformidade PCI relacionados ao armazenamento de dados de cartão, com potenciais multas.  Eles mencionaram a necessidade de uma análise de risco e a possibilidade de classificação em nível L4 devido ao volume de transações ([00:15:53](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.3hf7cjd89mbj)).  A equipe concordou que a solução proposta não elimina completamente o risco, mas o reduz significativamente ([00:16:49](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.iqwms9sm70bl)).
  - **Ações para Mitigação de Riscos:** Eduardo Maçan sugeriu uma limpeza dos dados antigos, inúteis, do banco de dados,  enquanto a conversão para um armazenamento seguro para os dados úteis deve ser priorizada. A necessidade de uma discussão com a área de negócios para reduzir o período de armazenamento dos dados foi destacada ([00:16:49](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.iqwms9sm70bl)). Diogo Nunes sugeriu envolver a área de negócios e a equipe de segurança de dados (Ida) no processo ([00:17:58](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.li3bs7m0cs05)).
  - **Implicações Técnicas e Arquitetura:** Jonattas Pedroso descreveu a complexidade da arquitetura atual, com seis pontos de falha potenciais para vazamento de dados ([00:19:09](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.bnmfqktl74h)). Eles propuseram uma solução para criptografar e proteger os dados desde a entrada até a transmissão final. A equipe discutiu a automatização da transmissão para seguradoras via API, reconhecendo que nem todas as seguradoras possuem APIs disponíveis ([00:20:02](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.nwcn3kwalh6j)).
  - **Próximos Passos e Ações Futuras:**  A equipe concordou em abordar os pontos de risco e implementar uma solução de curto prazo, com o entendimento de que é um primeiro passo para resolver o problema a longo prazo ([00:24:29](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.adj9oem3vua8)). Foi mencionado a necessidade de conscientização da equipe de consultores sobre o uso de canais seguros para a coleta de dados de cartões ([00:28:02](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.t0iy2lzc2wqq)).  A possibilidade de migrar para uma solução baseada em SRE e o uso de filas como SQS ou RabbitMQ foram também discutidas ([00:23:14](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.3kl46gum5v2g)).  A implementação de uma tela para captura de dados diretamente no sistema, como uma fase posterior da solução, foi sugerida, porém essa ideia foi considerada problemático por afetar o processo de negócios ([00:30:50](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.y0169hrlsnj3)) ([00:32:30](https://docs.google.com/document/d/1ZfaFpXlzFYDXXHSfUA-eTQbWry-9mCbGpm8Cr3_4z1k/edit?ouid=108913238464406425154#heading=h.ghc1ugjkspfc)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=gJhuGAdPR3neWa2YjyPjDxISOA8MCwMyBwiKAiAAGAUI)

# ð Transcrição  

 8 de abr. de 2025

## Minuto | Cartão de Crédito | Mitigação - Transcrição

### 00:00:00

   
**Eduardo Maçan:** nessa área pode passar Yeah. O Eric falou alguma coisa?  
**Diogo Nunes:** Вот.  
**Eduardo Maçan:** Mandei um alô lá.  
**Diogo Nunes:** Boa.  
**Eduardo Maçan:** Eu poderia começar falando com vocês, mas eu também vou eu também vou assistir a apresentação pela primeira vez.  
**Jonattas Pedroso:** Olá,  
**Eduardo Maçan:** Lou Jonat.  
**Jonattas Pedroso:** boa tarde. Desculpa o atraso.  
**Diogo Nunes:** Tarde,  
**Eduardo Maçan:** É, eu mandei um ping pro Eric  
**Jonattas Pedroso:** que eu  
**Eduardo Maçan:** também.  
**Jonattas Pedroso:** tava fui saindo de One atraser um pouquinho mais.  
**Eduardo Maçan:** Vocês já se conheciam?  
**Diogo Nunes:** Eu  
**Eduardo Maçan:** Eh, Diogo e Gon  
**Diogo Nunes:** acho  
**Gleison Silva:** Угу.  
**Jonattas Pedroso:** Não,  
**Diogo Nunes:** que eu conheci  
**Eduardo Maçan:** Jonatas.  
**Diogo Nunes:** ele no escritório. Não,  
**Jonattas Pedroso:** acho que eu devo ter visto no escitório, mas a gente não foi formalmente apresentado.  
**Diogo Nunes:** tá, então foi isso. É muita gente o tempo inteiro. Praticamente não fico na mesa em person.  
**Eduardo Maçan:** Vou aproveitar enquanto o Eric não chega para fazer umas apresentações. Então o Jonatas é bom.  
   
 

### 00:06:57

   
**Eduardo Maçan:** Fala aí, Jonath, de onde você  
**Jonattas Pedroso:** Boa.  
**Eduardo Maçan:** vem.  
**Jonattas Pedroso:** Eh, cara, cheguei. vai completar o mês agora, dia 10, eh, pouco tempo, então ainda tá pegando bastante contexto. Chego como príncipe do time de seguros. Eh, já trabalhei nesse papel em outros lugares também, sempre focado no mercado financeiro, trabalhei com banco, trabal a curiosidade que eu sempre falo, eu trabalhei como gestão também por bastante tempo, trabalhei uns 5 anos e meio de gestão, mas já tem uns uns dois que eu tô na área técnica. E acho que é isso, cara. Trabalhando em alguns algumas fintecs por aí. Foi aí que brilhou o olho da Creditas também.  
**Gleison Silva:** Ou  
**Diogo Nunes:** Bem-vindo, seja bem-vindo, Jonatas.  
**Jonattas Pedroso:** Obrigado.  
**Diogo Nunes:** Eu sou o Diogo. Hoje eu fico aqui com a parte de Infossec um todo, governança segurança. Fica aqui comigo, então a casa inteira. Falou de segurança, geralmente que não seja os homens que anda com arma. Sou eu.  
**Jonattas Pedroso:** Boa.  
   
 

### 00:07:55

   
**Jonattas Pedroso:** Estamos no lugar certo.  
**Diogo Nunes:** Boa.  
**Gleison Silva:** Boa, Jonata, seja bem-vindo aí, cara. Eh, eu sou o Gisson. Eu tô à frente do time de APSEC, Cloudsec, engenharia de cyber na torre do Diogo. Aí eu respondo pro Diogo. E sinta-se à vontade se precisar de qualquer coisa. Eu também não tenho muito tempo de creditas, vou completar 5 meses aí, mas se precisar de qualquer coisa, eu fico à disposição, cara. Mais uma vez, seja bem-vindo aí.  
**Jonattas Pedroso:** Bom demais.  
**Diogo Nunes:** É tipo 10 anos aqui, tá, Gon? que você ainda  
**Gleison Silva:** Ah.  
**Diogo Nunes:** não pegou essa conta  
**Eduardo Maçan:** É, pois  
**Diogo Nunes:** ainda.  
**Eduardo Maçan:** é. Eu ia comentar porque acho que a gente entrou praticamente junto. Então também se eu completei seis agora, foi muito. Tem que fazer as contas. Setembro.  
**Jonattas Pedroso:** 5 meses é bastante, pô. Não tem mais desculpa não, né?  
**Gleison Silva:** É, não, já passou muito, muita água debaixo dessa  
**Eduardo Maçan:** É,  
**Gleison Silva:** ponte  
   
 

### 00:08:41

   
**Eduardo Maçan:** não,  
**Gleison Silva:** aí já.  
**Eduardo Maçan:** eu já completei seis. Tô indo pro sétimo mês agora no meio de de abril.  
**Gleison Silva:** Boa. Ja.  
**Eric Ferreira:** Fala aí, pessoal. Desculpa o atraso aí. tava na reunião lá de de e que não acabou ainda, tive que fugir de lá para vir para cá, porque senão  
**Eduardo Maçan:** Boa.  
**Jonattas Pedroso:** О.  
**Eric Ferreira:** lá tá enrolado  
**Diogo Nunes:** Bora.  
**Eric Ferreira:** ainda, viu, maçã? Tá enrolado  
**Eduardo Maçan:** Oi.  
**Eric Ferreira:** lá, tá enrolado com a MLE ainda. Não tá, não tá rolando, fluindo então. Mas outro problema de cada vez. Vamos, vamos tratar o problema daqui primeiro e lá depois  
**Gleison Silva:** H  
**Eric Ferreira:** eu resolvo em outra em outra jornada aí.  
**Eduardo Maçan:** Depois me conta. Vamos lá.  
**Eric Ferreira:** Bom, te conta sim. Eu sei que você tá tá curioso aí sobre esse rolo aí.  
**Eduardo Maçan:** Eu mais do que curioso, eu estou assim com os com um olhar bastante próximo desse assunto. Eh, vamos lá.  
**Eric Ferreira:** Vamos lá.  
**Eduardo Maçan:** Mas v vamos por daqui agora.  
**Eric Ferreira:** Deixa eu contar o o o acho que na época que o Diogo tava entrando aqui na na voltando, né, para casa aqui, a gente abriu uma tradzinha com ele faz uns três meses já, três, qu meses já que a gente abriu uma trade.  
   
 

### 00:09:44

   
**Eric Ferreira:** A Marina tava cheia de preocupações ali com relação a minuto, né? E aí uma das preocupações era com relação ao cartão, né? E recente, vira e mexe, ela me manda um print ali. Ah, teve vazamento de dados em tal lugar. V, outro dia ela me mandou um vazamento de dados ali. Eu falei, Marina, do dia que você me mandou aqui, eu já tava pensando que o vazamento fosse nosso, né? Já tava escrevendo minha despedida aqui pro pessoal já, porque eu tava desespertado aqui, o susto que ela me deu, né? Mas eh, a gente brinca, mas é um negócio bastante crítico aqui com relação a minuto, que o pessoal armazena os dados abertos de cartão no banco de dados. Então é é um é um é e e quantos quantos quantos milhões de dados vocês pegaram lá, Jonas?  
**Jonattas Pedroso:** Eu  
**Eric Ferreira:** Quantos mil cartões você você viu que tinha na base?  
**Jonattas Pedroso:** peguei 660.000 dados de cartões,  
**Eric Ferreira:** Sem aí é completo, tá? Número, nome,  
**Jonattas Pedroso:** CVV e tudo mais. É isso.  
**Eric Ferreira:** TV, data. E por que que a gente armazena isso? Porque é padrão do do do do do mercado corretor, né?  
   
 

### 00:10:44

   
**Eric Ferreira:** Pelo que eu entendi aí,  
**Eduardo Maçan:** Tá, mas  
**Eric Ferreira:** não é uma  
**Eduardo Maçan:** então isso assim, você estão me dizendo que desde que a minuto é minuto, muito antes de ser nossa, que a gente tá gravando, deve ter cartão então de 20 anos atrás. Yeah.  
**Jonattas Pedroso:** Isso tem cartões  
**Eric Ferreira:** cartão  
**Jonattas Pedroso:** muito  
**Eric Ferreira:** no meio também, né? Mas é  
**Gleison Silva:** Так.  
**Eric Ferreira:** muito cartão mesmo.  
**Jonattas Pedroso:** tem muito cartão. Eu acho que até para iniciar a conversa, gente, a gente poderia dividir em duas partes, né? O primeiro é um problema de fluxo de negócio e o segundo, que é o que a gente tá atuando, é um problema mais técnico, como a gente armazena isso, né? Então acho que isso que o Eric comentou, existe um fluxo de negócio ali um pouco mais frágil, né? Que o cliente ele acaba passando os dados de cartão via WhatsApp, via telefone ou via e-mail.  
**Eric Ferreira:** M.  
**Jonattas Pedroso:** E o consultor como eh alguém de confiança, vai lá e imputa esse pega esse dado e imputa esse dado dentro do sistema e esse e esse sistema salva no banco de dados porque posteriormente ele é usado para fazer transmissão ali paraa corretora e para fidelização automática, né, na hora da renovação.  
   
 

### 00:11:52

   
**Jonattas Pedroso:** O quente  
**Eric Ferreira:** Inclusive,  
**Jonattas Pedroso:** foi  
**Eric Ferreira:** inclusive vocês, né, se vocês forem fazer seguro na minuto, possivelmente o corretor vai pedir esses dados para vocês se vocês quiserem pagar por cartão.  
**Jonattas Pedroso:** isso,  
**Eric Ferreira:** Eu eu eu passei uma situação meio, o cara me pediu pro slack aqui a informação, né? Tava renovando aqui. Falei: "p\*\*\*  
**Gleison Silva:** M.  
**Jonattas Pedroso:** isso. E aí a gente tem algumas  
**Diogo Nunes:** Na hora, na hora que a gente rodar a ferramenta aí de detecção de PI, vai cair seu cartão.  
**Eric Ferreira:** tá louco. Terrível, cara. A sensação não não é agradável, né? E aí isso acontece por slack, acontece por WhatsApp, acontece por e-mail, acontece por telefone, acontece e e a gente não precisa, no final das contas, a gente não precisa desse dado porque a gente não vai receber a grana desse cartão, a gente só vai fazer a transmissão paraa seguradora com esse dado, né? Então é eh aí o Jonatão a gente precisa dessa informação e depois lá vai usar depois de um ano lá na renovação de novo, né? quando você vai transmitir de novo. Aí a gente até levantou uma lerry lá, falou: "Gente, qual que é o atrito de vocês pedirem essa informação de cartão de novo, alegar que ah, a gente faz a validação no momento da renovação, tal?  
   
 

### 00:12:56

   
**Jonattas Pedroso:** Угуm.  
**Eric Ferreira:** Talvez a gente persistir esse dado por menos tempo, né? Então, ah, transmitiu na primeira vez, a gente já já estão dando uma solução aqui, tá? Tô contando um pouco da solução. Transmitir a proposta, transmitir aí, já vou lá e expurgo o dado, tchau, né? Esse dado pica aqui por um curto período de tempo. Com relação ao que tá armazenado, a gente expurgaria tudo, tudo, tudo que tá na base, né? Eh, e aí reteria só o que tá pré-transmissão, né? Enquanto  
**Jonattas Pedroso:** Sì.  
**Eric Ferreira:** a pré-transmissão, a gente mantém mantém em um local seguro, que Jonas tem uma solução de armazenamento seguro, né? Talvez utilizando aí alguma coisa na na WS, né? E aí, uma vez transmitido, eh, eh, espurgo o dado. Só que aí a gente perde enquanto negócio com relação a uma renovação automática. Caso eu quisesse fazer uma renovação automática, falar, manda pro cliente lá a police, né? Ó, essa aqui é a sua nova police do ano de 2026, né? Clica aqui para confirmar, transmitiria automaticamente pra seguradora sem atrito humano, né? E isso a gente vai ter que perder porque vai ter que entrar em contato com o cliente para fazer essa esse  
   
 

### 00:14:02

   
**Jonattas Pedroso:** Mhm.  
**Eric Ferreira:** esse contato aí para perder a para pegar o novo dado.  
**Diogo Nunes:** Boa.  
**Eric Ferreira:** Mas  
**Diogo Nunes:** Só  
**Eric Ferreira:** é  
**Diogo Nunes:** uma  
**Eric Ferreira:** isso.  
**Diogo Nunes:** pergunta, então, nesse nesse fluxo de renovação, a gente verifica se o cartão tá válido, etc. Faz alguma transação de teste antes de fazer renovação ou não? Nada.  
**Eduardo Maçan:** Não, a gente não tem processamento de cartões aqui, né? Até onde você tem.  
**Eric Ferreira:** Não.  
**Diogo Nunes:** Eu  
**Jonattas Pedroso:** Não,  
**Diogo Nunes:** lembro que a gente tinha uma coisa do benefício, mas não é o escopo de vocês. Eu acho que  
**Eduardo Maçan:** Yeah.  
**Diogo Nunes:** é mais pro  
**Jonattas Pedroso:** não.  
**Diogo Nunes:** É,  
**Jonattas Pedroso:** Naquele ditas inteiro a gente não lida com isso. Eu fiz o trabalho de conversar com algumas pessoas e a gente não tem, a gente delega toda essa parte, inclusive  
**Diogo Nunes:** é,  
**Jonattas Pedroso:** essa parte  
**Diogo Nunes:** a  
**Jonattas Pedroso:** do  
**Diogo Nunes:** carterização  
**Jonattas Pedroso:** benefício.  
**Diogo Nunes:** fica na bit. A carterização  
**Jonattas Pedroso:** Isso  
**Diogo Nunes:** fica na bit  
**Jonattas Pedroso:** a  
   
 

### 00:14:40

   
**Diogo Nunes:** capital.  
**Jonattas Pedroso:** gente, isso a gente não tem nenhum sistema de pagamento, mas de toda forma assim, essa parte aí que até comentou para mim isso é business. Assim, eles definem como vai funcionar, inclusive os riscos que a gente tá correndo. O que o é que a comentou aqui, a gente arquitetou uma solução aqui, é de como trafegar esse dado da forma mais segura possível, né? Então, a equipe ele na ponta eh eh salvando ele dessa forma e uma forma mais segura de ter a chave de eh desse criptografia dele, porque é uma criptografia assimétrica, a gente precisa saber o código depois para exibir no front do nosso sistema aqui que o consultor usa. Então assim, como a gente arquitetar, a gente desenhou a solução para, pô, vamos garantir pelo menos de ponta a ponta que o negócio tá sendo trafegado através de token, não o próprio cartão aberto ou ele minimamente ali em base 64 não vai resolver nada, né? Então a gente pensou numa solução utilizando serviços, o KMS da WS mesmo parafar isso. Eh, entretanto, a gente ainda incide em riscos, né? Eh, essa chave ela é acessível de um um de um certo nível de segurança.  
   
 

### 00:15:53

   
**Jonattas Pedroso:** As pessoas ainda podem ter acesso a isso. Se fizer select no banco, não vai ter mais. Isso pelo menos é um ponto positivo. Eh, o fato da gente armazenar o dado de cartão caracteriza a gente na regra do PCI, caso que a gente não é. Então, entra em questões de multa e tudo mais. Eh, até tinha mostrado um artigo tanto pro do próprio Pai mesmo, pro Maçã e pro Eric, como trabalhei em banca era bem próximo dessas paradas assim. Então, incide em multa pra gente.  
**Eric Ferreira:** A  
**Jonattas Pedroso:** E  
**Eric Ferreira:** regra poderia armazenar isso daqui de jeito nenhum. Essa é a  
**Jonattas Pedroso:** é  
**Eric Ferreira:** real.  
**Jonattas Pedroso:** até o nível de transações, não, né? Acho que passou de 20.000 transações anuais, já não pode mais. Eh,  
**Diogo Nunes:** você já muda a classificação do PSI, né? E a multa  
**Jonattas Pedroso:** e esse  
**Diogo Nunes:** ela é ela é azedinha. A multa é azedinha.  
**Jonattas Pedroso:** é, ela vai por level, né? vai do L1 até o L5 e a gente acho que já pelo nível que a gente armazena de transações que a gente tem de fechamento de seguros, a gente estaria mais ou menos ali no L4, assim, é bastante.  
   
 

### 00:16:49

   
**Jonattas Pedroso:** Ч.  
**Eric Ferreira:** Isso que eu comentei,  
**Diogo Nunes:** Boa.  
**Eric Ferreira:** mitigar  
**Diogo Nunes:** Ah.  
**Eric Ferreira:** mesmo, tá gente? Não vai ser uma solução que vai resolver, tá? Que a gente vai tomar multa, tal. A gente vai tentar de reduzir ali  
**Eduardo Maçan:** É  
**Eric Ferreira:** o aado  
**Eduardo Maçan:** assim, acho que é  
**Eric Ferreira:** se vier.  
**Eduardo Maçan:** aí a gente vai ter que tipo 660.000, seguramente 99% desses aí já são inúteis. Não sei se 99, mas enfim, um número muito bem mais próximo do 100 do que do zero. Isso com certeza. Eh, a gente tem que limpar. Eh, e aí essa essa conversão para alguma algum armazenamento seguro no no tempo em que essa informação é útil é o mínimo. Aí assim, a questão da da renovação, cara, a gente vai ter que levar para negócio, porque eu não vejo, eu eu particularmente eh sou a a vertente técnica aqui, né? É, claro, tenho os meus pares de negócio e produto ali para Acho que produto também não tá muito confortável com isso, mas eh o negócio tem que entender que a gente não deveria guardar esse negócio por um ano, né?  
   
 

### 00:17:58

   
**Diogo Nunes:** Boa. aqui o que que eu acho pegando, pegando, começando pela parte de negócio, cara, tô contigo, maçã, eu acho que a gente precisa bater um papo com ele se precisar de algum apoio, tô aqui à disposição. Eh, se precisar de alguma apoio para defender esse ponto sobre a questão de exclusão, cara, é o caminho. Eu acho que vale depois, Gon envolver a ida para dar uma pincelada ali na algumas questões de risco que a gente possa ter, principalmente nessa questão do que toca a o PC e etc. Vale envolver ela. Acho que é uma frente bem cross ali com ela. E qual que foi a a preocupação técnica, Janta, que você viu sobre sobre arquitetura? Eu não sei se você já tem um desenho que você gostaria de compartilhar. Tá.  
**Jonattas Pedroso:** Tenho sim, posso compartilhar com vocês. Eh, o ponto é que a gente assim, pegando as palavras aqui do do Eric, do Massante, vai mitigar o problema, porque hoje, para você ter noção, tá até com o desenho aberto aqui, eu posso depois mandar pra gente até marcar uma agenda, só falar disso, só o consumir todo o tempo, eh, ele passa por seis componentes sistêmicos o dado aberto.  
   
 

### 00:19:09

   
**Jonattas Pedroso:** Então, assim, são seis pontos de falha onde o dado pode vazar. Inclusive ele vai pro rapq na nossa cloud. Então o rapq fica hospedado na MPQ. Então assim  
**Eric Ferreira:** Fazendo  
**Jonattas Pedroso:** fica  
**Eric Ferreira:** P.  
**Jonattas Pedroso:** isso. Então aí te manda o dado para lá e  
**Eduardo Maçan:** A MPQ  
**Jonattas Pedroso:** consome  
**Eduardo Maçan:** não é o  
**Diogo Nunes:** Por  
**Eduardo Maçan:** não  
**Diogo Nunes:** quê?  
**Eduardo Maçan:** é o protocolo.  
**Jonattas Pedroso:** é Cláudio MPQ.  
**Diogo Nunes:** Cola  
**Eduardo Maçan:** Ah, tá. Eu entendi.  
**Jonattas Pedroso:** Isso  
**Eduardo Maçan:** A MPQ.  
**Jonattas Pedroso:** é o Cloud MPQ a gente armazena lá e a gente manda para lá e volta. Então assim, eh, tem esse outro duplo fator de risco também, né? E mas sim, cara, tecnicamente o que eu posso falar é que a gente vai eh não tem um do cenário que a gente tem hoje, a gente não tem uma dificuldade técnica. Acho que é muito mais expor a solução porque a gente tem e esse problema, que acho que até o o mote que o EG trouxe aqui pra gente, né?  
   
 

### 00:20:02

   
**Jonattas Pedroso:** Eh, o que a gente vai fazer é o mínimo para salvar esse dado desde quando a gente já recebe ele até a ponta final, ele criptografado e minimamente com uma forma mais difícil de conseguir a chave simétrica. É mais ou menos isso que a gente tá planejando. Eh, porque depois a gente, novamente repetindo, a gente precisa abrir esse dado de cartão de novo, porque o consultor ele realmente ele copia do nosso sistema e põe no site da seguradora ali para fazer a transmissão, né? Então, a gente precisa decriptar esse dado do cartão novamente.  
**Eric Ferreira:** Aí a gente pode até fazer alguma coisa relacionada a risco  
**Jonattas Pedroso:** Eh, Eh, Ja.  
**Eric Ferreira:** pra gente também tirar essa essa etapa aí de control C, conttrol V. A transmissão tinha que ser automática pelo nosso sistema também. Da mesma forma que a gente tá fazendo lá com relação ao plano outros lá de evitar aí no site da seguradora. Essa é mais uma que meigo aí ao site, né, também. Então,  
**Eduardo Maçan:** Mas  
**Diogo Nunes:** О.  
**Eduardo Maçan:** as seguradoras têm APIs de para transmissão? Todas elas não  
**Eric Ferreira:** 100% não, 100% Agradeço.  
**Jonattas Pedroso:** Não, nem as maiores tem mais ou menos.  
   
 

### 00:21:13

   
**Jonattas Pedroso:** acho que é mais Porto.  
**Eduardo Maçan:** afal  
**Jonattas Pedroso:** Eh, tinha uma  
**Eduardo Maçan:** não ajuda a gente ajudar  
**Jonattas Pedroso:** Tenês  
**Eduardo Maçan:** também, né? Yeah.  
**Jonattas Pedroso:** tem uma outra também grande, mas assim a maioria  
**Diogo Nunes:** Ô Maçã,  
**Jonattas Pedroso:** tipo  
**Diogo Nunes:** a gente parte,  
**Jonattas Pedroso:** surrá  
**Diogo Nunes:** a gente parte  
**Jonattas Pedroso:** e  
**Diogo Nunes:** do  
**Jonattas Pedroso:** toco,  
**Diogo Nunes:** usuário único  
**Jonattas Pedroso:** essas  
**Diogo Nunes:** do Bradesco,  
**Jonattas Pedroso:** coisas não  
**Diogo Nunes:** né, Maçã?  
**Jonattas Pedroso:** tem  
**Diogo Nunes:** Eu acho que fica difícil de explorar  
**Gleison Silva:** H  
**Diogo Nunes:** qualquer camada adicional aqui.  
**Jonattas Pedroso:** isso. Então  
**Eduardo Maçan:** Eh,  
**Jonattas Pedroso:** assim, eh, pensar, então foi até o posto controle  
**Eric Ferreira:** Boa.  
**Jonattas Pedroso:** também, J, que quando eu a gente viu esse problema, eu falei: "Não, beleza assim, se a gente tem uma carta de risco, tá todo mundo comprado com risco, segue o jogo." Se se não tiver  
**Eric Ferreira:** É esse  
**Diogo Nunes:** О.  
**Jonattas Pedroso:** aí é um problema, porque aí depois vaza o dado, aí vai cobrar o maçã, o principal, o gerente, aí vai todo mundo, né?  
   
 

### 00:21:57

   
**Jonattas Pedroso:** Então é mais ou menos tá todo mundo comprado com risco, né? Acho que esse é o ponto também do o cerne de spa, porque a gente não vai resolver dar noite pro dia esse problema, porque é negócio. Tecnicamente a gente tá dando uma mitigada, mas assim de 100% do problema a gente tá resolvendo meio que 20, 30. E talvez, principalmente o problema de vazamento eh escalonar. Então assim, cara, alguém não select no banco perudoso isso que eu tô falando. Hoje não vai fazer mais isso. O que pode acontecer é vazamento, sei lá, o consultor pega o dado, armazena e depois ele usa lá ou vende esse dado ou ficar acessando o sistema. Sistema a gente pega pelo log e tudo mais. Hoje em dia você pode ir no banco, seleciona lá e tenta pegar esses 1% que sobrou aí, que o  
**Eric Ferreira:** São  
**Jonattas Pedroso:** Marcel  
**Eric Ferreira:** dois pontos  
**Diogo Nunes:** О.  
**Jonattas Pedroso:** comentou  
**Eric Ferreira:** aí.  
**Jonattas Pedroso:** como exemplo,  
**Eric Ferreira:** Um deles  
**Jonattas Pedroso:** mas 1%  
**Eric Ferreira:** é a car de  
**Jonattas Pedroso:** é  
**Eric Ferreira:** risco.  
   
 

### 00:22:37

   
**Jonattas Pedroso:** bastante  
**Eric Ferreira:** Acho que  
**Jonattas Pedroso:** coisa  
**Eric Ferreira:** a  
**Jonattas Pedroso:** assim  
**Eric Ferreira:** gente vai  
**Jonattas Pedroso:** do  
**Eric Ferreira:** precisar  
**Jonattas Pedroso:** que a  
**Eric Ferreira:** dessa  
**Jonattas Pedroso:** gente já  
**Eric Ferreira:** ajuda  
**Jonattas Pedroso:** tem.  
**Eric Ferreira:** de vocês para escrever  
**Jonattas Pedroso:** Eh,  
**Eric Ferreira:** isso e colocar  
**Jonattas Pedroso:** mas é  
**Eric Ferreira:** as  
**Jonattas Pedroso:** mais  
**Eric Ferreira:** pessoas  
**Jonattas Pedroso:** nesse  
**Eric Ferreira:** também  
**Jonattas Pedroso:** ponto,  
**Eric Ferreira:** que são  
**Jonattas Pedroso:** cara,  
**Eric Ferreira:** responsáveis  
**Jonattas Pedroso:** de compartilhar  
**Eric Ferreira:** por isso, talvez  
**Jonattas Pedroso:** esse  
**Eric Ferreira:** a área  
**Jonattas Pedroso:** risco  
**Eric Ferreira:** de negócio,  
**Jonattas Pedroso:** com todo  
**Eric Ferreira:** da própria  
**Jonattas Pedroso:** mundo.  
**Eric Ferreira:** Marina, fala: "Ó, você tá ciente aqui, tá assinando junto com a gente." Mas o Jonatas acabou de trocar, tocar em outro ponto aqui também que a gente tem também no nosso roadmap aqui para mitigar também que é acesso a banco de dados também, cara. É uma festa do Caqui ali, é que tem de gente acessando o banco de dados ali que não deveria também. E aí acho que essa é uma segunda ajuda, tá gente? talvez um tempo até para outra reunião pra gente começar a passar esse fluxo por vocês e vocês começarem ali a cara, vou apertar o cerco aqui para não deixar todo mundo ficar acessando.  
   
 

### 00:23:14

   
**Eric Ferreira:** Então a gente tem um tem um projetinho  
**Diogo Nunes:** Boa.  
**Eric Ferreira:** aqui de fazer fazer um trabalho aqui de tirar os acessos de quem não precisa ter e aí quem tiver a gente fazer algum relatório, algum questionário, alguma coisa assim para dar uma apertada nessa galera também que não teve que precisa justificar  
**Diogo Nunes:** Boa.  
**Eric Ferreira:** porque que ela tem, né? Mas aí acho que é um termo para outra para outra agenda.  
**Diogo Nunes:** É, eu acho que dá pra gente dá pra gente puxando umas agendas de evolução técnica nessa linha e aí dá os pitacos de sec ali junto com vocês. Acho que é produtivo, é legal. Concordo que são duas faltas diferentes ali, dois momentos diferentes. Eu eu ia fazer uma provocação, aproveitar que a gente tá discutindo sobre mexer nesse nesse vespero e a gente entender se faria sentido a gente começar a trazer as coisas pro formato mais de SRE, mais de foundations. Eh, teria algum impeditivo? E aí não há uma resposta para pra pergunta agora, uma pergunta resposta agora, desculpa, mas o impeditivo de a gente, em vez de mandar pro cloud MPQ, por exemplo, a gente usar o nosso SQS. que aí seja FIFO, seja no próprio Rabbit, enfim, eu acho que seria interessante pra gente já começar a trazer por que eu falo isso hoje tudo que a gente tá fazendo, o time do Glisson tá fazendo de cloud, a gente tá focando 100% no que é stack que o pessoal de foundations homologa, eles mantém a cloud e a gente vai em cima e faz a proteção.  
   
 

### 00:24:29

   
**Diogo Nunes:** Então hoje quando eu penso, por exemplo, em monitoração para SQS, criptografia, verificação de criptografia de fila, etc., a gente tá olhando 100% para SQS. E é um ponto que hoje estando externo, a gente não consegue ter visibilidade e apoiar você se tiver um alerta, alguma coisa do tipo, tá? Então é mais uma provocação pra gente pensar no futuro também.  
**Jonattas Pedroso:** Excelente ponto, na verdade.  
**Eric Ferreira:** Boa.  
**Diogo Nunes:** Boa. Então, fechou, gente. Do nosso lado aqui, o Glisson dá um apoio depois puxando essa essa questão junto com a ida. Então, a gente tem os pontos aqui de risco, os pontos que o o Mação, Eric e o Jonathan comentaram. Então, acho que vale a gente levantar essa bola e explicar. É uma solução que eu acho que, pô, gente, parabéns. Assim, a gente é um é um passo, né? Mas não é, não resolve 100%, mas é o passo. Eu acho que essa é a ideia. É a gente dar o primeiro passo e a gente apertando, apertando até chegar na hora que falou: "Cara, agora tá legal", sabe? Então, acho que tá de parabéns essa iniciativa de a gente puxar as correções e conta com a gente no apoio, na defesa, no que diz respeito a negócio ali.  
   
 

### 00:25:27

   
**Diogo Nunes:** Se precisar de alguma coisa, a gente tá por aqui também.  
**Eric Ferreira:** Boa, boa.  
**Eduardo Maçan:** Tá, né? Uma coisa é, sei lá, a gente ter 1000 cartões ali durante uma hora. A outra coisa é a gente ter esse passivo todo aí, né? Isso me deixou meio escandalizado agora.  
**Diogo Nunes:** Boa. É, e é o ponto,  
**Jonattas Pedroso:** é que não tem espurgo, né? Nessa primeira rotina que a gente vai fazer a implementação, desculpa, Diogo, te cortar, a gente vai fazer já esse espurgo, a gente vai conversar já com eh com o Michel e tudo mais, dar uma negociada com ele que talvez partir de um exemplo zero. Se a gente resolver essa parte de negócio de armazenar por alguns dias, putem algum de me, né? Mas a ideia tava conversando até com a Auréliia, cara, dá um espurgo grande nessa tabela aí, principalmente registros muito antigos, com mais de 2, 3 anos, assim, acho que o percentual de renovação automática de mais de  
**Eduardo Maçan:** Ah, não.  
**Jonattas Pedroso:** 2, tr  
**Eduardo Maçan:** Isso  
**Jonattas Pedroso:** anos vai  
**Eduardo Maçan:** com  
   
 

### 00:26:21

   
**Jonattas Pedroso:** ser  
**Eduardo Maçan:** uma  
**Jonattas Pedroso:** pouquíssimo, assim.  
**Eduardo Maçan:** medos de consultas ali, você  
**Jonattas Pedroso:** No.  
**Eduardo Maçan:** faz uma primeira limpeza que que exclui eh mesmo esses que a gente gostaria de no segundo passo não ter mais. Eh, mas já dá para reduzir bastante. Pô, uma coisa é alguém chegar e falar 600.000, 1000. Outra coisa é alguém falar assim, 1000 vazaram, né?  
**Diogo Nunes:** Tá.  
**Eduardo Maçan:** Né? Tipo,  
**Diogo Nunes:** O problema é o seguinte, o cartão ele pode estar inútil há uma década, acredita? Tem o dado e de repente acontece um incidente?  
**Eduardo Maçan:** putz, cara. imagem.  
**Jonattas Pedroso:** O mancho da marca é muito grande, cara.  
**Eric Ferreira:** Tudo  
**Jonattas Pedroso:** É, é  
**Eric Ferreira:** inativo, tudo vencido, mas vazou. Então,  
**Jonattas Pedroso:** esse,  
**Diogo Nunes:** Ninguém  
**Jonattas Pedroso:** esse  
**Diogo Nunes:** quer saber. Essa é a questão.  
**Jonattas Pedroso:** eh ninguém sabe. Eu sei que a gente não é o banco, mas esse é o pior pesadelo de um banco, cara.  
   
 

### 00:27:08

   
**Jonattas Pedroso:** Eu posso  
**Gleison Silva:** M.  
**Jonattas Pedroso:** falar propriedade. Se vazar alguma coisa, qualquer espirro que dá de vazamento assim. Yeah.  
**Diogo Nunes:** Mas é uma provocação importante, tá? Um item que eu troco muito com Rômulo é que a gente não é um banco, só que existe uma discussão que eu tenho muito com ele sobre o conglomerado prudencial. Na prática, um dos CNPJ que compõe a Acreditas é o CNPJ da SCD. Só que existe um risco que a gente discute muito, é um assunto que sempre volta nos comitês, que tá relacionado com o B sem enxergar a gente como um conglomerado prudencial. Ou seja, todos os CNPJ que fazem parte da composição serem interpretados dessa forma. E aí a gente tem uma missão de preparar ao lado fintec e o lado scd para eles serem iguais. Como é que tá o CD? Para eles serem iguais. Então eu acho que essa essa é uma ótica legal, sabe? A gente a subir a barra de proteção independente, cara, é BAC, não é BACEN, a gente subir. Mas Jonatas, parabéns pela preocupação, por trazer esses pontos de PCI, cara.  
   
 

### 00:28:02

   
**Diogo Nunes:** Importantíssimo a multa de PC. Aposto que hora que o maçan vi fal cara, não quero não. Não cabe no budget, né?  
**Eduardo Maçan:** Não, eu quando vi pela primeira vez que a gente tinha eh dados de trafegando de cartão desse jeito, eu fiquei horrorizado, especialmente porque a gente tem algumas coisas que vão além, né, além do do armazenamento, do é mais uma daquelas questões que que eu já trouxe para você uma vez, né? tem o aonde a gente enquanto engenharia consegue ir para mitigar. E tem uma outra parte que é esse tipo de coisa do tipo o consultor pegar o dado do cartão via WhatsApp. Pô, se alguém tem acesso ao ao WhatsApp da pessoa, fala: "Pô, tá aqui o dado do cartão de crédito dela que ela compartilhou com acreditos também vai um pouco além do do que tá no nosso banco de dados. Isso. Isso me preocupa também bastante.  
**Eric Ferreira:** É,  
**Diogo Nunes:** A  
**Eric Ferreira:** mas  
**Diogo Nunes:** gente  
**Eric Ferreira:** acho  
**Diogo Nunes:** fez  
**Eric Ferreira:** que vai  
**Diogo Nunes:** a no ano passado, desculpa, Eric, a gente fez no ano passado um um papo, eu, o André, junto com os times de consultor da Minuto. Cara, tava tendo na época muita incidência daquele problema Bradesco.  
   
 

### 00:29:10

   
**Diogo Nunes:** E aí a gente fez um papo ali para tentar dar uma amenizada e melhorou um pouquinho. O pessoal trouxe as dores, mandou slack, gente, eu peço por WhatsApp. Falei: "Não, faz isso não". M.  
**Eric Ferreira:** É, não sei se teria que ter alguma conscientização desse pessoal também, sei lá, como é que a gente podia, sei lá, abrir uma tela, abrir alguma digita você os dados do cartão, o dado já fica aqui com a gente  
**Diogo Nunes:** Eh,  
**Eric Ferreira:** Já  
**Diogo Nunes:** o que que você acha que seria o ideal assim? Aí, óbvio, né? Eu tô eu tô chutando aqui da cabeça uma proposta bonita, não sei o como isso encaixaria na arquitetura do produto hoje, mas o mundo ideal seria o consultor ele ter zero knowledge, né? Então, bateu ali, o consultor ele ele inicia o processo, em algum momento o cliente recebesse uma página ou uma área de login que ele loga, ele cadastra e aí passa pelo fluxo de criptografia. Aí fica 100% invisível. Aí tudo bem, chega um momento onde fala assim: "Ah, mas por alguma razão não tem API, o consultor tem que abrir". Gente, é um risco, a gente discute.  
   
 

### 00:30:04

   
**Diogo Nunes:** Acho que é isso, mas a gente matou o que tava na mão da Creditas, a gente conseguiu eliminar. Óbvio, eu tô tirando o cenário ideal da cabeça, né? Pode ser que não  
**Jonattas Pedroso:** É  
**Diogo Nunes:** seja  
**Jonattas Pedroso:** isso  
**Diogo Nunes:** adequado.  
**Jonattas Pedroso:** que eu comentei. É isso que eu comentei também. O melhor cenário é usar um PSP, um payment server provider para fornecer uma página pra gente. A gente mandava o link, a pessoa pagava. Só que aí tem esses dois problemas. Um a gente tem uma chance gigantesca de perder o leitad. Aí é business total. E o segundo é a seguradora aceitar isso, né? Que muitas vezes eles falam: "Não, cara, só  
**Diogo Nunes:** Eu  
**Jonattas Pedroso:** põe no meu site e já era". Entendeu? Eles não põe os dados aqui que eu me viro. Eles não têm uma PI ou teria que conversar com cada uma das 16 para ter uma forma desse PSP conseguir fazer a transferência para eles e efetivar um plano, entendeu?  
   
 

### 00:30:50

   
**Jonattas Pedroso:** Então assim, é é um embrolho mesmo, né? Mas esse seria o melhor cenário. Delega  
**Eric Ferreira:** É,  
**Jonattas Pedroso:** para alguém fazer isso, né?  
**Eric Ferreira:** mas eu tava pensando até armazenar no nosso mesmo. A gente faz aqui uma telinha lá, alguma coisa. Fase  
**Diogo Nunes:** Já é válido, viu, Eric? Eu acho que já é válido. Se precisar de algum apoio, chama a gente, inclusive, porque, por exemplo, imagina que ele vai para um Creditasc ali e um exemplo, tá? Minuto no caso, né? Ele recebe uma uma página, um login, enfim, o que for desenhado ali do domínio minuto. E aí fez o cadastro e recebe as informações que o consultor já pré-cadastrou. cartão de crédito e a gente põe aqueles Logos bonitinhos ele criptografado pela segurança Militar dos Estados Unidos, aquelas  
**Gleison Silva:** M.  
**Eric Ferreira:** Segundo.  
**Diogo Nunes:** coisas maravilhosas pessoal lá falou que interessante aí vai para o banco é seguro É seguro e aí vai para o banco e Pô cara sabe já fica mais interessante, né? Senhores eu preciso pular pra próxima vou deixar o Gleison com vocês aqui porque eu tô meio atrasado para a próxima.  
   
 

### 00:31:49

   
**Diogo Nunes:** Qualquer coisa dá um grito aí.  
**Eric Ferreira:** Obrigado,  
**Diogo Nunes:** Valeu  
**Eric Ferreira:** Jogo. Desculpa  
**Gleison Silva:** Boa.  
**Diogo Nunes:** gente  
**Eric Ferreira:** aí, parceleira aí na na última agenda aí. Valeu.  
**Gleison Silva:** Não, tá tranquilo. Acho que ficou claro pra gente aqui. Eu vou passar para Eda esse essa questão de risco e a gente retorna numa outra me pra gente poder dialogar sobre isso. Eu trago ela também.  
**Eric Ferreira:** Boa.  
**Jonattas Pedroso:** Show.  
**Eric Ferreira:** Вот.  
**Jonattas Pedroso:** Quando a gente for puxar  
**Eduardo Maçan:** Legal.  
**Jonattas Pedroso:** isso dentro do time, eh, depois você poder até passar no slack, quem eu posso chamar para um refinamento mais aprofundado. Acho que seria interessante vocês participarem de um refinamento técnico,  
**Gleison Silva:** Boa.  
**Jonattas Pedroso:** obviamente, né? Cheguei com mês, não sei se funciona dessa forma,  
**Gleison Silva:** Não,  
**Jonattas Pedroso:** mas  
**Gleison Silva:** não. Aham.  
**Jonattas Pedroso:** algumas coisas mais específicas, eh, acho legal o time de segurança participar para dar um pitaco, falar: "Cara, você tendo um do caminho legal, não tá mais, não tá mais ou menos. Como  
   
 

### 00:32:30

   
**Jonattas Pedroso:** é que dá para fazer melhor?  
**Gleison Silva:** É bom a gente ter um entendimento do processo ou fluxo do da arquitetura. Seria bem legal mesmo.  
**Eric Ferreira:** Boa. E aí, ô ô ô ô, Jonatas, vamos pensar na fase três aí, talvez isso aí, espurgo, essa parte de trafegar por API e depois na fase três, a gente criar uma telinha emulando ali um captura de dados especiais.  
**Jonattas Pedroso:** Ah, mas aí é é produto e business, cara. Porque a chance de perder leíd eu já vejo a Marina e a a Nati falando, vai perder o Ladia. Você acha que ele vai chegar até o final? A gente vai mandar um link ou vai abrir uma página? Ele vai completar, ele vai desistir. Eu eu acho que aí é o problema porque vai mexer no bolso, entendeu? Eh, essa é a minha preocupação. Faz, a gente faz, mas acho que o problema vai mexer no bolso. Aí é a questão, a gente compra o risco ou não.  
**Eric Ferreira:** Boa. Tá bom.  
**Gleison Silva:** Beleza.  
**Eric Ferreira:** também e eventualmente não topar. Vamos fazer uma caixa de risco para Beleza, você vai continuar trafegando na mão, tá bom? Então assim junto comigo aqui com o risco aqui pode vazar.  
**Gleison Silva:** Exatamente isso aí.  
**Eric Ferreira:** boa Obrigado, valeu.  
**Gleison Silva:** Valeu, abraço. Tchau.  
**Eric Ferreira:** tchau  
   
 

### A transcrição foi encerrada após 00:33:53

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr