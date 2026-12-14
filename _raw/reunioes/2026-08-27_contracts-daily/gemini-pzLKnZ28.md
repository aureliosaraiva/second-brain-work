# **ð Observações**  

 ago. 27, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MjdUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?usp=drive_web&tab=t.phy60kkmfh96) 

  
  

### **Resumo**

Discussões técnicas sobre validação de APIs, otimização de fluxos de originação e conformidade de novas tarifas.  
  
**Validação de APIs e infraestrutura**  
As APIs de Contracts e o fluxo de autoact aguardam testes finais para validação completa. A correção na originação de consignado foi implementada via nova orquestração de widgets para melhorar a conversão.  
  
**Implementação de tarifas e fluxos**  
A nova tarifa de reavaliação será tratada diretamente no template ou via lógica do pricing para diferenciar first loan e topup. O desenvolvimento incluirá sessões de pair programming.  
  
**Auditoria de contratos e integrações**  
Discutiu-se o controle interno para contratos distratados, incluindo necessidade futura de auditoria. A integração com a Serasa enfrenta desafios devido à instabilidade técnica no software development kit.

  
  

### **Decisões**

## **Alinhada**

  - **Consolidação de limpeza de recursos AWS** A estratégia definida para a exclusão de recursos AWS obsoletos (SQS e listeners) será consolidar os itens em um único chamado técnico ("catadão"), evitando deleções individuais fragmentadas.
  - **Tratamento da nova taxa de reavaliação** A responsabilidade pela lógica da nova taxa de reavaliação ficará com o time de Pricing, que enviará o valor preenchido ou zerado, sem necessidade de implementação de lógica adicional no time de Contracts.

  

## **Arquivada**

  - **Postergação de auditoria em cancelamentos** A implementação de auditoria e registro de motivos no endpoint de cancelamento de contratos foi postergada, mantendo-se o fluxo atual, por não apresentar impacto ou necessidade crítica na entrega atual.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=4Ms_2wV-daHFrqctUKuADxISOBEBMgUIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=4Ms_2wV-daHFrqctUKuADxISOBEBMgUIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Renato Filippelli\] Validar APIs: Validar o fluxo ponta a ponta das novas APIs de contratos e fluxo de autoexecução após o Google concluir o teste end-to-end.
  - \[Renata Dias Batista\] Explicar assinatura: Apresentar a tela com as opções de assinatura para discussão e melhoria do processo.
  - \[Natan Rodrigues De Oliveira\] Validar documentos: Passar contratos de alto e consignado para validar as alterações de ordenação de documentos e enviar o PR.
  - \[Natan Rodrigues De Oliveira\] Orquestrar widgets: Implementar a nova estrutura de orquestração de widgets, subir em produção com 10% do tráfego e monitorar as conversões.
  - \[Natan Rodrigues De Oliveira\] Remover listeners: Remover os listeners e fazer o descomissionamento (sunset) dos recursos SQS na próxima terça-feira.
  - \[The group\] Abrir chamado: Compilar todos os recursos que precisam ser deletados em um único chamado para a equipe de tecnologia.
  - \[Maicon Barbosa Fiuza\] Validar fila: Finalizar a validação do fluxo de contrato cedido para a migração das filas e enviar para review.
  - \[Cláudio\] Migrar SNS: Codificar a migração do SNS.
  - \[Maicon Barbosa Fiuza\] Cobrar suporte: Solicitar novamente uma resposta no chamado sobre o período de transição das duas aplicações em operação.
  - \[Guilherme Malinski\] Submeter PR: Submeter a solicitação de pull request referente ao mapeamento dos campos TAG e taxa de cadastro.
  - \[Renato Filippelli, Guilherme Malinski, O grupo\] Revisar PR: Realizar a revisão da solicitação de pull request em conjunto.
  - \[Natan Rodrigues De Oliveira\] Atualizar Releases: Publicar no canal de releases as alterações realizadas na ordem dos documentos.
  - \[Natan Rodrigues De Oliveira\] Notificar Gabi: Comunicar Gabi sobre a implementação da mudança na ordem dos documentos após o anúncio no canal.
  - \[Guilherme Malinski\] Mapear distrato: Mapear o processo de discovery para o distrato em conjunto com Renan.
  - \[Guilherme Malinski\] Verificar integração: Consultar a equipe sobre o status da integração da Cerda e notificar Ronaldo através do canal.
  - \[Ronaldo Dias\] Incluir colaborador: Adicionar Guilherme Malinski na reunião com o fornecedor Serasa para discutir os planos técnicos e SDK.

  
  

### **Detalhes**

  - **Validação de APIs de Contracts e Fluxo de Autoact**: Renato Filippelli informou que validou em \*stage\* parte das novas APIs de \*Contracts\* e do fluxo de \*autoact\*, aguardando o Google concluir o teste ponta a ponta para realizar a validação completa, conforme mencionado por Renato Filippelli. Renata Dias Batista confirmou que o item sob responsabilidade de Renata Dias Batista também seguirá para validação após a conclusão do último teste ([00:14:27](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.w187bij3209q)).
  - **Ajustes de Assinatura e Fluxo de Comunicação**: Renata Dias Batista explicou que detalhará melhor o item de assinatura por meio de um desenho e de um post rápido para a equipe entender as opções disponíveis em relação à comunicação, segundo Renata Dias Batista. Maicon Barbosa Fiuza orientou a mover este item para a coluna \*doing\*, de acordo com Maicon Barbosa Fiuza ([00:15:37](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.nv5pg0zdc0up)).
  - **Remoção de Envio Duplicado de Ativo**: Natan Rodrigues De Oliveira relatou que subiu uma evolução para remover o envio duplicado do ativo, visto que a Beu passou a escutar esse evento diretamente para realizar o \*onboarding\*, conforme detalhado por Natan Rodrigues De Oliveira ([00:15:37](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.nv5pg0zdc0up)). Natan Rodrigues De Oliveira pediu para mover o item para \*done\*, o que foi aprovado por Maicon Barbosa Fiuza ([00:16:58](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.6jv7gqjehzdj)).
  - **Ordenação de Documentos em Stage**: Natan Rodrigues De Oliveira informou que a tarefa aberta por Ronaldo Dias sobre a ordenação de documentos está em validação em \*stage\*, com Renato Filippelli reiterando a questão da nomenclatura discutida anteriormente, segundo Natan Rodrigues De Oliveira. Natan Rodrigues De Oliveira planeja passar contratos de \*auto\* e consignado para validar e enviar o \*pull request\* ([00:16:58](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.6jv7gqjehzdj)).
  - **Queda na Conversão de Originação de Consignado**: Natan Rodrigues De Oliveira explicou a causa raiz da queda na conversão de originação, atribuída a dois fatores: problemas no SGM devido à exaustão de PS gerando erros 500 e 503 (a ser tratado pelo time de componentes) e a orquestração de \*widgets\* que antes dependia de regras internas na rota raiz, segundo Natan Rodrigues De Oliveira ([00:17:58](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.ynr152ybrufo)). Natan Rodrigues De Oliveira implementou a regra para que a BU faça essa orquestração e direcione o cliente corretamente, planejando liberar 10% em produção e depois 100% após monitoramento no QuickSight, conforme relatado por Natan Rodrigues De Oliveira ([00:19:01](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.n596io9e2ixu)).
  - **Migração de Filas e Gestão de Recursos AWS**: Natan Rodrigues De Oliveira comentou sobre a tarefa de migração em \*stage validation\*, pretendendo aguardar a virada do mês para verificar as métricas enviadas aos fundos e os cadoocs do Banco Central, conforme indicado por Natan Rodrigues De Oliveira ([00:19:01](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.n596io9e2ixu)). Na próxima terça-feira, Natan Rodrigues De Oliveira planeja subir um PR removendo os \*listeners\* e realizar o \*sunset\* dos recursos SQS na AWS, com Ronaldo Dias explicando a estratégia de \*sunset\* gradual de comunicações ([00:20:06](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.dkw2oesm0twn)). Renato Filippelli sugeriu agrupar a exclusão de recursos em um "catadão" para abrir um único chamado para o time de \*teps\*, o que foi aceito por Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza ([00:20:45](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.3mzwfxjxl0yz)).
  - **Atualizações nas Filas Active e Finish**: Maicon Barbosa Fiuza relatou que concluiu os testes da fila \*Active\* em \*stage\* e documentou nos PRs do banquinho e de \*contracts\*, enquanto finaliza a validação da fila \*Finish\* (testando casos de contratos cedidos ou cancelados) para depois enviar para \*review\*, segundo Maicon Barbosa Fiuza. Maicon Barbosa Fiuza também mencionou que Cláudio codará a migração do SNS e que abriu um chamado com dúvidas sobre o período de transição das aplicações, aguardando resposta, conforme relatado por Maicon Barbosa Fiuza ([00:21:42](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.lw5icjrru33c)).
  - **Inclusão da Tarifa de Reavaliação em Crédito**: Guilherme Malinski levantou uma dúvida sobre os ajustes nas minutas de \*auto\* e \*first loan\* para incluir a nova "tarifa de reavaliação" (\*tag\*) em comparação com a tradicional "tarifa de cadastro" (\*TC\*), conforme explicado por Guilherme Malinski ([00:24:05](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.1rd7sxtbr7c2)). Guilherme Malinski questionou se o time de \*contracts\* precisa implementar lógica para diferenciar \*topup\* e \*first loan\* ou se o time de \*pricing\* enviará os dados corretos, sendo esclarecido por Natan Rodrigues De Oliveira e Ronaldo Dias que os campos são separados e o tratamento pode ser feito diretamente no template ou com valores zerados pelo \*pricing\*, segundo Natan Rodrigues De Oliveira, Ronaldo Dias e Guilherme Malinski ([00:25:22](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.ai4xf2egu24o)).
  - **Mapeamento de Variáveis e Sessão de Pair Programming**: Guilherme Malinski discutiu com Ronaldo Dias sobre como mapear o novo campo de \*tag\* vindo de \*pricing\*, confirmando que o template define o nome da variável e \*contracts\* referencia o campo em \*pricing\*, conforme apontado por Guilherme Malinski, Natan Rodrigues De Oliveira e Ronaldo Dias ([00:28:13](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.df03nkmm3gyy)). Renato Filippelli propôs realizar uma sessão de \*pair programming\* envolvendo Renato Filippelli, Guilherme Malinski e Cloud para a implementação do PR, conforme sugerido por Renato Filippelli ([00:29:05](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.ng7jjeiute4f)).
  - **Contexto Legal e Financeiro da Tarifa de Cadastro versus Tarifa de Reavaliação**: Ronaldo Dias detalhou o contexto de negócios e histórico da Tarifa de Cadastro (\*TC\*), explicando que por lei não pode ser cobrada em \*topup\*, mas ajuda a cobrir custos de curto prazo e reduzir o tempo para o contrato tornar-se rentável, segundo Ronaldo Dias ([00:29:45](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.cbqrafsg1ov2)). Ronaldo Dias explicou que a nova tarifa de reavaliação (\*tag\*) cobre custos operacionais como a vistoria veicular feita pela \*Carbig Data\*, exigindo evidenciação explícita em código para fins de auditoria, conforme relatado por Ronaldo Dias ([00:31:38](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.d40295a7jp9c)).
  - **Abrangência da Mudança na Ordenação de Documentos**: Ronaldo Dias perguntou se a alteração na ordem dos documentos reflete apenas na nova esteira ou também na antiga, sendo esclarecido por Natan Rodrigues De Oliveira que a mudança se aplica a todos, conforme indicado por Natan Rodrigues De Oliveira. Ronaldo Dias combinou de avisar Gabi através de \*releases\*, com o aval de Natan Rodrigues De Oliveira ([00:32:47](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.vp68qvwtze7x)).
  - **Controle Interno para Contratos Distratados**: Guilherme Malinski levantou a questão de como tratar envelopes assinados de contratos que sofreram distrato (não seguiram para desembolso), segundo Guilherme Malinski ([00:33:43](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.jlp7dhi9rjep)). Natan Rodrigues De Oliveira e Guilherme Malinski discutiram a necessidade de manter rastreabilidade e controle interno no banco de dados para contratos cancelados após a assinatura, com Natan Rodrigues De Oliveira sugerindo adicionar auditoria e motivos no endpoint de cancelamento em evoluções futuras, conforme apontado por Natan Rodrigues De Oliveira e Guilherme Malinski ([00:34:38](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.irzeohcu2v7n)). Renato Filippelli questionou a necessidade de cancelar um contrato já assinado, sendo esclarecido por Guilherme Malinski que se trata de controle interno de fluxo, segundo Renato Filippelli e Guilherme Malinski ([00:36:44](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.shmkhi3nyl67)).
  - **Status da Integração com Serasa e Funcionalidades Pendentes**: Ronaldo Dias questionou sobre o andamento e volumetria da integração com a Serasa, conforme relatado por Ronaldo Dias ([00:38:29](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.vxds7j3h3ygj)) ([00:40:34](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.h1ykxgg2qc9l)). Guilherme Malinski explicou que a experiência visual foi implementada, mas existem bloqueios pendentes, como a política de documentoscopia que ainda não foi priorizada pelo time de fraude e a necessidade de ajustar o roteamento automático (\*fallback\*) por domínio quando a Serasa estiver indisponível, segundo Guilherme Malinski ([00:38:29](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.vxds7j3h3ygj)) ([00:41:30](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.7xb40uyfgd3f)).
  - **Gestão de Versões e Atualizações do SDK da Serasa**: Ronaldo Dias relatou um alinhamento crítico feito por Vitinho com a Serasa devido a problemas em atualizações forçadas (\*force update\*) sem retrocompatibilidade no SDK, que quebravam fluxos anteriores sem aviso prévio, segundo Ronaldo Dias ([00:42:37](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.ivbd7xjphv84)). Guilherme Malinski e Ronaldo Dias concordaram sobre a importância de acompanhar essas atualizações de perto e cobrar melhorias contratuais e técnicas da Serasa, visto que a conversão em documentos de identidade historicamente apresenta gargalos em comparação com renda e residência, conforme apontado por Guilherme Malinski e Ronaldo Dias ([00:43:41](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.h7qnb72x8zml)) ([00:45:18](https://docs.google.com/document/d/1Uw_D8a4kR-gyejbnyxjOTC-W3RiFEh6jfgnpzLKnZ28/edit?ouid=108913238464406425154#heading=h.v5mkaytxdxg1)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=4Ms_2wV-daHFrqctUKuADxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 27, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:06**

  

**Maicon Barbosa Fiuza:** E aí, mano? Buenos dias.

**Natan Rodrigues De Oliveira:** Alô, e aí? Bom dia. Bom dia. Tá bem, mano?

**Maicon Barbosa Fiuza:** Ah, tô bem, mano. E

**Natan Rodrigues De Oliveira:** Pô, tranquilo.

**Maicon Barbosa Fiuza:** você?

**Natan Rodrigues De Oliveira:** Só eu vi que meu time ali tá com tá com uma crise braba. São Paulo Futebol Clube, o maior,

**Maicon Barbosa Fiuza:** Ah,

**Natan Rodrigues De Oliveira:** pô. Tá triste,

**Maicon Barbosa Fiuza:** não está,

**Natan Rodrigues De Oliveira:** tá triste.

**Maicon Barbosa Fiuza:** né? Que dia que

**Natan Rodrigues De Oliveira:** Ah, pera aí, Maicon. Pera aí, pô.

**Maicon Barbosa Fiuza:** né?

**Natan Rodrigues De Oliveira:** Relaxa, fique na tua.

**Guilherme Malinski:** E aí,

**Natan Rodrigues De Oliveira:** E aí?

**Guilherme Malinski:** galera?

**Maicon Barbosa Fiuza:** E aí,

**Ronaldo Dias:** Bom

**Maicon Barbosa Fiuza:** gente? Bom dia.

**Natan Rodrigues De Oliveira:** Bom dia.

**Erika Miwa Takahama:** E aí,

**Natan Rodrigues De Oliveira:** Bom

  
  

### **00:00:38**

  

**Maicon Barbosa Fiuza:** Bom

**Ronaldo Dias:** dia.

**Guilherme Malinski:** Mano,

**Maicon Barbosa Fiuza:** dia.

**Erika Miwa Takahama:** para que time vocês torcem?

**Guilherme Malinski:** você São

**Natan Rodrigues De Oliveira:** dia.

**Erika Miwa Takahama:** Agora que eu descobri que eu Ah,

**Guilherme Malinski:** Paulo,

**Erika Miwa Takahama:** também é só.

**Maicon Barbosa Fiuza:** Sou

**Ronaldo Dias:** Eu sou

**Erika Miwa Takahama:** Muito bom,

**Maicon Barbosa Fiuza:** Corinthians.

**Ronaldo Dias:** Corinthians.

**Guilherme Malinski:** quem aqui é são paulino também,

**Erika Miwa Takahama:** muito bom. Yeah.

**Natan Rodrigues De Oliveira:** Eu

**Guilherme Malinski:** mano? Eu sou,

**Natan Rodrigues De Oliveira:** eu

**Guilherme Malinski:** mas não sou, viu, mano? Acho que eu não, acho que eu não vejo um jogo, eu tenho uns 10 anos já, eu acho,

**Natan Rodrigues De Oliveira:** não. Por enquanto é,

**Guilherme Malinski:** do São Paulo

**Ronaldo Dias:** Não,

**Maicon Barbosa Fiuza:** Ло.

**Ronaldo Dias:** aí é que se a gente é brasileiro,

**Natan Rodrigues De Oliveira:** por enquanto só é no abstrata,

**Guilherme Malinski:** só na É,

**Ronaldo Dias:** a gente tem que escolher um time,

**Natan Rodrigues De Oliveira:** né?

**Ronaldo Dias:** né? Mas torcer ali aquela coisa por ter camisa aí no

  
  

### **00:01:04**

  

**Natan Rodrigues De Oliveira:** É.

**Guilherme Malinski:** então torcer eu não torço não, cara. Mano,

**Ronaldo Dias:** estádio.

**Guilherme Malinski:** até tem uma camiseta aqui, cara. Mas não uso não, também fica só aqui no guarda-roupa,

**Natan Rodrigues De Oliveira:** Creo

**Guilherme Malinski:** cara.

**Ronaldo Dias:** Ah,

**Guilherme Malinski:** Nunca foi de assistir muito não,

**Ronaldo Dias:** eu eu não tenho não.

**Guilherme Malinski:** ó.

**Ronaldo Dias:** Eu morro de medo de arrumar confusão na rua. Vai que eu resolvo sair com a camiseta dessa.

**Guilherme Malinski:** Nunca foi de assistir não.

**Ronaldo Dias:** Tem gente doida na rua aí, cara.

**Guilherme Malinski:** Você são paulino também,

**Ronaldo Dias:** Eu tô fugindo.

**Guilherme Malinski:** Ronaldo?

**Ronaldo Dias:** Corinthiano, né? Nasc na ZL,

**Guilherme Malinski:** Ah, tá.

**Ronaldo Dias:** né?

**Guilherme Malinski:** Você é

**Ronaldo Dias:** Tá no DNA, né? Tem que

**Guilherme Malinski:** louco.

**Ronaldo Dias:** ser

**Erika Miwa Takahama:** Eu falo isso também, não que eu nasce na Zéli, mas eh como eu já morei na Zé há muito tempo, eu falei tem que apoiar, né? Então eu falo que eu sou corintiana, mas nem torço também.

**Ronaldo Dias:** naturalizou, né?

  
  

### **00:01:39**

  

**Erika Miwa Takahama:** Exato.

**Guilherme Malinski:** E o Renato, que time você torce aí,

**Ronaldo Dias:** Mas gente,

**Guilherme Malinski:** Renato?

**Renato Filippelli:** São

**Guilherme Malinski:** Aí,

**Ronaldo Dias:** caraca,

**Guilherme Malinski:** São Paulina também.

**Ronaldo Dias:** ó.

**Renato Filippelli:** Paulo.

**Ronaldo Dias:** Densidade de corintiano e são paulino, aqui é alto, não? Parecia um

**Guilherme Malinski:** Ô, ô, já dá uma briga legal aqui.

**Ronaldo Dias:** palmeirense

**Guilherme Malinski:** Tá três contra três aqui, não tá? p\*\*\*\*,

**Renato Filippelli:** São Paulo perde certeza.

**Natan Rodrigues De Oliveira:** É,

**Guilherme Malinski:** perdi mesmo, cara.

**Ronaldo Dias:** e a gente ainda leva a carteira de vocês ainda, que aqui é Corinthians, mano.

**Natan Rodrigues De Oliveira:** infelizmente

**Ronaldo Dias:** Mas tô zoando. Mas gente, se eu falar para vocês, eu tenho até vontade de ir num jogo mais tranquilo. O único jogo de futebol que eu fui na minha vida no estádio foi Santo André contra São José, no Bruno Daniel, estádio de Santo André.

**Natan Rodrigues De Oliveira:** B.

**Ronaldo Dias:** Preciso nem dizer que o jogo foi uma tristeza de ruim. Então eu não tenho essa experiência. Eu já fui no estádio vazio, né? Já fui no Mineirão, já fui no estádio sem jogo,

  
  

### **00:02:31**

  

**Erika Miwa Takahama:** Eu

**Ronaldo Dias:** mas para assistir um jogo mesmo, só foi esse grande clássico aí, que o jogo tava tão chato que meu pai e meu tio socou comida em mim,

**Erika Miwa Takahama:** já

**Ronaldo Dias:** no meu primo, para ver se a gente aguentava ficar até o final do jogo, porque tava

**Erika Miwa Takahama:** eh eu falar que eu já fui no jogo de do São Paulo contra Santos,

**Ronaldo Dias:** triste,

**Erika Miwa Takahama:** Palmeiras contra um time na esqueci do Paraguai lá. na Libertadores, mas eu nunca fui no jogo do Corinthians.

**Ronaldo Dias:** caramba,

**Erika Miwa Takahama:** Eu acho que eu tô falhando.

**Ronaldo Dias:** hein?

**Natan Rodrigues De Oliveira:** Caramba.

**Renato Filippelli:** Ja. E já fui jogo do Corinthians e segunda divisão ainda no Pacaembu, da época de República que eu morava com a galera. Ah, vamos fazer o que hoje? Ah, vamos lá assistir o jogo do Segunda Divisão, Corinthians e não sei quem. Falei, vamos.

**Ronaldo Dias:** Caraca, pô, preciso ver É que é muito caro, né? Mas o jogo do Brasil seria bem legal. Para quem não curte tanto futebol, é um investimento alto. Para quem curte, acho que vale,

**Maicon Barbosa Fiuza:** Eu vi que na Copa Feminina vai tá mais baratinho.

  
  

### **00:03:23**

  

**Ronaldo Dias:** mas ó,

**Natan Rodrigues De Oliveira:** Eu vou,

**Ronaldo Dias:** é interessante,

**Maicon Barbosa Fiuza:** Acho que vai tá um papo de 70 conto já

**Ronaldo Dias:** hein? Quem sabe, hein?

**Natan Rodrigues De Oliveira:** eu vou, eu vou,

**Ronaldo Dias:** Ó, hein? Aí eu vi vantagem,

**Erika Miwa Takahama:** no Corintião, hein? M.

**Ronaldo Dias:** hein?

**Natan Rodrigues De Oliveira:** eu quero

**Ronaldo Dias:** Camisas do Brasil tenho.

**Natan Rodrigues De Oliveira:** ir.

**Ronaldo Dias:** Comprei pra Copa aí, né? Não deu para usar tanto quanto eu gostaria. Então, tá aqui no guarda-roupa. Tem outros motivos para usar. Ai,

**Erika Miwa Takahama:** Vocês vão aguentar aí no Itaqueirão?

**Ronaldo Dias:** ai.

**Erika Miwa Takahama:** Vai ser paauleira o negócio lá.

**Ronaldo Dias:** Ah, metrô, né? Já sou ZL que Zé vouar em

**Erika Miwa Takahama:** É, é isso. Eu também me sinto em casa assim,

**Ronaldo Dias:** casa.

**Erika Miwa Takahama:** mas sei lá, né? Já vi tanta história de gringo indo para lá na Copa e se f\*\*\*\*, né? Ah.

**Ronaldo Dias:** É provável que vai acontecer também com com desavisado, com Ronaldo desavisado no primeiro ainda num jogo de futebol, né?

  
  

### **00:04:15**

  

**Ronaldo Dias:** Mas vai masor e seja que Deus quiser, né? Ó, falar a verdade, ó, morei uns 20 e tantos anos na Z e fui ser assaltado na USP, primeira vez na vida. Então fica aí, ó, pessoal falando que a Zé é perigosa, que tudo mais. Lá morava lá perto de São Mateus, lá ó, nunca fui assaltado lá. Fui, fui sair de lá para ir paraa USP e fui assaltado. Levaram até minha blusa. Voltei com frio para casa.

**Natan Rodrigues De Oliveira:** Nossa\!

**Ronaldo Dias:** Já quase fui assaltado algumas vezes lá. Quase fui, mas não fui.

**Guilherme Malinski:** Mano, eu participei de um roubo só, mas eu não roubei ninguém,

**Renato Filippelli:** Particip.

**Natan Rodrigues De Oliveira:** Participou.

**Guilherme Malinski:** né?

**Ronaldo Dias:** Participei.

**Natan Rodrigues De Oliveira:** Pera aí.

**Maicon Barbosa Fiuza:** Oi,

**Renato Filippelli:** Tá.

**Guilherme Malinski:** Não,

**Renato Filippelli:** É. Não.

**Natan Rodrigues De Oliveira:** GL antecedente é esse.

**Guilherme Malinski:** mas não,

**Renato Filippelli:** Aí, aí, aí.

**Ronaldo Dias:** Aí aí complicou,

**Guilherme Malinski:** eu não roubei ninguém não.

**Ronaldo Dias:** né?

**Guilherme Malinski:** Eu não roubei ninguém não, pô.

  
  

### **00:05:11**

  

**Renato Filippelli:** Não,

**Guilherme Malinski:** Mas eu presenciei um roubo,

**Renato Filippelli:** mas participei de um roubo,

**Guilherme Malinski:** cara. Presenciei, né,

**Renato Filippelli:** mano.

**Ronaldo Dias:** Participei. É muito

**Renato Filippelli:** Cadê o safe space aqui da Credit?

**Guilherme Malinski:** mano?

**Renato Filippelli:** Pera

**Ronaldo Dias:** bom.

**Guilherme Malinski:** Primeira vez que eu fui na Liberdade com a minha família,

**Renato Filippelli:** aí.

**Guilherme Malinski:** fui levar minha irmã lá também. Minha mãe queria ir lá, já tinha ido já. Elas queriam ir lá. A gente foi comer um lam naquele restaurante famoso que tem ali também, esqueci o nome, mas é muito famoso. Saímos dali para comer, fomos subir ali a minha minha asca. Esse aí mesmo. Nossa, esse aí é bom, mano. Acho que foi lá como. Eu gostei bastante. Aí eu fui lá, a gente foi subir ali um um morrinho, mano. Não deu deu um minuto abrir a bolsa da minha irmã e puxar o celular dela de lá de dentro. Aí nós nem viu, nós só foi saber depois.

  
  

### **00:05:51**

  

**Guilherme Malinski:** Assim, ela falou:"Ai, meu Deus, minhas foto. Tirei um monte de foto aqui, perdi todas minhas fotos".

**Ronaldo Dias:** Так. preocupação com as fotos,

**Renato Filippelli:** Ah.

**Ronaldo Dias:** né? O banco,

**Guilherme Malinski:** Pior que foi,

**Ronaldo Dias:** o

**Guilherme Malinski:** mano. Uma vez tentaram dar um arrastão em mim na praia grande.

**Ronaldo Dias:** aparelho.

**Guilherme Malinski:** Eu tava com o celular na mão na beira da praia assim de noite, chegou maior galera de bike assim, aí tentaram tomar o puxê assim forte, sair correndo. Aí meus tios veio já me pegou assim, mas nunca sofri não,

**Ronaldo Dias:** Pô,

**Guilherme Malinski:** né?

**Ronaldo Dias:** eu já escapei de um assalto. Eu estudava na na graduação, fiz na Fatec de São Bernardo do campo, né? tava no ponto de ônibus, esperando o ônibus para ir para casa à noite. Aí dois caras começaram a saltar todo mundo no ponto e começaram pelas pontas. Eu tava no meio. Nessa hora passou um ônibus lá, passa é o corredor de ônibus, o trônibus, o ônibus elétrico. Para quem não é de da região ali, talvez não conheça, mas é um ônibus elétrico.

  
  

### **00:06:43**

  

**Ronaldo Dias:** Ele anda num corredor específico. E assim, quase qualquer ônibus que passasse ali servia para mim, exceto um. Na hora que eu vi que a galera tava saltando, parou o ônibus no ponto. Eu espirulitei, pulei para dentro do ônibus. Eu nem vi que o ônibus que era. Eu entrei, o ônibus viu que era o assalto, fechou a porta atrás de mim e foi embora. Eu peguei justamente o ônibus errado,

**Guilherme Malinski:** Nossa,

**Ronaldo Dias:** mas eu escapei do assalto.

**Guilherme Malinski:** foi parar longe então,

**Ronaldo Dias:** Chega uma hora que ele bifurca,

**Guilherme Malinski:** hein?

**Ronaldo Dias:** ele pega um caminho diferente, eu fui pro lugar errado, mas tá valendo. Eu acho que no entre perder uma passagem em uns 20 minutos era melhor do que perder a carteira e o celular pro pro b\*\*\*\*\*\*. Ai ai. Então é isso. E ó, novamente fui assaltado no quase fui assaltado no ABC.

**Guilherme Malinski:** K

**Ronaldo Dias:** Não fui não foi na nas quebradas.

**Maicon Barbosa Fiuza:** Morando no ABC agora. Muito feliz

**Natan Rodrigues De Oliveira:** M.

**Maicon Barbosa Fiuza:** car.

**Ronaldo Dias:** Quase fui assaltado em frente ao Shop Metrópol ali, ó, né?

  
  

### **00:07:37**

  

**Ronaldo Dias:** A Patec fica em frente ao Shop Metrópol. Você é de São Bernardo?

**Renato Filippelli:** Би

**Maicon Barbosa Fiuza:** Não, eu tô no em Santo André aí.

**Ronaldo Dias:** Ah, tá.

**Maicon Barbosa Fiuza:** Tá mais

**Ronaldo Dias:** Então você tá toda Ah,

**Maicon Barbosa Fiuza:** longe.

**Ronaldo Dias:** então meus meus pais moravam na divisa. A rua de baixo era Santo André. Então é, então ali, ó,

**Maicon Barbosa Fiuza:** Нема.

**Ronaldo Dias:** só o creme de lacreme. E por isso que eu fui estudar em São Bernardo. Eu passei na fateca de São Bernardo, fui estudar lá. E aí foi lá que eu quase fui assaltado. Aí na USP eu já não tive essa mesma sorte. Eu fui assaltado mesmo.

**Renato Filippelli:** Eu

**Ronaldo Dias:** Eu passava na ponte do Jaguaré e era muito deserto, não tinha ninguém. Aí eu achava:"Ah, é escurão, é uma ponte, é perigoso, mas não tem ninguém, não dá nada, né?" Aí um dia teve alguém. Aí deu ruim. Aí deu ruim.

**Renato Filippelli:** vou tomar cuidado com o Gui, ele já parti.

**Ronaldo Dias:** Já participou,

**Renato Filippelli:** Não vai.

**Natan Rodrigues De Oliveira:** já participou,

  
  

### **00:08:26**

  

**Renato Filippelli:** Eu pego,

**Guilherme Malinski:** Pô, mano,

**Ronaldo Dias:** né?

**Guilherme Malinski:** falei errado,

**Natan Rodrigues De Oliveira:** né?

**Renato Filippelli:** eu pego esses detalhes assim e não esqueço,

**Guilherme Malinski:** mano.

**Renato Filippelli:** tá? Então eu me eu me atento aos pontos

**Ronaldo Dias:** Já participou. E foi furto na família ainda,

**Guilherme Malinski:** Mano,

**Ronaldo Dias:** hein, cara. Nem para devolver depois,

**Guilherme Malinski:** pior que foi na família,

**Ronaldo Dias:** hein.

**Guilherme Malinski:** cara. Você é louco,

**Ronaldo Dias:** Que perigo,

**Guilherme Malinski:** mano.

**Ronaldo Dias:** hein, cara? Se com a família faz

**Guilherme Malinski:** Vacilo, mano. Eu roubei uma coisa quando é pequeno,

**Ronaldo Dias:** isso.

**Guilherme Malinski:** foi um aqueles Pokémonzinho, aquelas bolinha, não sei o nome disso, cara. Nunca lembro o nome disso, que era uma bolinha redondinha, quando encostava no mim, ele abria.

**Ronaldo Dias:** É bola.

**Guilherme Malinski:** Como que era o nome disso?

**Renato Filippelli:** Okay.

**Ronaldo Dias:** Pokola.

**Guilherme Malinski:** Não,

**Natan Rodrigues De Oliveira:** Que bola.

**Guilherme Malinski:** não era de um bichinho lá que era de um desenho famoso, era umas bolinhas.

  
  

### **00:08:59**

  

**Guilherme Malinski:** Ele encostava no M, ela abria. Não sei se é Digimon, cara. Eu acho que não é Digimon, não, mas era umas bolinhas muito louca, muito famoso da época assim.

**Maicon Barbosa Fiuza:** Pokémon não que vinha no refrigerante lá um negocinho.

**Guilherme Malinski:** O meu Não,

**Ronaldo Dias:** As

**Guilherme Malinski:** não, não era o Pokémon. Eu tô, eu tenho quase certeza que não era,

**Maicon Barbosa Fiuza:** Ja.

**Ronaldo Dias:** caçulinha

**Guilherme Malinski:** mano. Era um outro bichinho lá, mano. Tinha um desenho, passava na Rede TV na época ainda desse negócio aí. Eu não vou saber falar, mano. Eu sei falar nem o que eu quero falar direito. Imagina o nome desse desenho aí.

**Ronaldo Dias:** não é que é que provavelmente saiu da infância do Guia eu já tava trabalhando,

**Guilherme Malinski:** Mas não.

**Ronaldo Dias:** né?

**Guilherme Malinski:** Ah,

**Ronaldo Dias:** Então,

**Guilherme Malinski:** pera aí, mano. Tipo, era 2005, se aí já tava trabalhando.

**Renato Filippelli:** Então já o Ronaldo já tá

**Ronaldo Dias:** 2007 eu tava trabalhando,

**Guilherme Malinski:** Ô louco.

  
  

### **00:09:34**

  

**Ronaldo Dias:** eu já era estagiário em

**Guilherme Malinski:** 2007 eu tava 2007 tava comendo terra na creche,

**Ronaldo Dias:** 2007.

**Guilherme Malinski:** eu acho, essa época aí.

**Renato Filippelli:** Parou

**Guilherme Malinski:** Não, parei já. Isso aí eu já parei.

**Renato Filippelli:** não?

**Guilherme Malinski:** Mas meu amigo tinha muito louco um bichinho desse verdinho, mano. Aí falei:"p\*\*\*, mano, eu queria um desse, aí peguei dele. Nunca mais ele soube".

**Ronaldo Dias:** Nossa, hein? Então é o segundo crime que você participou,

**Guilherme Malinski:** Esse foi o segundo.

**Ronaldo Dias:** hein?

**Guilherme Malinski:** Esse eu de eu esse eu nem participei. Esse eu fui o chefe, né? O mandante do crime, eu acho.

**Ronaldo Dias:** Pô, eu podei,

**Guilherme Malinski:** p\*\*\*\*.

**Ronaldo Dias:** ó, se for para entregar uns crimes aqui, eu pode um pé de manga e não pode, não pode. Meu cunhado, nós cometemos esse crime ambiental aí, mas tava perigando cair e a prefeitura não via cortar. Então nós não ficou bonito, tá? Foi uma poda bacana, não foi uma poda para destruir a árvore, mas só diminuiu o perigo dela cair em cima do telhado da casa.

  
  

### **00:10:29**

  

**Ronaldo Dias:** Então, meu único crime ambiental e não não fui pego, então não tem problema. Não tem flagrante da da poda da árvore. E a árvore tá lindona. Vocês v agora ficó matamos cupim, cortamos galho perigoso, ela voltou a dar fruto, tá topzeira ali. Mas eu cometi um crime porque não pode. Ó a galera que já cortou a árvore aí, ó, com medo. Agora vai que dá ruim, né? Fica a dica aí, gente. Vamos perder o réu primário. Perde que nem o Guoubando coisa aí, né? Não cortando árvore.

**Guilherme Malinski:** Mas não pode cortar pé de coisa assim de fruto, mano.

**Ronaldo Dias:** Pode nem no quintal.

**Guilherme Malinski:** Nós derrubou um pé de abacate gigantesco aqui um tempo atrás,

**Ronaldo Dias:** Olha, criminoso

**Guilherme Malinski:** mano. Gigantesco. Tipo,

**Natan Rodrigues De Oliveira:** Caramba.

**Guilherme Malinski:** acho que eu juro,

**Maicon Barbosa Fiuza:** descobrindo crimes

**Ronaldo Dias:** demais.

**Guilherme Malinski:** mano, ô, não tô nem brincando.

**Renata Dias Batista:** M.

**Guilherme Malinski:** Eu acho que esse pé de abacate, cara, ele tinha uns, pô, mano, uns 10 m aí, eu acho, cara.

  
  

### **00:11:20**

  

**Ronaldo Dias:** Nossa.

**Guilherme Malinski:** Era muito grande.

**Ronaldo Dias:** E cara,

**Guilherme Malinski:** Não tô nem zoando.

**Ronaldo Dias:** por que vocês derrubaram o bagulho?

**Guilherme Malinski:** A gente chamou o cara que tinha aqui a serra elétrica e aí foi em sete pessoas, né, para poder eh direcionar o lado que a árvore ia cair, porque a gente tinha um terreno aqui, a gente ia começar a construir a a outra parte aqui.

**Renato Filippelli:** Так.

**Guilherme Malinski:** E aí, mano,

**Ronaldo Dias:** Ah.

**Guilherme Malinski:** era muito grande e ela tava tinha perigo dela cair e esmagar uma casa que era atrás, né? Então a gente chamou sete pessoas lá, amarrou a corda, começou a fazer os os cortes,

**Renato Filippelli:** M.

**Guilherme Malinski:** né, e aí puxou para cair pro lado certo. Aí derrubamos lá. Pô, mas aqui é interior, aqui não é crime não, pô. Saí de boa aqui não é crime não.

**Ronaldo Dias:** uma árvore só. Eu acho que no máximo é multa. Eu acho, eu acho, pelo menos,

**Renata Dias Batista:** Ah. Yeah.

**Ronaldo Dias:** ainda mais se não for ativa.

**Renata Dias Batista:** Tem um

**Ronaldo Dias:** Mas vai, vai fazer isso com aukária para você ver.

  
  

### **00:12:03**

  

**Ronaldo Dias:** Você mofa na cadeia.

**Guilherme Malinski:** É mesmo?

**Ronaldo Dias:** É fiel.

**Guilherme Malinski:** Sabia não,

**Ronaldo Dias:** Árvore tá em extinção.

**Guilherme Malinski:** cara.

**Ronaldo Dias:** É que nem matar o animal extinção. Aí o eu tô há dois anos já brigando com a CES para poder cortar umas umas duas, três árvores e cortar uns matos num terreno que eu tenho lá em Campos do Jordão. Se não fizer desse jeito aí tem risco da polícia me pegar.

**Guilherme Malinski:** Nossa, que loucura. Mas como que eles vão saber que você derrubou se el se os caras esquece que tinha um pé de manga lá? Ninguém vai saber, né?

**Ronaldo Dias:** satélit é drone denúncia

**Guilherme Malinski:** Ah, é. Aqui nunca deu nada.

**Ronaldo Dias:** denúncia de vizinho. Vixe, pode dar um chabo danado isso aí ou pode não dar nada,

**Guilherme Malinski:** Que doideira, mano.

**Ronaldo Dias:** né?

**Guilherme Malinski:** Nossa, olha, tem, mas tem regra para tudo, né, mano? Você não pode tirar a árvore do teu terreno. Não sabia dessas coisas não. Quando você falou lá que você teve que fazer um estudo de fauna do teu terreno lá em Campos do Jordão, eu fiquei louco, cara.

  
  

### **00:12:53**

  

**Guilherme Malinski:** Falei:"Que loucura.

**Ronaldo Dias:** É, tirar foto, falou, tirar foto dos bichinhos lá,

**Guilherme Malinski:** Você teve que chamar quem?

**Ronaldo Dias:** dos cachorros, dos gatos.

**Guilherme Malinski:** Como que é o nome do profissional que faz esse estudo lá que você comentou?

**Ronaldo Dias:** Um biólogo. É um biólogo.

**Guilherme Malinski:** Biólogo.

**Ronaldo Dias:** Eu achei que biólogo só dava lá escola e cuidava de zoológico, coisa assim, né?

**Guilherme Malinski:** Mano, olha o preconceito do

**Ronaldo Dias:** Não, pô, é sincero,

**Guilherme Malinski:** Ronaldo.

**Ronaldo Dias:** eu não sabia mesmo. Não conhecia essa função dos caras de levantar fauna

**Guilherme Malinski:** U da hora. Eu não sabia também não, cara, que os cara

**Ronaldo Dias:** dos lugar.

**Guilherme Malinski:** estudava.

**Ronaldo Dias:** É da hora o trampo do cara no mano foi parecia um soldado ali, tudo equipamentado lá pr com armadilha, câmera noturna, mano.

**Natan Rodrigues De Oliveira:** Caramba.

**Ronaldo Dias:** Da hora o trampo do cara.

**Guilherme Malinski:** Aí ele pegou o que lá? Você falou?

**Ronaldo Dias:** Interessante.

**Guilherme Malinski:** Foi um cachorro e um gato.

**Ronaldo Dias:** Não foi mais é a putz, não vou lembrar a quantidade agora. Foi só uns quatro cachorros e uns três gatos, uma coisa assim.

  
  

### **00:13:39**

  

**Ronaldo Dias:** Ele pegou, pegou mais bicho. Um monte de passarinho, né? Pegou não, né? Tirou, registrou, né? Ele registrou. Ele não capturou os bichos, né? Ele só botou a comida lá e a câmera noturna para tirar foto, mas aí deixou tipo vários dias, né? Aí nesse rolê os cachorros dos vizinhos ia lá comer a comida que ele deixou para pegar os bichos e não apareceu bicho nenhum. Mas essa as aventuras, mas bora dele aí,

**Guilherme Malinski:** Então,

**Ronaldo Dias:** gente, que eu já desvirtui bastante. Não sei se o Henrique vai colar,

**Guilherme Malinski:** acho que

**Ronaldo Dias:** mas já saiu de assalto para vários clases.

**Guilherme Malinski:** não.

**Ronaldo Dias:** Daqui a pouco alguém, o Gui comenta aqui, não,

**Maicon Barbosa Fiuza:** Bo

**Ronaldo Dias:** eu matei o fulano de tal aqui uns 10 anos atrás.

**Guilherme Malinski:** Não, que calma aí,

**Natan Rodrigues De Oliveira:** Pera aí.

**Ronaldo Dias:** É melhorar de assunto aí.

**Guilherme Malinski:** pô.

**Ronaldo Dias:** Descobre que o Guia do crime, qual onde você mora mesmo, Gui? Eu esqueci o nome da históri.

**Guilherme Malinski:** Bora em São Rock, São Rock.

**Ronaldo Dias:** Nós descobre, ó.

  
  

### **00:14:27**

  

**Ronaldo Dias:** Crime organizado de São Roque. Aí, ó.

**Guilherme Malinski:** Tô mandante daqui.

**Maicon Barbosa Fiuza:** Gráfico de

**Ronaldo Dias:** Mafioso é os malinos que domina a cidade,

**Maicon Barbosa Fiuza:** vinhos.

**Ronaldo Dias:** cara.

**Maicon Barbosa Fiuza:** Bora. Deixa conversar com o Renato. Ah, tem um invalidation aqui.

**Renato Filippelli:** Boa.

**Guilherme Malinski:** Oh. M. Yeah.

**Renato Filippelli:** parte do das novas APIs ali de Contracts e do

**Maicon Barbosa Fiuza:** should

**Renato Filippelli:** fluxo de autoact, eu consegui validar em stage. Só tô esperando O pessoal, o Google, na verdade, ele tá puxando um test to end e acho que ele tá te envolvendo. Depois você me confirma pra gente validar o fluxo ponto a ponta, aí eu vou pra

**Maicon Barbosa Fiuza:** Boa. Deixa aproveitar para ver aqui

**Renata Dias Batista:** Então, esse meu aí vai para validation,

**Maicon Barbosa Fiuza:** já.

**Renata Dias Batista:** já que ele tá eh só esperando ali esse último esse último teste, então eu já conversei com algumas pessoas, já fizemos aqui algumas alterações, etc. Então, isso aí já tá tá indo.

**Maicon Barbosa Fiuza:** Pode mandar para cá.

  
  

### **00:15:37**

  

**Renata Dias Batista:** Isso,

**Maicon Barbosa Fiuza:** Valeu,

**Renata Dias Batista:** acho que sim. Eh, e aí fica esse outro da assinatura. Eh, eu fiquei de explicar melhor, ainda não consegui explicar melhor e falei:"O único jeito é desenhar, porque eu acho que não tenho outra maneira de de mostrar". Eh, e aí eu tenho aqui essa telinha aqui com, deixa eu pegar aqui, com as opções que a gente tem fora tirar aquela da comunicação. Então, a gente pode tirar ou não, mas é um, então são duas coisas diferentes, mas aí depois eu mostro aqui na tela para vocês depois um póst dele rapidinho aqui pra gente eh entender melhor aí e melhorar essa essa nossa discussão aí.

**Maicon Barbosa Fiuza:** Beleza. É que eu mande esse cara para doing aqui.

**Renata Dias Batista:** É, na verdade era para tá aí.

**Maicon Barbosa Fiuza:** Deixa eu voltar aqui. Cha agora. Deixa eu ver qual que é.

**Natan Rodrigues De Oliveira:** Eu eh em pequenas evoluções, eh tem um ali que eu subi hoje de manhã, remoção do envio duplicado do ativo, né? Porque agora Beu vai escutar esse evento, esse é esse evento do ativo para poder solicitar, solicitar não, perdão, para poder fazer um onboarding, né?

  
  

### **00:16:58**

  

**Natan Rodrigues De Oliveira:** Então a gente tava enviando duas vezes ali no no próprio onboarding state, mas como o onboard não muda o status do contrato, a gente tava enviando o duplicado e não era necessário. Pode arrastar para Dani aí, por favor.

**Maicon Barbosa Fiuza:** Boa.

**Natan Rodrigues De Oliveira:** M e o que tá em stage validation é aquela trad que o Ronaldo abriu recentemente sobre a questão da ordenação dos documentos. O Renato já aproveitou para reiterar aquela questão da nomeação que a gente tinha discutido há um tempo atrás e aí tô subindo para stage agora, tá? Eu vou passar contrato de alto e consignado para validar essas alterações e eu já mando o PR. Beleza? Um pouco mais para baixo ali. Orquestrador não tô participando mais. Consignado. Ah,

**Maicon Barbosa Fiuza:** aqui.

**Natan Rodrigues De Oliveira:** consignado. Eu tô testando agora também. Vou aproveitar para já testar os dois, né? passar um novo contrato. É a causa raiz, né, da daquela queda que a gente percebeu na conversão, na originação, ela estava relacionada a duas coisas.

  
  

### **00:17:58**

  

**Natan Rodrigues De Oliveira:** Yeah. Tá? Uma era a questão da SGM,

**Renato Filippelli:** Sì.

**Natan Rodrigues De Oliveira:** que o pessoal de componentes já vai puxar por conta da exaustão de PS ali tava dando 500, algumas vezes dava 503 porque o serviço caía e aí os clientes se perdiam ali nessa nessa jornada nova de widgets, tá? E um segundo ponto é justamente sobre essa questão da orquestração dos widgets. O componente ele era só chamado ali pela rota raiz e o componente se resolvia. dentro do componente, a gente tinha vários guards ali, a gente fazia alguns gets para ver alguns sinais e algumas outras informações para direcionar o cliente para onde ele tem que ir, se ele tem que ver a tela de resumo ou se ele já tem que ver aquela tela de, ah, vai pro teu e-mail que o contrato já tá, já foi enviado para lá, né? Eh, nessa lógica do WID, a gente tira toda essa carga da tela de resumo, porque algumas BUUS não vão entrar como autoecut e também a tela de resumo é um pouco mais informacional. Quem tem que fazer essa orquestração agora é a BU. Então eu coloquei essa regra para, independente do cenário ali, a gente conseguir direcionar o cliente corretamente, né?

  
  

### **00:19:01**

  

**Natan Rodrigues De Oliveira:** Se o cliente tem que ver a tela de resumo, se ele já tem que pular para assinatura em tela ou se ele tem que ir pro hub não hubet. Eh, se ele tem que ir pra tela de acompanhamento de pedido de consignado. Então, a gente vai ter uma uma estrutura um pouco mais robusta, além de tratar ali os 500 e 503 que podem vir ocorrer, tá? E aí com isso eu espero que a gente já resolva. Subindo em produção, eu ligo ali 10%, vejo se tá tudo certinho, já coloco 100% pra gente acompanhar ali pelo quicksite se as conversões caíram ou não. Beleza? Migrar.

**Maicon Barbosa Fiuza:** F.

**Natan Rodrigues De Oliveira:** Boa, cara. Esse cara aí do da migração que tá invalidation, eh, eu até queria ver de tirar ele hoje, mas eu vou esperar pelo menos a virada. Ô Maicon, por enquanto ninguém reclamou, então é claro que a as BUUS não vão utilizar isso aí, tá?

**Maicon Barbosa Fiuza:** Угуm.

**Natan Rodrigues De Oliveira:** Mas eu acho que eu vou esperar a virada do mês ali para ver como é que tá a questão de knabes que a gente manda pros fundos e também eh os cadoocs do Banco Central, tá?

  
  

### **00:20:06**

  

**Natan Rodrigues De Oliveira:** Eu vou ver se isso interfere em alguma coisa. Eu acho que não, porque roda tudo no banquinho,

**Maicon Barbosa Fiuza:** Ага.

**Natan Rodrigues De Oliveira:** né?

**Maicon Barbosa Fiuza:** banquinho,

**Natan Rodrigues De Oliveira:** Roda tudo no banquinho.

**Maicon Barbosa Fiuza:** né?

**Natan Rodrigues De Oliveira:** Mas aí eu acho que eu acho que vale a pena a gente só ver se não vai dar problema. E aí terça-feira que vem, quando primeiro dia do próximo mês, aí eu subo um outro PR realmente removendo esses listeners. E a gente vê também de fazer o o sunset, posso usar essa palavra, a gente vê de fazer o sunset ali do dos SQSs, né? A

**Renato Filippelli:** Que que é S7, Ronaldo? Vamos,

**Natan Rodrigues De Oliveira:** remoção

**Ronaldo Dias:** Então,

**Renato Filippelli:** vamos perguntar que que você acha que é Sunset.

**Ronaldo Dias:** sunsetos eu já usei, tá, uma estratégia de sunset paraar descomissionar comunicações ali.

**Renato Filippelli:** Aê\! He.

**Natan Rodrigues De Oliveira:** aí, ó.

**Ronaldo Dias:** Então, por exemplo, você vai desligando de forma gradativa alguma solução. Então, já usei isso num salário de e-mail para não para não entrar como spam.

  
  

### **00:20:45**

  

**Natan Rodrigues De Oliveira:** Perfeito.

**Ronaldo Dias:** Eu mandava uma mensagem, o cliente não interesse, eu mandava outra. Aí eu ia espaçando mais, chegava o momento que eu falava:"Ó, amigão, falou:"Valeu, acabou, desliguei tudo aqui para você". Eu vou, é o pôr do sol, né?

**Natan Rodrigues De Oliveira:** Exatamente. Exatamente. Aí terça-feira que vem a gente pode subir já realmente removendo ali e excluindo, né, esses recursos lá da WS para não consumir. Acho que a SKS só consome pelo tráfego, mas não faz sentido a gente deixar as coisas funcionando, né? Do meu lado é isso, gente.

**Maicon Barbosa Fiuza:** Boa,

**Renato Filippelli:** Só uma sugestão, se for mudar recurso excluir,

**Maicon Barbosa Fiuza:** mano.

**Natan Rodrigues De Oliveira:** Renato

**Renato Filippelli:** cara, vale anotar num lugar e fazer catadão depois que a gente migrar tudo, sabe?

**Natan Rodrigues De Oliveira:** Catadão. Como assim?

**Renato Filippelli:** Ah,

**Natan Rodrigues De Oliveira:** Perdão.

**Renato Filippelli:** juntar um monte de recurso que a gente precisa deletar,

**Natan Rodrigues De Oliveira:** Ah, tá, tá.

**Maicon Barbosa Fiuza:** Ah,

  
  

### **00:21:42**

  

**Natan Rodrigues De Oliveira:** Beleza, beleza.

**Renato Filippelli:** que aí abre um chamado só para teps.

**Maicon Barbosa Fiuza:** boa.

**Natan Rodrigues De Oliveira:** Faz sentido. Fechou. Fechou.

**Maicon Barbosa Fiuza:** E agora deixa eu puxar eu aqui. Deixa eu ver. Ah, fui mandar aqui essa aqui da carreira, né? Fui passar aqui o foi pro meu nome. Deixa eu ajustar aqui. Boa. Esse daqui da migração das filas, né? Tem a Active e a Finish. A Active eu já terminei de testar em stagion eu documentei lá tanto no PR do banquinho, vou documentar no do contracts também. E a finchin eu tô terminando de validar ela que ela tem dois casos que ocorre ela quando é o contrato é cedido ou quando é cancelado, né? Aí eu tô já testei o cancelado, falta testar o cedido aqui também. Aí terminando ele eu mando pra review. Aí eu vou puxar o deixar o Cláudio codando aqui a migração do SNS também, que é a última que falta desse ponto.

  
  

### **00:23:05**

  

**Maicon Barbosa Fiuza:** Aí tirando isso, eu abri o chamado lá com alguns pontos de dúvidas lá da da migração, né, de como funcionaria o período ali do das duas aplicações em pé. Eu acho que ainda não respondeu. Vou pedir lá na trad de novo pro pessoal dar uma olhada lá no chamado. E esse daqui já foi, né? Acho que o Gui até fez o release ontem lá.

**Guilherme Malinski:** Pô, se eu tô fechando o época dele agora

**Maicon Barbosa Fiuza:** Valeu, mano.

**Guilherme Malinski:** aqui.

**Maicon Barbosa Fiuza:** Aí do meu lado é isto. Что?

**Guilherme Malinski:** Tenho um pst dele. Quer falar aí primeiro?

**Ronaldo Dias:** O meu é uma pergunta e depois eu tinha um pós dele,

**Guilherme Malinski:** Ronaldo

**Ronaldo Dias:** mas não é nem de contracts. Eu posso entrar na fila do pós dele depois. Era mais perguntar coisa de trust que eu não consegui para ele de trust, mas posso perguntar cinco depois também.

**Guilherme Malinski:** boa. Eh, pessoal, eu tô com uma dúvida. Eh, até para entender como que direciono alguns temas aqui, aí eu vou explicar aqui para vocês, tá?

  
  

### **00:24:05**

  

**Guilherme Malinski:** Eh, o time de alto, eles estão fazendo ajustes nas minutas de top e também a de first LAN, que é para incluir um novo valor, que seria o valor de, deixa eu ver como que é o nome desse novo valor, tarifa de reavaliação. Atualmente lá em Pricing a gente tem um um uma informação que compõe a operação, que é a tarifa de cadastro. E essa tarefa de cadastro nada mais é ali paraa gente poder seguir com toda a operação do cliente. A gente cobra um pouquinho ali desse valor. Como a gente vai entrar na estrutura de CCB mãe daqui um tempo e aí todos os contratos passarão a estar nesse modelo, a gente não vai precisar mais fazer essa tarefa de cadastro caso o cliente já esteja com

**Renata Dias Batista:** M.

**Guilherme Malinski:** a CCB mãe dele ativa lá para fazer um top e aí só fazer as CCBs filhotes, né? Não vai precisar nem vincular o novo Grav. Por isso surge essa nova operação ali dentro, esse novo valor dentro da operação de crédito lá em pricing, que eles estão chamando de taxa de reavaliação. Eles estão dando nome de tag ali, né, para para essa operação. Aí o time, o produto fica responsável pelas alterações da minuta para alterar lá, colocar as variáveis que vão ser preenchidas.

  
  

### **00:25:22**

  

**Guilherme Malinski:** Só que somos nós de contracts que buscamos essas informações em pric lá para preencher no que diz respeito à operação. É isso. E aí uma dúvida, eles têm uma regra lá que é, vou ler aqui, mas não sei se vai fazer sentido ler, mas quando o crédito for first loan, a gente vai incluir só a tarefa de cadastro e a tarefa de reavaliação vai ficar em branco lá nessa minuta. Se for topup, a tarefa de cadastro fica em branco e a de reavaliação será preenchida. Isso fica conosco pra gente fazer ou é o time de produto lá que faz do

**Ronaldo Dias:** Eu acho que só

**Guilherme Malinski:** produto?

**Ronaldo Dias:** deveria ver assim de pring, na verdade, se o valor vim zero, a gente vai exibir zero no contrato, né? É um problema vir zero porque é transparente paraa

**Guilherme Malinski:** Não sei, porque a Tati comentou que ela já endereçou os dois ajustes pro time dela

**Ronaldo Dias:** gente.

**Guilherme Malinski:** fazer, um para Pring fazer, que ajustar essa regra de tagc preenchido corretamente aqui, e o outro é esse ajuste na minuto, então vai ser transparente pra gente. Eu não sei se a gente tem que alterar alguma coisa do no nosso formato de preencher, sabe? Eu sempre fico em dúvida

  
  

### **00:26:34**

  

**Ronaldo Dias:** Eu acho que tem porque é um campo não mapeado hoje,

**Guilherme Malinski:** disso,

**Ronaldo Dias:** né? Esse campo é um campo novo que vai vir de pricing.

**Guilherme Malinski:** tá?

**Ronaldo Dias:** Então você não conhece ele,

**Guilherme Malinski:** A gente vai ter que criar então o campo para para receber esse valor de pricing quando a gente

**Ronaldo Dias:** tá?

**Natan Rodrigues De Oliveira:** Perfeito.

**Guilherme Malinski:** solicitar lá os as informações.

**Natan Rodrigues De Oliveira:** Isso aí. E e aí, Gui? O que o que o Ronaldo comentou? Eu acho que é a saída mais fácil assim, né? Se a gente puder deixar zerado, então, por exemplo, o template de alta, ele pode vir com as duas diretivas, tanto com TC quanto com a tag. E aí se caso caso alguma esteja zerada, a gente pode colocar zerado no template. Assim como Fint Price. Acho que é a mudança mais fácil assim, mais sem sem muito atrito, né? Porque aí a gente não precisa imputar lógica para ver se é um topup ou não. Eu acho que não não é da nossa eh do nosso escopo fazer isso,

**Ronaldo Dias:** Não deve regla desse nosso escopo,

  
  

### **00:27:30**

  

**Natan Rodrigues De Oliveira:** né?

**Ronaldo Dias:** né?

**Natan Rodrigues De Oliveira:** Exatamente.

**Ronaldo Dias:** São templates diferentes, gente, para topar first low,

**Guilherme Malinski:** São são são.

**Natan Rodrigues De Oliveira:** Ah, tá. Então muda.

**Ronaldo Dias:** então nem precisaria talvez essa lógica,

**Natan Rodrigues De Oliveira:** É,

**Ronaldo Dias:** né?

**Guilherme Malinski:** É,

**Natan Rodrigues De Oliveira:** pode crer.

**Ronaldo Dias:** No próprio template é só não ter mapeado a variável quando for,

**Guilherme Malinski:** mas

**Natan Rodrigues De Oliveira:** Ou TC, né?

**Ronaldo Dias:** se for TC, se for top do top e se não ter tag, se for low, daria para tratar no template também.

**Natan Rodrigues De Oliveira:** É

**Guilherme Malinski:** é, pelo que eu vi aqui, já tá endereçado mesmo paraa parcing já mandar da maneira correta aqui pra gente as informações,

**Natan Rodrigues De Oliveira:** verdade.

**Guilherme Malinski:** tá? Então, se for um forchilan lá na operação, eles vão mandar zerado a tarifa de reaproveitamento e vão mandar preenchida de cadastro. Se for topup, vai vir zerado a de cadastro, preenchida de

**Natan Rodrigues De Oliveira:** Boa.

**Guilherme Malinski:** reaproveitamento.

**Natan Rodrigues De Oliveira:** Aí só uma pergunta. São campos diferentes nessa resposta de pricing?

  
  

### **00:28:13**

  

**Ronaldo Dias:** S

**Natan Rodrigues De Oliveira:** Beleza,

**Guilherme Malinski:** O principalmente o da Tag,

**Natan Rodrigues De Oliveira:** a gente precisa.

**Guilherme Malinski:** tá? O da TAG é um campo novo. O da TC a gente já tem, a gente já preenche esse.

**Natan Rodrigues De Oliveira:** Uhum.

**Guilherme Malinski:** Acho, acho que é só o datag, tá?

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** Se eu mandar isso no cloud, ele já faz para mim. Já já prova meu PR aí.

**Natan Rodrigues De Oliveira:** Eu acho que

**Guilherme Malinski:** Então, já vou subir aqui para

**Natan Rodrigues De Oliveira:** sim.

**Guilherme Malinski:** ele.

**Ronaldo Dias:** Só só especifica o nome do campo. Como é que vem price que

**Guilherme Malinski:** A gente Ah, boa.

**Ronaldo Dias:** sai?

**Guilherme Malinski:** Isso aí é outra dúvida. Ainda bem que você falou, Ronaldo. Eh, como que funciona a gente mapear um campo novo aqui? a gente vai ver o que eles estão mandando e e a gente que define o nome dessa variável que vai ser preenchido aqui. É

**Natan Rodrigues De Oliveira:** Não, o template vai ter o nome dessa variável.

**Guilherme Malinski:** isso.

**Natan Rodrigues De Oliveira:** Aí eles vão ter que ajustar Contracts para mapear que aquela variável com aquele nome vai buscar do da tag.

  
  

### **00:29:05**

  

**Ronaldo Dias:** É quem edita o template dá o nome da variável,

**Guilherme Malinski:** Tá?

**Ronaldo Dias:** né?

**Natan Rodrigues De Oliveira:** Tar o

**Guilherme Malinski:** E aí a gente entendendo que essa variável vai precisar ser preenchida pela PI de Contracts,

**Natan Rodrigues De Oliveira:** nome.

**Guilherme Malinski:** a gente vai ter que referenciar o campo dela lá em pring, que é o que vai ter essa informação. É isso, né? Tá. Então beleza.

**Renato Filippelli:** Você já comitou algum alguma PR,

**Guilherme Malinski:** Eu vou falar com Não,

**Renato Filippelli:** Gui,

**Ronaldo Dias:** Eh,

**Guilherme Malinski:** nenhuma.

**Renato Filippelli:** ou vai ser primeira?

**Guilherme Malinski:** Nenhuma fiz nenhuma.

**Natan Rodrigues De Oliveira:** vai ser primeiro.

**Renato Filippelli:** Vai ser a primeira. Vamos fazer um per aí. Vamos fazer eu,

**Guilherme Malinski:** Vamos.

**Renato Filippelli:** você e o Cloud.

**Guilherme Malinski:** Você tá falando sério, Sassana?

**Renato Filippelli:** Vamos. Não,

**Guilherme Malinski:** Faça.

**Renato Filippelli:** não sei.

**Ronaldo Dias:** bota O desenvolvedor do futuro, ele é muito estarefado aí,

**Renato Filippelli:** Vamos.

**Ronaldo Dias:** ó.

**Guilherme Malinski:** Bora. Para.

  
  

### **00:29:45**

  

**Ronaldo Dias:** Mas claro para todo mundo, galera, o que que é TC, tag conceito? Claro.

**Guilherme Malinski:** Acho que o da TC é claro aqui.

**Ronaldo Dias:** É o o que acontece, tá? O eu até comentei ali, na verdade, a gente não pode, tá? Por lei a gente não pode cobrar a TC de um cliente topup. Então, só como a TC é uma receita importante pra gente, ela ajuda a cobrir os custos no curto prazo da operação. Eh, desde quando? Ah, acho que desde muito tempo. Tem regras ali bem complexas, pelo menos em eu conheço o livro de home, tá? de

**Renato Filippelli:** Mas a gente a gente não cobra hoje ou vai começar a cobrar um um novo modelo ou tava cobrando errado?

**Ronaldo Dias:** home.

**Guilherme Malinski:** Não,

**Renato Filippelli:** Desculpa.

**Guilherme Malinski:** a TC sempre foi cobrada em autoequity para cadastro do cliente e ela envolve todos os

**Renato Filippelli:** E pap.

**Guilherme Malinski:** custos. Isso. E aí o topup ele era zerado,

**Renato Filippelli:** Ah, tá.

**Guilherme Malinski:** tá?

**Renato Filippelli:** A gente não cobrava nada. Vai começar a cobrar uma que pode cobrar.

**Guilherme Malinski:** Isso.

  
  

### **00:30:40**

  

**Guilherme Malinski:** Isso.

**Ronaldo Dias:** Exato.

**Guilherme Malinski:** E alguns casos até de first a gente zerava TC para dar um descontinho pro cliente, tá? Isso a lei não fala,

**Ronaldo Dias:** Eh,

**Guilherme Malinski:** né? Que pode dar um desconto pro cara,

**Ronaldo Dias:** pode dar um desconto. Pode dar um desconto.

**Guilherme Malinski:** né?

**Ronaldo Dias:** É que é uma cobrança nossa, a gente opta por fazer ou não. Na verdade, a gente zerava por uma questão de simplicidade, tá? Em home, dependendo do tempo que o cliente fez o contrato, a gente podia cobrar de novo, proporcional, tem um cálculo mais específico de como você cobra a TC, tá? Na prática, o pessoal optava por zerar por simplicidade, tá? porque tinha que fazer na mão, mas é uma receita importante. Então, eu não sei os tempos de autoecut, mas, por exemplo, um contrato de home equity leva 2 anos para trazer lucro para para creditas. Então, quando você cobra TC, você consegue reduzir um pouco esse tempo e tornar o contrato rentável mais rápido. Home demora mais porque home o contrato é 20 anos, né? Em alto é mais é bem mais rápido esse tempo, mas a TC colabora bastante para isso, tá?

  
  

### **00:31:38**

  

**Ronaldo Dias:** Eh, e aí o pessoal encontrou essa oportunidade aqui. É uma, é, é complexo, tá, esse processo, porque a gente vai cobrar um,

**Renato Filippelli:** Так.

**Ronaldo Dias:** a análise que é feita pela carbig data paraa vistoria do veículo e tudo mais. E a gente tá usando isso como argumento para poder cobrar, no caso de top, essa taxa que cobre os custos da operação, porque apesar de ser um top no fim do dia, talvez o custo de marketing é menor, mas o custo pro Lídio rodar na esteira e consultar as coisas, ele ainda continua existindo, né? Então ele ajuda a gente a cobrir essa parte do processo, tá? E aí precisa ser, não dá para não pode só mudar o label do do campo do contrato de tag para TC, tá? é um cálculo diferente e ele tem que tá explicitamente evidenciado de forma diferente em código para em caso de alguma auditoria. Nunca vi auditor querer ver código, mas se precisar a gente tá respaldado que de fato a gente tá fazendo uma cobrança diferente. Bom, então é isso, dando mais contextos aí.

**Guilherme Malinski:** Boa. O meu lado era só suas dúvidas aí. M.

**Ronaldo Dias:** Boa. Deixa eu aproveitar dúvida rápida também. Eh, acho que o Natan que tá puxando ali, Natã.

  
  

### **00:32:47**

  

**Ronaldo Dias:** O esquema que a gente tá trocando a ordem dos documentos ali pro pra é só pra nova esteira ou reflete pra antiga também?

**Renato Filippelli:** Так.

**Ronaldo Dias:** Porque eu acho que deve ser uma dor semelhante, né,

**Natan Rodrigues De Oliveira:** para todo mundo.

**Ronaldo Dias:** para todo mundo. Boa. Perfeito. ão boa. Porque eu acho que deve ser uma dor na antiga. Eh, só que sei lá, pro comercial ou pelo volume, a galera talvez não percebeu tanto quanto a gente percebeu aqui, tá? Mas perfeito. Então, boa. Valeu. Vale mandar no releases, tá? que eu vou marcar marcar a Gabi porque a Gabi tinha até me pingado para pingar vocês que ela achava que tinha oportunidade. Então vocês foram mais rápido que banho no frio aqui para fazer mudança. Legal mandar no releases e depois avisar ela. A chefe do Gui vai ficar feliz

**Natan Rodrigues De Oliveira:** Beleza, vamos

**Ronaldo Dias:** aí.

**Natan Rodrigues De Oliveira:** sim.

**Guilherme Malinski:** Eh, É, você tem mais algum ponto aí, Ronaldo?

**Ronaldo Dias:** Eu tinha um de trânsito que eu queria ver com você,

**Guilherme Malinski:** Pode falar aí.

**Ronaldo Dias:** mas aí não precisa prender a galera toda.

**Guilherme Malinski:** Fala aí,

**Ronaldo Dias:** Se você tiver em algum outro ponto de dele, eu espero pro final.

  
  

### **00:33:43**

  

**Guilherme Malinski:** mano. Tenho só outra dúvida. Natã, a gente tava falando do processo de distrato lá naquela tradou que a gente poderia só atualizar esse status para distrato. Eu não entendi o que que a gente precisaria discutir junto depois.

**Natan Rodrigues De Oliveira:** Não, não era só assim, se precisar, se for necessário, a gente pode colocar aqui uma um motivo que foi por distrato, né? Mas só se for necessário, tagão,

**Guilherme Malinski:** Tem impacto eu deixar essas assinaturas consideradas completas ali de um envelope e não fazer nada com

**Natan Rodrigues De Oliveira:** porque elas ainda vão estar em Contracts.

**Guilherme Malinski:** elas?

**Natan Rodrigues De Oliveira:** A gente não mandou elas pro banquinho, então tá tranquilo.

**Guilherme Malinski:** Não fica zoado para nenhum monitoramento nosso. Acho que é bom para métrica só que é o que é o que você falou, eu acho, né? a gente ter uma métrica ali para classificar ela como um distrato,

**Natan Rodrigues De Oliveira:** Exato.

**Guilherme Malinski:** para ter essa visão, né?

**Natan Rodrigues De Oliveira:** É que assim, eu, cara, eu eu gosto de bater bater o olho no banco e saber o que que tá acontecendo,

**Guilherme Malinski:** Tá?

**Natan Rodrigues De Oliveira:** entendeu?

  
  

### **00:34:38**

  

**Natan Rodrigues De Oliveira:** Então, se a gente cancela o contrato e as assinaturas ficam como signed, sei lá, eh, por acaso, se eu ver esse esse envelope como signed, eu vou ficar com dúvida, sabe? a gente vai ter que ir atrás para ver o que aconteceu.

**Guilherme Malinski:** Tá.

**Natan Rodrigues De Oliveira:** Então eu eu particularmente gosto disso,

**Guilherme Malinski:** Então,

**Natan Rodrigues De Oliveira:** de olhar no banco e já saber o que que tá acontecendo só pelos estatus, pelas informações ali.

**Guilherme Malinski:** perfeito. Eh, só para eu eh conectar isso com orquestração. Então, no momento que o cliente assinou esse contrato lá lá a partir dos steps, ele vai completar o step de signature completed lá e caso não fosse seguir para solicitar um desembolso lá no banquinho, eles teriam que chamar o nosso end point de cancelamento lá de contrato. E aí a gente identificaria que foi um processo de distrato, porque já teve uma assinatura,

**Natan Rodrigues De Oliveira:** ou até mesmo passar um um campo de motivo. Eu não sei se o nosso point permite isso.

**Guilherme Malinski:** porque eu, pelo que eu vi lá, o cliente vai solicitar esse processo de distrato.

**Natan Rodrigues De Oliveira:** Hum.

**Guilherme Malinski:** E esse distrato hoje é um e-mail que o que o comercial envia pro cliente, só para que ele fique ciente que a operação dele está sendo cancelada.

  
  

### **00:35:47**

  

**Guilherme Malinski:** E aí, nesse processo, eles, sei lá, vão apertar um botão lá na tela para, sei lá, automatizar o envio do e-mail, alguma coisa do tipo. Talvez a partir dali ele enviar alguma coisa para nós aqui também. Não sei, mas eu acho que é só para eu vou mapear com o Renan certinho porque a gente tá fazendo esse discovery,

**Natan Rodrigues De Oliveira:** aqui. Tranquilo.

**Guilherme Malinski:** mas fez sentido aqui, tá? para eu poder falar com

**Natan Rodrigues De Oliveira:** Não, de boa. É que, cara, eu eu acho que a gente tem algum algumas oportunidades de melhoria de até colocar auditoria aqui do nosso lado,

**Guilherme Malinski:** ele.

**Natan Rodrigues De Oliveira:** né? Então, pensando assim no longo prazo, seria interessante que o end point de cancelamento ele tivesse auditoria pra gente saber quem cancelou e também que a gente pudesse registrar um motivo pra gente saber o que que levou aquele contrato a ser cancelado só para ter aqui do nosso lado mesmo, entendeu? Acho que seria mais interessante a gente seguir assim,

**Guilherme Malinski:** Так.

**Natan Rodrigues De Oliveira:** mas se isso impactar alguma entrega para agora, beleza, a gente só cancela. Aqui do nosso lado, a gente meio que a taxa lá no no banco de dados.

  
  

### **00:36:44**

  

**Natan Rodrigues De Oliveira:** Eh, que se for cancelado quando já tava assinado, a gente sabe que foi distrato. E a gente pode evoluir isso no futuro,

**Guilherme Malinski:** Não, beleza.

**Renato Filippelli:** Mas por que que a gente tem que cancelar um contrato assinado?

**Natan Rodrigues De Oliveira:** tá?

**Guilherme Malinski:** É o que o é que eu tô falando com o Nat Renato que

**Renato Filippelli:** Não, mas assim,

**Guilherme Malinski:** é

**Renato Filippelli:** porque o que vai ser cancelado é o processo ali em low, né?

**Guilherme Malinski:** isso,

**Renato Filippelli:** contrato já já finalizou o o status dele.

**Guilherme Malinski:** isso, isso.

**Natan Rodrigues De Oliveira:** Lu,

**Guilherme Malinski:** E aí nem com a

**Natan Rodrigues De Oliveira:** Lu, acho que não, né? Porque é um contrato.

**Guilherme Malinski:** cli é é só para

**Natan Rodrigues De Oliveira:** É.

**Guilherme Malinski:** controle interno, tá? Não, a Clixi não tem nada para isso também. Eu falei com eles ontem por e-mail, eles só fazem a gestão lá de assinatura. Uma vez que o contrato tá assinado, eles não não cuidam de processo de distrato, né, que é invalidar as assinaturas. Aí tem que ser com o jurídico interno do da Creditas mesmo, que é o que já existe, mas é só para controle interno, tá?

  
  

### **00:37:36**

  

**Guilherme Malinski:** Para não ficar os envelopes assinados sem sem status ali do que que rolou com ele, né? Não sei se por isso que eu tô levantando.

**Renato Filippelli:** É que é porque o contrato tá assinado.

**Guilherme Malinski:** Não sei se tem necessidade, entendeu? Mas não seguiu, entendeu? Ele morreu aqui, não foi pra frente.

**Ronaldo Dias:** Como que a gente sinaliza que essa operação não seguiu?

**Guilherme Malinski:** Será que a gente precisa válido?

**Ronaldo Dias:** que esse contrato não é um contrato válido,

**Guilherme Malinski:** Sei lá, não vai pra frente.

**Ronaldo Dias:** mas foi destratado,

**Guilherme Malinski:** É isso.

**Ronaldo Dias:** né? não fez contato foi destratado.

**Guilherme Malinski:** É isso aí. Então é só para controle interno, vê o que, vê se faz sentido, sabe? A gente ter isso aqui, porque eu não sei, eu juro que eu não faço ideia, porque o ajuste lá é até melhor pensando em esteira que eles vão fazer em orquestração, que não vai gerar o contrato antes dele ver o resumo completinho ali do que que ele quer contratar. Só se, cara, ele gerou lá, viu o tanto que vai descontar do IQ e ele falou que, cara, eu não quero, aí vai ficar nesse cenário, entendeu?

  
  

### **00:38:29**

  

**Guilherme Malinski:** Que ele assinou e ele não quer seguir. Mas é só para controle interno, mas não tem não tem esforço, tá? O Rena também levantou esse esse ponto ali que não tem só é um débito técnico, pode ficar pra gente olhar com mais carinho depois, mas não tem impacto, tá boa?

**Natan Rodrigues De Oliveira:** Всё.

**Guilherme Malinski:** Só tudo isso. Pô, se quiser aí, Ronaldo, eu fico aí contigo. Mas já fala

**Ronaldo Dias:** Ah, o meu é meu é rapidão.

**Guilherme Malinski:** então.

**Ronaldo Dias:** Eu só vou só ia perguntar do da certa se a gente já aumentou volometria, como é que tá indo. Eu ero mais um f disso

**Guilherme Malinski:** Boa. Eh, o da certa,

**Ronaldo Dias:** aí.

**Guilherme Malinski:** a gente já terminou as telas lá da certa, né? O Luiz até postou no canal. Tem dois pontos que bloqueiam a certa, que para ela fazer uma validação de fraude. Uma é a política não tá pronta de documentoscopia dar certa ainda. O time de fraude não conseguiu priorizar ela duas semanas atrás. Eu acho que vai já tá sendo puxada, mas não foi finalizada ainda. E o outro é uma atividade que a gente chama ela de separar orquestração por domínio, que é uma vez que eu chamo a biometria da Cerasa e a cerasa não tá disponível, eu vou mandar para único.

  
  

### **00:39:44**

  

**Guilherme Malinski:** Só que nesse fluxo eu já inviabilizo o processo como um todo. Eu já vou entender que a cerosa não tá disponível nem na documentoscopia. Então a gente vai ajustar isso. Isso invalida lá o processo da certa. Por exemplo, se eu vi que no momento que eu tô chamando a certa, já nem carregou ali a experiência deles ali, eu já não vou conseguir exibir mais nada, sabe? Desse processo

**Ronaldo Dias:** Mas eu tinha entendido se a gente tinha ligado uma parte da certa já.

**Guilherme Malinski:** ali.

**Ronaldo Dias:** Eu acho que era parte do da validação em si.

**Guilherme Malinski:** Dá experiência. Só eu acho que é só experiência,

**Ronaldo Dias:** Foi só a experiência.

**Guilherme Malinski:** tá? Eu vou até validar aqui com o Luiz.

**Ronaldo Dias:** A validação ainda é com SDK,

**Guilherme Malinski:** Eh,

**Ronaldo Dias:** com SDK Serasa. Desculpa,

**Guilherme Malinski:** é que isso isso isso isso

**Ronaldo Dias:** é que eu acho que o front, o front é o nosso novo. E a validação ainda de Serasa.

**Guilherme Malinski:** isso

**Ronaldo Dias:** A validação Serasa no backend eu acho que não é tão ruim.

**Guilherme Malinski:** isso.

**Ronaldo Dias:** Eh, pelos ela recusa pouco hoje, mas a em tela acaba que tem um drop grande.

  
  

### **00:40:34**

  

**Guilherme Malinski:** Uhum.

**Ronaldo Dias:** Aí eu só queria saber se que a gente chegou ajustar o share, se a gente tá conseguindo ver alguma mudança no no componente, porque se eu consigo ver a conversão da tela e quantas pessoas fizeram ali o envio do documento, mas eu não sei qual que é o share que a gente tá hoje, se tá 10%, se tá 50%. Não sei se você tem, você sabe como é que tá o percentual de do fronto com front Serasa.

**Guilherme Malinski:** Cara, eu acho que a gente não ligou, tá? Ô Ronaldo,

**Ronaldo Dias:** Não ligou.

**Guilherme Malinski:** não,

**Ronaldo Dias:** Ah,

**Guilherme Malinski:** eu acho que não. Vou, tô até perguntando aqui pro time,

**Ronaldo Dias:** tá.

**Guilherme Malinski:** eu vou mandar ali no canal, mas eu acho que a gente não ligou, tá? Eu vou mandar ali, aí eu te marco assim que eles responderem na trade. Mas se vocês quiserem a gente pode ligar, tá? É que eu não não o Henrique não falou nada comigo de ligar já, então acho que a gente não ligou mesmo.

**Ronaldo Dias:** Então, porque eu acho que eu acho,

**Guilherme Malinski:** Mas se quiser a gente pode falar.

**Ronaldo Dias:** eu vi a mensagem do Luiz, eu fiquei eu tinha entendido esse ponto lá no

  
  

### **00:41:30**

  

**Guilherme Malinski:** Deixa eu ver

**Ronaldo Dias:** Releases.

**Guilherme Malinski:** aqui.

**Ronaldo Dias:** Ele fala documentoscopia novo STK CAF para contingência em gestão de documentos.

**Guilherme Malinski:** É iniciar com lots, mas acho que ele não acho que não ligamos ainda não.

**Ronaldo Dias:** Ah,

**Guilherme Malinski:** Acho que a gente pode definir,

**Ronaldo Dias:** tá.

**Guilherme Malinski:** tá? E aí a gente usa a experi, tá? de liberar a experiência para ser feita com a certa, mas a gente vai precisar subir o ajuste para chamar a Serasa para validar. Eu vou mandar lá no canal só para garantir, mas é isso mesmo, tá? Ó, aqui é o fallback automático, evolução do orquestrador para roteamento entre providers, que é isso aí, ó, que ele falou que é os próximos passos ali, ó, na tradas diferentes de fornecedores, mas pedir validações por outros, né?

**Ronaldo Dias:** Entendi.

**Guilherme Malinski:** Tá, mas eu vou confirmar ali certinho, te marco no canal, a gente já pode combinar esse próximo passo de lote aí, tá? Se vocês quiserem 10,

**Ronaldo Dias:** Boa.

**Guilherme Malinski:** enfim, a gente vai organizando lá.

**Ronaldo Dias:** Não, belê, porque vi de documento é etapa tritada aqui da jornada. Então,

  
  

### **00:42:37**

  

**Guilherme Malinski:** Pior que é

**Ronaldo Dias:** mas foi foi bom a gente ter adicionado opções ali e da Você participou da última reunião com a

**Guilherme Malinski:** mesmo

**Ronaldo Dias:** com a galera do Serasa que o Vitinho deu uma deu uma uma paulada

**Guilherme Malinski:** não, cara. Ele não,

**Ronaldo Dias:** neles?

**Guilherme Malinski:** ele não foi que di essa reunião, só para eu ver

**Ronaldo Dias:** Putz,

**Guilherme Malinski:** aqui.

**Ronaldo Dias:** que dia que foi esse papo aí?

**Guilherme Malinski:** Cara, eu acho que eu não tô em nenhuma da Serasa.

**Ronaldo Dias:** Ah,

**Guilherme Malinski:** O Vitinho não me coloca nelas. Se eu pedir para ele me pôr, ele me pôs um tempo, eu entrei em algumas, ele me removeu depois, então eu não entro em

**Ronaldo Dias:** bom, mas o Bitinho deu uma carcada neles, falou assim:

**Guilherme Malinski:** nenhum.

**Ronaldo Dias:** "Ah, estamos ligando um um concorrente e para até para levar os pontos do é que talvez veio pelo escopo de components, tá? componentes fez um uma análise toda ali da tela de eh envio de

**Guilherme Malinski:** Uhum.

**Ronaldo Dias:** documento para usabilidade mesmo, tá? E aí eles marcaram uma reunião para entender mais detalhe e o Vitinho deu uma atravessada neles eles vieram:"Ah, não, mas ajuda a gente a trazer a número, volume pra gente conseguir emplacar isso aqui dentro".

  
  

### **00:43:41**

  

**Ronaldo Dias:** Aí Vitinho falou:"Não, a gente tá ligando o concorrente aqui e o que converter melhor a gente vai usar". Aí a galera já deu uma desesperada, o customer sucesso já veio falar comigo, botei um papo mais técnico, já bolaram um plano do lado deles lá, eles estão se mexendo, tá? Eu vou ter um papo, vai ser com o pessoal mais técnico, então não sei nem o eles querem apresentar o plano deles de evolução da da ferramenta, posso te colocar também,

**Guilherme Malinski:** Aham.

**Ronaldo Dias:** tá? Eu coloquei o o Henrique, mas eu te adiciono também.

**Guilherme Malinski:** Não pode me pôr, por favor, que daí é legal pra gente acompanhar lá porque até ele sobem algumas atualizações no SDK lá que a gente às vezes nem acaba nem acompanhando e piora muito a esteira, piora muito o

**Ronaldo Dias:** Esse é um ponto que eu que eu queria reclamar com eles, tá?

**Guilherme Malinski:** fluxo.

**Ronaldo Dias:** Eu vou levar para esse papo. Eles não podem eh subir uma versão nova do STK que quebre anterior.

**Guilherme Malinski:** Exato. Tem que ser sempre melhor do que a outra.

**Ronaldo Dias:** Eh,

**Guilherme Malinski:** Não, senão não

**Ronaldo Dias:** não, não é nem tipo de uma ser melhor que a outra.

  
  

### **00:44:33**

  

**Guilherme Malinski:** funciona.

**Ronaldo Dias:** É que às vezes eles eles sobem alguma coisa, eles dão, eles fazem um force update sem avisar a gente que é um force update,

**Guilherme Malinski:** Sim,

**Ronaldo Dias:** sabe? tipo aplicativo de celular,

**Guilherme Malinski:** sim.

**Ronaldo Dias:** tipo que você às vezes você abre ele se é obrigado a atualizar.

**Guilherme Malinski:** Já tá atualizando. Às vezes você nem vê,

**Ronaldo Dias:** É, então,

**Guilherme Malinski:** né?

**Ronaldo Dias:** mas ou você faz essa forma, você beleza, eu fiz uma mudança, ela é drástica, não tem retrocompatibilidade, você tem que atualizar. Perfeito. Agora, se eu lancei uma versão nova, a antiga tem que continuar funcionando, não pode parar de funcionar.

**Guilherme Malinski:** É verdade.

**Ronaldo Dias:** E o que acontece às vezes que a gente pega é que a antiga para de funcionar e a gente tem que pegar uma nova, só que eles não avisam.

**Guilherme Malinski:** Uhum.

**Ronaldo Dias:** Eh, aí é uma relação zoada, né? Não, não funciona isso na tecnologia,

**Guilherme Malinski:** É,

**Ronaldo Dias:** né?

**Guilherme Malinski:** é,

**Ronaldo Dias:** Vai ter o cliente,

**Guilherme Malinski:** fica muito ruim.

**Ronaldo Dias:** a gente tá com time até que consegue atualizar, mas vão ter cenários que o cliente não vai atualizar.

  
  

### **00:45:18**

  

**Guilherme Malinski:** Uhum.

**Ronaldo Dias:** Você não tem capacity para absorver aquela mudança no curto prazo, sabe? Então é isso que eu vou dar umas cutucadas neles ali também.

**Guilherme Malinski:** Uhum. É, e se tudo der certo e a certa for muito boa, eles eles são bem parceiros da gente, cara. A gente segue só com a certa mesmo aí, dependendo do fluxo.

**Ronaldo Dias:** É,

**Guilherme Malinski:** Bom que as telas são todas nossas da experiência.

**Ronaldo Dias:** eu acho que isso tem de melhorar muito,

**Guilherme Malinski:** Se ficar alguma coisa ruim, é, então, se alguma coisa ficar ruim,

**Ronaldo Dias:** cara.

**Guilherme Malinski:** o cliente não tá entendendo, é a gente que altera rapidinho, a gente sobe um ajuste acompanha do nosso lado. f\*\*\* que a Serasa tudo é deles, inclusive o pil de documento. Então isso é horrível. Isso é

**Ronaldo Dias:** Eh, cara, o, se você for ver, tipo,

**Guilherme Malinski:** muito

**Ronaldo Dias:** a conversão nossa de renda, residência é altíssima na coleta, beleza? É um momento depois da esteira, é diferente, mas, cara,

**Guilherme Malinski:** sim.

**Ronaldo Dias:** a galera envia muito, muito, é muito alto por ser um documento ainda,

**Guilherme Malinski:** Uhum.

  
  

### **00:46:03**

  

**Ronaldo Dias:** tipo, beleza, envia errado às vezes e a gente tem que ficar repetindo várias vezes,

**Guilherme Malinski:** Certo.

**Ronaldo Dias:** mas a galera envia. Agora o de documento de identidade é a conversão historicamente mais baixa. Então era para ser cara a

**Guilherme Malinski:** E era para ser o mais fácil ainda do que uma renda, uma residência.

**Ronaldo Dias:** CNH RG todo mundo tá na mão,

**Guilherme Malinski:** Tá na mão pertinho.

**Ronaldo Dias:** né? Agora, pum, o lerite cara, você tem que caçar ali pro negócio para pegar, né? Para quem tem o lerite, para quem não tem, é o negócio mais enroscado ainda de pegar,

**Guilherme Malinski:** Verdade.

**Ronaldo Dias:** né? Quem tem renda instável é mais chato ainda. E a galera envia. Agora o de identidade que deveria ser simples, os usuários têm dificuldade de subir ou não enviá não sei o motivo exato, né? Mas bom, mano, deixa eu te liberar o almoço

**Guilherme Malinski:** Top. Eu tô mandando aqui,

**Ronaldo Dias:** aí.

**Guilherme Malinski:** tô terminando de mandar mensagem. Já vou mandar lá no canal e aí eu te marco, tá?

**Ronaldo Dias:** Boa.

**Guilherme Malinski:** para a gente

**Ronaldo Dias:** Porque eu tinha eu tinha entendido que já tava, mas sem problema você não tá também.

**Guilherme Malinski:** definir.

**Ronaldo Dias:** Eu só tava empolgado porque se já tava já tava querendo saber se tava indo bem ou não.

**Guilherme Malinski:** Top.

**Ronaldo Dias:** Valeu,

**Guilherme Malinski:** Fechou,

**Ronaldo Dias:** mano.

**Guilherme Malinski:** mano. Valeu.

**Ronaldo Dias:** Bom almoço aí.

**Guilherme Malinski:** Tamo junto, viu? Para você também.

**Ronaldo Dias:** Falou.

**Guilherme Malinski:** Valeu,

**Ronaldo Dias:** Ciao. Ciao.

  
  

### **A transcrição foi encerrada após 00:47:03**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr