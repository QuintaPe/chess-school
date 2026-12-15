# ♟️ Club Reino Ajedrez — Escuela de ajedrez online

<div align="center">

![Club Reino Ajedrez](https://img.shields.io/badge/Club%20Reino-Ajedrez-B8860B?style=for-the-badge)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite)
![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8-010101?style=for-the-badge&logo=socket.io)
![Turso](https://img.shields.io/badge/Turso-libSQL-4FF8D2?style=for-the-badge&logo=turso&logoColor=black)

**Cursos, problemas tácticos y clases en vivo para aprender ajedrez**

♟️ [**Abrir Club Reino Ajedrez**](https://chess.alejandroquintana.dev)

[Descripción](#-descripción) • [Características](#-características) • [Monorepo](#-monorepo) • [Puesta en marcha](#-puesta-en-marcha) • [Arquitectura](#️-arquitectura) • [Despliegue](#-despliegue)

</div>

---

## 📖 Descripción

**Club Reino Ajedrez** es la plataforma de una escuela de ajedrez online. Los alumnos siguen cursos por lecciones, resuelven problemas tácticos que ajustan su ELO y asisten a clases en vivo con un tablero compartido con el profesor. Los administradores gestionan alumnos, grupos, contenido y cobros desde su propio panel.

---

## ✨ Características

### 🎓 Para los alumnos
- ✅ **Cursos y lecciones** en Markdown, con seguimiento del progreso
- ✅ **Problemas tácticos** con ELO que se ajusta en cada intento, y **problema del día** automático
- ✅ **Clases en vivo** con tablero sincronizado: el profesor da o quita el control a cada alumno
- ✅ **Panel del alumno** con progreso, clases, problemas y logros

### 🛠️ Para profesores y administradores
- ✅ **Gestión** de usuarios, alumnos, grupos, clases, cursos y problemas
- ✅ **Importación de problemas** en CSV con el formato de la base de datos de Lichess
- ✅ **Productos y cobros**: qué contenido desbloquea cada compra
- ✅ **Roles y permisos**: alumno, profesor y administrador

### ⚙️ Técnicas
- 🔐 **Autenticación** con JWT y contraseñas cifradas con bcrypt
- ⚡ **Tiempo real** con Socket.IO
- ⏰ **Tareas programadas** con node-cron
- 📚 **Documentación de la API** con Swagger en `/api-docs`

---

## 📦 Monorepo

| App | Paquete | Qué es | Stack | Despliegue |
|-----|---------|--------|-------|------------|
| [`apps/web`](apps/web) | `@chess-school/web` | Web pública y paneles | React 18 · Vite 5 · React Router 6 · TanStack Query · Tailwind 3 · shadcn/ui · chess.js | ▲ Vercel |
| [`apps/api`](apps/api) | `@chess-school/api` | API REST y clases en vivo | Express 5 · Turso (libSQL) · Socket.IO 4 · zod · node-cron | 🖥️ VPS (PM2 + nginx) |

```
chess-school/
├── apps/
│   ├── api/                  # API REST + Socket.IO
│   │   └── src/
│   │       ├── routes/       # auth, admin, billing, classes, courses, puzzles, student-groups
│   │       ├── controllers/
│   │       ├── models/       # Acceso a Turso por dominio
│   │       ├── sockets/      # Clases en vivo
│   │       └── config/       # DB, Swagger y tareas programadas
│   └── web/                  # Web
│       └── src/
│           ├── pages/        # Páginas públicas y paneles de alumno y admin
│           ├── components/   # UI (shadcn/ui)
│           └── lib/          # Cliente de la API
├── .github/workflows/        # CI por app y despliegue de la API
├── package.json              # npm workspaces y scripts globales
└── package-lock.json         # Un único lockfile
```

---

## 🚀 Puesta en marcha

### Requisitos

- **Node.js** 22+ (`nvm use` / `fnm use` leen el `.nvmrc`)
- **npm** 10+
- Una base de datos **Turso** (libSQL)

### Instalación

```bash
git clone https://github.com/QuintaPe/chess-school.git
cd chess-school
npm install

cp apps/api/.env.example apps/api/.env   # y rellena las variables
echo "VITE_API_URL=http://localhost:3000" > apps/web/.env

npm run dev
```

♟️ Web en `http://localhost:8080` · 🔌 API en `http://localhost:3000` · 📚 Swagger en `http://localhost:3000/api-docs`

### 🧪 Scripts

| Comando | Qué hace |
|---------|----------|
| `npm run dev` | Arranca API y web a la vez |
| `npm run dev:api` / `npm run dev:web` | Arranca solo una |
| `npm run build` | Compila las dos apps |
| `npm run test` | Tests (Vitest) |
| `npm run check` | Typecheck de la API, tests y build (lo mismo que la CI) |

---

## 🏗️ Arquitectura

```
┌───────────────────────────┐    REST + JWT    ┌───────────────────────────┐
│      apps/web (React)     │ ◄──────────────► │     apps/api (Express)    │
│                           │                  │                           │
│  pages → lib/api          │    Socket.IO     │  routes → controllers →   │
│  TanStack Query           │ ◄──────────────► │  models   ·   sockets     │
└───────────────────────────┘  (clases en vivo)└─────────────┬─────────────┘
                                                             │
                                                      ┌──────▼──────┐
                                                      │    Turso    │
                                                      │   (libSQL)  │
                                                      └─────────────┘
```

---

## 🌍 Despliegue

| Qué | Dónde | Cómo |
|-----|-------|------|
| ♟️ Web | [chess.alejandroquintana.dev](https://chess.alejandroquintana.dev) | Vercel, Root Directory `apps/web`, en cada push a `main` |
| 🔌 API | [api.chess.alejandroquintana.dev](https://api.chess.alejandroquintana.dev/api-docs) | VPS con PM2 detrás de nginx; `deploy-api.yml` al cambiar `apps/api/**` |

La **CI** (`.github/workflows/ci.yml`) comprueba **solo las apps que cambian**; el job `ci-ok` es el que se marca como obligatorio.

---

## 🚧 Pendiente

- [ ] **Logros e integración con Discord** (API): están a medio hacer y fuera del build (`apps/api/tsconfig.json`). Falta el controlador de logros y parte del modelo de Discord.
- [ ] **Web**: corregir los errores de tipos y de lint heredados, y añadir `typecheck` y `lint` a la CI.

---

<div align="center">

**¿Te gustó el proyecto? ¡Dale una ⭐!**

Hecho con ❤️ y ☕ por [Alejandro Quintana](https://github.com/QuintaPe)

</div>
