---
title: "Arquitetura: Steering Committee"
date: 2026-08-06
datetime_madrid: "2026-08-06 15:05"
datetime_brt: "2026-08-06 10:05"
source: gemini-meet-notes
drive_id: 1rsgTZM0j7MyjY58NVnE-zEcRDJjGn1dNJn_wH0Izp1w
drive_url: "https://docs.google.com/document/d/1rsgTZM0j7MyjY58NVnE-zEcRDJjGn1dNJn_wH0Izp1w/edit?usp=drivesdk&ouid=108913238464406425154"
owner: eduardo.macan@creditas.com
language: null
guests: [Aurelio Saraiva, Eduardo Costa, Eduardo Maçan, Renato Zannon]
absent: [Ana Lucia]
speakers: []
has_summary: true
has_transcript: false
transcript_words: 0
transcript_duration: null
raw: _raw/reunioes/2026-08-06_arquitetura-steering-committee/gemini-wH0Izp1w.md
raw_id: reu-2026-08-06-arquitetura-steering-committee
---

# Arquitetura: Steering Committee

## Resumo

Reestruturação organizacional proposta e alinhamento estratégico para unificar a experiência do usuário e otimizar processos técnicos.

**Fragmentação e Gestão**
A estrutura atual de Users e Assets carece de propriedade clara, impactando a experiência transversal. A descontinuação da versão 1 de Persons foi definida para garantir consistência via versão 2.

**Desafios de Comunicação**
Preocupações com a falta de envolvimento transversal na gestão de consentimento e opt-in motivam uma validação estratégica futura. A diferenciação de tipos de comunicação é crucial para regras de negócio.

**Login e Futuro**
A descontinuação do login legado para integração direta no backend foi proposta para resolver problemas técnicos. Estruturalmente, um time de plataforma unificado visa padronizar serviços até 2027.

## Detalhes

- **Estrutura e Gestão de Times de "Users e Assets"**: Eduardo Maçan propõe a criação de um time dedicado para gerenciar a experiência de contas de forma transversal, argumentando que a estrutura atual está fragmentada e carece de um proprietário claro. O time de "Users e Assets", que anteriormente cuidava desse contexto, foi absorvido pelo time de orquestração devido à redução de pessoal, restando apenas uma pessoa, o que torna difícil a manutenção do contexto e a responsabilidade sobre a experiência na web e no aplicativo.
  - **Complexidade e Versionamento em "Persons"**: Aurelio Saraiva e Eduardo Maçan discutem a complexidade do contexto de "Persons" e o versionamento de dados. Eles esclarecem a diferença entre a versão V1 (legada, que cria ramificações separadas) e a versão V2 (incremental), afirmando que a V1 deve ser descontinuada em favor da V2 para garantir a consistência das edições de dados de usuários.
  - **Gestão de Consentimento e Opt-in**: Eduardo Maçan e Aurelio Saraiva expressam preocupação com a forma como o time de "Acquisition" está conduzindo a solução de gestão de consentimento e opt-in sem o envolvimento necessário do time de "Communication". Existe o receio de que uma solução isolada seja implementada sem considerar a transversalidade do tema e a necessidade de uma estratégia de longo prazo.
  - **Alinhamento Estratégico sobre Consentimento**: Renato Zannon contribui para a discussão destacando que o time de "Communication" estava desconectado da solução proposta e reforça a importância de diferenciar tipos de comunicação, como promocional, transacional e de cobrança, ao modelar regras de negócio. Como resultado, Eduardo Maçan planeja agendar uma reunião com as partes interessadas, incluindo o time de "Acquisition" (Carlos) e "Communication" (Washington), para validar a estratégia e decidir se a solução atual é adequada ou se requer ajustes.
  - **Problemas na Experiência de Login e Onboarding**: Renato Zannon relata uma queda significativa na conversão relacionada ao fluxo de login, apontando fricções entre os fluxos de web e aplicativo, além de problemas técnicos na identificação de usuários por e-mail, telefone ou CPF. Há uma percepção de que a interface de login atual, que deveria ser simples, está sendo subestimada e não atende adequadamente às regras de negócio.
  - **Descontinuação do Projeto de Login Legado**: O projeto responsável pela interface de login na web está abandonado há anos, sem commits recentes, e a responsabilidade pela sua manutenção ficou confusa entre times. Renato Zannon propõe descontinuar este projeto e integrar a interface de login diretamente ao backend de "Authentication", visando melhorar a manutenção e a consistência técnica, apesar de ir contra algumas diretrizes arquiteturais anteriores.
  - **Visão Estratégica para 2027**: Eduardo Maçan propõe reformular a estrutura organizacional até 2027 para recriar um time focado em "Users e Assets". O objetivo é ter um grupo responsável por olhar para a experiência do usuário de forma unificada em todos os canais (web, app, parceiros), superando o cenário atual onde a propriedade dos componentes de plataforma e da experiência do usuário existe apenas no papel, mas não na prática.
  - **Necessidade de Abordagem Transversal de Plataforma**: A discussão conclui que a fragmentação atual, onde diferentes times cuidam de originação e pós-originação, prejudica a experiência do cliente. Os participantes concordam que a solução ideal seria a existência de um time de plataforma que fornecesse SDKs para que outros times de produto pudessem consumir serviços de autenticação e atributos de usuário, garantindo uma experiência padronizada, similar ao modelo utilizado em experiências anteriores de sucesso.

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Ats_RKnqQPuvJMfbk9f8DxIQOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
