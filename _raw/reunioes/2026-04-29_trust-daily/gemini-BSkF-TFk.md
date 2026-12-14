# ð Observações  

 abr. 29, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA0MjlUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) [Anotações do Gemini](https://docs.google.com/document/d/12KGvM3yPa_2izddzlHKe74zQEzqW1SOvGGjHiB8SFmg/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?usp=drive_web&tab=t.rctbrgndhwun) 

  
  

### Resumo

A equipe validou testes funcionais e optou pela migração para application visando otimizar a observabilidade do sistema.  
  
**Testes e autenticação Unico**  
Testes funcionais e OCR foram validados. A equipe adotou o Postman para autenticação e documentação oficial da Unico.  
  
**Arquitetura microfrontend e migração**  
Decidiu-se migrar para application para melhorar a observabilidade e priorizar o frontend em vez do backend para acelerar processos.  
  
**Organização das Collections**  
Collections do Postman serão movidas para repositórios específicos por squad. Telas de sucesso e erro serão parametrizáveis para maior flexibilidade.

  
  

### Próximas etapas

  - \[Gustavo Akira Uekita\] Criar Documentação: Fazer documentação de testes da Acert; incluir seção de configuração da CAF em ambientes de staging e produção.
  - \[Thiago Lobo Da Silva\] Investigar Autenticação: Olhar collections da Unico para autenticação; tentar gerar o token via Postman/JWT; atualizar a thread do Slack com os resultados da investigação.
  - \[Gustavo Akira Uekita\] Documentar Configurações: Elaborar documentação sobre configurações de biometria de app; incluir instruções de como testar recuperação de conta e capturar logs.
  - \[Luiz Morais\] Levantar Dependências: Finalizar o levantamento de informações sobre o acoplamento da biometria via link no Cong; incluir as descobertas nas tarefas do spike.
  - \[Luiz Morais\] Finalizar Spike: Escrever tarefas do frontend para o spike; criar dois spikes separados para externalização do SDK e migração do BFF.
  - \[Gustavo Akira Uekita\] Criar Tarefas Postman: Criar tarefas para migrar as Postman collections para seus respectivos repositórios (Document Manager, Trust); criar tarefa vinculada para automatizar futuras atualizações das collections.
  - \[Erika Miwa Takahama\] Atualizar Spike: Adicionar informações no spike sobre as telas de sucesso e erro.
  - \[Erika Miwa Takahama\] Enviar C-URL: Mandar o C-URL com o step de Queirozinho (relacionado a documentoscopia/biometria) para Luiz.
  - \[Luiz Morais\] Refatorar Props: Criar tarefa de refatoração para custom props; separar o controle de conteúdo interno (telas de boas-vindas/finalização) das propriedades gerais.

  
  

### Detalhes

  - **Atualizações sobre Testes de Funcionalidade (F-Test) e OCR da CAF**: Thiago e Gustavo iniciaram a reunião confirmando que os testes de funcionalidade (F-test) foram concluídos com sucesso e que tudo está funcionando corretamente para as verificações de aprovação e reprovação. Gustavo também finalizou os testes do OCR (Reconhecimento Óptico de Caracteres), que agora retorna o tipo e o subtipo do documento, como, por exemplo, uma declaração de residência, mas eles notaram que a resposta do OCR retorna muitos dados, incluindo caixas delimitadoras (bounding boxes), que eles pretendem separar para facilitar a leitura ([00:00:00](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.mw8utrom17rn)).
  - **Documentação de Testes e Configuração da CAF**: Gustavo informou que irá começar a preparar a documentação de testes da CAF, a qual será adicionada para a equipe. Além disso, eles planejam incluir uma seção na documentação para a configuração da CAF em ambientes de \*stage\* e \*production\*, detalhando as diferenças para que a equipe possa realizar mudanças sem se perder ([00:01:56](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.g96g2h9ngj5e)).
  - **Desafios na Autenticação e Geração de Tokens da Unico**: Thiago estava revisando uma \*thread\* da Unico e mencionou que eles enviaram um \*curl\* para o \*Access Token\*, mas ele não obteve sucesso ao tentar testar o \*encrypted\* via SDK usando diferentes variáveis de ambiente ([00:01:56](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.g96g2h9ngj5e)). Gustavo expressou desconfiança em relação ao \*curl\* enviado pela Unico, sugerindo que o material do \*dev center\* deles é mais confiável e que Thiago deveria tentar o \*Postman\* de autenticação da Unico ([00:04:06](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.cqutctarq4o6)) ([00:08:47](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.v9tjzkwm8wua)).
  - **\*\*Status da \*Pull Request\* (PR) de \*Staging\* e Atualização do Erro de Criptografia\*\***: Thiago informou que o \*PR staging\* foi aprovado por Edu e Gabriel, permitindo a adição do \`L application\` no \`análise performance de V2\` ([00:05:35](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.9kig5t1xg9n8)). Em relação à tentativa de solucionar o erro do \*encrypted\*, Thiago planeja usar as informações do \*dev center\* da Unico e o Postman para gerar o \*access token\* e se comprometeu a atualizar a \*thread\* da Unico até a hora do almoço, se não conseguir. Luiz Morais mencionou ter tentado usar o JWT com diferentes tipos de assinatura, mas o processo não funcionou ([00:07:16](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.y429gk8vooxy)).
  - **Recomendação para Uso do Postman e Documentação da Unico**: Gustavo recomendou veementemente usar a \*collection\* de autenticação do Postman da Unico para simplificar o processo, substituindo as variáveis de ambiente necessárias, preferindo basear-se na documentação oficial em vez dos \*curls\* ou informações enviadas diretamente pela \*tech\* ([00:08:47](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.v9tjzkwm8wua)). Eles concordaram que usar a \*collection\* de \*auth\* é muito mais confiável do que confiar nas informações nebulosas que às vezes são enviadas ([00:09:51](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.mn7zdjxheemt)).
  - **\*\*Status Final dos Testes da CAF em \*Stage\*\*\***: Gustavo relatou que os testes da CAF em \*stage\* estão quase prontos e que o OCR funciona, retornando o tipo e o subtipo corretos dos documentos. Eles têm uma limitação de 295 testes restantes em \*stage\*, e se precisarem de mais, precisarão conversar com Richard. Eles ainda estão avaliando o grande volume de dados retornados para verificar quais precisam ser armazenados ([00:11:01](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.dp8zu8ia7d2v)).
  - **Avanços na Documentação do Verify AI e Suporte ao Gabriel**: Gustavo estava finalizando as questões de documentação e irá escrever a documentação tanto para os testes em \*stage\* quanto para as modificações na plataforma CAF. Além disso, eles estavam ajudando Gabriel a configurar o aplicativo para biometria, incluindo a forma de testar a recuperação de conta e lidar com erros, e pretendem criar documentação para esses procedimentos ([00:12:21](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.6fbke1cy8nt)).
  - **Discussão sobre a Externalização de Dependências do SDK no Microfrontend (Spike)**: Luiz apresentou a atualização do \*spike\* do microfrontend, mencionando que a externalização de dependências do SDK poderia reduzir a latência de configuração ao usar um CDN para pré-carregar. No entanto, isso exigiria a refatoração de alguns componentes, o que poderia introduzir desafios com cache e controle de estado. Gustavo e Henrique concordaram que o risco e o custo de refatoração para essa otimização tornam mais sensato deixar a externalização para um épico de melhoria posterior ([00:13:58](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.66pxzqpxfbyb)) ([00:16:18](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.6lv93brcafzt)).
  - **Decisão sobre o Tipo de Microfrontend: Migração para Application**: Luiz levantou a questão de revisar a decisão sobre o tipo de microfrontend, notando que o \*monorepo\* inclui tanto o \*parcel\* quanto o \*application\*, sendo este último o recomendado ([00:16:18](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.6lv93brcafzt)). A equipe decidiu que a migração para o \*application\* é a melhor escolha, apesar da necessidade de lidar com o \*base layout\* (cabeçalho/rodapé), pois isso melhorará significativamente a observabilidade e facilitará recursos como biometria via link ([00:17:40](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.oz8qe5930az2)).
  - **Estratégia de Migração: Frontend Primeiro e BFF como Spike Posterior**: A equipe discutiu se deveria migrar o \*BFF\* (Backend for Frontend) junto com o \*frontend\*. Luiz explicou que o custo de migração do \*BFF\* seria muito alto devido à mudança para uma arquitetura onde cada \*widget\* tem seu próprio \*BFF\* e o uso de \*GraphQL\* ([00:18:58](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.cmqdnfruqyca)). A decisão foi migrar o \*frontend\* primeiro e tratar a migração do \*BFF\* como um \*spike\* ou tarefas futuras, a fim de acelerar a migração principal ([00:20:29](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.ggigw5to7043)).
  - **\*\*Pendências de Biometria Via Link e Configuração de \*Trust\* e \*Kong\*\*\***: Luiz informou que a funcionalidade de biometria via link ainda não está contemplada na arquitetura que a Unico desenvolveu, pois o fluxo está totalmente acoplado ao \*leitor\*. Eles esperam que o uso do \*application\* minimize o esforço, mas há uma pendência de retorno. Gustavo ressaltou que, se houver mudanças na biometria via link, o backend de \*Trust\* e o \*Kong\* precisarão ser atualizados para a nova URL para evitar o envio de links para a experiência antiga ([00:21:48](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.46hark6jgixg)).
  - **Discussão sobre a Localização das Collections do Postman**: Gustavo levantou a necessidade de encontrar um novo repositório para as \*collections\* do Postman, pois o repositório atual, \`Dev Crs Experience\`, é defasado e pertence a outra tribo ([00:23:00](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.yucha4gxwq8j)). Henrique e Luiz concordaram que faz mais sentido ter as \*collections\* no contexto da própria squad, seja em \*Trust\* (em documentação) ou separadas, para facilitar o acesso, a atualização e o \*onboarding\* ([00:24:22](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.1za8t81c7qwt)).
  - **Decisão de Estrutura para as Collections do Postman**: A equipe concordou em colocar cada \*collection\* do Postman dentro do seu próprio repositório, como \`document\` e \`trust\` ([00:26:48](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.civzke6dn52f)). Eles concordaram que isso é mais \*AI friendly\*, facilita a automação de atualizações e garante que as \*collections\* não fiquem desatualizadas ([00:25:29](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.126j3os6kc42)). Gustavo se comprometeu a criar as tarefas necessárias para dividir e atualizar as \*collections\* ([00:28:15](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.fmf0evn942kr)).
  - **Resolução de Problema de Status Offline no Slack**: Luiz relatou que todos pareciam estar offline para eles no Slack, mas para outros membros da equipe, Luiz estava offline ([00:28:15](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.fmf0evn942kr)). Thiago e Gustavo diagnosticaram o problema como um cache do Slack e instruíram Luiz a limpar o cache e reiniciar o aplicativo, o que resolveu o problema ([00:29:24](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.ohk13w5qgecq)).
  - **Planejamento para Telas de Sucesso/Erro e Parametrização**: A equipe, incluindo Érika Miwa Takahama, discutiu a implementação das telas de sucesso e erro na migração para o \*application\* ([00:30:55](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.t1l10cxl0fic)). Eles concordaram que é crucial manter as próprias telas de sucesso e erro para manter o padrão e que isso deve ser parametrizável para que os parceiros possam escolher se exibem a tela da squad ou a deles, como a exibição de ícones e textos ([00:31:41](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.3ib8vylucez5)). Gustavo e Luiz concluíram que a complexidade adicionada é baixa e que seria criada uma tarefa para refatorar como as propriedades de customização são passadas, tornando-as mais específicas ([00:32:36](https://docs.google.com/document/d/1TYm0MhR18u3gFOK1rywU_t15RGve8NATlM7BSkF-TFk/edit?ouid=108913238464406425154#heading=h.6mzq83yitjgq)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=g-pB-PeGFtJSCj9Hc1tlDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 29 de abr. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Pá, bom dia. Tchau.  
**Thiago Lobo Da Silva:** Bom dia.  
**Gustavo Akira Uekita:** Beleza.  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** Fez os teste da F test da certo. Já eh, tá tudo funcionando certinho. Já já tá tudo certo para tanto de approved, reprov.  
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** Eh, agora no questão de OCR também já terminei os testes da do OCRES. Eh, CRDs funciona assim, eh, retorna o tipo de documento, qual o o subtipo de documento também, ou seja, se ele além de ele falar que é uma declaração de residência, né, que é aprove. Por exemplo, aqui lá no grupo, lá no lá no grupo, o pessoal ver também. Eh, ele retorna muita coisa na resposta, na verdade. Eu vou, eu tô separando a resposta em várias partezinhas para ficar mais fácil de ler, que ele retorna até o tipo de ele retorna todos os dados, o box que ele pegou, ou seja, box de leitura, que eu acho que não precisava, mas tudo bem. É que o OCR deles é feita via box, né?  
   
 

### 00:01:56

   
**Gustavo Akira Uekita:** Que é fal box a partir de coordenadas. Aí eles colocam todas as coordenadas. Aí eu tô tipo, carac.  
**Thiago Lobo Da Silva:** Pode crer.  
**Gustavo Akira Uekita:** Aí a resposta dele tem quê? 738. Resposta grande do caramba. Ah, como é por causa da formatação, mas é muita coisa que eles colocaram. Tem tipo umas coisas que a gente não precisa, tipo ah, translations, bbox. um monte de coisa que é tipo totalmente secundário pra gente. Tamanho. Aí eu já vou fazer o documento de teste documentação de testes da da acert. Eu também vou adicionar isso para vocês. Você também vou adicionar uma parte para configuração da CAF em stage, em prod. Qual a diferença aí para só para vocês também não se perderem, caso vocês precisem fazer as mudanças na  
**Thiago Lobo Da Silva:** Não,  
**Gustavo Akira Uekita:** caixa.  
**Thiago Lobo Da Silva:** show de bola. Tava vendo a trad aqui do da unicorn.  
**Gustavo Akira Uekita:** responder a  
**Thiago Lobo Da Silva:** Eles mandaram quinta-feira.  
**Gustavo Akira Uekita:** você.  
**Thiago Lobo Da Silva:** Ah, ah, o C de Access token, né, pra gente testar via Postma.  
   
 

### 00:04:06

   
**Thiago Lobo Da Silva:** o encrypted pelo SDK.  
**Gustavo Akira Uekita:** Uhum.  
**Thiago Lobo Da Silva:** Eu tentei,  
**Gustavo Akira Uekita:** Sim.  
**Thiago Lobo Da Silva:** tentei com todas as variadas de ambiente ontem, mas não deu muito certo, mas eu vou tentar de novo aqui. Qualquer coisa dou um toque no Luiz para ver se ele já tinha feito algo ontem, eh, anteriormente.  
**Gustavo Akira Uekita:** Uhum. Esse esse tipo de teste de C. Hum. Caraca, esse aqui é meio estranho.  
**Thiago Lobo Da Silva:** Не.  
**Gustavo Akira Uekita:** Ah, que eu se você for ver na único, né, no dev center deles, você vai ter os achment collection deles, né?  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** tanto da by client, né, quanto da autenticação. Então,  
**Thiago Lobo Da Silva:** Aham.  
**Gustavo Akira Uekita:** acho bem estranho esse cur que eles mandaram. Opa,  
**Thiago Lobo Da Silva:** É,  
**Luiz Morais:** Bom dia,  
**Thiago Lobo Da Silva:** eu vou mandar vou mandar pro Cláudio aqui,  
**Gustavo Akira Uekita:** bandidos.  
**Thiago Lobo Da Silva:** ver se ele consegue me ajudar em alguma coisa. Aí a gente  
**Gustavo Akira Uekita:** Tem esse que tem esse cara aqui, né?  
   
 

### 00:05:35

   
**Thiago Lobo Da Silva:** isso.  
**Gustavo Akira Uekita:** É assim, Uma  
**Luiz Morais:** Yes.  
**Thiago Lobo Da Silva:** Vou mandar esse daqui também.  
**Gustavo Akira Uekita:** coisa que eu sempre falo, desconfio da único.  
**Thiago Lobo Da Silva:** Vou terminar, vou cá vai conseguir ajudar. toda essa trade. Aí  
**Gustavo Akira Uekita:** Esse tem esse cara também, se precisar.  
**Thiago Lobo Da Silva:** boa. Vamos ser só nós 10 e  
**Gustavo Akira Uekita:** É,  
**Thiago Lobo Da Silva:** se eu  
**Gustavo Akira Uekita:** já 10:06, né? Aparentemente  
**Thiago Lobo Da Silva:** compartilho aqui. Pera aí.  
**Gustavo Akira Uekita:** sim.  
**Thiago Lobo Da Silva:** Bora lá o refresh aqui. Começar por mim aqui. Eh, ontem logo de manhã o Edu aprovou o o Per staging. Precisava do Gabriel também. Eu dei um toque nele aqui, ele aprovou e aí deu tudo certo para adicionar o L application. Nesse análise performance de V2. Eu só não entendi muito bem o propósito porque lá tem um external ID também, mas bom, foi incluído, não sei se vai ter uma transição.  
   
 

### 00:07:16

   
**Thiago Lobo Da Silva:** Então, eh, mas coloquei evidência no PR lá, deu tudo certo. E sobre atuar no erro do encrypted le, eu tô tentando fazer com que a o access token da que a Tec enviou lá no na trade. Ainda não tive sucesso, mas vou me empenhar um pouco mais no com que o Akira mandou aqui da do dev center deles e mandar pro Cloud essas toda essa tradicar pelo Postman ali ou pelo JWT, mas se eu não conseguir até o almoço ali, eu mando novamente algo na trad ali e marco vocês também.  
**Gustavo Akira Uekita:** B  
**Luiz Morais:** Eles falaram para gerar pelo JWT da streing, pelo que eu entendi, tem que usar a assinatura, esqueci o tipo lá da assinatura. Aí quando a gente escolhe o tipo, JWT pede o signature pra gente colocar aqui.  
**Thiago Lobo Da Silva:** M.  
**Luiz Morais:** E aí, antes de eu passar para você, eu tava em dúvida se era, a gente usava ali a a pen, a chave, a chave Pen, que é da daquela daquele certificado privado, ou se era a APIQ, se era a PQ de um boa. Eu testei praticamente todas. Eu não lembro se qual foi que eu não testei,  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** mas não funcionou.  
   
 

### 00:08:47

   
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** Aí vamos  
**Gustavo Akira Uekita:** a minha recomenda a minha recomendação é pega o o a o postm de autenticação deles,  
**Thiago Lobo Da Silva:** Tá  
**Gustavo Akira Uekita:** né? Eh,  
**Thiago Lobo Da Silva:** bom.  
**Gustavo Akira Uekita:** substitui todas as o as variáveis, porque eles lá eles têm uma variável de ambiente e eles têm também a parte de geração do JWT automático lá.  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** Então já lá já vai est a maioria das coisas prontas. Você só vai precisar da prate key, né, que a gente tem. E basicamente é isso que eu lembre. Service ser service ID também.  
**Luiz Morais:** Poxa, mas que tu fala é uma collection deles,  
**Gustavo Akira Uekita:** Mas isso é tem duas collections deles,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** na verdade tem a Uhum.  
**Luiz Morais:** Tá nesses links aqui.  
**Gustavo Akira Uekita:** Sim, eles têm do dois tipos de collection.  
**Luiz Morais:** Hum.  
**Gustavo Akira Uekita:** tem collection autenticações, tem collection de requisições.  
**Thiago Lobo Da Silva:** Ó, tem a Alf também,  
**Luiz Morais:** О.  
**Gustavo Akira Uekita:** Sim,  
**Thiago Lobo Da Silva:** né?  
   
 

### 00:09:51

   
**Gustavo Akira Uekita:** bem melhor pela WF, tá pessoal? Porque ficar não confie em curs que eles mandam, porque a maioria das vezes a teca, sei lá, manda algumas informações meio nebulosas. Aí eu prefiro me basear mais na parte da própria documentação do que às vezes no que eles falam. Tá bom,  
**Thiago Lobo Da Silva:** Uhum.  
**Henrique Luiz Sousa:** Bom dia,  
**Thiago Lobo Da Silva:** Opa, bom dia.  
**Gustavo Akira Uekita:** depois  
**Thiago Lobo Da Silva:** Beleza. É, até me até do almoço ali, com certeza eu dou uma olhada nesses nesses collections, tento gerar algo e não eh eu atualizo a trado. Parece que o Juliano tá até on aqui. Deixa eu ver a teca. Não, mas aí eu chamo marco ele de novo. Beleza.  
**Gustavo Akira Uekita:** Oh.  
**Thiago Lobo Da Silva:** Eh, OK. Acho que o Gu não tá, né? Pular ele aqui. A Kira testes da CAF,  
**Gustavo Akira Uekita:** Eh,  
**Thiago Lobo Da Silva:** certo?  
**Gustavo Akira Uekita:** basicamente asos testes certas já estão terminando.  
   
 

### 00:11:01

   
**Gustavo Akira Uekita:** Eu tava testando o ACR hoje de manhã, eh, umas coisas chatas que a gente tem em relação aos testes com eles mesmos da Cert sta Stage é que a gente tem um limite de testes por lim é limitado, né? A gente tem 295 testes agora pra gente testar. Aí se a gente precisar de mais testes, a gente vai ter que conversar com o Richard para ele colocar mais testes em stage pra gente. Eh, mas no geral o CR funciona, ele devolve lá o tipo e o subtoopo do documento, ou seja, é uma declaração de retência como uma conta de eletricidade, por exemplo. Aí vai tá lá tudo certinho.  
**Thiago Lobo Da Silva:** Legal.  
**Gustavo Akira Uekita:** Também vamos ter questões das próprias dos próprios valores, né, que vão estar dentro lá do documento. Eh, eu ainda tô verificando cada um deles, mas aparentemente todos estão certos.  
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** Só uma questão de que chega muito dado. Eh, não sei se a gente vai precisar de todos também. Nem sei se a gente precisa guardar esses muito desses dados. É uma questão pra gente verificar. E mas no geral os testes em stage já estão prontos.  
   
 

### 00:12:21

   
**Gustavo Akira Uekita:** Eh, da parte do verify AI, da parte do eu tava só terminando agora as últimas questões de documentação e eu vou escrever as duas documentações, tanto de testes em stage quanto de modificação lá na própria plataforma da COF.  
**Thiago Lobo Da Silva:** Show de bola.  
**Gustavo Akira Uekita:** Ah, e hoje de manhã eu também tava ajudando o Gabriel a fazer as configurações lá de app em biometria para ele mexer em biometria app em relação a parte de ah, como testar recuperação de conta, alguns erros que tavam dando, como pegar lob. Tava pensando se eu for fazer uma documentação disso, provavelmente vou vou fazer uma documentação disso para ficar mais fácil pra gente depois.  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** da minha parte.  
**Thiago Lobo Da Silva:** Luís  
**Luiz Morais:** Bom dia de novo. Eh, no spike aí da do microfrontend. Ontem eu tive uma cal com o Mateus, uma cal ótima. Ele ontem eles colocaram novas documentações que não tinham, apresentaram também coisas novas que não tinham eh ainda. E eh antes de terminar a revisão do Spike a escrita das tarefas, eu tenho uns pós deles aqui. Já vou começar a falar deles. Ã, o primeiro é sobre a externalização do SDK.  
   
 

### 00:13:58

   
**Luiz Morais:** na verdade é trazer essa informação que a gente pode externalizar dependências do SDK se quiser. Isso pode, isso vai ajudar a reduzir latência do setup, setup fazer mais rápido. Eh, porque ao externalizar o root, o application ele precarrega isso usando CDN. Então, isso pode ser uma coisa muito boa pra gente testar. Porém, exige refaturação de alguns componentes, especialmente o do setup do SDK, o que pode trazer desafios, né, quando a gente liar com cash, controle de estado e até outros não previstos. Então, ao meu ver, a gente deveria fazer isso depois. Vocês concordam para que seja assim? Eu já deixo escrito a tesquec aí, mas a gente coloca aí um um epico de  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** melhoria.  
**Gustavo Akira Uekita:** você pode colocar com um slide, tá?  
**Henrique Luiz Sousa:** K.  
**Gustavo Akira Uekita:** Porque assim, ã, pra gente fazer a pré-carregamento de alguma coisa, a gente precisa saber primeiro se a gente vai usar aquela coisa também pra gente não consumir alguma coisa desnecessariamente, principalmente em relação ao Serasa. Porque no setup do próprio CAD a gente já faz um algumas chamadas em relação a setup deles mesmo. Então teria que refaturar isso também.  
   
 

### 00:15:13

   
**Gustavo Akira Uekita:** se a gente vai baixar só as dependências ou se a gente vai já fazer os pré-setups. São outras questões também que a gente tem que verificar, porque basicamente tem algum, por exemplo, o STK será de pirometria, ele só começa a carregar algumas coisas quando a gente chama o setup deles mesmo com o ponto setup, não quando a gente baixa a própria dependência deles via CD  
**Luiz Morais:** Isso, isso daí nem é recomendável, essas outras coisas que eles baixam em tempo de execução, seria mais libes que, por exemplo,  
**Gustavo Akira Uekita:** dele.  
**Luiz Morais:** a lib na nossa na nossa variável de ambiente, aquela liberia pré-carregar mesmo assim pode trazer desafios, ela pode ter relação com alguma coisa que acontece em tempo de execução. Eh, então é um tradeofí que a gente teria que medir entre o ganho de latência e esses outros desafios que causaria refatoração e um custo maior que atrasaria nossa migração.  
**Gustavo Akira Uekita:** Pode falar,  
**Luiz Morais:** É,  
**Henrique Luiz Sousa:** É,  
**Luiz Morais:** desculpem.  
**Gustavo Akira Uekita:** Henrique.  
**Henrique Luiz Sousa:** eu na verdade tava vendo uma outra mensagem que chegou aqui, eu perdi o que você tinha, a sua pergunta do fazer agora ou depois. Você puder eh repetir,  
   
 

### 00:16:18

   
**Luiz Morais:** Tá?  
**Henrique Luiz Sousa:** por favor.  
**Luiz Morais:** A gente pode externalizar dependências. Eh, por exemplo, a libertar uns 3 MB, a gente pode jogar numa configezinha que ela pré-carrega lá no no rout. O orquestrador já carrega, coloca em CDN, já gerencia tudo isso. Quando a gente entrar, ela já tá précarregada, mas a gente pode ter desafios eh com cash, com latência, com alguma relação com algo que acontece em tempo de execução. Então eu acho que é melhor a gente deixar isso num spike aí para depois.  
**Henrique Luiz Sousa:** Ah, boa.  
**Luiz Morais:** Concorda? Boa.  
**Henrique Luiz Sousa:** Beleza.  
**Luiz Morais:** Mas é uma boa notícia, né? Porque a gente pode ter melhorias aí na experiência. Pronto. Então, indo pro próximo, a gente precisa rever um pouco, não vai ser grande coisa, mas a decisão do tipo de microfrontend. Eh, eles colocaram no monoreco tanto o parcel, como já temos hoje, quanto o application. Eh, a recomendação deles é usar o application, porque o application as nossas rotas vão aparecer no navegador e isso facilita, melhora muito a observabilidade, vai facilitar algumas coisas como biometria via, etc. Porém, tradeof é que ao usarmos o application eles não controlam o base layout, o head footer, eh, mas eles t pronto lá.  
   
 

### 00:17:40

   
**Luiz Morais:** A gente pode usar o que eles têm, mas a gente pode controlar coisas como exibir, mostrar e não não fica por conta deles, por conta da gente. Exibir, mostrar ou exibir, ocultar o read footer, podemos customizar também. Então tem essa vantagem da observabilidade, mas tem essa desvantagem que a gente teria que eh lidar com o base layout. Eh, optando pro só um último adendo aqui, optando eh, não, na verdade já falei. É isso. Ao meu ver, a gente deveria usar o application porque facilita a observabilidade, vai ser melhor para a biometria do quintoscopia via link, mesmo que vai ter esse trabalhar mais aí, mas vai lá vai valer a pena. E aí, vocês acham o  
**Gustavo Akira Uekita:** Eh, na verdade,  
**Luiz Morais:** quê?  
**Gustavo Akira Uekita:** eh, a gente tinha discutido isso um um tempo atrás, eh, que a gente ia realmente fazer essa migração para application por, eh, primeiro por uma questão que tem muitos outros outras rotas, né, que eles queriam que a gente controlasse. A gente pode controlar tela de sucesso, como a Érica tava falando de manhã. A gente pode controlar telas de erro, mas de forma mais fácil, mais explícita, além de melhorar pro nosso run, próprio run, vai, a gente já vai poder ver, por exemplo, quais são os erros.  
   
 

### 00:18:58

   
**Gustavo Akira Uekita:** Então, no geral, eu acho que é o tradeoff é aceitável, sim, não é um tradeoff ruim, não. Controlar base layout, eu acho que não é não é tão difícil também. A gente tecnicamente faz isso em biometria vi.  
**Luiz Morais:** E eles têm base layout, que a gente no caso iria importar. Então, havendo uma atualização já repercute pra gente, para todo mundo. Então, não seria um controle full, uma gestão completa. Eh, então no caso a gente segue com essa eh com esse entendimento aí,  
**Thiago Lobo Da Silva:** อ  
**Luiz Morais:** com essa decisão de usar o application, né? Boa. Tem um último aqui, tradeof, que é esse aqui é um pouco mais maior, eh, a questão de migrar o BFF junto ou só migrar o frontend primeiro. E aí, por que levanta essa questão? O curso de migrar o BFF ficou muito alto nessa nova arquitetura deles. Eles estão usando duas abordagens muito diferentes. Primeira, cada widget com o seu BFF. Hoje a gente tem um ID só, um BSS só para todo, então já é um custo de refatoração grande. Outro custo que vai praticamente possar a gente reescrever quase tudo, transcrever, é que eh tá usando graphel.  
   
 

### 00:20:29

   
**Luiz Morais:** É graphel. Eh, a gente não hoje a gente faz o API composition, que é quando a gente precisa de informações que estão em vários end points e mesclar, a gente tá fazendo na unha. E no monorpo, eh, tem um repositório de car graphicel, onde a gente coloca a querer lá e no BFF a gente só aponta para essa query. Então, o custo é alto, a refutoração é muito. Então, por isso se mostra mais eh o caminho, melhor caminho a gente fazer primeiro a migração do fronte e deixar isso aí mais um um spike ou ou as tescas, ou talvez um spike pra gente acelerar logo essa migração dessa deixar um spike dessa migração do EFF. É que vocês acham? Concordam assim? Beleza, né?  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** Pronto. Então eu vou finalizar escrevendo as tesques do front, deixar esses dois spikes aí. E tem outra coisa que é mais trazendo mais para informar vocês que hoje eles não pensaram nada ainda sobre que que sirva paraa biometria violink. trocando ideia com o Mateus ontem lá, ele falou que o fluxo tá totalmente amarrado ao leador. Eh, se a gente a gente no caso vai optar para application, vai facilitar muito.  
   
 

### 00:21:48

   
**Luiz Morais:** É muito provável que tenha pouca pouca coisa a fazer, mas ele falou que ainda não roda desse jeito, ficou de dar um retorno. Ele vai até entrar em de férias amanhã. Eu vou ver com ele esse retorno hoje, se ele vai conseguir dar esse retorno hoje ou se vai ser outra pessoa. Então tem, digamos, uma pendência aí essa feature que eles eh da forma que eles fizeram ainda não contempla, mas eu acredito que como a gente vai usar o application vai ser pouca coisa. É provável que talvez até a forma que a gente usar o application já  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** já.  
**Gustavo Akira Uekita:** lembrando que se a gente mudar o mudar as coisas de biometria link, a gente tem que mudar lá em Trust também. A gente tem que mudar no backend tr para sinalizar para pra nova URL,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** senão a gente vai estar mandando links para uma paraa experiência antiga,  
**Luiz Morais:** Boa. Isso mesmo.  
**Gustavo Akira Uekita:** tanto que tem que ver uma um rollout ou algum tipo de migração para para esse novo sistema,  
**Luiz Morais:** Perfeito.  
**Gustavo Akira Uekita:** pra gente também não ter nenhum tipo de impacto para quem utiliza biometria violí.  
**Luiz Morais:** Isso. Ele avisou que a gente até precisaria fazer alguma coisa no Cong também.  
   
 

### 00:23:00

   
**Luiz Morais:** Vou terminar de levantar isso daí, já deixo nas tescas.  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** Mas eh independente ele disse que precisa verificar lá essa esse acoplamento no lead que tem lá. Beleza? Era só esses os pois deles. Eu vou terminar de de colocar essas coisas novas que trouxe ontem no spike, já finalizar as tesqu deixar esses dois spikes eh criad já aí também.  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** Vou correr para ser logo para gente já tesquinho.  
**Gustavo Akira Uekita:** Justo.  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** Eu só tenho uma um pós dele, pessoal. Eu mandei uma pergunta lá no no nosso grupo lá do Prodtec sobre aonde a gente vai colocar o as collectives do Pushman que elas  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** já elas já estão bem defasadas em relação. O nosso antigo repositório que é o Dev Crs Experience tecnicamente é de outra tribo. E né, que lá a gente tem tanto a parte de nossa, quanto a gente tem a parte de decisioning ou parte de  
**Luiz Morais:** eu gostava disso.  
**Gustavo Akira Uekita:** pricing.  
**Luiz Morais:** a gente pegar e já já vim também de pontos de outros pra gente ajuda a gente a  
**Gustavo Akira Uekita:** Ah, sim.  
   
 

### 00:24:22

   
**Gustavo Akira Uekita:** É bem legal,  
**Luiz Morais:** conhecer.  
**Gustavo Akira Uekita:** mas o problema é, eu acho que a gente não pode,  
**Luiz Morais:** Não pode  
**Gustavo Akira Uekita:** a gente não pode, não sei, eh,  
**Luiz Morais:** mais.  
**Gustavo Akira Uekita:** assim, se a gente ficar, a gente pode até ficar atualizando de crat experience, mas no final, né, a gente vai ter que mudar para algum lugar, né, porque não faz muito sentido ser de uma tribo que não existe mais. E tem um da nossa tribo ou próprio Trust ou sei lá, Trust Components também, já que a gente tem uma sinergia bem grande com components.  
**Luiz Morais:** Se fosse da tribo de components, né, seria legal,  
**Thiago Lobo Da Silva:** Yeah.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** porque facilita se a gente precisar fazer algum teste num outra outro repositório ou até mesmo entender um pouco a relação entre  
**Gustavo Akira Uekita:** E além de facilitar pros outros também, né? Porque tipo, se o pessoal vem,  
**Luiz Morais:** Угу.  
**Gustavo Akira Uekita:** pergunta sobre alguns scur tr, tendo scur trust em um lugar que todo mundo possa ver, por exemplo, da tribo, ficaria mais fácil.  
**Henrique Luiz Sousa:** É, acho que faria sentido ter um do um um para nós mesmo de trust talvez adicionar bem próprio trust ali em doc,  
   
 

### 00:25:29

   
**Gustavo Akira Uekita:** Uhum.  
**Henrique Luiz Sousa:** né, ou a gente ter um separado, mas acho que faz sentido deixar dentro do nosso  
**Gustavo Akira Uekita:** Beleza?  
**Henrique Luiz Sousa:** contexto  
**Gustavo Akira Uekita:** A a gente pode pensar em deixar ainda dentro de trust ou a gente deixar cada postman dentro de uma dentro dos próprio repositório também,  
**Henrique Luiz Sousa:** próprio é acho Pode ser também eh facilita a vida,  
**Gustavo Akira Uekita:** né?  
**Henrique Luiz Sousa:** né? Quem faz o checkout de documents tem lá os já as collections dele,  
**Gustavo Akira Uekita:** Post.  
**Henrique Luiz Sousa:** né? É,  
**Gustavo Akira Uekita:** Uhum.  
**Henrique Luiz Sousa:** acho que pode fazer sentido também.  
**Gustavo Akira Uekita:** É que senão a gente tá deixando muito defasado a as requisições lá no Pushman. Não tem document manager,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** por exemplo, não tem não tem os novos vendors também, tipo acerta não tá lá.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Então é bom a gente pensar ness nessa abordagem pra gente poder pelo menos atualizar, deixar todo mundo com as mesmas requisições e também facilita um futuro onbarding sem precisar de alguém ou propriamente de alguém precisar das nossas collections.  
**Luiz Morais:** Isso é até AI friendly, porque o o os modelos podem ler isso aí com muito mais rapidez, gastando menos token, do que tentar inferir através do có.  
   
 

### 00:26:48

   
**Gustavo Akira Uekita:** Sim. Aí a gente, eu, eu gosto muito da da ideia de colocar dentro da da nossa da nossa própria squad também, porque pensando em uma estrutura que a gente sempre muda às vezes muda muitas vezes, né? Eh, é bom que a gente tenha dentro da gente a próprias as próprias collections que a gente não precisa mais ficar nessa também nesse sentido de ah, onde a gente coloca, etc. Sempre vai ser nosso, entre aspas, né, que document veio pra gente, pode vir que ser que venha outras collections pra gente também,  
**Luiz Morais:** Cara,  
**Gustavo Akira Uekita:** mas é bem legal.  
**Luiz Morais:** pensando bem, seria uma da talvez a melhor opção mesmo, até porque a gente poderia criar um skill, criar algum tipo de plugin para o próprio modelo, depois que alterar lá, ele já automaticamente atualizar isso, ser automatizado.  
**Gustavo Akira Uekita:** Sim, sim.  
**Luiz Morais:** Ficaria muito bom,  
**Gustavo Akira Uekita:** A gente precisa fazer isso manualmente.  
**Luiz Morais:** cara. É.  
**Gustavo Akira Uekita:** Que vocês acham? colocar no próprio repositório, a gente fazer cada collection, cada postman collection no repositório em si e a gente divide  
**Luiz Morais:** Perfeito, fechou, né?  
**Gustavo Akira Uekita:** certinho.  
**Luiz Morais:** Aí nessa skill aí já nessa tesque aí já inclui a criação de um skill ou de um plugin, algo assim, para automatizar a atualização, né?  
   
 

### 00:28:15

   
**Gustavo Akira Uekita:** É, já eu vou colocar, eu vou criar uma tesque linkada com ela, que aí já a gente divide em duas tesques,  
**Luiz Morais:** Угу.  
**Gustavo Akira Uekita:** aí a gente já divide as post, as collections, a gente vai ter vários testes tecnicamente por causa que cada um vai sem um, né? Um vai sem document, outro vai sem trust. Eh, tr vai ter bastante coisa, na verdade, mas assim, a gente deixa tudo certinho para caso precisa, alguém precise ou a gente precisa. Aí a gente vai atualizando, fica bem mais fácil. Beleza, pessoal? Então, eu vou criar essas vou criar essa essas tarefas, vou deixar lá no backlog. Quando a gente puder, a gente puxa. Mais alguma, mais algum ponto, pessoal?  
**Henrique Luiz Sousa:** Não.  
**Luiz Morais:** Desculpa falar depois do amém. O slack de vocês tá funcionando. Eu mandei mensagem para É, mandei mensagem para Gui. Hoje ninguém me respondeu.  
**Gustavo Akira Uekita:** que tá  
**Erika Miwa Takahama:** Eu te  
**Luiz Morais:** Tá tudo Não chegou.  
**Erika Miwa Takahama:** respondi.  
**Gustavo Akira Uekita:** tranquilo.  
**Luiz Morais:** É isso.  
   
 

### 00:29:24

   
**Luiz Morais:** Não chegou. Tá todo mundo offline para mim? Será que é só o meu?  
**Thiago Lobo Da Silva:** É, acho que porque para mim tá todo mundo online,  
**Luiz Morais:** Tá offline para vocês também?  
**Thiago Lobo Da Silva:** mas você tá  
**Erika Miwa Takahama:** Você tá  
**Thiago Lobo Da Silva:** offline.  
**Luiz Morais:** Tá todo mundo offline para mim aqui?  
**Gustavo Akira Uekita:** É.  
**Henrique Luiz Sousa:** É,  
**Erika Miwa Takahama:** offline.  
**Henrique Luiz Sousa:** você tá off também aqui.  
**Luiz Morais:** Então é o meu, então é o meu.  
**Thiago Lobo Da Silva:** Faz uma coisa, eh,  
**Luiz Morais:** Tá todos offline para mim.  
**Thiago Lobo Da Silva:** vai no vai no help ou no ajuda lá no na barra de cima,  
**Luiz Morais:** Boa.  
**Thiago Lobo Da Silva:** vai em soluções de problemas e limpar cachê e reiniciar. Geralmente funciona para  
**Luiz Morais:** Ah, massa.  
**Gustavo Akira Uekita:** É, é por causa que o SL que às vezes dá essa de cachê,  
**Thiago Lobo Da Silva:** mim.  
**Gustavo Akira Uekita:** você fica offline para todo mundo.  
**Luiz Morais:** Agora  
**Gustavo Akira Uekita:** Eu teve uma vez que eu mandei uma mensagem umas 7 horas esperando o cara me respondeu. Eu que tô offline para todo mundo quase. Ah, mas isso lá no começo também,  
   
 

### 00:30:08

   
**Erika Miwa Takahama:** Aí você acha, nossa, tá todo mundo descansando,  
**Gustavo Akira Uekita:** né?  
**Erika Miwa Takahama:** né? Vou vou tirar um dayof também. A empresa fechou hoje.  
**Gustavo Akira Uekita:** Tava, era meu primeiro ano aqui, não acreditas. Eh, eu não tinha nem dois meses de casa. Falei assim, pessoal perto do era perto do Natal. Falei: "Ah, pessoal, tá é,  
**Luiz Morais:** Esse eh agora chegou tua mensagem.  
**Gustavo Akira Uekita:** é engraçado que não tinha  
**Luiz Morais:** Agora chegou tua mensagem,  
**Gustavo Akira Uekita:** dele."  
**Luiz Morais:** Éca. Eu queria aquele que tem o step de Queirozinho, porque eu vou verificar lá se o que é que a gente precisa fazer.  
**Gustavo Akira Uekita:** Bom dia,  
**Erika Miwa Takahama:** Tá.  
**Luiz Morais:** Valeu, pessoal.  
**Erika Miwa Takahama:** É do Vou te mandar,  
**Gustavo Akira Uekita:** Henrique.  
**Erika Miwa Takahama:** mas é da documentos confia,  
**Luiz Morais:** Aí pode ser biometria ou  
**Erika Miwa Takahama:** né?  
**Luiz Morais:** documentoscopia, qualquer um que tenha.  
**Erika Miwa Takahama:** Tá beleza.  
**Gustavo Akira Uekita:** Stop.  
**Thiago Lobo Da Silva:** conversando e tal e ele fala assim  
   
 

### 00:30:55

   
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** Fechou,  
**Erika Miwa Takahama:** Então, fechou.  
**Gustavo Akira Uekita:** fechou. Eh,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** você vai escrever a atividade da das telas quando fazer a para fazer a migração, vai ter a tela de sucesso ou de erro?  
**Erika Miwa Takahama:** Vou eh, é que a gente tá no spike, né,  
**Gustavo Akira Uekita:** Ah, ah,  
**Erika Miwa Takahama:** ainda.  
**Gustavo Akira Uekita:** não. Sim. É que para escrever no spike mesmo, tipo, Luiz,  
**Erika Miwa Takahama:** Ah, tá.  
**Gustavo Akira Uekita:** para eu escrever.  
**Erika Miwa Takahama:** Posso, posso adicionar lá.  
**Luiz Morais:** Agora a nossa o vai continuar recebendo lá os callbacks, viu, de sucesso, de erro. Então,  
**Gustavo Akira Uekita:** Beleza.  
**Luiz Morais:** se eles mandarem um callback de sucesso ou de que seja um redirecionamento pra tela deles, aí a gente vai mandar pra tela deles. E a gente tem que ter esse cuidado pra gente não ter duas telas de sucesso de erro, por exemplo. Mas isso aí a gente vê na hora de programar.  
**Erika Miwa Takahama:** Mais um.  
**Gustavo Akira Uekita:** é que é bem é que é bem padrão também a gente ter duas telas de sucesso, mas  
   
 

### 00:31:41

   
**Luiz Morais:** É,  
**Erika Miwa Takahama:** Mas é é que em documentoscopia e biometria,  
**Gustavo Akira Uekita:** assim  
**Erika Miwa Takahama:** o que me falaram é que eles não tão usando nenhuma tela de sucesso deles.  
**Luiz Morais:** é, tem que rolar, principalmente eles quando for fazer. Não sei se a gente cria alguma flag para usar a nossa ou não, né? Seria uma bom a gente discutir também, já entrando no voz dele que a gente já tinha fechado, se vocês quiserem ver para depois. Eh, opções de a gente já criar no monorreto, opções deles controlar algum conteúdo, aquela questão de exibir o ícone ou não, isso daí é questão de usar tela de sucesso ou não.  
**Erika Miwa Takahama:** Sim.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Nós já temos uma opção de escolher entre exibir tela de boas-vindas ou não.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Então, a gente poderia colocar essa tela aí como opção para  
**Erika Miwa Takahama:** Eh,  
**Luiz Morais:** eles.  
**Erika Miwa Takahama:** eu acho que independente se eles forem usar o nosso ou não, eu acho que é bom a gente ter o nosso para manter um padrão.  
**Luiz Morais:** É,  
**Erika Miwa Takahama:** E esse que você falou do ponto de de meio que parametrizar texto,  
**Luiz Morais:** concordo.  
**Erika Miwa Takahama:** ícone e tal, isso é um ótimo ponto assim que precisamos fazer isso, tá?  
   
 

### 00:32:36

   
**Erika Miwa Takahama:** Porque, por exemplo, se outra bu for utilizar no futuro, a gente tem que talvez mudar o cópia assim.  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** beleza.  
**Luiz Morais:** Agora essa tela aí de finalização aí ao eu acho que deveria ser já parametrizável também para  
**Erika Miwa Takahama:** Угуm.  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** eles saberem se eles exibem ou não. Talvez o nosso erro seja importante, principalmente quando tem retentativa, mas quando não tem mais retentativa e vai para eles, aí deixar eles escolher se exibe ou não, se exibe a nossa tela de sucesso, por exemplo, ou se vai direto para uma tela de sucesso deles, dependendo do fluxo, que vocês acham e já deixar parametrizável,  
**Erika Miwa Takahama:** Угу.  
**Gustavo Akira Uekita:** beleza.  
**Luiz Morais:** beleza, né?  
**Gustavo Akira Uekita:** Beleza. Não é um, não é não adiciona muita complexidade mesmo. Então, tradeof é bem é bem  
**Luiz Morais:** Bom, eu vou criar um car uma tesquezinha só de refaturar essa forma,  
**Gustavo Akira Uekita:** bom.  
**Luiz Morais:** porque hoje a gente tá colocando na custom props ela e eh meio que tudo junto, como fosse props separadas lá. Vamos só criar uma custom propzinha especialista nesse pra gente passar todas todo o conteúdo interno que queira controlar, seja exibição de tela de boas-vindas,  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** tela de finalização, etc. Eh, diferente. Então vai ser só uma testzinha de reporação dessa parte aí. Posto pequeno.  
**Gustavo Akira Uekita:** É custo bem pequeno.  
**Erika Miwa Takahama:** Fechou,  
**Gustavo Akira Uekita:** Fechou.  
**Luiz Morais:** Valeu, pessoal.  
**Erika Miwa Takahama:** pessoal.  
**Gustavo Akira Uekita:** Obrigado,  
**Erika Miwa Takahama:** Ciao.  
**Gustavo Akira Uekita:** pessoal.  
**Erika Miwa Takahama:** Ciao.  
**Gustavo Akira Uekita:** ช  
**Luiz Morais:** Ja.  
   
 

### A transcrição foi encerrada após 00:34:00

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr