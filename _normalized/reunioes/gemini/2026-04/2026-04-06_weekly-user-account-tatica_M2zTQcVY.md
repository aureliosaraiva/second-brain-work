---
title: "[Weekly] - User Account tática"
date: 2026-04-06
datetime_madrid: "2026-04-06 15:30"
datetime_brt: "2026-04-06 10:30"
source: gemini-meet-notes
drive_id: 1RzGjCkZSW-ZSdE9Jvl10r5ocEvhKgdf-SZbM2zTQcVY
drive_url: "https://docs.google.com/document/d/1RzGjCkZSW-ZSdE9Jvl10r5ocEvhKgdf-SZbM2zTQcVY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: andre.cardoso@creditas.com
language: null
guests: [Andre Da Silva Cardoso, Aurelio Saraiva, Daniely Luz Santos, Erika Miwa Takahama, Lucas Souza, Rudolfo Borges Oliveira]
absent: [Eduardo Costa, Henrique Luiz Sousa]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-06_weekly-user-account-tatica/gemini-M2zTQcVY.md
raw_id: reu-2026-04-06-weekly-user-account-tatica
---

# [Weekly] - User Account tática

## Resumo

A reunião cobriu a saída de Rudolfo Borges Oliveira e a discussão sobre a vistoria, decidindo focar a arquitetura em autosserviço com prioridade no desenvolvimento do ABL.

**Anúncio de Saída e Perda**
Rudolfo Borges Oliveira anunciou sua saída da empresa no dia 17, aceitando uma proposta em uma empresa menor focada em IA. A equipe lamentou a perda do especialista, e a conexão profissional foi estabelecida via LinkedIn.

**Solução de Vistoria em Debate**
O debate sobre a vistoria comparou o custo de R$ 70.000 mensais com fornecedores e o alto custo de desenvolver uma solução interna. Foi decidido que a prioridade é estabilizar a nova arquitetura de autosserviço, e só depois retornar ao ponto da vistoria.

**Validação de Telefone e ABL**
Houve preocupação sobre a decisão de pular a validação do telefone no sistema, pois é crucial para a comunicação e cobrança. Foi decidido priorizar o desenvolvimento do ABL, o qual é essencial para o escalonamento do Pix.

## Detalhes

- **Avisos e Despedida de Rudolfo**: Rudolfo Borges Oliveira confirmou que a folga que haviam perguntado seria a partir do dia 13, mas eles acabaram se encontrando na reunião. Ele explicou que não avisou sobre a mudança do feriado por conta de um teste que precisava garantir que estivesse pronto. Rudolfo Borges Oliveira também anunciou que deixará a empresa no dia 17, pois aceitou uma proposta de uma empresa menor, onde acredita que haverá mais conexão com seu interesse em inteligência artificial (IA).
  - **Perda de Especialista e Conexão no LinkedIn**: Lucas Souza e Andre Da Silva Cardoso expressaram que a saída de Rudolfo Borges Oliveira representa uma "senhora perda" para a equipe. Andre Da Silva Cardoso demonstrou interesse em se conectar com Rudolfo Borges Oliveira no LinkedIn para manter o contato profissional, um pedido que Rudolfo Borges Oliveira concordou. Eles comentaram sobre a dificuldade de encontrar pessoas com nomes comuns como "Lucas Souza" e "André Cardoso" nas redes, mas reconheceram que encontrar "Erika Miwa Takahama" é mais fácil.
  - **Discussão sobre o Tema da Vistoria e a Solução Atual**: Lucas Souza introduziu o tópico da vistoria, destacando que a experiência dos fornecedores atuais é "tenebrosa" e "bem limitada". Eles estão em um dilema entre continuar com os parceiros atuais ou desenvolver uma solução interna, com custos mensais estimados entre R$ 60.000 e R$ 70.000 com os fornecedores. Lucas Souza argumentou que uma solução própria daria autonomia total, permitindo pré-qualificação de imagem real e automação de processos manuais, embora o contra seja o argumento de que eles não são uma empresa de vistoria.
  - **Opções de Melhoria e Preocupações com o Desenvolvimento Interno**: Erika Miwa Takahama sugeriu que existem caminhos intermediários, como usar o \*front\* próprio e enviar os dados para a API do parceiro, ou melhorar a captura de dados para o \*backoffice\*. Andre Da Silva Cardoso expressou preocupação de que desenvolver uma solução interna neste momento não seria custo-efetivo, especialmente devido à redução das equipes, e que a experiência atual é tolerada pelas equipes de operação.
  - **Impacto no Autosserviço e Prioridades de Arquitetura**: Erika Miwa Takahama discordou sobre adiar a melhoria da experiência de vistoria, pois os problemas atuais recaem sobre o consultor, aumentando os custos de atendimento. Andre Da Silva Cardoso respondeu que, devido à arquitetura recém-trocada, a prioridade é fazer a nova arquitetura do autosserviço fluir bem, e só depois retornar ao ponto da vistoria. Rudolfo Borges Oliveira sugeriu que uma solução mais simples seria coletar os dados do fornecedor automaticamente e enviá-los para o \*backoffice\*, o que já traria ganhos.
  - **Comunicação com Fornecedores e Vistoria Embedada**: Lucas Souza confirmou que eles tentarão agendar uma reunião com o fornecedor para discutir a comunicação via API ou \*webhook\* para facilitar a troca de dados. Eles também explorariam a possibilidade de incorporar a vistoria na experiência da empresa (usando um \*iframe\*, por exemplo), mas Rudolfo Borges Oliveira observou que isso dependeria da disponibilidade de uma API padronizada pelos fornecedores.
  - **\*\*Validação do Telefone e Preocupações com o \*Claim\*\*\***: Rudolfo Borges Oliveira levantou a questão da validação do telefone, que não é cadastrado como \*claim\* no sistema, uma decisão que veio de Aurélio, que orientou que todos os processos de validação fossem feitos via Alf por segurança. Lucas Souza e Erika Miwa Takahama enfatizaram que a validação do telefone é crucial, especialmente porque a biometria entrará em vigor e o envio de contratos pelo WhatsApp está sendo considerado.
  - **\*\*Estratégia de \*Skip\* e Preocupação com o Portfólio\*\***: Rudolfo Borges Oliveira mencionou que foi orientado a fazer o \*skip\* da validação do telefone e manter apenas a do e-mail, permitindo que o usuário avance direto para a biometria. Erika Miwa Takahama e Andre Da Silva Cardoso apontaram que isso é preocupante, pois no México eles validam o celular para todas as comunicações. Lucas Souza disse que sua preocupação maior é com o futuro do portfólio, onde um telefone não verificado pode ser um problema na hora da cobrança.
  - **Próximos Passos e Priorização do ABL**: Lucas Souza sugeriu conversar com Zanon para explorar uma solução em Alf que inclua o telefone e siga a orientação de segurança. Rudolfo Borges Oliveira propôs priorizar o desenvolvimento do ABL (Account Balances Log), pois é necessário para escalar o Pix, e Lucas Souza concordou, já que a definição da vistoria ainda não pode ser puxada. Rudolfo Borges Oliveira informou que os últimos ajustes e correções da V1 seriam entregues em breve.

## Próximos passos

- \[Andre Da Silva Cardoso\] Conectar LinkedIn: Conectar-se com Rudolfo no LinkedIn para manter contato profissional.
  - \[Andre Da Silva Cardoso\] Conectar Colegas: Conectar Lucas e Erika a Rudolfo no LinkedIn.
  - \[Lucas Souza\] Custos Solução: Calcular custo para desenvolver solução proprietária de vistoria. Preparar dados para discussão sobre gastos atuais versus desenvolvimento.
  - \[Andre Da Silva Cardoso\] Confirmar Decisão: Confirmar com o gestor que a solução de vistoria própria não será desenvolvida no momento.
  - \[Lucas Souza\] Reunir Fornecedores: Agendar reunião com fornecedores para explorar integração via API ou webhook para comunicação de dados. Incluir pergunta sobre possibilidade de solução embedada e padronização.
  - \[Lucas Souza\] Pingar Zanon: Fazer follow-up com Zanon (Alf) sobre a entrega da autenticação de verificação. Explorar caminho para validação de telefone em Alf.
  - \[Rudolfo Borges Oliveira\] Puxar ABL: Iniciar a descoberta da estrutura ABL para suportar escalabilidade do Pix.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Z4sIgQmJTQmQTEGRVMptDxIOOAIIigIgABgFCA&detailid=standa
