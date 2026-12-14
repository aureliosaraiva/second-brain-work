# **ð Observações**  

 nov. 24, 2026

## **Comitê ProdTech Leadership**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) <pedro.freitas@creditas.com.br> <carolina.gancev@creditas.com> [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [CWM Bot](mailto:cwm-bot@creditas.com) [~~Nubia Basso~~](mailto:nubia.basso@creditas.com)

Anexos [Comitê ProdTech Leadership](https://calendar.google.com/calendar/event?eid=b3Nic2hxZGVoZjhvMGViZTRxbW9pcjVxdWlfMjAyNjExMjRUMTgwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

Registros da reunião [Anotações do Gemini (Espanhol)](https://docs.google.com/document/d/1s8lVDim1bCGo6Yqrx8D677tNgCN5OR0oBZfu7AUIK_U/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Abordagens excessivas e atraso no home equity e melhorias no Redshift  
  
**Atraso no Home Equity**  
Programa de arquitetura de home equity sofreu atraso de 2 meses.  
  
**Otimização no Redshift**  
Melhorias no ambiente analítico reduziram o tempo de espera.

  
  

### **Decisões**

## **Alinhada**

  - **Atraso no lançamento da modernização arquitetural** O grupo alinhou o atraso de dois a três meses no lançamento da modernização da arquitetura de originação para refinar a definição conceitual, de processo e de negócio.
  - **Foco em componentes core e fundacionais** O grupo concordou em direcionar o esforço de desenvolvimento para componentes core e fundacionais da plataforma em paralelo, evitando dependências diretas da jornada do cliente.
  - **Agendamento de reunião monográfica sobre componentes core** O grupo alinhou agendar uma reunião na próxima semana para revisar e priorizar o backlog completo de componentes core fundacionais.
  - **Encerramento do incidente de segurança e implantação** O grupo alinhou dar continuidade à implantação de Canary Tokens e Honeypots e encerrar o incidente de segurança na janela de impacto para atender à regulação da ANPD.

  
  

### **Próximas etapas**

  - \[Ricardo Forcano Garcia, Aurelio Saraiva\] Alinhar Backlog Core: Organizar uma reunião para alinhar o backlog de componentes core da plataforma e definir prioridades para os próximos meses em diferentes produtos.
  - \[Thiago Goncalves\] Revisar Consumo Mensal: Analisar o consumo do Redshift referente ao mês de outubro por área e solicitar explicações sobre aumentos significativos no uso para garantir controle de governança.
  - \[Matheus Albarello\] Encerrar Incidente: Finalizar o incidente de ambiente analítico dentro da janela de impacto para permitir a resposta formal aos órgãos reguladores.

  
  

### **Detalhes**

**Abordagens Excessivas de Vendedores**: Matheus Albarello relatou ter recebido sessenta e sete convites de vendedores, account managers e gerentes de vendas em um curto período no LinkedIn, além de contatos insistentes por WhatsApp e ligações. Ricardo Forcano Garcia comentou que essa prática ocorre com frequência em celulares pessoais, enquanto Eduardo Maçan mencionou que delegou o tratamento de e-mails comerciais incômodos a uma ferramenta automatizada para ganhar tranquilidade.

-----

**Atraso e Realinhamento do Programa de Arquitetura de Home Equity**: Ricardo Forcano Garcia explicou que a modernização da arquitetura de auto equity e home equity sofreu um atraso de dois meses em relação ao cronograma ideal devido a falhas no planejamento inicial e à ausência de uma definição de negócio clara e detalhada sobre a experiência do cliente e os novos fluxos de processos. Além disso, conversas em aberto com Rebeca indicaram que a originação de home equity precisa ser repensada por completo. Como decisão, a equipe combinará o atraso de dois a três meses com um direcionamento para que Rebeca foque nas próximas semanas em discussões conceituais, de processo e de experiência do cliente, enquanto os meses de janeiro e fevereiro serão dedicados a alinhar a arquitetura de originação.

-----

**Desenvolvimento de Componentes Fundacionais e Limitações na Esteira de Home Equity**: Eduardo Maçan mencionou que conversou com Aurélio Saraiva e Ronaldo para mapear hipóteses estruturantes, destacando o componente de ativos e a criação de oitenta decisões assistidas no portal de operações com o auxílio de inteligência artificial, embora Ricardo Forcano Garcia tenha alertado sobre os riscos de dependência direta da jornada e da experiência do cliente. Eduardo Maçan também citou a assinatura de contratos com a Docsign como candidata, mas ressaltou a dependência da definição da jornada. Ricardo Forcano Garcia reforçou a diretriz de evitar desenvolvimentos dependentes da esteira e focar em componentes fundacionais desacoplados, como pessoas e ativos.

-----

**Priorização de Componentes e Validação Automática em Home Equity**: Ana Lucia sugeriu priorizar ativos e dados externos com base em conversas com Lucas Esperanzini para centralizar e reutilizar estruturas, enquanto Igor Oliveira apontou a dor crônica da imutabilidade de dados em cadastros de pessoas que afeta a conversão. Aurélio Saraiva esclareceu que o problema de imutabilidade ocorre apenas em produtos conectados à versão anterior da base de pessoas, e argumentou que o maior gargalo em home equity não são pessoas ou ativos, mas a falta de componentes de confiança para validação automática de laudos e cartórios, exigindo que a equipe evolua as políticas de validação antes de reconstruir a esteira de forma puramente manual. Ricardo Forcano Garcia propôs realizar um encontro monográfico na próxima semana com Aurélio Saraiva para revisar o backlog completo de componentes core fundacionais e definir prioridades para os próximos meses.

-----

**Atualização sobre o Incidente no Ambiente Analítico do Redshift**: Thiago Goncalves apresentou melhorias no ambiente analítico após ações de otimização e encerramento de processos executados via inteligência artificial a cada dois ou três minutos, resultando na queda do tempo médio de espera na fila do Redshift de quase mil horas para duzentas horas. Como impacto negativo, o processamento diário da Loan Account teve sua prioridade reduzida para evitar gargalos, fazendo o tempo subir de sete horas para doze a catorze horas, situação monitorada de perto devido à cobrança de Sérgio. Thiago Goncalves alertou que, caso as otimizações em massa conduzidas por Felipe e outras medidas falhem, a alternativa seria escalar o cluster do Redshift, gerando um custo indireto estimado em quatrocentos mil reais por mês, o qual a equipe tenta evitar. Igor Oliveira questionou se as ações reduzem os custos de forma definitiva, e Thiago Goncalves esclareceu que o principal vetor de pressão financeira é a iniciativa de pricing liderada por Karina, e não o incidente.

-----

**Governança de Dados e Práticas de Uso**: Ricardo Forcano Garcia e Thiago Goncalves discutiram que grande parte dos problemas decorre de uma falta histórica de governança sobre o que é executado no ambiente, reforçando a necessidade de estabelecer diretrizes e boas práticas durante a migração para o Databricks. Ana Lucia e Igor Oliveira sugeriram a implementação de limites de uso por área ou tipo de usuário para conter consultas desestruturadas. Ricardo Forcano Garcia ponderou que limites restritivos a priori podem bloquear demandas válidas, preferindo análises de consumo ex-post do mês anterior para cobrar explicações das áreas com maior crescimento de gastos. Thiago Goncalves mencionou que Adriano realiza o controle de custos elevados e que, com o Databricks, cada área disporá de um ambiente individual com limites estruturados.

-----

**Progresso dos Canary Tokens e Encerramento do Incidente de Segurança**: Matheus Albarello informou que a implantação de Canary tokens e honeypots com os times de engenharia avança satisfatoriamente, sem resistência, e destacou a necessidade de simular aplicações muito próximas da realidade para enganar atacantes que identificam rapidamente honeypots clássicos. Matheus Albarello também propôs encerrar formalmente o incidente na janela atual para atender às exigências regulatórias da ANPD, ressaltando que, embora os ataques possam continuar por semanas ou meses, o encerramento do caso é necessário. Por fim, Ricardo Forcano Garcia avisou que não poderá viajar para o próximo encontro presencial devido a um compromisso familiar, mas planeja participar de forma remota nas reuniões de quarta e quinta-feira.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=NvWpW-dFgS8v2lM6bdO7DxIVOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis