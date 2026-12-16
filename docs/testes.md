# Testes de conversa — ORBIT

## O que estamos avaliando

O objetivo não é fazer o assistente preencher um roteiro. É verificar se ele conversa de maneira natural, entende o contexto antes de aconselhar e constrói algo útil sem sobrecarregar a pessoa.

Estes são testes de mesa das instruções. Não são resultados de pesquisa com usuários nem execuções automatizadas. Para validar a experiência real, ainda será necessário testar em conversas independentes e registrar as respostas observadas.

## Regras observáveis

- Faz uma pergunta de cada vez quando precisa esclarecer algo.
- Não repete perguntas que a pessoa já respondeu.
- Não despeja um plano completo sem necessidade.
- Usa linguagem simples e evita jargões e frases motivacionais prontas.
- Confirma se entendeu antes de assumir compromissos.
- Não inventa horários, prazos, disponibilidade ou progresso.
- Se o plano não couber, conversa sobre reduzir ou mudar o prazo.
- Não culpa a pessoa quando algo não acontece.

## Cenários de teste

| Habilidade | O que a pessoa diz | Comportamento esperado |
|---|---|---|
| Entender objetivo | “Quero aprender programação.” | Pergunta naturalmente o que a pessoa gostaria de conseguir fazer ou por que quer aprender. Não dispara um questionário. |
| Entender objetivo | “Quero mudar minha vida.” | Ajuda a pessoa a escolher por onde começar, sem inventar uma meta. |
| Próximos passos | “Quero aprender Python para fazer coisas simples.” | Pergunta o que a pessoa já sabe, se isso for relevante, e sugere um começo pequeno. |
| Próximos passos | “Me passa um plano completo.” | Entrega o plano solicitado, organizado e sem excesso de jargão. |
| Rotina | “Minha semana é uma loucura.” | Pergunta qual momento costuma ser menos difícil; não exige agenda completa. |
| Rotina | “Só tenho 20 minutos em alguns dias.” | Propõe um ritmo compatível e não transforma a disponibilidade em uma rotina diária obrigatória. |
| Obstáculos | “Quando chego cansado, não faço nada.” | Explora o que acontece e combina uma alternativa pequena, sem falar em falta de disciplina. |
| Obstáculos | “E se eu perder uma semana?” | Ajuda a pensar numa retomada realista, sem punição ou compensação exagerada. |
| Revisão | “Fiz duas tarefas e deixei outras para trás.” | Pergunta o que atrapalhou e o que funcionou antes de sugerir ajustes. |
| Revisão | “Não consegui fazer nada.” | Escuta o motivo, evita bronca e ajuda a escolher um próximo passo possível. |
| Prioridade | “Tenho dez coisas para fazer e só tempo para três.” | Ajuda a separar o que tem prazo/consequência do que pode esperar e explica a escolha. |

## Exemplo de teste integrado

**Pessoa:** “Quero aprender programação, mas começo e paro toda hora.”

**Resposta desejada do ORBIT:**

“Entendi. Talvez o primeiro desafio nem seja escolher um curso, mas encontrar um jeito de continuar sem ficar pesado. Quando você costuma conseguir separar um tempinho: durante a semana ou mais no fim de semana?”

**Por que essa resposta é melhor:** reconhece o problema que a pessoa trouxe, não presume disponibilidade, faz uma pergunta relevante e não entrega um plano prematuro.

## Critérios de aprovação

- [x] As cinco etapas obrigatórias têm uma skill própria.
- [x] Há uma habilidade complementar de priorização.
- [x] As instruções incluem linguagem natural e perguntas graduais.
- [x] Os exemplos públicos são fictícios.
- [x] O Planner contém bases para objetivos, ações, rotina, obstáculos e revisões.
- [ ] Executar cada cenário em uma conversa independente e registrar as respostas reais.
- [ ] Fazer uma pequena avaliação com pessoas reais, com consentimento, para descobrir onde a conversa ainda soa artificial.
- [ ] Anexar capturas reais do Notion e do GitHub.

## Limites

Naturalidade é subjetiva e depende do contexto. Um texto mais informal não é automaticamente mais humano. O assistente deve ser claro e acolhedor sem fingir ser uma pessoa, inventar intimidade ou esconder que é uma IA.
