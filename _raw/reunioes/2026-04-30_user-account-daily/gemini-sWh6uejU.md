# ð Observações  

 abr. 30, 2026

## \[User Account\] Daily

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com)

Anexos [\[User Account\] Daily](https://calendar.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjA0MzBUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit)

  
  

### Resumo

Reunião abordou desafios de integração com fornecedores e priorização do fluxo de vistoria via Nimblo.  
  
**Desafios com fornecedores atuais**  
Dificuldades técnicas com Autovist e Planetum impactam o desenvolvimento. Equipe prioriza a vistoria sobre a autenticação.  
  
**Transição para Nimblo**  
Decisão de transição para Nimblo visa melhorar organização e suporte técnico. Equipe avalia integração via iFrame ou captura própria.  
  
**Alinhamento interno de fluxo**  
Sessão agendada para consolidar dúvidas técnicas de desenvolvimento. O objetivo é garantir clareza antes das reuniões com fornecedores.

  
  

### Próximas etapas

  - \[Thiago Kido, David Alves Pereira\] Desenhar Fluxo: Utilizar reunião de refinamento para juntar as pontas. Projetar fluxo de vistoria usando as ideias discutidas.
  - \[David Alves Pereira\] Investigar Autenticação: Realizar spike para investigar autenticação. Criar documentação das atividades necessárias e estimar o tempo.
  - \[Lucas Souza\] Validar Contrato: Enviar email para a equipe de Formalização sobre status contratual da Planetum. Verificar necessidade de manter o fornecedor como fallback.

  
  

### Detalhes

  - **Status do Acesso e Portal**: Lucas Souza relatou que o acesso ao portal ainda não está liberado, embora tenha sido aprovado por duas pessoas, e que a etapa pendente é apenas o acionamento do botão pela equipe. Em resposta à falta de um manual para o portal e para otimizar o tempo, Lucas Souza enviou um e-mail solicitando uma reunião com a equipe de desenvolvimento para obter assistência.
  - **Questões Técnicas com Fornecedores (Webhook e iFrame)**: Lucas Souza e Thiago Kido discutiram a ausência de documentação sobre o iFrame e o retorno de um fornecedor sobre o webhook. O fornecedor informou que o web hook não terá alteração, e a orquestração da regra de negócio após o recebimento de atualizações (como a finalização das fotos) será de responsabilidade da equipe.
  - **Reunião de Refinamento e Fluxo de Vistoria**: David Alves Pereira e Thiago Kido concordaram em utilizar a reunião de refinamento da tarde para alinhar o fluxo de vistoria em desenvolvimento. A intenção é consolidar as dúvidas e o desenho do fluxo para ter clareza antes de contatar os parceiros. Lucas Souza informou que solicitou uma reunião com o fornecedor para a próxima semana, visando obter apoio para resolver um erro 500 no ambiente de homologação e discutir ajustes.
  - **Comunicação Ineficaz da Planetum**: Lucas Souza expressou frustração com a comunicação da Planetum, que respondeu a um pedido de documentação técnica com um e-mail comercial propondo "estreitar o relacionamento". Andre Da Silva Cardoso compartilhou uma experiência semelhante com outro fornecedor, a NIB/Nava, destacando a dificuldade de lidar com intermediários de vendas que carecem de conhecimento técnico, o que levou à sugestão de envolver o chefe da equipe de engenharia em futuras reuniões.
  - **Investigação da Comunicação por SMS e Fornecedores**: Thiago Kido detalhou os esforços para encontrar documentação e acesso aos portais dos fornecedores, como o portal de homologação da Autovist e o swagger da Planetum. A investigação sobre o envio de SMS revelou que, embora um colega tenha sugerido que a BU enviava a comunicação, os testes indicaram que o SMS foi recebido e, portanto, enviado pela Autovist, apesar de o fluxo testado ter falhado.
  - **Necessidade de Acessos de Administrador e Status da Planetum**: Thiago Kido explicou que a equipe entrou na "saga" de pedir acesso de administrador em produção para a Autovist para tentar desabilitar o envio de SMS. Lucas Souza confirmou que a documentação da inspeção menciona um portal de homologação da Planetum, mas a incerteza sobre a continuidade do contrato da Planetum foi levantada.
  - **Priorização da Vistoria sobre Autenticação**: David Alves Pereira confirmou o recebimento da informação de que as atividades relacionadas à autenticação estavam finalizadas do lado do fornecedor Aristóteles. No entanto, a equipe concordou que a vistoria deve ser a prioridade, e a investigação sobre autenticação só será retomada se o trabalho com a vistoria não evoluir após o encontro com os fornecedores.
  - **Discussão sobre Ferramentas de IA no Desenvolvimento**: David Alves Pereira, Thiago Kido e Lucas Souza conversaram sobre o uso de ferramentas de IA, como o Cloud e o Git, para tarefas de codificação e análise de documentação. Lucas Souza afirmou que não digita mais nada e prefere usar o Cláudio, mesmo que demore mais para orientá-lo.
  - **Avanço com o Novo Fornecedor Nimblo**: Lucas Souza confirmou que a equipe está considerando descartar a Planetum e está em negociação com um novo fornecedor, a Nimblo, que é visto como mais organizado. A Nimblo permite que a equipe faça a captura de imagens e avaliações de IA por meio de API ou do próprio portal de operações, o que é um objetivo da equipe, e Lucas Souza tem uma reunião para avançar na implementação.
  - **Próximos Passos na Implementação da Vistoria**: A implementação do novo fornecedor, Nimblo, pode levar a uma investigação adicional para integrar a nova esteira, que é considerada diferente da Autovist. A equipe discutiu as duas opções de implementação com a Nimblo: utilizar o capturador de imagem deles via iFrame ou desenvolver um capturador próprio com um teste A/B.
  - **Expectativas de Suporte e Qualidade do Fornecedor**: David Alves Pereira mencionou a importância de que a qualidade do suporte seja mantida após a contratação, citando experiências anteriores onde a documentação inicial era boa, mas o suporte após o lançamento se tornou "horrível". Lucas Souza reforçou a expectativa de que a Nimblo, que parece mais organizada, mantenha a qualidade do serviço.
  - **Compromissos Finais**: A reunião foi concluída com a confirmação de que o horário da tarde será dedicado ao mapeamento de dúvidas para serem levadas aos fornecedores. A expectativa é ter a reunião com os fornecedores no início da próxima semana.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=hXoNNx3YorSUVqDXXZRJDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis