# ð Observações  

 27 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjAzMjdUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.6s4vl0qh8fws) 

  

### Resumo

Atualização do fluxo CAF via Wiremock está operacional, mas o tempo nas reuniões gerais foi debatido, com atenção à complexidade da transição para LAP ID.  
  
**Fluxo CAF Wiremock funcional**  
O fluxo CF com Wiremock foi confirmado como funcional, permitindo testes completos de verify AI em staging; uma decisão foi tomada para remover o HMC do endpoint do callback CAF. Contudo, a implementação total aguarda respostas da CAF para finalizar as etapas pendentes.  
  
**Reuniões Gerais e Produtividade**  
A reunião geral de iniciativas foi considerada rica em aprendizado de contexto, mas ineficiente no gerenciamento de tempo, com iniciativas menores recebendo pouca atenção. O consenso foi que a prioridade é otimizar o tempo das reuniões para maior produtividade.  
  
**Complexidade LAP ID e Erros**  
A equipe argumentou que usar o LAP ID diretamente nos microfrontends de biometria adicionaria complexidade de regras de negócio, e o uso atual de BioID e DoID já é suficiente. Foi identificado um aumento no erro “falha ao atualizar capturas de documentos”, um problema relacionado ao novo SDK unificado que causa perdas financeiras significativas.

### Detalhes

  - **Atualização do Fluxo CF com Wiremock**: Gustavo Akira Uekita confirmou que o fluxo CF com Wiremock está funcionando corretamente e que a documentação da CAF parece estar correta. Eles estão aguardando respostas da CAF sobre algumas perguntas enviadas, mas o processo geral está tranquilo. Será necessário remover o HMC do Endpo, pois a implementação anterior se baseava em uma documentação da CAF que não correspondia ao produto contratado, o que é visto como um desvio do Spike inicial, e não um erro do time ([00:00:00](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.905pzw8qt0oa)).
  - **Discussão sobre Reunião Geral de Iniciativas**: Thiago Lobo Da Silva e Gustavo Akira Uekita consideraram a reunião geral interessante, embora possa não ter sido totalmente relevante para o time, pois passaram a maior parte do tempo apenas como ouvintes. Gustavo Akira Uekita e Luiz Morais concordaram que a gestão do tempo na reunião poderia ter sido melhor, já que todas as iniciativas receberam o mesmo tempo, resultando em pouco tempo para as menores ([00:01:48](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.h7smipacergg)). Luiz Morais acrescentou que a reunião forneceu momentos ricos de aprendizado sobre outros contextos e a relação de \*trust\* com outras \*squads\*, e que, apesar das dificuldades de organização, é melhor ter a reunião do que não ter ([00:03:03](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.5emawbyie9x9)).
  - **Otimização do Tempo em Reuniões**: A equipe discutiu que o problema não é a reunião em si, mas a necessidade de otimizar o tempo para torná-la mais produtiva. Gustavo Akira Uekita mencionou que em iniciativas como as de \*insurance\*, o tempo gasto como ouvinte não foi proveitoso, pois não era algo diretamente relacionado ao \*trust\*. Eles notaram que o assunto de dados é complicado e, embora a mudança para Postb seja inevitável, questionaram se era crucial para o Q2 ([00:04:16](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.8k5d42qghs14)).
  - **Confirmação do Fluxo CAF via Wiremock**: Gustavo Akira Uekita informou que o fluxo via CAF está funcionando e que a equipe pode testar o fluxo completo de \*verify AI\*, desde o envio de documentos para o Document Manager até o resultado final ([00:04:16](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.8k5d42qghs14)). Gustavo Akira Uekita está em contato com a CAF para finalizar as etapas, mas o fluxo de testes em \*staging\* via Wiremock já está operacional ([00:05:26](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.ag9sc96fl6tq)) ([00:10:50](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.igsxysfyuli0)).
  - **Análise de PR e Riscos de Deploy**: Luiz Morais perguntou se deveria subir um PR com criação de índices na sexta-feira, lembrando-se de problemas anteriores. Gustavo Akira Uekita recomendou que subissem o PR, mas pediram que não o fizessem muito tarde, preferencialmente antes das 16h, citando incidentes anteriores de BOPs em datas comemorativas, como o Natal ([00:05:26](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.ag9sc96fl6tq)).
  - **Atualizações de Métricas e Documentação de Integração**: Thiago Lobo Da Silva mencionou que não conseguiu finalizar as métricas da CAF na tarde anterior, mas que espera concluir o monitoramento e as métricas hoje para começar em outros contextos. Gustavo Akira Uekita pediu que o time validasse a documentação de um guia de integração que criaram, que é semelhante ao guia do \*Documentoscopia Manager\*, mas adaptado para documentos não estruturados ([00:09:17](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.i97r6iajwxav)).
  - **Status da Integração CAF e Remoção de HMC**: Gustavo Akira Uekita detalhou que a implementação da CAF está em \*staging\* bloqueada, aguardando respostas da CAF a perguntas enviadas pelo time, incluindo as da Erika Miwa Takahama. Eles confirmaram que os testes em \*staging\* via Wiremock já estão funcionando, validando o fluxo de escolha de provedor e \*callback\*. Eles planejam remover o HMC dos \*endpoints\* de \*callback\* da CAF porque o produto contratado não fornece um \*client secret\* ([00:10:50](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.igsxysfyuli0)).
  - **Atualizações de PRs e Diretrizes do Open Code**: Luiz Morais subiu um \*swagger\* de teste para uso em \*Open Code\* e adicionou novas anotações de \*tier\* e \*product\* nos PRs, uma mudança solicitada pela Infra ([00:12:10](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.kq5w0erhvfzb)). Luiz Morais também está aguardando o \*review\* de um PR que altera uma rota, removendo o prefixo "external" a pedido da Kaia ([00:14:04](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.oa7ukjijb8nx)).
  - **Discussão sobre Uso de LAPID em Microfrontends**: Gustavo Akira Uekita e Luiz Morais discutiram a sugestão de Renato Filipell de usar o LAP ID nos microfrontends de biometria e documentoscopia ([00:14:04](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.oa7ukjijb8nx)). Gustavo Akira Uekita explicou que seria possível fazer modificações para integrar o LAP ID, embora isso não esteja mapeado. Luiz Morais argumentou que o uso de BioID e DoID já atende à necessidade, pois esses IDs estão relacionados ao LAP ID e ao \*external ID\* ([00:15:51](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.27ob74pbsded)).
  - **Complexidade da Transição para LAP ID no Frontend**: A equipe concordou que usar o LAP ID diretamente no frontend adicionaria complexidade, exigindo regras de negócio para decidir qual biometria exibir, já que um único LAP ID pode estar associado a múltiplas biometrias (exemplo de retentativa) ([00:22:52](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.s2q6vuau5k2d)). Thiago Lobo Da Silva concordou com a análise de Luiz Morais sobre a complexidade adicional ([00:24:12](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.urhiep7dc4tu)). A equipe irá responder no \*Jira\* ou \*Slack\*, deixando claro que não há estudos sobre essa mudança no momento e que a funcionalidade atual já é possível ([00:25:18](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.mgwqunkxmct3)).
  - **Debate sobre Tipos de Documentos e Custo de Controle**: Erika Miwa Takahama perguntou se a CAF requer a especificação do tipo exato de documento (ex: conta de água, luz) ou se "comprovante de residência" é suficiente. Gustavo Akira Uekita esclareceu que a CAF trata tudo como \*attachments\* e não se importa com o tipo, mas é importante para a plataforma ([00:26:46](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.csmifa44muht)). Luiz Morais e Erika Miwa Takahama concluíram que não controlar os subtipos de documentos é preferível por questões de custo, performance de escrita e manutenção, a menos que haja uma necessidade de negócio ([00:28:56](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.f3fobydhomli)).
  - **OCR e Documentos Não Estruturados**: Gustavo Akira Uekita e Erika Miwa Takahama discutiram a possibilidade de OCR para documentos não estruturados, com Gustavo Akira Uekita expressando dúvidas, pois a documentação da CAF que ele revisou detalha OCR apenas para documentos estruturados ([00:26:46](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.csmifa44muht)) ([00:30:35](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.llzo2ccbnaef)). A sugestão de diferenciar a tela de envio para o cliente foi levantada, e a equipe concordou que é uma decisão de produto que deve ser discutida com Guilherme Malinsk ([00:29:41](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.xupd2azgcwif)).
  - **Análise de Erro no Documentoscopia**: Erika Miwa Takahama levantou uma preocupação sobre o aumento do erro "falha ao atualizar capturas de documentos". Gustavo Akira Uekita explicou que este é um problema conhecido, com um \*ticket\* aberto com o time de \*Components\*, e está relacionado ao novo SDK unificado. O erro ocorre porque o \*backend\* não consegue analisar o documento no Serasa ou o Serasa retorna um resultado inconsistente ([00:32:19](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.exdkchekbfsr)).
  - **Impacto e Mitigação de Erros de OCR e SDK**: Gustavo Akira Uekita destacou que esses erros, incluindo os de OCR, podem ter um impacto financeiro significativo, estimando-se uma perda potencial de R$ 115.800 nas últimas semanas devido a \*leads\* irrecuperáveis. A equipe tem chamados abertos com \*Components\* e o próprio Serasa para resolver as inconsistências que surgiram com as novas implementações ([00:34:11](https://docs.google.com/document/d/1PZszvP297hWe3vja4RZKWvvz_GHugagGnMIvMds3_3c/edit?ouid=108913238464406425154#heading=h.w1m0cz2zjr00)).
  - **Lembrete de Treinamento Obrigatório**: Thiago Lobo Da Silva lembrou a equipe que hoje é o último dia para realizar o treinamento de política de assédio .

### Próximas etapas sugeridas

  - \[Gustavo Akira Uekita\] Retirar HMC: Remover HMC dos endpoints Callback da CAF.
  - \[Gustavo Akira Uekita\] Responder CAF: Publicar respostas da CAF no grupo; continuar testes em staging.
  - \[Gustavo Akira Uekita\] Análise Política: Analisar viabilidade de remover política KYC do Trust; configurar WireMock.
  - \[Thiago Lobo Da Silva\] Monitor CAF: Finalizar monitor e métricas da CAF no DataDog.
  - \[O grupo\] Validar Doc: Revisar documentação do guia de integração para documentos não estruturados.
  - \[Luiz Morais\] Subir PR: Enviar Pull Request para o adicional com criação de wins.
  - \[Luiz Morais\] Revisar Mensagens: Verificar informações de Renato Filipell sobre biometria e documentoscopia.
  - \[Erika Miwa Takahama\] Discutir Tipos: Consultar Guilherme Malinsk sobre diferenciação de tipos de conta para comprovante de residência.
  - \[O grupo\] Treinamento: Concluir treinamento obrigatório sobre política de assédio.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=8KFLmF71onxnzAcn28diDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 27 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Ah, bom dia, Tiago.  
**Thiago Lobo Da Silva:** Bom dia,  
**Gustavo Akira Uekita:** Так. Ah, boa notícia.  
**Thiago Lobo Da Silva:** He.  
**Gustavo Akira Uekita:** Fluxo CF com Mok funciona. Tá tudo certinho já.  
**Thiago Lobo Da Silva:** Ó, coisa boa,  
**Gustavo Akira Uekita:** Então, tipo,  
**Thiago Lobo Da Silva:** hein?  
**Gustavo Akira Uekita:** a não ser que a CAF esteja totalmente errada na documentação dela, tá tudo bem já.  
**Thiago Lobo Da Silva:** É.  
**Gustavo Akira Uekita:** Então, tipo, eu só tô esperando as respostas da CAF, que eu mandei algumas perguntas hoje de manhã,  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** mas tá tudo tranquilo.  
**Thiago Lobo Da Silva:** Bom demais.  
**Gustavo Akira Uekita:** Eu vou ter que tirar o HMC lá do Endpo por causa que a gente tava baseando em outra parte da documentação da CAF, mas a gente tem acesso a outro produto. Então, eh mais questões de a gente eh o Spike ter sido em cima de  
**Thiago Lobo Da Silva:** Mm.  
**Gustavo Akira Uekita:** um de uma documentação que não era do produto que a gente contratou do que realmente é erro nosso.  
**Thiago Lobo Da Silva:** Uhum. Total.  
**Gustavo Akira Uekita:** Como era um spike muito antigo, eu eu achei que estava correto.  
   
 

### 00:01:48

   
**Thiago Lobo Da Silva:** É isso que eu ia falar. O Spike é faz um tempinho já, né?  
**Gustavo Akira Uekita:** Uhum. É, já faz um bom tempo. E cara, o que que você achou da reunião de ontem?  
**Thiago Lobo Da Silva:** Pô, legal. Acho que não sei se pra gente assim fez tanto sentido, mas foi interessante.  
**Gustavo Akira Uekita:** Uhum.  
**Thiago Lobo Da Silva:** Foi uma dinâmica legal. E você,  
**Gustavo Akira Uekita:** Eu achei legal. Eu gosto de saber das iniciativas de que o que que tá acontecendo. Acredit como um todo, né? Opa, bom dia, Lu.  
**Luiz Morais:** Bom dia,  
**Gustavo Akira Uekita:** Mas não,  
**Luiz Morais:** Ja.  
**Gustavo Akira Uekita:** eu também acho que não fez tanto sentido pra gente na maioria do tempo. Eh, teve alguns pontos que a gente tava lá só de ouvinte mesmo.  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** E eu também acho que podia ser um pouquinho melhor gerido na parte de tempo, como todas as iniciativas estavam com tempos iguais,  
**Thiago Lobo Da Silva:** É verdade.  
**Gustavo Akira Uekita:** as in as iniciativas com tempo com maiores, né, elas tiveram problemas, né, elas passaram e as iniciativas com tempo menor foram basicamente um, dois, acabou e vamos pro próximo.  
   
 

### 00:03:03

   
**Gustavo Akira Uekita:** Mas concordo. É uma é uma é uma reunião legal, só não sei se é não sei se é tão útil pra gente tá lá tanto tempo assim. A gente tá falando da reunião de  
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** ontem.  
**Luiz Morais:** Uhum. É, cara, no até o começo ali eu achei uma doideira assim esquisita, mas teve alguns momentos que foram bem ricos assim, aprendi bastante coisa sobre o os outros contextos, aquela coisa que às vezes sentia falta de entender a relação de trust com as outras  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** squads. Só que é aquela coisa mesmo que ali mais da metade do tempo não a gente poderia não estar lá, mas eu concordo também que é difícil conseguir organizar uma coisa assim a empresa toda e  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** fazer que tudo seja perfeito, né?  
**Gustavo Akira Uekita:** 100%. É bem  
**Luiz Morais:** Então se que escolher entre ter ou não ter,  
**Gustavo Akira Uekita:** difícil.  
**Luiz Morais:** eu falo que melhor ter.  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** Eu entendi a importância, né?  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** Mas, óbvio que dá para enxugar bastante coisa ali.  
**Gustavo Akira Uekita:** Não, total.  
   
 

### 00:04:16

   
**Gustavo Akira Uekita:** É o que a gente fala, né? O problema não é a reunião. A questão é mais a gente otimizar tempo, otimizar as coisas para que ela seja melhor, né? O Thigo até falou que, por exemplo, teve muito tempo que a gente nem precisava estar lá, né?  
**Luiz Morais:** É verdade.  
**Gustavo Akira Uekita:** Porque não era proveitoso pra gente e faz total sentido, porque tempo que eu tava só olhando pra frente. Eh, ouvindo, ouvindo, claro. Gosto de, a gente gosta de saber, né? a gente gosta de estar inteirado, mas eh tem umas umas iniciativas de insurance que a gente ouviu e não vai lembrar porque não vai nem tocar em  
**Luiz Morais:** Eh  
**Gustavo Akira Uekita:** trust. Eh, outras a gente ouviu e ficou com medo, por exemplo, a de data. De data é meio complicado a gente mudar todos os nossos esquemas para postb. Assim, uma hora a gente vai ter que fazer, vai. Será que é tão importante assim para estar em Q2? Acho que não. Alice, uma boa notícia. o os o fluxo viack da da CAF tá funcionando.  
   
 

### 00:05:26

   
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** Então, se você quiser fazer um teste via Wiremock agora tá funcionando o fluxo de todo verify AI, você mandar os documentos para Document Manager, escolher a CAF a partir disso e voltar do que o resultado tá funcionando certinho.  
**Luiz Morais:** massa.  
**Gustavo Akira Uekita:** Então eu tô só tô conversando com a CAF agora, só para saber como faz as coisas e finalizando isso, vai tá tudo  
**Luiz Morais:** Massa, massa. Ei, já entrou no outro assunto,  
**Gustavo Akira Uekita:** tranquilo.  
**Luiz Morais:** cara. Eu tenho aquele PR do adicional lá. Perendi meu cabelo hoje tá meio esquisito. Parece não é o SPR assim que tá piada. Minha barba também já tá meia rebelde.  
**Gustavo Akira Uekita:** Testo.  
**Luiz Morais:** Voltando o Lapid ele tem criação de wins.  
**Gustavo Akira Uekita:** Ah, sim.  
**Luiz Morais:** Eu lembro que a última vez que a gente criou o wins lá foi um problemão. Era melhor deixar para segunda-feira subir esse PR.  
**Gustavo Akira Uekita:** A última vez que deu erro foi por causa de um índice que a gente tava tendo problema que ele tava com eh nome errado. Eh, eu acho que não tem problema você subir não, desde que não seja tarde. Eh, tipo assim, não me subam PR hoje, pelo amor de Deus, depois das 4.  
   
 

### 00:06:53

   
**Luiz Morais:** também já é já  
**Gustavo Akira Uekita:** Já é abusar da sorte. A gente fala, a gente confia no trabalho. Confiei. Eh, eu gostaria de subir um PR sexta-feira. Eu gosto muito, mas pode  
**Luiz Morais:** Alguém que tá com uma vida muito boa,  
**Gustavo Akira Uekita:** subir.  
**Luiz Morais:** não tem problema nenhum. Aí um problema aqui, porque  
**Gustavo Akira Uekita:** Vou criar um problema. 5 hor da tarde de uma sexta-feira. Vamos trabalhar,  
**Luiz Morais:** gosto de viver perigosamente, rapaz. Não esqueça mais daquele,  
**Gustavo Akira Uekita:** trabalhar depois do horário na sexta-feira. A gente gosta.  
**Luiz Morais:** eu esqueço mais do BOP do reveon, mano.  
**Gustavo Akira Uekita:** Nossa,  
**Luiz Morais:** Foi no reveon, foi no  
**Gustavo Akira Uekita:** foi foi no Natal.  
**Luiz Morais:** Natal?  
**Gustavo Akira Uekita:** Foi no Natal. Teve um, eu lembro que a gente, era uma quarta-feira, quinta-feira de Natal, o time de Persons e o time de Price.  
**Luiz Morais:** Não foi a gente, Thagão, pessoal fal e Eduardo falou assim, vamos último do ano, né?  
   
 

### 00:07:49

   
**Luiz Morais:** Acho que foi Eduardo que falou último PR do ano.  
**Gustavo Akira Uekita:** Ah.  
**Luiz Morais:** Aí daqui a pouco manda um outro PR aí. Aí o PR abre um bop, mano.  
**Thiago Lobo Da Silva:** Meu  
**Luiz Morais:** Passa pessoal rodando nesse  
**Thiago Lobo Da Silva:** Deus.  
**Luiz Morais:** B.  
**Gustavo Akira Uekita:** Eh, e assim pra gente seria maravilhoso, porque assim, olha, gente, o último PR do ano, vamos ficar tranquilo. Pum.  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** A única coisa que eu agradeço é que não explodiu nada de  
**Luiz Morais:** Oum.  
**Gustavo Akira Uekita:** trust. Serasa tava dormindo essa época.  
**Luiz Morais:** É o o Henrique avisou que não vem.  
**Thiago Lobo Da Silva:** Ah.  
**Luiz Morais:** Acho que é só a gente, né?  
**Gustavo Akira Uekita:** É, eu acho que  
**Luiz Morais:** Vamos tocar  
**Gustavo Akira Uekita:** Ja.  
**Luiz Morais:** aqui. Hoje já tá esquerda pra direita. Esquerda pra direita. Não é esquerda pra direita. Thaagão.  
**Thiago Lobo Da Silva:** Eh, ontem eu não consegui finalizar, desculpa da reunião à tarde, não não foquei muito, mas eh extraí aqui as métricas da CAF, né?  
   
 

### 00:09:17

   
**Thiago Lobo Da Silva:** Tô colocando lá meio que um trabalhinho de um pouco mais manualzinho ali no no data doog, mas acho que hoje eu vou tentar trazer algo tanto do monitor, tanto das métricas e aí espero finalizar as duas para poder já começar um outro contexto aí, mas sem impedimento. Só ontem mesmo que não deu para terminar.  
**Gustavo Akira Uekita:** Boa. Eh, da minha parte eu tô, eh, pessoal, se vocês puderem ver a documentação que eu coloquei para validação do guia de integração,  
**Thiago Lobo Da Silva:** Mhm.  
**Gustavo Akira Uekita:** ele é o mesmo guia de integração basicamente do, né, de documentoscopia manager, só que ele só tem a diferença de ser específico para documentos não estruturados, etc. Ah, ele tá em validação. Ô, Luiz, isso, essa essa documentação.  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** Eh, eu coloquei para Doni também a parte de remover o autenticação ALF pela autenticação via token por causa que a gente tava se baseando na autenticação alf da da CF, mas a gente não contratou esse produto. A gente contratou o produto de autenticação via token. É, o tá em stag em blocket, na verdade, a os testes em staging da CAF, por causa que eu mandei algumas perguntas para eles hoje de manhã.  
   
 

### 00:10:50

   
**Gustavo Akira Uekita:** As perguntas que a Érica mandou também, eu já perguntei tudo para eles, eles estão analisando as perguntas enviadas e a partir da resposta deles eu vou colocar lá no grupo e depois eu já continuo os testes em station. Mas os testes em stagem viax já estão funcionando, ou seja, já estamos conseguindo via ter as ter toda a parte do fluxo. O fluxo em si já tá certo. O máximo que pode acontecer agora é ter algum problema de integração com a própria CAF, mas a escolha do provedor a partir do tipo de documento, o fluxo para verificar lá no polback, tá funcionando tudo certinho. E eu vou fazer a retirada do HMC, dos end points da Callback, da CAF, por causa que a gente não tem um client secret no  
**Luiz Morais:** Ah.  
**Gustavo Akira Uekita:** no produto que a gente contratou, então a gente não tem o que fazer a parte de comparação via client secret, então a gente não tem um HMC em relação a isso.  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** Então vou ter que dar uma retirada nesses part deletar tudo, tá? Eu só vou retirar do end point. Eu vou continuar com a GMEC, caso a gente precise para algum outro callback. Ele já é agnóstico, então não foi uma perda total de funcionalidade, mas a gente vai ter que retirar.  
   
 

### 00:12:10

   
**Gustavo Akira Uekita:** Eh, tanto que isso é um ponto de pais. Eh, outra coisa, eu tô eu tô fazendo uma análise de um, de uma política que a gente tem que retirar de trecho, mas aí é pós dele também. Eh, da minha parte é isso.  
**Luiz Morais:** Eh, o Gu tá aqui. Não, não sou eu. Ah, ontem eu subi esse suagente aqui de teste que eu tava usando ele aqui. Para quem usou o Open Code, colocar @ testendanir. Quando colocar, ele já vai aparecer. E aí ele também é especializado no contexto de trust, ele ajuda a economizar tokens e ele tem umas algumas diretrizes de produtividade. Ele primeiro procurar teste que tá com problema, resolver e só depois ficar rodando a suitch completa. Eh, entre outros outras diretrizes, tá? Eu também essa, deixa eu ver. Adicionar novas anotações. Isso. Essa daqui do de adicionar o tire e o producte. Subir esse enagem também. Tava dando alerta lá nos PRs. A infra pediu, a infra fez essa mudança e agora tá exigindo esses campos. Ah, ontem também eu finalizei essa daqui, tinha algumas uns detalhes lá que o Copilot tinha pedido.  
   
 

### 00:14:04

   
**Luiz Morais:** Eh, a Caia também sugeriu a uma mudança na rota lá, tirar o prefixo external. Eh, já está só aguardando o review. E peguei essa daqui, que também é para adicionar o lapid em document injection e estou nela fazer ela até a próxima dele. A minha parte é isso. Não tenho pós deles. Eu vi que Renato Filipell colocou algumas coisas lá sobre biometria e documentoscopia lá no grupo. Vou dar uma olhadinha assim que  
**Gustavo Akira Uekita:** Isso boa. Eh, em relação aos pós deles, pessoal, eu só tenho eh do acho que é alguns pontos em relação a CAF. Eu mandei as perguntas em relação à política que eu tô, que a gente tá pensando em retirar de trusth, é a política de Kyc. A gente tá repassando isso para 10. Eh, só que eu tô fazendo a parte de wirem mock, fazendo a parte de análise se realmente a gente vai conseguir repassar, senão a gente vai ter que criar um card para mandar isso pro Microsoft do Kit, pro pessoal de autoar na nova esteira. Eh, em relação ao a a parte que o Renato mandou lá, é só eles estavam perguntando se a gente podia utilizar a LAP para os nossos microfrontends também.  
   
 

### 00:15:51

   
**Gustavo Akira Uekita:** Dá, dá, mas a gente teria que fazer fazer algumas modificações dentro do nosso microfrontends. Isso não tá ainda mapeado, tá bom? Ah, a única coisa mapeada que a gente tem por enquanto é é a lapid sendo uma coisa obrigatória em três tanto em biometria qu documentoscopia.  
**Luiz Morais:** Mas ela não tá no fronte ainda, né? Então,  
**Gustavo Akira Uekita:** Exato. O que o Renato tá perguntando é pessoal,  
**Luiz Morais:** hein?  
**Gustavo Akira Uekita:** atualmente o MFE, o ID de biometria e documentoscopia espera um plataforme ID específico de cada produto, né, que é o BioID e o DoID. Eh, eles estavam perguntando se tem um estudo para isso. Não tem assim, não tem, né? A gente tem Não seria o fim do mundo, tá gente? A gente poderia dar um get por lap e depois a gente poderia pegar o primeiro.  
**Luiz Morais:** Mas é agora eu acho eu acho que pode ser desnecessário porque ele já trabalhou com doy idio ID. A gente tá colocando lap ID, já tem até o external ID na biometria e na documentoscopia. Então eles poderiam continuar trabalhando com o doid.  
   
 

### 00:17:04

   
**Luiz Morais:** E o bio ID o do ID já está relacionado com o LAP ID, com o external ID. Então já dá para usar dessa forma aí,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** a menos que tenha alguma algum alguma necessidade mais arquitetural, mas isso já existe, já é possível com esse LA ID, né? Já tá  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** relacionado.  
**Gustavo Akira Uekita:** eu também concordo. Eh, é muito mais uma questão de da BU tá falando assim, quanto mais simples para mim, melhor.  
**Luiz Morais:** Hum. É bem  
**Gustavo Akira Uekita:** Eh, e a gente como plataforma sempre pensa assim: "Ah, beleza,  
**Luiz Morais:** isso.  
**Gustavo Akira Uekita:** simplifica para eles, dificulta para nós." É sempre vai ser assim, eh, é um tradeoff, se simplifica para BU, quer dizer que alguma coisa dificultou pra gente. É, e sempre vai ser um tradeof da gente pensar, vale a pena, porque  
**Luiz Morais:** Mas não era mais fácil a gente renomear esse exal platform não renomear não, né?  
**Gustavo Akira Uekita:** renomeia não,  
**Luiz Morais:** E aí quebra,  
**Gustavo Akira Uekita:** pelo amor de Deus, a gente quebra um monte de coisa, por favor.  
**Luiz Morais:** mas na prática o que eles querem é external.  
   
 

### 00:18:06

   
**Luiz Morais:** Eles estão talvez entendendo que tem que ficar com outro nome, mas vai ser a mesma coisa com nome diferente.  
**Gustavo Akira Uekita:** a gente a gente pode pensar em algumas fórmulas, a gente pode pensar em alguns algum algumas coisas, mas eu acho que não entra para agora. Sendo bem sincero, eu acho que isso é uma melhoria futura que a gente pode pensar depois que a gente completar os passos que a gente precisa completar para nova orquestração, para Q2, aí a gente pode pensar nisso porque funciona do jeito que tá agora, não é um impeditivo. que não é um impeditivo pra forma que tá funcionando. A a esteira consegue utilizar da forma que existe já. Para mim, eu acho que seria mais uma melhoria futura para uma facilitação do que realmente ser um problema para agora, tá? Mas isso aí é uma opinião minha também. Pode ser que lá em cima o pessoal entenda diferente.  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** Pode.  
**Luiz Morais:** depende muito do como a visão deles, né?  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** Mas também não seria uma coisa complexa pra gente. A gente poderia eh adicionar esses campos lá no o MFE receber. E hoje seria só uma consulta, né?  
   
 

### 00:19:16

   
**Luiz Morais:** Ao invés de bater no B ID, fazer um get by ID, ele seria um get by lap ID.  
**Gustavo Akira Uekita:** Sim. É, não, não é o fim do mundo. Eh, mas tipo, é, é um esforço, é uns testes, querendo ou não, é uma coisa que tá em produção. Eh, além disso, a gente teria que criar um mecanismo de fallback pro back para backward compatibility,  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** porque senão a gente quebra o fluxo de benefícios.  
**Luiz Morais:** o que eu não gosto nisso tudo é ficar criando mais índices. E aí o externaled provavelmente vai ser um índice pouco utilizado, utilizado.  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** Mesmo assim ele vai ficar escrevendo ele toda vez. Então eh a é ruim para performance de escrita, né? Que criando muitos índicos. O ideal seria se eles usassem o externo ID,  
**Gustavo Akira Uekita:** É, é, é, é, é uma decisão que o Aurel fez, né? Tecnicamente é o Aurélio falou pra gente deixar explícito na da  
**Luiz Morais:** Mais  
**Gustavo Akira Uekita:** na contrato da PI. Eu concordo por partes, porque tecnicamente o externo tem vai morrer uma hora, a não ser para fluxos que estejam fora de plataforma, mas por enquanto eles não existem.  
   
 

### 00:20:31

   
**Gustavo Akira Uekita:** E eu a gente não tem nem visibilidade de fluxos fora plataforma, seria fluxos de, não sei, acquisition, será? Mas eu são fluxos muito específicos. Eh, e cada vez mais a gente vai menos usar o o external edit. Eh, o que mais vai ser utilizada é a LAP. A LAP vai ser centralizadora de todos os o todas as informações de originação. Então, tecnicamente, a gente é subordinado a LAP. A gente é uma parte de  
**Luiz Morais:** É, a gente fica como esse débito técnico aí que vai,  
**Gustavo Akira Uekita:** LP.  
**Luiz Morais:** ele vai continuar escrevendo o external na ID sem utilizar. Basicamente a gente poderia até depois ver um alguma coisa  
**Gustavo Akira Uekita:** Isso pra gente economizar.  
**Luiz Morais:** aíar.  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Ah, agora ele perguntou também se o Existe, cadê nova pergunta aqui para integrar com o MFE? Poderia ser o lapid. O lapid. Eh, tem alguma que não usa o  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** lag?  
**Gustavo Akira Uekita:** temos atualmente que é benefícios benefícios ainda não utiliza o a auto usa autoecit autofim usal.  
   
 

### 00:21:45

   
**Gustavo Akira Uekita:** Na verdade essas são as únicas duas que usam a lap, tá gente? Eu eh lembrei que benefícios e home não usam  
**Erika Miwa Takahama:** R não usa.  
**Gustavo Akira Uekita:** home. Home utiliza um externoid bem estranho que eles sempre colocam alguma coisa diferente.  
**Erika Miwa Takahama:** Erro  
**Gustavo Akira Uekita:** Não sei se eles mudaram agora para lá porque esses dias eles estão testando os games malucos. A nossa PI. Ah, tanto que a gente teve uns 900 erros de home essa semana de envio de link.  
**Erika Miwa Takahama:** de quê?  
**Luiz Morais:** Vai Eu  
**Gustavo Akira Uekita:** Envio de link.  
**Erika Miwa Takahama:** Nossa.  
**Gustavo Akira Uekita:** Eles eles fazem uma automação via make pra gente e a automação via make mandou um monte de enum que não podia e que não podia. Eles estavam falando assim na biometria via link a gente pergunta: "Ó, você quer enviar via e-mail, enviar SMS ou WhatsApp?" Ele escreveu fone. Aí eu a aí eu assim, tipo, gente, fone e eu eu eu vou ligar pra pessoa, vou fazer tr vai ligar pra pessoa assim, ó. fone, mas eu já mandei pro time de components.  
   
 

### 00:22:52

   
**Gustavo Akira Uekita:** Time de components vai ver isso. Tira um pouco deip tr time de components, mas é é faz parte da nova estrutura. Eh, mas é isso. Eh, a única coisa que eu que eu que eu fico eh pensando em questões de frontend, tá, Luiz? É a questão de que a gente teria que pegar por pela Lap. AP pode ter mais de uma biometria e a gente teria que pegar as biometria pendente porque senão se a gente pegar a primeira biometria, pode ser que pegue a biometria que esteja finalizada com o rejeitado,  
**Luiz Morais:** O láp,  
**Gustavo Akira Uekita:** etc.  
**Luiz Morais:** o láp ID, não, o ID da  
**Gustavo Akira Uekita:** e o mesmo lápis pode ter duas biometrias porque pensa assim,  
**Luiz Morais:** transação  
**Gustavo Akira Uekita:** eu posso ter um grayone e eles podem mandar de novo para uma retentativa?  
**Luiz Morais:** aí não gera, não seria um novo lap.  
**Gustavo Akira Uekita:** Não teria o mesmo láp. O lápis é para é para aquela proposta, né? Ah, eu eu mostrei uma proposta para um cliente, o cliente entra na esteira. H, o cliente entrou na esteira, se ele ele criou uma biometria, deu gray zone, pode ser que eles mandam de mandem novamente pra gente com uma nova biometria pra mesma lap, por causa que ainda é a mesma proposta, só que o cliente tá tentando uma segunda vez a biometria.  
   
 

### 00:24:12

   
**Gustavo Akira Uekita:** é um dos fluxos de retentativa que hoje existe em alto.  
**Luiz Morais:** Então, pra gente, pra pessoa entrar por link, desculpe, eh, no MFE ou no comap ID, e teria que decidir qual apresentaria, né? seria a última, se seria o porque hoje como é pelo Bid aí não tem que tomar  
**Gustavo Akira Uekita:** É, é um para  
**Luiz Morais:** essa decisão, já é direto um para um, agora vai ser um para n, então teria que ter esse critério,  
**Gustavo Akira Uekita:** um.  
**Luiz Morais:** rapaz. Eu acharia mais fácil o o ID trabalhar com doy ID e com B idem precisar relacionar os seus IDs externos a eles, porque a gente não abre todas essas questões, né?  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** Aí a gente vai ter que conhecer um pouquinho do da regra dele,  
**Gustavo Akira Uekita:** a gente a gente faz,  
**Luiz Morais:** a questão de qual biometria,  
**Gustavo Akira Uekita:** a gente acopla.  
**Luiz Morais:** é, qual biometria ele quer exibir. É uma regra dele que a gente vai ter que administrar aqui  
**Gustavo Akira Uekita:** Que você acha,  
**Luiz Morais:** dentro.  
**Gustavo Akira Uekita:** Thago?  
**Thiago Lobo Da Silva:** Acho que concordo com isso, com que o Luiz  
**Gustavo Akira Uekita:** Beleza.  
   
 

### 00:25:18

   
**Thiago Lobo Da Silva:** falou?  
**Gustavo Akira Uekita:** Então é o seguinte, a gente pode discutir com o pessoal lá lá no lá no Atlético. Eh, eu acho que até o Eduardo marcou nós pra gente responder.  
**Luiz Morais:** Eh Да.  
**Thiago Lobo Da Silva:** Aham.  
**Gustavo Akira Uekita:** Aí eu a gente vai lá respondendo, colocando nossos pontos. Ah, a única questão eh que realmente o externoide dificulta um pouco pra gente, a gente teria que eh manusear do nosso lado se tem mais de uma mais de um bioid para aquela lá, se tem mais de um do ID para aquela lá, adicionaria complexidade no nosso microfrontend. é mais uma regra de negócio tecnicamente. Eh, mas assim, a gente pode pensar, eh, mas resumido, não temos estudo sobre isso no momento. A gente só tá adicionando a Lap um campo dentro de biometria e documentoscopia. Eu tô pegando a mania de falar documentoscopia, documento inest.  
**Erika Miwa Takahama:** A gente não pode falar de documentoscopia.  
**Gustavo Akira Uekita:** Eh, documentoscopia em si é só a análise.  
**Erika Miwa Takahama:** Ah,  
**Gustavo Akira Uekita:** Document injection seria a parte de parte do microfrontend.  
**Erika Miwa Takahama:** tá.  
   
 

### 00:26:46

   
**Gustavo Akira Uekita:** Só que todo mundo fala tanto documentoscopia que eu  
**Erika Miwa Takahama:** Eu já chamo o todo documentoscopia ou  
**Gustavo Akira Uekita:** acostumei.  
**Erika Miwa Takahama:** CR.  
**Gustavo Akira Uekita:** Ai o CR, eu eu mandei uma pergunta para CAF perguntando, então tem OCR de documentos não estruturados?  
**Erika Miwa Takahama:** Não tem.  
**Gustavo Akira Uekita:** Provavelmente não tem, mas eles ainda tão de me  
**Erika Miwa Takahama:** Tem, eu tenho certeza.  
**Gustavo Akira Uekita:** responder.  
**Erika Miwa Takahama:** Acabaram de lançar eh o CR, né? Acho que ele não vai tá preparado.  
**Gustavo Akira Uekita:** Eu também acho que  
**Erika Miwa Takahama:** É.  
**Gustavo Akira Uekita:** não.  
**Erika Miwa Takahama:** Posso até fazer uma pergunta sobre a a CAF certa, sei lá. Eh,  
**Gustavo Akira Uekita:** Pode.  
**Erika Miwa Takahama:** quando a gente tá fazendo a ingestão da da do documento, ele a gente tem que falar exatamente se é tipo comprovante eh do comprovante de residência é conta de água, luz, coisa ou só falar que a comprovante de residência serve,  
**Gustavo Akira Uekita:** Eh, para CAF em si não faz diferença.  
**Erika Miwa Takahama:** tá?  
**Gustavo Akira Uekita:** Eles eles tratam tudo como attachments.  
   
 

### 00:27:54

   
**Erika Miwa Takahama:** Ah,  
**Gustavo Akira Uekita:** Então,  
**Erika Miwa Takahama:** tá.  
**Gustavo Akira Uekita:** e então tipo, eles não ligam se é para eles não é importante se é comprovante de renda, residência,  
**Erika Miwa Takahama:** Угуm.  
**Gustavo Akira Uekita:** tanto faz. Eh, pode ser até e eh tem um exemplo que eles mandaram de conta de luz da Copel eh que é a companhia do Paraná, se eu não me engano. Eh, eu não sei se vou mandar da Sanepar daqui a pouquinho, já que eles gostam tanto parado. Mas assim, eh, eles não ligam tanto na ingestão quanto na parte de envio para análise. Só que pra gente é importante.  
**Erika Miwa Takahama:** Saber se é qual é a  
**Gustavo Akira Uekita:** Pra gente,  
**Erika Miwa Takahama:** conta?  
**Gustavo Akira Uekita:** pra gente é importante por causa que são tipos diferentes de documento lá em document.  
**Erika Miwa Takahama:** Terror. Tá.  
**Gustavo Akira Uekita:** Mas se você quiser também podemos colocar tudo em declaração residência e eh proof of residence.  
**Erika Miwa Takahama:** É  
**Gustavo Akira Uekita:** A gente pode colocar tudo como mesmo tipo.  
**Erika Miwa Takahama:** isum.  
**Gustavo Akira Uekita:** Agora é mais uma decisão de produto, tá?  
   
 

### 00:28:56

   
**Luiz Morais:** É mais uma necessidade de negócio,  
**Gustavo Akira Uekita:** Técnico.  
**Erika Miwa Takahama:** Tá.  
**Luiz Morais:** né? se isso é relevante para um negócio ou não.  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** Se não for relevante, é melhor a gente não  
**Gustavo Akira Uekita:** Exato.  
**Erika Miwa Takahama:** Hum.  
**Luiz Morais:** controlar  
**Gustavo Akira Uekita:** E esse é  
**Erika Miwa Takahama:** Mas é, mas é melhor a gente não controlar porque é mais complexo.  
**Gustavo Akira Uekita:** produto  
**Erika Miwa Takahama:** É isso ou porque?  
**Luiz Morais:** pelo custo, pelo custo.  
**Erika Miwa Takahama:** Ah, tá.  
**Luiz Morais:** Eh, se não há necessidade, eh, seria um gasto a mais movimento,  
**Erika Miwa Takahama:** Uhum.  
**Gustavo Akira Uekita:** de processamento de qualquer  
**Luiz Morais:** manutenção, processamento,  
**Erika Miwa Takahama:** Tá,  
**Gustavo Akira Uekita:** jeito.  
**Luiz Morais:** AWS e tudo isso. Então, não precisando, é melhor a gente não controlar.  
**Erika Miwa Takahama:** tá.  
**Luiz Morais:** Agora tô lembra se o a a certa a certa CAF quando retorna à análise, ela manda algum metadados que a gente possa identificar ou a gente teria que ficar perguntando ao cliente o que ele vai enviar?  
**Gustavo Akira Uekita:** Eh, perguntando pro cliente o que ele quer  
**Luiz Morais:** Aí então é mais telas,  
   
 

### 00:29:41

   
**Gustavo Akira Uekita:** enviar.  
**Luiz Morais:** tá vendo? mais telas, é  
**Erika Miwa Takahama:** É, é que é,  
**Luiz Morais:** Mais  
**Erika Miwa Takahama:** é que a nossa ideia é tipo já no começo falar pro usuário: "Você vai enviar agora comprovidência". Aí você escolhe como que você quer enviar, tirando foto ou anexando. Só que eu fiquei em dúvida porque eh não sei, não tinha certeza se a gente tinha que falar pra pessoa, né, pro usuário falar tipo o que que você quer enviar? Conta de luz, conta de água ou conta de internet,  
**Gustavo Akira Uekita:** Não tem nenhum impedimento técnico,  
**Erika Miwa Takahama:** tá?  
**Gustavo Akira Uekita:** tá? Impedimento técnico não tem.  
**Erika Miwa Takahama:** É,  
**Gustavo Akira Uekita:** Ah,  
**Erika Miwa Takahama:** é porque aí seria uma outra tela mais ou tipo,  
**Luiz Morais:** Talvez o Guilherme que seria bom eh conversar sobre isso,  
**Gustavo Akira Uekita:** exato.  
**Erika Miwa Takahama:** vou perguntar para  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** com Malinsk, que se eh produto ver uma grande questão para  
**Erika Miwa Takahama:** ele.  
**Gustavo Akira Uekita:** diferenciar por tipo de conta, aí vamos ter que fazer uma tela,  
**Luiz Morais:** Yeah.  
**Gustavo Akira Uekita:** vamos ter que mandar para docum de uma forma  
   
 

### 00:30:35

   
**Erika Miwa Takahama:** Sim. E se eh se a gente implementar o CR no futuro,  
**Gustavo Akira Uekita:** diferente,  
**Erika Miwa Takahama:** isso também muda? Tipo, eh, é importante a gente ter qual que é o documento para fazer o CR?  
**Gustavo Akira Uekita:** não pela CAF, mas eh que eu vi eles Não tem nada em relação do OCR de documentos não estruturados, então eu acho que nem tem.  
**Erika Miwa Takahama:** que alguém perguntou pra gente, acho que foi ontem no PR Claring, não foi que alguém perguntou e o Henrique falou que  
**Gustavo Akira Uekita:** Uhum. Eh, eu falei, eu não e quando o Henrique falou,  
**Erika Miwa Takahama:** tinha.  
**Gustavo Akira Uekita:** eu falei, eu não estou me comprometendo com nada. Eu não falei nada. Eh, eh,  
**Erika Miwa Takahama:** Ai caramba.  
**Gustavo Akira Uekita:** porque eu li, eu, eu li a documentação da CAP umas quatro vezes hoje, procurando isso. Eu falei assim: "Cadê?" Aí eu vi lá o CR, documentos estruturados, RG, CPF, CRLV. Aí eu, tá, mas e se eu mandar um comprovante de residência? O que que acontece?  
   
 

### 00:31:34

   
**Erika Miwa Takahama:** É, imagina o lerite. Nossa,  
**Gustavo Akira Uekita:** Nossa,  
**Erika Miwa Takahama:** tato bancário. Meu Deus, vai  
**Gustavo Akira Uekita:** não, extrato bancário é Nossa Senhora.  
**Erika Miwa Takahama:** ficar  
**Luiz Morais:** Cada um desse tipo, se a gente for controlar, é um índice lá que vai escrever, que vai custar mais, que vai. Então,  
**Erika Miwa Takahama:** aqui.  
**Luiz Morais:** assim, tecnicamente faz sentido não ter se não for precisar, porque a performance é melhor,  
**Gustavo Akira Uekita:** controle.  
**Luiz Morais:** o custo é menor, tudo é menor, né? Agora, se o produto achar realmente importante isso daí, eu acredito que não, né? Mas é bom o Guilherme confirmar.  
**Erika Miwa Takahama:** Pera aí,  
**Gustavo Akira Uekita:** Eu acho que só se tiver uma barreira legal.  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** Eu também  
**Luiz Morais:** mas eu acho que não.  
**Erika Miwa Takahama:** é,  
**Gustavo Akira Uekita:** não.  
**Erika Miwa Takahama:** não sei também, mas eu concordo uma com ele aqui.  
**Gustavo Akira Uekita:** Uhum.  
**Erika Miwa Takahama:** Posso só fazer uma última pergunta? Eh, não é sobre esse assunto. Eh, no Dcumentoscopia,  
   
 

### 00:32:19

   
**Gustavo Akira Uekita:** Pode.  
**Erika Miwa Takahama:** a gente tem uma mensagem de erro que eu vi que cresceu essa essa última semana e eu não sei o que que ela significa, que é esse falha ou atualizar capturas de documentos.  
**Gustavo Akira Uekita:** Esse cara aí é um é um pop não é um ticket aberto com components. Que o que que acontece, pessoal? A gente tem a questão do da do novo SDK,  
**Erika Miwa Takahama:** Угуm.  
**Gustavo Akira Uekita:** certo? Novo SDK de documentoscopia. Ele faz a análise de lado e de de tipo de documento no back end. E isso que aumentou os erros do desse tipo de fase autualizar captura de documento. Por quê? A gente manda pro back end. O back end não consegue analisar lá na CERASA.  
**Erika Miwa Takahama:** M.  
**Gustavo Akira Uekita:** Será devolve alguma coisa irregular pra gente? A gente retorna um erro para pro cliente que é esse erro aí e o cliente  
**Luiz Morais:** Что?  
**Erika Miwa Takahama:** Mas calma, é,  
**Gustavo Akira Uekita:** reto.  
**Erika Miwa Takahama:** é a o novo SDK, atualização do SDK, porque a gente eh foi o components, né, que acabou atualizando.  
   
 

### 00:33:27

   
**Erika Miwa Takahama:** Foi isso? Ah, tá.  
**Gustavo Akira Uekita:** Isso relaxa.  
**Erika Miwa Takahama:** Pensei que era outra coisa. Tá, tá,  
**Gustavo Akira Uekita:** É, é o novo STAS, que é aquele lá unificado que entrou,  
**Erika Miwa Takahama:** tá,  
**Gustavo Akira Uekita:** eu não lembro mais que dia entrou, mas entrou essas semanas por aí.  
**Erika Miwa Takahama:** entendi. Tá, então é o retorno do back end,  
**Gustavo Akira Uekita:** Isso.  
**Erika Miwa Takahama:** tá?  
**Gustavo Akira Uekita:** O retorno do backend do Serasa tá no retorna uma coisa  
**Erika Miwa Takahama:** Pelo amor de Deus. Tá, entendi.  
**Gustavo Akira Uekita:** irregular.  
**Erika Miwa Takahama:** É só porque eu apresento essas alguma dessas métricas pro time de design e hoje é onde quando eu apresento. E aí eu fiquei:  
**Gustavo Akira Uekita:** Hum.  
**Erika Miwa Takahama:** "Meu Deus, que que é isso?  
**Gustavo Akira Uekita:** Normal. É que o que que acontece? como são coisas novas do Serasa. São coisas que não tão em produção há tanto tempo, né? teve que fazer um monte de beta para entrar numa numa forma que a gente eh realmente considerasse produção.  
   
 

### 00:34:11

   
**Erika Miwa Takahama:** Угу.  
**Gustavo Akira Uekita:** Esses erros realmente vão acontecer, pode ser que tenha tenha mais inconsistências por enquanto. Eh, mas não se preocupa, a gente já tá com chamados bastante chamados abertos, na verdade, eh, tanto com componentes quanto próprio Ser. A gente tá com f até de OCR, tá, pessoal? Eh, eh, tipo,  
**Erika Miwa Takahama:** F.  
**Gustavo Akira Uekita:** eu tava calculando os impactos de OCR, nas últimas duas, três semanas, a gente a gente perdeu um potencial de R$ 115.800, mais ou menos, por baixo, né?  
**Erika Miwa Takahama:** Nem.  
**Gustavo Akira Uekita:** Por causa que eu peguei a o ticket médio de benefícios e multipliquei pelo número de perdidos. Aí é um erro que paralisa o o leite, porque é um erro irrecuperável, infelizmente. Tanto que eu tava pensando como como a gente poderia recuperar esse lead, mas é bem dificinho por causa que o lead uma hora, o lead mesmo que ele for retentar documento copia, ele meio que enche o saco, né?  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** O Lid fez, L fez tudo certinho, capturou o documento, que já é um processo bem difícil. Aí ele vai para aí vai paraa análise.  
**Erika Miwa Takahama:** Eh,  
**Gustavo Akira Uekita:** Análise fala  
**Erika Miwa Takahama:** mas então esse,  
**Gustavo Akira Uekita:** e  
**Erika Miwa Takahama:** tanto esse da UCR quanto esse daqui, eh, ele, o usuário fez a captura, tudo, enviou pra gente, só que a gente na análise deu erro e não conseguiu retornar.  
**Gustavo Akira Uekita:** isso quando a gente mandou pro Seraza,  
**Erika Miwa Takahama:** Entendi.  
**Gustavo Akira Uekita:** pro Seraza analisar, ele o Serasa não se tornou algum tipo de erro ou um resultado inconsistente,  
**Erika Miwa Takahama:** Tá beleza, fechou.  
**Gustavo Akira Uekita:** tá bom?  
   
 

### A transcrição foi encerrada após 00:36:33

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr