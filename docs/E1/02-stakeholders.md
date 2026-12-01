## 02 - Análise de Stakeholders

A identificação e análise rigorosa dos _stakeholders_ permite alinhar expectativas, detetar conflitos cedo e definir estratégias de comunicação adequadas para cada interveniente do projeto **Reservas de Salas e Laboratórios**.

---

### 1\. Identificação e Classificação dos Stakeholders

| ID | Stakeholder | Categoria | Posição | Influência | Interesse | Função |
| --- | --- | --- | --- | --- | --- | --- |
| **S1** | **Serviços de Gestão de Espaços** | Utilizador final / Operação | Interno | Alta | Direto (Alto) | Negócio / Operacional |
| **S2** | **Direção da Instituição / Escola** | Cliente / Patrocinador | Interno | Alta | Indireto (Baixo/Médio) | Estratégica / Negócio |
| **S3** | **Docentes** | Utilizador final | Interno | Média | Direto (Alto) | Operacional |
| **S4** | **Alunos** | Utilizador final | Interno | Baixa | Direto (Alto) | Operacional |
| **S5** | **Serviços de Informática (SI/TI)** | Manutenção / Suporte | Interno | Média | Indireto (Médio) | Técnica / Suporte |
| **S6** | **Equipa de Desenvolvimento** | Equipa de projeto | Interno | Média | Direto (Alto) | Técnica |
| **S7** | **Equipa de Limpeza e Manutenção** | Afetados indiretamente | Interno | Baixa | Indireto (Baixo) | Operacional |

---

### 2\. Necessidades, Expectativas e Restrições

#### S1 - Serviços de Gestão de Espaços

*   **Necessidades explícitas:** Ferramenta centralizada para bloquear salas (manutenção, eventos), aprovar reservas especiais, visualizar ocupação e gerir cancelamentos sem trabalho manual repetitivo.
*   **Necessidades implícitas:** Redução drástica de chamadas telefónicas e emails a pedir salas; histórico auditável de quem reservou e cancelou cada espaço.
*   **Restrições:** O sistema não pode exigir formação técnica complexa e deve refletir fielmente os regulamentos internos da instituição.

#### S2 - Direção da Instituição / Escola

*   **Necessidades explícitas:** Otimização dos recursos físicos existentes, transparência na atribuição de espaços e cumprimento das normas institucionais.
*   **Necessidades implícitas:** Boa imagem institucional junto de alunos e docentes; conformidade legal (ex.: RGPD no tratamento de dados de utilizadores).
*   **Restrições:** Orçamento limitado e cumprimento de prazos académicos.

#### S3 - Docentes

*   **Necessidades explícitas:** Reservar rapidamente salas ou laboratórios com equipamento específico para aulas extra, avaliações ou reuniões; ter prioridade sobre reservas não letivas.
*   **Necessidades implícitas:** Confiança de que a sala estará efetivamente livre e preparada à hora marcada.
*   **Restrições:** Processo de reserva simples, sem burocracia excessiva para atividades académicas.

#### S4 - Alunos

*   **Necessidades explícitas:** Consultar facilmente salas de estudo ou laboratórios disponíveis em tempo real e reservar espaços para trabalhos de grupo.
*   **Necessidades implícitas:** Interface intuitiva (acessível no telemóvel) e notificações imediatas caso uma reserva seja cancelada ou alterada por prioridade superior.
*   **Restrições:** Limite máximo de horas semanais ou de reservas ativas simultâneas para evitar açambarcamento de salas.

#### S5 - Serviços de Informática (SI/TI)

*   **Necessidades explícitas:** Documentação técnica clara, arquitetura sustentável e facilidade de alojamento/manutenção.
*   **Necessidades implícitas:** Segurança da aplicação, facilidade de backups e ausência de dependências tecnológicas obsoletas ou inseguras.
*   **Restrições:** Cumprimento das políticas de segurança e privacidade de dados da instituição.

---

### 3\. Matriz Poder–Interesse

Com base no poder (capacidade de influenciar decisões e requisitos do projeto) e no interesse (grau em que são afetados pelo funcionamento diário do sistema), define-se o posicionamento nos quatro quadrantes:

```
      PODER ALTO
          ▲
          │   [Manter Satisfeito]              [Gerir de Perto e Envolver]
          │   • S2: Direção da Escola          • S1: Serviços de Gestão de Espaços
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

### 4\. Estratégia de Comunicação e Envolvimento

| Stakeholder | Quadrante | Canal de Comunicação | Frequência | Linguagem / Abordagem |
| --- | --- | --- | --- | --- |
| **S1 - Serviços de Gestão** | Gerir de perto | Reuniões de validação e protótipos (JAD/Demos) | Semanal / Por Iteração | Operacional e focada em regras de negócio |
| **S2 - Direção da Escola** | Manter satisfeito | Relatórios de progresso / Apresentação de marcos | Mensal / Por Marco | Estratégica e executiva (custo/benefício) |
| **S5 - Serviços de SI/TI** | Gerir de perto | Reuniões técnicas e documentação de arquitetura | Quinzenal | Técnica (requisitos não funcionais, segurança) |
| **S3 - Docentes** | Manter informado | Questionários, testes de usabilidade e email | Por Iteração (testes) | Operacional e prática |
| **S4 - Alunos** | Manter informado | Testes de usabilidade com protótipos (MVP) | Por Iteração (testes) | Informal, direta e focada na experiência (UX) |
| **S7 - Limpeza/Manutenção** | Monitorizar | Comunicação indireta via Serviços de Espaços | Quando necessário | Operacional (exportação de mapas de ocupação) |

---

### 5\. Análise de Conflitos Previsíveis e Mediação

*   **Conflito 1 (Antecedência vs. Flexibilidade):** Os **Docentes (S3)** pretendem reservar salas com vários meses de antecedência para eventos ou exames, enquanto os **Serviços de Gestão (S1)** necessitam de manter janelas livres para ajustar os horários letivos no início de cada semestre.
    *   _Mediação:_ Definir janelas temporais diferenciadas por perfil e estado do semestre (ex.: reservas antecipadas de docentes ficam em estado "Pendente" até à publicação oficial dos horários letivos).
*   **Conflito 2 (Prioridade vs. Garantia de Reserva):** Os **Alunos (S4)** querem garantia de que a sua sala de estudo não é retirada à última hora, enquanto os **Docentes (S3)** e os **Serviços (S1)** exigem poder requisitar qualquer espaço livre de aulas para avaliações urgentes.
    *   _Mediação:_ Implementar uma regra de negócio transparente de preempção: reservas de alunos podem ser substituídas por reservas letivas até $24$ horas antes, com notificação automática imediata e sugestão de sala alternativa livre.