# **ð Observações**  

 set. 11, 2026

## **core-component- tech alignment**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Mateus Alcova](mailto:mateus.alcova@creditas.com) [~~Renan Santos~~](mailto:renan.santos2@creditas.com)

Anexos [core-component- tech alignment](https://calendar.google.com/calendar/event?eid=OWNnNWl0ZWIxNG83ZXBsNHRwbnFlamRjdTZfMjAyNjA5MTFUMTIxNTAwWiByZW5hdG8uZmlsaXBwZWxsaUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1KKItQ-20AChQNg-hBhdthAlJtsyDA5rI81z17iUU6Z8/edit?usp=drive_web&tab=t.orzy9cfeu3eg) [Gravação](https://drive.google.com/file/d/1E-DUf4TYr4hbFH7LflaThXLMFCI3FPAR/view?usp=drive_web) 

  
  

### **Resumo**

Reunião abordou domínios arquiteturais via organização de sistemas e governança técnica.  
  
**Organização de Domínios e Sistemas**  
Apresentação estruturou domínios em categorias core, suporte e genérico. Estratégia prevê descontinuar 145 aplicações para aumentar a velocidade de entrega.  
  
**Arquitetura e Governança de Código**  
Debateu-se a independência dos domínios em relação à estrutura organizacional. Governança implementará planilha unificada para bloquear pull requests com proprietários incorretos.  
  
**Pilares de Longo Prazo**  
Lideranças discutiram a proteção da arquitetura frente a pressões por entregas imediatas. Pilares fundamentais do orquestrador devem ser rigidamente mantidos.

  
  

### **Decisões**

## **Alinhada**

  - **Alocação de domínios para cartão de crédito** Ficou alinhado que a integração de cartão de crédito pertence ao domínio Bank e a originação ao Product Long Model.
  - **Espelhamento automático de times via Backstage** A criação de times no GitHub será automatizada via Backstage com base em planilha centralizada, bloqueando PRs com referências incorretas de times.
  - **Restrição de chamadas diretas do orquestrador** Ficou definido como inadmissível que o orquestrador realize chamadas diretas a APIs externas em vez de passar por uma aplicação do contexto correto.
  - **Relatórios de pressure test no Developer Hub** Os relatórios de pressure test serão gerados via workflow no GitHub e commitados em arquivos markdown para exibição no Developer Hub.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Configurar Code Owners: Espelhar a estrutura de times do Backstage no GitHub utilizando a planilha de organização da Ana Lu. Forçar a associação correta entre aplicações e squads para garantir permissões de aprovação de código.
  - \[Marcelo Rodrigues (Marcelinho)\] Alinhar Orquestrador: Realizar uma reunião dedicada para discutir o funcionamento do orquestrador. Avaliar a necessidade de expansão do domínio de Person para a resolução de roteamento de fluxos.
  - \[Marcelo Rodrigues (Marcelinho)\] Planejar relatórios: Adicionar ao roadmap a criação de um fluxo CI para gerar resultados de testes de carga, comitar os arquivos em Markdown no repositório e disponibilizar os dados no Developer Hub.
  - \[Marcelo Rodrigues (Marcelinho)\] Configurar credenciais: Definir um usuário ou token apropriado para permitir que o bot de CI realize commits automáticos nos repositórios durante os testes em ambiente de stage.

  
  

### **Detalhes**

  - **Organização de Domínios e Sistemas da Creditas**: Aurelio Saraiva apresentou o documento ADR de organização de domínios da Creditas, estruturado em três categorias: core (diferencial), suporte (necessário, mas não diferencial) e genérico/commodity (substituível). Atualmente, o ecossistema conta com 535 aplicações em produção, 55 experimentais e 236 repositórios considerados depreciados que devem ser descontinuados. Aurelio Saraiva explicou que cada aplicação pertence a um único domínio e sistema, existindo exceções apenas para estruturas de monorepos como backoffice e customer journey.
  - **Arquitetura do Novo Produto de Cartão de Crédito**: Renato Filippelli levantou um caso prático sobre o novo produto de cartão de crédito no que tange à gestão de linha de crédito e garantia. Aurelio Saraiva esclareceu que a integração com o Bank atua na camada commodity, enquanto a originação de cartão de crédito pertence ao Product Long Model (core). Marcelo Rodrigues (Marcelinho) e Aurelio Saraiva concordaram na necessidade de um serviço adicional separado para conectar as pontas sem misturar contextos de domínio.
  - **Independência entre Domínios e Estrutura Organizacional**: Aurelio Saraiva afirmou que a arquitetura de domínios não seguirá a estrutura de times para evitar anomalias decorrentes de reestruturações organizacionais frequentes. Sobre a governança de código, Aurelio Saraiva informou que será implementada uma planilha unificada com dados de squads e usuários para espelhar automaticamente os times no Backstage e no GitHub, bloqueando pull requests em aplicações que apresentem referências incorretas de proprietários.
  - **Controle e Escalabilidade de Domínios nas Demandas Diárias**: Renato Filippelli questionou como identificar o domínio correto no dia a dia para evitar o acoplamento indevido de regras de negócio em aplicações existentes. Aurelio Saraiva respondeu que o controle diário é complexo e depende da senioridade e maturidade das lideranças de cada time, recomendando escalar divergências arquiteturais para Aurelio Saraiva, Zanon ou Edu.
  - **Redução de Aplicações e Volumetria do Banco de Dados**: Aurelio Saraiva detalhou a estratégia de enxugar o ecossistema descontinuando cerca de 145 aplicações (com migrações de auto e seguros eliminando grande parte desse volume), o que aumentará a velocidade de entrega. Marcelo Rodrigues (Marcelinho) destacou que o banco de dados histórico da Creditas possui 1 terabyte de dados sem expurgo, armazenando todas as versões de APIs e etapas, o que exigirá atenção futura com estratégias de armazenamento secundário.
  - **Contextualização de Garantias e Alinhamento com Áreas de Negócio**: Renato Filippelli questionou se a modelagem técnica deveria partir de uma visão de negócio e produtos (como veículos, imóveis e FGTS/salário). Aurelio Saraiva ponderou que as áreas de negócio mudam frequentemente de nome (CX, Service, Customer Experience, Finops, Collection) conforme o momento, tornando inviável estruturar a arquitetura estritamente com base no organograma de negócio, cabendo à liderança de engenharia e produto manter a consistência.
  - **Proteção dos Pilares de Arquitetura de Longo Prazo frente a Demandas Imediatas**: Renato Filippelli e Marcelo Rodrigues (Marcelinho) apontaram que a pressão por entregas imediatas e taxas de conversão muitas vezes eclipsa a evolução arquitetural de médio e longo prazo. Aurelio Saraiva concordou, mas ressaltou que os pilares fundamentais — como a base do orquestrador baseada em Low Application com tarefas de backoffice, custom e automática — devem ser rigidamente mantidos, proibindo desvios críticos de rota, a exemplo de chamadas diretas do orquestrador a sistemas externos sem passar pelas aplicações adequadas.
  - **Correção de Exceções em Dados Bancários e ISPB**: Mateus Alcova relatou um erro em produção onde instituições financeiras fora do código de compensação (Comp) geravam exceções silenciosas na Low Application por ausência do nome do banco. Renato Filippelli e Mateus Alcova apontaram que a política do Motor deve retornar essa informação padronizada. Marcelo Rodrigues (Marcelinho) e Aurelio Saraiva discutiram a criação de parâmetros condicionais por produto (como flags para autoect) para conter débitos técnicos de forma centralizada em vez de espalhada.
  - **Planejamento da Arquitetura de Consignado e Modernização do Backoffice**: Renato Filippelli comentou sobre o uso de widgets de assinatura em tela e a arquitetura de benefícios. Aurelio Saraiva informou que a integração do fluxo de consignado ao orquestrador da Low Application está planejada no radar de Nalu para o quarto trimestre (Q4). Além disso, Aurelio Saraiva planeja utilizar inteligência artificial para descontinuar e enxugar o módulo de consignado dentro da plataforma de backoffice, migrando-o para a estrutura padronizada já existente.
  - **Integração de Relatórios de Pressure Test no Developer Hub**: Marcelo Rodrigues (Marcelinho) propôs automatizar a publicação dos relatórios de pressure test no Developer Hub (Backstage) utilizando fluxos de trabalho no GitHub Actions para gerar arquivos Markdown e realizar commits automáticos na branch master. Aurelio Saraiva validou a abordagem técnica, sugerindo o uso de workflows similares aos da Open API, enquanto Marcelo Rodrigues alinhou a necessidade de configurar credenciais e tokens adequados no ambiente de staging.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=sNKTw6wG0_Cm024pOfmqDxIPOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 11, 2026

## **core-component- tech alignment - Transcrição**

### **00:00:09**

  

**Renato Filippelli:** Ja.

**Marcelo Rodrigues (Marcelinho):** E aí, bom dia.

**Renato Filippelli:** Beleza.

**Marcelo Rodrigues (Marcelinho):** Beleza aí,

**Renato Filippelli:** Beleza. Deixa eu parar a transcrição aqui.

  
  

### **A transcrição foi encerrada após 00:02:14**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr