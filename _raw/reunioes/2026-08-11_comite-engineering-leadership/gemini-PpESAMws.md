# **ð Observações**  

 ago. 11, 2026

## **Comitê Engineering Leadership**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ana Lucia](mailto:ana.lucia@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com) [~~Ricardo Forcano Garcia~~](mailto:ricardo.forcano@creditas.com)

Anexos [Comitê Engineering Leadership](https://calendar.google.com/calendar/event?eid=MTRmYzJnMzZwNzV1aWdsdW1pcDNmdXM1aTFfMjAyNjA4MTFUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?usp=drive_web&tab=t.wmf68bvjhc2v) *(Algumas gravações estão indisponíveis)*

  
  

### **Resumo**

Abordando a centralização de comunicações, otimização de métricas e governança em migrações de sistemas de fornecedores.  
  
**Desafios de Comunicação Parceiros**  
A centralização de opt-ins entre domínios de conta e pessoa é necessária para evitar envios indevidos. A equipe de produto conduzirá um estudo completo para alinhar a governança dessas comunicações.  
  
**Monitoramento e Métricas**  
O uso excessivo de logs para dashboards prejudica a visibilidade operacional e impacta cotas de armazenamento. A estratégia mudará para focar em eventos estruturados e métricas de negócio definidas por área.  
  
**Gestão de Projetos Fornecedores**  
Migrações e projetos com fornecedores exigem envolvimento antecipado das equipes técnicas para mitigar riscos operacionais. O processo de aquisição será ajustado para incluir validações técnicas antes da implementação em produção.

  
  

### **Próximas etapas**

  - \[Thiago Goncalves\] Realizar Discovery: Solicitar que Léo conduza um estudo aprofundado sobre o desafio de opt-in.
  - \[Thiago Goncalves\] Coletar Contexto: Reunir informações com Cléo sobre os diálogos passados e fornecer o feedback necessário.
  - \[Eduardo Maçan\] Cancelar Reuniao: Comunicar na thread o cancelamento da agenda de hoje e a nova direção da conversa.
  - \[O grupo\] Organizar Reunião: Assegurar a presença de lideranças de Communication e Acquisition na agenda da semana que vem.
  - \[Renato Zannon\] Atualizar Logs: Investigar e informar o estágio atual da segregação de cotas de logs no backlog de fundação.
  - \[Renato Zannon\] Informar Cota Log: Reportar o status atual da gestão de cotas de indexação de logs por tribo para resolver problemas de sobrecarga. Essa medida visa permitir que cada tribo gerencie sua própria responsabilidade sobre os logs.
  - \[Fabricia Doria\] Elaborar Plano Migração: Desenvolver planos detalhados para as migrações do México, Minuto e do site. Os planos devem incluir etapas de teste e estratégias de reversão para garantir a segurança do ambiente.
  - \[A equipe\] Ajustar Processo Terceiros: Revisar o processo de envolvimento de terceiros em mudanças de produção para garantir visibilidade técnica desde o planejamento. O objetivo é evitar falhas de comunicação e garantir suporte adequado em novas contratações.

  
  

### **Detalhes**

  - **Contexto dos Opt-ins e Desafios de Comunicação com Parceiros**: Thiago Goncalves explica que existe um problema crítico na comunicação com parceiros, como o PicPay, onde a falta de uma base organizada de opt-ins impede envios de comunicações transacionais ou relacionais de forma adequada ([00:02:38](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.upspej3l8rrq)). A equipe discute que as soluções consideradas anteriormente foram superficiais, e há a necessidade de centralizar os opt-ins, seja em "Person" ou em outro domínio, para evitar envios indevidos ([00:03:55](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.jrg9b69qh3i9)).
  - **Ausência de Discussões Arquiteturais Recentes**: Aurelio Saraiva aponta que, após a reunião inicial, não houve continuidade nas discussões de arquitetura nos últimos dois meses, resultando em pressão para entrega imediata sem a devida validação de cenários complexos ([00:07:51](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.5fbpyzssga0y)).
  - **Definição dos Domínios de Conta e Pessoa**: Ana Lucia levanta a questão arquitetural sobre a distinção entre "Conta" e "Pessoa", argumentando que os opt-ins estão atualmente associados a uma conta e não apenas a uma pessoa ([00:10:14](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.bf7etdltwdtm)). Essa distinção é crucial para casos como cancelamento de conta, onde os dados devem ser mantidos por conformidade (LGPD), mas as comunicações precisam ser interrompidas ([00:11:32](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.6llg5kk3l0mh)).
  - **Alinhamento sobre Soluções de Curto e Longo Prazo**: Eduardo Maçan e Thiago Goncalves concordam que, embora a arquitetura definitiva ainda precise ser estruturada, é necessário um caminho imediato que resolva o problema dos parceiros e que seja extensível para uma solução sistêmica futura ([00:12:47](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.u2cx38g0e8yp)).
  - **Limitações do Domínio de Conta Atual**: Renato Zannon esclarece que o domínio de "Account" existente é utilizado estritamente para autenticação e preferências básicas (como idioma e nome exibido no app) e não comporta, no momento, a gestão complexa de opt-ins e preferências de comunicação ([00:15:14](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.cx50lmf45n4a)).
  - **Definição de Próximos Passos para o Discovery de Opt-ins**: Thiago Goncalves decide alinhar com Carol e Léo Cruz para que a equipe de produto conduza um discovery completo sobre o tema de opt-ins ([00:20:01](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.vt99ducltl71)). A reunião originalmente agendada será reprogramada para permitir esse processo de descoberta, garantindo que as áreas interessadas, incluindo a de comunicação, estejam envolvidas na validação da solução ([00:22:09](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.xukho7gdtd4p)) ([00:29:12](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.lvl4almg6ejc)).
  - **Complexidade das Comunicações CRM e Relacionais**: Thiago Goncalves e Renato Zannon discutem que a origem das comunicações, seja pelo time de CRM ou por áreas de Business Partner, gera confusão sobre a procedência e a governança das regras de envio, tornando a modelagem do problema mais complexa ([00:24:56](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.49vvlw7z2fph)).
  - **Gestão de Cotas de Logs**: Ana Lucia aborda o problema recorrente de esgotamento da cota de logs no Datadog, o que impacta a visibilidade e o monitoramento ([00:31:33](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.t9dlha3uk6dq)). Renato Zannon sugere a implementação de cotas por tribe para aumentar a responsabilidade sobre o consumo, embora a aplicação da medida ainda precise ser verificada junto ao time de Foundation ([00:33:00](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.ux3qo196uca4)).
  - **Logs versus Métricas de Negócio**: Renato Zannon e Aurelio Saraiva argumentam que logs não são a ferramenta ideal para dashboards de métricas de negócio devido ao alto nível de ruído e falta de estrutura ([00:34:08](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.w1gxcqqc79sv)) ([00:37:37](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.ev8sto10q19o)). Eduardo Maçan e os participantes concordam que a instrumentação deve focar em eventos estruturados e métricas de negócio, em vez de depender da indexação de logs para visualização em tempo real ([00:36:20](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.kx00imrkp7r9)) ([00:38:42](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.gs3eq5h2yhdm)).
  - **Monitoramento de Incidentes e Dependência do Datadog**: Ana Lucia destaca a preocupação com a perda de indexação de logs, essencial para a resolução de incidentes críticos, especialmente fora do horário comercial ([00:40:58](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.kl2mw48q8hf7)). A equipe observa que times operacionais, como os de motores e benefícios, utilizam o Datadog para monitorar comportamentos anômalos e fluxos automatizados, o que torna o acesso aos dados vital para a operação ([00:42:08](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.bpch7t9kfukg)).
  - **Contexto da Migração do CMS**: Fabricia Doria relata o histórico de dificuldades na migração do CMS, ressaltando que o time de Foundation foi acionado com pouca antecedência e sem o contexto necessário para avaliar a criticidade ([00:45:58](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.66atkvd839q7)). A equipe, após intervenção, identificou riscos operacionais e iniciou um plano estruturado para a migração, envolvendo a análise de impactos específicos no site, México e Minuto ([00:47:04](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.8u47ksdg7oao)).
  - **Processo de Envolvimento de Foundation em Migrações**: Thiago Goncalves e Fabricia Doria discutem a necessidade de melhorar o processo de aquisição de fornecedores e mudanças em ambiente produtivo para garantir que o time de Foundation seja envolvido precocemente ([00:50:47](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.we3pvxdg3vs)). Fabricia Doria confirma que o processo será ajustado para incluir uma etapa de validação técnica antes de qualquer migração, evitando riscos de disponibilidade e garantindo que o time tenha visibilidade dos parceiros e dos impactos técnicos ([00:53:13](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.gml0qsa6w5ff)) ([00:55:31](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.lmw6qhvclyum)).
  - **Supervisão de Projetos com Fornecedores**: Thiago Goncalves observou que projetos envolvendo fornecedores estavam sendo conduzidos excessivamente pela equipe de produto, o que gerou falhas na supervisão e clareza, citando discussões de "monet" como exemplo. Thiago Goncalves ressaltou a necessidade de maior proximidade da equipe com esses projetos, independentemente de um fornecedor ser o responsável pela execução ([00:57:54](https://docs.google.com/document/d/1HapLge10dE0YAHbSiXtBzkOxSjlCcSZb5ZEPpESAMws/edit?ouid=108913238464406425154#heading=h.q1h7syb7aema)).
  - **Envolvimento da Equipe de Aquisição**: Thiago Goncalves explicou que, embora a equipe de produto tenha liderado boa parte do trabalho anteriormente, a equipe de aquisição aumentou significativamente a participação nos últimos meses .
  - **Melhoria de Processos e Colaboração**: Fabricia Doria esclareceu que o objetivo da reunião foi garantir visibilidade e não apontar falhas, reconhecendo que Thiago Goncalves e Cléo não possuíam o contexto necessário sobre certos processos . Fabricia Doria se comprometeu a revisar e dar clareza aos processos internos, e mencionou que a equipe trabalhará nos planos para o México e para o "minuto" . Fabricia Doria solicitou que Thiago Goncalves e Cléo garantam a inserção da equipe no início dos processos caso tenham conhecimento de iniciativas relevantes, com o que Thiago Goncalves concordou .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=nUfvcTyaRPsA_4nPuT5vDxITOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 11, 2026

## **Comitê Engineering Leadership - Transcrição**

### **00:00:00**

  

**Thiago Goncalves:** Não tive nem tempo de conseguir ver ainda tudo que tava rolando, mas esse é um tópico bom. Eu queria falar sobre ele.

**Ana Lucia:** Eu acho que pode começar pelo L do Team, por ter a ver com um ponto que eu tô pedindo apoio de produto para puxar a discussão e aí eu acho que envolve vários de nós aqui. Pode começar por ele, Mar. Depois eu falo dos meus também. M.

**Eduardo Maçan:** Tá, eu vou eu vou eu vou editar aqui. Achei que é maçã Aurélio isanon at all, porque isso na verdade desrespeito a todos nós aqui, né? Eh,

**Thiago Goncalves:** M.

**Eduardo Maçan:** e aí, Thiago, o eu acho que é legal eh ouvir você também, como é que tá, como é que esse assunto tá em você, porque parece que eh toca principalmente communication e acquisition e os dois estão dentro do seu contexto ali. E a o que a gente, em resumo, o que a gente percebeu, a gente chegou esse, esse tópico lá para mim, pro Aurélio, pro Zanon ali, né, falando da, principalmente por conta de persons, né, porque teoricamente person seria um lugar onde a gente agrega informações sobre usuários,

  
  

### **00:01:16**

  

**Eduardo Maçan:** então a gente deveria de alguma maneira conectar o os opts com o usuário. Porém, Person um CPF e esses esses

**Aurelio Saraiva:** õ

**Eduardo Maçan:** optins, eles nascem antes, muito provavelmente do usuário ter uma conta aqui com a gente, ter um relacionamento mais. Então isso começou tomar uma cara muito transversal. E a gente eh conversando com a Aurélio também, a gente chegou à conclusão que a gente não tinha ainda uma visibilidade suficiente para saber se aqui se essa seria uma solução que atenderia todos os casos ou se eventualmente se fosse uma solução paliativa, que ela seria uma solução paliativa com o potencial de evoluir para alguma coisa que atendesse todos os casos. E aí,

**Thiago Goncalves:** Ага.

**Eduardo Maçan:** ah, só para concluir a o resumo, e aí a gente, eh, quando eu envolveu o Zanon também ali, o Edu, o Zanon, acho que acho que não tava não tinha tido conhecimento do assunto ainda. Acho que communication parece que também foi meio que pega de surpresa. Então, a gente decidiu fazer essa reunião eh mais tarde hoje pra gente tentar arredondar a bola e ver o que a gente precisa fazer, que decisões a gente precisa tomar para poder ter uma arquitetura, uma decisão arquitetural mais sólida.

  
  

### **00:02:38**

  

**Eduardo Maçan:** Basicamente é

**Thiago Goncalves:** É, deixa eu só trazer o contexto de onde isso surgiu e eu não sei se esse

**Eduardo Maçan:** isso.

**Thiago Goncalves:** negócio se perder um pouco, tá bom? Mas eh, deixa eu só trazer o contexto. Já faz vários inversions aí, talvez uns dois, quando a gente teve aquele problema, eh, a gente até puxou uma reunião com o Aurélio e com o Zanão, acho que com mais algumas pessoas. Aurélio tava ou Aurélio não, eu não tava focado lá no incidente. O Aurélio conseguiu participar pra gente começar essa discussão e trazendo já uma proposta. Eh, então já é um tópico que eu acho que deve tá aí, não sei quanto foi aquele incidente de benefício uns dois meses, primeiras férias da ANAL Lu. Eh, mas só trazendo contexto de onde que isso surgiu, tá? Isso de um problema com a PicPay. Eh, a gente tem um problema bem crítico com a Picfay, que é a gente não pode enviar comunicações, independente de qual plataforma tá sendo feita a comunicação, seja uma comunicação transacional, seja uma comunicação relacional, ou seja qualquer tipo de comunicação com o cliente da Pixpay que não tenha passado pelo funil.

  
  

### **00:03:55**

  

**Thiago Goncalves:** da parceria que a gente tem lá com a PicPay e a gente não pode nem oferecer outros produtos. Então tem uma restrição muito grande em relação à comunicação com PicPay. Só que vira e mexe, a gente tem algum tipo de problema de estar enviando comunicações que a gente não deveria estar enviando comunicação. Sempre aparece alguma coisa, ah, bloqueia o superfal, porque a gente não pode enviar comunicação com eles ou alguma coisa do tipo. Ou a gente enviou uma comunicação equivocada, eh, que a gente não deveria ter enviado. Isso é bem crítico para parcerias, principalmente a questão de de envio de comunicação. E aí quando surgiu esse tema,

**Aurelio Saraiva:** M.

**Thiago Goncalves:** a gente tava pensando em algumas soluções eh com o time de communication. Acho que o time de comunication deve ter até discutido um pouco com vocês, né? Eu acho lá que tavam com uma solução de tipo ter uma base, fazer uma consulta para cada mensagem, um negócio que ia ficar um trem bem bem esquisito. Eh, e aí o que eu falei com eles, eu falei: "Olha, esse problema do optim, ele é um problema, acreditas", assim, a gente não tem uma base organizada de quais são os que aquele cliente deu pra gente, o que que a gente pode falar, quais produtos podemos comunicar ou não eh com ele.

  
  

### **00:05:13**

  

**Thiago Goncalves:** E quando eu entro a parceria fica mais complexo ainda, porque tem a questão de contratos com cada um, cada tipo de parceiro que tem um contrato diferente e tudo mais. Então, quando surgiu esse tema, que eu falei: "É, pô, vamos aproveitar esse tema ao invés de fazer uma super gambiarra aqui, eh, e afim, vamos discutir uma solução, um uma solução que funcione aqui para pra gente centralizar os teams que a gente tem do cliente dentro da Credit. a princípio obtindo de comunicação, que era o objetivo principal, que a gente pode comunicar ou não, mas lógico que isso dá para estender depois para deir quais, se eu posso consultar o dado da pessoa e afins, algumas outras coisas. Eh, então essa foi a provocação pro time de acquisition. Eh, ali vamos pensar nessa base de opins e afins. E aí a gente puxou as discussões com o time de, quer dizer, começou com communication, aí a gente falou: "Putz, mas acho que quando a gente tá falando de optin, onde que a gente recebe os optins hoje?" É na hora que a gente tá construindo lead afins, que fica ali em communication, que é um que a gente tem toda a entrada da informação e eh aí a gente discutindo e falar: "Ah, mas isso acho que Aurorio até que trouxe, ó, isso daqui deveria estar centralizado, se eu não me engano, em em person." Aí o que que eu falei pro time?

  
  

### **00:06:43**

  

**Thiago Goncalves:** Eu falei: "Pô, não tem problema. Se é um problema nosso que a gente precisa resolver, mas que a gente precisa fazer isso em person, como é um problema que a gente precisa endereçar, a gente resolve isso de uma maneira inersce, em parceria, definindo bem a arquitetura e depois passa esse contexto pro pro time ideal pra gente resolver o problema. Então esse é o plano de fundo de onde surgiu essa discussão. E aí eu acho que talvez nas discussões de arquitetura a coisa ficou um pouco meio travada. Eh, acho que foi um pouquinho antes de eu sair de férias, até que quando eu saí de férias, o pessoal comentou sobre, falou: "Putz, acho que a gente precisava de você para ajudar nas discussões." Eu falei: "Ah, não tem como, puxem aí com a galera e vamos ver o que que a gente com que a gente anda, sabe?" Então o problema que a gente tem para resolver é um problema de não enviar comunicações indivíduas.

**Eduardo Maçan:** M.

**Thiago Goncalves:** principalmente pros times de parceria. Esse é o onde tá o maior problema, tá? Eh, parcerias t bastante problema em relação a isso. Com PicPay, então não se fala.

  
  

### **00:07:51**

  

**Thiago Goncalves:** Então é esse problema que a gente tinha que resolver, mas para mim daria pra gente resolver isso de uma maneira também mais ampla, já resolvendo na raíça. Так.

**Aurelio Saraiva:** Sim. Eh, eu acho que só completar também aqui, né? Eh, assim, teve a reunião no Imperson, tá? Eh, e eu acho que aí também de lá para cá, né, tá o Thiago, eh, a gente praticamente não teve mais interações sobre discussão sobre a arquitetura, sabe? A gente teve aquela reunião, né? E aí dando contexto para você, né? Aí umas duas semanas, eu acho que a esse tema voltou, digamos assim, ó, temos uma solução, vamos implementar.

**Thiago Goncalves:** Okay.

**Aurelio Saraiva:** Mas aí a gente passou dois meses sem discutir solução, né? Tivemos só aquela reunião lá e e assim a gente não validou,

**Thiago Goncalves:** Угу.

**Aurelio Saraiva:** não estressou cenários de communication, não estressou diversos outros cenários, né? E e aí eh vai você vai ver até talvez no mat lá eh tem até discussões que assim, ah, não, a gente precisa entregar porque precisa entregar com PQP, temos com prazos apertados, gente.

  
  

### **00:09:00**

  

**Aurelio Saraiva:** Mas pera aí, né? a gente precisa olhar a solução como como todo, né? Assim, não a gente ficou dois meses sem discutir, sem envolver ninguém, se puxar nada, né? E aí agora tem que entregar para ontem de com a solução que ninguém discutiu, né? Então, só para trazer um contexto para você aí, né? De desses pontos. Se você acompanhar o canal lá, você vai ver que teve algum, inclusive alguns atritos, né? relação a isso, prazos

**Thiago Goncalves:** É, eu vou vou pegar o contexto com a Cléo, principalmente ali das discussões que teve ou não,

**Aurelio Saraiva:** Sì.

**Thiago Goncalves:** mas também vou passar o feedback. Era para ter tido essas discussões para já tá isso bem redondo.

**Ana Lucia:** Vou dar uma opinião de quem viu algumas trades, não participou das agendas e de repente aí eu acho que a solução definitiva ela é um pouco mais complexa, eh, na minha visão, até dos pontos que eu vi nas tradutas. E aí, talvez nesse momento a gente tenha que ir para um um passo intermediário que não seja o topo da gambiarra, mas que talvez ainda também não seja definitiva.

  
  

### **00:10:14**

  

**Ana Lucia:** Por quê? Eh, até tentando lincar com uma outra discussão que eu falei para vocês, ah, tem uma outra tradam, vocês também estão cientes que eu já chamei vocês nessa conversa, que é o lance do cancelamento de conta e afins. Acho que tem um pedaço da arquitetura nossa que tá faltando ainda, que é a distinção de conta e persona, né? Uma coisa,

**Eduardo Maçan:** Yeah.

**Ana Lucia:** de conta e eu acho que os optins eles estão relacionados a uma conta, não a um person, mas tudo bem. Então para, né, e nem sei se é um escopo de acquisition, tá? Porque a pessoa pode dar um optin num trecho da jornada que não tem nada a ver com acquisition. OP não, não. Os opins, na minha cabeça estão gerenciados para em acquisition por uma questão que com o tempo foi tocando ali, mas não precisaria necessariamente. Se a gente tivesse bem definido os domínios de account, person etc. Poderia talvez em algum momento estar em outro time, em outro lugar. Eh, e por que que isso correlaciona ali? Porque é um ponto que a gente tava até falando, né, Zan? Eu chamei o Zanon quando ele voltou pra gente falar dessa questão da recuperação de conta, da do cancelamento de conta.

  
  

### **00:11:32**

  

**Ana Lucia:** Por quê? Quando o cliente cancelar a conta, isso não tem a ver com mascaramento de dados de perso. A gente tem que manter os dados. Se a pessoa não pediu, né, por conta do negócio da LGPD, os dados têm que ser mantidos, mas a gente tem que cancelar o envio de comunicações para esse cliente. Então, para mim, essa discussão do OPTIN tá muito associada a essa questão de um domínio que não tá bem resolvido ainda. Eu acho que por isso a gente bate muita cabeça nessas conversas.

**Eduardo Maçan:** Ja.

**Ana Lucia:** A gente deveria, talvez, assim como no passado, a gente abriu uma frente para discutir persons, eu já vou começar uma frente para para aprofundar a discussão de aspas e aí vou puxar maçã e etc, que eu sei que vocês estão andando com isso por conta do portfólio, o Sérgio tá puxando muita discussão sobre temas de assets em portfólio e como a gente retroalimenta toda essa esteira. Ele não tá dando o nome de assets, mas no final, né? É isso. Eh, então eu acho que a gente ainda precisa evoluir com esses dois temas, asset e account. Acho que esses temas ainda tão pipocando. E aí eu acho que não vai ser tão rápido nem tão simples a gente acomodar esse tema de account.

  
  

### **00:12:47**

  

**Ana Lucia:** Então, talvez para minimizar o problema com os parceiros, a gente tenha que ir para um alternativo ainda, até a gente chegar numa coisa mais definitiva.

**Eduardo Maçan:** Eh, eu concordo com a questão do da Cun, tanto que eu tava puxando já com Aurélio ali na na sexta-feira, na quinta-feira passada que a gente estava discutindo também com o Zanon, pra gente começar a estruturar um pouco esse domínio, porque não dá pra gente chegar onde a gente quer chegar, tratando esse assunto de uma maneira tão fragmentada e e reativa. Então, eventualmente pode deixar que eu puxo ou a gente unir forças aí,

**Renato Zannon:** Eu

**Eduardo Maçan:** não sei.

**Thiago Goncalves:** É, acho que só trazendo um ponto,

**Renato Zannon:** eu concordo que tem que Ne.

**Thiago Goncalves:** tá? Perdão, só bem rápido assim. Na realidade, para mim,

**Aurelio Saraiva:** M.

**Thiago Goncalves:** que existe ou communication, eu só preciso resolver um problema simples, eh, onde e aí eu tava tentando aproveitar isso pra gente ganhar força e resolver um problema de uma maneira um pouco mais sistêmica ou menos gambiarrado possível, porque a gente pensa em várias soluções super gambiarradas. Eh, então se isso vai ficar em account, em person, qualquer outro lugar, acho que é super tranquilo pra gente.

  
  

### **00:14:01**

  

**Thiago Goncalves:** E aí, na verdade a gente até, como é um problema nosso, se a gente tiver um caminho de solução, a gente contribui com o desenvolvimento, porque a gente quer, ao invés de eu gastar aqui para fazer uma supergambiarra, a gente coloca pra pessoa trabalhar junto e conseguir desenvolver algo um pouco mais inteligente, mesmo que seja um intermediário.

**Eduardo Maçan:** Isso.

**Thiago Goncalves:** No.

**Eduardo Maçan:** Atravessando mais uma vez os outros dois ali. Mas eu acho que é isso. A gente tem que definir um caminho, tá? não precisa ter a solução definitiva pronta, bonita, antes da gente resolver o problema que tá aqui, mas a gente precisa est razoavelmente convencido de que ele é extensível pro problema maior depois que um domínio vai tratar. Mas eh esse domínio ainda não existe.

**Renato Zannon:** É, eu concordo com a visão, tá, de que a gente precisa de uma solução que resolva curto prazo. Eh, mas acho importante olhar o norte, porque de só resolver meu problema e só resolver meu problema aqui, a gente caiu onde está. Então, a gente precisa ter um pouco de visão de norte pelo menos. Eh, mas o que eu ia, o que ia comentar só é que a gente tem um account, pode não ser o melhor nome, tá olhando agora, mas tem um account que é da parte de autenticação estritamente, tá?

  
  

### **00:15:14**

  

**Renato Zannon:** Eh, e isso é separado de Persons, tem algumas correlações, mas é exitamente separado de Persons. Eh, e ali tem um rascunho do que seria, talvez, quem sabe algumas questões de preferência, né? Especificamente ali tem duas preferências. Eh, um, o a língua que aparece no E, se é espanhol ou português. Eh, e dois, qual que é o nome que aparece para você no app? Essas duas coisas estão no account. De resto, tudo tá espalhado em vários outros lugares.

**Eduardo Maçan:** Qual que é o

**Renato Zannon:** É o nome, sim,

**Eduardo Maçan:** nome?

**Renato Zannon:** nome que aparece na tela. Isso aí tem um histórico de, enfim, eh, uma mé queria que a pessoa pudesse cadastrar usando só um e-mail e pronto. E aí, enfim, precisava de algum lugar para fé o nome da pessoa. Então, foi para lá.

**Ana Lucia:** Nunca saia da empresa,

**Renato Zannon:** Eh,

**Ana Lucia:** aquelas coisas, né, que a culpa sempre pessoa, certo? Falou outro dia numa reunião, eu falei: "Pois é, nunca sai". Yeah.

**Renato Zannon:** é sempre é sempre coitado da gestão anterior.

**Fabricia Doria:** Nunca seja o exestor.

  
  

### **00:16:18**

  

**Renato Zannon:** A gestão anterior é sempre cpada,

**Aurelio Saraiva:** É sempre

**Renato Zannon:** né?

**Fabricia Doria:** Nunca seja o exgestor, né?

**Renato Zannon:** É, mas esse ó,

**Aurelio Saraiva:** Да.

**Renato Zannon:** esse daí, esse daí deu treta, enfim, essa daí. Eh, mas assim, o que eu ia chegar no ponto só sobre o in account, eu acho que de um modo abstrato faria sentido, só que na prática Ok. O problema é que a gente não olha pra parte da pessoa, se se a pessoa tem conta ou não, para saber se a gente se comunica com ela. Eh, vai saber Deus de onde saem as bases que CRM usa, por exemplo. Então eu não teria assim, a gente pode ir para essa linha, mas eu acho que é, a gente vai ter que nadar um pouco contra maré nesse sentido, porque a gente dispara coisas para e-mails quaisquer, telefones quaisquer. A parte de cobrança também bem complexa nesse aspecto, né? a gente pode fazer um discovery aí de encontrar outros métodos de de contato para falar com a pessoa. Então, tem que ser bem estruturado isso. Eu acho que a a parte de account que a gente tem hoje, ela não serve para isso. estaria talvez mais próximo.

  
  

### **00:17:28**

  

**Eduardo Maçan:** É, acho que no final das contas eu acho que são vieses da mesma coisa que a gente não que a gente não atende. É, para mim assim, até a sessão se o usuário tá logado ou não,

**Ana Lucia:** É,

**Eduardo Maçan:** é alguma coisa que de alguma maneira tá dentro desse domínio, né? Mas

**Ana Lucia:** é que o mais comum no mercado, eu não sei se você tem até visão, mas que você também já trabalhou com cadastros, comas coisas,

**Eduardo Maçan:** Eh,

**Ana Lucia:** eh, eu também, normalmente no mercado são coisas separadas. Uma coisa é a conta, outra coisa são os dados pessoais. existe uma conexão, a mesma pessoa pode ter nontas eventualmente, pode ser um modelo de negócio, né? E eu acho que a gente acabou amarrando aqui eh essas coisas e agora acho que com expansão e a gente de fato começando a usar a mesma base e tudo mais, a gente começa a esbarrar nessas questões. E eu eu particularmente ainda acho complexo a gente deixar atrelado esse tipo de coisa à pessoa, porque a pessoa pode ter dois cadastros num mundo outro, né? eh com dois e-mails diferentes. Uma conta ela quer receber comunicação, na outra ela não quer, né?

**Eduardo Maçan:** Bom,

**Aurelio Saraiva:** Então, mas na a na a solução depois que a gente avançou ali, tá?

  
  

### **00:18:40**

  

**Eduardo Maçan:** Eu

**Aurelio Saraiva:** A gente inclusive tirou person do do centro do do optin, tá? Ou seja, a gente tava olhando para dados de contato diretamente, esse dados de contrato conectado de certa forma com Binding, né? eh com person, com account, coisas assim, e até preferências, tá? O que torna o que tornou a de certa forma o processo de obte eh um pouco mais complexo, né? Por quê, né? Que a gente precisa analisar vários cenários aí, tá? Eh, e assim, e o que eu comentei para eles ali assim, é, cara, a gente não precisa desenvolver a solução perfeita desde do momento sério, mas eu preciso ter o discover completo da solução. Se eu não tiver de coffe completa solução, eh, o que eu tô desenvolvendo aqui vai ser É um puxadinho só. E aí é o que o Zão comentou, sabe? Esse puxadinho vai continuar aí depois comunication vai fazer outro puxadinho. Aí depois outro time vai fazer outro puxadinho e a gente não tem uma solução definitiva aqui porque a gente não pensou em todos em vários e cases, tá? Então se eu acho que a gente tem que estressar os e cases aqui e a gente tem vários e cases complexos, tá?

  
  

### **00:20:01**

  

**Aurelio Saraiva:** eh, com parceria, envolvendo eh e-mail, WhatsApp, push notification, cara, a gente tem bastante coisa aqui. A gente precisa colocar tudo isso na mesa e e ver como é que a gente estrutura essa solução, tá? E aí sim, né? Aí a gente prioriza por pelo aquilo que tá doendo mais agora, que é parceria, né? Mas pelo menos a gente tem um norte de de contrato, de estrutura, de aplicação, né? De como gerenciar isso, tá?

**Thiago Goncalves:** É o que que eu ia comentar aqui. Então eu acho que vou eu vou comentar sobre o ponto dos anão e vou comentar sobre o ponto da Aurélio aqui. Vou começar de trás paraa frente do Aurélio. Então que que eu vou fazer, tá? Como já é um tópico que tá na mão do Léo, eh, mas ele tava com foco Léo Cruz, tá? Como produto, mas ele tava com foco de resolver o problema de parceria. Eu vou conversar com a Carol pra gente falar para ele fazer esse discover como produto do problema do optim como um todo, pra gente estender o escopo ali como um todo.

  
  

### **00:21:07**

  

**Thiago Goncalves:** E aí pra gente discutir solução técnica, mas eu acho que o primeiro passo é esse discover mais completo. Eh, assim, você comentou que tinha uma reunião hoje à tarde, nem sei se vale a pena seguir com com ela assim, sabe? Talvez v com a gente com a Carolça eles conseguem fazer um uma semana de foco nisso para ter um discover bem feito, sabe? E aí na outra semana, como o time já tava pensando em algumas soluções, trazer talvez a discussão da solução e afins, partir dessa proposta de solução, mas aí com discover, pensando nos novos cenários e afins, não

**Eduardo Maçan:** Pode ser. Acho que eu,

**Thiago Goncalves:** sei,

**Eduardo Maçan:** na verdade, até eu deram uma carteirada com o teu nome lá pra gente marcar logo

**Thiago Goncalves:** foi eu que puxei,

**Eduardo Maçan:** essa

**Thiago Goncalves:** porque eu falei, gente, pelo amor de Deus, tivemos, mas dado o contexto dessa discussão aqui,

**Eduardo Maçan:** e eu tinha porque eu tinha falado

**Thiago Goncalves:** eu acho que faz sentido, entendeu?

**Eduardo Maçan:** de puxar essa discussão mesmo. A gente, eu, Aurélio Zanão, a gente e o Edu, a gente fala, vamos, vamos fazer isso porque esse assunto tá quicando e a gente precisa começar a arredondar.

  
  

### **00:22:09**

  

**Thiago Goncalves:** É sim.

**Eduardo Maçan:** Então, talvez a gente use essa discussão para ter uma uma apresentação e ter certeza que o Washington acho que não tava

**Thiago Goncalves:** Exato.

**Eduardo Maçan:** no no contexto, segundo o Zanon, ali para ter uma balização, uma balizagem, balização, whatever, pra gente balizar ali de uma maneira rápida todo mundo e já disparar os próximos passos a partir dali.

**Aurelio Saraiva:** É,

**Thiago Goncalves:** Pode ser que eu não vou conseguir participar desse horário.

**Aurelio Saraiva:** eu acho,

**Thiago Goncalves:** Eu não sei que horário que é.

**Aurelio Saraiva:** é, eu só queria dizer M.

**Thiago Goncalves:** No.

**Aurelio Saraiva:** Um ponto ponto importante, tá? É assim, a gente falou do Washington aí, né, beleza? Para representação, tá? Mas assim, para mim o que o que tá falhando no processo aqui, tá? É que eh assim como Zal comentou em outro ponto também, cara, communication tem que estar envolvido na solução completa, sabe? O que acontece, né? Eh, a gente tá com o time fazendo o discovery, fazendo a solução e aí a gente quer fazer uma apresentação para communication. Olha, tá aqui, ó.

  
  

### **00:23:03**

  

**Aurelio Saraiva:** Vou informando vocês de como é que vai funcionar, sabe? Eh, eu preciso que o time de communication esteja envolvido em validar a solução,

**Eduardo Maçan:** Угу.

**Aurelio Saraiva:** né, completa, né, e que eles se entendam na solução e e valide. E isso não é uma apresentação, não é uma hora apresentando no slide como é que vai funcionar a solução e vai resolver, tá? Eh, eu acho que é essa ponta que tá faltando, ô Thiago,

**Thiago Goncalves:** É, mas é estranho o Tom falar que não tava envolvido,

**Aurelio Saraiva:** sabe?

**Thiago Goncalves:** sendo que o Tom tava participando das primeiras discussões, inclusive de como resolver isso. É, mas eu vou conversar internamente aqui com eles para para ver onde esse negócio se

**Renato Zannon:** Só, só entrando aqui.

**Thiago Goncalves:** perdeu.

**Renato Zannon:** A percepção de que o Tom tava desconectado foi minha,

**Aurelio Saraiva:** M.

**Renato Zannon:** tá? Ele não não foi ele que disse que não tinha participado.

**Thiago Goncalves:** Ah, tá,

**Renato Zannon:** É porque na reunião que eu participei semana passada ele tava completamente perdido.

**Thiago Goncalves:** tá.

**Renato Zannon:** Ele tava recebendo informações.

  
  

### **00:23:53**

  

**Renato Zannon:** O ponto do Aurélio, eh ele tava recebendo enfim, uma proposta, reagindo a uma proposta ao invés de est discutindo algo que ele já soubesse.

**Thiago Goncalves:** Tá. Tá.

**Renato Zannon:** Então eu não sei se foi algo que evoluiu no paralelo e aí depois chegou um pdfzão.

**Aurelio Saraiva:** É,

**Renato Zannon:** Toma aqui como a gente vai fazer, sabe?

**Thiago Goncalves:** Pode ser,

**Aurelio Saraiva:** é porque até até mesmo a interação dele no canal,

**Thiago Goncalves:** mas eu vou

**Aurelio Saraiva:** assim,

**Thiago Goncalves:** começar,

**Aurelio Saraiva:** praticamente não tem discussão dele no canal interagindo sobre a solução técnica, né?

**Thiago Goncalves:** tá? Eu vou vou corrigir isso aqui. Aí, só entrando no ponto do Zanão, que o Zanão trouxe de uma, eu até esqueci, mas agora que eu lembro de ter uma solução paliativa, né? Mas ah, CRM, na verdade, porosos canais, como CRM envia. Sendo bem honesto, eu tô achando que CRM é até um pouco mais simples, porque se de ter uma solução paliativa, porque se a gente tem assim, pensa assim, o nosso problema maior é PicPay, eu posso ter uma base dos clientes do PicPay ou quem tá fazendo lead do PicPay todo dia, eu vou lá e coloco isso como uma block listra e não vai ser enviado mais para essa galera de Picpay.

  
  

### **00:24:56**

  

**Thiago Goncalves:** O problema não tá sendo tanto ali em CRM, na minha visão. O que eles estão recebendo um monte de mensagem, quer dizer, não sei se é CRM, né? Eles estão recebendo mensagem transacional, por exemplo, de Crossell, de outras frentes, de outros produtos. Então, por exemplo, tá recebendo mensagem de auto, tá recebendo mensagem de seguros às vezes, sabe? Eh, aquelas vendas meio que é,

**Renato Zannon:** é que seja um outro produto na mensagem transacional.

**Thiago Goncalves:** então isso que eu tô na dúvida, se é uma mensagem transacional, relacional ali, de onde que tá vindo isso. Depois a gente tem uma solução meio rápida aí para isso.

**Renato Zannon:** É, é que assim, uma coisa a categoria da mensagem, outra coisa por onde ele foi enviado. Eu tem muita mensagem que éa nacional é de promoção que sai via plataforma de comunicação, porque é como a galera sabe fazer automação, né? Não tem nada em cima,

**Thiago Goncalves:** Uhum.

**Renato Zannon:** não tem muita coisa em cima da braze. Eh, e aí vai saber de qual redes que saiu esse smote de email.

**Thiago Goncalves:** Ah, mas é isso que eu tô falando.

  
  

### **00:25:56**

  

**Thiago Goncalves:** É, é relacional, mas tá saindo às vezes do costumero,

**Renato Zannon:** É

**Thiago Goncalves:** que foi construído por alguém de BP, não necessariamente pelo time de CRM. Era esse tipo de comunicação que eu tava falando que era mais transacional. Mas é,

**Renato Zannon:** perfeito.

**Thiago Goncalves:** não é o time de CRM que tá disparando. Às vezes é um time de BP que fez algum tipo de comunicação, que a gente tem um monte de coisa lá comum IO e que ninguém, todo mundo desconhece as regras.

**Renato Zannon:** Pô, é o que eu quis dizer é que esse tipo de comunicação é relacion, né?

**Thiago Goncalves:** É, não, eu concordo com você que é

**Renato Zannon:** Porque ser transacional é é mais tranquilo da e até esse tipo de caso é mais complexo de

**Thiago Goncalves:** relacional.

**Renato Zannon:** modelar, porque vai saber qual que é a origem desse negócio.

**Thiago Goncalves:** Exatamente. Exatamente. Mas você tá certo. A definição tava certa. tava associando a definição ao time, tá?

**Ana Lucia:** Eu queria dar só uma sugestão para ver vocês verem se faz sentido. O Thiago falou, né,

  
  

### **00:26:39**

  

**Thiago Goncalves:** Mas

**Ana Lucia:** que vai falar com o Léo Cruz para ver se ele fica encabeçado de fazer esse discovery mais de produto como um todo. E eu tava olhando as agendas, a gente tem agenda de tirin com semana que vem. E eu acho que essa é uma pauta que é importante a gente discutir num fórum mais sênior, porque parte do time ficar quebrando muita cabeça e a gente mesmo, eh, provavelmente por falta de definição macro de algumas coisas, como a gente tá falando person, onde é que esses e a gente só deixar isso na mão do time e tentar guiar, eu acho que eles podem quebrar muito a cabeça, mas também não gosto da ideia da gente se fechar numa salinha, definir e depois chamar Aí talvez uma sugestão fosse elencar uma pessoa mais senior representando communication, uma pessoa mais senior representando acquisition para participar dessa agenda semana que vem com a gente, participar dessa discussão e a gente definir, tá? Mundo ideal, a solução deveria ir para onde, tá bom? Ah, essa solução ela é difícil, ela é complexa, dá para fazer, não dá? Tá bom. Se é muito difícil, o que que a gente consegue fazer agora? Que vá nessa direção? no futuro e e e tem uma questão de domínio e responsabilidade aqui que a gente também vai ter que sentar como grupo e definir onde é que fica, né?

  
  

### **00:28:08**

  

**Ana Lucia:** Então eu eu fico com essa sensação de que a gente não tá saindo muito do lugar porque é um tema muito mais amplo e complexo do que o time consegue debater sozinho.

**Thiago Goncalves:** Sim, concordo. Mas na semana que vem não vai dar para ter, vai ter talvez o discover mais detalhado. Posso conversar com o Léo para ver se ele consegue mergulhar, viu?

**Ana Lucia:** Isso aí a gente leva pra nossa agenda mais técnica,

**Thiago Goncalves:** Is

**Ana Lucia:** o discovery do Léo, os representantes mais seniors dessas frentes e a A gente debate um pouco a questão de

**Thiago Goncalves:** sim.

**Aurelio Saraiva:** M.

**Thiago Goncalves:** Yeah. Eu só não tô acho na reunião do Steam

**Ana Lucia:** solução, a gente estende a gente.

**Thiago Goncalves:** comigo. Não lembro aqui.

**Eduardo Maçan:** Eh, é quinzeralmente nas quintas a gente eventualmente marca e convida as

**Thiago Goncalves:** Так,

**Eduardo Maçan:** pessoas conforme os assuntos vão vão surgindo. Esse foi o tema da semana passada que que a gente levantou ali porque o negócio tava quicando. Acho que vale a gente continuar. tava meio parado esse fórum porque a gente as grandes definições de arquitetura a gente meio que já teve e tava agora só implementando, né?

  
  

### **00:29:12**

  

**Eduardo Maçan:** Mas esse é um tema relevante pra gente discutir colegiado.

**Thiago Goncalves:** Eu

**Ana Lucia:** Cenas do próximo computador.

**Eduardo Maçan:** Eu gosto da da ideia.

**Ana Lucia:** Ah.

**Eduardo Maçan:** E aí, a última coisa nesse tópico, então, pra gente ter alguns minutos ainda pros demais.

**Fabricia Doria:** É 35 já.

**Eduardo Maçan:** Hoje a gente mantém essa reunião ou ela se torna redundante e a gente tira e trata disso

**Thiago Goncalves:** acho que não vale manter porque,

**Eduardo Maçan:** assim?

**Thiago Goncalves:** bom, primeiro que eu vou eu falo falo com o Léo aqui porque é o primeiro passo que tem que dar eh, com o Léo, com o Tomo e com a Cléo, na verdade, com a Carol também,

**Eduardo Maçan:** Beleza,

**Thiago Goncalves:** né?

**Eduardo Maçan:** então.

**Thiago Goncalves:** Porque a Carol vai ter que priorizar pro Léo conseguir tocar isso,

**Eduardo Maçan:** Beleza, então vou desmarcar,

**Thiago Goncalves:** correr com isso essa semana.

**Eduardo Maçan:** eu vou desmarcar e vou mandar uma mensagem na tradiz conversou aqui, que você vai puxar uma conversa e aí a gente a gente retoma a partir

**Thiago Goncalves:** Sim,

**Eduardo Maçan:** daí.

**Thiago Goncalves:** isso.

**Renato Zannon:** Que que é PM de communication hoje?

  
  

### **00:30:18**

  

**Thiago Goncalves:** A gente não, até trazendo contexto, né? A gente decidiu na época que deu esse problema, não deixar com PM de communication porque era o Túlio. Eh, impossível. Aí, por isso que a gente passou pro Léo como acquisition também por causa da entrada dos opins. E o Léo tinha bastante contexto sobre optings por causa de acquisition, entendeu? Agora talvez já dê pra gente passar isso pra Júlia, mas aí eu converso com a Carol pra gente ver. Mas como o Léo tá no contexto, talvez vai ser mais rápido, tem uma semana para fazer isso, ele já mata isso, talvez depois passe o contexto pra Júlia. Mas na época a gente tomou essa decisão porque é impossível eh contúlio lá tava meio impossível. Tudo bem que também não avançou com Léo, né? Mas mas eu acho que foi mais os encontros aí do que qualquer outra coisa.

**Ana Lucia:** Boa. Aí vocês estão falando para remarcar, né, pra sexta

**Thiago Goncalves:** É porque qu tem os comitês, né?

**Ana Lucia:** posa eh, logs, eh, vários TVs em cima de logs, data dog. Calma, mais uma, um dia de cada vez.

  
  

### **00:31:33**

  

**Ana Lucia:** logs primeiro, separado de todas as outras discussões. A gente, pelo que eu entendi com os times, a gente segue com problema de acabar a cota de logs eventualmente. Parece que no mês passado inclusive tivemos um problema. E aí como é que a gente ficou sabendo? Porque áreas que t dashboards em cima do data Dog reclamaram e etc. E a gente foi ver, me pareceu que é isso aí. Eu lembro que num passado não tão distante a gente estava falando sobre a algumas possibilidades. Uma que era entender se de fato nesse momento a gente não precisa de uma cota maior de logs, dado o crescimento da empresa, dado que a gente tá crescendo lead, crescendo originação, será que a gente não precisa aumentar a nossa cota de logs? Acho que essa é uma discussão. E a outra que era aquela questão da gente segregar algo eh a questão de cota de log por times, por áreas, assim cada time ter mais controle e autonomia do volume que joga ali. Porque hoje se um time entrega alguma coisa bugada que gera um monte de log, derruba todo mundo, né? Ninguém vê mais log porque consumiu a cota da empresa inteira. Aí eu queria saber com vocês se a gente teve alguma evolução nessa frente dessas discussões.

**Renato Zannon:** por eh essa segunda parte da separação das cotas, eh que na verdade a intenção é a gente ter cotas de logos por

  
  

### **00:33:00**

  

**Aurelio Saraiva:** S

**Renato Zannon:** tribe, tá? Porque qual que é o problema eh na maior parte dos caros? Eh, não é tanto um aumento geral de consumo de logs, eh, meia dos de aplicações que consomem demais e aí consome a log a cota de todo mundo. Eh, então a ideia é ter um pouco mais de localização na responsabilização sobre isso, né? do tipo, olha, se você não olha pro consumo da sua aplicação,

**Thiago Goncalves:** M.

**Renato Zannon:** vai ser os do time que você vai que vão perder e não de todo mundo. Então, eh, gera um pouco mais essa sensação de responsabilidade. Isso até onde eu saia tá em backlog foundation, eu vou vou me atualizar sobre como que tá o estado da implementação.

**Aurelio Saraiva:** M.

**Thiago Goncalves:** Mas uma dúvida, não tem uma ação meia rápida pra gente pegar aí os 10 principais ofensores e jogar na mão da galera e falar: "Gente, reduz esse negócio aí ou uma validação, né? Tá fazendo sentido esse número ou não?"

**Renato Zannon:** Então, a gente já fez isso algumas vezes, eh, só que às vezes acontece de outra aplicação da pau,

**Thiago Goncalves:** Aham.

**Renato Zannon:** sabe? A aplicação fica lá dando pau várias horas,

  
  

### **00:34:08**

  

**Thiago Goncalves:** Sim.

**Renato Zannon:** ninguém vê e consumiu a cota de

**Thiago Goncalves:** É,

**Renato Zannon:** lobo

**Thiago Goncalves:** a gente já teve um caso desse aqui que viramos lá um looping e quebramos todo mundo, né?

**Ana Lucia:** É raro,

**Thiago Goncalves:** Eh,

**Ana Lucia:** mas acontece com

**Renato Zannon:** Uhum.

**Thiago Goncalves:** é raro, mas acontece. Concordo com você.

**Ana Lucia:** frequência.

**Thiago Goncalves:** Era mais se a gente tá com um problema eminente agora, rolando, né? Era

**Renato Zannon:** É, não, você a gente fez algumas vezes esse caso de pegar as aplicações top lá e e olhar,

**Thiago Goncalves:** bem.

**Renato Zannon:** mas mudam, né? Não são sempre as mesmas.

**Thiago Goncalves:** Uhum.

**Renato Zannon:** Eh,

**Ana Lucia:** Ah.

**Renato Zannon:** tem esse aspecto. Outra coisa é, a gente não deveria estar usando log para dashboard. Eh, então porque tem todo esse ponto, tem várias outras opções diferentes no Data Dog para isso, tem métrica, tem spams, tem várias formas, inclusive tecnicamente melhores. Eh, mas o time, os times ainda têm muito hábito de usar logs, pior ainda em casos que envolvem eh consequências de negócio.

  
  

### **00:35:07**

  

**Renato Zannon:** Então, eh,

**Thiago Goncalves:** Ne.

**Renato Zannon:** o Betador vira uma aplicação tier um pra gente de alta criticidade por acreditos.

**Ana Lucia:** Eh,

**Renato Zannon:** Eh, então eu acho que esse que é o problema, na verdade, é um pouco a metodologia da construção desse dashboard, que por mais que a gente ajuste as cotas, enfim, log ainda é algo que a gente pode não indexar, né? E aí só um asterisco pequeno, só de terminologia, a gente não perde esses logs, tá? Então, se a gente precisar para auditoria, para qualquer coisa, eles estão arquivados. Eh, a gente só perde a indexação deles. Então, não dá para acessar diretamente no data do, fazer dashboard, etc., Mas eles estão arquivados da NS3 mesmo depois que acaba.

**Eduardo Maçan:** É, eu eu acho que assim, vírgula, eh, que elas deveriam ser separadas assim, porque acho que as nossas aplicações elas têm que estar instrumentadas com métricas de negócio, além de métricas técnicas e a gente deveria extrair o acompanhamento disso e ter os dashboards em tempo real do do que tá acontecendo com elas. Eu concordo que assim, o Data Dog não deveria ser a ferramenta pra gente ter o acompanhamento, os o os dashboards, as sumarizações em si, mas não sei.

  
  

### **00:36:20**

  

**Eduardo Maçan:** Acho que a gente deveria sim capturar essa essa informação. Acho que isso deveria est muito mais próximo do desenvolvedor instrumentar, até porque deveria ser um hábito nosso de pensar em métricas de negócio na aplicação, do que eventualmente um caminho indireto por eh data, sabe? Eh, talvez assim a gente organizar a coleta, a sumarização e envio para data a partir dessa fonte, mas e não depender do datadog como a a métrica de negócio diretamente, mas ele eventualmente pode ser a fonte. Não, não faz sentido para vocês.

**Ana Lucia:** Да. M.

**Renato Zannon:** Só só reagir aqui. Eu acho que sim. Eh, inclusive a gente tem o openem collector para a gente poderia direcionar métricas e logs para outros destinos. Exatamente. Eh, acho que a gente pode chegar numa, é que eu acho que é uma discussão paralela aqui, que é como que a gente disponibiliza dados para negócio, né, métricas para negócio, eh, que aí tem toda a discussão de data breaks junto, etc. Eh, mas só para fechar um ponto aqui, eu acho que aqui especificamente é sobre logs como sinal, porque logs são uma uma visão muito suja, eh,

**Thiago Goncalves:** He.

**Renato Zannon:** e que tem muito ruído, tem exception, tem não sei o quê, etc., que é diferente de métricas de negócio, né?

  
  

### **00:37:37**

  

**Renato Zannon:** Se o time tá emitindo métricas,

**Aurelio Saraiva:** Yeah.

**Renato Zannon:** tem uma instrumentação explícita na aplicação, é menos um problema do que o caso de logs diretamente.

**Eduardo Maçan:** Não, perfeito. Mas aí, tipo, só atravessando mais uma vez, mas tipo, eu fiz uma venda, sei lá. Isso deveria ser um log de sucesso de eu eh para para uma pessoa técnica ver também. Eh, é isso que você falou. a gente pode pegar esse esse log e estripar ele da sujeira e direcionar esse evento pra data e aí de lá tirar os o dashboards. pelo menos como eu acho que a gente deveria pensar assim no geral, deveria nascer da do evento real comitado num banco por um sistema eh software. Yeah.

**Aurelio Saraiva:** Então, mas reagindo aí,

**Ana Lucia:** Так. M.

**Aurelio Saraiva:** ô Marcel, desculpa, Ana Lu, mas eh sim, assim, um evento da aplicação, sim, um log mandar direto para data como estrutura de evento, eu acho que não, sabe? Porque aí que tá, senão a gente vai ter que ficar garimpando num monte de log em formato diferente, cada um escreve de formato diferente. É um negócio totalmente aberto.

  
  

### **00:38:42**

  

**Aurelio Saraiva:** A gente tem tanto problema com dados Pia aí dentro que a gente não consegue nem criar uma máscara decente sem quebrar o log das pessoas, porque cada um es cria de forma diferente,

**Eduardo Maçan:** M. О.

**Aurelio Saraiva:** sabe? Eh, eu acho que a gente tá eh tentando transformar log em evento, só que log é é apenas um status temporário da aplicação e talvez só para auditoria a gente deveria estar usada, sabe? Se a pessoa quer mandar um evento sobre uma compra concluída,

**Thiago Goncalves:** Tá.

**Aurelio Saraiva:** que mande um evento compra concluída, sabe? Eu acho que é isso que tá tem que tá acontecendo,

**Thiago Goncalves:** É, eu concordo.

**Ana Lucia:** Yeah.

**Thiago Goncalves:** Ô, Anelu,

**Aurelio Saraiva:** né?

**Thiago Goncalves:** deixa eu só é o mesmo tópico aqui dele que tô cortando todo mundo. Peço desculpa, tá? Tô, tô com facão, mas é, eu concordo com a visão do Aurélio, né? E a gente tem uma discussão aqui de qual ferramenta para isso, qual é o melhor cenário e afins. Tem apps do data bricks aí que é um negócio que resolveria isso muito fácil.

  
  

### **00:39:35**

  

**Thiago Goncalves:** Não necessariamente é um tema tão complexo se é, sei lá, se é de um banco de dado específico que daria para fazer uma replicação e conectar direto comite, por exemplo. Mas a gente também já discutiu um pouco sobre isso e aí entendu que talvez não seja exatamente o caminho ideal. Então, acho que é um tema que a gente precisa sentar e e discutir mais profundamente, né? Mas eu esse negócio de logs com as métricas de negócio ou esse tipo de coisa, eu acho que a gente não consegue controlar a esquima que deveria ser bem definido e evolutivo. Imagina logo vai ser uma loucura.

**Ana Lucia:** Eh, aí eu queria só voltar no ponto que eu eu na minha cabeça os temas hoje estão ali, mas eu separo. Eu acho crítico a gente ficar sem indexação de log.

**Aurelio Saraiva:** Ja.

**Ana Lucia:** Dá um problema. 3 da manhã, eventualmente a gente entra e vai penar para poder resolver. E aí conforme os produtos vão cada vez ficando com esteiras mais automatizadas e a gente vai ter o crescimento aí do cartão de crédito, esse ponto me preocupa, né? Acho que esse é um ponto, independente dos dashboards, tá, eu acho que assim, a qualquer hora que der um problema, a gente tem que ter a capacidade rápida de entrar,

  
  

### **00:40:58**

  

**Aurelio Saraiva:** M.

**Ana Lucia:** analisar e fazer um tributá. A questão do log, o que me preocupa é nesse sentido, a gente avaliar rápido o que tá acontecendo em produção. Aí tem um outro ponto que é o ponto dos dashboards. Qual que é a melhor solução? Ah, por isso que eu separei até na nossa pauta, eu não tenho a menor ideia. Eh, e aí eu acho que esse é outro papo pro Steir comer e que a gente tem que sentar e pensar pra gente direcionar as áreas. Eh, por exemplo, esse problema que a gente passou ontem, que o pessoal me acionou, é que assim, ó, o time de motores não tem dentro do crio uma forma fácil de ver volume de aprovação, rejeição de política e etc. Por que que tá aprovando mais? Por que que tá aprovando menos as coisas lá dentro do crivão parto? E a gente tem isso na no nível de do data Dog, porque também é uma métrica que o time de desenvolvimento precisa saber.

**Thiago Goncalves:** Угу.

**Ana Lucia:** eventualmente a gente começa a reprovar todo mundo em política. Isso tem que acender um alerta que é o ponto do maçã, que são as métricas entre aspas de negócio. E a gente tem que parar tudo e resolver se a gente tá negando todo mundo.

  
  

### **00:42:08**

  

**Ana Lucia:** Então eu acho que a vida ela é um pouco menos preta e branca e é mais um vários tons de cinza mesmo. Tem tem métricas que elas não são puramente técnicas e não são puramente de negócio, elas são um pouco misturadas. E eu acho que ali no escopo de risco a gente tem muito esse cenário. O que aconteceu ali foi em motores e foi em formalização de benefícios. Por que formalização de benefícios? A gente tem 70% da esteira de consignado que vai embora automatizada. Ninguém interage com esse cliente. Então eles usam o data do Dog para ficar monitorando. Se eles vem algum comportamento de retorno das políticas de risco a normal, eles têm liga e desliga para fechar a esteira automática e virar tudo para eles na mão, entendeu?

**Thiago Goncalves:** Ô, Ana Lu, e qual é o tempo mínimo? Tipo assim, essa galera não tá olhando esse dado, por exemplo, no data do Dog a cada 2 minutos,

**Ana Lucia:** A cada 5 minutos é muito, é o tempo todo. A cada cinco,

**Thiago Goncalves:** a cada 5 minutos eles,

**Ana Lucia:** 5, 10 minutos, no máximo.

**Thiago Goncalves:** quer dizer,

**Ana Lucia:** O

**Thiago Goncalves:** tem o monitoramento da métrica lá que vocês acionam isso automaticamente,

  
  

### **00:43:17**

  

**Ana Lucia:** Uhum.

**Thiago Goncalves:** correto?

**Ana Lucia:** Não tem muitas nuances ali que a gente ainda não chegou a aprofundar, né, dessas métricas.

**Thiago Goncalves:** Uhum.

**Ana Lucia:** Então tem um controle que também tá manual lá na mão do time de formalização, que eles se eles pegam ali uma suspeita de fraude, alguma coisa que por algum motivo tá passando muito,

**Thiago Goncalves:** M.

**Ana Lucia:** tem algum comportamento anômalo, eles vão lá e fecha, fala: "Agora passa tudo aqui na minha mão". A gente deveria evoluir para ter uma esteira mais inteligente, fazer isso cada vez mais automatizado, sem precisar deles, com certeza. Mas hoje a gente tem esse fluxo também com eles, tá? Yeah.

**Aurelio Saraiva:** Mas, ô, Nalo, eh, eu acho que se a gente estabelecer a cota de log por tribe, eh, teoricamente a gente resolve esse ponto aí, sabe? Porque a index a o que tá disponível na indexação é a responsabilidade daquela tribe, se ou seja, se ela tá poluindo, né? Se ela tá poluindo o log dela e estourando e queimando a cota de indexação, é responsabilidade dela. Então ela tem que manter limpa o a a estrutura, né?

  
  

### **00:44:27**

  

**Aurelio Saraiva:** O porque no no cenário no cenário padrão aqui, no mínimo 24 horas tem que ter o log. Claro, não tô falando de log de duas, três semanas atrás, porque eu acho que, se não me engano, acho que não tem nem indexação mais. Aí não tem jeito mesmo, mas 24 horas seria factível a própria CLB gerenciar a cota dela de responsabilidade sobre a indexação. 7 dias, né?

**Renato Zannon:** Acho que follow up disso só para não deixar o tempo. Eu vou informar melhor como é que tá essa questão eh da cota por tribe, que acho que seria a solução ideal aqui para esse caso de tribut que a levantou. Eh, e acho que a gente pode deixar para uma próxima falar sobre se a instrumentação de aplicações deveria estar disponível de alguma forma pro sistema de negócio.

**Thiago Goncalves:** instrumentação.

**Ana Lucia:** Vai lá, Fá. Tak.

**Thiago Goncalves:** Tá.

**Fabricia Doria:** Não, gente, é só porque é importante aqui. Vou tentar ser o mais suscinta possível porque eu tive que desvendar o mistério na semana passada. Demandou tempo para entender o que tinha acontecido ali. No dia 17 de julho, o Zanon foi acionado eh pelo Léo ali, pelo Léo Cruz, eh informando que precisava fazer a migração do CMS, né, e que eles iam, isso era dia 17, que eles iam encerrar as atividades com a empresa no dia 21 e já queriam agendar,

  
  

### **00:45:58**

  

**Fabricia Doria:** né? O Zanon tava saindo de férias, nessa semana seguinte ali, eles acionaram o time de Foundation pedindo uma ajuda, né? Colocaram o time de Foundation numa reunião com um parceiro. O time não tava contextualizado, não sabia especificamente o que que era. E aí, ã, o Jefferson recebeu um acionamento da da Carol Gancev pedindo ajuda, porque o time de Foundation não tinha entendido a criticidade, né? Na reunião que eu tive na semana passada com o meu time, o o Jefferson compartilhou, fá, a gente precisa entender o que tá acontecendo aqui com com a migração do CMS, né? Nos acionaram e tal. Eu fui atrás aí. Eu fui entender com o Léo eh qual era a urgência, qual era a criticidade, o que que tava acontecendo. Eu queria me contextualizar. E aí o Léo falou que esse projeto tá desde o ano passado, que eles estão trabalhando, né, com com as empresas e que precisavam migrar porque tinha uma urgência. Aí ele até mencionou o nome da Nalu e do Maçã. Eu fui falar com o Maçã porque a Nalu tava de férias, né? Aí o Maçã também não tinha maior contexto.

  
  

### **00:47:04**

  

**Fabricia Doria:** Eu fui falar com o Igor, falei com a Núbia. A Núbia me falou que o contrato vence dia 17 de setembro, mas que é um contrato de aproximadamente R, 30 e poucos milais ali, mas que nada impediria se precisasse fazer uma negociação, né, para um mês a mais. Aí eu cheguei na Gancev, tá? E aí a Carol me explicou o todo ali da necessidade, do porque que precisava fazer, de que isso já vinha acontecendo. O que eu expliquei para Carol é que qualquer tipo de migração ou enfim manipulação em ambiente produtivo, a gente precisa ter um plano, ter um plano, ter um plano de rollback, entender ali qual é a complexidade, né? O time precisa acompanhar, a gente precisa combinar, cara, é passo a passo, né? e aí vê qual é o melhor eh horário para fazer isso com negócio. Enfim, é um plano de migração ali. E aí a Carol entendeu que realmente a gente tá desde o ano passado isso, mas a gente foi inserido agora. A gente não sabia, o time não tinha contexto disso. E aí eu fui falar com o Léo Cruz e com o Shinon. Aí entrei lá no canal, ti, entrei lá no canal, conversei com o Léo Cruz, com Shinon, expliquei para eles, né, o por que é importante a gente tá junto, que que a virada, a virada é simples, ela é rápida,

  
  

### **00:48:22**

  

**Fabricia Doria:** mas entender todo o contexto, os parceiros que estão envolvidos, né, o que que a gente precisa analisar, fazer o plano efetivamente e rollback e tal, a gente precisa fazer antes, né? E aí o meu pedido, porque eles queriam que fosse essa semana, terça-feira, 10 da manhã, o meu pedido foi, gente, a gente precisa entender o cenário, falar com os parceiros, elaborar um plano e a gente volta com vocês. Mas não dá para fazer assim, porque o risco de pagar um mês a mais e o risco de parar o site, parar o ambiente, cara, é muito alto. Então assim, a gente não vai conduzir assim, sem a gente fazer um plano. E aí eu descobri que não era só o site, que tem México e tem minuto. Então são coisas diferentes, não é um plano para tudo, eu tenho um plano para cada um. Aí alinhei com a Carol, conversei ali e aí quais foram os pontos que me preocuparam ti nesse contexto foi a comunicação, porque faltou contexto, faltou explicar um pouco mais, ficou meio picado, sabe? o time foi inserido ali em cima da hora e a gente acabou, o pessoal não conseguiu entender o que que era. que eu também já dei o feedback pro time de que eles precisam questionar, enfim, mas o fato é que o combinado foi a gente tá fazendo esse estudo tudo parou ali.

  
  

### **00:49:38**

  

**Aurelio Saraiva:** M.

**Thiago Goncalves:** M.

**Fabricia Doria:** É óbvio que isso entrou atravessado. O time vai ajudar, a gente vai apoiar. paramos para olhar para isso, para acompanhar, para fazer o plano. Eh, mas me preocupou a comunicação que teve bastante ruído ali e hã o quão temse um plano já da migração eh construído por parte dos meninos ali, porque eu pedi para eles compartilharem o que eles tinham de material, o plano que eles elaboraram e eles me mandaram um documento de validação de uma etapa. O o o todo ali faltou. Aí ontem eu fui conversar com a Cléo para compartilhar com ela, porque a gente teve um outro problema ali cominon, um outro caso específico. Até o Zanon compartilhou comigo. Eh, e aí a Cléo me comentou que numa reunião ontem de time eles tinham levado que Foundation tava fazendo uma ação, que ia precisar falar com o parceiro e que eu tinha pedido para eu não fazer. E aí ela até comentou: "Pô, mas o tio até perguntou: "Ué, mas Infossec não avaliou o fornecedor, por que que tem que falar com parceiro, né?" Então, de novo, aqui teve um gapzinho de comunicação.

  
  

### **00:50:47**

  

**Fabricia Doria:** Então, super resumido, foi isso que aconteceu. O pedido foi vamos fazer um plano pra gente poder migrar de forma segura. De novo, não é o tempo, né? Não é grau de complexidade, mas é ver tudo que envolve. E aí a gente vai eh fazer um plano para México, um plano para Minuto e um plano pro site. E aí essa semana o pessoal tá falando ali com os parceiros e semana que vem a gente quer conseguir fechar e olhar para isso no contexto do site, tá? Então, migração de CMS, foi isso que aconteceu.

**Thiago Goncalves:** É, eu acho que eu eu concordo que precisa ter um plano mais bem

**Aurelio Saraiva:** อ

**Thiago Goncalves:** estruturado, embora a virada não deva ser algo muito complexo, mas concordo com o ponto. Mas a minha dúvida também é sobre processo, tipo, eu acho que porque a minha dúvida é tudo que for virada de produção, a gente vai ter que envolver foundation. Eh, para mim ficou um pouco confuso de onde dentro do processo a gente deixou de envolver ou como que deveria ser o processo da aquisição de um novo fornecedor para que a gente pegue isso desde o começo, não implementação. Acho que isso para mim ficou um pouco um pouco confuso ali.

  
  

### **00:52:05**

  

**Thiago Goncalves:** Eh, assim, eu concordo 100% que é, pô, é uma mudança, é uma mudança importante. o site pode ficar fora do ar por alguns instantes se tiver algum grande problema, como é que a gente testa e faz pelo menos um teste gradual ali e afins. Eh, e aí eu concordo 100% com esse ponto, mas também como que a gente não deixa para descobrir tudo isso muito em cima da hora, de uma maneira também que o processo faça com que a gente pegue isso o quanto antes, sem que Yeah. que vire um gargalo, né? Eh, porque eu imagino que não vai dar para envolver foundation eh em todo em todos esses cenários,

**Aurelio Saraiva:** Esque

**Fabricia Doria:** Zanão,

**Thiago Goncalves:** né?

**Fabricia Doria:** deixa eu só fazer um comentário com ti,

**Renato Zannon:** Yeah.

**Fabricia Doria:** Ti, bom ponto, tá? Eh, o que que eu conversei com a Núbia? Inclusive, no processo lá onde pedem para cancelar contrato, tem que ter uma etapa só pra gente identificar se tem alguma atuação nossa para poder validar aquilo ali e poder atuar. Hoje a gente não fica sabendo se a área de alguma forma não nos aciona, tá?

  
  

### **00:53:13**

  

**Fabricia Doria:** E eu concordo contigo que a gente tem que dar mais clareza de que momento tem que ser envolvido ou não, entendeu? Porque hoje isso não fica claro, ficou ali eh era desconhecimento, né, do time ali e não sabiam, então acabou não me envolvendo, tá? Então concordo contigo com relação a isso e com relação à validação. Hoje de manhã eu fiz um papo com Alexis, que é o SPEC que tá apoiando ali, eles fizeram uma validação, tô fazendo um teste, né? Inclusive ele retornou, ele vai colocar lá no canal que com certeza a gente teria problema se a gente tivesse migrado, tá? A gente teria tido indisponibilidade ali porque ele tá trabalhando junto com o time para testar,

**Thiago Goncalves:** É,

**Fabricia Doria:** tá?

**Thiago Goncalves:** e tem um ponto também que eu fiquei na dúvida que eu entendi que um dos motivos ali preocupação era em relação ao DNS ali com Cloud Flir e a Finzi, como que isso poderia eh impactar, né? Eh, aí meu único ponto é se a gente conseguiria acelerar essa análise também para pra gente ter um pouco de certeza antes da do prazo final, sabe? Não sei se a gente já conseguiu fechar essas análises e

**Fabricia Doria:** Na realidade,

**Thiago Goncalves:** afum

  
  

### **00:54:22**

  

**Fabricia Doria:** tudo isso aconteceu. Eu fechei com o chinon de a gente fazer análise, né, porque foi na sexta-feira, na sexta-feira eu consegui falar com eles e o time tá trabalhando nisso,

**Thiago Goncalves:** M.

**Fabricia Doria:** táati? Então o pessoal tá fazendo isso, vai fazer isso até o final da semana ali e aí a gente vai puxar vocês para poder dar o parecer e dizer: "Pessoal, tá aqui essa complexidade, é isso que a gente precisa fazer. Então o mais rápido possível o time já tá fazendo, tá? O combinado foi

**Thiago Goncalves:** Beleza.

**Fabricia Doria:** esse.

**Renato Zannon:** Pô, não, acho só comentando rapidinho. Eh, assim, eu eu não sei quanto que esse caso pode servir de exemplo para outros, tá, gente? Porque a gente tá falando de trocar ospedagem do creditas.com. Eh, assim, eu eu não vejo como o time de infraestrutura não seria envolvido nisso. Eh, acho que não. E assim, o time não tinha nem sequer tinha contato do fornecedor. Ninguém de foundation tinha conta da Webflow. Eh, a gente não sabe como a gente escala um problema. Eh, sei lá, se tiver qualquer problema de segurança, a gente precisa saber quem a gente sabe, tem 1000 coisas aí,

  
  

### **00:55:31**

  

**Thiago Goncalves:** M.

**Renato Zannon:** algo que é de muito impacto, que a gente precisava precisava ter ajustado. E aí, não dizendo que é só uma questão deition,

**Aurelio Saraiva:** M.

**Renato Zannon:** acho que eh o time precisa saber notar esses gaps e também questionar. Eh, mas assim, acho que quando o assunto chegou para mim foi do tipo, pô, como é que é para virar esse DNS? E tudo bem, virar aderência rapidinha, é literalmente 5 minutos a gente vira, não é essa questão. Só que o ponto é o risco que a gente tá assumindo como creditas quando a gente eh faz isso sem se preparar antes. E aí do ponto de vista é operacional mesmo, né? Não tô dizendo, ah,

**Thiago Goncalves:** Sim,

**Renato Zannon:** o site tá errado,

**Thiago Goncalves:** sim.

**Renato Zannon:** a cor tá diferente, mas é se esse host é exato.

**Thiago Goncalves:** E um caso de incidente,

**Renato Zannon:** a gente se preparar de ter uma dependência tão grande no terceiro que pouquíssimas pessoas tiveram contato.

**Fabricia Doria:** Inclusive, já te passo, inclusive te me preocupou porque daí eu perguntando da urgência, ah, mas a gente tem que fazer terça, 10 da manhã porque o parceiro tá na Argentina e o parceiro pode esse horário?

  
  

### **00:56:36**

  

**Fabricia Doria:** Não, quem tem que saber o horário é o nosso negócio pra gente organizar da melhor maneira. Então, assim, por isso que eu fiquei preocupada com a forma que vieram as informações,

**Thiago Goncalves:** Ah, isso é coisa de produto.

**Fabricia Doria:** entendeu? Então, e aí de novo vem o desconhecimento,

**Thiago Goncalves:** Sì.

**Fabricia Doria:** tem nosso papel de dar visibilidade, mas é que foi um caso assim onde teve muito gap de comunicação, entendeu?

**Ana Lucia:** Para ser, essa discussão ela começou quando eu ainda estava com aí antes do Thiago assumir, tá? Então, acho que a gente pode tomar a bronca junto, eu e o Thiago aqui. Eh, e acho que essa discussão foi inclusive numa época que a Fá tinha acabado de entrar quando começou as avaliações desses fornecedores. Já faz bastante tempo que começou esse processo de avaliação de fornecedor, etc., é que demorou para sair do papel e o time conseguir começar a atuar. Eh, e aí eu acho que esse ponto que eu te trouxe sobre como é que a gente vai ajustar o processo para garantir, né, que daqui paraa frente a gente sempre vai passar, vai ser um ponto importante, mas eu acho que inclusive essa essa discussão ela começou num momento que realmente a gente ainda tava meio desestruturado e etc. E aí eu assumo junto com o Thi a comida de bola aqui e tal.

  
  

### **00:57:54**

  

**Thiago Goncalves:** É, e eu acho que também é, sendo bem transparente também, é uma frente que tava muito na mão de produto. Então, o produto tava liderando muito esse negócio, sabe? Eh, então às vezes quando tem um fornecedor envolvido que vai executar tudo, às vezes a gente deixa isso muito na mão de produto. Acho que é um ponto pra gente corrigir também, né? várias coisas que às vezes tem ali ah não, um fornecedor vai tocar isso, não só esse de acquisition, mas vários outros que a gente já viu acontecer e sei lá, discussões de monet, por exemplo, na que é uma lá que também ficou completamente tudo fica meio c\*\*\*\*\*. é um negócio que que eu acho que a gente também é um ponto de reflexão aqui para independente de ter um fornecedor que vai executar, a gente precisa tá muito próximo ali também para dominar esse esse negócio, independente de qualquer coisa, né? E esse foi uma frente que foi tocada muito por produto,

**Aurelio Saraiva:** Ora

**Thiago Goncalves:** por boa parte, até chegar numa parte um pouco mais eh sei lá, nos últimos meses ali que de fato a gente entrou um pouco mais forte como acquisition.

**Fabricia Doria:** Pessoal, só para fechar, acho que nada de bronca, muito mais é para dar visibilidade. Tem várias oportunidades de melhoria no processo, tá? Inclusive da gente conseguir dar essa clareza e ficou claro que era desconhecimento, tá? Então, eh, só para formalizar, deixar claro aqui o que que aconteceu, até porque eu sei que você e a Cléo ali não faziam ideia de contexto, mas para reforçar também. Então, de nossa parte tem processo para revisar, né, enfim, dar clareza dessas etapas e a gente também vai contribuir ali, pode deixar que isso o time já tá trabalhando, entendeu? Então nós vamos sair do outro lado, vai ter que fazer o plano de México, o plano da minuto, mas é só porque daí também você sabendo, né, de alguma coisa, vocês também direcionam o time aqui pra gente poder ser inserido no início, tá?

**Thiago Goncalves:** Não, com certeza, com certeza. Pode deixar.

**Fabricia Doria:** Beleza?

**Thiago Goncalves:** Beleza. Valeu,

**Fabricia Doria:** Obrigada,

**Thiago Goncalves:** pessoal.

**Fabricia Doria:** gente.

  
  

### **A transcrição foi encerrada após 01:00:01**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr