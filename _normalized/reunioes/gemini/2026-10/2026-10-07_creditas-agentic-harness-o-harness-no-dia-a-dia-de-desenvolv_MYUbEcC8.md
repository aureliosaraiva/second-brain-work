---
title: "Creditas Agentic Harness: o harness no dia a dia de desenvolvimento"
date: 2026-10-07
datetime_madrid: "2026-10-07 21:00"
datetime_brt: "2026-10-07 16:00"
source: gemini-meet-notes
drive_id: 1A3Nw-iB1tFpDV3K9OYyO42MqQdMjRtLhCn-MYUbEcC8
drive_url: null
owner: daniel.goncalves@creditas.com
language: null
guests: [Adriano Takeshi Tanaka, Aleff Alves Porto, Ana Lucia, Andre Da Silva Cardoso, André Nery, Aurelio Saraiva, Benefits Engineering, Core Components - Orchestration, Core Components Contracts, Daniel Gonçalves, Daniely Luz Santos, Darlene Da Silva Coelho, Data Science Team, David Alves Pereira, Diego Bexa, Eduardo Dias, Eduardo Rodrigues Pereira, Eduardo Rosado, Evandro Chimatti de Camargo, Fabiana Casagrande Costa, Fabiana Mendes (Fabi), Felipe Regino, Fernando Matheus, Franciele Silva (Fran), Gabriel Da Costa Alves Junior, Gabriel Gomes Zaghetto, Gabriel Mocelin, Giovanna Almeida Sousa, Guilherme De Oliveira Ribeiro, Guilherme Ryu Kobori, Gustavo Reis, Hendry Steffens, Henrique Hideki, Ingrid Daniel, Ingrid Gabrielle de Lima, Ingrid Rodrigues, Ingrid Rosselis, Isabella Sakis, Italo Mendes, Janderson Martins, Jessica Bazilio, Jonas Araujo Ribeiro, Jonattas Pedroso, Julia Franco Grimaldi, Karla Andreza Pacheco, Karoline Benatti, Kauan Takeda, Larissa Castioni, Leandro Varella Tocachelis, Leonardo Goncalves Jorge, Livia De Oliveira Almeida, Lucas Roberto De Souza Silva, Luiz Morais, Maicon Barbosa Fiuza, Manoel Jose De Freitas Neto, Marcelo Lucio Onofre Nogueira, Marcelo Rodrigues (Marcelinho), Maria Eduarda Neves Correia, Mateus Malvar, Mateus Teixeira Castro, Matheus Albarello, Mathias Dantas, Natan Rodrigues De Oliveira, Paulo Haddad, Rafael Perez Xastre, Rafael Poltronieri Xavier Borges, Reginaldo Azevedo Junior, Renan Santos, Renata Dias Batista, Renato Rodrigo Chinaglia, Ricardo Tsuzuki, Roberta Samistraro Tomigian, Rodolfo Ferreira De Lima, Rodrigo Silva De Carvalho, Samara Ferreira Dos Santos, Tamires Silva, Thaina Matias Dos Santos, Thiago Batista Coutinho, Thiago Goncalves, Thyago Ranzula Nemeth, Tiago Alves Da Silva Villa, Vanderson Wilson Da Rosa Nunes, Victor De Macedo Leme, Vinny Albuquerque, Vivian Mayumi Yamassaki, Washington Da Silva Florentino, Wendel Tarlley, Willian Dos Reis, Yom]
absent: [Chinnon Santos, Danilo Chicale, Eduardo Costa, Eduardo Maçan, Felipe Dias, Henrique Luiz Sousa, Idamar Bochnia, Jefferson Schwantes, Katia Nakamura, Leandro Rasia, Leandro Zacarias, Murillo Sampaio Leite, Paola Oliveira Mota, Rafael Leonardo, Renato Filippelli, Ronaldo Dias, Tais Duarte, Vanessa Lima]
speakers: [Vanderson Wilson Da Rosa Nunes]
has_summary: true
has_transcript: true
transcript_words: 38
transcript_duration: null
raw: _raw/reunioes/2026-10-07_creditas-agentic-harness-o-harness-no-dia-a-dia-de-desenvolv/gemini-MYUbEcC8.md
raw_id: reu-2026-10-07-creditas-agentic-harness-o-harness-no-dia-a-dia-de-desenvolv
---

# Creditas Agentic Harness: o harness no dia a dia de desenvolvimento

## Resumo

Apresentação sobre o uso do Harness na engenharia com debates sobre versionamento

**Uso Prático do Harness**
Engenheiros apresentaram métricas de uso da ferramenta Harness e fluxos de desenvolvimento com inteligência artificial para automação de tarefas.

**Estudo de Caso e Gargalos**
Resultados do projeto BNDS Adapter demonstraram alta produtividade na geração de código, embora tenham evidenciado gargalos na revisão humana.

**Debate sobre Armazenamento**
Participantes discutiram a convenção de versionar artefatos de especificação no repositório de código e os riscos de obsolescência a longo prazo.

## Detalhes

- **Abertura e Contextualização da Reunião**: A reunião teve o objetivo de apresentar usos práticos da ferramenta Harness no dia a dia da engenharia, promovendo o compartilhamento de exemplos reais e fomentando melhorias, conforme introduzido por Daniel Gonçalves e Vanderson Wilson Da Rosa Nunes ([00:00:01](https://docs.google.com/document/d/1A3Nw-iB1tFpDV3K9OYyO42MqQdMjRtLhCn-MYUbEcC8/edit?ouid=108913238464406425154#heading=h.tz6z3vondag8)). Daniel Gonçalves abriu a gravação da sessão e destacou a importância de registrar os processos para consulta futura, enquanto Vanderson Wilson Da Rosa Nunes organizou a agenda para demonstrar o fluxo de trabalho adotado nos times de ecossistema automotivo.
  - **Contexto de Atuação e Métricas de Uso do Harness**: Vanderson Wilson Da Rosa Nunes apresentou seu escopo de atuação como engenheiro de pilha tecnológica no ecossistema automotivo, cobrindo três unidades de negócios (Auto Equity e Auto Fin, dividida em B2C e Centro de Custos) em quatro equipes diferentes. Nos últimos três meses, Vanderson Wilson Da Rosa Nunes integrou 167 solicitações de pull request, sendo 95% desenvolvidas com auxílio de inteligência artificial e 75% utilizando o Harness, com 11 delas executadas em modo totalmente autônomo.
  - **Etapas do Fluxo de Trabalho com o Harness**: Vanderson Wilson Da Rosa Nunes detalhou o fluxo de trabalho dividido em quatro etapas principais: entendimento do problema, planejamento, execução e entrega da pull request, além dos ciclos de revisão e produção. A fase inicial consome cerca de 70% do tempo de Vanderson Wilson Da Rosa Nunes, envolvendo investigações, refinamentos e alinhamentos com partes interessadas para evitar ambiguidades que gerem retrabalho.
  - **Comandos de Exploração e Criação de Issues**: Para investigações e dúvidas de negócio, Vanderson Wilson Da Rosa Nunes destacou o uso dos comandos de descoberta ("discover") e análise ("spike") para gerar documentações locais de hipóteses e riscos. Posteriormente, o comando criador de issues de produto ("product issue creator") é utilizado por Vanderson Wilson Da Rosa Nunes para padronizar a criação de tarefas no Jira, aplicando critérios de aceitação em formato estruturado.
  - **Planejamento de Execução e Validação pelo Grill**: Na fase de planejamento, o comando de plano ("plan") aciona agentes de especificação e clarificação, seguido automaticamente pelo comando de validação "grill", apontado por Vanderson Wilson Da Rosa Nunes como um dos recursos mais úteis para confrontar o plano com novos cenários e evitar falhas de concorrência. Vanderson Wilson Da Rosa Nunes e Ingrid Rosselis debateram o armazenamento desses artefatos de especificação, com Ingrid Rosselis sugerindo o uso de um repositório dedicado com o aplicativo Obsidian para reutilização, enquanto Vanderson Wilson Da Rosa Nunes prefere comitar os arquivos de plano e especificação diretamente no repositório de código para garantir histórico e auditoria.
  - **Execução de Tarefas e Revisão de Pull Requests**: Após o planejamento, o comando de tarefa ("task") executa a implementação e gera a pull request com um arquivo de status associado. A revisão humana consome cerca de 10% do tempo do fluxo, contando com o auxílio do comando de monitoramento ("babysit") para interagir com agentes revisores e resolver comentários automaticamente, embora a aprovação final e a responsabilidade técnica permaneçam estritamente humanas, conforme apontado por Vanderson Wilson Da Rosa Nunes.
  - **Estudo de Caso do Projeto BNDS Adapter**: Vanderson Wilson Da Rosa Nunes apresentou o caso prático do serviço "BNDS Adapter", desenvolvido integralmente com o Harness a partir de uma documentação de integração fornecida pelo Banco Nacional de Desenvolvimento Econômico e Social. O projeto utilizou especificações de produto ("PRDs") e gerou 9 especificações e 50 pull requests em ritmo acelerado, embora Manoel Jose De Freitas Neto tenha questionado sobre os impactos no tempo de revisão devido à formação de filas de pull requests.
  - **Desafios no Tempo de Revisão e Concorrência de Pull Requests**: Manoel Jose De Freitas Neto levantou dúvidas sobre como otimizar o tempo de subida das pull requests diante de gargalos de validação humana. Vanderson Wilson Da Rosa Nunes explicou que, apesar da alta produtividade na geração de código e da paralelização de até quatro tarefas simultâneas, a revisão humana e a validação paralela formam um afunilamento que pode levar até uma semana para o merge completo das pilhas de pull requests.
  - **Modo Autônomo e Aprendizados Práticos**: Em tarefas curtas, Vanderson Wilson Da Rosa Nunes utiliza o Harness em modo autônomo, utilizando arquivos de status para auditoria em caso de interrupções. Como principais aprendizados diários, Vanderson Wilson Da Rosa Nunes destacou que especificações incorretas geram implementações erradas, que o comando "grill" é indispensável para validações rigorosas, e que a qualidade da entrada de dados no repositório reflete diretamente na qualidade da saída gerada pelas ferramentas automatizadas.
  - **Debate sobre Armazenamento de Artefatos e Sustentabilidade a Longo Prazo**: Gustavo Bertolino questionou sobre a convenção de versionar artefatos de especificação no repositório de código e a sustentabilidade dessa prática em sistemas legados a longo prazo. Daniel Gonçalves ponderou sobre a falta de consenso de mercado quanto à permanência desses arquivos no repositório de código e o risco de alucinação de inteligência artificial no futuro com o acúmulo de documentações desatualizadas, sugerindo que políticas de higienização ou arquivamento serão necessárias.
  - **Encerramento e Próximos Passos da Agenda**: Daniel Gonçalves encerrou a reunião agradecendo a apresentação de Vanderson Wilson Da Rosa Nunes e reforçou que a agenda possui recorrência quinzenal para troca de experiências com o Harness. Para os próximos encontros, Daniel Gonçalves anunciou que serão apresentados novos comandos da ferramenta, como refinamento ("refinement") e protótipo ("prototype"), incentivando a equipe participante a explorar as funcionalidades previamente.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=dA6nREbZFU6U0Waw-6dIDxIQOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****
***

## Transcrição

*

 out. 7, 2026

## **Creditas Agentic Harness: o harness no dia a dia de desenvolvimento - Transcrição**

### **00:00:01**
**Vanderson Wilson Da Rosa Nunes:** Não, eu vou ter uma do agora que eu vou apresentar.

### **A transcrição foi encerrada após 00:00:54**
