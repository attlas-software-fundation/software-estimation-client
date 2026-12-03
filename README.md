# Stride Client

Frontend web de **Stride** (Intecx), plataforma de estimación ágil de software, gestión de backlog, costos por perfil técnico, análisis de riesgos con IA y reportes ejecutivos. Construido con Next.js (App Router) y conectado íntegramente a `software-estimation-api`.

---

## Stack tecnológico

- **Framework:** Next.js `16.3.2` (App Router, `output: "standalone"`) + React `19.2.8` + TypeScript
- **UI y estilos:** Tailwind CSS v4 + shadcn / Base UI (`@base-ui/react`) + Lucide Icons
- **Estado, formularios y tablas:** TanStack Query v5, TanStack Form, TanStack Table v9 y Zod v4
- **Visualización:** Recharts `3.8.0` (Dashboard ejecutivo)

---

## Requisitos y variables de entorno

- **Node.js:** `22` o superior (`npm`)
- **Variable requerida:** `NEXT_PUBLIC_API_BASE_URL`

| Entorno          | Configuración                                                                          |
| ---------------- | -------------------------------------------------------------------------------------- |
| Desarrollo local | `.env.dev` o `.env.local` con `NEXT_PUBLIC_API_BASE_URL=http://localhost:8080`         |
| Producción (VPS) | Inyectada en tiempo de build desde **GitHub Secrets** (`https://stride.intecx.com.pe`) |

---

## Arranque y scripts

```bash
npm install
npm run dev
```

Aplicación disponible en [http://localhost:3000](http://localhost:3000) (requiere `software-estimation-api` corriendo en `:8080`).

| Script                                    | Descripción                              |
| ----------------------------------------- | ---------------------------------------- |
| `npm run dev`                             | Servidor de desarrollo                   |
| `npm run build`                           | Compilación de producción (`standalone`) |
| `npm run start`                           | Ejecuta el build de producción           |
| `npm run lint`                            | Análisis estático con ESLint             |
| `npm run format` / `npm run format:check` | Formateo y verificación con Prettier     |

---

## Autenticación y acceso inicial

- **Login:** `POST /api/v1/auth/login` (retorna JWT _access_ + _refresh_ y permisos del usuario).
- **Sesión:** El cliente envía `Authorization: Bearer <token>` y renueva automáticamente con `POST /api/v1/auth/refresh-token` al expirar.
- **Cierre de sesión:** `POST /api/v1/auth/logout` (invalida tokens en servidor).
- **Recuperación de contraseña (OTP):** Flujo `/forgot-password` → `/forgot-password/verify` → `/forgot-password/reset` con código de 6 dígitos enviado por correo.

Usuario inicial creado por el seed de la API (`V2__seed.sql`):

| Campo      | Valor                    |
| ---------- | ------------------------ |
| Correo     | `jcvargas.dev@gmail.com` |
| Contraseña | `admin123`               |
| Rol        | Administrador            |

---

## Rutas y módulos principales

### Autenticación (`/`)

- `/login` — Inicio de sesión
- `/forgot-password`, `/forgot-password/verify`, `/forgot-password/reset` — Recuperación de contraseña con OTP

### Aplicación protegida

- `/dashboard` — Dashboard ejecutivo con métricas globales y gráficos
- `/projects` — Listado, búsqueda, filtros y creación de proyectos
- `/projects/new` — Registro de nuevo proyecto
- `/projects/[projectId]` — Detalle del proyecto
- `/projects/[projectId]/edit` — Edición general y transiciones de estado
- `/projects/[projectId]/backlog` — Historias de usuario (`HU-XXX`), tareas, drag & drop y asignación de perfiles
- `/projects/[projectId]/estimation` — Configuración de sprint, story points, horas por tarea y cálculo de tiempo
- `/projects/[projectId]/costs` — Desglose de costos por perfil técnico y tarea
- `/projects/[projectId]/risks` — Nivel de riesgo, contingencia y predicción asistida por IA
- `/projects/[projectId]/reports` — Snapshots de estimación e historial con exportación a PDF
- `/projects/[projectId]/history` — Historial cronológico de cambios de estado
- `/profiles` — Gestión de perfiles técnicos y Costo Estándar por Hora (CER)
- `/reports` — Reportes globales de proyectos y exportación a Excel
- `/users`, `/users/new`, `/users/[userId]/edit` — Administración de usuarios e invitaciones OTP
- `/profile` — Perfil del usuario autenticado y avatar

---

## Estructura del proyecto

```text
src/
├── app/            # Rutas App Router ((auth) y (protected)) y estilos globales
├── components/     # Componentes compartidos, layout, navegación y UI base
├── enumeration/    # Enumeraciones tipadas sincronizadas con la API
├── features/       # Módulos por dominio (auth, dashboard, projects, stories, estimates, costs, risks, reports, profiles, users)
├── hooks/          # Hooks reutilizables
├── lib/            # Cliente HTTP (apiClient), utilidades de formato, fechas y paginación
└── types/          # Tipos globales de API
```

---

## Despliegue y CI/CD

El workflow [ci-cd.yml](.github/workflows/ci-cd.yml) se ejecuta automáticamente al hacer `push` a `main`:

1. **Lint y compilación:** `npm ci`, `npm run lint` y `npm run build` con `NEXT_PUBLIC_API_BASE_URL`.
2. **Seguridad:** Análisis estático con **CodeQL v4** (`javascript-typescript`).
3. **Imagen Docker:** Build multi-stage (`Dockerfile`) y publicación en GitHub Container Registry (`ghcr.io`).
4. **Despliegue en VPS:** Vía SSH en la red Docker `stride-net` (contenedor `stride-client`, puerto interno `3000` mapeado a `127.0.0.1:3002` detrás de Nginx en `https://stride.intecx.com.pe`).

### Secrets requeridos en GitHub

- `NEXT_PUBLIC_API_BASE_URL`
- `SSH_HOST`, `SSH_USER`, `SSH_PRIVATE_KEY`
- `GHCR_TOKEN`

---

## Documentación adicional

- Gestión de usuarios: [docs/users.md](docs/users.md)
- Convenciones del proyecto: [AGENTS.md](AGENTS.md)
