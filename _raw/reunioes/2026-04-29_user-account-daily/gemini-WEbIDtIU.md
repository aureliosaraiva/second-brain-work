# ð Observações  

 abr. 29, 2026

## \[User Account\] Daily

convidado [User Account Squad](mailto:user-account-squad@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com)

Anexos [\[User Account\] Daily](https://calendar.google.com/calendar/event?eid=b3VxYm5xajkyMTIzaW1xa2t0ZzRsdHJhOWNfMjAyNjA0MjlUMTMzMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Anotações do Gemini](https://docs.google.com/document/d/1WuPBMUSMKLrbQ0JF4kYn3whi9nLFFcb8xcinPzyWiOI/edit?usp=meet_tnfm_calendar) [Notes - \[User Account\] Daily](https://docs.google.com/document/d/1CKmKn-vhMbC1KEI5zNZjOKisASj-3RWJvwI1_pEA2lc/edit)

  
  

### Resumo

Reunião abordou correções técnicas, desafios de integração com parceiros e definição de fluxos para vistorias automotivas.  
  
**Correção OTP e Integração**  
Correção de validação OTP implementada via formato internacional de telefone. Equipe discute evitar SMS automático dos parceiros para centralizar o link de vistoria.  
  
**Fluxo de Vistoria Assíncrono**  
Implementação de polling confirmada para gerenciar conclusão externa de vistorias. Sistema identificará status de vistoria concluída para evitar novas solicitações indevidas.  
  
**Gestão Backoffice e Processos**  
Definida separação entre telas de visualização e gerenciador de atividades. Regras de pendência seguirão o modelo MDO vigente com suporte a refluxo de vistorias.

  
  

### Próximas etapas

  - \[Lucas Souza\] Cobrar Documentação: Enviar novo e-mail aos parceiros; Solicitar ajuda de Dalton na cobrança da documentação.
  - \[David Alves Pereira\] Atualizar Layout: Remover botões de ação do layout Detalhes da Proposta; Manter apenas visualização.
  - \[Erika Miwa Takahama\] Organizar Visualização: Organizar documentação e visualizações para clareza; Esclarecer gerenciador de atividades.
  - \[David Alves Pereira\] Investigar Informações: Buscar link da proposta e laudo de vistoria; Entender de onde obter estes dados.
  - \[Lucas Souza\] Conferir Processo: Olhar vídeo MDO sobre pendências e refluxo; Confirmar detalhes do processo para Thiago.

  
  

### Detalhes

  - **Atualização da Tarefa e Correção de Validação de Telefone no OTP**: David Alves Pereira compartilhou a conclusão de uma tarefa relacionada à correção de um erro na validação de telefone no OTP, que afetava clientes mais antigos. O problema ocorria porque a validação de telefone no OTP depende da presença de um número de telefone na autenticação, e a atualização para a V2 do PESON exigia o formato internacional (+55), que estava ausente na autorização. A correção envolveu adicionar o código +55 para se adequar ao formato universal de código de telefone.
  - **Dúvidas sobre o Envio de SMS ao Cliente e Inspeção**: David Alves Pereira levantou dúvidas sobre o processo de inspeção e a possibilidade de o cliente receber um SMS com o link de vistoria, o que poderia atrapalhar a experiência do componente. Eles discutiram que o envio da mensagem não é feito pela equipe, mas sim pelo fornecedor (Planetum e Autovist), e a incerteza reside em como evitar o envio do SMS, garantindo que o link retorne para a equipe para disponibilização na tela. A equipe precisa de validação para saber se é possível apenas receber o link sem o envio do SMS.
  - **Comportamento do Sistema em Caso de Acesso Externo do Link**: A equipe discutiu as consequências caso o cliente receba o link por SMS e inicie a vistoria por fora do componente. Thiago Kido afirmou que, embora não seja o ideal, se o cliente concluir a vistoria externamente, o parceiro deverá notificar a atualização para o serviço de inspeção, e o componente deve buscar o dado e informar que a vistoria já foi concluída, um comportamento que precisa existir mesmo se a vistoria for feita dentro do componente. Eles também consideraram a necessidade de garantir que o cliente não possa iniciar uma nova vistoria após a conclusão, sugerindo que o componente deve identificar que a vistoria já foi feita.
  - **Mecanismos de Redirecionamento e Controle de Fluxo**: Erika Miwa Takahama sugeriu que a equipe precisará de um mecanismo para lidar com o cliente que volta ao componente após finalizar a vistoria, possivelmente através de redirecionamento para o \*hub\* ou bloqueando a entrada, mesmo que o orquestrador já lide com o fluxo de \*steps\*. David Alves Pereira mencionou que o orquestrador faz o redirecionamento com base no \*step\* atual, mas a equipe precisaria definir como lidar com o status da vistoria, que possui duas etapas: finalização na plataforma do parceiro e análise interna. A necessidade de tratamento adicional depende se o botão de iniciar a vistoria permanecerá habilitado após a finalização.
  - **\*\*Desafios da Comunicação Assíncrona e a Necessidade de \*Polling\*\*\***: David Alves Pereira descreveu o problema do fluxo não ser síncrono e a dificuldade de lidar com o link recebido por SMS, indicando que a equipe teria que implementar um mecanismo de \*polling\* (requisições constantes) para verificar se o cliente realizou a vistoria por SMS para finalizar o fluxo na tela. O problema de o cliente começar a vistoria em dois locais simultaneamente foi levantado, embora testes anteriores mostrem que o mesmo link atualiza o progresso. Lucas Souza ficou responsável por reenviar um e-mail aos parceiros e entrar em contato com Dalton para pressionar por uma resposta, visto que não receberam a documentação.
  - **\*\*Entendimentos sobre as Telas do \*Backoffice\*\*\***: David Alves Pereira levantou dúvidas sobre as ações no \*Backoffice\*, como o que deve ocorrer ao clicar no botão "aprovar". Erika Miwa Takahama explicou que haverá duas plataformas: uma para visualização (\*Busca de Propostas\*) e outra para tarefas manuais (\*Gerenciador de Atividades\*), sendo que a última, que envolverá a vistoria, ainda precisa ser construída pela equipe CJ Tools. Ficou definido que a tela \*Detalhes da Proposta\* será apenas para visualização de layout, sem ações, enquanto a \*Gerenciador de Atividades\* terá as ações e a implementação dependerá do CJ Tools.
  - **Processo de Análise e Pendência de Vistoria (MDO)**: Erika Miwa Takahama explicou que o comportamento de aprovar, reprovar ou colocar em pendência (\*penciar\*) a vistoria seguirá a regra atual do MDO. O processo de colocar em pendência é o mais complexo, pois pode gerar uma nova vistoria (e.g., se as fotos não estiverem legíveis, exigindo vídeo 360), o que exigirá separação e maior atenção no desenvolvimento. Lucas Souza confirmou que o envio do link em caso de pendência é feito pelo portal do parceiro, e o link de refluxo para a segunda vistoria é o mesmo do primeiro, pelo menos no caso da Autovist.
  - **Próximos Passos e Dúvidas Finais**: A equipe concluiu que a criação de uma nova vistoria em caso de refluxo não deve ser problemática, pois o parceiro, ao receber a mesma Lap e placa, devolve a mesma vistoria existente, sem criar uma nova. Eles definiram que será necessário um tratamento no \*front-end\* para lidar com o \*status\* de refluxo, direcionando o cliente para o link de vistoria. O próximo passo é resolver as dúvidas pendentes com a Autovist e Planetum (via documentação) para dar seguimento ao desenvolvimento e refinamento das histórias.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=6ayA0f9DlEa2QeaNM0OyDxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis