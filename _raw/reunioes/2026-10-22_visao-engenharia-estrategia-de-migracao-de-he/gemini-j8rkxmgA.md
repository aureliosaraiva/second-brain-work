# **ð Observações**  

 out. 22, 2026

## **\[Visão engenharia\] estrategia de migração de HE**

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com)

Anexos [\[Visão engenharia\] estrategia de migração de HE](https://calendar.google.com/calendar/event?eid=M2h2MG1pNDZjdWVoZjZsdHZnZ3YyZGlrNTAgcm9uYWxkby5kaWFzQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?usp=drive_web&tab=t.yz8j3mitb7xo) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/1ayCGhLxYkmV3v6cH-kQUItcUUv5fXdt8EVdVp928N_0/edit?usp=meet_tnfm_email) 

  
  

### **Resumo**

Reunião discutiu estratégias para migração do Home Equity e definiu abordagem híbrida com foco na conversão.  
  
**Estratégia do Caminho C**  
Adotou-se o Caminho C para migrar a etapa de oferta para a esteira nova logo após o formulário de captura.  
  
**Desenho Técnico e Escopo**  
Bifurcação do fluxo ocorrerá após a qualificação mantendo contratos e minutador inalterados na esteira antiga.  
  
**Migração e Pós-Emissão**  
Etapas de pós-emissão permanecerão manuais enquanto o time foca na entrega do bloco restante.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção de estratégia macro híbrida para migração** Ficou acordado seguir a estratégia macro híbrida, mantendo o Lead Form e as etapas pós-proposta no legado e introduzindo a tela de oferta na esteira nova.
  - **Divisão de responsabilidade de conversão pós-entrega** Ficou acordado que o time de Catálogo e Home assumirá a evolução e otimização de conversão da primeira entrega, liberando o time de modernização para focar no bloco principal.
  - **Manutenção do fluxo legado para etapas pós-emissão** Ficou decidido que todas as etapas a partir da emissão do contrato, incluindo onboarding e desembolso, permanecerão na estrutura legada atual para evitar um grande big bang.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva, Ronaldo Dias, Eduardo Maçan, Renato Filippelli\] Apresentar Estratégia Migração: Apresentar o desenho da estratégia macro do projeto de migração da esteira na próxima reunião mensal.
  - \[Ronaldo Dias\] Atualizar diagrama: Inserir o resumo da estratégia acordada no diagrama de sequência para evoluir a apresentação.
  - \[Ronaldo Dias\] Enviar classes core: Enviar para Renato Filippelli as classes do core que gerenciam as partes discutidas no sistema.
  - \[André\] Agendar checkpoint: Organizar reunião de checkpoint para alinhar o estágio da migração de Home Fin de PHP para React e definir datas de produção.
  - \[Ronaldo Dias\] Segmentar processos: Documentar as etapas de emissão de contrato e liberação de recursos de forma segmentada para garantir clareza no fluxo operacional.
  - \[Ronaldo Dias\] Realizar trabalho em par: Realizar trabalho em par com a equipe de operação utilizando o modo sombra para identificar discrepâncias entre os fluxos.

  
  

### **Detalhes**

**Estratégias para Migração da Esteira de Home Equity**: Ronaldo Dias explicou as dificuldades de aplicar uma migração por perfil simples no produto de Home Equity, pois o fluxo é extenso e complexo, o que postergaria a entrega de valor com clientes reais. Duas abordagens foram analisadas: a migração gradual por macroblocos (crédito, garantia, etc.), descartada pelo alto risco de overhead na integração de dados, histórico de migrações incompletas (como do Pipefy para o Camunda) e criação de um cenário de três arquiteturas ([00:00:00](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.5lg1j2evv2jr)) ([00:04:30](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.j4rpshn3n1f7)); e uma terceira abordagem híbrida (Caminho C) ([00:02:21](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.mgar8tsrynnz)).

-----

**Abordagem Híbrida e Gargalos de Conversão no Home Equity**: Ronaldo Dias destacou que a BU enfrenta uma grande queda de conversão no tempo entre a criação do \*lead\* e a entrega da oferta ([00:02:21](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.mgar8tsrynnz)). Enquanto no Auto Equity a oferta ocorre em tela na esteira nova, no Home Equity a análise demora de 5 a 7 minutos, forçando a reengajar pessoas por WhatsApp ou outros canais. A proposta do Caminho C visa migrar a etapa de oferta para a esteira nova logo após o formulário de captura (\*lead form\*) para gerar ganhos rápidos de conversão, mantendo a compatibilidade e reencaminhando as pessoas de volta para a esteira antiga ([00:03:18](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.ty0uqwuatehl)) ([00:05:27](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.65c60f2z3ev4)).

-----

**Impactos e Escopo da Primeira Entrega no Caminho C**: Aurelio Saraiva, Eduardo Costa e Ronaldo Dias detalharam que o \*Lead Form\* (LFM) continuará fora do escopo e os dados do \*lead\* virão da estrutura existente ([00:04:30](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.j4rpshn3n1f7)). A bifurcação do fluxo ocorrerá após a qualificação (PQ). A primeira entrega representará cerca de 10% da esteira total do produto, satisfazendo a demanda de curto prazo da BU ([00:05:27](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.65c60f2z3ev4)). Contudo, Eduardo Costa e Eduardo Maçan observaram que o restante da esteira ainda exigirá uma decisão entre uma transição do tipo \*Big Bang\* ou uma migração modular ([00:06:34](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.vpmdkvq72fen)).

-----

**Estratégia do Big Bang Controlado e Evolução das BUs**: Eduardo Maçan expressou a preocupação de que a esteira antiga continue sendo modificada pelas BUs para atender a metas de crescimento até 2027, tornando a migração um "alvo móvel" ([00:06:34](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.vpmdkvq72fen)). Propôs-se assumir a abordagem do \*Big Bang\* controlado, podendo incluir simulações em modo \*shadow\* com clientes reais. Ronaldo Dias e Aurelio Saraiva concordaram que a sincronização de dados entre a esteira nova e a antiga é um problema crítico que gera dependências com os times de Analytics e de Negócios, impedindo o desligamento do sistema legado (\*core\*) ([00:07:47](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.bsm72tbesojb)).

-----

**Definição da Jornada Técnica e Gestão do Minutador**: Aurelio Saraiva e Ronaldo Dias validaram o desenho técnico do fluxo: entrada pelo \*lead form\*, bifurcação após a qualificação para a apresentação da oferta na esteira nova e retorno para a esteira antiga ([00:09:00](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.ls4j8cs1ltdv)) ([00:15:57](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.k3mz0sivd1tx)). Ao final da esteira, os processos de contrato e o minutador de minuta contratual serão mantidos sem alterações profundas, apenas adaptando a aplicação desktop (Electron/JavaScript/HTML) para rodar via web no portal de operações ([00:09:59](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.9x94zxfc2ab4)).

-----

**Contexto Histórico das Migrações e Tratamento de B2B**: Ronaldo Dias resgatou a tentativa anterior de modernização liderada por equipes antigas com o \*Home Lead Service\*, que parou no redirecionamento das chamadas de escrita e leitura, sem evoluir para a escrita em paralelo no \*core\* ([00:12:50](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.b5qws5psm29r)). Sobre os fluxos de B2B, Ronaldo Dias sugeriu excluir parceiros \*offline\* e o público \*Top\* desta entrega inicial, mantendo apenas parceiros \*online\* que já realizam a jornada direto pela experiência da BU, evitando customizações complexas no portal de parceiros ([00:16:51](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.bv4t5u3vlm4k)).

-----

**Mecanismos Técnicos de Pausa e Redirecionamento no Camunda**: Ronaldo Dias explicou que, após a qualificação (PQ), o sistema pode aplicar o \*Flexmif\* para pausar a instância do \*lead\* dentro do orquestrador Camunda por meio de envio de variáveis ([00:20:30](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.8oeauitgi9sr)). Como o Home Equity exibe apenas o valor máximo aprovado na oferta inicial (diferente do Auto Equity), é possível redirecionar a pessoa para a etapa de crédito sem a necessidade de gravar escolhas complexas de propostas ([00:22:33](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.lhs41m1ekjar)). Renato Filippelli alertou sobre os riscos de complexidade ao tocar no Camunda e no \*Core\* simultaneamente, defendendo realizar a bifurcação o mais cedo possível antes do orquestrador ([00:25:13](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.kdmfi7nhf9yd)).

-----

**\*\*Tratamento de Leads Retornantes (\*Returning\*)\*\***: Eduardo Maçan e Ronaldo Dias discutiram o impacto de clientes recorrentes (\*returning\*), que representam até 60% da originação no Home Equity (com \*topup\* correspondendo a mais de 20%) ([00:27:05](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.l1flv2tj7yo6)) ([00:30:59](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.rbommk8ypecs)). Ficou alinhado que a integração para buscar documentos ou dados do histórico antigo não será feita via migração de banco de dados, sendo tratada sob demanda (\*on-demand\*) ([00:28:01](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.19opf5rsh48q)) ([00:30:03](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.yhurhc5u6lw9)). Aurelio Saraiva destacou que o reaproveitamento de dados para \*returning\* será o último recurso implementado antes do desligamento definitivo da esteira antiga, descartando a migração massiva de dados ([00:30:03](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.yhurhc5u6lw9)) ([00:33:15](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.qoxvu4nor0df)). Para a fase inicial, Renato Filippelli e Ronaldo Dias sugeriram que a checagem manual via inteligência operacional pode cobrir eventuais consultas de informações passadas ([00:34:04](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.hc4zay5ce85y)).

-----

**Consenso Final da Estratégia Macro de Migração**: Aurelio Saraiva, Ronaldo Dias e Eduardo Maçan fecharam o acordo da estratégia macro: manter o \*lead form\* sem alterações, bifurcar o fluxo após a qualificação (PQ) para exibir a oferta na esteira nova e devolver para a antiga; posteriormente, expandir o restante da esteira via \*Big Bang\* assitido por ferramentas de \*backoffice\*, mantendo inalteradas as pontas de contrato e o minutador ([00:35:10](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.x5gsj467wr19)). Ficou estabelecido que, após a entrega da etapa de ofertas com conversão estável, a sustentação e otimização contínua da conversão do produto passará para os times de Catálogo e Home, garantindo que o time de modernização mantenha o foco na entrega do grande bloco restante ([00:37:13](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.yl3jkmxjdukk)).

-----

**Escopo das Etapas de Pós-Emissão**: Em resposta a Ronaldo Dias, Aurelio Saraiva confirmou que todas as etapas após a emissão do contrato (alienação de garantia, liberação de recurso, \*onboarding\* e \*servicing\*) permanecerão 100% manuais na estrutura existente ([00:38:17](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.xdf6sf6znkd7)). Isso evita forçar o time de \*Contracts\* a realizar adaptações para suportar desembolsos e assinaturas de Home Equity antes do momento adequado ([00:39:31](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.vg1bfy7yrip6)). Ronaldo Dias comprometeu-se a detalhar e mapear esses passos no diagrama ([00:38:17](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.xdf6sf6znkd7)) ([00:40:29](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.doy37fs7n389)).

-----

**Atualização Tecnológica e Segurança no Home Fin**: Eduardo Maçan informou sobre a aceleração do projeto no time de Home Fin para migrar o código legado em PHP para uma arquitetura com \*frontend\* em React, motivado por vulnerabilidades recentes descobertas no PHP. Mencionou-se que cerca de 60% do código já foi traduzido utilizando Inteligência Artificial. Aurelio Saraiva e Eduardo Maçan combinaram uma reunião de alinhamento (\*checkpoint\*) com Ricardo, André e Forcano para definir o cronograma de homologação e produção com segurança ([00:41:40](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.8w27sh7m9v8u)) ([00:45:45](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.npx9fejeu6ix)).

-----

**Planos para Eliminação do Fallback no Auto Equity**: Ronaldo Dias e Aurelio Saraiva discutiram a baixa conversão no Auto Equity. Ronaldo Dias reportou que as funcionalidades de garantidor e \*greyzone\* de crédito serão finalizadas até o final do mês ([00:46:37](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.7sdsum5n79ao)). Para atacar a perda de conversão ocasionada por problemas na edição de dados pelo usuário, a equipe realizará um acompanhamento em modo sombra (\*shadow\*) com a operação ([00:47:34](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.mstyf8hvpd7h)). Aurelio Saraiva enfatizou a importância de eliminar o mecanismo de \*fallback\* definitivamente para expor os gargalos reais do fluxo e concentrar os esforços da equipe na melhoria do processo de conversão ([00:48:36](https://docs.google.com/document/d/1MkiYecs4MxsdF-6jVNv9zfl1Yajj0pH-IPTj8rkxmgA/edit?ouid=108913238464406425154#heading=h.gfyd2lepdblo)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ST8bNrgIccNg6chU1QXoDxIUOBEQAjIGCIoCIAAYAwg&detailLevel=longer&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 22, 2026

## **\[Visão engenharia\] estrategia de migração de HE - Transcrição**

### **00:00:00**

  

**Ronaldo Dias:** eh derivar para este antiga, isso para alto funciona porque a gente poderia começar com um perfil mais simples e a esteira é mais curta. Eh, só que para home a esteira é muito longa e não existe um perfil que seja um perfil ouro do autoequity. Então, todo mundo em algum nível, vai ter algum perfil que é um pouco mais complexo aquilo ali, mas em algum nível eles passam meio que por tudo. Então a gente teria uma primeira entrega que seria um bloco consideravelmente grande. A gente trabalharia muito tempo sem ter um entregável rodando com cliente real. Eh, e um outro ponto dessa abordagem é o fall início da esteira, ele é extremamente doloroso em homecut, ao ponto de não dá para afirmar sem testar, mas talvez seja até improdutivo gastar energia para jogar o lead lá no começo, um lead que já tá mais bem mais avançado, porque o esforço para levar ele no ponto que ele tava antes praticável. Então essa é uma visão que a gente tem de caminho. Teve uma outra que a gente levantou que aí ela tem um overhead terrível de integração de dados que aí é a gente emigrando gradativamente.

  
  

### **00:01:10**

  

**Ronaldo Dias:** Então, sei lá, vamos dividir a esteira de home em bloquinhos ali, macroblocos ali, crédito, eh, análise da garantia jurídica, coisas do tipo. E a gente vai levando cada um desses caminhos. Problema dessa abordagem que a gente foi tá bem reticente em relação a ela, eh, do ponto de obviamente de integração de dados. Como isso da esteira é menos doloroso, mas quanto mais você avança, mais complicado fica levar essa foto exata do cliente pro ponto onde ele tava, né? Rebobinar a fita na esteira antiga ali, né? E o outro ponto é um um certo receio da gente acabar com alguma coisa eventualmente no meio do caminho, né? Então, histórico de Camunda, o Camunda veio para matar o Pipefy. Ele começou a migrar etapas, chegou num certo ponto, perdeu seu apetite da migração,

**Aurelio Saraiva:** Так.

**Ronaldo Dias:** parou-se ali. Então, isso foi até 2025, a gente tava eh pouco mais de camonfira um negócio do tipo. Eh, a gente tava até um pouco antes ali, um pouco depois de crédito e e laudo, né? Então tinham as três últimas etapas da esteira tavam ainda no Pipefy.

  
  

### **00:02:21**

  

**Ronaldo Dias:** Então começo desse ano o pessoal terminou de migrar eh a parte de jurídico. Agora ficou só duas lá no final no Pipefi. Mas é um efeito disso. a gente tem um risco, se a gente for nessa abordagem, a gente vai gastar mais energia integrando dados e eventualmente podemos ter o o problema de parar no meio do caminho, que ao invés de duas arquiteturas, né, com muitas aspas do Pipefi, a gente acabaria com três. Então essa é uma preocupação. Eh, e aí surgiu uma proposta de uma terceira abordagem, que é um híbrido das duas, porque hoje a a BU tem uma dor grande de conversão entre o tempo em que o cliente cria um lead e ele recebeu uma oferta. Eh, acho talvez de alta você deve ter um paralelo melhor. A gente consegue fazer isso no tempo que o usuário espera em tela, principalmente na esteira nova. Eu não sei o comparativo tão claro da antiga, mas na nova ele consegue esperar em tela e ver a e ver a oferta depois de se cadastrar.

  
  

### **00:03:18**

  

**Ronaldo Dias:** Eh, tem um loading que é um pouquinho demorado, mas tudo casa para dar certo. Em home, não só pela análise de crédito, mas uma série de processos que rolam hoje na esteira, isso levam 5 minutos, 7 minutos para acontecer. Eh, e aí obviamente você tem que puxar o usuário de volta via comunicação. Então, isso já é uma dor hoje paraa BU de não conseguir entregar a oferta em tela pro usuário numa uma jornada única. Com certeza tem drop de experiência do usuário que não vai ver a mensagem depois ou não engajou novamente quando a gente acionou ele viu WhatsApp. Eh, então aí veio a provocação do talvez migrar essa parte e derivar paraa antiga e depois um bloco completo, porque essa parte não tem muito dado em si. O dado é o mesmo dado que tá no leador. Então, dependendo do caminho que a gente seguir, não teria muito dado, mas não muda muito, né? Nessa abordagem, a gente talvez vai ter uma entrega inicial que ajuda a satisfazer humanidade da B no curto prazo, mas dali paraa frente é um big band do mesmo jeito, não tem não tem grandes mudanças e só não abriria nessa caminho a porteira pra gente tentar mudar depois para um, já que entregamos até aqui o esforço de entregar o próximo pedaço mantendo compatibilidade.

  
  

### **00:04:30**

  

**Ronaldo Dias:** É o cenário B que eu falei que tem todo o overhead de integração de dados.

**Aurelio Saraiva:** Eh, dúvida nessa primeira abordagem aí que você citou, né, ou vocês na primeira parte, né, eh,

**Ronaldo Dias:** Aham.

**Aurelio Saraiva:** a gente ainda assim a gente não vai mexer no leitoring, correto?

**Ronaldo Dias:** Não, LFM fora do escopo.

**Aurelio Saraiva:** Continua,

**Ronaldo Dias:** A gente começa a olhar da análise.

**Aurelio Saraiva:** continua fora, continua fora do copo, né? Ou seja,

**Ronaldo Dias:** Isso.

**Aurelio Saraiva:** a pessoa segue o lead form, né? Aí chega no inter ponto do leform, tipo, vamos supor PQ, né? Dali em diante, eh, eu tô falando que aí a gente vai migrar desse ponto até o momento que eu tenho uma oferta, que é ele aí ele vai funcionar tanto para esteira antiga quanto para esteira nova.

**Ronaldo Dias:** Isso.

**Aurelio Saraiva:** Só,

**Ronaldo Dias:** Será teria?

**Aurelio Saraiva:** só que nesse caso eu só vou funcionar para esteira antiga inicialmente, né?

**Ronaldo Dias:** É, aí a ideia seria nesse nesse terceiro caminho, né?

**Aurelio Saraiva:** Uhum.

**Ronaldo Dias:** Vamos dizer que a gente vai ter uma análise de crédito rolando na esteira nova.

  
  

### **00:05:27**

  

**Ronaldo Dias:** Eh, muito provavelmente a gente vai fazer a bifurcação de esteira pós pequez em alto, tá? Então, primeiro momento, de forma em PQ, segue esteira antiga, dali a gente bifurca. Então, nessa abordagem do caminho C, a gente pausa o lead ali no na esteira antiga. A gente fez algo semelhante em alto também e avança para quem tá nesse grupo que a gente quer colocar na esteira nova para mostrar uma tela de oferta com a proposta aprovada. O usuário escolheu, aceitou aquela condição, aí ele já desce para este antiga e não tem muito sincronismo de dados, é basicamente destravar o lead que tá na esteira antiga. Esse é um ponto de trazer ganho de curto prazo paraa BU, mas dá ali pra frente, aí ficou enroscado, que aí é muito sincronismo de dado.

**Aurelio Saraiva:** Ah,

**Ronaldo Dias:** Boa.

**Eduardo Costa:** Esse pedaço seria uma primeira entrega,

**Ronaldo Dias:** Desenhos sempre ajudam,

**Eduardo Costa:** você diria que é quantos por c esteira do produto?

**Ronaldo Dias:** cara. pouco.

**Eduardo Costa:** Nem 10 ou 5%.

**Ronaldo Dias:** Ah, putz. Vai uns 10%.

  
  

### **00:06:34**

  

**Ronaldo Dias:** Acho que é.

**Eduardo Costa:** Mas que eu entendi que a gente pegaria 10%, já teria uma entrega, mas o que sobrou é o mesmo problema que a gente tem agora, né?

**Ronaldo Dias:** Exato.

**Eduardo Costa:** A gente vai continuar tendo que tomar a mesma decisão do Big Bang ou ou faz

**Ronaldo Dias:** Não muda.

**Eduardo Costa:** modular resolvendo as complexidades.

**Eduardo Maçan:** Eh, eu eu acho que a gente não vai ter muito como escapar do do Big Bang por conta da percepção que a empresa já consolidou de que a gente tem que entregar feature e perseguir a a conversão antes de de derivar clientes para lá. Então, não sei, talvez no máximo a gente tá fazendo uma primeira entrega de valor, por a minha preocupação é que é a a discussão que a Rebeca tava tendo dizendo que beleza, mas se a gente não endereçar isso, eu vou ter que avançar a esteira atual para poder endereçar as apostas de crescimento de 2027. E aí a gente tá tornando um alvo móvel, né, o nosso a nossa migração. A gente vai tá tentando migrar alguma coisa que vai continuar em evolução pelas BUUS.

  
  

### **00:07:47**

  

**Eduardo Maçan:** Então talvez ter esse esse compromisso ali de meio termo, falar: "Beleza, a gente vai fazer isso até aqui". Eh, a placa um pouco desse desse problema e depois a gente aí a gente vê como a gente faz no Big Bang controlado, né? de repente fazendo shadow com clientes reais que passam pela esteira antiga para simular, enfim.

**Ronaldo Dias:** É, acho que até complementando, eu não lembro, foi até no inerson que a gente discutiu sobre a dificuldade de sincronismo de dados em autoecity. E aí lá foi unânime que sincronizar dados as duas esteiras é extremamente complexo usar em auto em home talvez um pouco mais simples, mas mesmo assim se acho quando a gente for se lá sincronizado dado com analisador vai ser terrível.

**Aurelio Saraiva:** É, o problema,

**Ronaldo Dias:** Eh,

**Aurelio Saraiva:** o problema sincronização de dados, tá? É que a gente não tira a dependência do da do analítico, né, cara? Essa é a maior dependência, porque se eu sincronizo os dados, eu não gero eh um atrito com o time de analítica, o time de negócio, que eles têm que reconstruir funil ou reconstruir métricas, né, em cima de uma nova estrutura de dados.

  
  

### **00:09:00**

  

**Aurelio Saraiva:** Ou seja, eles vão continuar usando o que eles têm porque tem sincronização. Aí chega no interá ponto, a gente nunca consegue desligar a alguma coisa do legado porque agora tem um passivo gigante de coisas conectadas no banco de dados ainda do corpo, por exemplo, né?

**Ronaldo Dias:** Exato.

**Aurelio Saraiva:** Nesse caso do cor rob, né? E aí a gente não repensa a estrutura de dados, a gente tá sempre fazendo uma cópia, né? Que é aí gera um problema grande, né? Mas deixa eu ver se eu se se eu entendi bem aqui, tá? Ô, Ronaldo, trouxe um deseninho para ajudar a gente aqui.

**Ronaldo Dias:** Boa.

**Aurelio Saraiva:** Eh, o lead, tá? O lead vai entrar, né? Ele vai entrar no leader, tá? O lead form continua igual,

**Ronaldo Dias:** Isso.

**Aurelio Saraiva:** tá?

**Ronaldo Dias:** Exato.

**Aurelio Saraiva:** Eh, em algum momento a gente vai trabalhar, por exemplo, nesse nesse pedaço aqui. Essa seria a primeira entrega,

**Ronaldo Dias:** Isso.

**Aurelio Saraiva:** certo? Só que na primeira entrega eu só vou ter, né, eh essa parte de cima aqui, ou seja, cheguei, ele vai mandar para paraa esteira esteira antiga, tá?

  
  

### **00:09:59**

  

**Aurelio Saraiva:** Eh, e aí é uma vez que a gente faz essa entrega, né, a gente vai agora sim, eu começo a trabalhar com percentual agora. Um percentual vai para esteira antiga, o percentual vai para esteira nova, né? Claro, em algum momento que eu tiver capacidade suficiente na na esteira, né? Entrego ela que não necessariamente eu preciso estar com com 100%. Se eu poderia estar com eh uns 80%, 70% de capacidade, né? Eu acho que esse é um ponto que a gente precisa avaliar qual que é o percentual de completude aqui pra gente começar a transportar livre, né? Tipo, diferente de alto, a gente não consegue eh começar a mover lead, né, com pouco eh com pouco recurso na esteira, né, porque eu não consigo separar os perfis, né, e nem fazer fallback, né?

**Ronaldo Dias:** Exato.

**Aurelio Saraiva:** Então, aí acontece a esteira antiga, chega a esteira nova que a gente tá trabalhando, tá? E aí, eh, esse ponto ainda continua consenso pra gente, ou seja, no final da dun esteira a gente mantém ainda a parte de contrato e, né, minuto, né, é o minutador,

  
  

### **00:11:04**

  

**Ronaldo Dias:** Minutar,

**Aurelio Saraiva:** eh,

**Ronaldo Dias:** minuta,

**Aurelio Saraiva:** minutaador,

**Ronaldo Dias:** minutador.

**Aurelio Saraiva:** né, como ainda eh sem tocar nele, né, beleza, a gente faz uma uma umas melhorias,

**Ronaldo Dias:** Ah.

**Aurelio Saraiva:** umas adaptações para tirar ele desktop, né, mas eh a gente colocaria pouco esforço É nessa frente aqui, né? Enquanto o time de contract, né, tá fazendo discover, tá fazendo mapeamento, né, não é que tá parado, sabe?

**Eduardo Maçan:** Não,

**Aurelio Saraiva:** Mas a gente não tem uma dependência grande aqui nesse ponto,

**Eduardo Maçan:** basicamente,

**Aurelio Saraiva:** né?

**Ronaldo Dias:** um blocker.

**Eduardo Maçan:** basicamente o o minutador seria replicar a lógica que ele tem e colocar uma interface para ele tá dentro do portal de operações e fim, né?

**Ronaldo Dias:** Eu acho que aqui vale o teste. Eu não sei. Tá sendo meio sucedido aquela reescrita no em home em homef, né?

**Eduardo Maçan:** Tá.

**Ronaldo Dias:** Não sei se dá talvez uma versão, um fork dele adaptado para ter uma,

**Eduardo Maçan:** Eh, Eh,

**Ronaldo Dias:** sei lá, um adapter, ao invés de pegar do legado, pega da de plataforma. Ou se a gente realmente pede pro cloud reescrever tudo.

  
  

### **00:11:59**

  

**Aurelio Saraiva:** É,

**Ronaldo Dias:** Eu não sei qual que

**Aurelio Saraiva:** eu eu não eu não queria reescrever, tá? Na verdade, eu só queria pegar a aplicação e transportar ela paraa web, tá? Ela é ela é uma electro, tá? Eh, eu acho que a gente não tem que fazer muitas mudanças nessa nessa plataforma.

**Eduardo Maçan:** o sea,

**Aurelio Saraiva:** Não quero evoluir ela, sabe? Ponto é,

**Ronaldo Dias:** Aham.

**Aurelio Saraiva:** eu preciso tirar ela do desktop e fazer com que ela funcione na web lá no portal de operações. E a gente trabalha com o cima do proxy ali, né, do do backoffice, né? Então ela funciona como uma caixinha lá do backoffice, né? E roda ali, tá? O que vai vai precisar ser modificado dentro do minutador é adaptar ele para rodar na web, tá? E não é um problema porque ele é JavaScript e HTML,

**Ronaldo Dias:** Так.

**Aurelio Saraiva:** tá? Provavelmente ele deve ter alguns elementos ali que só funcionam na local. Eh, e no máximo eu trocar eh eu faria algum ajuste de adaptume os dados externo para montar o inundador, sabe?

  
  

### **00:12:50**

  

**Aurelio Saraiva:** Ou seja, ele tá batendo o corpo para pegar os dados da pessoa, por exemplo, né? Trocaria esse ponto especificamente sem mudar muito o contrato, né? Para ter o mínimo de alteração. Eu acho que aqui é um cenário é complexo, então deixa jeito que tá, sabe? A gente vai mexer nso aqui, a gente vai substituir, mas eu acho que é só para tirar o foco inicial de dele, né? Fala aí, Ed.

**Eduardo Costa:** Ô Ronaldo, não sei se você tem contexto, mas a última onda de modernização de home, que foi quando tinha ainda o antigo principal, que era o Víor, se eu não me engano, era justamente atuar no começo da esteira, que tinha uma ideia lá de criar um serviço de lead, lead service e tal, que ia começar do começo, depois ia pro meio, né? né? Isso foi feito. E se sim, isso é nesse mesmo ponto que a gente tá sugerindo começar também.

**Ronaldo Dias:** Eh, isso foi começado aquelas migrações que param na metade, tá? Que aí o Víor saiu, ficou só a Naonara tocando esse essa frente e aí não eram não dava para manter só ela lá rodando, né?

  
  

### **00:13:56**

  

**Ronaldo Dias:** a gente acabou desmobilizando o time, então parou meio no meio do caminho. Eh, na prática, o que foi feito, a ideia era usar a plataforma como fonte da verdade. Então, o caminho que foi tentado buscar ali foi reapontar os sistemas que escreviam e liam do core para bater nesse novo sistema que era um home lead service. Então hoje o o MDO de home, o a ficha ela de home, ela não vai direto no home core como era no passado, ela bate nesse home lead service. O fluxo de criação do lead, ele não vai direto no core para criar o lead, ele passa primeiro para esse serviço, tá? Então na prática, ele só a gente parou na centralização nele, então a escrita passa por ele na maior parte dos pontos.

**Aurelio Saraiva:** É, mas a a a estratégia dele, ele ia não era tão agressiva quanto a gente tá fazendo uma organização, né?

**Ronaldo Dias:** É, ela já tá.

**Aurelio Saraiva:** Tipo ali tinha um momento de centralizar as chamadas pro serviço, né? E tinha um processo ali de sincronização, ou seja, eu vou escrever tanto no corpo quanto em perto durante um bom tempo, né?

  
  

### **00:15:04**

  

**Ronaldo Dias:** É,

**Aurelio Saraiva:** Eh,

**Ronaldo Dias:** essa parte não chegou a ser feita.

**Aurelio Saraiva:** era menos, é menos agressivo, né?

**Ronaldo Dias:** É, essa parte não chegou a ser feita.

**Aurelio Saraiva:** Isso.

**Ronaldo Dias:** A gente parou no reapontamento. Então, sim, de certa forma a gente foi um pouco mais transversal, né? a gente pegou tudo que era MDO, tudo que tava na experiência escrevendo em teoria. Eh, fez esse reapontamento. Acho que a gente ainda ia mapear alguns pontos que poderiam ter necessidade de apontamento também. E a entrar justamente nessa fase da da escrita em paralelo, ia escrever nos dois, plataforma e em no core. Aí essa parte a gente desmobilizou o time antes de de começar. Você pode mandar aí, Renato.

**Renato Filippelli:** Desculpa, gente. Eh, tá, vai ser bem parecido o que a gente propôs em alto. Eh, eu fiquei na dúvida o que que deriva ali do desenho do Aurélio que ele começou a desenhar. Proposta,

**Ronaldo Dias:** É,

**Renato Filippelli:** a oferta ainda seria o legado,

**Aurelio Saraiva:** É,

**Ronaldo Dias:** não,

  
  

### **00:15:57**

  

**Renato Filippelli:** é isso?

**Ronaldo Dias:** oferta. O que é verde é novo, né?

**Renato Filippelli:** Então, é basicamente o que a gente fez em alta ali. Basicamente,

**Ronaldo Dias:** Não,

**Renato Filippelli:** que que muda?

**Ronaldo Dias:** quem alto foi só o verde direto.

**Aurelio Saraiva:** o volta. E tudo isso aqui era uma coisa só.

**Renato Filippelli:** Hum.

**Aurelio Saraiva:** Aqui a gente tá quebrando.

**Renato Filippelli:** Então a gente vai chamar plataformas de pricing lap para ir elas vão precisar se integrar com esteira antiga.

**Aurelio Saraiva:** Não, não,

**Renato Filippelli:** esse componente,

**Aurelio Saraiva:** não, não, não,

**Renato Filippelli:** ele vai

**Aurelio Saraiva:** não é que esteira antiga,

**Ronaldo Dias:** No, no.

**Aurelio Saraiva:** Renato. Assim, eh, aqui, tá? Eh, vamos supor, aqui a gente vai ter o serviço, eh, já vai ter a longe, tá? Vai ter aquele serviço long, tá? Eh, e ele já vai ter a comunicação com o proposal, tá? Então assim, ele vai ter toda o processo aqui, só que ele vai chegar no momento aqui, ele vai ter a oferta do cliente, ele vai bater em propósito, vai bater em price, nas políticas ali, né, sei lá, de crédito, né,

  
  

### **00:16:51**

  

**Renato Filippelli:** Mm.

**Aurelio Saraiva:** vai chegar uma proposta. Eh, e uma vez que eu que eu tenho uma proposta, eh, só que em vez de eu continuar na esteira, eu só vou continuar na esteira antiga. Aí o lead é criado lá, né, com essa proposta já criada.

**Ronaldo Dias:** É aqui esse transbordo pode ser basicamente um escreve na linha do tempo do do core. A gente chegou a fazer isso em autoecut. o pessoal saber que veio da nova, mas é um pouquinho diferente. Eh, e destrava o lead no no Camundo ali. Se a gente deixou a instância ser criada no Camundo, a gente destrava ela e deixa ele seguir. Teoria ele já cai no ponto, cairia no ponto certo.

**Eduardo Costa:** E pros fluxos de B2B,

**Renato Filippelli:** Eh Ja.

**Eduardo Costa:** como é que fica esse fluxo aí?

**Ronaldo Dias:** B2B eu excluiria dessa primeira entrega porque B2B top eu faria uma segmentação de

**Eduardo Maçan:** Mas aí acho que vai.

**Ronaldo Dias:** público.

**Eduardo Maçan:** Beleza. Eu eu concordo que a gente tem que excluir coisa da primeira entrega, mas a gente tem que saber onde que a gente colocaria de volta depois, né?

  
  

### **00:17:50**

  

**Ronaldo Dias:** Eh, B2B tem dois tem modelos diferentes, tá? Então, tem o B2B, que é os parceiros online. Que que é um parceiro online? é um parceiro que ele inicia a criação dele num parceiro, ele depois ele transborda paraa nossa jornada e aí ele vê exatamente o que um cliente online, cliente que entrou direto pelo site da Creditas V. Para esse público é um pouco indiferente ele poder ver exatamente esse modelo, não precisaria ter mudanças. Onde a gente tem mudanças é os parceiros offline, que são aqueles parceiros que eles utilizam eh o portal de parceiros, ele não navega pela nossa experiência. Então, esses aí eu excluiria justamente pelo fato de que vai precisar de uma mudança lá do lado de B2B paraa gente poder eh receber esse perfil, porque eles não rodam hoje na na esteira em si, na na na na experiência, essa parte de jornada, né, na experiência da da BU

**Aurelio Saraiva:** Tá? Então seria esse aqui então, né? A gente tem o lead form, né? Eu certo não sei lá do bit como é que tá.

  
  

### **00:18:58**

  

**Aurelio Saraiva:** A gente ainda manteria a parte rodando ali antiga, né? que ela vai direto por isso ali, mas é basicamente eu só tô mandando para lá B2B, né? B2B ou sei lá,

**Ronaldo Dias:** Exato.

**Aurelio Saraiva:** outras variações.

**Ronaldo Dias:** Top que acho que a gente não vai olhar pro top no primeiro momento.

**Aurelio Saraiva:** Op. E aí o web direto, né? Web direto, ou seja, quem acessa o LFM diretamente cai nessa nova proposta aqui, né?

**Ronaldo Dias:** Isso.

**Renato Filippelli:** É esse ponto assim, a gente vai precisar customizar a aplicação do legado para conversar com esse novo processo, né? Assim, em teoria pricing, a gente tem uma customização para esse novo fluxo de proposta para ter antiga, não vai ser tão plugin play, né? É isso mesmo, né? Porque porque assim,

**Ronaldo Dias:** vai ter que ter mais ou menos como a gente fez para para auto

**Renato Filippelli:** hoje hoje eles não é que auto a gente derivou antes de começar a criar. Então vamos pensar assim, em home tem toda a criação dentro do core da da proposta.

  
  

### **00:19:48**

  

**Renato Filippelli:** Aqui a gente tá indo um pouco mais adiante, ele já tá avançando, mas o que eu quero dizer é que esse esse componente de proposta ele vai ter que voltar paraa esteira antiga e vai ter

**Aurelio Saraiva:** Угуm.

**Renato Filippelli:** que rodar vários processos diferentes como rodam hoje, porque hoje já estão no core.

**Ronaldo Dias:** coisa, tá? Show.

**Renato Filippelli:** Essa calculadora tem tanta tantas regras de auto que a gente chegou a pegar que foi um pouco complexo. Eu tô imaginando mais ou menos isso, sabe?

**Ronaldo Dias:** Não, em home. É, quer ver? Ó, vou roubar tela rapidinho, tá?

**Renato Filippelli:** Desculpa,

**Ronaldo Dias:** Pera aí.

**Renato Filippelli:** não sei se eu tô indo muito a fundo.

**Ronaldo Dias:** Não,

**Renato Filippelli:** É muito adentro.

**Ronaldo Dias:** mas acho que é o intuito da conversa mesmo, tá, cara? Porque muda a abordagem se a gente atende essa necessidade mais de curto prazo ou se a gente vai eh numa numa que a gente talvez só vai

**Renato Filippelli:** Qual que é o ganho de fazer isso na nova proposta e não derivar antes?

  
  

### **00:20:30**

  

**Ronaldo Dias:** resolver.

**Renato Filippelli:** Acho que derivar antes é o mais fácil no meu ponto de vista, porque senão a gente vai ter que preparar esse componente ou aplicação antiga para conversar com o pricing lapor arquitetura. Vai ter que ter esses dois movimentos aqui.

**Ronaldo Dias:** Não, não, nesse ponto não precisa, tá? Eh, depende onde a gente parar o lead, obviamente. Tô aqui com o fluxo do Camunda, tá? Como que funciona o processo hoje em home? Aqui existe um crew lead, eh, um serviço que chama Home Consulting Sale Service, lê esse evento de criação de lead do de acquisition. Eh, ele chama o Home Lead Service lá, que eu falei que aquele intermediário, o Home Lead Service aciona o core para criar o lead no core, tá? Depois disso roda a PQ, né? A gente tem a PQ sendo executada. Quando o lead ele é aprovado na PQ, ele vem pro Camunda, tá? Eh, e aí o que eu tava sugerindo ali é a gente fazer o sorteio do, sei lá, no Homecore, onde a gente achar melhor para fazer ali com Flexmif mesmo, tá?

  
  

### **00:21:39**

  

**Ronaldo Dias:** Eh, e mandar uma variável aqui pro Camunda, uma mexida no corpo, mandar uma variável mais pro Camunda na hora que tá inicializando. É uma classe simples. Manda um monte de variável, seria mandar mais uma aqui. Eh, com essa variável, sei lá, se eu falei lead nova esteira, por exemplo, eu faço uma bforcação aqui e par esse lead aqui. Isso é uma forma do lead não avançar na esteira antiga. Eu deixo ele ser criado, mas ele não avança na esteira antiga. A gente fez algo, não com camunda, porque alto não usa camunda, mas algo de certa forma semelhante. A gente suprimiu a execução de alguns processos. Aqui é só uma abordagem para fazer isso. Se ele não for descer a nova, ele vai seguir vida que segue, tá? Eh, se eu destravo esse cliente,

**Aurelio Saraiva:** Так.

**Ronaldo Dias:** né, eu se eu, vamos dizer que a gente eh escolheu proposta, deixou o cliente na hubitinho. Hoje não existe muita experiência em tela pro cliente depois disso. Você tem um envio de documentos, alguma coisa assim, tá?

  
  

### **00:22:33**

  

**Ronaldo Dias:** Mas não tem, o engajamento é muito baixo, quase ninguém manda, quase tudo é pego pelo pela operação. Então acho que não seria uma dor tão grande. A gente pode derivar até pro ponto onde ele tava mesmo. Eu coloquei aqui um exemplo de fallback. Dá para mandar ele pra frente. Se quiser mandar, foi, escolheu a proposta, eu mando ele para crédito, que é onde fica a parte de informar aprovação de crédito.

**Renato Filippelli:** Então, mas é justamente esse ponto.

**Ronaldo Dias:** Pode mandar para cá ou pode mandar para cá.

**Renato Filippelli:** Escolhe a proposta, selecionou alguns atributos, alguns dados, né?

**Ronaldo Dias:** Não, isso não fica salve lugar nenhum,

**Renato Filippelli:** Se

**Ronaldo Dias:** hein, Rome. Hoje já não fica. A proposta que o o cliente não escolhe uma proposta em home na prática, tá? Ele aceita o valor máximo que a gente ofertou para ele. É isso que acontece. É diferente de alto. A escolha da proposta, ela ocorre aqui, ó, crédito pós laudo. Aqui a gente só tá mostrando baseado na renda que ele falou, baseado no valor da garantia que ele falou, quanto que a gente consegue liberar para ele.

  
  

### **00:23:25**

  

**Ronaldo Dias:** Essa é a tela inicial de oferta de Roma.

**Eduardo Costa:** Mais uma simulação, então, né?

**Ronaldo Dias:** É quase uma simulação. É que ela tem vai ela, ela tenta ser mais assertiva, né? Mas ela não é uma proposta porque a gente não sabe, provavelmente não vai ser essa renda e provavelmente não vai ser esse valor da garantia. Então, muito provavelmente ela vai mudar muito aqui. Então, a gente até tirou, a gente deixou, tem como o cliente ter uma calculadora e simular, mas isso fica escondido, é um linkzinho mais escondido. O usuário ele só vê o valor máximo aprovado para ele e uma uns textinhos ali de apoio para incentivar ele a mandar documentação para ele avançar para pra próxima etapa, tá?

**Eduardo Costa:** É nessa etapa que é executada a política de limites no crio já.

**Ronaldo Dias:** Eh, é antes é antes da aprovação de crédito, né? Aí no momento que eu tô fazendo análise de crédito, eu já rodo a política de limites, pricing, calcula tudo.

**Eduardo Costa:** Ah, mas dentro dessas caixinhas, em que lugar que é?

**Ronaldo Dias:** Validação.

  
  

### **00:24:17**

  

**Eduardo Costa:** Que que e e isso seria a esteira nova? Já,

**Ronaldo Dias:** Essa parte na naquela proposta C seria esteira nova.

**Eduardo Costa:** tá, eu vi aqui que é a política que tem maior uso de home, né? Acho que de topo de funil essa de limites.

**Ronaldo Dias:** É porque é onde filtra mais gente também, né? Uma metade dos lís caem ali, mais ou menos. Então,

**Eduardo Costa:** Sì.

**Ronaldo Dias:** eh, e não é um problema necessariamente a gente, nesse ponto aqui, o processo é todo automático, tá? Eh, pro público que a gente tá falando, essa caixinha aqui, ela completa automaticamente. Essa caixinha aqui, se ele foi aprovado em crédito aqui em cima, ele é aprovado automaticamente também e ele chega aqui. O único ponto é o tempo. Isso leva uns 5 minutos. Então, se a gente pegar daqui e mandar para cá, ele leva uns 5 minutos se ele for aprovado para chegar em crédito. Se a gente quiser encurtar caminho, a gente manda pra frente direto aqui e pula todas essas caixinhas.

  
  

### **00:25:13**

  

**Ronaldo Dias:** E para quem nunca viu camunda, eh, de implementação, obviamente dá para fazer mais bonitinho do que eu fiz aqui, mas em resumo é isso e escrever teste de unidade, porque você escreve teste para validar se o que tá feito, que tá funcionando, mas ele funciona, ele é tudo visual, é só arrasta e solta as coisas. Então acho que aqui não tem muita treta, tá?

**Renato Filippelli:** Eh,

**Ronaldo Dias:** Porque paraa frente vira problemático, porque aí já começa daqui para frente já tem documento ser enviado, já tem dado sendo atualizado, aí já enroscou até aqui é o que veio do lead for.

**Renato Filippelli:** é, eu vejo que a gente tá entrando um pouco dentro do fluxo do do desse ser atual, né? Eh, querendo ou não,

**Ronaldo Dias:** É.

**Renato Filippelli:** a gente tá mexendo aqui em dois sistemas. Eu, a, a minha percepção seria ideal a gente antecipar essa quebra, antecipar essa bifurcação, como a gente fez em alto das bases dos do core mesmo antes de chegar no camundo.

**Ronaldo Dias:** direto,

**Renato Filippelli:** Eu vejo que a gente

**Ronaldo Dias:** porque no em alta a gente suprimiu a geração de ficha da application.

  
  

### **00:26:12**

  

**Renato Filippelli:** é, a gente mexu core ali, né? em algum fluxo que já existia para contemplar isso.

**Ronaldo Dias:** Eh,

**Renato Filippelli:** De fato,

**Ronaldo Dias:** em em home,

**Renato Filippelli:** ele fazer isso, a bifcação, né?

**Ronaldo Dias:** eh, da forma como tá hoje, a ficha é gerada em paralelo com a execução da PQ. Então, eh, não daria para fazer antes de saber a resposta da PQ, suprimir a ficha, mas dá para para parar, por exemplo, a instância de ser criada no Camunda, por exemplo,

**Renato Filippelli:** É, é,

**Ronaldo Dias:** parada

**Renato Filippelli:** o Camunda é outra aplicação, tem o Core e o Camunda, né? Eu tô vendo que a gente tá com esses dois escopos nessa opção C. Eu tentaria focar na no escopo só do corecore antes de ir pro camunda,

**Ronaldo Dias:** Aham.

**Renato Filippelli:** porque senão a gente vai começar a ter vários sistemas e ter que sincronizar vários dados. E é onde eu entendo que a gente pode ter maior complicação.

**Ronaldo Dias:** É um é uma possibilidade também, tá? Não é o não é o fim do mundo,

**Renato Filippelli:** E quebrar o quanto antes assim essa bifurcação,

  
  

### **00:27:05**

  

**Ronaldo Dias:** que é só seu

**Renato Filippelli:** sabe? Eh, e aí eu eu precisaria um pouco mais de detalhe mesmo de ver o código, fluxo, essas coisas para ver se faz sentido. Mas no macro assim,

**Aurelio Saraiva:** Угуm.

**Renato Filippelli:** se for nessa abordagem de mexer no camunda também, eu acho que a gente começa a ir na complexidade de vários sistemas e nunca sair como a gente tá trazendo o horário ali mesmo.

**Ronaldo Dias:** tem o enrosco do do overhead de integração,

**Renato Filippelli:** Fala isso,

**Ronaldo Dias:** né? Quanto antes a gente para,

**Renato Filippelli:** porque a gente mexe uma perninha ali e depois,

**Ronaldo Dias:** menos a gente tem.

**Renato Filippelli:** ah, depois vamos mexer na outra perninha aqui para ver se tá lá ou não tá. Aí começa a virar o Frankstin. M.

**Eduardo Maçan:** E e aquela situação que a Rebeca trouxe lá, Ronaldo, não sei se você tava na reunião, que ela ela chegou numa numa discussão que se a gente começasse a fazer eh a nova arquitetura desse jeito, mesmo no Big Bang e tal, que a gente iria ter inevitavelmente que buscar informações do passado lá e converter por conta de returning e etc,

  
  

### **00:28:01**

  

**Ronaldo Dias:** Eh, É,

**Eduardo Maçan:** etc.

**Ronaldo Dias:** esse é um ponto até pegar com Aurélio aqui. Não sei se a galera de estruturação, reestruturação discutiu algo com você desse tipo.

**Aurelio Saraiva:** Угуm.

**Ronaldo Dias:** Eh, mas como que pelo menos esse uma feature existe em home hoje, tá? Quando o cliente ele entra na esteira e ele é um return, eh, tem algumas automações que reaproveitam o dado da esteira da da proposta anterior para popular nova. E aí isso acelera o processo. No novo Auto equity, a gente não fez nenhuma chamada para esteira antiga para recuperar dados. Não houve uma migração de dados.

**Aurelio Saraiva:** Угу.

**Ronaldo Dias:** Então todo mundo entra virgem.

**Aurelio Saraiva:** Угуm.

**Ronaldo Dias:** Eh, eu eu não acompanhei exatamente, mas eu vi umas discussões, por exemplo, do pessoal de estruturação, reestruturação, de que eles estavam skipando a coleta de algumas etapas, só que eles não estavam repopulando esse dado da esteira antiga, eles só estavam esquipando e não estavam carregando o dado. E aí tava tendo uma discussão com as áreas de risco ali se tava certo isso ou se deveria ter o documento replicado no na solicitação nova.

  
  

### **00:29:10**

  

**Ronaldo Dias:** Sabe? E aí eu não sei como eles resolveram, tá? Eu não sei se eles negociaram de não precisar replicar e aí aceita que o dado existe no anterior e porque ele

**Aurelio Saraiva:** Uhum.

**Ronaldo Dias:** fechou e aí esquipa. Eh, eu não sei como é que ficou, não sei se eles conversaram com você alguma coisa do tipo.

**Aurelio Saraiva:** Tá. Eh, não, mas eu acho que são coisas diferentes, né? Tipo return, né? Eh, lead return é o lead que não fechou com a gente ainda.

**Ronaldo Dias:** Não fechou, mas ele avançou na esteira.

**Aurelio Saraiva:** Ele avançando na esteira, sabe? Mas assim, quando a gente tá reestruturação é um pouco diferente porque eh, toca eh topup que encher cliente, ou seja, eu tô skipando, né? Então,

**Ronaldo Dias:** Porque ele já é cliente.

**Aurelio Saraiva:** é um processo diferente isso. Eh, mas aqui, cara, eu não vejo eu não vejo como a gente migrar os dados da esteira antiga paraa esteira nova, tá? Eh,

**Ronaldo Dias:** Vai ser compatível.

**Aurelio Saraiva:** o que o que é é é incompatível, sabe?

  
  

### **00:30:03**

  

**Aurelio Saraiva:** O que dá para fazer em algum momento ou é ter algum tipo de estrutura, né, que eu consuma consuma informação da da externa antiga, né, para eh acelerar alguma coisa, mas sempre para um demente, nada de nada de eh migração do dos

**Ronaldo Dias:** É,

**Aurelio Saraiva:** dados, né? É, não faz nenhum sentido.

**Ronaldo Dias:** é até na esteira antiga é meio que eu sou on um demand também. Então, sei lá, o cliente chegou na etapa de matrícula, aí tem um processo que checa a matrícula do Lí anterior e copia o documento se tiver na validade,

**Aurelio Saraiva:** Uhum.

**Ronaldo Dias:** sabe? Então, tem um

**Aurelio Saraiva:** É, sim. Mas eu, mas eu não me preocuparia com essa parte de dos dados nesse momento, sabe? Eu acho que assim a a gente tem que fazer bem feito e a entrada ali de novo e fazer ele converter bem feito. Uma vez que a gente resolve isso aí, beleza, depois eu olho pro passado, né? Aí esse olho pro passado ali, né? Aí eu posso resolver de várias formas diferentes, não significa que eu tenho que desligar a esteira antiga em seguida, né, por causa disso.

  
  

### **00:30:59**

  

**Aurelio Saraiva:** Mas é e aí a gente vê como resolve isso aí, né?

**Ronaldo Dias:** Podendo só desligar o Camunda, já dá uma economia lascada. Camunda já tá acho que uns .000 o Camunda por mês, mais ou menos o RS dele.

**Eduardo Maçan:** Ixe, você você acha que essa essa limitação, essa coisa da gente vai ser um impedimento pra gente subir assim essa questão dos returnings e tal,

**Ronaldo Dias:** É, é. Aí vem o ponto da conversão, tá?

**Eduardo Maçan:** quanto quanto Tem ideia de

**Ronaldo Dias:** Return representa bastante em home, é muita coisa. Return top.

**Eduardo Maçan:** quanto?

**Ronaldo Dias:** Eh, nossa, a Ol mostrou, me fugiu agora. Eu chutaria uns 60% por aí.

**Eduardo Maçan:** Caramba, 60%.

**Ronaldo Dias:** É muito, é muito. Só top já é uns 20 e poucos por da originação, porque o topup de home o ticket é alto e returning tem muito aquela questão do cliente, ele vem, ele não é o momento dele, ele volta depois. Então é bem relevante em originação. Não tô dizendo que essas features de recuperar dados é responsável por isso, tá?

  
  

### **00:32:13**

  

**Eduardo Maçan:** Uhum.

**Ronaldo Dias:** Mas com certeza são facilitadores para esse público, né?

**Eduardo Maçan:** É porque assim, eh, algum caminho a gente vai ter para habilitar isso, então ter que habilitar isso. Não dá pra gente pensar na nova plataforma só para usuários novos. Ou a gente pegaria, olharia, opa, eu não conheço o Aurélio, nunca vi o Aurélio, beleza, ele tá na na plataforma nova, se eu já conheço, jogo ele para antiga, sei lá.

**Ronaldo Dias:** É,

**Eduardo Maçan:** Mas a gente tava falando de não deir público,

**Ronaldo Dias:** mas é,

**Eduardo Maçan:** né?

**Ronaldo Dias:** então não, mas acho que aí ali aí a gente diminui muito o share porque return é é bem expressivo em volume E o ciclo de vida de home é muito longo, né? Então, até a gente zerar essa base antiga ali para para ter segurança que dá para rodar bem na nova vai chão.

**Aurelio Saraiva:** Uhum. É, mas assim, eh, independente ali, rapidinho, desculpa, ô Renato, eh, tipo, a parte lei de return, né, é, é como se fosse a última feature do da migração, sabe, antes de desligar a esteira antiga, né?

  
  

### **00:33:15**

  

**Aurelio Saraiva:** Enquanto eu ainda tô lidando, identifiquei o cliente, eu vou me focar ele talvez para pra estrutura antiga, né? Se é cliente novo, vou botar para cá. Só que eh em que momento que eu desligo a a arquitetura antiga, né? A partir do momento que eu trouxe uma feature paraa nova arquitetura aqui que busca os dados, né, eh, para dar continuidade no processo, né, aí sim, ele tem que adaptar o orquestrador e tudo mais para poder começar a fazer bypass, né, em alguma em algumas etapas do fluxo, né, eu não vejo, eu não vejo um problema, tá? Me parece bem OK, eh, inclusive não se preocupar com isso nesse momento,

**Ronaldo Dias:** E no geral é documento,

**Eduardo Maçan:** Então,

**Ronaldo Dias:** tá? Eh,

**Aurelio Saraiva:** né?

**Ronaldo Dias:** que acho que o pessoal reaproveita mais informação.

**Aurelio Saraiva:** E e tá tudo em document.

**Ronaldo Dias:** Não,

**Eduardo Maçan:** e aí?

**Ronaldo Dias:** Rome não,

**Aurelio Saraiva:** Hã,

**Ronaldo Dias:** home não.

**Aurelio Saraiva:** R não tá em docum.

**Ronaldo Dias:** Home não, infelizmente não. Tava tudo na base do core.

  
  

### **00:34:04**

  

**Eduardo Maçan:** Então, o o que eu queria era que a gente tivesse esses grandes blocos e a gente ordenasse esses grandes blocos para mostrar uma proposta de de visão macro do que é o projeto. Mesmo que a gente saiba que a gente vai chegar no meio, vai descobrir alguma coisa e mudar o caminho, mas a gente deveria mostrar, olha, a gente pensou nisso, nisso, nisso, nisso, a gente tá alocando aqui, aqui, aqui nso, disso e daquilo. E a gente ter essa discussão na próxima monthly, semana que vem. Discussão não, né? essa apresentação.

**Renato Filippelli:** Falando desses casos de de volta, não não poderia ser uma atividade eh pro consultor e tem um link que vai no legado e traz todas as informações. Assim, acho que de alguma forma se tiver a necessidade de ver dados antigos, no primeiro momento, a gente poderia facilitar dessa forma e depois evoluindo com funções automáticas.

**Ronaldo Dias:** mitiga, mas é, não é tão escalável, né?

**Renato Filippelli:** Ah,

**Ronaldo Dias:** No primeiro momento,

**Renato Filippelli:** não, de fato.

**Ronaldo Dias:** primeiro momento atende, mas não é escalável,

  
  

### **00:35:10**

  

**Renato Filippelli:** Mas assim,

**Ronaldo Dias:** né?

**Renato Filippelli:** isso em teoria não inviabilizaria.

**Ronaldo Dias:** Viabilizar tem uma área de trabalho braçal em home, inteligência operacional, é o tipo de trampo que eles fariam, tá? Não, nada de errado. É, é, é o tipo de trabalho que é mais burocrático ali, manual e eles são, querendo uma mão de obra mais barata comparado com as outras que a gente tem de analistas esteira.

**Aurelio Saraiva:** Tá? Eh, queria aproveitar os 15 minutinhos que a gente tem aí para ver se a gente então bate o martelo na na pelo menos na estratégia macro, tá?

**Eduardo Maçan:** Sim,

**Aurelio Saraiva:** E aí a gente comunica porque senão a gente vai sair daqui correndo no finalzinho e não vai sair com

**Eduardo Maçan:** sim, sim, sim.

**Ronaldo Dias:** Eh,

**Aurelio Saraiva:** eh percepções e não com decisões.

**Eduardo Maçan:** Isso

**Aurelio Saraiva:** É, então assim, a gente então a gente eh 100% confortável, diria que é complicado, a gente todo mundo tá,

**Eduardo Maçan:** Sì.

**Aurelio Saraiva:** mas eh então seguim seguimos com essa estratégia, aquele desenho ali que eu que eu comentei meio que bem alto nível em si, né?

  
  

### **00:36:14**

  

**Aurelio Saraiva:** Ou seja, Liteform não tocamos, né? terá no momento eu rodo a sei lá PQ ou qualquer coisa do gênero, eu tenho uma etapa de ali de proposta, né? Uma vez que eu tenho essa proposta, eu simplesmente continuo na esteira antiga, né? Uma vez que eu entreguei isso aqui, eu eh avanço isso para paraa esteira paraa esteira nova, né? Aí na esteira nova a gente faz o processo que a gente fez até agora, que é eh big bang, né? Ou seja, é construir ferramenta de backofice e um monte de tarefas de assistidas ali,

**Eduardo Maçan:** Olhex,

**Aurelio Saraiva:** porque no final o home é decisões assistida em quase todo e no final do da esteira

**Ronaldo Dias:** Exato.

**Aurelio Saraiva:** continua igual tanto para ambas ali, ou seja, não tocamos o minutador, não tocamos em contrato e nem mexemos nada com a com a esqueci o nome do fornecedor lá, né,

**Ronaldo Dias:** Oxi,

**Aurelio Saraiva:** né?

**Ronaldo Dias:** oxi.

**Eduardo Maçan:** olhe. Eu falei, olha,

**Ronaldo Dias:** Olha,

**Eduardo Maçan:** ol.

**Ronaldo Dias:** olha a PM.

**Aurelio Saraiva:** eh a Ox, né?

  
  

### **00:37:13**

  

**Aurelio Saraiva:** Eh, então, eh, seguimos com essa com essa estratégia, né? E aí, um outro ponto só é que assim, uma vez que a gente entrega essa primeira etapa de proposta, tá, em si, eh, eu acho que é é importante que o time de Catal e o time de home que for ficar para fazer, eles assumam essa parte primeiro ali do do projeto, tá? para ficar fazendo fing de de conversão, de melhorias, né? Porque isso vai acontecer uma vez que a gente entregar isso, né? O time vai ficar querendo eh otimizar a conversão no dia a dia o tempo inteiro. Só que o time de modernização precisa estar focado na naquele outro bloco grande, não ficar preocupado com a conversão ali, né? Eh, então eu acho que a gente só tem que estabelecer que uma vez que a gente entrega, ou seja, entregamos com a com a com a conversão igual ou similar, né, maior ou similar, né, é o time de Catelhó e outras assume a evolução de qualquer tipo de kicin que role dessa

**Ronaldo Dias:** Eu acho uma boa

  
  

### **00:38:17**

  

**Aurelio Saraiva:** etapa.

**Ronaldo Dias:** que acho que agrada os dois lados ali, né? A gente não fica preso com com ficar evoluindo isso e também saber o quiser evoluir é a critério dela e já vira até um handover ali também deles assumirem o ownership da nova arquitetura também.

**Aurelio Saraiva:** Sim, porque senão vai começa a vir um monte de demanda, sabe? E aí o time desfoca e não. não consegue entregar o que é importante ali para para aquele grande bloco que é já é trabalhoso.

**Ronaldo Dias:** É, eu tô confortável.

**Eduardo Maçan:** Eh, você coloca o esse resumo no no diagraminha de sequência ali pra gente evoluir a apresentação, Ronaldo.

**Ronaldo Dias:** Coloco, coloco.

**Eduardo Maçan:** Aí a gente fala assim, ó, a gente faz mais uma revisão aqui, fala: "É isso realmente?" E aí a gente parte disso para uma documentação e para apresentação.

**Ronaldo Dias:** Boa. E aí, só para morrer de certeza aqui, um ponto que talvez ficou mais ambíguo para mim. Parte de um minutador, a gente não, a gente melhora alguma coisinha, mas segue ele como tá. Mas tem uma parte pós emissão que é alienação da garantia, liberação de recurso, onboarding servicing.

  
  

### **00:39:31**

  

**Ronaldo Dias:** A ideia, nesse caso, mantemos a estrutura como tá, porque senão vira caminho crítico para contracts também, porque contracts teria que saber lidar com liberação viap e alienação via que é até BSP,

**Aurelio Saraiva:** У.

**Ronaldo Dias:** não é nem contrax, né?

**Aurelio Saraiva:** Isso. Eh, quando eu falo ali o minutador, o contrato, toda essa parte, né? Eh, tudo que tá daquele ponto em diante continua do jeito que tá manual, né? O que tá sendo feito.

**Ronaldo Dias:** Tá. Emissão paraa frente.

**Aurelio Saraiva:** Onbard, isso, onboard manual, desembolso manual, eh, geração de certificado manual. Cara, segue tudo igual ali.

**Ronaldo Dias:** Já é tudo, já é tudo manual,

**Aurelio Saraiva:** É,

**Ronaldo Dias:** é tudo no PF.

**Aurelio Saraiva:** já é tudo manual. Então, assim, segue todo ali, né? Por quê? Eh, pra gente não ter que fazer o onboard manualmente em service, contract tem que assumir. Só que para contract para assumir, ela tem que adaptar, suportar, suportar home, né? Para suportar home, ele vai ter que suportar desembolso, vai ter que suportar assinatura, ou seja, é um grande big bang aí de também, né?

  
  

### **00:40:29**

  

**Ronaldo Dias:** Eh Так.

**Aurelio Saraiva:** Então, dali em diante a gente segue igual, tá? Então, a eh eu assim, eu simplifiquei bastante com o minuto ali, tá, Ronaldo? Mas se você sabe o as etapas ali um pouco mais claras, né, eh, para deixar mais claro para todo mundo que tudo que a partir dali é segue igual, né, fica melhor, tá?

**Ronaldo Dias:** Eu materializo ali com emissão do contrato, liberação, operações carta horárias, esse tipo de coisa. eu tento segmentar um pouquinho ali para ficar claro para todo mundo, mas boa.

**Aurelio Saraiva:** Renato preocupações.

**Renato Filippelli:** Não, acho que é mais entrar nos detalhes mesmo. Vamos que vamos.

**Ronaldo Dias:** Boa. Eu não lembro se eu te passei, mano. Depois eu te passo as classes do core que gerenciou essas partes. Tento passar um pouquinho do caminho das pedras ali, tá? O do Homecore bom que o Homecore é bem parecido com core. Então se você já interagiu alguma vez com core, acho que não séri de benefícios, mas se teve contato, você deve ter alguma familiaridade com ele.

  
  

### **00:41:40**

  

**Renato Filippelli:** B

**Ronaldo Dias:** Belê.

**Eduardo Maçan:** Beleza. E só para aproveitar aqui o para comentar com a Aurélio. com essa zona toda que tá tendo aí com vulnerabilidade no PHP, eu vou dar uma acelerada lá com o pessoal de Home Fim pra gente botar um um uma data pra gente finalizar aqueles experimentos que a gente

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** fez e já subir pra produção ou a migração lá dos que o Ronaldo até mencionou um pouquinho mais cedo, a migração lá do de Rome Fim de PHP para para frontending react, full react lá que eles fizeram. Então, aproveitar aí a oportunidade e dar visibilidade ali pro pro Ricardo do que a gente fez. Falei pro André também já puxar um checkpoint pra gente setar isso e já vamos mostrar pro pro Forcano e tal. Ó, a gente já vinha tratando, usando IA para traduzir, 60% do código em PHP tá pronto pra gente migrar e eliminar esse tipo de problema no futuro.

**Aurelio Saraiva:** Ah,

**Eduardo Maçan:** Aproveitar para fazer isso.

**Aurelio Saraiva:** legal. Eh, cara, vamos fazer uma um papo ali com o time de de Home Fin que tá fazendo, tocando essa frente aí, tá?

  
  

### **00:43:01**

  

**Aurelio Saraiva:** Eh, só pra gente ver o em que estágio que tá ali assim, eu tenho pouco contato ali assim, tá? Então, mas para me aproximar eh que estágio que tá eh e quais são as próximas etapas pra gente colocar em profissão, tá? Eh,

**Eduardo Maçan:** Sim.

**Aurelio Saraiva:** só pra gente não ficar eh chegar lá, por exemplo, ah, não, tem botar em produção quando? Amanhã,

**Eduardo Maçan:** Não.

**Aurelio Saraiva:** sabe?

**Eduardo Maçan:** Pois é.

**Aurelio Saraiva:** E aí?

**Eduardo Maçan:** Não,

**Aurelio Saraiva:** Eh,

**Eduardo Maçan:** mas antes de divulgar para fora,

**Aurelio Saraiva:** não dá certo,

**Eduardo Maçan:** eh, a gente vai fechar isso. Eu vou pedir pro Eu pedi pro André chamar esse checkpoint e eu vou pedir para incluir você

**Renato Filippelli:** S

**Eduardo Maçan:** também.

**Aurelio Saraiva:** tá bom?

**Eduardo Maçan:** Aí a gente bota essas condições, vê o que falta para levar para lá, coloca uma data e já se livra de uma parte do problema. Hoje essa é a semana da segurança, gente. É a CIPA virtual.

**Renato Filippelli:** M.

**Ronaldo Dias:** Mas essa do PHP a gente deu sorte que até que se resolveu de boa, porque tem, dependendo da versão que você tá ali, tem break changes violentos de tipo para uma versão mais nova ali que tem que não tinha

  
  

### **00:43:59**

  

**Aurelio Saraiva:** Dexter,

**Ronaldo Dias:** vulnerabilidade.

**Aurelio Saraiva:** Dexter, por exemplo, Dexter, a gente não consegue fazer upgrade 7.1.

**Ronaldo Dias:** Eh, ele tá em qual versão você sabe? É, ele não é tão velho, hein?

**Aurelio Saraiva:** Hã?

**Ronaldo Dias:** É velho, mas não é tão velho.

**Aurelio Saraiva:** É, não é velho. Sim,

**Ronaldo Dias:** Ô, já eu trabalhei já com PHP5.

**Aurelio Saraiva:** é velho. Ele tá, ele tá lessa versão já faz alguns anos já.

**Eduardo Maçan:** Eu comecei,

**Ronaldo Dias:** É, não, quando eu mexia com o PHP já tinha tinha saído o set, aí eu parei de mexer com PHP

**Aurelio Saraiva:** É, então eu mexi,

**Eduardo Maçan:** eu comecei três aqui.

**Aurelio Saraiva:** eu mexi com quatro e aí eu fiquei muito feliz que eu,

**Ronaldo Dias:** também.

**Aurelio Saraiva:** nossa, saiu para HP5 com um monte de estrutura de classe.

**Ronaldo Dias:** Pô, tem tryet, né? Tem trcat e vida.

**Aurelio Saraiva:** É, cara. Nossa.

**Ronaldo Dias:** Para quem nunca mexeu,

**Aurelio Saraiva:** E eu comprei e eu comprei uma revista na banca,

**Ronaldo Dias:** PHP4 não tem.

**Aurelio Saraiva:** né, com eh todas as novas features do PHP5.

  
  

### **00:44:41**

  

**Eduardo Maçan:** Eu a minha eu tinha lá quando eu tava no Debian, eu tinha como é que funciona o Debian? Todo mundo tem que assinar as chaves uns dos outros, né? Se você tem uma chave criptográfica assinada por um por alguém ali, o pessoal confia na sua chave, blá blá blá. Eu tinha a minha chave criptográfica assinada pelo Rasmus Lerdorf, quando eu encontrei com ele em Porto Alegre. O cara trabalhou na Prossergs, para vocês terem uma ideia,

**Ronaldo Dias:** Caraca.

**Eduardo Maçan:** ele fala português, o criador do PHP. Eh,

**Ronaldo Dias:** Legal.

**Eduardo Maçan:** mas enfim, não tenho mais a chave assinada por ele e também não quero ter nada assinado por PHP na minha,

**Ronaldo Dias:** Coitado. A linguagem ficou estigmatizada,

**Eduardo Maçan:** tipo,

**Ronaldo Dias:** né,

**Eduardo Maçan:** meu novo Visual Basic.

**Ronaldo Dias:** pô?

**Aurelio Saraiva:** É visual basic,

**Ronaldo Dias:** Mas pagou pagou muito boleto.

**Aurelio Saraiva:** mas a internet, mas a internet roda em cima do PHP ainda, gente.

**Eduardo Maçan:** Não, pois é. Só só o que tem de WordPress aí na na Tanto que assim o eu eu curti uma solução que apareceu agora, eu tava correndo atrás também porque a minuto tem um blog que tá lá defasado há anos com um bto velho rodando numa máquina.

  
  

### **00:45:45**

  

**Eduardo Maçan:** Aí assim, eles limitaram no Cloud Flare os métodos para get eh head e options. Então assim, nenhum put, nem post aquele.

**Aurelio Saraiva:** Угу.

**Eduardo Maçan:** Então meio que deu uma mitigada legal, né? Porque virou um blog read only mesmo com o código ainda lá e tudo mais. E aí a gente ganha tempo para corrigir. Mas, pô, que coisa, cara. A semana do como é que foi aquele último do Java do log lá?

**Aurelio Saraiva:** Non,

**Ronaldo Dias:** Ai não que eu tinha o log com ação de log

**Aurelio Saraiva:** non.

**Eduardo Maçan:** do J ForJ lá,

**Ronaldo Dias:** com log for J.

**Eduardo Maçan:** o log for J.

**Aurelio Saraiva:** Fechou.

**Eduardo Maçan:** Nossa,

**Ronaldo Dias:** É.

**Eduardo Maçan:** essa foi uma zona também. Beleza,

**Ronaldo Dias:** Aí pega todo mundo.

**Eduardo Maçan:** gente. Valeu. Só aproveitei os últimos minutos para dar esse toquezinho pro Aurélio ali e vou correr aqui para ver como é que estão andando as coisas

**Ronaldo Dias:** E boa,

**Eduardo Maçan:** de segurança ali no México e no inseguros.

**Ronaldo Dias:** massa.

  
  

### **00:46:37**

  

**Ronaldo Dias:** Acho que só um ponto, depois eu trago mais detalhe ali para você.

**Eduardo Maçan:** Eu

**Ronaldo Dias:** Mas conversando com a Gabi ali no cenário que a gente tava com com a conversão catastrófica, né, hoje tá melhor já, mas ela sugeriu talvez, pô, se a gente fazer um pente fino no que tenha mais para para autoecity de feature, que pode estar escapando, porque que a conversão não tá batendo e talvez fazer um mutirão warro para antecipar essas fitção, algumas coisas do tipo.

**Eduardo Maçan:** sou tudo a favor.

**Ronaldo Dias:** Aí o mutirão eu puxaria gente de trust, de contracts, de algum cuto canto. Eles não estão puxando nada diretamente ligado a seguros e autoecut.

**Aurelio Saraiva:** Ja. Uma

**Ronaldo Dias:** Então o pratin cai ali são geralmente devoluções da das plataformas e contracts,

**Aurelio Saraiva:** dúvida.

**Ronaldo Dias:** o que estaria vendo paraa home,

**Eduardo Maçan:** Não,

**Ronaldo Dias:** né?

**Eduardo Maçan:** vamos embora.

**Aurelio Saraiva:** Uma uma dúvida, Ronaldo. O aquelas filtr lá do que a gente tem pendente, né, tanto do garantidor quanto da outra lá. Qual que é a data pra gente tá com isso aí em produção?

  
  

### **00:47:34**

  

**Ronaldo Dias:** O garantidor fim do mês a gente termina.

**Aurelio Saraiva:** F do mês,

**Ronaldo Dias:** Eh,

**Aurelio Saraiva:** semana que vem.

**Ronaldo Dias:** exato.

**Aurelio Saraiva:** Yeah.

**Ronaldo Dias:** já tá avançando e o Greyzone de crédito também. As duas estão mirando pro pro fim do mês.

**Aurelio Saraiva:** Então, teoricamente, eh, o que mais vai faltar pra gente tirar o fall?

**Ronaldo Dias:** Edição de dados. Eh, a gente tem descarte por edição de dados. E aí o ponto que a Gabi provocou e eu acho justo, a gente tá pegando muita coisa com entrevista com o usuário. Você tá entrevistando, pergunta: "Ah, tal coisa, que feature que você tem que não usa?" Daí brota coisas de vez em quando. Aí às vezes a gente acaba encontrando coisas meio na tentativa e erro, né? Brotou um caso novo, sei lá, brotou agora um caso de placa Mercosul que a gente não sabia da existência. Então não sei se é um caso contornável, por exemplo, na informalização, alguma questão com a placa Marcos. Eh, aí a gente vai tentar fazer agora talvez um esqueci a palavra agora, um per com a operação,

  
  

### **00:48:36**

  

**Aurelio Saraiva:** Muito bom.

**Ronaldo Dias:** né? com modo sombra ali, com a operação ali com para ver se vê diferenças do que tem aqui ou não. E a gente tá sondando um ponto que talvez passou batido se do mesmo jeito que eu falei de home que tem umas automações,

**Aurelio Saraiva:** Угуm.

**Ronaldo Dias:** coisas que rolam meio que por fora da estrutura, eh, que não pode estar otimizando coisas na esteira antiga que a gente não esteja fazendo de forma equivalente aqui. Então, sei lá, um reaproveitamento de alguma coisa, não sei, a gente vai entender se tem isso, alguma coisa rodando por fora ali. Somente agora que a gente tá no mundo de builders e todo mundo cria coisas,

**Aurelio Saraiva:** Uhum. Sim.

**Ronaldo Dias:** é provável que tenha soluções desse tipo.

**Aurelio Saraiva:** É, mas eu eu só toma tomaria cuidado para não eh perder o foco na com o time, tá?

**Ronaldo Dias:** Sim,

**Aurelio Saraiva:** Eh,

**Ronaldo Dias:** sim.

**Aurelio Saraiva:** tipo, cara, tem que fazer, tem que liberar o fall, tá? Independente se tem se vai descobrir mais coisas na na esteira antiga ou não de coisinha, cara, arranque esse fallback fora, né?

  
  

### **00:49:33**

  

**Aurelio Saraiva:** Não significa que eu vou aumentar o percentual de de rollout ali assim,

**Ronaldo Dias:** Aham.

**Aurelio Saraiva:** sabe? Significa que eu vou matar esse fallback, né? Eh, e aí sem o fall enxergar talvez a a as dores reais,

**Ronaldo Dias:** Aí não vai ter,

**Aurelio Saraiva:** sabe?

**Ronaldo Dias:** eles não vão descartar porque não descartar não vai resolver,

**Aurelio Saraiva:** Porque sim,

**Ronaldo Dias:** né?

**Aurelio Saraiva:** descartar não vai resolver, então vai vai ficar mais evidente, tá? Eh, mas para poder a gente eh ter o foco de desligar esse fallback e focar em aumentar o percentual, que que tá faltando agora pra gente resolver a conversão, né? Aí sim o foco vai em cima inteiro da conversão.

**Ronaldo Dias:** Boa. Não, então a gente tá indo nessa linha. A ideia seria pro curto prazo antecipar o que já tá ali mapeado, que é garantidor, essas coisas já tá rodando, e encontrar uma forma de antecipar a edição de dados. Eh, porque a gente tá perdendo lead às vezes porque precisa trocar um e-mail, precisa trocar eh ajustar renda, coisas que a gente não tem como fazer.

  
  

### **00:50:29**

  

**Ronaldo Dias:** Então a ideia é tentar antecipar esse tipo de coisa, essa edição. E aí depois acho que podemos desligar o fall e aí entra nessas talvez

**Aurelio Saraiva:** Угуm.

**Ronaldo Dias:** pequenas mudanças aí que deve rodar por debaixo do capô ou que o usuário nunca materializou pra gente. A gente fala semanalmente com as três áreas da operação e ninguém traz nada muito novo. Então, vamos ver Talvez até para eles é novidade também que roda ali meio mágico na esteira. Esses processos de home, por exemplo, que eu citei, que recuperam dados, documento, é meio automágico, é coisa de BP, uns make de BP lá que carrega informação.

**Aurelio Saraiva:** É, tem o tem algumas coisas que tem ter ocultas lá em alto,

**Ronaldo Dias:** Não.

**Aurelio Saraiva:** né, que são umas asomações de pH, que são extensões que são instaladas no browser, que automatizam algumas coisas dentro do MDO, sai clicando sozinho e preenchendo coisa.

**Ronaldo Dias:** É, então aí eu não sei o quanto isso faz diferença.

**Aurelio Saraiva:** Então,

**Ronaldo Dias:** Isso não tem na nova,

**Aurelio Saraiva:** é, eu não sei, é, eu não sei o quanto que faz diferença, né, mas eu não tô dizer pra gente investigar, por exemplo, eu meteria meteria o louco,

  
  

### **00:51:35**

  

**Ronaldo Dias:** mas é é o tipo de coisa que que tem,

**Aurelio Saraiva:** fecharia os olhos,

**Ronaldo Dias:** né?

**Aurelio Saraiva:** fecharia os olhos para pra existência desse tipo de coisa, né? Mas eh,

**Ronaldo Dias:** É,

**Aurelio Saraiva:** pode

**Ronaldo Dias:** é. Então, o ponto mais importante é que hoje pelos no grupo que a gente tá tendo, comparando bananas com bananas ali, eh, a gente tá conseguindo levar um volume equivalente até fechar a pasta a esteira nova, equivalente à esteira antiga, a gente perde informalização, que aí acho que é onde a gente talvez tem esses pontos que talvez não tão tão bem azeitados ali de falta alguma coisa para editar.

**Aurelio Saraiva:** Угу.

**Ronaldo Dias:** Eh, um cliente que tem dificuldade de comprovar renda. O meu receio maior é algum fluxo não tá tão bacana. Ele tá implementado, mas não tá tão bacana. Então, por exemplo, tem cliente que sobe três vezes o documento errado no auterviço de comprovação de renda. Eh, e aí a operação descarta para não ficar onerando a mesa. Eh, a gente implementou esse o refluxo, mas o cliente fica mandando o que ele acha que é e não necessariamente o certo.

  
  

### **00:52:39**

  

**Ronaldo Dias:** É estante que isso não acontece tanto porque o consultor entra. A gente colocou o consultor, mas o consultor não é rápido o suficiente. O cliente às vezes em 30 minutos ele manda três vezes e é negado.

**Aurelio Saraiva:** Entendi.

**Ronaldo Dias:** Tem algumas coisas que talvez a gente vai ter que azeitar ali para cercar.

**Aurelio Saraiva:** Mas a gente não eh essa essas três vezes que a gente manda aí não aparece no aparece nas step da lápis.

**Ronaldo Dias:** Aparece, aparece ele.

**Aurelio Saraiva:** É, então dá para pegar por lá, né? Essas anomalias.

**Ronaldo Dias:** Então pega, a gente pega, a gente tem esses casos.

**Aurelio Saraiva:** É.

**Ronaldo Dias:** Tanto que o a esse combinado a gente foi até

**Aurelio Saraiva:** Угуm.

**Ronaldo Dias:** com números. Esse combinado vamos vamos até três porque depois de três ninguém tava fazendo mais, ninguém acertava. O usuário que mandava 10, ele mandava sempre errado. Às vezes ele ficava mandando mesmo. Eh, em residência a gente conseguiu melhorar com mensagens diferentes na tela pro usuário ter um pouco mais de detalhe do que precisa fazer.

  
  

### **00:53:29**

  

**Ronaldo Dias:** Agora a renda a gente tentou mudar, mas não teve o mesmo efeito, não foi tão efetivo. Então eu tenho, muita gente envia a documentação, só que envia a documentação errada, principalmente paraa renda.

**Aurelio Saraiva:** É, mas aí talvez se caso melhor desligar a documentação de renda e deixar a tarefa manual por enquanto,

**Ronaldo Dias:** Talvez. talvez.

**Aurelio Saraiva:** sabe? Se for o caso,

**Ronaldo Dias:** Eh,

**Aurelio Saraiva:** desliga e delega paraa operação resolver, sabe? E aí,

**Ronaldo Dias:** é exato.

**Aurelio Saraiva:** E e foca em resolver isso aí depois que eu desligi a esteira antiga.

**Ronaldo Dias:** Então, hoje a gente tem os públicos que são mais enroscados que já sai da IA e vai pro consultor, por exemplo, direto. Então aqui acho que talvez dá para deixar o cliente tentar enviar a primeira vez se ele não conseguia a gente forçar a ser via consultor, alguma coisa assim.

**Aurelio Saraiva:** É,

**Ronaldo Dias:** Mas o que a gente faz com a coleta do boleto?

**Aurelio Saraiva:** eu eu acho que é eu acho que o fato a gente pode estar perdendo conversão de tentar forçar a demais o autoserviço quando o cliente não tá preparado. E a nossa experiência não tá preparada, porque assim, a gente fez tanta mudança na na experiência cliente que e é afinal ela impacta,

**Ronaldo Dias:** Exato.

**Aurelio Saraiva:** né?

**Ronaldo Dias:** Ela não é igual, né?

**Aurelio Saraiva:** Ela não é igual, né?

**Ronaldo Dias:** Exato.

**Aurelio Saraiva:** E olha que a gente nem mexer no LF que seria pior.

**Ronaldo Dias:** Ah, não. Aí, aí, meu Deus do céu. Aí eu já tava se eu já tô perdendo sono aqui, entrando 7 horas da manhã.

**Aurelio Saraiva:** Gente, eu vou precisar sair, tá?

**Ronaldo Dias:** Vou precisar também paraa próxima.

**Eduardo Maçan:** Valeu, gente.

**Aurelio Saraiva:** Ciao

  
  

### **A transcrição foi encerrada após 00:54:56**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr