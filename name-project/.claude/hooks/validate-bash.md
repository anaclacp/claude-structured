# Validate Bash

## Objetivo
Garantir que o código bash esteja correto, seguro e siga as melhores práticas.

## Regras
- Verificar sintaxe com `bash -n`
- Evitar uso de `eval`
- Usar `set -euo pipefail` para segurança
- Evitar variáveis globais
- Usar aspas para evitar word splitting
- Validar entradas de usuário 

## Exemplo de validação
```bash
#!/bin/bash
set -euo pipefail
# Verificar sintaxe
bash -n script.sh
# Validar entradas
if [[ -z "$1" ]]; then
    echo "Erro: argumento obrigatório"
    exit 1
fi
```

