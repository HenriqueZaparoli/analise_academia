## 📊 Insights da Acadêmia Evolution Fitness

### Contexto
Análise de churn realizado sobre uma base de 1.000 clientes da academia 
Evolution Fitness, com dados de perfil, plano contratado e status de cancelamento.

### Problema Identificado
Entre os clientes com status definido (720), a taxa de churn real é de 58,9%,
mais da metade cancelou o plano. O plano Mensal concentra alto volume de 
cancelamentos (136), reflexo da baixa barreira de saída. Adicionalmente, 
280 registros sem status definido comprometem a visibilidade real do problema.

### Principais Achados
- Taxa de churn real: 58,9% (base com status definido)
- Plano Anual: maior volume absoluto de cancelamentos (150) e de retenção (117)
- Plano Mensal: alto cancelamento (136) com apenas 91 ativos
- Plano Trimestral: menor retenção ativa (32) possível problema de atratividade
- 28% da base com status indeterminado, lacuna crítica de dados

### Tomada de Decisão
1. **Converter mensalistas** — criar incentivos para migração ao plano Trimestral 
   ou Anual (desconto, meses grátis, benefícios exclusivos)
2. **Programa de onboarding** — acompanhar clientes nos primeiros meses com 
   metas de frequência e check-ins para reduzir evasão precoce
3. **Alerta de risco** — identificar clientes com baixa frequência + plano mensal 
   + poucos meses ativos para ação preventiva

### Ferramentas Utilizadas
- Python (pandas) — limpeza e tratamento dos dados
- Power BI — dashboard interativo
