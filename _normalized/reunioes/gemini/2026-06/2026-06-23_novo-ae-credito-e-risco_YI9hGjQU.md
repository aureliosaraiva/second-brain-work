---
title: Novo AE - crédito e risco
date: 2026-06-23
datetime_madrid: "2026-06-23 21:09"
datetime_brt: "2026-06-23 16:09"
source: gemini-meet-notes
drive_id: 15DgIg7MB_MJRGYtRww44HzyRI6QpGUN7Ca_YI9hGjQU
drive_url: "https://docs.google.com/document/d/15DgIg7MB_MJRGYtRww44HzyRI6QpGUN7Ca_YI9hGjQU/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Aurelio Saraiva, Bruna Iosimura, Caio Quini, Celina Morales, Eduardo Maçan, Erika Miwa Takahama, Fernando Guimaraes De Andrade Ferreira Dos Santos, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Gustavo De Paschoa Nolasco De Castro, Leonardo Sciola, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Rafaela Grochewski, Raquel Freitas, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira]
absent: [Andre Sanches Baliulevicius, Eduardo Costa, Guilherme Malinski, Gustavo Bertolino, Luccas Speranzini, Luiz Miguel Marques, Renato Filippelli, Silvio Luiz Gualberto Junior, Vinicius Rodrigues, Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-23_novo-ae-credito-e-risco/gemini-YI9hGjQU.md
raw_id: reu-2026-06-23-novo-ae-credito-e-risco
---

# Novo AE - crédito e risco

## Resumo

A reunião definiu prazos para a modernização do TopUp e alinhou pendências críticas de precificação e integração.

**Modernização e cronograma TopUp**
A atualização da arquitetura foi definida para 6 de julho visando a implementação de novos perfis de clientes. A dependência técnica de fornecedores externos exigiu a renegociação de consultorias para manter a eficiência.

**Políticas de crédito integradas**
A nova esteira de TopUp adotará a identificação de elegibilidade via Pré-Qualificação para integrar contratos de Cédula de Crédito Bancário. A política de isenção de documentoscopia será restrita inicialmente ao fluxo de TopUp.

**Padronização de precificação técnica**
O motor de precificação foi estabelecido como a fonte soberana para garantir a consistência dos dados de saída e conformidade normativa. Ajustes nos limitadores de valor do empréstimo em relação ao valor do bem e no comprometimento de renda são obrigatórios para corrigir falhas na primeira concessão.

## Detalhes

- **Modernização da Arquitetura e Prazos do TopUp**: Tatiana Nogueira introduziu a pauta focada na modernização da arquitetura, estabelecendo o prazo final desta semana para concluir o desenvolvimento, visando focar em testes na semana seguinte. O objetivo é implementar novos perfis de clientes, como aqueles que necessitam de vistoria e comprovação de renda e residência, com a data definida de 6 de julho para entrada desses perfis.
  - **Progresso da Política de TopUp**: Tatiana Nogueira destacou que o tema da política de TopUp está avançando com o apoio de Rodrigo Silva de Carvalho, porém ainda há pendências de definição que precisam de celeridade para que o time possa avaliar se os dados são suficientes para o desenvolvimento.
  - **Dependência e Desenvolvimento de Drivers**: O time discutiu a dependência dos drivers desenvolvidos pela TransUnion, reconhecendo que houve atrasos e que é necessária uma força-tarefa para completar os resultados esperados. Flávio Costa Schechter mencionou uma renegociação com a TransUnion, que pode incluir horas de consultoria terceirizada úteis para o terceiro trimestre.
  - **Limitações do Produto Crivo**: Ronaldo Dias questionou a possibilidade de criar drivers genéricos para evitar a dependência do SLA de duas semanas da TransUnion. Miriam Komatsu explicou que o produto Crivo possui limitações técnicas estruturais que impedem a criação de soluções mais flexíveis, mantendo o prazo padrão de até 10 dias úteis para solicitações.
  - **Organização do Roteiro de Drivers**: Flávio Costa Schechter e Tatiana Nogueira concordaram sobre a necessidade de organizar melhor o roteiro de drivers e políticas para dar visibilidade ao time sobre o que está concluído ou em andamento. Gustavo De Paschoa Nolasco de Castro sugeriu trabalhar com produtos de dados e consumo de informações via base de dados, em vez de solicitações constantes, para aumentar a velocidade e o direcionamento.
  - **Política de Isenção para Documentoscopia**: Tatiana Nogueira abordou a necessidade de uma política de isenção para a documentoscopia, propondo pular a etapa para clientes com documentos válidos há menos de seis meses. Bruna Iosimura confirmou que a proposta está sendo estruturada para o TopUp e será apresentada para aprovação, visando o reaproveitamento de informações da base histórica.
  - **Escopo da Política de Isenção**: Bruna Iosimura esclareceu que, inicialmente, a política de isenção de documentoscopia será exclusiva para a jornada de TopUp, embora o interesse seja estendê-la para o crédito de primeira concessão (First Loan) no futuro, caso consigam aprovação interna.
  - **Documentação de Políticas e Outputs**: Gustavo De Paschoa Nolasco de Castro assumiu o compromisso de fornecer uma documentação mais completa sobre os outputs da política de TopUp, reconhecendo que a documentação anterior estava incompleta, e está trabalhando em paralelo para desbloquear o desenvolvimento.
  - **Esclarecimento sobre Débitos Veiculares**: Tatiana Nogueira e Gustavo De Paschoa Nolasco de Castro alinharam que a "política de débitos veiculares" mencionada pelo time na reunião diária é, na verdade, parte dos retornos (outputs) da política de contrato, não sendo uma política separada.
  - **Elegibilidade para a Nova Esteira de TopUp**: A discussão focou em como filtrar a elegibilidade de clientes que possuem Cédula de Crédito Bancário (CCB) Mãe para a nova arquitetura. Renan Santos explicou que existem quatro fontes de leads de TopUp (B2B, LDF, MDO e aplicativo) e que a centralização da identificação na Pré-Qualificação (PQ) é uma opção, embora varie conforme a experiência do cliente.
  - **Complexidade da Identificação na Pré-Qualificação**: O time debateu se a lógica de CCB Mãe deve ser verificada via Pré-Qualificação (PQ) ou via driver. Renan Santos alertou que a esteira antiga é flexível e que redirecionar leads para a nova arquitetura requer ajustes para evitar que casos incompatíveis sigam fluxos inadequados.
  - **Integração do Arranjo CCB Mãe**: Gustavo De Paschoa Nolasco de Castro e o time discutiram a possibilidade de usar um novo driver na etapa de Pré-Qualificação para identificar se o cliente faz parte do arranjo de CCB Mãe e, assim, direcioná-lo para a arquitetura nova. Foi definido que o time de Estruturação precisa alinhar esse desenho com Danilo e o time de Pré-Análise para cobrir toda a base.
  - **Cobrança de Tarifas (TAG vs. TC)**: Tatiana Nogueira discutiu a mudança da cobrança de Tarifa de Cadastro (TC) para Tarifa de Avaliação da Garantia (TAG) no TopUp. Marcelo Lucio Onofre Nogueira alertou para as regras de conformidade que impedem a cobrança de tarifa de cadastro se o cliente possuir contrato ativo com o mesmo banco nos últimos três meses.
  - **Limitações Normativas para Atualização de Tarifas**: Flávio Costa Schechter explicou que, embora a TAG tenha sido publicada no Banco Central em 16 de junho, existe uma carência de 30 dias, tornando a data de vigência efetiva a partir de 16 de julho, o que impacta o cronograma de implementação em 6 de julho.
  - **Problemas de Precificação e Perfil de Risco no First Loan**: Marcelo Lucio Onofre Nogueira apontou um risco significativo na estrutura de primeira concessão (First Loan) da nova arquitetura, que está utilizando tabelas de 2024 defasadas e não está aplicando os perfis de risco e limitadores corretamente.
  - **Impacto da Falta de Atualização**: Foi discutido que a falta de uso dos limitadores via motor está forçando o sistema a usar parâmetros de tabelões antigos, gerando divergências de taxas entre a esteira nova e a antiga, o que causa insatisfação nos clientes. Tatiana Nogueira solicitou que o time avalie o esforço para corrigir esses problemas, priorizando-os como risco e correção de falhas.
  - **Padrões de Saída da Política (LTV e Comprometimento de Renda)**: Marcelo Lucio Onofre Nogueira pontua que os outputs atuais da política não estão seguindo os padrões de limitadores estabelecidos, especificamente no que se refere ao máximo de LTV (Loan-to-Value) e ao máximo de comprometimento de renda. Gustavo De Paschoa Nolasco De Castro esclarece que será necessário migrar o output para o formato padrão "limiter" para garantir a conformidade. Marcelo Lucio Onofre Nogueira reforça que é essencial seguir o padrão definido na documentação para evitar que a unidade de negócio (BU) precise consumir informações duplicadas ou realizar ajustes manuais.
  - **Soberania do Motor nas Premissas de Dados**: Marcelo Lucio Onofre Nogueira enfatiza que o motor deve ser considerado soberano como fonte de dados, garantindo que o sistema de Pricing obtenha as informações diretamente dele, sem necessidade de manipulação adicional. Gustavo De Paschoa Nolasco De Castro se compromete a verificar a implementação dos limitadores de saída, reconhecendo que é necessário realizar testes para garantir que esses limitadores sejam devidamente respeitados.
  - **Reestruturação dos Outputs da Política**: Marcelo Lucio Onofre Nogueira expressa preocupação com os outputs atuais da política para reestruturação, os quais não atendem às necessidades ou expectativas identificadas, podendo comprometer o resultado. A equipe concorda na necessidade de analisar a estrutura atual sem interromper a esteira de "fimbol", com o objetivo de alinhar o retorno dos outputs para a reestruturação ao que é efetivamente demandado. Tatiana Nogueira encerra esta pauta confirmando o alinhamento de todos os participantes quanto à evolução das frentes de trabalho.
  - **Validação dos Testes de Precificação e Output de Taxa de Juros**: Gustavo De Paschoa Nolasco De Castro levanta a questão sobre os testes em produção relacionados à precificação. Marcelo Lucio Onofre Nogueira argumenta que testes são necessários, pois o fluxo de refinanciamento é consumido pela esteira de "fow" do núcleo, utilizando o novo formato de output "CR Experience". Marcelo Lucio Onofre Nogueira identifica que a planilha de retorno compartilhada por Gustavo De Paschoa Nolasco De Castro está omissa em relação à taxa de juros, que precisa obrigatoriamente retornar no output.
  - **Alinhamento sobre Plataformas de Decisão e Dados**: Gustavo De Paschoa Nolasco De Castro questiona o uso da informação de precificação, buscando esclarecimentos sobre a divergência no uso da plataforma. Marcelo Lucio Onofre Nogueira esclarece que existem duas plataformas operacionais, "CR Experience" e "Decision", e que o foco atual é a plataforma "Decision". É confirmado que a planilha de saída precisa incluir o campo de taxa de juros, e os participantes concordam em discutir os detalhes técnicos posteriormente.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=x3A7rAGGN0rtRdpgen5KDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
