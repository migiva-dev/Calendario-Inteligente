# Demo API pública externa: Calendario inteligente con Open‑Meteo

## Idea principal

Esta demo simula un calendario inteligente para un centro educativo.

El calendario utiliza una API pública externa para consultar la previsión meteorológica de los próximos 7 días y decidir cuál es el mejor día para planificar un evento.

## API utilizada

La API usada es **Open‑Meteo**, una API REST que ofrece datos meteorológicos en formato JSON.

No requiere registro ni API key para esta demo.

Endpoint usado:

https://api.open-meteo.com/v1/forecast

## Parámetros usados

La demo consulta estos datos:

- `latitude`: latitud de la ciudad.
- `longitude`: longitud de la ciudad.
- `daily`: datos diarios solicitados.
- `temperature_2m_max`: temperatura máxima diaria.
- `temperature_2m_min`: temperatura mínima diaria.
- `precipitation_probability_max`: probabilidad máxima de lluvia.
- `wind_speed_10m_max`: velocidad máxima del viento.
- `forecast_days=7`: previsión de 7 días.
- `timezone=auto`: zona horaria automática.

## ¿Qué valor añade el proyecto?

La aplicación no se limita a mostrar los datos meteorológicos.

Añade valor porque:

1. Recibe datos de la API.
2. Los interpreta.
3. Calcula una puntuación para cada día.
4. Aplica reglas según el tipo de evento.
5. Recomienda automáticamente el mejor día.
6. Justifica la decisión con una explicación.

Ejemplo:

Si se quiere organizar una excursión escolar, el sistema penaliza los días con lluvia o viento fuerte.  
Si se quiere hacer una reunión con familias, el sistema es menos estricto porque puede hacerse en interior.

## Tipos de evento incluidos

- Excursión escolar.
- Actividad deportiva.
- Ensayo de graduación.
- Reunión con familias.

## Cómo ejecutar la demo

1. Descomprime el ZIP.
2. Abre `index.html` en el navegador.
3. Elige ciudad, tipo de evento y prioridad.
4. Pulsa **Consultar API y planificar**.
5. Observa cómo el calendario recomienda el mejor día.

## Capturas recomendadas para entregar

Para cumplir con la entrega, puedes hacer capturas de:

1. Pantalla inicial de la demo.
2. Configuración de ciudad y evento.
3. Resultado de la API.
4. Calendario con días recomendados.
5. Mejor día asignado automáticamente.
6. Código de la llamada `fetch()`.
7. Código de la función `calcularPuntuacionDia()`.
8. Código de la función `procesarCalendario()`.

## Por qué esta demo cumple el enunciado

El enunciado indica que no es válido simplemente mostrar datos de una API.

Esta demo sí cumple porque la API solo proporciona datos meteorológicos, pero la aplicación añade una capa propia de lógica:

- Analiza los datos.
- Los adapta al contexto de un centro educativo.
- Toma una decisión.
- Propone una planificación automática.
