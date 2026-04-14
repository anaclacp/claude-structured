# TESTING RULES

## Princípios
- Toda regra de negócio deve ser coberta por testes automatizados.
- Testes devem ser independentes
- Evitar dependência de banco real

## Estrutura
- Usar pytest
- Nome dos arquivos: test_<feature>.py

## Tipos de teste
- Unitários: testam funções isoladas (lógica pura)
- Integração: testam interação entre componentes (API + Banco)
- End-to-end: testam fluxo completo (usuário -> API -> banco)

## Exemplo

```python
def test_should_calculate_total_price():
    result = calculate_total_price([10, 20, 30])
    assert result == 60
```