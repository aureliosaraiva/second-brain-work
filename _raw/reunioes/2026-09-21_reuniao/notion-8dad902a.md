Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3e2ed3be185b802db494f40c8dad902a as of 2026-09-21T18:31:01.963Z:
<page url="https://app.notion.com/p/3e2ed3be185b802db494f40c8dad902a">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600" title="Reunião ‣"/>
</ancestor-path>
<properties>
{"title":"Reunião <mention-date start=\"2026-09-21\"/>"}
</properties>
<content>
<empty-block/>
	### Apresentação do Projeto
	Álvaro Buitrago apresentou seu Trabalho Final de Mestrado sobre detecção de demência usando Vision Transformers em imagens de ressonância magnética cerebral.
	**Arquitetura e Metodologia:**
	- Modelo Vision Transformer pré-treinado aplicado a imagens de ressonância magnética (224x224 pixels) [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b803d82d4e63419226c54]
	- Simplificação do problema de três classes (demência leve, moderada e sem demência) para classificação binária por questões de tempo [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b8018af5fc63cfc74b727][^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80199ad1c2ba40f53119]
	- Técnicas de aumento de dados para ampliar o dataset [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b805cafb5da6c8ac496f9]
	- Mecanismo de self-attention permite relacionar diferentes zonas do cérebro, ao contrário de redes convolucionais que trabalham apenas relações locais [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80f396c1cefef131e139]
	**Resultados:**
	- Vision Transformer: 78% de F1-score na classe de demência [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80dca0c5fb3bbe43ed8c]
	- Rede convolucional simples (baseline): 70% de F1-score [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80dca0c5fb3bbe43ed8c]
	- Recall identificado como a métrica mais importante para problemas médicos, pois avalia verdadeiros positivos [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80169710edaf7bb301b6]
	**Explicabilidade:**
	- GradCAM funcionou bem, mostrando zonas do cérebro relevantes para predição [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b809b8e2bf3d72df2a034]
	- LIME apresentou limitações, marcando excessivamente bordas e fundo das imagens [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b8096b9c6e59e4cc6e21c]
	**Impacto:**
	- Ferramenta de apoio clínico desenvolvida em Python/Google Colab para reduzir carga de trabalho de radiologistas [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80938d12d6ce050b04b1]
	- Critério médico deve sempre ter prioridade sobre classificação automatizada [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80938d12d6ce050b04b1]
	**Trabalho Futuro:**
	- Evolução para classificação multiclasse das diferentes fases da demência [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80a9aedbec5a2b081c47]
	- Integração de imagens tridimensionais [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b8027b40fd891d5ee2947]
	- Exploração de metodologias específicas para Vision Transformers [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80dab04dde885b38433b]
	### Perguntas e Discussão
	**Wolfram - Questões Metodológicas:**
	- Simplificação para modelo binário pode ter mascarado capacidade do Transformer de detectar padrões sutis em fases iniciais [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b8071b8eacfeae61615d2]
	- Álvaro reconheceu que o modelo teria sido capaz de discriminar melhor com mais classes [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80ac9c92d2c3a80ddd70]
	- Sugestão de uso de F2 ao invés de F1, já que F2 dá mais peso ao recall [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b809887f0ef0908e39697]
	- Discussão sobre mecanismo Query-Key-Value do self-attention [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80b6a60ff8b03acb8e8c][^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80a480d9d50c5c8b4989]
	- Questão levantada sobre transfer learning de ImageNet (colorido) para ressonâncias magnéticas (escala de cinza) [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b8006be68c12c09293571]
	**Segundo Avaliador - Questões de Dataset:**
	- Split realizado: 70% treino, 15% validação, 15% teste [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80779fc9d056c3e75868]
	- Alerta importante sobre possível fuga de dados (data leakage): mesmo paciente pode estar em treino, validação e teste [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b806e84dec3b640ef83b3]
	- Recomendação de agrupamento por pacientes, hospitais ou regiões para melhor generalização [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80f38a43f06a898dbdce][^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80e89670e9a5f3e4a9a6]
	- Sugestão de baseline mais robusto (ResNet ou ImageNet) ao invés de CNN simples [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80428e9ef18e1d7fac0c]
	- Dataset total: 6.400 imagens, processamento em Google Colab com TPU [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b8074ae72fb07c0d11d23][^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80799fe1f2403ba66709]
	### Próximos Passos
	- Notas da avaliação serão divulgadas em aproximadamente uma semana [^https://app.notion.com/p/3e2ed3be185b805da7e9cb3f117fb600#3e2ed3be185b80368b11c56f802416de]
<empty-block/>
	![](notion-file-block://3e2ed3be-185b-80b1-9274-cc34b9030803/296828e4-95be-4350-8578-a2f441edcb91?space_id=806e282d-3184-43e7-9fca-70e4a72a9680&name=image.png)
	![](notion-file-block://3e2ed3be-185b-8068-ad09-d713019dbce9/a9ea8009-aa4f-4959-83f3-2ed433ad1d4c?space_id=806e282d-3184-43e7-9fca-70e4a72a9680&name=image.png)
	![](notion-file-block://3e2ed3be-185b-8034-a3fd-d3cf4346fef5/70c288ce-841e-406a-9248-6d7d5d148b81?space_id=806e282d-3184-43e7-9fca-70e4a72a9680&name=image.png)
	![](notion-file-block://3e2ed3be-185b-808d-825e-fa09a2eb3909/f8542b74-e80d-4821-8511-64ed83fcc9b6?space_id=806e282d-3184-43e7-9fca-70e4a72a9680&name=image.png)
	![](notion-file-block://3e2ed3be-185b-80d5-afa6-c033cbb63971/ca427a47-4b0d-42ec-9245-7653aa2ff416?space_id=806e282d-3184-43e7-9fca-70e4a72a9680&name=image.png)
	![](notion-file-block://3e2ed3be-185b-802a-8f3b-d8ffa97abd79/b7b18d1c-7a61-44d1-95d8-b0cd845458a2?space_id=806e282d-3184-43e7-9fca-70e4a72a9680&name=image.png)
	![](notion-file-block://3e2ed3be-185b-80af-a134-cfc45b54e21e/e721d8f2-a7bc-4256-9048-f44cea073cb2?space_id=806e282d-3184-43e7-9fca-70e4a72a9680&name=image.png)
	![](notion-file-block://3e2ed3be-185b-8014-98d1-c6c549587c96/7c6873a7-4406-478c-aeb8-ef8e3a7d50be?space_id=806e282d-3184-43e7-9fca-70e4a72a9680&name=image.png)
	![](notion-file-block://3e2ed3be-185b-8067-a730-eef94bd207a2/85ba3ef7-db40-4d15-a8e1-6e5d85232f47?space_id=806e282d-3184-43e7-9fca-70e4a72a9680&name=image.png)
<empty-block/>
	Dementia leve, dementia moderada e pacientes sem dementia Para simplificar o problema, o que eu fiz foi agrupar as cartas de todas as pessoas que parecem demência em uma só classe
	Por outro lado, apliquei técnicas de aumento de dados para que o modelo conte com maior quantidade de dados
	Esta diapositiva pretende refletir a arquitetura do modelo O modelo que eu usei é um modelo pré-entrenado do Vision Transformer o que faz com que a imagem de entrada seja dividida em parches Neste caso, a imagem de entrada é uma ressonância magnética cerebral de 224x224 pixels
	E o Transformer de Visão faz dividir esta imagem em pixels de 16x16 Cada parte da imagem se aplana e se transforma em um vector de características que está composto por um MBI. A parte fundamental desta arquitetura é o self-attention. O que ele faz é, de uma forma simplificada, cada região da imagem pode se relacionar com as outras E o modelo aprende a fazer isso
	que aprende sobre essas relações e para realizar a classificação de demência. Depois, se utiliza o Multi-G Attention. Isto significa que não utiliza uma única cabeça classificadora, mas que podem aparecer diferentes relações entre os elementos da imagem.
	Neste caso, o que relaciona são as diferentes zonas do cérebro Esta é uma das principais diferenças entre um transformador e uma rede neuronal convolucional Já que nas redes neuronais convolutionais, o que trabalham são as relações locais Enquanto que em um transformador de visão, se tira em conta a imagem em sua totalidade
	As técnicas de inteligência artificial explicável que eu apliquei neste trabalho são, por um lado, GradCam, que se basa na ideia de gerar mapas de calor que permitem visualizar as zonas de maior relevância para o modelo para realizar a predição Por outro lado, eu usei o LIME
	O procedimento neste caso é dividir a imagem em subpíxeles e fazer perturbações sobre elas De tal forma que se observa como muda a previsão a probabilidade de previsão.
	Portanto, estas duas técnicas buscam explicar o modelo de duas diferentes vertentes
	O rendimento do modelo foi analisado através do análise de diferentes métricas A métrica mais importante neste caso é a do Recall já que evalua os verdadeiros positivos que o modelo ha detectado Estas métricas nos permitem observar o comportamento do modelo de diferentes perspectivas. Por exemplo, o âmbito abaixo da curva Roque permite avaliar a capacidade de discriminação do modelo.
	entre as duas classes.
	Na diapositiva também podemos ver a matriz de confusão, que o que evalua neste caso é como de bom foi o modelo, como foi como de boa, foi capaz de classificar, neste caso, as imagens entre pacientes com demência e sem demência
	Também gostei de comparar os dois tipos de rede neuronal, por um lado o Vision Transformer que tenho comprovado que tem uma generalização estável e superior e, graças ao conceito de atenção, se pode... se pode justificar que de umas regiões a outras há bastante dependência.
	E obtive um 78% de F1 Score na classe de Demência Enquanto que na rede neuronal convolucional simples Se observa um sobreajuste temprano e um ajuste às características puramente locales E se obtém um 70% de F1 Score Na classe de demência
	Nesta diapositiva podemos ver como atuam tanto a técnica de GRADCAM como a técnica de LIME Na técnica de GRADCAM eu pude comprovar que... que na maioria dos casos sim que funciona bem, já que mostra como algumas zonas do cérebro são mais relevantes que outras para a previsão de demência
	No caso de Lime, não funciona tão bem, já que na maioria dos casos marca demasiado as esquinas e o fundo que são partes que não são tão relevantes para a previsão
	E, finalmente, o impacto e a viabilidade do projeto Por um lado, o projeto foi desenvolvido no código Python que é um software de código aberto, eu tenho usado o Google Colab E o que permite este tipo de desenvolvimento é diminuir a carga de trabalho de profissionais de saúde, neste caso indicados os profissionais radiólogos dos hospitais É uma ferramenta de apoio clínico
	E sempre tem que priorizar o critério médico antes que a classificação realizada por esses modelos. Alvaro, você já passou... vai por 12 minutos, vai terminando Sim, esta é a última diapositiva Como linhas de investigação futuras, eu marquei três Por um lado, a evolução deste modelo para a classificação multiclasse
	para que seja capaz de classificar diferentes fases da enfermedade Que não se centre só em discriminar entre pacientes com demência e sem demência mas que seja capaz de diferenciar diferentes bases Por outro lado, integrar imagens tridimensionais para que nos dê outra visão e seja capaz de...
	de marcar aquelas zonas mais relevantes para a classificação e, finalmente, explorar outro tipo de metodologias específicas para os transformadores de visão.
	E já, com isto, já havia terminado Muito bem, Álvaro, muitíssimas graças Bom, dou passo a Wolfram para... para que inicie a tanda de perguntas. Muito obrigado, Álvaro. Parabéns, Álvaro Buitrago, porque, francamente, é um projeto muito útil para uma sociedade
	maior, como a espanhola, e isso é uma doença de maiores. Então, tem muito sentido social e econômico. Agora, lendo-me com carinho o seu trabalho, me surgiram algumas perguntas. E vou tentar apontar-me a não mais de cinco minutos, então eu lhe peço... que sejam expostos nas respostas. Há três que me surgem da leitura e dois conceptuais. Em função de como for o tempo, tentarei formular-os. A primeira tem a ver com a metodologia e a agrupação das classes. Inicialmente, você tinha três classes de imensidão.
	leve, muito leve e moderada, que me pareceu muito interessante, mas você a transformou em um modelo binário, não é? E eu queria perguntar em que medida você acha que está... Simplificação pode mascarar a capacidade que tem o Transformer de detectar patrões sutis, como vimos nas fotos, que a rede neuronal biológica do cérebro com a demência se ia ramificando.
	Sobretudo em etapas muito tempranas, na fase muito leve, que nos calçamos Dizemos demência, não demência, mas parecia interessante isso de muito leve Como você acha que isso pôde afetar, mascarar a capacidade do Transformer para detectar esses patrões sutils? Sim, eu acho que, no final, esta...
	Essa adaptação do Transformer que eu fiz, vamos, o tema de dividir entre apenas duas classes foi por simplicidade, mais do que nada por... por simplificar um pouco o problema, já que eu não tinha muito tempo para realizar o trabalho. Então, sim, eu acho que obviamente foi afetado para...
	Porque eu acho que o modelo teria sido capaz de discriminar melhor Neste caso, vendo as imagens, sim que poderia... Poderia ter classificado melhor os diferentes estádios de demência, sem dúvidas Estou absolutamente convencido disso Vale, perfeito Agora, comentava-se o mecanismo de autoatenção de Baswani, baseado no Query Key Value. Você pode explicar com simplicidade?
	Este mecanismo, o que vem a nos dizer é que se basa na linguagem... modelos de linguagem de processamento natural E o que você faz é ver comparar as diferentes zonas da imagem para ver como são parecidas entre si. surgiu com o processamento de língua natural para ver como as palavras são parecidas entre si Mas neste caso...
	o que a aplicação é na imagem de ressonância magnética cerebral.
	Bom, a query seria como a pergunta que faríamos em uma biblioteca, o key, a chave, seria, digamos, o texto que está no lombo do livro. e o valor seria a resposta mais cercana que dentro do livro. Se aproximarmos a um visual transformer, o bit que você usa, a query continua sendo plantear uma imagem parecida.
	que buscamos, em seu caso, demência, e depois seria localizar com a chave Tudo isso são tensores ou matrizes, basicamente, e no final o mecanismo de Baswani o que assina é uma probabilidade com a função de ativação softmax, não é outra coisa Essa é a importância que se lhe está dando
	O key é buscar, digamos, de todas as fotos, a que mais se parece em quanto a categoria, e o value é buscar dentro da foto o maior dos pares. Em seu caso, você nos mostrou os erros de classificação com o recall e a precision E depois você falou sobre a deflactação de ambos, que é o F1-score Para você, o que é mais importante nesse problema, o recolhecimento ou a precisão? Nesse problema, vamos, eu acho que em todos os problemas de classificação...
	médicos, eu acho que o mais importante é o recall, porque no final é o que determina que um paciente, que pode detectar corretamente a demência Porque estão vendo os verdadeiros positivos Perfeito. E nesse caso, por que você não usou o F2 ao invés do F1?
	Bem, na verdade, eu não me plantei em nenhum momento Não há nenhum problema. O F1 é uma deflatação desses dois índices, do recall e da precisão Mas o F2 dá mais importância ao recall, como é muito mais importante no seu caso clínico, evidentemente Então, acho que tem mais sentido E última pergunta, que não quero sair O tema... O tema da explicabilidade está muito legal Poderias explicar simplesmente a diferença entre o GradCAM e o LIME?
	Sim, o GradCAM... vamos ver...
	No GraphCam, o que está baseado é nos gradientes da imagem Então o que ele indica é... digamos, a relevância que cada zona da imagem tem na classificação Enquanto que o LIME se basa em dividir as imagens em... em superpíxeles de forma local e analisa a influência direta da probabilidade
	de que pertenezca a uma determinada classe.
	Bom, é um idioma escuro, mas não está mal a resposta, ok? Ou seja, o GradCAM basicamente se basa no descenso do gradiente E você chegou a comentar muito bem que são os Future Maps Ou seja, como você vai... Resumindo, simplificando, em diversos níveis de abstração Versus o Lime, que o que faz é que te tira um pedaço de uma foto Imagina que tiramos as orelhas na foto do gato Para saber se isso é ou não importante, essa é a diferença Por isso...
	Tem resultado muito curioso, de fato, já o deixo como uma frase e não pergunto. O modelo base de Bit utilizado foi pré-entrenado com um ImageNet, se faz transfer learning, imagens do mundo real em color. Você utiliza IMRs, então isso vai em gris. Então, claro, eu gostaria de saber que estratégias de métricas você usou para garantir que o modelo estrangeiro...
	características de doenças reais e não artefatos de pré-processamento ou de data augmentation que nos has contado Mas, bom, eu não quero mais sair de Libras, não te lavo. Álvaro, te peço a palavra, não quero mais chupar. Obrigado, Wolfram. Bom, Álvaro, parabéns pela apresentação e pelo TfM. Muitas das perguntas foram formuladas por...
	Por Wolfram E... Mas bem, tenho aqui alguma coisa que gostaria de comentar Pergunta Como você fez o split do dataset? O que você tem em conta para isso? Bom, o que eu fiz para dividir o dataset Na fase de treinamento, prova e validação, não é? Sim, sim, sim
	Minha pergunta é se você tem considerado algum critério concreto, ou seja, de negócio ou de conhecimento da matéria, ou seja, se você tem em conta algum critério para fazer esse split Não, realmente o que eu fiz foi uma divisão pura dos dados E vamos, não o indiquei na apresentação, mas...
	Eu dividi um 70% para dados de treinamento, um 15% para validação e o outro 15% para provas Vale, se te ocorre que podrias ter algum tipo de fuga de dato nesse tipo de split que haces? Onde você poderia identificar ou que possível fuga de dados você poderia ter aí?
	Que se te venha a cabeça
	Você pode ter imagens de um paciente que esteja no treinamento, no teste e em validação Então, se o modelo descobre características concretas desse paciente, seja pelo cérebro dele, seja pelo que for, de certa forma, o modelo está... sobreestimando a cura-se e no seu caso, o recolhimento concreto Então, o seu, e isso é muito importante quando está analisando imagens médicas
	ou temas de tipo médico, é tentar evitar esse tipo de leakage Então, se suele ter em conta uma agrupação também por pacientes Ou seja, você tem que fazer uma agrupação por pacientes E fazer esse split de forma que o modelo não seja capaz de generalizar a outros pacientes Incluso, poderias fazer
	mais agrupações, por hospital, por exemplo, por região, para que o modelo seja capaz de generalizar não tenha essas propriedades de generalização Depois também me resulta um pouco... o TFM poderia haver... lucido mais se fossem consideradas as quatro classes, essa sutileza delas que haverá a Warfram, do detector, de...
	de moderação do Alzheimer, ao invés de dizer cara ou cruz, você tem Alzheimer ou não Então, isso que você comentou, por falta de tempo Havia sido um pouco mais claro se você tivesse feito essa classificação multiclasse Por que você comparou com uma CNN tão simples?
	Bom, eu queria refletir de alguma forma como o Vision Transformer... é melhor classificando, na verdade eu poderia ter escolhido uma renda urbana um pouco mais complexa Eu só queria refletir como o Vision Transformer é capaz de melhorar os resultados de uma rede neuronal fácil
	Isso está perfeito, o fato de você ter selecionado uma baseline para saber se o seu modelo está melhorando ou melhorando em relação a o que, ou o seu modelo está me predicindo bem em relação a o que, então está bem Mas colocado a ter uma baseline, tome uma ResNet ou uma ImageNet, algo um pouco mais moderno que dentro de que seja uma CNN, que não seja um Transformer, mas que seja uma CNN
	Uma das últimas que eu, no meu curso, não me lembro se você estava no meu curso ou não, eu falei sobre a história da visão de computadoras e eu expliquei a competição da ImageNet até chegar às últimas redes neuronais, que eram convolucionais, que batiam as mais simples Então, isso poderia ter sido...
	Eu poderia ter tido isso em conta, o fato de eu ter tomado um modelo baseline, isso está muito bem Ok, quantas imagens em total você tinha? O dataset tinha 6.000 imagens, certo? Sim, 6.400 Vale, vale, vale, vale, não está mal o número, mas bem... Sim, seria um pouco curto Sim, sim, e isso é devido ao dataset, que não foi capaz de encontrar um dataset...
	mais numeroso ou por processamento, porque todos estes cálculos, como você fez? Você fez em local ou...? Sim, eu fiz em Google Colab Utilizando, sim, a TPU E, sim, estive procurando mais datasets, mas eram imagens que não eram tão boas para... Para este problema
	Bem, Álvaro, eu por minha parte, nada mais. Parabéns por ter chegado até aqui, e as notas sairão na semana... em uma semana ou algo assim, ok? Ok, perfeito Muito bem, muito obrigado Muito obrigado a todos Até mais Parabéns, obrigado
</content>
</page>
