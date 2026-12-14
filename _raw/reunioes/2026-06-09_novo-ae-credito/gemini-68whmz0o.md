# ð Observações  

 jun. 9, 2026

## Novo AE - crédito

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Vitor Ribeiro~~](mailto:vitor.ribeiro@creditas.com.br) [~~Flávio Costa Schechter~~](mailto:flavio.costa@creditas.com) [~~Gustavo Bertolino~~](mailto:gustavo.bertolino@creditas.com) [~~Vinicius Rodrigues~~](mailto:vinicius.souza1@creditas.com) [~~Silvio Luiz Gualberto Junior~~](mailto:silvio.gualberto@creditas.com) [~~Caio Quini~~](mailto:caio.quini@creditas.com) [~~Rafaela Grochewski~~](mailto:rafaela.grochewski@creditas.com)

Anexos [Novo AE - crédito](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjA2MDlUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### Resumo

Reunião definiu arquitetura de Top com CCB mãe e priorizou modelo de quitação para transição contratual.  
  
**Arquitetura e Processo Top**  
Nova arquitetura CCB mãe processará todos os contratos, segregando políticas para reduzir complexidade operacional. O objetivo é integrar novos leads diretamente no novo formato.  
  
**Estratégia de Contrato e Crédito**  
Modelo de quitação foi definido como padrão prioritário sobre aditivos. Decidiu-se implementar limites duplos de crédito para evitar negativas automáticas por renda e melhorar a conversão.  
  
**Integração e Cronograma**  
Definição de variáveis técnicas deve ser concluída esta semana para viabilizar testes. Projetos de débitos veiculares serão incorporados à política conforme cronograma de junho.

  
  

### Próximas etapas

  - \[Gustavo De Paschoa Nolasco De Castro\] Definir Dados Politica: Definir e consolidar a lista de dados necessários para a política de TopAP e alinhar com Tega para evitar solicitações futuras adicionais à TransUnion.
  - \[The group\] Criar Drivers TransUnion: Realizar agenda com o time de motores para definir o contrato e solicitar a criação dos drivers necessários para a TransUnion.
  - \[Gustavo De Paschoa Nolasco De Castro\] Implementar Debitos Veiculares: Implementar a visão de débitos veiculares na política de contrato para atender à nova experiência do cliente.
  - \[Gustavo De Paschoa Nolasco De Castro\] Analisar Reestruturacao Contratos: Analisar novidades sobre a reestruturação dos contratos na reunião agendada para amanhã às 15 horas.
  - \[Marcelo Rodrigues (Marcelinho)\] Confirmar Quitação Cartões: Confirmar com Anderson se o time de cartões está realizando a quitação do contrato antigo para o novo durante o processo de top na esteira antiga.
  - \[Gustavo De Paschoa Nolasco De Castro\] Ajustar Política Renda: Ajustar a política de renda para contemplar dois níveis de limite, um com isenção de comprovante e outro condicionado à comprovação.
  - \[Gustavo De Paschoa Nolasco De Castro\] Definir Prazos Renda: Definir a viabilidade e prazo para a implementação das mudanças na política de renda e na orquestração de ofertas.
  - \[The group\] Mapear Experiência Renda: Mapear as opções de experiência do usuário para a jornada de comprovação de renda em duas etapas.

  
  

### Detalhes

  - **Objetivos para a Nova Arquitetura de "Top"**: O time estabeleceu como prioridade para o mês de junho garantir que todos os novos contratos de "Top" de reestruturação com CCB mãe sejam processados na nova arquitetura, assegurando que 100% dos leads nasçam nesse formato. Para isso, o time está desenhando uma nova política de "Top" que será segregada dentro da política principal de análise, o que facilitará a manutenção e reduzirá a complexidade operacional, mantendo uma única integração.
  - **Processo de Drivers e Dependências com a TransUnion**: Foi identificado que a frente de "Top" depende de quatro drivers específicos que estão sendo desenhados pelo time de Miriam para a TransUnion. Como esses drivers ainda não foram totalmente definidos e Miriam está de férias, o time está contando com o suporte de Ivan para a continuidade do processo, ressaltando a urgência na definição dos contratos para evitar atrasos na implementação.
  - **Fluxo de Pré-Análise e Rejeições**: O fluxo atual de pré-análise, que é executado a cada 15 dias para dados internos e mensalmente para dados externos, apresenta um desafio, visto que aproximadamente 20% dos leads são negados ao chegar na etapa de crédito. A equipe discutiu que o objetivo é reduzir essa defasagem, garantindo que o cliente que recebe uma oferta de "Top" tenha uma chance quase zero de ser reprovado posteriormente por questões de crédito, a menos que surjam novos impeditivos como listas de fraude.
  - **Gestão de Variáveis e Definição de Contratos**: Marcelo Rodrigues (Marcelinho) e Gustavo De Paschoa Nolasco De Castro concordaram que é necessário realizar um trabalho conjunto para definir quais das mais de 100 variáveis geradas pela pré-análise são realmente necessárias para o cenário de originação. O objetivo é evitar o excesso de dados, o que aumentaria desnecessariamente o esforço de desenvolvimento e o custo, e focar em uma higienização que permita o reuso de estruturas similares às já utilizadas na política de "first loan".
  - **Estratégia de Quitação de Contratos**: Durante a discussão sobre a estruturação dos contratos, foi definido que a prioridade é o modelo de quitação (quitativo) em vez do aditivo, pois a quitação permite uma reestruturação mais completa e transparente para o cliente, sem a complexidade de manter o gravame antigo ou depender de regras de fundos associadas a aditivos. O processo envolve quitar o fluxo original de parcelas e gerar um novo contrato dentro da estrutura de CCB mãe.
  - **Consolidação dos Requisitos de Dados**: Gustavo De Paschoa Nolasco De Castro destacou a importância de repassar todos os requisitos de variáveis para Tega e a equipe técnica, visando evitar a abertura de múltiplas solicitações futuras para a TransUnion. Marcelo Rodrigues (Marcelinho) confirmou que já compartilhou o layout dos contratos via trello, e o foco agora é fechar essa definição ainda esta semana para acelerar os testes no ambiente.
  - **Inclusão de Débitos Veiculares na Política**: A equipe planeja integrar a consulta e o retorno de dados de débitos veiculares na política de contrato, aproveitando o trabalho que já está sendo realizado para a política de "auto". Isso permitirá que, ao identificar débitos, a informação seja apresentada ao cliente e considerada no montante a ser pago, melhorando a experiência do usuário.
  - **Cronograma e Status do Projeto**: Com um prazo de aproximadamente 20 dias restantes até o final de junho, a equipe reconheceu a urgência das entregas. Estão agendadas reuniões com o time de estruturação para o dia seguinte, às 15h, para alinhar os próximos passos e garantir que o planejamento seja cumprido dentro da data limite.
  - **Gestão da Transição entre Arquiteturas**: Foi debatido o desafio de lidar com contratos antigos que precisarão ser migrados para a nova arquitetura ao solicitarem um "Top". A estratégia definida é que, a partir de julho, qualquer "Top" solicitado deve resultar em um novo contrato CCB mãe, independentemente de ser um processo de quitação de contrato antigo ou de correção de falhas, garantindo que a esteira nova seja utilizada.
  - **Política de Isenção de Renda**: Foi proposta uma alteração na experiência de isenção de renda, onde o motor de análise passará a retornar dois limites de crédito para o cliente: um limite que não exige comprovação de renda e um segundo limite superior, que exige comprovação. Essa mudança visa eliminar negativas automáticas por renda e oferecer ao cliente a opção de escolher o valor que melhor o atende, ajustando a necessidade de comprovação conforme o montante selecionado.
  - **Ajustes no Orquestrador e Frontend**: Marcelo Rodrigues (Marcelinho) pontuou que a implementação da política de isenção de renda exigirá adaptações no orquestrador e na experiência do frontend. A proposta é que a tela de oferta apresente o valor máximo elegível, e o componente de comprovação de renda só seja exibido caso o cliente opte por um valor que ultrapasse o limite de isenção, tornando o processo mais fluído e menos intrusivo.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=1AnffeGp8krswFeBoC24DxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis