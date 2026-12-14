# ð Observações  

 jun. 1, 2026

## Daily CJ Tools - Backoffice Platform Squad

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Eduardo Alves Leonardo](mailto:eduardo.leonardo@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com)

Anexos [Daily CJ Tools - Backoffice Platform Squad](https://calendar.google.com/calendar/event?eid=cTNxODg3bWw2cnFuOWs3MzJpNG1kYmxxa29fMjAyNjA2MDFUMTQwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ)

  
  

### Resumo

Revisão de problemas técnicos e definição de uma estratégia simples para permissões de acesso ao portal.  
  
**Resolução de problemas técnicos**  
A equipe reverteu alterações no backoffice após falhas e solicitou permissões adicionais ao time de foundation. O foco atual é a estabilidade do sistema.  
  
**Estratégia de permissões**  
Decidiu-se implementar um modelo de acesso amplo para viabilizar a rapidez do projeto. Customizações granulares de componentes serão desenvolvidas em etapas futuras.  
  
**Planejamento e Roadmap**  
Foi confirmado um spike técnico para documentar a abordagem de permissões. O planejamento de integrações projeta prazos conservadores até o 2 semestre.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Naionara Ramos De Maceda\] Corrigir erro: Subir um PR para corrigir o erro identificado no backoffice.
  - \[Naionara Ramos De Maceda\] Revisar projetos: Entrar em contato com o pessoal de Collections e Negotiation para solicitar uma revisão nas alterações dos projetos.
  - \[Naionara Ramos De Maceda\] Corrigir dependências: Aguardar a subida do Green para realizar a correção das dependências de rotinas.
  - \[Naionara Ramos De Maceda\] Contatar Collections: Taguear Andre Da Silva Cardoso em threads ou comunicar via mensagem privada para obter suporte sobre o contato com o time de Collections.
  - \[Andre Da Silva Cardoso\] Compartilhar documentação: Enviar o link da documentação sobre permissionamento para o canal da equipe.
  - \[Andre Da Silva Cardoso\] Alinhar permissionamento: Conversar com a Tati para definir o escopo e o direcionamento das regras de permissionamento.
  - \[Kauan Takeda\] Criar spike: Realizar uma spike para criar um documento com a proposta de implementação de permissionamento para submeter à validação de Aurélio.

  
  

### Detalhes

  - **Atualização Pessoal e Abertura**: Andre Da Silva Cardoso compartilhou uma atualização pessoal informando que a mãe sofreu um infarto na semana anterior, mas que a situação foi rapidamente resolvida com os procedimentos médicos necessários e a pessoa já se encontra em recuperação domiciliar.
  - **Backoffice e Problemas Técnicos**: Naionara Ramos De Maceda relatou ter derrubado parte do "Autofim" após subir o "backoffice" do "green dole", sendo necessário realizar um revert das alterações. A pessoa mencionou a abertura de um chamado para correção e a tentativa de contato com os times de "collections" e "negotiation" para revisão, buscando suporte de Andre Da Silva Cardoso para identificar pontos de contato, como Reginaldo Azevedo, nessas equipes.
  - **Permissões de Backoffice e Foundation**: Naionara Ramos De Maceda abriu um chamado para o time de "foundation" solicitando a adição de permissões no "bucket" de documentos de "home" e "auto" devido a problemas de núcleo (core), aguardando resolução. O grupo discutiu a criação de regras de permissão para o portal, propondo inicialmente um modelo "guarda-chuva" (acesso total ou sem acesso) antes de implementar regras mais granulares de "carterização", conforme proposto anteriormente por Andre Da Silva Cardoso e Aurélio.
  - **Alinhamento de Permissões com CX**: O grupo planejou realizar um alinhamento com Tati na terça-feira, às 13:30, para definir a estrutura de permissão inicial, focada no acesso em nível de página inteira em vez de granularidade complexa. Andre Da Silva Cardoso reforçou que, em um primeiro momento, a permissão será ampla para viabilizar a implementação rápida, permitindo evoluções futuras conforme a necessidade do time de experiência do cliente (CX).
  - **Estratégia de Permissionamento e Evolução**: Os participantes debateram a importância de criar grupos de permissão (ex: formalização, crédito comercial) que permitam a flexibilização futura sem depender constantemente do time de CJ Tools para edições. Kauan Takeda, Tulio Coelho Lemos Freitas e Andre Da Silva Cardoso discutiram a necessidade de realizar um "spike" (pesquisa técnica) para documentar a abordagem junto a Aurélio, garantindo que a implementação inicial seja simples, modular e consistente com os componentes do portal.
  - **Relevância do Time CJ Tools**: Andre Da Silva Cardoso compartilhou informações positivas sobre o valor do time CJ Tools, mencionando que houve discussões internas sobre o papel da equipe e que Forcano reafirmou a importância do CJ Tools como o controlador de voo do futuro, validando a continuidade e o propósito da equipe.
  - **Planejamento de Spike e Histórias de Usuário**: Kauan Takeda confirmou a liderança na tarefa de realizar o "spike" para entender a implementação de permissões e criar as histórias de usuário correspondentes no sistema de gestão de projetos. O grupo reiterou que, caso a implementação seja simples, ela será executada, mantendo o foco inicial na documentação de orientação técnica.
  - **Dúvidas sobre Implementação de Componentes**: Eduardo Alves Leonardo trouxe à discussão o cenário de componentes com visibilidade distinta para diferentes perfis (ex: informações que o comercial não deve ver em comparação ao crédito). Andre Da Silva Cardoso esclareceu que, inicialmente, o foco será uma permissão de nível mais alto (guarda-chuva), deixando a customização específica de componentes para etapas futuras, mas concordou que o "spike" é fundamental para confirmar esses limites de implementação com Aurélio.
  - **Cronograma e Roadmap**: Tulio Coelho Lemos Freitas apresentou um "roadmap" para as integrações de MDOs e a carterização de decisões assistidas, projetando prazos de junho até o segundo semestre. Andre Da Silva Cardoso e Tulio Coelho Lemos Freitas concordaram em manter estimativas conservadoras, considerando que a dependência da Webpic pode influenciar o ritmo, mas que a carterização em si não é complexa de implementar.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=5KpB-IwVRLrRb_dWshLwDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis