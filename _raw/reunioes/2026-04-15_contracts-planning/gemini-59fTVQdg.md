# ð Observações  

 abr. 15, 2026

## \[Contracts\] Planning

convidado [Core Components Contracts](mailto:core-components-contracts@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Contracts\] Planning](https://calendar.google.com/calendar/event?eid=a2NuNnJ1aDczcjhhY2IwZGxrZnZybmZiZnFfMjAyNjA0MTVUMTcwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1F80qe2lA-bkcDBt6Pg-y4bIOd60PoYvFkYq59fTVQdg/edit?usp=drive_web&tab=t.p0x95gzdm6jt) 

  
  

### Resumo

Reunião discutiu problemas contínuos de conectividade com a internet, novas contratações de serviços e melhorias percebidas em aplicativos via discussão sobre a estrutura de código V3.  
  
**Problemas de Conectividade com Internet**  
A equipe ainda enfrentava problemas com a falta de internet, mas o cancelamento do serviço antigo e a contratação de uma nova conexão Vivo de 500 MB estavam em andamento com a instalação prevista para a tarde. Este processo de cancelamento e recontratação foi considerado mais fácil do que tentar a manutenção do serviço existente.  
  
**Ferramentas e Experiência do Usuário**  
Houve frustração com a versão web do Slack devido a problemas de usabilidade, e o compartilhamento de tela do Slack foi preferido em relação ao Meet. O novo serviço de internet oferecia 500 MB por R$ 100, um valor e velocidade superiores à conexão anterior.  
  
**Estrutura de Código para V3**  
A equipe decidiu que a melhor abordagem para a implementação da versão V3 seria criar um único diretório V3 dentro da pasta application para conter os comandos. Essa estrutura facilitará futuras exclusões das classes antigas e a promoção do novo código para os diretórios de nível superior.

  
  

### Próximas etapas

  - \[Maicon Barbosa Fiuza\] Ajustar Slack: Desinstalar ou atualizar aplicativo para resolver problemas de conexão.
  - \[Renata Dias Batista\] Continuar V3: Prosseguir implementação da nova estrutura de código, utilizando um único diretório V3.

  
  

### Detalhes

  - **Problemas de Conectividade com a Internet**: Maicon Barbosa Fiuza relatou que eles ainda estavam enfrentando problemas por não ter internet, mas esperavam uma resolução em breve, pois cancelaram um serviço antigo e pediram um novo em seu próprio nome, com instalação prevista para aquela tarde. Natan Rodrigues De Oliveira e Renata Dias Batista comentaram que o cancelamento e a recontratação pareciam ser um processo mais fácil do que a manutenção do serviço, e Renata Dias Batista também mencionou ter problemas com uma de suas conexões de internet após pausar a outra. Maicon Barbosa Fiuza estava esperando a visita de um técnico entre as 14h00 e as 14h30, indicando que poderia se ausentar brevemente para recebê-lo ([00:00:00](https://docs.google.com/document/d/1F80qe2lA-bkcDBt6Pg-y4bIOd60PoYvFkYq59fTVQdg/edit?ouid=108913238464406425154#heading=h.zgiti6ks5cqt)) ([00:01:36](https://docs.google.com/document/d/1F80qe2lA-bkcDBt6Pg-y4bIOd60PoYvFkYq59fTVQdg/edit?ouid=108913238464406425154#heading=h.1nked55vffwu)).
  - **Melhorias na Conexão e Experiência com Aplicativos**: A nova internet contratada por Maicon Barbosa Fiuza era da Vivo e oferecia 500 MB por R$ 100, um valor e velocidade considerados melhores do que a antiga conexão de 200 MB por R$ 136 ([00:00:58](https://docs.google.com/document/d/1F80qe2lA-bkcDBt6Pg-y4bIOd60PoYvFkYq59fTVQdg/edit?ouid=108913238464406425154#heading=h.o2ng1yz8oqap)). Maicon Barbosa Fiuza expressou frustração com o uso da versão web do Slack, relatando dificuldades para abrir o aplicativo desktop no Linux e observando que a versão web era muito ruim, e mencionaram que o aplicativo Slack poderia ser descontinuado em maio ([00:02:34](https://docs.google.com/document/d/1F80qe2lA-bkcDBt6Pg-y4bIOd60PoYvFkYq59fTVQdg/edit?ouid=108913238464406425154#heading=h.uo9ma4qfbt4h)). Em uma discussão sobre ferramentas, Maicon Barbosa Fiuza indicou preferir o compartilhamento de tela do Slack em relação ao Meet, citando recursos do Slack como a tela grande, a capacidade de desenhar e usar emojis ([00:03:47](https://docs.google.com/document/d/1F80qe2lA-bkcDBt6Pg-y4bIOd60PoYvFkYq59fTVQdg/edit?ouid=108913238464406425154#heading=h.45v4lalct4ju)).
  - **Discussão sobre a Estrutura do Código V3**: Renata Dias Batista compartilhou sua tela para discutir a estrutura do código, especificamente como implementar uma nova versão (V3) dentro da arquitetura existente, perguntando se seria melhor criar uma pasta V3 dentro de cada diretório (como \`commands\` ou \`application\`) ou consolidar tudo em uma única pasta V3 ([00:04:35](https://docs.google.com/document/d/1F80qe2lA-bkcDBt6Pg-y4bIOd60PoYvFkYq59fTVQdg/edit?ouid=108913238464406425154#heading=h.pohyosnucz4h)). Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza concordaram que a abordagem de criar um único diretório V3 dentro da pasta \`application\` para conter os comandos era preferível. Natan Rodrigues De Oliveira argumentou que essa estrutura facilitaria a exclusão futura das classes antigas e a promoção do conteúdo V3 para as pastas de nível superior ([00:06:00](https://docs.google.com/document/d/1F80qe2lA-bkcDBt6Pg-y4bIOd60PoYvFkYq59fTVQdg/edit?ouid=108913238464406425154#heading=h.tgqetcuvkg30)).
  - **Conclusão da Reunião e Próximos Passos**: Renata Dias Batista finalizou a discussão indicando que continuaria a estruturar o código usando a abordagem de diretório V3 único. Os participantes observaram que mais pessoas poderiam não participar da reunião por estarem no formato presencial ou já terem tarefas encaminhadas. A reunião foi encerrada, com o grupo concordando em se comunicar por mensagem caso alguém mais se juntasse ([00:06:55](https://docs.google.com/document/d/1F80qe2lA-bkcDBt6Pg-y4bIOd60PoYvFkYq59fTVQdg/edit?ouid=108913238464406425154#heading=h.1jthoujkerfe)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=mrGRXbhAdNKjTEZq_7j4DxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 15 de abr. de 2026

## \[Contracts\] Planning - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** Eat  
**Natan Rodrigues De Oliveira:** E alô. E  
**Maicon Barbosa Fiuza:** hell. Ah, bichão.  
**Natan Rodrigues De Oliveira:** aí,  
**Maicon Barbosa Fiuza:** Tô ainda sofrendo os males de não ter internet, mas eu acho que isso vai mudar em breve. Cancelei minha internet, tava no nome da minha namorada, eu pedi outra no meu nome. Aí vamos instalar agora à tarde.  
**Natan Rodrigues De Oliveira:** cara, foi mais fácil então cancelar e pedir de novo do que Putz.  
**Maicon Barbosa Fiuza:** Você  
**Natan Rodrigues De Oliveira:** Agora, agora a gente sabe o que o que o cliente da Creditas passa aqui,  
**Maicon Barbosa Fiuza:** conseguir?  
**Natan Rodrigues De Oliveira:** né? A esteira que a gente tem.  
**Maicon Barbosa Fiuza:** É mais fácil pedir um novo com empréstimo paraentar o anti que  
**Natan Rodrigues De Oliveira:** Meu Deus do céu.  
**Maicon Barbosa Fiuza:** depressão.  
**Natan Rodrigues De Oliveira:** Mas aí, você pediu vivo  
**Maicon Barbosa Fiuza:** Eu pedia, mano.  
**Natan Rodrigues De Oliveira:** mesmo?  
**Maicon Barbosa Fiuza:** E assim foi bom, tá? Porque eu tava 4 anos já. A gente tava 4 anos vivo, sei lá,  
   
 

### 00:00:58

   
**Natan Rodrigues De Oliveira:** Hã?  
**Maicon Barbosa Fiuza:** tava R$ 136, mas ainda era 200 MB. Aí eu fui olhar agora 500 m sem conto,  
**Natan Rodrigues De Oliveira:** Aham.  
**Maicon Barbosa Fiuza:** eu falei: "Caraca,  
**Natan Rodrigues De Oliveira:** Não, pode crer,  
**Maicon Barbosa Fiuza:** tava de o\*\*\*\*\*  
**Natan Rodrigues De Oliveira:** velho.  
**Maicon Barbosa Fiuza:** ainda".  
**Natan Rodrigues De Oliveira:** Às vezes é melhor cancelar e voltar de novo, né?  
**Maicon Barbosa Fiuza:** Sei.  
**Natan Rodrigues De Oliveira:** E aí, R?  
**Maicon Barbosa Fiuza:** E aí,  
**Renata Dias Batista:** E aí, gente?  
**Natan Rodrigues De Oliveira:** Bom,  
**Renata Dias Batista:** Tudo joia vocês?  
**Maicon Barbosa Fiuza:** bom?  
**Renata Dias Batista:** Não sei que dia que eu voltei a reunião, que dia?  
**Natan Rodrigues De Oliveira:** certinho.  
**Maicon Barbosa Fiuza:** Certo.  
**Renata Dias Batista:** Aí fui olhar o resumo e tava lá. Eh, Michael enfrenta problemas de internet.  
**Maicon Barbosa Fiuza:** Vi, eu tô desde sábado. Toda reunião que eu entro, eu choro por causa da minha internet.  
**Renata Dias Batista:** Absurdo. Aqui eu eu pago duas.  
   
 

### 00:01:36

   
**Natan Rodrigues De Oliveira:** Угуm.  
**Renata Dias Batista:** Aí foi só eu pausar a outra que ela começou a dar dar pau. Aí eu falei assim: "Agora se espera fia, agora funciona. Eu fico com medo disso, sabe? Não funciona e tal". Mas como ela não tava dando problema, eu falei: "Tá de boa, mas é só,  
**Maicon Barbosa Fiuza:** M.  
**Renata Dias Batista:** sei lá, o Wi-Fi, sabe, que tá dando uns probleminha e tal, mas não durou muito não. Mas foi só eu cancelar. Cancelar não, que eu nem cheguei a cancelar, só pausar outra que começou.  
**Natan Rodrigues De Oliveira:** Meu Deus.  
**Renata Dias Batista:** É muita raiva.  
**Natan Rodrigues De Oliveira:** Meu  
**Maicon Barbosa Fiuza:** Soberana, falou: "Ah, não preciso trabalhar mais não".  
**Natan Rodrigues De Oliveira:** Deus.  
**Renata Dias Batista:** Ah, é tipo isso. Ah, agora eu estou sozinha, só a única. Absurdo.  
**Maicon Barbosa Fiuza:** Ah, eu tô esperando a visita do técnico aqui. Diz a lenda que ele vem entre 2 e 2:30. Aí se ele aparecer talvez eu dê uma sumidinha, mas eu só vou recepcionar ele e já volto.  
   
 

### 00:02:34

   
**Natan Rodrigues De Oliveira:** Não acertou. Ah, então pelo menos resolve hoje, né?  
**Maicon Barbosa Fiuza:** Sim.  
**Natan Rodrigues De Oliveira:** Será que amanhã vai ser a primeira daily que não vai ter lá no nas anotações que Michael não tá com  
**Maicon Barbosa Fiuza:** Eu  
**Natan Rodrigues De Oliveira:** problema na internet?  
**Maicon Barbosa Fiuza:** falar e a registre isso. Michael não está mais com problemas de internet.  
**Natan Rodrigues De Oliveira:** Ah.  
**Maicon Barbosa Fiuza:** Nossa, eu tava, não sei se é minha conexão tá meio ruim, mas eu não tava conseguindo abrir hoje o Slack. pelo, é que eu tenho o Linux aqui, né, pelo muto. Aí eu tô tendo que usar o Slack Web aqui. Aí eu vou ver se eu desinstalo esse esse Slack eu tenho alguma atualização para fazer, mas eu falei, cara, é muito ruim o web. Que pariu,  
**Natan Rodrigues De Oliveira:** Nossa, eu nunca usei web.  
**Maicon Barbosa Fiuza:** não us. Eu acho que eu tem uma mensagem amarela que vai descontinuar em maio já. Acho que por isso que tá ruim assim.  
**Natan Rodrigues De Oliveira:** Ah,  
**Maicon Barbosa Fiuza:** E o grande defensor do Slag qualquer coisa.  
   
 

### 00:03:47

   
**Maicon Barbosa Fiuza:** Tô tendo que criticar ele  
**Natan Rodrigues De Oliveira:** não,  
**Maicon Barbosa Fiuza:** agora.  
**Natan Rodrigues De Oliveira:** tu engraçado que tu sempre criticou, né? Vamos, vamos falar a  
**Maicon Barbosa Fiuza:** Eu meto pau no MIT.  
**Natan Rodrigues De Oliveira:** verdade.  
**Maicon Barbosa Fiuza:** Eu acho a o compartilhamento de tela do Me ridículo fica muito  
**Natan Rodrigues De Oliveira:** É, mas sempre quando a gente precisa fazer alguma coisinha aqui no slack,  
**Maicon Barbosa Fiuza:** pequeno.  
**Natan Rodrigues De Oliveira:** que eu te chamo ali rapidinho, você fala: "Ah, bana no meet melhor, né?"  
**Maicon Barbosa Fiuza:** Ah, sim. Eu queimo minha língua, né? Falo uma coisa, faço outra.  
**Natan Rodrigues De Oliveira:** Mas o MIT é muito ruim mesmo. Não, eu não gosto  
**Maicon Barbosa Fiuza:** Para per assim, eu prefiro muito mais o slack.  
**Natan Rodrigues De Oliveira:** não.  
**Maicon Barbosa Fiuza:** É que aqui eu não sei, eu também nunca parei para configurar, né? Tomar vergonha na minha cara, mas quando eu tava compartilhando pelo Z aqui, minha tela ficava preto, né? Aí eu nunca parei para arrumar isso.  
   
 

### 00:04:35

   
**Maicon Barbosa Fiuza:** Mas poxa, dá para desenhar na tela, a tela fica bem grande, fica cheia assim.  
**Natan Rodrigues De Oliveira:** Pode  
**Maicon Barbosa Fiuza:** P soltar até emoji na tela. O Slack deita  
**Natan Rodrigues De Oliveira:** crer.  
**Maicon Barbosa Fiuza:** demais.  
**Natan Rodrigues De Oliveira:** Eu tô  
**Maicon Barbosa Fiuza:** นะ  
**Renata Dias Batista:** Enquanto pelo menos o Gu não entra,  
**Natan Rodrigues De Oliveira:** em  
**Renata Dias Batista:** deixa eu compartilhar minha tela aqui e a gente conversa sobre a estrutura do do código aqui. Então eu preciso criar um V3. Então, a gente tem aqui application, por exemplo, tem os uma pasta aqui para para comands, outra para envelope bem separadinha e os applications aqui. Aí aqui eu pensei em fazer uma pasta V3 aqui dentro, tá vendo? para ficar eh específico. Então, dentro do commands tem o meu V3 com o meu command, mas aí achei que ia ficar bem bem porque era só para não colocar junto com esses, sabe? Velo lopi. Deixa eu só mostrar aqui. E aí a outra,  
**Maicon Barbosa Fiuza:** É  
**Renata Dias Batista:** o outro caso seria deixar tudo aqui em uma V3 dentro de application.  
   
 

### 00:06:00

   
**Renata Dias Batista:** Vocês acham que fica bom assim? Não fica. Por que que fica melhor? que eu eu não sei, eu ainda achei que tá confuso. Aqui é infraestrutura. Ao invés de colocando, né, 1 V3 em cada um, eu criei tudo aqui no 1 V3, por exemplo.  
**Maicon Barbosa Fiuza:** Угу.  
**Renata Dias Batista:** Acho que no domain também tem V3. Eu separei assim só para ficar mais rápido para eu olhar e tal, mas separadinhos fica melhor, né? Um N1 aqui, V3, sei lá, porque o N1, por exemplo, vai ter nomes iguais e a classe que a maioria vai ter os mesmos nomes,  
**Natan Rodrigues De Oliveira:** Eu  
**Renata Dias Batista:** sabe? Que que vocês acham?  
**Natan Rodrigues De Oliveira:** confesso que eu prefiro a forma como você fez, colocar um um diretório V3 só e aí dentro dele colocar as coisas. Porque pensa assim, quando a gente for, por exemplo, lá bem bem no futuro,  
**Renata Dias Batista:** Igual  
**Natan Rodrigues De Oliveira:** né? Quando a gente for excluir as outras classes que a gente não tá usando, acho que vai ser bem mais fácil.  
   
 

### 00:06:55

   
**Natan Rodrigues De Oliveira:** A gente só exclui aí, tira tudo que tá dentro de V3 e só coloca na pasta acima e aí vai ficar equiparado ali,  
**Renata Dias Batista:** tem o meu gate aqui,  
**Natan Rodrigues De Oliveira:** sabe?  
**Renata Dias Batista:** quando a gente apagar os outros,  
**Maicon Barbosa Fiuza:** Bom,  
**Renata Dias Batista:** eu posso só mover para cá, né? e distribuindo.  
**Natan Rodrigues De Oliveira:** É.  
**Renata Dias Batista:** Hum.  
**Maicon Barbosa Fiuza:** uma  
**Renata Dias Batista:** É.  
**Maicon Barbosa Fiuza:** boa.  
**Renata Dias Batista:** É porque aqui, ó, quando começou o que eu falei assim, nossa, vou ter que ir lá no comand procurar um V3 para depois achar meu  
**Natan Rodrigues De Oliveira:** É, então, nossa, não concordo  
**Maicon Barbosa Fiuza:** É,  
**Renata Dias Batista:** comand.  
**Maicon Barbosa Fiuza:** é bate já PV3 ali.  
**Natan Rodrigues De Oliveira:** contigo.  
**Maicon Barbosa Fiuza:** Vai tá tudo dentro já. Faz  
**Renata Dias Batista:** Uhum. Ah, beleza. Continuar fazendo assim.  
**Maicon Barbosa Fiuza:** sentido.  
**Renata Dias Batista:** Então, era isso de minha parte.  
**Natan Rodrigues De Oliveira:** Não, deixou. É, eu não sei se o pessoal se vai rolar ou  
**Maicon Barbosa Fiuza:** Eh,  
**Natan Rodrigues De Oliveira:** não.  
**Maicon Barbosa Fiuza:** verdade. Pessoal tá no presencial hoje, né? Essa semana.  
**Natan Rodrigues De Oliveira:** É presencial a gente sabe que é complicadinho, né?  
**Renata Dias Batista:** É, e todo mundo já tá também tendo tarefa para fazer, já tá encaminhado, né? Acho que deve ter não.  
**Natan Rodrigues De Oliveira:** Beleza, gente. Vamos então sair aqui e qualquer coisa, se se alguém entrar, manda mensagem pra gente ali.  
**Maicon Barbosa Fiuza:** Perfeito. Che da  
**Natan Rodrigues De Oliveira:** Um cheiro para vocês,  
**Renata Dias Batista:** Sim.  
**Natan Rodrigues De Oliveira:** viu? Boa tarde,  
**Renata Dias Batista:** Boa tarde mais. M.  
   
 

### A transcrição foi encerrada após 00:08:33

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr