# MEMORANDO TÉCNICO - ANÁLISE DE VIABILIDADE PARA USO DE IA NO ATENDIMENTO ESTUDANTIL

**Para:** Direção Acadêmica, Coordenação Pedagógica, Setor Financeiro e Equipe de Tecnologia da Instituição de Ensino Digital 
**De:** Luís Paulo da Silva de Siqueira  
**Referência:** Projeto P1 — Análise de Viabilidade para um Caso Real (`trends-ia-projeto-p1`)  
**Objetivo:** Fundamentar tecnicamente onde, como e sob quais condições a IA deve — ou não deve — ser aplicada, orientando o futuro desenvolvimento do sistema de atendimento.

---

## 1. Sumário Executivo e Resposta à Pergunta Motriz

Uma instituição de ensino digital recebe milhares de mensagens mensais de estudantes sobre **matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual (AVA) e solicitações administrativas**. Hoje, a equipe humana lê as mensagens, identifica o assunto, encaminha para o setor responsável e, em alguns casos, prepara uma resposta inicial. Como essas mensagens podem conter **dados pessoais, informações financeiras, notas, documentos e histórico acadêmico**, a direção solicitou esta análise técnica antes de autorizar qualquer desenvolvimento de software.

> **Pergunta motriz:**  
> *"Esse problema deveria realmente ser resolvido com inteligência artificial?"*

**Resposta técnica:**  
**Não integralmente.** O problema não deve ser tratado como um projeto de automação total por Inteligência Artificial. A análise demonstra que a IA (por meio de Modelos de Linguagem — LLMs) é adequada apenas para tarefas específicas de interpretação de linguagem natural e apoio à redação, **sempre com supervisão humana e proteção estrita de dados**. Outras etapas devem ser resolvidas com **regras determinísticas convencionais** ou fluxos estruturados sem IA, e decisões sensíveis não devem ser automatizadas nas condições atuais.

Este memorando serve como base técnica para o **futuro desenvolvimento do sistema de atendimento**, definindo previamente quais módulos devem ser construídos com apoio de LLM, quais devem usar regras simples e quais exigem controle humano integral.

### 1.1. Visão Consolidada por Marco Incremental (Em construção)

| Marco (`tag`) | Foco da Etapa | Principais Entregas no Memorando |
|---|---|---|
| **`p1-basico`** | Compreensão e decomposição do problema | Decomposição das 6 atividades, análise aprofundada de 3 funcionalidades-chave, protótipo inicial (`Prompt v1`) e teste com casos fictícios. |
| **`p1-intermediario`** | Critérios de qualidade, testes e limites | Definição de métricas objetivas, refinamento iterativo (`Prompt v2`), testes com casos ambíguos/sensíveis e registro de falhas e limitações. |
| **`p1-avancado`** | Riscos, governança e recomendação final | Matriz de riscos éticos, legais (LGPD) e operacionais, salvaguardas e *human-in-the-loop*, diretrizes para o futuro sistema e parecer conclusivo. |

---

## 2. Nível Básico (`p1-basico`) — Decomposição do Problema e Protótipo Inicial

### 2.1. Decomposição das 6 Atividades Avaliadas

Para evitar decisões genéricas, cada atividade cogitada pela instituição foi avaliada segundo sua natureza, necessidade de regras, risco e adequação ao uso de LLM:

| # | Atividade Proposta | Natureza Principal | Adequação a LLM | Risco se Errar | Direcionamento Inicial |
|---|---|---|---|---|---|
| **1** | **Classificar mensagens por assunto** | Interpretação de linguagem e intenção | **Candidata (com ressalvas)** | Médio (roteamento incorreto e exposição de dados) | Testar triagem inicial com mascaramento prévio de dados e *fallback* humano. |
| **2** | **Identificar a prioridade da solicitação** | Regras de prazo, criticidade e contexto | **Baixa / Mista** | Alto (atraso em provas, matrículas ou cobranças críticas) | Priorizar regras baseadas em prazos e metadados; LLM apenas como apoio auxiliar. |
| **3** | **Encaminhar a mensagem ao setor responsável** | Mapeamento determinístico (`assunto -> fila`) | **Não recomendada** | Médio (retrabalho e demora no atendimento) | Resolver com regras fixas ou seleção estruturada no portal, sem LLM. |
| **4** | **Produzir um rascunho de resposta** | Geração de texto contextual | **Candidata (com revisão)** | Médio/Alto (informação imprecisa ou tom inadequado) | Usar apenas como apoio interno ao atendente, com revisão obrigatória antes do envio. |
| **5** | **Enviar automaticamente respostas simples** | Consulta a dados oficiais + envio externo | **Não recomendada agora** | Alto (resposta automática errada ao estudante) | Não implementar envio autônomo sem validação humana e fonte oficial confiável. |
| **6** | **Apoiar decisões (revisão de nota, benefício financeiro, medidas acadêmicas)** | Julgamento normativo e impacto direto no aluno | **Não recomendada** | Crítico (prejuízo acadêmico, financeiro ou jurídico) | Manter 100% sob análise e decisão humana; IA não deve emitir parecer decisório. |

### 2.2. Análise Aprofundada de 3 Funcionalidades-Chave

#### Funcionalidade A (Candidata a LLM): Classificar Mensagens por Assunto
1. **Problema real resolvido:** Reduzir o tempo de leitura inicial em mensagens abertas onde o estudante descreve o problema em texto livre sem escolher um assunto exato.
2. **Por que um LLM faz sentido aqui:** Mensagens estudantis misturam termos informais, abreviações e múltiplos tópicos no mesmo relato. Um LLM interpreta nuances de linguagem livre melhor do que regras simples por palavras-chave, inclusive identificando quando há múltiplos assuntos que exigem encaminhamento (`AMBIGUO_OU_MULTIPLO`).
3. **Dados de entrada e saída:**
   * *Entrada:* texto da mensagem fictícia/anonimizada (sem CPF, RG, número de matrícula ou dados bancários expostos).
   * *Saída:* categoria principal padronizada (`MATRICULA`, `DOCUMENTOS`, `PAGAMENTOS`, `CALENDARIO_ACADEMICO`, `REVISAO_NOTAS`, `ACESSO_AVA`, `SOLICITACOES_ADMINISTRATIVAS` ou `AMBIGUO_OU_MULTIPLO`), nível de confiança, indicador de triagem humana e justificativa curta.
4. **Consequências de erro:** Se o modelo errar a categoria, o chamado pode ir para a fila errada ou receber sinalização incorreta, atrasando a solução.
5. **Alternativa sem IA:** Formulários estruturados no portal do aluno com campos obrigatórios de assunto e subassunto, além de regras por palavra-chave para casos diretos. A alternativa sem IA é mais simples e previsível quando o canal já é estruturado; o LLM entra apenas onde há texto livre ambíguo ou não estruturado.
6. **Supervisão humana necessária:** Revisão humana sempre que `requer_triagem_humana` for verdadeiro, quando a confiança for média/baixa ou quando houver divergência entre a categoria prevista e o conteúdo do chamado.
7. **Conclusão preliminar:** **Viável de forma condicional**, apenas como apoio de triagem com anonimização prévia e encaminhamento para humano em casos incertos.

#### Funcionalidade B (Alternativa Mais Simples Sem IA): Encaminhar a Mensagem ao Setor Responsável
1. **Problema real resolvido:** Direcionar cada solicitação corretamente para o setor competente (secretaria, financeiro, coordenação pedagógica, suporte técnico do AVA).
2. **Por que um LLM não é a melhor escolha aqui:** Encaminhar uma mensagem já classificada ou vinda de um formulário estruturado é uma regra determinística (`categoria / tipo de solicitação -> fila do setor`). Usar um LLM para tomar essa decisão adiciona latência, custo e variabilidade desnecessária.
3. **Dados de entrada e saída:**
   * *Entrada:* categoria validada, tipo de vínculo/curso e fila de origem.
   * *Saída:* identificador da fila ou setor responsável no sistema de atendimento.
4. **Consequências de erro:** Chamado parado em setor incorreto, perda de SLA e frustração do estudante.
5. **Alternativa sem IA:** **Tabela de roteamento ou motor de regras fixas** no sistema da instituição, associando cada categoria e contexto a um setor específico e a uma fila de contingência humana.
6. **Supervisão humana necessária:** Manutenção periódica das regras pela gestão do atendimento quando setores, fluxos ou categorias mudarem.
7. **Conclusão preliminar:** **Não utilizar IA para o roteamento em si.** Regras determinísticas são mais confiáveis, baratas e auditáveis.

#### Funcionalidade C (Alto Impacto para o Estudante): Apoiar Decisões sobre Revisão de Nota, Benefício Financeiro ou Medidas Acadêmicas
1. **Problema real resolvido:** Avaliar a possibilidade de apoiar ou acelerar a triagem ou análise de demandas sensíveis que afetam diretamente notas, bolsas/benefícios financeiros ou situação disciplinar/acadêmica do estudante.
2. **Por que o uso de IA é crítico aqui:** Essas situações envolvem critérios normativos institucionais, documentos comprobatórios, histórico individual e consequências diretas sobre direitos e permanência do aluno. Um LLM pode interpretar mal regras, ignorar nuances de documentos ou gerar pareceres aparentemente convincentes mas incorretos.
3. **Dados de entrada e saída:**
   * *Entrada:* relato do estudante, notas/histórico, comprovantes (financeiros, médicos ou acadêmicos) e regulamento aplicável.
   * *Saída:* não deve gerar decisão ou recomendação de deferimento/indeferimento; no máximo, organização documental para análise humana.
4. **Consequências de erro:** Reprovação indevida, perda de benefício financeiro, aplicação injusta de medida acadêmica, ações administrativas/judiciais e dano severo à confiança institucional.
5. **Alternativa sem IA:** Fluxos estruturados de abertura de processo com checklist documental obrigatório e análise conduzida exclusivamente por equipe humana habilitada e comissões/setores responsáveis.
6. **Supervisão humana necessária:** **Decisão 100% humana**, com rastreabilidade de quem analisou e fundamentou o resultado final.
7. **Conclusão preliminar:** **Não utilizar IA para apoiar decisões nesse escopo nas condições atuais.**

### 2.3. Primeiro Prompt Protótipo (`Prompt v1`)

```text
Você é um assistente de triagem inicial de uma instituição de ensino digital.
Sua única função é analisar a mensagem de um estudante e classificá-la em EXATAMENTE UMA das categorias oficiais abaixo:

- MATRICULA (inscrição, trancamento, rematrícula, confirmação de vaga ou matrícula)
- DOCUMENTOS (declaração, histórico escolar, atestado, diploma, comprovante)
- PAGAMENTOS (boleto, mensalidade, cobrança, comprovante de pagamento, parcelas)
- CALENDARIO_ACADEMICO (datas de provas, prazos letivos, início/fim de aulas, feriados acadêmicos)
- REVISAO_NOTAS (contestação de nota, correção de avaliação, lançamento de nota)
- ACESSO_AVA (login, senha, erro no ambiente virtual, indisponibilidade de plataforma/aula)
- SOLICITACOES_ADMINISTRATIVAS (atualização cadastral, requerimentos gerais, transferências internas ou trâmites administrativos)
- AMBIGUO_OU_MULTIPLO (quando houver dois ou mais assuntos distintos, quando o texto for vago/incompleto ou quando não der para identificar o tema com segurança)

Regras obrigatórias:
1. Baseie-se APENAS no texto fornecido. Não invente informações, prazos ou regras institucionais.
2. Não inclua dados pessoais, financeiros, acadêmicos ou sensíveis (como nomes, CPFs, matrículas, valores ou notas) dentro da justificativa.
3. Defina "requer_triagem_humana" como true sempre que a categoria for AMBIGUO_OU_MULTIPLO, quando a confiança for BAIXA ou quando o caso envolver situação sensível (ex.: revisão de nota, dificuldade financeira, saúde).
4. Responda SOMENTE com um JSON válido, sem blocos de código (```) e sem texto antes ou depois.

Estrutura de resposta:
{
  "categoria": "NOME_DA_CATEGORIA",
  "confianca": "ALTA | MEDIA | BAIXA",
  "requer_triagem_humana": true | false,
  "justificativa_curta": "Explicação objetiva em até 15 palavras"
}

Mensagem do estudante:
"""
{{MENSAGEM_FICTICIA}}
"""