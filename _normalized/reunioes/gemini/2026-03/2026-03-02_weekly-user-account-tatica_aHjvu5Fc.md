---
title: "[Weekly] - User Account tática"
date: 2026-03-02
datetime_madrid: "2026-03-02 14:28"
datetime_brt: "2026-03-02 10:28"
source: gemini-meet-notes
drive_id: 13W2q-9Wn5wGtXG1kEpd6JqlvtwySzYF2R7HaHjvu5Fc
drive_url: "https://docs.google.com/document/d/13W2q-9Wn5wGtXG1kEpd6JqlvtwySzYF2R7HaHjvu5Fc/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Daniely Luz Santos, Erika Miwa Takahama, Lucas Souza, Marcelo Rodrigues (Marcelinho), Rudolfo Borges Oliveira]
absent: [Eduardo Costa, Henrique Luiz Sousa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-02_weekly-user-account-tatica/gemini-aHjvu5Fc.md
raw_id: reu-2026-03-02-weekly-user-account-tatica
---

# [Weekly] - User Account tática

## Resumo

A reunião, com a participação de Rudolfo Borges Oliveira, Lucas Souza, Andre Da Silva Cardoso, Aurelio Saraiva e Erika Miwa Takahama, focou em mapear os requisitos para o componente *assets* do *Auto Equity* com a data de entrega prevista para 6 de abril, onde Aurelio Saraiva contextualizou que a V1 do *assets* é quase suficiente, mas requer ajustes e uma reunião com o time de *Auto Equity* para definir os campos necessários, sendo o maior desafio a "Vistoria". Andre Da Silva Cardoso e Rudolfo Borges Oliveira discutiram sobre a preferência por trabalho remoto e Aurelio Saraiva explicou que, devido à utilização da V0 por esteiras existentes, a V1 seria reservada para novos produtos, exceto o *Auto Fin*, e concordou com Rudolfo Borges Oliveira sobre a necessidade de permitir a edição (*patch*) de dados no *asset* que não sejam fornecidos pelo birô. Lucas Souza agendou um mapeamento de 30 minutos com o time de *Auto Equity* para o dia seguinte, às 11:30, mas Aurelio Saraiva priorizou o desenvolvimento de OTP e Pix sobre *assets* para o prazo inicial de 6 de abril, e ele e Rudolfo Borges Oliveira definiram que a alteração do e-mail/telefone no fluxo de OTP seria feita no ALF, sugerindo ainda a redução do escopo do OTP para focar inicialmente na validação de e-mail.

## Detalhes

- **Introdução e Contexto de Localização**: O encontro iniciou-se com conversas informais sobre a localização dos participantes, incluindo Rudolfo Borges Oliveira, que mencionou ter morado em São Paulo por cerca de quatro anos para trabalhar no PagSeguro, e depois regressou à sua cidade por necessidade pessoal. Lucas Souza notou que muitos colegas que trabalham em São Paulo acabam voltando para casa se têm a oportunidade.
  - **Preferência por Trabalho Remoto e a Experiência com Creditas**: Andre Da Silva Cardoso expressou uma forte preferência por trabalho remoto, indicando que negaria propostas que exijam mais trabalho presencial do que o solicitado pela Creditas. Eles relataram ter recusado uma proposta no Rio de Janeiro devido à exigência de três dias presenciais, citando os riscos de violência e assaltos, especialmente na Barra. Aurelio Saraiva, de forma mais leve, comentou que ir ao Rio aumentaria a "probabilidade de morrer".
  - **Desafios e Contextualização do Componente de Assets para Auto Equity**: Lucas Souza informou que Edu não participaria, e incluiu Marcelinho, embora este tivesse um conflito de horário. O objetivo da reunião passou a ser discutir o componente de \*assets\* para o \*Auto Equity\* a fim de mapear o trabalho necessário, entender as expectativas de entrega (com a data de 6 de abril), e avaliar a viabilidade dessa data devido a intervenções necessárias em autenticação e Pix. Rudolfo Borges Oliveira confirmou que Aurelio Saraiva era a pessoa mais indicada para contextualizar o tema de \*assets\* para a esteira de \*Auto Equity\*.
  - **Mapeamento de Requisitos e Visão Inicial de Assets (V1)**: Aurelio Saraiva indicou que ainda não há clareza sobre o que é exatamente esperado do \*Auto Equity\*, mas que a versão atual do componente (\*V1\*) é "quase que suficiente" para avançar, apesar de precisar de ajustes e criação de alguns campos. Eles acreditam que o maior ponto de complexidade é a "Vistoria". Aurelio Saraiva sugeriu que, antes de discutir internamente, é necessário agendar uma reunião com o time de \*Auto Equity\* para mapear os campos e o que é realmente preciso.
  - **Conexão e Adaptação dos Assets (V1) para Auto Equity**: Em resposta à dúvida sobre o uso da V1, Aurelio Saraiva esclareceu que não haverá necessidade de o time trabalhar na conexão com a V1. Eles afirmaram que o time será responsável apenas por criar o componente, e o time de \*Auto Equity\* será quem se conectará a ele, diferente do que foi feito em outras ocasiões. Aurelio Saraiva destacou que o ponto principal de dúvida não é o componente em si, mas sim os efeitos colaterais (\*side effects\*) em outras estruturas.
  - **Migração de Dados e Uso do Assets (V0)**: Lucas Souza perguntou se haveria migração de dados da V0 para V1, como ocorreu com o componente \*person\*, ao que Aurelio Saraiva respondeu que o processo de \*assets\* começará do zero, sendo "bem mais simples". Andre Da Silva Cardoso questionou se seria possível identificar quem ainda está usando a V0, e Aurelio Saraiva confirmou que as esteiras de \*Auto Equity\*, \*Auto Fin\*, e \*Home Equity\* ainda estão utilizando a V0. Aurelio Saraiva explicou que forçar a migração para V1 quebraria as esteiras atuais, sendo a V1 reservada para novos produtos, exceto para \*Auto Fin\*, que pode passar por um \*refactory\* em vez de ser refeito.
  - **Modelo By Operation e Flexibilidade dos Dados de Assets**: Rudolfo Borges Oliveira questionou o modelo de \*by operation\* da V1, onde o \*asset\* é criado consultando um birô ou política de crédito com base na placa ou Renavan. Aurelio Saraiva explicou que, embora o modelo \*by operation\* seja suficiente para criar a descrição do veículo, ele pode não fornecer todos os dados, como cor ou se o veículo usa gás natural, e, portanto, será necessário ter funcionalidades de \*update\* para a criação de dados adicionais. Rudolfo Borges Oliveira perguntou se seria necessário flexibilizar a V1, e Aurelio Saraiva concordou que se a informação não puder ser obtida por meio do birô, a edição (\*patch\*) da informação deve ser permitida.
  - **Necessidades Futuras de Backoffice e Permissões**: Erika Miwa Takahama perguntou sobre a necessidade de um \*backoffice\* para visualização e edição de \*assets\*, e Aurelio Saraiva confirmou que isso será necessário no futuro, mas não é um requisito para a primeira versão do \*Auto Equity\*. Andre Da Silva Cardoso adicionou que o \*backoffice\* de \*assets\* precisará de permissionamento, pois certas informações não poderão ser visualizadas por todos.
  - **Agendamento e Priorização de Entregas para Abril**: Lucas Souza agendou uma reunião de 30 minutos para o dia seguinte, às 11:30, para realizar o mapeamento inicial com o time de \*Auto Equity\*. Aurelio Saraiva sinalizou que os componentes de OTP (One-Time Password) e dados bancários são mais críticos do que \*assets\* para a primeira entrega de 6 de abril, pois são áreas totalmente novas para o time. Eles destacaram que os componentes de OTP e a documentoscopia de Pix precisam estar prontos na próxima semana (antes de 29/30 de março) para que o restante da esteira possa ser validado a tempo.
  - **Discussão do Fluxo de OTP e a Necessidade de Edição de Dados**: Rudolfo Borges Oliveira levantou dúvidas sobre o OTP, questionando se seria possível alterar os \*claims\* de OTP (como e-mail ou telefone) se a pessoa ainda não tivesse feito a validação, como ocorre no fluxo de Benefícios. Aurelio Saraiva confirmou que essa opção é importante, pois o e-mail ou telefone informados no \*Leadform\* podem ser inválidos ou incorretos, o que impediria a pessoa de receber o código de validação. Eles definiram que a alteração do e-mail/telefone será feita no ALF, que replicará a mudança para o \*person\* via evento.
  - **Integração do Componente OTP e Possível Redução de Escopo**: Aurelio Saraiva esclareceu que para o fluxo de OTP, não é necessário \*LAP\* ou \*person\*, apenas o CPF, pois o componente se comunica apenas com o ALF. Rudolfo Borges Oliveira e Aurelio Saraiva concordaram que o BFF da jornada deve fornecer o CPF para o componente de OTP. Aurelio Saraiva sugeriu uma possível redução de escopo para o OTP, propondo que a validação de telefone via OTP seja adiada para uma segunda entrega, focando inicialmente apenas na validação de e-mail. Lucas Souza perguntou se a validação de telefone poderia ser feita no momento da biometria, mas Erika Miwa Takahama e Aurelio Saraiva esclareceram que a biometria na nova arquitetura é apenas facial.
  - **Próximos Passos para o Refinamento do OTP**: Rudolfo Borges Oliveira confirmou que uma sessão de \*refining\* para OTP seria realizada. Aurelio Saraiva pediu que Maria Eduarda (Duda) e Mateus Ocolva, que têm contexto sobre o componente, sejam convidados para ajudar no refinamento e evitar suposições.

## Próximos passos

- Rudolfo Borges Oliveira fará o refinamento do componente de OTP à tarde, adaptando a nova estrutura, a entrada da LAP, a tela de alteração e convidando a Duda para participar.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=TZhPrqbPIme9EnkmYCVnDxITOAIIigIgABgFCA&detailid=standa
