# ð Observações  

 4 de fev. de 2026

## Reboot loan-application

Convidados [Henrique Hideki](mailto:henrique.hideki@creditas.com) [Paulo Haddad](mailto:paulo.filho@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ludmila Chagas](mailto:ludmila.chagas@creditas.com) [Mariana Marcela Mercier De Oliveira](mailto:mariana.mercier@creditas.com) [Victor Moura](mailto:jose.moura@creditas.com)

Anexos [Reboot loan-application](https://www.google.com/calendar/event?eid=NzNlaWdyNWdiNmIzOXQydmdpa25ydHZnMW4gcGF1bG8uZmlsaG9AY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.2ycl8pir5ywz) 

  

### Resumo

Paulo Haddad e Ludmila Chagas iniciaram a reunião, aguardando a entrada de Victor Moura para dar andamento ao *reboot* das instâncias primária e réplica do banco de dados, visando padronizar o grupo de parâmetros, com Victor Moura confirmando que o acompanhamento do processo seria suficiente. Após a execução, Victor Moura e Marcelo Rodrigues (Marcelinho) confirmaram que, apesar de um pico de latência e erros no APM, o impacto na aplicação (Benefits PI Row Lace e Data Dog) foi rapidamente normalizado, com Marcelo Rodrigues (Marcelinho) também esclarecendo o funcionamento da réplica. Ludmila Chagas e Paulo Haddad discutiram um *log* na réplica e, seguindo a sugestão de Mariana Marcela Mercier De Oliveira, realizaram um segundo *reboot* para ajustar o parâmetro *Max W senders* e evitar problemas futuros.

### Detalhes

  - **Logística da Reunião e Comunicação** Paulo Haddad e Ludmila Chagas iniciaram a reunião, com Ludmila Chagas mencionando estar olhando o iFood para pedir comida, e eles conversaram sobre o tempo de entrega de 40 minutos ([00:00:00](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.m2cuy96xqkqe)). Paulo Haddad mencionou a necessidade de esperar outras pessoas entrarem na reunião antes de começar o reboot do banco de dados, devido à incerteza sobre se o processo exigiria alguma ação na aplicação por parte dos envolvidos ([00:03:02](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.8xgofov5ogfs)). Eles discutiram sobre o protocolo de comunicação, especificamente sobre o significado da reação de "handshake" do Marcelo a um convite de reunião ([00:04:52](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.6xabocj1tv5q)).
  - **Reboot do Banco de Dados** Ludmila Chagas detalhou o plano de fazer o reboot tanto da instância primária quanto da réplica para padronizar o grupo de parâmetros. Ela explicou que o banco primário tem multi-AZ e o reboot seria rápido (1 a 2 minutos), mas a réplica levaria mais tempo, cerca de 8 minutos ([00:03:54](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.c2unp7ovwnmn)). Ludmila Chagas estava pronta para executar a ação, mas Paulo Haddad queria aguardar a entrada de mais alguém para confirmar os procedimentos necessários ([00:03:02](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.8xgofov5ogfs)).
  - **Expectativas de Impacto e Presença de Outros Participantes** Victor Moura entrou na reunião e relatou que o Renato, da B. de Notícias, havia pedido para ele acompanhar, e que, a princípio, o acompanhamento seria suficiente, sem a necessidade de parar a aplicação ([00:04:52](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.6xabocj1tv5q)). Paulo Haddad forneceu contexto sobre a aplicação ser grande e compartilhada por vários times, o que gerava cautela em relação ao reboot ([00:07:39](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.xdbjsvf6pybn)). Victor Moura mencionou que o horário selecionado para a manutenção (depois das 21h) era de menor movimento, reduzindo o impacto ([00:08:48](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.1lzs9trh8imm)). Paulo Haddad e Ludmila Chagas concordaram que, com a entrada de Victor Moura, o reboot poderia ser realizado ([00:09:55](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.jbl1d0ro9ia2)).
  - **Execução do Reboot e Observação Inicial** Ludmila Chagas procedeu com o reboot da instância principal e, em seguida, da réplica. O reboot da instância principal foi concluído muito rapidamente, em menos de 5 minutos, e a réplica também foi concluída ([00:11:10](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.h439oisnbq1p)). Victor Moura confirmou que a aplicação teve um pico de erro e disparou alguns alertas no APM (Benefits PI Row Lace) no momento do reboot, mas que os erros logo diminuíram. Marcelo Rodrigues (Marcelinho) também entrou na reunião e confirmou que o painel do Data Dog estava normal e que um *get* direto na aplicação estava OK ([00:18:40](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.x3kgx7rtwhhw)).
  - **Discussão sobre o Log e Configuração da Réplica** Ludmila Chagas e Paulo Haddad discutiram um *log* que apareceu na réplica, levantando preocupações sobre se a alteração do parâmetro *logical replication* de zero para um seria problemática, dado que a réplica é somente leitura ([00:13:23](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.6xjqzfef2232)) ([00:17:33](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.18fcbx96gmb)). Ludmila Chagas afirmou que o grupo de parâmetros estava correto e o parâmetro *logical replication* estava como "um", e que o *log* poderia estar relacionado ao *debiso* não poder ser conectado na réplica, pois ela não faz replicação lógica ([00:14:27](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.ypf31grssy7p)). Marcelo Rodrigues (Marcelinho) esclareceu que a réplica apenas alimenta o Redis, confirmando que o impacto para a aplicação é bem tranquilo ([00:23:20](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.k954sb8rjn8f)).
  - **Ajuste Adicional de Parâmetros e Segundo Reboot** Mariana Marcela Mercier De Oliveira comentou sobre o parâmetro *Max W senders*, notando que a AWS estava fazendo modificações automáticas, e sugeriu que Ludmila Chagas ajustasse manualmente esse valor para evitar problemas, como um possível *failover* no meio do dia, o que exigiria outro reboot ([00:18:40](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.x3kgx7rtwhhw)) ([00:23:20](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.k954sb8rjn8f)). Ludmila Chagas concordou em aproveitar a janela de manutenção e realizar o segundo reboot ([00:23:20](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.k954sb8rjn8f)) ([00:25:57](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.hs2fe0q94ica)).
  - **Análise de Impacto na Aplicação e Experiência do Usuário** Victor Moura compartilhou a visualização do APM, mostrando um pico de latência no serviço do consignado do trabalhador durante o reboot, que rapidamente foi normalizado ([00:20:30](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.dz7zy7qu02z5)). Marcelo Rodrigues (Marcelinho) detalhou que o acesso ao banco é centralizado pela API, e o aumento de latência foi notado no P95, mas que o sistema já havia voltado ao normal ([00:21:27](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.qilcsz51q3gi)). Victor Moura explicou que o impacto para o usuário de front-end, no caso de erro, era uma tela genérica com a opção de tentar novamente ([00:28:12](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.p6xra2i8m7to)).
  - **Conclusão da Manutenção** Ludmila Chagas confirmou que o segundo reboot para ajustar o parâmetro *Max W senders* também foi concluído rapidamente ([00:29:06](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.3f0l1tfm5v5q)). Eles confirmaram que o *log* que causou preocupação não alterou o grupo de parâmetros principal, mas sim um ajuste interno da AWS ([00:30:08](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.3mgua05ck6wu)). Paulo Haddad planeja informar a equipe responsável por criar a conexão com o banco para que testem novamente amanhã. Os participantes concluíram que a aplicação estava normal e que o processo foi finalizado ([00:31:12](https://docs.google.com/document/d/1EJ_bDQblcl9xroE3PF_4TDYRCuiUb6mR9DbvzyMdbso/edit?ouid=108913238464406425154#heading=h.ck73anyhn3f1)).

### Próximas etapas sugeridas

  - Victor Moura irá confirmar com o time se há alguma coisa relacionada à data prév, que tem um horário que eles não permitem fazer consulta.
  - Ludmila Chagas irá ajustar o parâmetro Max W senders com o valor setado pela AWS manualmente, para evitar que alterações ou reboots causem modificações que possam derrubar o ambiente.
  - Paulo Haddad irá avisar o time de conexão do banco (provavelmente Cátia e Lucício) para testarem novamente no dia seguinte.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=2sBbMxYIsMhSH2NydgqUDxITOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 4 de fev. de 2026

## Reboot loan-application - Transcrição

### 00:00:00

   
**Paulo Haddad:** A nota tá aí, né? A nota tá aqui. Isso aí eu vou atrás de deixar. Beijo. Oi, Lud.  
**Ludmila Chagas:** Boa noite.  
**Paulo Haddad:** Boa noite.  
**Ludmila Chagas:** Tudo bem?  
**Paulo Haddad:** Tudo bem? Já juntou?  
**Ludmila Chagas:** Não, tô com fome.  
**Paulo Haddad:** Eu?  
**Ludmila Chagas:** Tô olhando o iFood aqui  
**Paulo Haddad:** Ah,  
**Ludmila Chagas:** agora.  
**Paulo Haddad:** boa. Eu tô eu tô comendo aqui, então fica à vontade também para comer, porque,  
**Ludmila Chagas:** O meu vai demorar, infelizmente.  
**Paulo Haddad:** hum, demora uma hora mais ou menos, né?  
**Ludmila Chagas:** Eu vou ver aqui. 40 minutos, né? Não tá tão ruim não.  
**Paulo Haddad:** Onde é que você mora mesmo?  
**Ludmila Chagas:** Interior de São Paulo. Cidade chama Jacareí.  
**Paulo Haddad:** Ah, já queria ir.  
**Ludmila Chagas:** Você sabe qual que  
**Paulo Haddad:** Eu conheço,  
**Ludmila Chagas:** é  
**Paulo Haddad:** nunca fui, mas eu eu sei que tinha alguém que eu que eu conhecia que morava em Jacar.  
**Ludmila Chagas:** o Thago? Mar Jacar.  
**Paulo Haddad:** Thiago.  
**Ludmila Chagas:** É o Thago.  
**Paulo Haddad:** Ô, Thiago. Thiago.  
   
 

### 00:03:02

   
**Ludmila Chagas:** Thago de D.  
**Paulo Haddad:** Caramba,  
**Ludmila Chagas:** Sim,  
**Paulo Haddad:** eu achei que ele morava em em São  
**Ludmila Chagas:** é ele dá carona.  
**Paulo Haddad:** José.  
**Ludmila Chagas:** Não, ele mora de Jacarí, mas jacaré do lado de São José, né?  
**Paulo Haddad:** Ah, então tá.  
**Ludmila Chagas:** É tipo 15 minutos,  
**Paulo Haddad:** Hum. Então tá bom.  
**Ludmila Chagas:** um coladinho no outro.  
**Paulo Haddad:** Hum. Então, uma coisa que eu acabei de me dar conta aqui, espero que alguém entre, né? Porque vai ter que parar serviço, geralmente. Como é que é?  
**Ludmila Chagas:** Não. Ah,  
**Paulo Haddad:** É só rebutar assim.  
**Ludmila Chagas:** não sei da parte deles se o reboot do banco vai precisar que eles executem alguma ação na  
**Paulo Haddad:** É isso.  
**Ludmila Chagas:** aplicação. Daqui da nossa parte é só rebootar o banco.  
**Paulo Haddad:** Uhum.  
**Ludmila Chagas:** Pode fazer já.  
**Paulo Haddad:** Eh,  
**Ludmila Chagas:** Será?  
**Paulo Haddad:** não sei. Eu vou esperar mais alguém pelo menos para perguntar,  
**Ludmila Chagas:** Tá.  
**Paulo Haddad:** né? Porque ninguém deixou claro isso  
**Ludmila Chagas:** É. Tem outra coisa também que eu não tinha visto, a instância principal,  
   
 

### 00:03:54

   
**Paulo Haddad:** também.  
**Ludmila Chagas:** né, eh, o primário, banco primário, ele tem multiaz, então ele rebuta rapidinho. A réplica não. Aí eu pensei da gente rebutar os dois para deixar os dois com o mesmo grupo de parâmetros para ficar padronizado.  
**Paulo Haddad:** Угуm. Угу.  
**Ludmila Chagas:** Eh, só que a réplica vai demorar um pouquinho mais, mas sim, nada muito também. Acho que leva uns 8 minutos.  
**Paulo Haddad:** Ah,  
**Ludmila Chagas:** A instância principal é 1 a 2 minutos.  
**Paulo Haddad:** tá. Uhum. Ô, eu lembro que o Henrique ele comentou que eles usam a réplica para testar ítes e fazer umas coisas lá. E eu acho que é só somente e ela é só leitura,  
**Ludmila Chagas:** Ah,  
**Paulo Haddad:** né?  
**Ludmila Chagas:** é só leitura,  
**Paulo Haddad:** Ah,  
**Ludmila Chagas:** né?  
**Paulo Haddad:** então acho que não vai dar vai dar bom. Não, digo, vai não vai dar problema. Vai dar bom.  
**Ludmila Chagas:** Tranquilo. Então,  
**Paulo Haddad:** Mas eu vou, eu queria esperar mais alguém para ter certeza,  
**Ludmila Chagas:** é,  
**Paulo Haddad:** né?  
**Ludmila Chagas:** eu pensei que ia entrar também, Mais  
   
 

### 00:04:52

   
**Paulo Haddad:** Uhum.  
**Ludmila Chagas:** alguém?  
**Paulo Haddad:** Vamos ver quem que deu OK aqui. Henrique Marcelo. Ah, o Marcelo deu duas. Talvez o Marcelo entre. O Henrique deu, Marcelo reagiu duas vezes. Sei só esse, eu não sei como é que é o o protocolo de como é que é protocolo social de mensageria de 2026. Se você reage,  
**Ludmila Chagas:** Hum.  
**Paulo Haddad:** você quer dizer com handshake, quer dizer que você se compromete a aparecer?  
**Ludmila Chagas:** Deixa eu ver aqui. É, não sei. Acho que não. Se ele não tá aqui. Acho que não. Olha aqui como que você achou aquele print lá que mostrou o erro. Ah, entrou.  
**Victor Moura:** Opa,  
**Ludmila Chagas:** Boa  
**Victor Moura:** pessoal, boa noite.  
**Paulo Haddad:** Oi,  
**Ludmila Chagas:** live.  
**Paulo Haddad:** boa noite.  
**Victor Moura:** Prazer.  
**Paulo Haddad:** Tudo bem?  
**Victor Moura:** Tudo é justo,  
**Paulo Haddad:** Quem que te mandou aqui? Alguém te mandou?  
**Victor Moura:** justo. Foi o Renato aqui da B de  
**Paulo Haddad:** Ah, tá. Ah, beleza.  
**Victor Moura:** notícias.  
**Paulo Haddad:** É, a gente tava esperando alguém antes de começar porque a gente ficou na dúvida se precisava parar a aplicação, alguma  
   
 

### 00:06:17

   
**Victor Moura:** Uhum. A princípio aqui a gente,  
**Paulo Haddad:** coisa.  
**Victor Moura:** ele só pediu para acompanhar mesmo. Eu vi lá que você colocou a trado, né?  
**Paulo Haddad:** Угу.  
**Victor Moura:** Mas acredito que por aqui tá tá OK, mas acompanhar mesmo.  
**Paulo Haddad:** Uhum.  
**Ludmila Chagas:** Tranquilo. Posso fazer aqui então?  
**Paulo Haddad:** Então  
**Victor Moura:** Vai entrar mais alguém?  
**Ludmila Chagas:** Não sei, a gente não sabe.  
**Paulo Haddad:** não sabemos. A gente tava perguntando isso mesmo.  
**Ludmila Chagas:** M.  
**Victor Moura:** Угуm.  
**Paulo Haddad:** Agora na mensagem que a gente mandou ali no canal de upgrade DBLP ali, eu mandei a mensagem falando que eu tinha criado um invite, né? Eu imaginei que a Lud tivesse mais ocupada. Aí eu marquei, aí eu falei, eh, então, Renato, Marcelo, Henrique, Aurélio, coloquei vocês como opcional, mas caso alguém, né, apareça, mas tipo, se quiser colocar mais alguém no convite, é só avisar. Aí o Marcelinho, ele deu um marca de verificação branca e um handshake. Aí eu fiquei me perguntei, será que um handshake quer dizer, beleza, eu vou aparecer, é tipo compromisso firmado ou se é só tipo outra coisa, tipo um obrigado,  
   
 

### 00:07:39

   
**Victor Moura:** Boa pergunta.  
**Paulo Haddad:** não sei.  
**Victor Moura:** Boa.  
**Paulo Haddad:** Então assim, e eu sei que que eu entendi do Henrique ontem, eu tava lá no escritório,  
**Ludmila Chagas:** M.  
**Paulo Haddad:** eu conversei um pouco com ele,  
**Victor Moura:** Uhum.  
**Paulo Haddad:** essa aplicação é meio grande,  
**Victor Moura:** M.  
**Paulo Haddad:** né? Tipo, vários times compartilham dela, né?  
**Victor Moura:** É de  
**Paulo Haddad:** Então, eh, aí eu não,  
**Victor Moura:** fato.  
**Paulo Haddad:** eu, e eu bom, eu percebi que rolou um, tava rolando um, o pessoal tava querendo evitar de reis rebutar, que eu até compreendi, aí veio o Arurell e falou:  
**Victor Moura:** Uhum.  
**Paulo Haddad:** "Não adianta, tem que a gente vai ser mais fácil rebutar do que fazer o outro jeito". E então assim, aí eu não sei até que ponto o que que esse essa aplicação tem que impactar assim.  
**Victor Moura:** Entendi.  
**Paulo Haddad:** E eu tô perguntando porque eh faz muito tempo que eu deixei de ser deve no sentido literal da palavra, né? Engenheiro de software. Tô mais o lado de dados já faz um tempo,  
**Victor Moura:** Aham.  
**Paulo Haddad:** então eu não sei que tipo de coisa que pode acontecer ali, sabe? Então, eh, já que você falou que é acha que não tem problema, eu acredito assim, tipo,  
   
 

### 00:08:48

   
**Victor Moura:** Uhum.  
**Paulo Haddad:** deve ser não deve causar tanto impacto.  
**Victor Moura:** É, até porque assim, pelo menos o Renato, ele não deixou alguma observação para mim assim: "Ah, Vitor, observa essa parte da etapa aqui da da esteira do consigna do trabalhador que pode ter mais problema referente a a essa essa manutenção, né, que o pessoal lá vai fazer em low application." Então assim, eu acredito que até mesmo o horário, né, que foi selecionado, é o horário que tem menos,  
**Paulo Haddad:** Hum. É verdade.  
**Victor Moura:** origina menos, né, por conta desse horário, 9 da  
**Paulo Haddad:** Hum. O Henrique comentou que tem uma boa parte da do uso dessa desse banco.  
**Victor Moura:** noite.  
**Paulo Haddad:** Tem a ver por de por conta de lojas que as lojas parece que tem sistemas que pessoas de lojas de de não sei que lojas, mas deve ser tipo parceiro que acessa o nosso site e usa ele para para originar as  
**Victor Moura:** Aham.  
**Paulo Haddad:** co os empréstimos. Então, foi isso que eu imaginei. Eh, ah, tá. Então,  
**Victor Moura:** Entendi.  
**Paulo Haddad:** eh, eu entendi que depois das 8, 9 horas era mais tranquilo porque a loja já teria fechado.  
**Victor Moura:** Uhum.  
**Paulo Haddad:** Então,  
**Victor Moura:** Acho que tem alguma coisa relacionada a isso também em relação à data prév,  
   
 

### 00:09:55

   
**Paulo Haddad:** beleza.  
**Victor Moura:** que tem um horário que eles não permitem fazer consulta, alguma coisa desse desse tipo,  
**Paulo Haddad:** Ah,  
**Victor Moura:** mas eu depois eu posso confirmar aqui com o time só para fazer esse  
**Paulo Haddad:** ah, isso é interessante mesmo.  
**Victor Moura:** check.  
**Paulo Haddad:** Beleza. Ah, então assim, Lud, manda bala, mano. Senta o dedo  
**Victor Moura:** Vai na fé, vai na fé, vai dar certo.  
**Paulo Haddad:** aí.  
**Mariana Marcela Mercier De Oliveira:** Entrei caladinho aqui. Boa noite, viu,  
**Ludmila Chagas:** Boa noite,  
**Mariana Marcela Mercier De Oliveira:** pessoal?  
**Ludmila Chagas:** Mari.  
**Victor Moura:** เอ  
**Paulo Haddad:** Oi,  
**Ludmila Chagas:** Vou entrar aqui na na console,  
**Paulo Haddad:** e Uhum.  
**Ludmila Chagas:** já aviso na hora que for executar, tá? Yeah.  
**Paulo Haddad:** Uhum. É, eu tô entrando também. Eh, então eu eu que apesar do bispo ter falado assim, não entra, né? Tipo, porque essas coisas não tem muito a ver com a gente, eu fiquei preocupado porque o Toca tava tá de férias. Eu não sei até que ponto vocês têm todos os acessos, então eu queria estar aqui junto para pelo menos tentar ser uma um escape caso acontecesse alguma coisa, sabe?  
**Ludmila Chagas:** Ah, é bom sim, mas eu acho que a gente tem a mesma o mesmo que o dele na WS,  
   
 

### 00:11:10

   
**Paulo Haddad:** Ah,  
**Ludmila Chagas:** viu?  
**Paulo Haddad:** então tá bom. Se é assim, eu tô tranquilo.  
**Ludmila Chagas:** Eu  
**Paulo Haddad:** Aqui era mesmo. É lic deve est mais pra frente. Lan simulation. Ah, eu não sei também se tinha se vocês costumam fazer backup ou coisa assim. Aí eu todo fim  
**Ludmila Chagas:** acho que é feito um backup de forma automática com uma periodicidade.  
**Paulo Haddad:** de semana Ne.  
**Ludmila Chagas:** É. Aí hoje já teve um já. Eu vou colocar a réplica também, tá?  
**Paulo Haddad:** Ah, tá bom.  
**Ludmila Chagas:** Já foi a instância principal, tá? Agora tá a sua  
**Paulo Haddad:** Nossa,  
**Ludmila Chagas:** réplica.  
**Paulo Haddad:** é assim, injeçãozinha da da vacina que não dói.  
**Ludmila Chagas:** Muito rápido,  
**Paulo Haddad:** Muito  
**Ludmila Chagas:** né?  
**Paulo Haddad:** rápido.  
**Victor Moura:** Não deu nem tempo de o erro aparecer.  
**Ludmila Chagas:** Me  
**Paulo Haddad:** Eu nem vi aqui.  
**Ludmila Chagas:** preocupar.  
**Paulo Haddad:** Não consegui nem Eu achei que ia piscar algumas coisas assim, nem aconteceu  
**Ludmila Chagas:** Nem trocou a letrinha,  
**Paulo Haddad:** nada.  
**Victor Moura:** Ah,  
**Ludmila Chagas:** né? Pro reboot. Já ficou available e available de novo.  
   
 

### 00:13:23

   
**Ludmila Chagas:** Não dou nem agora tá só  
**Victor Moura:** foi bem menos que 5 minutos,  
**Ludmila Chagas:** a Não,  
**Victor Moura:** então.  
**Ludmila Chagas:** eu falei é coisa de um,  
**Victor Moura:** Угу.  
**Ludmila Chagas:** 2 minutos. Acho que ele mandou 5 minutos no aviso caso acontecesse alguma coisinha, né, que demorasse mais. Ô Paulo,  
**Mariana Marcela Mercier De Oliveira:** No.  
**Paulo Haddad:** Humum.  
**Ludmila Chagas:** você vai testar a questão do conector? Já pode testar agora se  
**Paulo Haddad:** Hum. Eu tava pensando nisso,  
**Ludmila Chagas:** quiser.  
**Paulo Haddad:** mas aí eu resolvi eh não testar porque eu posso entrar numa num buraco de coelho que é melhor resolver tudo amanhã, sabe?  
**Ludmila Chagas:** Tá, a réplica foi também.  
**Paulo Haddad:** Hum.  
**Ludmila Chagas:** Deixa eu confirmar agora se tá certinho os  
**Paulo Haddad:** Eh,  
**Ludmila Chagas:** parâmetros  
**Paulo Haddad:** eu tô vendo um log aqui. Calma aí.  
**Ludmila Chagas:** na réplica.  
**Paulo Haddad:** É na  
**Ludmila Chagas:** É, eu eu vi esse log daí eu já conferi 55 vezes os parâmetros,  
**Paulo Haddad:** réplica.  
**Ludmila Chagas:** mas ele não mudou o parâmetro tá comum. Eu não sei que dá esse log aí.  
**Paulo Haddad:** É que eu acho que não, ele como um teoricamente tá certo, mas como ele também é réplica, ele tem que tá ligado, então acho que tá tudo bem também,  
   
 

### 00:14:27

   
**Ludmila Chagas:** É, tá, não,  
**Paulo Haddad:** né?  
**Ludmila Chagas:** o grupo de parâmetro tá certo.  
**Victor Moura:** M.  
**Ludmila Chagas:** O parâmetro tá com o valor que a gente precisa. Eh, que como eu tinha explicado, eu acho que esse log tem a ver com a questão do debiso não poder ser conectado na réplica,  
**Paulo Haddad:** Угуm.  
**Ludmila Chagas:** porque a réplica não faz a replicação lógica, né?  
**Paulo Haddad:** Угуm.  
**Ludmila Chagas:** Ela não tem esses arquivos para passar pro debismo.  
**Paulo Haddad:** Угуm.  
**Ludmila Chagas:** É só réplica mesmo. Read only. Mas mesmo com esse esse log aí, eu já olhei aqui o grupo de parâmetros de novo e tá o logical application como um. Então é para funcionar  
**Paulo Haddad:** Ah, tá. É, eu acho que assim,  
**Ludmila Chagas:** sim.  
**Paulo Haddad:** a a réplica também não ia fazer muita diferença ter essa esse parâmetro  
**Ludmila Chagas:** É,  
**Paulo Haddad:** ligado.  
**Ludmila Chagas:** é que o log fala que mudou o parâmetro de um para zero e eles usam o mesmo grupo de  
**Paulo Haddad:** Uhum.  
**Ludmila Chagas:** parâmetros. Daí eu fiquei com medo, né? Tipo, nossa, será que ele vai estar mexendo no grupo que o principal também tá usando?  
   
 

### 00:15:23

   
**Ludmila Chagas:** Mas não alterou não. Ó,  
**Paulo Haddad:** Угуm.  
**Ludmila Chagas:** vou mostrar a tela para vocês aí. Eh, tá aqui, ó, o log,  
**Paulo Haddad:** Isso.  
**Ludmila Chagas:** né? esse log aqui e eu troquei,  
**Paulo Haddad:** Uhum.  
**Ludmila Chagas:** na verdade, o grupo de parâmetros à tarde, que ele fica pending reboot, daí não importa se trocasse à tarde de manhã,  
**Paulo Haddad:** Угуm.  
**Ludmila Chagas:** só ia funcionar depois que a gente fizesse o reboot, né? Aí já tinha escrito esse log, eu fui lá conferi o grupo de parâmetros, escreveu aqui de novo agora. Eh, aí aqui, ó, vou até atualizar mais uma vez. Esse é o grupo de parâmetros que o ambos os bancos estão usando, o primário e a réplica. Ó, vou mostrar aqui. Aqui, ó, da réplica e do primário  
**Paulo Haddad:** Ah, entendi. Então é tipo,  
**Ludmila Chagas:** também.  
**Paulo Haddad:** você mexe uma configuração que é compartilhada entre as duas instâncias.  
**Ludmila Chagas:** Isso.  
**Paulo Haddad:** Ah,  
**Ludmila Chagas:** Porque pelo que eu vi nos outros,  
**Paulo Haddad:** entendi.  
**Ludmila Chagas:** eh, todo mundo deixa assim, né?  
   
 

### 00:16:27

   
**Ludmila Chagas:** A réplica eu uso o mesmo do primário. Acho que fica melhor dessa forma.  
**Paulo Haddad:** Tá, tá.  
**Ludmila Chagas:** Eh, se for alterar, sei lá, parâmetro de performance, daí já reflete nos dois,  
**Paulo Haddad:** Угуm.  
**Ludmila Chagas:** sabe? Aí aqui eu acabei de atualizar, né? Mas vou atualizar mais uma vez. Aqui o parâmetro lógica aí, ele tá continua como um, então tá  
**Paulo Haddad:** Tá.  
**Ludmila Chagas:** certinho.  
**Paulo Haddad:** Eh. Ah, então ele já era um e ele se manteve em um.  
**Ludmila Chagas:** Não, ele era zero. Porque como que é? Antes o os bancos tavam usando um grupo de parâmetros de o grupo defult a gente não pode alterar o parâmetro dentro dele. Aí eu criei um grupo de parâmetros customizado,  
**Paulo Haddad:** Hm.  
**Ludmila Chagas:** eh, nomei ele dessa forma aqui e troquei o valor aqui dentro. Aí eu atribuí esse grupo de parâmetros para as duas instâncias.  
**Paulo Haddad:** Deixa eu ver uma coisa. Eh, réplica easy. Você e esse esse parâmetro de logical replication não tem problema quando é uma instância réplica, né?  
   
 

### 00:17:33

   
**Ludmila Chagas:** Não, não, que eu já vi antes de fazer essa alteração de grupo de parâmetro na réplica também, eu fui olhar outros bancos que a gente tem em gestão no RShift e também tava dividindo o mesmo grupo de  
**Paulo Haddad:** Hum.  
**Ludmila Chagas:** parâmetros com esse logica replication ativo.  
**Paulo Haddad:** Ah,  
**Ludmila Chagas:** Então,  
**Paulo Haddad:** tá.  
**Ludmila Chagas:** acredito que vai dar tudo certo aí.  
**Paulo Haddad:** É que é. Tá. Não, acho que vai tá tudo certo. É que eu achei estranho esse log, só eu me preocupei um  
**Ludmila Chagas:** É, não, também me preocupei.  
**Paulo Haddad:** pouco.  
**Ludmila Chagas:** Só que, né, tá escrito que alterou de um a zero, mas não alterou, né?  
**Paulo Haddad:** Uhum.  
**Ludmila Chagas:** Aqui tá um. E aí também paraa instância principal não tem esse log, tem um outro aqui de eh eu acredito que esse aqui é mais performance, não é,  
**Paulo Haddad:** Угуm.  
**Ludmila Chagas:** Mari? Max W sender é performance da reputação, mas na para a principal nem tem essa questão. Então assim, tá fora de chance da principal não estar com o parâmetro e o debision só  
**Paulo Haddad:** Uhum. Uhum.  
**Ludmila Chagas:** funciona considerando a instância principal primária.  
   
 

### 00:18:40

   
**Paulo Haddad:** Ah, tá. E Vittor, você você consegue ver se a aplicação tá tomando algum erro? Se ela tá OK? Tem um painel que vocês conseguem  
**Victor Moura:** Então é isso aqui. Eu tô vendo a PM, né,  
**Paulo Haddad:** ver?  
**Victor Moura:** do Benefits PI Row Lace, que é a API que a gente cuida do da esteira do consignado trabalhador.  
**Paulo Haddad:** Uhum.  
**Victor Moura:** E na hora que a Ludmila rodou, né, que ela comentou, aí teve o pico aqui de erro, disparou alguns alertas, mas já desceu. Eu posso até compartilhar com você só título de curiosidade,  
**Paulo Haddad:** Uhum. Oi, Marcelo.  
**Victor Moura:** ó.  
**Paulo Haddad:** Boa  
**Marcelo Rodrigues (Marcelinho):** Boa noite, pessoal. Tudo bem?  
**Mariana Marcela Mercier De Oliveira:** Boa noite,  
**Paulo Haddad:** noite.  
**Marcelo Rodrigues (Marcelinho):** Então, olhei o painel aqui do Data Dog, tá tudo normal, realmente e eu tô fazendo get direto na aplicação e tá OK  
**Paulo Haddad:** Tá.  
**Marcelo Rodrigues (Marcelinho):** também.  
**Mariana Marcela Mercier De Oliveira:** Beleza. Ô Lud,  
**Paulo Haddad:** É.  
**Mariana Marcela Mercier De Oliveira:** só um comentário sobre aquele parâmetro lá do Max W senders que a WS tá fazendo  
**Victor Moura:** Show.  
**Mariana Marcela Mercier De Oliveira:** essa modificação automaticamente, né?  
   
 

### 00:19:40

   
**Ludmila Chagas:** Ah,  
**Mariana Marcela Mercier De Oliveira:** Ela mesmo tá fazendo.  
**Ludmila Chagas:** tá.  
**Paulo Haddad:** Ah, tipo  
**Mariana Marcela Mercier De Oliveira:** Então a gente tem isso,  
**Ludmila Chagas:** Não foi.  
**Mariana Marcela Mercier De Oliveira:** mas a gente tem que entrar lá no parâmetro e ajustar isso na mão,  
**Ludmila Chagas:** É.  
**Paulo Haddad:** scaling.  
**Mariana Marcela Mercier De Oliveira:** porque qualquer alteração que for feita ou toda vez que a instância rebutar, ela vai ficar fazendo isso e pode ser que ela derrube o ambiente em algum momento. Eu já peguei caso assim.  
**Paulo Haddad:** Hum.  
**Mariana Marcela Mercier De Oliveira:** Então eh ajusta direitinho com o valor que ela setou lá dentro do parâmetro. M.  
**Ludmila Chagas:** Ah, beleza.  
**Paulo Haddad:** Tá. Eh, só dando um contexto.  
**Victor Moura:** para vocês para falar,  
**Paulo Haddad:** É isso aí. Boa. Não, pode falar, fica à vontade.  
**Victor Moura:** tá?  
**Paulo Haddad:** Eu é que eu acho que é melhor você do que a gente,  
**Victor Moura:** Tranquilo.  
**Paulo Haddad:** porque do lado da aplicação eu acho que a gente não tem tanta confiança assim. Vocês podem falar  
**Victor Moura:** Aham. Não, de boa. Aqui basicamente o que eu tô visualizando eh,  
**Paulo Haddad:** melhor.  
**Victor Moura:** como eu comentei, né, o APM do desse serviço aqui que é referente ao jornada do consignado do trabalhador.  
   
 

### 00:20:30

   
**Victor Moura:** Aí quando a Lud rodou, deu o pico aqui de fato, né? Eu presumo que seja justamente sobre os fluxos que a gente consulta a LAN Application  
**Paulo Haddad:** Да.  
**Victor Moura:** em algum momento, que a gente a cada etapa que o cliente ele vai passando, né, tem documentoscopia, biometria, endereço, enfim, a gente chama Luan Application para poder salvar o step que o cliente tá, né?  
**Paulo Haddad:** Угу.  
**Victor Moura:** E aí, como ele ficou fora nesse momento, eu acredito que foi justamente nesse pico, mas vocês podem ver que foi bem rápido, inclusive teve o pico,  
**Paulo Haddad:** Угуm.  
**Victor Moura:** mas já zerou, sabe? Aqui eu tô com filtro de uma hora. Antes tava OK,  
**Marcelo Rodrigues (Marcelinho):** Foi 2111,  
**Victor Moura:** né? Um erro,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Victor Moura:** outro erro.  
**Marcelo Rodrigues (Marcelinho):** Foi 2111,  
**Victor Moura:** Oi.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Victor Moura:** Isso. 21 e é 21 e 11 nessa faixa.  
**Paulo Haddad:** Угуm.  
**Victor Moura:** Mas aqui eu tô na visualização dos consumidores, né, que seria as classes que ouvem, fila SQS, Cafka,  
**Paulo Haddad:** Угуm.  
**Victor Moura:** enfim. E tem também a visualização do servidor dos requests,  
   
 

### 00:21:27

   
**Marcelo Rodrigues (Marcelinho):** Oi.  
**Paulo Haddad:** Угуm.  
**Victor Moura:** que também teve a mesma o mesmo cenário, mas já zerou já.  
**Marcelo Rodrigues (Marcelinho):** Uhum. É, houve um aumento de latência geral mesmo na resposta aqui,  
**Victor Moura:** aber aber  
**Marcelo Rodrigues (Marcelinho):** olhando dentro de application, mas voltou já.  
**Paulo Haddad:** Ah,  
**Marcelo Rodrigues (Marcelinho):** Tá  
**Paulo Haddad:** legal. E e Marcelo,  
**Marcelo Rodrigues (Marcelinho):** tranquilo,  
**Victor Moura:** Uhum.  
**Paulo Haddad:** você tem contexto de eh assim, quando eu conversei ontem com o Henrique, ele falou que mais de um time usa esse banco.  
**Marcelo Rodrigues (Marcelinho):** isso.  
**Paulo Haddad:** Eh,  
**Victor Moura:** Eh,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Paulo Haddad:** e dentre essas outras aplicações também tá tudo tá tudo OK. É que eu acho que essa aqui que o Víor mostrou foi uma,  
**Marcelo Rodrigues (Marcelinho):** Isso. Isso.  
**Paulo Haddad:** né?  
**Marcelo Rodrigues (Marcelinho):** Exato. A, na verdade é assim, o acesso é sempre pela por essa IPI, não tem acesso direto ao banco de dados,  
**Paulo Haddad:** Hum.  
**Marcelo Rodrigues (Marcelinho):** então só passa por essa IPI. E o monitoramento direto da IPI é esse aqui, ó.  
   
 

### 00:22:13

   
**Marcelo Rodrigues (Marcelinho):** Uma visão mais consolidada, é esse sistema L application que acessa, né? Ó, esse sistema L application é aqui tem os end points que todos os sistemas consomem. Então teve realmente um o um aumento bem grande aqui,  
**Paulo Haddad:** Tá.  
**Marcelo Rodrigues (Marcelinho):** ó, de de latência, né? Ou principalmente P95,  
**Paulo Haddad:** Угуm.  
**Marcelo Rodrigues (Marcelinho):** ó, foi lá para 4 segundos de resposta, né? Que acho que tem lado down time que teve e voltou. Então aqui, ó, tá tá rodando tranquilo.  
**Paulo Haddad:** Ah,  
**Marcelo Rodrigues (Marcelinho):** E eu fiz um get direto na aplicação também,  
**Paulo Haddad:** tá bom.  
**Marcelo Rodrigues (Marcelinho):** que é onde os sistemas vão bater e tá tranquilo.  
**Paulo Haddad:** Tá.  
**Marcelo Rodrigues (Marcelinho):** M.  
**Paulo Haddad:** É, a aqui a gente tava conversando pouco antes de você chegar, eu não sei se você pegou, eh, é que teve um momento que tem a instância principal e a de réplica. Aí a principal foi foi esses dois minutos aí, nem isso, foi bem rápido. E e a e a Lud comentou que tem uma instância de leitura da réplica, é uma réplica de leitura que eh o o log da da operação acusou alguma coisa ali.  
   
 

### 00:23:20

   
**Paulo Haddad:** Mas tipo, eh, a princípio e eu comentei para ela, eu tava meio preocupado porque eu não esperava tanto e esse log aí,  
**Marcelo Rodrigues (Marcelinho):** Mm.  
**Paulo Haddad:** mas o meu receio foi seria algo do tipo, a gente tentou mudar uma configuração, mas poder ser réplica, ele não aceita essa configuração e aí alguma coisa dá dá problema. Você sabe dizer se essa essa instância de réplica tá funcionando? Se é para usar, se ela é usada para algum uma parte do processo oficial assim?  
**Marcelo Rodrigues (Marcelinho):** Ele só alimenta até onde eu sei o redesh,  
**Paulo Haddad:** Ah,  
**Marcelo Rodrigues (Marcelinho):** redes e réplicas aqui.  
**Paulo Haddad:** tá bom.  
**Marcelo Rodrigues (Marcelinho):** Então é bem tranquilo mesmo, não tem impacto para  
**Paulo Haddad:** Ah, então é bem tranquilo. Tá  
**Ludmila Chagas:** Pessoal, eh, tava conversando aqui com a Mari,  
**Marcelo Rodrigues (Marcelinho):** aplicação.  
**Paulo Haddad:** bom.  
**Ludmila Chagas:** até que ela falou agora a pouco do parâmetro que a WS sugeriu da gente mudar. Que que vocês acham da gente aproveitar e alterar agora? Vai precisar de um novo reboot, mas como a gente tá dentro da janela de manutenção, né, que mandaram no aviso,  
**Paulo Haddad:** Eu aproveitaria.  
**Ludmila Chagas:** a gente já faz agora.  
**Paulo Haddad:** Uhum.  
   
 

### 00:24:17

   
**Marcelo Rodrigues (Marcelinho):** É melhor.  
**Paulo Haddad:** Uhum. É, é isso que eu tô procurando,  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Paulo Haddad:** sabe, Lud? É tipo, eh, tá tudo OK mesmo, tem alguma coisa que precisa mudar, como você comentou que essa instância é antiga e ele tava fora do padrão usual de vocês, por exemplo, esse parâmetro aí, acho que foi você que falou, esse parâmetro desde um tempo, de uns tempos para cá, ele tem sido eh registrado, ligado, mas o as versões anteriores de outros bancos que são mais antigos não tem. Então, eh, eu tava pensando justamente nisso. Tem mais alguma coisa que a gente precisa arrumar? Se for o caso, a gente, pô, rebotei. Então, acho que pode sim.  
**Ludmila Chagas:** É, é só isso mesmo.  
**Paulo Haddad:** E é só para é só paraa réplica.  
**Ludmila Chagas:** Não,  
**Mariana Marcela Mercier De Oliveira:** Não.  
**Ludmila Chagas:** esse se você olhar lá,  
**Paulo Haddad:** É para  
**Ludmila Chagas:** eu vou mostrar aqui, ó, no log, compartilhar a tela aqui de  
**Paulo Haddad:** Uhum.  
**Mariana Marcela Mercier De Oliveira:** É,  
**Ludmila Chagas:** novo.  
**Mariana Marcela Mercier De Oliveira:** eu tava falando com a Lud pra gente fazer de uma vez, porque pode ser que ele a WS tente fazer um filover no meio do dia, aí vai ser ruim para todo mundo.  
   
 

### 00:25:16

   
**Marcelo Rodrigues (Marcelinho):** É pior.  
**Paulo Haddad:** M.  
**Ludmila Chagas:** Já joga no pior cenário, né,  
**Mariana Marcela Mercier De Oliveira:** Sim.  
**Ludmila Chagas:** que é pra gente ficar mais tranquilo.  
**Marcelo Rodrigues (Marcelinho):** Olimpia.  
**Ludmila Chagas:** É esse esse log aqui, ó. Aí ele tá falando que foi ajustado, mas não foi. Eu tô ajustando aqui na mão, ó. Se eu dar um cancel,  
**Paulo Haddad:** Так.  
**Ludmila Chagas:** vocês vão ver que tá a mesma coisa. Tá como 20 aqui, ó. Tá vendo?  
**Paulo Haddad:** Угу.  
**Mariana Marcela Mercier De Oliveira:** É porque ela ajusta internamente,  
**Marcelo Rodrigues (Marcelinho):** Mhm.  
**Mariana Marcela Mercier De Oliveira:** né?  
**Paulo Haddad:** Угу.  
**Mariana Marcela Mercier De Oliveira:** né? E o parâmetro fica,  
**Ludmila Chagas:** Hum,  
**Mariana Marcela Mercier De Oliveira:** o parâmetro lá não fica alterado, mas ela ajusta internamente. Aí fica dando isso.  
**Ludmila Chagas:** entendi.  
**Mariana Marcela Mercier De Oliveira:** O parâmetro tá de um jeito e toda vez quebar ele volta para esse jeito como tá setado,  
**Paulo Haddad:** Ela  
**Mariana Marcela Mercier De Oliveira:** mas ela fica tentando jogar ele para outro valor. E aí numa dessas você vai embora junto.  
   
 

### 00:25:57

   
**Ludmila Chagas:** Conflito. Eu acho que esse log teve na réplica também. Vamos ver.  
**Paulo Haddad:** entra em crise existencial. Não, você mandou,  
**Mariana Marcela Mercier De Oliveira:** Exatamente.  
**Paulo Haddad:** me mandaram ficar 20. Você tô tentando por 35. Não, você 20. 35.  
**Ludmila Chagas:** Então, já vamos alterar já. Então, entrou aqui,  
**Paulo Haddad:** E ele não fala quando quando o grupo de parâmetro Ah, tá aplicando.  
**Ludmila Chagas:** ó.  
**Paulo Haddad:** É isso que eu ia perguntar.  
**Ludmila Chagas:** Aí vai escrever aqui pending reboot. Daí a gente faz outro já.  
**Paulo Haddad:** Aí, Víor e Marcelo, é, enquanto isso, eh, quando a aplicação toma esses erros, o que que acontece? O usuário não consegue efetuar alguma algum comando, alguma passar de uma tela, não sei aonde que tá ou e tipo é recuperável, sabe?  
**Marcelo Rodrigues (Marcelinho):** Então tem esse impacto de front end. que acho que o Víor para falar melhor ali da desse ponto ali no serviço ali de é benefits, né, Víor?  
**Victor Moura:** Isso.  
**Marcelo Rodrigues (Marcelinho):** Isso daí  
**Victor Moura:** Benefíci benefícios pay long o nome da  
**Paulo Haddad:** M.  
**Marcelo Rodrigues (Marcelinho):** assim, pros parâmetros assíncronos,  
   
 

### 00:27:20

   
**Victor Moura:** P.  
**Marcelo Rodrigues (Marcelinho):** tem retentativa e tudo mais. Então aqui,  
**Paulo Haddad:** Угу.  
**Marcelo Rodrigues (Marcelinho):** então vai dar erro, o job tenta de novo e vai embora. Mas eh pro front end o pior impacto é esse que vai ter o usuário vai acessar lá.  
**Victor Moura:** Uhum.  
**Marcelo Rodrigues (Marcelinho):** Esses dados da no application são os dados de período de empréstimo, a visão plataforma, né? E aí,  
**Paulo Haddad:** Угуm.  
**Marcelo Rodrigues (Marcelinho):** principalmente Pay utiliza muito essa plataforma, né? Como banco central ali de dados do do da aplicação,  
**Paulo Haddad:** Entendi.  
**Ludmila Chagas:** aqui,  
**Paulo Haddad:** É,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Paulo Haddad:** e foi tipo um número contável de erro,  
**Ludmila Chagas:** ó.  
**Paulo Haddad:** entende? foi, sei lá, uns 100€ ali no máximo, então.  
**Ludmila Chagas:** Já vouar aqui,  
**Paulo Haddad:** Ah, boa.  
**Marcelo Rodrigues (Marcelinho):** M.  
**Victor Moura:** tá sob controle.  
**Ludmila Chagas:** tá?  
**Marcelo Rodrigues (Marcelinho):** A,  
**Paulo Haddad:** Beleza.  
**Marcelo Rodrigues (Marcelinho):** e é um período bem curto também. O pessoal tenta de novo, atualiza a tela.  
   
 

### 00:28:12

   
**Marcelo Rodrigues (Marcelinho):** O pessoal também já é acostumado com isso, né?  
**Paulo Haddad:** Vai jantar,  
**Marcelo Rodrigues (Marcelinho):** Eu como usuário,  
**Paulo Haddad:** vai tomar banho, depois volta. Tento de novo.  
**Marcelo Rodrigues (Marcelinho):** é exato. E como usuário é isso,  
**Paulo Haddad:** Internet.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Paulo Haddad:** Claro.  
**Marcelo Rodrigues (Marcelinho):** Você bota lá sa É isso mesmo.  
**Paulo Haddad:** Vivo bosta. Claro bosta.  
**Marcelo Rodrigues (Marcelinho):** É verdade. Bota culpa lá na operadora.  
**Victor Moura:** E quando rola esse erro,  
**Marcelo Rodrigues (Marcelinho):** Да.  
**Victor Moura:** pelo pelo que eu entendo aqui da experiência do usuário, ele recebe uma tela genérica de tente novamente, né? um botão tentar novamente.  
**Paulo Haddad:** M.  
**Victor Moura:** Aí caso ele faça e a aplicação como um todo esteja saudável, aí ele consegue prosseguir  
**Paulo Haddad:** Ah, entendi. Ah, então aqueles,  
**Victor Moura:** normalmente.  
**Paulo Haddad:** de repente, aqueles 40, 100 erros, de repente foram dois usuários apertando infinitas vezes esse tentar novamente.  
**Victor Moura:** É boa pergunta. Eu posso até ver se de fato foi se trata de um único cliente  
**Paulo Haddad:** Não, foi curiosidade, né?  
**Victor Moura:** ou  
**Paulo Haddad:** Que é é o que eu falei, tipo, fico imaginando como é que deve ser o dia a dia de vocês.  
   
 

### 00:29:06

   
**Paulo Haddad:** A gente aqui tem um outro uma outra pegada, né? eh de repicado, para cá, para lá.  
**Victor Moura:** Uhum.  
**Paulo Haddad:** E a gente não tem que ficar nossa resiliência é é de longos períodos, né? A gente tem que, sei lá, fazer o processo que vai rodar amanhã, só isso, né? Ou no máximo, sei lá, manter a gestão dos dados de evento. Deve ter um tópico gráfico aí que é disparado, tal.  
**Victor Moura:** Aha.  
**Paulo Haddad:** Eh, manter isso aí funcionando. É máximo é isso, assim, é pouca, a gente não ainda não avançou para coisas mais críticas, então só curiosidade mesmo.  
**Ludmila Chagas:** Já foi, viu,  
**Victor Moura:** Não.  
**Ludmila Chagas:** gente?  
**Victor Moura:** Show.  
**Paulo Haddad:** Ó  
**Ludmila Chagas:** Sei se vocês querem ver mais alguma coisa de erro aí,  
**Paulo Haddad:** lá,  
**Ludmila Chagas:** compartilhar a tela,  
**Victor Moura:** Uhum.  
**Ludmila Chagas:** mostrar alguma coisa, mas aí aqui já tá tudo certo.  
**Paulo Haddad:** deixa eu ver.  
**Marcelo Rodrigues (Marcelinho):** É, tivemos um pico aqui, ó. Tiveram algumas incidências de erro mesmo, ó. Logro, mas já voltou,  
**Paulo Haddad:** Угуm.  
**Marcelo Rodrigues (Marcelinho):** ó.  
   
 

### 00:30:08

   
**Marcelo Rodrigues (Marcelinho):** 26 foi o último. Última 26.  
**Paulo Haddad:** É. Ah, Lud, eu acho que tipo, se você tá tranquila com isso, vocês procuraram tal essa história aí do da réplica ter que ter esse parâmetro ou não. E e se vocês estão tranquilos, acho que também estão tranquilo. Se for afetar, vai afetar o ridículo amanhã o pessoal vai dar uma chiada, mas a gente arruma só. Mas você acha que só no máximo esse tipo de coisa aqui a gente pode fazer mais tarde, mas a gente percebeu que não é também tanto tão crítico.  
**Ludmila Chagas:** Não,  
**Paulo Haddad:** Então, He.  
**Ludmila Chagas:** mas eh a Mari respondeu, né, a nossa dúvida. Esse log aqui ele não diz respeito ao do grupo de parâmetros, de dentro do grupo de parâmetros, só de um ajuste que a WS faz de forma inteligente na própria instância.  
**Paulo Haddad:** Ah, esse é o ajuste, tá? Eu achei que era só daquele parâmetro específico,  
**Ludmila Chagas:** É,  
**Paulo Haddad:** não do grupo de parâmetros, né? Então  
**Ludmila Chagas:** é, então não mexe no grupo. Daí o grupo de parâmetros tá com aquele que a gente precisava que tá tivesse ativo,  
**Paulo Haddad:** tá.  
   
 

### 00:31:12

   
**Ludmila Chagas:** tá ativo. Então na primária tá funcionando. Na réplica a réplica não consegue eh alimentar o debíum mesmo. Tá tudo certo. É para funcionar. Aí  
**Paulo Haddad:** É para funcionar. Beleza. E aí, amanhã eu vou eu vou avisar ali no no canal do pessoal que tava criando a conexão  
**Ludmila Chagas:** já.  
**Paulo Haddad:** desse banco. Eh, vou falar para testar de novo. Eh, provavelmente é o time da Cátia. Eh, acho que a Cátia é a Lucício, eu entendi direito.  
**Ludmila Chagas:** É,  
**Paulo Haddad:** E daí a gente tensão de novo, eu acho que vai dar bom também.  
**Ludmila Chagas:** beleza.  
**Paulo Haddad:** Ah, beleza, gente.  
**Ludmila Chagas:** Acompanha amanhã.  
**Paulo Haddad:** Ah, acho que é tranquilo. Tipo, a gente faz assim que tá,  
**Ludmila Chagas:** Uhum.  
**Paulo Haddad:** provavelmente eles vão, elas vão abrir PR,  
**Ludmila Chagas:** Tranquilo.  
**Paulo Haddad:** aí é só acompanhar a action da do Git,  
**Ludmila Chagas:** Qualquer coisa, manda mensagem lá no grupo.  
**Paulo Haddad:** né? Então, acho que fechou, galera. Obrigado por terem  
**Marcelo Rodrigues (Marcelinho):** Imagina.  
**Paulo Haddad:** vindo. E não é cash, né? Ah, então tá bom. Ah, então tá. Fechou, pessoal.  
   
 

### A transcrição foi encerrada após 00:32:40

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr