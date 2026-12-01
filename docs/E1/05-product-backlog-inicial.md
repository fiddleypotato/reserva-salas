# 05 — Product Backlog Inicial e Definition of Done

## 1. Product Goal e Governação do Backlog

**Product Goal (Objetivo do Produto):** Disponibilizar uma plataforma web centralizada e fiável para a instituição de ensino superior que permita a alunos, docentes e serviços administrativos consultar disponibilidades e gerir reservas pontuais de salas de estudo, laboratórios e auditórios, garantindo o controlo de acesso por perfil (RBAC), a eliminação total de conflitos de horário e a aplicação automática das regras de antecedência, quotas e prioridade.

O *Product Backlog* é um artefacto vivo, gerido e priorizado continuamente pelo **Product Owner** em alinhamento com o modelo **Iterativo e Incremental (Scrum + XP)**, obedecendo aos seguintes princípios:

* **Critérios INVEST:** Todas as histórias de utilizador são *Independentes*, *Negociáveis*, *Valiosas*, *Estimáveis*, *Pequenas (Small)* e *Testáveis*, redigidas sob a perspetiva de um ator humano no formato *Como [perfil], quero [objetivo], para [benefício]*.
* **Priorização MoSCoW:** Classificação em `Must Have` (núcleo indispensável do MVP), `Should Have` (regras de negócio críticas e prioridades), `Could Have` (automação avançada e refinamentos de usabilidade) e `Won't Have` (explicitamente fora do âmbito da versão atual).
* **Estimativa Relativa (*Story Points*):** Escala de Fibonacci (`3`, `5`, `8` pontos) baseada na complexidade técnica, esforço de implementação e risco associado.

---

## 2. Product Backlog Inicial Priorizado

| ID | Prioridade | Inc. | História de Utilizador | Critérios de Aceitação Verificáveis | Pts |
| :--- | :---: | :---: | :--- | :--- | :---: |
| **US01** | **Must** | Inc. 1 | **Como** utilizador (`Aluno`, `Docente` ou `Administrativo`), **quero** autenticar-me na plataforma com as minhas credenciais, **para** aceder exclusivamente às funcionalidades autorizadas para o meu perfil. | • Redirecionamento automático para o painel do perfil respetivo.<br>• Bloqueio de rotas não autorizadas com erro `HTTP 403`.<br>• Credenciais inválidas devolvem erro genérico em menos de $2\text{ segundos}$. | $3$ |
| **US02** | **Must** | Inc. 1 | **Como** membro dos Serviços de Gestão de Espaços, **quero** criar, editar e ativar/desativar salas, laboratórios e auditórios (nome, tipologia, localização, lotação e equipamentos), **para** manter o catálogo institucional atualizado. | • Exige código/nome único, tipologia válida e lotação máxima $> 0$.<br>• Espaços marcados como `Inativo` ou `Em Manutenção` deixam de aceitar novas reservas. | $5$ |
| **US03** | **Must** | Inc. 1 | **Como** utilizador autenticado, **quero** consultar a disponibilidade dos espaços filtrando por tipologia, data, horário, lotação mínima e equipamentos, **para** identificar rapidamente um local livre adequado. | • Resultados apresentados em menos de $2\text{ segundos}$.<br>• Distinção visual clara entre blocos livres, ocupados e bloqueados. | $5$ |
| **US04** | **Must** | Inc. 1 | **Como** aluno ou docente, **quero** reservar um espaço livre para uma data e bloco horário específicos, **para** garantir o local para a minha atividade académica. | • Controlo transacional impede sobreposições horárias, mesmo em pedidos simultâneos.<br>• Confirmação imediata e registo com estado `Confirmada`. | $8$ |
| **US05** | **Must** | Inc. 1 | **Como** utilizador autenticado, **quero** consultar o histórico/estado das minhas reservas e cancelar uma marcação ativa da minha autoria, **para** acompanhar os meus agendamentos e libertar espaços que já não necessito. | • Listagem separada de reservas futuras e passadas (`Confirmada`, `Cancelada`, `Sobreposta`).<br>• O cancelamento liberta o bloco horário no imediato e preserva o registo para auditoria. | $5$ |
| **US06** | **Should** | Inc. 2 | **Como** membro dos Serviços de Gestão de Espaços, **quero** que o sistema aplique automaticamente regras de antecedência e quotas diferenciadas por perfil, **para** assegurar uma distribuição justa entre alunos e docentes. | • **Alunos:** máximo de $2$ reservas ativas simultâneas, blocos até $2\text{ horas}$ e antecedência entre $24\text{ horas}$ e $14\text{ dias}$ (apenas salas de estudo e laboratórios elegíveis).<br>• **Docentes:** reservas entre $1\text{ hora}$ e $6\text{ meses}$ de antecedência em qualquer tipologia (incluindo auditórios). | $8$ |
| **US07** | **Should** | Inc. 2 | **Como** docente ou membro dos Serviços de Gestão de Espaços, **quero** sobrepor (preemptar) uma reserva ativa efetuada por um aluno com pelo menos $24\text{ horas}$ de antecedência, **para** garantir prioridade a aulas extraordinárias, exames ou eventos urgentes. | • Operação permitida apenas se faltarem $\ge 24\text{ horas}$ para o início da reserva.<br>• A reserva do aluno passa a `Sobreposta` (com registo de motivo e autor) e o espaço é atribuído ao novo requisitante. | $8$ |
| **US08** | **Should** | Inc. 2 | **Como** membro dos Serviços de Gestão de Espaços, **quero** bloquear períodos horários em qualquer espaço por motivos de manutenção, limpeza ou eventos institucionais, **para** impedir marcações em períodos indisponíveis. | • Impede novas reservas no intervalo bloqueado.<br>• Caso existam reservas prévias no período, o sistema alerta o operador para as cancelar ou reagendar. | $5$ |
| **US09** | **Should** | Inc. 2 | **Como** membro dos Serviços de Gestão de Espaços, **quero** configurar regras de cancelamento tardio e libertação automática de espaços, **para** desencorajar cancelamentos em cima da hora e evitar o subaproveitamento das salas. | • Cancelamentos efetuados abaixo do prazo regulamentar (ex.: $< 2\text{ horas}$ antes) ficam sinalizados como `Cancelamento Tardio` no histórico.<br>• O bloco horário fica imediatamente disponível sem intervenção manual. | $5$ |
| **US10** | **Could** | Inc. 3 | **Como** utilizador autenticado, **quero** receber notificações automáticas aquando da confirmação, cancelamento ou sobreposição de uma reserva minha, **para** ter garantia imediata do estado atualizado das minhas marcações. | • Envio despoletado automaticamente em menos de $1\text{ minuto}$ após o evento.<br>• Inclui espaço, data, horário, novo estado e motivo (em caso de sobreposição ou bloqueio administrativo). | $5$ |
| **US11** | **Could** | Inc. 3 | **Como** aluno ou docente, **quero** visualizar sugestões automáticas de espaços alternativos livres quando a sala pretendida estiver ocupada, **para** concluir a reserva sem repetir manualmente toda a pesquisa. | • Sugere até $3$ espaços livres com tipologia, lotação e equipamentos equivalentes no mesmo bloco horário.<br>• Permite iniciar a reserva diretamente a partir da sugestão. | $5$ |
| **US12** | **Could** | Inc. 3 | **Como** membro dos Serviços de Gestão de Espaços, **quero** gerir as contas e perfis dos utilizadores internos (`Aluno`, `Docente`, `Administrativo`), **para** assegurar o correto controlo de acesso lógico ao sistema. | • Permite ativar/desativar contas e atribuir ou alterar o perfil de acesso.<br>• Alterações de perfil refletem-se na sessão seguinte do utilizador. | $3$ |
| **US13** | **Won't** | — | **Como** membro dos Serviços de Gestão de Espaços, **quero** importar automaticamente grelhas de horários letivos semestrais fixos, **para** evitar o bloqueio manual das aulas regulares de cada semestre. | *Funcionalidade excluída do âmbito da versão atual.* | — |

---

## 3. Critérios de Aceitação Detalhados — Núcleo MVP (Formato BDD)

Para garantir a testabilidade integral do **Incremento 1 (MVP)**, detalham-se os cenários verificáveis (*Dado / Quando / Então*) das cinco histórias prioritárias:

### US01 — Autenticação e Controlo de Acesso por Perfil (RBAC)
* **Cenário 1 (Autenticação válida):** **Dado** que o utilizador possui uma conta ativa registada na base de dados, **quando** submete o identificador e palavra-passe corretos no formulário de *login*, **então** o sistema inicia a sessão autenticada e redireciona-o para o painel correspondente ao seu perfil (`Aluno`, `Docente` ou `Administrativo`).
* **Cenário 2 (Credenciais inválidas):** **Dado** que o utilizador introduz uma palavra-passe incorreta ou um identificador inexistente, **quando** tenta iniciar sessão, **então** o sistema recusa o acesso, não cria sessão e exibe uma mensagem de erro genérica em menos de $2\text{ segundos}$ sem expor detalhes internos.
* **Cenário 3 (Proteção de rotas por perfil):** **Dado** que um utilizador autenticado com perfil `Aluno` tenta aceder diretamente a uma funcionalidade exclusiva de `Administrativo` (ex.: criação de espaços), **quando** efetua o pedido HTTP, **então** o sistema bloqueia a operação e devolve erro de autorização (`HTTP 403`).

### US02 — Gestão do Catálogo de Espaços
* **Cenário 1 (Registo válido de espaço):** **Dado** que um utilizador `Administrativo` acede à gestão de catálogo, **quando** submete um novo espaço com código único, tipologia (`Sala de Estudo`, `Laboratório` ou `Auditório`), localização, lotação $> 0$ e lista de equipamentos, **então** o espaço é gravado com estado `Ativo` e fica visível nas pesquisas.
* **Cenário 2 (Validação de integridade):** **Dado** que o operador tenta criar ou editar um espaço com código duplicado ou lotação $\le 0$, **quando** submete o formulário, **então** o sistema rejeita a operação e assinala os campos inválidos.
* **Cenário 3 (Desativação / Manutenção):** **Dado** que um espaço existente é alterado para `Em Manutenção` ou `Inativo`, **quando** qualquer utilizador consulta disponibilidades futuras, **então** o espaço surge indisponível para novas reservas.

### US03 — Consulta de Disponibilidade de Espaços
* **Cenário 1 (Pesquisa com múltiplos filtros):** **Dado** que existem espaços ativos no catálogo, **quando** o utilizador autenticado seleciona uma data e aplica filtros de tipologia, lotação mínima ou equipamento, **então** o sistema apresenta a grelha horária dos espaços correspondentes em menos de $2\text{ segundos}$.
* **Cenário 2 (Distinção de estados):** **Dado** que um espaço possui reservas confirmadas ou bloqueios administrativos num determinado dia, **quando** a grelha é carregada, **então** os blocos livres, ocupados e bloqueados surgem visualmente diferenciados e os blocos indisponíveis não permitem seleção para reserva.

### US04 — Reserva Pontual de Espaço Livre
* **Cenário 1 (Reserva bem-sucedida):** **Dado** que um `Aluno` ou `Docente` autenticado seleciona um espaço ativo e um bloco horário livre, **quando** submete o pedido de reserva, **então** o sistema grava a marcação com estado `Confirmada`, bloqueia o intervalo no calendário e exibe o comprovativo em menos de $2\text{ segundos}$.
* **Cenário 2 (Prevenção de conflitos e concorrência):** **Dado** que dois utilizadores submetem simultaneamente pedidos de reserva para o mesmo espaço e intervalo horário, **quando** o sistema processa as transações, **então** apenas o primeiro pedido é confirmado e o segundo é rejeitado com mensagem de indisponibilidade, garantindo zero sobreposições.

### US05 — Consulta de Agenda/Histórico e Cancelamento de Reserva
* **Cenário 1 (Consulta do histórico pessoal):** **Dado** que o utilizador possui reservas efetuadas, **quando** acede à área "As Minhas Reservas", **então** o sistema lista as reservas ativas e o histórico passado indicando espaço, data, horário e estado (`Confirmada`, `Cancelada` ou `Sobreposta`).
* **Cenário 2 (Cancelamento de reserva ativa):** **Dado** que o utilizador possui uma reserva futura com estado `Confirmada`, **quando** aciona a opção de cancelamento e confirma a ação, **então** o estado da reserva muda para `Cancelada` no histórico e o respetivo bloco horário fica imediatamente livre para novos pedidos.

---

## 4. Planeamento Evolutivo por Incrementos (*Sprints*)

O desenvolvimento organiza-se em três ciclos incrementais que totalizam **$65\text{ Story Points}$**:

* **Incremento 1 — Núcleo Operacional / MVP (`US01` a `US05` — $26\text{ pontos}$):** Entrega a fundação arquitetural, autenticação e controlo de acesso RBAC, gestão do catálogo de salas/laboratórios/auditórios, pesquisa filtrada de disponibilidades, reserva transacional sem conflitos, consulta de reservas pessoais e cancelamento simples.
* **Incremento 2 — Regras de Negócio e Prioridades (`US06` a `US09` — $26\text{ pontos}$):** Implementa o motor de regras por perfil (quotas de reservas ativas, duração máxima e janelas de antecedência), preempção de reservas de alunos por docentes/serviços com $24\text{ horas}$ de antecedência, bloqueios administrativos de manutenção/eventos e políticas de cancelamento tardio.
* **Incremento 3 — Automação, Administração e Usabilidade (`US10` a `US12` — $13\text{ pontos}$):** Adiciona notificações automáticas de eventos de reserva, sugestões inteligentes de espaços alternativos equivalentes quando um horário está ocupado e administração de contas/perfis internos.

---

## 5. Definition of Done (DoD)

Uma história de utilizador ou incremento de código só é considerado **Concluído (*Done*)** no final de um *Sprint* quando satisfaz cumulativamente todos os seguintes critérios:

1. **Critérios de Aceitação Verificados:** Todos os cenários funcionais e negativos da história foram testados e validados sem exceções.
2. **Código Limpo e Testes Automatizados (TDD):** O código segue os padrões definidos para o projeto e todos os testes unitários e de integração automatizados passam a $100\%$, sem regressões nas funcionalidades anteriores.
3. **Revisão Humana do Código Gerado por IA e Segurança:** Todo o código produzido com apoio de ferramentas de IA (Copilot, Gemini, Claude) foi integralmente revisto, compreendido e validado por ambos os elementos da equipa, assegurando proteção contra injeção SQL (*prepared statements* PDO), validação de *inputs* e verificação rigorosa de sessão/RBAC no servidor.
4. **Integração via Pull Request:** O código foi desenvolvido numa *branch* dedicada e integrado na *branch* `main` exclusivamente através de um *Pull Request* revisto e aprovado pelo outro elemento do grupo, sem reescrita do histórico Git.
5. **Rastreabilidade e Documentação Atualizadas:** A matriz de rastreabilidade (requisito $\rightarrow$ design $\rightarrow$ código $\rightarrow$ teste), o diário de engenharia e o registo de defeitos/intervenções da IA encontram-se atualizados na pasta `docs/`.