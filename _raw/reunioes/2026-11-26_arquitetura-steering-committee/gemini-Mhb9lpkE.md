# **ð Observações**  

 nov. 26, 2026

## **Arquitetura: Steering Committee**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com)

Anexos [Arquitetura: Steering Committee](https://calendar.google.com/calendar/event?eid=cGY3cW9xb2JsdTFlYmQ0dDgyMHY5bWhmb25fMjAyNjExMjZUMTIwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) [Anotações do Gemini](https://docs.google.com/document/d/1IR2LC6aORzWQWWO0aVbpglLP1LLer_pfZYpT6_WAUw0/edit?usp=meet_tnfm_calendar) [Notes - Arquitetura: Steering Committee](https://docs.google.com/document/d/1kgzzLHDd0Xqew9mZtTX717NgFXRnRBOkLQfxZay_K8c/edit)

  
  

### **Resumo**

Revisão de segurança e arquitetura e produtos via debate estratégico  
  
**Incidente e Riscos de Segurança**  
Invasão em sistema legado motivou mapeamento estrutural. Mitigação de riscos em fluxos financeiros e fornecedores foi priorizada.  
  
**Controle de Acessos e Okta**  
Implementação da plataforma Okta substituiu Google e viabilizou controle para agentes. Revisão de autorizações restringiu tráfego entre aplicações.  
  
**Pausa em Home Equity**  
Implementação da arquitetura de Home Equity foi pausada devido a lacunas estratégicas. Complexidade jurídica exigiu reavaliação do produto.

  
  

### **Decisões**

## **Alinhada**

  - **Priorização do projeto de revisão de autorização** A equipe de Infossec priorizará um projeto de revisão de autorização e permissionamento para usuários e aplicações, contando com dois desenvolvedores emprestados.
  - **Adoção de mapeamento de permissões simplificado** O grupo alinhou realizar um mapeamento de permissões mais leve baseado nos grupos atuais, evitando esforço excessivo antes da implementação do novo modelo definitivo.
  - **Pausa na implementação da arquitetura de Home Equity** A equipe suspendeu temporariamente a implementação da nova arquitetura de home equity até obter definições claras de negócio, focando em preparar o terreno nesse ínterim.

  
  

### **Próximas etapas**

  - \[O grupo\] Planejar Reescrita: Levantar os sistemas legados e propor um plano estruturado para a reescrita técnica desses componentes.
  - \[O grupo\] Priorizar Fornecedores: Elencar preocupações de segurança com fornecedores, priorizar os riscos e propor um plano de governança para o time.
  - \[O time de InfoSec\] Modelagem Ameaças: Executar a modelagem de ameaças focada em fluxos de negócio sensíveis para identificar vulnerabilidades nas aplicações.
  - \[Renato Zannon\] Compartilhar Documentação: Compartilhar o material documental utilizado para a discussão sobre o projeto de revisão do modelo de autorização.
  - \[O grupo\] Revisar Assets: Revisar o componente Assets integrando as necessidades do produto Home e os requisitos de outras áreas da companhia.
  - \[Eduardo Maçan\] Enviar resumo: Enviar um resumo detalhado dos pontos discutidos durante a reunião.
  - \[O grupo\] Criar documento de segurança: Elaborar um documento contendo a lista das preocupações de segurança relacionadas à plataforma.
  - \[O grupo\] Apresentar preocupações: Apresentar o documento com as preocupações de segurança listadas para o Ricardo.
  - \[Ana Lucia\] Alinhar estrutura jurídica: Reunir com Gabi para compreender os detalhes da estrutura jurídica das CCB e CCI aplicados ao home equity.
  - \[O grupo\] Mapear componentes: Realizar o mapeamento atualizado de quem está utilizando quais componentes da plataforma e como isso está sendo feito.

  
  

### **Detalhes**

**Discussão Inicial sobre Físicas e Relatividade do Tempo**: Eduardo Maçan abriu a reunião fazendo um paralelo metafórico entre a relatividade do tempo na física quântica e a percepção temporal na gestão de projetos. Renato Zannon e Eduardo Costa participaram da introdução antes de direcionar o foco para os temas de segurança e arquitetura.

-----

**Análise de Incidente de Segurança em Sistemas de Legado**: Eduardo Maçan relatou que ocorreu uma invasão recente em um aplicativo legado secundário construído em PHP e Laravel, na qual o invasor realizou apenas sondagens sem causar vazamentos de dados ou prejuízos financeiros. Renato Zannon e Eduardo Costa destacaram que produtos menores e desatualizados são comumente utilizados por atacantes como portas de entrada para movimentações laterais rumo a sistemas críticos. O grupo concordou na importância de mapear o legado para planejar reescritas tecnológicas e mitigar vulnerabilidades estruturais.

-----

**Riscos de Segurança e Gestão de Fornecedores (TPRM)**: Ana Lucia expressou preocupação com a superficialidade das análises técnicas de segurança em fornecedores terceirizados que possuem acesso a dados da empresa ou utilizam versões de softwares desatualizadas. Renato Zannon concordou que o gerenciamento de riscos de terceiros está em um estágio inicial dentro de GRC, apontando que, embora conexões diretas de infraestrutura via VPN sejam rigorosamente evitadas, riscos operacionais e de vazamento persistem em serviços essenciais de parceiros.

-----

**Mitigação de Riscos em Fluxos Financeiros e Faturamento**: Ana Lucia alertou sobre vulnerabilidades na geração de faturas (invoices) e cobranças, citando riscos de alteração de boletos para contas de atacantes ou aplicação indevida de descontos em massa. Eduardo Maçan complementou apontando fragilidades em links de comunicação utilizados para envio de contratos e propostas de seguros aos clientes. A frente de banking já está sendo tratada para resguardar transferências e evitar desvios financeiros.

-----

**Modelagem de Ameaças e Correções no Backlog de Banking**: Eduardo Costa relatou que William conduziu um estudo de modelagem de ameaças e falhas lógicas de negócios em banking, gerando um extenso backlog que está sendo executado com dedicação de recursos por um período de duas semanas. Como melhoria operacional, foi desenvolvida uma funcionalidade em backoffice para permitir a interrupção emergencial de desembolsos por produto ou data, eliminando a necessidade de derrubar aplicações inteiras. Renato Zannon propôs estender a modelagem de ameaças para outros fluxos financeiros sensíveis da companhia.

-----

**Revisão do Modelo de Autorização e Controle de Acessos**: Renato Zannon apresentou um projeto prioritário para revisar as políticas de autorização e permissionamento de usuários e aplicações, com apoio de desenvolvedores negociados com Thiago. O objetivo é estruturar um modelo unificado para restringir o tráfego livre entre aplicações e permitir a delegação segura de permissões para agentes. Aurélio Saraiva ponderou se o mapeamento detalhado conduzido por Dani no modelo atual poderia gerar esforço duplicado caso um novo modelo seja entregue em março. Renato Zannon e Eduardo Costa esclareceram que restrições imediatas via Google Groups e clientes internos já estão sendo aplicadas para limitar escopos de acesso.

-----

**Integração com Okta e Suporte a Agentes de Inteligência Artificial**: Renato Zannon detalhou a implementação da plataforma Okta como provedor de identidade substituto da Google nas aplicações e a exploração de recursos para registro de agentes corporativos. O modelo permitirá utilizar o access broker para controlar permissões de agentes de IA integrados aos produtos e backoffice com base nas permissões individuais dos tripulantes.

-----

**Pausa na Arquitetura de Home Equity e Direcionamento Estratégico**: Eduardo Maçan informou sobre a solicitação de Ricardo para pausar a implementação da nova arquitetura de Home Equity até que a estratégia de negócio e a experiência do produto sejam aprimoradas. Como alternativa de preparação de terreno, avaliou-se revisar o componente ASSETS, mas Aurélio Saraiva argumentou que a demanda apresentada por Lucas para veículos possui escopo conflitante e foca 90% em portfólio de automóveis. Ana Lucia reforçou a necessidade de estruturar o ASSETS para contemplar dados de garantias imobiliárias, enquanto Aurélio Saraiva destacou prioridades mais urgentes para Home Equity, como renda familiar e validação de laudos documentais.

-----

**Desafios Técnicos e Jurídicos na Gestão de CCB Mãe e Cartões**: Ana Lucia apontou lacunas técnicas e jurídicas na solução de CCB mãe utilizada em auto equity e na emissão de cartões, citando incertezas nos fluxos de retomada de garantia avaliados pelo poder judiciário. Eduardo Costa explicou que a ausência histórica de um proprietário dedicado para a entidade gerou ajustes descentralizados entre originação e pós-originação. Aurélio Saraiva e Ana Lucia concordaram que a complexidade jurídica e de custos contratuais ainda requer maturação antes de ser aplicada em Home Equity.

-----

**Falta de Estratégia de Produto para Home Equity e Decisão de Parada**: Eduardo Maçan e Aurélio Saraiva concluíram que a interrupção da modernização de Home Equity decorreu da ausência de teses de negócio e produto consolidadas, evitando que a engenharia replicasse processos manuais legados sobre uma infraestrutura nova sem clareza estratégica validada junto a Sérgio e Ricardo.

-----

**Estratégia e Otimização do Produto Home**: Aurelio Saraiva afirmou que a estratégia do produto home sempre focou no atendimento humano e que o produto ainda não se paga tecnicamente, havendo a necessidade de um recuo para reavaliar o futuro da esteira e do funil antes de pensar em escala. Eduardo Costa concordou com os desafios, destacando que o home possui muitas burocracias em comparação com processos automatizados. Eduardo Maçan acrescentou que existem limitações importantes na oferta de API por parte dos registradores da ONR, exigindo o uso de certificado digital e a resolução de CAPTCHA para a realização de operações.

-----

**Documentação de Segurança e Alinhamento com Ricardo e Infosc**: Eduardo Maçan propôs a criação de um documento para listar as preocupações de segurança em formato de mini monográfico, sugerindo apresentar o material a Ricardo em uma terça-feira para avaliar a possibilidade de novos investimentos no tema. Renato Zannon sugeriu que o material também seja preparado para acompanhamento da Infosc, possibilitando reportar o avanço dos sistemas dentro do programa. Eduardo Maçan encerrou a reunião comprometendo-se a enviar um resumo da conversa aos participantes.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=9IRxLvlJy6gxw-4brH2pDxIQOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis