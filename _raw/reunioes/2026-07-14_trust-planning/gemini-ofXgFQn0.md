# **ð Observações**  

 jul. 14, 2026

## **\[Trust\] Planning**

convidado [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [\[Trust\] Planning](https://calendar.google.com/calendar/event?eid=NnRkamxrb3JwczBzaWkybTNpamEwcG84ZmggZ3VpbGhlcm1lLm1hbGluc2tpQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1OVZmDbCq_c-_AqT1azU3bw6n2VGwgZVOJEuofXgFQn0/edit?usp=drive_web&tab=t.rzi1p09f8pi8) 

  
  

### **Resumo**

A equipe definiu a arquitetura de documentoscopia e o fluxo de captura via SDK com integrações backoffice.  
  
**Arquitetura e fluxo técnico**  
Foi definido o uso de SDK para captura de imagens manuais e a estratégia de migração para o modelo manager. A equipe manterá controle total das interfaces e fluxos de navegação.  
  
**Processos de interface e validação**  
Decidiu-se que a captura de fotos será disparada manualmente pelo usuário para garantir qualidade. O time padronizará telas de sucesso e focará no fluxo de upload para desktop.  
  
**Organização das entregas**  
As demandas foram divididas em 3 épicos distintos envolvendo backend, front-end e backoffice. O trabalho será paralelizado conforme a validação técnica das dependências de cada componente.

  
  

### **Próximas etapas**

  - \[Guilherme Malinski\] Consultar Henrique: Conversar com Henrique sobre a viabilidade do modelo inner source. Avaliar se essa abordagem facilita a integração sem impactar os prazos de entrega.
  - \[Guilherme Malinski\] Detalhar Fluxos: Especificar os fluxos esperados no epico do Figma. Atualizar os detalhes conforme discutido na reuniao.
  - \[Guilherme Malinski\] Solicitar correcoes de design: Pedir a Erica para ajustar as informacoes incorretas no Figma relacionadas ao upload de arquivos. Garantir que o fluxo documentado corresponda ao planejado.
  - \[Guilherme Malinski\] Definir icone de sucesso: Confirmar com a lideranca qual icone deve ser utilizado na tela de sucesso. Padronizar a interface conforme as recomendacoes.
  - \[Guilherme Malinski\] Ajustar mensagens desktop: Alterar a mensagem informativa na tela de envio de documento para desktop. Garantir clareza sobre os formatos de arquivo aceitos.
  - \[Guilherme Malinski\] Alinhar evolucao com Erica: Reunir com Erica na proxima semana para revisar a evolucao da tela de upload para desktop. Discutir a inclusao de novos formatos de documento conforme necessario.
  - \[Gustavo Akira Uekita\] Validar SDK: Confirmar se o SDK exige a seleção do tipo de documento antes da captura. Validar se a seleção prévia é estritamente necessária para o funcionamento da documentoscopia.
  - \[Guilherme Malinski\] Definir fluxo documento: Verificar com Rafa ou Erica a necessidade de adicionar uma tela ou componente select para identificar o tipo de documento. Definir a melhor abordagem de design caso a confirmação seja obrigatória.
  - \[The group\] Ajustar pendências renda: Implementar os motivos de pendência específicos para renda fixa e variável dentro do modal. Atualizar o select de pendências do backoffice para permitir essa diferenciação.
  - \[The group\] Implementar salvamento renda: Configurar a lógica de salvamento da renda confirmada na API e no PSO. Garantir que o campo seja editável enquanto a tarefa não for aprovada.
  - \[Guilherme Malinski\] Compartilhar épicos: Disponibilizar os três épicos de trabalho no canal do time. Compartilhar as tarefas relacionadas ao backoffice, back end e telas de documentoscopia.
  - \[Guilherme Malinski\] Mapear OCR: Mapear os requisitos de OCR com Henrique. Identificar se a implementação pode ser realizada em paralelo às demais tarefas.
  - \[Guilherme Malinski\] Verificar Innersource: Verificar com o time de benefícios a implementação do Innersource. Confirmar os detalhes desse fluxo para integrar a jornada.

  
  

### **Detalhes**

  - **Integração e Revisão de Código (InnerSource)**: Guilherme Malinski planeja discutir com Henrique a viabilidade de utilizar o modelo de InnerSource para a revisão de solicitações de alteração (PRs) e testes. O objetivo é evitar que a equipe fique indefinidamente dependente de terceiros, considerando os desafios técnicos de verificar conflitos de bibliotecas e versões do React.
  - **Estratégia de Documentoscopia**: Gustavo Akira Uekita esclareceu que a empresa possui duas frentes de documentoscopia: a "digital" e a "manager". Atualmente, apenas o time de "Benefícios" utiliza a versão digital, mas existem preocupações do time de fraude quanto à segurança dessa opção. A migração para a solução "manager" foi discutida como uma forma de padronizar políticas de segurança e melhorar a qualidade da entrega ([00:02:35](https://docs.google.com/document/d/1OVZmDbCq_c-_AqT1azU3bw6n2VGwgZVOJEuofXgFQn0/edit?ouid=108913238464406425154#heading=h.1ep9hf260cgr)).
  - **Uso do SDK e Interface**: Foi definido que a equipe manterá o controle sobre as telas do produto, mas utilizará o SDK para a captura de imagens de documentos físicos via câmera. O SDK será responsável apenas pela tela de captura, enquanto o restante do fluxo será desenvolvido pela própria equipe ([00:05:46](https://docs.google.com/document/d/1OVZmDbCq_c-_AqT1azU3bw6n2VGwgZVOJEuofXgFQn0/edit?ouid=108913238464406425154#heading=h.qpnby85nupul)) ([00:15:17](https://docs.google.com/document/d/1OVZmDbCq_c-_AqT1azU3bw6n2VGwgZVOJEuofXgFQn0/edit?ouid=108913238464406425154#heading=h.kadeqww6vnr3)).
  - **Desenvolvimento de Backend**: Guilherme Malinski confirmou que o backend será desenvolvido utilizando um épico já existente que foi previamente aproveitado para o mapeamento de concorrentes. Será criada uma nova tarefa (spike) para finalizar o desenvolvimento, incluindo o orquestrador e as novas funcionalidades necessárias para o fornecedor "Certa" ([00:06:40](https://docs.google.com/document/d/1OVZmDbCq_c-_AqT1azU3bw6n2VGwgZVOJEuofXgFQn0/edit?ouid=108913238464406425154#heading=h.2kiniqctu9xx)) ([00:15:59](https://docs.google.com/document/d/1OVZmDbCq_c-_AqT1azU3bw6n2VGwgZVOJEuofXgFQn0/edit?ouid=108913238464406425154#heading=h.hixdmyz70a1q)).
  - **Fluxo de Interface e Permissões de Câmera**: A equipe planeja desenhar telas que identifiquem a recusa de permissão da câmera pelo usuário. Em caso de bloqueio, o fluxo deve redirecionar o cliente para a tela de configurações do navegador. O grupo discutiu a possibilidade de registrar essas recusas como métricas de negócio através de ferramentas como Segment ou DataDog ([00:07:32](https://docs.google.com/document/d/1OVZmDbCq_c-_AqT1azU3bw6n2VGwgZVOJEuofXgFQn0/edit?ouid=108913238464406425154#heading=h.9tvfo6k2mln5)).
  - **Processo de Captura de Imagens**: Ficou decidido que a captura de fotos do documento será disparada manualmente pelo usuário, em vez de ser automática. Essa decisão visa mitigar problemas de corte de imagem e falta de nitidez relatados em experiências anteriores. O SDK exibirá orientações claras para que o usuário capture a frente do documento ([00:11:07](https://docs.google.com/document/d/1OVZmDbCq_c-_AqT1azU3bw6n2VGwgZVOJEuofXgFQn0/edit?ouid=108913238464406425154#heading=h.5ohiq21voj25)).
  - **Navegação no Fluxo**: O grupo discutiu a ausência de um botão de "voltar" nas telas atuais. Apesar da sugestão de incluir uma opção de navegação, a equipe decidiu não implementá-la nesta versão inicial para manter a simplicidade, tratando a possibilidade de voltar como uma evolução futura, caso a necessidade dos usuários seja confirmada ([00:12:59](https://docs.google.com/document/d/1OVZmDbCq_c-_AqT1azU3bw6n2VGwgZVOJEuofXgFQn0/edit?ouid=108913238464406425154#heading=h.vnegolvhwj08)).
  - **Validação e Processamento de Imagens**: Guilherme Malinski mencionou a inclusão de uma tela de carregamento (loading) caso seja necessário rodar o OCR nos documentos enviados. Contudo, levantou-se a possibilidade de que o OCR não seja necessário para todos os campos, podendo ser executado em segundo plano sem impactar a jornada do usuário ([00:16:52](https://docs.google.com/document/d/1OVZmDbCq_c-_AqT1azU3bw6n2VGwgZVOJEuofXgFQn0/edit?ouid=108913238464406425154#heading=h.satuso4ofig1)).
  - **Padronização de Telas de Sucesso**: O time busca padronizar as telas de sucesso para todas as jornadas (documentoscopia, biometria, renda e residência). Guilherme Malinski está validando com Rafa, a líder da Érica, qual ícone deve ser utilizado para garantir a consistência do design, pendência que deve ser resolvida até o fim do dia ([00:18:37](https://docs.google.com/document/d/1OVZmDbCq_c-_AqT1azU3bw6n2VGwgZVOJEuofXgFQn0/edit?ouid=108913238464406425154#heading=h.bht7r0b9at0n)).
  - **Experiência em Desktop e Upload de Arquivos**: Foi discutida a experiência em desktop, onde a captura por câmera foi considerada ineficiente. A equipe prefere focar em um fluxo de upload de documentos (PDFs), buscando alinhar a comunicação entre as jornadas mobile e desktop. Ajustes nos textos de orientação serão feitos com o retorno de Érica ([00:22:15](https://docs.google.com/document/d/1OVZmDbCq_c-_AqT1azU3bw6n2VGwgZVOJEuofXgFQn0/edit?ouid=108913238464406425154#heading=h.8097qqsws6n9)).
  - **Seleção do Tipo de Documento**: Um ponto crítico levantado por Gustavo Akira Uekita é a necessidade de confirmar se o SDK exige que o usuário selecione o tipo de documento (RG, CNH, SIM) antes de abrir a câmera. Se essa validação prévia for mandatória pelo SDK, a equipe precisará incluir uma nova tela ou um campo de seleção (select) no fluxo, ponto que será verificado tecnicamente na próxima semana ([00:28:54](https://docs.google.com/document/d/1OVZmDbCq_c-_AqT1azU3bw6n2VGwgZVOJEuofXgFQn0/edit?ouid=108913238464406425154#heading=h.tgqtbx9z1tzi)).
  - **Implementação no Backoffice**: Guilherme Malinski detalhou a necessidade de realizar ajustes no backoffice para a validação de renda. O trabalho envolve permitir que o analista distinga pendências de renda fixa e variável dentro de um seletor e criar um card para a confirmação de valores de renda, que serão salvos tanto na aplicação quanto no sistema PSO ([00:34:45](https://docs.google.com/document/d/1OVZmDbCq_c-_AqT1azU3bw6n2VGwgZVOJEuofXgFQn0/edit?ouid=108913238464406425154#heading=h.c7bly3pdkef7)).
  - **Organização das Próximas Entregas**: Guilherme Malinski organizará as demandas em três épicos separados: backend da solução de documentoscopia, telas do front-end e ajustes de backoffice. A equipe poderá paralelizar essas tarefas, com a ressalva de aguardar a validação de pontos específicos com Érica e Henrique, mantendo a cadência de trabalho conforme a disponibilidade de cada desenvolvedor ([00:38:51](https://docs.google.com/document/d/1OVZmDbCq_c-_AqT1azU3bw6n2VGwgZVOJEuofXgFQn0/edit?ouid=108913238464406425154#heading=h.8k8o76sv4mz)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=xr4Rc6advkB_kJiVHhvIDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 14, 2026

## **\[Trust\] Planning - Transcrição**

### **00:00:00**

  

**Luiz Morais:** tem mais contexto do que eu, mas eu acho que o desafio maior seria para teste mesmo, porque para mandar o Windows Source do PR é muito tranquilo. Agora pra gente testar, a gente conhecer o fluxo dele,

**Gustavo Akira Uekita:** S.

**Luiz Morais:** a gente conhecer entrar no caso de uso dele, aí que seria bom que eles fizessem pra gente não ter que lidar com

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** isso.

**Gustavo Akira Uekita:** mas aí a gente pode fazer o inersor se a gente indefinidamente a gente seria dependente deles de qualquer forma. Então,

**Guilherme Malinski:** para provar o PR,

**Gustavo Akira Uekita:** a gente poderia pedir para eles pedir para eles testarem ao mesmo tempo,

**Guilherme Malinski:** né?

**Luiz Morais:** Uhum.

**Gustavo Akira Uekita:** né? Então eles iam se reservar um tempo para fazer esses testes, mas a a verificação do PR. Então para mim faz sentido sim a gente fazer os ner source desde que a gente tem um tempo para analizar antes também porque a gente não sabe que versão do react tá se vai ter algum tipo de conflito de biblioteca

**Luiz Morais:** É, é.

**Gustavo Akira Uekita:** e isso isso implicaria em mais tempo, né? por causa que a gente teria que fazer

**Guilherme Malinski:** Tá.

  
  

### **00:00:50**

  

**Luiz Morais:** E como eles são e tem e pode ter esses riscos aí,

**Gustavo Akira Uekita:** resolver.

**Luiz Morais:** eu acredito que faria mais sentido pedir para eles mesmos fazerem esse P,

**Guilherme Malinski:** É,

**Luiz Morais:** entendeu?

**Guilherme Malinski:** eu só acho que não vai dar porque eles não vão conseguir priorizar para subir o ajuste, eu acho, tá?

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** Porque eh eu eu não tinha essa visão ainda antes de começar aquela PI Planning lá e aí a galera não mapeou esforço nenhum para a gente para utilizar isso,

**Thiago Lobo Da Silva:** Sì.

**Guilherme Malinski:** né? Então, por isso que eu tô tentando prever o esforço para cá,

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** pra gente poder disponibilizar o benefício das telas para lá. Eh, eu acho que isso daí, como a gente só vai puxar as telas um pouquinho depois que a gente finalizar o back end ali, eh, eu consigo chamar o Henrique para ver, tá? Se a gente faz igual a gente fez com a Único, que eu acho que eu não concordo, mas se for o caminho mais fácil ali para depois eles se adaptarem com calma, né, para olhar pros mono monoidits que a gente fez, aí a gente faz nos dois lugares igual a gente fez paraa biometria,

  
  

### **00:01:43**

  

**Thiago Lobo Da Silva:** S

**Guilherme Malinski:** por mais que vai aumentar o prazo de entrega. Eh, se o Henrique concordar que é melhor assim a gente fazer um inersce, aí eu vejo se eles apoiam a gente no inersce lá para revisão de PR, teste e aí a gente faz o fluxo lá.

**Gustavo Akira Uekita:** У

**Guilherme Malinski:** Eu entendo que o Luiz comenta porque eles são owners do produto, eles têm bem mais conhecimento lá, não vai impactar a esteira se eles

**Luiz Morais:** principalmente paraa questão de de de conflito de dependência,

**Guilherme Malinski:** mexerem.

**Luiz Morais:** ter que atualizar versões e ter que fazer um teste de regressão para ver se teve impacto em outras features,

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** entendeu?

**Gustavo Akira Uekita:** mas eu também entendo o lado do se eles falarem que eles não têm esforço por causa

**Luiz Morais:** É,

**Guilherme Malinski:** É,

**Gustavo Akira Uekita:** que não não foi planejado junto também.

**Luiz Morais:** aí a gente falar

**Guilherme Malinski:** tá,

**Gustavo Akira Uekita:** Então é entendível dos dois lados.

**Luiz Morais:** Eh

**Guilherme Malinski:** mas aí eu falo com o Henrique, tá? Só pra gente ver uma melhor alternativa. Mas daí não trava o back end, pelo que eu entendi, o back end vai ser o mesmo, independente do que a gente definir.

  
  

### **00:02:35**

  

**Guilherme Malinski:** Beleza? Boa,

**Gustavo Akira Uekita:** Uhum. Ah,

**Guilherme Malinski:** maravilha.

**Gustavo Akira Uekita:** só lembrando que a gente tá fazendo modificações para documentoscopia manager, tá, pessoal? Então, documentoscopia digital, tecnicamente a gente não tem nenhum segundo fornecedor, tá bom?

**Thiago Lobo Da Silva:** Beleza.

**Gustavo Akira Uekita:** que são coisas.

**Guilherme Malinski:** Desculpa. Fala de novo,

**Luiz Morais:** M.

**Gustavo Akira Uekita:** H, a gente tem duas dois tipos de documentos de copias principais, tá?

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** Documentos de copias digital e a gente não tem o segundo fornecedor para

**Guilherme Malinski:** Digital e a manager.

**Gustavo Akira Uekita:** digital,

**Guilherme Malinski:** Ah, tá beleza.

**Gustavo Akira Uekita:** a gente só tem para manager. Então, se benefícios, por exemplo,

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** quisesse se beneficiar desse novo dess desse novo fornecedor, eles teriam que utilizar a manager, não a digital.

**Guilherme Malinski:** Hoje ele só usando digital.

**Gustavo Akira Uekita:** Hoje el só usam a digital por uma questão de produto, né? até estava test o Lurian tava testando se a manager ia dar certo lá no fluxo de benefícios, alguma coisa nesse sentido.

  
  

### **00:03:34**

  

**Gustavo Akira Uekita:** Eu lembro que isso estava sendo conversado há um tempo atrás, mas não sei como tá sendo hoje o planejamento. Ja.

**Guilherme Malinski:** Tá, só deixa eu anotar isso aí que você falou que você é importante.

**Luiz Morais:** É um uma coisa uma demanda aí poderia ser tentar encontrar esse fornecedor aí para digital, né? Tá coberto

**Gustavo Akira Uekita:** E, é que o time de fraude,

**Luiz Morais:** também.

**Gustavo Akira Uekita:** ele não gosta da parte da documento de copia digital por uma série de questões. Eles já justificaram com provas de documentos tirado foto, fotocópia, etc, que passaram na digital, além de um monte de de outras questões de problema de segurança, né? Se vamos pensar bem isso,

**Luiz Morais:** Só a única que tá usando a digital hoje ou desculpe só a benefícios

**Gustavo Akira Uekita:** só só benefícios, só benefícios no fluxo

**Luiz Morais:** seria faria mais sentido benefícios migrar para manager não.

**Gustavo Akira Uekita:** de

**Luiz Morais:** A gente não tem ficar mantendo isso aí só para benefícios.

**Gustavo Akira Uekita:** Sim, sim. Isso é uma, isso é uma das questões que eu a gente levantou,

**Luiz Morais:** que consegue a gente entregar

**Gustavo Akira Uekita:** né? A gente levantou isso há um tempo atrás.

  
  

### **00:04:50**

  

**Guilherme Malinski:** Так.

**Luiz Morais:** mais qualidade, né? A gente concentrar em um em uma solução só e aí conseguir entregar mais

**Gustavo Akira Uekita:** Sim, além de benefícios,

**Luiz Morais:** qualidade.

**Gustavo Akira Uekita:** né, de segurança, questão de ã padronização de políticas, né,

**Luiz Morais:** É.

**Gustavo Akira Uekita:** fica bem melhor. Só questão

**Luiz Morais:** E no caso a gente teria que ter o nosso front.

**Gustavo Akira Uekita:** deudo.

**Luiz Morais:** Se eles usassem captura com nosso fronte, as telas seriam a gente mesmo que criaria,

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** sim. a gente vai ter que criar essas telas de qualquer forma,

**Luiz Morais:** E e aí aí e aí a gente tinha total controle na interface,

**Gustavo Akira Uekita:** mas

**Luiz Morais:** acabaria com essa questão de ah essa tela é do Serasa aí não pode mexer. Muitas vantagens.

**Gustavo Akira Uekita:** mas a gente ainda teria serosa de documentos copia manager por causa que querendo

**Luiz Morais:** É, mas ele é back, né?

**Gustavo Akira Uekita:** ou não tem é o front teria ainda os STS,

**Luiz Morais:** não envolvirei. Mas

**Gustavo Akira Uekita:** né,

**Luiz Morais:** pronto.

**Gustavo Akira Uekita:** que seria tanto STK pros documentos estruturados, documentos tratos.

  
  

### **00:05:46**

  

**Gustavo Akira Uekita:** Não tem jeito, galera. A gente vai ter que ter os o SDK por causa que a gente permite tirar foto e aí tirar foto identificação.

**Luiz Morais:** Ah, só esse aí da foto, né?

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Mas o upload a gente conseguiria?

**Gustavo Akira Uekita:** Ja. em si, a gente poderia sim substituir, mas aí teremos que pensar outro fluxo pra gente ter essas possibilidades. No momento, eu acho bem eh bem difícil. É, seria uma modificação bem grande até, mas é uma boa uma boa questão pro futuro e pra gente ir tirando cada vez mais coisas para usar de qu deixar só a foto com eles,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** por exemplo.

**Luiz Morais:** e a gente reduzir nossas limitações também.

**Guilherme Malinski:** Boa.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** Boa noite,

**Guilherme Malinski:** Beleza. É, eu anotei isso aí que você falou, queria, eu já perguntei aqui pro Vitinho e pra Bruna de risco,

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** como que eles estão pensando em implementar esse fluxo lá em consignado, pensando que lá só tem a digital se a gente vai est usando uma manager que é a da Ceraza, né?

  
  

### **00:06:40**

  

**Guilherme Malinski:** Só para alertar aqui. Mas de qualquer forma não vai impactar o desenvolvimento pro backend aqui, tá? Acho que a gente puxa aqui, faz a spike e aí já tem esse épico aqui, tá? Acho que dá para reaproveitar ele ainda pra gente finalizar esse daqui, tá? Esse daqui é de inclusão no fornecedor adicional. A gente usou ele para mapear os principais concorrentes, né? CAF a de Wau aqui, mas uma vez que a gente vai implementar o D certa,

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** a gente pode puxar uma nova spike desse mesmo épico para poder finalizar o o desenvolvimento do backend aqui, tá? Uma vez que a gente aproveitou muita coisa, quando a gente fez sendo e residência, a gente finaliza aqui pra documentoscopia manager o que que vai faltar, tá? Orquestrador e todos os pontos que vocês comentaram aí, beleza? Aí eu criei um novo que é para as telas aqui de solução adicional de documentoscopia. Tem um detalhamento aqui, eu vou especificar um pouco mais aqui do fluxo esperado baseado nas telas, tá? A gente já tem as telas também e vai muito nesse benefício que vocês comentaram, tá?

  
  

### **00:07:32**

  

**Guilherme Malinski:** Da gente usar atéonde a gente consegue usar para ser nossas telas e só onde não dá, que daí é na captura mesmo, se dá certa lá, tá? Então, tanto deixa eu mostrar aqui que eu acho que é melhor,

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** tá? Só para vocês acompanharem. Vai ter a primeira tela aqui, que é a tela de trush aqui de início de envio de documento. A gente vai detalhar um pouquinho aqui do que que ele tem que enviar e a principal regra com até 10 anos de emissão aqui. Is isso aqui usando acho que a mesma tela da Serasa lá que a gente tem hoje, se eu não me engano, ela mesmo, tá? Beleza?

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** Já aqui na segunda tela, ela é baseada também na tela da CERASA, que é a tela que a gente tem hoje do novo SDK. Você clica aqui para enviar um documento físico. Vai ter esse essas informações aqui do documento físico que ele pode enviar. E tem o documento digital. Quando ele clica lá na da Cerasa é assim, né? Tipo a antiga, você clicava na bolinha, pelo que eu lembre, né?

  
  

### **00:08:24**

  

**Guilherme Malinski:** Que não é mais essa,

**Gustavo Akira Uekita:** Угу.

**Guilherme Malinski:** mas você clicava na bolinha e aí você clicava em avançar. Aqui uma vez que ele clica, ele já vai direto, já reduz um clique do usuário.

**Gustavo Akira Uekita:** Certo.

**Guilherme Malinski:** Beleza? Documento físico. Vai ter aqui o detalhamento do documento físico que vai ser nossa tela, essa daqui também, tá? E aí aqui tem até um ponto adicional que eu coloquei em algum lugar aqui o comentário, que é eh caso a gente veja que o usuário tá com muita dificuldade, porque ele tá rejeitando a permissão da câmera, a gente coloca um detalhamento adicional aqui para ele permitir a câmera lá na hora de seguir, tá? que hoje não tem aqui, mas a gente não sabe se é tão necessário mais um detalhe. aqui pro C. Beleza.

**Gustavo Akira Uekita:** bem capaz que precise, que era um era uma coisa bem específica que o que a gente tinha muitos erros de

**Guilherme Malinski:** É,

**Gustavo Akira Uekita:** câmera não habilitada porque o cliente tinha alguns problemas em relação à habilitação da câmera. Eu acho, foi vá da gente verificar,

**Guilherme Malinski:** tá,

**Gustavo Akira Uekita:** mas depois provavelmente a gente vai ter que colocar.

  
  

### **00:09:20**

  

**Guilherme Malinski:** tá. Uma dúvida.

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** Uma vez que ele não permite a permissão da câmera aqui, a gente consegue identificar que ele não permitiu e jogar ele para uma tela de erro, onde essa tela de erro, quando ele aperta em tentar novamente, a gente joga ele para abrir as configurações lá para permitir acesso.

**Gustavo Akira Uekita:** Eh, depende, depende por causa que, tipo assim, ó, vamos lá. Se ele recusou, eh, eu não consigo pedir de novo no web que eu lembre, mas a gente pode sim perguntar de colocar aí para abrir. Não quer dizer que vá abrir as permissões, tá? Mas quer dizer que o browser pelo menos vai tentar.

**Guilherme Malinski:** Tá, mas não é de abrir essa aqui,

**Gustavo Akira Uekita:** Depende muito do Uhum.

**Guilherme Malinski:** tá? Ó,

**Gustavo Akira Uekita:** Não, assim, a gente vai abrir o

**Guilherme Malinski:** é de abrir aquela isso,

**Gustavo Akira Uekita:** padrão.

**Guilherme Malinski:** aquela aba de configuração para ele ligar a permissão da da câmera, sabe?

**Gustavo Akira Uekita:** Exato.

**Guilherme Malinski:** É isso.

**Gustavo Akira Uekita:** A gente consegue fazer essa tela assim,

**Guilherme Malinski:** Boa.

  
  

### **00:10:13**

  

**Gustavo Akira Uekita:** a gente consegue identificar que ele rejeitou, a gente consegue identificar toda essa parte.

**Guilherme Malinski:** Excelente. Isso que você falou. Uma vez que ele recusa, eu consigo ter algum log disso daqui do total de clientes que estão negando a permissão da câmera. Eu consigo fazer uma marcação para isso?

**Gustavo Akira Uekita:** Eh, não vai ser tão preciso, tá? Por causa que logs de front end são imprecisos em relação a, por exemplo, mandar pro data do Dog, sempre vai ter algum tipo de perda nesse meio tempo, mas a gente consegue sim, a gente consegue identificar que ele ele não aceitou, né? E a gente pode mandar algum tipo de métrica ou alguma coisa nesse sentido para tanto pro segment quanto pro data doog ou a gente mesmo salvar o

**Luiz Morais:** Dog.

**Gustavo Akira Uekita:** trust.

**Guilherme Malinski:** Isso porque essa tela vai ser uma métrica importante pra gente definir se vai precisar atualizar aqui com aquela informação na tela anterior, tá?

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** Então ela vai ter até um número de ganho para caso a gente queira acompanhar no futuro,

**Luiz Morais:** Oh.

**Guilherme Malinski:** beleza? Então boa, eu vou detalhar essa essas coisinhas aqui que é o que eu vou detalhar,

  
  

### **00:11:07**

  

**Gustavo Akira Uekita:** Beleza.

**Guilherme Malinski:** que eu acabei de sair da agenda com a Rafa, tá? Então ela que foi trazendo alguns pontos, eu fui falando com ela, então não deu tempo, mas daí eu detalho cada pontinho aqui, tá bom? Mas seguindo aqui, essas telas são nossas. Uma vez que ele permite,

**Gustavo Akira Uekita:** Beleza.

**Guilherme Malinski:** ele cai no SDK da certa. O SDK certa, ele tem aqui um um lugar que você consegue editar o texto. E aí a gente quis que colocasse frente do documento de identidade pro usuário entender que é a frente. Beleza? E aí aqui a gente também escolheu a opção no qual ele clica no botão para tirar a foto e não que a foto seja automática. pelo que a gente viu, a gente pode escolher, né, ou a foto automática ou tirar na foto. A gente escolheu com que ele tire, porque pelo que eu me lembre, lá na Cerasa tinha algum fluxo que ele tirava automático em algum momento, se eu não me engano. E aí quando ele tirava automático, ele cortava às vezes o documento ou ficava muito borrado. No. isso é um problema.

  
  

### **00:11:59**

  

**Guilherme Malinski:** Então é melhor a gente deixar o cliente se preparar, organizar a foto e ele mesmo tirar. Beleza? E aí aqui o SDK, como a gente já sabe,

**Gustavo Akira Uekita:** Perfect.

**Guilherme Malinski:** ele faz a própria validação aqui em tela do do documento. Ele vai ajudando o usuário aqui a aproximar, a deixar a qualidade legal e isso aqui é dar certo. A gente não quer mexer nisso daqui porque já tá pronto. Beleza? Aí só é importante destacar que aqui é legal deixar frente do documento de identidade,

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** tá? Eu acho que dá para alterar aqui pelo que eu vi, mas daí vocês vão me avisando, tá? Só para ficar salvo na na transcrição aqui também. Boa. Uma vez que captura, ele vai jogar o cliente para visualizar a frente do documento, igual a gente tem com a Serasa para ver se ele quer seguir ou se ele quer substituir essa imagem. Beleza?

**Gustavo Akira Uekita:** Угу.

**Guilherme Malinski:** Uma vez que ele substitui, reinicia o fluxo de novo pra tela de início aqui para ele poder enviar o documento. Na verdade, a gente tinha até tomado uma decisão antes de voltar para essa tela aqui, que daí ele tenta escolher o que ele quer enviar de novo, se ele quer seguir de novo na física ou na digital, porque uma vez que ele cai nessa daqui,

  
  

### **00:12:59**

  

**Guilherme Malinski:** ele não consegue voltar, né? Não dá para voltar mais para trás, né?

**Gustavo Akira Uekita:** A gente poderia até fazer o fluxo de voltar para trás,

**Guilherme Malinski:** Então,

**Gustavo Akira Uekita:** de colocar um botão ali de voltar, mas aí decisão nossa.

**Guilherme Malinski:** é que hoje nenhuma tela tem voltar, entendeu? Se a gente fosse colocar o voltar, eu entendo que a gente teria que fazer para algumas experiências que deixam o cliente avançar um pouquinho mais, para vistoria, por exemplo,

**Gustavo Akira Uekita:** Ah, sim.

**Guilherme Malinski:** sabe?

**Gustavo Akira Uekita:** Para a padronização entre wid faz

**Guilherme Malinski:** Isso, exatamente. E aí, como a gente não tem a,

**Gustavo Akira Uekita:** sentido.

**Guilherme Malinski:** a gente achou que era melhor não colocar agora e realmente entender a necessidade do cliente para ver se vai precisar ou não. Eu sempre gosto, né?

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** Mas a gente não tem em nenhum lugar hoje ainda. Teria que pensar. A gente nem tem

**Gustavo Akira Uekita:** Seria legal um potão para ele ele mudar entre física e digital.

**Guilherme Malinski:** ícone.

**Gustavo Akira Uekita:** Então, de forma mais de forma melhor, porque vai que ele vai tirar uma foto,

  
  

### **00:13:45**

  

**Guilherme Malinski:** É.

**Gustavo Akira Uekita:** né, e ele fala: "Putz,

**Luiz Morais:** clica sem querer.

**Gustavo Akira Uekita:** clica sem querer também por causa que agora é um clique único,

**Luiz Morais:** Eu sempre gosto de ter a opção de dele voltar para ele não ter que perder ele no fim tudo,

**Gustavo Akira Uekita:** né?"

**Guilherme Malinski:** É o

**Luiz Morais:** ter que recomeçar tudo de

**Gustavo Akira Uekita:** Sim.

**Guilherme Malinski:** é hoje não tem, tá?

**Luiz Morais:** novo.

**Guilherme Malinski:** Infelizmente.

**Gustavo Akira Uekita:** Ah, não,

**Guilherme Malinski:** Aí acho que até para eu realhar vai ser um pouco complicado,

**Gustavo Akira Uekita:** perfeito.

**Guilherme Malinski:** tá?

**Gustavo Akira Uekita:** Ah, não, perfeito. A gente pode manter isso na primeira versão,

**Guilherme Malinski:** Mas perfeito.

**Gustavo Akira Uekita:** mas como evolução acho

**Luiz Morais:** Uhum.

**Guilherme Malinski:** Maravilha.

**Gustavo Akira Uekita:** interessante.

**Guilherme Malinski:** Boa. Quando ele seleciona aqui para substituir, a gente queria que ele voltasse aqui para essa primeira tela. Beleza?

**Gustavo Akira Uekita:** Perfeito.

**Guilherme Malinski:** Que daí ele cai aqui na primeira tela, ele seleciona o que ele quer fazer de novo.

  
  

### **00:14:24**

  

**Guilherme Malinski:** É mais fácil, já dá a opção lá no início pro cliente.

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** Beleza? Uma vez que tira aqui a frente do documento e ele segue para envio da frente do documento, ele vai iniciar o verso do documento de identidade. Pelo que eu vi, são duas capturas separadas em dois momentos separados. Vai ter a mesma jornada de erro também.

**Gustavo Akira Uekita:** Perfeito.

**Guilherme Malinski:** Uma vez que ele anexa o verso, ele clica em substituir imagem, ele a gente consegue reiniciar o fluxo apenas do verso da SDK.

**Gustavo Akira Uekita:** Certo?

**Guilherme Malinski:** Então,

**Gustavo Akira Uekita:** A gente só não seria o não.

**Guilherme Malinski:** exatamente. Perfeito. Então, a gente faria isso pro verso, porque uma vez que eu entendo que ele seguiu na frente o verso, eu não preciso jogar ele lá de novo para ele começar a frente o verso de novo. Ele só começa o verso porque dá para entender que ele quer seguir nesse fluxo de enviar a foto na hora, tá bom?

**Gustavo Akira Uekita:** Perfeito.

**Guilherme Malinski:** Então, esse substituir aqui ele joga, eu até coloquei aqui já, na verdade, substituir e realizar a captura pr

**Luiz Morais:** que aquele quem fez esse spike,

  
  

### **00:15:17**

  

**Guilherme Malinski:** ver.

**Luiz Morais:** essa essa parte aí aqui da gente tá controlando pelo spike que tu fez, controla as etapas dentro do próprio SDK,

**Gustavo Akira Uekita:** Sim, a gente controla tudo.

**Luiz Morais:** não é?

**Gustavo Akira Uekita:** A gente controla são tudo telas nossas.

**Luiz Morais:** Como Serasa que a gente carrega o SDK e só recebe o retorno dele? Não,

**Gustavo Akira Uekita:** Ó, o que que é a tela do SDK aqui? Tá, é só tela de captura.

**Luiz Morais:** ó.

**Gustavo Akira Uekita:** Tá vendo essa tela de foto? é a única tela deles. A, o resto são tudo telas nossas. Então, a gente controla desde o de quando a gente abre,

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** quando a gente vai abrir, qual é a captura frente, qual a captura verso. A gente pode até inverter a ordem se a gente quiser, se a gente quiser que ele faça verso.

**Luiz Morais:** Só essa tela que abre a câmera, né? E o upload é nossa também.

**Gustavo Akira Uekita:** Exato. A de apilou,

**Guilherme Malinski:** A doad é nossa. Vai ser nossa também.

**Gustavo Akira Uekita:** a de apilou já.

  
  

### **00:15:59**

  

**Guilherme Malinski:** Tá aqui embaixo. Aqui tá errado, tá? Eu vou pedir pra Érica arrumar. Mas ó, ele, esse laranjinho ele só começa aqui, ó, quando começa a inestão para tirar a foto na hora,

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** tá?

**Luiz Morais:** Oi.

**Guilherme Malinski:** Que isso aí que você mandou aí?

**Luiz Morais:** Eh, essas informações estão só nesse spike aqui. Aqui ou tem outra?

**Gustavo Akira Uekita:** Qual? Eh,

**Luiz Morais:** Esse spike aí.

**Gustavo Akira Uekita:** tem outro. Não, por enquanto não. É o que o é o que o Gui falou, né, de a gente fazer outra spike pra gente fazer a questão de realmente fazer o spike de implementação, né?

**Luiz Morais:** Ah, boa.

**Guilherme Malinski:** Isso do back end é outro spike e o do front end eu tô usando esse épico aqui que eu vou detalhar nesse épico esses detalhes que eu tô comentando, tá? Isso das telas, pensando em tela, tá bom?

**Gustavo Akira Uekita:** É, é por causa que antes a gente só fez uma questão de análise de fornecedor mesmo.

**Luiz Morais:** Mas

**Gustavo Akira Uekita:** Foi mais uma análise superficial pra gente decidir entre três dois fornecedores

  
  

### **00:16:52**

  

**Guilherme Malinski:** Isso,

**Luiz Morais:** por vai comentar essas coisas todas no próximo spike ainda,

**Gustavo Akira Uekita:** dessa, certo?

**Guilherme Malinski:** isso.

**Luiz Morais:** né?

**Guilherme Malinski:** Boa. Uma vez que ele finaliza o envio do verso dessa imagem, deixa eu ver o que que era que eu colocou. Acho que aqui tá errado. É, aqui tá errado, ó. Ah, não, tá certo. Tá certo. É isso aí. Ele volta só pro verso. É isso aí. Perfeito. Aqui tá certinho no Figma. Boa. Uma vez que ele envia o documento, a gente vai ter uma tela de loading aqui que é para caso eu rode OCR, tá? Se a gente for rodar o OCR aqui, nesse momento que eu já enviei o documento, eu vou ter uma tela de carregamento para esse OCR ficar pronto aqui para alguém poder utilizar ou ou após ou depois ali dessa tarefa,

**Gustavo Akira Uekita:** Угу.

**Guilherme Malinski:** tá? Eu acho que é legal a gente ter essa tela de lo a gente já tem ela, só que a gente só vai associar esse esse loading ao OCR.

  
  

### **00:17:43**

  

**Guilherme Malinski:** Se a gente tiver o OCR aqui para poder executar, aí a gente roda essa tela. Se a gente não tiver utilizando o OCR, aí não chama a tela de load porque não vai precisar. Beleza? Acho que é só importante frisar isso, que esse senão esse loading vai ser desnecessário, porque a gente não ia utilizar. Tá, eu acho que documentoscopia vai ser menor os casos que a gente vai utilizar o OCR, porque a maioria dos campos que vem do documento de identidade, a gente consegue obter de outra forma já na esteira. Não precisa mais do número do RG, não precisa mais de data de emissão, órgão emissor, isso isso não precisa ter por enquanto, tá? Eu, na verdade, eu acho que isso daqui não é nem para utilizar dentro do da esteira com formalização, é mais lá no crio, tá?

**Gustavo Akira Uekita:** Угу.

**Guilherme Malinski:** Então a gente depois visualiza aqui como que isso pode ser retornado. Eu não preciso esperar o cliente na jornada para fazer alguma coisa, né? Tipo, eu posso rodar por trás dos panos,

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** o cliente nem sabe o que tá rolando. Beleza?

  
  

### **00:18:37**

  

**Guilherme Malinski:** E a nossa tela de sucesso, que a tela de sucesso ela tem um ponto, tá? Hoje todas as nossas jornadas de tela de sucesso, elas têm o ícone, certo? tanto a de renda, residência, biometria, todas elas têm esse ícone aqui de sucesso. A Érica fez uma sugestão sem o ícone, só que daí a gente não sabe qual que a gente vai usar ainda.

**Gustavo Akira Uekita:** Sì.

**Guilherme Malinski:** Essa é a única tela que tá com impedimento até o fim do dia de hoje, que a Rafa, que a líder dela, vai verificar ali para mim qual que a gente pode usar, tá? Mas no geral seria essa daqui, tá?

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** Com o íon,

**Gustavo Akira Uekita:** falando no nosso arquitetura atual,

**Guilherme Malinski:** tá?

**Gustavo Akira Uekita:** ele iria paraa tela de sucesso padrão de document injection de qualquer forma. Então, se a gente fosse fazer alguma tela específica para esse fluxo,

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** aí a gente teria que ver.

**Guilherme Malinski:** Qual que é essa tela de sucesso específica de document?

**Gustavo Akira Uekita:** É, tá vendo essa do lado aí?

**Guilherme Malinski:** Essa da esquerda aqui.

**Gustavo Akira Uekita:** Não, essa do outro é outra aí do lado.

  
  

### **00:19:33**

  

**Guilherme Malinski:** Essa aqui.

**Gustavo Akira Uekita:** Essa é que o que que acontece?

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** a gente tinha uma tarefa de fazer a tela de sucesso de documento gestion, tanto de documento gestion quanto de biometria.

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** Isso foi feito nos novos widgets.

**Guilherme Malinski:** Tá,

**Gustavo Akira Uekita:** Então isso tecnicamente ele iria para essa tela de sucesso após o polso.

**Guilherme Malinski:** tá. Essa aqui tá

**Gustavo Akira Uekita:** A sem essas últimas duas coisas de baixo que são coisas que foram excluídas do base layout.

**Luiz Morais:** É,

**Guilherme Malinski:** tá.

**Luiz Morais:** mas isso isso aí você tá falando fora do da nova esteira de Autolk, né?

**Gustavo Akira Uekita:** Não é dentro da nova séria de autant.

**Luiz Morais:** Mas ele não tá mandando já pro próximo

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** ID.

**Gustavo Akira Uekita:** não por causa que eu fiz a tela para fazer ter o padrão, né? Porque toda tela de widit hoje tem um padrão de tela de sucesso,

**Luiz Morais:** Ah, entendi.

**Gustavo Akira Uekita:** né?

**Luiz Morais:** Última vez que eu olhei foi antes de você fazer essa tela aí. Como tá o fluxo agora?

**Gustavo Akira Uekita:** Isso.

**Luiz Morais:** Ele precisa apertar nesse botão aí para ir para

  
  

### **00:20:33**

  

**Gustavo Akira Uekita:** Exato. Para ir pro próximo edit.

**Luiz Morais:** próximo

**Gustavo Akira Uekita:** Ou seja, a gente tem as telas normais, né, que você viu até aqui, você viu até o pólen, certo?

**Luiz Morais:** isso.

**Gustavo Akira Uekita:** Do pollen ele passa pra tela de sucesso. A tela de sucesso sub espera, ele clicar em continuar e clica em continuar ele cede a esteira. Tanto para tanto para ingestão quanto para biometria, tá? Isso foi as ú, foi uma das tarefas que eu peguei a semana,

**Luiz Morais:** Semana passada,

**Gustavo Akira Uekita:** foi semana passada.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** É, tô meio perdido o tempo.

**Guilherme Malinski:** Otei, tinha caído meu meu mouse aqui, meu bagulho do mouse. Eh, boa. Beleza. Então, é essa tela aqui, né?

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** Tá. Não,

**Gustavo Akira Uekita:** Tem. E só de diferença que esse ícone eu não encontrei?

**Guilherme Malinski:** tranquilo.

**Gustavo Akira Uekita:** Eu coloquei um ícone de só de sem essas listrinhas no meio, só o documento checkmk.

  
  

### **00:21:30**

  

**Guilherme Malinski:** Tá,

**Gustavo Akira Uekita:** Eu não encontrei essa esse específico document com document com essas duas listrinhas aí dentro do

**Guilherme Malinski:** tá.

**Gustavo Akira Uekita:** documento.

**Guilherme Malinski:** Essa aqui é a tela padrão pro pros documentos. Então, tanto renda, residência e qualquer um. É isso.

**Gustavo Akira Uekita:** Não,

**Guilherme Malinski:** Biometria também,

**Gustavo Akira Uekita:** renda e residência são é o que a Érica fez, né, no outro no outro document,

**Guilherme Malinski:** tá?

**Gustavo Akira Uekita:** ou seja, documentos estruturados.

**Guilherme Malinski:** Ah, tá.

**Gustavo Akira Uekita:** É esse então seja

**Guilherme Malinski:** Tá bom. Beleza. Mas aí se a gente sobe ele lá pro mono ele vai ter o stepper também

**Gustavo Akira Uekita:** certa. Eh, o stepper,

**Guilherme Malinski:** igualzinho.

**Gustavo Akira Uekita:** o stepper até agora a gente não, eu não, eu não entendi, a Érica não entendeu se é uma coisa do layout ou é uma coisa que a gente ia ter que desenvolver.

**Guilherme Malinski:** Não é dead deles. A gente não teria que me botar a mão.

**Gustavo Akira Uekita:** Então é com o time de orquestro.

**Luiz Morais:** Eh,

  
  

### **00:22:15**

  

**Guilherme Malinski:** Tá bom. Beleza.

**Luiz Morais:** Érica disse que é que é com eles.

**Guilherme Malinski:** Boa. Tá bom.

**Luiz Morais:** Eh, depois,

**Guilherme Malinski:** Beleza?

**Luiz Morais:** posteriormente aquelas discussões iniciais

**Gustavo Akira Uekita:** Boa.

**Luiz Morais:** lá.

**Guilherme Malinski:** Tá beleza.

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** Aí, galera, tem aqui a jornada. Isso aqui é estudo, tá? Isso aqui vocês consideram que era as formas que a gente tava pensando, mas a gente seguiu com essa aqui. Aí aqui a gente vai ter o upload do documento, tá? Então aqui a gente vai ter o detalhamento da onde ele vai ter que pegar o arquivo para anexar. Então, é lá da CNH, do aplicativo CNH do Brasil que ele vai emitir o PDF da CNH dele digital para ele poder

**Luiz Morais:** e

**Guilherme Malinski:** anexar aqui pra gente. É apenas um arquivo válido, ou seja, é um PDF que ele pode me enviar aqui um arquivo PDF com várias ou ou uma página só que no quando ele anexa aqui, ele vai ter que liberar a permissão aqui da galeria. Eu sei que o desktop ele sempre libera lá, se eu não me engano, o acesso da galeria, então da galeria não, do explorador de arquivos lá.

  
  

### **00:23:03**

  

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** Ele seleciona o arquivo dele, vai ter o mesmo comportamento de de residência e renda que a gente desenvolveu. Ele vai carregar o arquivinho. Uma vez que ele tá carregado, ele fica aqui pra visualização do nome do do arquivo que ele tem e eleirinha ao lado para ele poder remover e anexar um novo arquivo, tá? Mas uma vez que ele anexa, ele pode enviar esse documento, vai ter a mesma tela de loading aqui para caso a gente queira rodar o OCR. a gente não roda, ele só joga ele pro documento de identidade enviado com sucesso. Só que essa tela, pelo que eu entendo, ela vai ser a mesma tela ali de cima. Então ela não vai ser documento de identidade, vai ser documento enviado com sucesso, né?

**Gustavo Akira Uekita:** Eh, aí a gente pode decidir qual das é o padrão,

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** tá? Não tem problema, a gente pode mudar esses textos,

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** não é o não é nada muito grave. Aesник questсь. Então é, a gente decide um padrão porque para mim, por mim, né, a gente não pode ter um um padrão diferente pr só porque o cara fez um upload ou se ele tirou

  
  

### **00:24:05**

  

**Guilherme Malinski:** Concordo.

**Gustavo Akira Uekita:** uma foto,

**Guilherme Malinski:** Concordo.

**Gustavo Akira Uekita:** devia ser a mesma tela.

**Guilherme Malinski:** Não,

**Luiz Morais:** Se não tiver necessidade de especificar o sucesso,

**Guilherme Malinski:** beleza.

**Luiz Morais:** é melhor ter uma

**Guilherme Malinski:** Não, não, não tem não,

**Luiz Morais:** Shari.

**Guilherme Malinski:** tá? É mesmo detalhamento. Muda o ícone aqui.

**Gustavo Akira Uekita:** Exato.

**Guilherme Malinski:** Não tem nem sentido mudar o ícone também, ó. Tá diferente. Não tem problema, tá? Eu acho que a gente pode usar essa mesma aqui para essas aqui, tá? Para essa aqui também. Acho que não tem problema.

**Gustavo Akira Uekita:** É que esse segundo é o padrão de unstructured,

**Guilherme Malinski:** Aí esse aqui,

**Gustavo Akira Uekita:** né? Esse é o padrão de renda de residência. Esse é o segundo é o padrão de renda de residência.

**Guilherme Malinski:** tá?

**Gustavo Akira Uekita:** O primeiro é o que tava para ser o de de document.

**Guilherme Malinski:** Beleza. É isso, galera. Então, essa aqui são as telinhas.

  
  

### **00:24:46**

  

**Guilherme Malinski:** Tem aqui também a jornada de desktop, tá? como que deveria ser a de upload aqui apenas para o pad do documento

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** e essa aqui do pad, tá? Então aqui eu não sei, a gente consegue liberar a câmera pro pro desktop ou não vale a

**Gustavo Akira Uekita:** Eh, minha recomendação é que não libere.

**Guilherme Malinski:** pena? Tá

**Gustavo Akira Uekita:** a gente consegue, mas a minha recomendação,

**Guilherme Malinski:** bom,

**Gustavo Akira Uekita:** eu particularmente não gostaria de liberar por causa que não é uma experiência tão legal.

**Guilherme Malinski:** tá?

**Gustavo Akira Uekita:** Eu já fiz várias capturas por pelo pelo desktop quando eu

**Guilherme Malinski:** Cara, eu odeio, mano, o meu Mercado Livre.

**Gustavo Akira Uekita:** tava

**Guilherme Malinski:** Eu não fiz até hoje a biometria pelo computador porque não dá, mano. É muito difícil fazer,

**Gustavo Akira Uekita:** não dá. É horrível é horrível.

**Guilherme Malinski:** mano. Eu não consigo fazer.

**Gustavo Akira Uekita:** Tanto para biometria quanto documentoscopia é um processo muito

**Guilherme Malinski:** E sabe o que que é o pior no Mercado Livre? Eu acho que eles não tm a solução de device lá não, mano.

  
  

### **00:25:35**

  

**Guilherme Malinski:** Porque eu já fiz no tipo,

**Gustavo Akira Uekita:** moroso.

**Guilherme Malinski:** sei lá, alguma outra solução lá para saber que é eu, porque eu já fiz no meu celular a biometria do Mercado Livre para comprar pelo celular. Aí quando eu vou comprar pelo meu computador alguma coisa, não consigo, cara. Porque não tem a biometria lá no no Mercado Livre. Muito ruim fazer muito ruim no computador. Então eu concordo, tá?

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** Então uma vez que a gente chama a solução do desktop do documentoscopia, ele já cai direto nessa tela aqui de envio de documento. Quando ele início, quando ele clica aqui.

**Gustavo Akira Uekita:** อload,

**Guilherme Malinski:** p\*\*\*, não sei, cara. Esse tem um ponto, hein? Deixa eu pensar aqui. Vai ter que ter uma tela de início que não tem aqui pro desktop. Tem sim, pô. É essa aqui.

**Luiz Morais:** É,

**Guilherme Malinski:** Tem sim. É essa aqui.

**Luiz Morais:** tá misturando.

**Gustavo Akira Uekita:** então a tela de início em si seria aquela eh a outra

**Guilherme Malinski:** Essa

**Luiz Morais:** É,

**Gustavo Akira Uekita:** eh é que aquela tela vai ser basicamente a a mesma para as duas,

  
  

### **00:26:25**

  

**Guilherme Malinski:** aqui.

**Gustavo Akira Uekita:** só que ela vai ter umas diferenciazinhas por causa do

**Luiz Morais:** é só quebrar aquela em duas, né? Quando clicar em começar nessa,

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** vai para upload da

**Guilherme Malinski:** É que o problema é essa descrição.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** outra.

**Guilherme Malinski:** Envia uma foto frente verso do seu documento. Mas faz sentido o pilad, eu acho.

**Gustavo Akira Uekita:** É por causa que de qualquer forma vai ser um Pode ser.

**Guilherme Malinski:** Mas vai ser o PDF. É,

**Luiz Morais:** É,

**Guilherme Malinski:** tá bom.

**Luiz Morais:** vou ajustar a mensagem.

**Guilherme Malinski:** É,

**Gustavo Akira Uekita:** É justamente mensagem.

**Guilherme Malinski:** só que daí não é não é RG, CNH ou DNI, né? Vai lá, vai ser só Só CNH lá daí por enquanto,

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** que esse é o único

**Gustavo Akira Uekita:** A gente pode verificar quando a gente estiver desenvolvendo em relação a parte de uploads,

**Guilherme Malinski:** ponto.

**Gustavo Akira Uekita:** por causa que a gente pode fazer uploads dos das fotos do RG, por exemplo. El pode mandar as duas fotos do RG em upload, como a gente faz em alguns cenários na documentoscopia do Serasa.

  
  

### **00:27:19**

  

**Gustavo Akira Uekita:** Por exemplo, quando a gente tá desktop,

**Guilherme Malinski:** É que

**Gustavo Akira Uekita:** o Serasa permite que a gente faça o upload das fotos.

**Guilherme Malinski:** tá, é que isso daí é ruim, tá? Hoje é bem ruim lá.

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** Eh, a Certa recomenda sempre o PDF lá para eles conseguirem validar melhor. Eh, mas eu queria expandir não só CCNH, mas aquele SIM também que é o C lá, que é o novo documento que é emitido, né? Acho que não é RG que emite mais, é só o sim lá nesse novo formato. E aí ele já é digital, ele tem todo esse esquema lá,

**Gustavo Akira Uekita:** А

**Guilherme Malinski:** mas e eu não liberei ele ainda, mas daí provavelmente nessa evolução aí a gente possa verificar essa tela aqui para que ela seja condizente com a tela do desktop aqui também. Porque, por exemplo, eu vou est falando pro cara enviar a frente inverso, só que lá eu só tô pedindo PDF. É meio estranho, né? Tipo, fica meio desconexo, né? Então, até quando a Érica voltar ali na semana que vem, acho que já dá para pegar aqui e mexer com ela,

  
  

### **00:28:06**

  

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** tá? Então, acho que até a gente chegar nessa tela aqui do desktop, ela já voltou, ela volta semana que vem já na segunda, tá? Então eu acho que até lá a gente consegue prever uma pequena alteração nessa tela de início para aquela case com a tela do desktop. Pode ser? Beleza. Boa. E aí aqui é do desktop,

**Gustavo Akira Uekita:** Perfetto.

**Guilherme Malinski:** tá? Então a gente não segue com essa do upload mais câmera porque não vai fazer sentido. A gente segue só com a do desktop aqui para o padquivo. Aí é a mesma jornada, tá? Ele anexo aqui bonitinho.

**Gustavo Akira Uekita:** Mhm.

**Guilherme Malinski:** Aqui eu entendo que a gente já consegue tratar antes os 10 MB, né? Se não tem 10 MB, nem aparece pro cliente enviar. Não,

**Gustavo Akira Uekita:** Mhm.

**Guilherme Malinski:** não vai chegar nesse cenário. Enviou. Mesmo cenário aqui, documento de identidade enviado com sucesso, que também é aquela outra tela de sucesso lá que a gente vai usar como padrão.

  
  

### **00:28:54**

  

**Gustavo Akira Uekita:** Perfeito. Eh,

**Guilherme Malinski:** Beleza?

**Gustavo Akira Uekita:** a minha única dúvida seria se a gente no pollen a gente vai esperar o ã a questão do back end. Eu acho que não. Pelo menos se eu espero que não. A gente porque tipo assim, a gente pode fazer de duas formas. A gente pode só eh colocar o o documento, né, e a gente verificar que tipo de documento é a partir do do ACR, porque assim, na verdade, a gente não pode ir, nãoé? Ã, temos um problema, agora que eu lembrei, eh, o cliente tem que escolher se ele vai se ele vai fazer a captura de um RG, um CNH ou de um Sim antes de fazer a parte de abrir o SDK.

**Guilherme Malinski:** Isso.

**Gustavo Akira Uekita:** Por quê? Porque ele vai ter por causa que a identificação é um uma coisa própria, tá? Ou seja, tipo assim, se eu vou capturar lá na no negócio da CNH front, ele só vai aceitar CNH front. Yeah. você tirar uma foto de um RG front, vai dar erro.

**Guilherme Malinski:** Ô louco.

**Gustavo Akira Uekita:** E pelo menos é o que eu lembro desse SDK.

  
  

### **00:30:05**

  

**Gustavo Akira Uekita:** Posso até confirmar isso depois, tá pessoal? Mas que eu lembre. Então a gente teria que fazer de alguma forma o cliente escolher que tipo de documento ele ia enviar.

**Guilherme Malinski:** O Tai fodeu. Isso é ruim demais, cara. Eles não fazem a validação do documento que foi

**Gustavo Akira Uekita:** É, é por causa que,

**Guilherme Malinski:** enviado,

**Gustavo Akira Uekita:** tipo assim, eu lembre, não, eu posso até verificar de novo,

**Guilherme Malinski:** tá?

**Gustavo Akira Uekita:** mas que eu lembre enviado, eles verificam antes. Ou seja, se eles, se a gente tentar mandar um CNH na, mas a gente falou que vai mandar um RG, eles vão recusar diretamente na foto. Ou seja, na foto vai tá ali assim, tire foto de um RG. que faz até

**Guilherme Malinski:** Não, mas aí é ruim, cara. Não, mas é ruim.

**Gustavo Akira Uekita:** sentido.

**Luiz Morais:** Eles exigem que já mande o tipo.

**Guilherme Malinski:** Hoje a Serosa não é assim. Mas como que eu vou identificar o tipo antes?

**Luiz Morais:** Oh.

**Guilherme Malinski:** Meu Deus do céu.

  
  

### **00:30:57**

  

**Guilherme Malinski:** Vai,

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** vou ter que criar um monte de botão pro meu usuário na tela.

**Gustavo Akira Uekita:** eh,

**Guilherme Malinski:** Não faz sentido. Isso é horroroso. Nossa, se eu tivesse aqui antes, eu não tinha contratado essa certa aí não, cara.

**Gustavo Akira Uekita:** cara, é que a outra opção era horrível

**Guilherme Malinski:** Agora assim. Ah, mas era melhor não ter nada do que ter isso aí,

**Gustavo Akira Uekita:** também.

**Guilherme Malinski:** eu acho. Juro mesmo, porque é muito ruim. Não faz sentido. Imagina,

**Thiago Lobo Da Silva:** Nossa,

**Guilherme Malinski:** eu vou, eu o quê?

**Thiago Lobo Da Silva:** mas a a fricção é é tanta assim,

**Guilherme Malinski:** Fala aí, ti. Eu vou ter que colocar. Vamos só, só tô imaginando, né? Tem que pôr cinco botão para falar se ele vai me enviar um RG, uma CNH, um SIM, um DNI ou um

**Gustavo Akira Uekita:** É,

**Guilherme Malinski:** RNE.

**Gustavo Akira Uekita:** a gente podia fazer um select para ser um pouquinho melhor, mas tipo,

**Luiz Morais:** Eh É,

  
  

### **00:31:34**

  

**Gustavo Akira Uekita:** ia ser um select

**Luiz Morais:** Alex

**Guilherme Malinski:** É sim,

**Gustavo Akira Uekita:** com

**Guilherme Malinski:** mas tipo mesmo assim é mais uma informação que ele tem que pôr.

**Luiz Morais:** melhor.

**Guilherme Malinski:** O Jaceraza não é assim, já quebra o padrão também, né?

**Gustavo Akira Uekita:** é que será é um é um ponto assim,

**Luiz Morais:** Mas,

**Gustavo Akira Uekita:** mas aí é

**Luiz Morais:** mas é melhor ele selecionar isso daí,

**Gustavo Akira Uekita:** detalhe

**Luiz Morais:** Guido, e funcionar, do que a gente ficar toda hora caindo,

**Gustavo Akira Uekita:** é considerado é é que assim a a gente tem a gente tinha duas opções.

**Luiz Morais:** caindo com sei lá.

**Gustavo Akira Uekita:** ou a gente seguir sem uma contingência e acontece o que aconteceu hoje, por exemplo, à 1 da tarde, que a gente ficou de mãos atadas,

**Luiz Morais:** Ai, muitos incidentes nas últimas

**Guilherme Malinski:** Certo?

**Gustavo Akira Uekita:** ou a gente ou a gente seguia com a certa,

**Luiz Morais:** semanas.

**Gustavo Akira Uekita:** porque a ID wall é sacanagem,

**Guilherme Malinski:** Sim. Tá bom. Eh,

**Gustavo Akira Uekita:** tanto que foi

**Guilherme Malinski:** cara, se eu quiser, tá? E outra coisa,

  
  

### **00:32:16**

  

**Gustavo Akira Uekita:** comprado.

**Guilherme Malinski:** eu acho que eles não validam lá se o tipo informado foi o quem foi informado mesmo, né? Acho que tem isso também,

**Gustavo Akira Uekita:** Ah,

**Guilherme Malinski:** né?

**Gustavo Akira Uekita:** o se a o RG é o RG mesmo,

**Guilherme Malinski:** Isso.

**Gustavo Akira Uekita:** isso é bloqueado no próprio STK e também isso é bloqueado no próprio SDK nos

**Guilherme Malinski:** Ah,

**Gustavo Akira Uekita:** casos de foto.

**Guilherme Malinski:** tá.

**Gustavo Akira Uekita:** Ah, de RG mesmo. Pou até dar uma verificada, mas eu acho que eles verificavam sim na parte de documentoscopia,

**Guilherme Malinski:** Tá.

**Gustavo Akira Uekita:** como eles são documentos estruturados, né, é mais fácil de fazer identificação e se e é mais fácil também de fazer a parte de autenticidade.

**Guilherme Malinski:** Tá. Ô Gu, você quando a gente tiver puxando essa tela, Gu, Luís ou Thiago, quando a gente tiver puxando esse SP spike aqui dessas telas aqui. Eh, me dê um toque, por favor, para mim saber se é realmente isso que vocês falaram, se vai precisar informar qual tipo de documento ele vai enviar para que a certa consiga validar lá na jornada de tirar a foto, tá?

  
  

### **00:33:12**

  

**Guilherme Malinski:** Que daí vai precisar de mais uma tela aqui. Ou a gente bota um select em algum lugar ali para ele poder,

**Luiz Morais:** É um select melhor.

**Guilherme Malinski:** tá?

**Luiz Morais:** menos

**Gustavo Akira Uekita:** Sì.

**Guilherme Malinski:** E aí eu teria que voltar lá com a Rafa ou com a Érica para poder verificar isso aí, tá? Mas aí eu não sei se se travaria paraa gente seguir o resto,

**Luiz Morais:** espaço.

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** tá? Eu acho que é uma etapa antes, a gente deixa essa para depois do select, pra gente pensar em como faz, até porque a Érica tá de férias lá, não sei se a Rafa vai conseguir e aí a gente faz o resto aqui que não deve mudar o padrão. Mas só me avisa para eu ter visão, tá? Porque daí vai ter que ver alguma forma de de ajustar isso aqui na na esteira, tá?

**Luiz Morais:** Qualquer coisa a gente faz na forma que parece que vai ser mais aceitável e quando o Érica chegar a gente pode ajustar ou

**Guilherme Malinski:** Pode ser também. É que eu acho que vai dar tempo.

**Luiz Morais:** alterar.

**Guilherme Malinski:** Se for parar para pensar bem, ela volta a segunda já.

  
  

### **00:34:00**

  

**Guilherme Malinski:** A gente já eu já vejo com ela na segunda ali também antes da gente finalizar toda a entrega.

**Luiz Morais:** É.

**Guilherme Malinski:** Mas beleza. Bom, bom ponto aí, tá? Tá. Então, no próprio SDK,

**Gustavo Akira Uekita:** Uhum.

**Guilherme Malinski:** ele bloqueia. Quando eu inicio um RG, uma CNH, ele vai travando ali o fluxo. Se não for no

**Gustavo Akira Uekita:** É por causa, é por causa que você não, ele tem alguns,

**Guilherme Malinski:** padrão.

**Gustavo Akira Uekita:** se não for no padrão, ele mesmo já faz a parte do cancela, né? Ele meio que fala assim: "Ô, cliente, você tá tirando foto de uma coisa que você falou que não vai mandar, que não pode, né?

**Guilherme Malinski:** Tá,

**Luiz Morais:** Ele não detecte automaticamente,

**Gustavo Akira Uekita:** Você tá me mandando.

**Luiz Morais:** mas ele valida o tipo,

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** né?

**Guilherme Malinski:** tá bom.

**Gustavo Akira Uekita:** Ele já valida tipo assim, ó. Olha, isso aqui não é um RG, isso aqui não é uma, Isso aqui não é uma CNH.

**Luiz Morais:** Então eles sabem o que é eles que desenharam o produto dessa forma, né?

  
  

### **00:34:45**

  

**Luiz Morais:** Você poderiam

**Gustavo Akira Uekita:** Exato.

**Guilherme Malinski:** Tá.

**Luiz Morais:** repensar?

**Guilherme Malinski:** Então

**Gustavo Akira Uekita:** Eu até tô chegando aqui se eu eles têm um tipo de a pra gente poder usar,

**Guilherme Malinski:** beleza.

**Gustavo Akira Uekita:** né? Mas se tiver eu aviso, tá pessoal?

**Guilherme Malinski:** Não. Beleza.

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** Beleza. Eu acho que é só isso tudo. Aí eu teria a de renda para mostrar do backoffice, tá? Que é a outra tarefa ali também. Não sei se dá tempo, mas eu vou passar meio rápido aqui. Qualquer coisa a gente puxa uma outra. Pegar aqui rapidinho. A de renda, o que que a gente vai precisar fazer aqui? Eu não consegui destravar, tá? Eu não tenho permissão. Eu pedi já pr pra Rafa liberar aqui para mim, mas tá ofuscado assim porque eu não consigo mexer,

**Luiz Morais:** Dá para

**Guilherme Malinski:** não tem permissão. É, não tem permissão de edição.

**Luiz Morais:** ver?

**Guilherme Malinski:** Mas o que que o time de orquestração fez, né?

  
  

### **00:35:39**

  

**Guilherme Malinski:** Pra primeira entrega, a gente setou todo tipo de pendência com o motivo outros para porque todas as pendências gerariam um refluxo, um fallback lá paraa esteira antiga, não ia travar nenhuma das nossas entregas de backoffice por enquanto. Beleza? Só que já paraa evolução aqui de entrega do modal V2,

**Thiago Lobo Da Silva:** M.

**Guilherme Malinski:** o time de orquestração já tá listando para cada componente, para cada documento que vai precisar ter uma pendência aqui para tratar dentro do backoffice e já vai listar aqui todos os motivos. Isso para vistoria, renda e residência aqui. Só que pro do pro comprovante de renda, ele vai listar todos juntos, o de fixa e o de variável. Ele não vai ter essa diferenciação aqui dentro do modal do select, qual que é da renda fixa o refluxo e qual que vai ser da renda variável refluxo para poder selecionar. Então o nosso trampo é isso, é entrar aqui dentro do select. Uma vez que ele tiver pronto para poder selecionar o motivo de pendência, a gente vai detalhar aqui dentro qual que é os motivos da renda fixa e quais vão ser os da renda variável aqui, tá? Aí o Gu falou que termina hoje, se eu não me engano, tem só tem que validar com ele se ele já finalizou, se tem algum ajuste para fazer.

  
  

### **00:36:50**

  

**Guilherme Malinski:** Beleza? Tem esse e o outro ajuste é o seguinte. Uma vez que eu tenho uma renda aqui para validar, o de baixo aqui, esse aqui, uma vez que eu tenho uma renda, uma atividade de renda aqui para eu poder avaliar, eu vou ter que ter o modal para confirmar aquela renda que a gente encontrou no comprovante. Então, o que que o analista faz? Ele olha aqui as rendas, soma as rendas dos comprovantes aqui que ele vai ter e ele inclui aqui a renda que foi confirmada ali pelo cliente de acordo com os comprovantes.

**Luiz Morais:** Na verdade não é um modal, é um cardzinho aí, né? No mesmo estilo do card superior aí de

**Guilherme Malinski:** Isso. Isso. Exatamente.

**Luiz Morais:** notas.

**Guilherme Malinski:** onde essa renda informada aqui pelo cliente, uma vez que ela é preenchida e sal não sei se tem aqui, tá, a jornada, mas uma vez que ela é preenchida e salva aqui, ela é salva na Lap, essa renda confirmada e também lá em PSO, tá? A gente tem que replicar nos dois locais lá, ó, quando confirma essa renda aqui pelo cliente. Beleza? Uma vez que salva,

  
  

### **00:37:51**

  

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** ela só fica aqui permitindo a edição enquanto a tarefa não é aprovada, tá? Esse vai ser o fluxo, porque enquanto ele não fechar essa tarefa aqui, então, por exemplo, ele, sei lá, preencheu uma renda confirmada aqui de 5.000, mas ele reprovou ou pendenciou essa tarefa aqui. Ela salva lá, mas ela ainda fica aqui para permitir a edição caso ele erre alguma coisa, tá? Para ele poder voltar. Se ele tendenciar, provavelmente o cliente vai enviar um outro comprovante, ele vai atualizar essa renda confirmada. Então ela tem que aparecer para ele poder editar. Beleza? Ela só vai sumir essa renda confirmada daqui uma vez que só vai sumir não, né? Só vai não permitir isso.

**Luiz Morais:** Ва\!

**Guilherme Malinski:** Só vai salvar, só vai só vai bloquear aqui para que ele não,

**Luiz Morais:** bloqueado.

**Guilherme Malinski:** não salve mais outra renda. Uma vez que ele aprova a tarefa, ele não precisa mais tomar nenhuma ação em cima dela. Beleza? Refinando muito. É isso, tá?

**Luiz Morais:** Beleza.

**Guilherme Malinski:** Que a gente vai fazer aqui por enquanto.

  
  

### **00:38:51**

  

**Guilherme Malinski:** O backoffice de documentoscopia. Eu ainda não finalizei lá com a Érica para detalhar aqui como que seria a jornadinha ali, mas ela é um outro passo. que eu vou puxar aqui só depois que a gente separar as políticas de biometria e documentoscopia, tá? Que já tá em andamento lá pelo time de motores,

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** a de documentoscopia, beleza? E aí a gente só puxar ela depois que separar as políticas ali. Show, galera. Só tudo isso. Eu vou mandar ali depois o épico das duas tarefas no nosso canal de trusth, tá? Daí a gente pode ir vendo como que a gente vai puxando e aí a gente faz juntos essas daí enquanto eu eu vou mapeando a de OCR ali com o Henrique para ver se eu já posso passar para vocês aqui também, tá? Para ser outra tarefa que a gente puxa em paralelo ali para

**Luiz Morais:** Então,

**Guilherme Malinski:** implementar.

**Luiz Morais:** já tá liberado pra gente puxar essa daí, a parte do back endução adicional de documentoscopia e a do front vai depender do spike, né? Spike,

**Guilherme Malinski:** Isso, isso.

  
  

### **00:39:49**

  

**Luiz Morais:** como a gente faz?

**Guilherme Malinski:** A do F é aí vocês que mandam.

**Luiz Morais:** Já puxou o spike do front também paralelo?

**Guilherme Malinski:** Se vocês verem que a gente consegue paralelizar as três, tanto a das telas ali quanto a do back end e essa aqui do backoffice, a gente pode puxar se vocês querem se juntar ali, fazer primeiro back end ali tudo dá certo para depois a gente olhar pro pras telas também. Pode ser. a gente que vocês que mandam aí

**Luiz Morais:** É bom que dá um tempo paraa Érica chegar e ver essas questões,

**Guilherme Malinski:** isso.

**Gustavo Akira Uekita:** Mhm.

**Luiz Morais:** né?

**Guilherme Malinski:** E aí para para mim acho que tanto faz, quanto mais gente dedicado a uma tarefa, mais rápido vai ser entregue ali também. Então acho que para mim sem impedimento, tá? Vai mais do da cadência de vocês aqui. Acho que tranquilo. Eu vou mandar as três ali separadinho pra gente poder escolher, tá?

**Luiz Morais:** Agora eu acho que vai ser pouca coisa para uma semana. Possa ser que acabe logo.

**Guilherme Malinski:** Tá bom.

**Luiz Morais:** Então, o que vocês acham da gente puxar logo a questão de eh desviar o fluxo?

  
  

### **00:40:42**

  

**Luiz Morais:** Ah, mas eu ia fazer a pergunta, mas entra o outro ponto aqui que é de ver com pessoal de benefícios a questão do inersource,

**Gustavo Akira Uekita:** É, tem que ver tanto com benefício contra o

**Luiz Morais:** né?

**Guilherme Malinski:** É isso aí. Eu tô puxando, tá?

**Gustavo Akira Uekita:** autor

**Guilherme Malinski:** Eu já tô vendo com o Vitinho que eu preciso falar com ele para ele ver se ele se ele sabia desse fluxo aqui, tá?

**Luiz Morais:** Então, em resumo, tá liberado essa daí, tá liberado o back da solução adicional de documentoscopia e eh quem terminar primeiro puxa aí

**Guilherme Malinski:** as telas.

**Luiz Morais:** o o spike, né?

**Guilherme Malinski:** Isso das telas. Isso.

**Gustavo Akira Uekita:** Угу.

**Guilherme Malinski:** Beleza.

**Luiz Morais:** Boa.

**Guilherme Malinski:** E aí em paralelo vai sair o CR logo menos aí pra gente poder puxar também, tá? E também adicionar esse de cada ônico em todas as jornadas de recuperação de conta e topup. Esse aí vai dar trabalho, hein? Só para lembrar também até no app.

**Luiz Morais:** Até no app, né?

**Guilherme Malinski:** E aí, uma vez que a gente vai mexer para lá, a gente já atualiza esse DK unificado no app também.

  
  

### **00:41:35**

  

**Luiz Morais:** É, no app tem mais coisas,

**Guilherme Malinski:** É,

**Luiz Morais:** bastante coisa.

**Guilherme Malinski:** beleza.

**Gustavo Akira Uekita:** Угуm.

**Guilherme Malinski:** Fechou, galera. Eu vou pegar as anotações dessa agenda aqui depois e aí eu vou mapeando lá as as ações futuras aqui que a gente mapeou, tá? Tela de sucesso, que é o que tá pendente ainda para as telas de documentoscopia e o select aí que também tá pendente por enquanto. Eu já vou chamando a Rafa ali para falar, mas vai depender do só da confirmação lá, tá? para ver se a gente precisa mesmo informar o tipo para que a SDK funcione, só para poder ver aqui como que a gente desenha. Beleza? Fechou? Então, galera, é isso. Eu vou mandar ali no canal já já,

**Gustavo Akira Uekita:** Beleza,

**Guilherme Malinski:** tá? Os três épicos, esse aqui do backoffice, o do back end e os das telas aqui pra gente definir como que a gente puxa. Beleza?

**Gustavo Akira Uekita:** beleza.

**Guilherme Malinski:** Fechou,

**Thiago Lobo Da Silva:** Beleza.

**Guilherme Malinski:** galera?

**Luiz Morais:** Beleza,

**Guilherme Malinski:** Tamo junto. Valeu.

**Gustavo Akira Uekita:** Valeu,

**Luiz Morais:** valeu pessoal. Ciao.

**Guilherme Malinski:** Falou.

  
  

### **A transcrição foi encerrada após 00:42:29**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr