# **ð Observações**  

 dez. 7, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Leonardo Willers Alves Pinto](mailto:leonardo.willers@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjEyMDdUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?usp=drive_web&tab=t.9x4b2fms6428) 

  
  

### **Resumo**

Atualizações técnicas e estratégias de fallback foram debatidas com planejamento de rollout para dezembro  
  
**Atualizações de Front-end e Endereço**  
Pull requests de troca de garantia e edição de dados estão em code review. Ajustes em endereços incompletos continuam em desenvolvimento para evitar erros na esteira de crédito.  
  
**Correções e Estratégia de Fallback**  
Correções de bugs na esteira foram finalizadas e enviadas para done. A estratégia de fallback inteligente foi discutida para evitar perdas mensais expressivas na originação.  
  
**Planejamento de Rollout e Garantidor**  
O planejamento para o rollout de dezembro foca na análise de conversão por perfil de cliente. A jornada do garantidor e as validações no orquestrador foram alinhadas.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Implementação planejada de fallback inteligente** A adoção do fallback inteligente e o religamento do sistema foram debatidos, ficando condicionados ao refinamento do escopo de negócio e verificação de viabilidade.

  

## **Alinhada**

  - **Escopo de ajustes voltado a first loan** O grupo alinhou que os ajustes da esteira devem ser focados em first loan, deixando as adaptações para topup a cargo da respectiva equipe posteriormente.

  
  

### **Próximas etapas**

  - \[Mariana Munari\] Criar tarefa de alertas: Criar item de trabalho para revisar os alertas presentes no documento PDF compartilhado por Renan.
  - \[Gustavo Bertolino\] Testar fluxo integrado: Validar o comportamento das alterações realizadas no backoffice dentro do orquestrador através de testes de fluxo integrado.
  - \[Leonardo Willers Alves Pinto\] Analisar tarefa de renda: Estudar os detalhes da tarefa de edição de renda que foi atribuída.
  - \[Vinicius Rodrigues\] Orientar sobre tarefa de renda: Fornecer diretrizes adicionais ao Leonardo sobre a execução da tarefa de edição de renda.
  - \[Vinicius Rodrigues\] Obter aprovação de NR: Solicitar que o time de NR aprove o pull request de adequação do subcurso credit analysis. Caso a aprovação não ocorra, escalar a pendência para Tatiana.
  - \[Ronaldo Dias\] Validar política de endereço: Consultar o time de motores sobre a política de endereço e o reaproveitamento dessa regra para o garantidor.
  - \[Ronaldo Dias\] Verificar regras de validação: Confirmar com a equipe de motores se as regras de validação conheça seu cliente foram devidamente implementadas para o garantidor.
  - \[Renato Filippelli\] Refinar fallback inteligente: Colaborar com o refino do escopo de negócio necessário para a ativação do fallback inteligente.

  
  

### **Detalhes**

**Atualizações de Front-end e Edição de Dados**: Mariana Munari reportou que os PRs da troca de garantia e edição de dados no front-end estão em code review e não ficarão visíveis em produção, com exceção do PR de autorização que ainda aguarda aprovação de liderança ([00:05:02](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.pv986x7mqnua)). Tatiana Nogueira questionou se clientes topup conseguem editar endereços, ao que Vinicius Rodrigues e Gustavo Bertolino esclareceram que a edição está bloqueada por Renan no formulário, pois o orquestrador ainda não foi alterado ([00:06:59](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.quus2zl2gwq0)). Gustavo Bertolino informou que o PR do backoffice referente à alteração do ponteiro de renda e à cadeia de validação de renda foi mergeado e habilitado em stage para testes integrados ([00:08:42](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.q2fp6yjfkdq1)). Leonardo Willers Alves Pinto foi atribuído a uma tarefa de edição de renda e receberá mais detalhes de Vinicius Rodrigues no post ([00:09:56](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.r2c6qla5z204)).

-----

**Épico de Endereço Incompleto e Long Products**: Mateus Alcova relatou estar trabalhando no épico de endereço incompleto, criando o PR do backoffice para formalização e testando a obrigatoriedade de preenchimento dos campos. Quanto aos Long Products, Mateus Alcova mencionou ter três PRs em aberto sobre isenção e forçar rejeição quando o endereço estiver incompleto, aguardando retorno de monitores, visto que Henrique respondeu que a ausência de CEP pode retornar erro em vez de rejeição, o que é inválido para a equipe ([00:11:04](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.h4s35gltuidd)). O spike para analisar se o endereço incompleto afeta a esteira antes do IC continua em desenvolvimento por Mateus Alcova ([00:12:26](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.ela392fguqh7)).

-----

**Correções, Análise de Crédito e Controle de Ofertas**: Vinicius Rodrigues informou que a correção do bug de leads que não chegavam à nova esteira foi enviada para done. Vinicius Rodrigues enviou para code review os PRs que travam edição e calculadora no backoffice durante análise de crédito, além do PR de proposal que aguarda aprovação do time de NR ([00:13:36](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.pk69lqiibwpx)). Vinicius Rodrigues concluiu a tarefa de impedir que o usuário visualize a tela de oferta durante análise de crédito, redirecionando-o para o hub, embora exista um cenário em que a tela já estava aberta e o cliente tenta escolher a oferta, resultando em recarregamento e redirecionamento para o hub sem feedback direto ([00:14:53](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.sn9g3k6s1ume)). Ronaldo Dias pontuou que o cenário é de borda e incomum de acontecer ([00:15:51](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.tefx12n74spu)) ([00:17:33](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.yg9a3n29lik3)).

-----

**Cartão de Escolha de Oferta no Hub e Refluxo de Renda**: Vinicius Rodrigues detalhou a tarefa atribuída a Leonardo Willers Alves Pinto para exibir um card de escolha de oferta no hub em cenários de refluxo por edição de renda confirmada. Caso o usuário esteja em análise de crédito, Leonardo Willers Alves Pinto deve garantir que o botão do card de oferta fique desabilitado no hub para impedir avanço indevido ([00:18:17](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.s8qax4k68c8i)). Gustavo Bertolino e Vinicius Rodrigues confirmaram que esses ajustes tratam o fluxo de alteração de renda que exige nova escolha de oferta ([00:19:30](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.8nupy9x9sz4w)).

-----

**Estratégia de Fallback Inteligente**: Ronaldo Dias e Tatiana Nogueira discutiram a implementação do fallback inteligente para evitar a perda mensal de três milhões em originação, mantendo o fallback atual desativado por uma semana para aprendizado ([00:22:53](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.xadm982epa9v)). Ronaldo Dias explicou que o modelo antigo sobrecarrega a mesa com atendimento manual para perfis que não convertem (como rejeitados por crédito ou fraude), propondo reativar o fallback apenas para descartes específicos em formalização, documentos, renda, residência ou vistoria ([00:24:07](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.vtmor3cnz45w)). Tatiana Nogueira organizou uma reunião com Erica, Renato Filippelli e Renan para refinar o escopo de negócio dessa frente ([00:25:25](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.h41cxh1w2o03)).

-----

**Planejamento de Rollout e Análise de Conversão por Perfil**: Tatiana Nogueira e Ronaldo Dias apresentaram o planejamento para o rollout em dezembro, destacando que a conversão global é influenciada pelo efeito mix top, onde clientes topup possuem conversão de trinta por cento ([00:27:28](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.y8w5gpuwxjl9)). Ronaldo Dias destacou que o acompanhamento passou a ser feito perfil a perfil (como ouro não isento) comparando com a esteira antiga, devido à variação de performance trazida por segmentos como garantidor e B2B ([00:28:21](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.y4ucwi856yj5)). Mateus Alcova e Ronaldo Dias abordaram o uso de tags e dashboards no Datadog para monitorar o volume e a conversão de garantidores, cuja conversão atual é baixa ([00:31:14](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.qt0u4punqdjl)).

-----

**Alinhamentos sobre Garantidor e Motores**: Vinicius Rodrigues lembrou de uma pendência anterior com o time de motores relacionada à política de endereço reutilizada para o garantidor, e Ronaldo Dias comprometeu-se a cobrar um retorno desse time ([00:33:11](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.nizyncjdv1k9)). Gustavo Bertolino e Vinicius Rodrigues mencionaram que a validação de KYC e a casquinha da política do garantidor foram criadas, mas exigem uma verificação dupla da implementação das regras no Criel ([00:34:15](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.a8gjp64je976)). Ronaldo Dias concluiu que, após finalizar renda, as prioridades em paralelo serão o fallback inteligente e o retorno do garantidor ([00:36:00](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.7a0v69xgbqi2)).

-----

**Jornada do Topup com Garantidor**: Gustavo Bertolino relatou que Felipe Zonato informou a necessidade de incluir o garantidor na assinatura do topup ([00:37:03](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.nwddjl2ncs30)). Ronaldo Dias esclareceu que o foco atual é o First Loan e que a adaptação do topup possui especificidades e workflow próprio gerenciado por Felipe Zonato e pelo time de NR, embora blocos de cadeias desenvolvidos no orquestrador possam ser reaproveitados por eles ([00:36:00](https://docs.google.com/document/d/136mH_EAQM6DmXwA3pFPFZ5OtajrH9pOgg9mH8WuHA5c/edit?ouid=108913238464406425154#heading=h.7a0v69xgbqi2)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=SA0nJOt5BMYG-XNXjq79DxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 7, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:02:28**

  

**Leonardo Willers Alves Pinto:** M. E aí, Tati?

**Tatiana Nogueira:** Mundo da voltas,

**Leonardo Willers Alves Pinto:** O único de home que sobrou.

**Tatiana Nogueira:** a está de licença, né?

**Leonardo Willers Alves Pinto:** Aí só de É, tem o Kauan também, tem um outro pessoal.

**Tatiana Nogueira:** foi para factory. Você

**Renato Filippelli:** Ho.

**Leonardo Willers Alves Pinto:** E aí, Renato?

**Ronaldo Dias:** Bom dia, galera.

**Mateus Alcova:** Bom dia, pessoal. M.

**Ronaldo Dias:** É muito estranho. O prédio tá muito cheio.

**Tatiana Nogueira:** já cheio?

**Ronaldo Dias:** Eu achei bem mais cheio. Não consegui nem sentar onde eu normalmente eu sentava. Nem você.

**Tatiana Nogueira:** É que mudaram os lugares, eu acho.

**Ronaldo Dias:** Ah, não. Mas tá bem mais cheio. Tá. Tá. Todas as estão cheias ali. Para cá. Ainda tem um pouco de espaço, mas o pessoal ainda não chegou.

**Vinicius Rodrigues:** Op. E aí, pessoal? Bom dia.

**Ronaldo Dias:** Bom dia. Ja.

**Tatiana Nogueira:** Falta o Gustavo. Só, ó, invoquei o homem. Bom dia.

  
  

### **00:05:02**

  

**Tatiana Nogueira:** Falei só falta o Gustavo, mas você chegou. Acho que dá para começar, né? Vamos.

**Gustavo Bertolino:** Bora.

**Ronaldo Dias:** Quem consegue puxar o board pra gente?

**Vinicius Rodrigues:** Posso compartilhar aqui? Eu puxo.

**Ronaldo Dias:** Sha

**Mariana Munari:** Pode deixar que eu puxo que tô com sniper.

**Vinicius Rodrigues:** Ah, verdade. Tem, temos essa nova. Vai lá, Mári.

**Mariana Munari:** Estão vendo aí já?

**Gustavo Bertolino:** Aqui não apareceu ainda, mais

**Mariana Munari:** Tá, pera aí. Agora foi

**Gustavo Bertolino:** Agora foi.

**Mariana Munari:** começando aqui por mim. Eh, eu já vou subir esses PRs que estão aqui em COD review, né, essas tarefas que são a parte da troca de garantia da edição de dados. É só a parte do fronte. E todo nenhum vai ficar visível em produção ainda, tá? E exceto esse aqui que é de autorização, que é a parte da permissão, né, o autorization, que eu ainda não tive o aprove pessoal de liderança, mas já pedi para eles também. E aí eu tô sem tesque no momento porque, como eu tô com sniper e aí eu tô vendo alguns alertas, algumas O Renan deixou alguns, deixou um PDF pra gente fazer uma revisão nos alertas, né?

  
  

### **00:06:59**

  

**Mariana Munari:** Aí eu tô nessa parte. Aí acho que eu vou criar uma tarefa também para manter isso aí. Deixo aqui certinho em desenvolvimento e aí da

**Tatiana Nogueira:** Tá. Ah, o que tem backlog é edição.

**Mariana Munari:** parte é essa tarefa

**Tatiana Nogueira:** Ah, não. Red to dev. Achei que era backlog. Tá bom, boa. Tá bom.

**Mariana Munari:** aqui é aquela parte da do top quando ele quando ele identifica que é uma placa que é top, que aí acho que vai ficar mais paraa frente,

**Tatiana Nogueira:** para não editar.

**Mariana Munari:** né? Uhum.

**Tatiana Nogueira:** Uhum. Eh, mas aí só uma dúvida. Então hoje se chegar um tap para editar o endereço, ele vai conseguir.

**Apresentação de Mariana Munari:** เฮ

**Gustavo Bertolino:** endereço É porque ali é referente a ao né?

**Tatiana Nogueira:** Gente, que barulho é esse? Foi no meu esse barulho?

**Mariana Munari:** Não é aqui. Tirei já.

**Ronaldo Dias:** Acabou o timer.

**Mariana Munari:** É, foi mal.

**Tatiana Nogueira:** Eu fiz uma pergunta, daí foi tempo. Tá, consegue ou não consegue?

  
  

### **00:07:58**

  

**Tatiana Nogueira:** Eu desconcentre foi mal.

**Gustavo Bertolino:** É, eu não eu não tenho essa esse detalhe, tá? Você tá falando de endereço daquele daquele?

**Tatiana Nogueira:** É, se o cliente for top,

**Gustavo Bertolino:** a gente mudar.

**Tatiana Nogueira:** você se o comercial vai conseguir editar o endereço, porque daí eu fico preocupada porque deveria rodar eh o componente de

**Ronaldo Dias:** deveria componente de comprovação.

**Tatiana Nogueira:** comprovação de endereço.

**Vinicius Rodrigues:** Ainda não, tá, Tati.

**Gustavo Bertolino:** É, eu acho que não tá habilitado para popup não,

**Vinicius Rodrigues:** Acho que é é isso.

**Gustavo Bertolino:** essas coisas de edição.

**Tatiana Nogueira:** Ah,

**Ronaldo Dias:** Ah,

**Tatiana Nogueira:** então ótimo.

**Ronaldo Dias:** então é

**Tatiana Nogueira:** Era essa.

**Vinicius Rodrigues:** Inclusive o Renan bloqueou o formulário lá, tá? para não poder editar,

**Tatiana Nogueira:** Ah,

**Vinicius Rodrigues:** porque como eles ainda não alteraram no orquestrador,

**Tatiana Nogueira:** então perfeito.

**Vinicius Rodrigues:** então o front não edita.

**Tatiana Nogueira:** Então eu acho que esse aqui, Mari pode morrer porque vai ser a squad de estruturação, reestruturação que vai viabilizar a edição de endereço paraap.

**Vinicius Rodrigues:** Mas acho que a da Mara é outra coisa,

  
  

### **00:08:42**

  

**Mariana Munari:** É,

**Tatiana Nogueira:** Se é outra coisa.

**Vinicius Rodrigues:** né?

**Mariana Munari:** é placa esse aqui.

**Gustavo Bertolino:** é da Mari referente a asset.

**Tatiana Nogueira:** Ah, tá bom, tá bom. Foi mal, confundido. Beleza.

**Mariana Munari:** Aí da minha parte não tem mais nada por enquanto. Gustavo.

**Vinicius Rodrigues:** بس

**Gustavo Bertolino:** Boa. Esse aí já foi para já foi mergeado, tá? esse do backoffice que tá em code review, que é alterar o ponteiro lá da renda para quando tiver uma alteração de renda informada, o ponteiro ali que nós temos dentro da LAP para referente a à renda, a gente reaponta pra renda alterada e sobrescreve a renda confirmada porque vai rodar de novo a reprficação e a validação de renda. Aí a cadeia ajustada ali de validação de renda também tá em code review. Se puderem dar um uma olhada lá, vai subir desligado e aí tá só habilitado em stage, tá? Eu tô fazendo os testes aqui agora. Eu quero focar nos testes de mais integrado, né, que é eh fazer a alteração ali dentro do backoffice e ver o comportamento ali no orquestrador, tá?

  
  

### **00:09:56**

  

**Gustavo Bertolino:** Então, basicamente isso não vai funcionar para top, só para só só para fã.

**Mariana Munari:** Leonardo.

**Leonardo Willers Alves Pinto:** Pois gente, eh, gente, basicamente eu não me mexi ainda não nem sabia que essa tarefa tava atribuída a mim, tá? Mas eh eu posso dar uma olhada nela. Eh, na sexta o Vini me deu basicamente com banho de loja de alto e depois que a gente terminou só fui resolver umas coisas da Kipom que eu tinha algumas coisas pendentes e aí eu ia até falar: "Vini, depois se você puder só me dar uma orientação, qualquer coisa eu vou puxando."

**Vinicius Rodrigues:** Boa. Eu atribuí essa tesca a você. Eh, no póst dele eu posso dar mais detalhes, tá?

**Gustavo Bertolino:** Eu

**Vinicius Rodrigues:** Mas tem a ver com a edição de renda que a gente tá trabalhando aqui agora.

**Leonardo Willers Alves Pinto:** Fechou?

**Vinicius Rodrigues:** Fechou?

**Mariana Munari:** Marcelinho tá por aí.

**Gustavo Bertolino:** acho que ele não chegou ainda não.

**Mateus Alcova:** É, acho que não chegou ainda não. Ah, tá.

**Ronaldo Dias:** Chegou, chegou.

  
  

### **00:11:04**

  

**Mariana Munari:** Eu

**Ronaldo Dias:** Ele está sa quer falar.

**Mateus Alcova:** M.

**Mariana Munari:** vou posso pular depois volto melhor.

**Ronaldo Dias:** Tô só olhando algumas coisas lá.

**Gustavo Bertolino:** Pode seguir. Depois ele fala, mano.

**Ronaldo Dias:** É, ele o Marcelinho tá focado no no incidente que tá rolando lá, então tá tranquilo aqui,

**Mariana Munari:** Угу.

**Ronaldo Dias:** gente.

**Mateus Alcova:** Bom, galera, do meu lado, então, eu tô com épico sobre o endereço incompleto, né? no início da esteira a gente deixar seguir, né, e se resolver de forma manual ali com comprovante. Eh, eu criei a PR do backoffice, eh, que a tarefa ali de formalização. Eu só tô, eh, testando aqui se tá tudo certinho ali. Basicamente é deixar todos os campos ali.

**Mariana Munari:** e

**Mateus Alcova:** o formulário, claro, o complemento não, mas como obrigatório e para não salvar eh endereço, faltando algum dado. Eh, sobre o Long Products ali, eh, eu já também tenho algum Ah, acho que são três PRs em aberto sobre o o Long Products, que é a parte da isenção ali, e, eh, a gente forçar um rejecto, eh, o endereço esteja completo, tá?

  
  

### **00:12:26**

  

**Mateus Alcova:** Ainda vou iniciar os testes para essa parte também. E aí, em paralelo, galera, eu tô tirando dúvidas com montores sobre isso aí. Eh, tá pendente eles me responderem ainda, mas o Henrique na quinta tarde, final do dia, ele já me respondeu que eh eh deu uma política, não ficou claro qual é a política ainda, mas acho que é de isenção de endereço, que se o F tiver faltando, ela acaba retornando o error ao invés de reject. E erro pra gente não é válido, né? Eh, tem como no L progress a gente ir para um outro caminho, né? Eh, forçar os o reject para esse lado, mas eh se ele demorar para responder, eu acho que não vai ter jeito, né? Eh, sobre isso aí. E então, por isso que o Spike ali ainda tá em dev, tá? A ideia do spike é levantar na esteira inteira se eh eh se o endereço incompleto do cliente pode afetar em algo. A gente não pode deixar passar até aqui o IC, né? E é isso.

  
  

### **00:13:36**

  

**Mariana Munari:** São as mesmas. Eu não sei.

**Renato Filippelli:** Não tenho atualização sobre isso.

**Vinicius Rodrigues:** Boa. Eh, esse aqui tá to pro, na verdade, pode mandar para Doni. É um, é uma correção de um bop que a gente teve na sexta, de alguns de os leaders não estarem chegando na nova esteira. já corrigiu. Eh, em code review, eu já mandei a a eh para code review os PRs que travam a edição e a calculadora no backoffice, né, caso o lead esteja em análise de crédito. Eh, e aí o do proposal, que é aquela de adequar o subcurso credit análisis, tá em tá em code review desde sexta, mas eu tô aguardando o o time de NR aprovar, tá? deu um ping neles de novo e aí mais tarde, se eles não aprovarem eu pingo de novo. Ou então tento escalar isso ou então passo para Tat. Boa. Eh, e por fim, a que tá em desenvolvimento, na verdade tá até pronta, que é a gente não deixar o us o o usuário ver a tela de oferta caso seja análise de crédito.

  
  

### **00:14:53**

  

**Vinicius Rodrigues:** Daí eu já fiz tudo. eh seress a tela de oferta, enquanto tiver anális de teste, ele vai ser redirecionado para outra outra tarefa ou para hub, né, se se tiverem processando dados. Só tem um detalhe nessa tarefa que é caso ele esteja com a tela parada e nesse meio tempo alguém ele for para análise de crédito, se ele escolheu uma oferta, a gente não tem como não tem como dar um feedback para ele de que ele não pode escolher a oferta naquele momento, porque o Will ele não tá preparado para esse tipo de situação. Então o que o que vai acontecer geralmente quando quando ele pega esse erro no post escolher a oferta, a tela recarrega. no que recarrega, ele ele para de redirecionar paraa tela de oferta porque foi a regra que a regra que a gente adicionou e aí ele vai para algum lugar. Então a gente pode talvez no pós dele entender melhor o que fazer com isso, só mas aí a gente a gente se alinha, mas pelo menos funciona, tá? Aí ele não consegue escolher de não consegue escolher oferta se tiver em crédito.

  
  

### **00:15:51**

  

**Ronaldo Dias:** A experiência talvez não tá o ideal, mas ele não deixa fazer coisa errada, né?

**Vinicius Rodrigues:** Não deixa. É exato.

**Ronaldo Dias:** Eh, será que nesse caso eu pitacando aqui no no no lugar do Raul, mas será que nesse caso não seria melhor ele cair para pra hube. Estamos analisando sua proposta aquela mensagem padrão de quando ele não tem uma ação disponível,

**Tatiana Nogueira:** По

**Vinicius Rodrigues:** Uhum. Perfeito.

**Ronaldo Dias:** sabe?

**Vinicius Rodrigues:** É, vai, não, ele vai, ele vai, se ele tentar acessar a tela de oferta em qualquer situação que tiver em crédito,

**Ronaldo Dias:** Abre.

**Vinicius Rodrigues:** ele vai para huba, isso já vai acontecer. Esse detalhe que eu comentei é quando a tela de oferta já tava aberta e aí ele ficou em análise de crédito nesse nesse intervalo. Então, a tela tá lá parada. Se ele tentar escolher uma oferta, algo, ele a gente tem que rejeitar. Então é para quem tava com a tela free eh já aberta e ele tenta escolher uma tenta

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** escolher uma oferta nesse nesse meio tempo, sabe?

  
  

### **00:16:41**

  

**Gustavo Bertolino:** a tela já tá off porque o o step já avançou,

**Ronaldo Dias:** Tá.

**Gustavo Bertolino:** certo? Ele já tá na análise de crédito, a reanálise,

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Ah, é, na prática não vai acontecer porque a gente vai cancelar essa.

**Gustavo Bertolino:** É tipo, eu eu acho que no momento que ele que ele enviar ali,

**Vinicius Rodrigues:** É, não, mas é

**Gustavo Bertolino:** não vai, o front vai entender que o step não é mais aquele e aí vai recusar, né?

**Vinicius Rodrigues:** então vai recusar.

**Gustavo Bertolino:** Por quê?

**Vinicius Rodrigues:** Só não só não tem feedback pro cliente porque a tela tava aberta, entende? Esse é o detalhe. Mas aí vai, ele não, ele vai,

**Ronaldo Dias:** E

**Vinicius Rodrigues:** ele vai para algum lugar daí, daí em diante, tá? Eh, a oferta não vai ser escolhida e ele deve voltar para huber.

**Ronaldo Dias:** Esse já é um comportamento que já pode acontecer hoje, porque ele pode estar completando step com a IA no WhatsApp, por exemplo, e ele pode tá com a tela parada num step anterior.

**Vinicius Rodrigues:** Uhum.

  
  

### **00:17:33**

  

**Ronaldo Dias:** Eh, se não salva não, acho que é o fim do mundo, tá?

**Vinicius Rodrigues:** É exato,

**Ronaldo Dias:** Eu acho que é bem de case acontecer,

**Vinicius Rodrigues:** exato isso.

**Ronaldo Dias:** então não travaria por conta disso necessariamente.

**Gustavo Bertolino:** Eu

**Ronaldo Dias:** Acho que é legal a gente pensar porque não não importante não travar o cliente, mas eu acho que é um é um cenário mais de bord ali meio menos comum de acontecer.

**Vinicius Rodrigues:** Perfeito. Exato.

**Gustavo Bertolino:** acho que ele vai ficar processando dados e aí talvez ele caia naquela naquela tela de erro,

**Ronaldo Dias:** É

**Gustavo Bertolino:** né?

**Mariana Munari:** M.

**Gustavo Bertolino:** Yeah.

**Vinicius Rodrigues:** Hum.

**Gustavo Bertolino:** Porque a hub não tem nenhum mapeamento para pro step de de de an de

**Vinicius Rodrigues:** Temos. Hoje a gente tem isso,

**Gustavo Bertolino:** crédito.

**Vinicius Rodrigues:** inclusive é é a tarefa do do Léo que eu passei para ele.

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** Eh, para,

**Gustavo Bertolino:** então então ele vai ser redirecionado para para essa

**Vinicius Rodrigues:** para. Pode falar, Gas.

**Gustavo Bertolino:** tela.

**Vinicius Rodrigues:** Então, exato, exatamente.

**Gustavo Bertolino:** É, acho que

  
  

### **00:18:17**

  

**Vinicius Rodrigues:** Só ele só é só não tem feedback ali falando, putz, não deu para escolher a oferta agora. Mas ele ele vai recarregar, ele vai para algum lugar.

**Gustavo Bertolino:** pronto.

**Vinicius Rodrigues:** Aí que aí já entrando na tarefa do Léo, eh, o a gente passou a exibir na hub um cardzinho paraa escolha de oferta, porque para atender aquele cenário de refluxo de oferta, né, que quando a usuário é pendenciado na edição de renda confirmada. Eh, então a tela então eh eh o card de escolha sua oferta, ele já para quem não passou por refluxo, né? Sempre vai vir ali finalizada, completada. Porém, agora nesse novo cenário que a gente adicionou, eh, a tarefa vai ficar pendente porque a gente reabriu a tela de oferta. E perceba, não é um refluxo como como a Hub tá esperando, é só a tarefa que foi reaberta pela pel essa pel essa chain de de edição de de renda. Eh, daí que que que qual qual qual qual qual que é a tarefa do Léo? Eh, eh, se tiver em análise de crédito, não deixar o usuário eh selecionar aquele cardzinho de oferta, aparecer em análise de crédito, alguma coisa assim.

  
  

### **00:19:30**

  

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Aí a gente pode tentar pensar na melhor mensagem, só para garantir de que caso o usuário seja redirecionado paraa hubo, ele não conseguia avançar pra oferta, né? O o botão vai ficar desabilitado para ele na hub. Eh, Renato, é porque mudou um pouco, Renato. Eh, agora a gente redireciona o usuário paraa tela de oferta. eh caso eu aconteça uma medição de renda confirmada. Então, o usuário escolheu a oferta na primeira vez, mas lá na frente perceberam que a renda que ele informou, na verdade, é um pouco eles confiam uma renda um pouco menor do que o usuário forneceu. Aí a gente precisa mandar ele pra tela de oferta. E aí para fazer isso da forma mais adequada, o que que a gente fez? a gente tratou isso como refluxo. Então, na hubia escolher a oferta novamente. Aí quando ele selecionar, né, vai ter aquela tela intermediária que fala: "Pô, alteramos sua renda, você precisa escolher uma nova oferta". E daí redireciona ele pra tela, a tela de oferta que a gente já conhece, tá?

  
  

### **00:20:37**

  

**Vinicius Rodrigues:** Então, teve essa adição da desse cardzinho aí na hub.

**Gustavo Bertolino:** É, e tem o detalhe de a gente bloquear isso caso esteja em reanálise de crédito, né?

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** esses aí da hub do edit do cliente.

**Vinicius Rodrigues:** Perfeito. Iso.

**Ronaldo Dias:** Boa. Acho que passamos todo mundo, né, galera? Só para me ajudar me localizar melhor aqui, pessoal. Eh, da parte de edição de renda, a gente tem o Vini fazendo os testes. Desculpa, não, Vini não, o Gus fazendo teste do fluxo. Nossa, a internet tá bem ruim aqui. Vocês estão me ouvindo?

**Gustavo Bertolino:** Vamos ouvindo.

**Vinicius Rodrigues:** Super bem.

**Ronaldo Dias:** Tá beleza, porque tá todo mundo travado. Eh, o Gus fazendo o teste do fluxo, uma tarefa em aberto, eh, que é esse tratamento que a gente falou agora da hub. Eh, tem mais algum algum outro ponto que a gente ainda precisa ver dessa parte que o Renan até tinha colocado uma perspectiva de algo um pouquinho mais paraa frente que a gente entregaria, mas eu não tô vendo muito mais tarefas nos dão em execução ali.

  
  

### **00:22:01**

  

**Ronaldo Dias:** Tem mais coisas pra gente fazer depois do que tá em aberto aqui?

**Gustavo Bertolino:** É, eu acho que teria a troca da garantia, mas não, aí não envolve renda. De renda eu acho que já tá bem,

**Ronaldo Dias:** Não, de ainda.

**Gustavo Bertolino:** já tá bem eh bem completo, tá, Ronaldo?

**Ronaldo Dias:** Tá legal. Aí é de garantia. A gente tem o front mais avançado e o o back acho que é onde a gente tem o maior desafio ali, mas ele em teoria surfa um pouco do que a gente aprendeu aqui com a renda, né?

**Gustavo Bertolino:** É, exatamente. Acho que daria para aproveitar bastante a o padrão ali de refluxo, tá?

**Ronaldo Dias:** pelo menos a parte de

**Gustavo Bertolino:** é que refluxo é refluxo de troca de garantia volta desde a análise de crédito, então é um pouco mais mais exaustivo.

**Ronaldo Dias:** Exato. Mas pelos a parte de oferta, recálculo de condições, análise de crédito, as coisas a gente meio que fez agora também. A gente já meio que tem um caminho das pedras,

**Gustavo Bertolino:** É isso.

  
  

### **00:22:53**

  

**Ronaldo Dias:** né?

**Gustavo Bertolino:** Com troca de situação profissional, né, que faz parte desse bloco de eh de refluxo de renda, ele também faz algo parecido. volta também paraa reanálise de crédito e vai executar a validação de renda e depois o a represação ali logo em seguida. Então, serve como parâmetro também,

**Ronaldo Dias:** Boa,

**Gustavo Bertolino:** tá?

**Ronaldo Dias:** boa. E aí, galera, a gente deve, acho que a Tati tava comentando que mandou aqui que é fallback inteligente e garantidor. Então, o que que acho que dá pra gente pensar? Acho que para hoje acho que segue ainda a parte de renda, porque a gente tem que finalizar, né, a renda e troca de garantia. Eh, mas o fall inteligente, talvez eu acho que já eu tentaria já paralisar, principalmente que agora estamos com com reforços. Eh, aí eu o Renato me perguntando de algumas tarefas de home se fazia, vale a pena continuar ou não. já te adiantando, Renato. Talvez seria uma boa se você conseguisse eh focar pra gente nessa parte do fall inteligente, tá? Eh, mas a gente precisa refinar.

  
  

### **00:24:07**

  

**Ronaldo Dias:** Eu discuti um pouco na semana passada com o Renan do que poderia ser melhor ali, só para dar contexto para todo mundo que é o FBEC inteligente, tá? Hoje a gente tá qualquer descarte da LAP é tiga o fall antiga, né? ativo fallback na ester antiga, a gente como vamos começar a escalar, a mesa, a antiga não dá conta do modelo atual de fall porque ele demanda um um atendimento manual eh grande, cai direto para um consultor atender, tá? Eh, só que tem muitos milhões ali no cenário atual, a gente perde por mês 3 milhões de originação se a gente não tivesse o fall. Então, o que que a gente pensou? a gente tá com fall desligado essa semana para aprender como que se comporta sem ele, mas a ideia é poder ligar ele na sequência, mas ligar ele inteligente, o que seria inteligente, o fall do cliente, por exemplo, que foi negado em crédito, fraude, eh, não escolheu proposta, sei lá, esses fallbacks, esses clientes não convertem, eh, eles não fecham, eles não têm interesse, tudo mais. Então assim, jogar prestira antiga é só jogar volume para lá, que eles não não estão fechando, ninguém tá fechando desses.

  
  

### **00:25:25**

  

**Ronaldo Dias:** O cliente que fecha é o cliente que foi eh descartado em formalização, descartado nas etapas de documento de documento, renda, residência, vistoria. Esses são os que estão fechando. Então, a ideia que a gente pensou foi eh tentar matar dois colores com uma cajada só, uma cajada só, ter motivos de descarte, que já era um anseio que a gente já tinha anteriormente, e poder ativar o fall. só quando tem um determinado motivo. Aí tem um trabalho aqui de estudo de como que a gente estrutura motivos de descarte, que foi uma batalha que a gente cortou lá atrás, e depois pensar em como que a gente faz esse white, essa a low list de motivos que eu faço fallback. Eu eu sugeri uma low list, tá? Tipo motivo X, YZ, eu revivo L na est antiga. Qualquer outro eu descarto, tá? Mas aí pode falar, T.

**Tatiana Nogueira:** Eu só queria falar, eu tinha falado com o Renato hoje mais cedo também sobre ele ajudar nisso. A gente tem um papo agora de manhã, eu, a Érica, daí eu coloquei o Renato, o Renan, não sei se vai chegar tempo, pra gente já dar uma refinada ali em escopo de negócio e aí a gente pode puxar o refinamento depois.

  
  

### **00:26:38**

  

**Tatiana Nogueira:** Aí o Renato me ajuda a liberar essa frente aí para porque daí pessoal a ideia é a gente ficar com o FBEC desligado uma semana. A gente se ligou na quinta, então a ideia era religar na quinta, mas já com esse fbaec inteligente. Vamos ver se é viável, tá? Mas esse era o plano, o plano, tá? Qualquer coisa a gente religa o fall normal e depois faz o inteligente. Eh,

**Gustavo Bertolino:** M.

**Tatiana Nogueira:** então Daí é legal a gente fechar hoje, Renato, escopo para trazer pro time no refinamento. Aí, a outra coisa que eu queria falar, hoje à tarde a gente tem uma agenda de planning, o Ronaldo deu bastante contexto aqui, mas eu queria dar um contexto geral para vocês de que em que pé estamos. A gente tá falando muito de rollout já agora em dezembro, então não sei quanto vocês estão a par. Então eu queria trazer para vocês o planejamento, né, como que a gente tá se organizando para isso. Eh, porque a gente depende de vocês para isso acontecer também.

  
  

### **00:27:28**

  

**Tatiana Nogueira:** Eh, então acho que é legal estar todo mundo na mesma página, a gente compartilhar um pouquinho dos resultados, que acho que faz um tempo que a gente não traz, então talvez não vai ser nem planing, vai ser mais um bate-papo pra gente eh discutir como é que estamos e próximos passos aqui.

**Gustavo Bertolino:** Pelo que eu vi,

**Tatiana Nogueira:** Yes.

**Gustavo Bertolino:** a o volume diário já passou o o fluxo de crédito para pago,

**Mateus Alcova:** Ч.

**Gustavo Bertolino:** já passou o volume da esteira, né? O percentual da esteira, né?

**Tatiana Nogueira:** O a conversão você diz é para é porque daí é meio ilusório isso.

**Gustavo Bertolino:** É conversão.

**Tatiana Nogueira:** Eu vou vou mostrar para vocês mais tarde, tá?

**Gustavo Bertolino:** Ah, não.

**Tatiana Nogueira:** É porque a gente tá com a gente tá com perfis que convertem muito bem, o perfil ouro, não isentos e e top principalmente que a externa ainda tá performando pior, então parece que a gente tá melhor que a esteira atual, só que quando a gente coloca garantidor e B2B eles jogam para baixo, entendeu? Então como a gente ainda não tem garantidor e B2B, parece que a gente tá muito melhor que a esteira atual.

  
  

### **00:28:21**

  

**Ronaldo Dias:** muito aí eu vou passar para vocês a

**Tatiana Nogueira:** Aí eu vou mostrar para vocês detalhadinho os números, mas a gente tá indo super bem,

**Ronaldo Dias:** gente

**Tatiana Nogueira:** tá? Perfil ouro não isent já tá performando super bem. Top nem se fala. Eh, o problema tá um pouquinho do que externo, mas eu tô esperança que essa semana vai melhorar. E aí vamos ver como que vai entrar a Bitb garantidor. É isso, tá? Mas acho que estamos bem, vai no geral. M.

**Ronaldo Dias:** é acho que só é o que a tá explicando aqui, gente. O pessoal chama de efeito mix top. ele converte 30%. É uma conversão absurda, assim. Eh,

**Mateus Alcova:** Caraca.

**Ronaldo Dias:** e aí como a gente tá com 100% do top, ai meu Deus, esqueci o nome. Eh,

**Tatiana Nogueira:** com CCB mãe.

**Ronaldo Dias:** qual que é o top com CCB mãe?

**Tatiana Nogueira:** Com CCB mãe sem tá só assim.

**Ronaldo Dias:** Isso, topup com CCB mãe.

**Tatiana Nogueira:** Yeah.

**Ronaldo Dias:** Então, a gente tem um volume considerável de top.

  
  

### **00:29:11**

  

**Ronaldo Dias:** Eh, e aí esse volume de top, ele puxa o o a média dos nossos 5% para cima, que a gente tá com 5% do tráfego. Esse 5% converte 5, 6% na média, só que como tem 30, puxa a média lá para 9% quando a gente vê a conversão. Então a gente tá acompanhando muito mais agora, não mais a conversão geral, mas a conversão perfil a perfil. E aí é o que a Tati falou, né? Então, a gente tem perfil que é um que tem características comparáveis, então sei lá, o perfil ouro, não isento e tudo mais. Eh, a gente olha esse perfil com este sistema antiga. O RID declarou TK lá no deform, a gente compara um com o outro, eh, e o top com top, tá? Então, e os outros a gente ainda não tem, então a gente ainda não tá Eh, comparando. Exatamente. Mas é a forma como a gente, talvez a gente tenha precise até para pro rollout, talvez mudar um pouco a forma como a gente tá rolloutando, porque hoje a gente rola um percentual de quem saiu pré-aprovado.

  
  

### **00:30:13**

  

**Ronaldo Dias:** Mas talvez a gente tenha que fazer um negócio do tipo, putz, tá todo mundo performando bem, mas sei lá, colocamos garantidor no ar e o garantidor não tá performando bem. Talvez a gente vai ter que ter algum truque ali para eh segmentar. Eu sei que garantidor tem a problemática. a gente descobre ele mais tarde na esteira, mas a gente vai ter que pensar nuns bem bolados ali. Se algum perfil performar melhor ou pior que o outro, tá? E não tiver tão equivalente.

**Mateus Alcova:** Ronaldo, como assim mais tarde na esteira? Eh, sobre o garantidor, no caso.

**Ronaldo Dias:** É que ele o garantidor a gente já, garantidor a gente já vê quando ele já está na esteira nova.

**Mateus Alcova:** Ah, tá. Você quer ver bem antes,

**Ronaldo Dias:** É,

**Mateus Alcova:** né? Entendi.

**Ronaldo Dias:** se fosse bem antes era melhor,

**Mateus Alcova:** Tipo lá no leader.

**Ronaldo Dias:** porque ele é,

**Mateus Alcova:** Entendi. OK. Eh,

**Ronaldo Dias:** mas eh talvez seja um caminho,

**Mateus Alcova:** hum.

**Ronaldo Dias:** tipo, vai deixar ele entrar, vai rodar, talvez a gente só muda a mensagem porque hoje hoje a gente tá dando uma mensagem de erro aí talvez é o cenário, tipo, parece faz vai podemos fazer fazer fazer parte da jornada e deixar ele seguir, sabe?

  
  

### **00:31:14**

  

**Ronaldo Dias:** alguma coisa de um jeito um pouquinho melhor. Se for necessário, eu tô partindo do pressuposto que garantidor vai entrar e que não performou igual é na antiga, tá? Pode ser que seja melhor, pode ser que seja igual, pode ser que seja, sei lá, vários cenários. Só vamos descobrir quando a gente colocar no ar. Exatamente. Tá?

**Mateus Alcova:** Boa. Na época que a gente pausou o garantidor, pelo menos bem no início da esteira, né, quando ele é rejeitado ali no na política de de dono do veículo, né? Eh, a gente colocou a tag pelo menos, tá, Ronaldo? Is isso tá em PR.

**Ronaldo Dias:** Ah, legal.

**Mateus Alcova:** Daria para fazer uma carry para ver quantos leads passaram assim, porque o datadog é 7 dias, né? Então,

**Ronaldo Dias:** O,

**Mateus Alcova:** para ter uma uma noção de massa de usuários, né,

**Ronaldo Dias:** e é o o dashboard

**Mateus Alcova:** do garantidor em si. Yeah.

**Ronaldo Dias:** clandestin, ele até segmenta quanto que vem de de garantidor. É uns 20 e poucos por%, eu acho, de garantidor.

  
  

### **00:32:04**

  

**Ronaldo Dias:** Eh, o triste é que quase nenhum desses leads que a gente tá dando fallback de garantidor converte, né? conversão do caradidor é bem ruim. Então esse é um ponto.

**Gustavo Bertolino:** Como que você pega essa essa marcação? Você pega da onde? de garantidor.

**Ronaldo Dias:** Eu pego pelo evento de step completed, o approved na verdade é o approved do vehicle ownership validation, coisa do tipo ali. Eh, eu uso isso até para segmentar a conversão, porque como a gente colocou rodando em paralelo, a escolha da proposta em paralelo essa política. Eh, só que esses leads não são elegíveis. Então, o que que eu faço? Eu pego quem tem o step pending de proposal choice, mas eu removo quem tem o step, quem não tem o step approved do vehicle ownership.

**Gustavo Bertolino:** da política. Yeah.

**Ronaldo Dias:** Yeah.

**Gustavo Bertolino:** M.

**Ronaldo Dias:** E aí eu sei que esse é o público que em teoria é apto para rodar na nova esteira atualmente. É a forma que a gente usa para ver conversão de quem chegou na proposta topo de funil até o final, tá?

  
  

### **00:33:11**

  

**Gustavo Bertolino:** M.

**Ronaldo Dias:** Mas é isso, mas à tarde a gente dá mais detalhes para vocês ali, tá galera?

**Vinicius Rodrigues:** Ronaldo, só um ponto,

**Ronaldo Dias:** Pode falar aí,

**Vinicius Rodrigues:** eh,

**Ronaldo Dias:** Ven.

**Vinicius Rodrigues:** a T botou ali que então prioritária é fallback inteligente, na sequência Garantidor. Um bloque que a gente encontrou em garantidor eh semanas atrás foi a política de de endereço que a gente quer usar tanto pro garante, que a gente hoje usa pro solicitante, que quer reaproveitar pro garantidor. Isso ficou pendente com o time de motores, tá? Aí acho que vale só eh relembrá-las ali,

**Ronaldo Dias:** Tá.

**Vinicius Rodrigues:** pedir um um retorno sobre como ficou isso.

**Ronaldo Dias:** Tá, eu já vou marcar no meu meu tido list aqui, dou uma cutucada neles para ver se eles já ajustaram e se não priorizar isso aí pra gente já resolver de motores só tem só tinha esse ponto, né? Não tinha mais nenhum o que a gente precisava

**Vinicius Rodrigues:** Exato.

**Ronaldo Dias:** olhar.

**Vinicius Rodrigues:** Acho que é de motores. Acho que era só essa aqui.

  
  

### **00:34:15**

  

**Ronaldo Dias:** No your customer.

**Vinicius Rodrigues:** É uma,

**Ronaldo Dias:** No customer a gente roda pros dois.

**Vinicius Rodrigues:** é, é, mas ela vai est dentro da política de garantidor.

**Gustavo Bertolino:** Não, ela é ela vai est dentro da política de garantidor e vai rodar essa validação de de ne customer também para garantidor,

**Ronaldo Dias:** Tá.

**Gustavo Bertolino:** tá?

**Ronaldo Dias:** Ah, perfeito.

**Gustavo Bertolino:** Foi o foi combinando

**Mateus Alcova:** A a própria a própria política dele já foi feita, então, por motores daí.

**Gustavo Bertolino:** a política de garantidora.

**Mateus Alcova:** Ah,

**Gustavo Bertolino:** Entendo que eles já fizeram essa implementação lá do lado deles,

**Vinicius Rodrigues:** É, é, mas eu não tô l não tô.

**Gustavo Bertolino:** mas a gente pode fazer,

**Vinicius Rodrigues:** É,

**Gustavo Bertolino:** a gente pode fazer um double check porque a gente interrompeu, né?

**Vinicius Rodrigues:** é,

**Mateus Alcova:** né?

**Vinicius Rodrigues:** então eles criaram a casquinha, né? Já tem nome, tem tudo, mas eu não sei se eles terminaram a de implementar as regras no criel. Acho que é outra coisa que também que tem que pingar com eles.

**Gustavo Bertolino:** É, né?

**Ronaldo Dias:** É Vou garantir aqui, vou perguntar.

  
  

### **00:34:59**

  

**Gustavo Bertolino:** Tem algumas trades lá no Boa.

**Ronaldo Dias:** Eu acho que essa parte tá feita, tá? Porque não faria sentido.

**Gustavo Bertolino:** Tem,

**Ronaldo Dias:** A gente pausou aqui por outras demandas, mas eles não teriam por ter pausado lá,

**Gustavo Bertolino:** é, eles poderiam finalizar,

**Ronaldo Dias:** né? É.

**Gustavo Bertolino:** mas tem algumas trads lá no canal de tempo e garantidor que dá para dá para retomar esses assuntos, tá, Ronaldo? caso você queira deixar ali separado.

**Ronaldo Dias:** Legal. Boa. Então, fechou, turma. Então, acho que a tarde a gente tem o papo ali para mostrar para vocês. Eh, e acho que o desafio é finalizando renda, a gente ainda vai seguir com alguns assuntos em paralelo, porque tem bastante coisa, mas a toque de caixa aqui pra gente lidar, tá bom? Sei que não é o melhor dos caminhos aí, mas o, querendo ou não, o time é tá grande também, né? Então, a gente vai querer não ter mais assuntos circulando ao mesmo tempo. Aqui não tem muito como fugir. Fechou?

  
  

### **00:36:00**

  

**Gustavo Bertolino:** Beleza.

**Ronaldo Dias:** E aí, num primeiro momento, o que a gente deve ter é finalizando renda e troca de garantia ou em paralelo a isso, na medida do possível ali, vai ter o fall inteligente e vai ter a volta do garantidor, tá? E talvez a gente tenha um desafio porque a gente deve priorizar alguns outros temas lá via CJ2 e aí de certa forma a gente sabe que acaba afetando um pouco aqui com review, com texto, coisas assim. Tá, mas tentei.

**Gustavo Bertolino:** E esse fluxo do Desculpa,

**Ronaldo Dias:** Pode falar, pode falar,

**Gustavo Bertolino:** pode terminar esse fluxo

**Ronaldo Dias:** pode falar. Não, eu só, só comentei que eu tentei, tá internet aqui, foi mal. Tentei que jogar temas que não tenham muito, que eles talvez tivessem mais autonomia, tá? Mas pode falar, desculpa aí.

**Gustavo Bertolino:** é a jornada do do garantidor, a gente vai ter top ali incluso? Eu acredito que não, né, nesse primeiro né,

**Ronaldo Dias:** Não, só fila. Só fchilo pra gente, tá? garantidor vai ser uma adaptação feita por NR para para funcionar.

  
  

### **00:37:03**

  

**Gustavo Bertolino:** porque o Felipe Felipe Zonato me boa.

**Ronaldo Dias:** Então não precisem não precisa se preocupar nela.

**Gustavo Bertolino:** É porque o Felipe Zonato me pingou aqui falando que eles vão ter que incluir o garantidor ali no na assinatura. Então eu tô entendendo que eles vão também já meio que iniciar a jornada do topup para incluir garantidor também.

**Ronaldo Dias:** Exato. Eh, esse é um trabalho que já tá mapeado lá também. E aí a gente já avisou, tá, tipo, aqui o foco é first low, tipo, esse é um caso que mexe muito no fluxo,

**Gustavo Bertolino:** О.

**Ronaldo Dias:** cada um tem seu workflow, vai gerar um retrabalho. Top deve surfar benefício, obviamente do que a gente implementa aqui, mas tem as suas especificidades, né? Então, a isso eles vão ter que lidar por lá, tá? Então, eh, os ajustes que a gente fizer tem que ser para first low, tá?

**Gustavo Bertolino:** Boa. É, do ponto de vista boa.

**Ronaldo Dias:** E aí eles devem procurar a gente depois para ver como que o que adapta para funcionar para top.

**Gustavo Bertolino:** Só para fechar, do ponto de vista de implementação ali no orquestrador, a gente tá fazendo blocos de cadeias que eles podem reaproveitar no no workflow deles, então fica fica mais flexível para eles também.

**Ronaldo Dias:** Ah, boa. Show de bola, galera. Preciso partir aqui. Eh, à tarde nós falamos de novo. Belê? Valeu, turma.

**Gustavo Bertolino:** Valeu, pessoal.

**Ronaldo Dias:** Bom trabalho aí.

**Gustavo Bertolino:** Bom trabalho.

  
  

### **A transcrição foi encerrada após 00:38:28**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr