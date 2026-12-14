# **ð Observações**  

 out. 27, 2026

## **Alinhamento Novo AE \[prodtech e design\]**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Lucas Satiro](mailto:lucas.satiro@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [~~rafaela.grochewski@creditas.com~~](mailto:rafaela.grochewski@creditas.com) [~~leonardo.sciola@creditas.com~~](mailto:leonardo.sciola@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com) [~~Carolina Gancev~~](mailto:carolina.gancev@creditas.com)

Anexos [Alinhamento Novo AE \[prodtech e design\]](https://calendar.google.com/calendar/event?eid=anNmZ21nMG9hZG9lNXM1NDhwNzBkYWZrNHNfMjAyNjEwMjdUMTMzMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - Alinhamento Novo AE \[prodtech e design\]](https://docs.google.com/document/d/1jHKGX2QiyQ43q8fQeR3cNvQki5Clp-hBNYJItagp1lU/edit)

  
  

### **Resumo**

Revisão de governança na Low Application e integração com o Zoho com foco na simplificação de processos  
  
**Governança da Low Application**  
Manutenção de uma camada de revisão para garantir governança. Separação de pacotes restrita ao time de componentes.  
  
**Integração com Zoho**  
Verificação de relatórios prévios no Zoho antes de desenvolver nova estrutura. Substituição estrutural adiada.  
  
**Edição de Dados**  
Alteração de e-mail feita diretamente no backoffice. Simplificação de edições pré-formalização acordada.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Necessidade de revalidação em alterações pós-formalização** Foi proposto que alterações de dados realizadas após a etapa de formalização obrigatoriamente passem por uma nova execução da etapa de formalização, aguardando alinhamento com a área de crédito.

  

## **Alinhada**

  - **Alocação de capacidade para edição de dados** Foi acordada a alocação de capacidade dos times de trust e contracts para priorizar e implementar funcionalidades de edição de dados como e-mail, telefone e garantia.
  - **Permissão de edição de e-mail pessoal** Ficou estabelecido que o e-mail pessoal do usuário será editável no backoffice, sendo marcado com uma classificação de não validado quando alterado pelo consultor.

  
  

### **Próximas etapas**

  - \[Ronaldo Dias\] Investigar Histórico Comercial: Verificar a disponibilidade de dados históricos na Zorro sobre consultores comerciais. Identificar fontes alternativas para rastrear responsáveis por leads.
  - \[Ronaldo Dias\] Estruturar Acompanhamento Comercial: Definir métricas e processos para registrar quantos clientes foram fechados por cada consultor. Garantir visibilidade das metas individuais.
  - \[Ronaldo Dias, Renan Santos\] Testar Exportação Zorro: Validar a capacidade de exportar relatórios históricos da Zorro. Avaliar a necessidade de replicação desses dados para a Application.
  - \[O grupo\] Exercício de Priorização: Priorizar demandas de edição de dados como troca de garantia, e-mail e telefone. Desenhar soluções de alto nível para essas funcionalidades.
  - \[Ronaldo Dias\] Agendar Reunião de Iniciativa: Agendar reunião para estruturar a iniciativa de edição de dados com a participação de Bruna, Adre e representantes de crédito.

  
  

### **Detalhes**

**Governança e Modificações na Low Application**: A discussão abordou o impacto de vários times realizando alterações na Low Application — englobando home, negociação, consignado, antecipação de salário e seguros —, o que gera dependências e riscos de gargalos operacionais. Ronaldo Dias argumentou que centralizar as revisões engessa o processo, mas dar liberdade total resulta em perda de governança. Aurelio Saraiva ponderou que a ferramenta não deveria receber tantas solicitações de modificação constantes e que aprovações de pull requests devem ser feitas por quem possui contexto, como Filipe no caso de home. Ficou alinhado que é necessário manter uma camada de revisão para garantir governança, separando pacotes cuja alteração seja restrita ao time de componentes centrais.

-----

**Histórico de Consultores Comerciais e Integração com o Zoho**: A equipe debateu a dificuldade de rastrear o histórico de consultores comerciais associados a um lead na ferramenta Zoho, pois a interface de programação de aplicações (API) do sistema retorna apenas o estado atual e não o histórico passado, inviabilizando o acompanhamento de metas comerciais baseadas em atendimento mensal. Aurelio Saraiva sugeriu a criação de um subrecurso na Low Application para persistir esse vínculo histórico por meio de logs. A decisão inicial foi verificar a existência de relatórios ou exportações prévias no Zoho ou em Autofim antes de desenvolver uma nova estrutura.

-----

**Perspectivas de Longo Prazo sobre o Zoho e Distribuição de Filas**: A equipe discutiu os custos e a dependência em relação à ferramenta Zoho para a distribuição de filas e gestão de histórico. Renan Santos indicou que os dados históricos podem ser extraídos por exportações manuais ou cruzamentos de bases de Autofim. Aurelio Saraiva defendeu que, a médio e longo prazo, a empresa deve abandonar o Zoho e implementar uma estrutura interna própria para distribuição de tarefas, reduzindo custos operacionais. A decisão acordada foi testar primeiramente a extração de dados exportados do Zoho para evitar impactos nos planos atuais, deixando a substituição estrutural para o futuro.

-----

**Alinhamentos sobre Processos de Autofim e Contatos de Apoio**: A conversa abordou a busca por pessoas colaboradoras com conhecimento sobre a integração e o uso de carteiras em Autofim para apoiar o rastreamento de dados. Ronaldo Dias e Renan Santos citaram nomes como Henrique, Ridec, Adrielle e Guilherme Santos para auxiliar no entendimento dos processos de formalização e planejamento. Ficou definido que a equipe buscará contato com Guilherme Santos e a área de formalização para esclarecer dúvidas sobre os fluxos.

-----

**Priorização de Melhorias em Edição de Dados**: Ronaldo Dias propôs alocar capacity dos squads de contracts e trust (contando com três pessoas em cada grupo) para acelerar a priorização de edições de dados como garantia, e-mail e telefone. Renan Santos levantou a possibilidade de usar senha de uso único (OTP) para validar alterações de e-mail, mas ponderou que isso poderia gerar conflitos com o e-mail de autenticação da conta. Aurelio Saraiva argumentou que o time de formalização precisa de agilidade para destravar fechamentos, sugerindo que a alteração de e-mail pessoal seja feita diretamente no backoffice e marcada como inserida por consultor, sem depender de fluxos complexos de autenticação. O grupo concordou em seguir essa linha simplificada para edições pré-formalização.

-----

**Agendamento de Reunião de Estruturação e Envolvimento de Risco e Fraude**: A equipe organizou um alinhamento para detalhar a execução da priorização dos dados com os squads técnicos. Ronaldo Dias recomendou cautela com possíveis exigências complexas que a área de risco e fraude possa introduzir ao lidar com alterações de dados sensíveis. Ficou agendada uma reunião para as 16:00 horas com a participação de Bruna, Adre, Tatiana Nogueira, Renan Santos e Ronaldo Dias para estruturar a iniciativa.

-----

**Regras e Cuidados na Edição Pós-Formalização**: A equipe debateu os riscos de permitir alterações irrestritas de dados e ofertas após a etapa de formalização. Renan Santos pontuou que, caso ocorram modificações cadastrais ou de ofertas pós-formalização, é imprescindível garantir que os dados passem novamente por uma nova validação e pela execução das etapas de formalização para mitigar riscos operacionais e de crédito.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=yBzWk-27gVLeeIDyWR5eDxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis