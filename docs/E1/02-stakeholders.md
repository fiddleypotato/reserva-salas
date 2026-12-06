# 02 — Análise de Stakeholders

A identificação e análise rigorosa dos *stakeholders* permite alinhar expectativas, detetar conflitos cedo e definir estratégias de comunicação adequadas para cada interveniente do projeto **Reservas de Salas e Laboratórios**.

---

## 1. Identificação e Classificação dos Stakeholders

| ID | Stakeholder | Categoria | Posição | Influência | Interesse | Função |
| --- | --- | --- | --- | --- | --- | --- |
| **S1** | **Serviços Administrativos** | Utilizador final / Operação | Interno | Alta | Direto (Alto) | Negócio / Operacional |
| **S2** | **Direção da Instituição / Escola** | Cliente / Patrocinador | Interno | Alta | Indireto (Baixo/Médio) | Estratégica / Negócio |
| **S3** | **Docentes** | Utilizador final | Interno | Baixa | Direto (Alto) | Operacional |
| **S4** | **Alunos** | Utilizador final | Interno | Baixa | Direto (Alto) | Operacional |
| **S5** | **Serviços de Informática (SI/TI)** | Manutenção / Suporte | Interno | Alta | Direto (Alto) | Técnica / Suporte |
| **S6** | **Equipa de Desenvolvimento** | Equipa de projeto | Interno | Média | Direto (Alto) | Técnica |
| **S7** | **Equipa de Limpeza e Manutenção** | Afetados indiretamente | Interno | Baixa | Indireto (Baixo) | Operacional |

---

## 2. Necessidades, Expectativas e Restrições

*(Nota: A **Equipa de Desenvolvimento (S6)** corresponde à própria equipa interna do projeto responsável pela engenharia, implementação e validação da solução, pelo que a análise abaixo e a matriz seguinte focam-se nos stakeholders externos à equipa de desenvolvimento.)*

### S1 - Serviços Administrativos

* **Necessidades explícitas:** Ferramenta centralizada para gerir o catálogo de espaços (incluindo períodos definidos de manutenção e desativação por tempo indeterminado) e contas internas (a partir de uma conta de administrador inicial), efetuar reservas pontuais em nome de alunos ou docentes sem restrições, bloquear salas (limpeza, eventos), visualizar ocupação global e gerir sobreposições/cancelamentos sem trabalho manual repetitivo.
* **Necessidades implícitas:** Redução drástica de chamadas telefónicas e emails a pedir salas; histórico auditável de quem reservou, sobrepôs e cancelou cada espaço.
* **Restrições:** O sistema não pode exigir formação técnica complexa e deve refletir fielmente os regulamentos internos da instituição.

### S2 - Direção da Instituição / Escola

* **Necessidades explícitas:** Otimização dos recursos físicos existentes, transparência na atribuição de espaços e cumprimento das normas institucionais.
* **Necessidades implícitas:** Boa imagem institucional junto de alunos e docentes; conformidade legal (ex.: RGPD no tratamento de dados de utilizadores).
* **Restrições:** Orçamento limitado e cumprimento de prazos académicos.

### S3 - Docentes

* **Necessidades explícitas:** Reservar rapidamente salas ou laboratórios com equipamento específico para aulas extra, avaliações ou reuniões (até $4\text{ horas}$ diárias por sala, podendo reservar noutros espaços e solicitar aos Serviços Administrativos caso necessitem de mais tempo na mesma sala); ter prioridade hierárquica sobre reservas de alunos.
* **Necessidades implícitas:** Confiança de que a sala estará efetivamente livre e preparada à hora marcada.
* **Restrições:** Processo de reserva simples, direto e sem etapas de aprovação burocrática.

### S4 - Alunos

* **Necessidades explícitas:** Consultar facilmente salas de estudo ou laboratórios disponíveis em tempo real e reservar espaços para trabalhos de grupo.
* **Necessidades implícitas:** Interface intuitiva (acessível no telemóvel) e notificações imediatas caso uma reserva seja cancelada ou sobreposta por prioridade superior.
* **Restrições:** Limite máximo de $1$ reserva ativa por dia (até $2\text{ horas}$), janela de antecedência ($24\text{ horas}$ a $14\text{ dias}$) e limite máximo de $2$ reservas ativas simultâneas (em dias distintos) para evitar açambarcamento de salas.

### S5 - Serviços de Informática (SI/TI)

* **Necessidades explícitas:** Documentação técnica clara, arquitetura sustentável e facilidade de alojamento/manutenção.
* **Necessidades implícitas:** Segurança da aplicação, facilidade de backups e ausência de dependências tecnológicas obsoletas ou inseguras.
* **Restrições:** Cumprimento das políticas de segurança e privacidade de dados da instituição.

### S7 - Equipa de Limpeza e Manutenção

* **Necessidades explícitas:** Conhecer, através dos Serviços Administrativos, os períodos em que as salas estão bloqueadas para limpeza ou em manutenção para executar o serviço sem interrupções.
* **Necessidades implícitas:** Previsibilidade operacional e ausência de utilizadores nas salas durante intervenções agendadas.
* **Restrições:** Não interagem diretamente com a plataforma, dependendo da coordenação operacional dos Serviços Administrativos.

---

## 3. Matriz Poder–Interesse

Com base no poder (capacidade de influenciar decisões e requisitos do projeto) e no interesse (grau em que são afetados pelo funcionamento diário do sistema), define-se o posicionamento nos quatro quadrantes:

```
      PODER ALTO
          ▲
          │   [Manter Satisfeito]              [Gerir de Perto e Envolver]
          │   • S2: Direção da Escola          • S1: Serviços Administrativos
          │                                    • S5: Serviços de Informática (SI/TI)
          │
          ├──────────────────────────────────────────────────────────────────────►
          │   [Monitorizar]                    [Manter Informado]         INTERESSE ALTO
          │   • S7: Equipa de Limpeza/Manut.   • S3: Docentes
          │                                    • S4: Alunos
          │
      PODER BAIXO
```

---

## 4. Estratégia de Comunicação e Envolvimento

| Stakeholder | Quadrante | Canal de Comunicação | Frequência | Linguagem / Abordagem |
| --- | --- | --- | --- | --- |
| **S1 - Serviços Administrativos** | Gerir de perto | Reuniões de validação e protótipos (JAD/Demos) | Semanal / Por Iteração | Operacional e focada em regras de negócio |
| **S2 - Direção da Escola** | Manter satisfeito | Relatórios de progresso / Apresentação de marcos | Mensal / Por Marco | Estratégica e executiva (custo/benefício) |
| **S5 - Serviços de SI/TI** | Gerir de perto | Reuniões técnicas e documentação de arquitetura | Quinzenal | Técnica (requisitos não funcionais, segurança) |
| **S3 - Docentes** | Manter informado | Questionários, testes de usabilidade e email | Por Iteração (testes) | Operacional e prática |
| **S4 - Alunos** | Manter informado | Testes de usabilidade com protótipos (MVP) | Por Iteração (testes) | Informal, direta e focada na experiência (UX) |
| **S7 - Limpeza/Manutenção** | Monitorizar | Comunicação indireta via Serviços Administrativos | Quando necessário | Operacional (consulta de ocupação) |

---

## 5. Análise de Conflitos Previsíveis e Mediação

* **Conflito 1 (Antecedência vs. Flexibilidade):** Os **Docentes (S3)** pretendem reservar salas com vários meses de antecedência para eventos ou exames, enquanto os **Serviços Administrativos (S1)** necessitam de manter autonomia operacional para ajustar espaços e horários quando necessário.
  * *Mediação:* Definir janelas temporais diferenciadas por perfil (`Alunos` com antecedência de $24\text{ horas}$ a $14\text{ dias}$, $1$ reserva/dia até $2\text{h}$ e máximo de $2$ reservas ativas em simultâneo; `Docentes` com antecedência de $1\text{ hora}$ a $180\text{ dias}$, com máximo de $4\text{h}$/dia por sala) com confirmação automática imediata (`Confirmada`, sem fluxos complexos de aprovação manual), mantendo os **Serviços Administrativos (S1)** com permissões totais para reservar (em nome de alunos ou docentes), sobrepor, cancelar ou bloquear espaços a qualquer momento.
* **Conflito 2 (Prioridade vs. Garantia de Reserva):** Os **Alunos (S4)** querem garantia de que a sua sala de estudo não é retirada à última hora, enquanto os **Docentes (S3)** e os **Serviços Administrativos (S1)** necessitam de poder requisitar espaços já reservados por estudantes.
  * *Mediação:* Implementar uma regra objetiva de prioridade hierárquica estrita ($\text{Administrativo} > \text{Docente} > \text{Aluno}$): reservas de alunos podem ser sobrepostas por `Docente` com pelo menos $24\text{ horas}$ de antecedência, e reservas de alunos ou docentes podem ser sobrepostas por `Administrativo` (em nome de um `Aluno` ou `Docente`) sem restrição de antecedência, libertando de imediato a quota do titular afetado e enviando notificação automática por e-mail.