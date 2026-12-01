# 03 — Registo de Riscos

Este documento identifica, avalia e define planos de resposta para os principais riscos técnicos, de negócio e de processo associados ao desenvolvimento do **Sistema de Reservas de Salas e Laboratórios**, incluindo explicitamente os riscos decorrentes da utilização de ferramentas de Inteligência Artificial no processo de engenharia e construção.

## 1. Critérios de Avaliação (Matriz Probabilidade × Impacto)

Cada risco é classificado segundo a sua **Probabilidade** de ocorrência (`Baixa`, `Média`, `Alta`) e o seu **Impacto** no projeto ou no produto (`Insignificante`, `Moderado`, `Catastrófico`), resultando num **Nível de Risco** (`Baixo`, `Médio`, `Alto`) que determina a prioridade de atuação:

| Probabilidade \\ Impacto | Insignificante | Moderado | Catastrófico | 
| ----- | ----- | ----- | ----- | 
| **Alta** | Médio | **Alto** | **Alto** | 
| **Média** | Baixo | Médio | **Alto** | 
| **Baixa** | Baixo | Baixo | Médio | 

* **Estratégias de Resposta:** `Evitar` (alterar o plano para eliminar a causa), `Mitigar` (reduzir probabilidade ou impacto), `Transferir` (passar o impacto a terceiros) e `Aceitar` (assumir e preparar contingência).

## 2. Tabela de Registo de RiscosQuem são esses placeholders?

| ID | Risco | Tipo | Prob. | Imp. | Nível | Resposta e Plano de Ação | Dono | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **R01** | **Condições de corrida (*race conditions*) na reserva simultânea:** Dois utilizadores submetem reservas para a mesma sala e horário no mesmo instante, originando dupla marcação (*overbooking*). | Técnico | Média | Catastrófico | **Alto** | **Mitigar:** Utilizar transações SQL com bloqueio de leitura/escrita (*pessimistic locking* / `SELECT ... FOR UPDATE`) no MariaDB e restrições de integridade antes de confirmar o registo, validando com testes de concorrência. | **Engenheiro de Backend e Base de Dados** | 
| **R02** | **Código gerado por IA com vulnerabilidades de segurança (OWASP Top 10):** O PHP ou SQL sugerido por ferramentas de IA (Copilot/Gemini/Claude) introduz falhas como *SQL Injection*, *XSS* ou quebras no controlo de acesso por perfil (RBAC). | Uso de IA / Segurança | Alta | Catastrófico | **Alto** | **Mitigar:** Exigir o uso obrigatório de *prepared statements* (PDO) em todas as consultas SQL, escapar saídas no HTML, aplicar revisão humana obrigatória via *Pull Request* e testar casos de acesso não autorizado por perfil. | **Engenheiro de Segurança e Qualidade (QA)** | 
| **R03** | **Alucinação ou suposição de requisitos pela IA:** Durante a geração de artefactos ou código, a IA inventa funcionalidades fora do âmbito (ex.: aprovações complexas ou *frameworks* não aprovadas) ou preenche lacunas ambíguas com lógica errada. | Uso de IA / Requisitos | Alta | Moderado | **Alto** | **Mitigar:** Fornecer sempre os documentos validados (`docs/`) como contexto explícito nos *prompts*, confrontar cada saída da IA com os requisitos aprovados e registar as rejeições/alterações no diário de engenharia. | **Analista de Requisitos / Product Owner** | 
| **R04** | **Dívida técnica e excesso de código gerado por IA (*Automation Bias*):** Aceitar blocos extensos de código PHP/jQuery gerados pela IA sem compreensão total, dificultando a depuração e a resposta ao pedido de mudança na aula 11. | Uso de IA / Manutenção | Média | Moderado | **Médio** | **Evitar / Mitigar:** Limitar os *commits* a pequenas alterações compreendidas por ambos os elementos, aplicar refatoração contínua para manter o desenho simples e garantir que qualquer membro consegue explicar o código na defesa. | **Arquiteto de Software / Revisor de Código** | 
| **R05** | **Falhas na lógica de sobreposição e janelas temporais:** Erros no cálculo das janelas de antecedência (docentes vs. alunos) ou na anulação automática de reservas de alunos por docentes com $\ge 24\text{h}$ de antecedência, provocando cancelamentos indevidos ou falhas na notificação. | Negócio / Requisitos | Média | Catastrófico | **Alto** | **Mitigar:** Formalizar as regras de tempo e sobreposição em tabelas de decisão no E2 e desenhar casos de teste específicos com partições de equivalência e valores-limite (ex.: $23\text{h}59\text{m}$ vs. $24\text{h}00\text{m}$) no E3 antes da codificação. | **Analista de Requisitos e Engenheiro de Testes** | 
| **R06** | **Fuga de dados pessoais ou segredos em *prompts* e repositórios:** Envio acidental de nomes reais, emails institucionais ou credenciais de base de dados para ferramentas de IA externas ou *commits* no GitHub. | Uso de IA / Legal (RGPD) | Baixa | Catastrófico | **Médio** | **Evitar:** Utilizar exclusivamente dados fictícios em todos os *prompts*, testes e *seeds* da base de dados, e isolar credenciais de ambiente em ficheiros `.env` excluídos pelo `.gitignore`. | **Responsável de Configuração e DevOps (Git)** | 
| **R07** | **Atraso no cronograma devido ao pedido de mudança em janeiro:** A alteração de requisitos entregue pelo docente na sessão 11 (13/14 jan.) quebra funcionalidades já implementadas no Sprint 1 por falta de modularidade ou rastreabilidade. | Projeto / Processo | Média | Moderado | **Médio** | **Mitigar:** Manter a matriz de rastreabilidade atualizada (requisito $\rightarrow$ design $\rightarrow$ código $\rightarrow$ teste), separar a lógica de negócio da camada de apresentação e executar testes de regressão automatizados após a mudança. | **Scrum Master / Gestor de Projeto** | 
| **R08** | **Indisponibilidade ou indisciplina de um elemento da equipa:** Sobrecarga académica ou imprevisto de um dos dois membros reduz a capacidade de entrega durante os dois Sprints de janeiro. | Equipa / Gestão | Baixa | Moderado | **Baixo** | **Aceitar / Mitigar:** Manter propriedade coletiva do código, documentar todas as decisões técnicas no repositório e realizar revisões cruzadas frequentes para evitar silos de conhecimento. | **Scrum Master / Gestor de Projeto** | 

## 3. Monitorização e Revisão

* Este registo será revisto formalmente no início de cada entrega (`E2`, `E3`, `Sprint 1` e `Sprint 2`), reavaliando a probabilidade e o impacto dos riscos ativos e registando novos riscos caso surjam impedimentos técnicos ou alterações de âmbito.
