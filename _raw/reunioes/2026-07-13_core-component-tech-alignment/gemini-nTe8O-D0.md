# **ð Observações**  

 jul. 13, 2026

## **core-component- tech alignment**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com.br)

Anexos [core-component- tech alignment](https://calendar.google.com/calendar/event?eid=OWNnNWl0ZWIxNG83ZXBsNHRwbnFlamRjdTZfMjAyNjA3MTNUMTIxNTAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?usp=drive_web&tab=t.e3lk8gg7w6v1) 

  
  

### **Resumo**

A reunião abordou melhorias técnicas, estabilidade do backoffice, refinamento de fluxos de dados e alinhamento da plataforma.  
  
**Correções técnicas e estabilidade**  
Implementação de debounce nos botões evita requisições duplicadas. Atualização da biblioteca Creditas Lab estabiliza o backoffice.  
  
**Estratégias de dados Person**  
O grupo decidiu restringir o uso de políticas à tomada de decisão. A edição de dados priorizará serviços automatizados sobre intervenções manuais.  
  
**Migração V2 e riscos**  
Desafios na migração para versão 2 incluem fluxos sem autenticação e sincronização entre plataformas. A trava de contratos operacionais requer clareza na documentação de funcionamento.

  
  

### **Próximas etapas**

  - \[Mateus\] Ajustar cliques: Implementar debounce de 200 milissegundos ou desabilitar botões durante requisições para evitar disparos duplicados.
  - \[Renato\] Atualizar Creditas Lab: Realizar testes em staging e aplicar o bump da versão do Creditas Lab em todos os módulos, incluindo o backoffice.
  - \[Mateus\] Atualizar Axios: Realizar testes e atualizar a biblioteca para a versão 1.18.1, contornando conflitos de segurança anteriores.
  - \[Mateus\] Criar Fachada Edição: Desenvolver um ponto único ou gate no backoffice para gerenciar fluxos de atualização de dados e sincronização obrigatória com a LAP.
  - \[Renan\] Habilitar edição endereços: Permitir a edição manual de rua e bairro na análise de comprovante de residência para lidar com casos de endereços sem CEP específico.
  - \[Renato Filippelli\] Analisar Migração V2: Analisar os casos de uso de migração para a versão 2 e verificar quais blocos impedem essa transição.
  - \[Renan Santos\] Documentar Trava Formalização: Criar um documento no Confluence detalhando a funcionalidade de bloqueio de formalização, incluindo a origem da configuração e o responsável por ela.
  - \[Renan Santos\] Validar Contratos: Listar os contratos que foram assinados e enviar para a equipe de risco validar os pagamentos.
  - \[Renan Santos\] Ajustar Onboarding: Ajustar o status do onboarding de contratos para que ocorra após a assinatura.

  
  

### **Detalhes**

  - **Correção de Bug de Duplo Clique**: Mateus Alcova identificou um bug em que o duplo clique em botões de certos widgets causa o envio de requisições duplicadas e redireciona o usuário para uma tela de erro ([00:04:28](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.jjthmk3eaj8)). Como solução, Aurelio Saraiva sugeriu implementar o uso de "debounce" nos botões principais, com um intervalo de 200 milissegundos para evitar o processamento de cliques repetidos durante o envio da requisição ([00:05:38](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.scekuw1e07lm)).
  - **Políticas e Enriquecimento de Dados**: Aurelio Saraiva enfatizou que o uso de "políticas" deve ser restrito exclusivamente à tomada de decisão e não deve ser utilizado como fonte para enriquecimento de dados, como a consulta de bureaus ou informações de veículos. O grupo concordou que, sempre que necessário enriquecer dados — como preencher informações de um veículo via placa —, deve-se acessar diretamente os serviços ou APIs responsáveis, e não utilizar a política como intermediária ([00:08:28](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.snq5larrqte1)).
  - **Performance e Estabilidade do Backoffice**: Renato Filippelli abordou problemas de instabilidade no backoffice ocorridos na semana retrasada e propôs realizar o "bump" da versão da biblioteca Creditas Lab para tratar erros de conexão. Aurelio Saraiva reforçou que a atualização deve ser aplicada de forma abrangente em todos os módulos, e não apenas no backoffice ([00:11:24](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.1c8lbbemcxow)).
  - **Upgrade do Axios e Rastreabilidade**: Mateus Alcova mencionou que, embora uma tentativa anterior de upgrade do Axios (versão 1.15.0) tenha causado conflitos com o header de segurança, a versão atual 1.18.1 deve ser testada novamente para atualização ([00:12:21](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.xpqfj6yafcnr)). Aurelio Saraiva sugeriu integrar automaticamente informações do Datadog para injetar dados do usuário autenticado diretamente nos spans, o que facilitaria a depuração e auditoria de fluxos, especialmente no backoffice ([00:13:03](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.nf9vna2e9bhw)).
  - **Jornada de Nova Conta (New Account)**: Renato Filippelli informou que a nova esteira de "New Account" está em produção e operante, mesmo para clientes que já possuem conta na Creditas ([00:15:14](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.2mbf3tbx2kae)). Renan Santos observou um comportamento inesperado em casos de CEPs municipais, onde o endereço não é detalhado, mas reforçou que a esteira está processando os casos conforme o esperado, tratando-os como novas propostas ([00:16:47](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.k78oedkgy7hy)).
  - **Desafios na Edição de Dados em Fluxos de Atendimento**: Aurelio Saraiva discutiu a necessidade de cautela ao permitir que dados de clientes sejam editados em fluxos de atendimento, especialmente para evitar a sobrescrita incorreta de dados na V2 de Person ([00:17:40](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.3vn3gup7c4iz)). O grupo convergiu para a estratégia de que o usuário, sempre que possível, deve ser o responsável por atualizar seus próprios dados na ponta, reservando a estratégia de "serviço confiável" para casos de atualização de background ([00:18:44](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.oaple19bvmmb)).
  - **Edição de Endereço em Formalização**: Renan Santos levantou a dificuldade operacional em formalizações onde o endereço fornecido não coincide com o comprovante, citando a falta de uma funcionalidade que busque o CEP e preencha os dados automaticamente ([00:20:53](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.sb7rhhmmipx8)). O grupo discutiu permitir a edição manual com o uso da API de CEP para auxiliar, mas Aurelio Saraiva alertou que a edição manual deve ser evitada sempre que possível para não quebrar fluxos de exceção, sugerindo que o preenchimento via CEP seja a prioridade ([00:22:32](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.2owsytp6ojoi)).
  - **Complexidade no Fluxo de Atualização de Person**: O grupo discutiu a complexidade técnica de atualizar dados de \`Person\` dentro do \`Long Application\` (LAP). Aurelio Saraiva sugeriu a criação de um "gate" ou fachada única no backoffice que abstraia esse workflow, garantindo que o sistema saiba tratar a atualização na versão correta e a sincronização posterior com a LAP ([00:27:53](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.w27ldbpjwkpl)).
  - **Sincronização entre BFF e Plataformas**: Discutiu-se a necessidade de alinhar as bibliotecas entre o Microservice e o Platform, para garantir que ambos possuam as mesmas capacidades de atualização e manipulação de dados. Renato Filippelli destacou que, a médio prazo, o objetivo é consolidar a edição de dados de forma transparente, eliminando distinções complexas de versão de Person após o cliente estar autenticado ([00:32:20](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.wefetse8vl90)).
  - **Migração para V2 e Fluxos sem Autenticação**: Aurelio Saraiva pontuou um desafio para a migração completa para a V2: fluxos B2B e de Auto-fim que operam sem autenticação do usuário. Como a arquitetura V2 atual é amarrada à autenticação do cliente, esses fluxos precisam de uma solução específica, visto que a equipe deseja construir uma plataforma que suporte esses casos com facilidade no futuro ([00:36:09](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.sxjjbuwous2n)).
  - **Trava de Contratos e Análise de Risco**: Renan Santos informou que, por precaução, a equipe de risco implementou uma "trava" em contratos para permitir uma análise manual antes da efetivação do pagamento ([00:40:08](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.l0zf529fyekh)). Houve uma discussão sobre a natureza dessa trava, com dúvidas sobre se é uma funcionalidade padrão ou um paliativo técnico, e o grupo concordou em documentar melhor esse processo para evitar confusões futuras sobre sua origem e funcionamento ([00:40:53](https://docs.google.com/document/d/1ZHIqi4eYwrPal3Mu54kUEURf-E6Ry7CfIr4nTe8O-D0/edit?ouid=108913238464406425154#heading=h.dsido37ya2hj)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Wca98OE0HcX4bSHClLA3DxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 13, 2026

## **core-component- tech alignment - Transcrição**

### **00:03:17**

  

**Mateus Alcova:** E galera, bom

**Aurelio Saraiva:** E aí, gente,

**Mateus Alcova:** dia.

**Aurelio Saraiva:** bom

**Renato Filippelli:** Bom dia.

**Aurelio Saraiva:** dia.

**Renato Filippelli:** Beleza por aí?

**Mateus Alcova:** Beleza. Muito

**Renato Filippelli:** Friozinho.

**Aurelio Saraiva:** Estamos nos opostos aí e eu tô derretendo.

**Mateus Alcova:** frio.

**Renato Filippelli:** Boa. Eu achei que o Marcelinho voltava hoje, mas ele volta amanhã. Eh, bom, só contextualizando, a gente tinha alguns temas que eu fiquei de de trazer uma proposta de solução, mas por conta do feriado e na sexta que eu não trabalhei, não consegui avançar naquele assunto de Persons tal era minha ideia fazer isso hoje. Então, não vou consigo trazer nada aqui sem aquela conversa que a gente já falou na quarta-feira, acho quarta, não lembro. Aí eu queria ver com você, M, você tem algum ponto para trazer, como que algum alguma descoberta aí dessa semana que vale a pena a gente trazer nesse fórum? Você acha que tá

**Mateus Alcova:** Boa.

**Renato Filippelli:** tranquilo?

**Mateus Alcova:** Acho que só uma descoberta rápida, é, é mais um bug mesmo que eu tô corrigindo, que é a questão do duplo clique no botão, né?

  
  

### **00:04:28**

  

**Mateus Alcova:** Eh, a gente não tava em alguns widgets, a gente não tava deixando ele desabilitado e aí tava gerando duas requests e redirecionando o car para tela de erro, sabe? Mas eu já tô já tô com uma PR draft.

**Renato Filippelli:** Travou.

**Mateus Alcova:** deixar o load.

**Aurelio Saraiva:** Oi.

**Renato Filippelli:** Deu uma travadinha,

**Mateus Alcova:** Oi,

**Renato Filippelli:** mas voltou. Voltou. Voltou.

**Mateus Alcova:** voltou aí. Beleza. E aí?

**Aurelio Saraiva:** Não, lá

**Mateus Alcova:** Não, e aí é mais isso mesmo. Eu acho que a minha ideia é talvez quando ele clicar eh persistir

**Aurelio Saraiva:** termina.

**Mateus Alcova:** o desboading até o o gate retornar um callback de on complete, sabe? Eh, para não ter esse risco de ele não clicar duas vezes ali por uma questão de 3G um pouco ruim.

**Aurelio Saraiva:** Falando 3G ruim.

**Renato Filippelli:** Eu ia fazer a mesma pira, mas voltou, mestre. Só deu uma travadinha de um segundo

**Mateus Alcova:** Ô, meu Deus, tá travando muito.

**Renato Filippelli:** agora.

**Mateus Alcova:** Que estranho.

  
  

### **00:05:38**

  

**Mateus Alcova:** Mas é isso.

**Aurelio Saraiva:** Tá,

**Mateus Alcova:** Ei,

**Aurelio Saraiva:** mas mas beleza.

**Mateus Alcova:** caraca.

**Aurelio Saraiva:** Uma coisa que dá para fazer aí, ó, Mat, é usar de bounce nos botões principais, né, de CW, né, tipo e colocar ali 200 msundos. Yeah. de de antes de enviar,

**Renato Filippelli:** Over

**Aurelio Saraiva:** né, fazer a request, tá?

**Mateus Alcova:** Sim.

**Aurelio Saraiva:** É uma forma também de não ter que gerenciar tanto estado do tipo controlar o tempo inteiro,

**Mateus Alcova:** Aham.

**Aurelio Saraiva:** sabe? p\*\*\*, essa pessoa clicou duas vezes,

**Mateus Alcova:** Uhum.

**Aurelio Saraiva:** sabe? Meio complicado, né? Mas se a pessoa clicar várias vezes, ficar clicando ali, né? Tipo, só vai contar a hora que ela parar de de clicar, né? Ou seja, a última. Tá claro?

**Mateus Alcova:** Sim,

**Aurelio Saraiva:** E aí tem que E aí tem o o,

**Renato Filippelli:** Agora foi a Orega.

**Aurelio Saraiva:** né,

  
  

### **00:06:26**

  

**Mateus Alcova:** agora fal.

**Aurelio Saraiva:** o o clique

**Mateus Alcova:** Ih, entendi.

**Aurelio Saraiva:** correto quer trazer

**Mateus Alcova:** Não deu para entender, mas você você travou um pouquinho. Acho que a cal tá estranha aí, cara. É, o Renato tá travando também.

**Aurelio Saraiva:** também,

**Mateus Alcova:** Caraca, velho. Oxe, é o M. Então,

**Renato Filippelli:** É, pode ser o

**Mateus Alcova:** cara, né?

**Renato Filippelli:** Google.

**Aurelio Saraiva:** né?

**Mateus Alcova:** Que doideira.

**Aurelio Saraiva:** Por isso que o Renato tá assim balançando do lado do pant

**Mateus Alcova:** Ah,

**Aurelio Saraiva:** movimento da conexão. Aí você entendeu,

**Mateus Alcova:** eh,

**Aurelio Saraiva:** né,

**Mateus Alcova:** sim, sim, entendi. Perfeito. Eh,

**Aurelio Saraiva:** é,

**Mateus Alcova:** bom exemplo.

**Aurelio Saraiva:** é uma opção também, tá?

**Mateus Alcova:** Eh,

**Aurelio Saraiva:** Às vezes dá para deixar ver como padrão às vezes na nas próprias confiração dos botões

**Mateus Alcova:** aham,

**Aurelio Saraiva:** já.

**Mateus Alcova:** né?

  
  

### **00:07:09**

  

**Mateus Alcova:** Uma boa mesmo,

**Renato Filippelli:** Boa. Eh,

**Mateus Alcova:** eh,

**Renato Filippelli:** tem um ponto também que eu lembrei, desculpa se falar mate caiu, cara. Hoje tá estranho.

**Aurelio Saraiva:** Tá ruim, hein? Espera

**Renato Filippelli:** Acho que ele fechou sem querer na real.

**Aurelio Saraiva:** aí.

**Renato Filippelli:** Espera um pouquinho. Caiu,

**Aurelio Saraiva:** Caiu.

**Renato Filippelli:** mano.

**Aurelio Saraiva:** Deu ruim para ele. Minha internet tá ruim, mas não me derrubou ainda.

**Renato Filippelli:** Boa. Para ir adiantando, você tem algum ponto, que aconteceu semana passada que você queira trazer para pra gente se preocupar ou dar uma olhada, começar a antecipar alguma alguma coisa?

**Aurelio Saraiva:** Cara, nem nem muito nada não. Eh, eu acho que tem esse ponto só de person só, né?

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** E pra gente mapear. Eh, tem uns pontos ali também sobre débito, mas isso tá com Edô resolvendo ali. A gente tá meio que tretando ali junto com o time de motores porque a gente não

  
  

### **00:08:28**

  

**Renato Filippelli:** Так.

**Aurelio Saraiva:** vai a gente não vou usar política. Isso, cara, isso é um ponto bastante importante para ficar no dia a dia, cara. Política é fonte de dados para enriquecer dados aqui, sabe? Tipo, a gente não deve usar políticas, né, para consultar birô, coletar dados e enriquecer nossos dados internos, tá? Então,

**Renato Filippelli:** Tá.

**Aurelio Saraiva:** sempre que aparecer esse tipo de coisa,

**Renato Filippelli:** M.

**Aurelio Saraiva:** cara, eh eh sempre tem que questionar para a primeira primeira resposta é não, tá? E a segunda assim, insistir e aí a gente precisa marcar uma reunião e puxar uma reunião para linha com pode me envolver, tá? Só para você saber,

**Renato Filippelli:** Beleza,

**Aurelio Saraiva:** tá? É é diferente é diferente ele receber um score,

**Renato Filippelli:** mas esquece,

**Aurelio Saraiva:** por exemplo, que é calculado via risco, sabe? Coisas assim,

**Renato Filippelli:** tá?

**Aurelio Saraiva:** tá? Eh, mas não, tipo, vou consultar a política para pegar os os débitos de veiculares,

  
  

### **00:09:29**

  

**Renato Filippelli:** Isso.

**Aurelio Saraiva:** sabe?

**Renato Filippelli:** A ideia é ser a política não devolveu essas informações. É isso.

**Aurelio Saraiva:** Isso política toma decisão,

**Renato Filippelli:** Mas,

**Aurelio Saraiva:** só política não retorna dados.

**Renato Filippelli:** por exemplo, mas a enfocar ali, pelo menos, não é uma política, mas é um driver que vai enriquecer essa informação, talvez.

**Aurelio Saraiva:** Isso eles podem, né, eles podem usar o drive lá dentro da política para enriquecer, para enriquecer para tomar decisão. Não que eu vou utilizar o retorno, eu não vou consultar enfocar, né? Por exemplo, tenho que fazer a compl de da placa do carro, tá? Eu não deveria consultar a crio pela placa do carro para poder fazer autocomplite

**Renato Filippelli:** Mhm.

**Aurelio Saraiva:** das informações do veículo, tá? Entende? Por quê? Porque eu posso bater eh eu posso fazer com que o componente basa diretamente em assets ou desculpa, diretamente a enfocar para pegar os dados, assim como os débitos. Eu vou direto na API pegar os dados. Eu não vou usar o crimediário, né?

  
  

### **00:10:29**

  

**Renato Filippelli:** Não,

**Aurelio Saraiva:** Só esse

**Renato Filippelli:** perfeito. São componentes específicos. O crible é só validação,

**Aurelio Saraiva:** esse

**Renato Filippelli:** mas tem esses drivers que não estão no crio que vão enriquecer essas informações que aí focaram ou AP que você comentou.

**Aurelio Saraiva:** e isso isso são coisas diferentes,

**Renato Filippelli:** São coisas diferentes, né?

**Aurelio Saraiva:** tá? É só para ficar no radar aí,

**Renato Filippelli:** Boa. Fechou.

**Aurelio Saraiva:** tá?

**Renato Filippelli:** E aí, Mat? Desculpa, a gente mudou um pouco de assunto quanto você tava fora. Você tinha mais algum ponto para trazer?

**Mateus Alcova:** Ah, cara, tô tentando lembrar aqui, mas eu acho que não.

**Renato Filippelli:** Eu eu tenho um que a gente teve um problema semana retrasada aí.

**Aurelio Saraiva:** Угуm.

**Renato Filippelli:** Não sei se Aurélio, você teve alguma atualização, lembra do backoffice que começou a a dar 153 crashar o backofice sem produção e a gente ficou de analisar ou entender se era alguma coisa do IA Factor fazendo alguma automação, né? A princípio normalizou, a gente estabilizou os recursos ali, né?

  
  

### **00:11:24**

  

**Renato Filippelli:** Eh, deu uma automatizada eh tunada nos recursos. Eu liberei um ajuste no Creditas Lab, só que eu não apliquei no backoffice para utilizar a versão do Creditas Lab, que era aquela de tratar exatamente esses erros, eh, e não ficar no limbo, né? não se perder a conexão. Aí minha ideia é tentar trazer isso pro backoffice. Aí eu só queria uma opinião de vocês. Vale a pena a gente fazer o bump dessa versão de Créditas Lab Não sei se é possível no módulo específico do backoffice ou pode aplicar em todos.

**Aurelio Saraiva:** Deveria ser em todos,

**Mateus Alcova:** É, deveria ser em todos,

**Aurelio Saraiva:** tá?

**Renato Filippelli:** Tá bom?

**Mateus Alcova:** Renato.

**Renato Filippelli:** Eu vou fazer uns testes em staging e a gente vai conversando assim aqui.

**Aurelio Saraiva:** Tá. É, e até prova ter falado do CR Labi,

**Mateus Alcova:** Boa.

**Aurelio Saraiva:** tá? Acho que tem duas coisas que precisa ser vistas aí. Uma eu não sei se foi resolvida, que é o Axio. A gente conseguiu fazer o upgrade do Axel já.

**Mateus Alcova:** Eh, não, verdade.

  
  

### **00:12:21**

  

**Mateus Alcova:** ainda não conseguiu pras últimas versões por conta que, infelizmente, a versão que eu tentei, que é 1.15.0, ela realmente atrapalhava a nossa solução do security contact, né, como header ali. Então,

**Aurelio Saraiva:** Uhum.

**Mateus Alcova:** só que o Axos agora ele tá na V18, eu acho.

**Aurelio Saraiva:** É,

**Mateus Alcova:** Então, acho que vale.

**Aurelio Saraiva:** alguém já deve ter tido o mesmo problema aparecer e já deve ter resolvido,

**Mateus Alcova:** Eh, exato. Acho que vale a pena a gente voltar nessa trad.

**Aurelio Saraiva:** né?

**Mateus Alcova:** Ó, já tá na 1.18.1.

**Aurelio Saraiva:** Uhum.

**Mateus Alcova:** Acho que já dá pra gente atualizar mesmo.

**Aurelio Saraiva:** Não, legal.

**Mateus Alcova:** Vou vou fazer esse teste.

**Aurelio Saraiva:** Eu acho que vale só ficar ficar no rodado, tá?

**Mateus Alcova:** Hum.

**Aurelio Saraiva:** Só pra gente não esquecer isso de vista, tá? Senão a gente vai ficar preso ali no versão eh com falha de segurança,

**Mateus Alcova:** Sim,

**Aurelio Saraiva:** tá?

**Mateus Alcova:** sim.

**Aurelio Saraiva:** O outro do Criterlab é eu acho que aquela

  
  

### **00:13:03**

  

**Mateus Alcova:** Demais.

**Aurelio Saraiva:** liba tem que, a gente já tem um security contact ali, tá?

**Mateus Alcova:** Uhum.

**Aurelio Saraiva:** Que a gente pega. Eh, eu acho que a gente precisa injetar eh informações do datadog automaticamente,

**Mateus Alcova:** Угу.

**Aurelio Saraiva:** tá? Do usuário tá sendo autenticado, tá? Ah, assim como a gente faz, por exemplo, no alib do Spring do Spring Boot do Cotlin, tá? A última versão, tá? Ela por padrão, ela pega tudo que tá no Security Context, pega as informações de usuário que tá acessando, né, e injeta automaticamente no expanad. Tá? Eh, assim como a gente tava fazendo lá em Preston lá, no Personalon tinha implementação manual, né, que permitia eu fazer isso, né, mas aí eu removi por uma implementação centralizada, né? Eh, só que isso não funciona para para BFF porque tá em node, tá? Então, o ideal é que talvez a gente ajustasse o HTP class ali só para ficar no radar, tá? Não precisa ficar fazer agora não, mas eu acho que é importante pra gente poder eh começar a analisar a rastreabilidade aí,

  
  

### **00:14:10**

  

**Mateus Alcova:** Угуm.

**Aurelio Saraiva:** tá? Eh, quem que acessa, por que que acessa, sabe? Tipo, vai melhorar os debugs aí do customer journey, tá? Seja web ou porque eu sei exatamente quem é o usuário que fez a request, tá? Consigo filtrar,

**Mateus Alcova:** Угу.

**Aurelio Saraiva:** tá? E no caso do backoffice, eh, a gente conseguiria também saber, eh, no trace de uma forma mais fácil, né, cara, quem que fez a request para esses end points aqui, tá? A gente já tem isso aí no log, tem essas informações, tá rastreável, tá no backoffice, né, mas não no backoffice platform. Então,

**Mateus Alcova:** M legal No.

**Aurelio Saraiva:** eh, e é um pouco difícil de cruzar as informações porque a gente tá usando o ID no backof, né? A gente usa o ID do da sessão da sessão do SCO para poder para para frente de auditoria e tudo mais, né? Só que não funciona muito bem pra auditoria do dia a dia de troubute, sabe?

**Mateus Alcova:** Entendi.

**Aurelio Saraiva:** Porque eu lembro que a gente ficou um tempão lá procurando,

  
  

### **00:15:14**

  

**Mateus Alcova:** Um

**Aurelio Saraiva:** p\*\*\*, será que tem algum usuário com alguma automação e a gente não conseguia distinguir?

**Mateus Alcova:** bora. Verdade. Eh, no run aqui no Datadog, eu fiz uma alteração no lado do fronty, que basicamente é uma é um uma propriedade chamada a allow tracing URLs ali, né, onde você especifica o domínio do back end, onde o front vai requisitar. E aí o DataDog consegue fazer uma conexão na request, que é conectar o o run com um APM, sabe? Aí fica legal pelo menos isso. Eh, mas esse ponto é bem importante. Isso mesmo. Ele fazendo essa conexão, eu consigo saber pelo menos o initial user dele eh lá na request da

**Aurelio Saraiva:** Uhum.

**Mateus Alcova:** LAP, né? lá pros nossos nosso serviço.

**Aurelio Saraiva:** Boa. Não,

**Renato Filippelli:** Beleza. Ã, bom, a gente abriu agora a New Account FALSE,

**Aurelio Saraiva:** perfeito.

**Renato Filippelli:** né, na jornada de produção. E o que que isso quer dizer? clientes que eh pessoas que já têm conta na Acreditas, conta no caso em Account ou acho que em Account de fato tão entrando na jornada e e a gente tá acompanhando.

  
  

### **00:16:47**

  

**Renato Filippelli:** Acho que o o Renan e o Vini pegaram um caso que como é um CEP municipal, eu não lembro, tem uma questão de que um C que não tem endereço de fato, né?

**Mateus Alcova:** Isso.

**Renato Filippelli:** Esse cenário deu algum algum comportamento inesperado ali,

**Mateus Alcova:** Yeah.

**Renato Filippelli:** o pessoal ainda tá analisando o que que tá acontecendo, mas no geral eh já estão passando, tá, Orélio? Pessoas com pode ter contas na Credit, pode ter conta na Creditas e eles estão entrando na nova esteira.

**Aurelio Saraiva:** Ah, legal. Muito bom isso. Eh, mas eles estão entrando como uma proposta nova, né? sempre,

**Renato Filippelli:** Isso sim, eles caem na validação se existe alguma proposta e se não tem,

**Aurelio Saraiva:** né?

**Renato Filippelli:** né? Aí fortil entram no fluxo de fortil

**Aurelio Saraiva:** Tá, entendi. E aí a gente tá pegando os dados do o formulário que a pessoa preenche.

**Renato Filippelli:** aí.

**Aurelio Saraiva:** Alimenta person,

**Renato Filippelli:** Isso e criar uma nova versão, né?

**Aurelio Saraiva:** cria uma nova versão. Tá não,

  
  

### **00:17:40**

  

**Renato Filippelli:** na V1 não.

**Aurelio Saraiva:** perfeito. A gente não tá reaproveitando uma nova versão, né?

**Renato Filippelli:** Aí a estratégia da V2 seria reaproveitar V2 nesse cenário,

**Aurelio Saraiva:** Isso.

**Renato Filippelli:** né?

**Aurelio Saraiva:** Com V2 a gente reaproveita V2, tá? Só que aí entra o ponto do eh que a gente precisa pensar que é eu uso a V2, né? Eh, dio que está se a pessoa não tiver autenticada, mas se a pessoa eh se a pessoa se a pessoa não passou pela autenticação ainda, ou seja, porque depois que a pessoa passa pela autenticação, né? Eh, não, desculpa. Antes da pessoa passar pela autenticação, eu não poderia pegar os dados do formulário e subescrever dados da V2, sabe?

**Renato Filippelli:** Perfeito.

**Aurelio Saraiva:** É esse que é o ponto. E aí entra naquilo que eu comentei contigo, né, que para conseguir escrever na V2, eu vou ter que trazer os dados pro BFF e enviar de volta pro

**Renato Filippelli:** Uhum.

**Aurelio Saraiva:** para para Persa,

**Mateus Alcova:** Ah.

**Aurelio Saraiva:** entende?

  
  

### **00:18:44**

  

**Renato Filippelli:** Ou a gente fazer aquela estratégia de um serviço confiável ali, né, de backend.

**Aurelio Saraiva:** ou um serviço ou um serviço confiável, tá? Mas assim, eu nessa estratégia que eu tenho cliente na ponta, tá? Eu deveria eh não usar estratégia de serviço confiável, deveria usar estratégia de cliente sobrecrevendo seus próprios dados, tá? Em que em que momento que eu uso a estratégia do serviço eh de confiança? Cara, quando eu tenho atualização de background, tá? de coisas que deveriam ser background, tá? Por exemplo, Trust, cara, Trust eu poderia fazer uma exceção lá para escrever que é uma uma person verificada, sabe? Eu poderia eh o Alfia,

**Mateus Alcova:** Não.

**Renato Filippelli:** Угу.

**Aurelio Saraiva:** supondo que o Alf escrevesse person, o Alf poderia escrever diretamente personal com os dados, né? Ou rodou uma política, né? E essa política me devolveu um score muito específico ali, que eu precisava salvar isso em perso, talvez, né? como no caso do talvez do PEP e outras coisas assim, né?

**Renato Filippelli:** Вот.

**Aurelio Saraiva:** Tá? Então assim, se eu se eu tenho cliente na ponta me interagindo, tá?

  
  

### **00:19:50**

  

**Aurelio Saraiva:** Eu deveria sempre usar o cliente, tá?

**Renato Filippelli:** Boa. Beleza.

**Renan Santos:** Bom dia,

**Aurelio Saraiva:** E aí, Ren?

**Renato Filippelli:** E Renan. Cara,

**Mateus Alcova:** Пока.

**Renato Filippelli:** acho que a princípio era esses pontos. Aí, aproveitando que a gente tem o tempo, Renan, você quer trazer alguma coisa pra gente discutir aqui? É aberto mesmo, tá? sei se tá rolando algo que que a gente consiga definir da semana passada ali. Muito em cima, né? Mas a gente pode ir conversando.

**Renan Santos:** Acho que nada, nada muito

**Aurelio Saraiva:** É, a gente tá falando aqui, a gente tá meio que falando da dos pontos de alinhamento de tecnologia, né? tipo algumas decisões, coisas assim,

**Renan Santos:** Uhum.

**Aurelio Saraiva:** tipo pontos que estão em aberto que a gente não sabe como resolver ainda.

**Renan Santos:** Eh,

**Aurelio Saraiva:** Ah.

**Renan Santos:** não sei se é alguma coisa mais tecnologia, acho que é mais negócio ali, que tá pegando. Então, tinha a questão lá do do pessoal fazendo, tentando fazer mais coisas do que uma tarefa pede, a estava levantando alguns pontos, né?

  
  

### **00:20:53**

  

**Mateus Alcova:** Isso.

**Renan Santos:** A gente tem um,

**Mateus Alcova:** Iso.

**Renan Santos:** a gente tem um problema de endereço agora. a gente vai ter que permitir de que formalização ali na tarefa de análise de comprovante, residência altere o endereço. Aí tem um cenário em que precisa alterar só a rua, adicionar rua e bairro, que é mais tranquilo, que vem o endereço já certo da pessoa, mas a rua e o bairro vem correto.

**Aurelio Saraiva:** M.

**Renan Santos:** E tem um cenário que eles abriram pra gente ali que o endereço é diferente. A pessoa escreveu um endereço, mandou o comprovante de outro endereço e eles e ela falou, agora falou que normalmente eles atualizam conforme o endereço do documento, mesmo que seja um um endereço que não bate o CEP, por exemplo, ali, eles colocam um CEP novo. Aí eu não sei como que eles fariam, se eles buscam no CEP direto, porque é umação manual, né? Não precisa ter nada automático ali. Mas a gente não tem no hoje o negócio que você bota o CP, ele busca o endereço e preenche os campos, né? Aí ela teria que escrever na mão, poderia ter algum outro problema de cópia ali, teria que entender,

**Renato Filippelli:** É,

**Renan Santos:** acho que esse cenário como fazer

  
  

### **00:21:43**

  

**Aurelio Saraiva:** Угуm.

**Renato Filippelli:** a gente tem o CPA API, uma plataforma interna,

**Renan Santos:** também.

**Renato Filippelli:** né,

**Mateus Alcova:** M.

**Renato Filippelli:** que acaba caindo no nos nos serviços externos que talvez poderia utilizar no backoffice nesse momento.

**Renan Santos:** Digo, digo que eu não tenho pronto, né? Teria que fazer isso aí.

**Renato Filippelli:** Ah,

**Renan Santos:** Tem que buscar o CPI para repren

**Mateus Alcova:** É,

**Renato Filippelli:** sim.

**Mateus Alcova:** é, a gente fez isso lá em Altofim,

**Renan Santos:** automático.

**Mateus Alcova:** na formalização lá no decisão, desculpa, né? Decisão assistida lá, né? Eh, como que chama? Eu esqueço sempre o nome Laurel.

**Renan Santos:** O portal deles lá, né?

**Mateus Alcova:** É o portal.

**Renan Santos:** Não sei lá,

**Mateus Alcova:** Ah,

**Renan Santos:** né?

**Mateus Alcova:** isso,

**Renan Santos:** É,

**Aurelio Saraiva:** M.

**Mateus Alcova:** eh,

**Renan Santos:** se tiver, se for algo que dá para reaproveitar lá,

**Mateus Alcova:** Ja.

**Renan Santos:** porque as as regras mudam, né? Porque a em a princípio, eh, a pessoa colocando CEP, ele preenche praticamente todos os campos.

  
  

### **00:22:32**

  

**Renan Santos:** Queria só um número e complemento para preencher na mão, que daí a pessoa pega do endereço, né? Eu acho menos mal se ela não tiver que fazer nada manual ali,

**Mateus Alcova:** Aha.

**Renan Santos:** digitar o endereço manualmente.

**Aurelio Saraiva:** É,

**Renan Santos:** Eu só achei eu só achei estranho fluxo.

**Aurelio Saraiva:** o ideal é fazer via, é, o ideal é fazer via CP, tá? Que isso pode dar problema lá em Fund, tá, Ren? Porque assim, se o time de formalização errar algum nome de uma cidade, o nome do endereço, colocar algum caracter especial, alguma coisa assim, tá? Eh, isso quebra o processo de exceção, tá? Então, o o ideal é que a gente não permitisse a pessoa editar os dados de endereços ali, tá? Claro, a gente pode a gente

**Renan Santos:** Mas mas nesse eh nesse cenário que que é só rua e bairro.

**Aurelio Saraiva:** Oi.

**Renan Santos:** Não tem o que fazer, cara. Eles tem que colocar porque o próprio PIDEP não

**Aurelio Saraiva:** Não, beleza. Não, mas o ponto é assim,

**Renan Santos:** retorna.

**Aurelio Saraiva:** primeira opção, a pessoa devia usar o CP, tá, para preencher o resto e depois ela corrige o que precisar ali, tá?

  
  

### **00:23:29**

  

**Aurelio Saraiva:** Eh, e tudo mais, né?

**Renan Santos:** Boa. Mas vai ter que deixar CP editável.

**Aurelio Saraiva:** Porque

**Renan Santos:** É, é uma regra meio chata. Ela rua quando não tiver, né?

**Aurelio Saraiva:** é,

**Renan Santos:** Quando tiver em branco ou quando a peito sa

**Aurelio Saraiva:** mas eu acho que a regra é a seguinte, se o CEP não existir, nem habilita o restante dos

**Renan Santos:** não é? Não é,

**Aurelio Saraiva:** campos.

**Renan Santos:** não é caso CP que não existe, é o caso de CEP de cidade pequena, né? ele não traz rua e e bairro normalmente.

**Aurelio Saraiva:** Uhum.

**Renan Santos:** são às vezes é um serve pra cidade toda, é muito comum e todo caso que cair pra formalização vai ser desse praticamente,

**Aurelio Saraiva:** Sim, sim.

**Renan Santos:** porque a maioria dos casos que não passa na flex residência lá é de sem número, certo?

**Aurelio Saraiva:** Sim.

**Mateus Alcova:** Mas talvez o ponto principal é tipo ele tá ali na decisão assistida no compromesso de residência e tem a a TEB resumo, né? Essa TB resumo ela usada orelha importada de todos ali do do pacote de application lá que foi que foi criado, né?

  
  

### **00:24:20**

  

**Mateus Alcova:** Eh, e aí é desabilitado pra edição, né? Mas a gente não tem um recurso que ainda é possível eh tipo abrir paraa edição e clicar em salvar,

**Renato Filippelli:** Eu

**Mateus Alcova:** sabe?

**Renan Santos:** Mas é fácil fazer.

**Aurelio Saraiva:** É, mas é, é,

**Mateus Alcova:** A gente não tem Ah,

**Aurelio Saraiva:** mas foi porque é foi uma decisão inicial ali deixar a si mesmo, né? Mas não é que não é que não é para ter,

**Mateus Alcova:** tá,

**Aurelio Saraiva:** tá? É para ter, mas se não foi feito.

**Mateus Alcova:** tá, tá, fechou.

**Renato Filippelli:** tava conversando com a Érica e a gente teve uns papos disso, né? Edição de dados ali, né? O operações assistidas. Eu conversei com ela e aquela estratégia que a gente tava conversando, Aurélio, de ter uma aba específica, por exemplo, de endereço que puxa do componente principal de Person e só demonstra nessas operações assistidas. Então eles alterariam num numa tabzinha específica de endereços. E ela tava desenhando a experiência nesse cenário, mas não sei se ela conseguiu finalizar antes das férias

**Aurelio Saraiva:** Tá.

  
  

### **00:25:13**

  

**Aurelio Saraiva:** Ah, aí onde vai ficar, acho que ela pode decidir aí, né?

**Renato Filippelli:** dela.

**Aurelio Saraiva:** Mas tanto

**Renan Santos:** Mas acho que num primeiro, num primeiro momento, cara, a gente pode só habilitar,

**Aurelio Saraiva:** faz.

**Renan Santos:** preencher na mão endereço e bairro, que é uma que é o que vai pegar mais casos e deixa em aberto essa questão do CP pra gente fazer algo mais completo.

**Renato Filippelli:** É, a gente só tem um problema hoje, person. Se a gente editar hoje dados na operações assistidas, a gente tem que fazer aquele processo de atualizar a person da low application. Então, no BFF backend, a gente precisa tratar esses dados atualizados eh duas, três vezes, entendeu?

**Aurelio Saraiva:** Eh, non só isso não, mas o processo é é diferente, né? Tipo, os dados que eu tô mostrando no componente ali na interface, né? Deveria ser da personada da longation, ou seja, eu tenho que trazer ali. Aí, se eu edito os dados, eu tenho que editar a partir daquela versão que tá sendo vinculada a longo, que depois eu tenho que atualizar a L application.

**Renan Santos:** É aquele esquema de eu não posso simplesmente bater na person atualização. Tem que fazer o esquema

  
  

### **00:26:27**

  

**Aurelio Saraiva:** É, po poder pode, né?

**Renan Santos:** de Então,

**Aurelio Saraiva:** Mas na dentro do fluxo correto, né? Tem um fluxo,

**Renan Santos:** mas eh o que você tá me falando não é pela person,

**Aurelio Saraiva:** né?

**Renan Santos:** então direto eu tenho que a gente não tem um recurso na lap para aparear

**Aurelio Saraiva:** Isso você não, você edita, você edita diretamente na inverso,

**Renan Santos:** person,

**Aurelio Saraiva:** tá?

**Renan Santos:** tá?

**Aurelio Saraiva:** Sempre,

**Renan Santos:** Aí eu vou gerar uma versão

**Aurelio Saraiva:** tá? Sim.

**Renan Santos:** nova,

**Aurelio Saraiva:** O ponto é que eh é a versão de referência que você vai editar. Você não vai editar a última versão.

**Renan Santos:** mas isso é um negócio que eu consigo fazer lá no na hora de fazer o M. no edit ali, eu posso falar qual que a versão que eu quero usar de base.

**Aurelio Saraiva:** poderia, tá? É assim, dá para fazer. Eu não eh é um ponto só que tem que isso,

**Renan Santos:** Não é assim

**Aurelio Saraiva:** tem que pensar nessa nessa estrutura como no momento que for fazer,

**Renan Santos:** hoje.

  
  

### **00:27:08**

  

**Aurelio Saraiva:** sabe? Não é não é um crude simples, tá? Eu acho que é só para pensar no workflow, tá? Porque eu tenho que pegar, eu tenho que descobrir qual que é a versão da LAP, mostrar os dados da versão da Lap.

**Renato Filippelli:** é versão de person,

**Aurelio Saraiva:** A pessoa edita isso,

**Renan Santos:** Ô,

**Renato Filippelli:** né? Não,

**Aurelio Saraiva:** a versão, a versão de peça,

**Renan Santos:** tá.

**Renato Filippelli:** verdade.

**Aurelio Saraiva:** né?

**Renan Santos:** O Renato fez,

**Aurelio Saraiva:** Aí eu vou editar os dados.

**Renan Santos:** o Renato fez algo para isso lá, para TP lá, não fez, Renato?

**Aurelio Saraiva:** Hã?

**Renato Filippelli:** É isso.

**Renan Santos:** Dá, mas dá,

**Renato Filippelli:** É mais ou menos essa pegada

**Renan Santos:** mas o que você fez lá, você ficou, ficou no low ali no entendi.

**Renato Filippelli:** que ele pega a versão de person, ele recebe uma informação, ele pega todas as informações daquela versão de person da LAP, coloca o que mudou, criou uma nova versão de persona, a LAP com essa versão de person.

**Aurelio Saraiva:** Uhum. É o que tá para fazer, tá ali no backofice, tá?

  
  

### **00:27:53**

  

**Aurelio Saraiva:** Ô, Mate Renato, eh, criar ali na um application, tipo um facade, tipo, algum gate da vida, tá? que já receba todo esse workflow aí interno, tá? Ele chama, ele já sabe fazer update, ele sabe para onde que ele tem que mandar os dados, ele sabe também como ele atualiza a LAP depois que ele faz o processo, tá? Então poderia ter uma um gate ali, né? Um client eh eh que abstraísse essa complexidade também aí, tá?

**Mateus Alcova:** Tô anotando aqui.

**Aurelio Saraiva:** Porque porque a gente vai precisar de editar dados várias vezes, tá? Aí na no application, enquanto a gente não resolver o problema de perso ainda, né, a gente vai ter esse problema, tá? Eu vou digitar o nome da pessoa, vou dar esse problema, vou digitar endereço da pessoa, dá esse problema, qualquer coisa vai dar esse problema. Então é melhor que a gente cria um ponto único de edição de dados, mesmo que a interface não seja ainda, sabe? Mas pelo menos a parte do BFF ali do do backofice, você já saiba lidar com essa esse workflow aí, tá?

**Renato Filippelli:** Boa. Você diz no backoffice ou na lap de

  
  

### **00:29:02**

  

**Aurelio Saraiva:** no backofice,

**Renato Filippelli:** fato?

**Aurelio Saraiva:** na no platformofice platform,

**Mateus Alcova:** Sì.

**Aurelio Saraiva:** tá? Porque aquele negócio na lap a gente não sabe como resolver ainda, né? Mas aí a gente deixa o processo do BFF, por exemplo, sabendo, olha, eu atualizei o person e eu sei exatamente onde que eu tenho atualizar na na na Long Application também.

**Renato Filippelli:** Boa, cara. Tem o fluxo certinho. É meio complicado da gente falar, tá, Mate Renan, mas é assim, é, bate lá, vem cá, sai daqui, vai para lá, chega num num cenário.

**Mateus Alcova:** Sim,

**Renato Filippelli:** Ele só é meio complexo mesmo,

**Renan Santos:** Mas

**Mateus Alcova:** deu para deu para entender.

**Renato Filippelli:** mas ele ele tem um direcional.

**Renan Santos:** Mas por por que que a gente não faz na lap,

**Aurelio Saraiva:** É de

**Renan Santos:** Aurélio? O que que a gente não sabe você falou que a gente não sabe como resolverá ainda,

**Aurelio Saraiva:** lá

**Renan Santos:** mas o que que falta ali? Tipo, porque a LAP poderia ter um recurso de atualizar a person da Lap ou é muita amarração entre plataforma?

  
  

### **00:29:50**

  

**Aurelio Saraiva:** é que eu acho que é muita amarração. Eu acho que a gente estaria usando a Láp como um prox para person. E é isso que tá me preocupando, sabe? Não, eu não vejo assim, pode ser que a gente chega a conclusão que a gente tem que chegar nesse cenário, tá?

**Renan Santos:** Boa. Porque porqueá lá

**Aurelio Saraiva:** Mas eh não me parece ser o cenário,

**Renan Santos:** na

**Aurelio Saraiva:** esse cenário é o mais fácil que tem e não me parece ser o cenário que correto,

**Renan Santos:** Eh, eu tava pensando porque depois a gente vai ter,

**Aurelio Saraiva:** né?

**Renan Santos:** a gente já tem um cenário já na pro cliente lá, né, que é o que o Renato já fez, que tem que fazer esse recurso. A gente vai fazer na back office também. Daqui a pouco a gente vai ter edição de dados pro cliente lá na na tela.

**Aurelio Saraiva:** Угу.

**Renan Santos:** Eu vou ter o mesmo problema. Eu vou ter que fazer uma atualização na person eventualmente. Eh, talvez vai rolar para asset também. Não sei se a gente vai vai permitir trocar placa depois e tal, porque eu vou ter esse mesmo problema de eu tenho que fazer num e amarrar com a lap depois que fizer.

  
  

### **00:30:38**

  

**Renan Santos:** E a gente vai ficar replicando talvez em lugares diferentes ali. Eh, agora pensando é que a gente não faz todo update, né, pelo platform lá, né?

**Aurelio Saraiva:** Угу.

**Renan Santos:** Eh, mas se a gente fizesse tudo via plataforma Graphic, o Platforma Graphel poderia ter um recurso desse, uma uma mutation dele lá, tá, para fazer, porque o backoffice usa e o front usa hoje. Eu só não sei se a gente faz todo update, é isso que eu tô na dúvida. Todo update de dados também a gente tá fazendo pelo

**Mateus Alcova:** Sim, cara.

**Renan Santos:** platform.

**Mateus Alcova:** Sim, a maioria tem de ser para lá, sim, cara. Eh, a gente tá tentando ao máximo,

**Renan Santos:** É que a gente faz pouco,

**Mateus Alcova:** a gente criou umas mutations lá dentro, sabe? Então acho que é só que na

**Renan Santos:** a gente tem dados adicionais e PX só, né, que atualiza dados hoje, né?

**Mateus Alcova:** época, infelizmente, esse esses widgets eu acho que foi feito via rash mesmo, eh,

**Renan Santos:** Tá.

**Mateus Alcova:** pelo fato de não ter tanto conhecimento

**Renan Santos:** Não, mas não pode, né? Porque porque se a gente tá fazendo V rest já poderia.

  
  

### **00:31:25**

  

**Mateus Alcova:** ali.

**Renan Santos:** Ah, não tem problema porque teoricamente tá na sequência, né? Hoje lá o fato de eu colocar o dados adicionais ali,

**Mateus Alcova:** Uhum.

**Renan Santos:** ele vai pegar a última person hoje. Se ele for atualizar direto em person, não tem problema porque hoje é difícil de de acontecer de ter alguma interferência na person de outra fonte, né? Eh, e do, no caso do Pix, se eu não me engano, o Aurélio faz um esquema diferente lá que ele explicou uma vez lá pela lap e tal. Não, não é direto em person que a gente grava Pix. Eh, mas daqui a pouco, inclusive,

**Aurelio Saraiva:** Não,

**Renan Santos:** a gente tem uma tese já para colocar dois.

**Aurelio Saraiva:** o o o isso. O Pix é salvo direto, é direto na lápis, tá?

**Renan Santos:** Boa. Então é só dados adicionais e novos campos que a gente vai ter que incluir, que inclusive tá escrevendo a história agora aqui.

**Renato Filippelli:** B Eh, comentando ali do back end,

**Renan Santos:** Escrever.

**Renato Filippelli:** Renan, eh, a gente tem no Microservice um um serviço que faz isso que você tá comentando para pra gente colocar na lap, sabe, de encapsular a versão e fazer atualização.

  
  

### **00:32:20**

  

**Renato Filippelli:** O Microservverice você já faz isso. Acho que o ponto agora é a gente só replicar pro, como era ali o comentou BFF front, para as duas camadas conseguirem fazer essa transição de dados. E a gente tá discutindo de talvez utilizar a Person V2 eh, no fluxo completo aqui. Então, eh essas soluções que a gente tá comentando de ter esses recursos é curto prazo, mas a médio longo a gente de fato usar a person V2 e ter a edição de dados transparente ali quando o cliente tá na jornada, sabe? não ter mais essa distinção de de versão de perso quando o cliente já tá autenticado. Esse é o principal ponto. Se ele já está autenticado, ele poderia alterar os dados dele na V2.

**Renan Santos:** É,

**Renato Filippelli:** Mas a gente vai discutindo

**Renan Santos:** mas eu não entendi como que é, eu não entendi como que resolve o problema de sincronização da lápida,

**Renato Filippelli:** a

**Renan Santos:** né? Mas o, enfim, acho que é coisa pra gente ver mesmo. Só fiquei na dúvida do Microservice, ele já faz, mas o BFF não passa, né? O BFF do front microservice, né? Ele vai pelo platform direto pro paraa PI.

  
  

### **00:33:17**

  

**Aurelio Saraiva:** Ja.

**Renato Filippelli:** não

**Renan Santos:** Teria que ser um esquema, talvez do Platform passar pelo pelo Microservice antes

**Mateus Alcova:** Зато

**Renato Filippelli:** é que é biblioteca diferente.

**Renan Santos:** do

**Renato Filippelli:** Acho que tem que ter a mesma funcionalidade no Creditas Lab, por exemplo.

**Renan Santos:** Entendi. Uma é

**Renato Filippelli:** Vamos ter duas

**Aurelio Saraiva:** É,

**Renan Santos:** bom,

**Aurelio Saraiva:** é que é que biblioteca, né? É tipo Microservice é uma biblioteca para 4,

**Renato Filippelli:** luga.

**Aurelio Saraiva:** né?

**Renan Santos:** entendi.

**Aurelio Saraiva:** Uma lib,

**Renan Santos:** replicaria,

**Aurelio Saraiva:** né?

**Renan Santos:** tipo, o que a gente coloca no microservice e teria também no platform.

**Aurelio Saraiva:** Isso seria que eles são equivalente quase, né? Só que para tecnologia é diferente.

**Renan Santos:** Ba, beleza. Eh, acho que é um é um problema para logo, tá? A gente tem agora uma tesque dados adicionais, que vai ser o mesmo critério ali do patrimônio que a gente já sobe. Acho que não tem problema porque só vai ter edição do do cliente, cliente acabou de fazer e tal, não tem tanto problema.

  
  

### **00:34:10**

  

**Renan Santos:** Eh, talvez tenha problema com return e mas enfim, não consigo enxergar nada agora aqui. Aí quando tiver edição de dados de fato, de vários dados do cliente que eles querem trazer essa edição para cliente fazer. E aí eu tô falando de dados de purificamente, tá? Porque vai ter edição de oferta que não conta aqui. Mas quando tiver edição de puro, tanto backofice quanto front, aí a preocupação muda, porque aí eu posso ter alguém alterando no backofice uma informação que o cliente pode alterar em tela também. Aí eu tenho que eh pensar bem em questão de versões assim, né? Até pro front saber, né? Isso já foi alterado. Alterado difícil foi preenchido um campo, por exemplo, eu sei, eu tenho que mostrar no front o campo que foi preenchido, começar a ter essa sincronização entre os dois também, né? Não sei o quão livre vai ser pro cliente editar os dados, né? A gente não tem muito layout ainda do que que vai ser essa experiência, mas aí a gente talvez passa a ter esse problema aí de ter que sempre sincronizar com a Láp, né?

**Renato Filippelli:** A V2 simplifica um pouco. Na V1 tem um pouquinho mais de trabalho pra gente fazer isso, que é chamar essas API de do microservice ou do Creditas Lab, sabe?

  
  

### **00:35:14**

  

**Renan Santos:** Mas a gente usa só D2,

**Renato Filippelli:** Mas tecnicamente hoje a gente tá na

**Renan Santos:** né? Não, não. D1.

**Aurelio Saraiva:** Isso a gente usa a V2.

**Renato Filippelli:** V1.

**Aurelio Saraiva:** A V2 só é usada a partir do do onboard.

**Renan Santos:** Ah, eu jurava que a gente tava 100% V2

**Renato Filippelli:** Não,

**Renan Santos:** para

**Renato Filippelli:** hoje a nova a nova arquitetura tá totalmente na V1. Só quando eu contrato, acho que algum o que falou de longo que foi feito ali,

**Renan Santos:** Borg lá para para Lonton.

**Aurelio Saraiva:** Isso,

**Renato Filippelli:** ele replica na V2.

**Aurelio Saraiva:** isso. A gente não foi para V2 ainda porque tinha um ponto de indecisão que a gente ainda precisa estudar, que é parcerias, sabe? P tudo. né? Mas só para você fazer o duplo check, sabe?

**Renan Santos:** V2 era dado autenticado,

**Aurelio Saraiva:** S isso

**Renan Santos:** você falou, né? É só só salv depois que autenticar o autenticar,

**Aurelio Saraiva:** é isso.

**Renan Santos:** não é?

  
  

### **00:36:09**

  

**Aurelio Saraiva:** E aí é a gente precisa resolver esse ponto lá, né? Se se lá no LF a gente conseguir resolver esse ponto aí,

**Renan Santos:** Czego?

**Aurelio Saraiva:** né? Que é que eu tava conversando com antes com o Renato, né? De trazer os dados pro BFF, né? E fazer com que o processo lá escreva em person, né? com o token do cliente, né? A gente consegue resolver esse ponto aí, né? Por quê? Porque praticamente todo mundo passa pelo por aquis, tá? Só que isso força, ou seja, eh eh precisa garantir que no fluxo B2B todo mundo passa por autenticação. Aí tá, se a gente tiver algum fluxo de B2B que não passa por autenticação, a gente vai, esse esse fluxo vai ficar parado na V, na V2 porque o cliente não consegue avançar, entendeu? Por isso que a gente tinha segurado a questão do V2 por causa de do B2B, tá?

**Renato Filippelli:** Boa.

**Aurelio Saraiva:** E Altofim, tá? Altofim também não tá. Altofim também a gente escreve direto dados impresta com dados que vem do logista sem autenticação.

  
  

### **00:37:21**

  

**Renan Santos:** É, nem tem muito comoicar os dados do usuário porque é sempre logistas.

**Aurelio Saraiva:** É, então só que aí a nossa, a gente tá construindo uma plataforma que ela é toda amarrada na V2, sabe? E esse que é o ponto. E aí a hora que eu quiser mudar o para autofim, eu não consigo. Porque assim, o ideal é que, ó, depois que a gente fizer a migração de autoet aqui, tá? Eh, eu deveria requerar o produto de autofim com uma certa eh facilidade dentro do da nova estrutura.

**Renan Santos:** Entendi. Aí não dá pra gente amarrar a nova escritura com V2,

**Renato Filippelli:** Yes.

**Renan Santos:** porque quando vier o Tofinho eu não consigo usar V2.

**Aurelio Saraiva:** Sim,

**Renan Santos:** Eh,

**Aurelio Saraiva:** mas é o problema resolver ele que vai pensar numa

**Renan Santos:** boa.

**Aurelio Saraiva:** solução.

**Renan Santos:** É, teoricamente a gente pode ir atualizando, né? Não sei se se vale a pena, né? Conforme autentica joga para V2,

**Aurelio Saraiva:** Deu ruim.

**Renan Santos:** porque a gente autentica todos os dados,

**Aurelio Saraiva:** Aleluia.

  
  

### **00:38:13**

  

**Renan Santos:** né? A gente tem as validações ali de isenção, tem os dados de política, só que daí você vai ficar sempre convivendo com duas. Não sei se vale vale a pena, né?

**Renato Filippelli:** É, esse é o ponto. Mas eu preciso entender um pouco mais esse fluxo de de V2. A ideia, Renan, eu puxar essa semana, esses esses casos de uso para ver se a gente consegue de fato fazer uma virada para V2 e quais são os blocos ou não pra gente decidir. Belê, o Ael acho que

**Renan Santos:** Beleza. Travou.

**Renato Filippelli:** travou.

**Renan Santos:** Trou bo que ele travou feliz. Importa.

**Mateus Alcova:** Muito bom.

**Renan Santos:** Так.

**Mateus Alcova:** E tem dois Aurélio agora.

**Renato Filippelli:** Nossa,

**Mateus Alcova:** Fez um clone. Fez um

**Aurelio Saraiva:** Morri também.

**Mateus Alcova:** clone.

**Aurelio Saraiva:** É, cara,

**Renato Filippelli:** dois

**Aurelio Saraiva:** tá meio estranho, mas na verdade foi minha internet, tá? Acho que o mundo tá sendo atacado.

**Mateus Alcova:** Boa. Sim. Ataque aí do DDS aí.

  
  

### **00:39:12**

  

**Renato Filippelli:** não. Beleza. Aí a gente pegou a parte ali, Aurélio, que que eu tô puxando essa esses casos, né, de uso e para ver se aplica e como a gente trata nos diferentes fluxos que a gente tá prevendo pro médio prazo. Aí aí e só queria,

**Aurelio Saraiva:** Oh.

**Renato Filippelli:** Renan, aproveitando que você tá aqui aí um pouco mais de negócio, tá? Mas ali na semana passada, né, a gente tá passando nos novos eh Old account, tá entrando, tem a parte de vistoria lá que o pessoal tá fazendo, né, os componentes que o cliente tá preenchendo as informações e passando para operações assistidas. E a gente tá com trava em contracts por conta de da validação que a gente quer fazer antes de fato liberar. Isso tá rolando.

**Renan Santos:** Cara, a A gente teve um contrato fechado essa semana, acho que foi antes lá que a gente falou com eles, né? Eu não vi se teve outro

**Renato Filippelli:** Tem até um no canal, tá tendo o Data Dog alertando ali.

**Renan Santos:** depois.

**Renato Filippelli:** Ele alertou na sexta e ele alertou no final de

**Aurelio Saraiva:** O que que deveria est passando? O que que deveria estar passando

  
  

### **00:40:08**

  

**Renato Filippelli:** semana.

**Renan Santos:** Tio de verbalização tava com receio,

**Aurelio Saraiva:** aí?

**Renan Santos:** Aurélio, de passar como perfil ouro só a política depois das a gente preencher as tarefas ali e passar pela política e pagar direto. Eles estavam com receio de pagar alguma coisa incorreta.

**Aurelio Saraiva:** Ah,

**Renan Santos:** dos leades que passam por análise manual.

**Aurelio Saraiva:** mas não tem a política de contrato.

**Renan Santos:** Exato. Ele tava com receio pela política de contrato, uma desconfiança lá. Não sei por, cara. Porque acho que era,

**Aurelio Saraiva:** Угуm.

**Renan Santos:** teve alguma discussão de débito aí que acho que deixou eles meio com desconfiados lá de que a política talvez não tava não tava pegando tudo que tinha que pegar. Aí expliquei, expliquei, expliquei, mas a galera ficou com receio ainda. Aí Risco ficou com receio. Daí eu falei: "Beleza, vamos deles deram ideia da trava de novo". Eu falei: "Beleza, então vamos ligar a trava." Aí você quando chegar no contrato, eu mando para eles, eles olham o contrato lá depois de assinado, né?

  
  

### **00:40:53**

  

**Renan Santos:** eh, antes de pagar para eles só darem o OK deles. Foi um combinado ali. A gente tem um canalzinho que a gente tá alinhando sobre esses problemas lá, mandaria nesse canal ou direto para alguém pro pro core mesmo ali e eles olhariam, tá? Então tem esse

**Aurelio Saraiva:** Ô, Renan, Renan,

**Renan Santos:** probleminha.

**Aurelio Saraiva:** pega o nome dessa feature de bloqueio de de formalização aí dessa política, tá? Que eles têm que dar uma double check antes de pagar, tá? documenta esse negócio, mas assim, pega a pessoa que falou esse negócio que existe e onde que configura esse negócio e cria um confluío sobre esse negócio aí, cara. Porque assim, cara, no começo do ano eu fiquei tretando eternamente aí com BSP, com time de risco e tudo mais, falando que existia uma fit para fazer isso, porque a gente usou isso inconsignado, né, cara? E todo mundo falava assim: "Não, não existe, não existe, não existe". Aí de repente do nada surgiu e assim,

**Renan Santos:** Mas é o o Renato,

**Aurelio Saraiva:** agora existe Sì.

**Renan Santos:** o Renato falou disso também,

**Mateus Alcova:** Cho Yeah.

  
  

### **00:41:51**

  

**Renan Santos:** que consegui nada era feito assim. Aí a gente perguntou pra galera, ela não, não consegui nada, não era feito Assim, era como é que era? Explicaram pra gente lá. Falaram que consignado, na verdade, era uma feature que dava um delay de três dias para pagar, não era uma que travava, pecava três dias de delay. Então, hoje na prática eu não sei o que que é a fiture de fato, tá? Mas o é o time do Renato lá, cara, que que faz para nós lá. Mas a gente tem o Curly agora ali.

**Aurelio Saraiva:** Ah,

**Renan Santos:** Agora tô na dúvida se ele fica, se ele para mesmo e não paga ou se ele segura os

**Aurelio Saraiva:** então tem que ver o que que tem que ver o que que acontece nesses dias aí,

**Renan Santos:** dias.

**Aurelio Saraiva:** Porque olha,

**Renato Filippelli:** E

**Aurelio Saraiva:** alguém dizer que não tem essa possibilidade de novo.

**Renato Filippelli:** é uma trava no estado, ele não não paga o cliente. Tem um contrato não foi nembordeado em low desp

**Renan Santos:** É nossa trava ou é BSP que faz isso?

**Renato Filippelli:** eh contracts, tá? Foi um deparo em contar a nova arquitetura, não para ser uma feature de fato.

  
  

### **00:42:43**

  

**Renan Santos:** Boa.

**Renato Filippelli:** É mais um paliativo ali.

**Renan Santos:** Ó, se pegar aqui últimos dois dias, vai pegar sábado, domingo. Vamos ver se tem

**Renato Filippelli:** É, mas vocês vocês não estão vendo a mensagem no dat dog ali do

**Renan Santos:** um.

**Renato Filippelli:** canal?

**Renan Santos:** Ah,

**Aurelio Saraiva:** Sim,

**Renan Santos:** a gente teve umbord aí.

**Renato Filippelli:** É, então é não são dois,

**Renan Santos:** É esse, é esse o único que tá

**Aurelio Saraiva:** tá,

**Renato Filippelli:** né?

**Renan Santos:** aqui.

**Aurelio Saraiva:** tá,

**Renato Filippelli:** Um na sexta e outro no beleza,

**Aurelio Saraiva:** gente. Eu vou precisar ir para outra, tá?

**Renan Santos:** Ah, é que eu botei de lá em 11.

**Renato Filippelli:** na quinta, perdão. Fechou o horário.

**Aurelio Saraiva:** Alô, gente.

**Renan Santos:** Valeu.

**Mateus Alcova:** Valeu,

**Renato Filippelli:** Valeu.

**Renan Santos:** É que tem pegar. Ah, a quinta qu

**Renato Filippelli:** É,

**Renan Santos:** dias,

**Renato Filippelli:** acho que não tá surtindo efeito essa mensagem aí. Ou a gente tem que desabilitar a trava.

**Renan Santos:** ó. Nossa, cara, teve quatro completo do dia 9 para cá. Tem que pegar, a gente tem que listar esses contratos e mandar para eles lá, cara. Os que foram pagos aqui, né? Que eu tô, eu tô com eu tô deduzindo. Ah, desculpa, tá em for aqui. É contrasting que tá aqui embaixo. Dois foram assinados mesmo. Tá certo. O contraction bird ficou para trás aqui. Eu vou ajustar ele para colocar depois. an

**Renato Filippelli:** Boa. Vamos para daily agora, né?

**Renan Santos:** dele agora s aí

**Mateus Alcova:** Sou

**Renan Santos:** v aqui

**Mateus Alcova:** galera.

**Renan Santos:** Valeu,

**Mateus Alcova:** M.

  
  

### **A transcrição foi encerrada após 00:44:21**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr