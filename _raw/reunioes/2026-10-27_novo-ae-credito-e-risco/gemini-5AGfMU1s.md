# **ð Observações**  

 out. 27, 2026

## **Novo AE - crédito e risco**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Guilherme Mello Santos](mailto:guilherme.santos@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com) [Eduardo Mallet](mailto:eduardo.mallet@creditas.com) [Vilka Beckler](mailto:vilka.beckler@creditas.com) [Julia Santos](mailto:julia.santos@creditas.com) [Vinny Albuquerque](mailto:marcos.albuquerque@creditas.com) [Adrielly Pacheco](mailto:adrielly.silva@creditas.com.br) [Henrique Carreira](mailto:henrique.carreira@creditas.com) [Thais Matos](mailto:thais.matos@creditas.com.br) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com) [~~Gustavo Bertolino~~](mailto:gustavo.bertolino@creditas.com) [~~Vinicius Rodrigues~~](mailto:vinicius.souza1@creditas.com) [~~Silvio Luiz Gualberto Junior~~](mailto:silvio.gualberto@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com) [~~Luiz Miguel Marques~~](mailto:luiz.marques@creditas.com) [~~Felipe Lopes Cuore~~](mailto:felipe.cuore@creditas.com) [~~Carolina Panissa~~](mailto:carolina.panissa@creditas.com) [~~Natasha Barros~~](mailto:natasha.barros@creditas.com)

Anexos [Novo AE - crédito e risco](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjEwMjdUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### **Resumo**

Revisão operacional cobrindo CCB e zona de risco e arquitetura de First Loan.  
  
**Operação de CCB**  
Redução de carência para 30 dias operando em esteiras.  
  
**Zona de Risco**  
Desenvolvimento da análise manual de crédito em andamento.  
  
**Arquitetura First Loan**  
Identificado refluxo como principal gargalo devido a reenvio de documentos.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Adoção de GR Zone com validação de tags** O time alinharia de aguardar o Fernando rodar um pouco mais a solução de GR Zone, passar os volumes para a avaliação da Lilian, e paralelamente criar as tags para um duplo check.
  - **Priorização do garantidor frente ao top-up** O grupo discutiu priorizar a implementação do garantidor antes de ajustar o fluxo de top-up na esteira, aguardando a confirmação do time.
  - **Correção de busca de renda para top-up** O time indicou como prioridade corrigir o problema de busca da renda na LAN puxando do RDA, para evitar erros e envio desnecessário para a mesa.
  - **Tratamento diferenciado para múltiplos refluxos** O time combinou que, para casos de múltiplos refluxos de documentos, a esteira deixará de subir o refluxo diretamente para o cliente, acionando o atendimento comercial.

  
  

### **Próximas etapas**

  - \[Tatiana Nogueira\] Avisar casos CCB: Falar com Nai da operação de BSP para garantir avisos sobre casos com CCB na nova esteira.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Compartilhar volumes: Enviar os números de volume da GR Zone de crédito para Lilian e o restante da equipe assim que estiverem disponíveis.
  - \[O grupo\] Criar tags: Desenvolver as tags necessárias para a política de Crossell para permitir a realização de um double check.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Enviar exemplos: Fornecer exemplos de IDs tagueados no Slack para que o time de motores possa realizar a validação técnica.
  - \[Adrielly Pacheco\] Enviar card garantidor: Disponibilizar o número do card referente à iniciativa de garantidor para a equipe de motores.
  - \[Gustavo De Paschoa Nolasco De Castro, Fernando Guimaraes De Andrade Ferreira Dos Santos\] Definir prioridades sprint: Compartilhar a lista de prioridades da sprint de motores após o refinamento das demandas.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Ajustar isenção renda: Modificar a política de isenção de renda para TopAP buscando a informação no RDA quando o valor vier vazio na Lalua.
  - \[O grupo\] Alterar expiração proposta: Atualizar a regra de expiração de propostas alterando o prazo de 7 para 15 dias.
  - \[Tatiana Nogueira\] Validar prioridade: Consultar a Gabi sobre a prioridade entre o garantidor e o fluxo do Top.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Enviar ordem: Definir e enviar a ordem sugerida para a esteira.
  - \[Tatiana Nogueira\] Confirmar ordem: Realizar uma revisão e confirmar a ordem enviada pelo time do Fernando.

  
  

### **Detalhes**

**Operação de CCB e Redução de Carência**: Tatiana Nogueira relatou problemas nas esteiras na semana anterior, enquanto Francisco Tega (Tega) comentou sobre o fluxo de clientes com CCB mãe após ajustes. Francisco Tega (Tega) informou que a redução de carência para 30 dias está operando para ambas as esteiras, com acompanhamento de Marcelo, conforme discutido por Tatiana Nogueira, Francisco Tega (Tega) e Julia Santos.

-----

**Status do Desenvolvimento da Zona de Risco de Crédito**: Tatiana Nogueira introduziu a pauta sobre a zona de risco (GR zone) de crédito e garantidores. Renan Santos explicou que o desenvolvimento da análise manual de crédito e preços utilizando informações da LAP está em andamento e deve ser finalizado entre quarta e quinta-feira, mas a repetição ainda depende de tags.

-----

**Validação de Tags e Dados do Driver para Cross-Sell**: Lilian Celeguim e Fernando Guimaraes De Andrade Ferreira Dos Santos discutiram o uso do modo sombra no motor e a necessidade de tags em comparação com dados do driver para identificar cross-sell. Renan Santos e Tatiana Nogueira avaliaram que é possível iniciar testes utilizando o driver e ajustar as tags em paralelo para evitar esforço duplicado.

-----

**Complexidade de Regras e Impacto no Volume da Mesa**: Fernando Guimaraes De Andrade Ferreira Dos Santos, Gustavo De Paschoa Nolasco De Castro e Renan Santos debateram a complexidade de manter validações detalhadas por tags versus categorias simplificadas de contratos ativos ou quitados no motor. Flávio Costa Schechter e Lilian Celeguim questionaram se a simplificação para ativo ou quitado atende às regras específicas de produtos como antecipação de salário ou seguros.

-----

**Estratégia de Direcionamento para a Mesa de Análise**: Renan Santos apontou que o motor poderia derivar casos para a mesa com base em informações de contratos ativos ou quitados, embora Francisco Tega (Tega) e Andre Sanches Baliulevicius tenham alertado sobre o risco de sobrecarga na capacidade operacional da mesa sem regras automatizadas completas. Tatiana Nogueira alinhou que o processo seguirá com os dados disponibilizados por Fernando Guimaraes De Andrade Ferreira Dos Santos e validação de Lilian Celeguim, mantendo o desenvolvimento das tags em paralelo.

-----

**Atualização sobre a Iniciativa de Garantidor**: Tatiana Nogueira e Renan Santos atualizaram o status da iniciativa de garantidor, com previsão de fechamento de desenvolvimento na semana corrente e testes na semana seguinte. Adrielly Pacheco e Gustavo De Paschoa Nolasco De Castro confirmaram o número do card (494) e a inclusão de validações de Know Your Customer, biometria, documentoscopia e comprovante de residência na política automatizada.

-----

**Priorização de Ajustes no Backlog de Motores**: Tatiana Nogueira e Fernando Guimaraes De Andrade Ferreira Dos Santos revisaram os itens prioritários, incluindo o garantidor, a correção de renda para Top-up buscando dados do RDA em vez de Lalua na etapa de renda, e secundariamente o ajuste na data de expiração da proposta de sete para 15 dias. Tatiana Nogueira definiu priorizar o garantidor e o tema de Top-up para mitigar erros e evitar o aumento desnecessário de volume na mesa.

-----

**Volume e Gargalos na Nova Arquitetura de First Loan**: Guilherme Mello Santos questionou sobre o volume de First Loan na nova arquitetura, e Tatiana Nogueira apresentou dados para a revisão mensal com Sérgio, apontando conversão de 4.5% versus 6.9% na arquitetura atual, ou 5.4% versus 6.1% excluindo o Know Your Customer externo. Tatiana Nogueira identificou o refluxo como o principal gargalo devido ao reenvio incorreto de documentos de renda e residência, detalhando planos de mitigar o reenvio automático após múltiplos erros e alinhar a priorização de atendimento com o time comercial.

-----

**Planejamento de Expansão e Funcionalidades Futuras**: Tatiana Nogueira projetou o início da expansão de públicos em novembro e rollout completo em dezembro, adicionando a priorização da troca de garantia e ferramentas de edição de dados como telefone e e-mail para reduzir casos de fallback.

-----

**Segregação de Permissões nas Tarefas de Risco e Formalização**: Raquel Freitas questionou sobre a permissão das tarefas, e Renan Santos confirmou que o ajuste já foi realizado para segmentar o acesso, garantindo que o time comercial visualize apenas tarefas comerciais, a formalização visualize apenas formalização, e o crédito visualize apenas crédito.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=zqDT2KC0o4-MIw7g-H_cDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis