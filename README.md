# Folio — Librería · PW2 Práctica 1

SPA de gestión de librería construida con **Vite + Svelte 5**, que consume la API REST del backend Node.js/Express incluido en el proyecto.

---

## Instalación y ejecución

### Opción A — Docker Compose (recomendada)

Requiere Docker Desktop en ejecución.

```bash
docker compose up --build
```

| Servicio  | URL                         |
|-----------|-----------------------------|
| Frontend  | http://localhost:8080        |
| Backend   | http://localhost:3000        |
| API Docs  | http://localhost:3000/api-docs |

### Opción B — Desarrollo local (Vite + hot reload)

**1. Levantar MongoDB y Redis con Docker:**

```bash
docker compose up mongo redis
```

**2. Configurar y arrancar el backend:**

```bash
cd backend
cp .env.example .env      # editar JWT_SECRET si se desea
npm install
node seed.js              # crea los usuarios admin/user iniciales
npm run dev               # http://localhost:3000
```

**3. Arrancar el frontend:**

```bash
cd frontend
npm install
npm run dev               # http://localhost:5173
```

### Credenciales por defecto (creadas por `seed.js`)

| Usuario | Contraseña | Rol   |
|---------|-----------|-------|
| admin   | admin123  | admin |
| user    | user123   | user  |

---

## Estructura del proyecto

```
frontend/
├── src/
│   ├── lib/
│   │   └── store.svelte.js     # Estado global reactivo (auth + toasts)
│   ├── services/
│   │   └── api.js              # Capa de comunicación con la API REST
│   ├── components/
│   │   ├── Navbar.svelte        # Barra de navegación
│   │   ├── Toast.svelte         # Notificaciones globales
│   │   ├── Spinner.svelte       # Indicador de carga
│   │   ├── ProductCard.svelte   # Tarjeta de libro con callbacks
│   │   ├── ProductForm.svelte   # Formulario crear/editar con validación
│   │   ├── ProductModal.svelte  # Modal de detalle
│   │   └── ConfirmDialog.svelte # Confirmación de acciones destructivas
│   └── pages/
│       ├── Login.svelte         # Pantalla de acceso
│       ├── Products.svelte      # Catálogo de libros (pantalla principal)
│       ├── Profile.svelte       # Cuenta del usuario autenticado
│       └── Admin.svelte         # Gestión de usuarios (solo admin)
```

---

## Runes de Svelte 5 utilizadas

### `$state()`

Maneja todo el estado reactivo de la aplicación.

| Archivo | Uso |
|---------|-----|
| `lib/store.svelte.js` | Estado global de autenticación (`token`, `user`) inicializado desde `localStorage` para persistencia de sesión. Lista de toasts. |
| `pages/Products.svelte` | Lista de productos, searchQuery, filtro activo, modales abiertos, id en borrado. |
| `pages/Admin.svelte` | Lista de usuarios, formulario de nuevo usuario, estados de carga. |
| `pages/Login.svelte` | Campos del formulario, loading, mensaje de error. |
| `pages/Profile.svelte` | Modo edición, campos de formulario, loading. |
| `components/ProductForm.svelte` | Todos los campos del formulario y su estado de validación. |

### `$derived()`

Calcula valores derivados del estado sin disparar efectos ni peticiones extra.

| Archivo | Variable derivada | Descripción |
|---------|------------------|-------------|
| `pages/Products.svelte` | `filteredProducts` | Lista filtrada por búsqueda de texto y estado activo/descatalogado |
| `pages/Products.svelte` | `totalCount`, `displayCount` | Contadores del catálogo para el subtítulo |
| `pages/Admin.svelte` | `totalUsers`, `adminCount` | Resumen de usuarios para el encabezado |
| `components/Navbar.svelte` | `isAdmin` | Determina si mostrar el enlace de Gestión |
| `components/ProductCard.svelte` | `isAdmin`, `inCatalog` | Controla botones de acción y badge de disponibilidad |
| `components/ProductModal.svelte` | `inCatalog` | Estado del libro en el modal de detalle |
| `pages/Profile.svelte` | `isAdmin`, `initial` | Rol mostrado y letra inicial del avatar |

### `$effect()`

Gestiona side effects: carga de datos y redirecciones reactivas.

| Archivo | Efecto |
|---------|--------|
| `App.svelte` | Redirige automáticamente a `/login` si no hay token. Redirige a `/products` cuando se autentica. |
| `App.svelte` | Redirige fuera de `/admin` si el usuario no tiene rol admin. |
| `pages/Products.svelte` | Carga el catálogo desde la API al montar el componente. |
| `pages/Admin.svelte` | Carga la lista de usuarios desde la API al montar. |

### `$props()` y callbacks

Define la interfaz de cada componente reutilizable. Las acciones del hijo se comunican al padre mediante funciones callback pasadas como prop.

| Componente | Props | Callbacks |
|------------|-------|-----------|
| `ProductCard` | `product` | `onView(product)`, `onEdit(product)`, `onDelete(id)` |
| `ProductForm` | `product` (null = crear) | `onSave(data)`, `onCancel()` |
| `ProductModal` | `product` | `onClose()` |
| `ConfirmDialog` | `message` | `onConfirm()`, `onCancel()` |
| `Navbar` | `currentPage` | — |
| `Spinner` | `size` | — |

---

## Backend utilizado — endpoints y roles

La API está montada en `/api`. El token JWT se envía en la cabecera `Authorization: Bearer <token>`.

| Método | Endpoint | Rol mínimo | Usado en |
|--------|----------|------------|----------|
| `POST` | `/api/login` | — | Login.svelte |
| `POST` | `/api/register` | — | (disponible, no expuesto en UI) |
| `GET` | `/api/productos` | — | Products.svelte (catálogo público) |
| `POST` | `/api/productos` | admin | ProductForm.svelte (crear) |
| `PUT` | `/api/productos/:id` | admin | ProductForm.svelte (editar) |
| `DELETE` | `/api/productos/:id` | admin | Products.svelte (retirar) |
| `GET` | `/api/users` | admin | Admin.svelte |
| `POST` | `/api/users` | admin | Admin.svelte (crear usuario) |
| `PUT` | `/api/users/:id` | admin | Admin.svelte (cambiar rol) · Profile.svelte (editar cuenta) |
| `DELETE` | `/api/users/:id` | admin | Admin.svelte (eliminar) |

**Nota:** Se añadió el campo `activo: Boolean` al modelo `Producto` del backend para dar soporte al estado disponible/descatalogado requerido por la práctica.

---

## Funcionalidades implementadas

### Requisitos mínimos
- [x] Proyecto Vite + Svelte 5 con estructura `components/`, `pages/`, `services/`, `lib/`
- [x] Login con usuario y contraseña, gestión de errores de credenciales
- [x] JWT almacenado en `localStorage` (con restauración al recargar)
- [x] Rutas protegidas: redirige a login si no hay sesión activa
- [x] Catálogo con nombre, precio y estado (Disponible / Descatalogado)
- [x] Modal de detalle por libro
- [x] Formulario de creación de libro (admin)
- [x] Edición y borrado de libro (admin, con confirmación)
- [x] 4 pantallas SPA: Login, Catálogo, Mi cuenta, Gestión
- [x] Pantalla activa resaltada en la barra de navegación
- [x] Layout responsive (probado en móvil)

### Svelte 5 runes
- [x] `$state()` — estado global y local en todos los componentes
- [x] `$derived()` — filtrado, contadores, rol derivado del estado
- [x] `$effect()` — redirecciones automáticas y carga de datos
- [x] `$props()` + callbacks — comunicación entre componentes

### Funcionalidades avanzadas
- [x] Zona admin exclusiva: listado de usuarios, crear, cambiar rol, eliminar
- [x] Acciones de producto ocultas para usuarios sin rol admin
- [x] Persistencia de sesión en `localStorage`, restaurada en cada recarga
- [x] Cerrar sesión limpia estado y almacenamiento
- [x] Búsqueda por título + filtro Disponibles/Descatalogados con `$derived()`
- [x] Validación de formularios con mensajes de error inline
- [x] Botones deshabilitados mientras se procesa una operación
- [x] Spinners de carga en listados y formularios
- [x] Toast de éxito/error para todas las operaciones
- [x] Manejo global de errores 401 (auto-logout), 403 y 500 en `api.js`
- [x] Confirmación antes de eliminar libro o usuario
