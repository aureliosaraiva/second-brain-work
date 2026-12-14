# **ð Observações**  

 jul. 29, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Raul Sobota](mailto:raul.sobota@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari Sampaio](mailto:mariana.sampaio@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com) [~~Renan Santos~~](mailto:renan.santos2@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com) [~~Thiago Kido~~](mailto:thiago.kido@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=MzVmMDVzNWJycmk0YnAxanNjdm9tNjBlNG5fMjAyNjA3MjlUMTcwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

  
  

### **Resumo**

Revisão de problemas técnicos em staging alinhada com ajustes estruturais de dados e refatoração de capacidades.  
  
**Falhas no pipeline Staging**  
Falhas no pipeline de staging impedem deployments efetivos devido a restrições no roteamento de tráfego do gateway Kong. O tráfego permanece direcionado exclusivamente ao canal master.  
  
**Padronização de mapeamento dados**  
Identificou-se divergência no uso dos campos de comentário internos e externos. A equipe decidiu padronizar movendo dados incorretos para o campo interno, reservando o externo para clientes.  
  
**Estruturação técnica e refatoração**  
Definiu-se o armazenamento de textos dinâmicos em formato JSON no banco de dados. Enums de capacidades de produto foram refatoradas para melhorar a legibilidade e documentação.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Copiar dados: Copiar as informacoes existentes da coluna externa para a coluna interna no banco de dados. Realizar esta transferencia sem excluir os dados originais previamente.
  - \[Mateus Alcova\] Mapear textos: Trabalhar com o Raul para criar o mapeamento dos textos externos e definir os campos de titulo e descricao para o layout.
  - \[Mateus Alcova\] Validar textos: Validar com a equipe de credito as sugestoes de textos para as telas de feedback e pendencias.
  - \[Gustavo Bertolino\] Criar tarefa de migração: Elaborar tarefa no Jira para copiar dados de external para internal. Atualizar o backoffice para considerar o novo campo interno antes de remover o externo.
  - \[Mateus Alcova\] Alinhar títulos e descrições: Consultar Raul para padronizar os campos de título e descrição de acordo com os requisitos do backoffice.
  - \[A equipe\] Revisar PR: Analisar o PR da aplicação que refatora as capacidades do produto.
  - \[Marcelo Rodrigues (Marcelinho)\] Ajustar documentação JavaDoc: Refinar os textos explicativos nas anotações do JavaDoc dentro do código.

  
  

### **Detalhes**

  - **Problemas no Pipeline de Deploy em Staging**: Marcelo Rodrigues (Marcelinho) e Renato Filippelli discutiram uma falha no pipeline de deployment em ambiente de staging, onde o sistema simula um deploy bem-sucedido sem efetivamente realizar as alterações no ambiente. A equipe ressaltou que esse comportamento é crítico, pois impede a validação adequada das funcionalidades em staging, que é um ambiente necessário para os testes.
  - **Diagnóstico de Roteamento em Staging**: Vinicius Rodrigues compartilhou uma solução paliativa utilizada para testar os endpoints, que envolvia a remoção de serviços para forçar o roteamento para o canal master. Renato Filippelli esclareceu que o gateway Kong não direciona o tráfego para os canais de preview ou staging, apenas para o canal master, o que explica a dificuldade técnica observada pelos desenvolvedores.
  - **Alinhamento de Escopo para Hubos Dinâmicos e Refluxo**: Renan Santos verificou a pauta para a reunião de refinamento, momento em que Mateus Alcova questionou sobre as expectativas de entrega da tela de introdução dos "hubos dinâmicos" e os detalhes do processo de "refluxo".
  - **Divergência no Mapeamento de Dados de Refluxo**: O grupo identificou uma divergência no mapeamento dos campos de comentário "internal" e "external" utilizados nos cadastros. A equipe determinou que o cadastro atual foi feito incorretamente, utilizando o campo "external" para comunicações internas. A decisão foi padronizar a estrutura, movendo os dados que atualmente estão marcados como "external" para o campo "internal", destinando o campo "external" exclusivamente para comunicações voltadas ao cliente.
  - **Estruturação de Conteúdo Dinâmico**: Mateus Alcova e Renan Santos discutiram a necessidade de textos dinâmicos (título e descrição) para as telas de feedback do processo de refluxo. Ficou definido que esses textos serão armazenados como JSON no banco de dados para permitir flexibilidade e gestão via backoffice.
  - **Riscos de Integridade no CRUD de Motivos**: Renan Santos e Gustavo Bertolino debateram os riscos associados à criação de uma interface de cadastro (CRUD) para os motivos de refluxo. Eles destacaram que a remoção de itens que são referenciados pelo orquestrador poderia comprometer integrações existentes, concordando que o CRUD deve ser implementado com precaução para garantir a integridade das referências.
  - **Plano de Migração de Dados**: A equipe estabeleceu o fluxo operacional para a correção dos dados: primeiro, realizar a cópia das informações do campo "external" para o campo "internal"; em seguida, ajustar o backoffice para considerar o campo "internal"; e, por fim, remover o conteúdo do campo "external". Ficou acordada a criação de uma tarefa para registrar e executar essa operação sequencial.
  - **Especificações de Banco de Dados**: Gustavo Bertolino confirmou que o campo no banco de dados já suporta o formato necessário para armazenar o JSON, sendo definido como tipo texto.
  - **Refatoração de Capacidades de Produto**: Marcelo Rodrigues (Marcelinho) apresentou a refatoração das enums de "product capabilities", que foram organizadas de forma modular. A nova implementação visa melhorar a legibilidade e a documentação técnica por meio de JavaDoc, facilitando o entendimento sobre o racional de negócio das funcionalidades. Gustavo Bertolino confirmou que está realizando a revisão do código (Pull Request).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=wND5xLkFvvX1VLpRaLp9DxIVOBABMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis