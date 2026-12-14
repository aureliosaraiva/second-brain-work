# ð Observações  

 mai. 7, 2026

## EnR-Checkpoint-Roadmap e dúvidas

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [Fabio Zveibil](mailto:fabio.zveibil@creditas.com.br) [Ana Lucia](mailto:ana.lucia@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Andre Zandona](mailto:andre.zandona@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Jean Meira](mailto:jean.meira@creditas.com) [Jovana Caetano](mailto:jovana.peres@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Leonardo Sciola](mailto:leonardo.sciola@creditas.com) [~~Marcos Masuchi~~](mailto:marcos.masuchi@creditas.com)

Anexos [EnR-Checkpoint-Roadmap e dúvidas](https://calendar.google.com/calendar/event?eid=MDY1cmoxY240YTE4ZWJhamI3NnByOTJuNG5fMjAyNjA1MDVUMTQwMDAwWiBhbWFuZGEuY2FzdGFuaGVpcmFAY3JlZGl0YXMuY29t)

  
  

### Resumo

Reunião de alinhamento revisou prioridades do programa focando na migração da arquitetura CCB mãe e cronogramas.  
  
**Alinhamento e revisão entregáveis**  
A equipe revisou entregáveis do Q2 e conceitos do perfil ouro para refinanciamento. Decidiu-se priorizar novos clientes first loan que já utilizam a estrutura CCB mãe para top-up.  
  
**Priorização e estratégia CCB**  
A inversão de prioridade visa permitir que clientes novos façam top-up via aditivos na nova estrutura. Isso evita problemas de incapacidade de top-up em uma base crescente de novos clientes.  
  
**Funcionalidades e testes futuros**  
Discutiu-se a inclusão da escolha de data de vencimento na originação para evitar fricção. A equipe agendará uma sessão técnica para estressar o componente de propostas e cálculos.

  
  

### Próximas etapas

  - \[Fabio Margulies\] Recrutar Cobaia: Recrutar Gabriela Marques como voluntária para os testes do cartão de crédito.
  - \[Amanda Martins Castanheira\] Acompanhar Teste: Acompanhar o teste de alteração de data de vencimento para checar a funcionalidade.
  - \[Amanda Martins Castanheira\] Atualizar Gui: Atualizar Gui sobre a mudança para a estrutura aditiva. Informar sobre o uso de múltiplos templates no componente Contracts.
  - \[Amanda Martins Castanheira\] Revisitar Prioridade: Anotar a necessidade de revisar a prioridade da funcionalidade de mudança de data de vencimento. Analisar a priorização entre originação e portfólio.
  - \[Eduardo Costa\] Rodar Simulações: Escrever cenários de teste para o componente Proposal e rodar as simulações necessárias. Coletar e analisar os resultados obtidos.
  - \[Gabriela Marques\] Atualizar Cronograma: Revisitar o cronograma do programa para incorporar as mudanças discutidas. Apresentar a versão atualizada no próximo checkpoint.

  
  

### Detalhes

  - **Alinhamento Inicial e Contratos**: Rodrigo Silva De Carvalho informou que Zonato iniciará as atividades hoje e já foi adicionado à agenda. Fabio Margulies mencionou que o contrato para a IBT será enviado para assinatura, e Rodrigo Silva De Carvalho destacou a necessidade de discutir como abordar os fundos para a pequena implementação dos CNPJs. Embora a IBT dependa da resolução dessa questão, Fabio Margulies acredita que o tempo adicional de três meses oferece tranquilidade, apesar de aguardar a estimativa de custo.
  - **Aguardando Lucas e Necessidade de Cobaias**: Amanda Martins Castanheira informou que Lucas levaria cerca de cinco minutos para se juntar à reunião, sugerindo aguardar um pouco. Fabio Margulies solicitou mais uma "cobaia" para o teste do cartão de crédito, e Gabriela Marques confirmou que a equipe precisa muito disso.
  - **Revisão de Entregáveis do Q2**: Amanda Martins Castanheira iniciou uma revisão do programa, compartilhando a tela para atualizar sobre a visão e entregáveis. As atividades do Q2 incluem trabalhar em arquitetura fundacional e no caso de \*top-up/upsell\* para \*auto equity\*.
  - **Detalhes do Perfil Ouro e Refinanciamento**: O perfil "ouro" definido para a visão inicial inclui \*top-up\* para veículo sem débitos, DUT atualizado, sem necessidade de comprovação de renda/residência, sem garantidor e sem vistoria. O refinanciamento, o primeiro \*milestone\*, envolve a criação da CCB mãe, o que significa um novo contrato e refinanciamento.
  - **Esclarecimento sobre a Migração para CCB Mãe**: Gabriela Marques questionou o conceito de refinanciamento, e Amanda Martins Castanheira esclareceu que ele envolve a criação da CCB mãe e um novo contrato para clientes que solicitarem \*top-up/upsell\* na jornada \*auto equity\*. Essa migração inicial será para clientes do perfil ouro com veículos sem débito.
  - **Cronograma e Diferenciação de Clientes**: O primeiro \*milestone\* está planejado para junho, mas a data será confirmada. Clientes \*first loan\* que já possuem a estrutura CCB mãe não precisariam de migração ao solicitar \*top-up/upsell\*; nesses casos, as operações "filhotes" sairiam normalmente, o que se enquadraria na segunda entrega.
  - **Discussão sobre Priorização de Entregas (Legado vs. Novos Clientes)**: Eduardo Costa explicou que a prioridade inicial era a base de clientes existente (legado), que não possui CCB mãe/filhote, visando atingir um público maior para facilitar testes. A operação de refinanciamento para essa base implica quitar o contrato atual e gerar a CCB filhote, enquanto clientes novos (\*first loan\* com CCB mãe/filhote) não teriam a opção de \*top-up/upsell\* até a segunda entrega.
  - **Impacto na Originação e Inversão da Prioridade**: Gabriela Marques expressou preocupação com a originação, pois clientes \*first loan\* com CCB mãe (perfil ouro) não poderiam pegar \*top-up\*, mesmo sendo um público crescente. Sugeriu inverter a prioridade para permitir que clientes já na estrutura CCB mãe peguem \*top-up\* via aditivos, e só depois fazer a migração do legado, visto que a originação dos clientes legados segue normalmente, mesmo fora do novo arranjo.
  - **\*\*Argumentos para Acelerar a CCB Mãe e \*First Loan\*\*\***: Luccas Speranzini concordou com a inversão, a menos que houvesse um forte argumento de arquitetura para a sequência proposta. O incentivo de negócio é gerar a CCB mãe o mais rápido possível para todo o legado e novos clientes, mantendo a capacidade de CCB filhote.
  - **Impacto da Mudança de Prioridade na Arquitetura**: Eduardo Costa afirmou que este é um bom momento para discutir a mudança de prioridade, pois a base em construção será usada para ambos os perfis, e a mudança não alteraria significativamente o planejamento. O tempo para a segunda entrega seria menor, mas as datas ainda não estão fechadas.
  - **\*\*Cronograma do \*First Loan\* e Risco de Não Conseguir \*Top-up\*\*\***: Gabriela Marques estimou que em um mês e meio todos os novos empréstimos (\*first loan\*), não apenas o perfil ouro, estarão na estrutura CCB mãe. Luccas Speranzini alertou que, se 100% do \*first loan\* estiver rodando no novo arranjo em um mês e meio, a incapacidade de fazer \*top-up\* se torna um problema gigantesco.
  - **Migração do Legado e Incentivos de Negócio**: Luccas Speranzini reforçou que a migração do legado para o novo arranjo só deve ocorrer via \*top-up\*. Ele argumentou que é melhor priorizar o \*first loan\*, que tem alta chance de fazer \*top-up\* nos primeiros meses, do que priorizar o legado, que tem chance menor de \*re-top\*.
  - **Vantagens de Migrar o Legado para o Novo Contrato**: Fabio Zveibil questionou se há benefícios em migrar clientes do legado para o novo contrato sem que eles queiram um \*top-up\*, além da facilidade de oferecer o cartão. Concluiu-se que migrar sem um motivo, como a solicitação de \*top-up\* ou a oferta de um benefício como o cartão, não faz sentido para o cliente.
  - **Complexidade do Desenvolvimento para CCB Filhote**: Luccas Speranzini questionou o desenvolvimento necessário para permitir o aditivo de CCB filhote para clientes \*first loan\* que já nascerão com CCB mãe. Gabriela Marques explicou que o componente \*Contracts\* é novo, atualmente só suporta perfil ouro (contratos simples) e não conhece todos os perfis.
  - **\*\*Estrutura de \*Top-up\* e Componente \*Contracts\*\*\***: A esteira de \*top-up\* de \*auto equity\* é mais manual e apartada da esteira \*first loan\*, e a nova arquitetura exige que as esteiras sejam unificadas para chamar o componente \*Contracts\*. Isso também envolve a necessidade de agrupar todos os contratos do cliente sob a mesma CCB mãe (\*low group\*).
  - **CCB Filhote e Jornada de Autosserviço**: Eduardo Costa esclareceu que, ao inverter as prioridades e focar no \*top-up\* para clientes já na CCB mãe (segundo \*milestone\*), esse \*top-up\* seria na nova arquitetura, em jornada de autosserviço, com as novas telas. Essa operação envolveria a geração de um segundo contrato filhote.
  - **Revisão de Restrições para Aditivos**: Fabio Zveibil e Luccas Speranzini apontaram que, no modelo de aditivo (CCB filhote), não há mais a necessidade de atualização do DUT. A restrição de veículo sem débitos também foi discutida, sendo atualmente um parâmetro que pode levar a uma análise manual no \*first loan\*, mas que pode ser flexibilizado por risco no novo \*top-up\*.
  - **Revisão do Perfil Ouro para Aditivos**: Gabriela Marques sugeriu que o segundo \*milestone\* não deve se restringir ao perfil ouro, pois até o final de junho muitos perfis estarão na estrutura CCB mãe. Amanda Martins Castanheira concordou que, com a mudança para aditivo em vez de refinanciamento, o perfil-alvo deve ser revisitado.
  - **Extensão do Escopo (Troca de Data de Vencimento)**: A troca de data de vencimento está sendo testada inicialmente para clientes que nasceram no novo formato, e se funcionar, funcionará para clientes do legado que migrarem via \*top-up\*. Fabio Zveibil sugeriu usar a funcionalidade de troca de data de vencimento no legado para migrar o cliente suavemente para o novo contrato (CCB mãe), aproveitando o alto volume de pedidos.
  - **Custos Envolvidos na Migração Suave**: Aurélio Saraiva e Fabio Zveibil discutiram se haveria custos para o cliente na reestruturação e migração de contrato via troca de data de vencimento. Concluiu-se que na maioria dos estados a atualização do DUT não é mais necessária, o que elimina a maior parte do custo.
  - **Bloqueios e Próximos Passos**: Amanda Martins Castanheira indicou que a definição de políticas (PQ e análise de risco) continua sendo um bloqueador crítico. A equipe passará por mudanças, com a adição de duas novas pessoas e a saída de Vini Vilar da Creditas.
  - **Escolha da Data de Vencimento na Originação**: Luccas Speranzini sugeriu priorizar a escolha da data de vencimento na originação (\*first loan\*) para o novo arranjo, em vez de apenas no pós-originação, para evitar fricção e a necessidade de reestruturação futura. Gabriela Marques concordou que isso deveria estar na originação e deve ser incluído na revisão do \*roadmap\*.
  - **Sessão de Trabalho para Estressar o Componente Proposal**: Fabio Zveibil propôs uma sessão de trabalho para testar o componente \*Proposal\* (atualmente chamado \*Proposal\*) e entender como ele reage a diferentes cenários de empréstimo (alteração de data de vencimento, valor de parcela, prazo). Eduardo Costa explicou que os cálculos são feitos pelo \*Pricing\* e que testes isolados podem ser combinados.
  - **Conclusão e Próxima Revisão**: A equipe tem bastante trabalho para fazer, incluindo a revisão do cronograma e a atualização das prioridades . O cronograma atualizado será apresentado no próximo \*checkpoint\* .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=utx5Ojle2yUrSEbxds0SDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis