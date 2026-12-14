# **ð Observações**  

 out. 13, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [~~Mateus Alcova~~](mailto:mateus.alcova@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjEwMTJUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?usp=drive_web&tab=t.apmj3wu4e5bj) 

  
  

### **Resumo**

Reestruturação operacional com definição de limitadores de crédito e alinhamentos técnicos e de processos  
  
**Auditoria e Esteira**  
Auditoria de steps detalha a participação de atores. Decisão de exclusão da edição de descontos de Tarifa de Cadastro.  
  
**Crédito e Limitadores**  
Definição de limitadores como LTV e Max Ticket. Cálculo de renda mínima integrado dinamicamente.  
  
**Simulação e Governança**  
Camadas de simulação no proposal plan e controle de status para limitadores.

  
  

### **Decisões**

## **Alinhada**

  - **Manutenção do enum de dívidas do BACEN** O sistema seguirá utilizando o mesmo enum existente no core atual para as listagens de dívidas do BACEN, adiando revisões futuras.
  - **Exclusão do desconto de TC do escopo** A funcionalidade de edição e desconto da taxa de cadastro (TC) foi retirada e deixada de fora do escopo da entrega atual.
  - **Utilização do valor de IK da acquisition** O valor de IK será obtido diretamente dos dados de acquisition para fins de exibição, sem permitir edição na tela.
  - **Configuração dos campos Detran e UF** Os campos de Detran e UF atuarão exclusivamente como dados de apresentação na tela de crédito, sem suporte a edição manual.
  - **Cálculo prévio do valor máximo liberado** O valor máximo liberado será computado e preenchido automaticamente durante o tratamento do retorno da política de crédito.
  - **Adotar max approval condition como fonte limitadora** O proponente confirmou que a fonte para o limitador max será o max approval condition, parametrizado com o max ticket definido pelo analista de crédito.
  - **Persistência de limitadores apenas pós-aprovação** A equipe definiu que os limitadores editados serão gravados na LAP apenas após a aprovação pelo analista de crédito, refazendo os cálculos do proposal plan dentro da etapa.
  - **Adição de controle de status para limitadores** Ficou alinhado incluir um controle de status (draft/aprovado) no subrecurso para gerenciar o estado dos limitadores e evitar processamentos indevidos.

  
  

### **Próximas etapas**

  - \[Ronaldo Dias\] Criar script Python: Solicitar a criação de um script em Python para segregar o papel do consultor e da IA no progresso da esteira.
  - \[Vinicius Rodrigues\] Refinar categorias BACEN: Refinar com o time da mesa de crédito as categorias de dívidas do BACEN que ainda fazem sentido para a operação.
  - \[Renan Santos\] Pauta limitador crédito: Incluir o novo limitador de crédito na pauta da conversa com a mesa de crédito para validar sua implementação.
  - \[Vinicius Rodrigues\] Alinhar renda corte: Alinhar com a mesa de crédito a real necessidade do campo renda de corte estar presente e editável na tela de análise.
  - \[Renan Santos\] Ligar para leads: Realizar ligações para os leads caso nenhum novo lead apareça até amanhã para evitar perda de agilidade.
  - \[O grupo\] Definir autonomia desconto: Alinhar quem deve possuir autonomia para conceder descontos na taxa de crédito, validando se o comercial pode ter esse acesso livre.
  - \[Vinicius Rodrigues\] Verificar calculadora pricing: Investigar se a calculadora de pricing aceita o valor máximo do ticket como parâmetro de entrada.
  - \[Vinicius Rodrigues\] Alinhar valores IK: Definir com os responsáveis como tratar valores de IK incorretos ou divergentes inseridos pelos clientes.
  - \[Vinicius Rodrigues\] Implementar valor máximo: Computar o valor máximo autorizado no plano de proposta antes da renderização da tela.
  - \[Vinicius Rodrigues\] Atualizar estrutura LAP: Adicionar campos de status e controle ao subrecurso de limites para assegurar a consistência dos dados.
  - \[Vinicius Rodrigues\] Alinhar com Risco: Alinhar com Renan e o time de riscos a implementação da nova estrutura de limitadores. Confirmar se o uso desses novos parâmetros impacta validações de políticas em etapas posteriores.
  - \[Vinicius Rodrigues\] Verificar fonte de dados: Verificar com as equipes de motores e risco se será necessária a atualização da fonte de dados dos limitadores. Garantir que as validações futuras utilizem a nova estrutura em vez de fontes legadas.

  
  

### **Detalhes**

  - **Prazo para Leads Sem Resposta**: O problema inicial discutido por Renan Santos e Ronaldo Dias foi se deveriam aguardar até o dia seguinte para habilitar leads que não informaram dados ou realizar ligações imediatas. A decisão final estabelecida por Ronaldo Dias foi de que, caso nenhum lead apareça até o dia seguinte, o contato deve ser efetuado para evitar a perda do \*timing\* operacional ([00:00:06](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.u6rotvs0uvzg)).
  - **Auditoria de Conclusão de Steps na Esteira**: Ronaldo Dias levantou a dúvida sobre como identificar qual ator (consultor, cliente ou inteligência artificial) concluiu um \*step\* específico na esteira ([00:00:59](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.i1e4bqfgp9ee)). Vinicius Rodrigues explicou que o recurso de \*steps\* possui registros de auditoria detalhados (\*step audit\*) e que tokens específicos diferenciam o sistema da inteligência artificial, resultando na decisão de Ronaldo Dias de solicitar ao desenvolvedor Claudinho a criação de um script em Python via API para segregar melhor a participação de cada agente ([00:01:59](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.6tybleidbpg9)).
  - **Refatoração da Análise de Crédito no MDO**: Vinicius Rodrigues apresentou o progresso na refatoração da tela do sistema MDO para a análise manual de crédito no backoffice, destacando conversas com a mesa que revelaram o desuso de recursos legados como Serasa, avalista e Bassen exclusivo ([00:05:16](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.omqq7lwb5ggm)). O consenso foi de que a nova esteira centralizará os dados da ficha em um único local, eliminando campos excessivamente editáveis e facilitando o fluxo de análise ([00:06:26](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.xlqdsvjjxbnm)).
  - **Gerenciamento de Dívidas do Bassen**: A discussão abordou como a mesa de crédito coleta dívidas adicionais manualmente no sistema Bassen para parametrizar o preço e o comprometimento de renda. Renan Santos orientou a manter a listagem utilizando o mesmo \*enum\* do núcleo atual (\*core\*) para evitar dependências lentas com terceiros ([00:07:42](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.4zc2d624dkk9)), com Vinicius Rodrigues confirmando que o sistema de \*Pricing\* absorve esses dados de parcelas para computar o comprometimento máximo da renda do cliente ([00:08:34](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.4wo8q8ktt7y)).
  - **Configuração de Limitadores de Crédito e LTV**: Vinicius Rodrigues detalhou os limitadores essenciais como o LTV (Loan to Value), que pode ser reduzido pela mesa para perfis específicos como motoristas de aplicativo e taxistas, e o valor mínimo da operação projetado para cobrir dívidas já conhecidas do cliente ([00:12:37](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.b0hr5qn54us1)). A decisão foi manter esses limitadores integrados à nova estrutura para controlar o intervalo (\*range\*) ofertado nas telas de revisão de propostas ([00:13:48](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.xu3htqt7zpqg)).
  - **Impacto e Implementação do Max Ticket**: Renan Santos alertou sobre conflitos anteriores gerados pelo limitador \*Max Ticket\* na esteira antiga, que não considerava dívidas adicionais e exigiu correções no retorno de preço ([00:14:50](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.eari31dvi8y8)). O alinhamento foi o de prever a implementação de um novo limitador ou evitar o uso do formato antigo, devendo haver alinhamento prévio com a política de crédito da Business Unit para evitar defasagens ([00:15:45](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.ifvmhl418n55)).
  - **Avaliação da Renda de Corte**: Vinicius Rodrigues questionou a necessidade do campo "renda de corte" — indicador da renda mínima para gerar uma oferta válida — figurar como editável na tela de análise manual ([00:18:22](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.69px1h5kaw8s)). O grupo debateu se essa informação é utilizada ativamente pelos sistemas ou se serve apenas para registro de auditoria posterior, ficando acordado o alinhamento com a mesa para verificar sua utilidade prática ([00:19:32](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.2yzuako4ltxm)).
  - **Cálculo da Renda Mínima no Core e na Esteira**: Renan Santos e Gustavo Bertolino discutiram a origem do cálculo da renda mínima, esclarecendo que na esteira nova o valor é computado dinamicamente em tempo real com base na oferta e no comprometimento de renda, diferindo de um campo estático legado ([00:21:26](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.db5s2qu3vm6k)). Ficou estabelecido que os controles de valor mínimo e máximo na calculadora garantem o cumprimento dos requisitos definidos pela mesa ([00:26:41](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.3q68mfbwbtk3)).
  - **Escopo de Descontos da Tarifa de Cadastro (TC)**: Renan Santos e Tatiana Nogueira discutiram se a edição de descontos na Tarifa de Cadastro (TC) deveria ser permitida para a mesa, levantando riscos de o comercial solicitar reduções generalizadas ([00:30:22](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.lygrjqxiacza)). A decisão consensual entre Vinicius Rodrigues, Tatiana Nogueira e Renan Santos foi excluir a edição ativa de descontos de TC desta entrega inicial, mantendo apenas a exibição informativa do valor para cálculo ([00:33:45](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.vfaest8ubii9)) ([00:43:29](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.ji4bvtss3smu)).
  - **Inclusão de Operações de Topup e Regras de Taxas**: Marcelo Rodrigues (Marcelinho), Renan Santos e Vinicius Rodrigues debateram a inclusão de operações de \*topup\* (\*top\*), abordando a necessidade de tratamento de \*grayzone\*, a equivalência regulatória entre a antiga Tarifa de Cadastro (TC) e a nova \*tag\*, e a decisão de manter exceções complexas fora do escopo inicial para preservar a simplicidade da entrega ([00:32:59](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.w59hwjrfl1k3)) ([00:39:14](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.ksw15burfj5n)).
  - **Tratamento de Alienação (IQ) na Reestruturação**: A conversa abordou como o valor de IQ (alienação interna ou externa) é tratado na reestruturação e na análise inicial de crédito. Renan Santos e Vinicius Rodrigues analisaram se o campo deveria ser editável, decidindo em consenso que, para esta primeira análise de crédito, o valor será obtido diretamente dos dados de aquisição (\*acquisition\*) sem permissão de edição direta pela mesa, simplificando o fluxo inicial ([00:35:34](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.m7cbq0zhj9wt)) ([00:45:25](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.n0r2zqwc62fa)).
  - **Atualizações da UF do Detran e Tratamento de Exceções**: Vinicius Rodrigues apontou que as atualizações na UF do Detran já são tratadas externamente na aba de garantia do backoffice, tornando o campo estritamente informacional na tela de análise ([00:49:51](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.ggwkofarbn8o)). Renan Santos e Ronaldo Dias ponderaram sobre cenários em que alterações de taxas do Detran deixem a proposta desenquadrada, concluindo que tais casos raros devem resultar em descarte ou tratamento direto pelo canal comercial, sem gerar refluxo para o crédito ([00:50:45](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.bxhok94vye6l)).
  - **Computação do Valor Máximo Liberado via Pricing**: Gustavo Bertolino e Vinicius Rodrigues identificaram que o valor máximo liberado não provém diretamente da saída padrão da política de crédito, exigindo uma computação prévia ([00:53:45](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.hbs3odkn40w7)). A solução acordada por Vinicius Rodrigues e Renan Santos foi realizar essa chamada ao sistema de \*Pricing\* durante o tratamento do retorno da política de crédito (\*proposal plan\*), garantindo que o campo esteja preenchido ao renderizar a tela ([00:55:53](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.5pq45znhumat)).
  - **Fontes de Verdade para o Valor Máximo Aprovado**: A discussão final tratou da distinção entre o valor máximo editável pelo analista de crédito e o teto máximo retornado pelo \*Pricing\* ([00:56:41](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.m5ynj2hwy12p)). Renan Santos esclareceu que o valor máximo aprovado derivado do analista atua como limitador oficial que as calculadoras e telas de oferta subsequentes devem obrigatoriamente considerar como fonte da verdade ([00:57:39](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.s1azbko6nd0f)).
  - **Limitador Max Ticket e Calculadora de Pricing**: Vinicius Rodrigues e Renan Santos discutem o campo de valor máximo (Max Ticket) e como a calculadora de Pricing o utiliza como limitador para ofertas. Renan Santos explica que, se a política retornar um valor, o Pricing limita a oferta a esse teto, embora o valor final também possa ser influenciado pelo LTV. Vinicius Rodrigues confirma que a calculadora de pricing aceita a parametrização do valor máximo definido pelo analista de crédito ([00:58:24](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.3nmflc688761)).
  - **Estrutura de Max Approval Conditions no Proposal Plan**: Renan Santos, Renato Filippelli e Vinicius Rodrigues debatem a origem dos valores máximos nas calculadoras, mencionando que a estrutura Max Approval Conditions é preenchida pelo proposal plan utilizando o output retornado pela política e processado pelo Pricing. Renan Santos diferencia o Max Approval Conditions, que é definido uma única vez no proposal plan, das condições selecionadas pelo cliente que podem ter valores menores ([00:59:48](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.ngsmistzd8a)).
  - **Persistência de Limitadores e Execução do Proposal Plan**: Vinicius Rodrigues, Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) detalham que o preenchimento inicial dos limitadores utiliza o output da política de crédito, ficando em memória. A gravação oficial na LAP ocorre apenas após a aprovação formal pelo analista de crédito. Após essa aprovação, o cálculo do proposal plan é refeito dentro do componente de análise de crédito para atualizar o valor máximo liberado para o cliente ([01:02:10](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.hwhx6vjtr9n)).
  - **Camadas de Simulação e Estados dos Limitadores**: Vinicius Rodrigues e Renato Filippelli discutem as três camadas de simulação no proposal plan: primeiro considera-se o que vem na requisição (edições do analista), segundo o que já está registrado na LAP, e terceiro o output padrão da política de crédito. Renato Filippelli questiona como diferenciar dados em rascunho daqueles aprovados, levando Vinicius Rodrigues a esclarecer que as simulações em rascunho ocorrem via query parameters sem gravar diretamente na LAP até a efetiva aprovação ([01:05:51](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.gemn2j84b94a)).
  - **Adição de Status e Controle de Estado para Limitadores**: Renato Filippelli, Gustavo Bertolino e Vinicius Rodrigues debatem a necessidade de criar um controle de status (como rascunho e aprovado/completed) para os limitadores no subrecurso. O grupo concorda que adicionar um status explícito funciona como uma barreira de segurança (\*guard rail\*) para evitar que cálculos posteriores usem dados pendentes de aprovação ou disparem etapas incorretas antes da validação do analista de crédito ([01:08:58](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.oo0gtspzrlol)).
  - **Objeto de Auditoria e Versionamento na LAP**: Renato Filippelli, Gustavo Bertolino e Vinicius Rodrigues abordam o objeto de auditoria no subrecurso. Gustavo Bertolino e Vinicius Rodrigues apontam que, como a LAP inteira já possui versionamento e auditoria padrão registrando alterações e versões, criar um histórico detalhado específico dentro do subrecurso seria redundante, embora a inclusão do status tenha sido aprovada ([01:18:11](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.5d25ucheaco6)).
  - **Alinhamentos com Motores, Riscos e Políticas de Contrato**: Vinicius Rodrigues e Renato Filippelli discutem a necessidade de alinhar as mudanças com os times de motores, risco (envolvendo Tati, Marcelo e Renan) e Bruna. Renato Filippelli alerta que políticas downstream, como a política de contrato, precisam consultar os dados atualizados na nova estrutura da LAP caso realizem alguma revalidação de crédito, garantindo que não utilizem informações desatualizadas. Vinicius Rodrigues compromete-se a validar esses pontos com os responsáveis ([01:20:05](https://docs.google.com/document/d/1mWhNxvkP8Hw9eM9Po99DAQu4I8qdxXTGVbzuO9k2uE8/edit?ouid=108913238464406425154#heading=h.1skak8iqky4)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=g2gIuYN9AIOG-fO8FRbcDxISOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 13, 2026

## **\[Orchestration\] Refinamento Técnico - Transcrição**

### **00:00:06**

  

**Ronaldo Dias:** Tarde.

**Renan Santos:** Hoje vamos falar de análise de crédito mesmo. Dor ficar para amanhã a Tati não conseguiu refinar tudo ali.

**Ronaldo Dias:** Aham.

**Renan Santos:** Aí eu ia aproveitar que você tá aqui. Nós só uma pergunta. A gente combinou ali de deixar só o lead que não informou e queira né? Eh, a gente ligou na sexta. De sexta para cá não teve nenhum ainda, pelo que o Gustavo levantou lá. Aí, será que damos um prazo para esperar aparecer um ou ligamos essa semana?

**Ronaldo Dias:** Cara, não prazo, sei lá, não apareceu até amanhã a gente habilita. Pode ser que tenha uma galera acumulada nas etapas anteriores, né? Não rolou, não sei se teve operação trabalhando, se parou em formalização, análise de renda, alguma coisa assim, né?

**Renan Santos:** É,

**Ronaldo Dias:** Ainda residência.

**Renan Santos:** pode acontecer,

**Ronaldo Dias:** Então, mas sei lá, minha opinião aqui, tá? Se não foi até amanhã, eu já ligaria pra gente não perder aidade infinito

**Renan Santos:** tá? É que senão é senão a gente senão a gente perde o time e não tem muito benefício,

  
  

### **00:00:59**

  

**Ronaldo Dias:** aí.

**Renan Santos:** né, com a com a com a subida,

**Ronaldo Dias:** É,

**Renan Santos:** né?

**Ronaldo Dias:** e Ren aproveitando, eu entrei aqui até para tirar uma outra dúvida com vocês. Se você souber, talvez você me responde, senão esperou a galera para tirar dúvida com eles.

**Renan Santos:** Beleza,

**Ronaldo Dias:** A gente tem alguma marcação diferente quando o step é concluído pelo consultor ou é só o step concluído? Вот.

**Renan Santos:** boa. Já não sei a resposta mesmo. O Vini talvez saiba, hein? Você se ouviu toda a pergunta, Vini?

**Tatiana Nogueira:** Boa tarde,

**Renan Santos:** A gente sabe quem que marcou a step, se foi o consultor, foi o cliente, foi a quem que concluiu uma step, tem marcação de aler alguma coisa assim.

**Vinicius Rodrigues:** Tem, deixa eu pensar. Tenho sim. Dá para saber, por exemplo, se foi um consultor comercial, dá para saber inclusive quem foi.

**Tatiana Nogueira:** cadê?

**Ronaldo Dias:** Угу.

**Renan Santos:** Tá aí,

**Ronaldo Dias:** M.

**Renan Santos:** mas é o versão da LAP que a gente vê lá quem atorizou naquele audit ou é um específico da step,

  
  

### **00:01:59**

  

**Vinicius Rodrigues:** Eh, o do recurso de steps. Recurso de steps tem seu,

**Renan Santos:** tá?

**Vinicius Rodrigues:** cada step audit ali, né, de quem, quando e quem,

**Renan Santos:** Ah, legal. E quando é I também

**Vinicius Rodrigues:** cara, quem é Ia? Boa pergunta. Eu acho que Ia tá tem sido marcado com IAI Factory, acho que é o nome do serviço.

**Renan Santos:** ela tá com ela tem um toque de sistema, certo?

**Vinicius Rodrigues:** Ah,

**Renan Santos:** Mas dá para diferenciar, dá para diferenciar IA cliente e no caso do cliente vai o quê?

**Vinicius Rodrigues:** dá cliente não vai não vai o token.

**Renan Santos:** Vai o token dele também.

**Vinicius Rodrigues:** Aí fica marcado geralmente com com custom journey with it, né? Que é o que é o o que é o sistema.

**Renan Santos:** O sistema tá boa.

**Ronaldo Dias:** Deixa eu ver se tá no evento ou se eu vou ter que montar um scriptinho para ver eh quem que tá completando os steps.

**Tatiana Nogueira:** Vocês estão falando do do BOP? Não,

**Renan Santos:** É no evento,

**Tatiana Nogueira:** vocês eram BOP.

  
  

### **00:02:55**

  

**Ronaldo Dias:** Hum. Não tô nem sabendo de B não.

**Tatiana Nogueira:** Vocês viram? BOP BOP bug incidente.

**Renan Santos:** ó o box.

**Tatiana Nogueira:** Divergência na regra de envio da UEF de licenciamento no Gravame. Replicação indevida da UF da placa.

**Renan Santos:** Mas esta antiga aí.

**Tatiana Nogueira:** Ufa.

**Vinicius Rodrigues:** О.

**Renan Santos:** Ah, a princípio est antigo. Os exemplos na nossa. Na verdade, a na me perguntou antes lá agorinha de BSP, aí ela falou que era da antiga. Falei para ela falar com o pessoal, abre um bocadinho

**Ronaldo Dias:** Mas eu acho que vou ter que ir via PI. Não tem no no eu tenho execution type. Ah, não, eu tenho um execution type que é exatamente isso. Quem executou o step, esperadores esperados são automático, né? Então, um sistema customer ou backoffice. O da IA poderia ser um execution type AI, né? Não sei se tá desse jeito ou agent, não sei.

**Renan Santos:** Mas esse aí não é a mesma coisa que o Audito.

**Vinicius Rodrigues:** Não é a mesma coisa.

  
  

### **00:04:04**

  

**Renan Santos:** Esse é o tipo de tarefa. Mas a tarefa é customer, é independente de quem conclui,

**Ronaldo Dias:** Ah,

**Vinicius Rodrigues:** Isso.

**Renan Santos:** ela é sempre customer.

**Ronaldo Dias:** tá. Não, então eu vou ter que abater na P mesmo. Não tem no evento. Os outros campos é created, stepwend, step type, status, product, lap, operation type, reference source. Eu não tenho um específico, mas dá para fazer. Dá para fazer. Peço pro Claudinho montar um pythonzinho ali que bate numa base. Eu tô querendo segregar melhor o papel do consultor na esteira, só para dar contexto para vocês ali, porque depois que a gente tirou, colocou consultor e a IA, tá meio misturado para mim quem tá fazendo o quê. Então eu queria ver tipo quanto a gente tá avançando ao serviço, o quanto a gente tá avançando I, o quanto a gente tá avançando pelo consultor.

**Vinicius Rodrigues:** Boa. Faz sentido mesmo.

**Ronaldo Dias:** Mas boa, turma, desculpa, desvirtu aí, já matei minha dúvida.

**Vinicius Rodrigues:** Boa. Então, acho que já dá para começar o refim, né?

  
  

### **00:05:16**

  

**Vinicius Rodrigues:** Eh, Renan, a gente vai focar em análise de crédito mesmo?

**Renan Santos:** Isso. Что?

**Vinicius Rodrigues:** Boa. Beleza. Boa. Eh, como comentei, na sexta a gente fez uma conversa ali com o pessoal da mesa e deu para entender bem como que eles usam essa tela aqui do MDO para fazer a análise manual. Eh, apesar de ter tanta tanto recurso, eles usam vários já foram descontinuados, tá? Eh, da Serasa, avalista, Bassen, esse exclusivamente, tá? Esse Ben Cadin também já não usou mais. Então, foi legal porque ficou claro o que que a gente precisa fazer, o que que a gente precisa implementar no backofice, né? Boa. Beleza. Eh, então, deixa eu focar aqui no que importa. A gente, a conversa foi muito voltada ali para entender os limitadores, eh, como que eles definem os limitadores, eh, como que devia ser a tela, principalmente porque aqui, eh, geralmente os mesmos limitadores, tem os limitadores que aparecem aqui embaixo também aparecem aqui em cima, mas isso é por razões históricas, tá?

  
  

### **00:06:26**

  

**Vinicius Rodrigues:** Eh, eh, por isso que essa tela hoje ela parece um painel de avião, assim, tem informações duplicadas na tela, mas que no fim são a mesma coisa, tá? Inclusive, outro outro ponto importante aqui tem muito campo editável em relação a aos dados da ficha do cliente, porque as informações que são as esses dados da análise de crédito são diferentes dos dados da ficha. Então, muitas vezes o que crédito precisa fazer é ir lá na ficha e copiar a informação para cá. porque são informações diferentes. Eh, entendo que na nossa esteira eh já não terá mais esse problema, né? É uma a dados a gente os dados da ficha serão estarão em único lugar. A gente não vai ter uma réplica exclusiva eh para análise de crédito. E isso já facilita bastante aqui a nossa vida, tá? A gente já não precisa ter tanto campo editável como nós temos aqui hoje. Boa? Beleza? Então, vou começar aqui falando do do Bassen. Não sei se ficou claro para todo mundo como funciona isso, mas basicamente na análise manual eles conseguem fazer coletar dívidas eh que vão além das dívidas que foram coletadas ali automaticamente na análise de crédito.

  
  

### **00:07:42**

  

**Vinicius Rodrigues:** Então, nesse cenário, o que eles fazem é eles vêm aqui no no sistema e cadastram essas dívidas. Então, por exemplo, eh, aqui já tem algumas opções que eu vou que eu vou refinar ali com o pessoal da mesa, tá? Eh, o Renan comentou ali na trad de que talvez algumas já não façam mais sentido ou talvez algumas já possam entrar aqui na categoria de outras dívidas. Então, eu vou refinar isso. Mas basicamente eles eles selecionam uma dívida, colocam o valor total e colocam o valor da parcela. Quando eles adicionam o débito, pode falar, Renan.

**Renan Santos:** Bom, só comentar que eu não gastaria tanto tempo nisso agora, tá?

**Vinicius Rodrigues:** Bom,

**Renan Santos:** Dá para seguir assim de uma boa e para uma pro futuro deixar uma piado só tipo uma revisão disso, tá?

**Vinicius Rodrigues:** perfeito. Não, claro. Você fala referente à a à listagem.

**Renan Santos:** A listagem ali,

**Vinicius Rodrigues:** Ótimo. Tranquilo.

**Renan Santos:** isso o enum lá a gente segue com o mesmo enum que tem no core hoje ali, mesmo nome,

**Vinicius Rodrigues:** Uhum.

  
  

### **00:08:34**

  

**Renan Santos:** mesmo tradução e tudo e no no futuro a gente revinda,

**Vinicius Rodrigues:** Não,

**Renan Santos:** porque senão a gente vai depender deles,

**Vinicius Rodrigues:** perfeito.

**Renan Santos:** cara.

**Vinicius Rodrigues:** Sim.

**Renan Santos:** Aí pode demorar para aqueles quer conversar com alguém específico e tal, então melhor não esperar isso não. Yeah.

**Vinicius Rodrigues:** Não. Beleza. Fechou. Boa. É, mas basicamente essas dívidas que são cadastradas aqui, é, na hora que a gente vai fazer uma simulação tanto de valor máximo quanto do da análise de crédito aqui nessa calculadora da direita, a soma do valor das parcelas é usado para parametrizar pricing e pricing usa isso eh para ajustar o valor que vai ser liberado pelo cliente. Ou seja, essas tomas de parcelas elas elas entram no comprometimento de renda calculado dentro de pricing. Então, perceba que a gente tem eh eh a gente já tem ali o a gente parametriza, né, com o o a a variável ali de do comprometimento máximo máximo de comprometimento de renda. E essas informações aqui são dívidas que o próprio Pricing já passa a conhecer para entender o valor máximo que deve ser liberado para aquele cliente.

  
  

### **00:09:37**

  

**Vinicius Rodrigues:** Então hoje Pricing já tem, já centraliza essa computação. Se não fosse isso, a gente teria que fazer do nosso lado, né? Ou seja, a gente teria que pegar aquela aquela oferta que que Pricing retornou e a gente teria que fazer esse desconto aqui eh por conta própria, que não seria ideal. Então, por isso que Pricing já absorve essa esse esse cálculo.

**Gustavo Bertolino:** Ô, ô,

**Vinicius Rodrigues:** Então,

**Gustavo Bertolino:** Vinho, mas o Pricing vai pegar esse valor e vai calcular o CR. atual do cliente, né?

**Vinicius Rodrigues:** Price vai calcular, vai, ele vai calcular, isso basic é isso. Porque o que que a gente, a gente forma, a gente forma o máximo de comprometimento o máximo de comprometimento de renda, o a renda e a renda informada. Eh, essas duas informações eh compostas com essa com esse valor das dívidas, ele consegue chegar no valor máximo liberado para aquele cliente, entende? O valor da a dívida, ela entra como algo que o cliente já tá pagando. Então, então compromete a renda máxima que pode ser comprometida com esse novo empréstimo.

  
  

### **00:10:31**

  

**Gustavo Bertolino:** Isso é o que eu tô dizendo é que, tipo, o comprometimento, o CR máximo já tá setado. Aí uma vez que a gente coloca as dívidas, a gente vai ter a tendência do cliente a cada vez mais ficar próximo desse CR máximo. É esse tipo de cálculo que pricing faz.

**Vinicius Rodrigues:** Isso, exatamente, exatamente. Porque se a gente não informasse essa dívida, ele ele poderia ter acesso a um crédito eh maior, mas não deveria, porque esse cliente já tá com seu salário comprometido. Então,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** por isso que Pricing eh conhece essas dívidas, né? A gente não deve ofertar uma um um valor maior que o cliente pode pagar dado o seu histórico aí de de dados eh recuperados do Bassen, não só do Bassen, tá? tava dando uma olhadinha aqui. Eh, pô, tem informações de cross de crossell, por exemplo, às vezes não tá no B 100, por isso que não foi coletado lá automaticamente, mas eles já conseguem recuperar. Eu não cheguei a a aí tão me aprofundar tanto para entender como que eles recuperam essas dívidas.

  
  

### **00:11:34**

  

**Vinicius Rodrigues:** Eh, mas talvez seja algum gap que hoje ali a análise automática já eh tem, né? São dívidas que hoje eles não conseguem resgatar. Mas enfim, a ideia a ideia é essa. Então, falando de BACEN, não sei se aí já passando para cá paraa estrutura que eu que eu sugeri, então o os dados o esses dados Bassen entrariam aqui como uma rei eh de débitos, né, dentro desse dentro desse novo sobre recurso da lá, que é o crédito análises. E aí, basicamente, todo o débito tem seu identificador, tem seu type, sua descrição, que é usada quando o se o eh a gente seleciona outras dívidas, tá? Porque aí habilita, deixa eu até mostrar para vocês, eh quando você seleciona outras dívidas, o que acontece? Ele habilita um botãozinho, um campo aqui para você declarar que dívida é essa. Então, é, a gente vai seguir aqui nesse mesmo caminho, eh, o valor total e o valor da parcela. é esse valor da parcela que a gente geralmente computa para mandar para pring. Então, justificando o porquê dessa estrutura, beleza?

  
  

### **00:12:37**

  

**Vinicius Rodrigues:** Eh, e agora falando dos já passando aqui pros limitadores, então, eh, o LTV, eh, que é o o que é o o quanto por cento daquela garantia pode ser convertida em crédito, de forma muito resumida, tá? Eh, eles eles editam esse LTV porque eh tem alguns clientes como taxistas, eh Uber eh na análise que eles fazem, na análise que eles fazem ali manualmente, eles entendem que o LTV costuma ser menor. Eh, então eles diminui o o o quanto aquela garantia vai ser convertida em crédito. Então, a LTV é uma é um dos limitadores que a gente tem que ter ali na nossa estrutura. Ela também já vem hoje da política de crédito, tá? Então o que eles fazem é sobrescrever o que a política de crédito disse. É de acordo com o perfil ali do cliente, a gente tem o CR máximo da operação e temos o CR máximo do Bassen. São duas informações que também vem da política de crédito, mas que dependendo da análise que eles vão fazer aqui, baseada no perfil de risco, no no perfil do cliente, eles também sobrescrevem.

  
  

### **00:13:48**

  

**Vinicius Rodrigues:** valor mínimo e valor liberado e valor máximo também são baseados eh eh no perfil do cliente. Eh, um ponto aqui, né, eh o valor máximo, sim, é é baseado ali no risco de de ofertar um um valor muito muito alto pro cliente. Então, geralmente eles eles podem reduzir. Mas o valor mínimo aqui não é nem baseado no perfil do cliente, é mais baseado na dívida que ele tem. Ou seja, quando vai paraa mesa, o valor mínimo que eles que que eles editam aqui tem que ser um valor que que seja pelo menos o valor das dívidas já conhecidas. Então, por exemplo, não faz sentido liberar pro cliente um mínimo, um crédito de mínimo 5.000 se ele tem um IQ, por exemplo, um IQ interno de 10.000. Então, geralmente eles eles sobem esse valor mínimo para 10.000 e esse valor mínimo tem que estar refletido em todas as calculadoras, tá? Isso é um ponto importante que eu vou falar mais tarde. Então esse mínimo e máximo definido aqui, eles não vão paraa calculadora de pricing, mas eles são usados como insumo pra gente controlar o range que é ofertado ali pro cliente.

  
  

### **00:14:50**

  

**Vinicius Rodrigues:** Então tanto o mínimo quanto o máximo. Então a gente is esses limitadores aqui vão refletir mais tarde ali na tela de oferta, na tela de revisão de proposta. A gente vai. vai ter que fazer ajuste em todos em todos esses tá eh renda de corte que é o Pode falar, Renan.

**Renan Santos:** Boa. Eu deixei um disclaimer lá, mas só para trazer aqui também, tá? Lá na prédio, eh a gente tinha o Max Ticket e a gente teve que tirar ele porque ele tava conflitando com outras regras lá. Eh, não lembro bem o contexto do problema que gerou umas três, quatro trades diferente pra gente resolver lá, mas tinha um probleminha lá na na no retorno de preço. Eh, se eu não me engano, porque o Max Ticket não considerava as dívidas, os outros valores, né, a mais lá que a gente tinha.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Aí eles criaram o novo lá, o novo limitador, só que a gente ainda não usa. Então hoje a gente não tem nem o Max Ticket na política, nem esse novo Max Ticket com algum outro nome a mais ali, Maxit Val, sei lá como é que é o nome, eu mandei lá, já esqueci.

  
  

### **00:15:45**

  

**Renan Santos:** Eh, então a gente tem que só já prever isso, tá? Que talvez a gente não deveria usar esse Max porque Pricing vai ter o mesmo problema que ele teria com os outputs da política se a gente passar ele, sabe?

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Eh, talvez a gente já deva implementar esse novo, só que daí tem que alinhar com a política. política também ter isso, senão a gente fica defasado em relação ao que a gente passa e o que a o leite que não cai paraa mesa passa também, certo?

**Vinicius Rodrigues:** Boa. É, então esse é um bom ponto. Eh, a gente já não já no plano inicial aqui realmente não era usar o Max Tickets para parametrizar pricing, então ele usa ele seria usado só como range mesmo ali apresentado pro cliente. É, e sobre o novo limitador, eh, eh, acho que é importante a gente entender como ele vai ser usado, mas acho que isso dá, talvez, será que dá para ser feito em paralelo com essa iniciativa, porque muda um pouco aqui o o a dinâmica, né? Tipo, a gente não conhece esse limitador, a gente teria que a gente teria que implementá-lo para depois pensar e entender se esse limitador também vem para análise manual de crédito, que é uma coisa que eu também não alinhei ali com o pessoal, tá?

  
  

### **00:16:48**

  

**Vinicius Rodrigues:** Então acho que a gente vai fazendo esse paralelo e e alterar é muito fácil, né? que é é o novo o novo limitador que entra dentro desse tipo de recurso e se necessário também o novo limitador que passa a ser editável aqui eh na mesa de crédito. Mas boa,

**Renan Santos:** Bom,

**Vinicius Rodrigues:** vou

**Renan Santos:** eu vou colocar na pauta da conversa das três lá, se der tempo. a gente, eu falo com ele sobre isso também para reforçar,

**Gustavo Bertolino:** Mas só para entender,

**Renan Santos:** tá?

**Gustavo Bertolino:** aí seria um limitador a mais dentro dos limitadores que a gente tá eh colocando como escopo aqui.

**Vinicius Rodrigues:** entendo que sim, né,

**Renan Santos:** Sim,

**Vinicius Rodrigues:** Ren?

**Renan Santos:** seria um limitador a mais.

**Vinicius Rodrigues:** Угу.

**Renan Santos:** Esse é um problema que a gente queria evitar, tá? A gente demorou muito para tomar uma decisão, porque essa essa essa solução que a gente criou de levar para Lap, ela tem o problema de sempre que a BU quiser um limitador novo na política, eventualmente pode ser necessário que eu traga esse eh limitador novo paraa Lap para essa tela.

  
  

### **00:17:39**

  

**Renan Santos:** Eh, então, sempre que eles modificarem, a gente também teria que modificar aqui. Se a se o time de creche entende que não deveria mais modificar determinado limitador, eles vão tirar da política. A gente tem que vir aqui na tela, talvez tirar da tela também. fica trabalho dobrado entre política,

**Vinicius Rodrigues:** He.

**Renan Santos:** parque motores ali e tec, né, para fazer esses ajustes. Mas é isso, esse já é o primeiro exemplo, tá? Eh, sempre que a gente tiver um limitador novo,

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** A gente tem que discutir se ele precisa assistir aqui também, que é o que o Vin comentou. Pode ser que eu queira que a política retorne, mas eu não queira que o analista edite, possa reduzir, possa aumentar. Então daí não viria para cá. Se eu quiser que ele possa editar, eu tenho que trazer para cá. Só que a LAP sempre vai ter que ter esse limitador, mesmo que a política traga, se eu não me engano, né? Porque a gente tá com com falando de se bem que a gente consegue fazer a LAP não ter tudo, né?

  
  

### **00:18:22**

  

**Renan Santos:** A LAP vai sobrescrever,

**Vinicius Rodrigues:** Sim.

**Renan Santos:** o restante v de lá. Então, então não precisaria reduzir um pouco.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Desculpa.

**Vinicius Rodrigues:** Boa. Beleza. Então, temos esses limitadores aqui e aí temos além desses a a renda de corte. Que que é renda de corte? Tá? A renda de corte é a renda mínima que o cliente precisa ter para ter pelo menos uma oferta válida, eh, para pra gente conseguir pelo menos oferecer uma oferta para aquele cliente. E aí essa renda de corte eh eh elas eu preciso olhar com já já at esqueci desse detalhe, eu fiz ali na no início da sexta, mas essa renda de corte a gente consegue eh saber que renda é essa a partir do do comprometimento de renda eh da oferta mínima que a gente que a gente encontrou para aquele cliente. Então, baseado ali no valor mínimo liberado, né, que é o valor mínimo que paga pelo menos as dívidas. É, por defult, esse valor é 1500, porque geralmente é baseado aqui nesses 5.000, mas quando a gente sobe esse valor mínimo por conta de dívidas, aí eh mexe aqui nesse valor de de renda de corte.

  
  

### **00:19:32**

  

**Vinicius Rodrigues:** E aí o que acontece?

**Gustavo Bertolino:** Не.

**Vinicius Rodrigues:** Esse renda de corte, ele não entra como limitador para pricing. Essa renda de corte é uma informação que o pessoal da mesa geralmente captura, registra, porque vira em sumo paraa análise de de renda que eles fazem, que eles podem fazer posteriormente. Então, mais tarde, quando esse cliente cair num análise de renda manual, primeira coisa que eles vão entender é: "Pô, qual que é a renda mínima que esse cliente tem que comprovar?" Eh, sabendo que essa renda já foi, sabendo que essa renda que a gente computou anteriormente viu que era a renda mínima que ele que ele precisa ter, se isso, ele não vai conseguir ele a gente não vai conseguir encontrar nenhuma oferta para esse cliente. Então, vira em sumo para uma análise que é feita posteriormente. Eh, talvez eu pode falar, Renan. Eh, talvez a gente, eu eu vou eu vou posso alinhar ali de novo com o pessoal, eh, mas agora no A5 para entender se realmente esse campo precisa tá na tela, porque como a informação é inferida, né, computada, talvez ela não precisa estar aqui e a gente só apresenta isso mais tarde na tela de análise de renda, sabe?

  
  

### **00:20:34**

  

**Vinicius Rodrigues:** Porque a gente tem insumos para poder, a gente baseado nos dados de pricing, né, a gente sabe qual que a renda mínima. Então, a gente aprenda, aparece essa informação só na tela de renda. Talvez ela, talvez ela não precisa estar aqui e tampouco de forma editável, né? Porque eu entendo que é uma informação inferida. Eh, eh, pessoal da mesa não deveria eh eh fazer cálculos manuais para esse campo, porque quem o o a fonte ali é Price, né?

**Renan Santos:** Boa. Eu só ia comentar que já existe lá um cálculo de renda mínima que não considera esse campo porque esse campo não existe e nenhum

**Vinicius Rodrigues:** Ah.

**Renan Santos:** outro valor retornado que substitua esse. Eh, teria que entender com Trust ali, tá? Que foi uma implementação deles, pelo menos entender o escopo. Tava até falando que o Ronaldo deveria ficar implementação com eles dessas coisas ou a gente implementaria,

**Vinicius Rodrigues:** Угу.

**Renan Santos:** mas acho que a gente poderia ajustar se for necessário, tá? Mas entender com eles o escopo ali de como que ficou o cálculo, tá?

  
  

### **00:21:26**

  

**Renan Santos:** Eh, de fato, a Estiga considera o total de débitos do Ben, que é esse total débitos que a gente tem ali em cima, o CRS e a valor da parcela. Eh, então nem na esteira antiga existe um campo renda de corte que a gente considera lá, tá? Ele, esse renda de corte lá na, pelo que eu entendi lá e agora eu entendi vendo aí porque eu não lembrava, é uma tipo uma renda mínima que o core tem, eh, que tá lá 1500, acho que tá 1500 string no core mesmo,

**Vinicius Rodrigues:** Isso.

**Renan Santos:** fixo,

**Vinicius Rodrigues:** Exato.

**Renan Santos:** que é se não tiver um cálculo de renda mínima, essa seria a mínima, esse 1500, uma coisa assim.

**Vinicius Rodrigues:** Exato.

**Renan Santos:** Mas esse campo não é usado lá, tá?

**Gustavo Bertolino:** Não,

**Renan Santos:** nem pro core para definir

**Gustavo Bertolino:** mas na esteira antiga isso, esse esse renda de corte é calculado no agregate, é mudado como input na para para C, não?

**Renan Santos:** aí já não sei. Então não não faço não faço ideia. Pode ser que sim, porque aí é uma, é que aí é análise manual, né?

  
  

### **00:22:18**

  

**Renan Santos:** Mas eu não sei o que que é esse esse que que significa esse renda de corte. A gente não tem esse input hoje, pode ser que a política calcule sozinha uma renda de corte,

**Gustavo Bertolino:** Mas eu eu acho que

**Renan Santos:** por exemplo, mas não existe output disso também lá.

**Gustavo Bertolino:** não lá na antiga é o o agregate que tem um step ali de calcular essa renda de corte e eu acredito que no fluxo automático da C ele envia isso como input pra política. A política em si não calcula isso do lado dela.

**Renan Santos:** Não, boa. Perfeito. Eu nem tô questionando da antiga, da nova. Na nova não existe isso.

**Gustavo Bertolino:** Ah,

**Renan Santos:** A gente não manda input nenhum.

**Gustavo Bertolino:** tá.

**Vinicius Rodrigues:** Ah, não, beleza. Não existe.

**Renan Santos:** Então ela ela não faz. Pode ser que ele use esse campo para mandar para Pricing e Pricing tem um input venda de corte. Talvez, talvez. Não sei não.

**Vinicius Rodrigues:** Não tem. É o contrário,

**Gustavo Bertolino:** Não,

  
  

### **00:22:56**

  

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** não,

**Renan Santos:** É no retorno de

**Vinicius Rodrigues:** É porque a gente sabe a renda de corte baseado na oferta que Pricing encontrou e baseado no compromente em renda

**Gustavo Bertolino:** isso,

**Renan Santos:** price isso.

**Gustavo Bertolino:** isso mesmo.

**Vinicius Rodrigues:** calculado, né?

**Renan Santos:** Por isso que eu por isso que eu achei estranho isso aí seja um campo, tá? Que que seja necessário aí, porque digitar alguma coisa aí não vai fazer diferença para pring. Se a gente salvar essa informação, a gente não usa ela para nada, porque lá na renda mínima não é usado pro cálculo. Só se ele passasse a ser calculado.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Ou o pricing usa esse valor aí, mas acho que não também, tá?

**Vinicius Rodrigues:** Isso. Exato. Ex. Exatamente. É. É exatamente isso. Tá. Por exemplo, ó. Aqui, se a gente vi aqui botar, eh, tá vendo que a renda mínima que que o que o próprio MD já traz já é maior do que esse?

**Renan Santos:** Certo.

**Vinicius Rodrigues:** Cadê?

  
  

### **00:23:31**

  

**Vinicius Rodrigues:** Cadê? Cadê? Eh, então, geralmente o que eles fazem é pegar essa informação daqui e trazer para cá. Então,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** eles porque hoje não tem esse esse esse eh não é não tem essa cópia automática.

**Renan Santos:** Ah, acho que entendi agora.

**Vinicius Rodrigues:** Isso e tudo baseado no quando quando a mesa quando a mesa tá tentando eh fazendo análise manual, eles garantem pelo menos uma oferta pro cliente, mas essa oferta depende da renda que o cliente consegue comprovar. Por isso que eles têm essa renda de corte para virar insumo para análise posterior, entende? M. Eh, eu não sei se teria que entender como é que essa análise de renda é feita depois e entender se realmente eles, pô, conseguem capturar essa formação para virar insumo da análise que eles fazem lá, tá?

**Renan Santos:** Boa. Eu eu é eu verificaria,

**Vinicius Rodrigues:** Eh,

**Renan Santos:** né, se a gente faz isso agora. depois, mas se for fazer agora tem que entender mesmo, tá?

**Vinicius Rodrigues:** sim. E é

**Renan Santos:** Porque eu entendi agora quem que coloca o valor é esse retorno da da W pricing aqui.

  
  

### **00:24:25**

  

**Renan Santos:** Eles salvam ali,

**Vinicius Rodrigues:** isso,

**Renan Santos:** mas quem consome, quando que eu uso essa informação? Tipo,

**Vinicius Rodrigues:** ó.

**Renan Santos:** alguém consome? Acho um pouco provável ou fica aí só para registro de audit? Tipo, não dá para saber,

**Vinicius Rodrigues:** Eh,

**Renan Santos:** né?

**Vinicius Rodrigues:** eu posso posso alinhar isso com eles. Quem é, acredito que seja o time de hoje quem faz análise de renda é o time de Ah,

**Renan Santos:** É crédito mesmo, Júlio e Carol.

**Vinicius Rodrigues:** então então acredito que seja eles mesmos. Não,

**Renan Santos:** Então, mas eh lá lá na tela de renda,

**Marcelo Rodrigues (Marcelinho):** São dois momentos separados.

**Renan Santos:** a renda mínima é calculada automático. É esse retorno que você tá vendo aí, ó, renda mínima.

**Vinicius Rodrigues:** certo, perfeito.

**Renan Santos:** A gente faz o mesmo cálculo lá na tela de renda. Eh,

**Vinicius Rodrigues:** Ah,

**Renan Santos:** só que elas aí elas têm um campo de renda confirmado lá,

**Vinicius Rodrigues:** aham.

**Renan Santos:** só que esse cálculo automático, não é elas que decidem, entendeu? A gente decide conforme a oferta que tem ali,

  
  

### **00:25:01**

  

**Vinicius Rodrigues:** Mum,

**Renan Santos:** o que o cliente selecionou de oferta. Eh, elas já tinham falado alguma coisa de poder editar, não sei. Lembro, lembro que tinha uma limitação lá na tarefa de renda que daí acho que vale entender, tá? Que talvez esse informação não precise estar aí, ela possa estar lá direto só na tarefa, entendeu?

**Vinicius Rodrigues:** boa. Perfeito. Exatamente isso. Eh, de fato que fazer essa cópia de lá daqui para cá não faz o menor sentido. Tipo, campanha editável hoje já poderia ser automático, né? Acho que é um gap do próprio sistema.

**Renan Santos:** Exato. Perfeito. Eh, eu já tenho a renda mínima aqui. Eu vou recalcular ela lá de novo,

**Vinicius Rodrigues:** Isso.

**Renan Santos:** sabe? Só que só que lá não fica registrado,

**Vinicius Rodrigues:** Mas é o Isso.

**Renan Santos:** tá? lá a gente,

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** aliás, é, a gente não registrou,

**Vinicius Rodrigues:** Mas uma é isso.

**Renan Santos:** a gente faz o cálculo tempo real.

**Vinicius Rodrigues:** Acho que importante então entender aquele o cálculo que é feito hoje na nossa na nova esteira, né?

  
  

### **00:25:43**

  

**Vinicius Rodrigues:** Porque eu acredito que o novo cálculo não contemple essas essas condições que a mesa de crédito eh que a mesa de crédito impõe, né? Que são os as dívidas do BA 100 e o valor mínimo eh e o valor mínimo da oferta. Porque lá acho que ele considera o que o que Pricing conhece e o que Pricing conhece pode eh pode ser um pouco mais frouxo, né? Então assim, eh talvez ele ele pring diz que tem uma oferta pro cliente onde na verdade não tem, porque aquilo não paga nem sequer as dívidas que que o time da mesa cadastrou. Então por isso que é importante essas dívidas estarem estarem nesse cálculo também, entendeu?

**Renan Santos:** Ah, boa. Isso sim.

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** Mas a de novo, renda mínima é consumido.

**Vinicius Rodrigues:** Não é consumido, eu sei. Exato.

**Renan Santos:** Aí se se ele não é consumido, talvez el não seja necessário.

**Vinicius Rodrigues:** Uhum. Tá beleza. A gente a gente alinha isso.

**Gustavo Bertolino:** É, então, tipo, tem a possibilidade de arrancar aquele campo eh minimal incom ali do da proposta.

  
  

### **00:26:41**

  

**Renan Santos:** É, se a gente entender que ele tá ali só por formalidade e não é necessário essa formalidade, sim. Se elas disserem que, tipo, não, a gente usa isso, sei lá, lá na frente, se rolar o refluxo, alguma coisa para registrar que quando eu fiz o cálculo, a rendam essa, tipo, pode ser que beleza, daí fica só registrado, entendeu?

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** eh algum tipo de auditoria.

**Vinicius Rodrigues:** Yeah.

**Renan Santos:** Aí, perfeito, porque o de novo, esse campo renda mínima que aparece ali, ele é calculado direto na tela, tanto na antiga quanto na nova.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Esse é da direita,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** né? Eh, então se você trocar a oferta, a renda mínima muda, não é? Ela não fica salva com a aprovação de crédito, porque o pric não tem essa informação lá, não é um campo de price isso aí, entendeu?

**Vinicius Rodrigues:** Não, beleza. Não, mas mais tranquilo. Eh, como a gente vai ter esse controle de mínimo e máximo ali nas calculadoras, tanto da as calculadoras apresentadas ao cliente como as calculadoras internas, então garantidamente a gente tá ofertando para ele só aquilo que o time de de da mesa colocou como requisito, né, que é esse valor mínimo aqui.

  
  

### **00:27:40**

  

**Vinicius Rodrigues:** Então, esse valor mínimo aqui já é considerando também a renda de corte, eh, porque eles fazem eles fazem essa tratativa aqui na mesa. Então, acho que não tem margem para, pô, na, eh, o time de mesa definiu um requisito ali da proposta, mas lá na frente a gente libera outro porque a gente nem olha para essas informações. Eu acho que isso não vai acontecer, tá? Porque a gente vai conseguir fazer, a gente só vai ofertar dentro desse range aqui que eles que eles definem.

**Gustavo Bertolino:** Mas valor mínimo e valor máximo é o é price que retorna para nós, né? diante dos débitos que eu que eu que eu

**Vinicius Rodrigues:** Mínimo não, o mínimo é eles que definem. O máximo,

**Renan Santos:** Mínimo e máximo é é política.

**Vinicius Rodrigues:** o máximo é o máximo da operação, né?

**Gustavo Bertolino:** já

**Vinicius Rodrigues:** É máximo. Máximo não tem na política também, né?

**Renan Santos:** Isso.

**Vinicius Rodrigues:** Máximo é só em price.

**Renan Santos:** Mas quem então price não define, ah, entendi o que vocês quiseram dizer. Tipo, tem um valor, um ticket máximo, né,

  
  

### **00:28:30**

  

**Gustavo Bertolino:** Isso.

**Renan Santos:** que é um valor máximo que eu posso liberar para aquele cliente que a pr crédito pode definir.

**Vinicius Rodrigues:** Ah, não.

**Renan Santos:** Hoje a gente não define,

**Vinicius Rodrigues:** Perfeito. Aham. Aham.

**Renan Santos:** é um limitador como valor máximo, mas fora isso é a pricing que define lá. Acho que se não tiver, price define com base nos outros limitadores. Esse é o ponto. Se tiver ele bate naquele teto, aí ele reajusta conforme esse teto. Aí só um ponto, tá? Todo limitador de price é opcional. É, acho que não tem nenhum limitador que é obrigatório,

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** tá? Então isso é uma regra da BU.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** A BU nossa de alto não quis mandar um limitador de max ticket.

**Vinicius Rodrigues:** Exato.

**Renan Santos:** Pode ser que home queira, pode ser que benefício queira e ou o alto no futuro,

**Vinicius Rodrigues:** Não, exato.

**Renan Santos:** tá? Então ele é opcional.

**Vinicius Rodrigues:** Não. Perfeito. Boa. Beleza. Então, eh, então, esses limitadores entrariam nesse, nesse objeto aqui de limites dentro de credit análisis.

  
  

### **00:29:18**

  

**Vinicius Rodrigues:** Então, eh, alguns deles são valores, eh, de, eh, decimais aqui mesmo, né, que são porcentagens. Então o LTV, o CR, o CR da operação e o CR do Bassem são porcentagens,

**Renan Santos:** P

**Vinicius Rodrigues:** enquanto o mínimo, máximo e o mínimo de renda entram aqui como eh como valores eh limites,

**Gustavo Bertolino:** Tá

**Vinicius Rodrigues:** né, monetários. Boa. Daí vou só questionar se esse mínimo aqui de renda ainda faz sentido ser gravado na LAP, tá? Que é o ponto lá que a gente entendeu se hoje tem existe na tela. por questões de de fato registrar para mostrar mostrar o que a mesa de crédito definiu,

**Renan Santos:** Eu

**Vinicius Rodrigues:** né? Mas aí a gente vou eu alin com eles, então. Boa. Eh, beleza. Acho que isso aqui fecha o escopo desse subrecurso aqui. A ou alguém tem mais alguma dúvida? Pode falar, Renan.

**Renan Santos:** tenho duas, cara.

**Vinicius Rodrigues:** Pode falar.

**Renan Santos:** Eh, tem um botão lá editar TC que eu perguntei para elas numa cinco. Eu não lembro se Érica vai lembrar disso.

  
  

### **00:30:22**

  

**Renan Santos:** Agora, não lembro onde a gente perguntou, tá?

**Vinicius Rodrigues:** Posso responder também? Aham.

**Renan Santos:** de é de que elas ficar elas deram uma resposta meio estranha assim,

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** tipo não ficou claro se foi crédito que dá o que dá o desconto ou se é comercial. Pelo que eu entendi, elas falam que o comercial pede para fazer o desconto. Pelo que entendi, elas não olham nada. Se o cliente comercial pedir, elas dão desconto. Só que da, eu falei o que, eu falei para o que que impede do consultor pedir desconto para todos para poder convencer o cliente, sabe? tipo, poderia dar conta para qualquer cliente. Eh, e eu não sei se como é que funciona isso, se precisa estar aí nessa tela nova ou se não, se eles entendem que não não devem dar mais conta, porque se não tiver aí e não chega aí, a gente tem que levar esse recurso para uma outra tela. Talvez o comercial tem que ter de fato lá na carteira,

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** na calculadora deles esse recurso.

  
  

### **00:31:04**

  

**Renan Santos:** A TAX até conversou sobre eles terem isso lá do comercial, mas eu não sei se ficou claro se é o comercial de fato que vai poder dar esse desconto ou se é crédito. Essa é uma dúvida.

**Tatiana Nogueira:** Pode mandar na sequência.

**Vinicius Rodrigues:** Eh, mas deixa só a gente falou sobre isso, tá, Renan? Eh, falou exatamente o que você comentou. É, é um, é um esse esse desconto da TC geralmente é um desconto, tá? Da TC é o time de comercial que que dá. Só que hoje eles não tem autonomia para fazer isso na no MDO, né? Então eles mandam, eles fazem um refluxo para crédito e crédito e crédito edita, mas a crédito edita de fato sem sem fazer uma análise mais profunda, tá? Geralmente é uma informação que as lideranças já manda para fazer esse desconto. Então vai, o refluxo acontece só porque é crédito, é só porque só porque é crédito que tem autonomia de editar. Mas eh na nossa conversa que a gente teve na sexta, elas disseram que, pô, já não faz mais sentido esse refluxo.

  
  

### **00:32:04**

  

**Vinicius Rodrigues:** O próprio o próprio consultor comercial já deveria ter autonomia de fazer essa edição, tá, da TC.

**Renan Santos:** Boa. Perfeito. Aí, Tati, acho que vale entender duas coisas. É, primeiro que isso é um cenário de alta, pode ser que Rome pense diferente ou outros times. Eh, e segundo entender se negócio, OK com isso, porque a gente tá vendo que o crédito tá jogando no comercial, comercial vai ser ótimo para eles poder ter a sua autonomia, mas do ponto de vista de negócio da BU ali faz sentido o comercial ter isso livremente, vamos dizer assim, né? Um acesso mais prático e livre ali, só que aí a gente faz para lá depois, não precisa ter aqui mesmo, tá? A segunda dúvida era de top.

**Tatiana Nogueira:** M. Yeah.

**Renan Santos:** Eh, mas eu entendi que não tem relação que você falou isso aqui, tá?

**Vinicius Rodrigues:** Угу.

**Renan Santos:** Porque a gente tá falando aqui do sobre recurso novo especificamente, mas eu sei que pricing recebe as chamadas ali. essa calculadora de pricing, ela tem que receber um se é top ou não é top, né, na chamada ali, porque eles tm um campo hoje de operador que elas questionaram daquele campoá operador,

  
  

### **00:32:59**

  

**Vinicius Rodrigues:** M.

**Renan Santos:** aquele primeiro campo lá em cima lá, tipo de operação,

**Vinicius Rodrigues:** Sim,

**Renan Santos:** negocinho.

**Vinicius Rodrigues:** perfeito,

**Renan Santos:** Eh, isso a gente não vai precisar ter,

**Vinicius Rodrigues:** perfeito.

**Renan Santos:** né? Porque eu consigo pegar da lápis se ele é top ou não e eu atualizo ali no no

**Vinicius Rodrigues:** Isso.

**Renan Santos:** pring.

**Vinicius Rodrigues:** Assim como é feito hoje já. O o o a parametrização para pring é de acordo com a operação registrada na LAP.

**Renan Santos:** Boa. Perfeito. Era só essa dúvida porque acho que alguém tinha perguntado alguma coisa de top esses dias ali. Eu eu falei que daria que não precisaria ter campo, mas eu queria confirmar.

**Tatiana Nogueira:** É, foi até um ponto que eu trouxe pro Vini de, né, da entrega. O principal ponto da entrega é top, né? Eh, e aí eu só queria dar um passo atrás, porque tudo isso que você desconto para mim não entraria agora. Acho que a gente tem que tomar só o cuidado do que que a gente vai ter nessa entrega.

  
  

### **00:33:45**

  

**Tatiana Nogueira:** Essa entrega é o mínimo necessário para eles conseguirem fazer uma análise de GRON. E aí o que eu tava na minha cabeça era a gente aqui em orchestration criar a tarefa ali para para crédito, né, quando der grayon em crédito e acrescentar a calculadora contendo os limitadores. Sim, acho que você falou bastante coisa aqui, Vine, que daí são coisas necessárias para os limitadores, né, para eles conseguirem recalcular, saberem os limitadores e conseguirem recalcular ali a nova proposta, mas desconto o que mais tiver que não é necessário, a gente pode deixar para depois, tá? Só queria reforçar isso pra gente tomar cuidado da iniciativa não ficar muito grande.

**Vinicius Rodrigues:** Não, perfeito. Eu acho que fora esse do TC,

**Renan Santos:** Угу.

**Vinicius Rodrigues:** tudo que eu comentei aqui, acho que é entra de fato na iniciativa agora, né, que é é em síntese limitadores.

**Tatiana Nogueira:** É TC precisa.

**Vinicius Rodrigues:** Então, TC fica de fora. E a outra coisa que a gente tinha questão,

**Tatiana Nogueira:** A TC acho que precisa. Não precisa.

**Vinicius Rodrigues:** não, o TC foi o que a gente falou aqui agora, que é edição de TC, que é o quem que quem faz hoje.

  
  

### **00:34:44**

  

**Tatiana Nogueira:** Ah, não, para desconto. Beleza. Mas assim, eles eh eles conseguem ver o valor ali da TC para fazer o cálculo.

**Renan Santos:** Sim.

**Tatiana Nogueira:** Ah,

**Vinicius Rodrigues:** Ah,

**Tatiana Nogueira:** então beleza.

**Vinicius Rodrigues:** isso é,

**Ronaldo Dias:** Sim,

**Vinicius Rodrigues:** a gente vai apresentar informação,

**Tatiana Nogueira:** Então tá.

**Ronaldo Dias:** ela só não modifica.

**Vinicius Rodrigues:** só não modifica.

**Tatiana Nogueira:** Não.

**Renan Santos:** Ah, isso é um ponto, tá? Desculpa. Eh, eu não sei se a Erikaleou uma calculadora nova lá já. A nossa versão de calculadora que comercial usa não tem todos os dados que a gente mostra ali. Não lembro agora se tem coisas a mais, tá? Que a gente até tava para atualizar lá de, mas não foi ainda. Só um ponto que para agora para top é um não é novo lá, é tac no ETC. Então talvez tenha que ter essa verificação em tela, tá? Para um ou outro trazer quando Price trouxer os dois campos.

**Vinicius Rodrigues:** Boa. Verdade. Boa. Eh, então TC por enquanto fica de fora.

  
  

### **00:35:34**

  

**Vinicius Rodrigues:** E aí outra coisa que a gente tinha questionado era sobre IQ. eh, e que é tratado aqui dentro da abinha de dados do veículo. Então, eh, para IQ interno essa informação que eles já vão ter na primeira análise, na na primeira análise de crédito, que é a análise ali para tratar o GRON da política da análise automática. Yeah. É uma coisa que a gente tava questionando, né? Tipo, ah, como que eles tratam IQ se não tem IQ no início da esteira? Não tem para fora. Para fora de fato, né? Quando eles fizeram a primeira análise de crédito, não tem que então geralmente hoje na esteira antiga para foram eles tratam isso como um refluxo, mas paraa reestruturação, paraa top eles já iniciam análise de crédito considerando o IQ, considerando essa essa dívida interna. Então, geralmente eles vão vir aqui, ó, dizer que o veículo tá alienado e dizer qual é o valor. Eh, então eles registram isso. Então, isso fica registrado e isso influencia no valor mínimo que eles vão liberar aqui.

  
  

### **00:36:40**

  

**Vinicius Rodrigues:** É basicamente isso, tá? E aí isso já sobe a tag ali de de de Q e tudo mais. Eh, pode falar, Renan.

**Renan Santos:** Eles fazem na mão porque não vem automático, né? Que é uma limitação do MDO. Não precisaria ser aberto esse campo, certo?

**Vinicius Rodrigues:** Exato. É, eh,

**Renan Santos:** Tá.

**Vinicius Rodrigues:** porque vem daquela tabela, até esqueci o nome daquela tabela de PA que eh

**Renan Santos:** Tabelão. Não é tabelão.

**Vinicius Rodrigues:** então,

**Renan Santos:** É outro nome que chamou lista.

**Vinicius Rodrigues:** eh, mas aí geralmente acho que eles vão consultar isso lá. Ah, cara, tem um detalhe aqui, desculpa, eu acho que eu eu me equivoquei. Tem um detalhe aqui, eh, acho que eles só tratam e não, desculpa, é isso mesmo, paraa reestruturação. É, é isso que eu comentei. Eu acho que quando o cliente informa o quando o cliente informa eh IK na no no leitador e cai pra mesa, aí eles tratam aquele valor como IQ externo. Então, tem esse tem esse cenário também, tá?

  
  

### **00:37:31**

  

**Vinicius Rodrigues:** Se se o cliente imputou para eles é IQ. Eh, talvez realmente não seja o valor real da dívida ou o cliente se confundiu e botou qualquer coisa, eh, mas eles consideram como IQ e isso influencia no valor mínimo mínimo liberado, tá?

**Gustavo Bertolino:** É, na prática, paraa análise de crédito manual, tanto Forchilon com o IK externo como o Top que vai ter um IK interno, isso em ambos os cenários vai entrar no cálculo ali que vai influenciar na no valor mínimo, né?

**Vinicius Rodrigues:** Perfeito. Exato. Aí eu aí vem o questionamento, tá? Quando eles eh como a mesa identifica que a IQ, hoje a gente tem aquele campo lá que na eh que a gente implementou recentemente, que é ele confirmando que o veículo tá alienado. Perfeito. Mas eh mas a gente hoje a gente não tem um campo, por exemplo, para reestruturação para ele informar o valor do IQ. A gente tem duas alternativas. Ou é um campo novo, ou ele vai registrar esse Q na aba de débitos.

**Gustavo Bertolino:** Hum.

**Vinicius Rodrigues:** Não, o que que vocês acham?

  
  

### **00:38:29**

  

**Gustavo Bertolino:** Lá é que externo, né?

**Vinicius Rodrigues:** Não,

**Gustavo Bertolino:** Não é em mesmo.

**Vinicius Rodrigues:** lá lá lá é qualquer IQ, né?

**Renan Santos:** lá. É, eu consideraria lá confirmado também, cara. Débito confirmado, né? Eh,

**Vinicius Rodrigues:** Só de tô conf

**Renan Santos:** porque a gente a gente vai cadastrar um IQ lá que tem que ter instituição, tem que ter CNPJ, que são campos obrigatórios lá. Acho que o

**Vinicius Rodrigues:** Mas se for mas se for da interno é do Acreditas, né?

**Gustavo Bertolino:** É da credita Zé.

**Renan Santos:** Ono é o interno poderia ser registrado lá direto. Sim, concordo. Se a gente for olhar só pro interno, sim. Aí o o externo já não dá,

**Vinicius Rodrigues:** É,

**Renan Santos:** porque o interno a gente,

**Vinicius Rodrigues:** mas aí Ah.

**Renan Santos:** inclusive, eu não sei porque ah o interno tem, né? Porque o CNPJ não é obrigatório, a gente só precisa colocar lá creditas, alguma coisa assim, automático ele aceita, né? Precisa ser o CNPJ oficial da Acreditos, imagino, ou talvez seja,

**Gustavo Bertolino:** Não,

  
  

### **00:39:14**

  

**Renan Santos:** enfim.

**Gustavo Bertolino:** mas é o CNPJ do credor, né? O credor é a própria Creditas.

**Renan Santos:** É, então, mas eu não sei como é que funciona, se ele precisa de boleto, sei lá, para pagar o interno. Acho que não, né?

**Gustavo Bertolino:** Aí já,

**Renan Santos:** BCP consegue FR sozinho.

**Gustavo Bertolino:** aí eu já não sei.

**Vinicius Rodrigues:** Não sei.

**Marcelo Rodrigues (Marcelinho):** O interno acho que também precisava. É, mas só uma dúvida, a gente tá discutindo top, mas não tá no scopo o topup, certo?

**Vinicius Rodrigues:** Não, não é top.

**Renan Santos:** Tá,

**Marcelo Rodrigues (Marcelinho):** Tá,

**Vinicius Rodrigues:** Eh,

**Renan Santos:** tá no scopeo também.

**Marcelo Rodrigues (Marcelinho):** tá no escopo o top, porque a gente vai ter que ver outras coisas.

**Renan Santos:** Também tá.

**Marcelo Rodrigues (Marcelinho):** Minha proposta inicial era não colocar top junto, porque tem outras coisas lá que inclusive o time de NR tava incluindo. Não é só, não é só táque, tem uma outra proposta que eles estavam fazendo até o terando a lap para isso.

**Gustavo Bertolino:** Mas eu acho que se a gente não colocar top agora, inviabiliza o próprio fluxo de top, pelo que eu entendi.

  
  

### **00:39:54**

  

**Renan Santos:** É isso. O foco maior agora, Marcelinho, é porque eu pros leads de top, eu preciso de uma análise manual,

**Gustavo Bertolino:** Uhum.

**Renan Santos:** eh, mais do que pros de first low ali, vamos dizer assim.

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Renan Santos:** Aí a gente tá olhando pros dois.

**Tatiana Nogueira:** Eu não consigo, eu não consigo fazer rollout de top sem ter tratamento de Grayzonia,

**Gustavo Bertolino:** Угу.

**Tatiana Nogueira:** porque senão impacta a originação.

**Renan Santos:** É. E o volume é muito baixo,

**Marcelo Rodrigues (Marcelinho):** Só que a gente vai ter que ver com o time lá,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** então, né? Porque o time de NR tava fazendo uma taxa nova lá. Lembra que tava tendo discussão da na L application?

**Tatiana Nogueira:** Uhum.

**Renan Santos:** Era, é,

**Marcelo Rodrigues (Marcelinho):** Disso?

**Renan Santos:** era tag mesmo.

**Tatiana Nogueira:** A tagão

**Renan Santos:** É tag.

**Marcelo Rodrigues (Marcelinho):** Não era tag,

**Renan Santos:** Eu falei errado.

**Marcelo Rodrigues (Marcelinho):** tag. Isso.

**Renan Santos:** Isso eu que eu falei errado.

**Marcelo Rodrigues (Marcelinho):** Tag.

**Renan Santos:** Mas é tag.

  
  

### **00:40:25**

  

**Tatiana Nogueira:** fazenda.

**Renan Santos:** Tag. Tag. A gente esquece daí que isso não existe. É tag mesmo.

**Marcelo Rodrigues (Marcelinho):** Existe tag.

**Tatiana Nogueira:** É quem existe é quem

**Renan Santos:** Mas mas tá é sim. Mas tá já tá já existe. É isso que é bom.

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** Não é no

**Vinicius Rodrigues:** M.

**Tatiana Nogueira:** for quem é foron ou quem tá fazendo um topup que tá migrando para CCemanha, a gente cobra TC T, sei lá o nome. É. E quem vai fazer um top e já tem CCB mãe, eu cobro

**Marcelo Rodrigues (Marcelinho):** tá aqui.

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renan Santos:** Isso é que ataque e a TC são a mesma coisa.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Lá no passado o pessoal confundia e manteve o nome TC, mas a TC que a gente tem aqui é a é ataque originalmente.

**Gustavo Bertolino:** É.

**Renan Santos:** Teoricamente é isso.

**Marcelo Rodrigues (Marcelinho):** Não,

**Gustavo Bertolino:** E é uma taxa de verificação do do próprio Top,

**Marcelo Rodrigues (Marcelinho):** então não é o nome é inventado.

**Gustavo Bertolino:** né?

  
  

### **00:41:01**

  

**Gustavo Bertolino:** Alguma coisa assim.

**Marcelo Rodrigues (Marcelinho):** É assim, é basicamente uma taxa que a gente quer. O nome é inventado. Lá no início era TC, só que aí foi proibido esse negócio TC, que é taxa de cadastro. Aí virou TQU, que eles acharam essa alternativa lá. Eu não. Inclusive se você fala isso dá iso.

**Ronaldo Dias:** É um nome diferente para a mesma coisa.

**Renan Santos:** Isso é que era regulatório,

**Marcelo Rodrigues (Marcelinho):** Exatamente isso aí pode regulatório.

**Renan Santos:** né? Eh, eh,

**Ronaldo Dias:** É.

**Renan Santos:** a gente não podia cobrar uma taxa de cadastro.

**Marcelo Rodrigues (Marcelinho):** Se você falar que aquilo

**Ronaldo Dias:** E a tag é exatamente a mesma coisa,

**Renan Santos:** A gente inventou um nome diferente para tática.

**Ronaldo Dias:** gente. A gente não pode comprar cobrar tag de um top.

**Marcelo Rodrigues (Marcelinho):** é tudo bem,

**Ronaldo Dias:** Então, criar a tag é uma outra taxa qualquer,

**Renan Santos:** Boa. Perfeito.

**Ronaldo Dias:** uma justificativa Y que a gente pode cobrar.

**Marcelo Rodrigues (Marcelinho):** só que o Fábio falou que dá para cobrar os dois ao mesmo tempo em alguns produtos.

  
  

### **00:41:40**

  

**Marcelo Rodrigues (Marcelinho):** Tque e tag, que eu achei muito estranho, Nice.

**Vinicius Rodrigues:** Ô louco, mas eh mas sobre isso, acho que o mais importante aqui, talvez se a gente conseguir construir pelo menos a baseline, né, que é eh replicar a a mesa de crédito que tem no MD hoje pro backoffice. E aí, essas esses novos os limitadores entrariam aqui como evoluções, né, que podem ser feitos logo eh replicar, Renato já chega causando eh eh replicar a a operação, né? Daí os limitadores novos que entrar entram entram ali dentro do sobre recurso da LAP, entram aqui como um campo editável na tela e e tudo mais, mas é bom ficar de olho mesmo.

**Marcelo Rodrigues (Marcelinho):** É, mas mas é que a questão é e como funciona em top? Eles não tem desconto,

**Vinicius Rodrigues:** A mesma coisa,

**Marcelo Rodrigues (Marcelinho):** então a gente vai seguir sem desconto e só tem de top.

**Vinicius Rodrigues:** eu acho. Então esse desconto não é uma coisa sazional que que hora ou outra um desconto rola ali pro pros consultores para conseguir eh originar mais.

**Renan Santos:** Teoricamente sim.

  
  

### **00:42:43**

  

**Marcelo Rodrigues (Marcelinho):** Então, teoricamente sim. Só que a top entra outra coisa. Eles têm aquelas ideias de marretadas lá que eles fazem para lá da operação original. Isso vai acontecer também.

**Gustavo Bertolino:** Hum. Eu entendo que desconto não não entraria agora,

**Renan Santos:** Eu Oh.

**Vinicius Rodrigues:** É, é,

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** tem dois tipos de desconto, tá?

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** tem esse desconto da da tarifa de cadastro e tem aquele desconto que a gente falou eh semana passada que mesa de crédito não conhece. Isso é importante. A gente falou, acho que a Érica lembrou dessa pergunta que é aquele descontinho que acontece lá na abinha da de contrato, o pessoal consegue fazer uns descontos lá, que é o que você falou, Marcelin, do Build App, é uma coisa assim, como é que o nome?

**Marcelo Rodrigues (Marcelinho):** Build up.

**Vinicius Rodrigues:** Build.

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** Esse buildup o pessoal da mesa não conhece na

**Marcelo Rodrigues (Marcelinho):** não conhece não. Build internamente não conhece, mas aquela tela ales não conhecem que era um risco aberto.

  
  

### **00:43:29**

  

**Vinicius Rodrigues:** não. O build a operação de desconto.

**Marcelo Rodrigues (Marcelinho):** Ah, tá.

**Vinicius Rodrigues:** Não, eles não,

**Renan Santos:** É que aquela tela é de formalização,

**Vinicius Rodrigues:** eles eles é eles não colocam a mão.

**Renan Santos:** né, cara? formalização que usa mais que crédito ali.

**Marcelo Rodrigues (Marcelinho):** É isso

**Renan Santos:** Resumindo,

**Vinicius Rodrigues:** Isso é

**Renan Santos:** cada um tem seu jeitinho de dar um desconto. Então,

**Marcelo Rodrigues (Marcelinho):** aí.

**Renan Santos:** mas assim,

**Vinicius Rodrigues:** exato.

**Renan Santos:** Marcelinho, para mim não entra no escopo, tá? A gente não entra no escopo com desconto de TC,

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Renan Santos:** tag nem nada. Eu falei mais por causa da exibição em tela, eh, se for necessário exibir a a taxa.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Por exemplo, olhando aqui na tela, não tem, tá? Resultado, a calculadora não traz a TC.

**Marcelo Rodrigues (Marcelinho):** Угу.

**Renan Santos:** Vamos dar um exemplo. Se fosse first low, esse carinha, a não ser que traga em outro lugar na tela.

**Vinicius Rodrigues:** Aqui, ó.

**Renan Santos:** Ah,

**Vinicius Rodrigues:** TC aparece aqui,

  
  

### **00:44:00**

  

**Renan Santos:** traz ali, ó.

**Vinicius Rodrigues:** ó.

**Renan Santos:** Boa.

**Vinicius Rodrigues:** Aqui você pode editar,

**Renan Santos:** Mas não,

**Vinicius Rodrigues:** tá vendo,

**Renan Santos:** isso,

**Vinicius Rodrigues:** ó?

**Renan Santos:** mas não trouxe a calculadora lá, né? É aquele problema que a gente falou, ó. Se você calcular, ele preenche automático um campo que tá perdido aqui. Então, talvez ele tem que ficar no outro lugar. Ah, boa. Então, existe, só não tá ali. Eh, quando for top, esse TC ele é um campo diferente, imagino eu, porque é um campo novo que criaram na em pricing. Lá em Pricing é um campo a mais. Então, se for top, eu tenho que exibir ali tag, que senão eu posso colocar zerado. Posso colocar TC, tá zerado, não tem TC. Mas ele tem um desconto que era tag, eu não coloquei em tela. É mais por isso, tá? Então desconto não entra. Aí você comentou as marretada de top, esse histórico longo de top também entra no scop. Se tiver um lead que putz,

  
  

### **00:44:35**

  

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Renan Santos:** ó, esse lead eu preciso fazer tal coisa que a tela não faz, cara. Então descarta e ou espera a gente deixando, deixando limpo aí até a gente resolver. Não tá no scopo aqui, tá?

**Marcelo Rodrigues (Marcelinho):** Beleza.

**Renan Santos:** A gente tá pegando o que eles trouxeram que é dia a dia que eles fazem lá, né? tipo de específico para análise manual de crédito. M.

**Marcelo Rodrigues (Marcelinho):** É, é que assim, minha preocupação é só se vai atender essa operação de top. Entendi. Então, que o nosso objetivo aqui é atender top a princípio, né? E na sequência, aí Vai os dois, né? Forstilô e top.

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Aí atendendo top automaticamente vai para forilon. Mas a ênfase é top agora para até destravar, né?

**Vinicius Rodrigues:** Entendo que sim.

**Marcelo Rodrigues (Marcelinho):** Então beleza, né? Vou seguir então.

**Vinicius Rodrigues:** Boa. Eh, então beleza. Então, já falei dos limitadores, falei do Bassen, então a gente limitou aqui que não vai ter edição de TC.

  
  

### **00:45:25**

  

**Vinicius Rodrigues:** Eh, ah, falei aqui do IQ. Ah, voltando pro IQ, eh, aí tem um detalhe aqui, né? A gente falou que quando é IQ interno, pô, talvez faça sentido o análise de crédito já registrar o débito de Q interno, mas e para IQ externo o que que ele vai fazer? Porque hoje ele pega o o valor que veio dura de forma e marreta aqui, ó.

**Renan Santos:** É, eu consideraria um campo. É que putz, o Lin, o Lin buleano para nós agora ele tá é pouco,

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** né? O ideal era que ele fosse eh eu não, porque daí você poderia ter se ele é confirmado, informado ou se ele é nulo, né? Tipo, eh, mas enfim, eh, dá, a gente precisaria de um campo novo lá mão do linha ou dentro da estrutura de linha ali para esse valor informado, que é basicamente o que a gente pega de acquisition para que ele possa ser editado. Se nesse escopo aqui de crédito não precisa editar o valor, se eles não forem editar, eu acho que não, porque eles não falam com o cliente, a gente pode pegar o valor que veio de aquision.

  
  

### **00:46:24**

  

**Renan Santos:** para mostrar em tela, sabe? Não é o ideal, mas para agora resolve. Eu acho que ter o campo lá em lee útil se a gente for editar, que daí é interessante para outros cenários, que é IA confirmar, é o comercial confirmar antes da gente chegar no final lá, tá? Confirmar que o cliente informou um valor de quê? Eh, que isso que a gente não tem ainda, tá? Que é o o IK informado, que aí pode ser o valor ou pode ser um boleano de quem informado também. ou de novo pode ser um enum mesmo campo eu falo se foi informado, confirmado ou nada, né?

**Gustavo Bertolino:** É,

**Renan Santos:** ou não sei

**Gustavo Bertolino:** daria para colocar um campo novo dentro do objeto eh linjeto que aceita outros campos lá.

**Renan Santos:** isso. Mas é o que eu falei, o valor não importa pra gente tanto,

**Gustavo Bertolino:** Uhum.

**Renan Santos:** eh, porque eu não confio no que o cliente fala,

**Gustavo Bertolino:** É mais o tipo, né?

**Renan Santos:** só isso.

**Gustavo Bertolino:** é informado, é inferido e etc.

  
  

### **00:47:10**

  

**Renan Santos:** Eu só preciso saber se for informado ou confirmado. Essa que é a diferença. Então, o que que que aconteceria se o se o usuário falou lá que tem eh um valor específico, eu posso pegar de aquisi? Se eu for criar um campo de valor, aí eu mostrarei nessa tela esse campo novo com valor, tá?

**Gustavo Bertolino:** Dá para ir pelas pelos dá para atender ambos, tá? o tipo de alienação, se é informada, se já é validada e também um um campo para eh para armazenar o valor também.

**Renan Santos:** Isso. Então tá, fiquem aberto, tá? Eu não sei que que é a melhor opção. E a eu tô que crédito precisa do valor. Se crédito precisa do valor, tem que ser o campo de aquisito. Hoje a gente não tem o valor. É, a opção que eu tenho é criar um campo novo ali em linha só para informar. E aí não importa para crédito, crédit vai usar o jaquit e eu deixo essa criação do campo para depois. Se eles, se eles puderem editar aí, é o outro cenário.

  
  

### **00:48:10**

  

**Vinicius Rodrigues:** É, mas eu acho que acho que para essa primeira análise de crédito que é que trata Greyzone, não faz sentido não faz sentido ter edição, porque eles não têm acesso a essa informação do cliente, né? Então, basicamente é tudo que vem de acquisition.

**Renan Santos:** Isso. E aí, mas aí entra para mim aquela dúvida que eu falei se o cliente botou um valor errado e tem um botou um IK maior do que o que ele tem realmente crédito só descarta eles não mandam pro comercial para tentar entender esse valor, tipo só descarta.

**Erika Miwa Takahama:** Na verdade,

**Renan Santos:** Não é que aqui é aqui é

**Erika Miwa Takahama:** quem pega hoje é comercial e aí eles fazem o refluxo para crédito. Ai

**Renan Santos:** antes, el nesse caso aqui é tipo, eu rodei análise de crédito, ela deu gra e caiu pra mesa, nem passou por um comercial ainda, o cliente nem chegou a ser aprovado para chegar no comercial. Eh, nesses casos daí, será que eles descartam?

**Erika Miwa Takahama:** se for passar um valor

**Renan Santos:** Porque o comercial não não é o comercial não atende cliente que não foi aprovado em crédito, se eu não me engano.

  
  

### **00:49:07**

  

**Renan Santos:** Marcelinho talvez lembre, mas eu acho que eles não atendem, né, Marcelinho?

**Marcelo Rodrigues (Marcelinho):** Isso não, isso aqui é bem no início ainda. O comercial ainda não passou, né? Não existe processamento. Na estrela antiga até tinha, né? Agora também não tem mais. É, aprovou em crédito, aí depois vai pro comercial para mandar os dados. Por isso que a tabulação de renda é lá no final.

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** É crédito aqui, aprovou crédito, fez um monte de coisa. Por quê? O cliente vai subir, passar todas as informações para depois conseguir fazer a tabulação de renda. Yeah.

**Vinicius Rodrigues:** Mas eu alinho eu alinho com eles,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Renan. É o que o que acontece quando,

**Renan Santos:** Ja.

**Vinicius Rodrigues:** pô, o cliente bota um valor que um zero a mais, um valor que real claramente tá divergente,

**Renan Santos:** Boa.

**Vinicius Rodrigues:** tá perfeito.

**Renan Santos:** Então vamos seguir que o mais simples é pegar valor de aquis e ele não é editável, ele fica sem ser editável.

  
  

### **00:49:51**

  

**Vinicius Rodrigues:** Só só exibição, beleza? Eh, e aí o outro detalhe ali era o o F eh Detran e UEF, eh, que que hoje é uma coisa que eles tratam aqui também, tá, na mesa de crédito, mas hoje a gente já tem esse essa atualização da UF por fora da mesa de crédito, né, que é lá naquela abinha de garantia no backoffice. Então lá quando a gente altera o F já faz a troca ali, já recomputa as condições e não dependemos mais de da mesa. Então já é uma evolução que eles já estavam planejando também para esteira antiga, tá? Porque hoje quando eles identificam que a UEF tá errada, pô, tem que fazer refluxo para crédito, porque é só crédito que tem autonomia de alterar o F que aparece aqui em cima, se eu não me engano, aqui, ó, está do veículo. Aí eles recomputam e manda de novo e manda pra frente de novo. Como a gente já faz isso por fora, já é um campo também aqui que passa a não ser editável, tá? É só um campo de apresentação.

  
  

### **00:50:45**

  

**Renan Santos:** Boa. Tem um cenário, Vinique, é o cenário que a gente já tá no valor máximo, troca o Detran, o Detran fica um valor maior e a nossa automação não consegue pegar a mesma parcela pro cliente. Nesse caso, será que deveria ir para crédito ou para comercial. Ficou na dúvida. Acho que crédit teria que refazer a a o cálculo, né? Tá. Não tá no escopo agora, tá?

**Vinicius Rodrigues:** É, mas é

**Renan Santos:** É um escopo de refluxo que ainda não precisa não precisa entrar agora.

**Ronaldo Dias:** comercial, né? Não, porque o crédito não vai alterar o limite da proposta.

**Renan Santos:** Então, não sei, eu não sei.

**Vinicius Rodrigues:** Isso não altera.

**Renan Santos:** É que é é que isso seria para um caso muito específico. Vamos dizer que a pessoa só tem 60 vezes disponível aquele valor.

**Vinicius Rodrigues:** Uhum.

**Ronaldo Dias:** Ó,

**Renan Santos:** É que é,

**Ronaldo Dias:** vai pedir um valor menor.

**Renan Santos:** ela vai ter que pedir um valor menor, mas é que daí aquele máximo não existe mais para ela, sabe?

  
  

### **00:51:28**

  

**Renan Santos:** Esse é o ponto.

**Ronaldo Dias:** É.

**Renan Santos:** Mas eu entendo que poderia ser comercial mesmo para refazer o cálculo ali. Deve ser muito raro um cenário em que, putz, eu deixo de ter uma oferta pro cliente porque trocou a taxa de trad.

**Vinicius Rodrigues:** Cara, se o cara tiver no noitrif ali e e atualizar o F para um estado que cobra tipo R$

**Marcelo Rodrigues (Marcelinho):** Eh,

**Ronaldo Dias:** O que

**Vinicius Rodrigues:** 800.

**Renan Santos:** Não, mas é que aí é um cara que não consegue nem baixar o valor, imagine que só se ele tipo 5.000 é o máximo dele, que daí é o mínimo e o máximo.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Aí eu concordo.

**Vinicius Rodrigues:** Beleza.

**Renan Santos:** Se acontece esse cenário, ele não consegue reduzir. Se ele tiver 6.000, 1000 não, esses 1000 a mais ele reduz, já cobre a taxa, né, do Detran, se eu não me engano. Em teoria ele conseguiria reduzir para cinco,

**Marcelo Rodrigues (Marcelinho):** então, mas o reduzir e o CR,

**Renan Santos:** né?

**Vinicius Rodrigues:** Ah, entendi.

**Marcelo Rodrigues (Marcelinho):** você não consegue reduzir se você tiver no limite do CR.

  
  

### **00:52:06**

  

**Marcelo Rodrigues (Marcelinho):** Então, assim,

**Ronaldo Dias:** Não reduzir você consegue,

**Marcelo Rodrigues (Marcelinho):** é tudo sempre possível, né?

**Ronaldo Dias:** você não consegue aumentar.

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** Não,

**Renan Santos:** você reduzir sim.

**Marcelo Rodrigues (Marcelinho):** aumentar a taxa.

**Renan Santos:** Se você reduz,

**Marcelo Rodrigues (Marcelinho):** Você fala aumentar o reduzir o quê?

**Renan Santos:** mas se você é que se você não,

**Marcelo Rodrigues (Marcelinho):** Quantidade de parcelas?

**Ronaldo Dias:** Não, não.

**Renan Santos:** se você reduz o valor máximo,

**Ronaldo Dias:** Valor.

**Marcelo Rodrigues (Marcelinho):** Ah, o valor. Sim.

**Renan Santos:** isso

**Marcelo Rodrigues (Marcelinho):** Redução de valor da Uhum.

**Ronaldo Dias:** É, eu acho que nesse caso, Renan, se ficar numa proposta desenquadrada, tipo, abaixo do limite mínimo que a gente aceita, ele tem que ser descartado.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Ronaldo Dias:** Mas eu eu não jogaria pra mesa. Para mim é comercial, tipo, tá, o limite já tá aprovado. É aquilo,

**Renan Santos:** perfeito.

**Ronaldo Dias:** mas é opinião,

**Renan Santos:** Então,

**Ronaldo Dias:** né?

**Renan Santos:** não, eu concordo. Concordo que não tem,

**Ronaldo Dias:** Verdade.

**Renan Santos:** não tem porque ir pra mesa.

  
  

### **00:52:35**

  

**Renan Santos:** Eh, a, a mesa, o que que ela poderia fazer nesse cenário? ela poderia dar uma eh é que ela teria que aumentar algum valor, né, que não é o comum, aumentar algum percentual ali, tipo, ah, vou aceitar um pouquinho mais de LTV,

**Ronaldo Dias:** É.

**Renan Santos:** um pouquinho mais CR, vou recalcular as dívidas, sei lá, alguma coisa do tipo. Eh, mas não acho que seja obrigatório para agora deve ser raro, tá? Aí eu concordo, fica naquele escopo lá do do que a tela já faz automático. Se der erro, comercial atende lá dentro.

**Vinicius Rodrigues:** Pô, é, dá para metrificar isso também, entender se isso entra como um recurso novo que vai para que gera um refluxo para crédito, mas eh eu eu lembro que eles falaram que em casos muito extremos eles eh sobrescrevem o valor máximo liberado pro cliente, tá? Eh, assim, ela é é muito raro isso acontecer. Talvez uma ouvidoria, um caso mais particular. Boa. Eh, acho que então de de de do que eu tinha para apresentar era isso. Eh, então esse então alguém tem alguma dúvida sobre quanto a esse subrecurso aqui da Lap?

  
  

### **00:53:45**

  

**Vinicius Rodrigues:** Entendem que falta alguma coisa? Eh, tem aquela discussão ali do Marcelinho e do e do Gustavo, né, sobre ter dados de auditoria aqui nesse subcurso, mas aí já é um recurso não funcional, tá? é um eh já não entra aqui em relação a tela.

**Gustavo Bertolino:** Ô Vini, eh, eu vi lá que na questão ali do valor mínimo e no valor máximo, pro valor mínimo tem uma fonte automática e pro valor máximo a gente não tem, né?

**Vinicius Rodrigues:** Cara, bom ponto. Nossa, go, bo, bom ponto. Eh, pro valor máximo, eh, cadê, cadê, cadê? Aqui, ó. Eh, esse é um ponto interessante. Eh, pra gente apresentar o valor máximo liberado, como ele não vem da do output da política de crédito, a gente já teria que computar essa informação eh para ela ser apresentada aqui. E aí a gente geralmente vai computar com os limitadores definidos pela política de crédito. a gente apresenta o valor máximo aqui e aí na mesa o pessoal pode eh ajustar esses limites e e fazer novas simulações, mas para eles é muito importante que o valor máximo liberado esteja aqui, tá?

  
  

### **00:54:59**

  

**Vinicius Rodrigues:** Eh, porque é isso que vai dar para eles o insumo para entender se aquele que se dá pro pro cliente seguir ou não com alguma oferta. Então a gente teria que fazer esse essa computação logo logo antes de de renderizar a tela ou outra alternativa já seria registrar isso ali dentro do subrecurso. Aí não sei se o que que vocês acham em relação a isso.

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** Não sei se ficou claro também para todo mundo.

**Gustavo Bertolino:** eu pensei assim que é assim que fosse derivar paraa mesa, esse campo já seria ali eh pego de alguma fonte ali da própria Lap, né, para ele já ser renderizado com o valor preenchido, né, para mesmo não ter dúvida ali quanto é o valor máximo.

**Renan Santos:** Se eu entendi, a gente tá falando do esse campo vir pré-pentido já com base no output da política,

**Gustavo Bertolino:** É porque a gente tem, é,

**Renan Santos:** só que ao invés de é ao invés de pegar o output da política é gravar na lap da política,

**Gustavo Bertolino:** é, mas e é,

**Renan Santos:** é isso?

**Gustavo Bertolino:** mas ele não vem como out da política.

  
  

### **00:55:53**

  

**Vinicius Rodrigues:** Então,

**Gustavo Bertolino:** Esse é o ponto,

**Vinicius Rodrigues:** eh,

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** a gente teria que computar, teria que bater em pricing e pegar o valor máximo liberado,

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** que é o que a gente faz hoje no proposal plan.

**Renan Santos:** É,

**Gustavo Bertolino:** Так.

**Renan Santos:** a gente vai ter um problema aí que ele vai vir por padrão nulo. A gente não sabe o valor máximo, não dá para vir zerado porque se ele vier zerado, ele vai influenciar na calculadora, né? Eh, ou a gente abre a tela e bate na calculadora a primeira vez já para pegar o valor máximo, que acho também não boa.

**Vinicius Rodrigues:** Eh, eu pensei em fazer isso lá ainda no no próprio proposal, quando ele quando ele tá quando ele tá tratando o output, quando ele tá registrando ali os outputs, ele já pode bater em pricing para computar essa informação. Então ali é ali é o us que a gente tá a gente tá fazendo tudo relacionado aos limitadores. Então nesse momento a gente já pode fazer esse cálculo do valor máximo também.

  
  

### **00:56:41**

  

**Renan Santos:** Acho vale, funciona.

**Gustavo Bertolino:** Mas o propos proposal plan vai ser antes dessa etapa aí de

**Vinicius Rodrigues:** É isso. Então a gente registra quando quando quando eles forem fazer a análise aqui pelo pelo backoffice, esse valor já vai est preenchido aí.

**Renan Santos:** É o retorno, retorno da política de crédito lá, né? tratamento quando a política de crédito rodar,

**Vinicius Rodrigues:** Isso.

**Renan Santos:** a gente faz isso.

**Vinicius Rodrigues:** Trat Isso. Perfeito. utamento do retorno da política de crédito. Perfeito.

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** Aí entra uma questão, tá? Eh, então a gente tem aqui, a gente vai ter o valor máximo, que é o valor máximo que pode ser editável na na pelo pelo analista. E temos também na na própria LAP um subrecurso que guarda o valor máximo liberado por pricing. Eh, a gente tem que ficar atento a esse a essas duas fontes, né? Uma fonte é editável pelo pelo pelo analista de crédito. A outra fonte diz e diz somente aquilo o valor máximo liberado por pricing. Então fica um pouco, pode causar um pouco de estranheza.

  
  

### **00:57:39**

  

**Vinicius Rodrigues:** A gente tem que entender se se ainda faz sentido a existência desse outro subrecurso. Cadê ele aqui?

**Renan Santos:** O outro que você tá falando é o Max Max Conditions lá, né?

**Vinicius Rodrigues:** Max conditions.

**Gustavo Bertolino:** Max approved conditions.

**Vinicius Rodrigues:** Max appr conditions.

**Renan Santos:** Max,

**Vinicius Rodrigues:** Onde que ele fica mesmo?

**Renan Santos:** para mim o Max Approved é a fonte da verdade, tá? para calculadora, para todas as outras, talvez eh menos a de crédito ali, tá? Mas para as outras calculadoras, eles têm que considerar só o que tá no máximo.

**Vinicius Rodrigues:** Não,

**Renan Santos:** É só que tá nesse conteú

**Vinicius Rodrigues:** mas então aí que aí que tá para as calculadoras posteriores, que é a a tela de oferta, a tela de a tela de de edição, eh tem que considerar o valor máximo que o analista definiu,

**Gustavo Bertolino:** Ah.

**Vinicius Rodrigues:** não o valor máximo que Pricing definiu.

**Renan Santos:** pricing considera o valor máximo que analista definiu, entendeu?

**Vinicius Rodrigues:** Não,

**Renan Santos:** Se o analista,

**Vinicius Rodrigues:** não.

**Renan Santos:** se o analista modificar o valor máximo, ele é um limitador,

  
  

### **00:58:24**

  

**Vinicius Rodrigues:** Ah, não, não,

**Renan Santos:** ele é o max ticket que a gente tava falando,

**Vinicius Rodrigues:** não, não, não, não, não. Enter. E mas Pricing já tem o Max Ticket.

**Renan Santos:** não. Ó, esse campo que você mostrou ali, que é o valor que ele que ele que ele tem na tela lá,

**Vinicius Rodrigues:** Aham. Ah, perfeito. Até tirei daqui.

**Renan Santos:** pera é a tela. Ah,

**Vinicius Rodrigues:** Ixe,

**Renan Santos:** você acho que trocou para ver aí.

**Vinicius Rodrigues:** sumiu. É.

**Renan Santos:** Mas enfim, aquele campo é o limitador, é o que Price vai considerar como limitador. Se a política retornar ele, por exemplo, com 20.000 1000 Pricing vai limitar a oferta em 20.000. É um limitador.

**Vinicius Rodrigues:** Ah,

**Renan Santos:** Eh,

**Vinicius Rodrigues:** legal.

**Renan Santos:** mas pode ser,

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** mas pode ser que, sei lá, você botou 20.000 ali e o por causa do LTV, o valor máximo que Pricing pega é 19. 19 é o que a gente considera, é o que vai est no max conditions lá, entendeu?

  
  

### **00:59:05**

  

**Renan Santos:** 19 é o máximo dele.

**Vinicius Rodrigues:** Tá bem.

**Renan Santos:** Mesmo que eu aceitasse um máximo de 20 aqui, seria isso?

**Vinicius Rodrigues:** Então hoje, então hoje já consigo parametrizar pring só, só só me liberar ofertas com valor máximo,

**Renan Santos:** Isso. Mas é o que eu falei, a nossa política atualmente não tem o campo valor máximo.

**Vinicius Rodrigues:** não? Beleza, mas já tem um parâmetro na na ali na calculadora de pricing.

**Renan Santos:** Tem, é sim, ele provavelmente tem aceita o input de valor máximo que é limitador.

**Vinicius Rodrigues:** Ah, boa. É,

**Renan Santos:** Não quer dizer,

**Vinicius Rodrigues:** vou dar uma vou dar uma olhada.

**Renan Santos:** não quer dizer que se você passar esse valor máximo, ele vai travar nele. Pode ser que ele travem menos de acordo com os outros valores.

**Vinicius Rodrigues:** Ah, não. Perfeito.

**Renan Santos:** Isso.

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Exato. Eu só quero garantir que não vai passar daquele valor. Pode falar, Renato.

**Renato Filippelli:** Eu me recordo que esse campo foi criado por Credit Card, se eu não me engano.

  
  

### **00:59:48**

  

**Renato Filippelli:** Aí não sei se só trazendo esse tema, o objeto max dos valores máximos aí foi criado por cartão de

**Vinicius Rodrigues:** Ah, p\*\*\*\*.

**Renato Filippelli:** crédito.

**Renan Santos:** O da Lápis você disse?

**Renato Filippelli:** É.

**Renan Santos:** O da lat foi?

**Renato Filippelli:** Okay.

**Renan Santos:** NR que fez,

**Renato Filippelli:** Eu

**Renan Santos:** eh, na verdade foi Edu, né? Não sei se ele tava fazendo para NR ou para cartão, mas acho que cartão não tem valor máximo lá. Eles não consideram, acho que era NR na época que eles entenderam que

**Renato Filippelli:** acho que era bom, enfim, mas talvez vale dar um uma sondada, se for mexer, utilizar ou não utilizar,

**Renan Santos:** não,

**Renato Filippelli:** o que que precisa fazer com essa

**Renan Santos:** mas a gente a gente usa já hoje, cara, esse Max Approve Conditions é o que a gente usa hoje como valor máximo nas calculadoras lá já, tá?

**Renato Filippelli:** Então, mas ele vem,

**Renan Santos:** Ele é isso.

**Renato Filippelli:** pelo que eu entendi, de retorno de política.

**Renan Santos:** Política retorna, não. Eh, política retorna um output,

**Renato Filippelli:** que não vamos ter aqui.

  
  

### **01:00:32**

  

**Renan Santos:** a gente bate em a gente bate em pricing. Pricing considera esse output e pring retorna uma oferta. O que a gente coloca aí é essa oferta de pricing.

**Renato Filippelli:** Uhum.

**Renan Santos:** É, é o que o proposal pleno faz, tá? proposal plena, ele preenche essa estrutura aí, max conditions.

**Vinicius Rodrigues:** Isso aqui a gente registra aqui o price ID recuperado daquele end point do max requestable var, coisa assim que a gente faz um proposal plan.

**Renan Santos:** Isso e se eu não e se eu não me engano esse total value também é o mesmo valor, vem de lá, tá?

**Vinicius Rodrigues:** É, é, a gente só parametriza com pricing,

**Renan Santos:** Como o valor da Isso,

**Vinicius Rodrigues:** igual a gente faz para conditions.

**Renan Santos:** a diferença do Max e do Conditions é que o Max ele para uma vez lá no proposal, né? Tipo no proposal plan, uma vez a gente faz ali, não mexe mais. E o outro é o que o cliente selecionou. Então o cliente pode selecionar valor menor e tal e fica no conditions daí, né, que é o separado desse max aí.

  
  

### **01:01:17**

  

**Gustavo Bertolino:** É.

**Renan Santos:** Não sei se é conditions o nome,

**Gustavo Bertolino:** Ah,

**Renan Santos:** mas é uma coisinha.

**Gustavo Bertolino:** então esse aí é calculado,

**Vinicius Rodrigues:** Não.

**Gustavo Bertolino:** o max approved conditions é calculado no no proposal plan. Eu passo que o conditions é é persistido na hora do do proposal choices, né?

**Vinicius Rodrigues:** Isso.

**Renan Santos:** Isso é tipo isso.

**Vinicius Rodrigues:** E ele é ele é

**Renan Santos:** O condicius é alterado. É ele que é alterado quando o cliente altera oferta no condus.

**Vinicius Rodrigues:** perfeito. Boa.

**Gustavo Bertolino:** Então a fonte pro max lá como limitador é esse max approval condition, certo?

**Vinicius Rodrigues:** Então,

**Renan Santos:** Pro man.

**Vinicius Rodrigues:** o que vai acontecer é que quando a gente for quando a gente for alimentar esse max conditions, a gente vai para na chamada que a gente faz para pring para obter o valor máximo que pric de oferta,

**Gustavo Bertolino:** Бляс.

**Vinicius Rodrigues:** a gente vai vai parametrizar com esse max ticket, que é o valor máximo que o lanista de crédito definiu. Aí a gente, então a gente parametriza pricing, pricing dá um retorno e a gente pega esse retorno para para alimentar o o max appro conditions da lap.

  
  

### **01:02:10**

  

**Vinicius Rodrigues:** Então, garantidamente o max appro conditions da LAP tá aderente ao máximo, ao máximo configurado pelo analista de crédito,

**Gustavo Bertolino:** Hum.

**Vinicius Rodrigues:** que pelo que eu entendi, acho que a ideia é essa, né?

**Gustavo Bertolino:** É, eu tô pensando mais no pré no pré-preenchimento ali, sabe? desse campo, qual que vai ser a fonte dele?

**Vinicius Rodrigues:** Nesse, fala esse campo aqui da tela.

**Gustavo Bertolino:** Isso. Volta lá no volta lá no no seu desenho. Esse campo aí max amount, a fonte dele vai ser o que foi obtido lá do do cálculo com Price no proposal plan, certo?

**Vinicius Rodrigues:** Perfeito. Mas aí a gente usa para alimentar esse campo.

**Gustavo Bertolino:** Isso.

**Vinicius Rodrigues:** Depois quando quando quando aí aí só um ponto interessante, quando o analista confirmar esses limitadores, que é quando ele aprovar aí essa após essa aprovação, a gente vai a gente vai fazer o papel No. posleno que é encontrar o valor máximo liberado para aquele cliente baseado nos nos limitadores que for que acabou de ser de ser aprovado.

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Aí sim a gente persiste naquele max approval conditions.

  
  

### **01:03:11**

  

**Vinicius Rodrigues:** Antes antes do antes do analista aprovar aqueles limitadores, tudo que a gente faz é dentro daqui desse subrecurso, porque ainda é um é um é um não é um rascunho, né? Mas ele ainda tá alterando e e tá e tá a eh apontando. Mas depois que ela aprovar, a gente escreve isso aqui em pedra. Então esse esses limitadores não mudam e vira o insumo pro proposal plan e para e pro e paraas próximas chamadas de pricing.

**Marcelo Rodrigues (Marcelinho):** até então em memória, né?

**Vinicius Rodrigues:** Até perfeito. Então então em memória. Exato, Marcelinho. Eh eh a gente a gente só escreve a gente só escreve esse limitador a gente só escreve na LAP

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** eh quando eles forem de fato eh aprovados ali pelo analista. Aí tem um detalhe, tá? que a gente tá, a gente tá prevendo escrever inicialmente o que já vem do output da política de crédito. Aí escreve a primeira vez, depois o analista pode sobescrever, mas aí depois que o analista sobreescreve, aí já não se altera mais, até porque o analista não atua novamente na limita nos limitadores e também não tem uma nova análise de crédito.

  
  

### **01:04:11**

  

**Vinicius Rodrigues:** Então a gente meio que escreve isso em pedra.

**Gustavo Bertolino:** Aí depois disso vai rodar o proposal plan de novo para pegar o valor novo, o valor máximo novo, certo?

**Vinicius Rodrigues:** Perfeito. Aí é o que vai é o que vai para dentro da lap.

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** Aí um um ponto aqui, acho que até pro Renato que não tava na na última cal, a gente não vai rodar o proposal plan, a gente vai a gente vai eh a etapa não a a etapa não acontece mais,

**Gustavo Bertolino:** tá, tá.

**Vinicius Rodrigues:** mas a o cálculo que é feito e tudo que fazia tudo que a gente fazia no proposal plame é refeito eh logo

**Gustavo Bertolino:** Perfeito.

**Vinicius Rodrigues:** após o análise aprovar ali a os limitadores.

**Renato Filippelli:** Mas feito aonde no application

**Vinicius Rodrigues:** Tudo dentro de proposito

**Marcelo Rodrigues (Marcelinho):** o o análise, né?

**Renato Filippelli:** propósito?

**Marcelo Rodrigues (Marcelinho):** Isso do dessa credit análise backofice aí,

**Vinicius Rodrigues:** isso.

**Gustavo Bertolino:** É dentro dessa etapa de crédit análise.

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** Entendi.

**Vinicius Rodrigues:** perfeito. Isso dentro do contexto ali da da análise de crédito manual do

  
  

### **01:04:57**

  

**Renato Filippelli:** Mas do componente l propôelo.

**Vinicius Rodrigues:** componente L proposalo.

**Renato Filippelli:** Ah, boa,

**Vinicius Rodrigues:** Isso

**Renato Filippelli:** boa,

**Gustavo Bertolino:** Ele que vai invocar os recálculos.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** boa.

**Vinicius Rodrigues:** boa. Acho que do da estrutura,

**Renato Filippelli:** Tá,

**Vinicius Rodrigues:** alguém tem alguma dúvida ou alguma ressalva dessa estrutura básica aqui?

**Renato Filippelli:** eu tenho algumas, mas acho que já tá na cabeça de vocês. mais dúvida que, desculpa, não li o refinamento,

**Vinicius Rodrigues:** Não, de boa.

**Renato Filippelli:** mas a gente prevê, você comentou que uma hora vai vir preenchida, outra hora não. Quer dizer,

**Vinicius Rodrigues:** Uhum.

**Renato Filippelli:** acho que output da política vai preencher. A gente precisa ter esses estados nesse subcurso, como tem no debit account, por exemplo, aprovado, preenchido, algo do tipo assim, ou não.

**Vinicius Rodrigues:** Bom.

**Renato Filippelli:** Como a gente não tem uma base e a a única base será essa, a gente precisa persistir o dado até que outro analista possa possa aprovar uma coisa que ainda não está aprovada. Não sei se me fiz entender.

**Vinicius Rodrigues:** Entendi.

  
  

### **01:05:51**

  

**Vinicius Rodrigues:** Você tá pensando mais ter um controle dessas informações,

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** é,

**Renato Filippelli:** É.

**Gustavo Bertolino:** eu propus um um uma estrutura de entende isso.

**Vinicius Rodrigues:** Угуm.

**Gustavo Bertolino:** por exemplo, Renato, onde a gente teria um rastreio do do que foi feito em cada uma dessas etapas. Então, por exemplo, ah, a etapa automática e depois em seguida teve uma atualização manual. Aí daria para pelo menos saber quais são quais foram as alterações ali.

**Renato Filippelli:** Ah, não, eu digo mais e a informação de fato. Vamos, vamos pensar assim, em algum momento a gente vai preencher esse subcurso.

**Gustavo Bertolino:** Uhum.

**Renato Filippelli:** É, ele só vai ser preenchido quando analista aprovar ou ele vai ter o estado de ainda em draft dessa informação de credit análise,

**Vinicius Rodrigues:** Ah,

**Renato Filippelli:** sabe?

**Vinicius Rodrigues:** boa. Agora ficou claro. Eh, quando a primeira vez que a gente escreve naquele subrecurso é baseado nos outputs da política de crédito. Eh, a gente faz isso porque, eh, para aproveitar o momento que a gente já tá tratando esses outpols para não ter que lê-los novamente depois.

  
  

### **01:06:52**

  

**Vinicius Rodrigues:** Então, a gente já grava ali quando o cliente,

**Renato Filippelli:** Mhm.

**Vinicius Rodrigues:** quando o analista tiver na tela fazendo eh ajustes aqui nos limitadores, eh esses ajustes, eles eh ess esses limitadores e que foram editados e e ainda não aprovados vão ser vão ser enviados como parâmetro da requisição para pricing, é via proposal, porque ainda não foi aprovado, então a gente não escreveu na LP ainda, então ele vai simulando. Nada foi escrito em PR, nada foi escrito na em eh na LAP.

**Gustavo Bertolino:** Так.

**Vinicius Rodrigues:** Então a gente vai fazer isso como query par ali mesmo, tá? Então tem três camadas para tem três camadas eh na hora de na hora de simular algo em proposal. Primeiro, ele vai considerar o que vem na requisição, porque pode ser o analista editando aqui antes de aprovar. Perfeito. Eh, a segunda camada ele tem que considerar aquilo que já tá registrado na LAP dentro daquele objeto ali de limitadores. E aí na a terceira opção, que é quando nenhuma dessas está disponível, é, pô, não parametrizo nada e considero que a parametrização vai acontecer automaticamente baseado no output da política de crédito, que é a as que são as primeiras execuções que a gente faz.

  
  

### **01:08:02**

  

**Vinicius Rodrigues:** Então, então, Renato, eh eh a a garantia de que é um limitador válido é baseado nesse nesse aprovar aqui mesmo, que a gente só escreve na lap depois que aprova, mas enquanto ele tá simulando, enquanto ele tá em draft, eh ele tá parametrizando aqui na requisição, entendeu? Então ele não tá lendo do direto da LAP.

**Renato Filippelli:** Eu achei que tava entendendo,

**Vinicius Rodrigues:** Não sei se ficou claro.

**Renato Filippelli:** agora no final não entendi. Credit análise,

**Vinicius Rodrigues:** Deixa eu ser preenchido porque essa tela

**Renato Filippelli:** ele vai ser preenchido comput da política para ir pro analista ou não?

**Vinicius Rodrigues:** já essa tela ela já vem com os limitadores pré-preenchidos.

**Renato Filippelli:** Beleza.

**Vinicius Rodrigues:** Beleza.

**Renato Filippelli:** Mas aí qual que é a diferença de isso está em draft, um pré-preenchimento ou de fato aprovado? Vai ter um estado, um status?

**Vinicius Rodrigues:** Ah, não tem. É, então a gente não planejou nenhum status ali dentro, tá?

**Renato Filippelli:** que a gente vai,

**Vinicius Rodrigues:** По

**Renato Filippelli:** como a gente vai garantir que essa informação é o que foi de fato paraa frente ou ela Eh

  
  

### **01:08:58**

  

**Gustavo Bertolino:** Ah, mas espera aí. Aí tem dois momentos. Antes quando ele fica em loop fazendo os testes ali com a calculadora e imputando os limitadores que ele quiser. E tem um outro aqui. Isso é préaprovação. Então quando ele não apertou o aprovar ainda, uma vez que ele fez todo esse loop e aí aprovou, aí a gente vai persistir e seguir paraa frente com esses limitadores que foram aprovados a partir de um acionamento ali de algum botão de aprovar. Entendo que essa vai ser a diferenciação entre draft e e limitadores eh limitadores persistidos ou permanentes.

**Renato Filippelli:** É, acho que falta um campo de falando disso em CR Calis.

**Vinicius Rodrigues:** aqui dentro aqui.

**Renato Filippelli:** É,

**Vinicius Rodrigues:** Mas é, mas esse esse campo e e você acha,

**Renato Filippelli:** um

**Vinicius Rodrigues:** acredita que ele vai ser só para dizer o estado desses limitadores?

**Renato Filippelli:** é se ele foi aprovado ou se ele tá pendente a aprovação ainda, tipo draft de fato que foi pré-preenchido, mas não foi aprovado por ninguém.

**Vinicius Rodrigues:** Mas é que aí que tem um detalhe, né?

  
  

### **01:10:00**

  

**Vinicius Rodrigues:** Esse eh quando tá pré-preenchido com output da política, ele meio que ele é meio que é um dado válido, porque foi a política que definiu, correto? É uma informação válida.

**Renato Filippelli:** Não sei, o analista não pode mudar.

**Vinicius Rodrigues:** Então aí beleza, é o segundo momento que é quando a analista muda. Aí também é um dado válido.

**Renato Filippelli:** Então aí o primeiro é draft e o segundo é o aprovado que ele finalizou. Realmente não sei se faz sentido, porque assim, eu não consigo enxergar se em que momento esse esse subrecurso tá sendo preenchido, se ele é verídico no estado final dele ou não, sabe? Ele não me diz nada sobre isso. Ele só tá sendo balde de informações. Eu não tenho um estado daquilo se se a LAP tá seguindo aquilo ou se ele tá com um status pendente da Lap seguir aquele esses limitadores, sabe?

**Vinicius Rodrigues:** Entendi. Eh, a gente tava muito baseado no fato de que a primeira escrita, como ela é baseada no output, então a gente considerou válida, porque foi a política, a política que que que decidiu aqueles limitadores.

  
  

### **01:10:58**

  

**Renato Filippelli:** Pensa, desculpa, pensa em débitos account, mesmo conceito ali, tá? vai ter uma política que gera o usuário preenche, draft, processing,

**Gustavo Bertolino:** Так.

**Renato Filippelli:** em algum momento ele é finalizado ou rejeitado. Então aquele subrecurso, o item, a gente sabe o que que aconteceu com aquele item,

**Vinicius Rodrigues:** Mhm.

**Renato Filippelli:** se ele foi para frente ou se ele tá num status intermediário ainda, por exemplo.

**Vinicius Rodrigues:** É, mas mas é porque eh dados bancários ele e primeiro imputa, depois a gente valida. Aqui a gente tem a garantia de que só eh quando imputar já é imputação depois da aprovação da mesa. Não tem um estado intermediário desses adas.

**Renato Filippelli:** Aí eu tô na dúvida de novo no na minha pergunta. a o com output da política, a gente já vai preencher esse subcurso,

**Gustavo Bertolino:** vai e pode ir direto ou não. Aí, tipo, se ele já for direto, esse esse dado já é válido. Se ele for para cair pra mesa, só depois da mesa ter aprovado. M.

**Renato Filippelli:** tá? Então ele pode ir com status aprovado de política e não precisar de uma atuação, né?

  
  

### **01:11:59**

  

**Renato Filippelli:** M.

**Vinicius Rodrigues:** Isso. Yeah.

**Gustavo Bertolino:** Nesse nesse caso os limitadores que estiverem lá e avan e o e e esse essa proposta avançar a análise automática são aqueles limitadores que vão ser a fonte da verdade ali. Mas

**Renato Filippelli:** Mas a gente não consegue diferenciar se um gray zone e ele tá no meio do caminho ainda.

**Gustavo Bertolino:** se deu wayon, ele tá ele tá em draft ainda, né?

**Vinicius Rodrigues:** Não,

**Gustavo Bertolino:** Então essa pré-del

**Renato Filippelli:** Não,

**Vinicius Rodrigues:** mas é então isso.

**Renato Filippelli:** ele pode ter aprovado depois.

**Vinicius Rodrigues:** Mas é porque tem tem um ponto importante aqui, tá? O gray zone da polícia de crédito não é não é um grayzone dos limitadores, é um grayzone de alguma geralmente de alguma coisa relacionado ao perfil do cliente, por isso que deriva paraa mesa. Aí dentro da mesa ele ainda tem a oportunidade de ajustar esses limitadores. Mas o GRON geralmente não é porque a gente não conseguiu encontrar um limitador, até porque a maior parte dos limitadores eles são quase que defult.

**Renato Filippelli:** Eh, para mim tá só faltando esse estado nesse se tem alguma aprovação ou não.

  
  

### **01:12:53**

  

**Renato Filippelli:** Se ele vai aprovado direto e não tem alteração por nenhum na lista ou está faltando

**Vinicius Rodrigues:** Ага.

**Renato Filippelli:** ainda aprovar esses limitadores ou essa etapa, ter essa marcação, sabe? Não sei, eu tô sentindo isso.

**Gustavo Bertolino:** Mas eh, mas por que assim os steps e os status steps já não são suficientes, porque assim, se ele se ele só passou pela AC automática, o que for persistido ali é o é o consolidado. Se ele entrar e se a se a se a política se a se a C automática da Grey Zone, ele vai cair pra mesa. Nesse momento, o que tem de limitador ali, seja qual for, ele tá em draft. Uma vez que passou dessa mesa, passou pela etapa da mesa, ele sai de draft e vai para consolidado.

**Renato Filippelli:** E ser online na etapa de contrato alterar os limitadores.

**Gustavo Bertolino:** Se eu em tapa de contrato alterar os limitadores. Só se tiver,

**Vinicius Rodrigues:** Mas aí

**Gustavo Bertolino:** só se tiver alguma alguma tarefa que abra de novo o, o formulário de limitadores, né?

**Vinicius Rodrigues:** a a a tarefa da análise de crédito, né?

  
  

### **01:13:51**

  

**Renato Filippelli:** E a gente não precisa ter o estado dessa de dessa análise de crédito se de fato ela

**Gustavo Bertolino:** Você

**Renato Filippelli:** foi concluída ou aprovada. No caso, é que eu penso assim, se o fluxo ideal sem análise de crédito,

**Gustavo Bertolino:** quer um status do limitador, certo? Quanto ao ao estado do limitador, certo?

**Renato Filippelli:** sim,

**Gustavo Bertolino:** E porque os status dois steps não não seriam suficientes?

**Renato Filippelli:** porque ele porque ele não garante que esse conjunto de formações está fechado.

**Gustavo Bertolino:** Garante, porque se eu tiver em GR zone na mesa, ele não tá fechado ainda.

**Renato Filippelli:** Então, mas a como que a gente sabe disso?

**Gustavo Bertolino:** Eu eu sei porque o o a os status dos steps vão me dizer, né? Ele tá no step eh análise de crédito manual, então ele tá na ele tá na análise da mesma. Então aquele tudo que tiver de limitadores ali, ele tá em draft.

**Renato Filippelli:** É que o step não condiz com a LAP de fato, né? Tipo, não, que que eu quero dizer assim,

**Gustavo Bertolino:** É.

  
  

### **01:14:44**

  

**Renato Filippelli:** os super recursos que a gente tem não é muito linkado aos steps da LAP.

**Gustavo Bertolino:** Ele ele pode ter outros steps em paralelo, mas uma vez que ele tiver análise de crédito manual como step ali, garantidamente ele vai estar com os limitadores ali em estado. Yeah. provisório ainda.

**Vinicius Rodrigues:** Sim, mas e acho que eu entendi o ponto do Renato no sentido de que enquanto tá na mesa, eu não devo considerar esses dados como como não é consolidado.

**Gustavo Bertolino:** Exato. não é consolidado.

**Vinicius Rodrigues:** Mas beleza. Aí enquanto tiver em draft, qual que é o impacto disso nas calculadoras? O que que a gente vai fazer? Pô, bati aqui, vou vou vou fazer um cálculo em pricing, bati nos limitadores da LAP, vi que tá em draft, eu vou ter um fallback ou eu eu vou dizer que eu não não consigo calcular? Esse controle de estado vai servir para quê?

**Renato Filippelli:** para de no meu entendimento, se for automático, sem passar pelo analista,

**Vinicius Rodrigues:** Uhum.

**Renato Filippelli:** ele vai fech ele vai ser criado e fechado já com status cl completed,

  
  

### **01:15:39**

  

**Vinicius Rodrigues:** Aprovado.

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** Perfeito. Faz sentido. Uhum.

**Renato Filippelli:** sei lá.

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** Uhum.

**Renato Filippelli:** E se tiver na mesa, ele só vai ser fechado quando o analista clicar em aprovar, porque ele vai precisar fazer alguma coisa.

**Vinicius Rodrigues:** Perfeito.

**Renato Filippelli:** Aí ele pode alterar ou não, mas ele pode,

**Vinicius Rodrigues:** Perfeito.

**Renato Filippelli:** ele tem essa opção.

**Vinicius Rodrigues:** Não, perfeito.

**Gustavo Bertolino:** Aí,

**Vinicius Rodrigues:** Faz sentido.

**Gustavo Bertolino:** aí seria um estado para esses objetos todos, tanto limites como bast.

**Renato Filippelli:** Eu acho que é macro, né? É, no caso é pelo cara de análise.

**Vinicius Rodrigues:** É um um estado para pro objeto todo,

**Gustavo Bertolino:** Uhum.

**Renato Filippelli:** É um status dele.

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** É, eu acho que não prejudica, só favorece, né?

**Vinicius Rodrigues:** É.

**Gustavo Bertolino:** Então,

**Vinicius Rodrigues:** Não, mas aí eu fiz a segunda pergunta que é agora a gente tem um controle de estado. O que que esse esse controle impacta nas nas chamadas para pring? Vamos supor que eu fiz eu eu tentei fazer uma simulação enquanto eu tava em draft.

  
  

### **01:16:25**

  

**Vinicius Rodrigues:** O que vai acontecer? Eu não devo usar esses limitadores e devo e devo só considerar o que vem da política ou a calculadora vai dar um erro dizendo que não há limitadores definidas?

**Gustavo Bertolino:** Угуm.

**Renato Filippelli:** Que cenário que o no na tela entendente do status, mas pro cliente esse limitador tem que tá aprovado já.

**Vinicius Rodrigues:** Tem que tá provado.

**Renato Filippelli:** Então, talvez no na tela que o cliente seleciona as opções ali, né,

**Vinicius Rodrigues:** Uhum.

**Renato Filippelli:** ele tem que validar, ele tem que pegar os os limitadores que estejam aprovados somente em draft. Ele não deveria nem cair para ele, porque não tem ainda a aprovação de análise de crédito, né?

**Vinicius Rodrigues:** Ah, bo

**Gustavo Bertolino:** Qualquer cálculo posterior que vier ao longo da esteira e que for feito pelo cliente ali, vai ter que usar somente o que o que tiver status aprovado, certo?

**Vinicius Rodrigues:** não,

**Renato Filippelli:** Isso em teoria ele não chega nessa etapa,

**Vinicius Rodrigues:** mas Aham.

**Renato Filippelli:** né?

**Vinicius Rodrigues:** É isso aí.

**Renato Filippelli:** A gente tá garantindo que o que ele tenha limitadores, que agora a nossa base de limitadores tá na Lápia.

  
  

### **01:17:28**

  

**Renato Filippelli:** A gente precisa garantir o estado dela.

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** Não.

**Renato Filippelli:** Ela tem que ter um estado fechado para o cliente conseguir fazer alguma coisa.

**Vinicius Rodrigues:** Não, boa. Legal. Inclusive eu não havia considerado esses status justamente porque pelo que a gente acabou de falar, na teoria não vai chegar pro cliente antes do antes do analista aprovar, por exemplo. Então,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** o orquestrador já tem uma garantia de que, pô, as coisas não vão acontecer fora de ordem. Eh, mas é interessante ter o status ali de uma uma forma da gente

**Gustavo Bertolino:** é um guard rails a mais para essas etapas de oferta e depois revisão de proposta,

**Vinicius Rodrigues:** não.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Perfeito. Um controle de está

**Renato Filippelli:** ou dá algum bug que a gente não tá prevendo e, sei lá, dispara alguma etapa, o cliente já tá fazendo um monte de coisa e onde não deveria.

**Vinicius Rodrigues:** não.

**Gustavo Bertolino:** Boa.

**Vinicius Rodrigues:** Perfeito. Não faz sentido.

**Gustavo Bertolino:** Faz sentido.

**Vinicius Rodrigues:** Análise de créditos. Boa.

  
  

### **01:18:11**

  

**Renato Filippelli:** Aí a gente tem o audit, né, o objeto audit nesse sobre recurso também.

**Gustavo Bertolino:** Foi o mesmo ponto que eu levantei.

**Vinicius Rodrigues:** Então é boa.

**Gustavo Bertolino:** Fala aí, V.

**Vinicius Rodrigues:** Go. Acho que é que o Gustavo e o Marcelinhotavam debatendo sobre isso, né? Eh, como é um subrecurso da LP, teoricamente tem o audit padrão da LP, né? que diz quem foi que alterou a LAP e a e a versão.

**Renato Filippelli:** Ah, uma dúvida,

**Vinicius Rodrigues:** Eh,

**Renato Filippelli:** deixa eu tentar antecipar. É, se alterar esse subcurso,

**Vinicius Rodrigues:** Aham.

**Renato Filippelli:** ele altera a versão da LAP.

**Vinicius Rodrigues:** Altera,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** ele entra dentro daquele ver lá.

**Renato Filippelli:** E no get geral da Lap ele traz a informação desse subcurso.

**Vinicius Rodrigues:** Perfeito. Traz assim.

**Renato Filippelli:** Então tá respondido.

**Vinicius Rodrigues:** Aí, aí, aí tem que tem um questionamento do do Gustavo aqui que é sobre ter um histórico de de atualizações. Mas você quer falar um pouco mais, Gu?

**Gustavo Bertolino:** Não, eu acho que dado que a gente vai ter o status agora e já tem os audits ali da própria LAP, eu entendo que esses históricos seriam o histórico, né, de de rastrei, ele seria um pouco seria redundante na min na minha visão, tá?

  
  

### **01:19:10**

  

**Renato Filippelli:** É, a gente consegue pegar o que que foi alterado.

**Gustavo Bertolino:** Uhum.

**Renato Filippelli:** Acho que não tem problema.

**Vinicius Rodrigues:** Isso é para um futuro audit foi o que eu comentei aqui também,

**Gustavo Bertolino:** Isso aí. Eh,

**Vinicius Rodrigues:** tá? Que para um audit, pô, com a lap inteira versionada, apesar de ser difícil, né? Porque eu tenho, eu só tenho a versão, mas eu ainda consigo rastrear todas as mudanças feitas, né? Eh, não precisa talvez dessa ideia do Marcelin aqui que é um facilitador para trazer para dentro do subcurso as versões que foram alteradas. É uma facilidade, mas a mas sem ela eu ainda consigo fazer o rastreio das modificações. Boa, pô, galera, então acho que eu vou seguir com essa estrutura, tá? Vou só complementar com esse status aí e com esse controle. Eh,

**Renato Filippelli:** Ô Vini, só mais uma dúvida.

**Vinicius Rodrigues:** pode falar.

**Renato Filippelli:** Motores está sabendo disso?

**Vinicius Rodrigues:** Oi, desculpa.

**Renato Filippelli:** motores ou risco.

**Vinicius Rodrigues:** tá tá sabendo. Eh, a Tati já alinhou alguns pontos ali com motores.

  
  

### **01:20:05**

  

**Vinicius Rodrigues:** Eh, o Marcelinho já fez um alinhamento prévio com Marcelo em relação à gente parametrizar eh a as chamadas para pricing. Inclusive o Marcelo a princípio ficou, pô, induziu mais ir por política, né, que é como feito hoje, mas depois que deu todo contexto, entendeu que vai ter uma analista de crédito modificando, eh, acabaram cedendo ali pela parametrização, eh, eh, na chamada. Agora, quanto a risco, eu vou posso alinhar com o Renan, tá? Você vê algum Ah, tem riscos associados aqui, né? São riscos associados a a ter alguém modificando os limitadores, né? Mas como já temos isso na na esteira antiga, acho que isso já algo comprado, né? Tipo, eles já esperar, já sabem que existe essa operação de edição de limitadores, mas eu vou só bater o pé ali com o Renan para confirmar essas informações.

**Renato Filippelli:** Eh, Mais o que eu dig motores de risco. É mais porque hoje eles têm um dos limitadores específicos fixados ali, né? E agora em teoria eles vão precisar de algum momento consultar os limitadores que a proposta tem que ser diferente do que eles têm hard code de no crio.

  
  

### **01:21:15**

  

**Renato Filippelli:** Então não sei se tem na formalization análisis algum double check com limitador que estava em AC. A AC não,

**Vinicius Rodrigues:** Isso análise de crédito, né?

**Renato Filippelli:** que não vai ser mais a fonte da verdade, sabe?

**Vinicius Rodrigues:** Perfeito. Boa. Eh, os eh os limitadores fixos a gente não vai modificar, tá? O o aqueles aqueles esses que eu comentei já são os limitadores que hoje já podem ser sobrescritos se eu parametrizar a chamada para pring. Inclusive, o Marcelinho já fez até um teste e de fato eh se eu não parametrizo, ele ele considera o que vem do outro disput da política. Se eu parametrizo, ele considera esse esse novo valor, eh, que é o que o Marcelinho alinhou com o Marcelo lá de crédito, tá?

**Renato Filippelli:** muito Marcelo, né?

**Vinicius Rodrigues:** Muito Marcela. Tem um Marcelinho e tem um Marcela.

**Renato Filippelli:** Mas eu talvez vale só dar um recap, da gente deixar notado que com, eu acho que é mais com risco, o time de riscos ali da Bruna, né?

**Vinicius Rodrigues:** Uhum.

**Renato Filippelli:** se a gente ainda faz alguma validação, revalidação desses limitadores em alguma outra política, porque se fizer, a gente precisa garantir que seja pego a informação que está nessa nova estrutura, porque se eles usarem que tá na antiga,

  
  

### **01:22:22**

  

**Vinicius Rodrigues:** Pô, perfeito, cara.

**Renato Filippelli:** pode ter casos que você entendeu o que eu acredito?

**Vinicius Rodrigues:** Aham, entendi. Uhum. Não, bom, bom ponto. Eh, talvez a política de contrato faça algum double check. Aí é importante considerar que o valor foi sobrescrito pelo analista, né?

**Renato Filippelli:** É, ele tem que pegar uma informação atualizada que não vai ser mais dele.

**Vinicius Rodrigues:** Perfeito. Não. Ótimo.

**Gustavo Bertolino:** Mas aí a a política pegaria isso via driver da lap?

**Renato Filippelli:** É, entend que a gente precisaria adicionar no eu não lembro qual que é a plataforma que faz o depar ali pro crio,

**Vinicius Rodrigues:** Uhum.

**Renato Filippelli:** mas adicionar essas informações ali no comput.

**Vinicius Rodrigues:** Não. Bom, bom ponto. Eu eu eu eu chuto aqui que eles não não validem nada de crédito, mas se validarem realmente tem esse tem esse ponto aí de que eles vão ter que consultar os dados novos via driver.

**Renato Filippelli:** Boa.

**Vinicius Rodrigues:** Pô,

**Renato Filippelli:** Parei de pausar.

**Vinicius Rodrigues:** perfeito. Não, tranquilo. Ajudou demais, pô.

**Renato Filippelli:** Valeu,

**Vinicius Rodrigues:** É isso. Valeu, gente. Muito obrigado. Então,

**Gustavo Bertolino:** Valeu,

**Vinicius Rodrigues:** at mais.

**Gustavo Bertolino:** pessoal. Bom trabalho.

  
  

### **A transcrição foi encerrada após 01:23:22**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr