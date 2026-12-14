# **ð Observações**  

 ago. 13, 2026

## **Checkpoint Core Components & Cross l Modernização Arquitetura**

convidado [Lucas Souza](mailto:lucas.souza2@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) <tulio.freitas@creditas.com> [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) <andre.paz@creditas.com> [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Jovana Caetano](mailto:jovana.peres@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com.br) [Maria Moreira](mailto:maria.moreira@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Yasmin Alves](mailto:yasmin.alves@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) <ivan.francisco@creditas.com> [Victor Barros Maciel](mailto:victor.maciel@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com) [Felipe Bergamin](mailto:felipe.bergamin@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Leonardo Sciola~~](mailto:leonardo.sciola@creditas.com) [~~Gustavo De Paschoa Nolasco De Castro~~](mailto:gustavo.castro@creditas.com) [~~Chinnon Santos~~](mailto:chinnon.santos@creditas.com) [~~Leonardo Cruz~~](mailto:leonardo.cruz@creditas.com) [~~Guilherme Dekker~~](mailto:guilherme.dekker@creditas.com.br) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Max Barroso~~](mailto:max.barroso@creditas.com) [~~Vinicius Gomes Felipe~~](mailto:vinicius.felipe@creditas.com)

Anexos [Checkpoint Core Components & Cross l Modernização Arquitetura](https://calendar.google.com/calendar/event?eid=ZHNzNmg1cTdvb2w1Nm51MTVqMGgxN3VqMGNfMjAyNjA4MTNUMTMwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Alinhamento Core Components l Novo Auto Equity](https://docs.google.com/document/d/1AIThuhFuoMZMvcm7uLXH3AAgoN-Nszz-9KUTXP_Tu_E/edit)

  
  

### **Resumo**

Reunião focada na simplificação de perfis operacionais e consolidação da estrutura via implementação de atributos customizados.  
  
**Simplificação de perfis operacionais**  
Proposta de enxugar o portal de operações foi aprovada para melhorar a visibilidade interna. Decisão final definiu tratar PEP como flag no fluxo em vez de perfil.  
  
**Implementação de atributos técnicos**  
Adoção de atributos consolidará condições como IQ Externo e PEP sem poluir a interface. O sistema evitará a criação excessiva de perfis específicos.  
  
**Consolidação dos fluxos principais**  
Estrutura será baseada em 3 perfis principais: First Loan, Top Up e Repetição. Nuances operacionais serão gerenciadas via atributos para facilitar políticas de crédito.

  
  

### **Próximas etapas**

  - \[Flávio Costa Schechter\] Compartilhar relatório: Disponibilizar o documento oficial de risco operacional reportado ao comitê de risco para que a equipe possa ter visibilidade.
  - \[Tatiana Nogueira\] Validar conceitos: Validar as definições de aditivo e reestruturação com a equipe para confirmar os fluxos de trabalho corretos.
  - \[Tatiana Nogueira, Renan Santos\] Elaborar Proposta: Desenvolver a proposta final da estrutura de perfis e atributos operacionais e compartilhar o resultado com a equipe.
  - \[Tatiana Nogueira\] Padronizar Nomes: Renomear as tags operacionais para garantir a padronização e a clareza na identificação dos perfis de clientes.

  
  

### **Detalhes**

  - **Objetivo da Reunião e Revisão de Perfis**: Tatiana Nogueira inicia a reunião propondo a revisão dos perfis e canais de atendimento existentes para avaliar a necessidade de simplificação no portal de operações, visando melhorar a visibilidade e influenciar as políticas internas. A proposta é definir se todos os perfis atuais são necessários ou se a estrutura pode ser enxugada.
  - **Definição do perfil Cliente PEP**: Lilian Celeguim sugere que o cliente PEP (Politicamente Exposto) seja tratado como um perfil para garantir que exija análise manual. Felipe Lopes Cuore e Flávio Costa Schechter argumentam que PEP não deve ser um perfil, mas uma marcação (flag) dentro do motor de decisão (Crio), pois ele pode ser qualquer outro tipo de perfil. Ronaldo Dias ressalta que a criação de múltiplas tags polui a interface e que o processo de decisão deve ser parte do motor de crédito. A decisão final é tratar PEP como uma tarefa/flag dentro do fluxo, garantindo a análise necessária sem a criação de um perfil separado.
  - **Manutenção do perfil First Loan**: Felipe Bergamin questiona a abrangência do perfil "First Loan", que hoje atende diversos cenários e origens, como novos leads e parceiros (PicPay, Sero). A equipe concorda em manter o "First Loan" como um perfil base e utilizar atributos para diferenciar os canais de origem e nuances específicas de atendimento, mantendo a estrutura atual porém mais organizada.
  - **Classificação de IQ Externo**: Felipe Lopes Cuore defende que o "IQ Externo" precisa de um perfil ou tag específica para garantir a priorização, dado que o fluxo de pagamento e as regras de motor são distintos. Renan Santos e Bruna Iosimura sugerem que, em vez de um perfil, deve ser utilizada uma flag ou atributo, permitindo que a régua de decisão seja construída sem criar complexidade excessiva no cadastro do cliente. A decisão é adotar o uso de atributos para marcar essa condição.
  - **Estrutura de Atributos versus Tags**: A equipe discute o risco de "poluição visual" no portal caso utilizem apenas tags para classificar condições específicas. Para evitar esse cenário, Tatiana Nogueira e Felipe Lopes Cuore propõem a implementação de um campo de "Atributos", que permitirá consolidar informações como PEP, IQ e outras condições especiais, garantindo a visibilidade necessária para os times de crédito e formalização.
  - **Distinção entre Top Up, Reestruturação e Aditivo**: Tatiana Nogueira e o grupo esclarecem que "Reestruturação" envolve ajustes contratuais (prazo, data de vencimento), enquanto "Top Up" refere-se à busca de crédito adicional. O "Aditivo", especificamente para faturas de cartão, será tratado como um fluxo automático, sem necessidade de formalização manual, desde que haja a marcação correta no sistema para histórico. A equipe manterá o perfil de "Top Up" e utilizará atributos para especificar o tipo de operação.
  - **Consolidação dos perfis de Repetição**: Lilian Celeguim explica que "Volta Comigo", "Segunda Garantia" e "Refin do Fim" possuem políticas distintas, o que justifica a atenção atual aos perfis. Tatiana Nogueira propõe agrupar esses cenários sob o perfil "Repetição", utilizando os atributos para detalhar a categoria específica (Volta Comigo, Segunda Garantia, etc.), facilitando a aplicação de políticas sem inflar a lista de perfis.
  - **Tratamento de Cross-sell**: Felipe Bergamin e Dalton Concencio discutem a diferenciação de Cross-sell entre clientes com contrato ativo e aqueles que apenas simularam produtos anteriormente. A equipe concorda que Cross-sell também será gerido via atributos dentro do perfil de repetição ou conforme o caso, garantindo que o time de crédito tenha visibilidade sobre o histórico do cliente para somar riscos adequadamente.
  - **Próximos Passos**: Tatiana Nogueira se compromete a elaborar uma proposta final consolidando os três perfis principais (First Loan, Top Up, Repetição) e os respectivos atributos, que será compartilhada com o grupo para validação.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=m3qtnCXshzPiyS8-EtXCDxIVOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis