---
title: "2025-10-30 Troca de contexto: IRPF"
date: 2025-10-30
datetime_madrid: "2025-10-30 20:02"
datetime_brt: "2025-10-30 16:02"
source: gemini-meet-notes
drive_id: 1xI44MPeUJ1x63CFKarcCR4iiaVWAhw2SVa1iqsy2jUY
drive_url: null
owner: null
language: null
guests: [Adriano Takeshi Tanaka, Guilherme Ryu Kobori, Marcela Mele Lucato Siffert, Marcos Borba, Maria Eduarda Neves Correia, Sergio Orugian Scudelari Telles]
absent: [Renato Filippelli, Yom]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2025-10-30_2025-10-30-troca-de-contexto-irpf/gemini-iqsy2jUY.md
raw_id: reu-2025-10-30-2025-10-30-troca-de-contexto-irpf
---

# 2025-10-30 Troca de contexto: IRPF

## Resumo

Guilherme Ryu Kobori apresentou a aplicação Benefits RPF, que gera PDFs para relatórios de IRPF ouvindo eventos Kafka, e explicou que o aplicativo geralmente processa um *backlog* gigante de eventos ao ser ligado, o que pode levar dias até a estabilização, com Adriano Takeshi Tanaka sugerindo o uso de CDC. Eles discutiram que a geração de relatórios ocorre via *endpoint* de *batch* com *polling* e que clientes sem *person ID* não recebem o relatório, além de Maria Eduarda Neves Correia ter se surpreendido com a natureza manual do processo de geração e suporte operacional. Os principais problemas e riscos identificados por Guilherme Ryu Kobori incluem o cálculo incorreto do saldo devedor e a necessidade de considerar contratos invalidados do Flux Express que têm parcelas pagas, um ponto que Adriano Takeshi Tanaka questionou, levantando preocupações sobre a inclusão de outros contratos cancelados, com Guilherme Ryu Kobori sugerindo o uso da justificativa de invalidação para mitigar o risco.

## Detalhes

- **Visão Geral do IRPF** Guilherme Ryu Kobori apresentou uma visão geral da aplicação Benefits RPF, um gerador de PDFs para relatórios de Imposto de Renda (IRPF). Eles mencionaram que o objetivo é antecipar desafios futuros, especialmente devido à migração de contratos do Fux Express e a problemas históricos. O aplicativo funciona ouvindo eventos Kafka de alteração de contrato e parcela do Dexter, salvando as informações na sua base para gerar os arquivos. Adriano Takeshi Tanaka sugeriu que isso poderia ser via CDC (Change Data Capture).
  - **Processamento de Eventos e Estabilidade** O aplicativo Benefits RPF é geralmente mantido desligado e, quando ligado, processa um backlog de eventos Kafka. Guilherme Ryu Kobori explicou que, ao ligar o pod, ele consome um histórico gigantesco de eventos, e pode levar alguns dias para processar todas as mensagens até que o "lag" fique próximo de zero. Eles indicaram que a estabilização ocorre quando o consumo diminui em comparação com o pico inicial, significando que todo o backlog foi processado. Os tópicos ouvidos incluem informações de cliente, alterações em contrato e parcelas, e informações de fundo de investimento.
  - **Geração de Relatórios e Template de PDF** A aplicação utiliza templates de PDF que são alterados apenas para mudanças como logo ou ano. A geração dos relatórios ocorre através de um *endpoint* de *batch* que recebe o ano para o qual gerar. Guilherme Ryu Kobori detalhou que a ideia é fazer um *polling*, gerando 100 registros por vez, até que não haja mais pendências. Uma limitação é que clientes sem \`person ID\` não receberão o relatório, sendo o ideal que o cliente gere um \`person ID\`. É possível customizar o limite de processamento por *batch*.
  - **Problemas Conhecidos e Riscos** Guilherme Ryu Kobori identificou problemas conhecidos, incluindo o cálculo incorreto do saldo devedor, que não está incluindo os juros até 31 de dezembro. Eles notaram que isso está no código desde 2023, mas não causou problemas com a Receita Federal, possivelmente porque a Receita foca mais no valor pago. O principal risco para o próximo ano é que o aplicativo IRPF filtra contratos invalidados. Devido à migração do Flux Express, contratos antigos foram invalidados, e Guilherme Ryu Kobori argumentou que as parcelas pagas nesses contratos invalidados deveriam ser consideradas no imposto de renda para o cliente ter registro desses pagamentos.
  - **Desafios com Contratos Invalidados** Adriano Takeshi Tanaka questionou se a alteração para incluir contratos invalidados não abrangeria outros contratos cancelados por motivos diversos. Guilherme Ryu Kobori concordou que a lógica atual filtra contratos não quitados ou aprovados e sugere que o cenário de contratos invalidados com parcelas pagas pode ser exclusivo do Flux Express. Para mitigar o risco, eles mencionaram a possibilidade de usar a justificativa de invalidação para identificar contratos específicos que devem ser considerados, como os que têm "resolução de sessão" ou "migração para o crédito trabalhador". Guilherme Ryu Kobori esclareceu que os contratos do fluxo de tombamento que migraram para FOPS não devem ser um problema, pois FOPS terá o histórico de pagamento.
  - **Processo de Entrega e Suporte Operacional** Maria Eduarda Neves Correia perguntou como o cliente recebe o relatório. Guilherme Ryu Kobori explicou que o relatório fica disponível no aplicativo móvel, que consulta a aplicação Benefits RPF pelo ano desejado. Os relatórios gerados são salvos no S3. Maria Eduarda Neves Correia demonstrou surpresa com o processo ser manual, já que em experiências anteriores, um operador de *backoffice* realizava a geração de relatórios com um botão no sistema. Guilherme Ryu Kobori supôs que a automação nunca foi priorizada, e antes de 2023, o processo era um *script* local. Em casos de falta de informação ou arquivo não gerado, existem *endpoints* operacionais para forçar a sincronização de informações de contrato e parcela do Dexter para o Benefits RPF.
  - **IRPF e Antecipação (Antecipo)** Guilherme Ryu Kobori esclareceu que o antecipo só precisa entrar no IRPF se houver saldo em aberto de um ano para o outro (por exemplo, se pedido em dezembro e quitado em janeiro). Maria Eduarda Neves Correia perguntou se, com a migração, o IRPF para antecipo ainda ficaria com a equipe. Guilherme Ryu Kobori considerou que teoricamente os contratos de antecipo já existem em FOPS e poderiam ser gerados por lá, mas o costume era consolidar tudo no Benefits RPF. Eles reconheceram que com o novo consignado, é provável que os clientes recebam dois relatórios, o que abre a possibilidade de flexibilizar e consolidar os antecipos em FOPS se for o caso.
  - **Próximos Passos e Linha do Tempo** Guilherme Ryu Kobori sugeriu a revisão de uma gravação sobre a execução do IRPF em anos anteriores e a consulta ao repositório para documentação. Eles reiteraram que o sistema funciona bem, com exceção dos pontos do saldo devedor e dos contratos invalidados. Eles estimam que a geração começa em meados de fevereiro e as reclamações só devem surgir em março. Adriano Takeshi Tanaka observou que, devido à migração, o problema com o IRPF é referente apenas ao Express. Guilherme Ryu Kobori e Adriano Takeshi Tanaka alinharam que os contratos de tombamento mantiveram a CCB e os pagamentos foram enviados para FOPS, então FOPS deve ter base para gerar os relatórios desses contratos. O desafio do Express é como as informações de contratos com CCBs antigas serão exibidas no PDF.

## Próximos passos

- Guilherme Ryu Kobori vai verificar a lógica correta para o saldo devedor somar as parcelas, pois a lógica atual não parece ser a correta e pode apresentar riscos.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=kcOASYBnVYVxmkZ0BUsHDxIYOAIIigIgABgFCA&detailid=unspecifi
