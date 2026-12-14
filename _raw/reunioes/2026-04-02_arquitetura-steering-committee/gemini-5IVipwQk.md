# ð Observações  

 2 de abr. de 2026

## Arquitetura: Steering Committee

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Arquitetura: Steering Committee](https://www.google.com/calendar/event?eid=cGY3cW9xb2JsdTFlYmQ0dDgyMHY5bWhmb25fMjAyNjA0MDJUMTIwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Anotações do Gemini](https://docs.google.com/document/d/1IR2LC6aORzWQWWO0aVbpglLP1LLer_pfZYpT6_WAUw0/edit?usp=meet_tnfm_calendar) [Notes - Arquitetura: Steering Committee](https://docs.google.com/document/d/1kgzzLHDd0Xqew9mZtTX717NgFXRnRBOkLQfxZay_K8c/edit) 

  

### Resumo

Discussão de acesso ao código para não-engenharia via IA e revisão do modelo de autorização API atual com proposta de novo sistema OPA.  
  
**Acesso a Código e IA**  
Foi decidida a restrição imediata de acesso a bases de código de produção para pessoas fora da engenharia na V0/V1 do modelo, evitando sobrecarga na equipe. O risco de Shadow IT e a dificuldade em gerenciar aplicações tipo "Vibe Code" foram os fatores determinantes.  
  
**Autorização de API Atual**  
O modelo atual de autorização para aplicações foi classificado como imaturo e inseguro, permitindo que todas as aplicações com um token acessem a maioria das APIs por padrão. O modelo atual utiliza ACLs baseadas em grupos do Google Workspaces para usuários internos, mas falha em gerenciar corretamente aplicações.  
  
**Proposta de Modelo OPA**  
Propôs-se um novo modelo de permissões declarativas usando Open Policy Agent (OPA) para desvincular identidade de capacidade, forçando equipes a declarar permissões estaticamente. Isso visa resolver a insegurança do modelo atual e externalizar a gestão de permissões para o time de IAM.

### Detalhes

  - **Discussão de Adapters e ACLs**: O tópico de Adapters e ACLs estava pendente devido à necessidade de gerar um ADR para revisão. Eduardo Costa se comprometeu a gerar o ADR no início da próxima semana, permitindo que a reunião avançasse para o próximo tópico.
  - **Introdução ao Modelo de Autorização de APIs**: Renato Zannon iniciou a discussão sobre o modelo de autorização, perguntando se todos estavam familiarizados com a ideia em abstrato, embora o tópico ainda não tivesse sido totalmente desenvolvido. Sérgio Orugian Scudelari Telles indicou que não estava a par dos detalhes.
  - **Uso de IA e Boas Práticas**: Foi expressa a necessidade de fornecer sugestões e boas práticas para o uso de IA na empresa, especialmente para pessoas que desejam testar e usar IA para interagir com APIs e bases de código. Discutiu-se que o material de direcionamento de uso de IA, anteriormente visto, aborda quais ferramentas podem ser usadas, mas não o que pode ser feito com o código gerado, sugerindo a necessidade de uma política mais clara.
  - **Política de Acesso ao GitHub e Geração de Código por IA**: Aurelio Saraiva expressou o entendimento de que o acesso ao código de produção não seria aberto para quem não é de Product Tech, citando o risco de um \*overhead\* gigantesco em engenharia, padrões, e necessidade de acompanhamento em produção. Eduardo Maçan mencionou um pedido de acesso ao GitHub e levantou a preocupação sobre a sequência disso, como a criação de \*Pull Requests\* (PRs) e a falta de um \*guard rail\* correto.
  - **Restrição de Acesso no Curto Prazo para Não-Engenharia**: Foi decidido que, em uma V0 ou V1 do modelo, o acesso a bases de código de produção não deveria ser concedido a pessoas fora da engenharia para evitar a expectativa de que possam colocar aplicações em produção, o que sobrecarregaria o time. Renato Zannon diferenciou o público pequeno que faria um PR daquele maior que quer apenas uma pequena automação, embora a resposta final possa ser a mesma: a aplicação precisa de um time de engenharia responsável.
  - **Proposta de Responsabilização e "Shadow IT"**: Aurelio Saraiva alertou que a divulgação do acesso faria com que o problema se espalhasse rapidamente, sobrecarregando a engenharia. Sergio Orugian Scudelari Telles citou o risco de que áreas como BP criassem uma "Shadow IT" com o acesso ao código-fonte e IA, ultrapassando a tecnologia oficial.
  - **Dificuldade em Gerenciar Aplicações "Vibe Code"**: Renato Zannon reforçou que o gargalo não é a geração de código, mas sim a maior parte do trabalho que vem depois, como manutenção, monitoramento e resolução de incidentes. O argumento central de Renato Zannon para restringir o uso é a falta de capacidade dos times de engenharia para assumir responsabilidades adicionais.
  - **Recomendação de Redação para Acesso Negado**: Eduardo Maçan sugeriu que a política de acesso fosse redigida de forma mais branda, como "por padrão, não temos acesso para pessoas fora de tecnologia; casos serão analisados individualmente". Esta abordagem foi considerada uma boa redação para não soar como um bloqueio absoluto.
  - **Antecipação do Problema e Linha de Defesa**: Discutiu-se a importância de se antecipar ao problema antes que a demanda chegasse, para evitar ser interpretado como uma tentativa da engenharia de atrasar a evolução. Renato Zannon sugeriu que a linha de defesa deveria ser a responsabilização — de que todo código em produção precisa de um time de engenharia responsável — o que é mais defensável do que proibir o "vibe code".
  - **Estrutura Atual de Autorização (ACLs e Google Groups)**: Renato Zannon descreveu o modelo de autorização atual, que utiliza ACLs baseadas em grupos do Google Workspaces para usuários internos, removendo a autorização \*hardcoded\* do API Gateway. Este modelo suporta diferentes tipos de usuário (consultant, internal client, customer, affiliate), sendo os grupos do Google usados especificamente para "consultants".
  - **Problema de Insegurança na Autorização de Aplicações**: Para aplicações (\*internal client\*), o modelo atual é imaturo e permite que, por padrão, todas as aplicações acessem a API, a menos que uma \*safe list\* seja especificada. Eduardo Costa alertou que esse \*default\* ruim, onde todos têm acesso, é o que gera insegurança, permitindo que qualquer aplicação com um token possa se integrar com a maioria das APIs.
  - **Proposta de Novo Modelo com Permissões Declarativas (OPA)**: A ideia é separar identidade e capacidade, introduzindo um modelo específico de permissões que seriam declaradas estaticamente em um repositório no GitHub. Estas permissões seriam forçadas na aplicação ou no Kong, utilizando o Open Policy Agent (OPA) para tomada de decisões de alta performance baseadas em dados denormalizados.
  - **Definição de Permissões e Responsabilidades**: As permissões seriam declaradas de forma imperativa (ex: "aprovar crédito em alto") e o próprio time de engenharia seria responsável por declará-las e forçar seu cumprimento na aplicação, por exemplo, usando \*annotations\* do Spring Security. A atribuição dessas permissões aos grupos do Google seria gerenciada por uma nova aplicação \*frontend\* pelo time de IAM, externalizando a gestão do código de engenharia.
  - **Gerenciamento de Conflito de Atores (Usuário Final vs. Consultor)**: Aurelio Saraiva levantou a preocupação sobre como o novo modelo gerenciaria conflitos de atores, como quando um mesmo \*endpoint\* é acessível tanto por clientes finais quanto por consultores internos, o que poderia levar à exposição acidental de dados internos. Renato Zannon sugeriu resolver isso na declaração da permissão, talvez com \*namespaces\* específicos ou restringindo os tipos de usuário aplicáveis por permissão.
  - **\*\*Diretriz sobre Atores Externos em \*Endpoints\*\*\***: Aurelio Saraiva argumentou que \*endpoints\* não deveriam ser acessíveis simultaneamente por clientes e consultores, nem por \*internal clients\* e clientes finais, para mitigar o risco de expor funcionalidades internas acidentalmente. Concordou-se que o problema de conflito de atores é maior com agentes externos (usuário final e afiliado/B2B) do que com internos (internal app e consultant).
  - **Próximos Passos na Política de IA**: Eduardo Maçan e Aurelio Saraiva concordaram em sintetizar a discussão sobre o acesso de pessoas não-técnicas e levá-la à próxima reunião com Forcano, com o objetivo de antecipar as definições e ter recomendações para o uso responsável de IA. A intenção é restringir o acesso inicialmente a casos pontuais enquanto se define uma política mais detalhada.

### Próximas etapas sugeridas

  - \[Eduardo Costa\] Gerar ADR: Gerar ADR sobre a questão de adapters e ACELs. Pedir revisão do documento no início da próxima semana.
  - \[Eduardo Maçan\] Resumir Discussão: Pegar o resumo da discussão e criar síntese Collor. Compartilhar a síntese no canal para pegar os próximos passos.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ynk_b4ebDkoM9AhRHbnRDxIQOAIIigIgABgDCA&detailid=standa