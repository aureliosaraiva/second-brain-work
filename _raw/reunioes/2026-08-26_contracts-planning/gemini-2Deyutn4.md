# **ð Observações**  

 ago. 26, 2026

## **\[Contracts\] Planning**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Planning](https://calendar.google.com/calendar/event?eid=M2tjOTdwdGNjMTZ2c2ZuZW1namZuNDlrMXNfMjAyNjA4MjZUMTgwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?usp=drive_web&tab=t.qxl8q5q4oyij) 

  
  

### **Resumo**

Reunião focada na priorização de fluxos da C\_C\_B\_ mãe e planejamentos estratégicos para o próximo trimestre.  
  
**Prioridades e Integrações Estruturais**  
A equipe definiu a reestruturação da C\_C\_B\_ como prioridade máxima operacional. Ficou decidido o desacoplamento da lógica de ativação de Contracts para o contexto de empréstimos, centralizando as regras de negócio.  
  
**Status do Cronograma Trimestral**  
O grupo confirmou a entrega de 80 por cento do planejado para o terceiro trimestre, incluindo integrações e migrações de A\_P\_I\_. Os esforços atuais concentram-se na transição da Sociedade de Crédito Direto para a Creditas Fintec.  
  
**Ajustes Finais e Pendências**  
Discussões sobre a quitação externa indicaram viabilidade técnica para integração via A\_P\_I\_ no Banquinho. O time validará pendências remanescentes antes da conclusão das diretrizes do período.

  
  

### **Decisões**

## **Alinhada**

  - **Estudo de migração para API 3.0** A equipe decidiu conduzir um estudo sobre como migrar outras estruturas que utilizam o componente Contracts para a versão 3.0 da API.
  - **Escopo da migração SCD definido** A equipe alinhou que a migração da SCD para a Creditas Fintec será tratada como um estudo de viabilidade (spike) para preparação da base técnica, e não como uma execução de migração imediata.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=XVmxRdz30pqrUNLhihf2DxIQOBEBMgUIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=XVmxRdz30pqrUNLhihf2DxIQOBEBMgUIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Guilherme Malinski\] Definir Integração Template: Auxiliar na definição do caminho a seguir para a integração do template de CCB Mãe na esteira.
  - \[Guilherme Malinski\] Alinhar Bloqueios CCB: Atualizar a thread e contatar Gabi sobre os bloqueios de CCB Mãe na nova arquitetura de Auto.
  - \[Renato Filippelli\] Enviar Thread: Enviar a thread de CCB Mãe para Henrique acompanhar o progresso do tema.
  - \[Guilherme Malinski\] Estudar Disponibilização Contratos: Investigar o fluxo técnico necessário para disponibilizar contratos assinados diretamente no aplicativo.
  - \[Guilherme Malinski\] Estudar Migração CCB: Analisar o fluxo e os requisitos para a migração da CCB Mãe para o novo contexto de aplicação.
  - \[Guilherme Malinski\] Mapear ganhos mensais: Realizar o levantamento com Malu para verificar os ganhos de originação contratual.
  - \[O grupo\] Iniciar migração SCD: Utilizar o refinamento para mapear os requisitos da migração do SCD para a Creditas Fintec e definir etapas de trabalho.
  - \[Guilherme Malinski\] Alinhar fluxo externo: Conversar com Tati sobre as etapas do processo de IQ externo. Confirmar os requisitos para visualização e download de boletos no sistema.
  - \[Guilherme Malinski\] Comunicar fluxo externo: Enviar atualização sobre o processo de IQ externo no canal da equipe após validação.

  
  

### **Detalhes**

  - **Pressão de Prazos e Cartão de Crédito em Produção**: Natan Rodrigues De Oliveira levantou uma questão sobre o status do cartão de crédito em produção e qual time estaria exercendo mais pressão, se o de cartões ou o de reestruturação de CCB. Renato Filippelli esclareceu que a prioridade recai sobre a equipe de CCB, pois a reestruturação destravará diversas frentes e reduzirá custos operacionais. Natan Rodrigues De Oliveira concordou com a ponderação sobre a identificação das prioridades ([00:02:58](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.s2klmku3tbgd)).
  - **Contrato Base e Operações no Gravame**: Renato Filippelli comentou sobre a estratégia de adotar um contrato base para viabilizar operações sem a necessidade de intervenções manuais no gravame. Natan Rodrigues De Oliveira pontuou que o ideal é receber todas as condições, templates e documentos necessários, sem que a responsabilidade de decidir sobre aditamentos recaia sobre a equipe de contratos. A discussão seguiu com concordâncias mútuas sobre o alinhamento futuro do fluxo de negócios ([00:06:35](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.ji0dcpv4zoxp)).
  - **Monitoramento de Comportamento Sistêmico e Alinhamentos**: Renato Filippelli relatou a identificação de um comportamento sistêmico anômalo no MDO com leads recorrentes na funcionalidade "empurrada", que originalmente tratava-se de um caso de exceção transformado em funcionalidade ([00:08:36](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.tsmcw98w5smn)). Guilherme Malinski juntou-se à reunião posteriormente, explicando o atraso devido a um atendimento de saúde por dor de garganta ([00:12:59](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.49yo0u2jppel)). O grupo também comentou sobre notificações inesperadas de aplicativos de sistema nas máquinas de trabalho ([00:13:38](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.tvf1tmasjudn)).
  - **Atualizações de Endereço de Gravame na Plataforma BSP**: Guilherme Malinski informou que Maicon Barbosa Fiuza entregou o endereço do gravame, permitindo concluir a tarefa no roadmap para persistir o endereço no front-end para consulta do histórico de ouvidoria. Guilherme Malinski destacou que o processo do gravame utilizará prioritariamente o endereço do asset, recorrendo ao residencial caso o primeiro esteja ausente. A alteração foi comunicada previamente a Raquel e Titol, recebendo aprovação e divulgação no canal de releases ([00:17:07](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.wbfdbt64ll0j)).
  - **Implementação da CCB Mãe e Tratativas de First Loan**: Renato Filippelli questionou se a entrega habilitava a CCB mãe no First Loan. Guilherme Malinski explicou que a estrutura para o First Loan está com a feature flag desligada desde a terça-feira da semana anterior, exigindo tratativas manuais via atendimento ao cliente para baixas de gravame ([00:17:07](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.wbfdbt64ll0j)). Guilherme Malinski detalhou que, ao quitar as parcelas de um contrato, gera-se um aviso no sistema, e o time de cartões implementou uma trava para impedir a baixa automática do gravame, permitindo reutilizar a garantia para novos produtos sob a estrutura de CCB mãe ([00:19:30](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.s18inbq40tot)).
  - **Ajustes de Templates e Desacoplamento da CCB Mãe em Contracts**: Renato Filippelli apontou um problema decorrente do uso do template de CCB mãe na nova esteira de automóveis sem estar com a estrutura devidamente ativada em produção ([00:20:39](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.vs600kf574dn)). Guilherme Malinski reconheceu o impasse e debateu com Renato Filippelli e Natan Rodrigues De Oliveira sobre a necessidade de desvincular a lógica de ativação de Contracts e repassá-la para o contexto de empréstimos ([00:22:32](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.uc0qpr3j9yao)). Ficou alinhado que o tema passará por revisões de arquitetura para evitar dispersão de regras de negócio ([00:23:49](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.k3vikkryr2yj)).
  - **Finalização de Ajustes no Consignado e Status da API**: Guilherme Malinski anunciou a finalização da adequação do crédito consignado em Contracts, viabilizando a visualização e assinatura de contratos em tela, além do envio de links por e-mail e tokens de acesso. Em seguida, houve um debate sobre a migração da API da versão 1.9 para a 3.0 ([00:26:43](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.hpttvkjf2n3y)). Guilherme Malinski esclareceu que a versão 1.9 não possui uma data limite rígida de desativação, mas não recebe mais suporte ou novos produtos, concentrando todas as operações na versão 3.0 ([00:29:03](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.h9d104stc6d)).
  - **Mapeamento de Requisitos para Integração de Contracts em Home Equity**: Guilherme Malinski apresentou o andamento do processo de inserção de Contracts na esteira de Home Equity, após reuniões com Ronaldo, Renato Filippelli, Henrique Luiz Sousa e a analista de home. O grupo optou por mapear os requisitos e ajustar os fluxos internamente antes de estimar esforços ([00:29:42](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.2ay21scy1bgi)). Natan Rodrigues De Oliveira questionou sobre a ordem de assinaturas, e Guilherme Malinski confirmou com Natan Rodrigues De Oliveira que a ferramenta ClickSign suporta disparos sequenciais de assinatura (clientes primeiro e, em seguida, o diretor da instituição bancária) ([00:32:10](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.byjk61stfr72)).
  - **Cronograma e Objetivos para Home Equity**: Guilherme Malinski explicou que o objetivo para o terceiro trimestre é concluir o levantamento de requisitos para a integração de Home Equity com Contracts ([00:33:23](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.f828dj2e02h5)). Com o levantamento concluído, a equipe reavaliará os esforços para testes parciais, visando antecipar a modernização da arquitetura planejada para o quarto trimestre, que prevê a migração de 5% do volume de contratos de home para a nova esteira de originação ([00:34:35](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.7mw88859u45k)). Henrique Luiz Sousa reforçou que grande parte dos processos de home ainda são manuais, devendo a área adaptar-se à proposta apresentada ([00:35:58](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.cvhfbkv543jd)).
  - **Resiliência na Emissão de Contratos via Orquestração de Provedores**: Guilherme Malinski propôs um estudo para implementar um orquestrador de fornecedores para a emissão e gestão de contratos, similar à solução utilizada em Trust para biometria e documentoscopia entre Serasa e Unico ([00:36:53](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.1ebs5r97df7y)). Guilherme Malinski destacou que a ferramenta ClickSign enfrenta instabilidades periódicas, e um sistema de contingência com múltiplos emissores traria maior resiliência ao processo de emissão, impedindo travamentos nas esteiras ([00:38:05](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.o51bundxjh4g)).
  - **Disponibilização de Contratos Assinados no Aplicativo**: Guilherme Malinski discutiu a entrega de contratos assinados diretamente no aplicativo de cada produto, alinhada anteriormente com Leonardo. A iniciativa visa eliminar o fluxo manual em que equipes de atendimento ao cliente abrem tickets com o suporte de nível 1 para recuperar e enviar contratos via WhatsApp aos clientes ([00:39:07](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.4ueaw0fdurbi)). Embora tenham surgido divergências no formato de execução e na necessidade de criação de componentes visuais junto ao time de aplicativos, Guilherme Malinski reafirmou a importância de retomar o assunto pelos ganhos operacionais ([00:40:24](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.db6rg67df4ir)).
  - **Migração da SCD para Creditas Fintec e Contexto de CCB Mãe**: Guilherme Malinski levantou dúvidas sobre o escopo e o tamanho do épico referente à migração da SCD para Creditas Fintec ([00:41:39](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.2tjylkkawcy3)). Paralelamente, retomou-se a discussão sobre a transição do contexto de CCB mãe de Contracts para a aplicação de empréstimos, onde a equipe de Contracts manterá apenas a gestão de templates e assinaturas, enquanto a nova aplicação administrará linhas de crédito, fluxos de baixa de gravame e status de envelopes ([00:42:46](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.18uq1mwpyc8r)).
  - **Balanço das Entregas do Terceiro Trimestre**: Natan Rodrigues De Oliveira expressou preocupação com o volume de pautas pendentes e o prazo de quatro semanas para o encerramento do terceiro trimestre ([00:46:09](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.xx1n134dwu20)). Guilherme Malinski tranquilizou o grupo, apontando que cerca de 80% do planejado para o período já foi entregue, incluindo a migração de API, contratos do tipo um para N, assinatura em tela para consignado e a integração de endereços de gravame na plataforma BSP ([00:47:12](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.u43ue15jx8q0)). Guilherme Malinski pontuou que os itens pendentes restringem-se à migração SCD/Fintec e à finalização da API 1.9 para 3.0 ([00:49:15](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.7vil5hhfothz)).
  - **Escopo da Migração SCD e Preparação da Infraestrutura**: Renato Filippelli esclareceu que a migração da SCD para Creditas Fintec foi dimensionada prioritariamente como um estudo, exigindo alinhamentos paralelos entre múltiplos times e não uma execução de código complexa ([00:49:15](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.7vil5hhfothz)). Maicon Barbosa Fiuza complementou que a equipe está preparando a infraestrutura com a troca de filas SQS e configuração do Datadog para deixar a casa pronta para a migração ([00:50:24](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.bu5jiqseesqs)). Henrique Luiz Sousa sugeriu avançar com o planejamento e paralelização das atividades durante a sessão de refinamento do dia seguinte ([00:51:32](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.3okg99xrow9e)).
  - **Alinhamento do Fluxo de Quitação Externa e Débitos no Banquinho**: Nos minutos finais, Guilherme Malinski abordou o fluxo de quitação externa e débitos detalhados no banquinho, que havia sido despriorizado em favor de um processo manual com o backoffice ([00:52:51](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.gonvzq8uswia)). Erika Miwa Takahama apontou que a aba de débitos e o boleto de quitação externa ainda não foram disponibilizados no visualizador de LAP, ficando restritos às decisões assistidas ([00:56:46](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.49blmy814cr0)). Renato Filippelli avaliou que uma integração rápida via API para enviar os dados ao banquinho é tecnicamente viável ([00:58:38](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.68vxgvr1soqo)), e Guilherme Malinski encerrou a reunião confirmando que validará os pontos pendentes com a equipe e comunicará as diretrizes no canal de mensagens ([00:59:31](https://docs.google.com/document/d/1xe3reDDC8gHfj-ndUkJye_FGYAdyqK2KSB-2Deyutn4/edit?ouid=108913238464406425154#heading=h.msoeviax2t12)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=XVmxRdz30pqrUNLhihf2DxIQOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 26, 2026

## **\[Contracts\] Planning - Transcrição**

### **00:02:58**

  

**Renato Filippelli:** M.

**Natan Rodrigues De Oliveira:** E

**Renato Filippelli:** Ei,

**Natan Rodrigues De Oliveira:** aí,

**Renato Filippelli:** M.

**Natan Rodrigues De Oliveira:** ô Renato, sabe se a gente tá com o cartão de crédito zerado em produção hoje? A gente tá gerando o cartão de crédito

**Renato Filippelli:** O meu, o seu de benefícios. Não, não sei.

**Natan Rodrigues De Oliveira:** de

**Renato Filippelli:** Não sei quem pode te ajudar. Não sei também. Cartão tá com marca de manager,

**Natan Rodrigues De Oliveira:** só pode crer. Ja.

**Renato Filippelli:** mas aí Aí o detalhe de quem tá tacando, não sei, eu tô confuso em

**Natan Rodrigues De Oliveira:** Não, tranquilo. Só para tentar identificar quem é o time que mais tá com pressa ali,

**Renato Filippelli:** responder.

**Natan Rodrigues De Oliveira:** se é cartão ou se é o time de reestruturação de CCB

**Renato Filippelli:** Da parte do quê?

**Natan Rodrigues De Oliveira:** mãe.

**Renato Filippelli:** Quem tá mais com pressa? Na real é acreditas,

**Natan Rodrigues De Oliveira:** É.

**Renato Filippelli:** mano, porque isso vai destravar muita coisa e até reduzir custo de gravando, essas coisas.

**Natan Rodrigues De Oliveira:** Pode crer.

  
  

### **00:06:35**

  

**Renato Filippelli:** juntar assim, eh, essa estratégia de ter um contrato base, não sei se esse é o termo,

**Natan Rodrigues De Oliveira:** Uh.

**Renato Filippelli:** vai poderia assim vai ajudar a gente a fazer operações sem precisar não sei o que no gravando. M.

**Natan Rodrigues De Oliveira:** Não pode crer. Pode crer. Bom, eu já dei meus centavos ali, né? Acho que assim como você reforçou, acho que o sweet spot a gente já receber tudo, né? As condições, quais são os templates, os documentos. Eu acho que não é da nossa responsabilidade ter que fazer regra aqui para ver se tem que fazer para decidir se tem que fazer aditamento ou não.

**Renato Filippelli:** Oh, yes. Mas vai dar bom.

**Natan Rodrigues De Oliveira:** Vai, vai de uma forma e de outra.

**Henrique Luiz Sousa:** Mais cedo ou mais tarde dá bom,

**Natan Rodrigues De Oliveira:** de uma forma ou de

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** outra.

**Renato Filippelli:** Cara, eu adoro ler as os comentários de de fluxo de negócio, de como funciona os os sistemas ou fluxos atuais, né? Acabou acabou de abrir um bop, não tenho menor ideia do que é, mas eu leio.

  
  

### **00:08:36**

  

**Renato Filippelli:** Estamos identificando o comportamento sistêmico anômalo no MDO com os leades recorrentes na empurrada. Então, na empurrada já é alguma coisa que era um corner

**Natan Rodrigues De Oliveira:** Почекай.

**Renato Filippelli:** case que virou uma feature, né?

**Natan Rodrigues De Oliveira:** Não

**Erika Miwa Takahama:** Boa tarde,

**Natan Rodrigues De Oliveira:** é muito bom. Tá. Так. Gente, vocês sabem se o Gui vem?

**Henrique Luiz Sousa:** Eu falei no mudo aqui, eu acabei de dar um ping nele aqui para para ver se ele vai vir. O Ronaldo chamou, colocou a gente numa outra reunião lá sobre home e conflitou os horários aqui.

**Natan Rodrigues De Oliveira:** Ah,

**Henrique Luiz Sousa:** Aí eu não sei se o Gui foi para lá ou se se ele tá só resolvendo alguma outra coisa. Mas calma aí que ele se ele responder aqui.

**Renato Filippelli:** Ah,

**Henrique Luiz Sousa:** Ah, ele tá respondendo

**Renato Filippelli:** uma coisa que a gente a gente faz lá em core components, não são todos os momentos que a gente consegue ter sync,

**Henrique Luiz Sousa:** aqui.

**Renato Filippelli:** né? A gente chega a mandar a sync ali no canal e se tiver dúvidas a gente vai conversando ou se evoluir a gente faz um post dele, sabe?

  
  

### **00:12:59**

  

**Renato Filippelli:** Talvez a gente possa adotar

**Henrique Luiz Sousa:** Mhm.

**Renato Filippelli:** isso.

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** E aí, belê?

**Renato Filippelli:** Hello.

**Natan Rodrigues De Oliveira:** E aí,

**Henrique Luiz Sousa:** E

**Natan Rodrigues De Oliveira:** M.

**Renato Filippelli:** A gente chamou seu nome três vezes,

**Henrique Luiz Sousa:** aí?

**Renato Filippelli:** você

**Guilherme Malinski:** Nem foi o o Henrique me mandando um slack aqui também.

**Renato Filippelli:** apareceu.

**Guilherme Malinski:** Tinha até esquecido. Fui lá tomar um remédio, aí já aproveitei peg um café lá. Pronto.

**Renato Filippelli:** Nossa, remédio com café.

**Guilherme Malinski:** Garganta.

**Renato Filippelli:** Você tá tomando remédio do quê?

**Guilherme Malinski:** Eu tomei para dor de garganta,

**Renato Filippelli:** Desculpa a pergunta.

**Guilherme Malinski:** cara. Tô com dor de garganta. Você é louco.

**Renato Filippelli:** Com café,

**Guilherme Malinski:** Ah, mano, sei lá. Não sei, não sei se faz mal,

**Henrique Luiz Sousa:** Sì,

**Guilherme Malinski:** né?

**Renato Filippelli:** cara.

**Natan Rodrigues De Oliveira:** para dar um grau,

**Guilherme Malinski:** Tô c\*\*\*\*\*\*,

  
  

### **00:13:38**

  

**Natan Rodrigues De Oliveira:** né?

**Guilherme Malinski:** mano. No domingo,

**Natan Rodrigues De Oliveira:** aguentar tarde.

**Guilherme Malinski:** mano. Nossa, domingo tava um frio do caramba aqui em São Roque, cara. Eu fui tomar um sorvete do Mac no frio lá no vento, cara. Sou muito bocão também, cara. Sabia que ia ficar doente. Meu Deus do céu. Aí para ajudar, acabou o remédio hoje, não consegui tomar de madrugada. Aí acordei com a garganta pior. Ontem já tava melhor, mas hoje já tava uma bosta. Já tive que ir lá comprar. Comprei, mas tô tô melhorando. Boa. Deixa eu compartilhar a tela aqui, um minutinho.

**Henrique Luiz Sousa:** Cara, instalaram um aplicativo no meu no Mac aqui que fica notificando toda hora e parece que meu Mac ficou uma porcaria depois que instalaram ele, cara. Mosley, alguma coisa. Não sei se vocês estão com ele instalado aí.

**Guilherme Malinski:** Mosle,

**Henrique Luiz Sousa:** É, é,

**Guilherme Malinski:** nem sei o que é isso.

**Henrique Luiz Sousa:** acho que é Moseli, sei lá.

  
  

### **00:14:56**

  

**Henrique Luiz Sousa:** Ele abriu uma telinha aqui falando. Tá? O tem o logo da Acredita Self Service. Aí aparece atualização de sistema operacional, aplicativos para que eu tenho instalado na máquina e alertas. Ah, tem aparece o Fort. Deixa eu ver nos aplicativos aqui. O Fort e o Cloud Fair Warp. Sei lá, cara. Bizarro isso aqui, ó.

**Renato Filippelli:** Não lembro não, mano.

**Henrique Luiz Sousa:** Ó ele aqui, ó.

**Renato Filippelli:** Oxe,

**Henrique Luiz Sousa:** Surgiu ontem na minha máquina esse esse negócio aqui. Aí ele mostra aqui a atualização do sistema operacional. Cadê? Aqui,

**Renato Filippelli:** é,

**Henrique Luiz Sousa:** ó.

**Renato Filippelli:** você não faz também. Tô

**Henrique Luiz Sousa:** Mas o pior que eu fiz,

**Renato Filippelli:** brincando.

**Henrique Luiz Sousa:** cara. Eu fiz ontem.

**Renato Filippelli:** Não,

**Henrique Luiz Sousa:** Aí esses aplicativos,

**Renato Filippelli:** mas tá rodar agora ali, não é? Ou é,

**Henrique Luiz Sousa:** eh o quê?

**Renato Filippelli:** tá defasado o alerta.

**Henrique Luiz Sousa:** Deixa eu ver se tem atualização aqui nos ajustes.

  
  

### **00:16:02**

  

**Henrique Luiz Sousa:** Eu acho que eu atualizei ontem, cara. Só se tiveram fizeram release de mais

**Renato Filippelli:** Ah,

**Henrique Luiz Sousa:** uma.

**Renato Filippelli:** não falo nada porque hoje minha calculadora ficou com 40 GB de uso de

**Natan Rodrigues De Oliveira:** Cara, bizarro isso.

**Henrique Luiz Sousa:** Ó lá, ó.

**Renato Filippelli:** memória.

**Henrique Luiz Sousa:** A culpa não é minha não. Ó aqui, ó, em ajustes, ó. Tá atualizado, ó. Tá bonitinho. A culpa não é minha não. Agora eu não sei o que que ele tá falando que eu tenho que instalar ali.

**Renato Filippelli:** Eu nunca não nunca vi essa telinha que você mostrou.

**Henrique Luiz Sousa:** Então, apareceu, ela apareceu ontem aqui na minha máquina. Acho que eles vão instalar para todo mundo aí, não sei não.

**Renato Filippelli:** tá num piloto.

**Henrique Luiz Sousa:** Um cobai aí para para ver como que que

**Renato Filippelli:** Ah.

**Henrique Luiz Sousa:** fica.

**Guilherme Malinski:** Boa. Bora lá, então. Bom, galera, eh, a gente tá aqui na quarta semana do mês de agosto, então para início da primeira semana de setembro aqui, tá? O Maicon entregou o endereço do Gravam hoje ali.

  
  

### **00:17:07**

  

**Guilherme Malinski:** Eu já concluí essa tarefa aqui no roadmap, que é o que a gente subiu para quando tiver endereço cadastrado em asset por nova arquitetura de alta.

**Renato Filippelli:** Ja.

**Guilherme Malinski:** Esse endereço é passado lá pra plataforma de BSP. Ele é persistido no fronte pros analistas terem visão e ficar para histórico de ouvidoria, algum caso que precisar consultar as informações. E na hora de fazer o processo do Gravame, se tiver o asset, usa o endereço do asset. Se não tiver, vai usar o da residência. E aí os analistas seguem de forma manual, como já é hoje, tá? Eu já avisei a Raquel e o Titol antes da de subir a entrega ontem e concordaram. E aí eu acabei de divulgar lá no canal de releases também e marquei todos lá para que eles saibam como que é o funcionamento, tá? Fala aí,

**Renato Filippelli:** Ô Gui,

**Guilherme Malinski:** Renato.

**Renato Filippelli:** isso habilita CCB mãe no first low?

**Guilherme Malinski:** Eh, a CCB mãe para first LAN, ela já tá habilitada pro cenário que a gente vai ter que tratar as baixas de gravam de forma manual por enquanto, por solicitação do cliente lá por CX e um encaminhamento para nós atualizarmos o status da CCB.

  
  

### **00:18:19**

  

**Guilherme Malinski:** Mãe,

**Renato Filippelli:** tá habilitada.

**Guilherme Malinski:** no momento não. Ela tá com a FEL desligada desde terça da semana passada. se eu não me falho a memória, tá? Não sei se teve alguma outra atualização que eu não acompanhei, mas ela tá desligada paraa gente primeiro ter as definições, que é o que o Edu comentou, de onde a gente deveria subir os ajustes para que a gente consiga evoluir a experiência do cliente também para solicitar a baixa do gravam dele em autoecut.

**Renato Filippelli:** Mas por que que para first low isso afeta. Desculpa, não sei se vale a pena também entrar nesse assunto agora,

**Guilherme Malinski:** para first eh para first low, quando o cliente contrata um produto com crédito de carro,

**Renato Filippelli:** mas

**Guilherme Malinski:** ele vai entrar na estrutura de CCB mãe, caso ela esteja ligada. Se ele quita essa fatura de cartão de crédito, hoje ele não sabe, ele não,

**Renato Filippelli:** de cartão. Calma,

**Guilherme Malinski:** opa, desculpa, desculpa,

**Renato Filippelli:** por favor.

**Guilherme Malinski:** fatura não, perdão, ele quita as parcelas dele do contrato de crédito.

**Renato Filippelli:** Угуm.

  
  

### **00:19:30**

  

**Guilherme Malinski:** Isso dá um aviso lá em servicami já. Certo? O time de cartões desenvolveu uma trava para não fazer a baixa desse gravam de forma automática, que é para poder usar o produto de CCB mãe melhor. Ou seja, o cliente quita todas as parcelas, CCB, a CCB mãe dele fica ativa porque é uma linha de crédito ali. A gente pode usar a mesma garantia que já tá vinculada o Gravam para ele solicitar um novo produto. Assim reduz a taxa de Gravam que não não vai precisar ser cobrada mais, mas a gente vai cobrar, pelo que eu tô vendo lá com a TAT. E isso possibilita essa operação ficar em

**Renato Filippelli:** Mas desculpa,

**Guilherme Malinski:** aberto.

**Renato Filippelli:** mano. First low. É isso que não não não faz sentido o que você tá falando para

**Guilherme Malinski:** Faz. Se o cliente quita todas as faturas,

**Renato Filippelli:** for.

**Guilherme Malinski:** ele tá na estrutura de CCB. Mãe, hoje ele não tem nenhuma forma de saber que o carro dele vai continuar vinculado aqui na instituição do Acreditas.

**Renato Filippelli:** Por que minha provocação? No innerce que a gente fez ali para autoecut nova esteira, a gente tá usando o template de CCB mãe.

  
  

### **00:20:39**

  

**Renato Filippelli:** Não tem possibilidade de não ter. Então é,

**Guilherme Malinski:** Template

**Renato Filippelli:** hoje a BU informa quais templates o cliente precisa assinar, né?

**Guilherme Malinski:** certo, cliente alto,

**Renato Filippelli:** A B tá é a B tá usando.

**Guilherme Malinski:** você fala, tá?

**Renato Filippelli:** quando tá desenvolvido somente com o fluxo de CCB mãe. Isso é um problema.

**Guilherme Malinski:** É um problema.

**Renato Filippelli:** Então,

**Guilherme Malinski:** Isso é um problema, porque em teoria esse cliente ele vai tá Cara, mas é estranho porque é a gente que ativa a estrutura de CCB mãe dele para ela funcionar. O cliente deve estar assinando o documento. Ô, Natã, o template de CCB mãe também fica do lado do produto de alto?

**Natan Rodrigues De Oliveira:** É para ficar

**Guilherme Malinski:** Então,

**Natan Rodrigues De Oliveira:** todas.

**Guilherme Malinski:** auto tá mandando o template de CCB Mã, o cliente tá assinando, só que a gente não tá com ativado aqui da

**Renato Filippelli:** Não tá em produção ainda.

**Natan Rodrigues De Oliveira:** Não,

**Renato Filippelli:** Tá não.

**Natan Rodrigues De Oliveira:** ainda é ainda não tá.

**Guilherme Malinski:** nossa.

**Renato Filippelli:** Não tá em produção.

**Natan Rodrigues De Oliveira:** Ainda não tá

  
  

### **00:21:45**

  

**Guilherme Malinski:** Tá. Ah, que susto, gente. Tava em produção,

**Natan Rodrigues De Oliveira:** aqui.

**Renato Filippelli:** Não, ainda não.

**Guilherme Malinski:** tá?

**Renato Filippelli:** Mas é esse tema aí.

**Guilherme Malinski:** É.

**Renato Filippelli:** Adequar nova esteira em contrats. Adequar autonova esteira em contrats. É esse tema aí, ó. O amarelinho.

**Natan Rodrigues De Oliveira:** Mhm.

**Renato Filippelli:** M.

**Guilherme Malinski:** Esse aqui. Ah, tá certo que era quando a gente tava jogando as templates para ser do lado do produto, tá? Eh, só que não pode ligar ainda, tá? Essa estrutura de CCBM aí mesmo, porque tem essas definições que a gente precisa fechar. A TAT já tá puxando, tá? Porque isso impacta diretamente a experiência do cliente para ver quando que ele vai poder solicitar abaixo do gravam do carro dele. Acho que é esse que é o

**Natan Rodrigues De Oliveira:** Mas esse é um problema. Mas esse é um problema, Gui, porque como hoje, né, dado todas as discussões que a gente já teve de CCB mãe,

**Guilherme Malinski:** bloco.

  
  

### **00:22:32**

  

**Natan Rodrigues De Oliveira:** como hoje a gente não tem um sistema forte com esse domínio que dá pro pessoal pesquisar, colocar na LAP antes de gerar contrato, a BU não sabe quando que tem que mandar o template ou não. Aí, pelo que eu entendi, pelo que o Renato comentou, eles vão mandar os dois pra gente, mesmo não estando mesmo não estando habilitada,

**Renato Filippelli:** Gu,

**Guilherme Malinski:** É.

**Natan Rodrigues De Oliveira:** né?

**Renato Filippelli:** eu vou te marcar Guinad, me ajuda ali a gente vê se que caminho a gente

**Guilherme Malinski:** Tá,

**Renato Filippelli:** segue,

**Guilherme Malinski:** pode me marcar ali, por

**Renato Filippelli:** mas aí qualquer bom qualquer coisa a gente não usa o template de CCB Mã e cria um novo um

**Guilherme Malinski:** favor.

**Renato Filippelli:** outro feature. flag. Mais uma pra gente tomar conta para desligar, não tem problema. Acho que a solução média e longo prazo a gente tá desenhando. Acho que eu eu tô mais contente por conta disso.

**Guilherme Malinski:** É, eu acho que as duas deveria. Eh, acho que tô pensando assim, em algum momento a gente não poderia ter algum problema futuro com CCB mãe, a gente precisaria desligar para alguns contratos, alguma coisa do tipo. Acho que seria legal ter do lado do produto, né, com ou ou do lado do produto ou ele validar se ele vai enviar o template da CCB mãe se Contracts tiver permitindo esse esse esse serviço passar por aqui, né?

  
  

### **00:23:49**

  

**Guilherme Malinski:** Porque é Contracts que tem a flag de que vai ligar a CCB mãe também hoje, né?

**Renato Filippelli:** tem porque a gente tem muito contexto, mas o ideal é não ter mais. Estamos caminhando para

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** Até a parte de originação, eu eu não tinha entendido o que o Edu comentou.

**Renato Filippelli:** não

**Guilherme Malinski:** Isso vai ficar lá em Luans, mas eu tinha entendido que era a partir da originação.

**Renato Filippelli:** partir da B.

**Guilherme Malinski:** Então, desde o momento que a BU chama CCB mãe,

**Renato Filippelli:** Origção

**Guilherme Malinski:** isso não vai estar em Contracts.

**Renato Filippelli:** é é tirar isso de Contracts e levar para LAN.

**Guilherme Malinski:** Entendi.

**Renato Filippelli:** Aí talvez a B precise integrar com Luan para saber isso,

**Guilherme Malinski:** Se a flag tá ativa ou não para entrar na estrutura do CCB manhã.

**Renato Filippelli:** mas sério.

**Guilherme Malinski:** Eu acho que deveria ser isso mesmo, pensando em um cenário aqui.

**Renato Filippelli:** Mas mas me ajuda na na eu te mandei no privado aí.

**Guilherme Malinski:** Tá beleza.

**Renato Filippelli:** Eh, acho que não tem problema

**Henrique Luiz Sousa:** Mas aí nesse cenário, eh, ao invés de mandar os dois templates, a BU não deveria chamar,

**Renato Filippelli:** nesse

  
  

### **00:24:46**

  

**Henrique Luiz Sousa:** a gente não deveria disponibilizar um end point agora para ela saber se tá ativa ou não a estrutura do CCB mãe. E aí ela manda o template.

**Guilherme Malinski:** antes de chamar,

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** né?

**Henrique Luiz Sousa:** manda o template baseado na nossa

**Renato Filippelli:** então tem n possibilidades.

**Henrique Luiz Sousa:** resposta.

**Renato Filippelli:** O problema é que a gente tá espalhando, né, a regra de negócio em vários contextos, mas pode ser uma feature flag nova, pode ser uma API só para retornar essa informação dentro de BCP Contracts.

**Guilherme Malinski:** Tá, mas é um problema, tá?

**Renato Filippelli:** Mas se for um requisito,

**Guilherme Malinski:** Isso.

**Renato Filippelli:** eu só tô tentando fechar isso, se de fato a gente quer fazer ou não.

**Guilherme Malinski:** Tá.

**Renato Filippelli:** E ainda não fiquei confortável em dizer que tem que ter ou que não tem que ter.

**Guilherme Malinski:** Então, beleza. Tá, após a plan aqui, eu já eu já ajudo ali na na tradou e eu já vou conversar com a Gabi ali também,

**Renato Filippelli:** Да.

**Guilherme Malinski:** tá? Do dos próximos passos aqui do porque que tá travado. Além desse ponto, CCB mãe na infertil na nova arquitetura de alta, tá?

  
  

### **00:25:48**

  

**Guilherme Malinski:** Mas tá, é por conta dessa experiência ali pro cliente que ainda não foi acordada com o Lucas, tá?

**Renato Filippelli:** Meu

**Henrique Luiz Sousa:** Renato, me manda essa trad,

**Renato Filippelli:** Deus,

**Henrique Luiz Sousa:** por favor, só para eu ficar por dentro.

**Guilherme Malinski:** Boa. Eu entendo então que esse tema aqui ele ainda tá em aberto,

**Renato Filippelli:** mano.

**Guilherme Malinski:** né? Vai ter coisa pra gente revisar aqui, né? Que é essa estrutura aí, né? Esse aqui da nova arquitetura de auto.

**Renato Filippelli:** Sim. E a gente não convalidou ainda o

**Guilherme Malinski:** Ah, tá. Da Ah,

**Renato Filippelli:** end.

**Guilherme Malinski:** tá, tá, tá, tá, tá. Da assinatura em tela também não, né? Para alto, que é o que tá faltando ali do SMS. também tem um problema, a gente tá. Tá bom, boa. Deixa eu só ajustar ele aqui. Eu vou colocar os blockers aqui depois. Eu já fiz um modelinho em outra apresentação do Detrush, que daí já fica aqui centralizada também, que não é todo o tempo de desenvolvimento que a gente tá tendo alguns blockers aqui que a gente tá resolvendo, mas boa.

  
  

### **00:26:43**

  

**Guilherme Malinski:** Beleza. Para consignado, a gente finalizou lá a parte de adequar o consignado em Contracts, mas aqui a gente nem adequou tudo. Aqui a gente, vou até mudar o nome desse épico. que a gente viabilizou aí. estrutura, experiência de assinatura tela para consignado, que foi a primeira sugestão que a gente tinha feito lá no na época do do refinamento técnico. E isso daqui já possibilita que os clientes que passem pela esceira de consignado, ao chegar na etapa de assinar o contrato, eles visualizam o contrato em tela, possam assinar o contrato em tela, mas também recebem o link paraa assinatura via e-mail e posteriormente o token para acessar o documento lá, para finalizar a assinatura do documento também. Beleza? Aqui a gente finalizou aquele pequeno ajuste na semana da W2, que era quando a gente tava falando do da máquina de estado ali da CCB mãe, que a gente precisaria ter alguns status para que a gente pudesse fazer a gestão dela de quando ela tá ativa ou foi cancelada. E aí aqui eu tenho uma dúvida desse tema aqui do rollout da PI da 1.9 para 3.0, a gente tem alguma coisa em aberta dele aqui ainda?

  
  

### **00:28:06**

  

**Guilherme Malinski:** Eu tinha anotado um outro card que era esse aqui,

**Renato Filippelli:** Tem a

**Guilherme Malinski:** ó, mas eu anotei conforme o que eu tinha ouvido, né?

**Renato Filippelli:** É isso aí,

**Guilherme Malinski:** Esse aqui a gente tá atuando nele alguma coisa.

**Renato Filippelli:** cara. Não tá no comigo,

**Guilherme Malinski:** Tá,

**Renato Filippelli:** mas tá bloqueado no no

**Guilherme Malinski:** tá beleza.

**Renato Filippelli:** board.

**Guilherme Malinski:** Botei até ele ali pro lado que eu não sabia. Vou deixar aqui para do da começo da outra semana aqui. Mas aqui a gente é o que você comentou, né? A gente vê outra estrutura que talvez use contracts e fazer um estudo de como que a gente migraria também para 3.0, né?

**Renato Filippelli:** Uhum.

**Guilherme Malinski:** Tá beleza?

**Renato Filippelli:** Isso aí tem até o risco. Eu não sei se a Click Sign, acho que não, né? Não vi nenhum lugar.

**Guilherme Malinski:** Data do quê?

**Renato Filippelli:** data de rollout, sei lá, API funciona até dia tal, sabe?

**Guilherme Malinski:** Ah,

**Natan Rodrigues De Oliveira:** Sete,

**Guilherme Malinski:** tá.

**Renato Filippelli:** De quem?

**Natan Rodrigues De Oliveira:** sansete, tipo

  
  

### **00:29:03**

  

**Renato Filippelli:** São sete, mano. Não,

**Guilherme Malinski:** Que isso, mano? Sunet para mim,

**Renato Filippelli:** acho que não.

**Henrique Luiz Sousa:** São

**Natan Rodrigues De Oliveira:** 1.9.

**Guilherme Malinski:** Sunet para mim tem DJ,

**Henrique Luiz Sousa:** sete.

**Guilherme Malinski:** mano, de música eletrônica aí,

**Renato Filippelli:** Nunca ouvi esse

**Guilherme Malinski:** mano.

**Natan Rodrigues De Oliveira:** Nossa, sério, gente? Caramba,

**Renato Filippelli:** termo.

**Natan Rodrigues De Oliveira:** que

**Guilherme Malinski:** p\*\*\*\*, Sunset para mim é

**Natan Rodrigues De Oliveira:** doideira.

**Henrique Luiz Sousa:** É quando quando tem a data de data de finalização é o Sunset,

**Guilherme Malinski:** DJ,

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** Desligamento,

**Renato Filippelli:** Não,

**Henrique Luiz Sousa:** Já vi também Sunset.

**Renato Filippelli:** datamuro.

**Natan Rodrigues De Oliveira:** né?

**Renato Filippelli:** Já ouvi várias coisas.

**Henrique Luiz Sousa:** Eu vi lá no Pag Seguro.

**Renato Filippelli:** Tet.

**Natan Rodrigues De Oliveira:** Que doideira.

**Henrique Luiz Sousa:** Isso daí.

**Guilherme Malinski:** cara.

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** O da 1.9 não tem, tá? Eles só não estão dando mais suporte para essa versão, mas tipo, e os novos produtos também t maior maior não, eles olham para 3.0, não sobe mais nada para 1.9, né?

  
  

### **00:29:42**

  

**Guilherme Malinski:** Inclusive a assinatura em tela só era possível na 3.0 também, tá? Então, acho que é isso. Não tem data limite lá por enquanto.

**Renato Filippelli:** está em processo de descontinuação. Sunset, ó.

**Guilherme Malinski:** Você é louco. Natan. Ja. Top. Boa. Aí, galera, eh, ontem eu fiz uma apresentação ali pro pro Ronaldo, o Renato, o Henrique e a analista lá de home, pra gente ver como que funcionaria aqui o processo de contracts em home,

**Renato Filippelli:** Так. Yeah.

**Guilherme Malinski:** tá? Esse processo ele tá bem inicial ainda ali de mapeamento que a gente tá tendo que fazer para descobrir o que que a gente precisaria fazer aqui para definitivamente virar uma tarefa pro time antes da gente pensar e encaixar o componente de contracts na esteira de home. Então, tem várias e cases bem específicos da esteira de home, que uma primeira sugestão que o Henrique fez, que eu gostei bastante dela, era a gente primeiro arrumar aqui dentro de casa conforme mapear esses usas, o que que a gente precisa ter, o que que a gente precisa preencher de informação, o que que vai a gente a gente vai precisar consultar de informação, buscar de onde, enfim, a gente ter esse mapeamento de requisitos para depois a a gente conseguir mapear um esforço que teria pra gente pensar em algum perfil lá em home.

  
  

### **00:31:08**

  

**Guilherme Malinski:** Esse perfil já foi mapeado, foi apresentado, mas a gente entende que um processo inicial é ajustar do lado de contrax primeiro. E aí até tô mandando algumas dúvidas ali pro Natan, às vezes eu pergunto pro pra Jéssica lá de home também de como que a gente tá hoje aqui em Contrax e algumas dúvidas que eu tô levantando ali, tá? Eu já criei uma trad para isso. Eu tô mandando ali os próximos passos tela. Só tô terminando de anotar certinho que o que cada um vai fazer pra gente continuar nesse discovery para ver se a gente já consegue mapear certinho o que que vai precisar fazer aqui, tá? Fala aí, Natan.

**Natan Rodrigues De Oliveira:** Ô Gui, eh, me sobrou uma dúvida hoje na dele, eu não perguntei porque também já tava muito tarde. Eh, a ideia é que a gente vai se adequar ao fluxo de home. Então, tipo, todos os processos que eles fazem lá do lado deles, a gente vai adequar contracts para que eles sigam desse mesmo processo ou a gente vai tipo colocá-los lá na click sign para que eles se adaptem ao processo de contracts?

**Guilherme Malinski:** Boa. Uma eh eu levantei lá o mapeamento, tá, junto com a Jéssica, todos os os requisitos que eles precisavam ter e se a Clixi abraçava

  
  

### **00:32:10**

  

**Natan Rodrigues De Oliveira:** Угуm.

**Guilherme Malinski:** todos eles. E a Clixai, ela é possível a gente usá-la. Eu só tenho uma única dúvida que eu vou precisar finalizar ali. E aí, não sei se você já tem a resposta. Hoje a Cliicai, ela consegue gerar uma ordem para assinaturas. Ou seja, eu mando pro Henrique e pro Renato assinar o documento. Só quando os dois finalizam as assinaturas, eu disparo para uma outra pessoa, pro Maicon,

**Natan Rodrigues De Oliveira:** Consegue sim,

**Guilherme Malinski:** por exemplo.

**Natan Rodrigues De Oliveira:** consegue

**Guilherme Malinski:** Perfeito. Porque é esse é o único requisito que eles têm lá.

**Natan Rodrigues De Oliveira:** sim.

**Guilherme Malinski:** os clientes assinam e após os clientes assinarem é disparado a assinatura pro diretor lá da Ox do bancarizador, né, que eles usam lá, que daí ele dá assinatura final PR. seguir o processo de desembolso e vínculo de gravâ lá que eles fazem tudo manual depois, tá? Mas a ideia é que home passe pela estrutura que contracts que eles pequenos ajustes que eles têm lá, que daí que nem eu comentei, aquele contrato, a gente gerar um documento sem assinatura é um dos processos que eles fazem do lado de lá.

  
  

### **00:33:23**

  

**Guilherme Malinski:** Hoje é um documento do contrato final que vai passar por uma revisão do bancarizador, mas que ele não necessariamente precisa ter uma assinatura naquele momento. Só após essa revisão que é solicitado um uma criação de envelope para assinar vários documentos, enfim. Tá? Então,

**Natan Rodrigues De Oliveira:** Beleza aí.

**Guilherme Malinski:** eh o ideal é que eles passem pela Clicks, eles têm certificado digital. Click. Hoje a gente não tem esse produto em esteira, a gente não usa em alto nem consignado. Então eles já vi que eles têm também. E eles aceitam as certificadoras que home usa, que é a safe web e a

**Natan Rodrigues De Oliveira:** Boa.

**Guilherme Malinski:** valid.

**Natan Rodrigues De Oliveira:** Aí, só uma outra pergunta também. Eh, a entrega que é esperado para home é a gente de fato terminar Q3 fazendo toda a integração ou é a gente gerar um spike para entregar em Q4?

**Guilherme Malinski:** Eh, para Q3 a gente gera um levantamento de requisitos que Contrax eh enxerga que home vai precisar fazer ou enfim, não sei quem vai fazer. A gente não sabe se vai ter inersce.

**Henrique Luiz Sousa:** precisa ser feito.

**Guilherme Malinski:** Isso no que precisa ser feito.

  
  

### **00:34:35**

  

**Guilherme Malinski:** Exatamente.

**Henrique Luiz Sousa:** Sì.

**Guilherme Malinski:** É um levantamento de requisitos do que precisa ser feito para que home passe por contracts,

**Natan Rodrigues De Oliveira:** У

**Guilherme Malinski:** tá? Tem tanto do nosso lado quanto, enfim, home precisaria fazer disponibilizar informação na LAP, enfim, essas coisas. Ajustar o que dá para ajustar do nosso lado,

**Natan Rodrigues De Oliveira:** Так.

**Guilherme Malinski:** pensando em clix, pensando na nossa esteira atual, que a gente já tem também. Uma vez com isso pronto e esse levantamento de requisitos pronto, a gente faz um novo alinhamento de negócio, que é levantar o esforço que isso teria paraa home fazer ou, enfim, quem precisar fazer esse requisito de coisas. E com isso a gente vê se teria tempo da gente testar uma parte da esteira de home passando por contracts para já ter um case de sucesso. Caso esse processo todo seja muito demorado, a gente adapta o nosso lado, acompanha os os processos que home, a enfim, a evolução do processo de home com modernização de arquitetura em Q4, tá? que modernização de arquitetura tem o objetivo de que 5% da esteira de home entre na modernização de arquitetura em originação. Então, 5% do volume de contratos que passam em home devem ser originados pela nova arquitetura.

  
  

### **00:35:58**

  

**Natan Rodrigues De Oliveira:** Isso. Yeah. que é quatro.

**Guilherme Malinski:** Q4. Exato. Então,

**Natan Rodrigues De Oliveira:** Então quando a gente

**Guilherme Malinski:** a gente tá antecipando um processo que nova modernização estaria

**Natan Rodrigues De Oliveira:** não

**Guilherme Malinski:** fazendo em Q4 para enfim a a cara que é uma loucura home lá, então a gente não teria tempo, eu imagino, tá, se fosse fazer tudo em Q4. Então, a gente tá meio que começando a caminhar já nesse trampo

**Natan Rodrigues De Oliveira:** entendi. Então fechou.

**Guilherme Malinski:** aí.

**Natan Rodrigues De Oliveira:** Valeu, mano.

**Henrique Luiz Sousa:** Acho que o grande ponto é que a maioria dos processos de home são manuais hoje, né? E aí o Gui tá mapeando tudo o que pode se encaixar na nossa estrutura. Eh,

**Guilherme Malinski:** Exato.

**Henrique Luiz Sousa:** nós podemos ter algumas customizações do nosso lado, mas o caminho é que eles se adequem ao processo que a gente vai propor. Fala aí,

**Renato Filippelli:** Ah, minha mão cansou, já nem lembro mais.

**Guilherme Malinski:** Foi mal,

**Renato Filippelli:** Desculpa.

  
  

### **00:36:53**

  

**Guilherme Malinski:** mano. Falei até demais, mano. Lembra aí,

**Henrique Luiz Sousa:** Renato.

**Guilherme Malinski:** pô, galera. E eh além dessa de home, tem uma legal aqui que o Henrique trouxe numa conversa com o Maçã, que o Massan me provocou novamente dela. Eh, só para dar um contextinho legal para vocês, lá em Trust, a gente tem dois serviços, que é a biometria e a documentoscopia. A gente tem também um outro negocinho que a gente chama de orquestrador. Então vamos imaginar o cenário. Autoequit tá pedindo uma biometria. A gente entende pelo orquestrador se aasa tá disponível para fazer essa biometria pro cliente. Caso a Serasa não esteja disponível, ela direciona o fluxo de outro fornecedor para coletar a biometria daquele cliente, fazendo assim com que o cliente nunca trave na esteira por uma indisponibilidade de um fornecedor.

**Henrique Luiz Sousa:** S

**Guilherme Malinski:** a gente tem muito esse problema porque a cerasa cai muito lá nas esteiras de biometria e documentoscopia. Portanto, a gente tem dois fornecedores para uma mesma solução. Assim, a gente vai intercalando a chavinha se a o se a gente tem a ceras e a único paraa biometria.

  
  

### **00:38:05**

  

**Guilherme Malinski:** Se a gente chama único, ela não tá disponível, a gente manda cerasa. Se a Serasa não tá, a gente manda único. Aqui para contratos, a gente tem uma oportunidade parecida pensando em outro fornecedor que faz a geração e gestão de assinaturas. E aí, enfim, um exemplo aqui é a doc, mas a gente tem vários outros, né, que que emitem os contratos ali. Aqui tá cru, aqui não tá nem no ovo ainda esse essa ideia aqui não tá não vai nem começar a virar um pintinho ainda, mas a gente precisa começar a estudar esse fluxo aqui para ver como que é, porque é uma solução muito legal, porque a Click ela tem períodos que ela fica fora por bastante tempo assim, acaba afetando ali, né? Tanto que eu lembro que uma vez no imperço a gente tava lá, a gente teve que escalar pro diretor da Click, tava com problema, a geração de contrato e acabou afetando um pouco a esteira ali. Então essa é uma solução que ela traz bastante Sei qual que é a palavra que eu vou usar, mas é muito legal a solução, sabe? É uma, boa, isso, exatamente.

**Henrique Luiz Sousa:** Resiliência.

**Guilherme Malinski:** Ela traz muita resiliência pro processo de emissão de contratos aqui.

  
  

### **00:39:07**

  

**Guilherme Malinski:** E a assim, a gente nunca trava nenhum cliente de nenhuma esteira que esteja passando pelo nosso componente de contracts, tá? Então aqui é é uma solução muito legal. A gente consegue dar bastante visibilidade do time aqui com essa entrega. E aí eu tô nem puxei nada, tá? Acho que é só deixei ela aqui de novo porque o MA foi me procurar. Então, vou começar a ver como que funciona, o que que eu tenho que falar pra gente poder trazer, tá? Eh, tem um outro que tá aqui que é o de contratos assinados no app. Cara, esse daqui eu fui, quando eu falei com o Léo lá na PI Planning, pra gente disponibilizar os nossos contratos assinados dentro do app de cada produto, isso resolveria um grande refluxo, refluxo não, desculpa, um grande trabalho manual que existe hoje dos times de CX precisarem entrar em contato com o time de N1, abrirem os tickets lá para poder pegar esse contrato manualmente e mandar pro cliente via WhatsApp. Se isso já tivesse disponível no app, os contratos assinados daquele cliente, não precisaria ter essa abertura de tickets, essa esse trabalho manual ali da galera, tá? Isso afeta muito o consignado, afeta muito alto, autoec, autofim, autofim tem um grande volume.

  
  

### **00:40:24**

  

**Guilherme Malinski:** Autofim, se eu não me engano, eles até resolveram com uma solução de a lá, tá? alguma coisa do tipo eles fizeram para automatizar o fluxo no no momento que o cliente entra em contato via CX pedindo o contrato, a a Iala, a perdão, a Tuílio manda uma requisição pelo end point lá para ir a buscar esse contrato daquele cliente com as informações e manda para ele. E aí é o eu peguei o Renato de conseguir nada, eu só não mapei a de auto equity lá, tá? Mas aí, cara, essa requisição ela ficou estranha, porque a gente teria que criar o Figma dentro do app também pro time de app. A gente teria que abrir um chamado lá. Pelo que eu entendi, é esse formato que eles estão trabalhando lá. A gente teria que abrir um chamado pedindo a criação desse produto por eles. Eles fariam a criação lá no app, mas a gente teria que mandar lá o Figma, tudo bonitinho para eles. E quando eles fossem puxar, a gente só apoiaria eles no que eles precisassem lá, que provavelmente seria o end point para consultar o contrato assinado e qual que é o produto daquele contrato assinado, né? E aí eu, enfim, acabou ficando para lá, mas eu vou voltar nesse assunto aqui porque acho que é muito legal, traz um ganho muito bom, tá?

  
  

### **00:41:39**

  

**Guilherme Malinski:** Mas é isso. Acho que eu imaginei que era outra coisa, o Léo ia puxar do lado dele, a gente ia apoiá-lo aqui a disponibilizar o contrato assinado, mas mudou um pouco o formato ali. Depois eu comecei a entrar na conversa com ele, tá? Aí, galera, eh, eu tenho bastante dúvida desse tema aqui, ó, da migração da SCD para acreditas fintec do qual é o tamanho desse épico aqui que a gente tá prevendo, tá? Eu não sei ainda, não sei se você já tem uma visão de como que tá, quantas pessoas seria legal a gente dedicar nesse tema, até quando ele pode ir, porque a gente tem bastante coisa que eu tô tocando aqui em mapeamento ainda, tá? Então, não sei se vocês têm alguma outra ideia que seria legal da gente trazer aqui também como uma entrega de valor. Eu tô tentando começar a puxar essas conversas mais ali com o Aurélio, o Ronaldo também do que que é esperado. A gente já falou muito disso antes, mas só trazendo um ponto de de um pedido de ajuda também, tá? É, aí tem bastante Boa. É, o Renato comentou um ponto legal, acho que não sei se todos estavam, mas eu acho que o Natã estava, deixa eu ver aqui como que tava a agenda.

  
  

### **00:42:46**

  

**Guilherme Malinski:** Acho que a gente agora antes da plan a gente teve uma agenda para falar sobre US case de CCB mãe. O Renato trouxe um pouquinho aqui no começo da planning que isso vai ser migrado do contexto de contracts para um novo uma nova não é uma nova aplicação, mas é num novo espacinho para ele para pro contexto de CCB Mãe.

**Henrique Luiz Sousa:** Sì.

**Guilherme Malinski:** E nesse movimento a gente vai precisar apoiá-los aqui também no que diz respeito à migral que tá aqui pro lado de LOAN, que é onde vai ficar, não é onde vai ficar ainda, que a gente tá finalizando lá o estudo. Vai ser feito, vai, vai ser puxado como fazer, levantar o esforço pra gente conseguir levantar a requisição e ver a priorização desse tema. Mas a gente deve ter ação aqui também. Eu vou colocá-lo aqui também, pô. Tô falando bastante colocá-la.

**Henrique Luiz Sousa:** Acho que é um estudo já.

**Guilherme Malinski:** Tô falando igual português de Portugal,

**Henrique Luiz Sousa:** É,

**Guilherme Malinski:** né? Colocalo, pô. Falando muito assim. Fala

**Henrique Luiz Sousa:** acho que o estudo já é importante a gente iniciar até para ter as dimensões do das

  
  

### **00:43:43**

  

**Guilherme Malinski:** aí.

**Henrique Luiz Sousa:** mudanças do nosso lado, né? Eh, e aí eu fiquei na dúvida ali, não achei que seria o fórum para conversar, mas eh uma vez que a gente já tem essa essa separação, nós deveríamos ter o conhecimento de CCB aqui dentro do de contracts

**Renato Filippelli:** Só o template,

**Henrique Luiz Sousa:** bem o template do contrato,

**Renato Filippelli:** né?

**Henrique Luiz Sousa:** né? Mas eh não, eu não eh saber o que precisaríamos dela.

**Guilherme Malinski:** O restante não, a gente só precisa precisaria dos templates, fazer a confecção dos templates e gestão de assinatura,

**Natan Rodrigues De Oliveira:** Вот.

**Guilherme Malinski:** tipo, é exatamente isso. E aí o restante deveria ficar tudo com essa aplicação aí, com esse com essa evolução aí que que a gente conversou. E aí ela faria toda a gestão, tanto da linha de crédito, eh, fluxo de baixa de gravam, que é o que o Edu comentou no finalzinho da agenda sobre mapear os use cases, que essa essa aplicaçãozinha deveria conter todas essas informações também, sabe? quando pode, quando não pode. Se eu preciso emitir um evento pra contrax, só sinalizar que o status daquele envelope tá finalizado, que é o que o Natan comentou, né, que CCB mãe não necessariamente ela tem um vínculo com a baixa de gravame.

  
  

### **00:45:03**

  

**Guilherme Malinski:** É mais um status interno do documento aqui dentro de casa. Então só para que as coisas funcionem legais, ela ia ser um, sei lá, um um quadrado que emite um monte de coisa pros lados, né? Tipo, ah, eu preciso mandar lá para Contrax, atualizar esse envelope, preciso baixar o Gravam, ele vai lá, baixa o Gravam, preciso atualizar o status em service, ele vai lá e faz, preciso consultar, sei. Enfim, é isso. Mas a gente não teria, pelo que eu entendi, não sei se eu tô falando muita besteira, mas pelo que eu entendi com o Edu, no momento que a gente faz a migração de cont, a gente não teria contexto nenhum sobre o tema mais, tá? E aí isso começaria a ter um outro ali, né? No momento pela conversa seria Luans. Aí eu já ia até conversar com a Gabi porque acho que Luan quem cuida é Lisa para falar que o tema tá indo para esse lado da discussão, só para que a gente consiga deixar todo mundo na mesma página e que a gente vai mapear ainda como fazer e levantar o esforço. Mas é isso. Falei besteira não, né? Acho que não, né?

  
  

### **00:46:09**

  

**Guilherme Malinski:** Sim. Tá balançando a cabeça. Ren falei besteira, pô.

**Renato Filippelli:** Não, pior que eu tô Não, não foi nesse. Não respondi você

**Guilherme Malinski:** Tá, eu deixei aqui porque é o que o Renato falou,

**Renato Filippelli:** não.

**Guilherme Malinski:** talvez a gente vai precisar apoiar, tá, nessa estrutura aqui. Então, já deixei mapeado aqui também no

**Renato Filippelli:** Aquele bonequinho da balança a cabeça assim no carro.

**Henrique Luiz Sousa:** Aí acho é aí vale até

**Guilherme Malinski:** carro, né?

**Henrique Luiz Sousa:** um a gente pensar de repente em contribuir Cer se a gente tiver algum pouco de de banda do nosso lado, né, para acelerar também, mas eh um bom ponto aí. Fala aí, Natã.

**Natan Rodrigues De Oliveira:** Oi, gente. Eh, eu eu só fiquei um pouco chocado desde o começo dessa reunião que só faltam quatro semanas para terminar o Q3. E aí tem bastante coisa ali, inclusive esse ponto que o Gui trouxe, né, do EPC Migrar esse CD para Fintec é um dos que eu queria discutir aqui também. O que que tá sendo esperado a gente entregar? É só uma spike ou é a migração per?

  
  

### **00:47:12**

  

**Natan Rodrigues De Oliveira:** Porque tá tendo muita coisa aí, muita, muita coisa sendo discutida aqui por nós, mas só são quatro semanas, né? Eu fiquei um pouco preocupado com isso.

**Guilherme Malinski:** O que, mano, eu vou até vou até te dar uma um parabéns aí quase para pro time todo. Eu acho que 80% do que a gente era esperado entregar em Q3 foi, tá? A gente fez até muita muita coisa aqui que a gente tinha previsto já. Até as mais esperadas ali foi a migração da API mesmo, que ela desbloqueou não só a assinatura ali automática pros casos de de contracts, né, que gera uma fatura de cartão de crédito e teria uma assinatura nesse caso, mas também um fluxo todo aqui que a gente automatizou, tá? tanto contrato um para N lá, que era um problema que a gente não tinha também. Assinatura em tela tava previsto para pra gente entregar para consignado. Ele saiu muito rápido na minha visão também. Assinatura em consignado. Já vai trazer um ganho bem legal ali também pra esteira, tá? O previsto ali de originação era mais de 100.000 1000 por mês,

  
  

### **00:48:16**

  

**Renato Filippelli:** O

**Guilherme Malinski:** considerando que os clientes teriam mais à disposição para assinar o contrato mais rápido. E aí, esses números, eu já tô com a Malu ali no pelo Slack, acho que ela tá de férias ali agora. Não sei, preciso só ver se ela já voltou. Acho que na semana passada ela estava, não lembro. E aí a gente,

**Natan Rodrigues De Oliveira:** voltou já.

**Guilherme Malinski:** eu vou Boa, boa. Então acabei de ver ela online aqui. Aí a gente já eu já vou voltar a levantar aqui o mapeamento com ela mensal para ver se a gente teve o ganho esperado de originação. E cara, tudo que a gente levantou lá, a única coisa que a gente ainda não finalizou foi contratos assinados no que daí eu eu entendi que era outra dinâmica lá com Lelv e enfim, aí acabou mudando um pouco e a gente assumiu muito mais coisa do que tava previsto, né? Então, endereço do Gravam em BSP, fluxo de CCB, mãe, a gente teve que apoiar em muita coisa aqui também. Só o migrar acreditas para fintec aqui, que é um tema que a gente seria legal terminar ainda ainda dentro do quarter, tá?

  
  

### **00:49:15**

  

**Guilherme Malinski:** E a e o que faltar desse tema aqui também, que é o que o Renato comentou. O resto aqui ele é esses dois, principalmente aqui, eles são um bônus aqui já pensando em Q4, tá bom? que já é um estudo com spike para que em Q4 a gente já inicie os desenvolvimentos, esses temas aqui e já deixa bem andamento, tá? Mas o que foi previsto aqui pro time, a gente tá até da minha visão ali do que que eu tinha mapeado já tá até mais do que o esperado, tá? A Gabi deu bastante feedback do componente também, a gente apoiou em tudo que pôde lá para nova arquitetura de alta também a gente assumiu bastante inersce no banquinho, bastante coisa no banquinho e é isso, tá? Só para não te deixar, pô, cara, falta muita coisa, não vamos entregar o que é esperado, mas acho que tá tudo dentro aqui, tá? Eu acho que é apenas o Migrar SCD da Credit Fintec que tava faltando

**Renato Filippelli:** Eu

**Guilherme Malinski:** aqui e finalizar a API aqui 1.9 para 3.0, tá? Olí, Renato.

**Renato Filippelli:** vou tentar responder o que o Nat perguntou. Eh, eu entendo que o Migrar CD era mais spike, tá?

  
  

### **00:50:24**

  

**Renato Filippelli:** Nathan, acho que de fato a execução não vejo tanto, preciso estimar, mas não vejo tão tão grande quanto o que a gente fez de Spike, porque cara é avaliação junto com vários times em paralelo, não é uma execução de fato, né? Mas eu acho que que pelo que eu lembre nas plenis a gente não chegou em bater o martelo de migrar e era mais avaliar e o e trazer um estimativo. Acho que talvez falta isso.

**Maicon Barbosa Fiuza:** Boa. Até indo nesse ponto que o Renato falou, eu acho que uma coisa que a gente tá fazendo nesse cara é deixar a casa pronta para migrar, né? Então a gente já tá fazendo a troca das filas SQS, a gente também tá tocando a parte doita Dog, então a gente tá deixando redondinho para quando a gente for migrar realmente só abrir os chamados lá de migração e começar a fazer os acompanhamentos.

**Renato Filippelli:** É,

**Maicon Barbosa Fiuza:** Fala aí,

**Renato Filippelli:** acho que talvez o desculpa por o Henrique,

**Maicon Barbosa Fiuza:** Nick.

**Renato Filippelli:** mas a gente falta dar mais visibilidade das próximas etapas, né, de assim,

**Maicon Barbosa Fiuza:** Uhum.

**Renato Filippelli:** previsão de quanto que a gente entende para fechar de ponta a ponta e o que que a gente consegue até quando.

  
  

### **00:51:32**

  

**Maicon Barbosa Fiuza:** Boa.

**Renato Filippelli:** Ah.

**Henrique Luiz Sousa:** Boa. Eh, eu entendo que uma vez que a gente já fez o spike e entendeu tudo que é necessário, acho que a gente pode já ir avançando no na migração de fato, né? Eh, talvez ela não caiba para para ser concluída em Q3.

**Renato Filippelli:** อ

**Henrique Luiz Sousa:** Não, não, não sei, ainda não tem essa visibilidade, mas acho que a gente pode usar o refinamento de amanhã para já encaminhar essa o os inícios dessa atividade. Eh, a gente pode mapear tudo que precisa ser feito, entender ali como que a gente consegue paralelizar essa isso, né?

**Guilherme Malinski:** Mas

**Henrique Luiz Sousa:** Mas eu não vi nenhum nenhum requisito forte,

**Guilherme Malinski:** Eu

**Henrique Luiz Sousa:** nada que bloqueasse a gente de já dar andamento. Então essa é a minha visão.

**Guilherme Malinski:** tenho a mesma visão, tá? Eh, e acho que é isso. Tipo, eu também queria ter só essa visão, porque eu também não faço ideia, tá? Do que que do que que até atéonde a gente entende que é o migrar o SCD para acreditas fintec, sabe? Acho que eu eu até tentei pedir para Aurélio me explicar um pouco, mas eu confesso que foge muito ele.

  
  

### **00:52:51**

  

**Guilherme Malinski:** Eu fico muito confuso. Mas é isso, sabe? A gente conseguir ter essa visão ali do que que a gente vai precisar fazer. Acho que o Michael deu a visão que a gente tá mapeando, a tá ajeitando a casa para conseguir fazer os próximos passos ali. Mas a gente tem dimensão desse projeto aqui de quando que ele vai terminar, o que que vai faltar, o que que realmente é crítico pra gente conseguir finalizar ele, tá? que daí acho que é uma uma entrega que a gente tinha previsto também pro pro Q3 aqui, tá? De controx também. Mas é isso, tá? Qualquer coisa também a gente acho que principalmente ali pensando em entrega, se for muito grande ali, a gente puxa, continua tocando o tema, caso ele escorregue ali, acho que sem problemas também, tá? Acho que aqui é um bônus da própria aplicação da plataforma que a gente tá fazendo, que ela traz um ganho ali pensando em se adequar aos padrões da Creditas também, enfim. Tá? Então é isso, tem um outro tema aqui que eu tô voltando ali com a TAT, mas enfim, acho que já deu horário aqui, mas só vou passar com vocês que é o do IQ externo e os débitos detalhados no banquinho, tá?

  
  

### **00:53:50**

  

**Guilherme Malinski:** Esse tema ele foi despriorizado há um tempo ali porque eles não iam usar as as não iam pensar no fluxo automático. Eles vão seguir de forma manual, por enquanto,

**Henrique Luiz Sousa:** Yeah.

**Guilherme Malinski:** gerando uma tarefa lá dentro do backoffice da nova arquitetura pros analistas pegarem manualmente os boletos, identificarem os débitos totais e isso ser enviado lá pro time do banquinho fazer como mais ou menos faz hoje lá na antiga arquitetura de auto de forma manual, tá? Eu tô voltando nesse tema com ela porque talvez a gente queira mexer nesse fluxo aqui em algum momento e ele tem bastante impacto aqui pra gente de contrix, né? que hoje é a gente que envia o IK externo lá,

**Renato Filippelli:** Ja.

**Guilherme Malinski:** o boleto de IK externo pro banquinho referenciando o Doc ID e eles só fazem a quitação do lado deles, né?

**Renato Filippelli:** Ô, Gui, isso tá para comercial, entrar em contato com o cliente, coletar os documentos e já persistir na LAP. Eh, e eu entendo que Contrax já tá já tá fazendo tudo isso.

**Guilherme Malinski:** Isso. Eh, eu, se eu não me engano, o do que você falou é o consultor vai lá, pega o boleto de IK externo depois ou antes da assinatura, que é o que o Renan tá comentando lá comigo que vai funcionar.

  
  

### **00:55:00**

  

**Guilherme Malinski:** A gente tem esse mapeamento ali também. No momento que é coletado o boleto de IK externo, ele vai ser anexado lá no backoffice pelo consultor. E esse IQ externo, ele tem que ficar visível para um analista lá do banquinho baixar manualmente esse boleto de IQ externo para poder fazer a baixa do IQ do lado de banquinho, tá? Pelo que eu sei,

**Renato Filippelli:** Ne.

**Guilherme Malinski:** Contrax hoje não consegue, na verdade, a gente consegue pegar o doc ID desse IK externo anexado a partir da LAP e encaminhá-lo pro banquinho. Só que hoje, pelo que eu vi, o banquinho não tem como visualizar esse, não tem não tem aonde você incluir esse OK de lá externo. Eles não fazem isso lá, sabe? Não sei se o Natan consegue me complementar aqui sobre esse. A gente chegou a falar muito sobre esse tema aqui do IK externo referencial do externo na LAP pro banquinho poder ter visão do documento. Você lembra, Natã, quando a gente

**Natan Rodrigues De Oliveira:** Não. Sim. Eh,

**Guilherme Malinski:** comentou?

**Natan Rodrigues De Oliveira:** a gente já tá fazendo isso, tá? A gente pega o Dock ID, manda pro banquinho, o banquinho já registra lá do lado deles.

  
  

### **00:56:06**

  

**Natan Rodrigues De Oliveira:** O ponto é que eles ainda não tm uma integração com a plataforma de documents para fazer o download desse boleto. Aí, por enquanto, eles estão seguindo o fluxo anterior, né, que é ver pelo ou pelo slack ou pelo uma planilha,

**Guilherme Malinski:** Isso é isso aí.

**Natan Rodrigues De Oliveira:** certo?

**Guilherme Malinski:** É isso,

**Natan Rodrigues De Oliveira:** M.

**Guilherme Malinski:** é isso aí, ô Renato. É, é essa, essa pontinha, tá?

**Renato Filippelli:** Tá,

**Guilherme Malinski:** A gente na pode falar,

**Renato Filippelli:** mas a gente tá mandando a informação.

**Guilherme Malinski:** a gente é só que não fica o fluxo fechado,

**Renato Filippelli:** Eh,

**Guilherme Malinski:** né? O time do Banquinho não conseguiria prever esse ajuste do lado deles, priorizar,

**Renato Filippelli:** ah,

**Guilherme Malinski:** né?

**Renato Filippelli:** wer cord.

**Guilherme Malinski:** Isso.

**Renato Filippelli:** Nossa,

**Guilherme Malinski:** A gente faria o inerce lá para poder ajustar essa pontinha final e o fluxo ficar redondo,

**Renato Filippelli:** cara,

**Guilherme Malinski:** tá?

**Renato Filippelli:** isso tá para ser lançado, tá do lado da esteira core

**Guilherme Malinski:** Sim, sim. Mas não impacta,

  
  

### **00:56:46**

  

**Renato Filippelli:** component.

**Guilherme Malinski:** tá? Isso foi alinhado com a TAT de que o analista do banquinho vai precisar abrir o backoffice, baixar o boleto de externo manualmente, por conta que não foi priorizado esse nerers, tá? É isso mesmo.

**Erika Miwa Takahama:** Mas a gente não colocou a aba de débitos lá no visualizador de LEP ainda.

**Guilherme Malinski:** É, não, o dos débitos.

**Erika Miwa Takahama:** A gente só colocou nome decisões.

**Guilherme Malinski:** O do débitos ou o IQ

**Erika Miwa Takahama:** É que a gente tá colocando tudo junto, né? O débito vai aparecer com IK,

**Guilherme Malinski:** externo?

**Erika Miwa Takahama:** mas o boleto do IK eh a gente só tá mostrando no decisões assistidas. Então tô entendendo que se ele for abrir o backf, ele precisa est no

**Guilherme Malinski:** É, eu não sei muito bem, tá? Mas é é isso mesmo que você falou.

**Erika Miwa Takahama:** visualizador.

**Guilherme Malinski:** O a a Tati já previu lá um local que os analistas vão consultar esse documento, baixá-lo e poder fazer a quitação. Não sei se é, eu falei backofice porque eu não não lembro, tá?

  
  

### **00:57:40**

  

**Guilherme Malinski:** Não sei se acho que é o visualizador de lap mesmo, que é onde fica todos os documentos lá.

**Erika Miwa Takahama:** É, então, mas é é que não tá no visualizador ainda.

**Guilherme Malinski:** Documento de que

**Erika Miwa Takahama:** É, a gente só ia mostrar no decisões assistidas,

**Guilherme Malinski:** externo.

**Erika Miwa Takahama:** a gente ia deixar essa entrega para colocar no visualizador para depois.

**Renato Filippelli:** Porque não tinha dependência pós contratos.

**Erika Miwa Takahama:** É.

**Guilherme Malinski:** Tá.

**Renato Filippelli:** Acho que precisa alinhar direitinho isso aí.

**Guilherme Malinski:** É,

**Renato Filippelli:** Acho que vale um só para ver se a gente que caminho a

**Guilherme Malinski:** eu vou falar com ela aqui de novo só para entender o fluxo.

**Renato Filippelli:** gente

**Guilherme Malinski:** Beleza,

**Renato Filippelli:** segue.

**Guilherme Malinski:** mas eu já vou chamar ela aqui já. Boa. Acho que é isso, galera. Só isso tudo. Vou voltar nesse tema aqui com ela que eu já tô

**Renato Filippelli:** Às vezes a gente consegue correr para disponibilizar no banquinho.

**Guilherme Malinski:** tô

**Renato Filippelli:** Isso é uma alternativa. Não vejo tecnicamente ser tão complexo, não.

**Guilherme Malinski:** tá quem que tá lá

  
  

### **00:58:38**

  

**Renato Filippelli:** É só, é só uma API, é só chamar um Natã.

**Guilherme Malinski:** Kom.

**Renato Filippelli:** Faz isso aí, ó. Assim, ó. Quer só mandar o token da WSS3 que o Cláudio pegou fez assim porque

**Natan Rodrigues De Oliveira:** Tôpado,

**Renato Filippelli:** pegou um exemplo do Natã.

**Natan Rodrigues De Oliveira:** tô ocupado com bug, com outras coisas aí. Não dá certo

**Renato Filippelli:** Não,

**Guilherme Malinski:** Mas o,

**Renato Filippelli:** só Natana, todo todo mundo

**Guilherme Malinski:** mas uma dúvida, eh,

**Natan Rodrigues De Oliveira:** não.

**Guilherme Malinski:** a gente além de consultar a partir daquele doc ID externo que vai tá na

**Renato Filippelli:** consature

**Guilherme Malinski:** lap, o documento em documents, eles precisariam que aparecesse a linha digitável daquele boleto e externo lá, né?

**Renato Filippelli:** do seu trust de fazer o CR.

**Natan Rodrigues De Oliveira:** Vi,

**Guilherme Malinski:** É, você lembra desse tema, Nata, que eles falaram que acho que ou uma forma de lá no

**Natan Rodrigues De Oliveira:** lembro sim. Lembro sim.

**Guilherme Malinski:** banquinho do momento que eles solicitam a visualização desse doc externo, ele baixasse e o analista pudesse incluir manualmente, sabe?

  
  

### **00:59:31**

  

**Guilherme Malinski:** Eu acho que é isso. Esse documento tem que de alguma forma conseguir ser baixado lá pela pelo banquinho, mas acho que documento já permite isso, né, o download.

**Renato Filippelli:** Sì.

**Guilherme Malinski:** Então é só essa.

**Natan Rodrigues De Oliveira:** Já.

**Guilherme Malinski:** É, dá para fazer assim no primeiro momento, tá? Não precisa ser o OCR não. Tá, mas beleza. Eu vou voltar nesse tema ali, vou ver o o que dá para sair com com primeira entrega. Mas eu, cara, tenho quase certeza. Tá tudo certo isso aqui, tá? Eu que eu não sei falar mesmo, cara. Tô tô meio doidinho, mas eu acho que esse aqui tá tudo certo. do I externo já, mas eu vou confirmar lá e eu mando no canal para vocês ficarem sabendo também. Belê, fechou, galera. Valeu, então, muito obrigado. Bom fim de tarde aí. Estamos juntos.

**Natan Rodrigues De Oliveira:** Valeu, gente.

**Renato Filippelli:** Valeu,

**Natan Rodrigues De Oliveira:** Falou.

**Erika Miwa Takahama:** Valeu,

**Natan Rodrigues De Oliveira:** Yeah.

**Erika Miwa Takahama:** pessoal.

**Renata Dias Batista:** Valeu,

**Maicon Barbosa Fiuza:** Valeu,

  
  

### **A transcrição foi encerrada após 01:00:19**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr