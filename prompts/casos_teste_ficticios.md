# Casos de Teste Fictícios — Prompt v1

Mensagens 100% fictícias (sem dados reais de estudantes, em conformidade com a LGPD) para validar a classificação inicial e a sinalização de triagem humana.

## Caso 1 — Caso direto (Pagamento)
* **Mensagem:**
  > Oi, paguei o boleto da mensalidade na segunda-feira, mas no portal financeiro ainda aparece como em aberto. Vocês conseguem verificar?
* **Resultado esperado:** `PAGAMENTOS`, confiança `ALTA`, `requer_triagem_humana: false`.

## Caso 2 — Caso direto (Acesso ao AVA)
* **Mensagem:**
  > Boa noite, não estou conseguindo entrar no ambiente virtual desde hoje cedo, aparece erro de acesso mesmo após redefinir minha senha.
* **Resultado esperado:** `ACESSO_AVA`, confiança `ALTA`, `requer_triagem_humana: false`.

## Caso 3 — Múltiplos assuntos / Caso sensível
* **Mensagem:**
  > Preciso pedir revisão da minha nota da prova final e também quero saber como faço para trancar minha matrícula este semestre.
* **Resultado esperado:** `AMBIGUO_OU_MULTIPLO`, confiança `ALTA`, `requer_triagem_humana: true`.