---
title: Reestruturação / Solução Tecnica
date: 2025-06-30
datetime_madrid: "2025-06-30 14:34"
datetime_brt: "2025-06-30 09:34"
source: gemini-meet-notes
drive_id: 1BVDOooYyEy8TVFVTx7gy085R_01654tGWHSEX5umImk
drive_url: null
owner: aurelio.saraiva@creditas.com.br
language: null
guests: [André Paz, Aurelio Saraiva, Renato Zannon]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2025-06-30_reestruturacao-solucao-tecnica/gemini-EX5umImk.md
raw_id: reu-2025-06-30-reestruturacao-solucao-tecnica
---

# Reestruturação / Solução Tecnica

## Resumo

André Paz, Aurelio Saraiva e Renato Zannon discutiram as complexidades da renegociação e reestruturação de dívidas, destacando a confusão de terminologia e as limitações dos sistemas atuais que impactam a atuação da área de Collections. Eles abordaram as regras impostas pelos fundos credores, que exigem um pagamento prévio de clientes inadimplentes para renegociação, e as restrições da política de crédito da empresa para gerar novos contratos para clientes já inadimplentes. A discussão também incluiu o impacto da inadimplência na cessão de contratos entre fundos e a necessidade de alinhar as operações internas com as regras de elegibilidade e covenants dos fundos.

## Detalhes

- **Nomenclatura e Sistemas de Renegociação/Reestruturação** André Paz iniciou a discussão sobre a confusão na terminologia de renegociação e reestruturação, que varia dependendo do contexto e dos nomes dados nos sistemas ao longo do tempo. Ele explicou que, no contexto de "collections", reestruturação se refere ao sistema que cuida das alterações contratuais dentro da CCB sem gerar um novo contrato, como mudança de datas e taxas. André Paz mencionou que essas alterações são formalizadas por um termo aditivo assinado pelo cliente e pelo fundo credor, com a restrição de não modificar o saldo devedor devido às limitações do sistema do fundo.
  - **Atuação e Desafios da Área de Collections** André Paz descreveu que a área de Collections hoje é focada em clientes inadimplentes, mas historicamente era parte da tribo Rilex, responsável por todos os sistemas, incluindo os de CX. Essa separação gerou dificuldades, pois os sistemas de CX ainda estão sob responsabilidade de Collections, criando uma divisão de responsabilidades inadequada. André Paz apontou que funcionalidades para contratos, desenvolvidas por FinOps para cobrança ou suporte, são disponibilizadas para todos os contratos, exigindo que Collections desenvolva um front-end para clientes inadimplentes e, separadamente, outro para CX atender clientes adimplentes.
  - **Regras Específicas para Clientes Inadimplentes** André Paz explicou que clientes inadimplentes possuem um conjunto de regras adicionais, influenciadas pelas restrições dos fundos. Ele citou o exemplo da flexibilização de parcelas, que pode ser vista como uma maquiagem de inadimplência pelos fundos, gerando reclamações. André Paz também mencionou a existência de um desejo de segmentar as ofertas e limites de alterações contratuais por nível de senioridade dos consultores. Aurelio Saraiva complementou com exemplos de práticas passadas em consignado que visavam postergar o PDD, mas que foram criticadas pelos fundos.
  - **Imposições dos Fundos e Política de Crédito** André Paz detalhou que existem regras impostas pelos fundos, principalmente para evitar o mascaramento da inadimplência. Uma dessas imposições é a necessidade de o cliente inadimplente efetuar um pagamento como pré-condição para a renegociação. Aurelio Saraiva questionou a possibilidade de sempre gerar um novo contrato em vez de modificar o existente para contornar as regras dos fundos. André Paz respondeu que, embora não haja regra específica do fundo, essa prática esbarra na política de crédito da empresa, pois implicaria em originar um novo contrato para um cliente já conhecido como inadimplente. Aurelio Saraiva concluiu que o bloqueio principal seria a política interna, e se uma política específica fosse criada, esse processo de quitação e reinserção de contrato seria viável. André Paz concordou, mas ressaltou que isso levantaria a questão da política de crédito ao originar CCBs de alto risco.
  - **Processo de Cessão de Contratos e Impacto da Inadimplência** Renato Zannon perguntou se a cessão de empréstimos envolve CCBs ou empréstimos, e como a geração de um novo contrato afetaria esse processo. André Paz esclareceu que a cessão é da CCB, um contrato de compra e venda entre credores. Ele explicou que dentro do ecossistema da empresa, apenas um fundo (Tempos) aceita comprar contratos inadimplentes. André Paz enfatizou que a inadimplência é um problema sério, pois limita as movimentações de contratos entre os fundos. Aurelio Saraiva questionou se um contrato novo gerado se tornaria adimplente e poderia ser movimentado livremente entre os fundos. André Paz explicou que sim, para todos os efeitos, é um contrato novo, mas carregaria o risco de inadimplência do cliente original. Ele também mencionou um fluxo específico no eConsignado para evitar a saída de dinheiro da SCD durante a cessão. Renato Zannon reconheceu a complexidade do processo, especialmente em relação à necessidade de políticas diferentes para a cessão de contratos recém-renegociados.
  - **Elegibilidade dos Fundos e Covenant** André Paz explicou que os fundos possuem regras de elegibilidade para os contratos que aceitam comprar. Além disso, existe o covenant do fundo, que estabelece limites na composição da carteira, como um percentual máximo de contratos com alto LTV. Ele alertou que a geração excessiva de CCBs de um determinado perfil de risco pode levar a problemas de escoamento, pois interfere na carteira dos fundos e eles param de comprar. Renato Zannon concluiu que as opções de renegociação e reestruturação são indiretamente influenciadas pelos fundos para os quais os contratos são cedidos. André Paz corrigiu, afirmando que a nova CCB pode ser vendida para qualquer fundo, mas o problema se torna sistêmico pela necessidade de uma rota para escoar essa nova CCB, algo que os sistemas atuais não conseguem calcular devido a problemas de informações dessincronizadas entre a empresa e os fundos. André Paz finalizou mencionando que muitos processos são feitos fora do sistema, causando essa desincronização na visão do "estoque" do fundo.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Dm6rpy70Hm07MsvNRUISDxIWOAIIigIgABgF
