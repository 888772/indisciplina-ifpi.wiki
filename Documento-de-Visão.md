# 1. Escopo do Projeto
A gestão de infrações disciplinares no ambiente escolar é um processo crítico que envolve alunos, responsáveis, professores, coordenação e direção. Atualmente, esse processo ocorre de forma fragmentada, manual e com baixa rastreabilidade, gerando atrasos, falhas de comunicação e dificuldade no controle de reincidências.

Este documento apresenta a visão do Sistema de Gestão de Infrações Escolares, cujo objetivo é informatizar e padronizar esse processo, garantindo transparência, agilidade e confiabilidade.

# 2. Problema
## 2.1 Instrução do Problema
|   |   |
|---|---|
|**O Problema é:**| Comunicação da instituição com os pais ou responsáveis sobre as indisciplinas de seus filhos|
|**O que afeta:**| O acompanhamento dos pais ou responsáveis sobre o comportamento dos alunos|
|**O impacto do problema é:**| Os alunos não são penalizados por suas indisciplinas, por causa da falta de comunicação|
|**Uma solução seria:**| Criação de um app para comunicação com os pais|

## 2.2 Problemas a Serem Resolvidos
|Problemas|Descrição|
|---|---|
|**Comunicação**|bot no whatsapp ou o app para informar aos pais no caso de uma medida disciplinar ou suspensão|
|**Falta da centralização de registros**| os registros serão centralizados no app para facilitar na criação de relatórios|
# 3. Descrição da Parte Interessada e do Usuário
## 3.1 Resumo das Partes Interessadas

|Nome|Descrição|Função|
|---|---|---|
|**Time de Gerenciamento**|Grupo de Desenvolvimento|Gerenciamento de projeto e dos membros do time de desenvolvimento, assim como contato com o cliente para definição de requisitos.|
|**Pais ou Responsáveis**|Responsáveis legais pelos alunos, que precisam acompanhar o comportamento dos filhos.|Receber notificações automáticas sobre ocorrências disciplinares e acompanhar a conduta do aluno em tempo real.|
|**Coordenação**|Gestores responsáveis pelas ações administrativas e disciplinares da escola.|Registrar ocorrências, acionar o sistema de comunicação, aplicar penalizações e consultar relatórios.|
|**Direção de Ensino**|Setor responsável pelo acompanhamento pedagógico, disciplinar e pela organização das atividades escolares. Supervisiona coordenações, docentes e o cumprimento das normas institucionais.|Monitorar e validar registros disciplinares; analisar penalizações mais graves; supervisionar o uso do sistema; gerar relatórios institucionais; garantir que os processos disciplinares sigam a Organização Didática do IFPI.|
|**Direção Geral**|Administração máxima do campus, responsável por decisões institucionais e pelo cumprimento das políticas acadêmicas e administrativas.|Analisar casos disciplinares críticos; autorizar suspensões e cancelamentos de matrícula; supervisionar o funcionamento geral do sistema; acessar relatórios estratégicos para tomada de decisões.|
|**Professores**|Docentes que acompanham o aluno no cotidiano escolar.|Registrar advertências e ocorrências disciplinares para agilizar o processo de comunicação com os responsáveis.|

## 3.2 Resumo dos Usuários

|Nome|Descrição|
|---|---|
|**Alunos**|Terão acesso ao próprio histórico de infrações disciplinares, podendo acompanhar seu comportamento e penalizações.|
|**Pais ou Responsáveis**|Acompanharão as ocorrências disciplinares e receberão notificações imediatas sobre indisciplinas.|
|**Professores**|Utilizarão o sistema para registrar ocorrências de forma rápida e prática.|
|**Coordenação**|Farão a gestão das ocorrências, penalizações e relatórios.|
|**Direção de Ensino**|Utilizará o sistema para validar penalizações, acompanhar relatórios gerais de disciplina e supervisionar o cumprimento das normas institucionais.|
|**Direção Geral**|Terá acesso aos registros completos, relatórios institucionais e poderá validar penalizações graves, como suspensão ou cancelamento de matrícula.|
# 4. Visão Geral do Produto
## 4.1 Perspectiva do produto
O sistema sugerido funcionará como um instrumento digital de comunicação escolar, com o objetivo de aprimorar a relação entre a instituição de ensino e os responsáveis.  Ele é um bot para whatsapp integrado ao SUAP, possibilitando o envio automático, ágil e seguro de notificações de incidentes disciplinares.
 
O produto atuará como um elo entre os registros escolares e os responsáveis, assegurando que toda ocorrência gerada pelos docentes ou pela coordenação seja prontamente informada ao responsável, reforçando a colaboração entre família e instituição de ensino.
 
Além disso, o sistema do SUAP terá um lugar administrativo para que a equipe escolar possa gerenciar, consultar e elaborar relatórios a respeito das ocorrências registradas.
## 4.2 Resumo dos Recursos
O sistema oferecerá funcionalidades para diferentes perfis de usuário:

* **Professores**: poderão registrar ocorrências disciplinares de forma simples e rápida.
* **Coordenação**: terão controle sobre os registros de adivertencias orais, podendo editar, excluir e gerar relatórios.
* **Direção de Ensino**: terão controle sobre os registros de adivertencias orais, escritas e suspenções, podendo editar, excluir e gerar relatórios.
* **Direção Geral**: terão controle sobre os registros de cancelamento da matrícula, podendo editar, excluir e gerar relatórios.
* **Pais/Responsáveis**: receberão notificações imediatas sobre o comportamento dos alunos, via aplicativo ou WhatsApp.
* **Alunos**: terão acesso ao próprio histórico de ocorrências, promovendo transparência e incentivo à boa conduta.
* **Time de Gerenciamento**: será responsável por administrar o projeto, acompanhar o desenvolvimento, garantir o cumprimento dos requisitos e realizar comunicação contínua com o cliente para alinhamentos e validações.

# 5. Recursos do Produto (Funcionalidades)
|Requisito|Descrição|
|---|---|
|**Registro de ocorrências**| O sistema permitirá o registro de ocorrências disciplinares, como atitudes inadequadas ou faltas. O registro incluirá informações como data, descrição do ocorrido, e o responsável pelo evento.|
|**Notificar indisciplina**| Assim que uma ocorrência ser adicionada a um aluno, os pais ou responsáveis serão automaticamente notificados.|
|**Assinatura Digital**| Os Gestores, Alunos e pais poderão assinar digitalmente formalizar a penalidade.|
|**Penalização**| Após a direção ou coordenação analisarem a ocorrência, será possível aplicar uma penalização ao aluno. O grau da penalização e o tipo de punição (advertência, suspensão, etc.) serão selecionados pela equipe responsável e registrados no sistema, visíveis para os pais e para a própria instituição.|
|**Histórico de Ocorrências**|O sistema permitirá que pais, professores, coordenação e alunos visualizem o histórico completo de ocorrências disciplinares. Isso permitirá um acompanhamento contínuo e facilitará a análise do comportamento do aluno ao longo do tempo.|
|**Relatórios de Desempenho**|Além dos registros de indisciplina, seria interessante gerar relatórios mensais ou semestrais sobre o desempenho comportamental dos alunos. Esses relatórios poderiam incluir gráficos e comparações sobre o comportamento em sala de aula e medidas disciplinárias.|
|**Notificação de Reuniões ou Acompanhamentos**|Caso a escola precise realizar uma reunião com os pais sobre o comportamento de um aluno, o sistema pode enviar notificações para agendar reuniões presenciais ou virtuais, com a possibilidade de os pais confirmarem a participação.|
# 6. Casos de Uso
## 6.1 Diagrama de Casos de Uso
<img src="https://i.imgur.com/DDcmmyW.jpeg" alt="Diagrama">

## 6.2 Fluxo de Casos de Uso
**UC01 – Registrar Ocorrência Disciplinar**
**Ator Primário: Professor / Coordenação**
**Atores Secundários: Pais/Responsáveis (via notificação), Sistema de Comunicação Disciplinar**
**Pré-condição:**

* Pessoa autenticado no SUAP.

* Aluno selecionado existe no sistema.

**Fluxo Principal:**

1. O ator acessa o módulo de Registro de Ocorrência.

2. O ator seleciona o aluno e o tipo de ocorrência.

3. O ator descreve o ocorrido.

4. O ator confirma o registro.

5. O sistema salva a ocorrência.

6. O sistema aciona o UC02 (Notificar Indisciplina) via relação <<include>>.

7. O sistema exibe mensagem de sucesso.

**Fluxos Alternativos:**

* A1 – Dados incompletos: Sistema solicita correção.

* A2 – Falha na comunicação: Ocorrência é salva e o sistema agenda a notificação.

**UC02 – Notificar Indisciplina (<<include>> de UC01)**
**Ator Primário: Sistema**
**Atores Secundários: Pais/Responsáveis**
**Fluxo Principal:**

1. O sistema identifica o responsável do aluno.

2. O sistema deverá enviar notificações automáticas de ocorrência disciplinar em até 30 segundos após o registro, usando a API WhatsApp Cloud.

3. O sistema registra o log do envio.

**Fluxos Alternativos:**

* A1 – Número inválido: Sistema registra falha e informa a coordenação.

**UC03 – Aplicar Penalização**
**Ator Primário: Coordenação / Direção de Ensino / Direção Geral**
**Pré-condição:**

* Ocorrência disciplinar já registrada.

Fluxo Principal:

1. O ator acessa a ocorrência pendente.

2. O ator seleciona o tipo de penalização (advertência, suspensão etc.).

3. O ator confirma.

4. O sistema registra a penalização.

6. O sistema espera a assinatura (digital ou não) para aplicar a penalização.

5. O sistema atualiza o histórico do aluno.

**Fluxos Alternativos:**

* A1 – Penalização inválida: Sistema solicita ajuste.

**UC04 – Visualizar Histórico de Ocorrências**
**Atores: Professor, Coordenação, Direção de Ensino, Direção Geral, Aluno, Pais/Responsáveis**
**Fluxo Principal:**

1. O ator acessa o módulo de Histórico.

2. O ator seleciona o aluno (exceto alunos e responsáveis, que veem apenas o próprio histórico).

3. O sistema exibe a lista de ocorrências e penalizações.

**UC05 – Gerar Relatórios de Desempenho**
**Atores: Coordenação, Direção de Ensino, Direção Geral**
**Fluxo Principal:**

1. O ator acessa o módulo de Relatórios.

2. O ator seleciona o período (mensal/semestral).

3. O sistema processa os dados.

4. O sistema gera relatório com gráficos e métricas.

**UC06 – Notificar Reunião/Acompanhamento**
**Atores: Coordenação / Direção de Ensino / Direção Geral**
**Relacionamentos: <<include>> para UC07**
**Fluxo Principal:**

1. O ator cria uma convocação de reunião.

2. O ator adiciona data, assunto e aluno(s).

3. O sistema envia a notificação aos responsáveis.

4. O sistema aciona o UC07 (<<include>>).

**UC07 – Confirmar Participação na Reunião**
**Ator Primário: Pais/Responsáveis**
**Fluxo Principal:**

1. O responsável recebe a notificação da reunião.

2. O responsável clica no link ou responde ao bot.

3. O sistema registra a confirmação.

**Fluxo Alternativo:**

* A1 – Responsável recusa a presença: Sistema registra e notifica a escola.

**UC08 – Receber Notificação de Reunião**
**Ator Primário: Pais/Responsáveis**
**Descrição:**

Este caso de uso ocorre sempre que UC06 é executado.

**Fluxo Principal:**

1. Sistema envia a mensagem da reunião.

2. O responsável recebe a notificação no WhatsApp/App.

# 7. Restrições
## 7.1 Restrições de Design
|Funções|Descrições|
|---|---|
|Integração obrigatória com o SUAP|O sistema deve funcionar integrado ao SUAP, utilizando sua base de dados institucional, padrões de autenticação e permissões de acesso.|
|Interface compatível com dispositivos móveis| Como o público principal (pais, responsáveis e docentes) utiliza smartphones, o sistema deve ser responsivo ou possuir interface simplificada via WhatsApp.|
|Notificações automáticas sem intervenção manual| O design deve permitir que notificações sejam enviadas assim que uma ocorrência for registrada, sem etapas adicionais.|
|Simplicidade de uso| Professores e coordenação devem registrar ocorrências em poucos passos. O design deve evitar telas complexas ou excesso de informações.|
## 7.2 Restrições de Segurança
* Autenticação pelo SUAP:
Todos os usuários internos (professores, coordenação, direções) devem autenticar-se exclusivamente com a conta institucional SUAP.

* Privacidade de dados sensíveis:
Ocorrências disciplinares são dados privados do aluno, logo o sistema deve seguir a LGPD, garantindo:

    * Minimização de dados enviados aos responsáveis

    * Criptografia em trânsito e, se possível, em repouso

    * Restrição de acesso somente a perfis autorizados

* Logs obrigatórios:
Todas as ações (registro, edição e exclusão de ocorrências, envio de notificações, aplicação de penalidades) devem ser registradas em logs internos para auditoria.

* Controle de permissões:
Direção Geral, Direção de Ensino e Coordenação possuem níveis de acesso distintos, e o sistema deve impedir que usuários realizem ações acima de sua permissão.

* Proteção contra uso indevido do Bot:
O bot do WhatsApp deve enviar mensagens apenas para números cadastrados, prevenindo:

    * envio incorreto

    * spoofing

    * mensagens duplicadas

* Integridade dos dados:
Uma ocorrência não pode ser apagada sem justificativa e autorização adequada. Alterações devem ser rastreáveis.
## 7.3 Restrições de Metodologia (Processos e Ferramentas)

* Metodologia Ágil:
O projeto deverá seguir uma metodologia ágil (Scrum ou Kanban), com:

    * Sprints curtas

    * Reuniões de revisão

    * Backlog priorizado

* Ferramentas obrigatórias:

    * Git/GitHub ou GitLab para controle de versão

    * SUAP API (quando disponível) para integração

    * Ferramenta de gerenciamento: Jira, Trello ou GitHub Projects

    * Ferramentas de comunicação: WhatsApp Cloud API ou API de terceiros compatível

* Padronização de código:
O time deve seguir convenções de estilo (PEP8 para Python, por exemplo).

* Ambientes definidos:
O projeto deve ter:

    * ambiente de desenvolvimento

    * ambiente de testes

    * ambiente de produção

* Documentação contínua:
Toda entrega deve vir acompanhada de documentação mínima (ERs, diagramas, instruções para uso e API).

* Restrições de testes:
Testes devem ser realizados com dados fictícios, nunca com alunos reais, para evitar violação à LGPD.