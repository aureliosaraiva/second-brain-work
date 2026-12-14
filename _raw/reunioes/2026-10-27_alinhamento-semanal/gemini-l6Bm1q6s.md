# **ð Observações**  

 out. 27, 2026

## **Alinhamento Semanal**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Leandro Zacarias](mailto:leandro.zacarias@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com)

Anexos [Alinhamento Semanal](https://calendar.google.com/calendar/event?eid=MGN1dGdtbHVjZ2Q5cG1xcm9zbHQ5YWFzY2hfMjAyNjEwMjdUMTMwMDAwWiBhbmEubHVjaWFAY3JlZGl0YXMuY29t) [Notas - Alinhamento Semanal](https://docs.google.com/document/d/1TXdOGC6ZBqOiklA-6MShLadtA8oG-Nj7sLuEx2fpHe0/edit)

  
  

### **Resumo**

Opções de evolução e modernização de negociação discutidas com metas de crescimento e transição.  
  
**Evolução do Integrador e Negociação**  
Opções de evolução do integrador foram apresentadas com foco na nova arquitetura e separação de fronteiras entre coleções e GNR.  
  
**Metas de Crescimento e Custos**  
Crescimento de 60% nas originações foi alinhado com a necessidade de avaliar motores de crédito alternativos para redução de custos.  
  
**Status de Projetos e Encerramento**  
Adoção do novo arranjo de CCB atingiu 100% e a reunião foi encerrada após verificação de transições.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Fronteiras entre plataformas de negociação e reestruturação** A separação de escopo entre o time de collections (focado em negociação e descontos) e o time GNR (focado em reestruturação) foi debatida, mas sua integração com a low application depende de validação prática por meio de simulações de cenários.
  - **Condições de provisionamento automático no Crivo** A regra de provisionamento automático de nova máquina no Crivo ao atingir 11 milhões de operações sem acréscimo de custo foi proposta para o aditivo contratual e aguarda validação definitiva.

  
  

### **Próximas etapas**

  - \[Eduardo Costa\] Definir interfaces: Estabelecer pontos de contato entre a plataforma de negociação, LAAP e pricing com representantes de cada time para definir interfaces.
  - \[Eduardo Costa\] Exercitar integrações: Mapear casos de uso para confirmar a viabilidade da separação entre negociação e operações de reestruturação.
  - \[Rodrigo Silva De Carvalho, Tatiana, Eduardo Costa\] Analisar arquitetura: Validar com Zandoná os cenários de renegociação para clientes adimplentes na arquitetura atual para evitar surpresas.
  - \[O grupo\] Monitorar propostas: Acompanhar diariamente o tempo de resposta das propostas de crédito e implementar alarmes para evitar desvios nos níveis de serviço.
  - \[Leandro Zacarias\] Ajustar dashboard: Corrigir as métricas de tempo de resposta no painel de acompanhamento para refletir os dados reais em milissegundos.
  - \[Rodrigo Silva De Carvalho\] Verificar custo: Consultar sobre a existência de custos adicionais para a solicitação de uma máquina extra no Crivo.
  - \[Ana Lucia\] Ajustar Contrato: Garantir que o provisionamento de uma máquina extra ocorra automaticamente ao atingir 11 milhões de operações sem custo adicional.
  - \[Eduardo Costa, Rodrigo Silva De Carvalho\] Discutir Estratégia de Motores: Discutir a estratégia de motores para o próximo ano com o time nas reuniões de alinhamento.
  - \[Rodrigo Silva De Carvalho, Eduardo Costa\] Enviar Agenda Técnica: Enviar um e-mail para o pessoal da Faico com os requisitos para uma agenda técnica, aproveitando o material utilizado para a Tactile.
  - \[Rodrigo Silva De Carvalho\] Atualizar Proposta: Conversar com o time para obter um status atualizado sobre a correção definitiva da proposta da topar.
  - \[Leandro Zacarias\] Atualizar Material MR: Atualizar a versão do material da MR para o Sérgio.
  - \[Rodrigo Silva De Carvalho\] Verificar Virada Canastra: Verificar com a Elisa o status da virada canastra no canal de comunicação.

  
  

### **Detalhes**

**Opções de Evolução do Integrador e Administração**: Ana Lucia apresentou três opções para a evolução do integrador e da nova jornada de contratação: a Opção A foca apenas no integrador; a Opção B demanda mais tempo e abrange o integrador e a nova jornada; e a Opção C propõe um piloto de crédito mexendo apenas no integrador por dois a três meses, seguido pela expansão do antecipo, totalizando três a quatro meses de esforço. Aurelio Saraiva esclareceu que, na Opção B, o painel administrativo (admin/backoffice) será reescrito e desvinculado do Dexter, passando a operar na nova arquitetura sem dependências legadas e utilizando o portal de operações. Ana Lucia destacou que o portal do RH continuará no Dexter em um primeiro momento, sendo integrado posteriormente durante o rollout.

-----

**Fronteiras entre Coleções e GNR na Modernização de Negociação**: Eduardo Costa apresentou o desenho inicial de alto nível definido com a liderança dos times para separar as fronteiras entre o time de coleções (Collections) e o time de GNR. O time de collections lida com a negociação direta com o cliente e canais de entrada, permitindo consultas de elegibilidade e simulações com cálculos iniciais de parcelas sem criar reestruturações. Por outro lado, o escopo do time GNR abrange a esteira de reestruturação com a nova arquitetura (low application, workflow), unificação de calculadoras de preço, modelos de contratos e efetivação com serviços e fontes de recursos (funding). Eduardo Costa explicou que o sistema legado de reestruturação será descontinuado em favor da nova arquitetura, enquanto collections definirá o novo backoffice integrado à plataforma de negociação.

-----

**Tratamento de Descontos e Aplicação de Baixa (LAP)**: Ana Lucia levantou o questionamento sobre o tratamento de descontos que não alteram as condições contratuais e se estes gerariam uma baixa (LAP) ou entidade de negociação. Eduardo Costa confirmou que operações focadas apenas em descontos nas parcelas sem mudança de contrato ocorrerão na camada superior da plataforma de negociação, sem passar pela estrutura de baixa (LAP), que é restrita a alterações contratuais formais. Rodrigo Silva De Carvalho complementou que reuniões com Gabriela, Margulhos e Macedo abordaram a unificação de condições de renegociação e a necessidade de validar com a área jurídica e fundos se existem limitações regulatórias para a aplicação desses descontos. Aurelio Saraiva alertou sobre os riscos de conceder descontos diretamente nas parcelas sem alçadas de aprovação bem definidas, reforçando a necessidade de exercitar os cenários com e sem reestruturação.

-----

**Regras de Negociação para Clientes Adimplentes e Cenários de Top-Up**: Rodrigo Silva De Carvalho e Ana Lucia discutiram a dificuldade de reestruturar contratos de clientes adimplentes devido a restrições contratuais com os fundos. Como alternativa, Ana Lucia apontou que a estratégia discutida envolve quitar o contrato atual e gerar um novo contrato com condições reestruturadas, operando no formato de top-up sem troco ou com um troco simbólico de um real. Eduardo Costa e Leandro Zacarias avaliaram que as calculadoras e motores de preço precisarão suportar entradas baseadas em contratos anteriores e aplicação de parâmetros de políticas sem a necessidade obrigatória de baixa (LAP). Ana Lucia enfatizou que a tecnologia não deve ser tratada como gargalo para testes rápidos, mas que regras complexas precisam ser rigidamente mapeadas considerando os diferentes arranjos de CCB, tanto o antigo quanto o novo.

-----

**Atualizações na Estrutura Organizacional de Tecnologia**: Ana Lucia comunicou as mudanças na estrutura de tecnologia ocorridas após a saída de Fa. Jefferson assumiu a liderança das frentes de Foundation e Operações de TI (ITOs), sendo promovido a head, juntamente com a promoção de Leandro Zacarias a gerente da frente de operações de TI. Mateus Albarelo também foi promovido a head, assumindo formalmente a frente de segurança da informação (Infosec). Ambas as lideranças passam a reportar diretamente a Ricardo. Eduardo Costa comentou que a divisão de assuntos ajuda a gerenciar melhor as frentes de infraestrutura, dados, engenharia e produto.

-----

**Metas de Crescimento e Monitoramento de Tempo de Resposta no Consignado**: Ana Lucia destacou a expectativa de um crescimento agressivo de até 60% nas originations de crédito consignado até o final do próximo ano, com o início das ações estratégicas já no quarto trimestre. Para sustentar esse volume, Leandro Zacarias, Eduardo Costa e Ana Lucia discutiram a importância de manter o tempo de resposta das propostas em até 5 segundos. Embora ajustes recentes tenham elevado o percentual de respostas rápidas para cerca de 70%, Leandro Zacarias apontou divergências e latências de até 15 segundos em métricas de logs legados, exigindo correções nos dashboards de monitoramento e alarmes automatizados para evitar degradações na experiência do produto.

-----

**Integração com Bureaus, Custos e Limites de Infraestrutura**: Rodrigo Silva De Carvalho informou que os volumes de consignado discutidos com a TransUnion ainda não sobrecarregam o ambiente atual. Ana Lucia expressou insatisfação com as negociações contratuais conduzidas pelas áreas de compras da TransUnion e da Serasa, apontando termos desfavoráveis nas faixas de volumetria. Em relação à infraestrutura do Crivo, Rodrigo Silva De Carvalho confirmou que o ambiente atual suporta até 12 milhões de operações com cinco máquinas principais e três de relatório. Ana Lucia destacou que no aditivo contratual em negociação foi solicitado que a fornecedora provisione uma nova máquina automaticamente ao atingir 11 milhões de operações, sem custos adicionais para a empresa. Eduardo Costa ponderou que, com o crescimento do consignado, o uso intensivo do Crivo pode se tornar insustentável financeiramente, avaliando a necessidade de migrar para outros motores de mercado.

-----

**Avaliação de Motores de Crédito Alternativos (Tactile e Fico)**: Ana Lucia e Eduardo Costa atualizaram o andamento das agendas com fornecedores alternativos de motores de crédito, como Tactile e Fico, visando reduzir os custos operacionais associados ao Crivo. Ana Lucia comparou os custos elevados de execução de políticas no Crivo, que ficam entre 20 e 30 centavos por operação, com o motor Falcon da Fico utilizado pela Pomelo em cartões de crédito, cujo custo por execução é de 6 centavos. Leandro Zacarias e Eduardo Costa discutiram a necessidade de realizar sessões técnicas com a Fico e a Tactile para avaliar equivalências e arquiteturas. Ana Lucia relembrou análises anteriores de 2022 que apontavam o Crivo como a opção mais onerosa, destacando que a centralização atual das regras facilita a eventual substituição do motor de crédito.

-----

**Status do Projeto Top-Up e Migração de CCB**: Rodrigo Silva De Carvalho relatou que os percentuais de adoção do novo arranjo de CCB estão em 100%, com 1% destinado ao tombamento de legado, embora tenham sido identificadas barreiras em propostas onde os clientes abandonam o fluxo na tela de oferta devido a limitações de prazos e cálculo de PMT. Giovana está atuando em ajustes na jornada para mitigar esses abandonos. Ana Lucia cobrou maior velocidade na resolução de pendências do projeto top-up e solicitou a Leandro Zacarias o envio dos materiais consolidados de benefícios e métricas para a reunião de diretoria agendada para o dia seguinte.

-----

**Status de Transição e Encerramento da Reunião**: Rodrigo Silva De Carvalho e Ana Lucia verificaram o andamento da virada do projeto Canastra e confirmaram que aguardavam a confirmação de liberação pelo canal de suporte responsável. Sobre consultas pendentes relacionadas ao projeto Galgu, Ana Lucia informou que entrou em contato com o time de negócios (Maçã), obtendo a confirmação de que o projeto permanece sem novidades após a apresentação realizada para Sérgio. A reunião foi encerrada após os alinhamentos gerais.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=V0Q6rE2Ao6wQx9u-O9TODxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis