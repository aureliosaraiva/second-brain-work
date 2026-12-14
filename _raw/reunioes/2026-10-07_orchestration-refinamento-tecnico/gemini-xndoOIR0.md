# **ð Observações**  

 out. 7, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Ronaldo Dias~~](mailto:ronaldo.dias@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com) [~~Thiago Kido~~](mailto:thiago.kido@creditas.com) [~~Kauan Takeda~~](mailto:kauan.takeda@creditas.com.br) [~~Naionara Ramos De Maceda~~](mailto:naionara.maceda@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjEwMDdUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Gravação](https://drive.google.com/file/d/1EdVC-z92a61QMdphjJM0RxMhcJ_Ri506/view?usp=drive_web) 

  
  

### **Resumo**

Implementação de stubs no Arimock e integração com a LAP para análise de crédito.  
  
**Configuração de Stubs e Redis**  
Stubs no Arimock utilizam Redis para mocks customizados. Esteira nova exige post prévio com CPF para gerar person ID.  
  
**Fluxo de Análise e LAP**  
Decisão de manter o proposal plan consumindo limitadores salvos na LAP. Mesa de crédito ajustará limitadores principais na Greyzone.  
  
**Alinhamento de Tela e Discovery**  
Definição de usar a tela antiga de MDO como referência visual. Vinicius e Marcelo atuarão no discovery para validar tarefas.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção de Redis para overrides no Airmock** Adoção do Redis dentro do Airmock para permitir a configuração de stubs customizados antes da criação do lead, preservando o comportamento padrão por meio do Handlebars.
  - **Bypass do proposal plan na análise manual** Remoção da etapa de proposal plan nos fluxos de Greyzone, delegando à etapa de análise de crédito manual a responsabilidade de selecionar o preço e persistir os limitadores.
  - **Adoção de nova atividade de esteira para análise de crédito** Ficou estabelecida a criação de uma nova atividade de esteira chamada análise de crédito e do backoffice para apoiar os processos da mesa.
  - **Paralelização de duas demandas de produto** O time adotará a estratégia de paralelizar duas demandas de produto simultaneamente, especificamente garantidor e análise manual de crédito.

  
  

### **Próximas etapas**

  - \[Marcelo Rodrigues (Marcelinho)\] Investigar outputs da zona cinzenta: Investigar se o endpoint da política retorna os dados de output, incluindo os limitadores, mesmo em cenários de zona cinzenta.
  - \[Marcelo Rodrigues (Marcelinho)\] Alinhar status aprovado: Alinhar com a equipe de motores sobre a regra do status aprovado para garantir a integridade da análise.
  - \[Gustavo Bertolino\] Revisitar editor de mocks: Revisitar e bloquear tempo na agenda para a implementação do editor de mocks dentro do backoffice.
  - \[Marcelo Rodrigues (Marcelinho), Gustavo Bertolino\] Corrigir gravação de lead: Investigar a falha na gravação do lead completed no editor de mocks para evitar impactos na esteira atual.
  - \[Renan Santos\] Estudar integração de dívidas: Realizar um estudo sobre a viabilidade de passar a lista de dívidas para a equipe de motores conforme as necessidades de integração.
  - \[The group\] Definir fluxo de proposta: Definir se a etapa de proposta deve ser mantida ou pulada nos fluxos de análise manual após o ajuste dos limitadores.
  - \[O grupo\] Implementar campos na LAP: Criar campos de limitadores na base de dados LAP. Sincronizar o preenchimento desses campos com o fluxo de análise de crédito.
  - \[Marcelo Rodrigues (Marcelinho)\] Consultar Erika sobre UI: Alinhar com Erika os detalhes técnicos e funcionais da interface para a tela de análise de crédito manual. Validar os requisitos de exibição e interação necessários.
  - \[O grupo\] Realizar spike de endpoint: Validar qual endpoint deve ser utilizado para recuperar os valores máximos solicitáveis pela calculadora. Confirmar se o modelo atual atende aos requisitos de crédito.
  - \[Marcelo Rodrigues (Marcelinho)\] Revisar documentação: Analisar a documentação da análise de crédito para identificar e remover tarefas que não fazem mais sentido.
  - \[Vinicius Rodrigues\] Validar tarefas: Validar os itens de trabalho e as spikes relacionadas à análise de crédito para posterior repasse ao time.
  - \[O grupo\] Refinar análise de crédito: Realizar uma sessão de refinamento técnico da atividade de análise de crédito após a definição do modelo de gravação.
  - \[Marcelo Rodrigues (Marcelinho), Vinicius Rodrigues\] Elaborar design: Solicitar que a Erika esboce o layout da tela de análise de crédito para evitar retrabalho visual.
  - \[Marcelo Rodrigues (Marcelinho), Vinicius Rodrigues\] Consultar regras: Consultar Julia e Carol para definir quais informações são essenciais para a nova tela de análise manual de crédito.
  - \[Marcelo Rodrigues (Marcelinho)\] Compartilhar mock: Compartilhar o mock criado para o endpoint de pricing que simula o funcionamento das calculadoras.

  
  

### **Detalhes**

  - **Configuração de Stubs e Redis no Arimock**: Vinicius Rodrigues levantou dúvidas sobre como funcionaria a solução do Arimock utilizando um identificador (chave) e o Redis para realizar overrides antes da criação do lead. Marcelo Rodrigues (Marcelinho) esclareceu que o stub terá correlação por chave e parâmetro de política, permitindo configurar comportamentos customizados sem que um stub configurado para uma política afete outras.
  - **Criação Prévia de Person ID com CPF**: Marcelo Rodrigues (Marcelinho) explicou que, como a nova esteira não possui CPF no payload e utiliza um \`person ID\` gerado pela própria pessoa, não é possível mockar diretamente com o CPF na esteira nova. Para contornar essa restrição, a pessoa desenvolvedora precisa realizar um post prévio utilizando apenas o CPF para gerar o \`person ID\`, permitindo configurar stubs customizados antes de rodar a criação do lead.
  - **Comportamento Default e Sobrescrita de Mocks**: Marcelo Rodrigues (Marcelinho) detalhou que a solução utiliza a sintaxe de handlebars (semelhante ao core) onde é possível definir valores default usando tags ou parâmetros inline. Assim, caso nenhuma parametrização customizada seja feita, os mocks continuam funcionando com o comportamento padrão, permitindo aprovações ou rejeições baseadas no CPF.
  - **Limitações da Esteira Nova e Cenários de Rejeição**: Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) discutiram que a esteira nova envia apenas o \`person ID\` e possui menos entradas nas políticas, tornando inviável o modelo antigo de testes por CPF. A nova solução com Redis e stubs customizados resolve essa limitação, permitindo simular cenários de rejeição que antes não eram possíveis na esteira nova.
  - **Problema Recente no Lead Completed e Abordagem Alternativa**: Marcelo Rodrigues (Marcelinho) relatou uma falha recente onde o \`lead completed\` na esteira nova falhava ao não repassar informações de número de endereço. Como contorno, a alteração passou a imitar o comportamento do site, chamando primeiro a etapa parcial e depois a completada.
  - **Proposta de Uso da LAP como Fonte da Verdade para Price**: Renan Santos informou que, após conversar com Aurélio, alterações comportamentais diretas no pricing seriam difíceis, sugerindo centralizar os campos na LAP (proposal). Com isso, o \`proposal plan\` passaria a gravar os dados da política na LAP, utilizando-a como fonte da verdade para qualquer calculadora, incluindo backoffice e inteligência artificial.
  - **Funcionamento Atual da Análise de Crédito e Limitadores**: Marcelo Rodrigues (Marcelinho) apresentou o fluxo atual em que a análise de crédito roda no Decision Service e cospe outputs contendo limitadores da operação, como comprometimento máximo de renda (ex: 40%), LTV e limite de valor (ex: R$ 100.000). O pricing consome esses dados automaticamente através de um \`external ID\` (application ID) enviado pelo credit experience.
  - **Papel do Proposal Plan no Cálculo de Parcelas e Risco**: Marcelo Rodrigues (Marcelinho) explicou que o \`proposal plan\` é acionado após a aprovação em crédito para computar o plano de parcelas, considerando o perfil de risco e as regras de limitadores. Caso nenhuma opção de parcela seja viável devido ao comprometimento de renda, o lead é descartado pelo \`proposal plan\`.
  - **Tratamento de Leads em Greyzone**: Marcelo Rodrigues (Marcelinho) e Renan Santos discutiram o fluxo para quando a política atinge a \`Greyzone\` (zona cinzenta), cenário em que a esteira atualmente rejeita ou joga para a esteira antiga. A proposta é tratar esses leads enviando-os para uma análise manual de crédito, levantando dúvidas sobre se a política retorna os outputs de limitadores necessários para o cálculo do valor máximo.
  - **Edição Manual de Limitadores pela Mesa de Crédito**: Renan Santos e Marcelo Rodrigues (Marcelinho) debateram quais campos a mesa de crédito poderá editar na Greyzone. Ficou alinhado que a equipe de análise manual poderá ajustar cinco limitadores principais (LTV, comprometimento de renda e limites de ticket), enquanto o perfil de risco e o status ASA continuarão vindo da política ou gerando erro se falharem.
  - **Persistência de Limitadores na LAP e Integração com Pricing**: Vinicius Rodrigues, Renan Santos e Marcelo Rodrigues (Marcelinho) discutiram alternativas para garantir que simulações posteriores considerem os limitadores definidos pela mesa. O consenso foi persistir os limitadores editados pela mesa diretamente na LAP, fazendo com que o pricing consuma esses dados atualizados da LAP em vez de buscar valores desatualizados na política.
  - **Decisões de Arquitetura sobre o Proposal Plan no Fluxo Manual**: Renan Santos, Vinicius Rodrigues e Gustavo Bertolino debateram se a etapa de \`proposal plan\` deve ser mantida ou ignorada quando a análise manual for concluída. A decisão final foi manter o \`proposal plan\` operando de forma que ele consuma os limitadores atualizados salvos na LAP, garantindo consistência no fluxo automático e manual.
  - **Preocupações com a Experiência do Cliente (UX) na Análise Manual**: Mateus Alcova levantou preocupações sobre a experiência do cliente diante de uma análise manual de crédito que pode demorar horas ou dias. Renan Santos confirmou a necessidade de implementar telas informativas de processamento de dados e comunicações automáticas (como e-mails) assim que a análise for concluída e a oferta gerada.
  - **Interface da Tela de Análise e Questionamentos sobre Adjusted vs. Simple Plan**: Vinicius Rodrigues e Marcelo Rodrigues (Marcelinho) discutiram os detalhes da interface para a mesa, mencionando a calculadora e os limitadores. Houve um debate sobre o uso de valores ajustados (\`adjusted\`) versus o plano simples (\`simple plan\`), com observações sobre problemas anteriores de arredondamento no modo ajustado.
  - **Abordagem de Preço e Endpoints na Tela de Oferta**: Vinicius Rodrigues destacou que o plano simples busca uma oferta com base no valor desejado, enquanto o ajustado busca a melhor oferta conforme as condições passadas, como número de parcelas, exigindo uma mudança na abordagem de apresentação da tela de oferta para o cliente. Renan Santos apontou uma confusão inicial com o endpoint e afirmou que na tela atual o limite máximo deve ser o max requestable, havendo necessidade de uma spike para confirmação, pois a versão antiga possui um botão central que bate no preço máximo do Pricing. Marcelo Rodrigues (Marcelinho) comentou que a calculadora possui ambos os cenários e que o valor máximo assemelha-se ao ajustado, mas o plano simples não reduz a oferta caso não caiba. O consenso foi de que o preço a ser selecionado deve corresponder ao valor máximo trazido pelo Pricing com base nos limitadores manuais definidos.
  - **Referência de Usabilidade e Limitadores de Crédito na Tela Antiga**: Renan Santos sugeriu utilizar a tela antiga de MDO como referência visual, embora tenha descrito a usabilidade como ruim devido a comportamentos desorganizados da calculadora e de botões interligados. Renan Santos detalhou que a tela possui cinco limitadores principais: valor máximo, valor mínimo, compromisso de renda (CR) BACEN, CR de operação, e o cadastro de dívidas (cujo somatório mensal é repassado ao Pricing), além de outras informações consideradas secundárias. Marcelo Rodrigues (Marcelinho) apresentou a tela antiga em execução, demonstrando os campos de consulta de valor máximo de operação correspondentes às condições do Pricing.
  - **Testes na Calculadora Legada e Identificação de Campos**: Marcelo Rodrigues (Marcelinho) demonstrou o funcionamento da calculadora antiga utilizando valores de teste, como 50.000 ou 15.000, enquanto Gustavo Bertolino identificou que o resultado simples era o acionado. Mateus Alcova observou que o sistema fornece vários tipos de parcelas, levantando a discussão sobre a quantidade de opções exibidas, ao que Renan Santos argumentou que limitar em três opções baseia-se em princípios de design para evitar que a pessoa cliente fique perdida diante de excesso de escolhas. Gustavo Bertolino e Renan Santos analisaram campos de limitadores de compromisso de renda (CR) calculados e valores inseridos na parte inferior da tela, concluindo que a tela apresenta comportamento confuso e requer uma spike para detalhar os campos necessários com o time de operações.
  - **Comportamentos Inesperados e Falhas na Tela Legada de Crédito**: Marcelo Rodrigues (Marcelinho) e Renan Santos discutiram a utilidade do prazo e do valor máximo liberado na interface, notando que modificações manuais geravam inconsistências e comportamentos de erro onde os valores solicitados ou liberados se sobrepunham ou eram ignorados. Vinicius Rodrigues e Renan Santos apontaram que a obrigatoriedade de clicar no botão de consultar valor máximo após modificar campos gerava falhas de atualização de estado na tela. Renan Santos concluiu que, embora a calculadora apresentasse falhas de funcionamento, o objetivo era documentar o formato atual para servir de base conceitual para a nova implementação, contando com explicações posteriores da equipe de operações.
  - **Escopo dos Limitadores por Lead e Estrutura de Decisões Assistidas**: Mateus Alcova questionou se os ajustes eram aplicados por proposta individual ou geral, ao que Marcelo Rodrigues (Marcelinho) esclareceu que o limitador é geral, mas aplicado a um lead específico para definir os tetos máximos e mínimos de crédito. Renan Santos confirmou que a funcionalidade será inserida em Decisões Assistidas, ambiente que já possui listagem de propostas e acesso pelo time de crédito. Renan Santos propôs a criação de uma nova atividade denominada provisoriamente de análise de crédito e backoffice (credit analysis backoffice), resgatando a origem histórica do termo mesa de crédito herdada de estruturas bancárias tradicionais conforme discutido com a pessoa participante Mari.
  - **Priorização, Revisão de Documentação e Alocação para o Discovery**: Renan Santos orientou a revisão da documentação existente criada por Marcelo Rodrigues (Marcelinho) para descartar tarefas obsoletas ligadas ao cenário anterior de crédito. Renan Santos designou Vinicius Rodrigues para atuar junto com Marcelo Rodrigues (Marcelinho) no discovery, validando tarefas e spikes para posterior repasse ao time, liberando as demais pessoas para focarem no fechamento do indicador de qualidade (IQ). Foi acordada a realização de uma sessão extra de refinamento na quinta ou sexta-feira para validação do modelo de gravação na lap, considerando que a segunda-feira seguinte seria feriado.
  - **Validação de Esteira, Design e Paralelização de Demandas de Produto**: Vinicius Rodrigues mencionou que Camar respondeu às dúvidas sobre o funcionamento da esteira atual, enquanto Gustavo Bertolino relatou que a tela quebra quando o débito é superior ao valor máximo. Renan Santos planejou paralelizar as demandas de garantidor e análise manual de crédito, mantendo duas frentes simultâneas de produto. Marcelo Rodrigues (Marcelinho) informou a criação de um mock simulando endpoints de Pricing com calculadoras para auxiliar no entendimento. Renan Santos recomendou envolver Erika para o desenho visual da tela devido à densidade de informações, e Julia e Carol para definir os requisitos de negócio da análise manual.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=lQ5O60gH1fLR8d0AKSewDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis