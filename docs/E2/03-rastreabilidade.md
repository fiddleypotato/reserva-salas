# 03 — Matriz de Rastreabilidade Inicial

Este documento estabelece a **Matriz de Rastreabilidade Inicial** do **Sistema de Gestão de Reservas de Salas e Laboratórios**, cumprindo a regra estruturante do projeto (*"Tudo é rastreável. Cada requisito liga-se a elementos de design, a código e a testes"*).

A matriz liga cada **Regra de Negócio (`RN`)**, **Requisito Funcional (`RF`)** e **Requisito Não Funcional (`RNF`)** definido em **01 — Especificação de Requisitos do Sistema** aos respetivos **Casos de Uso (`UC01`–`UC13`)** especificados em **02 — Diagrama e Especificação de Casos de Uso**, preparando a evolução contínua até ao final do projeto:

* **E2 — Requisitos (Estado Atual):** Preenchimento da ligação **Requisito → Caso de uso**.

* **E3 — Design e Plano de Testes:** Preenchimento das colunas **Design / Componente** (classes, diagramas e decisões de arquitetura) e **Caso de teste** (casos desenhados por partições de equivalência e valores-limite).

* **E4 — Sistema Final e Pedido de Mudança:** Atualização integral da matriz após a alteração de requisitos da sessão 11, garantindo rastreabilidade sem quebras e suporte direto à defesa individual.

## 1. Matriz de Rastreabilidade — Regras de Negócio (RN)

| Requisito | Descrição curta | Caso de uso *(E2)* | Design / Componente *(E3)* | Caso de teste *(E3/E4)* |
| :--- | :--- | :--- | :--- | :--- |
| **RN01** | Estrutura horária (`08:00–24:00`), blocos de $1\text{h}$, validade temporal (`Europe/Lisbon`) e conclusão automática | `UC03`, `UC04`, `UC07`, `UC09`, `UC10`, `UC12` | *A definir em E3* | *A definir em E3* |
| **RN02** | Elegibilidade, quotas ($1$/dia até $2\text{h}$, máx. $2$ ativas) e antecedência de Alunos | `UC04` | *A definir em E3* | *A definir em E3* |
| **RN03** | Elegibilidade, duração ($4\text{h}$/dia/sala) e janela temporal de Docentes e Administrativos | `UC04`, `UC05`, `UC08`, `UC10` | *A definir em E3* | *A definir em E3* |
| **RN04** | Preempção (sobreposição) por prioridade hierárquica ($\text{Admin} > \text{Docente} > \text{Aluno}$) | `UC04`, `UC05` | *A definir em E3* | *A definir em E3* |
| **RN05** | Unicidade temporal por espaço (zero sobreposições de reservas, manutenção e bloqueios) | `UC04`, `UC09`, `UC10` | *A definir em E3* | *A definir em E3* |
| **RN06** | Sinalização de cancelamento tardio ($< 2\text{h}$ pelo titular) e libertação imediata de quota | `UC05`, `UC08`, `UC09`, `UC10` | *A definir em E3* | *A definir em E3* |

## 2. Matriz de Rastreabilidade — Requisitos Funcionais (RF)

| Requisito | Descrição curta | Caso de uso *(E2)* | Design / Componente *(E3)* | Caso de teste *(E3/E4)* |
| :--- | :--- | :--- | :--- | :--- |
| **RF01** | Autenticação via e-mail institucional e conta inicial de administrador (*seed*) | `UC01` | *A definir em E3* | *A definir em E3* |
| **RF02** | Encerramento de sessão (*logout*) com invalidação no servidor | `UC01` | *A definir em E3* | *A definir em E3* |
| **RF03** | Controlo de acesso por perfil (RBAC) validado no servidor | `UC01`, `UC02`, `UC05`, `UC08`, `UC09`, `UC10`, `UC11`, `UC12` | *A definir em E3* | *A definir em E3* |
| **RF04** | Alteração da própria palavra-passe mediante confirmação da atual | `UC02` | *A definir em E3* | *A definir em E3* |
| **RF05** | Gestão administrativa de contas internas, palavras-passe e desativação lógica | `UC11` | *A definir em E3* | *A definir em E3* |
| **RF06** | Criação e edição de espaços no catálogo institucional | `UC09` | *A definir em E3* | *A definir em E3* |
| **RF07** | Gestão do estado operacional (`Ativo`/`Inativo`) e períodos de manutenção definidos | `UC03`, `UC09` | *A definir em E3* | *A definir em E3* |
| **RF08** | Consulta filtrada de espaços e grelha diária de disponibilidade por sala | `UC03` | *A definir em E3* | *A definir em E3* |
| **RF09** | Registo e confirmação automática (`Confirmada`) de reserva pontual | `UC04` | *A definir em E3* | *A definir em E3* |
| **RF10** | Prevenção de conflitos e controlo transacional de concorrência | `UC04`, `UC05`, `UC09`, `UC10` | *A definir em E3* | *A definir em E3* |
| **RF11** | Validação automática de quotas, tipologia e janelas temporais por perfil | `UC04`, `UC05` | *A definir em E3* | *A definir em E3* |
| **RF12** | Preempção (sobreposição) de reservas por prioridade hierárquica | `UC04`, `UC05` | *A definir em E3* | *A definir em E3* |
| **RF13** | Consulta de agenda futura ativa e histórico pessoal de reservas (`Aluno` e `Docente`) | `UC07` | *A definir em E3* | *A definir em E3* |
| **RF14** | Cancelamento de reserva ativa, sinalização tardia e libertação imediata do espaço | `UC03`, `UC08`, `UC12` | *A definir em E3* | *A definir em E3* |
| **RF15** | Criação e remoção de bloqueios administrativos de espaços | `UC10` | *A definir em E3* | *A definir em E3* |
| **RF16** | Envio assíncrono de notificações por e-mail de confirmação, cancelamento e sobreposição | `UC04`, `UC05`, `UC08`, `UC09`, `UC10`, `UC11`, `UC13` | *A definir em E3* | *A definir em E3* |
| **RF17** | Sugestão automática de até $3$ espaços alternativos equivalentes livres | `UC04`, `UC06` | *A definir em E3* | *A definir em E3* |
| **RF18** | Registo não destrutivo e consulta de auditoria global de reservas, manutenção e bloqueios | `UC04`, `UC05`, `UC08`, `UC09`, `UC10`, `UC11`, `UC12` | *A definir em E3* | *A definir em E3* |

## 3. Matriz de Rastreabilidade — Requisitos Não Funcionais (RNF)

| Requisito | Descrição curta | Caso de uso *(E2)* | Design / Componente *(E3)* | Caso de teste *(E3/E4)* |
| :--- | :--- | :--- | :--- | :--- |
| **RNF01** | Tempo de resposta operacional $< 2\text{ segundos}$ no percentil $95$ ($P_{95}$) | `UC01`, `UC03`, `UC04`, `UC06`, `UC07`, `UC08`, `UC12`, `UC13` | *A definir em E3* | *A definir em E3* |
| **RNF02** | Enfileiramento e despacho assíncrono de e-mail SMTP em $\le 2\text{ minutos}$ ($\le 120\text{ segundos}$, máx. $3$ tentativas) | `UC04`, `UC05`, `UC08`, `UC13` | *A definir em E3* | *A definir em E3* |
| **RNF03** | Integridade transacional ACID e concorrência (`SELECT ... FOR UPDATE`) com $0\%$ *overbooking* | `UC04`, `UC05`, `UC08`, `UC09`, `UC10` | *A definir em E3* | *A definir em E3* |
| **RNF04** | Segurança de credenciais, sessões (expiração $30\text{ min}$), bloqueio após $5$ falhas e OWASP Top 10 | `UC01`, `UC02`, `UC03`, `UC04`, `UC05`, `UC08`, `UC09`, `UC10`, `UC11` | *A definir em E3* | *A definir em E3* |
| **RNF05** | Minimização de dados (RGPD), ocultação de titulares na grelha e proteção de segredos | `UC03`, `UC11`, `UC13` | *A definir em E3* | *A definir em E3* |
| **RNF06** | Compatibilidade de navegadores ($360\text{ px}$–$1920\text{ px}$) e acessibilidade visual | `UC01`, `UC02`, `UC03`, `UC07`, `UC09`, `UC12` | *A definir em E3* | *A definir em E3* |
| **RNF07** | Conformidade com pilha LEMP nativa, fuso horário `Europe/Lisbon` e transporte SMTP | `UC01`, `UC13` *(e transversal a todo o sistema)* | *A definir em E3* | *A definir em E3* |
| **RNF08** | Manutenibilidade, separação de camadas, revisão por pares (PR) e testes automatizados | *Transversal (processo de desenvolvimento)* | *A definir em E3* | *A definir em E3* |

## 4. Verificação de Completude e Suporte à Análise de Impacto

* **Cobertura Integral:** $100\%$ das Regras de Negócio (`RN01`–`RN06`), $100\%$ dos Requisitos Funcionais (`RF01`–`RF18`) e $100\%$ dos Requisitos Não Funcionais (`RNF01`–`RNF08`) encontram-se rastreados, sem casos de uso órfãos (`UC01`–`UC13`).

* **Utilização no Pedido de Mudança (Sessão 11) e Defesa:** Perante qualquer alteração a um requisito (ex.: mudança nas quotas de `RN02` ou na janela de preempção de `RN04`), a respetiva linha da matriz permite identificar imediatamente quais os **casos de uso**, **componentes de design** e **casos de teste de regressão** que têm de ser revistos e atualizados antes de qualquer alteração ao código.