# DIO Agent

> Seu mentor de tecnologia para aprender na [DIO](https://dio.me).

O **DIO Agent** é um agente de IA que acompanha você na sua jornada de estudos. Ele conhece as experiências da DIO (Bootcamps, Formações, Cursos, Desafios e muito mais) e ajuda você a estudar, praticar e planejar a sua carreira.

Você não precisa saber programar nem instalar nada complicado. Em **3 passos**, o seu mentor está pronto para usar.

---

## Três palavras para começar

- **Agente de IA:** um chatbot responde perguntas. Um *agente* pode ler contexto e seguir etapas para ajudar você a alcançar um objetivo.
- **Harness:** é o programa onde o agente roda. O agente é o mentor; o harness é o ambiente em que vocês interagem. O DIO Agent pode funcionar em diferentes harnesses.
- **Skill:** é uma habilidade descrita em um guia passo a passo. O agente identifica a necessidade e segue a skill correspondente.

Esses e outros termos estão no [Glossário](docs/glossary.md).

---

## Comece em 3 passos

### 1️⃣ Instale um harness

Recomendamos o **Google Antigravity**, que tem limites de uso generosos para quem está começando. Mas qualquer harness da lista funciona: escolha um e siga a instalação da documentação oficial dele.

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity (recomendado) | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

### 2️⃣ Baixe o DIO Agent e abra no harness

Baixe este repositório do jeito mais simples para você:

- **Com Git:** no terminal, rode `git clone https://github.com/digitalinnovationone/dio-agent.git`
- **Sem Git:** no topo desta página, clique no botão verde **Code**, depois em **Download ZIP**, e extraia a pasta.

Depois, abra no harness a pasta do projeto, a que tem o arquivo `AGENTS.md` (pelo Git, ela se chama `dio-agent`; pelo .zip, `dio-agent-main`). O harness lê esse arquivo sozinho, e o agente já sabe quem é: o seu mentor de estudos da DIO.

### 3️⃣ Converse

Fale naturalmente, com as suas palavras. Nas primeiras vezes, vale usar um dos [modelos de prompt](#-modelos-de-prompt) abaixo: quanto mais contexto você dá, melhor o agente ajuda.

---

## As skills do agente

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo | "Quero concluir este Bootcamp em 2 meses, me ajuda?" |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio, sem dar a resposta pronta | "Travei nesse desafio, me ajuda?" |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma simples, com analogias e exemplos | "Não entendi o que é uma API." |
| [Pesquisa na web](skills/web-search/SKILL.md) | Responde dúvidas atuais (versões, lançamentos, mercado) com fontes citadas | "Qual a versão estável do Node hoje?" |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas | "O que falta no meu GitHub para uma vaga júnior?" |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda você a escolher o próximo passo na Carreira AI Builder | "Qual Formação AI Builder combina comigo?" |
| [Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md) | Conduz uma análise defensiva, avalia impacto, probabilidade e severidade e orienta a correção | "Revise este trecho de código e me ajude a entender o risco e como validar a correção." |

A pesquisa na web usa a busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md), que tem uma opção gratuita.

## Análise de vulnerabilidades

O agente pergunta sobre o ativo, o ambiente, a exposição e a autorização antes de sugerir testes. Em seguida, reúne evidências, avalia impacto sobre confidencialidade, integridade e disponibilidade, estima a probabilidade e determina a severidade pela matriz definida no arquivo de conhecimento. A análise termina com uma proposta de correção e formas seguras de validá-la.

### Arquivos

- `skills/vulnerability-analysis/SKILL.md`: processo, limites defensivos e formato consistente de análise.
- `agent/knowledge/security-basics.md`: conceitos, tríade CIA, boas práticas e matriz de risco.
- `agent/persona.md`: comportamento do mentor ao tratar de segurança.
- `AGENTS.md`: registro da nova base de conhecimento e da skill para o agente.

### Teste no Hermes

Instale o Hermes seguindo a [documentação oficial](https://hermes-agent.nousresearch.com/docs), clone o repositório e abra um terminal na pasta que contém `AGENTS.md`. Inicie o Hermes nessa pasta:

```powershell
hermes
```

Para testar a etapa de esclarecimento de contexto, use código próprio em um laboratório local. Por exemplo:

> Estou estudando SQL Injection em um app local meu. Antes de analisar ou sugerir qualquer teste, pergunte o que ainda precisa saber sobre o escopo. Depois, explique o impacto, a probabilidade, a severidade e como eu poderia validar uma correção parametrizada.

Em um cenário como um servidor Ubuntu exposto à internet, o agente deve perguntar sobre ambiente, autorização, escopo e restrições antes de sugerir comandos. Não teste sistemas de terceiros. O mapeamento MITRE ATT&CK depende do contexto; a fraqueza deve ser classificada separadamente, por exemplo, com CWE.

No fluxo DevSecOps, use a análise antes da produção, registre o risco residual e confirme os testes de regressão. A matriz ajuda a priorizar; não substitui CVSS nem uma avaliação de segurança completa.

---

## Modelos de prompt

Copie, preencha o que está entre colchetes e envie. Não precisa de formato perfeito: o agente pede mais detalhes se precisar.

**Plano de estudos**

```
Quero montar um plano de estudos.
- Meu objetivo: [ex: ser dev back-end, concluir um Bootcamp]
- O que quero fazer na DIO: [link ou nome do Bootcamp, Formação, Aceleração ou Carreira]
- O que já tenho: [um plano de ação ou de estudos, se tiver]
- Meu nível hoje: [iniciante, intermediário, avançado]
- Tempo disponível: [ex: 1 hora por dia, de segunda a sexta]
```

**Destravar desafio**

```
Estou travado em um Desafio de [Código, Projeto ou Criativo] da DIO.
- O que o desafio pede: [cole o enunciado ou, no Desafio de Projeto, o link do repositório do desafio]
- Onde eu travei: [explique o ponto da dificuldade]
- Meu código ou repositório: [cole o código ou o link, se tiver]
Me ajuda a destravar sem dar a resposta pronta.
```

**Explicar conceito**

```
Me explica o conceito de [ex: API, laço de repetição, herança].
- Meu nível: [nunca vi, já ouvi falar, quero aprofundar]
```

**Caminho AI Builder**

```
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: [ex: um produto para o meu negócio, um software, agentes que automatizam processos, ainda não sei]
- Minha experiência com programação: [nenhuma, o básico, trabalho com desenvolvimento]
- Meu objetivo: [ex: mudar de carreira, tirar uma ideia do papel]
```

---

## Mantenha o DIO Agent atualizado

O DIO Agent evolui com o tempo. Se você usou Git, rode `git pull` no terminal, dentro da pasta (ou peça para o próprio agente rodar). Se baixou o .zip, baixe de novo.

---

## Estrutura do repositório

```
dio-agent/
├── README.md                Este guia
├── AGENTS.md                Definição do agente (lida pelo harness)
├── CLAUDE.md                Atalho para o Claude Code
├── agent/
│   ├── persona.md           A personalidade e o tom do agente
│   └── knowledge/           O que o agente sabe sobre a DIO
├── skills/                  Uma pasta por skill, cada uma com o seu SKILL.md
└── docs/
    ├── glossary.md          Glossário de termos
    └── youcom-mcp.md        Como conectar a busca do You.com
```

---

## Contribua

Tem uma ideia de skill? Veja [como criar uma skill](skills/README.md) e abra um pull request.

---

## Sobre este projeto

O DIO Agent foi criado para acompanhar você nos Bootcamps e Formações da DIO. A ideia é simples: aprender na era da IA fica mais fácil quando você tem um mentor disponível a qualquer hora.

Bons estudos.
