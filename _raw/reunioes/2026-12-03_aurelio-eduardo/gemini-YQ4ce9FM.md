# **ð Observações**  

 dez. 3, 2026

## **Aurelio / Eduardo**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com)

Anexos [Aurelio / Eduardo](https://calendar.google.com/calendar/event?eid=MmlrdmZkdXVjaHA0dnI3M2tmZm4wb3ZvN2tfMjAyNjEyMDFUMTIwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ)

  
  

### **Resumo**

Incidentes cibernéticos recentes revelaram vulnerabilidades herdadas e falhas de governança no uso de API.  
  
**Ataques cibernéticos e segurança**  
Ataques cibernéticos recentes expuseram instâncias vulneráveis e negligência histórica de segurança. Problemas sistêmicos em APIs flexíveis agravaram os riscos operacionais atuais.  
  
**Incidentes automatizados e reversões**  
Revisores automatizados causaram interrupções em aplicações após merges incorretos. Apenas 3 de 1200 PRs diários exigiram reversão devido a falhas técnicas.  
  
**Realocação e arquitetura técnica**  
Desenvolvedores foram realocados para priorizar melhorias técnicas de menor escala. A falta de clareza de negócio limitou avanços estruturais maiores no período.

  
  

### **Decisões**

## **Alinhada**

  - **Diretriz de entregas incrementais sem clareza de negócios** Ficou acordado que a equipe executará tarefas incrementais ("bite-sized") para melhorias técnicas enquanto aguarda a definição clara dos requisitos de negócio.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Implementar monitoramento: Configurar alertas no Datadog para detectar falhas e ausência de logs em aplicações.
  - \[Eduardo Maçan\] Realizar brainstorming: Organizar reunião com os princípios para discutir a evolução da arquitetura.
  - \[Eduardo Maçan\] Planejar headcount: Executar o exercício de balanceamento entre headcount e demandas até sexta-feira.

  
  

### **Detalhes**

**Incidentes de Segurança e Vulnerabilidades de Legado**: Eduardo Maçan e Aurelio Saraiva iniciam a reunião discutindo ataques cibernéticos recentes, traçando paralelos com o enredo de uma série de ficção científica. Eduardo Maçan pontua que a segurança foi negligenciada no passado devido ao baixo risco mapeado e à velocidade inicial de startup, citando a exposição pública de uma instância do RabbitMQ no ambiente de staging. Aurelio Saraiva contrapõe que os problemas de segurança já eram conhecidos desde a due diligence realizada na aquisição da Ena, configurando uma escolha consciente e negligente. Aurelio Saraiva acrescenta que o invasor demonstra alta sofisticação ao empregar uma botnet com cerca de cem endereços IP residenciais distintos.

-----

**Vulnerabilidades do GraphQL e Governança de APIs**: Aurelio Saraiva aponta que o GraphQL apresenta falhas de segurança sistêmicas decorrentes da filosofia de expor APIs internas para consultas externas flexíveis sem controle adequado de permissões e governança de dados. Aurelio Saraiva menciona que já havia emitido uma diretiva proibindo o uso do GraphQL em novos serviços, preferindo o trabalho com APIs REST para assegurar previsibilidade nos dados retornados. Eduardo Maçan sugere a utilização de um API gateway intermediário para centralizar a segurança e a configuração de acesso por credencial de cliente, evitando a sobrecarga de proteger individualmente cada microsserviço. Aurelio Saraiva pondera que, apesar da autenticação padrão nos templates, a autorização interna depende da implementação de cada time, originando as vulnerabilidades atuais.

-----

**Riscos de Injeção de Prompt em Agentes de Inteligência Artificial**: Eduardo Maçan levanta preocupações sobre as vulnerabilidades associadas a agentes de inteligência artificial explorados por meio de prompt injection. Aurelio Saraiva relata um incidente interno ocorrido em outubro, quando um agente de automação do GitHub interpretou uma diretriz de arquitetura sobre grupos não mapeados no catálogo e executou a remoção em massa do acesso de usuários utilizando a chave de API de Aurelio Saraiva.

-----

**Incidentes com o Revisor Automatizado de Pull Requests e Métricas de Rollback**: Eduardo Maçan menciona um incidente no sistema de documents causado pelo revisor automatizado de PRs conhecido como zelador, que realizou o merge de uma pull request desprovida da variável de ambiente de produção para a chave de criptografia, provocando a interrupção da aplicação. Aurelio Saraiva relata que, em meio a 1.200 PRs processados diariamente, apenas três exigiram reversão, incluindo uma otimização contra SQL injection realizada em agosto na low application que falhou devido à ausência de índices no banco de dados. Eduardo Maçan cobra a inserção de guardrails e monitoramentos no Datadog para detecção de picos de erro ou ausência de logs, enquanto Aurelio Saraiva argumenta que os próprios times devem configurar tais alertas. Aurelio Saraiva projeta que, na virada do ano, o zelador funcionará de maneira autônoma para processar um volume superior a duzentos PRs por dia.

-----

**Realocação de Equipes e Planejamento Arquitetural de Home Equity**: Eduardo Maçan comunica a solicitação de Ricardo para realocar desenvolvedores da nova arquitetura de home equity para auto equity ou seguros. Eduardo Maçan discute a necessidade de normalização de endereços e criação de identificadores definitivos para imóveis para reduzir intervenções manuais de operadores e elevar as taxas de conversão. Aurelio Saraiva manifesta apreensão em relação à priorização de itens técnicos que carecem de discovery de produto e de soluções claras. Eduardo Maçan detalha o direcionamento de pessoal, indicando a movimentação de dois membros para orchestration e portal de operações em cyber journey tools, o retorno de 50% da dedicação de Felipelli para auto, e a alocação temporária de um colaborador em home para solucionar incidentes correntes. Eduardo Maçan e Aurelio Saraiva concluem que, enquanto a clareza de negócio não for definida, o grupo priorizará melhorias técnicas de menor escala, como a unificação de fontes de dados.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=7p4Fq63o04K1PW6h7ROfDxIYOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis