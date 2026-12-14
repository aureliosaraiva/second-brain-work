# **ð Observações**  

 dez. 4, 2026

## **Sync Eng BUs**

convidado [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br)

Anexos [Sync Eng BUs](https://calendar.google.com/calendar/event?eid=NDZxcmV1ZGMzNnAwMXA2cGoxOXBzaXBxbmpfMjAyNjEyMDRUMTkwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Notes - \[Proposta\] Sync Eng BUs](https://docs.google.com/document/d/1neCOqO4BCcaRv7r6u75pFhRyPkK0V6tKk8ekJys9DQQ/edit)

  
  

### **Resumo**

Reunião abordou o planejamento estratégico e a reestruturação de equipes, com foco em segurança da informação.  
  
**Planejamento e Alocação de Equipes**  
Planejamento anual prevê projetos de arquitetura e iniciativas paralelas para experimentação. Alocação de pessoas funcionará de forma dinâmica por trimestre conforme as prioridades.  
  
**Segurança e Governança Técnica**  
Equipe debateu riscos críticos de segurança decorrentes de automações paralelas e falhas operacionais na esteira. Inventário criptográfico e revisão de endpoints foram destacados para mitigar vulnerabilidades.  
  
**Organização do Evento Interno**  
Logística do jantar de fim de ano foi confirmada para a terça-feira com uso de cartão corporativo. Detalhes de reembolso e controle de vouchers foram alinhados entre os participantes.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Consolidação da estrutura de catálogo de componentes** A equipe debateu a consolidação do catálogo de core components com o catálogo geral em uma estrutura de equipe única, levantando desafios operacionais sobre a curva de aprendizado cruzada entre diferentes domínios e fluxos.

  
  

### **Próximas etapas**

  - \[Eduardo Maçan\] Compartilhar Pedidos: Compartilhar a lista de pedidos das unidades de negócio com o time.
  - \[Eduardo Maçan\] Filtrar Lista: Solicitar ao Cloud a filtragem das iniciativas relevantes para a equipe na lista de pedidos.
  - \[Eduardo Maçan\] Enviar Resumo: Compartilhar com o grupo a lista condensada das iniciativas após a filtragem realizada.
  - \[O grupo\] Mapear Dependências: Marcar os times e dependências nas iniciativas listadas para fornecer insumos à próxima revisão.
  - \[Eduardo Maçan\] Cruzar Headcount: Relacionar os pedidos de head count com a estrutura atual das equipes existentes.
  - \[Eduardo Maçan\] Enviar Fotos: Enviar fotos dos gatos para os participantes da reunião.
  - \[Cláudio\] Atualizar documentação: Adicionar observações na estrutura organizacional sobre as datas de licença e saída dos colaboradores mencionados.
  - \[Andre Da Silva Cardoso\] Pesquisar segurança: Estudar medidas de segurança para o ecossistema e consultar Zanon sobre as possibilidades de implementação.
  - \[Eduardo Maçan\] Inventariar ativos: Realizar um inventário dos ativos criptográficos e verificar a conformidade dos certificados nos endpoints expostos.
  - \[Leandro Varella Tocachelis, Rafael\] Revisar criptografia: Validar a implementação da criptografia e o uso do cofre no time de seguros para assegurar a correta recuperação de dados e backups.
  - \[Leandro Varella Tocachelis\] Atualizar agenda pizza: Incluir todos os desenvolvedores que moram em São Paulo no convite da pizza da próxima terça-feira.
  - \[Ronaldo Dias\] Controlar participações: Verificar quem usou o benefício da pizza para evitar conflitos com a compra de vouchers de fim de ano.
  - \[Henrique Luiz Sousa\] Adicionar desenvolvedores: Passar para Leandro Varella Tocachelis a lista de desenvolvedores que moram em São Paulo para inclusão no convite.

  
  

### **Detalhes**

**Apresentação de Pedidos e Estimativas de Headcount de Planejamento**: Eduardo Maçan apresentou uma lista extensa de solicitações enviadas pelas BUs de planejamento. Eduardo Maçan mencionou que o material contém estimativas de headcount e que cruzará esses dados com a estrutura atual de equipes para identificar lacunas e sobrecargas. Um alinhamento prévio com Sérgio ocorrerá para tratar da priorização de temas e necessidades de capacidade, sendo o material compartilhado com os participantes para coleta de inputs sobre dependências e impactos.

-----

**Definição do Formato e Organização das Equipes para o Próximo Ano**: Leandro Varella Tocachelis questionou sobre o formato que as equipes assumirão no próximo ciclo. Eduardo Maçan explicou que o planejamento prevê projetos de BA e iniciativas paralelas denominadas Tenex (como Tenex de home e Tenex de alto) voltadas à experimentação e disrupção, idealmente acompanhadas pelo mesmo PM e EL da BU correspondente. Após a conclusão das arquiteturas de insurance e auto equity, parte do headcount retornará para atuar na evolução das BUs e de componentes, com publicação da nova estrutura prevista entre janeiro e fevereiro.

-----

**Dinâmica de Alocação Trimestral e Gestão de Escopos**: Renan Santos e Eduardo Maçan discutiram o planejamento trimestral e a continuidade dos escopos atuais, com ajustes previstos ao longo do ano. Eduardo Maçan destacou que áreas como documents e trust receberão alta demanda, enquanto a nova arquitetura de home equity permanece temporariamente pausada a pedido de Ricardo, com realocação provisória de integrantes. A alocação de pessoas funcionará de forma dinâmica por trimestre, permitindo flutuações e redimensionamento de equipes conforme as prioridades do período.

-----

**Transição para o Modelo de Desenvolvimento Centrado no Indivíduo**: Andre Da Silva Cardoso e Eduardo Maçan debateram os impactos do manifesto builder nas entregas de engenharia. Eduardo Maçan apontou que o trabalho de desenvolvimento está migrando de uma dependência exclusiva de equipes segmentadas para a atuação autônoma do indivíduo end-to-end. Com a automação contínua de contextos, a transição de profissionais entre diferentes times e a iniciativa individual para propor soluções ganham centralidade no modelo operacional.

-----

**Mapeamento de Iniciativas Estratégicas por Portfólio**: Eduardo Maçan detalhou as frentes mapeadas no portfólio estratégico, abrangendo auto equity com foco na base (top-up, returning, CRM, originação agêntica na nova arquitetura, IA e crédito), autofin (logística, atendimento comercial, BNDS Móvel Brasil, Galg Motofin, integração com funding e home equity), home fin (parcerias secundárias, automação de legados e segurança) e seguros (I seguros, jornada de consideração, motor de oferta, customização online e seguro embarcado). Eduardo Maçan informou que filtrará o material recebido para disponibilizar uma versão condensada e gerenciar os prazos de entrega estabelecidos para sexta-feira às 23:59.

-----

**Proposta de Unificação do Catálogo de Componentes e Retenção de Talentos**: Ronaldo Dias introduziu a discussão sobre a unificação do catálogo de componentes (core components) com o catálogo geral, pontuando que a decisão de Samuel de permanecer na empresa reduziu a urgência imediata, mas manteve a validade do estudo. Eduardo Maçan confirmou que o movimento de consolidação estrutural seguirá adiante para formar um time unificado focado em tickets e self-healing, visando otimizar a alocação e reduzir a dependência de suporte compartilhado.

-----

**Desafios e Curva de Aprendizado na Construção de Agentes Automatizados**: Henrique Luiz Sousa levantou preocupações sobre a unificação de estruturas e a criação de agentes autônomos que atendem a múltiplos catálogos, argumentando que a falta de familiaridade prévia com fluxos complexos de diferentes domínios (como trust e home) gera uma curva de aprendizado acentuada. Eduardo Maçan ponderou que a equipe precisará se adaptar executando os processos, apoiando-se em automações e ferramentas como o zelador, que já integra pull requests automáticos de segurança enviados por Aurélio.

-----

**Revisão da Alocação Atual e Gestão de Capacidade dos Integrantes**: Eduardo Maçan, Andre Da Silva Cardoso, Henrique Luiz Sousa e Renan Santos revisaram a alocação dos profissionais nas frentes de trabalho, incluindo Thiago, Vanderson, Eduardo, Leonardo, Danilo, Luana, Sabrina e Gustavo (cujo desligamento pela Zup está programado para o final do ano). A discussão abordou o volume de chamados operacionais e solicitações de melhoria absorvidos pelo catálogo, a licença de Thaís projetada até meados do próximo ano, e a necessidade de converter alocações parciais em papéis de consultoria técnica.

-----

**Riscos de Segurança e Governança em Automações Paralelas das Unidades de Negócio**: Andre Da Silva Cardoso, Henrique Luiz Sousa, Ronaldo Dias e Leandro Varella Tocachelis relataram problemas críticos de segurança e governança decorrentes de automações paralelas realizadas por equipes de BP utilizando ferramentas como Make e Integromat em home equity e trust, driblando os fluxos oficiais de engenharia. Os participantes destacaram riscos de invasão lateral, compartilhamento indevido de contas legadas (como a conta integromat crédito), falhas operacionais decorrentes de quebras de sequências na API (LAP) e a necessidade de estabelecer regras estritas de governança, service accounts dedicadas e alinhamentos com Rebeca sobre o tratamento de chamados emergenciais.

-----

**Governança de Engenharia e Complexidade da Esteira**: Ronaldo Dias apontou desafios relacionados ao aumento de pessoal e à governança na engenharia, citando um caso de BOP em que a ausência de testes em staging resultou em falhas operacionais. Andre Da Silva Cardoso complementou que a alta velocidade de lançamentos e o uso de IA na esteira tornam o domínio completo da ferramenta inviável para os desenvolvedores, exemplificando que Vand exigiu tempo de estudo para solucionar problemas em topup de auto equity.

-----

**Análise da Equipe e Prioridades de Segurança**: Andre Da Silva Cardoso sugeriu para a semana seguinte uma análise dos pontos fortes de cada integrante para definir adequações a demandas de KTLO, além de propor um foco urgente em segurança da informação devido a invasões recorrentes em empresas de tecnologia.

-----

**Relatos de Fraudes e Incidentes de Segurança**: Ronaldo Dias, Eduardo Maçan e Andre Da Silva Cardoso compartilharam episódios de bloqueios inesperados e comprometimento de cartões de crédito, com Andre Da Silva Cardoso afirmando que o Mercado Livre sofreu uma invasão recente. Renan Santos discutiu a relação entre o Mercado Pago e falhas de segurança, enquanto Eduardo Maçan e Ronaldo Dias abordaram a necessidade de atualizar dados de pagamento e tokens inválidos nos bancos.

-----

**Inventário Criptográfico, Certificados e Versões de TLS**: Eduardo Maçan relatou que, a pedido de Ricardo e devido à ausência de Jefferson, iniciou um inventário de ativos e chaves criptográficas, destacando que o Google anunciou que o Chrome deixará de aceitar certificados com criptografia de curva elíptica em março. Eduardo Maçan ressaltou a necessidade de garantir suporte ao TLS 1.3 em todos os endpoints, avaliar a atuação da Cloudflare e proteger backups criptografados contra extrações indevidas.

-----

**Criptografia de Senhas, Cofres e Discos**: Ronaldo Dias e Eduardo Maçan discutiram a criptografia de senhas no ALF e a utilização de vaults para dados de pagamento na área de seguros, enfatizando a importância de resguardar chaves para futuras restaurações de backup. Leandro Varella Tocachelis e Ronaldo Dias também mencionaram o uso de criptografia em discos de computadores, citando o Bitlocker no ambiente Windows.

-----

**Práticas de Segurança em Endpoints e Código**: Renan Santos questionou se há demandas diárias de segurança para os desenvolvedores, e Eduardo Maçan explicou que a equipe revisa endpoints públicos para mitigar vulnerabilidades do tipo BOLA, que permitem acessos indevidos a dados de outros usuários. Eduardo Maçan acrescentou que a equipe de segurança dispõe de ferramentas próprias e de terceiros, mas que o esforço atual está concentrado em responder a ataques ativos em vez de atuar proativamente.

-----

**Automação de Análise de Código e Segurança**: Ronaldo Dias propôs a inclusão de verificações de segurança no fluxo de PRs e no zelador para inspecionar novos códigos, enquanto Renan Santos e Ronaldo Dias ponderaram sobre as limitações de varreduras profundas que possam impactar o desempenho operacional dos sistemas.

-----

**Planejamento do Jantar de Fim de Ano da Equipe**: Leandro Varella Tocachelis reforçou o convite para o evento de fim de ano marcado para a noite de terça-feira, com Eduardo Maçan confirmando a utilização do cartão de crédito corporativo para o pagamento da confraternização. Eduardo Maçan comentou sobre sobreposições de agendas com convites de empresas de IA, confirmando que a data de terça-feira foi mantida para o encontro interno.

-----

**Uso de Milhas e Nota Fiscal Paulista**: Ronaldo Dias e Henrique Luiz Sousa conversaram sobre o acúmulo de milhas em cartões de crédito e o uso para viagens e hospedagens, enquanto Eduardo Maçan relatou que gerou R$ 35.000 em notas fiscais paulistas ao longo de 365 dias, obtendo um retorno de R$ 450 utilizado para a aquisição de gadgets de fim de ano.

-----

**Logística de Reembolsos e Convidados para o Evento**: Eduardo Maçan, Leandro Varella Tocachelis e Henrique Luiz Sousa discutiram os detalhes do reembolso semestral de R$ 75 aplicável aos colaboradores, incluindo desenvolvedores alocados em São Paulo que estão dispensados do formato presencial, mas convidados para o jantar. Ronaldo Dias informou que fará o controle dos vouchers para evitar duplicidade de utilização com os benefícios da equipe.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=JocnK5S05q-yfTkr9i4xDxIPOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis