# CorePlayBlox

Plataforma web de juegos sandbox multijugador, inspirada en conceptos de creación y juego en comunidad, completamente original.

## Descripción

CorePlayBlox es una aplicación web que permite:
- **Crear juegos** con un editor integrado (mapas, objetos, scripting LUA)
- **Jugar multijugador** en tiempo real con chat
- **Personalizar avatares** con accesorios y colores
- **Sistema de amigos** y perfiles públicos
- **Moneda ficticia (CoreCoins)** para comprar accesorios

## Arquitectura

```
corePlayBlox/
├── client/          # Frontend React + Vite + Three.js
├── server/          # API REST (Express + SQLite)
├── game-server/     # Servidor WebSocket (Socket.io) para multijugador
└── package.json     # Scripts del monorepo
```

- **Cliente**: SPA React con Three.js para 3D, Socket.io para tiempo real
- **Servidor API**: Express, SQLite, JWT, bcrypt
- **Game Server**: Socket.io para sincronización de jugadores y chat

## Requisitos

- Node.js 18+
- npm

## Instalación

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/corePlayBlox.git
cd corePlayBlox

# Instalar todas las dependencias
npm run install:all
```

## Cómo ejecutar

### Desarrollo (recomendado)

En una terminal, ejecuta los tres servicios:

```bash
npm run dev
```

Esto inicia:
- **Frontend**: http://localhost:5173
- **API**: http://localhost:3001
- **Game Server**: http://localhost:3002

### Datos de prueba

Para cargar usuario demo y juegos de ejemplo:

```bash
npm run db:init   # Crea la base de datos si no existe
npm run db:seed   # Inserta datos de prueba
```

Credenciales demo: `demo` / `password123`

### Producción

```bash
# Compilar frontend
npm run build

# Iniciar servidores (en orden)
npm run start:server      # API en 3001
npm run start:game-server # Game server en 3002
npm run start:client      # Sirve el frontend compilado
```

## Funcionalidades

### Sistema de usuarios
- Registro e inicio de sesión
- Perfil público
- Cambio de nombre
- Amigos (agregar / eliminar)
- Buscador de usuarios

### Multijugador
- Servidores por juego
- Sincronización en tiempo real
- Chat por servidor
- Manejo de conexiones/desconexiones

### Plataforma de juegos
- Lista de juegos publicados
- Buscador
- Play en la misma página
- Múltiples salas

### Editor de juegos
- Crear mapas
- Colocar y editar objetos (posición, color)
- Scripting LUA (sandbox seguro)
- Guardar y publicar

### Avatar y catálogo
- Avatar 3D
- Color de piel
- Catálogo de accesorios
- CoreCoins (moneda ficticia)

### Configuración
- Volumen (master, música, efectos)
- Calidad gráfica
- Idioma
- Privacidad

## Variables de entorno

Crea `.env` en la raíz si necesitas personalizar:

```env
PORT=3001
GAME_SERVER_PORT=3002
JWT_SECRET=tu-clave-secreta
CORS_ORIGIN=http://localhost:5173
```

## Tecnologías

- **Frontend**: React 18, Vite, Three.js, React Three Fiber, Socket.io Client, Zustand, Axios
- **Backend**: Node.js, Express, SQLite (better-sqlite3), JWT, bcrypt
- **Multijugador**: Socket.io
- **Scripting**: Fengari (LUA en JavaScript)

## Licencia

MIT
