# **ð Observações**  

 out. 13, 2026

## **\<AF-SD\> Planning**

convidado [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Karoline Benatti](mailto:karoline.benatti@creditas.com)

Anexos [\<AF-SD\> Planning](https://calendar.google.com/calendar/event?eid=dGhjc3JyY3JwcjduZ3M1MDhrcHFibTk5Z25fMjAyNjEwMTJUMTMwMDAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?usp=drive_web&tab=t.3kbxgx3iyrjx) 

  
  

### **Resumo**

Métricas do Harness e eficiência de PRs e alinhamentos de agentes de IA.  
  
**Métricas do Harness**  
Pull Requests com Harness registraram menor tempo mediano de 3,6 horas e maior eficiência operacional.  
  
**Ajustes no Zelador**  
Testes com o agente revisor indicam necessidade de eliminar comentários desnecessários para otimizar tokens e fluxo.  
  
**Alinhamento de Testes AB**  
Uso do Mixpanel foi orientado em projetos isolados devido a limitações operacionais da ferramenta Flexmit.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Adiamento do fluxo oficial de revisão de PRs** O estabelecimento do Xelador como fluxo oficial de revisão foi adiado até que os problemas de loops e comentários desnecessários sejam resolvidos.

  

## **Alinhada**

  - **Tratamento de redução de comentários e aprendizados como épicos** A equipe alinhou que a redução de comentários e a adição de aprendizados para as ferramentas serão tratadas como épicos de desenvolvimento.
  - **Não comitagem de arquivos de especificação e artefatos** Ficou definido que os arquivos de especificação (specs) gerados pelas ferramentas não devem ser comitados nos repositórios.
  - **Adoção temporária do Mixpanel para testes A/B** O uso do Mixpanel foi autorizado temporariamente em projetos isolados para testes A/B até que os resultados sejam validados para uma decisão definitiva de migração.

  
  

### **Próximas etapas**

  - \[Daniel Gonçalves\] Cobrar Thiago: Solicitar as congratulações prometidas pelo colega Thiago durante a última sexta-feira.
  - \[Daniel Gonçalves\] Contatar Ciência de Dados: Entrar em contato com o time de ciência de dados para investigar por que o uso de inteligência artificial não está sendo contabilizado nas métricas.
  - \[Manoel Jose De Freitas Neto\] Analisar Product Creator: Realizar um comparativo antes e depois da implementação da alteração que reduziu a prolixidade do criador de produto.
  - \[Aleff Alves Porto\] Remover comentários: Remover os comentários de baixa prioridade gerados pelo Xi e manter apenas as descobertas relevantes.
  - \[Aleff Alves Porto\] Puxar métricas: Coletar os dados das revisões do Xi que ainda não estão sendo processados corretamente no painel de controle.
  - \[Manoel Jose De Freitas Neto\] Adicionar aprendizado: Implementar mecanismos de aprendizado dentro do Xi para evitar que a ferramenta faça sugestões inúteis ou alucinações.
  - \[Manoel Jose De Freitas Neto\] Conversar com Carol: Conversar com Carol para entender as decisões tomadas sobre o Design Creator e o Harness, garantindo o alinhamento com a arquitetura de referência.
  - \[Manoel Jose De Freitas Neto\] Onboarding Mateus: Realizar o treinamento de Mateus no Zelador para que ele possa dar continuidade ao uso da ferramenta no Harness.
  - \[Aurelio Saraiva\] Remover arquivos: Efetuar a limpeza em massa de arquivos com a extensão .cloud presentes nos repositórios.
  - \[Manoel Jose De Freitas Neto, Daniel Gonçalves\] Organizar Planos: Organizar o alinhamento das decisões e planos para a integração do Harness e Zelador.
  - \[Manoel Jose De Freitas Neto\] Corrigir Bug: Corrigir o erro de geração de versão identificado no sistema.
  - \[Manoel Jose De Freitas Neto\] Compartilhar Catalog: Compartilhar o PR do catálogo de plugins do monorrepo com o time.
  - \[Manoel Jose De Freitas Neto\] Realizar Housekeeping: Corrigir inconsistências no Harness reportadas via thread do desktop.
  - \[Manoel Jose De Freitas Neto, Aurelio Saraiva, Aleff Alves Porto\] Ler Documento: Ler o documento de design sobre o fluxo de contribuição do Harness.
  - \[Daniel Gonçalves\] Retomar Discussão: Retomar a discussão na thread sobre o fluxo de contribuições de terceiros no Harness.
  - \[Daniel Gonçalves, Manoel Jose De Freitas Neto\] Desenhar Fluxo: Participar da reunião com Raul para desenhar uma solução mínima viável para testes AB.
  - \[Manoel Jose De Freitas Neto, Daniel Gonçalves\] Revisar Backlog: Revisar de 3 a 4 histórias no backlog para decidir se devem ser mantidas ou eliminadas.

  
  

### **Detalhes**

  - **Métricas comparativas de Pull Requests com e sem Harness**: Daniel Gonçalves apresentou os dados comparativos de Pull Requests utilizando o Harness em relação aos que não o utilizam, indicando que a primeira semana atingiu 50% de uso de Pull Requests com Harness ([00:05:49](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.qk0ru6dj6klx)). Na análise do tempo mediano (\*lead time\*), os Pull Requests via Harness apresentaram maior eficiência na última semana, registrando 3,6 horas em comparação a 8,6 horas daqueles abertos fora da ferramenta. Daniel Gonçalves ponderou que essa rapidez não decorre exclusivamente do Harness, mas possivelmente da eficiência das equipes na revisão, e destacou que a implementação de revisões autônomas com o Zelador visa reduzir ainda mais esse tempo de espera ([00:07:04](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.8dhx0y5dv9o)).
  - **Taxa de reescrita de código e variação de métricas**: Daniel Gonçalves e Aurélio Saraiva discutiram a taxa de reescrita de código (\*rework rate\*), que apresentou um percentual ligeiramente maior para os Pull Requests com Harness na última semana, registrando 13% contra 8,3% sem Harness. Daniel Gonçalves esclareceu que essa taxa não é inerentemente negativa, pois é comum em serviços em constante evolução, como as \*factories\* de \*backoffice\* evoluindo o protocolo MCP, tornando-se problemática apenas se combinada com um alto índice de bugs ([00:09:37](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.hp0hfzvkcarb)) ([00:12:32](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.guhr2ptawm3)). Aurélio Saraiva complementou que o uso de Pull Requests encadeados (\*PR stacks\*) e operações de \*rebase\* geram novos cálculos de eventos no analisador de requisições, elevando artificialmente a métrica ([00:13:51](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.h5qkd0ocd2b2)).
  - **Tamanho dos Pull Requests e otimização do Productive Creator**: Daniel Gonçalves apontou que os Pull Requests utilizando o Harness tendem a ser maiores, classificados como L, XL e XXL, impulsionados por cards do Jira detalhados e com critérios de aceite mais rigorosos ([00:17:21](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.8m4bxqev2xkp)). Manoel Jose De Freitas Neto informou que uma alteração foi subida na última semana no \*Productive Creator\* para torná-lo menos prolixo e exigir fontes para os Indicadores-Chave de Desempenho gerados, propondo a realização de uma análise comparativa de antes e depois para avaliar o impacto ([00:18:38](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.q1ui9rtulgfa)).
  - **Ajustes no fluxo do agente revisor e Zelador**: Aleff Alves Porto relatou testes realizados com o agente de revisão e o Zelador, destacando que o fluxo atual apresenta limitações por gerar comentários desnecessários, elogios e restrições de dois ciclos de repetição ([00:21:33](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.2a99pyg24x9a)). Aleff Alves Porto propôs que o agente de revisão realize comentários apenas quando houver necessidade de alterações (\*request changes\*) e elimine a categoria de criticidade baixa, evitando desperdício de \*tokens\* e travamentos no fluxo de aprovação ([00:24:09](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.qc3k8yt9xuy0)). Manoel Jose De Freitas Neto e Aurélio Saraiva concordaram que comentários inúteis geram custos adicionais de \*tokens\* para o Zelador e exigem correção prévia ([00:26:44](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.om1oqi10egl3)).
  - **Métricas de qualidade e aprendizados para os agentes de inteligência artificial**: Daniel Gonçalves sugeriu estabelecer métricas de qualidade para avaliar a expansão do uso do Zelador, como o percentual de Pull Requests aprovados sem intervenção humana após o ciclo de revisão automatizada ([00:27:46](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.i2cbw6lu5sz1)). Aleff Alves Porto sugeriu rodar os testes em dois ou três repositórios comparando com as métricas do Code Rabbit ([00:30:34](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.t28by5q365o2)). Manoel Jose De Freitas Neto propôs adicionar mecanismos de aprendizado (\*learnings\*) para aprimorar as respostas do agente revisor e do Zelador, permitindo que correções não aplicáveis sejam convertidas em aprendizados internos ([00:31:43](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.2djao0v0cu77)).
  - **Feedback sobre o uso e configuração do Harness**: Aurélio Saraiva relatou que, embora o Harness não tenha sofrido degradação de uso, alguns participantes apontaram tempo de abertura superior e alto consumo de memória RAM devido à execução simultânea de processos na máquina. Além disso, Aurélio Saraiva destacou dores de cabeça relacionadas à replicação das configurações do Harness em cada repositório ([00:37:05](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.fshgw53as7mi)). Manoel Jose De Freitas Neto mencionou a criação de um \*playbook\* com uma habilidade (\*skill\*) para padronizar as configurações de ambiente automaticamente ([00:40:06](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.xuo471dgx2g4)).
  - **Definições sobre arquivos gerados e especificações nos repositórios**: Aurélio Saraiva e Daniel Gonçalves discutiram a necessidade de comitar especificações e arquivos de configuração de nuvem, concluindo que as especificações não precisam ser comitadas e que os arquivos temporários devem ser removidos dos repositórios. Aurélio Saraiva propôs a remoção em massa dos arquivos de configuração de nuvem e a manutenção de uma entrada no arquivo de ignorados do Git ([00:39:00](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.zcwa3ft54d2o)).
  - **Desalinhamento de decisões com equipes de produto e design**: Manoel Jose De Freitas Neto expressou preocupação com decisões tomadas de forma independente pelas equipes de produto e design em relação a estruturas como o \*Design System\* e a criação de plugins isolados para descoberta (\*Discovery\*), sem a validação prévia da \*factory\* ([00:44:28](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.c7nbyrz71dit)) ([00:50:34](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.kgxlnfj34r0w)). Aurélio Saraiva sugeriu separar formalmente os universos de descoberta e design (\*upstream\*) do desenvolvimento com Harness (\*downstream\*), permitindo fluxos paralelos, embora Manoel Jose De Freitas Neto e Daniel Gonçalves tenham enfatizado a importância de manter o alinhamento arquitetural para evitar retrabalho com implementações precipitadas ([00:47:53](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.chf9dbo616h0)) ([00:51:48](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.m55y4fpbm9wo)).
  - **Próximas entregas e fluxo de contribuição para o Harness**: Daniel Gonçalves e Manoel Jose De Freitas Neto discutiram o direcionamento para a semana mais curta, com Manoel Jose De Freitas Neto focando na correção de bugs de versão do Zelador, na exportação do catálogo de plugins do repositório unificado para o Backstage, e na resolução de inconsistências do Harness ([00:54:15](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.59qtq33mas1v)). Por fim, Daniel Gonçalves e Aleff Alves Porto abordaram o fluxo de contribuições externas para o Harness, avaliando o uso de \*issues\* e rotulações de segurança para acionar o Zelador de forma autônoma com base em decisões documentadas ([00:56:56](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.34ngbsdc4799)).
  - **Controle de Revisão de Código para Componentes de Nível 3**: O problema discutido refere-se ao controle de modificações e à prevenção de aprovações arbitrárias em componentes. Aurelio Saraiva aponta que o controle deve ser feito por meio de revisão de código e aprovação de PRs, mencionando que plugins como o hard dentro do mono podem ser configurados com proprietários de código para exigir aprovação específica mesmo em itens de nível 3. Manoel Jose De Freitas Neto confirma que essa configuração já está implementada e que a equipe de Manoel Jose De Freitas Neto possui exclusividade para realizar essas aprovações e liberações. Aurelio Saraiva acrescenta que o uso arbitrário da tag do zelador é difícil de ser bem-sucedido e que a equipe não deve se preocupar excessivamente, a menos que ocorra uso indevido recorrente ([00:59:10](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.mo2sfsezhrw9)).
  - **Uso de Ferramentas e Fluxo de Teste AB com Mixpanel**: O problema central é a escolha da ferramenta ideal para fluxos de teste AB entre Flexmit e Mixpanel devido a limitações técnicas. Daniel Gonçalves relata que uma equipe está estruturando um fluxo de teste AB e menciona um contato prévio para entender PRs de Mixpanel e feature flags ([00:59:58](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.z2dv0yqz2tju)). Aurelio Saraiva explica que, embora o Flexmit fosse teoricamente a melhor opção, a ferramenta não oferece uma API adequada ou MCP, o que gera dificuldades operacionais ([01:01:13](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.cjuqttj5l6ek)). Aurelio Saraiva recorda que havia barrado o uso do Mixpanel para testes AB anteriormente, mas agora orienta a utilização do Mixpanel em projetos isolados para coletar resultados e validar o funcionamento, já que possui os MCPs necessários ([00:59:58](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.z2dv0yqz2tju)). Aurelio Saraiva recomenda evitar a pulverização do Mixpanel em vários projetos até que haja uma decisão definitiva sobre a migração completa a partir do Flexmit ([01:01:13](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.cjuqttj5l6ek)).
  - **Alinhamento da Engenharia de Fábrica para o Fluxo Mínimo Viável de Teste AB**: A discussão aborda a necessidade de estruturar o fluxo técnico sem falhas operacionais significativas. Daniel Gonçalves propõe agendar uma reunião no período da tarde com Manoel Jose De Freitas Neto e Raul para desenhar uma solução conjunta com a equipe de engenharia de fábrica, estabelecendo um fluxo mínimo viável ([01:01:13](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.cjuqttj5l6ek)). Manoel Jose De Freitas Neto concorda com a proposta e valida o alinhamento para o período da tarde ([01:02:22](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.c3urjmc6odu3)).
  - **Revisão de Histórias Sem Código no Backlog**: O problema levantado envolve a manutenção de itens obsoletos no planejamento. Manoel Jose De Freitas Neto solicita a Daniel Gonçalves um momento posterior para analisar três ou quatro histórias presentes no backlog que não envolvem código, com o objetivo de avaliar se faz sentido mantê-las ou removê-las. Daniel Gonçalves aceita a proposta de revisão conjunta do backlog ([01:02:22](https://docs.google.com/document/d/18j2T75UV5johFN01uXrHAV8OlpPsfRLRBxli_M-7jr8/edit?ouid=108913238464406425154#heading=h.c3urjmc6odu3)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=PcXy4FgxUFkgp4lEbQvkDxIPOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 13, 2026

## **\<AF-SD\> Planning - Transcrição**

### **00:00:47**

  

**Manoel Jose De Freitas Neto:** Cho não, E aí, doida?

**Daniel Gonçalves:** Pá, beleza.

**Manoel Jose De Freitas Neto:** Beleza.

**Daniel Gonçalves:** Táando hoje aí.

**Manoel Jose De Freitas Neto:** Hum.

**Daniel Gonçalves:** Tá poando hoje aí.

**Manoel Jose De Freitas Neto:** Hoje eu tô sendo pai solo.

**Daniel Gonçalves:** Ah,

**Manoel Jose De Freitas Neto:** Dá tchau,

**Daniel Gonçalves:** qual que é o nome dele mesmo?

**Manoel Jose De Freitas Neto:** Artur.

**Daniel Gonçalves:** Artur, Artur Luffy, né?

**Manoel Jose De Freitas Neto:** Uhum.

**Daniel Gonçalves:** Como é que foi de feriado aí? Tá sendo, né?

**Manoel Jose De Freitas Neto:** Tá, mas foi bom, pô. A gente só não foi para, a gente só não foi paraa pr praia porque a minha esposa tá usando um, tomando uns antibióticos,

**Daniel Gonçalves:** Ela

**Manoel Jose De Freitas Neto:** aí ela não pode tomar muito sol, mas ela e ela ia viajar também, então tava cheio de coisa para fazer

**Daniel Gonçalves:** trabalha em empresa de São Paulo também.

**Manoel Jose De Freitas Neto:** trabalha, ela trabalha na Já viu aquela Ern Yang,

**Daniel Gonçalves:** Sim.

**Manoel Jose De Freitas Neto:** que é uma, é uma gigante de contabilidade, né, e tal.

  
  

### **00:02:17**

  

**Manoel Jose De Freitas Neto:** Ela é ela, ela é alguma coisa fiscal, auditora fiscal, alguma coisa. É, que ela calcula imposto de imposto de empresa

**Daniel Gonçalves:** Entendi.

**Aleff Alves Porto:** Ô garotão.

**Daniel Gonçalves:** Será que ela vai auditar, acreditas?

**Manoel Jose De Freitas Neto:** um dia talvez. Fala.

**Aleff Alves Porto:** E aí, bom dia. Como é que vocês estão?

**Manoel Jose De Freitas Neto:** Estamos bem, velho.

**Daniel Gonçalves:** Beleza. Você Pois é,

**Aleff Alves Porto:** Bem também. Segundou.

**Manoel Jose De Freitas Neto:** Alguns filho.

**Daniel Gonçalves:** já segundou na terça, né? Semaninha menor aí.

**Aleff Alves Porto:** Bom, ó o garotão aí, ó. M.

**Manoel Jose De Freitas Neto:** Ele aqui que é o meu menino presencial, né?

**Aleff Alves Porto:** Tá na semana das crianças.

**Manoel Jose De Freitas Neto:** Não, não. Já foi. Agora é dia do professor, tudo parado.

**Aleff Alves Porto:** Faz parte.

**Daniel Gonçalves:** Cara, aqui no interior, tá? Acho que todas as escolas pegaram aquela semana do saco cheio aí.

  
  

### **00:03:27**

  

**Daniel Gonçalves:** A cidade tá um deserto.

**Aleff Alves Porto:** Viajou.

**Daniel Gonçalves:** É tipo, ou viajou ou tá encolhida em casa também, sabe? Não, só não tá na rua não.

**Manoel Jose De Freitas Neto:** O entende isso daí, tá? também.

**Daniel Gonçalves:** Se eu cheguei ontem, cara, porque eu só cheguei em casa ontem. Eu tava desde sábado passado fora de casa, já tinha ido para BH, depois teve em person, depois fiquei em BH de novo.

**Manoel Jose De Freitas Neto:** Eh

**Daniel Gonçalves:** Aí sempre vem uma ajudante aqui em casa, mesmo quando eu não tô aqui para limpar a casa, né? Dar um bizu. Só que aí eu acho que ela veio na quarta passada, né? Ela vem amanhã também. Eu acho que quando ela foi foi limpar, tipo, a geladeira, alguma coisa assim, ela arrastou, aí desenroscou da tomada, velho. Eu acho que ela não viu. Aí eu cheguei ontem, a geladeira tava desligada, aí perdeu tudo que tava lá dentro.

**Manoel Jose De Freitas Neto:** p\*\*\*,

**Daniel Gonçalves:** Tipo,

**Manoel Jose De Freitas Neto:** mano.

  
  

### **00:04:41**

  

**Daniel Gonçalves:** aí eu tive que lavar porque ficou com cheiro, tipo, só quando você chega de viagem cansadão e já não vou descansar. Aí tem uma tarefa ali que não dá para ficar sem, porque não dá para ficar sem em geladeira, né?

**Aleff Alves Porto:** Putz, cara, já rolou comigo uma vez que eu viajei. Aí o o meu quarto, eu deixei a janela aberta, entrou gato. Os car os gatos fizeram o quarto de cama deles. Não foi só um não, porque tinha uma bagunça. Só que eles eles não não cagaram, não mijaram não, mas tava bagunçado, sabe?

**Daniel Gonçalves:** Nossa, é gato de rua, né? Tipo de

**Aleff Alves Porto:** É de rua. Aí lavar tudo no

**Daniel Gonçalves:** putz. Ah, acontece, né?

**Aleff Alves Porto:** acontece.

**Daniel Gonçalves:** Meu caso, tipo, eu já tinha que lavar essa geladeira um tempaço.

**Aleff Alves Porto:** Aproveitando.

**Daniel Gonçalves:** É.

**Aleff Alves Porto:** Legal. Só adiantou o trabalho. Что?

**Daniel Gonçalves:** Eh, eu acho que a plan aqui vai ser a gente.

  
  

### **00:05:49**

  

**Daniel Gonçalves:** Se a Carol ou Aurora chegarem, eles acompanham a gente. Eh, que que eu queria mostrar? Eu acho que tem. coisas legais aqui em relação a entregas nossas. Eu não sei se o Thiago chegou a mandar para vocês aí alguma mensagem. Falou que ia mandar na sexta, eh, tipo, dando congratulações.

**Manoel Jose De Freitas Neto:** Mando. Yeah.

**Daniel Gonçalves:** Então, vou cobrar ele.

**Aleff Alves Porto:** Não. M.

**Daniel Gonçalves:** Falou que é mandar. Eh, só passando uma visão da reta que teve na sexta, né? que sempre tem. Eu levei uns dados comparativos do Harness versus quem não usa eh a nível de PR, né? Não tem a nível de gira, esses outros dados ainda, não. Semana passada a gente bateu 50%, foi a primeira semana que a gente teve um pouquinho mais da metade ali da dos PS com Harness. Eh, IA no geral. OK, isso está muito bem. Está quase chegando a 100% de código com IA. Alguns residuais ali ainda não são.

  
  

### **00:07:04**

  

**Daniel Gonçalves:** Eu acho estranho, tipo, acho que o data science parece que não contabiliza, mas eu acho que com certeza estão usando IA, mas eh de alguma forma ali não tá pegando. Eu já vou contactar eles para entender. Eh, quando a gente olha o L Time, o mediano, só teve umas, isso aqui são as últimas seis semanas, né? Eh, só uma semana que os PRS via Harness eles tiveram um time mediano maior do que quem não usa. Eh, nas outras semanas a gente, a gente não, né, o Harness ele foi mais eficiente. Curiosamente, semana passada foi muito mais eficiente. O quem abriu o PR fora do Harness, eh, teve o time mediano de 8 horas, 8,6 horas ali e o nosso harness de 3.6 e tal. Aqui, eh, não dá para atribuir o lead time só por conta do harness, né? Porque acaba que o tempo de review ali ele varia muito, né? Às vezes a pessoa consegue pegar o a revisão de código mais rápido, independente se é Rness ou não. Mas é interessante de ver, né, tipo a tempo de vida ali do do PR.

  
  

### **00:08:20**

  

**Daniel Gonçalves:** E uma vez que a gente tiver com Xelador, por exemplo, funcionando ali num auto review, né, eh, nivelado, a ideia é que esse L time ele seja reduzido mais ainda, né? Porque boa parte desse tempo do lead time aqui é um PR aguardando o review, né, para ser aprovado. Então, uma vez que a gente resolve esse tempo de espera ali, esse cara aqui também reduza, né? Eu não sei. Aí depois a gente pode pegar uma métrica eh num PR autônomo, né, com revisão do X e autofixo. Yeah. do zelador e tal. Em média, quanto tempo gasta essa esse bate-cabeça entre os dois, né? Entre Xelador, até eles resolverem um PR ser aprovado, né? Que eu imagino que deva demandar um tempo também, né? Tipo para não é algo instantâneo, né? Para acontecer, mas aí a gente pega depois também.

**Aleff Alves Porto:** Show.

**Daniel Gonçalves:** Eh, o rework rate, que é aquela métrica que a gente até revisou. Eh, essa aqui não teve tanta variação, tipo, ela tá próxima ali da dos PS que não são viaers e semana passada o rework rate de quem usa harness ele foi maior.

  
  

### **00:09:37**

  

**Daniel Gonçalves:** Aqui eu eu teria preocupação se o rework rate sempre fosse maior o do harness, mas essa métrica ela ela nem sempre ela é ruim assim, né? Porque o que que é o reworking, né? Tipo, ele, eu escrevi uma, um trecho de código, aí nos últimos 15 dias depois eu editei esse trecho de código que foi implementado, né? Tipo, seja aumentando ou reduzindo, incrementando coisa ali. Eh, só que o Rate ele vai ser comum para, sei lá, produtos que estão sendo evoluídos, né? Tipo, ah, eu tô eh sei lá, factory de backoffice ali tá evoluindo o MCP. E o principal serviço que eles estão evoluindo é um MCP, porque eles precisam conectar com um monte de serviço, seja externo interno ali. E é esperado que enquanto eles estiverem evoluindo esse serviço, tipo, pode acontecer rework rate mesmo, né? tipo de eh evoluções naquele trecho de código, novas features, novas coisas eh serem implementadas naquele serviço. Então, rework rate, dependendo do cenário, ele é comum porque ele tá sempre incremental ali eh a nível de código, ele começa a ser um problema se ele é um se ele tá sempre alto e se esse rework rate ele vem eh alinhado também com percentual de bugs, né?

  
  

### **00:11:05**

  

**Daniel Gonçalves:** Então, e aí tô passando aqui uma visão das métricas comparativas com eh PRS de Harness e fora do Harness, que a gente reportou sexta passada. Aí, só voltando aqui, né? Tipo, a gente passou primeira semana que foi 50% dos PR. Eh, o listano, a gente eh per com harness, per sem harness. Eh, a mediana é que os perrs via eles gastam menos tempo ali, né? tipo em desde que eles são abertos e afins. Só que aqui eu trouxe pro Alif Manu, que não é necessariamente o Harness que é mais rápido, mas talvez o time que esteja usando Harness esteja mais eficiente ali na revisão do PR e tal, porque a boa parte do tempo aqui, né, do list time é um PR aguardando para ser revisado e aprovado, né? Então não é necessariamente o Harness que causa eh rapidez aqui no no le time. Mas uma vez que a gente resolver a questão do PR autônomo ali, né, tipo a revisão com X, elador e afins, a ideia é que esse tempo ele seja reduzido também, né?

  
  

### **00:12:32**

  

**Daniel Gonçalves:** porque a gente para de ter o o tempo do PR aguardando para uma primeira revisão e afins. Eh, aí aqui a reacem usa harness versus quem não usa o delta aqui não é tão tão diferente com uma diferença maior para essa semana passada, né, que via harness foi de 13% e sem harness foi de 8,3. Só que o rework rate ele não é necessariamente ruim, né? Porque dependendo do cenário, um time de fato ele vai trabalhar muito mais em um determinado trecho de código porque tá sendo evoluído ali, né? Tipo, pá, se eu tô evoluindo o orquestrador, é esperado que a gente trabalhe em várias evoluções dele ali ao longo do período. Se eu tô evoluindo, eu sou uma factory de back office, a gente tá evoluindo MCP e o foco no momento é evolução do MCP. É provável que aquele serviço, aquela aplicação, ela receba rework rate porque ela tá em constante evolução. Rework rate, ele começa a ser um problema se ele vem junto também com percentual alto de bugs, né? Que aí o rework rate com bug ele pode ser um problema.

  
  

### **00:13:51**

  

**Daniel Gonçalves:** Um rework rate com feature, eh, um percentual mínimo ali é esperado, né? a gente, essa métrica, ela é nova, eh, a gente recalculou ela ali, né, com lá no Power Question Analyer. E atualmente na acredita, a gente não tem exatamente um baseline ainda dessa métrica, mas eh a gente acompanha a tendência, né, tipo do ela começou ali em agosto e a gente começa a observar onde que é essa métrica pode estar saudável aqui no ambiente acreditas.

**Aurelio Saraiva:** É só um ponto aí, eh, a motivação também pode ser o os perg steack, tá? do do R, né? Ele gera mais, né? Então, ou seja, quanto mais per stack eu tô abrindo, né, mais rework eu tô eu tô produzindo, tá? Eh, isso numa única, numa única tarefa, né? Então, isso é um cheiro de motivador porque o número tá alto, tá?

**Daniel Gonçalves:** Uhum. Boa.

**Manoel Jose De Freitas Neto:** Mas o o a gente calculou o remor aí, né? Eu acho que tem alguma coisa de alguma forma diferente a gente tá pulando.

  
  

### **00:15:01**

  

**Manoel Jose De Freitas Neto:** Não sei se se os te levam são são levados em como

**Aurelio Saraiva:** É, é que é via por request analyzer, né? Então, ou seja, se cada PR, né, é uma eh se cada PR ele tem uma uma linha modificação, ou seja, ele vai pro R analiz, ele calcula o número de gera gera métrica de evento. Se eu em mererger o próximo PR, ele gera métrica novamente e manda pro próximo evento. Ou seja,

**Manoel Jose De Freitas Neto:** Ah,

**Aurelio Saraiva:** né,

**Manoel Jose De Freitas Neto:** entendi.

**Aurelio Saraiva:** eu não, então assim, a cada perra desse aí, né, eu gero uma uma métrica em si. Quando que não seria um rework para contagem? Se eu pegasse o último PR stack e fosse emergando ele, né, até ele chegar na no PR da com isso,

**Manoel Jose De Freitas Neto:** B.

**Aurelio Saraiva:** porque aí no final eu tenho um PR só, tá? Aí se eu tenho um PR só, eu tenho um re, eu não tenho o mesmo cálculo de rework, né?

**Manoel Jose De Freitas Neto:** É, mas a gente realmente não faz isso, né?

  
  

### **00:15:54**

  

**Manoel Jose De Freitas Neto:** a gente o PR base e aí vai fazendo rebadeir, né?

**Aurelio Saraiva:** Sim. E aí, aquela rebase é um cálculo novo. E aí, assim, a cada rebase é um um cálculo de rework, porque teoricamente a a o tempo que eu tô levando para editar a próxima linha de código tá fal tá sendo minutos, né?

**Daniel Gonçalves:** Inclusive esse rebase, ele eu sei que ele é parte nossa, mas ele atrapalha um pouco o cálculo do time ali, que é ele meio que reseta, né? Tipo, a tempo de vida do PR ali, tipo, dá para pegar de outros dados ali do Bitub, mas enfim, só um disclaimer eh de composição de

**Aurelio Saraiva:** Sì.

**Daniel Gonçalves:** PRs. Eh, os PRs com harness, eles têm um PCOL um pouquinho maior de do tipo feature do que o sem harness. Eh, e aqui a gente sabe que lá no publicational analiz definição é determinística, mas o tanto harness quanto o call code ele pode inferir se é eh no título, se é bug, se é feature, baseado ali no texto, né, da do card afins, que é a gente até atuou nesse ponto um tempo atrás, mas em média, né, tipo, as pessoas que estão utilizando harness parecem estar produzindo mais features do que as pessoas que não estão usando, né?

  
  

### **00:17:21**

  

**Daniel Gonçalves:** Tipo assim, a gente compara unicamente essa métrica. E um outro dado legal também, que aí eu acho que é mais a gente ver se cabe alguma ponto de melhoria em algum momento, que os PRs com harness eles são em média bem maiores do que quem não usa vianness. os pers tipo L, XL, XXL, eles têm um share bem maior eh com harness do que sem harness. Aqui eu acho que tem alguns pontos também, porque eh com o Harness é esperado um card do Gira mais detalhado. Yeah. né, com os critérios de aceite, os cenários, eh, o planejamento ali, né, enquanto sem harness, às vezes a pessoa vai trabalhar num vibe code ali, tipo, querendo mexer num trecho bem mais específico para mexer em alguma coisa. Então, acho que quando a gente tá com um card mais detalhado, eu tendo a entender que PR também vai ser maior, né, com mais critérios, mais cenários, mais testes escritos e tal. Eu acho que a gente até fez uma evolução lá no, ou a gente tá pensando em fazer uma evolução no aquela prodor pro pro card ser menor, né?

  
  

### **00:18:38**

  

**Daniel Gonçalves:** Tipo, ele ser mais enxuto. Aí eu acho que isso contribuiu em alguma coisa também. Mas aqui eu acho que não é um problema ainda, mas talvez vale a gente eventualmente olhar se tem alguma oportunidade pra gente reduzir o tamanho dos PRs do via Harness ou depende mais do dev ou a pessoa ali fazer uma decomposição dos CADs em CADs menores para depois eh invocar o harness para ser implementado

**Manoel Jose De Freitas Neto:** Bom, mas na semana passada a gente subiu uma uma mudança no productif Creator. de deixar ele, né, ele mais não é mais enchufo, mas ele é mais ele é mais menos prolixo, né? E aí eu acho que vale a gente fazer uma, valeu fazer aqui uma um dente pós essa subida para ver o que que aconteceu. Porque lembra que eu falei para você que eu eu fui investigar ele e ele realmente tava bastante prolixo, tipo gerador de larb e inventando inventando

**Daniel Gonçalves:** tava inventando KPI, né?

**Manoel Jose De Freitas Neto:** KPI. Aí eu coloquei para que todo KPI que ele fizer, ele realmente colocar a fonte de onde ele tirou aquele KPI, de onde é que ele teve aquela ideia e também melhorar o o a prolipidade dele.

  
  

### **00:20:07**

  

**Manoel Jose De Freitas Neto:** Então aí eu vou eu vou fazer vou fazer aqui uma um o dente antes e depois e aí a gente pode colocar aí. Eu acho que facilita. Mas assim,

**Daniel Gonçalves:** No.

**Manoel Jose De Freitas Neto:** é muito nítido já, tá? muito nítido que eh tinha, eu criei um, eu criei umas valvas e depois depois que eu mudei assim, tá bem tá bem menor mesmo.

**Daniel Gonçalves:** Não, beleza. Acho que vale o bentim. Eh, aí eu posso puxar esse ponto ali, acho que sem problemas. Aí é eh acho que isso aqui é mais um uma motivação pra gente pensar na nossa planning, né? Eh, eu tinha colocado três frentes aqui. E,

**Aurelio Saraiva:** M.

**Daniel Gonçalves:** na verdade são quatro,

**Aurelio Saraiva:** Ка.

**Daniel Gonçalves:** que dado esse cenário, né, tipo o Eu queria saber mais de você, Ale Manu, também eh eu vi que a gente fez várias evoluções ali do da integração do Chico com zelador, né, acho que eh foi bastante coisa mesmo, né, que evoluiu semana passada.

  
  

### **00:21:33**

  

**Daniel Gonçalves:** Aí eu queria entender o que que falta ou o que que a gente precisa para entender. Ah, beleza. Eh, a gente pode setar o X isolador como o fluxo oficial, digamos assim,

**Aurelio Saraiva:** Всё.

**Daniel Gonçalves:** creditas para para seu agente revisor e de autofix pra gente destravar essa questão do da revisão de PRs. Eh, se sim, se não, tipo, o que que falta, o que que a gente poderia trabalhar essa semana para tornar isso possível. Você que a gente teve um papo semana passada, eu acho que Aurélio tava também, a gente conversou em mais papo de corredor, né? Eh, ah, será que a gente na revisão do PR a gente torna ele mais permissivo, tipo, menos restritivo, tipo, quão, sei lá, quanta importância a gente deveria dar de fato, né, para uma revisão de PR ser bloqueada ou aprovada ali por um agente, eh, e isso chegar num ambiente de preview ali pro pro deve validar o que quer que seja da implementação, né, em vez de validar código.

**Aleff Alves Porto:** Boa. Então, eu tava tava até conversando com o Evandro eh sexta-feira eu tinha achado alguns pontos ali nesse teste, tipo assim, que eu vi que o o Xi, ele comenta coisas desnecessárias ali, tem hora que ele até eh elogia o código.

  
  

### **00:23:03**

  

**Aleff Alves Porto:** E hoje no nosso fluxo ali de chamar o o zelador, a gente dá duas cartadas só. A gente tem dois loops apenas. Então, por exemplo, o XI foi lá, colocou comentários bons e ruins. Eh, o zelador, ele vai consertar os os que tem fix mesmo para fazer, mas as trades de elogio teoricamente ele vai fechar eh tem comentário. E aí o X gera novamente algumas coisas de novo. E o zelador às vezes ele vai olhar, falar: "Ó, não tenho mais nada para fazer", ou se tiver, eh, ele vai ele vai finalizar o loop ali. Então acho que até um uma coisa que eu conversei com o Evandroseria, pô, em vez do Chi ficar comentando coisas desnecessárias, talvez se ele comentar só request change, eh, na hora que ele plotar aqui, eh, tem algo muito importante que tem que ser corrigido, eh, e aí ele Yeah. ele chamaria o zelador. Eh, e ele falou que t que tava pensando em fazer essa modificação. Então, esse era um esse esse é meio que um ponto.

  
  

### **00:24:09**

  

**Aleff Alves Porto:** Eh, o outro também eh é é baseado nisso também de eh tem detalhes ali do do review que é low, medium ou critic. Ah, também não fazer comentários de low. Ah, deixar só ali no nas métricas. pra gente avaliar isso posteriormente. E aí a gente entrou nesse detalhe de métrix também. Ele a gente tem um dashboard ali do X já e tem muita coisa lá que não tá puxando dados. Então eu tinha até combinado com ele de puxar essa essas revisões das métricas ali do X também. Então meio três coisas.

**Daniel Gonçalves:** Entendi. Esse ponto do critical medium low, eu não sei se isso foi evoluiu, mas eu lembro que a M que definia se era critical, medium e low, né? E eu acho que isso é meio ruim, né? Tipo, a gente ter uma como se fosse uma caixa preta que define o que que é critical medium low e a gente

**Aurelio Saraiva:** O que é

**Daniel Gonçalves:** não tem tanta visibilidade de eh esse tipo de criticidade aí, né?

  
  

### **00:25:22**

  

**Aleff Alves Porto:** É, eu até até Uma tarefa que eu tô tocando aqui é para remover esse low dos comentários, ele deixar só como findings e aí subindo isso, eu queria testar novamente alguns fluxos. Ah, o outro eu não falei, mas o outro ponto também, o que eu vi que acontecer era o seguinte, o XI ele comenta, só que quando ele não gera request changes, ele não chama o zelador, ele só chama o zelador se tiver request change. Só que tem hora que ele faz comentário e não aprova o PR, então o fluxo trava também. Então acho que só de colocar o para comentar somente com request changes, abrir tads, esse fluxo já vai funcionar melhor. Então toda vez que ele que ele gerar algo, ele vai chamar o zelador. Vai ter duas repetições. Se travou ali, não corrigiu, aí ele vai adicionar a a tag lá de precisa de humano. Mas aí aquele ponto, ele não vai ser tão criterioso em alguns comentários, né?

**Manoel Jose De Freitas Neto:** Cara, eu acho que é sentido, mas eu acho que a gente precaria trabalhar mais ali no na questão do do comentando com os inútiles.

  
  

### **00:26:44**

  

**Manoel Jose De Freitas Neto:** Primeiro a gente tem que resolver isso daí, porque se a gente não resolve isso daí, a gente meio que se a gente não, se a gente partir logo para pra correção, né? meio que isso daí fica como calo, sabe? Tipo, pô, a gente já vai fazer, vai deixar eles corrigindo, vai deixar eles trabalhando bem conjunto, mas um dia ainda vai comentar com sabe aí é meio que vai meio que é meio que eles vão alucinar. Enfim, eu percebi isso daí que você falou depois, eu não tinha prestado atenção, mas são coisas que eu acho que isso daí para mim é a primeira coisa que a gente tem que resolver.

**Aurelio Saraiva:** É, fora o fato de que se ele comenta coisa inútil, né, a gente tá falando que a gente tá eh se cair pro pro zelador fazer o fix, né, ele vai gastar token corrigindo o negócio que é inútil, né? Então, meio que eu vou expandir esse problema aí, né? E eu vou transferir, eu vou criar um custo adicional, né?

  
  

### **00:27:46**

  

**Aleff Alves Porto:** Aí duas vezes, né? o Chi comentando e o zelador resolvendo e assim por diante.

**Aurelio Saraiva:** Так.

**Aleff Alves Porto:** Concordo.

**Daniel Gonçalves:** É, aí eu acho que vocês tinha falado de métricas, se eu tinha comentado com o Evandro, eu acho que a gente poderia definir algumas métricas antes de pensar em expandir o uso do do shi, por exemplo, o iselador, sabe? Eh, tipo, ah, eh, tipo, eu não tenho esse dado aqui ainda, mas tipo, o que que a gente precisa antes de colocar outro time para usar, por exemplo, sabe? O, eu acho que a gente nunca vai ter, é uma coisa 100% funcional, sem defeitos, sem problemas, mas eh talvez um mínimo, tipo, ó, uma vez que a gente resolver esses problemas, a gente poderia experimentar contra o time, a gente começar a ver se tá dando certo também, sabe? tipo em questão do eh percentual de reviews que foram aprovados e tal, eu acho que uma métrica interessante é a gente olhar eh o percentual de PR sem Rman de Loop, que desde a aprovação do foi pro Chile, fez os apontamentos, o gelador revisou e tal e passou, sabe?

  
  

### **00:29:10**

  

**Daniel Gonçalves:** Eh, eu acho que seria um dado legal assim pra gente, quer dizer, essa é a métrica final, né? Mas aí tem uma métrica talvez de qualidade, que aí eu talvez a gente pode pensar juntos, é, acho que tem um limite, né? Tipo, de apontamentos e revisões do do zelador, né, para não ficar um loop gigante ali, né? Eh, eu acho que talvez a gente pode olhar o tamanho do PR. eh versus o quantidade de apontamentos, essas coisas. Eu acho que tem, talvez a gente pode experimentar alguma coisa desse tipo, sabe?

**Aleff Alves Porto:** É, entendi. É, o o sentimento que eu que eu tenho aqui agora é tipo os perros que eu testei ali foi no plugin, né, Creditas plugin e eu não consegui ter nenhum loop eh que finalizasse o PR. Então, todos geraram mais de de duas revisões e chamaram um ano. Então, a gente pode ir para esse ponto de analisar o tamanho do PR, enviar isso pro zelador e ele ter alguma lógica lá e também corrigir os comentários do Chir, porque eu acho que assim, se a gente conseguir ter alguns perrs com esse fluxo todo, aí eu acho que já é uma hora de começar a liberar para as pessoas.

  
  

### **00:30:34**

  

**Aleff Alves Porto:** Mas o que eu vejo hoje é eh vai gerar dois reviews ali automático, vai consumir o zelador, vai consumir token, não vai adiantar muita coisa.

**Daniel Gonçalves:** Hum. E não vai ser tanto aprendizado assim, né?

**Aleff Alves Porto:** Isso acho que vai ficar mais difícil da gente controlar ainda. Então talvez separar dois, três reps e a gente vai analisando tanto ele com Code Rabbit. O Evandrotambém me mostrou que tem uma dash que o próprio Code Rabbit, né, tem os as suas métricas e ele se baseou as métricas do Shi com code rabbit, então dá para ir analisando, tipo, deixar os dois rodando em dois ou três repositórios e pegar essas métricas. E aí por isso que veio o ponto da gente ajustar as métricas do X também, porque na hora que chegar nessa questão de comparação, a gente não vai ter dados suficientes ali no X.

**Manoel Jose De Freitas Neto:** Tem outra coisa que tá acontecendo que é, eu acho que é muito, eu acho um kit bem rápido que é a gente não tá fazendo com que o tanto o Ti quanto o o Code Rabbit, eles aprendam.

  
  

### **00:31:43**

  

**Manoel Jose De Freitas Neto:** a gente não tá adicionando learnings para ele, sabe? E eu acho que a gente poderia com a gente pode adicionar, modificar ali o baby sheet, talvez e a bem de design para ele colocar essa para colocar dentro do do repositório e dentro do e e do cod também, sabe? Porque aí vai, porque a gente porque aí a gente vai tá vai tá vai tá aprimorando um

**Aleff Alves Porto:** É, eu não sei se no Baby City, mas talvez, sei lá, no antes de abrir o PR ali, na hora de abrir já lançar alguns comentários.

**Manoel Jose De Freitas Neto:** pode. Tem que ser depois que o ti o ti revisou.

**Aleff Alves Porto:** Eu falo porque eu acho que a ideia era futura é não usar o babysit, né?

**Manoel Jose De Freitas Neto:** Não, não acho que por isso que eu falei que é aqui com ruim. Acho que isso é uma coisa que a gente pode aprend utilizar hoje para aprender como é que faz.

  
  

### **00:32:46**

  

**Aleff Alves Porto:** Что?

**Manoel Jose De Freitas Neto:** E aí depois a gente evolui isso, talvez até pro zelador, colocar isso daí no velador, colocar pro, eu não sei se o velador ele tá Ah. Ah, ele ele aplica todas as correções,

**Aleff Alves Porto:** Ja.

**Manoel Jose De Freitas Neto:** né? Eu acho que não, mas ele se ele disser, se ele se ele se ele entender que aquela correção do TI não é uma correção aplicável, ele coloca aquilo como uma um aprendizado no T, sabe?

**Aleff Alves Porto:** Faz sentido.

**Aurelio Saraiva:** É, o o zelador ele não ele não aplica tudo não, tá? Ele tem uma instrução lá que ele verifica se é relevante, né? Ou seja, tem uma instrução lá que ele verifica se é relevante aquele aquele comentário ou não para aquele contexto em si, né? Então, dependendo da situação, ele não não aplica o fix, ele só escreve o comentário no na na trade.

**Manoel Jose De Freitas Neto:** É, isso daí vai ser da hora. Então, mas é realmente é realmente importante a gente, já que a gente tá integrando os dois, é colocar esse esse aprendizado em ti, sabe?

  
  

### **00:33:55**

  

**Manoel Jose De Freitas Neto:** Eu hoje eu te ignoro. Hoje eu te ignoro.

**Aleff Alves Porto:** É, eu acho que a gente já pode tentar talvez olhar pro zelador ali para ele já ele como ele já comenta, né? Acho que o Xi tem essa, tipo o Code Rabbit ali, um @ learnarn também.

**Manoel Jose De Freitas Neto:** Tem, tem.

**Aleff Alves Porto:** Não, boa.

**Daniel Gonçalves:** Não, beleza. É, só que eu tô na dúvida, tipo, tirando essa questão do Queen, que mais que a gente poderia focar na semana para eh acho que e e exelador ali, né,

**Manoel Jose De Freitas Neto:** Eu

**Daniel Gonçalves:** gente? que é esse combo ali para resolver o a revisão de PRs.

**Aleff Alves Porto:** É, eu acho,

**Manoel Jose De Freitas Neto:** eu acho que não pode falar.

**Aleff Alves Porto:** na minha visão, é reduzir os comentários e em paralelo, talvez, se der tempo ali, olhar as métricas também, que eu acho que vai ser importante o futuro.

**Daniel Gonçalves:** É, o reduzir comentários. Acho que ele implica em algumas coisas, né? Talvez ele seja um épico, né?

  
  

### **00:35:25**

  

**Aleff Alves Porto:** Acho que vale ser um acho que os dois dois vale ser épico na minha visão, tá?

**Manoel Jose De Freitas Neto:** Ah,

**Daniel Gonçalves:** E um outro que vocês e o outro que vocês falaram é

**Manoel Jose De Freitas Neto:** não concordo.

**Daniel Gonçalves:** de ternings primeiro pro X e depois talvez pro zelador também, né?

**Manoel Jose De Freitas Neto:** pro proador adicionar um no título. Ele como ele avalia se tá fazendo, se tá fazendo sentido aquele aquele coisa no fluxo entre aqueles dois conversando, né? Adicionar, Adicionar o Learning

**Daniel Gonçalves:** Boa. Eh, eu acho que para essa semana e vocês vem alguma evolução crítica do Harness, porque a gente precisaria focar assim, tipo, porque além do que foi apresentado, né, semana passada e tal, eu pelo menos não peguei nenhum feedback do tipo, não, Arnes me ferrou ou coisa desse tipo, sabe? Então, não sei se chegou algo para vocês assim, se Aurélio também tem algum alguma coisa do de alguma agenda que participou e tal.

**Aurelio Saraiva:** Cara, não, eu não não vi eh cara, ninguém de certa forma eh degradar o o Harner, né, em si.

  
  

### **00:37:05**

  

**Aurelio Saraiva:** A galera tem usado bem até, tá? Eh, e assim tem eh eu vi eu vi comentários que do tipo que, cara, ele tá demorando bastante, ele demora mais do que os que as instruções fora do Harnes, né, em abrir PRS e tudo mais assim, cara. tem muito processo e tem muita gente que também eh comentou de tá consumindo muita memória RAM por causa por causa de vários processos que ele o a abertura do PR tá abrindo simultaneamente na máquina, né? Mas assim, isso é ajuste, né? E não foi nenhum tipo de p\*\*\*, eh, que bosta isso, né?

**Aleff Alves Porto:** M.

**Aurelio Saraiva:** Foi só comentando os problemas mesmo, né? Tá. O que eu eu sim tenho como para reclamar, eu tenho coisa para reclamar que é a configa do Harnes sendo replicado em cada repositório. E isso sim tá me dando dor de cabeça.

**Daniel Gonçalves:** Isso

**Manoel Jose De Freitas Neto:** Mas eu acho que isso daí que eu wi tá,

**Aleff Alves Porto:** É isso.

**Manoel Jose De Freitas Neto:** mano.

**Aurelio Saraiva:** Não é esse é o que só trazendo assim,

  
  

### **00:38:02**

  

**Manoel Jose De Freitas Neto:** Acho que

**Aurelio Saraiva:** não é crítica não, tá? Só afetando só eu aí por enquanto, né? Mas isso tá gerando esse problema para mim.

**Aleff Alves Porto:** É, eu acho que isso aí ficou sem decisão,

**Manoel Jose De Freitas Neto:** não, mano.

**Aleff Alves Porto:** né? Tipo, eu falo,

**Manoel Jose De Freitas Neto:** Não,

**Aleff Alves Porto:** eu falo,

**Manoel Jose De Freitas Neto:** velho, eu acho que aquela discussão que fez ali na crédit, eu acho que já até matou, viu?

**Aleff Alves Porto:** é, não, eu falo desde o começo, sabe? Porque tinha tinha pessoas que me perguntavam o que comitar ou não ali nos repos e eu sempre falava: "Cara, eu não comito nada". Mas talvez tenha pessoas que comitem, né? tipo ponto ponto cloud ali, coisas do tipo.

**Daniel Gonçalves:** É, eu acho que tem duas coisas, né? Tipo, tem essa das configes mesmo, ponlaud afins. E tem uma outra tradurlio tinha aberto também, que gerou discussão, que é comitar as specs, né? Será que a gente coloca também,

  
  

### **00:39:00**

  

**Aurelio Saraiva:** Eu

**Daniel Gonçalves:** não sei se isso seria quick win também, mas vocês acham que caberia a gente ter uma definição essa semana também sobre esse tipo de artefato?

**Aurelio Saraiva:** acho que esse aí eu acho que chegou na chegou à conclusão ali na trad de que não precisa comitar, né? Acho que não precisaria comitar. Eh, o que gerou uma de discussão é OK, né? Não tem como tá, mas sei lá, o Harl poderia ajudar em criar algum tipo de documentação externa em algum outro local, porque na minha opinião também é questionável até o ponto de que alguém vai ler esse negócio mesmo, tá? Mas eh mas podemos podemos discutir, tá? Eu acho que assim, para mim parece um kicin também, sabe? E para mim é uma entrada no gitor, né? E passar remover isso ali, né? Para não comitar mais, né? Esse esses itens, né?

**Daniel Gonçalves:** Так.

**Aleff Alves Porto:** Oh.

**Aurelio Saraiva:** E aí eu que tem ponto cloud ali, eh, eu posso depois ver uma uma forma de remover em massa o ponto cloud dos lugares.

  
  

### **00:40:06**

  

**Aurelio Saraiva:** Só não removeria o spec porque eu posso remover coisas queiramente é um spec, né? Não tenho certeza de que do que que é mesmo, né?

**Daniel Gonçalves:** Esses artefatos são do plan ou não? Sinceramente outros comandos geram também.

**Aleff Alves Porto:** Ah, ele ele vai gerando alguns alguns arquivos ali. teoricamente a visão é de ser temporário paraa execução da tarefa, sabe? Eh, tem alguns scripts que geram alguns arquivos de log também tem um settings ali também que ele concede algumas permissões, mas nada disso, assim, na minha visão, tenha que tá dentro do rep, não.

**Manoel Jose De Freitas Neto:** É, eu eu eu tô fazendo o playbook lá de Lares,

**Daniel Gonçalves:** Sì.

**Manoel Jose De Freitas Neto:** eu criei uma skill que configura o ambiente da pessoa. E aí eu acho que vai e configura que nem a gente personal. Eu acho que vale a gente fazer algo muito similar a isso, só que obrigatório, né? Instalou o R isso daí. A gente já tem o init ali que já faz algumas coisas obrigatórias ali.

  
  

### **00:41:31**

  

**Manoel Jose De Freitas Neto:** E aí eu acho que vale a pena fazer fazer umas configurações meio que padrão, sabe? M.

**Daniel Gonçalves:** Sim. Aí, tipo, seria nesse cuin ou seria uma outra atividade?

**Manoel Jose De Freitas Neto:** Eu acho que seria outra outro, porque a gente remove aí depois a gente pensa igual tem que pensar outra igual C. com coração, né, e tal.

**Daniel Gonçalves:** Tá aí, talvez a gente pega aprendizados nesse playbook que você tá montando ou ele já pensaria nesse genérico. Так.

**Manoel Jose De Freitas Neto:** Ô, podemos ver, eu posso mandar skill para vocês para ver o que que ela faz. Ela tá muitoada na minha máquina, né? Então acho que não, general ela não sou legal, mas tipo a forma como ela faz,

**Daniel Gonçalves:** Uhum.

**Manoel Jose De Freitas Neto:** como ela já já é interess Что?

**Daniel Gonçalves:** Boa. Aí, Manu. Queria ver de você como que você que você também entregou coisa para caramba lá do Har. semana passada, eh, e tinha uma side questo, que era ter o Harness de forma agnóstica ali em outros frontes e tal.

  
  

### **00:42:53**

  

**Daniel Gonçalves:** Eh, e até acho que a gente não não sei se a gente se decidiu sobre eh se esse harness ele vai viver ali também na mesma infra do zelador ou vão ser coisas distintas, dependendo do do fluxo ali autônomo, vai chamar o zelador, vai chamar o harness e afins. Eh, tipo, eu tô na dúvida se é algo pra gente tocar essa semana sabe desse tema.

**Manoel Jose De Freitas Neto:** É, não assim muito rar. Ele já tá agnóstico, já tá sendo utilizado no pente, já tá sendo usado no code, que for. Eh, tanto que eu uso ele no pai, então, desculpa, eh, mas eu acho que a gente pode tocar no review do do zelador e aqui, sabe? Depois eu acho que vale a pena a gente fazer os relador usar o R no seu porque já tem já tem até aberto lá, falta falta mais revisar algumas coisas ali. Agora, o que eu o que eu tô o que eu acho que vale a pena a gente trabalhar trabalhar nessa semana em relação a isso, em relação ao Ras e tudo mais, é, tô vendo que Xista não tá evoluindo e ele tá evoluindo meio a a a ia falar moda caralha já, não é isso que eu quero falar, mas meio sem sem uma sem uma orientação ali.

  
  

### **00:44:28**

  

**Manoel Jose De Freitas Neto:** Então, tipo, a a Carol já tá tomando algumas decisões ali que eu não sei se necessário, não sei, não sei se são são as decisões certas e e acho que vale a pena a gente supervisionar isso, até porque ela já ela já tá evoluindo em tirar aqui de algum lugar, criar outro assim por diante. Eh, eu acho e aí eu acho e aí beleza. É o Mateus chega esta semana.

**Aurelio Saraiva:** M.

**Manoel Jose De Freitas Neto:** E vale a gente começar a umbordar ele do zelador para que ele ele possa tocar essa parada do zelador usar o R, certo?

**Daniel Gonçalves:** M.

**Manoel Jose De Freitas Neto:** E aí eu vou lá falar com a Carol, vou tentar resolver, entender o que é que ela, quais são as ideias das Karolinee Bom Maazuk com relação ao ao hardness e design creator e e qual é quais são as ideias dele, sabe?

**Daniel Gonçalves:** Eu vi que a Carol com K é difícil,

**Manoel Jose De Freitas Neto:** Eu

  
  

### **00:45:29**

  

**Daniel Gonçalves:** né? Eh, ela marcou uma agenda amanhã, eu acho,

**Manoel Jose De Freitas Neto:** não tinha visto.

**Daniel Gonçalves:** do design Creator. Só que assim, meia hora, né? Não dá para discutir muita coisa.

**Manoel Jose De Freitas Neto:** Ja.

**Daniel Gonçalves:** Eh, pois é, eu tô um pouco incomodado com isso que eu vi que ela ela mandou uma mensagem pra gente, né, falando de vai precisar de algumas ajudas lá nossas de alguns pontos, mas já com decisões tomadas, né, sem muito consulta eh da factory e tal. Eh,

**Manoel Jose De Freitas Neto:** Ah,

**Daniel Gonçalves:** Eh,

**Manoel Jose De Freitas Neto:** iso é isso que tá me preocupando, sabe?

**Aurelio Saraiva:** O que que rolou aí?

**Manoel Jose De Freitas Neto:** Ah, tipo, já eh eh algumas coisas que que eles tomaram de decisão, eh, as duas faróis e umas últimas. E o barra Discovery, ele tem que ser criado um plugin só para ele, só para uma skill. Eh, eu não entendi, eu não ainda não li o plano que elas que ela que ela criou ali, mas eu vou ler.

  
  

### **00:46:39**

  

**Manoel Jose De Freitas Neto:** Mas aí tinha combinado de criar uma de criar um plugin novo pro, ó, no cabem vocês, tá bom? Não tá. Ele quer, ele quer colocar isso daqui dentro do pé dele. É, é, é,

**Aurelio Saraiva:** Vai, vai dar certo.

**Manoel Jose De Freitas Neto:** é complicado.

**Aurelio Saraiva:** Так.

**Manoel Jose De Freitas Neto:** Eh, então tem tem isso. Eh, tem algumas outras mudanças que eu tem ali que eu ainda não entendi também. Não sei se você entendeu daí, mas são são assim realmente mudanças sem o nosso são decisões sem a gente dar o crio dessa decisão, sabe?

**Daniel Gonçalves:** É, é um, é porque assim tá muito separado, né? Eu tô tentando juntar as coisas ali, mas eh eu vejo que produto produto e design eles estão criando estruturas do design system de experimento saber e tal. por conta própria, usando IA, né? Tipo, IA ela vai fazer de alguma forma, né? Tipo, eles vão entregar alguma coisa ali, mas talvez não é numa visão, uma arquitetura de referência do que a gente tá almejando ali e tal.

  
  

### **00:47:53**

  

**Daniel Gonçalves:** E eu acho que é esse que é o desalinhamento. Só

**Aurelio Saraiva:** Eh, Yeah. Acho que deveria seguir, deixar seguir um pouco separado, tá? Eu acho que a gente tinha que separar algumas coisas daqui do tipo o harness em si, né? Eh, na minha opinião, tá? Eh, isso é uma questão pra gente discutir, tá? Mas assim, eh, eu tentaria renomear o Harness, tá? Para alguma coisa voltado para downstream, sabe? develop tools ou develop harness develop coisas assim ou seja que pega pega um card, né, eh, em si, né, e ele vai até o final em termos de desenvolvimento, tá? Eh, e aí a gente ter um outro plugin voltado para upstream, né, que aí eu tenho discovery, eu tenho outras camadas ali assim de produto, design, coisas assim, né? Eh, e poderia estar um pouco mais separado, tá? Eh, talvez fique um pouco mais simples da gente separar esses do universo, porque assim, você dá, você entrega talvez nesse momento a parte de upstream eh paraa Carol,

**Manoel Jose De Freitas Neto:** Não,

  
  

### **00:49:02**

  

**Aurelio Saraiva:** pro Massou que ele assim, né? E depois a parte de outre cuida aqui do developmento, tá? Eh, a galera meio que consegue seguir de forma paralela, claro, tem descasamento em algumas coisas, né? Mas eh eu acho que vai ser difícil eh segurar esse tipo de coisa, tá?

**Manoel Jose De Freitas Neto:** então eu não eu concordo, velho. Eu c um negócio que eu tava falando pro pro Dani ali, que a minha que eu acho que o o Har deveria talvez até ali ser a linha de a a todo mundo poderia ter ele, mas esses esses plugins de de upscreen e tudo mais, ele podia ser só um um rapter para chamar esses outros plugins, sabe? E aí quem quisesse ter só o plugin poderia ter e quem não quisesse, quisesse ter só o R poderia chamar esses plugins também. ele tava como um gator ali, né? E aí daria certo, daria muito certo isso daí. Eu só não sei se a gente, como que tá funcionando essa separação, porque já tá tendo algumas discussões que a gente não tá participando, tudo bem e eu concordo que a gente não tem que participar mesmo, mas tá descasado com as decisões que a gente mesmo tava tomando em relação a a essa ideia, sabe?

  
  

### **00:50:34**

  

**Aurelio Saraiva:** Dá um exemplo.

**Manoel Jose De Freitas Neto:** O um exemplo de plugin, o plugin só pro só pro Discovery, que é foi o que mais me pegou ali. A gente criou um plugin específico de de upstream ali, tal, pá, só que já tá é o direito,

**Daniel Gonçalves:** Creator, né?

**Manoel Jose De Freitas Neto:** o nome, o nome tá horrível, você já tá mudando B. tipo outros clubes e eu não, pô. E aí já tem a gente, eu acho que se a gente não participa dessas decisões aí, acho que fica mais, acho que a gente descava muito, sabe? Para e para casar depois fica muito, fica muito ruim.

**Aurelio Saraiva:** É, concordo, mas eh eu acho que vai ser difícil, tá? na minha opinião, ainda é tá tá envolvido em tudo, tá? Eh, eu acho que máximo a gente eh pelo pelo menos ser informado, né, das coisas, né, e eu acho que esse o esforço de dar aí pelo menos ser informado do que tentar participar de todo, né?

**Manoel Jose De Freitas Neto:** Ah, não.

  
  

### **00:51:48**

  

**Aurelio Saraiva:** É,

**Manoel Jose De Freitas Neto:** P.

**Aurelio Saraiva:** mas eu eu concordo com você, tá? gera, gera problema. Mas assim, eu acho que eu acho que vai ser eh, cara, quase que inevitável, né? E assim, a galera vai criar um plugin de discover, depois vai criar outro plugin de sei lá, de design, né? Alat, tipo, coisas aleatórias, tá? E e é melhor talvez ter visibilidade nesse momento e casar depois, né, em algum ponto, né?

**Manoel Jose De Freitas Neto:** O, é is eu acho, eu concordo com eu acho que a gente tem que, é que nesse momento meio que tá, a gente tá muito, já estamos muito descasados, sabe? E aí eu acho que nesse eu acho que dá para eu pegar deix tá tocando forte o velador e o Karolinee o Mateus daqui a pouco chega com para tocar o mais coisas do velador. Dá para eu tomar essa frente aí de tentar casar as coisas junto com o Dani pra gente meio que que organizar os planos, sabe?

**Aurelio Saraiva:** Sim. Não faz sentido.

  
  

### **00:52:56**

  

**Daniel Gonçalves:** para ver se a gente conecta os pontos pelo menos em porque senão eles Sim, já tá acontecendo, eles criam uma parada muito muito maluca ali e depois até a gente conseguir conectar as coisas e vai ser meio meio trabalhoso assim que eles já estão pegando. por exemplo, eles estavam implementando ali também um fluxo de pegar dados,

**Manoel Jose De Freitas Neto:** Come M.

**Daniel Gonçalves:** basicamente o que o zelador já faz, tipo pegar sinais de uma aplicação no data do Dog, eh, ou no Mixpen ou em outras coisas. Aí, tipo, fazer uma triagem, criar o card, invocar o harness, e afins. Eh, que assim, tipo, eles conseguiram validar a ideia e depois eles agora eles querem quanto antes colocar isso no ar. Aí falou assim, não, mas aí para colocar no ar aí precisa ter uma uma arquitetura mais coerente, né? Alo. Não se um go horse ali igual eles estão fazendo.

**Aurelio Saraiva:** Sì.

**Manoel Jose De Freitas Neto:** É, não. E em paralelo a isso, eu eu acho que se eu consigo fazer mais alguns rosepen ali do rado.

  
  

### **00:54:15**

  

**Manoel Jose De Freitas Neto:** Eh, então, por exemplo, a gente o o Aleffdescobriu hoje ali que não tá gerando versão. Eu não sei se o Aleff,não sei, Al, se tu quiser tocar só isso daí, eu toco isso daí, eu toco esse bug aí, Ron. Eh, eu tô fazendo aí uma uma side de de tirar o catálogo dos slogin, né, e tudo mais, que já portei, já tem PR faz para backstage, depois vou te mandar e tá um negócio legalzinho direitinho. O tá um negocinho bonitinho. Então, todo mundo que tem acesso ao back, cria um plugin ali no backstage com renderizando todo o catálogo de plugin do do monorret que já tem ali. Depois eu mando, depois eu mando para vocês o o as imagens. Mandei pro Auré. E e aí eu acho e aí eu acho que dá para seguir desse jeito, velho. Que que vocês?

**Daniel Gonçalves:** Não, acho que funciona também.

  
  

### **00:55:24**

  

**Daniel Gonçalves:** É uma semana mais curta, né? Então, eh, claro que eu acho que a gente tem entregado recordes de evoluções aí, tipo, semana passada e tal, eh, num dia menos não sei se vai ser tão prejudicial pra gente, mas eu acho que tá uma estratégia boa.

**Manoel Jose De Freitas Neto:** Pô, e até tem algumas coisas ali que que eu tô vendo. Eu vi hoje já o no Claudiá ali uma uma inconsistência do do Harv, então acho que dá para pegar esse esse house kicking, sabe? Ó, o Pilip criou ali, usou, fez ali um negócio no, postou ali um um um na uma tradh do desktop. E aí ele falou lá como corrigir e dá pra gente começar e dá para eu corrigir essas coisas, sabe? Que ficou aparecendo e vem aparecer.

**Daniel Gonçalves:** Sim, é, esse tipo de coisa vai surgir mesmo. Bom, acho que temos mais um plano. Acho que eu até tinha criado um design document ali também. Depois eu queria que vocês dessem uma lida.

  
  

### **00:56:56**

  

**Daniel Gonçalves:** Vou retomar isso lá na trad que aí esse fluxo de contribuição do Harne, sabe? Eh, de outras pessoas, tipo, acho que a gente como factory, a gente é o ainda da do fluxo, mas dependendo da contribuição, eh, tipo, a gente tem um mecanismo ali que seja de alguma forma autônoma pro Harness receber contribuições da galera, a ideia chegar e de fato a gente implementar aquilo ali rápido, sabe? Eh,

**Manoel Jose De Freitas Neto:** e já tá tendo,

**Daniel Gonçalves:** eu escrevi até Угуm.

**Manoel Jose De Freitas Neto:** já tá tendo contribuição, tá? Já o Charley ele criou dois TS, mas não não aprovou. Já tá aprovado, mas ele não mejou foram dois TS que faz muito sentido. Só que teve um teve o Ken ali de Collections que ele criou uma ISU e tá esperando. Então acho que naturalmente vai ter esse tipo, vai ter esses dois tipos de pessoas. Uma que vai lá resolver o problema e vai abrir o PR de show,

  
  

### **00:57:58**

  

**Daniel Gonçalves:** Угу.

**Manoel Jose De Freitas Neto:** bola pra frente e outra que vai abrir a ISO e vai esperar alguém, sabe?

**Aleff Alves Porto:** É, eu penso aqui se, pô, tipo, o processo hoje a gente tem as ADRs, né? a gente abre um per de ADR e comenta nas ADRs e faz a decisão nas ADRs. A gente pode pensar nisso como issos e a gente abre uma isso e aí todo mundo que for participar comenta lá e tal e pode ser que depois mande até pro zelador. Não sei se o zelador tem essa inteligência de pegar comentários de iss e ele vai entender o que foi decidido ali e vai gerar um PR. Tipo,

**Manoel Jose De Freitas Neto:** Ele Tem, né? Já era o o zelador pega iso inteira.

**Aurelio Saraiva:** Pega, pega inteira.

**Aleff Alves Porto:** é, se a decisão ali alguém abrir coisas que a gente não queira, vai fechar isso e pronto. Eu acho que tem que ter só um eh quem vai poder jogar a label lá que vai chamar o zelador, tipo, alguma trava desse tipo, não sei.

  
  

### **00:59:10**

  

**Aurelio Saraiva:** É, você não tem como controlar, tá?

**Aleff Alves Porto:** Uhum.

**Aurelio Saraiva:** Eh, o que vocês podem controlar é só o code review do PR, tá? aprovação.

**Aleff Alves Porto:** Так.

**Aurelio Saraiva:** O que vocês podem fazer é é lá, por exemplo, o plugin do hard dentro do mono né, vocês colocam lá no codeer, né, que vocês são desse dessa aprovação, né, mesmo ele sendo um tier 3, tá, que teoricamente abriria a mão no coder, ele passaria a ter code aler nesse caso, tá?

**Aleff Alves Porto:** Entendi.

**Manoel Jose De Freitas Neto:** Mas já tá lá,

**Aleff Alves Porto:** Sì.

**Manoel Jose De Freitas Neto:** tá? Já tá desse jeito,

**Aurelio Saraiva:** Já tá.

**Manoel Jose De Freitas Neto:** ó.

**Aurelio Saraiva:** Ah, tá.

**Manoel Jose De Freitas Neto:** Para quem pode elegiar e rar especficamente somos nós.

**Aurelio Saraiva:** Então, mesmo que a pessoa chame ali, tá, o zelador, tá? É bem difícil, tá? Mas eu não preocuparia tanto com isso aí, não, tá? O dia que a gente vê as pessoas usando é tag do zelador, arbitrariamente para tentar fazer executar coisas assim.

  
  

### **00:59:58**

  

**Aurelio Saraiva:** Esse aí é consegui um grau de sucesso aí, tá? Aí a gente tem outro problema que é gerenciar uso, né?

**Aleff Alves Porto:** Boa.

**Aurelio Saraiva:** Então, essa pessoa usou, deixa ela usar.

**Daniel Gonçalves:** Concordo. Menos flexão, mas beleza, pessoal. Acho que de planning seria isso aí. Aí, Manu, eu marquei um papo hoje à tarde, não sei se você vai poder, eh, eu, você e o Raul, eh, porque aí, tipo, eles estão também, né, nesse go horse de criar um fluxo de experimento AB. Só eu acho que talvez ele até te pingou semana passada, Aurélio Raul para entender algum PR eh ali de Mix Penel,

**Aurelio Saraiva:** Uhum.

**Daniel Gonçalves:** de Fit Flag e afins.

**Aurelio Saraiva:** Ah, eu respondi ele aqui já.

**Daniel Gonçalves:** Eu não sei se é

**Aurelio Saraiva:** É, ele tava perguntando sobre mixpion lá e também sobre o flagm, que h um tempo atrás eu tinha barrado a usar mixpen como testa B, né?

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** Eh, só que isso foi um ano e pouco atrás, a gente não tava nem usando B ainda no processo, né?

  
  

### **01:01:13**

  

**Aurelio Saraiva:** Ou seja, teoricamente o FMI seria ainda a melhor opção para fazer teste AB, né? O problema é que eh hoje, né, Flexmit não oferece API decente, não oferece MCP, né, e aí de certa forma acaba dificultando um monte, né? Então eu eu falei com ele lá para ele, cara, segue o aí com Mixpen tá como teste, já que tem os MCP todo, né? Eh, mas ainda em projetos isolados, tá? coleta os resultados, valida se tudo funciona, né? E uma vez é tudo validado, né? A gente depois conversa para decidir que a gente muda do flagmit pro mixpen e não fica com dois, né?

**Daniel Gonçalves:** Sim.

**Aurelio Saraiva:** O que eu comentei com ele é para não pulverizar o uso do do mixpenion, né? Em projetos, né? Enquanto a gente não tiver uma decisão clara ainda, né? Mas eh que poderia seguir usando pra gente pra gente validar, né?

**Daniel Gonçalves:** Sim. Aí esse papo tarde seria para pra gente desenhar uma solução junto com ele, Manu. Tipo, que ele tá tem um fluxo ali que eles querem experimentar e tal, só que eu acho que aí é esse ponto, né?

  
  

### **01:02:22**

  

**Daniel Gonçalves:** Vale um crio da gente factory, engenharia ali para entender pelo menos um fluxo mínimo viável ali para aquilo funcionar sem muitas cacas sendo acontecendo.

**Manoel Jose De Freitas Neto:** Não, fechado. Fechado. Acho que que tá tá bem tranquilo.

**Daniel Gonçalves:** Beleza, acho que é isso então pessoal, valeu aí pelo tempo. F.

**Manoel Jose De Freitas Neto:** Depois, ô Daniqueria te chamar. É que eu preciso muito trocar este menino aqui, mas eu teria que chamado Dani para tem três, acho que é três ou quatro histórias ali no nosso backlog faz sentido mais a gente ter, mas também não é de código. Então acho que só dar uma olhadinha ali para ver se faz sentido. Aí depois não pode fazer fincar pra gente ver se se faz sentido a gente continuar

**Daniel Gonçalves:** Uhum.

**Manoel Jose De Freitas Neto:** com elas ou a gente matar ela, tá?

**Daniel Gonçalves:** Ah, boa. Beleza, combinado.

**Manoel Jose De Freitas Neto:** E é isso aí.

**Aurelio Saraiva:** Alô, gente.

**Daniel Gonçalves:** Valeu,

**Aleff Alves Porto:** Bom dia,

  
  

### **A transcrição foi encerrada após 01:03:42**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr