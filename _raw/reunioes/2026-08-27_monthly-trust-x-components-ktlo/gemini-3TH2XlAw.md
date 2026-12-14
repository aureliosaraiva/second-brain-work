# **ð Observações**  

 ago. 27, 2026

## **\[Monthly\] Trust x Components KTLO**

convidado [Core Components Ktlo](mailto:core-components-ktlo@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Monthly\] Trust x Components KTLO](https://calendar.google.com/calendar/event?eid=MXBjcGY4ZHQ2dmJqdGVvbzFscTQ5cm1wamRfMjAyNjA4MjdUMTIzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?usp=drive_web&tab=t.qj8891n0vnia) 

  
  

### **Resumo**

A reunião abordou atualizações de desenvolvimento, gestão de operações de Trust e estratégias para redução de custos.  
  
**Atualizações de Desenvolvimento e Testes**  
A centralização dos endpoints e a implementação do editor de etapas Lapis otimizaram os testes. As atualizações nos kits de desenvolvimento de software padronizaram os atendimentos de Trust.  
  
**Operações de Trust e Resiliência**  
A resiliência sistêmica reduziu o volume de chamados, superando incidentes de filas com ajustes de threads. A decisão tomada prioriza a criação de monitores métricos em vez de arquiteturas complexas.  
  
**Eficiência de Custos e Código**  
Os custos com GitHub Actions elevaram-se devido a revisões frequentes de códigos gerados por inteligência artificial. Novas diretrizes proibiram comentários desnecessários no código para evitar ineficiências na esteira de integração.

  
  

### **Decisões**

## **Alinhada**

  - **Categorização de habilidades de SDK definida** A categorização das habilidades de SDK será incluída como uma categoria no "me ajuda tec" para garantir a padronização do suporte.
  - **Transferência de suporte do Trust** A responsabilidade pelo suporte e atendimento de chamados do Trust será transferida para a equipe de Core Components.
  - **Centralização do atendimento via canal público** O canal "Core Components Public" foi estabelecido como o ponto de entrada oficial para triagem de todos os chamados e dúvidas de suporte, eliminando a dependência de mensagens diretas ou canais informais.
  - **Monitoramento de filas SQS priorizado** A estratégia imediata para garantir a saúde das filas SQS será a implementação de monitores e métricas, postergando refatorações arquiteturais complexas para um momento futuro, caso necessário.
  - **Política de comentários no código estabelecida** A equipe estabeleceu a diretriz de não adicionar comentários diretamente ao código, definindo que tais explicações devem ser inseridas na descrição do Pull Request.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=uage370m2qwhJoTwVBqlDxITOBEBMgUIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=uage370m2qwhJoTwVBqlDxITOBEBMgUIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Luiz Morais\] Compartilhar documentação: Compartilhar a documentação do projeto de automação com o Gabriel e o Samuel, incluindo informações sobre repositórios, requisitos de instalação e pré-requisitos da conta de consultor.
  - \[The group\] Padronizar suporte: Direcionar todas as demandas de suporte para o canal Core Components Public antes de abrir chamados, para que a equipe de Components realize uma pré-análise e determine a necessidade de intervenção.
  - \[The group\] Atualizar SDK: Atualizar a versão do SDK, visto que a versão atual está defasada e apresenta índices significativos de falhas.
  - \[Gustavo Akira Uekita\] Conversar Time App: Discutir com a equipe de mobile as atualizações necessárias na versão da Unico para futuras demandas de Trust.
  - \[Gustavo Akira Uekita\] Enviar Vídeos Unicap: Compartilhar vídeos demonstrando a experiência de uso e funcionamento da integração Unico.
  - \[Gustavo Akira Uekita\] Criar Tarefa Métricas: Cadastrar tarefa no backlog de Quick Wins para implementar monitoramento e métricas de SQS no projeto Trust.
  - \[O grupo\] Documentar Limite SQS: Adicionar registro sobre a necessidade de verificar o limite de threads sempre que o projeto passar por ajustes no SQS.
  - \[O grupo\] Monitorar Custos AWS: Analisar o painel de custos da nuvem ao implementar ou modificar funcionalidades para manter o controle financeiro.
  - \[Luiz Morais\] Criar Guard Pre-Push: Implementar uma verificação pré-push para remover comentários desnecessários do código antes da submissão.

  
  

### **Detalhes**

  - **PR e Endpoints de Assinaturas para CCBS**: Samuel Cezar Da Silva Chagas e Gabriel Da Costa Alves Junior discutiram a aprovação de uma pull request para CCBS de consignado, utilizando o mesmo endpoint para a criação de assinaturas ([00:01:33](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.p9qbmj20ohk8)). A solução centraliza o controle na equipe e substitui automações anteriores do Gir, alinhando-se ao uso de inteligência artificial para atendimentos autônomos ([00:02:41](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.7gy3ybxz0vbw)).
  - **Atualizações de SDK e Categoria no Trust**: Gabriel Da Costa Alves Junior direcionou a atenção para os atendimentos de Trust, incluindo biometria, documentoscopia e a atualização do SDK no "me ajuda tec" para padronizar as skills em uma categoria dedicada ([00:04:30](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.b1gx9gro2t5b)).
  - **Implementação do Novo SDK e Upload Personalizado da CAF**: Luiz Morais relatou o uso do novo SDK da CAF, com o desenvolvimento próprio das telas e utilização apenas do frame de captura de foto para manter o controle, em um processo semelhante ao adotado no Serasa ([00:05:34](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.gcky2ytgiv8a)). O upload de documentos estruturados também é realizado pela própria equipe ([00:07:10](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.mjvu7kywbp0w)).
  - **Restrições de Upload de Documentos na CAF**: Luiz Morais explicou que o upload de documentos na CAF aceita apenas arquivos PDF (como CNH digital do GOV.BR) ou fotos de identidades e CNHs. Para utilizar o upload próprio como padrão e evitar custos com a CAF, seria necessário lidar com a ausência de detecção automática de tipos de documentos ([00:09:08](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.dvlyf8d7yust)).
  - **Ferramenta de Testes Lapis Step Editor**: Luiz Morais apresentou a ferramenta de testes "lapis step editor", criada pelo time de orquestração (Mateus Cuva, Marcelinho e Felipell), que gera dados de teste com regras específicas e permite navegar diretamente para qualquer etapa do hub sem a necessidade de preencher os passos anteriores manualmente ([00:10:47](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.ahjyhyrgrbke)) ([00:14:54](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.sz70svg2fjrg)).
  - **Configuração e Uso do Lapis Step Editor**: Luiz Morais indicou que a utilização da ferramenta de testes exige a configuração de variáveis de ambiente com uma conta de consultor e senha do backoffice ([00:17:40](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.jwbm3kcx6k19)). O sistema emprega um recurso com endereços de e-mail (adicionando um sinal de mais) para gerar múltiplos leads cujos códigos de autenticação são direcionados para a mesma caixa de entrada ([00:18:59](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.9de1ttp87s)).
  - **Análise do Baixo Volume de Chamados de Trust**: Gabriel Da Costa Alves Junior questionou o volume de chamados de Trust, e Luiz Morais confirmou que a ocorrência de chamados diminuiu consideravelmente nas últimas semanas, possivelmente devido às melhorias de resiliência na orquestração ([00:22:34](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.lfilzks5miqz)).
  - **Direcionamento e Triação de Chamados de Trust**: Gabriel Da Costa Alves Junior, Luiz Morais e Gustavo Akira Uekita alinharam que os chamados de Trust recebidos em canais aleatórios ou mensagens diretas devem ser encaminhados inicialmente ao canal \`Core Components Public\` para triagem, resultando na abertura de um chamado oficial caso seja identificado um problema de produção em Components ([00:27:29](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.lnu4mt68b6t1)) ([00:32:51](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.jv5yiscfwh5h)).
  - **Erros de Câmera e Fallback de Provedores de Biometria**: Gabriel Da Costa Alves Junior e Gustavo Akira Uekita discutiram falhas de biometria e documentoscopia relacionadas à Único, destacando problemas em dispositivos onde a câmera não é habilitada ou identificada corretamente ([00:31:56](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.quoxkaygdanl)) ([00:35:40](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.lfz0c2z3om2d)). Gustavo Akira Uekita observou que o Serasa atua como fallback aceitando mais tentativas, enquanto a Único bloqueia previamente no front-end quando o dispositivo não atende aos padrões de segurança ([00:35:40](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.lfz0c2z3om2d)) ([00:37:57](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.4ugywtgapvc1)).
  - **Taxa de Invalidados na Recuperação de Conta e Versões do SDK**: Gustavo Akira Uekita apontou uma taxa de 37% de invalidados na recuperação de conta nas últimas semanas devido à utilização de versões antigas do SDK ([00:38:50](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.1spe25unr92v)). Gabriel Da Costa Alves Junior acrescentou que a atualização de versões de aplicativos móveis exige a propagação por dez versões menores para abranger toda a base de dispositivos ([00:40:04](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.gdbk6iqe5lg2)).
  - **Migração para a Único e Atualizações no iOS**: Gustavo Akira Uekita detalhou a migração para a Único, mencionando que a atualização no iOS exigirá alinhamento com o time de aplicativos para alterar a versão do Xcode na compilação do binário ([00:42:15](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.s9n1gjarv0bh)). A Único será implementada inicialmente na recuperação de conta na semana seguinte, sob o controle do orquestrador ([00:43:33](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.vldouguixirx)).
  - **Incidente de Congestionamento em Filas SQS no Ambiente de Staging**: Gustavo Akira Uekita relatou um incidente em staging no qual as filas SQS acumularam um atraso de 30 minutos devido à inclusão de novas filas do Smart OCR da CAF sem o redimensionamento de threads no container de mensagens simples, gerando escassez de threads ([00:45:58](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.ac208clx0m6d)). O problema foi solucionado com o aumento do limite de threads por fila de 10 para 20 ([00:49:40](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.rezoa35k0f9)).
  - **Monitoramento de Filas SQS e Decisão sobre Resiliência**: Gustavo Akira Uekita e Luiz Morais debateram a criticidade das filas SQS como ponto único de falha no sistema do Trust ([00:53:19](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.bhd6nbckshza)). A decisão consensual foi criar monitores e métricas para garantir visibilidade imediata, descartando arquiteturas complexas como multi-região ou padrão Outbox neste momento para evitar custos excessivos e atrasos nas entregas atuais ([00:55:42](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.bmz0pewfua3s)).
  - **Aumento nos Custos de AWS e GitHub Actions**: Luiz Morais pontuou preocupações com os custos elevados da AWS e revisões de código ([00:57:24](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.vkvu56iwez92)). Gustavo Akira Uekita e Luiz Morais concluíram que os gastos com ações do GitHub aumentaram devido à alteração no fluxo de desenvolvimento, onde revisões e correções demandam envios frequentes de código em pull requests gerados por inteligência artificial ([00:58:29](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.z65gir81yb)).
  - **Implementação de Mecanismo de Verificação para Pré-Push**: Luiz Morais sugeriu a criação de um mecanismo de verificação (\*guard\*) para a etapa de pré-push com o intuito de otimizar o código antes do envio ([00:59:24](https://docs.google.com/document/d/1tpcQk5COcUkTX_g9CjjT_gEx5TQ_X2objT33TH2XlAw/edit?ouid=108913238464406425154#heading=h.6w3vyck2yigh)). Gabriel Da Costa Alves Junior e Gustavo Akira Uekita apontaram que a remoção manual de comentários gerados pelo assistente Claudinho obriga a reexecução de toda a esteira de testes e compilação , evidenciando a ineficiência do processo atual e a necessidade de automação.
  - **Diretrizes para Tratamento de Comentários e Descrição de Pull Requests**: Gustavo Akira Uekita compartilhou que já adotou uma regra restritiva em seu ambiente de trabalho para impedir que o assistente insira comentários desnecessários no código . A orientação acordada entre as pessoas participantes é instruir o assistente a abster-se de comentários no código e direcionar quaisquer explicações necessárias para a descrição do Pull Request, conforme reforçado por Gabriel Da Costa Alves Junior .
  - **Avaliação do Comportamento e Limitações do Assistente em Revisões**: Gustavo Akira Uekita e Luiz Morais analisaram o comportamento do assistente nas respostas de Pull Requests, caracterizando as interações como semelhantes ao desempenho de estagiários que carecem de contexto sistêmico, ignoram preocupações com integração e limitam-se estritamente à execução técnica pontual sem avaliar impactos adicionais .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=uage370m2qwhJoTwVBqlDxITOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 27, 2026

## **\[Monthly\] Trust x Components KTLO - Transcrição**

### **00:01:33**

  

**Samuel Cezar Da Silva Chagas:** Bom dia, Gabriel.

**Gabriel Da Costa Alves Junior:** Bom dia.

**Samuel Cezar Da Silva Chagas:** Bom dia. Será que o pessoal vai vir?

**Gabriel Da Costa Alves Junior:** Por enquanto não.

**Samuel Cezar Da Silva Chagas:** É, Henrique,

**Gabriel Da Costa Alves Junior:** O

**Samuel Cezar Da Silva Chagas:** eu vi que tinha rejeitado

**Gabriel Da Costa Alves Junior:** é

**Samuel Cezar Da Silva Chagas:** ali.

**Gabriel Da Costa Alves Junior:** só acostumava fazer reunião cedo no Trust.

**Samuel Cezar Da Silva Chagas:** Como é que é? Não entendi.

**Gabriel Da Costa Alves Junior:** Trust não tinha costume de fazer reunião cedo.

**Samuel Cezar Da Silva Chagas:** É, né? Essa galera tá até entrando ainda. Então,

**Gabriel Da Costa Alves Junior:** Acho que essa reunião aqui.

**Samuel Cezar Da Silva Chagas:** aquela aquela skill que você que eu aprovei a PR hoje ali, pelo que eu entendi,

**Gabriel Da Costa Alves Junior:** Hum.

**Samuel Cezar Da Silva Chagas:** para CCBS de consignado, ele bate naquele end point/ signatures ali, né, que é o que cria assinaturas, né?

**Gabriel Da Costa Alves Junior:** É, é o mesmo end point que aquela skill que você que você tinha feito lá de generate signature faz para consignado,

**Samuel Cezar Da Silva Chagas:** Uhum.

  
  

### **00:02:41**

  

**Gabriel Da Costa Alves Junior:** para auto equity é outro, é o que eu criar envelope.

**Samuel Cezar Da Silva Chagas:** Essa de consignado, pelo que eu vi ali na skill, ela vai fazer mais ou menos a mesma coisa que aquela automação do Gir já tá fazendo pra

**Gabriel Da Costa Alves Junior:** Eu

**Samuel Cezar Da Silva Chagas:** gente. V. Se eu não me engano, é isso. Ele vê se já tem assinatura. Eh, se não tem, acho que ele tenta bater nesse end point ali, mas é bom que fica, fica aqui dentro de casa, né? A gente tem mais controle sobre ela aqui.

**Gabriel Da Costa Alves Junior:** prefiro.

**Samuel Cezar Da Silva Chagas:** É,

**Gabriel Da Costa Alves Junior:** Eu prefiro.

**Samuel Cezar Da Silva Chagas:** eu também, eu também prefiro. Qualquer coisa que mudar no meio do caminho,

**Gabriel Da Costa Alves Junior:** Eh,

**Samuel Cezar Da Silva Chagas:** a gente mesmo já altera, não fica dependendo de ninguém.

**Gabriel Da Costa Alves Junior:** então, eh, até porque com tudo isso que a gente tá fazendo aqui,

**Samuel Cezar Da Silva Chagas:** Угу.

**Gabriel Da Costa Alves Junior:** vai substituir praticamente qualquer outro atendimento, né? E fica, sei lá, é que ficou um pouco ambígo também.

  
  

### **00:03:38**

  

**Gabriel Da Costa Alves Junior:** vai para N1, vai para N2, mas agora a gente tem o fluxo automático, o o atendimento autônomo ali. Então, N2 é uma pessoa, talvez trabalhando seguindo um processo que a gente definiu,

**Samuel Cezar Da Silva Chagas:** Ne.

**Gabriel Da Costa Alves Junior:** mas agora a gente tem também a IA do nosso lado. Então, aí assim e a e haviam cards ali parados com isso.

**Samuel Cezar Da Silva Chagas:** Hum. Que a automação deles não conseguiu.

**Gabriel Da Costa Alves Junior:** Então,

**Samuel Cezar Da Silva Chagas:** Ah, tá, né? Ó,

**Gabriel Da Costa Alves Junior:** mas dessa foi aí,

**Samuel Cezar Da Silva Chagas:** eu tava vendo a skill ali,

**Gabriel Da Costa Alves Junior:** deixa eu ver.

**Samuel Cezar Da Silva Chagas:** a PR. Eu, cara, eu acho que eu nem eu nem sabia daquele mecanismo de como fazia pro pros ARs.

**Gabriel Da Costa Alves Junior:** Hum.

**Samuel Cezar Da Silva Chagas:** Eu ficava perdidão quando era uma AR ali. Aí na PR ali, eu vi,

**Gabriel Da Costa Alves Junior:** Ah,

**Samuel Cezar Da Silva Chagas:** ó. Então era só fazer isso

**Gabriel Da Costa Alves Junior:** é, não,

  
  

### **00:04:30**

  

**Samuel Cezar Da Silva Chagas:** aqui.

**Gabriel Da Costa Alves Junior:** é simples aí. Já deixa eu ver. Ah, já foi resolvido dois ontem com isso aí.

**Samuel Cezar Da Silva Chagas:** Bom, bom demais.

**Gabriel Da Costa Alves Junior:** Resolvido mesmo.

**Samuel Cezar Da Silva Chagas:** Ótimo.

**Gabriel Da Costa Alves Junior:** Deinado. Legal.

**Samuel Cezar Da Silva Chagas:** Bom

**Gabriel Da Costa Alves Junior:** Agora vamos começar com de Trust.

**Samuel Cezar Da Silva Chagas:** dia.

**Gabriel Da Costa Alves Junior:** Vou vou voltar a atenção um pouco agora pros atendimentos de Trust porque é raro, mas ainda acontece, né, enxergar alguma coisa de biometria,

**Samuel Cezar Da Silva Chagas:** Aham.

**Gabriel Da Costa Alves Junior:** documentoscopia, além da da atualização do SDK, que agora tá no meio ajudatec também, a gente pode incluir aquelas skill de SDK como uma categoria, aí fica tudo padrãozinho, né?

**Samuel Cezar Da Silva Chagas:** M.

**Gabriel Da Costa Alves Junior:** Tudo tudo no tudo no me ajuda tec vai passar pelo categorizador com skill dedicado aí

**Samuel Cezar Da Silva Chagas:** Boa. Vai ficar top.

**Gabriel Da Costa Alves Junior:** inclusive.

**Samuel Cezar Da Silva Chagas:** Tá ficando já.

**Gabriel Da Costa Alves Junior:** Oi.

**Samuel Cezar Da Silva Chagas:** Vai ficar top.

  
  

### **00:05:34**

  

**Gabriel Da Costa Alves Junior:** Ah,

**Samuel Cezar Da Silva Chagas:** Já tá ficando.

**Gabriel Da Costa Alves Junior:** tá lá os board só tem só tem Trust

**Samuel Cezar Da Silva Chagas:** Uhum. Né? Eu vi,

**Gabriel Da Costa Alves Junior:** agora

**Samuel Cezar Da Silva Chagas:** eu tô com board aberto aqui. Correu um erro. SDK e SDK.

**Gabriel Da Costa Alves Junior:** aí. Se Trust entrar hoje, eu ia perguntar para eles, tipo, é que eles fazem. Bom dia, Luiz.

**Luiz Morais:** Bom dia, pessoal.

**Samuel Cezar Da Silva Chagas:** Bom dia,

**Luiz Morais:** demora.

**Samuel Cezar Da Silva Chagas:** Yeah.

**Luiz Morais:** Começamos. Na verdade, eu tô usando CAF, novo SDK. E tem umas novas telas aqui.

**Gabriel Da Costa Alves Junior:** M.

**Luiz Morais:** Tá legal, tá bem legal, porque praticamente a gente só tem a tela de capturar foto, que é deles. O resto a gente desenvolveu e é mais tranquilo porque a gente consegue ver tudo que tá acontecendo, né?

**Gabriel Da Costa Alves Junior:** Isso foi um isso foi

**Luiz Morais:** Mais legal.

**Gabriel Da Costa Alves Junior:** um algo que a gente tava no Serasa também fazia algo assim, né?

  
  

### **00:07:10**

  

**Gabriel Da Costa Alves Junior:** será precisar usar o wizard deles e desenvolver tudo do nosso lado pra gente sabe assim, só usar realmente só o frame da captura ali para ter

**Luiz Morais:** Eh, sabe o que eu tava vendo?

**Gabriel Da Costa Alves Junior:** o controle de todas as outras, né?

**Luiz Morais:** Boa. Aí será legal. A Ceras não tem hoje, né? Mas para ele desenvolver seria legal.

**Gabriel Da Costa Alves Junior:** Tem não, não. O serasa tem como fazer isso. Eles têm suporte para isso,

**Luiz Morais:** Já.

**Gabriel Da Costa Alves Junior:** mas a gente não fez.

**Luiz Morais:** Hum. Legal. A câmera caiu aqui pela volta. Ah, na verdade desabilitou sem querer aqui. อ

**Luiz Morais:** Tem sim. Legal. Não tinha parado a questão do serasa não. Agora eu tinha visto dias atrás e assim no CAF a gente o upload é nosso, a gente não usa SDK de front deles. E aí o documento estruturado, o upload também já é nosso. Então só só vai usar o a captura por câmera na Então,

**Gabriel Da Costa Alves Junior:** M.

**Luiz Morais:** a gente já tem esse upload nosso,

**Gabriel Da Costa Alves Junior:** M.

**Luiz Morais:** já tá funcionando, a gente tá validando ele, o pessoal já começou a usar, tá funcionando direitinho.

  
  

### **00:09:08**

  

**Luiz Morais:** Então, a gente poderia colocar ele como default, que a gente não pagaria upload eh com a CAP, né? Agora teria o porém que a gente o upload nosso não tem o a detecção de tipo ou a gente poderia ficar com uma CAF aceitando apenas um tipo que é o PDF do CNH GOV. ou se a gente acetasse mais tips, a gente precisaria colocar uma opção pro usuário informar, já que a gente não tem essa essa

**Gabriel Da Costa Alves Junior:** Upload para

**Luiz Morais:** detecção.

**Gabriel Da Costa Alves Junior:** onde?

**Luiz Morais:** O upload de documento hoje na CAF só aceita PDF e CNH em PDF,

**Gabriel Da Costa Alves Junior:** Ah, tá. Só sim digital não.

**Luiz Morais:** o documento digital.

**Gabriel Da Costa Alves Junior:** DNI,

**Luiz Morais:** Sim. Ainda não

**Gabriel Da Costa Alves Junior:** essas coisas não só CNH.

**Luiz Morais:** enregar.

**Gabriel Da Costa Alves Junior:** Humum. Mas, mas e tira foto é mais aceita outros

**Luiz Morais:** Não, a foto aceita. A falta aceita eh identidade,

**Gabriel Da Costa Alves Junior:** RG.

**Luiz Morais:** TNH, sim. Outros.

**Gabriel Da Costa Alves Junior:** Tá. E a gente tem um upload, acredita? upload dela próprio.

**Luiz Morais:** É, deixa eu puxar um aqui para vocês verem.

  
  

### **00:10:47**

  

**Luiz Morais:** Foi com vocês que eu tinha falado dessa tela aqui do lápis step editor? Não. Olha que legal aqui,

**Gabriel Da Costa Alves Junior:** No.

**Luiz Morais:** ó. a gente eh além de gerar dados, clica aqui, ele gera dados com a mesma regra, por exemplo, data de nascimento com mais de 50 anos, senão não passa nos MOC. A placa essa daqui, outras placas não funcionam. CPF começando com nove você gera vários dados aqui já cai no ponto de preencher o lead

**Gabriel Da Costa Alves Junior:** Já vai preenchido.

**Luiz Morais:** nesse caso aqui ainda não.

**Gabriel Da Costa Alves Junior:** Угу.

**Luiz Morais:** Só se você já tiver preenchido uma vez ele pega do cash como eu tava aqui, ó. Mas aí se você não tava ele ele começa do zero. Mas sabe mais é legal aqui, Tá home. Depois que você já cria um lead, eh, se você pesquisar, ele fica aqui. Deixa eu procurar um aqui, ó. Aqui você vê todas as informações do lead, ó. Cp, o e-mail, a versão, a placa que você usou. Yeah. Na verdade, todas é muita coisa, né? Ah, mas tem bastante informação aqui. Quando você vem em backofs, esses botõezinhos foi eu que criei, inclusive esse daqui em cima.

  
  

### **00:12:11**

  

**Luiz Morais:** Eh, você é que não foi? Ele tá redirecionando, eu acho. Não, agora foi. Vamos lá. Clicando em backoffice, aí você obviamente vai pro backoffice da pessoa que você vê mais detalhe da proposta, dados do veículo, o documento que ele subiu aqui, o documento de identidade dele. Pode visualizar. Eu tô achando muito teste por aqui.

**Samuel Cezar Da Silva Chagas:** Nem prático,

**Gabriel Da Costa Alves Junior:** M.

**Luiz Morais:** Eh,

**Samuel Cezar Da Silva Chagas:** né?

**Luiz Morais:** e outra coisa legal aqui, ó, aqui você já cai na nova experiência dele, que é o step atual que ele tá. No caso, como eu cliquei em sair lá, eu vou ter que fazer o login aqui do do CPF, por isso que vai cair direto, mas se já tiver logo, vai cair direto no estado que eu estou, biometria, documentoscopia, etc. E aqui hub você cair no hub dele carregar, tá vendo? Opa, fechei sem querer. Ah, não vou conseguir mostrar não. Vou ter que fazer login. Vou pegar rapidinho aqui.

**Gabriel Da Costa Alves Junior:** A gente já a gente testou o fluxo algumas vezes, mas assim digitando tudo na mão mesmo.

  
  

### **00:13:44**

  

**Gabriel Da Costa Alves Junior:** Vai lá num num gerador de num gerador de CPF qualquer,

**Luiz Morais:** Já fí,

**Gabriel Da Costa Alves Junior:** gera lá, coloca

**Luiz Morais:** no começo era assim, mas agora você vai ver, tem uma coisa mais legal ainda. Deixa eu só pegar o código aqui. Eu comecei 5 minutos para fazer agora para fazer um teste de documentoscopia. Se você já fez um teste anterior, é 5 segundos. Pera aí, viu? Rapidinho. Isso aqui é é pela primeira vez, né, que você vai ter que fazer o o lead para encher. Então você gasta mais coisas. Então você já tendo, assim que você cria o lead aqui naquele gerador lá, pá, você clicou aqui, geração de dados, aí você preenche aqui até a oferta. Quando você terminou a oferta, pronto, o líder já tá. Você não precisa mais como antes ficar indo até o step que você queria. Você já pode vir direto aqui, ó. Voltar de novo. Lembrando que eu tô no lápis step editor.

**Gabriel Da Costa Alves Junior:** Mhm. M.

**Luiz Morais:** Você não.

**Gabriel Da Costa Alves Junior:** Hum.

**Luiz Morais:** Então, seguindo, você não precisa mais ir preenchendo todos os steps,

  
  

### **00:14:54**

  

**Gabriel Da Costa Alves Junior:** até chegar onde que você quer,

**Luiz Morais:** um por um até chegar onde você precisa.

**Gabriel Da Costa Alves Junior:** você vai

**Luiz Morais:** Você pode vir direto no hub.

**Gabriel Da Costa Alves Junior:** direto.

**Luiz Morais:** Tá? E por exemplo, eu quero direto documento, tá vendo?

**Gabriel Da Costa Alves Junior:** Ah, isso é legal, hein?

**Luiz Morais:** É muito legal, né?

**Gabriel Da Costa Alves Junior:** Isso é bom

**Luiz Morais:** Não. Outra coisa mais legal, vocês vão ver,

**Gabriel Da Costa Alves Junior:** demais.

**Luiz Morais:** ó. Pera aí, ó. Eu vou fazer aqui a documentoscopia toda. Eh, vou no documento upload assim mais rápido.

**Gabriel Da Costa Alves Junior:** Ai, agora sim. Tá ali bonitinha. Eu sei que você falou,

**Luiz Morais:** É a telinha nova. É, daqui a pouco eu mostro mais ela.

**Gabriel Da Costa Alves Junior:** né?

**Luiz Morais:** Mas ó, que legal, eu fiz um teste, né? Aí, beleza, acabei. Se eu continuar,

**Gabriel Da Costa Alves Junior:** Угуm.

**Luiz Morais:** eu vou para já para outro step aqui. O legal, antes precisaria ficar eh criando outro lead. Agora não precisa mais.

  
  

### **00:15:44**

  

**Luiz Morais:** Pode vir aqui, ó. Venho aqui no step que eu utilizei. Deixa eu atualizar aqui, ó. O step que eu utilizei que é aqui, ó. Ident document upload. Já tá completed, então posso vir e colocar ele pend novamente, salvar e olha lá, entrar no hubby dele novamente já tá aberto de novo a documentoscopia. Posso vir e fazer uma nova de novo, sem precisar criar novo lead, tá vendo? Isso aqui é muito legal, né?

**Gabriel Da Costa Alves Junior:** Nossa, não,

**Samuel Cezar Da Silva Chagas:** Agiliza muito,

**Gabriel Da Costa Alves Junior:** isso aí, isso aí é legal porque tem os ends,

**Samuel Cezar Da Silva Chagas:** hein?

**Gabriel Da Costa Alves Junior:** né, para poder fazer os steps, poder voltar tudo,

**Luiz Morais:** É assim muito

**Gabriel Da Costa Alves Junior:** cancelar, mas assim, e é um projetinho que eu vi ele que tá rodando local,

**Luiz Morais:** mais não.

**Gabriel Da Costa Alves Junior:** é um projetinho que você montou.

**Luiz Morais:** Esse daqui é do time de orquestração. Eh, Mateus Cuva, Marcelinho, Felipell, eles criaram isso daqui. Aí eu como tô utilizando bastante eu fiz só pequenas melhorias, inclusive esses últimos botões colocar aqui que eu coloquei algumas posições, ele tava meio em outros lugares.

  
  

### **00:16:50**

  

**Luiz Morais:** Só arrumadinha, acrescentei esses botões mais úteis aqui. De novo experiência já tinha, mas tava meio

**Gabriel Da Costa Alves Junior:** Ah,

**Luiz Morais:** bagunçadinho.

**Gabriel Da Costa Alves Junior:** essa é a nova forma de testar que os que o Natan tinha falado pra gente, Samuel.

**Samuel Cezar Da Silva Chagas:** É, é

**Gabriel Da Costa Alves Junior:** A gente tá tem a forma antiga que é manual,

**Samuel Cezar Da Silva Chagas:** sim,

**Luiz Morais:** Boa.

**Gabriel Da Costa Alves Junior:** mas é a forma que quem não é de orquestração tava fazendo até então.

**Samuel Cezar Da Silva Chagas:** isso.

**Gabriel Da Costa Alves Junior:** Aí, mas isso aí, nossa, eu muito facilito,

**Luiz Morais:** É muito legal.

**Gabriel Da Costa Alves Junior:** hein?

**Samuel Cezar Da Silva Chagas:** Exatamente.

**Gabriel Da Costa Alves Junior:** Ô, que era chato você faz. Ah, tem lá,

**Luiz Morais:** Assim,

**Gabriel Da Costa Alves Junior:** tem no tinha lá 20 cenários para testar,

**Luiz Morais:** poxa, 20 links.

**Gabriel Da Costa Alves Junior:** pô. Foi mesmo.

**Luiz Morais:** É. Imagina esses que são mais na frente como contra,

**Gabriel Da Costa Alves Junior:** Ah,

**Luiz Morais:** etc, etc. Agora não precisa mais ir um por um, é só você ir direto aqui, ó.

  
  

### **00:17:40**

  

**Luiz Morais:** Direto de renda aqui, ó. É isso.

**Gabriel Da Costa Alves Junior:** isso é bom.

**Luiz Morais:** É muito legal.

**Gabriel Da Costa Alves Junior:** Tem alguma doc, alguma coisa para pra gente entender melhor? Eu já tenho umas aqui, mas não sei se é a mesma.

**Luiz Morais:** Esse carinha ele não é tão complicado. Ele no ritmo dele. Você pode até pedir pro Claudinho assim, ó, lê o ritmo e sube. suba localmente.

**Gabriel Da Costa Alves Junior:** Auto equity workfow

**Luiz Morais:** Ele é simples. É, mas aqui essas URLs podem mudar, elas não têm, ó, ele fica no eh auto workflow. É só URL aqui com repositório. O repositório fica dentro do, se eu não me engano, é o lowan application. Eh, vou passar a documentação para vocês. Ela já tem algumas informações, repositório, como instalar e pré-requisitos, mas principal pré-requisito é de conta de

**Gabriel Da Costa Alves Junior:** Угуm.

**Luiz Morais:** consultor. Você precisa ter a conta que você usa no mesmo do backoffice, mesma senha do backofice sua. você precisa colocar nas ENVs, porque para ele criar algumas coisas, ele vai utilizar esse login de consultor para ele usar isso daqui, ó, sua geração de dados, por exemplo.

  
  

### **00:18:59**

  

**Luiz Morais:** Aí coloca o seu e-mail aqui. Aí quando você coloca assim, ó, seu e-mail mais qualquer coisa antes do arro,

**Gabriel Da Costa Alves Junior:** Угуm.

**Luiz Morais:** ele vai ignorar. E aí quando ele vai enviar o código, como ele faz? é o comportamento do Gmail, na verdade padrão. Quando ele vai enviar o código, ele ignora qualquer coisa entre o mais e o @ e manda pro seu e-mail o código de autenticação. E assim permite que você faça vários leads com e-mails diferentes, que não vai aceitar o segundo lead com o seu mesmo e-mail. E assim você pode criar vários leads, toda vez que você for fazer a autenticação, vai cair sempre o código no seu e-mail.

**Gabriel Da Costa Alves Junior:** Mas aí, pera aí. Eh, isso já é automático aí? Ah, substituição se perde tá bom.

**Luiz Morais:** Já você coloca o CPF lá na Zems, não, desculpa,

**Gabriel Da Costa Alves Junior:** Ele já

**Luiz Morais:** você coloca teu e-mail,

**Gabriel Da Costa Alves Junior:** trazum.

**Luiz Morais:** você coloca seu e-mail na Zems e aí ele já faz isso

**Gabriel Da Costa Alves Junior:** Maravilha.

**Luiz Morais:** automaticamente.

**Gabriel Da Costa Alves Junior:** Maravil nessa questão do e-mail, mas aí aí a gente testa mais.

  
  

### **00:19:59**

  

**Luiz Morais:** Isso vai dar um erro se você não tiver cadastro de consultor aqui no backofice,

**Gabriel Da Costa Alves Junior:** Ah\!

**Luiz Morais:** se login não for de consultor, se não for, se der erro, não vai dizer que seu login não tem as bras. Aí você vai lá e pede para alguém de orquestração. No meu caso foi o Vinícius que habilitou o login de consultor. Coisa simples. Habilita seu login de consultor, depois sobe novamente. Ele vai preencher na Z, ele vai pedir um um person ID, vai pedir um algumas coisinhas básicas que a gente cria.

**Gabriel Da Costa Alves Junior:** M.

**Luiz Morais:** Engendo, ele pede um láp lápid. Acho que não. Acho que só peça um ID, seu e-mail, a senha do seu e-mail no decosto. Não entendi muito bem porque ele pede isso, mas pelo menos até a época que eu configurei o ambiente, ele pediu. Essa tela aqui eu nunca entrei, nunca entrei muito. Mais ass mesmo, geração de dados e Auto active workflow. Quando você utiliza um lead, ó, ele já fica com lead aqui. Salva acho que em local story. Bem legal.

**Gabriel Da Costa Alves Junior:** Cara,

  
  

### **00:21:11**

  

**Luiz Morais:** Achei ajudou bastante.

**Gabriel Da Costa Alves Junior:** bacana.

**Luiz Morais:** Ajudou demais porque eu fiz uns 30 testes um dia desse aí fosse manualmente. Antes com certeza ia fazer menos teste com certeza fazer menos. os testes e ia gastar mais tempo

**Gabriel Da Costa Alves Junior:** Mas tem fora realmente igual você falou,

**Luiz Morais:** ainda.

**Gabriel Da Costa Alves Junior:** ah, vou lá testar contrato que provavelmente a gente vai precisar testar, vai precisar manter em breve.

**Luiz Morais:** Eu preenchia no começo, eu preenchia vários steps até chegar lá. Era bemo.

**Gabriel Da Costa Alves Junior:** E é biometria, nossa, não, não, realmente. He, deixa eu perguntar. Eh, isso aí muito legal, mas eh eu tô eu tô com uma dúvida, Luiz. Eh, eu apresentei para para vocês lá, a gente apresentou o o que a gente tá fazendo no momento, né, que é aplicando automação em várias questões aqui também, principalmente no atendimento a chamadas. A gente chegou num ponto bem do equilíbrio bacana ali já. eh a gente mais acompanha hoje o resultado de tudo e tá colhendo métricas disso. Então a gente já começou a ter um pouco mais de tranquilidade para tratar outras questões.

  
  

### **00:22:34**

  

**Gabriel Da Costa Alves Junior:** E algo que eu tenho de vez em quando eu converso com a Akira, pessoal, eh, trust, não, raramente chega alguma coisa de trust pra gente tratar aqui. nem teríamos condição, na verdade, há tempos atrás, de de de atuar com certa agilidade ali para poder resolver algum problema. Agora talvez a gente consiga. Eh, então queria ver com você se o volume baixo de chamadas de trust é realmente estabilidade das soluções ou vocês ainda estão atuando em bastante coisa, eh, até pela falta de capacit capacity que a gente tinha antes.

**Luiz Morais:** A gente ainda tá com o costume de quando aparece atuar, mas tem aparecido bem pouco, cara. Assim,

**Gabriel Da Costa Alves Junior:** Uhum.

**Luiz Morais:** nas últimas duas semanas, eu acho que eu só atuei em uma coisa. Eu esqueci quem foi que me chamou. Acho que foi Luana da Chic Luana, mas nem era problema, nem era problema de Trust, era tava com proposta travada, mas era o Kong que quando ela ia consultar o Kong tava dando erro e ela não conseguia ler e aí não, eles não tava com retry lá, mas realmente eu tenho sentido que reduziu bastante.

**Gabriel Da Costa Alves Junior:** Ok.

**Luiz Morais:** Pode ter sido.

  
  

### **00:23:59**

  

**Luiz Morais:** essas resiliências que a gente tá colocando de orquestração, né? Quando um provider dá problema, a gente joga no outro e aí a pessoa não vai reclamar porque, por exemplo, quando será já tá fora, a único vai lá e assume, né? Não pode ter sido isso. Tomara aí que com o CAF também na documentoscopia, desculpa, isso reduz ainda mais.

**Gabriel Da Costa Alves Junior:** Ah, maravilha. Ah, tá beleza. Não é que Ah,

**Luiz Morais:** realmente

**Gabriel Da Costa Alves Junior:** tranquilo. É porque se como a ideia agora é a gente definir

**Luiz Morais:** reduziu.

**Gabriel Da Costa Alves Junior:** estratégias para poder atender chamados automaticamente. Então, se Trust tiver chegando chamados para vocês ir atendendo, a gente pode ir combinando aí a passagem deles para cá, pra gente fazer a ideia inicial de KTLO, que era essa, né? Então, a gente já fez isso para alguns contextos. Se Trust estivesse com algum gargalo nesse sentido, acho que a gente ia começar a atuar mais agilidade. Agora, eh, mas que bom que tá assim. Contrato também é assim,

**Luiz Morais:** Perfeito.

**Gabriel Da Costa Alves Junior:** durante esse tempo a gente foi implementando várias soluções em causa raiz.

  
  

### **00:25:08**

  

**Gabriel Da Costa Alves Junior:** Então, no geral, as coisas estão funcionando melhor para todo mundo, eu

**Luiz Morais:** Graças a Deus.

**Gabriel Da Costa Alves Junior:** acho.

**Luiz Morais:** Não, perfeito. Então, já que tá mais tranquila para vocês, acho que faz sentido até a gente não pegar mais, já passar para vocês, senão a gente vai acabar, como tá pouco, a gente vai acabar pegando todos, não chegando nada,

**Gabriel Da Costa Alves Junior:** né?

**Luiz Morais:** né?

**Gabriel Da Costa Alves Junior:** O negócio se vocês estivessem atendendo chamados de trust, ah, talvez para para livrar KTLO, como era no como foi no começo, eh, vamos alinhar de a gente já começar puxando algumas coisas aí, se tiver com recorrência de alguns problemas, a gente até estudar causa, soluções de causa raiz, até chamado mesmo. Ah, porque a gente, a ideia é essa, é esses times que a gente dá suporte, a gente já poder tornar tudo isso agnóstico aí. E que eu ia

**Luiz Morais:** Вот.

**Gabriel Da Costa Alves Junior:** falar, é uma das e uma das iniciativas aqui que eu que a gente se dispôs a fazer foi foi isso mesmo. Vocês viram lá que naquele naqueles gráficos que eu mostrei que contrats tem muito mais atuação, muito mais esquivos, muito mais agentes trabalhando, Trust quase nada.

  
  

### **00:26:34**

  

**Gabriel Da Costa Alves Junior:** Então,

**Luiz Morais:** dar trabalhinho a vocês.

**Gabriel Da Costa Alves Junior:** o dobro daquilo lá agora, tá? E bom dia,

**Luiz Morais:** Pronto.

**Gabriel Da Costa Alves Junior:** que Trust é quase nada,

**Luiz Morais:** Aí,

**Gabriel Da Costa Alves Junior:** mas se for tiver algum gargalo,

**Luiz Morais:** ó.

**Gabriel Da Costa Alves Junior:** alguma coisa, talvez já consiga ir combinando de puxar para

**Gustavo Akira Uekita:** Bom dia, pessoal. Desculpa demora,

**Gabriel Da Costa Alves Junior:** cá.

**Luiz Morais:** Bom dia.

**Gustavo Akira Uekita:** tava resolvendo um belo lá pro time de alto fim.

**Luiz Morais:** Ó, a tava até inclusive discutindo um assunto parecido. do eh air, eles falaram aqui, vou resumir que eu tô falando, mas o Gabriel tava falando isso já. E lá tá mais tranquilo, faz sentido a gente eh encaminhar para eles. Eu iria até tava com uma palavra aqui, uma pergunta na boca da língua, na ponta da língua. Eh, mas antes a gente normalmente tem pego quando alguém procura pelo slack, né? Acho que eu nunca puxei um chamado lá do do board.

**Gustavo Akira Uekita:** Eu já puxei um outro,

**Luiz Morais:** Aquira acho que nunca puxou também não, né, Kira?

  
  

### **00:27:29**

  

**Luiz Morais:** É mais quando alguém chama a gente, mas faz tempo,

**Gustavo Akira Uekita:** mas faz tempo

**Luiz Morais:** né? E porque o pessoal tá meio acostumado que já estava acostumado a chamar aquilo,

**Gustavo Akira Uekita:** já.

**Luiz Morais:** já estava acostumado a me chamar ou que me vê em alguma Trust coisa parecida, aí vai chamar a gente. Mas pelo que eles estão falando agora, compensa a gente encaminhar para eles. Esse canal Core Components Public seria o canal ideal,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** porque nem sempre o pessoal vai abrir um chamado, não. Muitas vezes eles querem entender se é um problema real. Aí se for é que eles abrem um chamado.

**Gustavo Akira Uekita:** O que que a gente faz agora, Akira? A gente pega as pessoas que chamam a gente lá no DM ou em outro canal, como por exemplo hoje pessoal de Altofim chamou a gente no canal de Risk Solutions. Ã, então a gente redireciona eles para core components public e a gente analisa se faz sentido ir para Components ou essa é uma tarefa nossa. Por quê? Porque tem dois tipos de tarefas, tá? Tem as tarefas de que estão em desenvolvimento, né?

  
  

### **00:28:34**

  

**Gustavo Akira Uekita:** que a parte, por exemplo, de staging, etc. Que pode ter quebrado para alguém. Então esse setado é faminos tecnicamente como como pode ser algo em produção que realmente aí seria de pessoal de components. Então é bom a gente redirecionar pro de qualquer canal para core Components public e aí a gente leva em direção. Se a gente diagnosticar que é a parte de Components a gente marca Components a gente a gente continua com o nosso próprio

**Luiz Morais:** Boa. É isso aí. Aí no caso agora se for de Components a gente já encaminha já,

**Gustavo Akira Uekita:** desenvolvimento.

**Luiz Morais:** porque como o volume tá baixo, como eu falei aqui, acho que se o volume baixo assim, a gente pode acabar pegando todos em vez de apoiar.

**Gabriel Da Costa Alves Junior:** Ja.

**Luiz Morais:** Faz mais sentido agora.

**Gustavo Akira Uekita:** Sim.

**Gabriel Da Costa Alves Junior:** Porque eh só um adendo aqui. Ah, então a gente ah tem atuado para poder automatizar atendimento a

**Gustavo Akira Uekita:** Угуm.

**Gabriel Da Costa Alves Junior:** chamados. Então vocês lembram lá do do do diagrama que eu mostrei? Contrax já tá bem coberto, né?

  
  

### **00:29:42**

  

**Gabriel Da Costa Alves Junior:** Tem já tem skill, praticamente resolvendo bastante coisa já. Então agora a gente tem um pouquinho mais de liberdade e de tempo para poder dar mais suporte para outros contextos. Trust nunca foi de dar muito problema, mas eu sei que vocês eles atendem coisas eh até pela falta de capacity que a gente tinha antes, tá? Então, o ideal é que todos os times de Components, eles a gente possa implementar automações para atendimento a chamados deles, tá? Então, se vocês tiverem, vocês enxergarem algum algum gargalo nesse sentido e quiserem já nos passar algumas coisas, não vou falar tudo porque a gente não tá com contexto completo de tudo que vocês estão fazendo, profundamente profundo suficiente pra gente resolver tudo, mas um assunto outro que for chegando, vale às vezes já abrir chamado pra gente. Por quê? e bater bastante nessa técla de chamado, porque as automações elas estão baseadas no board do Njotec. Então, caiu lá o botezinho já tenta resolver sozinho.

**Gustavo Akira Uekita:** Provavelmente maioria dos Trust vai cair num gre zone para vocês resolverem,

**Gabriel Da Costa Alves Junior:** Eh,

**Gustavo Akira Uekita:** mas aí já ajuda a tomação. Não faz sentido. A questão que eu tava falando mais era pra gente fazer uma pré-análise pra gente saber se é uma coisa de vocês

  
  

### **00:31:04**

  

**Gabriel Da Costa Alves Junior:** sim.

**Gustavo Akira Uekita:** ou não. Não adianta eles abrirem um chamado para resolver essa coisa em stage que é praticamente um rollout de trust.

**Luiz Morais:** principalmente antes de passagem.

**Gabriel Da Costa Alves Junior:** Eu

**Luiz Morais:** Alguém tá falando da CAP aqui, por exemplo, não faz muito sentido.

**Gustavo Akira Uekita:** Exato. Por exemplo,

**Luiz Morais:** Algumas coisas de orquest,

**Gustavo Akira Uekita:** OCR, o CR tá

**Luiz Morais:** isso, algumas Trust, muita Trust é sobre integração de de de orquestação com com

**Gustavo Akira Uekita:** cá.

**Luiz Morais:** documentoscopia manager. Aí chamado suporte mesmo, a gente tipo assim,

**Gabriel Da Costa Alves Junior:** tenho,

**Luiz Morais:** é um a cada 15 dias,

**Gabriel Da Costa Alves Junior:** eu recebo Eu recebo mais coisa no Slack,

**Luiz Morais:** era um a cada 15 dias agora.

**Gabriel Da Costa Alves Junior:** tá? De biometria e documentoscopia. Por exemplo, ah, cliente tá na Único e não tá conseguindo resolver nada. Aí a gente investiga, não tá com nada de errado aqui, só a único realmente que parece que não tá aceitando esse dispositivo dele. Aí troca por ser eh é

  
  

### **00:31:56**

  

**Gustavo Akira Uekita:** e que é bem comum até às vezes, tipo, é um a cada cinco dias,

**Gabriel Da Costa Alves Junior:** acontece por aí alguns na é uns dois,

**Gustavo Akira Uekita:** seis disso.

**Gabriel Da Costa Alves Junior:** três por semana acontece. é coisas nesse sentido, né, de de dificuldades ou problemas, erros que tá acontecendo em produção, a gente que esteja afetando a experiência de alguém que a gente pode

**Gustavo Akira Uekita:** E é e na verdade tem uma boa parte de automação,

**Gabriel Da Costa Alves Junior:** resolver.

**Gustavo Akira Uekita:** né, que tipo se chegar um cliente que tá com problema na Únic, por exemplo, já fazer troca da captura dele para serasa e

**Gabriel Da Costa Alves Junior:** Esse é um tipo de coisa que a gente vai automatizar,

**Gustavo Akira Uekita:** vice-versa,

**Gabriel Da Costa Alves Junior:** né?

**Gustavo Akira Uekita:** porque isso Isso já faz o orquestrador em si, ele resolve para capturas novas, né, geometrias novas, etc. para capturas que já estão em andamento e tão presas, elas tecnicamente não estão

**Gabriel Da Costa Alves Junior:** E o orquestrador depende do volume também, né? Então assim, eu tô com um cliente específico,

**Gustavo Akira Uekita:** mudando.

**Gabriel Da Costa Alves Junior:** tá? A não, a CAP tá a Únic tá rolando, belezinha.

  
  

### **00:32:51**

  

**Gabriel Da Costa Alves Junior:** Só que para um, dois clientes tá com problema. O orquestrador não vai.

**Gustavo Akira Uekita:** Aí não vai resolver isso.

**Gabriel Da Costa Alves Junior:** Tá? Então, para esses casos,

**Gustavo Akira Uekita:** E nem era para

**Gabriel Da Costa Alves Junior:** tá certo? Certo? É isso mesmo. Então, para esses casos é de atendimento ao cliente mesmo. Isso aí se for chegando, passar para

**Gustavo Akira Uekita:** Não, beleza. Eh, faz sentido.

**Gabriel Da Costa Alves Junior:** cá.

**Gustavo Akira Uekita:** Eu acho que eh o certo pra gente então seria direcionar primeiro para todo mundo para Core Components Public. É a primeira é o primeiro passo pra gente Trust, né? A gente tem muita coisa que chamam em DM ou em canais aleatórios. Eh, e depois a gente já direcionar para criar um chamado, se for necessado para components.

**Gabriel Da Costa Alves Junior:** Uhum.

**Gustavo Akira Uekita:** Eh, é bem interessante fazer isso, principalmente pela questão de padrão de das próprias BUUS, né? Se for

**Gabriel Da Costa Alves Junior:** Exatamente. É o padrão que a gente custou aqui, mas conseguiu adotar hoje,

  
  

### **00:33:42**

  

**Gustavo Akira Uekita:** pensar,

**Gabriel Da Costa Alves Junior:** né, Samuel? Ah, tô com problema. Abre o chamão, por favor, lá. Já posso ir vendo, mas abre o chamadinho. Ah, então hoje até a definição assim, a a que o comando é chamado, tá? Vamos até porque não é a gente,

**Gustavo Akira Uekita:** até um padrão ouro.

**Gabriel Da Costa Alves Junior:** né? não é a gente mais que atende, na verdade, né?

**Gustavo Akira Uekita:** He.

**Gabriel Da Costa Alves Junior:** preciso chamar para para ir atender. Então, mas eh aí o que a gente puder ajudar vocês aí também, pelo menos nessas coisinhas de atendimento e tudo, estão aqui para isso.

**Luiz Morais:** A gente tá fechado nisso daí. Eh, e vice-versa é o que vocês puderem. de reportar, por exemplo, essa questão mesmo da biometria, você falou aí, já tive uma ideia, a gente poderia colocar o orquestrador para, por exemplo, a partir de um, dois, uma certa quantidade de invalids, aí a gente vai colocar as próximas tentativas pro outro provedor,

**Gustavo Akira Uekita:** É, é que não é invalid.

**Luiz Morais:** né?

  
  

### **00:34:45**

  

**Gabriel Da Costa Alves Junior:** Dá, dá para ter, dá para fazer isso também, mas no invalid de lives, eh, às vezes não é nada,

**Gustavo Akira Uekita:** Exatamente.

**Gabriel Da Costa Alves Junior:** tá? Às vezes a pessoa nem chegou na ocorrência ali, às vezes tem lá 20 ocorrências e são 20 tentativas de câmera, por exemplo, elitado. Isso nesse caso a gente vê um

**Luiz Morais:** É, no caso é o erro do da experiência,

**Gabriel Da Costa Alves Junior:** padrão.

**Luiz Morais:** né? Não do da UX, mas do usuário ali.

**Gustavo Akira Uekita:** é mais do cliente do realmente da própria

**Gabriel Da Costa Alves Junior:** Eh, mas às vezes, dependendo do dispositivo,

**Luiz Morais:** Usuário.

**Gustavo Akira Uekita:** aplicação.

**Gabriel Da Costa Alves Junior:** do que a pessoa tá usando, nem aparece para ela, para ela habilitar a câmera, por exemplo. E e só dá um erro, genera do lado contativo.

**Luiz Morais:** Eu poderia informar melhor a mensagem de erro, na mensagem de erro, né?

**Gabriel Da Costa Alves Junior:** É,

**Gustavo Akira Uekita:** É que é do próprio se ver

**Gabriel Da Costa Alves Junior:** existe, é,

**Gustavo Akira Uekita:** só.

**Gabriel Da Costa Alves Junior:** é do próprio. Mas o SDK nos avisa que é um problema na câmera,

  
  

### **00:35:40**

  

**Gustavo Akira Uekita:** Uhum.

**Gabriel Da Costa Alves Junior:** só que ele não fala isso pro cliente.

**Gustavo Akira Uekita:** Sim.

**Gabriel Da Costa Alves Junior:** Mas é um erro que isso não é de agora, né? Mas é um erro que a pessoa não mostra, a não fala:"Ah, a câmera tá desbilitada". Às vezes nem tá. Às vezes ele não entende que existe a câmera para poder pedir a autorização. Aí quando a gente troca para outro fornecedor não acontece.

**Gustavo Akira Uekita:** Eh, uma coisa que eu que eu falei pro time é que,

**Gabriel Da Costa Alves Junior:** Tá.

**Gustavo Akira Uekita:** tipo assim, o Serasa ele aceita tudo, né? tenta fazer com todos, apesar de nem sempre conseguir. E dá muito erro por causa disso também, porque ele não tem mínima de checagem de qualquer coisa antes de chegar no backend. A único, não, a único, já bloqueia o próprio front. Se ela perceber que ela não vai conseguir fazer a captura de maneira correta, né? Se ela perceber que o dispositivo é muito velho ou se a câmera não segue os requisitos mínimos dela, ela fazendo o que? o dispositivo não não tá nos padrões e não vai e tecnicamente é um padrão de segurança.

  
  

### **00:36:49**

  

**Gustavo Akira Uekita:** A gente pode até pensar como sim, porque evita uma um atrito desnecessário, entre aspas.

**Gabriel Da Costa Alves Junior:** É que eu não vi da parte da Único. Eh, esse isso aí.

**Gustavo Akira Uekita:** a mensagem

**Gabriel Da Costa Alves Junior:** Tipo assim, a gente não vai conseguir atender esse caso aqui por por tá fora do padrão.

**Gustavo Akira Uekita:** específica.

**Gabriel Da Costa Alves Junior:** Se ela falasse isso, ia ser um trigger muito assim correto para poder fazer o que a Luiz falou. Vamos orquestrar para um lead. Ah, esse lead não conseguiu por causa disso, então troca automaticamente. Isso é legal, mas eu não vi do lado da Único isso tão explícito assim, tá?

**Gustavo Akira Uekita:** Так.

**Gabriel Da Costa Alves Junior:** ou ela ou não retorna nada pra gente, o cliente fica tendo erro na tela lá, ou retorna que a câmera tá desabilitada, que não é um blocante, mas não é, às vezes não é câmera desabilitada, ele não identificou a câmera e nem pede habilitação pro pro usuário. M.

**Gustavo Akira Uekita:** Uma das coisas que eu tinha analisado antigamente era que a câmera em si, eh, mesmo no Cear, tá? Ah, eu fiz uma pesquisa disso faz muito tempo, tá?

  
  

### **00:37:57**

  

**Gustavo Akira Uekita:** Então,

**Gabriel Da Costa Alves Junior:** Eu

**Gustavo Akira Uekita:** até os números da pesquisa em si já estão desatualizados. Era na época que nem o Luiz tava na empresa para ver como tá velha essa pesquisa, mas muitas das vezes o Serasa não pedia a habilitação da câmera também,

**Gabriel Da Costa Alves Junior:** lembro,

**Gustavo Akira Uekita:** tá?

**Gabriel Da Costa Alves Junior:** mas foi isso foi melhorado em outros em em outras versões. A gente reclamou bastante.

**Gustavo Akira Uekita:** Mas a gente não acontece.

**Gabriel Da Costa Alves Junior:** Acho que ainda deve acontecer mais.

**Gustavo Akira Uekita:** Então eu verifiquei alguns clientes realmente acontece ainda. Eh, só que é o número é bem menor, mas dá outro tipo de erro com o cliente depois.

**Gabriel Da Costa Alves Junior:** Ó, mas todos os chamados que eu tenho atendido de cliente que não consegui,

**Gustavo Akira Uekita:** Então,

**Gabriel Da Costa Alves Junior:** é porque agora é a único, é quase tudo, né? Mas eu só vi isso acontecer com a Único

**Gustavo Akira Uekita:** é, é, é que a única, é, na verdade,

**Gabriel Da Costa Alves Junior:** recentemente.

**Gustavo Akira Uekita:** é a única que tá de pé em produção, tá? A Seraz é é a Serasa é fallback.

  
  

### **00:38:50**

  

**Gabriel Da Costa Alves Junior:** É só para que tem um pouquinho lá. Tá bom, tá bom.

**Gustavo Akira Uekita:** É, é, é literalmente Será Zé Fallback hoje em dia. A única a única coisa que vocês vão receber chamada e eu fico impressionado que vocêes não recebem tanto chamado é recuperação de conta.

**Gabriel Da Costa Alves Junior:** Recebemos alguns

**Gustavo Akira Uekita:** É, é, é que assim, pegando o número é 37% de invadides em a da la nas últimas semanas. Então é um número considerável. É 37. 3, mais ou menos, pegando das últimas duas semanas.

**Gabriel Da Costa Alves Junior:** Acho que tem que atualizar tem não, a gente tem que atualizar a versão desse cará tá bem antiga.

**Gustavo Akira Uekita:** Tá. Eh,

**Samuel Cezar Da Silva Chagas:** Ме

**Gustavo Akira Uekita:** tá mesmo. Eu fui ver, eu fui dar uma olhada.

**Gabriel Da Costa Alves Junior:** É isso aí. Talvez a

**Gustavo Akira Uekita:** Mas assim, a gente tá já considerando, a gente já a gente já integrou a único, tá?

**Gabriel Da Costa Alves Junior:** gente

**Gustavo Akira Uekita:** Então, tecnicamente a gente vai, quando subir as versões, a gente vai colocando os novos provedores, né?

  
  

### **00:40:04**

  

**Gustavo Akira Uekita:** O no app é um pouquinho mais demorado. As subidas de versões, os impactos também são mais demorados, né? Eh, até o rollout de todas as versões, de todos os dispositivos da da que utilizam acredita serem irem para as novas versões, vai demora um pouco.

**Luiz Morais:** Tem que ter cuidado do sub bug produção.

**Gustavo Akira Uekita:** Sim, também. E é um pouquinho mais é um pouquinho mais difícil se você subir um bug em produção. Eh, você bloqueia o rollout de todo mundo. Sendo bem sincero. Falar que eu nunca fiz isso é mentira, mas assim,

**Gabriel Da Costa Alves Junior:** Perfecto.

**Gustavo Akira Uekita:** eh, é bom evitar. H, lembrando que o padrão é 10 versões, então todas as modificações que vocês fizerem em app, vai demorar 10 versões para todos os dispositivos serem mudados. Ou seja, para todos os dispositivos da que utilizam o Creditas Apps demoram 10 versões no mínimo para serem mudados, né? Vai ter uma base que já vai pra nova versão. Vai ter a base que vai depois de cinco versões e vai ter a base que vai a base toda que vai ser depois de 10. É dois, é 10 minors, tá?

  
  

### **00:41:21**

  

**Gustavo Akira Uekita:** Não é 10 major não, pelo amor de

**Gabriel Da Costa Alves Junior:** Tá bom.

**Gustavo Akira Uekita:** Deus.

**Gabriel Da Costa Alves Junior:** Essa é uma das coisas que a gente vai trazer agora pro tá no backlog. A gente vai trazer agora pro board para atualizar essas versões aí de Android, iOS TK,

**Luiz Morais:** Manda

**Gabriel Da Costa Alves Junior:** porque a gente não mexeu tanto nessas versões porque eu lembro que da última vez a versão tava com

**Luiz Morais:** 10.

**Gabriel Da Costa Alves Junior:** problema, o a própria versão tava com problema. Eu lei aqueles números ficaram ruim para caramba e a gente pensou,

**Gustavo Akira Uekita:** normal.

**Gabriel Da Costa Alves Junior:** mas eu só atualizei a SDK aí. Aí ele já aí tivemos que aí ele reclamou e veio uma outra versão,

**Samuel Cezar Da Silva Chagas:** M.

**Gabriel Da Costa Alves Junior:** a gente atualizou melhorou.

**Samuel Cezar Da Silva Chagas:** Yeah.

**Gabriel Da Costa Alves Junior:** Então depois que ficou bom, a gente não mexeu mais. Assim, ó.

**Gustavo Akira Uekita:** Eu eu

**Gabriel Da Costa Alves Junior:** Quando a gente tiver tempo para poder ver problema do app,

**Gustavo Akira Uekita:** eu

**Gabriel Da Costa Alves Junior:** aí a gente atualiza de novo, porque a gente até assim, ó, o time que tá ganhando não se mexe.

  
  

### **00:42:15**

  

**Gustavo Akira Uekita:** quero ver vocês quando forem atualizar o único iOS que a próxima versão para atualizar vocês vão ter que falar com o time de app para mudar a versão da

**Samuel Cezar Da Silva Chagas:** Nossa\!

**Gustavo Akira Uekita:** excod

**Samuel Cezar Da Silva Chagas:** Eita.

**Gustavo Akira Uekita:** buildar o binário. Tecnicamente eu tava tava lá na no documentação até da Único. Eu assim, ah,

**Gabriel Da Costa Alves Junior:** Rapaz,

**Gustavo Akira Uekita:** que legal.

**Gabriel Da Costa Alves Junior:** isso.

**Gustavo Akira Uekita:** É por isso que eu mantive um atrás.

**Gabriel Da Costa Alves Junior:** Nossa.

**Gustavo Akira Uekita:** Eu falei assim:"Nossa, que sorte que eu subi a unicórn senhora, eu posso, na verdade, vou ter, eu vou já conversar com o time de app por causa que provavelmente isso vai ser uma das demandas futuras de trust, por causa da por causa que a gente vai migrar pro Seraza IDF alguma hora. Alguma hora. Eh, a unico app provavelmente a gente vai entrar em produção semana que

**Samuel Cezar Da Silva Chagas:** Ja.

**Gustavo Akira Uekita:** vem, provavelmente. Vai depender muito de como o time de app vai mandar a próxima, quando o time de app vai mandar a próxima versão e isso já vai fazer a gente ter números melhores, assim por dizer,

  
  

### **00:43:33**

  

**Gabriel Da Costa Alves Junior:** Mas eh vai usar para qual fluxo

**Gustavo Akira Uekita:** recuperação de conta primeiro porque que é o mais fácil de testar e segundo é o também o mais

**Gabriel Da Costa Alves Junior:** Aonde?

**Gustavo Akira Uekita:** confiável, vamos dizer assim, depois e a parte top tá esperando a política Então, recuperação de conta, provavelmente semana que vem a gente vai colocar uma porcentagem para único, pra gente testando e tanto Android quanto o único iOS. Se depois eu vou mandar, a gente já fez todos os pers e tá controlado pelo orquestrador, então tecnicamente único único sera serasa e já é

**Gabriel Da Costa Alves Junior:** Então vai ficar lá lá o meio único.

**Gustavo Akira Uekita:** isso. É meio estranho falarm lúnico,

**Gabriel Da Costa Alves Junior:** Tá.

**Gustavo Akira Uekita:** porque a Laumi é velho pr caramba e a única é muito novo. Sim, mas sim, é me único

**Gabriel Da Costa Alves Junior:** Tá. Mi único e o Seraz DF tem

**Gustavo Akira Uekita:** futuro. Um dia,

**Gabriel Da Costa Alves Junior:** futuro.

**Gustavo Akira Uekita:** tá? A gente tem o épico, a gente tem tudo certinho, só falta a gente priorizar dentro das prioridades que a gente tem.

**Gabriel Da Costa Alves Junior:** Beleza.

  
  

### **00:44:55**

  

**Gustavo Akira Uekita:** Eh, mas assim, eh, vocês vão ver que é o único É muito mais fácil de atualizar, tá? Gente, a gente não teve que fazer o a gambiarra de colocar o projeto de dar o único dentro de dentro do projeto de mobile core que a gente que não a gente teve que fazer com a Laerasa. Vocês lembram? É, é, é, é, é uma gambiarra, eu admito. É uma gambiarra que a gente teve que fazer,

**Gabriel Da Costa Alves Junior:** É uma boa definição.

**Gustavo Akira Uekita:** mas assim,

**Gabriel Da Costa Alves Junior:** Coisa antiga, né?

**Gustavo Akira Uekita:** a,

**Gabriel Da Costa Alves Junior:** as antigas geralmente é,

**Gustavo Akira Uekita:** a gente tem que fazer uns ajustes finos.

**Gabriel Da Costa Alves Junior:** né?

**Gustavo Akira Uekita:** São notícias finas que nós tivemos que fazer para L funcionar no projeto de mobile cor, mas a parte de da UNIC em si, ela é muito fácil de testar, muito fácil de usar, é muito rápido também, tá? É até assustadoramente rápido. Então, tipo assim, teve vezes que eu tive que gravar enquanto eu tava testando para ver se eu como é a hor de experiência, porque às vezes

**Gabriel Da Costa Alves Junior:** É,

  
  

### **00:45:58**

  

**Gustavo Akira Uekita:** eu

**Gabriel Da Costa Alves Junior:** eu também já fiz muito isso. Gravou agora. Vamos lá. Vamos. Pausa aqui. Vai devagarzinho.

**Gustavo Akira Uekita:** devagarzinho, vamos devagarzinho para eu ver como funciona. Mas assim, depois eu mando os vídeos para vocês sobre da Unicap.

**Gabriel Da Costa Alves Junior:** 025

**Gustavo Akira Uekita:** A gente tá adicionando essa parte, vai entrar algumas coisas críticas também. Por exemplo, sexta-feira vai ter uma entrega crítica lá de autofim, se eu não me engano, em relação a document que vai utilizar document trusth, então é bom ver se o truput não vai aumentar bastante. A gente teve um incidente em stage esses dias e 30 minutos de fila de filos SQS demorando para serem executados, não é? nem Então é bom a gente ficar de olho

**Gabriel Da Costa Alves Junior:** 30 minutos de fila.

**Gustavo Akira Uekita:** e Aham.

**Gabriel Da Costa Alves Junior:** Parece, parece a lotérica aqui da minha cidade.

**Gustavo Akira Uekita:** É basicamente e é basicamente por causa que o que aconteceu então eh a gente tem o número certo de filas no projeto de Trust, né?

  
  

### **00:47:09**

  

**Gustavo Akira Uekita:** A gente usa o simple message container, que é a parte de é o message container mais simples que existe. Literalmente o nome é bem autoexplicativo. Para cada simple message de contêiner a gente tinha definido 10 trads, ou seja, cada pots e cada thó comportava uma fila.

**Gabriel Da Costa Alves Junior:** Угуm.

**Gustavo Akira Uekita:** Então imagina, a gente adicionou duas novas filas que era parte de Smart OCR. que é parte do CR da CAF. Vocês imaginam que tinha oito, vamos dizer assim, agora foi para 10. Então, todas as filas estão em pondo em todo o tempo. Você não tem nenhum tipo de ferramenta de, ah, vamos tentar diminuir put ou alguma coisa nesse sentido. Então você dava starve na fila, você dava starve em trads dentro de Trust, consequentemente starve na fila. Você produzia muitas mensagens, mas nenhuma mensagem era ouvida na hora. Elas demoravam normalmente 30 minutos, 20 minutos, que era mais ou menos o visibility time out da mensagem, causando uma avalanche de mensagens. Quando eu fui ver,

**Gabriel Da Costa Alves Junior:** M.

**Gustavo Akira Uekita:** a gente tinha 300 mensagens de provider events, que é que é o nosso que é a nossa questão de orquestrador em stage.

  
  

### **00:48:33**

  

**Gustavo Akira Uekita:** Eh, só para você ter uma noção, Document Manager tava demorando 2 horas para finalizar o processo inteiro em ST. Então, isso acabou impactando muita gente. Então, o que que acontece? Eu vou criar, eu criei uma tarefa lá dentro de eh quick wins para Trust, pra gente adicionar métricas de SQS e monitores. A gente já tem as métricas, mas os monitores em si a gente precisa. é bom pra gente ficar de olho por causa que essa estratégia simple message simple message é bem é uma estratégia muito legal quando a gente tá tem poucas filas, mas eh tem essa complexidade, quanto a gente mais adiciona fila, mais tradabilidade é bem

**Gabriel Da Costa Alves Junior:** Não tem escalabilidade nenhuma.

**Gustavo Akira Uekita:** baixa. A a o próprio SS é a nossa escalabilidade.

**Gabriel Da Costa Alves Junior:** Tá.

**Gustavo Akira Uekita:** É,

**Gabriel Da Costa Alves Junior:** Ah,

**Gustavo Akira Uekita:** o que é meio estranho,

**Gabriel Da Costa Alves Junior:** mas agora agora faz sentido.

**Gustavo Akira Uekita:** mas

**Gabriel Da Costa Alves Junior:** Teve filas novas,

**Gustavo Akira Uekita:** assim,

**Gabriel Da Costa Alves Junior:** então tudo tava tudo tava sendo usado.

**Gustavo Akira Uekita:** deu serve.

**Gabriel Da Costa Alves Junior:** Aumentou aumentou para 20 agora.

  
  

### **00:49:40**

  

**Gustavo Akira Uekita:** É, agora suas trades são 20 20.

**Gabriel Da Costa Alves Junior:** Agora tá num na média de duas trads por

**Gustavo Akira Uekita:** É,

**Gabriel Da Costa Alves Junior:** fila.

**Gustavo Akira Uekita:** então isso já libera o truput de stagion, já deixa tudo tranquilo. Em PR, a gente não teve esse problema porque a gente tem mais póts, então tecnicamente o Truput consegue absorver,

**Gabriel Da Costa Alves Junior:** É,

**Gustavo Akira Uekita:** mas isso é uma é é por isso que eu vou criar os monitores pra gente ficar de olho e pra gente

**Gabriel Da Costa Alves Junior:** mas é por sorte. Isso foi por sorte. Tipo,

**Gustavo Akira Uekita:** subir.

**Gabriel Da Costa Alves Junior:** mais podes não era a solução ideal para isso, mas acabou servindo para não dar

**Gustavo Akira Uekita:** Exato.

**Gabriel Da Costa Alves Junior:** problema.

**Gustavo Akira Uekita:** É, é a questão de foi mais, foi mais sorte do que juízo, com certeza. Mas só que assim, isso deixa de aprendizado. A gente escreve assim, a gente escreve uma notinha, toda vez que for aumentar o SKS, lembrar que temos Xads. Mas assim, infelizmente o jeito para Tom para resolver esse problema atualmente é aumentando ou poes ou aumentar o número de trados.

  
  

### **00:50:44**

  

**Gustavo Akira Uekita:** Aumentar o número de tradicável. Porque se for pensar a longo a longo prazo do que aumentar, podes. Mas o correto seria a gente rever algumas partes desses SKS pra gente ver se não tem filasne necessárias ou algum. al uma coisa nesse sentido também pra gente liberar trú.

**Gabriel Da Costa Alves Junior:** você tá limpando como deveria as filas e e aumentar pele ser

**Gustavo Akira Uekita:** Exato.

**Gabriel Da Costa Alves Junior:** necessariamente também se a memória tá boa para isso,

**Gustavo Akira Uekita:** Ah, sim. Também temos as questões de troput,

**Gabriel Da Costa Alves Junior:** né?

**Gustavo Akira Uekita:** de questões de uso de memória, uso de uso de CPU também, não falando só em upscale, mas de downsiz também, porque ãamente tocamente precisa de muita CPU, mas eu acho que a gente tá fazendo um, a gente tá esperando muito de um fluxo que tecnicamente ele é utilizado mais ou menos. Então é bom a gente dar uma revista, revisitar essas métricas pra gente ter certeza. Falando e falando mais para Components, tá? Porque Trust em si, é bom a gente ter esse pensamento para desenvolver novo, mas para garantir a parte de funcionamento tecnicamente é Components, porque se você for pensar, às vezes a gente não vai nem aumentar o número de funcionalidades ou coisas que Trust faz ou Document faz, mas às vezes buus novas vão se conectar dentro de Trust.

  
  

### **00:52:11**

  

**Gabriel Da Costa Alves Junior:** Nesse caso aumentou novas, mas daqui, tipo, isso poderia simplesmente ter acontecido pelo volume maior.

**Gustavo Akira Uekita:** Exato. Podia ser, sei lá, chegou mais quatro buus para se conectar com Trust, já explodiu tudo. Put, se dependendo de como for o fluxo.

**Gabriel Da Costa Alves Junior:** Vamos saber.

**Gustavo Akira Uekita:** Então é bom sempre fazer uma análise em cima de quem vai se conectar com a gente,

**Gabriel Da Costa Alves Junior:** Vamos saber.

**Gustavo Akira Uekita:** etc.

**Gabriel Da Costa Alves Junior:** É, é legal esse a métrica do das filas, porque agora muita, quase tudo, né, tá baseado em fila ali. Então, fazer uma métrica tipo, sei lá, a latência das fas

**Gustavo Akira Uekita:** Ó, ó, sendo bem sincero,

**Gabriel Da Costa Alves Junior:** ali,

**Gustavo Akira Uekita:** se o SKS travar e trecho inteira paro,

**Gabriel Da Costa Alves Junior:** acredit inteira

**Gustavo Akira Uekita:** não funciona, não funciona reporte de fraude,

**Gabriel Da Costa Alves Junior:** para

**Gustavo Akira Uekita:** não funciona biometria, não funciona documentoscopia e não funciona documentoscopia bene. Basicamente transparou,

**Gabriel Da Costa Alves Junior:** sobrou nada.

**Gustavo Akira Uekita:** sobrou sabe o quê? Face Mat. É o único que não depende de SQS porque é síncrono.

  
  

### **00:53:19**

  

**Gabriel Da Costa Alves Junior:** É,

**Gustavo Akira Uekita:** É a única coisa que funcionar sem SKS. É,

**Gabriel Da Costa Alves Junior:** não ia chegar lá,

**Gustavo Akira Uekita:** é uma grande dependência que temos.

**Gabriel Da Costa Alves Junior:** na verdade, mas se chegasse

**Gustavo Akira Uekita:** Exato.

**Gabriel Da Costa Alves Junior:** funcionaria.

**Gustavo Akira Uekita:** O pessoal que já passou ia passar. Mas assim, eh, filas SKS são uma das nossas grandes, o nosso single point of fair gigante de

**Gabriel Da Costa Alves Junior:** É até bom ter passado por isso,

**Gustavo Akira Uekita:** T.

**Gabriel Da Costa Alves Junior:** porque contra que tem em fila para caramba também. Acho bom a gente dar uma olhada nisso ali. Eu acho que não tem acompanhamento, não tem métrica para saber se tá demorando ou não.

**Samuel Cezar Da Silva Chagas:** Não é verdade.

**Gabriel Da Costa Alves Junior:** E já deu bastante problema. Yeah.

**Gustavo Akira Uekita:** Pensando a longo prazo, é sempre bom a gente estar de olho em filas, nos visibility time out com número de filosas que número de mensagens que tá na fila. Isso são étricas importantes para você ver você não tá tendo nenhum tipo de problema, como por exemplo, ã, algum fluxo que tá tendo exceptions engolidas, né?

  
  

### **00:54:18**

  

**Gustavo Akira Uekita:** Ou seja, a exception foi engolida, mas tecnicamente não deletou a mensagem porque ela volta para ser executada, dependendo de como tá escrito o fluxo. A gente tem também a questão de demora de execução.

**Gabriel Da Costa Alves Junior:** Угуm.

**Gustavo Akira Uekita:** Por exemplo, a gente já teve questão por lado é consignado, se vocês forem lembrar, ã, Deion estava demorando para executar uma fila cáfica e quebrou o fluxo de consignado. Porque a as literalmente se decidirem demora para executar, o chamado é aberto em trust por causa que eles vão achar que é trust que tá tendo um problema com biometria, documentoscopia. a gente vai analisar que deu tudo certo do nosso lado e vai ser alguma coisa em outro lugar. É, isso já aconteceu tantas vezes que eu acho que é um padrão, na verdade.

**Gabriel Da Costa Alves Junior:** acontece aqui também.

**Gustavo Akira Uekita:** Então é sempre bom a gente estar de olhos nas nossas filas se tá tudo certinho nelas para não ter nenhum tipo de

**Luiz Morais:** em produção pouco.

**Gustavo Akira Uekita:** gargalo.

**Luiz Morais:** Acho que não justifica o custo não, né? Porque o custo de a gente aplicar uma resiliência aí não seria barato. Tem, a gente pode ter o multirregião, ficar com uma região aí embaixo latente, se der problema ligar a outra, mas é carinho essa

  
  

### **00:55:42**

  

**Gustavo Akira Uekita:** Ah, não,

**Luiz Morais:** brincadeira.

**Gustavo Akira Uekita:** não, não justifica a gente criar uma residência multirregião. É mais uma questão de upscale de pods e

**Luiz Morais:** Eh, o a gente pode usar o Outbox,

**Gustavo Akira Uekita:** trades.

**Luiz Morais:** é um pouco mais barato. A gente chamar o SQS e joga no outbox. E aí, se o SQS tiver fora, eh, a gente tem como recuperar, fazer retra,

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** fazer outras

**Gustavo Akira Uekita:** a questão do outbox é bem interessante,

**Luiz Morais:** recuperar.

**Gustavo Akira Uekita:** mas a gente tem que analisar também as nossas independências dentro de Trust. Às vezes a gente tem muita efeito colateral.

**Luiz Morais:** É, é um pré-requisito. É pré-requisito seria mais barato do que multirregião,

**Gustavo Akira Uekita:** Não, com certeza.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Multirgião é caríssimo. Se for pensar

**Luiz Morais:** E o multregião você tá usando sem hotbox você usa sobre medida. Quando acontece vai fica lá o um limbo,

**Gustavo Akira Uekita:** em

**Luiz Morais:** serve como limbo. Multirregião você tá usando o tempo todo, nem que seja um pouquinho, é caro, bem mais caro.

  
  

### **00:56:33**

  

**Luiz Morais:** Se a gente usar multão para muita coisa, todos os cinco pontos, o custo aumenta 30% pelo

**Gustavo Akira Uekita:** a mesma coisa da CFC.

**Luiz Morais:** menos.

**Gustavo Akira Uekita:** É a mesma coisa do CFC. A gente pode, o mais simples e o melhor seria a gente usar o Watchbox pattern e a gente corrigir todas as questões de efeito colateral dentro

**Luiz Morais:** O problema é que exige essa refaturação, refaturação, pelo menos uma revisão de potência, tudo isso. Então, a gente, como a gente tem outras demandas prioritárias se o acho que vale monitorar se isso tá realmente impactando muito, né?

**Gustavo Akira Uekita:** Ah, não.

**Luiz Morais:** Senão a gente continuar assim por um tempo no futuro,

**Gustavo Akira Uekita:** Sim. Ah, ah, não. Sim. É por isso que eu por isso que eu falei que a gente cria os monitores,

**Luiz Morais:** talvez.

**Gustavo Akira Uekita:** cria porte de métricas pra gente ir analisando,

**Luiz Morais:** O monitor é perfeito. O monitor por hoje tá bom.

**Gustavo Akira Uekita:** porque senão a gente vai também se preocupar muito com o futuro. Quando a gente tiver 30 filas, SQS,

**Luiz Morais:** Já engineir já.

**Gustavo Akira Uekita:** não,

  
  

### **00:57:24**

  

**Gabriel Da Costa Alves Junior:** Ja.

**Gustavo Akira Uekita:** não compensa. O monitor e métricas em si já resolvem o nosso problema para primeiro momento. Depois, se precisar realmente a gente escala.

**Gabriel Da Costa Alves Junior:** É resolver. Vai para avisa que o problema tá acontecendo, né?

**Luiz Morais:** Так.

**Gabriel Da Costa Alves Junior:** Subindo aqui.

**Gustavo Akira Uekita:** Exato.

**Gabriel Da Costa Alves Junior:** Tá subindo o tempo

**Gustavo Akira Uekita:** Mas pelo menos a gente vai ter a visibilidade disso e a gente vai ter um motivo para fazer,

**Gabriel Da Costa Alves Junior:** esperto.

**Gustavo Akira Uekita:** porque se a gente fica antecipando problemas demais, se a gente ficar pensando no, por exemplo, muito no futuro, a gente vai ter um problema que a gente vai travar as entregas presentes.

**Gabriel Da Costa Alves Junior:** M.

**Gustavo Akira Uekita:** Às vezes é melhor entregar, é, fazer a entrega presente e depois a gente pensar nisso por causa que a gente vai ter mais tempo. Ou pelo menos a gente poder encaixar no Q4, por exemplo, sem ter perdas no presente.

**Luiz Morais:** É, aí pessoal, depois a gente não dá tempo mais nesse fórum aqui,

**Gustavo Akira Uekita:** Ótimo.

**Luiz Morais:** mas a gente tá com custa WS alta, a gente tem que ter cuidado.

  
  

### **00:58:29**

  

**Luiz Morais:** Algumas coisas que a gente for implementando, por exemplo, teste mesmo, tá muito alto da gente, né? Tudo que a gente for criar de novo, alterar, a gente é legal dar uma olhada lá no painel de custos, porque já tá bem

**Gustavo Akira Uekita:** Sim. Eh, na verdade o nosso maior custo é cachê,

**Luiz Morais:** alto.

**Gustavo Akira Uekita:** vírgula. Kit action, Kit action.

**Luiz Morais:** Ô,

**Gustavo Akira Uekita:** até aqui

**Luiz Morais:** revion tá muito alto. Eu tava até trocando ideia com o Marcelinho, porque o comportamento de desenvolvimento e revisão mudou.

**Gustavo Akira Uekita:** com

**Luiz Morais:** Antes o pessoal fazia muita revisão local, agora quando a IA já abriu o PR, a gente revisa no PR. Só que a gente tem que ficar mandando mais push, mais comit para poder fazer a correção lá e tudo isso come mais

**Gabriel Da Costa Alves Junior:** Uhum. É muita,

**Luiz Morais:** gets

**Gabriel Da Costa Alves Junior:** é muito, é muito, muito redeploy que tá tendo, muito build, muita, tá

**Luiz Morais:** e ele manda muito comentário manda muito ov de need cosmétic que a gente tem que ficar enxugando muito,

**Gustavo Akira Uekita:** Ja.

**Gabriel Da Costa Alves Junior:** muito

**Luiz Morais:** né, cara?

  
  

### **00:59:24**

  

**Luiz Morais:** Eu tava pensando até em criar um um guard aí prépush para antes de fazer o push já dar uma enxugada em tudo

**Gustavo Akira Uekita:** Sì.

**Gabriel Da Costa Alves Junior:** porque cada comentário que você tira,

**Luiz Morais:** isso.

**Gabriel Da Costa Alves Junior:** ele vai, ele Vai,

**Gustavo Akira Uekita:** É, vai ter que piodar de novo,

**Gabriel Da Costa Alves Junior:** vai.

**Gustavo Akira Uekita:** vai ter que fazer toda a esteira de novo para você poder testar. Não.

**Luiz Morais:** Se deixar o Claudinho fala mais comentário do que código. Gó mais comentário do

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** que

**Gustavo Akira Uekita:** eu já criei o guard no meu. Ah, eu já falei assim, não coloque comentário nenhum se preciso.

**Luiz Morais:** é boa. sempre diga assim, não coloca comentário nenhum mesmo se ele coloca

**Gustavo Akira Uekita:** O meu guard é não coloque comentários, coloque no PR,

**Luiz Morais:** alguns deixar

**Gustavo Akira Uekita:** explique no PR.

**Gabriel Da Costa Alves Junior:** na descrição do PR, você coloca

**Luiz Morais:** ele ele gosta de conversar o coitado.

**Gustavo Akira Uekita:** lá você pode

**Luiz Morais:** A única coisa que ele faz é conversar aí.

**Gustavo Akira Uekita:** a e também nas respostas de P ele está às vezes ele viaja,

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** ele coloca como se fosse um chat lá dele com o outro desenvolvedor, você fica tipo, ué,

**Luiz Morais:** tem hora que parece parece estagiária.

**Gustavo Akira Uekita:** na terceira parece tem hora que dá, eu falo assim, nossa, eu tô conversando com a estagiária, não sabe nem o que ele não sabe nem dos outros contextos, ele não se preocupa com integração, ele só tá, ele só fez o que eu pedindo tecnicamente. Preocupações adicionais nenhuma.

**Gabriel Da Costa Alves Junior:** Ah, pessoal, viu? Eu preciso sair aqui,

**Gustavo Akira Uekita:** A gente também precisa ir.

**Luiz Morais:** Vou começar a ver ele aqui.

**Gabriel Da Costa Alves Junior:** mas valeu aí pelo papa.

**Gustavo Akira Uekita:** Valeu, pessoal.

**Gabriel Da Costa Alves Junior:** Valeu, pessoal.

**Gustavo Akira Uekita:** Até mais.

**Gabriel Da Costa Alves Junior:** Bom trabalho aí.

**Luiz Morais:** Valeu, pessoal.

**Gustavo Akira Uekita:** ช

**Samuel Cezar Da Silva Chagas:** To.

  
  

### **A transcrição foi encerrada após 01:01:19**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr