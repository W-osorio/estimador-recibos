# Estimador de Recibos

## Qué es
API con FastAPI que recibe la foto de un recibo, la lee con Gemini y guarda los datos en SQLite.

## Cómo correrlo
1. Instalar librerías: `pip install -r requirements.txt`
2. Crear un `.env` con `GEMINI_API_KEY=...`
3. Levantar el servidor: `uvicorn main:app --reload --app-dir app`
4. Probar en http://127.0.0.1:8000/docs

## Estructura
- `app/main.py`: rutas de la API (`POST /subir` y `GET /buscar`).
- `app/procesador.py`: coordina el flujo completo de un recibo.
- `app/gemini_service.py`: se comunica con Gemini.
- `app/validacion.py`: revisa que los datos estén completos y que los ítems sumen el total.
- `app/database.py`: se comunica con SQLite.

## Reglas
- Responder siempre en español.
- Explicar antes de cambiar código: soy principiante.
- Nunca subir el archivo `.env` ni la clave de Gemini.
- No escribir el código por mí: darme un esqueleto con un solo hueco y revisar lo que yo escriba.