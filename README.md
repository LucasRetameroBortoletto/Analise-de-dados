#  Consultório de Dados

Projeto de estudos em **Ciência de Dados** com Python, composto por "consultorias" de análise exploratória sobre diferentes conjuntos de dados e por simulações de probabilidade.

##  Estrutura do projeto

```
consultorio/
├── assets/
│   └── termometro_temperatura_corrente.png
├── data/
│   ├── monitoramento_maquinas.csv
│   ├── student_habits_performance.csv
│   ├── vendas_eletronicos.csv
│   └── vendas_hamburgueria.csv
├── notebooks/
│   ├── consultorias/
│   │   ├── primeira-consultoria.ipynb
│   │   ├── segunda-consultoria.ipynb
│   │   └── terceira-consultoria.ipynb
│   └── simulacoes/
│       ├── probabilidade.ipynb
│       └── roleta.ipynb
├── requirements.txt
└── README.md
```

##  Consultorias

| Notebook | Base de dados | O que é analisado |
|---|---|---|
| `primeira-consultoria.ipynb` | `monitoramento_maquinas.csv` | Estatísticas descritivas do monitoramento de máquinas industriais e histograma da distribuição de temperatura (°C). |
| `segunda-consultoria.ipynb` | `vendas_eletronicos.csv` | Vendas de eletrônicos por categoria (histograma) e comparação de preços unitários entre categorias (boxplot). |
| `terceira-consultoria.ipynb` | `student_habits_performance.csv` | Mapa de calor de correlação entre hábitos de estudantes (horas de estudo, sono, redes sociais, Netflix, exercícios, saúde mental etc.) e a nota no exame. |

##  Simulações

| Notebook | Descrição |
|---|---|
| `probabilidade.ipynb` | Simula 100 lançamentos de uma moeda, calcula a porcentagem de caras e coroas e exibe o resultado em um gráfico de barras. |
| `roleta.ipynb` | Simula jogadas em uma roleta com 1 casa verde, 16 pretas e 16 vermelhas, calculando a frequência de cada cor e exibindo-a em um gráfico de barras. |

##  Bases de dados

- **monitoramento_maquinas.csv** — registros por máquina e turno: temperatura, consumo (kWh), peças produzidas/defeituosas e tempo de parada.
- **vendas_eletronicos.csv** — vendas com categoria, preço unitário, quantidade, região, canal de venda, avaliação e valor total.
- **student_habits_performance.csv** — hábitos e perfil de estudantes e sua nota no exame.
- **vendas_hamburgueria.csv** — vendas de uma hamburgueria com produto, período, forma de pagamento, canal, tempo de espera e avaliação *(disponível para análises futuras)*.

##  Tecnologias

- Python 3
- [pandas](https://pandas.pydata.org/) — manipulação de dados
- [NumPy](https://numpy.org/) — computação numérica
- [seaborn](https://seaborn.pydata.org/) e [Matplotlib](https://matplotlib.org/) — visualização
- Jupyter Notebook

##  Como executar

1. Clone o repositório e acesse a pasta do projeto:
   ```bash
   cd consultorio
   ```
2. (Opcional) Crie e ative um ambiente virtual:
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # Linux/macOS
   source .venv/bin/activate
   ```
3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
4. Abra os notebooks no VS Code ou no Jupyter e execute as células.

> **Observação:** os notebooks de consultoria carregam os dados com caminhos relativos (`../../data/...`), portanto devem ser executados a partir da própria pasta em que estão.
