# PERT Calculator

Calculadora de terminal em Python para estimar prazo de atividades pelo método PERT, com três cenários por atividade: otimista, mais provável e pessimista.

Projeto de estudo. Sem dependências externas, só biblioteca padrão do Python.

## O que calcula

Para cada atividade:

- estimativa PERT: `(O + 4M + P) / 6`
- desvio padrão: `(P - O) / 6`
- variância, índice de incerteza e classificação de risco (Baixo, Moderado ou Alto)

No fim, soma as atividades e mostra o prazo total esperado, o desvio padrão total e as faixas de confiança de 68%, 90% e 95%.

## Como usar

Requisito: Python 3 instalado.

```bash
git clone https://github.com/Devzinh/pert-calculator.git
cd pert-calculator
python main.py
```

Fluxo:

1. Escolha a unidade de tempo: dias, horas, semanas ou personalizada.
2. Informe o nome da atividade e os valores O, M e P. A regra é `O <= M <= P`, todos maiores que zero.
3. Repita para as outras atividades.
4. Pressione ENTER no nome da atividade para encerrar e ver o relatório.

## Exemplo

Entrada: unidade em dias, atividade Levantamento com O=2, M=3, P=5 e atividade Instalação com O=4, M=6, P=10.

Trecho do relatório:

```text
Atividade                   PERT     Desvio  Variância  Incerteza      Risco
Levantamento             3.17 di    0.50 di       0.25      15.8%   Moderado
Instalação               6.33 di    1.00 di       1.00      15.8%   Moderado

Atividades analisadas: 2
Estimativa total PERT: 9.50 dias
Desvio padrão total: ±1.12 dias

Faixas de prazo por nível de confiança:
•  68%: 8.39 a 10.61 dias
•  90%: 7.66 a 11.34 dias
•  95%: 7.31 a 11.69 dias
```

## Limitações

- As atividades são somadas em sequência. O programa não monta rede de dependências nem caminho crítico.
- Não salva as atividades entre execuções.

## Licença

MIT.
