---
title: Novo AE - crédito e risco
date: 2026-11-24
datetime_madrid: "2026-11-24 19:58"
datetime_brt: "2026-11-24 15:58"
source: gemini-meet-notes
drive_id: 16Ra5rzSu-XA-dz3Wx96X8wDO0S_grq8rXzotsqDDySE
drive_url: null
owner: tatiana.nogueira@creditas.com
language: null
guests: [Adrielly Pacheco, Andre Sanches Baliulevicius, Aurelio Saraiva, Bruna Iosimura, Caio Quini, Dalton Concencio, Eduardo Costa, Eduardo Mallet, Eduardo Maçan, Felipe Lopes Cuore, Flávio Costa Schechter, Francisco Tega (Tega), Guilherme Malinski, Guilherme Mello Santos, Gustavo De Paschoa Nolasco De Castro, Henrique Carreira, Julia Santos, Leticia De Alencar, Lilian Celeguim, Luccas Speranzini, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Natasha Barros, Raquel Freitas, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thais Matos, Vilka Beckler, Vinny Albuquerque, Vitor Ribeiro]
absent: [Carolina Panissa, Erika Miwa Takahama, Fernando Guimaraes De Andrade Ferreira Dos Santos, Gabriela Marques, Gustavo Bertolino, Lucas Satiro, Luiz Miguel Marques, Marcelo Lucio Onofre Nogueira, Silvio Luiz Gualberto Junior, Vinicius Rodrigues]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-11-24_novo-ae-credito-e-risco/gemini-tsqDDySE.md
raw_id: reu-2026-11-24-novo-ae-credito-e-risco
---

# Novo AE - crédito e risco

## Resumo

Revisão dos fluxos de KYC e tratamento de renda para o rollout de dezembro.

**Fluxo e Custos do KYC**
Discussão abordou o encaminhamento direto de casos de alto risco para a mesa de crédito. Participantes avaliaram que a consulta a birôs no topo do funil otimiza custos operacionais.

**Arquitetura e Alçadas de Risco**
Nova arquitetura modular facilitará o posicionamento dos processos de verificação. Ficou definido que tarefas específicas de risco serão direcionadas a aprovadores experientes em plantões.

**Precedência de Renda**
A regra de precedência de renda utilizará dados confirmados e informados. Decidiu-se restringir essa alteração estritamente ao produto First Loan para mitigar riscos em dados legados.

## Detalhes

**Discussão sobre o Fluxo do Gray Zone e KYC**: Ronaldo Dias iniciou uma discussão pendente da reunião anterior sobre como lidar com o Gray Zone do KYC. Lilian Celeguim explicou que o processo atual é manual e direciona clientes de alto risco para a formalização, enquanto o público de baixo e médio risco segue com comitês internos e o alto risco exige um comitê de crédito. A proposta apresentada foi encaminhar os casos de alto risco diretamente para a mesa de crédito pelo sistema, contornando a formalização.

-----

**Custos de Fornecedores e Desafios de Execução do KYC**: Flávio Costa Schechter esclareceu que a consulta a birôs de KYC, utilizando o fornecedor AML Consulting (chamado de AML), ocorre no final da esteira devido a um contrato de volumetria onde cada consulta excedente custa R$ 1. Flávio Costa Schechter pontuou que casos graves, incluindo indivíduos procurados pela Polícia Federal, percorrem toda a esteira até serem rejeitados no final. A alternativa ideal seria realizar a checagem no topo de funil utilizando bases completas atualizadas diariamente, prática padrão de mercado por ser mais econômica.

-----

**Flexibilidade Arquitetural e Arquitetura Modular**: Flávio Costa Schechter comentou que a antecipação do KYC nunca foi priorizada anteriormente. Andre Sanches Baliulevicius defendeu que o fluxo de trabalho deve ser flexível para acomodar mudanças nas regras de KYC sem engessar o sistema caso o volume de recusas mude. Ronaldo Dias concordou e destacou que a nova arquitetura modular, estruturada em blocos tipo Lego, facilita a movimentação e o reposicionamento desse processo.

-----

**Configuração de Tarefas e Alçadas para Casos de Risco**: Ronaldo Dias sugeriu que o Gray Zone do KYC gere uma tarefa específica na análise de crédito focada em dados cadastrais e verificação de apontamentos, separada das tarefas de limite ou renda. Flávio Costa Schechter e Ronaldo Dias concordaram que a estrutura de alçadas deve ser diferenciada, evitando analistas juniores e direcionando a decisão para aprovadores específicos. Lilian Celeguim e Felipe Lopes Cuore acrescentaram que uma análise inicial por analistas específicos em plantões de fim de semana deve ocorrer antes da aprovação final de Flávio Costa Schechter e Raquel.

-----

**Controles Atuais e Limites de Retorno do Crio**: Flávio Costa Schechter mencionou que o processo alternativo atual (puxadinho V1) utiliza o Slack e o Claude para resumir e registrar PDFs no drive para atender exigências de auditoria interna. Felipe Lopes Cuore ressaltou a necessidade de o PDF do Crio estar disponível na nova tarefa para agilizar a tomada de decisão. Ronaldo Dias informou que o limite de retornos na aba de análises da plataforma de decisioning foi ajustado para o máximo permitido de 50 registros, superando o limite anterior de 10.

-----

**Mapeamento de Funcionalidades para o Rollout de Dezembro**: Tatiana Nogueira informou que está concluindo um trabalho de mapeamento de funcionalidades pendentes para as áreas comercial, de formalização e de crédito para identificar eventuais impeditivos para o rollout programado para dezembro. Tatiana Nogueira relatou que já alinhou os dados com Lilian Celeguim e outras equipes, e consolidará as informações para bater o martelo sobre a priorização na semana seguinte.

-----

**Gestão e Ordem de Precedência para Campos de Renda**: Marcelo Rodrigues (Marcelinho) apresentou uma pauta sobre o tratamento de renda para o produto First Loan, destacando a existência simultânea de dois campos no sistema: renda informada e renda confirmada. Francisco Tega (Tega) sugeriu incorporar a data de inclusão, o status da renda e a renda presumida obtida em birôs (como Fax e PDS) para a tomada de decisão. Flávio Costa Schechter propôs a criação de status adicionais para a renda, considerando testes em andamento de validações automáticas por inteligência artificial através da Factory de Backoffice e modelos sem solicitação de documentos.

-----

**Lógica de Exceção e Tratamento de Renda Isenta**: Renan Santos explicou que, na esteira nova, a renda informada é preenchida pelo cliente, enquanto a renda confirmada ocorre manualmente apenas quando o caso cai em análise de comprovante. Renan Santos e Julia Santos detalharam que para casos considerados isentos pelo Renditas, o sistema sincroniza automaticamente a renda informada para o campo de confirmada. Vilka Beckler ressaltou que alterações de renda para cima ou para baixo exigem uma nova confirmação para garantir a validade dos limites calculados nas operações seguintes.

-----

**Registro de Versões e Auditoria de Renda**: Francisco Tega (Tega) enfatizou a importância de manter um rastreamento completo de alterações de renda para fins de auditoria e para resguardar a instituição contra questionamentos de superendividamento por parte de clientes. Marcelo Rodrigues (Marcelinho) e Ronaldo Dias esclareceram que, tecnicamente, a plataforma gera uma nova versão a cada edição de dados, permitindo auditar o histórico no backoffice de clientes, embora a interface atual seja de visualização voltada para desenvolvedores.

-----

**Limitação da Regra de Precedência de Renda ao First Loan**: Eduardo Costa expressou cautela quanto a possíveis imprecisões em dados históricos de renda em operações antigas de Top-Up. Francisco Tega (Tega) mencionou que há um projeto planejado para 2027 voltado para a reavaliação de fontes de renda (birôs, Open Finance e outras). Devido aos riscos com dados legados, Eduardo Costa e Francisco Tega (Tega) recomendaram aplicar a nova regra de precedência de renda (utilizando renda confirmada e, na ausência, renda informada) estritamente para o produto First Loan neste momento, isolando a alteração por tipo de produto.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=40otkXpK3OVbo731ZR62DxIWOAIIigIgABgBCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
