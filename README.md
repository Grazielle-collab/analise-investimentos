# 📈 Análise de Investimentos na Bolsa Americana

## 🎯 Descrição do Projeto

Sistema automatizado para análise de múltiplos ativos da bolsa americana, calculando métricas de risco e retorno, gerando rankings e oferecendo recomendações através de um chatbot interativo.

## ✨ Funcionalidades

- 📊 Coleta de dados de múltiplos ativos via Yahoo Finance
- 📈 Cálculo de métricas: Retorno, Volatilidade, Sharpe Ratio, Drawdown
- 🏆 Sistema de scoring para ranqueamento de ativos
- 🎯 Classificação de risco (Baixo, Médio, Alto, Extremo)
- 💬 Chatbot para consultas interativas
- 📉 Visualizações gráficas (matriz de correlação, retorno vs risco)
- 📁 Exportação para Excel com análises completas

## 🛠️ Tecnologias Utilizadas

- **Python 3.8+**
- **yfinance**: Coleta de dados financeiros
- **pandas**: Manipulação e análise de dados
- **numpy**: Cálculos numéricos
- **matplotlib/seaborn**: Visualização de dados
- **scikit-learn**: Análise estatística

## 📦 Instalação

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/projeto-investimentos.git
cd projeto-investimentos

# Crie um ambiente virtual
python -m venv venv
source venv/bin/activate  # Linux/Mac
# ou
venv\Scripts\activate     # Windows

# Instale as dependências
pip install -r requirements.txt
