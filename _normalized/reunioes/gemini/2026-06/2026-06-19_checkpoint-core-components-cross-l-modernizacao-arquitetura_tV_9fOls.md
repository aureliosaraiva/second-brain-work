---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-06-19
datetime_madrid: "2026-06-19 16:59"
datetime_brt: "2026-06-19 11:59"
source: gemini-meet-notes
drive_id: 14s823vg9l5Wq6mLzYqNJe639X3W7wlujfrBtV_9fOls
drive_url: "https://docs.google.com/document/d/14s823vg9l5Wq6mLzYqNJe639X3W7wlujfrBtV_9fOls/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Andre Sanches Baliulevicius, André Paz, Aurelio Saraiva, Bruna Iosimura, Chinnon Santos, Daniel Gonçalves, Eduardo Costa, Eduardo Maçan, Erika Miwa Takahama, Flávio Costa Schechter, Francisco Tega (Tega), Gabriela Marques, Guilherme Malinski, Gustavo De Paschoa Nolasco De Castro, Henrique Luiz Sousa, Ivan Domingos Francisco, Jovana Caetano, Leonardo Cruz, Leonardo Sciola, Lucas Satiro, Lucas Souza, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Paluan Batista Zamproni, Paula Carolina Silva, Rafaela Grochewski, Raul Sobota, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Victor Barros Maciel, Vinicius Gomes Felipe, Yasmin Alves]
absent: [Daniely Luz Santos, Guilherme Dekker, Marcelo Lucio Onofre Nogueira, Maria Moreira, Marina Prevot, Max Barroso, Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-19_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-tV_9fOls.md
raw_id: reu-2026-06-19-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

Reunião definiu cronogramas de entrega para julho e estratégias para Q3 com foco na esteira B2B.

**Cronograma e Comunicação Transacional**
Entregas de junho finalizam dia 6 de julho. Implementação da régua de comunicação transacional via Customer.io prioriza comprovação de renda e vistoria.

**Estratégias e Integrações Q3**
Metas para Q3 buscam migrar até 50% do tráfego para a nova esteira. Integrações de parceiros via API usarão flags para liberação gradual.

**Componentes e Pendências Técnicas**
Desenvolvimento do driver da Transunion é prioridade máxima. Portal de operações mantém prazo de implantação para 6 de julho.

## Detalhes

- **Abertura e Logística**: Tatiana Nogueira inicia a reunião informando que manterá a câmera desligada devido a um problema oftalmológico e que alguns tópicos da agenda serão adiados para a semana seguinte, mantendo o foco nas entregas de junho e no planejamento de Q3.
  - **Itens de Pauta Adiados**: Tatiana Nogueira comunica que a revisão do PI Planning, a definição da jornada do garantidor (que requer a participação da equipe de risco) e a definição de escopo para edição de dados serão postergadas para a próxima semana.
  - **Régua de Comunicação Transacional**: Tatiana Nogueira destaca a urgência da régua de comunicação transacional no Customer.io, que deve incluir componentes de comprovação de renda, residência e vistoria. Renan Santos e Guilherme Malinski ficam responsáveis por garantir que todos os eventos de início e fim de etapa estejam contemplados.
  - **Cronograma de Entregas de Junho**: Tatiana Nogueira estabelece a meta de concluir todas as frentes de trabalho até a próxima sexta-feira, dedicando a semana seguinte (iniciando em 29 de junho) para testes, com o objetivo de realizar a implantação oficial em 6 de julho. Renan Santos auxiliará na filtragem das pendências via planilha do PMO.
  - **Estratégias para Q3**: Aurélio Saraiva enfatiza a necessidade de definir metas e datas claras para Q3, visando expandir a esteira de novos produtos para um volume entre 30% e 50% do tráfego total, a fim de garantir a desativação da esteira antiga até o final do ano.
  - **Status da Esteira B2B e Acquisition**: Renan Santos, Leonardo Cruz e Chinnon Santos discutem o desenvolvimento para o B2B e consumo de eventos de aquisição. O processo de discovery foi concluído e a expectativa é iniciar os testes em ambiente de staging até a próxima quinta-feira.
  - **Integração de Parceiros via API**: A equipe alinha a habilitação de parceiros como PicPay e Serasa na nova arquitetura através de flags na API. Gustavo De Paschoa Nolasco De Castro confirma que é possível realizar o controle percentual diretamente via política, permitindo uma liberação gradual e segura.
  - **Componente de Assinatura em Tela**: Guilherme Malinski informa que a assinatura em tela será finalizada na próxima semana e integrará a nova API desenvolvida. Bruna Iosimura esclarece que, embora o contrato seja exibido em tela, o envio do token de segurança continuará ocorrendo via SMS.
  - **Fluxo de Quitação de Débitos**: Tatiana Nogueira discute com Eduardo Maçan e Aurélio Saraiva a quitação automática de débitos veiculares (como multas e IPVA) durante a jornada de top-up. O objetivo é entender se o fluxo atual de AutoFim pode ser adaptado ou integrado à nova esteira de reestruturação.
  - **Desenvolvimento de Motores e Políticas**: Gustavo De Paschoa Nolasco De Castro atualiza que o desenvolvimento dos campos e políticas de crédito está em andamento, com coordenação pontual pendente com Francisco Tega.
  - **Orquestração e Dados**: Renan Santos relata que a integração do orquestrador com os novos componentes está em desenvolvimento, com a meta de conclusão alinhada para o dia 30 de junho.
  - **Status dos Componentes de Trust (Residência e Renda)**: Guilherme Malinski informa que o componente de residência está pronto para testes em staging. O componente de renda está com o desenvolvimento em andamento, mas requer a criação de um driver específico para a Transunion, o que demanda atenção para não comprometer a data de entrega.
  - **Urgência no Pedido à Transunion**: Aurélio Saraiva e Tatiana Nogueira reforçam que a solicitação do driver à Transunion é uma prioridade máxima. O time, incluindo Gustavo De Paschoa Nolasco De Castro, se organiza para abrir o pedido prontamente, dado o prazo de 14 dias úteis para processamento.
  - **Benchmark de OCR**: Guilherme Malinski explica que o uso do OCR (Reconhecimento Óptico de Caracteres) para extração de dados passará por um novo benchmark com o time de fraude assim que o ambiente de produção for liberado, visto que os testes iniciais não foram satisfatórios.
  - **Portal de Operações**: Guilherme Malinski define que o portal de operações, que servirá de suporte para a tomada de decisão em biometria, renda, residência e documentoscopia, segue em desenvolvimento paralelo, mantendo o prazo de implantação para 6 de julho.
  - **Tratamento de Leads de Retorno (Return)**: Aurélio Saraiva e Renan Santos debatem a complexidade dos leads de retorno, que atualmente possuem fluxos variados (revividos em AutoFim ou recriados em aquisição). Fica acordado que uma agenda dedicada será criada para mapear esse processo para a nova esteira, pois não há um equivalente direto na solução atual.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=SLMGJXP6SubHnHPsoi7ODxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
