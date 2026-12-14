---
title: Solução mobile cartão de crédito
date: 2026-01-26
datetime_madrid: "2026-01-26 20:07"
datetime_brt: "2026-01-26 16:07"
source: gemini-meet-notes
drive_id: 1L8K6QZCMkpTeO_gklxjSLK16We_o8mNK_Sg3GCq2OdM
drive_url: "https://docs.google.com/document/d/1L8K6QZCMkpTeO_gklxjSLK16We_o8mNK_Sg3GCq2OdM/edit?usp=drivesdk&ouid=108913238464406425154"
owner: iam_offboarding@creditas.com
language: null
guests: [Aurelio Saraiva, Charley Oliveira, João Vitor Monteiro Nandes, Sergio Orugian Scudelari Telles, Thiago Goncalves, Willyelns Xavier]
absent: [Ana Lucia, Renato Zannon]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-01-26_solucao-mobile-cartao-de-credito/gemini-3GCq2OdM.md
raw_id: reu-2026-01-26-solucao-mobile-cartao-de-credito
---

# Solução mobile cartão de crédito

## Resumo

Willyelns Xavier (Will) apresentou a solução do aplicativo de cartão de crédito em React Native, composta por módulos Core e Dashboard, destacando o uso de SDKs nativos em Swift e Kotlin para Apple Pay e Google Pay, e a centralização de serviços externos via BFF, embora Charley Oliveira tenha corrigido que o BFF se comunicará com o *credit card* antes do *adapter*. Willyelns Xavier (Will) detalhou que o CMS (Content Management System) gerencia as jornadas do usuário através de um *mini app interpretador nativo*, e Willyelns Xavier (Will) e Thiago Goncalves reconheceram que o nome "CMS" pode causar confusão, e Thiago Goncalves destacou o ganho expressivo de produtividade que a ferramenta, usada há quase um ano e com um *frontend* chamado Luúcius, já trouxe internamente, confirmando com Aurelio Saraiva sua capacidade de criar jornadas completas, incluindo biometria. Aurelio Saraiva levantou uma falha de segurança no Mobo BFF, onde tokens de clientes poderiam ser usados para acessar dados de outros, e Charley Oliveira e Thiago Goncalves concordaram em resolver a questão para as novas jornadas de cartão e agendar um acompanhamento com o Zanão. Sergio Orugian Scudelari Telles destacou a dificuldade de um novo usuário (Duda) com a falta de documentação do CMS, levando Willyelns Xavier (Will) a sugerir limitar a *persona* da Duda ao uso do Luúcius para testar a experiência e Thiago Goncalves a propor a criação de um canal de comunicação direto para gerar documentação com base nessa experiência.

## Detalhes

- **Visão Geral da Solução do Aplicativo e Cartão de Crédito** Willyelns Xavier (Will) apresentou a visão geral da solução do aplicativo para o cartão de crédito, que é desenvolvida predominantemente em React Native. A solução é composta por módulos, incluindo o Core, que atua como o orquestrador dos mini apps, e o mini app Dashboard, que utiliza um servidor Even UI mais antigo. O Dashboard terá um widget para gerenciar o status do cartão de crédito, que inicialmente era focado no status de entrega, mas foi adaptado para ter um *entry point* na dashboard, já que a primeira entrega não terá rastreio ou cartão físico.
  - **Tecnologias e Diferenciais da Entrega** A solução faz uso de um SDK nativo para a Wallet, o que é um diferencial, pois exige o uso de Swift e Kotlin para integração com Apple Pay e Google Pay, ao invés do esperado React Native. A integração de serviços externos, como a Pomelo, será centralizada pela BFF, que servirá como ponto único de entrada de dados para o Core. Charley Oliveira corrigiu que o BFF se comunicará com o *credit card* e este com o *adapter*, e não diretamente.
  - **Gerenciamento de Jornadas e Contratos** Willyelns Xavier (Will) detalhou que a solução envolve dois contratos: um entre o serviço externo/Creditas e o BFF, e outro entre o BFF e o app (via Graphel). O CMS (Content Management System) será responsável por gerenciar as jornadas do usuário, como rastreio, desbloqueio e entrega do cartão. O CMS possui um mini app interpretador nativo que transforma o JSON do *server driven* em tela, usando o Design System como base.
  - **Ferramenta CMS e Frontend (Luúcius)** O CMS possui um frontend chamado Luúcius (nome de repositório, não um produto final), que fornece uma interface gráfica para facilitar a criação de JSONs e evitar erros que ocorriam quando o processo era feito via Postman. Willyelns Xavier (Will) e Thiago Goncalves reconheceram que o nome "CMS" pode causar confusão, especialmente com outros times, e que é um ponto a ser discutido para se chegar a um nome real, possivelmente substituindo-o por "novo server driven". Thiago Goncalves destacou que o CMS já está sendo usado internamente há algum tempo, gerando ganhos expressivos de produtividade e que o desafio é conseguir abri-lo para mais usuários.
  - **Uso e Capacidades do CMS** A ferramenta CMS está sendo testada há quase um ano, tendo sua primeira tela lançada em produção em março do ano passado, que foi a substituição da tela de perfil antiga. O CMS permite a transição entre plataformas, possibilitando que jornadas sejam compostas por telas do CMS e telas nativas, integrando tecnologias sem problemas. Aurelio Saraiva questionou se o CMS poderia ser usado para criar jornadas inteiras de contratação de empréstimos, incluindo biometria e coleta de dados, o que Willyelns Xavier (Will) e Thiago Goncalves confirmaram, destacando que esse é o diferencial para escalar o desenvolvimento móvel, padronizando componentes.
  - **Desafios e Evoluções no CMS** Um desafio anterior foi a migração do mini app de Wallet para a jornada do CMS, que era um "legadão" dificultando a infraestrutura do aplicativo e a atualização do React Native. Essa migração foi um ganho de engenharia, removendo uma complexidade desnecessária e provando a eficácia do CMS para acelerar entregas. Charley Oliveira está analisando o Figma para garantir que o CMS consiga entregar todas as interfaces necessárias, indicando que a princípio não há limitações técnicas intransponíveis.
  - **Pontos de Segurança e Autenticação** Aurelio Saraiva levantou uma falha de segurança no Mobo BFF, onde qualquer token de cliente poderia ser usado para acessar dados de outros clientes, passando *person ids* via URL ou parâmetros. Ele enfatizou que isso precisa ser resolvido, especialmente para a parte de cartão que é mais crítica. Charley Oliveira reconheceu o problema, sugerindo que ele decorre de *queries* ou *mutations* mal construídas que aceitam variáveis de pessoa, e que, embora não possam alterar o passado, o time pode garantir que as novas jornadas de cartão de crédito aceitem apenas o token e dados necessários (como o ID do cartão) para a comunicação. Thiago Goncalves agendou um acompanhamento para o time validar o ponto com o Zanão.
  - **Documentação e Experiência do Usuário do CMS** Sergio Orugian Scudelari Telles destacou a dificuldade que um novo usuário (Duda) teve em entender o contexto do CMS devido à falta de documentação e à necessidade de provisionar localmente. Willyelns Xavier (Will) sugeriu limitar a *persona* da Duda para ser apenas usuária do Luúcius, sem acesso à API do CMS, para testar a experiência de um novo usuário na criação de jornadas. Thiago Goncalves concordou com o modelo de usuário e sugeriu criar um canal de comunicação direto com os especialistas para gerar documentação com base na experiência da Duda e garantir agilidade na resolução de dúvidas.
  - **Aceleração e Ganhos da Solução CMS** O time concordou que a plataforma CMS é essencial para criar conteúdo com velocidade, reaproveitamento e capacidade de experimentação. Thiago Goncalves ressaltou que a estrutura do CMS trará ganhos para a estratégia do app, como menor custo de manutenção e sustentação, além de acelerar os processos.

## Próximos passos

- Thiago Goncalves, Willyelns Xavier (Will) e Charley Oliveira vão agendar um bate-papo com Zanão para validar as questões de log e bloqueio de rate limit no BFF.
  - Thiago Goncalves e Charley Oliveira vão criar um canal direto com Duda e Carlos (e outros no CMS) para documentar e agilizar a resolução de dúvidas.
  - The group vai marcar um alinhamento para garantir que não haja problemas e trazer um ambiente gerenciado para testes mais rápidos.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Nzlrccg1G1WyZKn3cezZDxIYOAIIigIgABgFCA&detailid=standa
