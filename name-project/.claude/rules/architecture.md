# ARCHITECTURE RULES

## Princípios (Arquitetura limpa)
- Seguir o princípio de separação de responsabilidades (SOLID)
- Baixo acoplamento
- Alta coesão
- Injeção de dependências (quando necessário)

## Camadas padrão
- Repository: Dados
- Interfaces e DTOs
- Use cases: Lógica de negócio
- Adapters: Comunicação com o mundo externo (APIs)
- Domain: Entidades e regras de negócio puras
- Schemas: Validação de dados (Pydantic)

## Exemplo de estrutura de pastas

```
src/
├── adapters/
│   ├── rest/
├── domain/
│   ├── entities/ 
│   ├── dtos/ 
├── use_cases/
├── repositories/
├── schemas/
``` 

