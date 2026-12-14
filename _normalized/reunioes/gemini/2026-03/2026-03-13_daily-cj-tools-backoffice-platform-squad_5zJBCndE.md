---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-03-13
datetime_madrid: "2026-03-13 15:23"
datetime_brt: "2026-03-13 11:23"
source: gemini-meet-notes
drive_id: 16LdOqc2LJjWYz8rm3vEgz9vHW0CTWKYFa3t5zJBCndE
drive_url: "https://docs.google.com/document/d/16LdOqc2LJjWYz8rm3vEgz9vHW0CTWKYFa3t5zJBCndE/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda]
absent: [Aurelio Saraiva, Tulio Coelho Lemos Freitas]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-03-13_daily-cj-tools-backoffice-platform-squad/gemini-5zJBCndE.md
raw_id: reu-2026-03-13-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Reunião de visão estratégica focada na transição para o CJ Tools baseado em IA, com discussões sobre MCPs e usabilidade da interface de linguagem natural, alinhando a arquitetura tecnológica e os impactos na força de trabalho.

**Visão Estratégica IA**
A visão de alto nível do CTO é que, até o final do ano, o CJ Tools opere com uma interface de linguagem natural, permitindo que os usuários solicitem detalhes de LAAP ou informações por meio de conversação. A Prova de Conceito de IA já está em andamento, alinhada com a evolução planejada para o CREIA.

**Implementação e Arquitetura MCP**
A implementação da IA exigirá que cada equipe de desenvolvimento crie MCPs (Mini Control Planes) para traduzir requisições entre a IA e as APIs, sendo essa a arquitetura estratégica para a Creditas. O objetivo final é ter o portal 100% focado em IA até o final de 2026, com potencial redução drástica no número de consultores que se tornariam supervisores da IA.

**Progresso e Estudo CREIA**
A equipe concluiu o refinamento técnico, criando subtarefas com base na divisão da interface e adicionando um *spike* para estudar o “brain” do CREIA. A prioridade imediata é o estudo de engenharia para conectar-se ao CREIA e conseguir enviar uma requisição e receber uma *string* de resposta, pois a documentação foi considerada clara.

## Detalhes

- **Boas-vindas e Contextualização do Nome**: Os participantes iniciaram a reunião com saudações, onde Andre Da Silva Cardoso mencionou o sobrenome de Eduardo Alves Leonardo. Eduardo Alves Leonardo explicou que seu pai sempre foi chamado pelo sobrenome nas empresas onde trabalhou, pois seu primeiro nome (José) é muito comum.
  - **Avisos e Próximos Passos do Portal de Operações**: Erika Miwa Takahama informou que estava trabalhando no \*layout\* e na interface do portal de busca de \*laps\* para o Auto Equity e que planeja marcar um horário na semana seguinte para apresentar o progresso à equipe. Andre Da Silva Cardoso confirmou que o projeto se concentrava na busca de \*laps\* e concordou com a proposta de Erika Miwa Takahama de apresentar o que já estava pronto.
  - **Visão Estratégica do CJ Tools e Implementação de IA**: Andre Da Silva Cardoso compartilhou detalhes de uma reunião recente com executivos, incluindo o vice-presidente de vendas e o novo CTO, sobre a visão do que o CJ Tools deve se tornar. A visão do CTO, Ricardo Forcano, é ter uma interface até o final do ano em que a interação seja 100% natural, onde os usuários possam pedir detalhes de LAAP ou informações de usuários por meio de linguagem natural. Andre Da Silva Cardoso destacou que a implementação da Prova de Conceito (PoC) de IA já está alinhada com a evolução esperada para o CREIA.
  - **Estratégia de Implementação e Uso de MCPs**: A equipe discutiu que a implementação da IA envolverá o uso de MCPs (Mini Control Planes), que atuarão como intermediários entre a IA e as APIs, traduzindo as requisições. Os MCPs serão responsabilidade de cada equipe de desenvolvimento, e Andre Da Silva Cardoso já está buscando formas de implementar o MCP de \*user and assets\* para entrega à IA. A visão de curto prazo para o CJ Tools é manter o desenvolvimento de ferramentas operacionais, mas sem \*overengineering\*, já que a solução de IA pode substituir essas ferramentas no final do ano.
  - **Importância do Questionamento e Colaboração da Equipe**: Andre Da Silva Cardoso pediu à equipe para sempre questioná-lo se acharem que uma abordagem não é a melhor opção, buscando a contribuição e o \*input\* de todos, já que eles estão mais familiarizados com a \*stack\* da Creditas. O objetivo final é que o portal esteja focado 100% em IA até o final de 2026.
  - **Impacto da IA na Estrutura de Consultores**: Uma meta organizacional mencionada por Andre Da Silva Cardoso é diminuir o número de consultores de 800 para no máximo 200, onde os consultores passariam a ser supervisores da IA. Ele classificou isso como algo positivo para a equipe, pois estariam à frente da tecnologia, mas prejudicial para os consultores que poderiam ser demitidos. Este contexto justifica a importância estratégica do time do CJ Tools, que será a interface humana para a IA.
  - **Recomendação de Estudo sobre IA e MCP**: Andre Da Silva Cardoso sugeriu que a equipe estude IA e MCPs, pois é algo que eles provavelmente usarão indiretamente através do CREIA e é importante entender o funcionamento interno. A equipe está bem posicionada na empresa e não precisará realizar projetos mirabolantes, como repetir o AutoFin para o AutoEcot.
  - **Discussão sobre Usabilidade da Interface de Linguagem Natural**: Kauan Takeda levantou preocupações sobre a usabilidade de apresentar dados estruturados por meio de \*chat\*, sugerindo que seria melhor manter a padronização visual com cards ou fichas. Andre Da Silva Cardoso concordou, afirmando que a ideia é usar \*cards\* para LAAP e usuários, mantendo um visual que possa ser reutilizado futuramente.
  - **Mecanismos de Permissão e Visualização de Dados**: A conversa sobre permissões indicou que a IA pode ajudar a resolver complexidades de acesso, mas, inicialmente, a permissão será binária (ver ou não ver). Os consultores de Customer Experience (CX) precisam visualizar os dados do usuário e do LAAP, mas as permissões de edição serão mais abrangentes por função (como Formalização) em vez de ponto a ponto para evitar a complexidade de gerenciar permissões em nível de campo de banco.
  - **Atualizações de Naionara Ramos De Maceda sobre Tarefas**: Naionara Ramos De Maceda relatou que está realizando testes em Auto e que tudo parece estar conforme no \*backoffice\*, enquanto compara os resultados com o MDO. Ela também está investigando problemas com o Zorro desde terça-feira e buscando melhorar os \*logs\* para um melhor entendimento dos erros, embora milagrosamente não tenha ocorrido nenhum erro no dia anterior.
  - **Atualizações de Kauan Takeda sobre Refinamento Técnico**: Kauan Takeda informou que eles realizaram um refinamento técnico para as tarefas após lerem a documentação, criando subtarefas com base na divisão de interface e \*cards\*. Eles adicionaram uma subtarefa para a barra de busca na página inicial e criaram uma história ou \*spike\* para estudar melhor o "brain", que faz parte do CREIA e engloba as ferramentas de \*Machine Learning Engineering\* (MLE) para a Creditas IA.
  - **Próximos Passos e Foco no Desenvolvimento da Conexão com a IA**: Andre Da Silva Cardoso concluiu que, embora a orientação esteja mais clara, o foco imediato deve ser o estudo de engenharia para conectar-se ao CREIA e trazer informações. Ele priorizou a capacidade de enviar algo para a IA e receber uma \*string\* de resposta, indicando que a implementação da interface será um passo mais fácil posteriormente. A documentação do CREIA foi elogiada por Kauan Takeda por estar bem organizada e de fácil entendimento.

## Próximos passos

- Erika Miwa Takahama agendará um horário na próxima semana para mostrar o layout da interface do portal de busca de LEPS.
  - Andre Da Silva Cardoso lerá os documentos que Kauan Takeda colocou para entender e apoiar na busca das pessoas, se necessário.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=xzYOn9gLL2O8JXnDLQwjDxIPOAIIigIgABgFCA&detailid=standa
