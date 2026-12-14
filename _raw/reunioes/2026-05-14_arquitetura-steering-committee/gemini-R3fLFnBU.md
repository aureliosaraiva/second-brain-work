# ð Observações  

 mai. 14, 2026

## Arquitetura: Steering Committee

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com) [~~Eduardo Costa~~](mailto:jose.costa@creditas.com) [~~Sergio Orugian Scudelari Telles~~](mailto:sergio.telles@creditas.com)

Anexos [Arquitetura: Steering Committee](https://calendar.google.com/calendar/event?eid=cGY3cW9xb2JsdTFlYmQ0dDgyMHY5bWhmb25fMjAyNjA1MTRUMTIwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Anotações do Gemini](https://docs.google.com/document/d/1IR2LC6aORzWQWWO0aVbpglLP1LLer_pfZYpT6_WAUw0/edit?usp=meet_tnfm_calendar) [Notes - Arquitetura: Steering Committee](https://docs.google.com/document/d/1kgzzLHDd0Xqew9mZtTX717NgFXRnRBOkLQfxZay_K8c/edit)

  
  

### Resumo

Revisão de processos operacionais e ferramentas com decisão focada na criação de painel interno de dados.  
  
**Logística e Planejamento Pessoal**  
Discussão sobre falhas na entrega de pacotes e alinhamento de períodos de férias e viagens dos membros.  
  
**Métricas e Ferramentas I\_A\_**  
Identificada inconsistência em dados de Pull Requests e limitações técnicas críticas no uso de ferramentas de I\_A\_.  
  
**Decisão sobre Dados Internos**  
Decisão aprovada para desenvolver uma solução interna própria que consolide dados para relatórios precisos e confiáveis.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Ana Lucia\] Email Code Climate: Enviar mensagem ao time Code Climate. Verificar volume incorreto de P requests por Dev.

  
  

### Detalhes

  - **Logística de Entrega**: Aurelio Saraiva e Ana Lucia discutiram sobre um pacote comprado via Mercado Livre que, apesar de constar como entregue, não foi localizado na residência. A pessoa participante observou que, embora o procedimento de portaria com códigos de acesso devesse facilitar o processo, a entrega não foi efetivada conforme o esperado, indicando a necessidade de revisão no protocolo de recebimento.
  - **Planejamento de Férias**: Renato Zannon informou ao grupo que o próximo período de férias será realizado em Monteverde, Minas Gerais, com início na semana seguinte, após tentativas de evitar a proximidade com o fechamento do cartão. Aurelio Saraiva compartilhou o plano de viagem para agosto, que inclui uma estadia em Florianópolis durante todo o mês, utilizando as sextas-feiras como dias de folga para aumentar a flexibilidade, e a pessoa mencionou que ainda existem outros dias de férias disponíveis para usufruto até julho.
  - **Projeto de Carteira Digital**: Ana Lucia relatou que um membro da equipe, João, está trabalhando no projeto da carteira digital e enfrentando desafios com a parte de login. A pessoa destacou a importância dessa experiência para o aprendizado técnico do integrante, apesar da complexidade inerente ao tipo de projeto com datas e prazos apertados.
  - **Métricas de Pull Request**: A equipe avaliou o volume de Pull Requests no período de maio a maio, observando um aumento de 232% e totalizando 23.169 registros baseados em dados do Code Climate. Contudo, a pessoa participante destacou inconsistências nesses números comparados às expectativas internas, especificamente no que diz respeito ao throughput por desenvolvedor, que permaneceu estável em 3,8. Houve um consenso de que o Code Climate apresenta limitações na identificação de códigos gerados por IA e que os dados precisam de auditoria.
  - **Limitações da Ferramenta Work**: O grupo discutiu dificuldades no uso da ferramenta de IA chamada Work, com Renato Zannon apontando que ela não funciona em ambientes Linux, apesar de a ferramenta virtualizar internamente esse sistema. Ana Lucia compartilhou frustrações sobre a incapacidade do sistema em editar arquivos de apresentação (PPT) de forma consistente sem gerar múltiplas versões desnecessárias, e os participantes concordaram na necessidade de investigar os comandos que estão causando essas falhas.
  - **Consolidação de Dados de Equipe**: Aurelio Saraiva propôs a democratização do acesso aos dados através da criação de um painel unificado, visando reduzir a dependência do Code Climate. A equipe discutiu o desafio de organizar as métricas por squad e tribo, observando que as planilhas de pessoas ("People") frequentemente apresentam erros. O consenso foi desenvolver uma solução interna que correlacione dados do catálogo e de ferramentas de gestão para garantir relatórios mais consistentes e confiáveis.
  - **Qualidade de Código e IA**: A equipe debateu o impacto da IA na qualidade do código e a mudança na filosofia de engenharia, onde a velocidade pode ser priorizada em detrimento da durabilidade do software. Aurelio Saraiva expressou preocupação de que a falta de padronização na estrutura de código permita que a IA gere arquiteturas inconsistentes. Renato Zannon adicionou que a IA frequentemente cria códigos excessivamente complexos ignorando bibliotecas ou frameworks existentes, sugerindo que o grupo deve implementar enforcement de padrões e utilizar a frequência de hotfixes como um indicador de qualidade.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ff0gvOV17XpfaP8r1t8LDxIQOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis