# **ð Observações**  

 ago. 25, 2026

## **\[Trust\] Refinamento (Discovery, negócio, técnico, PRD)**

convidado [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [\[Trust\] Refinamento (Discovery, negócio, técnico, PRD)](https://calendar.google.com/calendar/event?eid=MDVuMjgwM2o1dG81NDlmajl2YTVvaHI3ODRfMjAyNjA4MjVUMTgwMDAwWiBndWlsaGVybWUubWFsaW5za2lAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1JkXdLFEG_YJKZqFdnU2SELOixp8SddfXIo8ygF4rOLg/edit?usp=drive_web&tab=t.ab7jfmd9ny8n) 

  
  

### **Resumo**

Reunião abordou atualizações de projetos, reorganização técnica de orquestração e planejamento de novas funcionalidades no backoffice.  
  
**Progresso de Projetos Técnicos**  
O desenvolvimento do SDA Único foi concluído e integrado, enquanto o OCR e o Inner Consignado seguem em fase final de validação. A equipe confirmou que o fluxo de recuperação de conta está pronto para testes.  
  
**Arquitetura e Orquestração**  
A equipe decidiu separar a orquestração de biometria e documentoscopia por domínio para melhorar a escalabilidade do sistema. Responsabilidades de desenvolvimento foram redistribuídas para otimizar a implementação das políticas.  
  
**Desenvolvimento do Backoffice**  
Foi definido o fluxo para o novo backoffice, permitindo a gestão de indisponibilidades e a tomada de decisão manual por analistas. A exibição de dados de fornecedores será consultável sem sobrecarregar a interface.

  
  

### **Decisões**

## **Alinhada**

  - **Priorização do resultado via driver** A aprovação de documentos será definida pelo resultado final proveniente do driver, desconsiderando o retorno bruto do fornecedor.
  - **Ajuste de responsabilidades das tarefas** A responsabilidade pela orquestração será atribuída a Luiz, enquanto Thiago assumirá a separação das políticas de biometria e documentoscopia.
  - **Exclusão de campo sobre fornecedores** Não será implementada a exibição da informação de fornecedores no backoffice, visto que o dado já é acessível através da aba de análise.
  - **Padronização do fluxo do backoffice** O fluxo de backoffice para biometria e documentoscopia utilizará o status 'Reprovar' com notas internas, replicando o modelo de Renda e Residência.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=zd6UNWiFud9deQkxO06GDxIXOAIIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=zd6UNWiFud9deQkxO06GDxIXOAIIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Guilherme Malinski\] Criar Épicos: Criar os épicos no sistema e publicar os links do Figma no canal do Slack para formalizar as novas atividades discutidas.
  - \[O grupo\] Testar Recuperação de Conta: Realizar o teste do fluxo de recuperação de conta junto ao time de fraude na próxima semana para validar a funcionalidade.
  - \[Luiz Morais\] Separar Orquestração: Separar a orquestração por domínio entre biometria e documentoscopia para otimizar o fluxo de verificação.
  - \[Thiago Lobo da Silva\] Separar Políticas: Implementar a separação das políticas de biometria e documentoscopia após a conclusão da orquestração.
  - \[Erika Miwa Takahama\] Atualizar Figma: Ajustar o design no Figma para refletir as definições discutidas sobre o backoffice de documentoscopia e biometria.

  
  

### **Detalhes**

  - **Configurações de Transcrição no Google Meet**: Guilherme Malinski e Henrique Luiz Sousa discutiram problemas técnicos com a transcrição automática no Google Meet. Henrique Luiz Sousa orientou Guilherme Malinski a verificar as configurações na engrenagem do Meet para habilitar as opções de "fazer anotações" e "transcrever reuniões". Foi alertado que, nas primeiras utilizações, o idioma padrão pode estar configurado em inglês, exigindo a alteração manual para português para garantir que a transcrição funcione corretamente ([00:00:00](https://docs.google.com/document/d/1JkXdLFEG_YJKZqFdnU2SELOixp8SddfXIo8ygF4rOLg/edit?ouid=108913238464406425154#heading=h.spbopfo7hc5a)).
  - **Status do Desenvolvimento de Inner Consignado**: Guilherme Malinski solicitou uma atualização sobre o progresso do Inner Consignado. Luiz Morais informou que o projeto está na etapa de validação em produção, com o provisionamento de credenciais já realizado. A estimativa de Luiz Morais é que a conclusão dos testes levará entre um a dois dias, dependendo da ausência de impedimentos no processo ([00:02:30](https://docs.google.com/document/d/1JkXdLFEG_YJKZqFdnU2SELOixp8SddfXIo8ygF4rOLg/edit?ouid=108913238464406425154#heading=h.74lzhak85xqa)).
  - **Previsão de Entrega do OCR**: Thiago Lobo da Silva informou que a funcionalidade de OCR está em desenvolvimento e a expectativa é que o recurso esteja disponível até o final da presente semana ([00:03:30](https://docs.google.com/document/d/1JkXdLFEG_YJKZqFdnU2SELOixp8SddfXIo8ygF4rOLg/edit?ouid=108913238464406425154#heading=h.gnmj4ceeuos5)).
  - **Status do SDA Único e Fluxo de Deploy**: Gustavo Akira Uekita relatou que o desenvolvimento para o SDA Único está concluído e o código já foi integrado à master. A equipe aguarda a finalização das políticas para liberar uma porcentagem de acesso ao sistema. Além disso, foi mencionado que o fluxo de deploy do aplicativo prevê atualizações semanais, com a versão .50 programada para a próxima semana ([00:03:30](https://docs.google.com/document/d/1JkXdLFEG_YJKZqFdnU2SELOixp8SddfXIo8ygF4rOLg/edit?ouid=108913238464406425154#heading=h.gnmj4ceeuos5)).
  - **Testes de Recuperação de Conta**: Henrique Luiz Sousa destacou que o time de fraude indicou que o fluxo de recuperação de conta está pronto. A equipe planeja iniciar testes na próxima semana para validar a funcionalidade. Gustavo Akira Uekita confirmou que, tecnicamente, o desenvolvimento para Android e iOS está finalizado e a pessoa está disponível para outras demandas ([00:04:28](https://docs.google.com/document/d/1JkXdLFEG_YJKZqFdnU2SELOixp8SddfXIo8ygF4rOLg/edit?ouid=108913238464406425154#heading=h.l35wtboumzt8)).
  - **Separação de Políticas de Biometria e Documentoscopia**: Guilherme Malinski apresentou uma nova tarefa que envolve a separação das políticas de biometria e documentoscopia. O objetivo é permitir que a resposta do driver do fornecedor dite a aprovação de documentos, em vez de depender apenas do fornecedor. A equipe planeja construir um endpoint para realizar essa consulta e disponibilizar o resultado dentro do Trust ([00:05:42](https://docs.google.com/document/d/1JkXdLFEG_YJKZqFdnU2SELOixp8SddfXIo8ygF4rOLg/edit?ouid=108913238464406425154#heading=h.nseobgoe2vvb)).
  - **Orquestração por Domínio**: Guilherme Malinski propôs a separação da orquestração por domínio, especificamente para biometria e documentoscopia. Luiz Morais explicou que essa mudança é necessária para evitar ineficiências, onde uma falha em um fluxo impactaria o outro desnecessariamente. Embora tenha sido levantada a questão de ser um "bloqueio", o grupo concordou que, tecnicamente, não é impeditivo, mas é uma melhoria necessária para garantir a eficácia e a escalabilidade do processo ([00:06:57](https://docs.google.com/document/d/1JkXdLFEG_YJKZqFdnU2SELOixp8SddfXIo8ygF4rOLg/edit?ouid=108913238464406425154#heading=h.mc1b5pj9cq2w)).
  - **Reorganização de Tarefas de Desenvolvimento**: Para alinhar o trabalho com as expectativas de lançamento, Luiz Morais e Thiago Lobo da Silva acordaram uma troca de responsabilidades: Luiz assumirá a orquestração dos provedores e Thiago focará na separação das políticas de biometria e documentoscopia ([00:11:33](https://docs.google.com/document/d/1JkXdLFEG_YJKZqFdnU2SELOixp8SddfXIo8ygF4rOLg/edit?ouid=108913238464406425154#heading=h.tze5isjtmi04)).
  - **Backoffice para Indisponibilidade de Sistemas**: Guilherme Malinski introduziu o desenvolvimento do backoffice para lidar com cenários de indisponibilidade de fornecedores (situações de "grayzone"). A ferramenta permitirá que analistas visualizem documentos enviados (frente, verso ou PDFs como CNH com QR Code) e realizem a submissão manual quando o sistema retornar, evitando o travamento da esteira de clientes. O fluxo seguirá o modelo já implementado para renda e residência ([00:11:33](https://docs.google.com/document/d/1JkXdLFEG_YJKZqFdnU2SELOixp8SddfXIo8ygF4rOLg/edit?ouid=108913238464406425154#heading=h.tze5isjtmi04)).
  - **Exibição de Fornecedores na Interface**: O grupo debateu a necessidade de exibir qual fornecedor realizou a coleta do documento na interface do backoffice. Erika Miwa Takahama e os demais participantes discutiram o valor dessa informação para a formalização. A conclusão foi que, como a análise de qual fornecedor foi utilizado já é realizada pelo Crivo e os dados de retorno estão acessíveis, não é necessário forçar essa exibição na interface se isso adicionar complexidade, mas a informação deve ser consultável se necessário ([00:14:04](https://docs.google.com/document/d/1JkXdLFEG_YJKZqFdnU2SELOixp8SddfXIo8ygF4rOLg/edit?ouid=108913238464406425154#heading=h.4kh8ih7cirq2)).
  - **Funcionalidades de Decisão do Analista**: Guilherme Malinski detalhou que, no backoffice, os analistas poderão aprovar, reprovar ou pendenciar conjuntos de documentos. O processo seguirá o padrão existente para renda e residência, com o preenchimento de motivos internos que não são exibidos externamente, mas permanecem salvos no sistema. Luiz Morais esclareceu que, internamente, o status de pendência é processado como uma reprovação com ressalvas ([00:20:07](https://docs.google.com/document/d/1JkXdLFEG_YJKZqFdnU2SELOixp8SddfXIo8ygF4rOLg/edit?ouid=108913238464406425154#heading=h.9pjlyplm0ez4)).
  - **Esforço de Implementação do Backoffice de Biometria**: Guilherme Malinski explicou que o backoffice de biometria seguirá a lógica de documentoscopia. Luiz Morais ressaltou que a implementação exigirá colaboração com o time de orquestração para criar os steps automáticos, sendo este um esforço focado principalmente no back-end. Guilherme Malinski encerrou a reunião informando que criará os épicos e compartilhará os links do Figma para dar continuidade às atividades ([00:22:08](https://docs.google.com/document/d/1JkXdLFEG_YJKZqFdnU2SELOixp8SddfXIo8ygF4rOLg/edit?ouid=108913238464406425154#heading=h.anwdz6vwxc1x)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=zd6UNWiFud9deQkxO06GDxIXOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 25, 2026

## **\[Trust\] Refinamento (Discovery, negócio, técnico, PRD) - Transcrição**

### **00:00:00**

  

**Guilherme Malinski:** Boa, mano. Eu coloquei aquele negócio de anotar automático, Henrique, mas ele não vai, cara. Parece nas novas reuniões que eu marco. Toda reunião você tem que ligar para ele tirar a anotação automática ou normalmente quando você coloca a opção,

**Henrique Luiz Sousa:** Não, mano. As as que eu marco já já vão padrão,

**Guilherme Malinski:** ele já salva lá.

**Henrique Luiz Sousa:** cara.

**Guilherme Malinski:** Eu achei aqui a opção.

**Henrique Luiz Sousa:** Por padrão elas já ficam ativas.

**Guilherme Malinski:** Deixa eu, deixa eu tentar ver rapidinho aqui. Mas se eu, eu tinha tentado arrumar isso aí, eu tinha conseguido colocar, mas eu toda vez eu tenho que ligar.

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Deixa eu ver aqui.

**Henrique Luiz Sousa:** É nas configurações do Meet, né? Você abre o Google Meet mesmo é nas configurações que tem.

**Guilherme Malinski:** M.

**Henrique Luiz Sousa:** Você tem o meeting records e take notes with Gemini e

**Guilherme Malinski:** Ja.

**Henrique Luiz Sousa:** transcribe meetings. Como eu tenho inglês.

**Gustavo Akira Uekita:** Угу.

**Guilherme Malinski:** Deixa eu ver aqui. Ja.

**Henrique Luiz Sousa:** Você compartilha a tela aí, mano.

  
  

### **00:01:26**

  

**Henrique Luiz Sousa:** A gente já vê junto aí,

**Guilherme Malinski:** aqui,

**Henrique Luiz Sousa:** não abre uma nova aba e digita

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** meet.google.com. Aí tem isso aí na engrenagenzinha aí a última registro de reunião aí fazer anotações e isso,

**Guilherme Malinski:** Ah, tá.

**Henrique Luiz Sousa:** os dois marcados aí. É, aí tem um detalhe, as as primeiras vezes que ele abrir a agenda, ele vai pôr em inglês para você.

**Guilherme Malinski:** Ah,

**Henrique Luiz Sousa:** Aí aí você tem que ir na configuração lá e pedir para ele alterar para português.

**Guilherme Malinski:** tá.

**Henrique Luiz Sousa:** Aí ele já resolve.

**Guilherme Malinski:** Tá beleza.

**Henrique Luiz Sousa:** Se ele ficar em inglês, você não você perde toda a transcrição.

**Guilherme Malinski:** Beleza. Show de bola. Então, maravilha.

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Valeu, mano, pela ajuda aí.

**Henrique Luiz Sousa:** Nada.

**Guilherme Malinski:** Boa. Bora lá, então, galera. Eh, então a gente tá aqui na quarta semana de agosto e aí eu já quero refinar com

**Erika Miwa Takahama:** Yeah.

**Guilherme Malinski:** vocês aí até para aproveitar aqui.

  
  

### **00:02:30**

  

**Guilherme Malinski:** Eu sei que das telas aqui a gente já terminou ali a criação, mas a gente tá puxando ali o innercing consignado. Aí tem a ver com as telas aqui também. Eu não consegui entrar na dele hoje cedo. Você quer passar um status rapidinho aí? Ô Luiz, como que tá?

**Luiz Morais:** Boa. Eh, tô na validação em produção ainda.

**Guilherme Malinski:** Tá.

**Luiz Morais:** Ontem foi provisionado eh as credenciais, essas coisas de de produção de BEC, como ela Tem mais. Eu tô aqui testando a de frontos erros eu tô lidando e aí quando eu terminar isso aqui eu vou fazer o teste do Inessource. Mas o Insur já tem um PR pronto também teste da stage e aí vai depender do avanço, dos desafios. Aí já tem um PR. Pronto.

**Guilherme Malinski:** Boa,

**Luiz Morais:** Esses

**Guilherme Malinski:** boa. Beleza.

**Luiz Morais:** status

**Guilherme Malinski:** É, você acha que esse daqui a gente termina até antes do fim dessa semana ou você acha que estende até o fim da semana ali?

**Luiz Morais:** a dúvida não é só se acredito que vai não chega fim da semana não, a menos que esteja algum imprevisto, entendeu?

  
  

### **00:03:30**

  

**Luiz Morais:** Mas pelo tamanho, pelo volume, se o teste não tiver muito impedimento,

**Guilherme Malinski:** Tá

**Luiz Morais:** é uma coisa de entre um a dois dias, quando eu terminar aqui produção, de um a dois dias fando lá. Eu ver se eu fecho produção hoje aqui.

**Guilherme Malinski:** boa, top. Beleza. Boa. Aí tem aqui o OCR com o Thiago que ele tá tocando ali também.

**Thiago Lobo da Silva:** Uhum. Eu acho que até o fim dessa semana tá no ar. É esperada isso.

**Guilherme Malinski:** Boa.

**Thiago Lobo da Silva:** Até o fim dessa semana.

**Guilherme Malinski:** Boa. Fechou. E tem o SDA Único ali que o Aqua tava acompanhando as políticas ali também, né?

**Gustavo Akira Uekita:** É, desenvolvimento já acabou, já tá tudo em,

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** já tá tudo certinho na master. Ã, só tá esperando realmente é mais as políticas agora ficarem prontas pra gente poder liberar pelo menos uma porcentagem para Único.

**Henrique Luiz Sousa:** Tem tem o fluxo de deploy também,

**Guilherme Malinski:** О.

**Gustavo Akira Uekita:** Ah, sim,

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** também.

  
  

### **00:04:28**

  

**Gustavo Akira Uekita:** Tem o fluxo de depóio do próprio aplicativo que eles liberam a cada semana uma

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** versão na

**Henrique Luiz Sousa:** Tá. Você você sabe já quando que vai entrar esses essa daí na semana que

**Gustavo Akira Uekita:** ponto 50, a próxima.

**Henrique Luiz Sousa:** vem, tá? Eh,

**Gustavo Akira Uekita:** Isso.

**Henrique Luiz Sousa:** o time de fraude tinha comentado com a gente que recuperação de conta já estaria certo.

**Gustavo Akira Uekita:** Hum.

**Henrique Luiz Sousa:** Hum. Né? É, então a gente pode testar, deixar um caso passar,

**Gustavo Akira Uekita:** Então,

**Henrique Luiz Sousa:** ver se se vai funcionar mesmo ou até mesmo sei lá, se a gente consegue pôr um teste para nós, né? A gente faz esse fluxo, valida a política lá com a Bruna. Acho que é a Bruna Adriele, não lembro quem que cuida desse tema. Cada uma delas puxa uma frente, né? Mas a gente vai lida com eles e estando tudo certo,

**Thiago Lobo da Silva:** Так.

**Henrique Luiz Sousa:** recuperação de conta já dá para ligar. Só top que vai depender.

**Gustavo Akira Uekita:** Sim, boa. Aí a partir de semana que vem, a gente pode começar a fazer esse teste, mas de desenvolvimento em si já acabou dessa da parte da único, Android e iOS.

  
  

### **00:05:42**

  

**Guilherme Malinski:** Boa. Então você tá liberado ali ou tá tocando alguma outra coisa?

**Gustavo Akira Uekita:** Eu tô liberado tecnicamente, eu tô fazendo algumas coisas que aparecem,

**Thiago Lobo da Silva:** Ja.

**Gustavo Akira Uekita:** né? Como por exemplo, apareceu a parte de documentos que a gente teve que adicionar um novo tipo pro time ideal. Fim ou e também tô tocando algumas coisas paraa nova arquitetura como marcação de validação nos documentos, mas tecnicamente eu tô livre sem nenhuma grande atividade, nenhuma grande frente.

**Guilherme Malinski:** Boa. Beleza. Aí aqui os que a gente tem previsto, que eu já vou passar os três aqui, eu só vou criar os épicos ali depois de divulgar no canal. A gente tem aqui a separação das políticas de biometria e documentoscopia. Então, dado que o time de fraude liberou lá os dois drivers pra gente separados, a gente vai construir aqui o end point que consulta lá os drivers certinho e disponibiliza o resultado dentro de Trust dessas operações aqui. E aí dentro dele é legal tá previsto também o que a gente tinha comentado lá de que a gente deve usar a resposta para aprovar esses documentos lá em documents a partir do que vier do driver daqui pra frente, não mais apenas do que vem do fornecedor em si, que é o que a gente vai seguir pela esteira.

  
  

### **00:06:57**

  

**Guilherme Malinski:** Perfeito. A gente sempre decide aprovar o resultado final que veio do driver lá do crio, não apenas com do que o fornecedor nos devolveu. Aasa tem esse problema hoje ali com biometria, se eu não me engano, tá?

**Gustavo Akira Uekita:** Certo.

**Guilherme Malinski:** Como segunda atividade aqui que já tá pronta pra gente puxar também é aquela de separar a orquestração por domínio, né, entre biometria e documentoscopia.

**Thiago Lobo da Silva:** Okay.

**Guilherme Malinski:** Ali também a gente tem essa orquestração separada ali pros dois. Então, se a gente fizer uma chamada pra documentoscopia da pra biometria da cera, a cerasa não tá funcionando paraa biometria lá, quando a gente for chamar documentoscopia, a gente vai ter que validar se o fluxo de documentoscopia tá funcionando para poder seguir e não invalidar o fluxo da cerasa como um todo para, enfim, para não travar a esteira ali dos clientes, né, para não direcionar para outro fornecedor sem necessidade caso não esteja funcionando.

**Luiz Morais:** e e não é só uma questão dessa melhoria para não confundir,

**Gustavo Akira Uekita:** M.

**Luiz Morais:** é uma questão de que são uma dependência para poder eh a gente usar isso aí na captura. Eh, eu tava até conversando com o Henrique voltou de novo.

  
  

### **00:08:05**

  

**Guilherme Malinski:** Ah, sim. Eu,

**Luiz Morais:** Tava até conversando com o Henrique isso sobre essa questão do orquestrador do prazos.

**Guilherme Malinski:** tá.

**Luiz Morais:** E quando eu postei lá das telas certa, o pessoal tá com muita expectativa, né? Então isso aí é um bloqueio para poder a gente colocar essa orquestração também para certa, além de de ser uma uma melhoria, uma melhoria necessária uma escalar eh para escalar e

**Gustavo Akira Uekita:** Só uma pergunta,

**Luiz Morais:** também

**Gustavo Akira Uekita:** só uma pergunta do Por que seria um bloqueio? Só para eu entender.

**Guilherme Malinski:** อ

**Gustavo Akira Uekita:** Que

**Luiz Morais:** é porque ele não faz orquestração, ele não faria a orquestração de captura de uma forma eficiente.

**Gustavo Akira Uekita:** técnica

**Luiz Morais:** Ele ia misturar hoje ele não escuta todos os pontos de captura. a gente teria, o ideal era a gente ver erros de fronte também, de captura de fronte.

**Thiago Lobo da Silva:** Так.

**Gustavo Akira Uekita:** na verdade ele já escuta a maioria dos maioria dos erros, né? Mas se você pensar na parte de captura captura, ele só não houve os erros de captura que vem no reporte ocorrentes, né? H, na questão de da própria de colocar o orquestrador, eu não vejo nenhum impeditivo, pelo menos pra gente colocar.

  
  

### **00:09:11**

  

**Gustavo Akira Uekita:** Ele não seria eficiente da forma da melhor forma, mas ele não tecnicamente não é um impeditivo.

**Luiz Morais:** Porque tá pegando mais quando a gente conversa com back.

**Gustavo Akira Uekita:** Sim, mas tecnicamente ainda seria na parte de captura. Porque se eu for pensar o, vamos pensar por exemplo no Sarasa. O Sarasa quando a gente manda o transaction, ele já tá verificando. Então, tecnicamente o transaction serve pros dois, tanto paraa parte de captura de biometria quanto paraa captura de documento. Então, tecnicamente, ele estaria vendo no mesmo ponto.

**Guilherme Malinski:** Ah.

**Luiz Morais:** É,

**Gustavo Akira Uekita:** Так.

**Luiz Morais:** principalmente Serasa tem mais essa parte que passa pelo Bem que o o CAF tem mais teria que estender obviamente não mais pontos com uma questão de essa questão de dos tokens que ele tenha, mas é serviria um pouco, não seria tão eficiente. Legal mesmo é se a gente pegasse todos os pontos que ele se comunica e também a gente escutasse mais falhas de fronte mesmo, de SDK de fronte, mesmo que a gente não tá em algumas telas da SDC, de repente a gente encapsular ali o tracat pra gente poder escutar coisas como acontecer um dia desses que a gente não foi na tela mesmo e a gente não pegou, mas daria para subir uma versão, digamos mais MVP assim para pegar uma quantidade razoável de cenário.

  
  

### **00:10:36**

  

**Gustavo Akira Uekita:** É, é que eh quando você fala para mim que é um impeditivo para mim é que não pode, né, que não poderia ser usado. Ele pode ser usado tecnicamente,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** ele estaria,

**Luiz Morais:** então acho que faz

**Gustavo Akira Uekita:** ele estaria pegando os erros do back end, tá?

**Luiz Morais:** é,

**Gustavo Akira Uekita:** realmente teria esse problema de não ser eficiente para todos os pontos, mas ele ainda serviria, ele ainda teria uma serventia,

**Luiz Morais:** acho que vale trocar a palavra aí pro impeditivo,

**Gustavo Akira Uekita:** né?

**Luiz Morais:** por eh, não totalmente viável, não totalmente eficaz, né?

**Gustavo Akira Uekita:** Uhum. Então, aí eu

**Luiz Morais:** Seria esse cenário aí. Aí vale o tradeof da gente.

**Gustavo Akira Uekita:** concordo.

**Luiz Morais:** Acho vocês acham que vale a gente, mas na verdade acho que a gente, como já tá na demanda aí, eu acho que o jeito é fazer logo de vez, né?

**Gustavo Akira Uekita:** Assim, é que a palavra impeditivo parece que realmente é um problema, né? Não sei.

**Luiz Morais:** É

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** boa,

**Gustavo Akira Uekita:** não é eficaz como deveria, né?

  
  

### **00:11:33**

  

**Luiz Morais:** boa. Perfeito. Aí, só para fechar esse ponto aqui, eu eu tinha conversado sobre eu pegar separação de políticas e, se eu não me engano, o Thiago pegar essa separação de orquestração. Eh, agora, Thiagão, tá, a doa acho que ainda vai levar uns dias, né? Como existe essa expectativa de lançar a cave e já com a orquestação do providers, faria sentido a gente fazer uma troca? Aí eu terminando aqui já pego essa orquestação e aí resto aí vai pegando conforme

**Thiago Lobo da Silva:** Pode,

**Luiz Morais:** separando, né? Boa.

**Thiago Lobo da Silva:** fechou.

**Luiz Morais:** Perfeito.

**Thiago Lobo da Silva:** Aí, antes de separar a política de biometria e dacopia, a gente separa orquestração por por

**Guilherme Malinski:** Boa. Beleza. Aí tem essa e a outra é a do backoffice de documentoscopia em biometria. Então, no cenário que a gente sonha em não acontecer, que é quando tá tudo fora do ar ou enfim, deu qualquer indisponibilidade, tem o backoffice lá pros analistas conseguirem visualizar a face do documento, né, acessando lá por pelo portal de personar o documento de identidade daquele cliente, que daí eles podem, enfim, manualmente subir depois lá na plataforma, quando a plataforma voltar, sem que trave o processo lá de da esteira desse cliente, tá?

  
  

### **00:12:54**

  

**Guilherme Malinski:** E aí, aqui já tem o as telinhas prontas. Aí dá para mostrar para vocês já, mas vai seguir o mesmo formato do outro, tá? Então passar aqui primeiro pelo de documento de identidade. A partir lá do resultado que devolver na política, se esse resultado for um greyzone lá, um fonte indisponível, a gente vai gerar a tarefa dentro do backoffice decisões assistidas. Aqui ele vai poder vir em dois formatos aqui pra gente, tá? o formato que o cliente realizou a captura da frente do Versa utilizando o SDK lá da Cerasa, do perdão, da Certa ou da Serasa, qualquer um dos dois, né, já teria esse esse cenário. E tem um cenário que ele vai aí depois eu peço para ele atualizar aqui só, mas que ele vai mandar só o PDF, que daí pode ser lá CNH ou o SIM que ele pode nos encaminhar que é formato PDF, ele vem com QR code lá do documento, tá? Vão ser esses dois formatos aí. Aqui tem até uma uma sugestão de melhoria que eu queria ver com vocês. Hoje a gente consegue saber no momento que a gente coleta os documentos, qual que foi o fornecedor que tá que coletou esse documento do cliente, se foi pelo fluxo da Certa ou se foi pelo fluxo da Serasa.

  
  

### **00:14:04**

  

**Luiz Morais:** Sim, fica salvo.

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** Sim.

**Guilherme Malinski:** Tá. Eu acho que você acha que Érica, você acha que é legal a gente colocar essa informação aqui sobre o documento de identidade? Qual que foi o fornecedor que passou paraa coleta?

**Erika Miwa Takahama:** Senhor sincera, pensando agora, eu não sei para que que eles utilizariam formalização,

**Henrique Luiz Sousa:** perguntar também qual qual seria o ganho de dessa informação.

**Erika Miwa Takahama:** mas eh eu lembro que a gente falou isso,

**Henrique Luiz Sousa:** Ok.

**Erika Miwa Takahama:** mas para para deixar isso como histórico, porque eh a gente já poderia deixar isso também, sei se lá, no visualizador de lap, né, deixar isso tudo registrado certinho. Acho que se tiver uma complexidade a mais de colocar isso, eu acho que no momento talvez nem faça sentido. Só se a gente ver que tiver realmente algum ganho ali.

**Guilherme Malinski:** É porque o que que vai acontecer,

**Erika Miwa Takahama:** M.

**Guilherme Malinski:** né, nesse cenário que vai gerar uma tarefa aqui pro analista St. Ele vai ter que pegar esse documento e tomar uma decisão e qual provedor ele vai subir para submeter a uma validação do documento. Então, se aasa voltar ou a Certa voltar, ele vai poder escolher qual dos dois ele vai subir o documento manualmente.

  
  

### **00:15:13**

  

**Guilherme Malinski:** E aí, eh, pensando em, sei lá, não gerar um vício, né, da galera sempre mandar o documento manual lá na Sera, a gente tem uma um indicativo aqui, né, de qual que ser que é o fornecedor que o cliente coletou esse documento. E já quase seru uma sugestão paraa qual ele deve acompanhar para subir o documento para validá-la,

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** mas não sei se é necessário ou não, tá?

**Gustavo Akira Uekita:** eh.

**Luiz Morais:** Agora isso poderia ter conflito com a gestão, a orquestração, porque a orquestração a gente configura e a cota também, ó,

**Guilherme Malinski:** Są

**Luiz Morais:** configura para que o os provider X seja o default. E aí seria uma outra brecha para alguém ir contra essa política de qual é o provider que estamos dando prioridade, entendeu? Aí pode ser ideal de simplesmente ele submeter e aí o orquestrador que escolhesse esse prová conforme a saúde, conforme a cota, seguindo a mesma regra de de

**Henrique Luiz Sousa:** Gente,

**Luiz Morais:** orquestação.

**Henrique Luiz Sousa:** tem um outro detalhe que não necessariamente o fornecedor que nós realizamos a captura é o fornecedor que vai fazer a análise do documento.

**Guilherme Malinski:** Ah, é,

**Gustavo Akira Uekita:** Угуm.

  
  

### **00:16:20**

  

**Luiz Morais:** Isso.

**Guilherme Malinski:** tem o cenário que você falou lá paraa alta, né?

**Luiz Morais:** Eles teriam que conhecer todas essas regras,

**Guilherme Malinski:** Tá.

**Luiz Morais:** o que seria não seria tranquilo. Talvez ser melhor não lidar com isso

**Henrique Luiz Sousa:** É, aí talvez ele tenha essa necessidade para em algum cenário submeter manualmente.

**Luiz Morais:** aí.

**Henrique Luiz Sousa:** Pô, primeiro valeria a pena a gente automatizar esse cenário para eles, né? E mas ainda se não vai automatizar, eh, eles precisariam saber então qual o fornecedor fez a análise do documento. Então,

**Luiz Morais:** Pera aí.

**Henrique Luiz Sousa:** foi o Serasa que analisou ou foi a certa,

**Gustavo Akira Uekita:** Sim,

**Henrique Luiz Sousa:** né? Daí faria mais sentido talvez exibir.

**Gustavo Akira Uekita:** sim,

**Guilherme Malinski:** Tá bom.

**Gustavo Akira Uekita:** porque eu ia até entrar no ponto que nem sempre a gente vai ter uma questão de coleta, tá? Eh, tem o fluxo de AI que eles estão fazendo, que tecnicamente não vai passar pela nossa ingestão, então não vai ter ninguém que coleta só a parte de análise.

**Guilherme Malinski:** Boa. Ah, que é quando coleta de outra forma esse documento, né, manualmente ali pelo WhatsApp,

  
  

### **00:17:19**

  

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** sei lá, alguma outra operação, né? Tá bom.

**Gustavo Akira Uekita:** Exato.

**Guilherme Malinski:** Perfeito.

**Erika Miwa Takahama:** Hoje eles Ai, nossa, nem vi que tava de mão levantando.

**Henrique Luiz Sousa:** Não pode falar, Érica. A minha mão não abaixou aqui. Eu tô dog aqui.

**Erika Miwa Takahama:** Ah, tá.

**Henrique Luiz Sousa:** Acho que bugou alguma coisa. M. Yeah.

**Erika Miwa Takahama:** Ah, tá. que você tinha levantado. Eh, é só perguntar, mas eh hoje quando ele vai ver a a análise, ele não abre nenhum site, né, do fornecedor. Eu não lembro se a gente falou disso, Gui. Ele só vai ver a imagem em si, né?

**Guilherme Malinski:** Fala de novo. Desculpa.

**Erika Miwa Takahama:** Quando ele vai fazer a análise do documento aqui em formalização, ele não abre o fornecedor, né? Yeah.

**Guilherme Malinski:** Não. Então ele abre o documento, baixa os documentos e sobe manualmente no fornecedor.

**Erika Miwa Takahama:** E não tem como ver nada de tipo status que o fornecedor fez alguma coisa de análise,

  
  

### **00:18:09**

  

**Guilherme Malinski:** Isso é devolvido na política normalmente,

**Erika Miwa Takahama:** mas formalização não vê,

**Guilherme Malinski:** quando a política a política eles deveriam conseguir ver sim que é o crivo,

**Erika Miwa Takahama:** né? Ah, é verdade.

**Guilherme Malinski:** né?

**Luiz Morais:** já escolhem o fornecedor aí, eles já lidam com isso.

**Guilherme Malinski:** Como assim, Luiz?

**Luiz Morais:** Então eles já vão lá no site do fornecedor e faz upload

**Guilherme Malinski:** É, uma vez que hoje se,

**Luiz Morais:** lá.

**Guilherme Malinski:** por exemplo, tá fora do ar lá Serasa eles, eu não sei como tá hoje, tá? Eu não lembro se chega a coletar o documento, eu não faço ideia, mas eu lembro que lá eles já tinham o fluxo manual de pegar, baixar frente o verso e subir manualmente lá pela Serasa frente o verso desses documentos, tá? E aí aqui nesse cenário que eles não vão conseguir apertar nenhum botãozinho para pedir uma validação automática lá na Serasa pensando nessa esteira aqui,

**Thiago Lobo da Silva:** M.

**Guilherme Malinski:** eles vão ter que baixar manualmente um a um aqui e subir manualmente no provedor lá uma hora que ele voltar, tá? Esse é o fluxo deles

**Erika Miwa Takahama:** Tá. É porque eu tava pensando se teria algum cenário onde deu algum problema na análise do

  
  

### **00:19:04**

  

**Guilherme Malinski:** hoje.

**Erika Miwa Takahama:** fornecedor, eles teriam que conferir alguma coisa nele. Aí eu acho que seria interessante ter sim aqui falando qual que é o financiador para ele saber aonde consultar, né?

**Luiz Morais:** Ok.

**Erika Miwa Takahama:** Mas eu acho que isso não acontece, não vejo nenhum outro cenário,

**Guilherme Malinski:** É isso.

**Erika Miwa Takahama:** não.

**Guilherme Malinski:** Isso deverá ter no crivel. Qual que foi o fornecedor que validou?

**Erika Miwa Takahama:** Tá. É.

**Guilherme Malinski:** Qual que qual que deu o resultado da análise?

**Erika Miwa Takahama:** E aí ele vai conseguir ver na aba de análises lá,

**Guilherme Malinski:** Se isso é o que é para acontecer.

**Erika Miwa Takahama:** então tá tranquilo.

**Guilherme Malinski:** Daí aí, Eric, seria assim, por exemplo, eh, a gente coletou o documento dele e a gente, o orquestrador definiu que ele passaria pela certa, por exemplo, e ele tentou pedir uma validação da certa. p\*\*\*, tá fora do ar. Vai dar um fonte indisponível, um grayzone, vai dar um retorno desse ali no crio. E aí esse retorno vai gerar essa tarefa aqui. Então quando o pessoal olhar lá no cri vai ter que acerta, deê uma devolutiva de gray zone lá que é ponto indisponível e aí que gerou essa tarefa aqui.

  
  

### **00:20:07**

  

**Guilherme Malinski:** Então teoricamente eles já vão saber que é dar certa também, tá? E aí mesma coisa pra Serasa ali, ele vai saber quando foi pedido uma validação paraa Serasa e qual foi o retorno da Serasa.

**Erika Miwa Takahama:** Beleza.

**Luiz Morais:** Exibir aí é muito tranquilo. Só ex.

**Guilherme Malinski:** Boa. Beleza. Eh, aí, eh, seria a mesma coisa lá pros outros também, tá? E uma vez que o analista atribui a tarefa aqui para ele, ele vai poder atribuir, ele vai poder tomar três decisões aqui. Ele vai poder aprovar o conjunto de documentos como um todo. E aí aqui é a mesma funcionalidade da aprovação que existe lá em renda e residência.

**Luiz Morais:** Isso aí só vai mudar as mensagens. o resto ele já eh compartilhado. M.

**Guilherme Malinski:** Isso que o reprovar que tem uns motivos aqui e o de pendência aqui também tem.

**Gustavo Akira Uekita:** Yeah.

**Guilherme Malinski:** Exatamente. Então, de reprovar aqui, ele vai poder selecionar um motivo e da mesma forma preencher aqui o o opcional aqui, que é o motivo interno, que esse daqui não exibe lá nas notas,

**Henrique Luiz Sousa:** Yeah.

  
  

### **00:21:08**

  

**Guilherme Malinski:** mas fica salvo lá dentro do da aplicação. Esse motivo aqui, uma vez que ele reprova o conjunto, o conjunto deve aparecer com status reprovado também. Da mesma forma que o penciar. Pendenciar, a gente vai pendenciar o documento como um todo, selecionando o motivo desses documentos lá que já estão apeados também lá pelo time de de orquestrator, né? Esses motivos de pendência. Acredito que estão todos lá. Se não tiver depois a gente só valida lá se tá tudo lá, mas acredito que sim. Quando a gente abriu a requisição para eles de renda e residência. Eh, e aí seleciona aqui o motivo. Da mesma forma pro de reprovar, ele vai exibir aqui nas notas o motivo que já é da da motivo da pendência e o detalhamento interno fica salvo lá na aplicação também. Beleza? Aí aqui só acho que só é outro status. Esse aqui não é o reprovado. Ele vai ser o pendenciado aqui nessa nesse status de pendência, tá? Mas é o mesmo cenário que a gente fez para renda de residência. E para biometria a mesma coisa, tá?

  
  

### **00:22:08**

  

**Guilherme Malinski:** Vai ter aqui uma biometria com uma

**Luiz Morais:** Agora, e tendenciar não, na verdade internamente não existe.

**Guilherme Malinski:** análise.

**Luiz Morais:** É reprovar mesmo. Ele bota, coloca reprova, coloca uma ressalva lá.

**Guilherme Malinski:** Ah, é, a gente tá usando esse status,

**Luiz Morais:** Acho que aparece reprovar.

**Erika Miwa Takahama:** É,

**Guilherme Malinski:** então.

**Luiz Morais:** Acho que aparece reprovar no decí.

**Guilherme Malinski:** Ah, então beleza.

**Erika Miwa Takahama:** exat

**Guilherme Malinski:** Tá. Não. Então,

**Thiago Lobo da Silva:** É porque o o tipo de renda ou

**Guilherme Malinski:** beleza.

**Thiago Lobo da Silva:** biometria foi reprovado, mas a proposta tá em pendência ainda, né? como essa diferença.

**Luiz Morais:** Isso na prática as duas coisas.

**Guilherme Malinski:** Top. Beleza,

**Luiz Morais:** da tes que ficou reprovada,

**Guilherme Malinski:** então.

**Luiz Morais:** mas a a proposta tá periciando.

**Guilherme Malinski:** Boa. Beleza, galera. Eh, aí aqui da biometria é o mesmo cenário, tá? que tem o mesmo conjunto de informações aqui para reprovar e para poderciar aqui também, tá?

  
  

### **00:22:59**

  

**Guilherme Malinski:** É o mesmo cenário lá de documentoscopia, beleza? Eh, aqui eu só vou criar lá também o épico, depois vou deixar detalhado aqui as informações que eu passei para vocês junto com o link do Figma para vocês verem aqui certinho o formato. Mas acho que isso aqui é o que o Luiz comentou. Talvez já seja mais simples ali, dado que a gente já fez os outros dois, tá?

**Luiz Morais:** É, acho que tem uma diferença assim, porque ele vai lidar com, ó, por exemplo, é só um aba tarefa, mas ele antes você recebe o ICOM próprio residência e aí ele vai ter que lidar com de biometria, mais uma configuraçãozinha. Talvez a gente tem que ver com o pessoal de orquestração também que vai ter que criar essa tesca automática. Então o pessoal de orquestrador vai precisar dar uma ajuda pra gente.

**Guilherme Malinski:** Perfeito.

**Luiz Morais:** Algumas coisas que acontec aí vai acontecer lá no no orquestrador mesmo. Ele vai ter que criar um step novo aí do tipo automático.

**Thiago Lobo da Silva:** M.

**Luiz Morais:** Aí vai ser mais esforço de back do que de front.

**Gustavo Akira Uekita:** pela é que tecnicamente tem que fazer a parte de política, né, que vai ser a forte que tem as duas,

  
  

### **00:23:57**

  

**Luiz Morais:** É.

**Gustavo Akira Uekita:** né, ter os dois frontes, né, os duas iniciativas. Se tecnicamente elas podem andar paralela, mas uma vai ter que sair antes da outra porque senão fica sem

**Guilherme Malinski:** Boa.

**Gustavo Akira Uekita:** valor.

**Guilherme Malinski:** Perfeito, galera. Acho que era só isso aqui. Tem só o Depois eu só peço perí que eu dar um tapa aqui para quando vocês olharem lá tá atualizado, mas é só isso aqui no geral, tá? Não tem muita diferença dos outros não, que a gente já fez. Beleza? Eu vou criar os três ali, daqui a pouquinho eu já mando.

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** Vou aproveitar esses 30 minutinhos aqui e vou mandar ele no canal pra gente. E é isso. Vocês têm algum ponto, alguma coisa que vocês queiram aproveitar minutinhos aí. Bom, então fechamos aí. Vou mandar ali daqui a pouquinho no Slack no nosso canal, então e marco vocês ali para conforme forem liberando as tarefas que vocês estão tocando, já pode ir puxando essas próximas aqui. Beleza?

**Gustavo Akira Uekita:** Beleza,

**Guilherme Malinski:** Boa. Acho que é só tudo isso.

**Henrique Luiz Sousa:** Beleza,

**Guilherme Malinski:** Então, galera,

**Thiago Lobo da Silva:** Ш

**Guilherme Malinski:** fechou. Ganhamos 30 minutinho. Valeu.

**Gustavo Akira Uekita:** fechou.

**Henrique Luiz Sousa:** valeu, No.

**Gustavo Akira Uekita:** Valeu, pessoal.

**Erika Miwa Takahama:** Ó,

**Luiz Morais:** Valeu, valeu, pessoal. Yeah.

  
  

### **A transcrição foi encerrada após 00:25:17**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr