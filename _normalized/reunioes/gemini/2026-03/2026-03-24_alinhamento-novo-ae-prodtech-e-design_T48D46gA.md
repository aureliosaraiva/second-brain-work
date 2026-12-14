---
title: "Alinhamento Novo AE [prodtech e design]"
date: 2026-03-24
datetime_madrid: "2026-03-24 15:23"
datetime_brt: "2026-03-24 11:23"
source: gemini-meet-notes
drive_id: 1lFG2zOr91IYbw9_y5SrmoiCNoBrjbsAKkH1T48D46gA
drive_url: "https://docs.google.com/document/d/1lFG2zOr91IYbw9_y5SrmoiCNoBrjbsAKkH1T48D46gA/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Gabriela Marques, Leonardo Sciola, Lucas Satiro, Rafaela Grochewski, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: [Raul Sobota]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-24_alinhamento-novo-ae-prodtech-e-design/gemini-T48D46gA.md
raw_id: reu-2026-03-24-alinhamento-novo-ae-prodtech-e-design
---

# Alinhamento Novo AE [prodtech e design]

## Resumo

O encontro debateu a plataformização do sistema Auto AC Loans versus Bacen Alfas e o escopo do MVP, decidindo descartar os contratos em caso de refluxo, exigindo um mapeamento detalhado para futuras versões.

**Plataformização e Reutilização de Sistemas**
A discussão sobre plataformização confirmou que o novo sistema, Auto AC Loans, é tecnicamente plataformizado para Auto. Foi decidido que o Bacen Alfas, embora não seja uma plataforma para uso geral, será temporariamente gerenciado pelo Auto AC Loans, adiando sua adequação para reutilização em outras BUs.

**Escopo MVP e Tela de Oferta**
O Bacen Alfas teve que ser trazido de volta ao escopo do MVP para análise de crédito, e a tela de oferta será implementada na V1 replicando a esteira atual. A versão 1 criará a estrutura básica, e as futuras versões serão independentes por componente.

**Refluxo e Ações Mitigadoras**
Foi decidido que o MVP descartará qualquer contrato que apresente refluxo, erro ou grayzone. A prioridade futura é aumentar o público e desenvolver o autosserviço para tratar refluxos automaticamente, mapeando todos os casos de uso para o planejamento do Q2.

## Detalhes

- **Introdução e Agendamento da Reunião**: Rafaela Grochewski e Tatiana Nogueira iniciaram a reunião com um ligeiro atraso, aguardando a entrada de outros participantes. Renan Santos observou que a reunião foi pulada algumas vezes, o que poderia levar à baixa participação, sugerindo que começassem a discutir entre si.
  - **Pautas Sugeridas por Tatiana Nogueira**: Tatiana Nogueira propôs duas pautas principais, caso outros não entrassem: mapear o que seria ou não "plataformizado" e discutir com Rafaela Grochewski a parte de design das próximas entregas de valor. A discussão com Rafaela Grochewski focaria em entender o ganho de negócio e o progresso feito durante as férias de Tatiana Nogueira, incluindo a questão do "refluxo".
  - **Discussão sobre Plataformização (Primeiro Ponto)**: O primeiro ponto, sobre a plataformização, era uma preocupação de Tatiana Nogueira para garantir que, se questionados, pudessem dar visibilidade sobre o que estava plataformizado e o que não estava, especialmente para Gabi e Maçã. Renan Santos esclareceu que, na prática, tudo estava plataformizado no novo sistema (BU), que ele chamou de "BU" por ser de responsabilidade dela, e não pela localização da plataforma.
  - **Detalhes da Plataformização e o Caso Auto AC Loans**: Renan Santos detalhou que o novo sistema, o Auto AC Loans, é uma aplicação nova e específica da plataforma da BU de Auto que gerenciará regras de política. Embora tecnicamente plataformizado, a preocupação era que o sistema seria duplicado para Home e outros produtos, pois o nome do projeto estava relacionado exclusivamente a Auto. Renan Santos concordou com Aurélio que a duplicação não era uma preocupação no momento.
  - **Discussão sobre o Componente Bacen Alfas**: Tatiana Nogueira usou o Bacen Alfas como um exemplo de algo que, entre muitas aspas, não estava plataformizado, questionando se deveria funcionar como um componente. Renan Santos confirmou que o Bacen Alfas é um serviço à parte, usado por mais de um produto e que, embora não seja uma plataforma para uso geral, ele já funciona. A ideia era adaptá-lo para ser reutilizado por outras BUs, mas isso daria muito trabalho, levando à decisão de seguir com o Auto AC Loans para gerenciar o Bacen Alfs temporariamente.
  - **Preocupação com a Estrutura Futura do Bacen Alfas**: Tatiana Nogueira expressou a opinião de que o Bacen Alfas deveria nascer disponível para as outras BUs, e Renan Santos reconheceu que, no futuro, ele deveria funcionar para Home e outros produtos, pois trata de dados pessoais, independentemente do produto. O Bacen Alfas é um sistema mais antigo que hoje registra a autorização do cliente para consulta de dados do Bacen, sendo sua adequação para plataformização uma preocupação futura e que ainda estava sem um dono definido.
  - **Elegibilidade, Pricing e Dados Adicionais**: Renan Santos mencionou que as etapas de Elegibilidade, que envolvem quatro políticas, não seriam plataformizadas inicialmente, mas o que é consultado continuará sendo. O Pricing e reestruturação, no futuro, serão plataformizados, e dados adicionais, que estava em dúvida, foi decidido ser responsabilidade do time de User in Assets, pois a tela trata de dados pessoais.
  - **Retorno da Necessidade do Bacen Alfas no MVP**: Lucas Satiro questionou se o Bacen Alfas havia sido retirado do MVP, mas Renan Santos esclareceu que eles precisam dele para a análise de crédito, pois a consulta de dados do Bacen exige a autorização, e ele teve que ser trazido de volta ao escopo.
  - **Implementação da Tela de Oferta no MVP**: Renan Santos informou que a tela de oferta no MVP será implementada de forma visual e de integração exatamente igual à esteira atual, usando os mesmos recursos. Essa abordagem é necessária para atender ao prazo e porque a nova integração criada para Benefícios é limitada e não oferece a experiência de tela atual de Auto, não sendo os novos recursos para a tela de oferta tão importantes para o MVP.
  - **Limitações da Oferta no MVP e Regras de Parcelamento**: Um exemplo de recurso que não estará disponível é a capacidade de definir prazos mínimo e máximo para o cliente, que existe em Benefícios. Além disso, a integração atual do Price tem uma limitação de parcelamento que pula de seis em seis (18, 24, 30, 36, até 60), e a equipe não sabe se essa regra é legal, obrigatória ou apenas um padrão antigo. A regra atual de Auto será mantida na V1.
  - **Independência das Próximas Versões (V2 em Diante)**: Renan Santos explicou que a V1 criará a "casca" e as próximas versões serão independentes por componente, permitindo que Offer ou Contrato façam melhorias sem depender dos outros. Isso levará a \*roadmaps\* separados, e pode não haver uma V2 fechada com escopo definido, mas pode dificultar a repassagem de datas futuras (\*milestones\*).
  - **Preocupação com Refluxo na Etapa de Contrato**: Lucas Satiro expressou preocupação com o refluxo na etapa de contrato do MVP, especialmente porque, em caso de erro ou grayzone, o contrato seria descartado, e o lead já estaria assinando o contrato. Renan Santos confirmou que o plano é descartar qualquer refluxo, erro ou \*grayzone\* no MVP, pois o tratamento de refluxos depende de ação humana e de um sistema que ainda não será desenvolvido.
  - **Ações para Mitigar Perdas e a Discussão sobre Refluxo**: Tatiana Nogueira sugeriu que Lucas Satiro apresentasse, na próxima reunião de sexta-feira, os 6% de leads para o primeiro \*milestone\* e a possível perda financeira (estimada em cerca de 1 milhão) causada pelo descarte dos contratos devido a refluxos. O grupo concordou que a estrutura de autosserviço para evitar ou tratar refluxos de forma automática seria uma próxima entrega de valor para as futuras versões.
  - **Discussão sobre o Posicionamento do Contrato na Jornada**: Rafaela Grochewski e Tatiana Nogueira discutiram a ideia de posicionar o contrato em diferentes partes da jornada para evitar refluxos, como sugerido por Lucas Satiro e SB. Renan Santos esclareceu que adiantar a assinatura do contrato é "muito futuro" devido às dependências, como a análise de crédito para a oferta e os dados de Pix e Patrimônio que precisam ser coletados antes de gerar o contrato assinável.
  - **Priorização e Mapeamento de Requisitos para o Futuro**: Renan Santos enfatizou que a prioridade atual não é mover o contrato, mas sim aumentar o público e tratar os refluxos, sem depender de atuação humana. Ele solicitou que Product e Design ajudem a mapear e alinhar as expectativas da área de negócio, levantando os casos de uso (\*cases\*) e requisitos que eles esperam para a esteira nova, como o recálculo da oferta.
  - **Complexidade da Oferta e Refluxo na Interface vs. Back-Office**: Renan Santos e Rafaela Grochewski reforçaram que a simplificação de cálculos de oferta para adiantar o contrato não é simples, pois depende de informações cruciais como análise de crédito e comprometimento de renda. Rafaela Grochewski observou que, embora a interface possa facilmente oferecer uma nova oportunidade em caso de refluxo, o back-office precisa resolver o problema subjacente, que é muito mais complexo.
  - **Próximos Passos: Mapeamento Detalhado de Refluxos**: O grupo concordou que o próximo passo crucial é realizar um \*discovery\* detalhado: mapear os motivos de refluxo para cada etapa (como contrato e documentos), entender quais dependem de ação humana e quais o cliente pode resolver por conta própria na experiência (autosserviço), para que as entregas do Q2 possam ser definidas.
  - **Impacto da Independência dos Roadmaps no Q2**: Renan Santos mencionou que, com \*roadmaps\* independentes por componente e o planejamento do Q2 (PI Planning) se aproximando, é vital ter esse mapeamento de refluxos e requisitos adiantado. As primeiras frentes a se beneficiar desse mapeamento serão Renda e Residência, previstas para o Q2.

## Próximos passos

- Tatiana Nogueira e Rafaela Grochewski irão mergulhar em como evitar refluxo na experiência e, se não for possível, o que precisa ser feito para possibilitar o autoserviço para refluxo nas próximas entregas de valor.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Nyt4YaZnZPHf3vRvjWOqDxIWOAIIigIgABgFCA&detailid=standa
