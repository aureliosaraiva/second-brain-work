# **ð Observações**  

 ago. 25, 2026

## **\[Home\] Fluxo as IS | To be Contracts**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Jessica Gonçalves](mailto:jessica.goncalves@creditas.com.br) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com)

Anexos [\[Home\] Fluxo as IS | To be Contracts](https://calendar.google.com/calendar/event?eid=NHEzYW5ycGQzdW5qcXMxaTRrZGwyb212ZTEgZ3VpbGhlcm1lLm1hbGluc2tpQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?usp=drive_web&tab=t.81qmdqth04dv) 

  
  

### **Resumo**

A reunião abordou o fluxo de originação de crédito imobiliário com foco na padronização documental e automação.  
  
**Mapeamento do fluxo imobiliário**  
O mapeamento do processo atual revelou ineficiências na geração manual de minutas de contrato via arquivos Word. A dependência de edições manuais compromete a rastreabilidade e a eficiência sistêmica.  
  
**Estratégia de modernização contratual**  
A equipe decidiu migrar para a geração exclusiva de contratos em formato PDF na nova versão. Essa mudança elimina a necessidade de documentos editáveis e promove a automação digital.  
  
**Arquitetura e infraestrutura tecnológica**  
A substituição de tecnologias obsoletas por serviços de assinatura digital modernos garantirá maior estabilidade operacional. O desenvolvimento focará na migração da orquestração de pagamentos diretamente para o produto.

  
  

### **Decisões**

## **Alinhada**

  - **Formato de contrato definido** O formato PDF foi estabelecido como o padrão principal para a geração de contratos, visando reduzir a dependência de edições manuais em arquivos DOCX.
  - **Manutenção do fluxo de comunicação** A comunicação atual com a Ox será mantida em sua estrutura existente na V1 do projeto, sem migração imediata para o sistema Contracts.
  - **Localização da marcação de assinatura** A marcação do tipo de assinatura (digital ou presencial) será registrada na ficha do cliente, excluindo o sistema Minutador para evitar complexidade operacional.
  - **Uso de formato PDF para rascunhos** A geração de rascunhos de contratos no sistema Contracts será realizada exclusivamente em formato PDF para eliminar a necessidade de edição em DOCX e garantir a integridade do documento.
  - **Adoção da estratégia do projeto Auto** A implementação do sistema Contracts seguirá o modelo estratégico adotado no projeto Auto, priorizando um fluxo simplificado para validação inicial.
  - **Foco no mapeamento de variáveis de contratos** O esforço de desenvolvimento será concentrado no mapeamento das variáveis e templates dos contratos do projeto Auto para preparar a arquitetura do novo sistema Contracts.
  - **Migração para a ClickSign** A plataforma ClickSign será adotada como a solução de assinatura com certificado digital, substituindo o provedor atual devido à instabilidade do serviço.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=lFh-ZW-Mjkj45yVarp00DxIOOAIIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=lFh-ZW-Mjkj45yVarp00DxIOOAIIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Guilherme Malinski\] Ajustar fluxograma: Corrigir o alinhamento visual do desenho do fluxo de Event Storming.
  - \[Guilherme Malinski, Jessica Gonçalves\] Revisar cenários manuais: Analisar outros cenários de alteração manual nas minutas contratuais.
  - \[Jessica Gonçalves\] Validar fluxo presencial: Confirmar com Suzana os detalhes sobre a necessidade de alteração de sistema ou fluxo para assinaturas presenciais.
  - \[O grupo\] Mapear dados contratuais: Levantar os dados necessários para o contrato e identificar suas fontes ou lacunas de informação.
  - \[Guilherme Malinski\] Validar processo de assinatura: Confirmar se a plataforma permite o uso de um envelope para múltiplos documentos com assinaturas separadas e a posterior divisão deles para o cartório.
  - \[Jessica Gonçalves\] Enviar documentação da Ox: Disponibilizar o material atualizado para que o time analise a integração com a plataforma Contratitas.
  - \[Guilherme Malinski\] Atualizar proposta: Incluir a etapa de onboarding servicing nas notas da proposta desenhada para a primeira versão da ferramenta.
  - \[Henrique Luiz Sousa, Guilherme Malinski\] Mapear cenários de DocX: Identificar todas as situações atuais que utilizam o formato DocX para sistematizar a conversão para PDF.
  - \[Guilherme Malinski, Henrique Luiz Sousa\] Organizar mapeamento: Definir a organização dos próximos passos para extrair informações necessárias para o contrato a partir da esteira de home.
  - \[Ronaldo Dias\] Compartilhar template: Enviar o arquivo do template utilizado no contrato de home para análise da equipe.
  - \[Ronaldo Dias\] Convidar para reunião: Adicionar Guilherme Malinski e Henrique Luiz Sousa como opcionais na reunião sobre o WebMerge amanhã à tarde.

  
  

### **Detalhes**

  - **Contexto do Event Storming para o Fluxo Home**: Guilherme Malinski iniciou a reunião apresentando um mapeamento de Event Storming do fluxo "As Is" (atual) para a operação de crédito imobiliário (Home). O objetivo é documentar como os contratos e documentos para assinatura são confeccionados e identificar oportunidades para o escalonamento da solução em futuras versões.
  - **Etapas de Originação e MDO**: A operação começa com a originação, que inclui a solicitação de empréstimo com garantia de imóvel, a condução do lead pelo consultor, biometria e coleta de documentos. O sistema principal utilizado é o MDO, que gerencia as informações do cliente, enquanto o "Contratitas" atua como uma extensão integrada para centralizar dados de garantia e informações cadastrais que eram complexas de editar na ficha do MDO ([00:01:17](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.35h17eme3x9b)) ([00:06:38](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.tppsdeffchy4)).
  - **Sistemas Minutador e Analisador**: O sistema Minutador funciona como uma camada de auditoria que consolida dados do MDO e Contratitas para a geração da minuta de contrato, permitindo que analistas complementem informações faltantes. O Analisador é responsável por fornecer relatórios de crédito e a tabela de amortização, elementos essenciais que compõem o pacote de documentos que o cliente deve assinar ([00:03:38](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.gal61kh7hwdo)).
  - **Justificativa do Uso do Contratitas**: Ronaldo Dias esclareceu que o Contratitas foi desenvolvido para aliviar a carga de edição de dados complexos do projeto legado Amber (MDO), utilizando React para maior agilidade. O sistema permite gerar minutas em formato Doc X, quando ajustes manuais são exigidos por cartórios, ou em formato PDF para os fluxos padrão de operação ([00:06:38](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.tppsdeffchy4)).
  - **Desafios na Geração de Minutas**: A equipe discutiu a natureza fluida dos contratos de Home, que variam conforme a exigência de cada cartório, diferentemente dos produtos de Auto ou Benefícios. Jessica Gonçalves pontuou que, além das exigências cartorárias, a necessidade de edições manuais ocorre devido à falta de campos específicos no sistema ou modelos de contrato não previstos, tornando o Minutador essencial para garantir flexibilidade ([00:09:00](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.srw4xttekj3n)).
  - **Cenários de Edição Manual (Doc X)**: Foram identificados cenários específicos, como o do "anuente/devedor" e do "interveniente quitante", que hoje exigem ajustes manuais no documento Doc X porque as regras de negócio não estão implementadas nos templates. A equipe reconheceu que essas edições manuais dificultam o rastreamento sistêmico e que a padronização via templates é necessária para evitar essa intervenção ([00:12:02](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.zdlvz4fhppyj)).
  - **Estratégia de Padronização para PDF**: A estratégia proposta foca em tornar o PDF o caminho principal para a maioria dos casos. Jessica Gonçalves sugeriu que, para exigências simples, como a data na CCI, ajustes no template principal seriam suficientes, eliminando a necessidade de versões alternativas de contratos e aumentando o volume de processos automatizados via Contracts ([00:15:16](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.n5rbr3vs3m4u)) ([00:17:46](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.qhbdqjgzfyu0)).
  - **Comunicação com a Ox e Backoffice**: O processo de formalização envia todos os documentos salvos na pasta de formalização para a Ox (bancarizador), que realiza a triagem manual. O Contratitas, através do \*Home Formalization Service\*, gerencia essa comunicação e escuta eventuais devolutivas. A equipe optou por manter esse processo estruturado atual para a V1, dada a complexidade do envio ([00:19:59](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.fpuhg37rhtno)).
  - **Aprovação da Ox e Emissão Final**: Após a aprovação da minuta rascunho pela Ox, o sistema extrai o número da CCI e do contrato. Para a minuta final, o envio para a Ox é feito atualmente por e-mail, visto que a integração via API do Contratitas é limitada a uma única interação. Jessica Gonçalves observou que erros operacionais nesta etapa final podem exigir correções mesmo após o início da assinatura ([00:23:07](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.l6f9s169fecb)).
  - **Fluxos de Assinatura (Digital vs. Presencial)**: Existem dois fluxos: digital (maioria) e presencial (cerca de 5 a 7% ao mês). A assinatura presencial exige a contratação de correspondentes e envio físico para a Ox. Guilherme Malinski e a equipe debateram a necessidade de uma sinalização sistêmica para diferenciar os fluxos, sem adicionar complexidade desnecessária ou refluxo ao Minutador ([00:26:46](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.al2gq835ptj6)).
  - **Automação do Fluxo Digital**: O fluxo digital utiliza automações (robôs em Jupiter) que convertem documentos para o formato PDFA, exigido pelos cartórios, e os enviam para a plataforma "Registradores". Esta plataforma gerencia a validade e a criação dos links de assinatura individuais para cada documento ([00:32:02](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.28f95qxi2p93)).
  - **Reflexões sobre a Arquitetura da Solução**: Renato Filippelli provocou a equipe sobre a necessidade de avaliar a arquitetura de plataforma a longo prazo, em vez de focar apenas no Contracts. O grupo concordou que, embora o foco atual seja integrar o Home, é crucial entender o domínio dos dados e quais campos são necessários antes de implementar uma solução definitiva de contrato ([00:34:28](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.47x4w8p3n6gp)).
  - **Processo de Assinatura e Certificação**: A assinatura utiliza certificados digitais (SafeWeb e Valid). O sistema estabelece uma ordem de assinatura: primeiro o cliente, depois a Ox. Guilherme Malinski esclareceu que, embora cada documento tenha um link individual, é possível agrupar os documentos assinados posteriormente para vincular o "gravame" no cartório ([00:37:59](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.69sg89hh1qs9)) ([00:42:00](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.nk18ozrw1gtc)).
  - **Certificados Digitais para Clientes**: Caso o cliente não possua um certificado digital, o consultor auxilia na aquisição através dos parceiros SafeWeb ou Valid, com validade de um ano. Esse processo ocorre antes da etapa de assinatura contratual, garantindo que o cliente esteja apto a formalizar o documento ([00:43:13](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.tpm1nnwlhbn4)).
  - **Registro e Liberação de Recursos**: Após as assinaturas, o fluxo segue para o registro do "gravame" da casa no cartório em nome da Ox. Existem critérios específicos de risco que definem se o pagamento (desembolso) pode ocorrer antes ou depois da subida do protocolo no cartório. Jessica Gonçalves esclareceu que o registro é feito em nome da Ox, atuando como bancarizador ([00:45:09](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.qa9kz5r4pf3g)).
  - **Finalização do Processo (Servicing)**: A etapa de "liberação" é manual e envolve a abertura de tickets no Jira para o time de pagamentos. A integração com o \*servicing\* ocorre automaticamente pelo \*Home Core\* quando critérios como ID do contrato, número da CCI e data da assinatura são preenchidos. Caso falhe, o suporte técnico é acionado ([00:47:18](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.rqzis26bt1j2)).
  - **Proposta para V1 do Contracts**: Guilherme Malinski propôs uma V1 onde um novo botão em \*Home\* solicitaria a geração da minuta final via Contracts no formato PDF. O envio para a Ox seria mantido via e-mail momentaneamente, até que a integração API seja atualizada. A equipe discutiu que, para evoluções futuras, a orquestração do pagamento deve migrar do componente de contrato para o produto, consolidando o fluxo ([00:50:32](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.k4rcx4of5fw8)) ([00:55:11](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.d20o3iqs9jw4)).
  - **Integração do serviço de onboarding e contratos**: Guilherme Malinski propôs que o componente de "Contracts" deve permitir a geração de minutas rascunho em formato PDF, além da versão final, eliminando a dependência do fluxo de geração de documentos em formato Word (DocX) existente no sistema legado "Home". Ronaldo Dias concordou, destacando a necessidade de separar a etapa de confecção do PDF da etapa de assinatura para viabilizar um fluxo mais moderno e eficiente ([00:58:55](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.p8pir3j338js)).
  - **Desafios com o formato DocX**: Erika Miwa Takahama apontou que o uso de arquivos DocX gera ineficiências, pois usuários baixam o arquivo para realizar edições manuais que precisam ser replicadas posteriormente na versão final do documento. Guilherme Malinski explicou que o fluxo ideal consiste em mapear todos os cenários que geram DocX e padronizá-los em PDF, o que aumentaria a elegibilidade de documentos gerados diretamente pelo sistema e reduziria a necessidade de ajustes manuais ([01:01:09](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.xskz8id6up2n)).
  - **Mapeamento de casos de uso e dados**: Jessica Gonçalves identificou que os casos mais frequentes para o uso de DocX incluem situações de anu devedor, intervenientes quitantes e ajustes de datas em Cédulas de Crédito Bancário (CCI). Guilherme Malinski e Ronaldo Dias discutiram a necessidade de modernizar a infraestrutura do sistema "Home" para que informações críticas, como as de IKE (informações internas), sejam preenchidas sistemicamente no backoffice, evitando o preenchimento manual ([01:03:14](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.yrtr2297klom)).
  - **Estratégia de implementação e elegibilidade**: A equipe discutiu iniciar a nova arquitetura com um perfil de cliente mais simples, como participantes únicos, utilizando a geração em PDF como critério de elegibilidade ([01:05:13](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.ck78saapm7so)). Guilherme Malinski sugeriu que, ao implementar esse fluxo simplificado em "Contracts", a equipe conseguirá mapear necessidades de dados e facilitar a transição para a nova arquitetura sem realizar customizações complexas de imediato ([01:06:03](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.yyshnihw35fn)).
  - **Metas para o quarto trimestre e suporte ao legado**: Ronaldo Dias ressaltou que há um objetivo corporativo de ter 5% da operação passando pela nova arquitetura no quarto trimestre, o que gera o desafio de equilibrar esforços entre a manutenção da esteira antiga e a implementação na nova ([01:07:03](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.vepv086gxapf)). Guilherme Malinski propôs replicar a estratégia utilizada no projeto "Auto", começando com a primeira solicitação de crédito para mapear requisitos antes de expandir para outros cenários ([01:08:08](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.wrs4e3n3xks3)).
  - **Restrições de equipe e conhecimento técnico**: Foi discutido que a equipe atual possui conhecimento limitado sobre o fluxo final da esteira de crédito, especialmente no sistema legado "Minutador", cuja tecnologia baseada em Electron JS apresenta vulnerabilidades e dificuldades de manutenção ([01:10:23](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.rkgygd40mvhb)) ([01:18:04](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.7s92y3z0278y)). Devido à falta de capacidade técnica disponível no momento, o grupo concordou que o desenvolvimento será conduzido internamente, aproveitando soluções já existentes ([01:11:25](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.aiivr59wzxi8)).
  - **Padronização de contratos e assinaturas**: Henrique Luiz Sousa sugeriu focar a preparação do componente "Contracts" no mapeamento dos templates e variáveis utilizados no projeto "Auto", que já possui um modelo estruturado ([01:12:13](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.ekltxpp01zpg)). Guilherme Malinski ressaltou a necessidade de contratar um serviço moderno para assinaturas com certificado digital, como o ClickSign, visto que a plataforma atual (Registradores) apresenta instabilidades frequentes e utiliza tecnologias obsoletas como SOAP ([01:13:52](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.a8sefah423dh)).
  - **Análise de dados legados**: Ronaldo Dias ofereceu compartilhar um template de contrato e uma consulta (query) do Snowplow Redshift para analisar as variáveis enviadas atualmente ao WebMerge, ferramenta utilizada na geração de documentos no sistema "Home" ([01:14:47](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.ppv5u042l8z1)) ([01:20:56](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.oa7mvmycop79)). Essa análise permitirá identificar quais informações precisam ser enriquecidas na camada de dados (LAP) para suportar a nova arquitetura de contratos ([01:16:58](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.vwv8g3adwf1u)).
  - **Próximos passos e organização**: Guilherme Malinski e Henrique Luiz Sousa planejaram revisar o fluxo e os próximos passos para o mapeamento das necessidades de dados do sistema "Home" ([01:18:57](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.dtoz12zgudhw)). Ronaldo Dias se comprometeu a incluir membros da equipe em agendas relacionadas ao WebMerge para nivelamento de conhecimento sobre o processo atual, facilitando a transição futura para a nova solução baseada em interfaces de programação de aplicações (API) ([01:19:57](https://docs.google.com/document/d/1xvDRNx9SohD2SgWFQGKgr5lpoh_3lnIDsxyINA9dOgQ/edit?ouid=108913238464406425154#heading=h.objwehlvj8h9)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=lFh-ZW-Mjkj45yVarp00DxIOOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 25, 2026

## **\[Home\] Fluxo as IS | To be Contracts - Transcrição**

### **00:00:00**

  

**Guilherme Malinski:** então tô acabado. Então vou deixar desligado aí. Belê, manos. Eh, eu criei aqui então um fluxo eh de event storm. Tranquilo, ô Renato. Valeu, mano. Eh, eu queri um fluxo aqui de event storm do fluxo de home para mapear o fluxo as IS de como que eles geram, confeccionam o contrato e confeccionam também a etapa que eles chamam lá de enviar para assinaturas os documentos que os clientes precisam. assinar. E também nesse mesmo fluxo, eu já fiz o desenho de uma primeira versão de proposta que eu tenho aqui, tá? Já já com alguns próximos passos para escalar a solução também para uma V2, V3, mas vamos começar a discussão aqui pelo fluxo is que eu vou apresentar. E aí eu trouxe a Jéssica aqui para se eu falar a besteira, ela já me dá um puxão de orelha, ela vai me corrigindo aqui também, beleza? Mas eh aqui é o fluxo de event storm. Então a gente separa aqui os eventos de cada etapa que acontece entre o comando e ação, o ator que tá executando ali aquela tarefa, o sistema que acho que é lá home, eles usam bastante sistemas para fazer toda a etapa ali de formalização até a geração das assinaturas, política regra e aqui uma etapa de gargala lá que é umas outras oportunidades que a gente tem no fluxo, tá?

  
  

### **00:01:17**

  

**Guilherme Malinski:** Mas dividindo aqui em etapas, a gente tem a etapa de originação, que é a etapa de pré-formalização. Deixa eu dar um zoom aqui para vocês que parece que tá muito pequena aí, que lá não muda muito da esteira de alta. a etapa que o cliente ali ele vai solicitar o empréstimo com garantia de imóvel e aí o consultor ali vai conduzir esse lead para que esse lead entenda qual que é a melhor operação que ele quer contratar, qual que é o prazo que ele vai pagar, a operação de crédito. E aí nessa etapa, ele vai fazer ali a biometria, vai fazer a documentoscopia, vai nos enviar os documentos necessários ali, matrícula, vai enviar os documentos que a gente precisa para seguir com esse processo. Uma vez que o que o cliente já tá convencido do que ele quer contratar e passou por essa esteira ali de enviar os documentos pra gente, esse lead ele vai ser movido ali pra etapa de emissão em formalização, tá? A etapa de emissão ela é dividida em quatro principais blocos aqui, tá? tem o MDO, que o MDO a gente já conhece lá por alto, que é onde normalmente a gente preenche as informações ali daquele cliente.

**Henrique Luiz Sousa:** Så

**Guilherme Malinski:** Então a gente coloca o nome, o endereço, tem algumas informações ali no MDO de alta, pelo menos de de calculadora, de crédito, né?

  
  

### **00:02:27**

  

**Guilherme Malinski:** Quais são as informações que ele vai contratar? E tem as etapas ali que os analistas eh se apoiam no MDO para seguir as etapas daquele lead. Então, tem uma uma aba lá de fechamento, tem o tarefador lá também que eles usam que é parecido com o de alta. Tem o Contratitas também, que eu eu chamei ele de irmão aqui do MDO, porque ele fica na mesma URL do MDO, que é uma aba que eles centralizam ali as informações que normalmente são enviadas depois ali para Oxi. Então, são as informações de garantia, que é onde tá aquela casa, qual vai ser o, esqueci o nome do Não é consórcio. Como que é o nome? Cartório. Consórcio é f\*\*\*.

**Jessica Gonçalves:** Угу.

**Guilherme Malinski:** Eh, aonde é o cartório também lá que a gente vai colocar dentro do contratitas e é onde a gente também envia a minuta rascunho paraa validação ali da Ox para ver se ela vai aprovar ou não. E posteriormente ali eh a gente vai receber um retorno dela se deu tudo certo ou não pelo contratitas. E não, ele tá torto mesmo. É um efeito que tá já vou pegar o feedback que não foi muito confortável, então depois eu já peço para ele arrumar aí.

  
  

### **00:03:38**

  

**Guilherme Malinski:** Mas tá torto mesmo. Os os principalmente os em laranja aqui, eles estão tortos, tá? E o azul também tô vendo aqui, cara. Parece agora tô meio tonto também,

**Henrique Luiz Sousa:** É, o azul tá meio torto também,

**Guilherme Malinski:** cara.

**Henrique Luiz Sousa:** cara.

**Guilherme Malinski:** Não, mas vou

**Renato Filippelli:** Não,

**Henrique Luiz Sousa:** Azul que tá me incomodando

**Renato Filippelli:** eu achei que eu tava tava vendo coisa já tava vendo se tem água aqui perto.

**Guilherme Malinski:** dar

**Henrique Luiz Sousa:** mais.

**Guilherme Malinski:** não, mas tá torto mesmo. Não é só você não. Mas boa. E a gente tem o minutador, que o minutador ele é como se fosse um, eu eu tô eu enxerguei ele como um sistema de auditoria, tá? que daí todas as informações do MDO, do contratitas, de toda a esteira do cliente vão lá pro minutador, que é onde os analistas ali de formalização eles vão dando um cheque ali nas informações do cliente e complementando o que tá faltando preencher ali no minutador, que nada mais é que ali que hoje é gerada a minuta rascunho e posteriormente a minuta final, que aqui vai no bloco de documentos ali que o cliente vai precisar assinar, tá?

  
  

### **00:04:31**

  

**Guilherme Malinski:** Então lá é o é uma fonte de verdade de informações para essas etapas aqui, beleza? Não que as outras também não precisam ser preenchidas, porque cada uma tem uma função aqui dentro da esteira de home, tá? E tem o analisador, que o analisador é onde a gente obtém o relatório de crédito sobre aquela operação do cliente de home, que é mais para controle interno ali que a gente segue, e a tabela de amortização ali daquele cliente que também é faz parte ali da operação de crédito. Só que essa o cliente precisa assinar dentro do envelope de documentos, tá? Aí passando no detalhe aqui da esteira de emissão, só para vocês entenderem. A gente tem a primeira etapa que vai ser no MDO, que o analista vai preencher as informações aqui que são coletadas da matrícula, que eles se baseiam muito ali na matrícula para preencher as informações do cliente. Eh, depois que eles coletam ali as informações da matrícula, eles vão analisar a biometria, vão analisar a documentoscopia, vão fazer a validação lá pelo Netrim, que hoje em alta a gente já tá automatizado ali nesse fluxo, principalmente em autoserviço, que a gente vai ali lá chave Pix do cliente. E hoje eles fazem isso de forma manual ali por home, tá?

  
  

### **00:05:36**

  

**Guilherme Malinski:** Mas aqui não, aqui eu só tô passando na esteira, não vou entrar muito no detalhe que aqui não impacta a gente. Dado que eles preenchem todas as informações desse cliente aqui na ficha do MDO, ela vai ficar disponível ali para gerar um PDF dessa ficha, que ela também vai ser assinada ali pelo cliente em algum momento, tá? Não, não agora, mas daqui a pouco ela vai. Então, já pode girar a ficha nesse momento. Após preencher o MDO, os analistas vão lá pro contratitas preencher essas informações contratuais importantes ali. Então, tem o relacionamento entre o solicitante do crédito e as outras pessoas participantes que tem que preencher no contratitas, tem que preencher as informações da garantia, o endereço, aonde é o não é consórcio, como que é o nome, mano? Sempre esquero. Cartório, c\*\*\*\*\*\*. Tem que preencher a informação do cartório também que tá tá lá na matrícula,

**Ronaldo Dias:** Cartório.

**Guilherme Malinski:** que é um documento que o cliente nos envia também. Título aquisitivo dele aqui também. Então são dados ali que a gente vai enviar depois paraa Ox, que é o bancarizador. Uma vez que preenche.

  
  

### **00:06:38**

  

**Guilherme Malinski:** Quer falar aí,

**Ronaldo Dias:** Só para complementar aqui,

**Guilherme Malinski:** ô Ronaldo?

**Ronaldo Dias:** tá gente? Eh, o Contratitas, ele tem esses dados cadastrados aí, eh, porque a ficha do MDO de home é no Amber, é um projeto bem difícil de mexer. Então, a gente foi numa estratégia de tirar de lá e levar algumas coisas novas que estão sendo feitas para um projeto já para projetos em React. E aí o Contratitas, ele tem essas edições aí, mas basicamente é dado cadastral que deveria estar na ficha, só não tava porque era complicado de mexer na ficha original ali, tá?

**Guilherme Malinski:** Boa.

**Ronaldo Dias:** Pode seguir, mano.

**Guilherme Malinski:** Perfeito. Valeu, Ronaldo. E aí, eh, uma vez que preenche o contratitas, eles vão lá pro minutador, que daí no minutador eles preencham o que tá faltando. que normalmente o endereço, se eu não me engano, é uma das informações que não puxa lá no minutador e o restante normalmente ela tende a puxar automático já do que tá no MDO e o que tá no Contratitas ali também de informação. Eles vão só fazendo o processo de auditoria para confirmar se tá tudo certinho lá. Uma vez que eles validam o minutador e tem esse evento de minuta rascunho gerado aqui, que é o que depois eles vão poder gerar essa minuta rascunha, uma vez que termina toda essa etapa do do minutador de preencher as informações,

  
  

### **00:07:52**

  

**Guilherme Malinski:** que ela é um template lá de contrato e ela tem duas modalidades. A gente pode gerar ela em doc X hoje ou no formato PDF. O doc X ele é gerado para quando os analistas vão precisar ajustar alguma cláusula daquele contrato de forma manual. Ou seja, a gente recebe vários apontamentos de vários cartórios para orientações que eles quase que obrigam a gente a colocar lá no contrato para que esse contrato possa seguir adiante, tá? Então são tem um mapeamento lá que alguém em algum momento desenvolveu para receber as orientações desse cartório e esse essas orientações devem estar no contrato lá. quando quando o cartório exigir, tá? E tem o cenário de PDF lá, que é o cenário que não precisa fazer nenhuma alteração, só que já tá sendo devolvido ali pra gente de informações dos clientes, a gente já consegue seguir. Boa.

**Henrique Luiz Sousa:** Ô,

**Guilherme Malinski:** Tem essa daí que a Jéssica falou também.

**Henrique Luiz Sousa:** Gui, tá. Então,

**Guilherme Malinski:** Fala aí.

**Henrique Luiz Sousa:** o minutador ele faz o gerenciamento do do template do contrato e as edições.

**Guilherme Malinski:** Não, o minutador.

**Ronaldo Dias:** এ pega a informação de todos os outros sistemas.

**Guilherme Malinski:** Isso.

  
  

### **00:09:00**

  

**Henrique Luiz Sousa:** Hum.

**Ronaldo Dias:** Ele permite que a que a pessoa faça um check para ver se tá tudo certo, mas permite editar também,

**Henrique Luiz Sousa:** Tá,

**Ronaldo Dias:** tá? Ele tem uma base própria que dá para editar.

**Henrique Luiz Sousa:** tá bom.

**Ronaldo Dias:** Estando tudo OK, ele permite gerar um contrato, né, que aí pode sair como PDF,

**Henrique Luiz Sousa:** Tá.

**Ronaldo Dias:** que é o padrão, é o mais usado. Me corrige aí já se tiver passando informação errada, mas eu acho que é o mais usado. Mas a gente tem alguns adesar em em doc justamente para poder editar manualmente mesmo o documento. Não que o cliente vai assinar o doc X, mas a gente gera indoc para poder manipular o arquivo, tá?

**Henrique Luiz Sousa:** Tá bom? Pensando numa tentando fazer uma analogia com o que a gente eh a estrutura que a gente tem em alto,

**Guilherme Malinski:** M.

**Henrique Luiz Sousa:** assim, o contratitas ele seria equivalente a LAP. Ele reúne ali as informações e e de outros lugares.

**Guilherme Malinski:** Eu

**Henrique Luiz Sousa:** E o minutador seria mais ou menos o o quê?

**Ronaldo Dias:** Acho que não

**Henrique Luiz Sousa:** Seria o Não tem.

**Guilherme Malinski:** acho que é o contrário. Eu acho que o minutador seria Lap,

  
  

### **00:09:58**

  

**Ronaldo Dias:** existe.

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** eu acho. Ô Henrique. Eu acho. Talvez,

**Henrique Luiz Sousa:** tá.

**Ronaldo Dias:** É,

**Guilherme Malinski:** porque ele que seria o dono das informações finais aqui para gerar um contrato.

**Ronaldo Dias:** ó, o MDO e o minutador,

**Guilherme Malinski:** Вот.

**Ronaldo Dias:** esses temas que a gente tá citando, que tá cadastrando dados, deveria ser o nosso visualizador de lápis, que é onde a gente consegue ver a proposta como toda.

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** É a fonte da verdade. É o um sistema que hoje não existe na nossa estrutura nova,

**Henrique Luiz Sousa:** Tá.

**Ronaldo Dias:** que eu acho que é uma das features que tem no no minutador, é um que tem essa capacidade de fazer esse check, essa verificação que em home é para gente fazer. Tem que ver se a gente poderia não ter, mas eu acho que deveria continuar existindo, né? E essa customização de cláusulas que home precisa, dependendo do cartório. Isso, acho que hoje a gente não tem nenhum sistema que faça isso. Então não tem um equivalente.

**Henrique Luiz Sousa:** Mhm.

**Ronaldo Dias:** Contrato de auto e de benefícios, ele é bem fechadinho naquele modelo.

**Jessica Gonçalves:** У.

**Ronaldo Dias:** O de home ele ele é mais fluido de acordo com o cartório.

  
  

### **00:11:04**

  

**Ronaldo Dias:** Cada cartório é meio que uma instituição única com as suas regras ali, né? Então acho que hoje não tem um equivalente mesmo.

**Henrique Luiz Sousa:** Entendi.

**Jessica Gonçalves:** Eu tenho só para eu contribuir aqui,

**Henrique Luiz Sousa:** Tá.

**Jessica Gonçalves:** porque eu acho que é importante, não é só um problema de cartório, tá? Até porque cláusula contratual, na sua grande maioria a gente conseguiu colocar dentro door. O problema é que a gente tem modelos de contratos que também não estão eh previstos dentro do sistema. E a gente tem campos faltando no minutador. E aí a gente tem realmente casos de cartórios que hoje a gente não conseguiu colocar no sistema e a gente precisa alterar na mão. Então tem alguns motivos para alterações manuais. Yeah.

**Guilherme Malinski:** Boa. E aí, que nem a Jéssica comentou aqui,

**Henrique Luiz Sousa:** Мо.

**Guilherme Malinski:** tem alguns deles, tá, que eu tentei mapear aqui. Tem um cenário lá que é até comum lá deles gerarem do XX, que é esse do anu X devedor. Alguns cartórios lá. Okay. cartório ou é a óx Jéssica? Não lembro.

**Jessica Gonçalves:** Aqui foi por conta de cartório. A gente teve que mudar porque tava dando

  
  

### **00:12:02**

  

**Guilherme Malinski:** Tá boa. Então aqui tem um cenário lá que o cartório ele exige que,

**Jessica Gonçalves:** exigência.

**Guilherme Malinski:** cara, eu não vou conseguir explicar isso aqui. A Jéssica me explicou duas, três vezes. Eu consegui entender quando eu vejo a explicação do vídeo dela, mas eh resumindo, o que vem def lá no no na minuta é o anu é o devedor, Jéssica? É o anu, né?

**Jessica Gonçalves:** Venha noente e a gente precisa para devedor.

**Guilherme Malinski:** Isso. E aí algum cenário lá, o cartório ele entende que o participante da operação lá ele é um devedor lá da operação, que é o que ele quer, que ele entende que ele deve seguir com o contrato. Então aqui é um é assim, eh, a gente já consegue identificar quais são os cenários que vão ser anuente, quais são os cenários que vão ser o devedor, mas não tá pronto essa essa minuta, né, de de template de contrato para um cenário e pro outro. a gente só tem uma pronta lá, que é o que utiliza. E aí, para esse cenário aqui, tem que gerar esse doc X e alterar manualmente lá para seguir, tá? Aqui, só fazendo uma gestão de templates ali, talvez das minutas para esse, principalmente para esse cenário, né?

  
  

### **00:13:02**

  

**Guilherme Malinski:** Quando for um e outro, já resolveriam dos problemas lá também, tá? Tem um outro cenário que é pro caso que é o IK. Quando é I e Q, eles têm que inserir também manualmente lá na cláusula oito as informações do interveniente quitante dentro da minuta. Então tem que informar lá quem que é o quem que tá quem que vai quitar, né? Na verdade, quem é o dono do daquela operação naquele momento e as informações do da financiadora lá, né, da informação da da casa do cliente aonde ela tá vinculada. Então essa daí também é manual. E tem uma outra exigência do cartório que acaba acontecendo, que é quando o cartório exige que a data da CC da, não sei se é essa aqui que eu anotei aqui, ó, que a data da CCI, ela também precisa aparecer junto ali na frente o a data e o ano daquela

**Jessica Gonçalves:** Ja.

**Guilherme Malinski:** operação ali daquele cliente, né? Então é outra informação que algum cartório vai exigir e eles vão ter que preencher manualmente, tá? Então, para todo cenário que é doc X ali, vai ter uma ação manual do analista para corrigir essa minuta que hoje não existe os templates e nem as regras lá eh do lado de home para que cada cenário seja um tipo de perfil, assim podemos dizer, para que não precise alterar manualmente ali no momento de geração de contrato pelos analistas de homem.

  
  

### **00:14:20**

  

**Guilherme Malinski:** Fala aí,

**Renato Filippelli:** Mas Gu,

**Guilherme Malinski:** Renato.

**Renato Filippelli:** a gente tem esses mapeamentos já ou isso não é um uma necessidade do negócio ser ser flexível

**Guilherme Malinski:** Boa. Pro cenário de PDF de TX,

**Renato Filippelli:** bastante?

**Guilherme Malinski:** a gente tem, eu mapeei lá um pouquinho dos cenários que a gente tem. Tem alguns que a gente já consegue tentar. Aí eu não sei como que a gente vai dividir isso, tá? se a gente faria os ajustes do lado de home para porque assim, hoje na nova estrutura de contrato é o produto que tem os templates de contrato já ajustados lá, né? As minutas é o produto que cuida. Yeah.

**Renato Filippelli:** Desculpa te cortar, mano.

**Guilherme Malinski:** Pode

**Renato Filippelli:** Desculpa, mas falando no processo de hoje,

**Guilherme Malinski:** falar

**Renato Filippelli:** a gente tem um padrão para pra gente criar templates ou acho que, pelo que eu tô entendendo, não é?

**Guilherme Malinski:** em home. Em home não.

**Jessica Gonçalves:** Ora

**Renato Filippelli:** Então, a gente não tem que ir por essa estratégia,

**Guilherme Malinski:** Em home não.

**Renato Filippelli:** possivelmente a gente ter que abrir o o no o eh ter que abrir a plataforma

  
  

### **00:15:16**

  

**Guilherme Malinski:** Exato.

**Renato Filippelli:** para ser flexível e atender essa necessidade de home.

**Guilherme Malinski:** ou o a primeira V1 que eu imaginei é o formato que é o PDF, tá? que é o mais usado ali, que já não tem alteração no formato, ele passar pela esteira de conto,

**Ronaldo Dias:** Eh,

**Guilherme Malinski:** tá?

**Ronaldo Dias:** acho que na verdade a gente deveria mirar o PDF. como caminho principal pro maior número de casos possíveis para eventualmente nem precisar de doc.

**Guilherme Malinski:** Isso.

**Ronaldo Dias:** O doc, o doc é uma alternativa para quando o sistema não conseguiu contornar hoje, tá? Quando a gente não conseguiu resolver sistemicamente, aí gera o documento e a pessoa faz na mão. Mas não é o mundo ideal, né? Porque isso só tá materializado num documento. O sistema não, o sistema não tem essa informação que foi imputada na mão ali. Então você perde um pouco o tracking disso. É um caminho pra gente seguir, mas não é o ideal. Então,

**Guilherme Malinski:** Isso.

**Ronaldo Dias:** estamos fazendo, refazendo as coisas. Se a gente conseguir não existir Doc X é o melhor dos mundos.

**Guilherme Malinski:** E para resolver isso de eh não existir o doc X, a gente já tem alguns caminhos aqui que a gente já consegue ajustar, que é ajustando a minuta e a regra de negócio do lado de home para definir qual que é a minuta que vai chamar para gerar o contrato.

  
  

### **00:16:35**

  

**Guilherme Malinski:** Isso não existe hoje. Só tem uma minuta, que é a padrão, uma única. E essa única é ajustada manualmente por conta de faltar a feature mesmo lá em home, tá?

**Henrique Luiz Sousa:** Так.

**Guilherme Malinski:** Essa é uma V2, eu imagino, tá? Eu não seguiria nessa daí de outros perfis por enquanto, porque tem que falar com liga ou gerar uma nova versão pro caso de IK. Vai ter que puxar os dados do IK para preencher essa minuta. Vai ter que identificar qual que é o cartório que identifica que precisa preencher a data do contrato na CCI, criar essa regra de negócio em home para que quando chamar contencher essas variáveis. O anuente X devedor, mesma coisa, tem que ter uma minuta, uma diferente da outra. Ao depender da regra de negócio do perfil do lead, a gente chama aquela minuta e só preenche as informações também. Esse é o cenário do doc X lá, que é uma V2 aqui, eu entendo, tá? Fala aí, Jéssica.

**Jessica Gonçalves:** Eh,

**Henrique Luiz Sousa:** M.

**Jessica Gonçalves:** assim, a gente tem vário, esse aqui são três, três possibilidades, tá? A gente tem alguns outros modelos de que a gente precisa alterar manualmente, mas nessa linda que você trouxe, o seguinte, eu acho que data do contrato anu devedor, por exemplo, a gente não precisaria de outra versão, tá?

  
  

### **00:17:46**

  

**Jessica Gonçalves:** Acho que se a gente alterasse a versão principal, a gente já não teria porque eu não tenho problema em ter uma informação a mais. Então, por exemplo, a data do contrato na CCI, não é um problema que ela esteja em os contratos, eu já vou garantir para todos que pedirem, porque o cartório não vai ligar de ter uma data a mais. O problemaente devedor, ele é em tudo. Então, se eu alterar a minuta principal, eu deixo de ter esse problema. Eh, agora outros, por exemplo, intervenitante, eu nem tenho onde preencher esses campos para puxar. Então, aí é uma outra coisa, mas a gente tem eh alterações que a gente faz hoje manualmente. Se a gente alterasse no template principal, a gente já resolveria boa parte.

**Guilherme Malinski:** Boa. Perfeito. Muito obrigado aí, Jéssica, pela visão. Então, eh, o anu data da CCI,

**Jessica Gonçalves:** É, dos que tem aqui seria no data da CCI. Eu tenho outras coisas de alteração que eu preciso fazer manualmente,

**Guilherme Malinski:** tá?

**Jessica Gonçalves:** mas essas eu sei que eu conseguiria. Por exemplo, se eu alterasse a o template da minuta, a gente já teria gens.

**Guilherme Malinski:** É,

**Jessica Gonçalves:** M.

  
  

### **00:18:49**

  

**Guilherme Malinski:** isso é bem legal porque no geral é um, não sei o que que tem que fazer do lado de lá, não faço nem ideia, mas eh eu eu entendo que é bem mais simples do que você gerar uma nova regra lá para uma nova minuto em home, né? E aí aqui a gente já consegue até aumentar o share de elits que vão passar na geração por PDF, que não vai precisar de alteração, né? Que aumenta o fluxo que na V1 que eu vou sugerir aqui vai passar por cont, tá? Mas boa. Eh, aí, enfim, aqui depois eu só vejo com a Jéssica lá os outros cenários que a gente pode tentar pensar, mas o IK lá é um que já é um blocker lá, porque não existe um campo que a gente consegue coletar hoje para incluir na minuta automaticamente lá, tá? Então, teria que ter um cenário assim também, puxar informação e preencher na minuta. Boa? Voltando aqui, eh, depois que a gente gera essa minuta rascunho, a gente pega lá no no analisador o relatório de crédito e a tabela de amortização. A de amortização vai pro cliente assinar e a de crédito não, é só para controle interno. Eh, eles vão lá no no Contratitas novamente, eles vão enviar essa minuta rascunho aqui paraa Oxi, uma vez que tá todos esses documentos aqui.

  
  

### **00:19:59**

  

**Guilherme Malinski:** Então, a ficha do MDO, a minuta rascunho e a tabela de amortização. Em alguns cenários tem alguns outros documentos também, tem a declaração negativa, não sei se é esse o nome, mas é quando o cliente já quita lá algum algum IQ lá ou precisa quitar. É

**Jessica Gonçalves:** Não, eh, a gente tem declaração negativa de união estável, negativa ou positiva,

**Guilherme Malinski:** isso.

**Jessica Gonçalves:** né? Então, declarações que indicam-se que a gente tem união estável ou não. A gente pode ter requerimentos que são enviados pro cartório, tem declaração que jurídico pede, então às vezes uma declaração de residência. Aí pode ter vários cenários. Mas os principais são é a declaração negativa de união estável e requerimento.

**Guilherme Malinski:** Boa. E aí todos esses documentos eles são salvos lá numa pastinha do MDO que é a minuta rascunho, que daí eles salvam todos esses documentos lá e quando eles vão pro contratitas enviar esse rascunho ali paraa Oxi, esse conjunto Yeah. de documentos, vai tudo paraa Ox para eles validarem lá do lado deles e ver se eles vão aprovar essa operação ou

**Ronaldo Dias:** A gente nem manda uma categoria só,

**Guilherme Malinski:** não.

**Ronaldo Dias:** tá, para ox.

  
  

### **00:21:06**

  

**Ronaldo Dias:** A gente literalmente manda tudo que existe de documento daquela operação e a Ox separa lá do lado deles, tá?

**Guilherme Malinski:** Identidade também,

**Ronaldo Dias:** Manda

**Guilherme Malinski:** tá? Tá

**Jessica Gonçalves:** Eh,

**Ronaldo Dias:** tudo.

**Jessica Gonçalves:** a todos os documentos que estão hoje dentro da pasta documentos da MDO,

**Guilherme Malinski:** perfeito.

**Jessica Gonçalves:** vão todos juntos.

**Guilherme Malinski:** Tá. Então

**Ronaldo Dias:** É, eles já pediram para no passado pra gente mandar separadinho, estruturado, mas eh o depara de árvore de documentos bem complexo.

**Jessica Gonçalves:** O

**Guilherme Malinski:** perfeito.

**Jessica Gonçalves:** que

**Henrique Luiz Sousa:** E

**Ronaldo Dias:** A gente combinou de mandar uma um pacote todo e eles separam manualmente do lado deles, tá?

**Jessica Gonçalves:** é o que eles têm de separação? Eh, por exemplo, a gente tem quatro pastas principais lá e aí vai separando essas quatro pastas. Então tem a pasta de formalização eh geral, operação jurídico, isso vai separado e a pasta do cliente também vai só dados do cliente, mas se tiver 50 documentos dentro da pasta operação, aí vai tudo 50 documentos vai dentro dessa pasta sem separação. M.

**Henrique Luiz Sousa:** E uma dúvida, quem quem que é o responsável, a qual é a aplicação responsável por essa comunicação com a Ox,

**Guilherme Malinski:** Essa é o contratitas.

  
  

### **00:22:11**

  

**Henrique Luiz Sousa:** meu Contratitas. Tá aí pensando,

**Ronaldo Dias:** Opa, oitas é o front,

**Guilherme Malinski:** Isso.

**Ronaldo Dias:** tá?

**Henrique Luiz Sousa:** hum,

**Ronaldo Dias:** Tem um serviço que chama eh Home Formalization Service.

**Henrique Luiz Sousa:** tá.

**Ronaldo Dias:** Eh, ele é o backend que faz esse processo todo,

**Henrique Luiz Sousa:** Tá

**Ronaldo Dias:** tá?

**Guilherme Malinski:** Ele escuta também um evento de quando a Oxi tem alguma devolutiva sobre aqueles documentos,

**Henrique Luiz Sousa:** bom.

**Guilherme Malinski:** tá? E aí normalmente também os analistas de formalização fazem um parecer ali quando estão enviando aqueles documentos paraa Ox validar, né? Eles colocam alguns apontamentos para que a Ox não fique eh perguntando muita coisa ali. Então eles já antecipam lá antes da Ox fazer um refluxo só para perguntar de alguma coisa, né? Então tem algumas observações que eles colocam nesse

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** processo.

**Henrique Luiz Sousa:** Tá. E aí essa comunicação ela vai permanecer onde tá, pelo menos por enquanto, né? ela não entraria no no começo,

**Guilherme Malinski:** Isso.

**Henrique Luiz Sousa:** né, na na V0

**Guilherme Malinski:** Isso. Porque até até eu fiquei pensando hoje só a geração do contrato,

  
  

### **00:23:07**

  

**Henrique Luiz Sousa:** aí.

**Guilherme Malinski:** ela já tem um custo aqui pela Click Sign. ela já traz um custo para nós, por mais que ela expire, ela vai trazer um custo. Então, nesse cenário, eu ainda manteria como é assim. E aí eu vou apresentar V1 aqui daqui a pouquinho, daí vocês vão entender o fluxo, mas acho que vai ficar melhor mesmo por conta desse cenário que eu tenho que ouvir ainda uma ox, ver os apontamentos e corrigir manual em algum cenário ali o que ela me mandar ou às vezes ela dá a certeza ali, bola pra frente, melhor cenário. Beleza? Mas aí a gente envia essa minuta paraa Ox junto com os outros documentos ali daquele

**Henrique Luiz Sousa:** О.

**Guilherme Malinski:** cliente. A gente, se a gente receber a aprovação da OX sobre a minuta rascunho e tiver tudo certinho, eles vão nos devolver ali duas informações importantes, que é pra gente gerar o contrato final ali. M. final daquele cliente, que é o número de CCI e o número do contrato. Quando a Ox devolve essas informações aqui pra gente, a gente vai lá no minutador e aperta um botãozinho lá para extrair essas informações. Ele extrai e preenche no minutador essas duas informações faltantes que só vão chegar pra gente quando aprovar essa esse cliente ali, né?

  
  

### **00:24:19**

  

**Guilherme Malinski:** O cliente e os conjuntos de documentos dele. Beleza? Eh, uma vez a minuta rasconha aprovada ali pela Ox, a gente vai receber essas informações, a gente já vai conseguir lá no minutador gerar uma minuta final ali para aquele cliente depois assinar, beleza? Com o número de CCI e o número do contrato. Aí, seguindo aqui, eh, quando gera essa minuta final, a gente também envia ela ali paraa Ox depois. Mas a gente envia via e-mail hoje, porque a API lá só permite a gente enviar uma vez ali pelo que eu tinha visto lá. E aí a gente não consegue enviar final de novo ali para eles pelo contratitas. A gente tem que ir lá pelo e-mail, marcar o e-mail lá do pessoal que vai receber e aí a gente envia a minuta final paraa validação deles, tá? Aí aqui, Jéssica, eu fiquei com uma dúvida que eu até fiquei te perguntar, mas acho que eu não perguntei. Aqui nesse cenário, existe caso que eles vão devolver para corrigir alguma coisa mesmo na minuta final ou

**Jessica Gonçalves:** existe. É bem ruim,

**Guilherme Malinski:** não?

**Jessica Gonçalves:** inclusive porque depois que a gente a gente libera é no mesmo momento que a gente envia pro e-mail, então pode acontecer como já aconteceu do cliente já ter assinado.

  
  

### **00:25:35**

  

**Jessica Gonçalves:** Eh, mas aí são por erros operacionais, assim, não é tão comum não. Às vezes eles deixaram passar alguma coisa lá.

**Guilherme Malinski:** Tá bom, beleza. Boa. Eh, se der tudo certo aqui nesse cenário e o e os clientes assinarem ali esses documentos, ah, não, desculpa. Aqui a gente salva depois que a gente girou a minuta rascunho final. a gente salva ela dentro de uma nova pastinha do MDO, que a gente chama ela de minuta, que são definitivamente depois todos os documentos que vão ser enviados ali pro cliente assinar. Então, que que nem eu comentei, tem a ficha que é gerada no MDO, vai ter a tabela de amortização, vai ter a minuta final e alguns outros cenários outros documentos ali que os clientes também vão assinar, tá? Então, eles são todos salvos lá no MDO, nessa pastinha minuta aqui, os documentos que vão compor esse envelope paraa assinatura. Beleza? Esse aqui é o processo de emissão desse contrato da confecção. E aí depois vai vir a etapa de assinatura. Na assinatura tem dois fluxos. Tem o fluxo que é assinatura digital e tem o fluxo que é assinatura presencial que é quando presencial.

  
  

### **00:26:46**

  

**Guilherme Malinski:** Nem vou entrar no detalhe, galera. Eu não vou nem olhar para esse caso aqui, porque o presencial é quando definitivamente a gente contrata um correspondente para ir lá no

**Henrique Luiz Sousa:** Ne.

**Guilherme Malinski:** cartório junto com o cliente para que os dois assinem manualmente. Yes. inicialmente o contrato naquele cartório. Depois das assinaturas, o correspondente digitaliza esse documento, manda pra gente, depois ele envia esse documento lá pra Oxy presencialmente para eles assinarem. Ele não vai a pé, né? Mas ele manda lá por correio lá, pelo que eu entendi, esse documento pra Ox. E aí a Ox assina também manualmente esse documento do lado deles quando é presencial, tá? E hoje,

**Ronaldo Dias:** Ainda tem assinatura presencial mesmo que não tinha mais.

**Guilherme Malinski:** eh, pelo que eu vi com elas lá,

**Jessica Gonçalves:** Tem mais ou menos uns tem de 5 a 7% por mês,

**Guilherme Malinski:** é,

**Jessica Gonçalves:** mais ou

**Ronaldo Dias:** Caraca, até que não é tão pouco.

**Jessica Gonçalves:** menos.

**Ronaldo Dias:** Achei até que nem tinha.

**Guilherme Malinski:** é. Aí aqui esse fluxo eu nem entrei no detalhe. Posso até falar da ordem errada, tá? Mas enfim, eu fiquei até confuso lá na hora porque eu não É assim

  
  

### **00:27:41**

  

**Jessica Gonçalves:** Não, geralmente é assim. Geralmente é assim. O que às vezes acontece porque o cliente costuma morar porque depois todo mundo

**Guilherme Malinski:** mesmo,

**Jessica Gonçalves:** assina e esse contrato ainda tem que voltar pro cartório às vezes, né, paraa cidade, né, então às vezes o que pode acontecer é dar o que você assinar primeiro, mas por uma questão de custo. De qualquer forma,

**Guilherme Malinski:** certo?

**Jessica Gonçalves:** esse contrato vai ter que rodar por aí para ser assinado.

**Guilherme Malinski:** Loucura, tá, galera, esse processo aí. E aí aqui tem um um pequeno ponto que hoje não tem hoje eles têm uma marcação sobre se seria presencial ou digital, mas é lá naquele pipe lá que é uma esteira que eles vão puxando os leads lá. Então, não sei se a gente puxaria essa informação de algum lugar ou o mais ideal seria estar lá no minutador ou em algum outro lugar essa informação para que a gente só gerasse o contrato pela por contrax quando fosse um contrato digital, né, que tivesse assinatura digital pra gente até preparar as assinaturas e implementar o modelo de assinatura por certificado digital, tá?

**Ronaldo Dias:** Coloca na ficha, mas não coloca no minutador não.

**Guilherme Malinski:** Tá.

**Ronaldo Dias:** Tudo que termina com dor em home é doloroso. Você não vai querer mexer

  
  

### **00:28:44**

  

**Guilherme Malinski:** Beleza. Não,

**Ronaldo Dias:** lá.

**Guilherme Malinski:** show de bola.

**Jessica Gonçalves:** É

**Guilherme Malinski:** Porque essa informação seria importante pra gente receber como variável para definir quando que vai gerar,

**Jessica Gonçalves:** uma

**Guilherme Malinski:** sabe? Isso não não tem nenhum nenhum sistema hoje ali.

**Jessica Gonçalves:** coisa também que não por esse ponto que o Ronaldo trouxe, mas que a gente eu não ia colocaria noador antes. asas digitais, a gente precisava qualificar quem iria assinar como testemunha e isso gerava um refluxo, porque o cliente pode querer começar a assinar digital, não dá certo, tem que assinar, assinar físico e tal. Nisso a gente tinha que ficar remitindo esses contratos. Então, quando a gente tirou essa necessidade ali no minutador, porque legalmente não precisa, reduziu esse refluxo. Então, a mesma minuta ela serve tanto paraa assinatura digital quanto física. Eu acho que seria interessante ter algum tipo de marcação para vocês entenderem quanto será gerado por aí, mas eu não alteraria nada no sistema para não gerar esse refluxo de reemissão.

**Guilherme Malinski:** Certo? É aqui eu só vou precisar ver porque eu não sei se a click ela faz um envelope de documentos para para fazer essa emissão, né? Tô tentando lembrar aqui.

  
  

### **00:29:59**

  

**Guilherme Malinski:** Mais uma dúvida, Jéssica. Quando é uma assinatura presencial, eh, a gente só imprime esses documentos aqui e espera uma, não precisa fazer mais nada, né? Só imprimir os documentos que a gente já anexou na ficha, né?

**Jessica Gonçalves:** É, é, ou a gente imprime, se, por exemplo, foi em São Paulo e foi um correspondente, ou a gente manda pra cidade do cliente, o correspondente imprime lá, mas é o mesmo arquivo.

**Guilherme Malinski:** Ah, então teoricamente a gente nem chamaria a geração ali do isso do lado de

**Jessica Gonçalves:** Eu

**Guilherme Malinski:** é que você não é de OPC lá de operações cartor horárias, mas lá eles chamam essa eles geram essas assinaturas digitais quando é uma assinatura digital, mas se for presencial eles nem vai passar pela estra deles lá. Então, né? esse caso

**Jessica Gonçalves:** eu acho que o que eles tal não sei, tá? Se eu ten que confirmar com a Suzana,

**Guilherme Malinski:** presencial.

**Jessica Gonçalves:** mas o que eu acho é que eles da do digital é porque eles são responsáveis por emitir certificados digitais também. Então hoje tem essa diferenciação. E aí a assinatura física eles precisam a presencial, né? Eles precisam contratar correspondente,

**Guilherme Malinski:** Ah,

**Jessica Gonçalves:** mas eu não sei o que que muda.

  
  

### **00:31:01**

  

**Guilherme Malinski:** tá.

**Jessica Gonçalves:** Eu não, o arquivo não muda, é o mesmo. Vocês vão pegar todos na mesma pasta lá do MDO e ou vai para assinatura digital, pro sistema do registrador e ou vai pro correspondente.

**Guilherme Malinski:** Perfeito. Não, beleza. Acho que aqui fez sentido. Top. Eh, beleza. Deixa eu ver onde eu parei aqui. Boa. Aí a gente tem essas duas etapas aqui, que é o digital e o presencial. No digital, que é a maior parte aqui, a gente vai ter que ter alguma forma só de identificar se vai ser o digital presencial, caso tenha algum impacto ali na esteira. Mas eu, pelo que eu me lembro, não tem impacto não, tá? Se for o digital, vai chegar para emitir as assinaturas. Se for o presencial, não vai ser nem nem ser chegado a chamar a aplicação de contracts para fazer a confecção desse envelope e criar as assinaturas, tá? Uma vez que é digital, porque é os os mesmos documentos que já estão ali no MDA, tá? Vou passar só pelo digital aqui para ficar para aproveitar o tempo, mas a gente tem quatro principais sistemas aqui também, tá?

  
  

### **00:32:02**

  

**Guilherme Malinski:** A gente tem os pipes ali que são onde eles vão gerenciando ali os fluxos de status, né, desse desse lead. Vai ter a automação que roda ali, que ela já puxa os documentos anexados no MDO, já sobe na plataforma que hoje gerencia a criação de assinaturas, que é o registradores aqui, que é essa plataforma aqui que ele vai subir lá automático e vai ter a Ox ali depois assinando esse documento por último para que definitivamente a gente consiga avançar no processo, tá? Entrando no detalhe, o analista lá de OPC, ele vai preencher o formulário do cliente e vai concentrar o caso ali no pipe. Então ele só vai descrever ali as etapas daquele cliente ali rapidão. Uma vez que ele finaliza isso daqui, tem uma automação que ela roda, acho que é um robô em Júpiter lá, que é a mesma coisa que tinha em auto lá da Natitas. A gente tinha natitas lá em auto equity, não lembro se tinha outra, cara. Tinha só tinha natitas eu acho lá. Eu não lembro se tinha algum outro, mas eu lembro dela que essa é uma outra automação que a gente tinha lá que era nessa aplicaçãozinha de Júpiter que eles fazem lá.

  
  

### **00:33:06**

  

**Guilherme Malinski:** E aí essa automação nada mais ela faz do que converter os documentos que estão nessa pasta minuta para PDF, porque em algum cenário vai ter um doc anexado lá, que é quando teve alguma alteração daquele documento. Já vai transformar em PDF e vai subir ali na plataforma do registradores, que é essa plataforma que hoje ela gera os links, controla a validade dos links ali também e a gestão de assinatura, se foi assinado, se foi recusado, se deu algum problema. E também faz a ordem paraa assinatura ali também. Podem

**Jessica Gonçalves:** Eh, só um ponto,

**Guilherme Malinski:** falar.

**Jessica Gonçalves:** a os o que ele faz aqui não é gerar em PDF. Todos os documentos são liberados em PDF. O problema é que os cartórios eles exigem PDFA, que é um outro formato. E aí aqui eles transformam em PDFA pro cartório aceitar,

**Ronaldo Dias:** Era o que eu ia

**Jessica Gonçalves:** tá?

**Ronaldo Dias:** falar.

**Guilherme Malinski:** Fala aí, Renato.

**Renato Filippelli:** Eu vou acabar fugindo um pouco do tema, mas eh queria desculpa não tá tão ativo nessa parte, mas para mim, meu, tem bastante coisa pra gente ver de home e não tá me cheirando muito bem uma oportunidade de a gente pegar esse essa parte de contract, talvez a gente precise dar uns passos atrás e entender o que que a gente estruturaria a nível de de plataforma para suportar isso mais nativamente mais para frente.

  
  

### **00:34:28**

  

**Renato Filippelli:** uma opinião minha que eu tô tendo agora. Não sei se de fato faz sentido ou

**Ronaldo Dias:** Eh, acho que Renato, acho que aqui a ideia, não sei o formato exata do que o Gui tá prevendo, né?

**Renato Filippelli:** não.

**Ronaldo Dias:** Eh, eu acho que é conhecer um pouco do do que é hoje, das regras, mas a gente vai ter que chegar com a nova arquitetura, não só em cont, mas para esteira como um todo. Então, eh, por exemplo, a gente tava falando láem, né, na etapa anterior ali de preenchimento do do banco do IQ.

**Renato Filippelli:** Так.

**Ronaldo Dias:** Eh, hoje a BU de home não tem como preencher isso, mas a gente já tá colocando no backoffice novo para alto, então não tô dizendo que a gente vai nascer

**Renato Filippelli:** É, mas precisa ter lap. É, acho que tem uns passos para trás ainda.

**Ronaldo Dias:** com

**Renato Filippelli:** A gente entender os dados lapora, o que que a gente precisa criar na Lap, né? Basicamente isso.

**Ronaldo Dias:** acho que esse pode ser um outro exercício também, tá? Acho que aqui a ideia é seguir o fluxo, mas eu acho que não dá, não dá,

**Renato Filippelli:** Вот.

**Ronaldo Dias:** não necessariamente dá pra gente fugir dessa conversa de eh quais dados a gente precisa no contrato, no contrato como ele é hoje, quais a gente já tem, quais a gente não tem,

  
  

### **00:35:33**

  

**Guilherme Malinski:** Puxa.

**Ronaldo Dias:** eh de onde puxa, se é alguma fonte externa, se é alguém que preenche. Eu acho que vai ter que ter um pouco desse exercício também, tá?

**Henrique Luiz Sousa:** Boa. Eh, só um ponto assim, a gente tá olhando um pouco desacoplado ainda da estrutura nova, né? Eh, um trabalho semelhante com o que a gente fez lá em Auto lá naquele no perfil ouro, né? Então, a auto passou por contracts antes de ter uma de de ter já uma estrutura desenhada. E e parte desse dessa análise que o Gui tá puxando é a gente tentar entender se a gente já consegue entregar valor para pra home sem que eles estejam na estrutura nova e que no que viabilize do nosso lado também já ir preparando contracts para receber home em um segundo momento pela esteira nova, né? Então tem tem vários exercícios assim em andamento,

**Ronaldo Dias:** Так.

**Henrique Luiz Sousa:** né? Pode ser que a gente entenda que não não dá para para passar nada por aqui agora, né? Ou a gente encontre oportunidades que já dê para dar o start do nosso lado e e preparar eh contracts para receber algum alguns fluxos de auto antes da da migração, né?

**Renato Filippelli:** É só um ponto, Henrique.

  
  

### **00:36:51**

  

**Ronaldo Dias:** Ja.

**Renato Filippelli:** Eh, o que a gente migrou de do legado da atual de alto tava em low application, por isso foi mais fácil, sabe? Não,

**Henrique Luiz Sousa:** Sim,

**Renato Filippelli:** não saiu nada por fora assim. Então eu acho que os caminhos,

**Henrique Luiz Sousa:** sim.

**Renato Filippelli:** de fato, a gente vai precisar levantar as a o os campos, né, para entender qual que é o domínio. Eu acho que tipo, a gente tá assim numa visão macro macro. a gente vai precisar dar um zoom em cada um desses sistemas e entender eles para ver o que que a gente como

**Henrique Luiz Sousa:** Mhm.

**Renato Filippelli:** plataforma, né, médio e longo prazo, a gente evolui. Eh, mas para mim tá eh,

**Henrique Luiz Sousa:** Угу.

**Renato Filippelli:** é assim, acho que tem bastante coisa pra gente entender antes de talvez já ir direcionar contrax, fazer alguma coisa, a não ser que seja um documento que a a própria plataforma de home gere pra gente hoje e a gente só colete o ID e passe paraa frente, sabe? Mas desculpa, eu meio que antecipei três, quatro conversas aqui que eu vou precisar sair agora, tá? Só, só queria deixar essa minha provocação que acho que a gente eu também posso ajudar nisso, mas a gente precisa entrar no detalhe da de cada ITAS aí, porque é muito

  
  

### **00:37:59**

  

**Guilherme Malinski:** Não, boa. Perfeito.

**Renato Filippelli:** ITAS.

**Guilherme Malinski:** É. E aí, ô, ô, Renato, talvez até diminua quando eu chegar ali na etapa da proposta que eu montei, tá? Que daí acho que vai ficar até um pouco mais fácil ali, que não vai entrar nem em registrador, isso aqui não vai diminuir um pouco, tá? Eu acho. Mas daí a gente, eu finalizando aqui, acho que vai ter que ter de qualquer forma para puxar os dados ali,

**Henrique Luiz Sousa:** Yeah.

**Guilherme Malinski:** ver da onde que a gente vai puxar. Mas boa. Eh, uma vez que eles convertem esses esses documentos para esse PDFA aqui, eles vão subir lá na plataforma automaticamente na qual vai gerar os links. Hoje para cada documento, então você tem cinco, quatro documentos para assinatura, vai ser um link para cada documento ser assinado separadamente. Não é um envelope para uma assinatura que já salva para todos os documentos. É um para cada. Você tem cinco lá, é cinco assinaturas diferentes, cinco links diferentes, tá? Eh, boa. Normalmente a gente notifica esse cliente ali por e-mail e por WhatsApp ali o envio daquele link também pro WhatsApp pro cliente assinar ou e-mail ali para que ele receba também cada link para assinatura, tá?

  
  

### **00:39:01**

  

**Guilherme Malinski:** Fala aí,

**Jessica Gonçalves:** Gui,

**Guilherme Malinski:** Jéssica.

**Jessica Gonçalves:** eu não sei se existe essa possibilidade no em context, mas uma dos motivos também que a gente precisa desse assinatura individual nos documentos é porque muitos documentos não vão pro cartório. Então, por exemplo, a gente manda pro cartório contratos e às vezes requerimentos,

**Guilherme Malinski:** Uma

**Jessica Gonçalves:** mas ficha, tabela, algumas outras coisas não vão e não podem ir pro cartório. Então eu não sei se, por exemplo, eu teria a possibilidade de assinar de uma vez, mas essas assinaturas a gente conseguir separar esses documentos depois, sabe? Eu acho que seria importante se a ideia for assinar uma um arquivo, um link

**Guilherme Malinski:** dúvida hoje É,

**Jessica Gonçalves:** só.

**Guilherme Malinski:** quando recebe as assinaturas dos documentos, vai ter a etapa de vincular o Gravam lá, que eu entendo desse nome aqui por alto, né, que é quando a gente vai fazer o protocolo, né,

**Jessica Gonçalves:** Uhum.

**Guilherme Malinski:** e lá no protocolo que eu vou subir os documentos que eu preciso enviar apenas pro cartório, né? Ah, então não, aqui não, aqui não, aqui tem como sim,

**Jessica Gonçalves:** Isso.

**Guilherme Malinski:** tá? Você subir só os que você precisa lá, tá? Eu acho que o envelope como um todo, ele tem assinatura para todos, só que todos os documentos eles podem ser enviados separadamente lá pro cartório, tá?

  
  

### **00:40:11**

  

**Guilherme Malinski:** Uma vez que foi assinado ali, a gente consegue separar. Na verdade,

**Jessica Gonçalves:** О.

**Guilherme Malinski:** menina, você falou um negócio aqui, vou ter que ver, cara. Eu tô lembrando de consignado. Consignado a gente assina dois documentos.

**Ronaldo Dias:** Eu

**Guilherme Malinski:** A gente assina o prestamista e o contrato de consignado. E eles são dois documentos diferentes assinados. Eu acho que dá sim, tá? Eu preciso só validar com o

**Ronaldo Dias:** acho que deve, eu acho que deve ter como sing,

**Guilherme Malinski:** time CCB mãe,

**Ronaldo Dias:** principalmente porque agora tem cartão CCP mãe,

**Guilherme Malinski:** né?

**Ronaldo Dias:** já são muito mais documentos para serem

**Guilherme Malinski:** E eles chegam separados lá no banquinho,

**Ronaldo Dias:** assinados,

**Guilherme Malinski:** né? Pelo que eu me lembro, é a mãe, a filhote, o contrato de cartão, se tem também. Eles chegam todos separados aqui por contrax.

**Ronaldo Dias:** né?

**Guilherme Malinski:** Então eu acho que dá sim.

**Jessica Gonçalves:** Boa. Eu tô

**Erika Miwa Takahama:** Mas o eh o certificado eh você sabe se ele é único ou

**Jessica Gonçalves:** desculpa

**Erika Miwa Takahama:** é por documento? Porque eu não sei se precisa enviar certificado também pro cartório, né?

  
  

### **00:41:02**

  

**Jessica Gonçalves:** é

**Ronaldo Dias:** O certificado, você assina o documento com o certificado,

**Jessica Gonçalves:** único.

**Ronaldo Dias:** né?

**Erika Miwa Takahama:** É

**Ronaldo Dias:** você tem uma emissão, ele assina com esse certificado.

**Erika Miwa Takahama:** que

**Ronaldo Dias:** Aí eu acho que ele deve ficar marcado no no documento quando você assina

**Jessica Gonçalves:** Isso,

**Ronaldo Dias:** digitalmente e fica em cada um,

**Erika Miwa Takahama:** Ah, tá,

**Jessica Gonçalves:** isso.

**Ronaldo Dias:** não no todo, eu imagino.

**Erika Miwa Takahama:** entendi. Ne.

**Jessica Gonçalves:** A gente, eu falo isso porque a gente teve dois erros nesse mês de mandarem os arquivos numa pasta no registradores e lá a gente não consegue separar. Então, para esses casos, a gente teve que entrar em contato com o cartório e falar:"Olha, você desconsidera esses aqui". Mas tem documentos que não podem ir pro cartório. Então, uma coisa é a gente pedir para eles considerar um que a é a voz, mas tem outro que não pode ir pro cartório. Aí por isso que é interessante poder separar.

**Guilherme Malinski:** Boa. Perfeito. É, uma vez que a gente notifica os clientes aqui para eles assinarem, eles têm que assinar nesse formato ECP Brasil A1 a3 aqui com o certificado digital dele aqui.

  
  

### **00:42:00**

  

**Guilherme Malinski:** Lá em home a gente já tem lá, eu vou chamar de dois parceiros, mas não sei se é parceiro, tá? Que é a Safe, Safe Web e a Valid. Se é Valid ou Valite, mas as duas lá a gente segue. A CXSIn também já aceita as duas certificadoras digitais aqui para assinar com elas, tá? Então não teria impacto para cá também. Pelo que eu validei, dado que todos assinaram aqui, participantes da operação, lá a gente tem um sistema de ordem para assinatura, porque a Ox também precisa assinar os documentos. Então, primeiro assina os clientes ali, né? Tipo a o solicitante, o participante da operação, quando finaliza ele, a gente dispara paraa assinatura do do rapaz lá da Ox, que eu acho que é o Luiz o nome dele, não lembro o nome dele, mas a gente dispara pro e-mail dele e definitivamente quando ele assina esse documento, a gente entende que o envelope ali de documentos eles já estão assinados. E aí acontece o processo de baixar os documentos assinados e assinar numa pastinha que chama contrato assinado. E aí aqui acontece um um sistema lá que a gente move esse lead lá no pipe e chama depois a etapa do registro em cartório gravame ali, que é vincular esse protocolo que é no qual a gente é o mesmo processo em alta.

  
  

### **00:43:13**

  

**Guilherme Malinski:** A gente tem lá o gravame na B3 do veículo. Aqui a gente vai fazer o gravame da casa no cartório. Então lá no cartório vai ter que atualizar a informação de passar aquela casa pro nome da Creditas lá quando a operação dele começar a ser válida aqui na operação. E aí aqui, enfim, fala aí, Luiz, para não seguir.

**Henrique Luiz Sousa:** OK, rapidão. Eh, só com relação a um cenário que o Ronaldo tinha comentado,

**Guilherme Malinski:** Fala aí.

**Henrique Luiz Sousa:** onde caso a pessoa não tivesse o certificado digital, eh, tinha uma das eh do mecanismo de assinatura que gerava para ele já,

**Guilherme Malinski:** Ah, boa.

**Henrique Luiz Sousa:** né, o certificado. Como que fica esse caso,

**Guilherme Malinski:** Hoje, boa,

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** hoje a gente tem já ali em home um processo que antes a gente pergunta ali pro cliente se ele já tem um certificado digital para poder assinar e caso ele não tenha, a gente já oferece ali os serviços de certificadores, que é os que a gente tem ali, que é a Safe Web e a Valid. Aí a gente acaba gerando ali um certificado digital para ele. Ele valida se tá tudo certinho ali, esse certificado chegou para ele e aí ele só depois consegue assinar com ele, tá?

  
  

### **00:44:15**

  

**Guilherme Malinski:** Então ficaria fora desse processo aqui. No momento que ele chegasse para assinar com certificado, ele já teria em tese ali um certificado digital para ele assinar,

**Ronaldo Dias:** O consultor organiza isso com o cliente,

**Henrique Luiz Sousa:** Ah,

**Guilherme Malinski:** tá bom?

**Ronaldo Dias:** tá? O cliente acaba ganhando um certificado nesse caso,

**Henrique Luiz Sousa:** boa.

**Ronaldo Dias:** mas é um certificado de validade de um ano, né? Pelo menos o meu foi. Não sei se tem, se alguém dá mais sorte ganha um maior aí.

**Henrique Luiz Sousa:** Acho que os certificados, eh, todos eles têm um ano,

**Guilherme Malinski:** Boa.

**Henrique Luiz Sousa:** né? Não sei.

**Ronaldo Dias:** Não tem modelo com mais tempo.

**Henrique Luiz Sousa:** Será que tem mais? Tem. Ah,

**Ronaldo Dias:** He.

**Henrique Luiz Sousa:** é. Sabia

**Guilherme Malinski:** Boa. Aí aqui que acontece o processo que a Jéssica comentou,

**Henrique Luiz Sousa:** não.

**Guilherme Malinski:** que é quando a gente vai abrir um protocolo para aquele cartório. atualizar a matrícula e passar pro nome da Creditas. E aí aqui eu não vou entrar no detalhe que tá acabando o tempo já, mas aqui é o processo manual, iria continuar acontecendo a mesma coisa.

  
  

### **00:45:09**

  

**Guilherme Malinski:** Tem alguns cenários que a gente já pode solicitar o desembolso adiantado pro cliente. É que é o,

**Ronaldo Dias:** Marcial pagamento em protocolo,

**Guilherme Malinski:** eu esqueci o nome, a tem um nome, eu acho que é isso aí mesmo, tá?

**Ronaldo Dias:** pessoal.

**Guilherme Malinski:** Tem esse que a gente pode pagar um pouco antes e tem um que a gente só pode pagar depois que definitivamente subiu o protocolo, ou seja, subiu o gravame daquele cliente lá. Aí eu não sei se é decisão de risco também envolvida. Eu imagino que sim, né, que a gente dá o dinheiro antes de vincular o Gravam, é porque já tem muita coisa certa daquele cenário realmente dá certo em vincular com a gente. Aqui tem um bagulho que eu achei engraçado, é uma concorrência para subir o gravame. Se aquele cliente tá com duas operações em andamento em duas financeiras, corre o risco às vezes de vincular de outra financeira e não da creditas. E aí acontece casos que a gente, enfim, pode até ter pago antes do vincular o nosso Gravam, vinculou de outra instituição. Então aqui tem uma uma coisa engraçada que acontece nesse esteiro aqui também.

**Jessica Gonçalves:** É o sobre a antecipação, ela tem decisões de risco, esses 75%.

  
  

### **00:46:10**

  

**Jessica Gonçalves:** O pagamento pós registro aí é o padrão mesmo que depois do goo todo mundo recebe ou o restante ou o desembolso final. Aí Gui, não sei, só para te explicar duas coisas, eu não sei se faz sentido que vocês terem essa diferenciação, tá? Gravame acaba sendo uma coisa mais de alto mesmo. Aqui a gente tem registro da CCI, é um outro nome,

**Guilherme Malinski:** Hum.

**Jessica Gonçalves:** não sei se muda alguma coisa. Eh, o registro fica em nome da Ox,

**Guilherme Malinski:** Ah,

**Jessica Gonçalves:** que é o nosso bancarizador.

**Guilherme Malinski:** boa, perfeito, perfeito, boa, perfeito. Acho que acho que só só a informação que você passou mesmo, que daí não é da Creditas e a Ox, mas acho que é o mesmo cenário ali também parando para pensar. Tranquilo, boa. Aí depois que acontece aqui certinho essas essas duas dois cenários de desembolso, vai ter o fluxo de liberação que daí é extremamente manual lá. Aí aqui a gente, eu entendo que não deveria ser de cont esse fluxo aqui, que é muito manual também. Hoje é aberto um ticket também no Gira para que depois lá o time de pagamentos vai pagar esse cliente. Então esse time de liberação vai finalizar esse processo aqui do cliente, né?

  
  

### **00:47:18**

  

**Guilherme Malinski:** validar se tá tudo certinho, se as assinaturas estão certas, vai acompanhar a elegibilidade da matrícula, se deu certo o protocolo, se ele pode solicitar um pagamento antes ou não, se vai ter que esperar o protocolo subir para ir sim, abrir um ticket lá. Então é bem manual aqui, tá? Enfim, que é bem bem manual. Mas aí, galera, só para chegar no processo que eu queria mostrar,

**Ronaldo Dias:** Ó, faltou um ponto aqui, Gui,

**Guilherme Malinski:** falei.

**Ronaldo Dias:** é onboarding servicing.

**Guilherme Malinski:** É que daí é o time de é liberação que sobe. Eu não lembro agora,

**Ronaldo Dias:** Não, não.

**Guilherme Malinski:** cara.

**Ronaldo Dias:** É, ele acaba sendo em paralelo com liberação, mas na prática a a Jessic, o time dela ali acaba sendo um pouco curva de rio, porque é ponto que às vezes dá dor de cabeça, tá? Acho que todas as bu sofrem um pouco de com isso. Por isso todo mundo fica feliz quando vai para contracts, porque contracts gerencia isso,

**Guilherme Malinski:** é o MDO que faz lá depois naquela etapa do fechamento,

**Ronaldo Dias:** né?

**Guilherme Malinski:** quando o fechamento conclui que a assinatura deu certo e o processo de liberação tá pronto, ele vai lá e vai fechar.

  
  

### **00:48:14**

  

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** Tanto que a gente pega um ID do contrato que é esse ID que eu vou subir lá para vincular em service, né? Lembrei agora,

**Ronaldo Dias:** Exato. Exato.

**Guilherme Malinski:** tá? Eu lembrei,

**Jessica Gonçalves:** Iso.

**Guilherme Malinski:** não anotei

**Ronaldo Dias:** Então são são três critérios, só para ficar radar, são três critérios, né? Então,

**Guilherme Malinski:** mesmo.

**Ronaldo Dias:** tem uma parte de inspeção, que são alguns campos que a gente não tinha preenchido em sistema antes, eh, o ID do contrato e o número da CCI e a data de assinatura. A data de assinatura, eu acho que tem uma automação que pega do Pipefi,

**Guilherme Malinski:** Tem

**Ronaldo Dias:** eles preenchem do PipeFi e e atualiza direto ali na aba de fechamento. Feito isso, o home core, que é o o backend,

**Guilherme Malinski:** também.

**Ronaldo Dias:** ele detecta que esses critérios foram atendidos e ele tenta se integrar com servicing. Se ele não consegue, geralmente porque algum dado tá com algum problema de cadastro, alguma coisa assim, aí ele estoura uns erros na tela lá e aí o pessoal já tem um alemolejo bom aqui de saber resolver boa parte deles. Os que eles não conseguem resolver, eles abrem ticket e aí oittec atua, tá?

  
  

### **00:49:13**

  

**Ronaldo Dias:** E aí tem uma restrição, tem que integrar em servicio que o contrato foi assinado. Não pode virar o mês, senão dá ruim,

**Guilherme Malinski:** Tá perfeito.

**Ronaldo Dias:** tá?

**Jessica Gonçalves:** Nessa linha, só para complementar, o o minutador acaba sendo bem importante,

**Guilherme Malinski:** P.

**Jessica Gonçalves:** tá? Porque o ID da minuta ele fica vinculado ao que a gente salvou no minutador.

**Guilherme Malinski:** Perfeito, Jéssica. Beleza. Tá, eu vou depois eu volto na anotação e eu coloco esse esse essa caixinha que faltou lá, mas eu lembro dele. Sim. Boa. Beleza. Aí aqui, galera, desenhei uma primeira proposta, tá? que a gente pode pensar para uma V1 de contracts aqui, ela serve tanto para top quanto para first low, tá? Pros dois cenários, elas vão servir iguais. Ali não tem muita mudança dos dois fluxos ali. Os dois têm os os mesmos as mesmas divisões ali de ou vai ser PDF ou vai ser um doc X por conta dos probleminhas que eu comentei antes. Mas passando aqui seria mais ou menos assim, tá? Eh, a gente vai ter depois que o analista recebe um parecer da minuta rascunho lá da Ox, ou seja, que ele pode seguir com essa operação que tá tudo certo, não vai ter nenhuma alteração para ele fazer, deveria ter,

  
  

### **00:50:32**

  

**Guilherme Malinski:** sei lá, um botão, alguma coisa que diferenciasse ele gerar uma nova minuta rascunho. Isso acontece, Jéssica, de gerar uma nova rascunho ou sempre a gente vai para uma final depois que pede alteração?

**Jessica Gonçalves:** Depois que eles autorizam, é sempre uma final.

**Guilherme Malinski:** Mas e se eles não autorizam? Pedem algum ajuste?

**Jessica Gonçalves:** Eles geralmente pedem o ajuste junto com o envio do da do da numeração. Então a gente faz o ajuste já gerando a final. Aí, nesses casos que passaram, a gente vai voltar para uma reunição,

**Guilherme Malinski:** Perfeito,

**Jessica Gonçalves:** então meio que vai reiniciar o processo.

**Guilherme Malinski:** perfeito. Bom, aqui tranquilo, tá? Eu acho que a gente só teria que ter lá um botão separado no em home para quando fosse pedir a geração dessa minuta final e quando fosse gerar essa minuta final, ela fosse ali no formato PDF, tá? E aí, passando aqui, só para vocês entenderem, os analistas precisariam anexar todos os documentos que seriam anexados nesse envelope para gerar as assinaturas dentro daquela pastinha de minuta, que seria a minuta final daquele cliente. Então, a ficha, a tabela de amortização e se tiver outro documento, anexava esse outro documento lá.

  
  

### **00:51:48**

  

**Guilherme Malinski:** Uma vez que esses documentos que vão complementar esse envelope estão anexados lá, no momento que solicitar que esse botão novo aí que eu comentei, esse botão mágico aí, ele vai gerar essa minuta final aqui por contracts já dentro do envelope junto com os outros documentos de home aqui, tá? Quando for no formato PDF e for solicitado a minuta final aqui por contracts, tá? Uma vez que é gerado esse envelope de documento em PDF, a gente já consegue disparar esses documentos aqui lá para pra Ox fazer a validação final. Nesse primeiro momento aí até uma dúvida, tá? Eu não sei se a gente ficaria com essa gestão aqui de acompanhar o status que a Ox deu daquela minuta final. E aí, outra dúvida, Jéssica, aqui existe algum cenário que a Ox não me dá uma devolutiva se tá tudo certo daquela minuta final e eu já mandei pro cliente assinar esses contratos aqui?

**Jessica Gonçalves:** A devolutiva que você fala é ali do

**Guilherme Malinski:** Isso daquela quando a gente,

**Jessica Gonçalves:** Contratitas.

**Guilherme Malinski:** na verdade, desculpa, vai ser por e-mail nesse caso aqui, né? E ela e se ela dá uma se ela demora,

**Jessica Gonçalves:** Isso.

**Henrique Luiz Sousa:** О.

**Guilherme Malinski:** dar uma devolutiva, acontece da gente já ter gerado um contrato,

  
  

### **00:53:01**

  

**Jessica Gonçalves:** A gente geralmente quando manda o e-mail para eles já liberou para assinar. Porque a ideia é que eles devolvam tudo lá no Contratitas o que tiver de erro.

**Guilherme Malinski:** tá?

**Jessica Gonçalves:** Então pode acontecer do cliente já ter acenado e aí eles respondem o e-mail falando:"Ah, ó, faltou vocês mexerem alguma coisa ou a gente esqueceu algo". Aí nesses casos, o que que a gente faz? Se o cliente ainda não assinou, a gente tira os links, corrige e sobe de novo. Mas aí tem o trabalho de conversar com a galera de C. Se o cliente já assinou e não for uma informação muito relevante, a gente altera por aditamento.

**Guilherme Malinski:** Tá, esse daí do aditamento, caso ele existisse, pessoal, ele seria como é hoje, tá? que é um novo documento com novas condições ali e aí o cliente assinaria lá pelo registrador mesmo, tá? Não passaria por contrax nesse momento também porque é um fluxo que é quase um refluxo ali, né? Uma correção de uma minuta final que foi gerada.

**Henrique Luiz Sousa:** Yeah.

**Guilherme Malinski:** M.

**Jessica Gonçalves:** Ele é ele é manual também, não tá dentro do sistema. Так.

  
  

### **00:54:03**

  

**Guilherme Malinski:** Isso. Quer

**Henrique Luiz Sousa:** quando você falou da Oxi, eh,

**Guilherme Malinski:** falar?

**Henrique Luiz Sousa:** ia só perguntar, eh, acho que faz sentido a gente cuidar da comunicação ali na parte que é relacionada à assinatura, né, mas também teria uns casos diferentes aí, né, que é quando ela faz essa solicitação aí de aditivo. e e tem alguma necessidade de alterar,

**Guilherme Malinski:** Isso pelo que a Jéssica comentou ali,

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** tipo, quando já tá para gerar a final ali, existem casos que acontecem de realmente ter uma alteração nessa final, mas é só quando é é muito específico ali algum algum erro operacional, alguma coisinha que aconteceu. Então não deve ter muito impacto. Se precisar de algum ajuste ali, acaba acontecendo o aditamento ali, que é o que a Jéssica comentou, né, que a gente vai lá e gera um novo documento e pede uma assinatura e aí segue o processo manual ali pelo registrador, que é onde eles emitem essa assinatura hoje, tá? Mas pensando no Pode

**Henrique Luiz Sousa:** Tá. É, não ia perguntar hoje.

**Guilherme Malinski:** falar

**Henrique Luiz Sousa:** Hoje esse processo da Ox já é automatizado, já tem uma aplicação que cuida disso, da comunicação com ela e tratar esse caso ou

  
  

### **00:55:11**

  

**Guilherme Malinski:** a do primeiro envio, sim, que é da Minuta Rascun.

**Henrique Luiz Sousa:** não?

**Guilherme Malinski:** Quando a gente envia Minuta Rascun pelo contratitas, a gente consegue receber o parecer da Oxi pelo contratitas. Mas quando a gente vai gerar a minuta final, que é com os ajustes, com o que precisar fazer,

**Henrique Luiz Sousa:** Угуm.

**Guilherme Malinski:** a gente tem que mandar por e-mail hoje, porque lá o contratitas ele tá, não sei se a PI não tá.

**Ronaldo Dias:** Ele não não foi feito para lidar com essas próximas interações. Então ele não treque implementar, ele não tem essa implementação.

**Guilherme Malinski:** Então aí, ô Henrique, o que eu tinha perguntado era se a gente precisaria cuidar dessa comunicação de escutar se alcoba ou

**Henrique Luiz Sousa:** Угу.

**Guilherme Malinski:** não, porque aqui a gente poderia ter um uma chave de elegibilidade. Pô, eu só vou disparar para assinaturas, uma vez que eu consegui mandar pra Ox esse conjunto de documentos e ela me aprovou. Se ela não me aprovou, a geração contraxada. Se ela aprovou, segue paraa frente. Só que eu não sei os retornos. Eu não faço ideia como é como é por e-mail a há um bom tempo.

  
  

### **00:56:14**

  

**Ronaldo Dias:** Eu

**Guilherme Malinski:** Eu imagino essa segunda minuta final. Não sei como que a gente poderia evoluir esse fluxo,

**Ronaldo Dias:** não lembro se tem um filtro de status,

**Guilherme Malinski:** tá?

**Ronaldo Dias:** tá? O que eles devolvem pra gente geralmente são observações, só que aí é texto aberto, então é um é uma trava boa. Teria que bater um papo com o Luiz, o Luiz da Luiz Borges da Ox, que é ele tá para passar doc atualizada pra gente. Acho que eu devo ter uma versão bem antiga, mas eu não sei se se ainda é válida dessa

**Jessica Gonçalves:** recente,

**Guilherme Malinski:** О.

**Ronaldo Dias:** doc.

**Jessica Gonçalves:** recentemente eles procuraram a gente porque eles gostariam de evoluir tudo pro contratias. Eles querem que a gente pare de usar o e-mail. E eles mandaram uma documentação atualizada.

**Ronaldo Dias:** Boa.

**Guilherme Malinski:** Me manda, por favor, Jéssica. Ajuda, sim. E aí aqui é uma uma das propostas que a gente poderia ou não escutar isso aqui para definir se vai gerar o contrato ou não, ou pra primeira versão, que é o que eu assumi, a gente gera esse contrato aqui com o envelope de documentos, o time manualmente manda lá paraa Ox via e-mail pedindo a validação deles, mas do nosso lado a gente já pediu as assinaturas pros clientes ali.

  
  

### **00:57:30**

  

**Guilherme Malinski:** E após os clientes assinarem, a gente vai lá e pede, ã, e pede pro Luiz da Ox e assinar depois que os clientes assinam, tá? Porque aí é definitivamente quando tá aprovado aqui esse contrato. Uma vez que os contratos foram assinados, a gente precisa anexar esses contratos assinados na pasta de contrato assinado do MDA para que eles consigam seguir a vida ali manual deles de solicitar o fazer a abertura do protocolo, depois lá em liberação validar as etapas deles também. e pagamento eu não faço ideia como que é que eu não não tive o papo que é muito lá paraa frente, mas é eles conseguem seguir a esteira deles aqui também e mantendo o que acontece hoje lá em home, tá? Eh, aqui também nessa aba de fechamento a gente precisaria preencher lá já existe essa automação, que é o que a Jéssica comentou. a gente teria que ver se a gente fazendo isso daqui por contracts, essa automação continuaria funcionando de preencher o ID da minuta final e a data de assinatura dos clientes. Uma vez que isso acontece, libera o fluxo de servicing, que daí continuaria por home, que daí, como o Henrique comentou um pouquinho antes, numa versão futura de orquestração, nem o pagamento deveria estar sendo solicitado diretamente pelo componente de contrato e sim pelo produto.

  
  

### **00:58:55**

  

**Guilherme Malinski:** E a mesma forma o onboarding service, né? Não deveria ser o componente de contracts que faz esse vínculo com servicing, mas sim o produto ali, uma vez que tá avançando na esteira, tá? Fala aí,

**Ronaldo Dias:** Boa.

**Henrique Luiz Sousa:** О.

**Ronaldo Dias:** O único ponto que eu ia comentar aqui é que nessa linha a gente teria,

**Guilherme Malinski:** Ronaldo.

**Ronaldo Dias:** pelo que eu entendi, tá? Eh, contracts entra no momento da minuta mais final ali, né? Na minuta mais definitiva. Eh, minha leitura, tá? Eh,

**Guilherme Malinski:** Isso.

**Ronaldo Dias:** nessa linha a gente ainda mantém um legado grande de home, de gestão de templates, de tudo isso. Eh, me parece, não sei se cabe, tá? Mas me parece mais interessante, pensando em futuro, a gente já ter a capacidade de contrax e gerar uma minuta rascunho ou algo equivalente a isso. A gente pode pensar na nomenclatura ali, porque é basicamente gerar um contrato que ainda não é um contrato final liberado para assinar. É um contrato que eu vou gerar um documento, um PDF dele e mandar depois pro bancarizador. Mas aí porque isso eu já consigo eliminar todo esse braço de geração de de contrato dentro de home,

**Guilherme Malinski:** Cara, eu botei isso aqui, mas eu não botei,

  
  

### **01:00:09**

  

**Ronaldo Dias:** sabe?

**Guilherme Malinski:** cara. Eu tenho certeza que eu tinha colocado pro meu cloud fazer, mas não tá aqui, que é eu, se eu não me engano,

**Erika Miwa Takahama:** É iss.

**Guilherme Malinski:** lá em Contrax, a gente divide as etapas lá em confecção do PDF e depois que a gente cria a etapa de assinatura. Então, daria para separar também, tá? Não, acho que tá aqui, cara. Sei se tá aqui, mas eu botei sim, tá?

**Ronaldo Dias:** Boa.

**Guilherme Malinski:** Eu lembro disso daí que eu coloquei em algum lugar que daí lá na etapa que ela vai solicitar para gerar a minuta rascunho, ela consegue gerar também aqui por conta puxando daquele primeiro templatezinho lá da minuta que eles têm como default, né, um template só. Se for em formato PDF não vai ter alteração ali, né? Aí ela vai lá e pode gerar também por cont esse PDF e esse PDF não vai ter assinatura ainda. Depois quando ela for solicitar a geração da minuta final, ele gera com o envelope. Mas mesmo assim teria que ter esse botãozinho separado, que daí seria o aglomeramento ali de documentos, né, para gerar um envelope para que uma assinatura sirva para cada documento ali, né?

  
  

### **01:01:09**

  

**Guilherme Malinski:** Tipo, cada um vai ter o seu a sua assinatura, né? Que é o que a Jéssica perguntou. Vou ter que validar isso aí. Eu não sei se é assim hoje, mas eu acho que é. e aí consiga seguir na esteira ali, tá? Fala aí, Érica.

**Erika Miwa Takahama:** Eh, é que tem aquele problema que o pessoal acaba fazendo o contrato em doc X, né, baixando em doc X para fazer alterações e depois tem que fazer de novo essas alterações no contrato final. Eh, e aí isso me parece algo que ou a gente teria que consertar para conseguir usar a a o draft, né, o rascunho, eh, ou a gente só conseguiria pegar a versão final, porque senão não adianta nada a gente criar em contract, depois ter que mudar e depois colocar de

**Guilherme Malinski:** a gente a gente conseguiria gerar o rascunho se fosse em formato PDF.

**Erika Miwa Takahama:** novo.

**Guilherme Malinski:** Aí daria, porque daí esse não tem

**Erika Miwa Takahama:** Ah, tá.

**Ronaldo Dias:** M.

**Erika Miwa Takahama:** Só quando for PDF.

**Henrique Luiz Sousa:** Mas aí eh o ponto é eh precisaria para passar por contracts a gente mapear

**Guilherme Malinski:** ajuste

  
  

### **01:02:05**

  

**Henrique Luiz Sousa:** todos os cenários que geram o Doc X e sistematizar isso, né?

**Guilherme Malinski:** e fazer virar um

**Henrique Luiz Sousa:** Então doc X deixa de existir e contracts recebe parâmetros

**Guilherme Malinski:** PDF.

**Henrique Luiz Sousa:** agora que direcionam para cada tipo de template ali, digamos assim. M.

**Guilherme Malinski:** Isso. O fluxo perfeito seria isso que o Exatamente que o Henrique falou. no momento que a gente consegue entender quais são essas informações que hoje geram a oportunidade de gerar um docis e a gente que é o que a Jéssica comentou, tem algumas coisas que só ajustando o template original e deixando ele como default, a gente já consegue aumentar o público elegível para gerar diretamente em PDF, sem precisar fazer um novo ajuste. E aí já aumenta bastante o share delitado. a gente fazendo um pequeno ajustiço em home mesmo ali, né? Se eu não me engano, já trarei um excelente ganho para aumentar o Sher em PDF. Aí o PDF daria para gerar o rascunho e também afinal depois pedindo a assinatura dessa rascunha, dessa minuta

**Erika Miwa Takahama:** Jéssica, não sei se você comentou,

**Guilherme Malinski:** final.

**Erika Miwa Takahama:** mas eh quais são os casos que mais acontecem para precisar baixar em doc X,

  
  

### **01:03:14**

  

**Guilherme Malinski:** Esse aqui,

**Jessica Gonçalves:** a parte de anu devedor são os maiores.

**Guilherme Malinski:** ó.

**Jessica Gonçalves:** Eh, interveniente que tem bastante também.

**Erika Miwa Takahama:** tá?

**Jessica Gonçalves:** Eh, data do contrato na CCI, eh, também tem, não são muitos não, esses são menos, mas tem outras situações, gente, assim, é, é infinitos, a gente teria um trabalho, tá? para a gente não tem esse mapeamento hoje. O time sabe de

**Erika Miwa Takahama:** Por quê? Eh, é porque para mim,

**Jessica Gonçalves:** cabeça

**Erika Miwa Takahama:** não sei se eu não tô entendendo direito, mas o o de, por exemplo, é uma coisa que não é um ajuste simples que a gente tem que fazer para fazer a o template certo, assim, sabe?

**Jessica Gonçalves:** os outros dois.

**Erika Miwa Takahama:** T

**Jessica Gonçalves:** É esse não é.

**Guilherme Malinski:** É o de Q, por exemplo, Erika, o que que a gente teria que fazer? A gente teria que ter algum campo que a gente puxasse as informações que hoje os analistas preenchem manualmente sobre o IK. Isso não tem sistemicamente, pelo que a Jéssica falou. E aí teria que ter esse desenvolvimento em home. Mas esse aqui, ó, esse aqui e esse aqui é uma coisa que se for default para todos os cartórios já

  
  

### **01:04:08**

  

**Henrique Luiz Sousa:** Всё.

**Guilherme Malinski:** traria um excelente ganho. Não teria que ter customizações de várias minutas, que é o que a Jéssica falou.

**Erika Miwa Takahama:** que aquele do botezinho, né, no campo lá.

**Ronaldo Dias:** Eh,

**Guilherme Malinski:** Isso que é um campinho que tem que botar a data lá,

**Ronaldo Dias:** e gente,

**Guilherme Malinski:** por exemplo, só da

**Ronaldo Dias:** Ah,

**Guilherme Malinski:** CCI.

**Ronaldo Dias:** muito provavelmente a gente vai atacar um perfil limitado de início, tá? Eh, e aí algumas coisas, como, por exemplo, ah, não tem onde imputar algum dado hoje, vai existir, porque a gente tem que modernizar estra de home. Eh, então, por exemplo, até foi o caso interveniente quitante ali do IKE que eu falei na estera nova, a gente já tá colocando agora um lugar para preencher isso aí. Então, uma vez que a gente pare de usar MDO e passe a usar o backoffice, talvez esse ponto a gente vai ter essa informação eh na LAP. Eh, e aí já tem de onde preencher e onde de onde puxar para isso aparecer certo no contrato e a gente não precisar eh preencher na mão, sabe? Então, acho que tem algumas coisas a gente vai cobrindo nesse cenário,

**Guilherme Malinski:** Exato.

  
  

### **01:05:13**

  

**Henrique Luiz Sousa:** Em home a gente tem perfis já definidos

**Ronaldo Dias:** tá?

**Guilherme Malinski:** Lá não tem lá não tem segmentador,

**Henrique Luiz Sousa:** também,

**Guilherme Malinski:** pelo que eu vi. O Henrique lá não

**Ronaldo Dias:** É.

**Henrique Luiz Sousa:** né?

**Ronaldo Dias:** Mas tem clientes com características que simplificam e a gente poderia colocar uma elegibilidade para isso,

**Henrique Luiz Sousa:** Mas Uhum.

**Ronaldo Dias:** sabe?

**Guilherme Malinski:** tem.

**Ronaldo Dias:** Ah, sei lá, ah,

**Henrique Luiz Sousa:** Boa.

**Ronaldo Dias:** vamos começar com um cliente que é um único participante, eh, que não tem que,

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** que não é top ou que é top, não sei qual que top é que o PDF é um conjunto de coisas,

**Henrique Luiz Sousa:** É que é PDF.

**Ronaldo Dias:** né?

**Henrique Luiz Sousa:** Sim, sim.

**Ronaldo Dias:** Mas,

**Henrique Luiz Sousa:** Tô tô brincando.

**Ronaldo Dias:** eh,

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** É, por exemplo,

**Ronaldo Dias:** tem perfis que são mais simples de lidar.

**Guilherme Malinski:** o cara quer é o o a flag do PDF, eu usei ela como uma flag de elegibilidade, porque, cara, ele não tem como ser um PDF Tem. Ele não tem como ser um anu devedor se não é um PDF, sabe?

  
  

### **01:06:03**

  

**Guilherme Malinski:** Isso já tá bem bem na bem sincero ali no no fluxo dos analistas. Se é PDF, não tem nenhuma alteração. Tudo que já tem no minutador vai compor aquela minuta de contrato e não vai ter ajuste. É um é um excelente exemplo. Mas o Ronaldo comentou dos assinantes, né? Esse dos assinantes ali, eu acho que é um fluxo legal para pensar numa primeira versão, ter uma pessoa só participante,

**Henrique Luiz Sousa:** Угуm.

**Guilherme Malinski:** duas, três, aí a gente vai aumentando esse fluxo. Mas é o que o Ronaldo comentou daí aí até para falar pra Jéssica, a gente faria uma primeira versão mais simples, não é tão simples, eu acho que é legal, né? já vai ter um fluxo passando em PDF ali, já é muito top, mas a gente traria esse perfil passando por Contracts aqui, fazendo toda essa etapa aqui de contrato e já facilitando um pouco o mapeamento para quando chegar a nova arquitetura, a gente já tá bem encaminhado com esse fluxo de contrato,

**Ronaldo Dias:** Eh,

**Guilherme Malinski:** tá?

**Ronaldo Dias:** o único ponto,

**Jessica Gonçalves:** Não.

**Ronaldo Dias:** galera, já para talvez estar no radar, eh, a gente vai precisar ter home em algum nível, rodando em Q4, percentual de 5% ali,

  
  

### **01:07:03**

  

**Henrique Luiz Sousa:** Угу.

**Ronaldo Dias:** que é o que a gente tem de objetivo. Então, dependendo, vale nivelar o tanto de esforço que a gente tem para se acoplar na esteira antiga, nessa estratégia, como foi feito para alto, e talvez já considerar um cenário de que, ó, eu não lido com a esteira antiga, eu lido só com a esteira nova, por exemplo, porque talvez simplifique o esforço, porque se a gente chegar no final de Q4,

**Jessica Gonçalves:** Você

**Ronaldo Dias:** só suportando a esteira antiga, a gente não vai conseguir ter o 5% passando na nova.

**Jessica Gonçalves:** fala nova arquitetura

**Ronaldo Dias:** É, eu vou ter que ter inteiro.

**Jessica Gonçalves:** inteira.

**Ronaldo Dias:** Eu vou ter que ter um perfil muito simples. Eu não sei como resolver ainda, mas meu chefe me lançou esse desafio.

**Guilherme Malinski:** Não,

**Jessica Gonçalves:** Ronaldo,

**Guilherme Malinski:** perfeita.

**Henrique Luiz Sousa:** Ne.

**Ronaldo Dias:** Eu ainda não sei como vai ser feito.

**Jessica Gonçalves:** Ronaldo,

**Guilherme Malinski:** Mas,

**Henrique Luiz Sousa:** M.

**Jessica Gonçalves:** a gente é velho de R.

**Ronaldo Dias:** Eu sei. Eu falei para ele que eu acho que não dá também, mas não convenci ele ainda não. Então vou ter que dar meus pulos aqui.

**Guilherme Malinski:** mano, perfeito. Eu acho, Ronaldo, que daí dá para seguir a mesma estratégia que a gente foi fez com auto, tá?

  
  

### **01:08:08**

  

**Guilherme Malinski:** a gente fazer para primeiro primeira solicitação de crédito, esse fluxo de home, pegar o formato mais simples que a gente tiver para passar por contracts para já até começar a mapear as necessidades de informação, tudo que precisar ter em contrato, já também ter um tentar prever um ganho ali, principalmente pensando em minuta, como que a gente conseguiria compor esses outros perfis que são pequenos ajustes dentro da minuta que já aumentam um ganho ali. Isso daí vai servir pra nova arquitetura. E eu entendo que se a gente faz pra antiga, pra nova não vai mudar muito. A gente só vai ter que receber as informações.

**Ronaldo Dias:** integração

**Guilherme Malinski:** Isso a gente encontra que só precisa receber as informações para fazer a confecção do contrato e fazer

**Ronaldo Dias:** Ne.

**Guilherme Malinski:** a gestão das assinaturas. Se o fluxo mantiver o mesmo, para desembolso, sendo orquestração pedindo desembolso e o onboarding service ser feito pelo produto

**Henrique Luiz Sousa:** Угуm.

**Guilherme Malinski:** também não deve impactar essa primeira versão, tá?

**Ronaldo Dias:** Tá.

**Guilherme Malinski:** Que é o que a gente propôs aqui sem ser passando por Contracts.

**Ronaldo Dias:** É que acho que não vamos ter apoio de, acho que a B1 talvez não tenha capacity para puxar agora e o orchestration não puxaria agora as mexidas na

  
  

### **01:09:16**

  

**Guilherme Malinski:** Exato.

**Ronaldo Dias:** BU,

**Guilherme Malinski:** Certo.

**Ronaldo Dias:** tá? Então,

**Guilherme Malinski:** Exato.

**Ronaldo Dias:** esse é um ponto pra gente botar na balança. Eh,

**Guilherme Malinski:** É.

**Ronaldo Dias:** minha visão aqui, talvez o que seja um caminho, tá? Eu acho que talvez pode ser até um direcionador pra gente pensar no quem a gente deve olhar primeiro. Eu acredito que o perfil que mais pula coisas na esteira e que talvez possa ser um candidato é o Topap. Só que Topap tem outros embrolhos,

**Guilherme Malinski:** Ele certo.

**Ronaldo Dias:** porque eu pulo um monte de coisa do começo esteira. do PAP recente, ele basicamente ele tem a escolha da criação do lead, escolha da oferta, uma análise de crédito que ele já meio pré-aprovado ali, reaproveita tudo que já foi da operação anterior e ele já praticamente pula pro pro momento do contrato aqui. Mas é um tem uns embrolhos todos aqui do top que sempre tem em rosco, né? E aí o que eu imaginei é resolve o contrato, assina e eu jogo no pipe lá e de lá segue a vida como era antes, né? Não vamos levar o asfalto ainda para onde não tem.

**Guilherme Malinski:** Certo.

**Ronaldo Dias:** Um outro possível candidato é um return recente, mas aí talvez mais avançado de esteira, mas aí o N é muito pequeno, eu não sei se seria o suficiente,

  
  

### **01:10:23**

  

**Jessica Gonçalves:** M.

**Guilherme Malinski:** É o o top ele é idêntico ao primeira contratação de crédito depois

**Ronaldo Dias:** tá?

**Guilherme Malinski:** que cai emissão, tá?

**Ronaldo Dias:** Ah,

**Guilherme Malinski:** Eh, ele é ele só muda,

**Ronaldo Dias:** legal.

**Guilherme Malinski:** se eu não me engano, na etapa do IK ali, porque o IKE é nosso. Daí, tipo,

**Ronaldo Dias:** É que é interno,

**Guilherme Malinski:** aí já isso aí o IK já é nosso,

**Ronaldo Dias:** né?

**Guilherme Malinski:** né? Mas é a mesma esteira, a mesma etapa de validar também as informações dele ali, preencher no minutador. E aí já tem até um processo que a galera já faz para ficar um pouco mais rápido ali de comparar o antigo com o novo. E é bem bem igual assim, sabe? A a nossa etapa de contrato seria a mesma. Teria OP OPC lá fazendo a mesma criação de assinatura, liberação atuando igual. Os dois são bem iguais, então a gente pode até ter um ganho paraas duas, tá? Eu eu olharia só pra primeira contratação para até acompanhar os leads com mais calma. Não tem mesmo capace, tá? Eu falei com a Olívia, ela falou que o STF lá poderia nos apoiar em validação de PR, tirar dúvida no que precisasse, apoiar em alguma coisa muito pequena, mas desenvolvimento lá ela não conseguiria porque um dev tava de férias esse mês todo.

  
  

### **01:11:25**

  

**Guilherme Malinski:** Inclusive ele já deve tá até já na praia ela tomando sol.

**Ronaldo Dias:** É, o time é o time é enxuto,

**Guilherme Malinski:** Mas

**Ronaldo Dias:** tem gente saindo de licença paternidade, tá lá tá um cenário mais complexo, então se for vai ser com

**Guilherme Malinski:** sim, usando que já tem disponível,

**Henrique Luiz Sousa:** nós mesmos.

**Guilherme Malinski:** né?

**Ronaldo Dias:** é,

**Guilherme Malinski:** Sim.

**Ronaldo Dias:** tá?

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** Aí,

**Henrique Luiz Sousa:** eu acho que é um caminho

**Ronaldo Dias:** E o time tem pouco conhecimento dessa parte,

**Guilherme Malinski:** aí, aí.

**Ronaldo Dias:** tá? Essa parte mais final da esteira não sobrou ninguém com conhecimento quase dentro da empresa. Quase ninguém é ninguém, né?

**Guilherme Malinski:** E aí eu queria até pedir uma ajuda aí.

**Ronaldo Dias:** Tá, no máximo talvez eu um pouco

**Guilherme Malinski:** Henrique, não sei se ia falar sobre isso também,

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** mas aqui,

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** cara, eu Não sei como e nem de forma a gente faria esses mapeamentos de onde eu consigo puxar a informação que a gente vai precisar pro contrato. O que que eu eu não faço ideia dos próximos passos agora?

**Henrique Luiz Sousa:** né? Então, eh, só um comentário ainda,

  
  

### **01:12:13**

  

**Guilherme Malinski:** M.

**Henrique Luiz Sousa:** voltando a um pouco a à escolha de perfil e de estratégia, né? Talvez compense a gente começar a preparar contracts, mas já para eh mapeando o contrato, o tipo de template, quais são as variáveis, né, que entram em contrato e já deixar contracts preparado para esteira nova, porque eu me parece ser bem grande assim pelo pela pelo que você trouxe de conteúdo, não é algo rápido de se fazer e que a gente vai conseguir e até o fim de Q3 adaptar a esteira e já já ter uma entrega, né, de algo viável ali, de um MVPzinho, vamos dizer assim. Então, eh, talvez possa ser uma melhor estratégia a gente,

**Guilherme Malinski:** О.

**Henrique Luiz Sousa:** eh, focar agora no, nas versões de contrato que eles que é gerado em auto. E aí a gente vai ter que mapear ali, focar um pouco mais no nos tipos de de inclusão ali que você já tinha mapeado,

**Guilherme Malinski:** Yes.

**Henrique Luiz Sousa:** né, IQ, entre outras coisas. eh e pensar numa na forma de já de ter esse template e essa parametrização. Então, a gente do contrato de algo eh versão pronta ali para as informações que precisa para compor e só analisaria a possibilidade de de já passar alguma coisa no fluxo antigo depois que a gente tivesse garantido pelo menos o o conhecimento, né, do contrato e da dos seus parâmetros.

  
  

### **01:13:52**

  

**Guilherme Malinski:** Perfeito. Eu enxergo até duas etapas que a gente precisaria fazer aqui, que uma é dividir o processo de confecção do contrato e processo de assinatura para abraçar aqui a minuta rascunho, se isso não existia ainda. E vai ter a contratação do serviço paraa assinatura com certificado digital da ClickSign. Eu acho que a gente não tem isso ainda dentro do

**Henrique Luiz Sousa:** É, então a assinatura com certificado digital hoje é feita por qual

**Guilherme Malinski:** contrato.

**Henrique Luiz Sousa:** certificadora?

**Guilherme Malinski:** Chama registradores. O negócio lá que eles usam.

**Henrique Luiz Sousa:** E não seria um caminho melhor a gente integrar com eles e ter essa opção também

**Guilherme Malinski:** NR.

**Ronaldo Dias:** Eh,

**Guilherme Malinski:** Cara,

**Henrique Luiz Sousa:** para Hã.

**Guilherme Malinski:** eu não

**Ronaldo Dias:** eu não sei se eles têm integração, tá? E eu não sei se eles têm integração e eles não são tecn e é um é

**Guilherme Malinski:** sei.

**Henrique Luiz Sousa:** Ah,

**Ronaldo Dias:** uma instituição de cartório. Então, assim, eles trabalham com SOAP, para você ter ideia.

**Henrique Luiz Sousa:** vamos para click sign, vamos contratar o serviço,

**Guilherme Malinski:** Não. E a plataforma cai bastante, cara. Pelo que eu vi,

  
  

### **01:14:47**

  

**Henrique Luiz Sousa:** tá?

**Guilherme Malinski:** eu tava lá em agenda com a moça e caía toda hora assim, ela dava um reload e caía. Era bem ruim assim,

**Henrique Luiz Sousa:** Entendi.

**Guilherme Malinski:** geral.

**Henrique Luiz Sousa:** Tá. a utilização da click Sign, então já traria benefícios por por si só,

**Guilherme Malinski:** Isso.

**Ronaldo Dias:** É, mas acho que tem um lado que o que era tão que o Filippelli tava falando,

**Henrique Luiz Sousa:** tá?

**Ronaldo Dias:** que eu acho que pode ser um caminho também, tá? Eh, a gente pode analisar os dados que a gente tem no contrato de home e ver se a gente tem uma correspondência na LAP, tá? Eu posso passar depois o arquivo do template.

**Henrique Luiz Sousa:** Угуm.

**Ronaldo Dias:** É um arquivo só, que nem a, acho que a Jui comentou, é um doc só, só que ela é cheia de variáveis, né, e e lógica lá dentro implementado. E tem replicado no ambiente analítico, nessa query aqui, é um exemplo, eh você consegue ver todas as variáveis que a gente mandou pro webmerge, que é a ferramenta que hoje gera o contrato. Então, dá para ter uma ideia também do do que a gente manda de informação pro contrato e talvez pode facilitar a gente analisar o que a gente precisaria adicionar de low application, mapear dentro de controx, esse tipo de coisa também para poder suportar um contrato de home.

  
  

### **01:15:53**

  

**Guilherme Malinski:** Pô, top isso aí, hein, que você mandou. Isso é legal, tá? Então beleza, mano. É, eu acho que o acho que a solução do Henrique é legal, porque o que a gente já prepara para cá já vai servir lá para home arquitetura. A depender do esforço que a gente termina, precisa ajustar do nosso lado, identificando o que a gente vai precisar fazer. Se sobrar um tempinho e a gente entender que dá para encaixar numa esteira legada de home, até para testar o fluxo, acompanhar, a gente fica mais viável pensar depois nessa estrutura que eu montei, que eu acho que é a mais simples que a gente teria, e já com o fluxo pronto de home em teoria, né, que a gente já vai ter mapeado as variáveis que vai receber, já vai ter mapeado o novo template já com ajuste, contratado o serviço de assinatura com certificado. E aí a gente poderia até fazer um teste, né, na esteira antiga ao implementar esse fluxo para ver se vai passar certinho esse esse processo, porque até a gente conseguir ajustar o orquestrador, ajustar toda a esteira de home para até chegar em contrato, eu entendo que vai ter um um trampinho para para nós aí, né? Então a gente pode até conseguir já antecipar os testes de contracts em home tentando implementar

  
  

### **01:16:58**

  

**Ronaldo Dias:** Vai.

**Guilherme Malinski:** ele numa esteira legada de home, né, na esteira mais simples depois. Mas é vai ter esse dificultador que é o que você falou, né? as informações ali hoje a gente teria que ver se elas já estão na lapis, se tem láp em home.

**Ronaldo Dias:** Eh,

**Guilherme Malinski:** Não faço nem

**Ronaldo Dias:** home tem láp, tá?

**Guilherme Malinski:** ideia.

**Ronaldo Dias:** Só que é uma lapra, ela não tem tudo preenchido lá, ela é bem básica,

**Guilherme Malinski:** Então,

**Ronaldo Dias:** as condições bem básicas.

**Guilherme Malinski:** se a gente provavelmente precisasse das informações, alguém teria que mandar as informações para lá.

**Ronaldo Dias:** teria que enriquecer, teria que tirar o informações que hoje tão,

**Henrique Luiz Sousa:** Ah.

**Ronaldo Dias:** por exemplo, o minutador, ele consulta do analisador para pegar os dados das condições. Eh, na estrutura nova, a gente teria que consultar da LAP, pegar o Price ID e a partir dele eh chegar nesse mesmo nessa mesma foto de de informação, sabe? Eh, então ela ela tem lap, tem person, tem asset. O asset até que tá legal, tá? agora Person. e a Láp eu acho que estão mais

**Henrique Luiz Sousa:** Tá.

**Ronaldo Dias:** magros.

**Henrique Luiz Sousa:** E pensando na esteira nova, Ronaldo, tipo, o minutador, ele deixaria de existir, ele seria um novo serviço,

  
  

### **01:18:04**

  

**Ronaldo Dias:** Deixa não.

**Henrique Luiz Sousa:** deixaria de existir,

**Ronaldo Dias:** Eh,

**Guilherme Malinski:** Eu entendo que o minutador ele seria um backofice aí,

**Ronaldo Dias:** não, como é como eu não sei se vai,

**Guilherme Malinski:** né, Ronaldo? Eu

**Henrique Luiz Sousa:** né?

**Ronaldo Dias:** provavelmente a gente precisa de algo equivalente a ele que não existe hoje,

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** acho que é algo que a gente precisa pensar melhor,

**Henrique Luiz Sousa:** Tá,

**Ronaldo Dias:** mas ele em si como sistema é eh jogar fora.

**Henrique Luiz Sousa:** entendi.

**Ronaldo Dias:** É,

**Henrique Luiz Sousa:** Entra, entra, por exemplo,

**Ronaldo Dias:** é,

**Henrique Luiz Sousa:** um backoffice ali, alguma coisa assim para ir complementando as informações,

**Ronaldo Dias:** é.

**Henrique Luiz Sousa:** alguma outra ferramenta. Entendi. Ele já sairia

**Ronaldo Dias:** É um, gente, ele é uma aplicação feita em Electron JS.

**Henrique Luiz Sousa:** do

**Ronaldo Dias:** Ele é desktop, eh, uma versão alfa do Electron JS. Então,

**Henrique Luiz Sousa:** meu Deus.

**Ronaldo Dias:** cheio de vulnerabilidade, cheio de tudo que você código terrível, sem teste.

**Henrique Luiz Sousa:** Угуm.

**Ronaldo Dias:** Eh, terrível, terrível. coisa de producting do passado. Eh, nem a galera que fez sabe consegue mexer mais esse negócio.

  
  

### **01:18:57**

  

**Ronaldo Dias:** É sério, literalmente quando a gente pedia ajuda pra galera, eles não sabiam mais como resolvia. Quando fizeram era galera e Deus que sabia.

**Henrique Luiz Sousa:** É

**Ronaldo Dias:** Agora é só Deus. Tá.

**Henrique Luiz Sousa:** triste.

**Ronaldo Dias:** Esse e o analisador também é bem ruim o código. O analisador a galera sabe mexer um pouco mais, tá? O minutador é quem mexia não tá mais

**Henrique Luiz Sousa:** Boa.

**Ronaldo Dias:** acredita.

**Guilherme Malinski:** Top, Henrique. Eh, eu eu te chamo amanhã depois para você me dar uma uma forcinha de como que a gente consegue organizar os

**Henrique Luiz Sousa:** Beleza.

**Guilherme Malinski:** próximos passos para ver o que que o time já consegue puxar desse home.

**Henrique Luiz Sousa:** Uhum. Cara,

**Guilherme Malinski:** que tá aí,

**Henrique Luiz Sousa:** eu acho que ainda tá na nossa mão aqui,

**Guilherme Malinski:** hein?

**Ronaldo Dias:** Eu

**Henrique Luiz Sousa:** a gente ainda consegue aprofundar um pouco mais, tá? É, esse partindo do template que o Ronaldo falou que vai compartilhar, não sei se você já tem, né,

**Guilherme Malinski:** Não tenho.

**Henrique Luiz Sousa:** mas o o template, mas essa query já pode fornecer mais alguns insumos aí pra gente comparar com até com com a LAP ali com que já

  
  

### **01:19:57**

  

**Ronaldo Dias:** vou dar uma ajuda pro pessoal.

**Henrique Luiz Sousa:** tem.

**Ronaldo Dias:** pessoal de home amanhã à tarde do web merge. Não sei em qual documento eles estão querendo mexer, eles só não saem ideia de como que mexem. Eh,

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** se vocês acharem válido, eu posso incluir a galera ali ou alguém do time para seu contato com a ferramenta, tá? Não que a gente vá usar, mas pelo menos para saber como é que tá lá, como é que consulta, testa,

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** se vocês quiserem acharem válido,

**Henrique Luiz Sousa:** Ah, se puder me incluir,

**Ronaldo Dias:** só dar um toque.

**Henrique Luiz Sousa:** eu gostaria de dar uma olhada como que funciona aí.

**Ronaldo Dias:** A ferramenta é ruim, tá? não é boa não.

**Henrique Luiz Sousa:** Uhum. Eu tô mais interessado no processo

**Guilherme Malinski:** Ja.

**Ronaldo Dias:** A única eh a única coisa legal da ferramenta é que ela dá autonomia. Então, por exemplo, hoje algum ajuste de contrato mais simples a própria Jéssica faz e a gente só sobe o arquivo no merge, né? Então é bem simples de modificar algumas coisas.

**Henrique Luiz Sousa:** Угуm.

**Ronaldo Dias:** eh, na plataforma nova, aí já depende de tem que tá em HTML o conteúdo, tem que fazer uma chamada de API, então não tem uma interface ali para você poder modificar, né?

  
  

### **01:20:56**

  

**Henrique Luiz Sousa:** Uh.

**Ronaldo Dias:** Então,

**Henrique Luiz Sousa:** Boa.

**Ronaldo Dias:** uma troca que a gente teria. Então, beleza, te coloco de opcional lá.

**Guilherme Malinski:** Põe eu também,

**Ronaldo Dias:** Então,

**Guilherme Malinski:** por favor. Eh, aí eu só não sei como que eu rodo essa quer aí, cara. Onde que eu rodo isso

**Ronaldo Dias:** eh, no snowplaw red antigo,

**Guilherme Malinski:** daí?

**Henrique Luiz Sousa:** lá no Resth,

**Ronaldo Dias:** snowpow headshift.

**Henrique Luiz Sousa:** né?

**Ronaldo Dias:** Posso te passar o link da query aqui?

**Henrique Luiz Sousa:** É,

**Ronaldo Dias:** Pera aí.

**Guilherme Malinski:** Tá.

**Henrique Luiz Sousa:** tem diferença do rid do novo.

**Ronaldo Dias:** Eh,

**Henrique Luiz Sousa:** Achei que era pra mesma base.

**Ronaldo Dias:** mudam os esquemas, né?

**Henrique Luiz Sousa:** Ah, é os esquemas. Ah,

**Ronaldo Dias:** Mudam os esquemas. Os esquemas.

**Henrique Luiz Sousa:** tá.

**Ronaldo Dias:** E esse daqui eh, eu sei que ele tem no Snowpla Headshift, no Reddash antigo.

**Henrique Luiz Sousa:** Uhum.

**Ronaldo Dias:** No Rash novo eu não tenho acesso. Eu não sei se existe um global, né? Um Redesh, um esquema global. Eu tenho o de alto e o de home. Aí eu não sei em qual que vai tá exatamente, provavelmente no de home. Talvez se você tiver só acesso ao de alto não vai ter.

**Henrique Luiz Sousa:** Hum.

**Ronaldo Dias:** Tá melhor ir pelo

**Henrique Luiz Sousa:** p\*\*\*\*.

**Guilherme Malinski:** Boa. Notei aqui também. Beleza. Bom, galera,

**Ronaldo Dias:** antigo.

**Guilherme Malinski:** acho que é só isso, então, só isso tudo. Obrigado pela presença de todos. Desculpa demora aí na agenda, mas eu vou seguir aqui dentro de casa para ver como que a gente mapeia as próximos passos. E aí eu vou atualizando você, Jessica, também de como que a gente vai fazendo ali, de te pedir uma ajuda, qualquer coisa. E muito obrigado aí, galera. Acho que é isso aí. Belê.

**Jessica Gonçalves:** Obrigada,

**Henrique Luiz Sousa:** Valeu,

**Jessica Gonçalves:** gente.

**Ronaldo Dias:** Valeu, pessoal.

**Guilherme Malinski:** Valeu,

**Erika Miwa Takahama:** Pessoal,

**Guilherme Malinski:** galera.

**Henrique Luiz Sousa:** Jo.

**Guilherme Malinski:** Até mais.

**Erika Miwa Takahama:** tchau.

  
  

### **A transcrição foi encerrada após 01:22:32**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr