# **ð Observações**  

 jul. 21, 2026

## **Jornada de consideração - componentes e skills**

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [~~Luccas Speranzini~~](mailto:luccas.speranzini@creditas.com) [~~Thiago Goncalves~~](mailto:thiago.goncalves@creditas.com) [~~Ricardo Forcano Garcia~~](mailto:ricardo.forcano@creditas.com)

Anexos [Jornada de consideração - componentes e skills](https://calendar.google.com/calendar/event?eid=M2JvZDkzMTZlZ2ZoY2U3MXBsbWdxdGxnM2sgbWFyY29zLm1hc3VjaGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?usp=drive_web&tab=t.2xypn5gfhjfz) 

  
  

### **Resumo**

Discussão de arquitetura com definição do motor de agentes e alinhamento de estratégias para precificação técnica.  
  
**Contexto e proposta arquitetural**  
Grupo validou a criação de nova camada de agentes reaproveitando componentes existentes. Decisão estratégica prioriza desenho completo para mitigar riscos técnicos futuros.  
  
**Fluxo e motores técnicos**  
Estratégia foca na coleta progressiva de dados para refinamento contínuo da oferta. Integração de times de dados e crédito é essencial para o desenvolvimento.  
  
**Limitações e jornada cliente**  
Mudanças de produto exigem reinício da jornada com reaproveitamento de dados validados. Equipe prioriza integridade das políticas de risco sobre flexibilidade extrema na esteira.

  
  

### **Próximas etapas**

  - \[O grupo\] Mapear componentes: Mapear quais recursos atuais podem ser reaproveitados e quais precisam ser desenvolvidos do zero.
  - \[O grupo\] Criar política progressiva: Desenhar uma nova política de análise de crédito que aceite poucos dados iniciais e refine os limitadores ao longo da jornada.
  - \[O grupo\] Definir dados mínimos: Identificar quais variáveis de entrada mais impactam os resultados para estabelecer o conjunto mínimo de dados.
  - \[O grupo\] Envolver modelagem crédito: Colaborar com as equipes de modelagem de crédito e Data Science para modelar os limitadores financeiros.
  - \[O grupo\] Avaliar risco divergência: Analisar os potenciais riscos de divergência entre a taxa prometida inicialmente e a oferta final ao cliente.
  - \[O grupo\] Desenvolver motor limitadores: Construir um novo mecanismo de dados capaz de determinar os valores limitadores para a jornada de consideração.
  - \[Analu\] Definir ownership motor: Estabelecer a responsabilidade sobre o motor de simulação dentro do domínio de crédito e precificação.
  - \[Marcos Masuchi\] Agendar Reunião Equipe: Organizar sessão de alinhamento com Lu, Caio e André. Apresentar contexto do projeto, fluxos de jornada e detalhes do motor de simulação.
  - \[Marcos Masuchi\] Reparar Protótipo: Identificar causas do erro de carregamento no sistema navegável. Restaurar o acesso aos arquivos e funcionalidades do ambiente de design.
  - \[Marcos Masuchi\] Gravar Demonstração: Produzir vídeo explicativo das funcionalidades. Enviar o material para os participantes do encontro.
  - \[Aurelio Saraiva\] Testar Execução: Rodar o projeto como artefato no Cloud. Comunicar os resultados obtidos para o time.

  
  

### **Detalhes**

  - **Arquitetura e Escopo do Motor de Otimização**: Aurelio Saraiva manifestou preocupação com a tendência de subestimar o problema e de buscar soluções superficiais em vez de resolver a arquitetura do componente de otimização ("optim") ([00:01:48](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.80rgomxbj0wo)). Foi enfatizado que, embora a execução do projeto possa ser faseada ao longo de seis meses, o desenho da solução completa precisa ser definido agora para evitar riscos contratuais e regulatórios futuros, em vez de criar soluções temporárias ("puxadinhos") que precisarão ser refeitas ([00:02:53](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.wr94dpdn8dto)).
  - **Contexto e Objetivos da Reunião**: Marcos Masuchi iniciou a discussão propondo a evolução da arquitetura do modelo de agentes e do componente de simulação, temas combinados na última reunião, além de apresentar um protótipo navegável para tangibilizar as discussões ([00:03:43](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.pjv924d5l6pd)).
  - **Definição da Proposta de Arquitetura**: Após a análise dos três cenários propostos por Ricardo, o grupo descartou a opção de modificar a jornada de originação existente e a opção de criar tudo do zero, pois desperdiçaria componentes reaproveitáveis ([00:06:23](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.ojnuqmdluk7k)). A decisão consensual foi seguir a terceira opção: construir uma nova camada de agentes do zero e reutilizar, sempre que possível, os componentes existentes, criando novos apenas quando necessário ([00:12:10](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.pfm2ea4ct68k)).
  - **Funcionamento do Motor de Crédito e Precificação**: Aurelio Saraiva explicou que o processo atual utiliza uma política de análise de crédito que gera "limitadores" (taxas de juros, valores máximos, parcelas), os quais são então processados por um motor determinístico de precificação (calculadora de price), onde o cliente pode ajustar as opções dentro dos parâmetros permitidos ([00:13:18](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.656oo1hjuyg0)).
  - **Estratégia de Coleta Progressiva de Dados**: Para a nova jornada de agentes, Aurelio Saraiva propôs uma política de análise de crédito flexível que solicita dados gradualmente, em vez de exigir 15 a 20 campos de uma só vez ([00:15:07](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.wp571zyb8ff0)). A cada nova informação fornecida, o sistema recalcula os limitadores e atualiza a calculadora de precificação, mantendo um ciclo contínuo de refinamento da oferta ([00:16:58](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.k3qac5menzx1)).
  - **Envolvimento das Equipes de Dados e Crédito**: Aurelio Saraiva pontuou a necessidade de envolver os times de Ciência de Dados e Crédito para a construção de um motor capaz de calcular os limitadores com base em entradas de dados variáveis ([00:18:42](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.dekl3qjxhbwo)). Ficou acordado que Ana Lu, Caio, André e Thiago Gonçalves devem ser integrados ao projeto, sendo que o domínio de precificação e crédito está sob responsabilidade de Ana Lu ([00:19:55](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.z6t905fvqucx)) ([00:22:44](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.8qbdo6ne1vwd)).
  - **Estado da API de Simulação**: O grupo discutiu a especificação do contrato da API de simulação e concluiu ser prematuro definir um contrato rígido no momento. O entendimento é que a equipe precisa primeiro compreender a lógica da etapa anterior de consideração, dado que os motores atuais estão estritamente vinculados aos produtos ([00:23:32](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.dmm55wbgb6xe)).
  - **Fluxo de Transição entre Consideração e Originação**: Sobre a transição ("hand-off") entre a etapa de consideração e a de originação, Aurelio Saraiva esclareceu que a esteira atual de originação já suporta edições de informações, como alteração de renda ou garantias, sem a necessidade de retornar à etapa de consideração ([00:27:14](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.735d5gi3nptd)) ([00:29:22](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.sjfoe4stmcf5)).
  - **Cenários de Mudança de Produto**: Em casos onde o cliente deseja mudar de produto (por exemplo, de "auto equity" para consignado), a equipe concordou que não é viável adaptar a esteira para essa flexibilidade extrema, pois as políticas de risco são distintas ([00:31:05](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.qegizy1ugf6a)). Nesses casos, o fluxo ideal é o cliente abandonar a jornada atual e iniciar uma nova, sendo possível apenas reaproveitar dados já validados, como documentos e biometria, para facilitar a nova entrada ([00:32:23](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.ftvba4bxgvfu)) ([00:34:00](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.pqqoaxn9ur04)).
  - **Gestão de Leads e Retenção de Dados**: Marcos Masuchi e Aurelio Saraiva discutiram o comportamento de clientes que retornam após longos períodos (como um ano) ([00:38:04](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.u5otdnxp2z5r)). Aurelio Saraiva explicou que propostas muito antigas são descartadas, mas que o sistema pode tentar identificar o cliente via CPF para evitar uma jornada totalmente nova, reutilizando dados validados quando possível, embora uma nova proposta precise ser criada para não distorcer as métricas de tempo de fechamento ("lead time") ([00:39:05](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.63blhkth8nrl)) ([00:43:23](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.4mfnh7s7wq5v)).
  - **Desafios Técnicos do Protótipo Navegável**: Surgiu uma dificuldade técnica na visualização do protótipo compartilhado por Marcos Masuchi. Aurelio Saraiva e Eduardo Maçan relataram problemas ao abrir o arquivo HTML fora do ambiente de trabalho original ([00:47:23](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.9wndgn127t83)). Marcos Masuchi esclareceu que, para a experiência completa com IA (que permite a interação livre), o arquivo deve ser carregado dentro do ambiente de Cloud como um "Lively Artifact"; caso contrário, o sistema ativa um roteiro padrão limitado por palavras-chave ([00:51:38](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.84nh191oaavd)).
  - **Próximos Passos e Encerramento**: A equipe definiu como encaminhamento a realização de uma nova reunião incluindo Ana Lu, Caio e André para apresentar o contexto, a arquitetura desenhada e o protótipo. Marcos Masuchi comprometeu-se a investigar o problema técnico do protótipo e, se necessário, gravar um vídeo demonstrativo para os participantes ([00:53:28](https://docs.google.com/document/d/1Q4cVTySQt6TRG0Iy55sr-fHOWD5zD_MU8yQd3PeTHIg/edit?ouid=108913238464406425154#heading=h.u5cue3xmk5ac)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=HDtS26v7LI48c2tVy0kpDxIPOAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 21, 2026

## **Jornada de consideração - componentes e skills - Transcrição**

### **00:01:48**

  

**Aurelio Saraiva:** E maçã,

**Eduardo Maçan:** Bom

**Aurelio Saraiva:** onde

**Eduardo Maçan:** dia.

**Aurelio Saraiva:** é?

**Eduardo Maçan:** Mas o que puxa,

**Aurelio Saraiva:** Como ver que a gente tinha ali o de hoje. É,

**Eduardo Maçan:** tem uma calibração,

**Aurelio Saraiva:** é,

**Eduardo Maçan:** tem umas

**Aurelio Saraiva:** é uma bola treta ali do optim

**Eduardo Maçan:** outras.

**Aurelio Saraiva:** de arquitetura de optim.

**Eduardo Maçan:** Hum. Pois é, cara. que lá para mim vai ter que ser colocado num lugar separado do de persons, não. A gente talvez tem que fazer uma referência quando a gente conhece a pessoa. Agora, se a gente precisa desse optim para momentos fora do do da jornada de originação, não vai dar para colocar em

**Aurelio Saraiva:** Não, não é fora de perto mesmo, né?

**Eduardo Maçan:** perso.

**Aurelio Saraiva:** Mas o ponto é que eh o pessoal tá subestimando o problema, sabe? Tipo, eles querem resolver o problema de marketing, mas não querem resolver o problema de optim, sabe?

**Eduardo Maçan:** Ah, bom.

**Aurelio Saraiva:** Eh, só que aí,

**Eduardo Maçan:** Localização do escopo,

**Aurelio Saraiva:** cara, preciso que resolva o problema.

  
  

### **00:02:53**

  

**Eduardo Maçan:** né?

**Aurelio Saraiva:** Eu preciso que faça o trabalho completo. Eu falei falei pro Thiago isso. O tá tá com tá com o escopo do Thiago. toda a parte de no communication, cara, tá com ele aí, tipo, ele já queria fazer a solução completa, né? Mas assim, o time tá querendo fazer um puxadinho,

**Eduardo Maçan:** Ja.

**Aurelio Saraiva:** né? Eu falei, cara, não vai aí f, ah, tem risco regulatório, eh, regulatório não, né? Ter risco de contrato com a parceiros. Falei: "Cara, o risco sempre teve assim, se a gente vai fazer um puxadinho agora, daqui a se meses, a gente vai correr o risco de novo, né?

**Eduardo Maçan:** A menos que esse puxadinho seja um primeiro passo da solução definitiva,

**Aurelio Saraiva:** Eh,

**Eduardo Maçan:** né? Porque tipo,

**Aurelio Saraiva:** sim, mas é que tá. É isso. Foi foi o que eu falei para eles,

**Eduardo Maçan:** pode

**Aurelio Saraiva:** assim, sabe? Eu não preciso executar tudo agora, mas a solução ela precisa estar desenhada de forma completa.

  
  

### **00:03:43**

  

**Eduardo Maçan:** é

**Marcos Masuchi:** Bom dia,

**Aurelio Saraiva:** Tipo,

**Marcos Masuchi:** pessoal.

**Aurelio Saraiva:** se eu vou levar seis meses para executar, aí é outra história, né?

**Eduardo Maçan:** aí, Mazuk,

**Marcos Masuchi:** E aí, tudo bem?

**Eduardo Maçan:** bom dia.

**Marcos Masuchi:** Bom dia. Desculpa aí o atraso, cara. Tava mandando uma mensagem aqui.

**Eduardo Maçan:** Não tava de férias.

**Marcos Masuchi:** Eu tava, tirei 15 a 20,

**Aurelio Saraiva:** О.

**Marcos Masuchi:** cco dias só. E aí eu vou trabalhar hoje, amanhã e aí eu fico de novo de 23 a 27.

**Eduardo Maçan:** Ah, tá. F. pegou duas

**Marcos Masuchi:** Dois picadinhos aí, famosos dois picadinhos. Eh, bom, vamos.

**Eduardo Maçan:** picadinhas.

**Marcos Masuchi:** Eu eu agendei pra gente bater um papo e no fundo evoluir um pouco mais na proposta da aquilo que a gente combinou na última reunião, né? A gente combinou acho que duas coisas principais. Uma era evoluir na arquitetura, que tinha relação com, né, os dois pontos que o Ricardo falou, que era o componente de simulação e ao mesmo tempo como seria essa, como seria esse modelo de agentes.

  
  

### **00:04:36**

  

**Marcos Masuchi:** Eh, e ao mesmo tempo ele a gente combinou ali de montar um protótipo navegável. Aí o protótipo navegável eu mandei para vocês ontem lá no canal. Aurélio conseguiu conseguiu olhar ali. Se vocês quiserem no finalzinho da reunião a gente dá uma passada nele para, enfim, para tangibilizar um pouco melhor. Eu achei eu achei bacana ter montado aquilo. E aí eu li com atenção o material que o Ricardo montou, eh, que já tem, acho que bastante bastante alguns elementos, né, da discussão que a gente vai fazer aqui ou até uma própria continuidade do que ele do que a gente falou na última reunião, tá? Então acho que o plano é esse. Vou botar para gravar. Já acho que já tá gravando aqui, né, pelo Gl.

**Aurelio Saraiva:** Ah,

**Marcos Masuchi:** Mas eu vou colocar o granola,

**Aurelio Saraiva:** tá gravando.

**Marcos Masuchi:** colocar o granola para gravar também.

**Eduardo Maçan:** É, tá só o texto, né? gravando o

**Marcos Masuchi:** Isso não.

**Aurelio Saraiva:** Ah, mas é vídeo hoje em dia é inútil.

**Eduardo Maçan:** vídeo.

**Aurelio Saraiva:** Ninguém vê vídeo,

  
  

### **00:05:29**

  

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** gente. Vídeo é assíncro.

**Marcos Masuchi:** Que que vocês, como,

**Aurelio Saraiva:** É.

**Marcos Masuchi:** como que vocês querem fazer, Aurélio? Que que você, que que você prefere? A gente fazer um, um debate em cima do que, do que o Ricardo produziu? Vocês produziram alguma coisa? Refletiram?

**Eduardo Maçan:** Não, eu não não produzi nada recentemente. O o estou tentando achar qual que foi esse em que canal que foi que Ah,

**Marcos Masuchi:** Jornada de consideração chama Ла.

**Eduardo Maçan:** tá no canal próprio. Pera aí,

**Marcos Masuchi:** Você

**Eduardo Maçan:** mas mas vamos vamos seguindo enquanto eu me localizo aqui.

**Marcos Masuchi:** conseguiu ler o texto, Aurélio?

**Aurelio Saraiva:** do Ricardo. Não, eu li só eu veio só o seu material

**Marcos Masuchi:** Vocês querem, vocês querem ter um uns 5 minutinhos para 10 minutinhos para vocês lerem o do Ricardo?

**Aurelio Saraiva:** aqui.

**Marcos Masuchi:** Eu acho que tá bem legal assim. Ele dá uma explorada boa no que seria o motor deação. Por que por que os ele dá três cenários possíveis ali, querem 10 minutinhos para ler?

  
  

### **00:06:23**

  

**Marcos Masuchi:** Eu acho que vai ser bom.

**Eduardo Maçan:** Ah, tá.

**Aurelio Saraiva:** Pode ser.

**Eduardo Maçan:** Achei agora.

**Aurelio Saraiva:** Eu vou dar uma liinha aqui.

**Marcos Masuchi:** Boa. Tá bom.

**Eduardo Maçan:** Amen.

**Aurelio Saraiva:** Ó, eu já já li aqui,

**Eduardo Maçan:** É, tô no na última

**Aurelio Saraiva:** tá?

**Eduardo Maçan:** página, tá? Só passei rápido, não entendi muito bem qual que era a diferença da da opção dois e da três, que é basicamente eu acho que a a considerava o as regras de de políticas

**Marcos Masuchi:** Isso. Política é exatamente isso.

**Eduardo Maçan:** atuais e separadas, né?

**Marcos Masuchi:** É

**Eduardo Maçan:** ao invés delas construídas do

**Aurelio Saraiva:** É, é assim,

**Eduardo Maçan:** zero.

**Aurelio Saraiva:** na verdade. Então,

**Marcos Masuchi:** isso.

**Aurelio Saraiva:** o ponto é a primeira eh a a primeira a primeira opção que ele

**Eduardo Maçan:** Já

**Aurelio Saraiva:** deve ali, tá?

**Eduardo Maçan:** tem

**Aurelio Saraiva:** É a opção que eu vinha eh defendendo não fazer em todas as conversas que a gente teve de Muffle. Ou seja,

**Marcos Masuchi:** Qual opção?

  
  

### **00:11:36**

  

**Marcos Masuchi:** Qual opção?

**Aurelio Saraiva:** a opção sabe,

**Marcos Masuchi:** A um.

**Eduardo Maçan:** de modificar jornada de originação,

**Marcos Masuchi:** Isso.

**Aurelio Saraiva:** a opção? Ou seja,

**Eduardo Maçan:** mas

**Marcos Masuchi:** A um.

**Aurelio Saraiva:** eu vou tentar flexibilizar o máximo negócio e até fazer não,

**Eduardo Maçan:** é

**Marcos Masuchi:** Tá resolvido isso.

**Aurelio Saraiva:** não, assim,

**Marcos Masuchi:** Não vai rolar.

**Aurelio Saraiva:** vai dar errado isso aqui, tá? A opção dois,

**Eduardo Maçan:** essa eu acho queou

**Aurelio Saraiva:** criar tudo do zero, tá? Eh, para mim não faz sentido gratulo do zero. Por quê? Porque a gente tem coisas que a gente consegue reaproveitar, sabe? Se a gente precisar de de componente, a gente tem, tá? Não é que eu eu tenho que flexibilizar tudo. Tem componente que eu não preciso nem mexer, eu só uso, né? Sh. Então assim, a opção dois para mim é ruim, né? Eh, a melhor opção para mim é a três aí, ou seja, né?

  
  

### **00:12:10**

  

**Aurelio Saraiva:** Eu vou construir toda a camada de agente que é zero, né? E vou e vou tentar reaproveitar o máximo de componente. Não significa que eu tenha que eh forçadamente fazer com que os componentes se adaptem à à jornada gênica, né? Eu vou tentar ao máximo usar eles, mas se não der certo eu vou criar um componente novo,

**Eduardo Maçan:** É, e aí acho que a essa questão da das políticas,

**Aurelio Saraiva:** né?

**Eduardo Maçan:** né, de precificação e tal, eu não tô muito certo do quanto a gente é claro, a gente vai precisar olhar e entender e fazer isso que o Aurel tá dizendo, né? O que der para aproveitar, a gente aproveita. Mas eu acho que a gente vai precisar mergulhar nelas, né, Aurélio? E o quanto elas estão enterradas dentro de algum lugar que não permitiriam a gente aproveitar.

**Aurelio Saraiva:** Não, essa essa parte essa parte é reutilizável, tá? Assim, quando a gente chama o motor de eh assim,

**Eduardo Maçan:** Eh,

**Aurelio Saraiva:** é que tem dois momentos, tá? Um momento a gente chama uma política que a gente chama de análise de crédito, tá? E essa política da crédito, a gente passa hoje na estrutura, 10, 20 campos lá e a política calcula os limitadores daquela proposta, tá?

  
  

### **00:13:18**

  

**Aurelio Saraiva:** Ele vai analisar se eu posso emprestar para aquele cliente, qual que é a taxa de juro, qual que é o valor máximo, quanto que vale o veículo da pessoa versus quanto que a pessoa quer de pegar, qual que é o o a margem que eu consigo pegar de veículo, né? Então ele vai me trazer uma série de informações. Isso aí, isso aí é uma política, tá? Eh, e isso devolve pra gente limitadores. Esses limitadores são a taxa de juros, tá? E valor máximo, parcelas e tudo mais, tá? Eh, quando eu tenho esse esses valores, esses componentes básicos aí, né, de formação, eu vou paraa calculadora de price, tá? Eu pego esses valores, coloco em price. Price é um motor determinístico, tá? Então, eu pego isso aí, eu brinco ali com parcelas. Ah, eu quero botar 10 parcelas, 20 parcelas, 30 parcelas dentro dos limites estabelecidos pela etapa anterior, tá? E isso aí é flexível para qualquer produto, tá? Eh, o que que a gente precisaria aqui, tá?

  
  

### **00:14:16**

  

**Aurelio Saraiva:** Eh,

**Marcos Masuchi:** Aurélio,

**Aurelio Saraiva:** criar uma nova política.

**Marcos Masuchi:** desculpa. Você pode só repetir essa última parte que eu não entendi muito bem essa do que você

**Aurelio Saraiva:** Qual? Motor de price,

**Marcos Masuchi:** tá isso.

**Aurelio Saraiva:** isso. O motor, o motor de price, ele é totalmente determinístico,

**Marcos Masuchi:** Certo.

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** Você coloca uma política ali,

**Aurelio Saraiva:** Eh, isso,

**Marcos Masuchi:** vem o input,

**Aurelio Saraiva:** a política rodou antes, tá? A política rodou antes e ela devolveu os limitadores,

**Marcos Masuchi:** tá?

**Aurelio Saraiva:** tá? Ela vai me dizer o seguinte: "Olha, eh, o máximo que eu consigo comprometer da renda desse cliente é R$ 2.000. O limite máximo que eu consigo emprestar para esse cliente é R$ 50.000. A taxa de juro máxima, a a taxa de juro, eh, liberada por risco desse cliente é de tanto, tá? ele vai trazer os limitadores ali assim que vão determinar qual que é eh com base nisso eu coloco esse dados na calculadora de price e na calculadora de price o cliente consegue brincar, né?

  
  

### **00:15:07**

  

**Aurelio Saraiva:** Consegue brincar. Ah, eu quero pagar em 10 vezes, 12 vezes, 30 vezes. Ah, eu quero pegar só 10.000, quero pegar 50.000, né? E eu posso brincar dentro desse desses parâmetros aí que o limitador me trouxe, tá?

**Marcos Masuchi:** Beleza,

**Aurelio Saraiva:** Tá claro aqui?

**Marcos Masuchi:** tá claro.

**Aurelio Saraiva:** Tá?

**Eduardo Maçan:** E qual que é

**Aurelio Saraiva:** E aí, eh, quando a gente tá falando do agêntico aqui, tá, que a gente tem que refazer aqui, tá? Eh,

**Marcos Masuchi:** Valeu,

**Aurelio Saraiva:** significa que a gente tem que criar uma nova política de análise de crédito, tá? Não, eu não mexo na que tem hoje, tá? Eu cria uma nova dentro do motor de política, tá? E ali é só que eu eh em vez de eu pedir 10, 15, 20 campos, né, eu preciso construir uma política que ela seja maleável, né, que eu vou receber agora eu só tenho dois dados da pessoa, agora eu tenho três, agora eu tenho quatro, né?

  
  

### **00:15:54**

  

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** E assim eu vou incrementando,

**Marcos Masuchi:** Progressiva, né?

**Aurelio Saraiva:** né, e tudo mais, né? E e toda vez essa política ela vai devolver limitadores, tá? E esse limitador é o que eu vou usar para price para ficar brincando com as propostas do cliente, tá? Então, eh, teoricamente essas du eh essa parte para mim ocorre do negócio, tá? Eh, e elas a gente consegue reaproveitar, tá? Não é um problema a gente reaproveitar elas.

**Eduardo Maçan:** É, você vai precisar fazer uma análise ali de tipo um principal componente de análises, alguma coisa assim,

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** para ver quais desses dessas variáveis de entrada são as que mais determinam o modificam o resultado de saída, né, pra gente poder cortar, colocar as mínimas nesse que a gente precisa para manter uma coerência na resposta, porque aí é um ponto de de risco que ele colocou lá, né, que é a a o momento da conversão. a gente prometeu o X% para ele. De repente, na hora que a gente pede os documentos, vê que é um Y que é pior, né?

  
  

### **00:16:58**

  

**Eduardo Maçan:** Eh, a,

**Aurelio Saraiva:** Uhum.

**Eduardo Maçan:** acho que é o momento de risco ali da divergência,

**Aurelio Saraiva:** Sim. Não, mas é isso aí. Mas é um trabalho último de modelagem de de crédito, né? Então,

**Eduardo Maçan:** né?

**Aurelio Saraiva:** o time de modelagem de crédito consegue analisar. Olha, eu preciso que você me dê uma taxa de juros aqui, eh, com a menor quantidade de informação possível, né?

**Marcos Masuchi:** Boa.

**Eduardo Maçan:** E na verdade variável, né? Porque assim, ao longo da conversa a gente pode ir solicitando mais dados e rodando de novo essa

**Aurelio Saraiva:** Isso, isso.

**Eduardo Maçan:** política.

**Aurelio Saraiva:** A cada vez que a gente vai pegando dados,

**Marcos Masuchi:** Eh,

**Aurelio Saraiva:** a gente basta política de análise crédito novamente, ela devolve novos limitadores e volta para price. É assim, é uma é um loop, tá, de informação.

**Eduardo Maçan:** A gente vai afunilando isso até que eventualmente, se a gente tiver todos os dados,

**Aurelio Saraiva:** Sim,

**Eduardo Maçan:** a gente tem a política verdadeira pronta para rodar e a divergência zero entre a fase de consideração e

  
  

### **00:17:50**

  

**Aurelio Saraiva:** sim.

**Eduardo Maçan:** a

**Aurelio Saraiva:** É porque vai chegar em algum momento que eu vou ter talvez todos os dados do cliente, tá? E aí quando eu chegar nesse momento eu vou rodar a política a política final.

**Eduardo Maçan:** Uhum. É.

**Aurelio Saraiva:** Eu não vou mais rodar a política de consideração,

**Eduardo Maçan:** Boa noite,

**Aurelio Saraiva:** né? Aí, a política final. Eu posso confiar no na taxa de

**Eduardo Maçan:** Então, na assim, do jeito mais burro possível, se a gente tiver 14 variáveis ali,

**Aurelio Saraiva:** juros.

**Eduardo Maçan:** a gente precisaria ter 14 políticas, aliás, não, até mais, né? Porque a gente pode não tem isso na em ordem. A gente pode ter a informação um, informação três, informação dois e informação cinco.

**Aurelio Saraiva:** Uhum. Sim,

**Eduardo Maçan:** E isso daria níveis de confiança e rodariam modelos diferentes, né?

**Aurelio Saraiva:** sim. Mas hoje essa parte também de essa parte de motores, tá, que devolve os limitadores, eh isso aí é um modelo de DS também, tá? Então a gente precisaria envolver o time de DS, tá?

  
  

### **00:18:42**

  

**Aurelio Saraiva:** Eh, eles têm lá o modelo que eles colocam imputam um dezenas de valores, tá? E eles conseguem calcular os limitadores ali também,

**Eduardo Maçan:** Mm.

**Aurelio Saraiva:** tá? Então assim, não é só uma não é só uma questão de política, existe um motor, né, de data science, tá, que determina a os valores. Então tem que ter que construir o motor de data sine também, tá? para essa ideia de de jornada de consideração.

**Marcos Masuchi:** Boa. Ó, tô solarizando aqui os produtos que a gente que a gente falou até agora.

**Aurelio Saraiva:** Так.

**Marcos Masuchi:** eh eh mapear o que pode ser reaproveitado versus o que precisa ser novo. Então esse é um dos pontos que a gente falou aqui, desenhar a nova política de análise progressiva, que aceite os poucos dados e vai refinando os limitadores ao longo da jornada. Identificar quais variáveis de entrada mais muda o resultado para definir o conjunto mínimo de dados. Envolver o time de modelagem de crédito DS para modelar os limitadores. Ah, avaliar esse risco de divergência entre taxa prometida e conver e final. e entendicir um novo motor que determina os valores limitadores para essa jornada.

  
  

### **00:19:55**

  

**Marcos Masuchi:** Foi o que a gente falou até agora. E no documento do Ricardo tinha alguns pontos de tudo lá também. Não sei se vocês querem discutir um pouco mais ainda pra gente listar mais coisas nós ou querem já dar uma olhada nos tous que o Ricardo colocou lá. Querem mergulhar no nos toudus que ele colocou no final? Tinha uns actionais.

**Aurelio Saraiva:** Pode ser.

**Marcos Masuchi:** Ó, o primeiro que ele col definiu o ownership do motor de simulação no domínio de crédito pricing com consideração como o primeiro

**Aurelio Saraiva:** Não, beleza.

**Marcos Masuchi:** consumidor.

**Aurelio Saraiva:** Esse aqui sim. Tá aqui nesse ponto, tá? Eh, eh, um ponto de detalhe, a gente tem só que envolver na lua aqui, tá? Esse é um domínio dela,

**Marcos Masuchi:** Perfeito.

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** Então,

**Aurelio Saraiva:** E eu acho que a gente não colocou,

**Marcos Masuchi:** é na lua aqui.

**Aurelio Saraiva:** a gente colocou muito pouco a na Lua e algumas conversas,

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** Beleza? Então isso crédit pring é dela, ela quem vai, porque no fundo a gente vai ter que a gente vai ter que fazer uma um ajuste nesse motor para poder comportar essa esse essa dinâmica nova de informações, né, Aurélio?

  
  

### **00:21:02**

  

**Marcos Masuchi:** Esse é o ponto aqui. Ponto

**Eduardo Maçan:** Talvez não só um ajuste, né?

**Aurelio Saraiva:** Sim,

**Eduardo Maçan:** Porque eles tem um modelo novo de data science ser construído aí,

**Marcos Masuchi:** aqui.

**Eduardo Maçan:** pelo que eu entendi,

**Aurelio Saraiva:** sim, sim. Provavelmente que tem outro modelo data se constel,

**Eduardo Maçan:** né?

**Aurelio Saraiva:** tá? Isso leva alguns meses para ficar pronto, tá? Então a gente precisa, porque é o modelo, precisa ter treinado, uma série de coisas envolvidas aí,

**Marcos Masuchi:** Sim, mas aí o motor de simulação ele é diferente do do de data science,

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** é certo? ou ou o modelo de data science tá como se tivesse dentro do motor de

**Aurelio Saraiva:** Eh, é como se fosse um, é que assim, o motor de data sigan,

**Marcos Masuchi:** simulação.

**Aurelio Saraiva:** ele vai dizer os limitadores, tá? Ele vai ajudar para determinar os limitadores, qual que é a taxa de juro, qual que é as informações, tá? Depois que eu tenho esses limitadores, eu vou para API de pro serviço de price. O serviço de price é que dá as simulações.

  
  

### **00:21:48**

  

**Aurelio Saraiva:** Olha, em R$ 12 vezes R$ 200, né? E a taxa de juro é essa,

**Marcos Masuchi:** Tá.

**Aurelio Saraiva:** né? E dá todas as reformações. Primeiro pagamento tal data. O motor de pr ele dá as simulações, tá? Mas o motor de price ele só consegue dar simulações se ele tiver o o componente correto para poder

**Eduardo Maçan:** Так.

**Aurelio Saraiva:** calcular, tá?

**Marcos Masuchi:** Dá.

**Aurelio Saraiva:** Ele é uma calculadora. Assim, eu coloco input, ele devolve esse devolve devolve cálculo, tá?

**Marcos Masuchi:** Tá bom.

**Aurelio Saraiva:** Então esse daí a gente precisa muito, provavelmente para esse a gente teve que mexer quase nada, tá? O que a gente vai ter que mexer é muito mais na parte de do do análise de crédito mesmo, que é o que vai determinar os limitadores, tá? E aí vai envolver política e eu data science.

**Marcos Masuchi:** Tá, então é o time basicamente falar nome das pessoas aqui, é o time do André e o Caio,

**Aurelio Saraiva:** Tipo do André Caio que

**Marcos Masuchi:** certo?

  
  

### **00:22:44**

  

**Eduardo Maçan:** André Baleus

**Aurelio Saraiva:** Caio

**Marcos Masuchi:** E na Lu, né? Além da na Lu

**Aurelio Saraiva:** Anal

**Marcos Masuchi:** obviamente

**Aurelio Saraiva:** na eh coloca o Thiago, cara. Coloca o Thiago na parte de data signs. Eu não sei se quem exatamente lá no time data sign que a gente deveria estar envolvendo, tá?

**Marcos Masuchi:** o Thigo Gonçalves, mas Data Science não é do Caio, não. Acho que a gente cola. Vamos colocar os dois aqui. Acho que é importante, mas só

**Aurelio Saraiva:** Eh,

**Marcos Masuchi:** para Eu acho que tá

**Aurelio Saraiva:** então eu ten eu tenho dúvida se deita s tá embaixo de de data ou se tá fora de data.

**Marcos Masuchi:** fora, cara. Tá com o Caio.

**Eduardo Maçan:** Deita

**Aurelio Saraiva:** Tá, que eu lembro que uma época,

**Marcos Masuchi:** Isso,

**Aurelio Saraiva:** tinha uma época que tava com Rômulo também, mas Ah,

**Marcos Masuchi:** isso. É, é o Caio aqui.

**Aurelio Saraiva:** então tá,

**Marcos Masuchi:** É, é na Lu e Caio. Anal, Caio e André.

**Aurelio Saraiva:** então

  
  

### **00:23:32**

  

**Marcos Masuchi:** Tá beleza? Então esse primeiro ponto é isso. Ah, aí o segundo ponto é especificar contrato da P de simulação, perfil, simulações, multiproduto.

**Aurelio Saraiva:** é,

**Marcos Masuchi:** Parece bem específico isso,

**Aurelio Saraiva:** é, sim, dá para especificar,

**Marcos Masuchi:** né?

**Aurelio Saraiva:** mas eh eu acho Acho que eh ainda é um pouco prematuro saber, a gente precisa entender um pouquinho mais como vai funcionar a parte de simulação da etapa anterior, né? O que que vai ser possível pra gente eh tentar prever a IPI aí, tá? A gente pode fazer algum com as coisas, o Rascuim, tá? Mas eh a gente não consegue determinar um contrato claro enquanto a gente não tiver clara a primeira etapa,

**Marcos Masuchi:** Sim, sim,

**Eduardo Maçan:** É, principalmente na parte do multiproduto,

**Marcos Masuchi:** sim.

**Aurelio Saraiva:** né?

**Eduardo Maçan:** que eu acho que é uma novidade pra gente. A gente não tem nada, até onde eu sei, que levaria em conta mais de um produto

**Aurelio Saraiva:** Nada.

**Eduardo Maçan:** simultaneamente.

**Aurelio Saraiva:** No nosso motores de são puramente amarrado também a produto.

**Eduardo Maçan:** Talvez a gente tenha que fazer alguma coisa do tipo a gente nessa camada intermediária chamar mais de uma simulação

  
  

### **00:24:35**

  

**Marcos Masuchi:** Sim, sim.

**Eduardo Maçan:** e

**Marcos Masuchi:** Boa. Eh, mapear fonte de atual de parâmetros de política, taxas de pré-aprovação e definir mecanismo de compartilhamento. Isso foi o que a gente falou agora, né, dos modelos de política e modelo de data science.

**Eduardo Maçan:** acho que dá para grupar isso no primeiro

**Marcos Masuchi:** Aí é MVP do simulador indicativo sem birou, retorna faixas. Beleza. Isso aqui na quando a gente olhar o protótipo agora vai ficar um pouco mais claro, pelo menos o exemplo que eu fiz. desenha a camada gêntica com simulador como tool, incluindo guard rayos de geração de números. Isso é aquele ponto, né? Tem que ter guardos aqui para não para não prometer algo que não vai conseguir cumprir no final, que é o que o cenário se explicita bem, né, Aurélio? Que é você receber ali quais são os componentes da política e esse simulador ele vai cuspir só

**Aurelio Saraiva:** Sim.

**Marcos Masuchi:** informação que vai ficar dentro das bandas aceitáveis. E aí, simulador como tu, eu imagino que o o agente ele vai puxar o simulador como um componente que vai passar informação para ele,

**Aurelio Saraiva:** Isso é o MCP,

  
  

### **00:25:36**

  

**Marcos Masuchi:** certo?

**Aurelio Saraiva:** né? A gente vai transformar o o simulador

**Marcos Masuchi:** É o MCP. Perfeito,

**Eduardo Maçan:** Aí,

**Aurelio Saraiva:** MCP.

**Eduardo Maçan:** provavelmente passar uma lista de dados que ele conseguiu do cliente naquela conversa,

**Marcos Masuchi:** perfeito.

**Eduardo Maçan:** jogar para essa Tol, pegar oado e acessar.

**Marcos Masuchi:** Sim. Boa. Definir contrato de handoff de consideração para originação. Lead enriquecido no ponto de entrada existente. Esse é um ponto interessante aqui,

**Eduardo Maçan:** Eu

**Marcos Masuchi:** né? Como que vai ser essa a transição entre passou da consideração para a originação, né? Se ele entra na imagina que ele vai entrar na estistente hoje,

**Aurelio Saraiva:** Sim,

**Marcos Masuchi:** certo?

**Aurelio Saraiva:** ele vai entrar, é obrigado a entrar no esté resistente.

**Marcos Masuchi:** Perfeito.

**Eduardo Maçan:** imagino que assim seja o que a gente já tem praticamente,

**Marcos Masuchi:** Boa.

**Eduardo Maçan:** né? Ele vem ali do,

**Marcos Masuchi:** Eh,

**Eduardo Maçan:** é como se ele viesse de acquisition e entra

**Marcos Masuchi:** só tem uma só tem uma dúvida aqui, Marcel,

**Eduardo Maçan:** Да.

  
  

### **00:26:19**

  

**Marcos Masuchi:** porque hoje assim, mundo antigo, né? a gente arquitetura legada, totalmente estático,

**Aurelio Saraiva:** Так.

**Marcos Masuchi:** dá um refluxo da da verdade o cliente quer mudar alguma coisa, um refluxo, começa do início, tal, tal, tal. Esse é o mundo antigo, mundo atual, né? Atual, tô quer quero dizer arquitetura nova,

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** os refluxos eles já são resolvidos, né? A gente já tem o pressure test que a gente fez ou vai fazer,

**Eduardo Maçan:** Sì.

**Marcos Masuchi:** mas em tese vamos assumir que eles estão resolvidos. Só que eu acho que tem um outro ponto aqui que é o seguinte. O cliente passou pela consideração, fez as simulações possíveis, tal e todas as reflexões possíveis e decidiu que ele vai vai querer o empréstimo. Aí ele entra na estreia de originação. Aí se lá na frente ele quiser trocar alguma coisa, como que é isso, né? Será que a gente deveria ter alguma evolução? na nossa esteira de originação pós na originação para comportar isso ou a forma como a gente tá desenhando hoje já comportaria essas mudanças,

**Aurelio Saraiva:** Já já suporta.

**Marcos Masuchi:** entendeu?

  
  

### **00:27:14**

  

**Aurelio Saraiva:** Não se não sei se você lembra eh a resposta que eu dei pro Sérgio no canal lá sobre isso também. O Sérgio tinha mandado o texto lá do da simulação que ele tinha feito, né?

**Marcos Masuchi:** Uhum.

**Aurelio Saraiva:** E eu tinha dado a resposta para ele. Eu eu falei para ele, existe quatro momentos, né, que o que ele tava propondo existia na acreditas, tá? Uma era a primeira etapa, que é o que a gente tá chamando aqui de consideração, e as outras três opções, eh, é, são dentro da esteira da atual. Todas as três opções, elas são suportadas dentro da esteira atual de de originação, tá? Eh, elas podem não estar disponível agora pro cliente, tá? Conseguir, mas é possível ele trocar taxa de juros, é possível ele incrementar a renda, é possível ele trocar a garantia, né? Ele consegue ir voltar, né, dentro da esteira, né, sem precisar voltar para etapa de consideração, tá? Eu consigo, de certa forma, fazer tudo que a etapa de consideração faz, tá? Eh, durante o o fluxo o fluxo da da esteira, porque eu já tenho todos os dados do cliente ali, tá?

  
  

### **00:28:17**

  

**Aurelio Saraiva:** A única coisa que eu não consigo é trocar o produto. Tirando, tirando isso, eh, eu consigo editar qualquer informação,

**Marcos Masuchi:** Então, né, esse é o ponto que eu tava refletindo aqui, Cara,

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** só pra gente pensar um pouco mais sobre isso, o, eu imagino que a gente separou bem aqui, né, consideração e originação, mas eu acho até que uma forma de pensar é que no fundo não deveriam,

**Aurelio Saraiva:** Угу.

**Marcos Masuchi:** eu não tô advogando aqui, reconstruir originação, tá? Só para, só para fazer o ponto. No fundo, a gente deveria olhar esses momentos como um momento único para na na cabeça do cliente, porque na cabeça do cliente ele não sabe que ele tá na etapa de consideração e que depois ele entrou na originação. Ele só vai sentir que é aquele momento, né, quando a gente entra na loja que o que o que o vendedor fala: "Tá bom, então você realmente quer comprar essa roupa aqui que você escolheu? Então, senta aqui, me fala teu nome, dá aqui o cadastro, dá teu CPF que eu vou checar aqui se você tem crédito, se você vai fazer um CDC ou pagando cartão. Só que ao mesmo tempo o cliente ele pode naquele instante definir, voltar, falar: "Não, não, esquece tudo, eu mudei de ideia aqui no meio do processo, eu quero voltar ali pra vitrine para escolher".

  
  

### **00:29:22**

  

**Marcos Masuchi:** Então é só essa minha dúvida. Se, por exemplo, você já deu um exemplo que não que não comportaria, né? Que é mudança de produto, embora você mencionou que mudança de garantia é possível.

**Aurelio Saraiva:** Uhum. Isso.

**Marcos Masuchi:** A minha dúvida é Ah,

**Aurelio Saraiva:** Mudança de garantia é do mesmo tipo. Eu posso trocar o veículo A pro veículo B,

**Marcos Masuchi:** boa, boa, perfeito. Mas, mas não,

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** então eu não sei se a Isso

**Aurelio Saraiva:** Trocar de imóvel imóvel. Eu quero trocar de veículo de imóvel para um carro,

**Marcos Masuchi:** aí.

**Aurelio Saraiva:** por exemplo. Isso hoje não suporta, tá? Mas isso tá dentro da esteira, tá? Ela é um processo determinístico, tá? E e dentro do modelo dela, ela deveria ser o único produto mesmo, tá? Porque eu tenho workflow que são completamente diferente entre um produto e outro, tá? Agora não significa. signica que eu tenho que transparecer esse processo pro cliente, tá? É uma questão de a gente resolver isso aí na experiência do cliente de forma que eu consiga trocar o produto, tá?

  
  

### **00:30:15**

  

**Aurelio Saraiva:** De uma forma mais fluída que o cliente não percebe que ele tá entrando numa nova originação,

**Marcos Masuchi:** Perfeito.

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** Não, tranquilo. Eu acho,

**Aurelio Saraiva:** Isso é uma questão de experiência,

**Marcos Masuchi:** eu rapidinho,

**Eduardo Maçan:** Exato.

**Marcos Masuchi:** Mar,

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** deixa eu só só não, desculpa, só fazer um um só um ponto adicional aqui. Perfeito. Acho que na experiência dá pra gente trabalhar nisso, mas a minha dúvida te dar um caso concreto. O cliente fez toda a consideração com a gente, recebeu simulação, aí ele definiu que ele vai que ele vai, ele quer um auto equity, mas aí no fim das contas e e ele poderia ter um autoequity, tá? O carro é equitado, não sei o quê, tá no nome dele, tá tudo certo, fechou. Só que no final ele diz: "Não, cara, mas na verdade eu não quero mais um um autoecit, eu quero entrar com consignado." O que que na prática

**Eduardo Maçan:** Bom,

**Marcos Masuchi:** aconteceria?

**Eduardo Maçan:** eu acho que o que aconteceria seria ele abandona e tipo carrinho abandonado mesmo, aquela aquela eh originação que a gente estava fazendo, volta pra etapa de consideração e começa uma nova originação.

  
  

### **00:31:05**

  

**Eduardo Maçan:** A gente já tinha até mencionado que, pro caso da gente ter múltiplos produtos combinados num futuro ideal ali, a gente iniciaria duas em paralelo, né, uma para cada produto. Então, basicamente nessa ele abandonou uma e começou uma outra. a gente jogou ele de novo pra etapa de consideração. E aí a gente teria que

**Marcos Masuchi:** Então, mas eu não sei se isso é o eu acho que um pedaço a gente resolve com experiência que a Coral colocou,

**Eduardo Maçan:** ver

**Marcos Masuchi:** mas a minha a minha hipótese é que talvez algum alguma construção em originação a gente deveria teria de

**Aurelio Saraiva:** É, mas ó, ô Marque, mas o ponto é que assim, hoje a as esteiras,

**Marcos Masuchi:** fazer.

**Aurelio Saraiva:** tá, elas os produtos elas são completamente diferentes. tem política, sabe? A política da análise de crédito de autoecity é completamente diferente de homeet, é completamente diferente de de para para ter esse esse nível de flexibilidade que você tá comentando, né? Eu teria que tentar equalizar todos os produtos em termos de política. Só que eh é muito complexo, porque eu aumento muito a complexidade de de um produto pro outro, tá? De qualquer forma, assim, se a pessoa tá no em auto, tá, e aí ela quer ir para para consignado, inevitavelmente ela tem que voltar pra etapa de análise de crédito novamente.

  
  

### **00:32:23**

  

**Aurelio Saraiva:** Não tem como, sabe? Hoje eu tenho que rodar uma política análise de crédito. Por quê? Porque é outro tipo de risco.

**Marcos Masuchi:** Perfeito.

**Aurelio Saraiva:** O risco é diferente. Eu eu posso eu posso resolver isso aí de uma forma tentar ser mais transparente pro cliente,

**Marcos Masuchi:** Tá

**Aurelio Saraiva:** né, para resolver esse ponto. Mas assim, inevitavelmente eu vou ter que recomeçar do zero à esteira

**Marcos Masuchi:** não tá claro.

**Aurelio Saraiva:** praticamente.

**Marcos Masuchi:** Até porque imagina fazer essa analogia da loja física começaria do zero. O cliente levanta da do lugar que ele tá para pagar, ele levanta de novo e vai lá pra vitrine.

**Aurelio Saraiva:** Sim. O que que a gente consegue reaproveitar?

**Marcos Masuchi:** Eu eu não vejo.

**Aurelio Saraiva:** Ah, o cliente fez biometria, pô, tu pode reaproveitar. Ah, o cliente mudou os documentos dele,

**Eduardo Maçan:** Так.

**Marcos Masuchi:** E boa.

**Aurelio Saraiva:** reaproveito.

**Marcos Masuchi:** Aproveita.

**Aurelio Saraiva:** Cliente mudou comprovante de renda, reaproveito. Sabe,

**Marcos Masuchi:** Entendi.

  
  

### **00:33:00**

  

**Aurelio Saraiva:** tem coisa que eu consigo reaproveitar.

**Marcos Masuchi:** Só que você vai jogar ele de novo para Perfeito. para jogar de novo, ele para estira de consideração, mas para ele isso vai ser vai ser eh transparente, digamos assim, pro cliente.

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** Ele vai tá conversando, ele tá dentro da nossa esteira de originação e ele já percebeu que ele tá dando mais informação, só que se ele quer voltar para considerar novamente, ele volta pro início da esteira. Mas a minha dúvida é se não se aqui não teria aquilo que a gente quer evitar que é p\*\*\*, mas aí o lead vai ser descartado, aí tem que criar outro lead

**Eduardo Maçan:** Não, isso é aquele lead Ele já tá fixado pra jornada de autos.

**Marcos Masuchi:** que

**Eduardo Maçan:** Ele vai ter que criar um novo lead paraa jornada de de home,

**Aurelio Saraiva:** Угуm.

**Eduardo Maçan:** mas ele vai reaproveitar

**Marcos Masuchi:** então, mas é que mas desculpa, mas é que a gente, eu dei muito exemplo de produtos diferentes, mas vamos usar um outro exemplo. é o mesmo produto, ele só quer voltar para, por exemplo, sei lá, ele ele ele vou dar um exemplo qualquer aqui em home equity, ele o consignado, por exemplo, vou dar um exemplo do não, esse não é um exemplo bom, exemplo de homequid, ele não compôs renda com a esposa, por exemplo, por algum motivo, ele não compôs renda.

  
  

### **00:34:00**

  

**Marcos Masuchi:** Aí ele lembra lá no final que ele pode compor renda e isso vai mudar a oferta que ele vai ter. Como que fica nesse caso? Ele volta de novo pro início da esteira, mas aí nesse caso você não precisa descartar o lead,

**Eduardo Maçan:** Não.

**Aurelio Saraiva:** Não, não, não, não,

**Marcos Masuchi:** certo?

**Aurelio Saraiva:** mas em nenhum momento a gente descarta o lead, tá, mas isso é o que a esteira atual faz, tá?

**Marcos Masuchi:** Tá.

**Aurelio Saraiva:** Isso é o que a esteira atual faz,

**Marcos Masuchi:** Este era antiga.

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** Este era antiga,

**Aurelio Saraiva:** dentro da isso da antiga antiga descarta,

**Marcos Masuchi:** descarta antiga,

**Aurelio Saraiva:** tá? Aqui a gente pode,

**Marcos Masuchi:** certo?

**Aurelio Saraiva:** eu posso incluir um novo participante, tá? Na operação, eu posso trocar a garantia, eu posso trocar as condições e continua sendo o mesmo lead, a mesma proposta com manipulações e edições ao longo do caminho, tá? Eu não tô descartando ele,

**Eduardo Maçan:** Ja.

**Aurelio Saraiva:** tá?

**Eduardo Maçan:** O que

**Aurelio Saraiva:** Eh, e mesmo no caso que eu tenha,

  
  

### **00:34:40**

  

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** supondo, tá, mais lá na frente,

**Eduardo Maçan:** vai?

**Aurelio Saraiva:** quando a gente tiver o cenário de que eu comecei a autocket e eu quis mudar para home, tá? Eh, nada impede, eh, não significa que eu tenha que descartar, significa que eu tenho que talvez um status diferente, que eu tô convertendo aquele lead no lead de home, né? E não necessariamente descartando ele, né?

**Eduardo Maçan:** Mhm.

**Aurelio Saraiva:** Eu tô transportando ele para outro produto, né? Eh, isso é uma coisa que a gente pode desenhar, como é que a gente faz essa transição, tá?

**Eduardo Maçan:** Ja.

**Aurelio Saraiva:** Mas essas limitações que tem, ah, temos que descartar. Isso aí é uma limitação da esteira antiga,

**Eduardo Maçan:** É, a gente não desenhou ainda como seria essa essa adaptação para outro produto,

**Aurelio Saraiva:** tá?

**Eduardo Maçan:** mas nada impede que ela que ela seja feita. O o que eu ia o que eu ia comentar é que assim, por que que isso funciona? Porque assim, quando você mudar e colocar o novo participante lá para compor renda,

**Marcos Masuchi:** No,

**Eduardo Maçan:** a a o componente vai invalidar a a informação que tava lá eh original e vai rodar de novo a política eh que rodaria após a a entrada dessa informação.

  
  

### **00:35:47**

  

**Eduardo Maçan:** Então, ele vai conseguir modificar os parâmetros e vai rodar de novo a política com essa informação nova que foi

**Marcos Masuchi:** Sim, sim. Não,

**Eduardo Maçan:** editada.

**Marcos Masuchi:** tá perfeito. O que, o que eu tava eu tava até pesquisando qualquer palavra aqui para isso, mas eu acho que tem um o que eu tô querendo dizer é que tem um handoff de consideração consideração para originação e pode ter um handback de originação para consideração. Então tem a ida e ao mesmo tempo tem que ter a volta se o cliente quiser voltar, se ele tá no meio da originação e ele quer

**Aurelio Saraiva:** É, é. Então,

**Marcos Masuchi:** voltar.

**Aurelio Saraiva:** mas mas aí que tá não sei o qu é que quando ele tá na eh quando ele sai de da jornada de consideração e ele vai paraa etapa de originação, tá? Eh, o cliente não precisa mais voltar paraa consideração, tá? Pensa que a etapa de consideração ela só existe porque eu não conheço o cliente,

**Marcos Masuchi:** Perfeito.

**Aurelio Saraiva:** tá? Eh, a partir do momento que eu conheço o cliente, ela significa que ele já me forneceu uma série de dados só para ele começar a entrar entrada deção, ele já me forneceu uma série de dados.

  
  

### **00:36:45**

  

**Aurelio Saraiva:** A partir desse momento, ele só tá brincando com os dados dele, sabe? E eu já sei quem é o cliente,

**Marcos Masuchi:** Então,

**Aurelio Saraiva:** eu não preciso mais mais mandar.

**Marcos Masuchi:** entendi.

**Aurelio Saraiva:** A etaperação é um cliente desconhecido,

**Marcos Masuchi:** Então,

**Aurelio Saraiva:** é uma pessoa que eu não sei quem é

**Marcos Masuchi:** mas eu mas eu acho, cara você,

**Aurelio Saraiva:** ela.

**Marcos Masuchi:** eu vou dar um exemplo dos drúchul aqui, não sei se ele é viável. O cliente deu, ele mora em duas casas, cara. Ele tem duas casas, dois endereços. Não me pergunte por, mas ele tem.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Aí ele te deu o primeiro endereço. Aí você fez tudo isso com o primeiro endereço. Aí ele volta, ele fala: "Não, na verdade, cara,

**Aurelio Saraiva:** Mhm.

**Marcos Masuchi:** eu não quero, eu não quero esse endereço. Eu quero que você use o meu outro endereço, porque eu moro em duas casas". Então, no fundo, ele tá na jornada de originação, mas ele de alguma maneira ele quer voltar paraa consideração por qualquer motivo que seja.

  
  

### **00:37:25**

  

**Aurelio Saraiva:** Não, mas eu consigo trocar,

**Marcos Masuchi:** Você consegue trocar dentro da

**Aurelio Saraiva:** eu consigo trocar essa dentro da orginação.

**Marcos Masuchi:** originação?

**Aurelio Saraiva:** Eu não preciso voltar para a etapa, eu consigo ainda oferecer toda essa experiência de chat conversacional, tá? O ponto que aqui eu já conheço o cliente, já sei quem é o cliente,

**Marcos Masuchi:** Perfeito.

**Aurelio Saraiva:** eu sei que é o Massuk, sei que ele tem duas casas, né? Eu sei que ele optou pela casa A e depois mudou pela casa B,

**Marcos Masuchi:** Entendi.

**Aurelio Saraiva:** sabe? Eu não tô mais executando aquela política nesse momento, tá?

**Marcos Masuchi:** Entendi.

**Aurelio Saraiva:** Eu não tô mais rodando a política de consideração. Eu tô rodando a política final de crédito. Já a taxa de juro que eu vou oferecer para você, eh, já é a taxa de juro real. Por quê? Porque eu já sei que é o Massuk. Eu já fiz a análise de crédito dele, eu já fiz análise do imóvel, já sei que o Massuk é uma pessoa de verdade,

**Marcos Masuchi:** Então, mas olha só,

  
  

### **00:38:04**

  

**Aurelio Saraiva:** sabe?

**Marcos Masuchi:** mas mas outro caso aqui que eu que eu pensei, eu vim hoje, fiz toda a jornada de consideração, entrei na originação, aí eu dropei, eu dropei,

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** por algum motivo eu saí, eu falar: "Cara, não quero esse negócio, não preciso, eu vou resolver de outra forma". Aí eu vou eu vou voltar daqui a um ano. Vou voltar daqui a um ano. Quando eu voltar daqui a um ano, meu nome é o mesmo, meu CPF é o mesmo, só que a minha idade mudou, o meu emprego mudou,

**Aurelio Saraiva:** Угу.

**Marcos Masuchi:** o meu carro mudou. Então, muitos dos dos dos números que e a gente vê, né, cara, grande parte do nosso cliente é um returning que entra e e faz o lead, depois ele vai embora e volta seis meses depois. tem um um número significativo de clientes que é isso, ele volta e grande parte dos dados que a gente conhecia dele, a gente não conhece mais. Então, por isso que eu tô insistindo nesse ponto de que talvez tenha esse handback da da originação para

**Eduardo Maçan:** Что?

**Marcos Masuchi:** consideração em alguns casos aonde você vai você vai ter que entrar. Tô falando do positivo de arquitetura, tá, Aurélio?

  
  

### **00:39:05**

  

**Aurelio Saraiva:** Ah.

**Marcos Masuchi:** Porque do positivo do cliente ele nem sabe. Ele do posto de arquitetura é como se eu tivesse que voltar ele para essa etapa inicialonde eu não conheço um pedaço do cliente porque ele

**Aurelio Saraiva:** Não, não, isso quando quando passou muito tempo,

**Marcos Masuchi:** mudou.

**Aurelio Saraiva:** tá? Nesse cenário que você deu aí, tá? Muito provavelmente ele vai voltar pra etapa de de consideração nesse caso, tá?

**Marcos Masuchi:** Mas com lead criado, com lead que já existe.

**Aurelio Saraiva:** Eh,

**Eduardo Maçan:** Esse lead

**Aurelio Saraiva:** mais ou menos, tá? Eh,

**Eduardo Maçan:** Ja.

**Aurelio Saraiva:** ô massuk, porque assim, ele vai ele vai e vamos supor um ano depois, tá? Você voltou e resolveu. Você foi entrar na etapa de de de consideração. Quando você iniciar a conversa, cara, eu não sei que é você. Você vai começar a conversa ali, olha, ah, eu quero uma casa, meu nome é Massuk e tudo mais, sabe? E eu ainda não sei que você tinha um leído,

**Marcos Masuchi:** Mas eu não deveria Mas eu deveria saber que é ele, certo?

  
  

### **00:39:49**

  

**Aurelio Saraiva:** mas não, mas ou menos um ano depois não tem como saber, tá? Só que aí em algum momento o a na etapa de de consideração, né? Eh, você vai o chatbot ali, né, vai perguntar para você, ó, me passa teu CPF aqui para eu verificar alguma coisa.

**Marcos Masuchi:** Aí você identificou. Aí você identificou.

**Aurelio Saraiva:** Pô, aí assim, p\*\*\*, eu verifiquei aqui, olha,

**Marcos Masuchi:** Perfeito.

**Aurelio Saraiva:** eu vi que há um ano atrás você já tinha uma proposta com a gente aqui, assim, eh, posso reaproveitar os dados?

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** Podemos confirmar os dados aqui que que a gente já tinha? Eh, sabe? Eh, aí sim, aí o chatbot,

**Marcos Masuchi:** entendi.

**Aurelio Saraiva:** ele pode trabalhar nesse momento até o momento que eu que eu consiga te identificar, para mim você é um cliente desconhecido ainda, tá?

**Marcos Masuchi:** É assim,

**Aurelio Saraiva:** Então ele vai entrar

**Marcos Masuchi:** ó. Em resumo, entendi. Em resumo, o que você tá falando é assim, ele vem pra etapa de consideração,

**Aurelio Saraiva:** com

**Marcos Masuchi:** aí ele vai pra etapa de originação e dentro da etapa de originação, se ele quiser flexibilizar do mesmo jeito que ele faz na consideração, a gente consegue fazer dentro da etapa de originação.

  
  

### **00:40:43**

  

**Aurelio Saraiva:** isso.

**Marcos Masuchi:** É

**Aurelio Saraiva:** Dentro dentro do período dentro do período que eh a proposta tá válida ainda,

**Marcos Masuchi:** isso.

**Aurelio Saraiva:** sabe? Dentro do período. Então assim, dentro eh cara, eu acabei de criar a a etapa de originação, cara. Enquanto o cliente tá interagindo ali dia a dia com nessa proposta, é dentro da etapa dação. Um ano depois, não, um ano depois volta pro zero. Não consigo reaproveitar mais.

**Marcos Masuchi:** Mas aí, Aurélio, eu acho

**Aurelio Saraiva:** Aquela proposta já inclusive foi descartada,

**Eduardo Maçan:** Acho que a questão ali é quando a gente sabe quem é o cliente depois de muito tempo,

**Aurelio Saraiva:** né?

**Eduardo Maçan:** por exemplo. Talvez a gente tenha que definir algum critério, a linha de corte disso em que a gente mesmo sabendo, o cara tá logado na época, a gente sabe quem é ele, a gente tem os dados ali, mas passou muito tempo, a gente deveria jogar direto pra etapa de consideração.

**Aurelio Saraiva:** É porque assim, se a proposta se a proposta descartada, tá? Eh, se a proposta descartada, eh, ele vai voltar paraa etapa de consideração,

  
  

### **00:41:35**

  

**Marcos Masuchi:** О. velho, ele mas esse conceito de etapa de de lead descartado,

**Aurelio Saraiva:** sabe?

**Eduardo Maçan:** É

**Marcos Masuchi:** de propó descartado, é um conceito que a gente criou e que, na minha visão a gente vai ter que mudar para esse para esse esse modelo,

**Aurelio Saraiva:** Угу.

**Marcos Masuchi:** que é um modelo aonde a gente quer cada vez mais aproveitar clientes que entraram na estil saíram e vão voltar daqui a um mês, dois meses. Então essa questão da do tempo de descarte é um é um conceito que a gente vai, na minha visão, a gente vai mudar também. Então, isso que eu não eu não eu não sei se esse se esse se isso é válido,

**Aurelio Saraiva:** agora

**Marcos Masuchi:** entendeu? De que ah, não, beleza, então eu vou ter vou ter o leit descartado,

**Aurelio Saraiva:** Não,

**Marcos Masuchi:** aí ele naturalmente volta pra consideração. Não,

**Aurelio Saraiva:** mas

**Marcos Masuchi:** o que eu quero dizer que não isso o que eu quero,

**Eduardo Maçan:** Algumas coisas podem ser reaproveitadas.

**Marcos Masuchi:** exatamente o que eu quero dizer é isso. Existem casos em que a gente vai querer reaproveitar o que foi o que foi passado já,

  
  

### **00:42:10**

  

**Aurelio Saraiva:** aqui.

**Marcos Masuchi:** mas sabendo que que precisa de uma flexibilização para ele mudar algumas coisas, porque a pessoa mudou um mês depois, dois meses depois.

**Eduardo Maçan:** Por exemplo, o documento pode continuar válido, mas a biometria certamente não. Então a gente pode escolher não perguntar de cara o documento da pessoa, mas faz fazer ela passar pela etapa de biometria para confirmar que ela é a mesma.

**Aurelio Saraiva:** Tá? Eh, assim, por mais assim eh por mais que a o conceito de descarte foi a gente que criou, tá? Ele continue existindo em qualquer momento do ciclo de vida, tá,

**Marcos Masuchi:** Sì.

**Aurelio Saraiva:** Massuk? Sempre vai existir descarte, né? Agora, eh, eu não posso pegar uma proposta de um ano atrás e dizer que ela tá aberta ainda. Um ano atrás não faz nenhum sentido. Significa que não só isso, eu manipularia números de acreditas, né? Porque imagine só, né? Eu tenho um monte de minha proposta no passado,

**Marcos Masuchi:** proposta.

**Aurelio Saraiva:** de repente começaram a fechar. Aí quando eu vou olhar o lead time daquela daquela proposta, olha, essa proposta aqui levou um ano para fechar.

  
  

### **00:43:23**

  

**Aurelio Saraiva:** Eu vou distorcer as métricas,

**Marcos Masuchi:** Tá certo. Não

**Aurelio Saraiva:** tá? Eu vou distorcer a médica porque assim, cara, um ano atrás eu descarte.

**Marcos Masuchi:** tá.

**Aurelio Saraiva:** Significa se o cliente voltar, eu vou criar uma proposta nova, sabe? Reaproveitando o máximo de coisa que eu que eu que eu consegui, mas eu vou criar uma proposta nova,

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** né? Agora, se esse descarte vai ser em um mês, dois meses, né? Aí é um negócio que a gente pode decidir, sabe? Mas o descarte sempre vai existir, tá?

**Marcos Masuchi:** Certo? É, eu eu ainda não tô convencido de que a gente não deveria ter esse isso que eu chamei aqui de handback de originação para consideração, mas eu entendi a sua hipótese. A sua hipótese é que ou seu ponto, na verdade, o seu ponto é que uma vez que ele entrou na originação, a gente consegue brincar com a proposta do jeito que o cliente pedir ali, exceto o produto, exceto mudar o produto.

**Aurelio Saraiva:** Se mudar o produto,

**Marcos Masuchi:** Então esse é esse é um gap.

  
  

### **00:44:08**

  

**Aurelio Saraiva:** volta para de consideração.

**Eduardo Maçan:** Så

**Aurelio Saraiva:** É mais barato pra gente mand voltar para tá abrir em consideração de que tentar adaptar a esteira para

**Marcos Masuchi:** Sim, perfeito. Então assim, a não ser qualquer caso,

**Aurelio Saraiva:** préci.

**Marcos Masuchi:** isso isso é a gente deveria testar isso, né, de alguma forma, fazer um pressure test em cima disso. O que a gente tá afirmando aqui é qualquer caso, exceto mudança de produto, a gente conseguiria trabalhar dentro da jornada de originação. Se for uma mudança de produto, ele vai voltar pro início, mas a gente pode trabalhar na experiência e tá tranquilo. Ele tá ele tá voltando a ter aquela conversa ali com a gente do mesmo jeito que ele iniciou. Beleza?

**Eduardo Maçan:** Sabe sabe por que eu acho que essa isso fica o o handback ele fica confuso? Porque assim, a gente tá partindo de uma etapa em que a gente tem eh nenhum ou muito poucos dados para uma outra etapa em que a gente tem bastantes dados. Voltar paraa etapa anterior significa basicamente descartar o que a gente acha que não vai ser ser reaproveitado. Então, não é mais aquisição de dados, é muito mais escolher o que a gente vai ignorar do que a gente já sabe, não não tem um um atrito aí envolvido no handback.

  
  

### **00:45:10**

  

**Marcos Masuchi:** Sim, posso passar rapidinho a experiência que a gente faz um fechamento aí só é um

**Eduardo Maçan:** Вот.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** segundo. Você conseguiu mexer ontem, Aurélio?

**Aurelio Saraiva:** Eu mexi nela aqui assim, eu vi a experiência aqui.

**Marcos Masuchi:** Que que você

**Aurelio Saraiva:** Eu achei boa assim.

**Marcos Masuchi:** achou?

**Aurelio Saraiva:** E a navegação ficou boa ali. Gostei da do fluxo, né?

**Marcos Masuchi:** Sim. Ver se eu acho aqui. É para mim não tá aparecendo agora. Cara, não tá aparecendo para mim aqui. Você tem ele fácil eu,

**Aurelio Saraiva:** Tem sim.

**Marcos Masuchi:** velho.

**Aurelio Saraiva:** Pera aí.

**Marcos Masuchi:** Interessante.

**Eduardo Maçan:** É o meu project not found.

**Marcos Masuchi:** Eu entrei, eu entrei na fonte aqui que eu montei e não

**Eduardo Maçan:** Cara, toda vez que o que o Cloud atualiza,

**Marcos Masuchi:** apareceu.

**Eduardo Maçan:** eu perco meu meu histórico de projetos, um monte de coisa. Tô ficando p\*\*\* já com esse negócio.

**Aurelio Saraiva:** Ah, se quiser esse aí, ó.

**Marcos Masuchi:** Põe aí.

  
  

### **00:46:39**

  

**Aurelio Saraiva:** Vou compartilhar. É que eu eu não consigo compartilhar aqui que eu mudei de browser.

**Marcos Masuchi:** Não, então, mas é que você tem que rodar ali dentro do cloud, porque se você roda fora,

**Aurelio Saraiva:** Não, não, não, não, não precisa, não precisa.

**Marcos Masuchi:** ele não fica ruim se você roda fora,

**Aurelio Saraiva:** É, ó.

**Marcos Masuchi:** porque se você roda fora, ele não tá ele não tá plugado no no LLM da Antropic ali do do Cloud, entendeu? Ele ele fica com uma base de conhecimento limitada e aí a interação é bem ruim. Fora.

**Aurelio Saraiva:** Interação bem ruim. Como assim? É que eu acho que a gente tá vendo coisa diferente. Então, quer ver? Abriu o link aí que eu te mandei aí e compartilha,

**Marcos Masuchi:** Você mandou um um cloud flir.

**Aurelio Saraiva:** fazendo um favor.

**Marcos Masuchi:** É isso.

**Aurelio Saraiva:** Isso. Porque é uma página HTML, tá? Nossa,

**Marcos Masuchi:** Deixa eu ver se não.

**Aurelio Saraiva:** porque ele não tem acesso ao LM. Isso

  
  

### **00:47:23**

  

**Marcos Masuchi:** Então, mas é que se você roda dentro do cloud,

**Aurelio Saraiva:** aqui

**Marcos Masuchi:** ele tá ele tá vinculado ao ao ao próprias chamadas que o cloud faz dentro de

**Aurelio Saraiva:** não,

**Marcos Masuchi:** ll do ll do cloud.

**Aurelio Saraiva:** mas é que é assim, é que ele vai ele vai abrir, tá? Por exemplo, tem uma uma parte chat e outra parte ele vai abrir isso aqui. Isso aqui é um HTML estático, tá? Ele não tem interação com a com o LLM, tá? Ele tudo que edita, ele ele só ele manda para cá.

**Marcos Masuchi:** Não, mas se você coloca dentro do cloud, sim, entendeu? Se você roda ele dentro do cloud, por isso que tem que, por isso tem que fazer aquele procedimento que eu te falei, que é jogar o HTML dentro do do cloud e pedir para ele rodar como Lively Artifact.

**Aurelio Saraiva:** Então, mas é a mesma coisa que eu tô fazendo aqui. M. Ô, é, você tá confundindo as coisas aqui. Quer ver? Abrir. Cara, para mim é a mesma coisa,

**Marcos Masuchi:** Não tô conseguindo abrir.

**Aurelio Saraiva:** cara.

  
  

### **00:48:08**

  

**Marcos Masuchi:** Não tô conseguindo abrir. Ele não tá abrindo. É,

**Aurelio Saraiva:** O link é mas o link só para

**Marcos Masuchi:** não tá abrindo.

**Eduardo Maçan:** VP

**Marcos Masuchi:** Não, eu não tenho VPN.

**Aurelio Saraiva:** vocês

**Marcos Masuchi:** Eu não, não tá conectado aqui, tá? Discount does not have access. Eu não tenho acesso. Vamos

**Aurelio Saraiva:** cara. Deixa eu ver se eu consigo compartilhar

**Marcos Masuchi:** ver.

**Aurelio Saraiva:** aqui.

**Marcos Masuchi:** Ah, agora entrou. Foi, era, eu tinha que escolher o novo.

**Aurelio Saraiva:** É, eu troquei de de brows e eu tôx

**Eduardo Maçan:** Ко

**Marcos Masuchi:** Acreditas arquitetura multicanal, o jornal de consideração. Tá aqui, ó. Band page. Perfeito. Quer ver? Vamos ver se eu consigo explicar o que eu tô querendo dizer

**Aurelio Saraiva:** Sì.

**Marcos Masuchi:** aqui. Tá dando para enxergar

**Eduardo Maçan:** Sim.

**Aurelio Saraiva:** Sì.

**Marcos Masuchi:** aí? Ó, tá vendo isso aqui? Não é uma resposta que deveria vir pelo modelo. Tá vendo?

  
  

### **00:49:21**

  

**Marcos Masuchi:** Ó, boa pergunta. Nesta demo offline eu sigo um roteiro. Na versão final, respondo livremente. É a versão final que a gente precisa acessar, que ela só roda dentro do cloud, entendeu?

**Aurelio Saraiva:** Eh,

**Marcos Masuchi:** Não é a mesma coisa.

**Aurelio Saraiva:** não sei. Eu acho que só roda só dentro do seu cloud, então.

**Marcos Masuchi:** Ah, não,

**Aurelio Saraiva:** Não sei aqui porque é que é que assim o meu meu

**Marcos Masuchi:** mas você tentou fazer o que eu te falei para fazer, que era era

**Aurelio Saraiva:** chat assim não adianta você compartilhar um um HTML ali. ATBL não tem contexto suficiente da conversa que você do projeto que você

**Marcos Masuchi:** isso.

**Aurelio Saraiva:** fez,

**Marcos Masuchi:** Perfeito. Quer ver? Mas deixa eu te mostrar

**Aurelio Saraiva:** porque assim,

**Marcos Masuchi:** um

**Aurelio Saraiva:** não não e fora que eh eu tô em projente da sua, eu não consigo ver teu

**Marcos Masuchi:** Mas esse era o ponto, cara.

**Aurelio Saraiva:** projeto.

**Marcos Masuchi:** Quer ver? Deixa eu te mostrar um negócio aqui. É que, infelizmente, ele não tá aparecendo no meu.

  
  

### **00:50:06**

  

**Marcos Masuchi:** Ó, eu rodei ele aqui no, eu montei ele. Vocês estão vendo o meu cloud aí,

**Aurelio Saraiva:** Sim.

**Marcos Masuchi:** ó?

**Eduardo Maçan:** Sim.

**Marcos Masuchi:** Eu rodei, eu montei ele no cloud design, certo? Que é que vocês devem tá Ah, não, vocês não estão vendo.

**Aurelio Saraiva:** Ja.

**Marcos Masuchi:** Vocês estão vendo o cl? Pera aí. Tá aqui, ó. Ah, deixa eu ver aqui onde é que tá aquilo. Ah, aqui, ó, design mesmo. Pera, deixa eu colocar o cloud

**Aurelio Saraiva:** За

**Marcos Masuchi:** designer um

**Eduardo Maçan:** He.

**Marcos Masuchi:** segundinho, eu já pego aqui, ó. Ó, vocês estão vendo a design?

**Eduardo Maçan:** Sim.

**Marcos Masuchi:** Eu montei ele aqui dentro. Aí o que eu não sei o que aconteceu aqui que ele não tá aparecendo mais. El tá dando file not found. Eu vou depois fazer um debugar esse negócio aqui para ver como é que o que que aconteceu. Eh, quando eu quando eu faço essa pergunta, por exemplo, que eu fiz agora aí, Aurélio, ele não me responde aquilo, ele dá uma, ele dá uma resposta muito melhor.

  
  

### **00:51:38**

  

**Marcos Masuchi:** Ó, tanto é que eu fiz a pergunta para ele aqui, ó. O que que está acontecendo? O HTML que eu exporto não funciona com a mesma qualidade deste protótipo navegável que está aqui. Por que isso acontece? Porque essa resposta que você viu aí do do do cérebro, não sei o quê, isso não é não era para não era para acontecer. Aí o que que ele fala, ó, aqui no protótipo a gente responde via de verdade do cloud. Ele entende qualquer frase improvisa usar memória da conversa, por isso a qualidade é alta. No HTML exportado, um arquivo Standalone não tem acesso a IA, ele roda só dentro desse ambiente com autenticação. E aí ele ele embutiu um roteiro de fallback, como se fosse uma lista de regras por palavra-chave para esse HTML, entendeu?

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Aí o que eu falo?

**Aurelio Saraiva:** É, é que essa vai funcionar pro teu aí, então.

**Marcos Masuchi:** Não,

**Aurelio Saraiva:** Não vai,

**Marcos Masuchi:** então,

**Aurelio Saraiva:** não vai funcionar para

**Marcos Masuchi:** mas não não tu tu deveria funcionar no seu também, segundo o que ele falou aqui, ó, que é que é você pedir para rodar como um lively arart,

  
  

### **00:52:22**

  

**Aurelio Saraiva:** nós.

**Marcos Masuchi:** que é esse aqui, ó, o arquivo rodar o HTML no cloud IA da pessoa. O arquivo que exportei já foi preparado para isso. Ele tenta usar a IA do ambiente primeiro e só cai no roteiro se não houver. Se a pessoa anexar o HTML numa conversa do cloud e pedir rodar este protótipo como artifact, ele vai responder com a IA de verdade, entendeu? É como se ele usasse a IA do Cloud dentro do seu CLI,

**Aurelio Saraiva:** M.

**Marcos Masuchi:** dentro do seu cloud. Mas aí você precisa pegar esse HTML e pedir para ele rodar como um protótipo de como um protótipo como artifact. Aí ele vai rodar na experiência completa, não nessa experiência ruim aí do HTML, que é isso que eu queria evitar, entendeu?

**Aurelio Saraiva:** Entendi.

**Marcos Masuchi:** Ele fica como se fosse uma ura com resposta chumbada,

**Aurelio Saraiva:** Ja.

**Marcos Masuchi:** um e um chatbot antigo, ele fica. Enfim, mas perdemos tempo aqui porque eu não consigo, infelizmente eu não consigo mostrar o o que o que tá aqui. Ele sumiu. Mas tenta depois fazer desse jeito, Aurélio, ver se ele roda como artifact,

**Aurelio Saraiva:** É,

  
  

### **00:53:28**

  

**Marcos Masuchi:** porque você vai ver a diferença da Você faz um teste aí depois,

**Aurelio Saraiva:** vou fazer um teste.

**Marcos Masuchi:** porque aí sim você vai ver o a experiência completa. Eh, vamos fazer, vamos fechar aqui o que o que a gente combina então. p\*\*\*, não conseguimos ver. a gente a gente de repente na próxima reunião que a gente marcar todo mundo junto, eu eu me preparo aqui para poder passar o passar o protótipo certinho ali. Vou ver o que aconteceu aqui que não deu para não deu para mostrar o Mas aqui de próxima conversa a gente chamar na Lu, o Caio e o André e a Yeah. e a gente fazer uma conversa com eles dando contexto, né? Até porque o André tá participando de algumas conversas, mas o Caielo não participaram. A gente dá um contexto mais completo, passar por essa discussão que a gente teve aqui, né? mostrar essa esse frame de primeiro a esteira de originação, depois a esteira de primeiro consideração, depois originação e entrar nesses detalhes que a gente discutiu aqui do motor de simulação, quais são as alterações de política que a gente precisa fazer, o modelo de data science, o que que a gente precisa construir ali em prico. E aí a gente mostra para eles também a experiência e aí eu eu preparo aqui para pro negócio de fato funcionar. Tem algum ponto adicional, Aurélio Maçã?

**Eduardo Maçan:** Não, acho que não.

**Aurelio Saraiva:** Não, não, por hora tá OK.

**Marcos Masuchi:** Beleza, fechou. Eu vou, eu vou, cara, eu vou mexer nesse negócio aqui, ver se eu consigo resgatar ele. Eu vou, eu vou fazer um videozinho e vou mandar para vocês, tá?

**Aurelio Saraiva:** Tá bom,

**Marcos Masuchi:** Acho que é melhor do que Mas, Aurélio,

**Aurelio Saraiva:** então.

**Marcos Masuchi:** tenta testar desse desse jeito aí, porque eu queria saber se funciona até paraas outras pessoas poderem testar também.

**Aurelio Saraiva:** Tá bom. Eu daqui a pouco eu logo faço um teste aqui, eu já te aviso.

**Marcos Masuchi:** Beleza? Valeu, pessoal. falô.

**Eduardo Maçan:** Да Ja.

**Marcos Masuchi:** Bom dia.

**Aurelio Saraiva:** Falou.

  
  

### **A transcrição foi encerrada após 00:55:19**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr