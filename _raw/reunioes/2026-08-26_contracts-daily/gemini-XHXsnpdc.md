# **ð Observações**  

 ago. 26, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MjZUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?usp=drive_web&tab=t.meau9rodxiep) 

  
  

### **Resumo**

Discussões sobre arquitetura de contratos, migrações de sistemas e análises de conversão orientaram o alinhamento técnico.  
  
**Alinhamento arquitetural de contratos**  
A equipe definiu a necessidade de mapear requisitos de minutas antes de iniciar adaptações na arquitetura de contratos para o Q4.  
  
**Migrações e métricas operacionais**  
Migrações de sistemas e alertas foram avançadas, enquanto a queda na conversão de benefícios segue sob investigação técnica devido a falhas no envio de tokens.  
  
**Atualizações de interface validadas**  
Alterações de frontend no sistema foram concluídas e testes validaram fluxos de assinatura. O uso de novas ferramentas de monitoramento para análise do funil permanece em estudo.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Ativação do Datadog RUM** A ativação do Datadog RUM para depuração de problemas de conversão na esteira de benefícios precisa de mais discussão interna e verificação de viabilidade antes de ser implementada.

  

## **Alinhada**

  - **Mapeamento da jornada de Home** A equipe decidiu mapear os parâmetros e templates necessários da jornada "Home" antes de iniciar qualquer implementação, para assegurar a prontidão da arquitetura interna.
  - **Migração de alertas do Datadog** A equipe decidiu migrar a configuração dos alertas do Datadog para o repositório, utilizando engenharia reversa para exportar os alertas atuais.
  - **Ajuste no fluxo de comunicação SMS** A equipe decidiu alinhar com a ClickSign a alteração no fluxo de comunicação SMS, visando separar o envio do link de assinatura do envio do token para evitar confusão do usuário.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=U_LyDSHPrsYwuK7fPzzmDxISOAIIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=U_LyDSHPrsYwuK7fPzzmDxISOAIIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Guilherme Malinski, Ronaldo Dias\] Mapear campos de contrato: Mapear todas as variáveis e customizações utilizadas na minuta da Home para identificar requisitos de implementação no Contracts.
  - \[Guilherme Malinski\] Criar canal Slack: Abrir um novo canal temporário para centralizar a comunicação do projeto Home.
  - \[Natan Rodrigues De Oliveira\] Migrar alertas DataDog: Realizar a engenharia reversa dos alertas do DataDog para exportá-los e versioná-los no repositório.
  - \[Natan Rodrigues De Oliveira\] Investigar queda conversão: Analisar a causa da redução de 3 pontos percentuais na originação e o envio do token via SMS.
  - \[Natan Rodrigues De Oliveira, Guilherme Malinski\] Comunicar entrega: Postar atualizações sobre as métricas e a entrega concluída no canal Core Components Releases.
  - \[Guilherme Malinski\] Contatar Click Sign: Escalar o problema técnico de mensagens SMS onde o link de assinatura e o token chegam sobrepostos.
  - \[Natan Rodrigues De Oliveira\] Investigar Ativação RUM: Investigar a viabilidade de ativar o Datadog RUM junto à equipe responsável pelo formulário de benefícios para melhorar a visibilidade de erros no widget.

  
  

### **Detalhes**

  - **Geração de Documentos Sem Assinatura Imediata**: Guilherme Malinski levantou uma dúvida sobre a possibilidade de gerar um PDF de contrato a partir de uma minuta sem solicitar imediatamente as assinaturas via ClickSign, fluxo necessário para que a esteira de home envie o documento ao bancarizador OX ([00:02:58](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.6jiiipnyq438)). Natan Rodrigues De Oliveira explicou que a implementação atual envia o documento diretamente para a ClickSign, o que exigiria uma nova implementação para permitir apenas a geração prévia do documento ([00:05:31](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.vtjxiuzbveyp)). Maicon Barbosa Fiuza sugeriu não executar a parte de notificação que envia para a pessoa usuária, enquanto Renato Filippelli ponderou sobre os custos associados à ClickSign ([00:07:00](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.jbg7jzflxq6)). A equipe acordou em mapear os requisitos necessários antes de iniciar qualquer implementação ([00:07:55](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.5vp0l97iptcv)).
  - **Mapeamento de Parâmetros e Alinhamento de Arquitetura para Home**: Guilherme Malinski e Henrique Luiz Sousa discutiram a necessidade de mapear todos os campos, parâmetros, customizações e adendos utilizados nas minutas de home para identificar o que já é suportado na API e o que precisa ser adaptado no componente de contratos ([00:09:27](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.t45j35y37guw)). A equipe avaliou se deve adaptar a arquitetura atual ou focar na nova arquitetura prevista para o quarto trimestre (Q4). Como próximos passos, Guilherme Malinski e Ronaldo Dias ficaram encarregados de mapear as minutas e variáveis utilizadas ([00:08:37](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.wicgkl4vuqj5)) ([00:10:25](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.clxnz4ie553v)).
  - **Migração da SCD para Fintech e Tratamento de Filas**: Natan Rodrigues De Oliveira relatou que está com o card de validação da migração da SCD para a Fintech em andamento, tendo desligado temporariamente o processamento das filas de atualização de participante e colateral para monitorar eventuais reclamações ([00:13:56](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.srvuifl3u3ia)). Maicon Barbosa Fiuza acrescentou que está validando os pull requests de duas filas que utilizam eventos do Kafka em ambiente de estágio (\*stage\*) e abriu um chamado para o time de plataforma gerenciar o controle de tráfego entre os serviços antigo e novo ([00:17:43](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.ou3okz80p8iw)).
  - **Migração de Alertas do Datadog para Repositório**: Natan Rodrigues De Oliveira comentou que incorporou um card solicitado por Renato Filippelli para adaptar e trazer os alertas do Datadog para o repositório de código, o que facilitará a migração futura de métricas ([00:13:56](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.srvuifl3u3ia)). Renato Filippelli sugeriu realizar uma engenharia reversa exportando os alertas já criados no Datadog para gerar os arquivos diretamente, simplificando o trabalho, e Natan concordou em seguir essa recomendação ([00:14:59](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.w0dayktbkss4)).
  - **Queda na Taxa de Conversão em Benefícios**: Natan Rodrigues De Oliveira relatou que o time de benefícios apontou uma diminuição de cerca de três pontos percentuais na taxa média de conversão da originação, que caiu de uma faixa anterior de 87% a 92% para patamares abaixo de 90%, associada a clientes que não recebem o link ou token de assinatura ([00:15:57](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.vltr2degembw)) ([00:17:43](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.ou3okz80p8iw)). Natan Rodrigues De Oliveira está investigando casos específicos em que o widget recarrega várias vezes sem que a pessoa usuária avance para solicitar a assinatura, avaliando potenciais gargalos na experiência ([00:42:02](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.xtzkv313ibi3)).
  - **Atualización de Endereço no Frontend do Banquinho**: Maicon Barbosa Fiuza informou que subiu para produção a alteração para exibir o endereço no frontend do banquinho, após a aprovação de Raquel e André ([00:18:49](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.d1sm4k5kyj7x)). Guilherme Malinski confirmou a aprovação e informou que André acompanhará os novos casos da nova arquitetura para garantir que o gravame suba corretamente na plataforma, além de publicar essa atualização no canal de lançamentos (\*Core Component Releases\*) ([00:19:56](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.rs9wp6ez8fs7)).
  - **Testes de Validação de Tipos de Assinatura**: Renata Dias Batista informou que finalizou os testes e estabeleceu um passo a passo funcional para validar os tipos de assinatura sem necessidade de alterações no código, obtendo clareza sobre o uso de tokens e os fluxos suportados ([00:20:43](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.fbs5ole812ej)).
  - **Problemas com Envio Simultâneo de Links e Tokens por SMS**: Renata Dias Batista e Natan Rodrigues De Oliveira discutiram uma falha em que o sistema envia simultaneamente um link de assinatura por SMS que contém o token de forma não explícita, gerando confusão e exigindo que a pessoa usuária aguarde para acionar a opção de reenviar ([00:22:51](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.x53gbegjhm7a)) ([00:24:47](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.sedjn2s0hxvh)). Renata Dias Batista testou remover o envio inicial do link por SMS, fazendo com que apenas o token seja enviado de forma isolada, o que resolveu o problema nos testes ([00:32:01](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.eu2hdgq10a3i)). A equipe avaliou se deve alinhar o comportamento do canal de SMS com a ClickSign e verificar as diferenças em relação ao fluxo por e-mail utilizado em consignado ([00:32:47](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.ksg4mdb6236)). Guilherme Malinski se encarregou de escalar o ponto com a ClickSign para verificar se trata de um comportamento esperado ou de um erro (\*bug\*) na plataforma ([00:33:39](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.rzxzfmld31ww)).
  - **Análise de Métricas de Conversão do Funil de Benefícios**: Natan Rodrigues De Oliveira e Henrique Luiz Sousa acessaram o painel de métricas por meio da ferramenta de visualização de dados (\*Quick Suite\*) para analisar o funil de conversão de contratos assinados entre 18 de julho e 25 de agosto ([00:38:44](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.b7gakgjbjqr2)). Diante da dificuldade de diagnosticar falhas apenas pelos registros (\*logs\*), Henrique Luiz Sousa sugeriu avaliar a ativação temporária do monitoramento de experiência de usuário (\*Datadog Real User Monitoring - RAM\*), enquanto Natan Rodrigues De Oliveira combinou alinhar com o time de suporte antes de habilitar a ferramenta devido aos custos associados ([00:42:55](https://docs.google.com/document/d/1_aGZ43KFkBV5aq5LrO7GLRQntkCyYzlVzdTXHXsnpdc/edit?ouid=108913238464406425154#heading=h.7vxcvc3zqzg9)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=U_LyDSHPrsYwuK7fPzzmDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 26, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:02:58**

  

**Renato Filippelli:** Yeah.

**Natan Rodrigues De Oliveira:** E aí,

**Renato Filippelli:** Beleza. M.

**Natan Rodrigues De Oliveira:** beleza?

**Maicon Barbosa Fiuza:** E aí, gente? Bom

**Natan Rodrigues De Oliveira:** Bom dia, M.

**Maicon Barbosa Fiuza:** dia,

**Guilherme Malinski:** E aí galera, beleza?

**Natan Rodrigues De Oliveira:** Ja.

**Maicon Barbosa Fiuza:** E aí,

**Guilherme Malinski:** Bom,

**Maicon Barbosa Fiuza:** bom demais, mano.

**Guilherme Malinski:** Ô, Natan, tirar uma dúvida. Hoje a gente consegue gerar um contrato sem assinatura, tipo só um modelinho lá a partir de uma minuta que não faz gestão de assinatura, um documento mesmo?

**Natan Rodrigues De Oliveira:** gerar o PDF de um

**Guilherme Malinski:** Isso a partir da minuta que que é um template lá que o pessoal normalmente

**Natan Rodrigues De Oliveira:** documento,

**Guilherme Malinski:** tem.

**Natan Rodrigues De Oliveira:** cara. O,

**Renato Filippelli:** template que normalmente o pessoal

**Natan Rodrigues De Oliveira:** o, hoje a

**Guilherme Malinski:** É, hoje e home eles têm um template lá que normalmente faz a gestão dessa minuta,

**Renato Filippelli:** tem.

**Guilherme Malinski:** né?

**Natan Rodrigues De Oliveira:** gente

**Guilherme Malinski:** Tem a minutante do jurídico e aí a gente de contex preenche as variáveis dessa desse template ali que eles geram e geram um documento.

  
  

### **00:05:31**

  

**Guilherme Malinski:** Só que hoje a gente direto já gera as assinaturas ali após a geração desse documento. A gente consegue só gerar o documento e depois pedir as assinaturas.

**Natan Rodrigues De Oliveira:** confesso que eu não entendi.

**Renato Filippelli:** Não é, a gente gera hoje, Gui, sem pedir assinatura. Hoje já é assim, é um passo um gerar

**Guilherme Malinski:** Mas a gente consegue disponibilizar esse documento para visualização, esse documento. Yeah. gerado sem assinatura.

**Renato Filippelli:** Tá. Eh, é gerar o PDF sem mandar para

**Guilherme Malinski:** Isso, isso, isso aí.

**Renato Filippelli:** Click.

**Guilherme Malinski:** Exatamente. É isso aí.

**Natan Rodrigues De Oliveira:** Cara, hoje a gente não faz isso e o e o nosso passo lá é muito direto, né? A gente gera e já manda para Click. Teria que fazer uma implementaçãozinha para para dar essa capacidade, né?

**Guilherme Malinski:** Aí, só para explicar, né? Eh, lá para home eles fazem um um contrato revisão que esse contrato eles têm que mandar lá para pro bancarizador deles que é a OX. E depois quando a Ox aprova esse esse contrato resumo, esse essa revisão de contrato que é esse contrato, qual o nome desse contrato?

  
  

### **00:07:00**

  

**Guilherme Malinski:** Tô tentando dar um nome para ele. É, é, exatamente.

**Renato Filippelli:** Gambiarra.

**Guilherme Malinski:** Exatamente. Acho que é o nome perfeito pro Deome.

**Natan Rodrigues De Oliveira:** H

**Guilherme Malinski:** Verdadeiramente é isso mesmo. Eles criam esse primeiro contrato. Tem que mandar pro bancarizador. Se o bancarizador aprovar e não tiver nenhum erro nas cláusulas do contrato, tiver tudo bonitinho lá na minuta deles,

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** eles aprovam. Aí eles geram um outro que é o final, que esse final eles já podem gerar as assinaturas desse contrato, entendeu? Mas se a gente consegue gerar o documento hoje aqui dentro de casa e só depois ou gerar um novo paraa assinatura, aí acho que funcionaria. Mas eu tô só pensando aqui no que que vai ter que fazer porque a gente tomou uma decisão legal lá para para pensar em home também, mas

**Maicon Barbosa Fiuza:** Será que só não notificar a pessoa para assinar?

**Guilherme Malinski:** legal.

**Maicon Barbosa Fiuza:** Tipo, já deixa com signers lá, só não roda a parte de notificação,

**Renato Filippelli:** E aqui custa para click sign,

**Maicon Barbosa Fiuza:** que é o que envia pra pessoa.

  
  

### **00:07:55**

  

**Renato Filippelli:** né? Não faz sentido.

**Maicon Barbosa Fiuza:** Ah, é,

**Renato Filippelli:** Quer dizer,

**Maicon Barbosa Fiuza:** se perder joga fora,

**Renato Filippelli:** a gente tá falando click sign, mas acho que nem é click

**Maicon Barbosa Fiuza:** né?

**Renato Filippelli:** sign.

**Guilherme Malinski:** O documento é gerado pela Clixi ou é a gente que gera?

**Natan Rodrigues De Oliveira:** A gente que já era.

**Guilherme Malinski:** É,

**Renato Filippelli:** Não,

**Guilherme Malinski:** então acho que é isso.

**Renato Filippelli:** o home acho que nem vai ser click sign, né?

**Guilherme Malinski:** Não vai, tá?

**Renato Filippelli:** Mas não tem que ter certificado

**Guilherme Malinski:** Aí a Clix tem a gente teria que contratar, que é um passo antes ali.

**Renato Filippelli:** digital.

**Guilherme Malinski:** E aí, ô Ronal, ô Renato, tem uma sugestão que você falou lá aqui na agenda. Eh, primeiro a gente arruma aqui antes de começar a implementar lá, que é o que precisa para lá. A gente vai ajustar do lado de cá. Então eu vou levantar isso tudo depois,

**Renato Filippelli:** Não entendi. Desculpa.

**Guilherme Malinski:** porque não é porque a gente já tava falando em Q3 da gente iniciar alguma coisa lá em

  
  

### **00:08:37**

  

**Renato Filippelli:** Ne.

**Guilherme Malinski:** home em alguma esteira,

**Renato Filippelli:** M.

**Guilherme Malinski:** mas eu acho que faz mais sentido até o Henrique deu a sugestão da gente arrumar o que precisa dentro de casa, identificar o que que home não tenha para passar por contracts pra gente implementar, porque se dependendo do tempo que a gente demorar para ajustar aqui,

**Renato Filippelli:** Тро.

**Guilherme Malinski:** a nova arquitetura já vai chegar lá em Q4. Tá. para modernizar a esteira e a gente já vai tá pronto para receber o perfil de home. Mas isso aí é outro papo, tá? Só tô enchendo o saco na agenda aqui.

**Renato Filippelli:** É, mas esse esses necessidade que você trouxe já é uma coisa que a gente dá para puxar em paralelo

**Guilherme Malinski:** Beleza?

**Renato Filippelli:** mesmo,

**Guilherme Malinski:** Isso. Essas daí dá eh além

**Renato Filippelli:** mas acho que vale a gente meio que fazer um recap mais do que de

**Guilherme Malinski:** da

**Renato Filippelli:** fato a gente conseguiria antecipar, né? Não,

**Guilherme Malinski:** Isso,

**Renato Filippelli:** só isso,

**Guilherme Malinski:** é isso aí.

**Renato Filippelli:** pode ser mais

**Guilherme Malinski:** Isso, por exemplo,

**Renato Filippelli:** coisa.

  
  

### **00:09:27**

  

**Guilherme Malinski:** eh, variáveis que hoje a gente preenche para alto, podem pode ser que não seja as mesmas lá para home.

**Renato Filippelli:** É, mas isso aí entra no arquitetura,

**Guilherme Malinski:** Acho é que isso daí tem a ver com o template

**Renato Filippelli:** né?

**Guilherme Malinski:** da minuta. E hoje a gente já consegue ver o que que home preenche e o que que eles usam de variáveis pra gente poder implementar do nosso lado. essas coisinhas da da porta de entrada para cá,

**Renato Filippelli:** É aqui de novo a base seria low

**Guilherme Malinski:** a gente já pode mexer. Isso que é aonde eu vou puxar as informações.

**Renato Filippelli:** application.

**Erika Miwa Takahama:** Yeah.

**Henrique Luiz Sousa:** Acho que ainda falta a visão para nós dos campos necessários,

**Guilherme Malinski:** Sim.

**Henrique Luiz Sousa:** quais são os parâmetros que são usados no contrato, né?

**Guilherme Malinski:** É isso.

**Henrique Luiz Sousa:** Então tem que entender todos os campos,

**Guilherme Malinski:** É isso aí.

**Henrique Luiz Sousa:** todas as customizações lá,

**Guilherme Malinski:** Ah.

**Henrique Luiz Sousa:** os adendos que eles adicionam, né, pra gente para depois com essa visão a gente entender o que que tá na Lapi, o que que não tá e o que que seria necessário ainda, né?

  
  

### **00:10:25**

  

**Henrique Luiz Sousa:** E e isso vai dar insumos também pra gente ter dimensão do esforço do nosso lado. E aí o que o Gu tava falando é depois que a gente conhecer o que precisa do nosso lado, a gente avaliar se vale a pena trazer alguma coisa já da esteira velha, da esteira atual para passar por aqui, ou se a gente foca em adaptar contracts para suportar já tudo pela pela esteira nova, né? Mas ainda tá num numa fase assim, tipo, isso isso é muito mais avançado do que o que a gente precisa agora, que é conhecer os parâmetros, conhecer o templates e e pensar na na melhor maneira de adequar contracts.

**Renato Filippelli:** Aí o pessoal deve tá boiando, mas eu vou continuar na conversa aqui, tá? Eh, quais são os próximos passos?

**Henrique Luiz Sousa:** É esse mapeamento de de de do template em si e

**Guilherme Malinski:** Eu

**Henrique Luiz Sousa:** de todas as customizações que que ele passa.

**Renato Filippelli:** Quem que vai, quem que tá com aler?

**Guilherme Malinski:** eu tô puxando aqui com o Ronaldo. Ele ficou de me mandar o a minuta que eles usam lá. Ele mandou também a querer lá que eles usam para saber o que que eles vão preencher naquele template, que é o que a gente vai precisar mapear do nosso lado.

  
  

### **00:11:40**

  

**Guilherme Malinski:** E esses esses vários outros exemplos de contratos que eles geram lá, ficam comigo também de mapear, tá?

**Renato Filippelli:** Boa.

**Guilherme Malinski:** Que que dá para

**Renato Filippelli:** Me coloca nessa trad aí também, Gu. Acho que se eu puder dar uma mão.

**Guilherme Malinski:** tá?

**Renato Filippelli:** Não sei se eu consigo. Vamos tentar fazer cinco mãos aí.

**Guilherme Malinski:** Não, vou,

**Renato Filippelli:** M.

**Guilherme Malinski:** eu vou abrir um canal de temporário, eu acho, para home.

**Henrique Luiz Sousa:** Boa.

**Natan Rodrigues De Oliveira:** Vamos lá então partir dele. Vou compartilhar aqui hoje.

**Renato Filippelli:** Hoje meu Mac quase crashou que a calculadora tava usando 40 GB de memória.

**Natan Rodrigues De Oliveira:** A calculadora. Que isso,

**Henrique Luiz Sousa:** Caraca,

**Renato Filippelli:** Não me pergunte porquê.

**Natan Rodrigues De Oliveira:** cara?

**Renata Dias Batista:** Se tiver calculando dívida, você tem um problema.

**Renato Filippelli:** 40

**Henrique Luiz Sousa:** vou tá calculando os rendimentos.

**Renata Dias Batista:** Aí ele tem uma solução até pro meu problema.

**Renato Filippelli:** GB.

**Ronaldo Dias:** Yeah.

**Natan Rodrigues De Oliveira:** Vamos lá. Eh, pequenas evoluções, parece que não tem nada, tá?

  
  

### **00:13:14**

  

**Natan Rodrigues De Oliveira:** Ah,

**Henrique Luiz Sousa:** Pô,

**Natan Rodrigues De Oliveira:** não.

**Henrique Luiz Sousa:** um comentário rápido aqui.

**Natan Rodrigues De Oliveira:** Por

**Renato Filippelli:** Ah.

**Natan Rodrigues De Oliveira:** por

**Henrique Luiz Sousa:** Agora que eu entendi o por que o Natan mandou no chat aqui o verdadeiro fã do Windows, cara.

**Natan Rodrigues De Oliveira:** é, cara,

**Henrique Luiz Sousa:** Só agora que eu fiz.

**Natan Rodrigues De Oliveira:** Renato tá com blusão do Windows XP ainda, né? Massa demais.

**Renato Filippelli:** Na verdade,

**Ronaldo Dias:** O melhor Windows de todos.

**Renato Filippelli:** é, então, na verdade deveria ser o 98, né?

**Ronaldo Dias:** Não,

**Renato Filippelli:** Eu fiquei Ah,

**Ronaldo Dias:** 98 não era bom não, cara. Aí vocês só tá na nostalgia.

**Renato Filippelli:** era Counter Shark rodava

**Ronaldo Dias:** Aí você Mas também dava tela azul,

**Renato Filippelli:** liso.

**Ronaldo Dias:** né? Dava tela azul, né?

**Renato Filippelli:** Ah,

**Ronaldo Dias:** Aí,

**Renato Filippelli:** no finalzinho não.

**Natan Rodrigues De Oliveira:** Так.

**Ronaldo Dias:** boa.

**Renato Filippelli:** Não

**Ronaldo Dias:** É, depois de uns 15 service packs,

**Renato Filippelli:** mais.

**Ronaldo Dias:** ele ficou estável. Ah.

**Henrique Luiz Sousa:** Vamos lá.

**Natan Rodrigues De Oliveira:** Bom demais.

  
  

### **00:13:56**

  

**Natan Rodrigues De Oliveira:** Eh, pequenas evoluções. Não temos, perdão, gente. Vamos lá. Sou eu, né? Que que eu tô fazendo? Eh, eu tô com esse cara validation, tá lá ali no no contexto da migração da scd para fintec. Eu tô com esse cara invalidation porque eu desliguei o processamento dessas filas, né, do atualização de participante coláeral para ver se alguém reclama. Eh, pelo menos esperar mais uns dois dias aí o final dessa semana. Se ninguém reclamar, eu acho que dá pra gente só tirar e desconsiderar esses caras eh pro que o Maicon tá propondo ali, tá? Eh, eu também puxei esse card para esse épico aqui, que foi um card que foi uma uma demanda que o Renato trouxe pra gente, na verdade, de fazer a adaptação dos alertas ali do datadog, né? Trazer pro repositório. Eu trouxe para cá porque vai facilitar para quando a gente for migrar vai facilitar pra gente mudar as nossas métricas também, tá? Então, a gente decidiu colocar embaixo desse épico aqui para ir acelerando também algum algumas coisas.

  
  

### **00:14:59**

  

**Natan Rodrigues De Oliveira:** Por enquanto eu tô deixando ele em background, tá? Eu ainda não tô atuando de fato. Alguém levantou a mão,

**Renato Filippelli:** Eu,

**Natan Rodrigues De Oliveira:** Renato, manda

**Renato Filippelli:** cara, dá mp data dog,

**Natan Rodrigues De Oliveira:** aí.

**Renato Filippelli:** dá para pedir para ele exportar o o alerta já criado e criar o arquivo de fato,

**Natan Rodrigues De Oliveira:** Hum.

**Renato Filippelli:** sabe?

**Natan Rodrigues De Oliveira:** Boa,

**Renato Filippelli:** Então, acho que uma engenharia reversa.

**Natan Rodrigues De Oliveira:** boa.

**Renato Filippelli:** a gente não não precisaria ter muito trabalho não. E é legal isso estar num repositório que vai facilitar de fato a gente migrar para quando migrar, né,

**Natan Rodrigues De Oliveira:** Sim, de fato.

**Renato Filippelli:** para quem até que isso ser ativo.

**Natan Rodrigues De Oliveira:** De fato. Beleza. Eh, beleza. Vou vou seguir essa tua essa tua dica aí, tá? Dos outros épicos não temos mais nada aqui sobre eh sobre mim. Aí tem esse ponto aqui da do bug que levantaram, tá? O pessoal de benefícios relatou que houve ali uma uma diminuição na originação em média de uns três pontos percentuais ali.

  
  

### **00:15:57**

  

**Natan Rodrigues De Oliveira:** Eh, aí eu tô investigando o que que pode ser, tá? Alguns clientes estão entrando em contato para reclamar que não estão recebendo o link de assinatura e eu tô vendo que eles não tão não tão progredindo ali no nosso widget, tá? Mas são poucos, a grande maioria progride, dá tudo certo. Mas realmente como a média diminuiu ali em três pontos percentuais, é bom a gente dar uma olhada para ver se não tem nenhum problema. E esse C tá representando esse trabalho aí, tá? É,

**Erika Miwa Takahama:** Uma dúvida,

**Natan Rodrigues De Oliveira:** manda aí.

**Erika Miwa Takahama:** eh, o pessoal não tá recebendo o link do token ou o link do contrato em

**Natan Rodrigues De Oliveira:** Não, o link não é o link,

**Erika Miwa Takahama:** si?

**Natan Rodrigues De Oliveira:** isso, o link de assinatura mesmo.

**Erika Miwa Takahama:** Ah,

**Natan Rodrigues De Oliveira:** Eles não vêm tanto a nossa tela quanto não recebem o link de assinatura.

**Erika Miwa Takahama:** tá.

**Natan Rodrigues De Oliveira:** Manda aí,

**Henrique Luiz Sousa:** Boa. Eu ia mudar de assunto,

**Natan Rodrigues De Oliveira:** Henrique.

**Henrique Luiz Sousa:** se se você quiser concluir primeiro, mas eu tenho um ponto relacionado ao inner lá em benefícios.

  
  

### **00:16:47**

  

**Erika Miwa Takahama:** Posso adicionar um um comentário sobre esse ponto? Eh, é porque lá no na estea de auto equity o pessoal tava falando que

**Natan Rodrigues De Oliveira:** Tranquilo.

**Erika Miwa Takahama:** o eh o cliente não tava conseguindo receber o token do SMS para assinatura. E aí eu não sei se isso tem alguma coisa relacionada também com isso que você comentou,

**Natan Rodrigues De Oliveira:** Não tem,

**Erika Miwa Takahama:** não, né?

**Natan Rodrigues De Oliveira:** não tem não.

**Erika Miwa Takahama:** Tá.

**Natan Rodrigues De Oliveira:** Henrique, pode, pode mudar, pode trazer o

**Henrique Luiz Sousa:** Boa. Eh,

**Natan Rodrigues De Oliveira:** ponto.

**Henrique Luiz Sousa:** você tinha ficado de ver com a Lula algumas métricas, né, do de de como que tá a conversão, se a gente gerou algum impacto, você chegou a a puxar isso e,

**Natan Rodrigues De Oliveira:** É, foi, foi. Ah, manda aí.

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** Você ia terminar?

**Henrique Luiz Sousa:** Boa. E se se você já tem isso, né, não esquecer de fazer um postzinho lá no Core Components Release da

**Natan Rodrigues De Oliveira:** Boa. Faz sentido.

**Henrique Luiz Sousa:** entrega.

**Natan Rodrigues De Oliveira:** Eh, eu não fiz porque estamos tendo problema, né?

  
  

### **00:17:43**

  

**Natan Rodrigues De Oliveira:** Então ainda a gente ainda não teve um bom resultado, mas foi justamente nesse board de métricas, tá? A média ali girava em torno de 90% de conversão. Aí depois da nossa entrega caiu para 85 a 92%, não, 87 a 92% de conversão. E aí eu tô analisando o porquê dessa queda, tá?

**Henrique Luiz Sousa:** Boa. Beleza.

**Natan Rodrigues De Oliveira:** É isso. Beleza, gente. Do meu lado é isso. Vou avançar aqui pro Macon. Manda aí, mano.

**Maicon Barbosa Fiuza:** Boa,

**Natan Rodrigues De Oliveira:** M.

**Maicon Barbosa Fiuza:** boa. Começar com da migração ali da SCD para FTEC. Eu tô validando ali esse PR das duas filas ali que a gente tirou e começou a usar o evento Cafca. Eu tô subindo esses pés em stage ali para testar tanto o banquinho como o Contracts ao mesmo tempo. Aí esse cara dando certo ali eu já mando para review. Aí vai faltar só a parte de trocar o SNS lá pro Cafca também que a gente emite pro BSP account.

  
  

### **00:18:49**

  

**Maicon Barbosa Fiuza:** Aí tirando isso,

**Natan Rodrigues De Oliveira:** О.

**Maicon Barbosa Fiuza:** a partir do papo que eu tive ontem com Natan, a gente o Natan levantou uns pontos ali de como funcionaria, né, quando tivesse online ali os dois serviços, né, então do lado da Fintec e da SCD, nesse período de validação, né, se a gente conseguiria controlar o fluxo de, sei lá, 90% no antigo, 10% no novo. Aí eu resolvi abrir um chamado ali pro pessoal de plataforma. Aí eu falei:"Ah, vou deixar anexado neste nessa tesc ali para ficar melhor". Aí eu deixei todo mundo aqui do time de como compartilhado lá, mas eu acho que normalmente é pela tradé do Tech Devops que eles comentam lá. Boa.

**Natan Rodrigues De Oliveira:** Beleza.

**Maicon Barbosa Fiuza:** Aí tirando esse cara aí, Gu, hoje subiu aquela parte lá do endereço aparecendo prontal do banquinho já tinha aprovado. Aí eu subi agora de manhã. É, eu deixei ali que já tá aparecendo, já eu deixei o card ali também a o teste em

  
  

### **00:19:56**

  

**Guilherme Malinski:** Boa. Eu já falei com a Raquel e com o André também,

**Maicon Barbosa Fiuza:** produção.

**Guilherme Malinski:** tá? Eles aprovaram lá do do jeito que tava mesmo front. Acho que não precisa de nenhum detalhe por enquanto ali, tá? Para avisar se é esse ou não é esse que vai subir o gravam. Acho que para eles ficou claro lá. Beleza. E aí o André vai ir acompanhando os novos casos da nova arquitetura que chegarem lá comet preenchido para ver se tá subindo certinho

**Maicon Barbosa Fiuza:** Beleza.

**Guilherme Malinski:** o gravame lá na plataforma. Beleza. Eu eu vou postar esse daí também lá no Core Compon Releases, tá? que eu acho que esse daí destrava uma entrega de alto e fica legal até pro time do Titol se organizar lá para entender a dinâmica na tela para eles e como que deveria ser o comportamento. Beleza, eu já posto lá, já tô terminando de contato.

**Maicon Barbosa Fiuza:** Show.

**Guilherme Malinski:** Yeah.

**Maicon Barbosa Fiuza:** Valeu demais, Gu.

**Natan Rodrigues De Oliveira:** Boa. Ô Marcon, só um ponto, eu eu boto em validation ou já coloco para Dani?

  
  

### **00:20:43**

  

**Maicon Barbosa Fiuza:** Validation se surgir algum pontinho aí.

**Natan Rodrigues De Oliveira:** Tá beleza?

**Maicon Barbosa Fiuza:** Valeu, mano.

**Natan Rodrigues De Oliveira:** Aí só um um uma questão aqui sobre esse card.

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** Eh, eu lembro que a gente discutiu sobre também abrircards referente à data Dog, a WS e outras coisas de infra. Você você conseguiu abrir?

**Maicon Barbosa Fiuza:** Cara, eu botei tudo aí no no mesmo chamado, aproveitei já.

**Natan Rodrigues De Oliveira:** Ah, beleza.

**Maicon Barbosa Fiuza:** Aham.

**Natan Rodrigues De Oliveira:** É isso aqui que você comentou aqui,

**Maicon Barbosa Fiuza:** Eu falei isso.

**Natan Rodrigues De Oliveira:** né?

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** Tá, fechou. Beleza. Indo paraa Renata. Manda aí.

**Renata Dias Batista:** Hum. Esse que tá em C review pode fechar. A gente já finalizou, conversei com os meninos lá do do outro time do orquestrador e tudo mais. Já ficou resolvido esse. E agora eu tô fazendo ali uma série de testes para poder validar a assinatura, os tipos de assinatura, né, que a gente tem.

  
  

### **00:21:42**

  

**Renata Dias Batista:** Eh, aí criei e assim, fiz alguns caminhos que não deram certo e agora eu finalizei aqui um um passo a passo que vai dar certo, que vai ser mais fácil de fazer sem precisar tocar no código e aí a à tarde a gente já tem essas respostas ali dos tipos de assinatura, qual que a gente consegue fazer e tudo mais. Você precisa ali do do token, se não vai precisar

**Natan Rodrigues De Oliveira:** Beleza. Eh, Gui e Érica já tiveram retorno sobre essa questão?

**Erika Miwa Takahama:** de tirar o

**Guilherme Malinski:** sobre o

**Natan Rodrigues De Oliveira:** É sobre tirar token,

**Erika Miwa Takahama:** token.

**Guilherme Malinski:** quê?

**Natan Rodrigues De Oliveira:** sobre tirar o link de assinatura via canal, essas coisas assim.

**Erika Miwa Takahama:** O do token, eu tava respondendo a tradh, perdão, eu tava focada em outras coisas, mas eh eu concordo com a sugestão de tirar, tá? Eu acho que seria interessante até para porque tá acontecendo esses erros de cliente não recebendo token também. Eu acho que isso já acionaria esse problema. só preocupada se teria algum tipo de bloqueio mesmo, algum eh algum erro que poderia surgir depois no portfólio, porque a galera também acaba enviando comunicações depois, né?

  
  

### **00:22:51**

  

**Erika Miwa Takahama:** É, nem que a gente tem o TP para isso. É, na no final eu acho que eu concordo.

**Guilherme Malinski:** Pessoal, eu tô perdido. Que que é isso aí? Não sei não. Acho que eu não cheguei a ver, tá? Eu tava focado em home lá, não, não vi nada. Que que aconteceu desse

**Natan Rodrigues De Oliveira:** quer

**Guilherme Malinski:** daí?

**Renata Dias Batista:** Eh,

**Natan Rodrigues De Oliveira:** explicar.

**Renata Dias Batista:** o Renato mandou um vídeo numa trad o passo a passo ali da da assinatura em tela. E aí, como a gente tá recebendo ele no SMS, quando a gente chega na tela de token, a gente não recebe automaticamente o token. Então você tem que esperar os minutinhos ali e clicar em reenviar para ir chegar o token no SMS. Então, a gente tem algumas opções. Eh, a primeira que eu fiz ali foi a da gente tirar essa primeira comunicação via SMS. Então você não recebe mais o link eh de assinatura, até mesmo porque se você receber o link primeiro, eh você já sai da tela ali para poder olhar. Você recebe duas coisas ao mesmo tempo, pode ficar, né, ainda mais confuso.

  
  

### **00:23:50**

  

**Renata Dias Batista:** É, e aí então você já receberia direto ali o SMS, mas a gente tem outras opções lá na Clicks Sign, que é o que eu tô validando aqui agora, pra gente poder ter eh um deck maior de comparações.

**Guilherme Malinski:** Tá. Eh, querem falar aí primeiro? Eita. Fala

**Erika Miwa Takahama:** É só um ponto que eu pensei agora, eh, em casos onde no futuro vai ter comercial e ele vai precisar,

**Guilherme Malinski:** aí,

**Erika Miwa Takahama:** meu Deus, que tava l eh comercial vai precisar eh reenviar o link pro cliente. Eh, acho que não teria problema isso, né? Acho que a gente acabaria enviando o componente,

**Ronaldo Dias:** Acho que enviaria o link da experiência.

**Erika Miwa Takahama:** tá?

**Ronaldo Dias:** Envie o link do componente da experiência,

**Erika Miwa Takahama:** Tá, beleza,

**Ronaldo Dias:** tá? Minha minha visão,

**Erika Miwa Takahama:** tá,

**Ronaldo Dias:** tá, gente?

**Erika Miwa Takahama:** tá.

**Ronaldo Dias:** Talvez o garantidor não tem garantidor ainda.

**Erika Miwa Takahama:** Ah, tem um

**Ronaldo Dias:** Vai ter em algum momento,

**Erika Miwa Takahama:** garantior.

**Ronaldo Dias:** aí mês que vem, mas o garantidor eu acho que a gente não vai jogar na experiência, que a experiência é logada, né?

  
  

### **00:24:47**

  

**Ronaldo Dias:** Então, talvez vai ter um fluxo de assinatura por fora,

**Erika Miwa Takahama:** É verdade.

**Ronaldo Dias:** tá?

**Natan Rodrigues De Oliveira:** Boa.

**Renata Dias Batista:** A ideia é fazer uma tabela e fazer o reenviar nosso,

**Natan Rodrigues De Oliveira:** Manda aí.

**Renata Dias Batista:** porque quando a gente hoje a gente cadastra lá o tipo que ele que a gente quer que ele receba, se é SMS ou e-mail. Então, se a gente for reenviar, a gente olha esse lugar. Eh, é um específico de eh assinatura, é link de assinatura. bem específico esse essa essa questão, só que, por exemplo, o lembrete ele é outro campo, então ele vai continuar sendo visado caso ele não assinar. Então eu acho que vale a gente eh colocar tudo isso no papel para todo mundo conseguir ver mais fácil e as opções, porque eh são é uma confusão ali de de opções com outras opções e tudo mais, mas eh então a gente também tem o o e-mail, né, se precisar mandar por outro canal de novo depois também. Então tem outras opções ali.

**Natan Rodrigues De Oliveira:** Boa. É só um ponto que eu que eu levantei ali na trad, ô ô, Gui, eh, eu só tava preocupado da gente ficar 100% dependente da assinatura em tela e caso alguma coisa acontecesse ali na na experiência do usuário, ele não teria esse link para assinar no mesmo dia, ele só teria esse link um dia depois, que é o que a o que a Renata comentou sobre o lembrete, né?

  
  

### **00:26:04**

  

**Natan Rodrigues De Oliveira:** Aí, pro caso de consignado, a gente manteve o link sendo enviado, só que por e-mail. Aí, e-mail é uma coisa um pouco menos acessível do que o o próprio SMS, né? Aí talvez a gente possa manter como o consignado faz, mandando por e-mail. E aí a gente evolui isso com a Iris, né? a gente mandar via WhatsApp, via SMS pro cliente viais, porque isso também eh tem tem custos lá na Click, se eu não tô

**Guilherme Malinski:** Boa.

**Natan Rodrigues De Oliveira:** enganado.

**Guilherme Malinski:** Que daí o que você tá falando é essa segunda solução que é o lembrete. Em caso ele dele não ter assinado ainda, a gente já manda para ele lá para ele assinar, não é isso? Por outro

**Natan Rodrigues De Oliveira:** Isso, mas aí no eh no mesmo dia,

**Guilherme Malinski:** canal,

**Natan Rodrigues De Oliveira:** né? Porque essa questão do lembrete da Click Sign.

**Henrique Luiz Sousa:** aqui

**Guilherme Malinski:** certo? que daí com a íris a gente já tendo o link aqui, a gente criaria a comunicação para disparar pro cliente. A gente viu que ele ainda não assinou no mesmo dia.

  
  

### **00:27:00**

  

**Natan Rodrigues De Oliveira:** Ja.

**Guilherme Malinski:** Tá,

**Henrique Luiz Sousa:** Gente, desculpa passar na frente, mas só para reagir a esse ponto.

**Renato Filippelli:** Так.

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** entendi.

**Henrique Luiz Sousa:** uma vez que a gente tá com a experiência de tela e a gente tem o hub, né? Eh, será que a gente vai ter algum cenário de onde ele tenha problemas com isso? assim que ele possa ter uma experiência ruim que o leve a ir para e-mail.

**Guilherme Malinski:** Eu acho que não,

**Natan Rodrigues De Oliveira:** Acho que vale testes.

**Guilherme Malinski:** porque pelo que o só o garantidor,

**Henrique Luiz Sousa:** Oi.

**Guilherme Malinski:** que é o que o Ronaldo falou, o garantidor ele não vai ter área logada,

**Henrique Luiz Sousa:** Eh,

**Guilherme Malinski:** não vai conseguir visualizar o contrato para assinar por lá, né? Aí ele teria o link,

**Henrique Luiz Sousa:** eh, é, eu traria o garantidor num segundo momento, tá? Eu pensando,

**Guilherme Malinski:** mas para esse não.

**Henrique Luiz Sousa:** focaria nessa na experiência que nós temos agora.

**Guilherme Malinski:** M.

**Henrique Luiz Sousa:** Vamos deixar o garantidor a hora que que o perfil dele for entrar também, a gente olha para ele com mais carinho ali, de forma mais específica.

  
  

### **00:27:58**

  

**Ronaldo Dias:** Mas só para entrar aqui no meio, galera,

**Renato Filippelli:** Ja.

**Ronaldo Dias:** eh, será que eu tava com a dúvida inicial, mas aqui acho que a gente tá falando de do lembrete, não é o envio do token, que é a confirmação de assinatura,

**Henrique Luiz Sousa:** Eu

**Ronaldo Dias:** é só o lembrete dá para pessoa pra pessoa assinar, certo? Essa é a dificuldade que é o momento que a gente manda essa comunicação do você chegou na assinatura. É isso, né? Não é o token mesmo. É o código que eu

**Henrique Luiz Sousa:** acho que entram os dois casos,

**Erika Miwa Takahama:** É todas,

**Henrique Luiz Sousa:** né?

**Erika Miwa Takahama:** né? É.

**Henrique Luiz Sousa:** É,

**Ronaldo Dias:** recebo.

**Henrique Luiz Sousa:** entra a questão do token ali e da forma que ele tá recebendo e também o o link de assinatura que ele tá que ele pode receber via SMS e tirar ele da experiência, né? Então você recebe ali o link, aí você clica no link, sai e assina por fora.

**Ronaldo Dias:** os lembretes,

**Renata Dias Batista:** Isso.

**Henrique Luiz Sousa:** Так.

**Ronaldo Dias:** eu tomaria um pouco de cuidado porque eu acho que tem um risco grande de existir uma sobreposição de comunicações, tá? Porque posso estar com feeling só do autoecut do novo, tá?

  
  

### **00:28:58**

  

**Ronaldo Dias:** Mas a junto com CRM já tem uma régua de comunicação para engajar o cliente nessa etapa. Se a gente manda outro lembrete aqui, às vezes, principalmente pelo mesmo canal, a gente pode tá bombardeando o cliente ali de mensagem com o mesmo intuito. Me parece que esse controle mais fino do da cadência de quando aciona o cliente para lembrar ele de assinar, eu acho que fica faz mais sentido tá no escopo das BUUS controlarem essa parte, na minha opinião, mas aqui a opinião não significa que tá certo, tá? a gente pode discutir melhor, mas agora se o ponto é o token para assinar aí eu acho que eu aí é o modo aí sim é com a gente mesmo,

**Renato Filippelli:** Ja.

**Ronaldo Dias:** não tem como fugir, tá? E aí pelo que a Renata me descreveu, acho que ter que criar, clicar para reenviar para receber é ruim, né? Acho que o ideal é quando eu acessasse a tela, eu já recebesse. Nesse caso você entende bem a dor.

**Renata Dias Batista:** Isso. É, hoje a gente tem o envio por SMS aí, do jeito que a gente colocou a assinatura em tela tá sobrepom. Então a gente tem dois eh que fazem a mesma comunicação, né? Então, como um tá em cima do outro, a gente acaba tendo que refazer esse reenvio.

  
  

### **00:30:07**

  

**Renata Dias Batista:** Então, a ideia seria tirar esse primeiro pra gente ter só essa segunda opção. Mas na Clix tem algumas outras também que a gente pode validar ali, por exemplo, para enviar pelo SMS, mas ele não precisar olhar. Então,

**Renato Filippelli:** Eu

**Renata Dias Batista:** ele vai ver ali que chegou para ele alguma coisa. Quando ele clicar, já vai est que tá assinado, mas ele já vai ter ali a já vai ter feito a ação, né? Mas caso não tenha feito, vai tá lá no SMS ponto.

**Renato Filippelli:** acho que a gente tá muito no como, pessoal. Talvez vale a gente alinhar com a Click Sign se é um bug do lado deles ou não. Sabe como que é a comunicação que a gente faz? A gente pode mandar no canal lá.

**Guilherme Malinski:** É, a gente tem o canal, eu posso falar aqui com a Iana aqui direto já pelo pelo Slack também, mas acho que é legal ficar na tradicar de histórico ali. Mas só eu não entendi ainda. Calma aí, eu tô bem atrás ainda no assunto. É, a gente tá querendo discutir se a gente vai tirar o token lá da etapa de assinatura do cliente em

**Renato Filippelli:** É, esse é o como é isso que eu queria separar.

  
  

### **00:31:06**

  

**Guilherme Malinski:** tela.

**Renato Filippelli:** Acho que eu queria trazer qual que é o o problema nosso.

**Guilherme Malinski:** Então é isso que eu quero entender. O problema é que o token não tá

**Renato Filippelli:** Quando a gente faz a assinatura,

**Guilherme Malinski:** chegando.

**Renato Filippelli:** quando tem a experiência de assinatura em tela, hoje o SMS é enviado o link de assinatura, né? Então é o o link para ele clicar lá e assinar por fora.

**Guilherme Malinski:** Certo.

**Renato Filippelli:** Na experiência do assinatura em tela, ele chega numa etapa depois ali de preencher o token.

**Guilherme Malinski:** Certo? que é para ele poder visualizar o documento.

**Renato Filippelli:** Não, ele já visualizou.

**Guilherme Malinski:** Ah, para confirmar a assinatura. Tá certo, terminei.

**Renato Filippelli:** Eh, na experiência de adicionatura em tela,

**Guilherme Malinski:** Tá certo.

**Renato Filippelli:** isso não vem autopreenchido.

**Guilherme Malinski:** Ele tem que abrir o e-mail ou SMS lá, pegar o token,

**Renato Filippelli:** Então,

**Guilherme Malinski:** inserir lá.

**Renato Filippelli:** esse token não tá claro no SMS porque é um link e não só o token.

**Guilherme Malinski:** É um link, não é o número do código.

**Renato Filippelli:** Tem um interrogação quer parar,

  
  

### **00:32:01**

  

**Guilherme Malinski:** M.

**Renato Filippelli:** né? Aí, mais técnico tem o do token, mas não é claro que aquele é o token para ele

**Renata Dias Batista:** Isso. Esse é o primeiro, né, que ele já recebe hoje,

**Renato Filippelli:** assinar.

**Renata Dias Batista:** que ele interpreta como link de assinatura. Pronto. Aí o segundo, quando a gente tá lá na tela, ele vai receber só o link, ó, só o o o token. Então fica separado pro pro usuário lá, vai ficar mais claro que ele recebeu o token.

**Henrique Luiz Sousa:** É,

**Renata Dias Batista:** Só que hoje ele tá recebendo dois.

**Ronaldo Dias:** é que o esse primeiro

**Henrique Luiz Sousa:** é esse, é esse que é o caso, né? Ele tá recebendo o link para assinar e aí o link tem o token,

**Renata Dias Batista:** É isso.

**Henrique Luiz Sousa:** mas não é o token específico. Então,

**Renata Dias Batista:** E aí?

**Henrique Luiz Sousa:** a gente tem que parar de mandar o link para ele,

**Renata Dias Batista:** Uhum.

**Henrique Luiz Sousa:** por SMS e já mandar apenas o token. S.

**Renata Dias Batista:** Isso.

**Natan Rodrigues De Oliveira:** Mas a gente já confirmou se isso é a causa.

**Renata Dias Batista:** Eu testei te trocando e deu.

  
  

### **00:32:47**

  

**Natan Rodrigues De Oliveira:** É isso que eu queria.

**Renata Dias Batista:** É, se ele não enviar o link, ele já recebe só o SMS, sem precisar clicar lá no reenviar o token.

**Natan Rodrigues De Oliveira:** Ah, então acho que vale a pena. discutir, eh, assim como o Renato comentou, acho que vai a pena discutir com aquele sign porque lá na experiência de consignado isso não acontece, mas claro que a gente recebe via e-mail, então não é um link assinado, tal. Acho que vale a pena levantar esse

**Guilherme Malinski:** A experiência do consignado, quando ele chega na parte do token,

**Natan Rodrigues De Oliveira:** ponto.

**Guilherme Malinski:** ele recebe certinho token separado via. É, o problema pode ser o canal,

**Natan Rodrigues De Oliveira:** Sim,

**Guilherme Malinski:** cara.

**Renata Dias Batista:** Mas ele recebe dois dois duas vezes ou

**Guilherme Malinski:** Lá ele tem assinatura em tela.

**Renata Dias Batista:** quê?

**Natan Rodrigues De Oliveira:** ele recebe o link.

**Guilherme Malinski:** Ele recebe o link paraa assinatura via e-mail, que é o que já acontece, e vai receber o token depois por e-mail também.

**Natan Rodrigues De Oliveira:** Sem problemas.

**Renata Dias Batista:** Então,

**Guilherme Malinski:** Eu acho que deve ser só o SMS. Eu acho que é legal talvez resolver o problema do SMS, porque para alta a conversão é maior por SMS.

  
  

### **00:33:39**

  

**Guilherme Malinski:** É por isso que a gente definiu assim, né? Sempre foi melhor do cliente abrir o SMS dele, clicar para assinar por lá e também pegar o token para inserir lá para fechar o a assinatura dele. Eu vou levantar esse ponto lá, tá? Eu acho que pode ser um só um bug lá. Sei o que o que ele tá acontecendo é que ele tá enviando o link de assinatura junto com o token. É uma mensagem só com tudo. É isso, né? E aí, por isso que tem que clicar em reenviar lá para ficar mais claro que é o token que ele precisa inserir. É isso, né?

**Renata Dias Batista:** Isso ele interpreta como se fosse os que ele já mandou os dois juntos.

**Guilherme Malinski:** Entendi.

**Renata Dias Batista:** Isso.

**Guilherme Malinski:** Tá bom. Não, acho que dá para escalar lá. Vocês têm um print de como que chega isso para me mandar?

**Henrique Luiz Sousa:** 9

**Renata Dias Batista:** O Renato mandou direitinho como que chega o o vídeo.

**Guilherme Malinski:** Ah, tá. Eu vou pegar lá. Boa. O Natal acho que me marcou aqui na pré. Eu vou dar uma olhada lá e já falo agora com eles aqui.

  
  

### **00:34:30**

  

**Guilherme Malinski:** E cara, acho que é só resolver, sabe? É só eles conseguirem identificar que um momento é depois do outro para o SMS. E acho que vai funcionar igual de consignado. Se for ver e-mail ali, o ideal era ficar igualzinho. Ele receber sempre o de assinatura também via SMS. E quando ele chegasse na etapa, desinserir o token, receber separado o token bonitinho, sem precisar apertar no reenviar lá, porque daí, pô, sei lá, o cara não, o cara fechou o Chrome dele lá, ele sabe que tem um lembrete, é quase um lembrete também. O envio VSMS para ele já fica lá no no celular em notificações para ele que ele recebeu um contrato para

**Renato Filippelli:** Eu

**Guilherme Malinski:** assinar. Então já agiliza também. Boa. Eu vou levantar isso aí com eles lá e eu marco vocês na trad. Boa. Tem mais algum ponto aí? Alguma coisa?

**Henrique Luiz Sousa:** F.

**Renato Filippelli:** só fiquei na dúvida, R, eh, dos testes ali, a gente conseguiu subiu o código em na master, o pessoal conseguiu avaliar sua PR.

  
  

### **00:35:35**

  

**Renata Dias Batista:** Ah, o do fronte. Sim, fronte tá

**Renato Filippelli:** Ah, beleza.

**Renata Dias Batista:** resolvido.

**Renato Filippelli:** E que a gente tem o o que que de fato a gente tem de atividades ali do Ners.

**Renata Dias Batista:** Acho que agora já acabou.

**Ronaldo Dias:** Agora

**Renata Dias Batista:** que agora eles estão olhando ali a questão do hubo mais e só essa questão ali do token e tudo mais.

**Ronaldo Dias:** Quero

**Renata Dias Batista:** já valido. Mas aí é questão nossa, né?

**Renato Filippelli:** Вот.

**Ronaldo Dias:** é o tanto que a galera, eu eu até entrei na dele, gente. Eh, é legal para mim atualizar também, mas porque eu vi que lá o pessoal já tava destravando o ponto que a gente tava precisando aqui. Então, até para garantir que a gente tá alinhado para eh combinar os testes aí, provavelmente alguma coisa já deve dar para em breve, talvez à tarde já rodar alguma coisa mais integrada,

**Henrique Luiz Sousa:** 40.

**Ronaldo Dias:** pelo que eu entendi.

**Henrique Luiz Sousa:** Quanto

**Renato Filippelli:** Valeu,

**Ronaldo Dias:** Mas a gente chegou a combinar com o pessoal lá de orchestration, já um teste mais integrado, porque eu vi que eles estavam finalizando a hub. Eu não sei, pelo que eu entendi,

**Renata Dias Batista:** Isso é,

  
  

### **00:36:40**

  

**Ronaldo Dias:** acho que a tarde já estaria disponível. Acho que é isso, né?

**Renata Dias Batista:** mas a gente não chegou a combinar teste ainda, não, mas já tá pronto para para rodar tudo ali,

**Ronaldo Dias:** Boa.

**Renata Dias Batista:** tudo junto.

**Renato Filippelli:** que eu combinei,

**Ronaldo Dias:** Legal.

**Renato Filippelli:** eu comentei na dele do do Gus puxar. Ele vai mandar alguma coisa no canal, aí eu sugeri de ele de marcar contra e a R. Aí a gente quando chegarem nessa etapa a gente consegue se

**Ronaldo Dias:** Boa.

**Renato Filippelli:** juntar.

**Ronaldo Dias:** O levantou e baixou. Ia falar alguma coisa.

**Guilherme Malinski:** Não, não, de boa. Eu vou tratar assim que ele era sobre o o Renan me perguntou uma coisa de Contracts orquestração, mas a gente fala assim que ele valeu galera.

**Henrique Luiz Sousa:** 12

**Guilherme Malinski:** Boa almoço aí para

**Renata Dias Batista:** Olha,

**Ronaldo Dias:** Boa. Valeu,

**Erika Miwa Takahama:** Valeu,

**Ronaldo Dias:** pessoal.

**Erika Miwa Takahama:** pessoal.

**Guilherme Malinski:** vocês.

**Renata Dias Batista:** gente.

**Renato Filippelli:** Valeu.

**Henrique Luiz Sousa:** Valeu, ô Natã,

**Maicon Barbosa Fiuza:** Gente,

**Henrique Luiz Sousa:** quer ficar um segundinho aí?

  
  

### **00:37:31**

  

**Renato Filippelli:** Hum.

**Guilherme Malinski:** Hum.

**Natan Rodrigues De Oliveira:** Hum.

**Renato Filippelli:** Falou.

**Guilherme Malinski:** Valeu,

**Natan Rodrigues De Oliveira:** É agora, gente. Valeu. Ó,

**Guilherme Malinski:** valeu,

**Natan Rodrigues De Oliveira:** muito bom trabalhar com vocês aí,

**Guilherme Malinski:** valeu. Ô, foi bom,

**Natan Rodrigues De Oliveira:** viu?

**Guilherme Malinski:** hein?

**Renato Filippelli:** Prazer.

**Natan Rodrigues De Oliveira:** Falou.

**Renato Filippelli:** Amen.

**Henrique Luiz Sousa:** Ai, ai.

**Natan Rodrigues De Oliveira:** Ô,

**Henrique Luiz Sousa:** Só para eu te mostrar como que que é,

**Natan Rodrigues De Oliveira:** Henrique.

**Henrique Luiz Sousa:** onde que

**Natan Rodrigues De Oliveira:** Ah, boa. Não,

**Henrique Luiz Sousa:** acessa.

**Natan Rodrigues De Oliveira:** então eu eu tô eu tô indo aqui pelo Google porque eu acho que eu já acessei,

**Henrique Luiz Sousa:** É,

**Natan Rodrigues De Oliveira:** cara.

**Henrique Luiz Sousa:** então tem que tá na VPN da Creditas. Aí você vem por aqui, ó,

**Natan Rodrigues De Oliveira:** Hum.

**Henrique Luiz Sousa:** nos aplicativos tem um que é o Quick

**Natan Rodrigues De Oliveira:** PP.

**Henrique Luiz Sousa:** Suit. Cadê? Aqui, ó.

  
  

### **00:38:03**

  

**Natan Rodrigues De Oliveira:** Pera aí,

**Henrique Luiz Sousa:** Aí você abre ele.

**Natan Rodrigues De Oliveira:** pera aí, pera aí. Cadê a tua tela?

**Henrique Luiz Sousa:** Aí ele parou de compartilhar a minha tela.

**Natan Rodrigues De Oliveira:** Pera aí.

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** Ah, manda aí, J, por

**Henrique Luiz Sousa:** Eh,

**Natan Rodrigues De Oliveira:** favor.

**Henrique Luiz Sousa:** aí ele faz um, se você tiver permissão, ele faz esse processo de autenticação. Aí aquele link que eu te mandei funciona, entendeu? Ou você pode pesquisar aqui também,

**Natan Rodrigues De Oliveira:** Não, então eu entrei,

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** ó,

**Henrique Luiz Sousa:** benefícios novo

**Natan Rodrigues De Oliveira:** eu vou até eu vou até compartilhar minha minha tela.

**Henrique Luiz Sousa:** consignado.

**Natan Rodrigues De Oliveira:** Eu entrei pelo direto pelo pelo Google ali.

**Henrique Luiz Sousa:** Hum.

**Natan Rodrigues De Oliveira:** Tu tá vendo minha tela?

**Henrique Luiz Sousa:** Ã, não, que estranho. Você não tava,

**Natan Rodrigues De Oliveira:** Pera aí.

**Henrique Luiz Sousa:** você tava vendo a minha do quickite aberta, não, né?

**Natan Rodrigues De Oliveira:** Não, quickite não.

**Henrique Luiz Sousa:** Que estranho.

  
  

### **00:38:44**

  

**Natan Rodrigues De Oliveira:** Ó,

**Henrique Luiz Sousa:** Agora abriu aí.

**Natan Rodrigues De Oliveira:** então é esse aqui.

**Henrique Luiz Sousa:** Ah, sua tela entrou aí. Vai pesquisar agora.

**Natan Rodrigues De Oliveira:** Hã? Consegnado.

**Henrique Luiz Sousa:** coloca benefícios aí. Vamos ver se vai aí esse primeiro.

**Natan Rodrigues De Oliveira:** Benefícios.

**Henrique Luiz Sousa:** Isso.

**Natan Rodrigues De Oliveira:** Ah,

**Henrique Luiz Sousa:** Tá aí.

**Natan Rodrigues De Oliveira:** beleza.

**Henrique Luiz Sousa:** Esse é o funil.

**Natan Rodrigues De Oliveira:** Tá.

**Henrique Luiz Sousa:** Aí tem uma etapa contratos assinados, que é o que eu te mandei lá no print que mostra aí o por todo o período.

**Natan Rodrigues De Oliveira:** Uhum.

**Henrique Luiz Sousa:** Aí se você der uma olhada, ele tá do mais antigo pro mais novo, né? Então, a primeira coluna é dia 18 de julho e lá no final

**Natan Rodrigues De Oliveira:** Se eu tiver,

**Henrique Luiz Sousa:** é tem até o 25 de agosto,

**Natan Rodrigues De Oliveira:** ó, 18. Eu acho que eu habilitei no dia 20.

**Henrique Luiz Sousa:** mas ag de agosto,

**Natan Rodrigues De Oliveira:** No dia 20.

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** Isso aqui é Ah,

  
  

### **00:39:42**

  

**Henrique Luiz Sousa:** É,

**Natan Rodrigues De Oliveira:** aqui é sete. Uai,

**Henrique Luiz Sousa:** é sete ainda.

**Natan Rodrigues De Oliveira:** como é que eu posso?

**Henrique Luiz Sousa:** É uma rolagenzinha mais embaixo aí. Não. Eh,

**Natan Rodrigues De Oliveira:** Ah,

**Henrique Luiz Sousa:** na naquela tabela mesmo tem aí na última linha dela tem uma barrinha de

**Natan Rodrigues De Oliveira:** sim. Ah,

**Henrique Luiz Sousa:** rolagem eh

**Natan Rodrigues De Oliveira:** ah, tá, tá. Perdão, perdão,

**Henrique Luiz Sousa:** horizontal.

**Natan Rodrigues De Oliveira:** perdão. Aqui, pera aí. Nossa, é ruim, mas tudo bem. Eh,

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** 18 foi dia 20. Aqui a gente tava nos 91 lá,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** né? Onde que tá contrato assinado? aqui.

**Henrique Luiz Sousa:** Aqui, ó.

**Natan Rodrigues De Oliveira:** Filtrados interesse.

**Henrique Luiz Sousa:** É contratos assinados no dia

**Natan Rodrigues De Oliveira:** Eh, eita. Ah,

**Henrique Luiz Sousa:** 20. Ele quebra o tamanho,

**Natan Rodrigues De Oliveira:** pera aí.

  
  

### **00:40:25**

  

**Natan Rodrigues De Oliveira:** Porcentagem.

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** Ah, aqui, ó.

**Henrique Luiz Sousa:** Aqui 18 no dia 20.

**Natan Rodrigues De Oliveira:** Eh, eu acho, eh,

**Henrique Luiz Sousa:** Hum.

**Natan Rodrigues De Oliveira:** por ué, 1500%, 87 86. É,

**Henrique Luiz Sousa:** Então teve tem algum dia que bugou,

**Natan Rodrigues De Oliveira:** eu Aham.

**Henrique Luiz Sousa:** tá? Emitido, assinado, ó, em média 88, 92, 89, os dias anteriores, né? 86, 91.

**Natan Rodrigues De Oliveira:** Sim.

**Henrique Luiz Sousa:** Então ele vai ir aí vai entre 86 e 92,

**Natan Rodrigues De Oliveira:** Então, antes,

**Henrique Luiz Sousa:** mínimo máximo. Hum.

**Natan Rodrigues De Oliveira:** antes eh parecia que tava sempre acima dos 90, tá vendo?

**Henrique Luiz Sousa:** Hum.

**Natan Rodrigues De Oliveira:** Aí agora parece que foi para baixo dos 90. A gente tá vendo muito mais abaixo do 90.

**Henrique Luiz Sousa:** Sim.

**Natan Rodrigues De Oliveira:** Então,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** realmente parece que deu uma caída e o pessoal tava me compartilhando. Esse aqui, ó.

  
  

### **00:41:10**

  

**Natan Rodrigues De Oliveira:** Não foi lá na própria.

**Henrique Luiz Sousa:** Ah,

**Natan Rodrigues De Oliveira:** Só um momentinho, tá?

**Henrique Luiz Sousa:** tranquilo.

**Natan Rodrigues De Oliveira:** Aqui, ó. Então, é, ele ele eles estavam mostrando também esse tava aqui,

**Henrique Luiz Sousa:** Ah, tá.

**Natan Rodrigues De Oliveira:** ó, sabe, na casa dos 90 95,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** aí depois caiu pr pra casa de baixo,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** entendeu? Aí eu tô dando uma olhada assim,

**Henrique Luiz Sousa:** Entendi.

**Natan Rodrigues De Oliveira:** eu eu tô vendo muitos clientes passando, claro, até porque tá nos quase 90% aqui, né? Então tem mu tem muita gente passando com sucesso,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** mas realmente tem um pouco mais de pessoas que estão tendo uma uma péssima experiência. E aí eu tô tentando investigar justamente esse ponto,

**Henrique Luiz Sousa:** Tak.

**Natan Rodrigues De Oliveira:** onde que a gente tá onde que a gente tá falhando, né? A expectativa era subir esse gráfico,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** mas a gente caiu um pouquinho.

**Henrique Luiz Sousa:** Boa, boa.

  
  

### **00:42:02**

  

**Henrique Luiz Sousa:** Tá. Não, beleza. Eh,

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** eh, a gente será que pode estar com algum layout quebrando, alguma coisa na experiência, algum problema?

**Natan Rodrigues De Oliveira:** Então é é isso que eu tô investigando. Eu tô vendo que eu tô eu tô usando três clientes de exemplo,

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** né? dois que tiveram o mesmo erro e eles abriram chamado.

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** O outro abriu chamado também, só que ontem à noite, 10 da noite, ele conseguiu reacessar e conseguiu assinar com sucesso. Aí eu tô usando esses três casos junto com o Cloud ali para tentar entender onde que o cliente pode estar falhando,

**Henrique Luiz Sousa:** Tá.

**Natan Rodrigues De Oliveira:** onde que a gente tá quebrando a experiência e tudo mais. Eu tô vendo que o cliente tá vendo a a tela do widget,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** ele tá vendo aquela primeira tela, mas ele não tá clicando no botão para poder solicitar a assinatura.

**Henrique Luiz Sousa:** Tá.

**Natan Rodrigues De Oliveira:** Ele tá vendo mais de uma vez,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** então aquela tela tá recarregando pelo menos umas quatro, cinco vezes.

  
  

### **00:42:55**

  

**Henrique Luiz Sousa:** Hum,

**Natan Rodrigues De Oliveira:** Aí eu quero entender o que que tá acontecendo.

**Henrique Luiz Sousa:** entendi. A gente tem data do run lá.

**Natan Rodrigues De Oliveira:** RAM não

**Henrique Luiz Sousa:** Não, cara. Ativa ele pra gente ter visibilidade do que tá acontecendo também.

**Natan Rodrigues De Oliveira:** é

**Henrique Luiz Sousa:** Às vezes pegar uma amostra ali de gente com problema, a gente consegue

**Natan Rodrigues De Oliveira:** aí eu teria que ativar então lá em lá no no próprio lead de benefícios,

**Henrique Luiz Sousa:** matar.

**Natan Rodrigues De Oliveira:** né? Porque aqui no Widget a gente usa a instância do datad que é passada paraa gente,

**Henrique Luiz Sousa:** Hum.

**Natan Rodrigues De Oliveira:** então eu teria que ativar lá para

**Henrique Luiz Sousa:** É que a gente a gente pode ativar no nosso componente também,

**Natan Rodrigues De Oliveira:** eles.

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** Então é que é que pelo ID

**Henrique Luiz Sousa:** Eles continuam, eles tá, deixa só entender.

**Natan Rodrigues De Oliveira:** Humsa

**Henrique Luiz Sousa:** Eles estão usando o nosso MFE ainda ou eles já tão usando direto do CJ widits?

**Natan Rodrigues De Oliveira:** queda foi do CJ Widget.

**Henrique Luiz Sousa:** Foi. Ah, foi já usando do CJ Widit. A gente tem o Data Dog Run, o CJ Widit, não

  
  

### **00:43:53**

  

**Natan Rodrigues De Oliveira:** Então, pelo que eu entendi,

**Henrique Luiz Sousa:** tem?

**Natan Rodrigues De Oliveira:** eh, a gente usa a instância do do datg que vem pelo pelo lead form. Então,

**Henrique Luiz Sousa:** Hum.

**Natan Rodrigues De Oliveira:** como lá do lado de benefício eles não ativam o RAM,

**Henrique Luiz Sousa:** Ah, entendi.

**Natan Rodrigues De Oliveira:** a gente também não consegue ativar aqui do nosso lado. Mas eu acho que pode ser um jeito,

**Henrique Luiz Sousa:** Entendi.

**Natan Rodrigues De Oliveira:** porque realmente fica bem difícil de ver assim a experiência só pelos logs, sabe? Eu não,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** eu não tô conseguindo gente entender se o cliente tá tendo erro na ao carregar a tela,

**Henrique Luiz Sousa:** É.

**Natan Rodrigues De Oliveira:** coisas desse tipo.

**Henrique Luiz Sousa:** Ah, boa.

**Natan Rodrigues De Oliveira:** Tá sendo um pouco difícil.

**Henrique Luiz Sousa:** É, o o R o custo dele é bem alto, tá? Então, possivelmente a gente pode ter alguma barreira lá,

**Natan Rodrigues De Oliveira:** Sim.

**Henrique Luiz Sousa:** mas a gente, se a gente isso entrar com uma proposta de deixar por um dia ligado só alguma coisa assim e já desligar,

**Natan Rodrigues De Oliveira:** Aham.

**Henrique Luiz Sousa:** talvez seja mais fácil para conseguir, mas

**Natan Rodrigues De Oliveira:** Beleza, beleza. Eu vou,

**Henrique Luiz Sousa:** boa.

**Natan Rodrigues De Oliveira:** eu vou entender com o pessoal antes de ligar o RAM. Eu vou entender com eles como é que eles fazem esse debug, sabe?

**Henrique Luiz Sousa:** Uhum. Beleza.

**Natan Rodrigues De Oliveira:** Beleza. Aí eu vou atualizando você,

**Henrique Luiz Sousa:** Fechado.

**Natan Rodrigues De Oliveira:** Henrique.

**Henrique Luiz Sousa:** Maravilha.

**Natan Rodrigues De Oliveira:** Fechou?

**Henrique Luiz Sousa:** precisar de alguma coisa, de alguma ajuda,

**Natan Rodrigues De Oliveira:** Sim,

**Henrique Luiz Sousa:** me marca lá na trad também que eu dou um reforço.

**Natan Rodrigues De Oliveira:** sim, Marco. Sim. Fechou.

**Henrique Luiz Sousa:** Valeu, Natan.

**Natan Rodrigues De Oliveira:** Valeu, viu? Estamos junto.

**Henrique Luiz Sousa:** Valeu. Ciao.

  
  

### **A transcrição foi encerrada após 00:45:13**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr