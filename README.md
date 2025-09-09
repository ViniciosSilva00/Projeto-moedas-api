#Projeto de consumir api



# 💱 Cotação de Moedas com Streamlit e AwesomeAPI

Este aplicativo utiliza [Streamlit](https://streamlit.io/) para exibir cotações de moedas em tempo real usando a [AwesomeAPI](https://docs.awesomeapi.com.br/api-de-moedas).

## Código-fonte

```python
import streamlit as st
import requests

st.title("Cotação de Moedas - AwesomeAPI")

moedas = {
    "Dólar → Real": "USD-BRL",
    "Euro → Real": "EUR-BRL",
    "Bitcoin → Real": "BTC-BRL",
    "Libra → Real": "GBP-BRL"
}