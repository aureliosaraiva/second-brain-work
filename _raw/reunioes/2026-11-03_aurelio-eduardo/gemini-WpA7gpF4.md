# **ð Observações**  

 nov. 3, 2026

## **Aurelio / Eduardo**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com)

Anexos [Aurelio / Eduardo](https://calendar.google.com/calendar/event?eid=MmlrdmZkdXVjaHA0dnI3M2tmZm4wb3ZvN2tfMjAyNjExMDNUMTIwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ)

  
  

### **Resumo**

Revisão de arquitetura e contratos e projetos discutidos via alinhamento estratégico.  
  
**Arquitetura e Contratos**  
Plano de arquitetura debatido para alinhamento. Contrato do ClickSign mantido com volume atual.  
  
**Ferramenta Zelador e Squads**  
Adoção do Zelador exigirá porta-voz por equipe. Squads do ecossistema residencial mantidos conforme apostas.  
  
**Infraestrutura e Parcerias**  
Desligamento do banco de dados de inteligência agendado. Parceria estagnada mantida sem novas ações.

  
  

### **Decisões**

## **Alinhada**

  - **Renovação da ClickSign mantendo volume atual** A renovação do contrato da ClickSign adotará o cenário de manutenção do volume atual de documentos, adiando a expansão de novos volumes.
  - **Atribuição de aplicações e revisões por squad** Cada aplicação pertencerá a um único squad com um proprietário de código associado, permitindo que squads adicionais atuem como revisores secundários.
  - **Adoção do Zelador estruturada por squad** A implementação do Zelador ocorrerá squad a squad, exigindo um porta-voz interno em cada equipe para acompanhar os processos diários.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Renovar contrato: Renovar o contrato da Click Sign nesta semana. Definir um plano de volume de documentos para alinhar a negociação conforme as necessidades atuais.
  - \[Eduardo Maçan\] Zelador PRs: Executar o envio de solicitações de mudança para o zelador. Comunicar a equipe sobre este status durante a reunião semanal ao vivo.
  - \[Eduardo Maçan\] Monitorar desligamento: Acompanhar o desligamento do banco de dados de BI da Minuto. Verificar se ocorrem impactos ou falhas em consultas após a remoção.
  - \[Aurelio Saraiva\] Alinhar Zelador: Contatar o Igor nesta semana para discutir a expansão e adoção do zelador. Alinhar a gestão do programa para garantir que a adoção avance.
  - \[Aurelio Saraiva\] Reestruturar aplicações: Finalizar a reestruturação da alocação das aplicações nesta semana. Obter clareza sobre o responsável pela aplicação para facilitar a gestão.
  - \[Aurelio Saraiva\] Revisar estrutura: Realizar uma reunião para apresentar o overview da estrutura de arquitetura. Alinhar as definições entre os times envolvidos.

  
  

### **Detalhes**

**Planejamento da Apresentação de Arquitetura para Ricardo**: Eduardo Maçan relatou que a equipe realizará uma reunião na semana seguinte para expor o plano de arquitetura para Ricardo, após um refinamento interno do conteúdo. Aurelio Saraiva apontou que não ocorreram novos encontros desde a última reunião e enfatizou a necessidade de alinhamento prévio para evitar divergências futuras, mencionando que Felipe estava avançando em um serviço com base no modelo atual. Eduardo Maçan definiu que faria uma revisão final antes de apresentar o plano publicamente no Fórum de Arquitetura (MFLE).

-----

**Renovação de Contrato e Análise de Custos do ClickSign**: Eduardo Maçan discutiu os problemas na renovação do contrato com a ClickSign, visto que o crescimento esperado com a CCB mãe e reassinaturas de benefícios não se concretizou. Mazuk conduziu conversas com Sérgio e Ricardo nas quais a DocuSign foi definida como um fornecedor atrativo, o que impacta a negociação com a ClickSign, tornando-a mais custosa caso o volume seja reduzido. O consumo atual é de aproximadamente 137.000 a 140.000 documentos mensais, representando cerca de R$ 150.000 por mês (um pouco mais de R$ 1 por documento). A cobrança ocorre por envelope e não por número individual de documentos, permitindo múltiplos arquivos em um mesmo link de assinatura pelo mesmo preço. Como consenso, Eduardo Maçan recomendou manter o volume atual e avaliar adições no primeiro trimestre de 2027.

-----

**Status de Adoção da Ferramenta Zelador**: Aurelio Saraiva informou que o projeto "Zelador" ainda não possui novas evoluções e que a adoção pelos times depende de Igor, havendo 68 repositórios mapeados, mas com baixa atividade nos pull requests pendentes. Eduardo Maçan e Aurelio Saraiva debateram que a reestruturação da alocação de aplicações trará maior clareza sobre a propriedade dos sistemas. Aurelio Saraiva defendeu como consenso que o sucesso do Zelador exige que cada equipe designe um porta-voz responsável por acompanhar o progresso, revisar e mesclar os pull requests no dia a dia.

-----

**Estrutura de Squads e Permissões para Revisão de Código no Ecossistema Residencial**: Thiago Y. propôs a criação de um time unificado para o ecossistema residencial (Home Ecosystem), mas Eduardo Maçan preferiu preservar a coerência com as apostas (bets) existentes, como rentals, home fin e home equity. Aurelio Saraiva esclareceu que cada aplicação pertence a um único squad com um revisor principal (code owner), mas é viável configurar squads adicionais para auxiliar na revisão de qualidade sem assumir a propriedade técnica. Adicionalmente, profissionais seniores (principals), gerentes e especialistas (staff engineers) possuem permissões hierárquicas na tribo para aprovar pull requests de qualquer squad, prevenindo gargalos em equipes enxutas.

-----

**Logística de Emissão de Passaporte de Aurelio Saraiva**: Aurelio Saraiva comentou sobre a pendência na regularização do passaporte e a intenção de solicitar um documento de emergência em dezembro, embora exista incerteza quanto ao prazo de atendimento. Eduardo Maçan e Aurelio Saraiva conversaram sobre as restrições logísticas de trânsito entre a Europa e o Brasil, destacando que os passaportes são emitidos centralmente em Brasília e remetidos à Espanha, exceto em situações emergenciais tratadas pelo consulado.

-----

**Desligamento do Banco de Dados de Business Intelligence da Minuto**: Eduardo Maçan anunciou o encerramento do banco de dados de Business Intelligence (BI) da Minuto, agendado para a terça-feira após a validação das novas ferramentas de dados e autorização concedida na sexta-feira. A escolha do dia teve a intenção de evitar impactos durante o feriado prolongado. Eduardo Maçan e Aurelio Saraiva rememoraram a origem histórica dessa instância como um clone do banco de produção para mitigar a lentidão em consultas complexas, levantando a hipótese de que alguma dependência legada possa ser afetada pelo desligamento.

-----

**Status da Parceria com a Galgo**: Eduardo Maçan manifestou preocupação com o andamento da parceria com a Galgo, tratada anteriormente no offsite com Carlos, que permanece estagnada sem novos posicionamentos, apesar do prazo fixado para dezembro. Diante do cenário, Aurelio Saraiva sugeriu manter a inércia do assunto para evitar o foco em demandas desnecessárias e prevenir sobrecargas decorrentes de proatividade excessiva.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=3ukbCivdRgDLVaDf-sKuDxIYOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis