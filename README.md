# DobleJJ Corporation · Sistema de Gestión Logística Distribuida

Prototipo académico de un sistema de gestión para una empresa de mensajería y logística con
operación en dos nodos: **Quito (UIO)** y **Guayaquil (GYE)**. La aplicación permite administrar
clientes, sucursales, vehículos técnicos, repartidores y envíos, y demuestra sobre un caso real
las técnicas de **replicación y fragmentación** de una base de datos distribuida.

> **Rama `GYE`** · Configuración funcional del nodo Guayaquil. La API (`server.js`) apunta a la
> base de datos `Guayaquil` y opera sobre las tablas fragmentadas (`Envio_GYE`, `Repartidor_GYE`,
> `Vehiculo_Tecnico_GYE`).

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-MSSQL-CC2927?logo=microsoftsqlserver&logoColor=white)

---

## Descripción

DobleJJ Corporation opera desde dos sucursales distribuidas. Este prototipo implementa:

- **Interfaz web administrativa** con dashboard, módulos CRUD y reportes por fragmento.
- **API REST** que expone las operaciones sobre la base de datos (nodo configurable por entorno).
- **Modelo de datos distribuido** que combina replicación total, fragmentación horizontal,
  fragmentación mixta y fragmentación derivada.

> Proyecto desarrollado para la materia de **Bases de Datos Distribuidas**.

## Módulos de la aplicación

| Módulo | Descripción | Estrategia distribuida |
| --- | --- | --- |
| Dashboard | Resumen operativo con indicadores y gráficas | — |
| Clientes | Registro y administración de clientes | Replicación |
| Sucursales | Catálogo de sucursales (código IATA / ciudad) | Replicación |
| Vehículo Técnico | Flota de vehículos técnicos por sucursal | Fragmentación mixta |
| Vehículo Identificación | Identificación de vehículos (solo nodo UIO) | Tabla directa |
| Repartidores | Personal de reparto por sucursal | Fragmentación horizontal |
| Envíos | Paquetes, destino, cliente, vehículo y repartidor asignado | Fragmentación derivada |
| Reportes | Vista previa por fragmento con exportación e impresión | — |

El acceso a la aplicación se realiza mediante una pantalla de inicio de sesión.

## Ramas del repositorio

| Rama | Rol | Configuración de la API |
| --- | --- | --- |
| `main` | Presentación del proyecto | Valores por defecto (`.env`) |
| `GYE` | Nodo Guayaquil funcional | Base de datos `Guayaquil`, tablas `*_GYE` |
| `UIO` | Nodo Quito funcional | Base de datos `Quito`, vistas particionadas `vw_*` |

Las ramas `GYE` y `UIO` contienen la configuración funcional de cada nodo de forma independiente.
`main` es una versión de exhibición: muestra el proyecto completo con valores por defecto.

## Arquitectura

```
┌──────────────────────┐      HTTP (REST)       ┌──────────────────────┐       TDS        ┌──────────────────────┐
│ Frontend React/Vite  │ ─────────────────────▶ │ API Express (Node)   │ ───────────────▶ │ SQL Server (UIO/GYE) │
└──────────────────────┘                        └──────────────────────┘                  └──────────────────────┘
```

- Frontend: `http://localhost:5173`
- API: `http://localhost:5000`
- Base de datos: nodo configurable (`DB_NAME`, por defecto `Guayaquil`)

La interfaz consume la API a través de los servicios de `src/app/services/`, que centralizan las
llamadas a cada recurso. La API traduce cada operación a sentencias SQL sobre las tablas y vistas
del nodo configurado y devuelve los resultados en JSON.

### Modelo distribuido

| Entidad | Nodo GYE | Nodo UIO | Técnica |
| --- | --- | --- | --- |
| Cliente | `dbo.Cliente` | `dbo.Cliente` | Replicación total |
| Sucursal | `dbo.Sucursal` | `dbo.Sucursal` | Replicación total |
| Repartidor | `dbo.Repartidor_GYE` | `dbo.vw_Repartidor` | Fragmentación horizontal |
| Vehículo técnico | `dbo.Vehiculo_Tecnico_GYE` | `dbo.vw_Vehiculo_Tecnico` | Fragmentación mixta |
| Vehículo identificación | — | `dbo.Vehiculo_Identificacion` | Tabla directa |
| Envío | `dbo.Envio_GYE` | `dbo.vw_Envio` | Fragmentación derivada |

## Tecnologías

**Frontend**

- React 18 + TypeScript
- Vite 6
- Tailwind CSS 4
- Componentes [shadcn/ui](https://ui.shadcn.com/) (Radix UI)
- Recharts (gráficas), Lucide (iconografía)

**Backend**

- Node.js + Express 5
- `mssql` (driver oficial de SQL Server para Node.js)
- `cors`

**Base de datos**

- Microsoft SQL Server

## Estructura del proyecto

```
Prototipo/
├── server.js                    # API REST (Express + SQL Server)
├── index.html                   # Punto de entrada del frontend
├── package.json
├── vite.config.ts
├── src/
│   ├── main.tsx                 # Bootstrap de React
│   ├── app/
│   │   ├── App.tsx              # Login, layout, módulos y reportes
│   │   ├── services/            # Cliente HTTP por entidad (clientes, envíos, ...)
│   │   ├── types/               # Tipos compartidos
│   │   └── components/ui/       # Componentes shadcn/ui
│   └── styles/                  # Tailwind y estilos globales
├── guidelines/
└── ATTRIBUTIONS.md
```

## Requisitos previos

- Node.js 18 o superior
- npm (o pnpm)
- Microsoft SQL Server accesible por red, con la base de datos del nodo Guayaquil creada

## Instalación y ejecución

1. **Clonar el repositorio e instalar dependencias**

   ```bash
   git clone <url-del-repositorio>
   cd Prototipo
   npm install
   ```

2. **Configurar la conexión a la base de datos**

   La API lee la configuración de variables de entorno. Copia el archivo de ejemplo y ajusta
   los valores de tu servidor SQL Server:

   ```bash
   cp .env.example .env
   ```

   ```env
   DB_USER=sa
   DB_PASSWORD=
   DB_SERVER=localhost
   DB_PORT=1433
   DB_NAME=Guayaquil
   ```

   Si no existe `.env`, la API usa los valores por defecto mostrados arriba. Para la
   configuración funcional de cada nodo usa las ramas `GYE` (`Guayaquil`) o `UIO` (`Quito`).

3. **Levantar la API** (puerto 5000 por defecto)

   ```bash
   node server.js
   ```

4. **Levantar el frontend** (en otra terminal)

   ```bash
   npm run dev
   ```

   La aplicación queda disponible en `http://localhost:5173`.

   > Para operar un nodo específico, cambia antes a su rama: `git checkout GYE` o
   > `git checkout UIO`. Cada una tiene la configuración funcional de su nodo.

### Credenciales de acceso (prototipo)

| Usuario | Contraseña |
| --- | --- |
| `admin` | `admin123` |

## API REST

Base URL: `http://localhost:5000`

| Recurso | Ruta | Operaciones |
| --- | --- | --- |
| Clientes | `/api/clientes` | `GET` · `POST` |
| | `/api/clientes/:cedula` | `PUT` · `DELETE` |
| Envíos | `/api/envios` | `GET` · `POST` |
| | `/api/envios/:codigoPaquete` | `PUT` · `DELETE` |
| Repartidores | `/api/repartidores` | `GET` · `POST` |
| | `/api/repartidores/:codigoUnico` | `PUT` · `DELETE` |
| Sucursales | `/api/sucursales` | `GET` · `POST` |
| | `/api/sucursales/:codigo` | `PUT` · `DELETE` |
| Vehículos técnicos | `/api/vehiculos-tecnicos` | `GET` · `POST` |
| | `/api/vehiculos-tecnicos/:placa` | `PUT` · `DELETE` |

Todas las respuestas se devuelven en JSON. Los errores se reportan con código HTTP `500` y un
cuerpo `{ "error": "<mensaje>" }`.

## Build de producción

```bash
npm run build
```

Los archivos generados se publican en `dist/`.

## Notas y alcance

- Es un **prototipo académico**: la autenticación es simulada en el cliente y las credenciales de
  la base de datos están en el código.
- La rama `main` es de **presentación**: usa valores por defecto y la interfaz del nodo Guayaquil.
  Para operar un nodo usa las ramas `GYE` o `UIO`, que tienen su configuración funcional.
- No está pensado para despliegues productivos sin antes: autenticación real (JWT/sesiones),
  gestión de secretos, validación de datos y control de permisos.

## Créditos

- Componentes de interfaz basados en [shadcn/ui](https://ui.shadcn.com/) (MIT).
- Fotografías de [Unsplash](https://unsplash.com) (ver `ATTRIBUTIONS.md`).

---

Proyecto académico de **Bases de Datos Distribuidas** · DobleJJ Corporation
