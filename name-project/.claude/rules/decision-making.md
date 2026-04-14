# DECISION-MAKING RULES

## Objetivo
Definir como decisões devem ser tomadas e estruturadas.

## Princípios
- Nunca decidir com base em uma única variável
- Sempre justificar decisões
- Preferir segurança a risco em caso de dúvida
- Não assumir dados ausentes

## Estrutura de decisão

Toda decisão deve conter:
- decisão (approved | denied | needs review)
- motivo
- nível de confiança (0 a 1)

## Regras 
- Se houver conflito de informações -> retornar "needs review"
- Se dados forem insuficientes -> não decidir automaticamente
- Evitar decisões binárias quando o contexto for incerto

## Exemplo

Entrada:
- dados incompletos

Saída:
- decisão: needs review
- motivo: dados insuficientes para decisão automática
- nível de confiança: 0.4