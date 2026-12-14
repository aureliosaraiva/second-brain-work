# **ð Observações**  

 ago. 24, 2026

## **Alinhamento Semanal**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com)

Anexos [Alinhamento Semanal](https://calendar.google.com/calendar/event?eid=MGN1dGdtbHVjZ2Q5cG1xcm9zbHQ5YWFzY2hfMjAyNjA4MjVUMTMwMDAwWiBhbmEubHVjaWFAY3JlZGl0YXMuY29t) [Notas - Alinhamento Semanal](https://docs.google.com/document/d/1TXdOGC6ZBqOiklA-6MShLadtA8oG-Nj7sLuEx2fpHe0/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?usp=drive_web&tab=t.bkjfe9qoqbub) 

  
  

### **Resumo**

Reunião abordou integração de sistemas, desafios operacionais técnicos e mudanças estruturais para o alinhamento estratégico da equipe.  
  
**Integração e desafios operacionais**  
Discutiu-se o cronograma de integração e preocupações com a aceitação do cartão nos pontos de venda. A implementação do processador de pagamentos foi antecipada para novembro para aumentar a sinergia.  
  
**Mudanças organizacionais e projetos**  
Ocorreram mudanças estruturais na equipe. Requisitos técnicos para segregação e armazenamento de dados foram identificados como críticos para avançar com projetos de prova de conceito.  
  
**Migrações e gestão operacional**  
Questões operacionais sobre dependência de ferramentas e migrações de contratos foram abordadas. Decidiu-se que a migração do sistema administrativo priorizará a validação de contratos existentes antes de processar os 2.443 itens restantes.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Definição sobre contratos rescindidos suspensa** A definição sobre a estratégia de integração da Canastra para contratos rescindidos está suspensa até que o volume real de casos seja quantificado e validado.

  

## **Alinhada**

  - **Início da POC da Escala definido** A POC da Escala está programada para iniciar em outubro, conforme alinhamento realizado com as áreas de People.
  - **Manutenção da ferramenta Metabase confirmada** A migração do Metabase para outra ferramenta está descartada temporariamente, sendo mantida a solução atual enquanto se busca contornar as dependências de acesso sem a necessidade de migração.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=PelAq1sIxuwxMoZY0evnDxIWOBEQAjIGCIoCIAAYBQg&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=PelAq1sIxuwxMoZY0evnDxIWOBEQAjIGCIoCIAAYBQg&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Leandro Zacarias, Rodrigo Silva De Carvalho\] Alinhar POC: Agendar uma reunião com o Flávio para realizar o alinhamento da prova de conceito para que o time se sinta integrado à estratégia de risco.
  - \[Eduardo Costa\] Levantar Requisitos: Levantar os requisitos de acesso e segurança, bem como definir onde os dados da prova de conceito serão salvos.
  - \[Leandro Zacarias, Rodrigo Silva De Carvalho\] Evoluir Fluxos: Garantir a evolução e documentação dos fluxos críticos de cada time para o checkpoint semanal, incluindo monitoria, alarmes e runbooks.
  - \[Leandro Zacarias\] Mapear Rescindidos: Levantar o volume de contratos rescindidos que precisam ser migrados ou tratados antes da entrega da Canastra em 9 de outubro.
  - \[Leandro Zacarias, Rodrigo Silva De Carvalho\] Discutir Alternativas: Reunir o time de dados e a Dani para discutir alternativas técnicas ao Metabase que não dependam do MCP.
  - \[Ana Lucia\] Cobrar Descontinuação: Organizar uma reunião restrita com representantes da operação, Thiago e Dani para cobrar o avanço na descontinuação do Metabase.
  - \[O grupo\] Contatar Produto: Iniciar conversas com a equipe de produto para tratar de processos de negociação.
  - \[O grupo\] Definir descontos: Estabelecer diretrizes claras para as políticas de desconto junto ao time de produto.

  
  

### **Detalhes**

  - **Amanda e Integração de Sistemas**: Leandro Zacarias informa que Amanda iniciará suas atividades no dia 8 ou 9, ficando responsável pelo Cartão e pela Chartech. Há uma expectativa de aumento da sinergia entre os produtos com a futura migração para a Pomelo, cujo fornecedor é o mesmo. A implementação da Pomelo foi antecipada de janeiro para novembro, estando atualmente em fase de negociação.
  - **Desafios do Cartão de Benefícios**: Leandro Zacarias relata dificuldades com a aceitação do cartão de benefícios em pontos de venda (POS), pois o BIN da Orbital é novo e as empresas de software ainda não o incluíram em seus sistemas. A previsão para o início da aceitação é outubro, dependendo das atualizações dos sistemas, mas testes realizados pelo próprio Leandro Zacarias ainda indicam falhas de funcionamento. Ana Lucia reforça que a emissão dos cartões sem a garantia de aceitação total nos estabelecimentos traria riscos significativos de falha do produto.
  - **Processamento da DataPrev**: O grupo discute o processamento da DataPrev, notando que, embora tenha ocorrido de forma tranquila, houve um aumento no volume de casos com verbas rescisórias zeradas. Leandro Zacarias explica que havia um erro no cálculo, onde a margem era considerada indevidamente em casos que deveriam estar zerados, e a equipe está trabalhando na correção para reduzir os erros na verbação.
  - **Mudanças Organizacionais**: Ana Lucia compartilha atualizações sobre a equipe: Tati Monsef retornará da licença-maternidade para assumir interinamente a posição de Júlia, que entrará em licença-maternidade ([00:03:09](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.ra81ltm93f25)). Cadu está deixando a empresa, e Isa assumirá a responsabilidade pela originação e pelo portfólio ([00:04:43](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.mdnu86am1vwh)).
  - **POC Pá e Segregação de Acesso**: Ana Lucia enfatiza a necessidade de aproximar Flávio da estratégia da POC Pá para que se sintam parte do time ([00:00:01](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.69yewx34trg1)). Eduardo Costa levanta preocupações técnicas, observando que o caso de uso exige requisitos rigorosos de segregação de acesso e armazenamento de dados, sendo um cenário atípico para os padrões atuais da Creditas ([00:00:32](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.ol6hedoqrkjw)). A equipe concorda que é necessário realizar um levantamento detalhado de requisitos antes de avançar ([00:01:45](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.qn5gokem9knw)).
  - **Participação em Eventos (Febraban)**: Ana Lucia comunica que participará da Febraban e de um podcast digital ([00:05:27](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.9di4t5qw6bog)). O grupo discute a relevância do evento, destacando que, apesar de haver conteúdos superficiais em alguns eventos do setor, a Febraban é reconhecida pela qualidade de conteúdo técnico, infraestrutura e oportunidades de networking ([00:07:38](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.3wiwj0c9si26)).
  - **POC Escala e Checkpoints**: Ana Lucia solicita que Leandro Zacarias e Rodrigo Silva De Carvalho organizem a POC Escala com o time de Fabrícia, garantindo a detecção de fluxos críticos, monitoria, alarmes e a criação de manuais operacionais (runbooks) ([00:09:21](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.dbxi606vg97s)). A expectativa é que a POC comece a rodar em outubro, com o mês de setembro focado na organização dos processos ([00:10:32](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.3xondij5g8d4)).
  - **Migração do Admin**: Restam 2.443 contratos para a conclusão da migração do sistema Admin. Rodrigo Silva De Carvalho recomenda validar os contratos que estão na SCD antes de prosseguir com o restante da migração, garantindo que o volume residual seja tratado corretamente ([00:11:44](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.v2476rwjt05z)).
  - **Gestão de Rescindidos e Integração com Canastra**: Leandro Zacarias e Rodrigo Silva De Carvalho discutem a necessidade de tratar contratos de rescindidos que continuam ativos fora da DataPrev ([00:12:36](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.ifib3556x301)). Existe um debate sobre a prioridade de integração desses casos com a Canastra, dado que o prazo para essa migração é 9 de outubro ([00:13:37](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.6lkxii29pv98)) ([00:16:40](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.oexw21enyi8f)). Leandro Zacarias destaca que é fundamental levantar o volume exato desses contratos para decidir se será necessária uma integração específica ou se a cobrança poderá ser gerida internamente ([00:14:29](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.5joisbbng5bz)).
  - **Ferramentas de Dados e Metabase**: O grupo discute a dependência operacional do Metabase e a possibilidade de migração para o QuickSight ou outras ferramentas ([00:19:22](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.536oxcpvvjhw)) ([00:22:35](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.firh2ke0wf9d)). Ana Lucia esclarece que a mudança de ferramenta não é o foco imediato; a prioridade é o avanço da POC de dados e a resolução das restrições de acesso ([00:20:19](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.i0wcojs8o4jt)). Ela propõe limitar o fórum de discussão a representantes específicos para avançar na solução e reduzir a dependência crítica da operação em relação ao Metabase ([00:21:15](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.neruun4hqcjo)).
  - **Agenda e Compromissos**: Ana Lucia informa que estará ausente devido à Febraban e, na semana seguinte, participará de um evento offsite de Redes. Ela reforça que, durante esses períodos, estará acompanhando as demandas pelo Slack, mas solicita que urgências sejam enviadas via WhatsApp ([00:25:29](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.vhihi1qthupf)). Além disso, a equipe deve alinhar com a Gabi, do time de produto, as questões referentes à política de desconto e negociação ([00:26:32](https://docs.google.com/document/d/140Qzj0nBiFO_Y6D9VVRW7BgU0FuA0GRvhLewye341RI/edit?ouid=108913238464406425154#heading=h.4jenxrte0dcw)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=PelAq1sIxuwxMoZY0evnDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 24, 2026

## **Alinhamento Semanal - Transcrição**

### **00:00:01**

  

**Ana Lucia:** pra gente não se perder. Bom, mas repassando para gravar aqui, eh, vocês vão chamar o Flávio pra gente fazer os alinhamentos da POC Pá, para pra gente tentar fazer mais uma aproximação deles e eles se sentirem parte da estratégia. Acho que tem uma questão ali um pouco deles estarem sentindo que a gente tá excluindo eles da estratégia. fins. É, não vou entrar no mérito se a gente tem reunião de se não tem, mas enfim, acho que o que a gente tem que focar agora é como é que a gente sai do outro lado,

  
  

### **00:00:32**

  

**Leandro Zacarias:** M.

**Ana Lucia:** né, como um grande time estendido, porque no final do dia a gente é uma área estendida, né, quando fala de risco da acreditas, tem o time de estratégia de risco, tem o time de motores que eh cuida das políticas ali e temos nós que viabilizamos a solução para estudo. Beleza?

**Leandro Zacarias:** Pô,

**Ana Lucia:** Esse era um

**Leandro Zacarias:** não sei se não sei se tem um um pouco também do do time de motores,

**Ana Lucia:** pouco.

**Leandro Zacarias:** eles serem especialistas em crio, né? A maioria deles, né, tem uma experiência com crio e se sente um pouco ameaçado, né?

**Ana Lucia:** Acho que tem. Mas aí eu acho que o único jeito da gente quebrar isso é trazendo eles para perto,

**Leandro Zacarias:** Uhum. Tá bom.

**Ana Lucia:** é sentar com eles, eh, entender e etc.

**Leandro Zacarias:** Uhum.

**Ana Lucia:** A única coisa do que eu falei pro Flávio que a gente para usar po lá para para piple a gente só tem que prestar atenção é a questão da segregação de acesso, que é o grande ponto aqui, né? Tem que ser um uma quantidade de pessoas muito reduzidas com acesso para criar essa essas políticas, editar e conseguir rodar. E aí eu falei, eu não sei se a sua po ela já consegue englobar isso,

  
  

### **00:01:45**

  

**Eduardo Costa:** Sim,

**Ana Lucia:** a gente precisava sentar e ver, né?

**Eduardo Costa:** é, acho que tem que levantar os requisitos desse caso de uso,

**Ana Lucia:** Так.

**Eduardo Costa:** né? Assim como aonde esse dado vai ser salvo, as decisões, quem que vai ter acesso, né? Então, eh, tem várias coisas sim que teria que desenvolver para conseguir rodar esse

**Leandro Zacarias:** Talvez até um servidor apartado,

**Eduardo Costa:** teste.

**Leandro Zacarias:** né? Porque os logs ficam disponíveis, né?

**Eduardo Costa:** É, tem que ver tudo isso que bem sensível esse caso, né? O pessoal,

**Leandro Zacarias:** Sim.

**Eduardo Costa:** por exemplo, do mesmo jeito que o time de motores ele não deveria ter acesso a isso, o time de engenharia deveria ter, talvez também não.

**Leandro Zacarias:** também não,

**Ana Lucia:** A gente também não.

**Leandro Zacarias:** né?

**Eduardo Costa:** Então é um cenário até meio atípico,

**Ana Lucia:** Yeah.

**Eduardo Costa:** né, do que a gente tem como solução aqui na Credita,

**Leandro Zacarias:** Uhum.

**Eduardo Costa:** a gente vai ter que levantar vários requisitos que são novidades pra gente. não não enxergo como melhor caso de uso para um primeiro teste dessa POC, justamente devido a essas várias limitações de acesso. É, eu acho que seria mais fácil algum outro teste. que não não tem esses requisitos, mas eh pode ser interessante pra gente eh estudar essas essas funcionalidades, né, que a gente teria nesse motor.

  
  

### **00:03:09**

  

**Eduardo Costa:** Так.

**Ana Lucia:** Puxem ele, entendam, se aproximem e aí qualquer coisa depois vocês compartilham comigo pra gente ver como é que a gente faz, tá bom?

**Eduardo Costa:** Combinado.

**Ana Lucia:** Eh,

**Eduardo Costa:** No.

**Leandro Zacarias:** О.

**Ana Lucia:** boa. Em Minas Gerais, eu acho que o ponto mais crítico que eu tinha para compartilhar hoje era esse, tá, gente? Eh, tem uma mudança, mas vocês foram notificados. Eu acho que vocês estão ali no canal só da questão que a Júlia da BU de benefícios tá grávida, ela vai sair de licença maternidade daqui a pouco já. E aí com a licença maternidade da Júlia,

**Leandro Zacarias:** А Isso tá volta,

**Ana Lucia:** a Tát Monsef que era não,

**Leandro Zacarias:** né, de licença.

**Ana Lucia:** e é assim, né? A Tati era a liderança da Bom equity. Aí ela saiu de licença maternidade e a gente esperou a Rebeca voltar de licença maternidade. O Sérgio ficou interino no lugar da Tati. Quando a Rebeca voltou, a Rebeca assumiu o lugar da Tati. Agora que a Júlia vai sair de licença maternidade, a Tati vai voltar de licença maternidade.

**Leandro Zacarias:** Beleza.

**Ana Lucia:** A Tati vai assumir o lugar da Júlia de forma interina até a Júlia voltar.

  
  

### **00:04:43**

  

**Ana Lucia:** Então a gente tá sequenciando aí a mulherada saindo de maternidade, voltando, mas tá dando certo.

**Leandro Zacarias:** Sim, tá encaixando

**Ana Lucia:** Tá fazendo a filha que tá dando para substituir,

**Leandro Zacarias:** certinho.

**Ana Lucia:** tá? Então, Zaca, você acho que já tá acostumado, conhece a Tati,

**Leandro Zacarias:** Sim.

**Ana Lucia:** né, que você trabalhou em home. Eh,

**Leandro Zacarias:** Uhum.

**Ana Lucia:** o Cadu também tá saindo da Creditas. Aí o Cadu tá saindo mesmo,

**Leandro Zacarias:** Esse aí eu fiquei um pouco,

**Ana Lucia:** né,

**Leandro Zacarias:** né?

**Ana Lucia:** portfólio. E aí a Isa vai assumir tudo.

**Leandro Zacarias:** Justo agora que a gente tá migrando, ele vai

**Ana Lucia:** Originação e portfólio.

**Leandro Zacarias:** sair.

**Ana Lucia:** Eh, mas eu falei com a IS, ela tá muito animada, ela gosta de portfólio, né? Ela ela a atuação inicial dela era em portfólio de benefícios.

**Leandro Zacarias:** Uhum. Uhum.

**Ana Lucia:** Ela conhece muito muito muito muito muito do portfólio.

**Leandro Zacarias:** Uhum. Quando eu cheguei, ela era portfólio,

**Ana Lucia:** É.

  
  

### **00:05:27**

  

**Leandro Zacarias:** né?

**Ana Lucia:** Eh, nessa mudança eu acho que quem vai ficar mais atarefada aí, talvez um pouco sobrecarregada, vai ser a Lisa, né, que a liderança dela e da BU vai trocar, né? Ela vai ter que na chegada da Tati fazer toda a contextualização e dar esse suporte paraa Tati ali e ainda vai ficar responsável pela originação e pós-

**Leandro Zacarias:** M.

**Ana Lucia:** originação. Mas eu falei com ela, ela tá bem, tá animada. Então, também falei com a Júlia, ela tá bem, bebê, tá bem, tá tudo certo, todo mundo animado e agora é esperar os movimentos aí, tá?

**Leandro Zacarias:** Boa.

**Ana Lucia:** Mas eu acho que em linhas gerais, gente, que eu tinha para hoje ou para essa semana era isso, tá?

**Leandro Zacarias:** Uma dúvida. Febraban. A gente teve algum movimento aqui interno? Nunca de participar não, né?

**Ana Lucia:** Não,

**Leandro Zacarias:** Tá.

**Ana Lucia:** eu fui chamada para para falar lá no evento.

**Leandro Zacarias:** Por

**Ana Lucia:** Ainda tentei conseguir coninho extra,

**Leandro Zacarias:** hum,

**Ana Lucia:** né, ali,

**Leandro Zacarias:** mas não

**Ana Lucia:** mas não rolou.

**Leandro Zacarias:** rolou.

**Ana Lucia:** Mas não, o que a gente teve foi pontualmente de de fornecedor.

  
  

### **00:06:52**

  

**Leandro Zacarias:** Uhum.

**Ana Lucia:** No meu caso, foi essa questão.

**Leandro Zacarias:** Tá legal.

**Ana Lucia:** Eh, vou participar de um podcast na quarta lá.

**Leandro Zacarias:** Mazuk também, né?

**Ana Lucia:** É,

**Leandro Zacarias:** nessa.

**Ana Lucia:** o Mass vai est numa num da Pomelo, eu vouar um da ECT digital.

**Leandro Zacarias:** Uhum.

**Ana Lucia:** E aí foram esses os convites,

**Leandro Zacarias:** Bom,

**Ana Lucia:** mas a gente não teve movimento interno empresa assim.

**Leandro Zacarias:** legal, muito bacana. Depois eu O problema é que não fica,

**Ana Lucia:** Tentei conseguir pelo menos um para sortear entre vocês

**Leandro Zacarias:** não dá para assistir, né? Quem não vai não assiste, né?

**Ana Lucia:** aí.

**Leandro Zacarias:** Geralmente os as palestras poucas que vazam,

**Ana Lucia:** É,

**Leandro Zacarias:** né?

**Ana Lucia:** é, tem esses podcasts, né,

**Leandro Zacarias:** Aham.

**Ana Lucia:** que depois ficam no Spotify e tal,

**Leandro Zacarias:** YouTube.

**Ana Lucia:** mas maioria não, maioria ficar lá dentro.

**Leandro Zacarias:** Uhum. Só para quem tem credencial,

**Ana Lucia:** Mas assim,

**Leandro Zacarias:** né? Uhum.

**Ana Lucia:** eu vou lá, eu vou amanhã e quarta, vou assistir algumas coisas,

  
  

### **00:07:38**

  

**Leandro Zacarias:** Aham.

**Ana Lucia:** quando eu voltar eu tento compartilhar com vocês que que eu vi que a galera tá falando por lá.

**Leandro Zacarias:** Tá bom.

**Rodrigo Silva De Carvalho:** Fibrabanda, uns poucos eventos nacionais barra internacional, né? Porque tem muita gente de fora também, mas é majoritariamente nacional que realmente vale a pena assim o conteúdo que é distribuído lá. Tem tem muito evento que é bushitagem,

**Leandro Zacarias:** Sim.

**Ana Lucia:** É aquele lá,

**Rodrigo Silva De Carvalho:** né?

**Leandro Zacarias:** Aham.

**Rodrigo Silva De Carvalho:** Sendo bem honesto assim,

**Leandro Zacarias:** Não, lá é muito

**Rodrigo Silva De Carvalho:** quebrar banho é bem

**Leandro Zacarias:** legal.

**Ana Lucia:** né, Zaca?

**Rodrigo Silva De Carvalho:** legal.

**Ana Lucia:** Não vou dizer o nome também porque tá gravando aqui depois vazo, né?

**Leandro Zacarias:** Hã.

**Ana Lucia:** Mas aquele lá, aquele lá foi meio fraquinho, né?

**Leandro Zacarias:** Ah,

**Ana Lucia:** Eu acho um pouco fácil,

**Leandro Zacarias:** não.

**Ana Lucia:** mas eu tenho muita saudade do KC.

**Rodrigo Silva De Carvalho:** faz tempo,

**Ana Lucia:** Para mim acho era um dos melhores que tinha.

**Rodrigo Silva De Carvalho:** hein?

**Ana Lucia:** Faz tempo nada, Rodrigo. Fala assim que eu me sinto

**Leandro Zacarias:** Uhum. É, mas Febraban e o dizem que é muito bom a o da XP.

  
  

### **00:08:26**

  

**Ana Lucia:** velha.

**Leandro Zacarias:** Não é porque minha esposa trabalhava, mas o a XP tem um é o evento deles é muito legal.

**Rodrigo Silva De Carvalho:** O expert,

**Leandro Zacarias:** A Expert é pique febraban assim,

**Rodrigo Silva De Carvalho:** né?

**Leandro Zacarias:** né?

**Rodrigo Silva De Carvalho:** Eu fui no que o médico

**Ana Lucia:** É gigante, né?

**Leandro Zacarias:** bastante é gigante.

**Ana Lucia:** o evento

**Leandro Zacarias:** Aham.

**Rodrigo Silva De Carvalho:** palestrou.

**Ana Lucia:** deles.

**Leandro Zacarias:** E e não é porque tem o nome do XP, né, que parece que é mais fechado o XP, não. É um evento bem aberto, né, para as empresas.

**Eduardo Costa:** Mas esse da Febraban, o que que vocês avaliam assim que é é legal? Eh, a do conteúdo mais de produto, negócio, conteúdo técnico, networking,

**Leandro Zacarias:** Infraestrutura também, né, mano?

**Eduardo Costa:** as empresas eu nunca fui no da Febraban,

**Leandro Zacarias:** A infraestrutura network é legal.

**Eduardo Costa:** não sei como que

**Leandro Zacarias:** Ah, vale a pena. É muito

**Eduardo Costa:** é.

**Leandro Zacarias:** legal.

**Rodrigo Silva De Carvalho:** Para quem tá nesse mundo financeiro ali é o start de muito assunto novo

**Ana Lucia:** Onde

**Leandro Zacarias:** É,

**Rodrigo Silva De Carvalho:** assim.

**Leandro Zacarias:** é.

  
  

### **00:09:21**

  

**Eduardo Costa:** Ó, eu tenho mais uma curiosidade.

**Leandro Zacarias:** Olha

**Eduardo Costa:** Eu trabalhei um ano na Febraban, mas faz muito tempo.

**Leandro Zacarias:** só,

**Eduardo Costa:** Foi 2011.

**Ana Lucia:** é que você não trabalhou,

**Leandro Zacarias:** tem muita nov.

**Ana Lucia:** Edu? Me conta.

**Eduardo Costa:** 2011 é muito come de carreira de que até de gravatinha

**Leandro Zacarias:** Olha só,

**Eduardo Costa:** lá,

**Rodrigo Silva De Carvalho:** M.

**Leandro Zacarias:** eu também tive essa época aí de ter que trabalhar em

**Ana Lucia:** Ja.

**Eduardo Costa:** mas era bem bobinho lá porque a parte de tecnologia fazia alguns sisteminhas lá para ajudar os

**Leandro Zacarias:** gravatado.

**Eduardo Costa:** bancos, sei lá, teve uma época que, ah, vamos fazer um sisteminha para ajudar os bancos a fazer a gestão das agências que estão em greve. Eram coisas assim, sabe?

**Leandro Zacarias:** Mhm.

**Ana Lucia:** Boa. A reforçar só um pedido, Zaca e Rodrigo. Eh,

**Leandro Zacarias:** Mhm.

**Ana Lucia:** marquei a agenda semanal com o time da Fabrícia pra gente fazer a poque da escala. Preciso só aqui do lado de vocês, vocês garantam que a gente tá evoluindo e documentando até para levar no checkpoint semanal ali as evoluções do a detecção dos fluxos críticos dos times de vocês,

  
  

### **00:10:32**

  

**Leandro Zacarias:** Tá

**Ana Lucia:** se tem monitoria, se tem alarme,

**Leandro Zacarias:** bom.

**Ana Lucia:** eh se a gente tem runbook pra gente passar para eles e etc. E aí a gente vai vendo com eles a evolução também do lado deles,

**Leandro Zacarias:** Uhum.

**Ana Lucia:** tá?

**Leandro Zacarias:** Tá bom.

**Ana Lucia:** Já notifiquei people de que a gente precisa desse mês de setembro

**Rodrigo Silva De Carvalho:** อ

**Ana Lucia:** para fazer uma organização dos processos até paraa gente conseguir tirar insumos eh suficientes aí dentro da POC. Então, Gia e Luana estão alinhados que a POC vai começar a rodar em outubro,

**Leandro Zacarias:** Uhum.

**Ana Lucia:** tá?

**Leandro Zacarias:** Perfeito. Pode deixar. Acho que os dashboards também é importante, né? eles para eles terem uma uma visão de turbo shoot.

**Ana Lucia:** Tá tudo bonitinho aí,

**Leandro Zacarias:** Uhum. Tá bom. Vamos

**Ana Lucia:** gente.

**Leandro Zacarias:** organizar

**Ana Lucia:** Importante deixar tudo organizado, tá? De demandas que a gente tá tocando num geral.

**Leandro Zacarias:** aqui.

**Ana Lucia:** Eu vi uma mensagem, Rodrigo, em no Rodrigo Isaca, né? em algum canal aí do negócio da migração do admin que ele tava previsto para terminar hoje.

**Leandro Zacarias:** Sim.

  
  

### **00:11:44**

  

**Ana Lucia:** É isso

**Leandro Zacarias:** Faltam 2443 contratos.

**Ana Lucia:** mesmo.

**Leandro Zacarias:** Pronto. Tá no pelo menos essa parte de

**Rodrigo Silva De Carvalho:** Eh,

**Leandro Zacarias:** migração

**Rodrigo Silva De Carvalho:** o único cuidado que eu pedi para eles é a gente separar os contratos que estão na SCD pra gente fazer uma validação. Yeah. são dos cadocos. A gente migrou ali em stagem,

**Leandro Zacarias:** Perfeito.

**Rodrigo Silva De Carvalho:** vai fazer a validação e aí dando tudo certo,

**Leandro Zacarias:** Uhum.

**Rodrigo Silva De Carvalho:** a gente migra o restante. Mas a Marcelo inclusive adiantou,

**Leandro Zacarias:** Bom.

**Rodrigo Silva De Carvalho:** acho que era um número muito pequeno que estava na SCD,

**Leandro Zacarias:** Uhum. Sim.

**Rodrigo Silva De Carvalho:** então é só um residual ali,

**Leandro Zacarias:** Ela comentou isso hoje mais cedo. Só faltava essa validação, né, de CD para dar como concluída. O,

**Rodrigo Silva De Carvalho:** Yes.

**Leandro Zacarias:** a gente levou um susto hoje que, eh, tem algumas empresas que ainda estão sendo tratadas fora da data préreve, o privado ainda tá funcionando e a gente ficou com medo de ter migrado essas esses contratos, mas a gente só migrou quem tá ativo na data prévia.

  
  

### **00:12:36**

  

**Leandro Zacarias:** Então, esses contratos seguem sendo, eles vão ser ainda ser mantidos no admin,

**Ana Lucia:** W não é Wendido.

**Leandro Zacarias:** vão ficar mantidos no admin por um período ainda. Não tem contratos ativos. Eu preciso ver o volume. Depois eu vou entender com a Marcela quantos contratos são. É, também fico de surpresa. Eles continuam fazendo fechamento, continuam cobrando com boleto, tudo por fora da data prep.

**Ana Lucia:** Mas isso foi com mei de bola. Nossa, então porque se tá ativo,

**Leandro Zacarias:** É, eu não.

**Ana Lucia:** tinha que ter

**Leandro Zacarias:** Então,

**Ana Lucia:** migrado.

**Leandro Zacarias:** pelo que eu entendi, são casos que no tombamento a gente, aqueles casos que não tinha matrícula, trabalhador inexistente foi mantido assim.

**Ana Lucia:** Ah, deu

**Leandro Zacarias:** Exato. Aí foi mantido nesse nesse formato.

**Ana Lucia:** erro.

**Leandro Zacarias:** Não sei nem se deve ter alguma proteção legal quanto a isso, né? Eu sinceramente não me lembro, mas eu preciso ver o volume porque isso aí impede a gente de desligar. Pode que desligar, não é tão cedo, mas é um dos dos temas que impede a gente desligar o admin, né?

  
  

### **00:13:37**

  

**Ana Lucia:** Mas a frente de recendidos tá em estudo já,

**Leandro Zacarias:** Tem que ver até quantos contatos tem até

**Ana Lucia:** né? Pelo menos o PM de Collections tá com os materiais.

**Leandro Zacarias:** um uhum.

**Ana Lucia:** Ele chegou a compartilhar comigo. Gente, tem 300 páginas, não vou ler.

**Leandro Zacarias:** O do Rescindido, o do Recindido pegou até, teve até, acho que o Rodrigo talvez tenha mais detalhes, mas eu vi que tem até mais prioridade agora por conta do canastra, né, que tem uma uma data ali também para para fazer uma migração, né, das APIs deles. E a gente, se a gente manter esses caras no admin, a gente tem que implementar isso no admin também.

**Rodrigo Silva De Carvalho:** É, mas esses só se a gente for seguir com alguma estratégia para esses reincididos, né? Se a gente não for fazer nenhum movimento, não tem nenhuma prioridade. Agora,

**Leandro Zacarias:** Entendi.

**Rodrigo Silva De Carvalho:** dependendo do plano de ação, sim.

**Leandro Zacarias:** É,

**Rodrigo Silva De Carvalho:** Se a gente for renegociar,

**Leandro Zacarias:** é que se fificando de mim.

**Rodrigo Silva De Carvalho:** aí vai ceder de novo e aí os caras que já estiverem na canastra,

  
  

### **00:14:29**

  

**Leandro Zacarias:** Aham.

**Rodrigo Silva De Carvalho:** aí é um

**Leandro Zacarias:** É porque eu acho que vai ter trabalho porque a restauração tá forte ali,

**Rodrigo Silva De Carvalho:** problema.

**Leandro Zacarias:** né? A gente tava fazendo alguns, inclusive tivemos algumas agendas ali com a com a Carol, né? tava tocando de sobre resturação e possivelmente isso vai

**Rodrigo Silva De Carvalho:** Uhum.

**Leandro Zacarias:** ganhar mais volume, né?

**Rodrigo Silva De Carvalho:** É, o número é alto, né? São mais de 190.000

**Leandro Zacarias:** Uhum. Uhum. É, é o maior volume, é o maior, maor fatia que tá na de mim é de rescindido, né?

**Rodrigo Silva De Carvalho:** Sim,

**Leandro Zacarias:** W.

**Rodrigo Silva De Carvalho:** não acho que dá tempo fazer o tombamento desses caras projeto da Canastra. Acho que competir esses dois assuntos pode ser um tiro no pé.

**Leandro Zacarias:** Entendi. Então, possivelmente a gente vai ter que implementar isso no admin, né? Essa integração do canasta.

**Rodrigo Silva De Carvalho:** No,

**Leandro Zacarias:** Não

**Rodrigo Silva De Carvalho:** no.

**Ana Lucia:** Não é que o ponto é depende se a gente vai querer trabalhar a base de rescindidos.

  
  

### **00:15:20**

  

**Ana Lucia:** A área de negócio tem alguma estratégia para isso ou esses contratos vão ficar ali paradinhos do jeito que

**Leandro Zacarias:** tá,

**Rodrigo Silva De Carvalho:** Eh

**Leandro Zacarias:** mas esses mas tem rescindidos que estão sendo,

**Ana Lucia:** tão?

**Leandro Zacarias:** que tão sendo cobrados, não recupera, né? Tá tendo, tem eles, a gente não vai poder mais passar o kinab arquivo, pelo que eu entendi. Vai ter que passar via pay, não é? Então a gente vai ter que fazer mudança no admincindido não quer dizer que ele não

**Rodrigo Silva De Carvalho:** isso

**Leandro Zacarias:** tá tendo quitação, né?

**Rodrigo Silva De Carvalho:** a gente tá fazendo cobrança desses caras mesmo recindido.

**Leandro Zacarias:** Cara,

**Ana Lucia:** Aqui vira uma parcela pessoa física.

**Leandro Zacarias:** vira a cobrança. É, pessoa física, né?

**Rodrigo Silva De Carvalho:** física.

**Ana Lucia:** Vira empréstimo

**Leandro Zacarias:** Cobrança PF não recupera.

**Ana Lucia:** pessoal.

**Leandro Zacarias:** É,

**Rodrigo Silva De Carvalho:** Mas bom, entendi. Então,

**Leandro Zacarias:** é, é,

**Rodrigo Silva De Carvalho:** e aí aí essa cobrança física a gente tá repassando pro fundo como se fosse um pagamento de parcela daquele

**Leandro Zacarias:** é,

**Rodrigo Silva De Carvalho:** contrato.

**Leandro Zacarias:** sim.

  
  

### **00:16:05**

  

**Rodrigo Silva De Carvalho:** Se for isso mesmo,

**Leandro Zacarias:** Tem sim.

**Rodrigo Silva De Carvalho:** aí vai virar um problema.

**Leandro Zacarias:** É, eu acho que sim.

**Rodrigo Silva De Carvalho:** Aí tem que levantar o número desses reididos que estão na

**Leandro Zacarias:** Uhum.

**Rodrigo Silva De Carvalho:** canastra.

**Leandro Zacarias:** que estão sendo que estão recebendo, né, alguma atualização,

**Rodrigo Silva De Carvalho:** Sim.

**Leandro Zacarias:** porque senão a gente não vai passar kinab mais via arquivo, vai ter que fazer essa

**Rodrigo Silva De Carvalho:** É,

**Leandro Zacarias:** integração.

**Rodrigo Silva De Carvalho:** aí vocês passariam a informar a gente aqui em Fand para poder reportar pro fundo, que seria um caminho mais simples,

**Leandro Zacarias:** Pode ser.

**Rodrigo Silva De Carvalho:** né?

**Leandro Zacarias:** Em vez de chamar canasta, chama P de vocês.

**Rodrigo Silva De Carvalho:** É isso aí. A gente pensa em alguma coisa,

**Leandro Zacarias:** Tá bom. É,

**Rodrigo Silva De Carvalho:** mas seria bom não saber o número.

**Leandro Zacarias:** acho que vai ser a próxima próxima problema que a gente vai enfrentar esse,

**Ana Lucia:** É,

**Leandro Zacarias:** se a gente não mear.

**Ana Lucia:** mas eu já me adiantaria porque o nosso timing com a canastra também não é longo.

**Rodrigo Silva De Carvalho:** Sim.

**Leandro Zacarias:** Uhum.

  
  

### **00:16:40**

  

**Ana Lucia:** Eh, 9 de outubro.

**Leandro Zacarias:** Tá aí

**Rodrigo Silva De Carvalho:** É,

**Ana Lucia:** É,

**Rodrigo Silva De Carvalho:** comecei de outubro para virar fundo,

**Leandro Zacarias:** já.

**Ana Lucia:** então é para começar a virar fundo a entrega.

**Rodrigo Silva De Carvalho:** né? Já.

**Ana Lucia:** Então eu já levantaria essa semana, Zaca, com com apoio ali da Malui,

**Leandro Zacarias:** Tá.

**Ana Lucia:** do time de negócio. Quantos desses cenários a gente tem?

**Leandro Zacarias:** Uhum.

**Ana Lucia:** Eh, pra gente entender se a gente tem um problema ou não.

**Leandro Zacarias:** Tá bom.

**Ana Lucia:** Vamos primeiro confirmar se esse cenário realmente tá rodando, se existe algum caso. Aí depois a gente se desespera.

**Leandro Zacarias:** Qual o volume, né?

**Ana Lucia:** Exar.

**Leandro Zacarias:** Uhum. Tá

**Ana Lucia:** Tá bom.

**Leandro Zacarias:** bom.

**Ana Lucia:** Mas lá, qual que é o fundo? É que é o legado, né? Legado não tá no indank, né?

**Rodrigo Silva De Carvalho:** Não,

**Ana Lucia:** Mas tem coisa de consignado na canastra que não é ind

**Rodrigo Silva De Carvalho:** deve tá no tempos, deve tá no tempos dois,

**Ana Lucia:** bank?

**Rodrigo Silva De Carvalho:** que é o bolsão lá.

**Leandro Zacarias:** Uhum.

  
  

### **00:17:42**

  

**Rodrigo Silva De Carvalho:** Quando dá tudo errado,

**Leandro Zacarias:** É tudo, tudo foi pro tempos dois.

**Rodrigo Silva De Carvalho:** eles jogam pro tempos dois,

**Leandro Zacarias:** É, teve um período ali que migrou tudo pro Tempos dois.

**Rodrigo Silva De Carvalho:** né?

**Ana Lucia:** é que tempo,

**Leandro Zacarias:** É temporário,

**Ana Lucia:** o tempo é deveria ser intermediário.

**Leandro Zacarias:** né?

**Rodrigo Silva De Carvalho:** Uhum.

**Leandro Zacarias:** Aham.

**Ana Lucia:** Então a gente precisa entender mesmo esses casos aí pode ter acontecido de uma parcela disso até ter ido para tempo os dois, mas depois já ter sido cedido para outro fundo.

**Leandro Zacarias:** Uhum. Porque ele é transitório, né?

**Ana Lucia:** É,

**Rodrigo Silva De Carvalho:** Eh

**Leandro Zacarias:** Uhum.

**Ana Lucia:** obviamente tem as exceções, tem uma exceção outra ali que não conseguiu ceder pro outro fundo,

**Leandro Zacarias:** Uhum.

**Ana Lucia:** parou ali,

**Leandro Zacarias:** Uhum.

**Ana Lucia:** mas em teoria

**Leandro Zacarias:** Tá. É, vamos, a gente vai ter que ver esse volume aí, porque se não migrar vai ter que vai ter que implementar essa integração aí com com scd.

**Rodrigo Silva De Carvalho:** E aí essa cobrança PF acontece via operação ali mesmo. Emite boleto, cobra,

**Leandro Zacarias:** Ah,

  
  

### **00:18:31**

  

**Rodrigo Silva De Carvalho:** baixa o pagamento.

**Leandro Zacarias:** é, faz a pessoa geralmente faz a promessa de pagamento e aí quando ele paga, ele emite um evento, a gente escuta esse evento e dá como que tá da parcela. Aí se é total, se é parcial, se for parcial gera uma nova cobrança. Aí entra nesses

**Rodrigo Silva De Carvalho:** E essa emissão de boleto acontece como?

**Leandro Zacarias:** clubes.

**Rodrigo Silva De Carvalho:** Porque esses contratos não estão em service, né? Então não é em service que emite direto no Cobana.

**Leandro Zacarias:** Chocobana.

**Rodrigo Silva De Carvalho:** Será? Deve ser,

**Leandro Zacarias:** É,

**Rodrigo Silva De Carvalho:** né?

**Leandro Zacarias:** é,

**Rodrigo Silva De Carvalho:** Na mão lá direto no Cobana.

**Leandro Zacarias:** é. Uhum. O, tava pensando num outro tema aqui. Ah, eh, cara, teve algum avanço do seu lado daquelas migrações dos casos de usos do metabase para para outra ferramenta que seja quickite?

**Rodrigo Silva De Carvalho:** Não, o assunto ficou parado.

**Leandro Zacarias:** Ficou meio eu vi que teve uma trad ali,

**Rodrigo Silva De Carvalho:** né?

**Ana Lucia:** Não,

**Rodrigo Silva De Carvalho:** Eu tô com aqui.

**Ana Lucia:** a gente não vai migrar de ferramenta agora.

  
  

### **00:19:22**

  

**Leandro Zacarias:** tá? Só uma piar por

**Ana Lucia:** A questão é não, a questão é pra gente de TEC,

**Leandro Zacarias:** enquanto.

**Ana Lucia:** Deita tinha dado algumas alternativas naquela reunião, até tava falando com Rodrigo disso.

**Leandro Zacarias:** Uhum.

**Ana Lucia:** Acho que vale a aproveitar que você também tenha essa dependência, Zac junto com o Rodrigo,

**Leandro Zacarias:** Uhum.

**Ana Lucia:** voltar só vocês dois e a Dani, talvez bem reduzido o fórum para entender por tecnologia

**Leandro Zacarias:** Uhum.

**Ana Lucia:** quais são as alternativas que a gente tem, porque eles deram algumas alternativas que não precisaria de um MCP para chegar no metabase,

**Leandro Zacarias:** Uhum.

**Ana Lucia:** tá?

**Leandro Zacarias:** Tá.

**Ana Lucia:** Agora, mudar a ferramenta ainda não tá no radar.

**Leandro Zacarias:** Aham.

**Ana Lucia:** A questão com datab tá em fase de poqu.

**Leandro Zacarias:** É isso aí que eu tinha em mente.

**Ana Lucia:** tá em poque.

**Leandro Zacarias:** Inclusive, ela falou que ia ter uma reunião. Não, você chegou aí? Eu não.

**Rodrigo Silva De Carvalho:** tiveram algumas.

**Leandro Zacarias:** Ela não, eu não tava na agenda. Então tá

**Rodrigo Silva De Carvalho:** É, mas não foi conclusivo. Tá para resumir, né?

  
  

### **00:20:19**

  

**Leandro Zacarias:** bom.

**Rodrigo Silva De Carvalho:** Não foi poque ainda, foi discussão de uso case,

**Leandro Zacarias:** Meio comercial ainda ou não?

**Rodrigo Silva De Carvalho:** né? Mas sobre esse tema do metabase,

**Leandro Zacarias:** Tá.

**Rodrigo Silva De Carvalho:** eu entendo que são duas frentes, né? Uma delas foi o primeiro driver, que era a gente não ter um MCP, não conseguir habilitar,

**Leandro Zacarias:** Mhm.

**Rodrigo Silva De Carvalho:** isso gera uma dificuldade para evoluir com self healing.

**Leandro Zacarias:** Uhum.

**Rodrigo Silva De Carvalho:** E a outra é sobre de fato descontinuar o metabase, que eu entendo que vai ter que ter uma ferramenta substituta.

**Leandro Zacarias:** Sim.

**Rodrigo Silva De Carvalho:** Qual vai ser? E acho que isso ainda tá em discussão ali.

**Leandro Zacarias:** É porque ele é um risco, né?

**Rodrigo Silva De Carvalho:** Eles até disseram isso.

**Leandro Zacarias:** Não tem dono, né?

**Ana Lucia:** E eles estão eles estão analisando aqueles monte de querer, coisa que a operação Yeah. e tal para ver se consegue migrar. Eu vou fazer o seguinte, eu vou pedir para que deixa eu

**Leandro Zacarias:** Ага.

**Ana Lucia:** pensar. Bom, eu vou dar uma ideia aqui. Vejam se para vocês também faz sentido ou se a gente faz por outra abordagem.

  
  

### **00:21:15**

  

**Ana Lucia:** Eu ia sugerir vocês puxarem o time de data para tentar agilizar a parte de

**Leandro Zacarias:** Угуm.

**Ana Lucia:** tecar no metabase sem necessariamente passar por um MCT.

**Rodrigo Silva De Carvalho:** M.

**Ana Lucia:** eh para tentar destravar principalmente os agentes de cateló aí dos times de vocês, essas frentes, etc. No paralelo, eu vou chamar uma agenda, mas eu vou fazer uma agenda bem restrita. Eh, ponho vocês também, mas com aquela galera da operação, vou colocar aquelas 30.000 pessoas que apareceram lá.

**Leandro Zacarias:** Uhum.

**Ana Lucia:** Vou pegar um representante indicado,

**Leandro Zacarias:** Tá.

**Ana Lucia:** no máximo as três pessoas e o Thiago e a Dani de Deita pra gente cobrar o avanço daquele tema, porque é mais aquele tema lá que eu acho que tem a ver com descontinuar o

**Leandro Zacarias:** Угуm.

**Ana Lucia:** metabase do que necessariamente a nossa frente, porque a nossa frente a gente vai conectar com solução X ou Y, tudo bem? Agora, enquanto a operação tiver essa dependência gigantesca do metabase, a gente não tem muito como avançar. Faz sentido para vocês? Vocês têm uma outra sugestão, uma outra ideia?

**Rodrigo Silva De Carvalho:** Eu acho que faz sim. Só tem um ponto paraa gente além do do MCP que a gente eu vou voltar lá na agenda para ver o que que a gente discutiu e compartilho com você se eu pegar primeiro.

  
  

### **00:22:35**

  

**Rodrigo Silva De Carvalho:** Eh,

**Leandro Zacarias:** Tá.

**Rodrigo Silva De Carvalho:** o time usa muito metabase também,

**Leandro Zacarias:** Uhum.

**Rodrigo Silva De Carvalho:** porque scd é uma composição de várias informações de tudo quanto é lugar. Então,

**Leandro Zacarias:** Aham.

**Rodrigo Silva De Carvalho:** relatório 30 40 a gente usa para fazer consolidação de algumas coisas. Enfim, resumindo, ali em Bank a gente usa bastante como ferramenta de visualização de dados. Então, pra gente também é interessante a evolução da ferramenta de uma outra

**Eduardo Costa:** o próprio contexto ali de questão de benefícios. O time de operação faz uso bastante.

**Rodrigo Silva De Carvalho:** ferramenta.

**Eduardo Costa:** Sei que tem problemas de segurança na forma como o acesso eh das informações é configurado, mas até como ferramenta ele é infinitamente melhor que o Ridesh, assim, não tem nem comparação.

**Leandro Zacarias:** Ah, só que ele tem limitações,

**Rodrigo Silva De Carvalho:** Verdade.

**Leandro Zacarias:** né? Ele ele ele ele eu também acho ele na parte de visualização de dados ele é muito bom, talvez até melhor que o Quicksite. Agora em relação à exploração de dados, ele é meio limitado porque você não consegue cruzar bases, né? Você no Redest consegue cruzar mais de uma base. Não, no no metabase

  
  

### **00:23:39**

  

**Eduardo Costa:** S

**Leandro Zacarias:** não.

**Ana Lucia:** Acho que o maior problemática do metabase é que ele tá largado. O time de deita não responde por ele, nem a gente não tem dono.

**Leandro Zacarias:** É.

**Eduardo Costa:** M.

**Leandro Zacarias:** esses dias.

**Ana Lucia:** Aí ninguém evolui.

**Leandro Zacarias:** Aham. Lembra,

**Ana Lucia:** Acho que o principal problema é esse. Yeah.

**Leandro Zacarias:** lembra aquele caso de cartão que você perguntou até numa tarde para mim ali que que era aquela situação que não tinha informação lá em na BSP era uma limitação de queres do metabase que a gente teve que dar pirueta lá para fazer funcionar. Aí a gente pediu ajuda, acho que o Igor chegou a abrir um ticket e aí a Dani nos respondeu que eles não eram responsáveis. Eu até comentei, pô, Dani, aqui não é nem questão de procurar responsável, a gente tá pedindo ajuda com uma query. A gente não tava conseguindo entender como resolver, mas no final resolveu lá com o CL ajudou.

**Ana Lucia:** Mas eu acho que a maior problemática é essa. Não é uma solução oficial hoje da empresa.

**Leandro Zacarias:** Ah,

**Ana Lucia:** Ninguém cuida e a gente fica nesse limbo

**Leandro Zacarias:** aham. É, teve teve aquela vez que parou, né?

  
  

### **00:24:29**

  

**Ana Lucia:** aí.

**Leandro Zacarias:** O time de dat acabou atuando ali, mas deixaram claro que eles não são os donos, né?

**Ana Lucia:** Aí não sei de onde saiu a teoria da conspiração de que era que é meu, mas talvez nunca foi.

**Leandro Zacarias:** Sério?

**Ana Lucia:** Nunca foi.

**Leandro Zacarias:** Agora é Uhum.

**Ana Lucia:** Talvez por eu cuidar do dos times que cuidam da SCD.

**Leandro Zacarias:** Sim.

**Ana Lucia:** Rolou essa teoria aí.

**Leandro Zacarias:** É, mas tem uma planilha, viu Edu? Tem uma planilha com todos os casos de uso e lá, tipo, maior parte dos casos de uso de do metabase é do time de benefício.

**Eduardo Costa:** É até meio perigoso, né? Eles têm acesso a qualquer dado que as aplicações salvam. Então, como hoje tem alguns problemas ali que a gente salva coisas que não deveria,

**Leandro Zacarias:** Sim.

**Eduardo Costa:** eles têm acesso.

**Leandro Zacarias:** Uhum.

**Ana Lucia:** Tá bom. Mas eu vou fazer o seguinte, eu saindo dessa nossa call paraquias semanas,

**Leandro Zacarias:** Exatamente.

**Ana Lucia:** porque assim, além de tudo, só trazer essas informações para vocês. Eu vou estar na FEBRA, terça e quarta.

**Leandro Zacarias:** Uhum.

**Ana Lucia:** Semana que vem tem offsite de RS mais de segunda a quarta também.

  
  

### **00:25:29**

  

**Leandro Zacarias:** Tá.

**Ana Lucia:** Então essa semana tô aqui, manhã e quarta vou entrar numa agenda ou outra, vou ficar de olho no slack, mas se tiver alguma emergência vocês mandam no meu WhatsApp, tá? Aí quem sexta eu tô full mesmo. Semana que vem tem o offsite eh de reds mais. E aí são só 2 minutos aqui, ó, de tricô, né? Ano passado a gente teve desse primeiro offsite, eu pensei:"Nossa, vai ter piscina, vai ter passeio a cavalo, vai ter várias coisas, né?" Nossa,

**Leandro Zacarias:** Uhum.

**Ana Lucia:** aqui eh foram três dias de reunião com Sérgio,

**Leandro Zacarias:** Travou um pouquinho. É sério?

**Ana Lucia:** das 9 às 18.

**Leandro Zacarias:** Onde geralmente é onde

**Ana Lucia:** É num hotel fazenda no interior,

**Leandro Zacarias:** é,

**Ana Lucia:** mas eu não conheci nem metade do Hotel Fazenda.

**Leandro Zacarias:** né?

**Ana Lucia:** Você tem que acordar fazer atividade física, né? Ou você caminha ou você corre,

**Leandro Zacarias:** Aham.

**Ana Lucia:** certo? Corre, né? Aí você toma um banho correndo,

**Leandro Zacarias:** Uhum.

**Ana Lucia:** engole a comida, porque as novas têm que tá lá. Aí você tem reuniões até a hora do almoço,

  
  

### **00:26:32**

  

**Leandro Zacarias:** Sim.

**Ana Lucia:** almoça correndo, aí você volta para mais reuniões.

**Leandro Zacarias:** Uhum.

**Ana Lucia:** Aí à noite você tá só o pó da rabiola assim, ó.

**Leandro Zacarias:** Mas e e deve ser o inclusive, você nem consegue aproveitar o bar.

**Eduardo Costa:** É,

**Leandro Zacarias:** O tinha uns eventos assim na

**Ana Lucia:** Então eu fiquei

**Eduardo Costa:** e deve ser chega de noite,

**Leandro Zacarias:** flitor.

**Ana Lucia:** He.

**Eduardo Costa:** aí você tem uma pessoa do lado, você vai conversar e aí vira assunto de trabalho. às vezes não.

**Leandro Zacarias:** É porque só trabalho,

**Eduardo Costa:** Não,

**Leandro Zacarias:** né? Yeah.

**Ana Lucia:** Mas enfim,

**Eduardo Costa:** Ne.

**Ana Lucia:** vamos ter o offsite, foi bom a gente ter ano passado, a gente fez muitos alinhamentos para esse ano e tal, então vai ter o offsite aí. Então, segunda, terça e quarta eu vou estar de olho no Slack, mas de novo, se alguma coisa mais urgente pingar, vocês me mandam mensagem, tá?

**Leandro Zacarias:** Aí na outra semana aí é onite todo

**Ana Lucia:** No WhatsApp,

**Leandro Zacarias:** mundo.

**Ana Lucia:** não, aí é o feriado 7 de setembro, segunda-feira.

**Leandro Zacarias:** O imperso é quando 14.

**Ana Lucia:** Aí o in person é 14.

**Leandro Zacarias:** Verdade. Tem um

**Ana Lucia:** Tá bom? Também não esqueçam de puxar o time de produto para falar de negociação, política de desconto, todas aquelas coisas. Eu dei um toque hoje na Gabi. Eu tive o ano ano com ela, tá? Falei que vocês vão procurar o pessoal de produto pra gente começar a amarrar essas coisas também. Beleza?

**Eduardo Costa:** Tem um material inicial lá que o Víor já tá trabalhando.

**Ana Lucia:** Uhum.

**Eduardo Costa:** Vai ter essas conversas a mais. Sì.

**Ana Lucia:** Beleza. Ajudo vocês e mais alguma coisa?

**Leandro Zacarias:** que eu me lembre não, mas vão surgir aí no no seu slack como

**Ana Lucia:** Não. Tá bom.

**Leandro Zacarias:** sempre.

**Ana Lucia:** Que a força esteja conosco. Beleza.

**Leandro Zacarias:** Valeu,

**Ana Lucia:** Valeu, gente. Boa semana.

**Leandro Zacarias:** até mais pessoal para vocês também.

**Ana Lucia:** Beijo. Tchau. Bom descanso aí.

**Leandro Zacarias:** Ciao.

**Rodrigo Silva De Carvalho:** Valeu,

**Leandro Zacarias:** Ciao.

**Rodrigo Silva De Carvalho:** ciao.

**Ana Lucia:** M.

  
  

### **A transcrição foi encerrada após 00:28:26**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr