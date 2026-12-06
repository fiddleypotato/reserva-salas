# 02 — Diagrama e Especificação de Casos de Uso

Este documento apresenta a visão comportamental do **Sistema de Gestão de Reservas de Salas e Laboratórios** através do **Diagrama de Casos de Uso** global e da especificação detalhada dos **treze casos de uso (`UC01` a `UC13`)** que concretizam os requisitos definidos em **01 — Especificação de Requisitos do Sistema (Funcionais e Não Funcionais)**.

> **Nota Metodológica (Entrega Incremental):** O diagrama abaixo representa a arquitetura funcional completa do sistema. Conforme o planeamento evolutivo definido em **04 — Modelo de Processo** e **05 — Product Backlog Inicial e Definition of Done**:
> * No **Incremento 1 (MVP)**, estão incluídos a autenticação, gestão de contas (`UC11` / `RF05`), gestão do catálogo e manutenção (`UC09`), consulta de disponibilidade (`UC03`), reserva pontual (`UC04` aplicando apenas o limite temporal absoluto `RN01` e a prevenção de conflitos `RN05`), consulta pessoal (`UC07` para `Aluno` e `Docente`) e cancelamento simples (`UC08`).
> * No **Incremento 2**, entram as regras diferenciadas de quotas, antecedências e preempção (`RF11` / `RN02`–`RN04` / `UC05`), bloqueios administrativos (`UC10`) e sinalização de cancelamento tardio (`RN06`).
> * O envio assíncrono de notificações por e-mail (`UC13` / `RF16`, prioridade `Must Have`) opera como *stub* de registo na fila `notificacoes_pendentes` durante os Incrementos 1 e 2, ativando o despacho SMTP no **Incremento 3**, juntamente com a sugestão de alternativas (`UC06` / `RF17`) e a auditoria global (`UC12` / `RF18`).

---

## 1. Atores do Sistema

* **Utilizador [Abstrato] (Ator Abstrato / Generalização):** Representa qualquer utilizador interno autenticado no sistema (`Aluno`, `Docente` ou `Administrativo`).
* **Aluno:** Estudante matriculado que consulta disponibilidades, reserva salas de estudo e laboratórios elegíveis dentro das suas quotas e janelas temporais, gere as suas reservas e altera a própria palavra-passe.
* **Docente:** Professor ou investigador que consulta disponibilidades, reserva qualquer tipologia de espaço (incluindo auditórios) até $4\text{h}$/dia por sala, pode sobrepor reservas de alunos (não criadas por administrativos) com antecedência $\ge 24\text{h}$, gere as suas reservas e altera a própria palavra-passe.
* **Administrativo (Serviços Administrativos):** Operador com permissões totais responsável pela gestão do catálogo de espaços (incluindo agendamento/edição/cancelamento de períodos de manutenção definidos e desativação por tempo indeterminado), gestão de contas de utilizadores (a partir de uma conta inicial de administrador), criação de bloqueios operacionais, reservas e sobreposições em nome de alunos ou docentes sem restrições, cancelamento global e consulta de auditoria.
* **Servidor SMTP (Ator Secundário / Sistema Externo):** Serviço externo responsável pela entrega assíncrona das notificações automáticas por correio eletrónico para contas ativas.

---

## 2. Diagrama de Casos de Uso

```mermaid
flowchart LR
    %% Atores
    UT(["«Actor»<br/>Utilizador [Abstrato]"])
    AL(["«Actor»<br/>Aluno"])
    DO(["«Actor»<br/>Docente"])
    AD(["«Actor»<br/>Administrativo"])
    SMTP(["«Sistema Externo»<br/>Servidor SMTP"])

    %% Especialização / Herança de Atores
    AL -->|especializa| UT
    DO -->|especializa| UT
    AD -->|especializa| UT

    %% Fronteira do Sistema
    subgraph Sistema ["Sistema de Gestão de Reservas de Salas e Laboratórios"]
        UC01(("UC01: Autenticar e<br/>Gerir Sessão<br/>[RF01, RF02, RF03]"))
        UC02(("UC02: Alterar Própria<br/>Palavra-Passe<br/>[RF04]"))
        UC03(("UC03: Consultar Disponibilidade<br/>de Espaços<br/>[RF08]"))
        UC04(("UC04: Efetuar Reserva<br/>Pontual<br/>[RF09, RF10, RF11]"))
        UC05(("UC05: Sobrepor Reserva<br/>por Prioridade<br/>[RF11, RF12]"))
        UC06(("UC06: Sugerir Espaços<br/>Alternativos<br/>[RF17]"))
        UC07(("UC07: Consultar Agenda e<br/>Histórico Pessoal<br/>[RF13]"))
        UC08(("UC08: Cancelar Reserva<br/>Ativa<br/>[RF14]"))
        UC09(("UC09: Gerir Catálogo e<br/>Manutenção de Espaços<br/>[RF06, RF07]"))
        UC10(("UC10: Gerir Bloqueios<br/>Administrativos<br/>[RF15]"))
        UC11(("UC11: Gerir Contas<br/>de Utilizadores<br/>[RF05]"))
        UC12(("UC12: Consultar Auditoria<br/>Global<br/>[RF18]"))
        UC13(("UC13: Enviar Notificação<br/>por E-mail<br/>[RF16]"))
    end

    %% Associações Gerais (herdadas por Aluno, Docente e Administrativo)
    UT --- UC01
    UT --- UC02
    UT --- UC03
    UT --- UC04
    UT --- UC08

    %% Associações Específicas de Aluno e Docente
    AL --- UC07
    DO --- UC07

    %% Associações Específicas de Docente e Administrativo
    DO --- UC05
    AD --- UC05

    %% Associações Exclusivas de Administrativo
    AD --- UC09
    AD --- UC10
    AD --- UC11
    AD --- UC12

    %% Relações UML Include e Extend
    UC05 -.->|«extend»| UC04
    UC06 -.->|«extend»| UC04

    UC04 -.->|«include»| UC13
    UC05 -.->|«include»| UC13
    UC08 -.->|«include»| UC13
    UC13 -.->|«extend»| UC09
    UC13 -.->|«extend»| UC10

    %% Ator Secundário
    UC13 --- SMTP
```

---

## 3. Especificação Detalhada dos Casos de Uso

### UC01 — Autenticar e Gerir Sessão

* **Identificador:** `UC01`
* **Ator Principal:** Utilizador (`Aluno`, `Docente`, `Administrativo`)
* **Requisitos Relacionados:** `RF01`, `RF02`, `RF03`, `RNF01`, `RNF04`, `RNF06`, `RNF07`
* **Descrição:** Permite que um utilizador interno registado inicie sessão na aplicação web utilizando o seu endereço de e-mail institucional como nome de utilizador (*username*), aceda exclusivamente às rotas autorizadas ao seu perfil e encerre a sessão em segurança.
* **Pré-condições:** O utilizador possui uma conta em estado `Ativa` (a conta de administrador inicial provisionada via *script* SQL *seed* ou uma conta criada pelos Serviços Administrativos em `UC11`; não existe auto-registo público).
* **Pós-condições:**
  * **Sucesso:** Sessão autenticada iniciada no servidor com identificador regenerado, tempo de expiração deslizante por inatividade configurado ($30\text{ minutos}$ renovados a cada pedido HTTP autenticado, `RNF04`) e perfil carregado (ou sessão destruída no encerramento).
  * **Falha:** Nenhuma sessão criada.
* **Fluxo Principal:**
  1. O utilizador acede à página inicial da aplicação.
  2. O sistema apresenta o formulário de autenticação (endereço de e-mail institucional e palavra-passe).
  3. O utilizador introduz o seu e-mail institucional e palavra-passe e submete o formulário.
  4. O sistema verifica se o par `(e-mail, IP)` não se encontra em período de bloqueio temporário por tentativas falhadas (`RNF04`), valida os dados submetidos, pesquisa o utilizador pelo endereço de e-mail na base de dados via *prepared statement* PDO (`RNF04`) e verifica o *hash* criptográfico da palavra-passe (`password_verify`, `RNF04`).
  5. O sistema confirma que a conta se encontra em estado `Ativa` (`RF01`), limpa eventuais contadores de falha de *login*, regenera o ID de sessão (`session_regenerate_id(true)`, `RNF04`) e armazena o identificador interno e o perfil do utilizador.
  6. O sistema redireciona o utilizador para o painel principal correspondente ao seu perfil (`RF01`), sem exigir troca forçada de palavra-passe.
* **Fluxos Alternativos:**
  * **FA01 — Encerramento de Sessão (*Logout*, `RF02`):** A partir de qualquer página autenticada, o utilizador aciona "Terminar Sessão"; o sistema destrói os dados da sessão no servidor, invalida o *cookie* de sessão e redireciona para a página de *login*.
* **Fluxos de Exceção:**
  * **FE01 — Credenciais Inválidas ou Conta Inativa (`RF01`, `RNF04`):** Se o e-mail não existir, a palavra-passe não corresponder ou a conta estiver `Inativa`, o sistema incrementa o contador de falhas para o par `(e-mail, IP)` (bloqueando novas tentativas desse par durante $5\text{ minutos}$ após $5$ tentativas falhadas consecutivas, sem desativar a conta na base de dados), exibe a mensagem genérica *"Credenciais inválidas ou conta indisponível"* (sem revelar se o e-mail existe) e permanece na página de *login*.
  * **FE02 — Acesso Não Autorizado ou Sessão Expirada (`RF03`, `RNF04`):** Se um utilizador sem sessão (ou cuja sessão expirou após $30\text{ minutos}$ consecutivos sem atividade) tentar aceder a uma rota interna, é redirecionado para o *login*; se um utilizador autenticado tentar aceder a uma rota ou operação exclusiva de outro perfil, o sistema bloqueia o pedido no servidor com `HTTP 403`.

---

### UC02 — Alterar Própria Palavra-Passe

* **Identificador:** `UC02`
* **Ator Principal:** Utilizador (`Aluno`, `Docente`, `Administrativo`)
* **Requisitos Relacionados:** `RF03`, `RF04`, `RNF04`, `RNF06`
* **Descrição:** Permite a qualquer utilizador autenticado atualizar a sua própria palavra-passe mediante confirmação da credencial atual e cumprimento dos requisitos mínimos de segurança (não existindo fluxo de recuperação automática de senha esquecida).
* **Pré-condições:** O utilizador está autenticado no sistema.
* **Pós-condições:** O novo *hash* criptográfico da palavra-passe encontra-se armazenado na base de dados.
* **Fluxo Principal:**
  1. O utilizador acede à área "Perfil / Alterar Palavra-Passe".
  2. O sistema apresenta o formulário solicitando a palavra-passe atual, a nova palavra-passe e a confirmação da nova palavra-passe.
  3. O utilizador preenche os campos e submete o formulário.
  4. O sistema valida o *token* anti-CSRF (`RNF04`), verifica se a palavra-passe atual corresponde ao *hash* armazenado (`password_verify`) e valida que a nova palavra-passe possui pelo menos $8$ caracteres e coincide com a confirmação (`RF04`).
  5. O sistema calcula o novo *hash* (`password_hash` com bcrypt/Argon2id, `RNF04`), atualiza o registo do utilizador na base de dados e apresenta mensagem de confirmação.
* **Fluxos de Exceção:**
  * **FE01 — Palavra-Passe Atual Incorreta (`RF04`):** Se a palavra-passe atual introduzida não corresponder à registada, o sistema rejeita a alteração e informa que a credencial atual é inválida.
  * **FE02 — Nova Palavra-Passe Inválida ou Não Coincidente (`RF04`):** Se a nova palavra-passe tiver $< 8$ caracteres ou não coincidir com o campo de confirmação, o sistema mantém a credencial anterior e assinala os requisitos de validação.

---

### UC03 — Consultar Disponibilidade de Espaços

* **Identificador:** `UC03`
* **Ator Principal:** Utilizador (`Aluno`, `Docente`, `Administrativo`)
* **Requisitos Relacionados:** `RN01`, `RF07`, `RF08`, `RF14`, `RNF01`, `RNF04`, `RNF05`, `RNF06`
* **Descrição:** Permite filtrar as salas disponíveis para uma data e critérios escolhidos e consultar a grelha diária dos $16$ blocos horários fixos de $1\text{ hora}$ (`08:00` às `24:00`) da sala selecionada, salvaguardando a privacidade dos titulares e apresentando para `Aluno` e `Docente` os estados `Livre`, `Ocupado` ou `Indisponível`.
* **Pré-condições:** O utilizador está autenticado no sistema.
* **Pós-condições:** É apresentada a lista de salas filtradas e a grelha diária da sala selecionada sem alteração de estado na base de dados.
* **Fluxo Principal:**
  1. O utilizador acede à vista "Consultar Disponibilidade".
  2. O sistema carrega por omissão a data atual (no fuso horário `Europe/Lisbon`) e apresenta os filtros de pesquisa e a lista/seletor de salas (`RF08`).
  3. O utilizador seleciona uma data válida (não passada, conforme `RN01`) e aplica filtros opcionais combináveis para encontrar a sala desejada: **tipologia de espaço**, **intervalo horário pretendido (hora de início e hora de fim)**, **lotação mínima** e **equipamentos fixos incluídos** (pesquisa textual, conforme `RF08`).
  4. O sistema filtra e apresenta as salas que satisfazem cumulativamente os critérios (garantindo, quando especificado intervalo horário, que a sala possui disponibilidade ou elegibilidade para sobreposição nesse intervalo).
  5. O utilizador seleciona uma sala da lista e o sistema consulta as reservas `Confirmada`, períodos de manutenção agendados, estado operacional e bloqueios administrativos dessa sala na data selecionada (`RF07`, `RF08`).
  6. O sistema apresenta a grelha dos $16$ blocos horários diários (`08:00–24:00`) dessa sala específica, comunicando visualmente (através de cor e texto/ícone explícito, conforme `RNF06`):
     * Para **`Aluno` e `Docente`:** cada bloco é apresentado como `Livre`, `Ocupado` (ocultando o nome e e-mail do titular, conforme `RNF05`, e indicando elegibilidade para sobreposição quando aplicável) ou **`Indisponível`** (agregando blocos expirados no próprio dia, espaços desativados, períodos em manutenção e bloqueios operacionais, sem expor o motivo interno).
     * Para **`Administrativo`:** exibe a distinção operacional completa (`Livre`, `Ocupado` com titular, `Em Manutenção`, `Bloqueado`, `Inativo` ou `Expirado`), disponibilizando ação direta para cancelar qualquer reserva futura `Confirmada` (`UC08` — FA01).
* **Fluxos Alternativos:**
  * **FA01 — Iniciar Reserva Diretamente da Grelha:** Ao clicar num bloco futuro marcado como `Livre` (ou elegível para sobreposição) na grelha da sala, o sistema encaminha o utilizador para o `UC04` com o espaço, data e bloco horário pré-selecionados.
* **Fluxos de Exceção:**
  * **FE01 — Data Passada ou Nenhum Espaço Encontrado (`RN01`, `RF08`):** Se o utilizador tentar selecionar uma data passada, o sistema bloqueia a seleção; se nenhum espaço corresponder à combinação de filtros, o sistema exibe mensagem informativa sugerindo o alargamento ou limpeza dos critérios de pesquisa.

---

### UC04 — Efetuar Reserva Pontual

* **Identificador:** `UC04`
* **Ator Principal:** Utilizador (`Aluno`, `Docente`, `Administrativo`)
* **Ator Secundário:** Servidor SMTP (via `UC13`)
* **Requisitos Relacionados:** `RN01`, `RN02`, `RN03`, `RN04`, `RN05`, `RF09`, `RF10`, `RF11`, `RF12`, `RF16`, `RF17`, `RF18`, `RNF01`, `RNF02`, `RNF03`, `RNF04`
* **Descrição:** Permite efetuar e confirmar automaticamente uma reserva pontual (não recorrente) para um espaço disponível num ou mais blocos horários consecutivos futuros, aplicando integralmente todas as regras de elegibilidade, quota, antecedência, concorrência e prioridade hierárquica do perfil. Quando o operador é `Administrativo`, a reserva é sempre efetuada em nome de um utilizador titular selecionado (`Aluno` ou `Docente`).
* **Pré-condições:** O utilizador está autenticado e o espaço selecionado encontra-se disponível no período solicitado (ou todos os blocos ocupados são elegíveis para sobreposição pelo perfil do utilizador).
* **Pós-condições:** A reserva é gravada diretamente com estado `Confirmada` (sem etapa de aprovação manual), o registo não destrutivo de auditoria é criado (`RF18`) e a notificação de confirmação é enfileirada/enviada por e-mail ao titular (`UC13`, `RF16`).
* **Fluxo Principal:**
  1. O utilizador seleciona o espaço, uma data válida (não passada), o bloco horário inicial futuro e a quantidade de blocos consecutivos de $1\text{ hora}$ pretendidos (entre `08:00` e `24:00`, conforme `RN01`). Caso o operador possua perfil `Administrativo`, seleciona igualmente o utilizador titular (`Aluno` ou `Docente` com conta `Ativa`) para quem a reserva é criada (`RF09`).
  2. O utilizador submete o pedido de reserva.
  3. O sistema valida o *token* anti-CSRF (`RNF04`), confirma que a data/hora de início ainda não decorreu no fuso horário `Europe/Lisbon` (`RN01`) e verifica o cumprimento integral de todas as regras de negócio do perfil (`RF11`, aplicadas a partir do Incremento 2):
     * Se `Aluno` (`RN02`): tipologia $\in \{\text{Sala de Estudo}, \text{Laboratório}\}$ elegível para alunos, duração $\le 2\text{ horas}$ ($2$ blocos consecutivos), antecedência mínima de $24\text{ horas}$ (calculada à hora) e máxima de $14\text{ dias}$ (calculada ao dia civil), **nenhuma outra reserva (`Confirmada` ou `Concluída`) no mesmo dia civil**, e número total de reservas ativas (`Confirmada`) atuais $< 2$ (em dias distintos).
     * Se `Docente` (`RN03`): qualquer tipologia ativa (incluindo `Auditório`), duração máxima acumulada de **$4\text{ horas}$ ($4$ blocos) no mesmo espaço e dia civil** (contabilizando `Confirmada` e `Concluída`, podendo reservar outros blocos noutras salas), e antecedência mínima de $1\text{ hora}$ (calculada à hora) e máxima de $180\text{ dias}$ (calculada ao dia civil).
     * Se `Administrativo` (`RN03`): qualquer tipologia ativa em nome do titular selecionado (`Aluno` ou `Docente`), sem restrições de quota, duração ou janela de antecedência (consumindo a quota do titular, mas podendo ultrapassar os limites no momento da criação).
  4. O sistema inicia uma transação SQL ACID com bloqueio pessimista exclusivo (`SELECT ... FOR UPDATE`) sobre os registos do espaço na data selecionada para evitar condições de corrida (`RF10`, `RNF03`).
  5. O sistema verifica que o espaço não está `Inativo`, que não existem períodos de manutenção agendados nem bloqueios administrativos no intervalo (`RF07`, `RF10`, `RF15`) e que todos os blocos solicitados se encontram livres (ou que todos os blocos ocupados cumprem estritamente os requisitos de sobreposição de `RN04`).
  6. O sistema insere a reserva com estado `Confirmada` (associada ao titular) e o respetivo registo de auditoria com autor e carimbo temporal (`RF18`), concluindo a transação (`COMMIT`).
  7. O sistema despoleta o enfileiramento/envio assíncrono do e-mail de confirmação (`UC13` / `RF16`) ao titular e apresenta o comprovativo na interface em menos de $2\text{ segundos}$ (`RNF01`, `RNF02`).
* **Fluxos Alternativos:**
  * **FA01 — Sobreposição (Preempção) por Prioridade (`UC05` / `RF12`):** Se o pedido cumprir todas as regras de elegibilidade do requisitante e todos os blocos ocupados no intervalo solicitado pertencerem a reservas `Confirmada` elegíveis para sobreposição (`Aluno` não criadas por `Administrativo` com início a $\ge 24\text{ horas}$ para `Docente`; `Aluno` ou `Docente` com qualquer antecedência futura para `Administrativo`), o sistema aciona a extensão `UC05` para confirmar a preempção.
  * **FA02 — Sugestão Automática de Espaços Alternativos (`UC06` / `RF17`):** Se o espaço escolhido estiver indisponível no horário pretendido sem possibilidade de sobreposição elegível, o sistema aciona a extensão `UC06` para sugerir espaços livres equivalentes.
* **Fluxos de Exceção:**
  * **FE01 — Violação de Regra de Perfil, Quota ou Permissão de Sobreposição (`RN01`–`RN04`, `RF11`, `RF12`):** Se o pedido incidir sobre horário passado, violar limites de quota/duração/antecedência ou tentar ocupar/sobrepor blocos sem permissão hierárquica ou temporal (ex.: `Aluno` a tentar reservar bloco ocupado, `Docente` a tentar sobrepor `Docente`, reserva criada por `Administrativo` ou `Aluno` a $< 24\text{h}$, ou intervalo com mistura de blocos elegíveis e não elegíveis), o sistema recusa a reserva e informa explicitamente a regra incumprida.
  * **FE02 — Conflito Detetado na Transação (Concorrência, `RNF03`):** Se outro utilizador confirmar o mesmo bloco milissegundos antes, o bloqueio transacional (`SELECT ... FOR UPDATE`) deteta a ocupação, executa `ROLLBACK` e informa que o horário acabou de ser ocupado.

---

### UC05 — Sobrepor Reserva por Prioridade

* **Identificador:** `UC05`
* **Ator Principal:** `Docente` ou `Administrativo`
* **Ator Secundário:** Servidor SMTP (via `UC13`)
* **Requisitos Relacionados:** `RN03`, `RN04`, `RN06`, `RF03`, `RF10`, `RF11`, `RF12`, `RF16`, `RF18`, `RNF02`, `RNF03`, `RNF04`
* **Descrição:** Estende o processo de reserva (`UC04`) permitindo que um `Docente` ou `Administrativo` (este último em nome de um `Aluno` ou `Docente`) assuma um intervalo ocupado por uma ou mais reservas ativas de perfis hierarquicamente inferiores ($\text{Administrativo} > \text{Docente} > \text{Aluno}$, sem distinção de tipo de atividade e sem exigência de motivo escrito), alterando o estado das reservas afetadas para `Sobreposta`.
* **Pré-condições:** Todos os requisitos da reserva estão cumpridos, o utilizador está autenticado com perfil `Docente` (com todos os blocos ocupados no intervalo pertencentes exclusivamente a `Aluno` não criadas por `Administrativo` a $\ge 24\text{ horas}$ e respeitando o seu limite diário por sala em `RN03`) ou `Administrativo` (com titular `Aluno` ou `Docente` selecionado e todos os blocos ocupados pertencentes a `Aluno` ou `Docente`, sem restrição mínima de antecedência).
* **Pós-condições:** As reservas afetadas transitam integralmente para `Sobreposta` (libertando as respetivas quotas e eventuais blocos adjacentes não ocupados), a nova reserva fica `Confirmada`, todas as transições são auditadas (`RF18`) e os titulares envolvidos (com conta ativa) são notificados por e-mail numa única execução consolidada (`UC13`, `RF16`).
* **Fluxo Principal:**
  1. Durante o `UC04`, ao detetar que todos os blocos ocupados no intervalo pretendido são elegíveis para preempção pelo perfil do requisitante (`RN04`, `RF12`), o sistema informa-o da possibilidade de sobreposição.
  2. O sistema solicita confirmação explícita da operação (sem exigir preenchimento de justificação escrita).
  3. O utilizador confirma a operação.
  4. Dentro de uma única transação SQL ACID com bloqueio exclusivo (`SELECT ... FOR UPDATE`, `RF10`, `RNF03`), o sistema revalida todas as regras de elegibilidade do requisitante (incluindo o limite de $4\text{h}$ diárias na mesma sala contabilizando `Confirmada` e `Concluída` para `Docente`, conforme `RN03`) e confirma que todas as reservas alvo continuam `Confirmada` e elegíveis para preempção (`RN04`).
  5. O sistema atualiza o estado de cada reserva alvo inteira para `Sobreposta` (registando o autor da sobreposição na auditoria e libertando de imediato toda a quota do(s) titular(es) afetado(s) e eventuais blocos adjacentes fora do novo intervalo, conforme `RN04` e `RN06`), insere a nova reserva como `Confirmada` e grava os registos de auditoria (`RF18`).
  6. Após `COMMIT`, o sistema executa de forma consolidada o `UC13` (`RF16`) para enfileirar exatamente uma notificação de sobreposição para cada titular afetado com conta ativa (informando a libertação imediata da respetiva quota) e uma notificação de confirmação para o novo titular (evitando duplicação de e-mails).
* **Fluxos de Exceção:**
  * **FE01 — Expiração da Janela de 24 Horas ou Alteração Concorrente (`RF12`, `RNF03`):** Se, entre a visualização e a confirmação, a antecedência de alguma reserva alvo (no caso de `Docente`) baixar das $24\text{ horas}$ ou ocorrer alteração concorrente, o sistema executa `ROLLBACK` e informa da impossibilidade de sobreposição.

---

### UC06 — Sugerir Espaços Alternativos

* **Identificador:** `UC06`
* **Ator Principal:** Utilizador (`Aluno`, `Docente`, `Administrativo` — acionado como extensão de `UC04`)
* **Requisitos Relacionados:** `RF17`, `RNF01`
* **Descrição:** Estende o processo de reserva (`UC04`) quando o espaço pretendido se encontra indisponível no horário selecionado (e não é elegível para preempção), apresentando até $3$ espaços disponíveis livres equivalentes.
* **Pré-condições:** O utilizador tentou efetuar uma reserva (`UC04`) num espaço indisponível para a data e blocos horários selecionados.
* **Pós-condições:** O utilizador visualiza até $3$ alternativas livres e pode selecionar uma delas para concluir a reserva no `UC04`.
* **Fluxo Principal:**
  1. Ao detetar indisponibilidade no `UC04` sem possibilidade de sobreposição, o sistema pesquisa espaços disponíveis livres na mesma data e blocos horários com a **mesma tipologia** e **lotação igual ou superior** ao espaço originalmente pretendido (`RF17`).
  2. O sistema seleciona até $3$ espaços alternativos ordenados por proximidade de lotação e apresenta-os na interface.
  3. O utilizador seleciona um dos espaços sugeridos, sendo redirecionado de volta ao fluxo de confirmação do `UC04` com o novo espaço pré-selecionado.
* **Fluxos Alternativos:**
  * **FA01 — Inexistência de Espaços Equivalentes Livres:** Caso não existam espaços livres com a mesma tipologia e lotação igual ou superior no horário pretendido, o sistema informa o utilizador e sugere regressar à pesquisa (`UC03`).

---

### UC07 — Consultar Agenda e Histórico Pessoal

* **Identificador:** `UC07`
* **Ator Principal:** `Aluno` ou `Docente`
* **Requisitos Relacionados:** `RN01`, `RF13`, `RNF01`, `RNF06`
* **Descrição:** Permite a qualquer utilizador com perfil `Aluno` ou `Docente` consultar a listagem das suas reservas futuras ativas e o histórico das suas reservas passadas ou encerradas, sem disparo de notificações.
* **Pré-condições:** O utilizador está autenticado com perfil `Aluno` ou `Docente`.
* **Pós-condições:** A agenda pessoal e o histórico são exibidos na interface sem modificação de dados.
* **Fluxo Principal:**
  1. O utilizador acede à área "As Minhas Reservas" (`RF13`).
  2. O sistema consulta as reservas tituladas pelo utilizador autenticado e apresenta duas secções distintas: **Reservas Futuras Ativas (`Confirmada`)** e **Histórico Passado / Encerrado (`Concluída`, `Cancelada`, `Sobreposta`)** (sendo a transição para `Concluída` efetuada de hora a hora pelo *cron* para todas as reservas cuja hora de fim já tenha passado, conforme `RN01`), exibindo espaço, data, intervalo horário e estado (`RF13`).
* **Fluxos Alternativos:**
  * **FA01 — Iniciar Cancelamento:** A partir de uma reserva listada em "Reservas Futuras Ativas", o utilizador pode acionar o botão "Cancelar Reserva", transitando para o `UC08`.

---

### UC08 — Cancelar Reserva Ativa

* **Identificador:** `UC08`
* **Ator Principal:** Utilizador (`Aluno`, `Docente`, `Administrativo`)
* **Ator Secundário:** Servidor SMTP (via `UC13`)
* **Requisitos Relacionados:** `RN03`, `RN06`, `RF03`, `RF14`, `RF16`, `RF18`, `RNF01`, `RNF02`, `RNF03`, `RNF04`
* **Descrição:** Permite ao titular cancelar uma reserva futura ativa da sua autoria (aplicando sinalização de cancelamento tardio se $< 2\text{ horas}$ antes do início), ou permite ao perfil `Administrativo` cancelar qualquer reserva futura ativa de qualquer utilizador sem restrições temporais nem exigência de justificação, libertando imediatamente os blocos e a quota.
* **Pré-condições:** O utilizador está autenticado e existe uma reserva futura com estado `Confirmada`.
* **Pós-condições:** A reserva selecionada passa ao estado `Cancelada` no histórico auditável (`RF18`), os blocos horários ficam imediatamente livres, a quota do titular é libertada (`RN06`) e a notificação de cancelamento é enfileirada/enviada por e-mail caso a conta do titular esteja ativa (`UC13`, `RF16`).
* **Fluxo Principal:**
  1. O utilizador seleciona uma reserva futura ativa (`Confirmada`) e aciona "Cancelar Reserva" (`RF14`).
  2. O sistema solicita confirmação da ação.
  3. Após confirmação, o sistema valida o *token* anti-CSRF (`RNF04`), inicia transação SQL (`RNF03`) e verifica que a reserva ainda não iniciou e pertence ao utilizador autenticado (ou que o operador possui perfil `Administrativo`).
  4. O sistema avalia a regra `RN06` (`RF14`): se o cancelamento for efetuado **pelo próprio titular** com antecedência $< 2\text{ horas}$ ($120\text{ minutos}$), assinala o registo com a etiqueta `Cancelamento Tardio`; se for efetuado por um `Administrativo`, **não** aplica a etiqueta `Cancelamento Tardio`.
  5. O sistema atualiza o estado da reserva para `Cancelada` (registando o autor e o carimbo temporal na auditoria em `RF18`), liberta imediatamente os blocos horários e a quota do titular (`RN06`), e conclui a transação (`COMMIT`).
  6. O sistema despoleta o enfileiramento/envio assíncrono do e-mail de cancelamento (`UC13` / `RF16`) ao titular (se a conta estiver ativa) e atualiza a listagem na interface em menos de $2\text{ segundos}$ (`RNF01`).
* **Fluxos Alternativos:**
  * **FA01 — Cancelamento Administrativo Irrestrito de Reservas de Terceiros (`RN03`, `RF14`):** A partir da grelha de disponibilidade da sala (`UC03`) ou da auditoria global (`UC12`), um utilizador `Administrativo` pode selecionar qualquer reserva futura `Confirmada` (de `Aluno` ou `Docente`) e cancelá-la a qualquer momento sem limite de antecedência e sem exigência de texto justificativo.
  * **FA02 — Desistência do Cancelamento:** O utilizador cancela o diálogo de confirmação no passo 2 e a reserva mantém-se no estado `Confirmada`.
* **Fluxos de Exceção:**
  * **FE01 — Reserva Já Iniciada ou Já Encerrada:** Se a hora de início da reserva já tiver sido ultrapassada ou o estado já for `Concluída`/`Cancelada`/`Sobreposta`, o sistema recusa o cancelamento e exibe aviso informativo.
  * **FE02 — Tentativa de Cancelar Reserva de Terceiro (`RF03`, `RF14`):** Se um utilizador `Aluno` ou `Docente` tentar submeter o ID de uma reserva pertencente a outro utilizador, o sistema bloqueia a ação com `HTTP 403`.

---

### UC09 — Gerir Catálogo e Manutenção de Espaços

* **Identificador:** `UC09`
* **Ator Principal:** `Administrativo` (Serviços Administrativos)
* **Ator Secundário:** Servidor SMTP (via `UC13`, como extensão condicional caso reservas futuras sejam canceladas)
* **Requisitos Relacionados:** `RN01`, `RN05`, `RN06`, `RF03`, `RF06`, `RF07`, `RF10`, `RF16`, `RF18`, `RNF03`, `RNF04`, `RNF06`
* **Descrição:** Permite aos Serviços Administrativos criar, editar e gerir a disponibilidade das salas de estudo, laboratórios e auditórios da instituição, distinguindo o agendamento/edição/cancelamento de períodos temporais definidos de manutenção (`Em Manutenção`) da desativação permanente por tempo indeterminado (`Inativo`), e cancelando apenas as reservas afetadas (sem eliminação física do espaço).
* **Pré-condições:** O utilizador está autenticado com perfil `Administrativo`.
* **Pós-condições:** O catálogo de espaços na base de dados reflete os dados criados ou atualizados, e eventuais reservas afetadas transitam para `Cancelada` com registo de auditoria (`RF18`) e notificação por e-mail (`UC13`).
* **Fluxo Principal (Criar Novo Espaço):**
  1. O operador `Administrativo` acede à secção "Gestão de Espaços".
  2. O sistema apresenta a listagem atual do catálogo e a opção "Novo Espaço".
  3. O operador aciona "Novo Espaço" e preenche: código único da sala, designação, tipologia (`Sala de Estudo`, `Laboratório` ou `Auditório`), localização, lotação máxima ($> 0$), elegibilidade para alunos, descrição em texto livre de equipamentos fixos incluídos (`RF06`) e estado operacional inicial (`Ativo`).
  4. O operador submete o formulário.
  5. O sistema valida o *token* anti-CSRF (`RNF04`), verifica a unicidade do código da sala e confirma que a lotação é um inteiro positivo ($> 0$, `RF06`).
  6. O sistema persiste o novo espaço na base de dados e apresenta mensagem de sucesso.
* **Fluxos Alternativos:**
  * **FA01 — Editar Espaço Existente (`RF06`):** O operador seleciona um espaço da tabela e altera os seus atributos (designação, tipologia, localização, lotação máxima, elegibilidade para alunos ou descrição de equipamentos fixos). Alterações de designação, localização, lotação máxima ou equipamentos fixos não cancelam reservas futuras. Caso a alteração retire a elegibilidade para alunos (incluindo mudança de tipologia para `Auditório`) existindo reservas futuras `Confirmada` de alunos, o sistema exibe um **aviso listando as reservas que serão canceladas**, dando a opção de **prosseguir com a alteração e o cancelamento automático dessas reservas** (`Cancelada`, sem `Cancelamento Tardio`, registando na auditoria `RF18` e estendendo para `UC13`) ou **cancelar a edição** para rever manualmente essas reservas; todo o histórico anterior mantém-se intacto.
  * **FA02 — Agendar, Editar ou Cancelar Período de Manutenção Definido (`Em Manutenção`, `RN01`, `RN05`, `RF07`, `RF10`):** O operador seleciona um espaço `Ativo` e agenda (ou edita diretamente, caso pretenda antecipar o fim de uma manutenção) uma janela temporal futura de manutenção com **data/hora de início e data/hora de fim** conhecidas em granularidade horária (sempre futuras, conforme `RN01`, sem sobreposição com outras manutenções ou bloqueios administrativos, conforme `RN05`, e sem alterar o estado base `Ativo` do espaço fora dessa janela). O sistema identifica todas as reservas futuras `Confirmada` que caem **dentro dessa janela temporal**, alerta o operador e, mediante confirmação dentro da transação SQL (`RF10`, `RNF03`), transita **apenas essas reservas** para **`Cancelada`** (sem `Cancelamento Tardio`), mantendo intactas todas as reservas fora da janela de manutenção, regista na auditoria (`RF18`) e estende para `UC13`. O operador pode igualmente **cancelar/remover** um período de manutenção futuro agendado, libertando de imediato os respetivos blocos e registando a remoção na auditoria (`RF18`). Para `Aluno` e `Docente`, os blocos dentro da janela surgem como `Indisponível`.
  * **FA03 — Desativar ou Reativar Espaço por Tempo Indeterminado (`Inativo` / `Ativo`, `RF07`):** O operador altera o estado base de um espaço para `Inativo` (desativado por tempo indeterminado, sem eliminação física) ou `Ativo`. Ao desativar (`Inativo`), o espaço surge como `Indisponível` para `Aluno` e `Docente`, deixando de aceitar novas reservas, bloqueios ou manutenções até reativação manual; existindo reservas futuras `Confirmada`, o sistema alerta o operador e, mediante confirmação dentro da transação SQL (`RNF03`), transita todas as reservas futuras para **`Cancelada`** (sem `Cancelamento Tardio`), registando na auditoria (`RF18`) e estendendo para `UC13`.
* **Fluxos de Exceção:**
  * **FE01 — Código Duplicado ou Intervalo de Manutenção Inválido (`RN01`, `RN05`, `RF06`, `RF07`):** Se o código já existir, a lotação for $\le 0$, o espaço estiver `Inativo`, ou a janela de manutenção incidir no passado, tiver data/hora de fim anterior ou igual à de início, ou se sobrepuser a outra manutenção ou bloqueio administrativo já agendado no mesmo espaço, o sistema rejeita a gravação, mantém os dados no formulário e destaca os campos inválidos.

---

### UC10 — Gerir Bloqueios Administrativos

* **Identificador:** `UC10`
* **Ator Principal:** `Administrativo` (Serviços Administrativos)
* **Ator Secundário:** Servidor SMTP (via `UC13`, como extensão condicional)
* **Requisitos Relacionados:** `RN01`, `RN03`, `RN05`, `RN06`, `RF03`, `RF10`, `RF15`, `RF16`, `RF18`, `RNF03`, `RNF04`
* **Descrição:** Permite aos Serviços Administrativos criar e remover bloqueios temporais pontuais em qualquer espaço `Ativo` (por categoria operacional de limpeza ou evento institucional, sem exigência de texto justificativo), impedindo bloqueios sobrepostos a outros bloqueios ou manutenções e cancelando (`Cancelada`) eventuais reservas ativas existentes no período.
* **Pré-condições:** O utilizador está autenticado com perfil `Administrativo`.
* **Pós-condições:** O bloqueio temporal é criado ou removido na base de dados com registo de auditoria (`RF18`), os blocos horários ficam marcados como `Indisponível` para alunos/docentes (`Bloqueado` para administradores) ou libertados na remoção, e eventuais titulares afetados são notificados (`UC13`, `RF16`).
* **Fluxo Principal (Criar Bloqueio Administrativo):**
  1. O operador `Administrativo` acede à secção "Bloqueios de Espaços".
  2. O operador seleciona o espaço (`Ativo`), uma data válida (não passada, conforme `RN01`), os blocos horários futuros (entre `08:00` e `24:00`) e a categoria operacional (`Limpeza` ou `Evento Institucional`, sem exigência de motivo escrito, conforme `RF15`).
  3. O operador submete o formulário.
  4. O sistema valida o *token* anti-CSRF (`RNF04`), confirma que o espaço está `Ativo` e que os blocos são futuros (`RN01`), verifica que não existe nenhum outro bloqueio administrativo nem período de manutenção sobreposto no mesmo espaço e horário (`RN05`, `RF15`) e verifica se existem reservas `Confirmada` no intervalo selecionado.
  5. Não existindo conflitos, o sistema grava o bloqueio numa transação SQL (`RF10`, `RNF03`) com registo de auditoria (`RF18`) e marca os blocos como indisponíveis (`RF08`, `RF15`).
* **Fluxos Alternativos:**
  * **FA01 — Existência de Reservas Ativas no Período Bloqueado (`RF15`, `UC13`):** Se existirem reservas `Confirmada` (de `Aluno` ou `Docente`) no intervalo escolhido, o sistema apresenta um alerta listando as reservas afetadas e solicita confirmação ao operador. Mediante confirmação, dentro da mesma transação SQL (`RF10`, `RNF03`), o sistema transita todas as reservas afetadas para **`Cancelada`** (sem aplicar `Cancelamento Tardio`), grava o bloqueio, regista a auditoria (`RF18`) e aciona a extensão `UC13` (`RF16`) para notificar os titulares afetados.
  * **FA02 — Remover Bloqueio Existente (`RF15`):** O operador seleciona um bloqueio ativo futuro e aciona "Remover Bloqueio"; o sistema encerra o bloqueio, regista a auditoria (`RF18`) e volta a disponibilizar os respetivos blocos horários.
* **Fluxos de Exceção:**
  * **FE01 — Data/Hora Passada, Espaço Inativo ou Sobreposição (`RN01`, `RN05`, `RF15`):** Se o intervalo horário já tiver decorrido, o espaço estiver `Inativo`, ou já existir um bloqueio ativo ou período de manutenção sobreposto no mesmo espaço e horário, o sistema rejeita a submissão e exibe mensagem de erro.

---

### UC11 — Gerir Contas de Utilizadores

* **Identificador:** `UC11`
* **Ator Principal:** `Administrativo` (Serviços Administrativos)
* **Requisitos Relacionados:** `RF03`, `RF05`, `RF16`, `RF18`, `RNF04`, `RNF05`
* **Descrição:** Permite aos Serviços Administrativos (a partir da conta de administrador inicial) criar contas internas (com perfil fixo `Aluno`, `Docente` ou `Administrativo`), editar dados cadastrais (validando unicidade do e-mail), redefinir palavras-passe e ativar ou desativar logicamente contas de utilizadores internos (sem eliminação física, sem alteração de perfil após criação, sem auto-registo público, sem recuperação automática de senha e impedindo que o operador desative a própria conta). Contas desativadas não recebem qualquer notificação por e-mail.
* **Pré-condições:** O utilizador está autenticado com perfil `Administrativo`.
* **Pós-condições:** Os dados, credenciais e estado da conta do utilizador encontram-se atualizados na base de dados.
* **Fluxo Principal (Criar Conta Interna):**
  1. O operador `Administrativo` acede à secção "Gestão de Utilizadores".
  2. O operador seleciona "Novo Utilizador" e preenche os dados mínimos necessários (`RF05`, `RNF05`): nome completo, endereço de e-mail institucional único (utilizado como *username* de autenticação), perfil (`Aluno`, `Docente` ou `Administrativo` — fixo após criação) e palavra-passe inicial.
  3. O operador submete o formulário.
  4. O sistema valida o *token* anti-CSRF (`RNF04`), verifica a unicidade do endereço de e-mail institucional e confirma o comprimento mínimo da palavra-passe ($\ge 8$ caracteres).
  5. O sistema gera o *hash* criptográfico da palavra-passe (`password_hash`, `RNF04`), grava a conta com estado `Ativa` (`RF05`) e apresenta mensagem de sucesso (sem disparo de notificação por e-mail).
* **Fluxos Alternativos:**
  * **FA01 — Editar Dados ou Redefinir Palavra-Passe (`RF05`):** O operador seleciona um utilizador existente, atualiza o nome ou endereço de e-mail institucional (validando a unicidade do novo e-mail na base de dados; o perfil permanece bloqueado à edição) ou define uma nova palavra-passe ($\ge 8$ caracteres) em caso de esquecimento por parte do utilizador, e grava as alterações (refletindo-se os dados atualizados na sessão seguinte do utilizador, sem necessidade de invalidar sessões ativas em tempo real e sem disparo de e-mail).
  * **FA02 — Ativar ou Desativar Conta (`RF05`):** O operador altera o estado de uma conta de terceiro entre `Ativa` e `Inativa` (sem eliminação física do registo). Ao desativar uma conta (`Inativa`), o sistema impede imediatamente novos inícios de sessão (`UC01`) e transita automaticamente todas as reservas futuras `Confirmada` desse utilizador para **`Cancelada`** (libertando os espaços e registando na auditoria `RF18`), **sem envio de qualquer notificação por e-mail** para a conta desativada (`RF16`).
* **Fluxos de Exceção:**
  * **FE01 — E-mail Duplicado ou Tentativa de Desativar Própria Conta (`RF05`):** Se o endereço de e-mail institucional já estiver registado noutra conta (na criação ou na edição), ou se o operador `Administrativo` tentar desativar a sua própria conta, o sistema rejeita a operação e exibe mensagem de erro.

---

### UC12 — Consultar Auditoria Global

* **Identificador:** `UC12`
* **Ator Principal:** `Administrativo` (Serviços Administrativos)
* **Requisitos Relacionados:** `RN01`, `RF03`, `RF14`, `RF18`, `RNF01`, `RNF06`
* **Descrição:** Permite aos Serviços Administrativos consultar o registo histórico não destrutivo de todas as reservas, períodos de manutenção e bloqueios administrativos da instituição (criação, conclusão, cancelamento, sobreposição e remoção), com autor e carimbo temporal de cada ação, e acionar o cancelamento direto de reservas futuras ativas.
* **Pré-condições:** O utilizador está autenticado com perfil `Administrativo`.
* **Pós-condições:** A listagem cronológica auditável de reservas, períodos de manutenção e bloqueios é apresentada sem eliminação física de dados.
* **Fluxo Principal:**
  1. O operador `Administrativo` acede à secção "Auditoria Global".
  2. O sistema apresenta a vista consolidada com separadores ou filtros para **Reservas**, **Períodos de Manutenção** e **Bloqueios Administrativos**, filtráveis por espaço, utilizador/autor, intervalo de datas e estado (`Confirmada`, `Concluída`, `Cancelada`, `Sobreposta`, `Manutenção`, `Bloqueio Ativo`, `Bloqueio Removido`).
  3. O sistema exibe para cada registo o historial completo de criação e transições de estado com identificação do autor de cada operação e carimbo temporal (*timestamp*, conforme `RF18`), sem qualquer opção de eliminação física, disponibilizando ação direta para cancelar qualquer reserva futura `Confirmada` (`UC08` — FA01).

---

### UC13 — Enviar Notificação por E-mail

* **Identificador:** `UC13`
* **Ator Principal:** Sistema (desencadeado obrigatoriamente via `«include»` por `UC04`, `UC05`, `UC08` ou condicionalmente via `«extend»` por `UC09`, `UC10` aquando do cancelamento automático de reservas de titulares com conta ativa)
* **Ator Secundário:** Servidor SMTP
* **Requisitos Relacionados:** `RF16`, `RNF01`, `RNF02`, `RNF05`, `RNF07`
* **Descrição:** Caso de uso interno responsável por enfileirar (após `COMMIT` transacional) e despachar de forma assíncrona ao Servidor SMTP as notificações automáticas por correio eletrónico sempre que uma reserva de um titular com conta `Ativa` é confirmada, cancelada ou sobreposta. Contas desativadas (`Inativa`) não recebem qualquer notificação. *(Nota: nos Incrementos 1 e 2 opera como stub de inserção na tabela de fila; no Incremento 3 ativa o despacho SMTP via cron).*
* **Pré-condições:** Uma transação de criação (`UC04`), sobreposição (`UC05`) ou cancelamento (`UC08`, `UC09` ou `UC10`) de reserva de um titular com conta `Ativa` foi concluída com sucesso (`COMMIT`) na base de dados.
* **Pós-condições:** A notificação é registada imediatamente na fila da base de dados (`notificacoes_pendentes`) sem atrasar a resposta HTTP (`RNF01`) e submetida ao Servidor SMTP pelo processo assíncrono num prazo máximo de $2\text{ minutos}$ em condições normais de disponibilidade SMTP (`RF16`, `RNF02`).
* **Fluxo Principal:**
  1. Imediatamente após o `COMMIT` da transação principal (de forma consolidada, sem duplicações em caso de preempção, e verificando que a conta do titular se encontra `Ativa`), o sistema insere um registo na tabela de fila `notificacoes_pendentes` contendo: endereço de e-mail institucional do titular, código/designação do espaço, data, intervalo horário e novo estado da reserva (`Confirmada`, `Cancelada` ou `Sobreposta`).
  2. O processo assíncrono em *background* (*cron job* executado a cada minuto, conforme `RNF07`) bloqueia os registos pendentes em processamento (`SELECT ... FOR UPDATE` / bloqueio de linha, conforme `RNF02`) para evitar envios duplicados.
  3. O processo compõe o assunto e o corpo da mensagem informativa de acordo com o novo estado da reserva (`RF16`), incluindo explicitamente nos casos de `Cancelada` ou `Sobreposta` a indicação de que os blocos horários e a respetiva quota do titular foram restituídos de imediato.
  4. O processo estabelece ligação autenticada ao Servidor SMTP (utilizando credenciais armazenadas fora do repositório Git, conforme `RNF05`), despacha a mensagem dentro do limite de $2\text{ minutos}$ (`RNF02`) e marca o registo na fila como enviado com carimbo temporal.
* **Fluxos de Exceção:**
  * **FE01 — Falha de Comunicação com o Servidor SMTP (`RNF02`):** Se o Servidor SMTP estiver temporariamente indisponível ou recusar a ligação, o processo assíncrono incrementa o contador de tentativas, regista o erro no *log* do servidor e mantém o registo na fila até ao máximo de $3$ tentativas; após a 3.ª falha consecutiva, o estado do registo na fila passa a `Falhado` e deixa de ser reprocessado pelo *cron*, sem qualquer impacto nas transações já confirmadas na base de dados.