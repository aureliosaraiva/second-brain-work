# **ð Observações**  

 ago. 18, 2026

## **Novo AE - crédito e risco**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Felipe Lopes Cuore](mailto:felipe.cuore@creditas.com) [Guilherme Mello Santos](mailto:guilherme.santos@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Gustavo Bertolino~~](mailto:gustavo.bertolino@creditas.com) [~~Vinicius Rodrigues~~](mailto:vinicius.souza1@creditas.com) [~~Silvio Luiz Gualberto Junior~~](mailto:silvio.gualberto@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com) [~~Luiz Miguel Marques~~](mailto:luiz.marques@creditas.com)

Anexos [Novo AE - crédito e risco](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjA4MThUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### **Resumo**

O encontro abordou a normalização de incidentes técnicos e definiu prioridades para atualizações de fluxo e roteamento.  
  
**Resolução e ajustes operacionais**  
Incidentes de produção foram mitigados e o fluxo normalizado. O grupo identificou a necessidade crítica de atualizações no driver da B3 para viabilizar processos.  
  
**Validação e roteamento técnico**  
A equipe implementou lógica de similaridade em endereços para reduzir fricção. Decidiu-se adaptar o código de pré-qualificação para garantir roteamento correto para a esteira nova.  
  
**Priorização de desenvolvimentos futuros**  
Definiu-se a prioridade das sprints focando na isenção de vistoria e output de débitos. A integração com Certa será calibrada através de zona cinzenta.

  
  

### **Próximas etapas**

  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Atualizar Driver B3: Atualizar o driver da B3 com a informação de razão social assim que o fornecedor disponibilizar o acesso.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Compartilhar Prioridades: Enviar a lista de priorização de cards para Tati e Renan para alinhamento entre times.
  - \[Renan Santos\] Replicar Tabela Débitos: Replicar a aba de débitos para a ficha da proposta após finalizar a definição das permissões de acesso.
  - \[A equipe\] Ajustar Política Renda: Corrigir a política de isenção de renda para tratar o retorno zero do fornecedor como uma rejeição ou aprovação em vez de um erro.
  - \[Bruna Iosimura\] Enviar Requisitos: Encaminhar para o time técnico a lista de requisitos necessários para a atualização da política e do driver.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Corrigir Política Renda: Comunicar Danilo e Tega sobre a necessidade de ajustar a política para rejeitar propostas com renda zerada.
  - \[Lilian Celeguim\] Verificar Chamado Política: Confirmar com Danilo e Tega se o chamado para correção da política de renda já foi aberto.
  - \[Rodrigo Silva De Carvalho\] Agendar Reunião Técnica: Organizar uma reunião centralizada para definir a prioridade de ajustes na pré-qualificação e o fluxo de leads TOP UP.
  - \[Felipe Lopes Cuore\] Consultar André Parcerias: Consultar André sobre os problemas técnicos em parcerias relacionados ao fluxo de arranjos de crédito.

  
  

### **Detalhes**

  - **Resolução de Incidente na Produção e Atualização B3**: Felipe Lopes Cuore relatou que uma atualização recente na produção causou uma paralisação no processamento de filas, identificando o problema ao analisar o BOP e o comportamento do "graveme" na fila. Fernando Guimaraes De Andrade Ferreira Dos Santos confirmou a aplicação de uma correção e a normalização do fluxo. Adicionalmente, foi mencionado que a atualização do driver da B3 para a Razão Social está em desenvolvimento e é necessária para avançar com os processos.
  - **Aprovação Automática de TOP UP e Dependências Técnicas**: Fernando Guimaraes De Andrade Ferreira Dos Santos informou que as regras de fraude e formalização para a política de contrato foram atualizadas, mas a aprovação automática de TOP UP permanece pendente devido à necessidade do driver da B3. Eduardo Costa pontuou que o time ainda precisa finalizar o estudo sobre quais informações são essenciais para a política, o que não será concluído nos próximos dias. Bruna Iosimura esclareceu que, atualmente, a aprovação ocorre de forma manual, exigindo que a formalização realize etapas adicionais de validação.
  - **Validações de Endereço e Documentos para TOP UP**: Bruna Iosimura detalhou a lógica de validação de endereço: se a similaridade for inferior a 70%, o sistema acionará o fluxo de "flex residência" em vez de solicitar imediatamente o comprovante, visando reduzir a fricção com a pessoa cliente. A expectativa é que o volume de solicitações de comprovante de endereço seja muito baixo, afetando poucos clientes.
  - **Cronograma de Disponibilização da Solução**: Eduardo Costa estimou que a solução para a atualização do driver da "low application" e os campos necessários para a política de contrato deve estar disponível por volta da metade ou final da semana seguinte.
  - **Fluxo de TOP UP entre Esteira Antiga e Nova**: Felipe Lopes Cuore manifestou preocupação sobre o comportamento dos casos de TOP UP que seguem pela esteira antiga, pois a falta da política específica pode levar à liquidação indevida e reestruturação contratual (geração de CCB mãe/filhote). Fernando Guimaraes De Andrade Ferreira Dos Santos explicou que a política é a mesma para ambas as esteiras, mas a aprovação automática está restrita à esteira nova.
  - **Priorização de Demandas de Desenvolvimento**: Fernando Guimaraes De Andrade Ferreira Dos Santos estabeleceu a ordem de prioridade para a sprint: primeiramente, a atualização da isenção de vistoria (perfis) e, em segundo lugar, a demanda referente ao output de débitos na política de contrato.
  - **Automatização e Registro de Débitos**: Renan Santos esclareceu que a nova funcionalidade permitirá registrar débitos automaticamente na ficha da proposta mesmo quando houver outras pendências, superando a limitação atual onde o sistema apenas automatizava casos em que débitos eram a única pendência. A equipe planeja disponibilizar a lista de débitos na interface de análise, mas, por ora, a visualização permanecerá restrita à tarefa de formalização para garantir o controle adequado de permissões e edição.
  - **Validação de Documentos com a Certa**: Bruna Iosimura informou que a integração para validação de documentos via "Certa" está avançando. Inicialmente, todos os documentos serão classificados como "gray zone" para permitir a calibração das regras e a análise de assertividade antes de uma implementação plena.
  - **Orquestração da Política de Validação de Documentos**: Houve um debate sobre a centralização da política de isenção e validação de documentos. Bruna Iosimura defendeu a centralização para manter o histórico completo das decisões em um único local. Renan Santos alertou sobre a necessidade de cuidado na orquestração para garantir que a política identifique claramente se está executando uma verificação de isenção ou uma validação de documento, evitando decisões conflitantes.
  - **Tratamento de Renda Zerada na Política de Isenção**: A equipe discutiu casos em que o fornecedor retorna renda presumida como zero. Renan Santos e Fernando Guimaraes De Andrade Ferreira Dos Santos concordaram que o sistema não deve tratar isso como um erro técnico, mas sim rejeitar a isenção e solicitar a comprovação de renda. Fernando Guimaraes De Andrade Ferreira Dos Santos afirmou que alinhará com os responsáveis pelo fornecedor para verificar se o retorno zerado está correto.
  - **Estratégia de Roteamento para Clientes com Arranjo**: Rodrigo Silva De Carvalho levantou a questão sobre como identificar, durante a Pre-Qualificação (PQ), se o cliente pertence ao novo arranjo (CCB mãe/filhote) para decidir se a proposta deve seguir pela esteira nova ou ser reestruturada pela esteira antiga. O time discutiu a viabilidade de consultar o driver do RDA (Reestruturação de Dívida) para obter essa informação no momento da PQ .
  - **Impacto dos Canais de Entrada no Roteamento TOP UP**: Renan Santos ressaltou a complexidade de rotear leads de TOP UP, dado que diferentes canais de entrada (App, B2B, parceiros) impactam o fluxo. Foi concluído que o código da PQ precisa ser adaptado para garantir que casos de TOP UP sejam direcionados obrigatoriamente para a esteira nova quando elegíveis, independentemente de flags de percentual, e o grupo concordou em levar essa discussão técnica para um alinhamento posterior com Tatiana Nogueira.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ZPXaPT7H32KOFUPddxQfDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis