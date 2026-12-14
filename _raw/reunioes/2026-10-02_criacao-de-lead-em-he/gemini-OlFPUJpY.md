# **ð Observações**  

 out. 2, 2026

## **Criação de lead em HE**

convidado [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Gustavo Akira Uekita](mailto:gustavo.uekita@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br)

Anexos [Criação de lead em HE](https://calendar.google.com/calendar/event?eid=MXE4a3V2OTY5Zm9nZXMxNW1sNXIwdTlmdXIgcm9uYWxkby5kaWFzQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?usp=drive_web&tab=t.yxxinp726sc9) [Gravação](https://drive.google.com/file/d/1XGjz7ekXbQ5hhZyzsjet3qetQzK3Yv8u/view?usp=drive_web) 

  
  

### **Resumo**

Reunião de alinhamento abordando fluxos e arquitetura com complexidade técnica.  
  
**Fluxo de Criação de Lead**  
Apresentação do fluxo detalhou etapas de verificação, integração com sistemas legados e execução da pré-qualificação.  
  
**Viabilidade de Entrega Técnica**  
Discussão avaliou complexidade excessiva da esteira antiga e desafios para entrega em produção no prazo.  
  
**Simulação e Regras de Crédito**  
Análise abordou motor de crédito, condicionamento de dívidas, tabelas de amortização e opções de seguros.

  
  

### **Próximas etapas**

  - \[O grupo\] Investigar Application Person: Verificar se a criação de application person asset foi devidamente implementada no sistema conforme discutido na documentação.
  - \[O grupo\] Definir escopo Open NSS: Confirmar se o serviço de Open NSS ou Belvo deve permanecer no escopo do projeto da esteira nova.
  - \[O grupo\] Alinhar prazo entrega: Preparar argumentos e justificativas sobre a viabilidade de entregas em produção para alinhar expectativas com stakeholders.
  - \[O grupo\] Agendar conversa escopo: Agendar reunião com Ol para realizar o alinhamento e a definição formal do escopo de entrega da esteira.
  - \[Renato Filippelli\] Verificar amortização: Analisar o sistema para confirmar se o serviço de precificação aceita parâmetros de estratégia de amortização como Price ou SAC.
  - \[Ronaldo Dias\] Documentar simulações: Localizar e revisar documentações técnicas do serviço de simulações para obter insumos destinados à nova arquitetura.
  - \[O grupo\] Mapear regras: Investigar como o processo de análise de crédito e o cálculo de dívidas condicionadas funcionam para definir a estrutura da nova política.
  - \[O grupo\] Validar parâmetros: Realizar uma verificação dupla nos parâmetros de entrada da precificação para garantir o suporte adequado às modalidades de amortização.

  
  

### **Detalhes**

  - **Apresentação do Fluxo de Criação de Lead de Home**: Ronaldo Dias apresentou o fluxo de criação de lead de home, explicando que a maior parte do tráfego provém do formulário de lead em aplicativo ou web, além de tráfego de parceiros via aquisição ([00:00:07](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.hem3073kjk6r)). O fluxo do formulário baseia-se em três etapas: criação inicial com verificação de duplicidade de CPF ativo via endpoint no core de home, atualização de dados e efetivação da conclusão ([00:02:29](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.g7m39n7i9ard)).
  - **Atuação do Home Consulting Sales e Sistemas Envolvidos**: Ronaldo Dias detalhou que, na efetivação do formulário, o sistema de aquisição emite um evento capturado pelo Home Consulting Sales (HCS), o qual aciona o Home Lead Service, um sistema remanescente de migração arquitetural ([00:03:24](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.uy1f7q604kg3)). Ronaldo Dias mencionou que o Home Lead Service aciona o core de home para efetivar a criação do lead e da application ([00:04:36](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.s8orar0pjup)).
  - **Execução da Pré-Qualificação e Integração com Crivo**: Ronaldo Dias explicou que o core de home faz chamadas ao HCS para executar a pré-qualificação (PQ), que por sua vez aciona o Real Estate Service para analisar a garantia imobiliária por meio de zoneamento censitário do IBGE, substituindo a análise exclusiva por CEP. Renan Santos questionou o papel do HCS, comparando-o a um orquestrador, ao que Ronaldo Dias esclareceu que a orquestração central ocorre no Camunda, enquanto a lógica comercial e de experiência do cliente reside no HCS ([00:07:00](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.51vcviayfaon)). A chamada ao crivo ocorre de forma síncrona com tempo limite de timeout, estimado por Renan Santos em 6.000 milissegundos com base nos percentis apresentados ([00:09:29](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.swfg4u12icad)).
  - **Criticidade Operacional do Indicador OP**: Aurélio Saraiva relatou um incidente recente em que a falta de processamento do indicador OP por dois dias paralisou a operação de home, exigindo que a equipe de dados atuasse de madrugada para reprocessar as informações. Ronaldo Dias destacou que a criticidade do OP é elevada, pois a operação manual depende dele para priorizar os leads com maior chance de fechamento e garantir a eficiência da unidade de negócio ([00:12:23](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.x6btstwae8w4)).
  - **Execução do Profiling e Instanciação no Camunda**: Ronaldo Dias explicou que, após a aprovação na pré-qualificação, o core de home inicia o profiling (processo legado para dados de crédito já coletados no topo do funil) e cria uma instância no Camunda definindo variáveis iniciais de navegação ([00:14:13](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.n9f8yigqnabb)). Renato Filippelli questionou se a abordagem considerava a nova arquitetura, e Ronaldo Dias esclareceu que a explicação abordava o funcionamento atual para avaliar cenários de bifurcação e manipulação do fluxo ([00:15:22](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.axn5bs2zt1y9)).
  - **Alinhamento de Escopo e Viabilidade de Entrega para Home**: Aurélio Saraiva argumentou que reutilizar a esteira antiga antes do minutador geraria complexidade excessiva e atrasos, defendendo que a equipe não conseguiria entregar um caso de uso em produção até o final do ano devido à complexidade do core e do Camunda ([00:18:08](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.mpuy5gkffl0e)) ([00:19:48](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.2fejkrkc9yp4)). Renan Santos concordou que a expectativa de entrega em produção este ano exigiria um escopo reduzido ou um perfil muito simples, enquanto Renato Filippelli defendeu focar em ponta a ponta na nova jornada, citando a experiência anterior em auto ([00:20:34](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.py2xty4u4hos)).
  - **Segmentação de Perfil e Grupos de Atendimento no Camunda**: Ronaldo Dias explicou que o Camunda realiza a segmentação de perfil e atribuição de grupos de candidatos (candidate groups) para direcionar o atendimento para filas especializadas, como clientes de topo, VIP ou parcerias ([00:22:53](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.2x6h4ftivc81)). O processamento automático exige autorização do Bacen e perfil completo, executando tarefas sistêmicas no core de home para validar e avançar o fluxo ([00:23:52](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.lxhq8n3xl8o9)).
  - **Avaliação da Necessidade de Processamento Automático**: Renan Santos questionou se a etapa de processamento automático da esteira antiga seria necessária em uma nova esteira, visto que em auto essa intervenção foi eliminada ([00:27:18](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.kthv8inct6x9)). Vinicius Rodrigues confirmou que na esteira antiga de alta a necessidade de processamento manual foi praticamente eliminada com tratativas para garantir dados completos diretamente para a análise de crédito ([00:28:10](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.jafl69hptd01)).
  - **Atualização Cadastral e Renda Presumida**: Ronaldo Dias descreveu que o fluxo possui uma etapa de validação que força a atualização das tabelas principais da ficha do core de home antes da execução do motor de crédito ([00:29:03](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.e8pv0qubo3mf)). Adicionalmente, Ronaldo Dias mencionou a renda presumida via renditas e Open Finance (Belvo), pontuando a necessidade de confirmar com o Ronaldo e Rodolfo se o Open Finance seria descontinuado por falta de adesão ([00:30:23](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.c8wdepqdeg77)).
  - **Execução do Motor de Crédito e Tratamento de Pendências Bacen**: Ronaldo Dias explicou que o motor de crédito pode resultar em aprovação, negação, zona cinzenta (grayzone) ou pendência do Bacen ([00:31:32](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.ayenjl8qvbrs)). A pendência do Bacen ocorre se houver falta de autorização fonada de participantes ou se a renda do solicitante principal for insuficiente, acionando a coleta de dados e renda de um familiar de primeiro grau ([00:32:42](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.iyow1977jvh5)).
  - **Experiência do Cliente na Visualização de Ofertas**: Ronaldo Dias detalhou as telas da experiência do cliente, onde um carregamento (loading) exibe um controle deslizante enquanto os processos de pré-qualificação, OP, processamento automático e motor de crédito são executados. Após a aprovação, o cliente recebe uma comunicação reengajando-o com o valor máximo aprovado (por exemplo, 200.000 reais) e opções para avaliar o imóvel ou contatar a equipe ([00:34:54](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.mlr4m9wrkoqm)).
  - **Detalhes da Simulação de Crédito de Home**: Ronaldo Dias explicou que o processo de simulação de home envolve múltiplos sistemas, incluindo simulações com limites incorretos para calcular o valor real do LTV antes de realizar a simulação real ([00:38:10](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.21w8fft1j019)). Renato Filippelli questionou se o envolvimento do time de motores exigiria tickets ou alinhamento prévio, ao que Renan Santos e Ronaldo Dias destacaram a importância de acompanhar de perto para evitar problemas na aplicação das regras de risco ([00:40:35](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.u0atfakaskx0)).
  - **Regras de Risco e Condicionamento Automático de Dívidas**: Ronaldo Dias apontou que o condicionamento de dívidas permite ao cliente incorporar dívidas mais caras de outros produtos no home equity para melhorar o comprometimento de renda e aumentar a aprovação ([00:44:11](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.l7wty1kibewq)). Renan Santos e Ronaldo Dias discutiram que, embora o motor tente condicionar dívidas automaticamente, casos complexos vão para a mesa de análise manual, exigindo alinhamento com as áreas de risco ([00:41:40](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.yjx98kwy9yvp)).
  - **Tipos de Amortização, Taxas e Opções de Seguros Obrigatórios**: Ronaldo Dias destacou que, diferente do auto equity que utiliza taxas prefixadas, o home equity possui variações entre taxas pré e pós-fixadas ([00:44:11](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.l7wty1kibewq)) ([00:47:18](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.pihuz6q7v7j0)). Renato Filippelli e Aurélio Saraiva discutiram a seleção de tabelas de amortização (Price e SAC) e a escolha de seguradoras obrigatórias por lei para financiamento imobiliário (MIP e DFI), com Ronaldo Dias reforçando que a escolha da seguradora deve permanecer sob controle do produto e não de motores ([00:47:18](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.pihuz6q7v7j0)) ([00:50:47](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.divrkah02u3o)).
  - **Conceito de Carência e Parâmetros de Simulação de Home**: Ronaldo Dias explicou o conceito de carência em empréstimos imobiliários, onde além dos 30 dias legais, são adotados habitualmente 30 ou 60 dias adicionais de carência, totalizando até três meses para o início dos pagamentos, com incidência de juros acumulados no saldo devedor ([00:53:59](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.micy9jbugb6y)). Ronaldo Dias encerrou a reunião indicando que o material foi compartilhado para aprofundamento futuro ([00:44:11](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.l7wty1kibewq)) ([00:55:00](https://docs.google.com/document/d/1BZG0MSw6eU8F4Mmo1pKXzXKDwytcH1w87iROlFPUJpY/edit?ouid=108913238464406425154#heading=h.eaq0fw2q5huz)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=zeIoipH86plAh--7TeK8DxIVOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 2, 2026

## **Criação de lead em HE - Transcrição**

### **00:00:07**

  

**Ronaldo Dias:** Colocar gravar aqui também porque como tem um lado mais visual vai que a galera enriquece um pouco mais. Então tá gravando aí. Então, fechou, pessoal. Vou compartilhar a tela aqui, mostrar o meu fluxo de criação de lead. Aqui não significa que a gente precisa seguir como está na esteira antiga, mas o que eu imaginei aqui de passar de contexto para vocês é numa ideia de muito provavelmente a gente vai ter um ponto de bifurcação que vai ser feito na esteira antiga. E aí acho que tem um pouco desse entendimento do workflow aqui de de criação de lead dos sistemas que estão envolvidos pode ajudar a gente a escolher o melhor lugar para fazer esse esse split de tráfego da esteira antiga para esteira nova e mínimo de noção ali de impacto de como as coisas funcionam, tá? Então, eu mandei no canal lá, mas se vocês quiserem o link, o primeiro miro que eu vou est passando aqui é esse daqui. Acho que eu vou voltar aqui para vocês. Se vocês quiserem acompanhar a placa tela aqui, dá para fazer.

  
  

### **00:01:24**

  

**Ronaldo Dias:** senão dá para acompanhar direto pelo pelo Miro também. Eu tinha façado no na primeira passada anterior de forma mais superficial aqui. A ideia entrar um pouco mais detalhe e falar um um pouco mais como as coisas funcionam, tá? Eh, então eu tinha comentado antes com vocês, boa parte da criação do lead de home vem pelo lead form, né? Pode ser o app ou pode ser web no fim do dia form. Tem uma parte do tráfego que não tá representado aqui, que vem pela PID de parceiros, mas no fim do dia passa por acquisition também, então não muda tanto. E tem um fluxo que talvez mude um pouquinho, que é o de top do app, que ele também vem por acquisition, mas tem um processo de criação um pouquinho diferente. Imagino eu que a gente não vai tocar top nesse primeiro momento porque acho que deve ser algo que vai ser visto quando estruturação, reestruturação chegar em home. pelo menos na minha cabeça faz mais sentido, então acho que não é um ponto que a gente precisa se preocupar tanto agora, tá?

  
  

### **00:02:29**

  

**Ronaldo Dias:** Mas via geral a gente tem o cliente aí acessando o leadform. O leadform de home ele é baseado em três steps no público geral. Então tem um primeiro step que tem alguns dados iniciais. Eh, para quem não tá familiarizado, ele dá um create do lead. E aqui também é já feita uma primeira checagem de duplicidade. Então é do mesmo jeito que existe para auto. Imagino eu, que é um end point ali que verifica o active lead. Eu não sei se é o mesmo end point, mesma estrutura de end point do do core é o do homecore, mas eh no homecore existe um end point que é o é o barra activad que recebe, se eu não me engano, um CPF e diz se existe um um lead com aquele CPF ativo na

**Aurelio Saraiva:** O que é

**Ronaldo Dias:** esteira, tá? Então aqui existe uma primeira checagem desse tipo. Eh, na sequência, estrutura do leadform, ele tem um um formato de update. E no terceiro step é onde a gente efetiva o compite.

  
  

### **00:03:24**

  

**Ronaldo Dias:** Aqui também tem uma segunda verificação de de duplicidade, mas que pra gente é um pouco indiferente. E aí é nesse ponto do complete que exision emite um evento de criação de lead. Eh, esse evento de criação de leading home, ele é escutado pelo Home Consulting Sale Service. Vocês vão ver algumas pessoas chamando ele de HCS. Então, ele é o quem tá na ponta ali, o Lister que tá escutando esse evento de criação de lead. Eh, tem uns P, alguma coisa aqui que não estão preenchidos. Eu acho que isso aqui foi o pessoal fazendo análise de tempo de execução. Eh, não tenho certeza, tá? Mas me pareceu que era isso. Ah, esses aqui estão xix, mas lá pra frente tem uns preenchidos. Pode ser interessante pra gente também dar uma olhada depois, tá? Eh, então HCS recebe o evento, ele aciona um outro sistema que é o Homelitad Service. Esse Homelad Service, ele foi uma tentativa eh de migração da arquitetura de home para desacoplar a dependência do do Homecore e ter os componentes de plataforma como fonte da verdade.

  
  

### **00:04:36**

  

**Ronaldo Dias:** Ele morreu na praia, mas essa parte inicial aqui de criação do Lídia acaba que passa por ele. Eh,

**Aurelio Saraiva:** morreu uma praia, mas tá aí,

**Ronaldo Dias:** então aqui a ele morreu na praia,

**Aurelio Saraiva:** ó, rodando em profissão.

**Ronaldo Dias:** mas ficou, né? Ele morreu,

**Aurelio Saraiva:** É,

**Ronaldo Dias:** mas segue o cadáver tá cheirando mal aqui no meio do caminho,

**Aurelio Saraiva:** o cadáver tá ali, né?

**Ronaldo Dias:** tá? Então esse é o ruim da gente iniciar e não terminar as coisas, tá? Eh, então tem tem a criação aqui. Aqui eu tenho um ponto de dúvida, eu não tenho certeza eh se a gente chegou a fazer, mas a ideia é que aqui já criasse a application person asset, tudo bonitinho. Eu não sei se isso chegou a ser feito. Depois é um ponto legal pra gente dar uma olhada. Pode ser que se a gente se beneficia ou não de algo do dessa linha aqui, tá? Eh, no fim do dia ele aciona o homecore, que é quem efetiva a criação do lead, tá?

  
  

### **00:05:35**

  

**Ronaldo Dias:** Então aqui eu acredito que o processo ele começacrono lá no começo e depois ele vaicrono via post mesmo, eh, até chegar na chamada do homecore, onde a gente de fato faz a criação do lead. E aí aqui começa um ping-pong de coisas, né? Então, o Homicore ele faz a criação do da application. Eh, tem uma série de eventos internos que rodam ali no Homecore. Imagino que o core deve ter uma estrutura parecida eh de criação de lead, de criação de application, eventos que respondem a a essas criações. Então, tem um um arquivo segurping mapping. Que mapeia todos esses eventos. Boa. Então aqui acho que vocês pro Vinipelo menos talvez pro Renan que tá mais familiarizado com com core tem suas semelhanças ali, tá? Então tem a criação do lead aqui. O homecore faz uma chamada pro HCS porque é o H paraa execução da PQ. Então PQ relembrando pré-qualificação, a PQ ela é acionada pelo HCS, mas ele no processo de execução da PQ ele aciona vários ultrassosistemas, tá? Eh, depois a gente pode tentar dar um entrar um pouco mais de detalhe ali, mas eh o Homic não é ele que tga PQ.

  
  

### **00:07:00**

  

**Ronaldo Dias:** Quem levanta todos os dados e chama o eh o crio é é o HCS. Então aqui ele faz essa chamada. Nesse ponto também tem a criação do contato no Arms pelo Homecore e uma emissão do evento pro HCS para realizar a consulta do OP. Eu copiar uma informação importante aqui dentro de home. Nesse ponto a gente já começa a acionar o cálculo dele. Pode perguntar aí, Ren?

**Renan Santos:** Bom, não sei se você explicou, eu perguntei para Akirado HCS, ela me falou que eu home consulting, não sei se é isso que você falou. Boa, então ela tá certo. Mas pensando em paralelo ao alto lá, ele seria tipo um auto refin ou um orquestrador lá do que a gente tinha ou ele faz outra coisa aqui?

**Ronaldo Dias:** Eh, o orquestrador de Rome é o Camunda, tá?

**Renan Santos:** Certo.

**Ronaldo Dias:** Eh, a gente colocou toda a lógica de negócio separada em sistemas de domínio. Então, tudo que toca a experiência do cliente e comercial tá no home consulting sales.

**Renan Santos:** Ja.

**Ronaldo Dias:** Tudo que toca a parte de risco imobiliário tá no home real estate service.

  
  

### **00:08:14**

  

**Ronaldo Dias:** Aí tudo que é jurídico tá no legal service. Então, foi essa quebra, essa segregação de papéis. A orquestração acaba ficando, mas uma parte tá no core, tem os eventos serão orquestrados aqui, mas o o a essência da coisa tá no camunda,

**Renan Santos:** M.

**Ronaldo Dias:** então por isso que você vai ver, por exemplo, eh essa microorquestração da PQ acontecendo no HCS, tá? porque ela tá eh a jornada da experiência do cliente aciona isso e ela bate. Eh, por exemplo, tem um na PQ a gente analisa a garantia. Para analisar a garantia a gente usa o sensor o sensor ele vem de zona sensitária, ele é um modelo de data science. eh que ele baseado na zona sensitária que o censo do IBGE demarcou, ele tenta prever ou predizer se a gente atende ou não aquele imóvel. Eh, ele acaba sendo uma segregação melhor do que olhar paraa CP, porque CP às vezes é um purru pra cidade e às vezes dentro de um mesmo CP você pode ter mesmo numa cidade que tem um C por cada logradouro, você pode ter no mesmo logradouro uma uma diferença muito grande de padrão construtivo.

  
  

### **00:09:29**

  

**Ronaldo Dias:** Então, sei lá, no Morumbi você pode ter uma rua eventualmente no Morumbi que ela começa no altíssimo padrão e ela termina na comunidade. Então, é o mesmo CEP, com uma realidade completamente diferente. Então, a zona sensitária do Centro do BGE agrupa eh esse recorte do da zona da área rica ali do do Morumbi, por exemplo, eh de uma numa zona diferente do que seria a zona da comunidade, tá? E aí a gente usa essas essa quebra. Então, quem faz essa esse acionamento do modelo e tudo mais é o sistema de real estate service. Então, o HCS bate real estate service, real estate service bate no modelo, volta, isso alimenta informação porque é o suficiente para rodar a PQ, por exemplo. Obviamente que a PQ tem mais informações que são levantadas ali. Então aqui tentaram trazer uma visão mais simplificada da PQ, né? Mas eh na essência o core aciona o HCS, o HCS chama o crivo. O crivo eh tá sendo chamado de forma síncrona, tá? Não é uma política síncrona, a gente chama e espera o retorno.

  
  

### **00:10:34**

  

**Ronaldo Dias:** Tem um tempo limite de time out. No caso do timeout da PQ, a gente assume como aprovado. Eu não lembro quanto tá o tempo exatamente. Na minha época acho que era o timeout, era 15 segundos, mais ou menos. Eu não sei se ainda é isso. O, mas o, eu fiquei confuso nos pesos aqui que o pessoal escreveu. Eu não sei se é 6 segundos, porque tem um K aqui para mim.

**Aurelio Saraiva:** Acho que é milhão de request,

**Ronaldo Dias:** 600 msegundos.

**Aurelio Saraiva:** eu acho. Eu não,

**Ronaldo Dias:** Será que é isso?

**Aurelio Saraiva:** acho que deve ser request.

**Renato Filippelli:** Eu acho que é o tempo.

**Ronaldo Dias:** Mas e o MS?

**Aurelio Saraiva:** Quantidade

**Renato Filippelli:** Tinha tinha alguma questão de 4 minutos?

**Renan Santos:** Po,

**Renato Filippelli:** Não tinha.

**Renan Santos:** pela lógica é 6000 msegundos.

**Ronaldo Dias:** Milissegundos.

**Renan Santos:** Quanto dá em segundos?

**Aurelio Saraiva:** é aí esse cai de 6000

**Renan Santos:** Eu não vou saber calcular agora de cabeça.

**Aurelio Saraiva:** 6000 msegundos. Tá beleza.

**Ronaldo Dias:** 6000 msundos aí 6 segundos.

  
  

### **00:11:24**

  

**Aurelio Saraiva:** Vamos ignorar isso porque a gente não sabe o que é.

**Ronaldo Dias:** É, enfim, eu acho que é tempo, tá? Porque o pessoal tava fazendo aquele estudo de tempo das coisas.

**Renan Santos:** É, é tempo porque tá P50 ali.

**Ronaldo Dias:** Então tem

**Renan Santos:** Agora que eu entendi o número. É o P50 e o P75 e o P95. Então, 50% dos usuários 6000 mundos e o restante ali pode chegar até 11.000 msegundos.

**Ronaldo Dias:** 11 segundos e meio, 12 segundos, né?

**Renan Santos:** Брика.

**Ronaldo Dias:** Então que aí conversa com o timeout que eu coloquei ali dos 15 segundos. Eh, então tem esse fluxo, né? A conexão, a request fica aberta esperando o retorno. E embaixo a gente tem o uma outra linha que tá rodando em paralelo aqui, que é o cálculo do AP. O HCS chama o dendrito e o dendrito bate lá dentro. Eu não sei muito bem qual que é a estrutura ali. Ele aciona o modelo de data science para pegar o número do AP. Eh,

**Aurelio Saraiva:** OP.

  
  

### **00:12:23**

  

**Aurelio Saraiva:** Inclusive, esse dia foi que deu incidente,

**Ronaldo Dias:** sério?

**Aurelio Saraiva:** não foi? Sim.

**Ronaldo Dias:** Não tava não não tô acompanhando de home lá.

**Aurelio Saraiva:** que tinha o ficou dois dias sem processar OP e a operação de home parou porque ele não sabiam para quem quem que ele de

**Ronaldo Dias:** Nossa, priorizar.

**Aurelio Saraiva:** contato.

**Ronaldo Dias:** É, então esse é o nível de criticidade do OP,

**Aurelio Saraiva:** E aí, Dias,

**Ronaldo Dias:** gente.

**Aurelio Saraiva:** isso, Data teve que ficar até de eh na sexta-feira, até de madrugada, reprocessando tudo para poder ter a informação

**Ronaldo Dias:** Caramba,

**Renan Santos:** Mas,

**Ronaldo Dias:** caramba.

**Renan Santos:** mas a dependência aí de OP é porque mas sistêmica, né? Não é de negócio, porque a gente também tem OP em alto e não trava.

**Aurelio Saraiva:** de eh não, nesse caso, nesse caso é de negócio ali em home eles tipo congelou a operação.

**Renan Santos:** Was?

**Aurelio Saraiva:** A operação não sabia o que fazer porque eh não sabia como priorizar, tipo, ele tem entrar em pânico.

**Ronaldo Dias:** É, se você se você não prioriza, você joga a eficiência da BU.

  
  

### **00:13:16**

  

**Ronaldo Dias:** Como tem muito trabalho é manual, se você não prioriza o que tem mais chance de fechar, a conta não fecha.

**Renan Santos:** Mas, mas não vale nem a pena você trabalhar sem priorização,

**Ronaldo Dias:** Não vale.

**Renan Santos:** que melhor parado que trabalhar com menos eficiência.

**Ronaldo Dias:** É, vai. O pessoal provavelmente não parou. parou, mas era era jogar no vinagre ali a conversão,

**Renan Santos:** Вот.

**Ronaldo Dias:** porque o AP mais baixo ele não fecha, o modelo é bem assertivo nesse ponto, ele não fecha. Ele é meio maluco, ele olha para umas coisas que você fala assim: "O que que isso tem a ver com, sei lá, o navegador que a pessoa tá usando? O que que isso, que peso que isso tem no, no processo?" e sei lá, muda o jogo aqui. Então, é bem maluco. Eh, então temos esse ponto. Acho que aqui é legal mostrar até evidenciar a importância do OP, né? Vocês vão ver eles surgindo em vários pontos ali. E uma vez que a PQ aqui, eu acredito que é quando ela é aprovada, isso não tá claro pelo desenho, mas eu não tenho certeza.

  
  

### **00:14:13**

  

**Ronaldo Dias:** Eu acho que é quando ela é aprovada, a gente tem o Homecore iniciando a execução do profiling. Esse profiling é legado, tá? A gente não precisa desse conceito no na esteira nova. Isso aqui era quando a gente tinha os dados pro para pro lead poder passar para uma análise de crédito sendo imputados dentro da BU. Só que hoje em dia isso tudo foi levado lá pro topo do funil paraquisition, pro lead forming. Então o lead já chega com todas as informações. Não não existe um cenário que ele precisa imputar mais coisas aqui. O problema é que o sistema nunca foi eliminado. O que acontece é que é pega seu dado de aquision e se popula aqui para para completar as coisas. Então o profiling ele começa a rodar aqui, tá na sequência, mas na verdade é em paralelo. A gente tem o início, o homecore inicia também a criação da estância no camunda. Então tem uma classe no no homecore, é o processing operation, se eu não me engano, uma coisa assim.

  
  

### **00:15:22**

  

**Ronaldo Dias:** Eh, depois eu acho especificamente qual é a classe ali, ela talvez tem algum ponto de contato aqui com a gente, porque ela cria a instância e define uma série de variáveis do Camunda, variáveis de início de de caminho que o leite vai seguir lá dentro. Talvez a gente precise manipular alguma coisa dentro do Camunda para fazer transbordo, coisa do tipo. E tem que marcar que esse leite vio da esteira nova eventualmente. Então, se a gente precisar é legal a gente saber eh e desse processo, dessa existência aqui, tá? Então, o homicore ele entende que foi aprovado na PQ, que é o início do Camunda, e aí ele inicia a instância e já seta um um pool de variáveis ali que o lead vai precisar para ele seguir os caminhos iniciais. da pode falar, Renato.

**Renato Filippelli:** Você já veio com uma abordagem que a gente ainda não foi paraa nova arquitetura. É proposital isso?

**Ronaldo Dias:** Eu só tô explicando como funciona hoje, porque eu não bati o martelo em onde a gente vai bifurcar, tá?

**Renato Filippelli:** Mas se fosse depois da PQ ali nem chegaria nesse nesses cenários em teoria.

  
  

### **00:16:28**

  

**Ronaldo Dias:** Depende. É que aqui é pós PQ. Se for antes da PQ a gente brifurca, não tem,

**Renato Filippelli:** Tá bom.

**Ronaldo Dias:** não entra nesse ponto.

**Renato Filippelli:** Não, beleza.

**Ronaldo Dias:** Mas eu acho que num cenário em que a gente deriva paraa esteira antiga, a gente vai precisar ou criar a estância ou mover ela de lá, porque senão a gente teria que eliminar o camundo inteiro, tá? Então,

**Renato Filippelli:** Não entendi. Deriva para esteira nova. Você disse?

**Ronaldo Dias:** deriv não o chegamos até um certo do ponto esteira, precisamos derivar para antiga. Ele vai ter que voltar o vai ter que passar pelo camunda, então a gente vai ter que ou deixar o start operation iniciar do camundar estância.

**Renato Filippelli:** Ah, não, mas ele voltaria o fluxo como a gente fez em autoact, né? Ele descongelaria.

**Renan Santos:** Mas não não fallen

**Ronaldo Dias:** Isso. O descongelar tem, por exemplo, pra gente congelar um o fluxo, tem várias opções de forma que a gente fazer. Talvez a gente deixa ele iniciar o camunda e pausa no comecinho do camunda, porque já tá lá pelo menos, sabe?

  
  

### **00:17:23**

  

**Aurelio Saraiva:** Tá. Isso,

**Ronaldo Dias:** Mas é legal vocês conhecerem o processo para pra gente avaliar opções.

**Aurelio Saraiva:** mas isso se é, mas isso se a gente beforcar aí, né? Assim,

**Ronaldo Dias:** Exato.

**Aurelio Saraiva:** se a gente befocar lá na frente lá, eh, cara, eu nem cheguei aqui, né?

**Ronaldo Dias:** Exatamente.

**Renan Santos:** Mas só um ponto, Ronaldo, não sei se ficou claro ali, né? Tipo, nesse caso não é o fall que a gente tinha de retomar o lead na antiga igual no alto. A gente tá falando de um cenário em que eu pego o lead numa etapa, dessa etapa até certo ponto ele tá na esteira nova e depois eu continuo ele na antiga,

**Ronaldo Dias:** Exato.

**Renan Santos:** mas ele seguindo da onde parou,

**Ronaldo Dias:** Ча.

**Renan Santos:** da onde eu parei ele aqui.

**Renato Filippelli:** Mas isso é requisito.

**Renan Santos:** Não é um fall. Pode ser, depende do que o Ronaldo vai fechar.

**Ronaldo Dias:** Pode ser.

**Renan Santos:** A gente talvez, talvez a gente tenha que fazer o ponta a ponta igual a gente fez em alto, que eu pego esteira inteira para um perfil específico.

  
  

### **00:18:08**

  

**Renan Santos:** Talvez eu tenha a possibilidade de pegar uma parte do fluxo e trazer pra esteira nova e seguir o restante do fluxo da antiga. E se eu não me engano, com contrato até a gente faria de qualquer forma isso, né? Mesmo que a gente pega um fluxo ponto compra,

**Aurelio Saraiva:** É, mas é,

**Renan Santos:** né?

**Aurelio Saraiva:** eu concordo sim, mas assim, eu tô considerando que a gente só vai eh reaproveitar a esteira antiga a partir do do contrato, a partir do minutador. Cara, antes disso aí, para mim a gente não deveria reaproveitar nada, porque eu acho que fazer esse detalhe, fazer esse depbando cabeça aqui, gente. É assim,

**Renan Santos:** Mas talvez o escopo seja muito grande,

**Aurelio Saraiva:** então.

**Ronaldo Dias:** O escopo fica muito grande.

**Renan Santos:** Aurélio.

**Aurelio Saraiva:** Hã,

**Ronaldo Dias:** Aí eu acho que o escopo fica muito grande.

**Aurelio Saraiva:** cara, o escopo vai ficar,

**Ronaldo Dias:** A gente vai conversar no imperson.

**Aurelio Saraiva:** é, mas assim, o escopo vai ficar muito maior se a gente ficar fazer te, sabe, com um time que não entende nada de home, não entende nada do corpo, não entende nada de Camunga, cara, a gente vai gastar pelo menos dois meses só para entender esse negócio para sair com alguma coisa.

  
  

### **00:19:01**

  

**Aurelio Saraiva:** É pior do que eh eu fazer a a esteira inteira assim. Ou seja, é, é o assim, acho que é importante a gente ver essa visão que a gente tá trazendo aqui, porque a gente vai ter que pegar isso aqui.

**Ronaldo Dias:** Aham.

**Aurelio Saraiva:** Como é que eu trago isso para para estria novo, o que que eu o que que são pontos importantes pra gente replicar, sabe?

**Ronaldo Dias:** Boa.

**Aurelio Saraiva:** Mas eh depois a gente discute mais,

**Ronaldo Dias:** Bom,

**Aurelio Saraiva:** tá?

**Ronaldo Dias:** fechou.

**Aurelio Saraiva:** Mas é trazendo só o meu ponto aí.

**Ronaldo Dias:** A Ol vai puxar um papo no imperson. Não sei se ela já mandou agenda, eu conversei com ela ontem, eu falei com Maçantambém ontem no fim do dia sobre isso. Eh, e a gente delimita o escopo, como que a gente entende o topo aqui do funil não muda. Acho que isso a gente vai ter que trazer paraa estrutura nova. Acho que o ponto, esse é o ponto de discussão importante, se a gente vai ponta a ponta eh até o fim ou se a gente deriva um pouco antes.

  
  

### **00:19:48**

  

**Ronaldo Dias:** Acho que a gente tem um recorte muito longo e de valor, né, uma uma linha muito longa para entregar, passando por todas as etapas de uma atacada só a estera nova,

**Aurelio Saraiva:** Não,

**Ronaldo Dias:** mas a gente avalia melhor.

**Aurelio Saraiva:** eu entendo, mas a questão é que também, cara, é um fluxo complexo de home, sabe? Eu vou ter que mexer no corro, vou ter que mexer em um monte de estrutura, cara. Ah, fora,

**Ronaldo Dias:** Ja.

**Aurelio Saraiva:** fora o que acontece? A gente não vai conseguir eliminar a dependência do do analítico. A gente vai começar a afetar analítico, metade em cada lugar. Cara, o problema aqui é é grande tentar casar as coisas ali em si, sabe? Por isso que assim, a gente tem que defender que, cara, a gente vai ter que fazer. E por isso, por isso que eu tô batendo na tecla que assim que não tem como a gente entregar um us case em produção até o final do ano,

**Renan Santos:** Boa.

**Aurelio Saraiva:** sabe?

**Renan Santos:** Perfeito.

**Aurelio Saraiva:** Porque assim,

  
  

### **00:20:34**

  

**Ronaldo Dias:** Exato.

**Aurelio Saraiva:** eh, a gente tem que ha tirar esse negócio da cabeça, cara. Ah, eu quero entregar um diso aqui até o final do cara. não vai entregar a a complexa.

**Renan Santos:** Mas esse, mas esse ponto aqui, esse ponto é justamente disso, tipo, se a gente tem a expectativa de entregar alguma coisa até o final do ano, tem que ser ou parte do fluxo ou um perfil muito muito simples, que é o que o Ronaldo falou,

**Ronaldo Dias:** que não existe, não existe esse perfil simples.

**Renan Santos:** que seria top seria é que seria o topup e não, a gente não faria topup porque o topup é reestruturação,

**Aurelio Saraiva:** Sì.

**Renan Santos:** então não tem essa opção, né? Então acho que é chegar com esse discurso, tá? Tipo, ó,

**Ronaldo Dias:** За

**Renan Santos:** a gente não vai entregar nada em produção nesse ano para home.

**Aurelio Saraiva:** Sim.

**Renan Santos:** tiver todo mundo de acordo mesmo.

**Aurelio Saraiva:** Não. E aí que tá. Eu acho que a gente tem que falar abertamente que isso. Não vai, não tem como.

  
  

### **00:21:10**

  

**Aurelio Saraiva:** E assim, e também não tem como, é assim, mesmo que eu entregue, ah, vou entregar uma parte da esteira com a modernização ali, cara, ainda assim eu duvido, tá, que a gente consiga entregar alguma coisa em produção, sabe, com considerando com o uso do camo, o o aprendizado que vai ter que fazer em cima do corre, em todo esse fluxo.

**Renan Santos:** Boa. Eu só me prepararia antes de ir com esse discurso porque se questionarem, beleza, não entrega final do ano, vai entregar quanto? A gente também não sabe ainda. Então já tem uma previsão talvez.

**Renato Filippelli:** ano que vem.

**Renan Santos:** É, eu eu falo o ano, você fala o dia e o mês.

**Aurelio Saraiva:** Ah, eh, primeiro não, primeiro de janeiro a gente entrega, mas eu não consigo entregar dia 31 de dezembro, mas dia primeiro de janeiro sim.

**Renato Filippelli:** Mas eu acho importante a gente ter essa abordagem que acho que, cara, isso ajudou. É um dos pontos positivos que ajudou em altoar. É, a gente focou de fato no mecer a ponta a ponta na nova jornada.

  
  

### **00:22:04**

  

**Renato Filippelli:** Se a gente precisasse ficar integrando plataformas, isso aí cara vai dar um é uma complexidade tão grande de ficar cincando esses dois momentos que eu acho que a gente não vai sair do lugar. Eu concordo com com o ponto que o horário trouxe de a gente já partir para uma nova de um determinado user case e com aprendizado do Geógic a gente já possibilitar que um consultor consiga fazer tudo.

**Aurelio Saraiva:** É,

**Renato Filippelli:** Acho que essa é a diferença de de

**Aurelio Saraiva:** é. E só para lembrar que assim, essa é a estratégia que a gente que a gente tá executando faz 4 anos que a gente quer continuar ela de novo mais uma vez.

**Ronaldo Dias:** O o problema é que em contrar dado de tudo quanto é jeito aqui se a gente não for usar contracts

**Aurelio Saraiva:** Não, não, não, mas beleza,

**Ronaldo Dias:** de qualquer forma lá no final

**Renato Filippelli:** Mas a gente faz diferente.

**Aurelio Saraiva:** mas é lá no final da esteira, sabe? Mas tá tudo bem aqui.

**Renato Filippelli:** Mas você sabe o que a gente faz? Joga pro time de cont sistemas.

  
  

### **00:22:53**

  

**Renato Filippelli:** Pronto.

**Aurelio Saraiva:** Boa sorte Felipico.

**Renato Filippelli:** Ei, eu,

**Ronaldo Dias:** É, você tá lá também,

**Renato Filippelli:** tu tirou o chapéu.

**Ronaldo Dias:** né? Você ou você de lá que sofra. Mas boa,

**Renato Filippelli:** É,

**Ronaldo Dias:** turma.

**Renato Filippelli:** deixa eu lá.

**Ronaldo Dias:** Então vamos vamos talvez voltar só pro ponto aqui.

**Renato Filippelli:** M.

**Aurelio Saraiva:** segue aí, segue aí, segue aí.

**Ronaldo Dias:** É mais importante as discussões aí, acho que semana que vem a gente aprofunda mais, tá? Então, iniciou o Camunda, tá? Eh, no Camunda tem um uma estrutura importante aqui que é a segmentação de perfil e a atribuição de candidate group. Eh, isso aqui tem a é como se fosse uma classificação do lead dizendo qual é a fila de atendimento que vai atender ele na operação. A primeira fila que a gente distribui, ela é de comercial, que fala da tem até os candidate groups aqui. O candidate group é é o nome que o pessoal dá pra fila de atendimento. Então, se o lead é top, ele cai para uma fila de top.

  
  

### **00:23:52**

  

**Ronaldo Dias:** Se o lead ele tem um ticket muito alto, ele cai para uma linha VIP. Se ele é de parcerias, ele cai para uma fila de parcerias. Então tem consultores dedicados, especializados num determinado perfil de cliente. Hoje essa distribuição de segmentação de perfil tá aqui no Camunda, tá? É uma DM DMN, é uma tabela de decisão ali que faz esse processo, tá? Eh, depois aqui já é uma mistura, tá? O Camunda tem caixinhas ali que orquestram esse processo, mas tem muito processamento assíncrono e coisas sendo acionadas eh no Homecore principalmente, tá? Que é a etapa de processamento. Então o o processamento automático para ele dar como concluído, eu tenho que ter a autorização do Bassen, que ele já rodou em algum outro ponto. Acho que ele não tá detalhado no desenho aqui, mas ele rodou em algum ponto ali da criação do lead, tá? Eh, então isso ele tem que ter a marcação lá na base dele de que a autorização bastada pro participante principal. Ele precisa ter o profile incompleto, que é o que a gente tava comentando aqui que ele executou antes, né?

  
  

### **00:25:04**

  

**Ronaldo Dias:** que ele tem que tá com todas as estruturas preenchidas ali para ele entender que o profiling tá completo. E em resumo é isso, tem uma parte de documentação de Mas hoje, até onde eu sei, todos os leaders não precisão isentos de documentação pro processamento. Então tem umas coisas que são legadas aqui que a gente vai encontrar aqui tem até uma foto do fluxo como ele é. Então, propago o OP para espalhar o OP que foi calculado em diferentes sistemas ali que vão precisar dele. E tem o processamento automático num primeiro subfluxo. Aí ele verifica quem é elegível. Se é elegível, aí ele roda o processamento automático. Ele fica aqui numa caixinha. O homecore, essa caixinha com engrenagem do Camunda é uma é uma tarefa sistêmica. Então o home corpment vai tentar eh completar o processamento, vê se tá tudo certo, ele dá um complite aqui nessa caixinha e manda pra frente quando ele entender que terminou. Esse era um processo que o pessoal tava falando que tava levando, acho que uns 2 minutos, levava mais, mas eles conseguiram otimizar, já reduziu o tempo, tá?

  
  

### **00:26:13**

  

**Ronaldo Dias:** Se o lead não for processamento automático, ele cai aqui para para perfilamento processamento, que são tarefas manuais. Mas hoje isso representa praticamente nada, tá? Então eu nem consideraria no nosso primeira fatia de recorte de entrega eh o público do processamento manual. Vai ter alguma coisinha de top aqui, muito pouco, e alguma coisa de B2B, mas também muito pouco. Eu tiraria talvez B2B e Top a gente não vai ter. Eu diria que a gente só tem processamento automático, então não me preocuparia com isso. Eh, aquele detalhe um pouquinho, né? Então tem verifica elegibilidade, posta evento, porque tem um régua de comunicação que é enviada aqui para tentar engajar o cliente, mas Eh,

**Aurelio Saraiva:** M.

**Ronaldo Dias:** tem até questionamento se essa régua ainda é válida, porque não tem mais tela pro usuário preencher coisas. Então, provavelmente, essa comunicação nem tá nem está sendo enviada mais. Pode falar, Renan.

**Renan Santos:** Queria tirar uma dúvida desse processamento automático aí, porque ele existe na esteira antiga. Eu não lembro se é só para TopAP. Talvez o Vini consiga explicar melhor ou o Aurélio.

  
  

### **00:27:18**

  

**Renan Santos:** Eu não lembro se é só para TopAP que tem processamento automático lá, mas a gente não tem nada disso na esteira nova de alta. a gente não tem uma etapa de processamento automático. Isso é necessário ainda. Eu entendo que pela esteira antiga, sim, porque tem as coisas lá, mas pensando numa esteira nova, eu preciso de uma etapa de processamento automático para alguma coisa ou é uma coisa que poderia pular?

**Aurelio Saraiva:** Não,

**Ronaldo Dias:** M.

**Aurelio Saraiva:** esse negócio foi feito para eh para eh fazer alguns processos até a operação, sabe? como comercial,

**Renan Santos:** Porque na porque na antiga tinha esquerda

**Aurelio Saraiva:** fazendo todo o processo. Aí tinha, é que assim, tinha uma etapa chamada processamento, que era eh era um time,

**Renan Santos:** era um time, um time de processamento

**Aurelio Saraiva:** era um time, validava dados, verificava, por exemplo, se tinha gravação do Bassen, se tinha autorização correta e depois ia paraa frente, né?

**Renan Santos:** isso não,

**Aurelio Saraiva:** Eh,

**Renan Santos:** isso não existe em home mais esse time de processamento também boa.

**Ronaldo Dias:** Não.

**Renan Santos:** Então, o processamento automático, bom, tá tá detalhado ali o que que ele faz, né?

  
  

### **00:28:10**

  

**Renan Santos:** Mas em teoria não é necessário porque tá,

**Ronaldo Dias:** É, não é necessário eu para mim não ter isso aqui, tá?

**Renan Santos:** porque lá na nova acho que sempre que cai entre PQ, PQ e AC, por exemplo, se a pessoa cair, não tem mais o tipo de processamento. Eu acho que cai para análise de crédito mesmo e eles fazem o que tem que fazer lá. Um cenário que caía era sem CP. Acho que a política não aceitava passar sem endereço, eh, sem o número do CEP e sempre nunca era provado automaticamente por causa que precisava do CP. Aí no cenário que caía, mas não ca não caía para esse tipo de processamento, caía para análise de crédito, né? Talvez uma etapa que não precisaria ter mesmo.

**Vinicius Rodrigues:** E na esteira antiga de alta, a gente praticamente eliminou a necessidade de processamento manual, né, que é intervenção humana. Eh, acho que o último caso que a gente tratou, que que ficou restante foi o bacenfonado,

**Renan Santos:** M.

**Vinicius Rodrigues:** mas a gente fez uma tratativa para garantir de que os dados viriam completos, suficientes para já ir direto para para análise de crédito.

  
  

### **00:29:03**

  

**Vinicius Rodrigues:** Так.

**Ronaldo Dias:** Boa. Aí aqui tem e-mail de que completou o processamento, coisa do tipo. Mas eh outro outra pergunta aqui se a comunicação ainda é enviada, porque o usuário antes recebia uma comunicação para engajar ele para fazer coisas e depois uma comunicação avisando que ele terminou um transacional. Dado que ele não fez mais nada aqui, não faz sentido mandar uma comunicação para engajar nenhuma que ele concluiu. Tem uma reclassificação de perfil que acho que também até tem questionamento ser usado, mas eh é porque mudava a fila de atendimento dependendo se o foi processado manual ou automático, mas como todo mundo é automático, eu acredito que não faz mais sentido, tá? Eh, e aí o lead chega numa etapa de na que seria ali o pessoal chama de validação. É em home, toda vez que você modifica as tabelas principais, ali da ficha do Homecore, ele já atualiza eh plataforma, mas tem uma caixinha aqui que força essa atualização antes da execução do motor, porque o motor de crédito usa eh application person. Então, para garantir que com certeza está atualizado e que não tem um erro, por exemplo, sei lá, alguém preenche um dado, a ficha de home é mais permissiva, né?

  
  

### **00:30:23**

  

**Ronaldo Dias:** Então, ela deixava preencher qualquer coisa. Preenchi um e-mail inválido, sei lá, eh, ronaldo@gmail.com.br. Eh, person valida esse domínio que não existe e a o Homecore não validava. Então, na hora o cinc automático quebrava, seguia a vida e podia dar problema, né? A gente podia rodar uma análise de crédito em cima de uma versão não atualizada. Então, esse step aqui ele forçava essa atualização para garantir que ele só ia seguir se ele tivesse tudo certo no cadastro, tá? Então, tem essa etapa, tem a renda presumida que eu comentei também, que eh não roda eh em cima da da política, tá sendo feito dentro da BU. Eh, tem um negócio que a gente precisa confirmar se ainda tá rodando, porque tem renda presumida via renditas e tem um renda presumida usando Belvo, que é o Open NSS. Eu ouvi falar que eles estavam querendo descontinuar esse open, esse opens porque não tava tendo adesão. Então é o que a gente precisa entender se precisamos ter no escopo ou não, tá? Eh, deixa tem até um confirmar com o Ronaldo o que acontece aqui.

  
  

### **00:31:32**

  

**Ronaldo Dias:** Ronaldo e Rodolfo. E aí, passado por tudo isso, entra análise de crédito automático, que é o motor de crédito, tem a execução do motor e o motor de crédito, ele tem uma algumas variações aqui de opções de possíveis de saída. Ele pode ter uma aprovação que aí o lad segue para ver as propostas. Ele pode ser renegado e aí ele para por aqui. Ele pode ter um grayzone porque a gente não conseguiu tomar uma decisão e aí precisa ir pra mesa avaliar. E ele tem uma outra opção, vocês vão ver como pendência bassem, que pode acontecer em dois cenários. Um é foi adicionado um participante, é que esse módulo é reaproveitado, tá? esse modo de validação. Nesse ponto, provavelmente não vai existir um um segundo participante, só vai ter um, tá? Mas ele pode ter num refluxo adição de algum outro participante em que você tem um resultado que algum participante compondo o renda da operação não tem o Bassem autorizado. Aí ele vai dar esse erro do Bassen e vai derivar para uma tarefa de pra gente capturar esse esse BEN.

  
  

### **00:32:42**

  

**Ronaldo Dias:** Um outro cenário é o motor de crédito de home. A gente manda a renda que tá do participante principal nessa primeira execução, né? A renda de quem tá compondo renda. Só que se essa renda não for suficiente paraa operação parar de pé, Ou seja, tudo passou, mas o CR estourou. Eh, e ele seria um caso que seria contornável adicionando renda. A gente captura no topo do funil uma informação que é a renda familiar, que a gente explica lá pro cliente logo na entrada que ele pode adicionar alguma outra pessoa, um outro familiar dele de primeiro grau que poderia compor renda com ele na operação. Só que a gente não pede nenhum dado dessa pessoa. Então, o que o motor faz? Ele tenta passar primeiro só com a renda do solicitante e ver se chega em alguma oferta. Se ele não conseguir chegar em nada, ele olha para essa renda familiar e vê se com essa renda familiar ele conseguiria. Se ele conseguiria, conseguisse alguma coisa, ele dá um um output ali de eh bastence.

  
  

### **00:33:45**

  

**Ronaldo Dias:** O nome era esse porque já existia esse fluxo antes, então aproveitaram. Então, eh, aí ele deriva para uma coleta de dados de um participante adicional e a coleta do bassem desse participante, tá? Eh, então, só para vocês saberem que tem esse esse cenário. Eh, na sequência tem uma verificação se precisa passar para uma validação da mesa de crédito da autorização do Bassen, porque o Bassen fonado em home, não sei se em alta é algo equivalente, a gente captura a gravação via comercial. Mas a mesa de crédito escuta essa gravação e dá o OK. E é o OK da mesa de crédito que efetiva a autorização do Bassen no Bassem Alfes, né? Então, basicamente tem uma caixinha ali no Camunda pós essa coleta aqui que verifica se foi adicionado alguma pessoa que precisa ter autorização fonada. Se precisar cai para uma tarefa humana para fazer isso, tá? Para validar esse áudio. Se o lead não deu grayzone, ele vai paraa análise manual. Se ele foi aprovado, ele pula tudo isso e aí ele finalmente chega na oferta.

  
  

### **00:34:54**

  

**Ronaldo Dias:** Então aqui tem as telas eh da experiência do cliente. Acho que é legal para vocês terem uma ideia de como, eu falei sistemicamente, né, mas de como funciona. Então a gente tem eh um step um aqui do do readform. Acho que tá quatro steps aqui. Eu não entendi muito bem como ficou a divisão, mas na prática acho que são três. Talvez seja teste aí. Tô mostrando variações aqui, não sei. Tá, mas aqui de forma a gente não vai mexer nisso, mas captura todas as informações que precisa. Na sequência cai um loading. Esse loading aqui tá rodando todo aquele processo que eu falei. Então, PQ, OP, eh, processamento automático, motor de crédito, tá tudo rodando aqui. E aí ele tem um sliderzinho ali, um para entreter o usuário e tentar manter o usuário mais tempo. Uma vez que o usuário ele é aprovado, diferente do caminho, ele recebe uma comunicação para reengajar ele, que muito provavelmente leva mais tempo do que ele vai esperar nesse load, tá? Eh, em que a gente fala do valor máximo que foi aprovado para ele, dados os valores que ele imputou pra gente.

  
  

### **00:36:05**

  

**Ronaldo Dias:** Então aqui é um exemplo de que aprovamos 200.000 e aí tem um incentivo para ele avaliar o imóvel. Tem a opção dele falar com alguém aqui internamente também. O pessoal chama de levantada de mão. E eu acho que esse print tá antigo porque também tinha uma opção de acessar uma calculadora que ficava aqui para ele poder ver outras opções, tá? tinha uma opção que ele abriu um simulador que aí é muito parecido com o simulador que a gente tem na esteira nova hoje, tá? Quando ele fala que ele vai querer avaliar o imóvel, a gente entra num processo de envio de documentos, que é o que tá aqui no botãozinho na sequência. Eh, e não tem a jornada desenhada a partir daqui, tá? Eh, porque aí já o usuário já viu oferta, já viu tudo detalhado. E aqui tem os as os prints de como funciona isso no Camunda, tá? Mas acho que não precisa entrar tanto nesse detalhe do camundo. Acho que o mais interessante pra gente é na minha leitura, tá?

  
  

### **00:37:01**

  

**Ronaldo Dias:** Eh, entender esse fluxo aqui de sistemas, né? Então, inicia do quem escuta o evento de criação é o HCS. O HCS chama o Homelad Service. O Homelad Service chama o Homecore. O Homecore chama o HCS, roda PQ. Eh, possos, não sei se exatamente pós, né, mas ou durante a PQ, inicia-se o profiling, pra gente acho que não muda muito. E quando o processamento automático é concluído, o Camunda avança ali para uma caixinha em que chega no motor de crédito que fica na no subfluxo de validação, roda algumas outras coisas aqui no meio do caminho. Uma vez aprovado o motor de crédito, aí a gente libera, né, ele avança uma caixinha ali no Camunda em que a gente libera a experiência pro cliente, tá? A experiência para ele poder ver a essa tela, a receber a comunicação, né, e ver essa tela aqui que a gente tava comentando, tá? Acho que a visão geral que eu queria passar um pouquinho mais é isso, porque aqui aqui pode ajudar um pouco a gente entender, sei lá, em alto a gente colocou no output da PQ essa derivação.

  
  

### **00:38:10**

  

**Ronaldo Dias:** Então, talvez a gente poderia fazer, se a gente for colocar da mesma forma, deixar ali o motor decidir inicialmente quem vai pra esteira nova ou esteira antiga com uma pré-qualificação, né, a segmentação de perfil. E aí talvez no HCS pós aprovação de PQ a gente colocar um flexif que a gente controla tráfego ou no homecore. Eu acho que a ideia era tentar passar um pouco mais essa ideia para vocês aqui, tá? pra gente pensar em onde a gente poderia colocar o ponto de divisão. E tem um outro que eu acho que pode ser interessante, eu mandei ali no canal também, não vai dar tempo de falar aqui agora, que é, pera aí, eu fechei ele, que é esse aqui que ele detalha como que é a análise Yeah. de crédito de home via motor. Eh, não que a gente precise fazer igual, mas acho que aí talvez se a gente precisar entender alguma coisa como que é feita, eh, tem um detalhamento aqui, né, de de como acontece. Então, em linhas gerais, eh, inicia no Camunda. O Camunda emite um evento que a Hag escuta, a Rag um para um SKS, depois ela ela mesmo lê esse evento, né, esse tópico.

  
  

### **00:39:25**

  

**Ronaldo Dias:** Aí tem o envolvimento aqui da Lap, Person, asset, do homecore, simulations e do Homelad Surfice para pegar algumas informações. Ela bate internamente, seu lead for top para pegar algumas coisas, bate no bassen Alfs, bate em criterien. Eh, tem um processo aqui que ela busca dívidas do Bassen. Eh, então tem algumas divisões aqui. Tem uma uma parte, eu até fui perguntar pro pro Cloud do projeto para entender um pouco melhor, porque eu eu sabia que existia, não sabia no detalhe, que é na hora de simular. Primeiro ela ela simula com limites incorretos. limite aqui é valor máximo mínimo, né? Não é não é o limite de CR LTV, eh, porque ela primeiro precisa chegar numa condição mais ou menos ali para poder calcular o LTV real, tá? Então, ela faz esse cálculo com limite incorreto, uma primeira simulação simple com limite incorreto, depois com base nisso, ela calcula o LTV real e aí sim ela faz é uma chamada para fazer a simulação real. Não sei se precisa disso na realmente na na nossa nova arquitetura.

  
  

### **00:40:35**

  

**Ronaldo Dias:** Vamos precisar entender um pouco mais detalhe, mas achei interessante para dividir com vocês, pra gente ter uma ideia de como que é o processo hoje, tá? E tem toda uma questão de condicionamento de dívidas que eu acho que a gente não tem em alto. Pelo menos eu não vi a gente discutindo a respeito. Imagino que não existe algo equivalente e que é importante aqui para Rom. Pode falar aí, Renato.

**Renato Filippelli:** Cara, mas isso assim não seria o Fernando, sei lá, motores

**Ronaldo Dias:** Eh, sim, mas acho que, cara, histórico, se a gente não entrar junto no Discover, não, eles não tm neres, mano. Eles vão tirar ticket. a gente vai ter que entender um pouco, cobrar, provocar, questionar,

**Renato Filippelli:** pedir acesso ao crio,

**Ronaldo Dias:** porque podemos aceitar,

**Renato Filippelli:** então.

**Ronaldo Dias:** mas isso é a opinião do Renan. Mas eh se a gente só delega, não sai tão legal, cara. A gente tem que ficar em cima.

**Renan Santos:** É, eu não sei bem como é que é o Eles nas conversas, cara, eles parecem interessados nas coisas assim, só que na prática o que eles fazem é atender o ticket.

  
  

### **00:41:40**

  

**Renan Santos:** Você tem que mandar um ticket descrevendo exatamente o que você quer que que altem. Eh, mas a normalmente a regra não é de motores,

**Ronaldo Dias:** é de risco.

**Renan Santos:** a regra é de algum outro time e e motores aplica.

**Ronaldo Dias:** Так.

**Renan Santos:** Pode ser risco, tem tem regra que é formalização, eh, lá no começo é crédito, então áreas de risco ali. Acho que varia muito. do que a gente tá levando para política. Nesse caso de renda ainda, Ronaldo, são os outros lá, porque tem aquele de renda, né, que a gente falou que é fora, tem que levar e enfim, pode ter vários outros ali aplicações que a gente usa hoje que talvez seria interessante levar para motores, né?

**Ronaldo Dias:** É, vamos por é que condicionamento de dívidas, por exemplo, não é algo que roda no motor hoje. Eh, não sei se daria para tá lá, tá?

**Renan Santos:** É, depende de ser umação manual também,

**Ronaldo Dias:** Eh,

**Renan Santos:** né? que a gente tava falando disso com o time de crédito para análise manual, por exemplo.

  
  

### **00:42:27**

  

**Ronaldo Dias:** eh, o motor tenta condicionar algumas dívidas de forma automática,

**Renan Santos:** Boa,

**Ronaldo Dias:** mas eh tem casos que a mesa que faz melhor. Então, tem casos é até uns casos de Grayzon. Quando o motor não consegue encontrar um condicionamento que bate ali, ele não rejeita. Às vezes ele dá um grayzone e deriva pra mesa analisada, tá?

**Renan Santos:** isso.

**Ronaldo Dias:** Então,

**Renan Santos:** Mas acho que depende o

**Ronaldo Dias:** às vezes no motor tá só um totalizador ali, alguma coisa assim do total de dívidas condicionadas. Agora, como foi feito para chegar nesse nesse total? Quais critérios que foram usados? Hoje tava do lado da BU, então a gente vai ter que entender se leva para algum outro lugar, como que a gente estrutura isso.

**Renan Santos:** sei quem é a área de risco, se são as mesmas pessoas. Acho que não, né,

**Ronaldo Dias:** Não,

**Renan Santos:** daqui de de alto.

**Ronaldo Dias:** não é o AV1.

**Renan Santos:** Eh, mas eu eu levaria para essas pessoas, né, porque a gente teve esse problema com motores da gente querer entender a regra, passar a regra para eles e na prática a gente também não é dono dessas regras.

  
  

### **00:43:19**

  

**Ronaldo Dias:** Exato.

**Renan Santos:** Quem deveria ser dono são essas áreas. Só que, cara, o NIP de motores não é bom e dessas áreas também não é tão próximo assim. Porque tem erro de política que a Bruna e o Fernando pegam do nada assim, porque a gente pegou eh que eles não conseguiram validar, testar, é direto. A gente teve um dinor custom esses dia que não tava validando o nome, nome errado tava passando como aprovado e eles não perceberam. Eu que peguei, não sei nem quando tava. Então, mas deveria ser deles tá quando afetar, quando afeta como afeta a gente de ah, tem le descartado, esse tipo de coisa, aí entra é do nosso interesse nesse sentido, mas acho que a gente deveria direcionar, talvez não se aprofundar, entender a regra, passar. A gente fez isso com motores no começo lá e foi trabalhoso.

**Ronaldo Dias:** É, então tá aqui porque quando a gente for, a gente vai provavelmente redesenhar as políticas e tudo mais, mas lá eles vão falar assim: "Ah, eu preciso do valor das do total de dívidas condicionadas".

  
  

### **00:44:11**

  

**Ronaldo Dias:** A gente talvez vai ter que entender como que isso tá sendo feito hoje. Eles não vão ter esse detalhe. Aí talvez a regra vem do pessoal de políticas, né? Então acho que não dá paraa gente fugir muito de entender um pouquinho em algum nível, tá? Então é isso, gente. Tem minutinhos aqui. Eu compartilhei o material com vocês, mas a ideia era mais dar um overview geral aqui de mais esse topo aqui do funil para vocês saberem o que existe, o que tem. Eh, por exemplo, esse conceito de condicionar dívidas, porque eu comentei, não existe em alta, então para vocês não ser algo totalmente novidade. O restante acho que é bem parecido, tá? Tem diferenciação de taxa pré e taxa pós, né? Eh, Autocut é sempre pré-fixado, até onde eu sei, eh, home tem uma variação, você tem o pós-fixado, que é o mais representativo, e M. em um SH de pré-fixado, eh, tem essa questão de condicionar dívida, a taxa de home é uma taxa menor. Então, pro cliente é interessante em muitos casos, ele trocar uma série de dívidas mais caras que ele tem de outros produtos por um e incorporar isso no home equity.

  
  

### **00:45:14**

  

**Ronaldo Dias:** Então, sei lá, eu tenho um consignado, eu tenho o auto equity, que tem, sei lá, taxa de 3, 4%, é muito mais interessante. Eu boto isso no bolo, no meu home equity, e pagam tudo junto numa taxa de um, quer coisa, sabe? Então, eh,

**Renan Santos:** Ah,

**Ronaldo Dias:** acaba sendo uma mecânica que aumenta bastante a aprovação e pro cliente às vezes é interessante porque ele consegue trocar dívidas mais caras por dívidas mais baratas, tá?

**Renan Santos:** nesse caso ainda a gente tá falando de crédito ainda, né, Ronaldo? ou já tá falando da precificação.

**Ronaldo Dias:** Isso. Eh, de crédito, de crédito.

**Renan Santos:** Bom, seria tipo o equivalente ao comprometimento de renda que a gente fala ali para ter um

**Ronaldo Dias:** É, você acaba liberando comprometimento de rendas,

**Renan Santos:** comprometimento melhor.

**Ronaldo Dias:** se dá um valor maior pra pessoa.

**Renan Santos:** Tem um esquema de dívidas, Renato, na política que a própria política olha as dívidas da pessoa para fazer esse eh cálculo de comprometimento de renda. Eh,

**Renato Filippelli:** Mas,

**Renan Santos:** pricing consome.

**Renato Filippelli:** mas

**Renan Santos:** Pricing consome, mas acho que quem quem calcula o percentual ali é a própria política.

  
  

### **00:46:16**

  

**Renan Santos:** Ele só consome esse percentual.

**Renato Filippelli:** pelo que entendi, tem modalidade diferente. Gente, hoje já tá em price. Isso é isso.

**Ronaldo Dias:** Tudo em price. Tony price,

**Renato Filippelli:** Ah,

**Ronaldo Dias:** mas são parâmetros,

**Renato Filippelli:** tá.

**Ronaldo Dias:** né? A gente tem que configurar esses parâmetros em chamadas.

**Renan Santos:** A gente que fala para Price qual usar isso pra

**Ronaldo Dias:** Exato.

**Renato Filippelli:** É política no caso,

**Renan Santos:** gente solicita

**Ronaldo Dias:** É arquitetura nova,

**Renato Filippelli:** porque hoje hoje boa,

**Ronaldo Dias:** arquitetura antiga é a BU, né?

**Renato Filippelli:** hoje ele tá nos limitadores ali da política, né?

**Ronaldo Dias:** É porque a política de limitadores hoje de home basicamente vai trazer limite de CR, CR total, CR operação, LTV, eh, e acho que score de risco. Eh, em alto é o ASA, em home é o fugiu o nome, não é o asa, é um outro. Fugiu a sigla, mas é outro, não é asa, tá? Mas é a mesma coisa, é o mesmo conceito. Isso vai mudar os os parâmetros, os critérios, mas eh é o mesmo conceito.

  
  

### **00:47:18**

  

**Ronaldo Dias:** O restante é bem parecido, eu acredito, tá, gente? Acho que é mais esses pontos que tem nuances ali na simulação de home por esse tipo de precificação diferente. Eh, precificação não é tipo de indexação. Ah, tem tabela de amortização. Tem a tabela de amortização também. Alto, acho que é sempre Price, né? Em home tem price e tem saque.

**Renato Filippelli:** É, é justamente essa a variação aí. aqui. Eu tô na dúvida se a gente, quem que vai ficar com esse domínio? Se é é transparente ou a gente precisa ter uma jornada que o cliente vai selecionar esses dois, porque quando eu fiz financiamento eu eu escolhi, né?

**Ronaldo Dias:** O cliente escolhe. A gente escolhe se ele quer É saque,

**Renato Filippelli:** Então, ontem que tá na jornada.

**Ronaldo Dias:** price, pré, pós, esse tipo de coisa. O que a gente escolhe?

**Aurelio Saraiva:** Isso, mas isso tá isso,

**Renato Filippelli:** Aí a gente tem que entender.

**Aurelio Saraiva:** mas isso tá em price, tá? Também, ou seja, tá no domínio deles ali, né?

  
  

### **00:48:06**

  

**Aurelio Saraiva:** A calculadora de price que deveria retornar tanto as duas opções na hora de selecionar, tá? E aí teoricamente eh a gente vai persistir essa informação lá na láp, tem que ver se a Láp tem todos os dados, né? Eh, e dali segue diante como se fosse uma proposta, né? Talvez, eh, possa alterar ou mudar alguns parâmetros, né?

**Renato Filippelli:** É, minha dúvida é se a pricing de fato suporta isso pra gente ficar orquestrando, né? Acho que é mais essa mesmo para colocação,

**Ronaldo Dias:** É,

**Renato Filippelli:** mas tô entendendo que sim.

**Ronaldo Dias:** é, hoje ela não tem configuração por produto,

**Renato Filippelli:** Talvez um.

**Ronaldo Dias:** tipo, vai, eu faço uma simulação de home e ela me retorna saque price. Acho que não é bem assim que ela tá. Eh, você fala no momento que você simula que você quer uma simulação price, sim. E aí você vai faz uma outra explanação que você fala que você quer uma saque.

**Aurelio Saraiva:** Isso na verdade é o parâmetro de entrada, né? Assim, na hora que eu vou fazer ali,

  
  

### **00:48:50**

  

**Ronaldo Dias:** Isso

**Aurelio Saraiva:** eu digo qual é o o tipo de amorização, né? É que a gente sempre usou o price com que é o padrão ali, né? Mas é, agora a gente vai começar a usar uma diferença.

**Renato Filippelli:** Acho que a gente nem manda isso, né? Deve ser um

**Aurelio Saraiva:** É,

**Ronaldo Dias:** deve ser o default de alto, deve ser price,

**Aurelio Saraiva:** é que é alto consignado,

**Ronaldo Dias:** porque price é o default porque converte mais,

**Aurelio Saraiva:** é tudo igual.

**Ronaldo Dias:** né? eh, aprova mais gente na Price,

**Renato Filippelli:** meu,

**Ronaldo Dias:** porque a SAC tem uma tendência de ter as primeiras parcelas muito altas por conta que ela ela traz os juros pro começo,

**Renato Filippelli:** é,

**Ronaldo Dias:** então tem um efeito maior de comprometimento de renda.

**Renato Filippelli:** eu nunca vi esse esse campo. Minha minha preocupação tá lá dentro de price um ifzão, entendeu? Não sei se tá via input de entry point. Não, eu não lembro de ter visto aqui na acredit.

**Ronaldo Dias:** Será? Aí você me pegou.

  
  

### **00:49:36**

  

**Aurelio Saraiva:** É, a gente faz um,

**Ronaldo Dias:** Eu acho que tá lá, viu?

**Aurelio Saraiva:** é, a gente faz um double check ali depois, né,

**Ronaldo Dias:** Eh Ja.

**Renato Filippelli:** É, mas eu acho que de qualquer forma vai ter a gente ter que minha, a minha preocupação assim, a gente tá vendo alguns cenários que talvez a gente precise entender se tá em linha do que a gente tá propondo, né? a gente vai ter que fazer um alinhamento com com o pessoal lá, é mais tentar ter esses esses possíveis novidades aí, além de motores, né, que a gente vai ter que dedicar talvez em outras plataformas também,

**Ronaldo Dias:** Ver se eu tenho price nas minhas collections aqui.

**Renato Filippelli:** mas eu consigo dar uma olhada na syn aqui a gente, mas eu não me recordo de ter visto isso aqui na creditos, cara.

**Ronaldo Dias:** amortization strategy eh, price. Provavelmente se eu mandar saque ele muda o a estratégia de amortização.

**Renato Filippelli:** Boa.

**Ronaldo Dias:** Então, existe ah e tem uma treta de seguradora envolve também. Tem auto? Não tem, né? Não tem seguradora obrigatório.

  
  

### **00:50:47**

  

**Ronaldo Dias:** Para financiamento imobiliário, você é obrigado por lei ter seguradura, tá? Eh, são dois seguros, é o MIP E o DFI, um é de morte, o outro é destruição da garantia, alguma coisa do tipo. Se a garantia tá inteira, eu não vou saber exatamente qual que é. Acho que o MIP deve ser de morte.

**Renato Filippelli:** Os dois foram num sentido negativo. Não entendi.

**Ronaldo Dias:** É, um você morreu, cobre a o financiamento, o outro imóvel impludiu, financiamento tá pago também. Então é é outra nuance, mas vem tudo de pricing,

**Renan Santos:** Você comentou

**Ronaldo Dias:** tá? A gente manda com parâmetro vent price

**Renan Santos:** de financiamento aí eu fiquei na dúvida agora a questão do IQ externo, que é o tema que a gente tá em alto lá. Eh, tem isso para home também, se o caso já tá financiado, que imagino que é o mais comum,

**Ronaldo Dias:** tem

**Renan Santos:** você tem que quitar o IQ da pessoa e gerar um novo ali. Aí nesse novo mesmo que a gente tá falando que é o nosso, acredita-se que tem que ter su seguradora.

  
  

### **00:51:45**

  

**Ronaldo Dias:** tem qualquer qualquer homec é obrigado a ter financiamento,

**Renan Santos:** B

**Ronaldo Dias:** é ter seguradora. Eh, e a gente pode ter diferentes seguradoras, tá? E elas vão ter alíquotas que variam.

**Renato Filippelli:** É isso. Eu me recordo em benefícios que a gente precisou fazer garantia estendida,

**Ronaldo Dias:** Seguro

**Renato Filippelli:** não falei em Bernda, né? Fazer eh prestaram mista, desculpa. E graça,

**Ronaldo Dias:** pr

**Renato Filippelli:** da onde eu tirei o não sei. Eh, e a gente fez um um puxadinho em motores que o motor que decide a seguradora. Eh, não sei, usando as novas AP de Price, né? Então eu não sei o quão flexível tá isso do lado de motores/price. um ponto interessante de a gente ver, Зу.

**Ronaldo Dias:** a segur a escolha da seguradora, ela tem que ficar do nosso lado, tá? Não pode estar em motores porque o cliente pode querer trocar a seguradora. Então, ela é uma escolha, tem que ser mandada para do produto para para pricing ali. Obviamente existe uma lista fixa lá, porque em price que fica alíquota e tudo mais, mas a gente tem que ter liberdade de poder escolher dentre as opções disponíveis, tá?

  
  

### **00:53:00**

  

**Renato Filippelli:** E a gestão disso fica onde? De quais seguros?

**Aurelio Saraiva:** Gente, eu vou precisar sair,

**Renato Filippelli:** Pode

**Aurelio Saraiva:** tá?

**Ronaldo Dias:** Opa, beleza. Falou, eh, como se diz, gestão. Como assim?

**Renato Filippelli:** ah sei lá. Também um novo seguro dá para incluir. He.

**Ronaldo Dias:** Ah, surgiu uma nova seguradora. Eh, hoje é um trabalho em conjunto, tanto que foi um trabalhão para fazer isso, tá? Precisa mexer na BU, precisa mexer em pricing, precisa mexer em Lowan, porque o pós originação também precisa saber lidar com essa seguradora nova. Tá? Então tem essa questão da seguradora. Tem um outro um outro ponto de simulação de home que eu não ouvi a gente falar muito em alto, que é em relação à carência. Eh, conceito de carência é claro para todo mundo ou não? A também que eu acho que você veio num mundo diferente. Então,

**Renato Filippelli:** Eu vou dar um exemplo proqueira.

**Ronaldo Dias:** só por garantia.

**Gustavo Akira Uekita:** Não.

**Renato Filippelli:** Eu ninguém falou comigo hoje.

  
  

### **00:53:59**

  

**Renato Filippelli:** Eu tô car, tô brincando.

**Ronaldo Dias:** Tô carente. Então, que que que é a carência, tá? Toda vez que você pega um empréstimo, eu não sei se é todo empréstimo, tá? Eu não sou muito viciado em produtos financeiros aí não, mas toda vez que você pega pelo menos um empréstimo imobiliário aqui, que é o do nosso contexto, né? Eh, você tem 30 dias legais para começar a pagar, só que você pode ter um período adicional, eh, isso é combinado com fundo e tudo mais, que é um limite, né, eh, que você para você começar a pagar. Eh, na média, o que a gente costuma ver a sendo adotado na Creditas é 30 dias legais mais 30 dias de carência ou mais 60 dias de carência. Então a pessoa pode começar a pagar em três meses. É, pro cliente é interessante essa modalidade. O ruim é que não significa que você vai começar a pagar daqui 3 meses, que não tá correndo juros em três meses, tá? Os juros estão correndo. Quando se você começa a pagar daqui três meses, você tá pagando, o seu saldo devedor foi aumentando nesse meio tempo, principalmente você não foi amortizando nada.

  
  

### **00:55:00**

  

**Ronaldo Dias:** E e esse é um parâmetro que é bastante modificado. A gente obviamente na decisão do motor ali, a gente segue um defult, mas ele é bastante manipulado para pela operação ali para vender como critério, ah, vou aumentar aqui, você vai pagar em três meses ou ah, tá dando um valor maior de juros, você puxa para menos. Então ele tem ali uns três jeitos ali que o pessoal acaba manipulando para chegar no ponto ótimo que o cliente gostaria, tá?

**Gustavo Akira Uekita:** Uhum.

**Ronaldo Dias:** E já estouramos o Tom Box,

**Gustavo Akira Uekita:** Entendi.

**Ronaldo Dias:** gente. Mas depois acho que vale dar uma olhada eh um pouco mais aqui como que é o processo de simulação de home. Eu vou ver se eu acho alguma doc de como é o serviço de simulations de home, porque ele encapsula toda a inteligência para falar com price. Pode ser que a gente pega algum insite ali do que a gente precisa mapear também pro de trabalho aqui. Mas do que eu lembrei mais de cara assim, do que eu lembro de diferença, eh, esse grace perod aqui, que é a carência, o tipo de taxa, né, que aqui tá falando variável e deve ter o fixo, eh, estratégia de amortização, pode ser pring eh a questão de seguros, né, seguro MIP DFI, seguradoras e tudo mais, que isso eu não eu não vi. Ah, lembrei, lembrei, não, né? Encontrei aqui, é oh, o asa de home é o,

**Gustavo Akira Uekita:** M.

**Ronaldo Dias:** tá? Que é o tipo de score. E é isso, turma. Fechamos aqui por hoje.

**Renan Santos:** Boa. Valeu,

**Ronaldo Dias:** Valeu,

**Renan Santos:** até a próxima.

**Ronaldo Dias:** galerinha.

**Gustavo Akira Uekita:** Valeu,

**Ronaldo Dias:** Boa sexta aí.

**Gustavo Akira Uekita:** Co?

**Ronaldo Dias:** M.

  
  

### **A transcrição foi encerrada após 00:56:47**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr