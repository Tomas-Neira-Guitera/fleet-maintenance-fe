# fleet-maintenance-fe

Frontend del proyecto **Fleet Maintenance** — mantenimiento preventivo e inspecciones de flota.

## Stack

- React 19 + TypeScript
- Vite
- Oxlint (linting)

## Requisitos previos

- Node 20+

## Levantar el proyecto

```bash
npm install
npm run dev
```

La app queda disponible en `http://localhost:5173`.

## Configuración

Copiar `.env.example` a `.env` y ajustar la URL del backend si hace falta:

```bash
cp .env.example .env
```

```
VITE_API_BASE_URL=http://localhost:8080
```

Necesitás el backend `fleet-maintenance` corriendo en esa URL para que la app funcione
(listado de vehículos, subida de fotos y envío de inspecciones).

`VITE_PUBLIC_APP_URL` es la dirección pública de la app (por ejemplo `https://flota.miempresa.com`).
Es la que queda impresa en el QR de cada vehículo (CAM-133), así que hay que definirla antes de
imprimir los QR definitivos. Si queda vacía se usa la dirección desde la que se abre la app.

## Probar desde un celular

El dictado por voz (CAM-32) usa el micrófono, y el navegador solo lo habilita en una página
segura (HTTPS) o en `localhost`. Para probarlo desde un celular en la misma red wifi:

```bash
npm run dev:https
```

Vite muestra una dirección `https://<ip-de-tu-máquina>:5173`. Abrila en el celular y aceptá el
aviso del certificado (es autofirmado, solo para desarrollo). En este modo la API se pide al
mismo origen y Vite la redirige a `http://localhost:8080`, así que no hace falta tocar `.env`.

En `npm run dev` normal el dictado funciona en la propia máquina (`http://localhost:5173`).

## Scripts

- `npm run dev` — servidor de desarrollo con HMR
- `npm run dev:https` — lo mismo por HTTPS y visible en la red local, para probar desde un celular
  (ver "Probar desde un celular")
- `npm run build` — build de producción (`tsc -b && vite build`)
- `npm run preview` — sirve el build de producción localmente
- `npm run lint` — corre Oxlint
- `npm test` — corre los tests (Vitest + Testing Library sobre jsdom); `npm run test:watch` los deja escuchando cambios

## Estructura

```
src/
├── App.tsx                    # orquesta el flujo: lista de vehículos ↔ inspección
├── main.tsx                   # entry point
├── App.css                    # estilos de todas las pantallas
├── styles/tokens.css          # tokens de diseño "Cuidado preventivo" (colores, radios, fuentes)
├── types/domain.ts            # tipos de dominio (Vehicle, Trip, Inspection, ChecklistItem, Defect...)
├── checklist/checklistDefinitions.ts  # ítems fijos del checklist pre-viaje/post-viaje
├── services/                  # capa de datos: llamadas fetch() a la API real
│   ├── apiClient.ts           # URL base, sesión (JWT) y manejo de errores
│   ├── vehiclesService.ts     # getVehicles()
│   ├── inspectionsService.ts  # submitInspection(vehicleId, type, answers, notes)
│   └── photosService.ts       # uploadDefectPhoto(file)
└── components/
    ├── VehicleList.tsx        # pantalla 1: flota, patente + estado disponible/en viaje
    ├── InspectionFlow.tsx     # pantallas 2-6: checklist, resumen (anillo de salud) y éxito
    ├── ChecklistItemCard.tsx  # ítem con un interruptor OK / Reportar defecto y expansión inline (gravedad, foto, descripción)
    ├── HealthRing.tsx         # anillo circular de salud (pieza de marca)
    └── icons.tsx              # set de íconos SVG stroke-based
```

El checklist del pre-viaje/post-viaje (CAM-11) es un wizard mobile-first para el chofer. El
frontend consume la API real del backend `fleet-maintenance` (Spring Boot) — no usa datos mock.
Para levantar el flujo completo necesitás el backend corriendo en `http://localhost:8080`
(CORS ya está habilitado ahí para `http://localhost:5173`/`http://127.0.0.1:5173`).

Las inspecciones se envían con el JWT del chofer que inició sesión (CAM-85): el backend toma de
ahí quién hizo la inspección y quién abrió o cerró el viaje. El panel del admin suma las secciones
Gastos (CAM-52) y Usuarios (CAM-23, CAM-91), con gráficos propios en `src/components/charts/`.
