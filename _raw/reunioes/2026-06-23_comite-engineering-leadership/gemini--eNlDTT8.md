# ð Observações  

 jun. 23, 2026

## Comitê Engineering Leadership

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com)

Anexos [Comitê Engineering Leadership](https://calendar.google.com/calendar/event?eid=MTRmYzJnMzZwNzV1aWdsdW1pcDNmdXM1aTFfMjAyNjA2MjNUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?usp=drive_web&tab=t.ki343y7rrqx8) [Anotações do Gemini (Espanhol)](https://docs.google.com/document/d/1QjX6cLDItldL0pgn-y3ezr3sWGydGwqNE6rGHLLkXh8/edit?usp=meet_tnfm_email) 

  
  

### Resumo

A reunião abordou o projeto de financiamento, a estabilização de ambientes técnicos e a gestão de vulnerabilidades.  
  
**Alinhamento do projeto MOVA**  
A equipe discutiu o fluxo operacional do programa de financiamento e os desafios do modelo financeiro. O papel da instituição financeira requer esclarecimentos adicionais.  
  
**Estabilização dos ambientes técnicos**  
Foi decidido implementar um plano para estabilizar ambientes de staging via melhorias de infraestrutura e governança. Testes de resiliência focados na arquitetura do orquestrador seguem como prioridade.  
  
**Gestão de segurança cibernética**  
O plano de remediação pós-incidente avança para consolidação. Vulnerabilidades críticas serão priorizadas dentro do planejamento integrado de entregas.

  
  

### Próximas etapas

  - \[Ana Lucia, Gabi\] Esclarecer fluxo BNDS: Definir o fluxo de repasse financeiro do programa do BNDS e analisar o envolvimento da SCD na operacao.
  - \[Eduardo Maçan\] Preparar casos teste: Reunir a lista de cenarios de refluxo mapeados para configurar os testes da nova arquitetura. Apresentar os resultados esperados na reuniao de sexta-feira.
  - \[Ana Lucia\] Proposta ambientes: Desenvolver proposta de dimensionamento e governanca para os ambientes de preview e staging. Investigar solucoes para as limitacoes de autenticacao no ambiente de preview.
  - \[Aurelio Saraiva, Eduardo Maçan\] Padronizar pipelines: Finalizar a definicao da pipeline padrao para todos os projetos. Delegar a execucao e implementacao dessa nova politica para o time de Foundation.
  - \[Fabricia Doria\] Compartilhar plano de ação: Disponibilizar a apresentação com o detalhamento das 58 ações mapeadas e os passos imediatos após o incidente.
  - \[Fabricia Doria\] Agendar pauta de vulnerabilidades: Incluir na agenda da próxima semana a discussão sobre o modelo de responsabilidade e priorização de correções de segurança.
  - \[Fabricia Doria\] Agendar pauta Data Dog: Incluir na agenda da próxima semana a discussão sobre o acesso e o uso da ferramenta Data Dog por equipes de produto e negócios.
  - \[Ricardo Forcano Garcia\] Criar guia de autonomia: Definir quais solicitações de ferramentas e automações competem aos times de produto e quais exigem colaboração da engenharia.
  - \[The group\] Revisar processo de resposta: Analisar a coordenação do incidente recente para identificar aprendizados e otimizar os processos de comunicação interna.

  
  

### Detalhes

  - **Abertura e Testes do Orquestrador**: Eduardo Maçan inicia a reunião mencionando que preparou slides sobre os testes do orquestrador, caso Aurelio Saraiva não pudesse comparecer, e destaca que o foco será no fluxo do produto DAM e nos fluxos de trabalho (workflow), não na simulação ([00:00:00](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.mtz68nhnw7pd)).
  - **Visão Geral do Projeto MOVA**: Eduardo Maçan apresenta o novo programa do BNDES para financiamento de veículos para motoristas de aplicativo. O objetivo é aprender e conectar-se com o programa, alocando inicialmente um desenvolvedor e 50% do tempo de um engenheiro ([00:01:37](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.kvbnozley5iq)).
  - **Fluxo Operacional do MOVA**: O fluxo envolve o motorista provando elegibilidade no portal do governo, recebendo um certificado e buscando um parceiro (Creditas). A empresa realiza avaliações próprias antes de emitir a Cédula de Crédito Bancário. O programa vai até setembro e a equipe busca parceiros para carros novos ([00:03:04](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.e62zeuvkh64l)).
  - **Dúvidas sobre o Modelo Financeiro**: Ana Lucia e Thiago Goncalves questionam se o BNDES financiará diretamente ou se a Creditas atua como originadora. Eles expressam preocupações com o repasse e fluxo de caixa, comparando com desafios enfrentados no produto de crédito consignado ([00:05:51](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.7b09ltmw2f1k)).
  - **Definição do Papel do BNDES**: Aurelio Saraiva e o grupo discutem se o BNDES atua como garantidor ou financiador. Eduardo Maçan observa que as apresentações iniciais sugeriam desembolso direto para o fabricante, mas informações subsequentes indicaram parcerias com a Creditas, exigindo mais esclarecimentos ([00:09:40](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.9pdoi4ug8f6l)).
  - **Governança e Equipe do MOVA**: Eduardo Maçan esclarece a composição da equipe e Ana Lucia solicita alinhamento com Gabi, da área de Banking/SCD, para definir a estrutura de desembolso e financiamento do projeto ([00:12:02](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.3v6tp3mgqerb)).
  - **Arquitetura e Testes de Pressão**: Ricardo Forcano Garcia entra na reunião e enfatiza a necessidade de testar a nova arquitetura para casos de refluxo (mudanças no fluxo do cliente). O objetivo é apresentar os resultados dos testes na Reunião de Gestão (MR) de sexta-feira ([00:13:21](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.7j1chue62zpg)) ([00:19:10](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.j6cqcssfit4x)).
  - **Implementação da Estratégia de Testes**: Eduardo Maçan explica o uso do Temporal IO e do produto DAM para simular cenários sem impactar a produção. A equipe planeja utilizar desenvolvimento orientado a testes para validar o comportamento do orquestrador, evoluindo de cenários esperados para testes de resiliência e casos sintéticos ([00:14:39](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.q2xzvujqkd3)).
  - **Priorização dos Testes**: Aurelio Saraiva sugere focar primeiramente nos casos de refluxo já mapeados e, posteriormente, em cenários aleatórios exploratórios. Ricardo Forcano Garcia concorda, propondo categorizar os testes em Tipo A (frequentes) e Tipo B (aleatórios) para estruturar a apresentação da MR ([00:20:41](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.t800nr6hb7ma)).
  - **Instabilidade nos Ambientes de Staging**: Ana Lucia aponta que a plataforma está instável devido ao alto uso do ambiente de staging por múltiplos times simultaneamente, o que causa sobrescrita de PRs e bloqueia revisões. Ela destaca a falta de uso de ambientes locais ou de visualização (preview) ([00:27:03](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.1afg5d7ossjg)).
  - **Causas da Instabilidade**: Thiago Goncalves e Aurelio Saraiva discutem que, além de questões de custo de infraestrutura, há uma barreira cultural e técnica. Times evitam ambientes de preview devido a dificuldades com autenticação (via Kong) e falta de treinamento em boas práticas de desenvolvimento ([00:31:27](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.xsfwoo60g72i)).
  - **Plano para Estabilização de Ambientes**: Ricardo Forcano Garcia propõe criar uma proposta de melhoria baseada em três pilares: dimensionamento de máquinas, governança/instruções para os times e resolução dos problemas técnicos de autenticação nos ambientes de preview. Ana Lucia ficará responsável por coordenar esta proposta para revisão em três semanas ([00:34:43](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.p35gikfyadqk)).
  - **Dev Experience e Padronização de Pipelines**: Thiago Goncalves sugere que a equipe de Dev Experience reforce as boas práticas de desenvolvimento. Renato Zannon destaca a necessidade de centralizar as pipelines de CI/CD para evitar configurações divergentes entre times. Aurelio Saraiva confirma que ele e Eduardo Maçan já estão trabalhando em uma pipeline padrão ([00:38:19](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.ndio6y3zrpgq)).
  - **Status do Incidente de Segurança**: Fabricia Doria informa que o plano de ação, contendo 58 ações mapeadas em dez domínios (Engenharia, Infosec, Jurídico), está na fase final de consolidação. A empresa também está renovando o seguro cyber ([00:42:00](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.mjgsso4nt5kj)).
  - **Integração com PI Planning**: Ana Lucia alerta para a necessidade de alocar espaço na agenda do PI Planning para tratar vulnerabilidades críticas. Fabricia Doria concorda, ressaltando que as ações imediatas pós-incidente serão integradas ao planejamento, embora o rebalanceamento de prioridades seja necessário ([00:43:27](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.eq8lug6zofxz)) ([00:49:40](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.trjsniciyoib)).
  - **Gestão de Vulnerabilidades**: Renato Zannon explica que a equipe precisa de um processo formal para diferenciar vulnerabilidades críticas de manutenção contínua. Aurelio Saraiva enfatiza a importância de evitar correções ineficazes e priorizar atualizações estruturais, como a do Spring Boot, para eliminar múltiplas vulnerabilidades simultaneamente ([00:46:03](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.m7behug9jpkk)) ([00:50:38](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.n8t1ox3nugn4)).
  - **Planejamento e Governança de Ferramentas**: Ricardo Forcano Garcia programa para a próxima reunião do comitê a definição do backlog de segurança e a governança de ferramentas, após identificar usos indevidos de plataformas como o Datadog. O objetivo é clarificar a autonomia dos times de produto frente ao suporte da engenharia ([00:52:29](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.69ludneencj7)).
  - **Consultoria de Riscos para Cartão de Crédito**: Fabricia Doria comunica que a empresa RLA foi contratada para realizar um assessment de riscos e segurança específico para o produto de cartão de crédito nas próximas três a quatro semanas ([00:58:07](https://docs.google.com/document/d/179EWe3rH9a4t4cxB05AFNZcRPZckXkueKZJ-eNlDTT8/edit?ouid=108913238464406425154#heading=h.5chexpbyoyj5)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=JfYJacZA4-WkVTzwOZsjDxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 23, 2026

## Comitê Engineering Leadership - Transcrição

### 00:00:00

  

**Aurelio Saraiva:** trabalhar o ano,

**Thiago Goncalves:** é esse o negócio que eu não tava entendendo. Aí o Guil falou:

**Fabricia Doria:** Como assim você ganha férias?

**Thiago Goncalves:** "Cara, ele precisa tirar".

**Aurelio Saraiva:** mas

**Thiago Goncalves:** Aí eu tive que fazer um acordo para postergar as férias, tipo, porque nós tava lá meio apertado com os negócios, mas veio do nada o ele mandou uma mensagem pra gente, falou:

**Aurelio Saraiva:** Uhum.

**Thiago Goncalves:** "Ó, tem que sair de férias aí até dia X." Eu

**Aurelio Saraiva:** É,

**Thiago Goncalves:** f

**Aurelio Saraiva:** então eu tô com eu tô com eu tenho eh eu tenho quase 50 dias de

**Eduardo Maçan:** Agora,

**Aurelio Saraiva:** férias.

**Thiago Goncalves:** eu não consigoender o rolê de férias da Espanha.

**Eduardo Maçan:** deixa eu aproveitar.

**Fabricia Doria:** No.

**Thiago Goncalves:** Eu eu eu ainda tenho que parar e estudar isso, que para mim é um negócio meio maluco assim, meio diferente.

**Eduardo Maçan:** Deixa eu aproveitar um pouquinho aqui antes do do Ricardo entrar, Aurélio, eh a gente tinha colocado no na na pauta falar um pouquinho do dos testes do orquestrador. Como eu imaginei que você não não fosse hoje participar, eu fiz asquinho dois slides ali muito em cima.

  
  

### 00:00:47

  

**Eduardo Maçan:** Não sei se você preparou alguma coisa para apresentar.

**Aurelio Saraiva:** Não, não. Inclusive ia dizer que eu não tenho nada disso aí. não consegui focar em nada disso dos testes de orquestrador e nem do da do processo de simulação da da etapa de

**Eduardo Maçan:** Tá, eu puxei com o Marcelinho aqui e coloquei alguns objetivos pra gente fechar essa semana algumas coisas dos testes.

**Aurelio Saraiva:** consideração.

**Eduardo Maçan:** Então, eu vou apresentar a ideia ali do DAM, eh, do produto DAM, etc. aqui.

**Aurelio Saraiva:** Uhum.

**Eduardo Maçan:** Se eu falar alguma grosa, você me você me

**Aurelio Saraiva:** Tá não. Beleza. Isso é esse aí a gente vai testar.

**Eduardo Maçan:** corrige.

**Aurelio Saraiva:** Esse aí a gente vai testar eh workflow, tá? Workflow, refluxo, etapas,

**Eduardo Maçan:** Isso,

**Aurelio Saraiva:** né? Mas eh não tem a ver com simulação, tá? Tem a ver com refluxo, etapas macro, né? do do processo mesmo.

**Eduardo Maçan:** isso, isso, isso. É, é o que eu entendi colocado aqui na,

  
  

### 00:01:37

  

**Thiago Goncalves:** Mas eh,

**Eduardo Maçan:** na, na, na

**Thiago Goncalves:** o Ricardo avisou a gente que ele vai atrasar 10 minutos aí pra gente começar,

**Eduardo Maçan:** pauta.

**Thiago Goncalves:** né?

**Eduardo Maçan:** Bom, uma outra coisa aqui, eh, vamos começar por ess por essa pauta do do projeto MOVA, que a gente não conseguiu falar na semana passada.

**Thiago Goncalves:** Obrigado.

**Eduardo Maçan:** Ah, bom, no, eu acho que eu tenho uma uma apresentação aqui também compartilhada. Deixa eu ver se eu acho eh aqui novo projeto novo Brasil, não tá na reunião só, mas basicamente vamos no Gloggó, basicamente é o seguinte, existe um um novo programa do BNDS para fazer financiamento de carros e de motos para motoristas de aplicativo. Acredita estava olhando para isso há algum tempo e umas duas semanas atrás decidiu entrar eh com a o objetivo principal de aprender, obviamente, de se a a se conectar com com o BNDS através do CPRO, com esses programas. E a gente tá alocando hoje duas pessoas. Inicialmente a gente imaginou que a complexidade demandaria um time de dois deves mais um STF, tempo parcial ali acompanhando. Ah, a gente vai começar um pouquinho mais modesto do que isso.

  
  

### 00:03:04

  

**Eduardo Maçan:** A gente vai começar com um dev alocado e mais 50% do do Vand ali acompanhando, né? E a ideia é o quê? A ideia é a gente começar eh uma mudar o nosso produto ali de parceiros dentro de sítio C. para poder oferecer esse tipo de financiamento, tem uma série de de requisitos novos ali. Um deles é o fato de que os carros têm que ser zero e a gente ainda não tem um produto de carro zero, não tem parceiros de carro zero ainda. Então a gente tá correndo atrás disso. E a ideia é como como é que esse fluxo funcionaria? O motorista de aplicativo, ele entra no GolfBR e me vai lembrar muito consignado, eu acho. Ele entra no GolfBR, eh, comprova a elegibilidade dele pro programa lá dentro do sistema do BNDS. Precisa ter mais de um ano trabalhando com aplicativo, mais do que, não lembro se 100 corridas. tem tem que ter ali uma uma consistência demonstrando que ele é um motorista de aplicativo e que ele, né, eh tá apto a entrar no programa, segundo as regras do programa. Aí lá dentro do CPRO, dentro do BDS, é gerado lá um certificado dizendo que esse cara tá apto.

  
  

### 00:04:22

  

**Eduardo Maçan:** Com esse certificado, ele busca um parceiro, o parceiro simula, né, aqui na na Creditas, a gente aplica as nossas avaliações também, se a gente quer aquele indivíduo como parte do do da nossa base de clientes. Se sim, aí a gente faz a emissão da da CCB e tudo mais, usando alguns algumas particularidades. o número de contrato tem que fazer link com o número eh emitido lá no BNDS, etc, etc. E o, se eu não me engano, o desembolso acontece do BNDS pra gente e daí da gente pro direto pro parceiro, né? E então a gente tá olhando agora que modificações a gente precisa fazer no em alto fim para que a gente tenha esse esse fluxo lá. O programa já começou, então assim, eh eh a partir de sexta-feira, teoricamente o BNDS já tá originando dentro do programa e ele vai até setembro. Então, se a gente quiser se beneficiar dele a toque de caixa, por isso a gente já começou ali uma uma iniciativa, a gente ainda não tem acesso às APIs, ao aos sandboxes da CPRO para fazer isso. Então, a gente começou fazendo a partir de mox da documentação gerados por IA, pra gente poder começar a testar as integrações e avançar um pouquinho nisso enquanto a gente tá ganhando acesso ao ambiente, porque acreditas precisava se credenciar ainda no programa.

  
  

### 00:05:51

  

**Eduardo Maçan:** Então, estamos credenciando, buscando os parceiros para carros novos e começando agora a fazer essa adaptação. Prout

**Ana Lucia:** Uma dúvida do que você falou do fluxo.

**Eduardo Maçan:** diga

**Ana Lucia:** O fluxo vai ser a gente receber o dinheiro e a gente repassar exatamente o dinheiro que a gente recebeu ou vai ser tipo consignado, onde a gente dá o dinheiro pro cliente e a gente espera o repasse para nos pagar.

**Eduardo Maçan:** essa dúvida também. Isso tá, acho que é, a gente tá tá aprendendo aqui sobre o programa, porque isso começou há duas semanas e efetivamente só na semana passada que a gente se estruturou, né? E a o primeiro apresentação que eu vi tinha uma observação de que o BNDS eh passa repassaria o dinheiro diretamente pro pro parceiro, paraa concessionária ou pro ou pro fabricante lá. Ah, eu esqueci de mencionar que a lista de veículos que estão habilitados para isso também é é dada pelo BNDS. Eh, tem só alguns veículos de alguns fabricantes que se habilitam, tal, até R$ 150.000 R$ 1.000 de empréstimo. Então, no primeira apresentação que eu vi, que eu até tava procurando aqui, mas não achei para mostrar para vocês, dizia que esse desembolso seria direto pro pro fabricante ou concessionária.

  
  

### 00:07:16

  

**Eduardo Maçan:** Eh, depois em uma segunda update de apresentações que eu vi,

**Thiago Goncalves:** M.

**Eduardo Maçan:** eh, tava mencionando que parceria através da Creditas. Então eu não tenho certeza do fluxo. Pode ser tanto direto quanto esse mecanismo em que a gente libera e depois e depois pega. Eu

**Ana Lucia:** É porque o BNDS ele vai finan, a minha dúvida é, o BNDS ele vai financiar ou ele

**Eduardo Maçan:** acho.

**Ana Lucia:** vai ser um meio pra enquanto originador de garantir que a gente recebe o dinheiro. No final é assim, a dívida do cliente é com acreditas ou é com BN10 ou

**Eduardo Maçan:** Eu entendi que BNDS,

**Ana Lucia:** financiamento?

**Eduardo Maçan:** mas e eu acho que é um bom ponto pr pra gente esclarecer ali também. E aí, na nas discussões aqui que a gente vai ter que ter com Tervis e etc., a gente vai esclarecer

**Thiago Goncalves:** É, eu acho, eu tenho É um bom ponto mesmo.

**Eduardo Maçan:** isso.

**Thiago Goncalves:** Assim, me parece estranho ser com o BNDS. Me parece que o BNDS seria quase um funding nosso, né? A gente tira do BNS, leva para lá, mas depois a gente tem que pagar o o funding deles.

  
  

### 00:08:21

  

**Eduardo Maçan:** É,

**Ana Lucia:** Eh, eu pergunto isso tudo porque é muito importante a gente tá muito próximo com a

**Eduardo Maçan:** sim.

**Ana Lucia:** estrutura de banking, não é nem servicing, é a parte de banking, eh, pra gente entender o envolve, qual que é o envolvimento da nossa SCD, quem desembolsa e tal, porque Até compartilhando o a experiência de consignado, o maior problema que a gente tem até hoje é repasse, tá? Então o consignado, como é que funciona? É, acreditas, dá um empréstimo pro cliente, só que aí a empresa depois eh desconta e a gente tem que receber esse repasse desse desconto, né? Isso é o que mais dá problema até hoje.

**Eduardo Maçan:** M.

**Ana Lucia:** A gente até hoje não recebe tudo, né? E e se tiver qualquer mecanismo onde o dinheiro não saia daqui, etc., a gente tem que prever alteração no fluxo do banquinho de desembolso, essas coisas.

**Eduardo Maçan:** É um bom ponto,

**Ana Lucia:** Oh.

**Eduardo Maçan:** até porque eu me lembro de ter visto na apresentação também que o desembolso pelo BNDS poderia ser feito até 270 270 dias após a aprovação e assinatura de contrato. Então se a gente amargar 270 dias sem o dinheiro, é problema, né?

  
  

### 00:09:40

  

**Eduardo Maçan:** Então tem tem alguns pontos a se esclarecer a respeito dessa mecanismo todo.

**Ana Lucia:** É,

**Renato Zannon:** É, tem que

**Ana Lucia:** e o cálculo do economics,

**Eduardo Maçan:** M.

**Renato Zannon:** entend,

**Ana Lucia:** porque consignado quase não se pagou pelos econômicos por conta do tempo da carência pra gente começar a receber o dinheiro de volta. M.

**Renato Zannon:** tem que entender se se o BNDS não entra aí mais como um garantidor, na verdade, né, do que porque eu tô até tentando entender o que que Acredita está fazendo nesse meio do tipo, se a Bendest está desembolsando, eh, e imagino que vai ter alguma política ítica de crédito do do BNDS envolvida, né, também que que acredita tá fazendo? Tá sendo só um

**Aurelio Saraiva:** É,

**Renato Zannon:** intermediário?

**Aurelio Saraiva:** então eu eu já participei de uns programas de ser do BNDS, tá? Eh, então, por exemplo, eh existe algumas cooperativas que do Sou do Satarí que eu sou sou sócio, tipo, cooperativa de crédito, tá? E aí, eh, de vez em quando o BNTS ele libera, eh, libera dinheiro para poder aumentar o capital da empresa, tá? Aí vamos supor, eu posso, eu como cliente, tá, do banco, eu posso ir lá e contratar eh R$ 10.000 e eu pego esse dinheiro, né, e não veio paraa minha conta, isso vai para pro capital da empresa, tá?

  
  

### 00:10:53

  

**Aurelio Saraiva:** Só que eu entro como sócio da empresa, tá? Eh, e isso sai sem juros para mim. Eu tenho que pagar, eu ainda tenho que pagar, no caso, pro pra cooperativa que repassa pro BNDS, né? Ou seja, sempre, no caso 10.000, só que eu sou isento de juros. Nesse caso, tá? Então eu não pago juro. Quem tá pagando juro nesse caso é o próprio a cooperativa, tá? Então eu imagino que aqui é o ban, o ban dess ele vai liberar o capital e a gente ganha com juros depois de cobrança, tá? Como acontece na nas cooperativas

**Eduardo Maçan:** É,

**Aurelio Saraiva:** também.

**Eduardo Maçan:** a referência que eu tinha era essa daqui, ó. Eh, BND a prova, recurso vai a concessionária fabricante, não ao cliente. Aí eu não sei se é, eu realmente não sei se vai passar pela, pela gente aqui com que condições, se eles ficam como garantidor ou se ou se o dinheiro vai deles aqui, né? Sei que tem uma série de de coisas como o teto de juros que o que para participar do programa, esses juros são menores se for uma motorista mulher.

  
  

### 00:12:02

  

**Eduardo Maçan:** Eu tenho uma série de coisas aqui. Acho que vai precisar esclarecer. Fundo garantidor, contratação digital online.

**Thiago Goncalves:** Quem que tá tocando junto com você? Mar, é Gabi ou é o de produto,

**Eduardo Maçan:** Produto tá com Lucas.

**Thiago Goncalves:** não sei quem que é o Lucas. Eh, não,

**Eduardo Maçan:** Eh,

**Thiago Goncalves:** eu ia falar que se tivesse no escopo da Gabi, diretora,

**Eduardo Maçan:** não tem aqui.

**Thiago Goncalves:** ela tem bastante contexto de dessa parte de banking, afins, com certeza ela ela Mas sabes aí depois para mais

**Ana Lucia:** É, eu acessei a página oficial,

**Eduardo Maçan:** Sì.

**Ana Lucia:** pelo que eu tô entendendo, o BNDS vai trabalhar como um fundo

**Thiago Goncalves:** facilidade.

**Ana Lucia:** garantidor. E e esse ponto é bem importante assim, depois puxa eu e a Gabi pra gente falar dessa parte da SCD em específico.

**Eduardo Maçan:** Sim. A, desculpa, a Gabi tá, eu falei, Lucas, é a pessoa que tá no no squad que a gente tá montando, tá?

**Thiago Goncalves:** M.

**Eduardo Maçan:** que tava comigo lá em core components, tal, e tá e acho que tá em crédito também, cartão de crédito.

  
  

### 00:13:21

  

**Ricardo Forcano Garcia:** Masuki bastante acima todo o desenvolvimento regulatorio

**Eduardo Maçan:** Eh,

**Ricardo Forcano Garcia:** paraquid convent a regula. Desculp atraso, eu estava conducendo e apenas

**Eduardo Maçan:** eu aproveitei, a gente aproveitou,

**Ricardo Forcano Garcia:** conecto,

**Eduardo Maçan:** já que esse era um tópico que tava na da semana passada que a gente não conseguiu falar e agora a gente pode retomar com com assuntos do dia. Так.

**Ricardo Forcano Garcia:** perfecto. Então, o primeiro asunto era ese ponto da arquitectura das eh de pressure testing da arquitectura, non? as simulações de conversas con clientes que no último inerson e comentamos con serio de facer e inclusive serio compartilo alguna simulação que fez não sei Aurélio Mas como estamos con iso porque sería uno para presentar na MR desta sesta

**Thiago Goncalves:** Eu

**Ricardo Forcano Garcia:** Vocês

**Thiago Goncalves:** caí.

**Aurelio Saraiva:** Да, натаму

**Renato Zannon:** Não, o Marcel tava falando no mudo.

**Thiago Goncalves:** Ah, tá, tá.

**Ricardo Forcano Garcia:** me

**Aurelio Saraiva:** Mor.

**Eduardo Maçan:** Eu não sei,

**Ricardo Forcano Garcia:** escutaram?

**Eduardo Maçan:** eu não sei como é que eu consegui a façanha de,

**Fabricia Doria:** Sì.

  
  

### 00:14:39

  

**Eduardo Maçan:** porque eu não apertei o negócio do microfone aqui. Eh, deixa eu só localizar. Eu fiz uma apresentação de dois slides só para ter os tópicos.

**Ricardo Forcano Garcia:** Vocês

**Eduardo Maçan:** Eh, deixa eu só encontrar onde é que eu deixei aqui. Tá, deixa eu apresentar

**Ricardo Forcano Garcia:** lembran,

**Eduardo Maçan:** rapidinho.

**Ricardo Forcano Garcia:** no que estou falando que no imperson Tivemos a reunião sobre arquitectura, estuvimos falando moito da arquitectura de consideração, que é outro tema para para AMR, eh, mas também este mesmo, non?

**Eduardo Maçan:** Bom, sem sem grandes níveis de detalhe aqui, mais para apoiar o discurso, eu fiz um resumo aqui com com o Claud da que a gente tá falando, né? Como é que a gente vai eh de em termos de tecnologia eh como é que a gente tá viabilizando essa arquitetura de testes? O a gente tem o nosso orquestrador, ele quem fornece essa tecnologia é temporal, né, o temporal IO. E a gente tem o outro item bastante necessário aqui desse dessa estrutura é longation e as interações com long. O modelo que a gente tá desenvolvendo aqui para esse para essa bateria de testes, ele pode rodar diretamente na máquina do desenvolvedor.

  
  

### 00:16:12

  

**Eduardo Maçan:** Então a ideia seria o desenvolvedor sobe uma instância do Tempor Oio com as regras de orquestração instanciadas que a gente vai testar. a a LAN application, a gente já carrega, né, as loans com as fixtures do dos cenários de teste e a gente tá criando um produto DAM que foi necessário pra gente poder fazer essas integrações eh locais e assim e e evitando também que a gente batesse na no ambiente de staging, no ambiente de produção, se for o caso, eh impactando em métricas, em uma série de de coisas, né? compartilhadas. Então a ideia é que a gente desenvolva esse produto DAM, ele vai estar disponível também em produção e stagem, porque isso vai viabilizar a gente de fazer esses testes em produção e até pensar em testes de carga e de resiliência nesses ambientes, além do dos testes locais. E a ideia é que a gente nesses fixtures desses cenários, deixa eu passar para próximo aqui, a gente tem esse produto DAM e eh testes locais e que a gente tenha, primeiro, a gente usar esses fixtures de teste pra gente validar o comportamento em cenários esperados, quando a gente tiver um uma invalidação de um determinada fase do da jornada que a gente precise refazer, fazer um refluxo, etc.

  
  

### 00:17:41

  

**Eduardo Maçan:** Mas também a gente tá falando muito de criar cenários sintéticos, né, pra gente ter testes de resiliência. Como é que o orquestrador vai lidar com um cenário que hipoteticamente nem é possível de acontecer? Mas a gente sabe que são esses esses ocasionalmente acontecem.

**Ricardo Forcano Garcia:** Так.

**Eduardo Maçan:** Então a gente pode também aproveitar um pouco aqui para fazer uma espécie de cause engineering, né? Vamos ver, vamos fazer diferentes cenários hipotéticos com diferentes coisas quebrando e ver como as regras implementadas no orquestrador e o orquestrador reagem com essas eh com esses cenários.

**Ricardo Forcano Garcia:** Sì, masan eh eh está bom para ter essa arquitectura de testes que podemos utilizar para diferentes situações, inclusive escenarios de resilencia, etcétera, etcétera, non? É perfecto. Má o pedido foi máis concreto, no? que foi pressure testing da arquitectura nova de autoequity para escenarios de refluxo que queremos garantir que a arquitectura eh funciona e nesses casos de refluxo de que o cliente avanou todo o proceso da estera e a final do proceso de repente quere mudar una data de do como, etcétera, non? Então o que eu estava visualizando era ter a nivel moito práctico, eh, inclusive no hace falta ter una arquitectura de testes que podemos também usar para outro tipo de situación, etc.

  
  

### 00:19:10

  

**Ricardo Forcano Garcia:** Mas qualquer que sea a forma de fazer pensar 20, 25, 30 testes de casos complexos de refluxo e testaros contra arquitectura nova e ver o resultado que tal vez va ser queemos 30 testes e resulta que 28 deles acontecen perfectamente sem problema de repente temos un do tr que arquitectura no soporta un aprendizado de que algunos casos e non estamos sendo capaces de entregar con nova arquitectura. Eh, ben práctico o que estou falando, non? Esa era a idea,

**Eduardo Maçan:** Sim, mas eh a gente ainda não tem as regras da de todos esses casos eh

**Ricardo Forcano Garcia:** non?

**Eduardo Maçan:** implementadas dentro do orquestrador para fazer esses testes. O que a gente tá fazendo agora é esse esse nem

**Ricardo Forcano Garcia:** As reglas se refere aos casos de teste?

**Eduardo Maçan:** os casos, nem a implementação em si das regras do do tipo, se falha numa documentoscopia, como isso eh como isso se reflete pra gente poder eh testar.

**Ricardo Forcano Garcia:** Mas então, então o que acontece es que a arquitectura nova tal e como existe ho resolver en algunos casos, Porque ainda

**Eduardo Maçan:** a gente ainda a gente ainda não tem como afirmar isso,

**Ricardo Forcano Garcia:** Да.

**Eduardo Maçan:** né? Porque assim, a arquitetura eh a gente entende que ela tem essa flexibilidade.

  
  

### 00:20:41

  

**Eduardo Maçan:** A gente não implementou as regras ainda para pr para Bom, deixa eu deixa eu dar um um rollback aqui e falar de outra maneira. dentro desse framework, uma coisa que a gente tá propondo é vamos implementar esses cenários que a gente quer testar e vamos fazer test driven development usando esse framework para mesmo que a gente não tenha ainda as regras e os fluxos implementados pra gente implementá-los de maneira que eles satisfaçam esses casos de

**Ricardo Forcano Garcia:** Perfecto, perfecto.

**Eduardo Maçan:** teste.

**Ricardo Forcano Garcia:** Eu concordo con iso, mas o punto de partida é, vamos a definir 20 25 30 casos, casos de complexos que precisamos resolver. Vamos a passar por la nueva arquitectura.

**Eduardo Maçan:** Você

**Ricardo Forcano Garcia:** Vamos a ver que acontece que está funcionando como consecuencia de temos que incorporar regras novas para determinadas casuísticas. Está bom? Mas eu trataria de começar con casos de exemplos que queremos resolver.

**Aurelio Saraiva:** Eh, a gente deve começar por esse

**Eduardo Maçan:** ficou mudo agora.

**Aurelio Saraiva:** Perdão, desculpa. Eh, a gente deve começar por esses casos aí, tá, Ricardo? Eh, a gente a gente tem mapeado os principais casos de refluxo hoje da esteira atual, tá?

  
  

### 00:22:02

  

**Aurelio Saraiva:** Do produto atual, que assim, aes casos já existem já e a gente precisa regular resolver eles, então a gente vai pegar eles e colocar dentro do processo eh de configuração ali, né, para fazer os testes, tá? Eh, uma segunda etapa seria a gente fazer um teste muito mais exploratório,

**Ricardo Forcano Garcia:** Ok,

**Aurelio Saraiva:** que é, eu vou colocar processos randômicos, né, de refluxo que a gente nem imagina que existe, tá? Então, acho que a gente dois momentos. Um momento a gente vai pegar os os casos básicos que a gente conhece hoje, que negócio tem mapeado e um segundo momento a gente vai para um cenário que complexo, tá?

**Ricardo Forcano Garcia:** ok. Está bom, está bom. Eu concordo,

**Aurelio Saraiva:** É isso que a gente vai fazer.

**Ricardo Forcano Garcia:** concordo tambén con iso.

**Eduardo Maçan:** Ja.

**Ricardo Forcano Garcia:** O único meu punto é se comenzamos falando de que estamos creando una arquitectura de teste que

**Aurelio Saraiva:** Угу.

**Ricardo Forcano Garcia:** temos que desenvolver para facer non sei que e tal, eu imagino qual vai ser a reacción de serio vamos a facer, non vamos a pensar una arquitectura. Vamos a fazer então meu punto, vamos a fazer testes.

  
  

### 00:23:02

  

**Ricardo Forcano Garcia:** Podemos comentar como Aurelio falou, queremos facer toda esta serie de testes até hoy podemos facer estos primeiros.

**Aurelio Saraiva:** Угуm.

**Ricardo Forcano Garcia:** Eh, esculpen un segundo, eh, un segundo.

**Eduardo Maçan:** É, acho que falta agora a gente pegar a documentação dos casos de refluxo que a gente tem e inverter a discussão aqui, mostrar que a gente tá, tipo, a gente vai fazer a partir desses e essa arquitetura que habilita a gente a fazer esses testes e a exploratória também.

**Aurelio Saraiva:** É, é que eu acho que a gente não precisa citar arquitetura aqui, tá? Na verdade, a gente só precisa configurar workflow no workflow no na na long application ali, né? Com temporal e mandar simular cenários, né?

**Ricardo Forcano Garcia:** Então, eh, podemos facer eh testes testes tipo a os casos de

**Aurelio Saraiva:** Enfim.

**Ricardo Forcano Garcia:** refluxo más habituais, no? Que inclusive si podemos ter alguna indicação de porcentagens de 30% dos refluxos neste caso, 20% refluxos neste caso. Então podemos ter como 4, c testes que cobren un porcent grande y dos refluxos. Eso sería tipo A. Luego testes tipo B, eh testes de refluxos más randomicos, como comentou Aurelio, para explorar situações que inclusive no temos identificadas, non?

  
  

### 00:24:25

  

**Ricardo Forcano Garcia:** Eso sería punto de partida. Então o que eu gustaría idealmente es que na sexta e na MR da sexta poderamos presentar de os testes tipo A, eh correr testes e ver o que acontece. O que acontece está bom, non? Si si podemos resolver, perfecto. Si no podemos resolver aa porque precisamos incorporar reglas que no están todavía desenvolvidas. Aínda desenvolvén está simplemente o que acontece cuando corremos esos testes de refluxo e testes tipo B eh quedan pendentes pela frente porque aínda estamos concentrados en testes tipo A, non? Má é un pouco o que queremos facer, o estatus actual de os testes e os resultados e como consecuencia dos resultados que tarefas ou que todos temos que facer, non? Eso sería un poco objetivo poder contaro en quatro ou cinco slides. Eh, tampoco precisamos eh

**Eduardo Maçan:** Então, perfeito. Eh, vamos ter puxar com com o pessoal lá a lista dos refluxos aqui. A gente colonta essa

**Ricardo Forcano Garcia:** podemos falen aí con o time da podemos tomar o caso de autoequity.

**Eduardo Maçan:** narrativa.

**Ricardo Forcano Garcia:** Eh, eh, bueno, de facto é o que estamos facendo, non? Estamos falando arquitectura autoequity, eh eles deberían ter esos refluxos e eh vamos a tratar de fazer iso.

  
  

### 00:25:53

  

**Eduardo Maçan:** Porque tem dois momentos que o time identificou. Um deles são esses refluxos das gray zones,

**Ricardo Forcano Garcia:** OK.

**Eduardo Maçan:** que é o que a gente tá atacando agora. Os outros refluxos a gente vai atacar na sequência a partir de agora de julho. Então, a gente ainda não vai entrar mais a fundo nesse segundo e tipo de testes ali,

**Ricardo Forcano Garcia:** OK. de novo, o meu punto é comemos listando todos os testes queente quere facer agora em jule en setembro todos no ter visibilidade de todo tipo de testes incluindo esos

**Eduardo Maçan:** Okay.

**Ricardo Forcano Garcia:** testes randicos podemos ter do tr diferentes tipos e logo dentroo o que a gente pudo facer a teoria no tal vez seas tipo un tá bom mas e qual é o resultado diso e como consecuencia diso se temos pendente de facer ser algú tipo de desenvolvimento, non? Isso seria un pouco o proceso. OK. Visto então este tema, eh, vamos a preparar unas slides se querem compartilhar antes da MR e posso dar unaada.

**Eduardo Maçan:** Perfecto. Yeah.

**Ricardo Forcano Garcia:** Seguente punto você queria comentar sobre inestabilidade nos testes

**Ana Lucia:** Eh, é rápido e até pra gente pensar qual que é o a direção,

  
  

### 00:27:03

  

**Ricardo Forcano Garcia:** este

**Ana Lucia:** o caminho. Eu tenho conversado e percebida da lecostimes que tanto a direção que a gente tá indo da plataformização quanto a questão da IA, eh, são duas frentes que tão trazendo à tona alguns gargalos, que às vezes eram gargalos que a gente acabava lidando melhor porque nosso lead time era maior e etc e tal. e que agora tá ficando mais evidente. Um que eu sinto que tá impactando bastante os times é a questão do ambiente de stagem. Tá muito instável, porque na prática o que acontece, os times têm um ambiente local para desenvolver, o ambiente de staging e o ambiente de produção, né? Eh, e nesse momento o que que acontece? Todo mundo, a gente tá indo na plataformização, então todo mundo tá usando os mesmos componentes e também a gente tem um volume de times mexendo nos mesmos componentes, fazendo iners source e tudo mais. Na prática, por um lado, a gente tá ganhando, né, algumas frentes, por outro a gente tá ficando lento em algumas outras. Então, eh, as reviews, por exemplo, de cartão de crédito que a gente tem feito com o time, eh, é muito raro a gente conseguir rodar a review lisa, redonda, sem que no meio da review um sistema pare de funcionar, uma PR seja sobrescrita, alguma coisa aconteça e a gente não consegue terminar a review, né?

  
  

### 00:28:37

  

**Ana Lucia:** E, óbvio, tem outros times, mas de cartão eu tô mais perto, né? até antes do Z voltar de licença, tava mais ali no dia a dia e percebia que essa questão da gente só ter o ambiente de staging tá atrapalhando muito. A gente já teve algumas conversas sobre eh o que seria o mundo ideal, de fato o dev conseguir testar tudo local e não usar o ambiente de staging quando ainda não tem certeza daquele código ou a gente ter um outro ambiente. Mas eu realmente sinto que se a gente não tiver um plano e a gente não avançar sobre isso, os times têm se atrapalhado muito na prática. A gente tá perdendo muito tempo, sabe, no dia a dia.

**Renato Zannon:** Ana Lui, no caso que vocês acompanharam e essas eh instabilidades nos outros sistemas, vocês chegaram a tentar entender porque elas estavam acontecendo? Se era porque o outro time tava testando alguma coisa, se era só porque tava quebrado? Ja.

**Ana Lucia:** Tem de tudo, assim, tem, por exemplo, a gente tá no meio da review, o time tá fazendo um deploy, baixou uma aplicação e vai subir de novo. É, no momento que a gente tá usando aquela aplicação, tem PR que um time tá sobrescrevendo o outro. Então, acabou de subir o outro time também vai lá e sob sobre sobrescreve o PR e a gente acaba assim embananando e tira a versão de alguém que tava rodando e para de funcionar, sabe?

  
  

### 00:30:04

  

**Ana Lucia:** Eu acho que a gente tem um mix de cenários. Eu eu não sei se com as evoluções que a gente tá fazendo, se a gente de fato não deveria ter um outro ambiente mais estável, como se fosse um sandbox pra gente aqui dentro, sabe, ter um ambiente estável para testar ou outra coisa ou se de fato eu eu lembro que o Rafael tinha algumas ideias de como a gente deveria usar melhor o ambiente local, mas o fato é que hoje a gente não tem eh os times, tanto com conhecimento quanto com estabilidade de conectar tudo o local com que eles precisam e acaba usando o ambiente de staging para para todos os testes, praticamente mesmo. Tá.

**Thiago Goncalves:** É, eu só ia complementar que lá na IA Factor a gente teve bastante desses problemas. Acho que a gente até chegou a discutir, né, Zanon e Aurélio também numa trad ali tentar explorar alguns problemas. A gente achou que poderia ser de trazer mais, colocar mais dinheiro, né, eh, colocando mais recurso ali, porque a gente sempre deixa com as máquinas mais baratas possíveis e afins, mas nem sempre era esse esse problema. E acho que também só trazendo um pouco de histórico antigo de quando a gente matou o ambiente de Dev, né, que existia também, a foi uma decisão muito embaseada em custo.

  
  

### 00:31:27

  

**Thiago Goncalves:** Basicamente era um ambiente que ninguém utilizava, eu não lembro exatamente o valor, mas acho que era na casa dos 25.000 por mês que que era gasto, né? Você já não só me conforme se eu tiver falando aqui muito um valor muito distante, eh, que eu acho que 30.000 Eh, não, eu acho que 30.000 foi um sandbox que a gente mandou. Era um valor quase nessa faixa mensal, se era um valor bem alto, se eu não me engano. Tenho quase certeza que era um valor mais alto mensal. Eh, mas salvo engano também ninguém usava o ambiente, né? Todo mundo usava o ambiente de stage já para fazer isso, eh, por n outros motivos. Então, também não sei se isso resolveria o problema agora, né? Mas é um bom ponto. E eu acho que a gente indo para aquela estratégia de inercurar que a gente estava discutindo também como um padrão de desenvolvimento e não como uma exceção, eh, pode ser que a gente tenha mais impacto nesse posso ser um gargal rápido.

**Aurelio Saraiva:** Eh, eu acho que a gente tem alguns problemas aí, tá?

  
  

### 00:32:34

  

**Aurelio Saraiva:** Eh, eu tive algumas conversas com um time de tava na frente de modernização ali, tá? Que a gente também teve eh esse problema bem latente ali, tá? Sobre a escrita de PR, sobre a escrita de ambiente stage, tá? E aí eh o que que eu tenho identificado, tá? Uma parte é limitação de infraestrutura, tá? Tecnicamente a gente tem local para testar, que é o ambiente de preview, tá? do núcleo, daria para testar. Ele tem umas limitações ainda envolvendo autoindicação, né, eh, que a gente precisa usar. Ou seja, a gente tem muita restrição de comunica de autoedicação. Por quê? Porque precisa passar pelo Cong e o ambiente que prev não passa pelo Kong, né? Eh, e aí uma vez que a gente resolve esse problema, a gente conseguiria talvez deixar o ambiente ele esteje mais eh dedicado e estável para testes integrados, tá? Não que ele estaria estável 100%, mas ele estaria mais estável para teste de integração, que a gente poderia comunicar as pessoas para fazer isso, tá? E aí o o que leva as pessoas a deixarem o ambiente de esteja instável, tá?

  
  

### 00:33:40

  

**Aurelio Saraiva:** Eu acho que tem um problema de cultura, cultura e processo dos times, tá? O que que eles fazem, tá? Eh, eu crio um campo novo inverso, certo? Vou pegar um exemplo mesmo simples. Criar um campo novo, eh, nome social. Aí eu sobrecrevo, eu mando esse PR para stage para testar lá no leit se o nome social funciona. Em vez de o time subir o ambiente que ele preview, chamar IPI e verificar se funciona. Seja, ou seja, ele passou por cinco aplicação intermediária para chegar lá na interface para ver se o campo funciona, sabe? E a gente, eu peguei muito desses casos aqui na parte de modernização, né, onde o pessoal tava subindo uma aplicação, sobrescrevendo ambiente de Steage, só para ver se o formulário funcionava. Então assim, eh eu acho que tem muito da cultura, a forma do time trabalhar que a gente precisa lapidar aí, né, eh, pra gente deixar o ambiente mais estável. Aí o pessoal não tá sabendo o fazer teste no ambiente de esteja, tá? E eu acho que a gente precisa

**Ricardo Forcano Garcia:** Porque agora mesmo a gente não está facendo uso ambiente de preview

  
  

### 00:34:43

  

**Aurelio Saraiva:** resolver é muito

**Ricardo Forcano Garcia:** eneral.

**Aurelio Saraiva:** pouco porque a gente tem limitação de autenticação ali, tá? As a as nossas aplicações elas exigem que a gente esteja autenticado. E a autenticação ela hoje ela é propagada eh via Congate, né? E esse ambiente que previam não estão cadastrados no Cong, né? Então não passa pela camada da autenticação, né? E a requisição acaba sendo sendo negada, né, do do ambiente que previou, né? O os alunos tem mais contexto problemas. É um problema antigo já, né? Não sei se os alunos t complementar aí, né? A gente já falou sobre soluções de ambiente algumas vezes, mas a gente não priorizou ainda,

**Ricardo Forcano Garcia:** Sì.

**Aurelio Saraiva:** né?

**Ricardo Forcano Garcia:** Bueno, comente e luego comento

**Ana Lucia:** É, e eu acho que eu não trouxe aqui nem pra gente já sair com uma solução,

**Ricardo Forcano Garcia:** eu.

**Ana Lucia:** mas é mais para sinalizar. Olha, eu acho que a gente precisa se atentar para isso. Eu posso ficar responsável por organizar alguma coisa e dar sequência. Aí eu puxo provavelmente Aurélios a não pra gente deixar

  
  

### 00:35:48

  

**Ricardo Forcano Garcia:** Sì. acia temos eh local ambiente preview ambiente staging ego produz tres eu que deberíamos tratar de crear no conuntamente una proposta primero dimensionamento de máquinas para preview e para sting estan sendo ben usados no porque no sé si o dimensionamento de preview pode ficar pequeño porque como a gente non está facendo uso, tal vez eh posa ser pequeño ou non, non teño n idea pensando no deseño ideal, cal debería ser o dimensionamento de máquinas para preview, qual debería ser dimensionamento de máquinas para este, como compara iso conos custos actuais, etcétera, non é unha liña outra é e gobernanza, non? que é un pouco o que Aurelio falou, que instruções queremos dar aos tripulantes de para que casos vocês deberían usar o ambiente de preview, para que outros casos ya vocês poden accesar o ambiente de sting, non? E e por último, se temos problemas e no uso de ambiente de preview, eh, tratar de buscar as soluas, non? Então combinando esos tres elementos, de dimensionamento de máquinas, gobernanza, dos ambientes e temas que podan estar pendentes de resoluente de preview, eh vamos a traballar una proposta e podemos traer de volta aquí quando esté, no dentro de tres semanas,

**Aurelio Saraiva:** É só só um comentário.

**Ricardo Forcano Garcia:** non?

  
  

### 00:37:21

  

**Aurelio Saraiva:** O nosso ambiente de preview, ele é temporário, tá, Ricardo? Ele ele se remove automaticamente depois de um tempo, tá? Então o costo dele deveria ser baixo.

**Ricardo Forcano Garcia:** Ah, ok, ok, ok.

**Renato Zannon:** É isso que eu i falar. Ele a gente sobe ambiente preview, na verdade, dinamicamente junto com o a infraestrutura de station.

**Ricardo Forcano Garcia:** Perfetto.

**Renato Zannon:** Eh, o ambiente de dev, que é isso que a gente tava mencionando antes que a gente descontinuou, ele era completamente separado. E aí, por mais que ele fosse pouco usado, tem custos fixos só de manter a plataforma no ar. Mesmo que seja chegando zero requisições,

**Ricardo Forcano Garcia:** Hm.

**Renato Zannon:** a gente tem um monte de coisa tem no ar. Aí tem custo. Esse o modelo de preview não tem esse custo fixo,

**Ricardo Forcano Garcia:** Ok,

**Renato Zannon:** mas a gente tem limitações que nem o tava comentando.

**Ricardo Forcano Garcia:** ok. Nalu você pode coordinar un pouco essa proposta.

**Ana Lucia:** Sim. Amen.

**Ricardo Forcano Garcia:** Perfeito.

**Thiago Goncalves:** É, eu só só antes da gente fechar esse assunto, mas bem rápido aqui, eh, trazendo trazendo um ponto que eu não sei como que tá muito essa frente.

  
  

### 00:38:19

  

**Thiago Goncalves:** Eh, tem um ponto super importante que o Aureli comentou, que é treinamento e como utilizar essas coisas com o time no final, né? É, eu acho que faz até bastante tempo que a gente não tem ações mais intencionais nesse sentido, tirando agora a partir de, né, e a fins que a gente tá um pouco mais próximo falando sobre cultura de desenvolvimento, práticas de desenvolvimento e afins, né, dentro de foundation, lá no no passado, a gente tinha o time de Dev Experience, que eu acho que ainda faz parte da do papel ali, né, né, Fá e afins. Não sei se a gente deveria também não não era naquela época não era muito a função deles fazer isso, mas não sei se a gente poderia trazer algo também de de boas práticas de desenvolvimento e afins dentro do time de de Dev Experience e talvez a gente fortalecer um pouco a estratégia desse time afin aí f depois você ver se faz sentido ou não,

**Fabricia Doria:** Boa. Não,

**Thiago Goncalves:** tá?

**Fabricia Doria:** acho que é uma boa ideia, tá? A gente tá fazendo uma frente ali com a guilda de observabilidade também, enfim, para apoiar melhor ali o desenvolvimento dos times.

**Thiago Goncalves:** Ja.

**Fabricia Doria:** A gente pensa nessa frente também, tá?

  
  

### 00:39:29

  

**Fabricia Doria:** M. Yeah.

**Ricardo Forcano Garcia:** Sì, també aproveitem no hall compartil este tipo de boas prácticas no mensal con con esa oportunidad para este tipo de Ano não.

**Renato Zannon:** Eu ia comentar sobre um assunto relacionado que a gente discutiu há um tempo e que a gente pode talvez juntar, que a gente tem pipelines que são muito diferentes entre os projetos, né? Então, hoje, eh, a pipeline do do CICD é a responsabilidade de cada time. A gente não tem uma centralização da pipeline. E aí isso gera um pouco esses problemas que a tava comentando também, que é eh cada time tem meio que toma sua decisão de quando faz deploy com dent staging e tal. E às vezes a gente ter a funcionalidade disponível não quer não quer dizer que ela está sendo usada pelos projetos, porque cada um configura de um jeito. Então, às vezes a gente revisitar isso, pensar numa centralização maior, uma padronização maior das pipelines, ajuda nesse aspecto também, porque aí a galera não precisa ficar repensando e estudando como é que o CLIT funciona, né? M.

**Aurelio Saraiva:** É esse esse a gente tá fazendo, tá Zon? Eh, tá, eu tô eu e o Edu, tá? a gente tá trabalhando aí em criar um pipeline de hubil aí, né, eh, para ser padrão, né, em todos os projetos, né?

  
  

### 00:40:56

  

**Aurelio Saraiva:** Então, aí a gente deve padronizar o workflow, né, o que que acontece quando faz o merge, vai prestejo, não vai, né? Então, tá meio que padronizando esse processo, tá? O Educo tá tocando muito essa frente, tá? A gente pode trazer uma visibilidade desse ponto aí, né? A gente tá tocando com uma série de quest, não era um projeto,

**Renato Zannon:** Boa.

**Aurelio Saraiva:** nada, mas a gente tava já tava organizando esse ponto, tá?

**Renato Zannon:** Cara, às vezes a gente repensa isso e coloca vocês dois como tomadores de decisão,

**Ricardo Forcano Garcia:** Ok,

**Renato Zannon:** mas quem executa é foundation. até para tirar de de vocês isso.

**Aurelio Saraiva:** Então, perfeito. A gente fala depois no outro, então pra gente.

**Ricardo Forcano Garcia:** ok, perfetto. Temos poucos minutos antes de fechar e tres temas. Non se estaba pensando que tal vez f o mellor sería compartilhar con todo o te sobre o incidente

**Fabricia Doria:** S

**Ricardo Forcano Garcia:** de segurança, non? un poco o estatus actual e tal vez os ros dois puntos eh sobre a utilização de data do a consultoría de riscos podemos deixar para inclusive porque o comité da próxima semana é conjuntamente

  
  

### 00:42:00

  

**Fabricia Doria:** Eh,

**Ricardo Forcano Garcia:** con produto. Tal vez esos do puntos podemos ter con eles também,

**Fabricia Doria:** tá, tenho,

**Ricardo Forcano Garcia:** não?

**Fabricia Doria:** eu vou falar um pouquinho aqui do incidente e aí eu só vou puxar o tema ali do data Dog, que eu acho que é só importante pra gente já ir pensando, tá? Com relação ao incidente, eh, a gente tá finalizando o PSMEN essa semana, tá? E eu tô finalizando aqui o Consolidado das Informações, uma apresentação que eu vou compartilhar com vocês, que tá um pouco mais detalhada com relação a o plano de ação, aonde hoje a gente tem 58 ações mapeadas em 10 domínios, envolve engenharia, toda a parte de Infossec, a parte ali de jurídico, legal, tá? e também os próximos passos do que a gente vai fazer de ações até o dia 31 de julho, que é o que a gente identificou de ações mais imediatas, tá? Então eu vou compartilhar a apresentação com vocês, se vocês tiverem qualquer dúvida, avisem. E mais detalhes a gente também vai levar na MR de sexta-feira, tá bom? Então, só para dar uma visão geral aqui, a gente puxou na sexta-feira um papo, o Aurélio participou ali, eh, muito pra gente conseguir ter uma visão consolidada em nesse plano, incluindo as ações que a gente tem na perspectiva de engenharia paraa parte de aplicações, tá?

  
  

### 00:43:27

  

**Fabricia Doria:** Então, é um plano unificado ali, não a gente olhar um plano só com a perspectiva de segurança ou legal, tá bom? Eh, a gente também tá renovando o seguro cyber, tá? Então, eu e a Camila Bianco, a gente tá fazendo toda a avaliação porque ele vence agora em julho. Então, a gente tá fazendo uma avaliação para renovação também do seguro, tá?

**Ana Lucia:** Tem um ponto FAC, eu acho que vai ser bem importante, que a gente tem a PI Plan em quinta e que eu imagino que agora a gente tenha vários apontamentos aí que agora subiram de criticidade pra gente tocar e a gente vai ter que encontrar espaço nos times para poder endereçar, né? Eh, óbvio, sem abrir o que exatamente aconteceu, mas talvez compartilhar um direcionamento com os times de que a gente tomou uma decisão de Q3 em Q4. Eh, a gente pode até usar os nossos oas porque tem coisa de segurança lá para não abrir pros times, para ir de encontro aos nossos objetivos desse ano e etc. A gente precisa de slotes nos times para poder endereçar, né? senão não vai ter como a gente seguir.

**Fabricia Doria:** Isso era um ponto, porque quando a gente definiu os a gente reservou uma fatia de tempo quando a gente falava ali de vulnerabilidades, né?

  
  

### 00:44:43

  

**Fabricia Doria:** Então a gente quer fazer esse link, tá na Lu, mas claro, vai ter coisas ali que talvez a gente tenha que repriorizar, né? Vai ter que combinar para priorizar.

**Thiago Goncalves:** Ô Fá, e uma dúvida, mas a gente já tem assim um pouco da ideia de backlog das áreas ou isso ainda tá sendo construído?

**Fabricia Doria:** a gente tente o que é de Infosc ligam e o que é de engenharia. A gente tem mapeado algumas ações aqui, mas é isso que a gente precisa complementar, tá? A gente tem algumas ações. Eu vou compartilhar no doc aqui com

**Thiago Goncalves:** Não, beleza.

**Fabricia Doria:** vocês.

**Thiago Goncalves:** Mas para saber se a gente já saberia estimar quanto que a gente ia ter de esforço.

**Fabricia Doria:** É, vou vou buscar correr para ver se a gente consegue ter tudo até IPI Planning para conseguir materializar um pouco mais isso, tá? paraa gente já conseguir definir por ali.

**Ricardo Forcano Garcia:** sobre o que Nalu comentou, son segundos. Eh, eu acho que é uma boa oportunidade para fazer una update a todo o te sobre o programa de Infos eneral, não? Eh, porque presentamos a comenzo, incluímos dentro do OAS, mas eh eu ao que dado ningú update a todo o te deería sobre os avanos, eh, as linas de traballo, as mudanças que fizemos ao longo do camino para tratar de ser AI, etcétera.

  
  

### 00:46:03

  

**Ricardo Forcano Garcia:** Então, também vamos aproveitar o incidente para fazer un update geral do programa. dentro de update podemos comentar que hemos repriorizado algunas iniciativas dentro do backlock para responder a este incidente também ao importante o programa conunto

**Renato Zannon:** Boa. Só para comentar um pouco o que o Ti levantou, eh, a gente não tem um backlog fechado ainda, Ti. Eh, mas o que tem o que tem aparecido de crítico barra urgente, a gente tem endereçado. É, então indo direto ali no nos specs, nas pessoas responsáveis pelos times e tal. Então isso tem avançado no que é urgente. O que é menos urgente ainda precisa ser estruturado para um para um backlog mais mais de prazo. Inclusive a gente tem provocado bastante o time ali para ter um processo de correção de vulnerabilidade que a gente consiga acompanhar no médio prazo. Eh, porque a gente ainda tá num estágio um pouco, sabe, resposta imediata e tal, reativa, mas esse gás vai acabar e a gente precisa ter um negócio mais contínuo depois, né? Aí a gente tá acertando ainda qual que vai ser esse processo, eh, a gente tá em teste de ferramenta, enfim, o time tá terminando de fechar isso para dar essa visibilidade, tá? O que é diferente do que a gente já tem lá no creditas.dev, tá?

  
  

### 00:47:25

  

**Renato Zannon:** Lá no creditas.dev tem lá vulnerabilidades conhecidas de bibliotecas, etc., que são coisas eh potenciais problemas detectados automaticamente, mas não necessariamente validados pelo time, tá? Tem uma outra frente aqui que são validados pelo time ou por Iá, que a gente sabe que tão são exposições ou coisas críticas que aí precisam ser corrigidos. Então, acho que tem um lado mais KLO e outro mais correção tempestiva que a gente tem que acertar bem o processo ainda.

**Thiago Goncalves:** É, mas é só uma dúvida, por exemplo, aqui de de processo mesmo, tá? Eh, a gente deveria gastar tempo olhando essas vulnerabilidades que estão no acreditas. deve e corrigi-las ou lá pode ter muito falso negativo que a gente deveria primeiro esperar um filtro de Infossec para depois a gente atuar. Essa essa é uma

**Renato Zannon:** Tá? Eh, o que tem lá já passou por uma e e você ter essa dúvida,

**Thiago Goncalves:** dúvida.

**Renato Zannon:** me dá um spike que talvez a gente tenha que reforçar essa mensagem. Eh, mas o que o que tá lá foi detectado automaticamente validado por uma

**Thiago Goncalves:** Ah.

**Renato Zannon:** AI, por uma AI e da plataforma de de scan que a gente usa, tá?

  
  

### 00:48:40

  

**Renato Zannon:** Que é o sem grap. Então, a princípio, o que tá lá está correto e é reachable, mas não quer dizer que o time de Infosc conseguiu desenvolver um exploit e validou que isso tá público com a internet. Tá? Então são vulnerabilidades em potencial,

**Thiago Goncalves:** Tá,

**Renato Zannon:** aliás, são vulnerabilidades, só que não quer dizer que ela é explorável,

**Thiago Goncalves:** tá, entendi. em termos práticos, então que tá lá de fato é um problema que a gente deveria atacar e e ter um espaço do nosso

**Renato Zannon:** entendeu?

**Thiago Goncalves:** backlog nos próximos quarters para atacar isso de maneira contínua e aí vão ter coisas que vocês vão trazer que vão ser mais críticas e que aí a gente tem que atuar

**Fabricia Doria:** Exato.

**Thiago Goncalves:** com urgência como se fosse um incidente,

**Fabricia Doria:** Esse é o ponto aqui,

**Renato Zannon:** Exato.

**Fabricia Doria:** porque vulnerabilidade,

**Renato Zannon:** Да.

**Thiago Goncalves:** tá beleza?

**Fabricia Doria:** a gente sempre vai ter vulnerabilidade vai fazer parte do nosso dia a dia e a gente vai ter que ter ali um processo, um fluxo para não, né, ficar travando ali de nem tudo é necessário uma determinada aprovação e nem tudo é necessário você replanejar algum alguma atividade.

  
  

### 00:49:40

  

**Fabricia Doria:** Mas o que é mais crítico agora, identificado decorrente a todo esse assessment que a gente tá fazendo aqui,

**Aurelio Saraiva:** Угуm.

**Fabricia Doria:** trabalho pós incidente, esse sim a gente vai ter que combinar, vai ter que endereçar.

**Thiago Goncalves:** Sim.

**Fabricia Doria:** M.

**Thiago Goncalves:** E aí, Aurélio, perdão, só cortar você bem rápido. Assim,

**Ricardo Forcano Garcia:** Так.

**Thiago Goncalves:** uma dúvida aqui bem prática também pro planejamento. Eh, quantos por cento do nosso time a gente vai querer investir eh nisso? Quanto de tempo a gente vai deixar, cara, vai ser 10% do capacite que a gente tem ou não? Eh, quanto quanto de fato a gente vai colocar na prática de esforço dentro dos times para atuar nessa nessas frentes de segurança?

**Fabricia Doria:** a gente tinha alocado 10%, né? A gente já tinha combinado alocado 10% lá na definição dos AAS, tá? Se a gente usou todo esse espaço, eu não sei, mas aí a gente vai ter que combinar ali. Eu não sei te dar todas as respostas agora, tá?

**Thiago Goncalves:** Não, mas eu não sei se eu acho que na verdade a gente discutir isso com o Ricardo e com o Masuk até mesmo, né,

  
  

### 00:50:38

  

**Fabricia Doria:** Sim,

**Thiago Goncalves:** Depois vai

**Fabricia Doria:** sim. Não entendi. Entendi. Eu achei que a pergunta era com relação ao que a gente tinha reservado.

**Thiago Goncalves:** fazer

**Fabricia Doria:** Não, mas entendi. Até porque a gente tem que dizer o que que deixa de ser feito ou o que atrasa. Enfim, a gente tem que combinar.

**Thiago Goncalves:** isso.

**Fabricia Doria:** M.

**Thiago Goncalves:** Exato. Exato. Talvez possa ser a discussão da semana que vem,

**Aurelio Saraiva:** É o que eu é o que eu ia comentar que eu gostaria de estar num planejamento do

**Thiago Goncalves:** não sei.

**Aurelio Saraiva:** o que que a gente vai priorizar aí, tá? Eh, principalmente, por exemplo, quando a gente olha, por exemplo, vulnerabilidade de biblioteca, de steque e tudo mais, eh, eu vejo que existe um processo que a gente prioriza e fica enxugando o gelo, sabe? Por quê? A gente corrige biblioteca, biblioteca,

**Ricardo Forcano Garcia:** Ja.

**Aurelio Saraiva:** quando na verdade a gente só deveria fazer o upgrade do Spring Boot e matar 20.000 vulnerabilidades de uma vez só, sabe?

  
  

### 00:51:24

  

**Aurelio Saraiva:** Então tem tem estratégias e estratégias aí que os times adotam, né, que às vezes estão enxugando o gelo, parece que tá sendo priorizado, mas assim, no final do dia não tá não tá resolvendo nada, tá? Eh, por quê? Porque todo dia surge uma coisa nova. E aí tem um outro ponto que é as vulnerabilidades, que são regras de negócio que não estão mapeadas. Não estão mapeadas, por exemplo, ferramentas automatizadas, mas tão mapead como que Infosc determina. Quando é regra de negócio o fluxo de processo dentro da aplicação, isso é mais crítico porque isso nãoá não vai resolver sozinho. Isso sim a gente tem que priorizar. Isso demanda capacity e muitas vezes demanda spike ou um discovery do time aí para poder entender como resolver, tá? Então eu acho que a gente precisa organizar bem aí pra gente não gastar tempo do time, né, fazendo coisas que no final do dia não vai resolver o ponteiro, tá?

**Ricardo Forcano Garcia:** Si, eu tiña un pouco na mesma liña dúbida de en medida queremos facer o traballo de de estado de vulnerabilidades central. centralizado ou descentralizado, non? Entendo que para quemamos facer ambas cousas, non?

  
  

### 00:52:29

  

**Ricardo Forcano Garcia:** una parte que estentralizado cada team que tomar ownership de vulnerabilidades da sua aplicación e ir traballando un tempo de tempo como falou eto podemos ter algunas vulnerabilidades que sería mellor traballar de forma centralizada desde o te de infoc directamente non eh então não sei eh se podemos pensar un pouco nessa liña no como dividir eh o traballo entre esas dos frentes,

**Fabricia Doria:** Acho que são duas coisas. Uma é a gente se organizar aqui na Zan. Vou puxar aqui pra gente falar sobre PI Planning pra gente conseguir eh ser mais assertivo ali. E a outra é a gente conseguir trazer na semana que vem talvez esse esse tema, Ricardo, pra gente conseguir falar, tá? Так.

**Thiago Goncalves:** Ô F, só uma só só um ponto aqui. Eu não sei se a PI Plan, tipo, a PI Plane já é quinta-feira, sabe? Tipo, não sei se a gente consegue as informações para para lá,

**Ricardo Forcano Garcia:** No, vamos como una semana Que bene temos comité con time de produto,

**Thiago Goncalves:** tal.

**Ricardo Forcano Garcia:** vamos aproveitar esse comité então vamos a traer este tema vale Samsen coordinar para comentar de novo sería bom se antes do comité temos un pouco esa claridade de que parte queremos tomar responsabilidade desde o time de infoscalidor abordar manera e que parte queremos que ser un porcentaje grande vulnerabilidades deber ser responsabilidade de cada te e remarcar con eles iso para que todos os produders entendan que parte de bar do traballo de cada que ser iso, non?

  
  

### 00:54:14

  

**Ricardo Forcano Garcia:** OK. Então, eh, incluy por favor para aenda próxima semana. Ok. E logo outro tema era ese de do uso de datador que que bueno en comentario de Tiago entendo que que as persoas de produtor no deberían estar facendo uso desa ferramenta que é unha ferramenta de enxenería entemos aproveitar na próxima semana para comentar sobre iso e tamén porque eles está tratando de facer uso dessa ferramenta se es que as outras ferramentas non están funcionando ben o calver ben aberta sobre iso,

**Fabricia Doria:** É, e tem inclusive estão pedindo acesso às vezes de admin ou pedindo criação de API KIS.

**Ricardo Forcano Garcia:** Ok.

**Fabricia Doria:** Então assim, tá, a gente começou a pegar alguns casos aqui mais preocupantes, por isso que é importante o Ricardo só rir, né? Mas

**Ricardo Forcano Garcia:** Sì. Vamos

**Renato Zannon:** É,

**Fabricia Doria:** é

**Renato Zannon:** os o caso o caso que apareceu foi um caso de um período de API aqui para fazer uma

**Ricardo Forcano Garcia:** a

**Renato Zannon:** automação e usando o N8N a partir de um trigger do datador.

**Ricardo Forcano Garcia:** ok business.

**Renato Zannon:** Business

**Ricardo Forcano Garcia:** Si, si.

**Fabricia Doria:** só que tem,

**Ricardo Forcano Garcia:** OK.

**Fabricia Doria:** por exemplo, a gente tem exemplos

**Ricardo Forcano Garcia:** E inclusive pode ser que pode ser que eu autorizará iso, eh, porque eu estou recibendo continuamente petis que moitas veces aprobo sen sen ollar, non?

  
  

### 00:55:39

  

**Ricardo Forcano Garcia:** E é o caso,

**Fabricia Doria:** Muito bom.

**Aurelio Saraiva:** Ya, só rejeitar tudo que o Ricardo aprovar,

**Fabricia Doria:** Agora,

**Ricardo Forcano Garcia:** non?

**Aurelio Saraiva:** tá

**Fabricia Doria:** agora a gente sabe da onde é que tá vindo isso,

**Aurelio Saraiva:** gente?

**Fabricia Doria:** pô, Ricardo.

**Thiago Goncalves:** Causa raiz.

**Ricardo Forcano Garcia:** Eu sou o problema.

**Eduardo Maçan:** E em alguns cenários,

**Ricardo Forcano Garcia:** Eu sou o problema.

**Eduardo Maçan:** em alguns cenários até faria sentido, né?

**Thiago Goncalves:** Causa

**Eduardo Maçan:** no cenário de self healing que a gente tá falando de ter o dat dog gerando um trigger para uma automação

**Ricardo Forcano Garcia:** Non, a ver, eu acho que que eu acho que é bom ter esa demanda, que os están querendo facer cousas, eu acho que é bom, non? Mas ao mesmo tempo temos que gobernar, non? Eh, para gobernar temos que educar un pouco de que cosas deberían tener esos teames de BP ou de produto autonomía para facer e que cosas ten que entender que deberían eh traballar conería, non? Então, tal vez iso sería o interessante para próxima semana, non? fa un pouco esa clasifica como persoas de producto de BP de Analytics eh van a ter autonomía para todo este tipo de tarefas no más para estas otras o camino é a través de inenería, no clarificar un poco iso inclusive para mim mesmo para ese tipo de solicitudes pode ser interessante

  
  

### 00:56:55

  

**Fabricia Doria:** Se tiver dúvida, nos pergunta ali, tá? Se você tiver com dúvida de algum acesso, é que eu você deve receber um volume grande também, né? É. Não,

**Ricardo Forcano Garcia:** Sì,

**Fabricia Doria:** então tá

**Ricardo Forcano Garcia:** aproveitem no comité da próxima semana, no? Para esas dois esas dois cosas,

**Fabricia Doria:** bom.

**Ricardo Forcano Garcia:** eh, tema de vulnerabilidades por un lado e este tema de solicitudes e para marcar un pouco o que debería caer de un lado caer de outro, non? E un último tema sobre o incidente, que é una oportunidade tamén para analizar a resposta, non? Eu acho que a resposta em geral foi muito boa. Eh, a a coordinação foi boa entre os diferentes times de legal, de risco, etc. eh tamén con bastante agilidade no fin de semana da noite. Então, eneral, eh, a miña impresión foi moito boa da resposta ao incidente, mas aí con iso é una oportunidade para revisar un pouco con calma o proceso si temos algum aprendizado de algo que poderiamos mellorar desde punto de vista de comunicação e interna

**Fabricia Doria:** Uhum.

**Ricardo Forcano Garcia:** entre escalado, compartilhado de información, sepreas que podemos mellorar,

**Fabricia Doria:** Sim, sim, tem sim,

  
  

### 00:58:07

  

**Ricardo Forcano Garcia:** non?

**Fabricia Doria:** tem sim. Eh, último ponto super rápido, tá? Hoje o André chamou eu e Ana Lu com relação a uma empresa de consultoria que foi contratada, que é a RLA. É uma empresa que vai ficar três, qu semanas aqui na Creditas fazendo um assessment ali no contexto do cartão de crédito, tá? E e esse assessment ali é para identificar possíveis riscos, não só no aspecto de negócio, também eles trouxeram alguns pontos ali de avaliação paraa segurança. Então a gente vai fazer algumas entrevistas, algumas reuniões com eles para identificar e ver se o que eles também estão trazendo faz sentido

**Ricardo Forcano Garcia:** Ok,

**Fabricia Doria:** e ao final eles entregam relatório com recomendações, tá? Então, para compartilhar com vocês aí que vai ter essa atuação no escopo do cartão.

**Ricardo Forcano Garcia:** ok,

**Fabricia Doria:** Beleza?

**Ricardo Forcano Garcia:** perfecto. Então, eh, incluía, fa, por favor, naenda próxima semana os puntos que comentamos eh para garantir que que temos aí.

**Fabricia Doria:** Já incluo agora.

**Ricardo Forcano Garcia:** Perfeito.

**Fabricia Doria:** Obrigado,

**Ana Lucia:** Valeu. Tchau.

**Fabricia Doria:** gente.

**Ana Lucia:** Tchau, gente.

**Fabricia Doria:** Tchau.

**Aurelio Saraiva:** Ciao ciao. M.

  
  

### A transcrição foi encerrada após 00:59:27

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr