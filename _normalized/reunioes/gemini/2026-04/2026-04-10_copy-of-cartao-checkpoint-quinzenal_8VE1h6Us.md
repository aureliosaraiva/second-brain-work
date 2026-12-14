---
title: Copy of Cartão - Checkpoint Quinzenal
date: 2026-04-10
datetime_madrid: "2026-04-10 15:08"
datetime_brt: "2026-04-10 10:08"
source: gemini-meet-notes
drive_id: 1YuJKdGZ74Kmn6LezEXpoPlcRCg9ItD_pPVS8VE1h6Us
drive_url: "https://docs.google.com/document/d/1YuJKdGZ74Kmn6LezEXpoPlcRCg9ItD_pPVS8VE1h6Us/edit?usp=drivesdk&ouid=108913238464406425154"
owner: null
language: null
guests: [Ana Lucia, Anderson Goncalves Alves, Andre Sanches Baliulevicius, Camila Maria Goncalves Biancho, Carolina Gancev, Fabio Margulies, Fabio Zveibil, Gabriel Zemuner, Gabriela Marques, Henrique Guimaraes, Joao Matos, Karina Oliveira, Lucas Giampietri, Lucas Rodrigues Madeira, Marcos Masuchi, Romulo Mendes, Sergio Orugian Scudelari Telles, Vitor Ribeiro]
absent: [Ann Williams, Erica De Goes Stols, Guilherme Dekker, Julia Barroso Goncalves, Renato Gonçalves, Ricardo Forcano Garcia]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-04-10_copy-of-cartao-checkpoint-quinzenal/gemini-8VE1h6Us.md
raw_id: reu-2026-04-10-copy-of-cartao-checkpoint-quinzenal
---

# Copy of Cartão - Checkpoint Quinzenal

## Resumo

O encontro debateu o alto risco da cobrança da Tarifa de Cadastro em operações CCB para quitação de faturas e considerou alternativas de receita, focando também em preparações sistêmicas para futuras cobranças.

**Risco da Tarifa de Cadastro (TC)**
Foi decidido que é extremamente arriscado cobrar a TC nas operações de Cédula de Crédito Bancário (CCB) usadas para quitação de cartão, devido à alta probabilidade de o Banco Central se opor. A equipe deve seguir sem a cobrança da TC conforme planejado inicialmente.

**Alternativas para Geração de Receita**
Outras possibilidades de receita, como tarifa de reavaliação de garantia e cobrança de anuidade, foram avaliadas, mas a tarifa de reavaliação foi vista como uma “gambiarra” que exigiria a prestação de um serviço não realizado. A cobrança de qualquer serviço deve ter evidências claras de prestação, sendo discutido o uso de dados e IA para justificar a tarifa.

**Desenho Operacional e Testes**
O sistema será preparado para a eventualidade de se cobrar a TC no futuro, nascendo com valor zero para o Mínimo Produto Viável (MVP), e foi definida a necessidade de formalizar regras de bloqueio e cancelamento de cartões. A equipe deve gerar um primeiro cartão em ambiente produtivo na próxima semana para testes preliminares.

## Detalhes

- **Discussão sobre a Cobrança da Tarifa de Cadastro (TC)**: A equipe discutiu os riscos de cobrar a TC nas operações de Cédula de Crédito Bancário (CCB) usadas para quitar faturas de cartão. O posicionamento do advogado Pedro e da equipe é que seria "extremamente arriscado" cobrar a TC nessa operação, devido ao risco de o Banco Central (Bassem) se opor, o que poderia abrir um precedente para a revisão de outras práticas. A primeira mensagem da equipe é que não se deve seguir com a cobrança de TC conforme planejado.
  - **Alternativas para Geração de Receita (Tarifas e Anuidade)**: Estão sendo avaliadas outras possibilidades para geração de receita, incluindo uma "tarifa de reavaliação de garantia" e a cobrança de anuidade do cartão. Embora a tarifa de reavaliação de garantia pareça viável em princípio, é necessário aprofundar a análise para entender o momento e a forma de cobrança, tomando cuidado para que a nova tarifa não pareça estar diretamente relacionada ao lançamento do cartão. O resumo é que o tema permanece em aberto, mas a cobrança de TC em CCB para quitação de cartão é considerada muito arriscada.
  - **Preparação Sistêmica para Cobrança de TC no Futuro**: Romulo Mendes sugeriu que, embora o assunto da TC seja polêmico, o sistema deve ser preparado para a eventualidade de se querer cobrar a tarifa, mesmo que nasça com valor zero no início. Essa preparação permite a cobrança futura, caso haja sustentação jurídica, e ganha tempo para discussão do tema.
  - **Discussão sobre Tarifa de Reavaliação de Garantia**: A tarifa de reavaliação de garantia foi vista como uma "gambiarra" por Romulo Mendes, pois exigiria a prestação de um serviço que não seria realizado, como a inspeção física do carro, o que poderia ser pior do ponto de vista legal. Gabriel Zemuner complementou que a tarifa seria permitida apenas se houvesse, de fato, a prestação do serviço.
  - **Prestação de Serviço e Justificativa da Tarifa**: Carolina Gancev perguntou se a análise via sistema (checagem Bassem ou Gravame) poderia ser considerada prestação de serviço, mas Romulo Mendes explicou que o Gravame já está com eles e a intenção da TC é analisar o cliente, o que difere da reavaliação do veículo. Foi discutida a possibilidade de usar dados e IA para justificar o serviço (como a reavaliação de imóveis, que é mais fácil de justificar) ou fornecer serviços agregados, embora Romulo Mendes tenha expressado cautela em criar justificativas apenas para a cobrança.
  - **Evidências e Conformidade Legal da Cobrança de Tarifa**: Camila Maria Goncalves Biancho enfatizou que, para qualquer cobrança de serviço, é necessário ter evidências de que o serviço foi efetivamente prestado e que não deve haver nenhuma hipótese de a tarifa parecer atrelada à operação do cartão. Gabriela Marques confirmou que o sistema estará preparado para a TC, que sairá zerada para a CCB do cartão no Mínimo Produto Viável (MVP), enquanto a cobrança para o \*auto equity\* seguirá a política atual.
  - **CCB Mãe e Início de Relacionamento**: Houve uma discussão sobre a cobrança de TC na CCB mãe, onde Camila Maria Goncalves Biancho explicou que, por ser uma abertura de limite de crédito, a TC está relacionada ao início do relacionamento com a SCD. Fazer uma nova operação de crédito dentro de um limite já vigente não se configura como "início de relacionamento", que é o fato gerador do Banco Central, e é o ponto que "machuca a operação".
  - **Discussão sobre Multa de 10% em Caso de Atraso**: Camila Maria Goncalves Biancho mencionou que uma cobrança de 10% em caso de atraso, prevista na CCB, está sendo discutida em paralelo e pode ser levada a um fórum como o Comitê de Risco, junto com o impacto da TC. Romulo Mendes comentou que a legalidade dessa multa de 10% tem sido um tema recorrente, indo e voltando nos contratos.
  - **Serviços de Valor Agregado e Estrutura do Boleto**: Fabio Zveibil sugeriu que, em vez de cobrar uma tarifa, poderiam ser incluídos serviços de valor agregado, como assistência 24 horas ou seguro básico, para adicionar valor ao cliente. Camila Maria Goncalves Biancho informou que o contrato já prevê a possibilidade de "oferta carona", que permite o envio de um segundo boleto junto com a fatura do cartão para a contratação de um serviço adicional.
  - **Recursos para Pagamento de Contas via Cartão de Crédito**: Marcos Masuchi levantou a decisão sobre a habilitação da funcionalidade de pagamento de contas com o cartão, mencionando o risco de o cliente pagar o boleto do \*auto equity\* com o próprio cartão da Creditas. Sergio Orugian Scudelari Telles sugeriu que regras poderiam ser adicionadas no autorizador da Pomelo para negar transações que envolvam a empresa em questão.
  - **Mecanismos de Quitação da Fatura do Cartão via CCB**: Fabio Margulies explicou o processo de quitação da dívida do cartão (quando o cliente não paga a fatura) através da geração de uma CCB, cujo valor é desembolsado via Pix para uma conta de livre movimentação da \*Fintec\*. Esse fluxo garante que a \*Fintec\* tenha os recursos para quitar as obrigações com a bandeira. Karina Oliveira esclareceu que o cliente deve à \*Fintec\* (emissora do cartão), e a CCB quita essa dívida, transferindo a obrigação do cliente para a SCD.
  - **Assinatura da CCB Filhote e Desenho Operacional**: Ana Lucia levantou o ponto da assinatura da CCB filhote, confirmada por Gabriela Marques como sendo feita pela Creditas \*Fintec\*, pois a Pomelo (emissora do cartão) não aceitou assinar, alegando não fazer parte da bancarização da operação. A equipe precisa agora definir o processo operacional dessa assinatura (quem assina, como e o uso da Click Sign), com o risco de ter que começar manualmente no MVP, caso a automatização seja muito complexa.
  - **Comunicação da Origem do Boleto para o Cliente**: Fabio Zveibil questionou se o cliente acharia estranho o nome do emissor nos boletos, uma vez que a fatura do cartão estaria em nome da Creditas, mas a parcela do \*auto equity\* viria de um FIDC. Carolina Gancev sugeriu que a comunicação é fundamental e pode ser feita por e-mail e via \*tooltips\* na experiência, para avisar o cliente sobre os nomes que podem aparecer nos boletos.
  - **Tratamento de Inadimplência na Operação de Cartão e Auto Equity**: Houve uma discussão sobre como tratar as operações de cartão de crédito quando os clientes estão inadimplentes no produto \*auto equity\*, sendo sugerido o trabalho com faixas de atraso e a mescla das políticas de risco. Romulo Mendes enfatizou a necessidade de escrever os procedimentos para evitar confusão devido à complexidade dos detalhes.
  - **Regra do Não Pode Ultrapassar o Dobro do Saldo Devedor**: O limite regulatório de que o valor dos juros não pode ultrapassar o dobro do saldo devedor foi discutido, sendo considerado um "desastre". A expectativa é que, na prática, seja necessário reestruturar rapidamente a operação para clientes que não pagarem, provavelmente combinando taxa e prazo para cumprir a regra. Camila Maria Goncalves Biancho ressaltou que a cláusula mandato é super específica para financiar o saldo devedor da fatura do cartão, e qualquer reestruturação posterior deve ser feita em um segundo momento, com um novo acordo.
  - **Cancelamento de Cartão por Falta de Uso**: Romulo Mendes trouxe a preocupação sobre o cancelamento do cartão por falta de uso (decisão negocial, pois consome Basiléia), citando um caso pessoal com seu cônjuge, reforçando que essa política de cancelamento também deve ser definida. Marcos Masuchi concordou que a regra de cancelamento por falta de uso precisa ser estabelecida.
  - **Geração de Primeiro Cartão em Ambiente Produtivo**: Ana Lucia comunicou que o objetivo é gerar um primeiro cartão em ambiente produtivo na próxima semana para testes preliminares, sem envolver empréstimo, sendo sugerido o teste com algum membro da equipe, como Carolina Gancev, que poderia fornecer feedback sobre a experiência e os sistemas.
  - **Definição de Regras de Bloqueio e Cancelamento de Cartão de Crédito**: Camila Maria Goncalves Biancho detalhou que as regras de bloqueio e cancelamento de cartões de crédito, incluindo a falta de utilização, estão listadas na minuta do contrato. Embora a falta de uso já esteja contemplada, a minuta atualmente não especifica um prazo para o bloqueio devido a essa inatividade. A equipe precisa validar se há alguma condição faltante ou se alguma cláusula é inadequada para a operação.
  - **Formalização de Aprovação de Limite e Testadores**: Romulo Mendes solicitou que a equipe indique por e-mail as pessoas selecionadas e o limite de crédito desejado para fins de teste, garantindo assim a formalização da aprovação. Sugeriu-se que mais de uma pessoa participe, pois o teste não será conduzido individualmente. Ana Lucia esclareceu que este é um teste preliminar, que precede a fase de "Family and Friends".
  - **Preparação para a Fase Family and Friends**: Ana Lucia mencionou que a fase de "Family and Friends" está em andamento e que Gabriela Marques já havia disparado os preparativos. Gabriela Marques confirmou que iria providenciar o envio do formulário para a candidatura de pessoas. Romulo Mendes enfatizou a necessidade de formalizar a aprovação desta fase.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=arfIuxGRUB5rGg-64zm0DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
