# Weather API

API REST en Python que normaliza el clima actual, el pronóstico diario y horario, y el histórico de [Visual Crossing](https://www.visualcrossing.com/weather-api) en un contrato propio, con caché en Redis y rate limiting.

[![CI](https://github.com/FabricioPorcelli/weather-api/actions/workflows/ci.yml/badge.svg)](https://github.com/FabricioPorcelli/weather-api/actions/workflows/ci.yml)

**Proyecto en vivo:** [weather.fabricioporcelli.com.ar](https://weather.fabricioporcelli.com.ar/) · **Cómo está hosteado:** [portfolio.fabricioporcelli.com.ar/projects/homelab.html](https://portfolio.fabricioporcelli.com.ar/projects/homelab.html)

El dashboard y el asistente consumen esta API. El proyecto completo corre self-hosted en un servidor propio.

## Por qué existe

Visual Crossing tiene su propio esquema, límites y API key. Esta capa centraliza esa integración para que los clientes usen un contrato chico y estable:

- normaliza nombres, unidades y fechas;
- cachea cada tipo de dato con su TTL;
- limita los pedidos por IP;
- mantiene la API key fuera del frontend y de los clientes.

Así el dashboard no necesita saber cómo funciona el proveedor y el asistente puede consultar clima y pronóstico sin duplicar lógica.

## Arquitectura

```text
weather-dashboard ─┐
                   ├─> weather-api ─> Visual Crossing
weather-assistant ─┘        │
                            └─> Redis
```

## API

Todos los recursos aceptan una ciudad o un par de coordenadas.

| Recurso | Endpoints |
|---|---|
| Clima actual | `/v1/weather/{city}` · `/v1/weather/coords/{lat}/{lon}` |
| Pronóstico diario | `/v1/forecast/{city}?days=5` · `/v1/forecast/coords/{lat}/{lon}?days=5` |
| Pronóstico horario | `/v1/hourly/{city}?hours=24` · `/v1/hourly/coords/{lat}/{lon}?hours=24` |
| Histórico | `/v1/history/{city}?start=...&end=...` · `/v1/history/coords/{lat}/{lon}?...` |

```bash
curl "http://localhost:8000/v1/weather/Rosario"
```

La documentación interactiva con esquemas y ejemplos está en `/docs`.

Cada respuesta incluye `X-Cache: HIT | MISS`. Los TTL son 12 h para clima actual, 1 h para pronóstico diario, 30 min para horario y 7 días para histórico pasado. Los errores usan `404`, `422`, `429`, `502` y `504`.

## Desarrollo local

Requiere Python 3.13, Redis y una API key de Visual Crossing.

```bash
cp .env.example .env          # completar WEATHER_API_KEY
docker run -d --rm --name weather-redis -p 6379:6379 redis:7-alpine
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Abrí `http://localhost:8000/docs`.

En producción corre en un contenedor Docker sobre un servidor propio, junto con el dashboard y el asistente. La infraestructura —Coolify, Traefik y Cloudflare Tunnel— está explicada en el [portfolio](https://portfolio.fabricioporcelli.com.ar/projects/homelab.html).

## Tests

```bash
pip install -r requirements.txt -r requirements-dev.txt
pytest -q
```

Los tests usan `respx` y `fakeredis`: corren sin red, sin Redis y sin claves.

## Stack

Python 3.13 · FastAPI · Pydantic · httpx · Redis · slowapi · pytest · Docker

## Repos relacionados

- [weather-dashboard](https://github.com/FabricioPorcelli/weather-dashboard): mapa, clima y chat.
- [weather-assistant](https://github.com/FabricioPorcelli/weather-assistant): consejos deterministas y agente LLM.

## Sobre el proyecto

Nació como práctica de diseño de APIs y hoy es la capa de datos de un proyecto self-hosted de portfolio. La infraestructura y las decisiones de despliegue están explicadas en el [portfolio](https://portfolio.fabricioporcelli.com.ar/projects/homelab.html).
