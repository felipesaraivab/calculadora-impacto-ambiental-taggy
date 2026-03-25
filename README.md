# 🌿 Calculadora de Impacto Ambiental — Taggy/Endered

> Projeto acadêmico desenvolvido em parceria com a empresa Taggy/Endered.
> Grupo 2 — Lean Inception — Ciência de Dados / I.A. — 2025

---

## 📋 Sobre o Projeto

Esta calculadora estima o **impacto ambiental positivo** (emissões evitadas) gerado pelo uso do Taggy em pedágios e estacionamentos, medido em **kg de CO₂ evitado** por mês.

O cálculo considera:
- **Pedágios:** CO₂ evitado por frenagens, congestionamento e manutenção reduzida
- **Estacionamentos:** CO₂ equivalente evitado pela eliminação do ticket de papel físico
- **Tipo de veículo:** Carro básico/popular, SUV/caminhonete ou elétrico
- **Tipo de combustível:** Gasolina comum, aditivada, etanol, diesel ou GNV

---

## 🗂️ Estrutura do Projeto

```
calculadora_projeto/
│
├── calculadora_taggy_v2.ipynb   # Notebook principal
├── .gitignore                    # Arquivos ignorados pelo Git
└── README.md                     # Este arquivo
```

### Arquivos gerados ao rodar o notebook (não versionados):
```
├── historico_taggy.json          # Histórico mensal salvo localmente
├── resultado_taggy.csv           # Export do resultado em CSV
├── impacto_ambiental.png         # Gráfico de detalhamento
└── dashboard_taggy.png           # Dashboard do histórico
```

---

## 🚀 Como Rodar

### Pré-requisitos
- Python 3.10+
- VSCode com extensão Jupyter (Pre-Release)

### Instalação das dependências

```bash
pip3 install matplotlib ipywidgets notebook ipykernel
```

### Executando

1. Abra o arquivo `calculadora_taggy_v2.ipynb` no VSCode
2. Selecione o kernel Python 3.13
3. Execute as células na ordem (Shift+Enter)

### Ordem de execução

| Célula | O que faz |
|--------|-----------|
| 1 | Carrega tabelas de fatores e premissas |
| 2 | Define as funções de cálculo |
| 3 | ⚠️ **Edite aqui** — insira os dados do mês |
| 4 | Exibe o resultado detalhado |
| 5 | Gera os gráficos |
| 6 | Interface interativa com sliders |
| 7 | Exporta resultado para CSV |
| 8 | Salva o mês no histórico JSON |
| 9 | Exibe o dashboard do histórico |

---

## ⚙️ Como Usar

### Inserindo dados de um novo mês

Na **Célula 3**, edite os seguintes campos:

```python
MES_REFERENCIA = "Janeiro/2025"       # Período de referência
PASSAGENS_PEDAGIO = 48                # Nº de passagens em pedágios via Taggy
UTILIZACOES_ESTACIONAMENTO = 12       # Nº de utilizações em estacionamentos via Taggy
TIPO_VEICULO = 'carro_basico'         # 'carro_basico' | 'suv_caminhonete' | 'eletrico'
TIPO_COMBUSTIVEL = 'gasolina_comum'   # Ver tabela de combustíveis abaixo
```

### Combustíveis disponíveis por veículo

| Veículo | Combustíveis válidos |
|---------|----------------------|
| `carro_basico` | `gasolina_comum`, `gasolina_aditivada`, `etanol`, `gnv` |
| `suv_caminhonete` | `gasolina_comum`, `gasolina_aditivada`, `etanol`, `diesel`, `gnv` |
| `eletrico` | `eletrico` |

### Fluxo para registrar um mês no histórico

```
Editar Célula 3 → Rodar Célula 3 → Rodar Célula 8 → Rodar Célula 9
```

---

## 📊 Metodologia

As premissas são baseadas em literatura científica brasileira e internacional:

| Fonte | Uso |
|-------|-----|
| CETESB 2023 | Fatores de emissão por combustível |
| INMETRO 2023 | Consumo médio por tipo de veículo |
| IPCC 2021 | Fator de emissão do GNV |
| Ipea 2022 | Tempo de congestionamento evitado |
| GHG Protocol Brasil | Fator de emissão do papel |
| BRACELPA | Ciclo de vida do papel térmico |
| EPA | Stop-and-go fuel penalty / analogias |
| SFB | Absorção de CO₂ por árvore/ano |

Para o detalhamento completo das fontes, consulte o documento **`fontes_premissas_taggy.docx`**.

---

## 📁 Arquivos de Apoio

| Arquivo | Descrição |
|---------|-----------|
| `wireframe_taggy_endered.docx` | Wireframe de baixa fidelidade das telas |
| `fontes_premissas_taggy.docx` | Metodologia e fontes das premissas |

---

## 👥 Equipe

Grupo 2 — Lean Inception
Curso de Ciência de Dados / I.A. — 2025
Projeto com cliente real: **Taggy/Endered**
