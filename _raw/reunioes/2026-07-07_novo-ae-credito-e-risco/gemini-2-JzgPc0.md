# **ð Observações**  

 jul. 7, 2026

## **Novo AE - crédito e risco**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Rafaela Grochewski](mailto:rafaela.grochewski@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com) [~~Gustavo Bertolino~~](mailto:gustavo.bertolino@creditas.com) [~~Silvio Luiz Gualberto Junior~~](mailto:silvio.gualberto@creditas.com) [~~Lilian Celeguim~~](mailto:lilian.celeguim@creditas.com) [~~Guilherme Malinski~~](mailto:guilherme.malinski@creditas.com) [~~Luiz Miguel Marques~~](mailto:luiz.marques@creditas.com)

Anexos [Novo AE - crédito e risco](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjA3MDdUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### **Resumo**

Revisão da coleta de dados cadastrais, estratégias para débitos veiculares e governança de políticas de crédito.  
  
**Coleta de Dados Cadastrais**  
A coleta de patrimônio é exigida por normativos de Prevenção à Lavagem de Dinheiro. A eficácia do uso desses dados será reavaliada para otimizar a jornada do usuário.  
  
**Estratégia de Débitos Veiculares**  
A equipe discutiu soluções paliativas para débitos veiculares, priorizando a criação de um componente de plataforma reutilizável a longo prazo para evitar retrabalho.  
  
**Manutenção de Coleta Profissional**  
Decidiu-se manter a coleta atual de dados profissionais e descrição de atividades para evitar complexidade e atrasos no desenvolvimento, até que haja um diagnóstico definitivo.

  
  

### **Próximas etapas**

  - \[Andre Sanches Baliulevicius, Ronaldo Dias\] Investigar validacao de patrimonio: Investigar se a informacao sobre o patrimonio do usuario pode ser validada via bureau de credito ou integrada ao modelo de pontuacao de risco de prevencao a lavagem de dinheiro.
  - \[Tatiana Nogueira, Eduardo Costa, Fernando Guimaraes De Andrade Ferreira Dos Santos\] Definir fluxo de debitos: Reunir a equipe para decidir sobre o fluxo paliativo para tratamento de debitos veiculares e definir a evolucao para a solucao ideal de politica.
  - \[Tatiana Nogueira\] Planejar meta de assinaturas: Compartilhar o percentual de leads assinados com Lucas e iniciar o planejamento para atingir a meta de 30 porcento ate o final do terceiro trimestre.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Avaliar filtro New: Finalizar a analise dos dados da regra em shadow mode para decidir a remocao do filtro do New.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Verificar extração: Validar os números através da extração de dados.
  - \[Flávio Costa Schechter\] Organizar regras: Estruturar as definições sobre campos de profissão e requisitos regulatórios.
  - \[Tatiana Nogueira\] Organizar equipe: Alinhar o desenvolvimento de renda instável com o grupo.
  - \[Fernando Guimaraes De Andrade Ferreira Dos Santos\] Documentar políticas: Registrar os manuais automáticos das regras de contrato no Confluence.

  
  

### **Detalhes**

  - **Obrigatoriedade da coleta de dados de patrimônio**: O grupo discutiu o questionamento feito por Luccas Speranzini sobre a necessidade de solicitar o patrimônio do usuário na jornada de originação. Foi esclarecido por Francisco Tega (Tega) e Tatiana Nogueira que a coleta desse dado é uma exigência normativa relacionada à Prevenção à Lavagem de Dinheiro (PLD), aplicada a instituições financeiras, e que o procedimento também é adotado por grandes bancos na atualização de perfis de clientes.
  - **Efetividade e uso dos dados de patrimônio coletados**: Andre Sanches Baliulevicius ponderou que, embora a coleta seja obrigatória, a empresa não utiliza essas informações para validação ou cruzamento de dados, o que limita o cumprimento real da função de prevenção à lavagem de dinheiro. Foi sugerido que o time avalie o momento ideal para essa pergunta na jornada do usuário, considerando que atualmente ela ocorre em etapas avançadas, e que se busque formas de validar a consistência do patrimônio declarado.
  - **Alinhamento sobre a pergunta de patrimônio no Top-up**: Houve uma clarificação sobre em quais fluxos a pergunta de patrimônio é feita, com Flávio Costa Schechter e Luccas Speranzini confirmando que o tema é relevante tanto para a originação quanto para produtos como o Top-up, embora a necessidade de coleta em diferentes momentos tenha sido objeto de debate.
  - **Revisão de normativos e oportunidades de otimização**: Andre Sanches Baliulevicius sugeriu que, apesar da obrigatoriedade do patrimônio, é fundamental revisitar constantemente os normativos para identificar documentos ou confirmações que possam ter se tornado desnecessários com a digitalização. O objetivo é reduzir o atrito para o cliente e explorar oportunidades de usar dados de birôs ou validar informações para auxiliar na aprovação de crédito, em vez de apenas coletar dados sem uso posterior.
  - **Proposta de curto prazo para débitos veiculares**: Eduardo Costa apresentou uma proposta para viabilizar a entrega do fluxo de débitos veiculares na semana seguinte. A ideia consiste em utilizar a integração direta com APIs (similar à desenvolvida pelo time de Factory) para coletar débitos fora da política de contrato, permitindo que a política apenas aprove ou retorne um cenário de "Grayzone" (zona cinzenta), enquanto os dados detalhados seriam filtrados e tratados externamente para pagamento.
  - **Necessidade de flexibilidade e tomada de decisão sobre débitos**: Luccas Speranzini destacou a importância de distinguir três aspectos dos débitos: elegibilidade, processamento de pagamento e tomada de decisão de risco (aprovação automática ou recusa). Foi ressaltado que, independentemente da fase, a política precisa ter capacidade de tomar decisões de risco baseadas no valor e tipo de débito, e não apenas tratar os débitos de forma estática.
  - **Desafios técnicos e reaproveitamento de consultas**: Andre Sanches Baliulevicius e Eduardo Costa discutiram o risco de "custo dobrado" e a necessidade de reaproveitamento de consultas. Foi debatido que, caso a política seja ignorada no processo de coleta de débitos, corre-se o risco de perder a capacidade de realizar aprovações ou recusas automáticas baseadas em LTV (Loan-to-Value) ou prevenção, tornando o processo manual e complexo.
  - **Estratégia de longo prazo para débitos veiculares**: O grupo concluiu que, embora a solução paliativa de curto prazo seja necessária devido aos prazos, o ideal é que a consulta e pagamento de débitos sejam tratados como um produto isolado e reutilizável (componente de plataforma). Luccas Speranzini enfatizou que soluções temporárias ("puxadinhos") devem ser evitadas para não gerar retrabalho futuro, e o time planeja reuniões adicionais para alinhar o caminho a seguir.
  - **Expansão de público elegível e novos perfis de vistoria**: Tatiana Nogueira informou que os novos perfis de vistoria, renda e residência foram liberados e estão sendo monitorados junto ao time de formalização. O grupo alinhou a remoção do filtro de "New Account" (nova conta) para aumentar a elegibilidade de leads, com previsão de execução para o dia seguinte, após a conferência dos dados em "shadow mode" por Fernando Guimaraes De Andrade Ferreira Dos Santos.
  - **Contextualização da coleta de dados profissionais (Renda Instável)**: Renan Santos trouxe a discussão sobre a necessidade de solicitar profissão e descrição de atividade para clientes com renda instável. O objetivo é entender se essa regra, presente na esteira antiga, deve ser mantida na nova jornada ou se pode ser eliminada para reduzir o atrito do cliente, dado que o campo de texto livre gera dados desestruturados de difícil aproveitamento.
  - **Debate sobre utilidade dos dados de profissão para KYC e modelos**: Andre Sanches Baliulevicius e Francisco Tega (Tega) explicaram que a informação de profissão e a descrição detalhada são utilizadas para validar a renda (com base em dados de mercado por região) e para subsidiar decisões da mesa de crédito. Flávio Costa Schechter observou que o KYC (Know Your Customer) moderno pode se beneficiar dessa granularidade, mas a regra de negócio atual não utiliza esses campos de forma automatizada no motor de decisão.
  - **Decisão pragmática sobre manutenção da coleta de dados**: Com o objetivo de evitar complexidade excessiva e atrasos, Luccas Speranzini sugeriu manter a coleta de dados de profissão conforme a prática atual (status quo) até que um diagnóstico detalhado prove a necessidade de alteração. O time concordou em seguir com a estrutura vigente, realizando ajustes futuros apenas se houver uma definição clara de governança vinda das áreas responsáveis pelo KYC ou modelagem.
  - **Status atual do rollout**: Renan Santos e Ronaldo Dias confirmaram que usuários não isentos já estão inseridos no fluxo e que o volume de leads deve aumentar com a remoção do filtro de "New Account". Além disso, foi reportado que fluxos de débitos e parcerias estão em estágio avançado de testes, enquanto o fluxo de garantidor é a próxima prioridade para o mês de julho, visando alcançar as metas de elegibilidade estabelecidas para o trimestre.
  - **Metas de Aprovação**: Luccas Speranzini e Lucas Satiro discutiram as projeções para a taxa de aprovação, estabelecendo o objetivo de atingir entre 20% e 25% do total de aprovações.
  - **Visibilidade das Regras de Contrato e Políticas**: Renan Santos pontuou a necessidade de ter maior visibilidade sobre as regras de contrato e de isenção que operam fora do sistema Crio. Foi destacado que a equipe contava com informações baseadas em planilhas antigas e que a falta de acesso a um controle atualizado dessas regras, que sofrem modificações frequentes, representava um desafio operacional.
  - **Gestão e Documentação de Manuais de Política**: Fernando Guimaraes De Andrade Ferreira Dos Santos informou que, embora o setor de motores ainda não possua uma visão consolidada dessas regras, a equipe está desenvolvendo manuais automáticos com o auxílio de inteligência artificial e pode priorizar a geração de documentos sobre regras de contrato no Confluence. Vitor Ribeiro complementou que a equipe possui a documentação da política de contrato e regras de prevenção, oferecendo-se para compartilhar os dados necessários para auxiliar na governança do processo.
  - **Governança e Atualização das Políticas de Crédito**: Ronaldo Dias explicou que a política de contratos é dinâmica e está em constante transformação, visto que a empresa expandiu o escopo para além do perfil ouro, exigindo ajustes frequentes. Francisco Tega (Tega) confirmou que todas as alterações, testes e critérios da política de crédito são devidamente registrados no Confluence para fins de auditoria e disponibilizou o suporte da equipe para fornecer detalhes específicos sob demanda, dado que as informações não são públicas por motivos de governança.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=axswfkESKJloZwMMz8LXDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis