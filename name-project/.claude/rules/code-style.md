# CODE-STYLE RULES

## Princípios Gerais
- Código deve ser legível e consistente.
- Evitar funções com mais de 30 linhas
- Nomes devem ser descritivos (sem abreviações)

## Python
- Usar tipagem com Pydantic sempre que possível
- Seguir padrão snake_case para variáveis e funções
- Evitar lógica de negócio em controllers

### Exemplo

X Errado:
```python
def calc(x, y):
    return x * y
```

✓ Certo:
```python 
def calculate_total_price(unit_price: float, quantity: int) -> float:
    return unit_price * quantity
```