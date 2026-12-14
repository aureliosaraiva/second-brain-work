# **ð Observações**  

 jun. 26, 2026

## **Integração Renda/Residência**

convidado [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [Integração Renda/Residência](https://calendar.google.com/calendar/event?eid=NDFiZTQwcXFmYmY0amE0dG5qdnF0ZzVybW8gaGVucmlxdWUuc291c2FAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?usp=drive_web&tab=t.erkjm9644wsw) 

  
  

### **Resumo**

Discussão da integração documental e orquestração de sistemas, estabelecendo fluxos de validação e dependências de Backoffice.  
  
**Integração de documentos definida**  
O fluxo de ingestão integrará análises de fraude e política para capturar metadados de comprovantes. O sistema processará renda e residência de forma independente para maior eficiência.  
  
**Orquestração e endpoints de política**  
Decidiu-se separar chamadas de política para assegurar resiliência, utilizando simulações de zona cinza para testes. Endpoints de política devem ser acionados mesmo em falhas de análise de fornecedores.  
  
**Dependências de interface Backoffice**  
A aprovação automática ficará desativada até a finalização do Backoffice, utilizando sinalizadores de recursos para prevenir impactos em fluxos existentes de usuários.

  
  

### **Próximas etapas**

  - \[Marcelo Rodrigues (Marcelinho)\] Criar Tarefas: Criar as tarefas necessárias no gerenciador para suportar a nova integração de documentoscopia e renda, incluindo o fluxo de análise e política.
  - \[Renan Santos\] Priorizar Integrações: Priorizar as tarefas de integração antes dos outros itens de estrutura de pendência.
  - \[Marcelinho\] Implementar Orquestrador: Implementar as tarefas adicionais no orquestrador para viabilizar as novas integrações.
  - \[Henrique Luiz Sousa\] Obter Contratos: Recuperar os contratos necessários para cada integração.
  - \[Thiago Lobo Da Silva\] Subir Endpoint: Publicar o endpoint e o mock de resposta no ambiente de homologacao.
  - \[Gustavo Akira Uekita\] Enviar Enum: Enviar o enum referente ao comprovante de salario para Vinicius.

  
  

### **Detalhes**

  - **Alinhamento da Integração de Documentos**: Henrique Luiz Sousa deu início à discussão sobre a integração das versões V1, V2 e V3 para o fluxo de ingestão de comprovantes de renda e residência, esclarecendo a necessidade de integrar dois endpoints distintos: o de análise de fraude ("Verify Doc") e o de política, garantindo que mesmo sem uma política final, o fluxo completo possa ser testado ([00:03:25](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?ouid=108913238464406425154#heading=h.fw1pk1vch7mr)).
  - **Definição do Fluxo de Trabalho**: O grupo estabeleceu que o processo deve seguir uma sequência clara: realizar a captura do documento, acionar o endpoint do gerenciador (Manager) para a análise de metadados e, em seguida, acionar o endpoint da política para validar o resultado ([00:06:21](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?ouid=108913238464406425154#heading=h.gfvgfq3m1koq)) ([00:09:36](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?ouid=108913238464406425154#heading=h.p59syzfbkvcv)).
  - **Independência das Validações**: Henrique Luiz Sousa confirmou que os componentes de renda e de residência operam de forma independente, sem dependência entre eles, o que permite que as capturas e análises ocorram de maneira isolada para cada tipo de documento ([00:09:36](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?ouid=108913238464406425154#heading=h.p59syzfbkvcv)).
  - **Estratégia de Resiliência e Orquestração**: A decisão de separar a chamada da política foi justificada pela necessidade de resiliência e orquestração do time de Trust, permitindo que o sistema gerencie múltiplos fornecedores, como Serasa e Certa, e implemente mecanismos de disjuntor (circuit breaker) para garantir a continuidade do serviço ([00:14:05](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?ouid=108913238464406425154#heading=h.lnvkzofqbb4a)).
  - **Importância do Endpoint de Política**: Gustavo Akira Uekita enfatizou que o endpoint da política deve ser acionado mesmo em casos de erro na análise do fornecedor, pois o time de fraude extrai métricas importantes dessas falhas e a política é essencial para decidir se o caso deve ser encaminhado para o Backoffice ([00:17:40](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?ouid=108913238464406425154#heading=h.dg6n734owy7r)).
  - **Tratamento de Gray Zone e Mock**: Devido à ausência de OCR (Reconhecimento Óptico de Caracteres) neste momento, Henrique Luiz Sousa e Thiago Lobo Da Silva acordaram que o sistema retornará um evento simulado (mock) de "Gray Zone", permitindo que os times integrem o fluxo completo de forma transparente sem aguardar o desenvolvimento futuro da política completa ([00:04:46](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?ouid=108913238464406425154#heading=h.sxz3gfablqwn)) ([00:19:16](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?ouid=108913238464406425154#heading=h.pv67bbj3ggyh)).
  - **Requisitos de Entrada (Inputs)**: Durante a discussão técnica sobre os parâmetros necessários, Gustavo Akira Uekita esclareceu que não é preciso enviar insumos complexos na requisição, bastando apenas fornecer a "Lap" (identificador de objetivo) e o grupo do documento (tipo de comprovante) para que a política funcione corretamente ([00:21:18](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?ouid=108913238464406425154#heading=h.ply94zwhuj4g)).
  - **Gestão de Doy e Arquivos**: O grupo esclareceu o funcionamento do "Doy" (identificador de ingestão). Vinicius Rodrigues destacou que a equipe verifica a existência de um "Doy" ativo antes de gerar um novo, garantindo o reaproveitamento da sessão, enquanto Gustavo Akira Uekita confirmou que um único "Doy" pode conter múltiplos arquivos, dependendo da implementação ([00:24:48](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?ouid=108913238464406425154#heading=h.tqtl7mnbrvx5)).
  - **Dependência do Backoffice**: Marcelo Rodrigues (Marcelinho) ressaltou que a funcionalidade de aprovação automática não será ativada neste momento, pois a interface de Backoffice ainda não está concluída, e a ativação precoce sem esse suporte causaria uma má experiência ao usuário caso houvesse necessidade de re-submissão ([00:27:57](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?ouid=108913238464406425154#heading=h.ui3vc58mdg4s)).
  - **Progresso do Desenvolvimento do Backoffice**: Luiz Morais informou que o desenvolvimento das funcionalidades de visualização, aprovação, reprovação e rependência de documentos está avançado, com previsão de finalização para o mesmo período em que a integração de renda e residência for concluída ([00:30:13](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?ouid=108913238464406425154#heading=h.qb2yb7tc8kei)).
  - **Utilização de Feature Flags**: Para evitar impactos em fluxos existentes (leads que já passaram pela esteira), Marcelo Rodrigues (Marcelinho) destacou a importância de utilizar feature flags ao implementar o novo orquestrador, garantindo que o comportamento do sistema não seja alterado retroativamente ([00:33:54](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?ouid=108913238464406425154#heading=h.b6gf0ifvntt5)).
  - **Próximos Passos e Acompanhamento**: Os participantes concordaram em continuar o alinhamento nas reuniões diárias, conforme solicitado por Ronaldo, para garantir que as implementações de renda e residência avancem em paralelo com os ajustes necessários no orquestrador e no Backoffice ([00:31:55](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?ouid=108913238464406425154#heading=h.lqv6ahs3zoik)) ([00:34:39](https://docs.google.com/document/d/1OXmy1keUAU-5IEy2a581z1982YKhNjTpxOcey0yTbCw/edit?ouid=108913238464406425154#heading=h.n0zb8sxg6umb)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=nia1CqImKtmSfYaHIN6EDxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jun. 26, 2026

## **Integração Renda/Residência - Transcrição**

### **00:00:47**

  

**Gustavo Akira Uekita:** Ah, bom dia, Henrique. É,

**Henrique Luiz Sousa:** E aí, Aquira? Bom dia.

**Gustavo Akira Uekita:** ya, tranquilo.

**Henrique Luiz Sousa:** É, podemos dizer que que tá mais ou menos.

**Gustavo Akira Uekita:** Ah, tá viva. É o importante. Bom dia,

**Henrique Luiz Sousa:** É isso.

**Gustavo Akira Uekita:** Hernan.

**Renan Santos:** Bom

**Henrique Luiz Sousa:** Bom dia, Renan.

**Renan Santos:** dia,

**Gustavo Akira Uekita:** Tiago.

**Thiago Lobo Da Silva:** Bom dia, pessoal.

**Henrique Luiz Sousa:** Beleza, Renan. Você é de que cidade?

**Renan Santos:** Corintiba.

**Henrique Luiz Sousa:** Curitiba.

**Gustavo Akira Uekita:** Was?

**Henrique Luiz Sousa:** Priozão aí,

**Renan Santos:** Ah. Aqui é cara,

**Henrique Luiz Sousa:** meu Deus.

**Renan Santos:** aqui você vê os extremas aqui, ó, eu e o Marcelinho lá. Marcelinho lá em Piauí, onde o o o sol nunca descansa. E aqui é onde a gente tem 20% do do ano só de sol.

**Marcelo Rodrigues (Marcelinho):** Já que a gente tem menos de 20% de chuva.

**Henrique Luiz Sousa:** Eh, aí, aí em Piauí a chuva é no meio do ano, mais ou menos no meio do ano também.

  
  

### **00:01:56**

  

**Marcelo Rodrigues (Marcelinho):** Eh, no início ali em janeiro.

**Henrique Luiz Sousa:** Iso. Ah,

**Marcelo Rodrigues (Marcelinho):** Já dele.

**Henrique Luiz Sousa:** entendi. Aham. Eu eu morei em Maceió. entre 20, 2024. E aí lá era era bem interessante que chovia eh principalmente entre junho e agosto, né? Então a quando as crianças tiveram férias escolares, as férias escolares também eram um pouco antes, foi acho que foi no meio de junho por conta das festas de São João, né? Então, aí nesse período que que eles estavam de férias, a expectativa era ter liberdade para curtir um pouquinho mais de praia e fazer as coisas, né? Só que não era uva todos os

**Marcelo Rodrigues (Marcelinho):** É,

**Henrique Luiz Sousa:** dias.

**Marcelo Rodrigues (Marcelinho):** então fica um período forte, né? Sempre com cheio de chuva, né? É, aqui é o mesmo jeito. O ano inteiro assim é raríssimo dia de chuva. Aí chega nessa época aí, é vários dias, né, seguidos.

**Henrique Luiz Sousa:** É, deixa eu dar um ping só aqui no Luiz que ele vai entrar. Bom, acho que a gente pode até ir começando, tá?

  
  

### **00:03:25**

  

**Henrique Luiz Sousa:** Eu ativei a transcrição e qualquer coisa ele eu dou contexto para ele. Mas eh, gente, eu puxei esse alinhamento. A ideia é a gente tentar fazer o mais rápido possível até para para liberar todo mundo, tá? Mas achei importante a gente bater um papo sim por conta do da do da a gente tá trabalhando do lado de cá e vocês estão fazendo a integração do lado de vocês também, né? E aí eu só eh eu até talvez eu não tenha entendido bem ali na TED, mas Bom dia, Luiz. Eh, com relação às a V1, V2 e V3 que que que tinha sido postado lá no no canal, né? Eh, eu acabei ficando com a sensação ali que a V1 e a V2, elas eh teriam tinham a necessidade de de fazer a mesma coisa, né? Porque a gente eh utilizar o componente, né? Eh, só o o microfrontend ele cuida só da parte de ingestão, né, do do comprovante. E aí a gente precisa chamar o end point de chamada da certa para que ele faça a análise de fraude e verifique os metadados do arquivo, né? E aí, apesar da gente não ter uma política, a gente precisa garantir que isso ocorra também, né?

  
  

### **00:04:46**

  

**Henrique Luiz Sousa:** E e aí aproveitando com relação à política, eh tava até alinhando com o Thiago agora de manhã, e a gente já consegue liberar para vocês chamarem também o endp que executa ela. E como nesse momento todas as eh as os comprovantes, todas as análises vão precisar passar lá por decisões assistidas, né? Eh, a gente consegue também já emitir o evento com o um greayone, né, com a resposta ali do Serasa mocado para que vocês consigam consumir o fluxo completo, né? Então vocês já eh incluem o componente, vai ter a step do, precisariam, né, da step do componente, a step de chamada do do verify verify doc e a step de chamada da política. E aí vocês já poderiam reagir a ao resultado da da política que que inicialmente tá mocado, criando a decisão lá, a a atividade, né, de dentro do gerenciador. E assim que a política ficar pronta do lado do crio e motores, a gente consegue já adicionar ela nesse processo, deixando transparente para vocês as alterações. E aí, eh, dessa maneira vocês não precisariam de um retrabalho de mexer do lado de vocês. Aí eu queria ver.

**Renan Santos:** Como é que a gente faz com, como é que a gente faz com a documentoscopia hoje?

  
  

### **00:06:21**

  

**Renan Santos:** Você acho que o Vini e o Marcelinho ali do nosso lado, a gente bate num end point.

**Henrique Luiz Sousa:** Falei

**Renan Santos:** Era um esema assim também, né?

**Vinicius Rodrigues:** Exato.

**Renan Santos:** Point de trust, né?

**Vinicius Rodrigues:** A gente logo após a captura, né, a conclusão da captura, a gente eh faz uma chamada do end point lá do do mení na conclusão do e a gente espera a conclusão do Menage para passar pra próxima etapa.

**Henrique Luiz Sousa:** boa. Ele ficou no mudo, Renan.

**Renan Santos:** É, entendo que seria algo bem parecido com isso,

**Henrique Luiz Sousa:** É,

**Renan Santos:** né?

**Henrique Luiz Sousa:** aí tem um detalhe diferente, ô, ô, Renan, é, eh, que o, não sei se você, se você lembra, mas o Aurélio trouxe a necessidade da gente já fornecer o endpid para executar a política. Então, teria uma terceira etapa que é a chamada descend point de política. E agora em Q3 nós vamos fazer o mesmo processo para biometria e documentoscopia. Então, eh, a gente vai alinha, eh, já vai começar a alinhar com o time de fraude, de motores para que a política seja separada daquela política geral, né? E que você e para garantir que o componente, que o produto tenha liberdade para executar a política no momento da esteira que ele acha melhor.

  
  

### **00:07:33**

  

**Henrique Luiz Sousa:** Então, com essa separação, vai precisar adicionar esse terceiro ponto também. Então, já adicionando isso agora, né, para para renda e residência, já fica o processo completo ali, não tem nenhum nenhuma necessidade de alteração

**Renan Santos:** Mas isso mesmo para documentoscopia,

**Henrique Luiz Sousa:** depois.

**Renan Santos:** por exemplo, vai ser um acionamento pro manager, pega o resultado, depois aciona a política.

**Henrique Luiz Sousa:** Uhum.

**Renan Santos:** uma política específica para documentoscopia.

**Henrique Luiz Sousa:** É.

**Renan Santos:** E o que e depois da política a gente faz o qu? O resultado da política vai influenciar, porque hoje quem toma a decisão do manager é a política de contrato. A ideia de você

**Henrique Luiz Sousa:** É, é a política de contrato. É, aí,

**Renan Santos:** separar.

**Henrique Luiz Sousa:** aí tem que alinhar um pouquinho com o time de fraude, tá? O time de fraude pediu para que a política de contrato continuasse olhando pro resultado da política de manager. Então, eh, na prática, o time de motores vai coletar esse resultado lá na de contrato e usar ele também. Só que vocês vão ter a liberdade de executar no momento em que vocês acharem melhor. E o que que isso permite?

  
  

### **00:08:37**

  

**Henrique Luiz Sousa:** Se por acaso eh a execução dessa política deu um greyzone ou deu alguma outra coisa, vocês vão ter a possibilidade de solicitar uma nova captura, entendeu?

**Renan Santos:** Entendi.

**Henrique Luiz Sousa:** Então essa isso,

**Renan Santos:** Facilita em relação a Boa.

**Henrique Luiz Sousa:** essa quebra das políticas é para dar essa liberdade, né?

**Renan Santos:** Beleza. Então esse aí é o futuro para biometria e documentoscopia. Ainda não tem,

**Henrique Luiz Sousa:** Uhum.

**Renan Santos:** mas já já teria agora para para renda em residência,

**Henrique Luiz Sousa:** Isso. Isso

**Renan Santos:** tá? E aí tem um ponto adicional que a gente falou também que renda e residência ficar amarrado ali,

**Henrique Luiz Sousa:** mesmo.

**Renan Santos:** né? Eu preciso primeiro subir os dois antes de acionar eh a política lá. Vocês comentaram. Eu tô na dúvida agora se é os dois antes de acionar o manager,

**Henrique Luiz Sousa:** M.

**Renan Santos:** aí a manager política é a mesma pros dois ou se vai ser tipo renda manager,

**Henrique Luiz Sousa:** Uhum.

**Renan Santos:** residência manager e é só a política única pros

**Henrique Luiz Sousa:** Boa. Eh,

**Renan Santos:** dois.

**Henrique Luiz Sousa:** aí acho que Luí e Akira me corrijam se se eu tiver enganado, mas eh eu entendi que é separado, tá?

  
  

### **00:09:36**

  

**Henrique Luiz Sousa:** Então a gente tem o componente de residência. Eh, o caminho seria faz a captura, chama manager para fazer a análise e chama a política eh residência tá concluído. Vamos paraa renda. captura, eh, manager da análise e política, entendeu? Então, eles são independentes, não vai ter ligação entre nenhum deles, não tem

**Renan Santos:** Так.

**Henrique Luiz Sousa:** dependência.

**Marcelo Rodrigues (Marcelinho):** É aqui até pra gente conferir aqui se entende direito fluxo. A gente tem aqui lá uma validação hoje na esteira que ela roda lá, ela vê se é se dá o skip ou não, é isento ou não. Se ele não for isento, hoje a gente vai lá e pede pro cliente, né? Então o de renda, o de renda aqui. Aí a gente vai chamar esse step. Esse step entendi que são duas partes. Então a gente chama o end point e depois chama a política na sequência, mas eles compõem o mesmo step, certo?

**Henrique Luiz Sousa:** É, é.

**Marcelo Rodrigues (Marcelinho):** faz sentido quebrar,

**Gustavo Akira Uekita:** Aí

**Henrique Luiz Sousa:** Aí acho que aí vai depender da forma que vocês quiserem quebrar,

  
  

### **00:10:36**

  

**Marcelo Rodrigues (Marcelinho):** né?

**Henrique Luiz Sousa:** né?

**Renan Santos:** Talvez não, Marcelinho, porque é o que ele falou, a gente pode jogar lá pro final, pro bloco de formalization análisis, por exemplo.

**Henrique Luiz Sousa:** Угу.

**Renan Santos:** Eu posso chamar as políticas lá todas. Eh, joga, espera, espera o cliente finalizar tudo para daí analisar se o documento vai ter GRE zone ou não. Não, não é, não é o que eu acho que a gente vai fazer, tá? Provavelmente a gente vai fazer em sequência, mas acho que não dá para deixar na mesma. Tô na dúvida se a gente consegue manter na mesma tarefa, sabe? Fazer as duas coisas juntas agora. Agora acho que é OK, mas pro futuro talvez tenha que ser separado mesmo,

**Marcelo Rodrigues (Marcelinho):** É porque eu não entendi

**Luiz Morais:** É porque depende do retorno, né?

**Renan Santos:** cara.

**Marcelo Rodrigues (Marcelinho):** o isso.

**Luiz Morais:** A política depende do retorno da documentos descopia manager.

**Henrique Luiz Sousa:** Угуm.

**Luiz Morais:** Então tem que considerar isso,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Luiz Morais:** a menos que vocês esperem de forma síncrona,

**Renan Santos:** A gente já espera para poder concluir a tarefa,

**Luiz Morais:** tá, né?

**Marcelo Rodrigues (Marcelinho):** isso para concluir.

  
  

### **00:11:21**

  

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** Sim. Eh, mas é que assim, eu eu não entendi a diferença. A gente vai chamar um end point para criar eh a intenção. O que que

**Gustavo Akira Uekita:** Ah, beleza.

**Marcelo Rodrigues (Marcelinho):** seria?

**Gustavo Akira Uekita:** Eh, o que que acontece? Vocês vão primeiro fazer a coleta, né? terminou a coleta, vocês vão chamar a manager,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Akira Uekita:** que é a análise.

**Luiz Morais:** Análise

**Marcelo Rodrigues (Marcelinho):** Certo.

**Gustavo Akira Uekita:** Vocês vão ter que esperar a conclusão da análise para aí chamar a política,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Akira Uekita:** porque a política depende desse resultado.

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Gustavo Akira Uekita:** Então são dois duas chamadas de end point. Então é uma chamada para você inicia a análise,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Gustavo Akira Uekita:** espera o retorno da análise e por evento e depois vocês vão chamar a política que é o trend point.

**Henrique Luiz Sousa:** E aí a política tem o evento de conclusão também,

**Marcelo Rodrigues (Marcelinho):** É,

**Henrique Luiz Sousa:** né? Então,

  
  

### **00:12:00**

  

**Gustavo Akira Uekita:** Exato.

**Henrique Luiz Sousa:** o resultado ela é assim que o resultado dela é o evento.

**Marcelo Rodrigues (Marcelinho):** mas eu entendo que não faz sentido a gente chamar sem chamar uma política.

**Henrique Luiz Sousa:** É exatamente

**Gustavo Akira Uekita:** Exatamente.

**Marcelo Rodrigues (Marcelinho):** Não deveria ser,

**Henrique Luiz Sousa:** esse o ponto.

**Marcelo Rodrigues (Marcelinho):** entendeu? Não é step de validation,

**Henrique Luiz Sousa:** É.

**Marcelo Rodrigues (Marcelinho):** é um step de validação. Não faz sentido quebrar em dois.

**Henrique Luiz Sousa:** Uhum. Eh,

**Marcelo Rodrigues (Marcelinho):** É uma validação,

**Henrique Luiz Sousa:** a análise eh a análise na prática,

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Henrique Luiz Sousa:** ela só traz o retorno do fornecedor, tá?

**Gustavo Akira Uekita:** Ja.

**Henrique Luiz Sousa:** a gente até pode colocar um status lá na no resultado dela,

**Marcelo Rodrigues (Marcelinho):** M.

**Henrique Luiz Sousa:** mas esse status não tem validade a nível de fraude, tá? Então ela ela é só o resultado do fornecedor. A política, sim, eh passa por todo o crio ali de fraude e determina se aquela execução foi aprovada ou não. Então precisa dos dois. Aí a política é assíncrona e o ideal, o o legal de chamar a política antes, né, chamar logo em seguida ali após análise num próximo STEC, por exemplo, é que você é que a gente começa a ganhar aquele tempo que tinha de execução da

  
  

### **00:13:08**

  

**Henrique Luiz Sousa:** política eh muito extensa, né, e que gerava ali, sei lá, chegava a gerar até minutos, né, de de espera. Então, se você começa a chamar pequenas partes antes, a hora que a política de contrato for executar, já tá tudo pronto. Então, acho que é um um benefício que vale avaliar. E bom, mas é isso. Fala aí,

**Renan Santos:** Boa.

**Henrique Luiz Sousa:** Renan.

**Renan Santos:** Eh, cara, assim, ó, as outras políticas que a gente tem, eu não lembro se é isso aqui, aquela conversa que a gente teve com a Arell aquela vez lá, por que eu quero trazer o exemplo aqui, tá? as outras políticas todas,

**Henrique Luiz Sousa:** Uhum.

**Renan Santos:** a própria política bate no fornecedor, pega o retorno, faz a análise que ela tem que fazer e dá o retorno pronto. as de as de validação que a gente tem, as de isenção ali todas, análise de crédito e tal, por que que nessa estrutura aqui de tr a gente tá sempre batendo no fornecedor por conta própria, aí passando o resultado pra política ou sei lá, aí acionando a política para ela fazer fazer. Por que que a política já não bate no fornecedor e faz o processo nesse

  
  

### **00:14:05**

  

**Henrique Luiz Sousa:** Boa,

**Renan Santos:** caso?

**Henrique Luiz Sousa:** porque aqui em Trust a gente tem a já tem a integração com o fornecedor e a gente consegue gerenciar ali eh trazer um pouco mais de resiliência para esse processo, né? a gente tem o componente de captura do fornecedor que a gente faz o encapsulamento dele. Então tem tudo um um mecanismo aqui aqui do nosso lado. Inclusive a gente paraa biometria a gente já tem um um segundo fornecedor que é para trazer mais resiliência pro processo. E em documentoscopia a gente já em Q3 também vai entregar um segundo fornecedor. Então a gente além de bater no Sera, a gente vai bater também na certa e aí a gente consegue fazer ali um uma orquestração, né, como nós chamamos aqui do nosso lado, de fornecedor ali, fazendo um circuit break ali. Então, pô, serasa tá fora, cara. Vamos direcionar tudo para certa e vice-versa. Então tem tem uma inteligência do lado de trust para garantir que a gente consiga per performar

**Renan Santos:** Boa. Entendi.

**Henrique Luiz Sousa:** melhor.

**Renan Santos:** Ah, eu perguntei mais porque assim, o pessoal pressiona toda hora para tudo e paraa política. Então acho que a palavra a palavra a palavra da política não chegou para vocês ainda.

  
  

### **00:15:14**

  

**Henrique Luiz Sousa:** Pode crer.

**Renan Santos:** Aí então acho que vocês conseguiram ser librar.

**Henrique Luiz Sousa:** Não é chegou porque tem o resultado das nossas de tudo que a gente faz também passa por lá,

**Renan Santos:** Ah, boa, boa,

**Henrique Luiz Sousa:** né?

**Renan Santos:** boa.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Mas mas não a não a outra lá que de,

**Marcelo Rodrigues (Marcelinho):** mas aqui eu acho que não,

**Renan Santos:** pô, fazer tudo por lá, né?

**Henrique Luiz Sousa:** Eh,

**Renan Santos:** Normalmente o pessoal pressiona muito.

**Marcelo Rodrigues (Marcelinho):** mas que eu acho que eu acho que o acho que a diferença é só modelagem.

**Renan Santos:** Sim,

**Marcelo Rodrigues (Marcelinho):** Ou a gente vai por input ou vai por driver,

**Henrique Luiz Sousa:** Угуm.

**Renan Santos:** sim.

**Marcelo Rodrigues (Marcelinho):** né? Mas a gente continua tendo duas peças,

**Renan Santos:** é que o não tem o acionamento,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** né? A gente vai fazer o acionamento, esperar o retorno, teve retorno, chama a política. Aí tem que entender lá políticas vai ser inputs,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** se ele vai conseguir buscar o o retorno de alguma PI,

**Henrique Luiz Sousa:** Угу.

  
  

### **00:15:54**

  

**Renan Santos:** como é que vai ser? E depois vem,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Henrique Luiz Sousa:** Угу.

**Renan Santos:** né, a o modelo padrão, vamos dizer assim, de crio lá da do do time de motores. Eh, eles fazem tudo lá. Você aciona política, eles batem no fornecedor,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** você só passa a rede com informação que você quer, sabe? A própria política bate, a própria política pega o retorno,

**Henrique Luiz Sousa:** Mhm.

**Renan Santos:** já faz tudo meio que na hora e retorna assim,

**Marcelo Rodrigues (Marcelinho):** entendi.

**Renan Santos:** assim, né, que é o que a gente costuma fazer. Então, pessoal, por isso que eu falo,

**Henrique Luiz Sousa:** Mhm.

**Renan Santos:** o pessoal sempre sempre que surge alguma dúvida que pode ser motor, dá na orelha do cara, opa, será que a gente não pode colocar no motor? Então, por isso que eu falei, achei estranho não ser ali, tá? Mas acho que funciona igual.

**Henrique Luiz Sousa:** Uhum. Boa.

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Henrique Luiz Sousa:** Rapidinho, Vinícius, só para eu reagir aqui. Eh, eu eu concordo, mas e tem um detalhe, né?

  
  

### **00:16:31**

  

**Henrique Luiz Sousa:** O quando a gente tava falando ali da separação da política, o Aurélio ainda trouxe a a necessidade ali de executar a política em um momento separado da análise, né? A gente podia até pensar em de repente, pô, executa a análise e Trust já chama automaticamente a política, né? que seria um um step a menos, mas por por necessidade ali que que foi trazida naquela naquele momento, a gente quebrou em dois end points, né? Mas a gente pode de repente mais para frente analisar de dar essa opção na hora de de fazer a análise, por exemplo, de abstrair a chamada da política.

**Renan Santos:** poderia ser opcional, né?

**Henrique Luiz Sousa:** Uhum.

**Vinicius Rodrigues:** Boa. Eh, então agora a gente tem o a certa, depois chama a política. E em que situação a gente deve chamar o backoffice? Eh, baseado no resultado da política.

**Gustavo Akira Uekita:** Isso, por exemplo, de GRON policy, né, que é o status de GRON da política, você chama o Beovs.

**Vinicius Rodrigues:** Boa. Então, GR na política a gente chama backoffice. Agora para chamar eh a gente também precisa avaliar o resultado do da do

**Gustavo Akira Uekita:** Não,

**Vinicius Rodrigues:** certa

**Gustavo Akira Uekita:** a a a política sempre tem que ser chamada.

  
  

### **00:17:40**

  

**Gustavo Akira Uekita:** você eh você ouviu os resultados da análise,

**Vinicius Rodrigues:** 100%.

**Gustavo Akira Uekita:** você já chama a política que a política vai tomar uma decisão em relação à análise.

**Renan Santos:** Mas talvez, acho que em caso de erro, né,

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** se chamar o certa lá e ele retornar erro, a step vai ser erro ou seria um backoffice também, né? Não é só o porque se a se a certa der erro,

**Henrique Luiz Sousa:** M.

**Renan Santos:** não tem porque eu chamar política nesse caso, né? se ela me retornar um erro, alguma coisa do tipo, não sei se é comum para se acontece,

**Vinicius Rodrigues:** Mas se a Mas se a certa der erro,

**Gustavo Akira Uekita:** Угуm.

**Renan Santos:** mas

**Vinicius Rodrigues:** é ainda é possível encaminhar pro backoffice, porque a parte a certa faz toda a tratativa ali de metadados, identificação de

**Renan Santos:** aí a pessoa do backofice faria, né?

**Vinicius Rodrigues:** documento.

**Renan Santos:** Se se a gente não conseguir que o fornecedor faça, a pessoa do backof teria que fazer, né? Tipo a formalização ali.

**Henrique Luiz Sousa:** É,

**Renan Santos:** O o documento eles têm,

**Henrique Luiz Sousa:** é que você acerta.

**Renan Santos:** né?

**Henrique Luiz Sousa:** É.

  
  

### **00:18:25**

  

**Renan Santos:** O documento a gente grava, é que eu lembro que vocês falaram, a gente grava do nosso lado e aí manda para eles.

**Vinicius Rodrigues:** Ah.

**Renan Santos:** Então se alguém pegar no backofice, vai tá lá o doc que a pessoa subiu, né?

**Henrique Luiz Sousa:** É que se acerta der erro, talvez eh seria e teria que ir pra mesa também, né? Né?

**Renan Santos:** Isso mes é o becof que a gente tá chamando aqui.

**Henrique Luiz Sousa:** Tipo, é backofice,

**Vinicius Rodrigues:** S perfeit

**Henrique Luiz Sousa:** é, alguém tem que olhar aquilo, né? Tipo, a gente tem um gray zone ou se teve uma falha do do fornecedor, alguém precisa

**Gustavo Akira Uekita:** é que aí teria rejecta de do nosso lado,

**Henrique Luiz Sousa:** olhar.

**Gustavo Akira Uekita:** né? por causa que a gente já teria feito as tentativas por parte da certa, a gente tiriu uma uma análise com rejected por parte da certa. Tecnicamente vocês iriam chamar a política.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** A política ia ver que dão tem todos os insumos. Ia da Greyzone e Greyzone ia para pra

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** mesa.

**Henrique Luiz Sousa:** É, o ideal é chamar a política ainda assim porque o pessoal de fraude extrai métricas do das

  
  

### **00:19:16**

  

**Gustavo Akira Uekita:** Sim.

**Henrique Luiz Sousa:** falhas,

**Renan Santos:** Ah,

**Henrique Luiz Sousa:** das coisas também que aconteceram do fornecedor.

**Gustavo Akira Uekita:** É, a visibilidade de fraude tá muito legado à

**Henrique Luiz Sousa:** Eh, eh,

**Gustavo Akira Uekita:** política.

**Henrique Luiz Sousa:** então a política vai est preparada para lidar também com o erro do fornecedor e

**Renan Santos:** boa.

**Henrique Luiz Sousa:** responder.

**Renan Santos:** Então é o que o Vini falou ali, a gente sempre considera a resposta da política.

**Gustavo Akira Uekita:** Isso.

**Renan Santos:** Essa política já existe.

**Henrique Luiz Sousa:** Sim,

**Vinicius Rodrigues:** Por

**Henrique Luiz Sousa:** a política. Eh, a gente abriu a solicitação essa semana pro Transunion criar e a assim que o driver for concluído, o time de motores vai puxar a política. Eh, como a política vai, nesse primeiro momento, enquanto a gente não tem OCR, ela sempre vai retornar Greyzone, aí é o ponto que eu comentei ali que a gente vai já retornar o evento mocado de Greyzone para vocês e então para vocês vai ficar transparente, tá? Então vocês vão chamar a política, vão pegar o resultado de Greyzone. Hoje tudo precisa vai precisar passar pela mesa por conta do OCR, né? Então eh esse GRON já resolve o problema paraa nossa integração, né?

  
  

### **00:20:19**

  

**Henrique Luiz Sousa:** esse evento, esse moque do evento. Então, sempre que vocês chamarem o end point de de política, a gente já retorna o evento no formato que que o que o driver que motores vai retornar pra gente, já retorna para vocês. Então, uma vez que vocês integraram, fica tudo

**Vinicius Rodrigues:** p\*\*\*\*, então,

**Henrique Luiz Sousa:** abstraído.

**Vinicius Rodrigues:** até a parte ali do da análise automática do CTA, né, que é o documentoscopia manager, é a mesma a mesma estrutura que a gente já tem para pro para documento de identidade. Dali paraa frente, a novidade, então, é essa política que a gente precisa chamar, né? Boa.

**Gustavo Akira Uekita:** Ja.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Eh, uma dúvida sua. Tem eh vai ser 100% driver.

**Henrique Luiz Sousa:** Isto.

**Renan Santos:** O que que vai precisar de algum input ali para essa política que a gente tem que armazenar uma

**Gustavo Akira Uekita:** Não,

**Renan Santos:** informação?

**Gustavo Akira Uekita:** vocês não tem que, vocês não vão ter que enviar nada pra gente.

**Renan Santos:** Beleza.

**Gustavo Akira Uekita:** Vocês só vão ter que acionar política do nosso lado. A gente vai já fazer toda a construção da

**Henrique Luiz Sousa:** É, eu tenho que cham,

  
  

### **00:21:18**

  

**Gustavo Akira Uekita:** requisição.

**Henrique Luiz Sousa:** tem que passar lápis só,

**Luiz Morais:** Estamos um end point. Nós temos um end point que vocês vão

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** É, vocês só vão ter que passar a lap pra gente o que vocês querem executar.

**Luiz Morais:** chamar.

**Gustavo Akira Uekita:** vai ter, na verdade, a gente vai mandar o contrato que é, mas não, vocês não vão ter que passar nenhum input específico, nada de que seja a requisição da política, tipo o Paul ID também vocês vão ter que mandar nada nesse sentido, somente sentido de ah, vai ter que passar lápis pra gente saber o que vocês querem,

**Renan Santos:** Boa.

**Gustavo Akira Uekita:** que vocês querem fazer, o a person que vocês querem fazer também, qual persono a política e o grupo do tipo de documento, ou seja, que tipo de documento vocês estão tentando fazer a política, né? Por causa que a gente tá fazendo política de documentos com piaer, então pode ser tanto documentos de estruturados, não estruturados, comprovante de renda, residência. Então, eh, vocês têm que especificar isso, mas nada muito específico para 10, por exemplo,

**Vinicius Rodrigues:** O o do já não seria suficiente para não ter que eu repassar o tipo de documento que eu o tipo de documento,

  
  

### **00:22:15**

  

**Renan Santos:** Você

**Gustavo Akira Uekita:** é

**Vinicius Rodrigues:** porque eu eu fiz isso no DOY, né? O dó,

**Gustavo Akira Uekita:** que

**Vinicius Rodrigues:** especifiquei quais documentos eh eu quero

**Gustavo Akira Uekita:** até poderia, mas por questões de de só para deixar bem específico,

**Vinicius Rodrigues:** tratar.

**Gustavo Akira Uekita:** né, na própria chamada A gente preferiu deixar explícito, né? deixar na própria no próprio

**Renan Santos:** diz o dói.

**Gustavo Akira Uekita:** contrato.

**Renan Santos:** V só pro caso do group name

**Vinicius Rodrigues:** Isso. O grupo de documentos aceitos, né?

**Renan Santos:** passaria lap e do por exemplo ao invés de extrair o do para pegar qual que é o

**Vinicius Rodrigues:** Isso

**Henrique Luiz Sousa:** Acho que vale a gente analisar essa opção também, né?

**Gustavo Akira Uekita:** É que eu tô pensando em casos que não tem toi,

**Vinicius Rodrigues:** Eh

**Gustavo Akira Uekita:** por exemplo, que não veio pela ingestão e veio veio direto por, por exemplo,

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** chegou por um fluxo de de WhatsApp, alguma coisa nesse sentido. que até que que era uma coisa que o pessoal tava até discutindo, né, que tipo teria fluxos aonde precisaria da análise,

**Henrique Luiz Sousa:** Ага.

  
  

### **00:23:26**

  

**Gustavo Akira Uekita:** mas não teria alguma ingestão em si pelo

**Renan Santos:** Mas pensando aqui, Vini, eh,

**Gustavo Akira Uekita:** fluxo.

**Renan Santos:** a Step é específica. Como é o grupo só, a gente vai ter uma step específica de documento de renda. Eu tenho que passar para vocês lá que é documento de renda. Esse grupo que vocês querem. Acho que step vai ter,

**Vinicius Rodrigues:** Não. Sim, sim.

**Renan Santos:** né?

**Vinicius Rodrigues:** Não é questão de facilitar o contrato, né? Porque, por exemplo,

**Renan Santos:** Aham.

**Gustavo Akira Uekita:** Isso.

**Vinicius Rodrigues:** é porque o o Gustavo citou que tem pode ter um fluxo aí que não tem ingestão, né? não tem esse dói. Mas se todo mundo usasse doy, a gente só precisaria, nesse caso, por exemplo, fornecer o próprio DOY, porque com DOY eles conseguem chegar na Lap e com a e tanto na Lap nos documentos aceitos

**Henrique Luiz Sousa:** Так.

**Vinicius Rodrigues:** e e para Pon também, né? Tudo tá amarrado no DOY.

**Gustavo Akira Uekita:** Mhm.

**Henrique Luiz Sousa:** É que no tem um detalhe que no de renda você pode ter N2,

**Vinicius Rodrigues:** Olha só,

**Henrique Luiz Sousa:** né?

**Vinicius Rodrigues:** novidade, então.

  
  

### **00:24:13**

  

**Henrique Luiz Sousa:** Eh, o quando você for fazer o a ingestão de renda, acho que tem até seis documentos que podem fazer o upload lá, não lembro o número exato, tá? Mas tem. E aí, eh, todos esses documentos precisam passar por essa

**Renan Santos:** O dói é um por arquivo.

**Henrique Luiz Sousa:** análise.

**Renan Santos:** É um arquivo por

**Gustavo Akira Uekita:** Não, vocês podem mandar vocês.

**Renan Santos:** Não.

**Gustavo Akira Uekita:** É que pode ser que vocês façam mais de um por arquivo,

**Henrique Luiz Sousa:** Ah, entendi,

**Vinicius Rodrigues:** M.

**Gustavo Akira Uekita:** mas vocês podem mandar um dói que aí vai ter os seis

**Henrique Luiz Sousa:** entendi.

**Renan Santos:** Ah, não. Isso é minha dúvida.

**Gustavo Akira Uekita:** arquivos.

**Henrique Luiz Sousa:** Ah,

**Renan Santos:** Cada arquivo que a pessoa sobe gera um dói.

**Henrique Luiz Sousa:** boa.

**Gustavo Akira Uekita:** Não,

**Renan Santos:** Ou eu faço seis, gira um dói com seis arquivos.

**Gustavo Akira Uekita:** isso um dói com seis arquivos.

**Henrique Luiz Sousa:** É, é, depende da forma que que que que você que implementou.

**Gustavo Akira Uekita:** que vocês integrarem os dois

**Henrique Luiz Sousa:** É possível fazer um com o seis ou é é possível fazer seis dois diferentes.

  
  

### **00:24:48**

  

**Renan Santos:** Вот

**Henrique Luiz Sousa:** Então,

**Gustavo Akira Uekita:** caminhos.

**Henrique Luiz Sousa:** e a gente tá preparando aqui para tratar dos dois cenários, né? Pelo que eu entendi,

**Luiz Morais:** O doy é é a ingestão,

**Henrique Luiz Sousa:** é boa,

**Luiz Morais:** não é o documento. Cada ingestão pode ter n documentos.

**Marcelo Rodrigues (Marcelinho):** E eu acho que a gente tá seguindo um para cada, porque ele tá pendurado no widget lá,

**Henrique Luiz Sousa:** boa.

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Akira Uekita:** Ah, sim. É

**Marcelo Rodrigues (Marcelinho):** Aí cada widget vai criar um,

**Renan Santos:** Ah, mas não. Então,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** então a gente faz mais porque o documento de eh o de identidade são dois arquivos,

**Marcelo Rodrigues (Marcelinho):** Ah, tá. Desculpa.

**Renan Santos:** por exemplo.

**Gustavo Akira Uekita:** que

**Marcelo Rodrigues (Marcelinho):** Eh, não, eu acho que a gente faz um só mesmo. É verdade.

**Renan Santos:** A gente faz um

**Henrique Luiz Sousa:** É um

**Marcelo Rodrigues (Marcelinho):** Eu confundi.

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** A gente faz um por tipo,

**Henrique Luiz Sousa:** é

  
  

### **00:25:28**

  

**Renan Santos:** só.

**Marcelo Rodrigues (Marcelinho):** né? diferente, mas dentro do mesmo grupo a gente faz um só.

**Vinicius Rodrigues:** Isso.

**Henrique Luiz Sousa:** boa.

**Vinicius Rodrigues:** E antes de gerar o novo dói, a gente ainda a gente ainda verifica se já tem um dói ativo ali que ainda não foi finalizado para reaproveitá-lo. Beleza? Yeah.

**Renan Santos:** Boa. Eh, aí, Marcelinho, pensando na orquestração ali, essa questão do backoffice partir de um automátic ao invés do customer lá, você acha que tem algum eh empecílio pra gente fazer ali o fluxo ou não? É que a gente fez meio que padronizado,

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** né? sempre customer para backoffice. Nesse caso vai ser customer automátic backofice,

**Marcelo Rodrigues (Marcelinho):** não, mas eh não,

**Renan Santos:** não faz, não tem problema,

**Marcelo Rodrigues (Marcelinho):** mas era só porque não tinha eh no futuro. Isso aqui já tá até mapeado inclusive lá na planilha.

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** É porque a gente não tinha chamado de política no meio do caminho, mas a gente já tá prevendo isso. A gente tenta fazer algo automatizado para validar e se não der, ele faz lá.

  
  

### **00:26:20**

  

**Marcelo Rodrigues (Marcelinho):** Então esse na verdade é o fluxo final que a gente

**Renan Santos:** É, não,

**Marcelo Rodrigues (Marcelinho):** quer.

**Renan Santos:** minha dúvida é só se isso aí é simplesmente eu mudar a modelagem ali mesmo da Darkflow e passar incluíd um depois do outro.

**Marcelo Rodrigues (Marcelinho):** Ah, sim.

**Renan Santos:** Eh,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** ou se ou se ou se lá no esquema do backof lá de gerar as coisas de backof teria um problema, tipo, ele tem teria que vir sempre de uma anterior de custom,

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** não?

**Marcelo Rodrigues (Marcelinho):** não é totalmente orquestrador mesmo.

**Renan Santos:** Então,

**Marcelo Rodrigues (Marcelinho):** E inclusive a gente não criou ainda essas daqui. A gente só tem essa hoje em produção. Na verdade, nem essa a gente tem, né? A gente só tem essa aqui, ó. Incam skip validation. Se ela falar, olha, é necessário,

**Renan Santos:** isso aqui

**Marcelo Rodrigues (Marcelinho):** a gente joga fora se ele precisar. A ideia é que a gente já tem aquelas histórias lá que a gente criou. Então, eh, a ideia, a gente já criou essa daqui e não criou essa.

  
  

### **00:27:01**

  

**Marcelo Rodrigues (Marcelinho):** Então, essas duas aqui, a gente precisa criar uma história. Vou criar uma tesque lá no meio daquelas que a gente colocou. Eh,

**Renan Santos:** Tá.

**Marcelo Rodrigues (Marcelinho):** e eu entendo que a gente vai naquela ideia mesmo de depender do refluxo,

**Vinicius Rodrigues:** O que é que

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** É, aqui é o que a gente falou, vai ser a política vai retornar sempre GR zone, sempre vai gerar uma uma tesca de backups agora.

**Marcelo Rodrigues (Marcelinho):** Isso não, mas eu falo da daquela a de refluxo, não, desculpa, a iniciativa de backofice, obrigatoriamente eu vou ter tá de backoffice aqui, né? Aquela entrega, porque a gente tá entregando essa de backoffice, nem isso tá ligado em produção. Hoje a gente não tem essa tela de backoffice.

**Renan Santos:** Isso.

**Marcelo Rodrigues (Marcelinho):** A gente vai esperar essa demanda para poder encaixar tudo,

**Renan Santos:** Ah, sim, sim, sim. É,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** tem que ser tudo junto.

**Marcelo Rodrigues (Marcelinho):** Fechou? Porque eu tinha comentado ali eh até ali, Luiz, ontem que falei: "Ah, acho que talvez até a gente poderia ter uma entrega antes, né? Mas vai ficar ruim porque,

  
  

### **00:27:57**

  

**Marcelo Rodrigues (Marcelinho):** tipo, essa entrega antes seria se esse Autom já provasse, por exemplo, né? que eu nem eu perguntei, só que qual que é o problema? Quando ele descarta o lead, ele joga para esteira anterior e e tem que fazer tudo de novo. Então, imagina um cenário que o cliente chega aqui, ele roda isso daqui e fala: "Não, tá reprovado, mas ele já coletou". Então eu mandei ele coletar, ele subiu o documento à toa, eu vou ter que jogar para anterior, ele vai ter que subir tudo de novo. Então vai ficar ruim essa experiência, né? Como a maioria vai ser, não vai ser aprovada, então é melhor a gente esperar um pouquinho e subir essa parte do backoffice, porque aí sim a gente evita de jogar para este anterior e e bagunçar. É mais para por essa ativação, tá? de funcionalidades que a gente tá

**Luiz Morais:** Eu

**Marcelo Rodrigues (Marcelinho):** fazendo.

**Henrique Luiz Sousa:** Marcelinho, uma dúvida. Mas aí ele não seria reprovado, né?

**Marcelo Rodrigues (Marcelinho):** É que assim, hoje a gente não tem pronta ainda essa de backoffice, a gente não pode inserir essa.

  
  

### **00:28:47**

  

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** tava entendendo, Marcelinho, que tudo iria pro backofice

**Marcelo Rodrigues (Marcelinho):** Não,

**Luiz Morais:** agora.

**Marcelo Rodrigues (Marcelinho):** então é que a gente não tem backoffice ainda,

**Henrique Luiz Sousa:** É.

**Marcelo Rodrigues (Marcelinho):** entendeu? Momento zero agora, hoje a gente não tem a tela de backoffice pronta,

**Henrique Luiz Sousa:** Ah, tá.

**Marcelo Rodrigues (Marcelinho):** entendeu?

**Henrique Luiz Sousa:** A ideia era que se quem já fosse aprovado pudesse seguir na na esteira. Entendi.

**Marcelo Rodrigues (Marcelinho):** Isso. De repente a gente, ah,

**Henrique Luiz Sousa:** É,

**Marcelo Rodrigues (Marcelinho):** vamos antecipar e já colocar isse aqui mesmo sem ter o backoffice.

**Henrique Luiz Sousa:** é.

**Marcelo Rodrigues (Marcelinho):** Só que aí gera esse problema aí de

**Henrique Luiz Sousa:** Pelo menos o caminho feliz ali, quem tá bem já podia avançar, né? Pode crer.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Henrique Luiz Sousa:** É. Não,

**Marcelo Rodrigues (Marcelinho):** A gente deixaria de rejeitar,

**Henrique Luiz Sousa:** não vai rolar.

**Marcelo Rodrigues (Marcelinho):** né? Só que ainda, só que se isso se fosse a maioria dos aprovados, né?

  
  

### **00:29:20**

  

**Marcelo Rodrigues (Marcelinho):** Mas como não é melhor deixar assim.

**Henrique Luiz Sousa:** Eh,

**Marcelo Rodrigues (Marcelinho):** Então vamos segurar para entregar do backf.

**Henrique Luiz Sousa:** é, eh,

**Renan Santos:** É, a ordem tem que ser inversa ali,

**Henrique Luiz Sousa:** porque eu

**Renan Santos:** né? Tem que ter o BCOS primeiro para daí ter o automático aqui.

**Henrique Luiz Sousa:** eh é só só para dar um pouquinho de

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renan Santos:** M.

**Henrique Luiz Sousa:** contexto. Por que que a gente não pode aprovar ninguém ainda? Porque a gente não tem o OCR, tá? Então, a validação que a que a Verify Doc faz é de fraude no documento, né? Mas o a pessoa podia chegar, por exemplo, num comprovante de de renda e subir lá um sei lá, um boleto do filho da da escola do filho e sem o OCR a gente não consegue garantir que é um comprovante de renda,

**Gustavo Akira Uekita:** Sì.

**Henrique Luiz Sousa:** né? Aí isso geraria brechas. Então por isso deriva para alguém analisar.

**Marcelo Rodrigues (Marcelinho):** Ah, fechou. Então, eh, aí é que tem muita entrega, né,

**Henrique Luiz Sousa:** Угу.

  
  

### **00:30:13**

  

**Marcelo Rodrigues (Marcelinho):** em parelo. A gente tem essa parte do backofice, a gente tem depois o refluxo. Então, na verdade o refluxo não depende disso. Tipo, isso aqui não depende do refluxo, na verdade depende só da tarefa de backfice,

**Luiz Morais:** Agora, Matelão, me tire uma dúvida.

**Marcelo Rodrigues (Marcelinho):** né?

**Luiz Morais:** você falou que não tem essa parte do backoffice ainda.

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** A parte do backoffice, eu e o Cova estamos eh nós estamos criando a parte de visualizar os documentos que são imputados pela injectão e de aprovar.

**Vinicius Rodrigues:** Eu

**Luiz Morais:** Eh, qual parte do backofice se você se refere? Não seria essa?

**Marcelo Rodrigues (Marcelinho):** Isso seria essa. A gente precisa finalizar essa daí para depois conseguir ativar a funcionalidade que já tava

**Luiz Morais:** Seria

**Marcelo Rodrigues (Marcelinho):** esperando aqui no no orquestrador. Hoje tem como se fosse uma fiture flag desligada, né?

**Vinicius Rodrigues:** isso, mas talvez as coisas vão casar, né? Quando a gente tiver finalizando essa essa nova integração aqui,

**Marcelo Rodrigues (Marcelinho):** É,

  
  

### **00:30:59**

  

**Vinicius Rodrigues:** ele já vão estar finalizando o backoffice.

**Luiz Morais:** isso.

**Marcelo Rodrigues (Marcelinho):** exato.

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** Não, mas é só essa a premissa assim que a gente precisa terminar isso daqui,

**Vinicius Rodrigues:** sim,

**Marcelo Rodrigues (Marcelinho):** né, antes de

**Vinicius Rodrigues:** ara não dá para ser parcial, né? Tipo, é agora é tudo ou

**Luiz Morais:** É,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Luiz Morais:** ontem nós avançamos bastante,

**Vinicius Rodrigues:** nada.

**Luiz Morais:** inclusive eu já consegui fazer os três casos de teste de aprovar, reprovar, rependenciar. Tem coincidentemente três ajustes aqui, mas se fluir bem assim,

**Marcelo Rodrigues (Marcelinho):** Угуm.

**Luiz Morais:** acredito que até o final do dia essa parte de aprovar, reprovar e beneciar já encerro ela. E o Alcova tá avançado também na parte de exibir os documentos que vem de lá.

**Vinicius Rodrigues:** Dito isso, ô Renan, essa grande discussão que tinha ali na trad isso era bloque ou não. Eh, a gente então agora concordou que é um bloque, né? para para entrega. Não daria para entregar sem essa sem essas duas novas integrações aí da do Certa e da

  
  

### **00:31:55**

  

**Renan Santos:** Isso é, é que o Gu falou tipo: "Ah, faz sem por enquanto lá, né?" Mas vocês falaram que não,

**Vinicius Rodrigues:** política.

**Renan Santos:** não dá para fazer sem por enquanto, vamos fazer já com mesmo que seja zone, igual comentou. Então, acho que vamos puxar essas tesques já vindo na sequência ali mesmo antes das outras dos outros itens lá, tá? De de estrutura de pendência e tal.

**Vinicius Rodrigues:** Mhm.

**Renan Santos:** Eh, acho que o Marcelinho, a á coisa do orquestrador ali, então acho que vocês conseguem fazer junto rapidinho ali as tesques adicionais pra gente já implementar, cara. Já dá para implementar em stage mesmo, naquele esqueminha lá do chafegado que o Marcelinho comentou, uma vez que um dos backoffs termina primeiro e e no caso do do dos dois dali, né, na verdade rende rende residência, porque o vistoria não vai ter isso. Eh, quando um deles terminar, acho que o residência tava pronto, vocês falaram, né? Residência já tava mais pronto ali, né? E vai ter o mes esquema, então já dá para testar de residência.

**Henrique Luiz Sousa:** Uhum.

**Renan Santos:** Aí só pegar o contrato lá, Henrique, certinho vocês ali de cada um, né? Imagina vocês vai ser a mesma política pr os dois, vão ser políticas diferentes e tal.

  
  

### **00:32:51**

  

**Renan Santos:** W point tá

**Henrique Luiz Sousa:** É, o o Thiago tá puxando essa parte aqui em Trust, ele já compartilha e eh a gente tá tá

**Renan Santos:** certinho.

**Henrique Luiz Sousa:** fechando essa parte aqui também, né? Acho que hoje já sobe em stage, pelo que o Thiago comentou ali, depois na parte da tarde já sobe o end point e o o moque da de response também, né, Thaago?

**Thiago Lobo Da Silva:** Isso. Essa é a ideia. Grezone,

**Renan Santos:** Boa.

**Thiago Lobo Da Silva:** a gente consegue fazer isso já ter essa

**Vinicius Rodrigues:** Eh, eh, o,

**Henrique Luiz Sousa:** Угу.

**Renan Santos:** Beleza.

**Thiago Lobo Da Silva:** resposta.

**Vinicius Rodrigues:** a resposta da da política vai ser num tópico novo ou é um tópico já preexistente?

**Gustavo Akira Uekita:** préexistente el a resposta que vocês vão vir é do mesmo evento que a gente manda o de análise, só que vai ser um status diferentes, status da vai ter status novos que vai ser a prova de policy, rejected policy e great poicy. Então vai ser bem, vai tá bem descrito no evento que são política.

**Vinicius Rodrigues:** Ah, ah, boa. Ah, legal. A parte vocês que entregam com a política, trata o resultado e manda através desse tópico.

  
  

### **00:33:54**

  

**Gustavo Akira Uekita:** Exato. Vocês não precisam saber nem que bateu em 10,

**Vinicius Rodrigues:** Ótimo.

**Gustavo Akira Uekita:** bateu no em qualquer lugar, vocês só precisam ouvir o evento de trust.

**Vinicius Rodrigues:** Então, legal. Perfeito. Fechou. Então é só mandar pra gente que já dá para adiantar que boa parte da implementação os

**Marcelo Rodrigues (Marcelinho):** Isso é,

**Vinicius Rodrigues:** contratos.

**Marcelo Rodrigues (Marcelinho):** e a gente pode colocar naquele na mesma flag, né? Como não ligou isso?

**Vinicius Rodrigues:** É isso. Você não liga um, não liga nada, né? Exato.

**Marcelo Rodrigues (Marcelinho):** Porque assim, só um detalhe técnico aqui no orquestrador,

**Henrique Luiz Sousa:** M.

**Marcelo Rodrigues (Marcelinho):** depois que a gente ativa aí depois a gente tem que trabalhar com fature flag, porque a gente não pode mudar o que já passou,

**Vinicius Rodrigues:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** que é como se ele rebobinasse, cada vez que ele retoma, ele rebobina, né? E esse rebobinar aí dos leaders que já passaram, a gente só tomar cuidado para ele não pegar versão nova e senão

**Henrique Luiz Sousa:** p\*\*\*\*,

  
  

### **00:34:39**

  

**Thiago Lobo Da Silva:** sentido.

**Marcelo Rodrigues (Marcelinho):** quebra. Fechou?

**Henrique Luiz Sousa:** fechou. Então galera,

**Vinicius Rodrigues:** Só, só um,

**Henrique Luiz Sousa:** valeu

**Vinicius Rodrigues:** só um ponto, só um, um detalhe. A gente tá, é porque a gente tá falando sobre prazo de entregar renda de residência já, talvez acho que no fim da semana que vem, dia 6, não sei. Eh, então residência tá tá bem OK. Eu já inclusive já consegui fazer os testes, submeter os arquivos, funcionou super bem. Eh, agora sobre o de renda, o apesar do componente ser o mesmo, por baixo dos panos, tem uma tem algumas diferenças ali, né? Eh, como que renda já tá tá tá já tá já tá bem avançada, já tem já tem pelo menos o tipo ali de documento aceito que eu posso configurar aqui do nosso

**Gustavo Akira Uekita:** do back stream já tá pronto.

**Vinicius Rodrigues:** lado.

**Gustavo Akira Uekita:** Você já pode criar uma injeção com salary slip. Depois eu te mando certinho o enum. É só o front end que ainda não tá pronto,

**Vinicius Rodrigues:** Legal,

**Gustavo Akira Uekita:** que a gente ainda tá fazendo algumas modificações, mas na parte back você já pode começar a integrar.

**Vinicius Rodrigues:** ô. Perfeito, fechou.

**Gustavo Akira Uekita:** Ja.

**Henrique Luiz Sousa:** Boa. Beleza. Então, pessoal, eh o a gente a gente tá com o invite da daily de vocês também. Então, batemos mais um papo ali.

**Vinicius Rodrigues:** Boa.

**Renan Santos:** É, o o o Ronaldo pediu,

**Henrique Luiz Sousa:** Valeu.

**Vinicius Rodrigues:** Ja.

**Renan Santos:** né, pra gente fazer junta dele por um por uns tempos aí. Então a gente pode eh eu não vou para dele agora ali,

**Henrique Luiz Sousa:** Boa.

**Renan Santos:** mas se quiserem acertar alguma coisa e depois a gente vê quando quando parada aí se ficar muito cheio. Eu falei pro falei beleza, mas talvez tem que aumentar um tempo, só um pouco que a gente já demora um pouco na dele,

**Henrique Luiz Sousa:** Boa.

**Renan Santos:** então para caber todo mundo ali, dá um aumentar um pouquinho o tempo.

**Henrique Luiz Sousa:** Tranquilo.

**Renan Santos:** Boa.

**Vinicius Rodrigues:** Vamos lá então.

**Renan Santos:** Valeu, pessoal. Começa.

**Henrique Luiz Sousa:** Valeu,

**Vinicius Rodrigues:** Deixa eu mais.

**Henrique Luiz Sousa:** gente.

**Thiago Lobo Da Silva:** Valeu, No.

**Luiz Morais:** Valeu, pessoal.

  
  

### **A transcrição foi encerrada após 00:36:27**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr