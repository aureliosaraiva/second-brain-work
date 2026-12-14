# **ð Observações**  

 nov. 26, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjExMjZUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?usp=drive_web&tab=t.ij1t5pa02yt8) 

  
  

### **Resumo**

Reunião analisou quedas na conversão e alinhou frentes de desenvolvimento com tratativas operacionais.  
  
**Queda na Conversão**  
Queda na conversão mensal decorreu de leads travados e alteração de política. Adoção do workflow get version mitigou impactos.  
  
**Validação de Renda**  
Revisão de PR gravou renda confirmada na esteira. Limpeza na low application removeu rendas persistentes.  
  
**Regras de Elegibilidade**  
Discussão abordou troca de flags e regras de elegibilidade legadas. Verificação por placa garantirá resguardo operacional.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Tratamento para leads sem ofertas após confirmação de renda** O descarte automático de leads sem ofertas após a validação da renda foi adotado provisoriamente, ficando pendente um discover com stakeholders para definir o modelo definitivo de contorno de negativa.

  

## **Alinhada**

  - **Limpeza de renda confirmada anterior na aquisição** Ficou alinhado que a renda confirmada de produtos anteriores deve ser limpa assim que um novo lead entra na esteira de aquisição.
  - **Bloqueio pré-gravação independentemente de latência** Ficou alinhado que o bloqueio de validação ocorrerá antes de gravar, desconsiderando preocupações iniciais com latência.
  - **Regra de remoção por contrato ativo na placa** Ficou alinhado que a remoção é obrigatória caso haja contrato ativo associado à placa, independentemente da titularidade do CPF.

  
  

### **Próximas etapas**

  - \[Gustavo Bertolino\] Realizar refinamento: Agendar reunião de refinamento extra ou conversar com Marcelo sobre o detalhamento das cadeias de sinais no orquestrador.
  - \[Mateus Alcova\] Ajustar renda confirmada: Remover a renda confirmada existente e atualizar a versão da pessoa na aplicação de empréstimo.
  - \[Renan Santos\] Analisar automação Harness: Avaliar a viabilidade técnica de automatizar o fluxo do Harness no projeto.
  - \[Renan Santos\] Criar thread IA: Iniciar uma discussão no canal de inteligência artificial para tratar da automação do fluxo entre projetos.
  - \[Erika Miwa Takahama, Tati, Ronaldo Dias\] Explorar cenários negativa: Explorar cenários de contorno para negativa de leads conforme discutido.
  - \[Renan Santos\] Retomar cobertura sniper: Retomar a atuação da equipe de sniper para monitoramento de alertas na próxima semana.
  - \[Renan Santos\] Revisar alertas: Realizar revisão sobre a eficácia dos alertas atuais e necessidade de ação humana para reduzir o volume.
  - \[O grupo\] Investigar causa raiz: Investigar a causa raiz do alto volume de alertas de DLQ.
  - \[O grupo\] Agendar call Cateló: Agendar reunião com o time Cateló para alinhar automação de problemas e alertas.
  - \[O grupo\] Realizar curso Builder: Completar o curso Jornada de aprendizagem Builder disponível no portal.
  - \[Nai\] Investigar divergência pricing: Investigar se o recálculo de preço foi realizado corretamente após a alteração de unidade federativa.
  - \[Erika Miwa Takahama\] Definir interface erro: Organizar a definição da interface e mensagens de erro para o fluxo de garantia.
  - \[Gustavo Bertolino\] Agendar reunião: Organizar uma reunião à tarde para revisar o fluxo do orquestrador. Validar o código com o mapeamento realizado no artefato.
  - \[Marcelo Rodrigues (Marcelinho)\] Criar tarefa no quadro: Criar a tarefa no quadro referente ao back-end de identificação de top-up. Garantir que a pendência esteja registrada para acompanhamento.
  - \[Mariana Munari\] Alinhar layout e texto: Entrar em contato com Érica para definir o layout e os textos exibidos em tela durante o processo. Confirmar as informações visuais necessárias.
  - \[Mariana Munari\] Alinhar retorno do back-end: Conversar com Marcelinho após a finalização da tarefa dele para entender os sinais que serão retornados. Ajustar a implementação de tela baseada nesse retorno.

  
  

### **Detalhes**

**Queda na Conversão e Alteração de Política de Trust**: Ronaldo Dias relatou uma queda na conversão mensal causada por leads travados que não abriram tarefas de backoffice após passarem pelas novas etapas de verificação de documento e biometria. Renan Santos apontou que a alteração de política para Grayzone implementada por Trust provocou o descarte automático de leads que estavam na versão antiga do workflow sem suporte adequado ([00:06:42](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.re7myxe467ac)). Marcelo Rodrigues (Marcelinho) destacou que a renomeação de steps auxilia na identificação de versões e mencionou a subida de correção para impedir a entrada de novos leads em esteiras novas em casos de instabilidade ([00:08:42](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.9encn87nftei)). Gustavo Bertolino e Ronaldo Dias discutiram a adoção do workflow get version para mitigar impactos prematuros no orquestrador ([00:09:48](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.hfywbss4bwqf)).

-----

**Atualização de Dados Profissionais e Orquestração**: Gustavo Bertolino explicou o desenvolvimento de steps específicos para alterações na situação profissional e na renda, além de uma spike dedicada a avaliar como o orquestrador lida com o envio simultâneo de sinais e cadeias em andamento. Gustavo Bertolino planejava alinhar o detalhamento técnico com Marcelo Rodrigues (Marcelinho) em um refinamento extra ([00:10:49](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.nyyay9ogxhj)).

-----

**Desenvolvimento de BFF para Troca de Placa e Bloqueios**: Mariana Munari informou que avançou nas tarefas de desenvolvimento em BFF voltadas à troca de placa, dedicando tempo adicional à compreensão do IT e à troca de colaterais na LAP ([00:13:23](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.stszlfpamn1)). Paralelamente, Marcelo Rodrigues (Marcelinho) analisava regras para restrição de repetições e bloqueio de placas em operações de topup ([00:12:10](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.xv5aeh69ct0r)).

-----

**Validação e Limpeza de Renda Confirmada**: Mateus Alcova relatou estar na fase de revisão e testes de PR para gravar a renda confirmada no início da esteira de skip validation, implementando novas tentativas (retry) em caso de falha ([00:13:23](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.stszlfpamn1)). Mateus Alcova identificou que rendas confirmadas de outras unidades de negócio persistiam na entrada da esteira, exigindo limpeza na low application e atualização da versão de Personal ([00:14:37](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.afzve5fb0nqf)). A discussão incluiu ponderações de Marcelo Rodrigues (Marcelinho), Ronaldo Dias, Vinicius Rodrigues, Gustavo Bertolino e Renan Santos sobre as limitações do creator update na LAP para exclusão de itens de listas e a necessidade de abstrações do tool kit ([00:15:56](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.hgbfsvp3fgly)) ([00:19:33](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.mz8vop3u5tj4)).

-----

**Tratativa de Negativas e Ofertas na Edição de Renda**: Vinicius Rodrigues questionou se um lead deve ser descartado automaticamente caso a mesa confirme a renda e nenhuma oferta esteja disponível para o cliente ([00:27:49](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.mxgq9rwlr0og)). Renan Santos, Ronaldo Dias e Erika Miwa Takahama compararam o modelo automatizado atual com o processo da esteira antiga, em que a equipe comercial buscava contornos de negativa explorando rendas adicionais, troca de garantias ou devedores solidários ([00:28:52](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.xwjdoskstqh9)) ([00:32:27](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.m938hqky54nu)). Erika Miwa Takahama sugeriu realizar um discover posterior com a área de negócios para estruturar esses fluxos de contorno ([00:29:40](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.lcp0mx1s76qb)).

-----

**Gestão de Alertas do Sniper e Automação de DLQ**: Renan Santos apresentou o volume expressivo de alertas operacionais, registrando 1732 alertas em 23 dias, e enfatizou a necessidade de revisar a efetividade e a causa raiz dos travamentos em DLQ ([00:33:59](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.pvvs4pqg3472)). Vinicius Rodrigues detalhou o andamento das conversas com a equipe de Cateló para automatizar o redrive de mensagens e o tratamento de erros em DLQ, visando desafogar a atuação manual da equipe de sniper ([00:36:27](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.8z50n5euilym)).

-----

**Diretrizes do Manifesto Builder e Ciclo de Aprendizagem**: Renan Santos e Ronaldo Dias recomendaram a leitura dos materiais do Manifesto Builder e a realização do curso de jornada de desenvolvimento no Kipon, essenciais para o novo ciclo de avaliação de desempenho ([00:39:12](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.odema1uhjafy)). Ronaldo Dias ressaltou que o conceito de builder abrange a resolução de problemas de ponta a ponta e articulações interpessoais, indo além da codificação ([00:40:47](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.h6kwlewkcl2c)). Em seguida, o grupo tratou de dificuldades para localizar números de matrícula na Sênor e da integração do Kipon com as agendas ([00:41:45](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.pqvtj4ys89jr)) ([00:44:03](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.8sb27ob11z6q)).

-----

**Divergência de UF e Recálculo de Ofertas na Precificação**: Renan Santos e Vinicius Rodrigues analisaram um caso de divergência entre a UF de licenciamento e a UF de emplacamento, apontando que o cálculo do valor máximo liberado (Max) pode não refletir corretamente a nova UF se o recálculo na calculadora e no proposal plan falhar ao considerar o estado correto ([00:44:40](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.eu1l25e0ikvq)). Vinicius Rodrigues alertou que discrepâncias entre estados podem atingir valores expressivos, tornando fundamental o mapeamento técnico desse impacto ([00:47:23](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.rqha8idvja6x)).

-----

**Cronograma e Alinhamento das Frentes de Edição**: Ronaldo Dias conduziu um alinhamento sobre o estágio das frentes em andamento (renda, garantia e dados profissionais) para compor relatórios gerenciais ([00:48:04](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.hxz6u6sbw7kr)). Renan Santos, Vinicius Rodrigues e Gustavo Bertolino avaliaram que a frente de renda confirmada encontrava-se mais avançada, seguida pela troca de garantia, enquanto a edição de dados profissionais e bloqueios exigia investigações adicionais de complexidade ([00:49:05](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.w748li8ubkeo)).

-----

**Tratativas de Repetição e Restructuring na Esteira**: Marcelo Rodrigues (Marcelinho), Renan Santos e Ronaldo Dias discutiram os critérios para identificar e bloquear leads enquadrados em repetição ou restructuring no contexto da troca de garantia ([00:53:26](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.965yh1eqc4sk)). O grupo debateu o funcionamento dos filtros da PQ em relação à combinação de CPF e placa para assegurar o encaminhamento correto dos casos para análise manual de crédito ([00:55:32](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.xvl7rcpa3vb4)).

-----

**Regras de Elegibilidade e Tratamento de Repetições**: Renan Santos e Marcelo Rodrigues (Marcelinho) discutem a troca de flags e a permanência de regras de elegibilidade legadas, incluindo tratamentos específicos para transações de topup e o segundo goleiro ([00:57:50](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.ck8yzkajkgbd)). Gustavo Bertolino esclarece que a esteira nova verifica repetições e permite casos de returning que possuem características similares a first low. Renan Santos sugere evitar modificações na reestruturação e alinhar com a TAT as adaptações necessárias para repasse à NR ([00:58:36](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.t2ya38cm7c3a)).

-----

**Análise de Latência e Classificação Expressa**: Marcelo Rodrigues (Marcelinho) manifesta preocupação com a latência gerada pelo bloqueio realizado antes da gravação de novas chamadas. Renan Santos avalia que atrasos de segundos não representam um problema crítico para o processo no momento. Marcelo Rodrigues (Marcelinho) pondera entre replicar um modelo de classificação avançada ou adotar um formato mais express para a identificação de topup e repetições ([00:59:38](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.pb4mfwn74whx)).

-----

**Validação de Contratos Ativos por Placa**: Renan Santos destaca a restrição de que não é permitido trocar para uma placa que possua contrato ativo, independentemente do CPF associado. Marcelo Rodrigues (Marcelinho) e Renan Santos abordam a dificuldade de busca por placa no ambiente de empréstimos devido à ausência de um ativo único e à possibilidade de múltiplos ativos utilizarem a mesma placa ([01:00:29](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.sid59b5pvk6h)). Renan Santos aponta que a verificação deverá ocorrer por placa de forma independente de referências de ativos para garantir o resguardo operacional ([01:01:12](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.w7qk9jp503r7)).

-----

**Agendamento de Refinamento e Alinhamento de Fluxo**: Gustavo Bertolino propõe realizar uma reunião de refinamento à tarde, com a presença principal de Marcelo Rodrigues (Marcelinho), para checar o fluxo do orquestrador conforme os artefatos mapeados ([01:02:10](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.bm1hkujtkk59)). Renan Santos orienta Mariana Munari a encaminhar dúvidas sobre o fluxo no canal ou agendar reuniões específicas se surgirem novos pontos de bloqueio ([01:02:56](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.dkuw8n4qq5v8)).

-----

**Gestão de Tarefas e Dependências de Desenvolvimento**: Renan Santos verifica o status de criação de tarefas no quadro relativas ao backend de identificação de topup e ao orquestrador ([01:02:56](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.dkuw8n4qq5v8)). Mariana Munari confirma que já mantém uma subtarefa aberta para topups e menciona a necessidade de alinhar com a Érica sobre o layout e o texto a serem exibidos em tela. Renan Santos indica que a atividade de Mariana Munari possui dependência da finalização do backend por Marcelo Rodrigues (Marcelinho) para a validação do sinal de retorno ([01:03:45](https://docs.google.com/document/d/1W-gArsEOEji6eLtKDw_gRxiy8nFrbWqomOoBNAJmmN4/edit?ouid=108913238464406425154#heading=h.tcc039aq9azx)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=n96iEKnzMRxQ6ui4En4NDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 26, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:04**

  

**Marcelo Rodrigues (Marcelinho):** E aí, bom dia.

**Ronaldo Dias:** Bom dia. Tá de bate canal novo.

**Marcelo Rodrigues (Marcelinho):** Agora aqui quase na ofici tá

**Ronaldo Dias:** Aí sim, hein.

**Marcelo Rodrigues (Marcelinho):** aí, né? Ó como ficou as plantas lá fora. Já botaram as plantas ali,

**Ronaldo Dias:** Aí sim,

**Marcelo Rodrigues (Marcelinho):** ó.

**Ronaldo Dias:** hein, mano.

**Marcelo Rodrigues (Marcelinho):** Semana que vem vem a grama.

**Ronaldo Dias:** O importante já tá com a geladeira na casa nova.

**Marcelo Rodrigues (Marcelinho):** Não,

**Ronaldo Dias:** Sem geladeira e acampamento.

**Marcelo Rodrigues (Marcelinho):** ainda não é acampamento ainda.

**Ronaldo Dias:** Ô, pior que eu eu acampei, cara, quando eu fui casar, né, saí do da casa que eu morava, ia paraa nova, eu não falei: "Pô, vou comprar uma geladeira maior, né?" Aí dei embora a minha geladeira e fui pra casa nova esperando a geladeira chegar. A geladeira demorou. É acampamento, cara. Sem geladeira é difícil.

**Marcelo Rodrigues (Marcelinho):** Não,

**Ronaldo Dias:** Sem cama a gente vive. Sem geladeira é complicado.

**Marcelo Rodrigues (Marcelinho):** é difícil, né? É, pegar aquele copão aqui, ó, na stand aqui, ó, cheio de gelo.

  
  

### **00:00:58**

  

**Ronaldo Dias:** O térmico.

**Mateus Alcova:** E aí, turma? Bom dia.

**Marcelo Rodrigues (Marcelinho):** Bom dia.

**Ronaldo Dias:** Bom dia,

**Renan Santos:** Bom dia, Marcelinho tá experimentando todos os cantos da casa.

**Marcelo Rodrigues (Marcelinho):** Não, agora casa nova. Aqui a casa nova passar,

**Renan Santos:** Ah, boa, boa.

**Marcelo Rodrigues (Marcelinho):** ó. Ainda tá coisas de construção. Nem tirei o fogão ainda lá, ó.

**Mateus Alcova:** Aí, Marcelinho, parabéns,

**Marcelo Rodrigues (Marcelinho):** É o forno lá.

**Mateus Alcova:** cara. Que demais,

**Marcelo Rodrigues (Marcelinho):** Valeu.

**Mateus Alcova:** que da hora,

**Marcelo Rodrigues (Marcelinho):** Mas já tem planta, ó.

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** Já tem as plantas ali fora,

**Mateus Alcova:** Aê, cara, que lindo, cara.

**Marcelo Rodrigues (Marcelinho):** ó.

**Mateus Alcova:** Muito bom.

**Marcelo Rodrigues (Marcelinho):** Vai faltar a grana.

**Mateus Alcova:** O sol ele vai eh de manhã

**Renan Santos:** Só san

**Marcelo Rodrigues (Marcelinho):** O sol tá me tourando aqui já.

**Mateus Alcova:** já é de manhã e ele entra na sala aí,

**Ronaldo Dias:** tá Muito

**Marcelo Rodrigues (Marcelinho):** Não é,

**Mateus Alcova:** certo?

**Marcelo Rodrigues (Marcelinho):** ele entra um pouco, tá vendo?

  
  

### **00:01:38**

  

**Marcelo Rodrigues (Marcelinho):** É ali,

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** ó.

**Mateus Alcova:** tá. Olha,

**Ronaldo Dias:** tem uma varanda parece na cobertura na frente.

**Marcelo Rodrigues (Marcelinho):** Ele é na é na verdade é a porta.

**Mateus Alcova:** a sala tem uma varanda. Que legal. Ah, não é garagem.

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** É a garagem.

**Marcelo Rodrigues (Marcelinho):** aqui é a porta da sala.

**Mateus Alcova:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Opa, que tá meio torto aqui. A porta. Nossa, ficou estranha aqui. Aqui é a porta da sala, né? que é tripla assim, ó, de vidro.

**Mateus Alcova:** Sim. Muito legal, cara.

**Marcelo Rodrigues (Marcelinho):** Ela você já vai sai direto aqui que é a garagem, né?

**Ronaldo Dias:** Ó,

**Mateus Alcova:** Da hora.

**Ronaldo Dias:** o Marcelinho mostrou as plantinhas com tanto carinho, cara, que eu acho que ele é o planteiro da casa, hein.

**Mateus Alcova:** É.

**Marcelo Rodrigues (Marcelinho):** Eu vou ter que regar a planta.

**Ronaldo Dias:** Toda casa tem um.

**Marcelo Rodrigues (Marcelinho):** Ainda não reguei. Pior que

**Mateus Alcova:** Olha,

  
  

### **00:02:11**

  

**Ronaldo Dias:** Pô, preciso mostrar para vocês meu meu novo orgulho aqui. É, meu pé de uva tá produzindo aqui em casa, hein.

**Marcelo Rodrigues (Marcelinho):** ó, aí sim,

**Mateus Alcova:** cara,

**Marcelo Rodrigues (Marcelinho):** hein?

**Ronaldo Dias:** E ficou boa a uva,

**Mateus Alcova:** que legal.

**Ronaldo Dias:** hein? Ficou boa a uva.

**Marcelo Rodrigues (Marcelinho):** Olha que legal,

**Mateus Alcova:** É uva a roxa ou roxa.

**Ronaldo Dias:** Uva de mesa. Uva de mesa. Poxa,

**Mateus Alcova:** Legal.

**Ronaldo Dias:** é uva Vênus.

**Marcelo Rodrigues (Marcelinho):** cara.

**Mateus Alcova:** Pênos,

**Ronaldo Dias:** Eh,

**Mateus Alcova:** cara,

**Marcelo Rodrigues (Marcelinho):** Suf. Vinícula suf.

**Mateus Alcova:** o avô da Muito bom.

**Ronaldo Dias:** vi

**Mateus Alcova:** O avô da minha namorada, ele tem também plantado lá e quando nasce o Ronaldo é muito doce, cara. É um negócio diferente mesmo.

**Ronaldo Dias:** Ah, é bom, mano. M.

**Mateus Alcova:** Eu eu queria pegar uma muda e plantar na casa do do meu avô que ele gosta. Aí deu vontade. Mas demora, hein, cara. É um papo de uns 3 anos aí para ficar legal.

  
  

### **00:02:58**

  

**Ronaldo Dias:** Cara, a minha aqui eu tirei o a muda, a minha mãe que tem, né? Na verdade, eu dei de presente para ela faz anos já. Dela é gigantesca.

**Mateus Alcova:** Uhum.

**Ronaldo Dias:** Aí eu fiz a poda lá, que sou eu que podo, né? E plantei num vaso aqui e cara e tá dando. Só que faz uns do levou uns dois anos para começar a dar.

**Mateus Alcova:** Olha aí.

**Gustavo Bertolino:** Yeah.

**Ronaldo Dias:** Então demora um pouquinho mesmo, não é algo bate pronto.

**Mateus Alcova:** Olha,

**Ronaldo Dias:** Tô vendo se eu acho.

**Marcelo Rodrigues (Marcelinho):** Eles falam que o caule é fraquinho, né? Eh, tipo, a raiz e o caule da uva é fraco. Tanto que eu vejo lá o pessoal fazendo enxerto, né? A produção de virícula,

**Mateus Alcova:** olha que bonito,

**Ronaldo Dias:** É um caixinho de uva.

**Marcelo Rodrigues (Marcelinho):** olha só.

**Mateus Alcova:** cara.

**Marcelo Rodrigues (Marcelinho):** Caramba, bem grande, hein?

**Ronaldo Dias:** Nada perto do que dá na minha na minha mãe tá plantada no chão, né? Lá esse ano acho que vai dar pouco porque choveu muito, eh, na época que ela tava florada, na florada ali.

  
  

### **00:03:46**

  

**Ronaldo Dias:** Mas ano passado, cara, eu não sei nem quantos quilos de uva a gente tirou, mano, do uva pro bairro todo, porque já tá gigantesco assim. Toma eh a minha casa da minha mãe tem uma uma laje eh que é acessível andando ali, né? E cara, toma tudo a parte de cima inteira. Sei lá quantos metros tem de planta. A área que ela pega, vira uma cobertura verde ali, sabe? Tipo um pergolado verde.

**Mateus Alcova:** M.

**Marcelo Rodrigues (Marcelinho):** Bom que fica fresca na casa.

**Ronaldo Dias:** É. Então, putz, lá dá muito, cara. Só que a gente tem que ficar ensacando. Os bichos come muito passarinho, né? Ataca. Teve passarinho que fez ninho. É uma loucura. Jabut cabo eu já produzi aqui em casa há bastante tempo. Jabut de cabo e morango eu já tenho uma produção já mais perene. Agora a uva foi o primeiro ano aqui em casa e eu perdi boas par das minhas plantas que eu

**Marcelo Rodrigues (Marcelinho):** อ

**Ronaldo Dias:** tive que levar para campus porque a minha esposa não queria mais planta aqui em casa.

  
  

### **00:04:44**

  

**Ronaldo Dias:** Tinha muito, tinha muito. Aí agora eu não consigo mais comer minhas frutas. Mas eu tinha cereja do Rio Grande que eu gostava. Eh, acerola, que mais eu levei um pé de jambo. Eu nunca comi jambo na vida. Eu tenho, tá lá em Campos lá. Espero que esteja vivo e espero que uma hora dê fruto, porque, cara, eu tô cuidando desde a muda. Deve ter, mano, uns 5 anos. Não deu jambo ainda. E eu não sei se eu gosto.

**Marcelo Rodrigues (Marcelinho):** I

**Ronaldo Dias:** Já pensou se o bagulho é ruim? Eu nunca comi.

**Mateus Alcova:** Tantou o tesouro. Oi,

**Ronaldo Dias:** Ai, ai.

**Renan Santos:** Parte boa do trabalho remoto, né, cara? Se a gente tivesse todo mundo em São Paulo, ia tá todo mundo morando em apartamento, né? ia ter essas histórias aí do sol na cara do Marcelinho ali queimando

**Ronaldo Dias:** P.

**Renan Santos:** ele.

**Marcelo Rodrigues (Marcelinho):** Só na casa ainda não botamos a cortina aqui. Então tô na casa nova aqui, pessoal.

  
  

### **00:05:40**

  

**Marcelo Rodrigues (Marcelinho):** Aqui mostrar a planta de novo.

**Gustavo Bertolino:** Ó,

**Ronaldo Dias:** Ó,

**Gustavo Bertolino:** deu certo a obra, então,

**Ronaldo Dias:** tô tô falando que o Marcelinho é o planteiro.

**Gustavo Bertolino:** hein?

**Marcelo Rodrigues (Marcelinho):** Opa. As plantas estão aí, ó. Ainda falta algumas outras plantas aí. Mas que eu tô na sala, né? Ainda tem tem umas coisas ainda para arrumar.

**Renan Santos:** Por enquanto tá só no cantinho da parede. Daqui a pouco ele pega aquelara inteira ali fazer um pomarzinho.

**Marcelo Rodrigues (Marcelinho):** Não, vou ficar lá na no escritório que eu não fiquei agora porque o ar condicionado tá aqui. Aí eu tô aqui na sala.

**Ronaldo Dias:** Boa.

**Gustavo Bertolino:** Cadê os dog? Tão reunião?

**Marcelo Rodrigues (Marcelinho):** Não tá tão lá em casa ainda não é pet friendly aqui.

**Gustavo Bertolino:** Eu

**Marcelo Rodrigues (Marcelinho):** Muita poeira, muita coisa. Да.

**Renan Santos:** Boa. Vamos começar.

**Ronaldo Dias:** Bora lá. E boa.

**Gustavo Bertolino:** compartilho aqui M.

**Ronaldo Dias:** Quando tá abrindo o board aí, acho que só para comentar, Renan, acho que você matou a charada ali, cara.

  
  

### **00:06:42**

  

**Ronaldo Dias:** E vale a gente ter um cuidado disso. Eh, ontem tava fazendo um deep dive, a gente teve uma queda de conversão ao longo do mês aqui e eu tava investigando o que era e aí fui dar uma olhada,

**Marcelo Rodrigues (Marcelinho):** Quando vezes M.

**Ronaldo Dias:** uma parte dessa dessa queda vem de leades que tinham ficado travados ali.

**Marcelo Rodrigues (Marcelinho):** الله

**Ronaldo Dias:** não tinham aberto uma tarefa eh depois que eles passaram naquele step de os steps novos de verificação de documento e biometria. E acho que o Renan matou a charada. Eu tinha visto eles o o efeito, né? Mas aparentemente foi porque acho que o time de Trust mudou a política para dar Grayzone, só que quem tava no estoque provavelmente passou na nesse step sem tá preparado para um Grayzone. Tava na versão antiga do workflow, provavelmente não abriu tarefa de backoffice. Então, sempre que a gente lançar um break change de um status novo, alguma coisa assim,

**Marcelo Rodrigues (Marcelinho):** Vai,

**Ronaldo Dias:** a gente tem que ter um cuidado com com retroativo. Eh, não foi nosso aqui, né, exatamente, né?

  
  

### **00:07:51**

  

**Ronaldo Dias:** foi Trust que implementou lá, mas acho que fica pra gente também ter o cuidado porque pode acontecer em outros cenários.

**Renan Santos:** A gente tinha esse receio mesmo, cara, quando a gente no começo não queria deixar outros times usar eh fazer fazer orquestrador, porque a gente tinha essa visão, né, de essa dificuldade do workflow

**Marcelo Rodrigues (Marcelinho):** mas a gente tratou isso tanto que o nome antigo ainda continuava diferente. Como que travou isso?

**Ronaldo Dias:** O lead foi descartado,

**Marcelo Rodrigues (Marcelinho):** Porque a gente tem step diferente,

**Ronaldo Dias:** deu grezone e foi descartado.

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** o foi considerado terminal zone desses leídios.

**Marcelo Rodrigues (Marcelinho):** Ah, ele porque assim, a gente tinha um step diferente. Eu acho que o tratamento a gente não percebeu esse detalhe. o tratamento talvez a gente teria que manipular na saída, então para ele dar esse efeito, porque a gente tinha um step separado justamente para isso. Nesse período de transição, a gente não mexe no step, porque a gente não tem como saber se ele tá na no modo antigo e no novo.

  
  

### **00:08:42**

  

**Marcelo Rodrigues (Marcelinho):** Então a gente renomeou o step, o antigo fica com nome antigo, o novo fica com nome novo. Então você consegue saber se a versão antiga ou nova. Acho que faltou esse detalhe aí então na nessa implementação, né?

**Renan Santos:** Isso.

**Ronaldo Dias:** Pode ser. Mas o bom que passar dessa safra aí já estamos mais na normalidade.

**Marcelo Rodrigues (Marcelinho):** O ponto, tá, pessoal, pra gente tomar cuidado é que eu subi aquela correção do bug, tá? Quando tem disponibilidade de top, ele vai deixar de entrar leads novos aqui. Então, se o sistema top uma queda assim e tal, ele vai falar que não é elegível esteira nova, então não entrarão leads na esteira nova.

**Ronaldo Dias:** Beleza.

**Gustavo Bertolino:** Mas aí do problema de trusth, como que foi resolvido? Foi descartado o lead?

**Ronaldo Dias:** Eles, na verdade, ele se descartou automático, né? Aí quando ciclou a safra,

**Marcelo Rodrigues (Marcelinho):** É na transição só.

**Ronaldo Dias:** aí ele segue o barco normal.

**Gustavo Bertolino:** Entendi.

**Ronaldo Dias:** Mas aquele período de quem tava on the fly ali tomou um descarte para quem caiu em GR zone que não foi aprovado.

  
  

### **00:09:48**

  

**Gustavo Bertolino:** Beleza.

**Marcelo Rodrigues (Marcelinho):** Problema é que estendeu um pouco a safra porque a gente tá usando o GAT version, lembra? Aliás, o G version, não, o aquele lá por istive lá, lembra que a gente depreciou no orquestrador? Agora fazendo workflow get version, o impacto é menor porque vão ser só

**Gustavo Bertolino:** É, o register não fica não fica lá no início, né? É isso que tá falando,

**Marcelo Rodrigues (Marcelinho):** exato.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** Exatamente. Agora ele vai ficar lá só na pontinha. Então os leaders que já estavam na esteira, mas não chegaram nessa etapa, eles já vão obter a versão nova. Então agora o estador já tá assim automaticamente tá toda a implementação nova. As chaves que a gente já tem já foi, mas as novas a gente não usa aquele register lá e a gente usa o workflogat version direto no no ponto. E aí meiga muito porque é só o lead que tá naquela etapinha.

**Gustavo Bertolino:** É, a gente não mata o fluxo. pré de maneira prematura, né, para aquele lead que poderia passar já pelo fluxo novo, né?

  
  

### **00:10:49**

  

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** Bom, vou vou dar início aqui, então. Eh, bom, tem essas tarefas aqui em revisão, mas a gente entendeu lá que a gente vai ter um step novo para cada para cada tipo de alteração ali do campo de dados profissionais. Então, se se é alterado situação profissional, vai ter vai ter um sinal ali, vai ter um step específico e para caso da renda alterada vai ter o step correspondente também. Aí eu também criei essa tarefa aqui de essa essa spike justamente para entender melhor ali como que vai ser as cadeias, né? como que elas vão ser, como que elas vão, como que o orquestrador vai lidar com situações em que os sinais são, os dois sinais são enviados e numa num cenário também em que a em que uma cadeia já tá sendo já foi aberta e já tá em andamento. Então, como que como o orquestrador lidaria com isso? Então, eu tô eu tô trabalhando aqui no artefato para deixar isso mais mais redondo.

**Renan Santos:** aqui.

**Gustavo Bertolino:** E a Eu pretendo, eu queria puxar um refim extra hoje ou puxar o Marcelinho ali para pra gente trocar uma ideia sobre esse sobre esse detalhamento que eu tô fazendo, tá?

  
  

### **00:12:10**

  

**Gustavo Bertolino:** Então é isso, esqueci do timer aqui. Vai lá, Marcelinho. Opa, desculpa.

**Marcelo Rodrigues (Marcelinho):** Bom, eh, ah, tá, tá. Eh, eu tô, eu puxei agora até, eh, tava comentando ontem, né, na nosso a criei uma linha mais ali para puxar esse assunto do classificador lá de, eh, quando a gente colocar uma placa, o que, quais placas eu vou precisar bloquear, porque eu tava vendo aqui, na verdade, não é só topup, qualquer tipo de repetição, né? até o R me lembrou disso. Eu perguntei para ele lá do eh o que que a gente trava. Então, conforme a pessoa for alterar a placa lá do veículo, a gente vai ter que avaliar se essa placa pode ser usada, porque se esse lead já for, tipo, ele virar um top, a gente vai ter que orientar aí por outro caminho, não pode seguir com aquela operação, então, sei lá, descartar, enfim. Então, é só essa parte da regra, tá? que eu tô olhando ali. Só um pouco.

  
  

### **00:13:23**

  

**Gustavo Bertolino:** Vai lá, Mari.

**Mariana Munari:** Bom dia. Eu ainda tô seguindo com essa tarefa que tá em desenvolvimento, que é a do a parte do BFF, da troca de de placa. Eu consegui evoluir em uma parte da tarefa, mas acabei precisando dedicar um tempo a mais para entender alguns pontos relacionados ao IT e a parte da troca do colátero na Lap. E aí eu já consegui me direcionar aqui melhor e eu vou continuar trabalhando nessa tarefa ainda hoje. Eu acho que é isto.

**Gustavo Bertolino:** Boa. Olha lá,

**Mateus Alcova:** Boa, galera.

**Gustavo Bertolino:** Mat.

**Mateus Alcova:** Bom dia, pessoal. Eh, bom, do meu lado, eu passei para review e tô iniciando os testes aqui, né, do lead pra gente gravar a renda confirmada dele no início da esteira ali, quando ele é aprovado, né, na incam skip validation ali na na etapa de renda. Eh, vidação da, né? E e aí eu eu descobri alguns pontos, tá? Eh, bom, eh, em caso, como eu tô cadastrando essa renda confirmada em person, em caso de falha ali, eu vou dar, vou tentar mais uma vez mais um retry.

  
  

### **00:14:37**

  

**Mateus Alcova:** Eh, eu não quis colocar em alguma, tipo, em alguma fila, em alguma tentativa ali para até esgotar ou colocar o step como error, porque poxa, a política já retornou approver ali, não faz sentido. Eu quero que o lead siga, né? Eh, só que indo nessa linha, eu quis validar se antigas com a renda confirmada já existente por um outro produto, né, da da Creditas, se ao entrar no nossa esteira, eh, se essa renda confirmada ainda persiste, tá? E persiste, tá? Fiz esse teste, eh, então eu criei a ideia é eh limpar essa renda confirmada dele assim que ele entra na nossa esteira, tá? Assim que a gente recebe o evento ali de acquisition, né? eh, create by acquisition ali. Eh, e aí eu criei a tarefa eh que que eu tô refinando ali a a na parte da low low application. Eh, e a ideia é tentar remover isso e atualizar a versão da Personal, né, de novo, né? Ah, resuma isso, galera, por hora.

**Marcelo Rodrigues (Marcelinho):** É, inclusive fiquei em dúvida se não deveria ser para tudo, tá?

  
  

### **00:15:56**

  

**Marcelo Rodrigues (Marcelinho):** Não só essa informação.

**Mateus Alcova:** Então eu acho que nem nem tudo, tá, Marcelinho, porque informações que o cliente cadastrou mesmo seria ideal a gente manter, né, e não dar um reset, né, senão a gente possa ter alguns problemas eh em algumas verificações automáticas nossas, né, tipo endereço, eh,

**Marcelo Rodrigues (Marcelinho):** Então, mas o que vem do forme? Eu falo zerar a foto da person.

**Gustavo Bertolino:** Eh

**Marcelo Rodrigues (Marcelinho):** e só colocar a informação que foi falada no leformo.

**Mateus Alcova:** Mas a gente tem algumas verificações automáticas no início do fluxo já, né? Não tem. Tem, né? pensando aqui.

**Marcelo Rodrigues (Marcelinho):** Não, mas é que nem nasceu a L application ainda.

**Mateus Alcova:** Ah,

**Marcelo Rodrigues (Marcelinho):** A ideia é que o o person ela é preparada antes de criar L application.

**Gustavo Bertolino:** Orig

**Marcelo Rodrigues (Marcelinho):** Precisa existir a persona, a gente não tem esse cadastro que ele porque na verdade assim, acquisition vai lá e cria essa person, né?

**Mateus Alcova:** isso é ela que cria.

**Ronaldo Dias:** Eh,

**Marcelo Rodrigues (Marcelinho):** que eu tô lembrando.

  
  

### **00:16:49**

  

**Mateus Alcova:** E a gente escuta aqui também para tentar limpar alguma coisa, mas a gente não tá limpando de certa forma, né?

**Ronaldo Dias:** eu acho que sugestão, tá? Talvez eu começaria com a renda, porque a questão do dado de person já existir, talvez fosse algo até desejável em alguns casos,

**Marcelo Rodrigues (Marcelinho):** Então, sabe,

**Ronaldo Dias:** porque você reaproveita alguma coisa,

**Marcelo Rodrigues (Marcelinho):** sabe que Mas sabe qual é receio?

**Ronaldo Dias:** a pessoa vem, toda vez que ela entra, ela dá um reset aqui, não acreditas, né? Renda, beleza, ela vai ter que comprovar e tudo mais, você não não faria sentido manter cada produto tem o seu, mas alguns outros dados eu tenho minhas dúvidas.

**Marcelo Rodrigues (Marcelinho):** É que o meu receio, imagina que a pessoa chegou e colocou um CPF que não é dela, ela consegue puxar informações que ela não tem, entendeu? Quem garante que é ela mesmo? A gente não rodou um lugar também.

**Ronaldo Dias:** É que ela, se ela colocou um CPF que não é dela, ela vai ter que logar, porque ela por mente já tem um account aqui.

  
  

### **00:17:43**

  

**Ronaldo Dias:** Se ela já tem uma person para ela ver qualquer coisa,

**Renan Santos:** O

**Ronaldo Dias:** ela precisa logar.

**Mateus Alcova:** É na etapa de OTP ali não vai dar certo.

**Marcelo Rodrigues (Marcelinho):** É, né?

**Mateus Alcova:** É isso, né, Ronaldo?

**Ronaldo Dias:** É, até antes, na verdade,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Mateus Alcova:** É.

**Ronaldo Dias:** criou o lead, ele cai no login, né?

**Marcelo Rodrigues (Marcelinho):** verdade.

**Ronaldo Dias:** Ele não consegue logar.

**Marcelo Rodrigues (Marcelinho):** Verdade. Ele vai ter que ter um pelo menos algum cadastro, né?

**Ronaldo Dias:** É,

**Marcelo Rodrigues (Marcelinho):** É, então realmente é verdade.

**Ronaldo Dias:** então assim,

**Mateus Alcova:** Ah.

**Ronaldo Dias:** pode ser que seja desejável para algum outro cenário além da renda, mas eu antes de passar o facão em tudo,

**Marcelo Rodrigues (Marcelinho):** É

**Ronaldo Dias:** acho que talvez é uma decisão melhor para tomar mais paraa frente, porque vai que a gente quer reaproveitar alguma coisa e nessa a gente limpa.

**Mateus Alcova:** Вот.

**Marcelo Rodrigues (Marcelinho):** sim,

**Renan Santos:** É um interesse,

**Marcelo Rodrigues (Marcelinho):** até porque vai validar, né, ainda.

**Ronaldo Dias:** Eh,

**Renan Santos:** é, é um interesse recorrente aí, tá, da área de negócio, eh, a gente reaproveitar dados.

  
  

### **00:18:28**

  

**Renan Santos:** Aliás, é um problema que eles trazem muito comum, sabe? A pessoa tem um produto em home, em alto e a gente tem ficar pedindo as mesmas coisas de novo, a gente consegue reaproveitar, né?

**Mateus Alcova:** Boa,

**Renan Santos:** Mas dentro do mesmo produto acontece muito também.

**Mateus Alcova:** boa. Por que disso, tá, pessoal? Eh, porque que eu quis testar isso, né? Se eh no momento que eu fosse eh inserir a renda confirmada na persone falha e mesmo com mais um retroid da falha de novo e ele seguisse assim a na tarefa ali de na etapa de proposal o plan de usar a renda confirmada e usar uma renda confirmada de uma outra BU, né? Então esse é o problema maior, entendeu? Então tem uma sequência de tarefas para seguir, tá? Então,

**Renan Santos:** Угу.

**Mateus Alcova:** a a em seguida já vou pegar essa da Long Application, só tô vendo mesmo, né? Se eu vou usar o put ou personal, é meio meio engraçado o formato, eh, para pagar essa renda confirmada e gerar uma nova versão com tudo, sem a renda confirmada, né?

  
  

### **00:19:33**

  

**Gustavo Bertolino:** Eh,

**Marcelo Rodrigues (Marcelinho):** Isso antes da criação da LAP, onde que a gente vai fazer essa alteração?

**Mateus Alcova:** E,

**Marcelo Rodrigues (Marcelinho):** ACT Lance

**Mateus Alcova:** eu pensei na low application mesmo, Marcelinho, nesses na escuta desse evento,

**Marcelo Rodrigues (Marcelinho):** a

**Mateus Alcova:** mas ainda tô refinando, tá? Não bati o martelo ainda.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** É, é, é porque a criação de da Pson com base nos dados de aquisit já acontece na Lap agora, né?

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Vinicius Rodrigues:** A gente migrou do Autock Lance para lá.

**Renan Santos:** Mas nesse caso aí a gente tá falando de uma um efeito ali de stéplica.

**Marcelo Rodrigues (Marcelinho):** О.

**Renan Santos:** O product vai ouvir step, a step vai me dizer se aquela renda tá confirmada ou não. Nesse caso é um bom product que teria que atualizar, né? O alô não escutaria um sinal disso. Não sei se faz sentido alô fazer a atualização da renda aí.

**Marcelo Rodrigues (Marcelinho):** É que é que Long Application vai ser criada, não é?

**Renan Santos:** Não, ela já existe.

**Marcelo Rodrigues (Marcelinho):** Ah,

  
  

### **00:20:24**

  

**Renan Santos:** A a essa confirmação da renda que a gente tá falando é lá na step de skip validation.

**Marcelo Rodrigues (Marcelinho):** tá. É torço, né?

**Vinicius Rodrigues:** Sì.

**Mateus Alcova:** Isso.

**Renan Santos:** Então eu já tenho até oferta aberta, né, pro cliente selecionar. Na skip validation eu vou esperar o retorno do skip validation da política. política me dizendo que é isento. É nesse momento que eu vou atualizar que tá confirmado. Ja.

**Marcelo Rodrigues (Marcelinho):** É verdade. É porque o assim a gente não pode atualizar personal, né? Tipo, a L application não mexe em person. O application não deve conhecer person.

**Gustavo Bertolino:** É, tem que passar pelo pelo pela abstração do tool kit,

**Mateus Alcova:** Legal, Marcelinho.

**Gustavo Bertolino:** inclusive, né, de de atualizar a person, pegando a foto completa, mergando com que Yeah. com que com o que tem de novo e aí após essa atualização atualizar o ponteiro da da lap. Isso tudo é feito pelo tool kit ali. Então, eh o ideal é que seja feito por algum sistema da BU, a BU chamando essa abstração do to kit para que seja feita a atualização correta em

  
  

### **00:21:15**

  

**Renan Santos:** Так.

**Gustavo Bertolino:** person.

**Mateus Alcova:** Fechado, pessoal. é que eu quis resolver eh na raiz, né,

**Vinicius Rodrigues:** Ah.

**Mateus Alcova:** antes, assim que ele entra,

**Marcelo Rodrigues (Marcelinho):** Mas,

**Mateus Alcova:** assim que cria eh não criar láp,

**Marcelo Rodrigues (Marcelinho):** mas a gente vai precisar fazer isso. Acho, eu acho que precisa ser, não dá para esperar, Renan, porque imagina que a ele vai ver a oferta e a calculadora vai.

**Mateus Alcova:** né?

**Renan Santos:** Mas é que eu não, cara, eu não tenho renda confirmada ainda.

**Marcelo Rodrigues (Marcelinho):** Então, mas eu preciso zerar a renda confirmada da entrada do leit.

**Renan Santos:** Como é que você Ah,

**Vinicius Rodrigues:** Ja.

**Mateus Alcova:** É zerar a renda confirmada de persons anteriores,

**Marcelo Rodrigues (Marcelinho):** É,

**Mateus Alcova:** né?

**Renan Santos:** precisa zerar?

**Ronaldo Dias:** Porque a gente tá priorizando,

**Mateus Alcova:** Assim que ele entra na nossa experiência.

**Renan Santos:** Tá,

**Ronaldo Dias:** a gente tá priorizando a renda,

**Renan Santos:** eu não tinha entendido isso,

**Mateus Alcova:** É.

**Ronaldo Dias:** a renda confirmada agora.

**Gustavo Bertolino:** M.

**Ronaldo Dias:** Se ele já vem com uma preenchida, dá ruim.

  
  

### **00:21:50**

  

**Marcelo Rodrigues (Marcelinho):** isso,

**Mateus Alcova:** Зато

**Vinicius Rodrigues:** Sim,

**Marcelo Rodrigues (Marcelinho):** exato.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Eu acho que em Luan Products é o melhor caminho,

**Renan Santos:** tá?

**Marcelo Rodrigues (Marcelinho):** tá? Logo logo quando a gente manda acionar a LAP para criar from acquisition, logo depois a gente manda zerar.

**Vinicius Rodrigues:** mas não é low products, é é a própria low application. A low application recebe o sinalzinho da que que o lead foi criado em acquisition.

**Mateus Alcova:** Yes.

**Vinicius Rodrigues:** Tá tudo na lap agora.

**Marcelo Rodrigues (Marcelinho):** Isso. Mas a laponta para person. A gente vai ter que atualizar person atualizar depois na lap. Tem uma etapinha antes da gente, logo depois que a gente cria, é, é que se rola um delay nessa atualização, porque na hora que você cria longe,

**Gustavo Bertolino:** Não,

**Marcelo Rodrigues (Marcelinho):** é antes de criar long,

**Gustavo Bertolino:** então se vai ser no é se vai ser no momento no momento zero

**Marcelo Rodrigues (Marcelinho):** acho. Tem que ser antes.

**Gustavo Bertolino:** ali, aí não precisaria dessa abstração do tool kit, vai fazer uma vai gerar uma versão do zero pra nossa esteira de autoecut.

  
  

### **00:22:48**

  

**Gustavo Bertolino:** Então vai criar uma person, vai fazer um update zerado e aí vai criar vai criar lap.

**Marcelo Rodrigues (Marcelinho):** Então, só que esse create for acquisition from acquisition, enfim, vai ter que olhar o código.

**Mateus Alcova:** Ne. M.

**Marcelo Rodrigues (Marcelinho):** Acho que ideal é fazer a atualização da antes de criarquisition, antes de criar application.

**Gustavo Bertolino:** Isso, isso.

**Marcelo Rodrigues (Marcelinho):** E depois que cria o application,

**Gustavo Bertolino:** Exato,

**Marcelo Rodrigues (Marcelinho):** ele starta o fluxo no orquestrador,

**Vinicius Rodrigues:** Mas é isso mesmo.

**Gustavo Bertolino:** exato.

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** É isso mesmo.

**Vinicius Rodrigues:** Quando a gente recebe o sinal deition, cria asset, cria com as duas criadas,

**Gustavo Bertolino:** Exato.

**Vinicius Rodrigues:** cria lap.

**Marcelo Rodrigues (Marcelinho):** Não, mas quem cria é aquisition já,

**Vinicius Rodrigues:** A não,

**Marcelo Rodrigues (Marcelinho):** person. Essa é a ideia.

**Vinicius Rodrigues:** exato. Quando fala criar person é essa essa versão nossa de person que a gente tenta zerar,

**Gustavo Bertolino:** É tipo versão isso.

**Vinicius Rodrigues:** a gente tenta zerar tudo.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** O problema é que o de renda é que é uma lista.

  
  

### **00:23:29**

  

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** Aí o que que a gente fez? a gente a gente eh passou pro CR update uma lista só com a renda informada e a expectativa era que como é uma lista com um item, aqueles outros os itens que não estão ali vão sumir. Mas não é bem assim que tá funcionando do na LAP,

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** ele tá mergiando com o que tem na base.

**Mateus Alcova:** Ele persistiu.

**Marcelo Rodrigues (Marcelinho):** entendi.

**Mateus Alcova:** É, ele mergiou.

**Marcelo Rodrigues (Marcelinho):** Eu acho que isso é um bug até, né?

**Vinicius Rodrigues:** Inclusive falar isso, talvez será que não tem que corrigir eh esse mecanismo do create ou update?

**Marcelo Rodrigues (Marcelinho):** É. Você

**Vinicius Rodrigues:** Como é que você apaga?

**Renan Santos:** Você

**Mateus Alcova:** He.

**Vinicius Rodrigues:** Como é que você apaga então um um um uma um uma uma renda não tem não tem como apagar,

**Gustavo Bertolino:** Yeah.

**Vinicius Rodrigues:** uai. Só você d um lá.

**Mateus Alcova:** É, então por isso que eu falei,

**Vinicius Rodrigues:** É,

**Mateus Alcova:** você vai ter que pegar a versão que o ponteiro da lap tá acusando ali na person,

  
  

### **00:24:07**

  

**Gustavo Bertolino:** M.

**Mateus Alcova:** tirar e dar um put.

**Vinicius Rodrigues:** então, mas esse é o ponto. Você não consegue tirar.

**Mateus Alcova:** Mas verdade.

**Vinicius Rodrigues:** Eu acho que você é você não vai conseg,

**Marcelo Rodrigues (Marcelinho):** não consegue tirar.

**Renan Santos:** não consegue tirar a renda.

**Vinicius Rodrigues:** você não isso.

**Marcelo Rodrigues (Marcelinho):** É.

**Renan Santos:** É isso o problema.

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Se quando você manda,

**Mateus Alcova:** Caraca.

**Vinicius Rodrigues:** toda vez que você manda atualizar renda, você passa um arrei com as rendas. Só que se você se você eh você não passar uma renda específica, não significa que você tá pagando, significa que você não tá atualizando aquela renda na hora que volta.

**Marcelo Rodrigues (Marcelinho):** Isso é como se fosse um pet de uma lista, né?

**Vinicius Rodrigues:** É, é,

**Renan Santos:** Ага.

**Vinicius Rodrigues:** é isso.

**Marcelo Rodrigues (Marcelinho):** É bug isso aí.

**Mateus Alcova:** Ah,

**Vinicius Rodrigues:** É,

**Mateus Alcova:** putz.

**Ronaldo Dias:** É que é um creator update.

**Mateus Alcova:** Bom,

**Marcelo Rodrigues (Marcelinho):** É.

**Ronaldo Dias:** É complexo nesse caso que eu fico na dúvida se pode ter algum cenário que alguém esteja esperando só atualizar.

  
  

### **00:24:45**

  

**Vinicius Rodrigues:** pois é, cara.

**Ronaldo Dias:** Não,

**Vinicius Rodrigues:** Esse é o problema.

**Marcelo Rodrigues (Marcelinho):** É.

**Mateus Alcova:** né?

**Ronaldo Dias:** o eu não lembro como é que ficou na person versão nova.

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Renan Santos:** M.

**Ronaldo Dias:** Na antiga tinha o barra incam.

**Mateus Alcova:** É, é, é,

**Ronaldo Dias:** Ele ainda existe esse conceito,

**Mateus Alcova:** é esse recurso. É esse recurso ainda.

**Ronaldo Dias:** esse recurso,

**Mateus Alcova:** Isso é income ali. Isso mesmo.

**Ronaldo Dias:** ele não tem um delite geral que às vezes

**Mateus Alcova:** Eh, deixa eu ver aqui no Mas eu não notei um

**Ronaldo Dias:** o melhor é ser,

**Mateus Alcova:** ID dele só. Ou notei. Pera aí,

**Marcelo Rodrigues (Marcelinho):** ou type,

**Mateus Alcova:** deixa eu.

**Marcelo Rodrigues (Marcelinho):** podia ser um type, né?

**Mateus Alcova:** Aham.

**Marcelo Rodrigues (Marcelinho):** Barra ou type barra informed, enfim.

**Ronaldo Dias:** talvez teria que dar um delete para depois dar update nesse caso,

**Vinicius Rodrigues:** Ja.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Ronaldo Dias:** se não tiver como ser fil por type, acho Talvez ele vai ter só o delite pelo ID do Wincom.

  
  

### **00:25:28**

  

**Ronaldo Dias:** Tô chutando, não lembro como é que é esse point exatamente.

**Gustavo Bertolino:** Mas eu não consigo, como que é o, qual que é o cenário? Eu não consigo fazer um update com a renda zerada.

**Mateus Alcova:** Isso.

**Ronaldo Dias:** Você não consegue remover itens no creator update.

**Mateus Alcova:** Remover itens do arrei ali de renda.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Mateus Alcova:** Го\!

**Ronaldo Dias:** Quando você manda, ele adiciona, ele não remove o que já tem.

**Marcelo Rodrigues (Marcelinho):** Ele não faz um put,

**Gustavo Bertolino:** Hum.

**Renan Santos:** E a e a renda zerada não é um problema colocar zero confirmado ou

**Marcelo Rodrigues (Marcelinho):** ele faz um pet.

**Gustavo Bertolino:** Olha só.

**Renan Santos:** é ruim porque eu confirmei zero? É ruim, né?

**Ronaldo Dias:** É ruim porque acho que a gente vai ter que ficar diferenciando ser maior que zero,

**Marcelo Rodrigues (Marcelinho):** É ruim também porque zero

**Mateus Alcova:** É ruim,

**Ronaldo Dias:** né? confirmado.

**Mateus Alcova:** ó. Existe um delit sim passando o ID. Eh, então cada renda tem o seu ID ali. Eh, mas o delite ele grava pela V2.

  
  

### **00:26:13**

  

**Marcelo Rodrigues (Marcelinho):** Ixe.

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** é da V1 não tem isso é um recurso da V2.

**Mateus Alcova:** É,

**Vinicius Rodrigues:** Exatamente.

**Mateus Alcova:** e cria na V1, né? Aquisition criar V1.

**Marcelo Rodrigues (Marcelinho):** É, enfim. É, bora, bora voltar para então.

**Mateus Alcova:** Bora,

**Vinicius Rodrigues:** É, bora voltar para dele.

**Mateus Alcova:** bora,

**Ronaldo Dias:** É propós dele.

**Mateus Alcova:** galera.

**Gustavo Bertolino:** Eh,

**Mateus Alcova:** Se não foi mal,

**Vinicius Rodrigues:** É.

**Gustavo Bertolino:** Ja.

**Marcelo Rodrigues (Marcelinho):** atas todo mundo.

**Ronaldo Dias:** Isso aí.

**Mateus Alcova:** mais uma vez trazendo um monte de coisa.

**Renan Santos:** Pode jogar para dois nessa aí, cara.

**Mateus Alcova:** Так.

**Renan Santos:** Eu não mexi nele porque eu tava fazendo meu aquele esquema que eu falei ontem lá que eu tava fazendo uma skill para rodar o harness que aí skill e a ela deveria ouvir alguns sinais. Só que ele me deu um banho na minha filha, ele me falou que tem umas coisas que ele não consegue fazer, teria que fazer esquedo. Ah, já complicou muito, cara. Tem a hora que o próprio Harness fizesse e ele é como é cross é difícil de de implementar.

  
  

### **00:27:05**

  

**Renan Santos:** Então, depois vou ver o que que dá para fazer ou não dá ali.

**Gustavo Bertolino:** Puxa Puxa uma trad lá.

**Marcelo Rodrigues (Marcelinho):** Cuidado,

**Renan Santos:** Eh,

**Marcelo Rodrigues (Marcelinho):** tem que usar o hardness,

**Gustavo Bertolino:** Puxa uma trad lá no no canal de de IA, cara, Да.

**Renan Santos:** é que a cross cara, tipo, o status no nosso projeto,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** o status de code review é code review e outro projeto pode ter outro nome,

**Vinicius Rodrigues:** Ou

**Renan Santos:** porque os outros workflow gira.

**Marcelo Rodrigues (Marcelinho):** Eh,

**Renan Santos:** Aí ele tem que ficar mapeando um por um, tipo, não tem não tem como jogar pro cross lá, esse tipo de coisa, esse tipo de automação. Eh, teria que ser um nível de, p\*\*\*\*, todo time também passar a usar o mesmo board, o mesmo padrão de board, mesmo workflow gira, aí daria para fazer uma automação legal. Eh,

**Vinicius Rodrigues:** Presente.

**Renan Santos:** mas tem a questão do canal também que eu falei, enfim, tava olhando outras coisas lá, mas depois eu dou uma olhada se dá para fazer isso.

**Marcelo Rodrigues (Marcelinho):** eu acho que isso comunica com aquilo que a gente levantou na retro, né, de entender qual o jeito de trabalhar.

  
  

### **00:27:49**

  

**Marcelo Rodrigues (Marcelinho):** Eu também tô sentindo dificuldade nisso. Qual o jeito de trabalhar agora com hardness? Ele não tá se encaixando no jeito que a gente trabalhava.

**Gustavo Bertolino:** Hum.

**Vinicius Rodrigues:** Sim.

**Gustavo Bertolino:** Vai lá, Vin. M.

**Vinicius Rodrigues:** Boa. Eh, então tô tô ainda trabalhando na edição de renda. Simplificou bem o fluxo, já tô com tudo pronto aqui para começar a para subir meu PR e poder testar. Aí só ficou uma dúvida. Eh, hoje eu propuso ao PL rejeito o lead se eh descarta o lead se essa etapa for rejeitada, né? Se a gente não tiver nenhuma proposta para aquele cliente, a gente vai descartar também quando for um quando no fluxo de edição de renda. Vamos supor que o cara, vamos supor que a mesa confirmou uma renda e agora esse cliente não tem oferta alguma. E aí descarta ou temos outra outra

**Renan Santos:** Eh,

**Vinicius Rodrigues:** tratativa com a renda

**Renan Santos:** se a gente não tem nenhuma oferta para aquele cliente,

**Vinicius Rodrigues:** confirmada.

**Renan Santos:** venda confirmada, teoricamente seria um descarte.

  
  

### **00:28:52**

  

**Renan Santos:** Só que pensando em relacionamento, né, que é o que a gente teria na es antiga, a gente pode perguntar pro cliente ainda se ele tem uma segundo, se ele tem outra forma de comprovar renda para subir aquela renda, sei lá, um trabalha mais. O comercial faria isso, tá? A, eu não sei se a gente faria isso de forma sistêmica. Então eu não nesse momento,

**Marcelo Rodrigues (Marcelinho):** Mas nesse Vem

**Renan Santos:** cara, porque o que que o comercial faz? Ele vai fazer, ele vai ser antiga, tá? Ele modifica a renda, vai para crédito, o crédito vai responder lá na linha do tempo, ó, não tem oferta disponível para os clientes. Teoricamente volta pro comercial explicar pro cliente porque ele já tava nesse dessa conversa,

**Vinicius Rodrigues:** Угу.

**Gustavo Bertolino:** M.

**Renan Santos:** né?

**Ronaldo Dias:** um um contorno de negativa,

**Renan Santos:** Então, é,

**Ronaldo Dias:** mas aqui

**Renan Santos:** aí tenho dúvida se a gente faria automático aqui já. É porque o nosso já é automático, né? Se não tiver proposal, ele vai descartar.

  
  

### **00:29:40**

  

**Ronaldo Dias:** Eh, eu acho que é um bom ponto e talvez a gente tem que explorar com a ajuda da da Erika e da Tati. Acho que pro primeiro momento, putz, acho que dá para descartar, tá,

**Renan Santos:** Tá.

**Ronaldo Dias:** minha opinião,

**Renan Santos:** Sim, sim.

**Ronaldo Dias:** mas eu acho que é um ponto relevante a gente ver como que a gente lida com esses contornos de negativa.

**Marcelo Rodrigues (Marcelinho):** Sì. É verdade.

**Erika Miwa Takahama:** Dá para rolar um discover com o pessoal eh na histo

**Ronaldo Dias:** É bom,

**Erika Miwa Takahama:** depois a gente pode falar melhor. Ne.

**Ronaldo Dias:** mas resumo rápido,

**Renan Santos:** Mas acho

**Ronaldo Dias:** né? Vamos dizer que eu tinha colocado lá 10.000 de renda e vai 10.000, talvez eu tenha alguma oferta ainda assim se eu comprovar menos. Eu coloquei 3.000 de renda e aí foi olhar meu meus meus extratos bancários ali chegaram numa renda de 2.000. 2.000 não existe oferta que para de pé para mim hipoteticamente. Nesse primeiro momento a gente vai descartar o lead, só que no cenário da esteira antiga, muito provavelmente o consultor ele ia tentar dar uma estressada com o cliente para ver, ah, você não tem nem nenhuma outra fonte de renda, um aluguel.

  
  

### **00:30:48**

  

**Ronaldo Dias:** um Uber que você faz, uma outra extrato bancário que pode comprovar uma renda adicional.

**Vinicius Rodrigues:** Угу.

**Ronaldo Dias:** Eu acho que é esses cenários de contorno de negativa que a gente não pensou muito.

**Erika Miwa Takahama:** Mas é, mas isso é que você falou é real, realmente acontece, né? E eu não entendi se isso seria uma opção pra gente ou não funcionaria dele tentar adicionar uma renda a mais,

**Renan Santos:** Meu Jesus.

**Ronaldo Dias:** Agora, agora, agora do jeito que eu tô propondo pro time aqui, a gente vai descartar porque a gente não tem nada estruturado de como fazer isso que que a gente

**Erika Miwa Takahama:** tá? Hum,

**Ronaldo Dias:** comentou aí. O ponto é como deveria ser pra gente poder implementar.

**Erika Miwa Takahama:** entendi. Beleza.

**Gustavo Bertolino:** M.

**Renan Santos:** Até um ponto aqui, né? Tipo, se você for olhar pelo valor 5.000 em 60 vezes, beleza que tem juros, vai dar uns R$ 12.000 no total ali, tá? a parcela ficaria, sei lá, em R$ 300, R 400, R$ 500, tipo, eh, bem menor, vamos dizer assim, do que um salário mínimo, né?

  
  

### **00:31:45**

  

**Renan Santos:** Só que acho que a Citas considera uma renda mínima mesmo nesse caso de 1500. Então, tem o cálculo de renda mínima. Se for menor que 1500, eles consideram 1500 como renda mínima. Então, se a pessoa ganha menos que isso, comprova menos que isso, ela não conseguiria uma oferta. E tem outro outras questões em relação à renda. Acho que seria só esse essa visão, né? Tem a questão do comprometimento.

**Ronaldo Dias:** R.

**Renan Santos:** Às vezes a pessoa tem a renda de 3.000, mas ela já tem parte disso comprometido.

**Vinicius Rodrigues:** Ja.

**Renan Santos:** Então o que sobra é menor que 1.00,

**Vinicius Rodrigues:** Problema é isso.

**Renan Santos:** que é o que o caso mais comum, né?

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Esse caso a gente teria que descartar de qualquer forma, a não ser que a pessoa comprove mais renda. Só que a Sela já passou para um processo de comprovação de renda agora, tipo, não tem muito, não vejo muito ganho assim, né? Mas eu concordo com o COVID da Erika, é crédito e comercial e vê que comercial faça esses casos.

  
  

### **00:32:27**

  

**Renan Santos:** Eu sei que eles falam de troca de garantia, tá? É um uma das saídas do contorno ali, porque até a Ia faz isso, tava fazendo inclusive de forma errada no início ali, porque a gente não tinha troca de caneta, ela tava oferecendo pra galera já no início.

**Erika Miwa Takahama:** Não sei se não sei se cai também naquele caso do do Alace ontem de trocar para um sócio, talvez tentar pegar outra pessoa ali e fazer uma troca até de solicitante. Gente

**Renan Santos:** Poderia ser,

**Ronaldo Dias:** Eh Ja.

**Renan Santos:** é, poderia ser, tipo, faz no nome de uma outra pessoa, com meu carro, eu viro garantidor da operação, tipo alguma coisa assim. Yeah. Se fosse, eu falei, se fosse na cidade antiga, a galera ia procurar em cada buraco para ver uma forma de passar esse livro assim para não perder, sabe? Na nova a gente é mais estrito.

**Vinicius Rodrigues:** na antiga. Fala qual CPF da pessoa? Deixa que deixa eu criar o lead aqui. Cria na hora pelo portal.

**Renan Santos:** Esse eles pediram isso ontem,

  
  

### **00:33:13**

  

**Vinicius Rodrigues:** É.

**Renan Santos:** eles pediram criação do vídeo ontem na manual.

**Mateus Alcova:** Caraca, muito bom, velho. Você transforma o L.

**Marcelo Rodrigues (Marcelinho):** Não tem até topap de garantidor na esteira antiga que nem existe no processo assim que eu

**Mateus Alcova:** Caraca.

**Vinicius Rodrigues:** Ah.

**Marcelo Rodrigues (Marcelinho):** lembra que a gente falou bastante disso. Que nome que a gente dá isso daí que o garantidor quer pegar top agora, ele assumir a dívida da pessoa.

**Vinicius Rodrigues:** Isto.

**Marcelo Rodrigues (Marcelinho):** Cara, muito muito doido o negócio.

**Vinicius Rodrigues:** O devedor solidário vira vira vira o solicitante. Depois ele Certo.

**Marcelo Rodrigues (Marcelinho):** Vir solicitante e aí pega a dívida que tava remanescente lá, ele vai ficar para ele essa dívida e ele vai pagar começar a pagar o juiz.

**Renan Santos:** Boa.

**Marcelo Rodrigues (Marcelinho):** e pegar um dinheiro a mais.

**Renan Santos:** Eh, antes da gente fechar aqui, eu tenho três pontos rápidos também. Eh, um é a questão do sniper. A gente fechou, né? Passou para todo mundo lá, né? Ô, ô louco.

**Marcelo Rodrigues (Marcelinho):** Uhum.

  
  

### **00:33:59**

  

**Renan Santos:** Beleza. Eh, tem questão do sniper, tá? A gente tava sem sem ter atuação de sniper nas últimas semanas por conta de ter menos pessoas

**Vinicius Rodrigues:** Угу.

**Renan Santos:** disponíveis. Eh, mas acho que é interessante a gente voltar o P, né? fechar a edição de dados muito possivelmente semana que vem ali, já seria legal voltar a ter alguém com um olhar mais eh direcionado ali para alertas, enfim, principalmente alertas. Acho que a gente tá pecando mais agora ali. Eu dei eu dei uma olhada, não consegui ver no canal ainda, mas eu lembro que antes a gente tava com sniper muito atuante em responder operação, né? Eh, a operação trazendo dúvida, a gente investigando caso ali, parece que deu uma reduzida disso,

**Vinicius Rodrigues:** bastante

**Renan Santos:** então eh eh acho que agora a gente conseguiria dar um olhar melhor para alertas e a gente tem um volume muito grande de alertas, tá? Eu não fiz análise, até falei mais mais cedo com o V ali que tava fazendo uma outra análise que não era isso especificamente e a IAM falou que a gente teve em 23 dias 1732 alertas, o que dá uma média de uns 70 por dia, assim, tipo 74 por dia, que é muita coisa, tá?

  
  

### **00:34:58**

  

**Renan Santos:** Então, realmente isso, mesmo tendo uma pessoa dedicada é muito, eh, não tendo, obviamente bem que a gente ia deixar passar muita coisa. Eu acho que vale ter uma revisão ali de se a gente precisa de tanto alerta a si mesmo, todos eles estão sendo efetivos, todos eles dependem de uma ação humana, como que a gente faz para reduzir um pouco isso? Talvez não levar proleque se não depender de uma ação humana ainda ou só levar quando depender algo nessa linha, tá? Eh,

**Marcelo Rodrigues (Marcelinho):** É, é que eu acho que o difícil é identificar,

**Renan Santos:** mas enfim.

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** Sim, sim.

**Marcelo Rodrigues (Marcelinho):** A gente tem os alertas globais assim, eles ficam apitando. Ah, o que que é? Ah, não, esse aqui pode passar. Não,

**Gustavo Bertolino:** Mas, por exemplo,

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** realmente

**Gustavo Bertolino:** os de DLQ, eu acho que são importantes ali, ó. É que a gente não tá atuando, então eles estão meio que recorrentes ali, né?

**Renan Santos:** é. Então, Del que eu entendo que ele se não tiver atuação humana, ele fica fica preso ali.

  
  

### **00:35:44**

  

**Renan Santos:** A gente não avança. É um lead, é praticamente um lead preso que não consegue avançar, né? Então,

**Marcelo Rodrigues (Marcelinho):** exato.

**Renan Santos:** se eu concordo que tem que ter uma ação manual. Eh,

**Marcelo Rodrigues (Marcelinho):** Mas é o mais que tá pegando.

**Ronaldo Dias:** É, agora o ponto é por que que estamos com tantos alertas de DLQ.

**Renan Santos:** é isso.

**Ronaldo Dias:** Acho que esse seria ponto mais

**Marcelo Rodrigues (Marcelinho):** Exato.

**Renan Santos:** Esse era o segundo ponto, né? Primeiro, revisão de alerta,

**Vinicius Rodrigues:** Угу.

**Renan Santos:** ver se a gente precisa de tudo que tá vindo ali. Segundo, causa raiz, cara, por que que a gente tá tendo tanto problema? É, como resolver, né? Resolver tipo na causa raiz para editar, ter tanto alerta. E mas acho que é mais essa essa visão, tá? Nada que a gente tem que fazer agora, acho que o foco aqui é edição de dados ainda, OK? ali a gente eh deixa de lado um pouquinho ali ou eventualmente quando sobrar um tempo dá uma olhada, mas a partir da próxima semana a gente retoma daí para ter alguém com olhar mais fixo ali nisso.

  
  

### **00:36:27**

  

**Renan Santos:** Não.

**Vinicius Rodrigues:** Aí o ponto, Renan, enquanto tava de férias, o Ronaldo puxou uma conversa com o time de Cateló. Ah, você ia falar? Pode falar então,

**Ronaldo Dias:** Não, mas manda bala,

**Vinicius Rodrigues:** Ronaldo.

**Ronaldo Dias:** manda bala.

**Vinicius Rodrigues:** Eh, o Ronaldo não pode participar, mas eu expliquei ali para eles um pouco do dos problemas que a gente tem aqui. Eh, deu um overview da esteira e aí ficou pendente a gente ter uma outra call, onde a gente vai explicar quais são os serviços que nós cuidamos, eh, de que forma geralmente a gente recebe os alertas, recebe o o a os problemas ali, eh, nos canais. E aí? E aí? Beleza. Essa fase um, eles vão conhecer o problema. E aí eles pediram para a na semana do sniper, toda vez que surgiu um problema novo, a gente puxar alguém deles, sentar para falar assim, ó, é assim que eu resolvo, porque aí eles vão tentar automatizar essa essa essa essa essa abordagem de de para resolver o problema. E aí pouco a pouco a gente vai vai refinando até que a maior parte dos problemas sejam tratados por ele, tá?

  
  

### **00:37:30**

  

**Vinicius Rodrigues:** Então, não podemos esquecer dessa cal porque vai ajudar bastante aí, eh, vai desafogar a gente aqui, né, como sniper.

**Renan Santos:** Boa.

**Ronaldo Dias:** É,

**Renan Santos:** Perfeito.

**Ronaldo Dias:** e o e eles chegaram um nível de automação bem interessante lá para para problemas, alertas, ticket. Então, acho que obviamente a gente talvez deveria tratar na causa raiz, mas, por exemplo, acho que esses casos que é só reprocessar um DLQ ali, eh, o a estrutura que tá montada ali de automação conseguiria lidar fácil com esse tipo de problema.

**Mateus Alcova:** É, vou até e transitar de um step com error para pendo, né?

**Ronaldo Dias:** Eh,

**Mateus Alcova:** Tipo,

**Ronaldo Dias:** Eh

**Vinicius Rodrigues:** Isso. Falei, falei.

**Mateus Alcova:** é que é o isso que é o recessar da DL que faz,

**Vinicius Rodrigues:** É.

**Mateus Alcova:** né?

**Vinicius Rodrigues:** Uhum.

**Mateus Alcova:** Yeah.

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** Exatamente.

**Marcelo Rodrigues (Marcelinho):** então a gente tinha essas coisas, né, de reprocessar de LQ, né, como que ficou lá.

**Vinicius Rodrigues:** Ainda tem ainda, né?

**Marcelo Rodrigues (Marcelinho):** É, então ele já reprocessar essa automática,

**Gustavo Bertolino:** A Gente,

  
  

### **00:38:17**

  

**Vinicius Rodrigues:** Tem tem algum tem eh tem algumas.

**Marcelo Rodrigues (Marcelinho):** não tem?

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** temos uma temos uma automação lá de pegar esses status

**Vinicius Rodrigues:** Desculpa.

**Gustavo Bertolino:** errors e colocar numa num num fluxo específico de reproçamento ali.

**Vinicius Rodrigues:** Isso.

**Marcelo Rodrigues (Marcelinho):** Então esse daí acho que não deveria ter alerta,

**Vinicius Rodrigues:** Em.

**Marcelo Rodrigues (Marcelinho):** certo? Só se a quantidade atingisse certo nível.

**Vinicius Rodrigues:** E is é esse é o problema. Vamos supor que você tem cinco mensagens na no na DLK,

**Renan Santos:** M.

**Vinicius Rodrigues:** você faz o redrive automático. Eh, vai eh se se uma falhar, se o problema não foi resolvido, vai pipocar o alerta de novo, dizendo, é como se fossem mensagens novas chegando da DLQ. E aí a gente vê esse número de de alertas, mas geralmente eh correspondem aos mesmos leaders,

**Ronaldo Dias:** É o mesmo cliente.

**Vinicius Rodrigues:** mas a gente não tem essa, talvez Será, seria interessante seó conseguisse no meio do caminho interceptar e entender eh que lead é aquele para poder fazer uma tratativa mais direcionada, né?

**Renan Santos:** Boa.

  
  

### **00:39:12**

  

**Renan Santos:** Fechou. Esse era um tema, né? Um segundo eh em relação ao Manifesto Builder ali, que acho que foi semana passada, o pessoal trouxe de forma mais ampla. Essa semana teve uns treinamentos aí, umas não é bem treinamento, né? Uma agenda lá para explicar mais ou menos como foi funcionar o processo. Acho que para vocês rolou na terça ali, pelo que eu vi com na agenda do Vini ali, né? Tava conversando com cedo. Eh, quem não conseguiu participar, acho que vale dar morada na agenda. Eles estão, eles explicaram, eu não vi na verdade a porque é eles fizeram agendas diferentes paraa liderança e para contribuição contribor

**Gustavo Bertolino:** Sì.

**Renan Santos:** individual, mas na prática eles vão explicar ali como que é o processo de chequin e enfim de performance do próximo ciclo. Eh, além disso, tem já tá lá no guia da tripulação, né, do Confluence, já tem lá a todo o processo ali, né, que eles explicaram nessa agenda, já tá lá descrito no no formato novo. E tem um curso, esse é curso mesmo que tá no KOM.

  
  

### **00:40:07**

  

**Renan Santos:** Aí o KOM ele agora passa a a pegar aqueles cursos que a gente fazia no learn, acho que aquele lom meio que tá fora, não sei se já já foi desligado, né? Mas a gente passa fazendo o próprio cupom, tem uma sessão ali de cursos e um deles é esse, tá até na agenda a vocês aí. Jornada builder, comece sua jornada de desenvolvimento. Tem o linkzinho ali para fazer esse curso, tá? Acho que é importante também eh dar uma dar uma olhada com com carinho para isso quando sobrar um tempo para fazer o curso ali e ver certinho o que que tem que que abordar. Eu tô trazendo de forma bem genérica porque eu não fiz, tá? Eu fiz essa semana, não olhei o curso, não sei o que que tem lá ainda. Eh,

**Marcelo Rodrigues (Marcelinho):** Qual que era o título lá?

**Renan Santos:** cara,

**Ronaldo Dias:** Cara,

**Renan Santos:** para mim aparece.

**Ronaldo Dias:** eu acho que é o único curso que aparece lá para mim.

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** Ah,

**Renan Santos:** só tem um esse.

  
  

### **00:40:47**

  

**Ronaldo Dias:** Não vai ter muito erro de achar não.

**Marcelo Rodrigues (Marcelinho):** é.

**Mateus Alcova:** Não entrou mais um agora de eh segurança ali de Infosc e tal.

**Ronaldo Dias:** Ah,

**Renan Santos:** Ah, boa. Mas é,

**Mateus Alcova:** Eh,

**Renan Santos:** deixa eu fechar aqui para ver a jornada de aprendizagem builder,

**Ronaldo Dias:** e galera,

**Renan Santos:** ponto de partida. Esse é o nome que tá lá, tá?

**Ronaldo Dias:** acho que esses conteúdos do do Manifesto Builder é legal vocês terem algum tipo de contato, porque o nome às vezes ele induz para entendimento que não é esse entendimento tão simplista, tá? Eh, ser builder na acreditas não é sair codando coisas, porque se fosse todo dever já era builder por natureza. É um conceito, ele é muito mais amplo que isso, tá? também não vou nem me propor aqui a tentar resumir ele, mas, pô, é lá fala bastante de você pegar um problema ponta a ponta, de resolver isso, nem não necessariamente passa por código, isso às vezes passa por, put, interação entre pessoas, alinhamento. Eh, então é é interessante vocês lerem para terem bem claro esse esse conceito novo, tá?

  
  

### **00:41:45**

  

**Ronaldo Dias:** E vai ser muito do que vai pesar na nossa avaliação daqui para frente.

**Renan Santos:** Boa. Eh, a Oi aqui agora da raiz Marcelinho, tem simples movimento e jurando para mim, tá? Mas pode ser que para vocês.

**Mateus Alcova:** F.

**Renan Santos:** aparece algum a um mercador diferente, alguma coisa diferente ali nessa listinha de cursos. Curioso que o link que eu peguei lá do Ah, tá. Putz, aqui não me não me acertei com a ferramenta, né? Isso. São os conteúdos que aparecem para mim. Daí tem uma tab lá do lado, tem uma tab lá em cima que é cursos ali que vai ter os cursos, tá? Acho que é por isso que talvez não tem você não tenha visto com o mesmo nome que eu vi.

**Ronaldo Dias:** É,

**Renan Santos:** Achei bem l\*\*\*\*

**Ronaldo Dias:** agora a gente tá na fase de de aprendizado.

**Renan Santos:** esse equipão para abrir as coisas. Perí,

**Ronaldo Dias:** O o Léo veio me perguntar qual que era o número de matrícula dele que ele não tava achando.

  
  

### **00:42:32**

  

**Ronaldo Dias:** Vou dizer para vocês que penei um bocado, viu? Não achei.

**Mateus Alcova:** É, c\*\*\*\*\*\*,

**Marcelo Rodrigues (Marcelinho):** Tem que pedir pro Cláudio,

**Ronaldo Dias:** Falei para ele pegar dolerite dele.

**Marcelo Rodrigues (Marcelinho):** né?

**Mateus Alcova:** tem que me cloud. Não,

**Marcelo Rodrigues (Marcelinho):** Pede pro Cláudio aí.

**Mateus Alcova:** acho que tá na senor, né?

**Marcelo Rodrigues (Marcelinho):** Solta.

**Mateus Alcova:** Eu acho que tá na senor,

**Marcelo Rodrigues (Marcelinho):** M.

**Mateus Alcova:** Ronaldo.

**Ronaldo Dias:** Então, na sior tem no olerite,

**Mateus Alcova:** Ah, legal. Boa.

**Ronaldo Dias:** só que só a pessoa tem acesso ao próprio lerite.

**Mateus Alcova:** Faz sentido. É,

**Ronaldo Dias:** Eu não tinha como ver por ele.

**Mateus Alcova:** faz sentido. Faz muito sentido.

**Ronaldo Dias:** Mas é uma informação que eu eu como gestor achei que eu deveria ter, né? Pô, não sei o número de matrícula de vocês,

**Marcelo Rodrigues (Marcelinho):** A, então na organização, será que não tem também?

**Ronaldo Dias:** cara. Eu revirei do avesso, eu não achei e tentei perguntar pra ia dele lá, mas aquela ia lá da Sener também, só por Deus.

  
  

### **00:43:11**

  

**Mateus Alcova:** Ah, você fala no ergonograma aqui, Marcelinho, tipo na

**Marcelo Rodrigues (Marcelinho):** Isso é organograma. Eh, geralmente nesses links tinham, né? Mas cada vez muda o sistema, ficou perdido também.

**Ronaldo Dias:** É, eu tinha no Alina, que eu usava bastante e no o Cut Rox morreu. Agora é o Kipon.

**Marcelo Rodrigues (Marcelinho):** Eu

**Gustavo Bertolino:** E as coisas que ficavam lá,

**Ronaldo Dias:** Eh, até onde eu sei seriam migradas.

**Gustavo Bertolino:** tá?

**Ronaldo Dias:** Talvez já tenham sidos.

**Gustavo Bertolino:** Hum.

**Ronaldo Dias:** Já migrou,

**Mateus Alcova:** Uhum.

**Ronaldo Dias:** eu acho.

**Marcelo Rodrigues (Marcelinho):** acho que sim. Eu vi alguns dados já aqui com

**Ronaldo Dias:** Mas boa, gente. Deixar o Rena pro terceiro ponto dele, que eu também tenho um e tá no mudo.

**Marcelo Rodrigues (Marcelinho):** Inclusive o Kip é muito bom, viu? Recomendo aí a galera que tá fazendo on essas coisas ali, colocar lá, né?

**Ronaldo Dias:** Eu não tô tão regradinho,

**Renan Santos:** Boa.

**Ronaldo Dias:** mas tem gente que tá regradinho comigo e realmente é é interessante.

**Renan Santos:** É, eu não vi vantagem ainda, tá?

  
  

### **00:44:03**

  

**Renan Santos:** Depois eu quero entender. Vou ver com o Marcelinho, porque o Marcelinho já colocou as dele lá. Aí eu olhei e falei: "Ah, não sei, quero quero ver alguém que já tá usando".

**Marcelo Rodrigues (Marcelinho):** Ele integra contra tu agenda. Isso que eu acho legal. Se você bota para gravar aqui,

**Renan Santos:** Mas,

**Marcelo Rodrigues (Marcelinho):** ele já puxa e já bota lá.

**Renan Santos:** mas ele pega o conteúdo e bota lá o conteúdo também do que você conversou.

**Marcelo Rodrigues (Marcelinho):** Isso é só bota ele. Eu ainda não fiz isso, tá? Mas ele, ó, tem uns menus lá que ele já faz isso. Você clicará,

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** ele puxa. Eu

**Renan Santos:** eu pergunto porque todas as que aparecem para mim nenhuma tem conteúdo,

**Ronaldo Dias:** Ja.

**Renan Santos:** nenhuma, por isso que para mim ainda não não entendi utilidade assim, tá tudo vazio. Eh, mas se ele realmente agrupar as coisas ali, acho que daí é legal de forma automática. automaticamente.

**Marcelo Rodrigues (Marcelinho):** não sei porque que eu esqueci de gravar gravar

  
  

### **00:44:40**

  

**Renan Santos:** Boa. Vou testar alimentar.

**Marcelo Rodrigues (Marcelinho):** o transcrição. No.

**Renan Santos:** Pô, terceiro ponto mais rápido daí é um eu tava falando com a Nai ontem de um caso que chegou para sujeitos da questão da alteração de UEF, tá? UF divergente lá. O ontem a gente conversou que aqui, né? ontem, ontem ontem ontem, lembro, agora que a a gente tem uma regra de precedência na precificação que olha o F que tá em adversá de AS, que é nosso F de licenciamento. Eh, só que o caso que ela pegou foi feita o cadastro da UEF de licenciamento com estado diferente do estado que tava no do emplacamento. É, só que a precificação ainda pegou o embargamento, então era Distrito Federal novo, o anterior era Goiás e a precificação ainda aparece como Goiás. Na no próprio no próprio backoffice lá tem uma tela de pricing que fala o F usada no cálculo, coisa assim, ainda tava go lá, tá de Goiás. Aí eu pedi paraa Na investigar só se a se o recálculo foi feito efetivamente eh em log e tal e aí trazer para cá se ela pegou um se o problema perso, tá?

  
  

### **00:45:49**

  

**Renan Santos:** Aí talvez ela traga acho que vai indique mais um save daí para ela procurar ali.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** Acho que você tava com mais contexto, mas talvez ela traga aqui,

**Vinicius Rodrigues:** Sim.

**Renan Santos:** tá?

**Vinicius Rodrigues:** Ah, diferente. É, tem que ver se se o se o se a simulação que foi feita com a nova placa foi de fato efetivada na Lap, né? A gente tem que registrar aquela nova simulação na Lap que foi a oferta a nova oferta escolhida.

**Renan Santos:** Pode ser que tenha faltado alguma coisinha.

**Vinicius Rodrigues:** E também tem um tem tem que ver se se não mas acho que é da oferta escolhida. Tem o Max também, né? Mas o acho a gente no backof a gente não mostra isso porque o

**Renan Santos:** Mas é um bom, mas é um bom ponto. Max muda se eu trocar o F.

**Vinicius Rodrigues:** muda você a gente o valor liberado muda de acordo com a UF, né?

**Renan Santos:** Então, talvez,

**Vinicius Rodrigues:** Lembra que é?

**Renan Santos:** será que eu será que eu não tinha que fazer uma um recálculo de oferta lá no proposal plen mesmo quando

  
  

### **00:46:33**

  

**Vinicius Rodrigues:** É,

**Renan Santos:** terá?

**Vinicius Rodrigues:** foi então é foi o que a gente conversou esses dias, né? que a gente lembrou desse gap que o valor liberado ainda continua como se fosse a placa como se fosse a UEFA anterior.

**Renan Santos:** Eh, pra maioria dos casos talvez ainda seja pouca diferença, mas pode pode rolar alguma diferença que a oferta suma. Só que na hora de recalcular essa oferta lá na na calculadora, se ele ainda se o Max ainda não tá considerando a oferta com a UF certa,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** ele ainda vai continuar mostrando uma oferta que é inválida.

**Vinicius Rodrigues:** Isso aí o que que vai acontecer na hora que ele quando ele chegar na revisão de propó, se por acaso se ele tiver tivesse acesso à calculadora de novo, quando ele tentasse pro máximo, a gente não ia conseguir calcular a a o tem um máximo lá liberado para ele, mas se ele tentar simular com aquele valor não vai rolar porque ele tem um valor menor. Então, mas a vantagem, Renan, é que geralmente o F divergente é tratado já depois de formalização, tá?

  
  

### **00:47:23**

  

**Vinicius Rodrigues:** Geralmente, tá? Eh,

**Renan Santos:** Não,

**Vinicius Rodrigues:** não é sempre,

**Renan Santos:** não, não rola o recálculo, mas a gente, mas vou dar um exemplo, tá? Revisão de dados. Usuário pode escolher uma oferta nova ali,

**Vinicius Rodrigues:** mas aí já Ah, tá, pode crer.

**Renan Santos:** vai quando ela quando ela rodar a oferta vai pegar pelo max.

**Vinicius Rodrigues:** É verdade. É,

**Renan Santos:** O max tá, sei lá, R$ 600,

**Vinicius Rodrigues:** não é não um bom ponto.

**Renan Santos:** R$ 600 diferença.

**Vinicius Rodrigues:** Inclusive, revisão é depois dessas dessas tratativas que acontecem na política de contrato, quando tem alguma pendência.

**Renan Santos:** Isso eu acho que é menos crídico agora porque acho que são menos casos que não dá para repristicar e mesmo cara conseguem baixar um pouquinho ali, é pouca diferença de valor normalmente,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** né? Mas é algo pra gente deixar mapeado porque vai precisar do propos também,

**Vinicius Rodrigues:** Eh,

**Renan Santos:** né? Sempre troc.

**Vinicius Rodrigues:** lembrando que pode Eh, pode pode chegar a R$ 650 de diferença,

**Gustavo Bertolino:** F.

**Vinicius Rodrigues:** tá?

  
  

### **00:48:04**

  

**Vinicius Rodrigues:** Entre entre dois estados.

**Renan Santos:** Beleza.

**Ronaldo Dias:** Boa,

**Renan Santos:** Era isso.

**Ronaldo Dias:** galera. Aqui é só para pegar um feeling com vocês. Eh, eu vi que a gente tá em múltiplas frentes abertas aqui. Eu acho que a gente tá olhando para todas as edições, provavelmente,

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** Sim.

**Ronaldo Dias:** porque tem renda com Mati e com Vini. Acho que algum nível até com o Marcelinho, né? Também a Mari tá vendo a troca da garantia e o G tá vendo a Boa. Perfeito.

**Marcelo Rodrigues (Marcelinho):** É, na verdade eu tô no de garantia

**Ronaldo Dias:** Garantia. Ah, tá. Está de garantia também. Perfeito. E o Gus tá vendo o de edição de dados profissionais. Aí, pergunta de milhões aqui, né? Eu estou entendendo que a gente está um pouco mais avançado na de renda ou é uma leitura equivocada?

**Vinicius Rodrigues:** Tem duas fases de renda, né? Renda confirmada, a gente termina hoje tudo, inclusive tudo,

**Ronaldo Dias:** Tá legal.

**Vinicius Rodrigues:** o orquestrador e já o refluxo para pro cliente.

  
  

### **00:49:05**

  

**Renan Santos:** อ

**Vinicius Rodrigues:** Aí tem a renda, a renda informada que tá com Gus, que aí ele pode falar, mas aí é um pouco mais complexa, né? porque envolve a análise de crédito e outras questões ali.

**Ronaldo Dias:** Boa. Mas acho que só pra gente pegar uma cronologia, porque muito provavelmente eu vou ser pingado pelo pelo agente do do Mazuk até o fim do dia para atualizar um reporte que a gente faz sexta-feira. Eh, então eu já levaria por mente esses updates que a gente já entrega uma parte parcial aqui do da de renda. Qual que vocês acreditam que deve sair na sequência aqui?

**Renan Santos:** Esse primeiro item aqui, cara, que é o que o Vini comentou ali, o tarefa de renda é o que já tá mais na boca do gol ali.

**Ronaldo Dias:** Perfeito. E aí depois dele temos alguma ideia? Eu acho que deve ser o de renda ainda.

**Renan Santos:** A gente tem as como feature como feature

**Ronaldo Dias:** Ou será que o próximo de renda ou

**Gustavo Bertolino:** Ja.

**Renan Santos:** completa vai ser só esse aqui agora, porque a o Gustavo já tá,

  
  

### **00:50:06**

  

**Ronaldo Dias:** tá?

**Renan Santos:** acho que pelo que eu vi ali eh code review, né, Gustavo, dessa primeira aqui, só que essa primeira é só a edição em tela, ela depende desse dois e daí é spike que tá com Gustavo também.

**Vinicius Rodrigues:** M.

**Ronaldo Dias:** Tá. E ela acaba também afetando a parte da garantia, acredito eu, né?

**Renan Santos:** Não, não diretamente não.

**Gustavo Bertolino:** Não.

**Ronaldo Dias:** Não.

**Renan Santos:** Garantia dá para puxar já na sequência semqueios aqui, tá? A garantia ela vai,

**Marcelo Rodrigues (Marcelinho):** M.

**Renan Santos:** ela já é mais clara para nós, né? É análise de crédito, talvez crédito manual ali, proposal player e escolha de oferta obrigatoriamente porque a garantia troca,

**Gustavo Bertolino:** Sì.

**Renan Santos:** né? Então, tudo que fazer.

**Vinicius Rodrigues:** Ah, tá. Ah, tá. Só troca de garantia, né? Não, não. Quando vira tua p

**Renan Santos:** Ah, isso. Ignorando esse topup do topup.

**Ronaldo Dias:** É,

**Gustavo Bertolino:** Что?

**Renan Santos:** Daí a gente tem que tratar,

**Marcelo Rodrigues (Marcelinho):** Isso é

**Renan Santos:** que é o que o Marcelinho tá fazendo como erro.

  
  

### **00:50:48**

  

**Vinicius Rodrigues:** Ah,

**Ronaldo Dias:** é bloquear o top,

**Vinicius Rodrigues:** legal,

**Ronaldo Dias:** né?

**Vinicius Rodrigues:** legal que vocês dividiram. Boa. Faz sentido mesmo.

**Marcelo Rodrigues (Marcelinho):** repetição como um todo.

**Ronaldo Dias:** Então,

**Marcelo Rodrigues (Marcelinho):** Na verdade, eu coloquei pop aí,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** mas depois discutindo a repetição como um todo.

**Vinicius Rodrigues:** Boa.

**Ronaldo Dias:** então,

**Vinicius Rodrigues:** Maravilha. Yeah.

**Ronaldo Dias:** será que seria mais certo dizer que o próximo da fila seria da garantia enquanto a gente vai avançando mais esse outro fluxo da da renda.

**Renan Santos:** Acredito que sim, cara.

**Marcelo Rodrigues (Marcelinho):** Eu

**Renan Santos:** a gente conseguiria entregar garantia acho que antes desse aqui, que esse aqui é mais complexo por conta dos dois fluxos e e a questão de a gente ter que ter o risco de alterar duas coisas ao mesmo tempo e oador lidar com isso lá. Então tem mais estudo necessário aqui pro segundo.

**Ronaldo Dias:** Ah.

**Gustavo Bertolino:** É, e essa primeira essa esse esse bloco um, ele depende do ele tem acoplamento com bloco dois aí, tá?

**Renan Santos:** Isso aí eu

  
  

### **00:51:34**

  

**Marcelo Rodrigues (Marcelinho):** acho que garantia dá para paralelizar um pouco mais, tá?

**Renan Santos:** garantir

**Marcelo Rodrigues (Marcelinho):** Porque tem a questão de que a gente tem que fechar ali com a Érica, como que vai ser a interface ali para falar: "Olha, você não pode botar essa placa.

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** é o Eu entendo que o Vini terminando aqui, ele tá puxando, ele viria para cá, tá?

**Vinicius Rodrigues:** É, já posso apoiar alguém.

**Renan Santos:** Eu garantia já já para fazer o fluxo da PC.

**Vinicius Rodrigues:** Exato.

**Marcelo Rodrigues (Marcelinho):** Acho que vai querer até uma outra linha, então, né? Será que porque front bff tá muito amplo, né? Yeah.

**Renan Santos:** É que é edição de tela, né? Seria equivalente a esse aqui, né? Ei dados na tela no backofice, que é esse front BFF que a gente colocou que já tá com a Mari, né? A Mari tá puxando o front tcha que tá indo pro review e o BFF que é o que ela tá em desvolvimento ali agora. Mas isso,

**Ronaldo Dias:** Talvez vale só uma uma para uma tarefa pro pros bloqueios.

  
  

### **00:52:16**

  

**Marcelo Rodrigues (Marcelinho):** Ah,

**Ronaldo Dias:** Talvez frontback.

**Renan Santos:** isso. Ah,

**Marcelo Rodrigues (Marcelinho):** isso é de retorno de bloqueio.

**Renan Santos:** e daí essa, daí essa aqui que Ah, entendi que você falou,

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** Marcelinho. Você tá fazendo do back uma regra para dar o erro, mas ainda teria tela,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Renan Santos:** né? Tá.

**Marcelo Rodrigues (Marcelinho):** exato. Tem o front dele lá que tem que discutir como que vai ser o layout.

**Renan Santos:** você parar

**Marcelo Rodrigues (Marcelinho):** Que que a gente mostra de mensagem? Eu vou passar o link da lap que tá envolvida nessa parada aí. Provavelmente vai precisar. Ó, já teve um ativo, tá? Tá fic.

**Renan Santos:** 3 Ah, tá. Deixa eu fazer igual fiz assim um pouquinho melhor dividido aqui.

**Erika Miwa Takahama:** Eh, mas essa parte aí do das mensagens de erro seria logo em seguida a gente puxar,

**Renan Santos:** Já daria para fazer. Agora a gente já vai puxar na na sequência de quando finalizar esses aqui,

  
  

### **00:53:26**

  

**Erika Miwa Takahama:** tá? Só,

**Renan Santos:** tá?

**Erika Miwa Takahama:** tá,

**Marcelo Rodrigues (Marcelinho):** É,

**Erika Miwa Takahama:** vou me organizar aqui para para já definir certinho.

**Marcelo Rodrigues (Marcelinho):** e ele é premissa na entrega de garantia, né? A gente vai ter que fazer isso. A gente não vai poder ligar a garantia enquanto não tiver essa trava, né?

**Renan Santos:** Sim. Não dá para trocar uma garantia que possa ser top. Eu não entendi a questão da repetição, você falou, Marcelinho, porque topup é o problemático, né? Porque se for uma repetição de segunda garantia,

**Gustavo Bertolino:** Так.

**Renan Santos:** eu até poderia usar placa. O problema é que eu eh não, não tem problema,

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** porque eu talvez tenha que passar para uma reanálise de CR.

**Marcelo Rodrigues (Marcelinho):** Oh.

**Ronaldo Dias:** Ja.

**Renan Santos:** Vai para Só para análise de crédito na prática,

**Ronaldo Dias:** vai passar nesse caso.

**Vinicius Rodrigues:** Угу.

**Ronaldo Dias:** Vai.

**Renan Santos:** né?

**Ronaldo Dias:** É. E já tá preparado para dar greay zone lidar na mesa ali com repetição,

  
  

### **00:54:05**

  

**Renan Santos:** Acho que sim.

**Ronaldo Dias:** né?

**Renan Santos:** Não, toda repetição. Ah,

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** não tenho certeza,

**Marcelo Rodrigues (Marcelinho):** mas repetição é fluxo de repetition,

**Renan Santos:** cara.

**Ronaldo Dias:** É isso que a gente precisava confirmar.

**Marcelo Rodrigues (Marcelinho):** lá é o fluxo de repetition todo apartado.

**Renan Santos:** Então, não é que ele tá apartado, né? A gente hoje não pega lead que a gente identifica lá no na PQ, lá na etapa de PQ, que é repetição, a gente não traz peceira nova. Aí a gente tá falando de um lead que eu não vi que é repetição lá, chegou aqui, não vi, não era, né? Porque era outra placa. chega aqui, ele passa a ser repetição. Eh, eu até posso tratar ele,

**Marcelo Rodrigues (Marcelinho):** Is

**Renan Santos:** só que obrigatoriamente eu tenho que passar para uma análise manual de crédito. É por isso que a gente não fazia antes. Agora eu já tenho análise manual. Aí o processo para mim é o mesmo que já vai acontecer aqui. De qualquer forma, eu jogo paraa política.

  
  

### **00:54:43**

  

**Renan Santos:** A polí aí o que o Ronaldo falou, eu tenho que identificar se a política já sabe ver se esse lead é repetição para ele poder derivar pra mesa. Pela lógica que a gente vai desenvolver agora, a gente sempre vai derivar pra mesa, vai sempre jogar para política e derivar pra mesa, certo?

**Marcelo Rodrigues (Marcelinho):** Aqui eu acho que eu falei errado. Repetição não é restructuring. Eu quis dizer do guarda-chuva de restructuring.

**Ronaldo Dias:** reestruturat não.

**Renan Santos:** Ah, beleza.

**Marcelo Rodrigues (Marcelinho):** Repetição.

**Renan Santos:** Daí, entendi.

**Marcelo Rodrigues (Marcelinho):** Eh, é isso,

**Renan Santos:** PAP ou outra coisa de reestruturação que é uma placa já com contratativa

**Marcelo Rodrigues (Marcelinho):** isso. Esses a gente tem que bloquear, né? É porque repetição é que isso que é complicado, era o nome antigo, a gente chamava isso de repetição, não é mais não. Agora preciso relembrar, mudar isso. Porque assim, eu o que eu vi lá, tá, eu acho que a gente não tem problema tão grande desse ponto de reestruturação, porque se eu tiver, independente, eu tava até pensando nisso, né?

  
  

### **00:55:32**

  

**Marcelo Rodrigues (Marcelinho):** Independente da placa, não vai cair nenhum lead que já tenha um contratativo, certo? Se ele já tem um contrato ativo, ele já não é eh algum tipo de

**Ronaldo Dias:** É que acho que para ser top tem que ter a combinação CPF e placa,

**Renan Santos:** Ele é a ressutura

**Ronaldo Dias:** não é?

**Marcelo Rodrigues (Marcelinho):** Mas o filtro lá já não corta tudo isso fora. nosso filo da APQ, DV dele.

**Renan Santos:** é que aqui não tem aqui não tem o filtro, né? Na APQ eu não trago para cá. Se eu alterar algum dado aqui, que é o no caso é a placa, eu não tenho mais esse filtro da PQ aqui atuando,

**Ronaldo Dias:** Ah\!

**Vinicius Rodrigues:** Ne. Ne.

**Ronaldo Dias:** Ah\!

**Renan Santos:** né?

**Ronaldo Dias:** Mas acho que o ponto do do Marcelinho,

**Gustavo Bertolino:** Eu

**Ronaldo Dias:** Renan, eu não sei como é que tá o filtro lá na PQ, mas se ele olha pra combinação CPF e placa para ver se é uma repetição ou se ele olha só pro CPF ou só pra placa de forma isolada,

  
  

### **00:56:18**

  

**Renan Santos:** Perfeito.

**Ronaldo Dias:** porque se for só o CPF já filtraria lá no começo.

**Renan Santos:** Faça da

**Marcelo Rodrigues (Marcelinho):** Isso filtraria tudo.

**Ronaldo Dias:** Não que a gente não deveria tratar, mas eh é que talvez quando a gente liberar lá a gente poderia não não precisaria da trava, ajustar a trava aqui.

**Marcelo Rodrigues (Marcelinho):** Eu acho que não tá bloqueando, tá? Eu acho que tá entrando restructur na nossa esteira suspeito, porque a única verificação que a gente olha é top e provavelmente na PQ eles não conseguem ver se for muito recente, que é o caso furou, lembra aquela aquele bug?

**Ronaldo Dias:** Tem o é que tem o pós PQ,

**Renan Santos:** Você

**Ronaldo Dias:** tem um filtro lá de repetition do core. Agora o que ele olha e como ele olha, não sei.

**Renan Santos:** lembra,

**Marcelo Rodrigues (Marcelinho):** Tem o filtro repetition no core.

**Renan Santos:** Gustavo? Você lembra naquele? Não se ti para você. que fizeram aí, né? A questão de desviar a repetição,

**Vinicius Rodrigues:** อ

**Renan Santos:** né? A repetição a gente não traz para besteira nova.

  
  

### **00:57:04**

  

**Renan Santos:** A gente faz isso depois desse dessa marcação de topo lá do como é que era o nome? Segmentação de repetição. É isso que a gente usa para identificar que é repetição,

**Gustavo Bertolino:** É, a gente a gente a gente verifica, a gente faz a chamada para top para justamente verificar qual que é a segmentação daquele lead.

**Renan Santos:** certo? Então é pela regra da esteira antiga lá, Marceria, mesma regra que tinha lá.

**Marcelo Rodrigues (Marcelinho):** Então, mas eu acho que a gente só olha top ifap, pelo que eu lembro aqui no preciso pegar de novo.

**Renan Santos:** Não, não é toda a repetição,

**Gustavo Bertolino:** Não.

**Renan Santos:** cara.

**Gustavo Bertolino:** No.

**Renan Santos:** Toda a repetição, tudo que é repetition a gente desvira não traço para este aqui. A gente faz, a gente inclusive assim, a gente fez isso lá atrás porque a gente não tinha análise manual de crédito. Hoje a gente já não precisa tráfico, a gente já tem análise manual de crédito. Só tem que garantir que o motor consegue saber que é repetição para poder jogar para manual.

  
  

### **00:57:50**

  

**Renan Santos:** É o único motivo da gente não ter trocado flag ainda, tá?

**Marcelo Rodrigues (Marcelinho):** É porque naquela correção de bug que eu fiz lá, eu lembro que tinha tava ifitop, por isso que eu falei.

**Renan Santos:** Mas não imprimentação de

**Marcelo Rodrigues (Marcelinho):** dentro do da lá no legado quando ele aprova na PQ ainda tem uma regrinha de eligibilidade lá que é o segundo goleiro, né? Porque podem vazar alguns leades recentes de top realmente. É tanto que foi esse o problema do bug. Ele tem um if lá dentro lá que ele só olha top.

**Renan Santos:** Mas dá uma olhada se não tem outro, cara. Esse só top pode ser que seja até do próprio time lá de de reestruturação que foi feito, sabe?

**Marcelo Rodrigues (Marcelinho):** Não foi nosso. Ah, entendi,

**Renan Santos:** Porque foi nosso isso que eles fizeram por causa de top para não passar top

**Marcelo Rodrigues (Marcelinho):** entendi. Pode ser o time que sim.

**Renan Santos:** ali. O nosso era repetição que era o caso lá, tá? Porque não era só top o nosso nosso case,

  
  

### **00:58:36**

  

**Gustavo Bertolino:** É exato. A gente verifica se a repetição,

**Renan Santos:** era qualquer repetição.

**Gustavo Bertolino:** se era, se for repetição, a gente não deixa entrar na esteira nova. Aí, tanto é que a gente deixa passar returning, que é um caso em que o lead é tem as mesmas características de um first low.

**Marcelo Rodrigues (Marcelinho):** Entendi. É porque assim o ainda tem ainda que tivesse esse tratamento global, a gente ainda tem um caso que é quando a pessoa era garantidora, sabe? do topup garantidor.

**Renan Santos:** É, aí sim.

**Marcelo Rodrigues (Marcelinho):** Topup do garantidor. Então a gente tem aí os risquistos para tratar.

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** Então acho que essa checagem ainda precisa existir, mas acho que simplificaria. Só vamos ver aqui então.

**Renan Santos:** é, o ideal para nós é tentar evitar o máximo qualquer modificação relacionada à reestruturação, né? Tipo, é mais garantia obviamente ali eh que tenha tem esses goleiros, né, pra gente não modificar. Mas o que precisa adaptar, cara, a gente combina com a TAT para passar para NR.

  
  

### **00:59:38**

  

**Renan Santos:** NR atua quando for o interesse deles tá desvia eu

**Marcelo Rodrigues (Marcelinho):** Sim.

**Renan Santos:** concordo

**Marcelo Rodrigues (Marcelinho):** É que como o negócio vai ser simples, eu entendo que vai ser simplão, né? Essa chamada que eu abrir na tela para falar: "Olha, eu quero alterar essa placa". Então, antes de gravar, a gente vai bloquear, certo?

**Renan Santos:** antes de gravar

**Marcelo Rodrigues (Marcelinho):** Então, aí eu tô preocupado com essa questão da latência, né? Yeah. Então, por isso que eu tô vendo aqui pra gente, se a gente pudesse enxugar isso daí sem entrar muito com detalhe, a gente seria mais rápido em responder.

**Renan Santos:** Mas não tem problema, cara. Como é se levar ali segundos para dar um retorno, sem problema, não é problemático.

**Marcelo Rodrigues (Marcelinho):** Sim,

**Renan Santos:** Não precisa se preocupar com isso agora que eu quero dizer.

**Marcelo Rodrigues (Marcelinho):** entendi.

**Gustavo Bertolino:** Oh.

**Marcelo Rodrigues (Marcelinho):** Não, beleza. Eu tô em dúvida se eu boto aquela replico aquela ideia que a gente já tem lá de classificação mais avançada ou se eu faço um negócio mais express, sabe?

  
  

### **01:00:29**

  

**Marcelo Rodrigues (Marcelinho):** Pra gente. Aí ele faz o raio X, ó. Isso aqui é popup, isso aqui é repetição, isso aqui é não sei o quê. Mesmo tem esses bloqueios.

**Renan Santos:** É, eu não, eu olharia, é que é f\*\*\*, né? Porque a gente olha paraa segmentação que é mais fácil, né? Mas para mim é o que você é o contrativo, cara. Eu não posso trocar para uma placa que tem contrativo daquela placa,

**Marcelo Rodrigues (Marcelinho):** É, né?

**Renan Santos:** independente de se é do meu CPF ou CPF diferente,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** porque hoje a gente não aceita, né, para evitar, porque a gente não vai tratar isso, a gente não vai ter como tratar isso de qualquer forma na Arceira nova ainda. Então, eh, se tiver um contrato ativo com aquela placa, independente de quem seja a pessoa, tem que tirar. Só que eu lembro que o pessoal falou que é é difícil fazer isso, né? Porque não tem uma busca por placa em lowan lá para para saber.

**Marcelo Rodrigues (Marcelinho):** Exato.

  
  

### **01:01:12**

  

**Marcelo Rodrigues (Marcelinho):** Foi exatamente isso que foi levantado aqui.

**Renan Santos:** Você tem,

**Marcelo Rodrigues (Marcelinho):** O óculos. Primeira coisa que ele falou.

**Renan Santos:** é isso. Eh, é, vai, vai ser chato mesmo de, de descobrir que é um problema que papá tenta tá resolver lá ou cara, ners lanet vai placa lá,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** né,

**Marcelo Rodrigues (Marcelinho):** é sim.

**Renan Santos:** para sofrer menos aqui, porque a gente fica deduzindo,

**Marcelo Rodrigues (Marcelinho):** Porque a trita é que não tem um asset único,

**Renan Santos:** né?

**Marcelo Rodrigues (Marcelinho):** né? O asset não é que nem o person fala pelo pode ter os acetos diferentes com mesma placa.

**Renan Santos:** Ah, entendi o problema. Sim, sim. É,

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** mas se a placa é a mesma,

**Marcelo Rodrigues (Marcelinho):** não, isso tem que mandar placa média para isso de falta.

**Renan Santos:** é,

**Marcelo Rodrigues (Marcelinho):** Então,

**Renan Santos:** quer dizer,

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** ele vai ter que olhar por placa independente do do assent de de qualquer referência. Acho que mais para resguardo nosso agora, obviamente para uma implementação de tipo para tratar isso, p\*\*\*\*, eu tererei que entrar no detalhe, vê se o asset é o mesmo, vê se tem mais uma placa com mesmo ter um pouquinho mais de cuidado, né?

  
  

### **01:02:10**

  

**Renan Santos:** Boa, fechou. Então pra gente poder focar aí,

**Marcelo Rodrigues (Marcelinho):** Что?

**Renan Santos:** o Gustavo falou que queria um mini refim, Gustavo, fica à vontade para marcar ali. Eu provavelmente não vou ter agenda, Ronaldo, Tati, mas acho que a gente é menos relevante aí. Aí você vê quem que precisa chamar,

**Gustavo Bertolino:** Да.

**Renan Santos:** se só Marcelinha, quem que precisa ter ajudado, fica à vontade para puxar a agenda. Eh, e se tiver alguma dúvida que ali que a gente puder ajudar, tiver alguma dúvida mais que eu ou tát possa ajudar, manda ali no canal e ou no meu na minha DM ali, como eu já tô cheio de mensagem, demora um pouco para ver canal, mas eu dou uma olhada daí,

**Gustavo Bertolino:** Uhum.

**Renan Santos:** tá?

**Gustavo Bertolino:** Beleza.

**Renan Santos:** Mas de agenda mesmo eu não vou conseguir participar hoje.

**Gustavo Bertolino:** É, eu vou puxar essa agenda à tarde e aí eh vou deixar todos como opcionais ali, mas vai ser eh mais necessário a presença do Marcelinho pra gente fazer um double check ali no no fluxo do orquestrador mesmo.

  
  

### **01:02:56**

  

**Gustavo Bertolino:** É baseado no que eu desenhei aqui para aquelas questões de, ah, can o step e pego o novo sinal e gera um step de novo. E aí eu preciso, eu só quero pegar o código agora e validar com o que eu fiz aqui de mapeamento no meu artefato, tá?

**Renan Santos:** Boa, fechou.

**Gustavo Bertolino:** Aí vou criar essa agenda T.

**Marcelo Rodrigues (Marcelinho):** О.

**Renan Santos:** Beleza. Aí, Mari, se tiver com dúvidas ainda lá, eu vi que você falou que já tirou as dúvidas, já destravou. Se surgiu alguma dúvida nova ali do fluxo, alguma coisa em relação à e tal, eh, manda também lá, fica à vontade. Ou igual Gustavo tá fazendo, puxa uma agenda com alguém aí para para destravar, tá? Se surgir algum novo ali.

**Mariana Munari:** Beleza,

**Renan Santos:** Aí,

**Mariana Munari:** obrigado.

**Renan Santos:** só para variar aqui, Marcelinho, você criou a tesca disso aqui já, você tá fechando. Essa aqui é o back da identificação de top, né? Olha aí,

**Marcelo Rodrigues (Marcelinho):** Cria aí tá no bord lá que eu tô agora.

**Renan Santos:** essa aqui não tem ainda que a gente vai ter que criar.

  
  

### **01:03:45**

  

**Mariana Munari:** Eu

**Renan Santos:** E essa do back aqui também não tem, né? O a parte de orquestrador do que a Mari tá fazendo ou já tem teste, sabe? Mari, você já tem uma teste pro back?

**Marcelo Rodrigues (Marcelinho):** para canvi.

**Mariana Munari:** acho que não.

**Marcelo Rodrigues (Marcelinho):** Ah.

**Renan Santos:** Não,

**Gustavo Bertolino:** Ja.

**Renan Santos:** o Vini vai puxar na sequência aqui.

**Marcelo Rodrigues (Marcelinho):** Ah. V que log.

**Renan Santos:** É, deixa ver aqui logo. Mas a gente já combinou dele puxar quando ele finalizar de cima ali. Mas se quiser puxar também, vocês sabem que você acho que tá com vendoas coisas ali, tá ali boa.

**Marcelo Rodrigues (Marcelinho):** É, tô vendo. É bom. Se dar tempo eu puxo. A gente vê.

**Renan Santos:** Então é mais alinhamento vocês para criar tesca porque ela ainda não tem. E essa aqui, Mari, acho que vale puxar também na sequência. Vou colocar teu nome que é é uma Isso é

**Mariana Munari:** Sim, acho que vai ser dependente da minha. E eu já eh desculpa,

**Renan Santos:** uma

**Mariana Munari:** falar que eu já tinha deixado uma subtesquec aberta para parte de topatos,

**Renan Santos:** Ah, fechou. Se for subteseque pode manter, não precisa criar nada novo, tá? Eh,

**Mariana Munari:** tá?

**Renan Santos:** só cobra a Érica lá daí para ver a questão de layout, texto,

**Mariana Munari:** Угу.

**Renan Santos:** o que que a gente vai mostrar em tela ali quando rolar o tá?

**Mariana Munari:** Вот.

**Renan Santos:** E a tua depende dessa do Marcelinho também, tá? essa aqui, porque você precisa saber o sinal que o back vai retornar ali para poder mostrar em tela. Então vou deixar para baixo aqui, mas a linha com o Marcelinho também quando ele finalizar. Show. É isso. Bom dia para nós aí.

**Mateus Alcova:** Bom dia,

**Renan Santos:** Sigamos.

**Mateus Alcova:** pessoal.

**Renan Santos:** Alo.

**Gustavo Bertolino:** Valeu,

**Mateus Alcova:** Fechou. Valeu,

  
  

### **A transcrição foi encerrada após 01:05:18**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr