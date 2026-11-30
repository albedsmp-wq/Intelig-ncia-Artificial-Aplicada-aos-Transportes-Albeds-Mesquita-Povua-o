# analise_dp

**Análise automatizada de ensaios de Deformação Permanente (DP) em materiais de pavimentação**, a partir dos arquivos Excel exportados pelo equipamento triaxial de cargas repetidas, com base no método **DNIT-IE 179/2018**.

O sistema lê os arquivos brutos do laboratório, identifica as variáveis, valida as séries, calcula indicadores, ajusta modelos de previsão, classifica cada corpo de prova e gera um relatório final em PDF e Excel. Tudo pode ser feito pela linha de comando ou por uma interface web (Streamlit).

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Testes](https://img.shields.io/badge/testes-pytest-green)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-orange)

---

## Sumário

- [O que o sistema faz](#o-que-o-sistema-faz)
- [Fluxo de análise](#fluxo-de-análise)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Instalação](#instalação)
- [Uso rápido](#uso-rápido)
- [Configuração do laboratório](#configuração-do-laboratório)
- [Fundamentação técnica](#fundamentação-técnica)
- [Testes](#testes)
- [Princípios de projeto](#princípios-de-projeto)
- [Situação atual e limitações](#situação-atual-e-limitações)
- [Como contribuir](#como-contribuir)

---

## O que o sistema faz

| Entrada | Processamento | Saída |
|---|---|---|
| Planilhas `.xlsx` do equipamento triaxial (17 colunas) | Leitura, validação, cálculo de indicadores, ajuste de modelos, estatística e classificação | Relatório PDF, planilha Excel consolidada e gráficos |

Principais recursos:

- Leitura em lote de arquivos Excel do ensaio triaxial de cargas repetidas.
- Identificação automática do corpo de prova a partir do nome do arquivo (regras de nomenclatura do laboratório).
- Validação das séries de dados (valores ausentes, saltos, inconsistências de ciclos).
- Cálculo da deformação permanente acumulada (εp) por estágio de tensão (σ3, σd).
- Ajuste do modelo de previsão de Guimarães (2009) e de outros modelos configuráveis.
- Análise estatística dos ajustes (R², resíduos, comparação entre corpos de prova).
- Classificação por critérios (comportamento de *shakedown* e deformação excessiva).
- Interface Streamlit para quem não usa linha de comando.
- Relatório final em PDF + Excel.

---

## Fluxo de análise

O processamento é dividido em 9 etapas independentes, orquestradas por `pipeline.py`:

```
 Arquivos Excel
      │
      ▼
 [1] Importação ──► [2] Variáveis ──► [3] Validação ──► [4] Indicadores e modelos
                                                               │
      ┌────────────────────────────────────────────────────────┘
      ▼
 [5] Estatística ──► [6] Classificação ──► [7] Aprendizado de máquina (planejada)
                                                │
                                                ▼
                         [8] Interface Streamlit   [9] Relatório PDF + Excel
```

| Etapa | Módulo | Responsabilidade |
|---|---|---|
| 1 | `importacao/` | Ler os arquivos Excel e convertê-los em tabelas padronizadas |
| 2 | `variaveis/` | Mapear as 17 colunas do equipamento para variáveis com nome e unidade |
| 3 | `validacao/` | Verificar integridade e consistência das séries |
| 4 | `indicadores/` | Calcular εp, taxas de deformação e ajustar modelos |
| 5 | `estatistica/` | Métricas de ajuste, estatísticas descritivas e comparações |
| 6 | `classificacao/` | Aplicar critérios de classificação configuráveis |
| 7 | `aprendizado/` | Modelos de aprendizado de máquina (**planejada**) |
| 8 | `interface/` | Aplicação Streamlit |
| 9 | `relatorio/` | Geração do relatório PDF e da planilha Excel |

Detalhes de arquitetura, lógica e fórmulas: [`docs/ARQUITETURA.md`](docs/ARQUITETURA.md).

---

## Estrutura do repositório

```
analise_dp/
├── README.md                 instruções gerais
├── pyproject.toml            pacote e dependências
├── requirements.txt          dependências (pip)
├── .gitignore
├── config/                   configurações do laboratório (JSON)
│   ├── layout_triaxial_dp.json        significado das 17 colunas do equipamento
│   ├── nomenclatura_laboratorio.json  leitura dos nomes dos corpos de prova
│   ├── criterios_classificacao.json   critério de deformação excessiva
│   └── protocolo_dnit_179_2018.json   parâmetros do método (não confirmados)
├── docs/
│   └── ARQUITETURA.md        arquitetura, lógica e fórmulas
├── exemplos/                 planilhas sintéticas (geradas, não versionadas)
├── src/analise_dp/
│   ├── pipeline.py           fluxo completo para um lote de arquivos
│   ├── nucleo/               modelos de dados compartilhados
│   ├── importacao/           Etapa 1 – leitura dos arquivos Excel
│   ├── variaveis/            Etapa 2 – identificação das variáveis
│   ├── validacao/            Etapa 3 – validação das séries
│   ├── indicadores/          Etapa 4 – indicadores e modelos
│   ├── estatistica/          Etapa 5 – análise estatística
│   ├── classificacao/        Etapa 6 – classificação por critérios
│   ├── aprendizado/          Etapa 7 – aprendizado de máquina (planejada)
│   ├── visualizacao/         gráficos
│   ├── interface/            Etapa 8 – interface Streamlit
│   └── relatorio/            Etapa 9 – relatório PDF + Excel
└── tests/                    testes automatizados (pytest)
    └── gerar_exemplos.py     gera as planilhas sintéticas de exemplo
```

---

## Instalação

Requisitos: **Python 3.10 ou superior** e `pip`.

```bash
# 1. Clonar o repositório
git clone https://github.com/<seu-usuario>/analise_dp.git
cd analise_dp

# 2. Criar e ativar um ambiente virtual
python -m venv .venv
source .venv/bin/activate        # Linux/macOS
.venv\Scripts\activate           # Windows

# 3. Instalar o pacote em modo de desenvolvimento
pip install -e .
# ou, apenas as dependências:
pip install -r requirements.txt
```

> **Codificação:** todos os arquivos usam **UTF-8** (o código contém acentos e símbolos como σ, ε e δ). Configure seu editor para UTF-8 e não altere a indentação do Python.

---

## Uso rápido

### 1. Gerar dados de exemplo

As planilhas da pasta `exemplos/` são sintéticas e não ficam no repositório. Para criá-las:

```bash
python tests/gerar_exemplos.py
```

### 2. Rodar o pipeline em um lote de arquivos

```python
from analise_dp.pipeline import executar_pipeline

resultado = executar_pipeline("exemplos/")
```

### 3. Abrir a interface web

```bash
streamlit run src/analise_dp/interface/app.py
```

Na interface: envie os arquivos Excel, confira a validação, veja gráficos e indicadores e baixe o relatório.

### 4. Resultado

Ao final, o sistema produz:

- **Relatório PDF** com resumo, gráficos εp × N, parâmetros dos modelos e classificação.
- **Planilha Excel** com os dados tratados, indicadores e resultados por corpo de prova.

---

## Configuração do laboratório

Nada específico do laboratório fica fixo no código: tudo está em `config/`, em JSON. Para adaptar o sistema a outro equipamento ou laboratório, edite apenas esses arquivos.

| Arquivo | Para que serve |
|---|---|
| `layout_triaxial_dp.json` | Significado, ordem e unidade das 17 colunas exportadas pelo equipamento |
| `nomenclatura_laboratorio.json` | Regras para extrair material, amostra e estágio do nome de cada corpo de prova |
| `criterios_classificacao.json` | Limites para considerar a deformação excessiva e classificar o comportamento |
| `protocolo_dnit_179_2018.json` | Estágios de tensão, número de ciclos e demais parâmetros do método |

> ⚠️ Os parâmetros de `protocolo_dnit_179_2018.json` **ainda não foram confirmados** com o texto oficial da norma. Revise-os antes de usar os resultados em projeto.

---

## Fundamentação técnica

### Ensaio

O ensaio triaxial de cargas repetidas aplica, a cada estágio, uma tensão confinante **σ3** e uma tensão desvio **σd**, registrando o deslocamento vertical permanente **δp** ao longo de **N** ciclos de carga. A deformação permanente é:

$$
\varepsilon_p = \frac{\delta_p}{H_0}
$$

onde $H_0$ é a altura de referência do corpo de prova.

### Modelo de previsão – Guimarães (2009)

$$
\varepsilon_p(\%) = \psi_1 \left(\frac{\sigma_3}{\rho_0}\right)^{\psi_2} \left(\frac{\sigma_d}{\rho_0}\right)^{\psi_3} N^{\psi_4}
$$

- $\psi_1, \psi_2, \psi_3, \psi_4$: parâmetros de regressão
- $\rho_0$: tensão de referência (pressão atmosférica, 0,1 MPa)
- $N$: número de ciclos de carga

### Classificação (*shakedown*)

O comportamento de cada estágio é classificado pela evolução da taxa de deformação permanente ao longo dos ciclos (Dawson e Wellner, adaptado por Guimarães):

| Nível | Comportamento |
|---|---|
| **A** | Acomodamento (*shakedown*): a deformação se estabiliza |
| **AB** | Transição entre acomodamento e escoamento plástico |
| **B** | Escoamento plástico: deformação cresce a taxa aproximadamente constante |
| **C** | Colapso incremental: deformação excessiva |

Os limites usados estão em `config/criterios_classificacao.json`.

---

## Testes

```bash
pytest                 # roda todos os testes
pytest -v              # modo detalhado
pytest --cov=analise_dp   # com cobertura (requer pytest-cov)
```

---

## Princípios de projeto

O código segue os princípios **SOLID**:

- **Responsabilidade única (S):** cada etapa fica em seu próprio módulo e faz uma coisa só (importar, validar, calcular, classificar…).
- **Aberto/fechado (O):** novos modelos de regressão, critérios de classificação ou formatos de relatório podem ser adicionados sem alterar o código existente.
- **Substituição de Liskov (L):** implementações de um mesmo tipo (por exemplo, diferentes modelos de εp) são intercambiáveis no pipeline.
- **Segregação de interfaces (I):** cada etapa depende apenas dos dados de que precisa, definidos em `nucleo/`.
- **Inversão de dependência (D):** o pipeline depende de abstrações e das configurações JSON, não de detalhes do equipamento.

---

## Situação atual e limitações

- [x] Etapas 1 a 6 – importação, variáveis, validação, indicadores, estatística, classificação
- [x] Etapa 8 – interface Streamlit
- [x] Etapa 9 – relatório PDF + Excel
- [ ] Etapa 7 – aprendizado de máquina (planejada)
- [ ] Confirmação dos parâmetros do protocolo DNIT-IE 179/2018

Os dados de exemplo são **sintéticos** e servem só para demonstração e testes.

---

## Como contribuir

1. Faça um *fork* do repositório.
2. Crie uma branch: `git checkout -b minha-melhoria`.
3. Rode os testes: `pytest`.
4. Abra um *pull request* descrevendo a mudança.

---

## Referências

- DNIT. **DNIT 179/2018 – IE**: Pavimentação – Solos – Determinação da deformação permanente – Instrução de ensaio.
- GUIMARÃES, A. C. R. **Um método mecanístico-empírico para a previsão da deformação permanente em solos tropicais constituintes de pavimentos**. Tese (Doutorado) – COPPE/UFRJ, 2009.
- WERKMEISTER, S.; DAWSON, A. R.; WELLNER, F. Permanent deformation behaviour of granular materials and the shakedown concept. **Transportation Research Record**, 2001.

---

## Licença

Defina a licença do projeto (por exemplo, MIT) e adicione o arquivo `LICENSE` na raiz.
