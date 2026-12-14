# **ð Observações**  

 out. 30, 2026

## **FUP semanal - Aprofundamento projeto Kanastra-Creditas**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com) [Erica De Goes Stols](mailto:erica.stols@creditas.com) <thiago.caetano@kanastra.com.br> [Maria Cazorla](mailto:maria.cazorla@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Lucas Giampietri](mailto:lucas.giampietri@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Rafael Macedo](mailto:rafael.macedo@creditas.com) <manuel.netto@kanastra.com.br> <daniel.bastos@kanastra.com.br> [~~Kaique Alves~~](mailto:kaique.alves@creditas.com) [~~Marcos Masuchi~~](mailto:marcos.masuchi@creditas.com)

Anexos [FUP semanal - Aprofundamento projeto Kanastra-Creditas](https://calendar.google.com/calendar/event?eid=bzJyODA0bzY5ZGJxMjN0NnU0NGtvM2kzcjJfMjAyNjEwMzBUMTczMDAwWiBlcmljYS5zdG9sc0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?usp=drive_web&tab=t.z6mv234qlhcy) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1hazCtmYQXTtJlLyYRX6pwRCBNR50VvIp9mAEB1jsw40/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Validação de contratos com status de migração e cronogramas ajustados via debates técnicos.  
  
**Validação de Contratos Vencidos**  
Bloqueios em requisições de contratos foram isolados no sistema interno. Validador operou normalmente após correções.  
  
**Cronograma de Migração**  
Migração do fundo Tempos 2 foi adiada para evitar riscos. Equipe avaliou dependências operacionais.  
  
**Ajustes de Webhooks**  
Problemas de volumetria em webhooks exigem aumento de capacidade. Cessão de vendas com Probank necessita alertas automatizados.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Definição da data de migração do Auto 10** A data para a migração do Auto 10 foi debatida, ficando pendente de reavaliação na quarta-feira para definição entre quinta-feira ou o dia 9.

  

## **Alinhada**

  - **Cronograma de migração do Tempos 2** Ficou acordado entre as equipes que a migração do fundo Tempos 2 será realizada na terça-feira.
  - **Fluxo de acatamento do bbank para sessões de venda** Estabeleceu-se que a baixa de sessões de venda no estoque do fundo dependerá do acatamento prévio pelo bbank, com acompanhamento de alertas operacionais.

  
  

### **Próximas etapas**

  - \[Thiago Caetano\] Obter histórico: Obter com o Rafa o histórico dos 6 ou 7 contratos remanescentes do Tempos 3 para viabilizar a migração do fundo Tempos 2.
  - \[The group\] Migrar Tempos 2: Realizar a migração do fundo Tempos 2 na terça-feira.
  - \[Thiago Caetano\] Mobilizar suporte: Mobilizar mais uma pessoa da equipe técnica para dar suporte durante o processo de migração do Tempos 2, dado que o Adriano estará de férias.
  - \[Elisa Basbaum De Souza Vieira\] Avaliar migração: Avaliar na quarta-feira se a migração do Auto 10 deve ocorrer na quinta-feira ou ser postergada para o dia 9.
  - \[Thiago Caetano\] Ajustar Webhooks: Revisar o limitador de taxa e capacidade de processamento dos webhooks para garantir que os retornos de baixa não sejam perdidos por sobrecarga.
  - \[Fabio Margulies\] Cobrar Bbank: Cobrar a Simone e o time da Bbank para garantir que as sessões de venda sejam acatadas na CERC, evitando problemas no estoque do fundo.

  
  

### **Detalhes**

**\*\*Validação de Contratos Vencidos e Investigação de Travamentos no Sistema\*\***: Thiago Caetano levantou um problema de comunicação em canal de chat onde participantes não encontravam requisições de contratos no serviço de recebimento de dados (receiver) ([00:00:00](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.m5x65zoyr0p0)). Elisa Basbaum De Souza Vieira investigou com Laess para verificar se o sistema interno havia bloqueado as mensagens, enquanto Thiago Caetano confirmou que o validador de contratos vencidos estava desativado e parametrizado para receber dados na API ([00:01:09](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.p9nhfw3fgm4t)). Após verificação, constatou-se que o bloqueio ocorreu no sistema interno gerenciado por Elisa Basbaum De Souza Vieira, visto que o barramento do receiver estava operando normalmente ([00:01:56](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.rw8krp92rpac)). A conclusão foi garantir o funcionamento adequado para as sessões de contratos vencidos realizadas a cada quatro dias ([00:02:28](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.ahcjtm3d57de)).

-----

**\*\*Prontidão da Plataforma e Esforços de Migração\*\***: Ana Lucia externou forte insatisfação com a afirmação de que a plataforma estaria 100% pronta para a migração, relatando diversos problemas diários de integração, como venda de ativos, correções de bugs em conjunto e conexões pendentes com a Angar. Ana Lucia destacou que as equipes trabalharam em finais de semana e no período noturno para cumprir os prazos acordados, enfrentando confusões de cronograma no retorno de feriado com a equipe da Kanastra ([00:03:35](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.4uy5jmhlotwr)) ([00:05:41](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.ogn6xhkjcwk3)). Em resposta, Thiago Caetano reconheceu a frustração, pontuando que as datas foram estendidas desde agosto devido a desenvolvimentos paralelos e que a versão inicial (V1) previa melhorias posteriores (V2) alinhadas desde o início do projeto ([00:04:35](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.j6rvx7et2ogj)).

-----

**\*\*Análise de Riscos e Cronograma da Migração do Fundo Tempos 2\*\***: Thiago Caetano detalhou o processo de migração do fundo Tempos 2, programado para o período pós-operacional, que exige a transferência de todo o histórico de bases por meio de scripts de validação ([00:06:48](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.k77ocjmssyoy)). Embora o fundo Tempos 4 tenha tido ajustes rápidos, o Tempos 2 apresentou um volume expressivo de erros inesperados que atrasaram a conclusão das análises para a manhã daquele dia. Thiago Caetano argumentou que não se sentia confortável em realizar o tombamento entre os dias 28 e 30 devido ao risco de impactar a cadeia de fundos da Creditas e os balanços corporativos, decidindo com o grupo transferir a migração para a próxima terça-feira ([00:08:02](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.ia4s3857bghj)) ([00:11:23](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.2wzk2nyncm76)). Para mitigar o problema, identificou-se que 95% das parcelas duplicadas em estoque foram conciliadas, restando apenas seis ou sete contratos legados do Tempos 3 sem histórico de baixas, cuja solução será obtida com o auxílio de Rafa e Luiz até terça-feira ou tratada manualmente no sistema novo após o tombamento ([00:09:18](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.bplz4k3el7r6)).

-----

**\*\*Cronograma, Dependências da Angar e Suporte Técnico para o Auto 10\*\***: Ana Lucia e Fabio Margulies discutiram a dependência dos testes ponta a ponta da Angar para a migração do fundo Auto 10 ([00:11:23](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.2wzk2nyncm76)) ([00:14:28](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.1xqcnhpx8ghr)). Inicialmente prevista para quarta-feira, a data foi questionada por Elisa Basbaum De Souza Vieira por coincidir muito próximo ao Tempos 2, sugerindo o adiamento para quinta-feira ou sexta-feira. Adicionalmente, Elisa Basbaum De Souza Vieira manifestou forte preocupação com a ausência do colaborador Adriano, que estará de férias na semana crítica, deixando apenas Ítalo e outros membros como Morais e Pascoal para prestar suporte ([00:12:18](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.re0a8yvunapn)) ([00:13:47](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.lj7u25qmj12s)). Diante disso, Thiago Caetano comprometeu-se a solicitar que Gustavo e Neto mobilizem mais uma pessoa de apoio, enquanto Fabio Margulies sugeriu flexibilizar a data do Auto 10 para a segunda-feira seguinte (dia 9) para mitigar riscos operacionais ([00:13:02](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.8lnqlzl1hfbb)).

-----

**\*\*Problemas de Retorno de Webhooks e Limitação de Processamento de Baixas\*\***: Elisa Basbaum De Souza Vieira apontou um problema crítico de volumetria em que os retornos de baixa e conciliação (como os de vendas e pagamentos) não estão sendo totalmente entregues via webhooks, gerando divergências onde o sistema de uma ponta consta como liquidado, mas o retorno não chega na outra ponta ([00:15:24](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.4ogocq5yr2w)). A causa foi atribuída por Ítalo a limitadores de taxa (rate limit) de tempo ou volume configurados para evitar sobrecarga de mensagens. Elisa Basbaum De Souza Vieira argumentou contra a necessidade de ajustes manuais temporários, exigindo que a capacidade seja permanentemente aumentada para evitar monitoramento operacional constante ([00:17:34](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.voj1dtayxc6a)). Sobre a conciliação por TED, discutiu-se a possibilidade de envio em lote versus envio unitário com uso de status específicos de webhook, ficando acordado que a equipe estudará o esforço de desenvolvimento adequado para a automação via Pix posteriormente ([00:18:24](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.lb53qit2w2qx)).

-----

**\*\*Fluxo de Cessão de Vendas com o Probank e Ações Preventivas\*\***: Thiago Caetano apresentou um ponto crítico sobre o novo sistema de cessão de vendas que impacta o Probank, explicando que a baixa no estoque do fundo só ocorre se o Probank acatar a cessão diretamente na CERC, diferentemente do sistema antigo que permitia aprovações manuais independentes. A falta de acatamento pode gerar acúmulo de itens inválidos difíceis de rastrear no fundo ([00:20:10](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.cr3q342mf3h5)). Para mitigar esse risco, Fabio Margulies comprometeu-se a contatar Simone, Alê e suas equipes, sugerindo também a criação de um agente automatizado no Cloud para enviar alertas no Slack sobre sessões pendentes de acatamento, além de estabelecer uma rotina diária às 17h para garantir a aprovação de todas as operações antes que ocorram problemas ([00:21:10](https://docs.google.com/document/d/1lANMyS1ShcgpCzX4WUaSOX8jN8CxENEFmZLep-CKk9c/edit?ouid=108913238464406425154#heading=h.2c12lh7pr8l)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Q_k4tbICzFTt4HCm6CkuDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=longer&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 30, 2026

## **FUP semanal - Aprofundamento projeto Kanastra-Creditas - Transcrição**

### **00:00:00**

  

**Fabio Margulies:** Ó lá, estamos alinhado na luz.

**Ana Lucia:** pega no verde. Tinha isso, né?

**Elisa Basbaum De Souza Vieira:** Gente, meu meu Google tá tão travado, eu tô tentando trocar o Gemini aqui para português, ó. Acho que foi ele.

**Thiago Caetano:** Tô vendo,

**Elisa Basbaum De Souza Vieira:** Eu não tô conseguindo abrir.

**Thiago Caetano:** tô vendo aqui. Ja.

**Elisa Basbaum De Souza Vieira:** É, o chat não tá carregando para mim. Às vezes eu mando reação, não aparece. Já reiniciei o computador. Não sei o que tá acontecendo, mas acho que eu consegui mudar.

**Thiago Caetano:** Eu

**Fabio Margulies:** Mas vai entrar mais alguém aí?

**Thiago Caetano:** perguntei aqui,

**Fabio Margulies:** Ah, tá.

**Thiago Caetano:** mas se quiser ir adiantando, tranquilo. Eu tenho um ponto aqui que eu queria adiantar, coisa rápida, tá? Enquanto o pessoal entra em um assunto paralelo. Eu, você viu o que eu respondi lá no canal? O pessoal não achou eh aquelas requisições desses contratos hoje no receiver aqui, que é nosso serviço de recebimento dos dados.

  
  

### **00:01:09**

  

**Thiago Caetano:** Eu queria entender com vocês se vocês mandaram isso hoje ou se essas mensagens que a Carol mandou é algo

**Elisa Basbaum De Souza Vieira:** Ó,

**Thiago Caetano:** antigo da

**Elisa Basbaum De Souza Vieira:** calma. Qual delas? É, qual dos assuntos sobre o quê?

**Thiago Caetano:** sessão da da sessão ali que a gente tava discutindo no canal.

**Elisa Basbaum De Souza Vieira:** Ah, é a sessão. Então, mandaram oi. Então, eu tô vendo com eu pedi pro Laess ver aqui se não foi o nosso sistema. não bloqueou antes. De qualquer forma, eu acho que é bom ver do lado de vocês, porque se a gente desbloquei para passar para ver se você não vai bloquear aí também a gente tá tentando ceder o contato vencido, né?

**Thiago Caetano:** É, aqui eu já verifiquei. A gente tá com o validador de contrato vencido desligado já. E a gente já está ativado também, já estava, tá, parametrizado para receber, conseguir receber na PI contrato vencido.

  
  

### **00:01:56**

  

**Elisa Basbaum De Souza Vieira:** Ah,

**Thiago Caetano:** Tinha dois,

**Elisa Basbaum De Souza Vieira:** então tá.

**Thiago Caetano:** tinha dois momentos de barramento e os dois já estão OK, tá?

**Elisa Basbaum De Souza Vieira:** Não, então acho que a trava aqui, ela tá vendo é do nosso lado. O S já tava tirando aqui. Então, aí deve funcionar então. Beleza.

**Thiago Caetano:** ajudar.

**Elisa Basbaum De Souza Vieira:** Porque se você não viu aí é porque nem passou por aqui. Eu acho que o nosso sistema que falou não, não pode fazer.

**Thiago Caetano:** Ah, aquelas mensagens que a Carol mandou,

**Elisa Basbaum De Souza Vieira:** Eu

**Thiago Caetano:** tipo, o retorno, aquilo lá não é da nossa PI para vocês? Tipo, isso é algo do sistema interno de vocês?

**Elisa Basbaum De Souza Vieira:** não sei dizer, ela pegou isso no nosso sistema, mas eu não sei se foi a nossa que falou, se foi o de vocês,

**Thiago Caetano:** Ah,

**Elisa Basbaum De Souza Vieira:** mas acredito que já que você não viu nada aí,

  
  

### **00:02:28**

  

**Thiago Caetano:** tá.

**Elisa Basbaum De Souza Vieira:** provavelmente foi o nosso.

**Thiago Caetano:** É, não. Beleza.

**Elisa Basbaum De Souza Vieira:** Pode ser.

**Thiago Caetano:** Tá claro agora para mim. É isso que eu estranhei, sabe?

**Elisa Basbaum De Souza Vieira:** Uhum. Não, mas acho que foi o nosso. Mas aí também era bom ela ter perguntado para garantir, porque vai eh o tempo os quatro a gente faz sessão de contato vencido, né? Então é bom já garantir que funciona.

**Thiago Caetano:** Boa. Beleza.

**Elisa Basbaum De Souza Vieira:** Então tá bom.

**Ana Lucia:** Ô, Thiago, o Neto vai entrar.

**Thiago Caetano:** Não, acabei de falar com ele. Ele me ligou aqui agora.

**pedro nogueira:** Yeah.

**Thiago Caetano:** Mas se tiver algum assunto que você queria tratar com diretamente, pode passar para mim, então não tem problema não. Eu falo com ele aqui no paralelo depois.

**Ana Lucia:** Acho que era só terminar aquele ponto que eu trouxe ali. Eh, acho que só para externalizar, né? A gente tem sido cobrado até por vocês para migração, que a gente até tinha questão de agosto, aí a gente teve que renegociar essa data e etc.

  
  

### **00:03:35**

  

**Ana Lucia:** Tem vários pontos na integração que não estavam prontos. conexão com angar, venda de ativos, vários pontinhos aí no dia a dia que a gente tá pegando. Então assim, eu não considero como verdadeira a afirmação de que a plataforma estava pronta pra gente plugar, mas a gente fez todo o esforço do nosso lado. Os times se esforçaram muito. Meus times já trabalharam alguns finais de semana. Semana passada eles trabalharam à noite, final de semana, pra gente conseguir manter o compromisso de data que a gente passou para vocês, porque a data que a gente se comprometeu com vocês, todas as datas a gente seguiu. Você tava de férias quando a gente começou o rollout e ali a a gente já tava meio confuso porque a gente já tinha uma data acordada ali de na volta do feriado começar o rollout eh há muito tempo e o time da Kanastra parecia que não tinha ciência dessa data que a gente tinha. acordado e a galera se batendo. Aí essa semana a gente sabe que a gente tinha o nosso maior desafio que é o tempos dois.

  
  

### **00:04:35**

  

**Ana Lucia:** Todos nós sabemos, né? Creditas e Kanastra que seria o nosso maior desafio. Entendo que problemas acontecem, trabalho tempo suficiente na tecnologia para saber que nem tudo sai como planejado, mas a gente atrasar da terça-feira dessa semana paraa terça-feira da semana que vem foi bem fora do que a gente planejou. E aí, o que eu queria entender, terça-feira tá garantido ou a gente ainda tem risco de na semana que vem a gente não conseguir começar a migração

**Aurelio Saraiva:** Yes.

**Ana Lucia:** no tempo os dois?

**Thiago Caetano:** Boa. Eh, antes de responder sua resposta, eu vou dar um pouco mais de contexto dos porquês, né, que é o que eu tinha passado para Elí ali antes, para você entender um pouco mais. E eu entendo sua frustração, tá, na Lu? Mas assim, eu concordo com o que você disse, né? combinado era lá em agosto. A gente veio, né, eh, estendendo essa data a partir dos desenvolvimentos que foram feitos, sendo feitos tanto do nosso lado quanto do lado de vocês. Agora sobre os pontos que você trouxe, a plataforma não estava pronta para a gente plugar, eu queria entender um pouco mais assim, que que você sentiu que não tava pronto do porque assim

  
  

### **00:05:41**

  

**Ana Lucia:** Não, não tava, não tava, Thiago. A gente não tinha venda de ativo. A gente tem bugs que a gente tá corrigindo agora com vocês. A gente afirmar que ela tava 100%. Questão com a Angar, a gente pegou no meio do caminho. Vocês estão assim, pronto. Eu não considero. Eu considero que sim, vocês tinham uma plataforma, mas que 100% pronta, que era só a gente plugar e que tudo ia se resolver. Acho que era uma afirmação muito forte. uma plataforma que é uma V1 que teria que evoluir no momento que a gente plugasse, sim, mas ela pronta, pronta, ela não estava.

**Thiago Caetano:** assim, eh, mas a gente falou isso, né? Ao longo do caminho a gente veio falando, estamos trabalhando em cima de venda de ativo, estamos trabalhando em cima dos retornos da CERC, né? Então, e eu não entendi muito bem como que você quis dizer que não estava pronto. E teve várias coisas lá no começo da reestruturação que Fábio, Rafael, a gente comentou, cara, no primeiro momento vai ser dessa maneira, mas sim, concordo com você que tem que ter melhorias na plataforma e isso a gente vai ficar muito em cima para garantir que seja feito.

  
  

### **00:06:48**

  

**Thiago Caetano:** É, e a gente falou, cara, no primeiro momento, para ser de forma mais rápida, vamos migrar, os fluxos estão desse jeito, mas tem a V2 da migração, que são as melhorias pós migração, tá? Tipo, isso esteve combinado desde o começo aqui do do projeto, tá? Eh, então vamos lá falando sobre tempos dois. Um estava eh, se eu não me engano, planejado para dia 20 e 27, né? 27. No dia 27, e a migração ela tem que acontecer, eh, pós horário, né, operacional, como a gente já comentou com vocês. No dia 27 a gente começou a migração, foi o que eu levei do ponto no dia 28 da reunião, tá? No meio do processo, até te dando um pouco mais de visibilidade como é que funciona, a gente tem que fazer a migração de todo o histórico das nossas bases, do sistema antigo pro sistema novo, tá? E essa migração do histórico, ela feita via um script, né? Aí eu já não sei tanto do detalhe, onde ele faz várias validações dentro do estoque para que não ocorra problemas futuros na nova plataforma.

  
  

### **00:08:02**

  

**Thiago Caetano:** Nessas validações Auto 11 Tempos 4, as que ocorreram foi rápido o ajuste, tá? Era algumas desconciliação interna que a gente tinha que a gente conseguiu resolver rapidamente no mesmo dia do tombamento. Eh, do Tempos dois teve muito erro, que é o que eu já esperava, tá? que é o que eu comentei com a Elisa, eu já esperava que ia dar muito erro. Eh, só que teve vários erros que não teve nos outros fundos que a gente eh tava entendendo o que era primeiro, né? E depois que a gente conseguiu entender o que eram os erros, a gente partiu paraa análise em cima desses erros. E cara, eu não consegui, nós não conseguimos, né, no dia 28 finalizar as análises, né, eu consegui hoje pela manhã finalizar essas análises e eu não me sinto confortável em migrar a um fundo no dia 28, 29 ou 30 perto do tombamento do mês, onde eu vou eh assim, eu vou impactar toda a cadeia Creditas dos fundos, né? tempos é o fundo mais de baixo e eu posso correr um alto risco aqui de atrasar os balanços, tanto dos fundos do abertos ao mercado, quanto o balanço do Spirit aí para vocês fechar o balanço da empresa, que é algo que a gente tem, cara, de forma eh fiel em cumprir esse prazo aí com o time de vocês.

  
  

### **00:09:18**

  

**Thiago Caetano:** Eh,

**Fabio Margulies:** que a gente consegue tombar.

**Thiago Caetano:** boa, tá marcado para terça-feira, tá, Fábio. Eu consegui finalizar a análise hoje de manhã e os ajustes que precisavam ser feito. Teve, acho que seis ou sete contratos, eh, que são alguns que vieram do Tempos 3, que eu não consegui pegar nenhum histórico porque o Tempo TR estava no Fronti e a gente não tem acesso mais lá. Foi o que eu mandei pro Rafa hoje pela manhã, tá? Eu só vou precisar de cara esses contratos. Que que acontece, tá? F só até t até te dando visibilidade. A gente tá com várias, estávamos com várias parcelas duplicadas dentro do estoque, tá? E isso muito pelo business aqui do do fundo, né, que compra, vende, pode comprar o mesmo contrato no futuro, etc. Eh, e aí a gente conseguiu conciliar 95% dessas parcelas estavam duplicadas e essas 5% aí, que são seis ou sete contratos, eu não consegui por eram, eram contratos que estavam no tempos três e veio na incorporação pro tempos dois, tá?

  
  

### **00:10:24**

  

**Thiago Caetano:** Provavelmente eles estavam desconciliados no tempos três, ele não deveria estar no estoque do tempos três e quando chegou no dois duplicou aqui. E eu não consigo o histórico de baixas desse cara. Eh, foi o que eu passei pro Rafa, eu eu tava falando com o Luiz aqui até antes do call. Vou pedir essa ajuda para eles. Eles me mandando esse histórico. A gente consegue criar as baixas daqui entre hoje e segunda ao longo do dia, dado que perdão, terça ao longo do dia, dado que a gente vai fazer a migração terça final do dia, tá? Mas num cenário que a gente não consiga resolver esses seis, sete contratos eh até terça, meio do dia, vamos falar assim, a gente consegue, eu já verifiquei aqui com o time de tecnologia, a gente consegue fazer a migração primeiro e no mesmo dia de zero da migração, ajustar esses contratos no no sistema novo, tá? É, não vai ser,

**Fabio Margulies:** São só sete contratos,

**Thiago Caetano:** acho que é seis ou sete,

**Fabio Margulies:** mas aí você vai pegar o histórico com Rafa,

  
  

### **00:11:23**

  

**Thiago Caetano:** sim.

**Fabio Margulies:** tá bom? Bom, então aí tá bom, vai beleza, pessoal. Mas assim, eh eh de fato eu entendo o ponto da Nalu, tá? Eh, eh, era mais que o time trabalhou feriado para deir tem que táar fazendo a fazer fazendo a data. Vamos tentar só casar direitinho agora. Vamos tombar o tempos o tempos dois na terça.

**Ana Lucia:** Sim, que ainda tem o auto 10,

**Fabio Margulies:** E aí é,

**Ana Lucia:** né? Depois

**Fabio Margulies:** ainda tem o auto 10 dependência da Ang, pelo que eu entendi, né?

**Thiago Caetano:** Sim, eles já já estão testando ponta a ponta. Ontem eles já estavam testando, tá? Eh, acabando aqui, eu vou ligar pro rapaz lá, ele tinha pedido alguma dúvida lá com o Adriano, só que o Adriano saiu de férias hoje. E aí eu vou direcionar pro Ítolo aqui, que vocês conhecem já também. A previsão dele era quarta-feira, tá, Fábio,

**Fabio Margulies:** Tá

**Thiago Caetano:** mas a gente decidiu fazer na quinta para não ter um fundo em sequência da outra, tá?

  
  

### **00:12:18**

  

**Fabio Margulies:** bom. Aí aí o pessoal Elisa coordena aí, tá? ver quando que é a melhor data. Você vai fazer o tempo os dois na terça, se achar melhor empurrar um pouquinho o auto 10.

**Elisa Basbaum De Souza Vieira:** É, esse era o primeiro ponto que eu ia perguntar, porque a gente tinha, a princípio marcado auto 10 paraa quarta. Eu acho que fazer tempo os dois na terça e auto 10 na quarta a gente não é doida. Eh,

**Fabio Margulies:** Uhum.

**Elisa Basbaum De Souza Vieira:** aí a gente pode ou deixar paraa quinta ou auto 10, mas se atrasar aí acho que não sei se na sexta-feira seria um bom dia. E aí, Thago, você falou uma frase que me preocupou um pouco, que o Adriano está de férias. Eh,

**Thiago Caetano:** Sim,

**Elisa Basbaum De Souza Vieira:** quem vai ficar? Vai ficar só o Ítalo,

**Thiago Caetano:** não tem um Morais também, tá? Eu acho que ele tá no canal ali com vocês.

  
  

### **00:13:02**

  

**Thiago Caetano:** Tem o Morais,

**Elisa Basbaum De Souza Vieira:** tá?

**Thiago Caetano:** tem o Pascoal.

**Elisa Basbaum De Souza Vieira:** Tá. Só garantir, por favor, porque na primeiro dia a gente teve só o Ítalo praticamente conseguindo ajudar e aconteceram muitos problemas. Eu não acho que vão ser tantos problemas, mas tempo os dois é muito maior.

**Thiago Caetano:** Mhm.

**Elisa Basbaum De Souza Vieira:** E aí minha preocupação é o Ítalo ficar sozinho e ele não conseguir dar conta de ajudar tudo que a gente precisa,

**Thiago Caetano:** Tá,

**Elisa Basbaum De Souza Vieira:** tá?

**Thiago Caetano:** eu vou falar com o Gustavo que é o seu aqui com o Neto. Eu vou pedir para eles mobilizar pelo menos mais uma pessoa ali para acompanhar a gente, tá?

**Elisa Basbaum De Souza Vieira:** Tá bom.

**Thiago Caetano:** É só que o Adriano fica de férias só até semana que vem também, tá? Dia 9 ele já tá de pro.

**Elisa Basbaum De Souza Vieira:** Mas é a semana que a gente precisa dele,

**Ana Lucia:** É a semana

**Thiago Caetano:** Esse cara, esse cara não pode ficar mais de uma semana de férias, não.

  
  

### **00:13:47**

  

**Elisa Basbaum De Souza Vieira:** ó.

**Thiago Caetano:** Ele não pode ficar mais de uma semana já.

**Elisa Basbaum De Souza Vieira:** Pede para ele jogar pra próxima. Pede para ele jogar na próxima.

**Fabio Margulies:** Coitado,

**Elisa Basbaum De Souza Vieira:** Mas tá.

**Fabio Margulies:** cara, vai tirar sério.

**Ana Lucia:** Eh,

**Fabio Margulies:** Mas beleza,

**Ana Lucia:** M.

**Fabio Margulies:** vamos semana que vem a gente faz o tempo os dois e aí minha sugestão de repente é jogar paraa segunda-feira da outra semana, dia 9, o Auto 10. Auto 10 é o que dá menos preocupação pra gente, tá? que a gente menos usa. Eh,

**Thiago Caetano:** É assim,

**Fabio Margulies:** contrato que sai da ECD direto para lá é o mais tranquilo, tá?

**Thiago Caetano:** do meu lado é o que for honerar menos vocês aí,

**Elisa Basbaum De Souza Vieira:** Ja.

**Thiago Caetano:** tá, Fábio?

**Fabio Margulies:** Tá.

**Thiago Caetano:** Se você falar, cara, eu quero na quinta, a gente faz na quinta. Se a já tiver 100% pronto, igual a estimativa,

**Fabio Margulies:** É,

**Thiago Caetano:** se quiser deixar para segunda,

**Fabio Margulies:** eu acho que vamos,

  
  

### **00:14:28**

  

**Thiago Caetano:** a gente faz segunda. M.

**Fabio Margulies:** eu faria meio assim, se quiserem, Elis, aí você você coordena, tá? Fala, put,

**Elisa Basbaum De Souza Vieira:** Mhm.

**Fabio Margulies:** vamos tentar na quinta, mas vamos ver terça-feira o que acontece.

**Elisa Basbaum De Souza Vieira:** Eh,

**Fabio Margulies:** Aí na quarta-feira a gente conversa.

**Elisa Basbaum De Souza Vieira:** Eh,

**Fabio Margulies:** Fala: "Puts, ó, quinta-feira vai ser loucura. Aí faz no dia 9".

**Ana Lucia:** A angá vai terminar ou vai retornar pra gente na quinta? É isso?

**Thiago Caetano:** Angar já tá testando desde ontem, tá, Ana Lu. De acordo com ele, eu entendi que tá pronto lá. Tinha só um ajustezinho que eles tinham que fazer, mas eu acredito que o terça já esteja pronto, tá 100%. A gente tem tá em contato com eles diária. Aqui tem um canal no WhatsApp e tal.

**Elisa Basbaum De Souza Vieira:** Tá aí. Eh, um outro ponto também que aí eu só vou, a gente já falou ali com o Ítalo,

**Thiago Caetano:** Você

**Elisa Basbaum De Souza Vieira:** mas vou repetir aqui também porque a minha preocupação é fundo maior acontecer isso de novo.

  
  

### **00:15:24**

  

**Elisa Basbaum De Souza Vieira:** A gente tá mandando, a gente manda muita baixa de conciliação porque é um volume normal nosso, só que tem pelo volume, pelo que o Itítalo falou, os retornos não estão vindo todos dos web hooks. Então a gente tem muita baixa que a gente manda para vocês, vocês estão conciliando, elas está liquidado do lado de vocês, sabi retorno não tá vindo.

**Thiago Caetano:** não recebeu aí, tá?

**Elisa Basbaum De Souza Vieira:** É,

**Thiago Caetano:** Eu vi, eu vi essa discussão lá.

**Elisa Basbaum De Souza Vieira:** e aí é a minha preocupação é se a gente já está tendo esse problema com fundo menor, no fundo maior a gente vai ter isso muito mais. Aí ele falou que a vez de aumentar e etc. Aí eu acho que é uma coisa que já temos que estar no radar para deixar pronto para o tempos dois,

**Thiago Caetano:** Sim, sim, concordo.

**Elisa Basbaum De Souza Vieira:** tá? Eu

**Thiago Caetano:** Deixa eu anotar aqui para não esquecer de falar com ele. Eh, é de baixas, né?

  
  

### **00:16:11**

  

**Thiago Caetano:** Eli, você você teve algum?

**Elisa Basbaum De Souza Vieira:** acho que qualquer retorno, tá? É que o maior que tem de volume é o de baixa,

**Thiago Caetano:** Então,

**Elisa Basbaum De Souza Vieira:** mas qualquer um de

**Thiago Caetano:** eu ia eu ia te perguntar se teve algum problema de retorno na de sessão,

**Elisa Basbaum De Souza Vieira:** sessão teve de venda, que também é uma baixa,

**Thiago Caetano:** tá?

**Elisa Basbaum De Souza Vieira:** tá? Eu acho que é porque é que é pelo que o Italo explicou é volume. Então uma venda de sessão, a gente tá mandando muitas parcelas ao mesmo tempo. Vocês estão devolvendo um por um. E aí o problema que acontece com a gente é, como vocês mandam um por um, a gente tem que esperar o último chegar pra gente dar baixa no sistema aqui e falar que beleza, vendeu. Não tá chegando todos.

**Thiago Caetano:** Entendi.

**Elisa Basbaum De Souza Vieira:** Então pro usuário ele olha,

**Thiago Caetano:** Aí tá ficando aberto aí.

  
  

### **00:16:46**

  

**Elisa Basbaum De Souza Vieira:** parece que não baixou. Exato. Exato.

**Thiago Caetano:** Anotei aqui para falar com ele. Isso é isso é tempos 4, né?

**Elisa Basbaum De Souza Vieira:** Eu eu acho que é, mas provavelmente isso vai acontecer com qualquer um, né?

**Thiago Caetano:** Mas volumetria de venda eles, o Temps 4 é maior mesmo, é maior que Temps 2, tá?

**Elisa Basbaum De Souza Vieira:** Tá. É, é que eu não sei se é só de venda, tá? Eu não, ol, eu sei que existe o problema, mas eu não não consigo te falar exatamente em quais parcelas, mas mas aí tudo bem, de venda tem no tempos quatro,

**Thiago Caetano:** assim

**Elisa Basbaum De Souza Vieira:** mas em baixa de parcela de pagamento no tempos dois é infinitamente maior. Então eu acho que teremos problema.

**Thiago Caetano:** aí e eu eu você você que entende mais de tecnologia que eu, eu queria te perguntar eh do que o Ítalo respondeu lá. Tô tentando achar a Ted aqui, mas eu lembro de ler dele falando que era algum algum limitador nosso,

  
  

### **00:17:34**

  

**Elisa Basbaum De Souza Vieira:** É a última tradi.

**Thiago Caetano:** né?

**Elisa Basbaum De Souza Vieira:** É, aí ele falou que em vez de aumentar a capacidade ali o da do processamento, pelo que eu entendi, algo assim. Eh,

**Thiago Caetano:** Tudo bem?

**Fabio Margulies:** Ora

**Elisa Basbaum De Souza Vieira:** o meu medo aqui é a gente ter que ficar lembrando vocês de fazer isso ou vocês ligarem por algum momento e depois desligarem. É só uma coisa que isso tem que estar sempre,

**Thiago Caetano:** Aham,

**Elisa Basbaum De Souza Vieira:** porque a nossa ideia é a gente como tecnologia não ficar acompanhando se as baixas estão sendo refletidas aqui, nem a operação.

**Thiago Caetano:** perfeito,

**Elisa Basbaum De Souza Vieira:** Então,

**Thiago Caetano:** perfeito.

**Elisa Basbaum De Souza Vieira:** tá

**Thiago Caetano:** Concordo 100%. Tá, eu eu achei aqui. Eh, ele falou da que segura as mensagens para não flodar, né?

**Elisa Basbaum De Souza Vieira:** isso.

**Thiago Caetano:** Então acho que deve ter algum limitador de rate ali, ou seja, de ou de tempo ou de volume que daria para aumentar, né?

  
  

### **00:18:24**

  

**Elisa Basbaum De Souza Vieira:** Uhum. É só para ver se é um aumentar e deixar aumentado. Tá.

**Thiago Caetano:** Tá. Não, com certeza tem que ser. Não, não.

**Elisa Basbaum De Souza Vieira:** Tá bom.

**Thiago Caetano:** Eh, não, não é pra gente ficar mexendo nisso não, tá?

**Elisa Basbaum De Souza Vieira:** É,

**Thiago Caetano:** Não faz sentido.

**Elisa Basbaum De Souza Vieira:** tá. É isso. E aí de conciliação a gente conversou ali, a gente vai ter que estudar aqui do nosso lado como fazer aquele envio de uma vez da conciliação num lote para vocês baterem o TED, tá? Porque isso muda um pouco a nossa forma de desenvolvimento aqui de envio de processamento de baixa do consignado.

**Thiago Caetano:** Sim, sim. Eh, eu queria te eu queria falar com você sobre isso. Seria o cenário ideal é que vocês consigam fazer isso, mas até lá eh não é tão oneroso assim pra gente conciliar essas baixas de TED manual, tá? Eh, que qual que é a diferença?

  
  

### **00:19:19**

  

**Thiago Caetano:** você enviar uma a uma ali, a gente vai ter que somar na mão aqui e bater com o valor da TED e apertar um botãozinho lá para provar a conciliação. Se você tivesse mandando em lote, eu não teria que até fazer sisteminha fazer automático, mas não quer dizer que não será conciliado, tá? Essa é a mensagem que eu queria passar.

**Elisa Basbaum De Souza Vieira:** Então, se a gente usar aquele status lá, que eu não lembro qual que era, o segundo ou terceiro status da dos web hook, se a gente usar aquele status pro time do Rafa fazer o resgate no escro ou mandar o dinheiro para vocês, funciona.

**Thiago Caetano:** Pode mandar bala.

**Elisa Basbaum De Souza Vieira:** Então não precisa ser lote.

**Thiago Caetano:** Não tem assim, eh,

**Elisa Basbaum De Souza Vieira:** Funciona, mas seria melhor se fosse. Minha dúvida é essa,

**Thiago Caetano:** não, muito melhor se fosse,

**Elisa Basbaum De Souza Vieira:** tá?

**Thiago Caetano:** mas funciona se não for,

**Elisa Basbaum De Souza Vieira:** Tá,

**Thiago Caetano:** tá?

**Elisa Basbaum De Souza Vieira:** a gente vai entender aqui na A gente ainda não chegou na no desenvolvimento da desse envio do do Pix, etc, das informações, mas quando a gente chegar a gente entende o tamanho do do esforço, tá?

  
  

### **00:20:10**

  

**Elisa Basbaum De Souza Vieira:** Aí a gente volta com vocês,

**Thiago Caetano:** Tá bom.

**Elisa Basbaum De Souza Vieira:** tá bom?

**Thiago Caetano:** Beleza.

**Elisa Basbaum De Souza Vieira:** Beleza. Do meu lado acho que era isso, gente. Vocês tem mais alguma coisa.

**Fabio Margulies:** Não, aqui não tem,

**Thiago Caetano:** Eu eu tenho um ponto, Fábio, que eu queria pedir ajuda para você, tá?

**Fabio Margulies:** tá?

**Thiago Caetano:** eh no novo sistema muda um pouco o fluxo da da sessão de venda ali, que é o que mais impacta interno aqui pra gente, tá? Acho que Creditas, nem probank vai impactar, mas eu queria um apoio com o bbank. Por quê? Eh, eu só consigo baixar no meu estoque do fundo, né, que vai impactar a carteira do fundo, uma sessão de venda agora no novo sistema, só se o bbank acatar e a sessão lá na CERC, tá? E aí quando ele acata, certo? Que retorna pra gente na PI e essas baixas são aprovadas aqui no nosso sistema. No sistema antigo não era assim.

  
  

### **00:21:10**

  

**Thiago Caetano:** A gente aprovava manual independente se o bank tinha acatado ou não. Se eles não acatarem de zero da operação,

**Fabio Margulies:** dá m\*\*\*\*.

**Thiago Caetano:** a gente vai ficar acumulando valide no fundo, sabe?

**Fabio Margulies:** Tá,

**Thiago Caetano:** Depois pode ficar até um pouco difícil de mapear.

**Fabio Margulies:** eu vou, tá, eu já vou mandar uma mensagem aqui para Simone e e vou ficar no pé. Eu acho que eu posso falar também é com a Alê e com o time dela até o pessoal se ajustar. É, toda a sessão que tiver para lá lembrar, sabe? Coloca, dá para colocar até um,

**Thiago Caetano:** É,

**Fabio Margulies:** criar um agentezinho ali no Cloud que toda vez que estiver sessão,

**Thiago Caetano:** cara. Exato.

**Fabio Margulies:** avisa no slack, só para eles lembrarem até pegar no tranco, tá? Beleza.

**Thiago Caetano:** Como que a gente fazia aqui, tá? A gente marcava 15 minutos da agenda no dia, só para verificar todas as sessões que teve no dia e ver se teve alguma que não acatou. E se não acatou, acatar manual. Em vez de entr receber acato, receber a cato. No final do dia ali a gente passava para acatar todas, tá?

**Fabio Margulies:** É, de repente a gente pode fazer uma rotina ali 5 da tarde, uma lembrar de de acatar todas. Mas beleza, eu vou, acho melhor eu falar com a Simone e falar que se não acatar vai dar errado e vai ter uns problemas.

**Thiago Caetano:** Exato.

**Fabio Margulies:** Tá bom,

**Thiago Caetano:** Eu te peço essa ajuda aí,

**Fabio Margulies:** beleza. Tá,

**Thiago Caetano:** tá?

**Fabio Margulies:** pode deixar. Eu já vou já vou até mandar uma mensagem e e te ajudo aqui.

**Thiago Caetano:** Muito obrigado.

**Fabio Margulies:** Alguma outra coisa? ou fechamos por aqui.

**Elisa Basbaum De Souza Vieira:** Acho que fechamos,

**Ana Lucia:** Valeu, gente.

**Thiago Caetano:** Feixou.

**Fabio Margulies:** Beleza. Boa tarde,

**Elisa Basbaum De Souza Vieira:** gente.

**Ana Lucia:** Tchau.

**Fabio Margulies:** pessoal.

**Elisa Basbaum De Souza Vieira:** Boa tarde,

**Thiago Caetano:** Obrigadão,

**Fabio Margulies:** Boa feriada aí.

**Thiago Caetano:** turma. Valeu, abraço.

**Fabio Margulies:** Pronto.

  
  

### **A transcrição foi encerrada após 00:23:06**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr