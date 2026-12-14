# ð Observações  

 abr. 27, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA0MjdUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?usp=drive_web&tab=t.bf1v4hudni1u) 

  
  

### Resumo

O retorno de Gustavo Akira Uekita iniciou uma discussão sobre as atualizações de projetos com foco na proteção do *stage* de *Events* e o avanço das *skills* criadas em Obsidian.  
  
**Retorno e Status de Projetos**  
Gustavo Akira Uekita retornou e revisou os PRs, enquanto a equipe confirmou o bom andamento dos projetos e a fase de testes da CAF. O time também observou problemas com a OCR, incluindo imagens distorcidas e pretas, um risco previsto com a atualização do novo SDK.  
  
**Proteção de Stage e Migração**  
A *stage* de *Events* está protegida, exigindo aprovação de Eduardo Costa para enviar o PR de *Events* à produção, um processo considerado necessário. A migração para o *monorepo* foi adiada, pois a diretriz será definida pela equipe do *monorepo* devido às 3 abordagens em uso.  
  
**Skills de Conhecimento e UNIC**  
Luiz Morais desenvolveu 2 *skills* e uma configuração no *cloud code* para reconhecer uma base de conhecimento em Obsidian para indexação e busca por similaridade. A UNIC está validada e pronta, mas aguarda a parametrização de LAN para iniciar o *rollout* de produção.

  
  

### Próximas etapas

  - \[Luiz Morais\] Refinar Apresentação: Finalizar material para mostrar amanhã na agenda.
  - \[Thiago Lobo Da Silva\] Atualizar Status: Compartilhar atualizações sobre token UNIP e curl hoje.
  - \[Thiago Lobo Da Silva\] Testar Curl: Executar comando curl para gerar token. Verificar erros e pedir suporte para credenciais.
  - \[time componentes\] Atualização iOS: Conversar com time de app sobre atualização iOS Serasa app. Mitigar mudanças no exce code.
  - \[Gustavo Akira Uekita\] Reviver Thread: Reviver thread de erro do Home com canal fone.
  - \[Luiz Morais\] Cobrar Rollout: Perguntar ao LAN sobre parametrizações para iniciar rollout da Único.
  - \[Guilherme Malinski\] Contatar Risco: Enviar mensagem no canal de risco para perguntar sobre data de início do rollout Único.
  - \[Gustavo Akira Uekita\] Revisar Spike: Chamar Guilherme Malinski para revisar detalhes do spike. Detalhes cobrem telas de documentoscopia ou renda.

  
  

### Detalhes

  - **Retorno de Gustavo Akira Uekita e Atualizações Gerais**: Gustavo Akira Uekita retornou de férias e está se atualizando sobre as atividades, como a revisão de Pull Requests (PRs) e o andamento dos projetos. Thiago Lobo Da Silva relatou que as coisas correram bem na ausência de Gustavo Akira Uekita, apesar de terem notado problemas com a OCR, que já não está mais sob a responsabilidade imediata do time ([00:00:00](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.8v08btpozfdo)). Foi confirmado que o trabalho relacionado à CAF está na fase de testes, e Luiz está conduzindo o \*spike\* para migrar para o \*customer journal\* ([00:02:53](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.81uxshm2v0yk)).
  - **\*\*Status da \*Stage\* de \*Events\* e Proteção de Ambiente\*\***: Thiago Lobo Da Silva mencionou que a \*stage\* de \*Events\* está protegida, o que exige que o PR seja enviado para produção antes do teste, embora isso não seja um grande problema por ser apenas um \*version bump\*. O problema de proteção na \*stage\* do \*Events\* significa que não é possível enviar sem a aprovação necessária, e é necessário que Eduardo Costa atue na parte de \*events\* para que a funcionalidade vá para produção ([00:02:53](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.81uxshm2v0yk)) ([00:11:08](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.4yc1rcxaabb3)). A equipe considera que o \*stage\* protegido é "triste, mas faz parte" ([00:04:18](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.d4hpimjhxuw5)).
  - **\*\*Desenvolvimento de \*Skills\* e Base de Conhecimento em Obsidian\*\***: Luiz Morais compartilhou que enviou duas \*skills\* e uma configuração para o \*cloud code\* e \*open code\* reconhecerem uma base de conhecimento criada por ele em Obsidian. Essas \*skills\* criadas ajudam na indexação e busca mais rápida de informações por meio de \*chunk\* e busca por similaridade ([00:07:13](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.xr4tncvrvh87)). Luiz Morais sugeriu que este assunto poderia ser apresentado à equipe, e Henrique Luiz Sousa propôs que fosse incluído na agenda de amanhã para que todos pudessem aproveitar ([00:08:41](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.k7niuarg3m6v)).
  - **\*\*Atuação em \*Spike\* e Documentação de Produto\*\***: Luiz Morais mencionou que atuou no \*spike\* e planeja tirar um tempo para finalizar a apresentação de amanhã, voltando ao foco do \*spike\* nos próximos dias. Guilherme Malinski está finalizando a documentação de produto, o que deve ocorrer hoje ou amanhã, agora que a estrutura de ambas as partes está mais clara ([00:09:49](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.116u8162n3ik)).
  - **\*\*Atualização do PR de \*Events\* e Testes da CAF\*\***: Thiago Lobo Da Silva está aguardando a revisão de Eduardo Costa no \*Events\*, pois o \*stage\* é protegido, sendo necessário que o PR vá para produção antes do teste. O PR envolve a adição de \*low application ID\* no evento e a reprodução dessa funcionalidade em \*trust\* e no \*low formalization auto refin\*. Além disso, Thiago Lobo Da Silva não avançou muito nos testes da CAF em \*stage\*, mas está trabalhando no erro relatado e se atualizando sobre o contexto ([00:11:08](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.4yc1rcxaabb3)).
  - **\*\*Geração de \*Token\* e Processo de Teste\*\***: Luiz Morais informou que a equipe de \*trad\* forneceu um \*curl\* para gerar o \*token\*, pois o algoritmo atual de geração é complexo ([00:11:08](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.4yc1rcxaabb3)). A próxima etapa é rodar o \*curl\* para identificar problemas, injetar o \*encryptor\* e realizar o \*post\* no processo/V1, o que deve retornar um erro mais direto para a equipe. Thiago Lobo Da Silva se comprometeu a atualizar a equipe sobre o progresso disso hoje ([00:12:33](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.wesatdrrzp8f)).
  - **\*\*Revisão de PRs e Problemas com o \*Home\* e OCR\*\***: Gustavo Akira Uekita analisou a maioria dos PRs pendentes, aprovando alguns ([00:12:33](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.wesatdrrzp8f)). Eles também notaram que o \*Home\* ainda está com problemas relacionados ao envio de biometria via \*link\* com o tipo de canal \*fone\*. Gustavo Akira Uekita também destacou inúmeros erros com a OCR, incluindo imagens distorcidas e pretas, um risco que já era previsto com a atualização do novo SDK ([00:13:54](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.o2281oam7ctt)).
  - **\*\*Atualização do iOS e Preocupações com o \*Serasa App\*\*\***: Gustavo Akira Uekita alertou que haverá uma atualização do iOS que exigirá uma atualização no \*exce code\* do Serasa app, e o time de \*components\* e o time de \*app\* devem estar cientes para o \*update\* necessário ([00:13:54](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.o2281oam7ctt)).
  - **\*\*Estratégia para Migração e Ferramentas \*Monorepo\*\*\***: A equipe discutiu as definições para a migração e as ferramentas \*monorepo\*, como \*run\* e \*mixpel\*. Luiz Morais relatou que, após conversas com Érica e Matheus Alcovo, foi decidido que o assunto deve ser deixado para mais tarde, pois a diretriz será melhor definida quando o pessoal do \*monorepo\* tiver tomado uma decisão, visto que já existem três abordagens diferentes em uso (run, segments e uma terceira abordagem não especificada) ([00:15:15](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.9rtyyrkia2xw)).
  - **Erros de Biometria e Solução Temporária com Alaumi**: Luiz Morais e Henrique Luiz Sousa discutiram um erro pontual de biometria no qual um usuário tentou 30 vezes e não obteve aprovação. Para resolver o problema, foi criado um \*endpoint\* para auxiliar, e a biometria só foi aprovada após a alteração para Alaumi, uma solução que foi considerada inesperada, mas aceita ([00:17:36](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.v2ku3hyzqkr)).
  - **\*\*Liberação da UNIC para \*Rollout\* e Impedimentos na \*Stage\*\*\***: A UNIC está pronta e validada, inclusive em produção, mas está aguardando a parametrização de LAN para iniciar o \*rollout\*. Guilherme Malinski se comprometeu a enviar uma mensagem no canal de risco para cobrar o status da liberação ([00:18:38](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.khuqoej7t0d1)). Além disso, a \*stage\* da UNIC está com um impedimento intermitente, um erro chato que ocorre desde o início, e Thiago Lobo Da Silva assumiu a responsabilidade de realizar um teste para investigar a intermitência ([00:19:38](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.500qcmyka028)).
  - **Próximos Passos e Bloqueios em Atividades**: Gustavo Akira Uekita perguntou sobre as próximas tarefas, visto que não havia nada pendente no \*backlog\*, e Luiz Morais apontou o teste de \*stage\* da CAF e o impedimento na \*stage\* ([00:19:38](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.500qcmyka028)). Henrique Luiz Sousa detalhou que os próximos passos incluem a migração dos \*front ends\* para o \*monorepo\* de \*components\* e o desenvolvimento das telas de documentoscopia, residência e endereço da CAF. Guilherme Malinski esclareceu que o componente de residência está pronto para ser puxado, com o único bloqueio sendo a migração do componente para \*widgets\* ([00:21:36](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.jnnsphe64k7m)).
  - **Ausência de STF na Equipe**: Gustavo Akira Uekita perguntou sobre a ausência de um STF (Staff Engineer), e Henrique Luiz Sousa confirmou que Rodolfo saiu da Creditas e que a equipe continuará sem um STF por enquanto. Henrique Luiz Sousa irá assumir um papel um pouco mais de STF para desbloquear atividades e contará com o apoio de Aurélio, se necessário ([00:23:05](https://docs.google.com/document/d/1_m_Xrd2AZpA4bTkTj_uZ3Hhy5Efa4vhh2VDyNohG46w/edit?ouid=108913238464406425154#heading=h.i1ift3oovhul)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=RS_3f14FVqfiLA_ue_DDDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 27 de abr. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Thiago Lobo Da Silva:** Bom dia. Bom dia.  
**Gustavo Akira Uekita:** Bom dia.  
**Thiago Lobo Da Silva:** E aí, tudo  
**Gustavo Akira Uekita:** Tudo  
**Thiago Lobo Da Silva:** bem?  
**Gustavo Akira Uekita:** bem  
**Thiago Lobo Da Silva:** Renovado pósférias.  
**Gustavo Akira Uekita:** que sérias.  
**Thiago Lobo Da Silva:** Aí sim.  
**Gustavo Akira Uekita:** Tranquilo, voltando com tudo, vendo PR. É isso.  
**Thiago Lobo Da Silva:** É isso aí.  
**Gustavo Akira Uekita:** E como vocês estão? Como foi as coisas quando eu tive  
**Thiago Lobo Da Silva:** Tudo certo.  
**Gustavo Akira Uekita:** fora?  
**Thiago Lobo Da Silva:** Acho que nenhuma grande novidade. Tudo correu  
**Gustavo Akira Uekita:** Ah, bom.  
**Thiago Lobo Da Silva:** bem.  
**Gustavo Akira Uekita:** Será se deve ter dado um problema ou outro? Mas será?  
**Thiago Lobo Da Silva:** Ah, sim.  
**Gustavo Akira Uekita:** Eu vi que tá tendo bastante problema com a séri,  
**Thiago Lobo Da Silva:** As duas.  
**Gustavo Akira Uekita:** mas é com compon já tá mais com a gente.  
**Thiago Lobo Da Silva:** É, exatamente.  
**Gustavo Akira Uekita:** Então tá tudo bem. Que bom que as coisas estão indo bem. Conseguindo terminar as coisas da CAF.  
   
 

### 00:02:53

   
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** Boa,  
**Thiago Lobo Da Silva:** Tá na fase de teste aí.  
**Gustavo Akira Uekita:** boa. Que eu lembro que eu tinha deixado, faltando só fazer duas modificações, né, que era uma da do callback e a outra do de algum modelo lá. Esqueci até faz tempo.  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** Que bom que deu tudo certo, cara. Eh, eh, deixa eu ver o que mais em relação aí, eu vi que tá fazendo as coisas lá do Spike de mudar tudo pro customer journal, né?  
**Thiago Lobo Da Silva:** Uhum. O Luiz tá tocando  
**Gustavo Akira Uekita:** Customer jour. Teve, vocês estão tentando arrumar o erro lá do de staging, né, da único, quando a gente bate direto em direto na unic stage,  
**Thiago Lobo Da Silva:** isso.  
**Gustavo Akira Uekita:** né, em vez de bater no block, faz sentido. Eh, eu aprovei um PRC hoje de manhã, mas eu vi, mas eu vi que o que o Eduardo Costa que tem que fazer as coisas lá no, no events, né, para você para para poder partir do events em prod, né?  
**Thiago Lobo Da Silva:** Isso é que o stage de 20 é protegido também, né?  
   
 

### 00:04:18

   
**Gustavo Akira Uekita:** Hoje em dia é  
**Thiago Lobo Da Silva:** É, não dá para mandar sem.  
**Gustavo Akira Uekita:** triste. Caraca.  
**Thiago Lobo Da Silva:** Exatamente.  
**Guilherme Malinski:** E aí galera,  
**Gustavo Akira Uekita:** Ah,  
**Guilherme Malinski:** bom dia.  
**Gustavo Akira Uekita:** bom dia, Guilherme.  
**Thiago Lobo Da Silva:** Bom  
**Guilherme Malinski:** Opa, Gustavo, de até esquecido que era essa semana que você voltava,  
**Gustavo Akira Uekita:** Estamos de volta.  
**Thiago Lobo Da Silva:** dia,  
**Guilherme Malinski:** pô.  
**Gustavo Akira Uekita:** Estamos de volta, cara.  
**Guilherme Malinski:** E deu para dar uma descansada.  
**Gustavo Akira Uekita:** Eu vamos voltando com tudo.  
**Guilherme Malinski:** Boa. Coisa boa, mano.  
**Gustavo Akira Uekita:** Bom, caraca, tá, então agora é protegido, então. Hum.  
**Thiago Lobo Da Silva:** pois é.  
**Gustavo Akira Uekita:** Triste. Mas faz parte, né? H, a gente é pior que a gente não tem STF, né? Então, teria teria que pedir para ou  
**Thiago Lobo Da Silva:** Não,  
**Gustavo Akira Uekita:** Costa.  
**Thiago Lobo Da Silva:** mas acho que o o sem problema, né? Porque a gente quer uma versão nova em cima da da original.  
   
 

### 00:05:17

   
**Thiago Lobo Da Silva:** Aí só trust e lo formalization auto refim,  
**Gustavo Akira Uekita:** Uhum.  
**Thiago Lobo Da Silva:** que vai depois que a stage é livre.  
**Gustavo Akira Uekita:** Ah, sim. Bom dia, Henrique.  
**Henrique Luiz Sousa:** E aí, bom dia, bem-vindo de volta,  
**Gustavo Akira Uekita:** Bom dia.  
**Henrique Luiz Sousa:** Kira.  
**Gustavo Akira Uekita:** Estamos de volta.  
**Henrique Luiz Sousa:** Aí sim, hein? Descansou  
**Gustavo Akira Uekita:** Ah, descansei bastante,  
**Henrique Luiz Sousa:** bastante.  
**Gustavo Akira Uekita:** cara. Tá só uma semana que eu passei doente, mas de resto eu descansei bem.  
**Henrique Luiz Sousa:** Ah,  
**Thiago Lobo Da Silva:** Опа.  
**Henrique Luiz Sousa:** bom demais. Ruim é ruim ficar doente, né? Mas o descanso é  
**Gustavo Akira Uekita:** Não, cara, eu já falei, eu já falei das minhas próximas férias,  
**Henrique Luiz Sousa:** bom.  
**Gustavo Akira Uekita:** não vou comer nada diferente. Deixa para comer coisa diferente durante que ela.  
**Henrique Luiz Sousa:** Eh,  
**Gustavo Akira Uekita:** Mas caraca,  
**Henrique Luiz Sousa:** comeu muito pudim.  
**Gustavo Akira Uekita:** comi a minha vida de doce.  
   
 

### 00:06:07

   
**Gustavo Akira Uekita:** Comi a minha vida de de o que eu queria fazer, eu fiz. Tá tudo certo agora. Voltando com tudo,  
**Henrique Luiz Sousa:** Bom demais.  
**Gustavo Akira Uekita:** hoje de manhã já vi PR, conversei com o Gabriel, conversei com o Luiz falando no Luiz. Bom dia, Luiz.  
**Luiz Morais:** Beleza.  
**Gustavo Akira Uekita:** Beleza.  
**Luiz Morais:** E aí, como foi de férias?  
**Gustavo Akira Uekita:** Cara,  
**Luiz Morais:** Passou  
**Gustavo Akira Uekita:** foi, foi tranquilo.  
**Luiz Morais:** muito.  
**Gustavo Akira Uekita:** Maioria do tempo fiquei bem. Só uma semaninha que passei meio doente.  
**Luiz Morais:** Ô  
**Gustavo Akira Uekita:** Fui comer uma coisa diferente,  
**Luiz Morais:** rapaz,  
**Gustavo Akira Uekita:** tive intoxicação alimentar, depois deu doenças que porque minha imunidade baixou. É nada demais, não,  
**Luiz Morais:** nossa,  
**Gustavo Akira Uekita:** cara.  
**Luiz Morais:** que é horrível isso no meio das férias, mas deu para aproveitar um pouco,  
**Gustavo Akira Uekita:** Ah, foi tudo ótimo.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** De resto, não tenho que reclamar não.  
**Luiz Morais:** Boa.  
**Gustavo Akira Uekita:** Vamos que vamos. Bora.  
   
 

### 00:07:13

   
**Luiz Morais:** Ora  
**Gustavo Akira Uekita:** Угуm.  
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** puxar aqui então. Ã, hoje da última vez foi começou da direita da esquerda paraa direita. Vamosar ordem agora. Última sexta-feira. Eu só mandei essas duas skills, coisa rápida, na verdade, uma skill e uma configuração pro cloud code e open code, eles reconhecerem uma base de conhecimento em obsidian que eu criei. Aí se vocês usarem a mesma estrutura, que é uma estrutura mais recomendada, ele já vai reconhecer automaticamente também se vocês criarem na de vocês. Depois a gente poderia até fazer uma call, vou mostrando, compartilhando com o pessoal de components. pessoal, né, perguntou se daria pra gente fazer uma agenda para mostrar e tudo. Se vocês quiserem, a gente pode fazer, é bem legal. tem umas umas extensões no que dá paraa gente entrar em documentações, seja de rm de repositório, seja de confluenciar, a gente fazer a ingestão de de conhecimento. E eu também criei uma skill para ela fazer a indexação e linkar para que ele possa fazer uma busca mais rápida com chunk, com busca por similaridade, etc. Henrique levantou  
**Henrique Luiz Sousa:** Sim. Eh, eu ia te perguntar,  
   
 

### 00:08:41

   
**Luiz Morais:** mão.  
**Henrique Luiz Sousa:** não cabe eh mostrar isso na agenda de amanhã, já aproveitar com todo mundo?  
**Luiz Morais:** Pronto, a gente pode já já marcar para todo mundo,  
**Henrique Luiz Sousa:** Ча.  
**Luiz Morais:** né? Eí, amanhã a gente já mostra eles também. Eh, tomara que dê tempo hoje. Eu não quero tomar o tempo aqui do trabalho. Isso aqui vai fazer nada ali. E é uma dois scripts Python com Chroma DB para ele ficar usando banco vetorizado. Aí é o hag canônico, né? Ah, e aí ficará mais top, cara. Bem mais top. Aparentemente é uma coisa rápida. Vou ver se como é que eu consigoar. Mas do jeito que tá, já tá muito legal. O o modelo já consegue achar porque pelo cloud. Ele tem a referência aí, já tá tudo linkado, ele vai buscando, buscando, buscando, mas ainda tem eh manual, a gente tem que pedir pro cláudi passar referência como é que ele faz essa indexação, esses chunks tudo. Eu criei a skill que já facilita muito, a gente pega através da skill, mas esses dois scripts eles vão deixar ainda mais automático. Eh, mas enfim, fechando parênteses, né?  
   
 

### 00:09:49

   
**Luiz Morais:** Isso tudo eu falei, eh, não tem a ver com essas skills. A skill é só uma configuração mais rápida. Desculpe o essas tescas aqui, uma configuração mais rápida, skill para fazer a ingestão. E fora isso,  
**Thiago Lobo Da Silva:** Так.  
**Luiz Morais:** eu atuei no spike também. Hoje eu vou só tirar um tempo para dar aquela refinada, finalizada naquela apresentação de amanhã, aí já foco nesse spike para já tentar matar ele aqui nos próximos dias.  
**Henrique Luiz Sousa:** Beleza.  
**Luiz Morais:** Beleza? Da minha parte foi isso, pessoal. deles ouviram tá aqui, né? Ah, tá. Vai querer falar alguma  
**Guilherme Malinski:** Não, esse daí eu tô terminando ainda.  
**Luiz Morais:** coisa?  
**Guilherme Malinski:** Devo terminar hoje ou amanhã já essa documentação de produto. Agora que a gente já sabe como que vai ser um pouco da estria dos dois ali, tá?  
**Luiz Morais:** Ah, boa. Eh, antes de eu passar a palavra, pessoal, eu prometo que é bem rápido. O pessoal me chamou para fazer uma apresentação do do meu de algumas coisas que eu uso no meu hardness aqui de ar. lá na Orends. Aí eu vou compartilhar amanhã se vocês puderem até ir explorando algumas coisas de skills, de eu criei agente patterns aí de depois eu passo no no grupo para não tomar muito tempo aqui.  
   
 

### 00:11:08

   
**Luiz Morais:** Qual foram os agent pattern? Se vocês puderem usando para dar algum feedback, a gente ir refinando, tá bom? Obrigadão.  
**Thiago Lobo Da Silva:** Boa. Eh, esse que tá em code review, na verdade tô esperando lá o Edu revisar o events, né? Stagem é protegido. Então esse PR precisa ir pra produção antes mesmo de do teste. Não tem muito problema porque é uma versão bump, né, em cima da da anterior, mas é basicamente muito tranquilo. Low application ID ali no evento que já existe. E aí é reproduzir esse cara em trust, né, ali no no na função que chega e também low andan formalization auto refin. H aí assim que for para stage eu testo e mando para  
**Luiz Morais:** Ja.  
**Thiago Lobo Da Silva:** Doni. Ah, os testes em stage da CAF não avancei muito, mas esse do erro já tô tocando também, pegando mais contexto e sem impedimentos.  
**Luiz Morais:** Pronto. Eu dei uma olhada lá no na trad lá. Ele eles passaram uma curl pra gente gerar o token.  
**Thiago Lobo Da Silva:** Ah, boa. É, deu uma  
**Luiz Morais:** Porque se isso?  
   
 

### 00:12:33

   
**Thiago Lobo Da Silva:** olhado.  
**Luiz Morais:** Porque pra gente gerar o a forma que é gerada hoje o token o algoritmo é bem complexo, a gente teria que fazer um trabalho muito grande. E aí eh,  
**Thiago Lobo Da Silva:** Uhum.  
**Luiz Morais:** roda o pode rodar o cur e aí ver. Eu tentei rodar e não rodou. É bom rodar, ver o que que tá acontecendo, passar para eles, pedir para eles verem se tem que mandar mais alguma credencial ou se tem que mudar algum tipo de credencial, que a gente usa três da UNIP. E a partir desse Crow, a gente depois injetar o encryptedor e fazer o post lá no processo/V1 e aí vai retornar um erro mais direto para  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** ele.  
**Thiago Lobo Da Silva:** Atualiz com vocês hoje.  
**Luiz Morais:** Fechou, né? aqui na pessoa praia algo de coco.  
**Gustavo Akira Uekita:** Eh, eh, só alguns, algumas coisas, tá? Eh, em relação aos PS, eu analisei maioria já, tá? Eu tem cinco pes eu coloquei alguns comentários em outros. Tem os três cheps eu já aprovei alguns PS, os dois Ps também, tanto do que tá lá do Gabriel de components.  
   
 

### 00:13:54

   
**Gustavo Akira Uekita:** Eh, também tem a questão de que home ainda tá usando a questão de fone. Ainda estamos tendo erros com o home em que ela estão de estar enviando biometria via link com o tipo de  
**Luiz Morais:** Co?  
**Gustavo Akira Uekita:** canal fone. E eu verifiquei outras coisas também em relação a em relação às coisas que aconteceram durante minha ausência. Eu coloquei alguns pontos também pro time componentes em relação à atualização do iOS. Pode para eles tomar cuidado por causa que vai ter uma atualização em relação à ao Serasa app que vai mudar o exce code, provavelmente vai vai ter vai ter que ter uma update da nossa parte do exode. Então é bom tá ciente disso e também conversar com o time de app quando for fazer essa atualização. Eh, é uma parte mais difícil também. Vi que a gente tá tendo vários erros com CR. Eh, são inúmeros erros, desde imagens da imagens zoadas e imagens pretas.  
**Luiz Morais:** faz uns dias já.  
**Gustavo Akira Uekita:** Eh, fazer o quê, né? É uma dos era um dos riscos planejados nossos, que quando a gente desse update nesse novo SDK, a gente sabia que teria alguns erros por causa que basicamente o Seras nos usou de Obaia.  
   
 

### 00:15:15

   
**Gustavo Akira Uekita:** Então é totalmente,  
**Luiz Morais:** 20 zero.  
**Gustavo Akira Uekita:** é totalmente plausível. De resto, não tem muito mais coisa não. Eu fiz essas atualizações, me atualizei quanto as as trads que já existiam. Não sei como ficou a parte do run, tá? Eh, que eu acho que você tava trocando sexta ou conversando com o Eduardo Costa, mas em relação ao mixpel, aparentemente a gente não tem nenhuma coisa definida. É bom a gente mudar isso uma hora, mas eu acho que isso pode ser feito um spike posterior. Acho mais importante essas mudanças pro pro novo repositório.  
**Luiz Morais:** Bom, você já feriu, certo? É, conversando com a galera além daquela trad ali, conversei com Érca também e com o Mateus Alcovo, se não me engano, que é quem tá tocando a parte do em resumo, ele falou que não pensaram nisso e que provavelmente vai ser com a  
**Gustavo Akira Uekita:** อ  
**Luiz Morais:** evolução. Aí, conversando com o Érico, conversando com todo mundo, foi entendido que é melhor a gente só deixar isso para mais pra frente, porque aí o pessoal do monorpole já tem tomado uma decisão, a diretriz vai ser melhor porque pelo que eu vi já são três abordagens, já tem o run, tem o Érica falou que o pessoal tá usando, tem pessoas usando segments e o Alcova já falou do de outra terceira abordagem  
   
 

### 00:16:28

   
**Gustavo Akira Uekita:** Segue.  
**Luiz Morais:** lá, provavelmente vão organizar isso nos próximos passos.  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** Beleza. Eu só vi porque meu nome foi marcado.  
**Luiz Morais:** Fechou, né?  
**Henrique Luiz Sousa:** Ô, ô, Akira, aquele do de home lá,  
**Gustavo Akira Uekita:** Fechou.  
**Henrique Luiz Sousa:** depois você dá uma revivida naquela trad. Não sei se ela tá fácil para você, mas manda um Oi, pessoal. Tá,  
**Thiago Lobo Da Silva:** Так.  
**Henrique Luiz Sousa:** estamos pegando o erro ainda com relação a isso aqui, ó.  
**Gustavo Akira Uekita:** Eu vou eu vou tentar reviver essa trad. Vou ver se eu encontro ela, mas qualquer coisa eu te dou um toque. Mas eu já revivo ela,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** já falo que a gente pegou esses erros hoje de manhã, por exemplo, a gente teve esses erros já. A gente teve alguns erros também com a CR hoje de manhã e foi o básico de conseguir nada.  
**Henrique Luiz Sousa:** Uhum. Tá. Eu acho que eu achei ela aqui, ó. Até encaminho o link para você.  
**Gustavo Akira Uekita:** Boa.  
   
 

### 00:17:36

   
**Henrique Luiz Sousa:** Kira pronto.  
**Gustavo Akira Uekita:** Boa. Explodiram. Explodiou alguma coisa enquanto eu tava  
**Luiz Morais:** Quase não só OCR mesmo. E a biometria deu só aquele problema que ficou a pessoa que fez umas 30 vezes,  
**Gustavo Akira Uekita:** fora.  
**Luiz Morais:** eu tava querendo mesmo. A gente criou um end point só para ajudar ele, porque rapaz passou dois dias fazendo sem parar lá, mas o resto foi aquelas coisas mais eh pontuais assim que sempre acontece.  
**Henrique Luiz Sousa:** Nesse caso eu não vi a resolução que eh a gente conseguiu fazer ele passar.  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** E como que  
**Luiz Morais:** E isso foi acho foi no seu último dia de férias,  
**Henrique Luiz Sousa:** foi?  
**Luiz Morais:** Henrique. O eh não tava passando de forma nenhuma.  
**Henrique Luiz Sousa:** O caso dele eu até peguei que ele tentou várias vezes,  
**Luiz Morais:** Nenhum.  
**Henrique Luiz Sousa:** né?  
**Luiz Morais:** A gente não tava achando nenhuma nenhum algo diferente dele.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** Simplesmente ele eh não conseguia não não aprovava ele.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** A gente alterou para Alaumi e  
**Henrique Luiz Sousa:** Aí foi.  
**Luiz Morais:** passou  
   
 

### 00:18:38

   
**Henrique Luiz Sousa:** Hum, entendi.  
**Luiz Morais:** isso.  
**Henrique Luiz Sousa:** Tá bom.  
**Gustavo Akira Uekita:** esperado, mas não era tão esperado, mas esperado. conseguiram subir a único para  
**Luiz Morais:** Mas tá esperando. A gente já validou tudo, testou até em produção,  
**Gustavo Akira Uekita:** Pode.  
**Luiz Morais:** testamos até batendo lá no no drive cri tudo. E o LAN falou que ia fazer parametrizações e pra gente poder começar a fazer o rollout. Eh, acho que já tá na hora de cobrar ele. Vou perguntar.  
**Guilherme Malinski:** tá aqui no meu tio Du,  
**Luiz Morais:** É, já tá no ponto lá.  
**Guilherme Malinski:** tá?  
**Luiz Morais:** Boa  
**Guilherme Malinski:** Eu vou mandar ali no canal de risco que a gente tem com eles,  
**Gustavo Akira Uekita:** c\*\*\*\*\*\*.  
**Thiago Lobo Da Silva:** Так.  
**Luiz Morais:** boa.  
**Guilherme Malinski:** só para perguntar quando que eles estão pensando em começar lá para já deixar as pendências anotadas pra gente ir cobrando lá também para terminar logo.  
**Henrique Luiz Sousa:** Boa. É, eu falei com ele na semana passada, precisa, ele falou que precisava ajustar a política e que eles estavam trabalhando para para já essa semana, né, pra gente conseguir fazer o teste, mas depende da liberação ainda.  
   
 

### 00:19:38

   
**Henrique Luiz Sousa:** De qualquer forma, vale sim o um ping neles depois para pra gente ter uma atualização disso.  
**Guilherme Malinski:** Boa puxado.  
**Thiago Lobo Da Silva:** Так.  
**Luiz Morais:** Eh,  
**Guilherme Malinski:** M.  
**Luiz Morais:** o detalhe é que é o único está com esse impedimento aí.  
**Gustavo Akira Uekita:** О.  
**Luiz Morais:** Outra vez aconteceu e voltou do nada. Parece que é só sujeira lá. E aí esse o Thagão pegou para fazer um teste lá porque eles não identificaram  
**Gustavo Akira Uekita:** É realmente intermitência.  
**Luiz Morais:** isso.  
**Gustavo Akira Uekita:** É realmente intermitência. Isso acontece desde o começo, na verdade a gente pensou que tinha sido resolvido uma hora, depois voltou. É um erro intermitente bem chato.  
**Luiz Morais:** é  
**Gustavo Akira Uekita:** Eh, só uma última perguntinha, gente, o que que eu posso puxar? E não tem nada em back to do que eu vi.  
**Luiz Morais:** princípio tem duas coisas braba aí, ó, do stage, o teste de stage da CF e esse impedimento em stage, que ele também é bem brabinho aí. Se o Thagão quiser partir com com Aira por enquanto. Thagão não se aprofundou muito no  
   
 

### 00:20:36

   
**Thiago Lobo Da Silva:** по  
**Luiz Morais:** teste, né? logo pausou para ver se esteja aí  
**Gustavo Akira Uekita:** Hum.  
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** A gente a ideia de bater na bater em stage na único, é pra gente fazer os teste, certo?  
**Luiz Morais:** só pra gente fazer o teste, porque não estamos conseguindo fazer nenhuma biometria eh da Ônic stage.  
**Gustavo Akira Uekita:** Tá? É, é para ver comportamento da Único em stage,  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** certo? Porque se não for se for por uma teste de fluxo, né? Aí eu recomendaria a gente trocar para fazer via Wiremok, tipo assim, se for testar só o fluxo, né? Se alguém precisa testar fluxo,  
**Luiz Morais:** Não,  
**Gustavo Akira Uekita:** etc.  
**Luiz Morais:** mas a gente não consegue nem bater nok. É, antes lá no ainda ainda em tempo de SDK, quando ele inicia, começa a trabalhar,  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** ele não consegue nem fazer a o scanner,  
**Gustavo Akira Uekita:** ah sim. Ah, sim.  
**Luiz Morais:** então fica totalmente impedido.  
**Henrique Luiz Sousa:** né? Aí é só para você ter um pouco de contexto aqui, né?  
   
 

### 00:21:36

   
**Gustavo Akira Uekita:** Угу.  
**Henrique Luiz Sousa:** Como próximos passos, a gente vai executar a migração dos dos nossos front ends lá pro mono de de componentes. Eh, e aí depois a gente tem também a as telas, né, para das experiências de documentoscopia da CAF e dos componentes ali de residência e endereço. Então, eh, depois que você se liberar dessas atividades, acho que já vai ter, já vai ter mais ou menos tempo hábil ali pro pro do Luiz ter avançado um pouquinho ou a gente pode começar a fazer o spike já da das telas de da de documentoscopia e de renda, né?  
**Gustavo Akira Uekita:** Beleza.  
**Henrique Luiz Sousa:** Mas aí as duas t algum bloqueiozinho, né? Me  
**Guilherme Malinski:** de residência já tá pronto, tá para puxar. Só que o único bloqueio é do de migrar o componente para edits lá,  
**Henrique Luiz Sousa:** alguém  
**Guilherme Malinski:** né? Mas teoricamente já dá para começar que já tá bem definido ali como que vai ser a esteirinha. Aí, se você não sei se já dá para adiantar algum spike aí, se você quiser, eu a gente, eu te chamo ali,  
**Gustavo Akira Uekita:** อ  
**Guilherme Malinski:** a gente passa pelas telinhas de como que vai ser ali a experiência para deixar bem claro ali do aí você pode ver, né, o que que dá para antecipar de spike e tal.  
   
 

### 00:23:05

   
**Gustavo Akira Uekita:** Beleza. Eh, eu acho que primeiro vai vir os testes em stage, né? Se o o Thiago quiser passar para mim alguma coisa nesse sentido, mas qualquer coisa eu te chamo. A gente vê esse spike, sim. E em relação a em relação a mandar para pro Widget, vai ter vai ter algumas sim, mas não vai ser totalmente diferente. Então não é não é outra não é outro padrão, é só algumas coisas que diferenciam como router, né, que realmente é um router do browser em vez memória, mas não é nada muito além disso. E última pergunta, a gente tá sem step,  
**Henrique Luiz Sousa:** Ah,  
**Gustavo Akira Uekita:** né?  
**Henrique Luiz Sousa:** você não sabia dessa, né? É, o Rodolfo saiu da Creditas, ele o último dia dele acho que foi dia 17, né? E por enquanto nós,  
**Luiz Morais:** Tá passando rápido aqui.  
**Henrique Luiz Sousa:** é,  
**Luiz Morais:** Yeah.  
**Henrique Luiz Sousa:** por enquanto nós seguiremos sem STF, tá, pessoal? Aí a gente vai tentando organizar aqui com com entre nós, né? Eu vou fazer um pouquinho mais o papel de STF também aqui no time, tentar desbloquear em algumas coisas e contribuir. E a gente qualquer, na na pior das hipóteses, usa o apoio do Aurélio ali e de outros STF também, mas por enquanto seremos nós.  
**Gustavo Akira Uekita:** É só para eu ter certeza mesmo que eu eu vi lá, cadê o Rodolfo? Aí eu não vi mais. Eu falei assim, vou perguntar. Vai que,  
**Henrique Luiz Sousa:** Eh,  
**Gustavo Akira Uekita:** né?  
**Henrique Luiz Sousa:** Rodolfo recebeu uma proposta irrecusável e aí foi embora.  
**Gustavo Akira Uekita:** Justo. Fechou, pessoal.  
**Henrique Luiz Sousa:** Fechou, galera. Bom dia para todos.  
**Luiz Morais:** Valeu.  
**Henrique Luiz Sousa:** Boa semana.  
**Guilherme Malinski:** Valeu,  
**Luiz Morais:** Bom dia,  
**Guilherme Malinski:** galera.  
**Luiz Morais:** pessoal.  
**Guilherme Malinski:** Boa semana.  
**Gustavo Akira Uekita:** Bom dia, pessoal.  
**Henrique Luiz Sousa:** Valeu.  
**Luiz Morais:** Semana.  
**Thiago Lobo Da Silva:** Valeu, No.  
**Luiz Morais:** Ja.  
   
 

### A transcrição foi encerrada após 00:25:06

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr