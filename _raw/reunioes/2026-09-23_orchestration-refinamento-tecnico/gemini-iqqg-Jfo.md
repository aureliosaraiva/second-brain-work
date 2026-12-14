# **ð Observações**  

 set. 23, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com.br) [~~Ronaldo Dias~~](mailto:ronaldo.dias@creditas.com) [~~Thiago Kido~~](mailto:thiago.kido@creditas.com) [~~Naionara Ramos De Maceda~~](mailto:naionara.maceda@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjA5MjNUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### **Resumo**

Reunião discutiu ajustes operacionais e melhorias de interface para o fluxo de crédito.  
  
**Implementação do campo de alienação**  
Decisão consensual foi manter os botões separados temporariamente para evitar o aumento desnecessário do escopo inicial.  
  
**Experiência do usuário com acordeões**  
Adotou-se componentes de acordeão para agrupar e separar visualmente os contextos, registrando uma melhoria futura.  
  
**Impacto do valor de quitação**  
Grupo avaliou sugestões de melhoria visual e o fluxo comercial para mitigar surpresas com o valor líquido.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Validação de terminologia de alienação com a operação** A definição exata do termo para substituir "gravame" na interface foi postergada para validação com o time de operações através de um grupo de trabalho dedicado.

  

## **Alinhada**

  - **Manutenção de botões separados para UEF e alienação** Ficou acordado manter os botões de atualização de UEF e alienação separados na interface para evitar colisão de rotas, utilizando um bloco com título para melhoria visual provisória.
  - **Implementação de aviso e simulação visual para IQ na revisão** Ficou acordado utilizar um modal explicativo e uma simulação visual na tela de revisão para evidenciar o impacto do financiamento ativo no valor líquido a receber pelo cliente na V1.
  - **Cronograma em etapas para entrega do IQ** O time definiu realizar o rollout da entrega atual primeiro, para em seguida adicionar o disclaimer em tela e, por fim, implementar a evolução para o simulador de IQ.
  - **Armazenamento restrito para o campo IQ** O valor de IQ inserido pelo cliente não será salvo na base de dados, operando exclusivamente como um simulador visual em tela.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Confirmar participação da Tati: Confirmar com Tati a disponibilidade dela para a reunião sobre a jornada do garantidor.
  - \[Erika Miwa Takahama, Gustavo Bertolino\] Definir termo de alienação: Criar um grupo com a equipe de operações para definir o termo técnico mais adequado para o campo de alienação.
  - \[Erika Miwa Takahama, Gustavo Bertolino\] Definir títulos dos cards: Definir e implementar títulos para os blocos de UEF e alienação na interface de garantia.
  - \[Raul\] Validar modal de quitação: Validar o conteúdo do modal de quitação com a equipe de risco para garantir conformidade.
  - \[Renan\] Enviar resumo: Publicar o resumo dos tópicos discutidos na reunião no canal oficial da equipe.
  - \[Renan\] Definir distrato: Definir o fluxo de trabalho do backoffice para o processo de distrato de propostas.
  - \[Raul, Erika\] Revisar disclaimer: Revisar o texto do disclaimer de quitação que será apresentado na interface do usuário.

  
  

### **Detalhes**

  - **Implementação do campo de alienação e separação de botões**: Gustavo Bertolino apresentou a implementação do campo de alienação e da unidade federativa de licenciamento, relatando um erro de conexão com o backend-for-frontend. O problema central envolveu decidir se a atualização de dados deveria ocorrer em um formulário unificado ou em botões separados. Gustavo Bertolino argumentou que a separação evita a colisão de rotas propostas e acionamentos indevidos, posição apoiada por Renan Santos, que destacou que alterar a unidade federativa modifica a proposta do cliente e exige regras de salvamento distintas para evitar falhas na base de dados. Em contrapartida, Erika Miwa Takahama questionou se não seria possível unificar os campos com um único botão de atualização. A decisão consensual foi manter os botões separados temporariamente para evitar o aumento desnecessário do escopo inicial.
  - **Definição da nomenclatura de gravame e alienação**: O grupo debateu o termo adequado a ser exibido na interface para evitar ambiguidades operacionais. Renan Santos apontou que a palavra "gravame" pode gerar mal-entendidos na operação, sugerindo o uso de "alienação" ou "alienado", enquanto Gustavo Bertolino ponderou sobre a necessidade de manter um termo genérico caso outros produtos utilizem a mesma tarefa no futuro. Erika Miwa Takahama sugeriu verificar o modelo de dados atual, onde consta se o veículo está quitado. A decisão tomada foi a abertura de um grupo de alinhamento entre Erika Miwa Takahama, Gustavo Bertolino e a equipe de operação para definir a nomenclatura definitiva.
  - **Experiência do usuário com botões múltiplos e uso de acordeões**: A usabilidade de exibir múltiplos botões em um único bloco visual gerou divergências sobre o risco de confusão operacional. Renato Filippelli apontou estranheza em formulários com múltiplos botões para campos não relacionados. Vinicius Rodrigues esclareceu que a atualização da unidade federativa em asset recalcula taxas e condições, configurando uma transação complexa. Erika Miwa Takahama criticou a experiência de cliques repetitivos para consultorias que precisam alterar múltiplos campos. A decisão final, acordada entre Renan Santos e Vinicius Rodrigues, foi a adoção de componentes de acordeão (expandir e colapsar) para agrupar e separar visualmente os contextos, registrando uma melhoria futura de design para revisar a tela.
  - **Padronização de títulos e especificidade de garantia**: A discussão centrou-se na ausência de títulos claros nos cards de garantia e no tratamento de campos específicos de veículos. Erika Miwa Takahama defendeu a inclusão de títulos e subtítulos para separar os alertas e campos visuais. Renan Santos pontuou que o campo de unidade federativa de licenciamento é estritamente específico de veículos e pode gerar inconsistências caso o produto seja expandido para imóveis. Vinicius Rodrigues sugeriu que a exibição de conteúdo e títulos pode ser condicional dependendo do tipo da garantia. Como deliberação, Erika Miwa Takahama e Gustavo Bertolino alinharam a criação de um grupo dedicado para definir os títulos textuais dos cards.
  - **Autonomia operacional e checagens na formalização**: Renato Filippelli manifestou preocupação com o nível de autonomia concedido à operação na aba de formalização, argumentando que os campos exibem valores padrão sem obrigatoriedade de validação sistêmica estrita. Renan Santos e Vinicius Rodrigues explicaram que algumas validações dependem diretamente do retorno da política de crédito e que o escopo atual não contempla construir inteligência avançada de travamento automático. O consenso estabelecido foi manter o modelo atual sem travas complexas automatizadas, confiando na checagem operacional realizada pela equipe de backoffice.
  - **Mensagens de revisão e alertas para financiamento ativo externo**: O grupo discutiu a comunicação visual para clientes com financiamento ativo externo (IQ). Raul Sobota apresentou uma proposta de design contendo uma tag e um alerta na tela de revisão que acionam um painel lateral (drawer) detalhando o passo a passo sobre a assinatura do contrato, o envio do boleto de quitação e a dedução do valor do crédito. Gustavo Bertolino confirmou que o backend utilizará o mesmo método implementado em asset para alimentar este card. A abordagem foi aprovada provisoriamente, condicionada à validação prévia com a equipe de risco.
  - **Impacto do valor de quitação no montante líquido e propostas de mitigação**: Mateus Alcova alertou que o desconto do valor de quitação (IQ) pode reduzir o montante líquido recebido pelo cliente após a assinatura, gerando surpresa, distratos e refluxos operacionais. Raul Sobota destacou que o ideal seria exibir explicitamente o valor dos débitos e da quitação na tela de revisão. Vinicius Rodrigues propôs que os clientes com financiamento ativo passem obrigatoriamente pelo consultor comercial para coletar o valor correto antes da formalização. Renan Santos sugeriu o desenvolvimento de um simulador visual na tela para evidenciar o cálculo entre o total do crédito e o valor descontado, acompanhado de uma modal de confirmação. O grupo decidiu avaliar as sugestões de melhoria visual e o fluxo de contato comercial para mitigar surpresas com o valor líquido, mantendo temporariamente a estrutura paliativa apresentada.
  - **Componente Instrutivo para Coleta do Valor de Financiamento (IQ)**: O problema discutido foi que, no início do fluxo, as pessoas usuárias frequentemente confundem o valor de quitação do financiamento (IQ) com débitos gerais, como IPVA e multas. Vinicius Rodrigues argumentou que seria benéfico adicionar um componente instrutivo bem detalhado antes da revisão da proposta para coletar essa informação com maior assertividade. Raul Sobota sugeriu inserir um campo de entrada para o valor do financiamento integrado à tela de revisão de proposta. Vinicius Rodrigues lembrou que tentativas anteriores falharam porque os dados informados não eram confiáveis, embora tenham tentado usar dados do Bassen (Banco Central) para aproximações de veículos alienados, o que Gustavo Bertolino confirmou ter servido como validação inicial.
  - **Impacto na Operação Comercial e Transparência**: A discussão abordou o problema de as pessoas usuárias nunca visualizarem em tela o valor de IQ deduzido, o que gera margem para processos jurídicos e exige contato comercial incômodo. Gustavo Bertolino e Vinicius Rodrigues apontaram que um formulário em tela evitaria a necessidade de o contato comercial ligar apenas para questionar sobre o IQ. Renan Santos ponderou que um boleto de quitação ainda seria necessário para validação final, impedindo que a informação não validada fosse direto para o contrato.
  - **Teste A/B e Momentos de Inserção do IQ no Fluxo**: Erika Miwa Takahama sugeriu a realização de um teste A/B na tela de revisão, visto que a inclusão de um campo obrigatório de IQ poderia impactar a taxa de conversão. Renan Santos explicou que o sistema já consegue identificar a existência de gravame ativo previamente. Renan Santos e Erika Miwa Takahama debateram que a tela de revisão é o momento ideal para a edição da oferta, pois proporciona clareza sobre o valor líquido. Renan Santos acrescentou que salvar esse campo temporário na base de dados é desnecessário, pois o setor de Pricing calcula o valor descontando débitos e IQ de forma dinâmica, funcionando bem apenas como simulador em tela.
  - **Uso de Dados do Banco Central (Bacen)**: Raul Sobota questionou se seria possível puxar informações de financiamento diretamente do Bacen e solicitar a confirmação das pessoas usuárias. Gustavo Bertolino e Renan Santos esclareceram que os dados do Bacen abrangem qualquer tipo de dívida de financiamento, e não necessariamente o financiamento vinculado ao veículo específico. Vinicius Rodrigues complementou que, no passado, utilizavam um cálculo com cerca de 90% de assertividade baseado no valor do veículo como insumo para o contato comercial, o qual funcionava melhor no diálogo do que apresentado diretamente em tela.
  - **Plano de Implementação e Próximas Evoluções**: Renan Santos estruturou o plano de entrega definindo que a versão atual será publicada primeiro, seguida por melhorias incrementais. As evoluções futuras incluirão um disclaimer na tela com notas revisadas por Raul Sobota e Erika Miwa Takahama, e posteriormente um simulador mais complexo para IQ. Renan Santos destacou que o simulador ajudará a identificar cenários em que a soma do IQ com débitos ultrapassa o valor máximo disponível, alertando antecipadamente sobre o cancelamento.
  - **Diferenças Operacionais em Relação à Esteira Antiga**: Vinicius Rodrigues e Renan Santos discutiram as diferenças operacionais em comparação com a esteira antiga, especialmente na coleta de boletos após a assinatura. Renan Santos apontou que a operação antiga oferecia maior liberdade, permitindo que a equipe comercial fizesse upload de boletos sem refluxo e cancelasse contratos assinados com mais facilidade, além de contar com uma linha do tempo ampla. Renan Santos e Vinicius Rodrigues mencionaram que a equipe operacional se adaptará utilizando o campo de notas como linha do tempo, e Erika Miwa Takahama confirmou que modelos de notas já foram solicitados.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=eVolDJO5vXiCsB4ABKQsDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis