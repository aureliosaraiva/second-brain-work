---
title: Daily CJ Tools - Backoffice Platform Squad
date: 2026-06-15
datetime_madrid: "2026-06-15 16:36"
datetime_brt: "2026-06-15 11:36"
source: gemini-meet-notes
drive_id: 1VPiUNtnssJgCfKQWJaBd020f_QaXPC8zGMi2UYNAB0k
drive_url: "https://docs.google.com/document/d/1VPiUNtnssJgCfKQWJaBd020f_QaXPC8zGMi2UYNAB0k/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Erika Miwa Takahama, Kauan Takeda, Naionara Ramos De Maceda, Ronaldo Dias, Tulio Coelho Lemos Freitas]
absent: [Eduardo Alves Leonardo]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-06-15_daily-cj-tools-backoffice-platform-squad/gemini-2UYNAB0k.md
raw_id: reu-2026-06-15-daily-cj-tools-backoffice-platform-squad
---

# Daily CJ Tools - Backoffice Platform Squad

## Resumo

Reunião abordou melhorias operacionais, resolução de falhas técnicas e a unificação estratégica das equipes de tecnologia.

**Otimização de processos técnicos**
Discussão focou na gestão de filas e na mitigação de falhas de acesso a documentos no Backoffice. A equipe priorizará justificativas de negócio antes de propor alterações significativas no AutoFim.

**Unificação e conformidade**
Equipes de Orquestração, Lab e Arquitetura foram unificadas para ganho de eficiência. Decidiu-se padronizar o local de armazenamento de dados sensíveis para garantir o controle adequado de acesso.

**Performance Auto Equity**
Adoção da política de isenção de vistoria reduzirá o tempo de espera de 120 segundos para 6 segundos. A medida visa impulsionar a conversão e alcançar metas de contratos.

## Detalhes

- **Gestão de filas no AutoFim e Zorro**: Andre Da Silva Cardoso discute a possibilidade de alterar o modelo de gestão de filas no AutoFim de "puxado" para "empurrado". Existe uma preocupação em evitar esforço de desenvolvimento desnecessário caso Renato, o vice-presidente de vendas e patrocinador do projeto, não aprove a mudança. Ronaldo Dias sugere que a equipe deve primeiro priorizar a justificativa da necessidade, clarificar o impacto e entender o problema antes de levar a proposta à liderança, vinculando esse esforço aos requisitos do produto Auto Equity. Andre Da Silva Cardoso destaca a necessidade de estudar profundamente as funcionalidades do Zorro para reduzir a dependência da Webpick.
  - **Problemas de acesso a documentos no Backoffice**: Naionara Ramos De Maceda relata um problema no Backoffice onde arquivos JPEG, PNG e PDF apresentam falhas na visualização ou no download, embora o comportamento nos ambientes de Home e Auto pareça estar correto. A equipe discute a possibilidade de uma configuração incorreta de Cross-Origin Resource Sharing (CORS) ou permissões nos buckets do S3. Ronaldo Dias sugere verificar se a implementação entre o HomeCore e o Backoffice é idêntica, visto que a infraestrutura foi separada ao longo do tempo. Andre Da Silva Cardoso e Ronaldo Dias recomendam o uso de ferramentas como "curl" para validar os cabeçalhos de requisição e depurar inconsistências.
  - **Desafios na distribuição de leads**: Naionara Ramos De Maceda aponta um problema persistente onde dois analistas tentam acessar a mesma proposta de lead simultaneamente. A participante sugere que a implementação do modelo de fila "empurrada", combinada com um controle de disponibilidade do analista, poderia mitigar esses conflitos de distribuição.
  - **Unificação dos Squads**: Ronaldo Dias anuncia a unificação formal dos squads de Orquestração, Lab e Arquitetura (Auto e Home) em uma única equipe, visando otimizar a operação e a colaboração.
  - **Controle de acesso e visibilidade de observações**: Os participantes discutem onde armazenar as anotações após a conclusão de tarefas para garantir a privacidade dos dados. Erika Miwa Takahama expressa preocupação sobre a exposição de informações sensíveis, como detalhes sobre fraudes, caso sejam salvas em campos de notas de acesso público. Ronaldo Dias esclarece que a aba "Análises" possui restrição de acesso, enquanto a aba "Notas" é mais aberta. A equipe decide abrir uma discussão com Aurélio para definir se as informações devem ser salvas na aba de análises, na aba de notas, ou em ambos os locais, garantindo o controle adequado de acesso.
  - **Desempenho e impacto do Auto Equity**: Ronaldo Dias atualiza a equipe sobre o produto Auto Equity, mencionando que, embora o progresso ainda esteja abaixo da meta de 90% para o fim do ano, houve um aumento no fechamento de contratos após ajustes na comunicação e calibração de políticas. O time identifica a "política de isenção de vistoria" como uma alavanca crítica, com o potencial de reduzir o tempo de espera do usuário de 120 segundos para 6 segundos, o que deve impulsionar as taxas de conversão.
  - **Próximos passos e alinhamento**: Andre Da Silva Cardoso concorda em iniciar uma discussão formal no projeto Core Components junto com Aurélio para alinhar as decisões técnicas discutidas, especialmente no que tange ao controle de acesso de dados.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=gpd956sHTzjfaPvz3nqqDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
