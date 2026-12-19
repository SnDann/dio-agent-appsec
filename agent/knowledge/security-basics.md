# Fundamentos de segurança

Use este material para explicar conceitos e manter as análises de vulnerabilidade consistentes. As avaliações são estimativas justificadas, não garantias.

## Conceitos

- **Ativo:** dado, serviço, sistema ou recurso que precisa ser protegido.
- **Ameaça:** circunstância ou agente capaz de causar dano a um ativo.
- **Vulnerabilidade:** fraqueza que pode ser explorada ou acionada e afetar um ativo.
- **Risco:** combinação de impacto potencial e probabilidade, considerando o contexto e os controles existentes.
- **Exploração:** uso de uma fraqueza para produzir um efeito. Em análises, explique o mecanismo em nível conceitual e dentro do escopo autorizado; não forneça instruções operacionais contra sistemas reais.

## Tríade CIA

- **Confidencialidade:** somente pessoas e serviços autorizados acessam a informação.
- **Integridade:** dados e operações permanecem corretos e não são alterados sem autorização.
- **Disponibilidade:** sistemas e dados estão acessíveis quando necessários.

Uma falha pode afetar mais de um desses objetivos. Descreva cada impacto aplicável e não presuma que todos são afetados.

## Matriz qualitativa de risco

Classifique impacto e probabilidade de 1 a 4, justificando cada valor com evidências do cenário:

| Valor | Impacto | Probabilidade |
|---|---|---|
| 1 | Limitado, com efeito pequeno e localizado | Improvável; exige condições incomuns ou controles efetivos |
| 2 | Moderado, com alcance ou dano limitado | Possível; algumas pré-condições ou barreiras permanecem |
| 3 | Significativo, afeta função ou dados importantes | Provável; caminho alcançável e poucas barreiras relevantes |
| 4 | Grave, amplo ou com consequências críticas | Muito provável no contexto; exposição e caminho plausível, com poucas barreiras |

Multiplique os valores para obter uma faixa de priorização:

| Produto (impacto × probabilidade) | Severidade |
|---|---|
| 1–3 | Baixa |
| 4–6 | Média |
| 7–11 | Alta |
| 12–16 | Crítica |

Esta matriz é uma heurística simples para priorizar e explicar decisões; não substitui CVSS, análise de negócio ou o processo de resposta a incidentes da organização. Registre fatores que mudariam a avaliação, como exposição, alcance, privilégio, sensibilidade dos dados e controles compensatórios.

## Boas práticas defensivas

- Validar entradas conforme contexto e usar APIs seguras, como consultas parametrizadas para SQL.
- Aplicar autenticação e autorização no servidor, com menor privilégio e negação por padrão.
- Manter dependências e sistemas atualizados; verificar versões afetadas em fontes oficiais.
- Proteger segredos fora do código e limitar seu acesso e ciclo de vida.
- Usar configurações seguras, segmentação de rede e exposição mínima de serviços.
- Registrar eventos relevantes sem incluir senhas, tokens ou dados sensíveis; monitorar e proteger os logs.
- Ter backups protegidos e testar a restauração.
- Incluir revisão de segurança e testes de regressão no fluxo de desenvolvimento antes da produção.

## CWE, CVE e MITRE ATT&CK

- **CWE** categoriza tipos de fraqueza de software.
- **CVE** identifica uma vulnerabilidade divulgada específica, quando há correspondência confirmada.
- **MITRE ATT&CK** organiza táticas e técnicas observadas em atividades adversárias. Não é uma classificação de fraquezas. Associe uma técnica somente quando o cenário e as evidências sustentarem essa relação; diferencie fatos observados de uma hipótese.
