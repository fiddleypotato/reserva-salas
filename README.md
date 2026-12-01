# Sistema de Gestão de Reservas de Salas e Laboratórios

Projeto desenvolvido no âmbito da Unidade Curricular de **Engenharia de Software** (Licenciatura em Engenharia Informática — ISTEC Lisboa, 2026/2027).

* **Domínio:** Reservas de salas e laboratórios
* **Elementos do Grupo:** `[Elemento 1]` e `[Elemento 2]` *(preencher localmente antes do commit)*

## 1. Visão Geral do Sistema

### 1.1. O Problema
Numa instituição de ensino superior, a marcação pontual de espaços partilhados — como laboratórios especializados, salas de estudo e auditórios — enfrenta frequentemente falta de visibilidade sobre a disponibilidade real, sobreposição de horários (conflitos de reserva), regras de prioridade pouco claras entre diferentes perfis académicos e processos manuais morosos de cancelamento ou libertação de espaços. Estas falhas resultam em subaproveitamento dos recursos físicos da instituição e em constrangimentos operacionais para a comunidade académica.

### 1.2. Objetivo
Fornecer uma aplicação web centralizada para a gestão de marcações pontuais de espaços académicos, permitindo consultar disponibilidades, efetuar reservas com validação automática de conflitos e prioridades, e gerir cancelamentos de forma transparente e auditável.

### 1.3. Utilizadores Previstos
* **Alunos:** Consultam a disponibilidade de espaços elegíveis (como salas de estudo ou laboratórios autorizados) e efetuam/cancelam as suas marcações pontuais dentro dos limites definidos pela instituição.
* **Docentes:** Consultam espaços e realizam marcações pontuais para atividades letivas extraordinárias, projetos, seminários ou orientações, beneficiando de regras de prioridade adequadas ao seu perfil.
* **Serviços Administrativos:** Gerem o catálogo de espaços (tipos, capacidades, estados de disponibilidade/manutenção), supervisionam as reservas efetuadas e intervêm na resolução de exceções ou bloqueios extraordinários.

### 1.4. Âmbito do Produto

#### Dentro do Âmbito (Versão Atual — Marcações Pontuais)
* Gestão do catálogo de espaços da instituição de ensino superior, restrita a:
  * **Laboratórios diversos** (ex.: Informática, Eletrónica, Redes/Hardware);
  * **Salas de estudo**;
  * **Auditórios**.
* Consulta de disponibilidade por espaço, data e bloco horário.
* Criação, consulta e cancelamento de **reservas pontuais** por utilizadores autenticados (alunos, docentes e administrativos).
* Deteção automática de conflitos de horário e aplicação de regras de prioridade e limites de reserva por perfil.

#### Fora do Âmbito
* **Horários letivos semestrais fixos:** O sistema foca-se exclusivamente em marcações pontuais (a incorporação de grelhas horárias letivas recorrentes fica prevista apenas como eventual evolução futura).
* **Controlo de acesso físico:** Não existe integração com fechaduras eletrónicas, torniquetes, leitores de cartões ou sensores IoT de presença.
* **Gestão de inventário/equipamentos internos:** O sistema gere a reserva do espaço físico, não o empréstimo individual de equipamentos móveis no interior das salas.
* **Integrações externas:** Não há sincronização automática com sistemas de gestão académica (ERP/Secretaria) nem envio de notificações por SMS.

## 2. Arquitetura e Stack Tecnológica

A solução assenta numa arquitetura web clássica sem dependência de *frameworks* pesadas:

* **Sistema Operativo:** Linux (Debian 13)
* **Servidor Web:** Nginx
* **Base de Dados:** MariaDB
* **Backend:** PHP (nativo/estruturado)
* **Frontend:** HTML5, CSS3, Bootstrap, JavaScript, jQuery e DataTables

## 3. Declaração de Utilização de Inteligência Artificial

Em conformidade com as regras da Unidade Curricular, o grupo utiliza ferramentas de IA generativa como apoio ao processo de engenharia e construção de software, assumindo integralmente a revisão, validação e autoria das decisões técnicas e dos artefactos entregues.

| Ferramenta | Acesso | Finalidade no Projeto |
| :--- | :--- | :--- |
| **Gemini** | Web | Apoio na estruturação da documentação de engenharia (visão, análise de stakeholders, matriz de riscos, refinamento de requisitos e casos de uso) e revisão crítica de artefactos. |
| **Claude** | Web | Apoio na análise de requisitos, desenho de casos de teste (partições de equivalência e valores-limite), revisão arquitetural e depuração. |
| **GitHub Copilot** | VS Code | Assistência na escrita de código PHP, consultas SQL (MariaDB), scripts frontend (jQuery/DataTables) e geração de testes automatizados no IDE. |

## 4. Estrutura da Documentação (Entrega E1)

Todos os artefactos de engenharia do projeto encontram-se na pasta `docs/`:

```text
├── README.md                              # Apresentação do projeto, stack e declaração de IA
└── docs/
    ├── 01-visao-do-sistema.md             # Visão detalhada do sistema, problema, utilizadores e âmbito
    ├── 02-stakeholders.md                 # Identificação, classificação, matriz poder-interesse e comunicação
    ├── 03-registo-de-riscos.md            # Registo de riscos (incluindo riscos associados à IA) e mitigação
    ├── 04-modelo-de-processo.md           # Modelo de processo escolhido, justificação e comparação
    └── 05-product-backlog-inicial.md      # Product Goal, Product Backlog inicial (MoSCoW) e Definition of Done
```
