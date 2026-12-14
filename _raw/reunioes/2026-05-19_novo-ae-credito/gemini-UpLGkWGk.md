# ð Observações  

 mai. 19, 2026

## Novo AE - crédito

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Francisco Tega (Tega)](mailto:francisco.tega@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Gustavo De Paschoa Nolasco De Castro](mailto:gustavo.castro@creditas.com) [Fernando Guimaraes De Andrade Ferreira Dos Santos](mailto:fernando.ferreira@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Vitor Ribeiro](mailto:vitor.ribeiro@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Flávio Costa Schechter](mailto:flavio.costa@creditas.com) [Lucas Satiro](mailto:lucas.satiro@creditas.com) <cintia.soares@creditas.com> [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Silvio Luiz Gualberto Junior](mailto:silvio.gualberto@creditas.com) [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Raquel Freitas](mailto:raquel.freitas@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [Lilian Celeguim](mailto:lilian.celeguim@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leticia De Alencar](mailto:leticia.alencar@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Marcelo Lucio Onofre Nogueira~~](mailto:marcelo.nogueira@creditas.com) [~~Marcelo Rodrigues (Marcelinho)~~](mailto:marcelo.rodrigues@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Guilherme Malinski~~](mailto:guilherme.malinski@creditas.com)

Anexos [Novo AE - crédito](https://calendar.google.com/calendar/event?eid=MWlpZnRndGc3bGRjdWVuc25nMTU1YnFiYmJfMjAyNjA1MTlUMTgwMDAwWiB0YXRpYW5hLm5vZ3VlaXJhQGNyZWRpdGFzLmNvbQ) [Notes - Novo AE - crédito](https://docs.google.com/document/d/1vCi3V2Tzf-SRXKClWUslkktJaCF701BuzItfxSMsGlg/edit)

  
  

### Resumo

Reunião discutiu otimização de políticas de crédito e fluxos de comprovação de renda com modernização sistêmica.  
  
**Regra de descarte alterada**  
Redução do prazo de descarte de leads de 30 para 7 dias visa otimizar a conversão. A medida é temporária até a implementação do novo portal de operações.  
  
**Melhorias no top-up**  
Simplificação do fluxo de top-up removerá redundâncias utilizando dados centralizados. A experiência focará em fluidez com edição opcional de informações pelo cliente.  
  
**Modularização do motor**  
Decisão estratégica prioriza a criação de módulos específicos no motor de políticas para permitir chamadas seletivas. Isso aumenta a eficiência sem reprocessar toda a esteira.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[The group\] Ajustar Regra Descarte: Ajustar a regra de descarte de leads da esteira atual de 30 dias para 7 dias como uma medida paliativa.
  - \[Tatiana Nogueira\] Verificar Gatilhos: Realizar um double check com o time de motores para verificar a existência de gatilhos de reexecução de políticas de crédito para leads inativos dentro do prazo de 30 dias.
  - \[The group\] Compartilhar Dashboard: Compartilhar o dashboard de aprovação da esteira nova e da esteira antiga para análise da discrepância nas taxas de reprovação.
  - \[Amanda\] Revisar Fluxo Topup: Revisar a experiência do fluxo de topup para confirmar a necessidade de documentos e validacoes adicionais.
  - \[The group\] Identificar Topup: Identificar se o lead é topup no sistema para direcionamento correto à política de crédito na nova arquitetura.
  - \[The group\] Ajustar Orquestrador: Ajustar o orquestrador para antecipar a consulta da política de renda como input para a analise de crédito.
  - \[Marcelinho\] Realizar estudo: Executar a análise técnica sobre process mining e tracing para a visualização dos fluxos no orquestrador.
  - \[Tatiana Nogueira, Renan Santos\] Realizar reuniões: Definir a estrutura de diagramas e a divisão de responsabilidades para a orquestração.

  
  

### Detalhes

  - **Introdução e Agenda**: Tatiana Nogueira abriu a reunião com a presença de Fernando Guimaraes De Andrade Ferreira Dos Santos e outros membros, estabelecendo três pautas principais: a simplificação do fluxo de comprovação de renda, a flexibilização da política de "top-up" e a definição da data de descarte de leads.
  - **Ajuste da Regra de Descarte de Leads**: Tatiana Nogueira propôs reduzir a regra de descarte de leads de 30 dias para 7 dias, visando evitar a perda de clientes que possam acessar a campanha após um período inicial. Fernando Guimaraes De Andrade Ferreira Dos Santos confirmou que o time de motores tem capacidade para implementar essa alteração rapidamente.
  - **Verificação de Gatilhos para Reavaliação de Políticas**: Foi debatido o comportamento do sistema quando um cliente fica inativo. Renan Santos esclareceu que, atualmente, não existe um gatilho automático na aplicação para chamar a política de crédito novamente dentro da janela de 30 dias. O grupo concordou em realizar uma verificação detalhada dos procedimentos internos para garantir que a reavaliação só ocorra quando necessário, evitando processos desnecessários.
  - **Portal de Operações e Cronograma**: A equipe discutiu a implementação de um portal de operações, com previsão para o terceiro trimestre. A expectativa é que, com a entrada desse portal, a regra de descarte temporária de 7 dias possa ser revertida para o padrão de 30 dias.
  - **Discrepância nas Taxas de Aprovação de Crédito**: Tatiana Nogueira levantou uma preocupação sobre leads aprovados na nova esteira que são reprovados em crédito ao cair no fluxo de "fallback" para a esteira antiga. Renan Santos informou que a taxa de aprovação na última semana foi de 81% e comprometeu-se a analisar os dados, dado que as estruturas lógicas deveriam ser consistentes entre si.
  - **Simplificação da Experiência de Top-up**: O time avaliou a oportunidade de simplificar a experiência do cliente no "top-up", removendo exigências redundantes de documentos e biometria sempre que possível. A conclusão foi que o processo deve utilizar dados existentes, mas incluir uma tela para que o cliente possa editar informações caso necessário, garantindo que o fluxo seja fluido.
  - **Integração de Dados e Auditoria no Top-up**: Durante a discussão sobre a simplificação do top-up, os participantes alinharam que não é necessário replicar integralmente as informações de leads antigos, desde que os dados fundamentais estejam vinculados ao CPF do cliente no sistema central (MDM). Tatiana Nogueira e os demais concordaram em realizar um "check" na experiência atual para validar esses pontos.
  - **Fluxo de Comprovação de Renda**: Tatiana Nogueira sugeriu um novo modelo onde a renda presumida é utilizada para oferecer uma proposta inicial. O cliente só precisaria comprovar renda caso desejasse um valor superior ao ofertado. A equipe reconheceu que essa mudança exige ajustes no motor de políticas, já que o cálculo da renda passaria a ser integrado ao motor principal, em vez de ser externo.
  - **Orquestração de Políticas e Modelos Especializados**: A discussão final focou na necessidade de tornar o sistema de políticas mais modular. Foi decidido que a criação de módulos específicos (ex: apenas renda, apenas vistoria) permitirá que o orquestrador chame apenas a parte necessária da política, caso um cliente altere algum parâmetro, sem a necessidade de reprocessar toda a esteira de crédito. Essa abordagem visa aumentar a eficiência e permitir a adaptação a cenários complexos de exceção.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=u4q3LbgOAiA3fYBWW3rODxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis