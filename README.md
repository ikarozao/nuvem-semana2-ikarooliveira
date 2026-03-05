# Busca de clima por cidade

Este projeto permite buscar o clima atual de uma cidade utilizando APIs públicas.

## Funcionamento

O usuário digita o nome de uma cidade e clica em "Buscar clima".

O sistema faz duas requisições:

1. Geocoding API (Open-Meteo)
Converte o nome da cidade em latitude e longitude.

2. Forecast API (Open-Meteo)
Usa as coordenadas retornadas para buscar o clima atual.

## APIs utilizadas

Open-Meteo Geocoding
https://geocoding-api.open-meteo.com

Open-Meteo Forecast
https://api.open-meteo.com

## Recursos adicionais

- Uso de fetch para requisições HTTP
- localStorage para salvar a última cidade pesquisada
- Mensagens de carregamento e erro