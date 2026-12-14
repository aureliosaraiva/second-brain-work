---
title: Sync Eng BUs
date: 2026-10-30
datetime_madrid: "2026-10-30 20:58"
datetime_brt: "2026-10-30 16:58"
source: gemini-meet-notes
drive_id: 1nRZ7DH_81jxAgeKFYzmIIoDaew__3yeaZVuaM4BSmdE
drive_url: null
owner: eduardo.macan@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Maçan, Henrique Luiz Sousa, Jonattas Pedroso, Leandro Varella Tocachelis, Rafael Poltronieri Xavier Borges, Renan Santos, Ronaldo Dias]
absent: [Renato Zannon]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-10-30_sync-eng-bus/gemini-aM4BSmdE.md
raw_id: reu-2026-10-30-sync-eng-bus
---

# Sync Eng BUs

## Resumo

Reunião de alinhamento com foco em suporte, automação, custos operacionais e segurança.

**Instalação de Ferramentas**
Dificuldades de instalação exigem uso do Service Desk.

**Chamados e Automação**
Volume alto de chamados gera estresse nas equipes técnicas. Proposta de bot no Slack para triagem.

**Segurança e Custos**
Aprovado desligamento da base de BI para reduzir custos. Mitigação de ataques de SMS com limites de taxa.

## Detalhes

**Instalação de Ferramentas e Suporte de Segurança da Informação**: O problema discutido envolveu dificuldades e dúvidas recorrentes de instalação de softwares e bibliotecas nas máquinas da equipe. Rafael Poltronieri Xavier Borges e Leandro Varella Tocachelis conversaron sobre obter devolutivas do Cláudio e alinhar com Lê Razia da área de segurança da informação (Infossec). Rafael Poltronieri Xavier Borges esclareceu que novas instalações exigem o uso do Service Desk e que solicitações com descrições adicionais de bibliotecas (como C++) podem ser fechadas automaticamente sem executar os complementos necessários. Ficou decidido que Leandro Varella Tocachelis enviaria uma mensagem para Lê Razia para verificar o andamento das instalações do Cloud nas máquinas.

-----

**Sobrecarga de Chamados e Desconhecimento de Regras de Negócio pelas BUs**: Andre Da Silva Cardoso relatou um estresse elevado com as Unidades de Negócio (BUs) que abrem chamados sem dominar as próprias regras de negócio, exigindo que desenvolvedores como Eduardo Maçan gastem horas em análises complexas que apontam erros básicos de restrição (como pedidos de 120 meses de parcelas onde não é permitido). Renan Santos e Henrique Luiz Sousa corroboraram que equipes operacionais frequentemente abrem chamados ignorando o suporte de nível um (N1) e acionando diretamente o time de engenharia no Slack. Leandro Varella Tocachelis sugeriu conversar com lideranças técnicas e principles como Ana Basse para compartilhar essa dor e melhorar o treinamento interno. Eduardo Maçan orientou o levantamento de evidências históricas para realizar uma reunião de alinhamento com as lideranças técnicas das BUs.

-----

**Automação de Triagem de Chamados com Agentes Conversacionais no Slack**: Diante do alto volume de chamados repetitivos encaminhados diretamente aos canais de engenharia, Andre Da Silva Cardoso e Renan Santos discutiram a implementação de soluções automatizadas. A proposta levantada envolve o desenvolvimento de um bot ou agente conversacional no Slack utilizando Claude para realizar um pré-atendimento, consultar documentações e verificar os critérios dos chamados antes de gerar interrupções na equipe técnica. Eduardo Maçan confirmou que a construção de um bot com integração de callbacks e Claude é viável para automatizar essa triagem inicial.

-----

**Divergências nas Métricas de Conversão da Esteira Antiga**: Renan Santos abordou a confusão gerada por dados e formatos de apresentação relativos à taxa de conversão, onde a linha de base da esteira antiga subiu de 6% para 9% após ajustes de perfil (excluindo top-up e perfis de não-donos). Renan Santos apontou dificuldades na mensuração oficial feita pela equipe de analytics em comparação ao rastreamento próprio ("clandestino"). Eduardo Maçan solicitou o agendamento de uma reunião para segunda-feira no primeiro horário para alinhar e resolver as definições analíticas com a equipe, embora Renan Santos tenha lembrado que estará de férias no período.

-----

**Desenvolvimento da Nova Esteira de Home**: O problema abordado consistiu na complexidade e lentidão do fluxo atual de crédito imobiliário (home), que apresenta gargalos de performance na análise de crédito (PQ) e leva semanas para conclusão. Renan Santos explicou que o desenvolvimento da nova esteira não ocorrerá de ponta a ponta inicialmente, focando primeiro na etapa inicial de análise e integração com o motor de políticas para automatizar e padronizar o fluxo de forma semelhante à esteira de veículos (alto). A equipe de desenvolvimento está dedicada à revisão técnica dos sistemas envolvidos para decidir os pontos de bifurcação e otimização.

-----

**Desligamento da Base de Dados de BI**: Com o objetivo de reduzir custos operacionais com infraestrutura ociosa, Eduardo Maçan comunicou que a equipe obteve a aprovação de Michele para o desligamento da base de dados de BI. Após ponderações sobre realizar a ação antes de véspera de feriado, Eduardo Maçan e Leandro Varella Tocachelis alinharam que o desligamento (shutdown) da máquina ocorrerá no primeiro horário de terça-feira, mantendo o ambiente sem descomissionamento imediato por um período para validação de benefícios financeiros.

-----

**Renovação e Modelo de Cobrança do Contrato ClickSign**: Eduardo Maçan apresentou os dilemas na renovação do contrato da ClickSign, destacando que a proposta de pagamento de um valor anual fixo trazida por Núbia poderia compensar variações caso houvesse múltiplos fornecedores, em contraste com o modelo atual baseado em cotas mínimas de 120.000 assinaturas mensais. Henrique Luiz Sousa, Renan Santos e Eduardo Maçan discutiram o modelo de cobrança por envelopes em vez de assinaturas individuais, onde múltiplos documentos enviados em um único link/envelope contam como uma única assinatura ou cobrança. Eduardo Maçan solicitou que Henrique Luiz Sousa revisasse o modelo de cobrança até terça-feira, e Eduardo Maçan confirmou que alinhará com Ricardo Forcano e Mazuk para fechar o contrato com a ClickSign até sexta-feira devido aos reajustes nas tabelas de preços.

-----

**FinOps e Limpeza de Recursos Órfãos em Nuvem**: Andre Da Silva Cardoso pontuou a necessidade de fortalecer as práticas de FinOps após identificar projetos antigos do México rodando ativamente em ambientes de produção com ícones desatualizados da Creditas, gerando custos de recursos desnecessários. Eduardo Maçan destacou que manter ativos de produção não monitorados e sem uso conhecido representa um risco grave de segurança e exploração por invasores. A equipe, incluindo Aurélio, tem atuado na varredura e desligamento desses recursos órfãos para otimizar os custos e a segurança da nuvem.

-----

**Auditoria de Segurança, Relatórios do Semgrep e Mitigação de Ataques de SMS no México**: Eduardo Maçan relatou descobertas de credenciais de teste em códigos após análises com Claude e alertou sobre a importância de consultar os relatórios de segurança do Semgrep disponíveis no Developer Hub para tratar pendências no backlog de forma proativa. Além disso, Eduardo Maçan e Andre Da Silva Cardoso detalharam ataques recentes de robôs ("SMS pumping") direcionados à criação de leads no México, que resultaram em dezenas de milhares de dólares em custos não autorizados de envio de SMS. Como mitigação, a equipe implementou limites de taxa (rate limit), restrições por faixa de IP (com liberação de lista branca para o escritório) e avaliações para adoção de Cloudflare Turnstyle e autenticação de APIs baseada em tokens de aplicativo, conforme compartilhado por Rafael Poltronieri Xavier Borges e Eduardo Maçan.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=NyagYOruUGkvBy4Jw9j7DxIOOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
