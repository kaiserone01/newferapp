# Newfer — Calculadora de Rentabilidad Inmobiliaria

App web (Next.js) que compara de forma instantánea dos estrategias de explotación para una misma propiedad:

- **Renta larga (tradicional):** alquiler por períodos anuales; flujos estables y menor carga operativa.
- **Renta corta (vacacional):** alquiler por noches (Airbnb/Booking); mayor facturación potencial, mayores costos operativos.

A partir del precio de compra y los supuestos de ingresos y egresos, deduce secuencialmente la inversión total inicial, el OpEx anual, la reserva de CapEx y calcula el **NOI** y la **rentabilidad neta anual** de cada estrategia, con reporte exportable a PDF.

## Stack

- Next.js 16 (App Router) + React 19 + TypeScript
- Tailwind CSS 4
- Arquitectura por capas: `nucleo` (lógica de negocio pura), `adaptadores`, `app` (rutas) y `pdf` (reportes)
- Zod (validación), Recharts (gráficas), @react-pdf/renderer (reporte PDF)
- Vitest (pruebas del núcleo)
- SQLite (better-sqlite3) + geoip-lite para el panel de visitas (`/visitas`)

## Desarrollo

```bash
npm install
npm run dev      # http://localhost:3000
npm test         # pruebas del núcleo (vitest)
npm run build    # compilación de producción
```

## Despliegue

Incluye `Dockerfile` y `docker-compose.yml`; desplegado en Easypanel (proceso en `docs/despliegue-easypanel.md`).

## Documentación

- `docs/manual-usuario.md` — funcionamiento de la calculadora y conceptos financieros aplicados.
