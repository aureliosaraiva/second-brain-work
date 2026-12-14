---
title: Alinhamento Semanal
date: 2026-10-20
datetime_madrid: "2026-10-20 16:09"
datetime_brt: "2026-10-20 11:09"
source: gemini-meet-notes
drive_id: 1nBIHsKM0zejaBBq1Y1W0D3iRm6X9wUemtDeLnH4jtx0
drive_url: null
owner: null
language: null
guests: [Ana Lucia, Aurelio Saraiva, Eduardo Costa, Rodrigo Silva De Carvalho]
absent: [Leandro Zacarias]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-20_alinhamento-semanal/gemini-LnH4jtx0.md
raw_id: reu-2026-10-20-alinhamento-semanal-2
---

# Alinhamento Semanal

## Resumo

Reestruturação e ajustes de times com foco em modernização e mitigação de dependências operacionais.

**Reestruturação dos Times**
Definição de novas estruturas para KTLO e pós-originação visando sinergia entre engenharia e produto.

**Estratégia de Negociação**
Apresentação da plataforma de negociação como fachada centralizada para múltiplos canais.

**Conformidade e Sistemas**
Discussão sobre falhas de notificação e integração regulatória dos cartões Pomelo.

## Detalhes

**Reestruturação e Desenho dos Times de KLO e Pós-Originação**: Ana Lucia e Rodrigo Silva De Carvalho apresentaram um panorama geral dos ajustes nos times para gerar mais sinergia entre gerentes de produto e engenharia, fixando uma estrutura final de cinco colaboradores na equipe de suporte contínuo (KTLO), com Zagueto e Vila lidando com os contextos de risco e banco, e Adriano assumindo o contexto de funding. Para o time de cobranças e empréstimos, unificado devido a sinergias operacionais, Renato e Fernando atuam como desenvolvedores seniores ao lado da analista júnior Tainá, enquanto Ana Lucia decidiu não reduzir o número de colaboradores para priorizar a resolução da causa raiz dos chamados de cobrança em vez de depender de correções diárias temporárias, com Rodrigo Silva De Carvalho enfatizando o cuidado para que essas correções estejam alinhadas com as futuras iniciativas de modernização.

-----

**Ajustes e Alocações nos Times de Programa de Risco e Consignado**: Rodrigo Silva De Carvalho explicou que Luise foi alocada para o time de programa de risco após a movimentação de Vila, com Eduardo Costa prestando cobertura em conjunto com Marcelo. Para o novo time de consignado (denominado \*Banguelas\*), a atuação a partir de segunda-feira contará apenas com Arley Bajo e Rio, enquanto Rodrigo Silva De Carvalho retorna para benefícios, e Ingrid assume a responsabilidade pelo time de risco, banco e funding, além do time de consignado e otimização de sessão, sob o direcionamento das lideranças Miram e Elisa.

-----

**Possível Movimentação de Eduardo Costa e Apoio de Aurélio Saraiva**: Ana Lucia compartilhou detalhes de conversas em andamento com Maca e Jonatas sobre uma possível movimentação de carreira para Eduardo Costa, dependendo de aprovação final de Ricardo. Para viabilizar essa transição, Aurélio Saraiva se aproximaria do projeto de modernização de negociações para liberar espaço na agenda de Eduardo Costa, permitindo que Eduardo Costa auxilie no roteiro de modernização de Romeo e que Marcelo dedique mais atenção ao time de programa de risco.

-----

**Expectativas e Desafios de Carreira para Zagueto**: Rodrigo Silva De Carvalho relatou ter conversado com Zagueto sobre os próximos desafios profissionais, estabelecendo como objetivo que Zagueto deixe de ser uma dependência técnica ao desenvolver Vila como o novo Zagueto, abrindo portas para desafios diferentes em 2027, o que Zagueto avaliou de forma positiva como uma oportunidade para sair da zona de conforto e ampliar o entendimento global sobre a Creditas.

-----

**Desenvolvimento Profissional e Redução de Dependências no Pós-Originação**: Ana Lucia e Rodrigo Silva De Carvalho abordaram a dinâmica do time de gestão de portfólio pós-originação, observando que Renato e Fernando, como seniores, devem mentorar a analista júnior Tainá e ajudar o desenvolvedor pleno Ken a superar gargalos de conhecimento para que Ken avance rumo à próxima cadeira sem continuar sendo um ponto único de falha nas demandas de suporte contínuo.

-----

**Estratégia de Retenção de Terceiros e Consultoria Zup**: Ana Lucia esclareceu que a decisão de reter Fernando, da consultoria Zup, baseou-se nas necessidades imediatas de contexto em cobranças e não em uma política restritiva da companhia contra terceiros, equilibrando as escolhas de contratações CLT e terceirizados dentro das expectativas de head count durante os ajustes operacionais.

-----

**Ajustes em Benefícios e Reescrita do Produto de Antecipação**: Ana Lucia destacou movimentações previstas nos times de benefícios e cartão de crédito liderados por Zaka, enquanto Aurélio Saraiva comentou sobre a iniciativa conduzida por Amanda e Renato Filipelli para reescrever o produto de antecipação a partir da plataforma legada, além do agendamento das entregas do portal de recursos humanos.

-----

**Reorganização de Times no Backstage e Integração com o GitHub**: Aurélio Saraiva informou ao grupo que as reorganizações de times no Backstage afetarão diretamente a propriedade no GitHub, exigindo que a criação ou reestruturação de equipes leve em consideração os proprietários das aplicações subjacentes para garantir o monitoramento adequado de alertas e permissões por meio de ferramentas de plano de controle mestre (MCP), eliminando planilhas manuais.

-----

**Descobertas da Frente de Negociação e Arquitetura de Fachada**: Eduardo Costa apresentou os aprendizados das sessões de descoberta sobre a frente de negociação, propondo que uma plataforma de negociação atue como uma fachada centralizada para múltiplos canais (aplicativo, agente conversacional e backoffice interno), realizando checagens de elegibilidade e iniciando fluxos de contratação, com a integração do TopUp nesse portfólio de negociação.

-----

**Alinhamento entre a Plataforma de Negociação e o Decision Hub**: Aurélio Saraiva e Ana Lucia debateram a relação entre a plataforma de negociação e o Decision Hub, alinhando com Rodrigo Silva De Carvalho e Eduardo Costa que a plataforma de negociação funciona como o ponto de entrada e registro de todas as negociações (incluindo descontos e extensões), enquanto o Decision Hub gerencia a lógica de decisão subjacente, com uma possível evolução futura para separar a persistência de dados no Databricks.

-----

**Desafios na Esteira de Reestruturação e Regras de Negócio**: Eduardo Costa apontou dificuldades técnicas na construção de calculadoras de preço e motores de regras para fluxos de reestruturação a partir do zero, enquanto Rodrigo Silva De Carvalho enfatizou a necessidade de intensificar o alinhamento com os times de motores e portfólio, liderados por Zandoná e Tatiana, para validar provas de conceito do motor interno para as entregas do quarto trimestre.

-----

**Modo Operandi e Urgência nas Definições de Reestruturação de Crédito**: Ana Lucia expressou forte preocupação com a indefinição de regras operacionais e lógicas de negócio para reestruturações de crédito, alertando que, sem um alinhamento imediato envolvendo Margulies e Érica antes de Margulies entrar em licença médica em duas a três semanas, premissas fundamentais sobre reestruturações e impactos nos fundos podem ficar inviabilizadas.

-----

**Aplicação de Descontos e Acordo com a Fornecedora do Recupera**: Ana Lucia relatou que, devido a quedas recorrentes de sistema e problemas operacionais com a ferramenta Recupera neste ano, a fornecedora concordou em finalizar as funcionalidades de registro de descontos sem custo adicional, com entrega prevista para a próxima semana, embora Ana Lucia e Eduardo Costa tenham pontuado que a fornecedora focou excessivamente no motor e inicialmente negligenciou a experiência de interface e a multicanalidade.

-----

**Plano de Descontinuidade Futura da Plataforma Recupera**: Ana Lucia, Rodrigo Silva De Carvalho e Aurélio Saraiva discutiram a estratégia de eventualmente descontinuar o Recupera assim que os canais de autoatendimento e as plataformas de negociação absorverem toda a lógica de atendimento e descontos, ressaltando que a descontinuação imediata é inviável devido à alta dependência da gestão de cobranças em atraso superior a noventa dias (NPL) e agências terceirizadas de cobrança.

-----

**Rastreamento de Dados do Guardian e Identificação de Clientes PEP**: Rodrigo Silva De Carvalho, Aurélio Saraiva e Ana Lucia abordaram brevemente questões de rastreamento de dados vinculadas ao sistema Guardian, com Aurélio Saraiva mapeando as fontes legadas e sinalizando lacunas de notificação sobre pessoas politicamente expostas (PEP) identificadas pelos motores de decisão.

-----

**Identificação e Notificação de Clientes PEP**: A discussão aborda a falha do motor em notificar quando ocorre a incidência de clientes PEP Pro Guard. Aurelio Saraiva aponta que o motor não está enviando essa notificação. Ana Lucia lembra que existe um fluxo manual para PEP dentro do critério de gray zone do topup, sugerindo o envolvimento dos motores e do time de programa de risco para extrair tal informação. Aurelio Saraiva esclarece que a notificação deve ocorrer após a assinatura do contrato, devendo a informação ser repassada ao banquinho como cliente PEP e cliente SCD, além de abranger a parte de cartões de benefícios.

-----

**Conformidade Regulatória dos Cartões Pomelo e do Sistema Guard**: O grupo discute a falta de integração dos novos cartões da Pomelo e a operação do Guard para fins regulatórios. Aurelio Saraiva menciona que os novos cartões da Pomelo estão fora do fluxo porque a equipe desconhecia a existência do serviço até o dia anterior. Eduardo Costa aponta que há custos para isso e uma exigência regulatória de contar com um parceiro para receber os dados. Aurelio Saraiva explica que o Guard opera dentro da VPC como um software voltado à notificação exigida pelo Banco Central, utilizando a rede RTM para comunicação. Eduardo Costa expressa que nunca havia ouvido falar da ferramenta, enquanto Rodrigo Silva De Carvalho observa que o recurso só foi lembrado porque parou de funcionar. Ana Lucia argumenta que, devido à comunicação via rede RTM, o assunto deveria pertencer ao escopo de banking e não a um time de fintech ou a uma unidade de negócios. Ao final, Aurelio Saraiva decide apurar as informações internamente antes de trazê-las para discussão, evitando envolver equipes sem o contexto histórico de quatro anos para não gerar mais complicações.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=1Y00-rplCDe5CTUyj2g5DxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
