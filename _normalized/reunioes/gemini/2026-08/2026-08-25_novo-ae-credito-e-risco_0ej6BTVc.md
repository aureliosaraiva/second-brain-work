---
title: Novo AE - crédito e risco
date: 2026-08-25
datetime_madrid: "2026-08-25 21:03"
datetime_brt: "2026-08-25 16:03"
source: gemini-meet-notes
drive_id: 1MylPpUjMM-zlIXcPAukvtvUk7fQrCj4LQDi0ej6BTVc
drive_url: "https://docs.google.com/document/d/1MylPpUjMM-zlIXcPAukvtvUk7fQrCj4LQDi0ej6BTVc/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Caio Quini, Carolina Panissa, Dalton Concencio, Eduardo Costa, Eduardo Mallet, Eduardo Maçan, Erika Miwa Takahama, Felipe Lopes Cuore, Flávio Costa Schechter, Gabriela Marques, Guilherme Malinski, Guilherme Mello Santos, Gustavo De Paschoa Nolasco De Castro, Julia Santos, Leonardo Sciola, Leticia De Alencar, Lilian Celeguim, Lucas Satiro, Luccas Speranzini, Marcelo Rodrigues (Marcelinho), Natasha Barros, Raquel Freitas, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Silvio Luiz Gualberto Junior, Tatiana Nogueira, Vilka Beckler]
absent: [Bruna Iosimura, Fernando Guimaraes De Andrade Ferreira Dos Santos, Francisco Tega (Tega), Gustavo Bertolino, Luiz Miguel Marques, Marcelo Lucio Onofre Nogueira, Miriam Komatsu, Renato Filippelli, Vinicius Rodrigues, Vitor Ribeiro]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-25_novo-ae-credito-e-risco/gemini-0ej6BTVc.md
raw_id: reu-2026-08-25-novo-ae-credito-e-risco
---

# Novo AE - crédito e risco

## Resumo

Reunião de alinhamento sobre débitos veiculares, simplificação de regras operacionais e gestão de pendências de crédito.

**Simplificação de Débitos Veiculares**
Foi decidido simplificar as regras de débitos tratando multas como pagáveis. O sistema centralizará a lógica de regras para eliminar duplicidade de código.

**Operações e Acessos**
A visualização de débitos foi liberada no portal. O acesso à análise de crédito foi confirmado como existente, pendente apenas verificação de permissões da equipe.

**Gestão de Pendências**
Discussões focaram em padronizar feedbacks e limitar tentativas de envio documental. Implementar tags para diferenciação de documentos foi considerada uma solução viável.

## Detalhes

- **Pauta da Reunião e Organização**: Tatiana Nogueira iniciou a reunião listando os temas principais: débitos veiculares, consumo de informações de motores, fluxo do garantidor e pendências de crédito. Foi decidido que o alinhamento sobre o time de motores será realizado em uma reunião separada, pois os representantes do time estão participando de um evento externo.
  - **Políticas do Garantidor**: Felipe Lopes Cuore esclareceu que o garantidor possui uma política separada, mas que as regras de interação para o cliente são similares às de outros fluxos. Foi acordado que o tema será endereçado em uma agenda dedicada, envolvendo o time de motores e o Dalton Concencio (DA), com Natasha Barros cuidando da parte de políticas.
  - **Simplificação das Regras de Débitos Veiculares**: Eduardo Costa propôs simplificar as regras de débitos, tratando todas as multas retornadas pelas APIs como pagáveis, independentemente de possuírem data de vencimento, para facilitar a implementação sistêmica. Licenciamento e IPVA de anos anteriores serão considerados pagáveis automaticamente, enquanto cenários incertos, como dívida ativa ou falta de dados de vencimento em débitos do ano vigente, serão direcionados para o estado de "Grayzone".
  - **Contingência de Dados e Acurácia**: Felipe Lopes Cuore explicou que, caso a API principal (Zapi) esteja indisponível, o sistema consulta a Infocar, mantendo uma assertividade superior a 95%. Se ambas as fontes não retornarem dados, o sistema aprova o caso; se houver retorno apenas da Infocar, o sistema gera "Grayzone" para análise manual.
  - **Transição de Arquitetura de Regras**: Tatiana Nogueira e Eduardo Costa discutiram o estado transitório da arquitetura, onde as regras de débitos operam tanto no código quanto na política. Eduardo Costa confirmou que a equipe está em processo de replicar as regras no sistema de políticas para centralizar a lógica, visando eliminar a necessidade de manter regras duplicadas em dois locais.
  - **Visibilidade de Débitos no Portal de Operações**: Renan Santos e Tatiana Nogueira confirmaram que a visualização de débitos já está disponível para o time de formalização. O acesso para o time de Business Service Provider (BSP) foi solicitado e está em fase de permissionamento, permitindo que visualizem os débitos via Portal de Operações, substituindo o Módulo de Operações (MDO).
  - **Cronograma de Implementação**: Tatiana Nogueira projetou que os ajustes nas regras de débitos entrarão em vigor nesta semana, abrangendo casos com restrições múltiplas. O desenvolvimento para permitir a consulta manual de outros débitos e casos de estados específicos como Rio Grande do Norte e Mato Grosso do Sul está priorizado, mas sem data de entrega definida.
  - **Acesso à Análise de Crédito (CRI)**: Lilian Celeguim relatou dificuldades em acessar o PDF da análise de crédito (CRI) diretamente no lead. Ronaldo Dias e Renan Santos esclareceram que o acesso já existe na aba de análises do portal, sendo necessário apenas verificar as permissões de acesso da equipe.
  - **Revisão dos Motivos de Pendência (Refluxo)**: Julia Santos e Renan Santos discutiram a necessidade de atualizar e detalhar os motivos de pendência (refluxo) para que o cliente compreenda melhor a necessidade documental. Renan Santos destacou que a priorização depende da definição de textos padronizados para feedback ao cliente, algo que está sendo trabalhado com Érica e Raul.
  - **Tratamento de Erros Recorrentes do Cliente**: Tatiana Nogueira e Julia Santos discutiram casos de clientes que enviam documentos incorretos repetidamente. Foi sugerido estabelecer um limite de tentativas (entre três a cinco) antes de descartar o lead ou transbordar para um consultor, visando melhorar a conversão.
  - **Transbordo para Atendimento Comercial**: Renan Santos, Ronaldo Dias e Tatiana Nogueira avaliaram criar uma tarefa para o time comercial atuar em casos de refluxo persistente. Renan Santos ponderou que, embora o transbordo seja uma opção, a criação de uma nova lista de refluxo específica para o comercial seria necessária no curto prazo.
  - **Acesso a Notas Internas**: Julia Santos e Lilian Celeguim apontaram a falta de acesso a notas internas para registrar informações sensíveis de risco ou fraude. Renan Santos confirmou que não existe tela ou funcionalidade para notas internas no backlog atual e que, por ora, a equipe deve utilizar o campo de notas existente, sabendo que este não oferece o mesmo nível de restrição de visibilidade.
  - **Identificação de Documentos (Tags)**: O grupo discutiu a mistura de documentos do cliente com consultas internas dos analistas. Renan Santos sugeriu o uso de "tags" para diferenciar documentos enviados pelo cliente de consultas feitas pelos analistas, permitindo identificar a área ou origem do documento. A implementação de uma coluna adicional com essas informações foi considerada uma solução viável, dependendo da priorização da engenharia.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=F9EDlhuQzhIethxlPVbYDxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
