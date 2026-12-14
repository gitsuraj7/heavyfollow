# KohraCheck — Project Specification

## 1. Mission
Give Indian winter commuters and college students ONE crystal-clear, trustworthy morning decision ("Go Now", "Wait Until [Time]", or "Severe Fog — Delay Travel") using real live weather physics, a Hinglish voice assistant, and a 1-tap shareable "Mom, I'm Safe" live status card.

## 2. Non-Negotiable Rules
- Mobile-first responsive design (must look stunning on 390px iPhone/Android AND desktop).
- ZERO fake hardcoded weather data in Live Mode. Always fetch real data from Open-Meteo (no API key required).
- Include a prominent "Try Without Login — Replay Dec 25, 5:30 AM (Delhi-Agra Dense Fog)" toggle banner so judges can experience severe fog even if today's weather is clear.
- Deterministic Fog Physics (NEVER let AI invent numbers):
  - RED (Severe Fog / Delay): visibility < 300m OR (temp - dew_point <= 1.0°C AND wind < 8 km/h)
  - AMBER (Moderate Fog / Wait): visibility 300m–1000m OR (temp - dew_point <= 2.5°C)
  - GREEN (Clear / Safe to Go): visibility > 1000m AND (temp - dew_point > 2.5°C)
- Scan the next 12 hourly slots to compute the exact "Fog Clearance Time" (first hour reaching GREEN).
- Show data trust badge on every card: exact city coordinates, data source ("Open-Meteo Live"), and timestamp.

## 3. Tech Stack
- Frontend: React + Vite + Tailwind CSS + Lucide React icons (Deployed on AWS Amplify).
- Live Weather APIs (Free, No Key):
  - Geocoding: https://geocoding-api.open-meteo.com/v1/search?name={city}&count=5&language=en&format=json
  - Forecast: https://api.open-meteo.com/v1/forecast?latitude={lat}&longitude={lon}&current=temperature_2m,relative_humidity_2m,apparent_temperature,wind_speed_10m&hourly=temperature_2m,dew_point_2m,visibility,wind_speed_10m,relative_humidity_2m&timezone=Asia%2FKolkata&forecast_days=2
- Backend: AWS Lambda (Python 3.12 with Function URL + CORS)
  - POST /ask -> Calls Amazon Bedrock (Nova Lite) to answer user questions in Hinglish/English strictly using the passed real weather JSON.
  - POST /card -> Saves a "Mom, I'm Safe" travel status card into Amazon DynamoDB (`KohraSafeCards`) and returns a short `cardId`.
  - GET /card/{cardId} -> Fetches the live safe card for parents (zero login required).
