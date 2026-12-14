# **ð Observações**  

 dez. 10, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leonardo Willers Alves Pinto](mailto:leonardo.willers@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjEyMTBUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Anotações do Gemini](https://docs.google.com/document/d/1627lyAlINCR8dFIjun9HJXu-7OmvqbIc5qPf9ow9po8/edit?usp=meet_tnfm_calendar) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?usp=drive_web&tab=t.spoomtwolbwy) 

  
  

### **Resumo**

Revisão de tarefas e esteira de crédito com alinhamento de prazos e novas prioridades  
  
**Status das Tarefas Iniciais**  
Desenvolvimento e code review avançam em várias frentes da esteira. Ajustes no legado e documentação de workflows foram enviados para análise.  
  
**Repriorização e Prazos**  
Demandas foram repriorizadas para focar no Grayzone de repetição. A liberação da edição de renda comercial foi programada para a próxima segunda-feira após testes.  
  
**Aumento de Tráfego**  
O tráfego de leads aumentará gradualmente nas próximas semanas exigindo monitoramento constante. Testes automatizados na nuvem validarão a estabilidade do sistema.

  
  

### **Decisões**

## **Alinhada**

  - **Tratamento da análise de crédito como step macro** A equipe alinhou tratar a etapa de análise de crédito como um step macro unificado.
  - **Execução da reanálise de crédito no Loan Proposal** O fluxo de reanálise de crédito foi transferido para o Loan Proposal utilizando a estrutura de step macro.
  - **Implementação da autorização de steps via log** A autorização para gravação de steps será lançada inicialmente apenas registrando logs antes de ativar o bloqueio.
  - **Repriorização da edição de placa por repetição** A funcionalidade de edição de placa foi despriorizada em favor da priorização do greyzone de repetição.

  
  

### **Próximas etapas**

  - \[Renato Filippelli\] Documentar Reativação: Criar página no Confluence detalhando o passo a passo para reativação de leads via Flexmit. Compartilhar o link da documentação no canal da equipe.
  - \[Gustavo Bertolino\] Validar Reanálise: Realizar bateria de testes nos cenários de reanálise de crédito e na mensagem de bloqueio do backoffice. Confirmar a integridade das correções antes da liberação.
  - \[Mariana Munari\] Documentar Tarefas: Compilar em um documento todas as tarefas de descarte e reestruturação realizadas. Enviar o material consolidado para revisão dos colaboradores envolvidos.
  - \[O grupo\] Testar Fallback: Validar a implementação do Fallback inteligente em ambiente de produção. Monitorar o comportamento do sistema durante a subida de tráfego.
  - \[Renan Santos\] Revisar Épico: Analisar o épico do garantidor para identificar o status das tarefas pendentes. Consolidar os dados para apresentação no refinamento de segunda-feira.
  - \[Leonardo Willers Alves Pinto\] Ler documentação: Consultar a documentação do projeto para obter contexto sobre as atividades atuais. Solicitar acompanhamento aos membros do time para maior entendimento.
  - \[Leonardo Willers Alves Pinto\] Estudar garantidor: Analisar o épico e a documentação do garantidor para compreender o escopo e a solução proposta.
  - \[Gustavo Bertolino\] Compartilhar plano testes: Enviar o plano de testes do garantidor para o Leonardo para permitir a validação integrada e o trabalho conjunto.
  - \[Leonardo Willers Alves Pinto, Gustavo Bertolino\] Testar garantidor: Realizar testes integrados do garantidor em dupla para assegurar a cobertura correta dos cenários e evitar vieses na validação.
  - \[Gustavo Bertolino\] Validar testes orquestrador: Verificar a viabilidade de usar o relatório do pressure test como fonte de validação para os cenários do orquestrador.
  - \[A equipe\] Testar fallback: Executar os testes do fallback inteligente para garantir que não haja impacto negativo na originação de leads.

  
  

### **Detalhes**

**Code Review e Tarefas Iniciais da Esteira**: Mariana Munari relatou que continua focada em tarefas de review, enviando mensagens individuais sobre programas mapeados e trabalhando em ajustes no monitor com Gustavo Bertolino ([00:00:37](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.nv5hi895pv2b)). Leonardo Willers Alves Pinto informou que uma tarefa está em Code review, mencionando que gravou um vídeo de teste para o PR conforme orientação de Alcov ([00:05:49](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.uooovcqyowe)).

-----

**Regras de Alçada e Limitações do Step de Análise de Crédito**: Vinicius Rodrigues explicou que a step de análise de crédito será tratada de forma macro, mas pontuou uma limitação caso seja necessário rodar mais uma política ou chamar processos síncronos e assíncronos simultaneamente dentro do mesmo escopo ([00:05:49](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.uooovcqyowe)). Renan Santos argumentou que o ideal é manter na mesma estrutura por enquanto e separar apenas se surgir uma segunda política ([00:07:02](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.xdb7ve3g1sou)).

-----

**Ajustes no Legado e Soluções para Reanálise de Crédito**: Renato Filippelli relatou estar finalizando o motivo de descarte do evento da LAP, mencionando que um ajuste foi enviado para a esfera legada via Flexmit para mapear motivos de reativação de lead, com documentação a ser compartilhada no canal. Gustavo Bertolino informou que alinhou com Vinicius Rodrigues a solução para reanálise de crédito, puxando ajustes em Loan proposal para identificar derivações para a mesa e marcando-as como Grayzone na nova cadeia ([00:08:02](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.p3eemr8djq3c)).

-----

**Unificação de Workflows e Autorização de Gravação de Steps**: Marcelo Rodrigues (Marcelinho) afirmou que enviou para review a documentação sobre a unificação dos workflows de renegociação e Restructure, além da estratégia de autorização para gravação de steps ([00:09:48](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.oamwh4axj1n6)). Marcelo Rodrigues (Marcelinho) explicou que a abordagem inicial consiste em subir apenas logando comportamentos fora do padrão pré-mapeado para posterior ativação de bloqueios, visando impedir que contas comprometidas avancem na esteira ([00:10:59](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.kqx3szqdwahg)).

-----

**Documentação de Componentes e Alinhamento com o Time de Operação**: Renan Santos perguntou a Mariana Munari sobre conversas com Samuel, ao que Mariana Munari respondeu que a maioria dos casos tratava de descartes e reestruturação, cujos detalhes serão consolidados em documento ([00:12:13](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.e8vo3n5asn7z)). Renan Santos reforçou a importância de documentar o que pode ser feito por components e manter a agenda de troca de sniper nas sextas-feiras com Samuel ([00:13:37](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.8njvkgms4plq)).

-----

**Expectativa para Liberação da Edição de Renda e Dados Profissionais**: Gustavo Bertolino detalhou que, ao concluir as tarefas em desenvolvimento, focará na liberação de flags, validação de cenários com o ajuste de reanálise, testes de mensagens no backoffice e na entrega de Leonardo Willers Alves Pinto ([00:14:40](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.74pnvjfy0v6j)). Gustavo Bertolino projetou que tudo estará concluído até o dia seguinte para permitir a liberação do orquestrador e, em seguida, a edição de dados profissionais no backoffice ([00:15:42](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.cp9ukfkj77fe)).

-----

**Revisão do Épico do Garantidor e Status das Tarefas**: Renan Santos, Gustavo Bertolino e Vinicius Rodrigues revisaram o andamento do épico do garantidor, constatando que as políticas iniciais, documentoscopia, biometria, contrato e vínculo já foram implementadas, restando validar itens como residência, assinatura de contrato do garantidor e pendências em aberto ([00:16:43](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.p9z6laxsrmkq)). Renan Santos sugeriu realizar uma revisão detalhada do épico no refinamento da próxima segunda-feira para definir os próximos passos ([00:19:46](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.w0nk28zi2rio)).

-----

**Repriorização de Demandas, Edição de Placa e Grayzone de Repetição**: Renan Santos e Vinicius Rodrigues discutiram a repriorização de demandas, decidindo despriorizar temporariamente a edição de placa por apresentar complexidade superior à esperada sem uma fonte clara de identificação, e priorizar o Grayzone de repetição para direcionar leads de repetição à análise manual ([00:22:16](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.urr8kiq2jd0a)). Renan Santos informou que Tati conversou com a operação para alinhar o aumento percentual de conversão e as funcionalidades solicitadas ([00:23:17](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.lz6u5ezdur8x)).

-----

**Demandas de CJ Tools, Múltiplas Pendências e Refluxos para Crédito**: Ronaldo Dias e Renan Santos apresentaram demandas levantadas pela operação, incluindo a necessidade de o setor de formalização selecionar mais de uma pendência simultaneamente e manter rastreabilidade estruturada por motivos em vez de notas abertas ([00:24:25](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.yfbhi8c8esu3)). Marcelo Rodrigues (Marcelinho) e Renan Santos discutiram a viabilidade técnica de registrar múltiplos motivos utilizando recursos de query e tags na linha do tempo ([00:27:40](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.9s54oega4w53)).

-----

**Migração de Campanhas de CRM e Eventos de Descarte**: Ronaldo Dias alertou sobre a necessidade de o CRM migrar as campanhas de mensagens para a nova arquitetura antes da desativação do sistema legado, exigindo o envio de eventos de descarte para o CDP e segment ([00:29:58](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.wal5qsntdpkh)). Marcelo Rodrigues (Marcelinho), Renan Santos e Gustavo Bertolino debateram se os eventos devem ser emitidos diretamente pela LAP ou por intermédio de aplicações como Loan products, ponderando sobre trade-offs arquiteturais e o uso futuro do Databricks ([00:31:03](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.l9p1pcd6uy7s)).

-----

**Alinhamento de Prazos para a Liberação da Edição de Renda**: Gustavo Bertolino sugeriu adotar uma postura cautelosa e programar a liberação da edição de renda comercial para a próxima segunda-feira em vez de sexta-feira, visando rodar uma bateria completa de testes e prevenir falhas em corner cases. Ronaldo Dias concordou em alinhar a expectativa com a gestão para refletir esse cronograma revisado ([00:37:27](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.3vftsqxlmfkl)).

-----

**Aumento de Tráfego de Leads e Monitoramento da Esteira**: Vinicius Rodrigues e Renan Santos informaram que o tráfego de leads aumentará de 5% para 10% no dia e para 30% na semana seguinte, representando cerca de 200 a 400 leads diários. Renan Santos e Ronaldo Dias destacaram a importância de a equipe de sniper monitorar a esteira para identificar eventuais gargalos decorrentes do volume mais elevado ([00:38:24](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.9on74wa5bko)).

-----

**Alinhamentos Finais e Orientação para Leonardo Willers Alves Pinto**: Renan Santos informou disponibilidade em trânsito e encerrou os avisos sobre prazos cumpridos. Leonardo Willers Alves Pinto solicitou orientações sobre documentação para iniciar as demandas, ao que Gustavo Bertolino e Renan Santos indicaram o épico do garantidor e os artefatos estruturados no Figma como pontos de partida ([00:40:58](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.sjviaavt4u6e)).

-----

**Execução de Testes Automatizados e Ferramentas**: Gustavo Bertolino detalhou o plano de testes via nuvem para o orquestrador, backoffice e widget, explicando o uso de scripts automatizados. Marcelo Rodrigues (Marcelinho) sugeriu a utilização de pressure tests e relatórios gerados para validar os cenários, enquanto Gustavo Bertolino e Marcelo Rodrigues (Marcelinho) alinharam o compartilhamento dos relatórios de teste com Leonardo Willers Alves Pinto para validação conjunta ([00:44:19](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.521dyl58ocfw)) ([00:46:08](https://docs.google.com/document/d/1O-4ywyY44M8dSAjnWPW3nuy4UqyWlwzFaxmftmFk9iA/edit?ouid=108913238464406425154#heading=h.5bj23w34094p)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Vw2R1EddgFMQaiZbgO9dDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 10, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:37**

  

**Leonardo Willers Alves Pinto:** Ei, Marcelinho

**Marcelo Rodrigues (Marcelinho):** Bom dia.

**Leonardo Willers Alves Pinto:** bem.

**Marcelo Rodrigues (Marcelinho):** caminho aqui.

**Vinicius Rodrigues:** Bom dia, Ja.

**Renan Santos:** Bom dia,

**Vinicius Rodrigues:** Bom dia, Ja.

**Erika Miwa Takahama:** Bom dia,

**Vinicius Rodrigues:** Bom dia, Ja. Acho que falta apenas o ô G entrou. Acho que o Mat tá tá off hoje, né?

**Gustavo Bertolino:** Desculpa demora aí, pessoal. Bom dia,

**Vinicius Rodrigues:** Nada. Tranquilo. Bom dia, Ja.

**Mariana Munari:** É isso. Começando aqui por mim. Eh, eu deix eu mantive essa tarefa de review porque aquele documento que eu mandei para vocês, mas eu já tô fazendo algumas tarefas que tem lá. Tô mandando mensagem para vocês individualmente sobre alguns programas. que eu deixei mapeado lá que eu já consigo corrigir. E aí eu tô também seguindo com tem um ajuste no monitor que eu conversei com o Gustavo pra gente fazer para melhorar também fora os alertas que a gente tem no canal lá porque eu também tô trabalhando. da minha parte é

**Leonardo Willers Alves Pinto:** Boa.

  
  

### **00:05:49**

  

**Leonardo Willers Alves Pinto:** Oi, gente, bom dia. Tudo bem? Eh, gente, basicamente eh essa minha tescola tá em Code review. Ontem, só para tirar uma dúvida mesmo, eu fiz um teste de novo e gravei um vídeo lá que eu tinha falado com Alcov, ele falou: "Ah, grava um videozinho, deixa no PR". Eh, aí eu já deixei, mandei o PR lá pro canal e é isso. Eu tava trocando uma ideia ontem com o Vini para ver qual que podia ser uma próxima tarefa que eu podia pegar, tá? Mas aí qualquer coisa depois a gente troca uma ideia.

**Mariana Munari:** Ne.

**Vinicius Rodrigues:** Boa. Eh, boa, boa. Então, a gente fechou aquela questão de como a gente vai realizar as regras de alçada, né? Então, a gente vai ter tratar a step de análise de crédito como uma step macro. Porém, eu só mais tarde, ontem eu fui pensar num num no detalhe em que se por acaso a gente quiser eh rodar mais uma política dentro da dentro do do bal de análises de crédito, né, que é a, por exemplo, a gente tava pensando em ter uma política onde a gente parametriza com valor máximo e ela decide as regras de alçada.

  
  

### **00:07:02**

  

**Vinicius Rodrigues:** Se a gente precisar fazer isso, essa essa step única de de análise de crédito não funciona, né? Porque se dentro dela eu consigo chamar processos síncronos, aí funciona. Mas se eu precisar chamar uma coisa assíncrona, aí já não já não funciona mais. Porque a step ela ela ajuda justamente nisso, né? Quando ela tá pendem, você chama você chama como você chama de forma síncrona, quando o resultado chegar vi evento, você trata. Daí ficou esse furo que eu acho que que fazer tudo na step não vai ser suficiente, mas a gente pode discutir também no pós dele aí. Vale, Renan.

**Renan Santos:** Eu esperaria o problema, né? Quanto a gente não tem uma segunda política,

**Vinicius Rodrigues:** Não. Sim.

**Renan Santos:** a gente

**Vinicius Rodrigues:** Não, sim. Já é pensando no futuro assim, sabe? Já sabendo que tem esse detalhe se eh se vale o risco de seguir agora ou

**Renan Santos:** isso. Exato. Então,

**Vinicius Rodrigues:** não.

**Renan Santos:** por por enquanto acho que faz sentido ficar na mesma e se tiver uma segunda política, o ideal é separado.

  
  

### **00:08:02**

  

**Vinicius Rodrigues:** О.

**Renato Filippelli:** Não sei porque meus cards não aparecem. Vocês estão me ouvindo? Tô no fone certo.

**Gustavo Bertolino:** Estamos te ouvindo, Renato.

**Renato Filippelli:** Eh, eu tô finalizando o motivo de descarte do evento da Lap. Eh, a gente subiu um ajuste na esfera legada para via Flexmit a gente mapear os motivos que podem ser feito a reativação do lead. Eu vou montar um confluence explicando os passo a passo o que precisa fazer. Aí eu compartilho com vocês ali no canal. Agora a próxima etapa é entender ali os motivos de que a gente pode reativar para parametrizar no FL Smith e ativar o inteligente.

**Gustavo Bertolino:** Boa. Eh, ontem conversando com o Vini, a gente alinhou ali a a como que vai ser a solução para para reanálise de crédito. E aí do meu lado eu puxei o ajuste em LAN proposal para ele ah verificar se teve alguma derivação paraa mesa em algum momento do fluxo da Lapa que tá em voo ali. E se tiver a gente vai eh marcar como Greayzone para que ele tenha uma derivação ali na nova cadeia de de reanálise de crédito.

  
  

### **00:09:48**

  

**Gustavo Bertolino:** Ã por mais que tenha aprovação do motor ali previamente, tá? Então esse fluxo a gente passou e inicialmente iria ser no orquestrador, mas a gente agora passou pro pro Long Proposo para trabalhar com esse com essa estrutura de step macro ali do crédito análise. Então a gente alinha dessa forma. Aí eu também tô puxando, já puxei o ajuste ali do do card, né, do backoffice ali da escolha de de proposta para ele aparecer com uma mensagem mais clara ali para quando tiver bloqueado, enquanto a reanálise estiver rodando. E do meu lado é isso.

**Mariana Munari:** Marinha Tak.

**Marcelo Rodrigues (Marcelinho):** Eu mandei para rever pessoal estão me ouvindo, né?

**Gustavo Bertolino:** Estamos te ouvindo, Marcelinho.

**Renato Filippelli:** Ка. Yeah.

**Marcelo Rodrigues (Marcelinho):** Eh, tô ainda chegando, tá? Eh, eu mandei para review já essas duas aí. Então, uma é a documentação eh da conversa que a gente teve aqui deificar os workflows, né? Qual que é a estratégia que a gente vai seguir? Então, o workflow de alto vai ser único, né?

  
  

### **00:10:59**

  

**Marcelo Rodrigues (Marcelinho):** tanto de eh top first vão ser todos únicos, né? Mas por enquanto a gente vai unificar só aqueles dois lá que train criou, né? Que acho que eles criaram de renegociação separada. Aí a primeira iniciativa, né? Deixando tudo junto de restructury. E aí no segundo momento ali, depois que a gente finalizar as entregas, já tá previsto ficar com o nosso deilã, tá? E a outra é a parte do da aquela autorização, né, pra gente ser mais grande lá na na autorização lá dos de quem que pode gravar os steps. A ideia, a princípio, é subir só logando, né, eh, sem mexer na no comportamento. Ele vai só ficar logando lá se tiver alguma coisa fora do que já tá pré-mapeado, né, de gravação. E aí, se realmente não tiver nada a confirmar, uns uns dias assim e aí se não tiver nada eu já ativo o enforce lá e aí ele passa a bloquear esses asas gravações externas. É importante isso daí porque para não avançar na esteira, né?

  
  

### **00:12:13**

  

**Marcelo Rodrigues (Marcelinho):** Senão a gente pode, sei lá, de de alguma forma, se alguma conta for comprometida, ela pode avançar na esteira sempre que é eh tarefa dela, né? Só o a de lunas poderia completar blockad poderia completar steps automáticos. É isso. Pois eu alinho certinho as estratégias que a gente foi conversando. Conversas

**Renan Santos:** Угу.

**Mariana Munari:** Tem mais algum aqui? Passando para todos.

**Renan Santos:** Boa. Eh, o teu você já comentou, Mária, no começo, né? Ia perguntar se chegou a conversar com Samuel em algum dos casos lá já ou não conseguiu, né?

**Mariana Munari:** A maioria era tudo para descartar.

**Renan Santos:** Так.

**Mariana Munari:** Aí eu cheg acabei não passando. Aí tinha uns de reestruturação também. E aí tem um que era interessante passar para eles que era de para mudar alterar um dado na person, né, que ele tava com o dado errado. Só que eu não consegui. Acho que tá até falando com o Vini sobre isso. Aí depois eu vou pedir para ele me ajudar novamente que acho que era legal passar para eles também.

  
  

### **00:13:37**

  

**Mariana Munari:** Mas fora esses que eu já contando esses que eu já fiz, que eu não cheguei a passar para eles, que é descart, essas coisas, eu vou deixar num documento certinho tudo que eu fiz para passar para eles. Acho que não vale muito a pena para eles só para isso.

**Renan Santos:** Boa Boa. É, a documentação acho que é interessante mesmo, tá? Começar a documentar o que a gente pegar ali, que poderia ser feito por eh components, por celió de components. E e realmente se tiver um que você vai atuar mesmo, é o momento de chamar ele para atuar junto, para já pegar o contexto, tá?

**Mariana Munari:** Sim.

**Renan Santos:** Forma, nas sextas a gente mantém ali a agenda de troca de sniper e eles, os dois, tá bom, um tá de férias, né? Mas o Samuel acho que vai estar presente ali e a gente passa um review para ele da semana também do que que foi. Então funciona

**Mariana Munari:** Aí eu tô trabalhando nas melhorias em paralelo para não ficar,

**Renan Santos:** boa. Perfeito.

**Mariana Munari:** né?

  
  

### **00:14:40**

  

**Renan Santos:** Boa. E como é que a gente tá de expectativa de É que o Mat não tá aqui, né? que o um que tá com ele,

**Gustavo Bertolino:** É,

**Renan Santos:** mas da edição de dados lá, Gustavo

**Gustavo Bertolino:** eh, eu entendo que eu terminando essas minhas tarefas eh que estão ali em desenvolvimento, eu já poderia puxar o a liberação de flags ali Então, qual que vai ser meu meu foco, né? Eu vou já colocar em code review essas tarefas e já vou validar os cenários ali com o ajuste que que eu que eu fiz agora da reanálise, tá? de ter a regra lá de ah, se tem se já teve mês alguma vez pro fluxo, ele vai marcar como greyzone ali. Então, vou focar nesse teste, vou também testar ali a questão do da da nova mensagem ali do backoffice. E aí tem a tarefa do Léo também, que ele mandando pra frente já estaria pronto ali da parte do id do cliente, né? Aí feito isso, entendo que a gente teria já tudo concluído para para liberar a edição.

  
  

### **00:15:42**

  

**Gustavo Bertolino:** Aí eu faria a liberação lá do orquestrador e logo em seguida a liberação ali da edição dos dados profissionais no backoffice. Então esse seria o a sequência ali, tá? Então acho que até amanhã eu teria tudo pronto, tá? Aí seria só mesmo a questão de liberar as flags no momento que a gente achar mais adequado ali. Aí ontem a gente conversando, eu e o Vini, a gente entendeu que eh colocar o step novo de crédit análise ali não seria um bom momento. Então a gente separou as coisas, tá? E ele tá tocando a questão de alçada ali, eh, já com step novo, mas separado da minha entrega para não ter esse acoplamento, tá?

**Renan Santos:** Tá, fechou. Beleza. Então, garantidor ou a gente começa amanhã, dependendo do status do mat ou na próxima segunda. Eu tô tô pensando só quando a gente inicia, porque a gente tem que revisar ainda o quanto falta, porque é difícil passar uma data agora sem ter uma visão do quanto a gente avançou, o quanto quanto falta implementar.

**Gustavo Bertolino:** do garantidor.

  
  

### **00:16:43**

  

**Renan Santos:** Eh, é, não sei se vocês lembram de cabeça o que que a gente chegou a fazer,

**Gustavo Bertolino:** Será? É, a gente só fez uma parte inicial ali do orquestrador, alguma coisa de backoffice, talvez, e de resto a gente não avançou, tá? Eu acho que pelo épico dá para ter uma boa visão,

**Renan Santos:** tá? Foi bem pouco,

**Gustavo Bertolino:** tá?

**Renan Santos:** então.

**Gustavo Bertolino:** Ô Rinal, até porque antes de entrar de férias, eu estruturei ele lá, fiz várias vários ajustes ali para ele tentar para para ele ficar ali espelhando o que precisa ser feito e o quanto que já foi feito.

**Vinicius Rodrigues:** A gente deu uma continuidade ade ali do que o Gustavo e o Mateus já havia feito. Daí acho que a gente já dentre as políticas que tinha para executar, a gente já fez todas. Falta só de residência porque tinha aquela questão se a política residência já vai conseguir lidar com os dois participantes.

**Renan Santos:** Certo.

**Vinicius Rodrigues:** Documentoscopia, biometria também já tá feito. Eh, só não tá no orquestrado. O o o Luís até chegou a abrir PRS para orquestrar isso, porém a gente acabou fechando esse PR sem review, tá?

  
  

### **00:17:48**

  

**Vinicius Rodrigues:** Eh,

**Gustavo Bertolino:** Não continua não.

**Vinicius Rodrigues:** e não continuou.

**Gustavo Bertolino:** Não mudou nem para prod.

**Vinicius Rodrigues:** Exato. Acho que a polícia de contrato também já tá OK. Já já tá integrado. O que falta é o pós pós eh do garantidor que é lidar com a assinatura de contrato que a gente não chegou a olhar esse ponto,

**Gustavo Bertolino:** Eh,

**Vinicius Rodrigues:** mas se eu não me engano a Mari conseguiu passar por todas as tescas ali do do backoffice, tá? Reperente a garantidor. Não sei se ficou faltando alguma coisa, Mari, acho que cobriu bem ali já.

**Mariana Munari:** Eh, eu acho que tem um R que o Luiz abriu que precisa de uma modificação na parte de documento de identidade lá no que ele deixou comigo que eu não cheguei a ver ainda, que é de CPF, que tá aqui no meu nome. Aí teria que validar também. Acho que o PR já tá pronto.

**Vinicius Rodrigues:** Boa.

**Renan Santos:** Boa. Então, acho que avançamos bastante.

**Vinicius Rodrigues:** Sim, sim. Vínculo também já tá feito,

  
  

### **00:18:47**

  

**Renan Santos:** Eh,

**Vinicius Rodrigues:** né? Tá tudo.

**Renan Santos:** depois a gente pode fazer um review então das testes que ficaram, porque tem algumas aqui, ó. Vínculo tá aqui ainda, mas tá on hold, então imagino que foi iniciado alguma coisa ali, talvez. Eh, formalização, que que o senhor comentou de contrato? coletar a assinatura do garantidor no contrato. Isso é que a gente tava discutindo esses dias ali, né, sobre como que ficaria a assinatura que a gente ia revisar lá com o time de cong. Ah, política de garantidor. Beleza. Rodar eh o guarante análises aqui quando quando rolar GR zone na política. Beleza. Geometria. Acho que vocês comentaram que talvez que o que ele começou e parou. Será que é esse coletar e validar biometria do garantidor? Ou esse foi ou não foi iniciado? é que tem os dois aqui, né? Do entidade tá aqui e biometria tá aqui, que são os relacionados com trust ali, né? Mais relacionados com

**Vinicius Rodrigues:** É, não sei se tem tesque duplicada, mas a gente revisa e vê o que que ele fez e o que essa tesca tá pedindo.

  
  

### **00:19:46**

  

**Renan Santos:** boa, fechou. Eu vou, provavelmente o Cloud consegue pegar ali o que foi entregue, porque eu tô pensando por causa do prazo, mas tá tranquilo. Eh, não tem nada que insira aqui. Ele vai conseguir pegar teste, consegue pegar código, modificação. A gente começou isso em outubro, vai ser basicamente nos últimos dois meses ali ele verificar o que que que ficou. Acho que dá para dar um review aqui. Eu vou vou tentar fazer isso com base na no épico, se ele consegue dar uma informação decente aqui, mas depois a gente faz um review nosso, mas que pode ficar na segunda, tá? Eu já tinha alinhado com a Tati ali, que provavelmente a gente não entregaria na próxima semana, né? Porque a gente priorizou outras coisas. Eh, mas no review de segunda a gente pode na no refinamento de segunda-feira a gente pode falar de garantidor, retomar o que falta e e ver o que falta avançar. Fechou. Eh, aí do Léo, do próximo, próximas tesques ali, acho que se quiser já começar a dar uma olhada aqui no garantidor, ver o que que avançou, fazer um pouquinho desse desse review, é o próximo tema é o que a gente vai puxar na sequência.

  
  

### **00:20:56**

  

**Gustavo Bertolino:** Так.

**Renan Santos:** Eh,

**Gustavo Bertolino:** Yeah.

**Renan Santos:** que acho que tá mais estruturado, tá? Tem um outro tema que é a questão das tags, tags na lap lá, tags de repetição. Esse eu acho que a gente não chegou a iniciar, né, Mário, tava na spike. Se bem que esse é bom também. A gente parou na spike, né? A gente não fez nada ali, mas já tinha uma spike para iniciar, já tinha um contexto, né?

**Mariana Munari:** Sim.

**Renan Santos:** Boa. Então, tem essas duas opções, tá? Eu vou só revisar aqui se a gente colocou alguma coisa nova na no item aqui. Só só um minuto. A gente tá com uma tentando organizar um pouco entre CJ2 e orchestration aqui as prioridades, mas pegando na ordem aqui, a gente tinha o questão dos B2B sem endereço, sem número, né, que tá em andamento. Fallback inteligente que tá com Renato, eh, a gente deve subir hoje, tá? Não, eh, o subir que eu falo é voltar com o fall. Aí a ideia é já voltar com o FBEC com que o Renato fez ali, mas aquilo, a gente fez rápido, tem que a gente não chegou a fazer um teste todo complexo ali, né, de então vamos tentar subir, ver se funciona bem e adaptando, mas no pior dos casos, se não funcionar como a gente espera ali o a eh não tem problema de voltar com fallan, como eu comentei, era um teste inicial e de prazo mesmo.

  
  

### **00:22:16**

  

**Renan Santos:** A gente quer, a gente queria voltar hoje porque hoje a gente sobe para 10% a o avanço dos leads. Então, eh, o risco aqui é a gente ter mais leades que poderiam, deveriam, né, no caso aqui, ser levados pro FBAC por alguma falta de feature que a gente não vai levar porque ele tá desligado. Então, a gente vai religar ou o inteligente, se tudo der certo, ou se não der certo o antigo mesmo que vai fck para tudo, tá? Mas com confiança aí no no que o Renato puxou, acho que tá vai dar certo, tá? Aí, Rayone é o que o o Vin tá tocando, então a gente segue edição de dados de renda, a gente segue na sequência dados do garantidor. E na verdade aqui na ordem tá a edição de placa, tá? A ordem que a gente tinha revisado, só que a gente conversou aqui no no presencial e essa edição de placa é mais complexa do que a gente esperava, tá? Eh, a gente não tem uma fonte, na verdade, muito clara para poder identificar o o lead de top ali.

  
  

### **00:23:17**

  

**Renan Santos:** Deixa eu dei uma mensagem aqui uma boa. E provavelmente a gente desprioriza um pouco, tá, a parte de edição de placa e a gente reprioriza lá o GRon de repetição, tá? que é o levar para Grezone para análise manual o lead que é de repetição, porque o Grayzone de repetição ele é um ele ele tá ele trava um perfil nosso, ele trava um perfil de repetição. A gente hoje não traz nenhum lead de repetição para esteira nova. Então a a questão da placa ela é um pouquinho impacto um pouco menor, tem menos casos ali em que a gente precisa editar a placa. Então, priorizaria aqui o Crash Grayzone não entrou nada novo que seja muito prioritário, tá? Ainda, mas só para trazer para vocês duas coisas que que a Tati conversou com a operação, que que tá que que tem acontecido agora, né? A gente já tá OK para subir o percentual em relação à conversão,

**Vinicius Rodrigues:** M.

**Renan Santos:** só que tem features que os times da operação entendem que deveriam existir antes da gente aumentar o percentual, dependendo desse percentual.

  
  

### **00:24:25**

  

**Renan Santos:** Eh, a gente tá tocando bastante dessas coisas em CJ Tools, de melhorias ali do backofice e de coisas que eles sentem falta, que seria interessante, mas tem duas que pode ser que caia aqui por orquestration, tá? Que são mais complexas. Uma é mais comum pra gente aqui, que é o refluxo para crédito, tá? A partir de outras decisões existidas. Então, um refluxo para crédito de renda, um refluxo para crédito de formalização, eh, tem uma opção de pendência que vai gerar esse refluxo para crédito que a gente não tem hoje. Esse é um item que é um pouco mais comum, mas a gente não priorizou ainda, tá? E um outro é algo mais novo, que eu não lembro agora, até Vine, acho que atuou mais ali no no parque do MDO, na parte formalization lá, né? E o Marcelinho, eh, na esteira antiga, o que que eles querem, tá? Primeiro eles querem poder selecionar mais de uma pendência. Então hoje eles abrem modal para fazer a pendência, escolhe um item, esse um item gera um texto, uma nota e tem uma ação.

  
  

### **00:25:21**

  

**Renan Santos:** Eh, eles trouxeram um case que eles eventualmente precisam de marcar mais de um, por exemplo, eu preciso de um esclarecimento com um cliente porque, sei lá, um documento tá incorreto ou eh e ir também ir para crédito, por exemplo. O Ronaldo vai complementar aqui. Só desmontar aqui.

**Ronaldo Dias:** É,

**Renan Santos:** Já.

**Ronaldo Dias:** questionei um pouco o pessoal ontem sobre isso da operação, eh, e eles explicaram um pouquinho melhor o usase. Eles vêm com menos problemático, eh, esse cenário do formalização poder enviar para crédito e pro comercial ao mesmo tempo, que era o que eu tinha pensado como premissa inicialmente. O que eles trouxeram que eh é o usum, é, por exemplo, surgir duas pendências pro comercial. Entendi. Eh, e aí não é que o comercial não consiga ver pela notas e conseguir resolver, mas a gente perde a rastreabilidade das pendências porque tá indo notas e não tá numa forma estruturada. Então imagina que hoje formalização envia pro comercial como pendência se tiver eh sei lá o F divergente e se tiver eh uma intenção de gravame.

  
  

### **00:26:36**

  

**Ronaldo Dias:** A formalização só consegue selecionar um desses por vez. Então o que eles vão fazer? Eles vão escolher um e escrever que tem a outra pendência em notas também. Comercial vai falar com o cliente, vai abordar sobre os dois pontos, né? falar, ó, você tem uma intenção de gravam, você precisa tirar essa intenção aí pra gente poder seguir. E você tem uma o registro licenciado no outro. Você quer seguir pelo meio? Quer trocar? Se for trocar, qual o endereço? aquele fluxo todo. Eh, o problema é que nas bases a gente só vai olhar para um motivo. A gente não vai olhar os dois e aí eles perdem esse controle para poder eh pensar em site, lecionamentos, melhorias futuras aí, porque a gente vai ficar com um olhar limitado dos motivos. é mais do que esse refluxo para áreas diferentes, o que talvez pode ajudar a gente a polar uma solução diferente do que se fosse um cenário por si só de eh crédito comercial.

**Gustavo Bertolino:** Então, a princípio é só ter os motivos ali estruturados, não necessariamente que isso precisa engatilhar um refluxo por agora.

  
  

### **00:27:40**

  

**Renan Santos:** Exato. Yeah.

**Gustavo Bertolino:** É isso.

**Ronaldo Dias:** Pelo user case que eles escreveram. Assim, é, é muito mais pro comercial do que para crédito. Esse esse aspecto talvez é mais de um motivo pro pra mesma abertura de tarefa para outra área. É, só que é difícil controlar, né?

**Renan Santos:** É,

**Ronaldo Dias:** Éo

**Renan Santos:** o motivo é todo aberto. Eles não selecionam hoje por por time, por por tesque, né? Teria que ser teria que mudar o motivo.

**Ronaldo Dias:** para ser um inverp comercial. E aí o inverpro comercial teria que ter submotivos para ir nessa linha. Uma mudança grande também. O que o que eu que eu falei ontem para alguém?

**Renan Santos:** Tem alguma one que é a gente aos poucos vai replicando o MDO. a gente vai entendendo porque que o MD tá cheio de coisinha lá,

**Ronaldo Dias:** M.

**Renan Santos:** porque a galera vai pedindo essas coisinhas, tipo, a, hoje a seleção de motivo já é isso, né? É um seletor que abre uma lista, um outro seletor que abre outra lista.

  
  

### **00:28:23**

  

**Renan Santos:** Então, tipo, para eles têm um motivo para eles terem isso lá. E a questão da timeline, por que que lá funciona, né? Lá lá vocês lá você não seleciona mais o motivo na prática. Eles vão na time, vão nesses nesses esses selects ali, né? seleciona o motivo, ele meio que cola o texto embaixo. Aí ele pode voltar em cima, selecionar outro e cola um outro, sabe? E o o que eles usam é hashtag. Essa hashtag que vai na linha do tempo, eles têm algum recurso lá que fica procurando hashtags, que é o que mapeia, tá?

**Marcelo Rodrigues (Marcelinho):** O o recurso é uma query like, cara. Full text.

**Renan Santos:** Exato.

**Marcelo Rodrigues (Marcelinho):** Esse é o recurso select like.

**Renan Santos:** Exato. Home era a mesma coisa.

**Ronaldo Dias:** coisa hashtag que eu criei de hashtag nacreditas não é brincadeira viu

**Marcelo Rodrigues (Marcelinho):** É, então, mas a na na verdade na nossa estrutura, ela já tá preparada para isso. Porque lembra que eu bati bastante nessa tecla? A gente tava indo na linha de um para um.

  
  

### **00:29:18**

  

**Marcelo Rodrigues (Marcelinho):** Eu falei: "Galera, a gente não vai conseguir um para um, né? Tem algumas". Então a gente já botou lista, só que que a gente faz no workador, a gente faz top um. Então são só esses detalhes. A o canal mesmo que era mais complicado, tá? A lista e e o front.

**Renan Santos:** Boa. É, o eu nem eu nem vejo muito com dificuldade de marcar dois, né? O problema é a nossa reação. Se eu tiver uma reação duplicada ali, né, tipo estrador teria, sei lá, não é o exemplo principal,

**Gustavo Bertolino:** Mhm.

**Renan Santos:** mas pode acontecer de ter um para crédito, um para comercial, eu vou gerar novas steps, uma para crédito, uma outra para comercial. A gente tem que mapear isso, isso que é o mais complexo, né? Mas o de gravar,

**Marcelo Rodrigues (Marcelinho):** Isso, isso é completo.

**Renan Santos:** se for só gravar os motivos e sei lá, só o primeiro motivo que selecionou que vai ter uma reação, perfeito. É mais simples pra gente, né?

  
  

### **00:29:58**

  

**Renan Santos:** Yeah.

**Marcelo Rodrigues (Marcelinho):** Você vi né? É um ponto.

**Renan Santos:** Boa. Mas era isso, era só trazendo para vocês coisas que podem vir aqui, tá, do que a gente não tinha alinhado ainda. Eh, tem mais algumas daí que foram para jeitus, que eu não vou entrar no detalhe. Eh, eu acabei de sair de uma reunião agora.

**Ronaldo Dias:** cedo, pode ser que brote mais uma pra gente, tá? Eh, só para botar todo mundo no radar aqui, a gente vê ainda como organiza, como prioriza o como a gente rola e saindo da esteira antiga, o pessoal de CRM vai precisar migrar as campanhas de mensagem que eles mandam eh de relacionamento, né, que são aquelas que a gente faz depois com o vídeo descartado paraa nova arquitetura. Hoje eles meio que não tm nada implementado paraa nova arquitetura. Opa, já eh o que eles fazem é como a gente dá

**Renan Santos:** Eu

**Ronaldo Dias:** fallback paraa legada, no legado eles capturam o descarte do legado para para engajar tudo continua funcionando. Porém, com a gente matando o legado, não vai ter esse evento mais.

  
  

### **00:31:03**

  

**Ronaldo Dias:** Então a gente teria que levar de alguma forma a informação do descarte para CDP, pro segment, tá? Eh, eu acho que a gente temos que sair aqui, gente. Mas parece algo alimentou

**Renan Santos:** acho que é simples, se for só evento descarte é OK. Eh, muito provavelmente a

**Ronaldo Dias:** um um evento de descarte, pelo menos eu tava, eu acredito deve ter sido essa solução, eh, pra parte do fall eh evento

**Gustavo Bertolino:** É, a gente é o Renato tá implementando para que diversos sistemas possam reagir a esse evento e fazer

**Ronaldo Dias:** de evento de

**Gustavo Bertolino:** o que eles precisam, né?

**Ronaldo Dias:** Só que é um evento Cafca, né? teria que adaptar para ter além do cá fica um evento.

**Marcelo Rodrigues (Marcelinho):** Isso vai ficar.

**Ronaldo Dias:** Eh, um evento. Pera aí, gente. A gente vai fazer capão de outra sala aqui.

**Marcelo Rodrigues (Marcelinho):** Será que não seria melhor a gente só focar no CAFCA e a gente criar um algo em Loan Products para mandar pro CDP?

**Ronaldo Dias:** Eh, hoje a estrutura tá na lap.

  
  

### **00:32:04**

  

**Renan Santos:** Acabou de não perder essa hostia também. Tentou música.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** Vamos ter,

**Marcelo Rodrigues (Marcelinho):** tem.

**Renan Santos:** vamos ter que fechar gente,

**Ronaldo Dias:** depois

**Marcelo Rodrigues (Marcelinho):** É,

**Gustavo Bertolino:** Vai, vai lá no café,

**Marcelo Rodrigues (Marcelinho):** é.

**Gustavo Bertolino:** pô.

**Marcelo Rodrigues (Marcelinho):** Então vamos.

**Gustavo Bertolino:** Lá no café tem um monte,

**Marcelo Rodrigues (Marcelinho):** É verdade.

**Gustavo Bertolino:** tem um monte de mesa. Toma um cafezinho já.

**Marcelo Rodrigues (Marcelinho):** Pelo menos o café não enfiou,

**Renan Santos:** essa aqui acho que ninguém reserva aqui.

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** Ninguém go. Mas enfim,

**Ronaldo Dias:** E Yeah.

**Renan Santos:** acho que pra gente revisar depois também esse é um pouquinho mais simples, eu acho, de escopo. É algo que Mas assim, é simples. Igual o Marcel, o Marcelin já deu uma ideia tipo diferente, né? Sempre se a gente for manter o que tem hoje,

**Gustavo Bertolino:** F.

**Renan Santos:** que talvez não seja ideal, que é a LAP mandando direto com um evento duplicado, né? Hoje a LAP manda o Cafca e manda um outro específico no mesmo momento para user track para poder trackar com segment.

  
  

### **00:32:52**

  

**Renan Santos:** Talvez não seja ideal. A gente fez no início porque facilitava, mas talvez não seja ideal. algum evento. Ouvir, algum com aplicaçãoadora e emite emite, tá? Aí acho que seria o long products, pelo queinho trouxe, né?

**Marcelo Rodrigues (Marcelinho):** Eh,

**Renan Santos:** Acho que aqui é pra gente pensar

**Gustavo Bertolino:** É que user track ele o user user track

**Marcelo Rodrigues (Marcelinho):** a

**Ronaldo Dias:** Tá, ó, pode falar.

**Gustavo Bertolino:** é a partir de um determinado evento ali da esteira, a gente aciona o o user track via low application.

**Ronaldo Dias:** Isso Ja.

**Renan Santos:** o mesmo evento, é o evento de step created, cara. É o mesmo step created.

**Gustavo Bertolino:** Isso,

**Renan Santos:** A gente manda lá para

**Gustavo Bertolino:** isso.

**Marcelo Rodrigues (Marcelinho):** É,

**Renan Santos:** É,

**Marcelo Rodrigues (Marcelinho):** mas eu acho que o mais adequado realmente pensando aqui é seria a própria longation mesmo, né? Porque ela é a fonte do evento e é uma coisa cross, né? Não, não envolve uma regra de negócio, é simplesmente avisar lá no CDPs,

**Gustavo Bertolino:** Зато

  
  

### **00:33:40**

  

**Marcelo Rodrigues (Marcelinho):** né? Acho que realmente,

**Renan Santos:** cara.

**Marcelo Rodrigues (Marcelinho):** é,

**Renan Santos:** Envolve às vezes regra de negócio. Sim, cara, porque tem eventos que eu preciso incrementar com alguma informação, mas assim, a informação é da LPC, não é não é necessariamente da Licate, né? que pode ser alguma informação de PSE ou alguma informação do ID, mas eventualmente tem eventos que a gente envia para segment que precisa ser incrementados. Isso acontecia muito lá no no na antiga, né, com o communication, nosso serviço de communication que integrava lá com buscava dados para poder mandar pro

**Ronaldo Dias:** Maou ele. Yeah.

**Renan Santos:** custom alguma coisa mais alguma coisa complementar. Hoje a gente só tem, pelo que eu sei, o valor máximo disponível que é da própria LAP. Daí é menos mal, mas é um é um valor, por exemplo, que hoje não existe no evento cáfica e a gente coloca ali, sabe?

**Gustavo Bertolino:** Hum.

**Renan Santos:** Então pode ser que a LAP tenha que buscar dados de puro em algum momento para incrementar, enriquecer dados. Esse é o único receio,

  
  

### **00:34:30**

  

**Ronaldo Dias:** que eu tenho de manter na lápis.

**Marcelo Rodrigues (Marcelinho):** É,

**Ronaldo Dias:** Yeah.

**Renan Santos:** tá?

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** mas é que tá,

**Gustavo Bertolino:** então Так.

**Marcelo Rodrigues (Marcelinho):** pessoal. Aí acho que conflita um pouquinho a estratégia, né? A gente não, assim, acho que vale a gente voltar com time para entender, porque tá vindo data bricks aí. Eh, cara, será que a gente tá misturando as coisas, galera? Tá, não tá muito claro para mim isso daí, sabe? Porque na ideia do data bricks é o quê, cara? Você só emite evento e pronto. Quem vai fazer a agregação é o datab. A gente fica resolvendo as tretas sempre no online, cara. Tá errado. Isso é analítico,

**Ronaldo Dias:** Ah, sì. Yeah.

**Marcelo Rodrigues (Marcelinho):** cara. Por que que a gente tem que resolver online,

**Renan Santos:** Se isso é o que eu eu só trouxe o ponto porque tem que pensar na

**Marcelo Rodrigues (Marcelinho):** sabe?

  
  

### **00:35:03**

  

**Renan Santos:** realidade de hoje antes da realidade futura, né? Não sei o quanto isso já tá sendo usado, mas eu concordo que eles mesmos poderiam buscar esses dados, né? Dados de pessoa, eles em teoria o customer faz algo parecido, né? com os dados do Hermes,

**Gustavo Bertolino:** M.

**Renan Santos:** por exemplo, ele agrega com o dado do contato, ele consegue ter uma visão mais ampla do A gente pode levar, é, a gente pode levar isso como premissa, mas assim, a gente já tem um campo agregado ali que a o evento não tem e o que é enviado para para segment, que é o valor máximo. Eh, então eu acho que hoje eles não têm essa opção, cara, de buscar. Ou a por falta de conhecimento nosso, a gente só aceitou fazer e não não cobrou. Talvez eles tenham e talvez seja mais fácil porque você v no evento é mais fácil. Exato. Perfeito. Mas a gente teve uma discussão dessa,

**Ronaldo Dias:** M.

**Marcelo Rodrigues (Marcelinho):** É, mas é que eu acho que fica,

**Renan Santos:** cara.

  
  

### **00:35:43**

  

**Renan Santos:** Falar que tem.

**Marcelo Rodrigues (Marcelinho):** eu acho que desculpa,

**Renan Santos:** Pode falar,

**Marcelo Rodrigues (Marcelinho):** não, é que acho que precisa assim ficar bem claro para todo mundo que, ó, isso é uma solução parativa, porque às vezes na cabeça de alguns fic, ah, não, a solução ideal, tal, e não é. Então,

**Ronaldo Dias:** Boa,

**Marcelo Rodrigues (Marcelinho):** pelo menos pra gente falar assim,

**Ronaldo Dias:** boa, boa.

**Marcelo Rodrigues (Marcelinho):** não, ó, vamos, isso aqui, isso aqui é parativo. Beleza, galera. Vocês estão fazendo essa bagunça. A gente vai ter o tradeof que você vai ter que mexer depois nisso.

**Renan Santos:** pro caso do discard, tá pessoal?

**Ronaldo Dias:** eh,

**Renan Santos:** Acho que a gente pode, eu até combinei de bater a interface do evento na semana que vem pra

**Ronaldo Dias:** com o pessoal não

**Renan Santos:** gente

**Ronaldo Dias:** travar eles e aí a gente entendeu o melhor momento para priorizar aqui. Mas não deve fugir muito do qual a Láp foi descartada.

**Renan Santos:** quando foi descartada. Eh,

**Marcelo Rodrigues (Marcelinho):** Motivo,

**Renan Santos:** e imagino eu um reason ID,

  
  

### **00:36:27**

  

**Marcelo Rodrigues (Marcelinho):** né?

**Renan Santos:** isso, dados da própria LA, eh, que é o dado da própria LAP. Eh, eu não vejo fugindo muito disso, tá? Se fugir aí, acho que aí a discussão pode já já

**Ronaldo Dias:** forçar a gente aí numa linha mais ampla aí, que nem a gente tá falando aqui de será que é o modelo certo, eu já enriqueceu o evento com mais coisas.

**Renan Santos:** se deveria ser de outra forma, mas pode ser que não seja uma batalha necessária para agora.

**Marcelo Rodrigues (Marcelinho):** Boa.

**Renan Santos:** Belê.

**Marcelo Rodrigues (Marcelinho):** K.

**Ronaldo Dias:** Eh, gente, só para eu confirmar outro ponto aqui, o estamos com um nível de confiança legal paraa edição de renda comercial ligar amanhã.

**Renan Santos:** Só

**Ronaldo Dias:** Eu ver como que eu reporto, porque provavelmente hoje o bote do o agente do do Mazuk vai me pingar, pingar o Renan e a Tati, pedindo fup das coisas.

**Renan Santos:** Aí,

**Gustavo Bertolino:** Uhum.

**Renan Santos:** só para ver como eu reporto esse é que talvez para amanhã,

**Gustavo Bertolino:** É,

**Ronaldo Dias:** Gustavo

**Renan Santos:** provavelmente para amanhã a gente já conseguiria.

  
  

### **00:37:27**

  

**Renan Santos:** ou seria mais cauteloso, deixaria para segundo com a certeza também,

**Gustavo Bertolino:** é isso, porque assim,

**Renan Santos:** porque

**Gustavo Bertolino:** a gente teve teve algumas mudanças, eu vou precisar rodar uma bateria de teste aqui de novo para validar esses os cenários, tá? Então,

**Renan Santos:** tá

**Gustavo Bertolino:** acho que é bom a gente ser cauteloso na expectativa lá com eles de alinhar eh para segunda ao invés de sexta, só para não quebrar essa expectativa caso ocorra algum outro corner case aqui que a gente precise de algum ajuste.

**Renan Santos:** se descobr alguma outra coisa.

**Gustavo Bertolino:** É porque aconteceu isso durante a semana,

**Ronaldo Dias:** Tá

**Gustavo Bertolino:** tá?

**Renan Santos:** Tá? Eh, qualquer coisa eu tenho até a

**Ronaldo Dias:** 5:30 geralmente para responder. Então, se tiver uma confirmação de que, pô, Ronaldo, testamos aqui, tá tudo certo e eu posso levar uma notícia melhor de que, pô, provavelmente ligamos amanhã e ligamos amanhã, aí você me dá um toque, eh, que eu já passo a notícia mais atualizada,

**Renan Santos:** senão eu passo essa expectativa É.

**Ronaldo Dias:** mais certeira de segunda.

**Gustavo Bertolino:** Beleza.

  
  

### **00:38:24**

  

**Ronaldo Dias:** Boa, boa. E turma, só para garantir, ainda não aumentamos o tráfego, né? Eh, chegou pra gente o número que tem que ser o tráfego novo, não, né? Não tem que ver com a Tati ali. A expectativa é

**Renan Santos:** hoje, mas não sei que horário exatamente que ela ia pegar a informação, tá? E aí,

**Ronaldo Dias:** tráfego.

**Renan Santos:** com Olho.

**Ronaldo Dias:** Vale a gente só ter um, acho que vale a Mari que tá de sniper, né? É. Eh, vale só a gente dar uma olhada mais ali no nas políticas, ver se nada tá travando, porque entrando mais volume, pode ser que a gente encontre algum ponto a mais de gargalo que a gente não tinha visto antes. Eu acho pouco provável. Eh, mas Sempre é bom ficar de

**Renan Santos:** Tá bom.

**Vinicius Rodrigues:** A gente, a expectativa é dobrar o que temos hoje. Hoje, hoje, se não engano, é 5%, né?

**Ronaldo Dias:** É para 10. Vai para 10.

**Renan Santos:** E na semana que vem triplicar os 10, vai para 30. Daí

  
  

### **00:39:23**

  

**Gustavo Bertolino:** p\*\*\*\*.

**Ronaldo Dias:** Isso aí, né? Tá, estamos todo mundo. Gostei da cara de

**Renan Santos:** de todo mundo aí que vai dar vai dar boa. Isso que é importante. A gente tá aqui, ó. Sobe para 100 hoje mesmo que tá de boa. Mata no peito. Não, mas acho que é bom bom acompanhar porque a gente nunca teve volume alto, né? É,

**Vinicius Rodrigues:** У

**Renan Santos:** então o a volume alto relativamente,

**Gustavo Bertolino:** M.

**Renan Santos:** né? A gente já teve em alto passado lá que era mais comum, mas da esteira nova, das coisas que a gente tem aqui, a gente não teve um volume alto passando. Eh, pode ser que venham a aquelas coisas que a gente pega como sazonalidade, talvez reduza, tendo um volume maior, né? Então, pode ser que tenha mais problema de edição de dados, que a gente talvez não pegou tanto, enfim,

**Vinicius Rodrigues:** M.

**Renan Santos:** eh, mais leads de algum perfil específico que a gente tá descartando, deveria descartar. Então, tem cenários novos que vão aparecer ali, mas acho que de acompanhamento é isso.

  
  

### **00:40:12**

  

**Renan Santos:** Isso é mais de se não tem nenhum lix travado numa step que não deveria. Isso acho que é mais alguma coisa assim. Eu acho que não vai ter volume ainda para para ter algum pai,

**Gustavo Bertolino:** Ah.

**Renan Santos:** sei lá, um sistema novo,

**Vinicius Rodrigues:** Hum.

**Renan Santos:** um proposal da vida degradando por recurso, alguma coisa. Acho menos provável. Deveria, é, não deveria. Não é um volume tão absurdo ainda, mas vamos ficar de olho.

**Ronaldo Dias:** Boa.

**Vinicius Rodrigues:** Nós estamos falando,

**Ronaldo Dias:** Yeah.

**Vinicius Rodrigues:** a gente falou 10%, mas vocês têm um uma noção de quanto que isso, de quantos leads são diários ali.

**Gustavo Bertolino:** É quanto que isso representa em volume?

**Renan Santos:** Eu não lembro como que tava. Não é tanta coisa,

**Vinicius Rodrigues:** Isso.

**Renan Santos:** tá gente? Eh, hoje entra Ben vai.

**Ronaldo Dias:** 200 L dia vai entrar 400.

**Vinicius Rodrigues:** Hum.

**Ronaldo Dias:** Eh, mais ou menos isso.

**Vinicius Rodrigues:** Ah, não dá para lhe dar.

**Ronaldo Dias:** Não é nada exorbitante ainda.

**Vinicius Rodrigues:** Угуm.

**Ronaldo Dias:** Vamos lá.

  
  

### **00:40:58**

  

**Ronaldo Dias:** Fechou. Ah.

**Renan Santos:** Então, qualquer dúvida a gente vai no assim que hoje não tem agenda à tarde, tá? Mas de novo, se precisarem marcar alguma coisa extra à vontade ali, eu volto para Curitiba ali no meio da tarde, mas eu fico online.

**Gustavo Bertolino:** Угуm.

**Renan Santos:** Eu vou est off ali 3 e 4:30 até 5 ali mais ou menos, tá? que o área do voo mesmo. Antes disso eu tô tô disponível ainda, apesar de estar em trânsito. E acho que é isso de o curso lá já tinha dado. Espero que todo mundo tenha realizado, que era até até quarto ali o prazo, né? O o bote não me avisou mais nada, então imagino que tá de boa. E bom, fechamos. É isso.

**Leonardo Willers Alves Pinto:** Ô Renan, e só um ponto aqui da minha parte, é, tem algum documento que dá para eu ler só para eu ter um mínimo de contexto, alguma coisa assim, ou alguém para grudar para ou não, não tem nada aí.

**Gustavo Bertolino:** Mas referente ao referente ao que,

  
  

### **00:41:53**

  

**Renan Santos:** cara do ao

**Gustavo Bertolino:** Léo? A garantidour ou a demanda de edição? Amen.

**Leonardo Willers Alves Pinto:** Então,

**Renan Santos:** garantido Eu

**Leonardo Willers Alves Pinto:** não sei qual que é Qual que seria melhor eu puxar pr pelo menos tentar ou estudando ou tentar fazendo spike,

**Ronaldo Dias:** الله

**Leonardo Willers Alves Pinto:** alguma coisa assim?

**Renan Santos:** acho que, cara, tem o garantidor, que é um exemplo que eu focaria nele por enquanto, tá? Porque ele é o mais certo da gente puxar na sequência. Depois dele, é o que eu falei, a gente ainda tá em aberto com as prioridades, né? Depois do garantidor tem que a gente pegue placa, pode ser que a gente pegue ainda repetição, a gente confirmar com a Tati ali o se algum e e alguns desses itens novos, tá? se algum desses itens novos deveria entrar antes, que é os que eu comentei lá mais cedo de múltiplas pendências e refluxos para crédito, ou esse que o Ronaldo falou aqui do descarte, tá? Eh, pode ser que eles entrem primeiro, só que elas não estão estruturados ainda.

  
  

### **00:42:40**

  

**Renan Santos:** Então, acho que o caminho agora é garantidor. Garantidor tem documentação do garantidor é o próprio épico, tá? Você tem o próprio épico ali como documentação e acho que algum Oi,

**Gustavo Bertolino:** Mas, mas tem o tem um artefato lá,

**Renan Santos:** desculpa,

**Gustavo Bertolino:** ô, ô Renan, tem um artefato que tá no no próprio épico que detalha

**Renan Santos:** isso é

**Gustavo Bertolino:** eh que detalha bem assim a a solução que foi proposta. Eu foi até atualizando esse artefato para ele espelhar o que a gente tem lá de tarefas, tá?

**Renan Santos:** boa. Perfeito. Então ali é o é o épico mesmo. A partir do épico você consegue ver ali o que já o que tem o que que é o escopo, né? Eh, e o que que foi feito? Se eu não me engano, tem layout também no Figma. Você pode verificar. Eu acho que foi feito, né? Foi, lembrei. O que não sei se tá um link ali no aí, se não tiver pede pra Érica. A Érica tem o link lá, mas deve tá ali.

  
  

### **00:43:27**

  

**Renan Santos:** Fechou?

**Leonardo Willers Alves Pinto:** Beleza.

**Renan Santos:** Valeu, pessoal. Tem mais.

**Gustavo Bertolino:** Valeu.

**Marcelo Rodrigues (Marcelinho):** do do dos testes hoje,

**Gustavo Bertolino:** Bom trabalho, pessoal.

**Marcelo Rodrigues (Marcelinho):** será que o Léo conseguiria ajudar algo?

**Renan Santos:** O qu, Marcel?

**Marcelo Rodrigues (Marcelinho):** E tem uns testes que faltam aí, né, que o Gas falou, será que o Léo consegue ajudar em algo antes do antes de pegar

**Gustavo Bertolino:** É,

**Renan Santos:** Boa.

**Gustavo Bertolino:** eu eu vou rodar eu vou eu vou rodar aqui tipo os testes dame ali do

**Marcelo Rodrigues (Marcelinho):** garantidor?

**Gustavo Bertolino:** orquestrador, mas também os testes end criando lápis e aí fazendo integrado mesmo, tanto editando os os dados ali em backoffice como também vendo os bloqueios lá no backoffice e no widget. Então, basicamente, essa esse é o meu plano de testes. Eu posso compartilhar com Léo o meu plano de testes que eu fiz aqui para ele também validar a parte dele, já mandar ele para a parte dele paraa frente e a gente meio que fazer um feito e conferido ali do dos testes, tá?

**Ronaldo Dias:** Pô, Yeah.

  
  

### **00:44:19**

  

**Renan Santos:** um per aí mesmo para testarem juntos que acho que dá uma dá uma ajuda assim

**Gustavo Bertolino:** Beleza.

**Renan Santos:** aí para quando finalizarem na sequência garantidor seria o tema vocês vem com o quanto vale a pena se dividir depois Cortei,

**Vinicius Rodrigues:** Como como é como o Léo tá chegando agora,

**Renan Santos:** curtei.

**Vinicius Rodrigues:** seria interessante ver o G explicar para ele qual que era o esperado e ele ver se realmente tá reagindo adequadamente, né? Porque a gente faz muito teste viezado, cara. A gente como a gente sabe exatamente o que precisa, a gente vai clicando os botões certinho, na ordem certa e no comercial.

**Marcelo Rodrigues (Marcelinho):** É, inclusive depois quando passar essa entrega aí,

**Ronaldo Dias:** No.

**Marcelo Rodrigues (Marcelinho):** acho que vale a gente estruturar como é que a gente consegue automatiza isso com Cloud para ele mesmo testar,

**Gustavo Bertolino:** Ah, mas eu eu mas eu tô usando tudo cloud,

**Marcelo Rodrigues (Marcelinho):** sabe?

**Gustavo Bertolino:** tá? Essa bateria de teste que eu falei com a com a com lápis autoe equity e também batendo no backoffice, eu tô fazendo tudo via cloud.

  
  

### **00:45:09**

  

**Gustavo Bertolino:** Aí depois ele me me dá um relatório e eu vou fazendo meio que feito e conferidos do que o Cláudio fez, do tipo, ó, aí eu vou olhar lá no backoffice, olho também os steps lá no lap editor, no lap editor, sabe?

**Marcelo Rodrigues (Marcelinho):** Ah, boa.

**Gustavo Bertolino:** Então tô tô automatizando bastante porque,

**Marcelo Rodrigues (Marcelinho):** Muito bom.

**Gustavo Bertolino:** cara, é muito cenário, não tem como fazer isso na mão,

**Marcelo Rodrigues (Marcelinho):** É muita coisa, né?

**Gustavo Bertolino:** velho.

**Marcelo Rodrigues (Marcelinho):** Não, exato. É assim, a gente tendo cobertura depois também, aí é mais tranquilo, né? Depois quando tiver alterações, né? Daí são muito grandes mesmo. A gente tá fazendo agora.

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** Não fechou. Ótimo.

**Gustavo Bertolino:** é, acho que o principal do canais ali, Backoffice e Widget, é testar a edição de dados, os bloqueios de tela da oferta e de edição quando tiver reanálise e lá noit também eh validar o bloqueio lá da tela de oferta, né? E aí no orquestrador eu tô testando vários cenários, cara, tipo, ó, eh, recebeu sinal de situação, tem que abrir reanálise.

  
  

### **00:46:08**

  

**Gustavo Bertolino:** Se tiver alguma coisa em andamento, tem que cancelar e voltar para voltar pro começo. Então, é basicamente essa.

**Marcelo Rodrigues (Marcelinho):** Esse do orquestrador,

**Gustavo Bertolino:** Pode falar.

**Marcelo Rodrigues (Marcelinho):** desculpa, esse do orquestrador não é melhor a gente fazer pelo pressure test e você roda

**Gustavo Bertolino:** Eu faço, eu rodo o dame primeiro. Inclusive no meu plano de testes,

**Marcelo Rodrigues (Marcelinho):** coisa.

**Gustavo Bertolino:** o primeiro que a primeira fase que eu faço é rodar via dame todos os cenários ali e e ramificações do dos steps para aquela cadeia que eu tô implementando, entendeu?

**Marcelo Rodrigues (Marcelinho):** Não, mas eu falo o o pressure test mesmo.

**Ronaldo Dias:** Mas eu falo

**Marcelo Rodrigues (Marcelinho):** Vou dar o report e avaliar se o cenário ali deu certo ou não, sabe?

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** E se os cenários do pressure test lá que estão lá no report já já executam, porque a ideia é a gente automatizar isso.

**Gustavo Bertolino:** Tá, eu vou dar uma olhada também nessa parte para ver se se o Cloud consegue usar e já fazer por esse caminho também.

**Marcelo Rodrigues (Marcelinho):** É porque assim o relatório tá lá, mas é um ponto que a gente tava comentando na outra outra vez, cara, a gente acho que não tá usando, mas a às vezes se a gente abre lá e vê o teste já tá feito lá, sabe?

  
  

### **00:47:13**

  

**Gustavo Bertolino:** Mhm.

**Marcelo Rodrigues (Marcelinho):** Então, do ponto de vista de ah, estressar o processo, cara, para teste acho que é uma boa, que ele te dá o relatório também de quais steps rolaram, ele te lista certinho,

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** eu pelo que eu tô vendo aqui do dos testes com cloud, eu tô usando o DAM e aí ele tá usando esse esses recursos scripts ali do pressure test, mas eu preciso ver se ele tá realmente gerando um relatório, porque aí daria já para eh tomar como base o que ele gerou de relatório como a a fonte de validação ali do do dos cenários do orquestrador, né?

**Marcelo Rodrigues (Marcelinho):** Então, mas para rodar acho que é local. Você roda local lá e manda gerar um relatório.

**Gustavo Bertolino:** Isso, isso. Exato, exato. É isso,

**Marcelo Rodrigues (Marcelinho):** Aí ele gera esse relatório e você vê lá.

**Gustavo Bertolino:** é isso que eu preciso confirmar,

**Ronaldo Dias:** Oi,

**Gustavo Bertolino:** sabe?

**Renan Santos:** Já estamos, já estamos terminando já.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renan Santos:** Só estão discutindo aqui, mas já tão tornando.

  
  

### **00:47:57**

  

**Renan Santos:** Mas bom, tá,

**Gustavo Bertolino:** M.

**Renan Santos:** chegou o número.

**Ronaldo Dias:** Quanto, para quanto vamos de tráfag? Ah, Zé não passou,

**Marcelo Rodrigues (Marcelinho):** Mas é isso.

**Ronaldo Dias:** né? Vamos pegar agora.

**Marcelo Rodrigues (Marcelinho):** Acho que

**Ronaldo Dias:** É isso, galera.

**Renan Santos:** Fechamos aqui então a dele. Seguimos a C. O F.

**Gustavo Bertolino:** Beleza,

**Ronaldo Dias:** Sim da B.

**Gustavo Bertolino:** valeu.

**Ronaldo Dias:** O Ren que o Renato falou no início.

**Vinicius Rodrigues:** Valeu, gente.

**Marcelo Rodrigues (Marcelinho):** eu aí Ja.

**Vinicius Rodrigues:** Tem mais

**Ronaldo Dias:** Tem fallback inteligente ou não? É como tentar normales porque ele finalizou ontem final do dia aqui não fez testeado. Faz o teste. Liga o fallback normal já testa ou você acha que dá para testar de manhã e a gente liga à tarde? Testa em produção mesmo. É o fil vai. É porque o o a preocupação nossa não ter o COVID, não ter leads indo pro excelentivo. É, é preocupação. Na verdade, acho que o pior cenário, tô presumindo aqui, né? O pior cenário que a gente poderia ter com fallback inteligente é ele não dar fallback nenhum. Quais são as preocupações? Se eu aumento para 10% sem fall, a gente vai impactar a originação de 7 milhões.

  
  

### **A transcrição foi encerrada após 00:49:01**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr