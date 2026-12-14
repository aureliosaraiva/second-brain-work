# ð Observações  

 26 de mar. de 2026

## Tatiana / Felipe

Convidados [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com)

Anexos [Tatiana / Felipe](https://www.google.com/calendar/event?eid=MzFkbTFnbXZ1Ym9ia3NnanVrbmhnNDh2Z28gZmVsaXBlLmN1b3JlQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.isec51gvf9db) 

  

### Resumo

O fluxo de vistoria e emissão foi revisado com foco na otimização da comunicação com fornecedores e na redução de refluxos por meio de novas estratégias de validação.  
  
**Comunicação e Análise de Vistoria**  
O processo de vistoria utiliza 2 fornecedores via API, gerando um link SMS para o cliente enviar imagens com pré-análise e alertas pop-up para fotos incorretas. O refluxo de imagens de baixa qualidade foi notado em 12% a 13%, sendo mitigado pelo uso de vídeos (tour 360) em vez de solicitações repetidas de fotos.  
  
**Gerenciamento de Pendências e Vídeo**  
Decidiu-se que a solicitação de vídeo após 3 tentativas de fotos incorretas é mais eficaz para resolver pendências do que novas solicitações de fotos. Muitas pendências, exceto as relacionadas ao chassi, podem ser resolvidas consultando o fornecedor Carbig Data, eliminando a necessidade de envolver o cliente novamente.  
  
**Aprimoramentos na Análise de Renda e Débitos**  
Observou-se um desafio no refluxo de renda quando o valor informado diverge dos documentos, sugerindo-se um validador no portal para comparação de dados. O objetivo é simplificar o fluxo, limitando a vistoria à análise das fotos e movendo todas as outras verificações (incluindo débitos) para após a conclusão da pasta do cliente.

### Detalhes

  - **Comunicação com Fornecedores e Processo de Vistoria**: O processo de vistoria é realizado através de uma comunicação via API com dois fornecedores, Autovista e Planeta, sendo que 77% dos links são gerados com um fornecedor e 23% com o outro, sendo o segundo utilizado como contingência. Para iniciar a vistoria, os dados são enviados ao fornecedor, incluindo a experiência desejada (com ou sem chassi), telefone, ano e placa do veículo, e informações da garantia, resultando no envio de um link por SMS para o cliente. Ao acessar o link, o cliente envia as imagens através de um webservice do fornecedor, que faz uma pré-análise e exibe pop-ups de alerta em caso de fotos incorretas, permitindo até três tentativas antes de prosseguir ([00:01:36](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.o0yjeleeyj8z)).
  - **Gerenciamento de Pendências e Refluxo de Imagens**: Apesar da pré-análise do fornecedor, a equipe ainda enfrenta problemas com fotos de baixa qualidade, com um refluxo de cerca de 12% a 13% (6% com chassi e 360) ([00:01:36](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.o0yjeleeyj8z)). A decisão de não travar totalmente o processo, permitindo apenas dois a três pop-ups, é para evitar que o cliente desista de enviar as imagens, já que é possível resolver algumas pendências internamente. Anteriormente, a solicitação de uma nova foto frequentemente resultava em mais erros, mas a estratégia de solicitar um vídeo (tour 360 do carro) se mostrou mais eficaz para resolver pendências em um único envio ([00:02:36](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.db55hwl9xz3z)).
  - **Alternativas para Resolver Pendências sem Envolver o Cliente**: O participante Felipe Lopes Cuore mencionou a possibilidade de verificar com os fornecedores se eles podem solicitar um vídeo (360) diretamente após três tentativas incorretas de fotos, evitando que a pendência retorne à equipe interna. No entanto, eles não haviam levantado essa questão anteriormente, pois muitas pendências, exceto as relacionadas ao chassi, podem ser resolvidas consultando o fornecedor Carbig Data para verificar se já existe uma foto aceitável do carro ([00:03:45](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.mufkv6jrjwc9)). A tentativa inicial de solicitar o vídeo como primeira opção não funcionou devido ao peso do arquivo e à dificuldade de clientes com celulares ruins em concluir o envio, gerando acionamentos excessivos para a equipe comercial ([00:04:44](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.4hmqs02ihc29)).
  - **Análise Interna da Vistoria e Oportunidades de Melhoria**: Após o cliente enviar as fotos ou o vídeo, o processo de formalização é realizado por uma equipe interna, com o time de vistoria mantendo o webservice do fornecedor aberto para análise ([00:05:35](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.c2lkigronbeg)). Existe a preferência por um sistema interno para a captação e validação das fotos, sendo que a geolocalização em tempo real é o principal obstáculo para essa transição ([00:06:19](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.2voxz5yc5fwl)). O processo atual requer que o analista registre a análise das fotos no MDO e baixe o laudo de aprovação do fornecedor para anexá-lo ao MDO, garantindo o histórico da vistoria ([00:07:26](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.dpdiv74e5h1t)).
  - **Escopo da Análise de Risco na Vistoria**: A análise de risco na etapa de vistoria envolve a verificação das fotos em busca de amassados, a confirmação da placa e da geolocalização, e a checagem da conformidade da garantia. Nessa mesma etapa, a equipe já verifica se o cliente possui débitos ou restrições, com o objetivo de que essa checagem se torne um informativo para o comercial antes de concluir a pasta ([00:08:29](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.hwzmdj3igcdn)). Concluída a análise da vistoria, se tudo estiver em ordem, o comercial fecha a pasta, enviando o processo para a etapa de emissão ([00:09:29](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.ydf5x57vabw4)).
  - **Análise de Documentos e Renda pela Equipe de Emissão**: O time de emissão é responsável por analisar documentos, biometria, renda e residência. Há uma isenção de 69% para comprovantes de residência, o que significa que 31% ainda são analisados manualmente. A análise de renda varia: formalização analisa rendas fixas (CLT, etc.), e o time de crédito (que não tem um tarefador dedicado no MDO) analisa rendas variáveis que exigem extrato ([00:09:29](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.ydf5x57vabw4)). A necessidade de ter dois times analisando a renda sugere uma oportunidade de aprimoramento, como alinhar com a equipe de crédito para que o orquestrador direcione a comprovação de renda para o setor correto com base no perfil do cliente ([00:10:37](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.e107gtoz2sgo)).
  - **Desafios e Soluções Propostas para o Refluxo de Renda**: O principal refluxo de renda ocorre quando o cliente informa um valor de renda diferente do que consta nos documentos (holerite ou extrato) ([00:12:19](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.pp1yjv7k0s5p)). Sugere-se melhorar a experiência do usuário, talvez criando um alerta no portal informando o tipo de renda necessária ([00:13:01](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.9rx792hjy058)). Também foi considerada a ideia de implementar um validador que compare a renda informada com o documento enviado, questionando o cliente em caso de divergência para reduzir o refluxo ([00:13:55](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.p1qzr1u63ere)).
  - **Requisitos e Análise do Comprovante de Residência**: A análise do comprovante de residência é necessária para os 31% dos clientes que não se qualificam para isenção. O comprovante deve ser recente (60 a 90 dias), ser uma conta de consumo, e estar no nome do proponente ou garantidor ([00:14:40](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.klq1bwc6hco7)). O analista de formalização verifica a conformidade com a política, a ausência de manipulação no documento e a correspondência do endereço com o cadastro ([00:15:52](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.3jz03gljfuut)). Para evitar refluxos nessa etapa, é importante que a política de aceitação seja claramente comunicada ao cliente no início do processo ([00:16:45](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.79j6eywsxhkx)).
  - **Análise de Débitos e Momento Ideal para Comunicação**: A análise de débitos acontece, em grande parte, na etapa de emissão. Débitos simples (como IPVA ou licenciamento) são quitados internamente e podem ser informados ao cliente no momento do envio do contrato ([00:17:38](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.lr4ip8j5ehl)). Contudo, débitos mais complexos, como dívidas ativas ou bloqueios no Detran, exigem que o cliente pague a dívida, sendo descobertos apenas quando o processo chega à mesa de análise ([00:18:36](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.cvqipb2prwu1)). Foi reconhecido que a análise de débitos que geram custo deve ser realizada apenas após a conclusão da pasta do cliente, e a comunicação desses débitos que precisam ser pagos deve ser clara e detalhada, talvez através de um portal de autosserviço ([00:19:24](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.a3ifmi3q0jn6)).
  - **Sinergia do Fluxo de Vistoria e Emissão de Documentos**: O objetivo é simplificar o fluxo, limitando a etapa de vistoria à análise das fotos, e realizando todas as outras verificações (incluindo débitos) após a conclusão da pasta . Isso criaria uma experiência única para o cliente, otimizando o processo . O fluxo de documentação do garantidor foi levantado, e embora ainda não haja uma solução definida, sugere-se a criação de telas ou a inclusão de campos para a coleta dessas informações, possivelmente no mesmo momento da análise de débitos, entendendo que a comunicação desses pontos será um desafio de autosserviço ([00:20:26](https://docs.google.com/document/d/18LouLmzRLw8Snd9km5JubUg96-P94bz2N4siqWJvcFc/edit?ouid=108913238464406425154#heading=h.6t47aek634r5)).

### Próximas etapas sugeridas

  - Felipe Lopes Cuore irá verificar com os fornecedores a possibilidade de solicitar o vídeo ao cliente após três tentativas de envio de fotos incorretas.
  - Tatiana Nogueira irá alinhar com a Lilian para que a validação de renda ocorra diretamente na área de Crédito, visando que o processo já nasça alinhado com essa área.
  - Tatiana Nogueira irá retornar para a prancheta com as outras squads, elaborar uma proposta e validá-la com Felipe Lopes Cuore e sua equipe.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ZeYwINS9Kf1-QOh0u4QDDxIROAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 26 de mar. de 2026

## Tatiana / Felipe - Transcrição

### 00:00:00

   
**Felipe Lopes Cuore:** a gente gera uma meio que uma comunicação via API pros fornecedores. Hoje a gente trabalha com dois fornecedores, a autovista e a Planeta. Eh, a gente trabalha com 77% dos links com um fornecedor e 23% com outro fornecedor. Então, é mais porque um é contingência e pra gente não deixar ele zerado, a gente fez esse esse percentual. Eh, show. Quando a gente precisa fazer a vistoria, a gente separa ali o 7723 e dispara ali o os dados pro fornecedor. Então, olha, eu preciso de um link, tem duas experiências, ou com chassi ou sem o chassi. Então, eu disparo para ele. Qual vai ser a experiência? Experiência um ou dois. Eh, qual é o telefone? Qual que é o ano e a placa do veículo? As informações da garantia.  
**Tatiana Nogueira:** Tá.  
**Felipe Lopes Cuore:** O fornecedor dispara um link via SMS pro cliente, o cliente acessa esse link. Quando ele acessa o link, ele vai numa web service do fornecedor. Ele vai lá num outro lá, é fora totalmente do sistema Acreditas e ele vai lá e vai adicionar as imagens.  
   
 

### 00:01:36

   
**Felipe Lopes Cuore:** Eh, ali já tem meio que um trabalho para evitar um pouco das pendências, que é se ele não encaixa a foto corretamente, se ele manda uma foto errada, a gente vai gerando um popup. Só que esse popup não é uma trava, ele tem três tentativas no popup.  
**Tatiana Nogueira:** Entendi. Isso é do fornecedor. Então, tipo, se o fornecedor já faz meio que uma pré-análise ali,  
**Felipe Lopes Cuore:** Isso  
**Tatiana Nogueira:** tipo, ó, essa imagem ficou ruim, manda outra, né? Ele já tenta evitar um refluxo,  
**Felipe Lopes Cuore:** isso,  
**Tatiana Nogueira:** ali, tá?  
**Felipe Lopes Cuore:** exato.  
**Tatiana Nogueira:** M.  
**Felipe Lopes Cuore:** A gente a gente montou para eles como que a gente queria.  
**Tatiana Nogueira:** Mas mesmo assim, deixa eu ver quantos por cá. Eh, tem uns 6%, se não me engano, de refluxo com chassi e 360.  
**Felipe Lopes Cuore:** É, são os  
**Tatiana Nogueira:** Os dois dá 12%, 13%.  
**Felipe Lopes Cuore:** ofensores.  
**Tatiana Nogueira:** Ainda assim, com isso, a gente tem problema de chegar foto ruim, né?  
**Felipe Lopes Cuore:** Exato. Porque a gente pensou em ser uma trava, só que a gente falou: "Pô, o cliente vai desistir da de enviar." E como eu tenho uma saída  
   
 

### 00:02:36

   
**Tatiana Nogueira:** Giusto.  
**Felipe Lopes Cuore:** prévia para pro 360, que eu já vou falar como que a gente faz o a gente consegue resolver meio que essa pendência sem precisar do cliente. Eh, a gente deixou meio que só três popups, dois a três popups e senão ele manda errado mesmo e a gente atua aqui. Eh, quando o cliente manda uma foto errada e eu peço o vídeo, qual foi a decisão de pedir o vídeo? Antes a gente pedia uma nova foto, aí o cliente mandava uma foto, aí eu pedi a segunda foto, ele mandava errado. Aí eu pedi a terceira, ele mandava errado. Quando a gente pede o vídeo, ele resolve já no vídeo, porque ele dá um 360 no carro e acabou, eu consigo pegar o que eu preciso. Então a gente colocou o vídeo.  
**Tatiana Nogueira:** Ô, ô, Felipe, desse caso,  
**Felipe Lopes Cuore:** Você vai você vai falar pra gente colocar o vídeo no  
**Tatiana Nogueira:** hã, não é, ia falar, já pede o vídeo logo, né? Foi uma coisa que eu pensei, mas eu não sei se o vídeo seria mais difícil pro cliente.  
**Felipe Lopes Cuore:** início.  
**Tatiana Nogueira:** Mas o que eu ia falar é se o próprio fornecedor já não pode ter um mecanismo de, tipo, fez três tentativas, que nem você falou, ficou ruim, já fala, então me manda o vídeo agora, me mande um vídeo, sabe?  
   
 

### 00:03:45

   
**Tatiana Nogueira:** Tipo, pedi pro fornecedor fazer isso, porque daí não espera voltar pra gente para pedir o vídeo, né? M.  
**Felipe Lopes Cuore:** Pode ser. Posso ver com eles? A gente nunca chegou a levantar o questionamento. Por que que a gente não levantou o questionamento?  
**Tatiana Nogueira:** falar  
**Felipe Lopes Cuore:** Eh, se o cliente manda uma foto errado, eh, tirando o chassi, tá? Porque o chassi realmente não tem muito o que a gente fazer, precisa da foto. Aí o consultor comercial precisa orientar o cliente, como que ele, onde ele acha, é o mais chato do processo.  
**Tatiana Nogueira:** onde que é Uhum.  
**Felipe Lopes Cuore:** Tanto que a gente criou duas experiências sem o chassi, uma sem o chassi, porque é realmente baixado. Se o cliente mandou uma lateral do carro e tá faltando a outra, antes de pedir o vídeo para ele, eu vou lá na Carbig Data, que é o fornecedor que a gente utiliza para isentar agora, mas antes ele era para evitar uma pendência. Eu vou lá na carbig data e confirmo se não tem uma foto já do que o do que eu preciso lá. Se o cliente tava rodando com o carro ontem, eu vi que não tem nenhum amassado, que tá tudo OK, eu aprovo.  
   
 

### 00:04:44

   
**Felipe Lopes Cuore:** Então, um dos motivos em que a gente não barra lá no cliente, no fornecedor, era porque eu consigo resolver aqui com um outro fornecedor.  
**Tatiana Nogueira:** Ah, eu concordo. É, mas aí talvez poderia ser assim,  
**Felipe Lopes Cuore:** É.  
**Tatiana Nogueira:** às vezes nem esperar as três tentativas, sabe? Já fez uma errado, já pede o 360, porque daí aí vamos supor, ah, ele não mandou, tá bom, eu vou vou olhar aqui internamente, né? Mas às vezes ele manda já até facilita. Mas tá bom,  
**Felipe Lopes Cuore:** A gente a gente já tentou até fazer o vídeo inicialmente.  
**Tatiana Nogueira:** entendi.  
**Felipe Lopes Cuore:** Eh,  
**Tatiana Nogueira:** Uhum.  
**Felipe Lopes Cuore:** a gente já fez essa experiência de colocar o vídeo como primeiro.  
**Tatiana Nogueira:** Não fazer.  
**Felipe Lopes Cuore:** Que acontece? O vídeo ele é mais pesado e tem muitos clientes que t um celular ruim.  
**Tatiana Nogueira:** Ah, tá bom.  
**Felipe Lopes Cuore:** Que acontecia?  
**Tatiana Nogueira:** Uhum.  
**Felipe Lopes Cuore:** começou a chover de acionamento no comercial porque não tava conseguindo concluir o  
**Tatiana Nogueira:** Tá bom.  
**Felipe Lopes Cuore:** vídeo. Então,  
**Tatiana Nogueira:** Uhum.  
**Felipe Lopes Cuore:** foi um dos motivos em que a  
   
 

### 00:05:35

   
**Tatiana Nogueira:** Tá bom. É, tem que o vídeo tem que ser exceção mesmo. E aí,  
**Felipe Lopes Cuore:** gente  
**Tatiana Nogueira:** deixa eu perguntar aí depois que entra o cliente mandou as fotos ou o vídeo que seja, eh, o time de formalização faz alguma coisa ou é tudo o fornecedor lá que já manda o  
**Felipe Lopes Cuore:** não.  
**Tatiana Nogueira:** resultado?  
**Felipe Lopes Cuore:** Aí a na a mesa é aqui interna.  
**Tatiana Nogueira:** Ah,  
**Felipe Lopes Cuore:** Aí vamos supor que a gente conclui o vídeo ou a foto,  
**Tatiana Nogueira:** tá. Uhum.  
**Felipe Lopes Cuore:** ele sobe na plataforma do fornecedor,  
**Tatiana Nogueira:** Uhum.  
**Felipe Lopes Cuore:** ele não sobe no MDO.  
**Tatiana Nogueira:** Tá. Seria legal já subir direto.  
**Felipe Lopes Cuore:** Pô, seria show.  
**Tatiana Nogueira:** Tá bom. Deve ter aí.  
**Felipe Lopes Cuore:** A gente tem que fazer,  
**Tatiana Nogueira:** Não é possível.  
**Felipe Lopes Cuore:** tem se tem para mandar,  
**Tatiana Nogueira:** É,  
**Felipe Lopes Cuore:** deve ter para tipo aí,  
**Tatiana Nogueira:** é, exatamente. Tá bom.  
**Felipe Lopes Cuore:** beleza.  
**Tatiana Nogueira:** M.  
**Felipe Lopes Cuore:** Aí todo o nosso time de vistoria fica com o web service do fornecedor aberto.  
**Tatiana Nogueira:** Tá.  
   
 

### 00:06:19

   
**Felipe Lopes Cuore:** Eh, eu vou até abrir para você aqui para você ver. para você conhecer um pouco do  
**Tatiana Nogueira:** Enquanto você vai abrindo, só uma dúvida, eh,  
**Felipe Lopes Cuore:** sistema.  
**Tatiana Nogueira:** você gosta desses fornecedores? Faz sentido ou você acha que faria sentido a gente ter o nosso o sistema interno para fazer pegar as fotos, validar?  
**Felipe Lopes Cuore:** Olha, a gente já estudou a possibilidade, eu prefiro interno.  
**Tatiana Nogueira:** Tá. Tá. Yeah.  
**Felipe Lopes Cuore:** Nossa única trava, geolocalização. Precisa da geolocalização em tempo real. é um problema tanto para auto equity quanto para autofim, porque para autofim eles vão ver se a geocalização tá ativa na loja e o nosso a gente compara com o endereço do cadastro. Eh, aqui é o web service. Então, o time fica nessa tela. Eh, aqui são as vistorias concluídas. Se o time precisa analisar, eles vão clicar aqui em análise de risco e vão iniciar. Mas aqui, por exemplo, ó, esse cliente concluiu a vistoria 11:49 de hoje. Eh, aí vem CPF, o nome, a placa. E aí eu vou abrir aqui.  
   
 

### 00:07:26

   
**Felipe Lopes Cuore:** Quando eu vou abrir aqui, ele vai me trazer as fotos e eu vou analisar. Depois que eu analisei aqui, tem dois caminhos. Eu vou primeiro registrar essa análise no MDO. Eu vou colocar lá que eu tô fazendo análise das fotos. Vou concluir. Quando eu concluir, eu vou baixar o laudo aqui no do fornecedor, porque quando eu faço as aprovações das fotos aqui no fornecedor, gera um laudo de aprovação. Então, pra gente ter o histórico que quando a gente gerou o contrato, o o autoecit em si, eu fiz a vistoria. Onde fica a vistoria, aí eu anexo esse laudo lá no MDO, fica um laudo salvo lá. Eh, e aí, show, acabou aqui. Se precisar fazer a pendência, eu faço aqui e registro no MDO. Então eu tenho que fazer aqui tudo que eu preciso me comunicar com o cliente. E aí eu acho que também é uma oportunidade. Eu faço aqui, tem que registrar no MDO pro consultor sinalizar, porque aqui eu posso fazer, mas eu não sei, eu não consigo me comunicar com o cliente daqui. Vou ter que esperar  
**Tatiana Nogueira:** E aí essa análise que ele faz é tipo olhar as fotos e ele falar se tá aprovado ou não.  
   
 

### 00:08:29

   
**Felipe Lopes Cuore:** realmente é,  
**Tatiana Nogueira:** É isso.  
**Felipe Lopes Cuore:** vai olhar a foto,  
**Tatiana Nogueira:** Tá bom.  
**Felipe Lopes Cuore:** vai ver se não tem um amassado, vai ver se a placa tá certa, vai ver a geolocalização,  
**Tatiana Nogueira:** Uhum.  
**Felipe Lopes Cuore:** vai ver se realmente eh tá tudo OK com a garantia.  
**Tatiana Nogueira:** Tá bom.  
**Felipe Lopes Cuore:** Eh, aí vamos,  
**Tatiana Nogueira:** Isso ainda estia.  
**Felipe Lopes Cuore:** isso é em vistoria.  
**Tatiana Nogueira:** Tá bom.  
**Felipe Lopes Cuore:** Aí concluir a análise de vistoria,  
**Tatiana Nogueira:** Fechou.  
**Felipe Lopes Cuore:** como que agora vai para beleza,  
**Tatiana Nogueira:** Yeah.  
**Felipe Lopes Cuore:** concluir a análise de vistoria. Aí na etapa de vistoria, eu já analiso se o cliente tem débito, se tem restrições e etc. É um refluxo que eu quero tirar paraa etapa de vistoria. Eu quero que ele seja mais um informativo do que um refluxo. Por que o informativo? Eu só estou avisando o comercial como está a garantia antes dele concluir a pasta. Então, teoricamente não é o refluxo porque é o primeiro aviso, né? Então, beleza. Quando eu faço essa análise completa, o comercial tem acesso.  
   
 

### 00:09:29

   
**Felipe Lopes Cuore:** Se tiver tudo OK, ele fecha a pasta. Quando ele fecha a pasta, vai pro time de emissão. Então, quem analisa documento, biometria, a renda e a residência é o time de emissão. Aí, vamos lá. Primeira parte de residência. Hoje a gente tá em 69% de isenção de residência. Então os outros 31% eu analiso na mesa, só que tem uma separação. Se é renda fixa, CLT, eh, ou qualquer outra renda que seja fixa, formalização analisa. Se tem renda variável e ele manda o extrato, eu mando lá pro time de renda. Só que tem um porém, eles não tm tarefador hoje no MDO. Então ele fica na nossa fila e eu direciono para eles analisar. Então conta é o time de crédito.  
**Tatiana Nogueira:** É time de crédito que olha isso. Não. Tá bom.  
**Felipe Lopes Cuore:** Eh,  
**Tatiana Nogueira:** Beleza.  
**Felipe Lopes Cuore:** aí eles tm um time lá que é apartado para olhar a  
**Tatiana Nogueira:** Aí ele aí eles olham o documento mesmo.  
**Felipe Lopes Cuore:** renda.  
**Tatiana Nogueira:** Lerite  
   
 

### 00:10:37

   
**Felipe Lopes Cuore:** Isso aí. O que que é tanto do nosso lado quanto do deles,  
**Tatiana Nogueira:** extrato.  
**Felipe Lopes Cuore:** que que a gente olha o lerite, o extrato tem a política de ter um extrato até 90 dias. Às vezes o comercial manda um muito antigo, às vezes manda o de  
**Tatiana Nogueira:** Uhum. Nossa, mas isso tinha que ser na análise de crédito,  
**Felipe Lopes Cuore:** férias.  
**Tatiana Nogueira:** tipo alguns perfis, né? Eu não preciso analisar renda e os que eu preciso já na análise de crédito já saber, né?  
**Felipe Lopes Cuore:** É, eles separaram lá, eles separaram.  
**Tatiana Nogueira:** Tá bom.  
**Felipe Lopes Cuore:** Tem um time que olha pro pra parte de crédito e um time que olha pra parte de  
**Tatiana Nogueira:** Uhum. É,  
**Felipe Lopes Cuore:** renda.  
**Tatiana Nogueira:** mas daí eu acho que pensando no novo, equity, a gente já pode fazer isso. Então, tipo, eu identifiquei lá no começo da jornada que ele é um perfil que precisa eh validar a renda, né? Comprovar a renda, eu mostro para ele na experiência, né? o componente lá, a telinha pedindo a comprovação de renda e aí quando chegar, só que daí você é depois de crédito pensando, mas daí nisso o orquestrador já mandaria para crédito direto, entendeu?  
   
 

### 00:11:32

   
**Tatiana Nogueira:** Não mandaria para vocês ou manda pros dois no caso, porque daí você pode ir antecipando, né, vistoria, essas coisas e crédito em paralelo vai olhando  
**Felipe Lopes Cuore:** É porque às vezes Tem cliente que tem renda  
**Tatiana Nogueira:** renda.  
**Felipe Lopes Cuore:** fixa e tem cliente que tem renda variável.  
**Tatiana Nogueira:** Isso é o perfil ali, né, CLT,  
**Felipe Lopes Cuore:** Aí que é aí o que acontece?  
**Tatiana Nogueira:** né,  
**Felipe Lopes Cuore:** Eu analiso aqui a fixa e eles analisam a variável.  
**Tatiana Nogueira:** Não,  
**Felipe Lopes Cuore:** Aí teria que achar o meio termo.  
**Tatiana Nogueira:** beleza.  
**Felipe Lopes Cuore:** Mas pode acontecer dos dois times analisarem,  
**Tatiana Nogueira:** Entendi.  
**Felipe Lopes Cuore:** tanto formalização quanto de renda analisar.  
**Tatiana Nogueira:** É, mas daí a gente tem a regra política, né? Qual que tem que ir para crédito ou qual que tem que ir para vocês,  
**Felipe Lopes Cuore:** Sim.  
**Tatiana Nogueira:** né? E e ver se faz sentido ter alguma coisa com vocês.  
**Felipe Lopes Cuore:** Sero bem sincero,  
**Tatiana Nogueira:** Não sei,  
**Felipe Lopes Cuore:** não,  
**Tatiana Nogueira:** f dúvida.  
**Felipe Lopes Cuore:** não fazendo bem sincero.  
**Tatiana Nogueira:** É tudo crédito, né? Tá bom.  
**Felipe Lopes Cuore:** Eh, eu acho  
**Tatiana Nogueira:** Então a gente já tenta alinhar isso lá com com a Lilian pra gente,  
   
 

### 00:12:19

   
**Felipe Lopes Cuore:** que  
**Tatiana Nogueira:** né, nascer já tudo em crédito. Enfim, beleza,  
**Felipe Lopes Cuore:** eu acho que é o melhor caminho.  
**Tatiana Nogueira:** vou puxar isso com ela. É,  
**Felipe Lopes Cuore:** Beleza,  
**Tatiana Nogueira:** concordo.  
**Felipe Lopes Cuore:** mas é documentação. Então, vê se tá tudo OK, vê se tem algum indício de manipulação,  
**Tatiana Nogueira:** Aham.  
**Felipe Lopes Cuore:** ver.  
**Tatiana Nogueira:** E saber se manda para crédito ou não. Tá bom. Eh, então assim,  
**Felipe Lopes Cuore:** É.  
**Tatiana Nogueira:** essa parte de o time de formalização vai olhar lá a comprovação de renda eh dos 31%, né? O que tá OK, ele manda para frente. O que não tá OK, ele devolve pro comercial ou manda para crédito.  
**Felipe Lopes Cuore:** Exato. Eu vejo no olerides que tá igual a renda que tá confirmada,  
**Tatiana Nogueira:** Tá bom?  
**Felipe Lopes Cuore:** porque aí às vezes que acontece,  
**Tatiana Nogueira:** Tá.  
**Felipe Lopes Cuore:** o cliente fala que vai ter uma renda, ele manda olerite, ele tem outra. E aí ele,  
**Tatiana Nogueira:** que é o principal refluo,  
**Felipe Lopes Cuore:** eu preciso mandar para crédito, eh,  
   
 

### 00:13:01

   
**Tatiana Nogueira:** né?  
**Felipe Lopes Cuore:** eu preciso mandar para crédito alterar a proposta dele. Aí  
**Tatiana Nogueira:** Até bom que a gente tá conseguindo mesclar os temas desse ponto. Daí eu queria pensar assim, acho que dá para melhorar a experiência no leador lá falando o que,  
**Felipe Lopes Cuore:** mandou.  
**Tatiana Nogueira:** qual a renda que precisa, mas assim não vai resolver, né? Então eu queria pensar se não tem alguma coisa por trás que a gente poderia fazer impactar esse refluxo, sabe? de tipo, ah, eu estou aberto a ter um percentual de divergência, daí tem que alinhar com crédito, com risco, né? Eh,  
**Felipe Lopes Cuore:** Sì.  
**Tatiana Nogueira:** ou eu tenho alguma base interna que eu posso consultar e vale a pena para alguns perfis eu consultar, né? Então eu também queria pensar um pouquinho como contornar esse  
**Felipe Lopes Cuore:** O refluxo em si,  
**Tatiana Nogueira:** refluxo.  
**Felipe Lopes Cuore:** a maioria que a gente pede, eh, que eu vejo pelo menos, é, é extrato bancário. E aí eu acho que na experiência como um todo é avisar o cliente que a gente precisa do extrato e ele ter um campo para anexar esse  
**Tatiana Nogueira:** Uhum. Uhum.  
   
 

### 00:13:55

   
**Tatiana Nogueira:** Ou até ter um validador, sabe?  
**Felipe Lopes Cuore:** extrato.  
**Tatiana Nogueira:** Tipo, eh, no campo que ele informou a renda com o documento que ele vai mandar. Se tiver divergente, a gente já questiona ele, sabe? Tipo,  
**Felipe Lopes Cuore:** Seria uma  
**Tatiana Nogueira:** ó, vi sua renda você falou tanto,  
**Felipe Lopes Cuore:** boa  
**Tatiana Nogueira:** mas aqui no documento tá tanto, né? Qual que é o valor que cai na sua conta mensalmente? Sabe? Tipo alguma coisa assim.  
**Felipe Lopes Cuore:** pode ser entender às vezes esse crédito.  
**Tatiana Nogueira:** Eh,  
**Felipe Lopes Cuore:** A nossa ela é mais padrão,  
**Tatiana Nogueira:** tá.  
**Felipe Lopes Cuore:** é é mais difícil. A nossa pessoa manda o olerite lá, se tiver tudo OK, vida que segue. É, mas acho que dá para ter um norte se a gente mapear bem esses pontos. Tati,  
**Tatiana Nogueira:** Boa. E aí falta esse fechou, né? Falta residência.  
**Felipe Lopes Cuore:** residência. Isso. Residência.  
**Tatiana Nogueira:** Isso é para todo mundo ou tem alguma  
**Felipe Lopes Cuore:** O cliente precisa mandar o comprovante realmente de onde ele mora. Então não,  
   
 

### 00:14:40

   
**Tatiana Nogueira:** isenção para quantos por cabe?  
**Felipe Lopes Cuore:** também tem isenção. Eh, eu a puxar, tá? Deixa eu não,  
**Tatiana Nogueira:** Nem por alto assim precisa  
**Felipe Lopes Cuore:** deixa eu ver se não.  
**Tatiana Nogueira:** ser Uhum.  
**Felipe Lopes Cuore:** Eu acho que eu tenho onde tem flex aqui.  
**Tatiana Nogueira:** M.  
**Felipe Lopes Cuore:** Flex resídio não, o flex residência tá em 69. O renda, eu não sei porque é lá.  
**Tatiana Nogueira:** Ah, tá bom,  
**Felipe Lopes Cuore:** O 69% é é flex residência.  
**Tatiana Nogueira:** tá bom, tá bom,  
**Felipe Lopes Cuore:** Então os 31% é que precisa mandar documento. No documento ele precisa mandar um comprovante dentro do prazo.  
**Tatiana Nogueira:** tá bom.  
**Felipe Lopes Cuore:** Então de 60 90 dias precisa ser eh conta de consumo, um padrão assim, eh precisa estar no nome da pessoa, se tiver garantidor, ele precisa encaminhar também. Então, certinho pra gente bater o endereço, a gente compara se o endereço é o mesmo que tá cadastrado. Se não tiver, entendeu porque que ele mandou ali, aí precisa alterar na ficha. Eh, vê se não tem o indício de manipulação, então se não editaram o PDF, às vezes a pessoa edita e coloca um outro endereço.  
   
 

### 00:15:52

   
**Felipe Lopes Cuore:** Tem algumas análises são mais complexas que a gente olha e procura no MAPs, então mais análise de risco, mas basicamente ele precisa mandar um comprovante dentro da nossa política.  
**Tatiana Nogueira:** Tá bom.  
**Felipe Lopes Cuore:** Não tá dentro da nossa política,  
**Tatiana Nogueira:** E aí?  
**Felipe Lopes Cuore:** a gente faz um  
**Tatiana Nogueira:** Tá.  
**Felipe Lopes Cuore:** refluxo.  
**Tatiana Nogueira:** E aí o analista tem o trabalho de olhar se tá batendo,  
**Felipe Lopes Cuore:** Isso aí para aí tem o campo,  
**Tatiana Nogueira:** né?  
**Felipe Lopes Cuore:** né? Tem o campo lá no MDO, não sei se você já viu, tem os três campos. Tem o campo do laudo de vistoria,  
**Tatiana Nogueira:** Tá,  
**Felipe Lopes Cuore:** quando ele termina ele valida. Tem o campo do documento de identidade, o de residência e o de renda. Quando ele termina completo,  
**Tatiana Nogueira:** tá.  
**Felipe Lopes Cuore:** ele vai lá e valida que tá tudo OK. Eh, mas ele para e ele tem que analisar  
**Tatiana Nogueira:** Tá bom, beleza. Acho que conseguimos passar por tudo,  
**Felipe Lopes Cuore:** também  
**Tatiana Nogueira:** até sobrou tempo. Aí agora é meio que eu voltar pra plancheta com as outras squates também, a gente fazer uma proposta ali e vai lidar com vocês, tá  
   
 

### 00:16:45

   
**Felipe Lopes Cuore:** o de residência.  
**Tatiana Nogueira:** bom?  
**Felipe Lopes Cuore:** Acho que a forma às vezes de evitar um refluxo é deixar que eu acho que que falta a política bem clara pro cliente lá na no início do processo. Olha,  
**Tatiana Nogueira:** Tá.  
**Felipe Lopes Cuore:** precisa ser uma conta de consumo dos últimos tantos x dias,  
**Tatiana Nogueira:** Uhum.  
**Felipe Lopes Cuore:** eh,  
**Tatiana Nogueira:** Tá.  
**Felipe Lopes Cuore:** e tentar ver se a gente consegue gerar esse alerta para ele.  
**Tatiana Nogueira:** Tá bom. Beleza,  
**Felipe Lopes Cuore:** Beleza? Aí,  
**Tatiana Nogueira:** qualquer coisa eu vou te chamando.  
**Felipe Lopes Cuore:** tá bom. Eh, zapei, né? Você queria falar,  
**Tatiana Nogueira:** Ah, não,  
**Felipe Lopes Cuore:** você queria entender,  
**Tatiana Nogueira:** é verdade. Tá dentro do processo de de débitos ali, porque daí eu entendi que assim,  
**Felipe Lopes Cuore:** tá?  
**Tatiana Nogueira:** o cliente pode ter débitos, daí com as AP, alguns a gente já consegue levantar e até fazer o processo, né, junto com eles para quitar e outros a gente não consegue e tem que ir lá e pedir pro cliente. É isso,  
**Felipe Lopes Cuore:** Isso é isso. Então,  
**Tatiana Nogueira:** tá?  
   
 

### 00:17:38

   
**Tatiana Nogueira:** E aí, em que etapa acontece isso?  
**Felipe Lopes Cuore:** em casos, eh, na etapa de emissão, vou falar de emissão, pode,  
**Tatiana Nogueira:** Tá,  
**Felipe Lopes Cuore:** eu posso avisar ele em vistoria, mas como a gente tá indo para um cenário que a gente quer que emissão que faça essa parte depois de  
**Tatiana Nogueira:** tá,  
**Felipe Lopes Cuore:** pasta, aí eu vou ter que aí tem a análise lá do débito.  
**Tatiana Nogueira:** tá.  
**Felipe Lopes Cuore:** Tem caso que é refluxo simples que eu só aviso o cliente que eu vou quitar.  
**Tatiana Nogueira:** Hum. Tá bom.  
**Felipe Lopes Cuore:** Esse refluxo que é mais simples, eu acho que pode ser no momento que eu envio o contrato. Olha, você tem X débitos, eu vou quitar ele aqui. A gente pode achar uma forma de ser um informativo quando vai mandar o contrato pro cliente. tem refluxo que eu realmente preciso avisar o cliente que ele precisa pagar, que eu não tenho acesso para pagar  
**Tatiana Nogueira:** Uhum. Porque assim, o ideal seria a gente já saber disso antes, né?  
**Felipe Lopes Cuore:** aqui.  
**Tatiana Nogueira:** E no momento que eu tô lá no processo já de pedir documento, não sei que lá, eu já falar tipo: "Olha, eh, vi que você tem débito, né? Esse aqui eu preciso que você me mande o documento,  
   
 

### 00:18:36

   
**Tatiana Nogueira:** né?  
**Felipe Lopes Cuore:** O problema é não dá para saber sem uma análise,  
**Tatiana Nogueira:** Boleta  
**Felipe Lopes Cuore:** não.  
**Tatiana Nogueira:** antes.  
**Felipe Lopes Cuore:** Por exemplo, eu posso ter ali o débito. O cliente tem um IPVA, tem um licenciamento, tem esses mais simples.  
**Tatiana Nogueira:** Isso.  
**Felipe Lopes Cuore:** Esses mais simples eu quito.  
**Tatiana Nogueira:** Uhum.  
**Felipe Lopes Cuore:** Só que tem caso às vezes que o cliente tá com uma dívida ativa que só ele tem acesso  
**Tatiana Nogueira:** Uhum.  
**Felipe Lopes Cuore:** e é bloqueado no Detran e só o cliente pode acessar.  
**Tatiana Nogueira:** Uhum.  
**Felipe Lopes Cuore:** Às vezes ele tem um um só na análise  
**Tatiana Nogueira:** E aí isso a gente descobre só no final. É quem na análise de  
**Felipe Lopes Cuore:** Tati de emissão mesmo ou de vistoria,  
**Tatiana Nogueira:** quem?  
**Felipe Lopes Cuore:** mas é só quando vem pra mesa.  
**Tatiana Nogueira:** Hum,  
**Felipe Lopes Cuore:** Não tem como saber antes,  
**Tatiana Nogueira:** entendi.  
**Felipe Lopes Cuore:** porque às vezes o cliente entra com  
**Tatiana Nogueira:** A gente não poderia fazer antes. É porque daí é custo nosso, né? Tipo,  
**Felipe Lopes Cuore:** É,  
**Tatiana Nogueira:** teria que ser depois da pasta completa mesmo, né? Para não ser custo à toa, né?  
   
 

### 00:19:24

   
**Felipe Lopes Cuore:** exato, porque a gente pode automatizar.  
**Tatiana Nogueira:** Tá bom.  
**Felipe Lopes Cuore:** Teoricamente eu posso puxar as API porque as API tá integrada.  
**Tatiana Nogueira:** É, mas é  
**Felipe Lopes Cuore:** É só que esse débito que eu peço para ele pagar,  
**Tatiana Nogueira:** custo.  
**Felipe Lopes Cuore:** geralmente eu só sei porque eu puxei externo no Detran, então teria que ter o esforço. É,  
**Tatiana Nogueira:** Uhum.  
**Felipe Lopes Cuore:** a forma é quando eu gerar o refluxo, por exemplo, num MDO, que o cliente tem acesso lá no portal para ele ver o que que ele precisa pagar, porque a gente coloca detalhado pro comercial conseguir alinhar com o cliente.  
**Tatiana Nogueira:** Uhum. Uhum. É. Não, mas tem que ser mais para frente mesmo. Talvez só tipo depois que ele tiver feito vistoria e tudo mais, daí a gente vai fazer essa análise. Aí a gente mandaria para ele via autoserviço, sabe? também para ter uma tela disso. Tá bom, beleza. E faria sentido tá nesse mesmo momento aquela aquela questão de tipo, ah, tá não tá no nome dele, tá de outro garantidor. A gente também nesse momento pedi a documentação ou não?  
   
 

### 00:20:26

   
**Tatiana Nogueira:** Tem que ser antes, né? Antes de fechar a pasta, né, para pegar os documentos. E tá mudo, tá mudo, tá mudo.  
**Felipe Lopes Cuore:** Como que vocês estão pensando em fazer para ele cadastrar esse  
**Tatiana Nogueira:** Ainda não pensamos, tá? Mas eh por enquanto a gente tá falando de ter as telas lá de  
**Felipe Lopes Cuore:** garantidor?  
**Tatiana Nogueira:** comprovação de renda, residência e vistoria, mas eu tô tem uma tela de dados adicionais, não sei se poderia encaixar nessa tela de dados adicionais, pedido garantidor, se a gente já saberia nesse momento, sabe, antes de tipo logo depois de crédito.  
**Felipe Lopes Cuore:** É teoric.  
**Tatiana Nogueira:** Eu não sei se a gente já nesse momento já sa saberia que tem um outro garantidor. Ah, acho que saberia, né? a gente poderia pedir agora dos débitos, eh, acho que vai ter que ser depois, tipo, eu tô entendendo que vai precisar existir uma outra tela, eh, depois dos débitos, falando para ele, tipo, ó, então, ó, fechamos aqui a pasta, não com esse termo, né? Eh, tá tudo certinho aqui, mas a gente identificou alguns débitos aqui que precisam ser quitados, né? Eh, teria que ser algo assim.  
   
 

### 00:21:32

   
**Tatiana Nogueira:** E muitos, muito possivelmente não vai fluir de alto serviço isso aí, porque o cliente vai, mas que isso? Vai querer falar com alguém, né?  
**Felipe Lopes Cuore:** É, não dono,  
**Tatiana Nogueira:** Então,  
**Felipe Lopes Cuore:** não dono. Acho que vai ser a experiência mais complexa que vocês têm.  
**Tatiana Nogueira:** tá  
**Felipe Lopes Cuore:** Eh, mas não dá para ter uma tela pros dois,  
**Tatiana Nogueira:** um para cada.  
**Felipe Lopes Cuore:** uma tela de com ou por É que aí você avisaria,  
**Tatiana Nogueira:** Dá, dá  
**Felipe Lopes Cuore:** sei lá,  
**Tatiana Nogueira:** tudo.  
**Felipe Lopes Cuore:** ele cadastrou a mesma mensagem que você dispara, é que você vai ter que separar, né? que se é débito, tudo que é da garantia tem que ir pros dois.  
**Tatiana Nogueira:** Uhum.  
**Felipe Lopes Cuore:** Se a documentação tem que ir pro cliente.  
**Tatiana Nogueira:** Ah, tá bom.  
**Felipe Lopes Cuore:** Eh, mas daria para fazer o informativo. Acho que não tem problema.  
**Tatiana Nogueira:** Tá bom. É só introduzir,  
**Felipe Lopes Cuore:** Pro cenário que a gente é pro cenário que a gente quer construir,  
**Tatiana Nogueira:** né?  
**Felipe Lopes Cuore:** vou ser bem sincero, tá? Eu quero deix, por exemplo, vamos supor que a gente faça 20% só de vistoria.  
**Tatiana Nogueira:** Uhum.  
**Felipe Lopes Cuore:** Eu quero que o fluxo de vistoria ele seja só analisar as fotos.  
**Tatiana Nogueira:** Uhum. Sì. Uhum.  
   
 

### A transcrição foi encerrada após 00:23:01

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr