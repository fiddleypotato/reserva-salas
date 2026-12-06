# 04 — Modelo de Processo

## 1. Modelo de Processo Escolhido

**Modelo Escolhido:** **Modelo Iterativo e Incremental** (operacionalizado através da *framework* ágil **Scrum** e complementado por práticas técnicas de **eXtreme Programming — XP**).

O desenvolvimento é organizado em ciclos curtos e sucessivos (*Sprints* — executados nos dois *Sprints* de janeiro). Ao longo destes ciclos, a equipa percorre as atividades fundamentais da engenharia de software (planeamento, análise, desenho, implementação e testes), produzindo no final de cada iteração um incremento funcional, testado e pronto a validar pelos utilizadores.

### 1.1. Planeamento Evolutivo por Incrementos

Para mitigar riscos técnicos cedo e garantir a entrega antecipada de valor ao longo dos dois *Sprints* de janeiro (Sprint 1: Incremento 1 e base do Incremento 2; Sprint 2: conclusão do Incremento 2 e Incremento 3), a evolução do **Sistema de Reservas de Salas e Laboratórios** estrutura-se em três grandes incrementos funcionais:

* **Incremento 1 (Núcleo / MVP):** Autenticação por perfil (com conta de administrador inicial provisionada na instalação), alteração da própria palavra-passe, gestão básica de salas e laboratórios (incluindo períodos definidos de manutenção e desativação), consulta de disponibilidade, criação de reservas simples com prevenção base de conflitos de horário e consulta/cancelamento pessoal.
* **Incremento 2 (Regras de Negócio e Prioridades):** Implementação do motor de regras diferenciadas por perfil (`Aluno`: $1$ reserva/dia até $2\text{h}$ e máximo de $2$ reservas ativas em dias distintos; `Docente`: até $4\text{h}$/dia por sala; `Administrativo`: permissões totais), preempção hierárquica de reservas ($\ge 24\text{h}$ para `Docente` sobre `Aluno`; sem restrição para `Administrativo`), bloqueios operacionais administrativos e políticas de cancelamento tardio.
* **Incremento 3 (Gestão Avançada, Auditoria e Notificações):** Painel completo dos Serviços Administrativos (gestão de contas de utilizadores a partir da conta de administrador inicial e consulta de auditoria global), fila assíncrona de notificações automáticas por e-mail (SMTP) e sugestões de espaços alternativos livres.

### 1.2. Justificação pelo Contexto do Projeto

A adoção desta abordagem fundamenta-se nas características técnicas, organizacionais e de domínio do sistema:

* **Refinamento progressivo de regras de negócio sensíveis:** Embora o objetivo central seja claro, os detalhes das regras de prioridade hierárquica, prazos de cancelamento e operação administrativa só ficam totalmente clarificados quando os *stakeholders* (`Docentes`, `Alunos` e `Serviços Administrativos`) interagem com versões reais do sistema. Desenvolver por etapas evita a acumulação de erros lógicos.
* **Controlo antecipado de riscos técnicos:** As componentes críticas — nomeadamente o algoritmo de deteção de conflitos de horário, o controlo de acessos por perfil e a gestão de concorrência — são implementadas e testadas logo nas primeiras iterações, reduzindo o risco de falhas de integração tardias.
* **Entrega contínua de valor e *feedback* rápido:** Garante que, mesmo perante imprevistos de calendário, existe sempre uma versão operacional e estável do núcleo do sistema, permitindo validar protótipos funcionais desde as primeiras semanas.
* **Adaptação controlada a mudanças:** Um ciclo iterativo permite absorver alterações de requisitos entre *Sprints*, facilitando a análise de impacto, a repriorização do *backlog* e a execução de testes de regressão sem comprometer a estabilidade da solução.
* **Qualidade técnica e desenvolvimento assistido por IA (Práticas XP):** A combinação com práticas de **XP** — como o desenvolvimento orientado a testes (TDD), desenho simples e revisão contínua do código produzido — assegura a fiabilidade e manutenibilidade do software, mesmo com aceleração de desenvolvimento por ferramentas de IA.

### 1.3. Organização e Papéis na Equipa

Numa equipa de dimensão reduzida, as responsabilidades são distribuídas de forma colaborativa, ágil e sem hierarquias rígidas:

* **Developers (todos os elementos):** Responsáveis pela análise, especificação, desenho da arquitetura, implementação, revisão de código e execução de testes (assumindo rotativamente as especialidades descritas em **03 — Registo de Riscos**).
* **Product Owner (acumulação funcional):** Mantém a visão do produto, gere e prioriza o *Product Backlog* e assegura o alinhamento contínuo com as necessidades dos diferentes perfis de utilizador.
* **Scrum Master (acumulação funcional):** Zela pelo cumprimento dos objetivos de cada iteração, pela remoção de impedimentos e pela garantia da qualidade das entregas (*Definition of Done*).

---

## 2. Comparação com Modelos Alternativos

Para fundamentar a decisão metodológica, o modelo escolhido foi avaliado face a três abordagens clássicas e estruturadas da engenharia de software: o **Modelo em Cascata**, o **Rational Unified Process (RUP)** e o **Modelo em Espiral**.

| Critério | Iterativo e Incremental (Scrum + XP) | Modelo em Cascata (*Waterfall*) | Rational Unified Process (RUP) | Modelo em Espiral |
| :--- | :--- | :--- | :--- | :--- |
| **Estrutura** | Cíclica, dividida em *Sprints* curtos com entregas funcionais incrementais. | Sequencial e rígida; cada fase só inicia após a conclusão formal da anterior. | Iterativa e disciplinada, organizada em 4 fases formais (Conceção, Elaboração, Construção e Transição). | Evolutiva, orientada à análise formal de risco em cada ciclo da espiral. |
| **Resposta a Mudanças** | **Elevada:** Alterações de regras e prioridades são facilmente integradas entre iterações. | **Baixa:** Alterações após o fecho dos requisitos implicam retrabalho severo. | **Moderada:** Permite evolução entre iterações, mas exige controlo formal pesado. | **Elevada:** Adapta-se bem a mudanças através de prototipagem contínua. |
| **Visibilidade e *Feedback*** | **Contínua:** Software funcional e testado disponível no fim de cada ciclo. | **Tardia:** O software funcional só fica disponível na fase final do projeto. | **Progressiva:** Baseada em marcos formais no fim de cada fase. | **Contínua:** Envolve o cliente na avaliação de protótipos a cada volta. |
| **Adequação à Equipa e Prazo** | **Ideal:** Leve, equilibra agilidade e rigor técnico, reduzindo burocracia documental. | **Inadequada:** Elevado risco de detetar conflitos nas regras de negócio demasiado tarde. | **Excessiva:** Pensado para equipas grandes e projetos extensos, com elevada carga documental. | **Excessiva:** Exige análises formais de risco exaustivas, gerando sobrecarga administrativa. |

### 2.1. Por que não o Modelo em Cascata?

Num modelo em **Cascata**, seria necessário fechar integralmente todas as especificações e diagramas antes de iniciar a implementação, entregando o sistema funcional apenas no final. Num domínio onde a principal dificuldade reside na negociação de prioridades, concorrência de horários e exceções entre alunos, docentes e serviços administrativos, congelar requisitos no início aumentaria drasticamente o risco de atrasos e retrabalho.

### 2.2. Por que não o RUP ou o Modelo em Espiral?

Embora tanto o **RUP** como o **Modelo em Espiral** contemplem abordagens iterativas, ambos foram concebidos para sistemas de grande escala, longa duração ou altíssimo risco financeiro e tecnológico. O **RUP** exige uma estrutura de papéis formais e artefactos documentais desproporcionais para uma equipa pequena, enquanto o **Modelo em Espiral** introduz uma sobrecarga pesada de gestão formal de riscos em cada ciclo. Assim, o **Iterativo e Incremental com Scrum e XP** apresenta-se como a solução mais equilibrada, ágil e eficiente para o contexto do projeto.