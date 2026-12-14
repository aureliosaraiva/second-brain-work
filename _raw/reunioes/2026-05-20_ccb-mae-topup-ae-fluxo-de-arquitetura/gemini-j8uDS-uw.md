# ð Observações  

 mai. 20, 2026

## CCB Mãe+TopUp AE - Fluxo de Arquitetura

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Mateus Coradini Santos](mailto:mateus.coradini@creditas.com) [Anderson Goncalves Alves](mailto:anderson.goncalves1@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [André Nery](mailto:andre.nery@creditas.com) [Igor F A Rodrigues](mailto:igor.rodrigues@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com) [Mateus Malvar](mailto:mateus.malvar@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Danilo Lima](mailto:danilo.lima@creditas.com) [Sabrina Chaves Silva](mailto:sabrina.chaves@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Filipe Zonatto Gusson](mailto:filipe.gusson@creditas.com) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com) [~~Sone \[Fabio Sonehara\]~~](mailto:fabio.sonehara@creditas.com)

Anexos [CCB Mãe+TopUp AE - Fluxo de Arquitetura](https://calendar.google.com/calendar/event?eid=MXFoaGM2bDY4a2I5YnZvbzE2dW5rMzc0Y24gYW5kZXJzb24uZ29uY2FsdmVzMUBjcmVkaXRhcy5jb20) [Anotações do Gemini](https://docs.google.com/document/d/1UFHB2K1MoNC-sx4ASE5psacjmj2qKpC6S0ANcDwesqA/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?usp=drive_web&tab=t.j72kke8k62h0) 

  
  

### Resumo

A estratégia de Auto Equity foca na implementação do fluxo de CCB-mãe para novas originações e Top-ups.  
  
**Estratégia de Auto Equity**  
A prioridade é adaptar a esteira de Auto Equity para suportar novos perfis e a estrutura de CCB-mãe e CCB-filha. O foco será exclusivo em novas originações e fluxos de Top-up.  
  
**Desafios Técnicos e Processuais**  
O processamento de IQ externo será mantido via fluxo manual por questões de viabilidade técnica. A equipe priorizará o desenvolvimento faseado para garantir integração com a plataforma Contracts.  
  
**Planejamento e Escopo**  
A equipe decidiu manter o processo manual de IQ como medida de curto prazo para viabilizar as entregas de junho. Novas reuniões alinharão o esforço técnico e a capacidade operacional.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[A equipe\] Listar ajustes: Listar as alteracoes tecnicas necessarias nos sistemas de Contracts e Banking para suportar a nova estrutura de Cedula de Credito Bancario.
  - \[A equipe\] Dimensionar esforco: Dimensionar o esforco de desenvolvimento por time para as adaptacoes nos fluxos de Auto Equity e integracao com Banking.
  - \[Guilherme Malinski\] Mapear migracao: Definir a estrategia e os criterios de elegibilidade para a futura migracao de contratos legados para a nova arquitetura.
  - \[O grupo\] Planejar esteira: Realizar sessão de planejamento para definir a estrutura e o esforço necessário da esteira atual de auto.
  - \[O grupo\] Mapear User Cases: Identificar as lacunas de informações nos casos de uso para viabilizar a comunicação entre a unidade de negócio e a plataforma de contratos.
  - \[André Nery\] Transpor templates: Migrar os modelos de aditivos e reestruturações para o ecossistema de contratos do BSP.
  - \[Anderson Goncalves Alves\] Garantir processo IK: Assegurar que o procedimento manual de registro de débitos externo continue funcional na nova arquitetura.
  - \[Renan Santos\] Enviar nomes equipe: Enviar para Anderson os nomes dos integrantes do time com conhecimento em Core.
  - \[Anderson Goncalves Alves\] Agendar reuniao esforco: Agendar reuniao com os desenvolvedores relevantes para avaliar o esforco da demanda de Auto Equity.
  - \[Anderson Goncalves Alves, Eduardo Costa\] Realizar kickoff projeto: Realizar uma reuniao de inicio das atividades assim que o plano estiver definido.
  - \[Anderson Goncalves Alves\] Criar interface mock: Criar uma interface mockada para permitir o desenvolvimento paralelo enquanto a alteracao da LAP e finalizada.

  
  

### Detalhes

  - **Introdução e Compartilhamento de Materiais**: Os participantes iniciaram a reunião com ajustes técnicos sobre o acesso a documentos, incluindo o uso do Miro e planilhas, além da confirmação de que a produção da tecnologia de biometria "Unico" foi ativada ([00:05:21](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.8b2z3zo5rmcg)).
  - **Objetivo da Reunião**: Anderson Goncalves Alves definiu que o objetivo central da reunião é discutir a estratégia de mudanças na esteira de "Auto Equity", focando no fluxo de CCB-mãe e CCB-filha, além da estruturação de cartões de crédito para perfis além do "ouro" ([00:09:44](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.tqtala1evt90)).
  - **Estratégia para Expansão de Cartão de Crédito**: Anderson Goncalves Alves esclareceu que a prioridade para o "First Loan" é realizar as alterações na esteira atual de "Auto Equity" para suportar os novos perfis e a estrutura de CCB-mãe e CCB-filha, utilizando o contexto do "Contracts" para reaproveitamento futuro na nova esteira ([00:10:56](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.udj8c5d9urqz)) ([00:15:30](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.7jw0vplla5sw)).
  - **Divisão de Responsabilidades**: Foi definido que alterações em "Contracts" serão conduzidas pelo time de Contracts, enquanto o time de estruturação e reestruturação cuidará da parte de "Top-up" na nova esteira, com o time de cartões apoiando nas modificações necessárias na esteira de "Auto Equity" ([00:14:19](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.3nnnthch7bco)).
  - **Integração com a Plataforma Contracts**: Marcelo Lucio Onofre Nogueira, Eduardo Costa e Anderson Goncalves Alves discutiram a necessidade de fazer com que a esteira de "Auto Equity" processe os demais perfis através do "BSP Contracts" para gerar o legado corretamente, evitando a replicação de regras de negócio no monolito atual ([00:16:37](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.kxp33d3q57ck)).
  - **Desafios do Banquinho e IQ Externo**: Natan Rodrigues De Oliveira e Eduardo Costa identificaram uma dependência técnica relacionada ao recebimento do "Document ID" de boletos de IQ (Interveniente Quitante) externo, algo que o "Banquinho" não está preparado para processar atualmente, ao contrário do IQ interno ([00:18:58](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.qy7w994p7ry8)).
  - **Processo Manual de IQ Externo**: Guilherme Malinski e Filipe Zonatto Gusson detalharam que o fluxo atual de IQ externo é conduzido de forma manual, onde a operação obtém o código de barras do boleto, insere na plataforma e realiza o pagamento via "Banking Payments", sem integração automática com o "BSP Contracts" ([00:21:34](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.ggen85xjhmwu)).
  - **Abordagem de Curto Prazo para o IQ**: Eduardo Costa sugeriu, e o grupo concordou, em manter o processo manual existente para o IQ externo como uma medida de curto prazo para viabilizar a entrega, dado o prazo curto e a complexidade, deixando a automação completa para o backlog futuro ([00:23:22](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.uq4acmjuzngy)).
  - **Adaptações no Banquinho**: Natan Rodrigues De Oliveira e Filipe Zonatto Gusson discutiram se seriam necessárias mudanças no Banquinho para aditivos e reestruturações, concluindo que, com exceção do caso do "Document ID", o Banquinho já possui a estrutura para lidar com aditivos e a relação de CCB-mãe e filhas ([00:31:56](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.bz57gliysjr0)).
  - **Escopo de Reestruturação e Legado**: Guilherme Malinski determinou que contratos legados, que não estão na estrutura de CCB-mãe, ficarão fora do escopo imediato deste projeto, focando apenas em novas originações ("First Loan") e novos fluxos de "Top-up" ([00:34:15](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.j2vwww6449pf)).
  - **Funcionamento dos Desembolsos**: Filipe Zonatto Gusson explicou que o processo de desembolso, onde a Creditas quita contratos anteriores, já está implementado no Banquinho e funcionará sem necessidade de novas alterações, pois o sistema calcula o valor líquido subtraindo os débitos ([00:36:07](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.6558zgdj9xvk)).
  - **Identificação de Elegibilidade**: André Nery mencionou que o "Core" já possui um campo que consulta no "BSP Contracts" se o cliente possui uma CCB-mãe original, facilitando a identificação se o cliente é elegível para a nova esteira de "Top-up" ([00:38:54](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.360x2h83xl6d)).
  - **Armazenamento e Metadados**: Guilherme Malinski e Eduardo Costa discutiram a necessidade de uma estratégia para diferenciar tipos de contrato (como "Top-up" ou "Aditivo") via tags ou metadados no "Documents", uma vez que a plataforma de documentos apenas armazena o arquivo e o ID ([00:40:00](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.ht2vbzfshmiq)).
  - **Independência entre Cartão de Crédito e CCB-mãe**: André Nery e Filipe Zonatto Gusson esclareceram que, embora o lançamento da CCB-mãe e do cartão de crédito estejam ocorrendo simultaneamente por necessidade, as estruturas são independentes e o Banquinho não gerencia cartões de crédito diretamente ([00:43:50](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.z9acl8p58xlz)).
  - **Cronograma e Entregas**: Anderson Goncalves Alves e Eduardo Costa alinharam que o objetivo é ter a esteira atual adaptada para os perfis e a estrutura de CCB-mãe até o final do segundo trimestre (junho), garantindo que tanto a nova quanto a antiga esteira estejam operacionais ([00:47:08](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.inbgd71wme1x)).
  - **Caminhos Críticos**: Eduardo Costa e Anderson Goncalves Alves identificaram a mudança de data de vencimento como um ponto de atenção no caminho crítico, que precisará de avaliação de esforço, assim como o fluxo de "Top-up" ([00:49:08](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.5vr2o0cub656)).
  - **Faseamento do Desenvolvimento**: André Nery e Anderson Goncalves Alves concordaram que o desenvolvimento deve ser faseado em conjunto com o "BSP Contracts" para permitir que a gestão de débitos e outras informações transitem corretamente através da "Low Application" ([00:50:05](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.8ktl165vc1c0)).
  - **Gestão de Templates**: Natan Rodrigues De Oliveira e André Nery propuseram que a responsabilidade pela criação e envio dos templates de contrato (CCB-mãe, cartão, etc.) para o "Contracts" seja da unidade de negócios (BU), seguindo os novos endpoints da API versão 3.0 ([00:52:42](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.8in2srtjgwgg)).
  - **Tratamento de Débitos (IQ)**: Marcelo Lucio Onofre Nogueira e Anderson Goncalves Alves discutiram o risco de salvar dados de débitos de forma estática na "Low Application", visto que esses valores são dinâmicos; foi reforçado que o processo atual depende de coleta manual para garantir que o valor quitado esteja atualizado ([00:54:59](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.xrff0jw4lrlg)).
  - **Discussão sobre a quitação de débitos e multas**: Eduardo Costa questionou se a obrigatoriedade de quitar débitos e multas para a liberação de novos créditos é uma regra imutável ou se seria negociável como estratégia de negócio, dado o volume de demandas. Anderson Goncalves Alves explicou que, atualmente, a quitação é necessária para garantir a mitigação de riscos e a formalização da operação, mas Eduardo Costa sugeriu que, dependendo da multa, poderiam existir fluxos alternativos ([00:58:34](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.yde5fkrxnxz)).
  - **Gestão de débitos na Nova Esteira**: Eduardo Costa manifestou preocupação com o tratamento de débitos na nova esteira (Nova Esteira para Top), pois os processos ainda não estão definidos. Foi discutida a necessidade de dialogar com a equipe de negócios para tratar clientes com "perfil ouro" com isenções e simplificações, além de confirmar se o desembolso está obrigatoriamente condicionado à liquidação do débito ([00:59:39](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.n1qabj301nbf)).
  - **Diferenciação entre reestruturação e aditivos**: O grupo esclareceu as distinções entre processos de reestruturação (negociação avançada) e aditivos ([00:59:39](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.n1qabj301nbf)). Eduardo Costa e Anderson Goncalves Alves confirmaram que na reestruturação o contrato antigo é encerrado e um novo é gerado, enquanto no aditivo, o processo permite o desembolso sem a necessidade de esperar a liquidação do boleto, criando um cenário diferente de risco ([01:00:50](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.w0oxfzptfg5p)).
  - **Escopo e esforço na esteira atual de Auto Equity**: Anderson Goncalves Alves apontou que o maior esforço para o time de "Contracts" reside nos ajustes da "esteira atual" de "Auto Equity" para garantir a aderência aos casos de uso definidos pelo produto ([01:01:51](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.pq0bvbt5x059)). Marcelo Lucio Onofre Nogueira observou que o tratamento de débitos varia conforme o caso, sendo menos crítico no cenário de aditivo, onde um novo contrato é criado ([01:04:07](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.wlkdvlu6gq3h)).
  - **Cronograma e novos cenários de escopo**: Eduardo Costa reforçou que o objetivo é concluir as entregas até o final de junho. O escopo de trabalho foi ampliado para incluir cenários de garantidor (guarantor) e regras simplificadas de multas e débitos que não estavam previstos inicialmente. Adicionalmente, foi mencionado o desafio do "F divergente", onde o endereço de licenciamento do carro difere do endereço do cliente, exigindo um contorno na esteira atual ([01:05:06](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.124tcz6uzo78)).
  - **Tratamento de garantidores na nova esteira**: Renan Santos levantou a preocupação de que a nova esteira para "Top" deve estar preparada para lidar com contratos que possuam garantidores, caso a solicitação venha da esteira antiga ([01:06:12](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.z6bi6moi7kpr)). André Nery e Renan Santos notaram que a experiência atual não permite a edição de dados de garantidores, focando apenas nos dados do solicitante, o que pode ser um impedimento se houver necessidade de alteração ([01:08:04](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.o7fe4012gbt5)).
  - **Complexidade da esteira de "Top"**: Eduardo Costa destacou que a nova esteira de "Top" exigirá um esforço maior em comparação à esteira "Fortilo", pois precisará contemplar cenários adicionais como edição de dados e presença de garantidores ([01:08:52](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.176gquhcr8o8)).
  - **Restrições de estrutura de contrato ("CCB Mãe")**: Marcelo Lucio Onofre Nogueira alertou que, se um cliente estiver na estrutura de "CCB Mãe", ele não pode ser direcionado para fluxos de top-up que não suportem essa estrutura ([01:10:02](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.dzbdsc262k35)). Anderson Goncalves Alves esclareceu que, conforme definido por Gabi (produto), clientes em versões antigas de CCBs mantêm a estrutura atual, enquanto aqueles já na "CCB Mãe" permanecem nela, o que limita o escopo a ser desenvolvido ([01:11:10](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.tqb6cw76kp4x)).
  - **Planejamento de esforço e capacidade**: O grupo discutiu a falta de uma medição de esforço consolidada para as alterações necessárias. André Nery mencionou um documento de trabalho faseado que já existe, mas sem métricas de esforço definidas ([01:11:59](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.qwh2gj64fvwr)). Anderson Goncalves Alves propôs agendar uma reunião específica com as pessoas que possuem contexto técnico em "Auto Equity" (como Vinícius e Gustavo) para alinhar o planejamento e a capacidade necessária, buscando uma abordagem mais objetiva ([01:13:04](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.m11b2tn2qiss)) ([01:23:51](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.wnz1wzoyckse)).
  - **Integração com "Low Application" e "BSP Conflex"**: André Nery pontuou que o desenvolvimento depende de um acordo sobre o contrato e a API com a "BSP Conflex" para garantir que esta aceite os novos campos de dados ([01:15:28](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.m3wy9g65b1az)). Renan Santos esclareceu que, embora seu time de "Orquestração" seja responsável pela organização dos componentes, não havia previsões no backlog para alterações de "CCB Mãe", mas que a viabilidade de inclusão é discutível ([01:18:05](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.s10zpc3sv7ql)) ([01:20:45](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.kt65hq5cbu53)).
  - **Definição de tarefas de desenvolvimento**: Natan Rodrigues De Oliveira explicou a necessidade de implementar o "Operation Type" (identificar se é "First low", "topup" ou "aditivo") na "Low Application" (LAP) ([01:21:59](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.x4seoj2j5tdz)). Anderson Goncalves Alves sintetizou que as tarefas principais são preparar a LAP para receber as informações e popular os dados para os contratos ([01:22:50](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.lcqovp8h7vp4)). Para evitar bloqueios enquanto a API definitiva não está pronta, o grupo discutiu a possibilidade de desenvolver interfaces "mockadas" em paralelo ([01:25:44](https://docs.google.com/document/d/1OKBnHILtQfageptK2gdn7qdzfGo7yWo2vtLj8uDS-uw/edit?ouid=108913238464406425154#heading=h.x8dorag9z15n)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=T7N2YNsTBJHa-eiG72pRDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 20 de mai. de 2026

## CCB Mãe+TopUp AE - Fluxo de Arquitetura - Transcrição

### 00:00:00

   
**Filipe Zonatto Gusson:** E aí, pessoal?  
**Natan Rodrigues De Oliveira:** Á, boa tarde,  
**Amanda Martins Castanheira:** Ne.  
**Marcelo Lucio Onofre Nogueira:** О.  
**Filipe Zonatto Gusson:** Ô, porque a minha flor, meu minha minha flor tá de um lado e toda tá do outro na tampa  
**Natan Rodrigues De Oliveira:** Pode crer. Não  
**Filipe Zonatto Gusson:** isso.  
**Natan Rodrigues De Oliveira:** sei.  
**Marcelo Lucio Onofre Nogueira:** M.  
**Filipe Zonatto Gusson:** ão tudo  
**Natan Rodrigues De Oliveira:** E  
**Filipe Zonatto Gusson:** espelhada. E aí, Renato? Tudo bem?  
**Renata Dias Batista:** Tudo bem? Saudade de você. Como é que você  
**Filipe Zonatto Gusson:** Bem,  
**Renata Dias Batista:** tá?  
**Filipe Zonatto Gusson:** tô bem. Tecnicamente os problemas, eu tô bem, né?  
**Renata Dias Batista:** Não tá ruim. Tá bom.  
**Natan Rodrigues De Oliveira:** Vocês  
**Filipe Zonatto Gusson:** Ô, Noal com o Natã, cara, a gente não precisa fazer nada aqui do nosso lado de NR, pessoal de Confex lá vai fazer tudo aí, toda a esteira de top.  
**Marcelo Lucio Onofre Nogueira:** Que maravilha.  
   
 

### 00:01:19

   
**Marcelo Lucio Onofre Nogueira:** Ó, ó, soltando fogos aqui, ó.  
**Natan Rodrigues De Oliveira:** estão muito enganados. A gente só vai pegar a informação da LAP e passar pro banquinho. V.  
**Marcelo Lucio Onofre Nogueira:** Lá que não tem nada, ela tá vazia.  
**Natan Rodrigues De Oliveira:** Você não foi pro pro presencial dessa vez? Ô, ô, Felipe não foi convocado.  
**Filipe Zonatto Gusson:** Não, não, NR não, não foi cobrado. Вот.  
**André Nery:** Oi, boa tarde.  
**Marcelo Lucio Onofre Nogueira:** Boa.  
**Renata Dias Batista:** Boa tarde,  
**Filipe Zonatto Gusson:** Tá.  
**Marcelo Lucio Onofre Nogueira:** No.  
**Filipe Zonatto Gusson:** Ô Nof, tu mora em São Paulo?  
**Marcelo Lucio Onofre Nogueira:** Não, não nada. Pessoa longe.  
**Filipe Zonatto Gusson:** É uma pessoa.  
**Marcelo Lucio Onofre Nogueira:** Quando eu vou para ele, volta do aí não, São Paulo, né?  
**Filipe Zonatto Gusson:** Ne.  
**Marcelo Lucio Onofre Nogueira:** Tá  
**Natan Rodrigues De Oliveira:** Ô, gente, vocês sabem, vocês têm notícia do pessoal do  
**André Nery:** Eu vou mandar mensagem aqui pro Anderson para  
**Natan Rodrigues De Oliveira:** presencial?  
**André Nery:** ver.  
**Filipe Zonatto Gusson:** Olha, devem ter ficado presos em algum em  
   
 

### 00:04:42

   
**Natan Rodrigues De Oliveira:** Ah, come muita gente,  
**Filipe Zonatto Gusson:** alguma.  
**Natan Rodrigues De Oliveira:** né?  
**Filipe Zonatto Gusson:** A Amanda tinha entrado, né? Ela saiu,  
**Natan Rodrigues De Oliveira:** É, ela tá no  
**Marcelo Lucio Onofre Nogueira:** Ja.  
**Filipe Zonatto Gusson:** ela tá no presencial.  
**Natan Rodrigues De Oliveira:** presencial.  
**Marcelo Lucio Onofre Nogueira:** Tem  
**Filipe Zonatto Gusson:** Às vezes vão, às vezes foram procurar uma sala diferente, uma sala nova  
**Marcelo Lucio Onofre Nogueira:** jeito  
**Natan Rodrigues De Oliveira:** Uhum.  
**Filipe Zonatto Gusson:** aí, ó.  
**André Nery:** Aí,  
**Filipe Zonatto Gusson:** Que isso,  
**Henrique Luiz Sousa:** Pter.  
**Filipe Zonatto Gusson:** ó.  
**Henrique Luiz Sousa:** E aí, pessoal? Boa tarde. Não basta.  
**André Nery:** Boa tarde,  
**Filipe Zonatto Gusson:** Ô, ô,  
**Henrique Luiz Sousa:** Estamos ouvindo ainda.  
**Filipe Zonatto Gusson:** Anderson,  
**Henrique Luiz Sousa:** Estamos ouvindo. Calma aí,  
**Filipe Zonatto Gusson:** Anderson,  
**Henrique Luiz Sousa:** calma aí. Tá ligando vocês aí?  
**Filipe Zonatto Gusson:** Anderson,  
**Henrique Luiz Sousa:** Calma aí.  
**Filipe Zonatto Gusson:** eu sei onde people senta,  
**Henrique Luiz Sousa:** Dá um 10 aí.  
   
 

### 00:05:21

   
**Filipe Zonatto Gusson:** hein,  
**Henrique Luiz Sousa:** Tá me xingando lá.  
**Filipe Zonatto Gusson:** Anderson.  
**Henrique Luiz Sousa:** Não tô ouvindo nada. Aproveita para xingar o Anderson agora que ele não tá ouvindo nada, hein. É, pô. Maor vacilo. Só nós dois aqui. Tá cheio de 20 aqui na sala. Só tem nós dois aparecer. Fala aí, deixa eu ver. Fala aí.  
**Natan Rodrigues De Oliveira:** Alô, M.  
**André Nery:** Alo.  
**Henrique Luiz Sousa:** que mandou aparecers aí.  
**André Nery:** Oh.  
**Henrique Luiz Sousa:** Eu que mando. Que manda que marcou. Vai entrar mais gente, será? Não sei. Você chama, você não vai compartilhar alguma coisa? Introdução tenho não. Você tá com material do caso dos casos dos dos aquela planilha lá? Eu tenho. Posso mandar pro Enix já tá com a tela? Já tá com a tela. Tem uma parte de de contex também, né, do que você falou que você tinha, né? É, a gente tem o o spike que puxou e documentou.  
   
 

### 00:06:19

   
**Henrique Luiz Sousa:** Pegar aqui. Vou mandar aí. Ih, ó lá. É, mano, mas o problema é que eu tô mexendo na biometria da Único também aqui. Ah, mas louco não. Ter que duplicar a tela aqui. Vai lá você. É, é bom pareça. Vai lá, vou mandar no seu slide. Manda para mim. A gente vai substituir. Vamos ler aqui. Fazer uma substituição. A gente finalmente ativou a unic produção. É benefícios ativo. Tá ativo agora. Hã, agora a gente desligou, tá analisando a a uma amostra e vai ligar daqui a pouco de novo. Vou te mandar um também. Te desenhou os casos. Vou sair aqui. O Anderson já tá conectando.  
**Anderson Goncalves Alves:** Tem esse material? Tem tem aqui comigo. Vocês vocês estão me ouvindo agora? Falem alguma aí.  
**Natan Rodrigues De Oliveira:** Tô ouvindo.  
**Anderson Goncalves Alves:** Boa.  
   
 

### 00:07:44

   
**Anderson Goncalves Alves:** Tô escutando vocês também.  
**Marcelo Lucio Onofre Nogueira:** S.  
**Anderson Goncalves Alves:** Calma. Boa. Vou pegar o o do Guilherme. Nossa, Guilherme, qual que eu pego aqui desses doc? Não, eu eu foi mal, mano. Eu sou vacilão. Mandei eh um doc e um miro. Mandei várias vezes para chegar. E qual qual que o Miro? Abre o Miro. Qualquer um do Miro e qualquer um abalado, né? Tipo assim, às vezes eu vou mandar mensagem, eu mando três vezes no computador para enviar. É costume, né? É costume, mas é costume mesmo. Mandar um código de alguma coisa, eu mando três vezes para enviar. E três dots e três biro, mas é um só cada um. eu fechar a porta da o desenho do dos case para expar um pouco melhor. Deixa eu só ver onde tá qual que é qual que é o sentido aqui. Aí, achei, achei, achei, achei.  
   
 

### 00:08:35

   
**Anderson Goncalves Alves:** Aí, achei. Beleza, o Miro tá aqui. Vamos lá. E aí tem o doc, né? Liberar o acesso tá. Quanto o o Gui libera aqui o acesso do Liberou aí? Boa. Tá vendo? Tela sim. Acho que sim. Vocês estão vendo a tela, né?  
**Natan Rodrigues De Oliveira:** Tô vendo. Tá vendo.  
**Anderson Goncalves Alves:** Boa.  
**Renata Dias Batista:** Sim. Uhum.  
**Marcelo Lucio Onofre Nogueira:** aumentar Um pouquinho mais aqui.  
**Anderson Goncalves Alves:** Beleza.  
**Marcelo Lucio Onofre Nogueira:** A idade tá chegando, tá embaçada  
**Anderson Goncalves Alves:** Calma aí. Vamos fazer o seguinte que eu também tô aí,  
**Marcelo Lucio Onofre Nogueira:** aí.  
**Anderson Goncalves Alves:** calma aí. Aí, boa. Ficou bom agora, né, Marcelo?  
**Marcelo Lucio Onofre Nogueira:** Parece melhorou,  
**Anderson Goncalves Alves:** Boa.  
**Marcelo Lucio Onofre Nogueira:** hein?  
**Anderson Goncalves Alves:** Bom, o que que qual que é o intuito? Então, acho que foi até o Edu que me perguntou qual que é o objetivo então dessa reunião.  
   
 

### 00:09:44

   
**Anderson Goncalves Alves:** A gente tá alguns dias discutindo a a estratégia que a gente tá tentando seguir com as mudanças da esteira de auto equity, tá? Eh, principalmente quando a gente fala do fluxo, principalmente falando do fluxo de CCB mãe, CCB filha, a gente precisa pensar num plano de rollout. Acho que não sei nem se não sei nem se seria rollout, mas um plano de estruturação do de cartões dentro da esteira de auto equity. Pode entrar. Isso. Isso. Ele mesmo. Eh, e aí a gente há uns dois dias a gente vem discutindo qual seria a melhor estratégia,  
**Marcelo Lucio Onofre Nogueira:** Ja.  
**Anderson Goncalves Alves:** tá? Para uma, pra gente conseguir avançar cartões, né? O cartão de crédito para os demais os demais perfis, tá? Então, hoje o cartão de crédito ele só é ofertado dentro de da esteira atual de auto equity pro perfil ouro, tá? Então, um dos pontos de discussão é como que a gente avança os demais perfis de de os demais perfis para cartão dentro da esteira. Então, teve uma discussão ali de se a gente deveria seguir com a esteira atual, se a gente deveria seguir pra esteira nova e também tem a questão de top, tá?  
   
 

### 00:10:56

   
**Anderson Goncalves Alves:** Porque assim, eh, uma vez que a gente a faça a evolução dessa desse processo de cartão, hoje tudo tá centralizado dentro do do da estrutura de CCB mãe e CCB filha, tá? Então, a gente tem a reestruturação de CCBS com CCB mãe, CCB filha e com isso também traz a parte do top, porque a partir do momento que ele que um cliente já sai com um cartão ou sem cartão, mas com a estrutura de CCB mãe e CCB filha, a gente também tem que estar preparado já também para para pro cliente poder tomar um top, tá? Então, uma das definições que a gente teve essa semana foi que eh estrutura de CCB mãe e CCB filha com a ampliação dos perfis, a gente vai fazer, ou seja, first lawan, a gente vai seguir as as alterações na esteira atual, tá? Então, a primeira coisa que a gente precisa ver é o que que a gente precisa fazer na esteira atual de auto equity para atender os demais superfície, além de ouro e que saia também com a estrutura de CCB mãe, CCB filha, tá? Então assim, eh, a primeira coisa que a gente tem aqui também são que eu tô compartilhando são os casos de usos que a gente tem.  
   
 

### 00:12:05

   
**Anderson Goncalves Alves:** Então aqui, por exemplo, a gente tem os casos de uso de first law, tá? Então a gente sabe que para pro para os perfis que não são ouros, a gente tem uma série de casos que a gente precisa tratar também no fluxo atual da esteira de autoecity. Além disso, a gente tem a parte de top. E aí acho que até confirmando e repassando o top ou uma vez que a gente tiver CCB mãe, CCB filha, a gente vai ter o top na esteira nova. É isso. Isso. Beleza. Todos os casos. Todos os casos também. e reestruturação. Era reestruturação. E aí tem alguma coisa lá no banquinho que a gente vai ter que fazer também, porque hoje não tem isso, né, pro banquinho de reestruturação desembolso, né? É, também. Exato. A gente tem os casos de uso de top, tem lá embaixo. Desce um pouquinho aí. Topup é pouca coisa, graças a Deus.  
   
 

### 00:13:09

   
**Anderson Goncalves Alves:** Lá, eu acho que aí tá duplicado também e tem reestruturação também. Só isso só esse de reestruturações é o mesmo período de junho. Isso aí é que fez isso aqui. Ah, não, esse daí eu tô paro agora, hein? Só tô. É que esse daí do eu acho que é com o time de cobrança, tá? Aí eu não sei se é não ter a solução atual. Ah, tá. Tá ali, ó. recomendada atual. É, aí não não influencia. Boa. Outra coisa também que a gente já meio que tem alguns acordos, só que tem outros que a gente precisa só ter um pouco mais de tem uma clareza com a com a grandeza também das alterações que a gente precisa fazer.  
**Marcelo Lucio Onofre Nogueira:** Tá sem áudio. Aí, pessoal,  
**André Nery:** Caiu o áudio.  
**Anderson Goncalves Alves:** Hã,  
**Marcelo Lucio Onofre Nogueira:** deu uma cortada no áudio.  
**Anderson Goncalves Alves:** falou, sumiu. Beleza. Então assim, tá, uma das coisas também que a gente então definiu é que assim, alterações de contrats, eu vou repetir e aí vocês me corrigem se eu tiver falando besteira, tá?  
   
 

### 00:14:19

   
**Anderson Goncalves Alves:** Então assim, a gente sabe que dentro desse dessas alterações que a gente vai ter, a gente tem alterações em contats, que a gente vai fazer alteraçõ alterações em banquinho que precisa fazer alterações na esteira atual de ato equity que precisa fazer. Qual que é a primeira definição que a gente tem? Então as alterações que foram feitas, que precisarem serem feitas em contrats, serão feitas em contratads, tá? pelo próprio time de contrads, a parte de top, né, que vai ser feito na esteira nova, vai ser feita pelo time de estruturação e reestruturação, beleza? as alterações que precisarem serem feitas na esteira de auto equity, aí o time de cartões vai apoiar na dentro do dentro da não sei se acho que é uma dúvida também que eu tenho que se vai ser dentro efetivamente de de auto ou se vai ser assim o time de cartões eh dentro de cartões mesmo que vai apoiar, mas vai vai ser a gente que vai fazer algumas asações em alto, tá? Na esteira atual. Eh, a gente não sabe quantas pessoas, é uma coisa, é uma coisa que a gente vai precisar entender, então do tamanho que a gente tem aqui de complexidade, de alterações que a gente tem que fazer. Mas a princípio foi essa a organização que a gente teve.  
   
 

### 00:15:30

   
**Anderson Goncalves Alves:** Só deixa eu comentar, essa parte do eh fluxo atual com cartão, né, já tá seguindo a estrutura de BSPC. Isso. A ideia de first low outros superfícies seguir pela mesma estrutura de encontra. De encontra. Isso, exatamente. Força. É, isso. Vamos pontando que a gente definiu. É verdade. Um outro ponto de definição também é essa que o Felipe tá falando, que é a gente, como a gente vai mexer na esteira atual de alto, a ideia é que a gente faça as alterações para que para atender os demais perfis e essas alterações sejam feitas para usar o o contexto de, tá? Porque aí uma vez que a gente faz dentro de contex, a gente consegue reaproveitar depois na esteira nova. Em vez a gente fazer, sei lá, marretar na esteira, na esteira atual de autoecity, só para funcionar CCB mãe e depois jogar tudo fora, tá? Então a gente o que precisar fazer para para os demais superfícies funcionarem na esteira atual, a gente tenta fazer dentro de contatro depois. Mas fala aí,  
   
 

### 00:16:37

   
**Marcelo Lucio Onofre Nogueira:** Não, eh, eu queria entender onde é que onde é que Autoe precisa precisa de fato  
**Anderson Goncalves Alves:** Marcelo.  
**Marcelo Lucio Onofre Nogueira:** entender 100% de CCV mãe, CCV filho. Isso não deveria estar em plataformas, não, as plataformas que deveriam fazer esse para o time,  
**Anderson Goncalves Alves:** É que tem,  
**Marcelo Lucio Onofre Nogueira:** né?  
**Anderson Goncalves Alves:** é que bom, aí os universitários me ajudem, mas é que hoje toda a assim o processo dentro de autoecity por superfície que não são ouro, eles não passam, eles não passam por dentro de contrats, tá? Então, uma uma das alterações que a gente precisa fazer dentro da esteira de auto não é que auto precisa conhecer a estrutura de CCB mãe e filha, mas auto precisa passar os demais perfis por dentro de contrats para gerar alegado no Exato. É porque a estrutura de CCB mãe e filha tá desenhado ali com a com, né? E o tudo que tá passando por fora, ou teria que replicar toda a regra de negócio ou virar para cont. E aí o o melhor caminho seria eles passarem a entr a pelo fluxo de contracts e aí a gente começa a tratar esses outros perfis também, né?  
   
 

### 00:17:50

   
**Anderson Goncalves Alves:** A a este de auto effort, ela tem eh para quem é elegível ao perfil ouro, que tem um if lá, né,  
**Eduardo Costa:** via para cons e quem não é é o próprio corp gerencia, né,  
**Anderson Goncalves Alves:** que  
**Eduardo Costa:** o monolito de alto que gerencia todo o processo. E aí acho que seria um trabalho muito maior a gente levar todo esse esse mecanismo de você mãe lá para dentro do bordo. Exato. Mais  
**Anderson Goncalves Alves:** a gente migrar o que hoje tá passando pelo core para usar compras.  
**Eduardo Costa:** fácil.  
**Anderson Goncalves Alves:** Isso. Isso aí. Até porque a gente aqui em cartões a gente já fez bastante coisa, né, dali dentro do contrats para justamente eh suportar essa estrutura de saber mãe ser filha. do É, acho que não, mais mas teoricamente é aí aí tem o ponto  
**Eduardo Costa:** E que a gente precisa também das adaptações do lado do banquinho,  
**Anderson Goncalves Alves:** que  
**Eduardo Costa:** né? Que o banquinho o que foi o que tem hoje, tá? Foi feito um MV isso,  
**Anderson Goncalves Alves:** ali para suportar cartão de crédito num cenário específico,  
**Eduardo Costa:** mas precisas e tem um banquinho também.  
**Anderson Goncalves Alves:** flexibilizado lá do banquinho para atender os outros cenários também.  
   
 

### 00:18:58

   
**Eduardo Costa:** Mas vocês têm exemplo de desses cenários que o banquinho não atende? Porque hoje, por mais que na esteira atual, sem perfil ouro, não é usado BSP contracts, eh, o sistema de autoequity, ele se integra com banquinho. Aí eu não sei se ele usa uma versão antiga e o BSP Contract usa uma versão nova, não sei se esse seria o caso, por exemplo. Nata, deu tempo de  
**Anderson Goncalves Alves:** mapear algum exemplo lá com o banquinho com que você tava falando com a Fernanda.  
**Natan Rodrigues De Oliveira:** Ah, não. Sim. Então, um dos pontos que que o banquinho vai ter que vai ter que se adaptar ali, por exemplo, é de receber o document ID eh de um boleto de externo, por exemplo, né? Auto vai passar isso pra gente via plataforma de documents e a gente vai ter que enviar pro banquinho. O banquinho hoje não tá preparado para receber um ID de documents. Alô,  
**Anderson Goncalves Alves:** É  
**Natan Rodrigues De Oliveira:** vocês estão me ouvindo?  
**André Nery:** Aqui sim.  
**Anderson Goncalves Alves:** sim, mas você sabe  
**Natan Rodrigues De Oliveira:** Tá hoje para para  
**Eduardo Costa:** Como que é hoje é feito isso? Hoje é por isla. Yeah.  
**Natan Rodrigues De Oliveira:** IQ externo eu não vou saber não direito.  
   
 

### 00:20:00

   
**Anderson Goncalves Alves:** che  
**Natan Rodrigues De Oliveira:** Vocês sabem, Neri e Felipe, como é que vocês passam um boleto de IK externo, por exemplo?  
**Filipe Zonatto Gusson:** É, é via barcode, né?  
**Anderson Goncalves Alves:** é  
**Filipe Zonatto Gusson:** É o código de barra do do boleto.  
**Anderson Goncalves Alves:** Mas será que é um processo Cof.  
**Eduardo Costa:** fora de sistemas. É tipo a operação que faz por fora.  
**Filipe Zonatto Gusson:** Hoje quem gera a operação gera o boleto e só persiste no banquinho via plataforma BSP, né? Esse esse barcode, né?  
**Eduardo Costa:** E não daria para manter esse fluxo alternativo numa primeira entrega,  
**Filipe Zonatto Gusson:** Eu  
**Eduardo Costa:** mesmo passando por BSP Contracts? Ou ser ou seria um problema? É melhor de fato a gente investir para ter integração correta?  
**Filipe Zonatto Gusson:** eu não entendi o que falta o que falta, né? Porque o que que seria o document do boleto externo, o que que ele que ele faria, né? Porque hoje já tem geração de boleto no banquinho. Quer dizer, o banquinho dispara um pedido de geração de boleto, né, para fazer pagamentos automáticos para para consignado, mas também eh acaba eh como posso dizer, acaba gerando lá uma espera para um boleto eh que a operação gera, né?  
   
 

### 00:21:34

   
**Anderson Goncalves Alves:** Não tenho microfone.  
**Guilherme Malinski:** Felipe, eh, o boleto que a gente tá comentando, ele é o do IQ externo, tá? Que é quando o veículo do cliente tá vinculado a outra instituição, então financiamento, alguma coisa do tipo, a gente tem que quitar esse IQ externo para poder vincular o gravame da Acreditas.  
**Filipe Zonatto Gusson:** Tá, mas isso já existe,  
**Guilherme Malinski:** E hoje esse não,  
**Filipe Zonatto Gusson:** né? Mas hoje ele já faz isso.  
**Guilherme Malinski:** então até que gera, né, boleto. Oi, quem gera o boleto é a própria F, né? É o cliente que pega o boleto. Cliente, né, gente? Esse é o cliente que pega o boleto, envia paraa formalização, para pro pro pessoal de formalização de autoecity. Aí autoecity informa isso. É, não sei do código de barra. Eu sei que eles têm uma planilha no cheats lá que eles informam se tem que ou não. Informa o link do MDO. E aí eu não sei o resto da tabela lá, se lá também tinha um código do do código de barras que eles copiam na mão e anexam lá.  
   
 

### 00:22:27

   
**Guilherme Malinski:** Não sei, porque ou eles pegam esse código de barras daí ou eles talvez acessem o MPO e cai o PF anxado na documentos para poder pagar, porque de alguma forma eles tem que acessar o boleto para pagar, né? Isso é isso aí. Mas é for é fora hoje. É não não chega direto na mão do do banquinho esse boleto, sabe? Chega por outro lugar.  
**Filipe Zonatto Gusson:** Sim, ele ele chega,  
**Guilherme Malinski:** Sim.  
**Filipe Zonatto Gusson:** mas aí que tá, ele chega via operação manual do time de operação, né? Eles vão lá na plataforma de BSP, eles vem, eles vêm lá, esse contrato aqui tem, tem tantos IQs, né? Tem um ou dois IQs ou mais, né? Eles vão lá, pegam esses, eles têm um campo lá de código de barras, né? É uma como se fosse uma espera, né? Vão lá, colocam um código de barras e colocam para pagar, né? Aí vão lá e e quita o boleto, né? Aí o banquinho vai lá e solicita pro Banking Payments que vai lá e faz o processamento do pagamento.  
   
 

### 00:23:22

   
**Guilherme Malinski:** Eu não conheço o FL.  
**Anderson Goncalves Alves:** Mas tá me parecendo uma perna que não tem a ver do que a gente tá conversando. SP contra essa parte de fazer um word do contrato, mas ainda o core vai continuar fazendo as outras coisas fora isso, né? É anexar esses processos. É por isso que eu perguntei  
**Eduardo Costa:** se assim, dado que a gente tá com prazo curto e muita coisa para fazer, se esse processo não pode ser mantido, por mais que tenha aí algo meio manual, só pra gente ter uma primeira entrega e depois a gente pensa em de fato desde que chega em BSP contra que você já chega com os dados do boleto de Q e tal,  
**Filipe Zonatto Gusson:** Угу.  
**Eduardo Costa:** mas só pra gente tentar diminuir o escopo, dado o tanto de coisa que tem para ser feito.  
**André Nery:** Boa. Eu ia falar isso porque não conheço dentro do cor um processo de de que externo. Eu acredito que seja feito por formalização. Agora, se é por formalização de auto ou até de BSP, eu não tenho conhecimento sobre. Mas o o o impedimento é que hoje o BSP Conta desfaz tudo automatizado e agora vai ter uma perna meio que manual para fazer também essa parte de Q, né?  
**Filipe Zonatto Gusson:** a gente desenvolveu, eh, no caso eu desenvolvi no banquinho pro IBSP Contracts para fazer o pagamento das emendas eh de dos aditivos de de fatura de cartão vencido.  
   
 

### 00:24:52

   
**Filipe Zonatto Gusson:** um recebimento, né, eh, de detalhe de pagamento via PIC, mas também por boleto, né? Eh, então quem consumir BSP contracts mand mandando na na parte de débitos, né, eh o as informações do boleto, o SPRX já vai enviar esses dados pro eh já enviaria esses dados pro banquinho e o banquinho faria o pagamento automático, né? Já já tem isso, né? que foi feito para pagamento Pix pro pras emendas de  
**Natan Rodrigues De Oliveira:** Não,  
**Filipe Zonatto Gusson:** de cartão, né? Mas mas pode ele ele pode ser usado para pagamento de boleto também.  
**Natan Rodrigues De Oliveira:** boa. Mas esse foi um dos pontos que o Aurélio trouxe pra gente, que na Lap em teoria, pelo menos por enquanto, a gente não iria trafegar dados de pagamento, a gente iria trafegar apenas o doc ID eh dos boletos a serem quitados, né? Então esse esse é um dos pontos que eu tô levantando aqui como dependência. Se a gente for realmente por esse caminho de que vai ter que ser ser trafegado o document ID dos boletos, aí, por exemplo, doc eh documents eh contracts não teria acesso ao barcode desses boletos para enviar o banquinho.  
   
 

### 00:26:12

   
**Natan Rodrigues De Oliveira:** Esse é um dos pontos ali que a gente tem. Agora para IQ interno, por exemplo, a gente só enviaria o mesmo o contrato anterior original do do cliente, porque eh cont não, perdão, o banquinho em teoria já conseguiria lidar com pagamentos automáticos de IQ interno. Aí a dúvida que fica é sobre o que externo.  
**Anderson Goncalves Alves:** Sì.  
**Amanda Martins Castanheira:** Oi, gente. Mas para tentar organizar aqui, a gente tem que pensar em esforço, certo? Esse nosso do hoje esforço. E aí eu não sei se a gente faz por case ou por time, assim, ó. Quanto que cada time vai ter de esforço nos seus nos seus contextos? Mas pra gente sair com essa visão. No.  
**Anderson Goncalves Alves:** Acho que nesse caso teria que olhar por time, né? E eh uma coisa que  
**Marcelo Lucio Onofre Nogueira:** Eh  
**Anderson Goncalves Alves:** eu que não tá com compartilhou não tá que não tava  
**Guilherme Malinski:** aparecendo aqui.  
**Anderson Goncalves Alves:** Aí eu não consigo mexer.  
**Guilherme Malinski:** Eh,  
**Anderson Goncalves Alves:** Olha, eu até peguei a tela aqui na onde que eles inform o IQ, tá?  
   
 

### 00:27:37

   
**Anderson Goncalves Alves:** Eu tenho um contato de AR aqui de poder fica em branco. É,  
**Henrique Luiz Sousa:** incluir, certo? É,  
**Anderson Goncalves Alves:** é alguém busca de uma  
**Henrique Luiz Sousa:** eu acho que eles têm achar que algumas coisas fizeram.  
**Anderson Goncalves Alves:** de uma planilha e joga. É isso aí. É isso aí mesmo.  
**Henrique Luiz Sousa:** falou,  
**Anderson Goncalves Alves:** que  
**Henrique Luiz Sousa:** ela existe e aí eu não sei como que funciona, não sei se é uma automação N8N, eu não sei o que eles fizeram lá,  
**Anderson Goncalves Alves:** você  
**Henrique Luiz Sousa:** mas aí vem aí, aí é esse o processo. Aí eu não sei, é o que o quem não sei quem falou para acho que foi do se quiser seguir com esse fluxo existente hoje e só passar o perfil que tem que quitar um acho que também continua o fluxo manual que é hoje.  
**Anderson Goncalves Alves:** por contra eu acho  
**Henrique Luiz Sousa:** Só que daí tem um ponto, né? Aí o time de alto que eu aí eu alinhei com Aurélio, mas a gente pode repensar esse esse boleto quitante, interveniente quitante teria que tá anexado em documents, teria que ser enviado lá para docums. Eu só não sei da onde que eles recebem esse boleto.  
   
 

### 00:28:38

   
**Henrique Luiz Sousa:** Do cliente do cliente ou formalização faz um refluxo pro comercial, pro comercial falar pro cliente que ele tem que mandar o o boleto para quitar o IQ dele. WhatsApp.  
**Eduardo Costa:** email. És WhatsApp. É isso aí. Aí provavelmente sobe no MDO que deve ficar lá.  
**Henrique Luiz Sousa:** como que chega nessa planilha, como que como que alimenta essa Então, o analista de formalização tem lá um alinhamento com a com a os analistas de DBS, que é uma planilha para avisar o que tá tendo e que sim e não tá e aí normalmente é só sim na planilha. O link do MDO eu lembro que tinha e aí o resto Então é o analista de formalização da BU que ele fala: "Esse cliente tem o IQ". Isso. E aí ele bota o link do MDO. Quando chega em BSP, o análise de formalização de BSP pega essa informação da planilha e faz. Exatamente. É que eu acho que mudar aqui pode até foge do escopo a gente tentar resolver esse problema. Na verdade é isso. Eu acho que ele é um é um caso um caso para tratar só esse fluxo depois conta. É um caso pra gente entender como que migra para contar tanto, né?  
   
 

### 00:29:49

   
**Henrique Luiz Sousa:** Mas tem os outros perfis. E aí, eh, eu tinha entendido que que tinha mais que tem ação também do lado do banquinho para flexibilizar ali eh os perfil não ouro, né? Aí ã, mas pode seguir aí, a gente vai ver. eu seguindo um pouco.  
**Anderson Goncalves Alves:** Tô tava montando aqui enquanto eh você tava falando, é mais para tentar seguir um pouco ness nessa ideia que aanda trouxe aqui. É, eu tomei liberdade de pegar esse documento, tá, Malvar? O André me passou um documento que que você chegou a fazer um pré-levantamento.  
**Eduardo Costa:** Oh.  
**Anderson Goncalves Alves:** Então, esse levantamento que você fez, então o que que eu fiz aqui? Eu separei entre auto equity, contracts e banking. A gente tem essas três, esses três artefatos que a gente precisa mexer, esses três contextos, certo? E aí eu peguei ali o que que o o Malvar montou. Então, basicamente a Malvar, não sei se tem mais coisa, tá? E aí você me corrige qualquer coisa da lista que que o Malvar chegou a fazer, tem esses pontos aqui, tá?  
   
 

### 00:30:47

   
**Anderson Goncalves Alves:** Então tem a o que que é crítico pro top, né? Então tem aqui essa top, Coco, CCB, origem, templates. Então tem tudo, imagino que tenha tudo que a gente precisa, ajustar na esteira de alto, dar uma visão pra gente de de de tamanho do que que a gente precisa fazer para atender em alto. Eu acho que a gente precisa fazer algo, mesmo que seja em alto nível, para pros demais contextos. A gente não precisa entrar na granalidade de, ah, precisa, cara, eu acho que é mais em alto nível. O que que a gente precisaria ajustar? Listar em contrats e depois listar aqui em banking também. O que que a gente precisa fazer? É, por exemplo, a gente falou  
**Eduardo Costa:** O caso de IQ externo no em bank aí no banquinho, além do IQ externo, a gente chegou a mapear outro cenário que precisaria de mudança? Yeah.  
**Natan Rodrigues De Oliveira:** Boa. Eh, só para comentar a parte do banquinho, eu tinha eu tinha pensado que haveriam algumas mudanças do lado de lá, mas eu eu entrei em contato com o Felipe hoje mais cedo e entendi que a visão que eles têm de CCB mãe lá em banking vai ser um pouco diferente.  
   
 

### 00:31:56

   
**Natan Rodrigues De Oliveira:** Então, eh, toda CCB filhote vai ser um aditivo a CCB mãe. Aí eu tava achando que tá e estava uma implementação muito muito específica para o aditivo de cartão de crédito. Então, em teoria não, tá? Eh, com exceção desse caso do document, que a gente pode fazer por fora do do MVP, eu eu não sei se teria uma mudança ali. Talvez o Felipe consiga me ajudar mais, Felipe, pros casos de top aditivo com eh desembolso, topup reestruturação padrão, reestruturação de contrato único para a estrutura de CCB mãe, você sabe eh falar se a gente precisa de alguma alteração, algum breaking change do lado do banquinho?  
**Filipe Zonatto Gusson:** Cara, eu não vejo nada assim que precise ser feito no banqu, né? Talvez se é que hoje a única diferença que tem eh tinha em relação ao aditivo reestruturação era a questão do do gravame, né? Porque aditivo pegava o gravame do contrato original. né? Um fato que ele fazia top, mas como reestruturação também tecnicamente vai ser um aditivo, então esse cara já vai tá na estrutura de mãe, né?  
   
 

### 00:33:25

   
**Filipe Zonatto Gusson:** E hoje o Gravame sempre pega o da mãe, né? eh para qualquer filhote.  
**Natan Rodrigues De Oliveira:** Boa aí.  
**Filipe Zonatto Gusson:** Então,  
**Natan Rodrigues De Oliveira:** Ô, ô Gu,  
**Filipe Zonatto Gusson:** mas eu não vejo o motivo,  
**Natan Rodrigues De Oliveira:** vai lá, Pedro.  
**Anderson Goncalves Alves:** Так.  
**Filipe Zonatto Gusson:** a não ser que vocês queiram manter o tipo no no do lado  
**Anderson Goncalves Alves:** Что?  
**Filipe Zonatto Gusson:** de banking, né, o o subtipo ali de top para reestruturação, né, mas aí é uma mudança mais em SP contracts, né, para enviar esse tipo quando for reestruturação, né,  
**Anderson Goncalves Alves:** Yeah.  
**Filipe Zonatto Gusson:** enviar o tipo de de reestruturação no top e não não um chumbado que Tem lá que é aditivo sem recompra,  
**Henrique Luiz Sousa:** Tem alguma coisa nesse aqui?  
**Natan Rodrigues De Oliveira:** Boa. Ô, ô, Gui, só para reagir aqui rapidão,  
**Filipe Zonatto Gusson:** né?  
**Natan Rodrigues De Oliveira:** eu vou passar aqui na sua frente. Ô, ô, Felipe. Eh, então, esse é um dos pontos que me preocupa, porque eu vi lá que só tem esse aditivo sem recompra,  
   
 

### 00:34:15

   
**Henrique Luiz Sousa:** que precisa  
**Natan Rodrigues De Oliveira:** né? Mas a gente vai ter outros cenários ali que eu acho que vão ser necessários olhar com calma. Eh, um dos pontos que mais me preocupa é a reestruturação para CCB mãe. Então, um cliente que tem um contrato fora dessa estrutura de CCB mãe, a gente vai fazer a reestruturação para entrar nessa nova estrutura. Aí a gente, por exemplo,  
**Filipe Zonatto Gusson:** Угу.  
**Natan Rodrigues De Oliveira:** nesse caso, a gente teria que reagravamar. Aí eu não sei se o banquinho tá preparado para para esse cenário em específico.  
**Henrique Luiz Sousa:** Ô Natã.  
**Natan Rodrigues De Oliveira:** Saberia  
**Guilherme Malinski:** Aí, só rapidinho, rapidinho, tá? Esse case a gente vai deixar para depois,  
**Natan Rodrigues De Oliveira:** dizer  
**Guilherme Malinski:** tá? A gente alinhou lá que ele seria um pouco mais complexo e a gente poderia pensar em outra estratégia, tá? Para migrar o legado pra estrutura de CCB mãe em Topap, tá?  
**Natan Rodrigues De Oliveira:** Ah, fechou.  
**Guilherme Malinski:** A gente vai fazer primeiro para todo mundo que ele entra como first lan e já vai entrar na estrutura de CCB  
   
 

### 00:35:04

   
**Natan Rodrigues De Oliveira:** Menos mal.  
**Guilherme Malinski:** mãe na antiga arquitetura de auto.  
**Filipe Zonatto Gusson:** Так.  
**Guilherme Malinski:** E aí todos esses casos eles vão passar por top na nova arquitetura. Agora, a galera que já está com o first contratado fora da estrutura de CCB mãe, ele vai pedir um top fora da estrutura de CCB mãe por enquanto também até o momento que a gente decida fazer lá um, sei lá, um mandar o cara, o restante da base ligado, assinar novamente os documentos que já incluso na CCB mãe. a gente pensa numa outra estratégia, mas esse daí acho que ele pode deixar de fora. Mas o ponto que você trouxe e aí até só para complementar, eh, ô Felipe, aí a gente tem os casos de top que a gente tem o aditivo com desembolso, vai ter o reestruturação também com desembolso, né, que é o momento que eu quito o meu contrato anterior e faço um novo para poder fazer um desembolso para esse cliente do valor que ele vai pegar a mais, né? Isso tudo também não não precisa de implementação no  
**Filipe Zonatto Gusson:** Não,  
**Guilherme Malinski:** banquinho,  
**Filipe Zonatto Gusson:** não é hoje tudo é que tudo isso hoje já é implementado no banquinho, né?  
   
 

### 00:36:07

   
**Filipe Zonatto Gusson:** Tudo isso já tem lá.  
**Guilherme Malinski:** tá?  
**Filipe Zonatto Gusson:** Porque o que acontece hoje? o banquinho, quando tu envia um contrato pro banquinho, né, ah, eu quero fazer esse pagamento. Ele tem lá o valor líquido que ele vai fazer do valor líquido do contrato, né? E os débitos, débito IQ e débito extra, né?  
**Anderson Goncalves Alves:** Grid, você fala o grid.  
**Filipe Zonatto Gusson:** Quer dizer,  
**Anderson Goncalves Alves:** Acho que tá bom sim.  
**Filipe Zonatto Gusson:** ué, eh,  
**Anderson Goncalves Alves:** um pouquinho,  
**Filipe Zonatto Gusson:** aí existem e tem o valor líquido, né, que vai ser desenvol, né,  
**Anderson Goncalves Alves:** né?  
**Filipe Zonatto Gusson:** seja quitado pela Creditas ou foi quitado pelo cliente ou por outra instituição financeira. Tanto fácil. Mas o valor que é desembolsado é a diferença desses dois valores, né? O valor líquido menos os débitos. Então, se o valor, se os débitos forem no mesmo valor do valor líquido, né,  
**Anderson Goncalves Alves:** Uhum.  
**Filipe Zonatto Gusson:** tiverem no mesmo montante do valor líquido,  
   
 

### 00:37:00

   
**Anderson Goncalves Alves:** Aqui, ó.  
**Filipe Zonatto Gusson:** ele não vai fazer o desembolso, né? Ah,  
**Anderson Goncalves Alves:** Aqui, ó.  
**Filipe Zonatto Gusson:** então tudo isso já tá tá pronto,  
**Anderson Goncalves Alves:** Isso aqui. Beleza.  
**Filipe Zonatto Gusson:** né?  
**Anderson Goncalves Alves:** E esses e esse G é mais rápido porque é interna, né? Quando é deitação,  
**Filipe Zonatto Gusson:** Como assim mais  
**Anderson Goncalves Alves:** não, porque esse aí também tem o pagamento de IQ que vai pro fundo,  
**Filipe Zonatto Gusson:** rápido?  
**Anderson Goncalves Alves:** né? beneficiário é o fundo desse caso. Top é no mundo,  
**Filipe Zonatto Gusson:** Não, mas é é o é o mesmo e IQ IQ é pagamento de boleto hoje,  
**Anderson Goncalves Alves:** né?  
**Filipe Zonatto Gusson:** né? Se tu fala em que é boleto, então quando tu tiver o boleto disponível, quando a formalização tem o boleto disponível, eles vão na tela lá da plataforma e pagam,  
**Anderson Goncalves Alves:** A tá faltando coisa,  
**Filipe Zonatto Gusson:** né?  
**Anderson Goncalves Alves:** faltando estela nova, né?  
**Filipe Zonatto Gusson:** Então a velocidade não ã não  
   
 

### 00:37:50

   
**Anderson Goncalves Alves:** Eu coloquei só  
**Filipe Zonatto Gusson:** não muda, né?  
**Natan Rodrigues De Oliveira:** Ô, ô, Gui, só para,  
**Anderson Goncalves Alves:** estratég  
**Natan Rodrigues De Oliveira:** só para reagir o que você comentou antes. Você falou que aquele aquele cenário que eu tava comentando, ele vai ficar para Q3, né? Mas essa a reestruturação de contratos autoequity que não estão na estrutura CCB mãe, vão começar a entrar por contracts também ou eles se mantém na na esteira atual entrando pelo banquinho?  
**Anderson Goncalves Alves:** Isso é por  
**Guilherme Malinski:** É que aí,  
**Anderson Goncalves Alves:** também.  
**Guilherme Malinski:** ô, ô, Natã, é top. p\*\*\*, mano, é verdade. Não, mas o que tá na é legado vai ter e vai é aí vai precisar a gente aqueles esses contratos para esteira nova.  
**Henrique Luiz Sousa:** vai olhar depois para tombar, mas hoje eles vão ser tratados como legado e não vão entrar nesse nesse escopo de de projeto aí, Natã, hoje nenhum Yeah.  
**Natan Rodrigues De Oliveira:** Beleza.  
**Guilherme Malinski:** Topap passa por contracts, tá? Então eles continuariam do jeito que é hoje lá com a integração que Auto já faz direto com o banquinho.  
**Natan Rodrigues De Oliveira:** Fechou.  
   
 

### 00:38:54

   
**Guilherme Malinski:** Eles mesmos que fazem boarding servicing vai continuar a mesma coisa.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Henrique Luiz Sousa:** M.  
**Natan Rodrigues De Oliveira:** Fechou. Valeu,  
**Guilherme Malinski:** Nós temos hoje um jeito fácil de saber se um contrato foi, se um top, se ele teve um contrato anterior com CCO mãe, a gente vai ter que consultar isso no na BU para saber se vai ser elegível ou não a contra aqui. Boa. Isso daí quer falar,  
**André Nery:** Hoje,  
**Guilherme Malinski:** André de novo.  
**André Nery:** sim, hoje no core com base da CCB Mãe, a gente já aplicou ali no core um campo que já busca em BSP contents, vê se aquele lead de primeira originação tem um tem uma CCB mãe e aí mandamos pro banquinho o número da CCB mãe junto com o lead de top.  
**Anderson Goncalves Alves:** Já tem como diferença.  
**Henrique Luiz Sousa:** Então fácil lá Esse passa a ser um dos nossos critérios de elegibilidade,  
**Anderson Goncalves Alves:** Yeah.  
**André Nery:** Mhm.  
**Henrique Luiz Sousa:** né? Aí a  
**Eduardo Costa:** a estrutura antiga isso.  
**Henrique Luiz Sousa:** gente  
**Eduardo Costa:** E a gente vai precisar saber disso em outros fluxos, porque, por exemplo, se o cliente já tem um contrato ativo e é um contrato CCB mãe, então eh para ele fazer o top vai ser na nova na nova esteira, né?  
   
 

### 00:40:00

   
**Eduardo Costa:** Então a gente vai ter que identificar esse cliente para direcionar ele lá no aplicativo paraa nova esteira,  
**Anderson Goncalves Alves:** M.  
**Eduardo Costa:** porque se for uma operação de top no modelo antigo, né, que ele ainda não está na CCB manha, a gente tem que direcionar paraa experiência antiga. Então acho que vai ter mais de um lugar, mais de um sistema tendo que que identificar esse perfil, né? Se se ele vai para um lado ou vai pro outro mesmo.  
**Henrique Luiz Sousa:** M.  
**Anderson Goncalves Alves:** de informação ABSP falar SCB nova estrutura no fundo. É isso. Pelo que eu tenho. Eh,  
**Guilherme Malinski:** Aí, ô André e a gente vai em algum momento esses documentos de contar a salvar eles  
**Anderson Goncalves Alves:** aí  
**Guilherme Malinski:** em documents, tá? E aí a gente pensou em ter uma tag no contrato, alguma coisa do tipo que possa diferenciar se é um topup aditivo, que que ele se ele tá na estrutura de CCB mãe ou não. Aí a gente tem que pensar ainda, tá, nessa base analítica aí. Mas eu acho que é contrax mesmo. Só um pouco aqui eh as questões de  
**Anderson Goncalves Alves:** que vocês estão comentando.  
   
 

### 00:41:04

   
**Guilherme Malinski:** bloc não tem  
**Anderson Goncalves Alves:** ter a capacidade só de armazenar. Isso não pode ser  
**Guilherme Malinski:** muito atributo assim da sua parte. Quem não salva a informação é que tenha os metadados  
**Anderson Goncalves Alves:** tão  
**Guilherme Malinski:** relacionados. Então só pra gente ter o contexto, né? Docum tem um arquivo ali e tem um ID. as plataformas vão conseguir acessar esse arquivo. Quem tem informação é quem salvou o documento. arquitetura e talvez  
**Anderson Goncalves Alves:** a lap. anterior vai ter uma referência ali na na estrutura atual.  
**Guilherme Malinski:** M.  
**Eduardo Costa:** a recente que tá sendo feito em document que para alguns registros tá sendo atrelado alguns edits de plataforma lá. Tem acho que hoje já para alguns documentos ele atrela lliation altera person, mas eu não sei se ele permite buscar por isso, né?  
**Anderson Goncalves Alves:** M.  
**Eduardo Costa:** Por exemplo, hoje a gente tava tendo uma conversa sobre componente componente de vistoria, que o documento do laudo veicular seria adicionado lá em document. E aí tava sendo discutido isso, que quando registrar em documentasse também a referência do asset para ser fácil de chegar de outra forma também. É, mas eu não sei se a ideia evoluir isso para, tipo, quando você inserir um documento de um contrato, você relacionar em document qual é o código do contrato também, porque a princípio é o que você falou, né?  
   
 

### 00:42:37

   
**Eduardo Costa:** Document só armaza, né? Vai, normalmente ele tinha o único starnal ID, mas aí depois alguém por fora teria que fazer o relacionamento. Mas enfim, acho que isso é, tem que ver na hora que for inserir o contrato lá em document, né?  
**Anderson Goncalves Alves:** E aí o o caso do  
**Eduardo Costa:** que a gente tava discutindo muito,  
**Anderson Goncalves Alves:** banco  
**Eduardo Costa:** a gente não tinha definido se quem iria fazer esse desenvolvimento, né? É, mas eu tô entendendo que a gente talvez  
**Anderson Goncalves Alves:** não tem alteração de banquinho? É, então, e acho que isso é um lado positivo.  
**Eduardo Costa:** porque a gente já tava com esse receio de talvez não ter um time que conseguisse absorver isso, mas eu acho que pelo menos a gente precisa só confirmar mesmo como é o processo, né? esses mínimos detalhes aí, né? Mas acho que a princípio é isso. Vamos tentar manter como é hoje, eh, dado o cenário que a gente tá, né, quantidade de alterações, prazo e tudo mais, mas com certeza é algo que tem que ficar no backlog para ser tratado em seguida depois. Hoje a gente tá pensando muito nessa  
**Anderson Goncalves Alves:** de ser alemã com cartões de crédito.  
**Eduardo Costa:** estrutura.  
**Anderson Goncalves Alves:** Aqui a gente vai ter a possibilidade de não ter com e 100, né?  
   
 

### 00:43:50

   
**Anderson Goncalves Alves:** Isso. Isso não muda nada no banquinho. Ele já tá preparado para trabalhar com Eu ouvi uma cabeça é o André.  
**Filipe Zonatto Gusson:** O  
**Anderson Goncalves Alves:** Andre  
**André Nery:** é que é que a estrutura de CCB mãe não se relaciona com o cartão de crédito,  
**Filipe Zonatto Gusson:** banquinho.  
**André Nery:** é que a gente tá fazendo um rollout de CCB mãe junto com o cartão de crédito porque é necessário,  
**Anderson Goncalves Alves:** Bo.  
**André Nery:** mas a forma que estruturamos foi separados uma da outra. Parece que elas se casam, mas eles não se casam. São diferentes um do outro. Então a forma como foi estruturado com até ali em BSP Contracts BSP Contracts e banquinho foi foi não foi relacionado cartão de crédito. É isso, né,  
**Filipe Zonatto Gusson:** É,  
**André Nery:** Felipe?  
**Filipe Zonatto Gusson:** o banquinho não faz a mínima ideia que existe cartão de crédito, né? Pro banquinho. É, é um, na verdade, pro banquinho é até nem mãe e filho, né? É um top, são múltiplos topups de uma de uma application lá, de uma proposta que nunca vira contrato, né? Então, ã, tudo funciona mais ou menos como funcionava antes, né?  
   
 

### 00:44:49

   
**Filipe Zonatto Gusson:** A única questão que foi alterada é realmente a parte do do gravame, né? Ah, quem quem detém ali o gravan, né? No caso, a a CCP mãe e não mais as filhas,  
**Anderson Goncalves Alves:** Так.  
**Filipe Zonatto Gusson:** né? Agora, voltando à questão do banquinho sobre reestruturação, se quiser passar o tipo do top lá na T que tu viu que tava chumbado como como reestruturação, pode passar, né? fazer uma lógica lá para para mudar, mas no banquinho ele vai ter o mesmo comportamento, né, que teria para uma para um first low, né,  
**Anderson Goncalves Alves:** Ô Anderson, coloca aí,  
**Filipe Zonatto Gusson:** first  
**Anderson Goncalves Alves:** ó,  
**Eduardo Costa:** que é garantir que o processo manual de IK  
**Anderson Goncalves Alves:** He.  
**Eduardo Costa:** externo continue funcionando, né, e chegando, sei lá, só algo assim, né, porque talvez não vai precisar desenvolver, mas é bom, é, isso melhora bastante o nosso  
**Anderson Goncalves Alves:** É, mas assim, a gente ainda não tem  
**Eduardo Costa:** preocupação que é tem uma lista ali de, por exemplo, antes de chegar em alto, o contract tem uma lista,  
**Anderson Goncalves Alves:** uma  
**Eduardo Costa:** eu tô entend entendendo que é algo mais controlado e tangível, ou seja, o time tem uma ideia ali de fato do que tem que fazer e a princípio é um esforço que o time consegue fazer até o fim de Q2 contracts do lado de conto.  
   
 

### 00:46:16

   
**Eduardo Costa:** Boa. Aí alto a gente tem uma lista grande de atividades. E alto tem duas coisas, né?  
**Anderson Goncalves Alves:** coloquei aqui Eu esqueci que tem a autoesteira atual e tem a esteira, a nova esteira. Uhum. Que vai ficar pap. Sim. Então assim, teoricamente o que eu coloquei aqui é só o que a gente vai mexer para este atual. É, teria que ter até mais um quadro time lá de  
**Eduardo Costa:** quadro desse aí que é uma esteira nova, mas aí a esteira nova já não Yeah.  
**Anderson Goncalves Alves:** orquestração que vaiando isso. E aí, eh, a gente tem o perfil, tem alguém aqui de estruturação? Eu não estutoração não. De orquestração. Orquestração. Isso. Eu falei tô perdido nessa estrutura. Não, mas assim, do novo nova esteira continua o prazo que Q2.  
**Filipe Zonatto Gusson:** Так.  
**Anderson Goncalves Alves:** Já tá, ela já tá  
**Eduardo Costa:** já tá adaptando agora para ter a CCB mãe,  
**Anderson Goncalves Alves:** na  
**Eduardo Costa:** né? E aí depois disso tudo que entrar já entra nessa estrutura também.  
   
 

### 00:47:08

   
**Eduardo Costa:** Tá, tem a questão  
**Anderson Goncalves Alves:** pap. Então assim, a partir de junho, é assim,  
**Eduardo Costa:** do  
**Anderson Goncalves Alves:** último dia de junho, a gente vai sair com a esteira atual adaptada para perfis, não com CCB mãe e filha para tudo. Mas aí tem um nova esteira que quando eles trouxerem papo para lá também.  
**Eduardo Costa:** eu sei pertinho, mas quando eles trouxerem vai nascer na estrutura também.  
**Anderson Goncalves Alves:** quando eles trouxerem, porque teoricamente no dia seguinte a esteira, a esteira atual, a esteira nova já tem que tá apta a receber n então de q2, então adutivo vai na na Q2 é  
**Eduardo Costa:** É isso.  
**Anderson Goncalves Alves:** isso.  
**Eduardo Costa:** Não, mas ele tá falando que tem que ser liberou o fortilo hoje, tem que ir no  
**Anderson Goncalves Alves:** Seguinte,  
**Eduardo Costa:** dia  
**Anderson Goncalves Alves:** já é porque senão no final de junho a expansão a expansão  
**Eduardo Costa:** não é gradual não.  
**Anderson Goncalves Alves:** do long gradual,  
**Eduardo Costa:** Vai virar tudo de uma vez. เ  
**Anderson Goncalves Alves:** mas se um cliente pega o top no final de junho, ele já ele se ele sai com first low no final de junho, não é cartão, mas ele saiu com a estrutura de CCB mãe e filha, mas final de junho.  
   
 

### 00:48:16

   
**Anderson Goncalves Alves:** E aí se daqui a cinco dias ele quiser pegar um popup, como é que entrega popup em estruturação. Estruturação de orgração. Então tá certo. Então é certo. Então tá  
**Eduardo Costa:** Ah, então beleza.  
**Anderson Goncalves Alves:** certo.  
**Eduardo Costa:** Tem uma mudança, Ronaldo, né? Até junho a gente tem que entregar na nova o todos os clientes que estiverem passando  
**Anderson Goncalves Alves:** For alimentando o débito e que também vai ter estrutura de CCB mãe. E aí até até fim de Q2 também o time de reestruturação e restruturação vai tá com os perfis de topa. Só só só uma coisa. O que a gente fala de fim de Q2? O fim de Q2 é quando? Junho. Ah, então tá bom. E tá aí também porque parece que não é quem fala assim fim de Q2 eu já me perdi. Falou porque tá aí, né? E é muita coisa, mas é isso mesmo. Eu me perdi porque eu achei que já era tipo já também. Não entendi.  
   
 

### 00:49:08

   
**Anderson Goncalves Alves:** Acho que o único caminho crítico, só para fechar, é  
**Eduardo Costa:** Bom, a troca de data de vencimento,  
**Anderson Goncalves Alves:** o  
**Eduardo Costa:** que é uma estruturação, que isso em teoria deveria estar previsto até o final de Q2 também, mas ainda é um caminho crítico, a gente vai avaliar esforço, entender qual o tamanho dessa mudança lá. Entendi.  
**Anderson Goncalves Alves:** Mas isso tem que tá isso em portfólio hoje, mudança de data de de Mas tem originação também. Eu vi esse desejo em originação também. Hoje a gente tem uma geometria alta do ambiente que altera data deamento logo logo não tem esse do contrato dele. Como ele não escolhe a data, então ele já já quer trocar, já quer trocar. Hoje não tem aí a ideia que mesmo no arranc a gente possibilite a alteração da datacimento, mas só que na financeira atual. Eu não que tem gente com a mão levantada, só isso. Ah, não, não foi mal. Rapidinho. Fala aí, ô que acho que tem na fila agora.  
**André Nery:** Boa. Eh, sobre os pontos de alto, eu entendo que o que a gente não passou pela por ali pro BSP contract foi limitações de próprio  
   
 

### 00:50:05

   
**Anderson Goncalves Alves:** Andre  
**André Nery:** BSP contract, estão a garantidor IQ e tudo mais, porque isso não seria um problema de auto passar pro para best contracts, porque a gente já reage eventos da Lap ali se o a gestão da assinatura a gente já tem tudo desenvolvido. Então, seria isso. É, e sobre Topaploa, eu entendo que seria bom a gente até fasear o desenvolvimento, porque tentar desenvolver os dois ao mesmo tempo se tornar ele mais complexo. Então, a gente tenta fazer alto. Vou de first lowa integral de first lowa, vai ter que vai surgir casos em que first lowa vai tá na esteira atual no no fluxo antigo legado, né, do core e no fluxo de best contacts. E aí alguns desses vão conseguir fazer top e outros não para tentar entender enquanto a gente tá desenvolvendo top. Mas eu entendo que a gente tem que desenvolver dessa dessa maneira faseado e em conjunto com o BSP Contrax para permitir garantir dor, para permitir a a as questões do IQ e outros campos ali que a gente que a gente faz a gestão dentro do core para passar para BSP.  
**Anderson Goncalves Alves:** Mas eu tô entendendo que o que a gente já vai ter isso até final de junho, que o time de time de conta já vai trabalhar nisso, né, Henrique? Não, então teoricamente já tá tá teoricamente tá caminhando em conjunto e aí em teoria é é pouca coisa mesmo, André, que daí por exemplo exemplo ali que a busca na Lap para consultar o total de débitos e passar essa informação pra frente.  
   
 

### 00:51:34

   
**Anderson Goncalves Alves:** Então sim, eu não sei se auto já salva a quantidade de débitos na Lap. Acho que não, né?  
**André Nery:** na live. Acho não  
**Anderson Goncalves Alves:** A LAP não tem nem essa nem salvar salvar tem nem essa info.  
**Renata Dias Batista:** Оке.  
**André Nery:** sei.  
**Anderson Goncalves Alves:** Aind é uma discussão que o que o tá tá para para revisar aí que a gente tá falando pré. Eu mas  
**André Nery:** Então, mas aí eu entendo que enquanto não tiver desenvolvido em BSP Contract,  
**Anderson Goncalves Alves:** tá  
**André Nery:** a gente não auto não consegue, a gente não consegue liberar mais perfis ali para para passar pro BSP Contract.  
**Anderson Goncalves Alves:** não, aí não é BSP. Ô Candé, aí é na verdade assim, a arquitetura que a gente tá propondo é trafegar informações no processo através da low application.  
**André Nery:** Perfeito.  
**Anderson Goncalves Alves:** Então a gente precisa ter todas as informações mateadas ali na low application para que tanto a BU quanto o BSP Compra, tipo uma escrevendo, outra lendo, consiga trafegar suas informações. Acho que o ponto crucial é desses user cases mapear o que de fato tá faltando  
**Eduardo Costa:** a gente já criar essa estrutura  
**Anderson Goncalves Alves:** para e aí os times começarem a a desenvolver as aplicações para fazer isso.  
   
 

### 00:52:42

   
**André Nery:** Boa. Perfeito. E um outro ponto também é que hoje a gestão de templates fica do lado do core, né? E é e pelo que a gente tem desenvolvido, tá tudo do lado de BSP Conts. Então também transporou esses templates que temos de de aditivo, de reestruturação, de com garantidor, sem garantidor, de first low e tudo mais também para BSP.  
**Anderson Goncalves Alves:** Isso é da aí um pouquinho mais eh mapeou os pontos que onde você quer isso aqui é aí mesmo. alterações na LAP. Já já é um mapeamento que o Natã começou a desenhar ali do que a gente precisa que esteja na lap para flexib para possibilitar os perfis. Se eu vou colocar aqui aí, ô André, o que o que quando você diz que hoje o template vai ficar com contrax é o quê? Expliquem um pouco  
**André Nery:** É, hoje como é a estrutura de contracts?  
**Anderson Goncalves Alves:** melhor  
**André Nery:** Hoje contracts tem as os templates ali de primeira geração e de cartão de crédito e é ele que faz a gestão.  
**Anderson Goncalves Alves:** de alo.  
**Renata Dias Batista:** Ja.  
**André Nery:** No.  
**Anderson Goncalves Alves:** É que aí, ô Natã, você me ajuda aí pra nova API que a gente desenvolveu de contracts, que é a versão 3.0 lá, a gente mudou um pouco a estrutura.  
   
 

### 00:53:53

   
**Anderson Goncalves Alves:** Hoje a PU que vai ter que mandar o template já estruturado pra gente, tá? Aí, complementa aí, me ajuda aí. Vamos por partes ser mãe. Mas vai ter que ser assim, senão que fala aí, Nat. Tenho sete tipos  
**Natan Rodrigues De Oliveira:** Não é, era isso, era isso que eu ia comentar, né? Como com eh com a entrada desses novos perfis em contrix, a gente vai ter muitos templates para lidar aqui, né? Aí foi até uma sugestão do próprio Edu, do próprio Neri ali, eh, da gente permitir com que a BU, que os clientes criem esses templates em contracts. A gente vai retornar ao template ID e a BU que vai falar pro contracts quais templates estarão envolvidos naquela assinatura de contrato. Então, eh, fica sob responsabilidade da BU mandar o template da CCB mãe, mandar template de cartão de crédito, mandar template de CCB filhote, coisa desse tipo, entendeu? Isso já tá codificado, a gente já tem atualizado lá no creditas.dev, tá? Inclusive um ponto aqui que eu queria que é importante mencionar, é importante que vocês utilizem os nossos novos end points pra gente seguir ali o padrão eh e que que foi adaptado, tá?  
   
 

### 00:54:59

   
**Natan Rodrigues De Oliveira:** Cons.  
**Renata Dias Batista:** Чи  
**Marcelo Lucio Onofre Nogueira:** Pessoal, você se se eu entendi bem, eu posso estar falando deix abobrinha aqui, mas essa inserção de débitos no na Lap é algo estático para para ser livre tem snapshot? Porque eu tô perguntando isso? Eh, o que eu entendo de de débitos e que ele é ele é incremental por dia. Todo dia eu roda uma uma algo que o que que eu quero dizer com isso, né? O saldo devedor sempre ele é algo vivo, né? Então, todo dia ele tem uma atualização. Se o cliente tá tá com débito, ele tá cobrando juros, ele tá cobrando vários outros encargos ali e salvar um valor de saldo devedor de débito de que no na Lap não seria um risco não. A gente não tá pegando todo o saldo devedor. A ideia é usar LAAP como prox que ela vai ela vai em B os contratos ativos e e obt essa informação.  
**Anderson Goncalves Alves:** Eh, É,  
**Marcelo Lucio Onofre Nogueira:** Oh.  
**Anderson Goncalves Alves:** acho que isso acontece com todo tipo de operação, né? E aí o que eu ia comentar é que, Marcelo, hoje eh a galera tenta fazer essa coleta do total de débitos, que é um dado estático, é um valor,  
   
 

### 00:56:21

   
**Eduardo Costa:** na mão.  
**Anderson Goncalves Alves:** eles somam lá,  
**Eduardo Costa:** Manualmente na mão é f\*\*\*, né? So  
**Anderson Goncalves Alves:** tomam manualmente o valor de todos esses débitos, muda licenciamento IPVA e a dívida ativa, inclui lá no MDO. E aí esse dado ele tenta ser feito o mais próximo possível do da geração do contrato para que no momento que chegar no banquinho seja quitado esses débitos o mais atualizado possível do que tá vencido, tá? Então hoje é essa estrutura e aí é é uma boa pergunta, tá? se isso deve se manter, porque eu também fico repensando, porque daí o fluxo que eu que eu lembro lá no banquinho era como o analista do banquinho pega esse valor total de débitos, ele faz um double check lá na ZP, que é a fornecedora que consulta esses débitos para ver se teve alguma diferença nesse pequeno período e quita. Então se desse, eu não sei, né, é uma outra discussão, mas se isso ficasse só no banquinho mesmo, que é onde já acontece o processo, teoricamente não precisaria nem trafegar o que tá em alto para lá. Só que daí tem uma um problema que em alto hoje eu tenho que avisar o cliente que eu vou quitar esses débitos para ele ficar ciente que vai diminuir um pouquinho do que ele pediu, né?  
   
 

### 00:57:27

   
**Anderson Goncalves Alves:** Então acho que é por isso que até a gente já antecipa um pouco, sabe? É consulta.  
**Eduardo Costa:** Mas acho que tem esses use cases de negócio láo.  
**Anderson Goncalves Alves:** É, acho que reagindo a resposta pro Marcel de fato operação  
**Eduardo Costa:** é estático e vai ser recalculado  
**Anderson Goncalves Alves:** efetiva.  
**Eduardo Costa:** quando  
**Anderson Goncalves Alves:** Isso não vai como é hoje. Isso é,  
**Marcelo Lucio Onofre Nogueira:** Вот.  
**Anderson Goncalves Alves:** a gente vai ter que ver o  
**Eduardo Costa:** lá no período da lá na experiência da nova esteira, o momento exato que a gente vai ter os débitos, é ali junto com a proposta e aí a gente já exibe já com a mensagem dizendo que pode ter atualização de valores, né, dependendo se o cliente demorar algum tempo. para assinar e tudo mais. Esse negócio de débitos é novo, né? Porque tanto para fortow quanto top na nova experiência é algo que a gente ainda não desenhou. Como vai ser? Tem débito para a top que tem é multa. Tá com multa o top porque ele tá pedindo a boquitar lá a multa que ele tomou.  
**Anderson Goncalves Alves:** Vou dar um pouquinho. Mas assim, o que muito  
**Eduardo Costa:** A gente pergunta é dado que a gente não vai precisar mexer no gravame é só um aditivo.  
   
 

### 00:58:34

   
**Eduardo Costa:** A gente realmente precisa que tá essa multa? precisa pagar hoje. Eu sei que precisa, mas não sei se vocês sabem tipo motivo disso, se é algo negociável, porque cara, é assumir o risco hoje. É porque acho que isso é até um asterisco aí, porque assim, dado o tanto de coisa que tem para fazer, se a gente chegar e falar assim, pode ser algo negociável desde que negócio cumpre, sei lá, passar algum período sem a questão de débitos, né? Pap, é, tá. Hoje é igual que eu falei,  
**Anderson Goncalves Alves:** Hoje isso só acontece de quitar o débito,  
**Eduardo Costa:** tipo,  
**Anderson Goncalves Alves:** porque a gente quer garantir que esse cliente também não vai  
**Eduardo Costa:** fica devendo de pagar eu sim,  
**Anderson Goncalves Alves:** ficar a gente atingir risco e  
**Eduardo Costa:** entendeu? É tipo isso, é uma estratégia de negócio lá  
**Anderson Goncalves Alves:** formalização para garantir  
**Eduardo Costa:** de eu vou tá quitando o que ele já tá devendo lá e ele vai pagar só o que ele precisa pagar agora, que é o o contrato que ele tem agora, né, de de crédito. É uma estratégia deles, mas eu acho que dá para negociar, tá? fazer se tiver com uma multa muito alta desviar e mandar para outro fluxo. É, tem que pensar algo assim.  
   
 

### 00:59:39

   
**Eduardo Costa:** AP a gente tem porque na Nova Esteira, na Nova Esteira para Top é o sei lá, talvez o que tô mais preocupado essa questão dos débitos, porque é algo hoje que a gente ainda não definiu como vai ser na nova esteira, tem que ver certinho. Então eu talvez é um, sei lá, é um ponto que dependendo a gente pode conversar com o pessoal de negócios e avaliar, porque teve até um conversa esses dias, né, que o pessoal falou: "Ah, todo mundo quer top e não está devendo, a gente tem que tá tratar como perfil ouro, então tratar com o máximo de isenções e simplificação possível". Então, acho que pode ser um assunto que a gente pode questionar o pessoal. O desembolso, tá condicionado a liquidação daqu? Bolso.  
**Anderson Goncalves Alves:** Quando é  
**Renata Dias Batista:** Так.  
**Anderson Goncalves Alves:** reestruturação,  
**Eduardo Costa:** É isso. Eu tô ficando doido. Quando é reestruturação, quando é aditivo,  
**Anderson Goncalves Alves:** preciso que tá o aí é o só é isso.  
**Eduardo Costa:** não,  
**Anderson Goncalves Alves:** Não sei se  
**Eduardo Costa:** você paga é negociação.  
**Anderson Goncalves Alves:** refluturação.  
**Eduardo Costa:** Negociação avançada, né? Porque ele mata o contrato antigo e gera novoí o adivação.  
   
 

### 01:00:50

   
**Eduardo Costa:** Aí é só, aí você faz o desembolso só. dessa estrutura nova de CCB mãe, porque daí eu não vou precisar vincular  
**Anderson Goncalves Alves:** O gravamento da mãe, certo? E aí o aditivo é só é ele faz o desembolso,  
**Eduardo Costa:** o  
**Anderson Goncalves Alves:** ele não espera liquidar o boleto. Criou a ordem de pagamento tudo, aí ele já faz desembolso. É, no caso de benefícios aí quando faz aquele é para refinciamento,  
**Eduardo Costa:** alto. Não,  
**Anderson Goncalves Alves:** mas para ele criou lá o a ordem de pagamento do boleto,  
**Eduardo Costa:** ele  
**Anderson Goncalves Alves:** aí ele já faz o desembolso. Isso já é um risco que a gente assume.  
**Eduardo Costa:** de não liquidar o IK e de bolsar. É porque a liquidação fica é nossa, né? A gente e aí o clienteão do cliente  
**Anderson Goncalves Alves:** quiser fazer hoje quando ele reestrutura,  
**Eduardo Costa:** do cliente porque com dele ele pode pedir um pouquinho  
**Anderson Goncalves Alves:** ele não ele deixa de comprometer tanto a renda do papel. Uhum.  
**Eduardo Costa:** mais ainda comprometida que a operação principal e a  
**Anderson Goncalves Alves:** Quando ele quer um aditivo, ele já tá com uma  
   
 

### 01:01:51

   
**Eduardo Costa:** nova não pode pedir tanto quanto  
**Anderson Goncalves Alves:** poderia é mais ou menos isso que é aditivo.  
**Eduardo Costa:** ele  
**Anderson Goncalves Alves:** Acho que não tem o qu, né? É oativo, né?  
**Eduardo Costa:** pro aditivo não tem que é nosso, né? fazer uma linha porque esse externo é oativo.  
**Anderson Goncalves Alves:** Comprar até um  
**Eduardo Costa:** É isso.  
**Anderson Goncalves Alves:** Mas vamos lá, gente, né? Depois tem que ir de qualquer outra coisa aí, né?  
**Eduardo Costa:** Sim, sim, sim. Isso. Eu acho que uma coisa que só  
**Anderson Goncalves Alves:** a gente precisa ver, acho que tem bastante pontos que a gente precisa ainda acertar,  
**Eduardo Costa:** M.  
**Anderson Goncalves Alves:** mas eu acho que é entender ali o tamanho do da complexidade, né? Então a gente tem entendeu que banquinho a gente não precisa, a princípio desenvolver, só precisar garantir eh que o processo manual de Q externo continue funcionando. Então eu acho que esse esse é um uma preocupação menor que a gente tem. Contrats. A gente tem cinco itens aqui que já foi feito spike pelo time de contrats. E eu tô vendo aqui que eu acho que a maior dificuldade que a gente tem aqui, ou seja, o a acho que não só a maior complexidade, mas o maior esforço que a gente tem aqui é na esteira atual, que é para ajustar todos esses pontos que a gente tem aqui.  
   
 

### 01:02:58

   
**Anderson Goncalves Alves:** Tem mais alguma coisa que a gente vê de coisas para ajustar? Lembrando que a gente tem também que essa essas alterações que a gente tá falando, tanto aqui em Contes quanto aqui na parte da estera atual mapeada em auto equity, tem que tá aderente, por exemplo, a esses casos de uso que o pessoal de produto mapeou também, tá? Depois cria  
**Eduardo Costa:** um grupo ali novo de reestruturação, que é justamente ente o topup na estira nova, aí a gente só preenche de fato tudo que a gente tem que atender ali, tá? Aqui dentro do é que eu acho que esse é uma mudança menor porque já é um time que já está trabalhando nisso, né? E o foco da entrega gera esse. A única coisa que muda é que talvez vai ter que contemplar alguns perfis adicionais, como caso de débito e coisas assim, mas aí depois você compartilha e a gente preenche também junto para É.  
**Marcelo Lucio Onofre Nogueira:** Mas, ô Ed, mas isso aí a gente tá vai ficar focado assim para júor, mas é em cima do aditivo, né?  
**Eduardo Costa:** Caminho  
**Marcelo Lucio Onofre Nogueira:** Ocho que muda um pouquinho da reestruturação quando ele é quando ele é o é financiamento acho que  
**Eduardo Costa:** crítico.  
**Marcelo Lucio Onofre Nogueira:** são dois tipos de débito, né?  
   
 

### 01:04:07

   
**Marcelo Lucio Onofre Nogueira:** Tem o débito do cliente com multa detran, algo do tipo, e tem os os contratos, o contrato anterior, né? E se ele tá em débito também com contrato anterior. Eh,  
**Eduardo Costa:** Tá.  
**Marcelo Lucio Onofre Nogueira:** e no aditivo a gente já entendeu que beleza, não precisa a gente ver o o déficito dele do contrato anterior, do contrato ativo, porque vai criar vai criar um novo. Aí, gente, olha só, esses débitos muda um pouquinho cenário, tá? É isso, né?  
**Anderson Goncalves Alves:** É, eu não entendi o olhar débito agora não. Não,  
**Eduardo Costa:** Top, o top em estruturação tá condicionado à expansão em em autoca. os perfis que entrarem com força lua no arranque de CCB mã é o que a gente tem que atender. É isso aí. Em reestruturação, tem que estar muito alinhado quais são os cases que vão entrar à medida que a implementação for feita. É, o que tem aqui  
**Anderson Goncalves Alves:** Essas daqui o que entra, o que não entra,  
**Eduardo Costa:** são esse  
**Anderson Goncalves Alves:** basicamente é o que tá aqui, é alinhada alta e substantivo.  
   
 

### 01:05:06

   
**Eduardo Costa:** time tudo vai entrar em T2, né? Era tudo até o final de junho. Só esse o time de reestruturação não estava contemplando o cenário com garantidor. Aí agora vai ter que considerar. Sim. Aí tem cenário simplificado de multa, de débito também não tava no previsto. Aí tem algumas pequenas diferenças, já é um time que tava trabalhando para isso, mas tem pequenas diferenças assim de aumento do escopo. É, eu tem um us case também, né,  
**Anderson Goncalves Alves:** é que é o do F divergente,  
**Eduardo Costa:** André?  
**Anderson Goncalves Alves:** né? Esse daí é por fora também hoje, né? E teria que ser assim também.  
**Eduardo Costa:** Quando  
**Anderson Goncalves Alves:** Interesse de licenciamento do cliente é diferente do endereço atual que ele tá. Ave Maria. E aí esse daí dá para ir por fora também. Eu acho que se a gente for fazer com na estrela atual, dá para ir por fora também.  
**Eduardo Costa:** Você sabe  
**Anderson Goncalves Alves:** levantar muito esforço. Eu eu peguei aqui o Mas é tipo assim diferente do licenciamento do carro, eles perguntam pro cliente atualizar o endereço. Mas ele chegou de falar de falar assim, tipo, ah, duas semanas, três semanas, duas semanas, três semanas já é o fim de é junho.  
   
 

### 01:06:12

   
**Eduardo Costa:** E quando ele é só fechar o Yeah.  
**Anderson Goncalves Alves:** Malvar tá aí ainda. Ah, mas o Renato acho que tá na fala aí, Renato. É um contorno porque eu falaram que tem alguma treta para subir o gravame nesse caso. Tem, tem sim. Quando ele tá com um claramente diferente e aí é feita alguma coisa lá no banquinho. Aí eu não lembro o que que é, mas é alguma coisa. Nossa, é muita coisa, né, mano? Acho que o eu falei Renato, falei que tava só re, eu achei que era Renato Renan comentar alguma coisa.  
**Renan Santos:** Boa. Eu tava esperando só ali porque eh para quem tá remoto aqui se as conversas a gente escuta tudo. Não sei quando que terminaram não. Eh, fiquei na dúvida da questão do garantidor que o Du falou, né? Vocês estão falando de reestruturação na esteira nova, tem que considerar garantidor porque pode vir um lead com garantidor da esteira antiga solicitando top. Esse é o ponto de aceitar garantidor, né? ou débito ou IQ ou qualquer outra coisa ali, porque na lead criado na esteira nova, a gente realmente não vai ter garantidor agora, tá?  
   
 

### 01:07:14

   
**Renan Santos:** Não tá não tá no no backlog para Q2, talvez final de Q3 a gente tenha garantidor, débito e Q,  
**Anderson Goncalves Alves:** É que o que pode acontecer é essa  
**Renan Santos:** tá?  
**Eduardo Costa:** lá, no fim de junho,  
**Marcelo Lucio Onofre Nogueira:** Sì.  
**Eduardo Costa:** na esteira antiga, teve um contrato com garantidor que gerou CCB Mãe e aí sei lá, se em 15 dias esse contrato quiser um top, como ele já está na CCB mãe, ele tem como ele vai ter que rodar na esteira nova. Então essa esteira nova de top a partir de CCB mãe vai ter que saber tratar o caso do garantidor  
**Marcelo Lucio Onofre Nogueira:** ão  
**Renan Santos:** Boa.  
**Eduardo Costa:** também.  
**Renan Santos:** Mas no caso de top é só contrato, né? Você não tem que pegar dados de garantidor nem nada, só a questão da preocupação do contrato poder gerar,  
**Eduardo Costa:** Isso é porque a gente é,  
**Renan Santos:** tipo, a não ser que tem edição de dado, né? Que é o problema. Eu não sei como é que funciona  
**Eduardo Costa:** eu tenho que pegar asura, né, Ren também, né?  
**Renan Santos:** hoje.  
**Anderson Goncalves Alves:** pouca.  
**Eduardo Costa:** Mas aí é coisa tu mesmo.  
**Anderson Goncalves Alves:** pouca. É, o que muda é mais a experiência de contrato.  
   
 

### 01:08:04

   
**Renan Santos:** É, mas o problema é talvez edição de edição de dados,  
**Eduardo Costa:** É,  
**Renan Santos:** tá? Eu não sei se hoje a gente permite editar dado de garantidor quando faz topup, tá? Mas se o garantidor tiver um e-mail diferente,  
**Renata Dias Batista:** Что?  
**Renan Santos:** um ele não dado financeiro não faz diferença que o dinheiro cai pro solicitante, né? Mas é e-mail, endereço, sei lá, se alguma coisa fizer diferença ali, se tiver quer digitar, a experiência não tem opção de editar ainda, não teria no final de junho, tá? a não ser que vocês eh criassem essa essa feature ou a gente simplesmente não permite a edição do garantidor e  
**Eduardo Costa:** Então,  
**Renan Santos:** danente  
**André Nery:** Hoje não permite do garantidor na experiência.  
**Eduardo Costa:** Así.  
**André Nery:** A gente só pergunta do do solicitante.  
**Renata Dias Batista:** St.  
**Renan Santos:** mesmo. Ah, então menos  
**André Nery:** Mas aí como é mas aí tipo se tem algo que alterar dados do garantidor,  
**Renan Santos:** bom.  
**Marcelo Lucio Onofre Nogueira:** Kom.  
**André Nery:** tipo assinatura de contrato,  
**Renan Santos:** É,  
**André Nery:** porque ele precisa assinar aí é aí tem que mudar o e-mail efeito da ficha do MDO.  
**Renan Santos:** pode ser que tenha email.  
**André Nery:** M.  
   
 

### 01:08:52

   
**Renan Santos:** Isso. Só acho que essa é a preocupação.  
**Anderson Goncalves Alves:** Eh,  
**Eduardo Costa:** E esse que vai ser uma dificuldade, porque quando a gente fala, tá falando de esteira nova, a esteira nova fortilo não necessariamente vai ter que atingir tantos cenários até o fim de junho, né? Agora na esteira nova Top vai ter que considerar mais cenários, talvez edição de dados, né? garantidor, entre outras coisas. Então, é isso que foi uma novidade que a gente vai tem que considerar  
**Renata Dias Batista:** Что?  
**Eduardo Costa:** aqui no, no esforço do time de reestruturação para isso. Yes.  
**Marcelo Lucio Onofre Nogueira:** No, no final das contas a gente vai precisar fazer o Desculpa, Henrique, eu te atravessei aí. Pode falar, cara.  
**Anderson Goncalves Alves:** Não,  
**Marcelo Lucio Onofre Nogueira:** Desculpa.  
**Anderson Goncalves Alves:** acho que ficou com a mão levantada, né? Fazendo comentário.  
**Marcelo Lucio Onofre Nogueira:** Ah,  
**Anderson Goncalves Alves:** Ah,  
**Marcelo Lucio Onofre Nogueira:** boa.  
**Anderson Goncalves Alves:** tá.  
**Marcelo Lucio Onofre Nogueira:** Eh, no final das contas, a gente vai ter que tratar os dois tipos de topato, né?  
**Anderson Goncalves Alves:** Угу.  
**Marcelo Lucio Onofre Nogueira:** Porque se o cliente entrou na esteira de for low, como você falou, Edu, e ele entrou na na estrutura CCB Mine, quando o cliente voltar, quiser um top, ele pode pegar tampa auditivo quuração, né?  
   
 

### 01:10:02

   
**Marcelo Lucio Onofre Nogueira:** Ele tá travado entrar numa nova estrutura, porque ele vai ter um perfil ouro, ele vai est associado a um CCD mãe, a gente não pode direcionar ele para nenhum dos dois topups, a gente pode direcionar ele paraa  
**Anderson Goncalves Alves:** Sim,  
**Marcelo Lucio Onofre Nogueira:** estratiga.  
**Anderson Goncalves Alves:** a este  
**Eduardo Costa:** não vai saber fazer top a partir de uma CCB mãe.  
**Marcelo Lucio Onofre Nogueira:** p\*\*\*\*,  
**Anderson Goncalves Alves:** antigo.  
**Marcelo Lucio Onofre Nogueira:** então a gente também precisa ou travar isso ou deixar bem claro que só vai poder pegar aditivo, porque senão a gente vai, a gente vai fazer du dois vai ser dois scopes em um pra gente entregar em junho. Acho que aí a gente tem que decidir ver que a gente vai fazer, vai atacar, porque a gente começou com reestruturação e depois mudou para auditivo. Agora a gente tá olhando muito focado pro aditivo, mas aí pode pode ter os dois.  
**Eduardo Costa:** Você  
**Marcelo Lucio Onofre Nogueira:** Então acho que a gente precisa definir só os coo aqui para não ficar muita coisa.  
**Eduardo Costa:** falou que que teria um outro caminho para esse cliente entrar no arranjo do CCB mãe sem ser um fortil na esteira de alta. Assim, o o forchilon no na esteira de alto, ele já vai nascer com CCB mãe, arran CCB mãe, beleza?  
   
 

### 01:11:10

   
**Eduardo Costa:** Esse cara precisa necessariamente ter opção do top ou a troca da data de vencimento na esteira nova, mas pro cara que tá no arrano, ele não tem outro gatilho para entrar no rang do CCB. Mãe, ainda tem,  
**Marcelo Lucio Onofre Nogueira:** Não,  
**Eduardo Costa:** mas  
**Marcelo Lucio Onofre Nogueira:** não, não. Mas é cenário queor falou de 15 dias depois, sabe?  
**Eduardo Costa:** aí,  
**Marcelo Lucio Onofre Nogueira:** 15 dias depois o cliente quer pegar logo  
**Anderson Goncalves Alves:** Mas então, mas uma coisa também que acho que isso é um ponto importante também que a gente foi que foi discutido,  
**Marcelo Lucio Onofre Nogueira:** mais.  
**Anderson Goncalves Alves:** a Gabi tirou isso do escopo, ela falou para não pensar nisso.  
**Eduardo Costa:** isso. O qu?  
**Anderson Goncalves Alves:** clientes que tiverem na versão antiga de CCBs, ou seja, que não estão com a estrutura de CCB mãe, se ele vir pegar um top ou fazer uma reestruturação, mantém a estrutura como ele tem hoje. Isso aí. Agora, se ele tiver na estrutura de CCB mãe e pegar um top, ele mantém no mantém no top. Ele só estará na estrutura de  
**Eduardo Costa:** Mas se ele fizer um foxiloto pela nova esteira de alta,  
**Anderson Goncalves Alves:** CB.  
   
 

### 01:11:59

   
**Eduardo Costa:** né? Pela antiga esteira do Ah, pela antiga também. Isso aqui aí esses pontos. Ah, que é entrar por cont  
**Anderson Goncalves Alves:** de junho você fez um ftilidor fora do CCB mãe. Você vai pegar um top depois e você segue  
**Eduardo Costa:** ligado?  
**Anderson Goncalves Alves:** nesse  
**Eduardo Costa:** Isso. As mudanças encontram acho que não  
**Renata Dias Batista:** M.  
**Anderson Goncalves Alves:** que ficou faltou perguntar pro Malvar se ele já tinha feito algum, se ele tinha, ele acabou saindo, mas se ele tinha pensado num esforço disso, né? Tipo, quanto tempo que ele tinha pensado, quando ele fez isso, que que levaria para desenvolver tudo isso, né? No começo da reunião.  
**Eduardo Costa:** Conversei com ele pelo Slack e ele me mandou uns documentos. Ele disse que ele junto com o André fizeram análise, viram essas documentações, mas que eles não fizeram medição de esforço ainda.  
**Anderson Goncalves Alves:** Ah.  
**André Nery:** Isso foi isso mesmo. É tanto que eu te mandei um outro documento, Anderson, que a gente trabalhou ali faseado do que poderia a gente fazer o rollout para BSP Conflexs, mas são ali acho que são mais cinco fases do que de serem feitos, mas não medimos o esforço mesmo.  
   
 

### 01:13:04

   
**Anderson Goncalves Alves:** É, eu ia sugerir uma coisa aqui que acho que comentaram na nas agendas dessa semana, né?  
**Eduardo Costa:** a gente teria um target e o nosso  
**Anderson Goncalves Alves:** tá não tão claro.  
**Eduardo Costa:** escopo,  
**Anderson Goncalves Alves:** É a ideia o que eu  
**Eduardo Costa:** eu ia sugerir é tentar trazer pessoas com conhecimento dos times do que a gente  
**Anderson Goncalves Alves:** dos processos e já pensar na estrutura.  
**Eduardo Costa:** vai precisar de esforço com base nisso.  
**Renata Dias Batista:** M.  
**Anderson Goncalves Alves:** É, mas as pessoas estão aqui, ó. Isso que eu ia falar, mas as pessoas estão aqui não, talvez só o Malv saiu  
**Eduardo Costa:** aí, mas acho que a maior dúvida de auto de incerteza,  
**Anderson Goncalves Alves:** ali.  
**Eduardo Costa:** né? É, a poucas pessoas ali, porque a gente tinha dúvida do tamanho geral.  
**Anderson Goncalves Alves:** Então assim, coisas, por exemplo, que a gente já matou banquinho, a gente já viu que o escopo é menor. Contra, a gente já viu que o escopo não é tão crítico. Esteira atual, a nova esteira já é algo que já tava previsto dentro de Q2 e vai seguir assim. Então a gente teoricamente já tava planejado, mas o o que tá mais crítico aqui é são as as alterações que a gente precisa fazer na esteira atual, que a gente viu que não sabe  
   
 

### 01:14:08

   
**Eduardo Costa:** Tá. Quantas pessoas vão ter que estar dedicadas na esteira atual de alta?  
**Anderson Goncalves Alves:** se eu falei,  
**Eduardo Costa:** Aí vai depender do tamanho do esforço.  
**Anderson Goncalves Alves:** se a gente tivesse, a gente fala assim: "Pô, isso aqui é um trabalho para duas pessoas para sei lá, três semanas, mas eu acho que a gente não vai conseguirrificar para saber quantas pessoas a gente consegue. É, então esse é um chute então é difícil. O que eu ia comentar que no aí o Ronaldo me corrige, mas no time de core ali do da arquitetura a gente tem eh não sei qu certo, mas poderia também ajudar nessa parte, né, com conhecimento na na estrutura. É dali quem conhece um pouco desse processo é o pode ser o Vinícius.  
**Eduardo Costa:** O Fini já trabalhou, trabalhou nesse tema e ele tava com a gente na na migração de conflicts, o V e o Gus. Eu também. Você também mim não, pô. Yeah.  
**Anderson Goncalves Alves:** O que a gente pode fazer assim, qual que era o planejado? A gente teve três sessões, amanhã a gente teria que fazer uma quarta para tentar, é, assim, plitear um planejamento de times, né, estruturas. a gente traz eh só para falar da esteira de auto junto com a Gabi, junto com, enfim, fala: "Ó, nosso problema maior é isso aqui. Ponto,  
   
 

### 01:15:28

   
**Anderson Goncalves Alves:** o resto a gente já entendeu, esse é o ponto. E aí a gente vê, a gente pede ajuda de pessoas que já mexeram para tentar ter uma ideia de grandeza, né? E falar assim, ó, a gente precisa de duas, três, quatro". Mas só trazendo ponto, eh, SP contract, a gente precisa ter o esforço também para alterar a plataforma Low application. Acho que isso é de responsabilidade de quem? do do componente que vai precisar da informação.  
**André Nery:** M.  
**Eduardo Costa:** Se eu tiver falando bestecer, aí você me corrige, mas a gente adotou como premissa que essa essas informações já estariam na na low application e nós mapamos o esforço do nosso lado, baseado nas no que a gente precisa já estar na low application, a gente vai fazer fazer eh eh esses pontos para atender. A gente já tem mapeado tudo que precisa. Tem tem mapeado os parâmetros no card lá do Spike. Acabou de copiar ele já.  
**Anderson Goncalves Alves:** que puxar via orchestration para fazer André  
**André Nery:** Opa. Eh,  
**Eduardo Costa:** M.  
**André Nery:** só para só para apontar um pouquinho do lado de alto, eh, o, acho que a única trava assim que a gente tem é quando BSP vai receber esses novos campos, porque eu acho que a gente consegue passar para pra BSP, mas se ele aceita esses novos tipos e tudo mais.  
   
 

### 01:17:04

   
**André Nery:** Porque se a gente definir um contrato de como BSP Conflex aceita e aqui do nosso lado, do lado de alta a gente desenvolver para integrar com com a API de BSP Conflex, eu vejo que de alto não teria tanta complexidade.  
**Anderson Goncalves Alves:** A gente tem que pensar em plataforma já para reaproveitar isso na nova esteira.  
**André Nery:** Uhum.  
**Anderson Goncalves Alves:** Então a ideia é a gente fazer na application de f é a gente recebe isso  
**André Nery:** Sim.  
**Eduardo Costa:** da lápide. Então,  
**Anderson Goncalves Alves:** através vocês popularam essas informações que são  
**Eduardo Costa:** uma vez que você na  
**Anderson Goncalves Alves:** requisitosar  
**Eduardo Costa:** lapsa a dentro ali de BSP contra já vai ficar transparente para esteira nova.  
**Anderson Goncalves Alves:** essas informações e isso também entendeu que tem  
**Eduardo Costa:** Mas só de  
**Anderson Goncalves Alves:** um alguém vai fazer na alguém precisa mexer na no application mas aí a  
**Eduardo Costa:** novo,  
**Anderson Goncalves Alves:** gente tinha falado que seria a orquestração.  
**Eduardo Costa:** configuração que ia fazer. Então talvez tenha um time a mais  
**Anderson Goncalves Alves:** Desculpa,  
**Eduardo Costa:** aí.  
**Anderson Goncalves Alves:** eu entendi. Não sei. Então, o problema é quem que então? Mas que que time é esse?  
   
 

### 01:18:05

   
**Anderson Goncalves Alves:** Eu tinha entendido que é nova  
**Renan Santos:** É o meu,  
**Eduardo Costa:** Não,  
**Anderson Goncalves Alves:** estante  
**Renan Santos:** é o meu time aqui,  
**Eduardo Costa:** não.  
**Renan Santos:** tá? Eh, cara, não tá não tava previsto,  
**Anderson Goncalves Alves:** é porque é porque na minha cabeça tem três,  
**Renan Santos:** tá?  
**Anderson Goncalves Alves:** a gente tem três times. Aí quando a gente tá falando de um quarto aí buga, né?  
**Renan Santos:** É só para explicar aqui. Então, tá, a gente tem core components, uma divisão de squads aqui, tá? A gente tem eh orquestração, implantação, thrust e contracts. O Henrique e o Gui ali eles estão em contract, tá? Eh, implantação, orquestração, tão comigo aqui. São duas squats separadas. A gente não tava prevendo nenhuma alteração, tá, relacionada a CCB mãe no nosso backlog aqui. Não que a gente não possa apoiar, tá? Mas não tava previsto. Então, se vocês estava esperando receber algo que orquestração geraria na Lap, não tava previsto aqui, tá? Eh, para autoestir atual. Quem cuida hoje de autoestir atual é o time de Auto Cateleó BU ali que é o Malvar, que aqui na agenda tinha tinha algumas outras pessoas aqui que não estão agora, mas estavam na agenda aqui, tá?  
   
 

### 01:19:06

   
**Renan Santos:** Mas é basicamente uma var ali, acho que o o o ponto focal ali,  
**Anderson Goncalves Alves:** Mas o ponto é campos novos na low application,  
**Renata Dias Batista:** Что?  
**Renan Santos:** né?  
**Anderson Goncalves Alves:** tá? Para essa necessidade aqui não é muito orquestrador, mas é low application.  
**Renan Santos:** É o o L application é um componente que o time responsável é o time de orquestrador também, tá? É orquestrator de lap, tá? Então ele é orquestrador e low application, ele é responsável ali,  
**Anderson Goncalves Alves:** Sì.  
**Renan Santos:** mas não significa que a gente tenha, a gente seja um único time, tá, que mexe na Lápis. a gente meio que só eh organiza ali para poder aprovar, para poder direcionar. Se outro time quiser criar, como o cartões já fez ali, a gente só acompanha eh viace, tá?  
**Eduardo Costa:** Так. Yeah.  
**Renan Santos:** Por que que eu tô falando que a gente não tem backlog aqui no nosso backlog e e até sobre a questão da  
**Anderson Goncalves Alves:** อ  
**Renan Santos:** gente emprestar um débit, tá? Que vocês comentaram aí do Vinícius, o Gustavo que tem contexto, são daqui também do time. Eh, quem que a gente tem aqui com o contexto de alto, tá?  
   
 

### 01:20:00

   
**Renan Santos:** Marcelinho,  
**Renata Dias Batista:** Ja.  
**Renan Santos:** Gustavo e Vini. O Marcelinho tá de férias, Gustavo entra de férias segunda-feira,  
**Anderson Goncalves Alves:** colocar aqui.  
**Renan Santos:** acho que a gente teria só o Vini aqui, tá disponível para dar esse apoio, só que sem o Vini a gente ficaria sem dev backend por um tempo aqui.  
**Anderson Goncalves Alves:** Eu  
**Renan Santos:** Então a gente teria que rever, sei lá, alguma demanda nossa aqui para que tem que ser pausada pra gente poder dar esse apoio, tá? Seja em relação a Lap, seja em relação a auto lá, tá? Para apoio de alto. Então,  
**Anderson Goncalves Alves:** i de contar com V mais para dúvidas,  
**Renan Santos:** desculpa.  
**Eduardo Costa:** Tá,  
**Anderson Goncalves Alves:** tá?  
**Eduardo Costa:** senão a gente fica mais que fique desesperador aqui.  
**Anderson Goncalves Alves:** Menos eu ia fazer de outra  
**Renan Santos:** Onde  
**Eduardo Costa:** Aí a gente se desdobra.  
**Anderson Goncalves Alves:** pergunta. O quão daria para encaixar isso lá? O quê?  
**Renan Santos:** é lá,  
**Anderson Goncalves Alves:** Ah, no no teu time do no time do Renan que ele falou que ele falou que não tava previsto no roadmap,  
**Renan Santos:** cara?  
   
 

### 01:20:45

   
**Anderson Goncalves Alves:** mas o quão seria factível encaixar isso dentro do do do time? Achar o  
**Renan Santos:** A gente não tá, a gente não tinha previsto ter nada relacionado à CCB mãe,  
**Eduardo Costa:** Ja.  
**Anderson Goncalves Alves:** quê?  
**Renan Santos:** né? Então a gente não tem o contexto ainda. Não sei exatamente o que que precisa ser feito, mas é discutível, tá? A gente pode pegar o que que é a demanda aí que que precisa ser feita, a gente traz para discussão aqui para ver se cabe ou não cabe, como é que a gente faz para encaixar.  
**Eduardo Costa:** M.  
**Anderson Goncalves Alves:** Aí  
**Renan Santos:** Eu entendi que não é algo complexo, tá?  
**Anderson Goncalves Alves:** você  
**Renan Santos:** A questão da LAP, da alteração da LP, não parece ser algo complexo?  
**Anderson Goncalves Alves:** tá compartilhando? Eu não sei você. Essa tela tá compartilhada no me também porque ali parece ter uma lista do que precis ser mudado na tela compartilation. Eh, alteração em necessárias para DP porque tô vendo daqui, tá? Para ponto só, só pra gente, só pra gente não perder estatual. E é só para não perder. Porque é o que eu tô mapeando.  
   
 

### 01:21:59

   
**Anderson Goncalves Alves:** Então a gente tem assim, a gente vai ter uma frente de auto equ, a gente vai ter uma uma frente de contracts, a de banking só tem uma validação para fazer, mas a gente tem uma parte de low application, entendeu?  
**Renan Santos:** Mas a gente sabe o que que é essa parte,  
**Anderson Goncalves Alves:** Vai ter uma parte adicionar  
**Renan Santos:** o que que é o ajuste já ou ainda tá em  
**Renata Dias Batista:** Что?  
**Renan Santos:** aberto?  
**Anderson Goncalves Alves:** débitos,  
**Natan Rodrigues De Oliveira:** Eu posso eu  
**Anderson Goncalves Alves:** né? Não sei se a lista tá exaustivo aqui.  
**Eduardo Costa:** F.  
**Natan Rodrigues De Oliveira:** posso ajudar com isso,  
**Anderson Goncalves Alves:** Tá.  
**Natan Rodrigues De Oliveira:** pessoal. Eh, tem uma discussion aberta que é basicamente implementar essa discussion também a gente saber qual que é o operation type. A gente precisa entender se é first low, se é topup, se é aditivo, coisa desse tipo, tá? São essas duas informações.  
**Renan Santos:** O operation Type, Edu, vocês estavam planejando inserir já na Lap lá, já foi feito ou ainda tá em discussão ou também ficaria aqui no escopo criar? Eu não sei se hoje já foi feito,  
**Anderson Goncalves Alves:** já foi feito,  
   
 

### 01:22:50

   
**Renan Santos:** né? Então type já tem na  
**Anderson Goncalves Alves:** já existe  
**Renan Santos:** lápis.  
**Eduardo Costa:** estrutura e acho que é só ver se precisa replicar ou usar em algum fluxo, mas assim já existe lá um algo a ser seguido jáonde a gente consegue saber se é forestil, se é reestruturação, se é um top do tipo A ou B. Então a gente mapeou esse cenário, sim. Так.  
**Anderson Goncalves Alves:** Mas aí são duas tarefas, então, né? Uma é preparar a lap para receber essas informações, que aí eu tô entendendo que é só o discion que o Natan comentou. E a outra é você é fazer é popular as informações na LAP para cont isso. Boa. Isso. Tá bom. Vou o seguinte, eh, só me passa depois. Eu sempre confundo o nome dele. Ronaldo. Eu sempre chamo lembra? Eu sempre confundo o nome dele. Chamava de Renato, né? Ô, Ronaldo, passa para mim só o nome então da das pessoas que você falou que tem conhecimento de core paraa gente poder adicionar amanhã, tá?  
   
 

### 01:23:51

   
**Anderson Goncalves Alves:** Vamos lá. Eh, vai ser, não pode passar depois, vai ser depois depois. Não tem problema. Acho que é produtivo tem uma  
**Eduardo Costa:** com as pessoas de forma síncrona,  
**Anderson Goncalves Alves:** agenda.  
**Eduardo Costa:** tipo para avaliar o esforço assim, assíncrona.  
**Anderson Goncalves Alves:** Tipá,  
**Eduardo Costa:** síncrona deves para tentar saber o esforço que vai expandendo todos os deves,  
**Anderson Goncalves Alves:** vamos trazer todos chaves.  
**Eduardo Costa:** não. Só foi  
**Anderson Goncalves Alves:** É só para falar de de autoet.  
**Eduardo Costa:** só,  
**Anderson Goncalves Alves:** É, aí não precisaria, por exemplo, já não precisaria, teoricamente não precisaria do do Henrique que contor, né?  
**Eduardo Costa:** né?  
**Anderson Goncalves Alves:** É, já só para falar de autoet,  
**Eduardo Costa:** Tá bom, né?  
**Renan Santos:** Sì.  
**Eduardo Costa:** Seria uma ideia boa assim,  
**Anderson Goncalves Alves:** é porque, por exemplo, o André disse que tem já  
**Eduardo Costa:** né? Sobre os caminhos.  
**Anderson Goncalves Alves:** uma  
**Eduardo Costa:** Aí ele pode compartilhar aí o pessoal, ah, é isso mesmo. Tem algum ponto ou outro?  
**Anderson Goncalves Alves:** Ivan também não precisaria. Então, acho que seria uma coisa bem mais objetiva, só pra gente falar de autoequity.  
   
 

### 01:24:40

   
**Anderson Goncalves Alves:** E cara, acho que joga, a gente coloca coloca as opções que a gente tem, as alterações que a gente precisa fazer paraa Gabi, pro pessoal de produto. E aí vê a questão de priorização, ó, com esse com esse tamanho de gente eu consigo o X. Quiser mais, precisa de mais gente. Beleza, Edu. Mas o nosso a gente tem que conversar também por causa de cenários novos aí, né? Sim. Agora muda também pra gente. Sim. Aí  
**Eduardo Costa:** Uma boações que a gente vai precisar de ajuda também,  
**Anderson Goncalves Alves:** a  
**Eduardo Costa:** né? Sei se como vai ser, mas aí o Anderson,  
**Anderson Goncalves Alves:** você tinha me até me perguntado com a gente  
**Eduardo Costa:** relação a esforço do lado de contrats, né? Sim,  
**Anderson Goncalves Alves:** tem uma uma estimativa mais alto nível  
**Eduardo Costa:** mais ou menos umas duas semanas,  
**Anderson Goncalves Alves:** de essas alterações na  
**Eduardo Costa:** mas a gente tem como  
**Anderson Goncalves Alves:** Lap, né, que é a inclusão dos campos,  
**Eduardo Costa:** dependência.  
**Anderson Goncalves Alves:** essas coisas. Então, a partir do da LAAP liberada, aí a gente vocês precisam que que a alteração da LAP seja feita primeiro para vocês conseguirem começar.  
   
 

### 01:25:44

   
**Anderson Goncalves Alves:** É, a gente consegue começar, mas pra gente concluir o nosso a nossa parte  
**Eduardo Costa:** A gente precisa ter a os campos  
**Anderson Goncalves Alves:** já definido para Mas isso a gente porque outra acho que uma coisa que a gente pode fazer é depois que a gente tiver  
**Eduardo Costa:** Так.  
**Anderson Goncalves Alves:** já um plano Uhum. a gente fazer como como se fosse um kickof disso aqui, cara. precisa fazer isso aqui, isso aqui. Eu preciso, minhas premissas são essas. A gente, dependendo de como for, a gente já pode até fazer um, eu não tenho desenvolv, eu não tenho desenvolvido agora, mas eu já tenho mais ou menos uma ideia de como vai tá a LAP. Uhum. E vocês já adiantam o desenvolvimento com base no que vocês esperam.  
**Renan Santos:** Perfeito.  
**Anderson Goncalves Alves:** A gente consegue uma aberta a gente vai ter trabalhar  
**Eduardo Costa:** Interface de compressão.  
**Anderson Goncalves Alves:** mocado. Isso. Isso aí. Eh, isso dá um certo paralelismo, mas acho que para fazer um teste mais integrado a gente certeza. Isso, com certeza. Mas porque eu não queria só a gente tá ficar assim travado esperando a conclusão de uma coisa. Não vão ser duas semanas a partir da  
**Henrique Luiz Sousa:** pega da alteração da Láp. Não,  
**Anderson Goncalves Alves:** entrega.  
**Henrique Luiz Sousa:** mas para concluir a gente tem essa dependência. Tá bom.  
**Anderson Goncalves Alves:** Gente, obrigado. Ajudou demais. Esquecer.  
**Natan Rodrigues De Oliveira:** Valeu, pessoal.  
**Anderson Goncalves Alves:** Valeu, pessoal.  
**Natan Rodrigues De Oliveira:** Ho.  
**Anderson Goncalves Alves:** Valeu, gente.  
**Renan Santos:** Tom,  
**Renata Dias Batista:** Tchau, gente.  
**Filipe Zonatto Gusson:** Valeu,  
**Renata Dias Batista:** Ть.  
**Filipe Zonatto Gusson:** c\*.  
**Henrique Luiz Sousa:** fazer  
   
 

### A transcrição foi encerrada após 01:27:12

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr