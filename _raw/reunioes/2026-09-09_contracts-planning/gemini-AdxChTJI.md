# **ð Observações**  

 set. 9, 2026

## **\[Contracts\] Planning**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Planning](https://calendar.google.com/calendar/event?eid=M2tjOTdwdGNjMTZ2c2ZuZW1namZuNDlrMXNfMjAyNjA5MDlUMTgwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) [CCB Mãe](https://docs.google.com/spreadsheets/d/1zXI5W7KNjIHoefr0_JttzIl4s2-gFbRDjYy7p4aOQ_k/edit?usp=drivesdk)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1HDlukgEtyezygvQsMF0vUhHqoVnYBj0XMlIAdxChTJI/edit?usp=drive_web&tab=t.r8sb00did1yl) 

  
  

### **Resumo**

Reunião de alinhamento com foco em Auto Equity e contratos e migração.  
  
**Fluxo de Auto Equity**  
Discussão sobre a falta de avanço em ticket de componentes. Esclarecimento sobre a leitura da LAAP para definir o fluxo de processamento.  
  
**Adequação de Contratos**  
Verificação de ajuste de token em SMS como pendência principal. Decisão imediata de bloquear edições diretas em templates no sistema Cong.  
  
**Agnóstico de Fornecedores**  
Apresentação de estudo sobre fornecedores alternativos de assinatura. Andamento de spike para desacoplar sistema do ClickSign.

  
  

### **Decisões**

## **Alinhada**

  - **Bloqueio temporário de edições de templates** Estabelecido o bloqueio de edições diretas de templates de contrato no Cong com exigência de validação prévia pelo time até que uma solução automatizada seja implementada.
  - **Adoção de arquitetura de longo prazo** Definida a priorização exclusiva do caminho de médio e longo prazo para remover o contexto de CCB mãe do contract e direcionar a tratativa para o Luan.

  
  

### **Próximas etapas**

  - \[Natan Rodrigues De Oliveira\] Apoiar Ticket: Verificar com Renata sobre o ticket de componentes para entender se ela precisa de apoio ou se há um problema na leitura da LAP pelo widget.
  - \[Guilherme Malinski\] Alinhar Prioridades: Verificar com Tati a priorização da reestruturação e estruturação de contracts para avaliar necessidade de apoio do time.
  - \[O grupo\] Ajustar Dívidas BSP: Ajustar o comportamento da plataforma para não preencher dívidas extras na plataforma de BSP, mantendo apenas o alerta visual.
  - \[Guilherme Malinski\] Estudar Fornecedores: Estudar a solução adicional de fornecedor de assinatura baseando-se no estudo da Erika e definir passos de implementação.
  - \[Renato Filippelli\] Bloquear Edições: Bloquear edições de templates de contrato no Cong para evitar riscos de imagem, enquanto uma solução definitiva é desenvolvida.
  - \[Guilherme Malinski\] Comunicar Bloqueio: Comunicar as áreas de produto sobre o bloqueio de edição de templates no Cong e orientar o acionamento via Slack para ajustes.
  - \[O grupo\] Validar Templates: Desenvolver implementação sistêmica para validação de variáveis em templates de contrato.
  - \[Guilherme Malinski\] Comunicar bloqueio: Enviar mensagem no canal da equipe comunicando o bloqueio dos templates de contrato para garantir a segurança a curto prazo enquanto a solução definitiva é desenvolvida.
  - \[Guilherme Malinski\] Preparar Spike: Preparar uma spike na quinta-feira para propor a solução do item discutido. O objetivo é viabilizar o estudo técnico e o planejamento da tarefa.

  
  

### **Detalhes**

  - **Ticket de Acompanhamento do Fluxo de Auto Equity**: Natan Rodrigues De Oliveira e Renato Filippelli discutiram a falta de avanço em um ticket compartilhado por Lucas Souza sobre componentes. Identificaram confusão sobre a leitura da "LAAP" e sua relação com o fluxo de "Auto Equity", esclarecendo que a leitura deve ocorrer para determinar se o fluxo de processamento é o novo ou o antigo ([00:00:36](https://docs.google.com/document/d/1HDlukgEtyezygvQsMF0vUhHqoVnYBj0XMlIAdxChTJI/edit?ouid=108913238464406425154#heading=h.2l49c8a01r20)).
  - **Adequação de Auto Equity à Nova Esteira de Contratos**: Guilherme Malinski verificou que o ajuste do token em "SMS" é a principal pendência para a adequação de "Auto Equity" na nova esteira. O time de estruturação está priorizando o tema da "tag" e, posteriormente, analisará a integração com contratos, com Renato Filippelli observando que o time de estruturação preferiu não adotar a nova estrutura de contratos inicialmente por falta de confiança na implementação ([00:05:58](https://docs.google.com/document/d/1HDlukgEtyezygvQsMF0vUhHqoVnYBj0XMlIAdxChTJI/edit?ouid=108913238464406425154#heading=h.iu1d7l3oanvv)).
  - **Migração e Novos Temas de Produto**: Guilherme Malinski confirmou que a migração de "SCD" para "Creditas Fintec" segue em andamento com Maicon Barbosa Fiuza. Foram citados temas para o quarto trimestre, incluindo a análise da API 1.9 ou 3.0, que não teve progressos, e o planejamento para o contexto de "CCB mãe" no componente "Lance", que será discutido em uma agenda específica ([00:08:13](https://docs.google.com/document/d/1HDlukgEtyezygvQsMF0vUhHqoVnYBj0XMlIAdxChTJI/edit?ouid=108913238464406425154#heading=h.uc7wqc2rr603)).
  - **Ajuste na Tarifa de Reavaliação**: Guilherme Malinski iniciou o alinhamento com Miriam e o time contábil do "Bank" sobre a tarifa de reavaliação. O processo já envolve o time de "Pricing" e a estruturação das minutas. O objetivo é consumir informações de "Pricing" e preencher templates, com Guilherme Malinski incluindo Renato Filippelli na comunicação para acompanhamento do contexto ([00:10:09](https://docs.google.com/document/d/1HDlukgEtyezygvQsMF0vUhHqoVnYBj0XMlIAdxChTJI/edit?ouid=108913238464406425154#heading=h.aafgzs8z332)).
  - **Ajustes Operacionais em Dívidas Extras (BSP)**: Guilherme Malinski planeja refinar a correção de um erro operacional na plataforma "BSP", onde dívidas extras aparecem indevidamente, desbloqueando botões de pagamento e induzindo analistas a erros. A solução imediata será ajustar o preenchimento apenas no cartão de alerta, mantendo a necessidade de revisão manual dos valores até que o fluxo automatizado de débitos seja implementado ([00:11:07](https://docs.google.com/document/d/1HDlukgEtyezygvQsMF0vUhHqoVnYBj0XMlIAdxChTJI/edit?ouid=108913238464406425154#heading=h.m11f5y1xjwn8)).
  - **Estudo de Fornecedores de Assinatura**: Guilherme Malinski apresentou um estudo, baseado em pesquisa de Erika Miwa Takahama, para avaliar fornecedores alternativos de assinatura além do "ClickSign", como o "DocuSign". O objetivo é criar redundância e contingência na esteira, permitindo a continuidade do processo caso um fornecedor esteja indisponível, similar ao modelo utilizado na "Intrust" para documentoscopia ([00:13:24](https://docs.google.com/document/d/1HDlukgEtyezygvQsMF0vUhHqoVnYBj0XMlIAdxChTJI/edit?ouid=108913238464406425154#heading=h.mbg05id7su50)).
  - **Monitoramento de Leads com CCB Mãe**: Guilherme Malinski criou uma tabela para monitorar leads que passaram 90 dias do pagamento, permitindo identificar quais clientes precisarão da tarifa de reavaliação no "top up". Este controle é urgente e está sendo acompanhado com as equipes responsáveis ([00:15:38](https://docs.google.com/document/d/1HDlukgEtyezygvQsMF0vUhHqoVnYBj0XMlIAdxChTJI/edit?ouid=108913238464406425154#heading=h.gfc4odnnyzt5)).
  - **Spike para Agnóstico de Fornecedores**: Renato Filippelli e Maicon Barbosa Fiuza discutiram a necessidade de tornar o "SGM" agnóstico quanto ao fornecedor de assinaturas. Natan Rodrigues De Oliveira esclareceu que já existe um "spike" em andamento para antecipar alterações e desacoplar o sistema do "ClickSign", com Henrique Luiz Sousa compartilhando o link do card para acompanhamento, visando preparar a arquitetura para múltiplos provedores ([00:16:58](https://docs.google.com/document/d/1HDlukgEtyezygvQsMF0vUhHqoVnYBj0XMlIAdxChTJI/edit?ouid=108913238464406425154#heading=h.n9b6l3q7aglf)).
  - **Mitigação de Riscos em Templates de Contrato**: Renato Filippelli trouxe uma preocupação crítica sobre o risco de informações ausentes nos contratos, citando um incidente anterior no "consignado" referente ao FGTS. O grupo discutiu a necessidade de um processo de bloqueio para edições diretas em templates, visando evitar falhas sistêmicas até que uma solução automatizada de validação esteja pronta ([00:20:36](https://docs.google.com/document/d/1HDlukgEtyezygvQsMF0vUhHqoVnYBj0XMlIAdxChTJI/edit?ouid=108913238464406425154#heading=h.se2ur8ol9r1v)).
  - **Plano de Bloqueio e Comunicação para Templates**: O time decidiu, como medida imediata, bloquear edições diretas nos templates no sistema "Cong". Guilherme Malinski se comprometeu a comunicar os times de produto, orientando que solicitações de alteração sejam enviadas diretamente ao time para acompanhamento, enquanto Natan Rodrigues De Oliveira e a equipe trabalham em uma solução automatizada de validação de variáveis em curto prazo ([00:24:55](https://docs.google.com/document/d/1HDlukgEtyezygvQsMF0vUhHqoVnYBj0XMlIAdxChTJI/edit?ouid=108913238464406425154#heading=h.gjz9929pihcj)) ([00:37:27](https://docs.google.com/document/d/1HDlukgEtyezygvQsMF0vUhHqoVnYBj0XMlIAdxChTJI/edit?ouid=108913238464406425154#heading=h.gfhf0na8hg0t)).
  - **Estratégia para a Baixa de Gravame e CCB Mãe**: O grupo discutiu a automação da baixa de gravame e o papel da "CCB mãe". Renato Filippelli e Guilherme Malinski esclareceram que, em vez de criar soluções temporárias, o objetivo é focar na solução ideal de médio e longo prazo dentro da aplicação "Lond". A estratégia é não bloquear a entrega atual, mantendo o processo manual até que a nova estrutura seja viabilizada, decisão que será apresentada a Gabi ([00:43:06](https://docs.google.com/document/d/1HDlukgEtyezygvQsMF0vUhHqoVnYBj0XMlIAdxChTJI/edit?ouid=108913238464406425154#heading=h.qk06z7sbm9ba)) ([00:47:24](https://docs.google.com/document/d/1HDlukgEtyezygvQsMF0vUhHqoVnYBj0XMlIAdxChTJI/edit?ouid=108913238464406425154#heading=h.747hccei3ixh)).
  - **Resolução de Erro em Lead de Teste**: Após a reunião, Natan Rodrigues De Oliveira solicitou ajuda a Renato Filippelli para investigar um erro no fluxo de "LAAP" em um lead. Eles identificaram que um estágio de "Backoffice" havia sido aprovado automaticamente em uma data antiga (dia 3), gerando confusão. Natan Rodrigues De Oliveira optou por criar um novo lead para continuar os testes ([00:52:37](https://docs.google.com/document/d/1HDlukgEtyezygvQsMF0vUhHqoVnYBj0XMlIAdxChTJI/edit?ouid=108913238464406425154#heading=h.5rv5uedpkd8k)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=HB-8XkjJtiuuyzBI3GtfDxIQOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 9, 2026

## **\[Contracts\] Planning - Transcrição**

### **00:00:36**

  

**Renato Filippelli:** Super. Você

**Natan Rodrigues De Oliveira:** Hello, tudo bem? Tranquilo. Escuridão, mano.

**Renato Filippelli:** tá mais escuro hoje, né? Tô sem sol.

**Natan Rodrigues De Oliveira:** Também tá chovendo, né?

**Guilherme Malinski:** E aí, galera?

**Natan Rodrigues De Oliveira:** E aí,

**Renato Filippelli:** Hello Oh.

**Maicon Barbosa Fiuza:** E aí, gente, boa tarde.

**Guilherme Malinski:** E aí,

**Natan Rodrigues De Oliveira:** tarde.

**Guilherme Malinski:** Maicon?

**Maicon Barbosa Fiuza:** Beleza.

**Guilherme Malinski:** Não.

**Renato Filippelli:** Fando alpa

**Guilherme Malinski:** Boa. No.

**Natan Rodrigues De Oliveira:** Ô Renato, aquele ticket que você comentou que o Lucas Souza, o PM M. de componentes compartilhou com a gente. Eh, parece que assim, eh, pelo menos pelo ticket, a gente não teve nenhum nenhum avanço, tá? Eu posso ver com a Renata quando ela voltar se ela precisa de algum apoio ali.

**Renato Filippelli:** Bom, você sabe dizer se é isolado Oh.

**Natan Rodrigues De Oliveira:** Cara, parece que é isolado, tá? Até pelo que eles comentaram aqui, mas eh tem tem só um ponto ali que eles colocaram que eu não eu não eu não entendi direito do porque a gente tá lendo a LAP.

  
  

### **00:03:28**

  

**Natan Rodrigues De Oliveira:** lá pelo nosso edit. Mas aí eu tô vendo ali, quer dizer, eu posso ver com a Renata quando eu quando eles chegarem, até porque o a nossa o plataforma ID que a gente tem que ler pelo widget tem que ser o CTC, né? Aí talvez seja esse um dos problemas.

**Renato Filippelli:** É, pelo que eu lembro, tem a LAAP barract TC

**Natan Rodrigues De Oliveira:** Putz, é isso?

**Renato Filippelli:** quando vai acar.

**Natan Rodrigues De Oliveira:** Eu não sabia. Isso eu não sabia não.

**Renato Filippelli:** Mas aí o a gente lê a LAP para ver se vai pro fluxo novo ou antigo.

**Natan Rodrigues De Oliveira:** Ah, tá. A LAP então pertence ao fluxo de auto equity, né?

**Renato Filippelli:** Isso.

**Natan Rodrigues De Oliveira:** Entendi. Vou mencionar ali.

**Erika Miwa Takahama:** Boa tarde,

**Natan Rodrigues De Oliveira:** Tarde.

**Maicon Barbosa Fiuza:** Tarde.

**Renato Filippelli:** Tar. Eu

**Guilherme Malinski:** Esperar mais uns minutinhos para ver se a revenda. Daí a gente já puxa.

**Natan Rodrigues De Oliveira:** Acho que ela não vai vir não,

**Renato Filippelli:** não vem.

**Natan Rodrigues De Oliveira:** tá?

  
  

### **00:05:05**

  

**Guilherme Malinski:** Ah, ela avisou no canal.

**Renato Filippelli:** na dele.

**Natan Rodrigues De Oliveira:** Ais hoje na dele.

**Guilherme Malinski:** Ah, boa. Beleza. Só ajustar um negócio aqui. Eu já compartilhei a tela aqui.

**Renato Filippelli:** Fala o número, Nat de 0 a 10. Três. Ah,

**Guilherme Malinski:** Que o Nat é seu preferido,

**Renato Filippelli:** era para falar.

**Natan Rodrigues De Oliveira:** Ah, perdão,

**Guilherme Malinski:** então?

**Natan Rodrigues De Oliveira:** perdão.

**Renato Filippelli:** Não, que a gente tá falando junto.

**Guilherme Malinski:** Ah, tá. Achei que o Nat era o preferido aí já.

**Natan Rodrigues De Oliveira:** Eu pensei em sete. Eu pensei em sete. O Renato.

**Guilherme Malinski:** Tem quatro pessoas na delã. Falei:"Pô, cara, querido do Renato aí.

**Renato Filippelli:** O que a gente tá falando ao mesmo tempo. Queria ver se tinha alguma conexão na mente também, mas não.

**Natan Rodrigues De Oliveira:** Sincronizado,

**Renato Filippelli:** M.

**Natan Rodrigues De Oliveira:** pô. Olha aí.

**Guilherme Malinski:** Boa.

  
  

### **00:05:58**

  

**Guilherme Malinski:** Kom. tirar a tela aqui. Boa.

**Renato Filippelli:** f\*\*\*.

**Guilherme Malinski:** Então, galera, a gente tá aqui na segunda semana de setembro. Eu considerei a semana passada como o início da semana aqui do de setembro, por mais ter iniciado ali na terça. E aí aqui, galera, só para me atualizar, esse tema aqui de adequar a autoequity nova esteira em contracts tem como pendência apenas esse ajuste do token, que é o que a gente tava tocando e teve agenda hoje cedo, né? Ou tem mais alguma coisa para fazer? Se vocês acompanharam do dos reports da Renata ali.

**Renato Filippelli:** pensando

**Guilherme Malinski:** Essa, pelo que eu lembro, a gente tinha conseguido colocar, mas tava com esse problema do token lá, né, no SMS. Acho que era a única coisa que ela tinha comentado.

**Renato Filippelli:** É, o que não tá aí não foi reestruturação, né, Gui? pessoal não quis subir pro não quis adequar paraa nova estrutura de contracts.

**Guilherme Malinski:** Ah, o time de reestruturação e estruturação, né? Tá.

**Renato Filippelli:** Isso o que talvez precisa

**Guilherme Malinski:** É, esse daí eu tô, eu fiquei sabendo ali com a Tati também.

  
  

### **00:07:11**

  

**Renato Filippelli:** de a gente apoiar em algum momento. Acho que eles estão puxando isso do lado deles, se eu não me engano.

**Guilherme Malinski:** Sim, eles estão só dando prioridade lá para esse tema da tag, se eu não me engano, por enquanto, e aí depois eles vão olhar para essa etapa aqui de contrato, que é o que vai faltar ali na experiência deles. Mas eu vou ver certinho com a Tati lá quando que eles querem priorizar, pra gente ver se vai precisar apoiá-los aqui. Porque eu eu fiquei com uma dúvida, eu lembro que o Renan comentou que uma vez que a gente faz o ajuste para uma esteira, a reestruturação estruturação conseguiria se adaptar para usar aqui também.

**Renato Filippelli:** É, mas eles forçaram na mão, não queria ir porque eles não estavam confiantes da do Acho que tinha

**Guilherme Malinski:** Ah, entendi.

**Renato Filippelli:** algumas alguns ajustes que precisava fazer por eles estarem implementando ainda em em conta algumas coisas, sabe?

**Guilherme Malinski:** Tá.

**Renato Filippelli:** Aí eles separaram em duas duas frentes. Na verdade a gente foi Forel Luan foi e agora precisa, eles precisam priorizar. Pelo que eu entendi da Tati, acho que depois da de que você comentou, né, de alguma entrega deles,

  
  

### **00:08:13**

  

**Guilherme Malinski:** da tag aí,

**Renato Filippelli:** eles vão puxar isso.

**Guilherme Malinski:** tá? Mas aí, tipo, eles puxando do lado deles, eles vão eh, o que que a gente vai precisar apoiar eles aqui? Não sei se eu entendi.

**Renato Filippelli:** Não sei também,

**Guilherme Malinski:** Entendi.

**Renato Filippelli:** tá?

**Guilherme Malinski:** É só surgir a necessidade ali mesmo.

**Renato Filippelli:** Ah.

**Guilherme Malinski:** Tá, tá bom. Eu, eu qualquer coisa eu vejo certinho com a Tátic quando que eles vão puxar. Quando ela começar a puxar, eu tento entender lá se vai ter alguma coisa pra gente. Mas beleza, boa. Aí a gente tá na tarefa de migrar de SCD para Creditas Fintec, que é o que tá aqui também, que é o que o Maicon tem puxado ali dividindo outras tarefas também. E é isso que eu tenho visibilidade que a gente tá tocando aqui por enquanto, tá? Eu não sei se tem algum outro tema que a gente tem puxado para olhar, se tá faltando alguma coisa aqui. Boa. E aí eu trouxe aqui também algumas outras coisas que talvez devam entrar aqui na na nas próximas semanas pra gente ir puxando, tá?

  
  

### **00:09:05**

  

**Guilherme Malinski:** E possivelmente vai escorregar aqui para Q4 também. Uma delas que eu fico com dúvida é esse ajuste aqui dessa API 1.9 ou 3.0. A gente chegou a puxar alguma coisa dela nesse meio tempo ali ou ainda não para olhar pros outros sistemas lá.

**Renato Filippelli:** Não.

**Guilherme Malinski:** Tá beleza. Então tranquilo. Tem ela aqui que tá ficando aqui também. vai ter essa tarefa aqui que tá com esse nome, mas talvez não seja muito bem esse nome, que a gente vai ter uma agenda amanhã para falar um pouco mais de CCB mãe, tá? A gente tá com algumas estratégias e oportunidades de como que a gente consegue dividir esse contexto de CCB mãe para ficar no componente que ele deve ficar, que seria lá em Lance. Só que dentro desse processo, a gente tem que mapear todos os US cases, tem que construir a várias mãos aqui esse processo, né? Então, amanhã a gente vai ter agenda lá para refinar um pouco melhor esse tema, mas possivelmente vai cair alguma coisa pra gente puxar aqui em contex, tá? Ou a gente criar uma um time para olhar para isso. Uma pessoa daqui apoia nesse tema aqui, a gente vai ver certinho como que vai ser, mas possivelmente vai ter um esforço de alguém daqui, tá?

  
  

### **00:10:09**

  

**Guilherme Malinski:** Tem esse aqui que é da tarifa de reavaliação. Eu já chamei a Miriam hoje para perguntar para ela o que que a gente teria que fazer lá no sistema contábil de bank. Pedi para ela me dar um pouco mais de contexto lá do de como que funciona. Chamei a EL deles também para apoiar a gente, ver se alguém consegue também disponibilizar algum Dev para apoiar a gente para fazer alguma coisa, alguma descoberta lá. Comecei comecei o assunto hoje, ela não respondeu ainda, dei o contexto para ela dessa tag também. já tá em andamento com Pricing, já foi ajustado as minutas lá pelo time de reestruturação. Deixei claro lá também os nossos próximos passos que daí eu a gente vai consumir essas informações de pricing a partir do pricing de daap vai vir essa tag, a gente vai preencher lá o template. Só que a partir disso a gente vai ter que linkar essas coisas lá dentro do sistema contábel pedir um pouco mais de contexto lá e incluir o Felipe também. Acho que eu só não pus o Renato na trad, cara. Eu vou pôr o Renato lá também para pegar contexto,

**Renato Filippelli:** Ah, não.

**Guilherme Malinski:** mas pode ficar lá. Você não precisa falar nada não, mas você pode ficar lá só para você acompanhar se você quiser.

  
  

### **00:11:07**

  

**Renato Filippelli:** Ah.

**Guilherme Malinski:** Coloquei aqui também. Boa. Aí tem o contract in home, que eu já comecei a mapear ali os próximos passos que eu tinha parado. Eu vou mandar lá no canal temporária que eu criei para dar continuidade nesse tema aqui que ficou. Tem um outro que me que a Nai me trouxe que é este de ajuste em dívidas extras em BSP. Eu devo tentar trazer pra gente na agenda de amanhã do refinamento,

**Renato Filippelli:** อ

**Guilherme Malinski:** tá? Na quinta ali das duas às três. Por isso que eu tô deixando mais ou menos alguns temas em cins aqui nessa no meio dessa semana que é pensando que eu vou conseguir trazê-los até quinta-feira ali pra gente, tá? Esse aqui é certeza que já tá refinado ali. O que que tem que fazer? Esse daqui eu tenho que esperar a Miriam me dar mais contexto que precisa fazer, mas eu já consigo trazer esse aqui das dívidas, tá? Aí resumindo rapidamente, o que que é esse aqui?

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** Hoje. E quando o time de autoec informa lá na Lap o valor total de débitos a serem quitados, lá no banquinho, a gente tá mandando tanto naquele card em vermelho que alerta que tem dívidas, quanto preenchendo direto na plataforma de BSP essas dívidas extras.

  
  

### **00:12:17**

  

**Guilherme Malinski:** Pelo que eles comentaram, o card vermelho teria que vir preenchido, mas dentro da plataforma não deveria, porque isso desbloqueia um botão lá, que é o botão para solicitar o pagamento. Isso pode induzir a erro operacional lá dos analistas na hora de seguir com aquele lead no banquinho, tá? Eu vou trazer isso mais estruturado ali amanhã para vocês,

**Renato Filippelli:** Ja.

**Guilherme Malinski:** mas é rapidamente aqui o contexto, tá? Isso daqui abre uma brecha ali para um um erro operacional. Eu eu questionei bastante esse ajuste porque no fim do dia eles sempre revisam ali o valor total dos débitos antes de pagar. Então é, enfim, eu questionei bastante para ver se precisava mesmo fazer isso, porque em algum momento vai ter um fluxo automatizado de débitos bem futuro, não é nada para agora, mas que isso já ia ficar assim em algum momento, sabe? Mas enfim, eles falaram lá que pro dia a dia atrapalha um pouco esse fluxo deles, é um pouco fora do que eles já estão acostumados. Então eu entendi a necessidade lá com a Na, ela trouxe dos analistas dela lá. Então acho que a gente vai precisar fazer esse ajuste mesmo aqui, tá? Pelo que eu vi, é uma coisa muito simples lá, é uma, a gente já tá mandando a informação, é só fazer ela não preencher lá na plataforma deles, tá?

  
  

### **00:13:24**

  

**Renato Filippelli:** Так.

**Guilherme Malinski:** Acho que é só gerar o alerta de que tem débitos e eles seguem com o resto lá por enquanto, enquanto esse fluxo de débitos não tá redondo. Beleza? Eh, eu, a Érica fez um estudo bem legal de solução adicional ali de fornecedor. Na verdade, foi pro com outro objetivo, mas eu tô olhando o material que ela montou, que é quase um benchmark com outros fornecedores de assinatura. E o que que cada um tem de benefício ali de IUX com IA, com experiência para assinatura, eh quais os concorrentes que utilizam aquele aquela experiência de assinatura para que a gente já comece a conseguir estudar para ver qual que pode ser uma solução adicional aqui pra gente, tá? pra gente começar a falar desse cara aqui em Q4, que daí nada mais é o seguinte, no momento que um produto chama contract para começar a experiência de assinatura e confecção de contrato, a gente usa a Clicks hoje para fazer essa etapa. Se a Clicks não tá disponível,

**Henrique Luiz Sousa:** Yeah.

**Guilherme Malinski:** a gente direciona para outro fornecedor fazer a confecção,

**Natan Rodrigues De Oliveira:** He.

**Guilherme Malinski:** geração de assinaturas e envio pros clientes assinarem, tá? A gente tem uma solução parecida com essa intrust lá para documentoscopia, né?

  
  

### **00:14:39**

  

**Guilherme Malinski:** Coletar o documento de identidade, validar esse documento do cliente e biometria também. A gente chama biometria, se a cerasa não tá disponível, a gente manda pro outro fornecedor que hoje é o único lá. E aí a gente cria aqui um um sistema de contingência bem legal aqui e deixa o cliente seguir na esteira, independente se aquele fornecedor tá fora ou não, né? A gente sempre adiciono na a outra etapa ali. Então esse daqui eu já vou aproveitar o estudo que ela puxou para ver qual que faz mais sentido. Pelo que eu já vi lá docinha a mais top, então a gente já tem contratado também. Eu só vou começar a estudar lá também o restante, como que faz para seguir aqui? O que que a gente precisa alinhar de contrato com legal também? Porque a experiência da Docsh, pelo que eu vi, eles têm aquela assinatura que é a assinatura digital, que é que você assina na tela. Eu não sei se dá para trocar o modelo, eu preciso validar isso também, porque eu sei que ligou resistente em trocar esse modelo hoje da ClickS de token para essa assinatura digital. Mas acho que são esses os temas aqui, tá? Que eu tô retomando.

  
  

### **00:15:38**

  

**Guilherme Malinski:** Amanhã já consigo trazer essa tarefa da dívidas extras aqui. Se tudo der certo, eu dar tag aqui com a Miriam lá e o pessoal de Bank me dando um apoio no que que a gente precisa alterar. Eu já consigo trazer o quanto antes pra gente mexer que vai impactar aqui também, tá? Eu montei também uma tabela que eu consigo acompanhar todos os leads que já passaram com CCB mãe e quais estão com alerta aqui que já passaram um período de 90 dias, porque só após 90 dias de que o cliente já entrou aqui com a gente do dia de pagamento dele que a gente pode cobrar essa ataque dele. Vou mandar aqui só para quem quiser ver, mas precisa ver também quem não quiser. Mas eu queria essa tabelinha aqui que ela vai alertando ali sempre que passar de 90 dias que esses leads podem ser os próximos a pedir um top e eles podem eles vão precisar ter essa tarifa de de reavaliação ali na no topup quando eles forem pedir, né? Então é um tema bem urgente ali que eu tô andando andamento com o pessoal ali, tá? Pode falar aí, ô Renato.

**Renato Filippelli:** Eh, cara, antes de ir para fornecedor, talvez o que a gente tenha aqui no time é uma um estudo deixar a aplicação preparada para mais de um fornecedor, sabe?

  
  

### **00:16:58**

  

**Guilherme Malinski:** É, isso aqui é um estudo, tá, que eu tô fazendo. Ele tá até em azul aqui, que é de produto, que eu só tô fazendo um estudo aqui primeiro. Isso daqui vai virar possivelmente só uma definição ali de qual seria para depois a gente puxar tudo que a gente vai precisar ajustar aqui dentro, tá? que daí é just lá lá ent a gente chama de orquestrador, é uma aplicação que a gente consegue permitir que vários fornecedores sejam integrados ali e se comuniquem para gente direcionar para um ou para outro fluxo. E aí que é essa tarefa ali que seria de a gente organizar primeiro essa essa etapa para depois a gente pensar em outro fornecedor. Mas aqui a gente tá estudando só a possibilidade primeiro, tá?

**Maicon Barbosa Fiuza:** Acho que era ter casa com o Spike Nat puxando ali de deixar o SGM agnóstico, né, de fornecedor. M.

**Renato Filippelli:** É, eh, é que são dois caminhos, Gui, tem hoje a nossa aplicação não trabalha fora da ClickSign.

**Guilherme Malinski:** Certo.

**Renato Filippelli:** O que eu entendo é que a gente consegue antecipar o estudo de viabilizar mais de um fornecedor, não ficar só dependente da Click Sign.

**Guilherme Malinski:** Enquanto eu tô fazendo esse estudo aqui.

  
  

### **00:18:04**

  

**Renato Filippelli:** Antes é em paralelo.

**Guilherme Malinski:** Entendi.

**Renato Filippelli:** E aí pode ser doc, pode ser sei lá outro que tem, mas enfim, pode ser qualquer fornecedor de assinatura, sabe?

**Guilherme Malinski:** Ah, legal.

**Renato Filippelli:** E aí o orquestrador aí já é o com e pensando em ali,

**Guilherme Malinski:** como vai implementar, né? Entendi.

**Renato Filippelli:** talvez a gente revisite utilizando o novo, a nova arquitetura com a gente tem um orquestrador de fluxos hoje que não sei se cabe aqui, mas só trazendo temporal, eh, dando uma viajada, saindo um pouco de contexto. O, a nova arquitetura tá baseada num fornecedor, eh, a gente usa o fornecedor chamado Temporal IO. Ele tem uma estrutura de workflows que a gente poderia talvez se utilizar em outras aplicações também, não só na na low application. Que que eu quero dizer? Talvez vale a gente entender se se tem fit, sabe?

**Guilherme Malinski:** Tá. O o Maicon comentou que o Nat tá puxando um spike parecido com esse. Deixa eu ver aqui.

**Natan Rodrigues De Oliveira:** Sim.

**Guilherme Malinski:** Não tinha visto.

**Natan Rodrigues De Oliveira:** Eh, ô, ô, Gui, a gente não eh foi uma foi uma conversa que a gente teve semana passada quando você tava off durante um aquela agenda de refinamento e descovery que a gente tem.

  
  

### **00:19:18**

  

**Natan Rodrigues De Oliveira:** A gente abriu um spike ali justamente pra gente já ir eh atualizando, não, mas antecipando, né, qualquer alteração que a gente tem, que a gente pode vir a ter com relação a multiproviders de assinatura. Então o meu estudo ele tá mais nisso que o Renato comentou, é um estudo anterior pra gente desacoplar o SGM da Click que futuramente a gente possa adicionar outros providers ali, tá?

**Guilherme Malinski:** Ah, então para puxar esse spike, você já tá puxando, não precisa de muito detalhamento não do de como que seria fazer.

**Henrique Luiz Sousa:** Что?

**Guilherme Malinski:** É mais um estudo ali técnico mesmo para fazer esses ajustes. Aí eles vão gerar as tarefas pra gente fazer depois, né?

**Natan Rodrigues De Oliveira:** Sim, mas aí quanto eh quanto mais insumo você tiver, acho que já já pode ir ajudando nesse spike também, tá?

**Guilherme Malinski:** Tá. Beleza, então.

**Henrique Luiz Sousa:** coli no chat aqui o link do card do Spike G para você quiser dar uma olhada

**Guilherme Malinski:** Ah, boa.

**Henrique Luiz Sousa:** depois, mas a ideia é é deixar o SGM preparado, né? Então não concorre muito com o que você tá puxando agora do estudo da da Doc Docsign e e outros fornecedores, apesar de poder contribuir, né, que pon até comentou.

  
  

### **00:20:36**

  

**Guilherme Malinski:** Não, pô. Top. Então, mano, vocês já tão puxando aqui. Não, legal. Tá aí, depois dessa spike aqui, a gente tenta sentar todo mundo junto, ver o esforço que a gente teria aqui para para alterar as coisas dentro de casa aqui. Daí a gente defini um plano para puxar essa tarefa aqui mais para frente. Então, legal, então. Top. Yeah. Deixa ela salva aqui. De acompanhando também. Fala aí, Renato.

**Renato Filippelli:** Eh, gostaria de trazer todo mundo por um por um período no passado que foi o problema que teve consignado referente a contrato. A informação não estava sendo disponibilizada pro cliente. Eh, fui, falei meio torto, mas vocês chegaram nesse ponto onde eu queria chegar. O problema que a gente teve de que no consignado não tinha informação de FGTS da garantia por conta de falha eh no cadastro de do template ali.

**Natan Rodrigues De Oliveira:** Uhum. Lembro.

**Renato Filippelli:** tá bem crítico eh qualquer alteração em contrato hoje, pelo menos conversando ali com a Oreg, com o Edu Costa. E assim, a a gente entende que a plataforma de templates ela deveria ser end ali, né?

  
  

### **00:21:59**

  

**Renato Filippelli:** né? Acho que é é uma evolução que a gente precisa trabalhar para melhorar o processo como as BUUS ou talvez área usuária consiga fazer o mapeamento dos eh das informações do contrato, mas eh como gera muito risco e e isso me preocupa, talvez a minha sugestão aqui seria a gente dar um passo para trás e cara trazer vou para Catel pra gente qualquer ajuste de contrato pra gente garantir que de fato tá sendo efetivo e tá sendo feita da forma certa para não gerar isso de novo.

**Guilherme Malinski:** Cara, eu acho que eu tinha anotado alguma coisa para fazer para mandar para Cató fazer. E aí, eu acho que é esse aqui, ó, que é esse. É, acho que foi o Ronaldo que comentou comigo. a gente não consegue criar um sistema de monitoramento ali das variáveis cadastradas para validar se elas estão sendo preenchidas naquele template.

**Renato Filippelli:** É que aí você foi muito pro como Gui, aqui a gente tá tipo hoje dessa forma. Que que a gente precisa fazer? a gente vai atacar melhorias dentro do processo ou a gente vai garantir que não tenham tenhamos mais risco a curto prazo e evoluindo a médio longo? É, é mais ou menos isso que você tá que talvez você mapeou aí, tá?

  
  

### **00:23:20**

  

**Renato Filippelli:** Mas você foi muito no como? Eu não sei se é caminho ideal. A gente precisa discutir a solução ideal, talvez.

**Guilherme Malinski:** E aí, pro curto prazo, o legal é a gente deixar na nossa mão aqui.

**Renato Filippelli:** É, eu entendo que pensando em risco cross creditas, acho que é onde a gente conseguiria garantir que só a gente fazendo alteração, a gente que eu digo um grupo de de usuários ali fazendo alteração do template vai garantir que a gente não tenha, vai diminuir a chance de ter problemas pro cliente final.

**Henrique Luiz Sousa:** Eh, nesse C'est Eu acho que eu já partiria paraa solução, tá? Já partiria para colocar validação dentro do desse fluxo para não permitir que um template seja adicionado com, sei lá, com campos que faltam ali, né?

**Natan Rodrigues De Oliveira:** Bo

**Renato Filippelli:** Isso não não daria margem e risco para não deixar de informar alguma coisa no contrato.

**Henrique Luiz Sousa:** Exato. Aí tiraria a responsabilidade da gente de gerenciar isso e ao mesmo tempo que a gente consegue sistemicamente garantir que o template seja cadastrado sem ter aquela aquela aquela configuração, né?

**Renato Filippelli:** Bom, se vocês entendem que isso diminui o risco de fato, eu só não sei como seria isso, tá?

  
  

### **00:24:55**

  

**Renato Filippelli:** Se a nossa plataforma prevê todos os user casas para fazer esse cheque antes de fato de fazer o post, né, de cadastrar o template, como que seria? Eu talvez já bloquearia hoje e poderia liberar paraas demais áreas quando quando tiver esse desenvolvimento feito. Acho que alguma coisa mais imediata,

**Henrique Luiz Sousa:** Faz, faz sentido também.

**Renato Filippelli:** sabe?

**Henrique Luiz Sousa:** Aham. Pois a gente põe o bloqueio,

**Renato Filippelli:** Eu

**Henrique Luiz Sousa:** mas já eh puxa um spike analisando a melhor forma de travar isso e e disponibilizar de novo o recurso. Natan,

**Renato Filippelli:** falei em cima do Natã.

**Henrique Luiz Sousa:** você ia você ia falar alguma coisa, Natã. Ah.

**Natan Rodrigues De Oliveira:** Não, acho que era mais confirmar o que o Henrique colocou aqui,

**Renato Filippelli:** Eu

**Natan Rodrigues De Oliveira:** né? Então, tá OK. Só um ponto para adicionar é que a gente já criou um card com relação a isso, mas eu acho que o card já foi enviado para component, se eu não tô enganado, tá? Aí talvez eh priorizar com eles, né? ou puxar aqui pra gente.

  
  

### **00:26:04**

  

**Natan Rodrigues De Oliveira:** Mas esse card já tá mapeado.

**Renato Filippelli:** acho que só de a de curto prazo, né, de imediato, a gente meio que criar um processo para isso. abrir chamado que precisa cair para algum time e algum se algum time acompanhar o que tá sendo pedido ali pela BU, né? E a gente fazer o depar de fato das variáveis na aplicação e no template ali. Faz sentido para vocês? Enquanto a gente não tem essa essa forma automatizada?

**Guilherme Malinski:** Você tá falando antes deles fazerem as alterações nos templates, se eles abrirem o chamado pra gente fazer,

**Renato Filippelli:** É,

**Guilherme Malinski:** por mais que eles tenham a possibilidade de mexer do lado deles lá, mas pra gente garantir que tá tudo certinho. He.

**Renato Filippelli:** na verdade, a gente bloquearia qualquer edição que não Yeah. do de um time específico ou contra Sou Catalior

**Henrique Luiz Sousa:** A gente consegue bloquear isso,

**Renato Filippelli:** no Cong.

**Henrique Luiz Sousa:** tá? Eu acho que já pode bloquear então e deixa eh deixa vir procurar a gente, né? Aí quando o primeiro caso que tiver que procurar,

**Renato Filippelli:** Eh,

**Henrique Luiz Sousa:** a gente vai entendendo ali a melhor forma de tratar.

**Renato Filippelli:** é que talvez se a gente bloquear agora já vem assim, preciso para ontem.

  
  

### **00:27:28**

  

**Henrique Luiz Sousa:** É.

**Renato Filippelli:** Então acho que vale uma comunicação pessoal a partir do dia tal.

**Henrique Luiz Sousa:** Угу.

**Renato Filippelli:** É isso que eu precisaria de ajuda. A gente precisa que seja aberto um ticket que tem um SLA de 2 tr dias para quando tiver alteração em algum contrato cair para algum time e fazer esses ajustes.

**Guilherme Malinski:** enquanto a gente tá trabalhando nessa nessa investigação ali, né?

**Renato Filippelli:** Uhum.

**Guilherme Malinski:** Tá, essa investigação aqui, esse spike de melhoria,

**Renato Filippelli:** Mas

**Guilherme Malinski:** a gente passa para catal ou deixa aqui dentro do time?

**Renato Filippelli:** cara, eu eu deixa eu só dar uma voltar um pouco aqui. Eh, o Gui, pera aí. Faz sentido que que eu tô propondo o pessoal de curto prazo a gente bloquear e ter essa comunicação com os times, nos procurarem ou abre chamado pra gente ajudar na na confecção da da CCB versus os ajustes sistêmicos.

**Guilherme Malinski:** M.

**Natan Rodrigues De Oliveira:** Então, acho acho que a confecção em si, eu acho que não, mas talvez pra gente fazer esse esse depar entre variáveis que estão cadastradas lá no no contracts, variáveis que eles cadastraram pro template e o que tem lá no HTML. Aí eu acho que faz sentido sim, que é basicamente o que a gente vai fazer paraa implementação dessa dessa validação, né, que foi o card que eu abri.

  
  

### **00:28:57**

  

**Natan Rodrigues De Oliveira:** Mas o conteúdo eu acho que pra gente mexer é é bem complicado assim, é meio ruim.

**Renato Filippelli:** E quem? Quem mexe hoje?

**Natan Rodrigues De Oliveira:** Eh,

**Renato Filippelli:** A própria B.

**Natan Rodrigues De Oliveira:** a o os deves da BU, os devs da BU,

**Renato Filippelli:** Mas se eles mexem, porque a gente não poderia mexer?

**Natan Rodrigues De Oliveira:** porque eles têm um contexto, né? Eh, como como os ajustes de templates passam pela PM, passam por outras áreas que fora BU, eu entendo que eles têm um contexto e respaldo maior de fazer essas, né, essas modificações,

**Renato Filippelli:** É, talvez não a confecção,

**Natan Rodrigues De Oliveira:** atualizações,

**Renato Filippelli:** não a confecção,

**Natan Rodrigues De Oliveira:** né?

**Renato Filippelli:** mas de fato o artefato já gerado e a gente só fazer o o importe.

**Natan Rodrigues De Oliveira:** Ah,

**Renato Filippelli:** Seria isso?

**Natan Rodrigues De Oliveira:** sim. Exatamente.

**Henrique Luiz Sousa:** Só é só requis,

**Natan Rodrigues De Oliveira:** Aí eu acho

**Henrique Luiz Sousa:** a gente só faz a requisição para atualizar o template, né? Mas eles têm que repassar tudo definido.

**Natan Rodrigues De Oliveira:** a requisição e a validação também do do das variáveis ali,

  
  

### **00:29:56**

  

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** que eu acho que é o ponto mais crítico.

**Renato Filippelli:** É, para mim é um pouco confuso essa parte de HTML, cara, para ser sincero. Acho que é um contexto que a gente, um domínio que fica espalhado e não sei se deveria estar espalhado, sabe? Mas enfim, vamos por partes, como diria Jack Stripador.

**Natan Rodrigues De Oliveira:** Meu Deus.

**Henrique Luiz Sousa:** Ah.

**Natan Rodrigues De Oliveira:** Meu Deus.

**Renato Filippelli:** É, eu sugeria a gente montar um textinho, a gente pode fazer quatro mãos de comunicar a partir do dia tal, via chamado,

**Natan Rodrigues De Oliveira:** Ja.

**Renato Filippelli:** ele há tanto tempo e não vai ser possível as mães fazerem ajustes. É, e a gente espera que seja, se tiver alteração de do HTML, que seja fornecido ali, né, no chamado. Eh,

**Henrique Luiz Sousa:** Alguém sabe qual a frequência que tem o que ocorre? essas atualizações, será que a gente corre o risco de tá gastando muita energia em algo que acontece, sei lá, uma vez a cada 3 meses?

**Renato Filippelli:** é, o ponto é que se aconteceu com benefícios e a gente não ficou sabendo, né?

**Henrique Luiz Sousa:** É, é, a minha dúvida é tipo a frequência, sabe?

  
  

### **00:31:15**

  

**Henrique Luiz Sousa:** Tipo, a isso aqui é a primeira vez que aconteceu, qual a chance de voltar a acontecer, né?

**Guilherme Malinski:** Ка.

**Henrique Luiz Sousa:** Mas pensando no no ponto no no ponto assim, pô, a gente vai gastar uma energia bloqueando isso, fazendo comunicação e tudo mais e aí, sei lá, não vai ter nenhuma ocorrência disso depois.

**Guilherme Malinski:** É o que a gente pode é,

**Natan Rodrigues De Oliveira:** Acho que eu posso ajudar. Manda aí.

**Guilherme Malinski:** não pode responder primeiro do do da frequência que o Henrique perguntou.

**Natan Rodrigues De Oliveira:** É, não, boa. Eu eu acho que sobre a frequência é um pouco espaçada, tá? Se a gente chutar assim que benefícios faz talvez de cinco a sete alterações no ano, acho que é um número OK pra gente pensar. Eu acho que a gente tá tendo mais problemas por agora, eh, tanto foi o problema que benefícios causou, né, há um tempo atrás, mas também o o cadastro de novos templates por conta dos produtos que estão começando a entrar aqui, né? Então, talvez a gente esteja em um pico de frequências maiores por conta disso.

**Renato Filippelli:** E nada impede da data trev inventar alguma nova regra.

**Guilherme Malinski:** Isso, assim como ela tá tendo lá com auto também dessa da tag, né?

  
  

### **00:32:23**

  

**Guilherme Malinski:** Todos os ajustes do lado de de auto lá foram feitos pelo pelo produto mesmo, esses da tag no contrato, né? Mas é bem pouco. Aí eu não sei, tipo, a gente pode até elaborar uma comunicação só pra gente acompanhar ali mesmo a subida dos dos novos templates que a galera tem ajustada pra gente ter no radar para não acontecer igual benefícios e a gente já puxar o o spike de ajuste ali também, ao invés de bloquear, sabe? a gente acompanha.

**Renato Filippelli:** Eh, o recado que eu tive é, vamos tentar dar um passo para trás e criar um processo, nem que seja manual, mas que a gente de fato evite qualquer risco de de imagem da Creditas. Foi esse recado que eu recebi. Então, então, se der um pouco de mais de trabalho até a gente ter essa solução automatizada, eu entendo que OK, tá?

**Natan Rodrigues De Oliveira:** Eh, Ja.

**Renato Filippelli:** Mas pra gente não ter risco de fato de de alguém esquecer de fazer alguma coisa e a gente

**Guilherme Malinski:** É, o ideal era a gente saber mesmo quando que tá tendo, né? Eu também acho que se a gente só deixar pro produto alterar também, a gente nunca vai ficar sabendo. Por isso que esse daí do alerta ali é legal, sabe?

  
  

### **00:33:27**

  

**Guilherme Malinski:** que daí a gente sempre tá sabendo o que que tá rolando.

**Natan Rodrigues De Oliveira:** Boa. Acho que acho que tem como a gente contornar isso eh fazendo implementação, porque novamente, né, o o o ponto onde a gente pode ajudar o o pessoal da BU a fazer alterações é justamente na validação para ver se as variáveis estão OK. Eu acho que fazer uma implementação desse tipo não deveria demorar tanto tempo assim, na minha opinião, tá? Eh, então acho que daria pra gente partir para essa implementação para fazer um check mais automatizado. A gente não precisa parar, né, fazer toda essa esses pontos que vocês comentaram manualmente. E a gente também pode criar um alerta. Hoje a gente já tem uma tabela de eh auditoria de alteração de template, tá? A gente guarda, se eu não se se eu não me engano, a gente guarda quem fez a alteração e qual que foi a alteração, em qual template a gente guarda isso aí. E a gente pode simplesmente criar um alerta para notificar a gente aqui, né? Se alguém fez alguma alteração, a gente vai descobrir qual foi o produto, qual foi o template também. Então eu acho que daria para partir para uma validação via mesmo

  
  

### **00:34:36**

  

**Renato Filippelli:** A curto prazo,

**Natan Rodrigues De Oliveira:** a curto prazo.

**Renato Filippelli:** curto prazo a gente ter que mitigar 100% o risco. Por isso que a minha sugestão seria criar um processo manual mesmo, enquanto a gente não tem alguma coisa mais ativa,

**Natan Rodrigues De Oliveira:** Mas entendi.

**Renato Filippelli:** né? Não reativa.

**Natan Rodrigues De Oliveira:** Não, então, mas essa implementação que eu tô propondo aqui é basicamente automatizar o que que a gente faria, né? Que é olhar o a as as tags que tem no HTML e as tags que estão cadastradas em contracts, assim a gente conseguiria já validar via sistema. Eu eu acho que essa implementação, se a gente priorizar, eu acho que essa implementação não não deve durar mais de dois dias assim.

**Renato Filippelli:** É, não sei. Eu tô preocupado com alterações que estão rolando hoje. O André Neri tá fazendo alguns ajustes ali de top, por exemplo. Isso que vocês

**Guilherme Malinski:** é que é provavelmente essa mesma aí da tag, eu acho. Что?

**Natan Rodrigues De Oliveira:** que eu tô fazendo também do beneficiário.

**Renato Filippelli:** é não sei. É nessa mesma tradu acho que eu

  
  

### **00:35:49**

  

**Natan Rodrigues De Oliveira:** Entendi.

**Renato Filippelli:** eu separaria em dois momentos.

**Henrique Luiz Sousa:** C.

**Renato Filippelli:** tentar estocar pra gente não ter risco. de de alguém fazer algum ajuste sem uma validação prévia nossa e a gente disponibilizar nos próximos dias uma solução mais automatizada. Minha sugestão.

**Guilherme Malinski:** Hoje quando eles sobem os ajustes nos templates, eles não precisam de uma aprovação nossa de algum PR, alguma coisa.

**Natan Rodrigues De Oliveira:** Não.

**Guilherme Malinski:** É só deles mesmo?

**Renato Filippelli:** Mas já é só o que eu acho, tá gente? vocês que tão mais dentro do processo aí, mas o recado que eu tive de fora é vamos tentar minimizar o máximo de chance de risco de qualquer ajuste a qualquer alteração no contrato, eh, por conta do que aconteceu no benefício.

**Henrique Luiz Sousa:** 15

**Renato Filippelli:** Faz sentido essa provocação também?

**Guilherme Malinski:** Provocação. Sim.

**Henrique Luiz Sousa:** Mas eu só acho que a gente vai gastar mais tempo bloqueando e comunicando e fazendo a mudança de processo do que conduzindo a solução em si, sabe? E a gente já tendo conhecimento dessa alteração do do André,

**Renato Filippelli:** อ

**Henrique Luiz Sousa:** a gente consegue acompanhar também, né? Então a minha preocupação é só assim,

  
  

### **00:37:27**

  

**Guilherme Malinski:** M.

**Henrique Luiz Sousa:** tipo, quanto de esforço nós vamos gastar com algo que a gente pode subir uma PR em um em um, dois dias para já evitar, entendeu?

**Renato Filippelli:** É a comunicação em 10 minutos faz o APR no Cong para bloquear mais cinco curto prazo a gente já estaria aderente.

**Henrique Luiz Sousa:** Hum.

**Renato Filippelli:** Aí se a se a solução definitiva liberado de novo paraas BU seria na semana que vem, acho que não tem problema.

**Henrique Luiz Sousa:** Ah, beleza.

**Renato Filippelli:** Mas

**Henrique Luiz Sousa:** Beleza. Sendo rápido dessa maneira também a gente consegue já proteger, né?

**Renato Filippelli:** é, acho que eu entendo que, cara, gira assim, chamado é ruim, né? Vai depender da gente, vai ser ruim, mas é para um, é para um cuidado maior de um de um problema que tivemos de processo, né? Não foi nem de sistema, querendo não, é,

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** mas tentar se resguardar o máximo possível, sabe?

**Henrique Luiz Sousa:** Qu faz sentido.

**Guilherme Malinski:** Bom, todo mundo de acordo? Então a gente pode seguir assim de de bloquear no Cong lá o que o Renato comentou pra gente não deixar que os produtos supam os ajustes nos templates.

  
  

### **00:38:50**

  

**Guilherme Malinski:** que forem subir alguma coisa, eles avisem a gente ali pra gente acompanhar o processo com eles enquanto a gente tá fazendo a spike desse se dessa solução aqui pra gente conseguir ter os alertas e acompanhar ali se as variáveis que o pessoal tá mandando estão sendo preenchidas. E aí quando a gente ajustar isso, a gente divulga, acompanha os próximos produtos que vão lançar esses novos templates, que daí tem top, tem esse do André, que é o que o pessoal comentou que eles estão puxando ajuste, o do Top com a tag, né, que é com a tarifa de de avaliação ali. E aí depois que a gente acompanhar, ver que deu certo essa validação, a gente pode desbloquear ali pros produtos conseguirem subir os seus próprios ajustes e a gente só ter a a segurança sistêmica ali pelos alertas. Todo mundo concorda? Então eu posso montar essa mensagem, então eu posso mandar ali ou no core components prodcch marco ali os principais produtos, né? benefício marca maluco. Consigo marcar ali o André, o pessoal também consigo montar a mensagem e aí eu peço para eles procurarem a gente. Eu não sei nem se se o chamado a gente precisaria abrir ali. Não sei se vocês querem que eu mande o link do chamado de KLO ali, depois a gente passa o contexto com eles ou se a gente vai cuidando Vlack mesmo ali, acionamento da galera para ver o que que precisa fazer, que às vezes o chamado pode cair em outros chamados lá, a gente pode acabar perdendo por ter várias coisas concorrendo, né?

  
  

### **00:40:12**

  

**Guilherme Malinski:** É por islik também, não sei.

**Henrique Luiz Sousa:** Cara, eu eu não sei. Eu acho que valeria até central centralizar aqui na gente, né? Eu não sei quanto de contexto eles têm disso,

**Guilherme Malinski:** É, eu também acho que não precisa de chamada não.

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** É porque daí é o que o Natan comentou, provavelmente,

**Henrique Luiz Sousa:** Угу.

**Guilherme Malinski:** cara, vai ter só mais esses dois aí por enquanto de ajuste se não tiver nenhum problema com nenhum outro produto. só deve surgir uma nova cláusula, uma nova regra se for um produto novo chegando, né, que nem foi lá em consignado, que era o FGTS em garantia. Então tinha que ter informação no contrato, né? Foi do nada lá que surgiu esse produto, a pessoal já veio se adaptar para cá e aí acabou tendo problema. Da mesma forma vai ter para tag em top e esse do André que eu não sei o que que é ainda, mas provavelmente é bem poucos ajustes, sabe? Então a gente consegue dando conta V Slack ali, acompanhando bem de perto a gente aqui do time mesmo, que já tem um contexto. E aí a solução a gente puxa para cá também. Eu acho que até melhor, sabe?

  
  

### **00:41:07**

  

**Guilherme Malinski:** Já que a gente já tem o contexto também para não precisar repartir lá com o time de catelió, o que que precisa fazer, explicar todo o contexto, criar tarefa de spike para eles, a gente puxa para cá também. Aí dá pra gente ver de priorizar na ainda na quinta ali dá para passar pra gente ver certinho a spike.

**Henrique Luiz Sousa:** e a gente consegue eh endereçar aqui a a solução do jeito que a gente que a gente entende que faz sentido pro pro nosso contexto, né?

**Guilherme Malinski:** Isso. E dado que a gente já tá acompanhando ali, que é o que o Natã falou junto com o André, que eles estão acompanhando ali esse ajuste no template, a gente já testa a solução também, né? conforme for ficando pronto. Beleza? Todo mundo concorda? Então,

**Natan Rodrigues De Oliveira:** Fechou.

**Guilherme Malinski:** bom,

**Henrique Luiz Sousa:** fechado.

**Guilherme Malinski:** então o Renato puxa esse esse bloque aí agora pra gente no no Cong. Já já sobe aí agora 5 minutinhos.

**Renato Filippelli:** Mhm.

**Guilherme Malinski:** S. Tô zoando, mas o eu vou mandar mensagem lá primeiro no slack avisando a galera. Aí eu te dou um toque então, Renato, para ver se bloqueia pra gente então no Kong.

  
  

### **00:42:07**

  

**Guilherme Malinski:** E aí eu aviso a galera para ir chamando a gente vi ali, tá? Vou centralizar em mim ali, que daí eu consigo pegando o contexto também do que que tá precisando de ajuste e aí eu vou endereçando pra gente aqui do time depois, tá? Pra gente ir vendo quando que prioriza se precisar de alguma coisa, beleza?

**Renato Filippelli:** Bom, aí só um off topic, não sei, me veio muito na mente uns memes Assim, quem mandou você falar?

**Guilherme Malinski:** É, agora puxou J, mas é rapidão também lá a mensagem eu já mando, aí a gente já segue assim, aí eu falo que, enfim,

**Renato Filippelli:** Вот.

**Guilherme Malinski:** se se for tão rápido assim, a gente já bloqueia hoje. Então eu deixo lá o texto motivacional do porque que a gente tá fazendo isso, né, que é para garantir segurança a curto prazo dos templates de contrato para que não tenha o mesmo problema de benefício enquanto a gente tá endereçando a descoberta da solução lá. Eu já falo a mensagem lá também pro pra galera entender o contexto. Todo mundo concorda?

**Natan Rodrigues De Oliveira:** Bora.

**Guilherme Malinski:** Boa. Fechou. Então eu vou mandar mensagenzinha lá, a gente segue assim.

  
  

### **00:43:06**

  

**Guilherme Malinski:** Aí na quinta ali eu já trago junto com as outras tarefinhas ali a spike pra gente puxar para propor a solução aqui desse item aqui. Beleza? Show.

**Natan Rodrigues De Oliveira:** Угуm.

**Guilherme Malinski:** Bom,

**Henrique Luiz Sousa:** Beleza.

**Guilherme Malinski:** galera. Acho que é só tudo isso. Então, por enquanto,

**Henrique Luiz Sousa:** Eh, ô, ô, Gui, eu cheguei um pouquinho atrasado, não sei se você tinha falado já com relação a aquela aquela aquele canal lá do do dos do cancelamento da CCB mãe e da e da relação lá com Colaterals. A gente tem uma uma perna para fazer depois que coláeros automatiza lá, né? O Nossa,

**Renato Filippelli:** Eu

**Henrique Luiz Sousa:** eu esqueci o termo, cara. Ô meu Deus do céu.

**Guilherme Malinski:** que eles fazem, podem fazer a baixa do Gravame, né?

**Henrique Luiz Sousa:** A baixa do Gravame. Meu Deus do céu.

**Guilherme Malinski:** Tá

**Henrique Luiz Sousa:** É, então depois da baixa do Gravame, eles estão fazendo agora de uma forma automatizada que a gente precisa reagir a isso, né?

**Renato Filippelli:** acho

**Henrique Luiz Sousa:** Esse esse ponto a gente já tá trazendo para cá.

  
  

### **00:44:09**

  

**Guilherme Malinski:** vai. Eh, o Renato comentou comigo, eh, o Edu ali, o pessoal, eles têm puxado um estudo sobre aonde que deveria ficar o contexto de CCB mãe, né?

**Henrique Luiz Sousa:** Mhm.

**Guilherme Malinski:** tem todo esse contexto rolando e vai ter essa essa parte de finalizar essa baixa automática de gravando. Vai ter uma agenda amanhã que a gente vai conversar um pouco mais ali de qual que é a solução que a gente entende como a ideal de CCB mais pra gente poder fazer.

**Henrique Luiz Sousa:** Mhm.

**Guilherme Malinski:** Só que aí a gente pode aproveitar essa mesma agenda para entender o que que eles já fizeram,

**Henrique Luiz Sousa:** Угуm.

**Guilherme Malinski:** como que a gente poderia seguir com esse fluxo. Mas resumindo muito, pelo que eu entendi de várias vezes com o pessoal, o fluxo de baixa de gravame ele não impacta em nada aqui em contrax, tá? A gente não precisa, a gente não tem relação nenhuma com nenhum outro fluxo da esteira. É só um status nosso aqui de entender que já foi baixado.

**Henrique Luiz Sousa:** Угу. M.

**Guilherme Malinski:** a gente deixa aquela CCB mãe como, sei lá, encerrada, alguma coisa do tipo. Então,

**Henrique Luiz Sousa:** Sim,

  
  

### **00:45:03**

  

**Guilherme Malinski:** paraa gente é só um contexto de status ali.

**Henrique Luiz Sousa:** né? É mais pelo enforcement que a gente teve de que a CCB mãe precisa est cancelada do nosso lado quando isso for acontecer. E aí, eh, na agenda lá com o Edu, eu entendi que a gente vai fazer as duas coisas em paralelo, né? tratamento paliativo do nosso lado e a solução definitiva ali da CCB mãe, vamos chamar assim, que vai ser lá em Lua. E aí, pensando no tratamento do nosso lado, a gente precisa de algum algum ajuste, alguma coisa. E aí eu tô trazendo, tô levantando agora porque a gente vai precisar priorizar isso, né? talvez tenha que entrar como próximas demandas para que a gente não impacte aí o que que tá sendo feito.

**Renato Filippelli:** É, na verdade, eh, a sugestão que a gente seguiu na última agenda, Henrique, é não precisar, não fazer esse puxadinho, mas em contra e levar de fato para Londres e o pessoal amarrar esse fluxo no processo em Lond

**Henrique Luiz Sousa:** Mm.

**Renato Filippelli:** mesmo. Quer até troquei uma ideia com você de que o que o Gu também trouxe de talvez a gente priorizar um esforço do nosso lado para ajudar nessa nessa quebra de

**Henrique Luiz Sousa:** Sim.

  
  

### **00:46:24**

  

**Renato Filippelli:** domínio, sabe?

**Henrique Luiz Sousa:** Aham. Tá. É que na última mensagem do Eduardo Costa, eu tinha entendido que ia fazer as duas coisas, que ia finalizar a baixa lá do do Gravame e eh criar a nova estrutura. E aí por isso que eu que eu fiquei meio meio preocupado com relação a isso.

**Renato Filippelli:** dois caminhos, né?

**Henrique Luiz Sousa:** É, eu entendi que a gente ia implementar as duas coisas, né, para não bloquear aquela entrega, a gente ia fazer o que tinha que ser feito ali, finalizando em colaterals e refletindo aqui. E em paralelo a gente ia analisar a nova estrutura.

**Renato Filippelli:** Eh, na mensagem ali tem o ponto um e dois. É esse que você tá falando?

**Henrique Luiz Sousa:** É isso, exatamente.

**Renato Filippelli:** É um ou dois entre os caminhos.

**Henrique Luiz Sousa:** É, é o, é um e então,

**Renato Filippelli:** Entre os caminhos.

**Henrique Luiz Sousa:** mas olha o docum o artefato que ele que ele compartilhou lá. Ele fala que deveria fazer os dois, né?

**Renato Filippelli:** O caminho dois seria remover de isso.

**Henrique Luiz Sousa:** A estrutura nova, migrando, tirando daqui e tudo mais. É, é, esse é o, eu entendi, tá tranquilo.

  
  

### **00:47:24**

  

**Henrique Luiz Sousa:** É para mim, é o, é o, o to be ali, né, o como nós gostaríamos que fosse. Porém, na, no item um, ele fala, ele fala que pra gente não atrasar o, a entrega, eh, a gente iria implementar também a isso como a primeira fase. Quer ver?

**Renato Filippelli:** A gente tá caminhando pro para 100% e tem dois, tá?

**Henrique Luiz Sousa:** Hum.

**Renato Filippelli:** o Henrique de não fazer esse meio do caminho e sim focar já na solução médio

**Henrique Luiz Sousa:** Tá,

**Renato Filippelli:** longo prazo.

**Henrique Luiz Sousa:** tá bom.

**Renato Filippelli:** essa estratégia,

**Natan Rodrigues De Oliveira:** M.

**Henrique Luiz Sousa:** Não. Beleza.

**Renato Filippelli:** então o pessoal seguraria da seguraria ali pelo menos até a gente viabilizar essa estrutura em Luan. Sabe

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** E aí continuaria manual, pelo que eu entendi,

**Henrique Luiz Sousa:** Tá bom.

**Guilherme Malinski:** sabe? Enquanto a gente segue com o caminho dois, se for o mais ideal, que é o que já tá pronto, né?

**Renato Filippelli:** isso?

**Henrique Luiz Sousa:** Tá. É, é, é que de fato a gente, eh, eh, não tem, não, não sofre influência nenhuma do da do da baixa do Gravame, né?

  
  

### **00:48:28**

  

**Henrique Luiz Sousa:** Então, paraa gente é meio que transparente, né? Mas eh mas eh,

**Guilherme Malinski:** É só um controle de status mesmo do da CC.

**Henrique Luiz Sousa:** mas a gente tem que garantir que a gente vai criar uma CCB nova quando já teve a baixa, né?

**Guilherme Malinski:** É o Natan,

**Renato Filippelli:** Sì.

**Guilherme Malinski:** eu lembro do Natã comentando que tem um bug que já garante que isso vai acontecer,

**Henrique Luiz Sousa:** É. Hum.

**Guilherme Malinski:** que se o Lead entrar novamente lá, ele vai conseguir ter uma CCB mãe nova.

**Henrique Luiz Sousa:** de first lowan,

**Guilherme Malinski:** Certo,

**Henrique Luiz Sousa:** mas para top não.

**Guilherme Malinski:** o topup se tem uma CCB mãe ativa, ele vai entrar na mesma CCB mãe.

**Henrique Luiz Sousa:** É, aí deu baixa de grav.

**Guilherme Malinski:** O topup sem aquelas o topup sem aquela CCB mãe é um furchilan

**Henrique Luiz Sousa:** Ã,

**Natan Rodrigues De Oliveira:** Oi.

**Renato Filippelli:** Mas aí

**Henrique Luiz Sousa:** é que Uhum.

**Guilherme Malinski:** novo.

**Henrique Luiz Sousa:** Tá, é que se deu baixa no gravam não vai ter topup, né? Pode crer.

**Guilherme Malinski:** Isso, isso aí entra como um fchilão.

  
  

### **00:49:14**

  

**Henrique Luiz Sousa:** É, tem.

**Guilherme Malinski:** É isso aí.

**Henrique Luiz Sousa:** Tá bom, tá bom.

**Renato Filippelli:** É, a estratégia que a gente vai revisar amanhã é o caminho dois, onde a baixa do gravame só vai acontecer depois da entrega de remover contexto de CCB M de contract.

**Henrique Luiz Sousa:** Tá. Não, beleza.

**Renato Filippelli:** Então,

**Henrique Luiz Sousa:** É que eu eu fiquei meio meio na dúvida se o um iria entrar junto. Eu em algum em algum dos pontos ali, não lembro se foi no documento, em algum lugar eu li que que seguiria com os dois caminhos, mas tranquilo, gente. Então, então,

**Guilherme Malinski:** ele,

**Henrique Luiz Sousa:** beleza.

**Guilherme Malinski:** mas ele falou mesmo acho que numa mensagem um pouco acima ali na de terça-feira no dia 1 de setembro ele

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** comentou ali, ó, da sugestão que era para fazer, que daí tá, é isso mesmo que você comentou.

**Henrique Luiz Sousa:** Ah, boa.

**Guilherme Malinski:** Daí ele falou da gente finalizar a baixa do Gravame.

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** Enquanto isso,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** em paralela, a gente ia construir e depois tem a fase dois ali também.

  
  

### **00:50:02**

  

**Guilherme Malinski:** Mas eu acho que nesse novo ali que é do dia 3 de setembro,

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** é o que o Renato comentou que ele falou, né, que daí a gente toma uma decisão só para não ter esforço para todo lado de várias

**Henrique Luiz Sousa:** Tá bom.

**Guilherme Malinski:** coisas.

**Henrique Luiz Sousa:** Não. Beleza, gente.

**Renato Filippelli:** É,

**Guilherme Malinski:** Mas você não tá doido, não.

**Renato Filippelli:** e é,

**Guilherme Malinski:** Tá escrito ele mesmo. Eu também li essa parte.

**Henrique Luiz Sousa:** Eh,

**Renato Filippelli:** esse tema é bem complexo, né? porque mexe em vários domínios e a gente às vezes esquece

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** o que que é, o que que não é, enfim. Mas vai dar certo,

**Henrique Luiz Sousa:** É fechado.

**Renato Filippelli:** espero. Vamos fazer dar certo.

**Henrique Luiz Sousa:** É isso.

**Renato Filippelli:** Eh, o que eu tô tentando,

**Henrique Luiz Sousa:** Tá nas nossas mãos.

**Renato Filippelli:** eu tô provocando bastante junto com o Edu é de fato a gente já fazer uma solução de médio e longo prazo, que demore um pouco essa baixa automática,

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** mas que a gente nasça já com um modelo ideal de de linha de crédito em LAN para beneficiar a home,

  
  

### **00:50:49**

  

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** que hoje eles estão fazendo alguma coisa também.

**Henrique Luiz Sousa:** Boa. Boa. Não,

**Renato Filippelli:** E aí,

**Henrique Luiz Sousa:** beleza, cara.

**Renato Filippelli:** possivelmente,

**Henrique Luiz Sousa:** Eu eu concordo.

**Renato Filippelli:** a gente Aí,

**Henrique Luiz Sousa:** Concordo, concordo em número, gênero e grau com vocês, cara. Para mim, melhor demorar um pouquinho mais e já sair a melhor solução.

**Renato Filippelli:** e a Gabi tava lá, a Gabi, como que como que chama a Gabi?

**Henrique Luiz Sousa:** Hum.

**Renato Filippelli:** Eu esqueci o sobrenome dela, Bi.

**Henrique Luiz Sousa:** Mar,

**Guilherme Malinski:** Daminha Gabi Marx.

**Renato Filippelli:** É,

**Henrique Luiz Sousa:** né?

**Renato Filippelli:** ela falou:"Gente, tragam uma estimativa, mas se for uma coisa plausível, não lembro qual que é o plausível para ela,

**Henrique Luiz Sousa:** Uhum.

**Renato Filippelli:** a gente consegue segurar, não tem problema." ou a baixa automática,

**Henrique Luiz Sousa:** Tá.

**Renato Filippelli:** né?

**Guilherme Malinski:** Uhum.

**Renato Filippelli:** Então,

**Guilherme Malinski:** É porque se

**Renato Filippelli:** ela deu carta branca pra gente aproveitar esse momento e eh não podemos é que fica muito relativo, né?

  
  

### **00:51:40**

  

**Renato Filippelli:** aqui que é demoral. Não,

**Guilherme Malinski:** é porque eles estão construindo lá no app também alguma coisa,

**Renato Filippelli:** mas aí

**Guilherme Malinski:** tão até discutindo para ter um botão lá pro cliente poder solicitar a baixa dele por lá no momento que tiver apto, né? Então tem tudo isso para, por isso que o componente de colateral ele tava sendo feito já pelo time de cartões, né? Porque a regra estaria toda lá. A partir disso eles poderiam evoluir pro app, né? Pro cliente mesmo com o app em mãos conseguir solicitar abaixo sem precisar entrar em contato com ninguém, né? Então é por isso que ela tá com em relação ao prazo, né? Porque o cliente hoje ele só vai conseguir pedir abaixa se for lá por CX de uma forma extremamente mana. Mandar e-mail é bem ruim hoje, né? o fluxo dele, mas é mais por isso, porque senão bloqueia entrega do app também pro cliente, né? E aí quem tá em cima também é o Lucas de alto, né? O Esperanzinho. Mas boa, eu também concordo aí com com a sugestão. Aí a gente discute amanhã certinho os melhores caminhos e aí a gente apresenta paraa Gabi dada a decisão que a gente tomar depois e aí a gente entende o melhor caminho lá.

  
  

### **00:52:37**

  

**Guilherme Malinski:** Mas é isso, pessoal. Belê.

**Natan Rodrigues De Oliveira:** No.

**Guilherme Malinski:** Boa. Já já manda mensagem lá então no canal para falar sobre o bloqueio do do template de contrato.

**Henrique Luiz Sousa:** Beleza.

**Guilherme Malinski:** Eu marco vocês lá, marco as pessoas que usam componente também e aí a gente segue depois para na quinta-feira eu trago ali já essa spike pra gente priorizar ali para fazer essa esse estudo. Beleza? Valeu.

**Henrique Luiz Sousa:** Beleza.

**Guilherme Malinski:** Então galera, bom trampo aí para vocês.

**Henrique Luiz Sousa:** Valeu, pessoal.

**Erika Miwa Takahama:** Valeu,

**Guilherme Malinski:** Estamos juntos.

**Erika Miwa Takahama:** pessoal.

**Natan Rodrigues De Oliveira:** Valeu, falou. Ô re, cara, seguinte, eu tô com uma lap aqui, eu tô tentando passar e tá dando erro, cara. Eu só não sei onde que eu tô travado. Se tu puder me ajudar, por favor.

**Renato Filippelli:** Aonde?

**Natan Rodrigues De Oliveira:** Ó, compartilhei aqui contigo a tela. A lap é essa. Compartilha aí se tu quiser ver alguma coisa. Eh, e o erro tá dando pós pix.

  
  

### **00:53:35**

  

**Natan Rodrigues De Oliveira:** Eu dou refresh aqui, não, né? Eu dou o refresh aqui. Ele tenta ir para hub. É, ele tava tentando ir para hubo certo. Tava dando erro. Não sei se pode ser alguma coisa com com os steps aqui,

**Renato Filippelli:** Eh, ele tem alguma coisa pendente de operações assistidas nesse step?

**Natan Rodrigues De Oliveira:** então.

**Renato Filippelli:** Talvez demorou um pouquinho porque a aplicação tava fora.

**Natan Rodrigues De Oliveira:** No. Ah,

**Renato Filippelli:** aí tenta ver se pode ser deploy no orquestrador ou deploy no

**Natan Rodrigues De Oliveira:** beleza. Vou vou ver aqui.

**Renato Filippelli:** backend, sabe?

**Natan Rodrigues De Oliveira:** Eu tinha pesquisado aqui, eu não tinha achado. Eh, ainda não. Sabe o que pode ser, mano?

**Renato Filippelli:** Volta nos steps ali de novo, por favor.

**Natan Rodrigues De Oliveira:** histórico

**Renato Filippelli:** Ah, tem uns pendente aí, ó. Deveria aparecer ali validação de comprovante de residência.

**Natan Rodrigues De Oliveira:** a exato.

**Renato Filippelli:** Isso aí deveria aparecer naquela sua tela.

**Natan Rodrigues De Oliveira:** Só que tem esses rejeitados.

  
  

### **00:54:34**

  

**Natan Rodrigues De Oliveira:** Não sei se validação de renda.

**Renato Filippelli:** Não, isso aí é de boa.

**Natan Rodrigues De Oliveira:** É, então eles estão pendente aqui. Eu tava até tentando procurar aqui os steps,

**Renato Filippelli:** Volta no no back no operações assistidas de novo.

**Natan Rodrigues De Oliveira:** operações estidas aqui. Copiei, certo? Copiei.

**Renato Filippelli:** Sai fora daí. Dá um refresh forçado, sei lá.

**Natan Rodrigues De Oliveira:** Di, colocar láp não vai.

**Renato Filippelli:** Hum. Coloca todos.

**Natan Rodrigues De Oliveira:** também não apareceu.

**Renato Filippelli:** Tem sei lá. Me manda salap aí. Você mandou, né?

**Natan Rodrigues De Oliveira:** Mandei no meet todos. Uai.

**Renato Filippelli:** Não, F12 aí, vê que que ele tá fazendo na busca. Pode ser um bug em stage. Pessoal tá mexendo bastante.

**Natan Rodrigues De Oliveira:** aqui Estranho, né?

**Renato Filippelli:** Tá aqui no meu.

**Natan Rodrigues De Oliveira:** Qual que é o, eu acho que é o backoffice, né? Income Income proof analises. Ah, ele apareceu aqui, ó.

  
  

### **00:56:25**

  

**Natan Rodrigues De Oliveira:** Ué, ele foi approved, sendo que eu nem aprovei

**Renato Filippelli:** Alguém pegou. Não foi você, ó. Você não provou não?

**Natan Rodrigues De Oliveira:** aonde não?

**Renato Filippelli:** Desce um pouco.

**Natan Rodrigues De Oliveira:** Ué, ué, como que eu aprovei, pô? Ó, mas aqui aqui não tá aparecendo contrato.

**Renato Filippelli:** Não, mas deve faltar outro. Não é só um backfice que tem. Tenta ver outro.

**Natan Rodrigues De Oliveira:** É que são os dois, né? Cadê o outro? Cof.

**Renato Filippelli:** Outra underline backofice no no pot.

**Natan Rodrigues De Oliveira:** Ah, tá. faz sentido. Tá, esse aqui foi aprovado. Foi, gente. Mas eu não aprovei nada. Ó, QYC.

**Renato Filippelli:** De quando que é isso aí? Mês três, mano. Você tem certeza? É dia 3.

**Natan Rodrigues De Oliveira:** Dia, nossa, dia 3, né? É, deve ser isso então, né, cara?

  
  

### **00:57:34**

  

**Natan Rodrigues De Oliveira:** Eu vou pegar,

**Renato Filippelli:** Isso que

**Natan Rodrigues De Oliveira:** eu vou, eu vou, eu vou fazer um outro lead porque realmente tá dia 3 aqui, ó. Nada a ver, né?

**Renato Filippelli:** é, acho que já mudou tanta coisa que vale a pena entrar com novo

**Natan Rodrigues De Oliveira:** Engraçado que esse foi o novo, mas tudo bem. Vamos lá. Boa.

**Renato Filippelli:** novo de hoje.

**Natan Rodrigues De Oliveira:** Foi, foi o novo, foi o novo de hoje.

**Renato Filippelli:** Mesmo CTF, ele reaproveitou a LAAP ou pegou o histórico do na hubí.

**Natan Rodrigues De Oliveira:** Pode ser isso, pode ser isso. Pode ser isso. Placa não tem nada a ver não, né? Eu posso usar a mesma placa para todo sempre,

**Renato Filippelli:** Pode,

**Natan Rodrigues De Oliveira:** tá?

**Renato Filippelli:** mas ter que ser outro e-mail também.

**Natan Rodrigues De Oliveira:** Beleza. Fecha e é beleza. Beleza. E-mail coloca aquele mais lá. Fechou, mano. Eu vou fazer outro aqui, então.

**Renato Filippelli:** Boa.

**Natan Rodrigues De Oliveira:** Valeu, viu? Estamos junto.

  
  

### **A transcrição foi encerrada após 00:58:22**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr