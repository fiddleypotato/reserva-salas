# 01 — Visão do Sistema

## 1. Contexto e Problema a Resolver

Numa instituição de ensino superior, a partilha de espaços físicos especializados — nomeadamente laboratórios técnicos (como eletrónica e informática), salas de estudo e auditórios — exige uma coordenação rigorosa entre diferentes perfis da comunidade académica. Atualmente, a gestão de marcações pontuais fora da grelha letiva regular é frequentemente suportada por processos manuais, registos dispersos (folhas de cálculo, pedidos por correio eletrónico ou atendimento presencial) e falta de visibilidade em tempo real sobre a ocupação dos espaços.

Esta abordagem origina os seguintes problemas operacionais:

* **Conflitos de horário (sobreposições):** Dificuldade em validar em tempo real se um espaço já está ocupado ou indisponível, levando a duplas marcações simultâneas.

* **Regras de prioridade pouco claras:** Falta de critérios objetivos entre diferentes perfis académicos sobre quem pode aceder e reservar cada tipologia de espaço especializado.

* **Cancelamentos e libertação de espaços:** Reservas canceladas não libertam o espaço de forma imediata e visível para outros utilizadores, gerando subaproveitamento das infraestruturas.

* **Falta de controlo de acesso lógico e rastreabilidade:** Ausência de mecanismos centralizados de autenticação e segregação de perfis que garantam quem pode efetuar cada operação e mantenham um registo auditável das marcações e cancelamentos.

## 2. Propósito e Objetivos do Sistema

O **Sistema de Gestão de Reservas de Salas e Laboratórios** tem como propósito centralizar, automatizar e tornar transparente o processo de marcação pontual de espaços académicos na instituição de ensino superior, assegurando a integridade das agendas, o controlo de acesso por perfil e o cumprimento das normas internas de utilização.

### Objetivos e Metas do Projeto (Critérios SMART)

* **Específico:** Implementar uma aplicação web centralizada para gestão e reserva pontual de laboratórios, salas de estudo e auditórios, com autenticação por e-mail institucional, controlo de acesso por perfil (RBAC), deteção automática de conflitos de horário e notificações de confirmação, cancelamento e sobreposição por correio eletrónico.

* **Mensurável:** Eliminar a $100\%$ as duplas marcações no mesmo espaço e intervalo horário, garantir que $100\%$ das operações de escrita exigem autenticação e validação de perfil, e assegurar um tempo de resposta inferior a $2\text{ segundos}$ nas operações de consulta e validação automática de reservas.

* **Atingível:** Desenvolver a solução de forma iterativa e incremental por uma equipa de dois elementos, focando num Produto Mínimo Viável (MVP) com as funcionalidades nucleares verificadas por testes automatizados.

* **Relevante:** Otimizar a taxa de ocupação dos espaços da instituição, reduzir falhas administrativas e garantir total rastreabilidade das marcações pontuais.

* **Temporal:** Entregar o MVP funcional e validado até à conclusão do período de avaliação da Unidade Curricular de Engenharia de Software ($25\text{ de janeiro de }2027$).

## 3. Utilizadores Previstos

O sistema destina-se a três perfis principais de utilizadores internos da instituição de ensino superior, cada um com necessidades e níveis de permissão distintos:

| Perfil de Utilizador | Descrição e Papel na Instituição | Necessidades Principais no Sistema |
| :--- | :--- | :--- |
| **Alunos (`Aluno`)** | Estudantes matriculados na instituição que necessitam de espaços para trabalho autónomo, estudo em grupo ou atividades académicas autorizadas. | Autenticar-se na plataforma com e-mail institucional; consultar espaços disponíveis; efetuar reservas pontuais nos espaços elegíveis para o seu perfil; consultar, receber confirmação e cancelar as suas próprias reservas; alterar a própria palavra-passe. |
| **Docentes (`Docente`)** | Professores e investigadores que necessitam de espaços para aulas extraordinárias, sessões de orientação, seminários, provas ou trabalho laboratorial. | Autenticar-se na plataforma com e-mail institucional; consultar disponibilidade detalhada de laboratórios, salas de estudo e auditórios; efetuar reservas pontuais com prioridade hierárquica sobre reservas de alunos; gerir, receber confirmação e cancelar as suas marcações; alterar a própria palavra-passe. |
| **Serviços Administrativos (`Administrativo`)** | Funcionários responsáveis pela gestão logística, manutenção e coordenação operacional dos espaços físicos da escola. | Autenticar-se com privilégios totais de administração; gerir contas de utilizadores; criar, editar e gerir o catálogo de espaços (capacidade, tipologia, agendamento/edição de períodos de manutenção definidos e desativação por tempo indeterminado); efetuar reservas pontuais em nome de alunos ou docentes sem restrições, aplicar bloqueios operacionais e supervisionar, sobrepor ou cancelar qualquer marcação. |

## 4. Âmbito do Produto

Em conformidade com as boas práticas de Engenharia de Requisitos, define-se explicitamente a fronteira entre o que faz parte da solução atual e o que fica excluído desta versão.

### 4.1. Dentro do Âmbito (In-Scope)

* **Autenticação e Gestão de Sessão:** Provisionamento de uma conta inicial de administrador (`Administrativo`) a partir da qual os Serviços Administrativos criam e gerem internamente as contas locais utilizando o **endereço de e-mail institucional como nome de utilizador (*username*)** (sem auto-registo público, sem recuperação automática de palavra-passe e com perfil fixo por conta), início e encerramento de sessão (*login*/*logout*) com armazenamento seguro de credenciais (*password hashing*), alteração da própria palavra-passe e proteção de rotas.

* **Controlo de Acesso Lógico (Autorização por Perfil / RBAC):** Aplicação rigorosa de permissões diferenciadas por perfil (`Aluno`, `Docente`, `Administrativo`), controlando tanto o acesso às funcionalidades da aplicação como a elegibilidade e prioridade hierárquica para reservar cada tipologia de espaço e gerir reservas de terceiros.

* **Gestão do Catálogo de Espaços:** Registo e manutenção não destrutiva das salas abrangidas pelo sistema (capacidade máxima, localização, lista descritiva de recursos fixos, estado permanente `Ativo` ou `Inativo` por tempo indeterminado, e agendamento/edição de janelas temporais definidas de manutenção, apresentados aos alunos e docentes simplesmente como `Indisponível` durante períodos inativos ou em manutenção), limitadas exclusivamente a três categorias:

  1. **Laboratórios diversos** (ex.: Informática, Eletrónica, Redes/Hardware);

  2. **Salas de estudo**;

  3. **Auditórios**.

* **Consulta de Disponibilidade:** Pesquisa e listagem tabular filtrável de espaços livres, ocupados e indisponíveis por tipo de espaço, data, intervalo horário, lotação e equipamentos fixos.

* **Gestão de Reservas Pontuais e Bloqueios:** Criação, consulta e cancelamento de marcações avulsas (não recorrentes) por utilizadores autenticados (sendo que os Serviços Administrativos efetuam reservas em nome de um `Aluno` ou `Docente`), bem como criação de bloqueios operacionais (ex.: limpeza, eventos institucionais) pelos Serviços Administrativos.

* **Validação Automática de Conflitos:** Impedimento automático de reservas sobrepostas no mesmo espaço e intervalo temporal antes da gravação.

* **Notificações Automáticas por E-mail:** Envio assíncrono de notificações por correio eletrónico (via SMTP) aquando da **confirmação**, **cancelamento** ou **sobreposição** de uma reserva ativa.

* **Auditoria de Marcações e Bloqueios:** Registo histórico não destrutivo do autor, data/hora de criação e transições de estado (`Confirmada`, `Concluída`, `Cancelada` ou `Sobreposta`) de reservas, períodos de manutenção e bloqueios administrativos.

### 4.2. Fora do Âmbito (Out-of-Scope)

* **Aplicações Móveis Nativas (iOS/Android):** O sistema será disponibilizado exclusivamente como uma aplicação Web responsiva acessível via navegador, não havendo desenvolvimento de aplicações móveis dedicadas para iOS ou Android.

* **Horários Letivos Semestrais Fixos:** A presente versão cobre apenas reservas pontuais. A geração automática ou importação de grelhas horárias regulares de turmas e unidades curriculares fica fora deste âmbito, sendo considerada apenas como eventual evolução futura do produto.

* **Controlo de Acesso Físico (IoT/Hardware):** O sistema limita-se à gestão lógica das marcações e permissões na aplicação web. Não contempla integração com fechaduras eletrónicas, leitores de cartões RFID, torniquetes ou sensores presenciais à porta das salas.

* **Gestão de Equipamentos, Inventário e Consumíveis:** Não é gerido o empréstimo individual de computadores portáteis, kits de eletrónica ou consumíveis existentes no interior dos laboratórios, nem pedidos de reparação de avarias (registando-se apenas a descrição informativa dos equipamentos fixos instalados na sala).

* **Notificações Avançadas e Lembretes:** Estão excluídos lembretes agendados de proximidade de reserva, alertas de criação/alteração/desativação de conta ou notificações via SMS.

* **Integrações com Sistemas Externos (SSO/ERP/Faturação):** A autenticação é gerida localmente na própria aplicação, sem integração com autenticação federada institucional (LDAP/Active Directory/OAuth), sistemas de gestão académica (secretaria/ERP) ou processamento de pagamentos/aluguer comercial.

## 5. Ambiente Operacional e Restrições Técnicas

O sistema será concebido como uma aplicação web acessível através de navegador padrão (desktop e mobile), alojada numa infraestrutura **LEMP** sem recurso a *frameworks* pesadas:

* **Servidor:** Linux (Debian 13) com servidor web Nginx;

* **Persistência de Dados:** Base de dados relacional MariaDB (configurada no fuso horário institucional **`Europe/Lisbon`**);

* **Lógica de Negócio (Backend):** PHP estruturado (com fuso horário institucional **`Europe/Lisbon`** explicitamente configurado) e tarefas agendadas (*cron*) para despacho assíncrono de correio eletrónico via servidor SMTP e atualização horária do estado de reservas terminadas para `Concluída`;

* **Interface de Utilizador (Frontend):** HTML5, CSS3, Bootstrap 5, JavaScript, jQuery e DataTables.