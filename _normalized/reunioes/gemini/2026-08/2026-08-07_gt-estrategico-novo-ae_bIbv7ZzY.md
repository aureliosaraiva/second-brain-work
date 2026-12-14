---
title: GT Estratégico Novo AE
date: 2026-08-07
datetime_madrid: "2026-08-07 16:15"
datetime_brt: "2026-08-07 11:15"
source: gemini-meet-notes
drive_id: 1jDpDH99-0chYxvW5Pd3N2G_aD4EcCTDC6EkbIbv7ZzY
drive_url: "https://docs.google.com/document/d/1jDpDH99-0chYxvW5Pd3N2G_aD4EcCTDC6EkbIbv7ZzY/edit?usp=drivesdk&ouid=108913238464406425154"
owner: tatiana.nogueira@creditas.com
language: null
guests: [Andre Sanches Baliulevicius, Aurelio Saraiva, Eduardo Costa, Eduardo Maçan, Fabio Zveibil, Gabriela Marques, Guilherme Dekker, Guilherme Malinski, Karina Lima Guimarães Firmino, Leonardo Cruz, Leonardo Sciola, Lucas Satiro, Lucas Souza, Luccas Speranzini, Paula Carolina Silva, Rafaela Grochewski, Renan Santos, Rodrigo Silva De Carvalho, Ronaldo Dias, Tatiana Nogueira, Vinicius Goromar]
absent: [Ana Lucia, Carolina Gancev, Igor Oliveira, Marcos Masuchi, Renato Gonçalves, Thiago Goncalves]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-07_gt-estrategico-novo-ae/gemini-bIbv7ZzY.md
raw_id: reu-2026-08-07-gt-estrategico-novo-ae
---

# GT Estratégico Novo AE

## Resumo

A reunião abordou quedas operacionais e melhorias estratégicas em jornadas de crédito com automação e ajustes de interface.

**Performance operacional e incidentes**
O desempenho semanal caiu devido a falhas técnicas em fornecedores de dados e biometria. A equipe migrou o tráfego para fornecedores alternativos e prioriza evoluir os mecanismos de contingência automática.

**Estratégia de produto e crédito**
Desenvolve-se a antecipação de débitos veiculares e novas interfaces para edição de propostas. Decidiu-se alterar a nomenclatura de campos de valores para valor solicitado visando maior transparência.

**Evolução com Inteligência Artificial**
Implementa-se um agente de Inteligência Artificial para converter vendas e suportar fluxos manuais iniciais. O projeto utiliza nova infraestrutura tecnológica para integrar atendimentos via WhatsApp e web com transbordo humano.

## Detalhes

- **Visão Geral de Desempenho**: A semana apresentou uma queda na performance comparada ao período anterior, com uma redução de 16 leads fechados para cinco, apesar da entrada de leads ter se mantido similar. A taxa de escolha de propostas caiu de uma média de 28% a 33% para 24%, o que foi atribuído a incidentes técnicos e dificuldades de navegação na jornada.
  - **Aprovação de Renda e Residência**: Houve uma melhoria na aprovação de residência em relação às semanas anteriores, impulsionada pela implementação de uma nova edição de residência. Foi adicionado um campo de "renda mínima" na quarta-feira, permitindo que a operação de formalização verifique a suficiência de renda do cliente mesmo quando o valor comprovado é menor do que o informado inicialmente.
  - **Incidente CarBig Data**: O birô utilizado na política de vistoria apresentou uma taxa de erro de até 50% na sexta-feira, afetando a navegação dos clientes. O problema foi agravado pela exibição indevida de uma tela de "tente novamente", que causava desistências; a equipe corrigiu essa exibição e busca alternativas ou fornecedores secundários para evitar dependência única.
  - **Incidente de Biometria Serasa**: Identificou-se um problema de "loop infinito" na biometria da Serasa, levando à migração de 100% do tráfego para o fornecedor Único, o que resultou em melhoria imediata nos resultados. Discutiu-se a necessidade de evoluir os mecanismos de troca automática (fallback) para serem baseados em taxas de sucesso de aprovação, em vez de apenas gatilhos de erro.
  - **Dificuldades na Documentoscopia**: Observou-se uma baixa conversão e dificuldades técnicas na etapa de envio de documentos, com alta incidência de desistências. A equipe comparou o cenário com problemas similares enfrentados no passado no produto de consignado, levantando a hipótese de que o SDK utilizado possa estar falhando em Webview e necessitando de investigação técnica profunda.
  - **Entrega de Débitos Veiculares**: Está sendo desenvolvida uma funcionalidade para antecipar a entrega de débitos veiculares, integrando a API de Asset para categorizar e pagar débitos automaticamente, evitando a rejeição de leads. Esta primeira versão não contemplará os estados do Rio Grande do Norte e Mato Grosso, devido a limitações de consulta via Zapay.
  - **Experiência de Checkout para Débitos**: A equipe discutiu a estratégia de apresentar o pagamento de débitos como um facilitador de "checkout" e não como um problema, visando reduzir a percepção de decepção do cliente ao ver o valor líquido a receber reduzido.
  - **Edição de Proposta**: Foi proposto permitir que o cliente edite o valor do empréstimo para cobrir os débitos veiculares, se houver margem disponível. O grupo debateu se essa opção deveria ser o comportamento padrão (ajuste automático) ou apenas uma alternativa apresentada ao cliente, com a possibilidade de realizar testes AB para definir a melhor abordagem.
  - **Agente de Vendas com IA**: Iniciou-se um recorte do projeto com a AI Factory para focar na etapa de conversão, onde os clientes possuem maior dor. O agente de vendas terá a capacidade inicial de gerar simulações e condições, orientando o cliente a concluir a jornada no site, com previsão de evolução futura para suportar a jornada completa sem trocas de plataforma.
  - **Transbordo para Consultores**: A estratégia contempla o transbordo para consultores humanos da AI Factory quando necessário, com acesso limitado a funcionalidades de backoffice. A equipe de desenvolvimento está priorizando a implementação da calculadora e escolha de proposta via backoffice para que consultores possam auxiliar clientes sem direcioná-los ao site.
  - **Infraestrutura do Agente**: A implementação do agente de vendas está sendo feita na nova stack de tecnologia (esteira nova) para garantir a continuidade da jornada, ao invés de utilizar a estrutura legada. O objetivo é integrar a multicanalidade, permitindo que a jornada comece no WhatsApp e continue na web.
  - **Interface de Edição de Proposta**: A equipe está desenvolvendo uma nova tela para permitir que o usuário edite o valor do empréstimo e o número de parcelas antes de assinar o contrato. Essa ação disparará uma nova rodada na política de contrato para validar as condições alteradas, garantindo conformidade com limites de valor e pricing.
  - **Terminologia e Cálculo de Proposta**: Houve uma discussão técnica sobre a nomenclatura correta nas telas de proposta, diferenciando o "valor solicitado" do "valor do crédito" (que inclui taxas) e do "valor a receber" (descontando débitos). A equipe ressaltou a importância de garantir que o valor do crédito calculado esteja correto durante a edição.
  - **Ajuste de nomenclaturas no componente de valores**: Para evitar confusões de clientes que poderiam interpretar diferenças de valores como cobranças indevidas, Fabio Zveibil e Rafaela Grochewski discutiram o uso de um modal explicativo. Ficou decidido que o campo "valor do crédito" será alterado para "valor solicitado" como forma de minimizar possíveis reclamações de clientes sobre os montantes.
  - **Visão geral do IQ externo V0**: Ronaldo Dias apresentou a proposta para a versão zero do IQ externo, focada em um fluxo simplificado e manual como entrega inicial. A identificação do valor real do IQ ocorre no final da esteira, durante a aplicação da política de contratos, e não no início, quando o cliente declara o valor no lead.
  - **Fluxo de trabalho e coleta de documentos**: Ao identificar o IQ, o lead é colocado em uma "gray zone" e encaminhado para a mesa de análise, que verifica pendências. Se necessário, o comercial deve solicitar ao cliente documentos como boletos, contratos e extratos, anexando-os no backoffice para que a formalização realize a análise da documentação.
  - **Formalização e quitação via BSP**: A formalização ocorre antes da assinatura do contrato, diferentemente da esteira antiga. Uma vez aprovada a documentação, o cliente assina o contrato e o processo segue para a BSP, onde é realizada a quitação do débito diretamente no banco.
  - **Evolução do processo para versões futuras**: Ronaldo Dias mencionou que, em futuras evoluções, como a V2, o objetivo é implementar níveis de decisão automática para diminuir a dependência da validação manual por parte da formalização. Além disso, pretende-se evoluir para um modelo com apoio de autoatendimento.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=vpKTmrJFXbWEYi6pKGXgDxIYOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
