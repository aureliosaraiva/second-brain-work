---
title: Papo sobre Portal de Operações
date: 2025-09-25
datetime_madrid: "2025-09-25 14:57"
datetime_brt: "2025-09-25 09:57"
source: gemini-meet-notes
drive_id: 1J2lMsLgQ-1n8NxXMwRpuIV0OWTwRfxZSIz6tSLOEsEA
drive_url: null
owner: karoline.benatti@creditas.com
language: null
guests: [Aurelio Saraiva, Gabriella Stoque Gonzalez, Karoline Benatti]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2025-09-25_papo-sobre-portal-de-operacoes/gemini-tSLOEsEA.md
raw_id: reu-2025-09-25-papo-sobre-portal-de-operacoes
---

# Papo sobre Portal de Operações

## Resumo

Aurelio Saraiva apresentou o portal de operações como um agregador centralizado de ferramentas internas, buscando solucionar problemas de visibilidade, gestão e segurança decorrentes de acessos dispersos em várias plataformas. Ele destacou que o portal visa descontinuar acessos espalhados, unificar a busca de clientes e beneficiar o time de CX, enquanto Karoline Benatti questionou sobre a unificação de ferramentas e documentos. Os principais pontos discutidos incluíram a centralização de documentos, dados pessoais, consulta de login para *troubleshooting* e desafios na padronização visual e de componentes do portal.

## Detalhes

- **Centralização do Portal de Operações** Aurelio Saraiva apresentou o portal de operações, explicando que ele foi concebido para ser um grande agregador de ferramentas internas, visando solucionar dificuldades de visibilidade, gestão e segurança que surgem com a dispersão de acessos em múltiplas plataformas. Ele destacou que a intenção é centralizar o acesso a partir de um único ponto, permitindo que, uma vez autenticados, os usuários possam navegar livremente por todas as ferramentas às quais têm permissão.
  - **Descontinuação de Acessos Espalhados** Aurelio Saraiva explicou que a estratégia inicial para o portal de operações foi atuar como um "proxy" para as ferramentas existentes, evitando a necessidade de reescrever as tecnologias de cada uma delas. Ele mencionou que, embora o processo de unificação já tenha começado, ainda há muitas ferramentas espalhadas que precisam ser trazidas para o portal.
  - **Visibilidade e Centralização de Dados** Aurelio Saraiva enfatizou que a centralização visa primeiramente à visibilidade das ferramentas legadas para, em seguida, permitir a descontinuação dessas ferramentas. Karoline Benatti questionou se o portal unificaria todas as ferramentas, e Aurelio Saraiva esclareceu que o processo de unificação está em andamento, com a migração gradual das ferramentas para o portal.
  - **Busca Centralizada de Clientes** Karoline Benatti perguntou sobre a possibilidade de unificar a busca de clientes numa tela inicial para entender qual produto eles possuem. Aurelio Saraiva explicou que, embora as plataformas atuais não busquem no mesmo local devido aos dados estarem espalhados, eles trabalham em uma iniciativa para centralizar os dados, e a base de clientes do portal já oferece uma busca única de CPF que exibe todos os produtos do cliente na Creditas.
  - **Funcionalidade para o Time de CX** Aurelio Saraiva descreveu como o recurso de busca na base de clientes beneficia o time de CX, permitindo-lhes visualizar rapidamente todos os produtos que uma pessoa possui na Creditas, como antecipação de salário, seguro, empréstimo de auto ou home. Ele explicou que isso evita a necessidade de acessar múltiplas plataformas para obter informações sobre o cliente, proporcionando um atendimento mais diferenciado e centralizado.
  - **Acesso e Gerenciamento de Produtos do Cliente** Karoline Benatti confirmou que ao clicar em "acessar" na tela de base de clientes, o usuário é direcionado diretamente para a ferramenta de gerenciamento do produto específico do cliente. Aurelio Saraiva reforçou que a base de clientes é o ponto centralizador de todas as informações, permitindo a visualização de produtos e simulações do cliente, além de um atalho para a ferramenta correspondente.
  - **Centralização de Documentos e Biometria** Aurelio Saraiva explicou que a aba de arquivos na base de clientes deveria conter os documentos enviados pelo cliente em qualquer um dos produtos, embora esse recurso ainda esteja em implementação para todos os produtos. Ele destacou que a intenção é que os documentos pertençam ao cliente, não ao BI, e que a biometria já funciona, permitindo que a operação solicite novas biometrias e acesse documentos como RG e CNH do cliente.
  - **Dados Pessoais e Validações** Karoline Benatti questionou por que documentos como RG e CNH não estão nos dados pessoais, e Aurelio Saraiva esclareceu que o CPF é considerado a chave única e obrigatória, enquanto outros documentos são adicionais e dependem da necessidade do produto. Ele mencionou que as informações de login não podem ser alteradas por ninguém na Creditas, apenas pelo próprio cliente via aplicativo.
  - **Estrutura de Plataformas e Centralização de Layouts** Aurelio Saraiva detalhou que algumas informações do portal de operações funcionam como "proxy" para ferramentas externas, como o portal de parcerias de B2B, Autofim e Benefício, cada uma com seu próprio layout. Ele explicou que outras ferramentas, como base de clientes e consulta de login, já estão dentro de uma nova estrutura de *backoffice* que permite o reaproveitamento de componentes, visando uma padronização de design.
  - **Consulta de Login para** ***Troubleshooting*** Karoline Benatti perguntou se a consulta de login era semelhante aos dados de acesso na base de clientes, e Aurelio Saraiva explicou que essa ferramenta é usada para *troubleshooting* e investigação, permitindo consultar informações de login por telefone ou e-mail quando o CPF não é conhecido. Ele mencionou que essa ferramenta foi portada de uma ferramenta externa chamada "Ritu", visando descontinuá-la devido aos altos custos e à separação total de sistemas.
  - **Desafios e Ideias para Padronização Visual** Karoline Benatti expressou interesse em entender como as ferramentas funcionam internamente para facilitar o acesso a funcionalidades no portal, e Aurelio Saraiva explicou que o portal de operações ainda não unifica tudo, mas que a ideia é padronizar acessos e a tela inicial de busca de clientes. Ele sugeriu a possibilidade de injetar um *header* padrão e menus de navegação, embora reconheça que a organização dos menus será um desafio devido à duplicação de informações.
  - **Padronização de Componentes e Estrutura** Aurelio Saraiva e Karoline Benatti discutiram a importância de padronizar a estrutura das telas e os componentes, como formulários e listas, para melhorar a experiência do usuário. Karoline Benatti mencionou que está trabalhando na finalização de componentes base (botão, checkbox, ícone) e *tokens* de cor para padronizar o design e, em seguida, passará para componentes mais complexos, como *headers*, *side drawers* e *tabs*.
  - **Melhorias em Formulários e Organização de Dados** Karoline Benatti e Aurelio Saraiva abordaram a organização de formulários e a possibilidade de criar componentes reutilizáveis, como o de endereço, que já possui validações básicas de dados. Karoline Benatti sugeriu o uso de "side drawers" para formulários de criação e edição, mas Aurelio Saraiva alertou que formulários muito complexos poderiam não se comportar bem nesse formato.

## Próximos passos

- Karoline Benatti vai finalizar os componentes base (pad, button, checkbox, ícone e tokens de cor) e refinar o botão com Mateus, reduzindo as props e funcionalidades.
  - Karoline Benatti vai começar a pensar nos componentes maiores, como o header, side drawer, side menu e tabs.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=-4u1wk6fAtYez4Lk4BfGDxIYOAIIigIgABgDCA&detailid=unspecifi
