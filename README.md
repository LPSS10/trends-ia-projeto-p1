# P1 - Análise de Viabilidade Técnica para Uso de IA no Atendimento Estudantil

[![Programa](https://img.shields.io/badge/Programa-TrendsIA%20%7C%20ResTIC%2057-blue)](https://github.com/LPSS10/trends-ia-projeto-p1)
[![Status](https://img.shields.io/badge/Etapa%20Atual-N%C3%ADvel%20B%C3%A1sico%20(p1--basico)-green)](#3-cronograma-incremental-e-marcos-tags-git)
[![Privacidade](https://img.shields.io/badge/Dados-100%25%20Fict%C3%ADcios%20(LGPD)-orange)](#5-governan%C3%A7a-e-prote%C3%A7%C3%A3o-de-dados)

Estudo de viabilidade técnica, operacional, ética e legal para avaliar a adoção de Inteligência Artificial (Modelos de Linguagem - LLMs) no fluxo de atendimento de uma instituição de ensino digital.

O propósito deste projeto é **o futuro desenvolvimento do sistema de atendimento**, estabelecendo com base em evidências empíricas quais módulos justificam o uso de IA, quais devem ser resolvidos por regras determinísticas convencionais e quais não devem ser automatizados nas condições atuais.

---

## 1. Contexto do Problema e Pergunta Motriz

Uma instituição de ensino digital recebe milhares de mensagens mensais de estudantes envolvendo sete eixos principais:
* Matrícula;
* Documentos acadêmicos;
* Pagamentos e questões financeiras;
* Calendário acadêmico;
* Revisão de notas;
* Acesso ao Ambiente Virtual de Aprendizagem (AVA);
* Solicitações administrativas gerais.

Atualmente, a equipe humana lê manualmente cada mensagem, identifica o tema, encaminha o chamado ao setor competente e, em situações específicas, elabora uma resposta inicial. Para ganhar escala e reduzir o tempo de resposta, a instituição cogita aplicar IA em seis atividades:
1. Classificar mensagens por assunto;
2. Identificar a prioridade da solicitação;
3. Encaminhar a mensagem ao setor responsável;
4. Produzir um rascunho de resposta;
5. Enviar automaticamente respostas consideradas simples;
6. Apoiar decisões sobre revisão de nota, concessão de benefício financeiro ou aplicação de medidas acadêmicas.

Como essas mensagens frequentemente contêm **dados pessoais, informações financeiras, notas, documentos e histórico acadêmico**, a direção solicitou este estudo técnico antes de autorizar qualquer desenvolvimento de software.

> **Pergunta Motriz:**  
> *"Esse problema deveria realmente ser resolvido com inteligência artificial?"*

---

## 2. Objetivos do Estudo (Base para o Futuro Sistema)

Este repositório consolida as evidências necessárias para orientar a arquitetura do **futuro sistema de atendimento**:
* **Decompor o problema** por natureza cognitiva, necessidade de regras de negócio e impacto na vida do estudante;
* **Comparar alternativas sem IA** (formulários estruturados, tabelas de roteamento e fluxos determinísticos) frente ao uso de LLMs;
* **Prototipar e testar prompts** com critérios objetivos de qualidade, avaliando taxa de acerto, aderência a formato e tratamento de ambiguidade;
* **Mapear riscos éticos, legais (LGPD) e operacionais**, definindo mecanismos obrigatórios de supervisão humana (*human-in-the-loop*);
* **Entregar uma recomendação técnica fundamentada** que delimite o escopo seguro de desenvolvimento do futuro sistema.

---

## 3. Cronograma Incremental e Marcos (Tags Git)

O projeto é construído de forma cumulativa em três marcos versionados no GitHub:

| Marco (Tag Git) | Nível | Escopo Principal da Entrega | Status |
|---|---|---|---|
| **`p1-basico`** | **Nível Básico** | Decomposição das 6 atividades, análise aprofundada de 3 funcionalidades-chave (candidata a LLM, alternativa sem IA e alto impacto), criação do `Prompt v1` e testes iniciais com 3 casos fictícios. | Em andamento |
| **`p1-intermediario`** | **Nível Intermediário** | Definição de métricas de qualidade, refinamento iterativo de prompts (`v2`), ampliação da bateria de testes com casos ambíguos/sensíveis e registro das limitações do modelo. | Planejado |
| **`p1-avancado`** | **Nível Avançado** | Matriz completa de riscos (LGPD, alucinação, viés e segurança), plano de governança e supervisão humana, arquitetura híbrida recomendada para o futuro sistema e resposta definitiva à pergunta motriz. | Planejado |

---

## 4. Estrutura do Repositório

```text
trends-ia-projeto-p1/
├── README.md                  # Visão geral, contexto, arquitetura do estudo e guia de reprodução
├── MEMORANDO_TECNICO.md       # Entregável principal com a análise incremental (Básico, Intermediário e Avançado)
├── prompts/                   # Versionamento dos prompts protótipos e casos de teste fictícios
│   ├── prompt_v1_classificacao.md
│   └── casos_teste_ficticios.md
└── evidencias/                # Registros das saídas obtidas no ambiente LLM Devel por versão