
# BUSINESS RULES

## Objetivo
Definir como regras de negócio devem ser estruturadas e aplicadas no sistema.

## Princípios
- Regras devem ser explícitas e determinísticas
- Evitar ambiguidade
- Sempre considerar múltimas variáveis (não decisões isoladas)
- Regras devem ser auditáveis

## Estrutura padrão
Toda regra deve conter:
- Condição (if)
- Ação (then)
- Justificativa

---

## Exemplo de regra de negócio

### Descrição
Uma ação só pode ser executada se o recurso estiver em um estado válido.

### Condição
Se (if): 
- o recurso estiver em estado inválido para a operação

Então (else):
- bloquear a execução

### Ação
- retornar erro indicando o estado inválido
- não alterar dados

### Motivo
- garantir consistência do sistema
- evitar transições inválidas 

#### Exemplo

Recurso: pedido

Estados possíveis: "pending", "approved", "cancelled"

Regra: um pedido com status "cancelled" não pode ser alterado.

Entrada: 
status: cancelled
tentativa: atualizar pedido

Saída:
- erro: operação não permitida

