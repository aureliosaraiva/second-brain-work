---
title: Technology Leadership Sync
date: 2026-11-11
datetime_madrid: "2026-11-11 16:10"
datetime_brt: "2026-11-11 12:10"
source: gemini-meet-notes
drive_id: 1YDyqa5RrY2xTSYwr2CslzV8e2QkfTqmaYFTWYn80Zsk
drive_url: null
owner: rafael.leonardo@creditas.com.br
language: null
guests: [Ana Lucia, Aurelio Saraiva, Eduardo Costa, Felipe Dias, Jonattas Pedroso, Rafael Leonardo, Renato Zannon]
absent: [Eduardo Maçan]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-11-11_technology-leadership-sync/gemini-WYn80Zsk.md
raw_id: reu-2026-11-11-technology-leadership-sync
---

# Technology Leadership Sync

## Resumo

Atualização sobre logs e infraestrutura com foco em segurança e alinhamento técnico.

**ADR de Logs e Infraestrutura**
A discussão inicial abordou a revisão da ADR de logs e a escolha entre Terraform e DLC para a memória de agentes AWS. A equipe optou por manter o Terraform temporariamente devido a limitações de versão.

**Redução de Volume de Logs**
Métricas apresentadas demonstraram significativa redução no volume de emissão de logs da aplicação Hermes. A estratégia priorizou enxugar o volume atual antes da implementação de cotas segregadas.

**Segurança e Autenticação Futura**
O hardening do Kong avançou com a implementação do plugin JWT para controle de acessos internos. Questões complexas de autenticação e autorização serão direcionadas para uma sincronização dedicada no próximo período.

## Detalhes

**Atualização sobre a ADR de Logs**: Felipe Dias relata que retomou a discussão sobre a ADR de logs após alinhamento com a Inage Foundation, tendo compartilhado o documento com Eduardo Costa e Jeff Joseph para validação das adequações solicitadas.

-----

**Infraestrutura de Memória para Agentes e Uso de Terraform**: Felipe Dias propõe o uso de uma Digital Line Component (DLC) utilizando o agent core memory da AWS para declarar memória de agentes como infraestrutura no Creditas, visando padronização e gestão por IAM. Rafael Leonardo argumenta que a DLC depende de uma CloudFormation stack cuja versão do provedor da AWS não está disponível na plataforma atual, recomendando manter o repositório Terraform por questões de timing e portar para DLC no futuro. Felipe Dias concorda em seguir com o Terraform, mas relata um bloqueio de permissão para executar o 'play' que depende de auxílio da equipe de foundation.

-----

**Definição de Monorepo no Contexto de Dados**: Felipe Dias menciona que está redigindo uma ADR para conceituar o uso de monorepo no contexto de dados, abordando a necessidade de tratar cada ambiente virtual de modelos de aprendizado de máquina como processos isolados para evitar desvios (drift) em produção. Eduardo Costa observa que diversos projetos utilizam monorepos na empresa, mas carecem de um guia formal de boas práticas.

-----

**Redução de Volume e Indexação de Logs**: Rafael Leonardo apresenta métricas de consumo de logs demonstrando uma redução de 98% no volume de emissão da aplicação Hermes e a transferência de 20 milhões de eventos diários para o índice principal. Eduardo Costa questiona sobre a adoção de cotas por tribo, e Rafael Leonardo explica que a prioridade atual tem sido enxugar o volume de emissão das principais aplicações em conjunto com os times para ganhar fôlego antes de implementar cotas segregadas no primeiro trimestre.

-----

**Otimização e Estratégia de Logs por Requisição**: Aurélio Saraiva levanta questionamentos sobre a identificação automatizada de logs relevantes para os agentes, e Rafael Leonardo detalha a estratégia de mudança de paradigma para emissão consolidada por transação (lazy log) em vez de múltiplos registros de depuração por operação, visando reduzir a indexação. Felipe Dias sugere utilizar a ADR no zelador para auditar a conformidade dos logs.

-----

**Estratégia de Linguagens de Programação para Agentes**: Felipe Dias questiona a estratégia poliglota para o desenvolvimento de agentes em razão do risco de débito de compreensão técnica gerado nas equipes ao utilizarem linguagens desconhecidas. Aurélio Saraiva esclarece que os padrões tecnológicos oficiais da Creditas permanecem consolidados em Kotlin, TypeScript e Python para dados, além de Go em foundation, sem expansão para novas linguagens.

-----

**Comunicação de Diretrizes e Capacitação em Frameworks**: Felipe Dias aponta falhas na comunicação entre iniciativas como o Catelió e os demais times de engenharia, além de expressar preocupação com o uso do framework LangGraph sem o devido domínio técnico pelas equipes. Aurélio Saraiva argumenta que a liderança dissemina as diretrizes em fóruns gerenciais e que a conformidade é validada nos portões de produção, enquanto Rafael Leonardo acrescenta que a adoção de novas DSLs aumenta a carga cognitiva, tornando mandatórios investimentos em cultura e capacitação caso sejam adotadas.

-----

**Hardening do Kong e Controle de Clientes Internos**: Rafael Leonardo detalha o progresso no endurecimento (hardening) do Kong com o plugin JWT, implementando validações baseadas em clientes internos no ambiente de homologação (staging) e planejando a transição para a versão 3 do plugin para restringir acessos não declarados nas rotas.

-----

**Segurança de Acesso e Implementação Futura de Service Mesh**: Felipe Dias e Eduardo Costa discutem restrições de acesso na Feature Platform e no Dendrito. Rafael Leonardo explica que o controle de comunicação entre aplicações e o acesso à Feature Platform não serão resolvidos por plugins de autorização no Kong este ano, mas serão endereçados no próximo ano por meio de Service Mesh, separando autenticação, autorização e comunicação de API.

-----

**Criptografia Individual e Controle de Acesso**: Aurelio Saraiva discute a criptografia individual da comunicação como assunto de infraestrutura e aponta que várias aplicações carecem de camada de validação de autenticação, sugerindo o uso do Cong para prover controle de acesso automático ou a adoção de Crit JWT para endpoints como o do Ringer, além de citar o CF mex. Rafael Leonardo argumenta que o CF mex não soluciona o problema, enquanto Aurelio Saraiva pondera que a ferramenta ajuda a definir quem possui acesso, estabelecendo paralelo com o funcionamento do cliente interno.

-----

**Direcionamento da Pauta de Autenticação e Autorização**: Rafael Leonardo propõe direcionar o debate exclusivamente para o tema de autenticação e autorização em uma sincronização dedicada, sugerindo a participação de Fonseca e Zanon devido ao roadmap de curto prazo que eles possuem para essas questões. Rafael Leonardo compromete-se a solicitar que Fonseca e Zanon liderem esse tópico antes da próxima sincronização de tecnologia, contando com a concordância de Aurelio Saraiva, o fechamento conduzido por Felipe Dias e as despedidas de Eduardo Costa.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=W5r8LtwNm8_B2sCQSKD_DxIYOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
