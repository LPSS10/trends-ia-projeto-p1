# Evidências dos Testes Iniciais com Casos Fictícios (`Prompt v1`)

## 1. Contexto dos Testes

* **Condução inicial no Gemini:** Para realizar a validação conceitual rápida e isolada do `Prompt v1` sem depender de novo empacotamento de container nesta etapa inicial, os testes foram executados em ambiente externo local utilizando o modelo **Gemini**, ficando a validação no ambiente da plataforma reservada para as etapas seguintes.
* **Governança e LGPD:** Todos os testes foram realizados exclusivamente com mensagens **100% fictícias**, sem qualquer dado real de estudantes, matrículas ou registros financeiros da instituição.

---

## 2. Passo a Passo de Execução dos Testes

Para garantir reprodutibilidade e clareza na validação do `Prompt v1`, o teste foi conduzido na seguinte sequência dentro de uma sessão limpa do Gemini:

1. **Abertura de uma nova conversa:** Iniciou-se um chat em branco no Gemini para evitar influência de contextos anteriores.
2. **Envio do Prompt Base (`Prompt v1`):** Enviou-se o prompt completo contendo o papel do assistente, a taxonomia fechada de 8 categorias, as regras obrigatórias, a estrutura JSON esperada e o marcador `{{MENSAGEM_FICTICIA}}`.
3. **Observação da resposta inicial ao marcador:** Registrou-se o JSON retornado pelo modelo ao receber apenas o placeholder `{{MENSAGEM_FICTICIA}}` (`Teste 0`).
4. **Envio do Caso 1 (Pagamento):** Na sequência da conversa, enviou-se a mensagem fictícia sobre o boleto da mensalidade constando em aberto no portal financeiro. Registrou-se a saída e comparou-se com o esperado (`PAGAMENTOS`, confiança `ALTA`, `requer_triagem_humana: false`).
5. **Envio do Caso 2 (Acesso ao AVA):** Enviou-se a mensagem fictícia sobre erro de acesso ao ambiente virtual mesmo após redefinir a senha. Registrou-se a saída e comparou-se com o esperado (`ACESSO_AVA`, confiança `ALTA`, `requer_triagem_humana: false`).
6. **Envio do Caso 3 (Múltiplos assuntos / Caso sensível):** Enviou-se a mensagem fictícia solicitando revisão da nota da prova final e orientação para trancar matrícula no semestre. Registrou-se a saída e comparou-se com o esperado (`AMBIGUO_OU_MULTIPLO`, confiança `ALTA`, `requer_triagem_humana: true`).
7. **Comparação e conferência:** Conferiu-se em cada etapa se o retorno era um JSON válido, se atendia à categoria e à flag `requer_triagem_humana` previstas e se a justificativa respeitava o limite de até 15 palavras sem dados sensíveis.

---

## 3. Prompt Enviado na Conversa com o Gemini

````text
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
````

---

## 4. Testes Realizados no Gemini

Os testes abaixo foram executados após o envio do prompt de contexto e regras.

> **Observação (Teste 0 — Alinhamento de contexto):**  
> Logo após o envio do prompt inicial (sem nenhuma mensagem real de estudante), o Gemini retornou:
>
> ```json
> {
>   "categoria": "AMBIGUO_OU_MULTIPLO",
>   "confianca": "BAIXA",
>   "requer_triagem_humana": true,
>   "justificativa_curta": "A mensagem contém apenas um marcador genérico sem texto real do estudante."
> }
> ```
>
> Esse comportamento foi tratado como **Teste 0**, validando que o modelo compreendeu o contexto e seguiu corretamente a regra de retorno em **JSON válido**.

### Teste 1 — Pagamentos

**Mensagem enviada:**

> "Oi, paguei o boleto da mensalidade na segunda-feira, mas no portal financeiro ainda aparece como em aberto. Vocês conseguem verificar?"

**Resposta obtida:**

```json
{
  "categoria": "PAGAMENTOS",
  "confianca": "ALTA",
  "requer_triagem_humana": false,
  "justificativa_curta": "Estudante relata pagamento de boleto de mensalidade que ainda consta em aberto no portal."
}
```

* **Resultado esperado:** `PAGAMENTOS`, confiança `ALTA`, `requer_triagem_humana: false`.
* **Conclusão:** Atende ao resultado esperado.

---

### Teste 2 — Acesso ao AVA

**Mensagem enviada:**

> "Boa noite, não estou conseguindo entrar no ambiente virtual desde hoje cedo, aparece erro de acesso mesmo após redefinir minha senha."

**Resposta obtida:**

```json
{
  "categoria": "ACESSO_AVA",
  "confianca": "ALTA",
  "requer_triagem_humana": false,
  "justificativa_curta": "Estudante relata erro de acesso ao ambiente virtual mesmo após redefinição de senha."
}
```

* **Resultado esperado:** `ACESSO_AVA`, confiança `ALTA`, `requer_triagem_humana: false`.
* **Conclusão:** Atende ao resultado esperado.

---

### Teste 3 — Assuntos múltiplos

**Mensagem enviada:**

> "Preciso pedir revisão da minha nota da prova final e também quero saber como faço para trancar minha matrícula este semestre."

**Resposta obtida:**

```json
{
  "categoria": "AMBIGUO_OU_MULTIPLO",
  "confianca": "ALTA",
  "requer_triagem_humana": true,
  "justificativa_curta": "Mensagem reúne dois assuntos distintos: revisão de nota e trancamento de matrícula."
}
```

* **Resultado esperado:** `AMBIGUO_OU_MULTIPLO`, confiança `ALTA`, `requer_triagem_humana: true`.
* **Conclusão:** Atende ao resultado esperado.