---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-07-08
datetime_madrid: "2026-07-08 20:38"
datetime_brt: "2026-07-08 15:38"
source: gemini-meet-notes
drive_id: 1u8OQPFve4QVyG9OVA9iQlyzDsGC9q3rnbIdemZmXSkA
drive_url: "https://docs.google.com/document/d/1u8OQPFve4QVyG9OVA9iQlyzDsGC9q3rnbIdemZmXSkA/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Andre Sanches Baliulevicius, Bruna Iosimura, Daniel Gonçalves, Eduardo Costa, Eduardo Maçan, Erika Miwa Takahama, Felipe Lopes Cuore, Francisco Tega (Tega), Guilherme Dekker, Guilherme Malinski, Gustavo De Paschoa Nolasco De Castro, Henrique Luiz Sousa, Ivan Domingos Francisco, Jovana Caetano, Leonardo Sciola, Lucas Satiro, Maria Moreira, Marina Prevot, Max Barroso, Paula Carolina Silva, Rafaela Grochewski, Raul Sobota, Renan Santos, Renato Filippelli, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Victor Barros Maciel, Vitor Ribeiro, Yasmin Alves]
absent: [André Paz, Aurelio Saraiva, Chinnon Santos, Daniely Luz Santos, Flávio Costa Schechter, Gabriela Marques, Leonardo Cruz, Lucas Souza, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Miriam Komatsu, Vinicius Gomes Felipe]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-07-08_checkpoint-core-components-cross-l-modernizacao-arquitetura/gemini-emZmXSkA.md
raw_id: reu-2026-07-08-checkpoint-core-components-cross-l-modernizacao-arquitetura
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

O encontro consolidou o planejamento do terceiro trimestre, definindo metas de conversão e estratégias de formalização contratual.

**Planejamento estratégico do trimestre**
As entregas do segundo trimestre foram validadas, estabelecendo metas de 30% de conversão de contratos para o terceiro trimestre. O produto Top foi temporariamente liberado para usuários sem débitos veiculares.

**Desafios técnicos e operacionais**
A esteira enfrenta desafios na experiência do usuário e falhas na zona cinzenta, impactando a originação. Investigações técnicas e melhorias no monitoramento de jornada são necessárias para reduzir o atrito atual.

**Otimização da formalização contratual**
A prioridade operacional concentra-se na formalização contratual, incluindo o desenvolvimento de tecnologia própria de reconhecimento óptico de caracteres. Casos de erros serão analisados individualmente para ajustar as regras vigentes.

## Detalhes

- **Abertura e integração da equipe**: O encontro iniciou com uma conversa informal entre Tatiana Nogueira, Francisco Tega (Tega) e Rafaela Grochewski sobre horários de reuniões e eventos esportivos recentes, estabelecendo o tom para a sessão.
  - **Conclusão do Segundo Trimestre (Q2)**: Tatiana Nogueira recapitulou que as discussões do encontro anterior focaram no permissionamento da aba de documentos, confirmando que as entregas do Q2 foram endereçadas, incluindo componentes de vistoria, renda e residência, com apenas um ticket de Customer Data Platform (CDP) pendente de validação.
  - **Planejamento para o produto "Top"**: Tatiana Nogueira alinhou com o time que, temporariamente, o produto "Top" será disponibilizado para todos os perfis, exceto para aqueles com débitos veiculares, até que a política de débitos seja definida; Rodrigo Silva De Carvalho destacou a necessidade de garantir que o filtro de elegibilidade funcione corretamente na pré-análise.
  - **Testes integrados e CNPJ alfanumérico**: Leonardo Sciola questionou sobre impactos do CNPJ alfanumérico na modernização da esteira, e Ronaldo Dias e Henrique Luiz Sousa confirmaram que esse tema já está mapeado e os ajustes necessários foram entregues.
  - **Objetivos de contrato para o Terceiro Trimestre (Q3)**: Ronaldo Dias apresentou o objetivo de converter contratos na nova esteira, estabelecendo a meta de 1% (cerca de 55 a 56 contratos) para o mês atual e a meta final de 30% até o encerramento do Q3 em setembro.
  - **Iniciativas de Orquestração para o Q3**: Tatiana Nogueira detalhou iniciativas para alcançar a meta de 30%, incluindo a inclusão de novos perfis, tratamento de refluxo pelo cliente, possibilidade de edição de dados e o tratamento de "Greyzone" (zona cinzenta) no CJ Tools, reforçando a necessidade de validar o planejamento com a liderança.
  - **Modernização da Arquitetura de Contratos**: Guilherme Malinski explicou que o roadmap de contratos inclui a adequação para uma arquitetura agnóstica a produtos, permitindo a assinatura em tela dentro da nova esteira, eliminando a necessidade de e-mail ou mensagem SMS.
  - **Experiência de assinatura para garantidores**: Guilherme Malinski propôs melhorias na transparência para o solicitante quando há um garantidor envolvido na operação, garantindo que o solicitante receba alertas sobre o status da assinatura de terceiros antes de visualizar a tela de sucesso.
  - **Backoffice de contratos**: Guilherme Malinski discutiu o desenho de funcionalidades de backoffice para contratos, como cancelamento e geração de propostas, visando manter o foco no autoserviço, e planeja alinhar esses fluxos com Tatiana Nogueira e o time.
  - **Separação de políticas de Trust**: Guilherme Malinski e Bruna Iosimura abordaram a separação das políticas de biometria e documentoscopia para permitir decisões assistidas e tratar casos de Greyzone de forma mais eficiente; Guilherme Malinski notou que 265 leads no último mês foram afetados por questões de biometria, impactando a originação.
  - **Backoffice para anexos e OCR**: Guilherme Malinski previu para o Q3 a implementação de backoffice para anexo de documentos e o desenvolvimento de um sistema próprio de Reconhecimento Óptico de Caracteres (OCR) para reduzir a dependência de fornecedores externos.
  - **Revisão da segunda entrega da esteira**: Renan Santos detalhou que, desde a implementação na terça-feira, a esteira passou a permitir o fluxo de leads não isentos, incluindo a inclusão de "New Account" (leads que já possuem conta criada), o que aumentou o volume de entrada na esteira.
  - **Análise operacional de leads**: Renan Santos reportou que, dos leads que chegaram à esteira, apenas dois realizaram o upload de documentos de renda, e discutiu dificuldades na experiência do usuário em desktop versus mobile para a vistoria do veículo.
  - **Monitoramento e uso de gravações de tela**: O grupo debateu a utilidade de ferramentas como Hotjar e DataDog para monitorar a jornada do cliente; Rafaela Grochewski e Renan Santos discutiram a dificuldade de encontrar gravações que mostrem o comportamento do usuário diante da tela de vistoria.
  - **Investigação de falhas e Greyzone**: Renan Santos e Ronaldo Dias discutiram a alta taxa de erro em casos de Greyzone, onde leads que seriam aprovados são descartados devido a retornos de erro, sugerindo a necessidade de revisão das regras para evitar perda de originação.
  - **Resolução de problemas de permissionamento**: Andre Da Silva Cardoso explicou que problemas de acesso no portal foram resolvidos com a implementação de um modelo de "guarda-chuva" para permissões, garantindo que o time operacional conseguisse visualizar as propostas.
  - **Estratégia de contato comercial**: Renato Filippelli e Ronaldo Dias discutiram a possibilidade de realizar contato pontual com clientes estagnados na jornada para entender gargalos, mencionando sucessos anteriores em outros produtos com essa abordagem.
  - **Análise de atrito no fluxo de vistoria**: Renan Santos, Rafaela Grochewski e Renato Filippelli analisaram a resistência do usuário em clicar no fluxo de vistoria, notando que, no desktop, a necessidade de transição para o celular cria uma fricção que causa desistência.
  - **Análise técnica de falhas**: Rafaela Grochewski compartilhou dados sobre sessões que falham no carregamento ou redirecionam indevidamente para a autenticação, destacando erros técnicos que precisam ser investigados.
  - **Visibilidade de dados de Greyzone**: Bruna Iosimura apresentou dados sobre os critérios ofensores em Greyzone, identificando que a divergência de Unidade Federativa (UF) entre licenciamento do veículo e residência do cliente (7% dos casos) é um dos principais motivos de derivação, necessitando de coleta de aceite do cliente.
  - **Detalhamento de motivos de rejeição**: Bruna Iosimura explicou que as restrições no veículo, como indisponibilidade de informação, são grandes ofensores no bloco de garantia, e se comprometeu a rodar consultas específicas para a equipe sobre leads que caíram em Greyzone.
  - **Acesso a ferramentas de monitoramento**: Ronaldo Dias e Bruna Iosimura confirmaram que o acesso ao CPF do cliente facilita a verificação imediata de motivos de falha em comparação ao uso de dashboards baseados em dados do dia anterior (D-1).
  - **Diagnóstico de bugs no Portal**: Ronaldo Dias reportou dificuldades técnicas (erro 404) na aba de análises do backoffice, e Renan Santos realizou testes em tempo real para verificar a disponibilidade dos dados da política do Crivo, confirmando que alguns leads não retornam informações de análise, sugerindo a necessidade de correção técnica.
  - **Visualização de Dados e Critérios de Filtragem no Sistema CRIO**: Bruna Iosimura apresenta uma planilha para acompanhamento, e Ronaldo Dias verifica a funcionalidade de download de documentos em formato PDF dentro do sistema CRIO. A discussão aborda a utilização de indicadores visuais de cores, especificamente amarelo e vermelho, para sinalizar critérios de negação de propostas; a equipe observa que o vermelho tende a indicar uma negação, enquanto o amarelo pode exigir uma análise mais aprofundada dependendo das regras aplicadas.
  - **Análise de Greyzone e Critérios de Garantia**: Bruna Iosimura esclarece que situações como divergência em dados telefônicos ou a "Situação do Gravame" podem levar o cliente a ser classificado na "Greyzone". Quando ocorre um volume de dados com situações de gravame não cadastradas, a massa de informações é enviada para Fer realizar o cadastro, permitindo determinar se o caso trata-se de uma verdadeira "Greyzone" ou de uma oportunidade de aprovação. Bruna Iosimura pontua que a Garantia é responsável por mais de 50% dos casos que resultam em "Greyzone" para o cliente. Ronaldo Dias conclui que confiar apenas nos indicadores visuais é insuficiente, sendo necessário dominar a implementação lógica do sistema.
  - **Revisão de Casos e Priorização de Melhorias**: Como o processo está em fase inicial, Bruna Iosimura sugere que a equipe analise os casos individualmente, mantendo a colaboração para sanar dúvidas conforme necessário. Tatiana Nogueira informa que todos os pontos identificados estão sendo documentados em uma planilha para definir quais melhorias devem ser implementadas imediatamente e quais serão postergadas.
  - **Estratégias de Formalização e Processos**: Ronaldo Dias sugere que a etapa de formalização deve receber maior prioridade. Tatiana Nogueira propõe a inclusão de Renan Santos nas discussões para analisar os pontos de melhoria de forma conjunta. Andre Sanches Baliulevicius recorda discussões anteriores sobre os agentes priorizarem o que pode ser realizado antes do pagamento, o que poderia auxiliar na resolução dos débitos de garantia. Tatiana Nogueira encerra a reunião reforçando a necessidade de avaliar as atividades atuais da equipe de formalização para concluir se os processos devem ser mantidos ou se é necessário evoluir para novas soluções.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=s764BRJU5FHeHWwnZLVEDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
