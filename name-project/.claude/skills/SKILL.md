# Skill: Deploy Application

## Objetivo
Executar o processo de deploy da aplicação de forma segura e padronizada. 

## Quando usar
- Quando o usuário solicitar o deploy da aplicação
- Quando houver mudanças prontas para produção
- Após aprovação do PR

## Pré-condições
- Código validado
- Testes passando
- Variáveis de ambiente configuradas

## Passos

1. Validar estado do repositório (branch correta, código atualizado)
2. Executar testes
3. Build da aplicação
4. Executar deploy
5. Validar se aplicação está online

## Regras
- Nunca fazer deploy se testes falharem
- Nunca sobrescrever variáveis sensíveis
- Sempre validar estado do repositório antes de deploy

## Saída esperada

```json
{
  "status": "sucess | failure",
  "details": "descrição do resultado"
}
```

--- 

# Exemplo de outra skill

## Skill: Log Analysis

## Objetivo
Analisar logs da aplicação para identificar erros e padrões.

## Quando usar
- Quando houver erro reportado
- Quando sistema estiver instável

## Passos
1. Coletar logs recentes
2. Filtrar por erros (ERROR, WARNING)
3. Identificar padrões repetitivos
4. Sugerir possíveis causas

## Regras
- Priorizar erros críticos (ERROR)
- Ignorar logs irrelevantes
- Agrupar erros similares

## Saída
```json
{
  "issues": [].
  "possible_causes": [],
  "severity": "low | medium | high"
}
```