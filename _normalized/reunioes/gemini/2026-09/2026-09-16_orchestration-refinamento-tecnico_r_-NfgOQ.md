---
title: "[Orchestration] Refinamento Técnico"
date: 2026-09-16
datetime_madrid: "2026-09-16 20:12"
datetime_brt: "2026-09-16 15:12"
source: gemini-meet-notes
drive_id: 1nLkDTl9yRf8UYGlwVilJL1aP_sOvt5kVfpAr_-NfgOQ
drive_url: null
owner: null
language: null
guests: [Aurelio Saraiva, Erika Miwa Takahama, Gustavo Bertolino, Kauan Takeda, Marcelo Rodrigues (Marcelinho), Mariana Munari, Mateus Alcova, Raul Sobota, Renan Santos, Ronaldo Dias, Tatiana Nogueira, Vinicius Rodrigues]
absent: [Naionara Ramos De Maceda, Renato Filippelli, Thiago Kido]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-09-16_orchestration-refinamento-tecnico/gemini-r_-NfgOQ.md
raw_id: reu-2026-09-16-orchestration-refinamento-tecnico
---

# [Orchestration] Refinamento Técnico

## Resumo

O encontro definiu a implementação do campo de alienação e fluxos de validação para quitações de financiamento.

**Implementação técnica e validação**
Foi decidido criar um campo de alienação na versão 1 de forma centralizada e booleana. O sistema automatizará a validação quando houver convergência de dados entre a pessoa cliente e a verificação oficial.

**Fluxo operacional de greyzone**
Casos divergentes serão encaminhados para a mesa de formalização para análise manual. A equipe utilizará a consulta de gravame como fonte única de verdade para definir a alienação.

**Ajustes de interface e comunicação**
A tratativa de quitação de financiamento será integrada na aba de garantia existente no backoffice. Mensagens informativas serão adicionadas ao resumo da proposta para mitigar riscos de transparência com clientes.

## Detalhes

- **Implementação do Campo de Alienação para V0 e V1**: Vinicius Rodrigues comentou sobre a proposta da TESC de criar um campo de alienação dentro de detalhes de ativos (AS), apontando que o ideal é criá-lo fora de detalhes para evitar remoções indesejadas por operações de atualização. Como as versões V0 e V1 compartilham uma camada única de banco de dados, Vinicius Rodrigues explicou que sugeriu criar um atributo booleano próximo ao banco e expô-lo como um objeto de alienação na versão V1. Gustavo Bertolino concordou, desde que a informação seja persistida corretamente no banco de dados sem sobreescritas indevidas.
  - **Fluxo Automático de Validação de IQ**: Gustavo Bertolino apresentou o fluxo de validação de IQ (quitações de financiamento externo), explicando que o motor retornará um campo de saída (\`output\`) e, dependendo da política, a atualização da alienação ocorrerá de forma automática ou via tarefa de backoffice. Gustavo Bertolino detalhou que, se houver convergência entre a entrada da pessoa cliente e a verificação do motor apontando ausência de gravame ou presença confirmada em ambos, a política retornará aprovação e o campo de alienação será atualizado automaticamente.
  - **Encaminhamento dos Casos de Greyzone para a Mesa de Formalização**: Gustavo Bertolino explicou que todos os cenários divergentes (greyzone) gerarão uma tarefa para a mesa de formalização, onde a pessoa analista deverá tomar uma decisão sobre a existência de alienação externa. Tatiana Nogueira ponderou sobre os insumos necessários para a análise, enquanto Gustavo Bertolino reforçou que a equipe precisa sinalizar caso falte algum dado para a tomada de decisão. Tatiana Nogueira e Gustavo Bertolino confirmaram que este campo de alienação passará a ser a fonte oficial de verdade para validações futuras.
  - **Alinhamento Comercial e Criação de Motivo Específico para IQ**: Renan Santos esclareceu que, nos cenários onde a pessoa cliente informou uma situação divergente do birô, será necessário realizar um contato de alinhamento comercial. Vinicius Rodrigues e Renan Santos discutiram a criação de um motivo específico relacionado à IQ no contato comercial, permitindo registrar restrições e complementar nas notas da atividade. Vinicius Rodrigues pontuou que o processo envolverá um contato inicial para confirmar se o veículo é financiado e, posteriormente, a solicitação do boleto de quitação após a assinatura do contrato.
  - **Diferenciação entre Gravame Ativo e Intenção de Gravame**: Tatiana Nogueira levantou que a B3 é a principal fonte do Detran, mas Renan Santos e Felipe Lopes Cuore ponderaram que a existência de um gravame ativo nem sempre significa um IQ válido, podendo tratar-se de consórcios ou de uma intenção de gravame. Renan Santos explicou que o fluxo de solicitação de boleto foi posicionado para depois da assinatura do contrato para evitar prazos curtos de vencimento dos boletos de quitação.
  - **Critérios da Política de Contrato para Identificação de IQ**: Felipe Lopes Cuore detalhou que a política de contrato criada por Fernando diferencia um gravame ativo com documento emitido (indicando IQ real) de um gravame ativo sem documento (indicando intenção de gravame). Felipe Lopes Cuore explicou que a intenção de gravame exige que a pessoa cliente resolva a pendência na instituição responsável ou emita o documento para prosseguir.
  - **Execução Manual da Política de Contrato pela Mesa**: Renan Santos e Felipe Lopes Cuore discutiram que, nos casos de greyzone com intenção de gravame, a pessoa analista da formalização precisará executar a política manualmente (extraindo um novo Crio) para reavaliar o status após a resolução da pendência. Felipe Lopes Cuore confirmou que a equipe de formalização já realiza esse tipo de procedimento manual para garantir a obtenção da informação mais recente.
  - **Gestão de Tarefas Abertas e Fluxo Comercial Pós-Assinatura**: Renan Santos e Marcelo Rodrigues (Marcelinho) debateram como lidar com tarefas comerciais que ficam aguardando a resolução da pessoa cliente, avaliando se devem manter a tarefa aberta ou utilizar status de pausa. Renan Santos sugeriu que, caso a pessoa cliente não consiga resolver a intenção de gravame, o lead seja descartado e reiniciado posteriormente, pois manter tarefas pendentes indefinidamente gera complexidade operacional.
  - **Reexecução da Política e Obtenção do Boleto de Quitação**: Felipe Lopes Cuore e Renan Santos detalharam que, após a pessoa cliente resolver a pendência da intenção de gravame, a tarefa retorna para a formalização, a política é reexecutada manualmente e, se aprovada, o canal comercial obtém o boleto de quitação para envio à liberação. Vinicius Rodrigues apontou que esse processo exige o reestudo da modelagem para suportar a reexecução da política de contrato após a assinatura.
  - **Tratamento de Débitos e Decisão sobre o Campo de Alienação**: Vinicius Rodrigues, Gustavo Bertolino e Renan Santos discutiram alternativas técnicas, avaliando se deveriam criar um débito vazio ou manter o campo de alienação (\`alienation\`). Renan Santos defendeu que o uso do campo de alienação baseado no retorno da B3 é mais seguro e evita problemas com campos obrigatórios de boletos vazios, mantendo a regra de que o preenchimento manual no backoffice atualiza o status.
  - **Organização da Interface do Backoffice para a Garantia**: Erika Miwa Takahama manifestou o desejo de evitar a criação de abas separadas na interface para não fragmentar a informação. Gustavo Bertolino e Erika Miwa Takahama concordaram que a tratativa de IQ será integrada na mesma aba existente de garantia, mantendo o campo desabilitado para edição direta, exceto quando acionado pela pessoa analista.
  - **Aviso sobre IQ no Resumo da Proposta**: Renan Santos abordou a necessidade de incluir uma mensagem informativa no resumo da proposta indicando que a pessoa cliente possui IQ, mesmo sem o valor exato definido, para mitigar riscos jurídicos decorrentes de falta de aviso prévio sobre descontos no valor final.
  - **Aviso de Financiamento Ativo na Tela de Revisão**: Renan Santos levanta um risco relacionado à tela de revisão voltada para a clientela, apontando que, quando há débitos e financiamento ativo (IQ) simultâneos, a tela exibe apenas o desconto dos débitos, omitindo o valor pendente do financiamento antes da assinatura do contrato. Gustavo Bertolino confirma a existência do campo, mas esclarece que o valor do IQ não está disponível naquele momento específico. Renan Santos argumenta que, embora a pessoa veja apenas o desconto dos débitos e assine o contrato antes que a equipe comercial entre em contato sobre o IQ, a situação não representa um bloqueio para a entrega, visto que o pagamento não ocorre de forma automática e existe a possibilidade de cancelamento do contrato caso a pessoa recuse. Erika Miwa Takahama sugere consultar Raul, responsável pela estruturação da tela de revisão. O consenso estabelecido é que o ponto não bloqueia a entrega atual, mas a equipe validará com Raul a implementação posterior de um aviso, aplicável de maneira condicional conforme a informação do financiamento de cada cliente.
  - **Atualização de Artefato e Regras para Motores**: Renan Santos solicita que Gustavo Bertolino atualize o artefato com as informações debatidas para direcionar à equipe de motores, substituindo o uso de flag por \*bassin\* e centralizando os dados alinhados previamente com Fernando. Renan Santos propõe encaminhar o material caso Gustavo prefira enviar diretamente. Vinicius Rodrigues questiona se as alterações nas regras aplicam-se exclusivamente à nova esteira. Renan Santos e Gustavo Bertolino confirmam que as modificações são destinadas à nova esteira, embora a política contratual abranja ambas as esteiras. Diante disso, Vinicius Rodrigues sugere confirmar a nova mensagem com a equipe de motores, enquanto Renan Santos reforça que a referida equipe já compreende que as solicitações atendem à nova esteira, havendo necessidade de aplicação de lógicas condicionais.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=gHgOHVUZVIs25_EAJfnQDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
