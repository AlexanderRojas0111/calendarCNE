# Calendario Corporativo (Monorepo)

Estructura separada en **frontend** y **backend** para un despliegue claro y mantenible.

## Estructura

- `frontend/` React + Vite + Tailwind + FullCalendar
- `backend/` JSON Server (API local)

## Ejecutar todo en local

```bash
npm install
npm run dev
```

## Ejecutar por separado

Frontend:

```bash
npm run dev:frontend
```

Backend:

```bash
npm run dev:backend
```

## Despliegue

Frontend (Vercel o Netlify):

```bash
npm run build
```

Directorio de salida: `frontend/dist`.

Backend (Render/Railway/VM):

```bash
cd backend
npm install
npm run dev
```

Configura la variable `VITE_EVENTS_API` en el frontend apuntando al URL del backend.

### Configuración lista

- `vercel.json` para Vercel
- `netlify.toml` para Netlify
- `render.yaml` para Render (backend)

## Variables de entorno

En `frontend/.env`:

```
VITE_EVENTS_API=http://localhost:4000
```

## Subir a GitHub

```bash
git init
git add .
git commit -m "chore: separar frontend y backend"
git branch -M main
git remote add origin <TU_URL_GITHUB>
git push -u origin main
```
# Tablero de Calendario Corporativo

Dashboard profesional con React + Vite, Tailwind CSS y FullCalendar. Incluye vista mensual/diaria, filtro por tipo y panel lateral con detalle.

## Estructura recomendada

- `backend/` API local con `json-server`
- `src/` Frontend (React + Vite)

## Ejecutar en local (Frontend)

```bash
npm install
npm run dev
```

## Base de datos local (Backend)

Se usa `json-server` para simular una API REST local.

```bash
cd backend
npm install
npm run dev
```

Endpoints disponibles:

- `GET http://localhost:4000/events`
- `POST http://localhost:4000/events`
- `PUT http://localhost:4000/events/:id`
- `DELETE http://localhost:4000/events/:id`

El archivo de datos vive en `backend/db/db.json`.

## Conectar Frontend con Backend

Crea un archivo `.env` en la raíz del frontend con:

```
VITE_EVENTS_API=http://localhost:4000
```

## Conectar Google Sheets en tiempo real

El componente lee un CSV público de Google Sheets y se actualiza cada 5 minutos.

1. En Google Sheets: `Archivo → Compartir → Publicar en la web`.
2. Elige la pestaña correcta y publica como CSV.
3. Copia el ID del spreadsheet y el `gid` de la pestaña.

Edita en `src/components/CompanyCalendar.jsx`:

- `sheetsConfig.spreadsheetId`
- `sheetsConfig.gid`

## Estructura de columnas

El CSV debe incluir encabezados con estos nombres (ajusta `columnMap` si cambian):

- `Fecha` (YYYY-MM-DD)
- `Hora` (HH:mm)
- `Actividad`
- `Descripcion`
- `Responsable`
- `Tipo`
- `Area`
- `Enlace`

## Personalización rápida

- Colores y tipografía: `tailwind.config.js`
- Estilos del calendario: `src/index.css`
- UI principal: `src/components/CompanyCalendar.jsx`
