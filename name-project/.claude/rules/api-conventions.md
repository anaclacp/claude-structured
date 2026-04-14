# API-CONVENTIONS RULES

```md id="y8nxrc"

## Padrão de rotas
- Sempre usar plural: /users, /orders, /products, etc.
- Evitar verbos na URL

## Métodos HTTP
- GET -> buscar
- POST -> criar
- PUT -> atualizar completamente
- PATCH -> atualizar parcialmente
- DELETE -> remover

## Respostas

### Sucesso
```json
{
  "data": { ... },
}
```

### Erro
```json
{
  "error": {
    "message": "Descrição do erro",
    "code": "ERROR_CODE",
  }
}
``` 

### Status Codes
- 200 OK: Requisição bem-sucedida
- 201 Created: Recurso criado com sucesso
- 400 Bad Request: Requisição malformada
- 401 Unauthorized: Falta de autenticação
- 403 Forbidden: Permissão negada
- 404 Not Found: Recurso não encontrado
- 500 Internal Server Error: Erro no servidor