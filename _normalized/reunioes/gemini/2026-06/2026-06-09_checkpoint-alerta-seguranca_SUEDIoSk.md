---
title: Checkpoint | Alerta Segurança
date: 2026-06-09
datetime_madrid: "2026-06-10 00:47"
datetime_brt: "2026-06-09 19:47"
source: gemini-meet-notes
drive_id: 16LEWrAcThtjgAXcnUxpun2faU9Isp0TGxehSUEDIoSk
drive_url: "https://docs.google.com/document/d/16LEWrAcThtjgAXcnUxpun2faU9Isp0TGxehSUEDIoSk/edit?usp=drivesdk&ouid=108913238464406425154"
owner: camila.biancho@creditas.com
language: null
guests: [Aurelio Saraiva, Camila Maria Goncalves Biancho, Erica De Goes Stols, Fabricia Doria, Renato Zannon, Ricardo Forcano Garcia, Romulo Mendes, Sergio Furio]
absent: []
speakers: []
has_summary: true
has_transcript: true
transcript_words: 18
transcript_duration: null
raw: _raw/reunioes/2026-06-09_checkpoint-alerta-seguranca/gemini-SUEDIoSk.md
raw_id: reu-2026-06-09-checkpoint-alerta-seguranca
---

# Checkpoint | Alerta Segurança

## Resumo

A reunião tratou da resposta ao incidente cibernético via alinhamento técnico, notificação oficial e comunicação externa.

**Cronologia do incidente cibernético**
A equipe revisou a intrusão ocorrida entre 30 de maio e 3 de junho com acesso a 1.000.000 de registros. A descoberta ocorreu via monitoramento na internet profunda.

**Submissão à autoridade competente**
Foi decidido classificar o formulário da Autoridade Nacional de Proteção de Dados como completo, baseando-se em 640.000 usuários afetados. A terminologia foi ajustada para refletir acesso indevido.

**Estratégia de comunicação externa**
O texto para usuários e parceiros foi alinhado para garantir clareza e mitigar riscos. O seguro cibernético foi acionado para cobrir os custos de investigação.

## Detalhes

- **Saudações e logística**: Camila Maria Goncalves Biancho se deslocou para a sala dos VPs para organizar a conexão, enquanto Ana Rita Bibá mencionou estar se deslocando para um lançamento de livro.
  - **Interação social**: Tiago Neves Furtado - Opice Blum, Vivianne Prota | Opice Blum, Ana Rita Bibá e Vinicius Azevedo conversaram sobre um bolão interno do escritório e a probabilidade de resultados em competições.
  - **Ajustes técnicos**: Houve uma verificação de áudio e vídeo para garantir que todos os participantes da reunião conseguissem interagir adequadamente.
  - **Status da resposta à NPD**: Camila Maria Goncalves Biancho e Tiago Neves Furtado - Opice Blum alinharam o status da resposta à Autoridade Nacional de Proteção de Dados (NPD), confirmando que os dados já foram validados e que a comunicação será marcada como completa, pressupondo que os titulares de dados também já tenham sido comunicados.
  - **Preenchimento do formulário da NPD**: Foi discutida a escolha da opção "completa" no formulário em vez de "preliminar", justificando que, como o risco e os dados já são conhecidos, não há necessidade de um comunicado inicial provisório.
  - **Detalhamento do incidente e alteração de contratos**: A equipe discutiu o impacto do incidente, incluindo o acesso não autorizado a dados pessoais, como CPF, e a alteração não autorizada de 12 contratos específicos, o que foi interpretado como um teste pelo agente externo.
  - **Descoberta do incidente**: Tiago Neves Furtado - Opice Blum explicou que a descoberta ocorreu em 6 de junho via monitoramento da Axur na dark web, identificando o grupo "Basen" e uma amostra de 10.000 registros, embora o acesso total tenha atingido a casa de 1 milhão de registros.
  - **Cronologia e conformidade**: A equipe revisou as datas, estabelecendo que a intrusão ocorreu entre 30 de maio e 3 de junho e que a comunicação à NPD está sendo realizada dentro do prazo de três dias úteis a partir da descoberta.
  - **Comunicação aos titulares**: Camila Maria Goncalves Biancho e Tiago Neves Furtado - Opice Blum debateram a logística de notificar os titulares, incluindo a criação de um canal de e-mail dedicado para gerenciar as respostas, com uma estimativa de cerca de 14.000 interações dos titulares.
  - **Gestão de expectativas e canais de atendimento**: Foi enfatizada a necessidade de preparar a equipe de atendimento (CX) para lidar com o volume de respostas, incluindo e-mails, mensagens de WhatsApp e ligações para a ouvidoria, visando mitigar riscos reputacionais e garantir respostas rápidas.
  - **Exercício de direitos dos titulares**: Tiago Neves Furtado - Opice Blum alertou sobre a importância de responder aos titulares, pois estes podem exercer direitos legais previstos, como solicitações de eliminação de dados, e concordou-se em elaborar um FAQ para apoiar o time nas respostas.
  - **Descrição técnica da vulnerabilidade**: Foi revisada a redação sobre a vulnerabilidade no domínio api.creditas.io, detalhando a exploração de falhas de autorização em APIs, e discutiu-se a diferença terminológica entre "acesso" e "exfiltração" de dados.
  - **Terminologia de exfiltração de dados**: Camila Maria Goncalves Biancho e Tiago Neves Furtado - Opice Blum decidiram ajustar o texto do formulário para refletir "acesso indevido" em vez de "exfiltração", visto que, embora haja evidências de acesso a 1 milhão de registros, a exfiltração (download) não pode ser tecnicamente confirmada.
  - **Relatórios forenses**: Ficou estabelecido que o relatório forense detalhado não deve ser público ou compartilhado com terceiros para proteger vulnerabilidades, focando apenas em atender aos requisitos contratuais e da NPD.
  - **Medidas corretivas e exposição de vulnerabilidades**: Discutiu-se a necessidade de reportar as correções feitas nas três aplicações afetadas, mantendo o foco nas ações tomadas e evitando listar todas as 16 aplicações revisadas para não expor outras possíveis vulnerabilidades de segurança.
  - **Impacto nos dados**: Revisou-se a categoria de dados impactados (identificação, financeiros, contratuais) e discutiu-se a ausência de um Relatório de Impacto à Proteção de Dados (DPIA) atual, com a decisão de não mencionar essa lacuna explicitamente no formulário a menos que seja questionado.
  - **Quantificação de usuários afetados**: A equipe alinhou os números: 18,7 milhões de usuários totais na base, com 640.000 titulares afetados na atividade de crédito impactada, confirmando que esses dados precisam estar consistentes no formulário.
  - **Categorização dos titulares**: Camila Maria Goncalves Biancho sugeriu utilizar "usuários" em vez de "clientes" para abranger todos os tipos de indivíduos afetados, incluindo ex-clientes e pessoas da base de consignado legado, e a equipe decidiu como classificar esses grupos na resposta.
  - **Definição do Volume de Usuários**: Camila Maria Goncalves Biancho e Vinicius Azevedo discutiram a estimativa de usuários afetados pelo incidente. Há um grupo confirmado de 640.000 usuários e um grupo adicional de 800.000 cuja status de exposição ainda é incerto devido à complexidade da base de dados legado. A decisão consensual foi proceder com a notificação oficial baseada nos 640.000 usuários, mantendo a possibilidade de atualização caso a situação do grupo adicional seja esclarecida futuramente.
  - **Escopo dos Dados Envolvidos**: Tiago Neves Furtado - Opice Blum e Camila Maria Goncalves Biancho revisaram o conteúdo do relatório, que inclui informações como identificação do funcionário, CPF, status do vínculo, salário e e-mail. Foi esclarecido que os dados pertencem a clientes que efetivaram a contratação de crédito consignado, o que descarta, a princípio, o acesso a registros de clientes que não finalizaram a operação de crédito.
  - **Categorização de Danos**: Os participantes definiram as categorias de riscos associadas ao incidente, incluindo danos morais, engenharia social, fraude, danos reputacionais e danos materiais. Houve um debate sobre a classificação de "danos materiais", e o grupo concluiu que, como tentativas de engenharia social podem levar o cliente a efetuar pagamentos indevidos (como boletos falsos), a inclusão desta categoria é apropriada.
  - **Nível de Severidade e Medidas de Mitigação**: Tiago Neves Furtado - Opice Blum explicou que, embora não haja evidência de danos concretos, a estratégia adotada é informativa e cautelosa. Camila Maria Goncalves Biancho e os demais participantes propuseram reforçar as medidas de precaução, como a implementação de avisos no site e reforço na comunicação sobre cuidados com pagamentos e boletos via canais como WhatsApp, visando proteger os usuários de potenciais fraudes.
  - **Medidas Técnicas e de Segurança**: Foi reconhecido que não havia dados criptografados ou anonimizados na operação afetada. Camila Maria Goncalves Biancho sugeriu a revisão e atualização de políticas de segurança da informação e gestão de riscos, especialmente no que tange a APIs e processos de cobrança, para garantir uma postura reativa e preventiva da empresa.
  - **Comunicação com a Autoridade Nacional de Proteção de Dados (NPD)**: O grupo alinhou o procedimento de notificação para a Autoridade Nacional de Proteção de Dados (NPD). Tiago Neves Furtado - Opice Blum esclareceu que o processo ocorre via sistema informatizado da própria autoridade, dispensando contatos telefônicos, e que a empresa está seguindo as exigências da Resolução 15 da NPD.
  - **Draft da Comunicação aos Usuários**: Os participantes revisaram o texto da comunicação destinada aos usuários. Decidiu-se padronizar o termo "usuários" para manter consistência com o formulário da NPD e simplificar a descrição dos dados envolvidos, tornando a comunicação mais compreensível para o público final, sem perder a precisão exigida legalmente.
  - **Abordagem sobre Riscos na Comunicação**: Houve discussão sobre como apresentar os riscos aos usuários sem gerar pânico excessivo. Camila Maria Goncalves Biancho defendeu um tom instrutivo, enquanto Tiago Neves Furtado - Opice Blum ponderou sobre a necessidade de cumprir os requisitos legais de notificação de impactos. O consenso foi adotar um texto que combine clareza sobre os riscos (como phishing e fraudes) com orientações práticas de segurança para o cliente.
  - **Esclarecimento sobre Dados Sensíveis**: Foi acordado que a comunicação incluirá uma observação clara de que não houve comprometimento de dados sensíveis, visando transmitir tranquilidade aos titulares dos dados.
  - **Comunicação com Parceiros**: O grupo revisou o modelo de notificação para parceiros. Camila Maria Goncalves Biancho sugeriu substituir termos técnicos muito específicos por uma linguagem mais clara, como "investigação técnica" em vez de termos forenses. Decidiram avaliar a remoção do checklist detalhado de contratos, optando por um modelo de comunicação mais direto que foque nas ações de mitigação adotadas.
  - **Seguro Cibernético e Encerramento**: Os participantes confirmaram o acionamento do seguro cibernético através da corretora Saniu para cobertura de custos de assessoria e investigação. Ficou estabelecido que a empresa assume a responsabilidade pelo incidente e que as comunicações seguirão os prazos estipulados em conjunto com a notificação à autoridade.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=lMU47TIVWKJHsBCnStqBDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**
*

## Transcrição

*

 jun. 9, 2026

## Checkpoint | Alerta Segurança - Transcrição

### A transcrição foi encerrada após 00:00:08
