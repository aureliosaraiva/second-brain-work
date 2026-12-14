---
title: GT Estratégico Novo AE
date: 2026-07-10
datetime_madrid: "2026-07-10 16:04"
datetime_brt: "2026-07-10 11:04"
source: gemini-meet-notes
drive_id: 1P9UVD3S1VEzYcy1YdUqiS2-ouRZTxdJIYuYVKtQ_QkE
drive_url: "https://docs.google.com/document/d/1P9UVD3S1VEzYcy1YdUqiS2-ouRZTxdJIYuYVKtQ_QkE/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Carolina Gancev, Eduardo Costa, Eduardo Maçan, Gabriela Marques, Guilherme Dekker, Guilherme Malinski, Karina Lima Guimarães Firmino, Leonardo Cruz, Leonardo Sciola, Lucas Satiro, Lucas Souza, Luccas Speranzini, Paula Carolina Silva, Rafaela Grochewski, Renan Santos, Renato Gonçalves, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Thiago Goncalves, Vinicius Goromar]
absent: [Fabio Zveibil, Igor Oliveira, Marcos Masuchi]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-10_gt-estrategico-novo-ae/gemini-VKtQ_QkE.md
raw_id: reu-2026-07-10-gt-estrategico-novo-ae
---

# GT Estratégico Novo AE

## Resumo

Reunião de alinhamento com foco no terceiro trimestre para otimizar originação via melhorias técnicas e operacionais.

**Status operacional e metas**
O time revisou entregas finalizadas e discutiu metas para o terceiro trimestre visando aumentar a eficiência do funil. Discutiram-se gargalos na esteira de leads e a necessidade de ajustar o fluxo operacional.

**Soluções técnicas e escalonamento**
A equipe implementará uma válvula de escape manual para o time de formalização mitigar perdas na Grayzone. Adicionalmente, confirmou-se a ativação da estrutura da Cédula de Crédito Bancário mãe para otimizar contratos.

**Estratégia e controles futuros**
Decidiu-se focar na segmentação de elegibilidade e levantamento de dados antes de novas expansões. Implementou-se uma política de decisão única para criar tarefas manuais temporárias no backoffice.

## Detalhes

- **Visão Geral e Objetivos do Programa para Q3**: Tatiana Nogueira abriu a reunião apresentando a organização do time para o Q3 e os objetivos gerais do programa, mencionando que as entregas do Q2, incluindo componentes de vistoria, comprovação de renda e residência, foram finalizadas.
  - **Status dos Componentes e Vistoria**: Ronaldo Dias relatou que o time liberou três novos componentes e removeu o "new account", resultando em um volume maior de leads na nova esteira. Foi observado que, embora o fluxo de renda e residência tenha sido validado, nenhum caso de vistoria foi realizado, levando a equipe a investigar possíveis dificuldades dos usuários, enquanto o trabalho no backoffice com "decisões assistidas" segue operacional.
  - **Metas de Originação e Débitos Veiculares**: Tatiana Nogueira discutiu a expectativa de atingir 1% de leads pagos, planejando aumentar os leads elegíveis no topo do funil até o final da próxima semana. Para casos com débitos veiculares, a equipe definirá um fluxo manual com o time de formalização para identificação dos débitos, enquanto uma solução robusta automatizada é desenvolvida para o Q3.
  - **Alinhamento da Nova Esteira e "Top"**: Eduardo Maçan questionou os atrasos na subida do "Top" (Top-up), os quais Tatiana Nogueira atribuiu a alinhamentos necessários sobre a priorização de "CCB mãe", ajustes em aquisição e dependências na política de drivers. Rodrigo Silva De Carvalho esclareceu que a base de pré-análise consegue distinguir entre o novo e o antigo arranjo para direcionar o caminho correto do lead.
  - **Estratégia de Refluxo e Grayzone**: O time discutiu a necessidade de tratar casos de "refluxo" (rework), especificamente os que caem na "Grayzone" da política de contrato, dado o alto índice de desistências observado. Luccas Speranzini sugeriu que esses casos sejam enquadrados pela jornada e importância para o cliente, em vez de tratá-los como um problema genérico de refluxo.
  - **Experiência do Usuário na Hub**: Carolina Gancev explicou que a interface da "Hub" foi desenhada de forma agnóstica para lidar com qualquer refluxo, focando em três tipos de tarefas: reenviar documento, refazer tarefa ou corrigir dado. Itens adicionais, como formulários para garantidores, serão integrados a essa estrutura conforme necessário.
  - **Priorização do Roadmap**: Tatiana Nogueira abordou a priorização do roadmap para Q3, indicando que, embora a inclusão de leads com renda instável e "equity" externo tenham sido priorizadas para alcançar a meta de 30%, a ordem pode ser ajustada conforme a coleta de dados sobre refluxo e as reais necessidades dos clientes.
  - **Framework de Escalonamento**: Luccas Speranzini propôs um framework de decisão focado em identificar qual público priorizar para aumentar a elegibilidade e como calibrar testes para aprender rapidamente. A estratégia sugerida é escalar percentuais de teste para perfis já validados, como o "perfil ouro", mantendo cautela com novos segmentos.
  - **Implementação de "Válvula de Escape"**: Para mitigar o alto volume de leads perdidos na Grayzone, a equipe decidiu implementar uma "válvula de escape" criando tarefas genéricas no backoffice para o time de formalização. Essa medida serve como uma solução temporária de suporte enquanto soluções automatizadas mais sofisticadas são desenvolvidas.
  - **Arquitetura de Contratos**: Guilherme Malinski apresentou o plano de migração para a nova estrutura de contratos, que permitirá que o cliente assine o documento diretamente na tela do autoatendimento, melhorando também a visibilidade do status da assinatura de terceiros, como o garantidor.
  - **Soluções de Trust e Documentoscopia**: Guilherme Malinski detalhou planos para implementar um "fallback" para documentoscopia usando a solução "da certa" caso o fornecedor atual (Serasa) falhe, garantindo a continuidade do fluxo. Também foi mencionada a separação das políticas de biometria e documentoscopia para permitir tentativas flexíveis ao longo do fluxo.
  - **Prevenção a Fraudes e Identificação de Dispositivos**: A equipe discutiu a implementação de identificação de dispositivos (fingerprinting) para reconhecer usuários recorrentes, o que permitiria isentar o cliente de enviar documentos redundantes, como biometria, em novas solicitações de top-up.
  - **Evolução das CJ Tools**: Tatiana Nogueira destacou o foco das "CJ Tools" (customer journey tools) na formalização, com planos de expandir as funcionalidades para os times de crédito e comercial ao longo do Q3 para otimizar o tratamento de casos de Grayzone.
  - **Rollout de CCB Mãe e Top-up**: Guilherme Malinski confirmou a ativação da estrutura "CCB mãe" para a próxima segunda-feira, abrangendo todos os fluxos da nova arquitetura de contratos. A equipe realizará testes para assegurar que esse fluxo permita top-ups e reaproveitamento de garantia dentro da mesma CCB.
  - **Impacto Estatístico e Próximos Passos**: Lucas Satiro alertou que atingir a meta de 1% de leads pagos exigiria 50% dos leads elegíveis, resultando em uma perda potencial de 3,2 milhões em originação se o fluxo não for eficiente. A equipe decidiu não realizar expansões imediatas, focando na revisão do esforço para segmentação de critérios de elegibilidade e no levantamento de dados concretos sobre a Grayzone.
  - **Estratégia de Perfil Ouro e Gargalos na GR Zone**: O grupo debateu a necessidade de analisar os gargalos existentes na "GR zone" e a importância da segmentação para subsidiar futuras movimentações estratégicas. Luccas Speranzini esclareceu que a atual política de contrato para o "perfil ouro" está focada em conduzir processos sem a intervenção da GR zone, ponto que foi validado por Lucas Satiro. Tatiana Nogueira afirmou que investigará esses gargalos para trazer informações detalhadas ao grupo posteriormente.
  - **Impacto da Autonomia do Cliente e Políticas de Crédito**: Andre Sanches Baliulevicius ressaltou que a nova funcionalidade de autoatendimento, que permite aos clientes alterarem seus próprios dados, exige a implementação de políticas mais granulares. O objetivo é permitir a identificação exata de qual dado foi modificado para que o sistema execute uma revalidação automática, evitando que todas as alterações sejam encaminhadas para a mesa de crédito para análise manual.
  - **Coordenação com a Equipe de Prevenção a Fraude**: Andre Sanches Baliulevicius comunicou que está coordenando com a equipe de fraude, especificamente em diálogos com Vitinho e Gui, para assegurar a integridade dos processos. Luccas Speranzini destacou que este acompanhamento é uma premissa fundamental para o negócio. Andre Sanches Baliulevicius esclareceu que esta atenção reforçada visa prevenir possíveis falhas e não constitui um sinal de alerta imediato. Tatiana Nogueira comprometeu-se a levantar esses pontos para discussão e compartilhá-los com os demais participantes.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=pleIn5mc-IdQ4K6hhCE4DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
