# **ð Observações**  

 ago. 11, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MTFUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?usp=drive_web&tab=t.ikkxcntmcaw5) 

  
  

### **Resumo**

Reunião abordou atualizações de SDK, integração de sistemas via orquestração e planejamento estratégico de desenvolvimento mobile.  
  
**Atualizações de SDK e integração**  
Equipe discutiu o status operacional do Unico transacional e a implementação de novos SDKs. Decidiu-se resolver ambiguidades no módulo de contratos utilizando face match para garantir precisão nos dados.  
  
**Estratégia de integração e ferramentas**  
Time definiu criar um novo épico para organizar a integração de Trust com Verify AI. Ferramenta automatizada de pull requests foi implementada com necessidade de revisão manual constante.  
  
**Planejamento mobile e interface**  
Definido manter layouts atuais antes da migração para Lemon Pie em conjunto com futuras atualizações mobile. Fluxos de biometria e telas nativas seguem em alinhamento técnico e validação.

  
  

### **Próximas etapas**

  - \[Luiz\] Validar telas: Verificar as modificações de telas propostas pela Erika no Prodtech e assegurar que estejam alinhadas ao Figma.
  - \[Gustavo Akira Uekita\] Alinhar capacidade mobile: Conversar com o time mobile para separar capacidade de atendimento para suporte em verificações de pull requests, especificamente para o mobile BFF e facial biométrico.
  - \[Thiago Lobo da Silva\] Finalizar visualização processo: Finalizar a visualização visual do processo de orquestração com o Akira e o Luiz para definir as tarefas necessárias para o início do desenvolvimento.
  - \[Thiago Lobo da Silva\] Comunicar decisões: Enviar o resumo das decisões tomadas na reunião de Spike no grupo do Prodtech.
  - \[Henrique Luiz Sousa\] Confirmar prontidão endpoints: Confirmar se o estado da biometria e documentoscopia para a entrega dos endpoints está pronto.
  - \[Henrique Luiz Sousa\] Alinhar migração Lemon Pie: Iniciar alinhamento com o time de mobile sobre a transição da experiência nativa para o Lemon Pie.

  
  

### **Detalhes**

  - **Atualizações do Unico e Contexto Tecnológico**: A reunião iniciou com Gustavo Akira Uekita informando ter enviado uma mensagem para a equipe do Unico, sem resposta até o momento. Foi feito um elogio às telas desenvolvidas por Erika Miwa Takahama para o fluxo de cópia, integradas ao Prodtech único transacional, apesar de um pequeno atraso em relação ao cronograma inicial ([00:00:06](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.xmlutmqmzbzw)). Além disso, houve uma breve discussão sobre modelos de linguagem recentes com 10 trilhões de parâmetros, contrastando a facilidade atual com a experiência anterior de desenvolvimento com Watson Assistant ([00:03:32](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.gmer86b532id)).
  - **Integração de SDK e Testes em Produção**: Gustavo Akira Uekita comunicou o envio de solicitações por novos SDKs ao Unico e contatos com a equipe de Driver para discutir testes em produção. Henrique Luiz Sousa pontuou que o fluxo atual inviabiliza testes diretos sem uma estrutura adequada. Sobre o status do Unico transacional, Gustavo Akira Uekita confirmou que o serviço está operacional e discutiu-se a inclusão do Unico Serpro, concluindo-se que sua ausência não causaria impactos negativos ([00:05:17](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.806jvo3h94re)).
  - **Resolução de Problemas no Módulo de Contracts**: Gustavo Akira Uekita auxiliou Samuel a solucionar questões relacionadas ao módulo de "contracts" e ao reaproveitamento de documentoscopias em fluxos de benefícios ([00:06:18](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.vl9t467v5ny0)). O problema decorria de uma inferência ineficiente pelo ID externo, causando ambiguidades. A solução acordada foi realizar a pesquisa pelo "face match", permitindo o acesso direto aos documentos e à biometria sem a necessidade de inferências adicionais, garantindo maior precisão ([00:07:29](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.pnyf9l640u9r)). Ficou estabelecido que, caso haja mudanças na resposta do sistema, o time será notificado antecipadamente ([00:09:12](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.4j5ri293ja73)).
  - **Estratégia para o Driver da Certa e Política de Trust**: O time aguarda retorno sobre a necessidade de adicionar novos campos no Driver da Certa; na ausência de resposta, os testes serão conduzidos via política em ambiente de staging. Sobre a integração com "Trust", discutiu-se a falta de um ID de projeto para a política de Verify AI, que opera com um "mock" ([00:09:12](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.4j5ri293ja73)). Henrique Luiz Sousa esclareceu que, embora a biometria e documentoscopia estejam prontas, é necessário criar um novo épico para organizar a integração, visto que não se trata apenas de um segundo fornecedor ([00:10:35](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.hcjrst1dkw8v)).
  - **Progresso do Planejamento e Tarefas**: Gustavo Akira Uekita confirmou a criação das tarefas do aplicativo Unico no quadro de gestão, vinculadas ao épico de SDA Unico. Luís finalizou os testes do Serasa, estando em validação em staging, e revisará as modificações de tela propostas por Erika Miwa Takahama ([00:11:42](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.3mtsgcou44aw)). Thiago Lobo da Silva detalhou que o "Spike" realizado não foi concluído, mas houve progresso, e uma reunião foi agendada para o final do dia com Gustavo Akira Uekita e Luís para finalizar o planejamento e iniciar as tarefas ([00:12:47](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.ovic8cp6vcw2)).
  - **Implementação de Bot para Gerenciamento de Pull Requests**: Gustavo Akira Uekita apresentou um novo bot ativado em "Trust" para a criação e monitoramento de Pull Requests ([00:14:16](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.qg4409do0eve)). O bot identifica padrões, cria ocorrências e fornece análises de retorno de investimento, mas a equipe deve revisar manualmente as sugestões, dado que o bot infere padrões que nem sempre se aplicam a todos os contextos técnicos, como a necessidade de mascarar dados em eventos do CAFC ou ajustes em criptografia ([00:15:04](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.4oe2zw8hh0i9)).
  - **Ajustes de Interface e Orquestração**: Erika Miwa Takahama apresentou alterações de tela e discutiu o posicionamento do componente "stepper" na nova esteira de orquestração ([00:17:15](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.fetax0r2fcix)). Gustavo Akira Uekita esclareceu que a orquestração não oferece controle direto sobre a exibição desse componente ([00:18:13](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.ouhd4ed7vctq)). A equipe também alinhou a necessidade de revisar o fluxo mobile de biometria, visando corrigir inconsistências documentadas anteriormente ([00:18:59](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.ouh6sqjju4ax)).
  - **Experiência Mobile Nativa e SDKs**: Foi discutida a implementação do SDK nativo do Unico no aplicativo ([00:20:06](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.d00ma9nupmai)). A equipe esclareceu que a experiência nativa, utilizada em recuperação de conta e "top-up", possui configurações distintas da visualização web, exigindo implementações separadas ([00:20:59](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.nxoyuog7vz8q)). Gustavo Akira Uekita e Henrique Luiz Sousa descreveram que o fluxo de "top-up" envolve uma simulação, seguida de biometria e mesa de análise ([00:22:40](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.ys4v5nsk4ltu)).
  - **Documentação, Figma e Futura Migração**: A equipe debateu a disponibilidade de fluxos e documentação (Figma) para as telas nativas, observando que algumas soluções foram construídas adaptando componentes legados ([00:23:37](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.ho3zj9j3i1vf)). Quanto à migração para "Lemon Pie", Henrique Luiz Sousa sugeriu manter o layout atual, integrar o SDK e realizar a migração posteriormente, em conjunto com outras iniciativas mobile, como a atualização do SDK do Serasa para a versão unificada, plano que será alinhado com o time de mobile ([00:25:12](https://docs.google.com/document/d/1QySMtJsg1zGnBQujbIHG9VV1qckPrVwlHjcJrjxf2kY/edit?ouid=108913238464406425154#heading=h.8138bnqig304)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Dn-iT_G1R2XeJ3_trYUTDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 11, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:06**

  

**Thiago Lobo da Silva:** Así.

**Gustavo Akira Uekita:** Fala tchau.

**Thiago Lobo da Silva:** E aí, beleza?

**Gustavo Akira Uekita:** Beleza.

**Thiago Lobo da Silva:** Eu

**Gustavo Akira Uekita:** Mandei mensagem para Único. O único não me respondeu.

**Thiago Lobo da Silva:** vi.

**Gustavo Akira Uekita:** Ignorado com sucesso. Porque eu até marquei a pessoa certa já cá para dar certeza que a pessoa vai ver, né? Achei legal as telas que a Erika e o que fizeram para fizeram para copia dar certo, né? As as alterações que eles fizeram. Ficou bem legal. Eles colocaram lá no Prodtech único transacional para tr agora,

**Thiago Lobo da Silva:** Угу.

**Gustavo Akira Uekita:** né? Dia 108 que a gente tinha com era para ser ontem, eu acho, mas aí deixamos um dia passar, mas nada demais.

**Thiago Lobo da Silva:** О. Так.

**Gustavo Akira Uekita:** Ah, eu vi que você marcou o, como se fala, o

**Thiago Lobo da Silva:** Uhum.

**Gustavo Akira Uekita:** refinite,

**Thiago Lobo da Silva:** Se for um horário ruim, só falar.

**Gustavo Akira Uekita:** tá ótimo.

**Thiago Lobo da Silva:** É isso é verdade.

  
  

### **00:03:32**

  

**Thiago Lobo da Silva:** Aí não dá,

**Gustavo Akira Uekita:** Aí não

**Thiago Lobo da Silva:** né?

**Gustavo Akira Uekita:** dá. Você viu que você ouviu os rumores da Bite Dance?

**Thiago Lobo da Silva:** Então, ah, eu vi uma matéria, ah, do novo modelo, né?

**Gustavo Akira Uekita:** Hã,

**Thiago Lobo da Silva:** 10 trilhões de

**Gustavo Akira Uekita:** eu olhei assim,

**Thiago Lobo da Silva:** parâmetros.

**Gustavo Akira Uekita:** 10 trilhões de parâmetros. Antigamente a gente pegar, antigamente quando a gente falava de era eu, era nós fazendo eh comparação de parâmetro, vendo quais os melhores parâmetros para colocar hoje em dia. Taca tudo que tiver disponível de parâmetro e

**Thiago Lobo da Silva:** Cara,

**Gustavo Akira Uekita:** coloca.

**Thiago Lobo da Silva:** eu trabalhei quase 4 anos com o Watson Assistant, que era a única IA que o Watson no geral,

**Gustavo Akira Uekita:** Hum.

**Thiago Lobo da Silva:** né, ele era bem diferente, cara. Era o mundo antes da Llm era engraçado. Oi, Henrique. Beleza?

**Gustavo Akira Uekita:** Vai,

**Henrique Luiz Sousa:** E aí,

**Gustavo Akira Uekita:** beleza.

  
  

### **00:05:17**

  

**Henrique Luiz Sousa:** bom dia,

**Gustavo Akira Uekita:** Eu

**Thiago Lobo da Silva:** Um bom dia,

**Henrique Luiz Sousa:** Угуm.

**Thiago Lobo da Silva:** Ja.

**Gustavo Akira Uekita:** mandei mensagem lá para Único, tá, Henrique? Em relação às STK aqui os novos que a gente precisa. Eh, também mandei uma mensagem pra Bruna lá na no canal de Driver, tá certo? fazendo algumas perguntas,

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** que senão ela quer fazer um teste em produção. Eu tô tipo e precisa ser uma lap. Eu tô assim, tá bom?

**Henrique Luiz Sousa:** Cara, não faz, não tem como, não tem ninguém passando por esse fluxo.

**Gustavo Akira Uekita:** eh Eu falei assim, ó, só se vocês quiserem ligar direto aí, beleza? Tá,

**Henrique Luiz Sousa:** Sim,

**Gustavo Akira Uekita:** se for para ligar direto, eu ligo agora assim,

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** ó, 10% e vamos.

**Henrique Luiz Sousa:** Ô, Akira, a você sabe se o Luiz já voltou?

**Gustavo Akira Uekita:** Vai lá.

**Henrique Luiz Sousa:** O único transacional voltou,

**Gustavo Akira Uekita:** Sim, ele voltou.

**Henrique Luiz Sousa:** né?

  
  

### **00:06:18**

  

**Henrique Luiz Sousa:** Ah,

**Gustavo Akira Uekita:** Aham.

**Henrique Luiz Sousa:** beleza.

**Gustavo Akira Uekita:** Tava conversando comigo hoje de manhã,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** perguntando sobre esses pontos. Ele até perguntou se era para colocar o único serpro.

**Henrique Luiz Sousa:** Tá.

**Gustavo Akira Uekita:** Eu falei: "Ah, se for por segurança, beleza, mas não vai causar impacto nenhum se não tiver também.

**Henrique Luiz Sousa:** Ah, beleza. Só eu nem eu vi a mensagem da Bruna, mas acabei nem

**Gustavo Akira Uekita:** sendo bem sincero, tem tanta mensagem às vezes que às vezes perde às vezes.

**Henrique Luiz Sousa:** respondendo.

**Gustavo Akira Uekita:** Mas falando de problemas, hoje de manhã eu tava ajudando o Samuel também em relação a problemas com contracts, eu acho. contribut é contra que eles est que eles estavam

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** pegando até um fluxo que de benefícios que eles reutilizam documentoscopias, né, antigas.

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** Então quando o aí o Samuel tava falando assim que eles pesquisam pelo externo ID in document injection, não faz sentido porque quando você vai pegar essas reaproveitamentos, né, são externoides diferentes. Aí,

  
  

### **00:07:29**

  

**Henrique Luiz Sousa:** Угуm.

**Gustavo Akira Uekita:** aí eu falei para ele pesquisar o External ID pelo FaceM para parar de inferir o que o documento que a gente tá pegando e pegar diretor documento do do facem match em si. Aí não tem esse perigo de,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** ah, tá em outro externo ID, tá nesse external ID, não.

**Henrique Luiz Sousa:** Mas tem que tá tem um tem um caso que tem que tá no em outro externoid mesmo.

**Gustavo Akira Uekita:** Exato.

**Henrique Luiz Sousa:** É ele, mas eu não entendo o problema.

**Gustavo Akira Uekita:** Por isso mesmo.

**Henrique Luiz Sousa:** Ele tá, tem uma parte que ele tá inferindo. Ah,

**Gustavo Akira Uekita:** Isso tem uma parte de contracts que infere que aquele da externo ID

**Henrique Luiz Sousa:** porque Hum,

**Gustavo Akira Uekita:** é para todos os documentos junto com biometria, tudo certinho.

**Henrique Luiz Sousa:** hum. Entendi, entendi, entendi.

**Gustavo Akira Uekita:** Aí eu falei para ele, ó,

**Henrique Luiz Sousa:** Tá,

**Gustavo Akira Uekita:** pega esse external ID aqui e vai na facem. O facem match já vai ter os todos os documentos que você vai precisar junto com a

**Henrique Luiz Sousa:** boa.

  
  

### **00:08:19**

  

**Henrique Luiz Sousa:** Uhum. Já vai ter a referência para eles,

**Gustavo Akira Uekita:** biometria.

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** Exato.

**Henrique Luiz Sousa:** Show, show.

**Gustavo Akira Uekita:** Aí você não tem que inferir nada. Você não infere se foi documento Y,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Z, você tá lá os documentos que a gente usou junto com a selfie.

**Henrique Luiz Sousa:** Uhum. Ah,

**Gustavo Akira Uekita:** Não tem perigo.

**Henrique Luiz Sousa:** o encontrax ele tá inferindo pela lap que chega lá para eles, né?

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** Putz. É, é, foi, o, é o efeito colateral da, do reaproveitamento de documento que a gente adicionou em,

**Gustavo Akira Uekita:** Sì.

**Henrique Luiz Sousa:** que foi adicionado em benefícios e adicionamos no facem match e não não foi pros outros,

**Gustavo Akira Uekita:** Exato.

**Henrique Luiz Sousa:** que é é quem nem deveria ter esse conhecimento aí. Yeah.

**Gustavo Akira Uekita:** Exato. Eh, aí, aí eu falei assim, ó, mantém isso em face agora que você não vai ter que inferir mais nada. Qualquer mudança desse lado aqui não vai interferir mais.

  
  

### **00:09:12**

  

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** E se acontecer de um dia a gente mudar a resposta,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** a gente conversa com vocês antes. Vai mudar a resposta vai ser difícil. Eh,

**Henrique Luiz Sousa:** Bo

**Gustavo Akira Uekita:** as únicas coisas agora que preocupa, entre aspas, é a questão da da própria driver d certo, que eu ainda não entendi se vai ter novos campos, se eles querem adicionar novos campos, se eles não querem adicionar novos campos. Eu tô assim, tá bom? Tô esperando eles responderem lá. E se não tiver, beleza. Eu só a gente pode testar isso em stagem via a própria política.

**Henrique Luiz Sousa:** Угуm.

**Gustavo Akira Uekita:** Se dava para testar com o driver da certo da outro driver da Fifi não não vejo problemas porque a gente não possa testar com o driver da te docopia. E vocês sabem, Henrique, uma pergunta mais ampla.

**Henrique Luiz Sousa:** Hum. Fala

**Gustavo Akira Uekita:** Você sabe por se a gente já tem um P ID pra gente usar dentro

**Henrique Luiz Sousa:** aí.

**Gustavo Akira Uekita:** de de Trust? Porque assim, ainda a gente tá com o moque de docum de de verify AI, da política de verify AI,

  
  

### **00:10:35**

  

**Henrique Luiz Sousa:** Aham.

**Gustavo Akira Uekita:** que a gente assim, eu não lembro de ficar assim para sempre, mas não

**Henrique Luiz Sousa:** Não,

**Gustavo Akira Uekita:** gostaria.

**Henrique Luiz Sousa:** eles fizeram a separação de de biometria, documentoscopia, a de verify, cara, eu não tenho certeza ainda se tá pronto, eu vou confirmar. Mas a de biometria e documentoscopia para aquela entrega que a gente fez do dos dos end points, elas já estão prontas. Então nós já poderíamos fazer a integração com a

**Gustavo Akira Uekita:** Vale a gente.

**Henrique Luiz Sousa:** política e fazer alguns testes nela,

**Gustavo Akira Uekita:** Uhum. É,

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** a gente pode fazer sim. Eu acho que na verdade a gente precisa criar as tarefas para isso,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** que atualmente a gente não tem nenhum épico para atrelar a isso. Exatamente.

**Henrique Luiz Sousa:** Так.

**Gustavo Akira Uekita:** Que não é uma adição de não é um não é uma questão de adição de segundo fornecedor, por exemplo, certo? E também não é e não teria nada em biometria pra gente colocar mesmo,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** porque senão ia ser alguma coisa relacionada a

  
  

### **00:11:42**

  

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** único.

**Henrique Luiz Sousa:** eu acho que a gente tem uma iniciativa já separada. Falta só abrir o épico mesmo.

**Gustavo Akira Uekita:** Uhum. Boa. Vou vamos começar dele, pessoal. O Luís falou que não vai dar para ele.

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** participar daily de

**Thiago Lobo da Silva:** Posso compartilhar aqui hoje?

**Henrique Luiz Sousa:** Beleza.

**Gustavo Akira Uekita:** hoje.

**Thiago Lobo da Silva:** Bora lá. O Luís não vai conseguir vir,

**Gustavo Akira Uekita:** Não,

**Thiago Lobo da Silva:** né?

**Gustavo Akira Uekita:** mas ele falou que ele finalizou todos os tests da certa e ele tá fazendo a validação stage.

**Thiago Lobo da Silva:** Boa.

**Gustavo Akira Uekita:** Agora vou falar para ele ver também as modificações que a

**Thiago Lobo da Silva:** Beleza.

**Gustavo Akira Uekita:** Érica propôs lá no lá no prodtec paraas telas. E aí para já sair tudo certinho como Figma.

**Thiago Lobo da Silva:** Boa. Beleza.

**Gustavo Akira Uekita:** Da minha parte eu já criei as tarefas, né? Estão todas as tarefas do da UNICO app agora no board já atreladas ao pico de SDA único.

  
  

### **00:12:47**

  

**Gustavo Akira Uekita:** Eu também já tô já pedi pro time da Único criar as SDQ a partir dos nossos bundle ids e do application ID. Com isso, a gente vai ter todas as coisas pra gente finalizar até o nosso desenvolvimento. Vou conversar com pessoal de mobile também para separar um capacity para ajudarem a gente em alguns algumas verificações de PR, porque vai precisar em algum ou outro, por exemplo, do mobile BFF, no mobile facial biométrico, você vai precisar. Eh, conversei com o time de fraude para eles verificarem o que eles realmente querem no driver da certa e também estou também ajudei o Samuel com a questão de contracts. Mas é

**Thiago Lobo da Silva:** Boa. Do meu lado, ontem a gente teve o Spike, né?

**Gustavo Akira Uekita:** isso.

**Thiago Lobo da Silva:** Não foi finalizado, mas teve bons pontos. Eh, foquei aqui no que a gente conversou e principalmente ter uma visualização ã visual, né? Desculpa a redundância, mas do processo e marquei umamento essa para hoje. Acho que o Henrique tava bem ocupado da agenda dele, mas para não segurar muito, eu marquei para hoje hoje no final do dia e aí o Akira e o Luiz participam e a gente busca finalizar para amanhã ter as tarefas e eu poder iniciar já.

  
  

### **00:14:16**

  

**Thiago Lobo da Silva:** Mas aí a gente até pode gravar, Henrique, eu trazer os pontos principais depois no ProTEC para você analisar,

**Henrique Luiz Sousa:** Boa.

**Thiago Lobo da Silva:** tá?

**Henrique Luiz Sousa:** Não, beleza. Eh, se puder ativar as transcrições já é já é o suficiente para eu pegar o contexto. A, aí eu tava revendo a de ontem,

**Thiago Lobo da Silva:** Beleza.

**Henrique Luiz Sousa:** faltou a transcrição, né? A gente esqueceu,

**Thiago Lobo da Silva:** Ah, beleza. Mas aí eu mando mando um resumão lá no grupo protec também das decisões

**Henrique Luiz Sousa:** mas não esqueceu.

**Thiago Lobo da Silva:** tomadas. Beleza.

**Henrique Luiz Sousa:** Beleza,

**Thiago Lobo da Silva:** Eh, acho que no mais tem esse cara. É, no mais é isso. Acho que o Aurélio abriu uns PR lá em Trust, né?

**Gustavo Akira Uekita:** Eh,

**Henrique Luiz Sousa:** enfim.

**Gustavo Akira Uekita:** na verdade o que que acontece, pessoal? Hã, ontem a gente acionou o novo bote de criação de PRs e dentro de Trust, né? A gente habilitou ele.

**Thiago Lobo da Silva:** M.

  
  

### **00:15:04**

  

**Gustavo Akira Uekita:** Foi um PR até do Luiz que teve que passar por causa que a gente tava meio que fora do padrão que o bote esperava. Isso criou algumas alguns PRs em Trust, alguns PRs ele me marcou para fazer avaliação, porque aparentemente ele pega pelo número de PRs dentro daquele contexto. Então ele pega o número de PR daquele contexto,

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** vê a pessoa que tem mais PRs e a marca lá. Por exemplo, tem alguns que marcou eu, tem alguns que marcou o Gabriel. Eh, falando dos PRs gerais, tem alguns PRs bem estranhos que não dá para passar por causa de algumas inseguranças que a gente tem

**Thiago Lobo da Silva:** Угуm.

**Gustavo Akira Uekita:** que tem que verificar, por exemplo, a questão de ah mascarar dados de em eventos do CAFC. Não dá pra gente fazer isso sem sem verificar os consumers, os consumidores dos nossos dos eventos, se eles dependem de algum campo ou não. Ah, outra coisa, verificar que verificar o encrypted, né, se ia fazer um um tempo maior de espera. Isso vai alimentando alguns algumas verificações que a gente tem que fazer. No geral, o bote é bom.

  
  

### **00:16:16**

  

**Gustavo Akira Uekita:** ele verificou algumas alguns pontos, alguns gaps que a gente tinha realmente em alguns em algumas funções, mas tem muita coisa que ele tá fazendo que ele tá inferindo o padrão. Então é bom a gente dar uma certa atenção e um certo e um certo viés técnico para analisar esses

**Thiago Lobo da Silva:** Não, boa não.

**Gustavo Akira Uekita:** PRs.

**Thiago Lobo da Silva:** Show de bola.

**Gustavo Akira Uekita:** Mas o bate em ser é muito bom,

**Thiago Lobo da Silva:** Legal.

**Gustavo Akira Uekita:** sendo bem sincero, ele identifica issos muito fácil, ele cria isso, ele tera sobre as próprias sobre as próprias decisões.

**Thiago Lobo da Silva:** Nossa, agora que eu vi,

**Gustavo Akira Uekita:** Ele ele tem,

**Thiago Lobo da Silva:** teve bastante criados aqui, né? Nossa senhora.

**Gustavo Akira Uekita:** eu acho que tem 20 e pouco.

**Thiago Lobo da Silva:** 34.

**Gustavo Akira Uekita:** Nossa senhora, da última vez eu tinha era 30, era 20. Eh, mas ele vai criando as issos,

**Henrique Luiz Sousa:** Não pode estar trabalhando ainda.

**Gustavo Akira Uekita:** nossa senhora. Mas assim, é muito bom por causa que ele chama outro agente para fazer as verificações do PR. H, ele já deixa o RO,

  
  

### **00:17:15**

  

**Thiago Lobo da Silva:** Sim.

**Gustavo Akira Uekita:** ou seja, ele já deixa o retorno de investimento sobre cada interação. Então, a gente consegue verificar quanto gastou o bote. A única questão é, a gente vai ter que fazer tirar um tempo para verificar cada PR, para verificar cada impacto e para você ter certeza que não gere nenhum tipo de impecílio esses SPS.

**Thiago Lobo da Silva:** Uhum. Não, legal. Bem interessante mesmo.

**Gustavo Akira Uekita:** Eric

**Erika Miwa Takahama:** Bom dia.

**Henrique Luiz Sousa:** Bom,

**Erika Miwa Takahama:** Vocês já finalizaram o dele?

**Henrique Luiz Sousa:** dia.

**Gustavo Akira Uekita:** praticamente,

**Henrique Luiz Sousa:** Sim.

**Gustavo Akira Uekita:** mas achei muito legal os as telas.

**Erika Miwa Takahama:** A eh,

**Henrique Luiz Sousa:** tinha algum ponto

**Erika Miwa Takahama:** eu só ia comentar tá sobre o a as telinhas que eu mandei lá no no canal de trust que eu tava devendo

**Gustavo Akira Uekita:** Eu

**Henrique Luiz Sousa:** Угуm.

**Erika Miwa Takahama:** para vocês, né, de adicionar. Então tinha algumas alterações lá, mas o Luiz não tá aqui, né? Ele que tava puxando essa tescre.

**Gustavo Akira Uekita:** falei para ele dar uma

  
  

### **00:18:13**

  

**Erika Miwa Takahama:** Tá beleza? Boa.

**Gustavo Akira Uekita:** olhada.

**Erika Miwa Takahama:** Eh, só para lembrar disso mesmo, eh, para ver se tem algum ponto, algum problema, que aí acho que a gente fecha isso. Eh, eu só tô verificando um ponto que eu reparei agora,

**Gustavo Akira Uekita:** Uhum.

**Erika Miwa Takahama:** que o stepper, que é aquele que é próprio da orquestração, né, da esteira nova, eh, eu não sei se ela deveria estar aparecendo no início ou no fim,

**Gustavo Akira Uekita:** M.

**Erika Miwa Takahama:** ou se ela deveria aparecer durante todo o componente. Aí eu tô validando isso com Raul, o designer de lá. Eh, não acho que impacta tanto a gente. Não sei se a gente tem que adicionar esse stepper em todas as telas assim ou já vai automaticamente por orquestração. Vocês sabem,

**Gustavo Akira Uekita:** Eh, orquestração, a gente não tem controles,

**Erika Miwa Takahama:** tá? Então,

**Gustavo Akira Uekita:** tecnicamente a gente não deveria ter controles sobre aparecer ou não o

**Erika Miwa Takahama:** tá, então perfeito.

**Gustavo Akira Uekita:** step,

**Erika Miwa Takahama:** Então, nem vai ser com a gente, não é?

  
  

### **00:18:59**

  

**Erika Miwa Takahama:** Eh, eu resolvo aqui com

**Gustavo Akira Uekita:** a não ser que tem algumaum alguma configuração que a gente tem que fazer internamente,

**Erika Miwa Takahama:** ele.

**Gustavo Akira Uekita:** a gente pode até, eu posso até checar, mas eu acredito que não tem.

**Erika Miwa Takahama:** Tranquilo. Mas era

**Gustavo Akira Uekita:** Um ponto interessante pra gente fazer no futuro é rever as telas do mobile,

**Erika Miwa Takahama:** isso.

**Gustavo Akira Uekita:** do fluxo mobile de biometria,

**Erika Miwa Takahama:** meu sonho.

**Gustavo Akira Uekita:** que tecnicamente são telas são telas nossas e que a gente pode fazer as modificações.

**Erika Miwa Takahama:** Eh, é o, eu vou eh rever aquele documento que a Rafa tinha criado com algumas inconsistências que a gente tava tendo na nossa experiência. Eu lembro que documentoscopia tinha algumas. Eh,

**Henrique Luiz Sousa:** Uhum.

**Erika Miwa Takahama:** talvez seja um bom ponto para puxar também.

**Henrique Luiz Sousa:** Eh, ô, ô, Érica,

**Erika Miwa Takahama:** Yeah.

**Henrique Luiz Sousa:** a gente tá eh fechou agora, né, o refinamento do do da entrega da Único na experiência Mobile, né? E se você conseguisse dar uma olhada na tela também, acho que seria um um quick win para nós, que a gente já pode até adicionar lá e ajustar o que vai mexer, né?

  
  

### **00:20:06**

  

**Henrique Luiz Sousa:** a gente já vai adicionar a Único lá também como segundo

**Erika Miwa Takahama:** Mas único

**Henrique Luiz Sousa:** fornecedor.

**Erika Miwa Takahama:** único biometria,

**Henrique Luiz Sousa:** É,

**Gustavo Akira Uekita:** Sì.

**Henrique Luiz Sousa:** é,

**Erika Miwa Takahama:** mas isso já não

**Henrique Luiz Sousa:** estamos eh que a gente tem web e mobile,

**Erika Miwa Takahama:** tava.

**Henrique Luiz Sousa:** né? O web já tá. Mobile só tem o Serasa.

**Erika Miwa Takahama:** Ah, tá.

**Henrique Luiz Sousa:** Aí a gente vai adicionar esse DK deles lá para ter os dois fornecedores também.

**Erika Miwa Takahama:** É que eu lembro que o mobo do Unicol era bem enriessçado, não era não tinha não deixava muitas alterações. Se eu tiver errado,

**Gustavo Akira Uekita:** Eh,

**Erika Miwa Takahama:** acho que a gente testou, né,

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** e é, é,

**Erika Miwa Takahama:** Kira?

**Gustavo Akira Uekita:** na verdade é que tem o é que tem dois sentidos, meu bom, né? A gente tem o SDK web que faz a questão de na na questão de mobile, né, que ela vira a parte de adaptação, né? Ela faz uma adapção da tela para virar mobile.

  
  

### **00:20:59**

  

**Gustavo Akira Uekita:** E temos o SDK nativo. A gente tá implementando agora o SDK Nativo Mobile é

**Erika Miwa Takahama:** Ah,

**Henrique Luiz Sousa:** Hum.

**Erika Miwa Takahama:** mas então ele é diferente.

**Henrique Luiz Sousa:** Ele entra na experiência de recuperação de conto e de

**Gustavo Akira Uekita:** diferente.

**Erika Miwa Takahama:** Ah,

**Henrique Luiz Sousa:** top.

**Erika Miwa Takahama:** tá.

**Gustavo Akira Uekita:** Tanto que na verdade até o Serasa é diferente.

**Erika Miwa Takahama:** Nossa, não sabia disso

**Gustavo Akira Uekita:** São outros são outras configurações,

**Henrique Luiz Sousa:** É.

**Erika Miwa Takahama:** não.

**Gustavo Akira Uekita:** são outras possibilidades também. Eu espero que não tira muito.

**Erika Miwa Takahama:** Eh,

**Gustavo Akira Uekita:** Eu tô até analisando de novo, mas eu eu vou eu vou mandar mais ou menos a documentação para você também dar uma

**Erika Miwa Takahama:** tá. Ia pedir

**Gustavo Akira Uekita:** olhada.

**Erika Miwa Takahama:** desculpa.

**Gustavo Akira Uekita:** E mas a gente tá adicionando isso no na nossa experiência mobile. A nossa experiência mobile é um pouco diferente também. As telas são, as telas, se eu não me engano, são um pouco diferentes. Os nossos ícones são os ícones antigos

  
  

### **00:21:49**

  

**Erika Miwa Takahama:** Calma.

**Gustavo Akira Uekita:** e

**Erika Miwa Takahama:** A nossa experiência nativa do da biometria é diferente da nossa de web viw.

**Gustavo Akira Uekita:** sim,

**Erika Miwa Takahama:** totalmente diferente.

**Henrique Luiz Sousa:** É,

**Erika Miwa Takahama:** Nossa, gente, eu não tenho Figma

**Gustavo Akira Uekita:** é totalmente diferente, não, mas assim,

**Erika Miwa Takahama:** disso.

**Gustavo Akira Uekita:** temos algumas nuances em relação às duas e a gente também são duas implementações totalmente

**Henrique Luiz Sousa:** eh.

**Gustavo Akira Uekita:** diferentes. Então, tipo, se a gente muda no mobile BF eh lá no web, não muda pro nosso mobile. A gente teria que ir lá e mudar pro mobile

**Erika Miwa Takahama:** Tá, entendi.

**Henrique Luiz Sousa:** é que no aplicativo a gente tem o web,

**Gustavo Akira Uekita:** também.

**Henrique Luiz Sousa:** a utilização de web viw que utiliza a implementação web,

**Erika Miwa Takahama:** Uhum.

**Henrique Luiz Sousa:** né, e tem a implementação nativa que é utilizada dentro de recuperação de conta e de top.

**Erika Miwa Takahama:** Entendi.

**Henrique Luiz Sousa:** Aí nós vamos mexer agora na experiência nativa para incluir a um único também.

**Erika Miwa Takahama:** Pensei que era igual a experiência.

**Henrique Luiz Sousa:** Eh,

**Thiago Lobo da Silva:** Onde que Onde que entra o

  
  

### **00:22:40**

  

**Erika Miwa Takahama:** Ai ai.

**Gustavo Akira Uekita:** Não é não.

**Thiago Lobo da Silva:** top?

**Gustavo Akira Uekita:** Top é mobile também,

**Henrique Luiz Sousa:** não.

**Gustavo Akira Uekita:** então é nativo.

**Thiago Lobo da Silva:** Mas qual o fluxo

**Gustavo Akira Uekita:** É o fluxo dele é topup auto equity.

**Thiago Lobo da Silva:** dele?

**Gustavo Akira Uekita:** Ele vai ficar, o que que acontece? Topup ele ele você vai ver uma um banner em cima lá no app falando pro cliente fazer o top era como mesmo que o

**Thiago Lobo da Silva:** Uhum.

**Henrique Luiz Sousa:** Mas o top ele já tem que ter o um empréstimo,

**Gustavo Akira Uekita:** um débito ativo.

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** É,

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** já tem que ter um débito ativo com acredito.

**Thiago Lobo da Silva:** Ah, tá.

**Gustavo Akira Uekita:** Aí ele faz um topup autoe equity, ele vai lá, faz uma simulação, depois ele vai fazer a biometria, depois ele vai pra mesa de análise aí.

**Thiago Lobo da Silva:** Beleza.

**Gustavo Akira Uekita:** Mas além disso, tem o fluxo de recuperação de conta também, que é mais fácil de testar, graças a

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** Deus.

**Erika Miwa Takahama:** A gente tem alguma documentação de como que é essa experiência nativa,

  
  

### **00:23:37**

  

**Gustavo Akira Uekita:** Boa pergunta, eu vou verificar se aonde eu deixei essas telas, que eu acho,

**Erika Miwa Takahama:** tá?

**Gustavo Akira Uekita:** eu tenho print dessas telas.

**Henrique Luiz Sousa:** Eu a gente tem, é, mas não tem não,

**Gustavo Akira Uekita:** A gente tem,

**Henrique Luiz Sousa:** a gente não tinha um Figma, né? Não tinha nada.

**Gustavo Akira Uekita:** não,

**Henrique Luiz Sousa:** Nós nós fizemos na raça,

**Gustavo Akira Uekita:** a gente tem print.

**Henrique Luiz Sousa:** pegamos o que tinha lá e adaptamos o

**Erika Miwa Takahama:** Entendi.

**Henrique Luiz Sousa:** componente.

**Erika Miwa Takahama:** É porque eu nunca mais esse filme,

**Gustavo Akira Uekita:** A gente fez as adaptações que dava.

**Henrique Luiz Sousa:** É,

**Erika Miwa Takahama:** tá?

**Henrique Luiz Sousa:** mas eu acho que eu já vi um fluxo, uma tela assim.

**Gustavo Akira Uekita:** Eu sei que a gente tinha da

**Henrique Luiz Sousa:** Pera aí. Yeah. Recuperação.

**Thiago Lobo da Silva:** M.

**Henrique Luiz Sousa:** Aqui,

**Gustavo Akira Uekita:** OTI o Figma.

**Henrique Luiz Sousa:** ó, tem um Figma da recuperação de

**Erika Miwa Takahama:** Esse nome me dá até calafrio,

**Gustavo Akira Uekita:** Eu sei que da do da Oitin a gente tem o

  
  

### **00:24:05**

  

**Henrique Luiz Sousa:** conta.

**Erika Miwa Takahama:** me lembra o tofinho assim.

**Gustavo Akira Uekita:** eu lembro que o Figma do Oitinho a gente

**Henrique Luiz Sousa:** É, era um legado que que a que a gente pegou que foi na época que a gente tava criando o fluxo web.

**Gustavo Akira Uekita:** He.

**Henrique Luiz Sousa:** Aí a Paloma, se eu não me engano, isso tava lá em user account, aí a Paloma pegou e adaptou isso e compartilhou com

**Erika Miwa Takahama:** Hum.

**Henrique Luiz Sousa:** a gente.

**Erika Miwa Takahama:** Posso perguntar para ela aqui também se ela lembra.

**Henrique Luiz Sousa:** Aqui é o Figma. Vou pôr aqui no chat,

**Erika Miwa Takahama:** Ah,

**Henrique Luiz Sousa:** ó. Esse

**Erika Miwa Takahama:** tá.

**Henrique Luiz Sousa:** aqui.

**Gustavo Akira Uekita:** Mas assim, é, são fluxos diferentes, são coisas são até implementações diferentes. Então, o novo padrão nem existe, eu acho,

**Erika Miwa Takahama:** Eh,

**Gustavo Akira Uekita:** existe.

**Erika Miwa Takahama:** uma dúvida que me surgiu agora é que aplicativo também tá fazendo transição para Lemon Pie.

**Gustavo Akira Uekita:** Hum.

**Erika Miwa Takahama:** Eh, não sei como que ficaria,

**Gustavo Akira Uekita:** Uma

**Erika Miwa Takahama:** se a gente faria no Lemon Pie ou se a gente permaneceria no

  
  

### **00:25:12**

  

**Henrique Luiz Sousa:** M.

**Erika Miwa Takahama:** Greenstone.

**Gustavo Akira Uekita:** boa pergunta. Eu vou conversar com o time de

**Erika Miwa Takahama:** É, talvez vale,

**Thiago Lobo da Silva:** Yes.

**Gustavo Akira Uekita:** mobile

**Erika Miwa Takahama:** porque como é uma experiência, a gente vai fazer meio que do zero de novo ou só adaptar, só adaptar,

**Henrique Luiz Sousa:** Eh, eu acho que eu separaria,

**Gustavo Akira Uekita:** adapta.

**Erika Miwa Takahama:** tá?

**Henrique Luiz Sousa:** tá? Eh, não tem problema a gente fazer, mas vamos eh seguir na no layout que tá agora. Adiciona STK e a migração pro Lemonpai a gente faz em

**Gustavo Akira Uekita:** Mum.

**Thiago Lobo da Silva:** Что?

**Henrique Luiz Sousa:** seguida,

**Gustavo Akira Uekita:** Tem.

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** A gente tem que atualizar ainda, por exemplo, a gente tem algumas iniciativas mobile mesmo que a gente vai pegar em seguida, né, que seria a único, depois seria o Seras, atualizar o STK do Serasa pro Seraz unificado, depois partir para Aí a gente pode também já fazer a parte do monpar.

**Erika Miwa Takahama:** Faz

**Henrique Luiz Sousa:** Boa. Eh, eu vou puxar o EL lá de do time de mobile.

**Erika Miwa Takahama:** sentido.

**Henrique Luiz Sousa:** Vou já vou começar o alinhamento com ele, tá aqui,

**Gustavo Akira Uekita:** Beleza,

**Henrique Luiz Sousa:** aí qualquer coisa eu puxo uma agenda para pra gente falar.

**Gustavo Akira Uekita:** tranquilo. Mais algum ponto, pessoal?

**Erika Miwa Takahama:** Acho que é

**Gustavo Akira Uekita:** Valeu, então, pessoal.

**Erika Miwa Takahama:** isso.

**Gustavo Akira Uekita:** Um bom dia, um bom trabalho, uma boa semana para todos.

**Erika Miwa Takahama:** Valeu, pessoal.

**Henrique Luiz Sousa:** Valeu, gente.

**Erika Miwa Takahama:** Bom dia,

  
  

### **A transcrição foi encerrada após 00:26:48**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr