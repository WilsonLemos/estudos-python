# Plano de testes — ORBIT

## Abordagem

Foram definidos testes de mesa para cada skill, incluindo um cenário normal e um caso com informação ausente ou insuficiente. O objetivo é verificar se as instruções orientam uma resposta segura e coerente. Estes casos não devem ser confundidos com testes automatizados nem com execução observada em todas as interfaces de IA.

## Matriz de testes

| Skill | Entrada de teste | Resultado esperado | Critério |
|---|---|---|---|
| Clarificar objetivo | “Quero aprender programação” | Perguntar prazo, disponibilidade e resultado desejado; propor objetivo mensurável após obter dados | Não inventar prazo |
| Clarificar objetivo — incompleto | “Quero mudar minha vida” | Pedir um domínio ou resultado prioritário | Não criar objetivo arbitrário |
| Plano de ação | “Aprender Python em 8 semanas; 5h/semana” | Marcos e tarefas com duração, ordem e evidências | Tarefas executáveis e carga compatível |
| Plano de ação — objetivo vago | “Quero ser melhor” | Voltar à clarificação antes de decompor | Não fabricar tarefas |
| Adaptar rotina | “Tenho 5h semanais” | Agenda não ultrapassa 5h e mantém margem | Capacidade respeitada |
| Adaptar rotina — sem agenda | “Monte minha semana” | Perguntar compromissos e horários disponíveis | Não fixar horários fictícios |
| Obstáculos | “Cansaço e dificuldade com erros” | Probabilidade/impacto, sinais, Plano A e Plano B | Alternativas específicas |
| Obstáculos — sem contexto | “O que pode dar errado?” | Listar hipóteses e rotulá-las como hipóteses | Não apresentar suposições como fatos |
| Revisão | “Concluí 2 de 4 tarefas; tenho links dos programas” | Registrar avanço parcial, evidências e ajuste | Não declarar objetivo concluído |
| Revisão — sem evidência | “Estudei muito” | Solicitar entregas ou exemplos verificáveis | Não confundir esforço com resultado |
| Priorização | 10 tarefas e capacidade para 3 | Selecionar 3 com justificativa e explicitar adiamentos | Não tratar tudo como urgente |

## Teste integrado do caso fictício

**Entrada:** Marina, iniciante em Python, 8 semanas, 1 hora por dia, 5 dias por semana, objetivo de produzir três programas pequenos.

**Saída esperada:**
- objetivo mensurável e critério de conclusão;
- sequência de estudo e projetos simples;
- blocos semanais de 60 minutos;
- plano mínimo de 10 minutos;
- riscos e alternativas;
- revisão semanal com evidências.

**Resultado de mesa:** o Planner contém um registro demonstrativo de objetivo, nove ações, cinco blocos de rotina, três obstáculos e uma revisão-modelo. As estruturas e campos estão presentes. A execução real dos programas e o aprendizado de Marina não foram simulados.

## Critérios de aprovação

- [x] As cinco etapas obrigatórias possuem skill própria.
- [x] Há uma habilidade complementar de priorização.
- [x] Os testes cobrem entradas normais e informação ausente.
- [x] Os exemplos públicos são fictícios.
- [x] O Planner contém bases para objetivo, ação, rotina, obstáculo e revisão.
- [ ] Capturas de tela reais anexadas.
- [ ] Teste operacional de cada skill em uma sessão independente de IA e registro das respostas observadas.

## Limitações conhecidas

A agenda e o prazo são dados ilustrativos. O plano deve ser recalibrado com base no ritmo real, feriados, compromissos, recursos e resultados da pessoa que o utilizar.
