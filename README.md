# 📊 Projeto Telecom X - Análise de Evasão de Clientes (Churn)

![Badge do Projeto](https://img.shields.io/badge/Data%20Science-Python-blue)
![Status](https://img.shields.io/badge/status-concluído-brightgreen)

## 🧠 Desafio do Programa ONE Oracle + Alura

Este projeto faz parte do Challenge 2 da formação em Data Science do programa ONE Oracle + Alura. O desafio tem como objetivo analisar a evasão de clientes (churn) da empresa fictícia Telecom X.

---

## 🎯 Objetivo

Identificar padrões e variáveis que influenciam o cancelamento de serviços por parte dos clientes, com o intuito de gerar **insights e recomendações estratégicas** para retenção e fidelização.

---

## 🛠️ Tecnologias Utilizadas

- Python
- Google Colab
- Pandas
- Matplotlib
- Seaborn

---

## 🔍 Etapas do Projeto

### 📁 1. Extração
Os dados foram extraídos diretamente de um repositório no GitHub, em formato JSON.

```python
url = "https://raw.githubusercontent.com/alura-cursos/challenge2-data-science/main/TelecomX_Data.json"
df = pd.read_json(url)
