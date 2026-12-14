# **ð Observações**  

 out. 19, 2026

## **Integração AI Factory x Modernização**

convidado [Guilherme Dekker](mailto:guilherme.dekker@creditas.com.br) [Henrique Hideki](mailto:henrique.hideki@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Beatriz Sanches Da Silva](mailto:beatriz.sanches@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Isabella Sakis](mailto:isabella.sakis@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Victor Hugo Moreira De Souza](mailto:victor.souza@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Maria Moreira](mailto:maria.moreira@creditas.com.br) [Mateus Malvar](mailto:mateus.malvar@creditas.com) [Yara Sampaio](mailto:yara.braga@creditas.com) [Larissa Castioni](mailto:larissa.castioni@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com) [Rodolfo Ferreira De Lima](mailto:rodolfo.lima@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com)

Anexos [Integração AI Factory x Modernização](https://calendar.google.com/calendar/event?eid=MWV2MGE3c2N0ZHBkZGoxanVyMW04bHFqYWpfMjAyNjEwMTlUMTcwMDAwWiBiZWF0cml6LnNhbmNoZXNAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?usp=drive_web&tab=t.1i321iry3qc6) 

  
  

### **Resumo**

Reunião abordou arquitetura com operações e transbordos com novas plataformas.  
  
**Alinhamento e Operações**  
Liberada edição pelo agente no WhatsApp e discutido fluxo de tratamento de débitos. Revisão de notificações focará em fluxos comerciais.  
  
**Transbordo e Datadog**  
Filtragem de logs no Datadog evitará envio desnecessário para planilhas. Acessos ao backoffice seguem padrões de permissão via IAM.  
  
**Nova Plataforma Auto Equity**  
Apresentada aplicação de backoffice em shadow mode com migração para Autovision V2. Ajustes no orquestrador prepararam entregas antes das férias.

  
  

### **Decisões**

## **Alinhada**

  - **Filtro de logs para evitar contatos duplicados** Ficou alinhado o uso de logs do DataDog para que o sistema verifique conversas ativas com a IA e ignore notificações pendentes para o consultor.
  - **Manutenção temporária do padrão de transbordo** Ficou acordado manter as regras de acesso para encerramento e transbordo manual idênticas à arquitetura atual até uma revisão posterior.
  - **Nova arquitetura de integração para Auto Equity** A equipe alinhou a criação de um novo fluxo e aplicação para Auto Equity, iniciando com testes em modo shadow na presente semana.

  
  

### **Próximas etapas**

  - \[Isabella Sakis\] Identificar Log: Identificar o log ideal para filtrar eventos de conversa da IA. Enviar a identificação do log para a equipe para que a automação na nuvem possa ignorar notificações de passos pendentes quando houver uma conversa em andamento.
  - \[Tatiana Nogueira\] Revisar Notificacoes: Revisar todo o processo de comunicação e notificações enviadas ao time comercial. Definir quais etapas devem manter o envio de alertas e quais devem ser descontinuadas para evitar conflitos com o atendimento da IA.
  - \[O grupo\] Organizar Suporte: Organizar o suporte necessário para o fluxo de Auto Equity. Definir quem auxiliará na implementação e testes assim que o projeto atingir o estágio definido.
  - \[Marcelo Rodrigues\] Alterar Orquestrador: Realizar a alteração no orquestrador para suportar a funcionalidade de pendenciamento. Ajustar o fluxo conforme o desenho técnico necessário para o Auto Equity.
  - \[Marcelo Rodrigues (Marcelinho)\] Refinar Solução: Finalizar o refinamento da solução técnica contemplando as alterações necessárias para a V2, LAP e CRM Bridge.
  - \[Renan Santos\] Validar Links: Confirmar se o sistema gera um novo link de acesso para os casos classificados como pendentes na vistoria.
  - \[Marcelo Rodrigues (Marcelinho)\] Alinhar Entregas: Conversar com Renan Santos para esclarecer os detalhes sobre o funcionamento das entregas V0, V1 e V2.

  
  

### **Detalhes**

**Alinhamento da Nova Arquitetura e Operações da Factor**: Beatriz Sanches Da Silva abriu a reunião destacando a necessidade de alinhamentos recorrentes entre a Factor e o time de modernização para sincronizar prioridades e evoluções. Em seguida, Beatriz Sanches Da Silva relatou a entrega da tela de revisão na sexta-feira anterior com release feita por Victor Hugo Moreira De Souza, explicando o fluxo de tratamento de débitos veiculares e negociação de valores pelo WhatsApp ([00:01:12](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.3gy6r36e1vov)).

-----

**Trabalho na Frente do IK e Edição via WhatsApp**: Victor Hugo Moreira De Souza afirmou que o plano é liberar a edição pelo agente no WhatsApp até o final do dia, complementando que casos de margem de crédito excedente permitem realizar upselling para aumentar o ticket ([00:03:21](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.9gwk8nboc3ij)). Renan Santos pontuou que estão conduzindo a análise de crédito manual e iniciando o garantidor, sem mudanças comerciais imprevistas para a semana ([00:04:23](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.voffe6a0k36e)).

-----

**Solicitações de Transbordo e Regras de Comunicação**: Beatriz Sanches Da Silva mencionou que Ana Brum e Alace pediram acesso para realizar transbordo na ferramenta da Beovs, questionando sobre o conflito entre a régua de comunicação baseada em tempo de inatividade no site e o atendimento ativo da inteligência artificial ([00:05:13](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.2a1azxfixl8c)). Renan Santos explicou que uma automação na nuvem verifica logs no Datadog e gera linhas em uma planilha para contato comercial após minutos de inatividade, embora a inteligência artificial já resolva a maioria das etapas ([00:07:27](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.rl7wdt97p5f3)).

-----

**Filtros de Logs no Datadog e Endpoints de Conversa**: Renan Santos propôs filtrar os logs no Datadog para verificar se há conversa iniciada com a inteligência artificial e ignorar o envio para a planilha, a menos que ocorra um evento de transbordo ([00:08:16](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.n61hkt7y46h)). Isabella Sakis confirmou que pode indicar o log ideal e lembrou da existência de endpoints para identificar conversas em andamento, preferindo o uso de logs para evitar consumo excessivo de tokens ([00:09:18](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.arrnlcfxcbvk)).

-----

**Revisão de Notificações e Acessos à Ferramenta de Transbordo**: Tatiana Nogueira e Renan Santos concordaram em revisar nesta semana quais notificações devem ser mantidas, focando apenas em fluxos de oferta ou contato comercial ([00:10:21](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.s7mra7ne9hol)). Isabella Sakis esclareceu que a solicitação de acesso à ferramenta de backoffice ocorre via IAM com dois níveis de permissão (leitura e ações de transbordo/encerramento), gerando uma mensagem automática de encerramento para o cliente quando utilizada ([00:13:14](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.gzzuxxchdr7u)).

-----

**Permissões de Encerramento e Tratamento de Refluxo**: Guilherme Dekker apontou que consultores comuns não recebem leads em atendimento pela inteligência artificial, enquanto Renan Santos e Beatriz Sanches Da Silva discutiram a necessidade de os consultores poderem encerrar conversas manualmente em cenários de refluxo até que a automação seja totalmente entregue no final do mês ([00:15:09](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.nj5cd6htcsr8)). Isabella Sakis ressaltou a importância de encerrar conversas abertas para evitar que o cliente fale simultaneamente com a inteligência artificial e com o consultor ([00:20:13](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.mjqlhmpq7o4i)).

-----

**Nova Plataforma e Fluxo de Backoffice para Auto Equity**: Maria Moreira e Mateus Malvar apresentaram a nova aplicação de backoffice focada em Auto Equity, substituindo simulações de mesa por um fluxo totalmente novo ([00:21:16](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.jny08tk4qxke)). Mateus Malvar explicou que a fase zero iniciará diretamente pela BIU chamando a nova aplicação em shadow mode, seguida pela fase um passando pelo Decision ([00:22:25](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.wuv46i3r1tsi)).

-----

**Flexibilidade dos Agentes e Dependências de Orquestração**: Maria Moreira enfatizou a importância de manter a flexibilidade nas respostas dos agentes para melhorar a experiência do usuário, enquanto Mateus Malvar destacou a necessidade de planejar o ambiente de homologação (stage) nesta semana para testes de shadow mode. Renan Santos avaliou que as alterações na Lap não são complexas e que o time pode apoiar no refinamento ([00:24:54](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.d40fzezflz7a)) ([00:27:14](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.c2iif2a8nzgb)).

-----

**Ajustes no Orquestrador e Funcionalidade de Pendenciamento**: Marcelo Rodrigues (Marcelinho) alertou que a funcionalidade de pendenciamento exige alterações simples no orquestrador para determinar as ações por atividade ([00:28:15](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.51zxmplu2mze)). Renan Santos e Marcelo Rodrigues (Marcelinho) debateram como motivos internos e externos mapeados geram tarefas para o backoffice ou pendências para os clientes ([00:29:12](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.rwluiuxn747x)) ([00:31:54](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.u7d45gyeg3tz)).

-----

**Migração para Autovision V2 e Solicitação de Vistorias**: Maria Moreira e Isabella Sakis destacaram que a versão V1 da Autovision não permite pendenciamento automático, sendo necessária a migração para a versão V2 (já utilizada em Autofim desde o final de setembro/início de outubro) para habilitar solicitações de novas fotos no mesmo link de vistoria ([00:33:32](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.vkchpmqr3qg1)). Renan Santos e Marcelo Rodrigues (Marcelinho) ponderaram sobre o comportamento técnico da criação de links e a possibilidade de usar fallbacks caso a priorização para o quarto trimestre seja restrita ([00:34:47](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.60vlhomjru7r)) ([00:37:30](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.61ynfclr4vz6)).

-----

**Cronograma, Shadow Mode e Planejamento de Férias**: Mateus Malvar e Renan Santos alinharam que o shadow mode deve ser testado em stage nesta semana, estruturando as versões seguintes na próxima ([00:40:53](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.2w7avt3evkfd)). Mateus Malvar e Marcelo Rodrigues (Marcelinho) informaram que entrarão de férias na semana seguinte, com Marcelo Rodrigues (Marcelinho) saindo na quinta-feira às 15 horas, motivando a aceleração dos refinamentos ([00:44:54](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.ff9lfty75zrj)).

-----

**Refinamento de Backlog, CRM Bridge e Integração de Dados**: Renan Santos, Maria Moreira e Marcelo Rodrigues (Marcelinho) discutiram os ajustes no CRM Bridge, o uso de dashboards próprios para métricas operacionais sem afetar dados do Zorro, e o aproveitamento das agendas de refinamento de segunda e quarta-feira para consolidar as entregas antes das férias ([00:45:52](https://docs.google.com/document/d/1FMB8qpgopz10bUHHbVWt_kVZmqYUay5VEEfPEkEyD0Y/edit?ouid=108913238464406425154#heading=h.96a7huae8ttd)). No encerramento, Yara Sampaio levantou brevemente com Mateus Malvar uma questão pendente sobre notificações push .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=erlWbMZ4Gnd6sSHzjH9nDxIROBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 19, 2026

## **Integração AI Factory x Modernização - Transcrição**

### **00:00:00**

  

**Beatriz Sanches Da Silva:** boa tarde a todos. Segundamente, quando a Factor começou aqui na na nova arquitetura, a gente sentiu necessidade de ter uma reunião recorrente para alinhar o jogo, as priorizações, alinhar a evolução de cada lado, né? Então tinha coisas que dependia da factor, tinha coisas que dependia do do time da modernização. E aí, geralmente, como que a gente faz aqui nessa agenda, né? Então, nessa agenda, é mais um alinhamento de como que foi a semana passada, teve algum problema, alguma coisa que a gente precisa olhar, então a gente gasta um tempo olhando para isso. Eh, outra parte da agenda é a gente falando sobre quais são os nossos planos para essa semana. Então, ó, essa semana vamos fazer XPTO, a nossa expectativa é essa. E aí, geralmente modernização fala: "Não, quero mudar prioridade, vamos falar de top ao invés de não donos". E aí a gente faz esse alinhamento aqui e algum ponto específico também de querer apresentar algum desenho, de destravar algum algum ponto que tá travado durante a semana e que a gente não conseguiu resolver a Sync.

  
  

### **00:01:12**

  

**Beatriz Sanches Da Silva:** Aí a ideia foi trazer também a factor de backofice, que que agora também vai começar a trabalhar aqui em auto para que a gente fale a mesma língua e a gente esteja no mesmo lugar juntos. Beleza, Decker quer complementar, quer falar alguma coisa? Não sei se ele pegou o café.

**Tatiana Nogueira:** Ele balançou o dedo que não pegou o café.

**Beatriz Sanches Da Silva:** Tá bom, fechou. Aí, Tati, semana passada a gente entregou lá na sexta-feira a telinha de revisão, o Victorsoltou a release, o que tem de adbito, tá? E aí, como que tá? Basicamente, eh, o cliente ele teve lá, chegou paraa telinha de revisão, a gente pega essa informação, vê se tem o retorno de contats, aí a gente pega as informações ali de débito que tem e manda para ele, fala: "Oi, cliente, tu tem débito veicular? A gente ainda não tá trabalhando com o IQ. Aí tu tem débito veicular, o débito é esse daqui. E você tem duas opções.

  
  

### **00:02:24**

  

**Beatriz Sanches Da Silva:** Ou você mantém o valor de 10.000 1000 e vai receber 8.000 ou você aumenta esse valor e aí a gente faz essa tratativa no WhatsApp com junto com o cliente. Se ele não tem débito, a gente também faz essa tratativa. Se ele não tem débito, IQ. E aí a gente fala para ele, ó, boas notícias, vou emitir seu contrato aqui e deu tudo certo. Fica esperando aí que daqui a pouco seu contrato chega. É isso, né, Victor?

**Victor Hugo Moreira De Souza:** Isso.

**Beatriz Sanches Da Silva:** Boa. E aí aqui para essa semana a gente vai trabalhar na na frente do IK para ele também conseguir lidar tanto com débito quanto com o IQ. E aí ele começa a pedir o boleto do cliente. Então ele pega o boleto, faz todas todo o processo parecido com o que o consultor hoje faz, tá bom? E aí ele hoje se o cliente pede para aumentar o valor, né?

  
  

### **00:03:21**

  

**Beatriz Sanches Da Silva:** Então ele fala: "Ah, beleza, tenho débito de R$ 1.000 e eu quero aumentar então R$ 1.000 do meu crédito, se ele tiver, basicamente, eh, hoje a gente pede para ele fazer isso lá na tela do do web, porque a gente ainda não tem a funcionalidade de pelo WhatsApp fazer o aumento do valor depois que rodou a política de formalização, mas eu acredito que tá para sair isso também, certo, Victor?

**Victor Hugo Moreira De Souza:** Isso. O plano é até o final do dia, a gente já tá fazendo a edição pelo agente no WhatsApp mesmo.

**Beatriz Sanches Da Silva:** Beleza. E aí aqui tem também, Tati, um negócio que é que foi uma ideia que que o Victortrouxe de se o cliente ele tem margem de crédito, então tipo, ele pediu 10.000, mas o máximo dele é 20.000 e se deu tudo certo, a gente tenta fazer um upscell. Então a gente fala: "Ó, deu tudo certo aqui, mas você ainda tá em margem, você quer aumentar aqui o valor e tal." E deu um caso sexta-feira que deu de Opel,

  
  

### **00:04:23**

  

**Beatriz Sanches Da Silva:** certo, Vitor?

**Victor Hugo Moreira De Souza:** Isso.

**Beatriz Sanches Da Silva:** Então,

**Victor Hugo Moreira De Souza:** M.

**Beatriz Sanches Da Silva:** acho que é um um bom caminho aqui também que a gente consegue aumentar o ticket e e a gente segue. Eh, tudo bem a gente seguir com IKE essa semana? Tem alguma outra coisa do lado de vocês que você acha que precisa mudar?

**Tatiana Nogueira:** Acho que não. Acho que é aqui mesmo. Não sei se Rô Renan tem alguma outra coisa que eu não lembro.

**Ronaldo Dias:** Eu acho que aí que mesmo sem voz

**Tatiana Nogueira:** Eita, Rô, a festa foi boa. Não tinha falado com você ainda hoje.

**Ronaldo Dias:** que não mesmo.

**Tatiana Nogueira:** Meu Deus.

**Beatriz Sanches Da Silva:** Meu Deus.

**Tatiana Nogueira:** Chama, chama o bochecha para fazer tradução aí.

**Renan Santos:** Pois é,

**Tatiana Nogueira:** Boa.

**Renan Santos:** é só que mesmo por enquanto,

**Tatiana Nogueira:** É isso, né?

**Renan Santos:** tá? A gente tá tocando agora análise de crédito manual e começando o garantidor.

**Tatiana Nogueira:** Uhum.

  
  

### **00:05:13**

  

**Renan Santos:** Então não tem nada diferente de que pra a gente pretende subir essa semana. O que pode subir, que a gente tá negociando inclusive com o time de AC também, é algumas steps a mais ali, mas acho que não deve afetar a comercia nacional, tá? Que é de backoffice. E tem algumas alterações que a gente tá liando com trust, que também são relacionadas à análise automática, tá? não tem necessariamente relação com o conversacional, eh,

**Beatriz Sanches Da Silva:** Так.

**Renan Santos:** mas que eventualmente pode afetar de alguma forma alguma conclusão de step ali e tal, mas a gente vão acompanhando ali, mas não tem nada novo além disso.

**Beatriz Sanches Da Silva:** Perfeito.

**Renan Santos:** Good.

**Beatriz Sanches Da Silva:** Aí, Renan, aproveitando aqui que você falou, eh, a Ana Brum e o Alace mandou mensagem pra gente na semana passada sobre aquela questão do transbordo, eles pedindo acesso para conseguir fazer o transbordo na ferramenta de Beovs. Eh, você lembra desse caso? Boa. E aí, hoje eles têm a planilha, né? Então hoje a régua lá de comunicação é se o cliente ele fica tantos tempo sem interação no site, ele que cria uma linha lá na planilha pro consultor tentar entrar em contato com o cliente, mas às vezes esse cliente ele tá já falando com a IA.

  
  

### **00:06:29**

  

**Beatriz Sanches Da Silva:** Então é basicamente o cliente falando com a Ana e aí vem o Alace tentando falar com o cliente também. E aí tem essa diferença entre os horários, né? Um foi um, nesse caso específico, uma hora e pouco foi por conta desse dessa régua de comunicação e a outra foi porque de fato teve o transbordo. Aí um ponto aqui que a gente comentou assim que eu queria ver se era possível de se o cliente já tá falando com a Ana necessariamente não precisar não precisa do contato do consultor ou precisa, tipo, não daria para colocar essa regrinha nesse processo.

**Renan Santos:** daria. Eu acho que sim, tá? Eh, eu jurava que eu tinha colocado a Naila naquela prédio ou perguntado para ela em algum lugar. Vou confirmar aqui, tá? Eh,

**Beatriz Sanches Da Silva:** Hum. Ela não tá lá,

**Renan Santos:** porque o que ela ouvi agora que não inclui ela lá.

**Beatriz Sanches Da Silva:** tá?

**Renan Santos:** Tô procurando a mensagem, tô achando que eu não fiz essa mensagem. Só achei que fiz.

  
  

### **00:07:27**

  

**Renan Santos:** Eh, mas assim, que que é que é a planilha ali, né? Como que a gente alimenta a planilha? Tem a questão da IA, a transborda, a gente alimenta planilha e a gente tem uma automação no cloud que olha os logs do datadog e verifica steps pending que a gente tem ali, que é steps que o cliente não concluiu ainda depois de x minutos. Então você faz 30 minutos, uma hora, não lembro agora qual que é o tempo que tava lá, que o cliente não concluiu aquela step, a gente joga para essa planilha, pro comercial entrar em contato. Não é o ideal, mas a gente fez isso lá no início quando a gente não tinha IA, não tinha formas nenhumas,

**Beatriz Sanches Da Silva:** Угуm.

**Renan Santos:** não de para aprender, tá? E a gente manteve que a nossa ideia era até que a IA pudesse conversar e tal. Eh, agora a IA já consegue fazer resolver boa parte da das steps ali que a gente tem. Então essa questão do abandono ali é menos necessária, até porque ela tem uma conversão baixa historicamente lá.

  
  

### **00:08:16**

  

**Renan Santos:** Xia vi do dava, tá? Eh, só que tem alguns casos que a gente ainda quer notificar por por necessidade mesmo assim. Ah, e é isso que a gente pode revisar, tá? A gente faltou só fazer essa revisão de quais a gente mantém. Mas então é uma é o cloud olhando status e jogando lá pra planilha. Que que a gente tem que fazer? Eu preciso saber se tem um evento da IA. Se tiver algum evento da IAP que eu possa ler no Data Dog, eh, que tem a LAP, que o Cláudio consiga associar, né, que aquela lapá, tipo, pode ser até baseado naquele lá, IA começou a conversar, a transbordou, que é aquele que a gente manda nos notas, né? Se aquilo for um log, que seja no datal d, a gente conseguiria colocar Só precisaria confirmar se existe esse log. Eh, que na prática a gente conseguiria confirmar sozinho lá, mas se vocês souberem já ficou mais fácil. Eh, existindo esse logia para filtrar, tá? Porque daí o Cloud vai pegar essas steps que estão pending ali, vai ver que já teve uma conversa iniciada com a IA e ele ignora, não coloca nem notificação, nem na planilha.

  
  

### **00:09:18**

  

**Renan Santos:** Ele só faz isso caso tenha sido o segundo evento lá que é o Transburger, evento de transborder.

**Beatriz Sanches Da Silva:** Isa, consegue me ajudar aqui?

**Isabella Sakis:** Sim, depois eu acho ali qual é o log que que fica mais ideal e mando para vocês. E aí, mas se por acaso em algum momento vocês precisarem de end point, tem também end point para identificar se tá em andamento com a conversa. Mas o a gente quando é que nem tu disse Renan,quando começa a conversa, publica nas notas e coloca o link também da conversa. E esse link pode ser montado só com a ID da Lap, né? Então, eh, conseguiria mandar paraa planilha, independentemente

**Renan Santos:** Boa. É, o ideal agora seria que fosse log mais fácil. End point até daria para fazer, mas acho que teria que ser lá no porque a gente tem no meio do caminho ali um make, né? Aí aciona um end point do make, o make que coloca na planilha. Aí teria que o make bater nesse end point. a gente teria que mexer mais no meio que o o meio.

  
  

### **00:10:21**

  

**Renan Santos:** Então a ideia é que ele morra logo. Bem que isso essa notificação também deveria morrer logo, tá? Eh, é mais pros casos em que a gente acha que que ainda faz sentido manter que a gente precisaria ter essa verificação de área. Mas eu acho que já daria para desligar, né, T? Não sei se a gente com quem que a gente alinharia, mas tipo qualquer coisa que não seja um refluxo, por exemplo, a gente não precisaria notificar mais, né? o consultor lá com aquela automação nossa, né? Porque a gente tá notificando hoje a partir de oferta, oferta para frente, escolha de oferta.

**Ronaldo Dias:** Talvez só de contato comercial, né? Que ela não é, ela vem a vo pela jornada, né?

**Renan Santos:** Ah, boa, boa, boa. Mas esse eu acho, até tá na dúvida se a gente notifica lá.

**Tatiana Nogueira:** Eh,

**Ronaldo Dias:** Fica.

**Tatiana Nogueira:** na verdade a gente tem que revisar tudo, né? Porque era é um ponto que eu e o Ronaldo começamos a falar. Acho que você tava num discussão também, Renan, não lembro agora de atendimento do consultor versus da IA,

  
  

### **00:11:18**

  

**Renan Santos:** Ho.

**Tatiana Nogueira:** né? Porque hoje na arquitetura atual a gente tá 100% IA e transborda pro consultor, né? na atual tem um percentual ainda que vai direto pro consultor, né? Então a gente precisa revisitar comum todo ali, o que que a gente quer fazer, o que que faz sentido. Então por por hora eu manteria do jeito que tá isso aí

**Renan Santos:** Mas aí quando que a gente faria essa revisão?

**Tatiana Nogueira:** essa semana. Eh, se eu conseguir, eu só vou olhar a primeira parte de crédito aí da carteira de crédito. Aí terminando isso, vou pegar esse esse assunto.

**Renan Santos:** Boa.

**Tatiana Nogueira:** Então essa semana você acha que dá para esperar?

**Beatriz Sanches Da Silva:** Mas M.

**Tatiana Nogueira:** Угуm.

**Renan Santos:** Acho que dá. É só fazer esse esquema aí. para não ter esse problema, né, de olhar se ele tá em conversa com o cliente já ou não. E aí a gente um pouquinho eh sobre a dúvida ali, não sei dizer uma talvez sim, é cloud, ele tem uma skill que ele faz várias coisas.

  
  

### **00:12:14**

  

**Renan Santos:** Se for algum conector ali que a gente consiga pegar essa informação, é possível, tá? Só tem que ver a questão de tokens, tá? Eh, porque roda roda em em se acho que é cada 1 hora, 30 minutos, se lá, mas roda várias vezes ao dia. Eh, e ele faz sempre uma análise ali e pode e ele tá na rodando na máquina de um dev. Uma pessoa ali que também precisa dos toques para desenvolver. Se for algo que aumentaria o consumo de toko, que talvez não é ideal. Como a gente abate no datadog, se tiver um log a mais lá, acho que é menos mal, tá?

**Beatriz Sanches Da Silva:** Boa. Aí, um outro ponto que o Alace trouxe lá também é sobre eles conseguirem transbordar manualmente, que eles não têm acesso a ferramenta, mas aí é uma questão de vocês darem acesso, não. Não sei se vocês de fato já tinham feito esse alinhamento de dar esse

**Renan Santos:** É só pedir para ir a isso.

**Beatriz Sanches Da Silva:** acesso. A Isa mandou o link ensinando, certo, Isa?

  
  

### **00:13:14**

  

**Isabella Sakis:** Eh, desde que a ferramenta tá no backoffice, a solicitação de acesso é por IAM, é a gente que aprova, mas a tem que solicitar por lá. E aí tem dois nevis permissão, um é de leitura e o outro tem acesso às ações de transbordar, encerrar a conversa. Aí eu mandei lá na trades poderiam solicitar e tal. Aí eu não sei se é uma questão mais de alinhamento e porque ele disse: "Ah, o pessoal não tem acesso à ferramenta, mas é possível pedir".

**Renan Santos:** Tá, hoje eu liberaria, não sei se vocês vem algum ponto contra, time de a TAT, o consultor poder encerrar a conversa manualmente da IA e ele assumir a conversa.

**Beatriz Sanches Da Silva:** N aí só tem um ponto aqui que é importante, tá? Eh, como nós fizemos a ferramenta, ela é um transbordo aleatório, tipo, eu vou lá, eu, Beatriz, aperto o botãozinho para transbordar e pode ir para mim ou pode ir paraa Isa ou pode ir pro Víor, pode ir para qualquer consultor. Uma coisa que o Alace falou lá é que ele queria que ele mesmo fosse lá, transbordasse e fosse para ele, por exemplo.

  
  

### **00:14:18**

  

**Renan Santos:** Mas ele consegue se ele encerrar, ele pode encerrar, encerrar não gera transborder, né? Não vai para então ele encerra e ele manda mensagem manualmente.

**Beatriz Sanches Da Silva:** Não,

**Renan Santos:** É o que ele pode fazer.

**Tatiana Nogueira:** Então,

**Isabella Sakis:** Só é mandada uma mensagem.

**Tatiana Nogueira:** mas como que tá?

**Beatriz Sanches Da Silva:** só tem uma mensagem automática que o cliente responde, recebe.

**Isabella Sakis:** Isso.

**Renan Santos:** que foi encerrada a conversa.

**Isabella Sakis:** Tipo uma mensagem de encerramento. É.

**Beatriz Sanches Da Silva:** É,

**Tatiana Nogueira:** Mas então hoje o consultor consegue encerrar a conversa na arquitetura atual?

**Beatriz Sanches Da Silva:** na ferramenta ele consegue tanto transbordar a conversa e tanto

**Tatiana Nogueira:** Uhum.

**Beatriz Sanches Da Silva:** encerrar com os dois.

**Renan Santos:** Mas na você fala esteira antiga, né, T?

**Tatiana Nogueira:** Estela antiga.

**Renan Santos:** consultor da Est antiga que tá treinando pela IA, ele consegue encerrar a conversa na IA e ele assumir também ou lá Não faz isso.

**Beatriz Sanches Da Silva:** Hoje a gente tem uma especialista que quer faz isso. Só só uma pessoa tem autorização para encerrar e transbordar.

  
  

### **00:15:09**

  

**Beatriz Sanches Da Silva:** Os nossos consultores lá que tá com o Walter não tem essa autorização, né, Decker?

**Tatiana Nogueira:** Então,

**Guilherme Dekker:** Eles nem ficam sabendo,

**Tatiana Nogueira:** Não.

**Guilherme Dekker:** né? Tipo de é porque nem chega para eles um lead que tá na IA atendendo, sabe? Só chega para eles quando a IA já decidiu transbordar.

**Beatriz Sanches Da Silva:** Exato.

**Renan Santos:** Ja.

**Guilherme Dekker:** Mas a Marcela, que é a nossa figura e que lê as conversas da IA, ela pode fazer isso, né? Ela pode transbordar e pode descartar.

**Renan Santos:** Tá, se eu não me engano, o Lucas tá com acesso, porque a gente deu acesso antes para ele lá naquela ferramenta. Será que ele erdou esse acesso ou ele também perdeu quando foi para proffice perdid, né? Quando era para aquele link externo, ele tinha,

**Isabella Sakis:** Eh, eu acho que eles chegaram a solicitar algum acesso, mas acho que era de leitura, então eles não pediram com a permissão de escrita e eles podem solicitar.

**Renan Santos:** tá?

**Isabella Sakis:** É mais uma questão de combinar quem que vai ter essa permissão, tal.

  
  

### **00:16:00**

  

**Renan Santos:** Bom, eu manteria o padrão, vamos dizer assim, na esteira antiga, é deixar o TL, talvez com acesso à edição, só e se eles quiserem encerrar, encerra. É que a gente tá com esse problema hoje só porque a gente tá concorrendo, né? A gente tá mandando leads para eles ali para puxar.

**Beatriz Sanches Da Silva:** Exato.

**Tatiana Nogueira:** É que é o que eu falei, a gente vai revisar essa semana e aí mais aí a minha ideia é deixar igual tá a arquitetura atual para eh para não sair testando coisa agora, sabe se dá certo ou não.

**Renan Santos:** Mas a gente vai ter um cenário, Tati, que não não necessariamente precisa. Bom, depende, né? A gente tá falando que é é o do IQ, né? Ia entregar o Q já não existe mais cenário, que é o único hoje que a gente tenta, que é o da coleta do boleto. E aí tem um os cenários de refluxo que eu entendi que a IA não atende eh ainda

**Beatriz Sanches Da Silva:** Qual,

**Renan Santos:** nesse caso,

**Beatriz Sanches Da Silva:** qual o cenário de refluxo?

  
  

### **00:16:49**

  

**Renan Santos:** qualquer um.

**Beatriz Sanches Da Silva:** É nada de fluxo aí a trata,

**Renan Santos:** Eu tenho exato.

**Beatriz Sanches Da Silva:** realmente justo.

**Renan Santos:** Então não vou especificar um porque ela não tem nenhum, mas o mas tem a gente tem o refluxo de formalização, que é um que gera tarefa de backoffice. E aí esse a gente tem a notificação lá, só que se a já conversou com esse cliente, ele vai precisar encerrar. Eh, se cair para uma pessoa específica, se uma pessoa específica for atendendo, ele vai precisar encerrar e ele mandar mensagem. Então esse cenário precisa funcionar para esses consultores. E eh e tem o próprio refluxo do IK agora que tá falando, né? Eu eu posso chegar lá no final, formalização, identificar que eh o IQ tá vencido e solicitar o novo. Reabre a conversa de novo. A poderia fazer, só que é um refluxo. Aí tem que ver se a vai conseguir tratar. Se ela não conseguir tratar é outro cenário que eu preciso que o humano faça manualmente e tal.

**Beatriz Sanches Da Silva:** Mas basicamente,

  
  

### **00:17:38**

  

**Renan Santos:** Eh,

**Beatriz Sanches Da Silva:** né, a nossa ideia até o final do mês é entregar o até pago sem refluxo. E aí nesse cenário, se ele tem refluxo, se tem uma conversa aberta já tem transbordo, entendeu? já transborda pro consultor automático. Ela escutou

**Renan Santos:** como é que é He. fica que é recurso.

**Beatriz Sanches Da Silva:** evento.

**Renan Santos:** É que a gente tem um evento. Bom, não sei se vocês marcaram lá, a gente tem o mesmo evento de de pending,

**Beatriz Sanches Da Silva:** Eu vou falar da vou falar delegado,

**Renan Santos:** só que a Ко,

**Beatriz Sanches Da Silva:** tá? Como funciona. A gente escuta o evento de tipo se foi aprovado eh reflow ou descartado. Aí se ele foi aprovado, vai paraa IA. Aí a IA trata o final do fluxo. Se ele tá reflow, tem o transbordo automático pro consultor, então sai daí a vai pro consultor e se é descartado, a conversa é encerrada.

  
  

### **00:18:39**

  

**Renan Santos:** status reflu refluxo nosso status de refluxo é o pending também,

**Beatriz Sanches Da Silva:** É pending.

**Renan Santos:** só que ele tem uma informação campa mais na Step lá no evento da step que informa que é que é refluxo. Eu nem tenho certeza se o evento leva isso, tá? Tô na dúvida, mas o a gente a gente consome bend point no front, mas deve ter é um é um ID lá, alguma coisa aí disso, não vou lembrar agora de cabeça, mas a gente tem esse campo ali que indica que foi um refluxo, mas o evento é o mesmo, é pending também, né?

**Beatriz Sanches Da Silva:** Угу.

**Renan Santos:** Só que aí a enfim, é refluxo. É que eu ia falar que tem refluxos que a poder atender ou não, mas a gente vai entrar no mesmo problema lá de tem que adaptar de qualquer forma para saber qual atende ou não. Então são esses casos,

**Beatriz Sanches Da Silva:** Mas aí mês que vem a gente começa a tratar refluxo,

**Renan Santos:** tá?

**Beatriz Sanches Da Silva:** fazer para tratar de refluxo,

  
  

### **00:19:23**

  

**Renan Santos:** Boa. Mas até lá a gente precisa tratar agora, né?

**Beatriz Sanches Da Silva:** né?

**Renan Santos:** Então tá.

**Beatriz Sanches Da Silva:** Exato. Com certeza.

**Renan Santos:** Então seria só o pessoal pedir acesso. Nesse caso, como vai ter caso de refluxo ainda e outros cenários ali que pode ser que comercial tenha que pegar o lead. Eu liberaria a adição. Eh, só que o que que vai acontecer? Conforme a gente reduz a quantidade de lí que a gente leva pro pra planilha, eles vão fazer menos vezes, vai acontecer menos assim, né? Vão ter menos casos. É que hoje a planilha é cheio, tá? Todo lead que passa praticamente a gente manda para lá porque é comum, pelo menos o que escolhe a oferta, né? É comum a pessoa levar mais de 30 minutos às vezes para resolver alguma etapa que é mais lenta mesmo ou quando dá alguma falha, alguma coisa. Então acontece com muitos leads e então um volume muito grande que chega para lá. Eles nem chegam a ter muito muito informação lá, tá?

  
  

### **00:20:13**

  

**Renan Santos:** Só tem a lá e mais alguns campos assim, a gente não não é uma planilha super estruturada, foi algo que a gente fez temporário. Então por isso que acaba girando um pouco essa bagunça assim, tipo dele nem olhar, nem lembrar de olhar se tá na IA, enfim, esse tipo de coisa. Eh,

**Beatriz Sanches Da Silva:** Mas eu acho que só fazendo, eh, Eh, só colocando aquele filtro lá que a Isa vai te passar o datadog e a gente já consegue diminuir esse problema e o que vai para lá de fato talvez precise de de conversa.

**Isabella Sakis:** E mesmo que não que eles não vão fazer o transbordo, que eles vão encerrar e começar uma conversa nova, eh o ideal é que se encerre, porque senão a pessoa vai tá falando com a IA ao mesmo tempo que vai est falando com o consultor e aí ela já mandou todos os documentos lá, Ja. mandou todas as informações aí o consor vai lá e perde tudo de novo e não faz sentido.

**Beatriz Sanches Da Silva:** É, esse alinhamento vai ser muito importante, tá? precisa ter isso ajeitado.

  
  

### **00:21:16**

  

**Beatriz Sanches Da Silva:** Mas a Tati falou que vai revisar, então dá para esperar. Só colocar o filtro, porque enquanto isso tá tá acontecendo esse problema. Fechou? Eu acho que o do lado da factor de sales é isso. Tem alguma coisa, Victor,

**Victor Hugo Moreira De Souza:** Não.

**Beatriz Sanches Da Silva:** aí? Não sei, Maria Iara, se vocês querem puxar alguma coisa do lado de vocês referente a

**Maria Moreira:** Então, de backofice, a gente tá na novela ali que todo mundo já deve estar por dentro. Aí eu não sei se o malv quer dar contexto porque o pessoal de seios não tava no papo, né, que foi tendo com Aurélio, com o Renan, com Marcelinho. Acho que acho que é legal só dar um fazer um catchup assim para que todo mundo fique sincronizado.

**Mateus Malvar:** Boa. Vou passar bem rápido assim porque é bem extenso. Mas bom, a solução que a gente tem hoje, ela foi feita focada ali em alto fim e a gente tem alguns acoplamentos, eh alguns fluxos bem travados, digamos assim.

  
  

### **00:22:25**

  

**Mateus Malvar:** E aí o nosso foco vai ser criar uma plataforma mesmo ali, eh, nova, né, uma aplicação nova e um fluxo completamente novo para se ligar no novo Autoe equity. E aí tem algumas complexidades. Primeiro, a gente tá tirando a visão de que, pô, a gente é um agente eh focado em simular uma pessoa ali da mesa, uma pessoa de backofice ali, para ser algo que vai pro lugar ali em parte da esteira e dar um um retorno, né, uma decisão. Bom, e aí o cenário atual era o como que a gente vai fazer isso, principalmente os gatilhos, que que é a esteira, eh, no caso, autoe equity aqui, vai disponibilizar pra gente iniciar o fluxo. O primeiro caso de uso nosso é com relação a endereço. E a gente por conta de tempo alinhou já que vai iniciar diretamente ali na BIU, chamando essa aplicação nova e tendo eh fazendo um shadow mode e depois tendo um retorno e ali aprovando, reprovando e penciando. Eh, esses últimos três é algo que inclusive a gente matou hoje mais ou menos como que vai ser o fluxo, assim, ainda tem que detalhar um pouco tecnicamente.

  
  

### **00:23:42**

  

**Mateus Malvar:** Ah, e em paralelo, eh, alinhado ali também com Aurélio, e a gente vai passar com pelo fluxo de decisione. Então, a gente vai ficar ali por trás, porque, querendo ou não, a gente tem uma decisão e a gente só tá alinhando ali o tempo, né, para pra gente não perder tempo. Bom, agora o que que a gente precisa aqui? Eh, a gente já tem mais ou menos o mapeamento do que que a gente precisa fazer ah de auto equity, porque deu uma travada aqui.

**Renan Santos:** Deu, mas tá dando para te ouvir.

**Maria Moreira:** Voltou.

**Mateus Malvar:** Boa. Eh, e aí tem bastante coisa para fazer porque a ideia já é entender que a LAAP e aí não vai ser só para Auto equity, provavelmente isso aí vai ser algo que vai ser carregado aí pra home equity também. ela já vai entender que a gente vai solicitar uma decisão por IA e aí vai fazer parte do fluxo. Eh, então a plataforma já vai entender que a gente vai resolver isso de certa forma, que a gente vai aprovar, reprovar ou pendenciar ou também transbordar, né, que é o cenário normal aqui de a e aí a gente precisa fazer esse desenho.

  
  

### **00:24:54**

  

**Renan Santos:** Ja.

**Mateus Malvar:** Primeiro a parte fundacional ali paraa Lap interpretar isso, né, e também os orquestradores. Eh, e por último fazer o gatilho de fato, assim. E aí a fase zero vai ser direto, né, igual eu falei pela aplicação. Depois a fase um vai ser passando por decision, que aí a gente vai migrar esse fluxo passando por lá e os novos já vão nascer eh atrás do decision. Eh, e aí dúvida para quem tava sem contexto, ficou muito rápido.

**Maria Moreira:** Acho que tem um ponto, Malv, era que eu conversei muito até com o Becker e a Tati em outras agendas que a gente não pode deixar com que fique engessado. É a capacidade de ter as respostas dos agentes para que o conversacional trabalhe isso de uma forma a aplicar na experiência, sabe? Hoje a gente tenta muito sair, a gente tenta muito aplicar um modelo determinístico numa coisa que eu posso usar o reason do agente para conseguir gerar saídas mais fáceis de experiência pro usuário,

**Mateus Malvar:** Ah.

**Maria Moreira:** né? Eh, que é o que o que as pessoas no final do dia fazem, né?

  
  

### **00:26:03**

  

**Maria Moreira:** Elas compreendem um problema e transformam em alguma coisa lógica que seja mais fluida. Eh, e aí, só pra gente não esquecer desses detalhes, para que Seos consiga se plugar e pegar as principais observações. Ah, por exemplo, eh, pendenciei por renda, tá? Mas por que que foi pendente? Sabe o que que o que que faltou para ter sido dentro ou aprovado dentro da política? como que a gente consegue garantir que esses eventos e essas esses dados consigam ser de fácil acesso?

**Mateus Malvar:** Perfeito. Eh, isso é um bom ponto porque assim, a gente, a ideia é deixar esse fluxo de decisão por IAser plataformizado. Então, a partir do momento que a gente, sei lá, tiver em decision, todas as respostas vão estar lá, inclusive parte do raciocínio, sabe? Então isso vai ser bem legal assim. Eh, e agora efetivamente assim paraa gente tirar isso do papel, né? E além de já responder,

**Renan Santos:** Ela

**Mateus Malvar:** né, e trazer o que a Maredo eh evidenciou aqui para não ficar engessado, eh a gente tem as dependências e aí principalmente com Autoecity, queria a ajuda da Tati.

  
  

### **00:27:14**

  

**Mateus Malvar:** Tá sa

**Renan Santos:** mandou mensagem que que ela tinha que sair,

**Ronaldo Dias:** Aí,

**Renan Santos:** mas ela respondeu na trad, cara. Que a gente te ajuda. É só na hora que chegar o hora que chegar o momento ali, a gente vê quem que pode ajudar, mas a gente se se organiza aqui, tá? ficou bem menor a alteração do que a gente tinha discutido primeiro, tá? Antes era orquestrador, que tinha mais trabalho lá por causa de deploy e tal. Agora a sua alteração na lap não é tão complexa. E é o que eu falei, cara. Pode ser que você colocando para lá verificar aquilo que o Marcelin explicou, talvez vocês consigam fazer ners também, tá? Não é não é muito complexo. Eh, se vocês não tiverem confortáveis com nce daquela etapa, a gente puxa aqui dentro. Mas acho que o mapeamento refinamento, você consegue fazer aí todo ele, tá?

**Mateus Malvar:** Boa. É só traz evidenciando aqui como que a gente tá de eh expectativa, né? eh, que essa semana a gente já tem o fluxo em stage, eh, testável, assim, então, essa semana a gente já deve planejar para fazer esse iners, pelo menos do Shadow, tá?

  
  

### **00:28:15**

  

**Mateus Malvar:** E aí na semana que vem a gente já começar eh a deixar bem estruturado como que vai ser o possível NC assim, né, do na versão, eu acho que não sei se tá ali V1 ou V2, mas na versão que a gente já vai entender como definitiva.

**Marcelo Rodrigues (Marcelinho):** É, eu só ia comentar sobre um ponto. É, a gente tinha comentado de penciamento, né? A funcionalidade deciamento precisa de alteração no orquestrador, tá? É simples, mas precisa ainda. Só pra gente ficar aí no radar,

**Renan Santos:** Mas por quê, Marcelin?

**Marcelo Rodrigues (Marcelinho):** porque hoje não tem uma decisão na para aquele step. o que fazer, né? No o orquestrador não é muito isso, ó. Dado esse passo aqui, o que que eu faço quando vier um penciamento? O que que eu faço quando vi um penciamento para aquela atividade? Não é global, não é algo global, né?

**Renan Santos:** É por atividade,

**Marcelo Rodrigues (Marcelinho):** Você simplesmente é por atividade, é por step, você determina, você consegue ter uma variabilidade grande.

  
  

### **00:29:12**

  

**Renan Santos:** mas a gente não olha aquela reason lá, porque o reason marca se é interna ou externo. Não é isso que o orquestrador olha?

**Marcelo Rodrigues (Marcelinho):** Sim, isso é isso que ele olha. Mas nessa etapa, para esse step específico que é o de backoffice, identidade, você precisa colocar lá dentro como se fosse um código mesmo, né? Olha, quando for isso daqui, ele já vai ter toda a informação pronta lá dentro.

**Renan Santos:** Ah, entendi.

**Marcelo Rodrigues (Marcelinho):** Mas no fluxo precisa desenhar isso, o que ele tem que fazer quando for essa situação.

**Renan Santos:** Tá.

**Marcelo Rodrigues (Marcelinho):** Mas é simples,

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** é só desenho mesmo simples de workshflow.

**Renan Santos:** é porque eu, é porque na minha, na minha cabeça,

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** tipo, se alguém pencia lá a análise, alguém pencia manualmente, ele vai escolher um motivo. O motivo é mais documento maior que 90 dias, lá, mais antigo que 90 dias. E aquilo ali gera um esmaíilho, eh, É, não ia diferir do que a gente faria com a Iá, porque a ia ia marcar aquela mesma pendência na mesma análise e tal, mesmo step, o orquestrador e ouvir como ele já ouve hoje o que você tá falando que se tiver algum algum novo, talvez.

  
  

### **00:30:09**

  

**Renan Santos:** Então, o motivo novo é por motivo que a gente mapea,

**Marcelo Rodrigues (Marcelinho):** É, não é que eu não lembro se todas estão assim, se todas tiverem, realmente, não preciso alterar nada. Eu não lembro se todos os documentos têm essa opção aí independenciar.

**Renan Santos:** tá? Residência renda tem vistoria não, eu acho não. Vistoria tem também,

**Marcelo Rodrigues (Marcelinho):** Então é isso que a gente

**Renan Santos:** cara. Pistoria tem porque tem uma uma pendência de vídeo que o pessoal fez lá. Pistoria também faz isso. Só o de formalização hoje a gente nunca a gente não tem nenhuma pendência que vai pro cliente na de formalização. Tem pendências que vão pro comercial, mas acho que ele é o mesmo apeamento, né? Porque ele decide se vai gerar uma tarefa de comercial, se vai pro cliente, né?

**Marcelo Rodrigues (Marcelinho):** é só um detalhezinho,

**Renan Santos:** O problema boa.

**Marcelo Rodrigues (Marcelinho):** né? Nice.

**Renan Santos:** Acho que o de formalização seria um problema, tá? Porque o os outros três eles são um para um.

  
  

### **00:30:51**

  

**Renan Santos:** sempre é uma tarefa de backoffice para uma tarefa de customer. Eh, o de formalização não tem uma tarefa de customer de formalização. Se lá na etapa de formalização gerar uma pendência pro cliente que, enfim, vai para uma outra tarefa, a gente piada, tá? Só que de novo, hoje não existe tendência formalização. Acho que não é intuito da IA começar a criar, tá? Ela usaria os que já tem lá hoje us. Depois a gente adapta, né?

**Marcelo Rodrigues (Marcelinho):** É bem lembrado. M.

**Isabella Sakis:** Eu só ia perguntar se essas pendências elas vão gerar refluxos, porque atualmente eu não sei como é que tá, na verdade, mas até onde eu sabia, algumas pendências, alguns refluxos descartavam LG, né? E aí a nossa IA, ela não enxerga resultados desses steps de backoffice por enquanto. E aí a partir do momento que a gente for passar a lidar com esses refluxos, aí imagino que vai ter essa interação da nossa IA conseguir entender esse resultado e mandar pro cliente para ele refazer alguma coisa e isso vai paraa validação de novo.

  
  

### **00:31:54**

  

**Renan Santos:** Boa. A gente tem a nossa lista de pendências que aparece no backoffice. Ela vem de um recurso da Lap Analism. É uma lista de reasons lá. Eh, cada reason tem marcado nela lá, nessa, é numa tabela que a gente tem lá, nessa tabela, seria interno ou externo. Eh, e aí o orquestrador, oi, desculpa,

**Marcelo Rodrigues (Marcelinho):** Scart.

**Renan Santos:** card.

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** É, então a gente sabe, o orquestrador sabe o que que ele vai, o que eu te falo, o orquestrador é quem decide, né? Se se eu concluo o step e marco lá que a descarte, ele sabe que ele tem que descartar lá porque ele não vai gerar uma pendência. Se eu pegar um motivo que seja uma pendência interna, interna seria pro consultor fazer. Então tem casos em que a gente tem isso e tem casos que não. De formalização, tem casos de eh interno, que é basicamente uma tarefa nova de decisão assistida pro comercial. Eh, ou poderia ser para renda, por exemplo, para renda, não, para crédito, seria um exemplo.

  
  

### **00:32:46**

  

**Renan Santos:** Então, esses seriam os internos. Eh, só a formalização que tem hoje. Os outros três, sempre que é marcado o motivo interno, ele é descartado lá. E aí tem o motivo externo que acho que não é esse nome lá, mas seria custom, acho que o nome do motivo lá que aí é pro cliente. resolver. Nesse caso, o orquestrador gera a pendência pro cliente. Então, a Ia saber, é que a IA não precisa necessariamente saber a decisão, ela vai saber que surgiu um pending, vai ter uma step pending de novo lá. E aí a nessa step pending tem a formação do motivo. Esse motivo vai ter uma descrição lá nessa base. O que que a teria que fazer? Eh, pega step pending, verifica o ID do motivo, bate nessa base para pegar qual que é a descrição do motivo e essa descrição é que é o texto pro cliente, sabe? Então a gente não não coloca um texto que foi digitado no bec pro cliente. É sempre um texto pré-definido por motivos.

  
  

### **00:33:32**

  

**Renan Santos:** E esse texto a poderia usar para conversar com o cliente sobre o problema.

**Maria Moreira:** Ô Renan, tem um ponto que tem que ficar no radar que é sobre a pendência de vistoria. A gente falou lá no Inerson, que foi o que aconteceu com Autofim. Eh, basicamente a Autovist hoje, a versão V1, ela não permite que faça a pendência automática, né? Então, a gente teve que migrar pra versão V2 lá na em Altofim para que pudesse chamar o end point e pendenciar habilitando novas fotos no mesmo link da vistoria. Então a gente fez essa migração para Altofim agora, no final de setembro para comecinho de outubro. Tá rodando super bem. Quando o David fez o spike, ele também já fez para alto eco, já o esforço de implementação é baixo, mas tem que ficar no radar, porque hoje para pendar em autoe equity, a gente não conseguiria com a com a autovista, porque eles não têm habilitado na versão que vocês usam eh essa esse end point para solicitar novas fotos dentro da mesma vistoria.

**Renan Santos:** tá? Eh, a gente tem hoje funcionando refluxo, não sei como exatamente, tá?

  
  

### **00:34:47**

  

**Renan Santos:** Eu não cheguei a testáo,

**Marcelo Rodrigues (Marcelinho):** É que eu acho que a gente cria uma nova vistoria,

**Renan Santos:** mas

**Marcelo Rodrigues (Marcelinho):** né? Porque o step é novo, a gente não reabre algo existente, né?

**Renan Santos:** não tenho certeza, cara. Porque o que que a gente vai fazer? A gente vai bater num inspectrum para pegar a vistoria daquela lápis.

**Ronaldo Dias:** Eu

**Renan Santos:** E aí o não sei se o espectro de guarda, imagino qual que é o ID por lá, ele retornaria o mesmo. A não ser que ele já tenha essa inteligência de criar uma nova, sabe? Só que tá, se criar uma nova,

**Ronaldo Dias:** acho que ele porque lembra que tinha aquele bug

**Renan Santos:** o desculpa,

**Maria Moreira:** Vocês têm

**Ronaldo Dias:** que aparecia como concluída a vistoria no revelux?

**Renan Santos:** mas a gente corrigiu,

**Ronaldo Dias:** Mas será que não foi corrigido abrir uma nova?

**Renan Santos:** a gente não mexeu emectum para correção, cara. progressão só do nosso lado, eu acho.

**Maria Moreira:** Ja.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Eh,

  
  

### **00:35:34**

  

**Marcelo Rodrigues (Marcelinho):** acho que a gente precisa ver esse fluxo como é que funciona tecnicamente, porque assim, eu imaginei que ele simplesmente criava lá e aí como é um pending, ele não sabe se tá voltando ou não. E aí, se eu chamar aquele ind point de criação, eu imaginei que fosse sempre uma nova, mas eu não tenho certeza, precisaria olhar como funciona. M.

**Renan Santos:** mas acho que olhando para futuro, Maria, eu entendi que a ideia é usar essa versão nova mesmo, né? Por mais que o nosso funcione, a versão nova tem mais vantagens, né?

**Maria Moreira:** Isso não.

**Renan Santos:** e não tem custo adicional nem nada do tipo.

**Maria Moreira:** E é bem melhor, tá? É bem mais fluido. É só para ficar no radar de vocês e a gente vê como que faz quando chegar nessa etapa, porque vai ser o segundo agente que vai querer subir, né? E pendência em auto equity é um índice alto. H, mas a gente vai ter que sentar junto.

**Renan Santos:** E vocês fizeram integração direta com Autovision passando pelo Inspectrum, que é o nosso sistema interno.

  
  

### **00:36:22**

  

**Maria Moreira:** Inspection.

**Renan Santos:** Então a gente é fácil da gente reaproveitar porque a gente também usa o spequilo para mudar, né?

**Maria Moreira:** Isso.

**Renan Santos:** Se quiserem também fazer o ner e mudar, sem problema.

**Maria Moreira:** Я

**Mateus Malvar:** Teoricamente é só via feature flag, porque é tudo flagueado pelo pur inspection, sabe? Então é só testar mesmo para ver se não vai quebrar nada assim, até experiência e tal.

**Renan Santos:** Uhum.

**Mateus Malvar:** Yeah.

**Marcelo Rodrigues (Marcelinho):** código é o mesmo, né?

**Renan Santos:** É, a Maria comentou que a experiência mudava algumas coisas, né, também.

**Maria Moreira:** vantagem é que a experiência desse coloca aquela fotinha orientando onde a pessoa encaixar o veículo, né? Então, se eu tenho a foto da traseira, eles têm tipo uma marca d'água ajudando o usuário a encaixar. Se eu tenho a fronte com lateral, eles também tem uma marca d'água que tenta enquadrar o carro e o sinal de GPS ele tem uma precisão melhor do que o da ano anterior, que acho que aqui não vai ser tão importante, mas para outro fim. Eh, mas tem essa vantagem ali de experiência que pode ser que reduza até o o índice de refluxo, porque o usuário vai passar a mandar fotos mais enquadradas, né?

  
  

### **00:37:30**

  

**Renan Santos:** Boa. É, até hoje a gente teve teve uma trete sobre isso, né, que eu falei que, tipo assim, olhando para roadmap, a gente provavelmente não vai conseguir encaixar, fazer isso agora. Eh, mas se a gente vê que tem uma melhoria de de conversão, pode ajudar com conversão e tal, são coisas que a gente consegue tentar encaixar ali, tá, essas alterações, só que de roadmap a gente tá fechado para Q4. Isso é um pouco difícil de colocar alguma coisa a mais. Eh, postergando lá pro final. No caso da IA, ela consegue usar a versão atual da ou teria que ser essa nova?

**Maria Moreira:** consegue. O problema é que não consegue pendar, né, para solicitar fotos adicionais. E é ruim, é só a experiência do cliente. A gente poderia, tipo, só aprovar ou reprovar. Se houver pendência continua transbordando pra mesa, porque hoje como funciona? Se tem pendência na vistoria, a mesa acessa o site da Autovist manualmente, vai lá e pede novas fotos pro cliente ou um ou um vídeo, né? E aí dispara esse link, o comercial pega o link e envia pro pro cliente quando há pendência.

  
  

### **00:38:36**

  

**Maria Moreira:** É só essa fricção mesmo que não consegue resolver a não dependência da mesa. Então, se a gente não migrar para V2, tudo que for pendente, por mais que a IA diga que é pendente, ainda vai precisar de um ser humano ir lá no portal para habilitar.

**Renan Santos:** Tá, eu vou alinhar com a tática porque pelo que você comentou parece que o nosso já não funciona hoje, tá? Porque eu acho que a gente não cria. a link novo. Eh, eh, pode acontecer a gente, sei lá, a gente gera uma pendência e o cliente vê a mesma tela da autovista, que é aquela de conclusão lá falando: "Ah, só falta de barriadas e não consegue fazer nada". Pode, pode, pode ser que aconteça isso ali, tá? Eh, mas eu vou confirmar ali porque eu não acho que a gente gera um link novo, não lembro agora. Não tenho certeza.

**Maria Moreira:** das entrevistas que a gente fez com os analistas, não gera link novo. Eles habilitam o pedido na no link antigo das fotos adicionais,

**Renan Santos:** Ah, tá.

  
  

### **00:39:28**

  

**Maria Moreira:** do vídeo adicional.

**Renan Santos:** É porque a IA não consegue,

**Maria Moreira:** E aí,

**Renan Santos:** não tem point para IA fazer isso sozinha,

**Maria Moreira:** isso,

**Renan Santos:** tá boa.

**Maria Moreira:** exato.

**Renan Santos:** Então é no mesmo link, só que a IA não consegue fazer, né,

**Maria Moreira:** Да.

**Renan Santos:** pô. É, acho que para começar, então, se a gente não conseguir priorizar, vocês podem marcar GRON para esses casos de pendência. Aí cai para para é cai para análise manual e na manual eles conseguiriam fazer boa.

**Mateus Malvar:** Boa. Eu só vou voltar no ponto anterior que é o tem coisas fundacionais para fazer, né? Eh, e aí como que a gente consegue se organizar do ponto de vista tanto de cronograma quanto do do roadmap, assim, que aí por isso que eu tava querendo a a Tati aqui para ver se seria possível a gente priorizar isso de algumas forma, tá?

**Renan Santos:** Deixa eu pegar aqui a gente com a fotinha tá mais fácil olhar. É o que a gente tinha falado disso aqui, né, que você tá comentando, a gente tem essa alteração no Tch Lose, na Lap, no CRM Bridge, eh, pra primeira semana, que seria, entendi, essa, né, que você falou, nessa semana vocês fariam esse shadow mode, né, e pra próxima faria esse restante aqui.

  
  

### **00:40:53**

  

**Renan Santos:** É isso?

**Mateus Malvar:** É, o Shadow não me preocupa, né? Eh,

**Renan Santos:** Sim, ele é fácil.

**Mateus Malvar:** porque a gente já faz ali, eu acho que é tranquilo, né, Marcelinho, que fazer o winner seing ali, até porque também vai ser um só uma solicitação esquecer, então eh não tende a dar nenhum tipo de problema. Agora,

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Mateus Malvar:** pensando ali na V2, que é quando a gente começar a retornar eh aprovado, reprovado e pendência, eh, e aí me preocupa mais, porque são muitas coisas, né, que é autoequitance, aí tem na LAP e até no CRM Bridge. Talvez esse seja um menor dos problemas.

**Renan Santos:** OM bridge, cara, a gente consegue fazer em Jools, tá? Eu consigo priorizar lá. É, o sistema já já mexe mesmo. Então é mais rápido pro time fazer ali e lá é mais fácil de encaixar backlog, tá?

**Mateus Malvar:** อ

**Renan Santos:** Tem orquestration, então dá para fazer ele tranquilo. O da LAP varia conforme o momento. Se for já essa semana, por exemplo, a gente pode tentar encaixar com alguém aqui, tá?

  
  

### **00:42:03**

  

**Renan Santos:** Alteração, foi o que eu falei, ela não é tão complexa ali, mas é mais a decisão mesmo, né? Se se o que a gente se se a questão aqui do Enum funcionar já é simples, a gente já tem ele funcional, se ele só atualizar e ele funciona. Se ele não for dessa forma, aí a gente tem que fazer essa adaptação, mas também não parece ser algo complicado. Acho que é mais difícil definir o como tem que funcionar do que aplicar mesmo, sabe? Por isso que eu comentei que é o refinamento que acho que vai responder pra gente ali, tipo, se é algo que tem que ser feito por nós ou se é tranquilo de fazer o o innerce, tá? E o do Elon, eu falei, isso aqui é mais difícil da gente cachar porque a entrega é um que é um pouco maior, né? Alteração, a gente consegue apoiar ali com refinamento, com eh enfim revisão, tal.

**Mateus Malvar:** Boa. E esse refinamento vocês vão puxar essa semana? Semana que vem?

**Renan Santos:** Você

**Marcelo Rodrigues (Marcelinho):** Eu já tava fazendo aqui, que não tive tempo mesmo de finalizar, mas eu vou ver se eu consigo já pelo menos fechar hoje ali a solução, né?

  
  

### **00:43:02**

  

**Marcelo Rodrigues (Marcelinho):** Acho que hoje tem bastante reunião, mas acho que amanhã ali de manhã dá para fechar.

**Renan Santos:** tá incluindo as três nessa refinamento, Marc?

**Marcelo Rodrigues (Marcelinho):** Eu acho que é mais a é o que mais pega, eu acho que é aquela V2 ali, ó. A, é tipo, aliás, o É, pera aí, agora eu fiquei confuso com a com as entregas. Tem entrega shadow mold V0V1, isso que eu não tinha entendido bem.

**Renan Santos:** Ignora o show do Mic, cara. É esses três blocos de baixo.

**Marcelo Rodrigues (Marcelinho):** Então essa do autoap, isso breeder aí. Aí eu não sei, acho que teria que ver mais com o pessoal lá, né, Угу.

**Renan Santos:** O CRM Bridge é tranquilo para fazer, cara. O ponto é que eh ele só pode ser feito depois, né? Depois não, né? Ele tem que ser feito junto, mas ele tem dependência. Ele precisa que esse evento passa a existir, que ele não existe hoje da Lap. E a regra, eu não posso mudar essa regra hoje porque hoje não é assim que funciona, né?

  
  

### **00:43:57**

  

**Renan Santos:** Então é por isso que eu falei, acho que vale incluir ele também no bolo do refinamento ali, mas quem puxa o desenvolvimento pode ser o time, tá? É só porque eles têm dependência. Não dá para, não dá para eu adiantar, não dá para ti pro time fazer agora, porque agora não funciona ainda. Das definições dos outros das outras modificações.

**Marcelo Rodrigues (Marcelinho):** Entendi. É, a minha principal preocupação é aquilo que a gente tinha conversado ali com Enum ali, como que deriva essa parte. Eu acho que esse é o é o mais crítico, né? É o maior ponto ali, mas eu posso englobar esses outros aí.

**Renan Santos:** É

**Mateus Malvar:** Boa. Só aí também alinhando, é que semana que vem, igual eu falei, a gente já quer subir pelo menos a parte do shadow, eh, para liberar e se e se precisar a gente já olhar para isso, tá? Pra gente conseguir evoluir paraa aprovação e rejeição logo na sequência, assim. E aí é só vocêes falarem: "Ah, conseguimos, não conseguimos, que a gente se planeja aqui para ajustar".

  
  

### **00:44:54**

  

**Mateus Malvar:** E aí a gente vai conversando, né? com um time, eh, é de orquestração, né? Ou no caso de que vai mexer no CRM Bridge,

**Marcelo Rodrigues (Marcelinho):** Eu

**Mateus Malvar:** porque é um independente do outro. E só para melhorar ainda o cenário, é semana que vem é minha última semana que eu entro de férias. Então, eh, a ideia é deixar tudo organizado para para ficar bem fácil assim o caminho.

**Renan Santos:** M.

**Marcelo Rodrigues (Marcelinho):** também tô entrando de férias. Quinta-feira às 3 horas eu já eu tenho que sair. Aí a semana que vem eu tô de férias. Por isso que eu tô correndo também com as coisas aqui pra gente já fechar logo.

**Maria Moreira:** Como vocês são do staff, né, Marcelino, vocês tm um mega brain também, aí vocês dois se juntam, ó, e dá certo até quinta-feira, todo mundo concluído.

**Marcelo Rodrigues (Marcelinho):** Trazinto o Renato aí. Renato, dá uma ajuda aí.

**Renan Santos:** É,

**Mateus Malvar:** M. Yeah.

**Renan Santos:** acho que eu acho que o foco é refinamento mesmo,

  
  

### **00:45:52**

  

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** tá? eh ver o esforço que a gente teria nessas demandas. Vocês vão ver depois. Acho que isso é importante ter os dois aí que tão com mais contexto e tal, eh, do que passar esse contexto para depois. Uma vez a gente definido ali certinho o que que tem que ser feito, o time consegue puxar aqui também, ajudar. Eh, tem só uma coisa que eu vou levantar a dúvida de negócio aqui, tá? Que é esse item de CRM Gade, mas del lá com Eu não tenho certeza se eu não quero que vá paraa Zorra. eh as análises que a faz, se eu quero levar só o que o humano faz, pode ser que eu queira que fique lá na Zoro também. Eh, só que marcado que foi uma maná que fez, então não tenho certeza que que o área de negócio vai querer em relação a isso, tá? Eh, não sei se vocês conversaram, Maria, sobre isso emofim, como é que foi, mas

**Maria Moreira:** O que a gente tá fazendo eh em Altofim foi a gente criou os dashes pro time paraa operação, né, e pra área de negócio nas tabelas de eventos e e aí não precisa refletir nenhum dado de lá.

  
  

### **00:46:50**

  

**Maria Moreira:** a gente não tá puxando os dados da Zorro, por exemplo. Então lá a gente tá indo só o que é realmente pro analista. E aí as métricas fizemos a parte

**Renan Santos:** aí eles eles olham na zorra, então só o que caiu pro de fato e tem um separado para ver o que já fez. Tá boa.

**Maria Moreira:** isso é porque para eles o mais importante é a

**Renan Santos:** Então seria o que tá aqui mesmo.

**Maria Moreira:** métrica e aí a métrica de lead time e de decisões, etc. E tudo isso já fica em um dash. Então eles estão consumindo de lá.

**Renan Santos:** Pô, fechou. Então beleza. Que foco em refim. Marcin, se precisar de ajuda, a gente vê alguém também para apoiar ali ou outro tema que você queira que a gente delegue para você focar nesse, a gente vê alguém ali para te para te apoiar e para tentar fechar, tá? A gente tem agenda de refim aqui nas segundas, que inclusive é agora e na quarta. Se essa de quarta-feira for um horário bom para vocês, acho que é quartas duas, tá?

  
  

### **00:47:43**

  

**Renan Santos:** A gente posso pode usar o nosso refim ali para falar desse assunto, porque acho que a gente não tem outra agenda da, tá? A gente só tem essa na semana. Então não tenho desculpa. Aí fica a critério de Malvar,Marcelinho quando a gente finalizar o que for refinamento, se quiserem algo sim, né? A gente tem essa agenda. Senão puxa uma parte da

**Marcelo Rodrigues (Marcelinho):** É, é, acho que assim, dá para automatizar bastante, tá? É, soltando com a IA aqui, ele ela vai vendo o código, eu vou rebatendo ali o que tá errado, que não. É, é assim que é o refinamento agora, por isso que dá para fazer muita coisa em paralelo.

**Renan Santos:** Sim.

**Marcelo Rodrigues (Marcelinho):** Mas aí eu só queria adivinhar depois, vou te puxar aí no pra gente conversar certinho, entender melhor o as entregas, né? Como é que a gente faz ali V0, V1, esses detalhes e ativar.

**Renan Santos:** É assim,

**Mateus Malvar:** Perfeito.

**Renan Santos:** eu coloquei, eu coloquei versão, mas eu até falei que Movara Lite não é que é em ordem,

  
  

### **00:48:31**

  

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Renan Santos:** tá? São entregas separadas, não precisa necessariamente ser em ordem. Esse acionar via 10, se eles se já tiver disponível antes da gente começar os outros, beleza? Vamos dizer que amanhã eles já disponibilizam, já daria para fazer do zero,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** já v zero ser com 10, por exemplo.

**Marcelo Rodrigues (Marcelinho):** Sim.

**Renan Santos:** Então é mais por isso,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** tá? A gente separou só entregas diferentes, mas não que seja em ordem mesmo,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** tá?

**Marcelo Rodrigues (Marcelinho):** tá.

**Renan Santos:** Então não precisa se preocupar, gente. É o que o Malvarfalou, pode ser que a gente faça V2 no lugar da V1.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Então só o shadow mode V0 que acho que é certeza que ele vai começar assim para ficar já funcionando em paralelo enquanto você tá desenvolvendo o restante, né?

**Marcelo Rodrigues (Marcelinho):** Então, beleza.

**Renan Santos:** Chamos.

**Mateus Malvar:** Perfeito. Valeu,

**Maria Moreira:** Obrigada,

**Mateus Malvar:** gente.

**Maria Moreira:** pessoal.

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Beatriz Sanches Da Silva:** Valeu pessoal.

**Marcelo Rodrigues (Marcelinho):** pessoal.

**Ronaldo Dias:** Valeu,

**Renan Santos:** Valeu,

**Victor Hugo Moreira De Souza:** Valeu,

**Ronaldo Dias:** pessoal.

**Victor Hugo Moreira De Souza:** gente.

**Marcelo Rodrigues (Marcelinho):** M.

**Isabella Sakis:** Ле.

**Yara Sampaio:** Oi, tudo bom? Malvar e era só pra gente ver aquela questão lá que eu coloquei pro

**Mateus Malvar:** Certo.

**Yara Sampaio:** Fred aí o o de push. Não sei se já tá implementado.

  
  

### **A transcrição foi encerrada após 00:49:35**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr