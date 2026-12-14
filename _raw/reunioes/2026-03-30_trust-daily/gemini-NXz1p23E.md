# ð Observações  

 30 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjAzMzBUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.ifn08vkraake) 

  

### Resumo

A equipe avaliou as limitações do SDK da CAF para documentos não estruturados, decidindo focar inicialmente na funcionalidade de upload para a captura de comprovantes de renda e residência.  
  
**Limitações do SDK da CAF**  
O SDK da CAF não é adequado para lidar com documentos não estruturados, como comprovantes de renda ou residência, limitando-se a documentos de identidade estruturados como RG e CNH. Esta limitação levou a equipe a considerar alternativas para a captura desses tipos de documentos, reforçando a decisão prévia de criar uma tela de upload específica.  
  
**Estratégia para Captura de Documentos**  
A equipe decidiu que a alternativa mais viável para documentos não estruturados é começar com o upload em vez de desenvolver uma funcionalidade própria de captura de fotos. O uso do SDK da CAF para captura é arriscado, pois não haverá suporte do fornecedor fora do escopo de documentos de identidade, e o tempo estimado para desenvolver a captura própria é de 1 a 2 meses.  
  
**Validação e Classificação de Documentos**  
Foi sugerido que, como o frontend já identifica se o documento é um comprovante de residência ou renda, ele pode ser salvo com base neste parâmetro para que a CAF faça apenas a validação. A equipe irá verificar a necessidade operacional de manter o campo de seleção do tipo específico de comprovante na tela de anexos existente.

### Detalhes

  - **Atualização sobre o SDK da CAF**: O SDK da CAF não é adequado para lidar com documentos não estruturados, como comprovantes de renda ou residência, limitando-se a documentos de identidade estruturados como RG e CNH ([00:00:00](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.7r9lcbm8d2i6)) ([00:02:39](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.y76uoob8z9r7)). Esta informação foi confirmada pelo Richard, levando a equipe a considerar alternativas para a captura desses documentos ([00:01:35](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.i4eaatbpzm5t)). A equipe tinha ciência prévia de que o SDK não suportava documentos não estruturados, o que motivou a criação de uma tela específica para esses casos ([00:03:54](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.dvsoc6my8xeg)).
  - **Opções de Captura de Documentos Não Estruturados**: A equipe discutiu se deveria desenvolver um \*front-end\* próprio para a captura de documentos não estruturados ou se concentraria apenas na funcionalidade de \*upload\*. A alternativa inicial mais viável é começar com o \*upload\*, visto que o desenvolvimento de um recurso de captura de fotos (que a equipe e a CAF não possuem) pode ser demorado ([00:04:58](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.99b5pxmy5wa8)). O SDK da CAF pode ser utilizado para tirar fotos, mas sem o reconhecimento do tipo de documento (como renda ou residência) ou validações prévias do \*front-end\*, o que representa um risco ([00:06:10](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.ix997vk0hbcy)).
  - **Risco de Usar o SDK da CAF para Documentos Não Estruturados**: O uso do SDK da CAF para captura de documentos não estruturados, mesmo que tecnicamente possível, implica em que a equipe não terá nenhum tipo de suporte por parte da CAF em caso de erros ou comportamentos inesperados ([00:07:20](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.7qfm3t1da3f)). O fornecedor poderá alegar que o SDK só deve ser usado para documentos de identidade, conforme o contrato ([00:06:10](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.ix997vk0hbcy)) ([00:08:17](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.9b3g5au3u2h0)).
  - **Estimativa de Tempo para Desenvolvimento da Captura Própria**: A equipe tentou estimar o tempo necessário para desenvolver a funcionalidade própria de captura e gerenciamento de documentos, sendo que o \*upload\* é mais fácil de estimar. A estimativa de tempo para a funcionalidade completa de captura ficou entre um e dois meses ([00:08:17](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.9b3g5au3u2h0)).
  - **\*\*Validação de Documentos no \*Back-end\* da CAF\*\***: A equipe levantou a dúvida se a CAF consegue detectar o tipo de documento (renda, residência) no \*back-end\* após o \*upload\*, mesmo que o SDK do \*front-end\* não o faça. Embora isso possa resolver parcialmente o problema, a equipe teria que classificar o documento no \*back-end\* após receber a resposta da CAF ([00:09:19](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.fj3sitdr0s2k)). Henrique Luiz Sousa sugeriu que, como o \*front-end\* de ingestão já sabe se o documento é um comprovante de residência ou renda, ele pode ser salvo com base neste parâmetro, e a CAF faria apenas a validação da autenticidade e detecção de adulteração ([00:10:23](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.s5ne76eju7r8)).
  - **\*\*Necessidade de Identificação do Tipo de Documento no \*Front-end\*\*\***: Houve uma discussão se seria necessário manter um campo no \*front-end\* para o cliente informar o tipo específico de comprovante (ex: conta de água, IPTU) ([00:22:35](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.luqezu3t7tpa)). Gustavo Akira Uekita confirmou que a diferenciação de tipos existe em \`document\`, mas não tem certeza se é amplamente utilizada ([00:24:28](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.sqmziuktzc9g)). Guilherme Malinski se comprometeu a verificar com o pessoal da operação se é relevante manter a identificação do tipo de comprovante ([00:27:36](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.q61qgtuch0dn)) ([00:31:39](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.bzas04ynyqlv)).
  - **Revisão da Tela de Anexo de Comprovantes Existente**: Gustavo Akira Uekita mencionou que existe uma tela implementada no componente \*documents app\* (micro \*front-end\* de documentoscopia) para anexar comprovantes de residência, que foi prevista nas conversas iniciais com a CAF ([00:19:15](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.5ybhc37s499k)). A equipe discutiu a necessidade de ajustar esta tela para aceitar tanto comprovantes de renda quanto de residência, podendo remover o campo de seleção do tipo específico de documento, dependendo das necessidades da operação ([00:20:50](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.xoqdr95tj2dz)) ([00:23:31](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.uqinherh48ue)).
  - **\*\*Início da \*Daily\* e Atualizações da Equipe\*\***: A equipe decidiu formalizar um limite de tolerância de 5 minutos para o início da \*Daily\*. Luiz Morais relatou que a tarefa de adicionar o campo LAPID na biometria está aprovada e eles farão o \*merge\* em breve, e que a mesma tarefa para a documentoscopia está sendo revisada ([00:17:02](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.gdvvkwumz5cr)). Guilherme Malinski informou que vai reservar tempo hoje para finalizar a documentação de testes que havia começado na semana passada ([00:18:19](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.mvuf3rhjit9q)).
  - **Atualizações de Gustavo Akira Uekita e Próximos Passos**: Gustavo Akira Uekita compartilhou que finalizou o guia de integração do \*back-end\* e que removeu o HMC do \*endpoint\* da CAF, adequando-o ao produto contratado ([00:18:19](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.mvuf3rhjit9q)). Ele também fez alterações nos micro \*front-ends\* e no BFF para adicionar anotações de produto. Gustavo Akira Uekita continuará a obter respostas da CAF e passará as novidades para a equipe, enquanto a equipe deve decidir se mantém ou remove a tela de comprovante de residência, agora que a CAF confirmou as limitações do SDK ([00:19:15](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.5ybhc37s499k)) ([00:34:59](https://docs.google.com/document/d/1j9oQn2Z4HnNv8vbBPvc47RV_8FCKexTkGRsNXz1p23E/edit?ouid=108913238464406425154#heading=h.fooacmogo0x2)).

### Próximas etapas sugeridas

  - \[Henrique Luiz Sousa\] Discutir SDK: Puxar o tema com Vitinho sobre a limitação do SDK da CAF para documentos não estruturados.
  - \[Guilherme Malinski\] Finalizar Documentação: Finalizar a documentação de testes pendente hoje.
  - \[Guilherme Malinski\] Consultar Aurélio: Perguntar ao Aurélio sobre a visão do time de IA Factory e a relevância de coletar tipos específicos de comprovantes no futuro.
  - \[Luiz Morais\] Verificar Tipos: Realizar uma consulta em document para checar se tipos específicos de comprovantes estão sendo registrados e utilizados atualmente.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=YVbzX3UgHPCDlLv3azlODxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 30 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Bom dia,  
**Luiz Morais:** E  
**Gustavo Akira Uekita:** Alice. Tranquilo,  
**Luiz Morais:** tranquilo.  
**Gustavo Akira Uekita:** tranquilo, cara.  
**Luiz Morais:** Se vai ser tirou  
**Gustavo Akira Uekita:** Como foi final de semana?  
**Luiz Morais:** pergunta da minha cabeça. O meu foi bom, como sempre. Final de semana é só dou uma passada no shopping, vou alguma coisa com a minha família, depois vou na igreja, volto para casa e pronto.  
**Gustavo Akira Uekita:** Tá certo.  
**Luiz Morais:** Mas é legal.  
**Gustavo Akira Uekita:** Ai, cara, é assim mesmo, que até relaxar um pouco.  
**Luiz Morais:** E você descansou bem? Como foi?  
**Gustavo Akira Uekita:** Descansei bem, cara. Tem que tem que dar aquela descansada, aquela parada, porque senão também a gente fica maluco.  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** Cara,  
**Luiz Morais:** é verdade.  
**Gustavo Akira Uekita:** hoje de manhã eu já peguei para enviar e-mail,  
**Luiz Morais:** A  
**Gustavo Akira Uekita:** abrir PR, não sei quê. Tô terminando as últimas coisas. Eh, e tem algumas algumas novidades em relação à CAF. Eh, o nosso uso da SDK deles não vai dar certo para documentos não estruturados.  
   
 

### 00:01:35

   
**Gustavo Akira Uekita:** Você tá mutado disso? Se você tiver falando,  
**Luiz Morais:** Rapaz, eu falei jura? Nossa, mano. Aí teria que fazer todo front,  
**Gustavo Akira Uekita:** é porque é  
**Luiz Morais:** então só para mandar só o back dele, usar só o back só para  
**Gustavo Akira Uekita:** é isso.  
**Luiz Morais:** aí.  
**Gustavo Akira Uekita:** O que que acontece? O meu spike foi em relação a documentos estruturados, né, que eu beleza, funciona mesmo. Eu até conversei com o Richard, só que documentos não estruturados não estão previstos no SDK deles. Aquela tela vai dar uma adiantada na nossa vida, hein? Nossa Senhora.  
**Luiz Morais:** É que o bom que bom, né? Agora os cara foi bem completo,  
**Gustavo Akira Uekita:** Eu Aham.  
**Luiz Morais:** né? O produto tem só o  
**Gustavo Akira Uekita:** Eu eu eu falei para eles, eu falei pro Richard, você tem certeza que não funciona?  
**Luiz Morais:** back.  
**Gustavo Akira Uekita:** Ele falou: "Sim, não funciona para documentos não estruturados. Eu: "Tá bom, vou fazer o  
**Luiz Morais:** É, ainda bem que tem aquela tela que vai ajudar, né?  
   
 

### 00:02:39

   
**Luiz Morais:** Mas não acaba não sendo muitas telas,  
**Gustavo Akira Uekita:** É Sim.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Eh, aquela tela ainda a gente precisa fazer algumas mudanças,  
**Luiz Morais:** Yeah.  
**Gustavo Akira Uekita:** mas não é o fim do mundo. Opa, bom dia, Guilherme. Tudo bem?  
**Guilherme Malinski:** Bom dia. Beleza.  
**Gustavo Akira Uekita:** Beleza, cara.  
**Guilherme Malinski:** Tá de boa.  
**Gustavo Akira Uekita:** De boa.  
**Guilherme Malinski:** Eh,  
**Luiz Morais:** Beleza.  
**Gustavo Akira Uekita:** Eh, bom dia, Henrique. Tudo bem?  
**Henrique Luiz Sousa:** Bom dia. Beleza e vocês?  
**Gustavo Akira Uekita:** Tudo bem, cara? Tudo nos conformes.  
**Henrique Luiz Sousa:** Bom demais.  
**Gustavo Akira Uekita:** Eh, eu tava falando com o Luiz, pessoal, que o SDK da CAF não serve para documentos não estruturados. Então, eh,  
**Henrique Luiz Sousa:** Mm.  
**Gustavo Akira Uekita:** eu tava conversando com o Richard, né? Ele falou que o SDK deles só captura documentos estruturados, ou seja, RG, CNH, TNI, sim, né, que eles falaram para mim. E documentos não estruturados, eles não recomendam passar pela SDK.  
   
 

### 00:03:54

   
**Luiz Morais:** M. Yeah.  
**Henrique Luiz Sousa:** Eita\!  
**Gustavo Akira Uekita:** Eh,  
**Henrique Luiz Sousa:** Hum  
**Gustavo Akira Uekita:** quando a gente contratou eles, a gente tinha ciência disso,  
**Henrique Luiz Sousa:** hum.  
**Gustavo Akira Uekita:** tá, pessoal?  
**Henrique Luiz Sousa:** A gente tinha  
**Gustavo Akira Uekita:** tinha a gente tinha ciência disso. É,  
**Henrique Luiz Sousa:** Hum.  
**Gustavo Akira Uekita:** foi conversado na época da gente criar aquela tela que a gente que eu coloquei lá no grupo do Prodtecch, por isso que ela existe,  
**Henrique Luiz Sousa:** Sei.  
**Gustavo Akira Uekita:** porque o que que acontece na época a CAF realmente não tinha SDK,  
**Henrique Luiz Sousa:** Tá.  
**Gustavo Akira Uekita:** já tava contratado e meio que era o nosso fornecedor. Então a gente já tava pensando, ah, vamos criar a tela de comprovante de residência, comprovante de renda, tanto que lá, tanto que lá tá o nome lá, residence, depois a gente ia fazer o eh em combo  
**Henrique Luiz Sousa:** M.  
**Gustavo Akira Uekita:** também falar isso.  
**Luiz Morais:** É, beleza, a gente pode usar a PI deles. A gente só teria que ter o só teria não tir essa palavra só. A gente teria que fazer o front. Nós já temos o front que faz o upload.  
   
 

### 00:04:58

   
**Henrique Luiz Sousa:** Угуm.  
**Luiz Morais:** Ã, a gente teria que fazer um tradeof se a gente iria desenvolver ou não ter aquele fronte que faz a captura foto, né? Porque isso a gente não tem, nem eles,  
**Gustavo Akira Uekita:** Isso,  
**Luiz Morais:** nem a gente tem. A gente tem que decidir se a gente desenvolve ou se a gente fica só com upload mesmo. Talvez uma versão inicial seja desenvolver com upload,  
**Gustavo Akira Uekita:** exatamente.  
**Luiz Morais:** porque isso deve ser demorado, né?  
**Gustavo Akira Uekita:** Fala,  
**Henrique Luiz Sousa:** Não.  
**Guilherme Malinski:** Boa. Só para entender aqui, então, eh,  
**Gustavo Akira Uekita:** Guilherme.  
**Guilherme Malinski:** então, renda, residência, esse tipo de documento, o pessoal não recomenda que tire a foto na hora lá, mas se eu anexar um documento, fazer um upload do documento e mandar para certa validar, eles conseguem.  
**Gustavo Akira Uekita:** Isso. O que que acontece? O SDK deles só serve para documentos tipo RG, CNH, RG, CNH,  
**Guilherme Malinski:** Так.  
**Gustavo Akira Uekita:** sim, etc. Tanto que eu vou até pegar do as próprias palavras do Richard. O SDK em si é para captura de documentos de identidade apenas.  
   
 

### 00:06:10

   
**Gustavo Akira Uekita:** Essas são as palavras da certo.  
**Henrique Luiz Sousa:** Tá, eu vou puxar esse tema com o Vitinho aqui. Deixa eu até anotar, cara.  
**Luiz Morais:** Mas vem cá, eh, se chegou a falar sobre, OK, não é recomendável, mas se a gente usar ele para tirar foto do documento, eles só não vão fazer algum tipo de reconhecimento, mas eles conseguem capturar a imagem e fazer o upload, fazer essa parte do fronte, né? Só que a gente ficaria sem aquela detecção de que tipo de documento é,  
**Gustavo Akira Uekita:** Isso sim  
**Luiz Morais:** essas coisas aí, né?  
**Gustavo Akira Uekita:** ficaria ficaria como tipo qualquer e n,  
**Luiz Morais:** Ok.  
**Gustavo Akira Uekita:** né, que a gente fala, seria qualquer tipo, não teria nenhum tipo de validação pré-pronta, né, que seria a validação de que tipo de documento é, etc.  
**Henrique Luiz Sousa:** Mas eles fariam a captura  
**Gustavo Akira Uekita:** Não. Sim, mas seria a mesma coisa que a gente tirasse uma  
**Henrique Luiz Sousa:** aí.  
**Gustavo Akira Uekita:** foto.  
**Henrique Luiz Sousa:** Uhum. Tá.  
**Gustavo Akira Uekita:** Hum. Mas eles falaram enfaticamente, né, que eles só a utilização do SDK deles é só para documentos de identidade.  
   
 

### 00:07:20

   
**Luiz Morais:** nem detectam se é renda ou residência, né? Então, talvez seja o caso da gente,  
**Gustavo Akira Uekita:** Não.  
**Luiz Morais:** pelo menos primeira versão, a gente pensar só em upload mesmo, porque a gente já vai ter essa organização, renda, residência, né?  
**Henrique Luiz Sousa:** Aham.  
**Gustavo Akira Uekita:** Sì.  
**Henrique Luiz Sousa:** Mas aí para uma primeira versão a gente tirar a foto com a SDK deles, não traria ganho de tempo pra gente?  
**Gustavo Akira Uekita:** Eh, Eh  
**Henrique Luiz Sousa:** A foto e upload  
**Luiz Morais:** A menos que a gente coloque o usuário para escolher antes,  
**Henrique Luiz Sousa:** também.  
**Luiz Morais:** né, se vai ser renda ou residência e manda pro manda para tirar foto. E a gente vai ter que assumir que ele vai eh tirar a foto do que ele  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** selecionou.  
**Gustavo Akira Uekita:** Sim, a gente pode sim usar o SDK deles para acelerar o tempo de  
**Luiz Morais:** B  
**Gustavo Akira Uekita:** desenvolvimento. Eh, só a gente só não vai ter nenhum tipo de suporte da parte deles, né? Se tiver algum comportamento inesperado ou alguma coisa nesse sentido, eles vão alegar que não é para esse tipo de  
**Luiz Morais:** residência pro usuário selecionar residência enviar um de renda  
   
 

### 00:08:17

   
**Gustavo Akira Uekita:** uso. Sim, mas é aquele tipo de coisa, né? Eh, se eles eles podem alegar qualquer coisa, se tiver tendo erro no B, eles vão poder alegar que o SDK não é para esse tipo de uso.  
**Henrique Luiz Sousa:** Tá,  
**Gustavo Akira Uekita:** Esse é o  
**Henrique Luiz Sousa:** tá. E pensando assim bem alto nível,  
**Gustavo Akira Uekita:** risco.  
**Henrique Luiz Sousa:** o o em quanto tempo a gente estima assim fazer o desenvolvimento da dessa parte de captura e de gerenciar?  
**Gustavo Akira Uekita:** Hum. Uma boa pergunta por causa que é o Pite é mais  
**Luiz Morais:** É, o upload é mais fácil de estimar, né? Agora captura.  
**Henrique Luiz Sousa:** Não, é por isso que eu disse bem alto nível,  
**Gustavo Akira Uekita:** facilíssima.  
**Henrique Luiz Sousa:** né? É, foi falar cinco semanas aqui.  
**Luiz Morais:** É,  
**Henrique Luiz Sousa:** Falar uma uma semana é só pra gente ter um cheiro assim,  
**Luiz Morais:** eh,  
**Henrique Luiz Sousa:** não significa  
**Luiz Morais:** eh,  
**Henrique Luiz Sousa:** nada.  
**Luiz Morais:** um a dois meses assim para ser nem tanto e nem tão pouco. É de um a dois  
**Henrique Luiz Sousa:** Bom dia,  
**Luiz Morais:** meses.  
**Gustavo Akira Uekita:** É um ótimo  
   
 

### 00:09:19

   
**Henrique Luiz Sousa:** Érica.  
**Erika Miwa Takahama:** dia. E que surpresa é essa?  
**Gustavo Akira Uekita:** dia.  
**Erika Miwa Takahama:** Surpresa boa ou surpresa ruim?  
**Gustavo Akira Uekita:** Eh, temos algumas coisas eh eh  
**Erika Miwa Takahama:** Oh no.  
**Gustavo Akira Uekita:** em Mas assim, pessoal, é isso. A CAF afirmou que o STK delas não é para fazer captura de documentos não estruturados, ou seja, ela não faz comprovante renda nem residência de na captura do com  
**Guilherme Malinski:** M.  
**Gustavo Akira Uekita:** SDK. Eles fazem a validação no back end, tudo bonitinho, mas no front end, o SDK deles é para captura de documentos estruturados.  
**Luiz Morais:** Mas vem cá, querida. Quando a gente manda para eles, eles no backend eles detectam se é renda,  
**Erika Miwa Takahama:** Meu Deus.  
**Luiz Morais:** residência, tipo documento, essas coisas?  
**Gustavo Akira Uekita:** são coisas que eu estou perguntando para eles,  
**Luiz Morais:** É porque se detectar,  
**Gustavo Akira Uekita:** mas assim,  
**Luiz Morais:** ó, se detectar isso resolve o problema, né?  
**Gustavo Akira Uekita:** é, isso resolve em partes, né? Teríamos que fazer o quê? A gente teria que salvar em documento, depois reclassificar quando eu tiver a resposta deles.  
   
 

### 00:10:23

   
**Luiz Morais:** mais trabalho. Mas tá  
**Gustavo Akira Uekita:** Não, não é o fim do mundo, tá?  
**Luiz Morais:** bem.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Mas seria uma mudança até que é uma mudança no backend, né?  
**Henrique Luiz Sousa:** É, mas na verdade a gente vai ter a tela eh nós temos dois componentes separados, né?  
**Gustavo Akira Uekita:** Isso.  
**Henrique Luiz Sousa:** Então, quando o usuário for fazer o upload de um desses arquivos, a gente já sabe que é um comprovante de de residência ou de renda. Então, a gente salva em document baseado nesse parâmetro. Se o usuário subiu a foto do de um papel da parede,  
**Gustavo Akira Uekita:** Mhm.  
**Henrique Luiz Sousa:** aí ele forneceu um documento inválido,  
**Luiz Morais:** Muito válido.  
**Henrique Luiz Sousa:** mas a gente já tem parametrizado o que a gente estava esperando.  
**Luiz Morais:** Boa.  
**Henrique Luiz Sousa:** E aí vai ser a validação da CAF,  
**Luiz Morais:** Perfeito.  
**Henrique Luiz Sousa:** quem vai nos dar a resposta se aquele documento é válido ou não,  
**Gustavo Akira Uekita:** Угуm.  
**Henrique Luiz Sousa:** se ele teve adulteração ou qualquer outra coisa. Mas aí eu entendo que seria uma um  
**Luiz Morais:** Boa.  
**Henrique Luiz Sousa:** da da validação deles, né? Fala aí, Gu.  
   
 

### 00:11:29

   
**Luiz Morais:** Iso.  
**Guilherme Malinski:** Não, eu ia comentar esse ponto mesmo, né, que eu não sei se eles esperam um parâmetro lá pra gente informar o tipo do documento que tá sendo enviado paraa validação, mas a gente já saberia antes, tá, se vai ser a renda ou se vai ser a residência. E o segundo ponto é,  
**Gustavo Akira Uekita:** Ah.  
**Guilherme Malinski:** do meu ponto de vista, eu eu só queria tentar entender melhor qual que é o problema de eu tentar passar um documento não estruturado pela SDK, tá? Eu não sei qual que é o problema ainda de tentar passar, porque o acerta falou que não dá, mas a gente tá querendo tentar passar, né? pelo que eu tô vendo,  
**Gustavo Akira Uekita:** Eh,  
**Guilherme Malinski:** M.  
**Luiz Morais:** Ele não vai detectar o tipo no front, né? Aí o Akira vai confirmar se ele vai conseguir detectar no back. Aí se ele não conseguir detectar no back, existe um problema real que a gente pode misturar tipo de documento. Mas se ele conseguir detectar no back, tá salvo, a gente só vai ter um trabalho a mais.  
**Gustavo Akira Uekita:** Eu  
**Guilherme Malinski:** Beleza.  
**Henrique Luiz Sousa:** E quando a gente submete para eles a análise, a gente fala o tipo do documento.  
   
 

### 00:12:27

   
**Henrique Luiz Sousa:** Já não, eu não falo assim, quero analisar um comprovante de de residência, não.  
**Gustavo Akira Uekita:** mando um  
**Henrique Luiz Sousa:** só manda um documento lá e ele fala se aquele documento tem é válido ou não,  
**Gustavo Akira Uekita:** ataque.  
**Henrique Luiz Sousa:** se ele tem adulteração ou não. Então, se a pessoa subir um,  
**Gustavo Akira Uekita:** É  
**Henrique Luiz Sousa:** o problema seria a pessoa subir um comprovante de residência na  
**Gustavo Akira Uekita:** renda dano de  
**Henrique Luiz Sousa:** no lugar do de renda,  
**Gustavo Akira Uekita:** residência.  
**Henrique Luiz Sousa:** que aí nós não conseguiríamos saber no fronte e pode ser que não saiba no back end,  
**Gustavo Akira Uekita:** Isso,  
**Henrique Luiz Sousa:** que é esse o ponto que tem que você tá validando agora,  
**Gustavo Akira Uekita:** isso.  
**Henrique Luiz Sousa:** tá?  
**Gustavo Akira Uekita:** Eu tôando com ele se tem alguma configuração lá no no template pra gente  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** categorizar isso aí.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Eu tô conversando com o Richard sobre isso agora.  
**Henrique Luiz Sousa:** Tá bom.  
**Luiz Morais:** a resposta deles,  
**Henrique Luiz Sousa:** Beleza.  
**Luiz Morais:** se eles respondem também algum metadato que eles detectaram lá,  
**Gustavo Akira Uekita:** Eh,  
**Henrique Luiz Sousa:** M.  
   
 

### 00:13:17

   
**Luiz Morais:** né, o tipo. E a gente pode usar  
**Gustavo Akira Uekita:** tem alguns algumas coisas metadado, mas é muita coisa,  
**Luiz Morais:** isso.  
**Gustavo Akira Uekita:** tipo, é muita coisa se fazer a parte de de parcido. Ia ser um pouquinho ruim por causa que, por exemplo, pode vir a coisas da Copé, pode vir Sanepar,  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** pode vir eh tem muitos tipos de empresa,  
**Luiz Morais:** eh.  
**Gustavo Akira Uekita:** né? Pode falar, Ка.  
**Erika Miwa Takahama:** Acho que minha dúvida era exatamente essa que o que falou, eh, que tipo de validação o SD cada certa faz em um documento normal que na ela não vai fazer no no estruturado, né? Acredito que é só a identificação então de qual é o documento que tá colocando,  
**Gustavo Akira Uekita:** Uhum.  
**Erika Miwa Takahama:** apresentando na câmera.  
**Gustavo Akira Uekita:** Eh,  
**Erika Miwa Takahama:** Tem algum outro?  
**Gustavo Akira Uekita:** identificação é é a identificação,  
**Erika Miwa Takahama:** Uhum.  
**Gustavo Akira Uekita:** mas a parte de lado do documento e também uma pré-validação. O que que acontece? não documento estruturado, eles fazem uma pré-validação do front end para ver se a captura é vi tá validada ou não eles falam assim:  
   
 

### 00:14:20

   
**Henrique Luiz Sousa:** M.  
**Gustavo Akira Uekita:** "Ah, isso aqui é um RG". Beleza, ele foi tentar capturar um RG, ele vai verificar na hora que tirou a foto se aquele RG tá minimamente viável de ser analisado ou não. Senão ele recusa já no frontend.  
**Erika Miwa Takahama:** sem ler nada, né? Só de tipo qualidade da imagem, por exemplo.  
**Gustavo Akira Uekita:** Isso. Qualidade de imagem, formato, formato básico, né? Tipo, se tá tudo nos nas caixinhas corretas, mas a validação, a validação mesmo não acontece do  
**Erika Miwa Takahama:** Uhum.  
**Gustavo Akira Uekita:** backend.  
**Erika Miwa Takahama:** É isso. É f\*\*\*. E ainda mais que comprovante de residência, por exemplo, conta de água é um negócio enorme assim, né? Aí você colocar meio longe, já vai ficar tudo ruim para ler. Aí, nossa, a probabilidade de dar errado. Essa análise é muito alta.  
**Gustavo Akira Uekita:** estrato bancário.  
**Erika Miwa Takahama:** extrato bancário.  
**Gustavo Akira Uekita:** Então, eh,  
**Erika Miwa Takahama:** Nossa,  
**Gustavo Akira Uekita:** a pessoa mesmo leva um estrato, tira uma uma foto só de um extrato bancário inteiro  
   
 

### 00:15:16

   
**Erika Miwa Takahama:** gigantesco.  
**Gustavo Akira Uekita:** assim.  
**Henrique Luiz Sousa:** Será que nós deveríamos ter essa opção dele tirar foto?  
**Erika Miwa Takahama:** Amor,  
**Gustavo Akira Uekita:** Eu também  
**Henrique Luiz Sousa:** Será que não deveria eh dar a opção de subir digitalizado,  
**Erika Miwa Takahama:** conectar.  
**Henrique Luiz Sousa:** entendeu?  
**Gustavo Akira Uekita:** acho bem viável por causa que diferente de documentos estruturados que  
**Henrique Luiz Sousa:** Eh,  
**Gustavo Akira Uekita:** são eh lado frente verso, no máximo,  
**Henrique Luiz Sousa:** Eh  
**Gustavo Akira Uekita:** documentos não estruturados,  
**Erika Miwa Takahama:** M.  
**Henrique Luiz Sousa:** Ja.  
**Gustavo Akira Uekita:** eles podem vir um carço de coisa pra gente analisar. Eh, se o cliente tem problemas, né, dificuldades em tirar fotos de documentos estruturados, imagina não estruturados.  
**Erika Miwa Takahama:** Só que aí a gente vai permitir ele anexar imagens, porque aí pode ser a mesma coisa que ele vai tirar a foto do negócio e só anexar a imagem.  
**Luiz Morais:** Ele vai tirar foto ainda que sai.  
**Henrique Luiz Sousa:** É,  
**Luiz Morais:** M.  
**Henrique Luiz Sousa:** mas aí nesse caso,  
**Gustavo Akira Uekita:** A gente pode bloquear  
**Henrique Luiz Sousa:** é, aí nesse pode bloquear a imagem. É, é. Ou ela pode não tá legível e ele ser reprovado,  
   
 

### 00:16:07

   
**Gustavo Akira Uekita:** a  
**Henrique Luiz Sousa:** né? A gente pode falar: "Ó, se a imagem que você tá anexando não for legível, você não vai avançar,  
**Gustavo Akira Uekita:** reformação,  
**Henrique Luiz Sousa:** né?  
**Gustavo Akira Uekita:** mas a gente pode bloquear sim também.  
**Erika Miwa Takahama:** É  
**Gustavo Akira Uekita:** Se for verem que for um problema muito grande, a gente pode bloquear para ele só eh fazer upload de PDF, por exemplo. Aí é mais  
**Henrique Luiz Sousa:** É, mas se ele se ele quiser, ele consegue ainda, né?  
**Gustavo Akira Uekita:** certeza.  
**Henrique Luiz Sousa:** Porque ele pode pegar aquela foto, aquela foto e converter num PDF e subir.  
**Gustavo Akira Uekita:** Nosso cliente M espera que não sai faça isso. Espero. Mas sim, realmente tudo é burlável, né? Mas aí também o cliente tá fazendo força para não ser aprovado.  
**Erika Miwa Takahama:** Muita esforça.  
**Luiz Morais:** Esse cara aí já merece  
**Erika Miwa Takahama:** É isso.  
**Henrique Luiz Sousa:** Yeah.  
**Erika Miwa Takahama:** Vamos provar.  
**Luiz Morais:** já.  
**Gustavo Akira Uekita:** Alguém tem alguma notícia do Thiago? Tem na hora a gente começa a da porque já passou uns 17 minutos já.  
   
 

### 00:17:02

   
**Henrique Luiz Sousa:** Sim, vamos começar a daily.  
**Gustavo Akira Uekita:** Beleza, eu  
**Henrique Luiz Sousa:** Acho que a gente pode combinar sempre a daily é o máximo 5 minutos de tolerância,  
**Gustavo Akira Uekita:** vou  
**Henrique Luiz Sousa:** tá? Quem quem não chegou chega atrasado ou ou perde a daily, mas a gente sempre começar com com 5 minutos, 5 minutos de tolerância e a gente a gente segue com ela.  
**Gustavo Akira Uekita:** beleza, combinado. Então, 5 minutos de tolerância.  
**Henrique Luiz Sousa:** fechado.  
**Gustavo Akira Uekita:** Eh, Luí.  
**Luiz Morais:** Ah, esse que está em code review aí sobre o adicionar o lapid na biometria, né? Eu vi que já está aprovado. Ao sair da dele aqui, eu já vou fazer o mais e acompanhar. Eh, estou nesse que adicionar o mesmo campo Lapid em biometria, desculpe, em documentoscopia. Agora, eh, eu já até já implementei localmente, estou fazendo as revisões locais aqui para preparar o PR e aí até a próxima dele, fechar esses testes em stages e pegar outra coisa da minha parte. É isso.  
**Gustavo Akira Uekita:** Boa, boa. Eh, ainda não deu para pegar, né, Guilder?  
   
 

### 00:18:19

   
**Gustavo Akira Uekita:** O a  
**Guilherme Malinski:** Ah, boa. Ainda não. Eu comecei fazer na sexta-feira,  
**Gustavo Akira Uekita:** documentação  
**Guilherme Malinski:** mas aí eu tive que fazer um outro documento pro BPM lá, que o pessoal apresenta hoje, daí eu não fiz, tá? Mas eu vou fazer hoje, sim. Já consigo reservar aqui.  
**Gustavo Akira Uekita:** sem problemas. É, a documentação de testes ainda não tá pronta também, então. E como a gente ainda não, não sei se alguém vai utilizar isso sem o SDK de captura, então não tem pressa  
**Guilherme Malinski:** É,  
**Gustavo Akira Uekita:** não.  
**Guilherme Malinski:** foi bom ter esperado que agora a gente sabe que também não dá para fazer anexo, né? Então eu começo a escrever de uma forma que depois eu consiga ajustar lá para  
**Gustavo Akira Uekita:** Não sei. Uhum.  
**Guilherme Malinski:** deixar certinho como que vai ser a experiência mesmo.  
**Gustavo Akira Uekita:** Boa. Eh, da minha parte eu coloquei para Dôia o guia de integração da parte do backend. Quando a gente fizer a parte do front vai ter algumas atualizações, mas isso já vai est em outro épico.  
   
 

### 00:19:15

   
**Gustavo Akira Uekita:** Ã, eu fiz a retirada do HMC do end point da CF por causa das do produto que a gente contratou. Então eu adequi ao produto específico que tá contratado. Eh, tá em Code Review adicionas as novas anotações de tire produto em Trust Apps. Já fiz as mudanças de todos os nossos microfrontends e o BFF também já tá tudo certinho. Adicionei algumas alguns novos comentários nos teste nos testes sem stage. Vou atualizar de novo que o Richard acabou de me responder. E é isso. De pois Did é só a questão lá que eu coloquei na trad de anexar comprovante de renda, não residência, tá, pessoal? De uma olhada se a gente vai manter aquela tela, se a gente vai remover aquela tela. Ela já tá em produção, entre aspas, ninguém usa, mas e não tem produto específico para ela, mas ela já tá implementada tecnicamente,  
**Erika Miwa Takahama:** Ela tá dentro do componente.  
**Gustavo Akira Uekita:** já ela já ela existe dentro do componente de documentos app, que é o componente microfonente de documentoscopia. Ela seria para documentos de residência. Foi uma tela que a gente previu lá no começo, quando tava começando as conversa com a CAF.  
   
 

### 00:20:50

   
**Gustavo Akira Uekita:** Tanto que se você for ver quem implementou essa tela foi o Rafael Moura, que era o nosso antigo sior de frontend. Henrique, lembra do Rafael faz tempo. Nossa, eu acho que só tava eu e você daqui quando eu implementar essa tela.  
**Erika Miwa Takahama:** Mas ele é só para comprovante e residência.  
**Gustavo Akira Uekita:** Isso. Eh, mas é o que eu falei lá na trad,  
**Erika Miwa Takahama:** Aí você faz.  
**Gustavo Akira Uekita:** a gente precisa fazer ajustes. Então,  
**Erika Miwa Takahama:** Hum.  
**Gustavo Akira Uekita:** se necessário, a gente podia fazer ajustes para ser dos dois, tanto com problema de renda e residência e a gente poder fazer só a parte de  
**Erika Miwa Takahama:** É,  
**Gustavo Akira Uekita:** parametrização.  
**Erika Miwa Takahama:** mas ele ele de qualquer forma a gente tem que sair do componente de eu não sei que componente ele tá agora. Ele tá de Ah, é de documents.  
**Gustavo Akira Uekita:** É de é do componente de documentos que é a  
**Henrique Luiz Sousa:** é que a gente é é um documento de ingestão,  
**Gustavo Akira Uekita:** parte  
**Erika Miwa Takahama:** Ah,  
**Henrique Luiz Sousa:** né? é é um é o fronte de ingestão de documentos.  
   
 

### 00:21:46

   
**Gustavo Akira Uekita:** Isso.  
**Erika Miwa Takahama:** ah,  
**Henrique Luiz Sousa:** Então,  
**Erika Miwa Takahama:** eu pensei que era o de documentoscopia.  
**Henrique Luiz Sousa:** eh é é que é a gente é que a documentoscopia ela é quebrada em duas partes,  
**Gustavo Akira Uekita:** Isso.  
**Henrique Luiz Sousa:** né? A ingestão do documento e a análise.  
**Erika Miwa Takahama:** Ah,  
**Henrique Luiz Sousa:** Então, a esse componente de ingestão,  
**Erika Miwa Takahama:** tá,  
**Henrique Luiz Sousa:** ele poderia ser reaproveitado para qualquer documento, né? Todo todo mundo passa por ingestão e tem as suas experiências.  
**Erika Miwa Takahama:** entendi.  
**Gustavo Akira Uekita:** Essa é mandado para produtos diferentes para análise.  
**Erika Miwa Takahama:** Entendi.  
**Gustavo Akira Uekita:** Aí a gente divide.  
**Erika Miwa Takahama:** Tá. Eh, eu posso aproveitar esse momento então para perguntar uma coisa pro Gui, que foi o que eu perguntei para vocês na Eu falei com vocês na semana passada. Eh, Gui, eh, faz sentido a gente identificar qual tipo de comprovante de residência a o usuário tá, o cliente tá mandando, por exemplo, se a conta de gás,  
**Guilherme Malinski:** Eu acho  
**Erika Miwa Takahama:** água e, sei lá,  
**Gustavo Akira Uekita:** Ela  
   
 

### 00:22:35

   
**Erika Miwa Takahama:** internet.  
**Guilherme Malinski:** que a gente não, mas a gente precisa saber qual que a fornecedora aceita, tá? Ô Érica, aí eu peguei aqui, tá bom? Eu demorei mandar porque demoraram a mim mandar, mas eu peguei todos os tipos de documento que o pessoal coleta aqui pra residência, né? Se conta internet, luz, água. Eu só não li aqui o textão ainda, tá? E para renda eu fiz a mesma pergunta para saber o  
**Erika Miwa Takahama:** Não, tranquilo. É, é só porque esse componente, essa tela, exatamente, que o a Kira mandou, ela é para identificar qual que é o comprovante específico que a pessoa tá mandando, né? se não me engano, pelo que eu entendi da tela,  
**Henrique Luiz Sousa:** M.  
**Gustavo Akira Uekita:** faz tanta parte de identificação de que o que quer mandar junto com o envio também, a tela que eu mandei lá no grupo.  
**Erika Miwa Takahama:** você coloca embaixo a link anexa junto,  
**Gustavo Akira Uekita:** Isso.  
**Erika Miwa Takahama:** né? Tá? É, é porque se se a gente não precisar dessa informação, acho que a gente poderia tirar só esse campo assim de selecionar o tipo de documento.  
   
 

### 00:23:31

   
**Erika Miwa Takahama:** Conta de telefone fixo, eh, conta de telefone fixo, quem tem telefone fixo hoje em dia, né? Mas tudo bem. Eh, mas é, talvez a gente tira esse campo e a gente só ajusta essa tela, então. M.  
**Gustavo Akira Uekita:** Pode ser também. Eh, é só, era só um exemplo também, mas eh são os enuncios que a gente tinha na época. Na época a gente falava pra gente dividir tudo e fazer a identificação. Eu não sei o porquê, tá, pessoal? Eu eu eu só a gente só executou na época, mas antes a  
**Erika Miwa Takahama:** É, eu tenho receio de, sei lá, para operação é importante saber qual que é o tipo de coisa.  
**Luiz Morais:** uma validação, né? Só se tiver alguma validação.  
**Gustavo Akira Uekita:** gente  
**Luiz Morais:** Só aceitamos esses tipos aqui.  
**Erika Miwa Takahama:** É,  
**Luiz Morais:** aqui.  
**Erika Miwa Takahama:** mas acho que isso cai dentro do que o Gui falou, né? Qual que é o que o fornecedor aceita, talvez, né? Enfim, acho que não tem necessidade de falar qual que é o tipo de comprovante.  
   
 

### 00:24:28

   
**Gustavo Akira Uekita:** a única coisa que existe Hoje é que em document a gente faz a diferenciação. Lá a gente tem sim os lá conta de PTU, gás, etc. Mas tudo também pode virar declaração de residência, que é a gente tem o tipo genérico e a gente tem os tipos específicos. Não sei se hoje em dia utilizado dos dois. Eu teria que perguntar pro pessoal.  
**Erika Miwa Takahama:** Mas como ele identifica qual que é o tipo específico?  
**Gustavo Akira Uekita:** Eh, nem eu sei. E só existe document. É tipo, existe os tipos lá em document lá, né? para cada documento eles tipificam, mas não sei se eu utilizado. teria que eu teria que dar uma analisada se tem registros, por exemplo,  
**Erika Miwa Takahama:** Tá.  
**Gustavo Akira Uekita:** de conta de PTU, conta de gás ou se é tudo declaração de residência, por causo que ah de renda eu acho que só tem um que é o incom, mas o de residência eu teria que dar uma analisada melhor.  
**Erika Miwa Takahama:** Aí não especifica,  
**Guilherme Malinski:** M.  
**Erika Miwa Takahama:** tá? É que acho que talvez se a gente realmente precisar dessa informação no back, talvez é uma boa manter o campo no front.  
   
 

### 00:25:43

   
**Erika Miwa Takahama:** É,  
**Gustavo Akira Uekita:** seria mais uma necessidade de operações,  
**Erika Miwa Takahama:** vamos ter que entender.  
**Gustavo Akira Uekita:** eu acho.  
**Erika Miwa Takahama:** É, é. Eu concordo.  
**Gustavo Akira Uekita:** Mas,  
**Erika Miwa Takahama:** Também acho.  
**Gustavo Akira Uekita:** mas não sei. Eh,  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** é que eu não sei se teria algum ganho.  
**Luiz Morais:** até vão validar, né? Se tem se faz sentido.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** É, se não tiver sendo usado, agora a gente não consegue saber se tá sendo usado. Não, será  
**Gustavo Akira Uekita:** de em documente a gente teria a gente poderia pesquisar pelo  
**Luiz Morais:** porque  
**Gustavo Akira Uekita:** tipo  
**Luiz Morais:** se tem muitos, né? Porque se isso não tá sendo usado também,  
**Gustavo Akira Uekita:** isso  
**Luiz Morais:** isso acaba inchando a performance, o o banco,  
**Gustavo Akira Uekita:** aumentando  
**Luiz Morais:** até os desenvolvimento e complexidade com desenvolvimento.  
**Erika Miwa Takahama:** Eh,  
**Gustavo Akira Uekita:** complexidade.  
**Luiz Morais:** Mas por outro lado,  
**Erika Miwa Takahama:** M.  
**Luiz Morais:** se existe isso, a gente deve assumir que teve alguma motivação e pode ser validação,  
   
 

### 00:26:31

   
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** por exemplo, né? A o fluxo tal, a BU tal só aceita os tipos tal. Se for isso, é uma justificativa forte para manter e para eh custear, né?  
**Gustavo Akira Uekita:** Mas precisa  
**Luiz Morais:** É uma coisa muito complicada. É uma coisa que normalmente só se eles soubessem eh não sei se consigaria conseguiria levantar aí se ele se é relevante para eles ou não, porque faz diferença pra gente o custo de movimento, Gu, e a performance da aplicação. Isso daí, cada tipo desse aí é um índice. Ele vai, toda vez que vai inserir, vai escrever, vai alterar, ele vai escrever nesses índices.  
**Erika Miwa Takahama:** Ja.  
**Luiz Morais:** Então, quanto mais índices, maior a latência de escrita. Eh,  
**Gustavo Akira Uekita:** Além da latência de escrita,  
**Luiz Morais:** maior custo custa WS custo de  
**Gustavo Akira Uekita:** maior custo também de armazenagem.  
**Erika Miwa Takahama:** Eh, eu acho que é uma boa. E aí, Gu, não sei se você conseguiria talvez perguntar pra pessoa se é relevante já saber antes qual que é o tipo de  
**Luiz Morais:** armazenagem.  
**Erika Miwa Takahama:** comprovante. Eh, mas também fiquei pensando agora se no futuro a gente for avançar e, sei lá, precisar de IA, eh, vai analisar com IA.  
   
 

### 00:27:36

   
**Erika Miwa Takahama:** É, não é seria importante a gente saber qual o tipo de comprovante para falar para eles, para falar para eles,  
**Luiz Morais:** Ja.  
**Erika Miwa Takahama:** falar pro pras  
**Luiz Morais:** É, eles tá tratando como ser  
**Erika Miwa Takahama:** máquinas.  
**Gustavo Akira Uekita:** Fala para Mas sentido sim,  
**Erika Miwa Takahama:** É.  
**Guilherme Malinski:** Eu  
**Luiz Morais:** humano.  
**Gustavo Akira Uekita:** por causa que primeiro que comprovantes de residência são bem voláteis. A conta de luz de São Paulo é diferente da conta de luz do Paraná.  
**Erika Miwa Takahama:** Eh,  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** Então é uma  
**Luiz Morais:** é um tradeoff, né? Porque tem vantagens e tem eh custos aí.  
**Gustavo Akira Uekita:** questão,  
**Erika Miwa Takahama:** อ  
**Luiz Morais:** Aí tem que medir custo benefício.  
**Gustavo Akira Uekita:** vou falar aqui.  
**Guilherme Malinski:** preciso ver o que com quem para eu anotar aqui.  
**Gustavo Akira Uekita:** Ah, eu verifica com o pessoal que vai utilizar com provovante render e residência se é importante para eles terem identificado o tipo de comprovante,  
**Guilherme Malinski:** Você sabe quem que é essa tropa aí?  
**Gustavo Akira Uekita:** por exemplo, conta de gás.  
**Guilherme Malinski:** Esses nesses documento aí?  
   
 

### 00:28:38

   
**Gustavo Akira Uekita:** Eh,  
**Guilherme Malinski:** Acho que é a esteira toda, né? Fops,  
**Gustavo Akira Uekita:** eum,  
**Guilherme Malinski:** sei lá. Tem que ver com a Elisa, talvez também. Não,  
**Gustavo Akira Uekita:** sim.  
**Guilherme Malinski:** a Miriam.  
**Gustavo Akira Uekita:** Eu acho importante a esteira inteira tá alinhada nesse sentido por causa que pode ser que paraa originação não importe, mas pode ser que pós originação pode usar para alguma coisa.  
**Erika Miwa Takahama:** Mas eu acho que pós ordinação já teria passado por tipo formalização e aí formalização já poderia  
**Gustavo Akira Uekita:** Então  
**Erika Miwa Takahama:** indicar o que que é o documento, né?  
**Gustavo Akira Uekita:** também, mas aí aumenta a SLA, né?  
**Erika Miwa Takahama:** aumenta sla.  
**Gustavo Akira Uekita:** Tipo,  
**Erika Miwa Takahama:** É,  
**Gustavo Akira Uekita:** por causa que você vai demandar de uma análise humana.  
**Erika Miwa Takahama:** é, é, é verdade. A gente tá focando em alto serviço também, né? Tudo máquina, tudo tudo rápido.  
**Gustavo Akira Uekita:** tudo automatizado.  
**Erika Miwa Takahama:** É, tem isso.  
**Gustavo Akira Uekita:** É, mas assim, é, eu mando por escrito lá para você, mas é pr é bem importante pra gente saber por causa que o desenvolvimento vai ter o desenvolvimento vai depender bastante dessa  
   
 

### 00:29:42

   
**Luiz Morais:** Fa que até no custa WS,  
**Gustavo Akira Uekita:** resposta também.  
**Luiz Morais:** né? Porque o consumo de de mongo vai ser maior ou menor, depender.  
**Gustavo Akira Uekita:** Além de latência,  
**Erika Miwa Takahama:** Eh,  
**Gustavo Akira Uekita:** Так.  
**Erika Miwa Takahama:** mas gente, se a gente achar que o melhor caminho também é não ter esse detalhamento, a gente decide e só informa. Podemos fazer esse caminho,  
**Guilherme Malinski:** É isso que eu ia falar,  
**Erika Miwa Takahama:** essa abordagem.  
**Guilherme Malinski:** porque pelo que eu tô vendo, se só de fazer o tipo já vai trazer, além do esforço maior, vai aumentar o custo pra gente também. E hoje, eh, na operação de auto lá,  
**Erika Miwa Takahama:** Ча.  
**Guilherme Malinski:** ninguém informa o tipo, tá? Não tem nem campo lá em alta para informar o tipo de documento de renda e residência que tá sendo anexado. A galera só anexa lá a foto, eles mesmos validam e manda embora pra frente, né? Não sei como que chega lá em docums, não sei nem se chega para lá, né? Mas eu acho que não informa se é luz,  
**Luiz Morais:** Yeah.  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** Quando  
   
 

### 00:30:34

   
**Gustavo Akira Uekita:** pode.  
**Guilherme Malinski:** se é internet, isso não informa.  
**Luiz Morais:** não usam e não tem expectativa de usar,  
**Gustavo Akira Uekita:** Beleza.  
**Luiz Morais:** normalmente a prática é não usar aquilo e na frente se precisar inclui,  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** é um ref futuro, se precisar.  
**Luiz Morais:** É, mas esse incremento aí,  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** mas seria bom ver se se tem alguma expectativa também, porque eh tem a questão do do IA first, tem às vezes tem alguma visão aí para usar que a gente não esteja informado,  
**Gustavo Akira Uekita:** Não que seja e for.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Eu acho que no primeiro momento não seria para nada em si.  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** Eu acho que só seria para pedir para fazer a verificação.  
**Luiz Morais:** é.  
**Gustavo Akira Uekita:** Então seria tipo, ah, manda um comprovante de residência, manda um comprovante de renda e vai praira e a entre  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** aspas.  
**Luiz Morais:** acho que ele não vai entrar nessa camada  
**Gustavo Akira Uekita:** Eu acho que é uma camada muito adentro.  
**Luiz Morais:** aí.  
**Gustavo Akira Uekita:** seria mais uma camada pra gente fazer no futuro, como por exemplo, usar um recognition da vida para diminuir  
   
 

### 00:31:39

   
**Guilherme Malinski:** Ah,  
**Gustavo Akira Uekita:** custos.  
**Guilherme Malinski:** eu vou direto na fonte. Eu vou ver lá com o Aurélio se ele se ele tem essa visão lá em porque AI é importante que  
**Luiz Morais:** О.  
**Guilherme Malinski:** vocês falaram, o time de AI factory lá eles estão com várias iniciativas também para coletar documento no futuro, né? E aí eu não sei como que eles vão usar desses documentos lá.  
**Gustavo Akira Uekita:** importante.  
**Guilherme Malinski:** Isso é importante. E aí o Aurélio deve ter essa visão, eu já pergunto para ele, tá? Mas na minha visão mesmo, eu acho que é o que a Érica falou também,  
**Gustavo Akira Uekita:** Uhum.  
**Guilherme Malinski:** talvez a gente possa tomar uma decisão dentro da squad mesmo e a gente escorrega pro time, sabe? assumiu o compromisso, mas também perguntar rapidão, depois eu informo vocês aqui, tá?  
**Gustavo Akira Uekita:** Beleza.  
**Guilherme Malinski:** Mas eu acho que não vai ter problema mesmo,  
**Erika Miwa Takahama:** Só pode falar.  
**Luiz Morais:** da nossa parte.  
**Guilherme Malinski:** tá?  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** Pode falar da nossa parte.  
**Erika Miwa Takahama:** O meu é outro ponto.  
**Luiz Morais:** Acho que a gente pode fazer uma consulta para ver o quanto se já existe documentos com esses tipos eh mais específicos, né?  
   
 

### 00:32:28

   
**Luiz Morais:** Se não existir é uma boa uma boa embasamento para não ter, não usar.  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** Se já existir,  
**Gustavo Akira Uekita:** a gente faz uma uma chamada em  
**Luiz Morais:** se já existir, é, a gente faz essa consulta e passa, né, para vocês.  
**Gustavo Akira Uekita:** document.  
**Luiz Morais:** É porque já fala para Aurélio, olha, Aurélio, eh, isso aqui existe, até existe, mas não é usado. E aí, obviamente, tem um custo. Como é melhor, a gente para de usar isso daqui ou faz sentido a gente manter e  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** aumentar?  
**Erika Miwa Takahama:** Uma dúvida,  
**Gustavo Akira Uekita:** Sim.  
**Erika Miwa Takahama:** gente, não sei se você sabe, Gui, eh, na, eu tava quando você comentou, Gui, sobre o como é feito hoje, eu fui dar uma olhada aqui no Figma, na experiência de enviar o comprom de residência, né? Eh, aqui tem uma experiência de captura de do comprovante, frente do comprovante e eu acho que tem o verso do comprovante,  
**Guilherme Malinski:** Eu  
**Erika Miwa Takahama:** talvez, não sei. Eh, de onde que veio essa captura? É de algum fornecedor, de onde é nosso?  
   
 

### 00:33:29

   
**Guilherme Malinski:** acho que não é assim, tá? Eu acho,  
**Erika Miwa Takahama:** Não.  
**Guilherme Malinski:** eu acho que  
**Erika Miwa Takahama:** Ixe.  
**Luiz Morais:** Aí não aparece a frente.  
**Erika Miwa Takahama:** Então tá desatualizado.  
**Gustavo Akira Uekita:** Da onde? Nossa,  
**Guilherme Malinski:** não.  
**Gustavo Akira Uekita:** parece tela do  
**Erika Miwa Takahama:** É do do do da hub aqui.  
**Gustavo Akira Uekita:** do  
**Erika Miwa Takahama:** Ih, minha tela apagou aqui. Eh, tecnicamente é um vin hub. E aí quando vai anexar comprovante residência.  
**Guilherme Malinski:** Porque, ó, aí,  
**Gustavo Akira Uekita:** lá em cim.  
**Guilherme Malinski:** ó, cara, não sei. Eu acho que não é assim não, porque tipo assim, quando tu clica ali no,  
**Gustavo Akira Uekita:** Угу.  
**Guilherme Malinski:** você pode fazer um upload, normalmente ele abre lá o o meu meu meus arquivos do iPhone lá, né? Eu posso escolher se é PDF, se vai ser o anexo normal. E para tirar a foto ele abre a câmera do meu iPhone também. Eu já fiz um teste enviando. Acho que essa tela aí não tem não.  
   
 

### 00:34:19

   
**Guilherme Malinski:** Eu acho,  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** né? Não sei porque que tá assim.  
**Erika Miwa Takahama:** É,  
**Guilherme Malinski:** Mas daí, nossa, eu posso estar muito errada. Deve ter um AB rolando aí quando eu testei não caí no AB,  
**Luiz Morais:** Versa.  
**Guilherme Malinski:** mas não é assim não.  
**Erika Miwa Takahama:** caramba, pior que o Raul tá de férias, mas eu vou tentar descobrir que que tá errado nessa experiência  
**Guilherme Malinski:** Uhum. Até porque o renda e residência não precisa mandar frente versa,  
**Erika Miwa Takahama:** aqui.  
**Guilherme Malinski:** entendeu? Eu acho que tá estranho.  
**Gustavo Akira Uekita:** É porque a maioria das vezes não tem nem inversa,  
**Erika Miwa Takahama:** É,  
**Gustavo Akira Uekita:** eu  
**Guilherme Malinski:** É só a frente mesmo.  
**Gustavo Akira Uekita:** acho.  
**Guilherme Malinski:** Já era.  
**Erika Miwa Takahama:** é, tá estranho mesmo. Fente  
**Guilherme Malinski:** A renda também não é assim não,  
**Gustavo Akira Uekita:** Não.  
**Guilherme Malinski:** pessoal.  
**Gustavo Akira Uekita:** E ainda tá à frente verso do documento  
**Erika Miwa Takahama:** Eh,  
**Gustavo Akira Uekita:** pessoal.  
**Guilherme Malinski:** É, acho que ele copiou, tá?  
   
 

### 00:34:59

   
**Guilherme Malinski:** Não sei.  
**Gustavo Akira Uekita:** Hum, pode ser. Ah, mas assim, pessoal, eu vou continuar tirando as dúvidas com a certa. Qualquer qualquer novidade eu vou mandar lá no  
**Guilherme Malinski:** Boa. Ô Gu,  
**Erika Miwa Takahama:** É isso.  
**Gustavo Akira Uekita:** grupo.  
**Guilherme Malinski:** eu mandei lá, tá, todos os tipos de documento que a gente normalmente coleta, tá? Mandei no seu like. Vou mandar pro Luiz também,  
**Gustavo Akira Uekita:** Uhum.  
**Guilherme Malinski:** se vocês precisarem. Já tem de consulta aqui para algum, alguma dúvida lá, tá? E aí a gente consegue saber.  
**Gustavo Akira Uekita:** Beleza,  
**Guilherme Malinski:** Eu vou falar com a Auréliia lá hoje ainda para tirar essa dúvida também, tá?  
**Gustavo Akira Uekita:** beleza.  
**Guilherme Malinski:** Mas qualquer coisa, galera, no pior dos mundos, só o anexo do arquivo não tem problema, na minha visão também, tá? Acho que não tem problema ter que passar pela foto em real time lá, sabe? Acho que isso daí é bem específico de documento de identidade, biometria, né? Óbvio, biometria também precisa passar ali na hora, mas renda e residência achei que não.  
**Luiz Morais:** Agora aqui é uma lista de documentos aceitos,  
**Guilherme Malinski:** Nunca vi, nunca fiz bem de  
**Luiz Morais:** né?  
**Guilherme Malinski:** mar.  
**Luiz Morais:** E essa lista tá no nível mais específico, ó. Água, luz, gás, telefone, por exemplo, não tô vendo IPTU aqui, ó.  
**Erika Miwa Takahama:** Что?  
**Guilherme Malinski:** Fechou.  
**Luiz Morais:** É.  
**Guilherme Malinski:** Fechou. Valeu para vocês também.  
   
 

### A transcrição foi encerrada após 00:36:42

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr