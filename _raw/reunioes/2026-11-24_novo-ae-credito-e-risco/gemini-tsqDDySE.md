# **ð Observações**  

 nov. 24, 2026

## **Novo AE - crédito e risco**

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Guilherme Mello Santos](mailto:guilherme.santos@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com) [Eduardo Mallet](mailto:eduardo.mallet@creditas.com) [Vilka Beckler](mailto:vilka.beckler@creditas.com) [Julia Santos](mailto:julia.santos@creditas.com) [Natasha Barros](mailto:natasha.barros@creditas.com) [Vinny Albuquerque](mailto:marcos.albuquerque@creditas.com) [Adrielly Pacheco](mailto:adrielly.silva@creditas.com.br) [Henrique Carreira](mailto:henrique.carreira@creditas.com) [Thais Matos](mailto:thais.matos@creditas.com.br) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Fernando Guimaraes De Andrade Ferreira Dos Santos~~](mailto:fernando.ferreira@creditas.com) [~~Lucas Satiro~~](mailto:lucas.satiro@creditas.com) [~~Gustavo Bertolino~~](mailto:gustavo.bertolino@creditas.com) [~~Vinicius Rodrigues~~](mailto:vinicius.souza1@creditas.com) [~~Silvio Luiz Gualberto Junior~~](mailto:silvio.gualberto@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com) [~~Luiz Miguel Marques~~](mailto:luiz.marques@creditas.com) [~~Carolina Panissa~~](mailto:carolina.panissa@creditas.com)

Anexos [Novo AE - crédito e risco](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjExMjRUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### **Resumo**

Revisão dos fluxos de KYC e tratamento de renda para o rollout de dezembro.  
  
**Fluxo e Custos do KYC**  
Discussão abordou o encaminhamento direto de casos de alto risco para a mesa de crédito. Participantes avaliaram que a consulta a birôs no topo do funil otimiza custos operacionais.  
  
**Arquitetura e Alçadas de Risco**  
Nova arquitetura modular facilitará o posicionamento dos processos de verificação. Ficou definido que tarefas específicas de risco serão direcionadas a aprovadores experientes em plantões.  
  
**Precedência de Renda**  
A regra de precedência de renda utilizará dados confirmados e informados. Decidiu-se restringir essa alteração estritamente ao produto First Loan para mitigar riscos em dados legados.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Tratamento de renda confirmada em caso de edição** Houve divergência sobre apagar ou manter a renda confirmada anterior quando o comercial editar a renda informada, ficando pendente de validação em um estudo específico.

  

## **Alinhada**

  - **Adotar direcionamento de alto risco para tarefa da mesa** Ficou alinhado que os casos de alto risco no KYC gerarão uma tarefa específica atribuída a usuários específicos da mesa (como Lilian, Flávio e Raquel), sem necessidade de passar por um comitê formal.
  - **Incluir PDF do Crio e ajustar limite da aba** Ficou acordado incluir o arquivo PDF do Crio na tarefa de análise de alto risco e aumentar o limite de retornos da aba de análises de 10 para 50 na plataforma.
  - **Aplicar precedência de renda apenas para First Loan** Ficou acordado aplicar a ordem de precedência de renda (primeiro renda confirmada, depois informada) exclusivamente para o produto First Loan.

  
  

### **Próximas etapas**

  - \[O grupo\] Analisar Grey Zone: Avaliar métodos para o tratamento do Grey Zone no processo de Know Your Customer.
  - \[Tatiana Nogueira\] Consolidar Mapeamento Funcionalidades: Finalizar o levantamento de funcionalidades necessárias por área e alinhar a priorização para o rollout de dezembro.
  - \[Francisco Tega, Lari, Edu, Julia Santos\] Detalhar Tratamento Renda: Realizar estudo detalhado sobre a ordem de precedência e tratamento dos campos de renda informada, confirmada e presumida para a tomada de decisão.
  - \[Ronaldo Dias, Lilian Celeguim\] Automatizar Encaminhamento Risco: Implementar fluxo sistêmico para o redirecionamento de casos de alto risco para a mesa de crédito, visando substituir o processo atual via Slack.
  - \[Eduardo Costa\] Analisar casos TopUp: Realizar uma análise de casos de TopUp para avaliar riscos relacionados ao uso de dados de renda históricos. Identificar possíveis erros de registro passados para assegurar a integridade dos dados.
  - \[Marcelo Rodrigues (Marcelinho)\] Implementar lógica de renda: Aplicar a nova regra de precedência entre renda confirmada e informada exclusivamente para o produto First Loan. Garantir que o sistema filtre o tipo de renda corretamente conforme a lógica discutida.

  
  

### **Detalhes**

**Discussão sobre o Fluxo do Gray Zone e KYC**: Ronaldo Dias iniciou uma discussão pendente da reunião anterior sobre como lidar com o Gray Zone do KYC. Lilian Celeguim explicou que o processo atual é manual e direciona clientes de alto risco para a formalização, enquanto o público de baixo e médio risco segue com comitês internos e o alto risco exige um comitê de crédito. A proposta apresentada foi encaminhar os casos de alto risco diretamente para a mesa de crédito pelo sistema, contornando a formalização.

-----

**Custos de Fornecedores e Desafios de Execução do KYC**: Flávio Costa Schechter esclareceu que a consulta a birôs de KYC, utilizando o fornecedor AML Consulting (chamado de AML), ocorre no final da esteira devido a um contrato de volumetria onde cada consulta excedente custa R$ 1. Flávio Costa Schechter pontuou que casos graves, incluindo indivíduos procurados pela Polícia Federal, percorrem toda a esteira até serem rejeitados no final. A alternativa ideal seria realizar a checagem no topo de funil utilizando bases completas atualizadas diariamente, prática padrão de mercado por ser mais econômica.

-----

**Flexibilidade Arquitetural e Arquitetura Modular**: Flávio Costa Schechter comentou que a antecipação do KYC nunca foi priorizada anteriormente. Andre Sanches Baliulevicius defendeu que o fluxo de trabalho deve ser flexível para acomodar mudanças nas regras de KYC sem engessar o sistema caso o volume de recusas mude. Ronaldo Dias concordou e destacou que a nova arquitetura modular, estruturada em blocos tipo Lego, facilita a movimentação e o reposicionamento desse processo.

-----

**Configuração de Tarefas e Alçadas para Casos de Risco**: Ronaldo Dias sugeriu que o Gray Zone do KYC gere uma tarefa específica na análise de crédito focada em dados cadastrais e verificação de apontamentos, separada das tarefas de limite ou renda. Flávio Costa Schechter e Ronaldo Dias concordaram que a estrutura de alçadas deve ser diferenciada, evitando analistas juniores e direcionando a decisão para aprovadores específicos. Lilian Celeguim e Felipe Lopes Cuore acrescentaram que uma análise inicial por analistas específicos em plantões de fim de semana deve ocorrer antes da aprovação final de Flávio Costa Schechter e Raquel.

-----

**Controles Atuais e Limites de Retorno do Crio**: Flávio Costa Schechter mencionou que o processo alternativo atual (puxadinho V1) utiliza o Slack e o Claude para resumir e registrar PDFs no drive para atender exigências de auditoria interna. Felipe Lopes Cuore ressaltou a necessidade de o PDF do Crio estar disponível na nova tarefa para agilizar a tomada de decisão. Ronaldo Dias informou que o limite de retornos na aba de análises da plataforma de decisioning foi ajustado para o máximo permitido de 50 registros, superando o limite anterior de 10.

-----

**Mapeamento de Funcionalidades para o Rollout de Dezembro**: Tatiana Nogueira informou que está concluindo um trabalho de mapeamento de funcionalidades pendentes para as áreas comercial, de formalização e de crédito para identificar eventuais impeditivos para o rollout programado para dezembro. Tatiana Nogueira relatou que já alinhou os dados com Lilian Celeguim e outras equipes, e consolidará as informações para bater o martelo sobre a priorização na semana seguinte.

-----

**Gestão e Ordem de Precedência para Campos de Renda**: Marcelo Rodrigues (Marcelinho) apresentou uma pauta sobre o tratamento de renda para o produto First Loan, destacando a existência simultânea de dois campos no sistema: renda informada e renda confirmada. Francisco Tega (Tega) sugeriu incorporar a data de inclusão, o status da renda e a renda presumida obtida em birôs (como Fax e PDS) para a tomada de decisão. Flávio Costa Schechter propôs a criação de status adicionais para a renda, considerando testes em andamento de validações automáticas por inteligência artificial através da Factory de Backoffice e modelos sem solicitação de documentos.

-----

**Lógica de Exceção e Tratamento de Renda Isenta**: Renan Santos explicou que, na esteira nova, a renda informada é preenchida pelo cliente, enquanto a renda confirmada ocorre manualmente apenas quando o caso cai em análise de comprovante. Renan Santos e Julia Santos detalharam que para casos considerados isentos pelo Renditas, o sistema sincroniza automaticamente a renda informada para o campo de confirmada. Vilka Beckler ressaltou que alterações de renda para cima ou para baixo exigem uma nova confirmação para garantir a validade dos limites calculados nas operações seguintes.

-----

**Registro de Versões e Auditoria de Renda**: Francisco Tega (Tega) enfatizou a importância de manter um rastreamento completo de alterações de renda para fins de auditoria e para resguardar a instituição contra questionamentos de superendividamento por parte de clientes. Marcelo Rodrigues (Marcelinho) e Ronaldo Dias esclareceram que, tecnicamente, a plataforma gera uma nova versão a cada edição de dados, permitindo auditar o histórico no backoffice de clientes, embora a interface atual seja de visualização voltada para desenvolvedores.

-----

**Limitação da Regra de Precedência de Renda ao First Loan**: Eduardo Costa expressou cautela quanto a possíveis imprecisões em dados históricos de renda em operações antigas de Top-Up. Francisco Tega (Tega) mencionou que há um projeto planejado para 2027 voltado para a reavaliação de fontes de renda (birôs, Open Finance e outras). Devido aos riscos com dados legados, Eduardo Costa e Francisco Tega (Tega) recomendaram aplicar a nova regra de precedência de renda (utilizando renda confirmada e, na ausência, renda informada) estritamente para o produto First Loan neste momento, isolando a alteração por tipo de produto.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=40otkXpK3OVbo731ZR62DxIWOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis