# **ð Observações**  

 ago. 27, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MjdUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?usp=drive_web&tab=t.2ayzfl9vgqfl) 

  
  

### **Resumo**

Discussão sobre métricas do CAF com ativação total e alinhamento de políticas técnicas para otimização de fluxos.  
  
**Desempenho e ativação CAF**  
A validação em produção demonstrou taxas de finalização superiores em comparação com o provedor anterior. Ficou decidido manter o fluxo do CAF ativo em 100%.  
  
**Alinhamento de políticas técnicas**  
Discussões focaram na separação entre políticas de documentoscopia e biometria para evitar conflitos de nomes. A arquitetura de testes em ambiente de staging foi priorizada para isolamento de dados.  
  
**Estratégia de impacto comercial**  
Houve alinhamento sobre a adoção de linguagem focada em negócio nas entregas técnicas. A reutilização de dados de documentoscopia foi avaliada como estratégia para otimizar a conversão de leads.

  
  

### **Decisões**

## **Alinhada**

  - **Estratégia de entrega Autofim** A manutenção do uso de "result details" na entrega de sexta-feira foi aprovada para evitar atrasos, com compromisso de refatoração na semana seguinte.
  - **Redirecionamento de solicitações de suporte** O suporte técnico foi centralizado no time de "Core Components", deixando de utilizar o antigo fluxo de "Risk Solutions".
  - **Uso do CAF definido em 100%** A implementação foi alterada para 100% de uso do CAF, descartando o teste A/B para este fluxo devido ao baixo volume e resultados positivos.
  - **Estratégia de arquitetura para reaproveitamento** O reaproveitamento de documentos será realizado via novo endpoint dedicado, prevenindo vazamento de regras de negócio entre diferentes domínios.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=EfRDi92obaEajN8M0K4UDxIROBEBMgUIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=EfRDi92obaEajN8M0K4UDxIROBEBMgUIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Gustavo Akira Uekita\] Reunir com Autofim: Agendar uma reunião de arquitetura com a equipe de Autofim para discutir o plano de refatoração e os motivos do uso de detalhes de resultados como indicador. A reunião deve ocorrer na próxima semana.
  - \[Luiz Morais\] Criar alarmes CAF: Verificar os custos de implementação e criar alarmes específicos para monitorar erros no fluxo do CAF. O objetivo é garantir uma notificação eficiente em caso de falhas.
  - \[Luiz Morais\] Finalizar testes Benefícios: Executar os testes de ponta a ponta para a integração de benefícios. O objetivo é concluir a pendência ainda hoje.
  - \[Thiago Lobo da Silva\] Revisar PRs: Realizar a revisão das solicitações de mudança pendentes para evitar o acúmulo de trabalho. Serão dedicadas 2 horas para esta atividade.
  - \[O grupo\] Preparar iPhones: Preparar os iPhones de uso profissional para testes de aplicativos. O processo deve ser realizado seguindo as orientações de Charles Oliveira ou Paulo Leandro Souza.
  - \[O grupo\] Reunião CS: Participar da reunião técnica com a equipe de Sucesso do Cliente agendada para amanhã. O foco é discutir as melhorias na experiência do usuário.
  - \[Thiago Lobo da Silva\] Alinhar campos DS: Alinhar com a equipe de Ciência de Dados os campos necessários para o widget de jornada do cliente. Esta ação é essencial para garantir a consistência dos dados exibidos.
  - \[Gustavo Akira Uekita\] Definir responsabilidades: Assumir a responsabilidade pela separação de política, enquanto Thiago Lobo da Silva cuidará do backoffice após finalizar a parte de relatórios de conformidade.
  - \[Gustavo Akira Uekita\] Criar card de reaproveitamento: Criar um card para o projeto de reaproveitamento de documentos, visando implementar melhorias e evitar vazamento de domínio na arquitetura.
  - \[The group\] Medir impacto das entregas: Realizar medições antes e depois de cada entrega para justificar o impacto das melhorias e dar visibilidade aos resultados do time.

  
  

### **Detalhes**

  - **Uso de Detalhes de Resultado na Validação de Autofim**: Gustavo Akira Uekita relatou que a equipe de Autofim utilizou \`result details\` como indicador de aprovação e rejeição no Document, o que gera engessamento técnico ([00:01:24](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.id91zgasmyit)) ([00:03:41](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.2g2u8uhabhxn)). Gustavo Akira Uekita informou que realizou um PR e manteve o uso temporário de \`result details\` para não atrasar a entrega crítica programada para sexta-feira, agendando uma conversa na semana seguinte para propor uma refatoração ou máquina de estado ([00:02:35](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.fngobmdijo2k)).
  - **Redirecionamento de Demandas do Risk Solutions**: Gustavo Akira Uekita comentou que conversou com Vinícius Fragado, representante do Risk Solutions, e orientou a direcionar dúvidas futuras para os componentes públicos (Core Components). Henrique Luiz Sousa lembrou que o Risk Solutions era a antiga tribo Fin Risk ([00:05:47](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.7uh4b2okys6o)).
  - **Atualizações de Gustavo Akira Uekita nas Entregas**: Gustavo Akira Uekita relatou que começou a salvar validações do Document Manager no Document para pesquisas futuras e troubleshooting. Além disso, Gustavo Akira Uekita criou uma action para gerar OpenAPI e Postman a partir do Dev Experience, eliminando um ponto de manutenção em Trust ([00:06:50](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.z5gp38fiiys)).
  - **Alinhamento sobre Políticas em Autofim**: Henrique Luiz Sousa questionou se o Autofim executa a política de contrato em relação à documentoscopia, ao que Gustavo Akira Uekita confirmou, apontando que ainda não existe uma política separada para documentoscopia e que o fluxo segue o padrão de decisão existente ([00:08:16](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.8jcp2ha1kyj1)).
  - **Resultados e Métricas da Migração para o CAF em Produção**: Luiz Morais apresentou os dados da validação em produção do CAF, indicando que houve 10 leads passando, com 12 ingestões criadas e 9 completadas em torno de 20 tentativas (média de duas tentativas por lead) ([00:10:20](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.v2mnuzpu64lk)). Luiz Morais destacou que a maioria passou sem erros e os quatro leads com erros decorreram de fechamentos antecipados de câmera pelos usuários ou problemas em infraestruturas externas como Kong e Carp ([00:12:09](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.nej0xybjldq)).
  - **Comparação de Conversão entre CAF e Serasa**: Luiz Morais relatou que criou uma tabela no dashboard de gestão de documentos, apontando que a taxa de finalização do CAF atinge 75% das criações, superando o Serasa que marca 67.6%, o que indica uma experiência mais curta e eficiente no CAF. Luiz Morais propôs deixar o CAF ativo em 100% dado o volume baixo diário, ao que Henrique Luiz Sousa concordou após debater o monitoramento ([00:13:31](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.lj41kiy2f1k1)).
  - **Monitoramento e Alarmes para o Fluxo do CAF**: Henrique Luiz Sousa e Luiz Morais discutiram a criação de alarmes específicos para o fluxo do CAF para garantir a rápida identificação de falhas antes de manter o fluxo ligado durante o final de semana ([00:14:45](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.nsbp0xd4y5z2)). Luiz Morais mencionou que verificará o custo de um alarme mais específico e que continuará acompanhando os 130 leads diários, dos quais cerca de 15% chegam ao final ([00:15:51](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.89w9cmvy5fdg)).
  - **Progresso no Teste de Benefícios**: Luiz Morais informou que focará na conclusão dos testes end-to-end do fluxo de Benefícios até o final do dia, após liberar a validação em produção. Henrique Luiz Sousa ressaltou a importância de garantir a qualidade devido ao volume expressivo de leads em Benefícios ([00:17:47](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.yxf18jancy1k)).
  - **Contato do Customer Success do Serasa e Reunião Técnica**: Henrique Luiz Sousa compartilhou que Ronaldo relatou contato de uma pessoa do time de Customer Success do Serasa informando que estão corrigindo problemas relatados devido à queda de volume percebida. O Serasa solicitou uma agenda técnica para o dia seguinte, e Gustavo Akira Uekita se voluntariou para representar a equipe Trust junto com representantes de componentes ([00:19:39](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.wvapn4r7cjxg)).
  - **Atualizações de Thiago Lobo da Silva nas Entregas**: Thiago Lobo da Silva relatou que finalizou a tarefa de persistir o resultado de approved capture no save metadata e iniciou transações atômicas, restando alinhamentos com Data Science sobre campos e exibição no Customer Journey Widget e políticas ([00:20:58](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.m9fevdwe1z55)).
  - **Automação de Revisão de PRs e Logs**: Luiz Morais e Gustavo Akira Uekita discutiram o uso de ferramentas de Inteligência Artificial e scripts para monitorar pipelines de PR, enriquecer logs e automatizar análises repetitivas ([00:25:06](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.tqj4fixi8mmq)). Luiz Morais e Gustavo Akira Uekita levantaram preocupações sobre a tendência de examinar apenas o diff do código em vez de arquivos inteiros devido à confiança excessiva em IA ([00:26:12](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.5dktbsiwj27g)).
  - **Preparação de Dispositivos Móveis para Testes**: Gustavo Akira Uekita propôs verificar quais participantes possuem iOS para iniciar o processo de cadastro de iPhones como testáveis na infraestrutura de mobile core, auxiliando em testes futuros de integrações no aplicativo ([00:28:16](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.40fudo8mqtkh)). Gustavo Akira Uekita sugeriu contatar Charles Oliveira ou Paulo Leandro Souza para obter o passo a passo ([00:29:12](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.bcejkl6zcf8z)).
  - **Metodologia de Testes e Isolamento de Staging**: Luiz Morais e Gustavo Akira Uekita debateram a importância de testes isolados em ambiente de staging para evitar o acúmulo de dados residuais e efeitos colaterais em bases externas ([00:32:10](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.6pxl4z7yj8uk)). Luiz Morais indicou a viabilidade técnica de criar shells separados para microfrontends em staging, enquanto Gustavo Akira Uekita reforçou que isso evita poluir bancos de dados de outros sistemas ([00:34:20](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.ra08mgprypay)).
  - **Separação de Políticas de Documentoscopia e Biometria**: Gustavo Akira Uekita se voluntariou para assumir a tarefa de separação de políticas entre documentoscopia e biometria com o time de Data Science, enquanto Thiago Lobo da Silva assumirá o back-office após concluir a tarefa de CR ([00:35:17](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.cgq4ccnit5gl)). Gustavo Akira Uekita destacou problemas anteriores causados por políticas com nomes duplicados ([00:36:23](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.wwf5delkellw)).
  - **Estratégia de Orquestração e Métricas de Conversão**: Luiz Morais sugeriu priorizar a implementação do fluxo de Benefícios para coletar métricas de conversão e refinar a perda do CAF antes de habilitar a orquestração com fallback e, posteriormente, aplicar no Autofim ([00:37:31](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.ee82we4t4mxz)). Luiz Morais e Thiago Lobo da Silva enfatizaram a necessidade de mapear métricas de baseline, como leads em gray zone recuperados pelo back-office, para justificar o impacto comercial das entregas ([00:38:54](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.91i4p0mzyat4)).
  - **Visibilidade e Marketing das Entregas de Negócio**: Luiz Morais e Gustavo Akira Uekita debateram a importância de adotar uma linguagem voltada ao impacto de negócio, como "contingência" e "redução de dependência de fornecedores", nos títulos de PRs e entregas, em vez de termos puramente técnicos, para facilitar a compreensão gerencial ([00:40:47](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.tjxc5dbl1y7z)).
  - **Refluxos Automatizados em Microfrontends**: Gustavo Akira Uekita e Luiz Morais discutiram a criação de mecanismos de refluxo diretamente nos microfrontends para reduzir o atrito do cliente e evitar fluxos complexos em caso de falhas pontuais como problemas em documentos ([00:44:19](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.euai2xy27b30)).
  - **Isenção de Documentoscopia e Reutilização de Dados**: Luiz Morais e Gustavo Akira Uekita conversaram sobre a possibilidade de isentar a documentoscopia para clientes que já possuem documentos válidos autenticados dentro de um prazo de 6 meses, estratégia já utilizada no top-up de benefícios ([00:45:12](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.g2k0udh6w29)). Gustavo Akira Uekita propôs a criação de um endpoint específico de reaproveitamento de documentos em Trust para evitar vazamentos de regras de negócio de outras unidades no domínio central ([00:50:34](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.sc695w87g9gv)).
  - **Histórico da Squad Trust e Rotatividade de Pessoal**: Luiz Morais e Gustavo Akira Uekita relembraram o histórico de criação da squad Trust, completando aproximadamente dois anos, discutindo a rotatividade de pessoal, contratações e as experiências iniciais das pessoas participantes ao ingressarem na empresa ([00:54:07](https://docs.google.com/document/d/1WkTAU-_jzeNELnjyg2ppIAw1DxQfw1ryCkdbU4tq6k0/edit?ouid=108913238464406425154#heading=h.9mo2p9ammzve)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=EfRDi92obaEajN8M0K4UDxIROBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 27, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:23**

  

**Gustavo Akira Uekita:** Ah, bom dia, Thiago.

**Luiz Morais:** E

**Gustavo Akira Uekita:** Qu

**Thiago Lobo da Silva:** Bom dia,

**Luiz Morais:** é,

**Gustavo Akira Uekita:** bl

**Luiz Morais:** vocês viram essa agenda aí também?

**Thiago Lobo da Silva:** Yeah.

**Luiz Morais:** Quando eu dei a agenda já tava aqui na cara

**Gustavo Akira Uekita:** olhei,

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** nossa senhora, do nada uma agenda aqui, que isso? 9:30. Eu tava resolvendo mel para alto fim. Eu falei:"Nossa, gente, que isso? Eu tinha esquecido que a gente tem mãof com eles.

**Luiz Morais:** Aconteceu alguma coisa aqui no meu despertador. Eu desperto 8 horas normalmente. Aí quando era 9, quase 9 e pouco, quase 9:30, quase na hora da reunião aqui. Aí foi minha esposa falou despertador não te acordou não. Eu saí sem nem repetir o cabelo. tá reunindo agora que não pode acontecer quando você o despertador

**Gustavo Akira Uekita:** Ó, a próxima reunião de é a

**Luiz Morais:** atrás é uma reunião mais cedo do que as outras.

**Gustavo Akira Uekita:** única coisa que não faz acontecer aconteção, cara.

  
  

### **00:01:24**

  

**Gustavo Akira Uekita:** É os não, hoje eu acordei com mensagem do Vinícius lá em que sou eu falei:

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** "Nossa, senhora,

**Luiz Morais:** tava lá na cama ainda,

**Gustavo Akira Uekita:** ó,

**Luiz Morais:** eu vi essa a Kira conversando com dis aconteceu não sei o quê, meu Deus do céu, um incidente. Aí quando eu li aí eu bom.

**Gustavo Akira Uekita:** sta. Nossa, bom dia, ministro. A, aí eu já expliquei, já já fiz até o PR que ele pediu. Semana que vem a gente vai discutir melhor essa solução que eles querem, que eles estão implementando, porque se basear em resulta detail para fazer as coisas é os sendo bem sincero, mas assim, detalhe de implementação presta é 100% entendível, mas é bom a gente já conversar com ele semana que vem para a gente fazer um plano de refatoração pelo menos ou entender os motivos pelo que usar Resul Dilsos como indicador, né? Já que result é uma stream que pode colocar qualquer coisa.

**Luiz Morais:** Podear

**Gustavo Akira Uekita:** Tecnicamente é não é o resultado é um detalhe, né?

**Luiz Morais:** é muito canônica confiável,

**Gustavo Akira Uekita:** Não, não é,

  
  

### **00:02:35**

  

**Luiz Morais:** né?

**Gustavo Akira Uekita:** não é não é nem depotente tecnicamente se você for pensar, né? Quando você analisa que a valida, se a gente colocar uma validação nova, a gente vai ter que se ater por causa que um consumidor pensa desse jeito, é um pouquinho complicado. Ã, por isso que na verdade é bom a gente conversar com eles, entender os motivos, propor algo diferente. né? Por exemplo, se precisar de pending, etc., a gente pode propor que eles façam um processo flow dentro de dentro de docum ou que eles façam uma máquina de estado dentro deles,

**Luiz Morais:** Não

**Gustavo Akira Uekita:** né? Não faz muito sentido o document também tem uma máquina de estado. Eh, a não ser que seja algo muito específico para documento, mas ao mesmo tempo exato.

**Luiz Morais:** deixa, deixa ficar agnóstico, né?

**Gustavo Akira Uekita:** Esse é o

**Luiz Morais:** A gente pode deixar algum metadata lá e coloca o que quiser,

**Gustavo Akira Uekita:** ponto.

**Luiz Morais:** alguma coisa desse sentido. Bora.

**Gustavo Akira Uekita:** Fora isso fica muito ruim pra gente, porque senão a gente vai estar se desdobrando muito para um fluxo específico de uma B

**Luiz Morais:** Isso.

  
  

### **00:03:41**

  

**Gustavo Akira Uekita:** específica que tecnicamente não vai servir pras outras. Ã, a gente já tem campos livres dentro do próprio documento, que é são as tags. São nesse sentido, a gente até que deixa bastante coisa passar. Eu já vi gente colocando em tag com informação importante. Então é bem é bem legal a gente semana que vem, eu combinei com eles, né, da gente fazer uma conversa sobre essa arquitetura, o que que eles pensaram para a solução, mas para não atrasar a entrega atual deles, né, que é a entrega de sexta-feira, eu já vou já fiz essas alterações. Opa, bom dia, gente.

**Luiz Morais:** Bom dia.

**Henrique Luiz Sousa:** E aí, gente? Bom dia,

**Gustavo Akira Uekita:** É, dando contexto, sexta-feira, ou seja, amanhã, tem uma entrega importante de autofim em relação a e eles estão usando document para fazer algum tipo de verificação de validação. Eh, o que que acontece? Eles estão usando results como padrão, ou seja, eles estão verificando o resultado pelo result. Eh, isso é um problema tecnicamente pra gente por causa que isso ingessa a parte de results. Segundo resultar a

  
  

### **00:04:50**

  

**Henrique Luiz Sousa:** Угуm.

**Gustavo Akira Uekita:** entrega deles, eu combinei o seguinte, a gente mantém o resulted pra gente liberar essa entrega de sexta-feira, ou seja, a entrega de amanhã,

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** a gente combinar e a gente conversar com eles semana que vem para rever essa rever essa solução, entendeu? quais foram os pontos deles para ele usar o resumo de details, etc., paraa gente propor outro tipo de solução ou uma refaturação.

**Henrique Luiz Sousa:** Boa. Beleza.

**Gustavo Akira Uekita:** Beleza?

**Henrique Luiz Sousa:** Beleza. É, o risco não é pra gente, tá? O risco é para eles, porque se a gente mudar eles quem vão ficar sem o dado.

**Gustavo Akira Uekita:** Exato. Mas, mas isso que Mas para isso,

**Henrique Luiz Sousa:** Mas boa, boa.

**Gustavo Akira Uekita:** pra gente não atrasar uma entrega crítica para autofim,

**Henrique Luiz Sousa:** Quebrar eles. Uhum.

**Gustavo Akira Uekita:** eu já falei,

**Henrique Luiz Sousa:** Boa,

**Gustavo Akira Uekita:** então vamos fazer esse rollback,

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** vou fazer essa parte e já libera para vocês,

**Henrique Luiz Sousa:** Uhum.

  
  

### **00:05:47**

  

**Gustavo Akira Uekita:** para vocês entregarem sexta-feira e a gente conversa posteriormente.

**Henrique Luiz Sousa:** Fechado. Quem que é?

**Gustavo Akira Uekita:** É, o Vinícius Fragado veio conversar com o Vinícius Fragado e ele foi conversar com a gente.

**Henrique Luiz Sousa:** Não. Uhum.

**Gustavo Akira Uekita:** Risk solutions.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Também eu redirecionei ele para core compon para ele paraas próximas dúvidas, próximas perguntas, ele chamar a gente

**Henrique Luiz Sousa:** Boa. Ah,

**Gustavo Akira Uekita:** lá.

**Henrique Luiz Sousa:** beleza.

**Gustavo Akira Uekita:** É costume do pessoal, eles usavam risk solutions. Aí agora eu tô redirecionando cada pessoa que chama por lá para qual componentes públicos.

**Henrique Luiz Sousa:** Eh,

**Gustavo Akira Uekita:** Mais fácil.

**Henrique Luiz Sousa:** é que o risk, o risk solutions era fin risk, né, que era nossa antiga tribo.

**Gustavo Akira Uekita:** É,

**Henrique Luiz Sousa:** Então vai

**Gustavo Akira Uekita:** faz sentido.

**Henrique Luiz Sousa:** sentindo boa. Vamos lá para dele.

**Gustavo Akira Uekita:** Ô,

**Henrique Luiz Sousa:** Só falta o Gui aqui, mas às vezes o Gui tá em outras agendas também, não consegue ver. Vamos começando.

**Gustavo Akira Uekita:** então vou compartilhar aqui.

  
  

### **00:06:50**

  

**Gustavo Akira Uekita:** Beleza, pessoal? Começando da esquerda para direita. Eh, da esquerda para a direita. Da esquerda para a direita. Eu na parte de entregas, eu comecei a salvar validation de document manager em document. Antes a gente não tava salvando, então basicamente não tinha como salvar pelo documento se ele passou por uma documentoscopia manager ou não. Isso vai ajudar tanto para pesquisas futuras, por exemplo, a pesquisa de a ou pesquisa de reuso de documentos, né? Tanto que o time de benefícios usa isso em documentoscopia digital. Então, se eles ligarem para documentos copiar minha energia, isso seria bem interessante também ajuda pra gente fazer algum tipo de trouble shooting, tá bom? H, eu fiz outra, eu escrevi outra tarefa pra gente escrever, utilizar action generate open API e Postman do Deb experience pra gente entrar no novo padrão. Essa action fui eu que fiz lá no criar o P no Dev Experience, então já a gente já vai começar a utilizar ela. Isso retira o nosso a retira uma das actions que a gente já tinha, que era a parte gerar postms, só que ela era tecnicamente de Trust, isso criava mais um ponto de manutenção.

  
  

### **00:08:16**

  

**Gustavo Akira Uekita:** Isso isso deixa a gente no novo padrão e também não determina eh uma manutenção nossa. Isso já fica mais fácil de a gente evoluir junto com a nova arquitetura de Debx STS. E também eu tô fiz essa tarefa que é o que eu tava comentando no prédate de que o pessoal tava usando Resul Details como approved rejected lá em Autofim. Eu já fiz o PR dela, já subi em stage para eles continuarem os testes e tô esperando o e tô esperando a aprovação. Pode falar,

**Henrique Luiz Sousa:** nesse caso da de autofim,

**Gustavo Akira Uekita:** Henrique.

**Henrique Luiz Sousa:** eh, só para Jo. entender um pouco melhor. É uma, eles estão olhando documentoscopia,

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** o resultado de documentoscopia em document, mas eles estão executando

**Gustavo Akira Uekita:** Isso.

**Henrique Luiz Sousa:** política.

**Gustavo Akira Uekita:** Eh, p\*\*\*. Eh, eu que eu não sei exatamente, mas provavelmente eles vão executar a política de contrato,

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** eu acho, por causa que ainda não existe a política apartada de documentoscopia.

**Henrique Luiz Sousa:** Hum. Tá.

**Gustavo Akira Uekita:** Então,

**Henrique Luiz Sousa:** Tá bom.

  
  

### **00:09:27**

  

**Gustavo Akira Uekita:** segue o mesmo padrão lá de decision e

**Henrique Luiz Sousa:** Isso.

**Gustavo Akira Uekita:** etc.

**Henrique Luiz Sousa:** Uhum. Tá bom. Beleza. É produto novo lá em Altofim.

**Gustavo Akira Uekita:** E que eu eh ele não me deu

**Henrique Luiz Sousa:** O que que é?

**Gustavo Akira Uekita:** muitos muitas informações.

**Henrique Luiz Sousa:** Não tá

**Gustavo Akira Uekita:** Eu perguntei como seria o Fux,

**Henrique Luiz Sousa:** tranquilo,

**Gustavo Akira Uekita:** mas ele mas como é algo muito crítico, eu só decidi deixar passar o stage depois depois a gente continua as conversas.

**Henrique Luiz Sousa:** tá? pensando até a gente se não precisaria criar um produto separado, um flow também e tal para eles usarem,

**Gustavo Akira Uekita:** Uhum. Sim, faz.

**Henrique Luiz Sousa:** mas boa,

**Gustavo Akira Uekita:** Não é exatamente faz sentido.

**Henrique Luiz Sousa:** boa.

**Gustavo Akira Uekita:** Tanto que eu ia propor para eles se fosse uma questão de pending, como eles falaram, de a gente fazer esses steps dentro de um processo flow para ser mais fácil de manutenção e também para

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** seguir um padrão de trust.

**Henrique Luiz Sousa:** Uhum. Tá bom.

  
  

### **00:10:20**

  

**Henrique Luiz Sousa:** Valeu,

**Gustavo Akira Uekita:** E essa tarefa que tá em blocket é questão de políticas. Eu tô esperando ainda o driver da Transunion ficar pronto de documentos copia manager para certa. Eh, não tive nenhuma novidade por enquanto sobre isso. E é isso. Da minha parte seriam só essas modificações. Luiz tá falando no mud.

**Luiz Morais:** Eh, estou nessa daí de validação em Prod e nessa deber lead for, mas ontem eu praticamente não atuei nessa benf de validação. Teve ontem nós tivemos 10 leades que passaram. Apesar disso, eu eu olhi bastante outros loges, bastante coisa para acompanhar. Eh, mas foi bem legal o resultado. Foram 10 leads, na verdade foi criado 12 ingestões criadas. Eh, desculpa, foram nove que foram completadas em torno de 20 tentativas. Então, média aí duas tentativas por cada uma, mas a maioria passou liso, seis, foi direto, sem erro, sem nada, apenas quatro, quatro leades tiveram erros. Eu verifiquei todos os erros. Agora, a vantagem que com as telas nossas a gente tem muitos detalhes. Então, desses quatro leites que tiveram erros, foram 11 erros, mas foram erros que não foram coisa ruim do CAF.

  
  

### **00:12:09**

  

**Luiz Morais:** Foi tipo assim, ele vai, abre a câmera, fecha a câmera e depois manda por upload. Então, eu entendo que ele tava só com curiosidade aí para ver como era. E isso, como a nossa arquitetura tá, ele considera que ele fez uma tentativa e considera como um erro. É, então no CAF acho que vale a gente refaturar isso daí para ele descontar uma tentativa, porque já que não foi uma tentativa completa, ele parou antes do final. E também não é um erro, né? Se ele faz e se ele fecha a câmera hoje, se ele fecha o SDK hoje, volta para aquela tela lá de tente novamente. Vale mais outro ponto de melhoria. Os outros erros também não era nada, tipo, um foi o Kong, quando tentou se comunicar, o Kong tava fora, teve também um time out da Carp, mas nada assim que mostra o defeito do SDK. No geral, o SDK em si mesmo não teve nenhum erro e foi bem rápido com as capturas lá com um minuto. Então tá muito promissor. A gente só tá com volume baixo hoje, por exemplo, só teve uma. Eh, mas o resultado tá muito bom. Só para finalizar essa parte aqui, eu criei uma tabela ontem naquele dashboard de gestão de documentos pra gente fazer um mapeamento geral entre capturas iniciadas criadas.

  
  

### **00:13:31**

  

**Luiz Morais:** O percentual entre criação e finalização e do CAF já tá melhor do que o Serasa. Óbvio, o volume tá diferente, você pode mudar com um volume maior, n, por exemplo, o Serasa tá 67% das criadas elas finalizam. 67.6 já cap já 75 das criadas finalizam. Isso também mostra um pouco comportamento de desistência, né? Mas o CAP sendo melhor do que o Cerasa já nesse ponto aí já pode ser um indício de que a experiência CA tá melhor porque ela tá mais curta, tá mais menos ações. Então tem resultados bons aí vou continuar acompanhando no resto do dia e a gente precisa decidir se a gente já deixa 100% CAF nesse. Eu tenho encerrado, né, pessoal? Se a gente deixa 100% CAF nesse nesse fluxo aí ou se a gente faz um teste AB. O o a valetria real que passa pra gente é bem pequena, tipo 10 L por dia, né? Talvez faça sentido deixar 100%. Em resumo é isso. Para finalizar já eh mandei um PR de transformando esse dashboard que eu falei em infraestrutura como código e criando esse painel aí. Pronto, encerrei.

  
  

### **00:14:45**

  

**Henrique Luiz Sousa:** reagir ao ponto que você comentou, eu acho que vale a pena a gente deixar em 100%, até porque o volume é baixo, né? Então, eh,

**Luiz Morais:** Ne.

**Henrique Luiz Sousa:** a gente consegue comparar,

**Luiz Morais:** Вот.

**Henrique Luiz Sousa:** por exemplo, sei lá, eh, essa próxima semana com a semana anterior ali a gente tem um uma amostra que é possível extrair resultado e já vamos deixar ligado também, tá? Vamos acompanhando aí. Se tiver algum problema, nós desligamos para analisar, mas se não tiver permanece ligado. Aí nós acompanhamos aqui hoje, vemos se tá tudo bem amanhã. Vamos deixar o final de semana ligado também.

**Thiago Lobo da Silva:** Всё.

**Henrique Luiz Sousa:** Aí, eh,

**Luiz Morais:** Да. adinha

**Henrique Luiz Sousa:** a gente tem algum alarme relacionado a isso?

**Luiz Morais:** também

**Henrique Luiz Sousa:** Algo que possa, sei lá, um erro na nesse fluxo a gente a pensar em desligar,

**Luiz Morais:** específico, não só os erros gerais, geral de erros outros erros,

**Henrique Luiz Sousa:** tá?

**Luiz Morais:** nada específico,

**Henrique Luiz Sousa:** Tá

**Luiz Morais:** mas eu também dou uma olhadinha final de semana,

**Henrique Luiz Sousa:** bom.

**Luiz Morais:** não precisa ficar direto.

  
  

### **00:15:51**

  

**Luiz Morais:** Olha aqui,

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** Eh

**Luiz Morais:** a gente tá com torno de

**Henrique Luiz Sousa:** É, eu também. Se a gente tiver um alarme específico assim de algum erro,

**Luiz Morais:** sempre,

**Henrique Luiz Sousa:** eu posso entrar também e olhar e desligar, né? Mas é é mais teu alarme.

**Luiz Morais:** eu vou verificar o custo de um alarme mais específico e aí qualquer coisa eu crio

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** também.

**Henrique Luiz Sousa:** Boa.

**Luiz Morais:** A gente tá com 130 L, mas uns 30 L por dia são descartados automaticamente. Aí de 100 até 80, dependendo da média é que passa, mas só passa pra gente ali uns 15%, tá? 15% de que chega no final, então meu volume tá relativamente

**Henrique Luiz Sousa:** É, a gente tem um aproveitamento acho que de 2% só do que chega e que acaba concluindo

**Luiz Morais:** baixo.

**Henrique Luiz Sousa:** tudo, né? Então,

**Gustavo Akira Uekita:** É, realmente é

**Henrique Luiz Sousa:** n é baixo,

**Luiz Morais:** Baixo

**Henrique Luiz Sousa:** é, é,

**Gustavo Akira Uekita:** baixo.

**Luiz Morais:** demais.

**Henrique Luiz Sousa:** se eu não me engano, a esteira antiga tá em 3% ou três e pouquinho, alguma coisa assim.

  
  

### **00:16:44**

  

**Henrique Luiz Sousa:** Então já é característica do produto,

**Gustavo Akira Uekita:** Hum.

**Henrique Luiz Sousa:** né? Mas a esteira nova ainda precisa, precisamos melhorar um pouquinho mais a experiência dela

**Luiz Morais:** É fácil botar 50.000 na sua no seu

**Gustavo Akira Uekita:** em busca dos 3%.

**Luiz Morais:** nome para você pagar 100.000 com juros e tudo,

**Henrique Luiz Sousa:** ainda.

**Luiz Morais:** né? Uma decisão tão rápido também,

**Gustavo Akira Uekita:** Também tem esse ponto.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** É, é tipo empréstimo de casa. Aquela hora e não é tão fácil.

**Henrique Luiz Sousa:** É

**Gustavo Akira Uekita:** Eh, beleza, pessoal. Eu também concordo que a parte de ligar 100% é o mais viá,

**Henrique Luiz Sousa:** isso.

**Gustavo Akira Uekita:** porque nesse fluxo a gente tem bem é bem pequeno. Eh, se a gente fosse ligar, por exemplo, benefícios, daria para colocar uma porcentagem, mas é realmente não tem muito ganho. Se a gente colocar uma porcentagem de 10, por exemplo, a gente ia pegar um no dia, não ia ser muito legal.

**Luiz Morais:** Até agora zero zero eh captura perdida por tentativa, tipo aqueles que tenta dar erro até o final.

  
  

### **00:17:47**

  

**Luiz Morais:** Nenhuma tentativa foi por erro, erro mesmo, só aquela que eu falei que ele fecha.

**Gustavo Akira Uekita:** Zero expções são bom.

**Luiz Morais:** Então tá ótimo.

**Gustavo Akira Uekita:** Tá. Beleza.

**Henrique Luiz Sousa:** E o eh só só uma dúvida, é Yeah. Wer cce lá em benefícios já conseguiu

**Luiz Morais:** Ah, cara,

**Henrique Luiz Sousa:** avançar?

**Luiz Morais:** era a meta era focar ontem, mas agora que eu me liberei dessa validação em produção, eu vou ver se hoje até o final do dia eu mato esse teste.

**Henrique Luiz Sousa:** Uhum. T

**Luiz Morais:** Aí já tá o PR pronto, já fiz os cobre, a comparação.

**Henrique Luiz Sousa:** bo

**Luiz Morais:** Tese, é só rodar os testes end to end. Se não tiver nenhum impecílio, já a gente já mata hoje aí.

**Henrique Luiz Sousa:** case aí que a gente vai garantir que tá tá bem ou não, hein? Porque benefícios 10% é é muito líd,

**Luiz Morais:** É, mas é bastante, né?

**Henrique Luiz Sousa:** cara.

**Luiz Morais:** Agora auto ref também é muito, cara. Eu tava vendo porque para você ter ideia essa flag tava junto.

**Henrique Luiz Sousa:** Hum.

**Luiz Morais:** Aí eu fui lá abrir caixi logo.

  
  

### **00:18:45**

  

**Luiz Morais:** Aí eu olhei, tava junto a plag, né? Então ele criou em auto para cá,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** mas quando ele vai fazer o start aí ele corrige. Então não teve ação para corrigir.

**Henrique Luiz Sousa:** Mas autorfi, ele tá usando o nosso

**Luiz Morais:** E rapidinho assim ref é legado também e auto ref rapidinho

**Henrique Luiz Sousa:** legado.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** eles 140 e poucas. Então autof tá com um volume bem alto cara.

**Gustavo Akira Uekita:** a

**Luiz Morais:** Se a gente fizer o o Iness também,

**Henrique Luiz Sousa:** Então,

**Luiz Morais:** eu acho que vai

**Gustavo Akira Uekita:** a refus nosso legado que a parte de

**Henrique Luiz Sousa:** tá,

**Luiz Morais:** ajudar.

**Gustavo Akira Uekita:** hubo.

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** É, eles também são uma migração

**Luiz Morais:** É, eu acho que vale depois do benéfice a gente fazer um inoc lá,

**Gustavo Akira Uekita:** importante.

**Luiz Morais:** testar direitinho. Aí vai ter um volume bom. O CAF, sendo realmente melhor do que o Serasa, a gente vai ter um impacto muito bom, entende?

**Gustavo Akira Uekita:** É pior, pior que eu lembro de uma época que o Seraz era melhor, cara.

  
  

### **00:19:39**

  

**Gustavo Akira Uekita:** Foi alguma atualização neles que eu lembro que a gente passou de 70 e poucos para 60. Eu falei, hum, isso vai até uma questão,

**Luiz Morais:** Serasa empresa grande que o Serasa tá vacilando

**Gustavo Akira Uekita:** né?

**Luiz Morais:** demais.

**Gustavo Akira Uekita:** Faz um tempo

**Henrique Luiz Sousa:** É, falando falando nisso,

**Gustavo Akira Uekita:** já.

**Henrique Luiz Sousa:** o Ronaldo me falou ontem que uma pessoa lá do time de customer success deles entrou em contato para comunicar, né, que eles estão endereçando os pontos que a gente eh eh reportou.

**Luiz Morais:** tá sentindo volume

**Henrique Luiz Sousa:** que eles estão eh exatamente,

**Luiz Morais:** menor.

**Henrique Luiz Sousa:** perceberam que o volume caiu, aí decidiram correr atrás, né, que eles estão agora corrigindo, tão fazendo várias melhorias na experiência,

**Luiz Morais:** É outra vantagem da contingência, né, cara? É outra vantagem da contingência essa daí.

**Henrique Luiz Sousa:** eh que eles estão fazendo melhorias e tudo mais. E aí eles pediram uma agenda técnica com a gente para amanhã. Eh, ainda tô pensando se vale a pena todo mundo ir ou não, porque, sei lá, se eles só vão roubar nosso tempo, sabe? Mas pelo menos um representante de de de trust e um de componentes.

  
  

### **00:20:58**

  

**Thiago Lobo da Silva:** M.

**Henrique Luiz Sousa:** Acho que vale sim. E aí depois a gente faz uma passagem na dele ali, dá uma uma

**Gustavo Akira Uekita:** Por mim pode ser eu, porque tecnicamente o Thiago ainda tá fazendo a parte CR,

**Henrique Luiz Sousa:** comentada.

**Gustavo Akira Uekita:** o Luiz ainda tá com a parte de da CAF, então é do iners benefícios. Então eu sou mais livre,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** entre aspas.

**Henrique Luiz Sousa:** Por mim tudo bem, não tem problema. Se todos estiverem de acordo, de boa.

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** Cor

**Luiz Morais:** Ко

**Thiago Lobo da Silva:** Boa. Claro.

**Gustavo Akira Uekita:** О,

**Thiago Lobo da Silva:** Boa. Ontem, ã, finalizei a tarefa de persistir o resultado do approve capture, né, no save metadata e também iniciei ali em paralelo também abri hoje o de transações atômicas ali, que basicamente acredito que de tarefa técnica mesmo é é as últimas. O que resta agora e alinhar depois, né, trazer um pouco mais de de dados ali no no data Dog, mas eh hoje o foco é alinhar ali com DS o campo e alinhar também com isso vai aparecer ali no customer journey widget, ã, e também a as políticas, né?

  
  

### **00:22:28**

  

**Thiago Lobo da Silva:** Então são mais processos agora fora do código para a gente tá tudo pronto antes de habilitar a qualquer flag, né? Então acho que que é isso, impedimentos no geral. Vou correr atrás desses caras aí hoje e pra gente tá mais sinalizado possível até o final do dia.

**Gustavo Akira Uekita:** Pô, eh, provavelmente vai sair alguma tarefa de do alinhamento com 10,

**Thiago Lobo da Silva:** Uhum.

**Gustavo Akira Uekita:** porque provavelmente ou vai sair um inercity de lá ou vai sair um acompanhamento das mudanças. Então, realmente tem que alinhar e a a coisa do C é vai ter que pedir um uma atualização de driver, então vai demorar um

**Henrique Luiz Sousa:** Eh, possivelmente iners,

**Thiago Lobo da Silva:** Не.

**Gustavo Akira Uekita:** pouco.

**Henrique Luiz Sousa:** tá? Indem, eh, a gente pode ver se eles conseguem, mas em geral eles estavam bastante apertados e aí eh sugeriram da gente puxar iners.

**Luiz Morais:** mandar o PR e aí pergunta depois.

**Gustavo Akira Uekita:** co que às vezes é muito mais fácil mandar p depois a gente pergunta.

**Luiz Morais:** mais rápido.

**Thiago Lobo da Silva:** B

**Luiz Morais:** E aí pode

**Gustavo Akira Uekita:** Tem tem coisas que é mais rápido e em relação

**Luiz Morais:** discutir antes,

  
  

### **00:23:52**

  

**Gustavo Akira Uekita:** Ah.

**Luiz Morais:** parece ficar com medo, mas quando ele vê que o PR é algo pequeno, mais menor do que parece, aí passa mais rápido.

**Thiago Lobo da Silva:** Amen.

**Luiz Morais:** Yeah.

**Gustavo Akira Uekita:** E também 10 é mais fácil, né? Unersing 10 é simples. A gente só adicionaria mais coisas em fluxos recentes, então não vejo tantos problemas.

**Thiago Lobo da Silva:** Boa.

**Gustavo Akira Uekita:** eu tava pensando em fazer ner lá esses esses últimos dias para corrigir uma parte que tá bem confusa lá dentro de dos dos consumidores dos nossos eventos cáficas, mas eh depois que aparecer outras coisas eu deixo de deixar isso mais paraa frente. Ã,

**Luiz Morais:** Eu eu nem pude dar

**Gustavo Akira Uekita:** é isso, pessoal. Algum ps dele?

**Luiz Morais:** atenção a à revisão ontem, Thagão. Eu tava bem na hora que tava subindo os usuários estavam bem ativos ali e não tava aparecendo nada no CAF.

**Thiago Lobo da Silva:** M.

**Luiz Morais:** E aí eu tive que ficar olhando os logs, mandei até uma uma melhoria, um enriquecimento nos logs, tava um pouco confuso, tinha que aproveitar a vazão porque tem horas que é porosa, passa 1 hora, duas horas sem cair no vídeo, aí não pude dar atenção entendeu

  
  

### **00:25:06**

  

**Gustavo Akira Uekita:** Valeu, Henrique.

**Thiago Lobo da Silva:** Não,

**Gustavo Akira Uekita:** Eh,

**Thiago Lobo da Silva:** tranquilo.

**Gustavo Akira Uekita:** é realmente ontem eu também não tive muito tempo para dar atenção os pers. Eu aprovei até um, mas a questão era que tinha bo tinha

**Thiago Lobo da Silva:** Não, também. Então eu tô hoje vou separar uns umas duas horinhas aí para ver os PRs

**Gustavo Akira Uekita:** Eh,

**Thiago Lobo da Silva:** também que para não acumular.

**Luiz Morais:** Agora que eu criei. Eu eu melhorei, enriqueci os logs, aí coloquei uma consulta pro Claudinho e coloquei um barra loop a cada pelo olhar. Olha aqui, ele já mandou o segundo lead aqui, é bem tranquilo, não preciso nem me preocupar. Vai seiar. Tem hora que é uma

**Gustavo Akira Uekita:** Essa é verdade. Tá, cara. É, é igual checar Pillet,

**Luiz Morais:** bção.

**Gustavo Akira Uekita:** a questão da action de PR. Nossa, a pipeline de PR eu não checo mais nada. Eu só falo assim, Cláudio, monitore. Se tiver algum problema, corrija e depois aí eu deixei ele em loop para ele verificar,

  
  

### **00:26:12**

  

**Luiz Morais:** Eu tenho três skills só para PR aqui.

**Gustavo Akira Uekita:** porque

**Luiz Morais:** Uma para validar o para analisar o PR,

**Gustavo Akira Uekita:** não sei.

**Luiz Morais:** a outra para criticar comentários de PR,

**Gustavo Akira Uekita:** Também tem também.

**Luiz Morais:** outra para aplicar comentário de PR. Aí ele já faz a lista lá todo PR. Eh,

**Thiago Lobo da Silva:** M.

**Luiz Morais:** desse daqui declinar por causa de overineer,

**Gustavo Akira Uekita:** Você

**Luiz Morais:** esse daqui aplicar porque tá t. Aí eu já rodo a outra que faz, óbvio, mas eu eu reviso, reviso muito, mas o trabalho pesado eu já jogo nessas skills aí.

**Gustavo Akira Uekita:** tá doida? Se eu ficar vendo todos os PRs que eu abri junto praticamente, eu vou ficar doido. Ja.

**Luiz Morais:** Agora a gente tem existe uma coisa nova. Yeah. A verdade é que a gente tá pegando geral, eu acho, costume de mandar mais, cada vez mais cóo no escuro, cada vez mais coisas.

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** Se a gente tiver cuidado a gente só copia na 100% a gente não olha mais o código. Tem coisa que eu falo:"Rapaz, eu tenho que abrir o arquivo e ver o arquivo 100%, que é uma prática que a gente tá perdendo. A gente só olha o DIF,

  
  

### **00:27:21**

  

**Luiz Morais:** né?

**Gustavo Akira Uekita:** É,

**Luiz Morais:** Admito, mas a gente olha, não olha 100% do arquivo todo, do contexto.

**Thiago Lobo da Silva:** Sì.

**Gustavo Akira Uekita:** olha,

**Luiz Morais:** A gente mais de 50% do do PR, a gente só olha o DIF. Muitos PR a gente só olha o DIF mesmo quando parece mais passar com R que a gente já conhece. Então a gente pode criar mais hábitos

**Gustavo Akira Uekita:** eh, eu só olho,

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** eu vou ser bem sincero, eu só olho os documento inteiro quando é document ou ou ou só

**Thiago Lobo da Silva:** Ah.

**Luiz Morais:** É crítico, né?

**Gustavo Akira Uekita:** ou quando é um document, porque eu não tenho tanto contexto, mais eu não lembro de tanta coisa. Ã, quando é um um repositório um pouco novo para mim, como era a questão de Customer Journey Widget no começo, Customer Journey Web, cara, mas truste, sendo bem sincero, truste, eu só eu olho o DIF, eu lembro do resto e falo:"Cabou".

**Luiz Morais:** É, quando a gente já l tem um contexto de memória, é mais tranquilo. Agora tem que ter cuidado com os mausaps e tentações, que às vezes muitas vezes assim assim, ó.

  
  

### **00:28:16**

  

**Luiz Morais:** Ah, é um método novo. Ah, então isso aqui vai funcionar porque é só aditivo. Não se preocupa muito. A gente é tentado muito a isso, né? Confiar demais na IA. Então,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** hábito que a gente tem que ter às vezes gastar às vezes 3 minutos ou mais dois anos

**Gustavo Akira Uekita:** Ah, aí pessoal, vocês têm Android ou iOS?

**Thiago Lobo da Silva:** Aí eu

**Luiz Morais:** falar no o device,

**Gustavo Akira Uekita:** Aham. De aplicativo. Ah,

**Luiz Morais:** o dois aqui.

**Gustavo Akira Uekita:** não, de celular.

**Luiz Morais:** Comprei o o iOS, eu tinha um Android, já vou deixar isso aqui só para teste. Na verdade, eu tinha a intenção de deixar ele para pagar a conta para não sair com aplicativo de banco na rua,

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** mas não ficou prático não.

**Gustavo Akira Uekita:** eh, eu eu testei isso também. Não, não é prático. Eh, mas assim, é por causa que o a a gente vai mexer com bastante coisa, questão de mobile daqui paraa frente, né? Aí eu já tava pensando em quem tem iOS,

  
  

### **00:29:12**

  

**Thiago Lobo da Silva:** Угуm.

**Gustavo Akira Uekita:** a gente já fazer a parte de preparação de teste, que lá dentro de mobile core tem que fazer alguns passos para cadastrar o seu iPhone como testável, né?

**Luiz Morais:** No. Hum. Ach que acabou a gente adiantar já.

**Gustavo Akira Uekita:** Eh, isso isso é uma boa.

**Luiz Morais:** É o que o chamado é pro chamado

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** aqui.

**Gustavo Akira Uekita:** eh, normalmente você pode conversar com o Char, o Paulo Leandro Sozas,

**Luiz Morais:** Charlie

**Gustavo Akira Uekita:** eles eles vão te dar o passo a passo. passo a passo aqui também, mas é mais fácil conversar com eles por causa tem que pedir uma questão de Ah,

**Luiz Morais:** o Charlie Oliveira.

**Gustavo Akira Uekita:** Eu é Charles Oliveira,

**Luiz Morais:** É. Yeah.

**Gustavo Akira Uekita:** grande Charles Oliveira. Pode falar que eu que eu mandei.

**Luiz Morais:** O outro é o que? Leandro. Leandro de

**Gustavo Akira Uekita:** Paulo Leandro Souza.

**Luiz Morais:** quem?

**Gustavo Akira Uekita:** Grande Paulo Leandro Souza. É que o Charlie é Stef, mas assim é responde rápido, um cara muito tranquilo. Conheci quando eu conheci ele quando ele era sor em mobile.

  
  

### **00:30:21**

  

**Gustavo Akira Uekita:** Aconteceu tanta coisa em mobile enquanto enquanto a gente tava aqui aqui fazendo as coisas de tr. Mas assim, é bom a gente já fazer essa questão de preparação dos seus iPhones para serem testados, para conseguir fazer os testes,

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** por causa que aí fica mais fácil para vocês testarem também as modificações que o outro faz. Por exemplo,

**Luiz Morais:** Eh

**Gustavo Akira Uekita:** a quando o Luiz, por exemplo, quando o Luiz for fazer a parte do Serado IDF dentro do app, fica mais fácil da gente testar, porque a gente falar assim:"Ah, não, vamos ter que confiar no vídeo". Eh,

**Luiz Morais:** É, é bom,

**Gustavo Akira Uekita:** é

**Luiz Morais:** cara. Aqui eu fiquei aqui startup é legal muitas coisas,

**Gustavo Akira Uekita:** bom.

**Luiz Morais:** mas no começo eu ficava assim me sentindo seguro. Lá no governo, cara, era muito teste, era três camadas de teste, era o defas o teste local, tinha um que era só para teste, você podia testar 1 vezes, testava de novo. E aí tinha na hora de era sempre sprint, então na hora de subir a revisão tinha o po ia lá e fazia a review que era meio que um teste.

  
  

### **00:31:21**

  

**Luiz Morais:** E aí tinha hora que você ainda colocava no ambiente de homologação e e o stakeholder testava de novo.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** que eu tinha vez que era quatro

**Gustavo Akira Uekita:** Cara,

**Luiz Morais:** testes.

**Gustavo Akira Uekita:** pior que é uma coisa que eu verifico que é tipo assim, aqui a gente eh a gente é tester e a gente é developer.

**Luiz Morais:** Muitas vezes é só o Dev que testa,

**Gustavo Akira Uekita:** Então,

**Luiz Morais:** ele faz, ele testa. Isso é

**Gustavo Akira Uekita:** exato. Isso é perigoso.

**Luiz Morais:** perigoso.

**Gustavo Akira Uekita:** Porque assim, eu vou ser bem sincero, eu sou envzado. O código que eu escrevo,

**Luiz Morais:** Todo

**Gustavo Akira Uekita:** às vezes eu só testo o que eu o que eu esperava,

**Luiz Morais:** mundo

**Gustavo Akira Uekita:** não o que pode acontecer de todas as possibilidades que podem acontecer de verdade. Isso é um problema. Mas assim,

**Luiz Morais:** é tá

**Gustavo Akira Uekita:** é normal, a gente é meio envado mesmo pelo

**Luiz Morais:** funcionando.

**Gustavo Akira Uekita:** teste.

**Luiz Morais:** É mais caro do que fazer quatro vezes.

**Gustavo Akira Uekita:** Isso é verdade.

  
  

### **00:32:10**

  

**Luiz Morais:** é mais barato. Beleza. É,

**Gustavo Akira Uekita:** Mas assim,

**Luiz Morais:** é o que funciona,

**Gustavo Akira Uekita:** é o que funciona.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** E também, tipo, a gente tem a questão de a gente pode andar para PlayStation, as estão testando toda hora tecnicamente.

**Luiz Morais:** É bem mais rápido também esse

**Gustavo Akira Uekita:** Sim. Ah,

**Luiz Morais:** fluxo.

**Gustavo Akira Uekita:** uma coisa que a gente vai perder se a gente migrar tudo e não tiver as partes do via de documentos copia e biometria eh testes rápidos.

**Luiz Morais:** Não, mas agora com laps depende. É bem rápido. Você vai lá no lapendito, coloca eh 10 segundos. para fazer um reteste. Teste de documentoscopia. Eh, não tem atraso mais não. Antes era 5 minutos para poder chegar na tela e testar. Hoje você pode ir lá e criar. Coloca. Tá complit p completed

**Gustavo Akira Uekita:** Ah, não é que é tipo assim, ele adiciona, é que adiciona uma parte,

**Luiz Morais:** pend

**Gustavo Akira Uekita:** né? Eh, eh, eu, eh, eh, a criação da a questão do lápis tapeditor, a questão do eh

  
  

### **00:33:15**

  

**Luiz Morais:** uma vez. Agora você pode fazer 1000 testes com um único lead de documentoscopia, por exemplo. 1000 testes de documentoscopia n teste de documentoscopia com único lead. você vai lá e devolve ele paraa pendo e o orquestrador cria um novo doyad sozinho. Você só precisa entrar e ficar entrando no hub. Entra no hubo a o a step documentoscopia, entra no hub. Coisa de 2 segundos cada

**Gustavo Akira Uekita:** É, é que vai criando sujeira para láp em si,

**Luiz Morais:** um.

**Gustavo Akira Uekita:** né? que a gente vai mexendo em outro.

**Luiz Morais:** É, a lápis vai ficando bem grande. A lápis vai ficando com histórico grande,

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** eh, então, tipo, eu gostaria de manter testes isolados sem efeitos colaterais em be externas. É, é tanta coisa que o pessoal fala pra gente, mas assim, eu entendo se a gente não conseguir, eh, perfeitamente entendi, mas eh era sempre DT testes isolados de componentes pra gente não a gente não tá sujando outros bancos.

**Luiz Morais:** Só para tá falando da ver se tá falando a mesma coisa.

  
  

### **00:34:20**

  

**Luiz Morais:** Isolado que você fala em qual aspecto?

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** Ah, em banco mesmo,

**Gustavo Akira Uekita:** sem conexão com as

**Luiz Morais:** a mesma massa, as be, tipo preview,

**Gustavo Akira Uekita:** beust.

**Luiz Morais:** stag.

**Gustavo Akira Uekita:** É porque sem que ter que ter um external ID específico, por exemplo, a gente testar só o dói

**Luiz Morais:** Ah, entendi. Para ela bater direto no MFE, é, seria legal. A gente pode fazer isso.

**Gustavo Akira Uekita:** por causa que a gente evita porque

**Luiz Morais:** A gente pode fazer isso, cara. Pelo menos em stage faz muito sentido.

**Gustavo Akira Uekita:** a gente evita sujar.

**Luiz Morais:** Preciso em produção é desnecessária.

**Gustavo Akira Uekita:** Não,

**Luiz Morais:** Produção não.

**Gustavo Akira Uekita:** produção é desnecessária,

**Luiz Morais:** Produção vai ser necessária só paraa biometria via link,

**Gustavo Akira Uekita:** mas staging é legal pra gente poder fazer testes isolados sem impacto em

**Luiz Morais:** né?

**Gustavo Akira Uekita:** outros bancos, outros

**Luiz Morais:** Tecnicamente isso é fácil. a gente teria que criar dois shells,

**Gustavo Akira Uekita:** sistemas.

**Luiz Morais:** um shell para cada mfe e a gente decidiria se o produção seria exposto ou não.

  
  

### **00:35:17**

  

**Luiz Morais:** Já resolve tanto a biometria violin quanto esse teste aí da violin.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Na prática a gente tá adiando,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** adiando, adiando, mas na prática ela vai ser talvez um PR com DIF em dois, três arquivos, algo pequeno.

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** Mas arquitetura nova mesmo que a gente ainda não teve tempo para parar e disse:

**Gustavo Akira Uekita:** é,

**Luiz Morais:** "Não, isso aqui é só isso aqui."

**Gustavo Akira Uekita:** eh, é, é que a gente não teve tempo de parar mesmo.

**Luiz Morais:** M.

**Gustavo Akira Uekita:** Eh, quando a gente parar um tempinho para fazer só isso, para fazer isso, etc., a gente encaixar tudo certinho no nosso ro, fica mais fácil. Mas é isso, pessoal. Vai ter algum ponto? Boa. A gente tá terminando a questão de S. A gente tá terminando, a gente tá já começando a questão do da separação de políticas, né? Eh, a separação de políticas de documentos com biometria.

**Luiz Morais:** Quem vai pegar essa?

**Gustavo Akira Uekita:** Vai ter alguns pontos?

**Luiz Morais:** separação de políticas agora. Eu ia pegar, mas vou pegar o questionador que o pessoal tá na pressão para entregar

  
  

### **00:36:23**

  

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** logo.

**Gustavo Akira Uekita:** se vocês quiser eu posso pegar separação e Thiago ficar com backofice depois quando ele terminar a parte de CR.

**Luiz Morais:** Thiago, você

**Thiago Lobo da Silva:** Pode ser.

**Gustavo Akira Uekita:** Pode ser. Beleza.

**Luiz Morais:** acha

**Gustavo Akira Uekita:** Então eu fico com a parte de separação de política.

**Thiago Lobo da Silva:** Uhum.

**Gustavo Akira Uekita:** O bom é que eu já tô conversando com o time de 10 mesmo.

**Thiago Lobo da Silva:** Boa.

**Luiz Morais:** aí eu acho que vale até adiantar logo,

**Gustavo Akira Uekita:** Quer dizer,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Uhum. Eu acho também a questão de 10 é que nós eh tinha duas políticas com o mesmo nome, eu ma no dia. E isso daí não pode ter duas políticas com o mesmo nome. E antigamente e os caras colocaram o mesmo nome da política real, da política entre aspas interna nossa que a gente tinha para biometria e documentoscopia quando vinha um evento para dessa. Isso deu um

**Luiz Morais:** Já quase entrando em outro assunto,

**Gustavo Akira Uekita:** bo.

**Luiz Morais:** mas ainda falando de planejamento de demandas, que eu tô pensando aqui, ó, a gente fazer primeiro iners para benéf utilizar certa, porque a gente vai ter uma rolometria melhor para entender e refinar melhor a a o CAP,

  
  

### **00:37:31**

  

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** perda do CAP, de mensagem de erros, essa questão de melhorias que a gente consegue ainda melhorar a conversão e aí só aí fazer logo o

**Gustavo Akira Uekita:** Mhm.

**Luiz Morais:** arquestrador. Porque aí a gente além da melhoria carp, a gente ainda tem um fullback para a gente tentar beirar ali o 100% de disponibilidade. Então 90 e poucos de de de como é que se diz de eficiência, né? De erro lead que passam lá. E aí só depois jogar em auto que é um tripute grande também. Bom, que a gente compare o a conversão antes de auto e depois, né? Eu acho que vai dar um impacto legal, porque a gente bota R, um SDK tem um fluxo menor, é mais rápido, que a gente tem maior controle e ainda mais essa orquestração com certeza

**Gustavo Akira Uekita:** Угуm.

**Luiz Morais:** vai preencher muita perda que a gente tá tendo em auto e a gente tem um impacto antes e depois maior. Vou salvar também os de benéfes porque para não perder logo essas coisas, pra gente comparar depois que tiver uma orquestração, contingência juntos. E pra gente ter um impacto bom aí nesse nesse KP CS. Opa.

  
  

### **00:38:54**

  

**Luiz Morais:** Esse acho que é da política.

**Gustavo Akira Uekita:** a questão de política de quem?

**Luiz Morais:** A política. Vou deitando.

**Gustavo Akira Uekita:** é

**Luiz Morais:** E que que métrica seria?

**Gustavo Akira Uekita:** importante.

**Luiz Morais:** Seria bom se a gente tivesse, achasse algo para compararse depois, né? O do backofice tem, porque a gente pode, por exemplo, o backofice ele vai recuperar grezone, né? Então a gente tem, ó, por exemplo, antes a gente perdia tantos grezone, não era recuperável,

**Gustavo Akira Uekita:** Ne.

**Luiz Morais:** hoje a gente tem esse X volume que hoje manda pro offofice e recupera. Então é um indicador legal também. Acho que é válido. Thagão ver antes. Acho que as métricas não saem não, né? métricas é quanto tempo? Eu não lembro. OK. Tem métricas que é bem um ano, né? Você coloca aqui dois

**Gustavo Akira Uekita:** Eu acho que as nossas métricas são 2 meses, se eu não me

**Luiz Morais:** meses.

**Gustavo Akira Uekita:** engano.

**Luiz Morais:** Tem coisa que a gente consulta passa bastante tempo, mas

  
  

### **00:39:38**

  

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** E é métrica, eu acho que métricas custom são 2 meses,

**Luiz Morais:** outras

**Gustavo Akira Uekita:** métricas padrão são um ano e e métricas com configuração custom é a própria métrica que que varia.

**Luiz Morais:** eu acho que vale antes da gente pegar a cara demanda, a gente se ligar qual é a meta, qual o impacto que a gente vai ter, já que tô falando nisso do Thiago, por exemplo, a gente chega lá olhar as métricas, ver quanto desses leads estão caindo em grezone, a gente perde por essa por esse caminho aí. E aí depois de jogar no backoffice, o backoffice é para recuperar esses leads e a gente passar, olha, teve um a gente tinha tanto de perda e agora com backoffice aí a gente reduziu tantos por c dessa perda,

**Gustavo Akira Uekita:** Sim. É, é, é ao mesmo tempo que é legal,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** por exemplo, da Unicep. O único app, eu já calculei a questão de perdas, a gente tem 37.5% de invadides em em biometria app com a

**Luiz Morais:** outro impacto importante.

**Gustavo Akira Uekita:** LAUM. E aí com a UNIC a gente verifica quanto por cento a gente vai ter.

  
  

### **00:40:47**

  

**Gustavo Akira Uekita:** Aí a gente pode verificar. Aí vai verificar. A gente ganhou 2 pon de 37.5% de erros,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** a gente passou para 2,5. Aí a gente passou em vez de ter 50 leites que passaram, passou vai 75. É uma grande, é um grande

**Luiz Morais:** eu acho Acho que vale toda entrega agora a gente fazer essa gastar esse tempo a mais,

**Gustavo Akira Uekita:** avanço.

**Luiz Morais:** fazendo essa medição antes e depois,

**Gustavo Akira Uekita:** Até cab,

**Luiz Morais:** tanto para ficar mais claro o impacto,

**Gustavo Akira Uekita:** né?

**Luiz Morais:** ficar mais claro o impacto, justificar mais o custo que tá gastando, também para fazer dar mais visibilidade à nossas entregas,

**Gustavo Akira Uekita:** Ah, cara,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** é uma coisa que eu tava discutindo com até com o Henrique, falei assim, é bom a gente colocar mais KPIs em relação às nossas entregas.

**Luiz Morais:** É.

**Gustavo Akira Uekita:** Fica muito difícil a gente justificar alguma entrega se ela não tiver nenhum tipo de impacto visível para negócio.

**Luiz Morais:** E exatamente impacto no negócio. Por exemplo, a última lançamento que eu coloquei da Carp, eu fiz questão de o título ser, tipo, ao invés de telas carf certa.

  
  

### **00:41:58**

  

**Luiz Morais:** muito. faz diferença N para Maçã, para Nalu, para não sei quem. Agora eu coloquei no título lá eh contingência, eu esqueci lá, contingência para, ou seja,

**Gustavo Akira Uekita:** Só salvado para na lupa.

**Luiz Morais:** coisa que vai eh contingência, esse tem que ser mais alto nível, né? Por exemplo, contingência, que eles vão entender que é quando um erro, um erra, o outro vai lá e resolve o erro do outro. É menor dependência de providers. Eh, todo esse aí que pega na veia que todo mundo mais alto nível, não mais uma linguagem mais conceitual que gera mais impacto.

**Gustavo Akira Uekita:** que a que vamos ser sincero, se eu se a gente escrevesse lá, por exemplo, segundo segundo dos

**Luiz Morais:** Temos a CAF Telas CAF nova. Aí que que que diferença pariu,

**Gustavo Akira Uekita:** eh e a única pessoa que ia saber o impacto lá de cima é a

**Luiz Morais:** n?

**Gustavo Akira Uekita:** Nalu por causa que ela já usou, mas ela já tinha visto fluxo já algumas vezes e ela sabia exatamente como funcionava. Mas assim, pessoal que não conhece ficar

**Luiz Morais:** É, tem que saber fazer o marketing,

**Gustavo Akira Uekita:** difícil.

  
  

### **00:43:01**

  

**Luiz Morais:** né? Falasse lá, pessoal, criamos novas telas porque antes o será telas daily aí pensar po que não usa a tela pronta em vez de fazer a tela feita em casa, né?

**Gustavo Akira Uekita:** Ah, por exemplo,

**Luiz Morais:** Não ia entender

**Gustavo Akira Uekita:** da Único, a gente pode escrever literalmente segundo provedor de biometria

**Luiz Morais:** nada.

**Gustavo Akira Uekita:** como contingência para para problema,

**Luiz Morais:** Contingência menor dependência do

**Gustavo Akira Uekita:** aí você coloca lá pontos de melhoria, menor dependência do fornecedor,

**Luiz Morais:** fornecedor.

**Gustavo Akira Uekita:** mais liberdade para nossas as nossas experiências, Menos problemas com leads, menos impactos,

**Luiz Morais:** Possibilidade de fall.

**Gustavo Akira Uekita:** menos impacto,

**Luiz Morais:** para não perder o lead e é mesmo que contingência é boa.

**Gustavo Akira Uekita:** mais recuperações.

**Luiz Morais:** Eh, impacto na na conversão, ah, né? É,

**Gustavo Akira Uekita:** de muitas outras coisas. Por exemplo, a gente pode a gente pode falar ainda por na parte de separação de políticas,

**Luiz Morais:** Eh

**Gustavo Akira Uekita:** a gente pode falar refluxos mais rápidos, análises, análise de formalização, menos análise de formalização, por causa que, por exemplo, hoje tudo ficar em formalização.

  
  

### **00:44:19**

  

**Gustavo Akira Uekita:** Quando vai pra política de contrato, por exemplo, ela vai ter que ir lá analisar, etc. ometria. Se for um grayzone que a gente conhece, a gente pode fazer o refluxo direto em Trust,

**Luiz Morais:** Cara, esses refluxos automáticos direto na gente aqui, algo que depois que a gente tiver mais um tempinho faz sentido. Muita

**Gustavo Akira Uekita:** por causa que aí a gente disponibiliza um rápido refluxo,

**Luiz Morais:** coisa

**Gustavo Akira Uekita:** menos atrito com o cliente. O cliente não vai ter passado por todas as etapas para ter um refluxo, por exemplo, que é bem ruim.

**Luiz Morais:** muito. Faz muito sentido refluxo aqui, não só aqui, né?

**Gustavo Akira Uekita:** Em cada microfront changer,

**Luiz Morais:** Cada

**Gustavo Akira Uekita:** cada microfrontanger devia saber fazer o seu próprio Refluxo. Para mim, o refluxo em si devia ser do microcente, na verdade que eu vou pensar, se a gente for pensar em funcionamento,

**Luiz Morais:** estressa menos oente,

**Gustavo Akira Uekita:** né? Exato. Estressa menos o cliente,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** porque o cliente já tá fazendo aquela etapa no aura.

  
  

### **00:45:12**

  

**Gustavo Akira Uekita:** Imagina, você tá faz tá numa esteira, você tá na etapa de documento, certo? Aqui na terceira etapa, você passa até vistoria. Aí na etapa de mistoria você, os caras vai te falar:"Opa, cara, tivemos um problema com seu documento, você podia enviar um novo

**Luiz Morais:** Eh, agora tô muito esperançoso naquela questão da da isenção de documentoscopia.

**Gustavo Akira Uekita:** também.

**Luiz Morais:** Documentoscopia é uma coisa similar. Eh,

**Gustavo Akira Uekita:** Gostaria de demais.

**Luiz Morais:** quando vem, nem todo mundo segue depois da documentoscopia. O pessoal se sente receí o pessoal provavelmente vai lá pesquisar muito

**Gustavo Akira Uekita:** Eu

**Luiz Morais:** mais no reclame aqui, ver quem acredita. É, eu consigo mandar meus documento para ela e tal. E aí é um delay enorme no na esteira e isentando isso

**Gustavo Akira Uekita:** gostaria de ter o Eu gostaria de ter o device já.

**Luiz Morais:** daí.

**Gustavo Akira Uekita:** Na verdade,

**Luiz Morais:** É outra coisa

**Gustavo Akira Uekita:** o device já, o device já impediria a gente de fazer biometria,

**Luiz Morais:** vai

**Gustavo Akira Uekita:** por exemplo, já taria a gente de um problema que biometria também é um outro fator de abandono.

  
  

### **00:46:23**

  

**Luiz Morais:** ser só para quem já teve relacionamento com a com a gente, né?

**Gustavo Akira Uekita:** É, mas pensem em refluxos como top,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** topup de auto equity,

**Luiz Morais:** nesse nessas esteiras aí o impacto vai ser alto.

**Gustavo Akira Uekita:** top up de auto equity, top up de os outros topups, o topup aditivo, topup de era aditivo, topup de reestruturação, tem alguns tipos de top, mas assim, Nesses casos é o impacto até muito alto. Tanto que no topup de benefícios eles já utilizam isso. Só que eles não usam device sem ser, eles usam uma eles pesquisam em document se tiver um documento com automatic e com autenticado já com 6 meses. Dentro de um prazo de 6 meses, eles consideram isento. também é uma estratégia

**Luiz Morais:** Cara, a gente pode isso ser de de documentoscopia,

**Gustavo Akira Uekita:** válida.

**Luiz Morais:** né, mano? Um serviço de documentoscopia. Quando o pessoal for criar, a gente poderia dar uma resposta. Olha, você tá criando uma documentoscopia, mas essa pessoa já tem uma documentoscopia aqui. Você não quer aproveitar,

  
  

### **00:47:39**

  

**Gustavo Akira Uekita:** Sim. Além de outros fluxos que a gente pode fazer melhoria,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** por exemplo, biometria. Biometria, hoje em dia, a gente não tem a inteligência de por saber que um cliente passou na cerasa antes e a gente fazer o um para um na serasa em vez de, por exemplo,

**Luiz Morais:** Não.

**Gustavo Akira Uekita:** chamar único, porque a única é melhor,

**Luiz Morais:** M.

**Gustavo Akira Uekita:** entre aspas. M. Mas a cerazia ir para um para um, a biometria um para um que é mais barato e também a biometria um para um tem menos chance de erro por causa que é uma face já conhecida dentro da quereritas. Então são melhorias bem interessantes que a gente pode ir pensando no caminho pra gente diminuir custos, diminuir flexão, aumentar conversão. Eh, entre outras coisas também que para mim isenção é a melhor parte, isenção é o principal. Segundo é melhoria de fluxo, que seria a parte de ah, vamos utilizar biometria cerasa porque ele já passou no cerasa e é um para um.

**Luiz Morais:** Você

**Gustavo Akira Uekita:** Vão para usar único porque a única um para um diminui o risco de erros, aumenta com aumenta a conversão e diminui CAC por causa que a consulta é mais barata.

  
  

### **00:48:54**

  

**Luiz Morais:** sabe se tem como consultar eh o CPF lá, se ele já tem cadastro da Único, não será? Não lembro de cabecer.

**Gustavo Akira Uekita:** Ah, a gente tem isso salvo dentro de Trust. Então, tecnicamente, se ele passou para pelo um para N dentro de Trust,

**Luiz Morais:** Não,

**Gustavo Akira Uekita:** que é

**Luiz Morais:** eu falo mesmo que ele nunca tenha passado,

**Gustavo Akira Uekita:** obrigado.

**Luiz Morais:** só que porque hoje essa biometria do quentoscopia tem muitos reps já foi eh eh todos os outros praticamente precisa,

**Gustavo Akira Uekita:** Ah, não é, é, é, é,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** é, é que para um, para um,

**Luiz Morais:** Então a acreditas não serasa por exemplo,

**Gustavo Akira Uekita:** você precisa ter passado pela Creditas antes. É.

**Luiz Morais:** se alguém já fez cercado, mercado que não tem, né? Vamos supor, não usa provavelmente, mas lá para dar um outro outra coisa, não acreditas. Aí quando ele vem para fazer biometria na gente, a gente consulta. O Será, você já tem o cadastro desse pessoal aí?

**Gustavo Akira Uekita:** Ah, esse é um

**Luiz Morais:** Se tiver a gente verifica no Será ou na único.

  
  

### **00:49:45**

  

**Gustavo Akira Uekita:** para

**Luiz Morais:** Quem tiver o cadastro, a gente dá

**Gustavo Akira Uekita:** eh,

**Luiz Morais:** prioridade.

**Gustavo Akira Uekita:** não tem como saber por causa que isso daí já é uma consulta um para n. Isso já é o é o que Isso já seria uma biometria um para n.

**Luiz Morais:** Tem um custo também, né? Aí já tem um custo,

**Gustavo Akira Uekita:** É.

**Luiz Morais:** não faz sentido. Então só dentro mesmo no nosso próprio banco.

**Gustavo Akira Uekita:** né? Já tem o custo de consulta.

**Luiz Morais:** É, realmente faz faz

**Gustavo Akira Uekita:** Eh, mas assim,

**Luiz Morais:** sentido.

**Gustavo Akira Uekita:** a gente pode conferir isso para documentos. Por exemplo, o cliente fez a biometria, confirmou que ele é mesmo, a gente reaproveita um documento que a, por exemplo, a único tem ou que a Serasa tem daquele

**Luiz Morais:** E a pessoa já fez,

**Gustavo Akira Uekita:** cliente.

**Luiz Morais:** sei lá, um seguro aqui na Creditas. Aí agora eu vou fazer um financiamento, refinanciamento, financiamento com garantia.

**Gustavo Akira Uekita:** É.

**Luiz Morais:** Dá para reaproveitar

**Gustavo Akira Uekita:** Uhum. É,

  
  

### **00:50:34**

  

**Luiz Morais:** tudo?

**Gustavo Akira Uekita:** depende do fluxo, depende das regras de regulamentação, depende de n fatores. Mas assim, regra geral pode usar regra específica de fluxo tem que ver.

**Luiz Morais:** O certo seria a gente deixar na hora da criação a gente ou então a gente tem um What?

**Gustavo Akira Uekita:** colocar reaproveitamento

**Luiz Morais:** point de consulta ou então na própria criação. A gente, não sei porque aí tem isso aí depende da regra também, né? Se a gente colocar um point separado, a gente vai ter que garantir que todos conheçam essa informação. Não, pode ser um recurso desconhecido. Se a gente colocar no próprio criação,

**Gustavo Akira Uekita:** Eh, a gente

**Luiz Morais:** a gente tem que ter a regra. Como como a gente colocaria,

**Gustavo Akira Uekita:** pode

**Luiz Morais:** né? Tem que ter a regra. Não pode ser automático, porque senão a gente vai ter que conhecer regra do negócio dos outros.

**Gustavo Akira Uekita:** eh acho a gente podia fazer um end point novo, a gente podia falar cidade de documentoscopia, falar assim, reaproveita,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** um point de reaproveitamento de documento, ele mandava as especificações, né? Por exemplo, tem que ser um documento de 90 dias, 180 dias, 360 dias.

  
  

### **00:51:44**

  

**Gustavo Akira Uekita:** Aí cada fluxo ia colocar as implementações, quais tipos de documentos são aceitos. Eh,

**Luiz Morais:** acho que a gente precisa de um de uma documentação mais alto nível para essas integrações. A documentação é meio meio nível da gente aqui,

**Gustavo Akira Uekita:** isso

**Luiz Morais:** serve pra gente, serve pros outros, mas teria que algo assim, olha aqui que trust tem para

**Gustavo Akira Uekita:** sim, mas eu gostaria de colocar um end point novo de reaproveitamento de documentos para

**Luiz Morais:** você

**Gustavo Akira Uekita:** ele fazer a a requisição antes mesmo de ele criar uma inestão.

**Luiz Morais:** e é um fluxo mais confiável, mais prático. A gente só tem que tornar conhecido, né?

**Gustavo Akira Uekita:** É assim, eu acho que é,

**Luiz Morais:** Só exige mais esforço para

**Gustavo Akira Uekita:** na verdade é um,

**Luiz Morais:** comunicar.

**Gustavo Akira Uekita:** mas é um, mas primeiro é um bom fluxo, né? é um fluxo óbvio de ser feito,

**Luiz Morais:** É.

**Gustavo Akira Uekita:** é um fluxo que ajudaria Deus, além de a gente ter que discutir primeiro com produtor, obviamente, mas que a gente precia, a gente teria todas as considerações de, ah, sem ter que chumbar uma regra de negócio de algum tipo de fluxo dentro da nossa

  
  

### **00:52:54**

  

**Luiz Morais:** É, acho que vai ser esse daí. Tem que ter esse daí,

**Gustavo Akira Uekita:** arquitetura.

**Luiz Morais:** porque qualquer outro acho tem vazamento de domínio, né? A gente teria que conhecer se pode, se não pode. Isso aí já é regra de

**Gustavo Akira Uekita:** É, a gente teria vazamento de domínio de outras buus para cá para dentro de Trust, a gente teria um leak gigante,

**Luiz Morais:** negócio.

**Gustavo Akira Uekita:** porque do nada a gente vai tá com regra de autofim, autoe equity, home e daqui a pouquinho vai ter insurance também, a gente vai ter regra de seguro e a gente no final a gente virou um super mega zord de domínio que não vai fazer sentido nenhum tudo junto.

**Luiz Morais:** Gambiarra terrível. Eu fui fazer entrevista com uma pessoa para entrar e ela falou lá que tem uma pastinha dentro do código para cada cliente.

**Gustavo Akira Uekita:** Aí não dá.

**Luiz Morais:** Falei:"Meu filho, me ajude a lhe passar na entrevista".

**Gustavo Akira Uekita:** Ej

**Luiz Morais:** falar tem aquela coisa, não fale mal da empresa anterior. falar mal achando que tá falando que que tá se defendendo a defensiva, acaba dizendo:"Poxa, olha como eu trabalhar com uma prática".

  
  

### **00:54:07**

  

**Luiz Morais:** Mas enfim,

**Gustavo Akira Uekita:** É exato.

**Luiz Morais:** o ponto nem é esse ponto é que foi engraçado que você falou

**Gustavo Akira Uekita:** É verdade.

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** Mas assim, é bom sempre a gente ir pensando nessas melhorias, é bom a gente sempre dar uma visibilidade também para essas melhorias pro Guilherme e isso já entrar no back. Eu falo um dia porque assim, a gente tem coisa para caramba para fazer, cara. É, a gente tem, a gente tem iniciativa até o ano que vem, se a gente quiser. Graças a Deus tem trabalho. Mas assim,

**Luiz Morais:** Deus, quando terminar é tanta coisa para cuidar aqui.

**Gustavo Akira Uekita:** nossa senhora, mas mas assim, é bom a gente ir anotando, é bom a gente ir criando cards também, tá? Por exemplo, eu vou criar esse card da questão de aproveitamento e é bom a gente ir analisando ponto por ponto pra gente também trazer melhorias. Eh, querendo ou não, Trust é uma é uma squad bem nova, né? A gente tem dois anos de existência. A gente vai fazer dois anos em Ai, não,

**Luiz Morais:** Eu tô quase fazendo um ano

  
  

### **00:55:14**

  

**Gustavo Akira Uekita:** a gente já fez dois anos. E parabéns trouxe de 2 anos.

**Luiz Morais:** aqui. Ele acredita cara passa muito

**Gustavo Akira Uekita:** E e são dois anos da Squad de Trust agora que a Squad de Trust foi

**Luiz Morais:** rápido.

**Gustavo Akira Uekita:** criada em agosto ou setembro, se eu não me engano. Eu entrei em outubro, então falta um pouquinho ainda para querer completar dois anos.

**Luiz Morais:** Tá em outubro também entrou em outubro de que ano?

**Gustavo Akira Uekita:** em 24.

**Luiz Morais:** Eu em outubro de 25.

**Gustavo Akira Uekita:** O trash foi criada em outubro,

**Luiz Morais:** Interessante.

**Gustavo Akira Uekita:** não, em agosto de 24, recriada, na verdade.

**Luiz Morais:** Quase não se afundou, hein?

**Gustavo Akira Uekita:** É, praticamente sim, essa nova dessa nova leva de Trust,

**Luiz Morais:** Quase

**Gustavo Akira Uekita:** eu sou praticamente membro fundador. Eh,

**Luiz Morais:** é o mais velho, né?

**Gustavo Akira Uekita:** sim,

**Luiz Morais:** Todo mundo que hoje é você chegou primeiro que Henrique

**Gustavo Akira Uekita:** que sobre que tá aqui, sim. Não, sim. Bem antes Henrique chegou era

**Luiz Morais:** foi eu

  
  

### **00:56:12**

  

**Gustavo Akira Uekita:** 25.

**Luiz Morais:** lembro que eu tava na entrevista aí o Henrique falando eu cheguei há pouco tempo, o Maon chegou não sei o quê, tempo não sei o quê. Todo mundo novo falei:"Meu Deus, ninguém fica acredita se eu tô saindo aqui onde eu tô vindo, será que vai dar certo?

**Gustavo Akira Uekita:** Ah, cara, sendo bem sincero, eu que vi tudo, eu sei porque aconteceu, mas realmente se a pessoa que entrou agora entrasse tipo assim,

**Luiz Morais:** Todo mundo novo, Rudolfo novo Chado,

**Gustavo Akira Uekita:** nossa,

**Luiz Morais:** novo, todo mundo novo. Meu Deus, todo mundo novo aqui.

**Gustavo Akira Uekita:** e ó,

**Luiz Morais:** Tá acontecendo o apocalipse que teve aqui.

**Gustavo Akira Uekita:** cara, É, é que você não sabe que a gente roubou o Gabriel de outra squad, mas a gente roubou do Gabriel de outra Squad já a gente tinha pegado, a gente pegou o Gabriel da Squad de Sig,

**Luiz Morais:** É todo mundo novo. Thagão vi de outro

**Gustavo Akira Uekita:** né? Sim,

**Luiz Morais:** também.

**Gustavo Akira Uekita:** cara. Assim, sendo bem sincero, todo mundo aqui é novo, tecnicamente. Ninguém tem mais de 2 anos de casa.

  
  

### **00:57:16**

  

**Gustavo Akira Uekita:** Ninguém. Na verdade, eu e o Thiago entrou junto, só que ele entrou em alto e eu entrei triste.

**Thiago Lobo da Silva:** Verdade.

**Gustavo Akira Uekita:** Thiago entrou no mesmo mês que eu, dia 24. Então, basicamente a gente entrou junto, só entrou em outras

**Luiz Morais:** Já pegaram dois PLR aí.

**Gustavo Akira Uekita:** coisas.

**Luiz Morais:** Eu ainda tô na esperança do primeiro.

**Gustavo Akira Uekita:** Cara, eu não peguei Pedr não.

**Luiz Morais:** Não,

**Gustavo Akira Uekita:** Você pegou Thiago.

**Luiz Morais:** uma,

**Thiago Lobo da Silva:** Não, porque de 24 para 25

**Gustavo Akira Uekita:** Não,

**Luiz Morais:** foi só um LR,

**Gustavo Akira Uekita:** não tem pedim.

**Thiago Lobo da Silva:** no

**Luiz Morais:** um deídio.

**Gustavo Akira Uekita:** O pé de a gente pegou.

**Luiz Morais:** Eu entrei tão tarde que eu peguei o de tão baixinho.

**Gustavo Akira Uekita:** Ah, não.

**Thiago Lobo da Silva:** Acho errado esse deídio proporcional, cara.

**Gustavo Akira Uekita:** Ah, de proporcionar é

**Luiz Morais:** Barre quando a gente muda muito próximo docío, dá umaídio fica uma mexaria e a gente perde o decídio da empresa

**Gustavo Akira Uekita:** a gente fica uma brincadeira.

**Luiz Morais:** anterior, se lasca de dobrado.

**Gustavo Akira Uekita:** Isso é verdade, cara. Mas assim, eh, aqui dentro a gente já teve bastante questão de troca de pessoas. Pode ser eh por n motivos. Eu já vi motivos de desempenho, já vi motivos de a pessoa saiu para uma empresa melhor, já vi, já vi por questões de healthc, já vi muitos motivos de pessoas saírem daqui. Muitas pessoas ficaram também.

  
  

### **A transcrição foi encerrada após 00:58:47**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr