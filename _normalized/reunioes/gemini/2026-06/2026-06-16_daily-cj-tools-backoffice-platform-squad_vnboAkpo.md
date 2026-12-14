---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-06-16
datetime_madrid: "2026-06-16 17:11"
datetime_brt: "2026-06-16 12:11"
source: gemini-meet-notes
drive_id: 1qc_MvuryGe6DY8GX94R1NgY9lVl11fHjP5IvnboAkpo
drive_url: "https://docs.google.com/document/d/1qc_MvuryGe6DY8GX94R1NgY9lVl11fHjP5IvnboAkpo/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Eduardo Alves Leonardo, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: []
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-16_daily-cj-tools-backoffice-platform-squad/gemini-vnboAkpo.md
raw_id: reu-2026-06-16-daily-cj-tools-backoffice-platform-squad-2
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

O alinhamento sobre estratégias de permissão reforçou controles de acesso robustos para interfaces e APIs backoffice.

**Implementação técnica de permissões**
Controles de interface via PermissionGuard e usePermission gerenciam a visualização do usuário. Segurança no nível de API BFF deve bloquear acessos não autorizados para garantir proteção real.

**Configuração e gestão IAM**
Permissões devem residir em grupos específicos de acesso, evitando atrelar acessos a estruturas de e-mail legadas. Solicitações de novos grupos exigem definição clara de responsabilidades via IAM.

**Estratégia de acesso definida**
A granularidade de permissões deve focar em contextos lógicos, evitando complexidade desnecessária em nível de campo. O time de produto lidera o mapeamento com aprovação final de IAM.

## Detalhes

- **Permissionamento de Interface de Usuário**: Aurelio Saraiva explicou que o controle de permissões para a interface do backoffice já está implementado e não necessita de criação adicional, focando apenas no mapeamento de permissões do módulo. Desenvolvedores podem utilizar o componente \`PermissionGuard\` para ocultar ou desativar elementos da interface com base nas permissões do usuário, ou empregar a função \`usePermission\` para verificar permissões de forma programática, especialmente útil em listas ou na renderização dinâmica de abas. Foi ressaltado que esses controles de interface gerenciam a visualização, mas não garantem a segurança do backend.
  - **Segurança no Nível de API (BFF)**: Além da camada visual, Aurelio Saraiva enfatizou que a segurança real deve ser gerenciada no nível do cliente da API (BFF) para impedir o acesso a operações caso um endpoint seja acessado diretamente. Para cada rota da aplicação, deve haver um controle de permissionamento atribuído, garantindo que o próprio BFF rejeite requisições não autorizadas sem a necessidade de lógica adicional no front-end. Esse processo exige a configuração das constantes de permissão dentro da pasta \`authorization\`, especificamente no arquivo \`index\`, listando ações como visualizar, aprovar ou rejeitar.
  - **Configuração de Permissões e Perfis (Roles)**: O mapeamento de permissões e a atribuição de perfis devem ser configurados no serviço \`backoffice platform\`, editando os arquivos \`permission.ts\` e \`roles.ts\`. O arquivo \`permission.ts\` atua como um repositório das constantes de todas as permissões disponíveis, enquanto o \`roles.ts\` é utilizado para agrupar essas permissões e associá-las a perfis de usuário específicos, como equipes de comercial ou formalização. Os participantes foram instruídos a criar essas definições de \`roles\` para cada perfil de usuário, listando detalhadamente as ações permitidas, como pesquisar por CPF ou visualizar notas, para cada grupo.
  - **Criação de Grupos de Acesso (IAM)**: A criação de novos grupos de permissão deve ser solicitada ao time de IAM por meio de um formulário de acesso, onde é necessário explicar o contexto do grupo e o que os usuários desse grupo podem realizar. Aurelio Saraiva orientou que o time de IAM perguntará sobre quem terá a responsabilidade de aprovar a entrada de novos membros no grupo. Embora os grupos sejam criados vazios inicialmente, é possível fornecer uma lista prévia de usuários ao time de IAM durante o pedido de criação para facilitar o processo.
  - **Evitando Estruturas de Permissão Legadas**: Aurelio Saraiva alertou contra a prática de atrelar permissões de backoffice a grupos de e-mail de times (como "time fraude e risco"), pois isso causa um risco de segurança onde a pessoa ganha permissões indevidas automaticamente apenas por fazer parte da área. A recomendação é que as permissões sejam sempre vinculadas a grupos específicos de "SEC backoffice" solicitados via IAM, evitando que processos de onboarding ou automações de RH concedam acessos restritos de forma inadvertida.
  - **Estratégia de Granularidade**: Sobre o nível de detalhe, Aurelio Saraiva e Kauan Takeda discutiram a necessidade de coordenar permissões entre diferentes áreas, como Seguros e Auto, que podem compartilhar certas permissões mas exigem definições de \`roles\` distintas. Ficou estabelecido que o permissionamento não deve ser feito em nível de campo (por exemplo, restringir acesso apenas ao CPF), pois isso gera uma complexidade de gerenciamento insustentável. Em vez disso, o foco deve ser o permissionamento baseado em contextos lógicos, como "visualizar dados de contato" ou "visualizar dados pessoais", equilibrando segurança e viabilidade administrativa.
  - **Processo de Tomada de Decisão sobre Acessos**: Naionara Ramos De Maceda questionou a responsabilidade pela definição dos acessos. Aurelio Saraiva concluiu que o time de produto deve liderar o mapeamento, consultando as áreas de negócio (comercial e formalização) para entender o nível necessário de granularidade, mas ressaltou que o time de IAM detém a decisão final sobre a estrutura proposta para garantir conformidade. O objetivo é alcançar um acordo sem gerar burocracia excessiva, permitindo que o sistema seja aprimorado continuamente ao longo do tempo.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=iAre8RlQXPPggwqZVlJ2DxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
