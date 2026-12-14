# ð Observações  

 19 de mar. de 2026

## Daily CJ Tools - Backoffice Platform Squad

Convidados [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Tulio Coelho Lemos Freitas~~](mailto:tulio.freitas@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://www.google.com/calendar/event?eid=cTNxODg3bWw2cnFuOWs3MzJpNG1kYmxxa29fMjAyNjAzMTlUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) 

  

### Resumo

Reunião focada na migração MDO e dependências, apresentando detalhes sobre ferramentas de IA e progresso do P chat.  
  
**Dependências MDO atrasam entrega**  
Naionara Ramos De Maceda reportou que a migração do MDO exige 3 aplicações externas, como carteiritas e tarefitas, impactando o prazo. Devido a estas dependências críticas, a entrega do MDO Home foi adiada para abril.  
  
**Trabalho avançado com ferramentas IA**  
Eduardo Alves Leonardo detalhou o acesso liberado ao Leng Fuse para acompanhamento de métricas de modelos IA criados no Lengflow. Eles usarão o Light LLM, que facilita a integração com modelos de mercado como GPT e Gemini, focando em chat e prompts.  
  
**P chat concluído e em refatoração**  
Kauan Takeda informou que a funcionalidade P chat está concluída e passa por refatoração arquitetural de pastas. O objetivo é estabelecer o padrão do pacote de IA, garantindo uma separação organizada de elementos, especialmente no front-end.

### Detalhes

  - **Discussão Preliminar e Presenças**: A reunião iniciou com cumprimentos e uma breve discussão sobre a rotina pessoal dos participantes, especialmente Andre Da Silva Cardoso, que mencionou ter dormido pouco. Eduardo Alves Leonardo, Erika Miwa Takahama e Naionara Ramos De Maceda estavam presentes, mas foi questionado se Kauan Takeda estaria na reunião, já que sua presença não havia sido confirmada no convite. Andre Da Silva Cardoso mencionou ter iniciado uma discussão sobre 'core components' e que abordaria um assunto técnico em PRtec, um grupo que Erika Miwa Takahama não fazia parte.
  - **Atualizações de Naionara Ramos De Maceda sobre MDO e Dependências Externas**: Naionara Ramos De Maceda reportou que subiu um "auto" mais cedo e que não houve problemas relatados até o momento. No entanto, ao testar o MDO, Naionara Ramos De Maceda descobriu que o sistema depende de três aplicações externas que também precisam ser migradas: "carteiritas", "tarefitas" e "closing lowance", e que o foco agora estava na migração de "carteiritas". "Tarefitas" é uma aplicação externa que lista tarefas para clientes ou consultores relacionadas a uma proposta, e também é usada para formulários de tarefas como aprovação de crédito e para a migração de tarefas do Pipefi.
  - **Esclarecimento sobre a Migração do Backoffice Home**: Erika Miwa Takahama questionou se o MDO era o sistema de backoffice que o pessoal de Home estava migrando, mencionando que designers estavam trabalhando em um novo sistema backoffice com um novo tema chamado "CH". Eduardo Alves Leonardo esclareceu que a migração mais recente havia sido a do Pipefi e que existia um "backoffice home" que se ligava ao backoffice principal. Eduardo Alves Leonardo sugeriu que a designer talvez estivesse envolvida com o pessoal de IA dentro do domínio de Home.
  - **Detalhes sobre Contratitas e Expectativas de Entrega do MDO**: Eduardo Alves Leonardo mencionou o "contratitas" como outra aplicação relacionada que ele não tinha certeza se estava inclusa no MDO. Naionara Ramos De Maceda esclareceu que Kauan Takeda havia mencionado que "contratitas" havia sido revertido para o "home formalization service" sem front-end, e que uma tela legada não era mais utilizada. Devido à descoberta das dependências externas, Naionara Ramos De Maceda concluiu que a entrega do MDO Home seria adiada para abril.
  - **Atualização de Eduardo Alves Leonardo sobre Ferramentas de IA**: Eduardo Alves Leonardo detalhou seu trabalho com ferramentas de IA, incluindo o acesso liberado ao Leng Fuse, que permitirá o acompanhamento de métricas para modelos criados no Lengflow. Eles pretendem usar o Light LLM no momento, que utiliza modelos de mercado como GPT, Gemini e Cloud. Kauan Takeda questionou se seria possível usar o assistente de bordo já treinado no Leng Flow, ao que Eduardo Alves Leonardo respondeu que a integração via Light LLM é mais simples para chat e prompts, enquanto o Lengflow é mais robusto para atividades complexas com múltiplos passos.
  - **Progresso e Refatoração do P chat**: Kauan Takeda informou que a funcionalidade P chat está concluída, mas eles estão refatorando a arquitetura de pastas para que ela se torne a primeira funcionalidade do pacote de IA. O objetivo é manter o padrão arquitetural do projeto, mas com uma separação mais organizada das pastas, especialmente no front-end, para evitar mistura de elementos. Kauan Takeda confirmou que essa refatoração não altera o tema de design a ser utilizado.
  - **Agendamento de Demonstração do Buscador de Lépia**: Erika Miwa Takahama informou que agendou um horário para a manhã de sexta-feira para demonstrar a experiência do buscador de Lépia. Eles estavam incorporando ajustes sugeridos por Aurélio e Renan de Autoquet. Kauan Takeda perguntou se já existia um pacote "lab" dentro do Black Foxy Plataforma, mas foi respondido que provavelmente seria um novo domínio.

### Próximas etapas sugeridas

  - Erika Miwa Takahama vai perguntar sobre o novo sistema de backoffice que a designer de home estava desenvolvendo.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=46YerVaqf5DaRPPb8jI6DxIOOAIIigIgABgFCA&detailid=standa