---
title: "Alinhamento Novo AE [prodtech e design]"
date: 2026-12-01
datetime_madrid: "2026-12-01 15:20"
datetime_brt: "2026-12-01 11:20"
source: gemini-meet-notes
drive_id: 1Ecqte4555oRDSg7vIYjCJkLYGKggnWWoHu1YunpuZSA
drive_url: null
owner: renan.santos2@creditas.com
language: null
guests: [Aurelio Saraiva, Eduardo Maçan, Gabriela Marques, Lucas Satiro, Raul Sobota, Renan Santos, Ronaldo Dias, Tatiana Nogueira]
absent: [Erika Miwa Takahama, leonardo.sciola@creditas.com, rafaela.grochewski@creditas.com]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-12-01_alinhamento-novo-ae-prodtech-e-design/gemini-YunpuZSA.md
raw_id: reu-2026-12-01-alinhamento-novo-ae-prodtech-e-design
---

# Alinhamento Novo AE [prodtech e design]

## Resumo

Identificação de falhas com ajustes de formulários e modelagem de ativos para home equity

**Correção de formulários B2B**
Ausência do número do endereço descartava leads B2B no início do fluxo. Correção via código foi priorizada para agilizar o processo.

**Modelagem de Home Equity**
Apresentada iniciativa para estruturar imóvel como asset único com histórico. Definido modelo de low application para múltiplas matrículas.

**Visualizador e PJs**
Visualizador de propostas será adaptado para contemplar relacionamentos complexos. Modelagem de pessoas jurídicas exigirá revisão de atributos.

## Detalhes

**Identificação de Falhas em Leads de B2B**: Ronaldo Dias relatou que os leads de B2B habilitados para 1% dos não-Ceraz e PicPay na segunda-feira anterior estavam sendo descartados no início do fluxo. Renan Santos investigou e descobriu que o problema ocorria devido à ausência do número do endereço, campo considerado obrigatório no formulário padrão.

-----

**Discrepâncias de Endereço com Parceiros**: Ronaldo Dias destacou que, embora os parceiros afirmassem que 97% dos clientes enviavam o número, a amostragem real indicou o oposto. Eduardo Maçan e Ronaldo Dias avaliaram que forçar adequações sistêmicas nos parceiros é complexo, sendo mais viável permitir a entrada do lead sem o número e realizar o ajuste durante a jornada.

-----

**Impacto de CEPs Municipais e Experiência do Usuário**: Ronaldo Dias e Eduardo Maçan discutiram que, em municípios onde o CEP abrange a cidade inteira, o preenchimento automático omite o logradouro e gera exigências desnecessárias de comprovante de residência. Eduardo Maçan defendeu que a interface deveria detectar a ausência de logradouro e habilitar o campo para preenchimento, embora a equipe de automóveis tenha ressalvado preocupações com a queda de conversão.

-----

**Solução Temporária e Ordem da Jornada para B2B**: Ronaldo Dias explicou que a ordem da jornada posiciona os dados residenciais após biometria e documentoscopia, antes do Pix. Como alternativa de curto prazo para B2B, Ronaldo Dias sugeriu forçar uma análise na zona cinza quando o número estiver ausente, exigindo o comprovante de residência para que a mesa de formalização atualize o cadastro. Eduardo Maçan, juntamente com Tatiana Nogueira, alinhou o uso dessa solução paliativa enquanto mede o impacto operacional.

-----

**Correção no Lead Form Review de Acquisition**: Ronaldo Dias apontou que a tela de revisão de formulários também apresenta falhas ao omitir o número do endereço em cadastros recentes. Como o componente pertence ao ambiente de acquisition interno, Ronaldo Dias destacou que a correção via código é mais ágil do que depender de alterações por parte dos parceiros.

-----

**Conceito de Asset Único para Home Equity**: Ronaldo Dias apresentou a iniciativa de criar o asset V0 para home equity, estruturando o imóvel como um ativo único com histórico e linha do tempo cronológica, seguindo a diretriz inspirada em automóveis. Eduardo Maçan e Ronaldo Dias pontuaram a possibilidade de reaproveitar consultas de zoneamento do IBGE (sensoritas) e dados de matrículas.

-----

**Desafios de Chave Única e Múltiplas Matrículas**: Ronaldo Dias e Renan Santos debateram a complexidade de definir uma chave única para garantias imobiliárias, visto que a matrícula é obtida tardiamente e o endereço constitui texto livre. Ronaldo Dias e Eduardo Maçan analisaram o tratamento de operações com múltiplas matrículas, como apartamentos e vagas de garagem registradas em separado, definindo que o formato adequado seria um low application com múltiplos assets.

-----

**Teste de Desempenho de Aprovação na Infraestrutura Nova**: Ronaldo Dias informou que a equipe está concluindo na semana um teste no cloud para medir o tempo de resposta na aprovação de crédito de home equity utilizando a nova estrutura de simulação (proposal plan) e precificação com a política atual. O procedimento visa aferir a proximidade com a meta de sub um minuto e avaliar ganhos de performance ao remover o modelo legado.

-----

**Adaptações no Visualizador de Propostas para Vínculos de Pessoas**: Ronaldo Dias destacou que o visualizador de propostas deve ser unificado na Creditas e adaptado para home equity para contemplar os relacionamentos de persons. Ronaldo Dias especificou que, diferentemente de automóveis que abrigam apenas solicitante e garantidor, home equity envolve compositores de renda e os respectivos cônjuges de todos os participantes.

-----

**Modelagem de Pessoas Jurídicas Relacionadas a Pessoas Físicas**: Ronaldo Dias e Eduardo Maçan abordaram a necessidade de armazenar e exibir dados de PJs vinculadas a pessoas físicas analisadas nas operações de home equity. Ronaldo Dias argumentou que a estrutura atual de documentos de person é insuficiente para suportar atributos empresariais como razão social, CNAE e faturamento, exigindo uma revisão de modelagem junto a Aurélio.

-----

**Aba de Imóvel e Alinhamentos Estruturais Futuros**: Ronaldo Dias indicou que o visualizador de propostas contará com uma aba dedicada ao imóvel para exibir endereço, valor informado e dados complementares de laudo. Renan Santos confirmou que os desenvolvedores estarão no escritório na próxima semana para avançar nos pontos discutidos, e Eduardo Maçan reforçou o foco nas entregas fundacionais alinhadas com Forcano.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=15nLGDSP_H_iX_8HC9udDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
