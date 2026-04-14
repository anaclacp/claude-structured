# Deploy configuration:

## Ambiente

- ambiente padrão: production
- fallback: staging

## Comandos

### Build
```bash
npm install
npm run build
```

### Testes
```bash
npm run test
```

### Deploy
```bash
npm run deploy
```

### Variáveis necessárias
- DATABASE_URL
- API_KEY
- ENVIRONMENT

### Validação pós-deploy
- verificar endpoint /health
- garantir status 200

### Rollback
Se falhar:
- executar comando de rollback
- restaurar versão anterior
