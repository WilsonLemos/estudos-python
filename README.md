# ORBIT AI — Assistente Inteligente de Planejamento

> Um método assistido por IA para transformar objetivos em planos realistas, encaixados na rotina, preparados para imprevistos e acompanhados por evidências.

![Status](https://img.shields.io/badge/status-prot%C3%B3tipo%20documentado-blue)
![Notion](https://img.shields.io/badge/Planner-Notion-black)
![Skills](https://img.shields.io/badge/skills-6-purple)
![Dados](https://img.shields.io/badge/dados-demonstrativos-green)

## Visão geral

O ORBIT organiza o planejamento em um ciclo simples:

1. **Clarificar** o objetivo e definir como o sucesso será comprovado.
2. **Planejar** marcos e ações pequenas.
3. **Adaptar** as ações à rotina e à capacidade real.
4. **Antecipar** obstáculos e definir alternativas.
5. **Revisar** resultados, evidências e próximos passos.

Uma sexta habilidade opcional ajuda a priorizar quando existem mais tarefas do que tempo disponível.

## Componentes

- **Planner Notion:** bases de Objetivos, Ações e Projetos, Rotina, Obstáculos e Alternativas, Revisões de Progresso e Skills reutilizáveis.
- **Skills:** instruções independentes, reutilizáveis e testáveis em `skills/`.
- **Caso demonstrativo:** cenário fictício para demonstrar a aplicação sem expor dados pessoais.

## Acessar o Planner

[ORBIT AI — Planner no Notion](https://app.notion.com/p/438181eed11e8155ab00cb8409a76202)

> O acesso ao Planner depende das permissões do espaço Notion. O repositório é público; não inclua informações pessoais no Planner ou nos exemplos.

## Caso demonstrativo fictício

**Marina** é uma personagem fictícia que está começando a aprender Python.

- Prazo: 8 semanas.
- Disponibilidade: 1 hora por dia, 5 dias por semana.
- Resultado esperado: concluir três pequenos programas funcionais e explicar o que cada um faz.
- Rotina de exemplo: segunda a sexta, bloco de 60 minutos às 19h (horário ilustrativo, não uma recomendação universal).
- Plano mínimo: em dias difíceis, revisar por 10 minutos e executar um exemplo.
- Riscos considerados: cansaço, dificuldade com erros de código e perda de um dia de estudo.

O plano é uma demonstração de estrutura, não uma promessa de que qualquer pessoa aprenderá no mesmo prazo.

## Estrutura do repositório

```text
.
├── README.md
├── docs/
│   ├── metodologia.md
│   ├── testes.md
│   └── evidencias.md
└── skills/
    ├── 01-clarificar-objetivos/SKILL.md
    ├── 02-plano-de-acao/SKILL.md
    ├── 03-adaptar-rotina/SKILL.md
    ├── 04-antecipar-obstaculos/SKILL.md
    ├── 05-revisar-progresso/SKILL.md
    └── 06-priorizar-tarefas/SKILL.md
```

## Como usar

1. Abra o Planner do Notion.
2. Registre um objetivo com indicador e critério de conclusão.
3. Gere marcos e ações com a skill de plano de ação.
4. Distribua as ações na base de Rotina, sem preencher toda a agenda.
5. Registre riscos e Planos A/B.
6. Faça uma revisão periódica usando evidências.
7. Repriorize quando a capacidade disponível mudar.

As instruções das skills estão em arquivos `SKILL.md` separados e podem ser adaptadas para outros assistentes compatíveis com o formato Agent Skills.

## Princípios de qualidade

- Não inventar disponibilidade, prazos ou fatos ausentes.
- Fazer perguntas quando faltar informação essencial.
- Distinguir dados informados de hipóteses.
- Preferir ações observáveis e pequenas.
- Não confundir esforço com resultado.
- Não declarar uma meta concluída sem evidência.
- Ajustar o plano sem culpabilizar a pessoa.
- Preservar privacidade: exemplos públicos usam dados fictícios.

## Testes e evidências

Os cenários de teste, entradas, saídas esperadas e limitações estão em [docs/testes.md](docs/testes.md). O registro de evidências está em [docs/evidencias.md](docs/evidencias.md).

**Transparência:** o Planner e as seis instruções foram criados. Os testes descritos são testes de mesa documentais das regras e dos casos de borda; não representam uma execução automatizada de cada skill por um agente externo. Capturas de tela reais do Notion/GitHub ainda devem ser anexadas à documentação antes de uma entrega que exija evidência visual.

## Licença

MIT — consulte [LICENSE](LICENSE).
