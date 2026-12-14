# **ð Observações**  

 ago. 24, 2026

## **core-component- tech alignment**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com)

Anexos [core-component- tech alignment](https://calendar.google.com/calendar/event?eid=OWNnNWl0ZWIxNG83ZXBsNHRwbnFlamRjdTZfMjAyNjA4MjRUMTIxNTAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?usp=drive_web&tab=t.q4l43xhy15tr) 

  
  

### **Resumo**

Reunião abordou otimizações técnicas de pipeline, padronização de dados e melhorias em sistemas de monitoramento interno.  
  
**Otimização de Pipeline CI**  
A latência na integração contínua do frontend será reduzida através da paralelização de testes via estratégia de matriz. Esta mudança visa mitigar o tempo de execução excessivo causado pela estrutura atual dos testes.  
  
**Arquitetura de Dados**  
Classes seladas foram adotadas para substituir a estrutura de tags na classificação de eventos. A decisão garante tipagem forte e maior consistência semântica para dados complexos em todo o sistema.  
  
**Monitoramento e Logs**  
Implementações de automação via bots e melhorias na visibilidade de logs para mensagens com falha facilitaram o diagnóstico de erros. O relatório pendente está concluído e em fase final de validação.

  
  

### **Decisões**

## **Alinhada**

  - **Otimização do pipeline CI com Matrix** A equipe decidiu implementar a estratégia de 'Matrix' no pipeline de CI para paralelizar a execução dos testes de frontend e reduzir o tempo de processamento.
  - **Adoção de Sealed Classes para estruturação** A equipe optou por utilizar Sealed Classes em vez de tags genéricas para garantir tipagem forte, melhor estruturação de dados e clareza na implementação dos eventos de domínio.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=ogiioxiX7Kuiq554APFyDxIPOAIIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=ogiioxiX7Kuiq554APFyDxIPOAIIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Mateus Alcova\] Otimizar testes CI: Implementar paralelismo no CI utilizando a estratégia de Matrix para a execução dos testes de widgets no frontend.
  - \[O grupo\] Definir tags: Decidir a estrutura técnica a ser adotada para as classificações da aplicação LAP.
  - \[Renan Santos\] Cobrar equipe: Marcar os membros responsáveis no canal Prodtech para concluir a decisão sobre as tags.

  
  

### **Detalhes**

  - **Otimização do Pipeline de CI do Frontend**: Mateus Alcova relatou uma lentidão significativa no processo de Integração Contínua (CI) do frontend, com a execução de testes atingindo cerca de 40 minutos. O problema ocorre porque o Quality Gate executa testes para todos os widgets sempre que uma nova Pull Request (PR) é aberta, o que foi exacerbado pela adição de um novo widget para a tela de revisão de proposta ([00:00:00](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.xq9mb7qzk3e)). Para resolver essa questão, Renan Santos e Mateus Alcova discutiram a implementação da estratégia de Matrix no Git, permitindo que os testes de cada widget sejam executados em paralelo em máquinas separadas, em vez de depender apenas de threads na mesma máquina ([00:03:17](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.n3fl8oyt285y)). Mateus Alcova confirmou que já possui uma solução agendada utilizando essa abordagem de Matrix, que já é aplicada nos processos de build e deploy ([00:06:01](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.gzynm1b0di29)).
  - **Estrutura de Dados e Uso de Tags na Laps**: Houve uma discussão sobre a melhor forma de estruturar a segmentação e classificação dentro da aplicação Laps ([00:06:50](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.xfimrxnz9cti)). Renan Santos defendeu o uso de tags para essa finalidade, argumentando que isso oferece flexibilidade para classificar elementos como "crossell" ([00:07:26](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.tohwd32dnzr1)). No entanto, Marcelo Rodrigues (Marcelinho) expressou preocupação de que o uso indiscriminado de tags possa se tornar genérico demais, poluindo a estrutura de dados e exigindo uma disciplina difícil de manter em um ambiente colaborativo ([00:11:52](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.4h8s2g6xkar4)) ([00:14:51](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.ik7j5e2kdjp7)). Renan Santos reconheceu que, em alguns casos, as classificações poderiam ser mais estruturadas em vez de apenas tags, ponderando sobre como lidar com a complexidade de listas e valores associados ([00:12:56](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.qd35ccvaivru)).
  - **Adoção de Classes Seladas como Solução Técnica**: Marcelo Rodrigues (Marcelinho) propôs o uso de classes seladas (Sealed Classes) como uma solução técnica superior ao uso de tags para resolver a estruturação de eventos de domínio e tipos de dados ([00:16:01](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.dprbbyfq2z60)). Essa abordagem permite definir um universo fixo e fechado de subclasses, garantindo tipagem forte em tempo de compilação, o que evita payloads confusos e não estruturados ([00:16:55](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.g3l80ntedj4x)) ([00:18:37](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.g79j8wu6hnhd)). O time concordou que utilizar interfaces ou classes seladas proporciona maior legibilidade, segurança e consistência semântica para o código, especialmente para casos como IDs de aquisição ou eventos de domínio que possuem propriedades variáveis ([00:16:55](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.g3l80ntedj4x)) ([00:19:32](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.7m7cq9dzgqy1)).
  - **Refinamento de Monitoramento e Bots**: Marcelo Rodrigues (Marcelinho) compartilhou melhorias implementadas no sistema de monitoramento, destacando a utilização de um robô que acompanha os alertas e responde conforme necessário. Esse processo permite um aprendizado contínuo, onde o bot realiza revisões periódicas da atuação do sistema e sugere ajustes, que são então aplicados pelo time para refinamento ([00:21:57](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.bkbib12lu8)).
  - **Melhorias de Visibilidade em Logs e Dead Letter Queue**: Marcelo Rodrigues (Marcelinho) discutiu um problema anterior onde logs não exibiam detalhes de erro quando mensagens eram enviadas para a Dead Letter Queue (DLQ), forçando uma verificação manual na AWS para ler as mensagens SQS e identificar a causa raiz. Como solução, Marcelo Rodrigues (Marcelinho) submeteu uma Pull Request para melhorar a visibilidade dos logs, garantindo que as mensagens de falha, especialmente eventos do Kafka que vão para quarentena, contenham as informações de erro necessárias para facilitar o diagnóstico ([00:22:51](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.ninx08ofhvmg)).
  - **Status e Prazo do Relatório**: Em relação ao relatório pendente, Marcelo Rodrigues (Marcelinho) confirmou que o prazo original era sexta-feira, dia 21. O relatório já está construído e operando conforme o esperado, e o trabalho atual consiste na finalização de detalhes e na validação final para concluir a entrega ([00:23:44](https://docs.google.com/document/d/1m6vLWy6AXkeOiKcP22ISdT6N01Je7uTwHjgyP8Ks5a8/edit?ouid=108913238464406425154#heading=h.g0vcaz4pilra)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ogiioxiX7Kuiq554APFyDxIPOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 24, 2026

## **core-component- tech alignment - Transcrição**

### **00:00:00**

  

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Mateus Alcova:** Fala, Marcelinho. Bom dia.

**Marcelo Rodrigues (Marcelinho):** E bom dia.

**Mateus Alcova:** Desculpa demora aí.

**Marcelo Rodrigues (Marcelinho):** Bem,

**Mateus Alcova:** Tô bem.

**Marcelo Rodrigues (Marcelinho):** de

**Mateus Alcova:** Você

**Marcelo Rodrigues (Marcelinho):** boas.

**Mateus Alcova:** acho que o Renato não vai chegar a tempo, parece, né? Mandou no invite.

**Marcelo Rodrigues (Marcelinho):** Ah, é? Ixe, não vi. Ah, então acho que tem algum, você tem algum assunto?

**Mateus Alcova:** Ah, que eu lembro a parte aqui no frontend, eh, só a questão lá do CSD demorando meia hora, mas mais isso mesmo. Já tem uma solução agendada também.

**Marcelo Rodrigues (Marcelinho):** Mas começou recente isso.

**Mateus Alcova:** É o Renan aí,

**Marcelo Rodrigues (Marcelinho):** Bom dia, BR.

**Mateus Alcova:** cara. Já tava um tempo, eu acho, mas eu acho que nunca notou assim, porque o CI ali ele é um pouco inteligente no sentido de eh ele o Quality Gate só vai executar conforme a a sua PR. Então, talvez a maioria das PR sempre foram focadas nos widgets, sabe?

  
  

### **00:02:19**

  

**Mateus Alcova:** Eh, específicos, né? Então, só rodou o teste daquele widget. Aí quando eu precisei criar aqui o novo widget paraa tela de revisão de proposta, aí afetou todos, sabe?

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Mateus Alcova:** Porque quando você adiciona um pacote novo e tal,

**Marcelo Rodrigues (Marcelinho):** M.

**Mateus Alcova:** aí que eu entendi, falei:"Nossa, tá demorando meia hora". Aí falei:"Caraca, que é isso?" Não, 40 minutos não é nem é nem meia hora. H, eu já criei a tarefa e tal e já tem uma solução agendada que é tipo tentar eh rodar em paralelo ali, criar um aquele oão do Matrix, né, no Git, né, que ela fica Yeah.

**Renan Santos:** É teste que tá demorando.

**Mateus Alcova:** Sim, Renan.

**Renan Santos:** É, mas tem que ser para trás.

**Mateus Alcova:** de todos os widgets ser todos os widgets ser executado ao mesmo tempo.

**Renan Santos:** 40 minutos.

**Mateus Alcova:** 40 minutos não é stage

**Renan Santos:** produção. Eh, ah, é, tá,

**Mateus Alcova:** mesmo.

**Renan Santos:** que tem que rodar mesmo esquema, né?

  
  

### **00:03:17**

  

**Renan Santos:** Tem que rodar os testes de novo.

**Mateus Alcova:** Isso não,

**Renan Santos:** Em produção a gente roda o T de novo.

**Mateus Alcova:** não.

**Renan Santos:** Ah, tá.

**Mateus Alcova:** Eh, é só o work a nível de PR mesmo, mas demorou muito,

**Renan Santos:** Sees

**Mateus Alcova:** cara, para mim subir como a gente dividiu em em PRs, né? Isso afitou ali a subida, né, um pouco. Isso é um problema. Por isso que eu já quis criar a tarefa e já estressar uma solução ali.

**Renan Santos:** já não rodam separado cada cada widget.

**Mateus Alcova:** Eh, ele no NX eu consigo fazer ele rodar em sete trads ali em paralelo. Só que como é o mesmo recurso, né, a mesma máquina,

**Renan Santos:** Tem é que o o Matrix é a mesma coisa,

**Mateus Alcova:** eu acho que não adiantou. Eh,

**Renan Santos:** cara. Ele não não separa em máquina diferente, eu acho.

**Mateus Alcova:** será que não? Eu acho que sim, hein?

**Renan Santos:** Máquina

**Mateus Alcova:** Sim. Dentro do, tipo assim, cada workflow que roda,

**Renan Santos:** diferente.

**Mateus Alcova:** cada, digamos, é tudo workflow só uma sequência, né?

  
  

### **00:04:22**

  

**Mateus Alcova:** Eh, cada action que roda ali é uma, talvez é uma máquina, cara.

**Renan Santos:** Não tenho certeza.

**Mateus Alcova:** Ou eu tô viajando.

**Renan Santos:** Fandro não é diferentes máquinas mesmo. Tá certo.

**Mateus Alcova:** Ah, legal ali.

**Renan Santos:** Isso aí falando, né? Vou confiando nela

**Mateus Alcova:** Uhum.

**Renan Santos:** aqui.

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** É

**Marcelo Rodrigues (Marcelinho):** mas é o que faz mais sentido, porque já roda em paralelo,

**Mateus Alcova:** porque

**Marcelo Rodrigues (Marcelinho):** né? Teste já não é assim os testes que estão rodando na

**Mateus Alcova:** sim,

**Renan Santos:** É que,

**Marcelo Rodrigues (Marcelinho):** máquina.

**Renan Santos:** por exemplo, você consegue rodar em paralelo o gest lá do do JavaScript, você consegue rodar em paralelo na tua máquina, não significa que ele vai abrir mais é trads,

**Marcelo Rodrigues (Marcelinho):** Isso é trad,

**Renan Santos:** né, que ele pega ali.

**Mateus Alcova:** Ja.

**Marcelo Rodrigues (Marcelinho):** mas ele abre várias trades já automaticamente para você,

**Renan Santos:** Isso.

**Marcelo Rodrigues (Marcelinho):** a não ser que você configura

**Renan Santos:** Mas o acho que o o que pega ali pro que o Mateus tá falando que tem que ser tipo como se fosse assim máquina.

  
  

### **00:05:20**

  

**Marcelo Rodrigues (Marcelinho):** diferente.

**Renan Santos:** É que não sei se

**Marcelo Rodrigues (Marcelinho):** Não, não é outra coisa não. Mas o ponto é que, tipo, só pode ser máquina, porque qual que seria a vantagem do Matrix,

**Renan Santos:** tradu

**Marcelo Rodrigues (Marcelinho):** sendo que já paralelismo de trad já roda, entendeu? Porque o problema de você colocar na mesma máquina é que ela,

**Mateus Alcova:** Uhum.

**Marcelo Rodrigues (Marcelinho):** cara, ela tem a CPU dela também, não dá para dar vazão, né? Aí você roda máquina diferente,

**Mateus Alcova:** Exato.

**Marcelo Rodrigues (Marcelinho):** você tá multiplicando aquela CPU ali, né?

**Mateus Alcova:** É, por mais

**Marcelo Rodrigues (Marcelinho):** E a memória,

**Renan Santos:** até do que o NX faz,

**Marcelo Rodrigues (Marcelinho):** tudo.

**Mateus Alcova:** que

**Renan Santos:** eu achei que ele já fazia algo parecido assim, sabe?

**Marcelo Rodrigues (Marcelinho):** Ah, não,

**Renan Santos:** Mas então ele tá separando em trads dentro da mesma máquina.

**Marcelo Rodrigues (Marcelinho):** acho que é 5000 máquinas. Ja. Eu acho que

**Renan Santos:** E o Matrix deve resolver.

**Marcelo Rodrigues (Marcelinho):** sim.

  
  

### **00:06:01**

  

**Renan Santos:** O que daria para você tentar fazer? Não sei se funciona. Não sei se o Matrix é só para teste, cara. Você podia ter poderia tentar usar o Matrix pros widgets, né, para isolar literalmente cada um em uma

**Mateus Alcova:** É sim.

**Renan Santos:** máquina.

**Mateus Alcova:** Eu já faço isso pro build e para deploy. Eh, talvez faltou a perninha do teste, né?

**Renan Santos:** Uhum.

**Mateus Alcova:** Já é Matrix desde o início.

**Renan Santos:** E eles não têm dependência, né? Não tem dependência de brotos.

**Mateus Alcova:** É exato.

**Renan Santos:** Então,

**Mateus Alcova:** Exato. Já dá para ser Matrix.

**Renan Santos:** boa.

**Mateus Alcova:** Boa provocação, tá? Legal.

**Renan Santos:** Eu tenho uma uma cão agora com a com a Tática, não preciso ficar. Eu ia sugerir essa agenda, não sei que eu não consigo participar dela porque eu tenho essa reunião tá sempre na segunda ali no vermelho. Eh,

**Mateus Alcova:** Ага.

**Renan Santos:** era bom que fia sugeria a gente concluir lá porque nem interagiu muito naquela aquela trad das tags lá, não sei se o Mateus viu também que é aquilo que a gente conversou lá,

  
  

### **00:06:50**

  

**Marcelo Rodrigues (Marcelinho):** Ah.

**Renan Santos:** tá? do da Lápis,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** só para bater o martelo, que não quero levar até quinta-feira de novo. Na quinta-feira a galera achou, pô, não decidimos ainda.

**Marcelo Rodrigues (Marcelinho):** Pois é.

**Renan Santos:** Putz,

**Marcelo Rodrigues (Marcelinho):** Então, é, cara, eu acho que assim, eh,

**Renan Santos:** queria

**Marcelo Rodrigues (Marcelinho):** cara, quem que é o Honor da L application?

**Renan Santos:** é assim no papel,

**Marcelo Rodrigues (Marcelinho):** É, então, mas mas é aquilo,

**Renan Santos:** no papel eu tive aqui,

**Marcelo Rodrigues (Marcelinho):** você tem é, então é o time aqui.

**Renan Santos:** tá?

**Mateus Alcova:** Так.

**Marcelo Rodrigues (Marcelinho):** Então, cara, deê um argumento forte, se não der, cara, é comite, cara. Desagr comite e vai embora, cara. A não ser que a gente mude a parada. Mas cadê, qual é a solução? A gente precisa chegar na solução. Não dá para ficar no

**Renan Santos:** Ah,

**Marcelo Rodrigues (Marcelinho):** leng.

**Renan Santos:** eu tô considerando os argumentos daquela semana e para mim é tags.

  
  

### **00:07:26**

  

**Renan Santos:** Conta que ele terminou a call falando, mas vamos vamos conversar, vamos ver se não tem uma sugestão melhor,

**Marcelo Rodrigues (Marcelinho):** É, vamos conversar. Ah,

**Renan Santos:** aí não dá, cara.

**Marcelo Rodrigues (Marcelinho):** eu acho que é,

**Renan Santos:** Então, por mim, eu se queria com tags

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** eu entendo o ponto dele em tags, cara, de tipo,

**Renan Santos:** mesmo.

**Marcelo Rodrigues (Marcelinho):** realmente a preocupação que eu tenho é realmente ficar aumentando isso daí e a tag servir para tudo depois todo mundo quer enfiar na tag, porque é muito genérico.

**Renan Santos:** É o que que eu já prevejo que vai paraa tag, tá? Return. Para saber se é return,

**Marcelo Rodrigues (Marcelinho):** E a tag vai ser dupla,

**Renan Santos:** pessoal vai criar uma tag.

**Marcelo Rodrigues (Marcelinho):** tipo chave, dois pontos valor. Queria

**Renan Santos:** Isso tem que ser. Tem que ser porque a gente vai ter alguns valores que vão ser a re

**Marcelo Rodrigues (Marcelinho):** isso?

**Renan Santos:** também, vão ser uma lista. Então pegar coracel, por exemplo, crossel é uma chave, o valor dele pode ser um vários crosscéis ser ali possível.

  
  

### **00:08:10**

  

**Mateus Alcova:** Sì.

**Renan Santos:** Eu tenho esse exemplo de tag, eu vou ter os buleanos,

**Marcelo Rodrigues (Marcelinho):** Mas aí uma tag, como é que ficaria uma tag assim?

**Renan Santos:** que é um string, não sei. Então aí que tá, tá lá tem as sugestões lá. A outra opção para eu fazer lista com tag é repetir a tag. Só que para pensando em objeto aqui não é objeto, é um arrei, né? Tags arrei. Aí eu consigo consigo repetir a tag, consigo ter mais de um, tipo crossel, crossel, crosscel e cada um com um valor a mesma opção. Tá lá, inclusive tá lá na na doc lá tem as duas as tem quatro sugestões,

**Marcelo Rodrigues (Marcelinho):** Так

**Renan Santos:** na verdade, cara, de como seguir lá meio misturando essas coisas. É mais bater isso, cara.

**Marcelo Rodrigues (Marcelinho):** Mhm.

**Renan Santos:** Só que aí assim que é difícil, cara. O Edu até comentou algumas coisas lá que o Edu não participou da conversa aquela vez, mas ele viu a Doc ali, ele comentou algumas coisas da opinião dele ali, tipo de algumas regras possíveis ali de eu não entendi muito bem, né? Ele falou que não podia ser reestruturação em crossel.

  
  

### **00:09:10**

  

**Renan Santos:** Para mim podia

**Marcelo Rodrigues (Marcelinho):** É, mas eu entendi o ponto dele. É porque assim do se for purista na coisa realmente não pode ser um ou outro,

**Renan Santos:** ser

**Marcelo Rodrigues (Marcelinho):** pode ser uma leitura, tipo, ah, eu tô falando que é uma, para mim quando eu tô falando de uma reestruturação, não me importa a classificação dele, se é crossel ou não. É uma tipo, é só uma uma, né, reestruturação, é, na verdade é tipo renegociação,

**Renan Santos:** pens que agora é uma tag. É uma técnica.

**Marcelo Rodrigues (Marcelinho):** né, que ele falou, acho que foi foi um específico

**Renan Santos:** Então, mas é uma técnica. Ah,

**Marcelo Rodrigues (Marcelinho):** pela é que assim,

**Renan Santos:** então é bom. É que o ponto do Croacel tem

**Marcelo Rodrigues (Marcelinho):** por exemplo, a pessoa vem aqui só quer alterar data de vencimento,

**Renan Santos:** um

**Marcelo Rodrigues (Marcelinho):** entendeu? Se a pessoa só quer alterar data de vencimento, eu tenho que carimbar que é coração, não, eu só quero alterar data de vencimento, não importa o resto, entendeu? para não atrapalhar o entendimento geral,

  
  

### **00:09:56**

  

**Renan Santos:** Ah, eu eu entendo,

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Renan Santos:** mas para mim é se é crossel,

**Marcelo Rodrigues (Marcelinho):** É, me parece um overkill também.

**Renan Santos:** é crossel,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** não importa. Tipo,

**Marcelo Rodrigues (Marcelinho):** é, entendi.

**Renan Santos:** a não ser que eu tenha uma regra que vai atrapalhar,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** mas daí na hora de que implementar a regra tem que pensar em todos os cenários,

**Marcelo Rodrigues (Marcelinho):** é,

**Renan Santos:** sabe?

**Marcelo Rodrigues (Marcelinho):** exato. Tem que ter a foto,

**Renan Santos:** Porque agora é isso.

**Marcelo Rodrigues (Marcelinho):** né? Ele não deixa de ser crossel porque ah você não usa não.

**Renan Santos:** Exatamente. Exatamente.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Não deixa de ser crossel.

**Marcelo Rodrigues (Marcelinho):** também acho que é esse

**Renan Santos:** Só tem uma uma um ponto sobre crossel que o pessoal falou que o crossel ativa e o crossel não ativa que faz

**Marcelo Rodrigues (Marcelinho):** processo ativo e não ativo.

**Renan Santos:** diferença para o celato ativo em outro produto e o processo que

  
  

### **00:10:24**

  

**Marcelo Rodrigues (Marcelinho):** Ah, verdade. Pode crer.

**Renan Santos:** já foi quitado no outro produto.

**Marcelo Rodrigues (Marcelinho):** Sim,

**Renan Santos:** Só que se eu tô ignorando para mim todos a gente,

**Marcelo Rodrigues (Marcelinho):** sim,

**Renan Santos:** cara, seja quitado ou não, vai ficar marcado como produção.

**Marcelo Rodrigues (Marcelinho):** isso é porque a gente já conhece o a pessoa, né?

**Renan Santos:** Isso. E tem um um outro problema que é o coração de seguros, que esse a gente marca como como coracel sem conhecer a pessoa.

**Mateus Alcova:** M.

**Marcelo Rodrigues (Marcelinho):** Cara, ó que engraçado,

**Renan Santos:** E a gente usou a gente usou essa segmentação para para

**Marcelo Rodrigues (Marcelinho):** mano, que ficou aqui, ó, de tirar foto. Cara,

**Renan Santos:** resolver um problema lá e ficou,

**Marcelo Rodrigues (Marcelinho):** eu tava vendo um detalhe aqui que ficou muito engraçado,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** cara. O fio aqui, ó, tá emendando como se fosse

**Mateus Alcova:** Ai meu Deus,

**Renan Santos:** Eu

**Mateus Alcova:** entendi. Que loucura, velho.

**Marcelo Rodrigues (Marcelinho):** ficou certinho assim,

**Mateus Alcova:** Entendi.

  
  

### **00:11:12**

  

**Mateus Alcova:** Ar.

**Marcelo Rodrigues (Marcelinho):** ó.

**Mateus Alcova:** Ai.

**Renan Santos:** vi um hoje, eu vi ontem um off tópico mesmo,

**Mateus Alcova:** É.

**Renan Santos:** cara com wallpaper, ele tirou uma foto de trás, ele ah, ele fica com monitor pra janela. Aí ele tirou uma foto do que que o que que tem atrás do monitor, o wallpaper dele é tipo a continuação da parede dele assim.

**Marcelo Rodrigues (Marcelinho):** Caramba,

**Renan Santos:** Aí fica os fios passando.

**Mateus Alcova:** Nossa,

**Marcelo Rodrigues (Marcelinho):** que legal,

**Mateus Alcova:** é muito top.

**Renan Santos:** É que o meu, o meu é para,

**Mateus Alcova:** Tá tudo integrado.

**Marcelo Rodrigues (Marcelinho):** cara.

**Renan Santos:** então o meu é para parede branca. Não dá ficar palha, mas para quem tem pra janela, para alguma coisa assim,

**Mateus Alcova:** É,

**Renan Santos:** que tem vista.

**Marcelo Rodrigues (Marcelinho):** Que legal.

**Mateus Alcova:** é legal mesmo. Ô, essa trad,

**Renan Santos:** Ô,

**Mateus Alcova:** gente,

**Renan Santos:** cara,

**Mateus Alcova:** sobre as tags.

**Renan Santos:** tá no tá no prodtech,

**Mateus Alcova:** Ah, tá. Deixa eu dar uma olhadinha.

**Renan Santos:** pesquisa tags lá ou provavelmente a minha última mensagem lá, né?

  
  

### **00:11:52**

  

**Mateus Alcova:** Ah, você cria um artefato, né? Entendi.

**Renan Santos:** É,

**Mateus Alcova:** Tá.

**Renan Santos:** é a minha última mensagem lá

**Mateus Alcova:** Ah, perfilos clientes lap. Ah, entendi. Vou dar uma olhada

**Renan Santos:** Isso.

**Mateus Alcova:** aqui.

**Marcelo Rodrigues (Marcelinho):** É, é importante ver mesmo. A precisa definir logo isso aí, né? É,

**Renan Santos:** Vou marcar a galera de novo

**Marcelo Rodrigues (Marcelinho):** eu não tenho boas experiências assim com,

**Renan Santos:** ali.

**Marcelo Rodrigues (Marcelinho):** eu gostava bastante de tag, mas cara, meu receio ficar que nem me deu hoje, sabe? Aquele monte de coisa lá entra o lead

**Renan Santos:** É,

**Mateus Alcova:** É um monte,

**Marcelo Rodrigues (Marcelinho):** lá.

**Renan Santos:** cara, assim, eu acho preciosismo, tá? Porque se eu vou colocar isso nas tags,

**Mateus Alcova:** né?

**Renan Santos:** eu só tô descendo um nível ali. A marcação vai existir igual, sabe? Se eu colocar uma tag de segmentação, eu posso colocar ela na tag e posso colocar ela na raiz. A tag vai deixar ela um pouquinho mais organizada.

  
  

### **00:12:56**

  

**Renan Santos:** São tags, só que tem coisas ali que eu poderia chamar que são classificações, não são tags. Eu estou classificando, né? poderia ser uma classificação mais estruturada,

**Mateus Alcova:** Okay.

**Marcelo Rodrigues (Marcelinho):** Ah, mas a tag é a ideia da tag é a tag de classificação, né? Se a gente for ver é o quê? É a gente colocar a etiqueta. Tag em inglês é etiqueta. Então você tem um monte de caixa, você bota uma etiqueta nela de você tá classificando sempre, né? Essa é a função da tag, né? Ela por si só é uma classificação aí,

**Renan Santos:** Так.

**Marcelo Rodrigues (Marcelinho):** só que é genérico, né? Você consegue classificar por 1000 coisas diferentes e aí que entra o problema de você acabar poluindo as coisas, sabe? Mas aí, qual que é o objetivo da tag? A gente evitar ficar construindo 1000 estruturas diferentes, a gente reaproveitar as estruturas. Acho que é isso que a gente tem que refletir aqui também, né? Porque se elas são independentes, por que que não coloca estrutura separada ao invzag?

  
  

### **00:13:59**

  

**Renan Santos:** são independentes, cara. É, não é que são independentes, né? Eu posso continuar chamando de tag. Eu digo que, tipo, poderia ser mais estruturado. Eu posso marcar um igual a gente tem hoje lá, a gente tem o repetition type, ele é estruturado porque eu tenho crossell, opcel, daí dentro tem outros valores. Eh, não faz sentido ser tag ali.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** O que eu tô fazendo é pegar lá na ponta dessa estrutura e marcar cada um da ponta ali com uma tagzinha. Isso aqui tá, isso aqui muda aqui, né? Então eu eu morre o conceito,

**Marcelo Rodrigues (Marcelinho):** Para facilitar a leitura, você fala

**Renan Santos:** morre o não mexe. É porque a gente não quer isso na na raiz da lápis, porque a gente não entende que isso é um valor que faz sentido tá ali. Eh, por outro lado, time de reestruturação, cara, criou uns campos lá variáveis que às vezes a LAP tem, às vezes não, de acordo com o restr type que que eles entenderam fazer sentido, tipo, deixaram estruturados. Poderiam ser tags também em alguns casos, mas que eu falo lá eles fizeram estruturado. Eu tenho resurso type, quando eu tenho ele, eu tenho um campo adicional aqui que diz uma coisa.

  
  

### **00:14:51**

  

**Renan Santos:** Se eu for um outro valor de um outro campo, fizeram algo desse tipo, sabe?

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Renan Santos:** Uma estrutura. Para mim, o repetition type é uma estrutura igual, né? poderia ser uma estrutura repetition se peg, aliás, a gente só reduz um pouquinho a gostou, deixar ela mais direta, né? E como etiqueta, eu não tenho isso como um valor estruturado. Se eu quiser um dia colocar um campo a mais ali, tipo, ah, procell agora eu quero diferenciar o procel, não sei do quê, aí eu vou ter que se diferenciar em tag, sabe? Aí tem que ser crossel, opcelaria, mas acho que não é o caso assim de no futuro ter algo assim, sabe?

**Marcelo Rodrigues (Marcelinho):** Mas para classificar essas coisas aqui hoje não tem, né, Crossel e tudo mais, né? É, eu acho complicado esse negócio de tag, cara. Na dúvida eu faria estruturado. Eu gostava da ideia de tag, cara, mas só que ela começa, ela depende de uma disciplina, sabe? E aí tem muita gente construindo a lao mesmo tempo. Hoje é um sistema meio complicado porque todo mundo precisa de um monte de dado e vem muito de inource.

  
  

### **00:16:01**

  

**Mateus Alcova:** Talvez você resolve com Enum tipagem forte daí, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Não, para resolver tecnicamente é de boa. Você pode colocar,

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** por exemplo,

**Mateus Alcova:** entendi o ponto.

**Marcelo Rodrigues (Marcelinho):** uma sil, uma sil é mais flexível que o enum.

**Mateus Alcova:** Aham,

**Marcelo Rodrigues (Marcelinho):** Aí você não tem um enum,

**Mateus Alcova:** entendi.

**Marcelo Rodrigues (Marcelinho):** você tem classes que aí vão tendo tipos variados. Então, ah,

**Mateus Alcova:** Uhum.

**Marcelo Rodrigues (Marcelinho):** a partir da hora que você falou que é da dessa classe, você pode ter outros atributos de acordo com a classe. E a classe selada no clock, ela te permite ter um universo fixo e não classe soltas. A diferença da classe selada é que ela é fixa ali dentro. Então, por exemplo, você eh em tempo de compilação, o Cotin pega todas as classes que são herança dela e coloca como se fosse interna, ela cela a classe.

**Mateus Alcova:** M.

**Marcelo Rodrigues (Marcelinho):** Então você não tem assim herança solta, né? Ah, eh, eu tenho uma classe aqui, outra lá, tal, cada uma por si você não tem nem como achar, não.

  
  

### **00:16:55**

  

**Mateus Alcova:** Isso é bacana,

**Marcelo Rodrigues (Marcelinho):** Ele tem um índice ali que você fala assim,

**Mateus Alcova:** hein?

**Marcelo Rodrigues (Marcelinho):** ó, subclasses, ponto subclasses. Se você chamar ponto subclass,

**Mateus Alcova:** Uhum.

**Marcelo Rodrigues (Marcelinho):** você tem uma referência de todos os types, uma lista de types das classes que herdam ela. Com isso, o framerko, ah, eu tenho uma opção como se fosse um enum, entendeu?

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** Tem opção A, B, C,

**Mateus Alcova:** entendi.

**Marcelo Rodrigues (Marcelinho):** D.

**Mateus Alcova:** Nossa, fica mais fácil daí, né? Seguir um padrão.

**Marcelo Rodrigues (Marcelinho):** Isso aí resolve uma porrada de coisa, né? Eh, então, por ele condensar isso daí,

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** né, nas nas subclasses ali, aí você consegue fazer um monte de coisa de de customização. A gente fez isso daí lá no no orquestrador antigo,

**Mateus Alcova:** M.

**Marcelo Rodrigues (Marcelinho):** que é no no LAN Simulation Auto Refim. a gente criou porque assim, a gente ter diferentes eventos de domínio, só que cada evento de domínio pode ter sua propriedade.

  
  

### **00:17:45**

  

**Marcelo Rodrigues (Marcelinho):** A gente tinha um mínimo do evento de domínio, que é, por exemplo, o ID da Lication, né, que inclusive isso aí ainda poderia variar. Então, a gente deixou o nome genérico operation ID porque a gente tava convivendo com legado, né?

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** A gente tinha o desejo de deixar alguma coisa,

**Mateus Alcova:** Ne.

**Marcelo Rodrigues (Marcelinho):** pro tipo, tipo eh, ou aquisition ID ou no application id, mas não dava por causa desse legado aí porque ficava cada prestira um negócio, não é que nem aqui que a gente consegue ter lá idonta a ponta. Então a gente criou essa classe aí para fazer essas variações,

**Mateus Alcova:** Uhum.

**Marcelo Rodrigues (Marcelinho):** principalmente por causa do legado.

**Renan Santos:** Pô, eu vou pular para cá com, aliás, deixa eu ver se ela tá lá, que ela não me mandou mensagem ainda,

**Marcelo Rodrigues (Marcelinho):** Quer ver? Deixa eu ver se eu encontro aqui para

**Renan Santos:** mas eu marquei.

**Marcelo Rodrigues (Marcelinho):** ilustrar.

**Renan Santos:** vocês lá, Marcelin e o Aurélio também. Ó, marquei perguntando se querem uma C, tá? Porque para mim se a trada,

  
  

### **00:18:37**

  

**Marcelo Rodrigues (Marcelinho):** É melhor.

**Renan Santos:** não, a gente não

**Marcelo Rodrigues (Marcelinho):** É melhor na sync. Ó, tá vendo,

**Renan Santos:** resolve.

**Marcelo Rodrigues (Marcelinho):** ó? Esse aqui é um exemplo de sil interface, ó. Interface selada.

**Mateus Alcova:** Aha.

**Marcelo Rodrigues (Marcelinho):** Então você tem um domain event com operation id e o curved aí

**Mateus Alcova:** Угуm.

**Marcelo Rodrigues (Marcelinho):** que uma uma data instant uma uma data ali, né? Eh, aí você tem, por exemplo, ó, um evento, ó, core lead failed. Ele implementa a interface do main event. E aí ele é obrigado a dar os overhide aqui,

**Mateus Alcova:** M.

**Marcelo Rodrigues (Marcelinho):** né? overde dos dois, mas ele também pode adicionar um error message. Tá vendo, ó? Além disso, para você falar que falhou, pera aí, me fala qual foi o erro. Tem uma mensagem adicional da daquela. Então ele segue a interface base, mas ele pede adicionalmente o error messed como obrigatório, tanto que ele não tem um pouco de interrogação aqui.

  
  

### **00:19:32**

  

**Marcelo Rodrigues (Marcelinho):** E aí o que a gente fez aqui também para amenizar um pouquinho esse negócio do operation operation id ficar super genérico, a gente criou um getter aqui existe um ID, ó, que é basicamente operation id mesmo que ele obtém aqui operation id.

**Mateus Alcova:** Pô, legal isso.

**Marcelo Rodrigues (Marcelinho):** E aí fica semântico que, ah, você chegou aqui, então na hora que a gente faz a leitura é ponto acquisition ID. sabe que o ID que tá no operation ID aqui nesse cenário é aquisição ID aqui,

**Mateus Alcova:** Так.

**Marcelo Rodrigues (Marcelinho):** por exemplo, ó, é aquisição ID também. Aqui, ó, já é L application ID, tá vendo? Então, a gente fez essa variação aqui, porque é ruim esse negócio, que operation. Aí a gente consegue ver através dessa desse getter aqui que ajuda,

**Mateus Alcova:** Legal. Muito bacana,

**Marcelo Rodrigues (Marcelinho):** mas você consegue ter variações,

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** ó. Então, algumas coisas vão ser opcionais, outras coisas são obrigatórias, tá vendo?

**Mateus Alcova:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Então você tem que tipagem específica para aquele evento de domínio.

  
  

### **00:20:19**

  

**Marcelo Rodrigues (Marcelinho):** Você tem o o safe, por exemplo, se você publicar um evento de domínio que é bassen autorization approved, é garantido que o emissor não vai conseguir emitir se ele não colocar o campo obrigatório aqui, ó, is preview autorization. Se ele não enviar isso aqui, vai dar pau na compilação dele. Então é garantido que vai enviar. Então na hora que você desceraliza da fila,

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** você já tem a garantia disso daí. Agora, se a gente fizesse aquele payload com tudo n, que é o que a gente faz, né,

**Mateus Alcova:** É, aí fica confuso,

**Marcelo Rodrigues (Marcelinho):** para suprir,

**Mateus Alcova:** sem contexto nenhum, né? Tipo, como eu sei o que eu devo enviar?

**Marcelo Rodrigues (Marcelinho):** é qual propriedade eu recebo que eu posso receber.

**Mateus Alcova:** Faz sentido, Marcelinho. Muito bom mesmo. Sim.

**Marcelo Rodrigues (Marcelinho):** Então você aqui você garante o melhor dos dois mundos de página,

**Mateus Alcova:** Aham. Aham.

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** Muito legal, cara. Muito legal mesmo.

  
  

### **00:21:01**

  

**Marcelo Rodrigues (Marcelinho):** Mas aí essa essa ideia assim da gente aproveitar um pouco mais do da funcionalidade da da linguagem ali, né, para explorar essas coisas,

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** né, essas soluções aí melhores,

**Mateus Alcova:** Faz

**Marcelo Rodrigues (Marcelinho):** deixar mais legível. Gosto bastante de interface,

**Mateus Alcova:** sentido.

**Marcelo Rodrigues (Marcelinho):** dá uma evolução grande ali para aí não a gente usa para coisa básica mesmo que não muda, que nem o step da lápis. Isso daí é sempre a mesma coisa, né? Tipo,

**Mateus Alcova:** É aí.

**Marcelo Rodrigues (Marcelinho):** vai ter os nomes variando, mas para as outras coisas que podem mudar payload, eu costumo usar esse daqui.

**Mateus Alcova:** Top. Beleza.

**Marcelo Rodrigues (Marcelinho):** É, acho que no geral é isso, né?

**Mateus Alcova:** Eh, acho que é isso aí. Você tem mais alguma coisa aí, Marcelinho?

**Marcelo Rodrigues (Marcelinho):** Deixa eu dar uma olhada aqui. Mas eu andei melhorando, fiquei algumas coisas também de melhoria do dos alertas que tá rodando muito alerta ali, né? Aí eu já botei o botezinho lá para funcionar.

  
  

### **00:21:57**

  

**Mateus Alcova:** Hum.

**Marcelo Rodrigues (Marcelinho):** Então ele tá monitorando e tá respondendo lá.

**Mateus Alcova:** Ah, que legal,

**Marcelo Rodrigues (Marcelinho):** Aí a gente vai aprendendo e vai refinando.

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** Eu vou refinando prompt. E aí eu vou de vez em quando aqui, eu tô fazendo, eu rodei lá tipo uns na sexta-feira, né, o dia todo. Aí no final do dia eu falei:"Olha, faço uma revisão tal da atuação e vejo que dá para melhorar". Ele listou uns pontos e aí faz sentido, aplica. Ele foi lá e ajustou o as coisas aqui. Então é a gente de tempo em tempo ir fazendo esse essa revisão,

**Mateus Alcova:** De acordo.

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** Legal.

**Marcelo Rodrigues (Marcelinho):** Essa melhoria. Inclusive, mandei até um PR de melhoria de visibilidade lá de log, porque o log não tava não tava mostrando quando manda para DLQ, ele não mostra o erro, ele não tá colocando o erro.

**Mateus Alcova:** Hum.

**Marcelo Rodrigues (Marcelinho):** Aí,

**Mateus Alcova:** Aí complicado.

**Marcelo Rodrigues (Marcelinho):** putz, como é que eu faço?

  
  

### **00:22:51**

  

**Marcelo Rodrigues (Marcelinho):** Eu tenho que ler a mensagem,

**Mateus Alcova:** Sim.

**Marcelo Rodrigues (Marcelinho):** tenho que ler o que tá lá e cruzar com o log que tá aqui. Aí ele não conseguia pegar.

**Mateus Alcova:** É.

**Marcelo Rodrigues (Marcelinho):** Aí você tinha que ficar, dependendo de uma leitura do de lá da mensagem para saber do que se trata, sabe? Tinha que abrir o a WS para ler a mensagem SQS que foi para DLQ.

**Mateus Alcova:** Caraca. Aí sim.

**Marcelo Rodrigues (Marcelinho):** Aí aqui aí fica ruim,

**Mateus Alcova:** Eh, ah, eu fui lá ver,

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** eu fui até esse nível para ver quando o Renato tinha mandado as lápis que gerou erro para DLQ. Aí eu fui lá fazer a pesquisa para ver se tinha lá alguma mensagem quando eu tava com

**Marcelo Rodrigues (Marcelinho):** É, então é a ideia que muda um pouco.

**Mateus Alcova:** sniper.

**Marcelo Rodrigues (Marcelinho):** Então agora ele a gente pega e faz o log lá, pelo menos em Altect, né, que foi resolvido isso que eu vi que tava o problema,

**Mateus Alcova:** Aham. Legal,

**Marcelo Rodrigues (Marcelinho):** que é quando vem lá um evento de falha lá do do time de Deini,

  
  

### **00:23:44**

  

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** decisindini serve quando ele falha lá dentro fala:

**Mateus Alcova:** Uhum.

**Marcelo Rodrigues (Marcelinho):** "Putz, não dá". Ele lança um um Cafkaa, né? Um evento no Cafka. A gente escuta aqui e a gente grava na mensagem já direto de quarentena.

**Mateus Alcova:** Legal.

**Marcelo Rodrigues (Marcelinho):** Aí essa gravação na mensagem de quarentena não tinha

**Mateus Alcova:** Hum.

**Marcelo Rodrigues (Marcelinho):** detalhes.

**Mateus Alcova:** Pô, legal, cara.

**Marcelo Rodrigues (Marcelinho):** Mas é isso aí.

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** Tô atuando essas coisas aí para eu ir olhando

**Mateus Alcova:** maravilha.

**Marcelo Rodrigues (Marcelinho):** e correndo quando o negócio é para finalizar o o a parte lá do do relatório, né?

**Mateus Alcova:** Sim, tem. A data é quando mesmo?

**Marcelo Rodrigues (Marcelinho):** É, já era para ter sido sexta, né?

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** era 21 ali,

**Mateus Alcova:** tá,

**Marcelo Rodrigues (Marcelinho):** mas eh aí eu tô terminando só os detalhes aqui,

**Mateus Alcova:** entendi.

**Marcelo Rodrigues (Marcelinho):** validando, né, se tem mais algum, mas ele já tá construído, ele tá falhando já, como a gente esperava DDD, né? Eu só vou conferir aqui que eu não tive tempo para ver,

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** mas acho que é isso.

**Mateus Alcova:** Beleza, bora lá. Valeu,

**Marcelo Rodrigues (Marcelinho):** Valeu.

**Mateus Alcova:** mano. Boa semana para nós.

**Marcelo Rodrigues (Marcelinho):** Até mais.

**Mateus Alcova:** Valeu. Até mais.

**Marcelo Rodrigues (Marcelinho):** Може.

**Mateus Alcova:** M.

  
  

### **A transcrição foi encerrada após 00:25:02**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr