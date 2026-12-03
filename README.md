# Consultório de Análise de Dados e Simulação Estocástica

Repositório de notebooks analíticos, bases de dados tabulares e artefatos técnicos voltados à análise exploratória de dados (EDA), estatística descritiva, análise de correlação multivariada e simulação de probabilidade pelo método de Monte Carlo.

- **Stack principal:** Python `3.13.15`, `pandas 3.1.1`, `seaborn 0.13.2`, `matplotlib 3.11.2`, `numpy 2.5.5` e Jupyter (`nbformat 4.5` / `ipykernel 7.4.0`).
- **Contexto do projeto:** Conjunto de estudos práticos desenvolvidos no escopo de atividades acadêmicas de Banco de Dados e Ciência de Dados (`BCD/consultorio`), estruturado em estudos de caso de consultoria analítica (indústria, comércio eletrônico, educação e alimentação), experimentos de probabilidade discreta e curva de calibração de instrumentação industrial.
- **Status atual do ambiente:** Desenvolvimento local estruturado para versionamento, sem serviços ou relatórios publicados em ambiente remoto.

---

## Sumário

- [Estrutura de Pastas e Arquivos](#estrutura-de-pastas-e-arquivos)
- [Tecnologias, Bibliotecas e Pré-requisitos](#tecnologias-bibliotecas-e-pré-requisitos)
  - [Pré-requisitos de Execução](#pré-requisitos-de-execução)
- [Execução Local e Configuração](#execução-local-e-configuração)
- [Detalhamento Técnico das Funcionalidades](#detalhamento-técnico-das-funcionalidades)
  - [Notebooks de Consultoria Analítica](#notebooks-de-consultoria-analítica)
  - [Notebooks de Simulação Probabilística](#notebooks-de-simulação-probabilística)
  - [Artefatos Complementares e Bases Não Vinculadas](#artefatos-complementares-e-bases-não-vinculadas)
- [Decisões Arquiteturais e Regras de Validação](#decisões-arquiteturais-e-regras-de-validação)
- [Dicionário de Dados](#dicionário-de-dados)
  - [Base monitoramento_maquinas.csv](#base-monitoramento_maquinascsv)
  - [Base vendas_eletronicos.csv](#base-vendas_eletronicoscsv)
  - [Base student_habits_performance.csv](#base-student_habits_performancecsv)
  - [Base vendas_hamburgueria.csv](#base-vendas_hamburgueriacsv)
- [Fórmulas Exatas e Valores de Referência para Auditoria](#fórmulas-exatas-e-valores-de-referência-para-auditoria)
  - [Fórmulas Implementadas e Equações de Referência](#fórmulas-implementadas-e-equações-de-referência)
  - [Valores de Auditoria por Conjunto de Dados](#valores-de-auditoria-por-conjunto-de-dados)
- [Deploy e Publicação](#deploy-e-publicação)
  - [Estado Atual de Implantação](#estado-atual-de-implantação)
  - [Guia para Publicação Futura](#guia-para-publicação-futura)

---

## Estrutura de Pastas e Arquivos

O repositório organiza os artefatos por responsabilidade entre bases tabulares (`data/`), cadernos de análise e simulação (`notebooks/`) e recursos visuais de referência (`assets/`):

```text
consultorio/
├── .gitignore                                    # Regras de exclusão de ambientes virtuais, cache e checkpoints
├── README.md                                     # Documentação técnica oficial do projeto
├── requirements.txt                              # Manifesto de dependências externas com versões fixadas
├── assets/
│   └── termometro_temperatura_corrente.png       # Gráfico de calibração linear temperatura versus corrente (4-20 mA)
├── data/
│   ├── monitoramento_maquinas.csv                # Base operacional de telemetria e produção industrial (250 linhas)
│   ├── student_habits_performance.csv            # Base de hábitos diários e desempenho acadêmico (1000 linhas)
│   ├── vendas_eletronicos.csv                    # Base transacional de comércio de eletrônicos (300 linhas)
│   └── vendas_hamburgueria.csv                   # Base transacional de pedidos de hamburgueria (1367 linhas)
└── notebooks/
    ├── consultorias/
    │   ├── primeira-consultoria.ipynb            # EDA e distribuição térmica de máquinas industriais
    │   ├── segunda-consultoria.ipynb             # EDA, contagem e dispersão de preços em vendas de eletrônicos
    │   └── terceira-consultoria.ipynb            # Matriz de correlação linear entre hábitos estudantis e notas
    └── simulacoes/
        ├── probabilidade.ipynb                   # Simulação estocástica de 100 lançamentos de moeda honesta
        └── roleta.ipynb                          # Simulação estocástica de 6 giros em roleta de 33 casas
```

---

## Tecnologias, Bibliotecas e Pré-requisitos

As dependências do projeto estão declaradas com versões fixadas no arquivo `requirements.txt`, correspondendo ao ambiente de execução validado e aos metadados internos dos arquivos `.ipynb`:

| Componente / Pacote | Versão Fixada | Escopo de Utilização |
| :--- | :--- | :--- |
| `Python` | `3.13.15` | Interpretador base registrado nos metadados `language_info` dos notebooks |
| `pandas` | `3.1.1` | Leitura de arquivos CSV (`read_csv`), inspeção estrutural (`info`, `tail`), estatística descritiva (`describe`) e correlação (`corr`) |
| `seaborn` | `0.13.2` | Geração de gráficos estatísticos (`histplot`, `boxplot`, `heatmap` e `barplot`) |
| `matplotlib` | `3.11.2` | Motor gráfico subjacente ao `seaborn` para renderização de figuras `640x480` em PNG |
| `numpy` | `2.5.5` | Operações vetoriais e numéricas utilizadas internamente por `pandas` e `seaborn` |
| `ipykernel` | `7.4.0` | Kernel de execução Python 3 para células Jupyter |
| `ipython` | `9.19.1` | Shell interativo utilizado pelo kernel dos notebooks |
| `jupyter_core` | `5.9.1` | Infraestrutura base para leitura do formato `nbformat 4.5` |
| `random` | Biblioteca padrão | Geração pseudoaleatória com reposição (`random.choices`) nos experimentos de probabilidade |

### Pré-requisitos de Execução

1. Sistema operacional Windows, Linux ou macOS com `Python 3.13.x` instalado e acessível via terminal.
2. Gerenciador de pacotes `pip` atualizado.
3. Ambiente cliente capaz de abrir e executar arquivos `.ipynb` (`nbformat 4.5`), como Visual Studio Code com a extensão Jupyter instalada, JupyterLab ou Jupyter Notebook clássico.
4. Manutenção da hierarquia relativa entre `notebooks/consultorias/` e `data/`, pois as leituras utilizam o caminho relativo `../../data/<arquivo>.csv`.

---

## Execução Local e Configuração

Siga as instruções numeradas abaixo para configurar o ambiente isolado e reproduzir as análises localmente:

1. Abra um terminal e acesse o diretório raiz do projeto:

   ```powershell
   cd c:\Users\I1D35\Documents\Atividades\BCD\consultorio
   ```

2. Crie um ambiente virtual Python isolado no diretório local `.venv`:

   ```powershell
   python -m venv .venv
   ```

3. Ative o ambiente virtual:

   - No Windows (PowerShell):

     ```powershell
     .\.venv\Scripts\Activate.ps1
     ```

   - No Linux ou macOS (Bash/Zsh):

     ```bash
     source .venv/bin/activate
     ```

4. Instale as dependências fixadas a partir do arquivo `requirements.txt` (e opcionalmente o `jupyterlab` caso não utilize um editor com suporte nativo a notebooks):

   ```powershell
   pip install -r requirements.txt
   pip install jupyterlab
   ```

5. Registre o ambiente virtual como kernel disponível para os notebooks (opcional caso utilize seleção direta de interpretador no editor):

   ```powershell
   python -m ipykernel install --user --name consultorio-bcd --display-name "Python 3.13 (consultorio)"
   ```

6. Inicie a interface do JupyterLab a partir da raiz do projeto (ou abra a pasta diretamente no editor compatível com `.ipynb`):

   ```powershell
   jupyter lab
   ```

7. Navegue até `notebooks/consultorias/` ou `notebooks/simulacoes/`, selecione o kernel correspondente ao ambiente `.venv` e execute as células sequencialmente de cima para baixo (`Run All`). Por padrão no JupyterLab e no Visual Studio Code, o diretório de trabalho de cada notebook é a própria pasta onde o arquivo `.ipynb` reside, resolvendo automaticamente as referências `../../data/`.

---

## Detalhamento Técnico das Funcionalidades

### Notebooks de Consultoria Analítica

| Arquivo | Base de Entrada | Operações Executadas no Código | Saídas Geradas |
| :--- | :--- | :--- | :--- |
| `notebooks/consultorias/primeira-consultoria.ipynb` | `../../data/monitoramento_maquinas.csv` | Carrega o dataset em `df`, inspeciona os 5 últimos registros (`df.tail()`), calcula estatísticas descritivas (`df.describe()`), verifica esquema e uso de memória (`df.info()`) e plota histograma em `grafico`. | Tabelas de resumo e histograma `sns.histplot(data=df, x="temperatura_c", bins=10)` com título `"Grafico de temperatura"` e eixo X `"Temperatura em ºC"`. |
| `notebooks/consultorias/segunda-consultoria.ipynb` | `../../data/vendas_eletronicos.csv` | Carrega o dataset em `df`, extrai estatísticas das variáveis numéricas (`df.describe()`), gera distribuição de frequência por categoria e avalia dispersão de preços unitários. | Histograma categórico `sns.histplot(data=df, x="categoria")` e diagrama de caixa `sns.boxplot(data=df, x="categoria", y="preco_unitario")`. |
| `notebooks/consultorias/terceira-consultoria.ipynb` | `../../data/student_habits_performance.csv` | Carrega o dataset em `df`, audita contagem de não nulos (`df.info()`), filtra 9 atributos quantitativos na lista `colunas` e calcula matriz de correlação `df[colunas].corr()`. | Mapa de calor `sns.heatmap(..., annot=True, cmap="coolwarm", fmt=".2f")` exibindo os coeficientes de correlação entre todas as 9 variáveis selecionadas. |

### Notebooks de Simulação Probabilística

| Arquivo | Espaço Amostral Definido | Parâmetros de Simulação | Saídas Geradas |
| :--- | :--- | :--- | :--- |
| `notebooks/simulacoes/probabilidade.ipynb` | `moeda = ["cara", "coroa"]` (2 eventos equiprováveis) | Sorteia `k=100` observações independentes via `random.choices(moeda, k=100)` na lista `jogadas`, contabiliza ocorrências de `"cara"` e deriva `porcentagem_caras` e `porcentagem_coroas`. | Impressão formatada no console com duas casas decimais (`{:.2f}`) e gráfico de barras `sn.barplot(x=moeda, y=[porcentagem_caras, porcentagem_coroas])`. |
| `notebooks/simulacoes/roleta.ipynb` | `roleta = ["verde"] + ["preto"] * 16 + ["vermelho"] * 16` (33 posições no total) | Sorteia `k=6` observações independentes via `random.choices(roleta, k=6)` na lista `jogadas` e calcula `porcentagemVerde`, `porcentagemVermelho` e `porcentagemPreto`. | Impressão textual das três proporções percentuais (`{:.2f}`) e gráfico de barras `sn.barplot(x=["verde", "vermelho", "preto"], y=[...])`. |

### Artefatos Complementares e Bases Não Vinculadas

- `assets/termometro_temperatura_corrente.png`: diagrama técnico estático que documenta a curva de transferência linear de um sensor industrial de temperatura com saída em laço de corrente padrão `4–20 mA` no intervalo de `0 °C` a `100 °C`, segmentado em três faixas operacionais: `Frio (0–30 °C)`, `Médio (40–60 °C)` e `Quente (70–100 °C)`, com pontos medidos em intervalos discretos de `10 °C`.
- `data/vendas_hamburgueria.csv`: conjunto de dados transacionais armazenado em `data/` com `1367` registros de vendas de uma hamburgueria entre `2026-07-01` e `2026-09-30`. No estado atual do código-fonte, nenhum arquivo `.ipynb` realiza a leitura desta base, encontrando-se disponível para um quarto estudo de consultoria.

---

## Decisões Arquiteturais e Regras de Validação

A implementação atual adota uma arquitetura modular de diretórios com scripts interativos independentes orientados à exploração direta de dados em memória, observando as seguintes características e restrições técnicas:

1. **Separação física por domínio e função:** Os dados brutos permanecem isolados em `data/`, os recursos estáticos em `assets/` e os cadernos executáveis divididos em `notebooks/consultorias/` (análise sobre dados empíricos/tabulares) e `notebooks/simulacoes/` (experimentos gerados algoritmicamente), sem acoplamento por módulos `.py` externos ou banco de dados relacional.
2. **Resolução de caminhos relativos:** As chamadas `pd.read_csv(...)` nos notebooks de consultoria utilizam o caminho relativo `../../data/<arquivo>.csv`, pressupondo que o diretório corrente do kernel corresponda ao diretório do próprio notebook (`notebooks/consultorias/`).
3. **Inferência automática de tipos (`pandas 3.x`):** Nenhum esquema explícito (`dtype` ou `parse_dates`) é passado na leitura dos CSVs. Como consequência, colunas temporais como `data` são carregadas como tipo textual `str` (padrão `StringDtype` do `pandas 3.1.1`), e colunas numéricas são tipadas automaticamente como `int64` ou `float64`.
4. **Comportamento frente a dados ausentes (`NaN`):** Não há etapas explícitas de remoção (`dropna`) ou imputação (`fillna`) nos notebooks:
   - Em `data/monitoramento_maquinas.csv` e `data/vendas_eletronicos.csv`, há completude integral (`0` valores nulos em todas as colunas).
   - Em `data/student_habits_performance.csv`, existem `91` valores ausentes restritos à coluna categórica `parental_education_level` (`909 non-null` de `1000` linhas, referentes aos registros preenchidos literalmente com `"None"` convertidos como `NaN` pelo parser padrão do `pandas`). Como `terceira-consultoria.ipynb` seleciona apenas variáveis numéricas na lista `colunas`, o cálculo de `df[colunas].corr()` opera sobre `1000` pares completos sem perda amostral.
   - Em `data/vendas_hamburgueria.csv`, existem `136` valores ausentes na coluna `avaliacao` (`1231` registros preenchidos de `1367`).
5. **Não determinismo nas simulações estocásticas:** Os notebooks `probabilidade.ipynb` e `roleta.ipynb` não invocam `random.seed(...)`. Assim, cada reexecução das células gera novas realizações pseudoaleatórias em `jogadas`, alterando os percentuais impressos e as alturas das barras nos gráficos. Além disso, em `roleta.ipynb`, o modelo discreto implementado contém `33` casas (`1` verde, `16` pretas, `16` vermelhas), diferindo da roleta europeia convencional de `37` casas (`1` verde, `18` pretas, `18` vermelhas).
6. **Convenção de alias de importação:** Nos notebooks em `notebooks/consultorias/`, o `seaborn` é importado sob o alias `sns`, enquanto nos notebooks em `notebooks/simulacoes/` é utilizado o alias `sn`.

---

## Dicionário de Dados

### Base `monitoramento_maquinas.csv`

Localização: `data/monitoramento_maquinas.csv`. Total de registros: `250` linhas e `9` colunas (período de `2024-03-01` a `2024-04-29`).

| Coluna | Tipo (`pandas`) | Nulos | Domínio / Valores Observados | Descrição Técnica |
| :--- | :--- | :--- | :--- | :--- |
| `id_registro` | `int64` | `0` | `1` a `250` (sequencial único) | Identificador primário do registro de monitoramento |
| `data` | `str` | `0` | `2024-03-01` a `2024-04-29` (`60` datas distintas) | Data da coleta em formato ISO `YYYY-MM-DD` |
| `maquina` | `str` | `0` | `Pintura`, `Prensa`, `Injetora`, `Solda Robotizada`, `Torno CNC` | Equipamento industrial monitorado |
| `turno` | `str` | `0` | `Manhã`, `Tarde`, `Noite` | Turno operacional do registro |
| `temperatura_c` | `float64` | `0` | `25.1` a `94.9` | Temperatura média de operação em graus Celsius (°C) |
| `consumo_kwh` | `float64` | `0` | `40.8` a `259.0` | Consumo energético registrado no turno em quilowatt-hora (kWh) |
| `pecas_produzidas` | `int64` | `0` | `304` a `1194` | Volume total bruto de peças produzidas no turno |
| `pecas_defeituosas` | `int64` | `0` | `2` a `44` | Quantidade de peças reprovadas por defeito |
| `tempo_parada_min` | `int64` | `0` | `0` a `91` | Tempo total de inatividade da máquina em minutos |

### Base `vendas_eletronicos.csv`

Localização: `data/vendas_eletronicos.csv`. Total de registros: `300` linhas e `9` colunas (período de `2024-01-01` a `2024-03-30`).

| Coluna | Tipo (`pandas`) | Nulos | Domínio / Valores Observados | Descrição Técnica |
| :--- | :--- | :--- | :--- | :--- |
| `id_venda` | `int64` | `0` | `1` a `300` (sequencial único) | Identificador único da transação de venda |
| `data` | `str` | `0` | `2024-01-01` a `2024-03-30` (`90` datas distintas) | Data de realização da venda em formato `YYYY-MM-DD` |
| `categoria` | `str` | `0` | `Acessórios`, `Áudio`, `Smartphones`, `Notebooks`, `TVs` | Linha de produto comercializada |
| `preco_unitario` | `float64` | `0` | `27.80` a `7983.69` | Valor unitário de venda do item em moeda corrente (BRL) |
| `quantidade` | `int64` | `0` | `1` a `5` | Quantidade de unidades adquiridas no pedido |
| `regiao` | `str` | `0` | `Norte`, `Nordeste`, `Centro-Oeste`, `Sudeste`, `Sul` | Macrorregião geográfica brasileira de destino |
| `canal_venda` | `str` | `0` | `Marketplace`, `Site`, `Loja Física`, `Instagram` | Canal comercial de origem do pedido |
| `avaliacao` | `float64` | `0` | `2.9` a `5.0` | Nota de avaliação atribuída pelo cliente |
| `valor_total` | `float64` | `0` | `52.64` a `15346.54` | Valor total da transação (`preco_unitario * quantidade`) em BRL |

### Base `student_habits_performance.csv`

Localização: `data/student_habits_performance.csv`. Total de registros: `1000` linhas e `16` colunas. As colunas marcadas com `(corr)` integram o vetor `colunas` utilizado na matriz de correlação de `terceira-consultoria.ipynb`.

| Coluna | Tipo (`pandas`) | Nulos | Domínio / Valores Observados | Descrição Técnica |
| :--- | :--- | :--- | :--- | :--- |
| `student_id` | `str` | `0` | `S1000` a `S1999` (`1000` IDs únicos) | Código identificador único do estudante |
| `age` `(corr)` | `int64` | `0` | `17` a `24` | Idade do estudante em anos completos |
| `gender` | `str` | `0` | `Female`, `Male`, `Other` | Identificação de gênero |
| `study_hours_per_day` `(corr)` | `float64` | `0` | `0.0` a `8.3` | Média diária de horas dedicadas ao estudo |
| `social_media_hours` `(corr)` | `float64` | `0` | `0.0` a `7.2` | Média diária de horas gastas em redes sociais |
| `netflix_hours` `(corr)` | `float64` | `0` | `0.0` a `5.4` | Média diária de horas em plataformas de streaming |
| `part_time_job` | `str` | `0` | `No`, `Yes` | Indicador de vínculo em trabalho de meio período |
| `attendance_percentage` `(corr)` | `float64` | `0` | `56.0` a `100.0` | Percentual de frequência escolar nas aulas |
| `sleep_hours` `(corr)` | `float64` | `0` | `3.2` a `10.0` | Média diária de horas de sono |
| `diet_quality` | `str` | `0` | `Poor`, `Fair`, `Good` | Classificação qualitativa da alimentação |
| `exercise_frequency` `(corr)` | `int64` | `0` | `0` a `6` | Frequência semanal de prática de exercícios físicos |
| `parental_education_level` | `str` | `91` | `High School`, `Bachelor`, `Master` (e `NaN` quando `"None"` no CSV) | Grau de escolaridade parental |
| `internet_quality` | `str` | `0` | `Poor`, `Average`, `Good` | Qualidade reportada de conexão à internet |
| `mental_health_rating` `(corr)` | `int64` | `0` | `1` a `10` | Índice autoavaliado de saúde mental (escala inteira de 1 a 10) |
| `extracurricular_participation` | `str` | `0` | `No`, `Yes` | Participação em atividades extracurriculares |
| `exam_score` `(corr)` | `float64` | `0` | `18.4` a `100.0` | Nota final obtida no exame avaliativo (escala de 0 a 100) |

### Base `vendas_hamburgueria.csv`

Localização: `data/vendas_hamburgueria.csv`. Total de registros: `1367` linhas e `12` colunas (período de `2026-07-01` a `2026-09-30`).

| Coluna | Tipo (`pandas`) | Nulos | Domínio / Valores Observados | Descrição Técnica |
| :--- | :--- | :--- | :--- | :--- |
| `id_venda` | `int64` | `0` | `1` a `1367` (sequencial único) | Identificador único do item/pedido registrado |
| `data` | `str` | `0` | `2026-07-01` a `2026-09-30` (`92` datas distintas) | Data da venda em formato `YYYY-MM-DD` |
| `dia_semana` | `str` | `0` | `Segunda`, `Terça`, `Quarta`, `Quinta`, `Sexta`, `Sábado`, `Domingo` | Dia da semana correspondente à data da venda |
| `periodo` | `str` | `0` | `Almoço`, `Tarde`, `Noite` | Faixa horária operacional do atendimento |
| `produto` | `str` | `0` | `X-Bacon`, `X-Tudo`, `X-Salada`, `X-Burger`, `Batata Frita`, `Milkshake`, `Suco`, `Refrigerante` | Nome comercial do produto vendido |
| `categoria` | `str` | `0` | `Lanche`, `Acompanhamento`, `Sobremesa`, `Bebida` | Categoria gastronômica do produto |
| `quantidade` | `int64` | `0` | `1` a `4` | Quantidade de unidades vendidas do produto |
| `preco_unitario` | `float64` | `0` | `6.9`, `8.9`, `14.9`, `16.9`, `22.9`, `24.9`, `29.9`, `34.9` | Preço tabelado fixo por produto em BRL |
| `forma_pagamento` | `str` | `0` | `Cartão`, `Pix`, `Dinheiro` | Meio de pagamento utilizado na transação |
| `canal` | `str` | `0` | `Delivery`, `Balcão` | Modalidade de atendimento do pedido |
| `tempo_espera_min` | `int64` | `0` | `5` a `67` | Tempo decorrido até a entrega do pedido em minutos |
| `avaliacao` | `float64` | `136` | `2.0` a `5.0` (valores inteiros representados como `float64` devido aos `NaN`) | Nota de satisfação do cliente quando informada |

---

## Fórmulas Exatas e Valores de Referência para Auditoria

### Fórmulas Implementadas e Equações de Referência

1. **Faturamento por transação (`data/vendas_eletronicos.csv`):**
   Cada linha $i$ obedece exatamente à identidade determinística (erro numérico máximo de ponto flutuante verificado igual a $9{,}09 \times 10^{-13}$):

   $$\text{valor\_total}_i = \text{preco\_unitario}_i \times \text{quantidade}_i$$

2. **Coeficiente de correlação linear de Pearson (`notebooks/consultorias/terceira-consultoria.ipynb`):**
   Aplicado por `df[colunas].corr()` entre cada par de variáveis $(X, Y)$ das `9` colunas numéricas ($n = 1000$):

   $$r_{XY} = \frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^{n} (x_i - \bar{x})^2} \cdot \sqrt{\sum_{i=1}^{n} (y_i - \bar{y})^2}}$$

3. **Frequência relativa percentual de lançamento de moeda (`notebooks/simulacoes/probabilidade.ipynb`):**
   Para $k = 100$ extrações independentes em `jogadas`:

   $$\text{porcentagem\_caras} = \frac{\text{count}(\text{"cara"})}{\text{total\_jogadas}} \times 100, \qquad \text{porcentagem\_coroas} = 100 - \text{porcentagem\_caras}$$

4. **Frequência relativa percentual na roleta de 33 casas (`notebooks/simulacoes/roleta.ipynb`):**
   Com probabilidades teóricas a priori $P(\text{"verde"}) = \frac{1}{33} \approx 3{,}0303\%$, $P(\text{"preto"}) = \frac{16}{33} \approx 48{,}4848\%$ e $P(\text{"vermelho"}) = \frac{16}{33} \approx 48{,}4848\%$, para `total = len(jogadas)` ($k = 6$):

   $$\text{porcentagem}_{c} = \frac{\text{jogadas.count}(c)}{\text{total}} \times 100, \qquad c \in \{\text{"verde"}, \text{"vermelho"}, \text{"preto"}\}$$

5. **Equação de calibração do transdutor de temperatura (`assets/termometro_temperatura_corrente.png`):**
   Relação afim entre a temperatura medida $T$ (em °C, com $0 \le T \le 100$) e a corrente elétrica de saída $I$ (em mA):

   $$I(T) = 4 + 0{,}16 \times T$$

### Valores de Auditoria por Conjunto de Dados

#### 1. Estatísticas Descritivas — `data/monitoramento_maquinas.csv` (`n = 250`)

| Variável | Média (`mean`) | Desvio-Padrão (`std`) | Mínimo (`min`) | Q1 (`25%`) | Mediana (`50%`) | Q3 (`75%`) | Máximo (`max`) | Soma Total |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `temperatura_c` | `62.456000` | `17.333932` | `25.10` | `51.425` | `60.05` | `76.475` | `94.90` | `15614.0` |
| `consumo_kwh` | `139.811600` | `68.641616` | `40.80` | `74.975` | `128.55` | `202.875` | `259.00` | `34952.9` |
| `pecas_produzidas` | `738.048000` | `253.796866` | `304.00` | `517.750` | `733.00` | `957.000` | `1194.00` | `184512` |
| `pecas_defeituosas` | `17.312000` | `9.968961` | `2.00` | `10.000` | `16.00` | `24.000` | `44.00` | `4328` |
| `tempo_parada_min` | `17.452000` | `17.882697` | `0.00` | `4.250` | `12.00` | `24.750` | `91.00` | `4363` |

Contagens exatas dos `10` intervalos (`bins=10`) do histograma de `temperatura_c` em `primeira-consultoria.ipynb`:
- Limites das classes (°C): `[25.10, 32.08, 39.06, 46.04, 53.02, 60.00, 66.98, 73.96, 80.94, 87.92, 94.90]`
- Frequências absolutas por classe: `[11, 13, 15, 41, 45, 28, 23, 28, 25, 21]` (soma = `250`).

#### 2. Estatísticas Descritivas e Quartis por Categoria — `data/vendas_eletronicos.csv` (`n = 300`)

Resumo global das variáveis numéricas (`df.describe()`):

| Variável | Média (`mean`) | Desvio-Padrão (`std`) | Mínimo (`min`) | Q1 (`25%`) | Mediana (`50%`) | Q3 (`75%`) | Máximo (`max`) | Soma Total |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `preco_unitario` | `2138.173300` | `2170.064349` | `27.80` | `155.0100` | `1302.685` | `3791.6550` | `7983.69` | `641451.99` |
| `quantidade` | `2.256667` | `1.310157` | `1.00` | `1.0000` | `2.000` | `3.0000` | `5.00` | `677` |
| `avaliacao` | `4.033333` | `0.481242` | `2.90` | `3.7000` | `4.100` | `4.4000` | `5.00` | `1210.00` |
| `valor_total` | `3507.683767` | `3510.651359` | `52.64` | `460.4575` | `2567.090` | `5899.5625` | `15346.54` | `1052305.13` |

Valores de referência das distribuições renderizadas no `histplot` e no `boxplot` de `segunda-consultoria.ipynb`:

| Categoria | Contagem (`count`) | Mínimo (`min`) | Q1 (`25%`) | Mediana (`50%`) | Q3 (`75%`) | Máximo (`max`) | Média de `preco_unitario` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `Acessórios` | `97` | `27.80` | `76.0100` | `115.630` | `147.2100` | `270.03` | `119.526082` |
| `Áudio` | `62` | `166.61` | `482.8425` | `850.535` | `1234.9475` | `1473.28` | `851.577419` |
| `Smartphones` | `61` | `1337.42` | `2656.6200` | `3396.470` | `4237.1300` | `4982.76` | `3323.502951` |
| `Notebooks` | `49` | `2540.23` | `4043.3600` | `5557.830` | `6784.4800` | `7983.69` | `5380.668980` |
| `TVs` | `31` | `1647.20` | `2690.4350` | `3434.310` | `4424.3150` | `5996.06` | `3570.119355` |

#### 3. Correlações com `exam_score` — `data/student_habits_performance.csv` (`n = 1000`)

Valores exatos e valores arredondados em duas casas decimais (`fmt=".2f"` no `sns.heatmap` de `terceira-consultoria.ipynb`):

| Variável Explicativa | Média (`mean`) | Desvio-Padrão (`std`) | Correlação Exata com `exam_score` | Valor Exibido no `heatmap` (`fmt=".2f"`) |
| :--- | ---: | ---: | ---: | ---: |
| `study_hours_per_day` | `3.5501` | `1.468890` | `0.8254` | `0.83` |
| `mental_health_rating` | `5.4380` | `2.847501` | `0.3215` | `0.32` |
| `exercise_frequency` | `3.0420` | `2.025423` | `0.1601` | `0.16` |
| `sleep_hours` | `6.4701` | `1.226377` | `0.1217` | `0.12` |
| `attendance_percentage` | `84.1317` | `9.399246` | `0.0898` | `0.09` |
| `age` | `20.4980` | `2.308100` | `-0.0089` | `-0.01` |
| `social_media_hours` | `2.5055` | `1.172422` | `-0.1667` | `-0.17` |
| `netflix_hours` | `1.8197` | `1.075118` | `-0.1718` | `-0.17` |
| `exam_score` (variável-alvo) | `69.6015` | `16.888564` | `1.0000` | `1.00` |

#### 4. Métricas de Referência — `data/vendas_hamburgueria.csv` (`n = 1367`)

| Variável | Contagem Não Nula | Média (`mean`) | Desvio-Padrão (`std`) | Mínimo (`min`) | Mediana (`50%`) | Máximo (`max`) | Soma Total |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `quantidade` | `1367` | `1.506950` | `0.737851` | `1` | `1.0` | `4` | `2060` |
| `preco_unitario` | `1367` | `18.606657` | `9.219202` | `6.9` | `16.9` | `34.9` | `25435.3` |
| `tempo_espera_min` | `1367` | `29.501829` | `14.413313` | `5` | `28.0` | `67` | `40329` |
| `avaliacao` | `1231` | `3.928513` | `0.846662` | `2.0` | `4.0` | `5.0` | `4836.0` |

Tabela de preços unitários fixos por produto verificada na base: `Refrigerante` (`6.9`), `Suco` (`8.9`), `Batata Frita` (`14.9`), `Milkshake` (`16.9`), `X-Burger` (`22.9`), `X-Salada` (`24.9`), `X-Bacon` (`29.9`) e `X-Tudo` (`34.9`).

#### 5. Valores de Auditoria das Simulações e Curva do Termômetro

Saídas persistidas na última execução gravada nos notebooks estocásticos versus esperança matemática teórica:

| Notebook | Evento | Probabilidade Teórica (%) | Resultado Persistido no Output do Notebook (%) | Amostra (`k`) |
| :--- | :--- | ---: | ---: | ---: |
| `notebooks/simulacoes/probabilidade.ipynb` | `"cara"` | `50.00` | `55.00` (execução #549) | `100` |
| `notebooks/simulacoes/probabilidade.ipynb` | `"coroa"` | `50.00` | `45.00` (execução #549) | `100` |
| `notebooks/simulacoes/roleta.ipynb` | `"verde"` | `3.03` (`1/33`) | `16.67` (execução #38) | `6` |
| `notebooks/simulacoes/roleta.ipynb` | `"vermelho"` | `48.48` (`16/33`) | `50.00` (execução #38) | `6` |
| `notebooks/simulacoes/roleta.ipynb` | `"preto"` | `48.48` (`16/33`) | `33.33` (execução #38) | `6` |

Pontos de auditoria da curva `I = 4 + 0,16 * T` em `assets/termometro_temperatura_corrente.png`:

| Temperatura `T` (°C) | `0` | `10` | `20` | `30` | `40` | `50` | `60` | `70` | `80` | `90` | `100` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Corrente `I` (mA) | `4.0` | `5.6` | `7.2` | `8.8` | `10.4` | `12.0` | `13.6` | `15.2` | `16.8` | `18.4` | `20.0` |
| Faixa Operacional | Frio | Frio | Frio | Frio | Médio | Médio | Médio | Quente | Quente | Quente | Quente |

---

## Deploy e Publicação

### Estado Atual de Implantação

- **Implantado atualmente:** Nenhum serviço, API, pipeline ou relatório web está publicado em servidor externo. O projeto encontra-se estruturado localmente com manifesto `requirements.txt`, regras de exclusão `.gitignore` e separação modular em `data/`, `notebooks/` e `assets/`, pronto para inicialização de repositório Git e envio remoto.

### Guia para Publicação Futura

Para publicar o repositório em servidor Git remoto e, opcionalmente, disponibilizar relatórios estáticos navegáveis:

1. **Inicialização do repositório Git e envio ao GitHub / GitLab:**

   ```powershell
   git init
   git add .
   git commit -m "chore: estrutura inicial do projeto e documentacao tecnica"
   git branch -M main
   git remote add origin <URL_DO_REPOSITORIO_REMOTO>
   git push -u origin main
   ```

2. **Reprodutibilidade determinística opcional para auditoria:**
   - Definir semente pseudoaleatória explícita (por exemplo, `random.seed(42)`) na célula inicial de `notebooks/simulacoes/probabilidade.ipynb` e `notebooks/simulacoes/roleta.ipynb` caso seja exigida reprodução idêntica dos resultados em pipelines automatizados.

3. **Exportação como relatórios estáticos HTML (GitHub Pages):**
   - Utilizar `jupyter nbconvert` para compilar os notebooks em páginas HTML autocontidas sem exigir servidor Python ativo no destino:

     ```powershell
     pip install nbconvert
     jupyter nbconvert --to html --execute notebooks/consultorias/*.ipynb notebooks/simulacoes/*.ipynb --output-dir dist
     ```

   - Publicar o diretório `dist/` em serviço de hospedagem estática (como GitHub Pages, Cloudflare Pages ou servidor HTTP interno).
