# ð Observações  

 mai. 6, 2026

## \[Contracts\] Planning

convidado [Core Components Contracts](mailto:core-components-contracts@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Contracts\] Planning](https://calendar.google.com/calendar/event?eid=a2NuNnJ1aDczcjhhY2IwZGxrZnZybmZiZnFfMjAyNjA1MDZUMTcwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?usp=drive_web&tab=t.whvq9s27fg4d) 

  
  

### Resumo

Equipe alinhou status de entregas técnicas e discutiu visão estratégica para modernização da plataforma de contratos.  
  
**Status das entregas técnicas**  
Equipe confirmou progresso na implementação da API 3.0 e a fase final de monitoria de contratos. O redesenho do fluxo de assinatura segue conforme cronograma previsto para o próximo período.  
  
**Visão estratégica de contratos**  
Planejamento foca na modernização da infraestrutura via migração para PostgreSQL e na melhoria da experiência de assinatura do cliente. Equipe prioriza centralizar a emissão de contratos para todos os produtos.  
  
**Infraestrutura e integração**  
Decisão estratégica prioriza migrar a infraestrutura do componente para a Fintec. A iniciativa visa aumentar a observabilidade e mitigar restrições de caixa para futuras migrações de produtos.

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Revisar Código: Checar o code review da monitoria de contratos de Maicon.
  - \[Guilherme Malinski\] Escrever Épico: Escrever iniciativa, épico e história para a funcionalidade de assinatura automática de contrato.
  - \[Guilherme Malinski\] Mapear Tarefa: Pensar melhor para estruturar as funcionalidades de reenviar e editar contrato como tarefas concretas.
  - \[Guilherme Malinski\] Agendar Discussão: Falar com Aurélio e o grupo sobre o plano de migração do Contracts para a infraestrutura da Fintec.
  - \[Guilherme Malinski\] Apresentar Plano: Apresentar o roadmap de Contracts à Gabi.

  
  

### Detalhes

  - **Discussão sobre Transcrição Automática (Transcribing)**: Natan Rodrigues De Oliveira questionou a funcionalidade de transcrição automática de reuniões e se qualquer pessoa pode ativá-la, ou se ela está disponível apenas para o organizador da agenda ([00:00:00](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.nbgm46e54rn4)). Erika Miwa Takahama confirmou que o organizador do convite (organizer) é quem geralmente pode configurar a transcrição automática e a criação de notas usando Genai. Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza concordaram que a funcionalidade é útil, mas lamentaram que não esteja disponível para quem não é o \*owner\* da agenda ([00:02:36](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.jt2s2glhzp9d)).
  - **Acompanhamento de Entregas e Prazos (API 3.0)**: Guilherme Malinski iniciou o alinhamento das entregas, começando pela tarefa de Renata Dias Batista de implementar a API 3.0 da Click. Renata Dias Batista estimou que levará apenas mais dois dias para finalizar esta tarefa nesta semana, embora tenha hesitado em fornecer um prazo exato. Guilherme Malinski aceitou a estimativa e registrou que a tarefa estava na metade ([00:04:18](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.k3x4vww4o64w)).
  - **Acompanhamento de Entregas e Prazos (Monitoria de Contratos)**: Maicon Barbosa Fiuza confirmou que a monitoria de contratos está em \*code review\* e deverá ser concluída esta semana, com a replicação para produção sendo rápida após o teste em \*stage\* ([00:04:18](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.k3x4vww4o64w)). Guilherme Malinski informou que estava finalizando outras tarefas e logo revisaria o trabalho ([00:05:10](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.rj0b0gy0ds0t)).
  - **Acompanhamento de Entregas e Prazos (Redesenho do Fluxo de Contratos)**: Natan Rodrigues De Oliveira, que está trabalhando no redesenho do fluxo de geração e assinatura de contratos, estimou uma conclusão para meados da próxima semana, por volta do dia 13 ([00:05:10](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.rj0b0gy0ds0t)). Este redesenho é uma pré-condição para a criação de novas telas de assinatura ([00:05:55](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.12xwghd05f06)).
  - **Planejamento Futuro: Criação de Telas e Assinatura Automática**: Após a conclusão da API por Renata Dias Batista, o próximo passo será a criação das telas de assinatura e sucesso, que beneficiarão apenas os novos produtos adaptados ao novo \*endpoint\*. Em seguida, Maicon Barbosa Fiuza puxará a tarefa de assinatura automática do contrato, atividade importante para a área de cartões, que envolve a criação de contratos aditivos para quitação de faturas não pagas ([00:05:55](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.12xwghd05f06)). Guilherme Malinski planeja escrever o épico e a história desta iniciativa para que ela comece com uma \*spike\* na próxima semana ([00:07:23](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.5ugvwgy623jf)).
  - **\*\*Planejamento Futuro: \*Backoffice\* e Edição de Contratos\*\***: Após a conclusão do redesenho por Natan Rodrigues De Oliveira, a equipe planeja começar a \*spike\* para o \*backoffice\* de contratos, visando a construção de um espaço dedicado dentro do portal com funcionalidades de contrato. Além disso, Guilherme Malinski estava mapeando tarefas para junho, incluindo a possibilidade de reenviar e editar contratos gerados, o que parece viável após o redesenho ([00:07:23](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.5ugvwgy623jf)).
  - **Visão Estratégica da Equipe Contrats**: Guilherme Malinski apresentou a visão estratégica para o time de \*Contrats\*, que visa formalizar contratos e interagir com o bancarizador para desembolso, atendendo atualmente a consignado integralmente e \*auto equity\* parcialmente ([00:08:32](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.ij967etotqza)). Ele listou a necessidade de melhorar a documentação no Confluence e resolver a fricção da assinatura, que hoje limita o cliente a escolher entre e-mail ou SMS para assinar ([00:09:42](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.gi4j31q7x9qm)). A equipe também está analisando a possibilidade de disponibilizar a assinatura via WhatsApp para evitar a quebra do fluxo de atendimento ([00:10:40](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.a2ccfldj7xwz)).
  - **Objetivo Estratégico 1: Experiência de Assinatura Impecável**: O principal objetivo estratégico para 2026 será entregar uma experiência de assinatura impecável em todos os produtos e canais, garantindo que a jornada comece e termine no mesmo canal, como o WhatsApp. Para melhorar a experiência na assinatura em tela, será incluída uma tela de resumo detalhando o valor dos débitos quitados e o valor total a ser recebido pelo cliente, oferecendo mais transparência ao processo ([00:11:46](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.ebsckyz73hzx)).
  - **Comunicação e Disparo de Links de Assinatura**: A estratégia de disparo de links para assinatura de contratos deve ser via Íris, já que a Creditas está migrando de Hermes e a equipe de \*Contrats\* ainda não possui esse tipo de disparo. Guilherme Malinski enfatizou que o serviço de comunicação deve ser oferecido pelo componente de \*Contrats\* e não pela BU, garantindo que, em caso de venda do componente, ele já contenha o sistema de comunicação orquestrado ([00:13:58](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.6x815fircim2)).
  - **Objetivo Estratégico 2: Modernização da Plataforma de Contratos**: O segundo objetivo foca na modernização da plataforma de contratos, incluindo a migração do banco de dados atual (Mongo) para PostgreSQL, o que deve proporcionar ganhos em latência e confiabilidade ([00:15:00](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.qmo9qje7sgpc)) ([00:33:05](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.ukspumknro9r)). Este objetivo inclui a modernização de toda a infraestrutura do componente, que atualmente está perdida dentro da SCD ([00:15:00](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.qmo9qje7sgpc)) ([00:31:10](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.70g43ser84af)).
  - **Objetivo Estratégico 3: Observabilidade e Qualidade Segmentada por BU**: O terceiro objetivo é garantir a observabilidade e a qualidade segmentada por Unidade de Negócio (BU), baseando-se no trabalho de monitoramento iniciado por Maicon Barbosa Fiuza ([00:16:01](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.7h4d9oybxkr6)). O objetivo é ter domínio sobre os contratos e tornar os motivos dos erros transparentes para que as próprias BUs possam consultar e resolver problemas sem depender do time de \*Contrats\* ([00:16:57](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.39a40zmwlt0f)).
  - **Objetivo Estratégico 4: Centralização da Emissão de Contratos**: O quarto objetivo, considerado o maior desafio, é garantir que todos os produtos da Creditas passem pelo componente \*Contrats\* para a emissão de contratos ([00:18:13](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.61redkwq8m0)). Natan Rodrigues De Oliveira esclareceu que o objetivo é fornecer a infraestrutura para que as BUs possam migrar, já que a priorização da migração depende de uma decisão de toda a empresa ([00:20:26](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.6y0gzjrm8ixd)).
  - **\*\*Discussão sobre a Migração de \*Home\* para \*Contrats\*\*\***: Natan Rodrigues De Oliveira questionou se a migração de \*Home\* para \*Contrats\* seria priorizada neste ano, e Guilherme Malinski indicou que a modernização deve começar a ser discutida em Q3, com a execução em Q4, sendo a questão do caixa o principal impedimento. Natan Rodrigues De Oliveira levantou a possibilidade de \*Contrats\* atuar com mult-SCD, permitindo que \*Home\* utilize a estrutura de \*Contrats\* mas trafegue para outra SCD para o desembolso, o que mitigaria a restrição do caixa ([00:23:22](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.an0tm6cj2dsj)).
  - **\*\*Integração de \*Contrats\* com Infraestrutura da Fintec\*\***: Natan Rodrigues De Oliveira propôs incluir a migração do \*Contrats\* para a infraestrutura da Fintec como parte do Objetivo 2 ([00:29:16](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.a34laa4j7bfo)). Esta migração, que inclui o banco de dados (de Mongo para PostgreSQL) e a infraestrutura, é vista como um passo necessário para segregar o que é Fintec do que é SCD, além de melhorar o desempenho das buscas e reduzir o tempo de entendimento de incidentes ([00:30:09](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.p2v7f6qwi8jr)) ([00:33:05](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.ukspumknro9r)). Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza concordaram que esta iniciativa pode levar um trimestre inteiro e que será necessário conversar com Aurélio e Henrique para a priorização ([00:31:10](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.70g43ser84af)) ([00:34:41](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.dv09h6igvkmf)).
  - **Acompanhamento e Próximos Passos**: Maicon Barbosa Fiuza confirmou que a atual forma de paralelização de tarefas está funcionando bem ([00:27:04](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.piaw58d2l8ul)). Guilherme Malinski planeja apresentar os objetivos de \*Contrats\* para Gabi e, após a aprovação dela, refinar o \*roadmap\* para Q2, Q3 e Q4 ([00:29:16](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.a34laa4j7bfo)) ([00:35:43](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.rgeh774knag8)). A equipe também considerou a possibilidade de futuramente analisar métricas de acesso à experiência de assinatura e explorar a edição de ofertas dentro do componente de \*Contrats\* ([00:28:06](https://docs.google.com/document/d/13wBZr2fh1fQnxdbQaqTtjaLT3PVle1QX05blDK9Uv3Q/edit?ouid=108913238464406425154#heading=h.wgy4xlps9xq2)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=3K1GCFS35doFfL_O5wVVDxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 6 de mai. de 2026

## \[Contracts\] Planning - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** M. อ E aí, Leon?  
**Natan Rodrigues De Oliveira:** tá me  
**Maicon Barbosa Fiuza:** Tô te ouvindo,  
**Natan Rodrigues De Oliveira:** ouvindo?  
**Maicon Barbosa Fiuza:** mãe. Eu sumi da tela agora que eu mei fechar a porta.  
**Natan Rodrigues De Oliveira:** Não, tá, cara. Eh, tem um tem uma feature aqui transcribing.  
**Maicon Barbosa Fiuza:** É,  
**Natan Rodrigues De Oliveira:** Parece que o Não,  
**Maicon Barbosa Fiuza:** eu também não entendi. Será que tá traduzindo?  
**Natan Rodrigues De Oliveira:** então parece que o Henrique pediu para transcrever essa essa reunião e vai salvar direto no drive dele. Aí eu fiquei eu fiquei me perguntando se eu, por exemplo,  
**Maicon Barbosa Fiuza:** Ah,  
**Natan Rodrigues De Oliveira:** se eu não quiser participar de uma reunião, eu posso simplesmente pedir para que isso aconteça, entendeu? Ou se ou isso tá acontecendo porque ele é o ele é o o dessa agenda.  
**Maicon Barbosa Fiuza:** é uma feature legal, né, pra gente usar, né,  
**Natan Rodrigues De Oliveira:** Pô, legal.  
**Maicon Barbosa Fiuza:** de vez em quando não dá.  
**Natan Rodrigues De Oliveira:** Aí a não vou participar de uma reunião, eu deixo ele anotado para e só para mim,  
   
 

### 00:02:03

   
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** né? Aparente,  
**Maicon Barbosa Fiuza:** É.  
**Natan Rodrigues De Oliveira:** é porque tá falando que vai salvar no Google Drive  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** dele.  
**Maicon Barbosa Fiuza:** manjado dessa não. Eu vi o negócio aqui vermelho, né? Um em cima eu fechei diferente,  
**Natan Rodrigues De Oliveira:** É, eu percebi,  
**Maicon Barbosa Fiuza:** mas a dele também tinha.  
**Natan Rodrigues De Oliveira:** eu percebi hoje na da, mano.  
**Maicon Barbosa Fiuza:** Nossa, nem me  
**Natan Rodrigues De Oliveira:** Percebi.  
**Maicon Barbosa Fiuza:** troquei.  
**Natan Rodrigues De Oliveira:** E aí, e aí eu fiquei me perguntando se qualquer pessoa podia fazer isso, por exemplo, ou se ele pode,  
**Maicon Barbosa Fiuza:** É, vamos lá.  
**Natan Rodrigues De Oliveira:** porque ele é o dono e proprietário da  
**Maicon Barbosa Fiuza:** É da agenda é capaz.  
**Natan Rodrigues De Oliveira:** agenda.  
**Maicon Barbosa Fiuza:** E aí, Érica?  
**Natan Rodrigues De Oliveira:** Ser isso,  
**Maicon Barbosa Fiuza:** Boa  
**Natan Rodrigues De Oliveira:** né?  
**Erika Miwa Takahama:** Boa tarde, pessoal.  
**Natan Rodrigues De Oliveira:** Érica,  
**Erika Miwa Takahama:** Tudo bom?  
   
 

### 00:02:36

   
**Natan Rodrigues De Oliveira:** boa tarde.  
**Maicon Barbosa Fiuza:** tarde,  
**Erika Miwa Takahama:** Vocês estão falando do Genai?  
**Natan Rodrigues De Oliveira:** A gente tá falando desse transcribing  
**Erika Miwa Takahama:** Eh,  
**Natan Rodrigues De Oliveira:** aqui.  
**Erika Miwa Takahama:** é, eu acho que é o organizer mesmo do invite que consegue colocar automaticamente para transcrever e diminar e  
**Natan Rodrigues De Oliveira:** Ah,  
**Maicon Barbosa Fiuza:** sentindo.  
**Natan Rodrigues De Oliveira:** entendi.  
**Erika Miwa Takahama:** anotar.  
**Natan Rodrigues De Oliveira:** Então, se eu não for o owner, por exemplo, e aí eu não eu não participar de uma agenda,  
**Erika Miwa Takahama:** Eu acho que  
**Natan Rodrigues De Oliveira:** eu não posso fazer isso.  
**Erika Miwa Takahama:** não,  
**Natan Rodrigues De Oliveira:** Ah, que pena. Mas beleza.  
**Maicon Barbosa Fiuza:** abrir uma  
**Erika Miwa Takahama:** mas é,  
**Natan Rodrigues De Oliveira:** Bom saber,  
**Erika Miwa Takahama:** mas é um hábito bom assim de,  
**Natan Rodrigues De Oliveira:** né?  
**Maicon Barbosa Fiuza:** mítico.  
**Erika Miwa Takahama:** tipo, todo mundo que for criar, não sei, eh, agendas,  
**Renata Dias Batista:** M.  
**Erika Miwa Takahama:** criar com o GN ligado já.  
**Maicon Barbosa Fiuza:** É uma boa.  
**Natan Rodrigues De Oliveira:** Deixa eu ver  
**Maicon Barbosa Fiuza:** Nossa.  
   
 

### 00:03:21

   
**Natan Rodrigues De Oliveira:** aqui. É, então porque eu eu sabia desse negócio do Gemini, só que era essa parte aqui do taking notes, mas essa parte aqui do transcribing eu não eu não manjava  
**Erika Miwa Takahama:** Ele vai meio que junto, eu acho que automaticamente,  
**Natan Rodrigues De Oliveira:** não.  
**Erika Miwa Takahama:** se você não quiser, eu acho que você talvez tem como tirar, mas geralmente é junto com o gemini.  
**Natan Rodrigues De Oliveira:** Vivendo e aprendendo, né, gente? Importante. Legal.  
**Erika Miwa Takahama:** Ou esse negócio salva muito assim para lembrar coisa depois.  
**Natan Rodrigues De Oliveira:** Ah,  
**Erika Miwa Takahama:** Aí eu só pego a transcrição e mando me responde,  
**Natan Rodrigues De Oliveira:** nossa,  
**Erika Miwa Takahama:** Geminai.  
**Natan Rodrigues De Oliveira:** não.  
**Erika Miwa Takahama:** Aí ele usa a transcrição para me responder assim.  
**Natan Rodrigues De Oliveira:** Sensacional.  
**Erika Miwa Takahama:** Muito bom.  
**Guilherme Malinski:** E aí? Bom,  
**Erika Miwa Takahama:** E aí,  
**Guilherme Malinski:** desculpa a demora aí, galera. Tava focada aqui, esqueci.  
**Natan Rodrigues De Oliveira:** Yeah.  
**Guilherme Malinski:** Bora lá, então. Bom,  
**Maicon Barbosa Fiuza:** Bora.  
   
 

### 00:04:18

   
**Guilherme Malinski:** eu vou começar aqui primeiro só para alinhar como que a gente tá aqui das entregas para ver o que que eu tenho que já passar aqui, tá? Mas eh a gente tem primeiro essa tarefa aqui da Renata de implementar a PI da 3.0 da Click. E quanto tempo você acha que ela vai aqui a mais, ô Renata, pra gente terminar ela e poder começar a criação de  
**Renata Dias Batista:** Eu tô com recorrendo de falar dois dias de novo,  
**Guilherme Malinski:** tela?  
**Renata Dias Batista:** vai demorar uma semana. E aí, como é que eu  
**Guilherme Malinski:** Não,  
**Renata Dias Batista:** faço?  
**Guilherme Malinski:** mas tudo bem. Você quer chutar para mais aqui, não tem problema. Você acha que vai mais uma semana aqui, segunda semana de maio?  
**Renata Dias Batista:** Não, eu acho que dessa vez vai ser só dois dias essa semana final, né? finalizando essa semana. Tá pronto.  
**Guilherme Malinski:** Tá bom, show de bola. Então vou deixar do jeito que tá aqui. A gente tá mais ou menos aqui na na metade, né? Quarta-feira. Deixar assim. Então essa monitoria de contratos, ela já tá ali em code review, né?  
   
 

### 00:05:10

   
**Guilherme Malinski:** Ô Michael  
**Maicon Barbosa Fiuza:** Isso, isso. Esse cara essa semana já mata. Só vou replicar ele ali depois pra produção também,  
**Guilherme Malinski:** Boa.  
**Maicon Barbosa Fiuza:** né? Que eu fiz o dash ali em stage para testar. Aí é coisa coisa rápida.  
**Guilherme Malinski:** Tá. Eu vou dar uma olhada nele, tá? Tô com ele aberto aqui, tô finalizando as tarefas que eu tenho aqui aos poucos e daí daqui a pouco eu chego nele aqui para dar uma olhada também.  
**Maicon Barbosa Fiuza:** É nós.  
**Guilherme Malinski:** Beleza?  
**Maicon Barbosa Fiuza:** Qualquer coisa só me dar to também.  
**Guilherme Malinski:** Não, demorou. Beleza. Eh, boa. Aí o redesenho do fluxo de geração e assinatura de contrato é o que o Natan já tá puxando ali. A gente já tava com as tarefas criadas, né? E ele já tá puxando. Qual que você acha que é a expectativa de terminar todas elas aqui, ã?  
**Natan Rodrigues De Oliveira:** Oi, Gu. Eh, para uma estimativa mais safe, eu colocaria meio da semana que vem, dia 13 ali, tá?  
   
 

### 00:05:55

   
**Guilherme Malinski:** Já demora um pouco mais,  
**Natan Rodrigues De Oliveira:** É, já, já.  
**Guilherme Malinski:** mano.  
**Natan Rodrigues De Oliveira:** Não, não, não.  
**Guilherme Malinski:** p\*\*\*\*. Tá bom. Meio da semana que vem agora. Beleza. Top. Eh, beleza. Aí a gente pode vir então na sequência, quando a Renata termina essa API, a gente pode vir aqui com a criação das telas de assinatura e a tela de sucesso ali da assinatura em tela que a gente vai ter, a gente já vai ter finalizado o redesenho do fluxo. Então, somente os somente os novos produtos que adaptarem para utilizar esse novo end point que a gente tá construindo, que vão ter o benefício da assinatura em tela aqui com a criação das telas e tudod mais aqui. Beleza? Então, essa aqui é a Renata, o Maon e o Nathan. Depois dessa do Micon, a gente poderia puxar essa assinatura automática do contrato, que ele vai ser uma atividade que vai beneficiar cartões aqui, tá? Então, só refinando lá, já falei várias vezes, mas toda vez que o cliente não pagar uma fatura do cartão de crédito dele, a gente quita essa fatura aqui dentro de casa e faz um contrato aditivo do contrato de crédito principal que ele tem lá para pagar.  
   
 

### 00:07:23

   
**Guilherme Malinski:** vai ser sempre referenciando um aditivo num contrato, num outro CCB filho lá da estrutura nova que a gente tá construindo, tá? Então a gente puxaria esse daqui. Eu já tenho bem definido como que a gente vai precisar fazer. Eu vou escrever já o épico dele e a história e escrever a iniciativa e o épico dele pra gente poder separar essa iniciativa. Eu já consigo passar ali na semana que vem pra gente poder puxar spike e puxar paraa execução aqui esse cara também, tá? A criação das telas já tá passado, já tá o o épico lá na aba de épico bonitinho, o Figma certinho das telas de como que vai funcionar também. E depois que o Natan finalizar o redesenho, eu acho que a gente pode puxar para fazer a spike aqui do backoffice. Então tá, de contrato, a gente vai ter que ter um cantinho nosso lá dentro do portal com mais ou menos todas as funcionalidades que a gente tem. Na sequência eu já tava pensando aqui em puxar a criação para reenviar um contrato. E aí eu tava lendo ali, Natã, eu cheguei nessa tarefa agora ali no Unitudo, que a partir desse redesenho a gente consegue pensar em incluir outras coisas legais aqui também.  
   
 

### 00:08:32

   
**Guilherme Malinski:** Então reenviar o contrato, editar um contrato já gerado, alguma condição, alguma coisa ali dentro também, pelo que eu vi dar também. Então, só pra gente estruturar ali depois como que seria, eu vou pensar um pouco melhor para isso aqui começar a virar uma tarefa, tá? Então, beleza, só mais ou menos aqui enviar contrato, como que vai ser a divisão. E aí eu já vou mapeando o resto aqui para junho. De trust eu consegui fechar um quarter já com eles aqui do que que eles vão fazer. E aí agora a meta é focar bem aqui para contrat que que a gente vai fazer. Dado que eu construí essa parada aqui, nossa, eu construí uma visão estratégica aqui do time de contrax. E aí é pra gente ir repassando aqui aqui de de trch, eu já tô refinando algumas coisas que a gente pode ir puxando até o fim do ano. E aí de contracts também tem um pouco aqui do que que eu fui anotando, né? Então, só pegando aqui para apresentar para vocês, aproveitando que a gente tenha um pouco de tempo aqui da planning, eh, só que eu só expliquei, né, que contrax é a última ponta de originação da Creditas, que aqui a gente formaliza os contratos que o cliente faz e faz toda a interface lá com o bancarizador para poder gerar esse contrato e solicitar um desembolso também lá no no banquinho, tá?  
   
 

### 00:09:42

   
**Guilherme Malinski:** E aí aqui hoje a gente atende só algumas BUUS que é consignado e autoe equity ali de forma parcial em autoecity e de forma 100% ali em consignado. Beleza? E aí aqui que que eu coloquei que eu acho que a gente precisa de atenção aqui para essa nova squad que a gente tem. Então é uma documentação, hoje a gente tem uma documentação estratégica meio escassa ali dentro do nosso confluência. a gente vai começar a construir ela bem detalhada ali do conforme a gente for implementando novas features, deixar bem que um cantinho nosso ali dentro do Confluence para que quando novas pessoas chegarem aqui dentro elas já estarem bem cientes do que a gente tá tocando. Isso aqui é o que a gente já tá fazendo, tá? Só coloquei para detalhar a partir de qual ponto a gente saiu e para onde a gente tá indo, tá? Então hoje tem a quebra de ass de canal por assinatura, né? Hoje o cliente ou ele escolhe só o e-mail ou só o SMS. Isso acaba gerando uma fricção ali para ele, porque ele tem que sair de uma de uma interface que ele já tá no auto serviço para poder abrir um outro canal para poder assinar o seu contrato.  
   
 

### 00:10:40

   
**Guilherme Malinski:** Já coloquei que isso também é um outro ponto que tá em desenvolvimento, mas que a gente precisa ir acompanhando ali também para ver se isso resolve. E aí aqui também, enfim, aqui ele ele se baseia em várias outras coisas, né? a gente também disponibilizar uma assinatura no WhatsApp, no caso que o cliente já tá num canal tratando com o consultor no WhatsApp, a gente não tem essa quebra também do cliente precisar, enfim, abrir outro lugar, abrir um SMS, por exemplo, para assinar. Já é uma fritção a mais também se do que a gente mandar diretamente no WhatsApp, tá? Aí aqui eu pedi pro pro meu pitbull Cloud aqui fazer a boa. E aí eu pedi para ele ler RFC do Renan, do Nathan e detalhando aqui também um pouco das coisas que a gente precisa fazer aqui dado essa nova RFC que a gente tá construindo, tá? Então coloquei que hoje também muito do conhecimento ele tá centralizado ali no Natã sobre o fluxo todo pra gente também conseguir dividir ali pro pro resto do time. Isso aí a gente já tá fazendo. Natã já tem participado, incluído todo mundo aqui também nas reuniões para que cada vez mais o o Maon e a Renata também qualquer coisa que precisar já tá sabendo de tudo aqui do funil todo de contrax também, tá?  
   
 

### 00:11:46

   
**Guilherme Malinski:** E coloquei um ponto aqui também que hoje a regra de negócio ela é persistida todo dentro do componente de contracts. Isso vai ser reparado dado dessa nova, esse novo redesenho que a gente tá fazendo, tá? Aí eu trouxe três principais objetivos aqui que a gente vai focar em 2026. A gente não tem o OKR aqui, que é a métrica propriamente dita do que que a gente quer olhar, porque eu tenho que levantar ainda qual que vai ser, tá? Mas o principal objetivo vai ser a gente entregar uma uma experiência de assinatura impecável em todos os produtos e canais. Então aqui para um cliente que ele entrou no WhatsApp para tratar com um consultor, eu tenho que ter um link pro cliente conseguir assinar esse contrato no WhatsApp, porque é a esteira do canal ponta a ponta. Comecei no WhatsApp, eu também termino no WhatsApp. Óbvio que ele abre o link, ele vai lá para uma outra parada, mas teoricamente ele é o mesmo canal ainda que ele recebe todo toda esse ponto a ponta da negociação dele, tá? Na experiência de assinatura em tela também, agora que vai entrar débitos, vai entrar IQ, a gente também consegue detalhar um pouco lá dos débitos que a gente vai tá quitando desse cliente e qual que vai ser o valor total que ele vai receber.  
   
 

### 00:12:53

   
**Guilherme Malinski:** Então isso é uma das coisas que a gente também consegue colocar lá naquela nossa tela de resumo. Eu já tô mapeando isso aqui também, tá? A Gabi me pediu para ir detalhando esse espaço, mas é uma das coisas que a gente recebe de alta a informação, qual é o valor dos débitos e a gente consegue dar visão lá naquela nossa tela de contrato. Então aqui também é uma experiência no qual o cliente sabe o que que tá acontecendo do processo dele que a gente passa por trás hoje e ninguém sabe, né? Hoje o cliente ele ele acaba sendo recebendo o pagamento dele lá com o abate do crédito que ele solicitou sobre os débitos que ele tem, porque acontece um refluxo do analista de formalização pro consultor chamar o cliente e avisar. Mas um cliente que ele é todo autoervice e não passa por ninguém, ele não sabe qual que é o débito que tá sendo quitado, qual que é o valor que ele tá recebendo e alguns casos vão lá para CX. E aí, enfim, isso aí acaba virando uma conversa lá, a galera entende, no fim do dia dá tudo certo. Mas é uma forma da gente também deixar do nosso lado isso já bem explícito que a gente consegue dar a visão ali para esse cliente, tá?  
   
 

### 00:13:58

   
**Guilherme Malinski:** Eh, e aí aqui, enfim, a gente tem a, eu coloquei aqui também um dos exemplos aqui, eu não sei como que a gente usa hoje para indexar envio de link, a gente usa hermes ou a gente usa aqui dentro de cont? Só para tirar essa dúvida,  
**Natan Rodrigues De Oliveira:** Nenhum.  
**Guilherme Malinski:** tá?  
**Natan Rodrigues De Oliveira:** Nenhum.  
**Guilherme Malinski:** Porque a estratégia que acreditas está tomando é de parar de usar o hermos e migrar para ir. Então pra gente vai ser até bem mais fácil, já que a gente ainda não tem nenhum tipo de disparo via link do nosso lado, a gente já constrói do jeito certo na íris lá, tá? Enfim, isso aqui é quando a gente pensar lá no disparo pelo WhatsApp, esse disparo tem que ser nosso, não da BU, tá? Então a gente tem que oferecer o serviço para quem quiser usar. Então o WhatsApp já fica pronto. Se a gente vendeu o componente de contrax algum dia aqui, eu só tô com essa cabeça, né? Me falaram isso daí eu salvei aqui com concreto, não tira nunca mais. Se alguma outra empresa comprar o nosso componente de contract aqui, já vai ter também o sistema de comunicação aqui que a gente mesmo construiu com orquestração para disparo ali na í, tá?  
   
 

### 00:15:00

   
**Guilherme Malinski:** Direto no WhatsApp. Enfim, aí a gente pode orquestrar qual canal a gente vai querer fazer. Beleza? Isso daqui vai ser muito importante quando entrar o fluxo de garantidor, que é onde os dois precisam assinar, o solicitante do crédito e o dono da garantia. E muitas vezes o dono da garantia não consegue acessar o site lá porque o login tá na conta da pessoa solicitante do crédito. Então a gente tem que enviar dois contratos, tá? Então aqui é um um dos exemplos onde isso se aplica também. O objetivo dois que é um pouco do que o a RFC do NAT já faz, que é modernizar a nossa plataforma de contratos aqui. Eu sei que tem umas coisas que o Natã fala ali também que dá pra gente fazer de imigrar um banco pro outro. Qual que é o nosso banco atual mesmo? É mongo ou qual que é? Aí a gente quer migar para postgars, né?  
**Natan Rodrigues De Oliveira:** Isso.  
**Guilherme Malinski:** Então, tipo, isso daí também é uma coisa legal que a gente pode ver, entender o ganho que a gente vai ter dentro da plataforma e a gente faz também, tá? Então é modernizar tudo que a gente pode modernizar em contendo o benefício dessa modernização também.  
   
 

### 00:16:01

   
**Guilherme Malinski:** Aqui a parada deu uma viajada, tá? O meu Cláudio, não sei se tá certo aqui, a gente pode bater junto, depois eu mando o documento, mas ele pegou a RFC do Renan e detalhou toda a modernização ali com alguns exemplos que a gente poderia  
**Natan Rodrigues De Oliveira:** na tampo Renan.  
**Guilherme Malinski:** do Natã. Tô falando Renat. Como que que eu tô falando?  
**Natan Rodrigues De Oliveira:** Renan.  
**Guilherme Malinski:** Renan, mano. Tô viajando.  
**Natan Rodrigues De Oliveira:** M.  
**Guilherme Malinski:** Foi mal. É que eu falei com o Renan hoje. Falei muitas vezes o nome do Renan. Foi mal. Foi mal. Ô Renan. Aí eh, o outro objetivo é a gente garantir a observabilidade e a qualidade segmentada ali por BU. Então, a gente já tá começando um pouquinho disso ali com a tarefa do Maicon, da gente tá monitorando qual que é o contrato que tá sendo gerado, assinado. Eu vi que o Natã tinha comentado lá, ó. Acertei que o Natan tinha comentado pra gente também ter uma observabilidade não só do contrato assinado, mas um pouquinho de tudo ali também dentro desse desse monitoramento que a gente tá criando, porque isso vai ser importante quando outras BUUS começarem a entrar aqui em contracts,  
   
 

### 00:16:57

   
**Guilherme Malinski:** tá? Eu tô vendo com home lá, por que home passa por aqui? Eu entendi que é porque a gente não tem caixa para receber home hoje e por isso que a gente usa a Oxi, eu acho que é OX o nome da outra bancarizadora, eu esqueci o nome. E aí eles têm o caixa, a gente manda os contratos para lá, eles fazem o desembolso por lá. Então, enfim, aqui é eh a gente ter essa observabilidade por cada BU, a gente ter domínio dos contratos aqui dentro, construção de paraa observabilidade do erro que tá acontecendo, pra gente ter visão mais clara, sabe? Então, por exemplo, quando tava dando um erro lá em alto do contrato não tá sendo gerado, tem que acionar toda vez a alguém daqui do time para falar qual que é o motivo do erro e fazer o repasse, sabe? Então a gente também deixar de forma transparente os motivos dos erros que a gente recebe para que a própria BU já saiba o que que tá acontecendo, a gente possa todo mundo ficar na mesma página, sabe? Não virar só uma dependência do time de contrax. Isso aqui, isso aqui é novo, a gente precisa construir, tá? Para cada cenário de erro, a gente tem uma resposta bem definida ali e isso conseguir ser consultado por outra BU quando ela receber algum erro lá na interface que ela tiver usando o nosso componente, tá?  
   
 

### 00:18:13

   
**Guilherme Malinski:** E aqui é uma é o maior desafio de todos, tá? Eu eu acho que é muito legal esse que é garantir que todos os produtos da Creditas em algum momento eles passem aqui por contracts para fazer emissão de contrato. Então, quando a moça lá da Click, a Iana mostrou 15 contas da Creditas que geram contrato e muito assustada porque na minha cabeça falei p\*\*\*\* não era só alto e consignado, porque que tem 15 contas gerando contrato? E se eu não me engano, se não me falha a memória, acho que foi 1 milhão de contratos gerados em um ano lá com a Click Signas contas diferentes, sabe? E eu só tenho conhecimento de dos autoecity mesmo, pelo que eu me lembre, a gente gera em média ali uns 15, 16 ali, alguma coisa do tipo numa KP que eu acompanho lá. Isso considerando um contrato pago e acho que é 10, desculpa, 10, 8, 9.000 ali. E eu falei: "c\*\*\*\*\*\*, mas da onde que tá tirando mais 90.000 contratos, sabe?" Então é um número muito muito alto assim no geral, tá? Então, enfim, é só para deixar claro aqui também que a gente tem muitos produtos que hoje usam a integração com a Clixy, mas eles acabam não passando aqui por contraxa gente é um benefício muito bom a gente ter todo toda a segmentação dessa  
   
 

### 00:19:26

   
**Guilherme Malinski:** esteira, tá? Então tem Autofim, tem home, que daí home é outros 500, tá? Eles têm outra estrutura, mas que é uma briga que daqui um tempo a gente consegue comprar também para passar home aqui em contrats, tá? Enfim, aí a gente pode ver todos os desafios mapeando como que a gente vai chegar lá, tá? Não sei se aí aí aqui é pra gente conversar, não sei se vocês veem algum outro pilar pra gente se basear, para trazer novas iniciativas aqui pro time, tá? É um time novo, a gente separou ele de um time maior ali que tinha antes, que era o time todo de BSP. E aí a gente tem que pensar iniciativas mais focadas para esses objetivos aqui, tá? E é óbvio, cada uma delas aqui a gente pode colocar IA, a gente pode automatizar alguma esteira, a gente pode fazer qualquer outra coisa que hoje é defeita de forma manual, enfim. é que o nosso componente, no geral, ele é mais o fim da esteira. A gente não pega muita eh a gente não toma decisão muito baseada em um analista, em alguma automação que precisa ser feita de forma manual. É bem pouco mesmo, mas a gente consegue pensar também.  
   
 

### 00:20:26

   
**Guilherme Malinski:** Vocês estão confortável com esses pilares aqui que eu trouxe, os quatro objetivos que a gente tem até o fim do ano ou querem trazer mais algum em algum ponto, alguma coisa? Então,  
**Natan Rodrigues De Oliveira:** Não, então não, calma aí, calma aí, segura tua onda. Não, então, cara, eu eh gostei bastante do dos quatro objetivos que a gente tem. Eu só fiquei um pouco um pouco incomodado com a questão de G, tipo, a gente tá afirmando que a gente que todas as BUUS vão passar por aqui, que todos os contratos vão passar por aqui, mas a ideia é que a gente eh dê a infraestrutura para que eles possam passar por aqui, certo? E não que necessariamente eles passam, porque depende eh depende do trabalho lá do lado da BU para fazer a migração para contracts.  
**Guilherme Malinski:** Não, isso, isso, isso, isso é isso. Tá,  
**Natan Rodrigues De Oliveira:** Ah, beleza.  
**Guilherme Malinski:** só que só que isso aí, eh,  
**Natan Rodrigues De Oliveira:** Beleza.  
**Guilherme Malinski:** essa priorização de passar por contracts, ela ela é viva na empresa toda, tá?  
**Natan Rodrigues De Oliveira:** Ah,  
**Guilherme Malinski:** Eu acho que tá todo mundo comprado com o mesmo objetivo de modernização de plataforma,  
   
 

### 00:21:24

   
**Natan Rodrigues De Oliveira:** tá.  
**Guilherme Malinski:** aonde o componente de contracts ele seja o central para isso tudo, tá? E aí a gente vai organizando para chegar lá. Então é que nem você falou, hoje para alta a gente tá pronto, quem tem que se integrar é alto, passando os parâmetros, a gente vai fazendo os ajustes que precisa para exibir, enfim, informação na tela, assinatura intera é uma coisa também, só que o a dependência total é com a BO, só que a BO vai tomar a própria,  
**Natan Rodrigues De Oliveira:** Mhm.  
**Guilherme Malinski:** não é cobrada porque não é uma cobrada, mas ela vai ter que se adaptar para passar por contract, entendeu?  
**Natan Rodrigues De Oliveira:** É um dos nossos objetivos enquanto empresa ali, né?  
**Guilherme Malinski:** Isso, entendeu?  
**Natan Rodrigues De Oliveira:** Não,  
**Guilherme Malinski:** Porque eh que nem você viu daquela reunião que você participou com a Iana lá  
**Natan Rodrigues De Oliveira:** beleza.  
**Guilherme Malinski:** também, hoje é uma bagunça, sabe? Os contratos que estão sendo gerados até para monitorar,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Guilherme Malinski:** fazer levantamento de caixa certinho ali para poder pagar Click para entender, né, qual foi o volume maior que teve. Enfim, toda essa gestão hoje é muito ruim.  
   
 

### 00:22:25

   
**Guilherme Malinski:** a gente tem vários serviços contratados, tanto que teve até um problema em alto que aconteceu, no qual uma das contas não tinha o assinatura em tela contratada. E essa conta assim, a assinatura em tela contratada impactou na qual o cliente não conseguia assinar um perfil ouro lá na antiga esteira de alta. E aí a galera contratou, acho que foi 100 conta mais, alguma coisinha assim, contratou 200,  
**Natan Rodrigues De Oliveira:** 200  
**Guilherme Malinski:** contratou lá e aí funcionou, voltou ao normal. Mas sabe, é por conta desses motivos de de ter segmentado cada BU tá fazendo a sua parada e daí  
**Natan Rodrigues De Oliveira:** CR  
**Guilherme Malinski:** pode acabar acontecendo esses probleminhas, que é óbvio que não é não é problema com a gente, mas é com a BU fazendo a sua própria integração. Se hoje a gente tem um componente para isso, entendeu? Então é uma forma da gente explorar bem toda, enfim, eu, né, explorar todo o contexto da Creditas, onde a gente gera contrato e ver se eles conseguem se integrar conosco para utilizar o nosso serviço,  
**Natan Rodrigues De Oliveira:** Boa. Fechou.  
**Guilherme Malinski:** tá?  
**Natan Rodrigues De Oliveira:** Eh, e aí só o último ponto.  
   
 

### 00:23:22

   
**Natan Rodrigues De Oliveira:** Você sabe se a migração de home para contracts também vai ser algo eh que vai ser priorizado esse  
**Guilherme Malinski:** vai acontecer a modernização em home,  
**Natan Rodrigues De Oliveira:** ano?  
**Guilherme Malinski:** eh, Q3, Q4, acho que final de Q3 já meio de Q3 já vai começar sendo falado sobre isso, mas Q4 vai começar a mão na massa, tá? Aí o o principal fator que impede a migração é o caixa. E aí a gente tem que, enfim, eu no geral tenho que entender qual que vai ser a priorização da empresa em relação a home por conta desse problema, tá  
**Natan Rodrigues De Oliveira:** Ah, então, mas eh a questão do caixa é por conta da SCD,  
**Guilherme Malinski:** bom?  
**Natan Rodrigues De Oliveira:** né, que aí é banquinho. É, teria como, ou existe essa conversa de home começar a originar por aqui, mas a gente trafegar para outra scd. Então, contracts também ter um papel de conversar com multd.  
**Guilherme Malinski:** SCD que você fala é eh eu faço a gestão do eh é gestão do contrato, faço a emissão, recebo o template,  
**Natan Rodrigues De Oliveira:** Essa  
**Guilherme Malinski:** faço a emissão do contrato, tenho uma experiência para assinar, uma experiência  
**Natan Rodrigues De Oliveira:** não,  
   
 

### 00:24:35

   
**Guilherme Malinski:** de não.  
**Natan Rodrigues De Oliveira:** eh, SCD é quem paga de fato o  
**Guilherme Malinski:** Sim,  
**Natan Rodrigues De Oliveira:** contrato.  
**Guilherme Malinski:** mas tipo assim, eu tô falando antes, tô falando, a gente encontra que disponibiliza toda a nossa estrutura que a gente tem hoje,  
**Natan Rodrigues De Oliveira:** Aham.  
**Guilherme Malinski:** assinatura, gestão do contrato,  
**Natan Rodrigues De Oliveira:** Isso,  
**Guilherme Malinski:** em tudo e na hora de solicitar um desembolso,  
**Natan Rodrigues De Oliveira:** isso,  
**Guilherme Malinski:** a gente poder desviar para outro canal em home.  
**Natan Rodrigues De Oliveira:** isso, isso aí, porque eu acho que caixa é uma coisa que já sai um pouco aqui da  
**Guilherme Malinski:** Entendi,  
**Natan Rodrigues De Oliveira:** nossa alçada, né?  
**Guilherme Malinski:** cara. Dá,  
**Natan Rodrigues De Oliveira:** Eh,  
**Guilherme Malinski:** eu acho que dá, mano.  
**Natan Rodrigues De Oliveira:** porque aí seria interessante a a gente não precisa ficar dependendo de caixa da da SCD Creditas  
**Guilherme Malinski:** M.  
**Natan Rodrigues De Oliveira:** para poder e trazer home para dentro de casa, literalmente. Mas aí o que o que eu tô comentando, né? Porque lá na SCD o saldo diário geralmente passa ali por por uma média de 10 a 20  
**Guilherme Malinski:** Угуm.  
   
 

### 00:25:23

   
**Natan Rodrigues De Oliveira:** milhões, né? a gente tem esse dinheiro para poder originar os contratos alto e consignado, beleza, a gente consegue originar vários, mas eh 10 milhões eh são três contratos de home, né? Já liquida todo o caixa. Então acho que essa questão do caixa para SCD creditas é uma coisa um pouco mais sensível, mas se a gente conseguir trazer para contracts e contracts fazer essa comunicação multiCD, talvez já seria um ganho, né? a gente faz a a nossa parte e aí acredita se quiser originar aqui dentro de casa com tudo, né? Até scd aí não é uma coisa que fica aqui sob nossa  
**Guilherme Malinski:** Mano, arrepiei, mano. Isso aí é da hora demais, mano.  
**Natan Rodrigues De Oliveira:** responsabilidade.  
**Guilherme Malinski:** Porque no geral, se a gente já tem essa estrutura de multic pronta, no momento que acredita, se tiver um caixa legal pra gente conseguir migrar home, a gente tá com meio caminho andado,  
**Natan Rodrigues De Oliveira:** É só virar a chavinha.  
**Guilherme Malinski:** né?  
**Natan Rodrigues De Oliveira:** É só virar a chavinha.  
**Guilherme Malinski:** A gente tá com meio caminho andado.  
**Natan Rodrigues De Oliveira:** Pode crer.  
**Guilherme Malinski:** Legal.  
   
 

### 00:26:14

   
**Guilherme Malinski:** Não demorou, Natã. Isso é muito da hora, mano. Eu vou colocar até aqui depois no roadmap até dezembro. Aqui eu apaguei algumas coisas, eu tô tentando refinar. E aí aqui eu tô tentando entender a capacidade do time ainda de como que a gente faz, mas eu tô vendo que a gente tá paralelizando sempre três tarefas, né? Um puxa um, um puxa outro. E aí eu queria entender com vocês, tá? Depois eu posso falar com o Henrique também. Assim fica bom para vocês. Vocês gostam de paralelizar duas e fazer um per? Como que vocês gostam de tocar aqui ou três sempre? Tá, tá bom? Qual que é a ideia de vocês aqui? Porque daí eu já vou meio que estruturando, sabe? É que, óbvio que não vai ser três tarefas para júrio, porque algumas vão ser maiores, outras vão ser menores, pode ser que caiba mais, mas só para entender o volume que eu tenho que começar a pensar aqui de discover, de coisa nova, pra gente ter sempre alguma coisa para tá trampando aí, pensando nesses pilares aqui, tá?  
   
 

### 00:27:04

   
**Guilherme Malinski:** Como vocês enxergam ali? Tá tranquilo? Querem solicitar alguma mudança, alguma coisa?  
**Maicon Barbosa Fiuza:** tem funcionado bem. Acho que tá tranquilo assim.  
**Guilherme Malinski:** Bom, demorou. Então daí qualquer coisa, se a gente vê que conforme chega uma tarefa muito grande, a gente pode estar passando um pouco do prazo, a gente vai se organizando, enfim, a gente vai despriorizando alguma coisa. Bom, demorou, mano. Eu anotei isso aqui do Nat. Isso aqui é muito legal, até porque se a gente já tem essa estrutura de multic, a gente vende essa parada de novo e alguma pessoa tem algum outro bancarizador, alguma outra estrutura, fica fácil de utilizar e plugar nesse orquestrador de scda, né? Então fica muito legal também. Mas demorou, galera. Aí aqui conforme a gente for puxando essas tarefas que a gente vai ter em Q2, eu vou vou encher aquele wordmap para Q2 aqui de coisas que a gente tem que fazer pra gente já começa a trazer coisas pro nosso próprio componente pensando em outra BU, pensando em estruturar uma nova jornada na tela, fazer algum ajuste que a gente tem que fazer para trazer mais um ganho.  
   
 

### 00:28:06

   
**Guilherme Malinski:** E aí após isso aqui essa eu apresentar isso aqui lá pra Gabi, eu vou começar a trazer algum indicador legal pra gente. Então, putz, quantas pessoas acessaram a experiência de assinatura e quantas definitivamente assinaram? Isso daí é uma métrica legal pra gente ver se a gente pode ter algum problema na nossa integração ou às vezes é mesmo da existência do cliente, não gostou, enfim. E como que eu posso fazer com que esse cliente consiga voltar atrás, sabe? Então, uma conversa que eu tive com a Érica lá no imperso nunca saiu da minha cabeça, é a gente deixar o cliente editar a oferta dentro do componente de contracts mesmo. Se ele quer trocar alguma coisa, alguma condição, a gente dá alguma chama algum outro componente, mas que isso seja possível, sabe, de alterar essa oferta, acontecer de alguma outra forma ali dentro do nosso componente. Hoje edição de oferta e a gestão da oferta ali, né, do crédito, ele fica com pricing lá. Então, Pricing tem a gestão toda lá das ofertas, os valores, as taxas e aí de alguma forma a gente conseguir utilizar isso em cont, sabe? Enfim, é uma das ideias que eu tava pensando. A gente pode ir conversando durante o discovery que eu vou puxando também, demorou?  
   
 

### 00:29:16

   
**Guilherme Malinski:** Mas enfim, eu acho que era só para mostrar para vocês, tá, galera, os objetivos aqui. Se vocês tiverem alguma dúvida, alguma coisa, vocês me perguntam, tá? Eu tô, vou apresentar paraa Gabi o de Contrax. Ainda eu apresentei só o de trust, que é o que tempo. Apresentei em cinco minutinho lá, já acabou agindo. E ela aprovando aqui, se ela tiver alguma outra sugestão, eu ajusto, trago pra gente aqui, a gente já começa a mapear as iniciativas todas aqui até dezembro,  
**Natan Rodrigues De Oliveira:** Ô, ô, Gui,  
**Guilherme Malinski:** beleza?  
**Natan Rodrigues De Oliveira:** só um outro ponto aí, cara. Eu acho que para para isso que eu vou colocar, talvez seria bom a gente conversar ali com Aurélio, com Henrique e tal, mas será que cabe dentro do objetivo dois, já que aquele aquele épico basicamente mata aí do K1 até até o K4? Será que também dá pra gente colocar a questão da migração de contracts pra infraestrutura da Fintec, considerando também a migração do banco de dados?  
**Guilherme Malinski:** A migração da estrutura de contrax para fintec, ela envolve o quê?  
   
 

### 00:30:09

   
**Guilherme Malinski:** Você fala tanto o banco de dados quanto o que mais?  
**Natan Rodrigues De Oliveira:** Mano, tudo tudo tudo tudo tudo tudo. M.  
**Maicon Barbosa Fiuza:** pensando um pouco sobre esse ponto, porque eu acho que a gente ainda conversaria aqui do lado scd, né, por causa do banquinho. Então, meio que a gente vai para lá, mas a gente já tem que continuar batendo para cá, né? Hoje em dia, quando a gente vai investigar alguma coisa, a gente acaba tendo que ficar com um data do Dog aberto na scd e o outro na crítico, né? Eu acho que é meio que ia melhorar, né? Que a gente ia tá de do lado de lá, mas a gente ainda ia ter coisa do lado da scd, né?  
**Natan Rodrigues De Oliveira:** Sim, pode crer. Mas tem o o contrário também é verdade. a gente tem muita comunicação com a Fintec e aí a gente também,  
**Maicon Barbosa Fiuza:** Hum.  
**Natan Rodrigues De Oliveira:** né, precisa fazer esse esse ponto,  
**Maicon Barbosa Fiuza:** É.  
**Natan Rodrigues De Oliveira:** mas o o ponto principal é que o contracts ele tá meio que perdido dentro da infraestrutura da scd, porque contracts não é exatamente scd, né?  
   
 

### 00:31:10

   
**Natan Rodrigues De Oliveira:** A gente vai a gente vai se comunicar a partir a partir de agora, não, né? Pode ser que no futuro a gente se comunique com multic, então não necessariamente a gente vai ficar dentro da infraestrutura da scditas.  
**Maicon Barbosa Fiuza:** B  
**Natan Rodrigues De Oliveira:** E aí tem um ponto que eu acho que seria importante, é a gente segregar de fato o que que é fintec e o que que é scd, porque se a gente começa a falar que contrix é fintec, mas está dentro da estrutura da da scd, pode ser que tenha alguma coisa legal ali que a gente esteja interferindo. Então tem um risco legal, tem um risco legal real, mas também tem a questão de padronização de de infraestrutura, né? A gente tem que tá do lado que a gente que a gente tá, né? a gente tem que tá na infraestrutura do eh daquilo que a gente pertence. Então, no caso, seria fintec. Mas, ô, Gui, só esse K5, por exemplo, eu sinceramente, mano, eu acho que ele só ele é um trimestre inteiro, tá ligado?  
**Guilherme Malinski:** Pô, demorou,  
**Natan Rodrigues De Oliveira:** E a gente tem e a gente tem a gente tem três pessoas  
   
 

### 00:32:08

   
**Guilherme Malinski:** mano. Vou  
**Natan Rodrigues De Oliveira:** aqui, eh, deviss, né? três devs aqui. E eu acho que,  
**Guilherme Malinski:** fazer,  
**Natan Rodrigues De Oliveira:** mano, talvez a gente conseguiria liberar só uma pessoa para fazer as coisas de de produto, negócios ali, entendeu? Duas pessoas teriam que ficar focadas só nisso, porque eh para além de ser uma coisa complexa, ela também é muito delicada. a gente vai est lidando com migração de dados legados para uma nova base.  
**Guilherme Malinski:** eu não sei se é o mesmo esforço, mas lá em seguros A galera tava migrando de um banco lá, mano. Esqueci o nome do banco agora, mas não sei. A gente tinha um monte de banco lá e entrou até uma consultoria aqui dentro que era a consultoria da, esqueci o nome também, Keiros. Aí veio a Keiros para cá para fazer essa migração. Demorou uns seis meses, eu acho, para fazer tudo assim. Era só para migrar de um banco de dados pro outro, né? Criar novamente as tabelas, popular as tabelas. É tudo isso, né?  
   
 

### 00:33:05

   
**Guilherme Malinski:** Tem que fazer tudo do zero, né? passar de lá para cá.  
**Natan Rodrigues De Oliveira:** Ah, aí Michael e Renata podem me ajudar, mas um ganho que eu penso é diminuir eh diminuir o tempo de diminuir o tempo de buscas, entendimento de incidentes. Por exemplo, quando acontece um incidente, a gente, como a gente vai estar na estrutura da Fintec, é muito mais fácil eu pegar por um ID e descobrir os outros IDs de plataforma, por exemplo, vai ser muito mais fácil. banquinho não sabe nenhum ID de plataforma praticamente. E o outro também é como a gente pode, a gente vai para um para um banco, um banco relacional, a gente vai ter estruturas um pouco mais apartadas e não um monte de Jzon dentro de um um mesmo documento. As buscas também vão ser melhores, a gente pode reduzir eh tempo de latência. Então, SLAS, SLOS, SLIS, a gente pode reduzir isso também, tá? Além de ter um pouco mais de confiabilidade, acho que o mongo para o nosso caso de uso não faz sentido nenhum. Acho que esses dois pontos aí que eu posso acrescentar, Renata, Michel, vocês têm algum ponto a mais aí.  
   
 

### 00:34:41

   
**Natan Rodrigues De Oliveira:** M.  
**Renata Dias Batista:** Eu acho que esses são os principais mesmo. M.  
**Guilherme Malinski:** Não demorou, porque daí eh eu falo com o Aurélio e aí a gente fala todo mundo junto sobre esse item aqui, enfim, mais paraas próximas semanas, porque ele é muito bom, tá? ele se encaixa muito no objetivo dois. Aqui é uma coisa que a gente quer fazer, é muito boa pro componente ficar mais robusto, a gente conseguir. E aí aqui ele ele também conecta com o de baixo, né? Pra gente ter bastante observabilidade aqui das coisas que a gente tá fazendo, facilitar quando a gente for fazer uma busca. A gente tem domínio dos IDs que o Nat falou, fica mais fácil de fazer uma busca ali sobre algum incidente que aconteceu e já identificar um problema. Então ele bem relacionado aqui com o TR, mano. Super top aí também, tá? Eh, eu vou ver como que eu saio com esse acionável aqui também com a galera lá e eu marcando a agenda a gente apresenta e ver qual que é a priorização da empresa também sobre esses aqui, tá? E aí o Henrique voltando também acho que ele dá essa moral aí também com a gente lá com a prova.  
   
 

### 00:35:43

   
**Guilherme Malinski:** Belê, manos? É isso. Obrigado aí todo mundo que acompanhou então essa planin aí. Eu vou apresentar paraa Gabi provavelmente amanhã no ano a que eu tenho com ela e já finalizo aqui. E eu devo trazer pra gente ali na semana eu não sei, mas acho que na semana que vem eu já consigo trazer o essas outras tarefas aqui, tá? Para quando a gente finalizar essas essas duas aqui, a gente já ter mais duas ali engatilhadas e aí só começar a olhar pra frente, não de imediato pras semanas que vem aqui, tá? da gente ter sempre uma folga ali para trabalhar com calma e eu também estruturar um word legal aqui para Q3 e Q4 também, tá? E aí conforme a gente for aqui, conforme a gente for vendo o caminho que a empresa vai tomando, a gente vai organizando, mas sempre vai ter uma parada, um backlog legal aqui para nós. Belê?  
**Natan Rodrigues De Oliveira:** Boa.  
**Guilherme Malinski:** Fechou, galera? É isso tudo. Fechou?  
**Natan Rodrigues De Oliveira:** Valeu, Gui.  
**Guilherme Malinski:** Valeu,  
**Renata Dias Batista:** Beleza.  
**Guilherme Malinski:** galera.  
**Maicon Barbosa Fiuza:** Olha,  
**Guilherme Malinski:** Jun.  
**Renata Dias Batista:** Até mais.  
**Erika Miwa Takahama:** Valeu,  
**Natan Rodrigues De Oliveira:** Valeu,  
**Erika Miwa Takahama:** pessoal.  
**Natan Rodrigues De Oliveira:** pessoal.  
**Renata Dias Batista:** M.  
**Natan Rodrigues De Oliveira:** C.  
   
 

### A transcrição foi encerrada após 00:36:48

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr