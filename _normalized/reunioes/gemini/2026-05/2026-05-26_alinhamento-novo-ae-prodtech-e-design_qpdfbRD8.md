---
title: "Alinhamento Novo AE [prodtech e design]"
date: 2026-05-26
datetime_madrid: "2026-05-26 16:05"
datetime_brt: "2026-05-26 11:05"
source: gemini-meet-notes
drive_id: 1zVvORJ5sX7Z5CPGtIvPFR1r5ExGqyKOAxghqpdfbRD8
drive_url: "https://docs.google.com/document/d/1zVvORJ5sX7Z5CPGtIvPFR1r5ExGqyKOAxghqpdfbRD8/edit?usp=drivesdk&ouid=108913238464406425154"
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Erika Miwa Takahama, Gabriela Marques, Leonardo Sciola, Lucas Satiro, Rafaela Grochewski, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: [Raul Sobota]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-05-26_alinhamento-novo-ae-prodtech-e-design/gemini-qpdfbRD8.md
raw_id: reu-2026-05-26-alinhamento-novo-ae-prodtech-e-design
---

# Alinhamento Novo AE [prodtech e design]

## Resumo

Reunião de alinhamento estrutural, validação de componentes da hub e definição de prioridades técnicas em esteiras.

**Validação da Hub**
Decidido que o design do Figma será revisado para ajustar a exibição de dados e mensagens de erro.

**Prioridades do B2B**
Desenvolvimento focado via API devido aos dados de uso dos últimos 7 meses. O portal do parceiro foi definido como baixa prioridade.

**Análise de crédito**
Necessário ajustar o filtro de Índice de Qualidade para evitar processamento inadequado na nova esteira. O fluxo requer correção urgente nos motores.

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

## Detalhes

- **Organização da agenda**: Tatiana Nogueira e Rafaela Grochewski discutem o agendamento de uma reunião para a próxima semana, considerando o feriado e o retorno de Raul das férias, com a intenção de incluir outros membros relevantes na conversa.
  - **Validação da Hub e Refluxos**: Tatiana Nogueira levanta preocupações sobre a exposição excessiva de informações na nova proposta da hub feita por Raul, especificamente quanto a pontos de política e risco, como biometria não aprovada. Rafaela Grochewski argumenta que as mensagens de erro são provenientes do componente e não da implementação da equipe. Ficou decidido que Vittor Ribeiro revisará o Figma para validar o que pode ser exibido e Tatiana Nogueira incluirá Érica nas discussões para garantir o alinhamento das mensagens.
  - **Entrega de valor da Hub**: A equipe segmentou a entrega de valor da hub, sendo a primeira etapa o "Status da Proposta". Os status definidos são "Aguardando sua ação", "Em análise", "Validado" e "Disponível em breve". Tatiana Nogueira confirmará com Renato (desenvolvedor) se essa nomenclatura está correta e validará com Vittor Ribeiro até sexta-feira.
  - **Documentação de pesquisas**: Tatiana Nogueira solicita a documentação das pesquisas e resultados da hub para o Confluence. Rafaela Grochewski informa que o teste de usabilidade já está pronto e os dados do relatório mensal podem ser extraídos, devendo essa documentação ser finalizada após o retorno de Raul das férias.
  - **Apresentação de reuniões GT**: Lucas Satiro e Tatiana Nogueira alinham que as futuras reuniões do GT utilizarão os slides da árvore e do "fall". O slide da cascata será atualizado por Lucas Satiro para conter informações sobre isenções, podendo ser ocultado se não houver questionamentos específicos de Esperanzini.
  - **Isenções em vistoria**: Tatiana Nogueira discute a proposta de isenção de 81% no componente de vistoria. Uma reunião com o time de crédito e risco está agendada para o período da tarde para discutir mudanças na experiência do usuário e possíveis alterações nas esteiras de crédito.
  - **Roadmap de Popup**: Tatiana Nogueira está alinhando com Amanda a apresentação do roadmap de perfis e a explicação sobre o funil e isenções. Lucas Satiro confirma o alinhamento e aguarda a definição de pautas adicionais para a reunião.
  - **Escopo técnico B2B**: Ronaldo Dias detalha que, com base em dados dos últimos 7 meses, 97% dos contratos B2B são realizados via API, tornando este o perfil prioritário de desenvolvimento. O portal do parceiro possui baixa prioridade devido ao alto esforço de replicação do backoffice. Uma nova reunião será realizada na próxima semana para fechar questões técnicas levantadas em um "spike" recente.
  - **Filtro de IQ e análise de crédito**: Ronaldo Dias aponta uma falha no fluxo onde o IQ (Índice de Qualidade/Dívida) autodeclarado não está filtrando o público corretamente, levando clientes para a nova esteira quando deveriam ir para a antiga. A esteira nova não consulta a B3 precocemente devido ao custo, resultando em refluxos tardios caso uma dívida seja identificada. O consenso é focar a discussão da tarde em como garantir que a informação do IQ chegue corretamente aos motores para evitar o processamento inadequado.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Y8JdUnHZYveeCjZYzNADDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
