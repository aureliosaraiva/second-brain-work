# ð Observações  

 24 de mar. de 2026

## Contracts x Components - Passagem de Conhecimento

Convidados [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Ktlo](mailto:core-components-ktlo@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [Contracts x Components - Passagem de Conhecimento](https://www.google.com/calendar/event?eid=MmQwMDczczJsa2cyZWRoYXY1czlvMnNoZjggaGVucmlxdWUuc291c2FAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.nd0x58ouxk2q) 

  

### Resumo

O repasse detalhado do Sistema de Gerenciamento de Assinaturas e do fluxo de consignado concentrou-se na arquitetura de componentes envolvidos e no processo de ativação do contrato via SCD.  
  
**Frentes de Contratos e Foco**  
A área de contratos gerencia 3 frentes em produção: consignado, registro de produtos bancários, e auto equity, com foco na discussão do fluxo de consignado. O fluxo envolve SGM Contracts, Templator e PDF Generator, sendo o Contracts na infraestrutura SCD, atuando como bancarizador para desembolso.  
  
**Fluxo de Criação e Assinatura**  
O processo começa com a solicitação da BU para criar um contrato, consultando plataformas de análise de crédito e de parcelas. O SGM, como ACL para ClickSign, gerencia a requisição de assinatura, usando o Templator e o PDF Generator para criar documentos por meio de SQS.  
  
**Ativação de Contrato e Recálculo**  
Eventos de webhook do ClickSign são enviados ao Contracts via Kafka para solicitar a ativação do contrato à SCD. A ativação no Contracts requer um recálculo do plano de parcelas devido ao IOF regressivo, afetado pelo tempo decorrido até a assinatura.

### Detalhes

  - **Repasse de Contexto e Apresentações Iniciais**: A reunião começou com saudações e a confirmação de que os participantes (Natan Rodrigues De Oliveira, Gabriel Da Costa Alves Junior, Samuel Cezar Da Silva Chagas, Henrique Luiz Sousa, Renata Dias Batista e Lucas Souza) estavam presentes, incluindo aqueles que já haviam interagido anteriormente, como Gabriel Da Costa Alves Junior e Natan Rodrigues De Oliveira ([00:00:00](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.8z9bksil4avp)). O objetivo da reunião foi estabelecido como o repasse do Sistema de Gerenciamento de Assinaturas (SGM) e do fluxo de consignados, que Natan Rodrigues De Oliveira se preparou para apresentar usando um desenho de componentes ([00:03:21](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.d3qc4kb3kha1)).
  - **Frentes Atuais de Contratos e Foco no Consignado**: Natan Rodrigues De Oliveira explicou que a área de contratos lida com três frentes em produção: consignado (com \*endpoint\* e fluxo específicos), outros produtos originados por bancos que requerem apenas registro, e contratos de \*auto equity\* ligados ao cliente ouro ([00:04:40](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.g5dumrri9en2)). Foi decidido que o foco da discussão seria o consignado, já que é o fluxo que a equipe começará a analisar, apesar de este também passar pelo SGM ([00:03:21](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.d3qc4kb3kha1)).
  - **Componentes e Arquitetura Envolvidos no Fluxo**: O fluxo envolve o SGM Contracts, o Templator e o PDF Generator, sendo este último responsável por gerar o PDF a partir do HTML fornecido. Embora o Contracts esteja na infraestrutura da SCD, ele é considerado um componente da Fintec, uma distinção importante para separar as responsabilidades e considerar o futuro processamento de contratos de \*home\* ([00:05:52](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.2z155o1rg96t)). A SCD é o bancarizador, responsável por realizar o desembolso e a alienação de garantias ([00:31:01](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.olymlgau9d05)).
  - **Processo de Criação e Confecção de Contratos**: O processo começa quando a BU solicita a criação de um contrato, que envolve a consulta a diversas plataformas (como \*pr sim\* para plano de parcelas e \*decision\* para análise de crédito) para confeccionar o contrato com base nas informações da proposta de crédito ([00:07:07](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.hxth7sgah98k)) ([00:14:03](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.26c29kdlwjss)). Após a confecção bem-sucedida, o Microfrontend (MFE) do Contracts é usado para a revisão e, em seguida, solicita a assinatura do contrato ([00:07:07](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.hxth7sgah98k)) ([00:33:18](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.j8pz8d9xjldz)).
  - **Gerenciamento de Assinaturas e Documentos**: O SGM funciona como uma camada \*Anti-Corruption Layer\* (ACL) para a comunicação com o provedor de assinaturas (\*ClickSign\* atualmente), e não é o gerente do ciclo de vida da assinatura, que é tratado dentro do Contracts ([00:08:33](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.zcuy1uh7nxj1)). Um contrato pode ter vários documentos para assinatura (como o CCB, débito em conta e seguro prestamista), que são agrupados em um "envelope" ([00:12:04](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.h63paoyrzpd9)).
  - **Fluxo de Geração de Documentos e Comunicação com ClickSign**: O Contracts envia a requisição de assinatura ao SGM, que utiliza o Templator para renderizar o HTML e o PDF Generator para criar o PDF ([00:08:33](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.zcuy1uh7nxj1)). O SGM carrega o PDF no S3 para registrar o documento enviado ao cliente e, em seguida, envia o documento e os signatários para o \*ClickSign\* ([00:09:51](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.btdk24vhzbca)) ([00:16:29](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.n85qf2my7cmf)). A comunicação entre os passos do SGM (como criação de documentos, renderização e envio) é feita por meio de SQS, e problemas em produção, como o cliente não receber o documento, são frequentemente resolvidos com a reexecução da DLQ ([00:15:18](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.65zqe6a5b9sw)).
  - **Resposta de Eventos e Ativação do Contrato**: Eventos da \*ClickSign\* (como a assinatura concluída ou a expiração do prazo) são retornados ao SGM via \*webhook\* e publicados em um tópico Kafka, que é consumido pelo Contracts ([00:10:59](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.ayzp6rq94ahh)) ([00:13:06](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.53c8cb5hqhsl)). Após a assinatura ser realizada com sucesso, o Contracts se comunica com a SCD, enviando o documento assinado e solicitando o pagamento, o que aciona a esteira de análise de contrato da SCD ([00:10:59](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.ayzp6rq94ahh)) ([00:17:41](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.u9v8alx5qqrr)).
  - **Recálculo de Parcelas e Finalização do Processo**: Após a SCD ativar o contrato, o Contracts na Fintec também o ativa, o que inclui um recálculo do plano de parcelas devido ao IOF, que é um imposto regressivo afetado pelo tempo decorrido até a assinatura. Essa diferença de dias no acesso aos recursos do cliente exige um ajuste no IOF e, consequentemente, no recálculo das parcelas ([00:17:41](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.u9v8alx5qqrr)) ([00:32:13](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.7h43x07hiilj)). O processo é finalizado com a atualização de informações na Data Prev e o envio para a FINOPS ([00:18:59](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.i9oozctptds4)).
  - **Ferramentas e Problemas Comuns em Produção**: Para análise, a equipe utiliza o Metabase para obter uma visão em tempo real dos contratos e seus \*status\* ([00:18:59](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.i9oozctptds4)). Natan Rodrigues De Oliveira explicou que erros comuns envolvem a falha na busca de informações nas políticas (como dados do PJ para averbação do salário), o que impede a continuidade do processo ([00:25:58](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.4csqednc39hl)) ([00:28:23](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.3ql1syap9y1t)). Quando há falha em uma política, o procedimento atual exige que a BU solicite ao cliente a reexecução de toda a esteira, pois o Contracts não consegue retentar a execução da política ([00:29:54](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.9muqrsudnaf8)) ([00:36:36](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.3mh7pdw2xqnh)).
  - **Estruturas de Acesso e Documentação**: Foi destacado que o Contracts e o Templator estão hospedados em contas separadas do DataDog e que a infraestrutura da SCD é totalmente apartada, exigindo acessos separados a GitHub, DataDog, AWS e, possivelmente, a VPN da SCD ([00:27:11](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.awhsdkzbh3qs)) ([00:40:23](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.snnczk7cii0d)). Natan Rodrigues De Oliveira se comprometeu a compartilhar uma lista de acessos necessários para Samuel Cezar Da Silva Chagas, Lucas Souza, Gabriel Da Costa Alves Junior e Henrique Luiz Sousa na manhã seguinte ([00:42:16](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.8th43fjwkvou)).
  - **Próximos Passos e Suporte Contínuo**: A equipe concordou que seria válido executar um \*pull request\* (PR) nos chamados em aberto no \*board\* de componentes, com o apoio de Natan Rodrigues De Oliveira, como forma de aprendizado inicial. Foi enfatizado que Natan Rodrigues De Oliveira estaria disponível para suporte, dada a mudança de contexto para a equipe ([00:43:03](https://docs.google.com/document/d/1yoLioncC8o4uCyhy_V_2KAQmnQzyJfTEt1EGdbNbYGg/edit?ouid=108913238464406425154#heading=h.88pgivcbj1i9)).

### Próximas etapas sugeridas

  - Natan Rodrigues De Oliveira irá pegar e compartilhar com Samuel Cezar Da Silva Chagas, Lucas Souza, Gabriel Da Costa Alves Junior e Henrique Luiz Sousa as requisições de acesso necessárias (GitHub, DataDog, AWS, VPN da SCD) até amanhã cedo.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=hOL6VYCcaXCWl3FQnV9aDxIWOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 24 de mar. de 2026

## Contracts x Components - Passagem de Conhecimento - Transcrição

### 00:00:00

   
**Samuel Cezar Da Silva Chagas:** E aí, Gabriel?  
**Gabriel Da Costa Alves Junior:** E  
**Samuel Cezar Da Silva Chagas:** Boa tarde.  
**Gabriel Da Costa Alves Junior:** aí,  
**Samuel Cezar Da Silva Chagas:** Acabou que eu te perguntei, depois eu pensei, né? Era mais fácil ali eu ir no Data Dog e buscar aqueles doc IDs ali também,  
**Gabriel Da Costa Alves Junior:** também pode ser.  
**Samuel Cezar Da Silva Chagas:** né?  
**Natan Rodrigues De Oliveira:** Opa, boa tarde, pessoal.  
**Gabriel Da Costa Alves Junior:** Boa tarde,  
**Samuel Cezar Da Silva Chagas:** Boa tarde.  
**Henrique Luiz Sousa:** E aí, cavaleheiros?  
**Samuel Cezar Da Silva Chagas:** Beleza.  
**Henrique Luiz Sousa:** Boa  
**Samuel Cezar Da Silva Chagas:** Boa  
**Henrique Luiz Sousa:** tarde.  
**Samuel Cezar Da Silva Chagas:** tarde  
**Henrique Luiz Sousa:** Será que o Lucas vem também?  
**Samuel Cezar Da Silva Chagas:** não sei, hein. Ele respondeu, ele deu algum aceite.  
**Henrique Luiz Sousa:** Hum.  
**Renata Dias Batista:** Boa tarde, gente.  
**Henrique Luiz Sousa:** Boa tarde,  
**Samuel Cezar Da Silva Chagas:** Boa tarde,  
**Natan Rodrigues De Oliveira:** Tarde.  
**Henrique Luiz Sousa:** Vocês, Gabriel e Natan, vocês já tiveram alguma oportunidade de interagir na durante algum tempo? Não acreditas ou primeiro contato?  
   
 

### 00:02:27

   
**Natan Rodrigues De Oliveira:** Não. Sim, sim. Eh, já trocamos umas mensagens, né,  
**Gabriel Da Costa Alves Junior:** É,  
**Natan Rodrigues De Oliveira:** Gabriel?  
**Gabriel Da Costa Alves Junior:** algumas mensagens, algumas trades aí, algumas algumas dúvidas.  
**Natan Rodrigues De Oliveira:** Samuel também. Samuel também. Cheguei a falar também.  
**Samuel Cezar Da Silva Chagas:** Sim,  
**Henrique Luiz Sousa:** Ah, legal.  
**Samuel Cezar Da Silva Chagas:** recente, né, Natã? F, foi semana  
**Henrique Luiz Sousa:** Ah,  
**Natan Rodrigues De Oliveira:** É.  
**Henrique Luiz Sousa:** é, pode crer,  
**Samuel Cezar Da Silva Chagas:** passada.  
**Henrique Luiz Sousa:** cara. Sm, né? A gente mexeu lá em zero account. Pode crer.  
**Samuel Cezar Da Silva Chagas:** Oi.  
**Natan Rodrigues De Oliveira:** Pera aí, gente, rapidão.  
**Henrique Luiz Sousa:** Fala Lucas.  
**Samuel Cezar Da Silva Chagas:** E aí,  
**Lucas Souza:** Tarde.  
**Samuel Cezar Da Silva Chagas:** Lucas?  
**Lucas Souza:** Tô de intruso.  
**Henrique Luiz Sousa:** Tarde. Tá em casa. Intruso não. Boa. Do lado de components já tá todo mundo aqui.  
   
 

### 00:03:21

   
**Henrique Luiz Sousa:** Se você quiser já começar, Natã.  
**Natan Rodrigues De Oliveira:** Beleza. Bom, gente, eu tô vendo que o que o Gemini tá fazendo as notas aqui, então vou deixar assim. Aí vocês podem ver depois, né? Rever pelas notas. Eh, beleza. O objetivo aqui é fazer o repasse, né? Tanto do SGM quanto do fluxo de consignados. Certo, Henrique? Beleza. Eh, então fechou. É, a gente pode reduzir então para consignado, porque consignado passa pelo SGM também. Auto equity ligado cliente ouro ali que tá começando a passar agora, só que aí segue a mesma coisa, tá? Eh, eu vou apresentar aqui a tela, pessoal, e aí a gente vai a gente vai se falando aqui para um desenho que eu tenho. Eu fiz esse desenho aqui muito para poder repassar contexto pro pessoal atual de contracts. Aí eu vou aproveitar dele. Beleza? Vocês estão vendo minha tela? Qualquer coisa só me interromper, tá? Então tá gente, aqui aqui no contracts é importante comentar, apesar da gente tá falando só de consignado basicamente, né, porque é o fluxo que vocês vão começar a olhar.  
   
 

### 00:04:40

   
**Natan Rodrigues De Oliveira:** Eh, a gente tem basicamente três frentes, tá? que agora em produção, que é o do consignado, é um end point específico para ele, um fluxo, um fluxo específico para ele. A gente tem outros produtos que também entram aqui dentro de casa, mas que eles são originados já eh diretamente pelo banquinho. O banquinho só manda para cá pra gente poder fazer um um certo registro, tá? a gente não lida com ciclo de vida em nenhum momento desses contratos aqui. Então, estamos falando de a R esteira legada para outros perfis que não seja perfil ouro, eh, perdão, autofim, antecipo, tá? Esses contratos eles aparecem aqui, mas a gente praticamente nem olha para eles, tá? Eh, e aí a responsabilidade do contracts para esses contratos aqui é basicamente recálculo de parcelas que a gente também faz aqui dentro de casa, tá? Eh, isso isso ocorre durante a ativação do contrato, ou seja, quando a gente faz um pagamento pro contrato lá do lado da SCD, a SCD retorna falando que o contrato foi ativado e a gente tem esse recálculo de parcelas aqui, tá? Mas é basicamente isso, a gente pode focar no consignado.  
   
 

### 00:05:52

   
**Natan Rodrigues De Oliveira:** Então, eh, eu falei que eu ia atualizar esse desenho, eu acabei não atualizando. Eu eh deixei só com as caixinhas e com setas simples aqui mesmo. Mas a ideia é ter uma visão nível dois e nível três ali do do C4, pra gente tanto falar dos componentes quanto adentrar um pouco mais no código, tá? E o fluxo ali do que de fato acontece. Então, eh, vocês vão estar lidando basicamente com SGM Contracts, mas aqui também tem templator e também tem um outro cara que ele é da Fintec. Eu vou deixar ele até um pouquinho menor porque eu não tinha falado dele, que é o PDF generator. É quem de fato vai gerar o PDF dado, o HTML que as BU enviam pra gente, né? Mandar esse cara para cá. Beleza? Então, eu deixei esses caras aqui no centro, tá? O SGM, o Contracts do lado da Fintec, apesar do contracts estar na infraestrutura da SCD, a gente entende ele como um componente ali da Fintec, Creditas Fintec, tá? pra gente poder apartar o que que é SCD, o que que é fintec, até porque no futuro vai começar a passar contratos de home aqui dentro e aí a home a gente pode jogar para outro SCD, como acontece hoje.  
   
 

### 00:07:07

   
**Natan Rodrigues De Oliveira:** Por isso que a gente coloca essa visão de fintec. Eh, a ABU eu coloquei muito externo, mas muito por conta do da interface com o usuário final ali, né? Então, a gente vai tá para os usuários lá no mundo externo. O que que acontece? Eh, quando o a BU solicita a criação do contrato pra gente já na no nos finalmentes da esteira ali de originação, é uma das últimas telas que a gente tem pro contrax, que o cliente interage, tá? a BU que faz essa solicitação de criação de contrato. Para criar o contrato, basicamente, a gente bate nas plataformas aqui dentro de casa, eh, para pegar as informações referentes àquela proposta de de operação de crédito, né, aquela proposta de empréstimo. Então a gente bate em pr sim para pegar plano de parcelas, a gente vai lá pra decision para pegar também análise de crédito que foi feita, a gente consulta algumas políticas, a gente roda política de assinatura, a gente consulta algumas coisas para poder confeccionar esse contrato. Então quando a BU pede a solicitação de criação, a gente tem aqui a a gente tem aqui a fase de confeccionar, né, de gerar o contrato, tá? Após a a geração com sucesso desse contrato, quando a gente bate em todas as plataformas e pega todas as informações que a gente precisa, o nosso microfrontend aí é um microfrontendente do contracts ali próprio nosso, né?  
   
 

### 00:08:33

   
**Natan Rodrigues De Oliveira:** Faz a solicitação de assinatura, tá? O contracts recebe esse cara. Aqui dentro de casa, a gente tem ali alguns documentos para para lidar com essas assinaturas. Documentos que eu digo é do mongo, tá? Eh, para o contrix a gente lida com o Mongo DB. Eu tô obrigando pra gente fazer a essa essa migração pro postgre ali pro SQL, tá? Vai rolar, mas não por agora. Eh, então a gente lida com a assinatura aqui dentro aqui dentro do contracts, tá? O SGM, apesar dele ter esse nome de eh manager, né, de eh gerente ou gerenciador de assinaturas, ele não é de fato quem gerencia o ciclo. Ele é só basicamente uma camada de ACL ali, uma camada anticorrupção para comunicação com o provider, que no caso hoje é click, tá? Então dentro do contex que a gente tem a visão da assinatura, quais são os documentos, quais foram as informações utilizadas para aqueles documentos e por aí vai. Beleza? Eh, assim que manda, a gente manda a requição pro SGM, tem a configura, tem a configuração, perdão, tem a comunicação com a Click, mas antes de mover para Click Sign, a gente passa por dois eh dois serviços também que são sob nosso escopo aqui, que é o templator e o PDF generator.  
   
 

### 00:09:51

   
**Natan Rodrigues De Oliveira:** O templator ele vai fazer a renderização, transformar ali o HTML numa string que esse cara entende. Depois a gente manda para esse cara que de fato transforma em PDF. Beleza? Eh, com o PDF em mãos, o o SGM sobe para pro S3 pra gente gravar aqui dentro de casa qual foi o documento enviado ao cliente. Então, a gente tem essa essa visibilidade, né? Caso alguém pergunte, caso alguém questione alguma coisa, se a BU retorna falando: "Ah, houve um erro em tal lugar lá no documento, a gente consegue ver o documento que foi de fato enviado pro cliente, tá? Isso é um ponto importante também de se mencionar. Eh, com isso a gente manda para Click Sign documento a documento e também os signers, né, que são as pessoas que vão assinar esses documentos, tá? Os assinadores, né? E aí a ClickSign, a cada evento que acontece lá eh lá do lado deles, né? Se eles criaram esses documentos, esses esse envelope com os documentos, se ele enviou pro cliente, se o cliente assinou ou até mesmo se o cliente não assinou e expirou eh a a data limite de assinatura para esses documentos.  
   
 

### 00:10:59

   
**Natan Rodrigues De Oliveira:** Eles retornam pra gente via web hook, tá? A gente tem um web Hook aqui no SGM, a gente escuta esses eventos da ClickSign. O SGM, por sua vez, manda pro Cafka para um tópico que a gente tem lá, que é consumido pelo Contracts, tá? Então, esses eventos vêm via Cafca e a gente reage a esses eventos da ClickSign, seja uma reação de assinatura pendente. No caso do consignado, a gente não lida muito com essa reação, né? a gente lida mais com a assinatura de fato concluída. Então, quando a assinatura foi feita, realizada pelo cliente, aí sim que a gente tem essa perninha aqui para se comunicar com a SCD, porque aí a gente manda para lá assinatura, a gente manda o próprio documento em si, né, via multifile lá, a gente manda o documento para eles salvarem lá do lado deles. Aqui do nosso lado também a gente consegue, a gente registra em S3, né, o documento que foi assinado pro cliente. Então, a gente tem as duas vias, né? A via que a gente mandou antes do cliente assinar e a via pós assinatura do cliente, tudo aqui no S3.  
   
 

### 00:12:04

   
**Natan Rodrigues De Oliveira:** Beleza? Essa esse é o overview, tá, do dos componentes que estão envolvido aí na criação do contrato e gerenciamento de assinatura. Até aqui alguma pergunta, algum questionamento?  
**Gabriel Da Costa Alves Junior:** Tem uma,  
**Natan Rodrigues De Oliveira:** Beleza,  
**Gabriel Da Costa Alves Junior:** só uma dúvida rapidinho.  
**Natan Rodrigues De Oliveira:** manda aí, Gabriel.  
**Gabriel Da Costa Alves Junior:** Eh, uma proposta ela gera mais de um contrato para assinar? Você usou o plural algumas vezes do do que envia do SGM pro  
**Natan Rodrigues De Oliveira:** Sim. Eh,  
**Gabriel Da Costa Alves Junior:** click?  
**Natan Rodrigues De Oliveira:** só para só pra gente ficar com o mesmo com o mesmo com a mesma gramática, né? Com com o mesmo vocabulário. Na verdade, não são contratos, tá? O o contrato ele pode possuir mais de um documento para assinar.  
**Samuel Cezar Da Silva Chagas:** Ja.  
**Gabriel Da Costa Alves Junior:** Ok.  
**Natan Rodrigues De Oliveira:** O contrato por enquanto é um só, né? Se você foi lá no app e pediu ali uma uma antecipa antecipação, não, né? Pediu uma um empréstimo com base no salário, você gera um contrato aqui pra gente, só que nesse contrato pode ter vários documentos, você precisa assinar todos eles, tá?  
   
 

### 00:13:06

   
**Natan Rodrigues De Oliveira:** pro consignado, a gente lida aí com dois ou três, eh, um que é a própria CCB, o documento que formaliza ali a operação de crédito, o segundo que é o débito em conta para você habilitar eh o habilitar o débito automático lá no seu salário, tá? E o terceiro é caso o cliente opte por um seguro prestamista. Então, a gente lida com com eh com o que a gente chama aqui dentro de casa de envelope. Então, a gente tem um envelope de documentos para cada contrato. Beleza?  
**Gabriel Da Costa Alves Junior:** Perfeito.  
**Natan Rodrigues De Oliveira:** Alguém levantou a mão.  
**Samuel Cezar Da Silva Chagas:** Nathan,  
**Natan Rodrigues De Oliveira:** Manda  
**Samuel Cezar Da Silva Chagas:** é só para ver se eu entendi bem aquele fluxo.  
**Natan Rodrigues De Oliveira:** aí.  
**Samuel Cezar Da Silva Chagas:** Depois que o SGM manda para Click Sign, vocês têm um webhook dentro do SGM que vai escutar ali a devolutiva do Click Sign. E a partir disso vocês vão publicar em um CFCA que Contra vai tá escutando.  
**Natan Rodrigues De Oliveira:** Isso aí.  
**Samuel Cezar Da Silva Chagas:** Ah, tá beleza.  
**Natan Rodrigues De Oliveira:** Exatamente.  
   
 

### 00:14:03

   
**Natan Rodrigues De Oliveira:** Beleza. Fechou, gente. Então,  
**Samuel Cezar Da Silva Chagas:** No.  
**Natan Rodrigues De Oliveira:** para essa visão de contêiners aqui, a gente pode passar. Agora a gente tem uma visão de componentes, tá? Eu posso falar agora um pouco mais detalhado, falar das classes, dos problemas que a gente geralmente tem em produção, eh, e até dar uma visão para vocês, né, de como a gente pode lidar com com causa raiz aqui, com solução de causa raiz. Beleza? Ah, só um ponto importante aqui, o banco do SGM é postb, então a gente lida com esses dois com essas duas tecnologias, tá? Beleza? Então, novamente, né, eu vou repassar tudo que eu falei agora, só que olhando mais para dentro do código ali para pra gente conseguir gravar certinho. Eh, então, novamente, a PU solicita a criação do contrato, a gente passa aqui pela confecção, que a gente chama, basicamente bater nas plataformas acreditas para adquirir algumas informações. Outras informações para o consignado em específico, a gente também recebe via request bar, tá? por exemplo, informação de conta bancária, eu acho que a gente recebe via request bar, coisas desse tipo, mas aqui tem plano de parcelas, score, entre outras políticas, entre outras coisas.  
   
 

### 00:15:18

   
**Natan Rodrigues De Oliveira:** Eh, de maneira assim que assim que o contrato foi confeccionado, a BU também solicita aqui, eh, o ABU, não, o nosso MFE solicita assinatura. Aí a gente vai por essa, por essa por esse caminho que a gente comentou agora de criar os documentos. A gente vê quais são os documentos envolvidos naquele contrato, se o cliente tem seguro, se o cliente é eh se se o cliente tem seguro ou não, pro caso do consignado. A gente monta um envelope, que é uma abstração que a gente faz aqui, eh, que é um envelope com documentos dentro pro cliente assinar e a gente manda pro SGM. Lá no SGM tem vários passos, tá? Alguém ia falar, alguém quer comentar alguma coisa? Não. Beleza. Lá no SGM a gente tem vários passos que são passos eh sequenciais, né, que a gente fala aqui. Toda essa comunicação entre esse espaço se dá pela pelo SQS. Então, inclusive, alguns alguns dos problemas eh que a gente tem em produção, geralmente o cliente eh viu aquela tela de assinatura que ele tem que ir pro e-mail dele para de fato assinar os documentos, só que ele não recebe, né?  
   
 

### 00:16:29

   
**Natan Rodrigues De Oliveira:** Ele não recebeu esse documento. Geralmente é porque ficou deu algum erro aqui durante esses passos e ficou ali num em uma em uma DLQ. Aí geralmente o que a gente faz é só reexecutar a DLQ, tá? redirecionar as mensagens paraa fila padrão e aí 100% das vezes resolve o caso. Beleza? Então a gente cria os documentos em banco, depois dos documentos em banco, a gente renderiza, né? Manda pro templator, manda pro PDF generator. Eh, depois disso a gente salva no S3, manda para Click Sign, a gente cria os signers lá na Click Sign. Como a gente tá na V1, a gente tem que fazer todo esse passo. Quando a gente migrar paraa V3, vai ser uma vai ser uma abstração um pouco mais direta, né? Então a gente manda cada arquivo, cada documento para Click Sign, manda o signers, a gente faz o assigners, né? A gente os signers com os documentos que a gente enviou e depois a gente notifica essas pessoas que vão, que precisam assinar. No caso do consignado em específico, geralmente é só a pessoa que vai receber mesmo, que que propôs, né, o proposer, que também é o que a gente chama de de beneficiary, que é a pessoa que vai receber esse desembolso.  
   
 

### 00:17:41

   
**Natan Rodrigues De Oliveira:** Depois que a gente notificou o signers, a gente fica escutando a atualização ali via web hook da Click Sign. Eh, toda atualização que a gente recebe, a gente manda pro Cafca, pro Contra poder reagir para o caso do consignado em específico. Eh, é apenas o processo de assinatura realizado com sucesso, porque a gente manda para SCD, né? E assim que a gente manda para SCD essa assinatura realizada, a gente também já solicita o pagamento, porque isso tga a esteira deles de análise de contrato e tudo mais, tá? Então isso aqui vai para SCD. SC CD tem uma comunicação com a gente aqui via SQS para falar que o contrato foi atualizado. Também tem uma perninha aqui, mas isso aqui não usa muito pro pro consignado, mais para alto, tá? Porque às vezes você pode ter uma atualização de conta que o beneficiário vai receber. Então, por exemplo, o contrato de autofim, que são que o cujo o beneficiário eh geralmente são eh geralmente são concessionárias, né? Então a gente pede pra concessionária poder assinar, tudo mais. E aí tem o fluxo da ativação do contrato em si, tá? Depois que o a SCD faz o pagamento e ativa o contrato, a gente tem que ativar esse contrato aqui do lado da Fintec.  
   
 

### 00:18:59

   
**Natan Rodrigues De Oliveira:** Então a gente busca rating, né? A gente também faz o recálculo do plano de parcelas de acordo com o IOF. Esse daqui é um dos pontos que no passado dava bastante problema, mas a gente conseguiu uma solução um pouco mais definitiva. Dificilmente dá. Faz muito, muito tempo que eu não vejo problemas desse tipo. E aí para o caso do consignado em específico também, né? Eh, depois da atualização, quer dizer, depois da ativação do contrato e recálculo do plano de parcelas, a gente atualiza na data prévia algumas informações como inclusão dos documentos da pessoa, né, do do trabalhador e também a atualização da parcela caso tenha tido algum recálculo, né, alguma diferença no recálculo do plano de parcelas e depois a gente manda para FINOPS, tá? É isso que a gente faz. Beleza, gente? uma uma forma um pouco mais detalhada aqui para vocês. Depois eu posso compartilhar esse draw IO para vocês irem consultando, tá? Aí mostrando aqui na prática, eh vocês podem pedir acesso ao ao Metabase aqui também, tá? Porque as nossas bases estão lá, a gente tem uma visão, uma uma visão real time dos contratos que chegam aqui, tá?  
   
 

### 00:20:12

   
**Natan Rodrigues De Oliveira:** Isso é interessante. Então, por exemplo, aqui eu tô fazendo uma busca de um contrato para eu pegar as informações dele, né? Mas no caso aqui da assinatura, novamente, eu tô em BSP Contracts. Por quê? Porque é o BSP Contracts que tem o ciclo de vida total. O SGM ele só é um ACL mesmo, tá? Para comunicação com o provider. Então eu coloquei aqui, eu quero eu quero a assinatura do contrato tal. Ele já me retornou aqui. Aqui eu tenho algumas alguns IDs que é importante falar depois. E aqui eu tenho os documentos que o que o contracts vai gerenciar. Então eu tenho um documento do tipo CCB, tá? Aqui tá o template dele. Aqui tão as informações que inclusive a gente buscou nas nas plataformas e a gente enviou essas informações lá pro SGM. Então, caso dê algum problema, não sei, alguém falar que alguma informação tava errada, a gente pode verificar por aqui o que de fato a gente mandou lá pro SGM, tá? Para além do documento salvo lá no S3. Eh, então aqui tem as informações que a gente vai preencher lá no PDF.  
   
 

### 00:21:23

   
**Natan Rodrigues De Oliveira:** Eh, o ISD é a data que foi de fato solicitada a assinatura. Aqui são signers, a pessoa que vai, as pessoas, né, que vão participar da assinatura, no caso do consignado, geralmente é uma pessoa só. E aqui tá o status do documento, no caso tá sign, mas aqui a gente grava também quando foi criado, quando tá pendente a assinatura e por aí vai. Então é por essa tabela mais ou menos que eu vejo como que tão como que estão os status dos documentos assinados pelos clientes. Aqui eu tenho uma visão muito melhor. E aqui a gente tem um referência ID também. Eh, por que eu tô falando desses IDs? Porque eu tenho aqui, posso compartilhar com vocês quando vocês tiverem acesso. Eh, eu tenho uma query que eu já deixo salvo aqui para buscar documentos assinados. Essa query a gente já consegue ver várias informações de quais são os documentos. Eh, tem o número de referência do documento, que foi aquele referencial de que eu mostrei. Tem o número de do envelope, que também a gente usa, e o número eh aqui tá tudo referenci, mas é um pouco bagunçado, mas a gente vai se achando, tá?  
   
 

### 00:22:28

   
**Natan Rodrigues De Oliveira:** E aqui tem o external ID, que é o ID da plataforma enviada pelo cliente, no caso pelo pela BU, tá? Aqui eu tenho algumas coisas também para facilitar. Vamos pegar só um exemplo aqui, o exemplo que tá aberto, por exemplo, eu posso buscar pela LAP, pelo externo ID, né? Aqui eu coloquei BPL porque antes a gente usava BPL. Aí vai aparecer todos os documentos que estão para aquele cliente, né, que foram enviados para aquele cliente. Nesse caso, a gente já vê eh novamente tem um status created aqui, mas tem outro status que que de fato importa, que é o do documento, de fato, ele tá assinado. Aqui a gente tem as URLs, tanto do documento original que foi enviado ao cliente e o documento que foi assinado pelo cliente também. É provider, que é uma informação importante ali para caso a gente precise reprocessar lá do lado da ClickSign, né? a gente, eu precisei fazer isso uma vez em 7 meses, tá? Não é muito, muitas vezes que acontece. Deixa eu ver o que mais é isso. Então, eu busquei pelo BPL, mas eu posso buscar por um documento específico.  
   
 

### 00:23:31

   
**Natan Rodrigues De Oliveira:** Então, se eu quero ver a CCB, porque ali vocês viram, eu não tenho informação de qual documento que é, eu só tenho a o link aqui. Aí para não ficar abrindo link a link, eh, eu quero ver qual documento de fato foi assinado ou não. Eu posso voltar lá no contracts, onde de fato tem a informação completa. Eu pego o referência ID do documento e posso buscar por aqui. Ah, sim. Limpei, limpei. Aí fica um pouco mais direto. Eu sei que esse cara é ACCB, né? Já tá assinado e tudo mais. Para o caso de auto, esse documento aqui, por exemplo, eh, ele tá em aing signature, mas esse aqui é outro fluxo, tá? Eh, a gente tem status melhores aqui. Ele tá em aing signature. Eu sei que o cliente não não vai assinar aqui. Ele foi enviado porque ele tá em aing signature. Aqui o tipo CCB. Cadê? Eu passei aqui status aing signature, tá?  
   
 

### 00:24:41

   
**Natan Rodrigues De Oliveira:** Mas aí eu vou pegar o referência de dele, tá lá em cima, se dá aqui, ó. E aí eu posso ver a CCB dessa desse cliente. Aí a gente vê aqui de fato, tá o Witing Signature, eh quando que foi enviado pro cliente e ã a URL lá no S3. Beleza? Novamente falando de problemas comuns, geralmente quando quando algum documento não é enviado pro cliente, ele fica como created aqui. Deixa eu até ver limpar os filtros aqui e atualizar para ver se tem um exemplo. Aí a gente vê na prática.  
**Samuel Cezar Da Silva Chagas:** Esse metabase dá acesso aos documentos de Prod ali em tempo real. Não tem delay não,  
**Natan Rodrigues De Oliveira:** Não, não,  
**Samuel Cezar Da Silva Chagas:** né?  
**Natan Rodrigues De Oliveira:** tempo real. Tá, aqui eu não vou ter nenhum created, até porque é um processo muito rápido e significa que a gente não tá tendo problema em produção, menos mal. Então aqui eu tenho vários documentos esperando assinatura, vários documentos que já estão assinados. Geralmente quando dá algum problema, ele fica em created, né? Porque é um processo tão rápido que ele vai de created muito rápido para waiting signature.  
   
 

### 00:25:58

   
**Natan Rodrigues De Oliveira:** Então quando você vê que tem um created aqui, pode ser que seja algum problema. E aí geralmente a gente dá um retry ali via DLQ, tá? Deixa eu ver problemas que a gente tem para consignado. Geralmente de consignado, ã, o problema que dá é quando a gente vai buscar política, informações nas políticas, né? Então, por exemplo, política, é, Gabriel tá até balançando a cabeça ali, ele manja. Eh, então, por exemplo, política de contrato, eh, onde a gente tem informações do PJ. O PJ é o é a pessoa é é a empresa que emprega aquele trabalhador e a gente precisa dessas informações justamente para fazer o processo de alienação ou averbação lá do lado da SCD, onde a gente vai de fato registrar lá na data prév que o salário daquele trabalhador eh parte do do do salário daquele trabalhador agora vai ser descontado por conta do processo de empréstimo que ele fez aqui com a gente. Então a gente precisa dessas informações, é obrigatório. Geralmente falha, geralmente não, perdão, algumas vezes falham, né, a busca, as buscas nessa política e aí a gente não consegue pra frente, tá?  
   
 

### 00:27:11

   
**Natan Rodrigues De Oliveira:** Eh, mas é mais isso, tá? E aí com esses erros a gente consegue ver diretamente em prod. Ah, vocês precisam pedir acesso também a a conta da SCD lá da do data data doog, tá? Perdão, porque é lá onde fica hospedado alguns desses serviços aqui que eu comentei, tanto contracts quanto templator e o banquinho também, né, que a gente acaba usando também para fazer uma análise um pouco mais profunda,  
**Henrique Luiz Sousa:** É conta separada. Não  
**Natan Rodrigues De Oliveira:** contas separadas,  
**Henrique Luiz Sousa:** sabia.  
**Samuel Cezar Da Silva Chagas:** T  
**Natan Rodrigues De Oliveira:** são infras totalmente separadas, tá? Aí também para pedir acesso, às vezes vocês vão até precisar pedir acesso também à VPN da própria SCD. Beleza, mas eu repasso tudo que vocês precisarem.  
**Henrique Luiz Sousa:** Boa. Ja.  
**Natan Rodrigues De Oliveira:** Deixa eu ver na última, nos últimos, no último dia aqui. Tá, tá tendo bastante erro aqui, não sabia. Depois eu vou dar até uma olhada. Mas geralmente o erro que ocorre é esse esse erro aqui é padrão, tá? Infelizmente foi codificado dessa forma.  
   
 

### 00:28:23

   
**Natan Rodrigues De Oliveira:** Eh, ABU primeiro bate, eu não sei se nem esse Abu, talvez o o próprio MFE do contracts, a gente bate no get signatures para ver se tem assinatura para aquele contrato. Se não tiver, a gente solicita. E aí esse get retorna 404. Por isso que fica registrando erros aqui. Ah, deixa eu colocar um dia, uma semana aqui, porque eu quero mostrar o erro que geralmente dá para esses casos aí que eu comentei de política, tá? consistente não, circuit breaker não. Deixa eu colocar total countros. a gente tentou atualizar o contrato buscar score, mas ele não tinha, tá? Então esse é um erro clássico também que a gente tem aqui para quando dar erro de geração do contrato de consignado.  
**Samuel Cezar Da Silva Chagas:** M.  
**Natan Rodrigues De Oliveira:** Beleza, gente? Eh, é mais isso que eu tinha para apresentar. Vocês têm alguma dúvida? Vocês querem repassar por algum ponto?  
**Gabriel Da Costa Alves Junior:** Ten uma dúvida sobre esse assunto que acabou de falar. Qual o procedimento quando uma política falha?  
**Natan Rodrigues De Oliveira:** Eh, agora a gente não consegue, a gente não consegue reexecutar, tá?  
   
 

### 00:29:54

   
**Natan Rodrigues De Oliveira:** Pelo que eu lembro de uma trad o Gabriel, Gabriel da Maceno, né, ele é ele ele cuida dessa parte de políticas, tal, eh ele fala que a gente tem um ID atrelado a uma execução de política. Quando chega aqui em contracts, a gente registra esse ID e a gente pega por esse ID. Só que por esse D, a política não reexecuta lá do lado deles. Então, se a gente ficar dando retrai via DLQ, a gente não consegue paraa frente da mesma forma, tá? Então, geralmente quando é erro de política, a gente solicita pra BU entrar em contato com o cliente para ele poder reecutar a esteira.  
**Gabriel Da Costa Alves Junior:** M.  
**Natan Rodrigues De Oliveira:** Beleza? Mais alguma pergunta, gente?  
**Gabriel Da Costa Alves Junior:** Eh, você pode voltar no desenho do fluxo, por favor, aí no de baixo mesmo.  
**Natan Rodrigues De Oliveira:** Voltando, tá? Vou dar um zoom  
**Gabriel Da Costa Alves Junior:** Dá um zoom, por favor.  
**Natan Rodrigues De Oliveira:** aqui.  
**Gabriel Da Costa Alves Junior:** Eh, só um overview rápido de novo. Qual é a função do SCD nesse fluxo,  
**Natan Rodrigues De Oliveira:** SCD é o que a gente chama de bancarizador, tá?  
   
 

### 00:31:01

   
**Gabriel Da Costa Alves Junior:** tá?  
**Natan Rodrigues De Oliveira:** Ele que vai de fato pagar, vai fazer o o desembolso e a alienação de garantias também.  
**Gabriel Da Costa Alves Junior:** Perfeito. Você falou que depois disso pode ser que, dependendo do cenário, haja um recálculo de parcelas. Eh,  
**Natan Rodrigues De Oliveira:** Isso.  
**Gabriel Da Costa Alves Junior:** como isso funciona, esse recálculo de parcelas? O que que determina? Ah, porque o valor liberado, isso já era contratual, certo? Eu imagino que taxa e parcela também já  
**Natan Rodrigues De Oliveira:** Aha.  
**Gabriel Da Costa Alves Junior:** fosse. É mais curiosidade mesmo.  
**Natan Rodrigues De Oliveira:** Não. Perfeito. Eh, beleza. Porque o que acontece? O cliente ele geralmente tem um prazo máximo de assinatura de 7 dias, tá? Só que a gente faz o cálculo de parcelas quando ele solicitou aquele plano de parcelas, né? quando ele solicitou umas uma requisição de contrato ali para ele ver quais são as condições. Então, o plano de parcelas foi gerado nesse dia, só que a depender de quando ele assina esse contrato, já se passaram alguns dias, novamente ele tem até 7 dias para fazer a assinatura.  
   
 

### 00:32:13

   
**Natan Rodrigues De Oliveira:** E aí o que o que que acontece durante esse tempo? Ele fica sem o recurso em mãos, tá? Isso tem impacto no em em uma taxa que é o IOF. No IO, o o IOF ele é cobrado, ele é um imposto regressivo, né?  
**Gabriel Da Costa Alves Junior:** Mhm.  
**Natan Rodrigues De Oliveira:** Ele é cobrado conforme o cliente tem acesso aos recursos. Se ele tem menos dias de acesso ao recursos do que foi calculado anteriormente, então a gente tem que dar esse desconto. É mais por conta disso que a gente faz o recálculo de parcelas, tá? Porque, por exemplo, eu vou colocar um caso prático aqui. Eu gerei uma proposta hoje lá do consignado, só que eu vou assinar só amanhã. Eh, essa diferença de um dia que eu não vou ter os recursos em mãos, tem que ser desconsiderado lá no IOF, por isso que a gente faz o recálculo de parcelas. Então não é por conta de taxa, não é por conta do desembolso, do valor líquido que o cliente vai receber, mas é muito por conta do desconto que o cliente vai ter caso ele não assine no mesmo dia. Beleza?  
   
 

### 00:33:18

   
**Natan Rodrigues De Oliveira:** Ficou claro?  
**Gabriel Da Costa Alves Junior:** Sim. Eh, e em relação ao você falou que também tem no fluxo o microfrontend,  
**Natan Rodrigues De Oliveira:** Isso.  
**Gabriel Da Costa Alves Junior:** ele entra em qual parte?  
**Natan Rodrigues De Oliveira:** Eh, a BU solicita a criação do contrato e aí quando o contrato é gerado, a BU retorna, a BU tem, né, eh, a BU consegue o número do contrato que foi gerado, a gente retorna via end point e aí com esse número do contrato gerado, a gente joga no nosso MFE pra gente fazer as validações de de assinatura, tá? eh, quer dizer, validação de assinatura, não, perdão, a revisão do contrato. Então,  
**Gabriel Da Costa Alves Junior:** M.  
**Natan Rodrigues De Oliveira:** a gente tem uma tela com com as taxas, com as parcelas, com os meses, né, que o que o cliente que o cliente vai pagar ali, que o cliente vai se vai se oficializar com a gente, né? Eh, aí com essa com essa revisão, o cliente aperta lá no botão confirmar, aí sim a gente solicita a assinatura. Então, é mais nesse passo de solicitar a assinatura,  
**Gabriel Da Costa Alves Junior:** Legal.  
**Natan Rodrigues De Oliveira:** tá? Revisão do contrato e solicitação de assinatura.  
   
 

### 00:34:32

   
**Samuel Cezar Da Silva Chagas:** Belezou, Nathan. Eu dei uma besbilhotada aqui no no board de vocês, principalmente no do Minha Ajuda Tec, que é o que deve cair mais pra gente aqui. E eu vi que assim, parece que a grande maioria dos erros, dos chamados que as pessoas abrem solicitando de alguma solução da parte de contra é por contratos não enviados pelo pro cliente aqui, pelo que eu tô vendo no nos boards, né? enviar contato pro cliente. Cliente não realizou a assinatura porque não recebeu o contrato. Mas eu fiquei curioso com aqui que tá com título de erro para registrar o documento. Aí a relatora tá falando que o cliente está dois dias com erro a dois dias para registrar o documento. Que que seria isso? Esse tipo de erro de para registro de  
**Natan Rodrigues De Oliveira:** Não,  
**Samuel Cezar Da Silva Chagas:** documento?  
**Natan Rodrigues De Oliveira:** tranquilo. Não, cara, essas palavras, essas palavras que são usadas nesses cards, eh, geralmente são pessoas que não tm o o contexto tec aqui que a gente tem, tá? Então, elas podem usar diversas palavras.  
   
 

### 00:35:30

   
**Natan Rodrigues De Oliveira:** Eu já vi várias palavras aí que levam a gente entender alguma coisa, mas na verdade a gente sempre tem que se ater aqui ao nosso fluxo. Para esses casos são dois, tem uma maioria esmagadora, que é quando o contrato não consegue ser gerado com sucesso aqui do nosso lado. Então a gente não conseguiu nem solicitar assinatura, o cliente nem conseguiu solicitar assinatura aqui do nosso lado, por deu erro para buscar score, para buscar informações de política, coisas desse tipo. E aí o contrato não foi paraa frente. Só que por conta de como está construído a BU não tem visibilidade dos status certinho, desse passo a passo que a gente faz aqui dentro de casa. Inclusive pro novo fluxo a gente tá eh justamente fazendo fazendo o oposto do que a gente faz agora, né? A gente tá deixando cada vez mais explícito para quem quiser ver, né? Eh, o passo a passo aqui dentro de casa. Então, geralmente é por isso, tá? consulta na na política e na verdade o contrato nem foi gerado. Eh, o segundo ponto foi um card que eu peguei essa semana ou no final da semana passada, que foi aquele caso do SGM que eu falei para vocês.  
   
 

### 00:36:36

   
**Natan Rodrigues De Oliveira:** Eh, deu problema em algum desses caras aqui, eu nem cheguei a ver, eu só reexecutei mesmo a a DLK e deu certo. Aí o cliente recebeu o documento para assinar e ele assinou, tá? Então, geralmente são esses dois passos. ou dá algum erro aqui e fica na DLQ, a gente pode reecutar ou dá um erro aqui no confecciona contrato. E aí para esse caso a gente não consegue reexecutar, sabe? A gente não consegue fazer retry aqui, retentar. Para esse caso a gente consegueira  
**Samuel Cezar Da Silva Chagas:** Aí naquele caso em cima ali é aquele que o cliente tem que reexecutar, repassar por toda a esteira ali,  
**Natan Rodrigues De Oliveira:** isso,  
**Samuel Cezar Da Silva Chagas:** tá?  
**Natan Rodrigues De Oliveira:** geralmente é isso. Beleza? Aí, só para mostrar aqui para vocês, a gente tem algumas documentações também são interessantes. Aqui eu tô no contracts eh para o consignado. Eh, eu vou ficar devendo a documentação do consignado. A gente fez a documentação só do novo fluxo, né? Já imaginando que o consignado vai fazer essa migração.  
   
 

### 00:37:46

   
**Natan Rodrigues De Oliveira:** Mas eu posso dar posso falar aqui para vocês rapidamente. Eh, eles entram pelo salary, aí fica registrado aí nas notas do Gemini também. Eles entram, eles têm um um end point específico, tá? Que é o contract salary. É por aqui que eles entram. Aí vocês podem seguir o fluxo aqui para para entender certinho, né? a gente valida em banco se já se esse contrato já foi criado, né? Se o contrato já existe aqui dentro de casa. E aí a gente envia, é, a gente gera o contrato, aí a gente envia esse cara aqui, um evento, tá? A gente lida a no fluxo do consignado em específico, a gente lida bastante com domain events do Spring, tá? E misturado também com SQS. Então, assim que eu gerei o contrato e retornei o número do contrato paraa BU, aí sim assim que eu vou fazer aquela parte de confecção que eu mostrei para vocês. Então, a gente vai pegar pring, a gente vai pegar informações da política, a gente pega score, a gente que mais a gente pega a parte dos seguros, que também é na política, na verdade, né?  
   
 

### 00:38:55

   
**Natan Rodrigues De Oliveira:** A gente pega a biometria, tá? Depois de tudo isso, a gente tem um último passo, que é ã o passo da política, da política de assinatura. A gente roda a política, a política de assinatura, a gente vê o estatus se tá aprovado ou não. E aí a gente só permite que o cliente eh só permite que o cliente solicite a assinatura, inclusive via MFE, se esse cara aqui, que é o último passo, né? Perceba, depois daqui a gente só atualiza no banco mesmo, a gente não faz mais nada. Então, só se esse cara tiver approved, tá? Ou na verdade se ele não tiver rejected, uma coisa assim. E aí a gente permite que o cliente solicite assinatura.  
**Samuel Cezar Da Silva Chagas:** Ok.  
**Natan Rodrigues De Oliveira:** Beleza? Beleza. No SGM, a no SGM a gente já tem documentação dois, tá? Vou abrir aqui para vocês. Bora, meu filho. Aqui. Hum. Aqui em doc eh o fluxo de de assinatura mesmo, né, do request de assinatura. Então tem aqui, né, o Contracts faz uma chamada pro Signature Manager, tem comunicação com DB, S3, Click Sign, Web Hooks e Caf.  
   
 

### 00:40:23

   
**Natan Rodrigues De Oliveira:** Aí vocês podem dar uma uma olhada aqui também, basicamente tudo que eu falei, tá? Só que bem mais profundo, né? Já falando aqui de coisas do código e por aí vai. Deixa eu ver. A gente cria o envelope. Que mais? Web hook click sign. fala dos eventos que a gente recebe. Tem alguns jobs e schedules aqui e tem esse cara aqui também. Ah, esse cara é mais para pra gente usar ali na IA, né, para fazer alguma alteração, para falar de estilo de estilo arquitetural. Aqui é isso, gente. Vocês têm o link do GitHub desses caras aqui?  
**Samuel Cezar Da Silva Chagas:** Não, eu não tenho link, mas acho se jogar o nome da aplicação a gente acha,  
**Gabriel Da Costa Alves Junior:** Não dá para procurar,  
**Samuel Cezar Da Silva Chagas:** né?  
**Natan Rodrigues De Oliveira:** Ah, inclusive também precisa do GitHub da SCD, tá? Então assim,  
**Gabriel Da Costa Alves Junior:** Ah.  
**Natan Rodrigues De Oliveira:** é uma é uma infra realmente apartada assim,  
**Samuel Cezar Da Silva Chagas:** Ай.  
**Natan Rodrigues De Oliveira:** GitHub, Data Dog, AWS, tudo tudo, tudo.  
   
 

### 00:41:25

   
**Henrique Luiz Sousa:** Eh, eu acho que o GitHub a gente tem acesso,  
**Natan Rodrigues De Oliveira:** Beleza.  
**Henrique Luiz Sousa:** viu? Eh, ele não apareceu para mim lá no no GitHub,  
**Natan Rodrigues De Oliveira:** Não.  
**Henrique Luiz Sousa:** mas pelo link do repositório eu consegui colorar.  
**Natan Rodrigues De Oliveira:** Ah, legal, legal.  
**Henrique Luiz Sousa:** Eu não sei se se tem alguma outra coisa,  
**Natan Rodrigues De Oliveira:** Fechou.  
**Henrique Luiz Sousa:** mas eu consegui. Sei lá.  
**Natan Rodrigues De Oliveira:** Beleza,  
**Gabriel Da Costa Alves Junior:** cola o link aqui,  
**Natan Rodrigues De Oliveira:** isso que importa,  
**Gabriel Da Costa Alves Junior:** por favor, só para fazer um teste.  
**Natan Rodrigues De Oliveira:** tá? Colocar aqui dessa desse cara.  
**Gabriel Da Costa Alves Junior:** Что?  
**Natan Rodrigues De Oliveira:** Aí vocês já fazem o teste. Eu eu lembro que é assim mesmo, quando eu entrei, eu pedi só da Fintec, porque eu entrei ali em eh benefícios, eu conseguia ler, só que eu não consegui escrever, não conseguia fazer um po request, por exemplo. Aí vocês testam certinho aí e é só solicitar.  
**Gabriel Da Costa Alves Junior:** Угу.  
**Natan Rodrigues De Oliveira:** Beleza, gente?  
**Samuel Cezar Da Silva Chagas:** Beleza.  
   
 

### 00:42:16

   
**Gabriel Da Costa Alves Junior:** Beleza.  
**Samuel Cezar Da Silva Chagas:** É,  
**Natan Rodrigues De Oliveira:** Algo a mais aqui pra gente  
**Samuel Cezar Da Silva Chagas:** acho que acho que começando bem no início,  
**Natan Rodrigues De Oliveira:** discutir?  
**Samuel Cezar Da Silva Chagas:** acho que seria legal um uma listinha ali de acessos que a gente vai ter que requisitar aqui, né? Porque é tudo bem apartado. Achei que seria já meio que os acessos que a gente já tem, mas parece que não, né? Você já mencionou aqui?  
**Natan Rodrigues De Oliveira:** Fechou. Fechou. Eu posso pegar, eu posso pegar todas as requisições que eu já fiz ali via, via portal, né? E aí eu compartilho com vocês.  
**Samuel Cezar Da Silva Chagas:** Acho que seria uma boa.  
**Natan Rodrigues De Oliveira:** São eh, vocês três aqui, né? Lucas, Gabriel e Samuel. Tem mais alguém para considerar? Não,  
**Henrique Luiz Sousa:** Não, só uns três mesmo.  
**Natan Rodrigues De Oliveira:** né?  
**Henrique Luiz Sousa:** Ah, me coloca também.  
**Samuel Cezar Da Silva Chagas:** Så  
**Natan Rodrigues De Oliveira:** Tá,  
**Henrique Luiz Sousa:** Também também vou  
   
 

### 00:43:03

   
**Natan Rodrigues De Oliveira:** coloca também Lucas Souza,  
**Henrique Luiz Sousa:** solicitar.  
**Natan Rodrigues De Oliveira:** né?  
**Lucas Souza:** Esse mesmo.  
**Natan Rodrigues De Oliveira:** Gabriel eu já tenho e o Samuel também eu já tenho. Beleza, gente. Eu não prometo fazer isso hoje. Tô com bastante coisa aqui engargalada aqui do meu lado, tá? Mas amanhã, amanhã cedo, eu prometo fazer. Aí eu compartilho com vocês, vocês fazem as solicitações aí, tá? Fechou? É isso, gente. Qualquer coisa,  
**Samuel Cezar Da Silva Chagas:** Beleza.  
**Natan Rodrigues De Oliveira:** entra em contato com a gente, tá? Eu sei que essa essa mudança aí vai ser um pouquinho difícil, porque vocês não tm tanto contexto, tal. Se precisar de alguma coisa, só falar com a gente ali. Até porque a gente tá embaixo do do mesmo guarda-chuva do Henrique, então vai ser mais fácil.  
**Samuel Cezar Da Silva Chagas:** Isso aí. Ah, é, com certeza, principalmente no início ali.  
**Henrique Luiz Sousa:** Boa  
**Natan Rodrigues De Oliveira:** Não, normal, normal, normal.  
**Henrique Luiz Sousa:** O, ainda tem alguns chamados que estão em aberto lá no board, não tem? Será que vale fazer um per executando os  
**Natan Rodrigues De Oliveira:** Temos pode ser.  
**Henrique Luiz Sousa:** primeiros?  
**Gabriel Da Costa Alves Junior:** Eu acho válido.  
**Natan Rodrigues De Oliveira:** Acho que vale.  
**Gabriel Da Costa Alves Junior:** M.  
**Natan Rodrigues De Oliveira:** Acho que vale. Ne.  
**Henrique Luiz Sousa:** Boa. Uhum. Tá bom.  
   
 

### A transcrição foi encerrada após 00:44:56

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr